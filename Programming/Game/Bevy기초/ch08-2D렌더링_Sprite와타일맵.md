# 8장. 2D 렌더링: Sprite와 타일맵

[◀ 이전: 7장. 입력 처리와 카메라 시스템](ch07-입력처리와카메라시스템.md) | [📖 목차](00-목차.md) | [다음: 9장. 3D 렌더링: PBR 머티리얼과 라이팅 ▶](ch09-3D렌더링_PBR머티리얼과라이팅.md)

---

2D 게임에서 화면에 그려지는 거의 모든 시각 요소는 `Sprite`(스프라이트)와 그 변형들로 시작합니다. Bevy 0.15에서는 기존의 `SpriteBundle` 대신 **Required Components(필수 컴포넌트)** 패턴이 도입되어, 엔티티에 `Sprite` 컴포넌트 하나만 추가해도 `Transform`, `GlobalTransform`, `Visibility`, `InheritedVisibility`, `ViewVisibility`가 자동으로 함께 부착됩니다. 이 장에서는 단일 스프라이트 렌더링부터 스프라이트 시트(`TextureAtlas`), Y-정렬(Y-Sorting)과 Z-레이어링, `Mesh2d` 기반 도형 렌더링, 그리고 실무 수준의 타일맵 구성과 최적화 기법까지 다룹니다.

## 8.1 Sprite 컴포넌트와 기본 렌더링

`Sprite`는 2D 텍스처(또는 단색 사각형)를 화면에 그리기 위한 핵심 컴포넌트입니다. Bevy의 2D 좌표계는 화면 중앙이 `(0.0, 0.0)`이며, 오른쪽이 `+X`, 위쪽이 `+Y`, 카메라 쪽(앞쪽)이 `+Z`입니다.

### Sprite의 주요 필드

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `image` | `Handle<Image>` | 렌더링할 텍스처 핸들 (기본값: `Handle::default()` 1×1 흰색 텍스처) |
| `color` | `Color` | 텍스처에 곱해지는 틴트(tint) 색상 및 투명도(alpha) |
| `flip_x` / `flip_y` | `bool` | 수평 / 수직 뒤집기 여부 |
| `custom_size` | `Option<Vec2>` | 원본 텍스처 해상도 대신 강제 적용할 월드 크기 |
| `rect` | `Option<Rect>` | 텍스처의 일부 영역만 잘라내어 그릴 때 사용하는 사각형 영역 |
| `anchor` | `Anchor` | 회전·위치 기준점 (기본값: `Anchor::Center`) |
| `image_mode` | `SpriteImageMode` | 늘리기(`Auto`), 타일링(`Tiled`), 9-슬라이스(`Sliced`) 등 표시 모드 |
| `texture_atlas` | `Option<TextureAtlas>` | 스프라이트 시트 사용 시 레이아웃과 인덱스 정보 |

### 다양한 Sprite 생성 방법

```rust
use bevy::prelude::*;
use bevy::sprite::Anchor;

fn setup_sprites(mut commands: Commands, asset_server: Res<AssetServer>) {
    commands.spawn(Camera2d);

    // 1. 단색 사각형 (텍스처 없이 UI 박스, 프로토타입 캐릭터 등에 활용)
    commands.spawn((
        Sprite::from_color(Color::srgb(0.2, 0.6, 0.9), Vec2::new(120.0, 80.0)),
        Transform::from_xyz(-220.0, 0.0, 0.0),
    ));

    // 2. 이미지 기반 기본 스프라이트
    let hero_texture: Handle<Image> = asset_server.load("sprites/hero.png");
    commands.spawn((
        Sprite::from_image(hero_texture.clone()),
        Transform::from_xyz(0.0, 0.0, 1.0),
    ));

    // 3. 세부 옵션을 지정한 스프라이트 (크기 고정, 색상 틴트, 하단 기준 앵커)
    commands.spawn((
        Sprite {
            image: hero_texture,
            color: Color::srgba(1.0, 0.7, 0.7, 0.9),
            flip_x: true,
            custom_size: Some(Vec2::new(96.0, 96.0)),
            anchor: Anchor::BottomCenter,
            ..default()
        },
        Transform::from_xyz(220.0, -40.0, 2.0),
    ));
}
```

> [!TIP]
> 픽셀 아트 게임에서는 텍스처가 흐릿하게 확대되지 않도록 `App::new().add_plugins(DefaultPlugins.set(ImagePlugin::default_nearest()))`를 지정해 기본 샘플링 모드를 Nearest-Neighbor로 바꾸는 것이 필수입니다.

