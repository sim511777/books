# 17장. 그래픽스 맛보기: raylib(vendor:raylib) 연동

📖 [◀ 이전: 16장. C 상호운용(foreign)과 vendor 라이브러리](ch16-C상호운용과vendor.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 데이터 지향 파티클 시뮬레이터 ▶](ch18-실전프로젝트파티클시뮬레이터.md)

---

앞 장에서 Odin이 `foreign`과 `vendor:` 컬렉션을 통해 C 생태계와 얼마나 매끄럽게 연결되는지 알아보았습니다. 이번 장에서는 그 대표적인 활용 사례인 **`vendor:raylib`**을 사용해 화면에 창을 띄우고, 도형을 그리고, 키보드·마우스 입력을 처리하는 실시간 그래픽스 프로그램을 만들어 봅니다.

Odin과 raylib의 조합은 특히 학습자와 인디 게임 개발자에게 인기가 많습니다. 별도의 CMake 설정이나 외부 라이브러리 다운로드 없이 `import rl "vendor:raylib"` 한 줄로 바로 컴파일되고, Odin의 고정 배열 연산(`Vector2`)·`defer`·`context.temp_allocator`와 완벽하게 어울리기 때문입니다.

이번 장에서는 다음 내용을 익힙니다.

- `vendor:raylib`으로 첫 번째 그래픽스 창 열기
- 게임 루프 구조와 `GetFrameTime()`을 활용한 델타 타임(dt) 이동
- 도형·텍스트·색상 그리기와 `fmt.ctprintf` 활용
- 키보드·마우스 입력 처리와 미니 인터랙티브 데모 구현
- 텍스처·사운드 리소스 관리의 기본 원칙

---

## 17.1 첫 번째 raylib 창 열기

새 디렉터리(예: `raylib_hello`)를 만들고 `main.odin` 파일을 작성해 보겠습니다.

```odin
package main

import rl "vendor:raylib"

main :: proc() {
    rl.InitWindow(800, 450, "Odin + raylib 첫 화면")
    defer rl.CloseWindow()

    rl.SetTargetFPS(60)

    for !rl.WindowShouldClose() {
        rl.BeginDrawing()
        rl.ClearBackground(rl.RAYWHITE)

        rl.DrawText(
            "Hello, Odin + raylib!",
            220, 200, 32,
            rl.DARKBLUE,
        )

        rl.EndDrawing()
    }
}
```

터미널에서 해당 폴더로 이동해 다음 명령으로 실행합니다.

```bash
odin run .
```

800×450 크기의 창이 열리고 흰 배경 위에 진한 파란색 문구가 나타나며, 창 닫기 버튼이나 `ESC` 키를 누르면 깔끔하게 종료됩니다.

여기서 눈여겨볼 Odin다운 관용구가 있습니다.

- `import rl "vendor:raylib"`: 관례적으로 `rl` 별칭을 사용합니다. `vendor:raylib`의 바인딩에는 이미 `@(link_prefix=...)` 등이 정리되어 있어 C의 `InitWindow`를 `rl.InitWindow`처럼 호출합니다.
- `defer rl.CloseWindow()`: 초기화 직후에 해제 코드를 `defer`로 등록해 두면, 이후 어떤 경로로 `main`을 빠져나가더라도 그래픽스 컨텍스트가 안전하게 정리됩니다.
- 문자열 리터럴 `"Hello, Odin + raylib!"`: untyped 문자열 리터럴은 `cstring` 매개변수에 그대로 전달됩니다.

> **참고**: Windows에서 콘솔 창을 숨기고 GUI 창만 띄우고 싶다면 `odin build . -subsystem:windows` 옵션을 사용할 수 있습니다. 개발 중에는 `fmt.println` 로그를 보기 위해 기본 콘솔 모드를 유지하는 것이 편리합니다.

---

## 17.2 좌표계, 색상, 기본 도형 그리기

raylib의 2D 좌표계는 **왼쪽 위 모서리가 `(0, 0)`**이며, 오른쪽으로 갈수록 `x`가 커지고 아래쪽으로 갈수록 `y`가 커집니다.

