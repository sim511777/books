# 1장. Godot 엔진 개요와 에디터 입문

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 노드와 씬 시스템 ▶](ch02-노드와씬_시스템.md)

---

## 학습 목표

- Godot 엔진의 철학과 다른 엔진과의 차이를 설명한다.
- Godot 4.3+ 를 설치하고 프로젝트 매니저와 에디터 구성을 이해한다.
- 렌더러(Forward+, Mobile, Compatibility)의 차이를 알고 알맞게 선택한다.
- 첫 프로젝트를 만들고 "Hello, Godot" 를 실행한다.
- 프로젝트 폴더 구조와 `project.godot` 설정 파일을 읽는다.

## 1.1 Godot 은 무엇인가

Godot 은 2014 년에 공개된 MIT 라이선스 오픈소스 게임 엔진입니다. 비영리 단체(Godot Foundation)가 후원금으로 운영하며, 로열티나 수수료가 없습니다. 만든 게임의 소스를 공개할 의무도 없습니다.

### 핵심 철학

| 철학 | 설명 |
|------|------|
| 노드 중심 | 모든 것이 노드(Node)이고, 노드를 트리로 조합한 것이 씬(Scene) |
| 씬은 재사용 단위 | 캐릭터, 총알, 레벨, UI 모두 씬이며 다른 씬에 포함(인스턴싱)할 수 있음 |
| 통합 에디터 | 에디터 자체가 Godot 으로 만들어져 있어 가볍고 확장 가능 |
| 2D 는 진짜 2D | 2D 가 3D 의 특수 케이스가 아니라 픽셀 단위의 별도 엔진 경로를 가짐 |
| 가벼움 | 단일 실행 파일, 설치 불필요, 프로젝트 폴더 = 게임 |

### 다른 엔진과의 대략적 비교

| 항목 | Godot 4 | Unity | Unreal Engine 5 |
|------|---------|-------|-----------------|
| 라이선스 | MIT | 상용(구독/정책 변동) | 로열티 조건부 |
| 에디터 크기 | 약 100~150MB | 수 GB | 수십 GB |
| 주 언어 | GDScript, C# | C# | C++, Blueprint |
| 2D 지원 | 매우 강함 | 강함 | 상대적으로 약함 |
| 3D 고급 그래픽 | 중상 | 상 | 최상 |
| 구조 단위 | Node / Scene | GameObject / Prefab | Actor / Blueprint |

> [!NOTE]
> 엔진 선택은 우열이 아니라 적합성의 문제입니다. 2D 게임, 중소형 3D, 게임잼, 프로토타입, 교육 용도에는 Godot 이 특히 좋은 선택입니다.

### Godot 4 에서 달라진 점 (3.x 대비)

- 렌더러가 Vulkan 기반으로 재작성되었습니다(Forward+, Mobile). 구형 하드웨어를 위한 Compatibility(OpenGL) 도 제공됩니다.
- GDScript 2.0: 정적 타입 강화, 람다, `await`, `@export` 어노테이션.
- 물리 엔진 노드 이름 변경: `KinematicBody2D` → `CharacterBody2D`, `Spatial` → `Node3D`.
- 시그널이 일급 객체(`Signal`)가 되어 `button.pressed.connect(_on_pressed)` 형태로 사용합니다.
- 4.3 에서 `TileMap` 노드가 `TileMapLayer` 로 대체되기 시작했습니다.

## 1.2 설치

### 다운로드

공식 사이트(godotengine.org)의 Download 메뉴에서 **Godot Engine - Standard(GDScript 버전)** 을 받습니다. 이 책은 .NET 버전이 아닌 Standard 버전을 기준으로 합니다(.NET 은 16장에서 설명).

```bash
# Windows 에서 winget 으로 설치
winget install GodotEngine.GodotEngine

# macOS 에서 Homebrew 로 설치
brew install --cask godot

# Linux (Flatpak)
flatpak install flathub org.godotengine.Godot
```

압축을 풀면 실행 파일 하나가 나오며 설치 과정이 없습니다. 이 파일을 원하는 폴더에 두고 바로 실행합니다.

### 버전 선택 지침

