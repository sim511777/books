# 14장. UI 시스템과 레이아웃

[◀ 이전: 13장. 애니메이션과 오디오](ch13-애니메이션과오디오.md) | [📖 목차](00-목차.md) | [다음: 15장. 커스텀 플러그인과 모듈 설계 ▶](ch15-커스텀플러그인과모듈설계.md)

---

게임을 실행했을 때 처음 만나는 타이틀 화면, 플레이 중 체력과 점수를 보여 주는 HUD, 일시정지 메뉴와 설정 창은 모두 UI 시스템의 영역입니다. Bevy의 기본 UI(`bevy_ui`)는 웹 개발자에게 익숙한 **Flexbox 및 CSS Grid 레이아웃 엔진(Taffy)**을 내장하고 있어 해상도가 바뀌어도 깨지지 않는 반응형 인터페이스를 코드로 깔끔하게 구성할 수 있습니다.

특히 Bevy 0.15부터는 **필수 컴포넌트(Required Components)**가 전면 도입되어, 과거의 `NodeBundle`, `ButtonBundle`, `TextBundle` 대신 `Node`, `Button`, `Text`, `ImageNode` 컴포넌트를 직접 조합해 UI를 작성합니다.

---

## 1. Bevy 0.15+ UI 핵심 컴포넌트

| 컴포넌트 | 역할 | 대체된 구버전 번들 |
| --- | --- | --- |
| `Node` | 크기, 패딩, 마진, 정렬, Flex/Grid 레이아웃 정의 | `NodeBundle` |
| `BackgroundColor` | 배경색 (`Color::srgba(...)`) | `NodeBundle.background_color` |
| `BorderColor` / `BorderRadius` | 테두리 색상과 둥근 모서리 | `NodeBundle.border_color` |
| `Button` | 버튼 마커 컴포넌트 (`Interaction` 자동 추가) | `ButtonBundle` |
| `Text` | 화면에 표시할 문자열 | `TextBundle` |
| `TextFont` / `TextColor` | 폰트 핸들·크기·색상 | `TextStyle` |
| `ImageNode` | UI에 표시할 이미지(아이콘, 초상화, 미니맵 프레임) | `ImageBundle` |

> [!IMPORTANT]
> Bevy 0.15에서 `Node`만 스폰해도 `Transform`, `GlobalTransform`, `Visibility`, `ZIndex` 같은 필수 컴포넌트들이 자동으로 붙습니다. 코드가 훨씬 간결해지고 컴파일 타임 실수도 줄어듭니다.

---

## 2. Flexbox 레이아웃과 단위(`Val`)

UI 요소의 크기와 간격은 `Val` 열거형으로 지정합니다.

- `Val::Px(f32)` — 고정 픽셀 크기
- `Val::Percent(f32)` — 부모 컨테이너 대비 백분율(`0.0..=100.0`)
- `Val::Vw(f32)` / `Val::Vh(f32)` — 화면(뷰포트) 너비/높이 대비 백분율
- `Val::Auto` — 자식 콘텐츠 크기에 맞춰 자동 계산

### 2.1 자주 쓰는 `Node` 정렬 속성

| 속성 | 값 | 설명 |
| --- | --- | --- |
| `flex_direction` | `Row`, `Column` | 자식을 가로로 배치할지 세로로 배치할지 결정 |
| `justify_content` | `FlexStart`, `Center`, `FlexEnd`, `SpaceBetween`, `SpaceEvenly` | 주축(Main axis) 방향 정렬 |
| `align_items` | `FlexStart`, `Center`, `FlexEnd`, `Stretch` | 교차축(Cross axis) 방향 정렬 |
| `row_gap` / `column_gap` | `Val` | 자식 요소 사이의 일정한 간격 |
| `padding` / `margin` | `UiRect` | 내부 여백 / 외부 여백 |
| `position_type` | `Relative`, `Absolute` | 흐름 배치 vs 부모 기준 절대 좌표 배치 |

