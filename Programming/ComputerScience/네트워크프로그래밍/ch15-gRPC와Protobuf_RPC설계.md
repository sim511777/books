# 15장. gRPC와 Protobuf RPC 설계

[◀ 이전: 14장. WebSocket과 SSE 장기 연결](ch14-WebSocket과SSE_장기연결.md) | [📖 목차](00-목차.md) | [다음: 16장. 프록시, 로드밸런서와 네트워크 보안 ▶](ch16-프록시_로드밸런서와네트워크보안.md)

외부 브라우저·모바일 클라이언트를 위한 공개 API에는 JSON 기반 REST가 여전히 가장 보편적이지만, 내부 마이크로서비스 간 초당 수만 건의 서비스 호출에서는 JSON 직렬화 비용, 느슨한 스키마 계약, 양방향 스트리밍의 불편함이 누적된다. **gRPC**는 **HTTP/2**를 전송 계층으로, **Protocol Buffers(Protobuf)**를 인터페이스 정의 언어(IDL) 및 바이너리 직렬화 포맷으로 삼는 고성능 RPC 프레임워크다. 이 장에서는 Protobuf 와이어 포맷과 스키마 진화 규칙, gRPC의 4가지 통신 패턴, 데드라인·메타데이터·에러 코드 설계, 그리고 Python gRPC 서버/클라이언트 실습을 다룬다.

---

## 15.1 REST/JSON vs gRPC/Protobuf

| 항목 | REST (HTTP/1.1 or 2 + JSON) | gRPC (HTTP/2 + Protobuf) |
|---|---|---|
| 데이터 포맷 | 텍스트(JSON) | **바이너리(Protobuf)** |
| 스키마 계약 | 선택(OpenAPI로 별도 작성) | **강제(`.proto` 파일 → 코드 자동 생성)** |
| 페이로드 크기 / 파싱 속도 | 상대적으로 크고 느림 | **작고 매우 빠름(보통 3~10배 효율)** |
| 통신 패턴 | 요청-응답 중심 | **Unary + Server/Client/Bidirectional 스트리밍** |
| 데드라인 / 취소 전파 | 직접 헤더·구현 필요 | **네이티브 `grpc-timeout`, 취소 프레임 전파** |
| 브라우저 직접 호출 | 즉시 가능(`fetch`) | 제한적(**gRPC-Web** 프록시 또는 Connect 필요) |
| 디버깅 편의성 | `curl`·브라우저 개발자 도구 즉시 확인 | `grpcurl`, `evans`, Wireshark 프로토 디코더 활용 |

> [!TIP]
> 실무에서는 **외부 게이트웨이(Client ↔ API Gateway)는 REST/JSON(또는 GraphQL)**, **내부 서비스 간(Service ↔ Service) 고빈도·스트리밍 호출은 gRPC**로 조합하는 하이브리드 아키텍처가 널리 쓰인다.

---

## 15.2 Protocol Buffers와 와이어 포맷, 스키마 진화

### `.proto` 파일 작성 (`order.proto`)

```protobuf
syntax = "proto3";

package shop.v1;

import "google/protobuf/timestamp.proto";

enum OrderStatus {
  ORDER_STATUS_UNSPECIFIED = 0; // proto3 enum의 첫 값은 반드시 0
  ORDER_STATUS_PENDING = 1;
  ORDER_STATUS_PAID = 2;
  ORDER_STATUS_SHIPPED = 3;
}

message OrderItem {
  string sku = 1;
  int32 quantity = 2;
  int64 unit_price_krw = 3;
}

message Order {
  string order_id = 1;
  string customer_id = 2;
  OrderStatus status = 3;
  repeated OrderItem items = 4;
  google.protobuf.Timestamp created_at = 5;
}

message GetOrderRequest {
  string order_id = 1;
}

message WatchOrderRequest {
  string order_id = 1;
}

service OrderService {
  // 1. Unary RPC: 단일 요청 → 단일 응답
  rpc GetOrder(GetOrderRequest) returns (Order);

  // 2. Server Streaming RPC: 단일 요청 → 응답 스트림
  rpc WatchOrderStatus(WatchOrderRequest) returns (stream Order);

  // 3. Client Streaming RPC: 요청 스트림 → 단일 응답
  rpc UploadOrderItems(stream OrderItem) returns (Order);

  // 4. Bidirectional Streaming RPC: 양방향 독립 스트림
  rpc SyncOrders(stream Order) returns (stream Order);
}
```

