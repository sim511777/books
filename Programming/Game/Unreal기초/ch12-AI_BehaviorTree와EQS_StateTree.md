# 12장. AI: Behavior Tree와 EQS, StateTree

[◀ 이전: 11장. Niagara 이펙트와 MetaSound 오디오](ch11-Niagara이펙트와MetaSound오디오.md) | [📖 목차](00-목차.md) | [다음: 13장. Gameplay Ability System(GAS) 입문 ▶](ch13-GameplayAbilitySystem_GAS입문.md)

---

고사양 3D 액션·어드벤처 게임에서 적 캐릭터나 동료 NPC의 지능적인 행동은 플레이어의 몰입감을 결정짓는 핵심 요소입니다. Unreal Engine 5(UE 5.4+ 기준)는 오랫동안 검증된 **Behavior Tree(BT)**와 **Environment Query System(EQS)**, 그리고 UE 5에서 본격적으로 자리 잡은 차세대 상태 머신 프레임워크 **StateTree**를 모두 제공합니다.

이 장에서는 `AAIController`와 `UAIPerceptionComponent`로 감각을 연결하고, Blackboard/Behavior Tree를 C++로 확장하며, EQS로 전술적 위치를 질의하는 방법과 StateTree를 활용해 경량·모듈형 AI를 구성하는 실무 패턴을 단계별로 살펴봅니다.

---

## 12.1 UE 5 AI 아키텍처 개요

UE 5의 AI 스택은 **인지(Perception) → 의사결정(Decision Making) → 공간 질의(Spatial Query) → 이동/행동 실행(Execution)**의 4계층으로 구성됩니다.

```mermaid
flowchart LR
    P["UAIPerceptionComponent\n(시각·청각·피격)"] --> C["AAIController\n(두뇌/빙의)"]
    C --> D["의사결정 계층\n(Behavior Tree / StateTree)"]
    D --> Q["EQS\n(엄폐·측면·거리 질의)"]
    Q --> D
    D --> E["행동 실행\n(MoveTo / 공격 / 애니메이션)"]
    E --> Pawn["ACharacter / APawn\n(NavMesh 기반 이동)"]
```

- **모듈 의존성 (`Build.cs`)**: AI와 Behavior Tree, EQS, StateTree를 C++에서 사용하려면 프로젝트의 `.Build.cs` 파일에 필요한 모듈을 추가해야 합니다.

```csharp
// MyGame.Build.cs
PublicDependencyModuleNames.AddRange(new string[]
{
    "Core",
    "CoreUObject",
    "Engine",
    "AIModule",          // AAIController, UAIPerceptionComponent, BehaviorTree, EQS
    "GameplayTasks",     // BehaviorTree Task 및 비동기 태스크 실행 기반
    "NavigationSystem",  // UNavigationSystemV1, NavMesh 경로 탐색
    "StateTreeModule",   // StateTree 핵심 런타임
    "GameplayStateTreeModule" // AAIController용 UStateTreeAIComponent 연동
});
```

> **참고**: `StateTreeModule`과 `GameplayStateTreeModule`을 사용하려면 에디터의 **Plugins** 메뉴에서 `StateTree` 및 `Gameplay StateTree` 플러그인이 활성화되어 있어야 합니다.

---

## 12.2 AAIController와 AI Perception 설정

### AIController의 생명주기

플레이어가 `APlayerController`를 통해 캐릭터에 빙의(Possess)하듯, AI 캐릭터는 `AAIController`를 통해 빙의합니다.

- `OnPossess(APawn* InPawn)`: 컨트롤러가 폰을 소유하는 순간 호출됩니다. Blackboard 초기화, Behavior Tree 실행, Perception 델리게이트 바인딩을 수행하기에 가장 적합한 위치입니다.
- `OnUnPossess()`: 폰 소유권이 해제될 때 호출됩니다. 실행 중인 타이머나 비동기 요청을 정리합니다.

### 시야(Sight)와 청각(Hearing) 인지 구현

