# 18장. 실전 프로젝트: 타입 안전한 주문 도메인 CLI 앱

📖 [◀ 이전: 17장. 테스트(xUnit/Expecto)와 도구 생태계](ch17-테스트와도구생태계.md) | [목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)

---

지금까지 우리는 불변 값, 함수와 파이프, 레코드와 판별 공용체(DU), 패턴 매칭, `Option`과 `Result`, 측정 단위(Units of Measure), 그리고 테스트 전략까지 F#의 핵심 무기를 하나씩 익혀 왔습니다. 이제 이 모든 개념을 하나의 완성된 작은 프로젝트로 엮어 볼 차례입니다.

이 장에서는 **타입 안전한 주문 도메인 CLI 앱(`OrderCli`)** 을 처음부터 끝까지 설계하고 구현합니다. 목표는 단순합니다. *"잘못된 주문 상태(예: 아직 결제하지 않은 주문의 배송, 이미 배송된 주문의 취소, 음수 수량 상품 추가)를 코드 수준에서 아예 표현할 수 없거나, 컴파일러와 `Result` 타입이 철저하게 막아 주는"* 애플리케이션을 만드는 것입니다.

---

## 18.1 요구사항과 프로젝트 구조

### 기능 요구사항

우리가 만들 주문 CLI 앱은 다음 기능을 지원합니다.

1. `create <주문ID>` : 새로운 빈 주문(`Draft` 상태)을 생성합니다.
2. `add <주문ID> <상품코드> <수량>` : `Draft` 상태의 주문에 상품을 추가합니다.
3. `submit <주문ID>` : 항목이 1개 이상인 `Draft` 주문을 제출(`Submitted`)합니다.
4. `pay <주문ID> <결제금액>` : 제출된 주문의 정확한 금액을 결제(`Paid`)합니다.
5. `ship <주문ID> <송장번호>` : 결제 완료된 주문을 배송(`Shipped`) 처리합니다.
6. `cancel <주문ID> <사유>` : 아직 배송되지 않은 주문을 취소(`Cancelled`)합니다.
7. `show <주문ID>` / `list` : 특정 주문 상세 정보 또는 전체 주문 목록을 출력합니다.
8. 모든 주문 데이터는 로컬 JSON 파일(`orders.json`)에 영속화합니다.

### 프로젝트 생성 및 파일 구성

```bash
mkdir OrderCli
cd OrderCli
dotnet new console -lang F#
```

`OrderCli.fsproj`는 F#의 컴파일 순서 규칙(위에서 아래로 의존)을 반영해 다음과 같이 구성합니다.

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net8.0</TargetFramework>
  </PropertyGroup>

  <ItemGroup>
    <Compile Include="Domain.fs" />
    <Compile Include="Workflow.fs" />
    <Compile Include="Storage.fs" />
    <Compile Include="Program.fs" />
  </ItemGroup>
</Project>
```

의존 방향은 매우 깔끔합니다. `Domain.fs`(타입 정의) → `Workflow.fs`(순수 비즈니스 로직) → `Storage.fs`(JSON 파일 I/O) → `Program.fs`(CLI 진입점).

---

## 18.2 도메인 모델링 (`Domain.fs`)

도메인 주도 설계(DDD)와 F#의 가장 큰 강점은 **비즈니스 어휘가 곧 타입이 된다**는 점입니다. `string`과 `int`를 그대로 쓰지 않고 단일 케이스 판별 공용체(Single-Case DU)와 측정 단위(Units of Measure)로 의미를 부여합니다.

```fsharp
module OrderCli.Domain

open System

// 측정 단위: 원(KRW)
[<Measure>] type KRW

// 단일 케이스 DU로 원시 타입 혼동 방지
type OrderId = private OrderId of string
type ProductCode = ProductCode of string
type Quantity = private Quantity of int
type TrackingNumber = TrackingNumber of string

module OrderId =
    let create (raw: string) =
        let trimmed = raw.Trim()
        if String.IsNullOrWhiteSpace(trimmed) then
            Error "주문 ID는 비어 있을 수 없습니다."
        else
            Ok (OrderId trimmed)

    let value (OrderId id) = id

