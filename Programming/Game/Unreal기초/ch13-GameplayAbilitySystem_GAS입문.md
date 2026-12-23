# 13장. Gameplay Ability System(GAS) 입문

[◀ 이전: 12장. AI: Behavior Tree와 EQS, StateTree](ch12-AI_BehaviorTree와EQS_StateTree.md) | [📖 목차](00-목차.md) | [다음: 14장. 데이터 에셋, SaveGame과 서브시스템 ▶](ch14-데이터에셋_SaveGame과서브시스템.md)

---

액션 RPG, MOBA, 히어로 슈터처럼 스킬·버프·디버프·쿨다운·스태미나·속성(체력, 공격력, 방어력)이 서로 얽히는 게임에서 단순한 `float Health`와 `if/else` 분기문으로 코드를 작성하면 금세 유지보수가 불가능해집니다. Unreal Engine 5의 **Gameplay Ability System(GAS)**은 이러한 복잡한 게임플레이 규칙을 **데이터 주도적**이고 **네트워크 리플리케이션/예측을 기본 내장**한 형태로 구현할 수 있게 해 주는 공식 프레임워크입니다.

이 장에서는 GAS의 핵심 구성요소인 `UAbilitySystemComponent`, `UAttributeSet`, `UGameplayAbility`, `UGameplayEffect`, `FGameplayTag`, `GameplayCue`를 C++ 기준으로 체계적으로 구축하는 방법을 학습합니다.

---

## 13.1 GAS 플러그인 활성화와 핵심 아키텍처

먼저 에디터에서 **Gameplay Abilities** 플러그인을 활성화하고, `.Build.cs` 파일에 필수 모듈을 추가합니다.

```csharp
// MyGame.Build.cs
PublicDependencyModuleNames.AddRange(new string[]
{
    "Core",
    "CoreUObject",
    "Engine",
    "GameplayAbilities",
    "GameplayTags",
    "GameplayTasks"
});
```

GAS의 6대 핵심 요소는 다음과 같이 맞물려 동작합니다.

```mermaid
flowchart TB
    ASC["UAbilitySystemComponent (ASC)\n(모든 어빌리티/어트리뷰트/태그의 허브)"]
    GA["UGameplayAbility\n(스킬 실행 로직·비용·쿨다운)"]
    GE["UGameplayEffect\n(수치 변경·버프·디버프 데이터)"]
    AS["UAttributeSet\n(Health, Stamina, AttackPower 등)"]
    GT["GameplayTags\n(계층적 상태·조건 태그)"]
    GC["GameplayCue\n(VFX/SFX 피드백 실행)"]

    ASC --> GA
    ASC --> AS
    ASC --> GT
    GA -->|"적용"| GE
    GE -->|"변경"| AS
    GE -->|"부여/제거"| GT
    GE -->|"트리거"| GC
```

### OwnerActor vs AvatarActor

GAS를 처음 배울 때 가장 헷갈리는 개념이 `InitAbilityActorInfo(OwnerActor, AvatarActor)`입니다.
- **OwnerActor**: `UAbilitySystemComponent`를 논리적으로 소유하는 액터입니다. AI 캐릭터처럼 리스폰이 필요 없으면 `Character` 자신이 Owner이자 Avatar가 됩니다.
- **AvatarActor**: 월드에서 실제로 움직이고 애니메이션을 재생하는 물리적 표현체(보통 `ACharacter`)입니다. 플레이어 캐릭터가 죽고 리스폰되어도 버프·레벨·쿨다운을 유지해야 한다면 **PlayerState를 OwnerActor**, **Character를 AvatarActor**로 둡니다.

---

## 13.2 UAttributeSet 설계와 Attribute 변경 감지

`UAttributeSet`은 캐릭터의 수치 데이터(Attribute)를 담는 컨테이너입니다. 모든 속성은 `FGameplayAttributeData` 구조체로 선언하며, **`BaseValue`(영구 기본값)**와 **`CurrentValue`(임시 버프/디버프가 반영된 현재값)**를 구분해 관리합니다.

