# 5장. Enhanced Input과 캐릭터 이동

[◀ 이전: 4장. 블루프린트와 C++ 하이브리드 설계](ch04-블루프린트와Cpp하이브리드설계.md) | [📖 목차](00-목차.md) | [다음: 6장. GameMode, PlayerController, GameState ▶](ch06-GameMode_PlayerController_GameState.md)

---

언리얼 엔진 5.1부터 기존(Legacy) Input 시스템이 공식적으로 Deprecated 처리되었으며, UE 5.4+에서는 **Enhanced Input System**이 유일한 표준 입력 프레임워크입니다. Enhanced Input은 키 바인딩을 코드나 `.ini`에 정적으로 고정하는 대신, **입력 액션(`UInputAction`)**과 **매핑 컨텍스트(`UInputMappingContext`)**라는 데이터 에셋으로 분리하여 상태(지상, 수영, 탑승, UI)에 따른 입력 전환, 콤보, 차징, 데드존 처리를 선언적으로 구성합니다.

이번 장에서는 `Build.cs` 모듈 설정부터 C++에서 Enhanced Input을 바인딩하는 전체 절차, 트리거와 모디파이어의 동작 원리, 그리고 `ACharacter`와 `UCharacterMovementComponent`를 활용한 현대적인 3인칭 캐릭터 이동·점프·시점 회전 구현을 다룹니다.

---

## 5.1 Enhanced Input 아키텍처 핵심 요소

Enhanced Input은 하드웨어 입력 신호가 캐릭터의 C++ 함수에 도달하기까지 4단계 파이프라인을 거칩니다.

```mermaid
flowchart LR
    HW["하드웨어 입력\n(키보드 / 마우스 / 패드)"] --> IMC["UInputMappingContext\n(우선순위 기반 매핑 테이블)"]
    IMC --> Mod["Modifiers\n(Negate, Swizzle, DeadZone)"]
    Mod --> Trig["Triggers\n(Pressed, Hold, Tap, Pulse)"]
    Trig --> IA["UInputAction\n(Bool / 1D / 2D / 3D 값)"]
    IA --> Bind["UEnhancedInputComponent\n(C++ 콜백 함수 실행)"]
```

| 구성 요소 | 클래스명 | 역할 |
|---|---|---|
| **Input Action (IA)** | `UInputAction` | "무엇을 하는가"(예: `IA_Move`, `IA_Jump`, `IA_Look`). 물리 키와 무관한 추상 액션 |
| **Input Mapping Context (IMC)** | `UInputMappingContext` | "어떤 키가 어떤 IA에 대응하는가"를 정의하는 컨텍스트 에셋. 런타임에 동적 추가/제거 가능 |
| **Modifier** | `UInputModifier` | 원시 입력 값 가공 (`Negate` 부호 반전, `Swizzle Input Axis Values` 축 교환, `Dead Zone`, `Scalar`) |
| **Trigger** | `UInputTrigger` | 액션 발동 조건 (`Down`, `Pressed`, `Released`, `Hold`, `Tap`, `Chorded Action`) |
| **Subsystem** | `UEnhancedInputLocalPlayerSubsystem` | `ULocalPlayer`에 속하며 현재 활성화된 IMC 스택과 우선순위(Priority)를 관리 |

> [!NOTE]
> **컨텍스트 우선순위의 힘**
> 예를 들어 기본 이동용 `IMC_Default`(우선순위 `0`)가 활성화된 상태에서 플레이어가 차량에 탑승하면 `IMC_Vehicle`(우선순위 `1`)을 추가합니다. 동일한 `W`/`Space` 키가 충돌하더라도 우선순위가 높은 `IMC_Vehicle`이 입력을 가로채므로 복잡한 `if (bInVehicle)` 분기 코드가 필요 없습니다.

---

## 5.2 프로젝트 설정: `Build.cs` 모듈 추가

C++에서 Enhanced Input 클래스를 사용하려면 프로젝트의 `*.Build.cs` 파일에 `"EnhancedInput"` 모듈을 추가하고 다시 컴파일(및 프로젝트 파일 재생성)해야 합니다.

