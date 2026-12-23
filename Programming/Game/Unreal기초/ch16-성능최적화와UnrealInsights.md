# 16장. 성능 최적화와 Unreal Insights

[◀ 이전: 15장. 멀티플레이어 네트워킹 기초](ch15-멀티플레이어네트워킹기초.md) | [📖 목차](00-목차.md) | [다음: 17장. 자동화 테스트와 패키징/배포 ▶](ch17-자동화테스트와패키징_배포.md)

고사양 3D 게임을 개발할 때 "추측으로 최적화하지 말고, 측정으로 최적화하라"는 원칙은 절대적입니다. Unreal Engine 5(UE5)는 Lumen, Nanite, Virtual Shadow Maps(VSM) 같은 고비용 렌더링 기술과 대규모 월드 시스템을 동시에 다루므로, **Game Thread**, **Render Thread**, **RHI Thread**, **GPU** 중 어디가 병목인지 정확히 분리해 진단해야 합니다. 이 장에서는 콘솔 명령어(`stat unit`, `stat gpu` 등)로 병목 지점을 1차 판별하고, **Unreal Insights**로 프레임 단위 스레드 타임라인과 메모리 할당을 심층 분석한 뒤, Tick 최적화·오브젝트 풀링·메모리 단편화 방지 등 C++20 실무 최적화 기법을 다룹니다.

---

## 16.1 프레임 타임 구조와 병목 판별

60 FPS를 안정적으로 유지하려면 한 프레임의 총 시간이 **16.67ms** 이내여야 합니다(30 FPS는 33.33ms, 120 FPS는 8.33ms). UE5의 렌더링 파이프라인은 크게 네 개의 실행 흐름이 병렬로 맞물려 동작합니다.

| 항목 (`stat unit`) | 역할 | 대표 병목 원인 |
| :--- | :--- | :--- |
| **Frame** | 한 프레임의 전체 벽시계 시간 | Game, Draw, RHIT, GPU 중 가장 느린 값에 수렴 |
| **Game** | Game Thread CPU 시간 (게임플레이, Tick, 물리, AI, 애니메이션 평가) | 과도한 `Tick()`, 무거운 블루프린트 VM 호출, 동기 로딩, 물리 쿼리 남발 |
| **Draw** | Render Thread CPU 시간 (가시성 컬링, 드로우콜 생성, 명령 인코딩) | 지나치게 많은 메시/드로우콜, 동적 머티리얼 인스턴스 남발, 그림자 캐스터 과다 |
| **RHIT** | RHI Thread CPU 시간 (DirectX 12/Vulkan 드라이버 명령 제출) | 파이프라인 상태 객체(PSO) 컴파일 히치, 리소스 배리어 과다 |
| **GPU** | 실제 그래픽 카드 셰이더/패스 실행 시간 | Lumen/VSM 품질 과다, 오버드로우(투명 머티리얼), 고해상도 포스트 프로세스 |

```mermaid
flowchart LR
    GT["Game Thread (게임플레이/Tick/AI)"] --> RT["Render Thread (컬링/드로우콜 준비)"]
    RT --> RHI["RHI Thread (DX12/Vulkan 명령 제출)"]
    RHI --> GPU["GPU (래스터라이징/Lumen/VSM/후처리)"]
```

