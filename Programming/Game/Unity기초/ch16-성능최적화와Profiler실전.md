# 16장. 성능 최적화와 Profiler 실전

[◀ 이전: 15장. 셰이더 기초와 URP 파이프라인](ch15-셰이더기초와URP파이프라인.md) | [📖 목차](00-목차.md) | [다음: 17장. 테스트, 빌드, 크로스플랫폼 배포 ▶](ch17-테스트_빌드_크로스플랫폼배포.md)

---

기능이 모두 동작하는 게임을 만드는 것과, 목표 기기에서 **안정적인 프레임레이트(60fps/120fps)와 낮은 발열·메모리 점유율**로 부드럽게 돌아가는 게임을 만드는 것은 전혀 다른 문제입니다. 이 장에서는 추측이 아닌 **데이터 기반 측정(Profiling)**으로 병목을 찾고, Unity 6 LTS의 **Profiler**, **Frame Debugger**, **GC 할당 제거**, **오브젝트 풀링**, **SRP Batcher / GPU Instancing**을 실전에 적용하는 방법을 다룹니다.

---

## 16.1 성능 최적화의 원칙: 측정 먼저, 최적화는 나중에

최적화의 제1원칙은 **"측정하지 않은 코드는 최적화하지 마라"**입니다. 직관에 의존해 코드 일부를 복잡하게 고쳤다가, 정작 병목이 GPU 오버드로나 UI 리빌드에 있었다면 시간만 낭비한 셈입니다.

### 프레임 버짓(Frame Budget) 이해하기

목표 프레임레이트(FPS)에 따라 한 프레임을 완성하는 데 쓸 수 있는 시간 상한이 정해집니다.

| 목표 FPS | 프레임 버짓 | 주요 타깃 플랫폼 | 비고 |
| --- | --- | --- | --- |
| 30 FPS | `33.33 ms` | 저사양 모바일, 배터리 절약 모드 | 액션 게임에서는 응답성 저하 체감 |
| 60 FPS | `16.67 ms` | PC, 콘솔, 중·고사양 모바일 기본 | 표준 목표 버짓 |
| 120 FPS | `8.33 ms` | 고주사율 모바일, 경쟁형 PC 게임 | GC 스파이크·오버드로에 극도로 민감 |

한 프레임은 크게 **CPU 메인 스레드**, **CPU 렌더 스레드**, **GPU**가 병렬 파이프라인으로 처리합니다. 가장 오래 걸리는 구간이 전체 FPS를 결정합니다.

```text
Frame N:   [CPU 로직 / 물리 / 애니메이션] ---> [렌더 커맨드 제출] ---> [GPU 래스터/셰이더]
병목 판별:
  - CPU 시간이 버짓 초과 -> CPU 바운드 (스크립트, 물리, GC, 드로우콜 제출 비용)
  - GPU 시간이 버짓 초과 -> GPU 바운드 (오버드로, 고해상도 섀도우, 복잡한 프래그먼트 셰이더)
```

> **주의**: Unity 에디터에서 측정한 프레임 시간에는 에디터 UI, 씬 뷰 렌더링, 도메인 오버헤드가 섞여 있습니다. 최종 성능 판단은 반드시 **Development Build + Autoconnect Profiler**로 실제 타깃 기기(또는 스탠드얼론 빌드)에서 수행해야 합니다.

---

## 16.2 Unity Profiler 실전 활용

Unity 6 LTS에서는 `Window > Analysis > Profiler` 메뉴로 Profiler를 엽니다. 프로파일러는 프레임별 CPU, 메모리, 렌더링, 물리, 오디오, UI 비용을 타임라인으로 보여줍니다.

### 핵심 모듈과 읽는 법

