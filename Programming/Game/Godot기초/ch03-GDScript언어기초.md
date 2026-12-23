# 3장. GDScript 언어 기초

[◀ 이전: 2장. 노드와 씬 시스템](ch02-노드와씬_시스템.md) | [📖 목차](00-목차.md) | [다음: 4장. 시그널과 이벤트 기반 설계 ▶](ch04-시그널과이벤트기반설계.md)

---

## 학습 목표

- GDScript 의 문법과 정적 타입 시스템을 익힌다.
- 변수, 상수, 열거형, 함수, 제어 흐름을 작성한다.
- 배열, 딕셔너리, 타입이 지정된 컬렉션을 다룬다.
- 클래스, 상속, `class_name`, 내부 클래스, `@export` 를 사용한다.
- 람다, `Callable`, `await`, `match` 같은 현대적 기능을 사용한다.

## 3.1 GDScript 란

GDScript 는 Godot 전용 스크립트 언어입니다. 파이썬과 비슷한 들여쓰기 문법이지만 엔진과 밀접하게 통합되어 있고 정적 타입을 선택적으로 사용할 수 있습니다. 스크립트 파일 하나가 곧 클래스 하나입니다.

![노드 생명주기와 게임 루프](images/godot-game-loop.svg)

위 그림의 `_ready`, `_process` 같은 콜백은 스크립트에 정의하면 엔진이 알아서 호출합니다.

| 특징 | 설명 |
|------|------|
| 파일 = 클래스 | `player.gd` 는 하나의 클래스 |
| 들여쓰기 블록 | 탭 권장 |
| 점진적 타입 | 타입 지정 선택, 지정하면 컴파일 시 검사 + 성능 향상 |
| 노드 통합 | 노드, 시그널, 리소스와 자연스럽게 연동 |
| 핫 리로드 | 실행 중에도 스크립트 수정 가능 |

> [!TIP]
> 프로젝트 설정 → 일반 → GDScript → 디버그에서 "타입 없는 선언" 경고를 **경고/오류** 로 올리면 정적 타입 사용을 강제할 수 있습니다. 이 책의 모든 예제는 타입을 명시합니다.

## 3.2 첫 스크립트의 구조

```gdscript
class_name Player
extends CharacterBody2D
## 플레이어 캐릭터. 이 주석(##)은 에디터 도움말에 표시된다.

signal died

enum State { IDLE, RUN, JUMP }

const MAX_HEALTH: int = 100

@export var speed: float = 200.0
@export_range(0, 10) var jump_count: int = 2

var health: int = MAX_HEALTH
var state: State = State.IDLE

@onready var sprite: Sprite2D = $Sprite2D


func _ready() -> void:
	print("Player 준비 완료")


func take_damage(amount: int) -> void:
	health = clampi(health - amount, 0, MAX_HEALTH)
	if health == 0:
		died.emit()
```

### 권장 선언 순서 (공식 스타일 가이드)

1. `@tool`, `class_name`, `extends`, 문서 주석
2. `signal`
3. `enum`
4. `const`
5. `@export` 변수
6. 일반 변수
7. `@onready` 변수
8. 내장 가상 함수(`_init`, `_ready`, `_process`…)
9. 공개 메서드
10. 비공개 메서드(`_` 접두사)
11. 내부 클래스

## 3.3 변수와 타입

### 선언 방식

```gdscript
var a = 10                  # 동적 타입 (비권장)
var b: int = 10             # 명시적 타입
var c := 10                 # 타입 추론 (int 로 고정)
var d: float = 3.14
var name_text: String = "고블린"
var alive: bool = true
var tint: Color = Color.RED
var pos: Vector2 = Vector2(10, 20)
var node: Node2D = null
```

`:=` 는 오른쪽 값의 타입을 **추론하여 고정** 합니다. 추론이 모호하면(`Variant`) 오류가 나므로 그때는 명시합니다.

### 기본 타입 요약

