# 18장. 실전 프로젝트: 고속 로그 파서 CLI 도구

📖 [◀ 이전: 17장. 비동기(asyncdispatch), unittest와 nimble 배포](ch17-비동기테스트와배포.md) | [목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)

---

지금까지 배운 Nim의 핵심 기능—열거형과 객체, `Option`, 시퀀스와 테이블, 스트림 기반 파일 I/O, `std/parseopt`, `std/json`, `std/unittest`, `nimble` 빌드—을 하나로 묶어 **실제로 쓸 수 있는 고속 로그 파서 CLI 도구(`loglens`)**를 처음부터 끝까지 만들어 보겠습니다.

수백 메가바이트 규모의 로그 파일을 Python 스크립트로 분석하면 속도와 메모리 사용량이 부담될 수 있습니다. Nim으로 스트리밍 파서를 작성하면 **일정한 메모리 사용량**과 **C 수준의 처리 속도**를 동시에 얻을 수 있으면서도 코드는 Python처럼 읽기 쉽게 유지됩니다.

---

## 18.1 프로젝트 설계와 요구사항

우리가 만들 `loglens`는 다음과 같은 구조의 애플리케이션 로그를 입력으로 받습니다.

```text
[2026-12-22 10:15:01] INFO  auth - User login ok (12ms)
[2026-12-22 10:15:02] WARN  db   - Slow query detected (245ms)
[2026-12-22 10:15:03] ERROR api  - Timeout calling upstream (1002ms)
[2026-12-22 10:15:04] INFO  api  - GET /v1/users 200 (18ms)
잘못된 형식의 줄은 조용히 건너뛰고 건수만 집계합니다.
```

### 기능 요구사항

- **입력 소스**: 파일 경로를 인자로 받거나, 생략하면 표준 입력(`stdin`)에서 줄 단위로 읽어 파이프(`|`)와 함께 쓸 수 있습니다.
- **필터링**:
  - `--level:WARN` 처럼 지정한 등급 이상(`WARN`, `ERROR`)만 집계·출력
  - `--service:api` 처럼 특정 서비스 로그만 필터링
  - `--query:Timeout` 처럼 메시지에 특정 문자열이 포함된 줄만 필터링
- **통계 집계**:
  - 전체 줄 수, 정상 파싱 줄 수, 파싱 실패 줄 수
  - 로그 등급별(`DEBUG`, `INFO`, `WARN`, `ERROR`) 건수
  - 상위 빈도 서비스(`CountTable`)
  - 응답 시간(`ms`)이 있는 로그의 최소·평균·최대 지연 시간
- **출력 형식**: 사람이 읽기 좋은 텍스트 요약(기본) 또는 다른 도구와 연동하기 쉬운 `--json` 출력

### 디렉터리 구조

```text
loglens/
├── loglens.nimble
├── src/
│   ├── loglens.nim           # CLI 옵션 파싱 및 메인 진입점
│   └── loglens/
│       ├── parser.nim        # 로그 데이터 모델 및 한 줄 파서
│       └── stats.nim         # 통계 집계 및 텍스트/JSON 포매터
└── tests/
    ├── config.nims
    └── test_parser.nim       # 단위 테스트
```

먼저 `loglens.nimble`을 작성합니다.

```nim
# loglens.nimble
version       = "0.1.0"
author        = "Nim Reader"
description   = "고속 스트리밍 로그 파서 CLI 도구"
license       = "MIT"
srcDir        = "src"
bin           = @["loglens"]

requires "nim >= 2.0.0"

task release, "릴리스 바이너리를 빌드합니다":
  exec "nim c -d:release --opt:speed -o:bin/loglens src/loglens.nim"
```

---

## 18.2 데이터 모델과 고속 파서 구현 (`parser.nim`)

파서는 로그 파일의 모든 줄마다 호출되는 핫 패스(hot path)입니다. 따라서 정규식 대신 **단순한 인덱스 탐색과 슬라이싱(`find`, `strip`)**을 사용해 불필요한 오버헤드를 줄이고, 실패할 수 있는 파싱 결과는 예외 대신 `Option[LogEntry]`로 안전하게 반환합니다.