```cpp
// CombatAttributeSet.h
#pragma once

#include "CoreMinimal.h"
#include "AttributeSet.h"
#include "AbilitySystemComponent.h"
#include "CombatAttributeSet.generated.h"

// 보일러플레이트 게터/세터/이닛터 매크로
#define ATTRIBUTE_ACCESSORS(ClassName, PropertyName) \
    GAMEPLAYATTRIBUTE_PROPERTY_GETTER(ClassName, PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_GETTER(PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_SETTER(PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_INITTER(PropertyName)

UCLASS()
class MYGAME_API UCombatAttributeSet : public UAttributeSet
{
    GENERATED_BODY()

public:
    UCombatAttributeSet();

    virtual void PreAttributeChange(const FGameplayAttribute& Attribute, float& NewValue) override;
    virtual void PostGameplayEffectExecute(const FGameplayEffectModCallbackData& Data) override;
    virtual void GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const override;

public:
    UPROPERTY(BlueprintReadOnly, Category = "Attributes", ReplicatedUsing = OnRep_Health)
    FGameplayAttributeData Health;
    ATTRIBUTE_ACCESSORS(UCombatAttributeSet, Health)

    UPROPERTY(BlueprintReadOnly, Category = "Attributes", ReplicatedUsing = OnRep_MaxHealth)
    FGameplayAttributeData MaxHealth;
    ATTRIBUTE_ACCESSORS(UCombatAttributeSet, MaxHealth)

    UPROPERTY(BlueprintReadOnly, Category = "Attributes", ReplicatedUsing = OnRep_Stamina)
    FGameplayAttributeData Stamina;
    ATTRIBUTE_ACCESSORS(UCombatAttributeSet, Stamina)

    UPROPERTY(BlueprintReadOnly, Category = "Attributes", ReplicatedUsing = OnRep_MaxStamina)
    FGameplayAttributeData MaxStamina;
    ATTRIBUTE_ACCESSORS(UCombatAttributeSet, MaxStamina)

    // 메타 어트리뷰트: 데미지를 서버에서 최종 계산하기 위한 임시 저장소(리플리케이트하지 않음)
    UPROPERTY(BlueprintReadOnly, Category = "Attributes|Meta")
    FGameplayAttributeData IncomingDamage;
    ATTRIBUTE_ACCESSORS(UCombatAttributeSet, IncomingDamage)

protected:
    UFUNCTION()
    void OnRep_Health(const FGameplayAttributeData& OldHealth);

    UFUNCTION()
    void OnRep_MaxHealth(const FGameplayAttributeData& OldMaxHealth);

    UFUNCTION()
    void OnRep_Stamina(const FGameplayAttributeData& OldStamina);

    UFUNCTION()
    void OnRep_MaxStamina(const FGameplayAttributeData& OldMaxStamina);
};
```

