# 8장. 스켈레탈 메시와 Animation Blueprint

[◀ 이전: 7장. 콜리전과 Physics, 트레이스](ch07-콜리전과Physics_트레이스.md) | [📖 목차](00-목차.md) | [다음: 9장. UMG와 CommonUI 시스템 ▶](ch09-UMG와CommonUI시스템.md)

---

게임 속 캐릭터가 살아 숨 쉬는 것처럼 느껴지게 하는 핵심 기술이 바로 애니메이션 시스템입니다. 7장까지 구축한 입력, 이동, 물리 기반 위에 이번 장에서는 **스켈레탈 메시(Skeletal Mesh)** 구조와 **Animation Blueprint(AnimBP)**, 그리고 C++ `UAnimInstance`를 결합해 고성능·확장 가능한 캐릭터 애니메이션 파이프라인을 설계하는 방법을 다룹니다.

Unreal Engine 5.4+ 환경에서는 단순한 `NativeUpdateAnimation`을 넘어, 워커 스레드에서 안전하게 실행되는 **스레드 세이프(Thread-Safe) 업데이트**, **Blend Space**, **Animation Montage**, **Anim Notify**, **Motion Matching/IK Rig** 기초까지 실무에서 반드시 알아야 할 패턴을 함께 정리합니다.

---

## 8.1 스켈레탈 메시와 리깅 구조 이해

스태틱 메시(Static Mesh)가 변형되지 않는 강체 모델이라면, 스켈레탈 메시는 **본(Bone) 계층 구조**인 **스켈레톤(Skeleton)** 에 정점(Vertex)의 가중치(Skin Weight)가 바인딩된 메시입니다.

| 구성 요소 | 역할 | 실무 팁 |
| --- | --- | --- |
| **Skeleton** (`USkeleton`) | 본 계층과 기준 포즈(Reference Pose), 소켓(Socket), 버추얼 본(Virtual Bone)을 정의 | 동일 본 구조를 공유하면 여러 캐릭터가 애니메이션 자산을 리타게팅 없이 공유 가능 |
| **Skeletal Mesh** (`USkeletalMesh`) | 실제 폴리곤, 머티리얼 슬롯, 스킨 웨이트, LOD, 피직스 애셋 참조 포함 | 무기 부착 위치는 코드 오프셋 대신 **Socket**을 스켈레톤에 정의해 재사용 |
| **Physics Asset** (`UPhysicsAsset`) | 래그돌(Ragdoll) 및 피직스 바디/컨스트레인트 정의 | 시뮬레이션 비용을 줄이려면 손가락 같은 미세 본은 캡슐에서 제외 |
| **Animation Sequence** (`UAnimSequence`) | 시간에 따른 본 트랜스폼(Location, Rotation, Scale) 키프레임 데이터 | 압축 설정(ACL 등)을 유지하고, 루트 모션(Root Motion) 여부를 일관되게 관리 |

### 스켈레톤과 소켓(Socket) 활용

무기를 캐릭터 오른손에 장착하거나 방패를 왼팔에 부착할 때, C++에서는 본 이름 대신 소켓 이름을 `FName`으로 노출해 아트 리소스가 변경되어도 코드 수정 없이 대응할 수 있도록 설계합니다.

```cpp
// WeaponComponent.cpp — 소켓에 무기 액터 부착 예시
void UWeaponComponent::AttachWeaponToHand(ACharacter* OwnerCharacter, FName SocketName)
{
    if (!OwnerCharacter || !CurrentWeaponMesh)
    {
        return;
    }

    USkeletalMeshComponent* CharacterMesh = OwnerCharacter->GetMesh();
    if (!CharacterMesh || !CharacterMesh->DoesSocketExist(SocketName))
    {
        UE_LOG(LogTemp, Warning, TEXT("Socket '%s' does not exist on mesh."), *SocketName.ToString());
        return;
    }

    const FAttachmentTransformRules AttachRules(
        EAttachmentRule::SnapToTarget,
        EAttachmentRule::SnapToTarget,
        EAttachmentRule::KeepWorld,
        true
    );

    CurrentWeaponMesh->AttachToComponent(CharacterMesh, AttachRules, SocketName);
}
```