| 타입 | 예 | 설명 |
|------|----|------|
| `bool` | `true` | 참/거짓 |
| `int` | `42` | 64비트 정수 |
| `float` | `3.14` | 64비트 실수 |
| `String` | `"abc"` | 유니코드 문자열 |
| `StringName` | `&"jump"` | 해시되는 이름 문자열 (액션, 시그널 이름) |
| `Vector2` / `Vector2i` | `Vector2(1, 2)` | 2D 벡터(실수/정수) |
| `Vector3` / `Vector3i` | `Vector3(1, 2, 3)` | 3D 벡터 |
| `Color` | `Color(1, 0, 0)` | RGBA |
| `Rect2` | `Rect2(0, 0, 10, 10)` | 사각형 |
| `Transform2D`, `Transform3D` | | 변환 행렬 |
| `NodePath` | `^"Player/Sprite"` | 노드 경로 |
| `Array`, `Dictionary` | | 컬렉션 |
| `Callable`, `Signal` | | 함수 참조, 시그널 |
| `Variant` | | 모든 타입 (동적) |

### 형 변환

```gdscript
var n: int = int("42")            # 문자열 → 정수
var f: float = float(5)           # 정수 → 실수
var s: String = str(3.5)          # 문자열화
var i: int = 7 / 2                # 3 (정수 나눗셈, 경고 발생 가능)
var g: float = 7 / 2.0            # 3.5
var body := collider as CharacterBody2D   # 안전한 다운캐스트 (실패 시 null)
var ok: bool = collider is Enemy          # 타입 검사
```

> [!WARNING]
> 정수끼리 나누면 소수점이 버려집니다(`7 / 2 == 3`). 실수 결과가 필요하면 한쪽을 `float` 로 만드세요.

### 문자열 포맷

```gdscript
var hp: int = 75
var who: String = "용사"
print("%s 의 체력: %d" % [who, hp])           # 용사 의 체력: 75
print("비율: %.1f%%" % 12.345)                # 비율: 12.3%
print("{0} / {1}".format([hp, 100]))           # 75 / 100
print("패딩: %05d" % 42)                       # 패딩: 00042
```

## 3.4 상수와 열거형

```gdscript
const GRAVITY: float = 980.0
const DIRECTIONS: Array[Vector2] = [Vector2.UP, Vector2.DOWN]

enum Team { PLAYER, ENEMY, NEUTRAL }
enum Weapon { SWORD = 10, BOW = 20, STAFF = 30 }

func describe(t: Team) -> String:
	match t:
		Team.PLAYER: return "아군"
		Team.ENEMY: return "적군"
		_: return "중립"

func _ready() -> void:
	print(Team.keys())            # ["PLAYER", "ENEMY", "NEUTRAL"]
	print(Team.ENEMY)             # 1
	print(Weapon.find_key(20))    # BOW
```

## 3.5 연산자

| 구분 | 연산자 |
|------|--------|
| 산술 | `+ - * / % **` |
| 비교 | `== != < > <= >=` |
| 논리 | `and or not` (또는 `&& || !`) |
| 비트 | `& \| ^ ~ << >>` |
| 대입 | `= += -= *= /= %= **=` |
| 멤버십 | `in`, `not in` |
| 삼항 | `a if cond else b` |

```gdscript
var level: int = 5
var rank: String = "고수" if level >= 5 else "초보"
var has_key: bool = "key" in inventory    # 배열/딕셔너리/문자열
var squared: int = level ** 2
```

## 3.6 제어 흐름

### if / elif / else

```gdscript
func grade(score: int) -> String:
	if score >= 90:
		return "A"
	elif score >= 80:
		return "B"
	else:
		return "C"
```

### for 와 while

```gdscript
func demo_loops() -> void:
	for i: int in range(3):             # 0, 1, 2
		print(i)
	for i: int in range(10, 0, -3):     # 10, 7, 4, 1
		print(i)
	for item: String in ["검", "방패"]:
		print(item)
	for key: String in {"hp": 10, "mp": 5}:
		print(key)

	var n: int = 0
	while n < 3:
		n += 1
		if n == 2:
			continue
		print("while ", n)
```

`for x: Type in ...` 형태로 반복 변수 타입을 지정할 수 있습니다(4.2+).

### match (패턴 매칭)

