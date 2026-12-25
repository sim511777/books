# 17장. 인코딩, UTF-8, BOM과 정규화

[◀ 이전: CSV, JSON, 로그 파싱 실무](ch16-CSV_JSON_로그파싱실무.md) | [📖 목차](00-목차.md) | [다음: 실전 웹 서버 로그 분석 파이프라인 프로젝트 ▶](ch18-실전웹서버로그분석파이프라인프로젝트.md)

완벽하게 작성한 정규 표현식이 실무 데이터 앞에서 갑자기 아무것도 매칭하지 못할 때가 있습니다. 눈으로 보면 똑같은 `"한글"`이고 똑같은 `"id"` 컬럼인데, 파일 맨 앞에 숨은 3바이트(BOM) 때문에 `^id` 앵커가 실패하거나, macOS에서 넘어온 파일명이 자모 분리(NFD)되어 있어 `[가-힣]+`이 먹히지 않습니다. 이 장에서는 정규식 이전 단계에서 반드시 정리해야 하는 **문자 인코딩, BOM, 유니코드 정규화(NFC/NFD/NFKC)**를 실전 예제와 함께 다룹니다.

## 17.1 문자 집합과 인코딩: UTF-8, CP949, EUC-KR

**문자 집합(Character Set)**은 각 문자에 고유 번호(코드 포인트)를 부여한 표이고, **인코딩(Encoding)**은 그 번호를 실제 바이트 열로 저장하는 규칙입니다.

| 인코딩 | 한글 1글자 바이트 수 | 특징 및 실무 출처 |
| :--- | :--- | :--- |
| **UTF-8** | 3바이트 | 웹·리눅스·macOS·API 표준. ASCII와 완벽히 하위 호환 |
| **UTF-16 (LE/BE)** | 2바이트 (대부분) | Windows 내부 API, Java/JS 메모리 표현, 일부 Excel 내보내기 |
| **CP949 (MS949)** | 2바이트 | 한국어 Windows 기본 레거시 인코딩. EUC-KR의 상위 호환(`똠`, `뷁` 포함) |
| **EUC-KR** | 2바이트 | 구형 리눅스·금융/공공 레거시 시스템. KS X 1001 2,350자 제한 |

실무에서 `"한글"`이 ``나 `ìë`처럼 깨지는(모지바케, mojibake) 이유는 대부분 **UTF-8로 저장된 바이트를 CP949로 읽었거나, CP949 파일을 UTF-8로 읽었기 때문**입니다. Python으로 이 현상을 직접 확인해 봅시다.

```python
text = "안녕"
utf8_bytes = text.encode("utf-8")
cp949_bytes = text.encode("cp949")

print("UTF-8 바이트:", utf8_bytes.hex(" "))
print("CP949 바이트:", cp949_bytes.hex(" "))

# 잘못된 디코딩: UTF-8 바이트를 CP949로 해석
print("오류 디코딩:", utf8_bytes.decode("cp949", errors="replace"))
```

```text
UTF-8 바이트: ec 95 88 eb 85 95
CP949 바이트: be c8 b3 e7
오류 디코딩: 븞뀞
```

> [!WARNING]
> CP949 파일에서 정규식을 돌릴 때 `errors="ignore"`로 조용히 깨진 바이트를 버리면, 데이터 유실을 눈치채지 못한 채 잘못된 통계를 낼 수 있습니다. 파이프라인 입구에서는 `errors="strict"`를 기본으로 삼아 인코딩 불일치를 즉시 탐지하거나, 불가피하게 치환해야 할 때는 `errors="replace"`와 함께 경고 로그를 남기세요.

---

## 17.2 BOM(Byte Order Mark): 보이지 않는 3바이트의 함정

**BOM(Byte Order Mark)**은 원래 UTF-16/UTF-32에서 바이트 순서(엔디언)를 알리기 위해 파일 맨 앞에 붙이는 특수 문자(`U+FEFF`)입니다. 그런데 Microsoft Excel이나 Windows 메모장은 UTF-8 파일에도 `EF BB BF`라는 3바이트를 붙여 저장하는 경우가 많습니다.

