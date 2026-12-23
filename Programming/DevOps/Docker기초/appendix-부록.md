# 부록. Docker 빠른 참조 가이드

[◀ 이전: 18장. 실전 프로젝트: 풀스택 배포](ch18-실전프로젝트_풀스택배포.md) | [📖 목차](00-목차.md)

실무에서 자주 찾는 **Docker CLI 명령어**, **Dockerfile 주요 지시어**, **Docker Compose v2 치트시트**, **자주 발생하는 오류 트러블슈팅**, **공식 참고 자료**를 한곳에 모았다.

---

## A. Docker CLI 치트시트

현대 Docker CLI는 `<관리대상> <동작>` 형식(예: `docker container ls`, `docker image rm`)을 권장하며, 자주 쓰는 단축형(`docker ps`, `docker images`)도 함께 지원한다.

### 컨테이너 관리

| 명령어 | 설명 |
| --- | --- |
| `docker run -d --name app -p 8080:80 nginx` | 백그라운드 실행, 이름 지정, 포트 매핑 |
| `docker run --rm -it alpine sh` | 종료 시 자동 삭제되는 대화형 셸 실행 |
| `docker ps` / `docker ps -a` | 실행 중 / 전체 컨테이너 목록 |
| `docker logs -f --tail 100 app` | 최근 100줄 로그 출력 및 실시간 추적 |
| `docker exec -it app sh` | 실행 중인 컨테이너 내부에 셸 접속 |
| `docker inspect app` | 컨테이너 상세 메타데이터(JSON) 조회 |
| `docker stats` | CPU·메모리·네트워크 실시간 사용량 |
| `docker stop app` / `docker kill app` | Graceful 종료(`SIGTERM`) / 강제 종료(`SIGKILL`) |
| `docker rm -f app` | 실행 중인 컨테이너 강제 삭제 |
| `docker container prune -f` | 중지된 컨테이너 일괄 삭제 |

### 이미지 및 Buildx 관리

| 명령어 | 설명 |
| --- | --- |
| `docker buildx build -t app:1.0 .` | BuildKit 기반 이미지 빌드 |
| `docker buildx build --platform linux/amd64,linux/arm64 -t org/app:1.0 --push .` | 멀티플랫폼 빌드 및 레지스트리 푸시 |
| `docker images` | 로컬 이미지 목록 조회 |
| `docker history --no-trunc app:1.0` | 레이어별 크기 및 생성 명령 확인 |
| `docker tag app:1.0 ghcr.io/org/app:1.0` | 레지스트리용 태그 부여 |
| `docker push ghcr.io/org/app:1.0` | 레지스트리에 이미지 업로드 |
| `docker pull ghcr.io/org/app:1.0` | 레지스트리에서 이미지 다운로드 |
| `docker image prune -a --filter "until=168h"` | 7일 이상 된 미사용 이미지 정리 |

### 네트워크 및 볼륨

| 명령어 | 설명 |
| --- | --- |
| `docker network create --internal backend` | 외부 통신이 차단된 내부 브리지 네트워크 생성 |
| `docker network ls` | 네트워크 목록 |
| `docker network inspect backend` | 연결된 컨테이너 및 서브넷 확인 |
| `docker volume create pgdata` | 명명된 볼륨(Named Volume) 생성 |
| `docker volume ls` | 볼륨 목록 |
| `docker volume inspect pgdata` | 볼륨 실제 마운트 경로 확인 |
| `docker system df` | 이미지·컨테이너·볼륨·빌드 캐시 디스크 사용량 |
| `docker builder prune -f` | BuildKit 빌드 캐시 정리 |

---

## B. Dockerfile 주요 지시어 요약

| 지시어 | 실행 시점 | 핵심 역할 및 주의사항 |
| --- | --- | --- |
| `FROM` | 빌드 | 베이스 이미지 지정. `AS builder`로 멀티스테이지 이름 부여 |
| `WORKDIR` | 빌드·런타임 | 작업 디렉터리 지정(없으면 자동 생성). `cd` 대신 사용 |
| `COPY` | 빌드 | 로컬 파일을 이미지에 복사. `--from=`, `--chown=` 옵션 자주 사용 |
| `ADD` | 빌드 | `COPY`와 유사하나 압축 자동 해제 등 암묵적 동작이 있어 일반 복사는 `COPY` 권장 |
| `RUN` | 빌드 | 새 레이어에서 명령 실행. `--mount=type=cache`, `--mount=type=secret` 지원 |
| `ENV` | 빌드·런타임 | 환경 변수 설정(최종 이미지에도 유지됨, 비밀번호 금지) |
| `ARG` | 빌드 | 빌드 시점 변수(`--build-arg`). 최종 실행 환경에는 안 남지만 히스토리에 노출될 수 있음 |
| `EXPOSE` | 메타데이터 | 컨테이너가 수신하는 포트 문서화(실제 공개는 `-p` 또는 Compose `ports`) |
| `USER` | 빌드·런타임 | 이후 명령과 프로세스를 실행할 사용자 지정(보안상 비루트 권장) |
| `VOLUME` | 런타임 | 익명 볼륨 마운트 지점 선언 |
| `HEALTHCHECK` | 런타임 | 컨테이너 정상 동작 여부를 주기적으로 검사 |
| `ENTRYPOINT` | 런타임 | 고정 실행 파일 지정(Exec JSON 배열 형식 권장) |
| `CMD` | 런타임 | 기본 인자 또는 기본 실행 명령. `docker run` 뒤 인자로 쉽게 덮어씀 |
| `STOPSIGNAL` | 런타임 | 컨테이너 중지 시 보낼 시그널(기본 `SIGTERM`) |

