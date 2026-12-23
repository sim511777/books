# 13장. 카메라 (Cinemachine)와 AI 내비게이션

[◀ 이전: 12장. 씬 관리와 비동기 리소스 (Addressables)](ch12-씬관리와비동기리소스_Addressables.md) | [📖 목차](00-목차.md) | [다음: 14장. 저장 시스템과 데이터 직렬화 ▶](ch14-저장시스템과데이터직렬화.md)

---

게임의 손맛과 공간감은 **카메라 연출**과 **지형에 자연스럽게 반응하는 AI 이동**에서 크게 좌우됩니다. 매번 `LateUpdate()`에서 `Vector3.Lerp`와 벽 충돌 레이캐스트를 직접 작성하는 방식은 컷신 전환, 흔들림(Impulse), 락온(Lock-On) 카메라가 추가되는 순간 급격히 유지보수가 어려워집니다.

Unity 6 LTS에서는 **Cinemachine 3**가 기본 권장 버전으로 자리 잡았으며, 네비게이션 역시 `com.unity.ai.navigation` 패키지의 **`NavMeshSurface`** 컴포넌트 중심으로 완전히 개편되었습니다. 이번 장에서는 Cinemachine 3의 아키텍처와 카메라 전환·흔들림 구현, 그리고 NavMesh 기반 AI 추격·순찰·회피 설계까지 실전 중심으로 살펴봅니다.

---

## 13.1 Cinemachine 3 아키텍처와 핵심 개념

Cinemachine 3에서는 기존 2.x의 `CinemachineVirtualCamera` 대신 **`CinemachineCamera`** 단일 컴포넌트로 구조가 단순화되었고, 네임스페이스도 `Unity.Cinemachine`으로 통일되었습니다.

| Cinemachine 2.x | Cinemachine 3.x (Unity 6) | 역할 |
| --- | --- | --- |
| `using Cinemachine;` | `using Unity.Cinemachine;` | 네임스페이스 |
| `CinemachineVirtualCamera` | `CinemachineCamera` | 가상 카메라 기본 컴포넌트 |
| `Follow` / `LookAt` | `TrackingTarget` / `LookAtTarget` | 추적 및 주시 대상 |
| `CinemachineTransposer` | `CinemachineFollow` | 목표 위치 오프셋 추적 |
| `CinemachineFramingTransposer` | `CinemachinePositionComposer` | 화면 비율 기반 프레이밍(2D/탑다운/3D) |
| `CinemachinePOV` | `CinemachinePanTilt` | 마우스/스틱 회전 입력 |
| `CinemachineCollider` | `CinemachineDeoccluder` | 벽·장애물 시야 가림 방지 |
| `m_Priority` | `Priority` (구조체 `PrioritySettings`) | 활성 카메라 선택 우선순위 |

### Brain과 가상 카메라의 관계

씬의 실제 렌더링 `Camera`에는 **`CinemachineBrain`** 컴포넌트가 하나 붙습니다. Brain은 씬에 존재하는 모든 활성 `CinemachineCamera` 중 **`Priority`가 가장 높은 카메라**를 선택해 실시간으로 Transform과 Lens(FOV, Near/Far)를 보간(Blend)합니다.

```mermaid
flowchart LR
    V1["ExploreCamera<br/>Priority: 10"] --> Brain["Main Camera<br/>(CinemachineBrain)"]
    V2["CombatLockOnCamera<br/>Priority: 20 (활성)"] --> Brain
    V3["CutsceneCamera<br/>Priority: 5"] --> Brain
    Brain --> Output["최종 렌더링 화면<br/>(Ease In/Out 자동 블렌딩)"]
```

### 실무 카메라 구성 패턴: 3인칭 액션 카메라

1. **Hierarchy**에서 `GameObject > Cinemachine > CinemachineCamera`를 생성합니다.
2. `Target` 설정에서 `Tracking Target`에 플레이어(또는 플레이어 자식의 `CameraTarget` 빈 오브젝트)를 연결합니다.
3. **Position Control**을 `CinemachineThirdPersonFollow`로 선택하고 `Camera Distance`, `Shoulder Offset`, `Damping`을 조절합니다.
4. **Rotation Control**을 `CinemachineRotationComposer` 또는 입력 연동용 `CinemachineOrbitalFollow`로 구성합니다.
5. 벽 관통을 방지하려면 **Add Extension**에서 `CinemachineDeoccluder`를 추가하고, `Collide Against` 레이어에서 플레이어 레이어를 제외합니다.

