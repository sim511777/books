# 4장. 블루프린트와 C++ 하이브리드 설계

[◀ 이전: 3장. C++ 리플렉션 시스템과 GC](ch03-Cpp리플렉션시스템과GC.md) | [📖 목차](00-목차.md) | [다음: 5장. Enhanced Input과 캐릭터 이동 ▶](ch05-EnhancedInput과캐릭터이동.md)

---

언리얼 엔진 5(UE5) 실무 프로젝트에서 "전부 C++로 개발할 것인가, 전부 블루프린트로 개발할 것인가"라는 질문은 잘못된 이분법입니다. 대규모 상용 게임은 예외 없이 **C++와 블루프린트(Blueprint)의 하이브리드 아키텍처**를 채택합니다. C++로 성능 민감한 핵심 로직, 데이터 구조, 프레임워크 기반 클래스를 설계하고, 블루프린트로 에셋 바인딩, 파라미터 튜닝, 레벨 이벤트, 시각적 연출(VFX/SFX/UI)을 조합하는 방식이 생산성과 성능을 동시에 극대화하기 때문입니다.

이번 장에서는 UE 5.4+ 기준으로 C++와 블루프린트 사이의 경계를 어떻게 설계해야 하는지, `UFUNCTION` 지정자(`BlueprintCallable`, `BlueprintPure`, `BlueprintImplementableEvent`, `BlueprintNativeEvent`)를 어떻게 활용하는지, 그리고 실무에서 자주 마주치는 `UPROPERTY` 노출 전략, `TSubclassOf`, `TSoftClassPtr`, 델리게이트(Delegate) 바인딩 패턴을 살펴봅니다.

---

## 4.1 하이브리드 아키텍처: 무엇을 어디에 둘 것인가?

C++와 블루프린트의 역할 분담은 **변경 빈도**, **실행 성능**, **협업 대상(프로그래머 vs. 기획자/아티스트)**이라는 세 가지 축으로 결정합니다.

| 구분 | C++ 권장 영역 | 블루프린트 권장 영역 |
|---|---|---|
| **핵심 역할** | 기반 클래스(Base Class), 시스템, 알고리즘, 네트워크 복제 | 파생 클래스(Child BP), 에셋 연결, 수치 튜닝, 연출 조합 |
| **성능 특성** | 네이티브 기계어 실행 (고빈도 `Tick`, 물리, AI 연산에 유리) | VM(Bytecode) 오버헤드 존재 (저빈도 이벤트, 상태 전환에 적합) |
| **에셋 참조** | 경로 하드코딩 지양 (취약함) | 메시, 머티리얼, 나이아가라, 사운드, 애니메이션 BP 직접 지정 |
| **이터레이션 속도** | 컴파일 필요 (Live Coding 또는 에디터 재시작) | 저장 즉시 반영 (기획자·디자이너 단독 수정 가능) |
| **버전 관리** | 텍스트 기반 Git diff/merge 용이 | 바이너리(`.uasset`)로 충돌 병합 불가 |
| **대표 예시** | `ABaseWeapon`, `UHealthComponent`, `UMyGameInstance` | `BP_Sword_Fire`, `WBP_HUD`, 레벨 시퀀스 트리거 |

```mermaid
flowchart TB
    subgraph CPP["C++ 계층 (시스템 · 로직 · 성능)"]
        BaseChar["ABaseCharacter (C++)"]
        HealthComp["UHealthComponent (C++)"]
        BaseWeapon["ABaseWeapon (C++)"]
    end

    subgraph BP["블루프린트 계층 (에셋 · 튜닝 · 연출)"]
        HeroBP["BP_HeroCharacter"]
        SwordBP["BP_FireSword"]
        HitVFX["Niagara / Sound / CameraShake"]
    end

    BaseChar --> HeroBP
    HealthComp -.->|기본 서브오브젝트| BaseChar
    BaseWeapon --> SwordBP
    HeroBP -->|TSubclassOf 참조| SwordBP
    SwordBP -->|이벤트 훅 구현| HitVFX
```

