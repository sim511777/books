# 14장. 성능 최적화와 UtilityProcess

📖 [◀ 이전: 13장. 설정 저장, SQLite와 안전 저장소](ch13-설정저장SQLite와안전저장소.md) | [목차](00-목차.md) | [다음: 15장. 디버깅, 로깅과 테스트 ▶](ch15-디버깅로깅과테스트.md)

---

Electron은 웹 기술로 뛰어난 크로스플랫폼 UI를 빠르게 만들 수 있는 강력한 플랫폼이지만, 설계를 소홀히 하면 "실행이 느리다", "메모리를 많이 차지한다", "무거운 작업을 돌릴 때 화면이 멈춘다"는 평가를 받기 쉽습니다. VS Code나 Slack 같은 대규모 Electron 앱들이 네이티브 앱 못지않은 반응성을 유지하는 비결은 **측정 기반 최적화**, **지연 로딩**, 그리고 **무거운 연산의 프로세스 분리**입니다.

이 장에서는 Electron v30+ 앱의 시작 시간과 메모리를 계측하고 줄이는 실전 기법, 그리고 Node.js 백그라운드 작업을 안전하게 격리하는 **`UtilityProcess`** 아키텍처를 TypeScript로 구현합니다.

## 14.1 성능 계측: 무엇이 느린지 먼저 측정하기

최적화의 첫 단계는 추측이 아니라 측정입니다. Electron은 프로세스가 여러 개로 나뉘어 있으므로, Main 프로세스뿐 아니라 Renderer와 Utility 프로세스의 메모리·CPU 사용량을 함께 관찰해야 합니다.

### `app.getAppMetrics()`로 프로세스별 자원 확인

Main 프로세스에서 `app.getAppMetrics()`를 호출하면 현재 실행 중인 모든 Chromium/Electron 프로세스의 타입, PID, CPU 사용률, 메모리 사용량을 얻을 수 있습니다.

```ts
// src/main/diagnostics/metrics.ts
import { app } from 'electron'

export interface ProcessMetricSummary {
  pid: number
  type: string
  cpuPercent: number
  memoryMB: number
}

export function collectProcessMetrics(): ProcessMetricSummary[] {
  return app.getAppMetrics().map((metric) => ({
    pid: metric.pid,
    type: metric.type,
    cpuPercent: Number(metric.cpu.percentCPUUsage.toFixed(1)),
    // workingSetSize는 KB 단위로 반환됩니다.
    memoryMB: Number((metric.memory.workingSetSize / 1024).toFixed(1))
  }))
}

export function logStartupTimeline(label: string, originMs: number): void {
  const elapsed = (performance.now() - originMs).toFixed(1)
  console.log(`[startup] ${label}: +${elapsed}ms`)
}
```

### 주요 병목 구간 점검표

| 증상 | 가장 흔한 원인 | 우선 점검 도구 |
| :--- | :--- | :--- |
| 앱 실행 후 첫 창이 늦게 뜸 | Main 프로세스 상단의 무거운 `import`, 동기 파일 I/O | `performance.now()` 구간 로그, Node `--cpu-prof` |
| 화면이 잠깐씩 멈춤(Jank) | Main 이벤트 루프 블로킹(동기 압축·DB 대량 쿼리), Renderer 과도한 리렌더 | DevTools Performance 탭, IPC 지연 로그 |
| 시간이 지날수록 메모리 증가 | IPC 리스너·DOM·타이머 누수, 캐시 무한 누적 | DevTools Memory Heap Snapshot, `app.getAppMetrics()` |
| 설치 파일과 번들이 지나치게 큼 | 불필요한 `dependencies`, 중복 라이브러리, 대형 에셋 | `rollup-plugin-visualizer`, ASAR 내용 점검 |

## 14.2 시작 시간(Startup Time) 최적화

사용자가 체감하는 데스크톱 앱의 성능 중 가장 큰 비중을 차지하는 것은 **콜드 스타트(Cold Start) 후 첫 화면이 나타나기까지의 시간**입니다.

### 1. 지연 로딩(Lazy Import)으로 Main 부팅 가속하기

Main 프로세스 진입점(`src/main/index.ts`)에서 앱 실행 직후에 당장 필요하지 않은 모듈(예: PDF 생성기, 자동 업데이터, 마크다운 내보내기 라이브러리, 대용량 파서)을 정적 `import`하면 모듈 파싱과 초기화 비용을 모두 첫 창 생성 전에 지불하게 됩니다.

