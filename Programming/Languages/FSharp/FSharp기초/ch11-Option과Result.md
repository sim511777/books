# 11장. Option과 Result로 null·예외 없는 코드 쓰기

📖 [◀ 이전: 10장. 패턴 매칭과 액티브 패턴](ch10-패턴매칭과액티브패턴.md) | [목차](00-목차.md) | [다음: 12장. 측정 단위(Units of Measure)와 제네릭 ▶](ch12-측정단위와제네릭.md)

---

프로그래밍 역사에서 가장 비싼 실수로 흔히 `null` 참조가 꼽힙니다. 값이 없을 수도 있는데도 타입 시스템은 값이 항상 있다고 거짓말을 하기 때문에, 런타임에 `NullReferenceException`이라는 폭탄이 터집니다. 또한 예상 가능한 비즈니스 실패(잘못된 이메일 형식, 재고 부족, 중복 가입 등)를 **예외(Exception)**로 처리하면, 함수 시그니처만 보고는 그 함수가 어떤 이유로 실패할 수 있는지 알기 어렵습니다.

F#은 9장에서 배운 판별 공용체(DU)를 활용해 이 두 가지 문제를 타입 시스템 안으로 끌어옵니다. 바로 **`Option<'T>`**와 **`Result<'T, 'TError>`**입니다.

---

## 11.1 F#에서 null의 위치와 `Option<'T>`

순수한 F# 타입(레코드, 판별 공용체, 리스트 등)은 기본적으로 `null` 값을 허용하지 않습니다. 대신 "값이 있을 수도 있고 없을 수도 있다"는 사실을 표준 라이브러리의 `Option<'T>` 타입으로 명시합니다.

```fsharp
// F# 표준 라이브러리에 이미 정의된 형태
type Option<'T> =
    | None
    | Some of value: 'T
```

함수 반환 타입이 `string`이면 항상 유효한 문자열을 돌려준다는 약속이며, `string option`이면 값이 없을 수도(`None`) 있으므로 호출하는 쪽에서 반드시 처리해야 한다는 약속입니다.

```fsharp
let findUserName userId =
    match userId with
    | 1 -> Some "김철수"
    | 2 -> Some "이영희"
    | _ -> None

match findUserName 1 with
| Some name -> printfn "사용자: %s" name
| None -> printfn "사용자를 찾을 수 없습니다."
```

실행 결과:

```text
사용자: 김철수
```

### .NET의 `null`을 경계에서 `Option`으로 변환하기

C#이나 .NET 표준 라이브러리는 여전히 `null`이나 `Nullable<T>`를 반환할 수 있습니다. F#에서는 상호운용 경계에서 곧바로 `Option`으로 변환해 내부 코드로 `null`이 새어 들어오지 않게 막습니다.

```fsharp
open System

let envVar = Environment.GetEnvironmentVariable("MY_APP_MODE") |> Option.ofObj
let parsedNullable = Nullable<int>(42) |> Option.ofNullable
let backToObj: string = envVar |> Option.toObj

printfn "환경 변수: %A" envVar
printfn "Nullable 변환: %A" parsedNullable
```

실행 결과:

```text
환경 변수: None
Nullable 변환: Some 42
```

> **참고**: F# 9(.NET 9)부터는 참조 타입에 명시적으로 `string | null`을 표기하는 **Nullability 어노테이션** 기능이 도입되어 C#의 Nullable Reference Types와 더욱 안전하게 상호운용할 수 있습니다. 그렇더라도 순수 F# 도메인 로직에서는 여전히 `Option<'T>`가 가장 관용적인 선택입니다.

---

## 11.2 `Option` 모듈 핵심 함수

매번 `match opt with Some x -> ... | None -> None`을 반복해 쓰다 보면 코드가 금방 장황해집니다. `Option` 모듈의 고차 함수들을 사용하면 훨씬 간결하고 선언적으로 값을 변환하고 연결할 수 있습니다.

| 함수 | 시그니처 요약 | 설명 |
| --- | --- | --- |
| `Option.map` | `('a -> 'b) -> 'a option -> 'b option` | `Some` 안의 값만 변환하고, `None`은 그대로 유지 |
| `Option.bind` | `('a -> 'b option) -> 'a option -> 'b option` | 반환값이 또 `option`인 함수를 평탄하게 연결 |
| `Option.filter` | `('a -> bool) -> 'a option -> 'a option` | 조건을 만족하지 못하면 `None`으로 바꿈 |
| `Option.defaultValue` | `'a -> 'a option -> 'a` | `None`일 때 기본값 반환 |
| `Option.defaultWith` | `(unit -> 'a) -> 'a option -> 'a` | `None`일 때 지연 계산된 기본값 반환 |
| `Option.orElse` | `'a option -> 'a option -> 'a option` | `None`이면 대체 `option`을 사용 |
| `Option.iter` | `('a -> unit) -> 'a option -> unit` | `Some`일 때만 부수 효과(출력 등) 실행 |

