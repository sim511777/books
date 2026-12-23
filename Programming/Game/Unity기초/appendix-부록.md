# 부록. Unity 6 (C#) 실무 레퍼런스

[◀ 이전: 18장. 실전 3D 액션 플랫포머 프로젝트](ch18-실전3D액션플랫포머프로젝트.md) | [📖 목차](00-목차.md)

---

이 부록은 실무 개발 중 빠르게 찾아볼 수 있는 **Unity 6 LTS / C# 핵심 API 치트시트**, **에디터 단축키**, **자주 겪는 오류 트러블슈팅 표**, **추천 공식 리소스**를 정리했습니다.

---

## A.1 Unity C# 핵심 API 치트시트

### MonoBehaviour 생명주기

| 메서드 | 호출 시점 | 주요 용도 |
| --- | --- | --- |
| `Awake()` | 인스턴스 생성 직후 1회 (비활성 제외) | 자기 컴포넌트 캐싱, 싱글톤 초기화 |
| `OnEnable()` | 오브젝트/컴포넌트가 활성화될 때마다 | 이벤트 구독, 코루틴/타이머 시작 |
| `Start()` | 첫 프레임 `Update` 직전 1회 | 다른 오브젝트 참조 연결, 초기 상태 발행 |
| `FixedUpdate()` | 고정 간격(`Time.fixedDeltaTime`) | `Rigidbody` 물리 힘/속도 제어 |
| `Update()` | 매 프레임 | 입력 처리, 일반 이동, 타이머, AI |
| `LateUpdate()` | 모든 `Update` 이후 매 프레임 | 카메라 추적, 애니메이션 보정 |
| `OnDisable()` | 비활성화/파괴 직전 | 이벤트 구독 해제(메모리 누수 방지) |
| `OnDestroy()` | 오브젝트 완전 파괴 시 | 리소스/풀/런타임 머티리얼 해제 |

### 자주 쓰는 API 한눈에 보기

```csharp
// 컴포넌트 참조 & 비교
TryGetComponent<Rigidbody>(out var rb);
gameObject.CompareTag("Player");

// 프리팹 생성 / 파괴 / 씬 전환
GameObject go = Instantiate(prefab, pos, rot, parent);
Destroy(go, 2f);
SceneManager.LoadSceneAsync("Stage01");

// 시간 및 보간
float dt = Time.deltaTime;
float unscaledDt = Time.unscaledDeltaTime; // 일시정지 UI용
float v = Mathf.Lerp(a, b, t);
transform.position = Vector3.MoveTowards(transform.position, target, speed * dt);

// 3D 물리 (GC 할당 없는 NonAlloc 권장)
int hits = Physics.OverlapSphereNonAlloc(origin, radius, buffer, layerMask);
bool hit = Physics.Raycast(origin, dir, out RaycastHit info, maxDist, layerMask);

// 해시 캐싱 (문자열 비용 제거)
static readonly int s_Speed = Animator.StringToHash("Speed");
static readonly int s_Color = Shader.PropertyToID("_BaseColor");

// 오브젝트 풀링 (UnityEngine.Pool)
var pool = new ObjectPool<T>(createFunc, actionOnGet, actionOnRelease, actionOnDestroy, true, 16, 128);

// 프로파일링 마커 (Unity.Profiling)
static readonly ProfilerMarker s_Marker = new ProfilerMarker("Game.Tick");
using (s_Marker.Auto()) { /* 측정 구간 */ }
```

### Unity 6 주요 변경/권장 사항

- **물리 속도 프로퍼티**: Unity 6에서는 `Rigidbody.velocity` 대신 **`Rigidbody.linearVelocity`**(`Rigidbody2D`도 동일) 사용이 권장됩니다.
- **오브젝트 검색**: `FindObjectOfType<T>()` 대신 **`FindFirstObjectByType<T>()`** 또는 **`FindAnyObjectByType<T>()`**를 사용합니다.
- **빌드 창**: 기존 Build Settings 대신 **`File > Build Profiles`**로 플랫폼별·환경별 빌드를 관리합니다.
- **UI 텍스트**: 기본 UI 텍스트는 **TextMeshPro (`TMP_Text`)**를 사용하고, 숫자 갱신 시 `SetText("{0}", value)`로 GC 할당을 피합니다.

---

## A.2 Unity 에디터 단축키 치트시트

