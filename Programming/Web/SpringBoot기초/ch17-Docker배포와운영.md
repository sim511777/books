# 17장. Docker 배포와 운영

[◀ 이전: 16장. Actuator와 관측 가능성](ch16-Actuator와관측가능성.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 주문 API ▶](ch18-실전프로젝트_주문API.md)

---

로컬에서 `java -jar app.jar`로 실행하는 것과 컨테이너 환경에서 안전하고 빠르게 배포·운영하는 것은 다릅니다. 100MB가 넘는 단일 Fat JAR을 매번 통째로 Docker 이미지 레이어에 올리면 배포가 느려지고, 컨테이너 메모리 제한(cgroup)을 제대로 고려하지 않으면 갑작스러운 `OOMKilled`로 서비스가 종료될 수 있습니다.

이 장에서는 **Spring Boot 3.4 + Java 21** 환경에 최적화된 멀티 스테이지 계층형 JAR(Layered JAR) `Dockerfile` 작성법, JVM 컨테이너 메모리 튜닝, Java 21 **Virtual Threads** 적용 전략, 그리고 무중단 배포의 핵심인 **Graceful Shutdown** 설정을 다룹니다.

---

## 17.1 Layered JAR와 멀티 스테이지 Dockerfile

Spring Boot의 실행 가능한 JAR(Fat JAR)은 수십 MB의 외부 의존성 라이브러리와 수백 KB에 불과한 애플리케이션 코드가 한 파일에 묶여 있습니다. 코드 한 줄만 고쳐도 이미지 전체 레이어를 다시 빌드하고 푸시해야 하는 비효율이 생깁니다.

**Layered JAR** 방식을 사용하면 변경 빈도가 낮은 의존성(`dependencies`)과 자주 바뀌는 애플리케이션 코드(`application`)를 서로 다른 Docker 레이어로 분리할 수 있습니다. Docker 빌드 캐시 덕분에 두 번째 빌드부터는 수백 KB 레이어만 전송하면 됩니다.

```mermaid
flowchart TB
    subgraph Stage1["Stage 1: Build (JDK 21)"]
        Src["소스 코드 + Gradle"] --> BootJar["bootJar 빌드<br/>(app.jar)"]
    end

    subgraph Stage2["Stage 2: Extract (jarmode=tools)"]
        BootJar --> Extract["layers 추출<br/>1. dependencies<br/>2. spring-boot-loader<br/>3. snapshot-dependencies<br/>4. application"]
    end

    subgraph Stage3["Stage 3: Runtime (JRE 21 Slim, Non-Root)"]
        Extract --> L1["COPY dependencies/"]
        L1 --> L2["COPY spring-boot-loader/"]
        L2 --> L3["COPY snapshot-dependencies/"]
        L3 --> L4["COPY application/"]
        L4 --> Run["java -jar app.jar"]
    end
```

### Spring Boot 3.3+ `jarmode=tools` 기반 Dockerfile

Spring Boot 3.3부터는 기존 `layertools` 대신 더욱 직관적인 `-Djarmode=tools` 옵션을 권장합니다.