예제로 파이프라인을 구성해 보겠습니다.

```fsharp
open System

let tryParseInt (s: string) =
    match Int32.TryParse(s) with
    | true, n -> Some n
    | false, _ -> None

let divide100By n =
    if n = 0 then None else Some (100 / n)

let compute input =
    input
    |> Option.ofObj
    |> Option.map (fun s -> s.Trim())
    |> Option.filter (fun s -> s.Length > 0)
    |> Option.bind tryParseInt
    |> Option.bind divide100By
    |> Option.map (sprintf "결과: %d")
    |> Option.defaultValue "계산할 수 없는 입력입니다."

[ " 4 "; "0"; "abc"; ""; null ]
|> List.iter (fun x -> printfn "%A -> %s" x (compute x))
```

실행 결과:

```text
" 4 " -> 결과: 25
"0" -> 계산할 수 없는 입력입니다.
"abc" -> 계산할 수 없는 입력입니다.
"" -> 계산할 수 없는 입력입니다.
null -> 계산할 수 없는 입력입니다.
```

어느 단계에서든 `None`이 발생하면 이후 단계의 변환 함수는 아예 실행되지 않고 마지막의 `defaultValue`까지 안전하게 흘러갑니다.

---

## 11.3 `Result<'T, 'TError>`로 실패 이유까지 표현하기

`Option`은 값이 **없다(`None`)**는 사실만 표현할 뿐, **왜** 실패했는지는 알려 주지 못합니다. 회원가입이나 주문 처리처럼 사용자에게 명확한 오류 메시지를 돌려주거나 오류 종류별로 다른 대응을 해야 할 때는 **`Result<'T, 'TError>`**를 사용합니다.

```fsharp
// F# 표준 라이브러리에 이미 정의된 형태
type Result<'T, 'TError> =
    | Ok of ResultValue: 'T
    | Error of ErrorValue: 'TError
```

성공 값은 `Ok`에, 실패 정보(문자열 또는 도메인 오류 DU)는 `Error`에 담아 반환합니다.

```fsharp
type SignupError =
    | EmptyEmail
    | InvalidEmailFormat
    | WeakPassword of minLength: int

let validateEmail (raw: string) =
    if System.String.IsNullOrWhiteSpace(raw) then Error EmptyEmail
    elif not (raw.Contains("@")) then Error InvalidEmailFormat
    else Ok (raw.Trim().ToLowerInvariant())

let validatePassword (pw: string) =
    if isNull pw || pw.Length < 8 then Error (WeakPassword 8)
    else Ok pw
```

`Result` 모듈에도 `Option`과 짝을 이루는 핵심 함수들이 있습니다.

- `Result.map f`: `Ok x`를 `Ok (f x)`로 바꾸고, `Error e`는 그대로 통과시킵니다.
- `Result.bind f`: `Ok x`에 `f : 'a -> Result<'b, 'e>`를 적용해 연결하고, `Error e`는 그대로 통과시킵니다.
- `Result.mapError f`: `Error e`의 오류 타입을 변환하고, `Ok x`는 그대로 통과시킵니다.

---

## 11.4 철길 지향 프로그래밍(Railway Oriented Programming)

`Result.bind`로 여러 단계를 이어 붙이는 패턴은 F# 커뮤니티에서 **철길 지향 프로그래밍(Railway Oriented Programming, ROP)**이라는 별칭으로 널리 알려져 있습니다.

![Result 철길 지향 프로그래밍](images/ch11-railway-result.svg)

이 개념은 두 줄의 평행한 철길(위쪽은 `Ok` 성공 트랙, 아래쪽은 `Error` 실패 트랙)을 상상하면 아주 쉽습니다.

- 각 단계 함수는 `Ok` 트랙으로 들어온 값을 받아 처리하고, 성공하면 다시 `Ok` 트랙으로 내보내지만 실패하면 선로 전환기(`bind`)를 통해 아래쪽 `Error` 트랙으로 옮겨 보냅니다.
- 한 번 `Error` 트랙에 들어간 값은 이후의 단계들을 실행하지 않고 끝까지 곧바로 미끄러져 최종 결과로 도달합니다.

회원가입 요청을 검증하고 정규화하는 실제 파이프라인을 작성해 보겠습니다.