```ts
// 나쁜 예: 앱 시작 시 즉시 무거운 모듈을 로드합니다.
// import { exportToPdf } from './exporters/pdfExporter'
// import { initAutoUpdater } from './updater'

// 좋은 예: 실제로 호출되거나 첫 창이 뜬 뒤에 동적 import()로 로드합니다.
import { app, BrowserWindow, ipcMain } from 'electron'

const bootStart = performance.now()

async function createMainWindow(): Promise<BrowserWindow> {
  const win = new BrowserWindow({
    width: 1200,
    height: 800,
    show: false, // 첫 페인트 전 흰 화면 깜빡임 방지
    backgroundColor: '#1e1e2e',
    webPreferences: {
      preload: path.join(__dirname, '../preload/index.js'),
      contextIsolation: true,
      nodeIntegration: false,
      sandbox: true
    }
  })

  win.once('ready-to-show', () => {
    win.show()
    console.log(`[startup] first window ready: +${(performance.now() - bootStart).toFixed(1)}ms`)

    // 첫 화면이 표시된 뒤 비필수 백그라운드 작업을 지연 실행합니다.
    setImmediate(() => {
      void bootstrapDeferredServices()
    })
  })

  await win.loadFile(path.join(__dirname, '../renderer/index.html'))
  return win
}

async function bootstrapDeferredServices(): Promise<void> {
  const { initAutoUpdater } = await import('./updater')
  initAutoUpdater()
}

ipcMain.handle('export:pdf', async (_event, html: string) => {
  const { exportToPdf } = await import('./exporters/pdfExporter')
  return exportToPdf(html)
})
```

### 2. 번들링과 V8 바이트코드 캐싱

`electron-vite`처럼 Main과 Preload 프로세스를 단일 번들로 묶어주면 수백 개의 작은 `node_modules` 파일을 디스크에서 하나씩 읽는 `require()` 오버헤드를 크게 줄일 수 있습니다. 또한 `electron-vite`는 `bytecodePlugin()`을 통해 Main/Preload의 JS를 V8 바이트코드로 컴파일해 초기 파싱 시간을 추가로 단축하는 기능도 지원합니다.

### 3. Renderer 초기 렌더링 경량화

- 초기 화면에 보이지 않는 설정 모달, 차트 라이브러리, 코드 에디터(Monaco 등)는 `React.lazy()`와 `Suspense`로 분리합니다.
- 앱 시작 시 Main에서 수천 개의 노트를 한 번에 IPC로 불러오지 말고, 먼저 최근 50개 목록(메타데이터)만 표시한 뒤 나머지는 가상 스크롤(virtualization)이나 검색 시점에 불러옵니다.

## 14.3 메모리와 IPC 최적화

### 메모리 누수의 대표적인 패턴

1. **구독 해제 없는 IPC 리스너**: Renderer 컴포넌트가 마운트될 때마다 `window.api.onProgress(cb)`를 등록하고 언마운트 시 `removeListener`를 호출하지 않으면, 콜백 클로저와 함께 이전 컴포넌트 트리가 메모리에 계속 남습니다.
2. **닫히지 않고 숨겨진 `BrowserWindow`**: 트레이 상주 앱에서 창을 `win.hide()`로 유지할 때 쓰지 않는 대형 페이지라면, 메모리 압박이 큰 보조 창은 필요 시 재생성하도록 설계하는 편이 낫습니다.
3. **고빈도 IPC 이벤트 폭주**: 스크롤 위치, 창 리사이즈, 파일 인덱싱 진행률(1% 미만 변화)을 매 밀리초마다 IPC로 보내면 직렬화 비용으로 Main과 Renderer가 모두 느려집니다. **스로틀링(throttle)** 또는 **배치 전송**을 적용하세요.

```ts
// src/main/utils/throttle.ts
export function createThrottledSender<T>(
  send: (payload: T) => void,
  intervalMs = 100
): (payload: T) => void {
  let lastSent = 0
  let pending: T | null = null
  let timer: NodeJS.Timeout | null = null

  return (payload: T) => {
    const now = Date.now()
    const remaining = intervalMs - (now - lastSent)

    if (remaining <= 0) {
      if (timer) {
        clearTimeout(timer)
        timer = null
      }
      lastSent = now
      pending = null
      send(payload)
    } else {
      pending = payload
      if (!timer) {
        timer = setTimeout(() => {
          lastSent = Date.now()
          timer = null
          if (pending !== null) {
            const toSend = pending
            pending = null
            send(toSend)
          }
        }, remaining)
      }
    }
  }
}
```

