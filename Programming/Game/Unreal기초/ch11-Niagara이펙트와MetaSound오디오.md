# 11장. Niagara 이펙트와 MetaSound 오디오

[◀ 이전: 10장. 머티리얼 시스템과 Lumen, Nanite](ch10-머티리얼시스템과Lumen_Nanite.md) | [📖 목차](00-목차.md) | [다음: 12장. AI: Behavior Tree와 EQS, StateTree ▶](ch12-AI_BehaviorTree와EQS_StateTree.md)

---

타격감과 몰입감을 완성하는 마지막 두 축은 **시각 이펙트(VFX)**와 **사운드(Audio)**입니다. Unreal Engine 5는 레거시 Cascade와 Sound Cue를 대체하는 차세대 노드 기반 시스템인 **Niagara**와 **MetaSound**를 제공합니다. 두 시스템 모두 그래프 기반으로 높은 확장성을 제공하며, C++에서 **파라미터를 실시간으로 주입**해 게임플레이 상태에 살아 숨 쉬듯 반응하게 만들 수 있습니다.

---

## 11.1 Niagara VFX 아키텍처

**Niagara**는 단일 파티클 방출을 넘어 GPU 시뮬레이션, 물리 충돌, 스켈레탈 메시 샘플링, 심지어 다른 시스템으로 이벤트를 전달하는 통합 VFX 플랫폼입니다.

```mermaid
flowchart TB
    S["Niagara System (NS_)<br/>여러 이미터를 묶은 최상위 자산"]
    S --> E1["Emitter: Sparks (NE_)<br/>GPU Sim / 탄력 충돌"]
    S --> E2["Emitter: Smoke (NE_)<br/>CPU Sim / 서서히 확산"]
    S --> E3["Emitter: Shockwave Ring<br/>Mesh Renderer"]
    U["User Parameters<br/>(C++/BP에서 주입: ImpactNormal, Scale, Color)"] --> S
```

### 이미터의 4단계 생명주기 스택

| 단계 | 실행 빈도 | 주요 모듈 예시 |
| --- | --- | --- |
| **System / Emitter Spawn** | 시작 시 1회 | 초기 시드, 버스트 수량 결정 |
| **System / Emitter Update** | 매 프레임 (이미터 단위) | `Spawn Rate`, `Spawn Burst Instantaneous` |
| **Particle Spawn** | 파티클 생성 시 1회 | 초기 위치, 속도, 크기, 색상, 수명 |
| **Particle Update** | 매 프레임 (파티클 단위) | 중력, 드래그, 충돌(`Collision`), 알파 페이드아웃 |

> [!TIP]
> **CPU Sim vs GPU Sim 선택 기준**  
> 수백~수만 개의 스파크·비·눈·불꽃은 **GPU Compute Sim**이 압도적으로 빠릅니다. 단, GPU Sim은 **Fixed Bounds**를 수동으로 지정해야 카메라 컬링으로 이펙트가 갑자기 사라지는 현상을 막을 수 있으며, 블루프린트/C++로의 콜백(`Export Particle Data`)은 CPU Sim이 유리합니다.

---

## 11.2 C++에서 Niagara 스폰 및 User Parameter 제어

`Project.Build.cs`에 `"Niagara"` 모듈을 추가합니다.

```csharp
// MyActionGame.Build.cs
PublicDependencyModuleNames.AddRange(new string[]
{
    "Core",
    "CoreUObject",
    "Engine",
    "Niagara"
});
```

### 실전 예제: 타격 표면 방향과 세기에 반응하는 임팩트 VFX

```cpp
// ImpactFXComponent.h
#pragma once

#include "CoreMinimal.h"
#include "Components/ActorComponent.h"
#include "ImpactFXComponent.generated.h"

class UNiagaraSystem;
class UNiagaraComponent;

UCLASS(ClassGroup = (FX), meta = (BlueprintSpawnableComponent))
class MYACTIONGAME_API UImpactFXComponent : public UActorComponent
{
    GENERATED_BODY()

public:
    UFUNCTION(BlueprintCallable, Category = "FX")
    void SpawnImpactEffect(const FVector& Location, const FVector& Normal, float Intensity, FLinearColor TintColor);

protected:
    UPROPERTY(EditDefaultsOnly, Category = "FX")
    TObjectPtr<UNiagaraSystem> ImpactNiagaraSystem = nullptr;
};
```