```gdscript
func handle(value: Variant) -> void:
	match value:
		0:
			print("영")
		1, 2, 3:
			print("작은 수")
		"quit":
			print("종료")
		[var a, var b]:
			print("배열 2개: ", a, b)
		{"type": "coin", "value": var v}:
			print("코인 가치 ", v)
		var x when x is int and x > 100:
			print("큰 정수")
		_:
			print("기타")
```

`match` 는 `switch` 와 달리 **fall-through 가 없습니다**. `break` 가 필요 없고, 배열과 딕셔너리 구조 분해와 `when` 가드도 지원합니다.

## 3.7 함수

```gdscript
func add(a: int, b: int = 1) -> int:
	return a + b

func move_toward_target(from: Vector2, to: Vector2, step: float) -> Vector2:
	return from.move_toward(to, step)

func min_max(values: Array[int]) -> Dictionary:
	return {"min": values.min(), "max": values.max()}

# 가변 인자는 배열로 전달한다
func log_all(messages: Array[String]) -> void:
	for m: String in messages:
		print("[LOG] ", m)

# static 함수: 인스턴스 없이 호출
static func lerp_angle_deg(a: float, b: float, t: float) -> float:
	return rad_to_deg(lerp_angle(deg_to_rad(a), deg_to_rad(b), t))
```

### 내장 수학 함수

| 함수 | 설명 |
|------|------|
| `abs`, `absf`, `absi` | 절대값 |
| `clamp`, `clampf`, `clampi` | 범위 제한 |
| `lerp(a, b, t)` | 선형 보간 |
| `move_toward(from, to, delta)` | 일정량씩 접근 |
| `snapped`, `floorf`, `roundf` | 반올림류 |
| `randf()`, `randi()`, `randf_range(a,b)`, `randi_range(a,b)` | 난수 |
| `sign`, `signf` | 부호 |
| `deg_to_rad`, `rad_to_deg` | 각도 변환 |

타입별 변형(`clampi`, `clampf`)을 쓰면 정적 타입 검사에 유리합니다.

## 3.8 컬렉션

### 배열

```gdscript
func array_demo() -> void:
	var nums: Array[int] = [3, 1, 2]
	nums.append(5)
	nums.sort()
	print(nums)                   # [1, 2, 3, 5]
	print(nums.size(), nums[0], nums[-1])  # 4 1 5
	nums.erase(3)                 # 값으로 삭제
	nums.remove_at(0)             # 인덱스로 삭제

	var doubled: Array = nums.map(func(n: int) -> int: return n * 2)
	var evens: Array = nums.filter(func(n: int) -> bool: return n % 2 == 0)
	var total: int = nums.reduce(func(acc: int, n: int) -> int: return acc + n, 0)
	print(doubled, evens, total)

	var slice: Array[int] = nums.slice(0, 2)
	nums.shuffle()
	var pick: int = nums.pick_random()
	print(slice, pick)
```

### 딕셔너리

```gdscript
func dict_demo() -> void:
	var stats: Dictionary = {"hp": 100, "mp": 30}
	stats["atk"] = 12
	for key: String in stats:
		print(key, "=", stats[key])
	print(stats.get("def", 0))      # 키가 없으면 기본값 0
	print(stats.has("hp"))          # true
	stats.erase("mp")
	print(stats.keys(), stats.values())

	# 4.4+ 타입이 지정된 딕셔너리 (4.3 에서는 일반 Dictionary 사용)
	# var prices: Dictionary[String, int] = {"포션": 50}
```

> [!NOTE]
> `Dictionary[K, V]` 타입 지정은 Godot 4.4 에서 추가되었습니다. 4.3 을 쓴다면 일반 `Dictionary` 를 사용하세요. `Array[T]` 는 4.0 부터 지원합니다.

### 팩 배열

`PackedByteArray`, `PackedInt32Array`, `PackedVector2Array`, `PackedStringArray` 등은 같은 타입을 메모리에 연속 저장해 크기가 작고 빠릅니다. 대량의 좌표나 폴리곤에 적합합니다.

### 복사와 참조

배열과 딕셔너리는 **참조 전달** 입니다.