```csharp
// Source/MyActionGame/MyActionGame.Build.cs
using UnrealBuildTool;

public class MyActionGame : ModuleRules
{
    public MyActionGame(ReadOnlyTargetRules Target) : base(Target)
    {
        PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;

        PublicDependencyModuleNames.AddRange(new string[]
        {
            "Core",
            "CoreUObject",
            "Engine",
            "InputCore",
            "EnhancedInput" // UE5 Enhanced Input 모듈 추가
        });
    }
}
```

> [!TIP]
> 에디터 **Project Settings → Engine → Input → Default Classes**에서 아래 두 항목이 기본 설정되어 있는지 확인하세요. (UE 5.4+ 기본 템플릿은 이미 설정되어 있습니다.)
> - **Default Player Input Class**: `EnhancedPlayerInput`
> - **Default Input Component Class**: `EnhancedInputComponent`

---

## 5.3 Input Action & Mapping Context 에셋 설계

에디터 콘텐츠 브라우저(`Content/Input/`)에 아래와 같이 에셋을 생성하는 것이 일반적인 3인칭 액션 게임의 시작점입니다.

| 에셋 경로 | 타입 | Value Type | 키 매핑 및 Modifier 설정 |
|---|---|---|---|
| `IA_Move` | InputAction | `Axis2D (Vector2D)` | `W`: Swizzle(YXZ)<br>`S`: Swizzle(YXZ) + Negate<br>`D`: 없음 (+X)<br>`A`: Negate (-X)<br>`Gamepad Left Thumbstick 2D`: Dead Zone |
| `IA_Look` | InputAction | `Axis2D (Vector2D)` | `Mouse XY 2D-Axis`: 없음 (Y축 반전 필요 시 Negate)<br>`Gamepad Right Thumbstick 2D`: Dead Zone |
| `IA_Jump` | InputAction | `Digital (bool)` | `Space Bar`, `Gamepad Face Button Bottom` |
| `IA_Sprint` | InputAction | `Digital (bool)` | `Left Shift`, `Gamepad Left Thumbstick Button` |

> [!WARNING]
> **축 매핑의 흔한 실수 (`Swizzle` 순서)**
> `IA_Move`는 `FVector2D(X, Y)`를 사용합니다. 일반적으로 **X는 좌/우(Right)**, **Y는 전/후(Forward)**로 매핑합니다. `W`/`S` 키는 기본적으로 `X`축 값을 내보내므로 `Swizzle Input Axis Values`를 **YXZ**로 지정해야 `Y`축으로 들어옵니다.

---

## 5.4 3인칭 캐릭터 이동 및 시점 구현 (C++)

`ACharacter`는 이미 `UCapsuleComponent`, `USkeletalMeshComponent`, `UCharacterMovementComponent`를 기본으로 포함하고 있습니다. 여기에 `USpringArmComponent`(카메라 붐)와 `UCameraComponent`를 부착하고 Enhanced Input을 연동합니다.

### 헤더 파일 (`ActionCharacter.h`)

```cpp
// Source/MyActionGame/Public/Character/ActionCharacter.h
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Character.h"
#include "ActionCharacter.generated.h"

class USpringArmComponent;
class UCameraComponent;
class UInputMappingContext;
class UInputAction;
struct FInputActionValue;

UCLASS()
class MYACTIONGAME_API AActionCharacter : public ACharacter
{
    GENERATED_BODY()

public:
    AActionCharacter();

    virtual void NotifyControllerChanged() override;
    virtual void SetupPlayerInputComponent(UInputComponent* PlayerInputComponent) override;

protected:
    /** 카메라와 캐릭터 사이의 거리를 유지하고 벽 충돌을 보정하는 스프링 암 */
    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Camera")
    TObjectPtr<USpringArmComponent> CameraBoom;

    /** 실제 렌더링 시점을 담당하는 3인칭 팔로우 카메라 */
    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Camera")
    TObjectPtr<UCameraComponent> FollowCamera;

    /** 기본 조작 매핑 컨텍스트 */
    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
    TObjectPtr<UInputMappingContext> DefaultMappingContext;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
    TObjectPtr<UInputAction> MoveAction;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
    TObjectPtr<UInputAction> LookAction;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
    TObjectPtr<UInputAction> JumpAction;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input")
    TObjectPtr<UInputAction> SprintAction;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Movement", meta = (ClampMin = "100.0"))
    float WalkSpeed = 450.f;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Movement", meta = (ClampMin = "100.0"))
    float SprintSpeed = 750.f;

    void Move(const FInputActionValue& Value);
    void Look(const FInputActionValue& Value);
    void StartSprint();
    void StopSprint();
};
```

