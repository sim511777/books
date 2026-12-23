# 13장. AI와 내비게이션, 스테이트 머신

[◀ 이전: 12장. 리소스와 오토로드(싱글톤)](ch12-리소스와오토로드_싱글톤.md) | [📖 목차](00-목차.md) | [다음: 14장. 저장/로드와 설정 관리 ▶](ch14-저장_로드와설정관리.md)

---

## 학습 목표

- 유한 상태 기계(FSM)의 개념과 게임 AI에서의 역할을 이해한다.
- enum 기반 FSM과 노드 기반 FSM을 각각 구현한다.
- `NavigationRegion`, `NavigationAgent2D/3D`로 경로 탐색을 구현한다.
- 시야(raycast, Area) 기반 감지와 순찰/추적/공격 AI를 조합한다.
- 회피(avoidance)와 성능 고려 사항을 알고 적용한다.

---

## 13.1 게임 AI의 기본 구성

단순한 적 AI는 세 가지 요소로 나뉩니다.

| 요소 | 질문 | Godot 도구 |
|------|------|-----------|
| 인지(Perception) | 무엇이 보이고 들리는가? | `Area2D`, `RayCast2D`, 그룹 |
| 의사결정(Decision) | 지금 무엇을 해야 하는가? | 상태 기계, 행동 트리 |
| 행동(Action) | 어떻게 실행하는가? | 이동, 내비게이션, 애니메이션 |

이 장에서는 의사결정에 **상태 기계**, 이동에 **내비게이션**을 사용합니다.

---

## 13.2 유한 상태 기계(FSM)

FSM은 어떤 시점에도 **정확히 하나의 상태**에 있고, 조건이 충족되면 **전이(transition)** 로 다른 상태로 이동하는 모델입니다.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Patrol: 일정 시간 경과
    Patrol --> Chase: 플레이어 발견
    Idle --> Chase: 플레이어 발견
    Chase --> Attack: 공격 범위 진입
    Attack --> Chase: 범위 이탈
    Chase --> Patrol: 플레이어 놓침
    Attack --> Dead: HP 0
    Chase --> Dead: HP 0
    Dead --> [*]
```

### 방식 1: enum + match (가장 간단)

```gdscript
extends CharacterBody2D

enum State { IDLE, PATROL, CHASE, ATTACK }

@export var speed: float = 80.0
@export var chase_speed: float = 130.0
var state: State = State.IDLE
var target: Node2D = null

func _physics_process(delta: float) -> void:
    match state:
        State.IDLE:
            _state_idle(delta)
        State.PATROL:
            _state_patrol(delta)
        State.CHASE:
            _state_chase(delta)
        State.ATTACK:
            _state_attack(delta)
    move_and_slide()

func change_state(new_state: State) -> void:
    if new_state == state:
        return
    print("%s: %s -> %s" % [name, State.keys()[state], State.keys()[new_state]])
    state = new_state

func _state_idle(_delta: float) -> void:
    velocity = Vector2.ZERO

func _state_patrol(_delta: float) -> void:
    pass # 13.5절에서 구현

func _state_chase(_delta: float) -> void:
    if target == null:
        change_state(State.PATROL)
        return
    velocity = global_position.direction_to(target.global_position) * chase_speed

func _state_attack(_delta: float) -> void:
    velocity = Vector2.ZERO
```

```text
Goblin: IDLE -> PATROL
Goblin: PATROL -> CHASE
Goblin: CHASE -> ATTACK
```

장점은 단순함, 단점은 상태가 늘어날수록 한 파일이 비대해지고 `enter/exit` 처리가 흩어진다는 것입니다.

### 방식 2: 노드 기반 FSM (확장성 우수)

각 상태를 **별도 노드(스크립트)** 로 만들고 `StateMachine` 노드가 자식 중 하나만 활성화합니다.

```text
Enemy (CharacterBody2D)
├── Sprite2D
├── CollisionShape2D
└── StateMachine (Node)
    ├── Idle (Node)
    ├── Patrol (Node)
    ├── Chase (Node)
    └── Attack (Node)
```

**State 기본 클래스**

```gdscript
# res://ai/state.gd
class_name State
extends Node

signal transitioned(next_state_name: StringName)

var actor: Node = null   # StateMachine이 주입

func enter(_msg: Dictionary = {}) -> void:
    pass

func exit() -> void:
    pass

func update(_delta: float) -> void:
    pass

func physics_update(_delta: float) -> void:
    pass
```

**StateMachine**

```gdscript
# res://ai/state_machine.gd
class_name StateMachine
extends Node

@export var initial_state: State
var current_state: State
var _states: Dictionary = {}