게임 실행 중 콘솔(`~` 또는 `` ` ``)에서 다음 명령어로 병목을 빠르게 좁혀 나갑니다.

```bash
# 1단계: 병목 스레드(CPU vs GPU) 확인
stat unit
stat unitgraph

# 2단계: GPU 병목일 경우 패스별 비용 확인
stat gpu
profilegpu

# 3단계: Game/Render Thread 병목일 경우 세부 카운터 확인
stat game
stat anim
stat physics
stat scenerendering
stat memory

# 4단계: 프레임 히치(순간 드롭)와 드로우콜·트라이앵글 수 확인
stat d3d12rhi
```

실제 콘솔에 표시되는 `stat unit`과 `stat gpu` 출력 예시는 다음과 같습니다.

```text
Frame:  19.42 ms  (51.5 FPS)
Game:   18.85 ms  <-- 병목: Game Thread가 16.67ms를 초과
Draw:    9.14 ms
RHIT:    3.21 ms
GPU:    11.60 ms
```

> [!IMPORTANT]
> 프로파일링은 반드시 **Development(또는 Test) 빌드**의 독립 실행(Standalone) 또는 패키징된 실행 파일에서 수행해야 합니다. 에디터(PIE)는 뷰포트 렌더링, 슬레이트 UI, 디버그 오버헤드, 에디터 서브시스템이 모두 포함되어 실제 게임의 병목 비율이 왜곡됩니다.

---

## 16.2 Unreal Insights 실전 프로파일링

**Unreal Insights**는 UE5의 공식 저오버헤드(Low-Overhead) 추적·분석 도구입니다. 수십만 개의 스레드 이벤트, 메모리 할당/해제, 에셋 로딩, 네트워크 패킷, CSV 통계를 실시간 스트리밍하거나 `.utrace` 파일로 저장해 타임라인으로 시각화합니다.

### 16.2.1 Trace 실행 옵션과 주요 채널

패키징된 게임이나 Standalone 실행 시 명령행 인수로 Trace 채널을 지정합니다.

```powershell
# CPU, Frame, Bookmark, Log, LoadTime, MemAlloc, Net 채널을 지정해 파일로 기록
.\ActionAdventure.exe -trace=cpu,frame,bookmark,log,loadtime,memalloc,net -tracefile=D:\Traces\combat_boss.utrace

# 로컬 Unreal Insights(Trace Server)로 실시간 스트리밍
.\ActionAdventure.exe -trace=default,memory -tracehost=127.0.0.1

# 에디터에서 Unreal Insights 단독 실행
.\UnrealInsights.exe
```

| 채널 | 수집 데이터 | 주 분석 용도 |
| :--- | :--- | :--- |
| `cpu` | `TRACE_CPUPROFILER_EVENT_SCOPE` 및 엔진 내부 함수 스코프 | Game/Render 스레드 핫스팟 탐색 |
| `gpu` | GPU 패스별 타임스탬프 (RHI 지원 필요) | 셰이더/Lumen/그림자 GPU 병목 분석 |
| `frame` | 프레임 경계 및 게임/렌더 프레임 시간 | 특정 프레임 스파이크(히치) 추출 |
| `loadtime` | 패키지 로딩 및 직렬화 단계 | 레벨 전환·스트리밍 스터터 분석 |
| `memalloc` | LLM/FMalloc 기반 힙 할당 콜스택 | 메모리 누수·단편화·GC 압박 원인 추적 |
| `net` | 리플리케이션 프로퍼티 및 RPC 트래픽 | 멀티플레이어 대역폭 최적화 |

### 16.2.2 C++ 코드에 커스텀 Trace 스코프와 카운터 심기

엔진 기본 스코프만으로는 우리 프로젝트의 어떤 시스템이 느린지 구분하기 어렵습니다. `TRACE_CPUPROFILER_EVENT_SCOPE` 매크로와 `STATS` 그룹을 함께 선언해 두면, Unreal Insights와 `stat` 명령어 양쪽에서 즉시 비용을 확인할 수 있습니다.

```cpp
// Source/ActionAdventure/Core/PerfDiagnostics.h
#pragma once

#include "CoreMinimal.h"
#include "Stats/Stats.h"
#include "ProfilingDebugging/CpuProfilerTrace.h"
#include "ProfilingDebugging/CountersTrace.h"

// 콘솔 명령어 `stat ActionAdventure`로 확인 가능한 통계 그룹
DECLARE_STATS_GROUP(TEXT("ActionAdventure"), STATGROUP_ActionAdventure, STATCAT_Advanced);
DECLARE_CYCLE_STAT(TEXT("Combat Target Search"), STAT_CombatTargetSearch, STATGROUP_ActionAdventure);
DECLARE_DWORD_COUNTER_STAT(TEXT("Active Projectiles"), STAT_ActiveProjectiles, STATGROUP_ActionAdventure);

// Unreal Insights Counters 탭에서 시계열 그래프로 추적할 카운터
TRACE_DECLARE_INT_COUNTER(Counter_ActiveEnemies, TEXT("Game/ActiveEnemies"));
TRACE_DECLARE_INT_COUNTER(Counter_PooledVFXInUse, TEXT("Game/PooledVFXInUse"));
```

실제 전투 타깃 탐색 함수에 스코프와 북마크를 적용한 예시입니다.

```cpp
// Source/ActionAdventure/Combat/TargetLockComponent.cpp
#include "TargetLockComponent.h"
#include "Core/PerfDiagnostics.h"
#include "ProfilingDebugging/BookmarkTrace.h"
#include "Engine/OverlapResult.h"
#include "Engine/World.h"

AActor* UTargetLockComponent::FindBestTarget(float SearchRadius) const
{
    // Unreal Insights CPU 타임라인에 표시되는 저오버헤드 스코프
    TRACE_CPUPROFILER_EVENT_SCOPE(UTargetLockComponent::FindBestTarget);
    // `stat ActionAdventure`용 사이클 카운터
    SCOPE_CYCLE_COUNTER(STAT_CombatTargetSearch);

    const AActor* Owner = GetOwner();
    UWorld* World = GetWorld();
    if (!Owner || !World)
    {
        return nullptr;
    }

    // FOverlapResult 배열은 매 호출 힙 할당을 피하기 위해 TInlineAllocator 사용
    TArray<FOverlapResult, TInlineAllocator<16>> Overlaps;
    FCollisionQueryParams QueryParams(SCENE_QUERY_STAT(TargetLockOverlap), false, Owner);
    const FCollisionObjectQueryParams ObjectParams(ECC_Pawn);

    const bool bHit = World->OverlapMultiByObjectType(
        Overlaps,
        Owner->GetActorLocation(),
        FQuat::Identity,
        ObjectParams,
        FCollisionShape::MakeSphere(SearchRadius),
        QueryParams
    );

    if (!bHit)
    {
        return nullptr;
    }

    AActor* BestTarget = nullptr;
    float BestDistSq = TNumericLimits<float>::Max();
    const FVector Origin = Owner->GetActorLocation();

    for (const FOverlapResult& Result : Overlaps)
    {
        AActor* Candidate = Result.GetActor();
        if (!Candidate || Candidate == Owner)
        {
            continue;
        }

        const float DistSq = FVector::DistSquared(Origin, Candidate->GetActorLocation());
        if (DistSq < BestDistSq)
        {
            BestDistSq = DistSq;
            BestTarget = Candidate;
        }
    }

    if (BestTarget)
    {
        TRACE_BOOKMARK(TEXT("TargetLocked: %s"), *BestTarget->GetName());
    }

    return BestTarget;
}
```

> [!TIP]
> `TRACE_CPUPROFILER_EVENT_SCOPE_TEXT(*DynamicString)`처럼 매 프레임 문자열을 포맷해 전달하면 계측 코드 자체가 성능 저하를 유발합니다. 가능한 한 컴파일 타임 리터럴을 받는 `TRACE_CPUPROFILER_EVENT_SCOPE(MyScopeName)`을 사용하세요.

### 16.2.3 Insights 분석 워크플로우

1. **Timing Insights**: Frames 패널에서 16.67ms를 넘긴 빨간색 스파이크 프레임을 클릭합니다.
2. **Thread View**: `GameThread`와 `RenderThread`에서 가장 긴 막대(Inclusive Time)를 찾아 더블 클릭합니다.
3. **Timers 탭**: Self Time(함수 자체 실행 시간)과 Inclusive Time(하위 호출 포함 시간)을 정렬해 진짜 핫스팟을 찾습니다.
4. **Memory Insights**: `memalloc` 채널을 켠 경우, 특정 시점의 Snapshot과 Callstack을 비교해 해제되지 않는 `TArray`, `UMaterialInstanceDynamic`, `UPROPERTY` 참조 누수를 확인합니다.

---

## 16.3 Tick 최적화와 이벤트 기반 아키텍처

UE5 Game Thread 병목의 가장 흔한 원인은 수백~수천 개의 `AActor`와 `UActorComponent`가 아무 일도 하지 않는데 매 프레임 `Tick()`을 호출하는 것입니다. UE5의 기본 액터/컴포넌트 중 일부는 생성 시 Tick이 켜져 있으므로, **기본값은 `false`로 두고 필요할 때만 켜는 습관**이 중요합니다.

### 16.3.1 Tick 비활성화, 간격 조절, Tick Prerequisite

```cpp
// Source/ActionAdventure/World/InteractableChest.cpp
#include "InteractableChest.h"

AInteractableChest::AInteractableChest()
{
    // 상호작용 전까지 매 프레임 업데이트할 필요가 없으므로 Tick 비활성화
    PrimaryActorTick.bCanEverTick = false;
    PrimaryActorTick.bStartWithTickEnabled = false;
}

void AInteractableChest::BeginPlay()
{
    Super::BeginPlay();

    // 만약 주기적인 상태 감지가 꼭 필요하다면 0.1초(10Hz) 간격으로 제한
    // PrimaryActorTick.TickInterval = 0.1f;
}

void AInteractableChest::StartOpenAnimation()
{
    // 뚜껑이 열리는 짧은 구간에만 Tick 활성화
    if (!IsActorTickEnabled())
    {
        SetActorTickEnabled(true);
    }
    bIsOpening = true;
}

void AInteractableChest::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);

    OpenAlpha = FMath::FInterpConstantTo(OpenAlpha, 1.0f, DeltaTime, 2.5f);
    UpdateLidRotation(OpenAlpha);

    if (FMath::IsNearlyEqual(OpenAlpha, 1.0f))
    {
        bIsOpening = false;
        // 애니메이션 완료 후 즉시 Tick 해제
        SetActorTickEnabled(false);
    }
}
```

### 16.3.2 Timer와 델리게이트로 폴링 제거하기

매 프레임 거리를 체크하거나 쿨다운을 계산하는 로직은 **FTimerManager** 또는 **델리게이트(Observer)** 로 치환하면 CPU 비용을 수십 배 줄일 수 있습니다. 또한 **Significance Manager** 플러그인을 사용하면 카메라 거리·화면 내 가시성에 따라 AI/애니메이션/이펙트의 업데이트 빈도를 60Hz → 15Hz → 2Hz → 0Hz로 단계적으로 낮출 수 있습니다.

| 기법 | 적합한 상황 | 기대 효과 |
| :--- | :--- | :--- |
| `bCanEverTick = false` | 정적 오브젝트, 이벤트 반응형 액터 | Tick 리스트 순회 및 가상 함수 호출 제거 |
| `TickInterval` 상향 | 미니맵 갱신, 환경 데미지 존 | 호출 빈도를 1/4 ~ 1/10로 축소 |
| `FTimerManager` | 버프 지속시간, 재생성 대기, 주기적 감지 | 필요한 시점에만 콜백 실행 |
| **Animation Budget Allocator** | 다수의 NPC/몬스터 스켈레탈 메시 | 프레임 예산 내에서 먼 적의 본 업데이트 생략 |

---

## 16.4 메모리·컨테이너·오브젝트 풀링 최적화

### 16.4.1 컨테이너 사전 할당과 값 복사 방지

`TArray`가 용량을 초과할 때마다 재할당과 복사가 일어납니다. 원소 개수를 예측할 수 있다면 `Reserve()` 또는 `TInlineAllocator`를 사용하고, `for` 루프에서는 `const T&` 참조로 순회합니다.

```cpp
// 나쁜 예: 매 반복마다 힙 재할당 및 FEnemyData 값 복사 발생
void ProcessEnemiesSlow(const TArray<FEnemyData>& Enemies)
{
    TArray<FVector> Locations;
    for (FEnemyData Data : Enemies)
    {
        if (Data.bIsAlive)
        {
            Locations.Add(Data.Location);
        }
    }
}

