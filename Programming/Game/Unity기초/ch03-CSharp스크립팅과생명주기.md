# 3장. C# 스크립팅과 생명주기

[◀ 이전: 2장. GameObject와 Component 아키텍처](ch02-GameObject와Component아키텍처.md) | [📖 목차](00-목차.md) | [다음: 4장. Transform, 좌표계, 입력 시스템 ▶](ch04-Transform_좌표계_입력시스템.md)

---

## 학습 목표

이 장을 마치면 다음을 할 수 있습니다.

- `MonoBehaviour`의 **이벤트 함수 실행 순서**(Awake → OnEnable → Start → FixedUpdate → Update → LateUpdate → OnDisable → OnDestroy)를 정확히 설명할 수 있다.
- `Time.deltaTime`과 `Time.fixedDeltaTime`을 구분해 프레임 독립적인 로직을 작성할 수 있다.
- **코루틴**(`IEnumerator`, `yield return`)으로 시간 기반 흐름을 구현하고 중단·정리할 수 있다.
- 스크립트 간 **실행 순서**(Script Execution Order)와 초기화 의존성 문제를 해결할 수 있다.
- 이벤트 구독 해제, `null` 처리, GC 할당 최소화 등 안정적인 스크립트 작성 습관을 갖춘다.

---

## 3.1 Unity의 스크립트 모델

Unity에서 GameObject에 붙일 수 있는 스크립트는 `MonoBehaviour`를 상속한 클래스입니다. 규칙은 단순합니다.

- **파일명과 클래스명이 일치**해야 Component로 붙일 수 있습니다(`PlayerMover.cs` ↔ `class PlayerMover`).
- 생성자(`new`)로 직접 만들지 않습니다. `AddComponent<T>()`로 붙이거나 Inspector에서 추가합니다.
- 엔진이 특정 시점에 `Awake`, `Update` 같은 **매직 메서드(이벤트 함수)** 를 리플렉션 없이 최적화된 방식으로 호출합니다.
- 기본적으로 모든 코드는 **메인 스레드**에서 실행됩니다. Unity API는 다른 스레드에서 호출할 수 없습니다.

```csharp
using UnityEngine;

public class HelloUnity : MonoBehaviour
{
    [SerializeField] private string message = "안녕, Unity 6!";

    private void Start()
    {
        Debug.Log(message);
    }
}
```

```text
안녕, Unity 6!
UnityEngine.Debug:Log (object)
HelloUnity:Start () (at Assets/_Project/Scripts/HelloUnity.cs:8)
```

### 스크립트 컴파일과 도메인 리로드

스크립트를 저장하면 에디터가 **어셈블리를 재컴파일**하고 **도메인 리로드**를 수행해 정적 변수까지 초기화합니다. 이 시간이 길어 불편하다면 `Project Settings → Editor → Enter Play Mode Settings`에서 도메인 리로드를 끌 수 있지만, 그 경우 `static` 필드가 재생 간 유지되므로 주의해야 합니다.

```csharp
using UnityEngine;

public class ScoreBoard : MonoBehaviour
{
    public static int TotalScore;

    // 도메인 리로드를 끈 경우에도 재생 시작 시 정적 필드를 초기화한다
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
    private static void ResetStatics() => TotalScore = 0;
}
```

---

## 3.2 생명주기(Lifecycle) 전체 흐름

![Unity MonoBehaviour 생명주기와 게임 루프](images/unity-lifecycle-loop.svg)

*그림 3-1. 초기화 단계 → 물리 → 입력/Update → 렌더링 → 종료 단계로 이어지는 Unity 게임 루프.*

### 이벤트 함수 요약표