---

## C. Docker Compose v2 빠른 참조

v2에서는 하이픈 없는 **`docker compose`** 명령을 사용한다.

| 명령어 | 설명 |
| --- | --- |
| `docker compose config` | `.env` 치환 및 병합 결과를 검증·출력 |
| `docker compose up -d --build` | 이미지 빌드 후 백그라운드 기동 |
| `docker compose up -d --remove-orphans` | 정의에서 삭제된 이전 컨테이너 정리하며 기동 |
| `docker compose ps` | 서비스 상태 및 헬스체크 결과 확인 |
| `docker compose logs -f api` | 특정 서비스 로그 실시간 추적 |
| `docker compose exec -T postgres pg_dump ...` | 비대화형(cron/CI) 명령 실행 |
| `docker compose restart api` | 특정 서비스 재시작 |
| `docker compose pull` | 최신 이미지 내려받기 |
| `docker compose down` | 컨테이너·네트워크 제거 (볼륨은 유지) |
| `docker compose down -v` | 볼륨까지 포함해 전부 삭제(**데이터 손실 주의**) |

---

## D. 자주 발생하는 오류 트러블슈팅

### 1. `permission denied while trying to connect to the Docker daemon socket`
- **원인**: 현재 사용자가 `docker` 그룹에 없거나 소켓 권한이 없음(Linux).
- **해결**: `sudo usermod -aG docker $USER` 실행 후 **재로그인**(또는 `newgrp docker`).

### 2. `port is already allocated` / `address already in use`
- **원인**: 호스트의 같은 포트를 다른 컨테이너나 로컬 프로세스가 이미 사용 중.
- **해결**: `docker ps`로 충돌 컨테이너를 찾거나, 호스트 측 매핑 포트를 변경(`"8081:8080"`).

### 3. `exec /app/server: exec format error`
- **원인**: 이미지 아키텍처(`arm64` 등)와 실행 호스트(`amd64`)가 불일치.
- **해결**: `docker inspect --format '{{.Architecture}}' <이미지>`로 확인 후 `docker buildx build --platform linux/amd64,linux/arm64`로 다시 빌드.

### 4. 컨테이너가 `Exited (137)`로 종료됨
- **원인**: **OOM(Out Of Memory) Killer**가 메모리 제한 초과 프로세스를 `SIGKILL`(128+9=137)로 종료했거나, `docker stop` 유예 시간 초과.
- **해결**: `docker inspect <컨테이너> --format '{{.State.OOMKilled}}'`로 OOM 여부 확인 후 메모리 제한 조정 또는 앱 메모리 사용량 점검.

### 5. `the input device is not a TTY`
- **원인**: CI, cron, 파이프 등 비대화형 환경에서 `-it` 또는 `compose exec` 기본 TTY 할당을 사용함.
- **해결**: `docker run`에서 `-t`를 빼고, `docker compose exec`에는 `-T` 옵션을 추가한다.

### 6. Compose에서 `api`가 뜨자마자 DB 연결 실패
- **원인**: `depends_on: [postgres]`만 쓰면 프로세스 시작만 기다리고 준비 완료는 기다리지 않음.
- **해결**: `postgres`에 `healthcheck`(`pg_isready`)를 추가하고 `depends_on`에 `condition: service_healthy`를 지정한다.

### 7. Alpine 이미지에서 `no such file or directory` (바이너리 파일은 존재함)
- **원인**: `glibc`로 동적 링크된 바이너리를 `musl libc` 기반 Alpine에서 실행할 때 동적 로더를 찾지 못함.
- **해결**: `CGO_ENABLED=0` 정적 빌드를 사용하거나, `debian:bookworm-slim` / `distroless/cc`로 베이스 이미지를 교체한다.

---

## E. 추천 공식 문서 및 학습 자료

- **Docker 공식 문서**: [https://docs.docker.com/](https://docs.docker.com/)
- **Dockerfile 레퍼런스**: [https://docs.docker.com/reference/dockerfile/](https://docs.docker.com/reference/dockerfile/)
- **Docker Compose 스펙**: [https://docs.docker.com/reference/compose-file/](https://docs.docker.com/reference/compose-file/)
- **BuildKit / Buildx 가이드**: [https://docs.docker.com/build/](https://docs.docker.com/build/)
- **Docker GitHub Actions**: [https://github.com/docker/build-push-action](https://github.com/docker/build-push-action)
- **Google Distroless 이미지**: [https://github.com/GoogleContainerTools/distroless](https://github.com/GoogleContainerTools/distroless)
- **Trivy 컨테이너 보안 스캐너**: [https://trivy.dev/](https://trivy.dev/)
- **OCI 이미지/런타임 명세**: [https://opencontainers.org/](https://opencontainers.org/)

[◀ 이전: 18장. 실전 프로젝트: 풀스택 배포](ch18-실전프로젝트_풀스택배포.md) | [📖 목차](00-목차.md)
