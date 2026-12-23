# 2장. Actor와 Component, UObject 아키텍처

[◀ 이전: 1장. Unreal Engine 5 개요와 에디터 입문](ch01-UnrealEngine5개요와에디터입문.md) | [📖 목차](00-목차.md) | [다음: 3장. C++ 리플렉션 시스템과 GC ▶](ch03-Cpp리플렉션시스템과GC.md)

---

## 2.1 UObject 핵심 상속 계층과 명명 규칙

Unreal Engine 5에서 에디터 노출, 가비지 컬렉션(GC), 직렬화(Save/Load), 블루프린트 연동, 네트워크 복제의 혜택을 받는 모든 클래스는 **`UObject`**에서 상속됩니다.

![UE5 UObject 핵심 상속 계층](images/ue5-uobject-hierarchy.svg)

### UE5 C++ 접두사(Prefix) 규칙

Unreal Header Tool(UHT)과 엔진 코드베이스는 클래스의 역할을 이름 접두사로 엄격하게 구분합니다. 이 규칙을 어기면 컴파일 에러가 발생하므로 반드시 지켜야 합니다.

| 접두사 | 의미 | 예시 |
|---|---|---|
| **`U`** | `UObject` 파생 클래스 (`AActor` 제외) | `UActorComponent`, `UDataAsset`, `UUserWidget` |
| **`A`** | `AActor` 파생 클래스 (월드 배치·복제 가능) | `AActor`, `APawn`, `ACharacter`, `AGameModeBase` |
| **`F`** | 일반 C++ 구조체 및 비-`UObject` 클래스 | `FVector`, `FRotator`, `FHitResult`, `FString` |
| **`E`** | 열거형 (`enum class`) | `ECollisionChannel`, `EMovementMode` |
| **`I`** | 인터페이스 (`UInterface` 짝 클래스) | `IInteractable`, `IGenericTeamAgentInterface` |
| **`T`** | 템플릿 클래스 | `TArray`, `TMap`, `TSubclassOf`, `TObjectPtr` |
| **`b`** | 불리언(`bool`) 멤버 변수 | `bIsDead`, `bCanJump` |

### `AActor` vs `UObject` vs `UActorComponent`

- **`UObject`**: 가볍고 범용적인 객체 기반 클래스. 월드 위치(Transform)나 `Tick()`이 기본으로 없습니다. 데이터 객체, 서브시스템, 어빌리티 인스턴스 등에 적합합니다.
- **`AActor`**: 월드(`UWorld`)에 **스폰(Spawn)**하고 배치할 수 있는 엔티티입니다. 네트워크 복제, 수명주기 이벤트, `Tick()`, 컴포넌트 트리를 가질 수 있습니다.
- **`UActorComponent`**: 액터에 부착되어 **재사용 가능한 기능 모듈**을 제공합니다.
  - `UActorComponent`: Transform이 없는 순수 로직 컴포넌트(예: 인벤토리, 스탯, 체력, AI 감지 관리)
  - `USceneComponent`: Transform과 부모-자식 부착 계층을 갖는 컴포넌트(예: 스프링암, 카메라, 소켓 부착점)
  - `UPrimitiveComponent`: 렌더링과 콜리전/물리 시뮬레이션을 수행하는 컴포넌트(예: `UStaticMeshComponent`, `USkeletalMeshComponent`, `UCapsuleComponent`)

---

## 2.2 게임플레이 프레임워크 한눈에 보기

UE5에서 `AActor`의 하위 클래스들은 단순한 3D 오브젝트를 넘어 게임의 규칙과 플레이어 소유권을 명확히 분리합니다.

![UE5 게임플레이 프레임워크 계층](images/ue5-gameplay-framework.svg)

| 클래스 | 수명주기 | 핵심 책임 |
|---|---|---|
| `UGameInstance` | 게임 프로세스 시작~종료 | 레벨 전환 시에도 유지되는 전역 데이터(세션, 오디오 설정 등) |
| `AGameModeBase` | 현재 레벨(서버 전용) | 게임 규칙, 기본 Pawn/Controller 클래스 지정, 스폰·승패 판정 |
| `AGameStateBase` | 현재 레벨(전체 복제) | 매치 경과 시간, 팀 점수 등 모든 클라이언트가 공유할 월드 상태 |
| `APlayerController` | 현재 레벨(서버 + 소유 클라) | 플레이어 입력, 카메라 관리, UI 소유, `Possess()` 수행 |
| `APlayerState` | 현재 레벨(전체 복제) | 플레이어 닉네임, 핑, 개인 점수 등 Pawn이 죽어 교체돼도 유지할 상태 |
| `APawn` / `ACharacter` | 스폰~파괴(전체 복제) | 월드 내 실제 물리적 아바타(메시, 이동, 애니메이션) |

