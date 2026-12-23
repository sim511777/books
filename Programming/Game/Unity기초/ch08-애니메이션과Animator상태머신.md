# 8장. 애니메이션과 Animator 상태 머신

[◀ 이전: 7장. 물리 엔진과 충돌 처리](ch07-물리엔진_Physics와충돌처리.md) | [📖 목차](00-목차.md) | [다음: 9장. UI 시스템: uGUI와 UI Toolkit ▶](ch09-UI시스템_uGUI와UIToolkit.md)

---

게임 속 캐릭터가 살아 숨 쉬는 것처럼 느끼게 만드는 핵심 요소는 정교한 애니메이션과 자연스러운 상태 전환입니다. Unity는 **Animation Clip**, **Animator Controller(Mecanim)**, **Blend Tree**, **Avatar Mask**, **Animation Rigging** 등 2D와 3D를 모두 아우르는 강력한 애니메이션 파이프라인을 제공합니다.

이 장에서는 Unity 6 LTS 기준으로 애니메이션 클립의 기본 원리부터 Animator 상태 머신(FSM) 설계, 해시 기반 파라미터 제어, 1D/2D Blend Tree, 멀티 레이어와 Avatar Mask, Animation Event 및 `StateMachineBehaviour`, 그리고 루트 모션(Root Motion) 제어까지 실무에서 바로 활용하는 패턴을 체계적으로 다룹니다.

---

## 1. Unity 애니메이션 아키텍처 개요

Unity의 애니메이션 시스템은 크게 세 가지 핵심 에셋과 한 가지 런타임 컴포넌트로 구성됩니다.

| 구성 요소 | 역할 | 확장자 / 위치 |
| :--- | :--- | :--- |
| **Animation Clip** | 시간에 따른 Transform, 머티리얼 프로퍼티, 본(Bone) 회전, 스프라이트 프레임 등의 키프레임 데이터 | `.anim` (또는 FBX 내부 임베드) |
| **Animator Controller** | Animation Clip들을 상태(State)로 묶고, 파라미터와 조건에 따라 전이(Transition)를 관리하는 유한 상태 머신 | `.controller` |
| **Avatar** | 3D 휴머노이드(Humanoid) 모델의 본 구조를 Unity 표준 본 맵핑으로 변환하는 에셋(리타겟팅 가능) | FBX 임포트 시 생성 |
| **Animator (컴포넌트)** | 게임 오브젝트에 부착되어 Controller와 Avatar를 연결하고 매 프레임 애니메이션을 평가·적용 | `UnityEngine.Animator` |

```mermaid
flowchart LR
    A["C# 스크립트<br/>(입력/물리 상태)"] -->|"SetFloat / SetBool / SetTrigger"| B["Animator 파라미터"]
    B --> C["Animator Controller<br/>(FSM 상태 및 전이)"]
    C --> D["Animation Clip / Blend Tree"]
    D --> E["Avatar / Transform 본 평가"]
    E --> F["캐릭터 메시 / 스프라이트 렌더링"]
```

### Generic vs Humanoid 리깅

3D 모델을 임포트할 때 `Rig` 탭의 **Animation Type**은 프로젝트 성격에 맞게 선택해야 합니다.

- **Generic**: 모델 고유의 본 계층을 그대로 사용합니다. 사족 보행 몬스터, 기계 장치, 무기 등에 적합하며 리타겟팅 오버헤드가 없어 약간 더 빠릅니다.
- **Humanoid**: Unity의 표준 인간형 본 구조(Hips, Spine, Head, LeftHand 등)로 매핑합니다. 서로 다른 비율의 캐릭터 간 애니메이션 **리타겟팅(Retargeting)**과 **IK(Inverse Kinematics)**를 기본 지원하므로 인간형 플레이어/NPC의 표준 선택입니다.

> [!TIP]
> 2D 스프라이트 애니메이션은 본 리깅 없이 `Sprite Renderer`의 `Sprite` 프로퍼티를 시간에 따라 교체하는 `.anim` 클립을 만들어 동일한 `Animator Controller`로 제어합니다.