| 모듈 | 확인해야 할 핵심 지표 | 대표 병목 신호 |
| --- | --- | --- |
| **CPU Usage** | `Update.ScriptRunBehaviourUpdate`, `GC.Alloc`, `Camera.Render` | 프레임마다 `GC.Alloc` 발생, 특정 메서드가 3ms 이상 점유 |
| **Rendering** | `Batches`, `SetPass Calls`, `Triangles`, `Shadow Casters` | `SetPass Calls` 급증, 불필요한 그림자 캐스터 과다 |
| **Memory** | `GC Used`, `GC Reserved`, `Total Used`, `Texture2D` | 시간이 지날수록 계단식으로 증가하는 메모리(누수) |
| **Physics / Physics 2D** | `FixedUpdate.PhysicsFixedUpdate`, 활성 Rigidbody 수 | `FixedUpdate`가 한 프레임에 여러 번 반복(Death Spiral) |
| **UI / UI Details** | `Canvas.BuildBatch`, `Canvas.SendWillRenderCanvases` | 매 프레임 값이 변하는 텍스트가 전체 대형 Canvas를 리빌드 |

### Deep Profile 사용 시 주의점

상단 툴바의 **Deep Profile**을 켜면 모든 C# 메서드 호출을 자동 계측할 수 있지만, 계측 오버헤드 때문에 실제 프레임 시간보다 3~10배 느려집니다. **어느 메서드가 자주 호출되는지** 구조만 파악한 뒤, 정확한 ms 측정은 Deep Profile을 끄고 **`ProfilerMarker`**로 필요한 구간만 직접 감싸서 측정합니다.

### 커스텀 `ProfilerMarker`로 정밀 계측하기

`Unity.Profiling.ProfilerMarker`는 릴리스 빌드에서 오버헤드가 거의 없으며, 문자열 할당 없이 원하는 구간을 Profiler 타임라인에 표시해 줍니다.

```csharp
using System.Collections.Generic;
using Unity.Profiling;
using UnityEngine;

public sealed class EnemyAIUpdater : MonoBehaviour
{
    private static readonly ProfilerMarker s_UpdateAIMarker =
        new ProfilerMarker("Game.EnemyAI.UpdateAll");
    private static readonly ProfilerMarker s_PathCheckMarker =
        new ProfilerMarker("Game.EnemyAI.PathCheck");

    private readonly List<EnemyUnit> _units = new();

    private void Update()
    {
        using (s_UpdateAIMarker.Auto())
        {
            for (int i = 0; i < _units.Count; i++)
            {
                EnemyUnit unit = _units[i];
                if (!unit.IsActive) continue;

                using (s_PathCheckMarker.Auto())
                {
                    unit.TickAI(Time.deltaTime);
                }
            }
        }
    }
}
```

### 실전 측정 워크플로

1. `File > Build Profiles`에서 **Development Build**와 **Autoconnect Profiler**를 켜고 빌드합니다.
2. 기기에서 게임을 실행해 프레임 드롭이 발생하는 구간(예: 전투 시작 직후, 대량 이펙트 폭발)을 녹화합니다.
3. CPU Usage 그래프에서 가장 높은 스파이크 프레임을 클릭합니다.
4. 하단 패널을 **Hierarchy** 뷰로 전환하고 `Time ms` 또는 `GC Alloc` 기준으로 내림차순 정렬합니다.
5. `GC Alloc`이 `0 B`가 아닌 항목이 매 프레임 반복된다면 최우선 제거 대상입니다.

---

## 16.3 Frame Debugger와 렌더링 병목 분석

`Window > Analysis > Frame Debugger`는 한 프레임이 어떤 순서로 그려지는지 **드로우콜(Draw Call) 단위**로 쪼개서 보여줍니다. 각 단계를 클릭하면 당시 화면 상태, 사용된 셰이더/머티리얼, 그리고 **왜 이전 드로우콜과 배칭(Batching)되지 않았는지** 이유까지 확인할 수 있습니다.

### URP 배칭 전략 비교