| 항목 | 함수 / 타입 예시 | 설명 |
| --- | --- | --- |
| 색상 | `rl.Color{r, g, b, a}` (`u8` 4개) | `rl.RED`, `rl.SKYBLUE`, `rl.DARKGRAY` 등 사전 정의 상수 제공 |
| 벡터 | `rl.Vector2{x, y}` (`[2]f32`) | Odin 고정 길이 배열이므로 `a + b`, `v * 2` 연산 가능! |
| 사각형 | `rl.Rectangle{x, y, width, height}` | 위치와 크기(`f32`)를 한 번에 표현 |
| 원 | `rl.DrawCircleV(center, radius, color)` | `Vector2` 중심 좌표와 반지름으로 원 그리기 |
| 선 | `rl.DrawLineEx(start, end, thick, color)` | 두께가 있는 선분 그리기 |
| 사각형 | `rl.DrawRectangleRec(rec, color)` | `Rectangle` 채우기 |
| 윤곽선 | `rl.DrawRectangleLinesEx(rec, thick, color)` | 테두리만 그리기 |
| 텍스트 | `rl.DrawText(text, x, y, size, color)` | 기본 비트맵 폰트로 문자열 출력 |

Odin에서 `rl.Vector2`는 `distinct [2]f32`가 아니라 일반 `[2]f32` 별칭으로 정의되어 있기 때문에, 별도의 `Vector2Add()`나 `Vector2Scale()` 헬퍼 함수를 부르지 않고도 자연스럽게 산술 연산을 할 수 있습니다.

```odin
pos := rl.Vector2{100, 200}
vel := rl.Vector2{120, -80}
dt  := rl.GetFrameTime()

pos += vel * dt // 깔끔한 배열 프로그래밍!
```

이것이 C나 일부 다른 언어에서 raylib을 쓸 때보다 Odin 코드가 훨씬 간결해지는 이유입니다.

---

## 17.3 동적 텍스트 출력과 `context.temp_allocator`

게임 화면에 FPS, 점수, 좌표처럼 매 프레임 바뀌는 값을 그리려면 `cstring`으로 포맷팅해야 합니다. 이때 매 프레임 힙 할당(`strings.clone_to_cstring` + `delete`)을 반복하면 불필요한 오버헤드가 생깁니다.

Odin에서는 **`fmt.ctprintf`**(C string Temporary printf)와 프레임 끝의 **`free_all(context.temp_allocator)`** 조합을 사용합니다.

```odin
// 프레임 루프 내부
score := 1250
rl.DrawText(
    fmt.ctprintf("Score: %d | FPS: %d", score, rl.GetFPS()),
    16, 16, 20,
    rl.DARKGRAY,
)

// 루프 맨 끝에서 이번 프레임에 쓴 임시 메모리를 한 번에 비웁니다.
free_all(context.temp_allocator)
```

`free_all(context.temp_allocator)`는 힙 해제를 일일이 호출하는 대신 내부 오프셋만 `0`으로 되돌리는 매우 빠른 연산입니다. 실시간 루프(게임, 시뮬레이션, GUI)에서는 프레임 마지막 줄에 이 한 줄을 습관처럼 넣어 두세요.

---

## 17.4 입력 처리와 델타 타임(dt)

raylib은 키보드와 마우스 입력 상태를 프레임 단위로 쉽게 조회할 수 있는 함수를 제공합니다.

| 입력 종류 | 함수 | 동작 |
| --- | --- | --- |
| 키 누르고 있음 | `rl.IsKeyDown(.W)` | 키가 눌려 있는 동안 매 프레임 `true` |
| 키 방금 누름 | `rl.IsKeyPressed(.SPACE)` | 키가 눌린 첫 프레임에만 `true` |
| 마우스 위치 | `rl.GetMousePosition()` | 현재 커서 좌표를 `rl.Vector2`로 반환 |
| 마우스 버튼 유지 | `rl.IsMouseButtonDown(.LEFT)` | 버튼이 눌려 있는 동안 `true` |
| 마우스 버튼 클릭 | `rl.IsMouseButtonPressed(.RIGHT)` | 버튼이 눌린 첫 프레임에만 `true` |
| 마우스 휠 | `rl.GetMouseWheelMove()` | 휠 회전량(`f32`) 반환 |

Odin에서는 raylib의 C `enum`을 `.SPACE`, `.LEFT`, `.W`처럼 축약형(implicit selector)으로 쓸 수 있어 코드가 매우 읽기 쉽습니다.

### 프레임 독립적인 이동 (Delta Time)

속도를 `pos.x += 5`처럼 픽셀/프레임 단위로 적으면 144Hz 모니터에서는 60Hz 모니터보다 2.4배 빠르게 움직입니다. 항상 `dt := rl.GetFrameTime()`(지난 프레임이 걸린 초 단위 시간)을 곱해서 `픽셀/초` 단위로 움직여야 합니다.

---

