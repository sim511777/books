# 부록. 치트시트, Unity 대응표, 문제 해결

[◀ 이전: 18장 실전 2D 액션 플랫포머 프로젝트](ch18-실전2D액션플랫포머프로젝트.md) | [📖 목차](00-목차.md)

---

## A. GDScript 치트시트

### A.1 기본 문법

```gdscript
class_name MyNode                # 전역 클래스 이름
extends Node2D                   # 상속

signal hit(damage: int)          # 시그널
enum State { IDLE, RUN, JUMP }   # 열거형
const MAX_HP := 100              # 상수

@export var speed: float = 200.0                      # 인스펙터 노출
@export_range(0, 100, 1) var hp: int = 100            # 범위
@export_enum("Easy", "Normal", "Hard") var level: int
@export_file("*.tscn") var next_scene: String
@export var texture: Texture2D
@onready var sprite: Sprite2D = $Sprite2D             # 준비 후 참조
@onready var label: Label = %ScoreLabel               # 고유 이름(%)

var count := 0                                        # 타입 추론
var items: Array[String] = []                         # 타입 있는 배열
var stats: Dictionary = {"hp": 10}

func _ready() -> void: pass
func _process(delta: float) -> void: pass
func _physics_process(delta: float) -> void: pass
func _input(event: InputEvent) -> void: pass
func _unhandled_input(event: InputEvent) -> void: pass
```

### A.2 제어문과 반복

```gdscript
if a > 0 and b < 5: pass
elif not c: pass
else: pass

for i in range(5): pass
for item in items: pass
for key in stats: pass
while cond: pass

match value:
	1: print("one")
	2, 3: print("two or three")
	[var x, var y]: print("배열 %s %s" % [x, y])
	_: print("기타")

var r := "big" if n > 10 else "small"     # 삼항
```

### A.3 함수와 람다

```gdscript
func add(a: int, b: int = 1) -> int:
	return a + b

static func helper() -> void: pass

var f := func(x: int) -> int: return x * 2
print(f.call(3))                                   # 6
[1, 2, 3].map(func(x): return x * x)               # [1, 4, 9]
[1, 2, 3, 4].filter(func(x): return x % 2 == 0)    # [2, 4]
```

### A.4 자주 쓰는 노드 API

| 작업 | 코드 |
|------|------|
| 노드 얻기 | `get_node("A/B")`, `$A/B`, `%Unique` |
| 부모/자식 | `get_parent()`, `get_children()`, `add_child(n)`, `remove_child(n)` |
| 씬 인스턴스 | `var n = scene.instantiate()` |
| 삭제 | `queue_free()` |
| 그룹 | `add_to_group("enemy")`, `get_tree().get_nodes_in_group("enemy")` |
| 씬 전환 | `get_tree().change_scene_to_file("res://x.tscn")` |
| 일시정지 | `get_tree().paused = true` |
| 종료 | `get_tree().quit()` |
| 타이머 | `await get_tree().create_timer(1.0).timeout` |
| 프레임 대기 | `await get_tree().process_frame` |
| 지연 호출 | `call_deferred("method")`, `set_deferred("prop", v)` |
| 트윈 | `create_tween().tween_property(node, "position", pos, 0.3)` |

### A.5 입력

```gdscript
Input.is_action_pressed("jump")
Input.is_action_just_pressed("jump")
Input.is_action_just_released("jump")
Input.get_axis("left", "right")
Input.get_vector("left", "right", "up", "down")
Input.mouse_mode = Input.MOUSE_MODE_CAPTURED
```

### A.6 물리 / 충돌

```gdscript
# CharacterBody2D
velocity.y += gravity * delta
move_and_slide()
is_on_floor(); is_on_wall(); is_on_ceiling()
get_slide_collision_count()

# Area2D
area.body_entered.connect(func(b): pass)
area.get_overlapping_bodies()

# RayCast2D
ray.force_raycast_update()
if ray.is_colliding(): var p = ray.get_collision_point()

# 직접 레이캐스트
var q := PhysicsRayQueryParameters2D.create(from, to)
var hit := get_world_2d().direct_space_state.intersect_ray(q)
```