```nim
# src/loglens/parser.nim
import std/[options, strutils]

type
  LogLevel* = enum
    llDebug = "DEBUG"
    llInfo  = "INFO"
    llWarn  = "WARN"
    llError = "ERROR"

  LogEntry* = object
    timestamp*: string
    level*: LogLevel
    service*: string
    message*: string
    latencyMs*: int   # 없으면 -1

proc parseLevel*(s: string): Option[LogLevel] =
  case s.strip().toUpperAscii()
  of "DEBUG": some(llDebug)
  of "INFO":  some(llInfo)
  of "WARN", "WARNING": some(llWarn)
  of "ERROR", "ERR": some(llError)
  else: none(LogLevel)

proc extractLatencyMs(msg: string): int =
  ## 메시지 끝의 "(123ms)" 패턴에서 정수 밀리초를 추출합니다.
  result = -1
  let suffix = "ms)"
  if not msg.endsWith(suffix):
    return
  let openIdx = msg.rfind('(')
  if openIdx < 0 or openIdx + 1 >= msg.len - suffix.len:
    return
  let numSlice = msg[openIdx + 1 ..< msg.len - suffix.len]
  try:
    let val = parseInt(numSlice)
    if val >= 0:
      result = val
  except ValueError:
    result = -1

proc parseLogLine*(line: string): Option[LogEntry] =
  ## "[YYYY-MM-DD HH:MM:SS] LEVEL service - message (12ms)" 형식 파싱
  if line.len < 24 or line[0] != '[':
    return none(LogEntry)

  let closeBracket = line.find(']')
  if closeBracket < 0:
    return none(LogEntry)

  let ts = line[1 ..< closeBracket].strip()
  let restStart = closeBracket + 1
  if restStart >= line.len:
    return none(LogEntry)

  let sepIdx = line.find(" - ", start = restStart)
  if sepIdx < 0:
    return none(LogEntry)

  # "INFO  auth" 처럼 공백으로 구분된 등급과 서비스 이름 분리
  let meta = line[restStart ..< sepIdx].strip()
  let spaceIdx = meta.find(' ')
  if spaceIdx < 0:
    return none(LogEntry)

  let levelOpt = parseLevel(meta[0 ..< spaceIdx])
  if levelOpt.isNone:
    return none(LogEntry)

  let service = meta[spaceIdx + 1 .. ^1].strip()
  if service.len == 0:
    return none(LogEntry)

  let msg = line[sepIdx + 3 .. ^1].strip()
  some(LogEntry(
    timestamp: ts,
    level: levelOpt.get,
    service: service,
    message: msg,
    latencyMs: extractLatencyMs(msg)
  ))
```

여기서 `LogLevel`은 `llDebug < llInfo < llWarn < llError` 순서로 선언되어 있으므로, 이후 필터링할 때 `entry.level >= minLevel`처럼 **열거형 순서 비교**를 그대로 쓸 수 있습니다.

---

## 18.3 통계 집계와 출력 포매터 (`stats.nim`)

이제 파싱된 `LogEntry`를 누적 집계하고, 텍스트 요약 또는 JSON으로 변환하는 모듈을 작성합니다.