### Protobuf 바이너리가 작은 이유: TLV와 Varint

JSON은 매 레코드마다 `"order_id"`, `"quantity"` 같은 **필드 이름 문자열**을 반복 전송한다. 반면 Protobuf는 필드 이름 대신 **필드 번호(Tag)**와 **와이어 타입(Wire Type)**만 인코딩한다.

```text
Tag = (field_number << 3) | wire_type
```

- **Varint(가변 길이 정수, wire_type=0)**: 작은 정수는 1바이트(각 바이트 최상위 비트 MSB가 1이면 다음 바이트로 계속)로 압축한다.
- **Length-delimited(wire_type=2)**: 문자열, 바이트 배열, 중첩 메시지는 `[길이(varint)][바이트 데이터]` 형태로 저장한다.
- **기본값 생략**: proto3에서는 값이 기본값(`0`, `""`, `false`)인 필드는 아예 와이어에 쓰지 않는다.

### 하위/상위 호환성을 지키는 스키마 진화 규칙

마이크로서비스는 모든 노드를 동시에 배포할 수 없으므로 **구버전과 신버전이 함께 공존**해야 한다.

- **절대 기존 필드 번호를 바꾸거나 재사용하지 말 것**: 필드 이름이 바뀌어도 번호가 같으면 호환되지만, 번호가 바뀌면 다른 데이터로 디코딩된다.
- **필드를 삭제할 때는 `reserved`로 잠글 것**:
  ```protobuf
  message User {
    reserved 2, 15, 9 to 11;
    reserved "old_email", "legacy_flag";
    string id = 1;
    string email = 3;
  }
  ```
- **필드 타입 변경 금지**: 예를 들어 `int32`를 `string`으로 바꾸면 파싱 오류가 발생한다. 새 필드 번호로 추가하고 점진적으로 마이그레이션한다.
- **Enum 0번 값은 항상 `*_UNSPECIFIED`**: 알 수 없는 enum 값이나 미설정 필드를 안전하게 구분하기 위함이다.

---

## 15.3 gRPC over HTTP/2 내부 프로토콜

gRPC는 HTTP/2 위에 아주 얇은 프레임 규칙을 얹어 동작한다.

```http
# 요청 헤더 (HTTP/2 HEADERS 프레임)
:method = POST
:scheme = http
:path = /shop.v1.OrderService/GetOrder
:authority = order-svc:50051
content-type = application/grpc+proto
te = trailers
grpc-timeout = 2000m
```

본문(`DATA` 프레임)은 항상 **5바이트 gRPC Length-Prefixed Message 헤더**로 시작한다.

```text
+------------------+------------------------+-----------------------+
| Compressed (1B)  | Message Length (4B BE) | Serialized Protobuf   |
| 0=비압축, 1=압축 | 빅엔디언 부호 없는 정수 | 메시지 바이트 열      |
+------------------+------------------------+-----------------------+
```

그리고 응답의 끝은 반드시 **HTTP/2 Trailers(`HEADERS` 프레임, `END_STREAM` 플래그)**로 상태를 전달한다.

```http
# 응답 트레일러
grpc-status = 0
grpc-message = OK
```

> [!NOTE]
> gRPC는 HTTP 상태 코드 대신 **트레일러의 `grpc-status`**로 성공/실패를 판별한다. 따라서 앞단의 로드밸런서나 리버스 프록시가 **HTTP/2 Trailers를 정상적으로 전달**해야 하며, HTTP/1.1로 다운그레이드하면 gRPC가 깨진다.

### 주요 gRPC 상태 코드

| 코드 | 이름 | 의미 및 사용 시점 |
|---|---|---|
| `0` | `OK` | 성공 |
| `3` | `INVALID_ARGUMENT` | 요청 파라미터 형식/범위 오류(재시도 불필요) |
| `4` | `DEADLINE_EXCEEDED` | `grpc-timeout` 초과 |
| `5` | `NOT_FOUND` | 대상 리소스 없음 |
| `7` | `PERMISSION_DENIED` | 인증은 되었으나 권한 부족 |
| `13` | `INTERNAL` | 서버 내부 버그/치명적 오류 |
| `14` | `UNAVAILABLE` | 일시적 장애/연결 끊김(**백오프 재시도 대상**) |
| `16` | `UNAUTHENTICATED` | 토큰 누락·만료·유효하지 않은 자격 증명 |

---