---

## 2. Animation Clip과 키프레임, 커브 편집

`Window > Animation > Animation` 창을 열면 선택한 게임 오브젝트의 프로퍼티를 타임라인에 기록할 수 있습니다.

1. **Dopesheet 모드**: 키프레임의 타이밍을 직관적으로 배치하고 이동합니다. 2D 스프라이트 시퀀스나 단순 개폐 연출에 유용합니다.
2. **Curves 모드**: 키프레임 사이의 보간 곡선(Bezier Tangent)을 세밀하게 조정합니다. 가속/감속(Ease In/Out)이나 과장(Overshoot)을 줄 때 사용합니다.
3. **Loop Time**: 반복 재생되어야 하는 Idle, Walk, Run 클립은 인스펙터에서 `Loop Time`을 반드시 켜 두어야 하며, 1회성 Attack, Die, Hit 클립은 해제합니다.

---

## 3. Animator 상태 머신(FSM) 설계와 파라미터

Animator 창에서는 **State**(상태), **Transition**(전이), **Parameter**(파라미터)로 캐릭터의 동작 흐름을 구성합니다.

### 파라미터 4종과 용도

| 파라미터 타입 | 특징 | 대표 활용 예 |
| :--- | :--- | :--- |
| `Float` | 연속적인 실수 값. Damping 및 Blend Tree 구동에 사용 | `Speed`, `MoveX`, `MoveY`, `VerticalVelocity` |
| `Int` | 정수 값.离散적인 상태 번호나 콤보 단계에 사용 | `ComboStep`, `WeaponType` |
| `Bool` | 참/거짓 상태가 유지되는 조건 | `IsGrounded`, `IsAiming`, `IsDead` |
| `Trigger` | 전이 조건으로 **한 번 소비되면 자동 리셋**되는 일회성 이벤트 | `Attack`, `Jump`, `Hit` |

### Transition 핵심 옵션

화살표(Transition)를 클릭하면 인스펙터에 동작 품질을 좌우하는 중요한 옵션들이 나타납니다.

- **Has Exit Time**: 체크되어 있으면 현재 클립이 지정된 `Exit Time`(예: `0.9` = 90% 재생 시점)에 도달할 때까지 전이가 대기합니다. 공격 후 복귀처럼 끝까지 재생해야 하는 전이에만 사용하고, **점프·피격·이동 전환 같은 즉각 반응이 필요한 전이에서는 반드시 해제**해야 합니다.
- **Transition Duration (Fixed Duration)**: 두 애니메이션을 크로스페이드(블렌딩)하는 시간입니다. 일반적으로 이동 전환은 `0.1 ~ 0.2`초, 피격/회피는 `0.05 ~ 0.1`초가 적당합니다.
- **Interruption Source**: 전이 도중 다른 급한 전이(예: 구르기, 피격)가 들어올 때 중단할 수 있는지 결정합니다. `Current State` 또는 `Next State`를 상황에 맞게 설정하세요.

### Any State와 Sub-State Machine

- **Any State**: 현재 어느 상태에 있든 조건만 맞으면 즉시 전이합니다. `Die`, `Hit` 등 공통 인터럽트 상태에 유용합니다. 다만 **Can Transition To Self** 옵션을 끄지 않으면 같은 상태로 무한 재진입하므로 주의해야 합니다.
- **Sub-State Machine**: 콤보 공격(Attack1 -> Attack2 -> Attack3)이나 탑승 상태처럼 관련된 상태들이 많아질 때 폴더처럼 묶어 그래프를 깔끔하게 유지합니다.

---

## 4. 해시(Hash) 기반 파라미터 제어와 실무 스크립트

매 프레임 `animator.SetFloat("Speed", speed)`처럼 문자열을 넘기면 Unity가 내부적으로 문자열을 정수 해시로 변환하는 비용이 발생합니다. 실무에서는 클래스 로딩 시 `Animator.StringToHash`로 미리 캐싱해 사용하는 것이 표준입니다.