func _ready() -> void:
    # 액터(소유자)가 준비된 뒤 초기화
    await owner.ready
    for child in get_children():
        if child is State:
            _states[child.name.to_lower()] = child
            child.actor = owner
            child.transitioned.connect(_on_transitioned)
    if initial_state:
        current_state = initial_state
        current_state.enter()

func _process(delta: float) -> void:
    if current_state:
        current_state.update(delta)

func _physics_process(delta: float) -> void:
    if current_state:
        current_state.physics_update(delta)

func _on_transitioned(next_name: StringName, msg: Dictionary = {}) -> void:
    var next: State = _states.get(String(next_name).to_lower())
    if next == null or next == current_state:
        return
    current_state.exit()
    current_state = next
    current_state.enter(msg)
```

> [!NOTE]
> 위 코드에서 `transitioned` 시그널은 인자 한 개만 선언했지만, 필요하면 `signal transitioned(next_state_name: StringName, msg: Dictionary)`로 확장하세요. 시그널 선언과 수신 함수의 인자 수가 맞아야 합니다.

**구체적 상태: Chase**

```gdscript
# res://ai/states/chase.gd
extends State

@export var speed: float = 130.0
@export var attack_range: float = 40.0
@export var lose_range: float = 300.0

func enter(_msg: Dictionary = {}) -> void:
    actor.get_node("AnimatedSprite2D").play("run")

func physics_update(_delta: float) -> void:
    var target: Node2D = actor.target
    if target == null:
        transitioned.emit(&"patrol")
        return
    var dist: float = actor.global_position.distance_to(target.global_position)
    if dist <= attack_range:
        transitioned.emit(&"attack")
    elif dist > lose_range:
        actor.target = null
        transitioned.emit(&"patrol")
    else:
        actor.velocity = actor.global_position.direction_to(target.global_position) * speed
        actor.move_and_slide()
```

| 비교 | enum + match | 노드 기반 FSM |
|------|-------------|---------------|
| 코드량(소규모) | 적음 | 많음 |
| 상태 추가 | 파일 비대화 | 노드/스크립트 추가만 |
| 인스펙터 튜닝 | 어려움 | 상태별 `@export` 가능 |
| 재사용 | 낮음 | 높음(플레이어·적 공용) |
| 추천 | 상태 3~4개 | 상태 5개 이상, 팀 작업 |

---

## 13.3 내비게이션 시스템 개요

Godot 4의 내비게이션은 **NavigationServer**가 처리하며 구성 요소는 다음과 같습니다.

| 노드(2D / 3D) | 역할 |
|---------------|------|
| `NavigationRegion2D` / `NavigationRegion3D` | 걸을 수 있는 영역(내비 메시)을 보유 |
| `NavigationPolygon` / `NavigationMesh` | 내비게이션 데이터 리소스 |
| `NavigationAgent2D` / `NavigationAgent3D` | 경로 요청, 다음 지점 계산, 회피 |
| `NavigationObstacle2D` / `NavigationObstacle3D` | 동적 장애물, 회피에 참여 |
| `NavigationLink2D` / `NavigationLink3D` | 끊어진 영역을 잇는 점프/사다리 연결 |

```mermaid
flowchart LR
    Region["NavigationRegion\n(내비 메시)"] --> Server["NavigationServer"]
    Agent["NavigationAgent"] -- "경로 요청" --> Server
    Server -- "경로 반환" --> Agent
    Agent -- "get_next_path_position()" --> Body["CharacterBody"]
```

### 2D 내비 메시 만들기

1. 씬에 `NavigationRegion2D`를 추가한다.
2. 인스펙터에서 **Navigation Polygon**을 새로 만든다.
3. 툴바의 폴리곤 도구로 걸을 수 있는 영역을 그린다. (또는 TileMap의 **Navigation Layer**를 사용)
4. **Bake NavigationPolygon**을 눌러 장애물 제외 영역을 계산한다.

> [!TIP]
> TileSet에 Navigation Layer를 추가하고 바닥 타일마다 내비 폴리곤을 그려두면 타일맵 편집만으로 내비 메시가 자동 구성됩니다.

---

## 13.4 NavigationAgent2D로 이동하기

```text
Enemy (CharacterBody2D)
├── CollisionShape2D
├── Sprite2D
└── NavigationAgent2D
```

```gdscript
extends CharacterBody2D

@export var speed: float = 100.0
@onready var nav: NavigationAgent2D = $NavigationAgent2D

func _ready() -> void:
    nav.path_desired_distance = 4.0
    nav.target_desired_distance = 8.0
    # 첫 프레임에는 내비 맵이 동기화되지 않았을 수 있다
    await get_tree().physics_frame
    set_target(get_global_mouse_position())