## 8.2 Anchor, 피벗, 그리고 Z-정렬(Y-Sorting)

캐릭터의 발끝을 타일 위에 정확히 올리거나 문을 경첩 기준으로 회전시키려면 `Anchor` 설정이 중요합니다. `Anchor::Center`가 기본값이며, `Anchor::BottomCenter`, `Anchor::TopLeft`, 또는 `Anchor::Custom(Vec2::new(x, y))`를 사용할 수 있습니다. 여기서 `Custom` 좌표는 `(-0.5, -0.5)`가 좌하단, `(0.5, 0.5)`가 우상단입니다.

### 탑다운 / 쿼터뷰 게임의 Y-Sorting

2D 렌더링 순서는 `Transform.translation.z` 값으로 결정됩니다. `z`가 큰 엔티티가 작은 엔티티 위에 그려집니다. 탑다운 RPG나 슈터에서는 **아래쪽(`y`가 작은 쪽)에 있는 캐릭터가 위쪽(`y`가 큰 쪽) 캐릭터와 나무 앞에 그려져야** 자연스럽습니다.

```rust
/// 깊이 정렬이 필요한 엔티티에 붙이는 마커 컴포넌트
#[derive(Component)]
struct YSort {
    layer_offset: f32,
}

/// 매 프레임(또는 PostUpdate) Transform.y를 기반으로 z를 갱신
fn apply_y_sort(mut query: Query<(&mut Transform, &YSort)>) {
    for (mut transform, y_sort) in &mut query {
        // y 범위가 약 -10000 ~ +10000이라고 가정하고 z를 작은 음수/양수로 매핑
        transform.translation.z = y_sort.layer_offset - transform.translation.y * 0.001;
    }
}
```

> [!WARNING]
> **Z-파이팅(Z-Fighting)과 카메라 클리핑 주의**: 기본 `Camera2d`는 `z = -1000.0` ~ `1000.0` 범위만 렌더링합니다. `layer_offset`과 Y-정렬 계수를 곱한 값이 이 범위를 벗어나면 스프라이트가 갑자기 사라집니다. 일반적으로 레이어 상수를 명확히 분리하여 관리하세요.

| 레이어 상수 | Z 기준값 | 용도 |
| --- | --- | --- |
| `LAYER_GROUND` | `0.0` | 바닥 타일, 도로, 물 |
| `LAYER_DECALS` | `1.0` | 그림자, 발자국, 혈흔 데칼 |
| `LAYER_ACTORS` | `10.0` | 플레이어, NPC, 장애물 (Y-Sorting 적용 영역) |
| `LAYER_PROJECTILES` | `20.0` | 투사체, 이펙트, 폭발 파티클 |
| `LAYER_FOREGROUND` | `30.0` | 지붕, 구름, 나뭇잎 오버레이 |

## 8.3 SpriteImageMode: 타일링과 9-슬라이스

`SpriteImageMode`를 사용하면 하나의 텍스처로 반복되는 바닥이나 늘려도 모서리가 깨지지 않는 패널을 손쉽게 구현할 수 있습니다.

```rust
use bevy::prelude::*;
use bevy::sprite::{BorderRect, SliceScaleMode, SpriteImageMode};

fn setup_image_modes(mut commands: Commands, asset_server: Res<AssetServer>) {
    // 1. 반복 타일링 (배경, 잔디 스트립, 이동하는 플랫폼)
    commands.spawn((
        Sprite {
            image: asset_server.load("sprites/brick_tile.png"),
            custom_size: Some(Vec2::new(512.0, 128.0)),
            image_mode: SpriteImageMode::Tiled {
                tile_x: true,
                tile_y: true,
                stretch_value: 1.0,
            },
            ..default()
        },
        Transform::from_xyz(0.0, -180.0, 0.0),
    ));

    // 2. 9-슬라이스 (모서리는 원본 유지, 중앙·테두리만 늘림)
    let slicer = TextureSlicer {
        border: BorderRect::square(16.0),
        center_scale_mode: SliceScaleMode::Stretch,
        sides_scale_mode: SliceScaleMode::Tile { stretch_value: 1.0 },
        max_corner_scale: 1.0,
    };

    commands.spawn((
        Sprite {
            image: asset_server.load("sprites/panel_frame.png"),
            custom_size: Some(Vec2::new(360.0, 180.0)),
            image_mode: SpriteImageMode::Sliced(slicer),
            ..default()
        },
        Transform::from_xyz(0.0, 120.0, 1.0),
    ));
}
```