UTF-8에서 BOM이 일으키는 대표적인 버그는 다음과 같습니다.

1. **정규식 앵커 실패**: `^id,`가 첫 줄의 `\ufeffid,`와 매칭되지 않습니다.
2. **CSV 헤더 불일치**: `row["id"]`에서 `KeyError: 'id'` 발생(실제 키는 `'\ufeffid'`).
3. **JSON 파싱 실패**: `json.loads()`가 `Unexpected UTF-8 BOM` 오류를 발생시킵니다.
4. **셸 스크립트 실행 실패**: `#!/usr/bin/env python3` 앞에 BOM이 붙어 커널이 인터프리터를 찾지 못합니다.

### BOM 탐지 및 제거 방법 (Python & CLI)

Python에서는 `"utf-8"` 대신 **`"utf-8-sig"`** 인코딩을 사용하면, 읽기 시 선두 BOM이 있으면 자동으로 제거하고 없으면 그대로 통과시킵니다.

```python
import codecs
import io
import csv
import re

bom_bytes = codecs.BOM_UTF8 + "id,name\n1,홍길동\n".encode("utf-8")

# 일반 utf-8로 읽으면 \ufeff가 남아 앵커와 헤더가 깨짐
bad_text = bom_bytes.decode("utf-8")
print("utf-8 첫 줄 repr:", repr(bad_text.splitlines()[0]))
print("^id 매칭:", bool(re.match(r"^id,", bad_text)))

# utf-8-sig로 읽으면 BOM이 자동으로 제거됨
good_text = bom_bytes.decode("utf-8-sig")
print("utf-8-sig 첫 줄 repr:", repr(good_text.splitlines()[0]))
print("^id 매칭:", bool(re.match(r"^id,", good_text)))

rows = list(csv.DictReader(io.StringIO(good_text)))
print("CSV DictReader:", rows)
```

```text
utf-8 첫 줄 repr: '\ufeffid,name'
^id 매칭: False
utf-8-sig 첫 줄 repr: 'id,name'
^id 매칭: True
CSV DictReader: [{'id': '1', 'name': '홍길동'}]
```

CLI에서 파일의 BOM 여부를 확인하고 제거하는 명령어는 다음과 같습니다.

```bash
# 파일 인코딩 및 BOM 여부 빠르게 확인
file report.csv
# 예시 출력: report.csv: Unicode text, UTF-8 (with BOM) text, with CRLF line terminators

# 처음 3바이트가 ef bb bf인지 16진수로 확인
head -c 3 report.csv | od -An -tx1

# GNU sed로 선두 BOM 제거 (다른 줄은 건드리지 않음)
sed -i '1s/^\xEF\xBB\xBF//' report.csv

# Python 한 줄로 안전하게 BOM 제거 + CRLF를 LF로 변환
python3 -c "import sys; p=sys.argv[1]; t=open(p,encoding='utf-8-sig').read(); open(p,'w',encoding='utf-8',newline='\n').write(t)" report.csv
```

> [!TIP]
> 반대로 **한국어 Excel에서 바로 더블 클릭해 열어야 하는 CSV**를 생성할 때는 Python에서 `encoding="utf-8-sig"`로 저장하면 Excel이 한글을 깨짐 없이 UTF-8로 자동 인식합니다. 즉, **"읽을 때는 `utf-8-sig`, API·리눅스용으로 쓸 때는 `utf-8`, Excel 배포용 CSV를 쓸 때는 `utf-8-sig`"**가 실무 공식입니다.

---

## 17.3 유니코드 정규화: NFC vs NFD (한글 자모 분리 문제)

유니코드에서는 똑같이 `"가"`로 보이는 글자를 두 가지 방식으로 표현할 수 있습니다.

- **NFC (Normalization Form C, 완성형 조합)**: `가` → `U+AC00` (1개의 코드 포인트)
- **NFD (Normalization Form D, 조합형 분해)**: `가` → `U+1100` (`ᄀ` 초성) + `U+1161` (`ᅡ` 중성) (2개의 코드 포인트)

Windows와 Linux는 기본적으로 **NFC**를 사용하지만, **macOS(HFS+/APFS 파일 시스템)**에서 생성된 파일명이나 ZIP 압축을 푼 파일명은 **NFD**로 저장되는 경우가 흔합니다.