UE 5는 `UAIPerceptionComponent`를 통해 여러 감각(Sight, Hearing, Damage, Touch, Prediction 등)을 통합 관리합니다. 아래는 C++에서 시각·청각 인지를 구성하고, 감지된 타깃을 Blackboard 키에 반영하는 실전 `AAIController` 예시입니다.

```cpp
// EnemyAIController.h
#pragma once

#include "CoreMinimal.h"
#include "AIController.h"
#include "Perception/AIPerceptionTypes.h"
#include "EnemyAIController.generated.h"

class UAIPerceptionComponent;
class UAISenseConfig_Sight;
class UAISenseConfig_Hearing;
class UBehaviorTree;

UCLASS()
class MYGAME_API AEnemyAIController : public AAIController
{
    GENERATED_BODY()

public:
    AEnemyAIController();

    // Blackboard 키 이름을 상수로 관리해 오타 방지
    static const FName KeyTargetActor;
    static const FName KeyLastKnownLocation;
    static const FName KeyAlertLevel;

protected:
    virtual void OnPossess(APawn* InPawn) override;
    virtual void OnUnPossess() override;

    UFUNCTION()
    void HandleTargetPerceptionUpdated(AActor* Actor, FAIStimulus Stimulus);

protected:
    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "AI|Perception")
    TObjectPtr<UAIPerceptionComponent> AIPerceptionComp;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "AI|Behavior")
    TObjectPtr<UBehaviorTree> DefaultBehaviorTree;

private:
    UPROPERTY()
    TObjectPtr<UAISenseConfig_Sight> SightConfig;

    UPROPERTY()
    TObjectPtr<UAISenseConfig_Hearing> HearingConfig;
};
```

```cpp
// EnemyAIController.cpp
#include "EnemyAIController.h"
#include "BehaviorTree/BehaviorTree.h"
#include "BehaviorTree/BlackboardComponent.h"
#include "Perception/AIPerceptionComponent.h"
#include "Perception/AISenseConfig_Sight.h"
#include "Perception/AISenseConfig_Hearing.h"
#include "GameFramework/Character.h"

const FName AEnemyAIController::KeyTargetActor(TEXT("TargetActor"));
const FName AEnemyAIController::KeyLastKnownLocation(TEXT("LastKnownLocation"));
const FName AEnemyAIController::KeyAlertLevel(TEXT("AlertLevel"));

AEnemyAIController::AEnemyAIController()
{
    AIPerceptionComp = CreateDefaultSubobject<UAIPerceptionComponent>(TEXT("AIPerceptionComp"));
    SetPerceptionComponent(*AIPerceptionComp);

    SightConfig = CreateDefaultSubobject<UAISenseConfig_Sight>(TEXT("SightConfig"));
    SightConfig->SightRadius = 1500.0f;
    SightConfig->LoseSightRadius = 1800.0f;
    SightConfig->PeripheralVisionAngleDegrees = 65.0f;
    SightConfig->SetMaxAge(5.0f);
    SightConfig->DetectionByAffiliation.bDetectEnemies = true;
    SightConfig->DetectionByAffiliation.bDetectNeutrals = true;
    SightConfig->DetectionByAffiliation.bDetectFriendlies = false;

    HearingConfig = CreateDefaultSubobject<UAISenseConfig_Hearing>(TEXT("HearingConfig"));
    HearingConfig->HearingRange = 1200.0f;
    HearingConfig->SetMaxAge(4.0f);
    HearingConfig->DetectionByAffiliation.bDetectEnemies = true;
    HearingConfig->DetectionByAffiliation.bDetectNeutrals = true;

    AIPerceptionComp->ConfigureSense(*SightConfig);
    AIPerceptionComp->ConfigureSense(*HearingConfig);
    AIPerceptionComp->SetDominantSense(SightConfig->GetSenseImplementation());
}

void AEnemyAIController::OnPossess(APawn* InPawn)
{
    Super::OnPossess(InPawn);

    if (AIPerceptionComp)
    {
        AIPerceptionComp->OnTargetPerceptionUpdated.AddDynamic(
            this, &AEnemyAIController::HandleTargetPerceptionUpdated);
    }

    if (DefaultBehaviorTree)
    {
        UBlackboardComponent* BBComp = nullptr;
        if (UseBlackboard(DefaultBehaviorTree->BlackboardAsset, BBComp))
        {
            RunBehaviorTree(DefaultBehaviorTree);
        }
    }
}

void AEnemyAIController::OnUnPossess()
{
    if (AIPerceptionComp)
    {
        AIPerceptionComp->OnTargetPerceptionUpdated.RemoveDynamic(
            this, &AEnemyAIController::HandleTargetPerceptionUpdated);
    }

    Super::OnUnPossess();
}

void AEnemyAIController::HandleTargetPerceptionUpdated(AActor* Actor, FAIStimulus Stimulus)
{
    UBlackboardComponent* BBComp = GetBlackboardComponent();
    if (!BBComp || !Actor)
    {
        return;
    }

    // 실무에서는 IGenericTeamAgentInterface 또는 태그/클래스 필터로 아군·플레이어를 구분
    if (Actor->ActorHasTag(TEXT("Player")))
    {
        if (Stimulus.WasSuccessfullySensed())
        {
            BBComp->SetValueAsObject(KeyTargetActor, Actor);
            BBComp->SetValueAsVector(KeyLastKnownLocation, Stimulus.StimulusLocation);
            BBComp->SetValueAsInt(KeyAlertLevel, 2); // 전투 경계
        }
        else if (Stimulus.Type == UAISense::GetSenseID<UAISense_Sight>())
        {
            BBComp->ClearValue(KeyTargetActor);
            BBComp->SetValueAsVector(KeyLastKnownLocation, Stimulus.StimulusLocation);
            BBComp->SetValueAsInt(KeyAlertLevel, 1); // 마지막 위치 수색
        }
    }
}
```