```dockerfile
# syntax=docker/dockerfile:1.7

# ---- Stage 1: Gradle 빌드 ----
FROM eclipse-temurin:21-jdk-jammy AS builder
WORKDIR /workspace

# 의존성 캐시 활용을 위해 설정 파일 먼저 복사
COPY gradlew gradlew.bat settings.gradle.kts build.gradle.kts ./
COPY gradle gradle
RUN chmod +x gradlew && ./gradlew dependencies --no-daemon

# 실제 소스 코드 복사 후 빌드
COPY src src
RUN ./gradlew bootJar --no-daemon -x test

# JAR 레이어 추출 (Spring Boot 3.3+ jarmode=tools)
RUN java -Djarmode=tools -jar build/libs/*.jar extract --layers --destination extracted

# ---- Stage 2: 경량 런타임 이미지 ----
FROM eclipse-temurin:21-jre-jammy AS runtime
WORKDIR /app

# 보안을 위한 비루트(non-root) 사용자 생성
RUN groupadd --system spring && useradd --system --gid spring spring

# 변경 빈도가 낮은 순서대로 COPY (Docker 레이어 캐시 극대화)
COPY --from=builder --chown=spring:spring /workspace/extracted/dependencies/ ./
COPY --from=builder --chown=spring:spring /workspace/extracted/spring-boot-loader/ ./
COPY --from=builder --chown=spring:spring /workspace/extracted/snapshot-dependencies/ ./
COPY --from=builder --chown=spring:spring /workspace/extracted/application/ ./

USER spring:spring

ENV TZ=Asia/Seoul \
    JAVA_TOOL_OPTIONS="-XX:+UseContainerSupport -XX:MaxRAMPercentage=75.0 -XX:InitialRAMPercentage=50.0 -XX:+ExitOnOutOfMemoryError"

EXPOSE 8080 8081

# exec 형식으로 실행해야 SIGTERM 신호를 JVM이 직접 수신함
ENTRYPOINT ["java", "org.springframework.boot.loader.launch.JarLauncher"]
```

> [!IMPORTANT]
> `ENTRYPOINT`는 반드시 셸 형식(`ENTRYPOINT java ...`)이 아닌 **exec 형식(`ENTRYPOINT ["java", ...]`)**으로 작성해야 합니다. 셸 형식으로 실행하면 PID 1이 `/bin/sh`가 되어 Kubernetes/Docker가 보내는 `SIGTERM` 종료 신호가 JVM으로 전달되지 않아 Graceful Shutdown이 동작하지 않습니다.

### `.dockerignore` 작성

불필요한 빌드 산출물, Git 이력, 로컬 환경 파일이 Docker 빌드 컨텍스트에 포함되지 않도록 `.dockerignore`를 프로젝트 루트에 둡니다.

```text
.git
.gitignore
.gradle
build
out
*.md
.env
.env.*
docker-compose*.yml
compose.yaml
```

### 빌드 및 이미지 크기 확인

```bash
docker build -t order-service:1.0.0 .
docker images order-service:1.0.0
```

```text
REPOSITORY      TAG     IMAGE ID       CREATED          SIZE
order-service   1.0.0   a4f9c2d1e8b0   12 seconds ago   312MB
```

JRE 기반 런타임 이미지를 사용하면 JDK 전체를 담았을 때(500~600MB)보다 훨씬 가볍고 공격 표면(attack surface)도 줄어듭니다.

---

## 17.2 JVM 컨테이너 메모리 플래그 튜닝

컨테이너의 메모리 한도(예: `1GiB`)가 곧 Java 힙(`-Xmx`)의 크기는 아닙니다. JVM 프로세스는 힙 외에도 **비힙(Non-Heap) 메모리**를 함께 사용합니다.

- **Heap**: 객체 인스턴스, 컬렉션 등 애플리케이션 데이터 (`-Xmx`)
- **Metaspace**: 로드된 클래스 메타데이터 (Spring Boot + JPA는 클래스 수가 많음)
- **Thread Stacks**: 플랫폼 스레드 1개당 기본 약 1MB (`-Xss`)
- **Direct Buffer / Off-Heap**: Netty, NIO, JDBC 드라이버, 압축 버퍼 등
- **Code Cache / GC Overhead**: JIT 컴파일 코드 및 GC 자료구조

```text
┌──────────────────────────────────────────────────────────┐
│                 Container Limit: 1024 MB                 │
│  ┌────────────────────────────────────┐ ┌─────────────┐  │
│  │        Java Heap (Max 75%)         │ │ Non-Heap    │  │
│  │             ~768 MB                │ │  ~256 MB    │  │
│  │   (Eden / Survivor / Tenured)      │ │ Metaspace   │  │
│  └────────────────────────────────────┘ │ Stacks/NIO  │  │
│                                         └─────────────┘  │
└──────────────────────────────────────────────────────────┘
```

### 주요 컨테이너 JVM 플래그