### 큰 바이너리 데이터는 복사 비용을 줄이기

IPC(`ipcRenderer.invoke` / `webContents.send`)는 Chromium의 Structured Clone 알고리즘으로 데이터를 직렬화해 프로세스 간에 복사합니다. 수십 MB짜리 파일 버퍼를 반복해서 주고받기보다는 **파일 경로**만 전달하거나, `MessagePort`의 Transferable(`ArrayBuffer`)을 활용하는 편이 훨씬 효율적입니다.

## 14.4 `UtilityProcess`로 무거운 연산 분리하기

파일 수만 개를 색인하거나, 대용량 JSON/CSV를 파싱하거나, `better-sqlite3`로 복잡한 집계 쿼리를 실행하거나, 이미지를 일괄 변환하는 작업을 Main 프로세스에서 돌리면 어떻게 될까요? Main 프로세스의 이벤트 루프가 막히면서 **모든 창의 IPC 응답, 메뉴 클릭, 트레이 반응이 동시에 얼어붙습니다.**

Electron은 이 문제를 깔끔하게 해결하기 위해 **`utilityProcess`** 모듈을 제공합니다. Chromium의 서비스 프로세스 아키텍처를 그대로 활용하여, Main 프로세스와 독립된 Node.js + V8 프로세스를 안전하게 띄우고 종료할 수 있습니다.

### 백그라운드 실행 방식 비교

| 방식 | Node.js API 사용 | 격리 수준 | 종료/크래시 관리 | 권장 용도 |
| :--- | :--- | :--- | :--- | :--- |
| `utilityProcess.fork()` | 가능 | 별도 OS 프로세스 | Electron 생명주기와 통합, 자동 정리 | 무거운 파일 I/O, SQLite, 인덱싱, 네이티브 모듈 작업 |
| `child_process.fork()` | 가능 | 별도 OS 프로세스 | 수동 정리 필요 | 외부 독립 CLI 도구나 기존 Node 스크립트 실행 |
| Node `worker_threads` | 가능 | 같은 프로세스 내 스레드 | 스레드 크래시가 프로세스에 영향 가능 | 순수 CPU 병렬 계산(네이티브 애드온 호환성 주의) |
| Web Worker (Renderer) | 불가 | Renderer 내부 스레드 | 창 종료 시 함께 종료 | DOM이 필요 없는 순수 JS/WASM 프론트엔드 연산 |

> **참고**: `utilityProcess.fork()`는 Main 프로세스에서만 호출할 수 있으며, `child.postMessage()`와 `process.parentPort.on('message')`로 양방향 메시지를 주고받습니다.

### 1. 워커 스크립트 작성 (`src/main/workers/indexer.ts`)

Utility 프로세스 내부에서는 Electron의 GUI 모듈(`BrowserWindow`, `dialog`)은 사용할 수 없지만, `fs`, `path`, `crypto` 같은 Node.js API와 `better-sqlite3` 같은 네이티브 모듈을 자유롭게 사용할 수 있습니다.

```ts
// src/main/workers/indexer.ts
import { readdir, stat } from 'node:fs/promises'
import path from 'node:path'

type WorkerRequest =
  | { id: string; type: 'scan-dir'; dirPath: string; maxFiles?: number }
  | { id: string; type: 'ping' }

interface IndexedFile {
  path: string
  name: string
  size: number
  mtimeMs: number
}

const parentPort = process.parentPort

if (!parentPort) {
  throw new Error('이 스크립트는 Electron UtilityProcess 안에서 실행되어야 합니다.')
}

async function scanDirectory(dirPath: string, maxFiles = 5000): Promise<IndexedFile[]> {
  const results: IndexedFile[] = []
  const queue: string[] = [dirPath]

  while (queue.length > 0 && results.length < maxFiles) {
    const current = queue.shift()!
    const entries = await readdir(current, { withFileTypes: true }).catch(() => [])

    for (const entry of entries) {
      if (results.length >= maxFiles) break
      if (entry.name === 'node_modules' || entry.name === '.git') continue

      const fullPath = path.join(current, entry.name)
      if (entry.isDirectory()) {
        queue.push(fullPath)
      } else if (entry.isFile() && /\.(md|txt|json)$/i.test(entry.name)) {
        const info = await stat(fullPath).catch(() => null)
        if (info) {
          results.push({
            path: fullPath,
            name: entry.name,
            size: info.size,
            mtimeMs: info.mtimeMs
          })
        }
      }
    }
  }

  return results
}

parentPort.on('message', async (event) => {
  const message = event.data as WorkerRequest

  try {
    if (message.type === 'ping') {
      parentPort.postMessage({ id: message.id, ok: true, data: 'pong' })
      return
    }

    if (message.type === 'scan-dir') {
      const files = await scanDirectory(message.dirPath, message.maxFiles)
      parentPort.postMessage({ id: message.id, ok: true, data: files })
    }
  } catch (err) {
    parentPort.postMessage({
      id: message.id,
      ok: false,
      error: err instanceof Error ? err.message : String(err)
    })
  }
})
```

