# 8장. 애니메이션: AnimationPlayer와 트윈

[◀ 이전: 7장. 물리 엔진과 충돌 처리](ch07-물리엔진과충돌처리.md) | [📖 목차](00-목차.md) | [다음: 9장. UI: Control 노드와 테마 ▶](ch09-UI_Control노드와테마.md)

---

## 학습 목표

- `AnimationPlayer`가 "어떤 노드의 어떤 속성을 시간에 따라 바꾸는가"를 설명할 수 있다.
- 프로퍼티 트랙, 메서드 호출 트랙, 오디오 트랙, 베지어 트랙을 구분해 사용한다.
- `AnimatedSprite2D`와 `AnimationPlayer`의 역할 차이를 이해하고 선택한다.
- `AnimationTree`와 `AnimationNodeStateMachine`으로 이동·점프·공격 애니메이션을 전환한다.
- `create_tween()`으로 코드 기반 UI/연출 애니메이션을 작성한다.
- 애니메이션 시그널, 루트 모션, 코드 생성 애니메이션 같은 실무 기법을 익힌다.

---

## 8.1 Godot의 애니메이션 도구 지도

Godot에는 목적이 다른 애니메이션 도구가 여럿 있다. 먼저 구분부터 하자.

| 도구 | 성격 | 적합한 용도 |
|------|------|-------------|
| `AnimatedSprite2D` | 프레임 이미지 순차 재생 | 단순 스프라이트 시트 캐릭터 |
| `AnimationPlayer` | 타임라인 기반, 모든 속성 키프레임 | 컷신, 복합 연출, 스프라이트+히트박스 동기화 |
| `AnimationTree` | 애니메이션 블렌딩/상태 기계 | 캐릭터 이동 상태 전환, 블렌드 |
| `Tween` | 코드로 만드는 일회성 보간 | UI 팝업, 피격 흔들림, 숫자 카운트업 |
| `AnimationLibrary` | 애니메이션 묶음 리소스 | 재사용, 리타게팅 |

```mermaid
flowchart LR
    A[애니메이션 필요] --> B{데이터로 미리 제작?}
    B -- 예 --> C{상태 전환/블렌딩 필요?}
    C -- 예 --> D[AnimationPlayer + AnimationTree]
    C -- 아니오 --> E[AnimationPlayer]
    B -- 아니오 --> F[Tween]
```

> [!TIP]
> "에디터에서 눈으로 보며 조정하고 싶은가?"는 AnimationPlayer, "값이 런타임에 정해지는가?"는 Tween이 기본 판단 기준이다.

---

## 8.2 AnimationPlayer 기본

### 8.2.1 구조

`AnimationPlayer`는 `AnimationLibrary`들을 가지고, 각 라이브러리는 `Animation` 리소스를 이름으로 담는다. 기본 라이브러리는 이름이 빈 문자열(`""`)이므로 `play("idle")`처럼 바로 호출한다. `Animation` 하나는 여러 **트랙**으로 이루어지고, 각 트랙은 노드 경로+속성(`Sprite2D:position`) 한 개를 담당한다.

```text
AnimationPlayer
 └─ AnimationLibrary ("")
     ├─ Animation "idle"   (length 1.0s, loop)
     │    ├─ Track: Sprite2D:frame
     │    └─ Track: Sprite2D:scale
     └─ Animation "attack" (length 0.4s)
          ├─ Track: Sprite2D:frame
          ├─ Track: Hitbox/CollisionShape2D:disabled
          └─ Method Track: call_method → _on_attack_hit()
```

### 8.2.2 에디터에서 애니메이션 만들기

1. 씬에 `AnimationPlayer` 노드를 추가한다.
2. 하단 **Animation** 패널에서 `Animation ▾ → New`로 `idle`을 만든다.
3. 길이(Length)와 루프(Loop) 버튼을 설정한다.
4. 속성 옆의 열쇠 아이콘을 눌러 키프레임을 삽입한다.
5. `Autoplay on Load`(별표 아이콘)를 눌러 시작 시 자동 재생을 지정한다.