| 이벤트 함수 | 호출 시점 | 호출 횟수 | 주 용도 |
| --- | --- | --- | --- |
| `Awake` | 오브젝트가 활성 상태로 로드될 때, `Start`보다 먼저 | 인스턴스당 1회 | 자기 자신 초기화, `GetComponent` 캐싱 |
| `OnEnable` | Component가 활성화될 때마다 | 활성화마다 | 이벤트 구독, 풀에서 꺼낸 상태 초기화 |
| `Start` | 첫 `Update` 직전 | 1회 | 다른 오브젝트 참조가 필요한 초기화 |
| `FixedUpdate` | 고정 시간 간격(기본 0.02초) | 프레임당 0~N회 | 물리(Rigidbody) 조작 |
| `Update` | 매 프레임 | 프레임당 1회 | 입력 처리, 일반 로직 |
| `LateUpdate` | 모든 `Update` 이후 | 프레임당 1회 | 카메라 추적, 후처리 |
| `OnDisable` | 비활성화되거나 파괴될 때 | 비활성화마다 | 이벤트 구독 해제, 정리 |
| `OnDestroy` | 오브젝트가 파괴될 때 | 1회 | 최종 정리, 리소스 해제 |

그 외 `Reset`(에디터에서 컴포넌트 추가/리셋), `OnValidate`(Inspector 값 변경 시 에디터), `OnApplicationPause`, `OnApplicationQuit`, `OnGUI`, 물리 콜백(`OnCollisionEnter`, `OnTriggerEnter` 등)이 있습니다.

### 실행 순서를 눈으로 확인하기

```csharp
using UnityEngine;

public class LifecycleLogger : MonoBehaviour
{
    private int _frame;

    private void Reset()      => Log("Reset (에디터 전용)");
    private void Awake()      => Log("Awake");
    private void OnEnable()   => Log("OnEnable");
    private void Start()      => Log("Start");

    private void FixedUpdate()
    {
        if (_frame < 2) Log("FixedUpdate");
    }

    private void Update()
    {
        if (_frame < 2) Log("Update");
    }

    private void LateUpdate()
    {
        if (_frame < 2) Log("LateUpdate");
        _frame++;
    }

    private void OnDisable()  => Log("OnDisable");
    private void OnDestroy()  => Log("OnDestroy");

    private void Log(string stage) =>
        Debug.Log($"[{Time.frameCount,3}] {name}: {stage}");
}
```

플레이 → 2프레임 후 정지했을 때 Console 출력 예:

```text
[  1] Enemy: Awake
[  1] Enemy: OnEnable
[  1] Enemy: Start
[  1] Enemy: FixedUpdate
[  1] Enemy: Update
[  1] Enemy: LateUpdate
[  2] Enemy: Update
[  2] Enemy: LateUpdate
[ 80] Enemy: OnDisable
[ 80] Enemy: OnDestroy
```

> **관찰 포인트:** `FixedUpdate`는 프레임과 1:1이 아닙니다. 프레임이 빠르면 0번, 느리면 여러 번 호출될 수 있습니다. 위 로그에서 2프레임에는 `FixedUpdate`가 찍히지 않았습니다.

### Awake vs Start 선택 기준

```csharp
using UnityEngine;

public class Player : MonoBehaviour
{
    public int Hp { get; private set; }
    private void Awake() => Hp = 100;          // 자신의 데이터 준비
}

public class HpBar : MonoBehaviour
{
    [SerializeField] private Player player;

    // 모든 Awake가 끝난 뒤 Start가 호출되므로 player.Hp는 이미 준비되어 있다
    private void Start() => Debug.Log($"초기 HP: {player.Hp}");
}
```

| 규칙 | 설명 |
| --- | --- |
| **Awake = 나 자신** | 내 필드/Component 캐싱. 다른 객체의 Awake 완료를 가정하지 않는다 |
| **Start = 남과의 연결** | 다른 객체가 Awake를 마쳤다고 가정하고 참조/조회 |
| 비활성 오브젝트 | 활성화되기 전에는 `Awake`/`Start`가 호출되지 않는다 |
| 비활성 *스크립트*(`enabled=false`) | `Awake`는 호출되지만 `OnEnable`/`Start`는 활성화 시점까지 지연 |

### OnEnable / OnDisable: 구독의 짝