| 기법 | 동작 원리 | 유리한 대상 | 주의점 / 한계 |
| --- | --- | --- | --- |
| **SRP Batcher** | 셰이더 변형(Variant)이 같으면 머티리얼 프로퍼티를 GPU 상수 버퍼에 유지 | URP의 대다수 정적/동적 오브젝트 (기본 활성화) | `MaterialPropertyBlock`을 쓰면 SRP Batcher에서 제외됨 |
| **GPU Instancing** | 동일 메시 + 동일 머티리얼을 인스턴스 버퍼로 묶어 1회 드로우콜로 렌더 | 풀, 나무, 바위, 총알, 수백 개의 동일 소품 | 머티리얼에서 `Enable GPU Instancing` 체크 필요 |
| **Static Batching** | 빌드/로드 시 정적 메시들을 하나의 큰 메시로 병합 | 움직이지 않는 배경 건축물, 지형 소품 | 메모리(버텍스 버퍼 복제) 증가 가능 |
| **Dynamic Batching** | 작은 동적 메시의 버텍스를 CPU에서 매 프레임 병합 | 초소형 폴리곤(300 버텍스 미만) 메시 | CPU 비용이 발생해 현대 URP에서는 보통 꺼둠 |
| **GPU Resident Drawer** | Unity 6 URP에서 GPU 주도 컬링(Forward+)으로 대량 인스턴스 드로우 자동 최적화 | 오픈월드, 대량의 정적/준정적 오브젝트 | Forward+ 렌더링 경로, Compute Shader 지원 필요 |

> **팁**: URP 프로젝트에서는 먼저 **SRP Batcher**가 정상 동작하는지 확인하고, 완전히 같은 메시·머티리얼이 수십~수천 개 반복되는 오브젝트에는 **GPU Instancing** 또는 Unity 6의 **GPU Resident Drawer**를 적용하세요.

### 오버드로(Overdraw)와 셰이더 비용 줄이기

- 반투명 파티클이나 UI 배경이 화면 전체를 여러 겹 덮으면 같은 픽셀의 프래그먼트 셰이더가 수차례 실행됩니다.
- Scene 뷰의 렌더 모드를 **Overdraw** 또는 **Render Pipeline Debug > Rendering Debugger**로 전환해 과도하게 밝은(중첩된) 영역을 찾아내세요.
- 보이지 않는 투명 UI는 `Image.enabled = false` 또는 `CanvasGroup.alpha = 0`과 함께 `blocksRaycasts = false`로 관리하고, 단순 배경 `Image`의 **Raycast Target**은 해제해 입력 검사 비용도 줄입니다.

---

## 16.4 메모리 관리와 가비지 컬렉션(GC) 스파이크 제거

C#의 관리 힙(Managed Heap)에 객체를 할당하고 더 이상 참조하지 않으면, Unity의 가비지 컬렉터(Boehm GC)가 이를 수거합니다. GC 실행 순간 **수 밀리초~수십 밀리초의 프레임 정지(GC Spike)**가 발생할 수 있으므로, `Update`/`FixedUpdate` 같은 핫 패스(Hot Path)에서는 **프레임당 GC 할당 `0 B`**를 목표로 삼아야 합니다.

### 흔한 GC 할당 원인과 개선 패턴

| GC 유발 패턴 | 문제 이유 | 개선 방법 |
| --- | --- | --- |
| 매 프레임 문자열 결합 (`"HP: " + hp`) | 새 `string` 객체 할당 | 값이 바뀔 때만 갱신, `StringBuilder` 또는 TMP `SetText("{0}", hp)` |
| `Physics.RaycastAll` / `OverlapSphere` | 매 호출마다 새 배열 반환 | `Physics.RaycastNonAlloc` / `OverlapSphereNonAlloc` + 사전 할당 버퍼 |
| `GetComponents<T>()` | 배열 반환 오버로드 사용 시 할당 | `GetComponents(List<T>)` 오버로드와 재사용 리스트 사용 |
| `new WaitForSeconds(0.5f)` 반복 | 코루틴 루프마다 객체 생성 | `readonly` 필드로 캐싱해 재사용 |
| `Update` 내 LINQ (`Where`, `Select`, `ToList`) | 열거자/클로저/컬렉션 할당 | 일반 `for` 루프 사용 |
| 값 타입을 `object` / 비제네릭 컬렉션에 저장 | 박싱(Boxing) 발생 | 제네릭 `List<T>`, `Dictionary<K, V>` 사용 |
| `gameObject.tag == "Player"` | 내부적으로 문자열 복사본 할당 가능 | `gameObject.CompareTag("Player")` 사용 |

