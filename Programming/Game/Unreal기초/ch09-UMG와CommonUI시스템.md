# 9장. UMG와 CommonUI 시스템

[◀ 이전: 8장. 스켈레탈 메시와 Animation Blueprint](ch08-스켈레탈메시와AnimationBlueprint.md) | [📖 목차](00-목차.md) | [다음: 10장. 머티리얼 시스템과 Lumen, Nanite ▶](ch10-머티리얼시스템과Lumen_Nanite.md)

---

완성도 높은 3D 게임은 단순히 그래픽만 좋은 것이 아니라, 직관적이고 반응성 뛰어난 **HUD**와 **메뉴 인터페이스**를 갖추고 있습니다. Unreal Engine 5의 UI는 전통적인 **UMG(Unreal Motion Graphics)**를 기반으로 하며, 크로스 플랫폼(PC·콘솔·게임패드·키보드/마우스) 환경에서는 **CommonUI** 플러그인을 결합해 입력 라우팅과 화면 스택을 체계적으로 관리합니다.

이번 장에서는 C++ `UUserWidget` 설계 원칙, `BindWidget` 매크로, **성능을 지키는 이벤트 기반 갱신**, 그리고 **CommonUI의 `UCommonActivatableWidget`과 레이어 스택 아키텍처**를 실무 수준으로 다룹니다.

---

## 9.1 UMG 기본 구조와 C++ `UUserWidget` 연동

UMG의 핵심 철학은 **시각적 레이아웃(Widget Blueprint)**과 **비즈니스/바인딩 로직(C++ `UUserWidget`)**의 분리입니다.

- **디자이너**: WBP(Widget Blueprint)에서 앵커(Anchor), 정렬, 폰트, 컬러, UMG 애니메이션을 자유롭게 편집합니다.
- **프로그래머**: C++ 베이스 클래스에서 위젯 참조를 검증하고, 게임플레이 델리게이트를 구독해 값이 바뀔 때만 UI를 갱신합니다.

### `BindWidget` vs `BindWidgetOptional`

| 메타 지정자 | 동작 | 활용 예 |
| --- | --- | --- |
| `meta = (BindWidget)` | WBP에 **동일한 이름과 타입**의 위젯이 없으면 컴파일 에러 발생 | 필수 요소 (`HealthBar`, `StaminaText`) |
| `meta = (BindWidgetOptional)` | WBP에 해당 위젯이 없어도 컴파일 통과 (`nullptr` 허용) | 플랫폼별/테마별 선택 요소 (`KeyHintIcon`) |
| `meta = (BindWidgetAnim), Transient` | WBP에 정의된 위젯 애니메이션을 C++에서 직접 제어 | 피격 플래시, 레벨업 팝업 애니메이션 |

### 실전 C++ HUD 위젯 구현

```cpp
// PlayerHUDWidget.h
#pragma once

#include "CoreMinimal.h"
#include "Blueprint/UserWidget.h"
#include "PlayerHUDWidget.generated.h"

class UProgressBar;
class UTextBlock;
class UWidgetAnimation;

UCLASS(Abstract, Blueprintable)
class MYACTIONGAME_API UPlayerHUDWidget : public UUserWidget
{
    GENERATED_BODY()

public:
    UFUNCTION(BlueprintCallable, Category = "HUD")
    void UpdateHealth(float CurrentHealth, float MaxHealth);

    UFUNCTION(BlueprintCallable, Category = "HUD")
    void PlayDamageFlash();

protected:
    virtual void NativeConstruct() override;
    virtual void NativeDestruct() override;

    UPROPERTY(meta = (BindWidget))
    TObjectPtr<UProgressBar> HealthProgressBar = nullptr;

    UPROPERTY(meta = (BindWidget))
    TObjectPtr<UTextBlock> HealthValueText = nullptr;

    UPROPERTY(meta = (BindWidgetOptional))
    TObjectPtr<UTextBlock> StatusBadgeText = nullptr;

    UPROPERTY(Transient, meta = (BindWidgetAnim))
    TObjectPtr<UWidgetAnimation> DamageFlashAnim = nullptr;
};
```