// 좋은 예: Reserve() + const 참조 + Move Semantics
void ProcessEnemiesFast(const TArray<FEnemyData>& Enemies, TArray<FVector>& OutLocations)
{
    OutLocations.Reset(Enemies.Num()); // 메모리를 유지한 채 Num()만 0으로 초기화
    for (const FEnemyData& Data : Enemies)
    {
        if (Data.bIsAlive)
        {
            OutLocations.Emplace(Data.Location);
        }
    }
}
```

### 16.4.2 WorldSubsystem 기반 경량 투사체 풀(Object Pool)

전투 중 화살·마법탄·파편 같은 액터를 `SpawnActor()` / `Destroy()`로 초당 수십 번 반복하면 **가비지 컬렉션(GC) 스파이크**와 **컴포넌트 등록/물리 씬 갱신 비용**이 급증합니다. 월드 수명주기에 묶인 `UWorldSubsystem`으로 간단한 풀을 구현할 수 있습니다.

```cpp
// Source/ActionAdventure/Combat/ProjectilePoolSubsystem.h
#pragma once

#include "CoreMinimal.h"
#include "Subsystems/WorldSubsystem.h"
#include "ProjectilePoolSubsystem.generated.h"

class AProjectileBase;

UCLASS()
class ACTIONADVENTURE_API UProjectilePoolSubsystem : public UWorldSubsystem
{
    GENERATED_BODY()

public:
    void WarmUp(TSubclassOf<AProjectileBase> ProjectileClass, int32 Count);
    AProjectileBase* Acquire(TSubclassOf<AProjectileBase> ProjectileClass, const FTransform& SpawnTransform);
    void Release(AProjectileBase* Projectile);

protected:
    virtual void Deinitialize() override;

private:
    UPROPERTY()
    TMap<TObjectPtr<UClass>, TArray<TObjectPtr<AProjectileBase>>> Pools;
};
```

```cpp
// Source/ActionAdventure/Combat/ProjectilePoolSubsystem.cpp
#include "ProjectilePoolSubsystem.h"
#include "Combat/ProjectileBase.h"
#include "Engine/World.h"

