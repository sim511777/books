# 16장. C#과 GDExtension 개요

[◀ 이전: 15장 셰이더 언어 기초](ch15-셰이더언어기초.md) | [📖 목차](00-목차.md) | [다음: 17장 성능 최적화와 멀티플랫폼 내보내기 ▶](ch17-성능최적화와멀티플랫폼내보내기.md)

---

지금까지 이 책은 GDScript만 사용했습니다. GDScript는 엔진과 가장 긴밀하게 통합되어 있고 생산성이 높지만, 프로젝트가 커지거나 기존 .NET 자산이 있거나 CPU 집약적 연산이 필요하면 다른 선택지가 필요합니다. Godot 4는 세 가지 확장 경로를 제공합니다.

| 방식 | 언어 | 엔진 재컴파일 | 주 용도 |
|------|------|---------------|---------|
| GDScript | GDScript | 불필요 | 게임플레이, 툴, 프로토타입 |
| Godot .NET | C# (.NET 8) | 불필요 | 대규모 게임 로직, .NET 라이브러리 활용 |
| GDExtension | C++, Rust, Go 등 | 불필요(공유 라이브러리) | 고성능 연산, 네이티브 라이브러리 연동 |
| 엔진 모듈 | C++ | 필요 | 엔진 코어 수정 (고급) |

이 장에서는 C# 기초, GDScript와의 차이, 두 언어의 상호 호출, GDExtension의 구조를 다룹니다.

> [!NOTE]
> 이 장은 Godot 4.3 이상 기준입니다. C#을 쓰려면 반드시 **.NET 빌드**의 Godot 에디터와 .NET 8 SDK가 필요합니다. 현재 Godot 4.x의 C#은 Web 내보내기를 지원하지 않습니다(Android/iOS는 버전별 상태 확인 필요).

## 16.1 Godot .NET 환경 준비

