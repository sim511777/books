# 9장. UI: Control 노드와 테마

[◀ 이전: 8장. 애니메이션: AnimationPlayer와 트윈](ch08-애니메이션_AnimationPlayer와트윈.md) | [📖 목차](00-목차.md) | [다음: 10장. 3D 기초: 메시, 머티리얼, 라이팅 ▶](ch10-3D기초_메시_머티리얼_라이팅.md)

---

## 학습 목표

- `Control` 노드의 앵커, 오프셋, 크기 플래그로 해상도 독립 레이아웃을 만든다.
- `VBoxContainer`, `HBoxContainer`, `GridContainer`, `MarginContainer` 등 컨테이너를 조합한다.
- `Theme` 리소스와 `StyleBox`로 일관된 UI 스타일을 구축한다.
- 포커스, 키보드/게임패드 내비게이션을 설정한다.
- HUD, 메인 메뉴, 일시정지 메뉴를 시그널 기반으로 구현한다.
- 스트레치 모드와 다양한 해상도 대응 방법을 이해한다.

---

## 9.1 Control 노드 계층

모든 UI 노드는 `Control`을 상속한다. `Control`은 `CanvasItem`의 자식이므로 2D 캔버스에 그려지고, 3D 월드와 독립적이다.

```mermaid
classDiagram
    CanvasItem <|-- Control
    Control <|-- Label
    Control <|-- BaseButton
    BaseButton <|-- Button
    BaseButton <|-- CheckBox
    Control <|-- Container
    Container <|-- BoxContainer
    BoxContainer <|-- VBoxContainer
    BoxContainer <|-- HBoxContainer
    Container <|-- GridContainer
    Container <|-- MarginContainer
    Control <|-- Range
    Range <|-- ProgressBar
    Range <|-- Slider
    Control <|-- TextureRect
    Control <|-- Panel
```

| 분류 | 대표 노드 |
|------|-----------|
| 표시 | `Label`, `RichTextLabel`, `TextureRect`, `ProgressBar`, `TextureProgressBar` |
| 입력 | `Button`, `CheckBox`, `OptionButton`, `LineEdit`, `TextEdit`, `Slider`, `SpinBox` |
| 컨테이너 | `VBoxContainer`, `HBoxContainer`, `GridContainer`, `MarginContainer`, `CenterContainer`, `ScrollContainer`, `TabContainer`, `PanelContainer`, `FlowContainer`, `AspectRatioContainer` |
| 팝업 | `PopupMenu`, `AcceptDialog`, `ConfirmationDialog`, `FileDialog` |

> [!NOTE]
> UI 루트로 `CanvasLayer`를 두고 그 아래에 `Control`을 두면, 카메라 이동과 무관하게 화면에 고정되는 HUD가 된다.

---

## 9.2 레이아웃 기초: 앵커와 오프셋

### 9.2.1 앵커(Anchor)

앵커는 부모 사각형 대비 **0~1 비율**로 지정되는 기준점이다. 부모 크기가 바뀌면 앵커 기준으로 자식이 따라 움직인다.

| 프리셋 | 설명 |
|--------|------|
| Top Left | 기본값. 부모가 커져도 위치 고정 |
| Center | 부모 중앙 기준 |
| Full Rect | 부모를 꽉 채움 |
| Top Wide | 상단에 가로로 늘어남 |
| Bottom Right | 우하단에 붙음(체력 표시 등) |

에디터 상단의 **Anchors Preset** 메뉴나 툴바의 레이아웃 버튼을 이용하는 편이 빠르다.

```gdscript
# 코드에서 프리셋 적용
func _ready() -> void:
    set_anchors_and_offsets_preset(Control.PRESET_FULL_RECT)
    # 또는 위치만 프리셋
    # set_anchors_preset(Control.PRESET_CENTER_TOP)
```

### 9.2.2 크기 플래그

| 속성 | 의미 |
|------|------|
| `custom_minimum_size` | 최소 크기 강제 |
| `size_flags_horizontal` | `SIZE_FILL`, `SIZE_EXPAND`, `SIZE_SHRINK_CENTER`, `SIZE_SHRINK_END` |
| `size_flags_stretch_ratio` | `EXPAND` 시 공간 분배 비율 |

컨테이너 안에서는 앵커/오프셋 대신 **크기 플래그**가 레이아웃을 결정한다. 컨테이너가 자식의 위치와 크기를 덮어쓰기 때문이다.

