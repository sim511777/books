# 15장. 셰이더 기초와 URP 파이프라인

[◀ 이전: 14장. 저장 시스템과 데이터 직렬화](ch14-저장시스템과데이터직렬화.md) | [📖 목차](00-목차.md) | [다음: 16장. 성능 최적화와 Profiler 실전 ▶](ch16-성능최적화와Profiler실전.md)

---

게임의 시각적 개성을 결정짓는 마지막 퍼즐은 **렌더링 파이프라인과 셰이더**입니다. Unity 6 LTS에서는 **URP(Universal Render Pipeline)**가 2D·모바일·PC·콘솔을 아우르는 기본 파이프라인으로 자리 잡았으며, **Render Graph**가 기본 활성화되어 렌더 패스 메모리와 대역폭을 효율적으로 관리합니다.

이번 장에서는 URP의 구조와 렌더링 단계를 이해하고, **HLSL 기반 URP 셰이더 코드**를 직접 작성하는 법, **Shader Graph** 활용 기준, 그리고 C#에서 **`MaterialPropertyBlock`**과 **Volume(포스트 프로세싱)**을 최적화해 제어하는 패턴까지 다룹니다.

---

## 15.1 URP(Universal Render Pipeline) 구조 이해

Unity는 세 가지 렌더 파이프라인을 제공합니다.

| 파이프라인 | 주 대상 | 특징 |
| --- | --- | --- |
| Built-in RP | 레거시 유지보수 프로젝트 | 확장성 제한, 신규 기능 추가 중단 |
| **URP (Unity 6 기본)** | 2D/3D, 모바일, 인디~중규모 PC/콘솔 | Single-pass Forward(+), SRP Batcher, Shader Graph 완벽 지원 |
| HDRP | 하이엔드 PC/콘솔 실사 그래픽 | 물리 기반 볼류메트릭·고급 전역 조명, 사양 요구치 높음 |

### URP 한 프레임의 렌더링 흐름

```mermaid
flowchart LR
    Cull["Culling<br/>카메라 절두체 밖 제거"] --> Shadow["Shadow Caster Pass<br/>그림자 맵 생성"]
    Shadow --> Opaque["Opaque Pass<br/>앞→뒤 정렬 (Overdraw 감소)"]
    Opaque --> Sky["Skybox Pass"]
    Sky --> Trans["Transparent Pass<br/>뒤→앞 정렬 (알파 블렌딩)"]
    Trans --> Post["Post-Processing<br/>Bloom / Tone Mapping / Color"]
    Post --> UI["Overlay UI & Present"]
```

실무에서 반드시 확인해야 하는 URP Asset 핵심 설정은 다음과 같습니다.

- **Rendering Path**: `Forward` (모바일 기본) 또는 `Forward+` (다수의 실시간 라이트가 있는 3D 씬 권장)
- **SRP Batcher**: 기본 **활성화** — 같은 셰이더 변형을 사용하는 머티리얼의 GPU 상수 버퍼 갱신 비용을 크게 절감
- **Depth Texture / Opaque Texture**: 물, 왜곡, 외곽선 셰이더에서만 켜십시오. 켜는 순간 모바일 메모리 대역폭 비용이 발생합니다.
- **HDR**: Bloom 등 포스트 프로세싱을 정확히 쓰려면 활성화합니다.

---

## 15.2 URP HLSL 셰이더 작성 기초

URP는 구형 CG(`#include "UnityCG.cginc"`) 대신 **HLSL(`HLSLPROGRAM`)**과 URP 코어 라이브러리를 사용합니다. 아래는 **SRP Batcher와 완벽하게 호환**되면서 피격 플래시(Hit Flash)와 림 라이트(Rim Light)를 지원하는 실무형 언릿/하프램버트 셰이더입니다.