> [!NOTE]
> 게임플레이 프레임워크의 심화 설계와 C++ 구현은 **6장. GameMode, PlayerController, GameState**에서 자세히 다룹니다.

---

## 2.3 생성 방식 3대장: `CreateDefaultSubobject`, `NewObject`, `SpawnActor`

UE5에서는 `new` / `delete`로 `UObject` 계열을 직접 생성하거나 해제해서는 **절대 안 됩니다.** 반드시 용도에 맞는 엔진 팩토리 함수를 사용해야 합니다.

| 생성 함수 | 대상 클래스 | 호출 위치 | 비고 |
|---|---|---|---|
| **`CreateDefaultSubobject<T>`** | 컴포넌트(`UActorComponent` 계열) | **생성자(Constructor) 내부에서만** | CDO(Class Default Object)에 기본 컴포넌트 등록 |
| **`NewObject<T>`** | 일반 `UObject` 또는 런타임 컴포넌트 | 런타임 함수(`BeginPlay` 등) | Outer(소유자) 지정 필수, GC 추적 대상 |
| **`UWorld::SpawnActor<T>`** | `AActor` 파생 클래스 | 런타임 함수 | 월드에 스폰하고 수명주기 이벤트 호출 |

### 실전 예제: 상호작용 가능한 보물상자 액터(`ATreasureChest`)

컴포넌트 조합(Composition) 패턴을 사용해 충돌 박스, 스태틱 메시, 포인트 라이트를 조립한 C++ 액터 예제입니다.

#### `TreasureChest.h`

```cpp
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "TreasureChest.generated.h"

class USceneComponent;
class UStaticMeshComponent;
class UBoxComponent;
class UPointLightComponent;

UCLASS()
class ACTIONLAB_API ATreasureChest : public AActor
{
    GENERATED_BODY()

public:
    ATreasureChest();

    /** 상자를 열어 보상을 획득합니다. */
    UFUNCTION(BlueprintCallable, Category = "Chest")
    void OpenChest();

protected:
    virtual void BeginPlay() override;
    virtual void EndPlay(const EEndPlayReason::Type EndPlayReason) override;

private:
    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Components", meta = (AllowPrivateAccess = "true"))
    TObjectPtr<USceneComponent> SceneRoot;

    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Components", meta = (AllowPrivateAccess = "true"))
    TObjectPtr<UStaticMeshComponent> ChestMesh;

    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Components", meta = (AllowPrivateAccess = "true"))
    TObjectPtr<UBoxComponent> InteractionBox;

    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Components", meta = (AllowPrivateAccess = "true"))
    TObjectPtr<UPointLightComponent> GlowLight;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Chest", meta = (AllowPrivateAccess = "true"))
    bool bIsOpened = false;

    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Chest", meta = (AllowPrivateAccess = "true", ClampMin = "0"))
    int32 GoldReward = 100;
};
```

#### `TreasureChest.cpp`

```cpp
#include "TreasureChest.h"
#include "Components/BoxComponent.h"
#include "Components/PointLightComponent.h"
#include "Components/StaticMeshComponent.h"
#include "ActionLab.h"

ATreasureChest::ATreasureChest()
{
    // 성능 최적화: 매 프레임 Tick이 필요 없는 정적/이벤트 기반 액터는 반드시 false로 설정
    PrimaryActorTick.bCanEverTick = false;

    // 1. 루트 컴포넌트 생성 및 지정
    SceneRoot = CreateDefaultSubobject<USceneComponent>(TEXT("SceneRoot"));
    SetRootComponent(SceneRoot);

    // 2. 메시 컴포넌트 생성 및 루트에 부착
    ChestMesh = CreateDefaultSubobject<UStaticMeshComponent>(TEXT("ChestMesh"));
    ChestMesh->SetupAttachment(SceneRoot);
    ChestMesh->SetCollisionProfileName(TEXT("BlockAll"));

    // 3. 상호작용 트리거 박스 생성 및 부착
    InteractionBox = CreateDefaultSubobject<UBoxComponent>(TEXT("InteractionBox"));
    InteractionBox->SetupAttachment(SceneRoot);
    InteractionBox->SetBoxExtent(FVector(120.f, 120.f, 80.f));
    InteractionBox->SetCollisionProfileName(TEXT("Trigger"));

    // 4. 보상 빛 효과용 포인트 라이트
    GlowLight = CreateDefaultSubobject<UPointLightComponent>(TEXT("GlowLight"));
    GlowLight->SetupAttachment(ChestMesh);
    GlowLight->SetRelativeLocation(FVector(0.f, 0.f, 65.f));
    GlowLight->SetIntensity(2000.f);
    GlowLight->SetLightColor(FColor(255, 210, 80));
    GlowLight->SetVisibility(false);
}

void ATreasureChest::BeginPlay()
{
    Super::BeginPlay();
    UE_LOG(LogActionLab, Log, TEXT("[%s] 보물상자 준비 완료 (보상: %d Gold)"), *GetName(), GoldReward);
}

void ATreasureChest::EndPlay(const EEndPlayReason::Type EndPlayReason)
{
    UE_LOG(LogActionLab, Log, TEXT("[%s] 보물상자 종료 (Reason: %d)"), *GetName(), static_cast<int32>(EndPlayReason));
    Super::EndPlay(EndPlayReason);
}

void ATreasureChest::OpenChest()
{
    if (bIsOpened)
    {
        return;
    }

    bIsOpened = true;
    GlowLight->SetVisibility(true);
    UE_LOG(LogActionLab, Display, TEXT("[%s] 상자가 열렸습니다! +%d Gold"), *GetName(), GoldReward);
}
```