> **팁**: `DetectionByAffiliation`이 제대로 동작하려면 `AAIController`와 플레이어 컨트롤러/캐릭터에 `IGenericTeamAgentInterface`를 구현하거나, 위 예시처럼 `ActorHasTag` 등으로 팀을 판별해야 합니다. 기본적으로 모든 액터는 `Neutral`로 취급됩니다.

---

## 12.3 Behavior Tree와 Blackboard 핵심 구조

**Behavior Tree(BT)**는 계층적 노드 구조로 의사결정을 표현하며, **Blackboard(BB)**는 노드가 공유하는 키-값 데이터 저장소입니다.

| 노드 종류 | 역할 | 대표 예시 |
| :--- | :--- | :--- |
| **Composite** | 자식 노드의 실행 순서/흐름 제어 | `Selector`(OR), `Sequence`(AND), `Simple Parallel` |
| **Decorator** | 노드 진입 조건 검사 및 중단(Observer Aborts) | `Blackboard`, `Cooldown`, `Loop`, `TimeLimit` |
| **Service** | 활성 브랜치에 붙어 주기적으로 데이터 갱신 | 거리 계산, 시야 확인, 전술 상태 업데이트 |
| **Task** | 실제 행동 수행(성공/실패/진행 중 반환) | `MoveTo`, `Wait`, `BTTask_Attack` |

### Observer Aborts 이해하기

Behavior Tree가 기존 FSM보다 반응성이 좋은 이유는 **Observer Aborts** 덕분입니다.
- **Self**: 자신의 서브트리가 실행 중일 때 조건이 깨지면 즉시 중단합니다.
- **Lower Priority**: 자신보다 오른쪽(우선순위가 낮은) 형제 서브트리가 실행 중일 때, 자신의 조건이 참이 되면 낮은 우선순위 브랜치를 중단하고 선점합니다.
- **Both**: `Self`와 `Lower Priority` 모두 적용합니다.

### C++ 커스텀 BTTask 작성하기

성능이 중요하거나 비동기 처리가 필요한 태스크는 블루프린트 대신 C++ `UBTTaskNode`를 상속해 작성합니다.

