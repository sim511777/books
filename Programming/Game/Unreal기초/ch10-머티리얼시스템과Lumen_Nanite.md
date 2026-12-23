# 10장. 머티리얼 시스템과 Lumen, Nanite

[◀ 이전: 9장. UMG와 CommonUI 시스템](ch09-UMG와CommonUI시스템.md) | [📖 목차](00-목차.md) | [다음: 11장. Niagara 이펙트와 MetaSound 오디오 ▶](ch11-Niagara이펙트와MetaSound오디오.md)

---

Unreal Engine 5가 차세대 3D 엔진으로 자리 잡은 가장 큰 원동력은 물리 기반 렌더링(PBR) **머티리얼 시스템**, 가상화 지오메트리 **Nanite**, 그리고 실시간 글로벌 일루미네이션 **Lumen**입니다. 이번 장에서는 고품질 비주얼을 구현하는 핵심 원리와 함께, C++에서 **Material Instance Dynamic(MID)**을 활용해 런타임에 피격 플래시·은신·용해(Dissolve) 효과를 제어하는 방법, 그리고 Lumen·Nanite 실무 최적화 기준을 다룹니다.

---

## 10.1 PBR 머티리얼과 머티리얼 계층 구조

Unreal Engine의 머티리얼은 **물리 기반 렌더링(PBR, Physically Based Rendering)** 모델을 따릅니다. 조명 환경이 달라져도 재질이 일관되게 반응하도록 아래 주요 핀을 정의합니다.

| 입력 핀 | 범위 / 타입 | 역할 |
| --- | --- | --- |
| **Base Color** | `Linear RGB` | 빛의 영향을 받지 않는 순수 표면 색상 (Albedo) |
| **Metallic** | `0.0` ~ `1.0` | 비금속(`0`) vs 금속(`1`) 여부. 대부분 이진 값에 가깝게 사용 |
| **Specular** | `0.0` ~ `1.0` (기본 `0.5`) | 비금속 표면의 반사 강도 미세 조정 |
| **Roughness** | `0.0` ~ `1.0` | `0`은 거울처럼 매끄러움, `1`은 완전히 거칠고 확산된 반사 |
| **Normal** | `Tangent Space RGB` | 폴리곤을 늘리지 않고 미세한 요철을 표현 |
| **Emissive Color** | `HDR RGB` | 자체 발광 색상 (`1.0` 초과 값으로 Bloom 및 Lumen 간접광 생성) |
| **Ambient Occlusion** | `0.0` ~ `1.0` | 틈새나 구석에 들어오는 주변광 차폐 정도 |

### Master Material → Material Instance → MID 계층

실무에서는 모든 애셋마다 새로운 `Material`을 컴파일하지 않습니다. 셰이더 컴파일 시간과 VRAM 낭비가 극심해지기 때문입니다.

```mermaid
flowchart LR
    A["Master Material (M_Master_Prop)<br/>셰이더 그래프 원본"] --> B["Material Instance Constant (MI_Steel)<br/>에디터에서 파라미터만 변경 (컴파일 없음)"]
    A --> C["Material Instance Constant (MI_Wood)"]
    B --> D["Material Instance Dynamic (MID)<br/>C++/BP 런타임에 실시간 파라미터 변경"]
```

- **Master Material (`M_`)**: 파라미터(`ScalarParameter`, `VectorParameter`, `TextureSampleParameter2D`)와 `StaticSwitchParameter`로 범용 셰이더 구조를 설계합니다.
- **Material Instance Constant (`MI_`)**: 아티스트가 에디터에서 셰이더 재컴파일 없이 수치와 텍스처만 바꿉니다.
- **Material Instance Dynamic (`MID`)**: C++ 코드에서 피격 시 순간 발광, HP에 따른 방어막 균열, 디졸브 페이드아웃 등을 실시간 제어합니다.

---

## 10.2 C++ `UMaterialInstanceDynamic` 실전 제어

캐릭터가 적에게 피격되었을 때 0.15초 동안 붉은빛 Emissive 플래시를 주고 싶다면, `BeginPlay`에서 메시의 머티리얼 슬롯을 **MID로 한 번만 생성해 캐싱**하고, 피격 시에는 `SetScalarParameterValue`만 호출해야 합니다.