### 8.2.3 코드에서 제어하기

```gdscript
extends CharacterBody2D

@onready var anim: AnimationPlayer = $AnimationPlayer

func _ready() -> void:
    anim.animation_finished.connect(_on_animation_finished)
    anim.play("idle")

func attack() -> void:
    if anim.current_animation == "attack":
        return
    anim.play("attack")          # 즉시 전환
    # anim.play("attack", 0.1)   # 0.1초 크로스페이드(custom_blend)

func _on_animation_finished(anim_name: StringName) -> void:
    if anim_name == &"attack":
        anim.play("idle")
```

주요 API:

| 메서드/속성 | 설명 |
|-------------|------|
| `play(name, custom_blend=-1, speed=1.0, from_end=false)` | 재생 시작 |
| `play_backwards(name)` | 역재생 |
| `queue(name)` | 현재 애니메이션 뒤에 예약 |
| `pause()` / `stop()` | 일시정지 / 정지 |
| `seek(time, update=true)` | 특정 시간으로 이동 |
| `speed_scale` | 재생 속도 배율 |
| `current_animation`, `is_playing()` | 상태 조회 |
| `animation_finished`, `animation_started` | 시그널 |

> [!NOTE]
> Godot 4에서 시그널의 `anim_name` 타입은 `StringName`이다. 비교할 때 `&"attack"` 리터럴을 쓰면 문자열 변환 비용 없이 비교된다.

---

## 8.3 트랙 종류

| 트랙 | 용도 | 예 |
|------|------|----|
| Property | 속성 값 보간 | `position`, `modulate`, `visible` |
| Position/Rotation/Scale 3D | 3D 변환 최적화 | 스켈레톤 본 |
| Blend Shape | 3D 블렌드 셰이프 | 표정 |
| Call Method | 특정 시점에 함수 호출 | 공격 판정 시작, 발소리 |
| Bezier Curve | 곡선 편집 가능한 float | 정밀한 이징 |
| Audio Playback | 오디오 재생 동기화 | 대사, 효과음 |
| Animation Playback | 다른 AnimationPlayer 제어 | 컷신 |

### 8.3.1 보간 모드

| 설정 | 선택지 | 의미 |
|------|--------|------|
| Interpolation | Nearest / Linear / Cubic | 키 사이 값 계산 방식 |
| Update Mode | Continuous / Discrete / Capture | 연속 갱신 / 키에서만 변경 / 시작값 캡처 |
| Loop Wrap | on/off | 루프 이음매 보간 |

`frame`, `visible`, `disabled`처럼 연속적 의미가 없는 속성은 **Discrete**를 사용해야 한다. 에디터가 자동으로 설정해 주지만, 직접 확인하는 습관이 필요하다.

### 8.3.2 메서드 호출 트랙으로 프레임 정밀 판정

공격 애니메이션의 3번째 프레임에서만 히트박스를 켜는 전형적 패턴이다.

```gdscript
# Player.gd
@onready var hitbox: Area2D = $Hitbox

# 애니메이션의 Call Method 트랙이 호출한다.
func enable_hitbox() -> void:
    hitbox.monitoring = true

func disable_hitbox() -> void:
    hitbox.monitoring = false
```

> [!WARNING]
> 물리 콜백 중에 `monitoring`을 바꾸면 오류가 날 수 있다. 문제가 되면 `set_deferred("monitoring", true)`를 사용하자.

---

## 8.4 코드로 애니메이션 만들기

런타임에 `Animation` 리소스를 생성할 수도 있다. 절차적 연출이나 도구 제작에 유용하다.

```gdscript
extends Node2D

func _ready() -> void:
    var anim := Animation.new()
    anim.length = 1.0
    anim.loop_mode = Animation.LOOP_LINEAR

    var track := anim.add_track(Animation.TYPE_VALUE)
    anim.track_set_path(track, NodePath("Icon:position"))
    anim.track_insert_key(track, 0.0, Vector2(100, 200))
    anim.track_insert_key(track, 0.5, Vector2(100, 150))
    anim.track_insert_key(track, 1.0, Vector2(100, 200))

    var lib := AnimationLibrary.new()
    lib.add_animation(&"bob", anim)

    var player := AnimationPlayer.new()
    add_child(player)
    player.add_animation_library(&"", lib)
    player.play(&"bob")
```

