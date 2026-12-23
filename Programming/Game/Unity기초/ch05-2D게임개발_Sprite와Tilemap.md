# 5장. 2D 게임 개발: Sprite와 Tilemap

[◀ 이전: 4장. Transform, 좌표계, 입력 시스템](ch04-Transform_좌표계_입력시스템.md) | [📖 목차](00-목차.md) | [다음: 6장. 3D 기초: 메시, 머티리얼, 라이팅 ▶](ch06-3D기초_메시_머티리얼_라이팅.md)

---

Unity는 3D 엔진으로 출발했지만, 강력한 2D 전용 도구 모음(**2D Sprite**, **Tilemap**, **2D Animation**, **Sprite Atlas**, **2D Physics**, **URP 2D Renderer**)을 내장하고 있어 플랫포머, 메트로배니아, 탑다운 RPG, 퍼즐 등 다양한 2D 장르를 상용 수준으로 제작할 수 있습니다.

이 장에서는 **Sprite 임포트와 9-Slice**, **Sprite Sheet 슬라이싱**, **정렬 계층(Sorting Layer & Order in Layer)**, **Tilemap과 Rule Tile**을 활용한 효율적인 레벨 디자인, 그리고 **2D URP 라이팅**과 **Sprite Atlas 최적화**를 실전 예제와 함께 살펴봅니다.

---

## 5.1 2D 프로젝트 구성과 카메라 설정

Unity 6 LTS에서 **Universal 2D** 템플릿으로 프로젝트를 생성하면 다음 항목들이 자동으로 세팅됩니다.

- **카메라 투영(Projection)**: `Orthographic` (원근감 없는 직교 투영)
- **Scene 뷰**: 2D 모드 활성화 (`X`, `Y` 평면 중심, `+Z`가 화면 안쪽)
- **렌더 파이프라인**: `URP 2D Renderer` (Sprite-Lit/Unlit 셰이더와 2D 라이트 지원)
- **주요 패키지**: `2D Sprite`, `2D Tilemap Editor`, `2D Tilemap Extras`, `2D Animation`

### Orthographic Size와 픽셀 퍼펙트(Pixel Perfect)

직교 카메라의 `Size`는 **화면 높이의 절반이 월드 유닛 몇 개인지**를 의미합니다. 예를 들어 `Size = 5`라면 화면 세로 전체는 `10` 월드 유닛입니다.

| 해상도 (세로) | Pixels Per Unit (PPU) | 권장 Orthographic Size | 계산식 |
| --- | --- | --- | --- |
| 1080px | 100 | `5.4` | `(1080 / 100) / 2` |
| 720px | 32 | `11.25` | `(720 / 32) / 2` |
| 180px (레트로 픽셀) | 16 | `5.625` | `(180 / 16) / 2` |

> **팁:** 도트(Pixel Art) 게임에서는 이미지 임포트 설정에서 `Filter Mode = Point (no filter)`, `Compression = None`으로 설정하고, **2D Pixel Perfect**(`PixelPerfectCamera`) 컴포넌트를 카메라에 추가해 픽셀이 뭉개지거나 떨리는 현상(Shimmering)을 방지하세요.

---

## 5.2 Sprite 임포트, 슬라이싱, 9-Slice

프로젝트에 PNG 이미지를 추가한 뒤 인스펙터에서 `Texture Type`을 **`Sprite (2D and UI)`** 로 설정하면 2D 에셋으로 사용할 수 있습니다.

### 핵심 임포트 설정 표

| 속성 | 의미 및 권장값 |
| --- | --- |
| **Sprite Mode** | 단일 이미지면 `Single`, 여러 프레임이 묶인 시트면 `Multiple` |
| **Pixels Per Unit (PPU)** | 1 월드 유닛(1m)에 들어갈 픽셀 수. 타일 크기와 통일 권장(예: 16, 32, 64, 100) |
| **Mesh Type** | 투명 여백이 많은 스프라이트는 `Tight`(성능 유리), 타일/반복 배경은 `Full Rect` |
| **Pivot** | 캐릭터는 `Bottom Center`(발바닥 기준 배치 유리), 발사체/아이템은 `Center` |
| **Generate Mip Maps** | 2D에서는 보통 `Off` (흐릿해짐 방지) |