module Quantity =
    let create (n: int) =
        if n <= 0 then
            Error "수량은 1 이상이어야 합니다."
        elif n > 100 then
            Error "단일 항목의 최대 주문 수량은 100개입니다."
        else
            Ok (Quantity n)

    let value (Quantity n) = n

type Product = {
    Code: ProductCode
    Name: string
    UnitPrice: decimal<KRW>
}

type OrderItem = {
    ProductCode: ProductCode
    Name: string
    UnitPrice: decimal<KRW>
    Quantity: Quantity
}

// 주문 상태 머신: 각 상태가 필요한 데이터만 보유
type OrderStatus =
    | Draft
    | Submitted of submittedAt: DateTimeOffset
    | Paid of paidAt: DateTimeOffset * amount: decimal<KRW>
    | Shipped of shippedAt: DateTimeOffset * tracking: TrackingNumber
    | Cancelled of cancelledAt: DateTimeOffset * reason: string

type Order = {
    Id: OrderId
    Items: OrderItem list
    Status: OrderStatus
}

// 도메인 에러를 DU로 명시적 표현
type OrderError =
    | ValidationError of string
    | OrderNotFound of OrderId
    | OrderAlreadyExists of OrderId
    | ProductNotFound of ProductCode
    | EmptyOrderCannotSubmit
    | InvalidStateTransition of currentStatus: string * action: string
    | PaymentAmountMismatch of expected: decimal<KRW> * actual: decimal<KRW>
    | StorageError of string

module Order =
    let totalAmount (order: Order) : decimal<KRW> =
        order.Items
        |> List.sumBy (fun item -> item.UnitPrice * decimal (Quantity.value item.Quantity))

    let statusName status =
        match status with
        | Draft          -> "작성 중(Draft)"
        | Submitted _    -> "제출됨(Submitted)"
        | Paid _         -> "결제 완료(Paid)"
        | Shipped _      -> "배송 중(Shipped)"
        | Cancelled _    -> "취소됨(Cancelled)"
```

`OrderId`와 `Quantity`의 생성자를 `private`으로 숨겼기 때문에, 외부 모듈은 반드시 `OrderId.create` / `Quantity.create` 검증 함수를 거쳐야만 값을 만들 수 있습니다. 이 패턴을 **스마트 생성자(smart constructor)** 라고 부릅니다.

또한 `OrderStatus`의 `Shipped` 케이스는 반드시 `TrackingNumber`를 가지고 있어야 하므로, *"배송 완료 상태인데 송장번호가 없는 주문"* 은 메모리상에 존재할 수조차 없습니다.

---

## 18.3 비즈니스 워크플로 (`Workflow.fs`)

이제 도메인 규칙을 순수 함수로 구현합니다. 예외(`throw`)를 던지지 않고 모든 실패 가능성을 `Result<Order, OrderError>`로 반환합니다.

```fsharp
module OrderCli.Workflow

open System
open OrderCli.Domain

// 간단한 인메모리 상품 카탈로그
let catalog : Map<ProductCode, Product> =
    [
        { Code = ProductCode "BK-001"; Name = "F# 입문서";       UnitPrice = 28000m<KRW> }
        { Code = ProductCode "KB-010"; Name = "기계식 키보드";   UnitPrice = 125000m<KRW> }
        { Code = ProductCode "MS-005"; Name = "무선 마우스";     UnitPrice = 49000m<KRW> }
        { Code = ProductCode "MG-002"; Name = "개발자 머그컵";   UnitPrice = 15000m<KRW> }
    ]
    |> List.map (fun p -> p.Code, p)
    |> Map.ofList

let createOrder (id: OrderId) (existing: Map<string, Order>) : Result<Order, OrderError> =
    let key = OrderId.value id
    if Map.containsKey key existing then
        Error (OrderAlreadyExists id)
    else
        Ok { Id = id; Items = []; Status = Draft }

