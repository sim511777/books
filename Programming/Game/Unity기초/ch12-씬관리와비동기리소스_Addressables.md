# 12장. 씬 관리와 비동기 리소스 (Addressables)

[◀ 이전: 11장. 프리팹과 ScriptableObject 설계](ch11-프리팹과ScriptableObject설계.md) | [📖 목차](00-목차.md) | [다음: 13장. 카메라 (Cinemachine)와 AI 내비게이션 ▶](ch13-카메라_Cinemachine과AI내비게이션.md)

---

규모가 커지는 게임에서 모든 레벨, 텍스처, 오디오, 프리팹을 단일 씬이나 `Resources` 폴더에 몰아넣으면 초기 로딩 시간 폭증, 메모리 부족(OOM), 패치 용량 증가라는 세 가지 문제를 동시에 마주하게 됩니다. Unity 6 LTS에서는 `SceneManager` 기반의 멀티 씬 아키텍처와 `Awaitable` 비동기 흐름, 그리고 **Addressables** 시스템을 결합하여 필요한 순간에만 리소스를 메모리에 올리고 정확하게 해제하는 구조를 표준으로 권장합니다.

이번 장에서는 동기·비동기 씬 전환 전략부터 Additive 씬 설계, `Resources`의 한계와 Addressables 내부 아키텍처, 참조 카운팅 기반 메모리 관리, 원격 콘텐츠 카탈로그 패치까지 실무 파이프라인 전반을 다룹니다.

---

## 12.1 씬(Scene) 생명주기와 멀티 씬 아키텍처

### 단일 씬(Single) vs 추가 씬(Additive) 로딩

`SceneManager.LoadScene`은 크게 두 가지 모드로 동작합니다.

| 항목 | `LoadSceneMode.Single` | `LoadSceneMode.Additive` |
| --- | --- | --- |
| 기존 씬 처리 | 현재 열린 모든 씬 언로드(`DontDestroyOnLoad` 제외) | 기존 씬을 유지한 채 새 씬을 계층 구조에 추가 |
| 주 용도 | 타이틀 → 로비 → 인게임 같은 명확한 화면 전환 | 오픈 월드 스트리밍, 공통 매니저 씬 유지, UI 전용 씬 분리 |
| 라이팅/스카이박스 | 새 씬의 RenderSettings 자동 적용 | `SceneManager.SetActiveScene()` 호출 필요 |
| 메모리 제어 | 씬 전환 시 일괄 해제(단, 정적 참조 누수 주의) | 씬별 `UnloadSceneAsync()`로 세밀한 해제 가능 |

실무에서는 게임 전역 상태를 관리하는 **Persistent(Bootstrap) 씬**을 항상 유지하고, 실제 월드·UI·오디오 씬을 `Additive`로 교체하는 구조를 많이 사용합니다. 이 방식은 `DontDestroyOnLoad` 남용으로 인한 중복 매니저 버그를 줄이고, 에디터에서 특정 레벨 씬만 독립적으로 테스트하기에도 유리합니다.

```mermaid
flowchart LR
    Boot["00_Bootstrap (상시 유지)<br/>GameManager / Audio / Save"] --> Title["01_Title (Additive)"]
    Boot --> Hub["02_Hub (Additive)"]
    Boot --> Stage["03_Stage_01 (Additive)"]
    Boot --> HUD["10_UI_HUD (Additive)"]
```

### Unity 6 `Awaitable` 기반 비동기 씬 로더

과거에는 `IEnumerator` 코루틴과 `yield return asyncOp` 패턴을 주로 사용했지만, Unity 6에서는 할당(GC Alloc)이 거의 없는 네이티브 비동기 타입인 `Awaitable`을 `async/await`와 함께 사용할 수 있습니다. 다음은 로딩 화면 표시, 진행률 보간, 최소 대기 시간 보장, 활성 씬 전환까지 처리하는 실무형 씬 로더입니다.