### Sprite Editor로 시트 분할하기

`Sprite Mode = Multiple`로 설정하고 **Apply**를 누른 뒤 **Open Sprite Editor**를 엽니다.

1. 좌상단 **Slice** 메뉴를 엽니다.
2. **Type**을 선택합니다.
   - `Automatic`: 투명 영역을 감지해 자동으로 잘라줍니다(비균일 아이콘에 적합).
   - `Grid By Cell Size`: `32×32`, `64×64` 등 일정 간격의 캐릭터 시트에 가장 정확합니다.
   - `Grid By Cell Count`: 행과 열 개수로 균등 분할합니다.
3. **Apply**를 클릭하면 Project 창에서 이미지 아래에 개별 스프라이트 하위 에셋이 생성됩니다.

### 9-Slice (테두리 보존 확장)

UI 버튼이나 발판처럼 크기를 늘려도 모서리가 찌그러지면 안 되는 이미지는 **9-Slice**를 사용합니다. Sprite Editor에서 네 방향 초록색 **Border** 선을 드래그해 모서리 영역을 지정한 뒤, `SpriteRenderer`의 **Draw Mode**를 `Sliced` 또는 `Tiled`로 변경하고 `Size`를 조절합니다.

---

## 5.3 렌더링 순서 제어: Sorting Layer와 Z-Sorting

2D 게임에서 캐릭터가 배경 앞으로 나오고, 전경 풀숲 뒤로 숨게 하려면 렌더링 순서를 명확히 설계해야 합니다. Unity는 다음 우선순위로 그립니다.

```text
1. Sorting Layer (프로젝트 설정에서 지정한 레이어 순서, 아래쪽이 화면 앞)
2. Order in Layer (같은 레이어 내 정수 값, 클수록 화면 앞)
3. Camera와의 거리 / Y축 정렬 (Custom Axis Sort 설정 시)
```

### 권장 Sorting Layer 구성 예시

| 순서 (뒤 → 앞) | Sorting Layer | 배치 대상 |
| --- | --- | --- |
| 1 | `Background` | 하늘, 먼 산, 패럴랙스 배경 |
| 2 | `Tilemap_Ground` | 지형, 바닥, 벽 타일 |
| 3 | `Props` | 상자, 깃발, 장식 오브젝트 |
| 4 | `Characters` | 플레이어, NPC, 몬스터 |
| 5 | `Effects` | 폭발, 검기, 파티클 이펙트 |
| 6 | `Foreground` | 화면 앞쪽 풀숲, 기둥, 안개 |

### 탑다운(Top-Down) 2D Y-Sorting 설정

2.5D 탑다운 RPG에서는 **아래쪽(`Y`가 작은) 캐릭터가 위쪽(`Y`가 큰) 캐릭터를 가려야** 자연스럽습니다.
- **Project Settings > Graphics > Camera Settings**에서 `Transparency Sort Mode`를 **`Custom Axis`** 로 바꾸고 `Transparency Sort Axis`를 **`(0, 1, 0)`** 으로 지정합니다.
- 모든 캐릭터와 나무 스프라이트의 `Pivot`을 `Bottom Center`로 맞추면 별도 스크립트 없이도 발 위치 기준의 정확한 깊이 정렬이 이루어집니다.

### SpriteRenderer 제어 코드 예제

피격 시 반짝임(Hit Flash)과 방향 전환(`flipX`)은 가장 자주 쓰는 2D 연출입니다.