| 상황 | 권장 |
|------|------|
| 학습, 신규 프로젝트 | 최신 안정판(4.3 이상) |
| 진행 중인 프로젝트 | 프로젝트 시작 버전 유지, 마이너 업그레이드는 신중히 |
| 최신 기능 시험 | dev / beta 는 별도 폴더에, 프로젝트 복사본으로만 |

> [!WARNING]
> 에디터 버전을 올리면 프로젝트 파일이 새 형식으로 저장되어 이전 버전에서 열리지 않을 수 있습니다. 업그레이드 전에 반드시 Git 커밋 또는 백업을 하세요.

## 1.3 프로젝트 매니저

Godot 을 실행하면 프로젝트 매니저가 열립니다.

| 버튼 | 기능 |
|------|------|
| 새 프로젝트 | 폴더, 렌더러, 버전 관리(Git) 선택 후 생성 |
| 가져오기 | 기존 `project.godot` 이 있는 폴더 열기 |
| 복제 | 프로젝트 복사본 만들기 |
| 에셋 라이브러리 | 공식 에셋 템플릿과 데모 내려받기 |

### 렌더러 선택

| 렌더러 | 백엔드 | 특징 | 권장 대상 |
|--------|--------|------|-----------|
| Forward+ | Vulkan/D3D12/Metal | 모든 기능, 데스크톱 고품질 | PC 3D 게임 |
| Mobile | Vulkan/D3D12/Metal | 모바일 최적화, 일부 기능 제한 | 모바일 3D |
| Compatibility | OpenGL 3.3 / GLES3 / WebGL2 | 가장 넓은 호환성, 기능 적음 | 2D, 웹, 구형 기기 |

> [!TIP]
> 2D 게임이고 웹 내보내기를 고려한다면 Compatibility 로 시작하세요. 렌더러는 나중에 프로젝트 설정에서 바꿀 수 있지만 3D 머티리얼 표현이 조금 달라질 수 있습니다.

### 첫 프로젝트 만들기

1. **새 프로젝트** 클릭
2. 프로젝트 이름: `hello_godot`
3. 경로: 영어/숫자 위주의 경로 권장(한글 경로도 동작하지만 외부 도구와의 호환을 위해)
4. 렌더러: Compatibility 또는 Forward+
5. 버전 관리 메타데이터: Git
6. **생성 및 편집**

## 1.4 에디터 둘러보기

에디터는 다음 영역으로 구성됩니다.

```text
+------------------------------------------------------------+
| 메뉴 | [ 2D | 3D | 스크립트 | 에셋 라이브러리 ]  | ▶ ⏸ ⏹ 렌더러 |
+----------+---------------------------------+---------------+
| 씬 독    |                                 | 인스펙터      |
| (노드    |        메인 뷰포트              | (선택 노드의  |
|  트리)   |   (2D/3D 작업 영역)             |  속성)        |
+----------+                                 | 노드 독       |
| 파일시스템|                                | (시그널/그룹) |
+----------+---------------------------------+---------------+
| 출력 | 디버거 | 오디오 | 애니메이션 | 셰이더 에디터 등       |
+------------------------------------------------------------+
```

### 주요 패널

| 패널 | 역할 |
|------|------|
| 씬(Scene) 독 | 현재 씬의 노드 트리를 보고 편집 |
| 파일시스템(FileSystem) 독 | `res://` 아래 프로젝트 파일 관리 |
| 인스펙터(Inspector) | 선택한 노드/리소스의 속성 편집 |
| 노드(Node) 독 | 선택한 노드의 시그널과 그룹 관리 |
| 출력(Output) | `print()` 결과와 로그 |
| 디버거(Debugger) | 오류, 스택, 프로파일러, 모니터 |

### 상단 작업 공간(워크스페이스)

- **2D**: 픽셀 좌표 기반의 2D 편집. 마우스 휠 줌, 가운데 버튼 드래그로 이동.
- **3D**: 유니티와 유사한 3D 뷰. 우클릭 + WASD 로 비행 이동.
- **스크립트**: 내장 코드 에디터(자동완성, 디버깅, 도움말).
- **AssetLib**: 커뮤니티 에셋 검색.

### 필수 단축키