func set_target(pos: Vector2) -> void:
    nav.target_position = pos

func _physics_process(_delta: float) -> void:
    if nav.is_navigation_finished():
        velocity = Vector2.ZERO
        return
    var next_pos: Vector2 = nav.get_next_path_position()
    velocity = global_position.direction_to(next_pos) * speed
    move_and_slide()
```

핵심 규칙은 다음과 같습니다.

1. `target_position`을 설정하면 경로가 (다음 물리 프레임에) 계산된다.
2. 매 물리 프레임 `get_next_path_position()`이 다음 웨이포인트를 준다.
3. `is_navigation_finished()`가 `true`가 되면 멈춘다.
4. 이동은 에이전트가 하지 않는다. **직접 `CharacterBody`를 움직여야 한다.**

### 경로 재계산 주기 제어

플레이어를 쫓을 때 매 프레임 `target_position`을 갱신하면 비용이 큽니다. 타이머로 주기를 제한합니다.

```gdscript
extends CharacterBody2D

@export var speed: float = 120.0
@onready var nav: NavigationAgent2D = $NavigationAgent2D
@onready var repath_timer: Timer = $RepathTimer
var target: Node2D

func _ready() -> void:
    repath_timer.wait_time = 0.25
    repath_timer.timeout.connect(_on_repath)
    repath_timer.start()

func _on_repath() -> void:
    if is_instance_valid(target):
        nav.target_position = target.global_position

func _physics_process(_delta: float) -> void:
    if nav.is_navigation_finished():
        return
    var dir := global_position.direction_to(nav.get_next_path_position())
    velocity = dir * speed
    move_and_slide()
```

### 디버그 표시

`NavigationAgent2D`의 **Debug → Enabled**를 켜면 경로가 선으로 그려지고, 메뉴 **디버그 → 내비게이션 가시화(Visible Navigation)** 로 내비 메시가 표시됩니다.

---

## 13.5 순찰(Patrol) 구현

웨이포인트를 `Marker2D` 자식으로 두고 순서대로 순회합니다.

```text
Level
├── Enemy
└── PatrolPoints (Node2D)
    ├── P1 (Marker2D)
    ├── P2 (Marker2D)
    └── P3 (Marker2D)
```

```gdscript
extends CharacterBody2D

@export var patrol_path: Node2D        # PatrolPoints 노드를 지정
@export var speed: float = 70.0
@export var wait_time: float = 1.0

@onready var nav: NavigationAgent2D = $NavigationAgent2D

var _points: Array[Vector2] = []
var _index := 0
var _waiting := false

func _ready() -> void:
    for p in patrol_path.get_children():
        _points.append((p as Node2D).global_position)
    await get_tree().physics_frame
    _go_next()

func _go_next() -> void:
    if _points.is_empty():
        return
    nav.target_position = _points[_index]
    _index = (_index + 1) % _points.size()

func _physics_process(_delta: float) -> void:
    if _waiting:
        return
    if nav.is_navigation_finished():
        _wait_then_continue()
        return
    velocity = global_position.direction_to(nav.get_next_path_position()) * speed
    move_and_slide()

func _wait_then_continue() -> void:
    _waiting = true
    velocity = Vector2.ZERO
    await get_tree().create_timer(wait_time).timeout
    _waiting = false
    _go_next()
```

---

## 13.6 감지(Perception)

### Area2D 시야 범위

```gdscript
extends CharacterBody2D

var target: Node2D = null

func _on_vision_area_body_entered(body: Node2D) -> void:
    if body.is_in_group("player") and _has_line_of_sight(body):
        target = body

func _on_vision_area_body_exited(body: Node2D) -> void:
    if body == target:
        target = null

func _has_line_of_sight(body: Node2D) -> bool:
    var space := get_world_2d().direct_space_state
    var query := PhysicsRayQueryParameters2D.create(
        global_position, body.global_position, 1, [get_rid()]  # 마스크 1: 벽
    )
    var hit := space.intersect_ray(query)
    return hit.is_empty()    # 벽에 막히지 않으면 시야 확보
```

`Area2D`가 "범위 안에 있는가"를, `intersect_ray`가 "벽에 가려졌는가"를 판단하는 2단계 구조입니다.

### 시야각(FOV) 검사

```gdscript
@export_range(10.0, 180.0) var fov_degrees: float = 90.0
var facing := Vector2.RIGHT

func _in_fov(p: Vector2) -> bool:
    var to_target := global_position.direction_to(p)
    var angle := rad_to_deg(facing.angle_to(to_target))
    return absf(angle) <= fov_degrees * 0.5