```cpp
// HitFlashComponent.h
#pragma once

#include "CoreMinimal.h"
#include "Components/ActorComponent.h"
#include "HitFlashComponent.generated.h"

class UMaterialInstanceDynamic;
class UMeshComponent;

UCLASS(ClassGroup = (Visual), meta = (BlueprintSpawnableComponent))
class MYACTIONGAME_API UHitFlashComponent : public UActorComponent
{
    GENERATED_BODY()

public:
    UHitFlashComponent();

    UFUNCTION(BlueprintCallable, Category = "HitFlash")
    void TriggerHitFlash(FLinearColor FlashColor = FLinearColor(1.0f, 0.2f, 0.1f, 1.0f));

protected:
    virtual void BeginPlay() override;
    virtual void TickComponent(float DeltaTime, ELevelTick TickType,
                               FActorComponentTickFunction* ThisTickFunction) override;

    UPROPERTY(EditDefaultsOnly, Category = "HitFlash")
    FName FlashIntensityParamName = TEXT("HitFlashIntensity");

    UPROPERTY(EditDefaultsOnly, Category = "HitFlash")
    FName FlashColorParamName = TEXT("HitFlashColor");

    UPROPERTY(EditDefaultsOnly, Category = "HitFlash", meta = (ClampMin = "0.05"))
    float FlashDuration = 0.2f;

private:
    UPROPERTY(Transient)
    TArray<TObjectPtr<UMaterialInstanceDynamic>> DynamicMaterials;

    float ElapsedFlashTime = 0.0f;
    bool bIsFlashing = false;
};
```

```cpp
// HitFlashComponent.cpp
#include "Components/HitFlashComponent.h"
#include "Components/MeshComponent.h"
#include "Materials/MaterialInstanceDynamic.h"

UHitFlashComponent::UHitFlashComponent()
{
    // 평소에는 Tick을 꺼 두어 CPU 비용 절약
    PrimaryComponentTick.bCanEverTick = true;
    PrimaryComponentTick.bStartWithTickEnabled = false;
}

void UHitFlashComponent::BeginPlay()
{
    Super::BeginPlay();

    AActor* Owner = GetOwner();
    if (!Owner)
    {
        return;
    }

    UMeshComponent* TargetMesh = Owner->FindComponentByClass<UMeshComponent>();
    if (!TargetMesh)
    {
        return;
    }

    const int32 NumMaterials = TargetMesh->GetNumMaterials();
    DynamicMaterials.Reserve(NumMaterials);

    for (int32 Index = 0; Index < NumMaterials; ++Index)
    {
        if (UMaterialInstanceDynamic* MID = TargetMesh->CreateAndSetMaterialInstanceDynamic(Index))
        {
            MID->SetScalarParameterValue(FlashIntensityParamName, 0.0f);
            DynamicMaterials.Add(MID);
        }
    }
}

void UHitFlashComponent::TriggerHitFlash(FLinearColor FlashColor)
{
    for (UMaterialInstanceDynamic* MID : DynamicMaterials)
    {
        if (MID)
        {
            MID->SetVectorParameterValue(FlashColorParamName, FlashColor);
            MID->SetScalarParameterValue(FlashIntensityParamName, 1.0f);
        }
    }

    ElapsedFlashTime = 0.0f;
    bIsFlashing = true;
    SetComponentTickEnabled(true);
}

void UHitFlashComponent::TickComponent(float DeltaTime, ELevelTick TickType,
                                       FActorComponentTickFunction* ThisTickFunction)
{
    Super::TickComponent(DeltaTime, TickType, ThisTickFunction);

    if (!bIsFlashing)
    {
        SetComponentTickEnabled(false);
        return;
    }

    ElapsedFlashTime += DeltaTime;
    const float Alpha = FMath::Clamp(ElapsedFlashTime / FlashDuration, 0.0f, 1.0f);
    const float Intensity = 1.0f - FMath::InterpEaseOut(0.0f, 1.0f, Alpha, 2.0f);

    for (UMaterialInstanceDynamic* MID : DynamicMaterials)
    {
        if (MID)
        {
            MID->SetScalarParameterValue(FlashIntensityParamName, Intensity);
        }
    }

    if (Alpha >= 1.0f)
    {
        bIsFlashing = false;
        SetComponentTickEnabled(false);
    }
}
```