## 8.4 TextureAtlas와 스프라이트 시트 애니메이션

실제 2D 게임에서 수백 개의 개별 PNG 파일을 로드하면 드로우콜(Draw Call)과 GPU 상태 전환 비용이 급증합니다. 대신 여러 프레임을 한 장의 이미지에 모은 **스프라이트 시트(Sprite Sheet)**와 `TextureAtlasLayout`을 사용합니다.

Bevy 0.15에서 `TextureAtlasLayout`은 `Assets<TextureAtlasLayout>` 리소스로 관리되는 에셋이며, `Sprite::texture_atlas` 필드에 레이아웃 핸들과 현재 프레임 `index`를 담아 사용합니다.

```rust
use bevy::prelude::*;

#[derive(Component)]
struct AnimationIndices {
    first: usize,
    last: usize,
}

#[derive(Component, Deref, DerefMut)]
struct AnimationTimer(Timer);

fn setup_sprite_sheet(
    mut commands: Commands,
    asset_server: Res<AssetServer>,
    mut atlas_layouts: ResMut<Assets<TextureAtlasLayout>>,
) {
    let texture = asset_server.load("sprites/player_run_sheet.png");

    // 32x32 픽셀 프레임이 가로 6칸, 세로 1줄로 배치된 시트
    // (패딩이나 오프셋이 있다면 Some(UVec2::new(px, py)) 지정)
    let layout = TextureAtlasLayout::from_grid(UVec2::splat(32), 6, 1, None, None);
    let layout_handle = atlas_layouts.add(layout);

    commands.spawn((
        Sprite::from_atlas_image(
            texture,
            TextureAtlas {
                layout: layout_handle,
                index: 0,
            },
        ),
        Transform::from_scale(Vec3::splat(3.0)),
        AnimationIndices { first: 0, last: 5 },
        AnimationTimer(Timer::from_seconds(0.1, TimerMode::Repeating)),
    ));
}

fn animate_sprite_sheet(
    time: Res<Time>,
    mut query: Query<(&AnimationIndices, &mut AnimationTimer, &mut Sprite)>,
) {
    for (indices, mut timer, mut sprite) in &mut query {
        timer.tick(time.delta());
        if timer.just_finished() {
            if let Some(atlas) = &mut sprite.texture_atlas {
                atlas.index = if atlas.index >= indices.last {
                    indices.first
                } else {
                    atlas.index + 1
                };
            }
        }
    }
}
```

### 비균일 아틀라스 구성

프레임 크기가 제각각인 패킹된 아틀라스라면 `TextureAtlasLayout::new_empty(size)`에 `add_texture(URect::from_corners(...))`를 호출하여 각 영역을 수동 등록할 수 있습니다. 이는 TexturePacker나 Aseprite에서 내보낸 JSON 메타데이터를 파싱할 때 자주 쓰입니다.

## 8.5 2D 프리미티브와 Mesh2d

스프라이트 외에도 원, 캡슐, 다각형, 링 같은 벡터 도형을 렌더링해야 할 때는 `Mesh2d`와 `MeshMaterial2d<ColorMaterial>`을 사용합니다. 히트박스 디버그 표시, 스킬 범위 예고(텔레그래프), 레이저 빔 같은 표현에 매우 유용합니다.

```rust
use bevy::prelude::*;

fn setup_2d_shapes(
    mut commands: Commands,
    mut meshes: ResMut<Assets<Mesh>>,
    mut materials: ResMut<Assets<ColorMaterial>>,
) {
    // 원형 공격 범위 표시
    commands.spawn((
        Mesh2d(meshes.add(Circle::new(64.0))),
        MeshMaterial2d(materials.add(ColorMaterial::from_color(
            Color::srgba(1.0, 0.25, 0.25, 0.35),
        ))),
        Transform::from_xyz(-160.0, 0.0, 1.0),
    ));

    // 정육각형 배지
    commands.spawn((
        Mesh2d(meshes.add(RegularPolygon::new(48.0, 6))),
        MeshMaterial2d(materials.add(ColorMaterial::from_color(
            Color::srgb(0.95, 0.78, 0.2),
        ))),
        Transform::from_xyz(160.0, 0.0, 1.0),
    ));
}
```