```nim
# src/loglens/stats.nim
import std/[tables, strformat, json, algorithm]
import ./parser

type
  LogStats* = object
    totalLines*: int
    parsedLines*: int
    matchedLines*: int
    invalidLines*: int
    levelCounts*: array[LogLevel, int]
    serviceCounts*: CountTable[string]
    latencyCount*: int
    latencySum*: int64
    latencyMin*: int
    latencyMax*: int

proc initLogStats*(): LogStats =
  LogStats(
    serviceCounts: initCountTable[string](),
    latencyMin: high(int),
    latencyMax: -1
  )

proc addEntry*(s: var LogStats, e: LogEntry) =
  inc s.matchedLines
  inc s.levelCounts[e.level]
  s.serviceCounts.inc(e.service)
  if e.latencyMs >= 0:
    inc s.latencyCount
    s.latencySum += e.latencyMs.int64
    if e.latencyMs < s.latencyMin:
      s.latencyMin = e.latencyMs
    if e.latencyMs > s.latencyMax:
      s.latencyMax = e.latencyMs

proc avgLatency*(s: LogStats): float =
  if s.latencyCount == 0: 0.0
  else: s.latencySum.float / s.latencyCount.float

proc topServices(s: LogStats, limit = 5): seq[(string, int)] =
  var items: seq[(string, int)] = @[]
  for svc, cnt in s.serviceCounts.pairs:
    items.add((svc, cnt))
  items.sort(proc(a, b: (string, int)): int =
    cmp(b[1], a[1]) # 내림차순
  )
  if items.len > limit:
    items[0 ..< limit]
  else:
    items

proc formatText*(s: LogStats): string =
  var outStr = ""
  outStr.add("=== 로그 분석 요약 ===\n")
  outStr.add(fmt"전체 줄 수   : {s.totalLines}" & "\n")
  outStr.add(fmt"정상 파싱    : {s.parsedLines}" & "\n")
  outStr.add(fmt"필터 일치    : {s.matchedLines}" & "\n")
  outStr.add(fmt"파싱 실패    : {s.invalidLines}" & "\n")

  outStr.add("\n[등급별 건수]\n")
  for lvl in LogLevel:
    outStr.add(fmt"  {($lvl):<6}: {s.levelCounts[lvl]}" & "\n")

  let top = s.topServices(5)
  if top.len > 0:
    outStr.add("\n[상위 서비스]\n")
    for (svc, cnt) in top:
      outStr.add(fmt"  {svc:<12}: {cnt}" & "\n")

  if s.latencyCount > 0:
    outStr.add("\n[응답 시간 (ms)]\n")
    outStr.add(fmt"  샘플 수: {s.latencyCount}" & "\n")
    outStr.add(fmt"  최소   : {s.latencyMin}" & "\n")
    outStr.add(fmt"  평균   : {s.avgLatency():.2f}" & "\n")
    outStr.add(fmt"  최대   : {s.latencyMax}" & "\n")
  result = outStr

proc formatJson*(s: LogStats): string =
  var levels = newJObject()
  for lvl in LogLevel:
    levels[$lvl] = %s.levelCounts[lvl]

  var services = newJArray()
  for (svc, cnt) in s.topServices(10):
    services.add(%*{"service": svc, "count": cnt})

  let latencyNode = if s.latencyCount > 0:
    %*{
      "count": s.latencyCount,
      "minMs": s.latencyMin,
      "avgMs": s.avgLatency(),
      "maxMs": s.latencyMax
    }
  else:
    newJNull()

  let doc = %*{
    "totalLines": s.totalLines,
    "parsedLines": s.parsedLines,
    "matchedLines": s.matchedLines,
    "invalidLines": s.invalidLines,
    "levels": levels,
    "topServices": services,
    "latency": latencyNode
  }
  doc.pretty()
```

`levelCounts`를 해시 테이블 대신 `array[LogLevel, int]`로 선언한 점이 포인트입니다. 열거형 개수가 고정되어 있으므로 해시 계산 없이 **O(1) 배열 인덱싱**으로 집계할 수 있어 매우 빠릅니다.

---

## 18.4 CLI 옵션 파싱과 메인 진입점 (`loglens.nim`)

`src/loglens.nim`에서는 `std/parseopt`로 옵션을 해석하고, `std/streams`를 이용해 파일을 메모리에 통째로 올리지 않고 **한 줄씩 스트리밍**으로 처리합니다.