```csharp
using System.Collections;
using UnityEngine;

[RequireComponent(typeof(SpriteRenderer))]
public class SpriteFeedback2D : MonoBehaviour
{
    [SerializeField] private Color hitColor = new Color(1f, 0.35f, 0.35f, 1f);
    [SerializeField] private float flashDuration = 0.12f;

    private SpriteRenderer spriteRenderer;
    private Color originalColor;
    private Coroutine flashCoroutine;

    private void Awake()
    {
        spriteRenderer = GetComponent<SpriteRenderer>();
        originalColor = spriteRenderer.color;
    }

    public void SetFacing(float horizontalInput)
    {
        if (horizontalInput > 0.01f)
        {
            spriteRenderer.flipX = false;
        }
        else if (horizontalInput < -0.01f)
        {
            spriteRenderer.flipX = true;
        }
    }

    public void PlayHitFlash()
    {
        if (flashCoroutine != null)
        {
            StopCoroutine(flashCoroutine);
        }
        flashCoroutine = StartCoroutine(HitFlashRoutine());
    }

    private IEnumerator HitFlashRoutine()
    {
        spriteRenderer.color = hitColor;
        yield return new WaitForSeconds(flashDuration);
        spriteRenderer.color = originalColor;
        flashCoroutine = null;
    }
}
```

---

## 5.4 Tilemap과 Rule Tile로 레벨 디자인하기

수백 개의 지형 스프라이트를 일일이 배치하면 계층 창이 지저분해지고 드로우 콜도 급증합니다. **Tilemap**은 격자(`Grid`) 단위로 타일을 칠해 빠르고 깔끔하게 스테이지를 구축하고, 여러 타일을 하나의 메시/콜라이더로 병합해 성능까지 챙깁니다.

### Tilemap 생성 절차

1. Hierarchy 우클릭 → **2D Object > Tilemap > Rectangular** (아이소메트릭·육각형도 지원).
2. 자동으로 생성되는 계층:
   ```text
   Grid (Grid 컴포넌트: Cell Size 조절)
    ├── GroundTilemap (Tilemap + TilemapRenderer + TilemapCollider2D)
    ├── DecorationTilemap (충돌 없는 장식용)
    └── HazardTilemap (가시, 용암 등 Is Trigger 전용)
   ```
3. **Window > 2D > Tile Palette**를 열어 새 팔레트를 만들고, 잘라 둔 타일 스프라이트를 드래그해 배치합니다.

### Tilemap 충돌체 최적화 (`Composite Collider 2D`)

타일마다 개별 박스 콜라이더가 생기면 캐릭터가 타일 이음새에 걸려 멈추는 현상(Ghost Collision)이 발생합니다. 다음 조합이 정석입니다.

1. `Tilemap` 오브젝트에 **`Tilemap Collider 2D`** 추가 후 `Composite Operation`을 **`Merge`** 로 설정.
2. **`Composite Collider 2D`** 를 추가하면 **`Rigidbody 2D`** 가 자동으로 붙습니다.
3. `Rigidbody 2D`의 **Body Type**을 **`Static`** 으로 설정합니다.

이제 인접한 타일들의 경계선이 하나로 합쳐져 매끄럽고 빠른 물리 충돌체가 완성됩니다.

### Rule Tile (자동 타일링)

`2D Tilemap Extras` 패키지가 설치되어 있으면 **Create > 2D > Tiles > Rule Tile**을 만들 수 있습니다. 인접 8방향에 같은 타일이 있는지 여부에 따라 모서리·중앙·벽면 스프라이트를 **자동으로 선택**합니다.

- 초록색 화살표(`This`): 같은 Rule Tile이 있어야 함
- 빨간색 `X`(`Not This`): 비어 있거나 다른 타일이어야 함
- 빈칸: 상관없음

Rule Tile을 한 번만 세팅해 두면 브러시로 아무렇게나 칠해도 자연스러운 지형 테두리가 자동으로 완성됩니다.