## 15.4 Python gRPC 서버 및 클라이언트 실습

필수 패키지 설치:

```bash
pip install grpcio grpcio-tools
```

`.proto` 파일에서 Python 코드 생성:

```bash
python -m grpc_tools.protoc -I. --python_out=. --grpc_python_out=. order.proto
```

생성된 파일: `order_pb2.py`(메시지 클래스), `order_pb2_grpc.py`(Stub 및 Servicer 베이스 클래스).

### 서버 구현 (`grpc_server.py`)

```python
import asyncio
import grpc
from google.protobuf.timestamp_pb2 import Timestamp

import order_pb2
import order_pb2_grpc


class OrderService(order_pb2_grpc.OrderServiceServicer):
    async def GetOrder(
        self,
        request: order_pb2.GetOrderRequest,
        context: grpc.aio.ServicerContext,
    ) -> order_pb2.Order:
        if not request.order_id:
            await context.abort(grpc.StatusCode.INVALID_ARGUMENT, "order_id는 필수입니다.")

        if request.order_id == "missing":
            await context.abort(grpc.StatusCode.NOT_FOUND, "주문을 찾을 수 없습니다.")

        now = Timestamp()
        now.GetCurrentTime()
        return order_pb2.Order(
            order_id=request.order_id,
            customer_id="cust-42",
            status=order_pb2.ORDER_STATUS_PAID,
            items=[order_pb2.OrderItem(sku="SKU-BOOK-01", quantity=1, unit_price_krw=35000)],
            created_at=now,
        )

    async def WatchOrderStatus(
        self,
        request: order_pb2.WatchOrderRequest,
        context: grpc.aio.ServicerContext,
    ):
        statuses = [
            order_pb2.ORDER_STATUS_PENDING,
            order_pb2.ORDER_STATUS_PAID,
            order_pb2.ORDER_STATUS_SHIPPED,
        ]
        for st in statuses:
            if context.cancelled():
                return
            yield order_pb2.Order(order_id=request.order_id, status=st)
            await asyncio.sleep(0.5)


async def serve() -> None:
    server = grpc.aio.server()
    order_pb2_grpc.add_OrderServiceServicer_to_server(OrderService(), server)
    listen_addr = "127.0.0.1:50051"
    server.add_insecure_port(listen_addr)
    print(f"gRPC 서버 실행 중: {listen_addr}")
    await server.start()
    await server.wait_for_termination()


if __name__ == "__main__":
    asyncio.run(serve())
```

### 클라이언트 구현 (`grpc_client.py`)

```python
import asyncio
import grpc

import order_pb2
import order_pb2_grpc


async def main() -> None:
    # 채널(Channel)은 HTTP/2 연결 풀과 멀티플렉싱을 관리하므로 재사용해야 한다.
    async with grpc.aio.insecure_channel("127.0.0.1:50051") as channel:
        stub = order_pb2_grpc.OrderServiceStub(channel)

        # 1. Unary RPC + 데드라인(timeout) + 메타데이터 전송
        try:
            order = await stub.GetOrder(
                order_pb2.GetOrderRequest(order_id="ORD-1001"),
                timeout=2.0,
                metadata=[("x-trace-id", "trace-abc-123")],
            )
            print("주문 조회:", order.order_id, order_pb2.OrderStatus.Name(order.status))
        except grpc.aio.AioRpcError as err:
            print(f"RPC 실패: code={err.code()} details={err.details()}")

        # 2. Server Streaming RPC
        print("--- 상태 변경 스트림 ---")
        stream = stub.WatchOrderStatus(
            order_pb2.WatchOrderRequest(order_id="ORD-1001"),
            timeout=5.0,
        )
        async for event in stream:
            print("상태 업데이트:", order_pb2.OrderStatus.Name(event.status))


if __name__ == "__main__":
    asyncio.run(main())
```

실행 결과 예시:

```text
주문 조회: ORD-1001 ORDER_STATUS_PAID
--- 상태 변경 스트림 ---
상태 업데이트: ORDER_STATUS_PENDING
상태 업데이트: ORDER_STATUS_PAID
상태 업데이트: ORDER_STATUS_SHIPPED
```

> [!WARNING]
> **채널을 요청마다 새로 만들지 말 것**: gRPC `Channel`은 HTTP/2 단일 연결과 스트림 멀티플렉싱을 내부에서 관리한다. 매 호출마다 채널을 생성·종료하면 TCP/TLS 핸드셰이크 비용이 폭증해 REST보다 오히려 느려질 수 있다. 애플리케이션 수명 동안 채널을 재사용하라.