```csharp
using UnityEngine;

[RequireComponent(typeof(Animator))]
public class CharacterAnimationDriver : MonoBehaviour
{
    private static readonly int SpeedHash = Animator.StringToHash("Speed");
    private static readonly int IsGroundedHash = Animator.StringToHash("IsGrounded");
    private static readonly int VerticalVelHash = Animator.StringToHash("VerticalVelocity");
    private static readonly int JumpHash = Animator.StringToHash("Jump");
    private static readonly int AttackHash = Animator.StringToHash("Attack");

    [SerializeField] private float speedDampTime = 0.08f;

    private Animator _animator;

    private void Awake()
    {
        _animator = GetComponent<Animator>();
    }

    public void UpdateLocomotion(float normalizedSpeed, bool isGrounded, float verticalVelocity)
    {
        // dampTime을 지정하면 급격한 입력 변화에도 부드럽게 보간됨
        _animator.SetFloat(SpeedHash, normalizedSpeed, speedDampTime, Time.deltaTime);
        _animator.SetBool(IsGroundedHash, isGrounded);
        _animator.SetFloat(VerticalVelHash, verticalVelocity);
    }

    public void TriggerJump()
    {
        _animator.ResetTrigger(AttackHash); // 우선순위가 높은 입력 시 이전 트리거 정리
        _animator.SetTrigger(JumpHash);
    }

    public void TriggerAttack()
    {
        _animator.SetTrigger(AttackHash);
    }

    public void PlayHitReaction(string stateName = "Hit", float transitionSeconds = 0.05f)
    {
        // 파라미터 조건을 복잡하게 늘리지 않고 코드로 직접 상태 전환
        _animator.CrossFadeInFixedTime(stateName, transitionSeconds, 0);
    }
}
```

> [!WARNING]
> **Trigger가 나중에 발동되는 버그(Buffered Trigger)**
> 공격 애니메이션 도중 점프 트리거를 눌렀는데 전이 조건이 맞지 않아 소비되지 않으면, 몇 초 뒤 공격이 끝났을 때 갑자기 점프가 발동할 수 있습니다. 상태 진입 시 `ResetTrigger`를 호출하거나, 중요한 액션 전환에는 `CrossFadeInFixedTime`을 병행하는 것이 안전합니다.

---

## 5. Blend Tree로 자연스러운 이동 블렌딩

`Idle`, `Walk`, `Run` 상태를 각각 Transition으로 연결하면 상태 수가 늘어나고 속도가 어중간할 때 부자연스럽습니다. **Blend Tree**는 하나의 State 내부에서 파라미터 값에 따라 여러 Animation Clip을 가중치 기반으로 실시간 혼합합니다.

### 1D vs 2D Blend Tree

| 타입 | 입력 파라미터 | 적합한 상황 |
| :--- | :--- | :--- |
| **1D Blend Tree** | `Speed` (1개) | 일반 3인칭 이동(`0`: Idle, `0.5`: Walk, `1.0`: Run) |
| **2D Simple Directional** | `MoveX`, `MoveY` (2개) | 방향당 클립이 하나씩 있는 기본 스트레이핑(전/후/좌/우) |
| **2D Freeform Directional** | `MoveX`, `MoveY` (2개) | 전/후/좌/우에 걷기+달리기처럼 같은 방향에 여러 속도가 있는 록온(Lock-on) 이동 |
| **2D Freeform Cartesian** | `Turn`, `Speed` (2개) | 방향 벡터가 아닌 서로 다른 물리량을 조합할 때 |

2D Freeform Directional 블렌드 트리에서는 캐릭터의 월드 이동 벡터를 **로컬 좌표계**로 변환해 `MoveX`, `MoveY`로 전달해야 합니다.

```csharp
public void UpdateStrafeLocomotion(Vector3 worldVelocity, float maxSpeed)
{
    Vector3 localVelocity = transform.InverseTransformDirection(worldVelocity);
    float moveX = Mathf.Clamp(localVelocity.x / maxSpeed, -1f, 1f);
    float moveY = Mathf.Clamp(localVelocity.z / maxSpeed, -1f, 1f);

    _animator.SetFloat(MoveXHash, moveX, 0.1f, Time.deltaTime);
    _animator.SetFloat(MoveYHash, moveY, 0.1f, Time.deltaTime);
}
```