> [!TIP]
> **황금 규칙: "C++에서 상속받고, 블루프린트에서 확장하라."**
> 블루프린트가 C++ 부모 클래스를 상속받는 단방향 의존성은 매우 깔끔합니다. 반대로 C++ 코드가 특정 블루프린트 에셋을 직접 참조하거나 이름을 하드코딩하면 유지보수가 급격히 어려워집니다. C++는 인터페이스(`UInterface`), 델리게이트, `BlueprintNativeEvent`를 통해 "언제 호출할지"만 정의하고, 블루프린트는 "무엇을 재생할지"를 채워 넣으세요.

---

## 4.2 UFUNCTION 블루프린트 노출 지정자 심화

C++ 함수를 블루프린트에 공개하거나, 반대로 C++가 블루프린트에 구현된 함수를 호출하려면 `UFUNCTION` 매크로 지정자를 정확히 이해해야 합니다.

### 주요 지정자 비교

| 지정자 | 호출 방향 | 실행 핀(Exec Pin) | C++ 구현 필요 | BP 오버라이드 |
|---|---|---|---|---|
| `BlueprintCallable` | BP → C++ | 있음 | 필수 | 불가 |
| `BlueprintPure` | BP → C++ | 없음 (평가 시마다 재실행) | 필수 | 불가 |
| `BlueprintImplementableEvent` | C++ → BP | (BP 쪽은 이벤트 노드) | **작성 금지** (UHT 자동 생성) | BP에서 구현 |
| `BlueprintNativeEvent` | C++ → BP (기본은 C++) | (BP 쪽은 이벤트/오버라이드) | `_Implementation` 필수 | 선택적 (Parent 호출 가능) |

### 1. `BlueprintCallable`과 `BlueprintPure`

`BlueprintCallable`은 상태를 변경하거나 부수 효과(Side Effect)가 있는 함수에, `BlueprintPure`는 상태를 바꾸지 않는 단순 조회(Getter)나 수학 계산 함수에 사용합니다.

```cpp
// Source/MyActionGame/Public/Combat/HealthComponent.h
#pragma once

#include "CoreMinimal.h"
#include "Components/ActorComponent.h"
#include "HealthComponent.generated.h"

DECLARE_DYNAMIC_MULTICAST_DELEGATE_FourParams(
    FOnHealthChangedSignature,
    UHealthComponent*, OwningHealthComp,
    float, NewHealth,
    float, Delta,
    AActor*, InstigatorActor);

UCLASS(ClassGroup = (Combat), meta = (BlueprintSpawnableComponent))
class MYACTIONGAME_API UHealthComponent : public UActorComponent
{
    GENERATED_BODY()

public:
    UHealthComponent();

    /** 데미지 또는 회복을 적용합니다. */
    UFUNCTION(BlueprintCallable, Category = "Combat|Health")
    void ApplyHealthChange(float Delta, AActor* InstigatorActor);

    /** 현재 체력을 반환합니다. (const 함수는 자동으로 Pure 취급) */
    UFUNCTION(BlueprintPure, Category = "Combat|Health")
    float GetCurrentHealth() const { return CurrentHealth; }

    /** 0.0 ~ 1.0 사이의 체력 비율을 반환합니다. */
    UFUNCTION(BlueprintPure, Category = "Combat|Health")
    float GetHealthPercent() const;

    /** 생존 여부를 반환합니다. */
    UFUNCTION(BlueprintPure, Category = "Combat|Health")
    bool IsAlive() const { return CurrentHealth > 0.f; }

    UPROPERTY(BlueprintAssignable, Category = "Combat|Health")
    FOnHealthChangedSignature OnHealthChanged;

protected:
    virtual void BeginPlay() override;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Combat|Health", meta = (ClampMin = "1.0"))
    float MaxHealth = 100.f;

    UPROPERTY(VisibleInstanceOnly, BlueprintReadOnly, Category = "Combat|Health")
    float CurrentHealth = 100.f;
};
```

> [!WARNING]
> **`BlueprintPure` 함수의 함정**
> `BlueprintPure` 노드는 출력 핀이 여러 노드에 연결되어 있을 때, **연결된 각 노드마다 함수가 다시 호출됩니다.** 비용이 큰 연산(배열 순회, 라인 트레이스, 거리 계산 등)을 `BlueprintPure`로 노출하면 의도치 않게 프레임마다 수차례 중복 실행될 수 있습니다. 무거운 연산은 반드시 `BlueprintCallable`로 만들어 블루프린트에서 실행 순서를 명시적으로 제어하세요.