let addItem (productCode: ProductCode) (rawQty: int) (order: Order) : Result<Order, OrderError> =
    match order.Status with
    | Draft ->
        match Map.tryFind productCode catalog with
        | None ->
            Error (ProductNotFound productCode)
        | Some product ->
            match Quantity.create rawQty with
            | Error msg ->
                Error (ValidationError msg)
            | Ok qty ->
                let newItem = {
                    ProductCode = product.Code
                    Name = product.Name
                    UnitPrice = product.UnitPrice
                    Quantity = qty
                }
                // 같은 상품이 이미 있으면 수량을 합산
                let existingQty =
                    order.Items
                    |> List.tryFind (fun i -> i.ProductCode = product.Code)
                    |> Option.map (fun i -> Quantity.value i.Quantity)
                    |> Option.defaultValue 0

                match Quantity.create (existingQty + Quantity.value qty) with
                | Error msg -> Error (ValidationError msg)
                | Ok mergedQty ->
                    let updatedItems =
                        let rest = order.Items |> List.filter (fun i -> i.ProductCode <> product.Code)
                        { newItem with Quantity = mergedQty } :: rest
                    Ok { order with Items = updatedItems }
    | other ->
        Error (InvalidStateTransition(Order.statusName other, "상품 추가"))

let submitOrder (now: DateTimeOffset) (order: Order) : Result<Order, OrderError> =
    match order.Status with
    | Draft when List.isEmpty order.Items ->
        Error EmptyOrderCannotSubmit
    | Draft ->
        Ok { order with Status = Submitted now }
    | other ->
        Error (InvalidStateTransition(Order.statusName other, "주문 제출"))

let payOrder (now: DateTimeOffset) (amount: decimal<KRW>) (order: Order) : Result<Order, OrderError> =
    match order.Status with
    | Submitted _ ->
        let expected = Order.totalAmount order
        if amount <> expected then
            Error (PaymentAmountMismatch(expected, amount))
        else
            Ok { order with Status = Paid(now, amount) }
    | other ->
        Error (InvalidStateTransition(Order.statusName other, "결제"))

let shipOrder (now: DateTimeOffset) (tracking: TrackingNumber) (order: Order) : Result<Order, OrderError> =
    match order.Status with
    | Paid _ ->
        Ok { order with Status = Shipped(now, tracking) }
    | other ->
        Error (InvalidStateTransition(Order.statusName other, "배송 처리"))

let cancelOrder (now: DateTimeOffset) (reason: string) (order: Order) : Result<Order, OrderError> =
    match order.Status with
    | Draft | Submitted _ | Paid _ ->
        let cleanReason = if String.IsNullOrWhiteSpace reason then "사유 미입력" else reason.Trim()
        Ok { order with Status = Cancelled(now, cleanReason) }
    | other ->
        Error (InvalidStateTransition(Order.statusName other, "주문 취소"))

let formatError (err: OrderError) =
    match err with
    | ValidationError msg -> $"입력 검증 오류: {msg}"
    | OrderNotFound id -> $"주문을 찾을 수 없습니다: {OrderId.value id}"
    | OrderAlreadyExists id -> $"이미 존재하는 주문 ID입니다: {OrderId.value id}"
    | ProductNotFound (ProductCode code) -> $"존재하지 않는 상품 코드입니다: {code}"
    | EmptyOrderCannotSubmit -> "항목이 없는 주문은 제출할 수 없습니다."
    | InvalidStateTransition(st, action) -> $"현재 상태({st})에서는 '{action}' 작업을 수행할 수 없습니다."
    | PaymentAmountMismatch(exp, act) -> $"결제 금액이 일치하지 않습니다. (요청: {exp:N0}원, 입력: {act:N0}원)"
    | StorageError msg -> $"저장소 오류: {msg}"
```

주목할 점은 모든 시간 의존 함수(`submitOrder`, `payOrder`, `shipOrder`, `cancelOrder`)가 `now: DateTimeOffset`을 매개변수로 받는다는 것입니다. 덕분에 17장에서 배운 것처럼 테스트할 때 고정된 시각을 넘겨 완벽하게 재현 가능한 단위 테스트를 작성할 수 있습니다.

---

## 18.4 영속성 및 직렬화 (`Storage.fs`)

도메인 타입을 외부 JSON 포맷에 직접 묶어 두지 않고, 단순한 DTO(Data Transfer Object) 레코드로 변환해 저장합니다. `System.Text.Json`만 사용하므로 추가 NuGet 패키지 없이도 깔끔하게 동작합니다.

```fsharp
module OrderCli.Storage

open System
open System.IO
open System.Text.Json
open OrderCli.Domain

type ItemDto = {
    ProductCode: string
    Name: string
    UnitPrice: decimal
    Quantity: int
}