void UProjectilePoolSubsystem::WarmUp(TSubclassOf<AProjectileBase> ProjectileClass, int32 Count)
{
    UWorld* World = GetWorld();
    if (!World || !ProjectileClass || Count <= 0)
    {
        return;
    }

    TArray<TObjectPtr<AProjectileBase>>& Pool = Pools.FindOrAdd(ProjectileClass.Get());
    Pool.Reserve(Pool.Num() + Count);

    FActorSpawnParameters Params;
    Params.SpawnCollisionHandlingOverride = ESpawnActorCollisionHandlingMethod::AlwaysSpawn;

    for (int32 i = 0; i < Count; ++i)
    {
        if (AProjectileBase* Proj = World->SpawnActor<AProjectileBase>(ProjectileClass, FTransform::Identity, Params))
        {
            Proj->SetActorHiddenInGame(true);
            Proj->SetActorEnableCollision(false);
            Proj->SetActorTickEnabled(false);
            Pool.Add(Proj);
        }
    }
}

AProjectileBase* UProjectilePoolSubsystem::Acquire(TSubclassOf<AProjectileBase> ProjectileClass, const FTransform& SpawnTransform)
{
    TArray<TObjectPtr<AProjectileBase>>* Pool = Pools.Find(ProjectileClass.Get());
    if (Pool)
    {
        while (!Pool->IsEmpty())
        {
            if (AProjectileBase* Recycled = Pool->Pop(EAllowShrinking::No))
            {
                Recycled->SetActorTransform(SpawnTransform, false, nullptr, ETeleportType::TeleportPhysics);
                Recycled->SetActorHiddenInGame(false);
                Recycled->SetActorEnableCollision(true);
                Recycled->SetActorTickEnabled(true);
                Recycled->OnAcquiredFromPool();
                return Recycled;
            }
        }
    }

    // 풀이 비어 있으면 안전하게 신규 생성
    UWorld* World = GetWorld();
    if (!World || !ProjectileClass)
    {
        return nullptr;
    }

    FActorSpawnParameters Params;
    Params.SpawnCollisionHandlingOverride = ESpawnActorCollisionHandlingMethod::AlwaysSpawn;
    AProjectileBase* NewProj = World->SpawnActor<AProjectileBase>(ProjectileClass, SpawnTransform, Params);
    if (NewProj)
    {
        NewProj->OnAcquiredFromPool();
    }
    return NewProj;
}

