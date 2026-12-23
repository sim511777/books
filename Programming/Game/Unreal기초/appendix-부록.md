# 부록. UE5 C++ 치트시트, Unity 매핑, 빌드 트러블슈팅

[◀ 이전: 18장. 실전 3인칭 액션 어드벤처 프로젝트](ch18-실전3인칭액션어드벤처프로젝트.md) | [📖 목차](00-목차.md)

이 부록은 실무에서 가장 자주 찾아보는 **UE5 C++ 리플렉션 매크로/지정자 치트시트**, **Unity → Unreal Engine 5 개념 매핑 표**, **대표 빌드/패키징 오류 트러블슈팅 가이드**, 그리고 **추천 학습 자료**를 한눈에 볼 수 있게 정리한 레퍼런스입니다.

---

## A.1 UE5 C++ 리플렉션 매크로 & 지정자 치트시트

### A.1.1 `UCLASS()` 주요 지정자

| 지정자 | 설명 | 자주 쓰는 상황 |
| :--- | :--- | :--- |
| `Blueprintable` | 이 클래스를 상속해 블루프린트 생성 가능 | 캐릭터, 게임모드, 위젯 베이스 |
| `BlueprintType` | 블루프린트 변수 타입으로 사용 가능 | 데이터 에셋, 컴포넌트, UObject |
| `Abstract` | 직접 인스턴스화 불가 (추상 베이스 클래스) | `AAABaseCharacter`, `AProjectileBase` |
| `MinimalAPI` | 최소한의 심볼만 외부 모듈에 노출해 컴파일 속도 향상 | 대부분 헤더로만 참조되는 내부 클래스 |
| `Config=Game` | `DefaultGame.ini`에서 `UPROPERTY(Config)` 값 로드/저장 | 개발자 설정, 시스템 옵션 |

### A.1.2 `UPROPERTY()` 주요 지정자

| 지정자 | 에디터 노출 | 블루프린트 접근 | 실무 권장 용도 |
| :--- | :--- | :--- | :--- |
| `EditDefaultsOnly` | 블루프린트 기본값(CDO)만 | 지정자 별도 | 무기 스펙, 최대 체력, 기본 몽타주 |
| `EditInstanceOnly` | 월드에 배치된 인스턴스만 | 지정자 별도 | 문 열림 각도, 스폰 ID, 타깃 링크 |
| `EditAnywhere` | 기본값 + 인스턴스 모두 | 지정자 별도 | 범용 파라미터 (주의해서 사용) |
| `VisibleAnywhere` | 읽기 전용 표시 | 지정자 별도 | `UActorComponent`, 메시 포인터 |
| `BlueprintReadOnly` | 별도 | Get만 허용 | 캡슐화 유지가 필요한 상태 값 |
| `BlueprintReadWrite` | 별도 | Get / Set 허용 | UI/BP에서 직접 제어해야 하는 값 |
| `Transient` | 저장/직렬화 안 함 | 가능 | 런타임 캐시, 임시 핸들 |
| `Replicated` / `ReplicatedUsing=OnRep_X` | 별도 | 별도 | 멀티플레이어 서버 → 클라이언트 동기화 |

```cpp
// 자주 사용하는 안전한 조합 예시
UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Components")
TObjectPtr<USpringArmComponent> CameraBoom;

UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Combat", meta = (ClampMin = "0.0", UIMax = "500.0"))
float BaseDamage = 25.0f;
```

### A.1.3 `UFUNCTION()` 주요 지정자

| 지정자 | 설명 |
| :--- | :--- |
| `BlueprintCallable` | 실행 핀이 있는 일반 블루프린트 호출 함수 |
| `BlueprintPure` | 상태를 변경하지 않고 값만 반환하는 실행 핀 없는 함수 (`const` 권장) |
| `BlueprintImplementableEvent` | C++에서 선언만 하고 구현은 블루프린트에서 작성 |
| `BlueprintNativeEvent` | C++ 기본 구현(`_Implementation`)을 제공하고 블루프린트에서 오버라이드 가능 |
| `Server` / `Client` / `NetMulticast` | 멀티플레이어 RPC (보통 `Reliable` 또는 `Unreliable` 병기) |
| `CallInEditor` | 에디터 디테일 패널에 버튼으로 노출 (레벨 디자인 유틸리티에 유용) |