type OrderDto = {
    Id: string
    Items: ItemDto list
    StatusKind: string
    Timestamp: DateTimeOffset option
    Amount: decimal option
    Tracking: string option
    Reason: string option
}

let private jsonOptions =
    JsonSerializerOptions(WriteIndented = true)

let private toDto (order: Order) : OrderDto =
    let items =
        order.Items
        |> List.map (fun i ->
            let (ProductCode code) = i.ProductCode
            {
                ProductCode = code
                Name = i.Name
                UnitPrice = decimal i.UnitPrice
                Quantity = Quantity.value i.Quantity
            })

    let statusKind, ts, amount, tracking, reason =
        match order.Status with
        | Draft -> "Draft", None, None, None, None
        | Submitted t -> "Submitted", Some t, None, None, None
        | Paid(t, a) -> "Paid", Some t, Some (decimal a), None, None
        | Shipped(t, TrackingNumber tr) -> "Shipped", Some t, None, Some tr, None
        | Cancelled(t, r) -> "Cancelled", Some t, None, None, Some r

    {
        Id = OrderId.value order.Id
        Items = items
        StatusKind = statusKind
        Timestamp = ts
        Amount = amount
        Tracking = tracking
        Reason = reason
    }

let private fromDto (dto: OrderDto) : Result<Order, OrderError> =
    match OrderId.create dto.Id with
    | Error msg -> Error (ValidationError msg)
    | Ok orderId ->
        let itemResults =
            dto.Items
            |> List.map (fun i ->
                Quantity.create i.Quantity
                |> Result.map (fun q -> {
                    ProductCode = ProductCode i.ProductCode
                    Name = i.Name
                    UnitPrice = i.UnitPrice * 1m<KRW>
                    Quantity = q
                }))

        let failed = itemResults |> List.tryPick (function Error e -> Some e | Ok _ -> None)
        match failed with
        | Some msg -> Error (ValidationError msg)
        | None ->
            let items = itemResults |> List.choose (function Ok v -> Some v | Error _ -> None)
            let ts = dto.Timestamp |> Option.defaultValue DateTimeOffset.UtcNow
            let status =
                match dto.StatusKind with
                | "Submitted" -> Ok (Submitted ts)
                | "Paid" ->
                    let amt = dto.Amount |> Option.defaultValue 0m
                    Ok (Paid(ts, amt * 1m<KRW>))
                | "Shipped" ->
                    let tr = dto.Tracking |> Option.defaultValue ""
                    Ok (Shipped(ts, TrackingNumber tr))
                | "Cancelled" ->
                    let r = dto.Reason |> Option.defaultValue ""
                    Ok (Cancelled(ts, r))
                | "Draft" -> Ok Draft
                | unknown -> Error (StorageError $"알 수 없는 상태 값: {unknown}")

            status |> Result.map (fun s -> { Id = orderId; Items = items; Status = s })

let loadAll (path: string) : Result<Map<string, Order>, OrderError> =
    try
        if not (File.Exists path) then
            Ok Map.empty
        else
            let json = File.ReadAllText(path)
            let dtos = JsonSerializer.Deserialize<OrderDto array>(json, jsonOptions)
            if isNull dtos then
                Ok Map.empty
            else
                dtos
                |> Array.fold (fun accRes dto ->
                    match accRes, fromDto dto with
                    | Ok map, Ok order -> Ok (Map.add (OrderId.value order.Id) order map)
                    | Error e, _ -> Error e
                    | _, Error e -> Error e
                ) (Ok Map.empty)
    with ex ->
        Error (StorageError ex.Message)

let saveAll (path: string) (orders: Map<string, Order>) : Result<unit, OrderError> =
    try
        let dtos =
            orders
            |> Map.values
            |> Seq.map toDto
            |> Seq.toArray
        let json = JsonSerializer.Serialize(dtos, jsonOptions)
        File.WriteAllText(path, json)
        Ok ()
    with ex ->
        Error (StorageError ex.Message)
