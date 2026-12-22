# 12장. SOA(#soa)와 데이터 지향 설계

📖 [◀ 이전: 11장. 제네릭(parapoly)과 distinct 타입](ch11-제네릭과distinct타입.md) | [목차](00-목차.md) | [다음: 13장. defer, or_else와 or_return 에러 처리 ▶](ch13-defer와에러처리.md)

---

현대 CPU의 연산 속도는 엄청나게 빠르지만, 메인 메모리(RAM)에서 데이터를 가져오는 속도는 그에 비해 수십~수백 배 느립니다. 그래서 실제 프로그램의 성능은 "알고리즘의 시간 복잡도" 못지않게 **"데이터가 메모리에 어떤 모양으로 배치되어 있고, CPU 캐시를 얼마나 효율적으로 쓰는가"**에 의해 결정됩니다.

Odin은 데이터 지향 설계(Data-Oriented Design, DOD)를 언어의 핵심 가치로 삼으며, 다른 언어에서는 개발자가 직접 수십 줄씩 보일러플레이트를 작성해야 하는 **SoA(Structure of Arrays)** 변환을 단 하나의 키워드 **`#soa`**로 지원합니다.

---

## 12.1 캐시 라인과 AoS vs SoA

CPU는 메모리에서 1바이트나 4바이트만 필요해도 항상 **캐시 라인(보통 64바이트)** 단위로 덩어리째 읽어 옵니다. 예를 들어 다음과 같은 파티클 구조체가 있다고 해 봅시다.

```odin
Particle :: struct {
    x, y:        f32,     // 위치 (매 프레임 갱신 — Hot)
    vx, vy:      f32,     // 속도 (매 프레임 갱신 — Hot)
    life:        f32,     // 남은 수명 (Hot)
    color:       [4]u8,   // 렌더링 시에만 사용 (Cold)
    name:        string,  // 디버그용 (매우 Cold)
    texture_id:  u32,     // 렌더링 시에만 사용 (Cold)
}
```

이 구조체를 일반 배열(`[]Particle`)로 만들면 **AoS(Array of Structures)** 레이아웃이 됩니다.

- **AoS (`[]Particle`)**: `[x, y, vx, vy, life, color, name, tex] [x, y, vx, vy, life, color, name, tex] ...`
- **SoA (`#soa[]Particle`)**: `[x, x, x, ...] [y, y, y, ...] [vx, vx, vx, ...] [vy, vy, vy, ...] ...`

만약 매 프레임 모든 파티클의 위치를 갱신(`x += vx * dt`)한다고 생각해 봅시다.

- **AoS**에서는 `x`와 `vx`만 필요한데도 같은 캐시 라인에 끼어 있는 `color`, `name`, `texture_id`까지 매번 캐시에 끌려옵니다. 캐시 용량의 상당 부분이 지금 당장 쓰지 않는 데이터로 낭비됩니다.
- **SoA**에서는 `x` 배열 전체가 빈틈없이 연속되어 있고 `vx` 배열도 빈틈없이 연속되어 있습니다. 캐시 라인 하나에 `x` 값 16개가 꽉 차서 들어오므로 **캐시 적중률이 극대화**되고, 컴파일러가 SIMD 벡터 명령어로 자동 최적화하기도 훨씬 쉬워집니다.