```cpp
// CombatAttributeSet.cpp
#include "CombatAttributeSet.h"
#include "GameplayEffectExtension.h"
#include "Net/UnrealNetwork.h"

UCombatAttributeSet::UCombatAttributeSet()
{
    InitHealth(100.0f);
    InitMaxHealth(100.0f);
    InitStamina(100.0f);
    InitMaxStamina(100.0f);
    InitIncomingDamage(0.0f);
}

void UCombatAttributeSet::PreAttributeChange(const FGameplayAttribute& Attribute, float& NewValue)
{
    Super::PreAttributeChange(Attribute, NewValue);

    if (Attribute == GetHealthAttribute())
    {
        NewValue = FMath::Clamp(NewValue, 0.0f, GetMaxHealth());
    }
    else if (Attribute == GetStaminaAttribute())
    {
        NewValue = FMath::Clamp(NewValue, 0.0f, GetMaxStamina());
    }
}

void UCombatAttributeSet::PostGameplayEffectExecute(const FGameplayEffectModCallbackData& Data)
{
    Super::PostGameplayEffectExecute(Data);

    if (Data.EvaluatedData.Attribute == GetIncomingDamageAttribute())
    {
        const float LocalDamage = GetIncomingDamage();
        SetIncomingDamage(0.0f);

        if (LocalDamage > 0.0f)
        {
            const float NewHealth = FMath::Clamp(GetHealth() - LocalDamage, 0.0f, GetMaxHealth());
            SetHealth(NewHealth);

            if (NewHealth <= 0.0f)
            {
                UE_LOG(LogTemp, Log, TEXT("[GAS] %s Defeated!"),
                    *GetNameSafe(Data.Target.GetAvatarActor()));
            }
        }
    }
    else if (Data.EvaluatedData.Attribute == GetHealthAttribute())
    {
        SetHealth(FMath::Clamp(GetHealth(), 0.0f, GetMaxHealth()));
    }
}

void UCombatAttributeSet::GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const
{
    Super::GetLifetimeReplicatedProps(OutLifetimeProps);

    DOREPLIFETIME_CONDITION_NOTIFY(UCombatAttributeSet, Health, COND_None, REPNOTIFY_Always);
    DOREPLIFETIME_CONDITION_NOTIFY(UCombatAttributeSet, MaxHealth, COND_None, REPNOTIFY_Always);
    DOREPLIFETIME_CONDITION_NOTIFY(UCombatAttributeSet, Stamina, COND_None, REPNOTIFY_Always);
    DOREPLIFETIME_CONDITION_NOTIFY(UCombatAttributeSet, MaxStamina, COND_None, REPNOTIFY_Always);
}

void UCombatAttributeSet::OnRep_Health(const FGameplayAttributeData& OldHealth)
{
    GAMEPLAYATTRIBUTE_REPNOTIFY(UCombatAttributeSet, Health, OldHealth);
}

void UCombatAttributeSet::OnRep_MaxHealth(const FGameplayAttributeData& OldMaxHealth)
{
    GAMEPLAYATTRIBUTE_REPNOTIFY(UCombatAttributeSet, MaxHealth, OldMaxHealth);
}

void UCombatAttributeSet::OnRep_Stamina(const FGameplayAttributeData& OldStamina)
{
    GAMEPLAYATTRIBUTE_REPNOTIFY(UCombatAttributeSet, Stamina, OldStamina);
}

void UCombatAttributeSet::OnRep_MaxStamina(const FGameplayAttributeData& OldMaxStamina)
{
    GAMEPLAYATTRIBUTE_REPNOTIFY(UCombatAttributeSet, MaxStamina, OldMaxStamina);
}
```

> **중요**: `PreAttributeChange`는 값의 변경 *직전*에 호출되어 클램핑에 유용하지만, 실제 `BaseValue`가 확정된 뒤 후처리(사망 판정, 피격 반응, 메타 어트리뷰트 소비)는 반드시 **`PostGameplayEffectExecute`**에서 수행해야 합니다.

---

## 13.3 캐릭터에 ASC 장착하기 (`IAbilitySystemInterface`)

GAS가 적용되는 캐릭터는 `IAbilitySystemInterface`를 구현해야 엔진과 타 시스템이 `UAbilitySystemBlueprintLibrary::GetAbilitySystemComponent(Actor)`로 ASC를 안전하게 찾을 수 있습니다.

```cpp
// GASCharacterBase.h
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Character.h"
#include "AbilitySystemInterface.h"
#include "GASCharacterBase.generated.h"

class UAbilitySystemComponent;
class UCombatAttributeSet;
class UGameplayAbility;

UCLASS()
class MYGAME_API AGASCharacterBase : public ACharacter, public IAbilitySystemInterface
{
    GENERATED_BODY()

public:
    AGASCharacterBase();

    virtual UAbilitySystemComponent* GetAbilitySystemComponent() const override;

protected:
    virtual void PossessedBy(AController* NewController) override;
    virtual void OnRep_PlayerState() override;

    void InitializeDefaultAbilities();

    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "GAS")
    TObjectPtr<UAbilitySystemComponent> AbilitySystemComp;

    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "GAS")
    TObjectPtr<UCombatAttributeSet> AttributeSet;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "GAS")
    TArray<TSubclassOf<UGameplayAbility>> StartupAbilities;
};
```