> [!TIP]
> **FName 상수 관리**  
> `"hand_r_weapon_socket"` 같은 문자열을 코드 곳곳에 하드코딩하지 말고 `namespace SocketNames { inline const FName RightHandWeapon(TEXT("weapon_r")); }` 형태로 모으거나 `UPROPERTY(EditDefaultsOnly)`로 노출해 데이터 주도적으로 관리하세요.

---

## 8.2 Animation Blueprint 아키텍처와 C++ `UAnimInstance`

실무에서는 복잡한 상태 머신(State Machine)과 블렌딩 노드 연결은 **Animation Blueprint(AnimBP)**의 **AnimGraph**에서 시각적으로 구성하고, 속도·가속도·낙하 여부·전투 상태 계산 같은 데이터 수집 로직은 **C++ `UAnimInstance` 파생 클래스**로 내리는 **하이브리드 구조**를 표준으로 삼습니다.

```mermaid
flowchart LR
    A["Character / MovementComponent"] --> B["C++ UAnimInstance<br/>(NativeUpdateAnimation - Game Thread)"]
    B --> C["스레드 세이프 데이터 스냅샷<br/>(Speed, Velocity, bIsFalling, Direction)"]
    C --> D["NativeThreadSafeUpdateAnimation<br/>(Worker Thread 병렬 처리)"]
    D --> E["AnimBP AnimGraph<br/>(State Machine / BlendSpace / Slot / IK)"]
    E --> F["최종 포즈(Final Pose) 출력"]
```

### 왜 C++ `UAnimInstance`를 사용해야 하는가?

1. **성능**: 블루프린트 EventGraph에서 매 프레임 수많은 노드를 실행하면 가상 머신(VM) 오버헤드가 누적됩니다. 특히 화면에 수십 명의 캐릭터가 등장할 때 프레임 드랍의 주원인이 됩니다.
2. **스레드 안전성(Thread-Safe)**: UE5는 `NativeThreadSafeUpdateAnimation`을 통해 여러 캐릭터의 애니메이션 갱신을 워커 스레드에서 병렬 실행합니다. 블루프린트에서 **Fast Path**를 깨뜨리지 않고 프로퍼티를 직접 바인딩할 수 있습니다.
3. **유지보수성과 리팩터링**: 버전 관리(Git)에서 diff 확인이 쉽고, `UPROPERTY(Transient, BlueprintReadOnly)`로 노출할 데이터를 명확히 제어할 수 있습니다.

### 실전 C++ `UAnimInstance` 헤더 및 구현

아래 코드는 UE 5.4+ 기준 `UActionAnimInstance` 클래스입니다. 게임 스레드에서 컴포넌트 참조와 트랜스폼/속도 값을 안전하게 복사하고, 워커 스레드에서 상태 플래그와 이동 방향 각도를 계산합니다.

```cpp
// ActionAnimInstance.h
#pragma once

#include "CoreMinimal.h"
#include "Animation/AnimInstance.h"
#include "ActionAnimInstance.generated.h"

class ACharacter;
class UCharacterMovementComponent;

UENUM(BlueprintType)
enum class ELocomotionState : uint8
{
    Idle,
    Moving,
    Falling,
    Landing
};

UCLASS(Abstract, Blueprintable)
class MYACTIONGAME_API UActionAnimInstance : public UAnimInstance
{
    GENERATED_BODY()

public:
    virtual void NativeInitializeAnimation() override;
    virtual void NativeUpdateAnimation(float DeltaSeconds) override;
    virtual void NativeThreadSafeUpdateAnimation(float DeltaSeconds) override;

protected:
    // AnimBP에서 Fast Path로 읽을 수 있는 캐시 데이터
    UPROPERTY(Transient, BlueprintReadOnly, Category = "Locomotion")
    FVector Velocity = FVector::ZeroVector;

    UPROPERTY(Transient, BlueprintReadOnly, Category = "Locomotion")
    float GroundSpeed = 0.0f;

    UPROPERTY(Transient, BlueprintReadOnly, Category = "Locomotion")
    float DirectionAngle = 0.0f;

    UPROPERTY(Transient, BlueprintReadOnly, Category = "Locomotion")
    bool bShouldMove = false;

    UPROPERTY(Transient, BlueprintReadOnly, Category = "Locomotion")
    bool bIsFalling = false;

    UPROPERTY(Transient, BlueprintReadOnly, Category = "Locomotion")
    bool bIsAccelerating = false;

    UPROPERTY(Transient, BlueprintReadOnly, Category = "Locomotion")
    ELocomotionState LocomotionState = ELocomotionState::Idle;

    // 상체/하체 블렌딩이나 회피/공격 중 여부
    UPROPERTY(Transient, BlueprintReadOnly, Category = "Combat")
    bool bIsInCombat = false;

private:
    // 게임 스레드 전용 참조 (워커 스레드에서 직접 역참조 금지)
    UPROPERTY(Transient)
    TObjectPtr<ACharacter> OwnerCharacter = nullptr;

    UPROPERTY(Transient)
    TObjectPtr<UCharacterMovementComponent> MovementComponent = nullptr;

    // 스레드 간 공유할 스냅샷 값
    FRotator CachedActorRotation = FRotator::ZeroRotator;
    FVector CachedAcceleration = FVector::ZeroVector;
    bool bCachedFalling = false;
};
```

