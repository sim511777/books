# 1장. Spring Boot 소개와 개발 환경 설정

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. IoC 컨테이너와 DI 원리 ▶](ch02-IoC컨테이너와DI원리.md)

---

Spring Boot는 복잡한 Spring 프레임워크 설정을 **관례 기반 자동 구성(Convention over Configuration)**으로 단순화하여, 개발자가 비즈니스 로직에 집중할 수 있도록 돕는 애플리케이션 프레임워크입니다. 이 장에서는 **Spring Boot 3.3+**, **Java 21**, **Gradle Kotlin DSL** 환경에서 첫 프로젝트를 생성하고, 자동 구성의 동작 원리와 실무 표준 계층형 아키텍처를 살펴봅니다.

## 1.1 왜 Spring Boot 3.3+와 Java 21인가?

Spring Boot 3.x는 Jakarta EE 10 기반(`jakarta.*` 패키지)으로 전환되며 현대적인 JVM 백엔드의 표준이 되었습니다. 특히 **Spring Boot 3.3+**와 **Java 21 LTS** 조합은 실무에서 다음과 같은 명확한 이점을 제공합니다.

| 항목 | 주요 특징 | 실무적 장점 |
| --- | --- | --- |
| **Java 21 LTS** | `record`, 패턴 매칭, Sealed Class, Virtual Threads | 불변 DTO 간결화, I/O 집약적 워크로드 처리량 향상 |
| **Spring Boot 3.3+** | 자동 구성 개선, SBOM 지원, CDS 지원, 가상 스레드 통합 | 빠른 기동 시간, 개선된 관측 가능성, 안정적인 운영 |
| **Gradle Kotlin DSL** | 타입 안전한 `build.gradle.kts`, 자동완성 지원 | 빌드 스크립트 유지보수성 및 IDE 지원 강화 |
| **내장 서블릿 컨테이너** | Tomcat 10.1 기본 내장 (실행 가능한 JAR) | 별도 WAS 설치 없이 일관된 배포·실행 환경 확보 |

> [!NOTE]
> Spring Boot 3.x에서는 기존 `javax.servlet.*`, `javax.persistence.*`, `javax.validation.*` 패키지가 모두 `jakarta.*`로 변경되었습니다. 외부 라이브러리를 추가할 때 Spring Boot 3.x(Spring Framework 6.x) 호환 여부를 반드시 확인하세요.

## 1.2 개발 환경 준비 및 프로젝트 생성

### JDK 21 설치 확인

터미널에서 Java 21이 정상적으로 설치되어 있는지 확인합니다.

```bash
java -version
```

```text
openjdk version "21.0.5" 2024-10-15 LTS
OpenJDK Runtime Environment Temurin-21.0.5+11 (build 21.0.5+11-LTS)
OpenJDK 64-Bit Server VM Temurin-21.0.5+11 (build 21.0.5+11-LTS, mixed mode, sharing)
```

### Spring Initializr로 프로젝트 생성