---

## 8.5 AnimatedSprite2D와 비교

`AnimatedSprite2D`는 `SpriteFrames` 리소스에 애니메이션별 프레임 목록과 FPS를 저장한다.

```gdscript
@onready var sprite: AnimatedSprite2D = $AnimatedSprite2D

func _physics_process(_delta: float) -> void:
    if not is_on_floor():
        sprite.play("jump")
    elif absf(velocity.x) > 10.0:
        sprite.play("run")
        sprite.flip_h = velocity.x < 0.0
    else:
        sprite.play("idle")
```

| 항목 | AnimatedSprite2D | AnimationPlayer |
|------|------------------|-----------------|
| 설정 난이도 | 쉬움 | 중간 |
| 프레임 외 속성 동기화 | 불가 | 가능 |
| 이벤트 호출 | `frame_changed` 시그널 | 메서드 트랙 |
| 블렌딩/상태 기계 | 불가 | AnimationTree 연동 |

> [!TIP]
> 프로토타입은 `AnimatedSprite2D`로 시작하고, 히트박스나 이펙트 동기화가 필요해지면 `Sprite2D`(hframes/vframes) + `AnimationPlayer` 조합으로 옮기는 것이 흔한 경로이다.

---

## 8.6 AnimationTree와 상태 기계

### 8.6.1 개념

`AnimationTree`는 자체로 애니메이션을 저장하지 않고, 지정한 `AnimationPlayer`의 애니메이션을 **그래프**로 조합한다. 루트 노드로는 `AnimationNodeStateMachine`, `AnimationNodeBlendTree`, `AnimationNodeBlendSpace1D/2D` 등을 쓴다.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Run: 입력 있음
    Run --> Idle: 입력 없음
    Idle --> Jump: 점프
    Run --> Jump: 점프
    Jump --> Fall: 하강
    Fall --> Idle: 착지
    Idle --> Attack: 공격
    Attack --> Idle: 종료
```

### 8.6.2 설정 순서

1. `AnimationTree` 노드를 추가하고 `Anim Player`에 기존 AnimationPlayer를 지정한다.
2. `Tree Root`를 `AnimationNodeStateMachine`으로 만든다.
3. 상태 노드를 추가하고 각 노드에 애니메이션을 연결한다.
4. 전환(Transition)을 연결하고, 필요하면 `Advance Condition`이나 `Expression`을 지정한다.
5. `Active`를 켠다.

### 8.6.3 코드로 상태 전환

```gdscript
extends CharacterBody2D

@onready var tree: AnimationTree = $AnimationTree
@onready var state_machine: AnimationNodeStateMachinePlayback = \
        tree.get("parameters/playback")

func _ready() -> void:
    tree.active = true

func _physics_process(_delta: float) -> void:
    var dir := Input.get_axis("move_left", "move_right")
    velocity.x = dir * 200.0
    move_and_slide()

    if Input.is_action_just_pressed("attack"):
        state_machine.travel("attack")
    elif not is_on_floor():
        state_machine.travel("fall" if velocity.y > 0.0 else "jump")
    elif absf(dir) > 0.0:
        state_machine.travel("run")
    else:
        state_machine.travel("idle")
```

`travel()`은 현재 상태에서 목표 상태까지 **전환 그래프를 따라** 이동한다. 연결되지 않은 상태로는 갈 수 없으므로 그래프 설계가 중요하다. 즉시 이동하려면 `start("name")`을 쓴다.

### 8.6.4 BlendSpace로 부드러운 이동

`AnimationNodeBlendSpace1D`는 파라미터 값(예: 속도)에 따라 `idle`→`walk`→`run`을 섞는다.

```gdscript
func _physics_process(_delta: float) -> void:
    var speed_ratio := clampf(absf(velocity.x) / max_speed, 0.0, 1.0)
    tree.set("parameters/Locomotion/blend_position", speed_ratio)
