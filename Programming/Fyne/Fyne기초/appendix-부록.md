# 부록. Fyne 빠른 참조

📖 [◀ 이전: 18장. 실전 프로젝트: 마크다운 메모장](ch18-실전프로젝트마크다운메모장.md) | [목차](00-목차.md)

---

Fyne(v2.5+, Go 1.22+)으로 크로스플랫폼 GUI 앱을 개발할 때 자주 찾아보는 핵심 컨테이너, 위젯, 데이터 바인딩, `FyneApp.toml` 설정, 그리고 CGO·폰트 오류 해결법을 한눈에 볼 수 있도록 정리했습니다.

---

## A. 핵심 컨테이너(Container) 요약표

| 컨테이너 생성 함수 | 배치 방식 | 대표적인 사용처 |
| :--- | :--- | :--- |
| `container.NewVBox(objs...)` | 세로로 순차 적층 (최소 높이 유지) | 설정 폼, 버튼 목록, 세로 패널 |
| `container.NewHBox(objs...)` | 가로로 순차 배치 (최소 너비 유지) | 툴바, 버튼 그룹, 상태 바 |
| `container.NewBorder(top, bottom, left, right, center)` | 가장자리 고정, 중앙 영역 남은 공간 확장 | 메인 앱 셸(헤더·푸터·사이드바·본문) |
| `container.NewGridWithColumns(n, objs...)` | `n`열 균등 격자 배치 | 계산기 키패드, 카드 목록 |
| `container.NewGridWithRows(n, objs...)` | `n`행 균등 격자 배치 | 고정 행 대시보드 |
| `container.NewGridWrap(size, objs...)` | 고정 셀 크기로 자동 줄바꿈 격자 | 이미지 썸네일 갤러리 |
| `container.NewCenter(objs...)` | 자식 요소를 가로·세로 중앙 정렬 | 빈 화면 안내, 로딩 스피너 |
| `container.NewMax(objs...)` | 모든 자식을 겹쳐 최대 크기로 확장 | 배경 사각형 + 전경 텍스트 |
| `container.NewStack(objs...)` | `NewMax`와 동일(v2.4+ 권장 명칭) | 레이어 겹치기, 배지 |
| `container.NewPadded(objs...)` | 테마 기본 패딩만큼 여백 추가 | 창 외곽 여백, 카드 내부 여백 |
| `container.NewScroll(obj)` | 내용이 넘칠 때 가로/세로 스크롤 | 긴 문서, 설정 화면 |
| `container.NewVScroll(obj)` / `NewHScroll(obj)` | 세로/가로 단방향 스크롤 | 마크다운 미리보기, 로그 뷰 |
| `container.NewHSplit(left, right)` / `NewVSplit(top, bottom)` | 드래그로 비율 조절 가능한 분할 창 | IDE, 파일 탐색기, 메모장 |
| `container.NewAppTabs(tabs...)` | 탭 전환 인터페이스 | 환경 설정 탭, 다중 문서 |

---

## B. 핵심 위젯(Widget) 요약표

| 위젯 생성 함수 | 주요 역할 | 핵심 콜백 / 메서드 |
| :--- | :--- | :--- |
| `widget.NewLabel(text)` | 단순 텍스트 표시 | `SetText(s)`, `Wrapping` |
| `widget.NewButton(label, tapped)` | 클릭 액션 버튼 | `Importance`, `Disable()`, `Enable()` |
| `widget.NewButtonWithIcon(label, icon, tapped)` | 아이콘 포함 버튼 | `SetIcon(res)`, `SetText(s)` |
| `widget.NewEntry()` | 한 줄 텍스트 입력 | `OnChanged`, `OnSubmitted`, `Validator` |
| `widget.NewPasswordEntry()` | 마스킹된 비밀번호 입력 | `OnChanged`, `OnSubmitted` |
| `widget.NewMultiLineEntry()` | 여러 줄 텍스트 편집기 | `SetMinRowsVisible(n)`, `Wrapping` |
| `widget.NewCheck(label, changed)` | 체크박스 (불리언) | `SetChecked(b)`, `Checked` |
| `widget.NewRadioGroup(opts, changed)` | 단일 선택 라디오 버튼 | `SetSelected(s)`, `Horizontal` |
| `widget.NewSelect(opts, changed)` | 드롭다운 선택 상자 | `SetSelected(s)`, `PlaceHolder` |
| `widget.NewSlider(min, max)` | 범위 수치 슬라이더 | `Step`, `SetValue(v)`, `OnChanged` |
| `widget.NewProgressBar()` / `Infinite()` | 진행률 표시 막대 | `SetValue(0.0~1.0)`, `Start()`, `Stop()` |
| `widget.NewRichTextFromMarkdown(md)` | 마크다운 렌더링 뷰 | `ParseMarkdown(md)`, `Wrapping` |
| `widget.NewList(len, create, update)` | 대량 목록 가상화 위젯 | `OnSelected`, `Select(id)`, `Refresh()` |
| `widget.NewTable(len, create, update)` | 대량 2D 표 가상화 위젯 | `SetColumnWidth(col, w)`, `OnSelected` |
| `widget.NewTree(childUIDs, isBranch, create, update)` | 계층형 트리 뷰 | `OpenBranch(id)`, `CloseBranch(id)` |
| `widget.NewToolbar(items...)` | 상단 아이콘 도구 막대 | `NewToolbarAction`, `NewToolbarSpacer` |
| `widget.NewCard(title, sub, content)` | 제목·부제·내용 카드 UI | `SetContent(obj)`, `SetImage(img)` |
| `widget.NewAccordion(items...)` | 접기/펼치기 패널 | `Open(idx)`, `Close(idx)` |