> [!TIP]
> UE5에서는 헤더의 `UObject` 포인터 멤버 변수에 원시 포인터(`UStaticMeshComponent*`) 대신 **`TObjectPtr<UStaticMeshComponent>`**를 사용하는 것이 공식 권장 사항입니다. 에디터 빌드에서 지연 로딩(Lazy Loading)과 참조 추적을 지원하며, 패키징(Shipping) 빌드에서는 원시 포인터와 동일한 성능으로 컴파일됩니다.

---

## 2.4 `AActor` 수명주기(Lifecycle)와 주요 가상 함수

액터가 월드에 생성되고 파괴되기까지 호출되는 핵심 이벤트 순서를 이해하면 초기화 타이밍 버그(`nullptr` 크래시 등)를 크게 줄일 수 있습니다.

```text
[에디터/CDO 생성]
  Constructor (생성자)         -> CreateDefaultSubobject, 기본값 설정 전용
        │
[월드 배치 / SpawnActor]
  PostInitializeComponents()   -> 모든 컴포넌트 초기화 완료 직후 (바인딩/캐싱)
        │
  BeginPlay()                  -> 게임플레이 시작 (다른 액터/서브시스템 참조 안전)
        │
  Tick(float DeltaTime)        -> 매 프레임 (bCanEverTick = true일 때만)
        │
[Destroy() / 레벨 언로드]
  EndPlay(EEndPlayReason)      -> 타이머/델리게이트 정리, 리소스 해제
        │
  BeginDestroy()               -> GC에 의해 메모리 해제 직전
```

### 런타임에 액터를 스폰하고 파괴하기

```cpp
// 예: 다른 액터나 GameMode 내부에서 보물상자 동적 스폰
void ASpawnerActor::SpawnChest(TSubclassOf<ATreasureChest> ChestClass, const FVector& Location)
{
    UWorld* World = GetWorld();
    if (!World || !ChestClass)
    {
        return;
    }

    FActorSpawnParameters SpawnParams;
    SpawnParams.Owner = this;
    SpawnParams.SpawnCollisionHandlingOverride = ESpawnActorCollisionHandlingMethod::AdjustIfPossibleButAlwaysSpawn;

    const FTransform SpawnTransform(FRotator::ZeroRotator, Location);
    ATreasureChest* NewChest = World->SpawnActor<ATreasureChest>(ChestClass, SpawnTransform, SpawnParams);

    if (NewChest)
    {
        UE_LOG(LogActionLab, Log, TEXT("동적 스폰 성공: %s"), *NewChest->GetName());
    }
}
```

> [!WARNING]
> **생성자(Constructor) 안에서 `GetWorld()`를 호출하거나 다른 액터를 찾지 마세요.** 생성자는 엔진 시작 시 CDO(Class Default Object)를 만들 때도 실행되므로, 월드 의존 로직은 반드시 `BeginPlay()` 또는 `PostInitializeComponents()`에 작성해야 합니다.

---

## 2.5 재사용 가능한 커스텀 `UActorComponent` 만들기

상속을 깊게 파는 것보다 **컴포넌트 조합(Composition)**을 활용하면 `Player`, `Enemy`, `DestructibleCrate` 모두가 동일한 체력 로직을 공유할 수 있습니다.

#### `HealthComponent.h`