```

### 청각 구현 아이디어

플레이어가 소리를 낼 때 `EventBus.noise_made.emit(position, radius)`를 보내고, 적은 자기와의 거리가 `radius` 이내이면 해당 위치로 `Investigate` 상태로 이동하게 만들 수 있습니다. (12장의 이벤트 버스 활용)

---

## 13.7 3D 내비게이션

3D도 구조가 같습니다. 차이는 메시를 **베이크**해야 한다는 점과 `NavigationMesh` 파라미터입니다.

1. `NavigationRegion3D` 아래에 레벨 지오메트리(`MeshInstance3D`, `StaticBody3D`)를 자식으로 둔다.
2. `NavigationMesh`를 만들고 **Agent Radius / Height / Max Climb / Max Slope**를 캐릭터에 맞춘다.
3. 툴바의 **Bake NavigationMesh**를 누른다.

```gdscript
extends CharacterBody3D

@export var speed: float = 4.0
@export var gravity: float = 20.0
@onready var nav: NavigationAgent3D = $NavigationAgent3D

func move_to(point: Vector3) -> void:
    nav.target_position = point

func _physics_process(delta: float) -> void:
    if not is_on_floor():
        velocity.y -= gravity * delta
    if nav.is_navigation_finished():
        velocity.x = 0.0
        velocity.z = 0.0
    else:
        var next := nav.get_next_path_position()
        var dir := (next - global_position)
        dir.y = 0.0
        dir = dir.normalized()
        velocity.x = dir.x * speed
        velocity.z = dir.z * speed
        if dir.length() > 0.01:
            look_at(global_position + dir, Vector3.UP)
    move_and_slide()
```

클릭한 위치로 이동시키려면 카메라에서 레이를 쏩니다.

```gdscript
func _unhandled_input(event: InputEvent) -> void:
    if event is InputEventMouseButton and event.pressed and event.button_index == MOUSE_BUTTON_LEFT:
        var cam := get_viewport().get_camera_3d()
        var from := cam.project_ray_origin(event.position)
        var to := from + cam.project_ray_normal(event.position) * 1000.0
        var q := PhysicsRayQueryParameters3D.create(from, to)
        var hit := get_world_3d().direct_space_state.intersect_ray(q)
        if hit:
            $Unit.move_to(hit.position)
```

---

## 13.8 회피(Avoidance)

여러 에이전트가 서로 겹치지 않고 이동하도록 **RVO 회피**를 지원합니다.

```gdscript
func _ready() -> void:
    nav.avoidance_enabled = true
    nav.radius = 14.0
    nav.max_speed = speed
    nav.velocity_computed.connect(_on_velocity_computed)

func _physics_process(_delta: float) -> void:
    if nav.is_navigation_finished():
        return
    var dir := global_position.direction_to(nav.get_next_path_position())
    # 직접 이동하지 않고 에이전트에게 "원하는 속도"를 전달
    nav.velocity = dir * speed

func _on_velocity_computed(safe_velocity: Vector2) -> void:
    velocity = safe_velocity
    move_and_slide()
```

> [!IMPORTANT]
> 회피를 켜면 이동은 반드시 `velocity_computed` 콜백에서 수행합니다. 안 그러면 회피가 적용되지 않은 속도로 움직입니다.

| 속성 | 설명 |
|------|------|
| `radius` | 다른 에이전트와 유지할 크기 |
| `neighbor_distance` | 이웃을 탐색하는 거리 |
| `max_neighbors` | 고려할 최대 이웃 수 |
| `time_horizon_agents` | 충돌 예측 시간 |
| `avoidance_layers/mask` | 어떤 그룹끼리 회피할지 |

---

## 13.9 통합 예제: 순찰-추적-공격 적

```gdscript
extends CharacterBody2D

enum State { PATROL, CHASE, ATTACK, STUNNED }

@export var patrol_speed := 60.0
@export var chase_speed := 120.0
@export var attack_range := 36.0
@export var attack_cooldown := 1.0

@onready var nav: NavigationAgent2D = $NavigationAgent2D
@onready var vision: Area2D = $VisionArea
@onready var anim: AnimatedSprite2D = $AnimatedSprite2D

var state := State.PATROL
var target: Node2D
var _can_attack := true

func _ready() -> void:
    vision.body_entered.connect(_on_seen)
    vision.body_exited.connect(_on_lost)

func _on_seen(body: Node2D) -> void:
    if body.is_in_group("player"):
        target = body
        _set_state(State.CHASE)