```hlsl
Shader "Custom/URP/HitFlashRim"
{
    Properties
    {
        [MainTexture] _BaseMap ("Base Map", 2D) = "white" {}
        [MainColor] _BaseColor ("Base Color", Color) = (1, 1, 1, 1)
        _RimColor ("Rim Color", Color) = (0.2, 0.8, 1.0, 1.0)
        _RimPower ("Rim Power", Range(0.5, 8.0)) = 3.0
        _FlashColor ("Flash Color", Color) = (1, 1, 1, 1)
        _FlashAmount ("Flash Amount", Range(0.0, 1.0)) = 0.0
    }

    SubShader
    {
        Tags
        {
            "RenderType" = "Opaque"
            "RenderPipeline" = "UniversalPipeline"
            "Queue" = "Geometry"
        }

        Pass
        {
            Name "ForwardLit"
            Tags { "LightMode" = "UniversalForward" }

            HLSLPROGRAM
            #pragma vertex vert
            #pragma fragment frag

            #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Core.hlsl"
            #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Lighting.hlsl"

            struct Attributes
            {
                float4 positionOS : POSITION;
                float3 normalOS   : NORMAL;
                float2 uv         : TEXCOORD0;
            };

            struct Varyings
            {
                float4 positionCS : SV_POSITION;
                float3 positionWS : TEXCOORD0;
                float3 normalWS   : TEXCOORD1;
                float2 uv         : TEXCOORD2;
            };

            TEXTURE2D(_BaseMap);
            SAMPLER(sampler_BaseMap);

            // SRP Batcher 호환을 위해 모든 머티리얼 프로퍼티를 UnityPerMaterial CBUFFER에 배치한다.
            CBUFFER_START(UnityPerMaterial)
                float4 _BaseMap_ST;
                half4 _BaseColor;
                half4 _RimColor;
                half _RimPower;
                half4 _FlashColor;
                half _FlashAmount;
            CBUFFER_END

            Varyings vert(Attributes input)
            {
                Varyings output;
                VertexPositionInputs posInputs = GetVertexPositionInputs(input.positionOS.xyz);
                VertexNormalInputs normalInputs = GetVertexNormalInputs(input.normalOS);

                output.positionCS = posInputs.positionCS;
                output.positionWS = posInputs.positionWS;
                output.normalWS = normalInputs.normalWS;
                output.uv = TRANSFORM_TEX(input.uv, _BaseMap);
                return output;
            }

            half4 frag(Varyings input) : SV_Target
            {
                half4 texColor = SAMPLE_TEXTURE2D(_BaseMap, sampler_BaseMap, input.uv) * _BaseColor;

                // 메인 디렉셔널 라이트 기반 하프램버트(부드러운 음영)
                Light mainLight = GetMainLight();
                half3 normalWS = normalize(input.normalWS);
                half ndl = dot(normalWS, mainLight.direction) * 0.5h + 0.5h;
                half3 litColor = texColor.rgb * (mainLight.color * ndl + unity_AmbientSky.rgb * 0.35h);

                // 시선 벡터 기반 프레넬 림 라이트
                half3 viewDirWS = normalize(GetWorldSpaceViewDir(input.positionWS));
                half rim = pow(saturate(1.0h - dot(normalWS, viewDirWS)), _RimPower);
                litColor += _RimColor.rgb * rim;

                // 피격 플래시 혼합
                half3 finalColor = lerp(litColor, _FlashColor.rgb, _FlashAmount);
                return half4(finalColor, 1.0h);
            }
            ENDHLSL
        }
    }
}
```

### 꼭 기억할 HLSL 규칙

- **`CBUFFER_START(UnityPerMaterial)`**: 프로퍼티가 하나라도 이 블록 밖에 있으면 SRP Batcher 호환성이 깨져 Frame Debugger에서 `SRP Batcher: Not Compatible` 경고가 뜹니다.
- **`half` vs `float`**: 월드 좌표(`positionWS`, `positionCS`)는 정밀도를 위해 `float`을 쓰고, 색상·노멀·라이팅 연산은 모바일 GPU 성능에 유리한 `half`를 우선 사용합니다.
- **Shader 변형(Variant) 폭발 주의**: `#pragma multi_compile` 키워드를 무분별하게 추가하면 빌드 시간과 메모리가 기하급수적으로 늘어납니다. 머티리얼별로만 켜지는 기능은 `shader_feature_local`을 사용하세요.

---

## 15.3 Shader Graph를 선택해야 할 때 vs HLSL 코드

| 상황 | Shader Graph 추천 | HLSL 직접 작성 추천 |
| --- | --- | --- |
| 디졸브, 물결, 홀로그램, 카툰 연출 | 시각적 노드 프리뷰로 빠른 이터레이션 | 단순·고속 연산이 필요할 때 |
| 팀 내 테크니컬 아티스트(TA) 협업 | 아트 직군이 직접 수정·튜닝 가능 | Git diff 코드 리뷰 및 재사용 라이브러리화 |
| 커스텀 렌더 패스 / 특수 라이팅 모델 | 제한적 (Custom Function 노드 병행) | 완벽한 제어 가능 |

Shader Graph를 쓸 때도 **`MaterialPropertyBlock`이나 `SRP Batcher`의 규칙**은 동일하게 적용됩니다. Graph Inspector의 `Precision`을 기본 `Half`로 두면 모바일 GPU의 ALU 부하를 손쉽게 낮출 수 있습니다.

---

## 15.4 C#에서 머티리얼 파라미터 안전하게 제어하기

`renderer.material.SetFloat(...)`을 호출하면 **머티리얼 인스턴스가 복제(Instantiate)**되어 메모리 누수와 드로우 콜 증가의 원인이 됩니다. 런타임에 수십~수백 개의 오브젝트 값을 개별 제어할 때는 **프로퍼티 ID 캐싱**과 함께 `MaterialPropertyBlock` 또는 풀링된 공유 머티리얼을 사용합니다.