```

> **참고**: .NET의 `System.Text.Json`은 F#의 `Option`을 기본 지원하지 않으므로 실제 프로덕션 프로젝트에서는 `FSharp.SystemTextJson` 패키지를 추가하면 훨씬 간결한 JSON 직렬화가 가능합니다. 위 코드는 `Option` 값이 있는 DTO 대신 `FSharp.SystemTextJson` 없이도 바로 실행하려면 `Timestamp: DateTimeOffset option` 대신 `Nullable<DateTimeOffset>` 등을 사용할 수도 있습니다. `dotnet add package FSharp.SystemTextJson`을 설치하고 `JsonFSharpConverter()`를 옵션에 추가하는 방식을 권장합니다.

---

## 18.5 CLI 인터페이스 (`Program.fs`)

F#의 리스트 패턴 매칭을 사용하면 명령줄 인자(`argv`) 파싱이 놀라울 만큼 직관적으로 표현됩니다.

```fsharp
open System
open OrderCli.Domain
open OrderCli.Workflow
open OrderCli.Storage

let dataFile = "orders.json"

let printOrder (order: Order) =
    printfn "===================================="
    printfn "주문 ID : %s" (OrderId.value order.Id)
    printfn "상태    : %s" (Order.statusName order.Status)
    printfn "항목:"
    if List.isEmpty order.Items then
        printfn "  (항목 없음)"
    else
        for item in order.Items do
            let (ProductCode code) = item.ProductCode
            let q = Quantity.value item.Quantity
            let sub = item.UnitPrice * decimal q
            printfn "  - [%s] %s x %d = %N원" code item.Name q (decimal sub)
    printfn "총 금액 : %N원" (decimal (Order.totalAmount order))
    printfn "===================================="

let printUsage () =
    printfn "사용법:"
    printfn "  create <주문ID>"
    printfn "  add    <주문ID> <상품코드> <수량>"
    printfn "  submit <주문ID>"
    printfn "  pay    <주문ID> <금액>"
    printfn "  ship   <주문ID> <송장번호>"
    printfn "  cancel <주문ID> <사유>"
    printfn "  show   <주문ID>"
    printfn "  list"
    printfn "  catalog"

let findOrder rawId orders =
    OrderId.create rawId
    |> Result.mapError ValidationError
    |> Result.bind (fun id ->
        match Map.tryFind (OrderId.value id) orders with
        | Some o -> Ok o
        | None   -> Error (OrderNotFound id))

let saveUpdated orders updated =
    let key = OrderId.value updated.Id
    saveAll dataFile (Map.add key updated orders)
    |> Result.map (fun () -> updated)

[<EntryPoint>]
let main argv =
    let now = DateTimeOffset.UtcNow
    let cmd = argv |> Array.toList

    let run () =
        match cmd with
        | [ "catalog" ] ->
            printfn "=== 상품 카탈로그 ==="
            for p in catalog.Values do
                let (ProductCode code) = p.Code
                printfn "  %s | %s | %N원" code p.Name (decimal p.UnitPrice)
            Ok ()

        | [ "list" ] ->
            loadAll dataFile
            |> Result.map (fun orders ->
                if Map.isEmpty orders then
                    printfn "저장된 주문이 없습니다."
                else
                    for o in orders.Values do
                        printfn "%s | %s | %N원"
                            (OrderId.value o.Id)
                            (Order.statusName o.Status)
                            (decimal (Order.totalAmount o)))

        | [ "show"; rawId ] ->
            loadAll dataFile
            |> Result.bind (findOrder rawId)
            |> Result.map printOrder

        | [ "create"; rawId ] ->
            loadAll dataFile
            |> Result.bind (fun orders ->
                OrderId.create rawId
                |> Result.mapError ValidationError
                |> Result.bind (fun id -> createOrder id orders)
                |> Result.bind (saveUpdated orders))
            |> Result.map (fun o -> printfn "주문 생성 완료: %s" (OrderId.value o.Id))

        | [ "add"; rawId; code; qtyStr ] ->
            match Int32.TryParse qtyStr with
            | false, _ -> Error (ValidationError $"수량은 정수여야 합니다: {qtyStr}")
            | true, qty ->
                loadAll dataFile
                |> Result.bind (fun orders ->
                    findOrder rawId orders
                    |> Result.bind (addItem (ProductCode code) qty)
                    |> Result.bind (saveUpdated orders))
                |> Result.map printOrder

        | [ "submit"; rawId ] ->
            loadAll dataFile
            |> Result.bind (fun orders ->
                findOrder rawId orders
                |> Result.bind (submitOrder now)
                |> Result.bind (saveUpdated orders))
            |> Result.map printOrder

        | [ "pay"; rawId; amtStr ] ->
            match Decimal.TryParse amtStr with
            | false, _ -> Error (ValidationError $"금액은 숫자여야 합니다: {amtStr}")
            | true, amt ->
                loadAll dataFile
                |> Result.bind (fun orders ->
                    findOrder rawId orders
                    |> Result.bind (payOrder now (amt * 1m<KRW>))
                    |> Result.bind (saveUpdated orders))
                |> Result.map printOrder

        | [ "ship"; rawId; tracking ] ->
            loadAll dataFile
            |> Result.bind (fun orders ->
                findOrder rawId orders
                |> Result.bind (shipOrder now (TrackingNumber tracking))
                |> Result.bind (saveUpdated orders))
            |> Result.map printOrder

        | [ "cancel"; rawId; reason ] ->
            loadAll dataFile
            |> Result.bind (fun orders ->
                findOrder rawId orders
                |> Result.bind (cancelOrder now reason)
                |> Result.bind (saveUpdated orders))
            |> Result.map printOrder

        | _ ->
            printUsage ()
            Ok ()

    match run () with
    | Ok () -> 0
    | Error err ->
        eprintfn "[오류] %s" (formatError err)
        1