```cpp
// ImpactFXComponent.cpp
#include "Components/ImpactFXComponent.h"
#include "NiagaraFunctionLibrary.h"
#include "NiagaraComponent.h"

void UImpactFXComponent::SpawnImpactEffect(
    const FVector& Location,
    const FVector& Normal,
    float Intensity,
    FLinearColor TintColor)
{
    if (!ImpactNiagaraSystem)
    {
        return;
    }

    const FRotator SpawnRotation = Normal.Rotation();

    // AutoDestroy = true, AutoActivate = false 로 생성해 파라미터 주입 후 활성화
    UNiagaraComponent* NiagaraComp = UNiagaraFunctionLibrary::SpawnSystemAtLocation(
        GetWorld(),
        ImpactNiagaraSystem,
        Location,
        SpawnRotation,
        FVector(1.0f),
        true,
        false,
        ENCPoolMethod::AutoRelease
    );

    if (!NiagaraComp)
    {
        return;
    }

    // Niagara 시스템에 노출된 User.* 파라미터 주입
    NiagaraComp->SetVariableFloat(FName(TEXT("User.Intensity")), FMath::Clamp(Intensity, 0.2f, 3.0f));
    NiagaraComp->SetVariableLinearColor(FName(TEXT("User.TintColor")), TintColor);
    NiagaraComp->SetVariableVec3(FName(TEXT("User.SurfaceNormal")), Normal.GetSafeNormal());

    NiagaraComp->Activate(true);
}
```

> [!IMPORTANT]
> **풀링(`ENCPoolMethod::AutoRelease`)과 파라미터 초기화**  
> 총알 타격, 발자국 먼지처럼 빈번하게 스폰되는 Niagara 이펙트는 **`ENCPoolMethod::AutoRelease`**를 사용해 컴포넌트 생성/GC 비용을 없애세요. 단, 풀에서 재사용된 컴포넌트는 이전 호출의 `User.*` 파라미터가 남아 있을 수 있으므로 **반드시 `AutoActivate = false`로 꺼낸 뒤 모든 파라미터를 다시 설정하고 `Activate(true)`를 호출**하세요.

---

## 11.3 MetaSound 오디오 아키텍처

**MetaSound**는 UE5의 고성능 오디오 DSP 그래프 시스템으로, 기존 **Sound Cue**보다 CPU 효율이 높고 **오디오 샘플 단위의 정확도(Sample-Accurate)**로 사운드를 합성·믹싱할 수 있습니다.

### MetaSound Source의 핵심 구성

- **Input Parameters (`Trigger`, `Float`, `Int32`, `Bool`, `Wave Asset`)**: C++ 또는 블루프린트에서 오디오 그래프로 전달되는 실시간 값.
- **Wave Player**: 오디오 파일(`USoundWave`) 재생. 루프 구간, 피치, 시작 오프셋 제어.
- **Trigger Counter / Random Get**: 발소리나 총소리처럼 반복 재생되는 사운드의 바리에이션을 무작위로 선택해 기계적인 반복감(Machine-Gun Effect) 제거.
- **Envelope / Filter / Biquad**: 속도나 체력 상태에 따라 로우패스 필터(Low-Pass Filter)를 걸어 먹먹한 수중/부상 효과 연출.
- **Output (`On Finished` + `Out Mono/Stereo`)**: 재생 종료 신호를 엔진에 전달해 보이스(Voice)를 반환.

### Sound Attenuation과 Sound Concurrency

3D 게임에서 수십 명의 적이 동시에 총을 쏘면 오디오 채널이 포화되고 믹싱이 뭉개집니다.

| 자산 | 역할 | 실무 설정 팁 |
| --- | --- | --- |
| **Sound Attenuation** (`USoundAttenuation`) | 거리별 감쇠, 공간화(Spatialization), 오클루전 | 발소리 15m, 총성 80m 등 소스 성격에 맞춰 Inner/Falloff 반경 설계 |
| **Sound Concurrency** (`USoundConcurrency`) | 동일 사운드의 동시 재생 수 제한 | `Max Count = 4`, `Resolution Rule = Stop Quietest` 권장 |
| **Sound Class & Sound Mix** | 카테고리별 볼륨 조절(BGM, SFX, Voice, UI) | 옵션 메뉴 볼륨 슬라이더와 연동 |