> [!WARNING]
> 컨테이너의 자식 위치를 스크립트로 직접 바꿔도 다음 정렬 때 되돌려진다. 이동 연출이 필요하면 자식을 일반 `Control`로 감싸거나 컨테이너 밖에 두자.

---

## 9.3 컨테이너로 반응형 UI 만들기

### 9.3.1 주요 컨테이너

| 컨테이너 | 동작 | 주요 속성 |
|----------|------|-----------|
| `VBoxContainer` | 세로 배치 | `theme_override_constants/separation` |
| `HBoxContainer` | 가로 배치 | 위와 동일 |
| `GridContainer` | 격자 | `columns` |
| `MarginContainer` | 여백 | `theme_override_constants/margin_*` |
| `CenterContainer` | 중앙 정렬 | `use_top_left` |
| `PanelContainer` | 패널 배경+자식 | `panel` 스타일박스 |
| `ScrollContainer` | 스크롤 | `horizontal_scroll_mode` |
| `FlowContainer` | 줄바꿈 배치 | `HFlowContainer`, `VFlowContainer` |
| `SplitContainer` | 크기 조절 구분선 | `split_offset` |

### 9.3.2 메인 메뉴 씬 구조

```text
MainMenu (Control, Full Rect)
├─ ColorRect (배경, Full Rect)
└─ MarginContainer (Full Rect, margin 48)
   └─ HBoxContainer
      ├─ VBoxContainer (EXPAND, ratio 1)
      │  ├─ Label "My Game" (title)
      │  ├─ Button "StartButton"
      │  ├─ Button "OptionsButton"
      │  └─ Button "QuitButton"
      └─ TextureRect (EXPAND, ratio 2, 로고/일러스트)
```

### 9.3.3 메인 메뉴 스크립트

```gdscript
extends Control

@onready var start_button: Button = %StartButton
@onready var options_button: Button = %OptionsButton
@onready var quit_button: Button = %QuitButton

func _ready() -> void:
    start_button.pressed.connect(_on_start_pressed)
    options_button.pressed.connect(_on_options_pressed)
    quit_button.pressed.connect(get_tree().quit)
    start_button.grab_focus()       # 키보드/패드 내비게이션 시작점

func _on_start_pressed() -> void:
    get_tree().change_scene_to_file("res://scenes/game.tscn")

func _on_options_pressed() -> void:
    $OptionsPanel.show()
```

> [!TIP]
> 씬 트리에서 노드를 우클릭하고 **Access as Unique Name**을 켜면 `%NodeName`으로 경로 변경에 영향받지 않고 접근할 수 있다. UI 스크립트에서 특히 유용하다.

### 9.3.4 인벤토리 격자 예

```gdscript
extends GridContainer

const SLOT_SCENE := preload("res://ui/inventory_slot.tscn")

func populate(items: Array[ItemData]) -> void:
    for child in get_children():
        child.queue_free()
    for item in items:
        var slot := SLOT_SCENE.instantiate()
        add_child(slot)
        slot.setup(item)
```

---

## 9.4 자주 쓰는 UI 노드

### 9.4.1 Label과 RichTextLabel

```gdscript
@onready var info: RichTextLabel = $Info

func _ready() -> void:
    info.bbcode_enabled = true
    info.text = "[b]레벨 업![/b] 공격력 [color=orange]+5[/color]\n[wave amp=20 freq=5]보상 획득[/wave]"
```

`Label`은 단순 텍스트에, `RichTextLabel`은 BBCode(굵게, 색, 이미지, 효과)가 필요할 때 사용한다.

### 9.4.2 ProgressBar와 TextureProgressBar

```gdscript
@onready var hp_bar: ProgressBar = $HPBar

func set_hp(current: int, max_hp: int) -> void:
    hp_bar.max_value = max_hp
    var tween := create_tween()
    tween.tween_property(hp_bar, "value", current, 0.3)
```

### 9.4.3 LineEdit, OptionButton, Slider