---

## C. 데이터 바인딩(`binding`) 요약표

`fyne.io/fyne/v2/data/binding` 패키지의 주요 타입과 위젯 연결 함수입니다.

| 생성 함수 | 대응 자료형 | 연결 위젯 생성자 / 메서드 |
| :--- | :--- | :--- |
| `binding.NewString()` | `string` | `widget.NewLabelWithData`, `widget.NewEntryWithData` |
| `binding.BindString(&s)` | `*string` | `Reload()`로 외부 변수 변경 반영 |
| `binding.NewInt()` / `BindInt(&i)` | `int` | `binding.IntToString(bi)`로 변환 후 `Label`/`Entry` |
| `binding.NewFloat()` / `BindFloat(&f)` | `float64` | `widget.NewSliderWithData`, `widget.NewProgressBarWithData` |
| `binding.NewBool()` / `BindBool(&b)` | `bool` | `widget.NewCheckWithData` |
| `binding.NewStringList()` | `[]string` | `widget.NewListWithData` |
| `binding.BindStruct(&st)` | 구조체 포인터 | `bs.GetValue("Field")`, `bs.SetValue("Field", v)` |
| `binding.BindPreferenceString(k, p)` | `Preferences` 연동 | 앱 재실행 시 자동 복원되는 문자열 |
| `binding.BindPreferenceBool(k, p)` | `Preferences` 연동 | 앱 재실행 시 자동 복원되는 불리언 |
| `binding.BindPreferenceFloat(k, p)` | `Preferences` 연동 | 앱 재실행 시 자동 복원되는 실수 |
| `binding.NewDataListener(fn)` | 공통 리스너 | `data.AddListener(l)` / `data.RemoveListener(l)` |

> **참고**: `binding` 객체의 `Set()` 메서드는 내부적으로 스레드 안전하게 UI 갱신을 예약하므로, 고루틴에서 상태를 안전하게 UI에 전달하는 간단한 수단으로 유용합니다.

---

## D. 표준 대화상자(`dialog`) 및 테마·단축키 빠른 참조

### 표준 대화상자 (`fyne.io/fyne/v2/dialog`)

| 함수 | 용도 |
| :--- | :--- |
| `dialog.ShowInformation(title, msg, win)` | 단순 안내 팝업 |
| `dialog.ShowError(err, win)` | 에러 객체(`error`) 표시 |
| `dialog.ShowConfirm(title, msg, cb, win)` | 예/아니오 확인 (`cb(ok bool)`) |
| `dialog.ShowForm(title, ok, cancel, items, cb, win)` | 다중 입력 폼 대화상자 |
| `dialog.ShowFileOpen(cb, win)` / `ShowFileSave(cb, win)` | 파일 열기/저장 (`URIReadCloser` / `URIWriteCloser`) |
| `dialog.ShowFolderOpen(cb, win)` | 폴더 선택 (`fyne.ListableURI`) |
| `dialog.NewCustomConfirm(...)` | 커스텀 `CanvasObject`가 담긴 확인 대화상자 |

### 자주 쓰는 단축키 수정자(`fyne.KeyModifier`)

| 상수 | 설명 |
| :--- | :--- |
| `fyne.KeyModifierShortcutDefault` | Windows/Linux는 `Ctrl`, macOS는 `Cmd` 자동 매핑 (권장) |
| `fyne.KeyModifierControl` | `Ctrl` 키 |
| `fyne.KeyModifierSuper` | macOS `Cmd` / Windows `Win` 키 |
| `fyne.KeyModifierShift` | `Shift` 키 |
| `fyne.KeyModifierAlt` | `Alt` / `Option` 키 |

### 자주 쓰는 내장 아이콘 (`fyne.io/fyne/v2/theme`)