```nim
# src/loglens.nim
import std/[os, options, parseopt, streams, strutils, strformat]
import loglens/[parser, stats]

type
  CliConfig = object
    filePath: string
    minLevel: LogLevel
    serviceFilter: string
    queryFilter: string
    asJson: bool
    printMatched: bool
    showHelp: bool

proc printUsage() =
  echo """
사용법: loglens [옵션] [로그파일]

로그 파일을 생략하면 표준 입력(stdin)에서 읽습니다.

옵션:
  -l, --level:LEVEL      최소 로그 등급 (DEBUG, INFO, WARN, ERROR)
  -s, --service:NAME     특정 서비스 이름 필터
  -q, --query:TEXT       메시지에 포함된 문자열 필터
  -p, --print            필터에 일치하는 원본 줄 출력
  -j, --json             통계 결과를 JSON 형식으로 출력
  -h, --help             도움말 출력
"""

proc parseArgs(): CliConfig =
  result = CliConfig(minLevel: llDebug)
  var p = initOptParser()
  for kind, key, val in p.getopt():
    case kind
    of cmdArgument:
      result.filePath = key
    of cmdLongOption, cmdShortOption:
      case key
      of "h", "help":
        result.showHelp = true
      of "j", "json":
        result.asJson = true
      of "p", "print":
        result.printMatched = true
      of "l", "level":
        let lvl = parseLevel(val)
        if lvl.isNone:
          stderr.writeLine(fmt"오류: 알 수 없는 로그 등급 '{val}'")
          quit(1)
        result.minLevel = lvl.get
      of "s", "service":
        result.serviceFilter = val.strip()
      of "q", "query":
        result.queryFilter = val
      else:
        stderr.writeLine(fmt"오류: 알 수 없는 옵션 '--{key}'")
        quit(1)
    of cmdEnd:
      break

proc matches(entry: LogEntry, cfg: CliConfig): bool =
  if entry.level < cfg.minLevel:
    return false
  if cfg.serviceFilter.len > 0 and entry.service != cfg.serviceFilter:
    return false
  if cfg.queryFilter.len > 0 and cfg.queryFilter notin entry.message:
    return false
  true

proc processStream(strm: Stream, cfg: CliConfig): LogStats =
  result = initLogStats()
  var line = ""
  while strm.readLine(line):
    inc result.totalLines
    let entryOpt = parseLogLine(line)
    if entryOpt.isNone:
      inc result.invalidLines
      continue
    inc result.parsedLines
    let entry = entryOpt.get
    if entry.matches(cfg):
      result.addEntry(entry)
      if cfg.printMatched:
        echo line

proc main() =
  let cfg = parseArgs()
  if cfg.showHelp:
    printUsage()
    return

  var strm: Stream
  if cfg.filePath.len > 0:
    if not fileExists(cfg.filePath):
      stderr.writeLine(fmt"오류: 파일을 찾을 수 없습니다: {cfg.filePath}")
      quit(1)
    strm = newFileStream(cfg.filePath, fmRead)
    if strm.isNil:
      stderr.writeLine(fmt"오류: 파일을 열 수 없습니다: {cfg.filePath}")
      quit(1)
  else:
    strm = newFileStream(stdin)

  defer:
    if cfg.filePath.len > 0 and not strm.isNil:
      strm.close()

  let summary = processStream(strm, cfg)
  if cfg.asJson:
    echo summary.formatJson()
  else:
    echo summary.formatText()

when isMainModule:
  main()
```

### 실행 예시

`sample.log` 파일을 만들어 실행해 보겠습니다.

```bash
nim c -d:release --opt:speed -o:bin/loglens src/loglens.nim
./bin/loglens --level:WARN sample.log
```

출력 예:

```text
=== 로그 분석 요약 ===
전체 줄 수   : 5
정상 파싱    : 4
필터 일치    : 2
파싱 실패    : 1

[등급별 건수]
  DEBUG : 0
  INFO  : 0
  WARN  : 1
  ERROR : 1

[상위 서비스]
  db          : 1
  api         : 1

[응답 시간 (ms)]
  샘플 수: 2
  최소   : 245
  평균   : 623.50
  최대   : 1002
```

파이프로 표준 입력을 전달하거나 `--json` 옵션을 붙이면 `jq` 같은 다른 CLI 도구와도 매끄럽게 연결됩니다.

```bash
cat sample.log | ./bin/loglens --service:api --json
```

---

## 18.5 단위 테스트와 성능 측정 (`test_parser.nim`)

`tests/config.nims`에 다음 한 줄을 추가합니다.

```nim
--path:"../src"
```

그리고 `tests/test_parser.nim`에서 파서와 통계 집계 로직을 검증합니다.

```nim
# tests/test_parser.nim
import std/[unittest, options]
import loglens/[parser, stats]

suite "loglens parser & stats":
  test "정상 로그 라인과 지연 시간을 파싱한다":
    let line = "[2026-12-22 10:15:03] ERROR api - Timeout calling upstream (1002ms)"
    let parsed = parseLogLine(line)
    check parsed.isSome
    let e = parsed.get
    check e.timestamp == "2026-12-22 10:15:03"
    check e.level == llError
    check e.service == "api"
    check e.message == "Timeout calling upstream (1002ms)"
    check e.latencyMs == 1002

  test "지연 시간이 없는 로그 라인은 latencyMs가 -1이다":
    let line = "[2026-12-22 10:16:00] INFO auth - Server started"
    let parsed = parseLogLine(line)
    check parsed.isSome
    check parsed.get.latencyMs == -1

  test "잘못된 형식의 줄은 none을 반환한다":
    check parseLogLine("").isNone
    check parseLogLine("plain text line").isNone
    check parseLogLine("[2026-12-22 10:16:00] UNKNOWN api - bad level").isNone

  test "통계 집계가 최소·평균·최대 지연 시간을 정확히 계산한다":
    var s = initLogStats()
    let e1 = parseLogLine("[2026-12-22 10:00:00] INFO api - ok (10ms)").get
    let e2 = parseLogLine("[2026-12-22 10:00:01] WARN db - slow (30ms)").get
    s.addEntry(e1)
    s.addEntry(e2)
    check s.matchedLines == 2
    check s.levelCounts[llInfo] == 1
    check s.levelCounts[llWarn] == 1
    check s.latencyMin == 10
    check s.latencyMax == 30
    check s.avgLatency() == 20.0
```