### 스크립트에서 런타임 Tilemap 제어하기

파괴 가능한 블록이나 동적 발판은 스크립트에서 `Tilemap.SetTile()`과 `GetTile()`로 제어합니다.

```csharp
using UnityEngine;
using UnityEngine.Tilemaps;

public class BreakableTileController : MonoBehaviour
{
    [SerializeField] private Tilemap targetTilemap;
    [SerializeField] private ParticleSystem breakEffectPrefab;

    public bool TryBreakTileAtWorldPos(Vector3 worldPosition)
    {
        // 월드 좌표를 타일맵의 셀 좌표(Vector3Int)로 변환
        Vector3Int cellPos = targetTilemap.WorldToCell(worldPosition);
        TileBase existingTile = targetTilemap.GetTile(cellPos);

        if (existingTile == null)
        {
            return false;
        }

        // 타일 제거 (null 대입)
        targetTilemap.SetTile(cellPos, null);

        // 이펙트를 타일 정중앙 월드 좌표에 생성
        if (breakEffectPrefab != null)
        {
            Vector3 centerWorldPos = targetTilemap.GetCellCenterWorld(cellPos);
            Instantiate(breakEffectPrefab, centerWorldPos, Quaternion.identity);
        }

        return true;
    }

    public void PlaceTileAtWorldPos(Vector3 worldPosition, TileBase tileToPlace)
    {
        Vector3Int cellPos = targetTilemap.WorldToCell(worldPosition);
        targetTilemap.SetTile(cellPos, tileToPlace);
    }
}
```

---

## 5.5 2D URP 라이팅과 패럴랙스 배경

### URP 2D 라이트 종류

URP 2D Renderer 환경에서는 `Sprite-Lit-Default` 머티리얼을 사용하는 스프라이트가 2D 광원에 반응합니다.

| 라이트 타입 | 특징 및 활용 |
| --- | --- |
| **Global Light 2D** | 씬 전체의 기본 밝기(낮/밤 분위기 연출). 보통 레이어당 1개 사용 |
| **Spot Light 2D** | 횃불, 손전등, 가로등처럼 원형/부채꼴로 퍼지는 국부 광원 |
| **Freeform Light 2D** | 다각형 형태로 자유롭게 빛 영역을 그릴 때 사용 (창문 햇살, 네온) |
| **Sprite Light 2D** | 특정 스프라이트 모양을 그대로 빛 마스크로 사용 |

> **팁:** 그림자까지 표현하고 싶다면 장애물 오브젝트에 **`Shadow Caster 2D`** 컴포넌트를 붙이고 2D 라이트의 **Shadows** 옵션을 켜세요.

### 패럴랙스(Parallax) 스크롤 배경

원경은 천천히, 근경은 빠르게 움직이게 하면 평면적인 2D 게임에 깊은 입체감이 생깁니다.

```csharp
using UnityEngine;

public class ParallaxLayer : MonoBehaviour
{
    [SerializeField] private Transform cameraTransform;
    [Range(0f, 1f)]
    [SerializeField] private float parallaxFactor = 0.5f; // 0: 고정, 1: 카메라와 동일 속도

    private Vector3 previousCamPos;

    private void Start()
    {
        if (cameraTransform == null && Camera.main != null)
        {
            cameraTransform = Camera.main.transform;
        }
        previousCamPos = cameraTransform.position;
    }

    private void LateUpdate()
    {
        Vector3 delta = cameraTransform.position - previousCamPos;
        transform.position += new Vector3(delta.x * parallaxFactor, delta.y * parallaxFactor, 0f);
        previousCamPos = cameraTransform.position;
    }
}
```

---

## 5.6 Sprite Atlas로 드로우 콜 최적화