## 8.6 타일맵 설계와 구현

2D 게임에서 맵을 구성하는 대표적인 방법은 세 가지입니다.

| 방식 | 장점 | 단점 | 권장 상황 |
| --- | --- | --- | --- |
| **타일마다 `Sprite` 엔티티 생성** | 구현이 매우 단순, 개별 타일 애니메이션/상호작용 쉬움 | 맵이 커지면(예: 200×200 이상) 엔티티 수와 Transform 갱신 비용 증가 | 소형 맵, 프로토타입, 퍼즐 게임 |
| **`bevy_ecs_tilemap` 크레이트** | GPU 청크 배칭으로 수만~수십만 타일을 60fps 이상 렌더링 | 외부 크레이트 의존성, Bevy 버전 호환 확인 필요 | 중·대형 RPG, 2D 샌드박스, 플랫포머 |
| **커스텀 청크 `Mesh` 생성** | 완전한 제어권, 텍스처 블리딩 원천 차단, 충돌 메시 공유 가능 | UV 계산 및 메시 갱신 코드 직접 작성 필요 | 절차적 생성 맵, 높은 성능 요구 프로젝트 |

### 기본 타일맵 구현 예제

아래 예제는 2차원 배열(`TILE_MAP`)과 `TextureAtlasLayout`을 이용해 타일맵을 배치하고, 타일 좌표를 월드 좌표로 변환하는 헬퍼 함수를 분리한 실전 패턴입니다.

```rust
use bevy::prelude::*;

const TILE_SIZE: f32 = 32.0;
const MAP_WIDTH: usize = 8;
const MAP_HEIGHT: usize = 5;

/// 0: 잔디, 1: 흙길, 2: 물, 3: 벽
const TILE_MAP: [[usize; MAP_WIDTH]; MAP_HEIGHT] = [
    [3, 3, 3, 3, 3, 3, 3, 3],
    [3, 0, 0, 1, 1, 0, 2, 3],
    [3, 0, 0, 1, 0, 0, 2, 3],
    [3, 0, 1, 1, 0, 0, 0, 3],
    [3, 3, 3, 3, 3, 3, 3, 3],
];

#[derive(Component)]
struct MapTile {
    grid_x: i32,
    grid_y: i32,
    tile_id: usize,
}

#[derive(Component)]
struct SolidTile;

/// 타일 격자 좌표(좌하단 0,0 기준)를 화면 중앙 기준 월드 좌표로 변환
fn tile_to_world(x: usize, y: usize, width: usize, height: usize, tile_size: f32) -> Vec2 {
    let origin_x = -(width as f32 * tile_size) / 2.0 + tile_size / 2.0;
    let origin_y = (height as f32 * tile_size) / 2.0 - tile_size / 2.0;
    Vec2::new(origin_x + x as f32 * tile_size, origin_y - y as f32 * tile_size)
}

fn spawn_tilemap(
    mut commands: Commands,
    asset_server: Res<AssetServer>,
    mut atlas_layouts: ResMut<Assets<TextureAtlasLayout>>,
) {
    let tileset = asset_server.load("tiles/overworld_tileset.png");
    let layout = atlas_layouts.add(TextureAtlasLayout::from_grid(
        UVec2::splat(16),
        4,
        1,
        // 패딩이 0일 때 텍스처 블리딩이 생기면 1~2px 여백 아틀라스 사용 권장
        None,
        None,
    ));

    for (row_idx, row) in TILE_MAP.iter().enumerate() {
        for (col_idx, &tile_id) in row.iter().enumerate() {
            let world_pos = tile_to_world(col_idx, row_idx, MAP_WIDTH, MAP_HEIGHT, TILE_SIZE);
            let mut entity_cmd = commands.spawn((
                Sprite {
                    image: tileset.clone(),
                    custom_size: Some(Vec2::splat(TILE_SIZE)),
                    texture_atlas: Some(TextureAtlas {
                        layout: layout.clone(),
                        index: tile_id,
                    }),
                    ..default()
                },
                Transform::from_xyz(world_pos.x, world_pos.y, 0.0),
                MapTile {
                    grid_x: col_idx as i32,
                    grid_y: row_idx as i32,
                    tile_id,
                },
            ));

            if tile_id == 2 || tile_id == 3 {
                entity_cmd.insert(SolidTile);
            }
        }
    }
}
```

### 텍스처 블리딩(Seam) 방지 팁