```fsharp
open System

type RawSignup = {
    Email: string
    Password: string
    Age: int
}

type ValidSignup = {
    Email: string
    Password: string
    Age: int
}

type ValidationError =
    | InvalidEmail of string
    | PasswordTooShort of int
    | UnderAge of minimum: int

let checkEmail (req: RawSignup) =
    let trimmed = if isNull req.Email then "" else req.Email.Trim().ToLowerInvariant()
    if trimmed.Contains("@") && trimmed.Contains(".") then
        Ok { req with Email = trimmed }
    else
        Error (InvalidEmail req.Email)

let checkPassword (req: RawSignup) =
    if not (isNull req.Password) && req.Password.Length >= 8 then
        Ok req
    else
        Error (PasswordTooShort 8)

let checkAge (req: RawSignup) =
    if req.Age >= 14 then
        Ok { Email = req.Email; Password = req.Password; Age = req.Age }
    else
        Error (UnderAge 14)

let register req =
    req
    |> checkEmail
    |> Result.bind checkPassword
    |> Result.bind checkAge

let sampleOk = { Email = "  User@Example.COM "; Password = "strongPassword1"; Age = 20 }
let sampleBad = { Email = "not-an-email"; Password = "123"; Age = 10 }

printfn "성공 케이스: %A" (register sampleOk)
printfn "실패 케이스: %A" (register sampleBad)
```

실행 결과:

```text
성공 케이스: Ok { Email = "user@example.com"
                  Password = "strongPassword1"
                  Age = 20 }
실패 케이스: Error (InvalidEmail "not-an-email")
```

코드를 위에서 아래로 읽으면 마치 업무 절차서를 읽는 것처럼 명쾌합니다. 깊은 중첩 `if/else`나 숨은 예외 흐름이 전혀 없습니다.

---

## 11.5 예외를 경계에서 `Result`로 변환하기

파일 I/O, 네트워크 통신, 데이터베이스 쿼리처럼 .NET 외부 라이브러리가 예외를 던지는 경계에서는 `try ... with`로 예외를 잡아 `Result`로 감싸면 내부 도메인 코드를 순수하게 유지할 수 있습니다.

```fsharp
open System.IO

let tryReadAllText path =
    try
        Ok (File.ReadAllText(path))
    with
    | :? FileNotFoundException -> Error (sprintf "파일이 없습니다: %s" path)
    | :? UnauthorizedAccessException -> Error (sprintf "접근 권한이 없습니다: %s" path)
    | ex -> Error (sprintf "파일 읽기 오류: %s" ex.Message)

let readFirstLine path =
    path
    |> tryReadAllText
    |> Result.map (fun content -> content.Split('\n') |> Array.head)

match readFirstLine "missing.txt" with
| Ok line -> printfn "첫 줄: %s" line
| Error msg -> printfn "오류: %s" msg
```

실행 결과:

```text
오류: 파일이 없습니다: missing.txt
```

> **참고**: 모든 예외를 무조건 잡는 것은 피해야 합니다. `OutOfMemoryException`처럼 애플리케이션이 복구할 수 없는 치명적인 시스템 오류까지 감싸기보다는, 해당 경계에서 예상 가능한 예외만 명시적으로 `Error`로 변환하는 것이 좋은 설계입니다.

---

## 11.6 오류 누적(Validation) 맛보기

앞의 `Result.bind` 파이프라인에는 한 가지 특징이 있습니다. 바로 **단락 평가(short-circuit)**입니다. `sampleBad`에서는 이메일, 비밀번호, 나이가 모두 잘못되었지만 첫 번째 오류인 `InvalidEmail`만 반환되고 멈추었습니다.

웹 폼 검증처럼 **사용자에게 모든 오류를 한꺼번에 보여 주고 싶을 때**는 오류 목록(`'E list`)을 합쳐 주는 간단한 헬퍼 패턴을 사용할 수 있습니다.

```fsharp
let combineErrors r1 r2 =
    match r1, r2 with
    | Ok a, Ok b -> Ok (a, b)
    | Error e1, Ok _ -> Error e1
    | Ok _, Error e2 -> Error e2
    | Error e1, Error e2 -> Error (e1 @ e2)

let validateAll (req: RawSignup) =
    let emailRes = checkEmail req |> Result.mapError List.singleton
    let pwRes = checkPassword req |> Result.mapError List.singleton
    let ageRes = checkAge req |> Result.mapError List.singleton

    combineErrors (combineErrors emailRes pwRes) ageRes
    |> Result.map (fun _ -> { Email = req.Email.Trim().ToLowerInvariant(); Password = req.Password; Age = req.Age })

printfn "모든 오류 수집: %A" (validateAll sampleBad)
```

실행 결과:

```text
모든 오류 수집: Error [InvalidEmail "not-an-email"; PasswordTooShort 8; UnderAge 14]
```

실무에서는 이 패턴을 확장해 `validation { ... }` 컴퓨테이션 표현식(FsToolkit.ErrorHandling 라이브러리 등)을 사용하면 훨씬 더 읽기 쉬운 코드를 작성할 수 있습니다.

---

## 11.7 `Option`과 `Result`를 언제 선택해야 할까?

| 상황 | 추천 타입 | 이유 |
| --- | --- | --- |
| 딕셔너리/리스트에서 항목 검색 | `Option<'T>` | 찾지 못한 이유가 "없다" 하나뿐 |
| 설정값이 있을 수도 없을 수도 있음 | `Option<'T>` | 선택적 값 자체가 정상 도메인 상태 |
| 사용자 입력·비즈니스 규칙 검증 | `Result<'T, 'E>` | 무엇이 왜 틀렸는지 알려 줘야 함 |
| 파일/네트워크/DB 등 실패 가능한 작업 | `Result<'T, 'E>` | 오류 종류에 따라 재시도/로깅 등 분기 필요 |
| 복구 불가능한 프로그래밍 버그 | 예외(`failwith` 등) | 호출자가 정상 흐름으로 복구할 수 없음 |

또한 성능이 매우 중요한 핫패스(hot path)에서 `Some` 객체의 힙 할당을 피하고 싶다면, F# 표준 라이브러리의 구조체 버전인 **`ValueOption<'T>`(`ValueSome` / `ValueNone`, 줄여서 `voption`)**를 사용할 수도 있습니다.

```fsharp
let tryHeadValue xs =
    match xs with
    | [] -> ValueNone
    | x :: _ -> ValueSome x
```

일반적인 비즈니스 애플리케이션에서는 가독성과 생태계 호환성이 뛰어난 일반 `Option`과 `Result`를 기본으로 사용하고, 프로파일링 결과 할당이 병목인 곳에서만 `ValueOption`으로 전환하는 것이 바람직합니다.

---

## 요약

- `Option<'T>`(`Some`/`None`)는 `null` 대신 값의 부재를 타입 수준에서 명시하여 `NullReferenceException`을 원천적으로 방지합니다.
- `Option.ofObj`, `Option.ofNullable`로 .NET 경계의 `null`을 즉시 `Option`으로 변환하는 습관이 중요합니다.
- `Result<'T, 'TError>`(`Ok`/`Error`)는 성공 값과 함께 **실패 이유**까지 표현합니다.
- `Option.map`/`bind`와 `Result.map`/`bind`로 실패 처리를 자동화하는 **철길 지향 프로그래밍(ROP)**을 구현할 수 있습니다.
- 예측 가능한 외부 예외는 I/O 경계에서 `Result`로 변환하고, 모든 검증 오류를 한 번에 모아야 할 때는 오류 리스트 누적 패턴을 사용합니다.

---

## 연습문제

1. **안전한 리스트 평균**: `float list -> float option` 시그니처를 가지며, 빈 리스트이면 `None`, 아니면 평균을 `Some`으로 반환하는 `tryAverage` 함수를 작성해 보세요.
2. **Map 중첩 조회 파이프라인**: 중첩된 맵(`Map<string, Map<string, string>>`)에서 바깥 키와 안쪽 키를 찾아 정수로 파싱한 뒤 `2`를 곱해 돌려주는 함수를 `Option.bind`와 `Option.map`을 사용해 `match` 없이 작성해 보세요.
3. **주문 검증 ROP**: `OrderRequest` 레코드(`ProductCode: string; Quantity: int; UnitPrice: decimal`)를 검증하는 3단계 함수(`validateCode`, `validateQty`, `validatePrice`)를 작성하고 `Result.bind`로 연결해 보세요. 오류는 DU 타입 `OrderError`로 정의하세요.
4. **오류 변환(`Result.mapError`)**: 11.4절의 `ValidationError` DU를 사용자 친화적인 한국어 메시지로 바꾸는 `formatError : ValidationError -> string` 함수를 작성하고, `register` 결과에 `Result.mapError`로 적용해 보세요.
5. **실전 조합**: `Result.map`과 `tryReadAllText`를 조합해 텍스트 파일의 전체 단어 수를 `Result<int, string>`으로 반환하는 `countWordsInFile` 함수를 작성해 보세요.

---

📖 [◀ 이전: 10장. 패턴 매칭과 액티브 패턴](ch10-패턴매칭과액티브패턴.md) | [목차](00-목차.md) | [다음: 12장. 측정 단위(Units of Measure)와 제네릭 ▶](ch12-측정단위와제네릭.md)