```python
import re
import unicodedata

nfc = unicodedata.normalize("NFC", "한글")
nfd = unicodedata.normalize("NFD", "한글")

print(f"NFC: {nfc!r} | len={len(nfc)} | {[hex(ord(c)) for c in nfc]}")
print(f"NFD: {nfd!r} | len={len(nfd)} | {[hex(ord(c)) for c in nfd]}")
print("nfc == nfd ?", nfc == nfd)

pattern = re.compile(r"[가-힣]+")
print("NFC 매칭:", pattern.findall(nfc))
print("NFD 매칭:", pattern.findall(nfd))

# NFC로 정규화 후 매칭
fixed = unicodedata.normalize("NFC", nfd)
print("정규화 후 매칭:", pattern.findall(fixed))
```

```text
NFC: '한글' | len=2 | ['0xd55c', '0xae00']
NFD: '한글' | len=6 | ['0x1112', '0x1161', '0x11ab', '0x1100', '0x1173', '0x11af']
nfc == nfd ? False
NFC 매칭: ['한글']
NFD 매칭: []
정규화 후 매칭: ['한글']
```

`len(nfd)`가 `2`가 아니라 `6`이고, `[가-힣]+` 정규식이 **빈 리스트 `[]`**를 반환하는 것을 확인할 수 있습니다. macOS 사용자가 올린 PDF·이미지 파일명을 리눅스 서버에서 정규식으로 검색·분류할 때 반드시 `unicodedata.normalize("NFC", text)`를 먼저 호출해야 하는 이유입니다.

### NFKC / NFKD (호환 정규화)

검색 엔진이나 사용자 입력 정규화에서는 **NFKC**도 매우 유용합니다. NFKC는 전각 영숫자(`ＡＢＣ１２３`), 원문자(`①`), 위첨자(`²`), 합자(`ﬁ`) 같은 호환 문자를 일반 문자로 통합해 줍니다.

| 입력 문자 | NFC 결과 | NFKC 결과 | 비고 |
| :--- | :--- | :--- | :--- |
| `한글` (NFD) | `한글` | `한글` | 자모 조합 |
| `ＡＢＣ１２３` (전각) | `ＡＢＣ１２３` | `ABC123` | 반각 영숫자로 통일 |
| `ﬁle` (합자 U+FB01) | `ﬁle` | `file` | 영문 검색 정확도 향상 |
| `㈜한국` (기호) | `㈜한국` | `(주)한국` | 법인명 표기 통합 |
| `m²` (위첨자) | `m²` | `m2` | 의미 손실 가능성 주의! |

> [!CAUTION]
> NFKC는 `m²`를 `m2`로, `½`을 `1/2`로 바꿉니다. 원본 문서를 영구 덮어쓰는 저장 단계에는 **NFC**를 쓰고, **검색 색인·중복 탐지·비교 키 생성** 단계에서만 **NFKC**를 선택적으로 사용하세요.

---

## 17.4 실무 인코딩 변환 및 안전한 파일 읽기 패턴

레거시 시스템에서 받은 파일이 UTF-8인지 CP949인지 확실하지 않을 때는 **우선 `utf-8-sig`로 엄격하게(`strict`) 시도하고, 실패하면 `cp949`로 폴백(fallback)**하는 전략이 한국어 실무에서 가장 빠르고 정확합니다.

```python
import unicodedata
from pathlib import Path

def read_text_safely(path: str | Path) -> tuple[str, str]:
    raw = Path(path).read_bytes()
    for enc in ("utf-8-sig", "cp949", "euc-kr"):
        try:
            text = raw.decode(enc)
            # 줄바꿈 통일 및 한글 NFC 정규화
            text = text.replace("\r\n", "\n").replace("\r", "\n")
            text = unicodedata.normalize("NFC", text)
            return text, enc
        except UnicodeDecodeError:
            continue
    raise ValueError(f"지원하는 인코딩으로 디코딩할 수 없습니다: {path}")
```

대량 파일을 CLI에서 일괄 변환할 때는 `iconv`가 가장 빠릅니다.