### 2.2 타이틀 메뉴 화면 구현 예제

화면 중앙에 제목과 `게임 시작`, `설정`, `종료` 버튼을 수직으로 배치하는 전형적인 메뉴 구조입니다.

```rust
use bevy::prelude::*;

#[derive(Component)]
enum MenuAction {
    StartGame,
    OpenSettings,
    Quit,
}

const NORMAL_BTN: Color = Color::srgb(0.18, 0.22, 0.30);
const HOVER_BTN: Color = Color::srgb(0.28, 0.34, 0.46);
const PRESS_BTN: Color = Color::srgb(0.12, 0.48, 0.72);

fn setup_main_menu(mut commands: Commands, asset_server: Res<AssetServer>) {
    let font = asset_server.load("fonts/NotoSansKR-Bold.ttf");

    commands
        .spawn((
            Node {
                width: Val::Percent(100.0),
                height: Val::Percent(100.0),
                flex_direction: FlexDirection::Column,
                justify_content: JustifyContent::Center,
                align_items: AlignItems::Center,
                row_gap: Val::Px(16.0),
                ..default()
            },
            BackgroundColor(Color::srgba(0.06, 0.08, 0.12, 0.92)),
        ))
        .with_children(|parent| {
            // 타이틀 텍스트
            parent.spawn((
                Text::new("STAR DRIFTER"),
                TextFont {
                    font: font.clone(),
                    font_size: 56.0,
                    ..default()
                },
                TextColor(Color::srgb(0.95, 0.96, 1.0)),
                Node {
                    margin: UiRect::bottom(Val::Px(28.0)),
                    ..default()
                },
            ));

            // 버튼 3개 생성
            let buttons = [
                ("게임 시작", MenuAction::StartGame),
                ("설정", MenuAction::OpenSettings),
                ("종료", MenuAction::Quit),
            ];

            for (label, action) in buttons {
                parent
                    .spawn((
                        Button,
                        action,
                        Node {
                            width: Val::Px(240.0),
                            height: Val::Px(54.0),
                            justify_content: JustifyContent::Center,
                            align_items: AlignItems::Center,
                            border: UiRect::all(Val::Px(2.0)),
                            ..default()
                        },
                        BackgroundColor(NORMAL_BTN),
                        BorderColor(Color::srgb(0.45, 0.52, 0.68)),
                        BorderRadius::all(Val::Px(8.0)),
                    ))
                    .with_child((
                        Text::new(label),
                        TextFont {
                            font: font.clone(),
                            font_size: 22.0,
                            ..default()
                        },
                        TextColor(Color::WHITE),
                    ));
            }
        });
}
```

> [!NOTE]
> 기본 내장 폰트는 한글 글리프를 포함하지 않으므로, 한글 텍스트를 렌더링하려면 `assets/fonts/` 폴더에 Noto Sans KR 같은 한글 TTF/OTF 폰트를 넣고 `TextFont::font`에 지정해야 네모(두부) 깨짐이 발생하지 않습니다.

---

## 3. 버튼 상호작용(`Interaction`) 처리

`Button` 컴포넌트가 달린 엔티티에는 Bevy가 자동으로 `Interaction` 컴포넌트를 추가하며, 마우스 상태에 따라 `None`, `Hovered`, `Pressed` 값을 갱신합니다.