---

## 6. Animator Layers와 Avatar Mask

캐릭터가 **달리면서 동시에 상체로 활을 당기거나 검을 휘두르는** 동작은 모든 조합 클립(`Run_Attack`, `Walk_Attack`, `Idle_Attack`)을 따로 만들 필요가 없습니다. **Animator Layer**와 **Avatar Mask**를 사용하면 상체와 하체 애니메이션을 독립적으로 재생·합성할 수 있습니다.

1. `Assets > Create > Avatar Mask`로 `UpperBodyMask`를 생성하고, `Humanoid` 다이어그램에서 다리(Legs)와 Root(Hips)를 비활성화하고 상체·팔·머리만 활성화합니다.
2. Animator 창의 `Layers` 탭에서 `UpperBody` 레이어를 추가합니다.
3. 레이어 설정(톱니바퀴 아이콘)에서 `Mask`에 `UpperBodyMask`를 지정하고, `Blending` 모드를 선택합니다.
   - **Override**: 하체 레이어의 상체 본을 완전히 덮어씁니다(조준, 공격, 재장전 등).
   - **Additive**: 기존 포즈 위에 상대적인 변화량만 더합니다(호흡, 피격 흔들림, 총기 반동 등).
4. 코드에서 `animator.SetLayerWeight(layerIndex, weight)`로 상황에 따라 상체 레이어 가중치를 `0f ↔ 1f`로 부드럽게 전환합니다.

---

## 7. Animation Event와 StateMachineBehaviour

애니메이션의 특정 시점에 게임플레이 로직(발소리 재생, 공격 히트박스 활성화, 이펙트 스폰)을 실행하는 방법은 크게 두 가지입니다.

### Animation Event

Animation 창 타임라인의 특정 프레임에 이벤트 마커를 찍고, `Animator`가 붙은 **동일한 GameObject**의 컴포넌트에 정의된 `public` 메서드를 호출합니다.

```csharp
using UnityEngine;

public class CombatAnimationEvents : MonoBehaviour
{
    [SerializeField] private Collider swordHitbox;
    [SerializeField] private AudioSource audioSource;
    [SerializeField] private AudioClip footstepClip;

    // Animation Event에서 호출 (매개변수 없음, float, int, string, Object 중 1개 가능)
    public void AnimEvent_EnableHitbox()
    {
        if (swordHitbox != null) swordHitbox.enabled = true;
    }

    public void AnimEvent_DisableHitbox()
    {
        if (swordHitbox != null) swordHitbox.enabled = false;
    }

    public void AnimEvent_Footstep()
    {
        if (audioSource != null && footstepClip != null)
            audioSource.PlayOneShot(footstepClip);
    }
}
```

### StateMachineBehaviour

특정 **State**에 직접 붙이는 스크립트로, 상태 진입/유지/종료 라이프사이클에 깔끔하게 반응할 수 있습니다. `Animation Event`가 프레임 드롭이나 짧은 블렌딩으로 건너뛰어질 위험을 줄이는 데 유용합니다.

```csharp
using UnityEngine;

public class AttackStateBehaviour : StateMachineBehaviour
{
    public override void OnStateEnter(Animator animator, AnimatorStateInfo stateInfo, int layerIndex)
    {
        // 공격 시작 시 이동 잠금 등의 신호 전달
        if (animator.TryGetComponent<PlayerCombat>(out var combat))
        {
            combat.SetAttacking(true);
        }
    }

    public override void OnStateExit(Animator animator, AnimatorStateInfo stateInfo, int layerIndex)
    {
        // 공격 종료 시 어떤 경로로 전이되더라도 반드시 상태 해제
        if (animator.TryGetComponent<PlayerCombat>(out var combat))
        {
            combat.SetAttacking(false);
        }
    }
}
```