```cpp
// BTTask_MeleeAttack.h
#pragma once

#include "CoreMinimal.h"
#include "BehaviorTree/BTTaskNode.h"
#include "BTTask_MeleeAttack.generated.h"

UCLASS()
class MYGAME_API UBTTask_MeleeAttack : public UBTTaskNode
{
    GENERATED_BODY()

public:
    UBTTask_MeleeAttack();

protected:
    virtual EBTNodeResult::Type ExecuteTask(
        UBehaviorTreeComponent& OwnerComp, uint8* NodeMemory) override;
    virtual EBTNodeResult::Type AbortTask(
        UBehaviorTreeComponent& OwnerComp, uint8* NodeMemory) override;
    virtual FString GetStaticDescription() const override;

    UPROPERTY(EditAnywhere, Category = "Blackboard")
    FBlackboardKeySelector TargetActorKey;

    UPROPERTY(EditAnywhere, Category = "Combat", meta = (ClampMin = "50.0"))
    float AttackRange = 220.0f;
};
```

```cpp
// BTTask_MeleeAttack.cpp
#include "BTTask_MeleeAttack.h"
#include "AIController.h"
#include "BehaviorTree/BlackboardComponent.h"
#include "GameFramework/Character.h"

UBTTask_MeleeAttack::UBTTask_MeleeAttack()
{
    NodeName = TEXT("Melee Attack");
    TargetActorKey.AddObjectFilter(
        this, GET_MEMBER_NAME_CHECKED(UBTTask_MeleeAttack, TargetActorKey), AActor::StaticClass());
}

EBTNodeResult::Type UBTTask_MeleeAttack::ExecuteTask(
    UBehaviorTreeComponent& OwnerComp, uint8* NodeMemory)
{
    AAIController* AIController = OwnerComp.GetAIOwner();
    APawn* ControlledPawn = AIController ? AIController->GetPawn() : nullptr;
    UBlackboardComponent* BBComp = OwnerComp.GetBlackboardComponent();

    if (!ControlledPawn || !BBComp)
    {
        return EBTNodeResult::Failed;
    }

    AActor* TargetActor = Cast<AActor>(BBComp->GetValueAsObject(TargetActorKey.SelectedKeyName));
    if (!TargetActor)
    {
        return EBTNodeResult::Failed;
    }

    const float Dist = FVector::Dist(ControlledPawn->GetActorLocation(), TargetActor->GetActorLocation());
    if (Dist > AttackRange)
    {
        return EBTNodeResult::Failed;
    }

    // 몽타주 재생 후 종료 콜백에서 FinishLatentTask(OwnerComp, EBTNodeResult::Succeeded)를 호출하는 패턴이 일반적
    AIController->SetFocus(TargetActor);
    UE_LOG(LogTemp, Log, TEXT("[AI] %s executes melee attack on %s (Dist=%.1f)"),
        *ControlledPawn->GetName(), *TargetActor->GetName(), Dist);

    return EBTNodeResult::Succeeded;
}

EBTNodeResult::Type UBTTask_MeleeAttack::AbortTask(
    UBehaviorTreeComponent& OwnerComp, uint8* NodeMemory)
{
    if (AAIController* AIController = OwnerComp.GetAIOwner())
    {
        AIController->ClearFocus(EAIFocusPriority::Gameplay);
    }
    return EBTNodeResult::Aborted;
}

FString UBTTask_MeleeAttack::GetStaticDescription() const
{
    return FString::Printf(TEXT("Target: %s | Range: %.0f"),
        *TargetActorKey.SelectedKeyName.ToString(), AttackRange);
}
```

> **주의**: `UBTTaskNode` 인스턴스는 같은 Behavior Tree를 사용하는 여러 AI 컨트롤러 간에 **공유**됩니다(기본 `bCreateNodeInstance = false`). 따라서 AI마다 달라야 하는 런타임 상태는 멤버 변수에 저장하지 말고 반드시 `NodeMemory` 구조체(`GetInstanceMemorySize()`)에 저장해야 합니다.

