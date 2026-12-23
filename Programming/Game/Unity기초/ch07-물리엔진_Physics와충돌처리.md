# 7장. 물리 엔진: Physics와 충돌 처리

[◀ 이전: 6장. 3D 기초: 메시, 머티리얼, 라이팅](ch06-3D기초_메시_머티리얼_라이팅.md) | [📖 목차](00-목차.md) | [다음: 8장. 애니메이션과 Animator 상태 머신 ▶](ch08-애니메이션과Animator상태머신.md)

---

현실감 있는 점프, 반동, 파괴, 탄도 판정, 문 열림 감지 구역 등 대부분의 게임플레이 규칙은 **물리 엔진** 위에서 동작합니다. Unity는 3D용 **PhysX(`Physics`)** 와 2D용 **Box2D(`Physics2D`)** 두 가지 물리 엔진을 분리해 제공합니다.

이 장에서는 `Rigidbody`와 `Collider`의 정확한 동작 원리, `FixedUpdate` 기반의 안정적인 물리 제어, **Collision vs Trigger** 이벤트, **Raycast/Overlap 쿼리**, 그리고 **Layer Collision Matrix**와 터널링 방지 같은 실무 핵심 패턴을 정리합니다.

---

## 7.1 Physics (3D)와 Physics2D의 분리

두 물리 엔진은 컴포넌트 이름부터 콜백 메서드까지 완전히 독립적입니다. **3D 콜라이더와 2D 콜라이더는 서로 절대 충돌하지 않습니다.**

| 항목 | 3D (`UnityEngine.Physics`) | 2D (`UnityEngine.Physics2D`) |
| --- | --- | --- |
| 물리 강체 | `Rigidbody` | `Rigidbody2D` |
| 충돌체 | `BoxCollider`, `SphereCollider`, `CapsuleCollider`, `MeshCollider` | `BoxCollider2D`, `CircleCollider2D`, `CapsuleCollider2D`, `PolygonCollider2D` |
| 충돌 이벤트 | `OnCollisionEnter(Collision)` | `OnCollisionEnter2D(Collision2D)` |
| 트리거 이벤트 | `OnTriggerEnter(Collider)` | `OnTriggerEnter2D(Collider2D)` |
| 레이캐스트 | `Physics.Raycast(...)` | `Physics2D.Raycast(...)` |
| 설정 창 | `Project Settings > Physics` | `Project Settings > Physics 2D` |

---

## 7.2 Rigidbody와 Collider의 유형

### Rigidbody 핵심 설정

- **Mass (질량)**: 충돌 시 밀고 밀리는 비율과 힘(`AddForce`) 적용 시 가속도를 결정합니다. (`F = m × a`)
- **Linear Damping / Angular Damping** (구 버전 `Drag`): 공기 저항처럼 선형·회전 속도를 서서히 줄입니다.
- **Constraints**: 캐릭터가 쓰러지지 않게 `Freeze Rotation X, Z`를 체크하거나 횡스크롤에서 Z 이동을 잠글 때 사용합니다.
- **Interpolate**: 물리 업데이트(`FixedUpdate`)와 렌더링 프레임(`Update`)의 간격 차이로 생기는 화면 떨림을 방지합니다. 플레이어·카메라 추적 대상에는 **`Interpolate`** 를 권장합니다.
- **Collision Detection**:
  - `Discrete` (기본): 일반 속도 오브젝트.
  - `Continuous` / `Continuous Dynamic`: 총알·고속 공처럼 얇은 벽을 뚫고 지나가는 **터널링(Tunneling)** 방지용.

### 3가지 물리 오브젝트 분류

| 분류 | Rigidbody | `Is Kinematic` | 권장 용도 |
| --- | --- | --- | --- |
| **Static Collider** | 없음 | — | 절대 움직이지 않는 벽, 바닥, 건물 |
| **Dynamic Rigidbody** | 있음 | `false` | 중력·충돌·힘에 의해 움직이는 상자, 공, 래그돌 |
| **Kinematic Rigidbody** | 있음 | `true` | 스크립트로 제어되는 엘리베이터, 움직이는 발판, 문 |

> **주의:** `Rigidbody`가 없는 Static Collider를 매 프레임 `transform.position`으로 이동시키면 물리 엔진이 공간 트리(BVH)를 재구축해야 해 성능이 급격히 떨어집니다. 움직이는 장애물에는 반드시 `Rigidbody`를 붙이고 **`Is Kinematic = true`** 로 설정한 뒤 `rb.MovePosition()`으로 움직이세요.