```cpp
// ActionAnimInstance.cpp
#include "Animation/ActionAnimInstance.h"
#include "GameFramework/Character.h"
#include "GameFramework/CharacterMovementComponent.h"
#include "KismetAnimationLibrary.h"

void UActionAnimInstance::NativeInitializeAnimation()
{
    Super::NativeInitializeAnimation();

    if (APawn* OwningPawn = TryGetPawnOwner())
    {
        OwnerCharacter = Cast<ACharacter>(OwningPawn);
        if (OwnerCharacter)
        {
            MovementComponent = OwnerCharacter->GetCharacterMovement();
        }
    }
}

void UActionAnimInstance::NativeUpdateAnimation(float DeltaSeconds)
{
    Super::NativeUpdateAnimation(DeltaSeconds);

    // 게임 스레드: UObject/Component 접근은 여기서만 수행
    if (!OwnerCharacter || !MovementComponent)
    {
        return;
    }

    Velocity = MovementComponent->Velocity;
    CachedAcceleration = MovementComponent->GetCurrentAcceleration();
    CachedActorRotation = OwnerCharacter->GetActorRotation();
    bCachedFalling = MovementComponent->IsFalling();
}

void UActionAnimInstance::NativeThreadSafeUpdateAnimation(float DeltaSeconds)
{
    Super::NativeThreadSafeUpdateAnimation(DeltaSeconds);

    // 워커 스레드: 순수 수학 연산과 값 갱신만 수행
    GroundSpeed = Velocity.Size2D();
    bIsFalling = bCachedFalling;
    bIsAccelerating = CachedAcceleration.SizeSquared2D() > KINDA_SMALL_NUMBER;
    bShouldMove = (GroundSpeed > 3.0f) && bIsAccelerating;

    if (bShouldMove)
    {
        // -180 ~ +180도 범위의 스트레이핑 이동 방향 각도 계산
        DirectionAngle = UKismetAnimationLibrary::CalculateDirection(Velocity, CachedActorRotation);
    }
    else
    {
        DirectionAngle = 0.0f;
    }

    if (bIsFalling)
    {
        LocomotionState = ELocomotionState::Falling;
    }
    else if (bShouldMove)
    {
        LocomotionState = ELocomotionState::Moving;
    }
    else
    {
        LocomotionState = ELocomotionState::Idle;
    }
}
```

> [!WARNING]
> **스레드 안전성 주의사항**  
> `NativeThreadSafeUpdateAnimation` 내부에서 `GetWorld()`, `TryGetPawnOwner()`, `Cast<AActor>()`, `MovementComponent->...`처럼 다른 `UObject` 상태를 읽거나 변경하면 데이터 레이스(Data Race)와 간헐적 크래시가 발생합니다. 컴포넌트 값은 반드시 `NativeUpdateAnimation`(게임 스레드)에서 값 타입 멤버 변수로 복사해 두세요.

---

## 8.3 State Machine, Blend Space, Layered Blend per Bone

AnimBP의 **AnimGraph**에서 C++가 계산한 변수를 활용해 실제 포즈를 합성합니다.