### C++ 커스텀 BTService 작성하기

`UBTService`는 주기적으로 Blackboard 값을 갱신하는 데 적합합니다. 예를 들어 타깃과의 거리를 계산해 `bIsInAttackRange` 키를 갱신하면, Behavior Tree의 Decorator가 `Observer Aborts`로 즉시 공격/추적 브랜치를 전환할 수 있습니다.

```cpp
// BTService_CheckTargetRange.h (요약)
UCLASS()
class MYGAME_API UBTService_CheckTargetRange : public UBTService
{
    GENERATED_BODY()
public:
    UBTService_CheckTargetRange();
protected:
    virtual void TickNode(UBehaviorTreeComponent& OwnerComp, uint8* NodeMemory, float DeltaSeconds) override;

    UPROPERTY(EditAnywhere, Category = "Blackboard")
    FBlackboardKeySelector TargetKey;

    UPROPERTY(EditAnywhere, Category = "Blackboard")
    FBlackboardKeySelector InRangeKey;

    UPROPERTY(EditAnywhere, Category = "Combat")
    float ThresholdDistance = 250.0f;
};
```

```cpp
// BTService_CheckTargetRange.cpp (핵심)
void UBTService_CheckTargetRange::TickNode(
    UBehaviorTreeComponent& OwnerComp, uint8* NodeMemory, float DeltaSeconds)
{
    Super::TickNode(OwnerComp, NodeMemory, DeltaSeconds);

    const APawn* AIPawn = OwnerComp.GetAIOwner() ? OwnerComp.GetAIOwner()->GetPawn() : nullptr;
    UBlackboardComponent* BBComp = OwnerComp.GetBlackboardComponent();
    if (!AIPawn || !BBComp) return;

    const AActor* Target = Cast<AActor>(BBComp->GetValueAsObject(TargetKey.SelectedKeyName));
    const bool bInRange = Target && (FVector::Dist(AIPawn->GetActorLocation(), Target->GetActorLocation()) <= ThresholdDistance);
    BBComp->SetValueAsBool(InRangeKey.SelectedKeyName, bInRange);
}
```

---

## 12.4 EQS (Environment Query System)

AI가 단순히 `MoveTo(Target)`만 반복하면 모든 적이 한곳에 뭉치거나 벽 뒤에 멈추는 어색한 장면이 발생합니다. **EQS**는 주변 공간에서 후보 지점(Item)을 생성(Generator)한 뒤, 여러 조건으로 필터링·점수화(Test)해 가장 전술적인 위치를 반환합니다.

### EQS 동작 파이프라인

1. **Context**: 기준점 제공 (예: `Querier` 자신, `TargetActor` 플레이어).
2. **Generator**: 후보 지점/액터 생성 (`Points: Grid`, `Points: Circle`, `Actors Of Class` 등).
3. **Tests**: 각 후보에 대해 **Filter**(통과/탈락) 또는 **Score**(가중치 부여) 수행 (`Distance`, `Trace(LineOfSight)`, `Dot`, `Pathfinding`, `Overlap`).
4. **Result**: 최고 점수 지점 또는 상위 25% 중 랜덤 지점을 반환합니다.

### 커스텀 EQS Context 작성 (C++)

Blackboard의 `TargetActor`를 EQS 기준으로 넘기고 싶을 때 `UEnvQueryContext`를 상속합니다.

```cpp
// EnvQueryContext_TargetActor.h
#pragma once

#include "CoreMinimal.h"
#include "EnvironmentQuery/EnvQueryContext.h"
#include "EnvQueryContext_TargetActor.generated.h"

UCLASS()
class MYGAME_API UEnvQueryContext_TargetActor : public UEnvQueryContext
{
    GENERATED_BODY()

public:
    virtual void ProvideContext(
        FEnvQueryInstance& QueryInstance, FEnvQueryContextData& ContextData) const override;
};
```