> [!TIP]
> **Custom Primitive Data(CPD) 활용**  
> 월드에 수백~수천 개 배치된 프롭/적마다 MID를 개별 생성하면 드로우 콜 배칭(Dynamic Instancing)이 깨집니다. **단순한 색상이나 스칼라 값 몇 개만 바꾼다면** 머티리얼 노드의 `PerInstanceCustomData` / `SetCustomPrimitiveDataFloat`를 사용해 단일 머티리얼 인스턴스를 유지하면서도 오브젝트별로 다른 값을 렌더링할 수 있습니다.

---

## 10.3 Material Parameter Collection (MPC)

특정 액터가 아니라 **월드 전체의 머티리얼**을 한 번에 제어해야 할 때는 **Material Parameter Collection(`UMaterialParameterCollection`)**을 사용합니다.

- 예: 플레이어가 스캔 펄스(Radar Pulse)를 발동할 때 플레이어 위치(`PlayerWorldPos`)와 반경(`PulseRadius`)을 모든 지형·건물 머티리얼에 동시에 전달.
- 예: 낮/밤 전환이나 비가 올 때 전 세계 표면의 젖음 강도(`GlobalWetness`)를 일괄 조절.

```cpp
// WeatherManager.cpp — MPC 파라미터로 전역 젖음 효과 제어
#include "Kismet/KismetMaterialLibrary.h"

void AWeatherManager::SetGlobalWetness(UMaterialParameterCollection* WeatherMPC, float Wetness)
{
    if (!WeatherMPC)
    {
        return;
    }

    const float ClampedWetness = FMath::Clamp(Wetness, 0.0f, 1.0f);
    UKismetMaterialLibrary::SetScalarParameterValue(
        GetWorld(),
        WeatherMPC,
        FName(TEXT("GlobalWetness")),
        ClampedWetness
    );
}
```

---

## 10.4 Nanite 가상화 지오메트리

**Nanite**는 수백만~수천만 폴리곤의 영화급 3D 모델을 수동 LOD 제작 없이 실시간으로 렌더링하는 가상화 지오메트리(Virtualized Geometry) 시스템입니다.

### Nanite의 동작 원리
1. Static Mesh를 **클러스터(Cluster)** 단위의 계층적 트리로 분할합니다.
2. 매 프레임 카메라 거리와 화면 픽셀 크기에 맞춰 필요한 해상도의 클러스터만 GPU가 **컬링(Visibility Buffer)**하고 스트리밍합니다.
3. 결과적으로 화면의 픽셀 수에 비례하는 일정한 지오메트리 비용만 발생합니다.

### Nanite 적용 기준과 주의사항

| 구분 | Nanite 적합 | Nanite 비적합 / 주의 |
| --- | --- | --- |
| 지형·건축물·바위·폐허 프롭 | **매우 적합** | - |
| 불투명(`Opaque`), `Masked` 머티리얼 | **적합** (UE 5.4+에서 Masked 성능 대폭 개선) | `Translucent`(반투명) 머티리얼은 Nanite 미지원 |
| 잎사귀가 많은 나무/식생 | 조건부 적합 (`Preserve Area` 확인) | 얇은 알파 카드가 과도하면 오클루전/오버드로우 증가 가능 |
| 스켈레탈 메시 | UE 5.5+ 실험/제한적 지원 | 일반 프로젝트에서는 기존 LOD 파이프라인 권장 |

> [!WARNING]
> **Virtual Shadow Maps(VSM)와 World Position Offset(WPO)**  
> Nanite 메시가 **바람에 흔들리는 WPO**를 사용하면 매 프레임 그림자 캐시를 무효화해 GPU 성능이 크게 저하될 수 있습니다. 머티리얼 디테일에서 `World Position Offset Disable Distance`를 설정해 원거리에서는 WPO를 끄세요.

---

## 10.5 Lumen 실시간 글로벌 일루미네이션 및 반사