### 1. Blend Space (1D / 2D)
- **Blend Space 1D**: `GroundSpeed` 하나를 축으로 `Idle → Walk → Run → Sprint`를 부드럽게 보간합니다.
- **Blend Space 2D**: `DirectionAngle`(-180° ~ 180°)과 `GroundSpeed`를 두 축으로 설정해 **스트레이핑(Strafing)** 이동(전/후/좌/우/대각선)을 표현합니다.
- **Smoothing Time**을 `0.1 ~ 0.2초`로 적절히 주면 입력 전환 시 발이 순간이동하는 현상을 완화할 수 있습니다.

### 2. State Machine 설계 원칙
- 모든 애니메이션을 하나의 거대한 State Machine에 넣지 마세요.
- **Main Locomotion State Machine**(`Idle`, `Start`, `Cycle`, `Stop`, `Jump`, `Fall`, `Land`)을 `Save Cached Pose` 노드로 저장한 뒤, 상위 그래프에서 몽타주 슬롯(Slot)과 블렌딩하는 방식이 깔끔합니다.
- 전환 규칙(Transition Rule)에는 함수 호출 대신 `bShouldMove`, `bIsFalling` 같은 **Boolean 프로퍼티를 직접 연결**해 Fast Path 번개 아이콘(⚡)이 유지되도록 합니다.

### 3. 상·하체 분리: `Layered blend per bone`
달리면서 공격하거나 활을 조준할 때, 하체는 `Locomotion` 캐시 포즈를 유지하고 상체는 `UpperBody` 슬롯의 몽타주를 재생합니다.

- `Base Pose`: `Locomotion` 캐시 포즈
- `Blend Poses 0`: `Slot 'UpperBody'` (입력은 다시 `Locomotion` 캐시 포즈)
- `Branch Filter`: `Bone Name = spine_01`, `Blend Depth = 1`~`3`
- **Mesh Space Rotation Blend** 옵션을 켜면 회전 보간이 월드/메시 기준으로 처리되어 달릴 때 상체가 부자연스럽게 비틀리는 문제를 줄일 수 있습니다.

---

## 8.4 Animation Montage와 콤보 공격 시스템

**Animation Montage(몽타주)**는 일반 상태 머신 흐름을 일시적으로 덮어씌워 공격, 회피, 피격, 재장전 같은 단발성·시퀀스 액션을 재생할 때 사용합니다.

| 개념 | 설명 |
| --- | --- |
| **Slot** | AnimGraph 내 몽타주가 삽입될 지점 (예: `FullBody`, `UpperBody`, `Additive`) |
| **Section** | 하나의 몽타주 내부를 논리적 구간으로 분할 (예: `Attack1`, `Attack2`, `Attack3`) |
| **Blend In / Out** | 시작과 종료 시 이전/다음 포즈와의 전환 시간 |
| **Root Motion** | 애니메이션의 루트 본 이동을 캐릭터 캡슐 이동으로 직접 적용 |

### C++에서 몽타주 재생 및 종료 델리게이트 바인딩

```cpp
// CombatComponent.cpp — 몽타주 재생과 콜백 처리
void UCombatComponent::PlayAttackMontage(UAnimMontage* AttackMontage, FName SectionName, float PlayRate)
{
    if (!AttackMontage || !OwnerCharacter)
    {
        return;
    }

    UAnimInstance* AnimInstance = OwnerCharacter->GetMesh()->GetAnimInstance();
    if (!AnimInstance)
    {
        return;
    }

    const float Duration = AnimInstance->Montage_Play(AttackMontage, PlayRate);
    if (Duration <= 0.0f)
    {
        UE_LOG(LogTemp, Warning, TEXT("Failed to play montage: %s"), *AttackMontage->GetName());
        return;
    }

    if (SectionName != NAME_None)
    {
        AnimInstance->Montage_JumpToSection(SectionName, AttackMontage);
    }

    // 블렌딩 아웃 시점/종료 시점 콜백 등록
    FOnMontageEnded EndDelegate;
    EndDelegate.BindUObject(this, &UCombatComponent::HandleMontageEnded);
    AnimInstance->Montage_SetEndDelegate(EndDelegate, AttackMontage);

    bIsAttacking = true;
}

void UCombatComponent::HandleMontageEnded(UAnimMontage* Montage, bool bInterrupted)
{
    bIsAttacking = false;
    if (bInterrupted)
    {
        // 피격·회피 등으로 캔슬된 경우 콤보 인덱스 초기화
        CurrentComboIndex = 0;
    }
}
```