| 플래그 | 설명 | 실무 권장값 |
| --- | --- | --- |
| `-XX:+UseContainerSupport` | cgroup 메모리/CPU 한도를 자동 인식 (JDK 11+ 기본 활성) | 활성 유지 |
| `-XX:MaxRAMPercentage=75.0` | 컨테이너 한도 대비 최대 힙 비율 | 50.0~75.0 (소형 컨테이너는 60% 이하 권장) |
| `-XX:InitialRAMPercentage=50.0` | 시작 시 초기 힙 비율 (초기 GC 횟수 감소) | 50.0 또는 `MaxRAMPercentage`와 동일 |
| `-XX:MaxMetaspaceSize=256m` | Metaspace 상한 고정 (메타스페이스 누수 조기 탐지) | 192m~384m |
| `-XX:+ExitOnOutOfMemoryError` | `OutOfMemoryError` 발생 시 좀비 상태로 남지 않고 즉시 종료해 재시작 유도 | 활성 권장 |
| `-XX:+UseG1GC` | 기본 GC(G1GC). 대용량 힙/저지연 시 ZGC(`-XX:+UseZGC -XX:+ZGenerational`) 검토 | G1GC 기본 |

### 실행 시 메모리 제한 테스트

```bash
docker run -d --name order-api \
  --memory="1g" \
  --cpus="2" \
  -p 8080:8080 -p 8081:8081 \
  -e SPRING_PROFILES_ACTIVE=prod \
  -e JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=70.0 -XX:InitialRAMPercentage=70.0 -XX:MaxMetaspaceSize=256m -XX:+ExitOnOutOfMemoryError" \
  order-service:1.0.0
```

> [!TIP]
> 512MB 이하의 소형 컨테이너에서는 `MaxRAMPercentage=75.0`을 주면 남은 128MB로 Metaspace·스레드·OS 오버헤드를 감당하지 못해 Linux OOM Killer에 의해 강제 종료(`exit code 137`)될 수 있습니다. 컨테이너 메모리가 작을수록 비율을 `50.0~60.0`으로 낮추고 충분한 여유 공간을 확보하세요.

---

## 17.3 Java 21 Virtual Threads 설정과 주의점

Spring Boot 3.2부터는 **Java 21 Virtual Threads(가상 스레드)**를 단 한 줄의 설정으로 활성화할 수 있습니다.

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

이 설정을 켜면 Spring Boot는 다음 컴포넌트에 자동으로 가상 스레드를 적용합니다.

- 내장 웹 서버(Tomcat, Jetty)의 요청 처리 스레드
- `@Async`, `@Scheduled` 등에 사용되는 `TaskExecutor` / `TaskScheduler`
- Spring Kafka, RabbitMQ 리스너 등의 스레드

### 플랫폼 스레드 vs 가상 스레드

- **플랫폼 스레드(Platform Thread)**: OS 스레드와 1:1 매핑됩니다. 기본 스레드 풀(Tomcat 200개)이 I/O 대기로 가득 차면 추가 요청이 큐에서 대기합니다.
- **가상 스레드(Virtual Thread)**: JVM이 관리하는 경량 스레드로 수천~수만 개를 저렴하게 생성할 수 있습니다. DB 조회나 외부 HTTP 호출 같은 **블로킹 I/O**가 발생하면 캐리어(Carrier) OS 스레드에서 언마운트(unmount)되어 다른 가상 스레드가 CPU를 사용합니다.

### 운영 시 반드시 확인할 사항

1. **DB 커넥션 풀(HikariCP)이 새로운 병목이 됩니다**: 요청 처리 스레드가 수천 개로 늘어도 PostgreSQL 커넥션 풀 크기가 20개라면 동시에 DB에 접근할 수 있는 요청은 20개뿐입니다. `spring.datasource.hikari.maximum-pool-size`와 `connection-timeout`을 부하 테스트 기반으로 산정하세요.
2. **Thread Pinning 점검**: Java 21에서는 `synchronized` 블록 내부에서 블로킹 I/O를 수행하면 가상 스레드가 캐리어 스레드에 고정(pinning)됩니다. 개발/스테이징 환경에서 다음 JVM 플래그로 피닝 여부를 탐지하세요.

