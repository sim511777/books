# 부록

📖 [◀ 이전: 18장. 실전 프로젝트: 타입 안전한 주문 도메인 CLI 앱](ch18-실전프로젝트주문도메인CLI.md) | [목차](00-목차.md)

---

이 부록은 F# 코드를 작성하거나 읽을 때 옆에 두고 빠르게 찾아볼 수 있는 참고 자료 모음입니다. 핵심 문법 치트시트, `List`/`Seq`/`Array`/`Map`/`Set` 주요 함수 표, C# ↔ F# 비교, 자주 만나는 컴파일러 오류 해결법, 그리고 추천 학습 자료를 한곳에 정리했습니다.

---

## A. F# 문법 치트시트

### A.1 값, 가변 변수, 함수

```fsharp
// 불변 값 바인딩 (기본)
let name = "홍길동"
let age : int = 30

// 가변 변수 (꼭 필요한 경우에만)
let mutable count = 0
count <- count + 1

// 일반 함수 (커링됨)
let add x y = x + y

// 튜플 인자 함수 (.NET 상호운용 시 자주 사용)
let addTuple (x, y) = x + y

// 익명 함수(람다)
let double = fun x -> x * 2

// 재귀 함수 (rec 필수)
let rec factorial n =
    if n <= 1 then 1 else n * factorial (n - 1)
```

### A.2 핵심 타입 정의

```fsharp
// 타입 별칭
type UserId = int

// 튜플
let point = (10, 20)

// 레코드 (곱 타입)
type Person = { Name: string; Age: int }
let p1 = { Name = "민수"; Age = 25 }
let p2 = { p1 with Age = 26 } // 복사 후 수정

// 판별 공용체 (합 타입)
type Shape =
    | Circle of radius: float
    | Rectangle of width: float * height: float

// 단일 케이스 DU (원시 타입 감싸기)
type Email = Email of string

// 측정 단위
[<Measure>] type km
[<Measure>] type hr
let distance = 120.0<km>
let speed = distance / 2.0<hr> // float<km/hr>
```

### A.3 패턴 매칭과 주요 연산자

```fsharp
let describe shape =
    match shape with
    | Circle r when r > 10.0 -> "큰 원"
    | Circle _               -> "작은 원"
    | Rectangle(w, h) when w = h -> "정사각형"
    | Rectangle(w, h)        -> $"직사각형 {w}x{h}"

// 리스트 분해
match [1; 2; 3] with
| []          -> "비어 있음"
| [ x ]       -> $"원소 1개: {x}"
| head :: tail -> $"첫 원소 {head}, 나머지 {tail}"
```