```

> [!NOTE]
> 파라미터 경로는 에디터의 AnimationTree 인스펙터 `Parameters` 항목에서 마우스 오른쪽 클릭 → "Copy Property Path"로 정확히 복사할 수 있다.

---

## 8.7 Tween: 코드 기반 애니메이션

### 8.7.1 기본 사용

Godot 4의 `Tween`은 노드가 아니라 `RefCounted` 객체이며, `create_tween()`으로 만든다. 한 번 실행되면 끝나는 일회성이다.

```gdscript
extends Sprite2D

func _ready() -> void:
    var tween := create_tween()
    tween.tween_property(self, "position", Vector2(400, 200), 1.0)
    tween.tween_property(self, "modulate:a", 0.0, 0.5)
    tween.tween_callback(queue_free)
```

기본적으로 단계는 **순차** 실행된다.

### 8.7.2 병렬, 체이닝, 이징

```gdscript
func popup(panel: Control) -> void:
    panel.scale = Vector2.ZERO
    panel.pivot_offset = panel.size / 2.0

    var tween := create_tween()
    tween.set_parallel(true)
    tween.set_trans(Tween.TRANS_BACK).set_ease(Tween.EASE_OUT)
    tween.tween_property(panel, "scale", Vector2.ONE, 0.35)
    tween.tween_property(panel, "modulate:a", 1.0, 0.2).from(0.0)
```

| 메서드 | 설명 |
|--------|------|
| `tween_property(obj, "prop", final, dur)` | 속성 보간 |
| `tween_method(callable, from, to, dur)` | 값을 함수 인자로 전달 |
| `tween_interval(sec)` | 대기 |
| `tween_callback(callable)` | 함수 호출 |
| `set_parallel(true)` | 이후 단계를 동시에 |
| `chain()` | 병렬 모드 중 다음 단계를 순차로 |
| `set_loops(n)` | 반복(0은 무한) |
| `set_trans()`, `set_ease()` | 보간 곡선 |
| `from(value)`, `as_relative()` | 시작값 지정, 상대값 |

### 8.7.3 tween_method로 숫자 카운트업

```gdscript
@onready var score_label: Label = $ScoreLabel

func count_up(from_score: int, to_score: int) -> void:
    var tween := create_tween()
    tween.tween_method(_set_score_text, from_score, to_score, 1.0) \
         .set_trans(Tween.TRANS_QUAD).set_ease(Tween.EASE_OUT)

func _set_score_text(value: int) -> void:
    score_label.text = "SCORE %06d" % value
```

### 8.7.4 피격 연출 예제 (흔들림 + 번쩍임)

```gdscript
var _hit_tween: Tween

func play_hit_effect() -> void:
    if _hit_tween and _hit_tween.is_valid():
        _hit_tween.kill()               # 중복 트윈 방지
    _hit_tween = create_tween()
    modulate = Color(3, 3, 3)           # HDR 밝기로 번쩍
    _hit_tween.tween_property(self, "modulate", Color.WHITE, 0.2)
    for i in 4:
        _hit_tween.parallel().tween_property(
            self, "position:x", position.x + (6 if i % 2 == 0 else -6), 0.05
        ).as_relative()
```

> [!WARNING]
> 같은 속성에 여러 트윈이 동시에 걸리면 서로 값을 덮어쓴다. 새 트윈을 만들기 전에 이전 트윈을 `kill()`하는 패턴을 습관화하자.

### 8.7.5 트윈의 수명과 일시정지

- 트윈은 `create_tween()`을 호출한 노드에 바인딩되어, 노드가 해제되면 자동 정지한다.
- `Node.create_tween()` 대신 `get_tree().create_tween()`은 노드와 무관하게 동작한다.
- `tween.set_pause_mode(Tween.TWEEN_PAUSE_PROCESS)`로 게임 일시정지 중에도 UI 트윈을 재생할 수 있다.
- 처리 모드는 `set_process_mode(Tween.TWEEN_PROCESS_PHYSICS)`로 물리 프레임에 동기화한다.

---

## 8.8 애니메이션과 게임 로직의 통합 패턴

### 8.8.1 애니메이션이 끝나기를 기다리기 (await)

```gdscript
func play_death() -> void:
    set_physics_process(false)
    $AnimationPlayer.play("death")
    await $AnimationPlayer.animation_finished
    queue_free()