```csharp
using System;
using System.Threading;
using UnityEngine;
using UnityEngine.SceneManagement;

public sealed class SceneTransitionService : MonoBehaviour
{
    [SerializeField] private CanvasGroup loadingOverlay;
    [SerializeField] private float fadeDuration = 0.25f;

    public event Action<float> OnProgressChanged;

    private bool _isTransitioning;
    private string _currentContentScene;

    public async Awaitable TransitionAdditiveAsync(
        string nextSceneName,
        CancellationToken cancellationToken = default)
    {
        if (_isTransitioning) return;
        _isTransitioning = true;

        try
        {
            await FadeOverlayAsync(0f, 1f, cancellationToken);
            OnProgressChanged?.Invoke(0f);

            // 1. 이전 콘텐츠 씬 언로드
            if (!string.IsNullOrEmpty(_currentContentScene))
            {
                AsyncOperation unloadOp = SceneManager.UnloadSceneAsync(_currentContentScene);
                if (unloadOp != null)
                {
                    while (!unloadOp.isDone)
                    {
                        cancellationToken.ThrowIfCancellationRequested();
                        await Awaitable.NextFrameAsync(cancellationToken);
                    }
                }
            }

            // 2. 새 콘텐츠 씬 비동기 로드 (활성화는 잠시 보류)
            AsyncOperation loadOp = SceneManager.LoadSceneAsync(nextSceneName, LoadSceneMode.Additive);
            if (loadOp == null)
            {
                throw new InvalidOperationException($"씬을 찾을 수 없습니다: {nextSceneName}");
            }

            loadOp.allowSceneActivation = false;

            while (loadOp.progress < 0.9f)
            {
                cancellationToken.ThrowIfCancellationRequested();
                // Unity는 allowSceneActivation=false일 때 progress가 0.9에서 멈춘다.
                OnProgressChanged?.Invoke(loadOp.progress / 0.9f);
                await Awaitable.NextFrameAsync(cancellationToken);
            }

            OnProgressChanged?.Invoke(1f);
            loadOp.allowSceneActivation = true;

            while (!loadOp.isDone)
            {
                await Awaitable.NextFrameAsync(cancellationToken);
            }

            // 3. 활성 씬 지정 (라이팅, Instantiate 기본 대상 씬 결정)
            Scene loadedScene = SceneManager.GetSceneByName(nextSceneName);
            if (loadedScene.IsValid())
            {
                SceneManager.SetActiveScene(loadedScene);
            }

            _currentContentScene = nextSceneName;

            // 4. 미사용 에셋 정리 (전환 구간에서만 제한적으로 호출)
            await Resources.UnloadUnusedAssets();
            await FadeOverlayAsync(1f, 0f, cancellationToken);
        }
        finally
        {
            _isTransitioning = false;
        }
    }

    private async Awaitable FadeOverlayAsync(
        float from,
        float to,
        CancellationToken cancellationToken)
    {
        if (loadingOverlay == null) return;

        loadingOverlay.blocksRaycasts = true;
        float elapsed = 0f;

        while (elapsed < fadeDuration)
        {
            cancellationToken.ThrowIfCancellationRequested();
            elapsed += Time.unscaledDeltaTime;
            float t = Mathf.Clamp01(elapsed / fadeDuration);
            loadingOverlay.alpha = Mathf.Lerp(from, to, t);
            await Awaitable.NextFrameAsync(cancellationToken);
        }

        loadingOverlay.alpha = to;
        loadingOverlay.blocksRaycasts = to > 0.01f;
    }
}
```

> **주의**: `loadOp.allowSceneActivation = false` 상태에서는 `loadOp.progress`가 `0.9f`에서 멈춥니다. `0.9f`를 기준으로 정규화(`progress / 0.9f`)해야 로딩 바가 90%에서 멈춘 것처럼 보이지 않습니다. 또한 전환 중에는 `Time.timeScale`이 `0`일 수 있으므로 페이드 연출은 `Time.unscaledDeltaTime`을 사용해야 합니다.

### 씬 전환 시 자주 겪는 함정

- **활성 씬 미지정**: Additive로 레벨 씬을 불러온 뒤 `SetActiveScene()`을 호출하지 않으면 런타임에 `Instantiate()`된 오브젝트가 Bootstrap 씬에 쌓여 다음 스테이지로 넘어가도 파괴되지 않습니다.
- **`Resources.UnloadUnusedAssets()` 남용**: 이 메서드는 힙의 모든 오브젝트 그래프를 스캔하므로 프레임 스파이크가 큽니다. 게임플레이 도중이 아니라 로딩 화면이 가려진 시점에만 호출하십시오.
- **정적 이벤트 구독 해제 누락**: 씬이 언로드되어도 `static event`에 남아 있는 오브젝트 참조 때문에 GC와 에셋 해제가 차단됩니다. 반드시 `OnDisable` 또는 `OnDestroy`에서 구독을 해제합니다.

---

## 12.2 `Resources` 폴더의 한계와 Addressables 도입 이유

초보 단계에서는 `Resources.Load<GameObject>("Prefabs/Enemy")`가 간편해 보이지만, 상용 프로젝트에서는 Unity 공식 문서에서도 `Resources` 사용을 지양하도록 명시합니다.