| 연산자 | 이름 | 설명 / 예시 |
| --- | --- | --- |
| `\|>` | 정방향 파이프 | `x \|> f \|> g` ≡ `g (f x)` |
| `<\|` | 역방향 파이프 | `f <\| g x` ≡ `f (g x)` |
| `>>` | 정방향 함수 합성 | `(f >> g) x` ≡ `g (f x)` |
| `<<` | 역방향 함수 합성 | `(f << g) x` ≡ `f (g x)` |
| `::` | Cons (앞에 추가) | `1 :: [2; 3]` → `[1; 2; 3]` |
| `@` | 리스트 연결 | `[1; 2] @ [3; 4]` → `[1; 2; 3; 4]` |
| `<-` | 가변 값 대입 | `count <- count + 1` |
| `=` | 동등성 비교 | `x = y` (F#에서는 대입이 아님!) |
| `<>` | 비동등성 비교 | `x <> y` |

### A.4 컴퓨테이션 표현식 요약

```fsharp
// 지연 시퀀스
let evens = seq {
    for i in 1 .. 10 do
        if i % 2 = 0 then yield i
}

// F# Async
let fetchAsync () = async {
    do! Async.Sleep 100
    return "완료"
}

// .NET Task (C# 호환)
let fetchTask () = task {
    do! System.Threading.Tasks.Task.Delay 100
    return "완료"
}
```

---

## B. List / Seq / Array / Map / Set 주요 함수 표

F#의 컬렉션 모듈(`List`, `Seq`, `Array`)은 거의 동일한 함수 이름을 공유합니다.

| 범주 | 함수 | 설명 | 비고 |
| --- | --- | --- | --- |
| 변환 | `map f xs` | 각 원소에 `f` 적용 | 1:1 변환 |
| 변환 | `mapi f xs` | 인덱스와 원소에 `f i x` 적용 | 0부터 시작 |
| 변환 | `collect f xs` | 각 원소를 컬렉션으로 변환 후 평탄화 | C#의 `SelectMany` |
| 변환 | `choose f xs` | `f`가 `Some v`를 돌려준 값만 수집 | `map` + `filter` |
| 필터 | `filter pred xs` | 조건을 만족하는 원소만 선택 | C#의 `Where` |
| 필터 | `distinct xs` | 중복 제거 | `equality` 제약 |
| 필터 | `take n xs` / `skip n xs` | 앞에서 `n`개 취함 / 건너뜀 | `truncate`는 예외 없음 |
| 집계 | `fold f state xs` | 왼쪽에서 오른쪽으로 누적 | C#의 `Aggregate` |
| 집계 | `reduce f xs` | 초기값 없이 누적 | 빈 컬렉션 시 예외 |
| 집계 | `sum` / `sumBy f` | 합계 계산 | 수치 타입 |
| 집계 | `groupBy f xs` | 키 기준 그룹화 | `(key * seq) list` |
| 검색 | `find pred xs` | 조건 만족 첫 원소 | 없으면 예외 |
| 검색 | `tryFind pred xs` | 조건 만족 첫 원소(`Option`) | 안전함 (권장) |
| 검색 | `head` / `tryHead` | 첫 원소 / `Option` 반환 | `tryHead` 권장 |
| 검색 | `exists pred xs` | 하나라도 만족하면 `true` | C#의 `Any` |
| 검색 | `forall pred xs` | 모두 만족하면 `true` | C#의 `All` |
| 정렬 | `sort` / `sortBy f` | 오름차순 정렬 | `sortDescending` 있음 |
| 결합 | `zip xs ys` | 두 컬렉션을 튜플 쌍으로 묶음 | 길이가 같아야 함 |
| 변환 | `toList`, `toArray`, `toSeq` | 다른 컬렉션 타입으로 변환 | 모듈 공통 |

### Map / Set 자주 쓰는 함수

| 컬렉션 | 주요 함수 |
| --- | --- |
| `Map` | `Map.empty`, `Map.ofList`, `Map.add k v m`, `Map.remove k m`, `Map.tryFind k m`, `Map.containsKey k m`, `Map.change k f m`, `Map.filter pred m`, `Map.map f m` |
| `Set` | `Set.empty`, `Set.ofList`, `Set.add x s`, `Set.remove x s`, `Set.contains x s`, `Set.union s1 s2`, `Set.intersect s1 s2`, `Set.difference s1 s2` |

> **참고**: 컬렉션에서 원소를 꺼낼 때는 예외를 던지는 `head`, `find`, `item` 대신 항상 `Option`을 돌려주는 `tryHead`, `tryFind`, `tryItem`을 우선 사용하세요.

---

## C. C# ↔ F# 핵심 문법·개념 비교

| 개념 | C# | F# |
| --- | --- | --- |
| 불변 변수 | `const` / `readonly` | `let` (기본이 불변) |
| 가변 변수 | `var x = 0; x = 1;` | `let mutable x = 0` / `x <- 1` |
| 동등성 비교 | `==` / `!=` | `=` / `<>` |
| 값 없음 표현 | `T?` (nullable) | `Option<'T>` (`Some v` / `None`) |
| 실패 가능 결과 | 예외(`throw`) 또는 커스텀 타입 | `Result<'T, 'E>` (`Ok v` / `Error e`) |
| 데이터 모델 | `record class` | `type Person = { Name: string }` |
| 합 타입(DU) | 제한적 (상속 계층/레코드 조합) | 내장 판별 공용체(`type A = X \| Y`) |
| 패턴 매칭 | `switch` 식 | `match ... with` (철저함 검사) |
| 파이프라인 | LINQ 메서드 체이닝 | 파이프 연산자(`\|>`) |
| 기본 컬렉션 | `List<T>` (가변) | `list` (불변 연결 리스트), `seq`, `array` |
| 문자열 보간 | `$"Hello {name}"` | `$"Hello {name}"` |
| 비동기 | `async` / `await` (`Task<T>`) | `async { let! ... }` / `task { let! ... }` |
| 인터페이스 구현 | `class A : IFoo` | `{ new IFoo with ... }` 또는 클래스 |
| 파일 컴파일 순서 | 무관 (전체 프로젝트 스캔) | `.fsproj`에 나열된 위→아래 순서 필수 |

### 짧은 코드 1:1 비교

C# (LINQ):

```csharp
var total = orders
    .Where(o => o.IsPaid)
    .Select(o => o.Amount)
    .Sum();
```

F# (파이프라인):

```fsharp
let total =
    orders
    |> List.filter (fun o -> o.IsPaid)
    |> List.sumBy (fun o -> o.Amount)
```

---

## D. 자주 만나는 컴파일러 오류 메시지 빠른 해결

| 오류 코드 | 대표 메시지 의미 | 자주 생기는 원인과 해결 |
| --- | --- | --- |
| `FS0001` | 타입 불일치 (Type mismatch) | `int` 자리에 `float`나 `string`을 넘김, 또는 `if`의 두 분기 반환 타입이 다름 |
| `FS0010` | 예기치 않은 토큰 / 들여쓰기 오류 | 스페이스/탭 혼용 또는 들여쓰기가 정렬되지 않음. 공백 4칸으로 통일 |
| `FS0020` | 표현식의 결과가 무시됨 | 반환값이 `unit`이 아닌데 버림. 의도적이면 `\|> ignore` 추가 |
| `FS0025` | 불완전한 패턴 매칭 | DU 케이스나 조건 중 처리하지 않은 경우가 있음. 누락된 케이스 추가 |
| `FS0039` | 값/타입/모듈이 정의되지 않음 | `open` 누락, 오타, 또는 `.fsproj`에서 참조 파일이 더 아래에 위치 |
| `FS0072` | 객체 타입이 확정되지 않음 | 점(`.Length` 등) 접근 시 타입 추론 부족. 매개변수에 타입 주석 추가 |

---

## E. 추천 참고 자료 및 학습 로드맵

### 공식 문서와 커뮤니티

- **Microsoft Learn F# 문서**: [https://learn.microsoft.com/ko-kr/dotnet/fsharp/](https://learn.microsoft.com/ko-kr/dotnet/fsharp/)
- **F# Software Foundation**: [https://fsharp.org/](https://fsharp.org/)
- **F# for Fun and Profit (Scott Wlaschin)**: 도메인 모델링, Railway Oriented Programming, 함수형 사고를 배우기에 가장 뛰어난 무료 자료 — [https://fsharpforfunandprofit.com/](https://fsharpforfunandprofit.com/)

### 추천 도서

- Scott Wlaschin, *Domain Modeling Made Functional* (타입으로 안전한 도메인 모델을 설계하는 필독서)
- Isaac Abraham, *Get Programming with F#* / *F# in Action* (실무 중심의 입문~중급서)
- Don Syme 외, *Expert F# 4.0* (언어 설계자가 직접 쓴 깊이 있는 레퍼런스)

### 학습 이후 추천 다음 단계

1. **웹 백엔드**: `Giraffe` 또는 `Falco`로 18장의 주문 도메인을 REST API로 감싸 보세요.
2. **풀스택 웹**: `Fable` + `Elmish` + `Feliz`로 브라우저 UI까지 F#으로 작성하는 SAFE Stack을 경험해 보세요.
3. **데이터/알고리즘**: FSI(`dotnet fsi`)에서 `FSharp.Data` 타입 프로바이더로 CSV/JSON/HTML 데이터를 탐색해 보세요.
4. **오픈소스 읽기**: `Fantomas`, `Expecto`, `Giraffe` 같은 유명 F# 저장소의 코드를 읽으며 관용적인 스타일을 익혀 보세요.

---

## 요약

- F#은 불변성(`let`), 커링, 레코드, 판별 공용체(DU), 철저한 패턴 매칭, 파이프라인(`|>`)을 통해 간결하고 안전한 코드를 작성하도록 돕습니다.
- 컬렉션 함수는 `List`/`Seq`/`Array` 간 이름이 거의 동일하며, 예외가 발생할 수 있는 `head`/`find` 대신 `tryHead`/`tryFind`를 우선 사용합니다.
- C# 개발자라면 `==`와 `=`, 가변/불변 기본값, 파일 컴파일 순서의 차이만 먼저 익혀도 매우 빠르게 적응할 수 있습니다.
- `FS0001`, `FS0010`, `FS0020`, `FS0025`, `FS0039` 같은 핵심 오류 코드의 의미를 알면 디버깅 속도가 크게 빨라집니다.

---

## 연습문제

1. **함수 선택**: 정수 리스트에서 짝수만 골라 제곱한 뒤 합계를 구할 때, `List.filter`, `List.map`, `List.sum`을 쓰는 버전과 `List.choose`, `List.sum`을 쓰는 버전을 각각 작성해 보세요.
2. **안전한 검색**: `[10; 20; 30]`에서 25보다 큰 첫 원소를 찾을 때 `List.find` 대신 `List.tryFind`를 사용해 `Option` 결과를 패턴 매칭으로 출력해 보세요.
3. **C# → F# 변환**: C#의 `items.Where(x => x.Length >= 3).Select(x => x.ToUpper()).OrderBy(x => x).ToList()` 코드를 F# 파이프라인으로 바꿔 보세요.
4. **오류 해결**: `let test x = if x > 0 then x else "음수"`에서 발생하는 컴파일러 오류 코드를 예상하고, 판별 공용체 또는 `Result`를 사용해 타입 안전하게 수정해 보세요.
5. **나만의 다음 프로젝트**: 부록 E의 추천 다음 단계 중 하나(웹 API, 풀스택, 데이터 탐색)를 골라 주말 동안 만들어 볼 작은 프로젝트 주제와 사용할 라이브러리 2가지를 적어 보세요.

---

📖 [◀ 이전: 18장. 실전 프로젝트: 타입 안전한 주문 도메인 CLI 앱](ch18-실전프로젝트주문도메인CLI.md) | [목차](00-목차.md)