---

## 11.4 C++에서 MetaSound 재생 및 실시간 파라미터 전송

UE 5.4+에서는 **`UAudioParameterControllerInterface`**를 통해 `UAudioComponent`가 재생 중인 MetaSound 그래프에 `Float`, `Int32`, `Bool`, `Trigger` 파라미터를 직접 보낼 수 있습니다.

```cpp
// EngineAudioComponent.h
#pragma once

#include "CoreMinimal.h"
#include "Components/ActorComponent.h"
#include "EngineAudioComponent.generated.h"

class UAudioComponent;
class USoundBase;

UCLASS(ClassGroup = (Audio), meta = (BlueprintSpawnableComponent))
class MYACTIONGAME_API UEngineAudioComponent : public UActorComponent
{
    GENERATED_BODY()

public:
    UFUNCTION(BlueprintCallable, Category = "Audio")
    void StartEngineSound();

    UFUNCTION(BlueprintCallable, Category = "Audio")
    void UpdateEngineRPM(float NormalizedRPM);

    UFUNCTION(BlueprintCallable, Category = "Audio")
    void TriggerBackfire();

protected:
    UPROPERTY(EditDefaultsOnly, Category = "Audio")
    TObjectPtr<USoundBase> EngineMetaSound = nullptr;

    UPROPERTY(Transient)
    TObjectPtr<UAudioComponent> AudioComponent = nullptr;
};
```

```cpp
// EngineAudioComponent.cpp
#include "Components/EngineAudioComponent.h"
#include "Components/AudioComponent.h"
#include "Kismet/GameplayStatics.h"

void UEngineAudioComponent::StartEngineSound()
{
    if (!EngineMetaSound || !GetOwner())
    {
        return;
    }

    if (!AudioComponent)
    {
        AudioComponent = UGameplayStatics::SpawnSoundAttached(
            EngineMetaSound,
            GetOwner()->GetRootComponent(),
            NAME_None,
            FVector::ZeroVector,
            EAttachLocation::SnapToTarget,
            true
        );
    }

    if (AudioComponent && !AudioComponent->IsPlaying())
    {
        AudioComponent->Play();
    }
}

void UEngineAudioComponent::UpdateEngineRPM(float NormalizedRPM)
{
    if (!AudioComponent || !AudioComponent->IsPlaying())
    {
        return;
    }

    // MetaSound 그래프의 Float 입력 파라미터 "RPM" 갱신
    AudioComponent->SetFloatParameter(FName(TEXT("RPM")), FMath::Clamp(NormalizedRPM, 0.0f, 1.0f));
}

void UEngineAudioComponent::TriggerBackfire()
{
    if (!AudioComponent || !AudioComponent->IsPlaying())
    {
        return;
    }

    // MetaSound 그래프의 Trigger 입력 파라미터 "Backfire" 발화
    AudioComponent->SetTriggerParameter(FName(TEXT("Backfire")));
}
```

> [!NOTE]
> **MetaSound 종료 처리(`OnFinished`)**  
> 단발성 MetaSound(총성, 폭발)에서 **`On Finished`** 출력 핀을 연결하지 않으면 오디오 컴포넌트가 계속 살아 있는 것으로 간주되어 보이스(Voice) 누수가 발생합니다. 루프 사운드가 아니라면 반드시 `Wave Player -> On Finished`를 그래프 최종 `On Finished`에 연결하세요.

---

## 11.5 VFX와 오디오 동기화 패턴 (AnimNotify & Combat)

실무에서는 공격 타격, 폭발, 발소리처럼 **VFX + Audio + Camera Shake**가 항상 한 세트로 묶여 실행됩니다. 이를 개별 컴포넌트마다 따로 호출하면 누락되기 쉬우므로 **`UDataAsset` 기반의 이펙트 번들**로 묶어 관리하는 것이 좋습니다.