```gdscript
@onready var name_edit: LineEdit = %NameEdit
@onready var quality: OptionButton = %Quality
@onready var volume: HSlider = %Volume

func _ready() -> void:
    name_edit.max_length = 12
    name_edit.text_submitted.connect(func(t: String): print("이름: ", t))

    quality.add_item("낮음", 0)
    quality.add_item("보통", 1)
    quality.add_item("높음", 2)
    quality.item_selected.connect(_on_quality_selected)

    volume.min_value = 0.0
    volume.max_value = 1.0
    volume.step = 0.05
    volume.value_changed.connect(_on_volume_changed)

func _on_quality_selected(index: int) -> void:
    print("품질 인덱스: ", index)

func _on_volume_changed(v: float) -> void:
    print("볼륨: ", snappedf(v, 0.01))
```

### 9.4.4 마우스 필터

| `mouse_filter` | 동작 |
|----------------|------|
| `STOP` | 입력을 소비 (버튼 기본값) |
| `PASS` | 처리 후 부모에게도 전달 |
| `IGNORE` | 완전히 무시 (장식용 노드) |

> [!IMPORTANT]
> 화면 전체를 덮는 장식용 `Control`/`ColorRect`가 클릭을 가로채 버튼이 안 눌리는 문제가 매우 흔하다. 장식 노드는 `mouse_filter = IGNORE`로 설정하자.

---

## 9.5 Theme: 일관된 스타일 시스템

### 9.5.1 구성 요소

`Theme` 리소스는 **타입별**(`Button`, `Label` 등) 아래 다음 항목을 가진다.

| 항목 | 예시 |
|------|------|
| Colors | `font_color`, `font_hover_color` |
| Constants | `separation`, `margin_left` |
| Fonts / Font Sizes | `font`, `font_size` |
| Icons | `checked`, `unchecked` |
| StyleBoxes | `normal`, `hover`, `pressed`, `disabled`, `focus` |

### 9.5.2 테마 전파 방식

테마는 노드 트리를 따라 **상속**된다. 어떤 `Control`에 `theme`를 지정하면 그 자손 전체에 적용되고, 개별 노드의 `theme_override_*`가 최우선이다. 프로젝트 전역 기본 테마는 **Project Settings → GUI → Theme → Custom**에서 지정한다.

```mermaid
flowchart TD
    A[프로젝트 기본 테마] --> B[부모 Control의 theme]
    B --> C[자식 Control의 theme]
    C --> D[theme_override_*]
    D --> E[최종 렌더링]
```

### 9.5.3 StyleBoxFlat 코드 작성

```gdscript
func make_button_style(color: Color) -> StyleBoxFlat:
    var sb := StyleBoxFlat.new()
    sb.bg_color = color
    sb.set_corner_radius_all(8)
    sb.set_border_width_all(2)
    sb.border_color = color.lightened(0.3)
    sb.content_margin_left = 16
    sb.content_margin_right = 16
    sb.content_margin_top = 8
    sb.content_margin_bottom = 8
    sb.shadow_color = Color(0, 0, 0, 0.4)
    sb.shadow_size = 4
    return sb

func _ready() -> void:
    var btn: Button = $Button
    btn.add_theme_stylebox_override("normal", make_button_style(Color("2d6cdf")))
    btn.add_theme_stylebox_override("hover", make_button_style(Color("4a86f0")))
    btn.add_theme_stylebox_override("pressed", make_button_style(Color("1d4fa8")))
    btn.add_theme_color_override("font_color", Color.WHITE)
    btn.add_theme_font_size_override("font_size", 20)
```

### 9.5.4 테마 변형(Type Variation)

Theme 에디터에서 `Button`의 **Type Variation**을 `DangerButton`으로 만들어 두면, 개별 버튼에서 `theme_type_variation = &"DangerButton"`만 지정해 빨간 버튼 스타일을 재사용할 수 있다.

```gdscript
$DeleteButton.theme_type_variation = &"DangerButton"
```

### 9.5.5 한글 폰트 적용

기본 폰트에는 한글 글리프가 부족할 수 있으므로 TTF/OTF 파일(예: 라이선스가 허용되는 Noto Sans KR, Pretendard 등)을 프로젝트에 넣고 테마의 `default_font`로 지정한다.

```gdscript
var font := load("res://assets/fonts/NotoSansKR-Regular.ttf") as FontFile
var theme := Theme.new()
theme.default_font = font
theme.default_font_size = 18
$UIRoot.theme = theme
```