```cpp
// PlayerHUDWidget.cpp
#include "UI/PlayerHUDWidget.h"
#include "Components/ProgressBar.h"
#include "Components/TextBlock.h"
#include "Animation/WidgetAnimation.h"

void UPlayerHUDWidget::NativeConstruct()
{
    Super::NativeConstruct();

    if (StatusBadgeText)
    {
        StatusBadgeText->SetText(FText::FromString(TEXT("COMBAT READY")));
    }
}

void UPlayerHUDWidget::NativeDestruct()
{
    // 델리게이트 바인딩을 여기서 반드시 해제해 댕글링 콜백 방지
    Super::NativeDestruct();
}

void UPlayerHUDWidget::UpdateHealth(float CurrentHealth, float MaxHealth)
{
    const float SafeMax = FMath::Max(MaxHealth, KINDA_SMALL_NUMBER);
    const float Percent = FMath::Clamp(CurrentHealth / SafeMax, 0.0f, 1.0f);

    if (HealthProgressBar)
    {
        HealthProgressBar->SetPercent(Percent);

        // 체력 비율에 따른 색상 피드백
        const FLinearColor BarColor = (Percent < 0.3f)
            ? FLinearColor(0.9f, 0.15f, 0.15f, 1.0f)
            : FLinearColor(0.15f, 0.85f, 0.35f, 1.0f);
        HealthProgressBar->SetFillColorAndOpacity(BarColor);
    }

    if (HealthValueText)
    {
        const FText FormattedText = FText::Format(
            NSLOCTEXT("HUD", "HealthFormat", "{0} / {1}"),
            FMath::RoundToInt(CurrentHealth),
            FMath::RoundToInt(MaxHealth)
        );
        HealthValueText->SetText(FormattedText);
    }
}

void UPlayerHUDWidget::PlayDamageFlash()
{
    if (DamageFlashAnim)
    {
        PlayAnimation(DamageFlashAnim, 0.0f, 1, EUMGSequencePlayMode::Forward, 1.0f);
    }
}
```

> [!WARNING]
> **UMG Property Binding 금지 원칙**  
> 디자이너 패널에서 `HealthBar -> Percent -> Create Binding`을 눌러 블루프린트 함수로 바인딩하면 **매 프레임(Tick)마다** 해당 함수가 실행됩니다. UI가 수십 개만 쌓여도 CPU 프레임 시간을 크게 잡아먹습니다. 반드시 위 예제처럼 **값이 변하는 시점에만 델리게이트로 `UpdateHealth()`를 호출하는 이벤트 주도(Push) 방식**을 사용하세요.

---

## 9.2 슬레이트(Slate) 최적화와 Invalidation Box / Retainer Box

모바일·콘솔·고사양 3D 게임 모두에서 UI 드로우 콜과 레이아웃 연산을 줄이는 것이 중요합니다.

- **`Canvas Panel` 남용 금지**: 단순 정렬이라면 `Vertical Box`, `Horizontal Box`, `Overlay`, `Scale Box`를 사용합니다. `Canvas Panel`은 자식마다 별도 레이아웃 패스와 Z-Order 처리를 유발합니다.
- **`Invalidation Box`**: 자주 바뀌지 않는 정적 HUD 영역(미니맵 프레임, 조작 가이드 등)의 버텍스/레이아웃 정보를 캐시해 매 프레임 재계산을 건너뜁니다.
- **`Retainer Box`**: UI를 렌더 타겟 텍스처로 구워 3프레임마다 1번 갱신하거나, 머티리얼을 입혀 곡면/홀로그램 HUD 효과를 낼 때 활용합니다. (단, 렌더 타겟 메모리 비용이 발생하므로 신중히 사용하세요.)
- **`Visibility` 선택**: 상호작용이 필요 없는 장식 텍스트/아이콘은 `Visible` 대신 **`HitTestInvisible`** 또는 **`SelfHitTestInvisible`**로 설정해야 마우스 클릭/포커스 연산 비용이 줄고 뒤쪽 버튼 클릭을 가로채지 않습니다.

---

## 9.3 CommonUI 시스템 도입과 레이어 스택 아키텍처

PC 게임이라도 스팀 덱(Steam Deck)이나 Xbox/DualSense 컨트롤러를 지원하는 것이 기본이 된 시대입니다. 일반 UMG만 사용하면 "ESC 키로 최상위 팝업만 닫기", "게임패드 연결 시 버튼 아이콘 자동 전환", "모달 창 열렸을 때 뒤쪽 입력 차단" 같은 기능을 매번 직접 구현해야 합니다.

**CommonUI** 플러그인은 이 문제를 표준 아키텍처로 해결합니다.

```mermaid
flowchart TB
    Root["Primary Game Layout (W_GameLayout)"]
    Root --> L1["UI.Layer.Game<br/>(플레이 HUD, 체력바, 미니맵)"]
    Root --> L2["UI.Layer.GameMenu<br/>(인벤토리, 스킬트리, 지도)"]
    Root --> L3["UI.Layer.Menu<br/>(일시정지, 설정 메뉴)"]
    Root --> L4["UI.Layer.Modal<br/>(확인/취소 다이얼로그, 에러 팝업)"]
```