---

## 15.5 실무 운영 시 반드시 챙겨야 할 설계 포인트

1. **L4 로드밸런싱의 함정**: HTTP/2는 모든 RPC를 **단일 TCP 연결**에 다중화한다. 따라서 L4(TCP) 로드밸런서만 두면 클라이언트가 한 서버 인스턴스에만 끝없이 연결되어 트래픽이 쏠린다. 반드시 **L7(HTTP/2 인식) 로드밸런서(Envoy, Nginx, ALB HTTP/2, Kubernetes + Istio)**를 쓰거나 클라이언트 사이드 로드밸런싱(`MAX_CONNECTION_AGE` 설정과 함께)을 적용해야 한다.
2. **항상 데드라인(`timeout`) 설정**: 호출 체인(A → B → C)에서 타임아웃이 없으면 하위 서비스 지연이 연쇄 고장(Cascading Failure)으로 번진다. gRPC는 상위 서비스에서 설정한 `grpc-timeout` 남은 시간을 하위 호출로 자동 전파한다.
3. **Keepalive 핑**: 방화벽이나 NAT가 유휴 HTTP/2 연결을 조용히 끊어 버리는 것을 막고 죽은 백엔드를 빨리 감지하기 위해 `grpc.keepalive_time_ms` 등의 옵션을 적절히 설정한다.
4. **인터셉터(Interceptor)로 횡단 관심사 분리**: 인증 토큰 검증, 구조화 로깅, 분산 추적(`traceparent`), Prometheus 메트릭 수집은 각 RPC 핸들러에 중복 작성하지 말고 **서버/클라이언트 인터셉터**에 집중시킨다.
5. **디버깅 도구**: 운영이 아닌 개발·스테이징 환경에서 `gRPC Server Reflection`을 켜 두면 `.proto` 파일 없이도 `grpcurl -plaintext localhost:50051 list`처럼 즉시 서비스를 탐색하고 호출할 수 있다.

---

## 요약

- **gRPC**는 **HTTP/2 멀티플렉싱 + Protobuf 바이너리 직렬화**를 결합해 강력한 스키마 계약, 작은 페이로드, 4가지 통신 패턴(Unary, Server/Client/Bidirectional Streaming)을 제공한다.
- **Protobuf**는 필드 이름 대신 번호·와이어 타입·Varint·기본값 생략으로 데이터를 압축하며, 필드 번호 재사용 금지와 `reserved` 선언으로 안전한 스키마 진화를 보장한다.
- gRPC는 5바이트 길이 접두사 프레이밍과 **HTTP/2 Trailers(`grpc-status`)**로 상태를 전달하므로, 중간 프록시가 HTTP/2 Trailers를 보존해야 한다.
- 실무에서는 **Channel 재사용**, **L7 로드밸런싱**, **데드라인 전파**, **Keepalive**, **인터셉터 기반 관측성**을 기본으로 설계한다.

## 연습문제

1. Protobuf에서 기존 필드를 삭제할 때 `reserved`를 선언하지 않고 나중에 같은 필드 번호를 다른 의미의 새 필드에 재사용하면 구버전·신버전 서비스 사이에 어떤 장애가 발생하는지 설명하라.
2. gRPC 클라이언트에서 요청마다 `insecure_channel()`을 열고 닫는 코드와 하나의 채널을 재사용하는 코드를 작성해 Unary RPC 500회 호출의 소요 시간을 비교해 보자.
3. 위 `OrderService`에 `INVALID_ARGUMENT`와 `UNAVAILABLE` 오류가 각각 발생했을 때 클라이언트가 어떤 오류에만 재시도해야 하는지 이유와 함께 정리하라.
4. Kubernetes 환경에서 gRPC 서비스 앞에 일반 L4 ClusterIP `Service`를 두었을 때 트래픽이 특정 Pod에만 몰리는 이유를 HTTP/2 연결 특성과 연결 지어 설명하고, 해결 방법 두 가지를 제시하라.

[◀ 이전: 14장. WebSocket과 SSE 장기 연결](ch14-WebSocket과SSE_장기연결.md) | [📖 목차](00-목차.md) | [다음: 16장. 프록시, 로드밸런서와 네트워크 보안 ▶](ch16-프록시_로드밸런서와네트워크보안.md)
