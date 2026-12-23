# 9장. UI 시스템: uGUI와 UI Toolkit

[◀ 이전: 8장. 애니메이션과 Animator 상태 머신](ch08-애니메이션과Animator상태머신.md) | [📖 목차](00-목차.md) | [다음: 10장. 오디오 시스템과 파티클 이펙트 ▶](ch10-오디오시스템과파티클이펙트.md)

---

게임 UI(User Interface)는 체력바와 탄약 같은 HUD부터 인벤토리, 상점, 설정 메뉴, 월드 공간의 데미지 숫자까지 플레이어와 게임 시스템을 잇는 핵심 접점입니다. Unity 6 LTS에서는 오랫동안 실무 표준으로 자리 잡은 **uGUI(`com.unity.ugui`, TextMeshPro 통합)**와 웹 표준에 가까운 선언형 구조의 **UI Toolkit(UXML/USS/런타임 데이터 바인딩)** 두 가지 UI 시스템을 모두 제공합니다.

이 장에서는 두 시스템의 아키텍처 차이와 선택 기준을 먼저 정리하고, uGUI의 `Canvas`·`RectTransform`·레이아웃·TextMeshPro 실무 패턴, 그리고 UI Toolkit의 UXML/USS·이벤트·데이터 바인딩 예제를 함께 다룹니다.

---

## 1. uGUI vs UI Toolkit 비교와 선택 기준

| 비교 항목 | uGUI (`Canvas` + `GameObject`) | UI Toolkit (`UIDocument` + UXML/USS) |
| :--- | :--- | :--- |
| **구조** | 씬 하이어라키의 `GameObject` 기반 | 독립된 Visual Tree 기반(HTML/CSS와 유사) |
| **스타일링** | 인스펙터, 프리팹, 컴포넌트 조합 | USS(Unity Style Sheets)로 전역/재사용 스타일 분리 |
| **레이아웃** | `RectTransform` 앵커 + Layout Group | Flexbox 표준 엔진(해상도 대응 및 중첩 레이아웃에 강점) |
| **월드 공간 UI** | `World Space Canvas`로 즉시 구현 가능 | Unity 6에서 지원 확대 중이나 uGUI가 여전히 직관적 |
| **셰이더/파티클 연출** | 머티리얼 교체, 애니메이션, 커스텀 셰이더 용이 | 벡터/스타일 전환 중심(복잡한 3D/파티클 합성은 제한적) |
| **성능 특성** | 정적/동적 Canvas 분리 필수(리빌드 비용) | 레이아웃·리페인트 최적화 우수, 드로우콜 자동 배칭 유리 |

> [!TIP]
> **실무 권장 전략**: Unity 6 LTS 기준, 인벤토리·설정·로비처럼 구조가 복잡하고 텍스트·리스트가 많은 화면에는 **UI Toolkit**이 유지보수성이 뛰어납니다. 반대로 캐릭터 머리 위 체력바(World Space), 화려한 셰이더 이펙트가 들어가는 HUD, 기존 에셋 스토어 UI 패키지를 활용하는 경우에는 **uGUI**가 여전히 빠르고 안정적입니다.

---

## 2. uGUI 핵심: Canvas와 RectTransform

모든 uGUI 요소는 반드시 `Canvas` 컴포넌트의 자식이어야 합니다.

### Canvas Render Mode 3종

1. **Screen Space - Overlay**: 모든 3D/2D 씬 렌더링 이후 화면 최상단에 직접 그립니다. 카메라 설정과 무관하며 일반 HUD·팝업의 기본 선택입니다.
2. **Screen Space - Camera**: 지정된 카메라 앞 일정 거리에 평면을 두고 그립니다. UI 위에 3D 모델이나 파티클 이펙트를 올리고 싶을 때 사용합니다.
3. **World Space**: 씬 안의 3D 오브젝트처럼 배치됩니다. 몬스터 머리 위 체력바, VR/AR 인터페이스, 모니터 속 UI 등에 사용합니다.

### 해상도 대응: Canvas Scaler

모바일·PC의 다양한 해상도와 비율에 대응하려면 `Canvas Scaler`를 다음과 같이 설정합니다.