```csharp
using System;
using UnityEngine;

public class GameEvents
{
    public static event Action<int> ScoreChanged;
    public static void RaiseScore(int v) => ScoreChanged?.Invoke(v);
}

public class ScoreLabel : MonoBehaviour
{
    private void OnEnable()  => GameEvents.ScoreChanged += OnScoreChanged;
    private void OnDisable() => GameEvents.ScoreChanged -= OnScoreChanged;

    private void OnScoreChanged(int value) => Debug.Log($"점수: {value}");
}
```

> **주의:** 구독만 하고 해제하지 않으면, 오브젝트가 파괴된 뒤에도 정적 이벤트가 참조를 붙잡아 `MissingReferenceException`이나 메모리 누수가 발생합니다. **OnEnable에서 구독 ↔ OnDisable에서 해제**를 습관화하세요. 오브젝트 풀링에서도 올바르게 동작합니다.

---

## 3.3 Update, FixedUpdate, LateUpdate

### 용도 구분

| 함수 | 사용 | 하지 말아야 할 것 |
| --- | --- | --- |
| `Update` | 입력 읽기, 타이머, 애니메이션 파라미터, 비물리 이동 | 무거운 연산, `Find` 반복 |
| `FixedUpdate` | `Rigidbody.AddForce`, 속도 설정, 물리 쿼리 | 입력 `GetKeyDown` 직접 판정(프레임 누락 가능) |
| `LateUpdate` | 카메라 따라가기, 다른 오브젝트 이동이 끝난 뒤 보정 | 새로운 게임 로직 |

**입력은 Update에서 읽어 필드에 저장하고, 물리 적용은 FixedUpdate에서** 하는 것이 정석 패턴입니다.

```csharp
using UnityEngine;

[RequireComponent(typeof(Rigidbody))]
public class PhysicsPlayer : MonoBehaviour
{
    [SerializeField] private float moveForce = 20f;
    [SerializeField] private float jumpImpulse = 6f;

    private Rigidbody _rb;
    private Vector3 _move;
    private bool _jumpRequested;

    private void Awake() => _rb = GetComponent<Rigidbody>();

    private void Update()
    {
        _move = new Vector3(Input.GetAxisRaw("Horizontal"), 0, Input.GetAxisRaw("Vertical"));
        if (Input.GetButtonDown("Jump")) _jumpRequested = true;   // 놓치지 않도록 플래그
    }

    private void FixedUpdate()
    {
        _rb.AddForce(_move.normalized * moveForce, ForceMode.Acceleration);

        if (_jumpRequested)
        {
            _rb.AddForce(Vector3.up * jumpImpulse, ForceMode.Impulse);
            _jumpRequested = false;
        }
    }
}
```

### 카메라 추적은 LateUpdate

```csharp
using UnityEngine;

public class FollowCamera : MonoBehaviour
{
    [SerializeField] private Transform target;
    [SerializeField] private Vector3 offset = new(0f, 6f, -8f);
    [SerializeField, Min(0.01f)] private float smoothTime = 0.15f;

    private Vector3 _velocity;

    private void LateUpdate()
    {
        if (target == null) return;
        Vector3 desired = target.position + offset;
        transform.position = Vector3.SmoothDamp(transform.position, desired, ref _velocity, smoothTime);
        transform.LookAt(target);
    }
}
```

대상이 `Update`에서 움직인 **이후**에 카메라가 따라가므로 떨림(jitter)이 줄어듭니다. (실무에서는 13장의 Cinemachine을 주로 사용합니다.)

---

## 3.4 시간 다루기: Time.deltaTime

프레임 속도는 기기마다, 순간마다 다릅니다. `transform.Translate(0, 0, 5)`를 `Update`에서 호출하면 60FPS 기기가 30FPS 기기보다 두 배 빠르게 움직입니다. **프레임 간 경과 시간**을 곱해 "초당 속도"로 바꿔야 합니다.

```csharp
using UnityEngine;

public class Mover : MonoBehaviour
{
    [SerializeField] private float speed = 5f; // 단위: m/s

    private void Update()
    {
        // 프레임 독립적: 어떤 FPS에서도 초당 5m 이동
        transform.Translate(Vector3.forward * (speed * Time.deltaTime));
    }
}
```