| 기능 | Windows | macOS |
| --- | --- | --- |
| 이동 / 회전 / 스케일 / Rect 툴 | `W` / `E` / `R` / `T` | `W` / `E` / `R` / `T` |
| 핸드 툴(화면 팬) | `Q` 또는 마우스 휠 드래그 | `Q` 또는 마우스 휠 드래그 |
| 선택한 오브젝트 포커스 | `F` | `F` |
| 플레이 / 일시정지 / 한 프레임 진행 | `Ctrl + P` / `Ctrl + Shift + P` / `Ctrl + Alt + P` | `Cmd + P` / `Cmd + Shift + P` / `Cmd + Alt + P` |
| 오브젝트 복제 / 삭제 | `Ctrl + D` / `Delete` | `Cmd + D` / `Cmd + Backspace` |
| 오브젝트를 씬 카메라 위치로 정렬 | `Ctrl + Shift + F` | `Cmd + Shift + F` |
| 빠른 검색(Quick Search) | `Ctrl + K` | `Cmd + K` |
| Profiler 열기 | `Ctrl + 7` | `Cmd + 7` |
| Console 열기 | `Ctrl + Shift + C` | `Cmd + Shift + C` |
| Build Profiles 열기 | `Ctrl + Shift + B` | `Cmd + Shift + B` |
| 저장(씬) | `Ctrl + S` | `Cmd + S` |

---

## A.3 자주 겪는 오류와 트러블슈팅 표

| 증상 / 오류 | 주요 원인 | 해결 방법 |
| --- | --- | --- |
| `NullReferenceException` | Inspector 슬롯 미연결, `Awake`/`Start` 실행 순서 문제 | Inspector 참조 확인, `[SerializeField]` 기본값/Null 가드, 초기화는 `Awake`/참조 연결은 `Start`로 분리 |
| `CharacterController` 텔레포트가 안 됨 | `_cc.enabled` 상태에서 위치 변경 | `_cc.enabled = false` → `transform.position = pos` → `_cc.enabled = true` |
| `OnTriggerEnter`가 호출되지 않음 | 둘 중 하나에 `Rigidbody` 없음, `Is Trigger` 미체크, Layer Collision Matrix 해제 | 최소 한쪽 `Rigidbody`, `Is Trigger` 확인, 레이어 충돌 매트릭스 점검 |
| 머티리얼이 보라색(핑크)으로 보임 | Built-in 셰이더를 URP 프로젝트에서 사용 | `Window > Rendering > Render Pipeline Converter`로 URP 머티리얼 변환 |
| UI 버튼 클릭이 안 됨 | `EventSystem` 없음, 위쪽 투명 `Image`의 `Raycast Target`이 가로챔 | `EventSystem` 확인, 배경/장식 UI의 `Raycast Target` 해제 |
| 에디터는 정상인데 IL2CPP 빌드에서 크래시/역직렬화 실패 | Managed Code Stripping으로 리플렉션 대상 클래스 제거 | `[Preserve]` 어트리뷰트 추가 또는 `Assets/link.xml`에 보존 규칙 등록 |
| Android/빌드 후 씬 전환 실패 | Build Profiles의 Scene List에 씬 미포함 | `File > Build Profiles`에서 누락된 씬 체크 |
| 주기적으로 프레임이 뚝 끊김 (GC Spike) | `Update` 내 문자열 결합, `Physics.RaycastAll`, LINQ, `new WaitForSeconds` | Profiler `GC.Alloc` 확인 후 `NonAlloc`, 캐싱, `ObjectPool<T>` 적용 |
| 씬 재로드 후 이벤트 중복 호출 | `OnEnable`에서 구독하고 `OnDisable`에서 해제하지 않음 | 반드시 `OnDisable`에서 `-=` 구독 해제 |
| 오브젝트 풀 반환 시 예외 발생 | 같은 프레임에 2번 `Release` 호출 | 반환 콜백 변수를 로컬에 복사한 뒤 필드를 `null` 처리 |

---

## A.4 추천 공식 문서 및 학습 리소스

- **Unity 6 Manual & Scripting API**: [https://docs.unity3d.com/](https://docs.unity3d.com/)
- **Unity Learn (공식 무료 강좌)**: [https://learn.unity.com/](https://learn.unity.com/)
- **URP (Universal Render Pipeline) 문서**: Unity Package Manager 또는 공식 매뉴얼의 *Universal RP* 섹션
- **GameCI (GitHub Actions / GitLab CI 자동화)**: [https://game.ci/](https://game.ci/)
- **성능 최적화 공식 가이드**: Unity eBook *"Optimize your console and PC game performance"* / *"Level up your code with game programming patterns"*

---

[◀ 이전: 18장. 실전 3D 액션 플랫포머 프로젝트](ch18-실전3D액션플랫포머프로젝트.md) | [📖 목차](00-목차.md)