```text
-Djdk.tracePinnedThreads=short
```

> [!NOTE]
> CPU 집약적인 연산(이미지 인코딩, 대용량 암호화 등)은 가상 스레드를 사용해도 빨라지지 않습니다. 가상 스레드는 외부 API 호출, DB 쿼리 등 **I/O 대기 시간이 긴 웹 백엔드 워크로드**에서 가장 큰 효과를 발휘합니다.

---

## 17.4 Graceful Shutdown (우아한 종료)

배포 시 컨테이너를 강제로 끊어 버리면(`SIGKILL`) 진행 중이던 주문·결제 요청이 중간에 실패해 502 에러가 발생하거나 데이터 불일치가 생길 수 있습니다. **Graceful Shutdown**은 종료 신호(`SIGTERM`)를 받았을 때 다음 순서로 안전하게 종료하는 메커니즘입니다.

```mermaid
sequenceDiagram
    participant K8s as Kubernetes / Docker
    participant LB as Load Balancer
    participant App as Spring Boot App

    K8s->>App: SIGTERM 전송
    Note over App: 1. 신규 요청 수신 중단
    K8s->>LB: 엔드포인트 제거 (preStop 대기)
    Note over App: 2. 진행 중인 요청 처리 완료 대기<br/>(최대 timeout-per-shutdown-phase)
    App-->>App: 진행 중 트랜잭션 정상 커밋
    App->>App: 3. DB 커넥션 풀 등 리소스 정리
    App-->>K8s: Exit code 0 정상 종료
```

### Spring Boot 설정

```yaml
server:
  shutdown: graceful # 기본값은 immediate (운영에서는 반드시 graceful)

spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s # 진행 중 요청을 기다릴 최대 시간
```

### Kubernetes `preStop` 훅과의 연계

Kubernetes에서는 `SIGTERM`이 전송되는 시점과 kube-proxy/Ingress가 해당 파드를 라우팅 테이블에서 제거하는 시점 사이에 짧은 지연(수 초)이 존재할 수 있습니다. 이를 방지하기 위해 `preStop`으로 짧은 대기 시간을 주고, `terminationGracePeriodSeconds`를 Spring Boot 종료 타임아웃보다 넉넉하게 설정합니다.

```yaml
spec:
  terminationGracePeriodSeconds: 45 # preStop(5s) + shutdown timeout(30s) + 여유(10s)
  containers:
    - name: order-service
      image: order-service:1.0.0
      ports:
        - containerPort: 8080
        - containerPort: 8081
      lifecycle:
        preStop:
          exec:
            command: ["sh", "-c", "sleep 5"]
      readinessProbe:
        httpGet:
          path: /actuator/health/readiness
          port: 8081
        initialDelaySeconds: 10
        periodSeconds: 5
      livenessProbe:
        httpGet:
          path: /actuator/health/liveness
          port: 8081
        initialDelaySeconds: 20
        periodSeconds: 10
      resources:
        requests:
          memory: "768Mi"
          cpu: "500m"
        limits:
          memory: "1Gi"
          cpu: "1000m"
```

### Docker Compose에서의 헬스 체크

로컬이나 단일 서버 Docker 환경에서는 `HEALTHCHECK` 또는 Compose의 `healthcheck`를 사용해 앱이 완전히 기동된 뒤 의존 서비스와 연동되도록 구성합니다.

```yaml
services:
  order-service:
    image: order-service:1.0.0
    stop_grace_period: 35s
    healthcheck:
      test: ["CMD-SHELL", "curl -fsS http://localhost:8081/actuator/health/readiness || exit 1"]
      interval: 10s
      timeout: 3s
      retries: 5
      start_period: 20s
```

---

## 17.5 실무 베스트 프랙티스와 흔한 실수

### 베스트 프랙티스