### 시간 관련 API

| API | 의미 |
| --- | --- |
| `Time.deltaTime` | 직전 프레임과의 시간 간격(초). `Update`에서 사용 |
| `Time.fixedDeltaTime` | 물리 고정 간격(기본 0.02초). `FixedUpdate`에서는 `deltaTime`도 이 값을 반환 |
| `Time.unscaledDeltaTime` | `timeScale` 영향을 받지 않는 간격(일시정지 UI 등) |
| `Time.timeScale` | 시간 배율. 0이면 정지, 0.5이면 슬로모션 |
| `Time.time` / `Time.unscaledTime` | 게임 시작 이후 누적 시간 |
| `Time.frameCount` | 누적 프레임 수 |
| `Application.targetFrameRate` | 목표 FPS (모바일은 보통 명시 설정) |

```csharp
using UnityEngine;

public class PauseController : MonoBehaviour
{
    private bool _paused;

    private void Update()
    {
        if (Input.GetKeyDown(KeyCode.Escape))
        {
            _paused = !_paused;
            Time.timeScale = _paused ? 0f : 1f;    // Update는 계속 호출되지만 deltaTime은 0
        }
    }
}
```

> **주의:** `timeScale = 0`이어도 `Update`는 계속 호출됩니다. 정지 상태에서도 움직여야 하는 UI 애니메이션은 `Time.unscaledDeltaTime`을 사용하세요. 반면 `FixedUpdate`는 호출되지 않습니다.

### 쿨다운 타이머 패턴

```csharp
using UnityEngine;

public class Weapon : MonoBehaviour
{
    [SerializeField] private float fireInterval = 0.25f;
    private float _nextFireTime;

    private void Update()
    {
        if (Input.GetButton("Fire1") && Time.time >= _nextFireTime)
        {
            _nextFireTime = Time.time + fireInterval;
            Fire();
        }
    }

    private void Fire() => Debug.Log($"발사! t={Time.time:F2}");
}
```

```text
발사! t=1.02
발사! t=1.27
발사! t=1.52
```

---

## 3.5 코루틴(Coroutine)

코루틴은 **여러 프레임에 걸쳐 실행되는 함수**입니다. C#의 `IEnumerator` 이터레이터 기능을 이용하며, `yield return`을 만나면 실행을 멈추고 Unity가 조건이 충족된 시점에 이어서 실행합니다. 스레드가 아니며 메인 스레드에서 동작합니다.

### yield 명령 종류

| 반환값 | 재개 시점 |
| --- | --- |
| `yield return null` | 다음 프레임 `Update` 이후 |
| `yield return new WaitForSeconds(t)` | `t`초 후 (timeScale 영향 받음) |
| `yield return new WaitForSecondsRealtime(t)` | 실제 시간 `t`초 후 |
| `yield return new WaitForFixedUpdate()` | 다음 물리 단계 |
| `yield return new WaitForEndOfFrame()` | 프레임 렌더링 완료 후 |
| `yield return new WaitUntil(() => cond)` | 조건이 `true`가 될 때까지 |
| `yield return new WaitWhile(() => cond)` | 조건이 `false`가 될 때까지 |
| `yield return StartCoroutine(Other())` | 다른 코루틴 완료까지 |
| `yield break` | 코루틴 즉시 종료 |

### 기본 사용 예

```csharp
using System.Collections;
using UnityEngine;

public class SpawnerWave : MonoBehaviour
{
    [SerializeField] private GameObject enemyPrefab;
    [SerializeField] private int enemiesPerWave = 5;
    [SerializeField] private float spawnDelay = 0.5f;

    // 캐시해 두면 GC 할당을 줄일 수 있다
    private WaitForSeconds _wait;
    private Coroutine _running;

    private void Awake() => _wait = new WaitForSeconds(spawnDelay);

    private void OnEnable()  => _running = StartCoroutine(WaveRoutine());
    private void OnDisable()
    {
        if (_running != null) StopCoroutine(_running);
    }

    private IEnumerator WaveRoutine()
    {
        Debug.Log("웨이브 시작 준비...");
        yield return new WaitForSeconds(2f);

        for (int i = 0; i < enemiesPerWave; i++)
        {
            Instantiate(enemyPrefab, transform.position, Quaternion.identity);
            Debug.Log($"적 {i + 1}/{enemiesPerWave} 생성 (t={Time.time:F1})");
            yield return _wait;
        }
        Debug.Log("웨이브 완료");
    }
}
```