```cpp
// EnvQueryContext_TargetActor.cpp
#include "EnvQueryContext_TargetActor.h"
#include "AIController.h"
#include "BehaviorTree/BlackboardComponent.h"
#include "EnvironmentQuery/EnvQueryTypes.h"
#include "EnvironmentQuery/Items/EnvQueryItemType_Actor.h"

void UEnvQueryContext_TargetActor::ProvideContext(
    FEnvQueryInstance& QueryInstance, FEnvQueryContextData& ContextData) const
{
    AActor* QuerierActor = Cast<AActor>(QueryInstance.Owner.Get());
    APawn* QuerierPawn = Cast<APawn>(QuerierActor);
    AAIController* AIController = QuerierPawn ? Cast<AAIController>(QuerierPawn->GetController()) : nullptr;

    if (!AIController || !AIController->GetBlackboardComponent())
    {
        return;
    }

    if (AActor* Target = Cast<AActor>(AIController->GetBlackboardComponent()->GetValueAsObject(TEXT("TargetActor"))))
    {
        UEnvQueryItemType_Actor::SetContextHelper(ContextData, Target);
    }
}
```

### C++에서 EQS 쿼리 직접 실행하기

Behavior Tree의 `Run EQS Query` 태스크를 쓰는 것 외에도, C++에서 `FEnvQueryRequest`로 비동기 질의를 실행할 수 있습니다.

```cpp
#include "EnvironmentQuery/EnvQueryManager.h"
#include "EnvironmentQuery/EnvQuery.h"

void AEnemyAIController::RequestFlankingLocation(UEnvQuery* FlankingQuery)
{
    APawn* ControlledPawn = GetPawn();
    if (!FlankingQuery || !ControlledPawn)
    {
        return;
    }

    FEnvQueryRequest QueryRequest(FlankingQuery, ControlledPawn);
    QueryRequest.SetFloatParam(TEXT("IdealRadius"), 600.0f);
    QueryRequest.Execute(
        EEnvQueryRunMode::RandomBest25Pct,
        FQueryFinishedSignature::CreateUObject(this, &AEnemyAIController::OnFlankingQueryFinished));
}

void AEnemyAIController::OnFlankingQueryFinished(TSharedPtr<FEnvQueryResult> Result)
{
    if (Result.IsValid() && Result->IsSuccessful())
    {
        const FVector BestLocation = Result->GetItemAsLocation(0);
        MoveToLocation(BestLocation, 50.0f);
    }
}
```

---

## 12.5 StateTree: UE 5의 차세대 상태 머신 AI

**StateTree**는 계층적 상태 머신(Hierarchical State Machine)과 Behavior Tree의 선택자(Selector) 장점을 결합한 UE 5의 범용 의사결정 프레임워크입니다. AI뿐 아니라 UI 흐름, 인터랙션 오브젝트, 게임플레이 모드 상태 제어에도 활용할 수 있습니다.

### Behavior Tree vs StateTree 비교

| 비교 항목 | Behavior Tree (BT) | StateTree |
| :--- | :--- | :--- |
| **핵심 모델** | 트리 기반 우선순위 평가 | 계층적 상태 머신 + 조건 전이 |
| **데이터 바인딩** | Blackboard 키 이름 문자열 기반 | 강타입(Strong-typed) Property Binding |
| **성능/메모리** | 노드 수 증가 시 평가 오버헤드 | 컴파일된 플랫 배열 구조로 매우 경량 |
| **디버깅** | Visual Logger + BT 에디터 | Rewind Debugger + StateTree 디버거 |
| **권장 사용처** | 대규모 기존 파이프라인, 복잡한 반응형 보스 | 신규 UE 5 프로젝트, 군중 AI, NPC 루틴, 경량 상태 제어 |

### C++ StateTree Task 작성하기 (UE 5.4+)

StateTree는 `FStateTreeTaskCommonBase`를 상속하고 `FStateTreeInstanceData` 구조체를 별도로 분리하는 데이터 지향 설계를 따릅니다.