```

### 실행 예시

```bash
dotnet run -- create ORD-1001
dotnet run -- add ORD-1001 BK-001 2
dotnet run -- submit ORD-1001
dotnet run -- pay ORD-1001 56000
dotnet run -- ship ORD-1001 TRK-98765
dotnet run -- cancel ORD-1001 "단순 변심"
```

마지막 명령을 실행하면 도메인 규칙에 의해 정확히 차단됩니다.

```text
주문 생성 완료: ORD-1001
...
[오류] 현재 상태(배송 중(Shipped))에서는 '주문 취소' 작업을 수행할 수 없습니다.
```

---

## 18.6 도메인 단위 테스트 작성

`Workflow.fs`의 모든 함수는 파일 I/O 없이 순수 함수로 작성되어 있으므로 xUnit으로 핵심 상태 전이와 불가능한 전이를 손쉽게 검증할 수 있습니다.

```fsharp
module OrderWorkflowTests

open System
open Xunit
open OrderCli.Domain
open OrderCli.Workflow

let private fixedNow = DateTimeOffset(2026, 12, 22, 12, 0, 0, TimeSpan.Zero)

let private newDraftOrder () =
    let id =
        match OrderId.create "ORD-TEST" with
        | Ok v -> v
        | Error e -> failwith e
    match createOrder id Map.empty with
    | Ok o -> o
    | Error e -> failwith (formatError e)

[<Fact>]
let ``항목이 없는 주문은 제출할 수 없다`` () =
    let order = newDraftOrder ()
    let result = submitOrder fixedNow order
    Assert.Equal(Error EmptyOrderCannotSubmit, result)

[<Fact>]
let ``전체 정상 흐름: 생성 -> 항목추가 -> 제출 -> 결제 -> 배송`` () =
    let result =
        newDraftOrder ()
        |> addItem (ProductCode "BK-001") 2
        |> Result.bind (submitOrder fixedNow)
        |> Result.bind (payOrder fixedNow 56000m<KRW>)
        |> Result.bind (shipOrder fixedNow (TrackingNumber "TRK-001"))

    match result with
    | Ok finalOrder ->
        match finalOrder.Status with
        | Shipped(_, TrackingNumber tr) -> Assert.Equal("TRK-001", tr)
        | other -> Assert.Fail($"Shipped가 아니었습니다: {other}")
    | Error err ->
        Assert.Fail($"정상 흐름이 실패했습니다: {formatError err}")

[<Fact>]
let ``배송된 주문은 취소할 수 없다`` () =
    let shipped =
        newDraftOrder ()
        |> addItem (ProductCode "MG-002") 1
        |> Result.bind (submitOrder fixedNow)
        |> Result.bind (payOrder fixedNow 15000m<KRW>)
        |> Result.bind (shipOrder fixedNow (TrackingNumber "TRK-002"))

    match shipped with
    | Ok order ->
        match cancelOrder fixedNow "변심" order with
        | Error (InvalidStateTransition _) -> ()
        | other -> Assert.Fail($"취소가 차단되어야 했습니다: {other}")
    | Error err -> Assert.Fail(formatError err)