```

Tween도 `await tween.finished`로 기다릴 수 있다.

### 8.8.2 루트 모션 (3D)

3D 캐릭터에서 애니메이션에 포함된 이동량을 실제 이동에 쓰려면 `AnimationTree`의 `Root Motion Track`을 지정하고 `get_root_motion_position()`을 사용한다.

```gdscript
func _physics_process(delta: float) -> void:
    var root_pos: Vector3 = tree.get_root_motion_position()
    velocity = (global_transform.basis * root_pos) / delta
    move_and_slide()
```

### 8.8.3 RESET 트랙

`RESET`이라는 이름의 애니메이션은 에디터에서 "기본 상태"를 저장하는 특별한 애니메이션이다. 애니메이션 편집 후 씬이 변형된 채 저장되는 사고를 막아 준다. 항상 만들어 두자.

---

## 8.9 실무 팁과 흔한 실수

| 증상 | 원인 | 해결 |
|------|------|------|
| 애니메이션이 한 프레임만 재생 | 길이(length)가 키 위치보다 짧음 | 길이 조정 |
| `frame`이 보간되어 깜빡임 | Update Mode가 Continuous | Discrete로 변경 |
| 루프가 안 됨 | Loop 비활성 | Loop Mode 설정 |
| AnimationTree가 반응 없음 | `active = false` | 활성화 |
| `travel()`이 안 움직임 | 전환 연결 없음 | 그래프 연결 확인 |
| 트윈이 두 번 실행되어 튐 | 이전 트윈 미정리 | `kill()` 후 재생성 |
| 일시정지 중 UI 트윈 멈춤 | pause mode 기본값 | `TWEEN_PAUSE_PROCESS` |

> [!IMPORTANT]
> AnimationPlayer가 속성을 제어하는 동안 코드가 같은 속성을 바꾸면 매 프레임 애니메이션이 덮어쓴다. "한 속성은 한 주체만 제어한다"는 원칙을 지키자.

---

## 요약

- `AnimationPlayer`는 노드 속성을 트랙·키프레임으로 제어하며, 메서드 트랙으로 게임 로직과 프레임 단위로 동기화한다.
- `AnimatedSprite2D`는 간단한 프레임 재생용, 복합 연출은 `AnimationPlayer`가 적합하다.
- `AnimationTree`의 상태 기계/블렌드 스페이스로 캐릭터 상태 전환을 선언적으로 구성한다.
- `Tween`은 코드 기반 일회성 보간으로 UI와 피격 연출에 이상적이며, 중복 방지를 위해 `kill()`을 활용한다.
- `await`로 애니메이션·트윈의 종료를 기다릴 수 있다.

## 연습문제

1. `Sprite2D`에 `idle`(위아래 2px 흔들림, 1초 루프) 애니메이션을 만들고 `Autoplay`로 설정하라. `RESET` 애니메이션도 추가하라.
2. 공격 애니메이션에 Call Method 트랙을 추가해 0.15초에 히트박스를 켜고 0.3초에 끄도록 구현하라.
3. `AnimationTree` 상태 기계로 `idle`/`run`/`jump`/`fall`을 구성하고 `travel()`로 전환하는 플레이어 스크립트를 작성하라.
4. `Tween`으로 체력 바(`ProgressBar`)가 0.4초 동안 부드럽게 감소하고, 감소 직후 바가 붉게 번쩍이는 효과를 만들어라. 연속 피격 시 이전 트윈이 정리되는지 확인하라.

---

[◀ 이전: 7장. 물리 엔진과 충돌 처리](ch07-물리엔진과충돌처리.md) | [📖 목차](00-목차.md) | [다음: 9장. UI: Control 노드와 테마 ▶](ch09-UI_Control노드와테마.md)