### A.1.4 스마트 포인터와 참조 타입 선택 기준

| 타입 | 소유/GC 추적 여부 | 권장 용도 |
| :--- | :--- | :--- |
| `TObjectPtr<T>` | `UPROPERTY()`와 함께 GC 강한 참조 | UE5 멤버 변수 (`UObject` 파생) |
| `TWeakObjectPtr<T>` | GC 비추적, 파괴 시 자동 무효화(`IsValid()`) | 타깃 락온, 임시 참조, 히트 목록 |
| `TSoftObjectPtr<T>` | 경로 문자열만 보관 (지연/비동기 로딩) | 대용량 텍스처, 몽타주, VFX, DataAsset |
| `TSubclassOf<T>` | 안전한 `UClass*` 래퍼 (에디터 드롭다운 필터) | 스폰할 액터/어빌리티 클래스 지정 |
| `TUniquePtr<T>` / `TSharedPtr<T>` | 비-UObject 순수 C++ 객체 수명 관리 | 파서, 데이터 구조, Slate 위젯 |

---

## A.2 Unity → Unreal Engine 5 개념 매핑 표

| Unity (C#) | Unreal Engine 5 (C++) | 핵심 차이점 |
| :--- | :--- | :--- |
| `GameObject` | `AActor` | 트랜스폼을 갖는 월드 배치 기본 단위 |
| `MonoBehaviour` | `UActorComponent` / `USceneComponent` | `USceneComponent`만 자체 트랜스폼 보유 |
| `Prefab` | Blueprint Class (`.uasset`) | 상속 계층과 CDO(Class Default Object) 지원 |
| `ScriptableObject` | `UDataAsset` / `UPrimaryDataAsset` | Asset Manager·Soft Reference와 자연스럽게 연동 |
| `Scene` | `UWorld` / Level (`.umap`) | World Partition으로 오픈월드 자동 스트리밍 |
| `Start()` / `Update()` | `BeginPlay()` / `Tick(DeltaTime)` | UE5는 `bCanEverTick = false` 기본 권장 |
| `Destroy()` | `AActor::Destroy()` | UObject는 직접 `delete` 금지 (GC 관리) |
| `Physics.Raycast` | `World->LineTraceSingleByChannel` | 채널·오브젝트 타입 기반 정교한 필터링 |
| `Instantiate()` | `World->SpawnActor<T>()` | `FActorSpawnParameters`로 충돌/오너 제어 |
| `PlayerPrefs` | `USaveGame` / `GameInstanceSubsystem` | 구조화된 바이너리 직렬화 지원 |
| `Animator Controller` | `Animation Blueprint` + `Control Rig` | C++ ThreadSafeUpdate와 몽타주 슬롯 결합 |
| `Unity Profiler` | **Unreal Insights** + `stat unit` | 저오버헤드 멀티스레드 `.utrace` 분석 |

---

## A.3 빌드·에디터·패키징 트러블슈팅

| 증상 / 오류 메시지 | 대표 원인 | 해결 방법 |
| :--- | :--- | :--- |
| `Unresolved external symbol ...` (LNK2019) | `.Build.cs` 모듈 의존성 누락 또는 `API` 매크로 누락 | 필요한 모듈을 `PublicDependencyModuleNames`에 추가하고 재생성(`GenerateProjectFiles`) |
| `Missing #include`가 CI에서만 발생 | 로컬 Unity Build가 우연히 헤더 포함을 가려줌 | `.Build.cs`에 임시 `bUseUnity = false`로 검사 후 빠진 헤더 명시 |
| `C++ 수정 후 에디터에 반영 안 됨` | Live Coding이 헤더/구조 변경(`UPROPERTY` 추가 등)과 충돌 | 에디터를 닫고 IDE에서 전체 `Build` 후 재실행 |
| `Packaging failed: Error Unknown Cook Failure` | 삭제된 에셋 참조(Redirector), 에디터 전용 모듈 혼입 | `Fix Up Redirectors in Folder` 실행, `Saved/Cooked` 및 로그의 첫 번째 `Error:` 확인 |
| 패키징 후 `TSoftObjectPtr` 에셋이 null | 쿠킹 시 참조되지 않아 패키지에 포함되지 않음 | `DefaultGame.ini`의 `DirectoriesToAlwaysCook`에 폴더 등록 |
| `Fatal error: Assertion failed` | `check()` 매크로 실패 (null 포인터, 범위 초과) | `Saved/Logs/`와 `Saved/Crashes/`의 콜스택 확인, 방어 로직(`ensure`/`if`) 점검 |
| 셰이더 컴파일/첫 실행 지연 | 로컬 DDC 캐시 초기화 또는 PSO 누락 | `DerivedDataCache` 공유/유지 및 PSO Precaching 활성화 |

### 프로젝트 클린 리빌드 표준 순서 (Windows)

빌드 캐시가 꼬였을 때 무작정 엔진을 재설치하지 말고, 아래 폴더를 삭제한 뒤 프로젝트 파일을 재생성합니다.

```powershell
# 1. 에디터 및 Visual Studio/Rider 종료 후 임시 산출물 정리
Remove-Item -Recurse -Force ".\Binaries", ".\Intermediate", ".\Saved\ShaderDebugInfo" -ErrorAction SilentlyContinue

# 2. .uproject 우클릭 -> "Generate Visual Studio project files" (또는 명령줄 실행)
& "C:\Program Files\Epic Games\UE_5.4\Engine\Binaries\DotNET\UnrealBuildTool\UnrealBuildTool.exe" `
  -projectfiles -project="D:\Projects\ActionAdventure\ActionAdventure.uproject" -game -rocket -progress

# 3. Development Editor 타깃 재빌드
& "C:\Program Files\Epic Games\UE_5.4\Engine\Build\BatchFiles\Build.bat" `
  ActionAdventureEditor Win64 Development "D:\Projects\ActionAdventure\ActionAdventure.uproject" -waitmutex
```

---

## A.4 자주 쓰는 런타임 콘솔 명령어

```bash
# 성능 및 스레드 진단
stat unit                 # Game / Draw / RHIT / GPU 프레임 타임
stat fps                  # 현재 FPS
stat gpu                  # GPU 패스별 비용
stat memory               # 메모리 사용량 요약
stat scenerendering       # 드로우콜·메시·가시성 통계

# Unreal Insights / 디버깅
trace.start cpu,frame,bookmark
trace.stop
showdebug abilitysystem   # GAS 태그·어빌리티·어트리뷰트 실시간 디버그 오버레이
showdebug input           # Enhanced Input 액션/매핑 컨텍스트 상태 표시
obj list                  # 메모리에 로드된 UObject 클래스별 개수/용량 확인
```

---

## A.5 추천 학습 자료

- **Epic Games 공식 문서**: Unreal Engine 5 Documentation (`dev.epicgames.com/documentation/en-us/unreal-engine`) — API 레퍼런스와 GAS/Enhanced Input/Unreal Insights 가이드가 가장 정확하고 최신으로 유지됩니다.
- **Lyra Starter Game (공식 샘플 프로젝트)**: UE5.4+ 실무 아키텍처(GAS, CommonUI, Modular Game Features, Enhanced Input)의 교과서적인 레퍼런스입니다.
- **GASDocumentation (GitHub)**: Gameplay Ability System의 내부 동작, 네트워크 예측, 어트리뷰트 설계를 깊이 있게 정리한 커뮤니티 필독서입니다.
- **Unreal Source / 엔진 코드 직접 읽기**: UE5는 전체 C++ 소스를 공개합니다. 동작이 궁금한 매크로나 함수는 `F12`(정의로 이동)로 엔진 코드를 직접 읽어보는 것이 가장 빠른 성장 지름길입니다.

[◀ 이전: 18장. 실전 3인칭 액션 어드벤처 프로젝트](ch18-실전3인칭액션어드벤처프로젝트.md) | [📖 목차](00-목차.md)