### 2. Main 프로세스에서 요청-응답 래퍼 구현 (`src/main/services/indexerClient.ts`)

`utilityProcess.fork()`는 이벤트 기반 메시지 통신이므로, `id` 기반의 요청-응답 맵(`pending`)을 두면 `Promise`처럼 깔끔하게 호출할 수 있습니다. 프로세스가 예기치 않게 종료(`exit`)되었을 때 대기 중인 모든 Promise를 즉시 `reject` 처리하는 것이 핵심입니다.

```ts
// src/main/services/indexerClient.ts
import { utilityProcess, type UtilityProcess } from 'electron'
import { randomUUID } from 'node:crypto'
import path from 'node:path'

interface PendingCall {
  resolve: (value: unknown) => void
  reject: (reason: Error) => void
  timer: NodeJS.Timeout
}

interface WorkerResponse {
  id: string
  ok: boolean
  data?: unknown
  error?: string
}

export class IndexerClient {
  private child: UtilityProcess | null = null
  private pending = new Map<string, PendingCall>()

  start(): void {
    if (this.child) return

    const workerPath = path.join(__dirname, '../workers/indexer.js')
    const child = utilityProcess.fork(workerPath, [], {
      serviceName: 'FileIndexerService'
    })

    child.on('message', (data: WorkerResponse) => {
      const call = this.pending.get(data.id)
      if (!call) return
      clearTimeout(call.timer)
      this.pending.delete(data.id)

      if (data.ok) {
        call.resolve(data.data)
      } else {
        call.reject(new Error(data.error ?? 'UtilityProcess 작업 실패'))
      }
    })

    child.on('exit', (code) => {
      this.child = null
      for (const [id, call] of this.pending) {
        clearTimeout(call.timer)
        call.reject(new Error(`UtilityProcess가 종료되었습니다 (code: ${code})`))
        this.pending.delete(id)
      }
    })

    this.child = child
  }

  scanDirectory<T>(dirPath: string, timeoutMs = 15000): Promise<T> {
    if (!this.child) {
      this.start()
    }

    const id = randomUUID()
    return new Promise<T>((resolve, reject) => {
      const timer = setTimeout(() => {
        this.pending.delete(id)
        reject(new Error('디렉터리 인덱싱 시간이 초과되었습니다.'))
      }, timeoutMs)

      this.pending.set(id, {
        resolve: resolve as (value: unknown) => void,
        reject,
        timer
      })

      this.child!.postMessage({ id, type: 'scan-dir', dirPath })
    })
  }

  stop(): void {
    if (this.child) {
      this.child.kill()
      this.child = null
    }
  }
}
```

### 3. `MessageChannelMain`으로 Renderer ↔ UtilityProcess 직통 연결

스트리밍 로그나 실시간 검색 결과처럼 Main 프로세스를 거칠 필요가 없는 대량 메시지는 `MessageChannelMain`으로 Renderer와 Utility 프로세스를 직접 연결할 수 있습니다. Main 프로세스는 포트 두 개(`port1`, `port2`)를 생성해 한쪽은 `child.postMessage()`로, 다른 한쪽은 `win.webContents.postMessage()`로 전달하는 중개자 역할만 합니다.

```ts
// src/main/ipc/directChannel.ts
import { MessageChannelMain, type BrowserWindow, type UtilityProcess } from 'electron'

export function connectRendererToWorker(win: BrowserWindow, worker: UtilityProcess): void {
  const { port1, port2 } = new MessageChannelMain()

  // UtilityProcess에 port1 전달
  worker.postMessage({ type: 'init-port' }, [port1])

  // Renderer(Preload에서 수신)에 port2 전달
  win.webContents.postMessage('worker:port', null, [port2])
}
```