```bash
# CP949 파일을 UTF-8로 변환
iconv -f CP949 -t UTF-8 legacy_data.csv > utf8_data.csv

# 변환 불가능한 바이트를 무시하지 않고 위치 파악 시에는 -c 옵션 없이 실행
iconv -f EUC-KR -t UTF-8 old.log -o new.log
```

인코딩을 전혀 짐작할 수 없는 다국어 파일이라면 `charset-normalizer` 패키지의 `from_path()` 함수를 활용해 추정 인코딩과 신뢰도를 확인할 수 있습니다.

---

## 17.5 텍스트 처리 전처리 체크리스트

정규 표현식을 적용하기 전에 파이프라인 입구에서 다음 4단계를 고정해 두면 인코딩 관련 버그의 95%를 예방할 수 있습니다.

```mermaid
flowchart LR
    A[원본 바이트 스트림] --> B[1. 인코딩 디코딩<br/>utf-8-sig 우선, cp949 폴백]
    B --> C[2. 개행 문자 통일<br/>CRLF/CR → LF]
    C --> D[3. 유니코드 정규화<br/>NFC 통일]
    D --> E[4. 정규식 매칭·파싱<br/>안정적인 ^, $, 가-힣 동작]
```

1. **BOM 제거**: `utf-8-sig`로 읽기
2. **개행 통일**: `\r\n`을 `\n`으로 변환하여 `$` 앵커와 `grep` 오류 방지
3. **유니코드 NFC 정규화**: macOS 유래 자모 분리 한글 방지
4. **전용 파서/정규식 적용**: 정규화된 깔끔한 텍스트에 대해 매칭 수행

---

## 요약

- 한글 깨짐(모지바케)은 UTF-8과 CP949/EUC-KR 사이의 잘못된 디코딩에서 발생하며, `errors="ignore"`로 조용히 덮어두면 데이터 유실로 이어집니다.
- UTF-8 BOM(`EF BB BF`)은 정규식의 `^` 앵커, CSV 헤더 키, JSON 파싱을 망가뜨립니다. Python에서는 읽을 때 `utf-8-sig`를 사용하고, CLI에서는 `sed`나 `file` 명령으로 확인·제거합니다.
- macOS 파일명의 한글은 NFD(자모 분리) 상태인 경우가 많아 `[가-힣]+` 정규식에 걸리지 않습니다. 검색·매칭 전에 `unicodedata.normalize("NFC", text)`를 수행하세요.
- `NFKC`는 전각·합자·원문자를 통합해 검색 품질을 높이지만 `m² → m2` 같은 의미 변화를 일으킬 수 있으므로 비교·색인 용도로만 제한해 사용합니다.

## 연습문제

1. 임의의 문자열 `"2026_보고서_가나다.pdf"`를 NFD로 변환한 뒤 파일명으로 저장하지 않고 메모리상에서 `r"[가-힣]+\.pdf$"`로 매칭해 실패를 재현하고, NFC 정규화로 해결해 보세요.
2. `report.csv` 파일 앞에 BOM(`codecs.BOM_UTF8`)이 있는지 확인하고, 있다면 제거한 뒤 결과를 새 파일로 저장하는 CLI용 Python 스크립트를 작성해 보세요.
3. `"ＡＢＣ-①호점 ㈜샘플"` 문자열에 각각 `NFC`와 `NFKC`를 적용했을 때 결과를 출력하고, 상호명 중복 제거 시스템에서 어떤 정규화 방식을 써야 할지 근거를 적어 보세요.
4. 디렉터리 내의 모든 `.txt`/`.csv` 파일을 순회하며 인코딩(`utf-8-sig`/`cp949`/`euc-kr`)과 NFD 한글 포함 여부를 리포트하는 점검 스크립트를 작성해 보세요.

[◀ 이전: CSV, JSON, 로그 파싱 실무](ch16-CSV_JSON_로그파싱실무.md) | [📖 목차](00-목차.md) | [다음: 실전 웹 서버 로그 분석 파이프라인 프로젝트 ▶](ch18-실전웹서버로그분석파이프라인프로젝트.md)