| 비교 항목 | `Resources` 폴더 | Addressables |
| --- | --- | --- |
| 빌드 크기 영향 | 참조 여부와 무관하게 폴더 내 모든 에셋이 빌드에 포함 | 그룹/라벨 단위로 빌드·원격 분리 가능 |
| 메모리 해제 | 프리팹/오브젝트 단위 개별 해제 불가(`UnloadUnusedAssets` 의존) | 핸들(`AsyncOperationHandle`) 기반 참조 카운팅으로 즉시 해제 |
| 중복 에셋 | 여러 AssetBundle 간 중복 포함 시 수동 관리 필요 | 의존성 그래프를 분석해 공유 번들로 자동 분리 |
| 핫픽스/DLC | 앱 재빌드·스토어 재심사 필수 | 원격 카탈로그 + 번들 갱신만으로 리소스 패치 가능 |
| 에디터 테스트 | 실제 빌드와 로딩 경로가 유사하나 패치 시뮬레이션 불가 | Play Mode Script로 빠른 로드/빌드 시뮬레이션 전환 가능 |

### Addressables 내부 구조 이해

Addressables는 **직접적인 참조(Direct Reference)** 대신 **주소(Address) 또는 GUID(`AssetReference`)**를 통한 간접 참조 계층을 제공합니다.

```mermaid
flowchart TB
    Code["게임 코드<br/>LoadAssetAsync(key)"] --> Catalog["Content Catalog<br/>주소/라벨 → 번들 매핑"]
    Catalog --> RM["ResourceManager<br/>참조 카운팅 & 캐시"]
    RM --> BundleA["Local AssetBundle<br/>(빌드 내장)"]
    RM --> BundleB["Remote AssetBundle<br/>(CDN 캐시 다운로드)"]
    BundleA --> Asset["실제 에셋<br/>Prefab / Texture / Audio / Scene"]
    BundleB --> Asset
```

핵심 구성 요소는 다음과 같습니다.

1. **Group(그룹)**: 에셋을 어떤 AssetBundle로 묶을지, 로컬에 둘지 원격 CDN에 올릴지 결정하는 단위입니다.
2. **Label(라벨)**: 그룹과 무관하게 논리적 묶음(예: `Stage1`, `Boss`, `Locale_ko`)을 부여해 일괄 프리로드·다운로드할 때 사용합니다.
3. **Profile(프로필)**: 개발(`Local`), QA(`Staging`), 라이브(`Production`) 환경별 `BuildPath`와 `LoadPath` 변수를 관리합니다.
4. **Content Catalog**: 키(Address, Label, GUID)가 어느 번들의 어떤 의존성을 가리키는지 기록한 인덱스 파일입니다.

---

## 12.3 Addressables 설정과 실전 로딩 패턴

### 패키지 설치 및 초기 설정

Unity 에디터에서 **Window > Package Manager > Unity Registry**를 열고 `Addressables` 패키지를 설치한 뒤, **Window > Asset Management > Addressables > Groups** 창에서 **Create Addressables Settings**를 클릭합니다.

실무에서 권장하는 기본 그룹 분리 전략은 다음과 같습니다.

- **Core_Local**: 타이틀, 로딩 UI, 공통 폰트, 기본 셰이더 등 앱 실행 직후 반드시 필요한 에셋 (`Include In Build`, `Pack Together`)
- **Shared_Dependencies**: 여러 스테이지가 공통으로 참조하는 텍스처, 머티리얼, SFX
- **Stages_Remote**: 스테이지별 씬, 보스 프리팹, 배경 음악 (`Pack Separately` 또는 스테이지별 그룹 분리)

### 문자열 키 대신 `AssetReference` 사용하기

문자열 주소(`"Enemies/Goblin"`)는 오타나 이름 변경에 취약합니다. 인스펙터에서 드래그 앤 드롭으로 지정할 수 있는 `AssetReference` 계열 타입을 우선 사용하는 것이 안전합니다.