## 17.5 미니 실습: 키보드·마우스로 조종하는 공

배운 내용을 모두 조합해, WASD/방향키로 공을 움직이고 마우스 클릭 위치로 즉시 점프하며 `R` 키로 속도를 초기화하는 미니 데모를 작성해 보겠습니다.

```odin
package main

import "core:fmt"
import "core:math/linalg"
import rl "vendor:raylib"

SCREEN_W :: 960
SCREEN_H :: 540
BALL_RADIUS :: f32(22)

main :: proc() {
    rl.InitWindow(SCREEN_W, SCREEN_H, "Odin raylib - 인터랙티브 볼")
    defer rl.CloseWindow()

    rl.SetTargetFPS(60)

    pos := rl.Vector2{SCREEN_W * 0.5, SCREEN_H * 0.5}
    vel := rl.Vector2{240, 180}
    speed: f32 = 420
    ball_color := rl.Color{46, 134, 222, 255}

    for !rl.WindowShouldClose() {
        dt := rl.GetFrameTime()

        // 1. 입력 처리 (키보드 가속)
        input := rl.Vector2{0, 0}
        if rl.IsKeyDown(.D) || rl.IsKeyDown(.RIGHT) { input.x += 1 }
        if rl.IsKeyDown(.A) || rl.IsKeyDown(.LEFT)  { input.x -= 1 }
        if rl.IsKeyDown(.S) || rl.IsKeyDown(.DOWN)  { input.y += 1 }
        if rl.IsKeyDown(.W) || rl.IsKeyDown(.UP)    { input.y -= 1 }

        if linalg.length(input) > 0 {
            dir := linalg.normalize(input)
            vel += dir * speed * dt
        }

        // 마우스 왼쪽 클릭 시 해당 위치로 순간 이동
        if rl.IsMouseButtonPressed(.LEFT) {
            pos = rl.GetMousePosition()
        }

        // R 키로 위치와 속도 초기화
        if rl.IsKeyPressed(.R) {
            pos = rl.Vector2{SCREEN_W * 0.5, SCREEN_H * 0.5}
            vel = rl.Vector2{240, 180}
        }

        // 2. 물리 업데이트 (간단한 공기 저항 + 벽 반사)
        vel *= 1.0 - min(0.8 * dt, 1.0)
        pos += vel * dt

        if pos.x - BALL_RADIUS < 0 {
            pos.x = BALL_RADIUS
            vel.x = abs(vel.x) * 0.9
        } else if pos.x + BALL_RADIUS > SCREEN_W {
            pos.x = SCREEN_W - BALL_RADIUS
            vel.x = -abs(vel.x) * 0.9
        }

        if pos.y - BALL_RADIUS < 0 {
            pos.y = BALL_RADIUS
            vel.y = abs(vel.y) * 0.9
        } else if pos.y + BALL_RADIUS > SCREEN_H {
            pos.y = SCREEN_H - BALL_RADIUS
            vel.y = -abs(vel.y) * 0.9
        }

        // 3. 그리기
        rl.BeginDrawing()
        rl.ClearBackground(rl.Color{24, 28, 36, 255})

        // 속도 벡터 방향선 표시
        rl.DrawLineEx(pos, pos + vel * 0.15, 3, rl.Color{255, 195, 0, 180})
        // 공 그리기
        rl.DrawCircleV(pos, BALL_RADIUS, ball_color)
        rl.DrawCircleLines(i32(pos.x), i32(pos.y), BALL_RADIUS, rl.WHITE)

        // HUD 정보
        rl.DrawText("WASD / Arrows: Move | Click: Teleport | R: Reset", 16, 16, 20, rl.LIGHTGRAY)
        rl.DrawText(
            fmt.ctprintf("Pos: (%.0f, %.0f) | Vel: (%.0f, %.0f) | FPS: %d", pos.x, pos.y, vel.x, vel.y, rl.GetFPS()),
            16, 44, 18,
            rl.SKYBLUE,
        )

        rl.EndDrawing()

        // 4. 프레임 임시 메모리 정리
        free_all(context.temp_allocator)
    }
}
```

이 예제에서는 `core:math/linalg`의 `length`와 `normalize`를 `rl.Vector2`에 그대로 넘겼습니다. 대각선 입력 시(`W`+`D`) 속도가 √2배 빨라지는 문제를 정규화로 깔끔하게 해결했습니다.

---

## 17.6 텍스처와 사운드 다루기

실제 게임에서는 도형 외에 이미지(텍스처)와 효과음(사운드)을 불러옵니다. raylib에서는 리소스 초기화·해제 순서만 잘 지키면 매우 간단합니다.