### 개선 전 vs 개선 후 실전 코드

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public sealed class SensorOptimizer : MonoBehaviour
{
    [SerializeField] private LayerMask _enemyMask;
    [SerializeField] private float _radius = 8f;

    // 사전 할당 버퍼로 매 프레임 GC 할당 제거
    private readonly Collider[] _hitBuffer = new Collider[32];
    private readonly WaitForSeconds _scanInterval = new WaitForSeconds(0.25f);
    private readonly List<Transform> _cachedTargets = new List<Transform>(32);

    private void OnEnable()
    {
        StartCoroutine(ScanRoutine());
    }

    private IEnumerator ScanRoutine()
    {
        while (true)
        {
            ScanNearbyEnemies();
            yield return _scanInterval; // 캐싱된 WaitForSeconds 재사용
        }
    }

    private void ScanNearbyEnemies()
    {
        _cachedTargets.Clear(); // 새 리스트 생성 대신 Clear()로 용량(Capacity) 재사용

        int count = Physics.OverlapSphereNonAlloc(
            transform.position,
            _radius,
            _hitBuffer,
            _enemyMask,
            QueryTriggerInteraction.Ignore
        );

        for (int i = 0; i < count; i++)
        {
            Collider col = _hitBuffer[i];
            if (col.CompareTag("Enemy"))
            {
                _cachedTargets.Add(col.transform);
            }
        }
    }
}
```

### 점진적 GC(Incremental GC) 활용

`Project Settings > Player > Other Settings > Use Incremental GC`를 활성화하면 GC 작업을 한 프레임에 몰아서 실행하지 않고 여러 프레임에 잘게 나눠 수행합니다. 단, 이는 스파이크를 완화해 주는 안전망일 뿐이며 **근본적인 GC 할당 자체를 줄이는 작업**을 대체하지는 못합니다.

---

## 16.5 오브젝트 풀링(`UnityEngine.Pool.ObjectPool<T>`) 실전 구현

총알, 적 유닛, 데미지 텍스트, 피격 VFX처럼 **생성(`Instantiate`)과 파괴(`Destroy`)가 빈번한 오브젝트**는 메모리 파편화와 CPU 스파이크의 주범입니다. Unity 내장 `UnityEngine.Pool.ObjectPool<T>`를 사용하면 안전하고 표준화된 풀을 손쉽게 구축할 수 있습니다.

```csharp
using System;
using UnityEngine;
using UnityEngine.Pool;

public sealed class PooledProjectile : MonoBehaviour
{
    [SerializeField] private float _speed = 24f;
    [SerializeField] private float _maxLifetime = 3f;

    private float _elapsed;
    private Action<PooledProjectile> _onRelease;

    public void Initialize(Vector3 position, Quaternion rotation, Action<PooledProjectile> onRelease)
    {
        transform.SetPositionAndRotation(position, rotation);
        _elapsed = 0f;
        _onRelease = onRelease;
    }

    private void Update()
    {
        transform.position += transform.forward * (_speed * Time.deltaTime);
        _elapsed += Time.deltaTime;

        if (_elapsed >= _maxLifetime)
        {
            ReleaseSelf();
        }
    }

    private void OnTriggerEnter(Collider other)
    {
        // 충돌 처리 후 풀로 반환
        ReleaseSelf();
    }

    public void ReleaseSelf()
    {
        if (_onRelease == null) return;
        Action<PooledProjectile> callback = _onRelease;
        _onRelease = null; // 중복 반환 방지
        callback.Invoke(this);
    }
}
```

이제 `ObjectPool<PooledProjectile>`를 관리하는 발사체 매니저를 작성합니다.

```csharp
using UnityEngine;
using UnityEngine.Pool;