```csharp
using UnityEngine;
using UnityEngine.AddressableAssets;
using UnityEngine.ResourceManagement.AsyncOperations;

public sealed class EnemySpawner : MonoBehaviour
{
    [SerializeField] private AssetReferenceGameObject enemyPrefabRef;
    [SerializeField] private int spawnCount = 5;

    private AsyncOperationHandle<GameObject> _prefabHandle;
    private bool _hasValidHandle;

    private async void Start()
    {
        try
        {
            await PreloadAndSpawnAsync();
        }
        catch (System.Exception ex)
        {
            Debug.LogException(ex);
        }
    }

    private async Awaitable PreloadAndSpawnAsync()
    {
        // LoadAssetAsync로 에셋을 한 번만 메모리에 올린 뒤 Instantiate로 복제한다.
        _prefabHandle = enemyPrefabRef.LoadAssetAsync<GameObject>();
        _hasValidHandle = true;

        await _prefabHandle.Task;

        if (_prefabHandle.Status != AsyncOperationStatus.Succeeded)
        {
            Debug.LogError($"적 프리팹 로드 실패: {enemyPrefabRef.RuntimeKey}");
            return;
        }

        GameObject prefab = _prefabHandle.Result;
        for (int i = 0; i < spawnCount; i++)
        {
            Vector3 pos = transform.position + new Vector3(i * 2f, 0f, 0f);
            Instantiate(prefab, pos, Quaternion.identity, transform);
        }
    }

    private void OnDestroy()
    {
        // 로드가 완료되었거나 진행 중인 핸들은 반드시 Release한다.
        if (_hasValidHandle && _prefabHandle.IsValid())
        {
            Addressables.Release(_prefabHandle);
            _hasValidHandle = false;
        }
    }
}
```

> **팁**: 동일한 프리팹을 짧은 시간에 수십 번 생성한다면 매번 `Addressables.InstantiateAsync()`를 호출하기보다 위 예제처럼 `LoadAssetAsync()`로 한 번 로드한 뒤 `Instantiate()`(또는 오브젝트 풀)로 생성하고, 스테이지 종료 시 `Addressables.Release()`를 한 번 호출하는 편이 오버헤드가 훨씬 적습니다.

### 라벨 기반 일괄 프리로드와 캐시 관리

스테이지 진입 전 특정 라벨에 속한 에셋을 묶어 로드하고, 씬을 떠날 때 일괄 해제하는 범용 캐시 클래스입니다.

```csharp
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.AddressableAssets;
using UnityEngine.ResourceManagement.AsyncOperations;

public sealed class StageAssetCache
{
    private readonly List<AsyncOperationHandle> _activeHandles = new();

    public async Awaitable<IList<T>> LoadByLabelAsync<T>(string label) where T : Object
    {
        AsyncOperationHandle<IList<T>> handle = Addressables.LoadAssetsAsync<T>(
            label,
            callback: null
        );

        _activeHandles.Add(handle);
        await handle.Task;

        if (handle.Status != AsyncOperationStatus.Succeeded)
        {
            throw new System.InvalidOperationException($"라벨 로드 실패: {label}");
        }

        return handle.Result;
    }

    public void ReleaseAll()
    {
        foreach (AsyncOperationHandle handle in _activeHandles)
        {
            if (handle.IsValid())
            {
                Addressables.Release(handle);
            }
        }
        _activeHandles.Clear();
    }
}
```

---

## 12.4 참조 카운팅과 원격 콘텐츠 업데이트

### 참조 카운팅(Reference Counting)의 핵심 규칙

Addressables는 **요청 횟수와 해제 횟수가 정확히 1:1로 맞아떨어질 때** 번들을 언로드합니다.

- `LoadAssetAsync` 2회 호출 → 해당 번들 참조 카운트 `2`
- `Release` 1회 호출 → 참조 카운트 `1` (메모리에 유지됨)
- `Release` 2회 호출 → 참조 카운트 `0` (의존 번들 포함 언로드 후보)

주의할 점은 **예외가 발생하거나 오브젝트가 중도 파괴되어도 핸들을 놓치면 영구 누수가 발생한다**는 것입니다. Addressables Profiler(Window > Asset Management > Addressables > Event Viewer)를 켜두면 참조 카운트가 0으로 돌아가지 않는 번들을 실시간으로 추적할 수 있습니다.

### 원격 번들 다운로드 크기 확인 및 패치

모바일·PC 라이브 서비스에서는 앱 시작 시 변경된 원격 카탈로그를 확인하고, 사용자에게 다운로드 용량을 안내한 뒤 선행 다운로드합니다.