```odin
// 텍스처 예시 (InitWindow 호출 이후에 실행!)
tex := rl.LoadTexture("player.png")
defer rl.UnloadTexture(tex)

// 게임 루프 내부에서 그리기
rl.DrawTextureV(tex, pos, rl.WHITE)

// 사운드 예시
rl.InitAudioDevice()
defer rl.CloseAudioDevice()

fx := rl.LoadSound("bounce.wav")
defer rl.UnloadSound(fx)

if bounced {
    rl.PlaySound(fx)
}
```

핵심 규칙 두 가지만 기억하세요.

1. `LoadTexture`, `LoadFont`, `LoadShader`처럼 GPU 리소스를 만드는 함수는 반드시 `InitWindow` **이후**, `CloseWindow` **이전**에 호출·해제해야 합니다. `defer`는 LIFO(후입선출) 순서로 실행되므로 `defer rl.CloseWindow()` 다음에 `defer rl.UnloadTexture(tex)`를 적으면 정확한 순서로 정리됩니다.
2. `LoadSound` 등 오디오 리소스 역시 `InitAudioDevice` 이후, `CloseAudioDevice` 이전에 로드·해제합니다.

---

## 17.7 자주 겪는 실수

- **프레임마다 `free_all(context.temp_allocator)` 누락**: `fmt.ctprintf`를 매 프레임 호출하면서 임시 할당자를 비우지 않으면 메모리가 계속 증가합니다.
- **정수/실수 타입 변환 실수**: raylib의 `DrawCircle`, `DrawText`는 `i32`(`c.int`) 좌표를, `DrawCircleV`, `DrawRectangleRec`는 `f32` 좌표를 받습니다. `i32(pos.x)`처럼 명시적으로 캐스팅하거나 `V` 접미사가 붙은 벡터 버전을 쓰세요.
- **창 닫기 전 리소스 미해제**: `defer`를 선언 순서에 맞게 배치하면 GPU/오디오 컨텍스트 종료 전에 리소스가 깔끔하게 해제됩니다.

---

## 요약

- `vendor:raylib`은 별도의 빌드 설정 없이 `import rl "vendor:raylib"`만으로 2D/3D 그래픽스 프로그램을 작성할 수 있게 해 줍니다.
- 모든 raylib 프로그램은 `InitWindow` → `for !WindowShouldClose()` 루프(`BeginDrawing` / `EndDrawing`) → `CloseWindow` 흐름을 따릅니다.
- `rl.Vector2`는 `[2]f32`이므로 Odin의 배열 연산과 `core:math/linalg` 함수를 자연스럽게 활용할 수 있습니다.
- 매 프레임 바뀌는 문자열은 `fmt.ctprintf`로 만들고, 루프 끝에서 `free_all(context.temp_allocator)`로 일괄 정리합니다.
- 이동과 물리 계산에는 항상 `rl.GetFrameTime()`(델타 타임)을 곱해 모니터 주사율과 무관한 일관된 속도를 유지합니다.

---

## 연습문제

1. 위 인터랙티브 볼 예제에서 공이 벽에 부딪힐 때마다 공의 색상이 랜덤하게 바뀌도록 수정해 보세요. (`core:math/rand` 패키지를 활용하세요.)
2. 마우스 휠(`rl.GetMouseWheelMove()`)로 공의 반지름을 `10`부터 `60` 사이에서 조절할 수 있게 만들어 보세요.
3. 화면에 고정된 장애물 사각형(`rl.Rectangle`)을 하나 추가하고, `rl.CheckCollisionCircleRec(pos, BALL_RADIUS, rect)`로 공과 장애물이 충돌했을 때 화면 상단에 `"COLLISION!"` 문구를 표시해 보세요.
4. `defer`의 실행 순서(LIFO)가 `InitWindow` / `LoadTexture` / `UnloadTexture` / `CloseWindow` 조합에서 왜 중요한지 설명해 보세요.
5. `free_all(context.temp_allocator)`를 주석 처리했을 때 어떤 문제가 생길지 생각해보고, `context.temp_allocator`를 대신할 수 있는 raylib의 C 함수(`rl.TextFormat`)와 장단점을 비교해 보세요.

---

📖 [◀ 이전: 16장. C 상호운용(foreign)과 vendor 라이브러리](ch16-C상호운용과vendor.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 데이터 지향 파티클 시뮬레이터 ▶](ch18-실전프로젝트파티클시뮬레이터.md)