[start.spring.io](https://start.spring.io)에서 아래 옵션으로 프로젝트를 생성하거나, Gradle 프로젝트를 직접 구성합니다.

- **Project**: Gradle - Kotlin
- **Language**: Java
- **Spring Boot**: 3.3.x (최신 패치 버전)
- **Packaging**: Jar
- **Java**: 21
- **Dependencies**: Spring Web, Spring Boot DevTools, Validation, Spring Boot Actuator

생성된 `build.gradle.kts`의 핵심 구조는 다음과 같습니다.

```kotlin
plugins {
    java
    id("org.springframework.boot") version "3.3.5"
    id("io.spring.dependency-management") version "1.1.6"
}

group = "com.example"
version = "0.0.1-SNAPSHOT"

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

repositories {
    mavenCentral()
}

dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-validation")
    implementation("org.springframework.boot:spring-boot-starter-actuator")
    developmentOnly("org.springframework.boot:spring-boot-devtools")
    testImplementation("org.springframework.boot:spring-boot-starter-test")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

tasks.withType<Test> {
    useJUnitPlatform()
}
```

### 의존성 스타터(Starter)의 역할

`spring-boot-starter-web` 하나만 선언하면 Tomcat, Spring MVC, Jackson(JSON 직렬화), 로깅(SLF4J + Logback) 등 서로 호환되는 버전의 라이브러리 묶음이 자동으로 포함됩니다. `io.spring.dependency-management` 플러그인이 Spring Boot의 BOM(Bill of Materials)을 기준으로 버전을 일괄 관리하므로, 대부분의 스타터 의존성에는 버전을 직접 적지 않아도 됩니다.

## 1.3 진입점 클래스와 자동 구성(Auto-Configuration) 원리

Spring Boot 애플리케이션의 시작점은 `@SpringBootApplication` 애노테이션이 붙은 메인 클래스입니다.

```java
package com.example.order;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class OrderApplication {

    public static void main(String[] args) {
        SpringApplication.run(OrderApplication.class, args);
    }
}
```

`@SpringBootApplication`은 다음 세 가지 애노테이션을 하나로 합친 메타 애노테이션입니다.

1. **`@SpringBootConfiguration`**: 이 클래스가 Spring 설정 클래스(`@Configuration`)임을 선언합니다.
2. **`@ComponentScan`**: 현재 패키지와 하위 패키지를 스캔하여 `@Component`, `@Service`, `@Repository`, `@RestController` 등을 빈으로 등록합니다.
3. **`@EnableAutoConfiguration`**: 클래스패스에 존재하는 라이브러리와 설정 값을 분석해 필요한 빈을 자동으로 구성합니다.

### 자동 구성 동작 과정

Spring Boot 3.x는 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 파일에 정의된 자동 구성 후보 목록을 읽어 들인 뒤, `@Conditional*` 애노테이션으로 실제 등록 여부를 결정합니다.

- `@ConditionalOnClass`: 특정 클래스가 클래스패스에 있을 때만 활성화
- `@ConditionalOnMissingBean`: 개발자가 직접 같은 타입의 빈을 등록하지 않았을 때만 기본 빈 등록
- `@ConditionalOnProperty`: 특정 설정 프로퍼티 값이 일치할 때만 활성화

어떤 자동 구성이 적용되었고 제외되었는지 확인하려면 실행 시 `--debug` 옵션을 전달하면 됩니다.

```bash
./gradlew bootRun --args='--debug'
```

```text
============================
CONDITIONS EVALUATION REPORT
============================

Positive matches:
-----------------
   DispatcherServletAutoConfiguration matched:
      - @ConditionalOnClass found required class 'org.springframework.web.servlet.DispatcherServlet' (OnClassCondition)
      - found 'session' scope (OnWebApplicationCondition)
```

## 1.4 첫 실행과 내장 서버 확인

애플리케이션을 빌드하고 실행하는 기본 Gradle 명령어는 다음과 같습니다.

```bash
# 컴파일 + 테스트 + 실행 가능한 JAR 빌드
./gradlew build

# 개발 모드 실행
./gradlew bootRun
```

정상 기동되면 콘솔에 다음과 유사한 로그가 출력됩니다.

```text
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/

 :: Spring Boot ::                (v3.3.5)

INFO ... c.e.order.OrderApplication   : Starting OrderApplication using Java 21.0.5
INFO ... o.s.b.w.e.tomcat.TomcatWebServer : Tomcat initialized with port 8080 (http)
INFO ... c.e.order.OrderApplication   : Started OrderApplication in 1.184 seconds
```

`http://localhost:8080/actuator/health`에 접속하면 애플리케이션 상태를 확인할 수 있습니다.

```json
{
  "status": "UP"
}
```

## 1.5 실무 계층형 아키텍처와 패키지 구조

웹 백엔드 애플리케이션은 관심사를 분리하여 변경에 강한 구조를 유지해야 합니다. 가장 널리 쓰이는 계층형 아키텍처(Layered Architecture)는 다음과 같이 구성합니다.

- **Presentation 계층 (`controller`, `dto`)**: HTTP 요청 파싱, 입력 검증, 응답 직렬화
- **Business / Service 계층 (`service`)**: 유스케이스 조율, 비즈니스 규칙 실행, 트랜잭션 경계 관리
- **Persistence 계층 (`repository`, `domain`/`entity`)**: 데이터베이스 조회·저장, 도메인 모델 표현

실무에서는 계층별 패키지(`controller/`, `service/`, `repository/`)보다 **도메인별 패키지 구조**를 권장합니다.

```text
src/main/java/com/example/order/
├── OrderApplication.java
├── global/                    # 공통 설정, 예외 처리, 보안
│   ├── config/
│   └── error/
├── member/                    # 회원 도메인
│   ├── controller/
│   ├── service/
│   ├── repository/
│   ├── domain/
│   └── dto/
└── order/                     # 주문 도메인
    ├── controller/
    ├── service/
    ├── repository/
    ├── domain/
    └── dto/
```

도메인별 구조는 기능이 커져도 관련 파일이 한 곳에 모여 있어 탐색 비용이 낮고, 추후 모듈 분리나 마이크로서비스 전환 시에도 유리합니다.

## 1.6 베스트 프랙티스와 흔한 실수

### 베스트 프랙티스
- `@SpringBootApplication` 메인 클래스는 항상 최상위 루트 패키지(`com.example.order`)에 배치하여 컴포넌트 스캔 누락을 방지합니다.
- `build.gradle.kts`에 `toolchain`을 명시하여 팀원과 CI 환경 모두 동일한 Java 21로 빌드되도록 고정합니다.
- `application.yml`을 기본 설정 파일로 사용하여 계층 구조를 명확히 표현합니다.

### 흔한 실수
- **메인 클래스를 하위 패키지에 배치**: `com.example.order.app`에 메인 클래스를 두면 형제 패키지(`com.example.order.member`)의 빈이 스캔되지 않아 `NoSuchBeanDefinitionException`이 발생합니다.
- **불필요한 스타터 남발**: 사용하지 않는 DB나 보안 스타터를 미리 추가하면 자동 구성이 실행되어 기동 실패(예: `DataSource` URL 미설정 오류)를 유발합니다.
- **`javax.*` 임포트 혼용**: Spring Boot 3.3+ 환경에서는 반드시 `jakarta.*`를 사용해야 합니다.

---

## 요약

- Spring Boot 3.3+와 Java 21, Gradle Kotlin DSL 조합은 현대적인 Java 백엔드 개발의 표준 기반입니다.
- `@SpringBootApplication`은 설정, 컴포넌트 스캔, 자동 구성을 통합하며 `@Conditional*` 조건으로 필요한 빈만 안전하게 등록합니다.
- 실무에서는 Controller–Service–Repository 계층 책임을 명확히 분리하고, 도메인별 패키지 구조를 우선 고려합니다.

## 연습문제

1. `spring-boot-starter-web`이 제공하는 주요 라이브러리 3가지를 나열하고, 각각의 역할을 한 줄로 설명해 보세요.
2. `./gradlew bootRun --args='--debug'`를 실행하여 `Conditions Evaluation Report`에서 `DispatcherServletAutoConfiguration`이 활성화된 조건을 찾아보세요.
3. 주문 서비스(`order`), 상품 서비스(`product`), 결제 서비스(`payment`)를 추가한다고 가정하고 도메인별 패키지 트리 구조를 설계해 보세요.
4. `build.gradle.kts`에서 `java.toolchain` 설정을 빼면 여러 JDK가 설치된 개발 환경에서 어떤 문제가 발생할 수 있는지 정리해 보세요.

---

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. IoC 컨테이너와 DI 원리 ▶](ch02-IoC컨테이너와DI원리.md)