### 구현 파일 (`ActionCharacter.cpp`)

```cpp
// Source/MyActionGame/Private/Character/ActionCharacter.cpp
#include "Character/ActionCharacter.h"
#include "Camera/CameraComponent.h"
#include "Components/CapsuleComponent.h"
#include "EnhancedInputComponent.h"
#include "EnhancedInputSubsystems.h"
#include "GameFramework/CharacterMovementComponent.h"
#include "GameFramework/SpringArmComponent.h"
#include "InputActionValue.h"

AActionCharacter::AActionCharacter()
{
    PrimaryActorTick.bCanEverTick = false;

    GetCapsuleComponent()->InitCapsuleSize(42.f, 96.f);

    // 카메라가 회전할 때 캐릭터 본체가 즉시 같이 회전하지 않도록 설정 (전형적인 3인칭 액션)
    bUseControllerRotationPitch = false;
    bUseControllerRotationYaw = false;
    bUseControllerRotationRoll = false;

    UCharacterMovementComponent* MoveComp = GetCharacterMovement();
    MoveComp->bOrientRotationToMovement = true; // 이동 방향으로 캐릭터 자동 회전
    MoveComp->RotationRate = FRotator(0.f, 540.f, 0.f);
    MoveComp->JumpZVelocity = 600.f;
    MoveComp->AirControl = 0.35f;
    MoveComp->MaxWalkSpeed = WalkSpeed;
    MoveComp->MinAnalogWalkSpeed = 20.f;
    MoveComp->BrakingDecelerationWalking = 2000.f;
    MoveComp->BrakingDecelerationFalling = 1500.f;

    CameraBoom = CreateDefaultSubobject<USpringArmComponent>(TEXT("CameraBoom"));
    CameraBoom->SetupAttachment(RootComponent);
    CameraBoom->TargetArmLength = 400.f;
    CameraBoom->bUsePawnControlRotation = true; // 컨트롤러 회전을 스프링 암에 반영

    FollowCamera = CreateDefaultSubobject<UCameraComponent>(TEXT("FollowCamera"));
    FollowCamera->SetupAttachment(CameraBoom, USpringArmComponent::SocketName);
    FollowCamera->bUsePawnControlRotation = false;
}

void AActionCharacter::NotifyControllerChanged()
{
    Super::NotifyControllerChanged();

    // UE 5.4+ 권장: BeginPlay보다 NotifyControllerChanged에서 IMC를 등록하면
    // 런타임에 Pawn이 빙의(Possess)되거나 교체될 때도 안정적으로 입력이 연결됩니다.
    if (APlayerController* PlayerController = Cast<APlayerController>(Controller))
    {
        if (UEnhancedInputLocalPlayerSubsystem* Subsystem =
            ULocalPlayer::GetSubsystem<UEnhancedInputLocalPlayerSubsystem>(PlayerController->GetLocalPlayer()))
        {
            if (DefaultMappingContext)
            {
                Subsystem->AddMappingContext(DefaultMappingContext, 0);
            }
        }
    }
}

void AActionCharacter::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent)
{
    Super::SetupPlayerInputComponent(PlayerInputComponent);

    if (UEnhancedInputComponent* EnhancedInputComponent = Cast<UEnhancedInputComponent>(PlayerInputComponent))
    {
        if (JumpAction)
        {
            EnhancedInputComponent->BindAction(JumpAction, ETriggerEvent::Started, this, &ACharacter::Jump);
            EnhancedInputComponent->BindAction(JumpAction, ETriggerEvent::Completed, this, &ACharacter::StopJumping);
        }

        if (MoveAction)
        {
            EnhancedInputComponent->BindAction(MoveAction, ETriggerEvent::Triggered, this, &AActionCharacter::Move);
        }

        if (LookAction)
        {
            EnhancedInputComponent->BindAction(LookAction, ETriggerEvent::Triggered, this, &AActionCharacter::Look);
        }

        if (SprintAction)
        {
            EnhancedInputComponent->BindAction(SprintAction, ETriggerEvent::Started, this, &AActionCharacter::StartSprint);
            EnhancedInputComponent->BindAction(SprintAction, ETriggerEvent::Completed, this, &AActionCharacter::StopSprint);
        }
    }
    else
    {
        UE_LOG(LogTemp, Error, TEXT("[%s] EnhancedInputComponent를 찾지 못했습니다. Project Settings를 확인하세요."), *GetName());
    }
}

void AActionCharacter::Move(const FInputActionValue& Value)
{
    const FVector2D MovementVector = Value.Get<FVector2D>();

    if (Controller != nullptr)
    {
        // 카메라의 Pitch(상하)는 무시하고 Yaw(수평 회전)만으로 이동 방향 기준을 계산
        const FRotator Rotation = Controller->GetControlRotation();
        const FRotator YawRotation(0.f, Rotation.Yaw, 0.f);

        const FVector ForwardDirection = FRotationMatrix(YawRotation).GetUnitAxis(EAxis::X);
        const FVector RightDirection = FRotationMatrix(YawRotation).GetUnitAxis(EAxis::Y);

        AddMovementInput(ForwardDirection, MovementVector.Y);
        AddMovementInput(RightDirection, MovementVector.X);
    }
}

void AActionCharacter::Look(const FInputActionValue& Value)
{
    const FVector2D LookAxisVector = Value.Get<FVector2D>();

    if (Controller != nullptr)
    {
        AddControllerYawInput(LookAxisVector.X);
        AddControllerPitchInput(LookAxisVector.Y);
    }
}

void AActionCharacter::StartSprint()
{
    GetCharacterMovement()->MaxWalkSpeed = SprintSpeed;
}

void AActionCharacter::StopSprint()
{
    GetCharacterMovement()->MaxWalkSpeed = WalkSpeed;
}
```