이 패턴을 사용하면 Main 프로세스의 이벤트 루프를 전혀 건드리지 않고도 고속 양방향 스트림을 구현할 수 있습니다.

## 14.5 번들 슬림화와 배포 최적화

패키징된 Electron 앱의 크기와 실행 속도를 모두 지키려면 빌드 시점에 다음 항목을 점검하세요.

1. **`dependencies`와 `devDependencies` 철저히 분리**: `electron-builder`는 기본적으로 `dependencies`에 있는 패키지를 앱 패키지에 포함합니다. React, Vite, TypeScript처럼 Renderer 번들에 이미 인라인되거나 빌드 타임에만 쓰이는 패키지는 `devDependencies`로 옮깁니다.
2. **무거운 범용 라이브러리 대체**: 전체 `lodash` 대신 `lodash-es`나 개별 유틸 함수, `moment` 대신 `dayjs`나 내장 `Intl.DateTimeFormat`을 사용합니다.
3. **워커 엔트리 포인트 등록**: `electron-vite` 사용 시 `electron.vite.config.ts`의 `main.build.rollupOptions.input`에 `workers/indexer.ts`를 추가해야 빌드 결과물(`out/main/workers/indexer.js`)이 생성됩니다.

```ts
// electron.vite.config.ts (일부)
import { defineConfig, externalizeDepsPlugin } from 'electron-vite'
import { resolve } from 'node:path'

export default defineConfig({
  main: {
    plugins: [externalizeDepsPlugin()],
    build: {
      rollupOptions: {
        input: {
          index: resolve(__dirname, 'src/main/index.ts'),
          'workers/indexer': resolve(__dirname, 'src/main/workers/indexer.ts')
        }
      }
    }
  }
})
```

## 요약

- 최적화 전에는 `app.getAppMetrics()`와 `performance.now()`로 시작 시간, 프로세스별 메모리, CPU 사용량을 먼저 측정합니다.
- Main 프로세스의 정적 `import`를 최소화하고, `show: false` + `ready-to-show` 조합과 동적 `import()` 지연 로딩으로 체감 시작 시간을 줄입니다.
- IPC 리스너 해제 누락을 막고, 고빈도 이벤트는 스로틀링해 직렬화 오버헤드를 줄입니다.
- 무거운 파일 시스템 작업, 인덱싱, 대량 SQLite 연산은 **`utilityProcess.fork()`**로 분리해 Main 이벤트 루프를 항상 가볍게 유지합니다.
- 요청-응답 ID 맵, 타임아웃, `exit` 핸들러로 안정적인 워커 클라이언트를 구성하고, 스트리밍 데이터에는 `MessageChannelMain` 직통 채널을 활용합니다.

## 연습문제

1. `collectProcessMetrics()`를 활용해 5초마다 Main·Renderer·Utility 프로세스의 메모리 합계를 출력하되, 개발 모드(`!app.isPackaged`)에서만 동작하는 경량 모니터 함수를 작성해 보세요.
2. `IndexerClient`에 스캔 진행률(예: 100개 파일마다 현재 스캔한 수)을 Main 프로세스로 보고하는 `progress` 메시지 타입을 추가하고, 스로틀링을 적용해 Renderer로 전달하도록 확장해 보세요.
3. `utilityProcess.fork()`와 Node.js의 `worker_threads`의 차이점을 프로세스 격리, 네이티브 모듈 안정성, 크래시 영향 범위 측면에서 비교해 보세요.
4. `electron.vite.config.ts`에서 `workers/indexer.ts`를 별도 엔트리 포인트로 지정하지 않았을 때 앱 실행 시 어떤 오류가 발생하는지 설명하고, 이를 방지하는 경로 헬퍼를 구상해 보세요.
5. Renderer에서 `window.api.onIndexProgress(callback)` 구독 함수를 만들 때 메모리 누수를 방지하기 위해 어떤 반환값(클린업 패턴)을 제공해야 하는지 Preload와 React `useEffect` 코드로 작성해 보세요.

---

📖 [◀ 이전: 13장. 설정 저장, SQLite와 안전 저장소](ch13-설정저장SQLite와안전저장소.md) | [목차](00-목차.md) | [다음: 15장. 디버깅, 로깅과 테스트 ▶](ch15-디버깅로깅과테스트.md)