타일맵을 렌더링할 때 타일 사이에 얇은 실선(이음새)이 보이는 현상을 **텍스처 블리딩(Texture Bleeding)**이라고 합니다. 주요 해결책은 다음과 같습니다.

1. **아틀라스 패딩(Extrusion) 추가**: 각 타일 테두리를 1~2픽셀씩 바깥으로 복제해 채우고, `TextureAtlasLayout::from_grid(..., Some(UVec2::splat(2)), Some(UVec2::splat(1)))`처럼 패딩과 오프셋을 명시합니다.
2. **Nearest 필터링 사용**: 픽셀 아트라면 `ImagePlugin::default_nearest()`를 적용합니다.
3. **카메라 스냅 / 정수 배율**: 카메라 좌표를 픽셀 단위로 반올림하거나, 타일 `custom_size`가 월드 픽셀과 정확히 맞도록 조정합니다.

## 8.7 2D 렌더링 성능 최적화 체크리스트

- **동일 텍스처 공유**: `asset_server.load()`는 내부적으로 같은 경로의 핸들을 캐시하지만, 매 프레임 호출하기보다 리소스나 `Handle<Image>` 클론으로 재사용합니다.
- **스프라이트 배칭(Batching) 유지**: Bevy는 동일한 텍스처와 비슷한 Z 순서를 가진 `Sprite`들을 자동으로 하나의 드로우콜로 합칩니다. 중간중간 다른 텍스처가 Z 순서로 번갈아 끼어들면 배칭이 깨집니다.
- **뷰 밖 컬링 활용**: Bevy는 카메라 `Frustum` 밖의 스프라이트를 자동으로 컬링(`ViewVisibility`)하므로, 불필요하게 `custom_size`를 과도하게 크게 두지 마세요.
- **대규모 타일맵 청크화**: 맵 크기가 100×100을 넘어간다면 `bevy_ecs_tilemap` 또는 청크 단위 `Mesh2d`를 도입합니다.

## 요약

- Bevy 0.15에서는 `Sprite` 컴포넌트 하나로 필수 렌더링 컴포넌트가 자동 부착됩니다.
- `Anchor`는 위치·회전 기준점을, `Z` 값과 Y-Sorting은 탑다운 게임의 깊이 표현을 담당합니다.
- `SpriteImageMode::Tiled`와 `Sliced`를 활용하면 반복 배경과 9-슬라이스 UI 프레임을 손쉽게 만들 수 있습니다.
- `TextureAtlasLayout`과 `TextureAtlas`로 여러 프레임을 한 텍스처에 묶어 드로우콜을 줄이고 스프라이트 애니메이션을 구현합니다.
- 타일맵은 프로젝트 규모에 따라 개별 `Sprite` 방식, `bevy_ecs_tilemap`, 커스텀 청크 메시 중 적절한 전략을 선택하며, 텍스처 블리딩 방지를 위해 패딩과 Nearest 필터링을 챙깁니다.

## 연습문제

1. `Sprite::from_color`와 `Anchor::BottomLeft`를 이용해 화면 좌하단에서 시작해 가로로 길어지는 체력 바(HP Bar) 프로토타입을 만들고, 키보드 `A`/`D` 입력으로 `custom_size.x`를 증감시켜 보세요.
2. `TextureAtlasLayout::from_grid`로 4×4 스프라이트 시트에서 걷기 애니메이션(인덱스 `0..=3`)과 공격 애니메이션(인덱스 `4..=7`)을 전환하는 시스템을 작성해 보세요.
3. 본문의 `spawn_tilemap` 예제를 확장하여 마우스가 가리키는 타일의 `(grid_x, grid_y)`를 계산하고, 클릭 시 해당 타일의 `tile_id`를 잔디(`0`)와 벽(`3`)으로 토글하는 간단한 맵 에디터를 구현해 보세요.
4. `YSort` 시스템을 추가하여 두 개 이상의 캐릭터 스프라이트와 나무 스프라이트가 위아래로 교차할 때 자연스럽게 앞뒤가 바뀌는지 확인해 보세요.

---

[◀ 이전: 7장. 입력 처리와 카메라 시스템](ch07-입력처리와카메라시스템.md) | [📖 목차](00-목차.md) | [다음: 9장. 3D 렌더링: PBR 머티리얼과 라이팅 ▶](ch09-3D렌더링_PBR머티리얼과라이팅.md)