1. [godotengine.org](https://godotengine.org)에서 ".NET" 버전을 내려받습니다.
2. [.NET 8 SDK](https://dotnet.microsoft.com/download)를 설치하고 확인합니다.

```bash
dotnet --version
```

```text
8.0.404
```

3. 새 프로젝트를 만들 때 **C#** 을 선택하거나, 기존 프로젝트에서 `Project > Tools > C# > Create C# solution`을 실행합니다.

생성되는 파일은 다음과 같습니다.

```text
my-game/
├── project.godot
├── my-game.csproj
├── my-game.sln
└── Player.cs
```

`.csproj`는 Godot SDK를 참조합니다.

```xml
<Project Sdk="Godot.NET.Sdk/4.3.0">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <EnableDynamicLoading>true</EnableDynamicLoading>
    <RootNamespace>MyGame</RootNamespace>
  </PropertyGroup>
</Project>
```

외부 편집기는 Visual Studio, JetBrains Rider, VS Code(C# Dev Kit)를 `Editor Settings > Dotnet > Editor`에서 지정합니다. 코드를 수정한 뒤에는 에디터 우상단의 **Build(망치)** 버튼으로 어셈블리를 빌드해야 변경이 반영됩니다. GDScript처럼 저장만으로 반영되지 않는 점이 가장 흔한 혼란입니다.

## 16.2 첫 C# 스크립트

2D 플레이어 이동을 GDScript와 C#으로 나란히 비교해 봅시다.

```gdscript
# player.gd
extends CharacterBody2D

@export var speed: float = 220.0
@export var jump_velocity: float = -420.0

var gravity: float = ProjectSettings.get_setting("physics/2d/default_gravity")

func _physics_process(delta: float) -> void:
	if not is_on_floor():
		velocity.y += gravity * delta
	if Input.is_action_just_pressed("jump") and is_on_floor():
		velocity.y = jump_velocity
	var dir := Input.get_axis("move_left", "move_right")
	velocity.x = dir * speed
	move_and_slide()
```

```csharp
// Player.cs
using Godot;

public partial class Player : CharacterBody2D
{
    [Export] public float Speed { get; set; } = 220.0f;
    [Export] public float JumpVelocity { get; set; } = -420.0f;

    private float _gravity =
        ProjectSettings.GetSetting("physics/2d/default_gravity").AsSingle();

    public override void _PhysicsProcess(double delta)
    {
        Vector2 v = Velocity;

        if (!IsOnFloor())
            v.Y += _gravity * (float)delta;

        if (Input.IsActionJustPressed("jump") && IsOnFloor())
            v.Y = JumpVelocity;

        float dir = Input.GetAxis("move_left", "move_right");
        v.X = dir * Speed;

        Velocity = v;
        MoveAndSlide();
    }
}
```

### 핵심 규칙

- 클래스는 **`partial`** 이어야 합니다. 소스 제너레이터가 바인딩 코드를 추가하기 때문입니다.
- **클래스 이름과 파일 이름이 일치**해야 노드에 부착할 수 있습니다(`Player.cs` ↔ `class Player`).
- 엔진 API는 **PascalCase**입니다. `move_and_slide()` → `MoveAndSlide()`, `is_on_floor` → `IsOnFloor`.
- `delta`는 `double`입니다. 벡터 연산에는 `(float)` 캐스팅이 필요합니다.
- C#의 `Vector2`는 구조체라서 `Velocity.Y += 1`처럼 속성의 필드를 직접 수정할 수 없습니다. 지역 변수에 복사해 고친 뒤 되돌려 대입합니다(위 코드 참고).

## 16.3 GDScript와 C# 문법 대응

| 개념 | GDScript | C# |
|------|----------|----|
| 변수 선언 | `var hp: int = 10` | `int hp = 10;` / `var hp = 10;` |
| 상수 | `const MAX = 5` | `private const int Max = 5;` |
| 내보내기 | `@export var speed := 100.0` | `[Export] public float Speed { get; set; } = 100f;` |
| onready | `@onready var s = $Sprite2D` | `_s = GetNode<Sprite2D>("Sprite2D");` (`_Ready`) |
| 시그널 선언 | `signal died(by)` | `[Signal] public delegate void DiedEventHandler(Node by);` |
| 시그널 발신 | `died.emit(x)` | `EmitSignal(SignalName.Died, x);` |
| 시그널 연결 | `died.connect(_on_died)` | `Died += OnDied;` |
| 그룹 | `add_to_group("enemy")` | `AddToGroup("enemy");` |
| 노드 경로 | `$Path/To` | `GetNode<T>("Path/To")` |
| 씬 로드 | `preload("res://a.tscn")` | `GD.Load<PackedScene>("res://a.tscn")` |
| 출력 | `print("hi")` | `GD.Print("hi");` |
| 열거형 | `enum State {IDLE, RUN}` | `enum State { Idle, Run }` |
| 타입 확인 | `body is Player` | `body is Player p` |

### 시그널 예제

```csharp
using Godot;

public partial class Health : Node
{
    [Signal] public delegate void ChangedEventHandler(int current, int max);
    [Signal] public delegate void DiedEventHandler();

    [Export] public int Max { get; set; } = 100;
    public int Current { get; private set; }

    public override void _Ready() => Current = Max;

    public void TakeDamage(int amount)
    {
        Current = Mathf.Max(0, Current - amount);
        EmitSignal(SignalName.Changed, Current, Max);
        if (Current == 0)
            EmitSignal(SignalName.Died);
    }
}
```

구독 쪽에서는 C# 이벤트 구문을 사용합니다. **구독 해제를 잊으면** 해제된 객체를 참조하는 문제가 생길 수 있으므로 `_ExitTree`에서 `-=` 하는 습관을 들이세요.

```csharp
public partial class HealthBar : ProgressBar
{
    private Health _health;

    public override void _Ready()
    {
        _health = GetNode<Health>("../Health");
        _health.Changed += OnChanged;
    }

    public override void _ExitTree() => _health.Changed -= OnChanged;

    private void OnChanged(int current, int max)
    {
        MaxValue = max;
        Value = current;
    }
}
```

### 문자열 이름 대신 `SignalName`/`MethodName`/`PropertyName`

소스 제너레이터가 `SignalName.Died`, `MethodName.TakeDamage`, `PropertyName.Speed` 같은 `StringName` 상수를 만들어 줍니다. 오타를 컴파일 시점에 잡고, 문자열 할당도 피할 수 있으므로 문자열 리터럴 대신 사용하세요.

## 16.4 C# 고유의 장점과 주의점

**장점**

- 정적 타입, 제네릭, LINQ, `async/await`, 풍부한 NuGet 생태계
- 강력한 IDE 지원(리팩터링, 디버거 중단점, 단위 테스트)
- 일반적으로 GDScript보다 순수 연산 속도가 빠름

**주의점**

- 엔진 호출(마샬링) 비용이 있어서 **프레임마다 수천 번 엔진 API를 호출**하면 이점이 사라집니다.
- GC 할당이 쌓이면 끊김이 생길 수 있습니다. `_Process` 안에서 `new`, LINQ, 문자열 연결을 피하세요.
- `Godot.Collections.Array`/`Dictionary`는 Variant 기반이라 `List<T>`보다 느립니다. 내부 로직은 .NET 컬렉션, 엔진 경계에서만 Godot 컬렉션을 쓰세요.
- 비동기 대기는 `await ToSignal(...)`을 사용합니다.

```csharp
public async void Flash()
{
    Modulate = Colors.Red;
    await ToSignal(GetTree().CreateTimer(0.1), SceneTreeTimer.SignalName.Timeout);
    Modulate = Colors.White;
}
```

> [!WARNING]
> `async void`는 예외가 호출자에게 전파되지 않습니다. 이벤트 핸들러 외에는 `async Task`를 사용하고, 노드가 해제된 뒤 재개될 수 있으므로 `IsInstanceValid(this)`로 확인하세요.

## 16.5 GDScript와 C# 혼용

한 프로젝트에서 두 언어를 섞어 쓸 수 있습니다. 예를 들어 게임플레이는 GDScript, 무거운 알고리즘(경로탐색, 절차적 생성)은 C#으로 분리하는 방식입니다.

### GDScript에서 C# 호출

```gdscript
extends Node

func _ready() -> void:
	var gen = $MapGenerator            # C# 스크립트가 붙은 노드
	var grid: Array = gen.Generate(64, 64, 12345)
	print("생성된 셀: ", grid.size())
	gen.connect("Finished", _on_finished)  # C# 시그널은 PascalCase 이름

func _on_finished() -> void:
	print("맵 생성 완료")
```

### C#에서 GDScript 호출

GDScript는 컴파일 타입이 없으므로 `Call`, `Get`, `Set`을 사용합니다.

```csharp
var ui = GetNode("../HUD");
ui.Call("show_message", "Stage Clear");
int score = (int)ui.Get("score");
ui.Set("score", score + 100);
```

타입 안정성을 원하면 `ui.HasMethod("show_message")` 확인 후 호출하거나, 경계를 C# 인터페이스 대신 **시그널/그룹**으로 설계하세요.

> [!TIP]
> 언어 경계를 최소화하세요. 두 언어가 서로 빈번히 호출하는 구조는 이름 규칙(snake_case ↔ PascalCase) 혼동과 타입 오류의 원인이 됩니다.

## 16.6 C# 리소스와 커스텀 클래스

`Resource`를 상속한 C# 클래스도 인스펙터에 노출할 수 있습니다.

```csharp
using Godot;

[GlobalClass]
public partial class WeaponData : Resource
{
    [Export] public string DisplayName { get; set; } = "Sword";
    [Export] public int Damage { get; set; } = 10;
    [Export] public float Cooldown { get; set; } = 0.4f;
    [Export] public Texture2D Icon { get; set; }
}
```

`[GlobalClass]`를 붙이면 에디터의 "새 리소스" 목록과 GDScript의 `class_name`처럼 전역 타입으로 나타납니다. 12장에서 만든 데이터 주도 설계를 그대로 C#으로 옮길 수 있습니다.

`[Tool]` 특성을 쓰면 에디터 안에서 스크립트가 실행됩니다.

```csharp
[Tool]
public partial class SpawnMarker : Marker2D
{
    public override void _Process(double delta)
    {
        if (Engine.IsEditorHint())
            QueueRedraw();
    }
}
```

## 16.7 단위 테스트와 디버깅

C#의 큰 장점 중 하나는 일반 .NET 테스트 프레임워크를 쓸 수 있다는 점입니다. 엔진과 무관한 순수 로직(데미지 계산, 인벤토리)을 별도 클래스로 분리하면 xUnit으로 테스트할 수 있습니다.

```csharp
// DamageCalculator.cs — Godot 의존성 없음
public static class DamageCalculator
{
    public static int Compute(int baseDamage, float crit, int armor)
        => System.Math.Max(1, (int)(baseDamage * crit) - armor);
}
```

```bash
dotnet test tests/Logic.Tests.csproj
```

```text
Passed!  - Failed: 0, Passed: 6, Skipped: 0, Total: 6
```

디버깅은 Rider/VS에서 Godot 실행 파일을 연결하거나, VS Code의 `launch.json`에 Godot 실행을 등록해 중단점을 사용합니다.

## 16.8 GDExtension이란

**GDExtension**은 엔진을 다시 컴파일하지 않고 **네이티브 공유 라이브러리(.dll/.so/.dylib)** 로 새 클래스, 노드, 리소스를 추가하는 C ABI 인터페이스입니다. Godot 3의 GDNative 후속이며 C++(godot-cpp), Rust(godot-rust/gdext), Swift, Go 등 여러 언어 바인딩이 있습니다.

```mermaid
flowchart LR
    A[Godot 엔진] -->|gdextension_interface.h| B[GDExtension C ABI]
    B --> C[godot-cpp C++ 바인딩]
    B --> D[gdext Rust 바인딩]
    C --> E[libmygame.so / dll]
    D --> E
    E -->|.gdextension 파일로 등록| A
```

### 언제 GDExtension을 쓰는가

| 상황 | 권장 |
|------|------|
| 일반 게임 로직 | GDScript |
| .NET 라이브러리 필요, 대형 코드베이스 | C# |
| 수만 개 개체 시뮬레이션, 물리/AI 핫패스 | GDExtension(C++/Rust) |
| 기존 C/C++ 라이브러리(오디오 코덱, 네트워크 SDK) 연동 | GDExtension |
| 상용 SDK 통합(콘솔 등) | GDExtension 또는 엔진 모듈 |

> [!IMPORTANT]
> 성능 문제는 먼저 프로파일러로 확인하세요. 대부분의 병목은 알고리즘 구조(매 프레임 탐색, 과다한 노드)에 있으며 언어 교체 없이도 해결됩니다(17장).

## 16.9 godot-cpp로 C++ 확장 만들기

### 준비

```bash
mkdir gdext-demo; cd gdext-demo
git init
git submodule add -b 4.3 https://github.com/godotengine/godot-cpp.git
pip install scons
```

디렉터리 구조:

```text
gdext-demo/
├── godot-cpp/
├── src/
│   ├── register_types.cpp
│   ├── register_types.h
│   └── counter.h / counter.cpp
├── demo/                 # Godot 프로젝트
│   ├── project.godot
│   └── bin/counter.gdextension
└── SConstruct
```

### 클래스 정의

```cpp
// src/counter.h
#pragma once
#include <godot_cpp/classes/node.hpp>

using namespace godot;

class Counter : public Node {
    GDCLASS(Counter, Node)

    int count = 0;
    int step = 1;

protected:
    static void _bind_methods();

public:
    void increment();
    void set_step(int p_step) { step = p_step; }
    int get_step() const { return step; }
    int get_count() const { return count; }
};
```

```cpp
// src/counter.cpp
#include "counter.h"
#include <godot_cpp/core/class_db.hpp>

void Counter::_bind_methods() {
    ClassDB::bind_method(D_METHOD("increment"), &Counter::increment);
    ClassDB::bind_method(D_METHOD("get_count"), &Counter::get_count);
    ClassDB::bind_method(D_METHOD("set_step", "step"), &Counter::set_step);
    ClassDB::bind_method(D_METHOD("get_step"), &Counter::get_step);
    ADD_PROPERTY(PropertyInfo(Variant::INT, "step"), "set_step", "get_step");
    ADD_SIGNAL(MethodInfo("count_changed", PropertyInfo(Variant::INT, "value")));
}

void Counter::increment() {
    count += step;
    emit_signal("count_changed", count);
}
```

### 등록 코드

```cpp
// src/register_types.cpp
#include "register_types.h"
#include "counter.h"
#include <godot_cpp/core/class_db.hpp>
#include <godot_cpp/godot.hpp>

using namespace godot;

void initialize_module(ModuleInitializationLevel p_level) {
    if (p_level != MODULE_INITIALIZATION_LEVEL_SCENE) return;
    GDREGISTER_CLASS(Counter);
}

void uninitialize_module(ModuleInitializationLevel p_level) {
    if (p_level != MODULE_INITIALIZATION_LEVEL_SCENE) return;
}

extern "C" {
GDExtensionBool GDE_EXPORT counter_init(
        GDExtensionInterfaceGetProcAddress p_get_proc_address,
        const GDExtensionClassLibraryPtr p_library,
        GDExtensionInitialization *r_initialization) {
    GDExtensionBinding::InitObject init_obj(p_get_proc_address, p_library, r_initialization);
    init_obj.register_instance_binding_callbacks(nullptr, nullptr); // 생략 가능
    init_obj.set_minimum_library_initialization_level(MODULE_INITIALIZATION_LEVEL_SCENE);
    init_obj.register_initializer(initialize_module);
    init_obj.register_terminator(uninitialize_module);
    return init_obj.init();
}
}
```

> [!NOTE]
> 실제 `register_types.cpp` 템플릿은 godot-cpp 버전에 따라 약간 다릅니다. 공식 `godot-cpp-template` 저장소를 시작점으로 쓰는 것이 가장 안전합니다.

### .gdextension 파일

```ini
[configuration]
entry_symbol = "counter_init"
compatibility_minimum = "4.3"

[libraries]
linux.debug.x86_64   = "res://bin/libcounter.linux.template_debug.x86_64.so"
linux.release.x86_64 = "res://bin/libcounter.linux.template_release.x86_64.so"
windows.debug.x86_64   = "res://bin/counter.windows.template_debug.x86_64.dll"
windows.release.x86_64 = "res://bin/counter.windows.template_release.x86_64.dll"
macos.debug   = "res://bin/libcounter.macos.template_debug.framework"
macos.release = "res://bin/libcounter.macos.template_release.framework"
```

### 빌드

```bash
cd godot-cpp
scons platform=windows target=template_debug -j8
cd ..
scons platform=windows target=template_debug
```

```text
scons: Reading SConscript files ...
scons: done reading SConscript files.
Compiling src/counter.cpp ...
Linking Library demo/bin/counter.windows.template_debug.x86_64.dll ...
scons: done building targets.
```

### GDScript에서 사용

빌드 후 에디터를 재시작하면 `Counter`가 노드 추가 목록에 나타납니다.

```gdscript
extends Node

func _ready() -> void:
	var c := Counter.new()
	c.step = 5
	c.count_changed.connect(func(v): print("count = ", v))
	add_child(c)
	c.increment()
	c.increment()
```

```text
count = 5
count = 10
```

## 16.10 Rust(gdext) 간단 소개

Rust 바인딩 `godot-rust`는 매크로로 보일러플레이트를 줄입니다.

```rust
use godot::prelude::*;
use godot::classes::{ISprite2D, Sprite2D};

struct MyExtension;

#[gdextension]
unsafe impl ExtensionLibrary for MyExtension {}

#[derive(GodotClass)]
#[class(base=Sprite2D)]
struct Spinner {
    #[export]
    speed: f64,
    base: Base<Sprite2D>,
}

#[godot_api]
impl ISprite2D for Spinner {
    fn init(base: Base<Sprite2D>) -> Self {
        Self { speed: 3.0, base }
    }

    fn physics_process(&mut self, delta: f64) {
        let rot = self.base().get_rotation() + (self.speed * delta) as f32;
        self.base_mut().set_rotation(rot);
    }
}
```

`cargo build` 후 `.gdextension` 파일에 생성된 라이브러리 경로를 지정하면 동일하게 노드로 사용할 수 있습니다.

## 16.11 선택 가이드와 실무 팁

| 기준 | GDScript | C# | GDExtension |
|------|----------|----|-------------|
| 반복 개발 속도 | 최상 | 보통(빌드 필요) | 느림(컴파일, 에디터 재시작) |
| 런타임 성능 | 보통 | 좋음 | 최상 |
| 플랫폼 지원 | 전부 | Web 제한 | 플랫폼별 빌드 필요 |
| 학습 곡선 | 낮음 | 중간 | 높음 |
| 팀 협업/테스트 | 보통 | 우수 | 우수 |

- 처음에는 GDScript로 전부 만들고, 병목이 확인된 부분만 옮기세요.
- GDExtension 라이브러리는 **내보내기 플랫폼마다** 빌드해 `.gdextension`에 등록해야 합니다.
- 에디터가 열려 있는 동안 DLL이 잠겨 재빌드가 실패할 수 있습니다. 4.2+ 의 핫 리로드를 지원하더라도 문제가 생기면 에디터를 닫고 빌드합니다.

## 16.12 흔한 실수

| 증상 | 원인 | 해결 |
|------|------|------|
| 스크립트를 노드에 붙일 수 없음 | 클래스명≠파일명 또는 `partial` 누락 | 이름 일치, `partial` 추가 |
| 코드를 고쳤는데 반영 안 됨 | 빌드 안 함 | 에디터에서 Build 실행 |
| `[Export]` 값이 인스펙터에 안 보임 | 지원되지 않는 타입, 필드 접근자 문제 | `public` 프로퍼티 + 지원 타입 사용 |
| `Velocity.Y += x` 컴파일 오류 | 구조체 복사 | 지역 변수에 복사 후 재대입 |
| GDExtension 클래스 인식 안 됨 | 엔트리 심볼 불일치, 경로 오류 | `entry_symbol`과 `.gdextension` 경로 확인, 콘솔 로그 점검 |
| 내보낸 빌드에서 확장이 없음 | 해당 플랫폼 라이브러리 미등록 | `[libraries]`에 모든 타깃 추가 |

## 요약

- Godot는 GDScript, C#(.NET 8), GDExtension(C/C++/Rust 등)을 지원하며 한 프로젝트에서 혼용할 수 있습니다.
- C#은 `partial` 클래스, PascalCase API, `[Export]`, `[Signal]`, `SignalName` 상수가 핵심입니다.
- 언어 경계는 시그널과 그룹으로 느슨하게 설계하고 호출 횟수를 줄입니다.
- GDExtension은 `.gdextension` 파일과 C ABI로 네이티브 클래스를 등록하며, 핫패스나 외부 라이브러리 연동에 적합합니다.
- 최적화는 항상 프로파일링 이후에 결정합니다.

## 연습문제

1. 7장의 GDScript 플레이어 이동 스크립트를 C#으로 변환하세요. `Velocity` 구조체 복사 규칙을 지켜야 합니다.
2. `Health` 노드를 C#으로 작성하고 `[Signal]`을 선언한 뒤, GDScript로 만든 HUD에서 `connect("Died", ...)`로 구독해 보세요. 이름 규칙(PascalCase)에서 막히는 지점을 기록하세요.
3. `WeaponData`를 `[GlobalClass]` 리소스로 만들고, `.tres` 파일 3개를 작성해 인스펙터에서 편집해 보세요.
4. (도전) godot-cpp 템플릿으로 `Counter` 확장을 빌드하고, GDScript와 C# 두 곳에서 같은 노드를 사용해 보세요. 이후 같은 카운터를 GDScript로 100만 번 호출했을 때의 시간을 측정해 보세요.

---

[◀ 이전: 15장 셰이더 언어 기초](ch15-셰이더언어기초.md) | [📖 목차](00-목차.md) | [다음: 17장 성능 최적화와 멀티플랫폼 내보내기 ▶](ch17-성능최적화와멀티플랫폼내보내기.md)