```rust
fn handle_menu_buttons(
    mut query: Query<
        (&Interaction, &MenuAction, &mut BackgroundColor, &mut BorderColor),
        (Changed<Interaction>, With<Button>),
    >,
    mut exit: EventWriter<AppExit>,
) {
    for (interaction, action, mut bg, mut border) in &mut query {
        match *interaction {
            Interaction::Pressed => {
                *bg = PRESS_BTN.into();
                *border = BorderColor(Color::WHITE);

                match action {
                    MenuAction::StartGame => info!("게임 시작 상태로 전환합니다."),
                    MenuAction::OpenSettings => info!("설정 창을 엽니다."),
                    MenuAction::Quit => {
                        exit.send(AppExit::Success);
                    }
                }
            }
            Interaction::Hovered => {
                *bg = HOVER_BTN.into();
                *border = BorderColor(Color::srgb(0.75, 0.85, 1.0));
            }
            Interaction::None => {
                *bg = NORMAL_BTN.into();
                *border = BorderColor(Color::srgb(0.45, 0.52, 0.68));
            }
        }
    }
}
```

> [!TIP]
> Bevy 0.15의 **Observer**(`commands.spawn(...).observe(...)`)와 `Pointer<Click>` 이벤트를 활용하면 개별 버튼 엔티티마다 독립적인 콜백을 연결할 수도 있습니다. 단순한 메뉴라면 `Changed<Interaction>` 쿼리가 가장 직관적이고, 동적으로 생성되는 인벤토리 슬롯이나 툴팁에는 Observer 패턴이 깔끔합니다.

---

## 4. 게임 HUD 만들기: 체력 바와 점수판

게임 플레이 중에는 화면 가장자리에 `PositionType::Absolute`로 HUD를 고정 배치합니다.

```rust
#[derive(Resource, Default)]
struct HudState {
    score: u32,
    hp: f32,
    max_hp: f32,
}

#[derive(Component)]
struct ScoreText;

#[derive(Component)]
struct HealthBarFill;

fn setup_hud(mut commands: Commands) {
    // 좌측 상단: 체력 바 컨테이너
    commands
        .spawn(Node {
            position_type: PositionType::Absolute,
            top: Val::Px(20.0),
            left: Val::Px(20.0),
            width: Val::Px(220.0),
            height: Val::Px(24.0),
            border: UiRect::all(Val::Px(2.0)),
            ..default()
        })
        .insert((
            BackgroundColor(Color::srgba(0.1, 0.1, 0.1, 0.8)),
            BorderColor(Color::WHITE),
        ))
        .with_child((
            HealthBarFill,
            Node {
                width: Val::Percent(100.0),
                height: Val::Percent(100.0),
                ..default()
            },
            BackgroundColor(Color::srgb(0.85, 0.22, 0.22)),
        ));

    // 우측 상단: 점수 텍스트
    commands.spawn((
        ScoreText,
        Text::new("SCORE: 0"),
        TextFont {
            font_size: 28.0,
            ..default()
        },
        TextColor(Color::srgb(1.0, 0.9, 0.3)),
        Node {
            position_type: PositionType::Absolute,
            top: Val::Px(20.0),
            right: Val::Px(24.0),
            ..default()
        },
    ));
}

fn update_hud(
    hud: Res<HudState>,
    mut score_query: Query<&mut Text, With<ScoreText>>,
    mut hp_query: Query<&mut Node, With<HealthBarFill>>,
) {
    if !hud.is_changed() {
        return;
    }

    if let Ok(mut text) = score_query.get_single_mut() {
        **text = format!("SCORE: {}", hud.score);
    }

    if let Ok(mut bar_node) = hp_query.get_single_mut() {
        let ratio = (hud.hp / hud.max_hp.max(1.0)).clamp(0.0, 1.0) * 100.0;
        bar_node.width = Val::Percent(ratio);
    }
}
```

`if !hud.is_changed() { return; }` 조건을 넣어 두면 점수나 체력이 변하지 않은 프레임에는 텍스트 포맷팅과 UI 레이아웃 재계산 비용을 전혀 쓰지 않습니다.

---

## 5. `ZIndex`, `ImageNode`, 그리고 스크롤/클리핑

### 5.1 겹침 순서 제어