```cpp
// StateTreeTask_ChaseTarget.h
#pragma once

#include "CoreMinimal.h"
#include "StateTreeTaskBase.h"
#include "StateTreeTask_ChaseTarget.generated.h"

class AAIController;

USTRUCT()
struct FChaseTargetInstanceData
{
    GENERATED_BODY()

    UPROPERTY(EditAnywhere, Category = "Context")
    TObjectPtr<AAIController> AIController = nullptr;

    UPROPERTY(EditAnywhere, Category = "Input")
    TObjectPtr<AActor> TargetActor = nullptr;

    UPROPERTY(EditAnywhere, Category = "Parameter")
    float AcceptableRadius = 150.0f;
};

USTRUCT(meta = (DisplayName = "Chase Target (C++)", Category = "Combat"))
struct MYGAME_API FStateTreeTask_ChaseTarget : public FStateTreeTaskCommonBase
{
    GENERATED_BODY()

    using FInstanceDataType = FChaseTargetInstanceData;

    virtual const UStruct* GetInstanceDataType() const override { return FInstanceDataType::StaticStruct(); }
    virtual EStateTreeRunStatus EnterState(
        FStateTreeExecutionContext& Context, const FStateTreeTransitionResult& Transition) const override;
    virtual EStateTreeRunStatus Tick(
        FStateTreeExecutionContext& Context, const float DeltaTime) const override;
    virtual void ExitState(
        FStateTreeExecutionContext& Context, const FStateTreeTransitionResult& Transition) const override;
};
```

```cpp
// StateTreeTask_ChaseTarget.cpp
#include "StateTreeTask_ChaseTarget.h"
#include "AIController.h"
#include "StateTreeExecutionContext.h"
#include "Navigation/PathFollowingComponent.h"

EStateTreeRunStatus FStateTreeTask_ChaseTarget::EnterState(
    FStateTreeExecutionContext& Context, const FStateTreeTransitionResult& Transition) const
{
    FInstanceDataType& Data = Context.GetInstanceData(*this);
    if (!Data.AIController || !Data.TargetActor)
    {
        return EStateTreeRunStatus::Failed;
    }

    Data.AIController->MoveToActor(Data.TargetActor, Data.AcceptableRadius);
    return EStateTreeRunStatus::Running;
}

EStateTreeRunStatus FStateTreeTask_ChaseTarget::Tick(
    FStateTreeExecutionContext& Context, const float DeltaTime) const
{
    FInstanceDataType& Data = Context.GetInstanceData(*this);
    if (!Data.AIController || !Data.TargetActor)
    {
        return EStateTreeRunStatus::Failed;
    }

    const EPathFollowingStatus::Type Status = Data.AIController->GetMoveStatus();
    if (Status == EPathFollowingStatus::Idle)
    {
        const APawn* Pawn = Data.AIController->GetPawn();
        if (Pawn && FVector::Dist(Pawn->GetActorLocation(), Data.TargetActor->GetActorLocation()) <= Data.AcceptableRadius + 40.0f)
        {
            return EStateTreeRunStatus::Succeeded;
        }
        return EStateTreeRunStatus::Failed;
    }

    return EStateTreeRunStatus::Running;
}

void FStateTreeTask_ChaseTarget::ExitState(
    FStateTreeExecutionContext& Context, const FStateTreeTransitionResult& Transition) const
{
    FInstanceDataType& Data = Context.GetInstanceData(*this);
    if (Data.AIController)
    {
        Data.AIController->StopMovement();
    }
}
```

### AAIController에서 StateTree 컴포넌트 연결하기

AI 캐릭터나 컨트롤러에 `UStateTreeAIComponent`를 붙이면 별도의 Behavior Tree 없이도 StateTree 에셋을 실행할 수 있습니다.

```cpp
// 에디터에서 StateTree 에셋을 할당할 때 AIController 스키마(StateTree AI Component Schema)를 선택해야 합니다.
UStateTreeAIComponent* StateTreeComp = CreateDefaultSubobject<UStateTreeAIComponent>(TEXT("StateTreeComp"));
StateTreeComp->SetStartLogicAutomatically(true);
```

---

## 12.6 실무 모범 사례 및 자주 발생하는 함정