### Collider 선택 가이드

성능과 안정성 순서는 다음과 같습니다:
`Sphere` > `Capsule` > `Box` >> `Convex MeshCollider` >> `Non-Convex MeshCollider` (정적 지형 전용).
가능하면 복잡한 모델도 여러 개의 기본 도형 콜라이더(Compound Collider)로 근사하는 것이 훨씬 빠르고 안정적입니다.

---

## 7.3 FixedUpdate와 힘(ForceMode) 적용

물리 연산은 고정 시간 간격(**기본 `0.02초` = 50 Hz**)으로 호출되는 **`FixedUpdate()`** 에서 처리해야 합니다.

### `ForceMode` 4가지 비교

| ForceMode | 질량 반영 | 시간 반영 | 활용 예 |
| --- | --- | --- | --- |
| `Force` | O | O (지속적) | 로켓 추진력, 바람 |
| `Impulse` | O | X (즉시) | 점프, 폭발 충격, 공 차기 |
| `Acceleration` | X | O (지속적) | 중력, 모든 물체에 동일한 가속 |
| `VelocityChange` | X | X (즉시) | 즉각적인 대시(Dash), 넉백 속도 변경 |

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

[RequireComponent(typeof(Rigidbody))]
public class PhysicsBallController : MonoBehaviour
{
    [SerializeField] private float moveForce = 25f;
    [SerializeField] private float maxSpeed = 10f;
    [SerializeField] private float jumpImpulse = 6.5f;
    [SerializeField] private LayerMask groundLayer;
    [SerializeField] private float groundCheckDistance = 0.6f;

    private Rigidbody rb;
    private Vector2 moveInput;
    private bool jumpQueued;

    private void Awake()
    {
        rb = GetComponent<Rigidbody>();
    }

    private void Update()
    {
        // 입력 수집은 Update에서 수행 (입력 유실 방지)
        float h = 0f;
        float v = 0f;

        if (Keyboard.current != null)
        {
            if (Keyboard.current.aKey.isPressed) h -= 1f;
            if (Keyboard.current.dKey.isPressed) h += 1f;
            if (Keyboard.current.wKey.isPressed) v += 1f;
            if (Keyboard.current.sKey.isPressed) v -= 1f;

            if (Keyboard.current.spaceKey.wasPressedThisFrame)
            {
                jumpQueued = true;
            }
        }

        moveInput = new Vector2(h, v).normalized;
    }

    private void FixedUpdate()
    {
        // 수평 이동 힘 적용
        Vector3 forceDir = new Vector3(moveInput.x, 0f, moveInput.y);
        rb.AddForce(forceDir * moveForce, ForceMode.Force);

        // Unity 6: rb.velocity 대신 rb.linearVelocity 사용
        Vector3 flatVel = new Vector3(rb.linearVelocity.x, 0f, rb.linearVelocity.z);
        if (flatVel.magnitude > maxSpeed)
        {
            Vector3 clamped = flatVel.normalized * maxSpeed;
            rb.linearVelocity = new Vector3(clamped.x, rb.linearVelocity.y, clamped.z);
        }

        // 큐에 저장된 점프 처리
        if (jumpQueued)
        {
            jumpQueued = false;
            if (IsGrounded())
            {
                rb.AddForce(Vector3.up * jumpImpulse, ForceMode.Impulse);
            }
        }
    }

    private bool IsGrounded()
    {
        return Physics.Raycast(transform.position, Vector3.down, groundCheckDistance, groundLayer);
    }
}
```

> **Unity 6 API 변경 사항:** `Rigidbody.velocity`는 Unity 6에서 **`Rigidbody.linearVelocity`** 로 이름이 변경되었습니다(`Rigidbody2D`도 동일). 기존 코드 마이그레이션 시 참고하세요.

---

## 7.4 충돌 이벤트: Collision vs Trigger

두 콜라이더가 만날 때 이벤트를 받으려면 **적어도 한쪽에는 `Rigidbody`가 붙어 있어야** 합니다.

### Collision (물리적 충돌·튕김)

- 두 콜라이더 모두 **`Is Trigger = false`** 일 때 발생합니다.
- 접촉점 좌표(`collision.contacts`), 법선 벡터, 상대 속도(`collision.relativeVelocity`) 등 물리 정보를 제공합니다.

### Trigger (통과 감지 구역)

- 적어도 한쪽 콜라이더의 **`Is Trigger = true`** 일 때 발생합니다.
- 코인 획득, 함정 발동, 문 자동 개폐, 데미지 판정 구역(Hitbox)에 사용합니다.

| 상황 | Collision 발생? | Trigger 발생? |
| --- | --- | --- |
| 일반 콜라이더 + 일반 콜라이더 (둘 중 하나 `Rigidbody`) | O | X |
| Trigger + 일반 콜라이더 (둘 중 하나 `Rigidbody`) | X | O |
| Trigger + Trigger (둘 중 하나 `Rigidbody`) | X | O |
| Static + Static (둘 다 `Rigidbody` 없음) | X | X |

```csharp
using UnityEngine;