> **팁**: `CinemachineCamera`의 `Tracking Target`에 플레이어 루트 대신 높이 1.5m 위치의 `CameraTarget` 자식 오브젝트를 지정하면 발밑이 아니라 상체·시선 중심으로 훨씬 자연스럽게 구도가 잡힙니다.

---

## 13.2 카메라 우선순위 전환과 Impulse(화면 흔들림)

게임플레이 중 탐색 카메라 ↔ 조준(ADS) 카메라 전환, 보스 등장 컷신, 피격 시 미세한 화면 흔들림은 모두 스크립트 몇 줄로 깔끔하게 제어할 수 있습니다.

```csharp
using Unity.Cinemachine;
using UnityEngine;

public sealed class CameraDirector : MonoBehaviour
{
    [SerializeField] private CinemachineCamera exploreCamera;
    [SerializeField] private CinemachineCamera aimCamera;
    [SerializeField] private CinemachineImpulseSource hitImpulseSource;

    private const int InactivePriority = 10;
    private const int ActivePriority = 20;

    private void Awake()
    {
        SetAimMode(false);
    }

    public void SetAimMode(bool isAiming)
    {
        if (exploreCamera == null || aimCamera == null) return;

        // Cinemachine 3에서는 Priority.Value로 정수 우선순위를 제어한다.
        exploreCamera.Priority.Value = isAiming ? InactivePriority : ActivePriority;
        aimCamera.Priority.Value = isAiming ? ActivePriority : InactivePriority;
    }

    public void PlayHitShake(Vector3 hitDirection, float intensity = 0.5f)
    {
        if (hitImpulseSource == null) return;

        Vector3 velocity = hitDirection.normalized * intensity;
        hitImpulseSource.GenerateImpulseWithVelocity(velocity);
    }
}
```

### Impulse 파이프라인 설정 체크리스트

`GenerateImpulseWithVelocity()`가 실제로 화면을 흔들려면 두 가지가 연결되어 있어야 합니다.

1. **송신 측**: 플레이어나 무기 프리팹에 `CinemachineImpulseSource` 추가 후 `Impulse Shape`(Recoil, Bump, Rumble 등)와 `Impulse Duration` 설정
2. **수신 측**: 흔들림을 받을 `CinemachineCamera`에 **Extension > `CinemachineImpulseListener`** 추가 (필요 시 `Channel Mask`로 폭발/발소리 흔들림 채널 분리)

> **주의**: `CinemachineBrain`의 **Default Blend**를 `Cut`으로 두면 즉시 전환되고, `Ease In Out`(0.3~0.5초)으로 두면 자연스러운 이동 전환이 됩니다. 컷신마다 다른 블렌드 시간이 필요하면 Brain의 **Custom Blends** 에셋에서 카메라 이름 쌍별 전환 커브를 정의하세요.

---

## 13.3 AI Navigation 패키지와 NavMesh 베이크

Unity 6에서는 내비게이션 기능이 별도 패키지 **`com.unity.ai.navigation`**으로 분리되어 있습니다. **Window > Package Manager**에서 설치한 뒤, **Window > AI > Navigation**으로 관련 도구에 접근합니다.

핵심 컴포넌트 4가지는 다음과 같습니다.

- **`NavMeshSurface`**: 걸을 수 있는 바닥 메시를 분석해 NavMesh 데이터를 생성(Bake)합니다. 한 씬에 여러 개(예: 보행용, 대형 몬스터용) 둘 수 있으며 런타임 `BuildNavMesh()`도 지원합니다.
- **`NavMeshAgent`**: AI 캐릭터가 NavMesh 위에서 경로를 탐색(`CalculatePath`/`SetDestination`)하고 장애물 및 다른 에이전트를 회피하며 이동하게 합니다.
- **`NavMeshObstacle`**: 문, 바리케이드처럼 동적으로 생기고 사라지는 장애물입니다. **`Carve`** 옵션을 켜면 런타임에 NavMesh에 구멍을 뚫어 우회 경로를 만듭니다.
- **`NavMeshLink`**: 계단 없는 절벽, 점프 패드, 사다리처럼 끊어진 두 NavMesh 영역을 연결합니다.

### NavMeshSurface 설정 팁

1. 지형 부모 오브젝트에 `NavMeshSurface` 컴포넌트를 추가합니다.
2. **Collect Objects**를 `Volume` 또는 `Children`으로 지정하여 불필요한 이펙트/트리거 콜라이더가 포함되지 않게 합니다.
3. **Include Layers**에서 `Ground`, `Obstacle` 레이어만 선택합니다.
4. **Bake** 버튼을 눌러 파란색 NavMesh 오버레이가 경사로, 다리, 복도에 정상적으로 생성되었는지 확인합니다.