```gdscript
var a: Array[int] = [1, 2, 3]
var b: Array[int] = a            # 같은 배열을 가리킴
b.append(4)
print(a)                         # [1, 2, 3, 4]
var c: Array[int] = a.duplicate()   # 얕은 복사
var d: Array = a.duplicate(true)    # 깊은 복사
```

## 3.9 클래스와 상속

### class_name 과 extends

```gdscript
# enemy.gd
class_name Enemy
extends CharacterBody2D

@export var max_health: int = 30
@export var move_speed: float = 80.0

var health: int

func _ready() -> void:
	health = max_health

func take_damage(amount: int) -> void:
	health -= amount
	if health <= 0:
		_die()

func _die() -> void:
	queue_free()
```

```gdscript
# slime.gd
class_name Slime
extends Enemy

func _ready() -> void:
	super()                    # 부모의 _ready 호출
	move_speed *= 0.5

func _die() -> void:
	# 죽을 때 작은 슬라임 분열 등
	super._die()
```

- `class_name` 을 선언하면 전역 타입이 되어 `var e: Enemy` 처럼 어디서나 사용하고, 노드 추가 대화상자에도 나타납니다.
- `super()` 는 현재 메서드의 부모 구현을 호출합니다. `super.method()` 로 다른 메서드도 가능합니다.

### 내부 클래스

```gdscript
class_name Inventory
extends Node

class Item:
	var id: StringName
	var count: int

	func _init(p_id: StringName, p_count: int = 1) -> void:
		id = p_id
		count = p_count

var items: Array[Item] = []

func add(id: StringName, count: int = 1) -> void:
	for it: Item in items:
		if it.id == id:
			it.count += count
			return
	items.append(Item.new(id, count))
```

### Setter / Getter

```gdscript
var health: int = 100:
	set(value):
		health = clampi(value, 0, max_health)
		health_changed.emit(health)
	get:
		return health

var is_dead: bool:
	get:
		return health <= 0
```

setter 안에서 같은 변수에 대입하면 setter 가 재귀 호출되지 않고 값만 저장됩니다.

### 정적 변수와 함수 (4.1+)

```gdscript
class_name IdGenerator

static var _next_id: int = 0

static func next() -> int:
	_next_id += 1
	return _next_id
```

## 3.10 익스포트와 어노테이션

| 어노테이션 | 설명 |
|------------|------|
| `@export` | 인스펙터에 노출 |
| `@export_range(min, max, step)` | 슬라이더 |
| `@export_enum("A", "B")` | 드롭다운 |
| `@export_file("*.png")` | 파일 선택 |
| `@export_multiline` | 여러 줄 문자열 |
| `@export_color_no_alpha` | 색상(알파 없음) |
| `@export_group("이름")` | 인스펙터 그룹 구분 |
| `@export_flags_2d_physics` | 물리 레이어 선택 |
| `@onready` | `_ready` 직전 초기화 |
| `@tool` | 에디터에서도 스크립트 실행 |
| `@icon("res://icon.svg")` | 노드 추가 창 아이콘 |
| `@warning_ignore("...")` | 특정 경고 무시 |

```gdscript
@tool
extends Node2D

@export_group("이동")
@export var speed: float = 200.0
@export_range(0.0, 1.0, 0.05) var friction: float = 0.2

@export_group("외형")
@export var tint: Color = Color.WHITE:
	set(value):
		tint = value
		queue_redraw()

@export_enum("가벼움", "보통", "무거움") var weight_class: int = 1
@export var textures: Array[Texture2D] = []
@export var next_level: PackedScene

func _draw() -> void:
	draw_circle(Vector2.ZERO, 16.0, tint)
```

> [!TIP]
> `@tool` 스크립트는 에디터에서 실행되므로 실수하면 에디터가 멈출 수 있습니다. `Engine.is_editor_hint()` 로 에디터 실행 여부를 확인해 게임 로직을 분리하세요.

## 3.11 람다와 Callable