### 2. `BlueprintImplementableEvent`와 `BlueprintNativeEvent`

C++ 핵심 로직 실행 중 블루프린트에 "연출 훅(Hook)"을 열어줄 때 사용하는 두 가지 핵심 지정자입니다.

```cpp
// Source/MyActionGame/Public/Combat/BaseWeapon.h
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "BaseWeapon.generated.h"

class USkeletalMeshComponent;
class UNiagaraSystem;

UCLASS(Abstract, Blueprintable)
class MYACTIONGAME_API ABaseWeapon : public AActor
{
    GENERATED_BODY()

public:
    ABaseWeapon();

    /** 공격 시퀀스를 시작합니다. (BP에서 호출 가능) */
    UFUNCTION(BlueprintCallable, Category = "Weapon")
    void PerformAttack();

protected:
    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Components")
    TObjectPtr<USkeletalMeshComponent> WeaponMesh;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Weapon|Stats", meta = (ClampMin = "0.0"))
    float BaseDamage = 25.f;

    /**
     * C++ 기본 구현이 없는 순수 블루프린트 이벤트입니다.
     * 무기별 고유 파티클, 사운드, 카메라 셰이크를 BP에서 자유롭게 구현합니다.
     * 주의: .cpp 파일에 OnAttackCosmetics() 본문을 작성하면 링크 에러가 발생합니다!
     */
    UFUNCTION(BlueprintImplementableEvent, Category = "Weapon|Events")
    void OnAttackCosmetics(const FVector& MuzzleLocation);

    /**
     * C++ 기본 동작을 제공하면서도 블루프린트에서 오버라이드할 수 있는 이벤트입니다.
     * C++에서는 반드시 CanAttack_Implementation()을 구현해야 합니다.
     */
    UFUNCTION(BlueprintNativeEvent, BlueprintPure, Category = "Weapon|Events")
    bool CanAttack() const;
    virtual bool CanAttack_Implementation() const;

    /**
     * 데미지 배율을 계산하는 BlueprintNativeEvent 예시
     */
    UFUNCTION(BlueprintNativeEvent, Category = "Weapon|Events")
    float CalculateFinalDamage(float RawDamage, bool bIsCritical);
    virtual float CalculateFinalDamage_Implementation(float RawDamage, bool bIsCritical);
};
```

```cpp
// Source/MyActionGame/Private/Combat/BaseWeapon.cpp
#include "Combat/BaseWeapon.h"
#include "Components/SkeletalMeshComponent.h"

ABaseWeapon::ABaseWeapon()
{
    PrimaryActorTick.bCanEverTick = false;

    WeaponMesh = CreateDefaultSubobject<USkeletalMeshComponent>(TEXT("WeaponMesh"));
    RootComponent = WeaponMesh;
}

void ABaseWeapon::PerformAttack()
{
    // BlueprintNativeEvent를 C++에서 호출할 때는 _Implementation이 아닌 원본 함수명을 호출해야 합니다!
    if (!CanAttack())
    {
        return;
    }

    const bool bIsCritical = FMath::FRand() < 0.2f;
    const float FinalDamage = CalculateFinalDamage(BaseDamage, bIsCritical);

    UE_LOG(LogTemp, Log, TEXT("[%s] Attack executed! FinalDamage: %.1f (Crit: %s)"),
        *GetName(), FinalDamage, bIsCritical ? TEXT("Yes") : TEXT("No"));

    const FVector MuzzleLoc = WeaponMesh->DoesSocketExist(TEXT("Muzzle"))
        ? WeaponMesh->GetSocketLocation(TEXT("Muzzle"))
        : GetActorLocation();

    // 블루프린트가 구현했다면 해당 이벤트 그래프가 실행되고, 구현하지 않았다면 조용히 무시됩니다.
    OnAttackCosmetics(MuzzleLoc);
}

bool ABaseWeapon::CanAttack_Implementation() const
{
    // C++ 기본 조건: 무기가 숨겨져 있지 않고 파괴 대기 상태가 아니어야 함
    return !IsHidden() && IsValid(WeaponMesh);
}

float ABaseWeapon::CalculateFinalDamage_Implementation(float RawDamage, bool bIsCritical)
{
    return bIsCritical ? RawDamage * 1.5f : RawDamage;
}
```