1. **AI 성능 예산 관리**: 수십 마리 이상의 적이 있는 레벨에서는 모든 `UBTService`와 EQS 쿼리를 매 프레임 실행하면 Game Thread가 급격히 무거워집니다. `Interval`에 `RandomDeviation`을 부여해 AI의 연산 프레임이 한 틱에 몰리지 않도록 분산하세요.
2. **NavMesh 및 EQS Trace 비용 절감**: `Pathfinding` 테스트는 비용이 매우 높습니다. 반드시 `Distance`와 `LineOfSight` 같은 저렴한 필터를 먼저 배치하고, 남은 소수 후보에만 `Pathfinding` 테스트를 적용하세요.
3. **Gameplay Debugger 활용**: PIE(Play In Editor) 실행 중 **`'` (어포스트로피)** 키를 누르면 Gameplay Debugger가 열리며, 숫자키 `1`~`4`로 AI, Behavior Tree, Perception, EQS 결과를 실시간으로 확인할 수 있습니다.
4. **Blackboard 키 공유 실수**: Behavior Tree 노드의 `bCreateNodeInstance = false` 기본값에서 멤버 변수에 타깃이나 타이머 핸들을 저장하면 모든 적이 같은 값을 덮어쓰게 됩니다. 반드시 `NodeMemory` 또는 StateTree의 `FInstanceDataType`을 사용하세요.

---

## 요약

- `AAIController`는 `OnPossess`에서 감각(`UAIPerceptionComponent`)과 의사결정 에셋을 연결하는 AI의 중심 컨트롤러입니다.
- **Behavior Tree**는 Blackboard 기반의 반응형 트리 구조로, `Observer Aborts`와 `UBTTaskNode`/`UBTService` C++ 확장을 통해 정교한 전투 AI를 구현합니다.
- **EQS**는 Generator와 Test 파이프라인으로 전술적 위치를 점수화하며, `FEnvQueryRequest`로 비동기 질의를 수행합니다.
- **StateTree**는 강타입 데이터 바인딩과 컴파일된 플랫 구조를 가진 UE 5의 차세대 상태 머신 프레임워크로, 신규 프로젝트에서 가볍고 명확한 AI 구조를 제공합니다.

---

## 연습문제

1. **청각 기반 수색 구현**: `AEnemyAIController`에서 `UAISense_Hearing` 자극을 감지했을 때 `AlertLevel`을 `1`로 설정하고, 마지막 소리 위치(`LastKnownLocation`)로 이동해 3초간 주변을 두리번거리는 Behavior Tree 브랜치를 설계해 보세요.
2. **NodeMemory 적용하기**: `UBTTask_MeleeAttack`을 `EBTNodeResult::InProgress`를 반환하는 비동기 태스크로 확장하고, `NodeMemory` 구조체에 타이머 경과 시간을 저장해 1.0초 후 `FinishLatentTask(OwnerComp, EBTNodeResult::Succeeded)`가 호출되도록 구현해 보세요.
3. **EQS 엄폐/측면 쿼리**: `Points: Grid` 생성자와 `UEnvQueryContext_TargetActor`를 활용해, 플레이어로부터 `500~800cm` 떨어져 있으면서 시야각(`Dot`) 측면 위치에 높은 점수를 주는 EQS 에셋을 만들고 `RequestFlankingLocation`으로 호출해 보세요.
4. **StateTree 전환**: 간단한 순찰(Patrol) → 추적(Chase) → 공격(Attack) 3단계 NPC를 Behavior Tree 대신 `UStateTreeAIComponent`와 `FStateTreeTask_ChaseTarget`으로 재구성하고, 두 방식의 에디터 디버깅 경험을 비교해 보세요.

---

[◀ 이전: 11장. Niagara 이펙트와 MetaSound 오디오](ch11-Niagara이펙트와MetaSound오디오.md) | [📖 목차](00-목차.md) | [다음: 13장. Gameplay Ability System(GAS) 입문 ▶](ch13-GameplayAbilitySystem_GAS입문.md)