```csharp
using System;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.AddressableAssets;
using UnityEngine.ResourceManagement.AsyncOperations;

public sealed class ContentPatchService : MonoBehaviour
{
    public event Action<long> OnDownloadSizeConfirmed;
    public event Action<float> OnDownloadProgress;

    public async Awaitable CheckAndDownloadUpdatesAsync(IEnumerable<string> labels)
    {
        // 1. 카탈로그 업데이트 여부 확인
        var checkHandle = Addressables.CheckForCatalogUpdates(false);
        await checkHandle.Task;

        if (checkHandle.Status == AsyncOperationStatus.Succeeded &&
            checkHandle.Result.Count > 0)
        {
            var updateHandle = Addressables.UpdateCatalogs(checkHandle.Result, false);
            await updateHandle.Task;
            Addressables.Release(updateHandle);
        }
        Addressables.Release(checkHandle);

        // 2. 다운로드 필요 용량(Byte) 계산
        var sizeHandle = Addressables.GetDownloadSizeAsync(labels);
        await sizeHandle.Task;

        long totalBytes = sizeHandle.Status == AsyncOperationStatus.Succeeded
            ? sizeHandle.Result
            : 0L;
        Addressables.Release(sizeHandle);

        OnDownloadSizeConfirmed?.Invoke(totalBytes);
        if (totalBytes <= 0L)
        {
            OnDownloadProgress?.Invoke(1f);
            return;
        }

        // 3. 의존 번들 선행 다운로드
        var downloadHandle = Addressables.DownloadDependenciesAsync(
            labels,
            Addressables.MergeMode.Union,
            false
        );

        while (!downloadHandle.IsDone)
        {
            DownloadStatus status = downloadHandle.GetDownloadStatus();
            OnDownloadProgress?.Invoke(status.Percent);
            await Awaitable.NextFrameAsync();
        }

        OnDownloadProgress?.Invoke(1f);
        Addressables.Release(downloadHandle);
    }
}
```

### 빌드 및 배포 체크리스트

1. **초기 배포 빌드**: Addressables Groups 창에서 **Build > New Build > Default Build Script** 실행 후 플레이어 빌드를 생성합니다. 이때 생성된 `addressables_content_state.bin` 파일은 반드시 버전 관리(또는 아티팩트 저장소)에 백업합니다.
2. **콘텐츠만 업데이트(핫픽스)**: **Build > Update a Previous Build**에서 백업해 둔 `.bin` 파일을 지정하면 변경된 번들만 최소한으로 재빌드됩니다.
3. **Play Mode Script 검증**: 출시 전에는 반드시 **Use Existing Build** 모드로 전환하여 실제 AssetBundle 로딩 경로에서 누락된 셰이더나 중복 에셋이 없는지 확인합니다.

---

## 요약

- 대규모 프로젝트는 Bootstrap 상시 씬과 `Additive` 콘텐츠 씬 구조로 분리하고, 전환 시 `SetActiveScene()`을 명확히 지정합니다.
- Unity 6의 `Awaitable`을 활용하면 코루틴 대비 GC 할당을 줄이면서도 취소(`CancellationToken`)와 예외 처리가 깔끔한 비동기 로더를 작성할 수 있습니다.
- `Resources` 폴더 대신 **Addressables**를 사용하면 그룹·라벨 기반 번들 분리, 중복 제거, 원격 핫픽스, 참조 카운팅 기반 메모리 해제를 일관되게 구축할 수 있습니다.
- 모든 `AsyncOperationHandle`은 성공/실패/파괴 시점과 무관하게 반드시 `Addressables.Release()`와 1:1로 짝지어 누수를 방지합니다.

## 연습문제

1. `SceneTransitionService`에 최소 로딩 화면 유지 시간(예: 1.0초) 옵션을 추가하여, 초고속 로컬 씬 전환 시 로딩 화면이 깜빡이지 않도록 개선해 보세요.
2. 적 프리팹 3종을 `Enemies` 라벨로 Addressables 그룹에 등록하고, `StageAssetCache`를 사용해 씬 시작 시 일괄 로드 후 `R` 키를 누르면 무작위 프리팹을 스폰하고 씬 언로드 시 모든 핸들을 해제하도록 구현하세요.
3. **Window > Asset Management > Addressables > Event Viewer**를 활성화한 상태에서 일부러 `Release()` 호출을 주석 처리한 뒤, 플레이 모드에서 참조 카운트가 어떻게 변하는지 관찰하고 수정해 보세요.
4. `ContentPatchService`에서 `totalBytes`가 50MB 이상일 경우 즉시 다운로드하지 않고 확인 팝업 콜백을 거쳐 사용자가 승인했을 때만 `DownloadDependenciesAsync`를 실행하도록 확장해 보세요.

---

[◀ 이전: 11장. 프리팹과 ScriptableObject 설계](ch11-프리팹과ScriptableObject설계.md) | [📖 목차](00-목차.md) | [다음: 13장. 카메라 (Cinemachine)와 AI 내비게이션 ▶](ch13-카메라_Cinemachine과AI내비게이션.md)