- 문서/편집: `theme.DocumentCreateIcon()`, `theme.DocumentSaveIcon()`, `theme.ContentCopyIcon()`, `theme.ContentPasteIcon()`, `theme.DeleteIcon()`
- 탐색/파일: `theme.FolderOpenIcon()`, `theme.FileTextIcon()`, `theme.HomeIcon()`, `theme.SearchIcon()`, `theme.NavigateBackIcon()`
- 상태/설정: `theme.InfoIcon()`, `theme.WarningIcon()`, `theme.ErrorIcon()`, `theme.ConfirmIcon()`, `theme.SettingsIcon()`
- 미디어/실행: `theme.MediaPlayIcon()`, `theme.MediaPauseIcon()`, `theme.MediaStopIcon()`, `theme.ViewRefreshIcon()`

---

## E. `FyneApp.toml` 설정 예시

프로젝트 루트 디렉터리에 배치하여 `fyne package` 및 `fyne release` 실행 시 자동으로 읽히는 메타데이터 파일입니다.

```toml
Website = "https://example.com/myapp"

[Details]
  Icon = "assets/Icon.png"          # 1024x1024 정사각형 PNG 권장
  Name = "MyFyneApp"                # 앱 표시 이름
  ID = "com.example.myfyneapp"      # 고유 리버스 도메인 ID
  Version = "1.0.0"                 # 시맨틱 버전
  Build = 1                         # 빌드 번호 (릴리스마다 1 증가)

[Development]
  HelperText = "개발용 로컬 빌드"

[Release]
  HelperText = "배포용 릴리스 빌드"

[LinuxAndBSD]
  GenericName = "Utility"
  Categories = ["Utility", "Office"]
  Comment = "Fyne 기반 크로스플랫폼 유틸리티"
  Keywords = ["go", "fyne", "gui"]

[Languages]
  Support = ["ko", "en"]
```

---

## F. 자주 겪는 CGO·폰트·빌드 오류 해결표

| 증상 / 오류 메시지 | 주요 원인 | 해결 방법 |
| :--- | :--- | :--- |
| `cgo: C compiler "gcc" not found` | Windows/Linux에 C 컴파일러 미설치 | Windows는 MSYS2(MinGW-w64) 또는 TDM-GCC 설치 후 `PATH` 등록, Linux는 `sudo apt install gcc` |
| `build constraints exclude all Go files` | `CGO_ENABLED=0` 환경 변수 설정됨 | `go env -w CGO_ENABLED=1`로 CGO 활성화 |
| `Package gl was not found` / `X11/Xlib.h: No such file` | Linux 그래픽 개발 헤더 누락 | Ubuntu/Debian: `sudo apt install libgl1-mesa-dev xorg-dev libxkbcommon-dev` |
| `fatal error: 'Cocoa/Cocoa.h' file not found` | macOS Xcode Command Line Tools 누락 | 터미널에서 `xcode-select --install` 실행 |
| 한글이 `□□□`(두부)로 깨져서 표시됨 | 기본 내장 폰트에 한글 글리프 없음 | 7장/18장처럼 `go:embed`로 한글 `.ttf`를 임베드하고 커스텀 `fyne.Theme`의 `Font()`에서 반환 |
| Windows 실행 시 검은 콘솔 창이 함께 뜸 | 기본 콘솔 서브시스템으로 빌드됨 | `go build -ldflags="-H=windowsgui" .` 또는 `fyne package -os windows` 사용 |
| `Preferences`/`Storage` 저장 실패 또는 경고 로그 | `app.New()`로 ID 없이 앱 생성 | `app.NewWithID("com.example.myapp")`으로 변경 |
| 고루틴 실행 후 간헐적 패닉 또는 화면 미갱신 | 백그라운드 고루틴에서 위젯 직접 수정 | UI 갱신 코드를 `fyne.Do(func() { ... })`로 감싸기 (Fyne v2.6+) |
| `fyne: command not found` | `GOPATH/bin`이 `PATH`에 없음 | `go install fyne.io/tools/cmd/fyne@latest` 실행 후 `~/go/bin`을 `PATH`에 추가 |
| SQLite `database is locked` 오류 | 다중 고루틴 동시 쓰기 충돌 | `db.SetMaxOpenConns(1)` 설정 또는 `PRAGMA journal_mode=WAL;` 활성화 |

---

## G. 유용한 명령어 치트시트

```bash
# Fyne 최신 버전 설치/업데이트
go get fyne.io/fyne/v2@latest

# Fyne CLI 도구 설치
go install fyne.io/tools/cmd/fyne@latest

# 환경 진단 (CGO, GCC, Go 버전 확인)
fyne env

# 리소스 번들링 (단일 Go 파일로 임베드)
fyne bundle -o bundled.go assets/Icon.png

# 헤드리스 UI 테스트 실행
go test -v ./...

# Windows 콘솔 창 숨김 빌드
go build -ldflags="-H=windowsgui" -o MyApp.exe .

# OS별 네이티브 패키지 생성
fyne package -os windows
fyne package -os darwin
fyne package -os linux
```

---

📖 [◀ 이전: 18장. 실전 프로젝트: 마크다운 메모장](ch18-실전프로젝트마크다운메모장.md) | [목차](00-목차.md)