| 단축키 | 동작 |
|--------|------|
| `F5` | 프로젝트 실행 |
| `F6` | 현재 씬 실행 |
| `F7` | 일시 정지 |
| `F8` | 중지 |
| `Ctrl+S` | 씬 저장 |
| `Ctrl+Shift+S` | 모든 씬 저장 |
| `Ctrl+A` | 노드 추가 |
| `Ctrl+Shift+A` | 자식 노드 추가 (환경에 따라 다를 수 있음) |
| `F1` | 도움말 검색 |
| `Ctrl+D` | 노드 복제 |
| `Q / W / E / R` | 선택 / 이동 / 회전 / 크기 도구 |

> [!TIP]
> 코드 에디터에서 클래스 이름을 `Ctrl+클릭` 하면 내장 문서로 이동합니다. 오프라인에서도 모든 API 를 볼 수 있다는 것은 Godot 의 큰 장점입니다.

## 1.5 첫 번째 씬과 스크립트

### 씬 만들기

1. 씬 독에서 **2D 씬**(Node2D 루트)을 선택합니다.
2. 루트 노드를 `Main` 으로 이름 변경(F2)합니다.
3. `Ctrl+A` → `Label` 노드를 자식으로 추가합니다.
4. 인스펙터에서 `Text` 를 `안녕, Godot!` 로 입력합니다.
5. `Ctrl+S` 로 `res://main.tscn` 으로 저장합니다.
6. `F5` 를 누르면 메인 씬을 지정하라는 대화상자가 나옵니다. **현재 씬 선택** 을 누르세요.

### 스크립트 붙이기

`Main` 노드를 선택하고 스크립트 아이콘(두루마리 + 플러스)을 눌러 `res://main.gd` 를 만듭니다.

```gdscript
extends Node2D

@onready var label: Label = $Label

func _ready() -> void:
	print("Hello, Godot! 엔진 버전: ", Engine.get_version_info()["string"])
	label.text = "안녕, Godot %s!" % Engine.get_version_info()["string"]
```

실행하면 출력 패널에 다음과 같이 표시됩니다.

```text
Godot Engine v4.3.stable.official.77dcf97d8 - https://godotengine.org
Vulkan 1.3.260 - Forward+ - Using Device #0: NVIDIA - NVIDIA GeForce RTX 3060

Hello, Godot! 엔진 버전: 4.3.stable.official
```

### 코드 설명

| 코드 | 의미 |
|------|------|
| `extends Node2D` | 이 스크립트는 Node2D 의 기능을 상속 |
| `@onready` | 노드가 준비(`_ready`)되는 시점에 변수 초기화 |
| `$Label` | 자식 노드 `Label` 을 가져오는 단축 표기 (`get_node("Label")`) |
| `-> void` | 반환값 없음을 명시 (정적 타입) |
| `_ready()` | 노드와 모든 자식이 트리에 들어온 직후 한 번 호출 |

> [!NOTE]
> GDScript 는 들여쓰기로 블록을 구분합니다. Godot 에디터의 기본 들여쓰기는 **탭** 입니다. 탭과 공백을 섞으면 파싱 오류가 납니다.

## 1.6 프로젝트 구조

생성된 프로젝트 폴더는 다음과 같습니다.

```text
hello_godot/
├── .godot/              # 에디터 캐시 (Git 에 올리지 않음)
├── .gitignore
├── .gitattributes
├── icon.svg             # 기본 아이콘
├── main.tscn            # 씬 파일 (텍스트)
├── main.gd              # 스크립트
└── project.godot        # 프로젝트 설정
```

### res:// 와 user://

| 경로 | 설명 |
|------|------|
| `res://` | 프로젝트 루트. 읽기 전용으로 취급(내보낸 뒤에는 패키지 내부) |
| `user://` | 사용자별 쓰기 가능한 데이터 폴더. 저장 파일, 설정 용도 |
| `uid://` | 4.x 에서 도입된 리소스 고유 ID. 파일을 옮겨도 참조 유지 |

`user://` 의 실제 위치는 에디터 메뉴 **프로젝트 → 사용자 데이터 폴더 열기** 로 확인합니다.

### project.godot 읽기

`project.godot` 은 INI 형태의 텍스트 파일입니다.

```ini
; Engine configuration file.
config_version=5

[application]

config/name="hello_godot"
run/main_scene="res://main.tscn"
config/features=PackedStringArray("4.3", "Forward Plus")
config/icon="res://icon.svg"

[display]

window/size/viewport_width=1280
window/size/viewport_height=720
window/stretch/mode="canvas_items"

[input]

jump={
"deadzone": 0.5,
"events": [Object(InputEventKey,"keycode":32)]
}

[rendering]

renderer/rendering_method="forward_plus"
```

