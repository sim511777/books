# 7장. 콜리전과 Physics, 트레이스

[◀ 이전: 6장. GameMode, PlayerController, GameState](ch06-GameMode_PlayerController_GameState.md) | [📖 목차](00-목차.md) | [다음: 8장. 스켈레탈 메시와 Animation Blueprint ▶](ch08-스켈레탈메시와AnimationBlueprint.md)

---

UE5는 기존 PhysX를 완전히 대체한 차세대 물리 엔진 **Chaos(카오스)**를 기본 탑재하고 있습니다. 총알의 피격 판정(Hitscan), 근접 무기의 스윕(Sweep) 타격, 문 앞 상호작용 대상 탐색, 바닥 높이 측정, 파괴 가능한 오브젝트까지 게임의 거의 모든 상호작용은 **콜리전(Collision)**과 **트레이스(Trace)**로 구현됩니다.

이번 장에서는 Chaos 콜리전 응답 매트릭스(`Ignore`, `Overlap`, `Block`)와 커스텀 채널 설계법, C++에서 `OnComponentBeginOverlap` / `OnComponentHit` 이벤트를 안전하게 바인딩하는 방법, 그리고 `LineTraceSingleByChannel` / `SweepMultiByChannel` / `OverlapMultiByObjectType`을 활용한 실전 C++ 패턴을 학습합니다.

---

## 7.1 콜리전 응답 매트릭스: Block, Overlap, Ignore

언리얼에서 두 컴포넌트(A와 B)가 만났을 때 어떤 반응이 일어날지는 **두 컴포넌트가 서로의 Object Type에 대해 설정한 응답 중 더 낮은(덜 엄격한) 응답**으로 결정됩니다. 우선순위는 `Ignore < Overlap < Block`입니다.

| A의 응답 \ B의 응답 | Ignore | Overlap | Block |
|---|---|---|---|
| **Ignore** | 무시 | 무시 | 무시 |
| **Overlap** | 무시 | **Overlap** | **Overlap** |
| **Block** | 무시 | **Overlap** | **Block** |

### 콜리전 활성화 타입 (`ECollisionEnabled`)

- `NoCollision`: 물리·쿼리 모두 비활성 (장식용 메시, 성능 최적화)
- `QueryOnly`: **트레이스(LineTrace)와 Overlap만 허용**, 물리적 충돌/밀림 없음 (히트박스, 트리거 존, 감지 스피어)
- `PhysicsOnly`: **Chaos 물리 시뮬레이션(중력, 래그돌, Block)만 허용**, 트레이스 무시
- `QueryAndPhysics`: 트레이스, Overlap, 물리 시뮬레이션 모두 활성 (캐릭터 캡슐, 일반 프롭)

> [!TIP]
> **실무 최적화 원칙: Simple Collision vs. Complex Collision**
> Static Mesh에는 단순 도형(Box, Sphere, Capsule, Convex Hull)인 **Simple Collision**과 실제 삼각형 폴리곤을 쓰는 **Complex Collision**이 있습니다. 물리 시뮬레이션(`Simulate Physics`)은 반드시 Simple Collision만 사용하며, Complex Collision은 정밀 총알 판정 같은 특수 트레이스(`bTraceComplex = true`)가 아니면 성능 저하를 유발합니다.

---

## 7.2 커스텀 콜리전 채널 설계

기본 제공되는 `Visibility`, `Camera`, `WorldStatic`, `Pawn` 채널만으로는 복잡한 액션 게임의 충돌 규칙(예: "적 투사체는 벽과 플레이어만 맞고, 같은 편 적과 아이템 박스는 통과")을 깔끔하게 관리하기 어렵습니다.

**Project Settings → Engine → Collision**에서 게임 전용 커스텀 채널을 등록한 뒤, C++ 헤더에 별칭 매크로를 정의해 두면 가독성과 유지보수성이 크게 올라갑니다.

- **Object Channel 추가 예**: `Projectile` (기본 응답: `Block`), `Interactable` (기본 응답: `Ignore`)
- **Trace Channel 추가 예**: `WeaponTrace` (기본 응답: `Ignore`), `InteractTrace` (기본 응답: `Ignore`)

`Config/DefaultEngine.ini`에 저장된 채널 인덱스(`GameTraceChannel1` 등)를 확인해 공용 헤더에 매핑합니다.