> [!TIP]
> 폰트 임포트 설정에서 **Antialiasing**, **Hinting**, 픽셀 아트의 경우 **Subpixel positioning: Disabled**와 `Mipmaps` 설정을 확인하면 선명도가 크게 개선된다.

---

## 9.6 포커스와 내비게이션

키보드·게임패드로 UI를 조작하려면 **포커스**가 핵심이다.

| 속성 | 설명 |
|------|------|
| `focus_mode` | `NONE`, `CLICK`, `ALL` |
| `focus_neighbor_*` | 방향별 이웃 노드 지정 |
| `focus_next`, `focus_previous` | Tab 이동 순서 |
| `grab_focus()` | 코드로 포커스 획득 |

기본 입력 액션 `ui_up`, `ui_down`, `ui_left`, `ui_right`, `ui_accept`, `ui_cancel`이 자동으로 포커스 이동과 버튼 눌림에 연결된다.

```gdscript
func _ready() -> void:
    var buttons: Array[Button] = [%StartButton, %OptionsButton, %QuitButton]
    for b in buttons:
        b.mouse_entered.connect(b.grab_focus)   # 마우스 호버 시 포커스 동기화
        b.focus_entered.connect(func(): $SelectSfx.play())
    buttons[0].grab_focus()
```

> [!WARNING]
> 메뉴를 숨기고 다른 패널을 열 때 포커스를 새 패널의 첫 컨트롤로 옮기지 않으면, 게임패드 사용자는 조작이 불가능해진다.

---

## 9.7 HUD와 일시정지 메뉴

### 9.7.1 HUD 구조와 시그널 연결

```text
HUD (CanvasLayer)
└─ MarginContainer (Full Rect, margin 16)
   └─ VBoxContainer
      ├─ HBoxContainer
      │  ├─ TextureRect (하트 아이콘)
      │  └─ ProgressBar "HPBar"
      └─ Label "CoinLabel"
```

```gdscript
extends CanvasLayer

@onready var hp_bar: ProgressBar = %HPBar
@onready var coin_label: Label = %CoinLabel

func _ready() -> void:
    # 플레이어는 시그널만 발신하고 HUD를 모른다 (결합도 낮춤)
    var player := get_tree().get_first_node_in_group("player")
    player.health_changed.connect(_on_health_changed)
    player.coins_changed.connect(_on_coins_changed)

func _on_health_changed(current: int, max_hp: int) -> void:
    hp_bar.max_value = max_hp
    create_tween().tween_property(hp_bar, "value", current, 0.25)

func _on_coins_changed(total: int) -> void:
    coin_label.text = "x %d" % total
```

### 9.7.2 일시정지 메뉴

```gdscript
extends CanvasLayer

func _ready() -> void:
    process_mode = Node.PROCESS_MODE_WHEN_PAUSED   # 일시정지 중에만 동작
    hide()

func _unhandled_input(event: InputEvent) -> void:
    if event.is_action_pressed("pause"):
        toggle()
        get_viewport().set_input_as_handled()

func toggle() -> void:
    var paused := not get_tree().paused
    get_tree().paused = paused
    visible = paused
    if paused:
        %ResumeButton.grab_focus()
```

> [!NOTE]
> 메뉴 노드에 `PROCESS_MODE_WHEN_PAUSED`를 주었기 때문에 트리 일시정지 상태에서도 입력을 받는다. 일시정지 중 재생할 트윈은 `TWEEN_PAUSE_PROCESS`를 설정해야 한다.

---

## 9.8 해상도 대응: 스트레치 설정

**Project Settings → Display → Window → Stretch**

| Mode | 동작 | 추천 |
|------|------|------|
| `disabled` | 늘리지 않음 | 툴 앱 |
| `canvas_items` | 캔버스를 해상도에 맞게 스케일 | 일반 2D/UI |
| `viewport` | 낮은 해상도로 렌더 후 확대 | 픽셀 아트 |

| Aspect | 동작 |
|--------|------|
| `keep` | 레터박스 |
| `keep_width` / `keep_height` | 한 축 기준 유지 |
| `expand` | 확장하며 UI 앵커로 대응 |

```text
기본 뷰포트: 1280x720
Stretch Mode: canvas_items
Stretch Aspect: expand
```

`expand`를 선택하면 울트라와이드에서 UI가 화면 가장자리에 붙도록 앵커를 설정해야 한다. 모바일 노치 대응은 `DisplayServer.get_display_safe_area()`로 안전 영역을 읽어 `MarginContainer` 여백에 반영한다.