**Lumen**은 라이트맵을 베이킹하지 않고도 간접광(Diffuse GI)과 반사(Reflections)를 동적으로 계산하는 시스템입니다.

### Software Ray Tracing vs Hardware Ray Tracing

- **Software Ray Tracing (기본)**: Mesh Distance Fields와 **Lumen Scene Card**를 이용해 RTX가 아닌 GPU나 콘솔에서도 동작합니다. 실내/건축물은 벽 두께가 충분해야 빛 새기(Light Leak) 현상이 줄어듭니다.
- **Hardware Ray Tracing**: GPU의 RT 코어를 활용해 정밀한 삼각형 교차 검사를 수행합니다. 거울처럼 매끄러운 금속 반사, 얇은 파이프, 복잡한 스켈레탈 메시 그림자 품질이 크게 향상됩니다.

### 실무 콘솔 변수 및 디버깅 팁

| 콘솔 명령어 | 용도 |
| --- | --- |
| `r.Lumen.Visualize.Overview` | Lumen Scene(간접광이 실제로 보는 장면)과 Surface Cache 상태 확인 |
| `r.Nanite.Visualize.Clusters` | Nanite 클러스터 분할 밀도 시각화 |
| `r.Nanite.Visualize.Overdraw` | 지오메트리 오버드로우 병목 지점 확인 |
| `stat gpu` | BasePass, ShadowDepths, Lumen GI, Reflections별 GPU ms 측정 |

> [!NOTE]
> **Post Process Volume에서 Lumen 제어**  
> 실내에서 햇빛이 너무 어둡거나 어두운 공간으로 이동할 때 눈부심이 과하다면 Lumen 자체를 망가뜨리는 높은 Emissive를 넣기보다 **Auto Exposure(Min/Max EV100)** 범위와 **Lumen Final Gather Quality**를 먼저 조정하세요.

---

## 요약

- 머티리얼은 **Master Material → Material Instance → MID** 계층으로 관리해 셰이더 컴파일과 메모리를 절약합니다.
- 런타임 시각 효과는 `BeginPlay`에서 **MID를 캐싱**하고 필요할 때만 파라미터를 갱신하며, Tick은 효과가 진행되는 동안에만 켭니다.
- 다수의 오브젝트에는 **Custom Primitive Data(CPD)**, 전역 효과에는 **Material Parameter Collection(MPC)**을 선택하세요.
- **Nanite**는 불투명 정적 메시의 폴리곤 한계를 없애 주지만 `Translucent` 제한과 WPO 그림자 비용을 유의해야 합니다.
- **Lumen**은 동적 GI와 반사를 제공하며, `Lumen Overview` 뷰 모드와 `stat gpu`로 품질과 성능을 균형 있게 튜닝합니다.

---

## 연습문제

1. `Emissive Color`에 `HitFlashColor * HitFlashIntensity`가 곱해진 `M_Master_Character` 머티리얼을 만들고, 캐릭터에 `UHitFlashComponent`를 부착해 키 입력이나 피격 시 0.2초 플래시 효과를 구현하세요.
2. **Material Parameter Collection(`MPC_WorldFX`)**을 생성하고, C++ 액터에서 3초 주기로 `GlobalWetness`를 `0.0 ↔ 1.0`으로 보간해 바닥 머티리얼의 `Roughness`가 변하도록 구성하세요.
3. 고폴리곤 Static Mesh에 Nanite를 활성화한 뒤 `r.Nanite.Visualize.Clusters`와 `r.Nanite.Visualize.Overdraw` 뷰 모드로 결과를 비교하세요.
4. `Post Process Volume`에서 Lumen GI와 Reflections 품질을 조절하며 `stat gpu`의 GPU 프레임 시간 변화를 기록하고, 60fps 목표(16.6ms) 기준의 적정 설정을 정리하세요.

---

[◀ 이전: 9장. UMG와 CommonUI 시스템](ch09-UMG와CommonUI시스템.md) | [📖 목차](00-목차.md) | [다음: 11장. Niagara 이펙트와 MetaSound 오디오 ▶](ch11-Niagara이펙트와MetaSound오디오.md)