void UProjectilePoolSubsystem::Release(AProjectileBase* Projectile)
{
    if (!IsValid(Projectile))
    {
        return;
    }

    Projectile->OnReturnedToPool();
    Projectile->SetActorHiddenInGame(true);
    Projectile->SetActorEnableCollision(false);
    Projectile->SetActorTickEnabled(false);

    Pools.FindOrAdd(Projectile->GetClass()).Add(Projectile);
}

void UProjectilePoolSubsystem::Deinitialize()
{
    Pools.Empty();
    Super::Deinitialize();
}
```

> [!WARNING]
> UE5.4부터 `TArray::Pop(bool bAllowShrinking)` 대신 `Pop(EAllowShrinking::No)` 열거형을 권장합니다. 또한 풀링된 액터의 참조를 `TObjectPtr`로 보관하면 GC가 해당 액터를 수거하지 않으므로, `Release()` 시 델리게이트 바인딩과 타이머, 물리 속도를 반드시 초기화해 상태 오염(Stale State)을 막아야 합니다.

---

## 16.5 GPU·메모리·PSO 히치 완화 체크리스트

CPU 최적화만큼 자주 발생하는 문제가 **GPU 과부하**와 **첫 프레임 셰이더/PSO 컴파일 스터터**입니다.

| 영역 | 실무 점검 항목 | 권장 조치 |
| :--- | :--- | :--- |
| **Nanite** | 불투명 고폴리곤 정적 메시가 Nanite 미사용 | 정적 환경 메시 Nanite 활성화, `stat nanite`로 클러스터 수 점검 |
| **Lumen / VSM** | 실내/중저사양 기기에서 GPU 시간 급증 | Scalability 그룹별(`sg.GlobalIlluminationQuality`, `sg.ShadowQuality`) 품질 계층 분리 |
| **오버드로우** | 파티클·식생 반투명(Translucent) 겹침 | `Shader Complexity` 뷰모드 확인, 가능한 한 Masked/Opaque 재질로 전환 |
| **드로우콜** | 동일한 소품 액터 수백 개 배치 | `UInstancedStaticMeshComponent` / `UHierarchicalInstancedStaticMeshComponent` 병합 |
| **PSO 히치** | 전투 중 새 이펙트가 처음 나올 때 0.2초 멈춤 | **PSO Precaching** 활성화 및 패키징 시 Bundled PSO Cache 수집 |
| **동기 로딩** | `LoadObject()`/`StaticLoadObject()`로 에셋 즉시 로드 | `FStreamableManager::RequestAsyncLoad()` + `TSoftObjectPtr` 비동기 전환 |

---

## 16.6 자주 하는 실수

- **에디터 뷰포트 FPS를 기준으로 최적화하기**: PIE에서는 에디터 UI와 디버그 드로잉이 큰 비중을 차지합니다. 항상 Standalone 또는 Development 패키지에서 `stat unit`과 `.utrace`를 측정하세요.
- **측정 없이 미세 최적화(Micro-Optimization)하기**: 10ms짜리 AI 경로 탐색과 Tick을 두고, 0.01ms짜리 문자열 연산을 고치는 것은 시간 낭비입니다.
- **Soft Reference 없이 거대 DataTable/DataAsset 하드 참조하기**: `UPROPERTY() TObjectPtr<UTexture2D>`로 모든 아이템 텍스처를 강참조하면 첫 레벨 진입 시 수 GB가 동기 로딩됩니다. `TSoftObjectPtr<UTexture2D>`로 교체하세요.
- **GC 발생 주기만 늘려 문제 숨기기**: GC 간격을 늘리면 스파이크 빈도는 줄어도 한 번 멈출 때 더 길게 멈춥니다. `obj list`와 Memory Insights로 불필요한 `UObject` 생성을 줄이는 것이 근본 해법입니다.

---

## 요약

- UE5 성능 최적화는 `stat unit` → `stat gpu`/`stat game` → **Unreal Insights(`.utrace`)** 순서로 병목을 정량화하는 것에서 시작합니다.
- `TRACE_CPUPROFILER_EVENT_SCOPE`, `SCOPE_CYCLE_COUNTER`, `TRACE_DECLARE_INT_COUNTER`를 코드에 심어 프로젝트 고유 시스템의 프레임 비용을 가시화하세요.
- 기본 `bCanEverTick = false` 원칙, `TickInterval`, `FTimerManager`, 델리게이트 전환으로 Game Thread 오버헤드를 대폭 줄일 수 있습니다.
- 반복 스폰되는 투사체·이펙트는 `UWorldSubsystem` 기반 오브젝트 풀로 재사용해 GC 스파이크와 스폰 비용을 억제하고, `TSoftObjectPtr`와 비동기 로딩, PSO Precaching으로 히치를 예방합니다.

## 연습문제

1. 프로젝트의 기존 액터 중 매 프레임 폴링하는 `Tick()` 함수 2개를 찾아 `FTimerManager` 또는 델리게이트 기반 이벤트 처리로 리팩터링하고, 변경 전후 `stat game` 수치를 비교해 보세요.
2. Development 패키지를 `-trace=cpu,frame,bookmark,memalloc -tracefile=...` 옵션으로 60초간 플레이한 뒤, Unreal Insights에서 가장 시간이 오래 걸린 상위 3개 함수를 `Self Time`과 `Inclusive Time` 기준으로 정리해 보세요.
3. `UProjectilePoolSubsystem`에 최대 풀 크기 제한(`MaxPoolSize`)과 `Counter_PooledVFXInUse` Trace 카운터를 추가해 Unreal Insights의 Counters 패널에서 활성 개수가 실시간으로 오르내리는지 확인해 보세요.
4. `Shader Complexity` 뷰모드와 `stat scenerendering`을 열어 씬에서 가장 드로우콜이 많이 발생하는 정적 메시 그룹을 찾고, `HISM(Hierarchical Instanced Static Mesh)`으로 병합해 성능 변화를 측정해 보세요.

[◀ 이전: 15장. 멀티플레이어 네트워킹 기초](ch15-멀티플레이어네트워킹기초.md) | [📖 목차](00-목차.md) | [다음: 17장. 자동화 테스트와 패키징/배포 ▶](ch17-자동화테스트와패키징_배포.md)