```cpp
#pragma once

#include "CoreMinimal.h"
#include "Components/ActorComponent.h"
#include "HealthComponent.generated.h"

DECLARE_DYNAMIC_MULTICAST_DELEGATE_TwoParams(FOnHealthChangedSignature, float, CurrentHealth, float, MaxHealth);
DECLARE_DYNAMIC_MULTICAST_DELEGATE(FOnDeathSignature);

UCLASS(ClassGroup = (Custom), meta = (BlueprintSpawnableComponent))
class ACTIONLAB_API UHealthComponent : public UActorComponent
{
    GENERATED_BODY()

public:
    UHealthComponent();

    UFUNCTION(BlueprintCallable, Category = "Health")
    void ApplyDamage(float DamageAmount);

    UFUNCTION(BlueprintPure, Category = "Health")
    float GetHealthRatio() const { return MaxHealth > 0.f ? CurrentHealth / MaxHealth : 0.f; }

    UPROPERTY(BlueprintAssignable, Category = "Health|Events")
    FOnHealthChangedSignature OnHealthChanged;

    UPROPERTY(BlueprintAssignable, Category = "Health|Events")
    FOnDeathSignature OnDeath;

protected:
    virtual void BeginPlay() override;

private:
    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Health", meta = (AllowPrivateAccess = "true", ClampMin = "1.0"))
    float MaxHealth = 100.f;

    UPROPERTY(VisibleInstanceOnly, BlueprintReadOnly, Category = "Health", meta = (AllowPrivateAccess = "true"))
    float CurrentHealth = 0.f;

    bool bIsDead = false;
};
```

#### `HealthComponent.cpp`

```cpp
#include "HealthComponent.h"

UHealthComponent::UHealthComponent()
{
    PrimaryComponentTick.bCanEverTick = false;
}

void UHealthComponent::BeginPlay()
{
    Super::BeginPlay();
    CurrentHealth = MaxHealth;
    OnHealthChanged.Broadcast(CurrentHealth, MaxHealth);
}

void UHealthComponent::ApplyDamage(float DamageAmount)
{
    if (bIsDead || DamageAmount <= 0.f)
    {
        return;
    }

    CurrentHealth = FMath::Clamp(CurrentHealth - DamageAmount, 0.f, MaxHealth);
    OnHealthChanged.Broadcast(CurrentHealth, MaxHealth);

    if (FMath::IsNearlyZero(CurrentHealth))
    {
        bIsDead = true;
        OnDeath.Broadcast();
    }
}
```

`meta = (BlueprintSpawnableComponent)` 지정자를 붙이면 에디터의 **Details → + Add** 메뉴에서 이 컴포넌트를 어떤 액터에나 직접 부착할 수 있습니다.

---

## 요약

- UE5의 객체 계층은 **`UObject`**를 정점으로 **`AActor`(월드 엔티티)**와 **`UActorComponent`(재사용 기능 모듈)**로 나뉜다.
- 접두사 규칙(`U`, `A`, `F`, `E`, `I`, `T`, `b`)은 UHT와 엔진 아키텍처의 필수 약속이다.
- 생성은 **`CreateDefaultSubobject`**(생성자 컴포넌트), **`NewObject`**(런타임 `UObject`), **`SpawnActor`**(런타임 `AActor`)를 구분해 사용한다.
- `UObject` 포인터 멤버 변수는 UE5 권장 방식인 **`TObjectPtr<T>`**로 선언하고, 불필요한 `bCanEverTick`은 반드시 `false`로 꺼둔다.
- 체력·인벤토리·상호작용 같은 기능은 깊은 상속 대신 **커스텀 `UActorComponent` + 델리게이트**로 조합하는 것이 확장성과 유지보수에 유리하다.

---

## 연습문제

1. `ATreasureChest` 클래스를 프로젝트에 추가하고, 이를 상속한 블루프린트 클래스 `BP_TreasureChest`를 만들어 적절한 스태틱 메시를 지정한 뒤 레벨에 배치하세요.
2. `ATreasureChest`에 `OnChestOpened` 다이나믹 멀티캐스트 델리게이트를 추가하고, `OpenChest()` 호출 시 블루프린트에서 파티클이나 사운드를 재생할 수 있게 연결해 보세요.
3. `UHealthComponent`에 `Heal(float HealAmount)` 함수를 구현하고, 이미 사망한 상태(`bIsDead == true`)에서는 회복되지 않도록 방어 코드를 작성하세요.
4. `BeginPlay()`에서 `UWorld::SpawnActor`를 사용해 3개의 `ATreasureChest`를 X축 간격 250cm로 일렬 배치하는 스포너 액터(`AChestSpawner`)를 구현하세요.

---

[◀ 이전: 1장. Unreal Engine 5 개요와 에디터 입문](ch01-UnrealEngine5개요와에디터입문.md) | [📖 목차](00-목차.md) | [다음: 3장. C++ 리플렉션 시스템과 GC ▶](ch03-Cpp리플렉션시스템과GC.md)