1. **비루트(Non-root) 실행**: 컨테이너 탈출 취약점에 대비해 전용 사용자(`spring`)로 프로세스를 실행합니다.
2. **시크릿 분리**: DB 비밀번호나 JWT 서명 키는 `Dockerfile`의 `ENV`나 이미지 내부에 포함하지 말고, 런타임 환경 변수나 Secret Manager로 주입합니다.
3. **고정 태그 사용**: 운영 배포에는 `latest` 대신 Git 커밋 SHA나 시맨틱 버전(`1.0.0`) 태그를 사용해야 장애 시 즉시 롤백할 수 있습니다.

### 흔한 실수

- **`CMD java -jar ...` 셸 형식 사용**: PID 1이 셸이 되어 `SIGTERM`이 JVM에 도달하지 않고, 타임아웃 뒤 `SIGKILL`로 강제 종료됩니다.
- **`MaxRAMPercentage` 과다 설정**: 컨테이너 한도의 80~90%를 힙으로 할당해 `exit code 137` (`OOMKilled`)을 반복해서 겪습니다.
- **Virtual Threads 활성화 후 `synchronized` 방치**: 오래된 JDBC 드라이버나 커스텀 락이 캐리어 스레드를 피닝시켜 성능이 오히려 떨어집니다.
- **종료 타임아웃 불일치**: Spring Boot의 `timeout-per-shutdown-phase`는 `30s`인데 Kubernetes의 `terminationGracePeriodSeconds`를 기본값(`30s`)으로 두면 `preStop` 대기 시간만큼 잘려 요청이 중간에 끊깁니다.

---

## 요약

- Spring Boot 3.3+의 `-Djarmode=tools`와 멀티 스테이지 `Dockerfile`로 의존성과 애플리케이션 코드를 분리하면 Docker 빌드 캐시 효율과 보안(non-root, JRE 이미지)을 모두 확보할 수 있습니다.
- 컨테이너 환경에서는 힙 외에 Metaspace, 스택, Off-Heap 메모리를 고려해 `-XX:MaxRAMPercentage=70.0~75.0`, `-XX:+ExitOnOutOfMemoryError` 등을 설정해야 합니다.
- `spring.threads.virtual.enabled=true`로 Java 21 가상 스레드를 쉽게 활성화할 수 있으며, HikariCP 풀 크기와 thread pinning 여부를 함께 점검해야 합니다.
- 무중단 배포를 위해서는 `server.shutdown=graceful`, `exec` 형식 `ENTRYPOINT`, 그리고 오케스트레이터의 `terminationGracePeriodSeconds`·`preStop` 훅을 세트로 구성해야 합니다.

---

## 연습문제

1. 본인의 Spring Boot 프로젝트에 `jarmode=tools` 멀티 스테이지 `Dockerfile`과 `.dockerignore`를 작성하고, 컨트롤러 코드 한 줄을 수정한 뒤 재빌드할 때 `dependencies/` 레이어가 `CACHED`로 처리되는지 확인해 보세요.
2. `--memory="512m"`로 제한한 컨테이너에서 `-XX:MaxRAMPercentage=60.0`을 주고 기동한 뒤, `docker stats`로 실제 메모리 사용량과 JVM 힙 설정(`java -XX:+PrintFlagsFinal -version | grep MaxHeapSize`)을 비교해 보세요.
3. `Thread.sleep(3000)`을 호출하는 느린 API 엔드포인트를 만들고, `server.shutdown=graceful` 설정 유무에 따라 요청 처리 도중 `docker stop`을 실행했을 때 응답 결과가 어떻게 달라지는지 실험해 보세요.
4. `spring.threads.virtual.enabled=true`를 활성화한 상태에서 `-Djdk.tracePinnedThreads=short` 옵션을 넣고 요청을 보내 로그에 현재 스레드 이름(`virtual-...`)이 정상 표시되는지 확인해 보세요.

---

[◀ 이전: 16장. Actuator와 관측 가능성](ch16-Actuator와관측가능성.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 주문 API ▶](ch18-실전프로젝트_주문API.md)