```cpp
// GASCharacterBase.cpp
#include "GASCharacterBase.h"
#include "AbilitySystemComponent.h"
#include "CombatAttributeSet.h"

AGASCharacterBase::AGASCharacterBase()
{
    AbilitySystemComp = CreateDefaultSubobject<UAbilitySystemComponent>(TEXT("AbilitySystemComp"));
    AbilitySystemComp->SetIsReplicated(true);
    // 플레이어 캐릭터: Mixed, AI 캐릭터: Minimal (대역폭 최적화)
    AbilitySystemComp->SetReplicationMode(EGameplayEffectReplicationMode::Minimal);

    AttributeSet = CreateDefaultSubobject<UCombatAttributeSet>(TEXT("AttributeSet"));
}

UAbilitySystemComponent* AGASCharacterBase::GetAbilitySystemComponent() const
{
    return AbilitySystemComp;
}

void AGASCharacterBase::PossessedBy(AController* NewController)
{
    Super::PossessedBy(NewController);

    if (AbilitySystemComp)
    {
        AbilitySystemComp->InitAbilityActorInfo(this, this);
        if (HasAuthority())
        {
            InitializeDefaultAbilities();
        }
    }
}

void AGASCharacterBase::OnRep_PlayerState()
{
    Super::OnRep_PlayerState();

    if (AbilitySystemComp)
    {
        AbilitySystemComp->InitAbilityActorInfo(this, this);
    }
}

void AGASCharacterBase::InitializeDefaultAbilities()
{
    if (!AbilitySystemComp)
    {
        return;
    }

    for (const TSubclassOf<UGameplayAbility>& AbilityClass : StartupAbilities)
    {
        if (AbilityClass)
        {
            FGameplayAbilitySpec Spec(AbilityClass, 1, INDEX_NONE, this);
            AbilitySystemComp->GiveAbility(Spec);
        }
    }
}
```

| Replication Mode | 대상 권장 | 설명 |
| :--- | :--- | :--- |
| **Full** | 싱글플레이어 | 모든 GE를 모든 클라이언트에 복제(대역폭 큼). |
| **Mixed** | 플레이어 조작 캐릭터 | Owner에게는 GE 전체 정보, 다른 클라에는 Cue/Tag만 복제. |
| **Minimal** | AI 몬스터 | GE는 서버에만 존재하고 다른 클라에는 Cue/Tag만 복제(최적). |

---

## 13.4 GameplayTag와 Native GameplayTags (UE 5.4+)

GAS에서 `FGameplayTag`는 `State.Dead`, `Ability.Attack.Melee`, `Cooldown.Dash`, `Event.HitReact` 같은 계층적 식별자로 사용됩니다. 오타와 하드코딩을 막기 위해 UE 5.4+에서는 **`UE_DEFINE_GAMEPLAY_TAG`** 매크로로 C++ 네이티브 태그를 선언하는 것이 표준입니다.

```cpp
// MyGameTags.h
#pragma once

#include "NativeGameplayTags.h"

namespace MyGameTags
{
    UE_DECLARE_GAMEPLAY_TAG_EXTERN(Ability_Action_Dash);
    UE_DECLARE_GAMEPLAY_TAG_EXTERN(Cooldown_Action_Dash);
    UE_DECLARE_GAMEPLAY_TAG_EXTERN(State_Movement_Dashing);
    UE_DECLARE_GAMEPLAY_TAG_EXTERN(Data_Damage);
}
```

```cpp
// MyGameTags.cpp
#include "MyGameTags.h"

namespace MyGameTags
{
    UE_DEFINE_GAMEPLAY_TAG(Ability_Action_Dash, "Ability.Action.Dash");
    UE_DEFINE_GAMEPLAY_TAG(Cooldown_Action_Dash, "Cooldown.Action.Dash");
    UE_DEFINE_GAMEPLAY_TAG(State_Movement_Dashing, "State.Movement.Dashing");
    UE_DEFINE_GAMEPLAY_TAG(Data_Damage, "Data.Damage");
}
```

---

## 13.5 UGameplayAbility 구현과 GameplayEffect 적용

`UGameplayAbility`는 스킬의 실행 조건(Cost, Cooldown, Blocking Tags)과 실제 동작을 캡슐화합니다. 아래는 스태미나를 소모해 전방으로 대시하고, `EndAbility`를 통해 깔끔하게 종료하는 C++ 어빌리티 예시입니다.