> [!IMPORTANT]
> **치명적 실수 방지: `_Implementation`을 직접 호출하지 마세요**
> C++ 내부에서 `CanAttack_Implementation()`을 직접 호출하면 블루프린트에서 오버라이드한 로직이 완전히 무시됩니다. 반드시 **원본 이름인 `CanAttack()`**으로 호출해야 리플렉션(Thunk)을 거쳐 BP 오버라이드 여부가 올바르게 분기됩니다.

또한 블루프린트 자식 클래스에서 `BlueprintNativeEvent`를 오버라이드할 때, 우클릭 후 **Add Call to Parent Function** 노드를 배치하면 C++의 `_Implementation()` 기본 로직을 먼저 실행한 뒤 추가 로직을 덧붙일 수 있습니다.

---

## 4.3 UPROPERTY 노출 및 메타데이터(meta) 전략

C++ 클래스에 변수를 선언할 때는 에디터 디테일 패널 노출 범위와 블루프린트 그래프 접근 권한을 분리해서 생각해야 합니다.

| 지정자 조합 | 클래스 기본값(BP 에셋) | 레벨 인스턴스(Details) | BP 그래프 접근 | 권장 용도 |
|---|---|---|---|---|
| `EditDefaultsOnly, BlueprintReadOnly` | 수정 가능 | 수정 불가 | 읽기 전용 | 무기 기본 데미지, 이동 속도 등 기획 데이터 |
| `EditInstanceOnly, BlueprintReadWrite` | 수정 불가 | 수정 가능 | 읽기/쓰기 | 레벨에 배치된 문 ID, 스폰 지점별 설정 |
| `EditAnywhere, BlueprintReadWrite` | 수정 가능 | 수정 가능 | 읽기/쓰기 | 기본값과 인스턴스 모두 조정이 필요한 속성 |
| `VisibleAnywhere, BlueprintReadOnly` | 조회만 가능 | 조회만 가능 | 읽기 전용 | 서브오브젝트 컴포넌트 포인터(`TObjectPtr`) |
| `VisibleInstanceOnly, BlueprintReadOnly` | 안 보임 | 조회만 가능 | 읽기 전용 | 런타임 상태 디버깅용 값(현재 체력 등) |

`meta` 지정자를 함께 사용하면 기획자가 실수할 여지를 에디터 단에서 차단할 수 있습니다.

```cpp
// 실무에서 자주 사용하는 meta 지정자 모음
UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Weapon|Stats",
    meta = (ClampMin = "0.0", ClampMax = "1000.0", UIMin = "10.0", UIMax = "200.0"))
float AttackRange = 120.f;

UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Weapon|Stats")
bool bEnableChargeAttack = false;

// bEnableChargeAttack이 true일 때만 디테일 패널에서 편집 활성화
UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Weapon|Stats",
    meta = (EditCondition = "bEnableChargeAttack", EditConditionHides, ClampMin = "0.1"))
float MaxChargeTime = 2.0f;

// private 변수를 블루프린트 그래프에 읽기 전용으로 공개할 때 사용
private:
    UPROPERTY(BlueprintReadOnly, Category = "Weapon|State", meta = (AllowPrivateAccess = "true"))
    int32 ComboCount = 0;
```

---

## 4.4 안전한 블루프린트 클래스 및 에셋 참조

C++에서 특정 블루프린트 클래스(예: `BP_FireSword`)를 스폰하거나 에셋을 로드할 때는 `UClass*` 같은 날것의 포인터 대신 타입 안전성이 보장되는 템플릿을 사용합니다.

### 1. `TSubclassOf<T>` (하드 클래스 참조)

에디터 드롭다운 목록을 `T` 및 `T`의 자식 클래스로 제한합니다. 단, 소유 클래스가 메모리에 로드될 때 **참조된 블루프린트 에셋과 그 하위 의존성(메시, 텍스처 등)이 함께 동기 로드**되므로, 대형 프로젝트에서는 남용 시 로딩 시간이 길어집니다.

### 2. `TSoftClassPtr<T>` / `TSoftObjectPtr<T>` (소프트 참조)

에셋의 **경로(FSoftObjectPath)만 보관**하고 실제 메모리에 올리지 않습니다. 필요할 때 동기(`LoadSynchronous`) 또는 비동기(`FStreamableManager`)로 로드합니다.