### A.7 수학 유틸

| 함수 | 설명 |
|------|------|
| `lerp(a, b, t)` / `move_toward(a, b, d)` | 보간 / 일정 속도 접근 |
| `clamp(v, lo, hi)` | 범위 제한 |
| `randf()`, `randi_range(a, b)` | 난수 |
| `deg_to_rad(d)`, `rad_to_deg(r)` | 각도 변환 |
| `v.normalized()`, `v.length()`, `a.distance_to(b)` | 벡터 |
| `a.direction_to(b)`, `v.angle()` | 방향/각도 |
| `snapped(v, step)` | 격자 스냅 |

### A.8 파일 / 저장

```gdscript
var f := FileAccess.open("user://save.json", FileAccess.WRITE)
f.store_string(JSON.stringify({"score": 10}))
f.close()

var txt := FileAccess.get_file_as_string("user://save.json")
var data = JSON.parse_string(txt)

ResourceSaver.save(my_resource, "user://r.tres")
var res = ResourceLoader.load("user://r.tres")
```

### A.9 자주 쓰는 어노테이션

| 어노테이션 | 의미 |
|------------|------|
| `@export` | 인스펙터 노출 |
| `@export_group("이름")` | 인스펙터 그룹 |
| `@onready` | `_ready` 직전 초기화 |
| `@tool` | 에디터에서 실행 |
| `@icon("res://x.svg")` | 클래스 아이콘 |
| `@warning_ignore("...")` | 경고 억제 |

## B. Unity → Godot 개념 대응표

| Unity | Godot 4 | 비고 |
|-------|---------|------|
| Scene | Scene (`.tscn`) | Godot의 씬은 **재사용 가능한 노드 트리** (Unity의 Prefab 겸용) |
| Prefab | 저장된 씬(PackedScene) | `instantiate()` |
| GameObject + Component | Node (타입별 기능 내장) | 상속 + 합성 혼합 |
| MonoBehaviour | 노드에 붙은 스크립트 | `extends Node` |
| `Start()` / `Awake()` | `_ready()` / `_init()` | |
| `Update()` | `_process(delta)` | |
| `FixedUpdate()` | `_physics_process(delta)` | |
| `OnTriggerEnter` | `Area2D.body_entered` 시그널 | |
| `OnCollisionEnter` | 물리 바디 충돌, `get_slide_collision` 등 | |
| `Instantiate` | `scene.instantiate()` + `add_child()` | |
| `Destroy` | `queue_free()` | |
| `GetComponent<T>()` | `get_node()` / `@export` 참조 / 자식 노드 | |
| `[SerializeField]` / public | `@export` | |
| UnityEvent / C# event | Signal | |
| ScriptableObject | `Resource` (`.tres`) | |
| Coroutine (`yield return`) | `await` | |
| Singleton / DontDestroyOnLoad | Autoload | |
| Tag | Group | |
| Layer / LayerMask | Collision Layer / Mask | 레이어와 마스크가 분리 |
| Rigidbody2D | `RigidBody2D` / `CharacterBody2D` | 캐릭터는 CharacterBody |
| Collider2D | `CollisionShape2D` | |
| Animator | `AnimationPlayer` + `AnimationTree` | |
| DOTween | `Tween` (내장) | |
| Canvas / UI | `Control` 노드, `CanvasLayer` | 앵커/컨테이너 |
| TextMeshPro | `Label`, `RichTextLabel` | |
| Tilemap | `TileMapLayer` + `TileSet` | |
| Shader Graph / HLSL | `VisualShader` / Godot Shading Language | |
| Particle System | `GPUParticles2D/3D`, `CPUParticles` | |
| NavMeshAgent | `NavigationAgent2D/3D` | |
| Cinemachine | `Camera2D` 스무딩, 직접 구현 | |
| Time.deltaTime | `delta` 인자 | |
| Resources.Load | `load()`, `preload()` | |
| PlayerPrefs | `ConfigFile`, `FileAccess` | `user://` |
| Package Manager / Asset Store | AssetLib, 애드온(`addons/`) | |
| Build Settings | Export 프리셋 | |
| Profiler | Debugger > Profiler / Monitors | |