![AoS vs #soa SoA 메모리 레이아웃](images/ch12-aos-vs-soa.svg)

---

## 12.2 `#soa` 기본 문법: 고정 배열, 슬라이스, 동적 배열

C++이나 Rust에서 SoA를 쓰려면 보통 구조체 필드를 일일이 별도 `std::vector`로 쪼개고, 원소를 추가/삭제할 때마다 모든 벡터의 길이를 수동으로 맞춰야 합니다. Odin에서는 기존 구조체 정의를 **전혀 건드리지 않고** 컨테이너 타입 앞에 `#soa`만 붙이면 됩니다.

```odin
package main

import "core:fmt"

Vec2 :: struct {
    x, y: f32,
}

Particle :: struct {
    pos:  Vec2,
    vel:  Vec2,
    life: f32,
    tag:  u32,
}

main :: proc() {
    // 1. 고정 크기 #soa 배열
    fixed: #soa[4]Particle
    fixed[0] = Particle{pos = {1, 2}, vel = {10, 0}, life = 1.0, tag = 7}
    fmt.println("fixed[0]:", fixed[0])

    // 2. 필드 전체에 배열처럼 바로 접근 가능!
    fixed[1].pos = {3, 4}
    fixed.life[1] = 2.5
    fmt.println("life 배열 직접 접근:", fixed.life[0], fixed.life[1])
    fmt.println("len(fixed):", len(fixed))

    // 3. #soa 슬라이스 (make / delete_soa)
    slice := make(#soa[]Particle, 3)
    defer delete_soa(slice)

    slice[0] = {pos = {0, 0}, vel = {1, 2}, life = 5.0}
    slice[1] = {pos = {5, 5}, vel = {-1, 0}, life = 3.0}
    fmt.println("slice len:", len(slice))
    fmt.println("slice.pos[1]:", slice.pos[1])
}
```

실행 결과:

```text
fixed[0]: Particle{pos = Vec2{x = 1, y = 2}, vel = Vec2{x = 10, y = 0}, life = 1, tag = 7}
life 배열 직접 접근: 1 2.5
len(fixed): 4
slice len: 3
slice.pos[1]: Vec2{x = 5, y = 5}
```

놀라운 점은 **두 가지 접근 방식이 모두 가능하다**는 것입니다.

- `particles[i].life` — 마치 일반 AoS 배열처럼 `i`번째 원소의 필드에 접근합니다.
- `particles.life[i]` — 내부의 `life` 배열 자체의 `i`번째 원소에 접근합니다.

심지어 `particles.life`를 일반 슬라이스나 다중 포인터처럼 다룰 수도 있기 때문에, 특정 필드 하나만 떼어내어 GPU 버퍼에 업로드하거나 SIMD 함수에 넘기기에도 매우 편리합니다.

### `#soa[dynamic]T` 동적 배열

개수가 계속 변하는 파티클이나 엔티티는 `#soa[dynamic]T`로 관리합니다.

```odin
package main

import "core:fmt"

Particle :: struct {
    x, y:   f32,
    vx, vy: f32,
    life:   f32,
}

main :: proc() {
    particles := make(#soa[dynamic]Particle)
    defer delete_soa(particles)

    append_soa(&particles, Particle{x = 0, y = 0, vx = 1, vy = 2, life = 1.0})
    append_soa(&particles, Particle{x = 10, y = 5, vx = -2, vy = 1, life = 0.0})
    append_soa(&particles, Particle{x = 20, y = 8, vx = 0, vy = -1, life = 2.5})

    dt: f32 = 0.5
    // 역순 순회 + unordered_remove_soa로 죽은 파티클을 O(1)에 제거
    for i := len(particles) - 1; i >= 0; i -= 1 {
        particles.life[i] -= dt
        if particles.life[i] <= 0 {
            unordered_remove_soa(&particles, i)
            continue
        }
        particles.x[i] += particles.vx[i] * dt
        particles.y[i] += particles.vy[i] * dt
    }

    fmt.println("생존 파티클 수:", len(particles))
    for p, i in particles {
        fmt.printf("[%d] pos=(%.1f, %.1f), life=%.1f\n", i, p.x, p.y, p.life)
    }
}
```

실행 결과:

```text
생존 파티클 수: 2
[0] pos=(0.5, 1.0), life=0.5
[1] pos=(20.0, 7.5), life=2.0
```

`append_soa`, `unordered_remove_soa`, `ordered_remove_soa`, `pop_soa`, `clear_soa`, `reserve_soa`, `resize_soa`, `delete_soa` 등 일반 동적 배열과 대응되는 전용 프로시저들이 모두 내장되어 있습니다. 내부적으로 각 필드 배열의 길이를 항상 동기화해 주므로 실수할 여지가 없습니다.

---

## 12.3 `soa_zip`과 `soa_unzip`

이미 따로 만들어 둔 여러 개의 일반 슬라이스(`xs: []f32`, `ys: []f32`, `zs: []f32`)가 있다면, 복사 없이 **즉석에서 `#soa` 뷰로 묶어** 다룰 수 있습니다. 이것이 `soa_zip`과 `soa_unzip`입니다.

```odin
package main

import "core:fmt"

main :: proc() {
    xs := []f32{1, 2, 3}
    ys := []f32{10, 20, 30}
    names := []string{"A", "B", "C"}

    // 별도의 메모리 할당 없이 세 슬라이스를 하나의 #soa 슬라이스 뷰로 결합
    zipped := soa_zip(x = xs, y = ys, name = names)
    for item in zipped {
        fmt.printf("%s: (%.0f, %.0f)\n", item.name, item.x, item.y)
    }

    // 다시 개별 슬라이스로 분해
    rx, ry, rname := soa_unzip(zipped)
    fmt.println("unzipped ys:", ry)
    _ = rx
    _ = rname
}
```

실행 결과:

```text
A: (1, 10)
B: (2, 20)
C: (3, 30)
unzipped ys: [10, 20, 30]
```

`soa_zip`은 실제 데이터를 복사하지 않고 포인터와 길이만 묶어 하나의 `#soa` 뷰를 만듭니다. 반대로 `soa_unzip`은 `#soa` 슬라이스나 동적 배열에서 각 필드의 일반 슬라이스를 그대로 꺼내 줍니다.

---

## 12.4 실전 비교: AoS vs SoA 성능 측정

직접 `core:time` 패키지로 대량의 파티클 위치 갱신 시간을 비교해 봅시다.

```odin
package main

import "core:fmt"
import "core:time"

Particle :: struct {
    x, y, z:     f32,
    vx, vy, vz:  f32,
    life:        f32,
    color:       [4]u8,
    padding:     [64]u8, // 렌더링/디버그용 Cold 데이터 가정
}

N     :: 500_000
STEPS :: 50

main :: proc() {
    dt: f32 = 1.0 / 60.0

    // AoS 벤치마크
    aos := make([]Particle, N)
    defer delete(aos)
    for &p in aos {
        p.vx = 1.0
        p.vy = 2.0
        p.vz = 3.0
    }

    t0 := time.now()
    for _ in 0..<STEPS {
        for &p in aos {
            p.x += p.vx * dt
            p.y += p.vy * dt
            p.z += p.vz * dt
        }
    }
    aos_dur := time.since(t0)

    // SoA 벤치마크
    soa := make(#soa[]Particle, N)
    defer delete_soa(soa)
    for i in 0..<N {
        soa.vx[i] = 1.0
        soa.vy[i] = 2.0
        soa.vz[i] = 3.0
    }

    t1 := time.now()
    for _ in 0..<STEPS {
        for i in 0..<N {
            soa.x[i] += soa.vx[i] * dt
            soa.y[i] += soa.vy[i] * dt
            soa.z[i] += soa.vz[i] * dt
        }
    }
    soa_dur := time.since(t1)

    fmt.println("AoS 소요 시간:", aos_dur)
    fmt.println("SoA 소요 시간:", soa_dur)
}
```

`-o:speed` 최적화 옵션으로 빌드해 실행하면, `padding` 같은 Cold 필드가 클수록 **SoA가 AoS보다 훨씬 빠른** 결과를 확인할 수 있습니다. SoA 루프는 오직 `x, y, z, vx, vy, vz`의 연속된 배열만 스트리밍하듯 읽어 들이기 때문입니다.

> **참고**: 벤치마크를 할 때는 반드시 `odin run file.odin -file -o:speed`처럼 최적화 옵션을 켜고 측정하세요. 디버그 빌드에서는 경계 검사와 최적화 미적용 때문에 실제 하드웨어 캐시 차이가 왜곡될 수 있습니다.

---

## 12.5 언제 `#soa`를 쓰고, 언제 AoS를 쓸까?

`#soa`가 만능은 아닙니다. 데이터 접근 패턴에 맞춰 선택하는 것이 진짜 데이터 지향 설계입니다.

| 상황 | 권장 레이아웃 | 이유 |
|---|---|---|
| 수천~수백만 개 원소의 **일부 필드**를 순차적으로 갱신 | `#soa` (SoA) | 캐시 효율 극대화, SIMD 친화적 |
| 원소 하나를 무작위로 골라 **거의 모든 필드**를 한 번에 읽고 수정 | 일반 `[]T` (AoS) | 한 원소가 같은 캐시 라인에 모여 있어 유리 |
| 원소 개수가 수십 개 이하 | 일반 `[]T` (AoS) | 전체가 L1 캐시에 들어가므로 단순함이 우선 |
| C 라이브러리에 `Particle*` 포인터로 넘겨야 함 | 일반 `[]T` (AoS) | 대부분의 C API가 AoS 레이아웃을 기대 |
| GPU 버퍼에 위치 배열만, 색상 배열만 따로 업로드 | `#soa` (SoA) | `soa_unzip`이나 `.pos`로 바로 업로드 가능 |

### `#soa` 사용 시 주의점

1. **원소 포인터(`&soa[i]`)를 취할 수 없습니다**: `#soa`에서 `i`번째 `Particle`은 메모리의 한 곳에 연속으로 존재하지 않고 여러 배열에 흩어져 있습니다. 따라서 `&soa[i]`는 컴파일 오류가 됩니다. 대신 인덱스(`i`)를 사용하거나 특정 필드의 포인터(`&soa.x[i]`)를 취하세요.
2. **메모리 해제는 반드시 `delete_soa`**: `#soa[]T`와 `#soa[dynamic]T`를 해제할 때는 `delete` 대신 `delete_soa`를 호출해야 합니다.
3. **항상 측정(Measure)하라**: 작은 구조체의 모든 필드를 매번 함께 쓴다면 AoS가 똑같이 빠르거나 오히려 간단합니다. `#soa`는 **성능 프로파일링과 접근 패턴 분석**을 바탕으로 적용할 때 가장 빛납니다.

---

## 요약

- CPU는 캐시 라인(보통 64바이트) 단위로 메모리를 읽으므로, 자주 함께 쓰는 Hot 데이터만 연속 배치하면 성능이 크게 향상됩니다.
- Odin의 **`#soa`** 디렉티브는 구조체 정의를 바꾸지 않고도 고정 배열(`#soa[N]T`), 슬라이스(`#soa[]T`), 동적 배열(`#soa[dynamic]T`)을 SoA 레이아웃으로 즉시 전환해 줍니다.
- `#soa` 컨테이너는 `arr[i].field`와 `arr.field[i]` 두 문법을 모두 지원합니다.
- 동적 `#soa` 배열은 `append_soa`, `unordered_remove_soa`, `delete_soa` 등 전용 프로시저로 관리합니다.
- `soa_zip` / `soa_unzip`으로 기존 슬라이스와 `#soa` 뷰 사이를 복사 없이 오갈 수 있습니다.
- 모든 곳에 `#soa`를 무조건 쓰기보다, 대량 순차 처리와 일부 필드 집중 갱신 패턴에 선택적으로 적용하세요.

---

## 연습문제

1. **학생 성적 처리**: `Student :: struct { id: u32, name: string, korean, english, math: f32 }`를 정의하고, `#soa[dynamic]Student`에 학생 데이터를 추가한 뒤 `math` 필드 배열만 순회하여 수학 평균을 구하는 코드를 작성하세요.
2. **`soa_zip` 연습**: 서로 길이가 같은 `names: []string`, `prices: []f32`, `stocks: []int` 세 슬라이스를 `soa_zip`으로 묶어 재고가 0보다 큰 상품 목록만 출력해 보세요.
3. **캐시 성능 실험**: 본문의 벤치마크 예제에서 `padding` 크기를 `0`, `64`, `256`바이트로 바꾸어 가며 `odin run bench.odin -file -o:speed`로 실행 시간을 측정하고 차이를 비교해 보세요.
4. **파티클 중력 시뮬레이션**: `#soa[dynamic]Particle`로 1,000개의 파티클을 생성하고, 중력 적용(`vy -= 9.8 * dt`), 위치 갱신(`x += vx * dt`, `y += vy * dt`), 수명 만료 제거(`unordered_remove_soa`)를 60프레임 동안 수행하는 시뮬레이터를 작성하세요.
5. **AoS vs SoA 설계 판단**: 다음 세 가지 상황에 각각 AoS와 `#soa` 중 어느 쪽이 적합할지 이유와 함께 정리해 보세요. (a) 10만 개의 2D 충돌체 위치 갱신, (b) 사용자 ID로 해시맵에서 한 명을 찾아 프로필 전체를 JSON으로 반환, (c) 16개의 메뉴 버튼 설정.

---

📖 [◀ 이전: 11장. 제네릭(parapoly)과 distinct 타입](ch11-제네릭과distinct타입.md) | [목차](00-목차.md) | [다음: 13장. defer, or_else와 or_return 에러 처리 ▶](ch13-defer와에러처리.md)