각 레이어는 `UCommonActivatableWidgetStack`으로 관리됩니다.
- 스택에 새 위젯이 **Push**되면 최상단 위젯만 입력 포커스를 가집니다.
- 최상단 위젯이 **Deactivate(Pop)**되면 자동으로 이전 위젯에 포커스가 복귀합니다.
- `Enhanced Input`과 연동해 `Game` / `Menu` / `All` 입력 모드가 자동 전환됩니다.

### CommonUI 활성화 설정

`Project.Build.cs`에 필요한 모듈을 추가하고, 에디터 플러그인 메뉴에서 **Common UI Plugin**을 활성화합니다.

```csharp
// MyActionGame.Build.cs
PublicDependencyModuleNames.AddRange(new string[]
{
    "Core",
    "CoreUObject",
    "Engine",
    "InputCore",
    "EnhancedInput",
    "UMG",
    "Slate",
    "SlateCore",
    "CommonUI",
    "CommonInput",
    "GameplayTags"
});
```

### `UCommonActivatableWidget` 기반 메뉴 위젯 작성

```cpp
// PauseMenuWidget.h
#pragma once

#include "CoreMinimal.h"
#include "CommonActivatableWidget.h"
#include "PauseMenuWidget.generated.h"

class UCommonButtonBase;

UCLASS(Abstract, Blueprintable)
class MYACTIONGAME_API UPauseMenuWidget : public UCommonActivatableWidget
{
    GENERATED_BODY()

protected:
    virtual void NativeOnActivated() override;
    virtual void NativeOnDeactivated() override;
    virtual UWidget* NativeGetDesiredFocusTarget() const override;
    virtual TOptional<FUIInputConfig> GetDesiredInputConfig() const override;

    UPROPERTY(meta = (BindWidget))
    TObjectPtr<UCommonButtonBase> ResumeButton = nullptr;

    UPROPERTY(meta = (BindWidget))
    TObjectPtr<UCommonButtonBase> QuitButton = nullptr;

private:
    void HandleResumeClicked();
    void HandleQuitClicked();
};
```

```cpp
// PauseMenuWidget.cpp
#include "UI/PauseMenuWidget.h"
#include "CommonButtonBase.h"
#include "Kismet/KismetSystemLibrary.h"

void UPauseMenuWidget::NativeOnActivated()
{
    Super::NativeOnActivated();

    if (ResumeButton)
    {
        ResumeButton->OnClicked().AddUObject(this, &UPauseMenuWidget::HandleResumeClicked);
    }
    if (QuitButton)
    {
        QuitButton->OnClicked().AddUObject(this, &UPauseMenuWidget::HandleQuitClicked);
    }
}

void UPauseMenuWidget::NativeOnDeactivated()
{
    if (ResumeButton)
    {
        ResumeButton->OnClicked().RemoveAll(this);
    }
    if (QuitButton)
    {
        QuitButton->OnClicked().RemoveAll(this);
    }

    Super::NativeOnDeactivated();
}

UWidget* UPauseMenuWidget::NativeGetDesiredFocusTarget() const
{
    // 게임패드로 메뉴를 열었을 때 첫 포커스가 놓일 버튼 지정
    return ResumeButton;
}

TOptional<FUIInputConfig> UPauseMenuWidget::GetDesiredInputConfig() const
{
    // 메뉴 활성화 동안 게임 입력 차단, 마우스 커서 표시
    return FUIInputConfig(ECommonInputMode::Menu, EMouseCaptureMode::NoCapture);
}

void UPauseMenuWidget::HandleResumeClicked()
{
    DeactivateWidget();
}

void UPauseMenuWidget::HandleQuitClicked()
{
    UKismetSystemLibrary::QuitGame(this, GetOwningPlayer(), EQuitPreference::Quit, false);
}
```

> [!IMPORTANT]
> **게임패드 포커스 관리**  
> `NativeGetDesiredFocusTarget()`을 오버라이드하지 않으면 콘솔/게임패드 유저가 일시정지 메뉴를 열었을 때 어떤 버튼도 선택되지 않은 상태가 되어 UI가 먹통처럼 느껴집니다. 모든 메뉴/모달 위젯에서 기본 포커스 대상 위젯을 반드시 반환하세요.

---

## 9.4 데이터 바인딩과 LocalPlayerSubsystem 연동

UI 위젯이 `ACharacter`나 `AGameMode`를 직접 `Cast`해서 참조하면, 캐릭터가 사망해 리스폰되거나 레벨이 바뀔 때 UI 참조가 쉽게 깨집니다. 실무에서는 **MVC / MVVM** 패턴을 적용해 UI와 게임플레이 객체의 결합도를 낮춥니다.