```cpp
// Source/MyActionGame/Public/Core/ActionCollisionChannels.h
#pragma once

#include "Engine/EngineTypes.h"

// DefaultEngine.ini에 등록한 커스텀 채널 별칭
#define COLLISION_PROJECTILE    ECC_GameTraceChannel1
#define COLLISION_WEAPON_TRACE  ECC_GameTraceChannel2
#define COLLISION_INTERACT      ECC_GameTraceChannel3
```

---

## 7.3 Overlap과 Hit 이벤트 바인딩 (C++)

물리적 통과 감지(아이템 획득, 데미지 장판, 체크포인트)에는 **Overlap**을, 물리적 충돌 반응(투사체 착탄, 튕기는 공, 낙하 충격)에는 **Hit**을 사용합니다.

```cpp
// Source/MyActionGame/Public/Combat/HitboxProjectile.h
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "HitboxProjectile.generated.h"

class USphereComponent;
class UProjectileMovementComponent;

UCLASS()
class MYACTIONGAME_API AHitboxProjectile : public AActor
{
    GENERATED_BODY()

public:
    AHitboxProjectile();

protected:
    virtual void BeginPlay() override;

    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Components")
    TObjectPtr<USphereComponent> CollisionComp;

    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Components")
    TObjectPtr<UProjectileMovementComponent> ProjectileMovement;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Combat", meta = (ClampMin = "0.0"))
    float DamageAmount = 20.f;

    /** Block 충돌 시 호출 (Simulation Generates Hit Events 활성화 필요) */
    UFUNCTION()
    void OnProjectileHit(
        UPrimitiveComponent* HitComp,
        AActor* OtherActor,
        UPrimitiveComponent* OtherComp,
        FVector NormalImpulse,
        const FHitResult& Hit);

    /** Overlap 진입 시 호출 (Generate Overlap Events 활성화 필요) */
    UFUNCTION()
    void OnProjectileOverlap(
        UPrimitiveComponent* OverlappedComponent,
        AActor* OtherActor,
        UPrimitiveComponent* OtherComp,
        int32 OtherBodyIndex,
        bool bFromSweep,
        const FHitResult& SweepResult);
};
```

```cpp
// Source/MyActionGame/Private/Combat/HitboxProjectile.cpp
#include "Combat/HitboxProjectile.h"
#include "Components/SphereComponent.h"
#include "GameFramework/ProjectileMovementComponent.h"
#include "Kismet/GameplayStatics.h"

AHitboxProjectile::AHitboxProjectile()
{
    PrimaryActorTick.bCanEverTick = false;

    CollisionComp = CreateDefaultSubobject<USphereComponent>(TEXT("SphereComp"));
    CollisionComp->InitSphereRadius(12.f);
    CollisionComp->SetCollisionEnabled(ECollisionEnabled::QueryAndPhysics);
    CollisionComp->SetCollisionObjectType(ECC_WorldDynamic);
    CollisionComp->SetCollisionResponseToAllChannels(ECR_Block);
    CollisionComp->SetCollisionResponseToChannel(ECC_Camera, ECR_Ignore);

    // Hit / Overlap 이벤트 플래그 명시
    CollisionComp->SetNotifyRigidBodyCollision(true); // Hit 이벤트 생성
    CollisionComp->SetGenerateOverlapEvents(true);    // Overlap 이벤트 생성
    RootComponent = CollisionComp;

    ProjectileMovement = CreateDefaultSubobject<UProjectileMovementComponent>(TEXT("ProjectileComp"));
    ProjectileMovement->UpdatedComponent = CollisionComp;
    ProjectileMovement->InitialSpeed = 2400.f;
    ProjectileMovement->MaxSpeed = 2400.f;
    ProjectileMovement->bRotationFollowsVelocity = true;
    ProjectileMovement->bShouldBounce = false;
    ProjectileMovement->ProjectileGravityScale = 0.2f;

    InitialLifeSpan = 4.f;
}

void AHitboxProjectile::BeginPlay()
{
    Super::BeginPlay();

    // 생성자보다 BeginPlay에서 델리게이트를 바인딩하는 것이 핫 리로드/CDO 안전성에 유리합니다.
    CollisionComp->OnComponentHit.AddDynamic(this, &AHitboxProjectile::OnProjectileHit);
    CollisionComp->OnComponentBeginOverlap.AddDynamic(this, &AHitboxProjectile::OnProjectileOverlap);

    // 발사한 액터(소유자)와 충돌하지 않도록 무시 목록에 추가
    if (AActor* OwnerActor = GetOwner())
    {
        CollisionComp->IgnoreActorWhenMoving(OwnerActor, true);
    }
}

void AHitboxProjectile::OnProjectileHit(
    UPrimitiveComponent* HitComp,
    AActor* OtherActor,
    UPrimitiveComponent* OtherComp,
    FVector NormalImpulse,
    const FHitResult& Hit)
{
    if (!IsValid(OtherActor) || OtherActor == this || OtherActor == GetOwner())
    {
        return;
    }

    // 물리 시뮬레이션 중인 대상이라면 충돌 방향으로 임펄스 전달
    if (IsValid(OtherComp) && OtherComp->IsSimulatingPhysics())
    {
        OtherComp->AddImpulseAtLocation(GetVelocity() * 100.f, Hit.ImpactPoint);
    }

    UGameplayStatics::ApplyDamage(OtherActor, DamageAmount, GetInstigatorController(), this, UDamageType::StaticClass());
    Destroy();
}

void AHitboxProjectile::OnProjectileOverlap(
    UPrimitiveComponent* OverlappedComponent,
    AActor* OtherActor,
    UPrimitiveComponent* OtherComp,
    int32 OtherBodyIndex,
    bool bFromSweep,
    const FHitResult& SweepResult)
{
    if (!IsValid(OtherActor) || OtherActor == this || OtherActor == GetOwner())
    {
        return;
    }

    UE_LOG(LogTemp, Verbose, TEXT("Projectile overlapped with: %s"), *OtherActor->GetName());
}
```