public sealed class ProjectilePoolManager : MonoBehaviour
{
    [SerializeField] private PooledProjectile _prefab;
    [SerializeField] private int _defaultCapacity = 32;
    [SerializeField] private int _maxSize = 128;

    private ObjectPool<PooledProjectile> _pool;

    private void Awake()
    {
        _pool = new ObjectPool<PooledProjectile>(
            createFunc: CreateItem,
            actionOnGet: OnGetItem,
            actionOnRelease: OnReleaseItem,
            actionOnDestroy: OnDestroyItem,
            collectionCheck: true, // 에디터/개발 중 중복 반환 감지
            defaultCapacity: _defaultCapacity,
            maxSize: _maxSize
        );
    }

    private PooledProjectile CreateItem()
    {
        PooledProjectile instance = Instantiate(_prefab, transform);
        instance.gameObject.SetActive(false);
        return instance;
    }

    private void OnGetItem(PooledProjectile item) => item.gameObject.SetActive(true);
    private void OnReleaseItem(PooledProjectile item) => item.gameObject.SetActive(false);
    private void OnDestroyItem(PooledProjectile item) => Destroy(item.gameObject);

    public PooledProjectile Spawn(Vector3 position, Quaternion rotation)
    {
        PooledProjectile item = _pool.Get();
        item.Initialize(position, rotation, Release);
        return item;
    }

    private void Release(PooledProjectile item) => _pool.Release(item);

    private void OnDestroy() => _pool?.Dispose();
}
```

> **실전 팁**: `ReleaseSelf()`에서 `_onRelease`를 `null`로 비워 두면 한 발사체가 같은 프레임에 두 개의 콜라이더와 충돌해도 `ObjectPool`에 두 번 반환되는 예외(`collectionCheck: true`)를 완벽히 차단할 수 있습니다. 또한 씬 전환 시 풀 내부 오브젝트를 정리하려면 `OnDestroy()`에서 `_pool?.Dispose()`를 호출하세요.

---

## 16.6 실전 코드 최적화 패턴 & 자주 겪는 함정

핫 패스에서 작은 습관들이 모여 큰 차이를 만듭니다.

1. **거리 비교는 `sqrMagnitude` 사용**: `Vector3.Distance(a, b) < r`은 제곱근(`Mathf.Sqrt`) 연산을 포함합니다. `(a - b).sqrMagnitude < r * r`로 바꾸면 훨씬 빠릅니다.
2. **문자열 키 대신 정수 해시 캐싱**: Animator 파라미터와 Shader 프로퍼티는 `static readonly int`로 미리 해시해 둡니다.
3. **빈 `Update()` / `FixedUpdate()` 제거**: 본문이 비어 있는 `Update()`도 네이티브-매니지드 전환(C++ → C#) 비용을 매 프레임 지불합니다.
4. **`Canvas` 분할**: 자주 바뀌는 HUD(체력 바, 타이머, 점수)와 거의 바뀌지 않는 배경 UI를 서로 다른 `Canvas`로 분리해 리빌드 범위를 최소화하세요.

```csharp
using UnityEngine;

public sealed class FastVisualDriver : MonoBehaviour
{
    private static readonly int s_SpeedHash = Animator.StringToHash("Speed");
    private static readonly int s_FlashColorId = Shader.PropertyToID("_FlashColor");

    [SerializeField] private Animator _animator;
    [SerializeField] private Renderer _renderer;

    private Material _runtimeMaterial;

    private void Awake()
    {
        // 주의: .material 접근은 인스턴스 복제를 만들므로 1회만 캐싱하고
        // SRP Batcher를 유지하려면 MaterialPropertyBlock 대신 공유/캐싱 전략을 일관되게 선택
        _runtimeMaterial = _renderer.material;
    }

    public void UpdateSpeed(float speed)
    {
        _animator.SetFloat(s_SpeedHash, speed);
    }