```text
웨이브 시작 준비...
적 1/5 생성 (t=2.0)
적 2/5 생성 (t=2.5)
적 3/5 생성 (t=3.0)
적 4/5 생성 (t=3.5)
적 5/5 생성 (t=4.0)
웨이브 완료
```

### 시간 기반 보간 코루틴

```csharp
using System.Collections;
using UnityEngine;

public class FadeOut : MonoBehaviour
{
    [SerializeField] private CanvasGroup group;
    [SerializeField] private float duration = 1.5f;

    public void Play() => StartCoroutine(Fade(1f, 0f, duration));

    private IEnumerator Fade(float from, float to, float time)
    {
        float elapsed = 0f;
        while (elapsed < time)
        {
            elapsed += Time.unscaledDeltaTime;
            group.alpha = Mathf.Lerp(from, to, elapsed / time);
            yield return null;               // 한 프레임 쉬기
        }
        group.alpha = to;
        group.gameObject.SetActive(false);
    }
}
```

### 코루틴의 수명 규칙

- 코루틴은 **시작한 MonoBehaviour에 소속**됩니다. 그 스크립트의 GameObject가 **비활성화/파괴**되면 코루틴은 자동으로 중단됩니다. (`enabled=false`로는 중단되지 않음)
- `Time.timeScale = 0`이면 `WaitForSeconds`는 진행되지 않습니다.
- `StopAllCoroutines()`는 해당 스크립트의 모든 코루틴을 중단합니다.
- 예외가 발생하면 해당 코루틴만 종료되고 에러 로그가 남습니다.
- 반환값을 가질 수 없습니다. 결과가 필요하면 콜백이나 필드를 사용합니다.

### 코루틴 vs async/await (Awaitable)

Unity 6는 `Awaitable` 클래스를 제공해 `async/await`를 게임 루프에 자연스럽게 통합합니다.

```csharp
using UnityEngine;

public class AwaitableDemo : MonoBehaviour
{
    private async void Start()
    {
        Debug.Log("시작");
        await Awaitable.WaitForSecondsAsync(1.5f, destroyCancellationToken);
        Debug.Log("1.5초 경과");
        await Awaitable.NextFrameAsync(destroyCancellationToken);
        Debug.Log("다음 프레임");
    }
}
```

| 비교 | 코루틴 | Awaitable (async/await) |
| --- | --- | --- |
| 반환값 | 불가 | `Awaitable<T>` 가능 |
| 예외 처리 | 제한적 | `try/catch` 가능 |
| 취소 | `StopCoroutine`, 오브젝트 파괴 | `CancellationToken` (`destroyCancellationToken`) |
| 학습 난이도 | 낮음 | 중간 (async 개념 필요) |
| 권장 | 단순 시간 흐름 | 비동기 로딩, 네트워크, 복잡한 흐름 |

> **주의:** `async void` 메서드에서 `destroyCancellationToken`을 전달하지 않으면 오브젝트가 파괴된 뒤에도 코드가 이어져 `MissingReferenceException`이 발생할 수 있습니다.

---

## 3.6 스크립트 실행 순서(Execution Order)

서로 다른 스크립트의 같은 이벤트 함수(예: 두 `Awake`)의 호출 순서는 **기본적으로 정의되지 않습니다**. 이 때문에 "A가 먼저 초기화되어야 B가 동작한다"는 가정이 때때로 깨집니다.

### 해결 방법 1: Awake/Start로 단계 분리

가장 권장하는 방법입니다. 자기 초기화는 `Awake`, 타 객체 참조는 `Start`에 둡니다.