```gdscript
extends Node

func _ready() -> void:
	var square: Callable = func(x: int) -> int: return x * x
	print(square.call(7))                       # 49

	var counter: int = 0
	var inc: Callable = func() -> void: counter += 1   # 값 캡처 (복사)
	inc.call()
	print(counter)                               # 0 (캡처는 값 복사!)

	var names: Array[String] = ["철수", "영희", "민수"]
	names.sort_custom(func(a: String, b: String) -> bool: return a.length() < b.length())

	$Timer.timeout.connect(func() -> void: print("타이머!"))
	$Button.pressed.connect(_on_pressed.bind("시작"))

func _on_pressed(label: String) -> void:
	print("눌림: ", label)
```

> [!WARNING]
> 람다는 지역 변수를 **값으로 캡처** 합니다. 기본 타입(`int` 등)을 람다 안에서 바꿔도 바깥 변수는 변하지 않습니다. 상태를 공유하려면 배열이나 객체(참조 타입)를 사용하세요.

## 3.12 await 와 코루틴

`await` 는 시그널이 방출될 때까지 함수를 일시 중단했다가 재개합니다. 함수 안에 `await` 가 있으면 그 함수는 자동으로 코루틴이 됩니다.

```gdscript
extends Node2D

signal sequence_finished

func play_intro() -> void:
	$Label.text = "준비..."
	await get_tree().create_timer(1.0).timeout
	$Label.text = "시작!"
	await $AnimationPlayer.animation_finished
	sequence_finished.emit()

func _ready() -> void:
	await play_intro()          # 코루틴이 끝날 때까지 대기
	print("인트로 종료")
	var result: Array = await $HTTPRequest.request_completed
	print("응답 코드: ", result[1])
```

| 개념 | 설명 |
|------|------|
| `await signal` | 시그널이 올 때까지 대기. 방출 인자는 반환값으로 받음 |
| `await func()` | 코루틴 함수 완료 대기 |
| 호출 측 `await` 생략 | 코루틴이 시작만 되고 호출자는 계속 진행 |
| 노드 해제 | 대기 중 노드가 해제되면 재개되지 않음 |

## 3.13 빌트인 함수와 유틸리티

```gdscript
func utility_demo() -> void:
	print(typeof(5) == TYPE_INT)         # true
	print(is_instance_valid(null))       # false
	print(Time.get_datetime_string_from_system())
	print(OS.get_name())                 # Windows, Linux, macOS ...
	print(Engine.get_frames_per_second())
	var data: Dictionary = JSON.parse_string('{"a": 1}')
	print(data["a"])
	print(JSON.stringify({"hp": 3}))
	randomize()   # 4.x 에서는 자동 시드되므로 보통 불필요
```

## 3.14 타입 시스템 깊이 보기

### 정적 타입의 이점

1. 오타와 잘못된 타입 사용을 **컴파일 시점** 에 발견
2. 자동완성 향상
3. 타입이 명확하면 GDScript VM 이 최적화된 명령 사용(약 10~30% 이상 빨라질 수 있음)

### 타입 안전하지 않은 접근과 해결

```gdscript
# 비권장: 반환형이 Node 라서 sprite 메서드를 컴파일러가 모른다
var s = get_node("Sprite2D")

# 권장
@onready var sprite: Sprite2D = $Sprite2D

# 덕 타이핑이 필요할 때
func hit(target: Node) -> void:
	if target.has_method("take_damage"):
		target.take_damage(10)
	# 또는 타입 검사
	if target is Enemy:
		(target as Enemy).take_damage(10)
```

### 경고와 `@warning_ignore`

```gdscript
@warning_ignore("integer_division")
var half: int = 7 / 2
```

경고를 무시하기보다 코드 수정이 먼저입니다. 의도된 동작일 때만 무시하세요.

## 3.15 코딩 컨벤션

| 대상 | 규칙 | 예 |
|------|------|----|
| 파일명 | snake_case | `player_controller.gd` |
| 클래스명 | PascalCase | `PlayerController` |
| 함수/변수 | snake_case | `take_damage` |
| 비공개 | `_` 접두사 | `_update_hp()` |
| 상수 | CONSTANT_CASE | `MAX_SPEED` |
| 시그널 | 과거형 snake_case | `health_changed`, `died` |
| 열거형 이름 | PascalCase, 값 CONSTANT_CASE | `enum State { IDLE }` |
| 시그널 핸들러 | `_on_<노드>_<시그널>` | `_on_timer_timeout` |