    public void SetFlash(Color color)
    {
        _runtimeMaterial.SetColor(s_FlashColorId, color);
    }

    private void OnDestroy()
    {
        if (_runtimeMaterial != null)
        {
            Destroy(_runtimeMaterial);
        }
    }
}
```

> **주의**: `_renderer.material`로 런타임 복제본을 만들었다면 오브젝트가 파괴될 때 `Destroy(_runtimeMaterial)`로 명시적 해제해야 메모리 누수를 막을 수 있습니다.

---

## 16.7 Unity 6 최적화 체크리스트

| 영역 | 점검 항목 | 권장 기준 / 도구 |
| --- | --- | --- |
| **측정** | 타깃 기기 Development Build 프로파일링 | Profiler + Frame Debugger |
| **CPU** | 핫 패스 GC 할당 제거 | `GC.Alloc = 0 B/frame` 목표 |
| **오브젝트** | 반복 생성/파괴 오브젝트 풀링 | `UnityEngine.Pool.ObjectPool<T>` |
| **물리** | `Fixed Timestep` 및 Layer Collision Matrix 최소화 | 불필요한 레이어 쌍 체크 해제 |
| **렌더링** | SRP Batcher 유지, 동일 다량 메시 GPU Instancing | Frame Debugger로 배칭 깨짐 확인 |
| **UI** | 동적/정적 `Canvas` 분리, 불필요한 Raycast Target OFF | UI Details 모듈에서 리빌드 확인 |
| **텍스처/메시** | 플랫폼별 압축(ASTC/BC7), Mipmaps, Read/Write OFF | Import Settings & Memory Profiler |

---

## 요약

- 최적화는 반드시 **타깃 기기 빌드 + Profiler 측정**으로 CPU/GPU 병목을 구분한 뒤 진행해야 합니다.
- **Frame Debugger**로 드로우콜과 배칭 실패 원인을 확인하고, URP에서는 **SRP Batcher**, **GPU Instancing**, Unity 6의 **GPU Resident Drawer**를 상황에 맞게 조합합니다.
- 핫 패스에서는 `NonAlloc` 물리 API, `WaitForSeconds` 캐싱, `CompareTag`, 재사용 리스트, **`ObjectPool<T>`**로 **GC 스파이크**를 원천 차단합니다.
- `ProfilerMarker`, 해시 캐싱(`StringToHash`, `PropertyToID`), `Canvas` 분할, 런타임 머티리얼 해제 같은 작은 습관이 안정적인 60/120fps의 핵심입니다.

---

## 연습문제

1. 본인의 씬에 **빈약한 성능 테스트 장면**(예: 총알 200발을 매초 `Instantiate`/`Destroy`)을 만들고, `ObjectPool<T>` 적용 전후의 Profiler `GC.Alloc` 수치와 `Time ms`를 표로 비교해 보세요.
2. `SensorOptimizer`와 유사하게 매 프레임 `Physics.OverlapSphere`와 LINQ로 가장 가까운 적을 찾던 코드를 `OverlapSphereNonAlloc` + `sqrMagnitude` + `for` 루프로 리팩터링해 `GC.Alloc`을 `0 B`로 만드세요.
3. Frame Debugger를 열어 씬의 `SetPass Calls`가 가장 크게 튀는 구간을 찾고, 셰이더/머티리얼 공유 또는 GPU Instancing 활성화로 드로우콜이 몇 건 줄어드는지 기록해 보세요.
4. `ProfilerMarker` 2개 이상을 사용해 AI 업데이트와 UI 갱신 구간을 분리 계측하고, Development Build에서 어떤 구간이 프레임 버짓의 가장 큰 비중을 차지하는지 분석해 보세요.

---

[◀ 이전: 15장. 셰이더 기초와 URP 파이프라인](ch15-셰이더기초와URP파이프라인.md) | [📖 목차](00-목차.md) | [다음: 17장. 테스트, 빌드, 크로스플랫폼 배포 ▶](ch17-테스트_빌드_크로스플랫폼배포.md)