> [!TIP]
> 텍스트 형식 덕분에 Git 에서 변경 내역을 읽고 병합하기 쉽습니다. `.tscn` 과 `.tres` 도 텍스트이므로 코드 리뷰가 가능합니다.

### .tscn 파일 미리보기

```text
[gd_scene load_steps=2 format=3 uid="uid://b6k1x7q2m8d4n"]

[ext_resource type="Script" path="res://main.gd" id="1_abcde"]

[node name="Main" type="Node2D"]
script = ExtResource("1_abcde")

[node name="Label" type="Label" parent="."]
offset_right = 200.0
offset_bottom = 23.0
text = "안녕, Godot!"
```

노드 트리가 `parent` 속성으로 표현된 단순한 텍스트임을 알 수 있습니다.

### 권장 폴더 구조

기능(feature)별로 묶는 방식을 권장합니다.

```text
res://
├── actors/
│   ├── player/
│   │   ├── player.tscn
│   │   ├── player.gd
│   │   └── player_sprite.png
│   └── enemy/
├── levels/
├── ui/
├── autoload/
├── resources/
└── assets/
    ├── audio/
    └── fonts/
```

타입별(`scripts/`, `scenes/`, `textures/`)로 나누면 씬 하나를 수정할 때 폴더를 오가야 합니다. 씬과 스크립트와 전용 에셋을 같은 폴더에 두는 편이 훨씬 편합니다.

## 1.7 프로젝트 설정 핵심 항목

**프로젝트 → 프로젝트 설정**(고급 설정 켜기)에서 자주 만지는 항목입니다.

| 설정 | 경로 | 권장 값 |
|------|------|---------|
| 메인 씬 | Application/Run | 시작 씬 지정 |
| 뷰포트 크기 | Display/Window | 픽셀아트: 320x180 등 작게, 일반: 1280x720 |
| 스트레치 모드 | Display/Window/Stretch | 일반 2D: `canvas_items`, 픽셀아트: `viewport` |
| 텍스처 필터 | Rendering/Textures/Canvas Textures | 픽셀아트는 `Nearest` |
| 물리 틱 | Physics/Common | 기본 60 |
| 입력 맵 | Input Map | 액션 정의 (5장) |
| 레이어 이름 | Layer Names | 2D Physics 레이어에 의미 있는 이름 |

> [!TIP]
> 픽셀아트 게임에서 스프라이트가 흐릿하다면 거의 항상 텍스처 필터가 `Linear` 로 되어 있기 때문입니다. 기본 필터를 `Nearest` 로 바꾸세요.

## 1.8 디버깅 기초

### print 와 출력 패널

```gdscript
extends Node

var score: int = 0

func _ready() -> void:
	print("시작")                      # 일반 출력
	print_rich("[color=green]성공[/color]")  # BBCode 지원
	push_warning("경고 메시지")         # 노란색, 디버거에 기록
	push_error("오류 메시지")           # 빨간색, 디버거에 기록
	assert(score == 0, "점수는 0 으로 시작해야 합니다")
```

### 브레이크포인트

코드 줄 번호 왼쪽을 클릭해 빨간 점(브레이크포인트)을 찍고 F5 로 실행하면 해당 줄에서 멈춥니다. 디버거 패널에서 스택 프레임, 지역 변수, 멤버 변수를 확인할 수 있고, 다음 키로 이동합니다.

| 키 | 동작 |
|----|------|
| `F10` | 스텝 오버 |
| `F11` | 스텝 인 |
| `F12` | 계속 실행(Continue) |

> 단축키는 에디터 설정 > 단축키에서 바꿀 수 있으며 버전에 따라 다를 수 있으니 디버거 패널의 툴팁을 확인하세요.

### 원격 씬 트리

게임을 실행 중일 때 씬 독 상단에 **로컬 / 원격** 탭이 생깁니다. 원격을 선택하면 실행 중인 게임의 실제 노드 트리를 보고, 인스펙터로 속성을 즉시 바꿔 볼 수 있습니다. 변경은 저장되지 않으므로 값을 튜닝하는 데 유용합니다.

### 디버그 옵션