> [!WARNING]
> **Hit 이벤트가 안 들어오는 1순위 원인**
> `OnComponentHit`을 바인딩했는데도 콜백이 절대 호출되지 않는다면 다음 두 가지를 확인하세요.
> 1. `SetNotifyRigidBodyCollision(true)` (디테일 패널의 **Simulation Generates Hit Events**)가 켜져 있는가?
> 2. 두 컴포넌트 모두 서로에 대해 **Block** 응답이며, 최소 한쪽은 이동(Physics 또는 Sweep) 중인가?

---

## 7.4 트레이스(Trace)와 쿼리(Query) 실전 패턴

`UWorld`는 공간 질의를 위한 세 가지 핵심 메서드를 제공합니다.

| 쿼리 종류 | 대표 함수 | 형태 | 용도 |
|---|---|---|---|
| **Line Trace** | `LineTraceSingleByChannel` | 가느다란 선(Ray) | 히트스캔 사격, 카메라 시선 상호작용, 바닥 체크 |
| **Sweep** | `SweepMultiByChannel` | 도형(Sphere/Box/Capsule) 이동 | 근접 무기 궤적 판정, 두꺼운 레이저, 대시 충돌 |
| **Overlap** | `OverlapMultiByObjectType` | 특정 위치의 정적 도형 | 폭발 범위 데미지, 광역 디버프, 주변 아이템 스캔 |

### 1. 카메라 전방 상호작용 라인 트레이스

```cpp
// Source/MyActionGame/Private/Character/InteractionComponent.cpp
#include "DrawDebugHelpers.h"
#include "Engine/World.h"

bool UInteractionComponent::TryTraceInteractable(float TraceDistance, FHitResult& OutHit) const
{
    const AActor* Owner = GetOwner();
    if (!IsValid(Owner) || !GetWorld())
    {
        return false;
    }

    FVector EyeLocation;
    FRotator EyeRotation;
    Owner->GetActorEyesViewPoint(EyeLocation, EyeRotation);

    const FVector TraceEnd = EyeLocation + (EyeRotation.Vector() * TraceDistance);

    FCollisionQueryParams QueryParams;
    QueryParams.AddIgnoredActor(Owner);
    QueryParams.bTraceComplex = false;

    const bool bHit = GetWorld()->LineTraceSingleByChannel(
        OutHit,
        EyeLocation,
        TraceEnd,
        ECC_Visibility,
        QueryParams);

#if ENABLE_DRAW_DEBUG
    const FColor LineColor = bHit ? FColor::Green : FColor::Red;
    DrawDebugLine(GetWorld(), EyeLocation, TraceEnd, LineColor, false, 1.5f, 0, 1.5f);
    if (bHit)
    {
        DrawDebugSphere(GetWorld(), OutHit.ImpactPoint, 8.f, 12, FColor::Yellow, false, 1.5f);
    }
#endif

    return bHit;
}
```