```cpp
// SurfaceImpactData.h — 물리 재질(EPhysicalSurface)별 VFX/SFX 매핑 데이터
#pragma once

#include "CoreMinimal.h"
#include "Engine/DataAsset.h"
#include "Chaos/ChaosEngineInterface.h"
#include "SurfaceImpactData.generated.h"

class UNiagaraSystem;
class USoundBase;

USTRUCT(BlueprintType)
struct FSurfaceFXEntry
{
    GENERATED_BODY()

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly)
    TObjectPtr<UNiagaraSystem> ImpactVFX = nullptr;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly)
    TObjectPtr<USoundBase> ImpactSFX = nullptr;
};

UCLASS(BlueprintType)
class MYACTIONGAME_API USurfaceImpactData : public UDataAsset
{
    GENERATED_BODY()

public:
    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly)
    TMap<TEnumAsByte<EPhysicalSurface>, FSurfaceFXEntry> SurfaceMap;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly)
    FSurfaceFXEntry DefaultEntry;
};
```

라인 트레이스 결과(`FHitResult`)의 `PhysMaterial->SurfaceType`을 키로 `USurfaceImpactData`를 조회하면 **흙, 나무, 금속, 콘크리트**마다 서로 다른 스파크·먼지 Niagara 이펙트와 MetaSound 타격음을 코드 수정 없이 깔끔하게 재생할 수 있습니다.

### 자주 발생하는 실수와 해결 방법

| 증상 | 원인 | 해결책 |
| --- | --- | --- |
| 특정 각도에서 Niagara 이펙트가 사라짐 | GPU Sim의 바운딩 박스가 너무 작아 프러스텀 컬링됨 | Emitter Properties에서 `Calculate Bounds Mode`를 `Fixed`로 두고 넉넉히 설정 |
| 풀링된 Niagara의 색상이 이전과 섞여 나옴 | `AutoActivate = true` 상태로 스폰해 이전 파라미터로 1프레임 방출 | `AutoActivate = false`로 스폰 → 파라미터 덮어쓰기 → `Activate(true)` |
| MetaSound가 소리가 끝난 뒤에도 메모리를 점유 | `On Finished` 트리거 미연결 | 그래프의 `On Finished` 출력에 종료 신호 연결 |
| 총격전 중 소리가 찢어지거나 끊김 | 동시 재생 수 제한(Concurrency) 미설정 | `Sound Concurrency` 자산 생성 후 `Max Count`와 `Stop Quietest` 지정 |

---

## 요약

- **Niagara**는 `System → Emitter → Particle` 계층과 4단계 스택(Spawn/Update)으로 구성되며, 대량 파티클에는 **GPU Sim + Fixed Bounds**가 효과적입니다.
- C++에서는 `UNiagaraFunctionLibrary::SpawnSystemAtLocation`과 **`ENCPoolMethod::AutoRelease`**, `User.*` 파라미터 주입을 조합해 고성능 동적 VFX를 구현합니다.
- **MetaSound**는 오디오 샘플 단위 정밀도를 제공하며 `SetFloatParameter`, `SetTriggerParameter`로 게임 상태에 반응하는 인터랙티브 사운드를 만듭니다.
- **Physical Surface 기반 DataAsset**으로 재질별 Niagara + MetaSound를 한 번에 매핑하면 유지보수성과 확장성이 크게 향상됩니다.

---

## 연습문제

1. `User.Intensity`(Float)와 `User.TintColor`(Linear Color)를 받아 파티클 크기·속도·색상이 변하는 `NS_Impact` Niagara 시스템을 만들고, `UImpactFXComponent`로 스폰해 보세요.
2. `Random Get`과 `Wave Player` 3개를 사용해 반복 재생 시 매번 다른 피치(`0.92 ~ 1.08`)와 음원으로 재생되는 **발소리 MetaSound(`MS_Footstep`)**를 제작하세요.
3. `UEngineAudioComponent`와 연동되는 **엔진 루프 MetaSound**를 만들고, `RPM`(`0.0 ~ 1.0`) 파라미터가 `Map Range` 노드를 거쳐 `Pitch Shift`와 `Low-Pass Filter` 컷오프 주파수에 반영되게 구성하세요.
4. `USurfaceImpactData`에 `Metal`, `Wood`, `Concrete` 표면 매핑을 추가하고, 7장의 라인 트레이스 결과에 따라 알맞은 VFX와 SFX가 동시에 재생되도록 통합하세요.

---

[◀ 이전: 10장. 머티리얼 시스템과 Lumen, Nanite](ch10-머티리얼시스템과Lumen_Nanite.md) | [📖 목차](00-목차.md) | [다음: 12장. AI: Behavior Tree와 EQS, StateTree ▶](ch12-AI_BehaviorTree와EQS_StateTree.md)