실행 버튼 옆 **디버그** 메뉴(벌레 아이콘)에는 다음이 있습니다.

- 충돌 셰이프 보이기: 충돌 영역이 반투명하게 표시됨
- 내비게이션 보이기
- 원격 디버그, 실행 중 씬 변경 시 자동 리로드

## 1.9 외부 에디터와 버전 관리

### VS Code 연동

1. VS Code 에 `godot-tools` 확장을 설치합니다.
2. 에디터 설정 → 텍스트 에디터 → 외부에서 **외부 에디터 사용** 체크.
3. 실행 파일 경로와 `{project} --goto {file}:{line}:{col} {file}` 인자 설정.

GDScript 언어 서버(LSP)는 Godot 에디터가 실행 중일 때만 동작합니다.

### Git 설정

```bash
cd hello_godot
git init
git add .
git commit -m "chore: 초기 Godot 프로젝트"
```

`.gitignore` 에는 기본적으로 다음이 포함됩니다.

```text
# Godot 4+ specific ignores
.godot/
/android/
```

`.import` 파일은 Godot 4 에서 `.godot/imported` 에 캐시로 만들어지고, 각 에셋 옆의 `*.import` 파일(설정)은 **커밋해야 합니다**.

> [!WARNING]
> `.godot/` 폴더는 커밋하지 마세요. 반대로 `*.import` 파일은 임포트 설정을 담고 있으므로 반드시 포함해야 팀원 간 결과가 같습니다.

## 1.10 흔한 실수

| 실수 | 증상 | 해결 |
|------|------|------|
| 스크립트에서 탭/공백 혼용 | `Mixed use of tabs and spaces` | 에디터 설정에서 들여쓰기 형식 통일 |
| 메인 씬 미지정 | F5 시 대화상자 반복 | 프로젝트 설정 > Run > Main Scene |
| 노드 이름 변경 후 `$Name` 오류 | `Node not found` | 경로 수정 또는 고유 이름 `%Name` 사용(2장) |
| 픽셀아트가 흐림 | 텍스처 필터 Linear | Nearest 로 변경 |
| 파일을 탐색기에서 직접 이동 | 참조 끊김 | 파일시스템 독에서 이동(uid 가 갱신됨) |
| 버전 업 후 프로젝트 파손 | 경고, 렌더 차이 | 버전 관리와 백업 |

## 요약

- Godot 은 MIT 라이선스의 가벼운 오픈소스 엔진이며 "노드와 씬" 이 모든 것의 기반입니다.
- 렌더러는 Forward+(고품질 PC), Mobile, Compatibility(호환/웹/2D) 중에서 선택합니다.
- 에디터는 씬 독, 인스펙터, 파일시스템 독, 뷰포트, 하단 패널로 구성되며 F5/F6 으로 실행합니다.
- 프로젝트는 `project.godot` 을 중심으로 한 텍스트 파일들의 폴더이며 `res://` 와 `user://` 로 경로를 구분합니다.
- 디버깅은 `print`, 브레이크포인트, 원격 씬 트리를 활용합니다.

## 연습문제

1. **환경 구축**: Godot 4.3 이상을 설치하고 `practice01` 프로젝트를 Compatibility 렌더러로 생성한 뒤 Git 저장소로 초기화하세요. 첫 커밋에 어떤 파일이 포함되었는지 `git ls-files` 로 확인하고, `.godot/` 이 빠져 있는지 검증하세요.
2. **Label 애니메이션**: `Label` 의 텍스트를 `_process` 에서 경과 시간(초)으로 매 프레임 갱신해 보세요. 힌트: `Time.get_ticks_msec()` 와 `"%.1f" % value` 포맷을 사용합니다.
3. **프로젝트 설정 읽기**: 프로젝트 설정에서 창 크기를 1920x1080 으로 바꾸고, `project.godot` 파일이 어떻게 변하는지 `git diff` 로 확인하세요. 어떤 키가 추가되었나요?
4. **원격 씬 트리 실험**: 실행 중인 게임에서 원격 씬 트리의 Label 위치를 인스펙터로 움직여 보고, 게임을 종료한 뒤 변경이 유지되는지 확인하세요. 그 이유를 설명하세요.

---

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 노드와 씬 시스템 ▶](ch02-노드와씬_시스템.md)