---

## 13.4 실전 AI 상태 머신: 순찰(Patrol) · 추격(Chase) · 공격(Attack)

`NavMeshAgent`를 무작정 `Update()`마다 `SetDestination(player.position)`으로 호출하면 경로 탐색 비용이 누적되고 프레임이 출렁일 수 있습니다. 실무에서는 **일정 주기(0.15~0.25초)로만 경로를 갱신**하고, 시야각/거리/장애물 레이캐스트로 감지 로직을 분리합니다.

```csharp
using UnityEngine;
using UnityEngine.AI;

[RequireComponent(typeof(NavMeshAgent))]
public sealed class EnemyAIController : MonoBehaviour
{
    private enum State { Patrol, Chase, Attack }

    [Header("References")]
    [SerializeField] private Transform target;
    [SerializeField] private Transform[] patrolPoints;
    [SerializeField] private LayerMask visionBlockMask;

    [Header("Ranges & Timing")]
    [SerializeField] private float detectRange = 12f;
    [SerializeField] private float viewAngle = 110f;
    [SerializeField] private float attackRange = 2.2f;
    [SerializeField] private float repathInterval = 0.2f;
    [SerializeField] private float attackCooldown = 1.2f;

    private NavMeshAgent _agent;
    private State _state = State.Patrol;
    private int _patrolIndex;
    private float _repathTimer;
    private float _attackTimer;

    private void Awake()
    {
        _agent = GetComponent<NavMeshAgent>();
    }

    private void Start()
    {
        MoveToNextPatrolPoint();
    }

    private void Update()
    {
        _repathTimer -= Time.deltaTime;
        _attackTimer -= Time.deltaTime;

        bool canSeeTarget = CanSeeTarget();
        float distanceToTarget = target != null
            ? Vector3.Distance(transform.position, target.position)
            : float.MaxValue;

        switch (_state)
        {
            case State.Patrol:
                UpdatePatrol(canSeeTarget);
                break;

            case State.Chase:
                UpdateChase(canSeeTarget, distanceToTarget);
                break;

            case State.Attack:
                UpdateAttack(distanceToTarget);
                break;
        }
    }

    private void UpdatePatrol(bool canSeeTarget)
    {
        if (canSeeTarget)
        {
            _state = State.Chase;
            _repathTimer = 0f;
            return;
        }

        if (!_agent.pathPending && _agent.remainingDistance <= _agent.stoppingDistance + 0.2f)
        {
            MoveToNextPatrolPoint();
        }
    }

    private void UpdateChase(bool canSeeTarget, float distance)
    {
        if (!canSeeTarget && distance > detectRange * 1.4f)
        {
            _state = State.Patrol;
            MoveToNextPatrolPoint();
            return;
        }

        if (distance <= attackRange)
        {
            _state = State.Attack;
            _agent.isStopped = true;
            return;
        }

        _agent.isStopped = false;
        if (_repathTimer <= 0f && target != null)
        {
            _agent.SetDestination(target.position);
            _repathTimer = repathInterval;
        }
    }

    private void UpdateAttack(float distance)
    {
        if (distance > attackRange * 1.2f)
        {
            _agent.isStopped = false;
            _state = State.Chase;
            return;
        }

        FaceTarget();
        if (_attackTimer <= 0f)
        {
            _attackTimer = attackCooldown;
            PerformAttack();
        }
    }

    private bool CanSeeTarget()
    {
        if (target == null) return false;

        Vector3 eyePos = transform.position + Vector3.up * 1.5f;
        Vector3 targetPos = target.position + Vector3.up * 1.0f;
        Vector3 toTarget = targetPos - eyePos;

        float dist = toTarget.magnitude;
        if (dist > detectRange) return false;

        float angle = Vector3.Angle(transform.forward, toTarget.normalized);
        if (angle > viewAngle * 0.5f) return false;

        return !Physics.Raycast(eyePos, toTarget.normalized, dist, visionBlockMask);
    }

    private void MoveToNextPatrolPoint()
    {
        if (patrolPoints == null || patrolPoints.Length == 0) return;

        _agent.isStopped = false;
        _agent.SetDestination(patrolPoints[_patrolIndex].position);
        _patrolIndex = (_patrolIndex + 1) % patrolPoints.Length;
    }

    private void FaceTarget()
    {
        if (target == null) return;
        Vector3 dir = target.position - transform.position;
        dir.y = 0f;
        if (dir.sqrMagnitude < 0.001f) return;

        Quaternion targetRot = Quaternion.LookRotation(dir);
        transform.rotation = Quaternion.Slerp(transform.rotation, targetRot, Time.deltaTime * 10f);
    }

    private void PerformAttack()
    {
        Debug.Log($"{name}: 공격 실행!");
    }

    private void OnDrawGizmosSelected()
    {
        Gizmos.color = Color.yellow;
        Gizmos.DrawWireSphere(transform.position, detectRange);
        Gizmos.color = Color.red;
        Gizmos.DrawWireSphere(transform.position, attackRange);
    }
}
```