public class HazardAndCoinZone : MonoBehaviour
{
    private void OnCollisionEnter(Collision collision)
    {
        if (collision.gameObject.CompareTag("Player"))
        {
            float impactSpeed = collision.relativeVelocity.magnitude;
            ContactPoint firstContact = collision.GetContact(0);
            Debug.Log($"충돌 속도: {impactSpeed:F2} m/s, 접촉점: {firstContact.point}");
        }
    }

    private void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Player"))
        {
            Debug.Log($"{other.name}이(가) 트리거 영역에 진입했습니다.");
        }
    }
}
```

---

## 7.5 Layer Collision Matrix로 불필요한 충돌 제거

모든 오브젝트가 서로 충돌을 검사하면 성능도 낭비되고, "플레이어가 자기 자신이 쏜 총알에 맞는" 버그도 발생합니다.

1. 인스펙터 상단 **Layer > Add Layer**에서 `Player`, `Enemy`, `PlayerProjectile`, `EnemyProjectile`, `Ground` 등을 만듭니다.
2. **Edit > Project Settings > Physics > Layer Collision Matrix**에서 불필요한 교차점 체크를 해제합니다.
   - `Player` ↔ `PlayerProjectile` : 해제
   - `Enemy` ↔ `EnemyProjectile` : 해제
   - `PlayerProjectile` ↔ `PlayerProjectile` : 해제

코드로 `if` 문을 작성하기 전에 매트릭스 단계에서 원천 차단하는 것이 가장 깔끔하고 빠릅니다.

---

## 7.6 물리 쿼리: Raycast, SphereCast, OverlapSphere

콜라이더 이벤트 없이도 원하는 시점에 공간을 검사하는 강력한 API입니다.

| 메서드 | 형태 | 주 용도 |
| --- | --- | --- |
| `Physics.Raycast` | 얇은 선(Ray) | FPS 총알 피격, 시선 체크, 마우스 클릭 오브젝트 선택 |
| `Physics.SphereCast` | 굵은 구(Sphere) 스윕 | 캐릭터 지면 체크, 근접 공격 판정 |
| `Physics.OverlapSphere` | 정적 구(Sphere) 범위 | 수류탄 폭발 범위 내 모든 적 탐색 |
| `Physics.OverlapSphereNonAlloc` | GC 할당 없는 범위 검사 | 매 프레임 호출하는 AI 탐지 최적화 |

### 실전 예제: 폭발 범위 탐색 + 벽 뒤 차폐 체크 (`NonAlloc`)

```csharp
using UnityEngine;

public class ExplosionHelper : MonoBehaviour
{
    [SerializeField] private float explosionRadius = 6f;
    [SerializeField] private float explosionForce = 700f;
    [SerializeField] private LayerMask targetLayers;
    [SerializeField] private LayerMask obstacleLayers;

    // GC 할당을 피하기 위해 미리 배열 확보
    private readonly Collider[] hitBuffer = new Collider[32];

    public void TriggerExplosion(Vector3 origin)
    {
        int hitCount = Physics.OverlapSphereNonAlloc(
            origin,
            explosionRadius,
            hitBuffer,
            targetLayers,
            QueryTriggerInteraction.Ignore
        );

        for (int i = 0; i < hitCount; i++)
        {
            Collider col = hitBuffer[i];
            Vector3 toTarget = col.bounds.center - origin;
            float distance = toTarget.magnitude;

            // 폭발 지점과 대상 사이에 벽이 있는지 확인 (Line of Sight)
            if (Physics.Raycast(origin, toTarget.normalized, distance, obstacleLayers))
            {
                continue;
            }

            if (col.attachedRigidbody != null)
            {
                col.attachedRigidbody.AddExplosionForce(
                    explosionForce,
                    origin,
                    explosionRadius,
                    1.2f,
                    ForceMode.Impulse
                );
            }
        }
    }