> [!IMPORTANT]
> **`ETriggerEvent` 선택 기준**
> - `Triggered`: 조건을 만족하는 동안 매 프레임 호출 (`Move`, `Look`, 연속 사격)
> - `Started`: 트리거가 처음 활성화된 순간 1회 호출 (`Jump` 시작, `Sprint` 시작)
> - `Completed`: 입력이 해제되어 트리거가 성공적으로 종료된 순간 1회 호출 (`Jump` 해제, `Sprint` 해제)
> - `Ongoing`: `Hold` 같은 트리거가 진행 중일 때 매 프레임 호출 (차징 게이지 UI 갱신)
> - `Canceled`: 조건을 채우기 전에 키를 떼었을 때 호출 (차징 취소)

---

## 5.5 `UCharacterMovementComponent` 핵심 파라미터 이해

`ACharacter`의 조작감(Game Feel)은 대부분 `UCharacterMovementComponent`의 속성 조합으로 결정됩니다.

| 속성 | 의미 | 튜닝 가이드 |
|---|---|---|
| `bOrientRotationToMovement` | 이동 입력 방향으로 캐릭터 메시 회전 | 3인칭 액션은 `true`, 1인칭/스트레이프 슈터는 `false` |
| `RotationRate` | 초당 최대 회전 각도(deg/s) | `(0, 540, 0)` 이상이면 빠릿한 방향 전환 가능 |
| `MaxAcceleration` | 최고 속도까지 가속하는 힘 | 값이 높을수록 반응성이 즉각적(아케이드), 낮을수록 묵직함 |
| `BrakingDecelerationWalking` | 입력을 뗐을 때 멈추는 감속도 | 미끄러짐을 줄이려면 `2000.f` 이상 권장 |
| `JumpZVelocity` | 점프 초기 수직 속도 | `GravityScale`과 함께 조절해 체공 시간과 높이 설계 |
| `AirControl` | 공중에서 방향 전환 가능 비율(0~1) | `0.0`은 완전 포물선 고정, `0.35~0.5`는 액션 게임 표준 |

### 디버깅 팁: Enhanced Input 실시간 확인