> [!NOTE]
> `Montage_SetEndDelegate`는 `Montage_Play` 호출 **이후**에 바인딩해야 합니다. 호출 전에 설정하면 새 재생으로 인해 기존 인스턴스 델리게이트가 무시되거나 의도한 몽타주와 매칭되지 않을 수 있습니다.

---

## 8.5 Anim Notify와 Anim Notify State

애니메이션의 정확한 프레임에 게임플레이 이벤트를 발생시키려면 **Anim Notify**를 사용합니다.

- **`UAnimNotify`**: 단일 프레임 이벤트 (예: 발소리 재생, 탄피 배출, 타격 이펙트 스폰).
- **`UAnimNotifyState`**: 구간(Begin ~ Tick ~ End) 이벤트 (예: 무기 히트박스 활성화 구간, 무적 프레임(i-Frame), 콤보 입력 버퍼 허용 구간).

### C++ `UAnimNotifyState` 예제: 무기 공격 판정 윈도우

```cpp
// AnimNotifyState_AttackWindow.h
#pragma once

#include "CoreMinimal.h"
#include "Animation/AnimNotifies/AnimNotifyState.h"
#include "AnimNotifyState_AttackWindow.generated.h"

UCLASS(meta = (DisplayName = "Attack Hitbox Window"))
class MYACTIONGAME_API UAnimNotifyState_AttackWindow : public UAnimNotifyState
{
    GENERATED_BODY()

public:
    virtual void NotifyBegin(USkeletalMeshComponent* MeshComp, UAnimSequenceBase* Animation,
                             float TotalDuration, const FAnimNotifyEventReference& EventReference) override;
    virtual void NotifyEnd(USkeletalMeshComponent* MeshComp, UAnimSequenceBase* Animation,
                           const FAnimNotifyEventReference& EventReference) override;
};
```

```cpp
// AnimNotifyState_AttackWindow.cpp
#include "Animation/AnimNotifyState_AttackWindow.h"
#include "Components/CombatComponent.h"

void UAnimNotifyState_AttackWindow::NotifyBegin(
    USkeletalMeshComponent* MeshComp,
    UAnimSequenceBase* Animation,
    float TotalDuration,
    const FAnimNotifyEventReference& EventReference)
{
    Super::NotifyBegin(MeshComp, Animation, TotalDuration, EventReference);

    if (!MeshComp || !MeshComp->GetOwner())
    {
        return;
    }

    // 에디터 애니메이션 프리뷰 월드에서는 게임플레이 로직 실행 방지
    if (const UWorld* World = MeshComp->GetWorld(); World && World->IsGameWorld())
    {
        if (UCombatComponent* Combat = MeshComp->GetOwner()->FindComponentByClass<UCombatComponent>())
        {
            Combat->EnableWeaponTrace(true);
        }
    }
}

void UAnimNotifyState_AttackWindow::NotifyEnd(
    USkeletalMeshComponent* MeshComp,
    UAnimSequenceBase* Animation,
    const FAnimNotifyEventReference& EventReference)
{
    Super::NotifyEnd(MeshComp, Animation, EventReference);

    if (!MeshComp || !MeshComp->GetOwner())
    {
        return;
    }

    if (const UWorld* World = MeshComp->GetWorld(); World && World->IsGameWorld())
    {
        if (UCombatComponent* Combat = MeshComp->GetOwner()->FindComponentByClass<UCombatComponent>())
        {
            Combat->EnableWeaponTrace(false);
        }
    }
}
```

> [!TIP]
> **Notify의 `Branching Point` 옵션**  
> 기본 `Queued` 노티파이는 다음 프레임에 지연 호출될 수 있습니다. 콤보 전환이나 히트박스 시작처럼 프레임 단위로 정확해야 하는 구간은 노티파이 디테일에서 **Montage Tick Type**을 `Branching Point`로 설정하세요.

---

## 8.6 Control Rig, IK Retargeter 및 현대적 UE5 워크플로우

Unreal Engine 5에서는 외부 DCC 도구(Maya, Blender)로 돌아가지 않고도 엔진 안에서 애니메이션을 보정하고 재사용할 수 있습니다.