```cpp
// GA_Dash.h
#pragma once

#include "CoreMinimal.h"
#include "Abilities/GameplayAbility.h"
#include "GA_Dash.generated.h"

UCLASS()
class MYGAME_API UGA_Dash : public UGameplayAbility
{
    GENERATED_BODY()

public:
    UGA_Dash();

protected:
    virtual void ActivateAbility(
        const FGameplayAbilitySpecHandle Handle,
        const FGameplayAbilityActorInfo* ActorInfo,
        const FGameplayAbilityActivationInfo ActivationInfo,
        const FGameplayEventData* TriggerEventData) override;

    virtual void EndAbility(
        const FGameplayAbilitySpecHandle Handle,
        const FGameplayAbilityActorInfo* ActorInfo,
        const FGameplayAbilityActivationInfo ActivationInfo,
        bool bReplicateEndAbility,
        bool bWasCancelled) override;

    UPROPERTY(EditDefaultsOnly, Category = "Dash")
    float DashStrength = 1200.0f;

    UPROPERTY(EditDefaultsOnly, Category = "Dash")
    float DashDuration = 0.2f;

private:
    FTimerHandle DashTimerHandle;
};
```

```cpp
// GA_Dash.cpp
#include "GA_Dash.h"
#include "MyGameTags.h"
#include "GameFramework/Character.h"
#include "AbilitySystemComponent.h"

UGA_Dash::UGA_Dash()
{
    InstancingPolicy = EGameplayAbilityInstancingPolicy::InstancedPerActor;
    NetExecutionPolicy = EGameplayAbilityNetExecutionPolicy::LocalPredicted;

    AbilityTags.AddTag(MyGameTags::Ability_Action_Dash);
    ActivationOwnedTags.AddTag(MyGameTags::State_Movement_Dashing);
    ActivationBlockedTags.AddTag(MyGameTags::State_Movement_Dashing);
}

void UGA_Dash::ActivateAbility(
    const FGameplayAbilitySpecHandle Handle,
    const FGameplayAbilityActorInfo* ActorInfo,
    const FGameplayAbilityActivationInfo ActivationInfo,
    const FGameplayEventData* TriggerEventData)
{
    // 코스트(Stamina)와 쿨다운 GE를 검사하고 동시에 커밋
    if (!CommitAbility(Handle, ActorInfo, ActivationInfo))
    {
        EndAbility(Handle, ActorInfo, ActivationInfo, true, true);
        return;
    }

    ACharacter* Character = Cast<ACharacter>(ActorInfo->AvatarActor.Get());
    if (!Character)
    {
        EndAbility(Handle, ActorInfo, ActivationInfo, true, true);
        return;
    }

    const FVector DashDir = Character->GetLastMovementInputVector().IsNearlyZero()
        ? Character->GetActorForwardVector()
        : Character->GetLastMovementInputVector().GetSafeNormal();

    Character->LaunchCharacter(DashDir * DashStrength, true, false);

    // 대시 종료 후 어빌리티 정리
    FTimerDelegate EndDelegate;
    EndDelegate.BindWeakLambda(this, [this, Handle, ActorInfo, ActivationInfo]()
    {
        EndAbility(Handle, ActorInfo, ActivationInfo, true, false);
    });
    Character->GetWorldTimerManager().SetTimer(DashTimerHandle, EndDelegate, DashDuration, false);
}

void UGA_Dash::EndAbility(
    const FGameplayAbilitySpecHandle Handle,
    const FGameplayAbilityActorInfo* ActorInfo,
    const FGameplayAbilityActivationInfo ActivationInfo,
    bool bReplicateEndAbility,
    bool bWasCancelled)
{
    if (ActorInfo && ActorInfo->AvatarActor.IsValid())
    {
        ActorInfo->AvatarActor->GetWorldTimerManager().ClearTimer(DashTimerHandle);
    }

    Super::EndAbility(Handle, ActorInfo, ActivationInfo, bReplicateEndAbility, bWasCancelled);
}
```

### SetByCaller로 동적 데미지 GameplayEffect 적용하기

`UGameplayEffect` 에셋을 에디터에서 만들고 Modifier의 Magnitude Calculation Type을 **`Set by Caller`**(`Data.Damage` 태그)로 설정하면, C++에서 공격 스킬마다 다른 데미지를 깔끔하게 전달할 수 있습니다.