- `ZIndex(i32)`: 같은 부모 안의 형제 노드끼리 앞뒤 순서를 지정합니다.
- `GlobalZIndex(i32)`: 계층과 무관하게 전체 화면 기준의 순서를 지정합니다. 모달 팝업, 페이드 아웃 오버레이, 마우스 커서 툴팁에 유용합니다.

### 5.2 이미지 노드(`ImageNode`)

아이콘이나 인벤토리 아이템 썸네일은 `ImageNode::new(handle)`로 표시합니다.

```rust
commands.spawn((
    ImageNode::new(asset_server.load("icons/sword.png")),
    Node {
        width: Val::Px(48.0),
        height: Val::Px(48.0),
        ..default()
    },
));
```

### 5.3 클릭 통과 방지와 클리핑

UI 패널 뒤의 게임 월드가 잘못 클릭되지 않도록 하려면 패널에 `FocusPolicy::Block`을 확인하고, 넘치는 자식 요소를 잘라내고 싶다면 `overflow: Overflow::clip()`을 `Node`에 지정합니다.

---

## 6. 흔한 UI 실수와 해결책

| 증상 | 원인 | 해결 방법 |
| --- | --- | --- |
| 한글이 네모(□□□)로 보임 | 기본 폰트에 한글 글리프 부재 | `TextFont::font`에 한글 TTF/OTF 핸들 지정 |
| 버튼이 화면에 안 보임 | `Node`에 `width`/`height`가 없고 자식도 비어 있음 | 명시적 크기 또는 `padding` 지정 |
| 게임 화면이 버튼에 가려 클릭됨 | 루트 컨테이너에 불필요한 `BackgroundColor`/크기 지정 | 투명 래퍼에는 배경색을 주지 않거나 `PickingBehavior::IGNORE` 사용 |
| 해상도 변경 시 레이아웃 붕괴 | 모든 좌표를 `Val::Px` 절대 위치로 고정 | Flexbox + `Val::Percent` / `Val::Vw` / `Val::Vh` 활용 |

---

## 요약

- Bevy 0.15+ UI는 번들 대신 `Node`, `Button`, `Text`, `TextFont`, `TextColor`, `BackgroundColor`, `ImageNode` 컴포넌트를 직접 조합합니다.
- Flexbox 레이아웃(`flex_direction`, `justify_content`, `align_items`, `row_gap`)과 `Val` 단위로 해상도에 유연한 화면을 만듭니다.
- `Changed<Interaction>` 필터로 버튼의 `None`/`Hovered`/`Pressed` 상태를 반응성 좋게 처리합니다.
- HUD 갱신 시스템에는 `is_changed()` 가드를 걸어 불필요한 레이아웃 재계산을 피하세요.
- 한글을 표시할 때는 반드시 한글 폰트 파일을 로드해 `TextFont`에 연결해야 합니다.

## 연습문제

1. **일시정지 오버레이**: `Esc` 키를 누르면 `GlobalZIndex(10)`의 반투명 어두운 배경 위에 `계속하기`, `타이틀로` 버튼이 나타나는 팝업을 만들어 보세요.
2. **체력 바 색상 보간**: 체력이 50% 이상이면 초록색, 25~50%면 노란색, 25% 미만이면 빨간색으로 `HealthBarFill`의 `BackgroundColor`가 바뀌도록 확장하세요.
3. **인벤토리 그리드**: `Display::Grid`와 `grid_template_columns: vec![GridTrack::px(64.0); 4]`를 사용해 4×3 인벤토리 슬롯 UI를 구성해 보세요.
4. **버튼 클릭 효과음 연동**: 13장의 `SfxEvent::ButtonClick`을 이 장의 `handle_menu_buttons` 시스템과 연결해 클릭 시 소리가 나도록 완성하세요.

---

[◀ 이전: 13장. 애니메이션과 오디오](ch13-애니메이션과오디오.md) | [📖 목차](00-목차.md) | [다음: 15장. 커스텀 플러그인과 모듈 설계 ▶](ch15-커스텀플러그인과모듈설계.md)