> [!TIP]
> Unity 경험자가 가장 먼저 바꿔야 할 사고방식은 "컴포넌트를 GameObject에 붙인다"가 아니라 **"노드를 트리에 조립한다"** 입니다. 기능 단위는 씬이며, 씬 안의 씬으로 계층을 만듭니다.

## C. 문제 해결 가이드

### C.1 에디터/스크립트

| 증상 | 원인 | 해결 |
|------|------|------|
| `Invalid get index 'x' (on base: 'Nil')` | 노드 경로 오류, `@onready` 누락 | 경로 확인, `@onready`로 `_ready` 이후 접근 |
| `Node not found: "X"` | 씬 구조 변경 후 경로 불일치 | `%UniqueName` 사용 |
| `@onready` 변수가 null | 노드가 트리에 없거나 `_init`에서 접근 | `_ready` 이후 사용 |
| `Cannot call method on a previously freed instance` | 해제된 노드 접근 | `is_instance_valid(n)` 확인 |
| 시그널이 두 번 호출됨 | 중복 연결 | `is_connected` 확인, `CONNECT_ONE_SHOT` |
| 타입 오류: `Cannot infer the type` | `:=`로 추론 불가 | 명시적 타입 `var x: Type` |
| `class_name` 중복 | 같은 이름의 전역 클래스 | 이름 변경, `.godot` 캐시 삭제 |
| 인스펙터 값이 코드 기본값과 다름 | 씬에 저장된 오버라이드 | 인스펙터에서 되돌리기 |
| 에디터 변경이 반영 안 됨(C#) | 빌드 미실행 | Build 실행 |

### C.2 물리 / 이동

| 증상 | 해결 |
|------|------|
| 캐릭터가 바닥을 뚫음 | 속도가 너무 빠름 → 연속 충돌 감지, 충돌 모양 두껍게 |
| 경사로에서 미끄러짐 | `floor_stop_on_slope`, `floor_max_angle` 설정 |
| 벽에 붙어 떨어지지 않음 | 마찰 없는 `PhysicsMaterial` 또는 벽 접촉 시 `velocity.x` 0 |
| Area2D 감지 안 됨 | Layer/Mask, `monitoring`, 모양 존재 확인 |
| 충돌 콜백에서 오류(`Can't change this state while flushing queries`) | `set_deferred()` / `call_deferred()` |
| 이동 속도가 프레임에 따라 다름 | `delta` 곱하기 확인, `move_and_slide`는 `delta`를 내부 처리 |

### C.3 렌더링 / UI

| 증상 | 해결 |
|------|------|
| 픽셀아트가 흐림 | Default Texture Filter를 `Nearest`로 |
| 스프라이트 사이에 선(틈) | 타일셋 마진/분리 설정, `Snap 2D Transforms to Pixel` |
| UI가 해상도마다 어긋남 | 앵커/컨테이너, Stretch 모드 `canvas_items` + Aspect `expand` |
| 3D 그림자 깜빡임 | `Shadow Bias`, 광원 Max Distance 조정 |
| 3D 모델이 어두움 | 환경 광원 또는 `WorldEnvironment` 필요 |
| 셰이더 컴파일 오류 | 에러 줄 확인, 타입(`float` 리터럴 `1.0`) 확인 |

### C.4 내보내기

| 증상 | 해결 |
|------|------|
| `No export template found` | Manage Export Templates에서 같은 버전 설치 |
| Windows 아이콘 변경 실패 | `rcedit` 경로 설정 |
| Web에서 검은 화면/실행 불가 | Compatibility 렌더러, HTTP 서버로 서빙, 콘솔 확인 |
| Web 오디오 무음 | 사용자 클릭 이후 재생 |
| Android 빌드 실패 | JDK 17, SDK/Build-Tools 경로, 키스토어 확인 |
| 내보낸 빌드에서만 파일 없음 | 비리소스 파일 필터 추가 |
| 저장이 안 됨 | `res://` 대신 `user://` 사용 |

### C.5 일반 디버깅 절차

1. 오류 메시지의 **파일/줄 번호**부터 읽습니다(하단 Debugger > Errors).
2. 재현 최소 씬을 만들어 문제를 분리합니다.
3. `print()`, `print_debug()`, `push_warning()`, `assert()`로 상태를 확인합니다.
4. 원격 씬 트리(Remote)에서 실행 중 노드 속성을 직접 검사합니다.
5. 중단점(`breakpoint` 키워드 또는 에디터 클릭)으로 단계 실행합니다.
6. 캐시 문제가 의심되면 에디터를 닫고 `.godot/` 폴더를 삭제한 뒤 다시 엽니다.

```bash
# 캐시 삭제(Windows PowerShell)
Remove-Item -Recurse -Force .godot
```

## D. 버전 관리 팁

`.gitignore` 권장 내용:

```text
.godot/
*.translation
export_presets.cfg      # 비밀 정보가 있다면 제외
build/
.mono/
```

텍스트 기반 `.tscn`/`.tres` 파일은 병합이 가능하지만 같은 씬을 동시에 수정하면 충돌이 잘 납니다. 씬을 작게 쪼개 협업 충돌을 줄이세요. 대용량 에셋에는 Git LFS를 사용합니다.

## E. 추천 자료

| 종류 | 자료 |
|------|------|
| 공식 문서 | [docs.godotengine.org](https://docs.godotengine.org) — 튜토리얼과 클래스 레퍼런스(에디터 내 F1) |
| 공식 데모 | [godot-demo-projects](https://github.com/godotengine/godot-demo-projects) |
| 스타일 가이드 | 공식 문서의 "GDScript style guide" |
| 커뮤니티 | Godot Forum, Godot Discord, r/godot, Godot Korea 커뮤니티 |
| 에셋 | [Kenney](https://kenney.nl), [OpenGameArt](https://opengameart.org), itch.io 에셋 |
| 학습 채널 | GDQuest, Brackeys(Godot 시리즈), HeartBeast, Garbaj |
| 패턴 | *Game Programming Patterns* (Robert Nystrom, 온라인 무료) |
| 애드온 | Dialogic(대화), Beehave(행동 트리), GUT(단위 테스트), Phantom Camera |
| 배포 | itch.io, Steam(Steamworks GodotSteam), Google Play |
| 소스 | [godotengine/godot](https://github.com/godotengine/godot) |

> [!NOTE]
> 애드온과 외부 링크는 버전에 따라 호환성이 달라질 수 있으니 사용 전 Godot 4.3+ 지원 여부를 확인하세요.

## F. 용어 사전

| 용어 | 설명 |
|------|------|
| Node | 엔진의 기본 구성 단위 |
| Scene | 노드 트리를 저장한 재사용 단위 |
| SceneTree | 실행 중 활성 씬 트리와 메인 루프 |
| Signal | 이벤트 알림 메커니즘(옵저버 패턴) |
| Resource | 데이터 컨테이너(`.tres`, `.res`) |
| Autoload | 항상 로드되는 싱글톤 노드 |
| PCK | 내보낸 게임 리소스 패키지 |
| GDExtension | 네이티브 공유 라이브러리 확장 |
| Variant | GDScript의 동적 값 타입 |
| Draw call | CPU가 GPU에 보내는 그리기 요청 |

---

[◀ 이전: 18장 실전 2D 액션 플랫포머 프로젝트](ch18-실전2D액션플랫포머프로젝트.md) | [📖 목차](00-목차.md)