```gdscript
func _ready() -> void:
    var safe := DisplayServer.get_display_safe_area()
    var win := DisplayServer.window_get_size()
    $MarginContainer.add_theme_constant_override("margin_left", safe.position.x)
    $MarginContainer.add_theme_constant_override("margin_right", win.x - safe.end.x)
```

---

## 9.9 커스텀 UI 위젯과 드래그 앤 드롭

`Control`은 내장 드래그 앤 드롭 가상 메서드를 제공한다.

```gdscript
# inventory_slot.gd
extends PanelContainer
class_name InventorySlot

var item: ItemData

func _get_drag_data(_at_position: Vector2) -> Variant:
    if item == null:
        return null
    var preview := TextureRect.new()
    preview.texture = item.icon
    preview.custom_minimum_size = Vector2(48, 48)
    set_drag_preview(preview)
    return {"item": item, "from": self}

func _can_drop_data(_at_position: Vector2, data: Variant) -> bool:
    return data is Dictionary and data.has("item")

func _drop_data(_at_position: Vector2, data: Variant) -> void:
    var from_slot: InventorySlot = data["from"]
    var tmp := item
    item = data["item"]
    from_slot.item = tmp
    queue_redraw()
    from_slot.queue_redraw()
```

---

## 9.10 흔한 실수와 모범 사례

| 문제 | 해결 |
|------|------|
| 해상도 바꾸니 UI가 깨짐 | 앵커/컨테이너 사용, 절대 좌표 지양 |
| 버튼이 클릭되지 않음 | 위에 덮인 노드의 `mouse_filter` 확인 |
| 텍스트가 잘림 | `autowrap_mode`, `custom_minimum_size` 설정 |
| 스타일이 제각각 | 전역 Theme + Type Variation |
| 컨테이너 자식 이동 불가 | 컨테이너 밖/래퍼 Control 사용 |
| 게임패드로 메뉴 조작 불가 | `grab_focus()`와 이웃 설정 |

모범 사례:

1. UI는 **씬 단위로 분리**(HUD, 메뉴, 팝업)하고 게임 로직은 시그널로만 연결한다.
2. 문자열은 `tr("KEY")`로 감싸 현지화를 대비한다.
3. 색상·폰트 크기는 Theme에서만 정의해 디자인 변경에 대비한다.
4. 레이아웃은 컨테이너 우선, 수동 좌표는 최후의 수단으로 둔다.

---

## 요약

- 모든 UI는 `Control`이며, 앵커와 크기 플래그, 컨테이너가 반응형 레이아웃의 기반이다.
- `Theme`·`StyleBox`·Type Variation으로 스타일을 중앙 관리하고 `theme_override_*`는 예외에만 쓴다.
- 포커스 설정은 키보드/게임패드 접근성의 핵심이다.
- HUD는 시그널로 게임 로직과 느슨하게 연결하고, 일시정지 메뉴는 `process_mode`로 제어한다.
- 스트레치 모드와 안전 영역 처리로 다양한 해상도에 대응한다.

## 연습문제

1. `MarginContainer`, `VBoxContainer`를 이용해 시작/옵션/종료 버튼이 있는 메인 메뉴를 만들고 창 크기를 바꿔도 중앙 정렬이 유지되도록 하라.
2. `Theme` 리소스를 만들어 `Button`의 `normal/hover/pressed` 스타일과 `DangerButton` 변형을 정의하고, 두 종류 버튼을 화면에 배치하라.
3. 볼륨 `HSlider`, 해상도 `OptionButton`이 있는 옵션 패널을 만들고 시그널로 값을 출력하라. 게임패드만으로 모든 항목을 조작할 수 있게 포커스 이웃을 설정하라.
4. `P` 키로 열리는 일시정지 메뉴를 구현하라. 메뉴가 열려 있는 동안 게임이 멈추고, 메뉴는 팝업 트윈으로 나타나야 한다.

---

[◀ 이전: 8장. 애니메이션: AnimationPlayer와 트윈](ch08-애니메이션_AnimationPlayer와트윈.md) | [📖 목차](00-목차.md) | [다음: 10장. 3D 기초: 메시, 머티리얼, 라이팅 ▶](ch10-3D기초_메시_머티리얼_라이팅.md)