### 해결 방법 2: [DefaultExecutionOrder]

```csharp
using UnityEngine;

[DefaultExecutionOrder(-100)]   // 숫자가 작을수록 먼저 실행 (기본 0)
public class GameBootstrap : MonoBehaviour
{
    public static GameBootstrap Instance { get; private set; }

    private void Awake()
    {
        if (Instance != null && Instance != this)
        {
            Destroy(gameObject);
            return;
        }
        Instance = this;
        DontDestroyOnLoad(gameObject);
        Debug.Log("GameBootstrap 초기화");
    }
}

[DefaultExecutionOrder(100)]
public class UiPresenter : MonoBehaviour
{
    private void Awake() => Debug.Log("UiPresenter 초기화 (Bootstrap 이후 보장)");
}
```

```text
GameBootstrap 초기화
UiPresenter 초기화 (Bootstrap 이후 보장)
```

`Edit → Project Settings → Script Execution Order`에서도 설정할 수 있으나, 코드에 남는 `DefaultExecutionOrder`가 팀 협업에 더 유리합니다.

> **참고:** 실행 순서는 같은 종류의 이벤트 함수 내에서만 의미가 있습니다. `Awake`와 `Start`의 선후는 순서 설정과 무관하게 항상 모든 `Awake` 이후에 `Start`입니다.

---

## 3.7 오브젝트 생성과 파괴의 타이밍

| 호출 | 효과 | 주의 |
| --- | --- | --- |
| `Instantiate(prefab)` | 복제 생성. 즉시 `Awake`, `OnEnable` 호출 | 프리팹이 비활성이면 호출되지 않음 |
| `Destroy(obj)` | **프레임 끝에** 파괴 예약 | 같은 프레임에는 아직 존재 |
| `Destroy(obj, t)` | `t`초 뒤 파괴 | 취소 불가(오브젝트 비활성이어도 진행) |
| `DestroyImmediate` | 즉시 파괴 | 에디터 스크립트 전용 |
| `DontDestroyOnLoad(obj)` | 씬 전환 후에도 유지 | 중복 생성 방지 로직 필요 |

```csharp
using UnityEngine;

public class DestroyTiming : MonoBehaviour
{
    private void Start()
    {
        var go = new GameObject("Temp");
        Destroy(go);
        Debug.Log($"Destroy 직후 null? {go == null}");      // False (프레임 끝에 파괴)
        StartCoroutine(Check(go));
    }

    private System.Collections.IEnumerator Check(GameObject go)
    {
        yield return null;
        Debug.Log($"다음 프레임 null? {go == null}");        // True
    }
}
```

```text
Destroy 직후 null? False
다음 프레임 null? True
```

---

## 3.8 안정적인 스크립트 작성 습관

### 성능과 GC

1. `Update`에서 `new`로 배열/리스트/문자열을 반복 생성하지 않습니다.
2. 문자열 연결 `+` 대신 필요 시 `StringBuilder`, 로그는 빌드에서 제거(`[Conditional("UNITY_EDITOR")]`)합니다.
3. `WaitForSeconds`는 캐싱합니다.
4. `Camera.main`은 최신 Unity에서 캐싱되지만, 습관적으로 `Awake`에서 필드에 저장하면 안전합니다.
5. 빈 `Update()`는 삭제합니다. 선언만 있어도 호출 비용이 생깁니다.

```csharp
using System.Diagnostics;
using UnityEngine;
using Debug = UnityEngine.Debug;

public static class Log
{
    [Conditional("UNITY_EDITOR"), Conditional("DEVELOPMENT_BUILD")]
    public static void D(string message) => Debug.Log(message);
}
```

### null 안전성

```csharp
using UnityEngine;

public class SafeTarget : MonoBehaviour
{
    [SerializeField] private Transform target;

    private void Update()
    {
        // UnityEngine.Object는 파괴되면 == null 이 true가 된다 (오버로딩)
        if (target == null) return;
        transform.LookAt(target);
    }
}
```