```cpp
// Source/MyActionGame/Public/Combat/WeaponSpawner.h
UPROPERTY(EditDefaultsOnly, Category = "Spawner")
TSubclassOf<ABaseWeapon> DefaultWeaponClass;

UPROPERTY(EditDefaultsOnly, Category = "Spawner")
TSoftClassPtr<ABaseWeapon> RareWeaponClass;
```

```cpp
// 비동기 로드 및 스폰 예시 (StreamableManager 활용)
#include "Engine/AssetManager.h"
#include "Engine/StreamableManager.h"

void AWeaponSpawner::SpawnRareWeaponAsync()
{
    if (RareWeaponClass.IsNull())
    {
        return;
    }

    FStreamableManager& Streamable = UAssetManager::GetStreamableManager();
    TWeakObjectPtr<AWeaponSpawner> WeakThis(this);

    Streamable.RequestAsyncLoad(
        RareWeaponClass.ToSoftObjectPath(),
        [WeakThis]()
        {
            if (!WeakThis.IsValid())
            {
                return;
            }

            if (UClass* LoadedClass = WeakThis->RareWeaponClass.Get())
            {
                FActorSpawnParameters Params;
                Params.Owner = WeakThis.Get();
                Params.SpawnCollisionHandlingOverride = ESpawnActorCollisionHandlingMethod::AlwaysSpawn;

                WeakThis->GetWorld()->SpawnActor<ABaseWeapon>(
                    LoadedClass,
                    WeakThis->GetActorLocation(),
                    WeakThis->GetActorRotation(),
                    Params);
            }
        });
}
```

> [!TIP]
> **하드 참조 vs. 소프트 참조 선택 기준**
> - 항상 캐릭터가 들고 시작하는 기본 무기, 필수 HUD 위젯 클래스 → `TSubclassOf<T>`
> - 드랍 아이템 테이블, 보스 스폰 목록, 선택적 코스메틱 스킨 → `TSoftClassPtr<T>` / `TSoftObjectPtr<T>`
> - 에디터 상단 메뉴 **Tools → Size Map**을 열어 블루프린트의 참조 크기가 비대해지지 않았는지 수시로 점검하세요.

---

## 4.5 델리게이트(Delegate)와 블루프린트 이벤트 연동

C++ 클래스가 블루프린트(특히 UI 위젯이나 레벨 BP)에게 상태 변화를 알릴 때는 **Dynamic Multicast Delegate**를 사용합니다. 앞서 `UHealthComponent`에서 선언한 `OnHealthChanged`를 UI나 캐릭터 블루프린트에서 구독하면 C++와 UI 사이의 결합도를 완전히 낮출 수 있습니다.

- `BlueprintAssignable`: 블루프린트가 델리게이트에 이벤트를 바인딩(`Bind Event to OnHealthChanged`)할 수 있게 허용합니다. (가장 많이 사용)
- `BlueprintCallable`: 블루프린트가 델리게이트를 직접 브로드캐스트(`Broadcast`)할 수 있게 허용합니다.

```cpp
// UHealthComponent.cpp
void UHealthComponent::ApplyHealthChange(float Delta, AActor* InstigatorActor)
{
    if (FMath::IsNearlyZero(Delta))
    {
        return;
    }

    const float OldHealth = CurrentHealth;
    CurrentHealth = FMath::Clamp(CurrentHealth + Delta, 0.f, MaxHealth);
    const float ActualDelta = CurrentHealth - OldHealth;

    if (!FMath::IsNearlyZero(ActualDelta))
    {
        // C++ 및 블루프린트 구독자 전원에게 알림 전파
        OnHealthChanged.Broadcast(this, CurrentHealth, ActualDelta, InstigatorActor);
    }
}
```

C++에서 Dynamic Delegate에 함수를 바인딩할 때는 대상 함수에 **반드시 `UFUNCTION()` 매크로**가 붙어 있어야 하며, `AddDynamic` 매크로를 사용합니다.

```cpp
// 캐릭터 BeginPlay() 내부
if (IsValid(HealthComp))
{
    HealthComp->OnHealthChanged.AddDynamic(this, &AMyCharacter::HandleHealthChanged);
}
```

---