> **주의 (URP & SRP Batcher)**: `MaterialPropertyBlock`은 전통적인 배칭에서는 유리하지만, **SRP Batcher는 `MaterialPropertyBlock`이 설정된 렌더러를 배칭 대상에서 제외**합니다. 소수의 캐릭터 피격 플래시는 `MaterialPropertyBlock`으로도 문제없지만, 수백 개의 오브젝트라면 **Shader의 인스턴싱/UV 데이터 또는 `sharedMaterial` 풀링**을 Profiler로 비교해 선택하십시오.

```csharp
using UnityEngine;

[RequireComponent(typeof(Renderer))]
public sealed class HitFlashController : MonoBehaviour
{
    private static readonly int FlashAmountId = Shader.PropertyToID("_FlashAmount");
    private static readonly int FlashColorId = Shader.PropertyToID("_FlashColor");

    [SerializeField] private float flashDuration = 0.14f;
    [SerializeField] private Color defaultFlashColor = Color.white;

    private Renderer _renderer;
    private MaterialPropertyBlock _mpb;
    private float _remaining;

    private void Awake()
    {
        _renderer = GetComponent<Renderer>();
        _mpb = new MaterialPropertyBlock();
    }

    public void TriggerFlash(Color? overrideColor = null)
    {
        _remaining = flashDuration;
        _renderer.GetPropertyBlock(_mpb);
        _mpb.SetColor(FlashColorId, overrideColor ?? defaultFlashColor);
        _mpb.SetFloat(FlashAmountId, 1f);
        _renderer.SetPropertyBlock(_mpb);
    }

    private void Update()
    {
        if (_remaining <= 0f) return;

        _remaining -= Time.deltaTime;
        float t = Mathf.Clamp01(_remaining / flashDuration);

        _renderer.GetPropertyBlock(_mpb);
        _mpb.SetFloat(FlashAmountId, t);
        _renderer.SetPropertyBlock(_mpb);
    }
}
```

### URP Volume(포스트 프로세싱) 핵심 운용 원칙

- **Global Volume**: 씬 전체 기본 톤(ACES Tonemapping, Color Adjustments, Bloom)을 담당합니다.
- **Local Volume**: 동굴, 수중, 독 안개 구역처럼 특정 콜라이더 내부에 들어섰을 때 `Blend Distance`를 두고 부드럽게 전환합니다.
- **Bloom 임계값(`Threshold`)**: `0.9` 이하로 낮추면 흰색 UI나 일반 벽면까지 번집니다. `1.0 ~ 1.2` 이상으로 두고 Emissive 머티리얼만 발광하게 만드세요.
- **런타임 가중치 제어**: 피격 시 화면 가장자리 붉은 비네트(Vignette) 효과를 줄 때는 새 Profile을 복제하지 말고 Volume의 `weight`(`0f ~ 1f`)를 보간하는 것이 가장 가볍습니다.

---

## 요약

- Unity 6의 기본 렌더 파이프라인 **URP**는 `Culling → Shadow → Opaque → Skybox → Transparent → Post-Processing` 순으로 한 프레임을 그립니다.
- URP용 HLSL 셰이더에서는 모든 머티리얼 프로퍼티를 **`CBUFFER_START(UnityPerMaterial)`** 블록 안에 배치해야 SRP Batcher 최적화가 작동합니다.
- 빠른 아트 이터레이션에는 **Shader Graph**, 특수 제어와 엄격한 코드 리뷰가 필요한 곳에는 **HLSL**을 선택합니다.
- 런타임 파라미터 제어 시 `Shader.PropertyToID()`로 해시 ID를 캐싱하고, `renderer.material` 남용으로 인한 머티리얼 복제를 피합니다.

## 연습문제

1. `HitFlashRim` 셰이더에 `_DissolveNoise` 텍스처와 `_DissolveAmount` 프로퍼티를 추가하고, `clip(noise - _DissolveAmount)`를 사용해 적이 처치될 때 서서히 사라지는 디졸브 효과를 구현해 보세요.
2. **Window > Analysis > Frame Debugger**를 열어 `HitFlashRim` 머티리얼이 적용된 오브젝트 여러 개가 **SRP Batcher**로 정상 병합되는지 확인하세요.
3. 동굴 입구에 **Local Box Volume**을 배치하고 `Color Adjustments`(명도·채도)와 `Vignette`를 설정하여, 플레이어가 진입할 때 1.5초 동안 자연스럽게 색감이 전환되도록 구성해 보세요.
4. `HitFlashController`에서 `flashDuration`이 끝난 뒤 불필요하게 남아 있는 `MaterialPropertyBlock` 오버라이드를 정리해 SRP Batcher 상태를 복구(`_renderer.SetPropertyBlock(null)`)하도록 개선해 보세요.

---

[◀ 이전: 14장. 저장 시스템과 데이터 직렬화](ch14-저장시스템과데이터직렬화.md) | [📖 목차](00-목차.md) | [다음: 16장. 성능 최적화와 Profiler 실전 ▶](ch16-성능최적화와Profiler실전.md)