```cpp
void ApplyDamageWithGAS(
    UAbilitySystemComponent* SourceASC,
    UAbilitySystemComponent* TargetASC,
    TSubclassOf<UGameplayEffect> DamageEffectClass,
    float DamageAmount)
{
    if (!SourceASC || !TargetASC || !DamageEffectClass)
    {
        return;
    }

    FGameplayEffectContextHandle ContextHandle = SourceASC->MakeEffectContext();
    ContextHandle.AddSourceObject(SourceASC->GetAvatarActor());

    FGameplayEffectSpecHandle SpecHandle = SourceASC->MakeOutgoingSpec(DamageEffectClass, 1.0f, ContextHandle);
    if (SpecHandle.IsValid())
    {
        SpecHandle.Data->SetSetByCallerMagnitude(MyGameTags::Data_Damage, DamageAmount);
        SourceASC->ApplyGameplayEffectSpecToTarget(*SpecHandle.Data.Get(), TargetASC);
    }
}
```

---

## 13.6 GameplayCue와 디버깅

**GameplayCue**는 게임플레이 로직(서버 권한)과 시각·청각 피드백(클라이언트 표현)을 분리하는 메커니즘입니다.
- **GameplayCueNotify_Burst**: 단발성 피격 스파크, 폭발, 사운드에 사용합니다.
- **GameplayCueNotify_Actor**: 독 장판, 보호막 오라, 화상 파티클처럼 지속 시간이 있는 연출에 사용합니다.
- 모든 GameplayCue 태그는 반드시 `GameplayCue.` 접두사로 시작해야 합니다(예: `GameplayCue.Combat.HitImpact`).

**디버깅 콘솔 명령어**: PIE 실행 중 `~` 키를 눌러 아래 명령어를 입력하면 GAS 내부 상태를 실시간으로 볼 수 있습니다.
- `showdebug abilitysystem`: 현재 캐릭터의 Attribute, 활성 GameplayTag, 실행 중인 GE 및 Ability를 화면에 표시합니다.
- `AbilitySystem.DebugAbilityTags`: 태그 부여/제거 내역을 로그로 추적합니다.

---

## 요약

- **GAS**는 `UAbilitySystemComponent`를 허브로 삼아 `UAttributeSet`(수치), `UGameplayAbility`(행동), `UGameplayEffect`(수치 변경·버프), `FGameplayTag`(상태), `GameplayCue`(연출)를 분리·통합합니다.
- 데미지는 `IncomingDamage` 같은 **메타 어트리뷰트**로 전달해 `PostGameplayEffectExecute`에서 최종 `Health`를 클램핑하고 사망 처리를 수행하는 것이 정석입니다.
- UE 5.4+에서는 `UE_DECLARE_GAMEPLAY_TAG_EXTERN` / `UE_DEFINE_GAMEPLAY_TAG`로 하드코딩 없는 안전한 네이티브 태그를 관리합니다.
- `CommitAbility`로 코스트와 쿨다운을 일괄 처리하고, 모든 실행 경로에서 `EndAbility` 호출을 보장해야 합니다.

---

## 연습문제

1. **스태미나 코스트와 쿨다운 연결**: `UGA_Dash`에 적용할 `GE_DashCost`(Instant, `Stamina -25`)와 `GE_DashCooldown`(Has Duration 1.5s, `Cooldown.Action.Dash` 태그 부여) 에셋을 설계하고 `CommitAbility`가 실패할 때 대시가 차단되는지 확인해 보세요.
2. **UI 체력바 바인딩**: `AbilitySystemComp->GetGameplayAttributeValueChangeDelegate(AttributeSet->GetHealthAttribute())`에 델리게이트를 바인딩해, 체력이 변할 때마다 UMG 위젯의 진행률을 갱신하는 구조를 구현해 보세요.
3. **GameplayEffect Execution Calculation**: 단순 `SetByCaller` 대신 `UGameplayEffectExecutionCalculation`을 상속받아 `최종 데미지 = 공격력 - (방어력 * 0.5)` 공식을 계산해 `IncomingDamage`에 출력하는 클래스를 작성해 보세요.
4. **ShowDebug 실습**: PIE에서 `showdebug abilitysystem`을 켠 상태에서 `UGA_Dash`를 연속 입력하며 `State.Movement.Dashing`과 `Cooldown.Action.Dash` 태그의 생애주기를 관찰해 보세요.

---

[◀ 이전: 12장. AI: Behavior Tree와 EQS, StateTree](ch12-AI_BehaviorTree와EQS_StateTree.md) | [📖 목차](00-목차.md) | [다음: 14장. 데이터 에셋, SaveGame과 서브시스템 ▶](ch14-데이터에셋_SaveGame과서브시스템.md)