- **Foot IK (Control Rig / Two Bone IK)**: 경사면이나 계단에서 캐릭터의 양발이 공중에 뜨거나 바닥을 뚫는 현상을 방지합니다. `LineTraceSingleByChannel`로 발 아래 지면 높이를 구한 뒤 `FootOffset`을 `Control Rig`에 전달합니다.
- **IK Rig & IK Retargeter**: 서로 다른 체형·본 네이밍을 가진 캐릭터(예: Mannequin과 커스텀 몬스터) 간에 애니메이션을 리타게팅합니다.
- **Animation Budget Allocator & Update Rate Optimizations(URO)**: 화면 밖이거나 멀리 있는 NPC의 애니메이션 평가 주기를 자동으로 낮춰 CPU 예산을 확보합니다.

### 자주 발생하는 실수와 해결 방법

| 증상 | 주요 원인 | 해결책 |
| --- | --- | --- |
| Fast Path(⚡)가 깨짐 | AnimGraph 전환 조건에서 블루프린트 함수나 연산 노드 사용 | 계산 결과를 C++ `UAnimInstance` 프로퍼티로 사전 계산해 직접 연결 |
| 몽타주 재생 중 하체 이동이 멈춤 | `FullBody` 슬롯이 `Locomotion` 전체를 덮어씀 | `UpperBody` 슬롯 + `Layered blend per bone` 구성 |
| 몽타주 재생 시 크래시/잘못된 상태 | `NotifyState`의 `NotifyEnd`가 몽타주 중단 시 호출됨 | 중단 여부와 무관하게 `NotifyEnd`는 항상 리소스를 안전하게 정리하도록 멱등성(Idempotence) 보장 |
| 원격 에디터 프리뷰에서 Null 크래시 | 애니메이션 에디터 프리뷰 월드에서 `GetOwner()`가 게임 캐릭터가 아님 | `World->IsGameWorld()`와 컴포넌트 Null 체크 필수 |

---

## 요약

- **Skeleton / Socket / Skeletal Mesh / Physics Asset**의 역할을 분리하면 리소스 교체와 무기 장착이 유연해집니다.
- **`UAnimInstance` 하이브리드 패턴**으로 데이터 수집(`NativeUpdateAnimation`)과 계산(`NativeThreadSafeUpdateAnimation`)을 분리해 Fast Path와 멀티스레드 성능을 확보합니다.
- **Blend Space**와 **State Machine**, **Layered blend per bone**으로 상·하체가 자연스럽게 동작하는 로코모션을 구성합니다.
- **Animation Montage**와 **Anim Notify State**를 조합해 콤보 공격, 회피, 무기 판정 윈도우를 프레임 단위로 제어합니다.

---

## 연습문제

1. `UActionAnimInstance`에 `IsSprinting`과 `VerticalSpeed`(`Velocity.Z`) 프로퍼티를 추가하고, 점프 상승(`JumpLoop`)과 하강(`FallLoop`)을 구분할 수 있도록 `ELocomotionState` 열거형을 확장하세요.
2. `Blend Space 2D`에서 `DirectionAngle`(-180° ~ 180°)과 `GroundSpeed`(0 ~ 600)를 축으로 8방향 스트레이핑 애니메이션을 구성하고, `UActionAnimInstance`와 연결해 테스트하세요.
3. 3연타 콤보 공격이 가능한 `UAnimMontage`(`Attack1`, `Attack2`, `Attack3` 섹션)를 만들고, `UAnimNotifyState` 기반의 **콤보 입력 버퍼 윈도우**를 구현해 입력 시 다음 섹션으로 자연스럽게 연결되게 하세요.
4. `UAnimNotify`를 상속해 발이 지면에 닿는 프레임에 발소리 사운드를 재생하는 `UAnimNotify_Footstep` 클래스를 작성하고, 프리뷰 월드에서 크래시가 나지 않도록 방어 코드를 포함하세요.

---

[◀ 이전: 7장. 콜리전과 Physics, 트레이스](ch07-콜리전과Physics_트레이스.md) | [📖 목차](00-목차.md) | [다음: 9장. UMG와 CommonUI 시스템 ▶](ch09-UMG와CommonUI시스템.md)