- **PlayerController / PlayerState**가 HUD를 생성하고 소유합니다.
- **ViewModel / Delegate**: 캐릭터의 `HealthComponent`는 `FOnHealthChanged` 델리게이트만 브로드캐스트하고, UI는 이 델리게이트를 구독만 합니다.
- UE 5.4+에서는 공식 **UMG ViewModel(MVVM)** 플러그인을 활용해 프로퍼티 변경 알림(`UE_MVVM_SET_PROPERTY_VALUE`)으로 코드량 없이도 안전한 이벤트 기반 바인딩을 구성할 수 있습니다.

### 로컬 플레이어 HUD 생성 패턴

```cpp
// MyPlayerController.cpp — BeginPlay에서 로컬 플레이어에게만 UI 생성
void AMyPlayerController::BeginPlay()
{
    Super::BeginPlay();

    // 멀티플레이어 환경에서 원격 클라이언트/서버에 중복 UI가 생성되지 않도록 보호
    if (!IsLocalController() || !HUDWidgetClass)
    {
        return;
    }

    ActiveHUDWidget = CreateWidget<UPlayerHUDWidget>(this, HUDWidgetClass);
    if (ActiveHUDWidget)
    {
        ActiveHUDWidget->AddToViewport(0);
    }
}
```

### 자주 발생하는 실수와 해결 방법

| 증상 | 원인 | 해결책 |
| --- | --- | --- |
| 멀티플레이어 서버/타인 화면에 크래시 | `IsLocalController()` 체크 없이 `CreateWidget` 호출 | 반드시 로컬 컨트롤러에서만 UI 생성 |
| 캐릭터 이동이 안 되고 마우스 클릭만 됨 | UI가 닫힐 때 입력 모드가 `Menu`로 남음 | `CommonUI`의 `GetDesiredInputConfig()` 또는 `FInputModeGameOnly` 복구 |
| 버튼 클릭이 안 먹힘 | 상위 `Overlay`나 이미지가 `Visible` 상태로 입력 가로챔 | 클릭 대상이 아닌 장식 위젯을 `SelfHitTestInvisible` / `HitTestInvisible`로 변경 |
| 위젯이 제거된 뒤 크래시 | `NativeDestruct` / `NativeOnDeactivated`에서 델리게이트 미해제 | 구독 해제와 타이머 클리어를 종료 라이프사이클에 반드시 구현 |

---

## 요약

- `BindWidget` / `BindWidgetOptional` / `BindWidgetAnim`으로 C++ 로직과 WBP 디자인을 깔끔하게 분리합니다.
- 매 프레임 실행되는 UMG Property Binding 대신 **델리게이트 기반 Push 업데이트**를 사용해야 UI CPU 병목을 피할 수 있습니다.
- `HitTestInvisible` 설정, `Canvas Panel` 남용 방지, `Invalidation Box` 활용으로 슬레이트 렌더링 비용을 최적화합니다.
- **CommonUI**의 레이어 스택(`Game`, `GameMenu`, `Menu`, `Modal`)과 `UCommonActivatableWidget`으로 게임패드/키보드 크로스 플랫폼 UX를 표준화합니다.

---

## 연습문제

1. `UPlayerHUDWidget`에 `StaminaProgressBar`를 추가하고, `FOnStaminaChanged` 델리게이트를 구독해 스태미나가 소모·회복될 때만 UI가 갱신되도록 연결하세요.
2. `CommonUI` 플러그인을 활성화하고, `ConfirmDialogWidget`(`UCommonActivatableWidget` 상속)을 작성해 확인/취소 버튼과 `OnConfirmed` 델리게이트를 구현하세요.
3. 게임 내 `Game` 레이어에 HUD가 표시된 상태에서 `ESC` 키를 누르면 `Menu` 레이어에 `UPauseMenuWidget`이 Push 되고, 다시 `ESC` 또는 `Resume` 버튼을 누르면 Pop 되며 게임 입력이 복구되는 흐름을 완성하세요.
4. 현재 프로젝트의 UI 위젯 중 `Visible`로 되어 있는 장식용 이미지/텍스트를 점검하고, `HitTestInvisible`로 변경해 보세요.

---

[◀ 이전: 8장. 스켈레탈 메시와 Animation Blueprint](ch08-스켈레탈메시와AnimationBlueprint.md) | [📖 목차](00-목차.md) | [다음: 10장. 머티리얼 시스템과 Lumen, Nanite ▶](ch10-머티리얼시스템과Lumen_Nanite.md)