## 3.16 종합 예제: 간단한 체력 컴포넌트

```gdscript
class_name HealthComponent
extends Node
## 체력을 관리하는 재사용 컴포넌트. 어떤 액터에도 자식으로 붙인다.

signal changed(current: int, maximum: int)
signal died

@export var max_health: int = 100

var current: int:
	set(value):
		current = clampi(value, 0, max_health)
		changed.emit(current, max_health)
		if current == 0:
			died.emit()

func _ready() -> void:
	current = max_health

func damage(amount: int) -> void:
	if amount <= 0 or current == 0:
		return
	current -= amount

func heal(amount: int) -> void:
	if amount <= 0 or current == 0:
		return
	current += amount

func ratio() -> float:
	return float(current) / float(max_health)
```

사용:

```gdscript
extends CharacterBody2D

@onready var health: HealthComponent = $HealthComponent

func _ready() -> void:
	health.died.connect(queue_free)
	health.changed.connect(func(cur: int, mx: int) -> void:
		print("HP: %d/%d" % [cur, mx]))
	health.damage(30)
```

출력:

```text
HP: 100/100
HP: 70/100
```

## 3.17 흔한 실수

| 실수 | 증상 | 해결 |
|------|------|------|
| 탭/공백 혼용 | 파싱 오류 | 에디터 설정 통일 |
| `:=` 로 `Variant` 추론 | `Cannot infer the type` | 타입 명시 |
| 정수 나눗셈 | 값이 0 | `float` 변환 |
| 배열 참조 공유 | 의도치 않은 변경 | `duplicate()` |
| 람다에서 지역 변수 변경 | 값이 바뀌지 않음 | 참조 타입 사용 |
| `@onready` 변수를 `_init` 에서 사용 | `null` | `_ready` 에서 사용 |
| `Array[int]` 에 다른 타입 대입 | 런타임 오류 | 타입 일치 확인 |
| `yield` 사용 | 파싱 오류 | `await` 사용 |

## 요약

- GDScript 는 파일 = 클래스 구조의 파이썬풍 언어이며, 정적 타입으로 안전성과 성능을 높입니다.
- `var x: int`, `:=`, `const`, `enum`, `match`, 람다, `await` 가 핵심 문법입니다.
- 배열과 딕셔너리는 참조 타입이며, `Array[T]` 로 타입을 지정합니다.
- `class_name`, `extends`, `super()`, `@export`, `@onready` 로 클래스와 노드를 연결합니다.
- 컨벤션(snake_case, 과거형 시그널)을 지키면 팀 협업과 에디터 도구가 편해집니다.

## 연습문제

1. **타입 점검**: 1~2장에서 작성한 스크립트의 모든 변수와 함수에 타입을 명시하고, 프로젝트 설정에서 "타입 없는 선언" 경고를 켜서 남은 경고를 0개로 만드세요.
2. **인벤토리**: `Inventory` 클래스를 확장해 `remove(id, count)`, `has(id, count)`, `total_count()` 를 구현하고 `match` 로 아이템 효과(`potion`, `bomb`)를 처리하세요.
3. **HealthComponent 재사용**: 플레이어와 적 씬에 `HealthComponent` 를 붙이고, `died` 시그널로 각각 다른 동작(플레이어는 게임오버, 적은 `queue_free`)을 하도록 연결하세요.
4. **코루틴 시퀀스**: `await` 를 사용해 "3, 2, 1, 시작!" 카운트다운을 Label 에 1초 간격으로 표시하고, 완료 시 시그널을 방출하는 `Countdown` 씬을 만드세요.

---

[◀ 이전: 2장. 노드와 씬 시스템](ch02-노드와씬_시스템.md) | [📖 목차](00-목차.md) | [다음: 4장. 시그널과 이벤트 기반 설계 ▶](ch04-시그널과이벤트기반설계.md)