## 4.6 자주 하는 실수와 모범 사례

1. **블루프린트 `Tick` 남용 금지**: 프레임마다 실행되는 복잡한 수학 계산, 주변 액터 탐색, 상태 머신은 C++로 내리고, 블루프린트는 이벤트 구동(Event-Driven) 방식으로 작성하세요.
2. **생성자에서의 `ConstructorHelpers` 사용 최소화**: `FObjectFinder`나 `FClassFinder`로 `/Game/...` 경로를 C++ 생성자에 하드코딩하면 아티스트가 에셋 폴더를 옮기는 순간 패키징 빌드가 깨집니다. 대신 `UPROPERTY(EditDefaultsOnly)`로 선언하고 블루프린트 디폴트에서 할당하세요.
3. **리네임과 구조 변경 시 `CoreRedirects`**: C++ 클래스명이나 `UPROPERTY` 변수명을 변경하면 기존 블루프린트에서 값이 초기화됩니다. `Config/DefaultEngine.ini`에 `[CoreRedirects]` 항목을 추가해 안전하게 마이그레이션하세요.
4. **블루프린트 함수 라이브러리(`UBlueprintFunctionLibrary`) 활용**: 프로젝트 전역에서 자주 쓰이는 유틸리티(예: 두 액터의 전방 각도 계산, 포맷팅 등)는 `UBlueprintFunctionLibrary`를 상속한 정적 함수로 모아두면 어떤 블루프린트에서든 즉시 호출할 수 있습니다.

---

## 요약

- UE5 실무 개발은 **C++(성능, 핵심 시스템, 네트워크)**와 **블루프린트(에셋 바인딩, 연출, 튜닝)**의 단방향 하이브리드 설계가 표준입니다.
- `BlueprintCallable`은 부수 효과가 있는 함수에, `BlueprintPure`는 가벼운 조회 함수에만 제한적으로 사용합니다.
- C++에서 블루프린트 훅을 열 때는 `BlueprintImplementableEvent`(BP 전용 구현)와 `BlueprintNativeEvent`(C++ 기본 구현 + BP 선택적 오버라이드)를 구분해 사용하며, C++ 내부에서는 `_Implementation`이 아닌 원본 이름으로 호출합니다.
- 에셋 참조 시에는 `TSubclassOf<T>`와 비동기 로딩이 가능한 `TSoftClassPtr<T>`를 적절히 구분해 로딩 병목을 예방합니다.
- `DECLARE_DYNAMIC_MULTICAST_DELEGATE`와 `BlueprintAssignable`을 사용하면 C++ 시스템과 UI/연출 블루프린트를 느슨하게 연결할 수 있습니다.

---

## 연습문제

1. `UHealthComponent`에 사망 시 한 번만 호출되는 `OnDeath` 다이내믹 멀티캐스트 델리게이트를 추가하고, `BP_HeroCharacter`에서 사망 시 래그돌(Ragdoll) 활성화와 게임오버 로그를 출력해 보세요.
2. `ABaseWeapon`을 상속받은 `BP_FireSword`와 `BP_IceSword`를 생성한 뒤, `CalculateFinalDamage`를 오버라이드하여 `BP_FireSword`는 치명타 시 부모 반환값에 `+10.0`의 추가 화염 데미지를 더하도록 구현해 보세요.
3. `UBlueprintFunctionLibrary`를 상속한 `UCombatMathLibrary`를 작성하고, 두 액터의 위치와 공격자의 Forward Vector를 받아 타깃이 전방 부채꼴(`HalfAngleDeg`) 안에 있는지 판별하는 `IsTargetInCone` 정적 함수를 블루프린트에 노출해 보세요.
4. `TSoftObjectPtr<UNiagaraSystem>`을 사용해 무기 스폰 시점이 아닌 **첫 공격 시점**에 나이아가라 이펙트를 비동기 로드하는 로직을 `ABaseWeapon`에 추가하고, `Tools → Size Map`으로 메모리 참조 변화를 비교해 보세요.

---

[◀ 이전: 3장. C++ 리플렉션 시스템과 GC](ch03-Cpp리플렉션시스템과GC.md) | [📖 목차](00-목차.md) | [다음: 5장. Enhanced Input과 캐릭터 이동 ▶](ch05-EnhancedInput과캐릭터이동.md)