- **UI Scale Mode**: `Scale With Screen Size`
- **Reference Resolution**: 프로젝트 기준 해상도(예: `1920 x 1080`)
- **Screen Match Mode**: `Match Width Or Height` (가로/세로 비율 변화에 맞춰 `0.5` 근처 또는 가로 고정 `0` / 세로 고정 `1` 선택)

### RectTransform의 Anchors와 Pivot

- **Anchors(앵커)**: 부모 RectTransform을 기준으로 내 모서리가 어디에 고정될지 결정합니다.
  - 앵커가 한 점으로 모여 있으면(`min == max`) 고정 크기 유지.
  - 앵커가 영역으로 펼쳐져 있으면(`min != max`) 부모 크기에 맞춰 자동 신축(Stretch).
- **Pivot(피벗)**: 자신의 회전·스케일·위치 기준점입니다(예: 체력바를 왼쪽에서 오른쪽으로 줄이고 싶으면 `Pivot X = 0`).

### Layout Group과 Content Size Fitter

`HorizontalLayoutGroup`, `VerticalLayoutGroup`, `GridLayoutGroup`을 사용하면 자식 UI를 자동 정렬합니다. 여기에 `ContentSizeFitter`를 조합하면 텍스트 길이나 아이템 개수에 따라 컨테이너 크기가 자동으로 늘어납니다.

---

## 3. uGUI 최적화 원칙과 TextMeshPro 실전

Unity 6에서는 TextMeshPro(`TMPro`)가 `com.unity.ugui` 패키지에 통합되어 기본 텍스트 컴포넌트로 사용됩니다. 기존 레거시 `Text`보다 SDF(Signed Distance Field) 렌더링 덕분에 확대·축소 시에도 글자가 선명하게 유지됩니다.

### uGUI 핵심 최적화: Static / Dynamic Canvas 분리

uGUI는 하나의 `Canvas` 안에서 **단 하나의 요소(예: 타이머 숫자, 체력바)만 바뀌어도 그 Canvas 전체의 메시를 리빌드(Rebuild)**합니다.

```mermaid
flowchart TD
    Root["UI 루트"] --> Static["Canvas_Static<br/>(배경 프레임, 고정 아이콘, 라벨)"]
    Root --> Dynamic["Canvas_HUD_Dynamic<br/>(매 프레임 변하는 HP바, 타이머, 점수)"]
    Root --> Popup["Canvas_Popup<br/>(열고 닫는 인벤토리/설정 창)"]
```

- 장식용 이미지나 클릭할 필요 없는 텍스트는 **Raycast Target** 체크를 반드시 해제하세요. `GraphicRaycaster`가 매 프레임 검사하는 대상이 줄어듭니다.
- `SetActive(false)` 대신 자주 여닫는 패널은 `CanvasGroup`의 `alpha`, `interactable`, `blocksRaycasts`를 토글하면 GC와 리빌드 스파이크를 줄일 수 있습니다.

### 실무 예제: 체력바 & 데미지 팝업 HUD 컨트롤러 (uGUI)

```csharp
using TMPro;
using UnityEngine;
using UnityEngine.UI;

public class PlayerHudView : MonoBehaviour
{
    [Header("체력 UI")]
    [SerializeField] private Slider healthSlider;
    [SerializeField] private Image healthFillImage;
    [SerializeField] private TMP_Text healthText;
    [SerializeField] private Gradient healthColorGradient;

    [Header("점수 UI")]
    [SerializeField] private TMP_Text scoreText;

    private float _displayedRatio = 1f;
    private float _targetRatio = 1f;

    public void SetHealth(int current, int max)
    {
        int clampedMax = Mathf.Max(1, max);
        int clampedCurrent = Mathf.Clamp(current, 0, clampedMax);
        _targetRatio = (float)clampedCurrent / clampedMax;

        // C# 문자열 보간으로 간단히 표시 (매 프레임 호출 시에는 값이 바뀔 때만 갱신)
        healthText.SetText("{0} / {1}", clampedCurrent, clampedMax);
    }

    public void SetScore(int score)
    {
        scoreText.SetText("SCORE {0}", score);
    }

    private void Update()
    {
        if (Mathf.Approximately(_displayedRatio, _targetRatio))
            return;

        _displayedRatio = Mathf.MoveTowards(_displayedRatio, _targetRatio, Time.deltaTime * 3.5f);
        healthSlider.value = _displayedRatio;
        healthFillImage.color = healthColorGradient.Evaluate(_displayedRatio);
    }
}
```