func _on_lost(body: Node2D) -> void:
    if body == target:
        target = null
        _set_state(State.PATROL)

func _set_state(s: State) -> void:
    if s == state:
        return
    state = s
    match s:
        State.PATROL: anim.play("walk")
        State.CHASE: anim.play("run")
        State.ATTACK: anim.play("attack")

func _physics_process(_delta: float) -> void:
    match state:
        State.CHASE:
            if not is_instance_valid(target):
                _set_state(State.PATROL)
                return
            if global_position.distance_to(target.global_position) <= attack_range:
                _set_state(State.ATTACK)
            else:
                nav.target_position = target.global_position
                _move_along_path(chase_speed)
        State.ATTACK:
            velocity = Vector2.ZERO
            if is_instance_valid(target) and _can_attack:
                _do_attack()
            if is_instance_valid(target) and global_position.distance_to(target.global_position) > attack_range * 1.2:
                _set_state(State.CHASE)
    move_and_slide()

func _move_along_path(spd: float) -> void:
    if nav.is_navigation_finished():
        velocity = Vector2.ZERO
        return
    velocity = global_position.direction_to(nav.get_next_path_position()) * spd

func _do_attack() -> void:
    _can_attack = false
    if target.has_method("take_damage"):
        target.take_damage(10)
    await get_tree().create_timer(attack_cooldown).timeout
    _can_attack = true
```

---

## 13.10 모범 사례와 흔한 실수

- 내비게이션 쿼리는 **물리 프레임**(`_physics_process`)에서 수행한다.
- 첫 프레임에는 맵이 비어 있으므로 `await get_tree().physics_frame` 후 목표를 설정한다.
- 경로 갱신은 타이머로 간격을 두고, 목표가 크게 변했을 때만 갱신한다.
- 에이전트 `radius`를 내비 메시의 Agent Radius와 일치시킨다.
- 많은 적이 있을 때는 AI 틱을 분산(프레임마다 일부만 갱신)한다.
- 상태 전이 조건은 한곳에 모아 디버깅하기 쉽게 한다. 상태 이름을 `print`/`Label`로 표시한다.

| 증상 | 원인 | 해결 |
|------|------|------|
| 적이 움직이지 않음 | 내비 메시 미베이크 / 맵 동기화 전 | Bake 후 한 프레임 대기 |
| 벽 모서리에 끼임 | 에이전트 반경 불일치 | `radius`, 메시 파라미터 조정 |
| 경로가 계속 흔들림 | 매 프레임 목표 갱신 | 타이머로 주기 제한 |
| 회피 켰는데 겹침 | `velocity_computed` 미사용 | 콜백에서 이동 |
| 상태가 매 프레임 깜빡임 | 진입/이탈 임계값이 같음 | 히스테리시스(`lose_range > detect_range`) |
| 3D에서 공중으로 이동 | y축 처리 누락 | 수평 속도만 계산하고 중력 적용 |

---

## 요약

- FSM은 "현재 상태 하나 + 전이 조건"으로 AI를 구조화한다. 규모에 따라 enum 방식과 노드 방식을 선택한다.
- `NavigationRegion`이 걸을 수 있는 영역을, `NavigationAgent`가 경로 계산을 담당하며 실제 이동은 우리가 구현한다.
- 감지는 `Area`(범위) + `RayCast`(가림) + FOV 계산을 조합한다.
- 회피는 `avoidance_enabled`와 `velocity_computed` 콜백으로 적용한다.
- 경로 갱신 빈도와 AI 틱을 관리하여 성능을 확보한다.

## 연습문제

1. **노드 FSM**: `Idle`, `Patrol`, `Chase`, `Attack`, `Dead` 상태를 노드 기반 FSM으로 구현하고, 현재 상태 이름을 머리 위 `Label`에 표시하라.
2. **순찰 경로**: `Marker2D`로 4개 지점을 만들고 왕복(ping-pong) 순찰이 되도록 13.5절 코드를 수정하라.
3. **시야각 AI**: FOV 90도, 거리 250px, 벽 차단 시야를 가진 감시병을 만들고 플레이어가 뒤에서 접근하면 발각되지 않음을 확인하라.
4. **도전**: 적 20마리가 한 목표를 향해 이동할 때 회피를 켜고 끈 결과를 비교하고, 경로 갱신 주기에 따른 프레임 시간을 프로파일러로 측정하라.

---

[◀ 이전: 12장. 리소스와 오토로드(싱글톤)](ch12-리소스와오토로드_싱글톤.md) | [📖 목차](00-목차.md) | [다음: 14장. 저장/로드와 설정 관리 ▶](ch14-저장_로드와설정관리.md)
