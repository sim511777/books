# 2장. GameObject와 Component 아키텍처

[◀ 이전: 1장. Unity 엔진 개요와 에디터 입문](ch01-Unity엔진개요와에디터입문.md) | [📖 목차](00-목차.md) | [다음: 3장. C# 스크립팅과 생명주기 ▶](ch03-CSharp스크립팅과생명주기.md)

---

## 학습 목표

이 장을 마치면 다음을 할 수 있습니다.

- Unity가 채택한 **Entity-Component 구조**(GameObject + Component)의 설계 철학을 설명할 수 있다.
- `GetComponent` 계열 API를 올바르게 사용하고 **캐싱**으로 성능 문제를 예방할 수 있다.
- `RequireComponent`, `SerializeField`, `[Header]` 같은 특성(Attribute)으로 안전하고 편리한 Inspector 워크플로를 만들 수 있다.
- 태그·레이어·활성 상태·부모-자식 계층을 목적에 맞게 활용할 수 있다.
- 상속 대신 **조합(Composition)** 으로 기능을 설계하는 방법을 적용할 수 있다.

---

## 2.1 왜 GameObject + Component인가?

전통적인 객체지향 게임 설계는 `Enemy → FlyingEnemy → FlyingBossEnemy`처럼 깊은 상속 트리를 만들기 쉽습니다. 요구사항이 늘어나면 "날면서 수영하는 적" 같은 조합이 상속 구조에 맞지 않아 코드가 무너집니다. Unity는 이 문제를 **조합**으로 푸는 방식을 택했습니다.

- **GameObject**: 씬에 존재하는 모든 객체의 "빈 껍데기" 컨테이너입니다. 이름, 태그, 레이어, 활성 상태만 가집니다.
- **Component**: GameObject에 붙어 실제 기능(위치, 렌더링, 물리, 로직)을 제공하는 부품입니다.
- 모든 GameObject는 반드시 하나의 **Transform**을 가지며 제거할 수 없습니다.

![Unity GameObject와 Component 구조](images/unity-component-architecture.svg)

*그림 2-1. GameObject는 Component의 컨테이너이며, 기능은 Component의 조합으로 만들어집니다.*

### 기능을 "붙여서" 만든다

| 만들고 싶은 것 | GameObject에 붙이는 Component 조합 |
| --- | --- |
| 화면에 보이는 상자 | Transform + MeshFilter + MeshRenderer |
| 중력에 반응하는 상자 | 위 구성 + Rigidbody + BoxCollider |
| 플레이어 캐릭터 | Transform + Sprite/MeshRenderer + Rigidbody + Collider + `PlayerController` + `Health` |
| 트리거 영역 | Transform + Collider(Is Trigger) + `ZoneTrigger` |
| 배경 음악 재생기 | Transform + AudioSource + `MusicPlayer` |

> **핵심 정리:** "무엇인가(is-a)"가 아니라 "무엇을 가지고 있는가(has-a)"로 객체를 정의합니다.

### 클래스 계층 한눈에 보기

```text
UnityEngine.Object
 ├─ GameObject
 ├─ Component
 │   ├─ Transform
 │   ├─ Renderer, Collider, Rigidbody ...
 │   └─ Behaviour            (enabled 체크박스를 가짐)
 │       └─ MonoBehaviour    (사용자 스크립트의 기반)
 └─ ScriptableObject, Material, Texture, AudioClip ...
```

`MonoBehaviour`는 `Behaviour`를 상속하므로 Inspector에서 **활성화 체크박스**(`enabled`)가 있고, `Renderer`나 `Collider`도 비슷하게 켜고 끌 수 있습니다. 반면 `Transform`에는 체크박스가 없습니다.

> **참고:** Unity는 이와 별개로 **DOTS/ECS**(Entities 패키지)라는 데이터 지향 아키텍처도 제공합니다. 이 책은 GameObject-Component 모델에 집중하며, 대부분의 중소 규모 프로젝트에서는 이 모델이 충분합니다.

---

## 2.2 GameObject 다루기

### 생성, 검색, 파괴

```csharp
using UnityEngine;

public class GameObjectBasics : MonoBehaviour
{
    [SerializeField] private GameObject bulletPrefab;

    private void Start()
    {
        // 1) 빈 GameObject를 코드로 생성
        var holder = new GameObject("BulletHolder");
        holder.transform.SetParent(transform);

        // 2) 프리팹 인스턴스화 (위치, 회전, 부모 지정)
        GameObject bullet = Instantiate(bulletPrefab, transform.position,
                                        Quaternion.identity, holder.transform);
        bullet.name = "Bullet_001";

        // 3) 2초 뒤 파괴
        Destroy(bullet, 2f);

        // 4) 현재 GameObject의 상태
        Debug.Log($"이름={gameObject.name}, 활성={gameObject.activeSelf}, " +
                  $"태그={gameObject.tag}, 레이어={LayerMask.LayerToName(gameObject.layer)}");
    }
}
```

실행 결과(Console):

```text
이름=Player, 활성=True, 태그=Player, 레이어=Default
```

### activeSelf와 activeInHierarchy

| 속성 | 의미 |
| --- | --- |
| `activeSelf` | 이 오브젝트 자신의 체크박스 상태 |
| `activeInHierarchy` | 부모까지 모두 활성이어 **실제로 동작 중**인지 여부 |

부모가 비활성이면 자식의 `activeSelf`가 `true`여도 `activeInHierarchy`는 `false`이며, 자식의 `Update`는 호출되지 않습니다. `SetActive(false)`는 `OnDisable`을, `SetActive(true)`는 `OnEnable`을 호출한다는 점도 기억하세요(3장에서 상세히 다룹니다).

### 검색 API와 비용

| API | 용도 | 비용/권장 |
| --- | --- | --- |
| `GameObject.Find("이름")` | 이름으로 검색 | 느림. 매 프레임 호출 금지 |
| `GameObject.FindWithTag("Player")` | 태그로 검색 | 비교적 빠르지만 문자열 의존 |
| `FindFirstObjectByType<T>()` | 타입으로 하나 검색 | 초기화 시 1회만 |
| `FindObjectsByType<T>(FindObjectsSortMode.None)` | 타입으로 전부 검색 | 정렬 불필요 시 `None`으로 빠르게 |
| `[SerializeField]` 참조 | Inspector에서 직접 연결 | **가장 권장**, 비용 없음 |

> **주의:** Unity 6에서는 `FindObjectOfType` / `FindObjectsOfType`이 더 이상 권장되지 않으며(Obsolete), `FindFirstObjectByType` / `FindAnyObjectByType` / `FindObjectsByType`으로 대체되었습니다. 이전 자료의 코드를 그대로 붙이면 경고가 발생합니다.

---

## 2.3 Component 가져오기: GetComponent 패밀리

같은 GameObject(또는 계층) 안의 다른 Component를 얻는 API입니다.

| 메서드 | 검색 범위 |
| --- | --- |
| `GetComponent<T>()` | 같은 GameObject |
| `TryGetComponent<T>(out T c)` | 같은 GameObject, 없으면 `false` (할당 없음) |
| `GetComponentInChildren<T>()` | 자신 + 모든 자식(비활성 포함 여부는 인자로 지정) |
| `GetComponentInParent<T>()` | 자신 + 부모 방향 |
| `GetComponents<T>()` | 같은 GameObject의 해당 타입 전부 |
| `AddComponent<T>()` | 런타임에 Component 추가 |

```csharp
using UnityEngine;

public class ComponentLookup : MonoBehaviour
{
    private void Start()
    {
        // 없을 수 있다면 TryGetComponent가 안전하고 null 검사가 명확하다
        if (TryGetComponent(out Rigidbody rb))
        {
            rb.mass = 2f;
        }
        else
        {
            Debug.LogWarning($"{name}에 Rigidbody가 없습니다.", this);
        }

        // 자식 중 첫 번째 SpriteRenderer (비활성 오브젝트 포함)
        var sprite = GetComponentInChildren<SpriteRenderer>(includeInactive: true);

        // 런타임에 Component 추가
        var audio = gameObject.AddComponent<AudioSource>();
        audio.playOnAwake = false;
    }
}
```

### 캐싱: 가장 흔한 성능 실수 예방

`GetComponent`는 매번 Component 목록을 탐색하므로 `Update`에서 반복 호출하면 낭비입니다. **한 번 얻어서 필드에 저장**하세요.

```csharp
using UnityEngine;

// 나쁜 예: 매 프레임 탐색
public class BadMover : MonoBehaviour
{
    private void Update()
    {
        GetComponent<Rigidbody>().linearVelocity = Vector3.forward * 5f;
    }
}

// 좋은 예: Awake에서 한 번만 캐싱
public class GoodMover : MonoBehaviour
{
    private Rigidbody _rb;

    private void Awake()
    {
        _rb = GetComponent<Rigidbody>();
    }

    private void FixedUpdate()
    {
        _rb.linearVelocity = Vector3.forward * 5f;
    }
}
```

> **참고:** Unity 6에서 `Rigidbody.velocity`는 `linearVelocity`로 이름이 바뀌었습니다(2D는 `Rigidbody2D.linearVelocity`). 옛 이름은 경고를 일으킵니다.

캐싱 방식 비교:

| 방식 | 장점 | 단점 |
| --- | --- | --- |
| `Awake`에서 `GetComponent` | 단순, 자동 | 코드가 늘면 반복적 |
| `[SerializeField]`로 Inspector 연결 | 런타임 탐색 비용 0, 의존성이 눈에 보임 | 수동 연결 누락 가능 |
| `Reset()`에서 자동 채우기 | 컴포넌트 추가 시 자동 연결 | 에디터 전용 보조 |

```csharp
using UnityEngine;

public class AutoWired : MonoBehaviour
{
    [SerializeField] private Animator animator;

#if UNITY_EDITOR
    // Component를 처음 붙이거나 Inspector의 Reset 메뉴를 누를 때 호출된다
    private void Reset()
    {
        animator = GetComponentInChildren<Animator>();
    }
#endif
}
```

---

## 2.4 RequireComponent로 의존성 보장

`PlayerMover`가 `Rigidbody`와 `CapsuleCollider` 없이 동작하지 않는다면, 이를 선언해 두는 것이 안전합니다. 스크립트를 붙일 때 필요한 Component가 **자동으로 함께 추가**되고, 해당 Component를 지우려 하면 에디터가 막아 줍니다.

```csharp
using UnityEngine;

[RequireComponent(typeof(Rigidbody))]
[RequireComponent(typeof(CapsuleCollider))]
[DisallowMultipleComponent] // 같은 오브젝트에 중복 부착 금지
public class PlayerMover : MonoBehaviour
{
    [Header("이동")]
    [SerializeField, Min(0f)] private float moveSpeed = 5f;

    private Rigidbody _rb;
    private Vector3 _input;

    private void Awake()
    {
        // RequireComponent 덕분에 null이 아님이 보장된다
        _rb = GetComponent<Rigidbody>();
    }

    private void Update()
    {
        _input = new Vector3(Input.GetAxisRaw("Horizontal"), 0f, Input.GetAxisRaw("Vertical"));
    }

    private void FixedUpdate()
    {
        _rb.MovePosition(_rb.position + _input.normalized * (moveSpeed * Time.fixedDeltaTime));
    }
}
```

> **참고:** 위 예제의 `Input.GetAxisRaw`는 기존 Input Manager 방식입니다. 새 프로젝트에서 기본값인 **Input System** 패키지 사용법은 4장에서 다룹니다. 프로젝트의 Active Input Handling 설정이 `Input System Package (New)` 단독이면 위 코드는 예외를 던질 수 있으니 `Both`로 바꾸거나 4장 방식을 쓰세요.

### 자주 쓰는 Inspector 특성

| 특성 | 효과 |
| --- | --- |
| `[SerializeField]` | `private` 필드를 Inspector에 노출 |
| `[HideInInspector]` | `public`이지만 Inspector에서 숨김 |
| `[Header("제목")]` | 필드 그룹 제목 |
| `[Tooltip("설명")]` | 마우스 오버 설명 |
| `[Range(0, 10)]` / `[Min(0)]` | 슬라이더 / 최솟값 제한 |
| `[Space]` | 여백 |
| `[TextArea]` | 여러 줄 문자열 |
| `[field: SerializeField]` | 자동 속성(auto-property)의 백킹 필드를 직렬화 |
| `[ContextMenu("이름")]` | Component 우클릭 메뉴에 메서드 추가 |
| `[AddComponentMenu]` | Add Component 메뉴 경로 지정 |

```csharp
using UnityEngine;

public class Health : MonoBehaviour
{
    [field: SerializeField] public int MaxHealth { get; private set; } = 100;
    [SerializeField, Tooltip("피격 후 무적 시간(초)")] private float invincibleTime = 0.5f;

    public int Current { get; private set; }

    private void Awake() => Current = MaxHealth;

    [ContextMenu("테스트: 10 데미지")]
    private void DebugDamage() => TakeDamage(10);

    public void TakeDamage(int amount)
    {
        Current = Mathf.Max(0, Current - amount);
        Debug.Log($"{name} 체력: {Current}/{MaxHealth}");
    }
}
```

---

## 2.5 직렬화: Inspector 값은 어떻게 저장되는가

Unity는 씬과 프리팹을 YAML 텍스트로 **직렬화**합니다. Inspector에 보이는 필드는 직렬화 규칙을 만족해야 합니다.

| 직렬화 가능 | 직렬화 불가 |
| --- | --- |
| `public` 필드 또는 `[SerializeField]` 필드 | `static`, `const`, `readonly` 필드 |
| 기본 타입, `string`, `enum`, `Vector3`, `Color` 등 | `Dictionary<K,V>` (기본 지원 안 됨) |
| `List<T>`, 배열 (T가 직렬화 가능) | 프로퍼티 (`[field: SerializeField]` 제외) |
| `[Serializable]` 클래스/구조체 | 인터페이스 타입 필드 (`[SerializeReference]` 필요) |
| `UnityEngine.Object` 파생 참조 | 다형성 있는 일반 참조(기본은 슬라이스됨) |

```csharp
using System;
using System.Collections.Generic;
using UnityEngine;

[Serializable]
public struct LootEntry
{
    public GameObject prefab;
    [Range(0f, 1f)] public float chance;
}

public class LootTable : MonoBehaviour
{
    [SerializeField] private List<LootEntry> entries = new();

    public GameObject Roll()
    {
        foreach (var e in entries)
        {
            if (UnityEngine.Random.value <= e.chance) return e.prefab;
        }
        return null;
    }
}
```

> **주의:** 필드 이름을 바꾸면 기존 씬/프리팹에 저장된 값이 사라집니다. 이름을 바꿔야 한다면 `[FormerlySerializedAs("oldName")]`를 붙여 값을 이전하세요.

---

## 2.6 Transform 계층과 부모-자식

모든 GameObject는 `Transform`을 통해 **트리 구조**를 이룹니다. 부모를 이동·회전·스케일하면 자식이 함께 움직입니다. (좌표계 상세는 4장)

```csharp
using UnityEngine;

public class HierarchyDemo : MonoBehaviour
{
    private void Start()
    {
        // 자식 순회
        foreach (Transform child in transform)
        {
            Debug.Log($"자식: {child.name}");
        }

        // 이름으로 자식 찾기 (직계 자식만)
        Transform weapon = transform.Find("WeaponSocket");

        // 부모 교체 (월드 위치 유지 여부 지정)
        if (weapon != null) weapon.SetParent(null, worldPositionStays: true);

        Debug.Log($"자식 수={transform.childCount}, 루트={transform.root.name}");
    }
}
```

```text
자식: Body
자식: WeaponSocket
자식 수=2, 루트=Player
```

계층 설계 팁:

- 시각 요소(모델)와 로직(Collider, 스크립트)을 **다른 자식**으로 분리하면 모델 교체가 쉽습니다.
- 빈 GameObject를 **소켓**(손, 총구 위치)으로 활용합니다.
- 계층이 깊을수록 Transform 갱신 비용이 증가하므로 불필요한 중첩을 피합니다.

---

## 2.7 태그와 레이어

| 구분 | 태그(Tag) | 레이어(Layer) |
| --- | --- | --- |
| 용도 | 오브젝트 **분류/식별** | **물리 충돌, 카메라 렌더링, Raycast 필터** |
| 개수 | 오브젝트당 1개 | 오브젝트당 1개 (최대 32개 레이어) |
| 비교 | `CompareTag("Enemy")` | `gameObject.layer == LayerMask.NameToLayer("Enemy")` |

```csharp
using UnityEngine;

public class GroundCheck : MonoBehaviour
{
    [SerializeField] private LayerMask groundMask;   // Inspector에서 여러 레이어 선택
    [SerializeField] private float rayLength = 1.1f;

    public bool IsGrounded()
    {
        return Physics.Raycast(transform.position, Vector3.down, rayLength, groundMask);
    }

    private void OnTriggerEnter(Collider other)
    {
        // 태그 비교는 == 대신 CompareTag (GC 할당 없음, 오타 시 오류 알림)
        if (other.CompareTag("Pickup"))
        {
            Destroy(other.gameObject);
        }
    }
}
```

> **주의:** `other.tag == "Pickup"`은 문자열을 새로 할당합니다. 항상 `CompareTag`를 사용하세요. 또한 존재하지 않는 태그를 쓰면 예외가 발생하므로 **Tags & Layers**에 먼저 등록해야 합니다.

---

## 2.8 조합 기반 설계 실전: 체력-피격-사망 분리

하나의 거대한 `Enemy` 클래스 대신, 작은 Component를 이벤트로 연결해 봅니다.

```csharp
using System;
using UnityEngine;

public interface IDamageable
{
    void TakeDamage(int amount);
}

public class Health : MonoBehaviour, IDamageable
{
    [SerializeField, Min(1)] private int maxHealth = 50;
    private int _current;

    public event Action<int, int> Changed;   // (현재, 최대)
    public event Action Died;

    private void Awake() => _current = maxHealth;

    public void TakeDamage(int amount)
    {
        if (_current <= 0) return;
        _current = Mathf.Max(0, _current - amount);
        Changed?.Invoke(_current, maxHealth);
        if (_current == 0) Died?.Invoke();
    }
}

[RequireComponent(typeof(Health))]
public class DestroyOnDeath : MonoBehaviour
{
    [SerializeField] private float delay = 0.2f;

    private void Awake() => GetComponent<Health>().Died += OnDied;
    private void OnDestroy() => GetComponent<Health>().Died -= OnDied;

    private void OnDied() => Destroy(gameObject, delay);
}

public class HitFlash : MonoBehaviour
{
    [SerializeField] private Renderer targetRenderer;
    [SerializeField] private Color flashColor = Color.red;

    private void Awake() => GetComponent<Health>().Changed += (_, _) => Flash();

    private void Flash() => targetRenderer.material.color = flashColor;
}
```

이제 "죽으면 폭발하는 적"은 `Health + DestroyOnDeath + ExplodeOnDeath` 조합으로, "파괴 불가능한 벽"은 `Health` 없이 만들 수 있습니다. **인터페이스**(`IDamageable`)를 통해 호출하면 발사체는 대상이 적인지 상자인지 알 필요가 없습니다.

```csharp
using UnityEngine;

public class Bullet : MonoBehaviour
{
    [SerializeField] private int damage = 10;

    private void OnCollisionEnter(Collision collision)
    {
        if (collision.collider.TryGetComponent(out IDamageable target))
        {
            target.TakeDamage(damage);
        }
        Destroy(gameObject);
    }
}
```

> **참고:** `GetComponent<IDamageable>()`처럼 인터페이스로도 조회할 수 있습니다. 단, `UnityEngine.Object`가 파괴된 뒤의 `null` 비교는 Unity가 `==` 연산자를 오버로딩했기 때문에 가능합니다. `?.`나 `??` 연산자는 이 오버로딩을 우회하므로 `UnityEngine.Object`에는 사용하지 않는 편이 안전합니다.

---

## 2.9 모범 사례와 흔한 함정

### 모범 사례

1. **한 Component는 한 가지 책임**만 갖게 하세요(이동, 체력, 입력을 분리).
2. 참조는 가능하면 `[SerializeField]`로 연결하고, 런타임 `Find` 계열은 지양합니다.
3. `Awake`에서 **자기 자신의** Component를 캐싱하고, 다른 객체 참조는 `Start` 이후에 사용합니다.
4. 이벤트를 구독했다면 반드시 `OnDestroy`/`OnDisable`에서 해제합니다.
5. 매직 스트링 대신 `const`, `enum`, `LayerMask`를 사용합니다.

### 흔한 함정

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| `NullReferenceException` | Inspector 연결 누락, 잘못된 `GetComponent` | `RequireComponent`, `Reset()`, 경고 로그 |
| 프레임 드랍 | `Update`에서 `Find`/`GetComponent` 반복 | 캐싱 |
| `MissingReferenceException` | 파괴된 오브젝트 접근 | 파괴 시점 이후 참조 해제, `null` 검사 |
| 이름을 바꿨더니 값 초기화 | 직렬화 필드명 변경 | `[FormerlySerializedAs]` |
| 자식의 `Update`가 안 돎 | 부모 비활성 | `activeInHierarchy` 확인 |
| 태그 오류 | 미등록 태그 | Tags & Layers에서 등록 |

---

## 요약

- Unity는 **GameObject(컨테이너) + Component(기능)** 의 조합으로 객체를 구성하며, 모든 GameObject는 `Transform`을 가진다.
- `GetComponent` 계열은 비용이 있으므로 `Awake`에서 **캐싱**하거나 `[SerializeField]`로 연결한다.
- `RequireComponent`, `DisallowMultipleComponent`, `Reset()`으로 의존성 실수를 줄인다.
- `[SerializeField]`, `[Header]`, `[Range]` 등 특성으로 Inspector를 설계하고, 직렬화 규칙(Dictionary 불가, 이름 변경 주의)을 이해한다.
- 태그는 식별(`CompareTag`), 레이어는 물리·렌더링 필터(`LayerMask`)에 사용한다.
- 상속보다 **작은 Component 조합 + 인터페이스 + 이벤트**로 유연한 설계를 만든다.

---

## 연습문제

1. **Component 조합 실습:** 빈 GameObject에서 시작해 `Cube` 메시, `Rigidbody`, `BoxCollider`를 코드(`AddComponent`)만으로 구성하는 `RuntimeBoxSpawner` 스크립트를 작성하고, 1초마다 상자 하나를 생성해 보세요.
2. **캐싱 비교:** `Update`에서 `GetComponent<Transform>()`을 10,000번 호출하는 스크립트와 캐싱한 스크립트를 각각 만들어 Profiler로 CPU 시간을 비교하고 결과를 기록하세요.
3. **RequireComponent 설계:** `Rigidbody2D`와 `BoxCollider2D`를 요구하는 `Platformer2DMover`를 만들고, `Reset()`에서 `BoxCollider2D.size`를 스프라이트 크기에 맞게 자동 설정하도록 구현하세요.
4. **조합 설계:** `Health`, `IDamageable`, `DropLoot`(사망 시 `LootTable`에서 아이템 생성)을 조합해 "상자"와 "슬라임" 두 종류의 파괴 가능한 오브젝트를 상속 없이 만들어 보세요.

---

[◀ 이전: 1장. Unity 엔진 개요와 에디터 입문](ch01-Unity엔진개요와에디터입문.md) | [📖 목차](00-목차.md) | [다음: 3장. C# 스크립팅과 생명주기 ▶](ch03-CSharp스크립팅과생명주기.md)