```

---

## 18.7 확장 아이디어와 설계 회고

이 프로젝트는 작지만 실무 F# 아키텍처의 핵심 원칙을 모두 담고 있습니다. 여기에서 한 단계 더 나아가 보고 싶다면 다음 확장을 시도해 보세요.

1. **`MailboxProcessor` 도입**: 16장의 `MailboxProcessor`로 `Storage` 접근을 감싸면 여러 클라이언트가 동시에 주문을 수정해도 파일 충돌이나 데이터 손실을 막을 수 있습니다.
2. **웹 API 전환**: `Program.fs`만 **Giraffe** 또는 **Falco** HTTP 핸들러로 교체하면 `Domain.fs`와 `Workflow.fs`는 단 한 줄도 고치지 않고 REST API 서버가 됩니다.
3. **이벤트 소싱(Event Sourcing)**: 현재 상태(`Order`)를 덮어쓰는 대신 `OrderCreated`, `ItemAdded`, `OrderPaid` 같은 도메인 이벤트 리스트를 저장하면 모든 변경 이력을 감사(audit)할 수 있습니다.
4. **할인/쿠폰 도메인 확장**: 판별 공용체 `Discount = NoDiscount | FixedAmount of decimal<KRW> | Percentage of decimal`을 추가해 `Order.totalAmount` 계산을 확장해 보세요.

---

## 요약

- `Domain.fs`에서 단일 케이스 DU(`OrderId`, `Quantity`), 스마트 생성자, 측정 단위(`KRW`), 상태 머신 DU(`OrderStatus`), 에러 DU(`OrderError`)를 조합해 불가능한 상태를 타입으로 차단했습니다.
- `Workflow.fs`의 모든 비즈니스 규칙을 `Result<Order, OrderError>`를 반환하는 순수 함수로 구현해 Railway Oriented Programming 흐름을 완성했습니다.
- `Storage.fs`는 도메인 타입과 외부 JSON 포맷을 분리하는 DTO 매핑 계층 역할을 하며, I/O 예외를 `StorageError`로 변환합니다.
- `Program.fs`는 리스트 패턴 매칭으로 CLI 인자를 파싱하고, `Workflow` 함수를 파이프라인으로 조합해 간결한 진입점을 구성했습니다.
- 핵심 도메인이 순수 함수로 분리되어 있기 때문에 목 객체 없이도 빠르고 명확한 단위 테스트를 작성할 수 있으며, CLI에서 웹 API로 쉽게 확장할 수 있습니다.

---

## 연습문제

1. **항목 삭제 기능 추가**: `Draft` 상태의 주문에서 특정 상품을 제거하는 `removeItem (productCode: ProductCode) (order: Order)` 함수를 `Workflow.fs`에 추가하고 CLI 명령 `remove <주문ID> <상품코드>`를 연결해 보세요.
2. **결제 금액 검증 테스트**: `payOrder`에 실제 주문 금액보다 1,000원 적은 금액을 전달했을 때 `Error (PaymentAmountMismatch _)`가 반환되는 xUnit 테스트를 작성해 보세요.
3. **부분 결제/할인 확장**: `applyCoupon` 함수를 설계해 `Draft` 상태의 주문에 고정 금액 할인 또는 퍼센트 할인을 적용할 수 있도록 도메인 모델을 확장해 보세요.
4. **CLI `Argu` 리팩토링**: `Program.fs`의 수동 `argv` 패턴 매칭을 `Argu` 라이브러리로 교체해 자동 `--help` 메시지가 출력되도록 개선해 보세요.
5. **설계 회고**: 만약 이 프로젝트에 `OrderStatus`의 새 상태 `Refunded`를 추가한다면, F# 컴파일러가 어떤 파일과 어떤 `match` 식을 찾아 수정하라고 알려주는지 예측하고 직접 확인해 보세요.

---

📖 [◀ 이전: 17장. 테스트(xUnit/Expecto)와 도구 생태계](ch17-테스트와도구생태계.md) | [목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)