`nimble test`를 실행하면 모든 테스트가 컴파일되고 실행됩니다.

> **참고**: 대용량 로그 파일로 성능을 점검할 때는 반드시 `-d:release --opt:speed`로 빌드한 뒤 측정하세요. 또한 `strm.readLine(line)`을 반복문 밖에서 선언한 `var line = ""`에 재사용하면 매 줄마다 새 문자열 버퍼를 할당하지 않아 GC/ORC 오버헤드를 크게 줄일 수 있습니다.

---

## 18.6 확장 아이디어

이 프로젝트를 더 발전시켜 보고 싶다면 다음 기능들을 차례로 추가해 보세요.

1. **P95/P99 지연 시간**: `latencyMs`를 별도 `seq[int]`에 모았다가 정렬해 백분위수를 계산합니다.
2. **다중 파일 및 디렉터리 입력**: `std/os`의 `walkDir`로 여러 `.log` 파일을 한 번에 분석합니다.
3. **터미널 컬러 출력**: `std/terminal`의 `styledEcho`로 `ERROR`는 빨강, `WARN`은 노랑으로 강조 표시합니다.
4. **병렬 파일 처리**: 파일이 여러 개일 때는 Nim의 스레드/태스크 기반 병렬 처리를 적용해 멀티코어 CPU를 활용합니다.

---

## 요약

- `parser.nim`에서 `enum`, `object`, `Option[LogEntry]`를 활용해 예외 없는 안전한 로그 파서를 설계했습니다.
- `stats.nim`에서 `array[LogLevel, int]`와 `CountTable[string]`으로 빠르게 집계하고, 텍스트·JSON 두 가지 포매터를 분리했습니다.
- `loglens.nim`에서 `std/parseopt`와 `std/streams`를 결합해 파일·표준 입력 모두를 일정한 메모리로 스트리밍 처리했습니다.
- `var line = ""` 재사용과 `-d:release --opt:speed` 빌드로 대용량 로그에서도 높은 처리 성능을 확보했습니다.
- `std/unittest`와 `nimble` 구조 덕분에 기능을 추가하고 리팩터링할 때도 품질을 안정적으로 유지할 수 있습니다.

---

## 연습문제

1. `LogStats`에 `latencies: seq[int]` 필드를 추가하고, 응답 시간의 중앙값(P50)과 P95를 계산해 텍스트·JSON 출력에 모두 포함시켜 보세요.
2. `--since:"2026-12-22 10:15:02"` 옵션을 추가하여 지정된 타임스탬프 이후의 로그만 필터링하도록 확장해 보세요(ISO 형식 문자열은 사전순 비교가 가능합니다).
3. `loglens`가 `--print` 옵션 없이 실행될 때 `--show-invalid` 옵션을 주면 파싱에 실패한 줄과 줄 번호를 `stderr`로 출력하도록 수정해 보세요.
4. 100만 줄짜리 테스트 로그 파일을 생성하는 짧은 Nim 스크립트를 작성하고, 디버그 빌드와 `-d:release --opt:speed` 빌드의 실행 시간을 비교해 보세요.
5. `std/terminal`의 `styledWriteLine`을 사용해 `--print` 모드에서 `ERROR`는 빨간색, `WARN`은 노란색, `INFO`는 초록색으로 출력되도록 개선해 보세요.

---

📖 [◀ 이전: 17장. 비동기(asyncdispatch), unittest와 nimble 배포](ch17-비동기테스트와배포.md) | [목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)