> [!NOTE]
> `TMP_Text.SetText("{0} / {1}", a, b)` 오버로드를 사용하면 일반 문자열 보간(`$"{a} / {b}"`)과 달리 **힙 메모리 할당(GC Alloc)을 크게 줄일 수** 있습니다.

---

## 4. UI Toolkit 실전: UXML, USS, C# 컨트롤러

UI Toolkit은 **구조(UXML)**, **스타일(USS)**, **로직(C#)**을 명확하게 분리합니다. 에디터 도구뿐만 아니라 런타임 게임 UI에서도 `UIDocument` 컴포넌트와 `PanelSettings` 에셋을 연결해 바로 사용할 수 있습니다.

### 1) 구조 정의: `PauseMenu.uxml`

```xml
<ui:UXML xmlns:ui="UnityEngine.UIElements">
    <Style src="PauseMenu.uss" />
    <ui:VisualElement name="overlay" class="overlay">
        <ui:VisualElement class="panel">
            <ui:Label text="일시 정지" class="title" />
            <ui:Label name="stage-label" text="STAGE 1" class="subtitle" />
            <ui:Slider name="bgm-slider" label="BGM 볼륨" low-value="0" high-value="1" value="0.8" />
            <ui:Button name="resume-button" text="계속하기" class="btn primary" />
            <ui:Button name="quit-button" text="타이틀로" class="btn" />
        </ui:VisualElement>
    </ui:VisualElement>
</ui:UXML>
```

### 2) 스타일 정의: `PauseMenu.uss`

```css
.overlay {
    flex-grow: 1;
    justify-content: center;
    align-items: center;
    background-color: rgba(10, 14, 24, 0.72);
}

.panel {
    width: 360px;
    padding: 24px;
    border-radius: 12px;
    background-color: rgb(28, 34, 48);
    border-width: 1px;
    border-color: rgb(68, 84, 118);
}

.title {
    font-size: 28px;
    -unity-font-style: bold;
    color: rgb(240, 244, 255);
    -unity-text-align: middle-center;
    margin-bottom: 6px;
}

.subtitle {
    font-size: 14px;
    color: rgb(160, 178, 210);
    -unity-text-align: middle-center;
    margin-bottom: 18px;
}

.btn {
    height: 44px;
    margin-top: 10px;
    border-radius: 8px;
    font-size: 16px;
}

.btn.primary {
    background-color: rgb(66, 133, 244);
    color: white;
}

.btn:hover {
    scale: 1.02 1.02;
}
```

### 3) 로직 연결: `PauseMenuPresenter.cs`

UI Toolkit에서는 `OnEnable`에서 요소를 조회(`Q<T>`)하고 콜백을 등록한 뒤, `OnDisable`에서 반드시 해제해 메모리 누수를 방지합니다.

```csharp
using System;
using UnityEngine;
using UnityEngine.UIElements;

[RequireComponent(typeof(UIDocument))]
public class PauseMenuPresenter : MonoBehaviour
{
    public event Action OnResumeRequested;
    public event Action OnQuitRequested;
    public event Action<float> OnBgmVolumeChanged;

    private VisualElement _overlay;
    private Label _stageLabel;
    private Slider _bgmSlider;
    private Button _resumeButton;
    private Button _quitButton;

    private UIDocument _document;

    private void Awake()
    {
        _document = GetComponent<UIDocument>();
    }

    private void OnEnable()
    {
        VisualElement root = _document.rootVisualElement;
        _overlay = root.Q<VisualElement>("overlay");
        _stageLabel = root.Q<Label>("stage-label");
        _bgmSlider = root.Q<Slider>("bgm-slider");
        _resumeButton = root.Q<Button>("resume-button");
        _quitButton = root.Q<Button>("quit-button");

        _resumeButton.clicked += HandleResumeClicked;
        _quitButton.clicked += HandleQuitClicked;
        _bgmSlider.RegisterValueChangedCallback(HandleBgmChanged);
    }

    private void OnDisable()
    {
        if (_resumeButton != null) _resumeButton.clicked -= HandleResumeClicked;
        if (_quitButton != null) _quitButton.clicked -= HandleQuitClicked;
        if (_bgmSlider != null) _bgmSlider.UnregisterValueChangedCallback(HandleBgmChanged);
    }

    public void Show(string stageName, float currentBgmVolume)
    {
        _stageLabel.text = stageName;
        _bgmSlider.SetValueWithoutNotify(currentBgmVolume);
        _overlay.style.display = DisplayStyle.Flex;
    }

    public void Hide()
    {
        _overlay.style.display = DisplayStyle.None;
    }

    private void HandleResumeClicked() => OnResumeRequested?.Invoke();
    private void HandleQuitClicked() => OnQuitRequested?.Invoke();
    private void HandleBgmChanged(ChangeEvent<float> evt) => OnBgmVolumeChanged?.Invoke(evt.newValue);
}
```

> [!TIP]
> **SetValueWithoutNotify**: 슬라이더나 토글을 코드로 초기화할 때 `value = x` 대신 `SetValueWithoutNotify(x)`를 사용하면 불필요한 변경 콜백 재호출과 무한 루프를 막을 수 있습니다.

---

## 5. UI 아키텍처 모범 사례: 로직과 뷰 분리

게임 플레이 로직(`PlayerHealth`, `Inventory`)이 `Slider`나 `TMP_Text`를 직접 참조하면 UI 디자인을 바꿀 때마다 핵심 로직이 깨집니다.

- **이벤트 기반 단방향 흐름**: `PlayerHealth`는 `event Action<int, int> OnHealthChanged`만 발행하고, UI View/Presenter가 이를 구독해 화면만 갱신합니다.
- **UI 내 게임 상태 변경 금지**: 버튼 클릭 시 바로 씬을 파괴하거나 데미지를 주지 말고 `OnResumeRequested` 같은 의도(Intent) 이벤트를 게임 매니저로 올려보냅니다.
- **입력 시스템 연동**: UI가 열려 있을 때 플레이어 이동/공격 입력을 막고, `EventSystem`의 `InputSystemUIInputModule`과 연동해 키보드/게임패드 포커스 이동(`firstSelectedGameObject`)까지 챙깁니다.

---

## 요약

- **uGUI**는 World Space UI와 화려한 연출·에셋 호환성에 강하고, **UI Toolkit**은 UXML/USS 기반 구조 분리와 복잡한 메뉴 레이아웃·유지보수에 강합니다.
- uGUI에서는 `Canvas Scaler`로 해상도 대응을 잡고, **Static / Dynamic Canvas 분리** 및 불필요한 `Raycast Target` 해제로 리빌드 비용을 줄입니다.
- Unity 6에 통합된 TextMeshPro의 `SetText` 포맷 오버로드로 GC 할당을 줄일 수 있습니다.
- UI Toolkit은 `OnEnable`에서 `Q<T>` 조회 및 콜백 등록, `OnDisable`에서 콜백 해제를 짝지어 관리하며 초기화 시 `SetValueWithoutNotify`를 활용합니다.

## 연습문제

1. uGUI로 `Canvas_Static`과 `Canvas_Dynamic`을 분리하여, 점수 증가 버튼과 타이머 텍스트를 구현하고 `Window > Analysis > Profiler`에서 UI 리빌드 범위를 확인해 보세요.
2. `PlayerHudView`에 데미지를 받았을 때 잠시 흰색으로 깜빡이는 효과 또는 잔상 게이지(Delayed Damage Bar)를 추가해 보세요.
3. UI Toolkit으로 `PauseMenu.uxml` / `PauseMenu.uss` / `PauseMenuPresenter.cs`를 구성하고, `Escape` 키로 메뉴를 열고 닫으며 `Time.timeScale`을 제어해 보세요.
4. `GameSettings` UI에 해상도 선택 드롭다운(`DropdownField`)과 전체 화면 토글(`Toggle`)을 추가하고 변경 사항을 이벤트로 전달하도록 확장해 보세요.

---

[◀ 이전: 8장. 애니메이션과 Animator 상태 머신](ch08-애니메이션과Animator상태머신.md) | [📖 목차](00-목차.md) | [다음: 10장. 오디오 시스템과 파티클 이펙트 ▶](ch10-오디오시스템과파티클이펙트.md)