### NavMeshAgent + Animator 동기화 및 자주 겪는 함정

- **미끄러지는(Foot Sliding) 현상**: `_agent.velocity.magnitude`를 Animator의 `Speed` 파라미터에 전달하되 `Mathf.Clamp01(speed / _agent.speed)`로 정규화해 Blend Tree와 맞춥니다.
- **경로 없음(Partial/Invalid) 무한 정지**: `remainingDistance` 체크만 하면 도달 불가능한 목표 앞에서 영원히 멈춰 있을 수 있습니다. `_agent.pathStatus == NavMeshPathStatus.PathPartial`을 함께 확인하거나 `NavMesh.SamplePosition()`으로 유효한 바닥 좌표를 먼저 보정하세요.
- **다수 에이전트 밀집 병목**: 모든 적의 `Avoidance Priority`를 기본값 `50`으로 두면 서로 비켜주지 않고 겹칩니다. 보스는 `20`(높은 우선순위), 졸병은 `60~80`(낮은 우선순위)으로 차등을 주면 훨씬 자연스럽게 돌아갑니다.
- **동적 문(`NavMeshObstacle`) 주의**: 움직이는 오브젝트에 `Carve`를 켜고 `Move Threshold`를 너무 낮추면 매 프레임 NavMesh를 다시 파내어 CPU 스파이크가 발생합니다. 문이 열리거나 닫혀 정지한 뒤에만 반영되도록 `Carve Only Stationary`를 활성화하세요.

---

## 요약

- **Cinemachine 3**(`Unity.Cinemachine`)는 `CinemachineBrain`이 가장 높은 `Priority`를 가진 `CinemachineCamera`로 자동 블렌딩하는 구조입니다.
- 벽 가림 방지는 `CinemachineDeoccluder`, 화면 흔들림은 `CinemachineImpulseSource` + `CinemachineImpulseListener` 조합으로 재사용성 높게 구현합니다.
- Unity 6 내비게이션은 **`NavMeshSurface`** 기반으로 베이크하며, `NavMeshObstacle(Carve)`과 `NavMeshLink`로 동적 장애물과 높이 차를 처리합니다.
- AI 이동 스크립트는 경로 재계산 주기(`repathInterval`), 시야각/장애물 레이캐스트, `Avoidance Priority` 분산으로 성능과 자연스러움을 모두 확보합니다.

## 연습문제

1. `CameraDirector`에 보스 조우 시 2초 동안 보스를 비추었다가 다시 탐색 카메라로 돌아오는 `FocusOnTargetAsync(Transform boss)` 메서드를 `Awaitable`로 추가해 보세요.
2. `EnemyAIController`에 `Chase` 상태에서 시야를 놓치더라도 마지막으로 목격한 위치(`_lastKnownPosition`)까지 이동해 주변을 2초간 수색한 뒤 `Patrol`로 복귀하는 `Investigate` 상태를 추가해 보세요.
3. 씬에 여닫이 문을 배치하고 `NavMeshObstacle`의 `Carve` 옵션을 켠 뒤, 문이 닫혀 있을 때 AI가 우회 경로를 선택하는지 Play 모드에서 확인하세요.
4. `NavMeshAgent`의 속도(`_agent.velocity.magnitude`)를 Animator 파라미터에 연결하고, `OnDrawGizmosSelected`에 시야각 부채꼴(`viewAngle`)을 시각화해 보세요.

---

[◀ 이전: 12장. 씬 관리와 비동기 리소스 (Addressables)](ch12-씬관리와비동기리소스_Addressables.md) | [📖 목차](00-목차.md) | [다음: 14장. 저장 시스템과 데이터 직렬화 ▶](ch14-저장시스템과데이터직렬화.md)