    private void OnDrawGizmosSelected()
    {
        Gizmos.color = new Color(1f, 0.4f, 0f, 0.4f);
        Gizmos.DrawWireSphere(transform.position, explosionRadius);
    }
}
```

---

## 7.7 Physics Material과 2D 물리 팁

- **Physics Material** (`Create > Physics > Physics Material`):
  - `Dynamic Friction` / `Static Friction`: 미끄러움 조절. 캐릭터가 벽에 비비며 떨어지지 않게 하려면 마찰력 `0`짜리 머티리얼을 붙입니다.
  - `Bounciness`: 탄성(`0` = 안 튐, `1` = 완전 탄성). `Bounce Combine = Maximum`으로 설정하면 탄성이 우선 적용됩니다.
- **2D 물리(`Physics2D`)**: `CompositeCollider2D`, `PlatformEffector2D`(아래에서 위로 통과하는 단방향 발판), `SurfaceEffector2D`(컨베이어 벨트) 같은 유용한 2D 전용 이펙터를 제공합니다.

---

## 7.8 흔한 실수와 해결책

| 증상 | 원인 | 해결 방법 |
| --- | --- | --- |
| `OnTriggerEnter`가 호출되지 않음 | 양쪽 모두 `Rigidbody`가 없음 또는 2D/3D 혼용 | 최소 한쪽에 `Rigidbody`(또는 `Rigidbody2D`) 추가, 스크립트 콜백 시그니처 확인 |
| 고속 발사체가 벽을 뚫음 (Tunneling) | `Discrete` 충돌 검출 | `Continuous` / `Continuous Dynamic` 설정 또는 이전~현재 위치 간 `Raycast` 사용 |
| 캐릭터가 점프 중 벽에 끼어 안 떨어짐 | 기본 마찰력이 벽면에 작용 | 캐릭터 콜라이더에 마찰력 `0`의 `Physics Material` 적용 |
| 물리 오브젝트가 떨림(Jitter) | `Update`에서 `rb` 제어 또는 `Interpolate` 꺼짐 | 물리 코드는 `FixedUpdate`로 이동하고 `Rigidbody > Interpolate` 활성화 |

---

## 요약

1. 3D(`Physics`/PhysX)와 2D(`Physics2D`/Box2D)는 완전히 분리되어 있으며, 서로 충돌하지 않습니다.
2. 물리 연산과 `AddForce`는 **`FixedUpdate`** 에서 실행하고, 단발성 입력(`wasPressedThisFrame`)은 **`Update`** 에서 플래그로 수집해 전달합니다.
3. Unity 6에서는 속도 프로퍼티가 **`linearVelocity`** 로 명명되며, 불필요한 충돌은 **Layer Collision Matrix**에서 미리 제외합니다.
4. `Raycast`, `SphereCast`, `OverlapSphereNonAlloc`을 적절히 활용하면 GC 부담 없이 정밀한 게임플레이 판정을 구현할 수 있습니다.

---

## 연습문제

1. **점프 패드(Bounce Pad)**: `OnCollisionEnter`로 위에서 밟힌 대상의 `linearVelocity.y`를 초기화한 뒤 `ForceMode.Impulse`로 높게 튕겨 올리는 스프링 패드를 제작하세요.
2. **단방향 발판(2D)**: `BoxCollider2D`와 `PlatformEffector2D`를 조합해 아래에서 점프하면 통과하고 위에서 착지하면 밟히는 2D 플랫포머 발판을 만드세요.
3. **마우스 레이캐스트 배치기**: 화면을 클릭한 위치로 `Camera.main.ScreenPointToRay`를 쏘아 바닥(`Ground` 레이어)에 닿은 `hit.point` 좌표에 상자를 생성하는 스크립트를 작성하세요.
4. **수류탄 시뮬레이션**: `ExplosionHelper`를 활용해 스페이스바를 누르면 주변에 쌓인 물리 상자 큐브들이 벽 뒤에 있는 것만 제외하고 날아가도록 테스트 씬을 구성하세요.

---

[◀ 이전: 6장. 3D 기초: 메시, 머티리얼, 라이팅](ch06-3D기초_메시_머티리얼_라이팅.md) | [📖 목차](00-목차.md) | [다음: 8장. 애니메이션과 Animator 상태 머신 ▶](ch08-애니메이션과Animator상태머신.md)