### 2. 근접 공격/폭발용 Sphere Sweep

`LineTrace`는 판정이 너무 얇아 빠른 근접 무기가 적 사이를 빠져나가기 쉽습니다. 이때는 `SweepMultiByChannel`로 두께감 있는 구(Sphere) 또는 캡슐(Capsule)을 쓸고 지나가게 합니다.

```cpp
void PerformMeleeSweep(UWorld* World, AActor* Attacker, const FVector& Start, const FVector& End, float Radius)
{
    if (!World || !IsValid(Attacker))
    {
        return;
    }

    TArray<FHitResult> HitResults;
    FCollisionQueryParams Params;
    Params.AddIgnoredActor(Attacker);

    const FCollisionShape SphereShape = FCollisionShape::MakeSphere(Radius);
    const bool bAnyHit = World->SweepMultiByChannel(
        HitResults,
        Start,
        End,
        FQuat::Identity,
        ECC_Pawn,
        SphereShape,
        Params);

    if (bAnyHit)
    {
        // 같은 프레임에 동일 액터가 여러 컴포넌트(캡슐+메시)로 중복 피격되는 것을 방지
        TSet<AActor*> DamagedActors;

        for (const FHitResult& Hit : HitResults)
        {
            AActor* Target = Hit.GetActor();
            if (IsValid(Target) && !DamagedActors.Contains(Target))
            {
                DamagedActors.Add(Target);
                UE_LOG(LogTemp, Log, TEXT("Melee Hit: %s at %s"), *Target->GetName(), *Hit.ImpactPoint.ToString());
            }
        }
    }
}
```

> [!NOTE]
> **Multi Trace vs. Single Trace 주의점**
> `SweepMultiByChannel`은 경로상의 **Overlap** 대상을 모두 수집한 뒤, 첫 번째 **Block** 대상을 만나는 지점에서 멈춥니다. 따라서 적의 콜리전이 `Block`으로 설정되어 있으면 맨 앞의 적 1명만 맞고 뒤의 적들은 맞지 않습니다. 관통 근접 공격을 구현하려면 `WeaponTrace` 같은 커스텀 채널을 만들어 적에게는 `Overlap`, 벽에는 `Block`으로 설정하세요.

---

## 7.5 Chaos 물리(Physics) 기본 제어

C++에서 물체(`UPrimitiveComponent`)에 물리 시뮬레이션과 힘을 가하는 핵심 API입니다.

| 함수 | 특징 | 사용 예시 |
|---|---|---|
| `SetSimulatePhysics(true)` | Chaos 중력·강체 시뮬레이션 활성화 | 쓰러지는 나무통, 사망 후 래그돌 |
| `AddImpulse(Impulse, BoneName, bVelChange)` | 순간적인 충격량 적용 (프레임 독립) | 폭발 밀쳐내기, 투사체 타격, 넉백 |
| `AddForce(Force, BoneName, bAccelChange)` | 지속적인 힘 적용 (`Tick`에서 프레임마다 호출) | 바람, 자기장, 로켓 추진력 |
| `SetCollisionProfileName("Ragdoll")` | 캐릭터 메시용 표준 래그돌 프리셋 적용 | 캐릭터 사망 연출 |

```cpp
// 캐릭터 사망 시 스켈레탈 메시 래그돌 전환 예시
void EnableRagdoll(USkeletalMeshComponent* Mesh, UCapsuleComponent* Capsule)
{
    if (IsValid(Capsule))
    {
        Capsule->SetCollisionEnabled(ECollisionEnabled::NoCollision);
    }

    if (IsValid(Mesh))
    {
        Mesh->SetCollisionProfileName(TEXT("Ragdoll"));
        Mesh->SetSimulatePhysics(true);
    }
}
```