> [!TIP]
> **실무 권장 조합**: 타격 프레임 판정처럼 **정확한 키프레임 타이밍**이 중요한 것은 Animation Event로, "이 상태에서 나갈 때 반드시 히트박스를 끈다" 같은 **안전장치**는 `StateMachineBehaviour.OnStateExit`으로 처리하면 버그를 크게 줄일 수 있습니다.

---

## 8. 루트 모션(Root Motion) 제어

**Root Motion**은 애니메이션 클립 자체에 기록된 이동량(`deltaPosition`)과 회전량(`deltaRotation`)을 캐릭터의 Transform이나 물리 이동에 반영하는 기법입니다. 발이 지면에서 미끄러지는 **Foot Sliding** 현상을 방지할 때 매우 효과적입니다.

- **Apply Root Motion 활성화**: `Animator`가 자동으로 `transform.position`을 움직입니다.
- **`OnAnimatorMove()` 오버라이드**: 스크립트에 이 메서드를 정의하면 Unity가 자동 이동을 멈추고, 개발자가 `animator.deltaPosition`을 `CharacterController`나 `Rigidbody`에 직접 반영할 수 있게 됩니다.

```csharp
using UnityEngine;

[RequireComponent(typeof(Animator), typeof(CharacterController))]
public class RootMotionMover : MonoBehaviour
{
    [SerializeField] private float motionMultiplier = 1f;
    private Animator _animator;
    private CharacterController _controller;

    private void Awake()
    {
        _animator = GetComponent<Animator>();
        _controller = GetComponent<CharacterController>();
    }

    private void OnAnimatorMove()
    {
        if (Time.deltaTime <= 0f) return;

        Vector3 displacement = _animator.deltaPosition * motionMultiplier;
        _controller.Move(displacement);
        transform.rotation *= _animator.deltaRotation;
    }
}
```

---

## 요약

- Unity 애니메이션은 `Animation Clip`, `Animator Controller`(FSM), `Avatar`, `Animator` 컴포넌트로 구성됩니다.
- 파라미터 제어 시 문자열 대신 `Animator.StringToHash`로 해시를 캐싱하고, `SetFloat(..., dampTime, Time.deltaTime)`으로 자연스럽게 보간합니다.
- 즉각 반응이 필요한 전이는 `Has Exit Time`을 끄고, `Any State` 사용 시 `Can Transition To Self`를 반드시 해제합니다.
- `Blend Tree`로 이동 속도와 방향을 부드럽게 혼합하고, `Animator Layer` + `Avatar Mask`로 상체/하체 동작을 분리합니다.
- `Animation Event`는 타이밍 정밀도, `StateMachineBehaviour`는 상태 진입/종료 안전장치로 조합해 사용합니다.

## 연습문제

1. `Idle`, `Walk`, `Run` 세 개의 클립을 사용해 **1D Blend Tree**를 만들고, `Speed` 파라미터를 `0.0 → 1.0`으로 서서히 올리고 내릴 때 발의 전환이 부드럽게 이루어지도록 스크립트를 작성해 보세요.
2. `Attack` 상태에 `StateMachineBehaviour`를 부착하여 상태 진입 시 이동 입력을 잠그고, 어떤 전이 경로로 빠져나가더라도 `OnStateExit`에서 이동이 다시 풀리도록 구현하세요.
3. 상체 레이어(`UpperBody`)와 `Avatar Mask`를 설정하고, 달리면서 `E` 키를 눌렀을 때 상체만 인사 또는 공격 애니메이션을 재생하도록 레이어 가중치를 `Mathf.MoveTowards`로 부드럽게 보간해 보세요.
4. `OnAnimatorMove()`를 오버라이드하여 공격 애니메이션의 전진 이동량(`deltaPosition`)이 `CharacterController`를 통해 벽을 뚫지 않고 이동하도록 테스트해 보세요.

---

[◀ 이전: 7장. 물리 엔진과 충돌 처리](ch07-물리엔진_Physics와충돌처리.md) | [📖 목차](00-목차.md) | [다음: 9장. UI 시스템: uGUI와 UI Toolkit ▶](ch09-UI시스템_uGUI와UIToolkit.md)