PIE(Play In Editor) 실행 중 `` ` ``(틸드) 키로 콘솔을 열고 아래 명령을 입력하면 현재 활성화된 IMC와 각 `UInputAction`의 실시간 값·트리거 상태를 화면에 즉시 시각화할 수 있습니다.

```text
showdebug enhancedinput
```

---

## 5.6 자주 하는 실수와 주의사항

1. **캐릭터가 움직이지 않을 때**: `BP_ActionCharacter`의 디테일 패널에서 `DefaultMappingContext`와 `IA_Move`, `IA_Look`, `IA_Jump` 에셋이 실제로 할당되었는지 먼저 확인하세요. C++ 코드가 멀쩡해도 에셋 슬롯이 비어 있으면 아무 반응이 없습니다.
2. **멀티플레이어 환경에서의 `LocalPlayer` 체크**: 데디케이티드 서버나 원격 클라이언트의 Simulated Proxy에는 `LocalPlayer`가 없습니다. `AddMappingContext` 호출 전 반드시 `APlayerController`와 `UEnhancedInputLocalPlayerSubsystem`의 유효성을 검사해야 크래시를 막을 수 있습니다.
3. **`Look` Y축 방향이 반대로 느껴질 때**: 코드를 수정하지 말고 `IMC_Default`의 `IA_Look` → `Mouse XY 2D-Axis`에 `Negate` 모디파이어(Y만 체크)를 추가하세요. 나중에 게임 옵션 메뉴의 "마우스 상하 반전" 기능을 구현하기가 훨씬 쉽습니다.
4. **대각선 이동 속도**: `AddMovementInput`은 내부적으로 입력 벡터를 정규화(크기 1.0 이하로 클램프)하므로 `W+D`를 동시에 눌러도 루트 2배로 빨라지지 않습니다. 다만 직접 `FVector`를 누적해 위치를 수정하는 커스텀 이동 로직에서는 반드시 정규화해야 합니다.

---

## 요약

- UE5의 표준 입력 시스템인 **Enhanced Input**은 `UInputAction`(추상 행동), `UInputMappingContext`(키 매핑 스택), `Modifier`(값 가공), `Trigger`(발동 조건)로 구성됩니다.
- C++에서 사용하려면 `*.Build.cs`의 `PublicDependencyModuleNames`에 `"EnhancedInput"`을 추가해야 합니다.
- `NotifyControllerChanged()`에서 `UEnhancedInputLocalPlayerSubsystem`을 통해 IMC를 등록하고, `SetupPlayerInputComponent()`에서 `UEnhancedInputComponent::BindAction`으로 콜백을 연결합니다.
- 3인칭 이동의 기준 방향은 카메라가 바라보는 `ControlRotation`의 `Yaw` 성분만 추출해 구합니다.
- 조작감은 `UCharacterMovementComponent`의 가속/감속, 회전 속도, 공중 제어값으로 세밀하게 조율합니다.

---

## 연습문제

1. `AActionCharacter`에 `IA_Crouch`(키: `C` 또는 `Left Ctrl`) 액션을 추가하고, `ETriggerEvent::Started`에서 `Crouch()`, `Completed`에서 `UnCrouch()`를 호출하도록 구현해 보세요. (`GetCharacterMovement()->NavAgentProps.bCanCrouch = true;` 설정 필수)
2. `IMC_Combat`이라는 새로운 `UInputMappingContext`(우선순위 `1`)를 만들고, 특정 키를 눌러 전투 모드로 진입할 때 `IMC_Combat`을 추가/제거해 보세요.
3. 마우스 휠 입력(`IA_Zoom`, `Axis1D`)을 바인딩하여 `CameraBoom->TargetArmLength`를 `200.f ~ 800.f` 범위 내에서 부드럽게 조절하는 카메라 줌 기능을 추가해 보세요.
4. PIE 실행 중 `showdebug enhancedinput` 콘솔 명령을 입력하고, `W`/`S`/`A`/`D` 입력 시 `IA_Move`의 `FVector2D` 값과 트리거 상태가 어떻게 변하는지 확인해 보세요.

---

[◀ 이전: 4장. 블루프린트와 C++ 하이브리드 설계](ch04-블루프린트와Cpp하이브리드설계.md) | [📖 목차](00-목차.md) | [다음: 6장. GameMode, PlayerController, GameState ▶](ch06-GameMode_PlayerController_GameState.md)