### 디버깅 콘솔 명령어

PIE 실행 중 콜리전 형상이나 물리 바디를 눈으로 확인하고 싶을 때 사용합니다.

```text
show Collision      // 월드의 모든 콜리전 프리미티브 와이어프레임 표시
pxvis collision     // Chaos 물리 충돌체 시각화 (일부 버전에서 showflag와 병행)
```

---

## 7.6 자주 하는 실수와 모범 사례

1. **콜리전 중복 피격**: `Multi` 계열 트레이스는 한 액터가 여러 컴포넌트를 가질 때 같은 액터를 여러 번 반환할 수 있습니다. 반드시 `TSet<AActor*>`로 중복을 제거하세요.
2. **Release 빌드에서의 `DrawDebug` 잔류**: 디버그 선 그리기는 항상 `#if ENABLE_DRAW_DEBUG` (또는 `UE_ENABLE_DEBUG_DRAWING`) 가드로 감싸 배포 빌드의 성능과 화면을 보호하세요.
3. **고속 투사체 터널링(Tunneling)**: 속도가 매우 빠른 총알이 얇은 벽을 뚫고 지나갈 때는 `UProjectileMovementComponent` 대신 프레임당 이전 위치 → 현재 위치를 잇는 `LineTraceSingleByChannel`로 이동 경로를 검사하세요.
4. **`bUseCCD` 활성화**: 물리 시뮬레이션 중인 작은 강체가 바닥을 뚫고 떨어진다면 `BodyInstance.bUseCCD = true`(Continuous Collision Detection)를 켜세요. (단, 연산 비용이 증가하므로 꼭 필요한 물체에만 적용합니다.)

---

## 요약

- UE5의 **Chaos** 콜리전은 두 대상의 응답 중 더 낮은 우선순위(`Ignore < Overlap < Block`)를 따르며, 성능 최적화를 위해 `QueryOnly`, `PhysicsOnly`, `QueryAndPhysics`를 구분해 사용합니다.
- 실무에서는 `Project Settings → Collision`에 전용 **Object / Trace Channel**을 추가하고 C++ 별칭 매크로로 관리합니다.
- `OnComponentHit`에는 `SetNotifyRigidBodyCollision(true)`가, `OnComponentBeginOverlap`에는 `SetGenerateOverlapEvents(true)`가 필수이며, 콜백 함수에는 반드시 `UFUNCTION()`을 붙여야 합니다.
- `LineTrace`(정밀 선형 판정), `Sweep`(두께가 있는 이동 판정), `Overlap`(범위 내 정적 판정)을 상황에 맞게 선택하고, `Multi` 쿼리는 `TSet<AActor*>`로 중복 피격을 방지합니다.

---

## 연습문제

1. `Project Settings → Engine → Collision`에서 `InteractTrace`라는 커스텀 Trace Channel(기본 응답: `Ignore`)을 만들고, 상호작용 가능한 상자 블루프린트(`BP_TreasureBox`)만 `InteractTrace`에 `Block` 응답을 하도록 설정해 보세요.
2. `AHitboxProjectile`을 발사하는 함수를 `AActionCharacter`에 추가하고, `E` 키 또는 마우스 왼쪽 버튼으로 발사했을 때 물리 큐브(`Simulate Physics` 활성화)가 `AddImpulseAtLocation`으로 밀려나는지 확인해 보세요.
3. `PerformMeleeSweep` 함수를 활용해 캐릭터 전방 `150.f` 위치까지 반경 `50.f`의 `SweepMultiByChannel`을 수행하고, 피격된 적 액터의 이름을 출력하며 `DrawDebugCapsule` 또는 `DrawDebugSphere`로 궤적을 시각화해 보세요.
4. 6장에서 만든 사망 흐름에 `EnableRagdoll()`을 연동해 캐릭터가 사망했을 때 캡슐 콜리전이 꺼지고 메시가 Chaos 물리로 자연스럽게 쓰러지도록 구현해 보세요.

---

[◀ 이전: 6장. GameMode, PlayerController, GameState](ch06-GameMode_PlayerController_GameState.md) | [📖 목차](00-목차.md) | [다음: 8장. 스켈레탈 메시와 Animation Blueprint ▶](ch08-스켈레탈메시와AnimationBlueprint.md)