### 에디터에서의 값 검증: OnValidate

```csharp
using UnityEngine;

public class SpawnConfig : MonoBehaviour
{
    [SerializeField] private int count = 5;
    [SerializeField] private float interval = 1f;

    private void OnValidate()
    {
        count = Mathf.Max(1, count);
        interval = Mathf.Max(0.1f, interval);
    }
}
```

### 흔한 함정

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| `Start`에서 다른 오브젝트 값이 비어 있음 | 대상이 비활성이라 `Awake` 미실행 | 활성 상태 확인, 초기화 순서 설계 |
| 정지 후에도 이벤트가 호출됨 | `OnDisable`에서 구독 해제 누락 | 구독/해제 쌍 맞추기 |
| 이동 속도가 기기마다 다름 | `deltaTime` 미사용 | 속도 × `Time.deltaTime` |
| 물리 오브젝트가 떨림 | `Update`에서 Rigidbody 조작 | `FixedUpdate`로 이동 |
| 코루틴이 멈춤 | GameObject 비활성화 | 항상 활성인 매니저에서 실행 |
| 스크립트가 Add Component 목록에 없음 | 파일명≠클래스명, 컴파일 오류 | 이름 일치, Console 확인 |
| 첫 프레임에 `deltaTime`이 이상하게 큼 | 로딩 후 첫 프레임 | 필요 시 `Time.maximumDeltaTime` 조정 |

---

## 요약

- 스크립트는 `MonoBehaviour`를 상속하며, 엔진이 **이벤트 함수**를 정해진 순서로 호출한다.
- 순서: `Awake → OnEnable → Start → (FixedUpdate)* → Update → LateUpdate → OnDisable → OnDestroy`.
- `Awake`는 자기 초기화, `Start`는 다른 객체와의 연결, `OnEnable/OnDisable`은 구독 짝 맞추기에 사용한다.
- 입력은 `Update`, 물리는 `FixedUpdate`, 카메라 추적은 `LateUpdate`에 둔다.
- 이동·회전·타이머는 `Time.deltaTime`으로 **프레임 독립적**으로 만든다. 일시정지 중 UI는 `unscaledDeltaTime`.
- 코루틴은 시간 흐름을 순차 코드로 표현하며, 소유 오브젝트가 비활성화되면 중단된다. Unity 6의 `Awaitable`은 async/await 대안이다.
- 실행 순서는 `Awake/Start` 분리와 `[DefaultExecutionOrder]`로 제어한다.

---

## 연습문제

1. **생명주기 추적:** `LifecycleLogger`를 두 개의 GameObject에 붙이고, 하나는 비활성 상태로 시작해 3초 뒤 `SetActive(true)`가 되도록 해 보세요. 로그에서 `Awake`와 `OnEnable`, `Start`의 호출 시점이 어떻게 달라지는지 표로 정리하세요.
2. **프레임 독립 이동:** `Update`에서 `deltaTime`을 곱하지 않은 이동과 곱한 이동 두 큐브를 만들고, `Application.targetFrameRate`를 30과 144로 바꿔 가며 이동 거리 차이를 측정하세요.
3. **코루틴 신호등:** 빨강(3초) → 초록(3초) → 노랑(1초)을 반복하는 `TrafficLight` 코루틴을 작성하세요. `SetActive(false)` 후 다시 켰을 때 정상 재시작되도록 `OnEnable`에서 시작하세요.
4. **실행 순서 해결:** `ServiceLocator`(`DefaultExecutionOrder(-200)`)가 서비스를 등록하고, 여러 `Consumer` 스크립트가 `Start`에서 서비스를 조회하는 구조를 작성한 뒤, 순서 설정을 제거했을 때 발생할 수 있는 문제를 설명해 보세요.

---

[◀ 이전: 2장. GameObject와 Component 아키텍처](ch02-GameObject와Component아키텍처.md) | [📖 목차](00-목차.md) | [다음: 4장. Transform, 좌표계, 입력 시스템 ▶](ch04-Transform_좌표계_입력시스템.md)