개별 스프라이트 50장을 씬에 배치하면 텍스처 바인딩이 자주 바뀌어 드로우 콜(Draw Call)이 늘어납니다. **Sprite Atlas**(`Create > 2D > Sprite Atlas`)를 만들어 관련된 스프라이트 폴더를 `Objects for Packing`에 추가하면 Unity가 런타임/빌드 시 자동으로 한 장의 큰 텍스처로 묶어줍니다.

| 체크 항목 | 권장 설정 |
| --- | --- |
| **Allow Rotation** | `Off` (UI나 타일맵 UV 오차 방지) |
| **Tight Packing** | `On` (여백 최소화), 타일 깨짐이 있으면 `Off` |
| **Padding** | `2`~`4` px (인접 스프라이트 색 번짐 방지) |
| **Include in Build** | `On` |

---

## 5.7 흔한 실수와 해결책

| 증상 | 원인 | 해결 방법 |
| --- | --- | --- |
| 타일 사이에 1px 흰 줄/검은 줄이 보임 | 텍스처 필터링 번짐 또는 Anti-Aliasing | Sprite Atlas에 타일 포함(`Padding >= 2`) 및 `Generate Mip Maps` 끄기 |
| 2D 라이트를 넣었는데 화면이 새까맣게 됨 | 씬에 `Global Light 2D`가 없음 | `Light > Global Light 2D` 추가 후 `Intensity`를 `0.6~1.0`으로 설정 |
| `Tilemap` 위에서 이동 시 턱에 걸림 | 개별 타일 콜라이더 이음새 충돌 | `TilemapCollider2D` (`Composite Operation: Merge`) + `CompositeCollider2D` + `Rigidbody2D(Static)` 조합 적용 |
| 도트 캐릭터가 움직일 때 떨림 | 카메라 위치와 스프라이트 픽셀 그리드 불일치 | `PixelPerfectCamera` 적용 및 PPU 통일 |

---

## 요약

1. 2D 게임은 **Orthographic 카메라**와 일관된 **Pixels Per Unit(PPU)** 기준으로 씬을 설계하며, 도트 아트는 `Filter Mode = Point`와 `PixelPerfectCamera`를 사용합니다.
2. 렌더링 순서는 **Sorting Layer → Order in Layer → Custom Axis Sort** 순으로 결정됩니다.
3. **Tilemap + Rule Tile + Composite Collider 2D** 조합은 레벨 디자인 속도와 물리 안정성을 동시에 높여줍니다.
4. **URP 2D Light**, **Parallax 배경**, 그리고 **Sprite Atlas**를 활용하면 시각적 완성도와 렌더링 성능을 모두 확보할 수 있습니다.

---

## 연습문제

1. **기본 플랫포머 맵 제작**: `Ground`, `Props`, `Hazard` 3개의 Tilemap 레이어를 만들고, `Ground`에는 `Composite Collider 2D`를 적용해 캐릭터가 걸리지 않고 이동하는 스테이지를 구성하세요.
2. **Rule Tile 만들기**: 3×3 기본 지형 타일 이미지를 사용해 모서리와 중앙이 자동으로 배치되는 `Rule Tile`을 생성하고, 동굴 형태의 맵을 그려보세요.
3. **런타임 블록 설치·파괴**: 마우스 클릭 위치에 `WorldToCell`과 `SetTile`을 이용해 좌클릭 시 블록을 파괴하고, 우클릭 시 블록을 설치하는 스크립트를 작성하세요.
4. **패럴랙스 배경 적용**: 하늘(0.05), 먼 산(0.2), 가까운 나무(0.6) 3개 레이어에 `ParallaxLayer`를 적용해 카메라 이동에 따른 입체감을 확인하세요.

---

[◀ 이전: 4장. Transform, 좌표계, 입력 시스템](ch04-Transform_좌표계_입력시스템.md) | [📖 목차](00-목차.md) | [다음: 6장. 3D 기초: 메시, 머티리얼, 라이팅 ▶](ch06-3D기초_메시_머티리얼_라이팅.md)
