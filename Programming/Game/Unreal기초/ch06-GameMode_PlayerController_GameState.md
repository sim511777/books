# 6장. GameMode, PlayerController, GameState

[◀ 이전: 5장. Enhanced Input과 캐릭터 이동](ch05-EnhancedInput과캐릭터이동.md) | [📖 목차](00-목차.md) | [다음: 7장. 콜리전과 Physics, 트레이스 ▶](ch07-콜리전과Physics_트레이스.md)

---

초보 언리얼 개발자가 가장 자주 저지르는 아키텍처 실수는 점수 계산, 남은 시간 타이머, 승리 판정, HUD 생성, 리스폰 로직을 모두 **캐릭터(`ACharacter`) 클래스 하나에 몰아넣는 것**입니다. 캐릭터는 죽어서 파괴되거나 탈것으로 교체될 수 있는 일시적인 육체(Avatar)일 뿐입니다.

언리얼 엔진은 이러한 문제를 근본적으로 해결하기 위해 **Gameplay Framework**라는 표준 클래스 계층을 제공합니다. 이번 장에서는 `GameMode`, `GameState`, `PlayerController`, `PlayerState`, `Pawn`/`Character`, `GameInstance`의 정확한 책임과 생명주기, 그리고 멀티플레이어 환경에서의 존재 위치(서버/클라이언트)를 정리하고 실전 C++ 코드로 연결합니다.

---

## 6.1 Gameplay Framework 클래스 한눈에 보기

```mermaid
flowchart TB
    GI["UGameInstance\n(프로세스 전체 생존 · 맵 전환 유지)"]
    GM["AGameModeBase\n(서버 전용 · 규칙 · 스폰)"]
    GS["AGameStateBase\n(서버+클라이언트 · 공유 매치 상태)"]
    PC["APlayerController\n(플레이어 의지 · 입력 · UI · 카메라)"]
    PS["APlayerState\n(서버+클라이언트 · 개인 점수/닉네임)"]
    Pawn["APawn / ACharacter\n(월드의 육체 · 이동 · 충돌)"]

    GI --> GM
    GM -.->|생성 및 관리| GS
    GM -.->|접속 시 생성| PC
    PC --> PS
    PC -->|Possess| Pawn
```

| 클래스 | 존재 위치 (멀티플레이) | 생명주기 | 핵심 책임 | 절대 두면 안 되는 것 |
|---|---|---|---|---|
| `AGameModeBase` | **서버 전용** | 현재 레벨(맵) | 게임 규칙, 승패 판정, 기본 클래스 지정, 플레이어 스폰/리스폰 | 클라이언트 UI, 개별 캐릭터 입력 |
| `AGameStateBase` | 서버 + 모든 클라이언트 | 현재 레벨(맵) | 남은 시간, 팀 점수, 현재 라운드 등 모두가 공유하는 상태 | 비밀 로직, 치트 검증 코드 |
| `APlayerController` | 서버 + 소유 클라이언트 | 현재 레벨(맵) | 입력 컨텍스트, 카메라 매니저, HUD 생성, 서버 RPC 관문 | 월드 내 물리 이동·애니메이션 |
| `APlayerState` | 서버 + 모든 클라이언트 | 현재 레벨(맵) | 닉네임, 킬/데스, 개인 점수, 핑(Ping) | UI 위젯 포인터 |
| `APawn` / `ACharacter` | 서버 + 모든 클라이언트 | 스폰 ~ 사망 | 메시, 이동, 전투 액션, 물리 충돌 | 게임 전체 점수, 타이머, 매치 상태 |
| `UGameInstance` | 각 머신 독립 (비복제) | 앱 실행 ~ 종료 | 로그인 세션, 오디오/그래픽 설정, 레벨 간 전달 데이터 | 레벨 내 특정 액터 직접 참조 |

> [!NOTE]
> **`AGameModeBase` vs. `AGameMode`**
> - `AGameModeBase`는 UE4 중반 이후 도입된 경량 기본 클래스로, 싱글플레이어나 커스텀 규칙이 단순한 게임에 적합합니다.
> - `AGameMode`는 `AGameModeBase`를 상속받으며 `MatchState`(`WaitingToStart`, `InProgress`, `WaitingPostMatch` 등) 상태 머신을 기본 내장하고 있습니다. 라운드/매치 기반 멀티플레이어 게임이라면 `AGameMode`와 `AGameState`를 한 쌍으로 사용하세요.

---

## 6.2 `AGameModeBase` 구현: 규칙과 기본 클래스 지정

`GameMode`는 레벨이 로드될 때 가장 먼저 만들어지며, 어떤 `PlayerController`, `Pawn`, `GameState`, `PlayerState` 클래스를 생성할지 결정합니다.

```cpp
// Source/MyActionGame/Public/Game/ActionGameMode.h
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/GameModeBase.h"
#include "ActionGameMode.generated.h"

UCLASS()
class MYACTIONGAME_API AActionGameMode : public AGameModeBase
{
    GENERATED_BODY()

public:
    AActionGameMode();

    /** 캐릭터 사망 시 리스폰을 요청합니다. (서버 전용 실행) */
    UFUNCTION(BlueprintCallable, Category = "GameMode")
    void RequestRespawn(AController* ControllerToRespawn);

    /** 적 처치 등으로 점수를 획득했을 때 호출합니다. */
    UFUNCTION(BlueprintCallable, Category = "GameMode")
    void AddMatchScore(AController* Scorer, int32 Points);

protected:
    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "GameMode|Rules", meta = (ClampMin = "0.0"))
    float RespawnDelaySeconds = 3.0f;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "GameMode|Rules", meta = (ClampMin = "1"))
    int32 TargetScoreToWin = 10;

private:
    void ExecuteRespawn(TWeakObjectPtr<AController> WeakController);
};
```

```cpp
// Source/MyActionGame/Private/Game/ActionGameMode.cpp
#include "Game/ActionGameMode.h"
#include "Game/ActionGameState.h"
#include "Game/ActionPlayerController.h"
#include "Game/ActionPlayerState.h"
#include "TimerManager.h"

AActionGameMode::AActionGameMode()
{
    // C++ 클래스가 기본값이며, 실무에서는 BP_ActionGameMode 자식 클래스에서
    // DefaultPawnClass 등을 BP_ActionCharacter로 덮어쓰는 방식을 권장합니다.
    GameStateClass = AActionGameState::StaticClass();
    PlayerControllerClass = AActionPlayerController::StaticClass();
    PlayerStateClass = AActionPlayerState::StaticClass();
}

void AActionGameMode::RequestRespawn(AController* ControllerToRespawn)
{
    if (!IsValid(ControllerToRespawn))
    {
        return;
    }

    // 기존 Pawn과 컨트롤러의 빙의 해제
    if (APawn* OldPawn = ControllerToRespawn->GetPawn())
    {
        ControllerToRespawn->UnPossess();
        OldPawn->SetLifeSpan(5.f); // 시체 연출을 위해 5초 후 자동 파괴
    }

    TWeakObjectPtr<AController> WeakController(ControllerToRespawn);
    FTimerHandle RespawnTimer;
    FTimerDelegate RespawnDelegate = FTimerDelegate::CreateUObject(
        this, &AActionGameMode::ExecuteRespawn, WeakController);

    GetWorldTimerManager().SetTimer(RespawnTimer, RespawnDelegate, RespawnDelaySeconds, false);
}

void AActionGameMode::ExecuteRespawn(TWeakObjectPtr<AController> WeakController)
{
    if (!WeakController.IsValid())
    {
        return;
    }

    // PlayerStart 액터를 찾아 기본 Pawn을 다시 스폰하고 Possess
    RestartPlayer(WeakController.Get());
}

void AActionGameMode::AddMatchScore(AController* Scorer, int32 Points)
{
    if (Points <= 0)
    {
        return;
    }

    if (AActionPlayerState* PS = Scorer ? Scorer->GetPlayerState<AActionPlayerState>() : nullptr)
    {
        PS->AddPersonalScore(Points);
    }

    if (AActionGameState* GS = GetGameState<AActionGameState>())
    {
        GS->AddTeamScore(Points);

        if (GS->GetTeamScore() >= TargetScoreToWin)
        {
            GS->SetMatchFinished(true);
            UE_LOG(LogTemp, Log, TEXT("목표 점수(%d) 달성! 매치 종료."), TargetScoreToWin);
        }
    }
}
```

> [!TIP]
> **프로젝트와 레벨에 GameMode 적용하기**
> - 전역 기본값: **Project Settings → Project → Maps & Modes → Default GameMode**
> - 특정 맵만 다르게 지정: **World Settings → GameMode Override** (예: 로비 맵은 `BP_LobbyGameMode`, 전투 맵은 `BP_CombatGameMode`)

---

## 6.3 `AGameStateBase`와 `APlayerState`: 공유 상태 관리

`GameState`는 모든 플레이어가 공통으로 알아야 하는 매치 정보를 담고, `PlayerState`는 플레이어 개인의 기록을 담습니다. 두 클래스 모두 멀티플레이어 환경에서 자동으로 클라이언트에 복제(Replication)되므로 UI 위젯이 바인딩하기에 가장 안전합니다.

```cpp
// Source/MyActionGame/Public/Game/ActionGameState.h
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/GameStateBase.h"
#include "ActionGameState.generated.h"

DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(FOnTeamScoreChanged, int32, NewScore);
DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(FOnMatchFinished, bool, bIsFinished);

UCLASS()
class MYACTIONGAME_API AActionGameState : public AGameStateBase
{
    GENERATED_BODY()

public:
    void AddTeamScore(int32 Delta);
    void SetMatchFinished(bool bFinished);

    UFUNCTION(BlueprintPure, Category = "GameState")
    int32 GetTeamScore() const { return TeamScore; }

    UFUNCTION(BlueprintPure, Category = "GameState")
    bool IsMatchFinished() const { return bMatchFinished; }

    UPROPERTY(BlueprintAssignable, Category = "GameState")
    FOnTeamScoreChanged OnTeamScoreChanged;

    UPROPERTY(BlueprintAssignable, Category = "GameState")
    FOnMatchFinished OnMatchFinished;

protected:
    UPROPERTY(BlueprintReadOnly, Category = "GameState")
    int32 TeamScore = 0;

    UPROPERTY(BlueprintReadOnly, Category = "GameState")
    bool bMatchFinished = false;
};
```

```cpp
// Source/MyActionGame/Private/Game/ActionGameState.cpp
#include "Game/ActionGameState.h"

void AActionGameState::AddTeamScore(int32 Delta)
{
    TeamScore += Delta;
    OnTeamScoreChanged.Broadcast(TeamScore);
}

void AActionGameState::SetMatchFinished(bool bFinished)
{
    if (bMatchFinished != bFinished)
    {
        bMatchFinished = bFinished;
        OnMatchFinished.Broadcast(bMatchFinished);
    }
}
```

> [!NOTE]
> 15장에서 멀티플레이어 네트워킹을 배울 때는 위 변수들에 `UPROPERTY(ReplicatedUsing = OnRep_TeamScore)`와 `GetLifetimeReplicatedProps`를 붙여 서버에서 클라이언트로 자동 전파되도록 확장하게 됩니다. 지금처럼 `GameState`에 상태를 분리해 두면 나중에 네트워크 코드를 덧붙이기가 매우 쉽습니다.

---

## 6.4 `APlayerController`: 입력 모드, UI, 소유권의 중심

`PlayerController`는 플레이어와 게임 월드를 잇는 **두뇌**입니다. 캐릭터가 죽어 사라져도 `PlayerController`는 계속 살아 있으므로, **메인 HUD 위젯 생성과 일시정지(Pause) 입력 모드 전환**은 반드시 `PlayerController`에서 관리해야 합니다.

### 입력 모드 3종 비교

| 함수 | 마우스 커서 | 입력 전달 대상 | 사용 상황 |
|---|---|---|---|
| `FInputModeGameOnly` | 숨김 (뷰포트 잠금) | 게임 월드(캐릭터 조작) | 일반 전투/탐험 |
| `FInputModeUIOnly` | 표시 | UMG UI 위젯만 | 메인 메뉴, 타이틀 화면 |
| `FInputModeGameAndUI` | 표시 | UI 우선 + 미처리 시 월드 | 인벤토리, 스킬트리, RTS |

```cpp
// Source/MyActionGame/Public/Game/ActionPlayerController.h
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/PlayerController.h"
#include "ActionPlayerController.generated.h"

class UUserWidget;

UCLASS()
class MYACTIONGAME_API AActionPlayerController : public APlayerController
{
    GENERATED_BODY()

public:
    /** 일시정지/인벤토리 등 UI 표시 여부에 따라 입력 모드를 전환합니다. */
    UFUNCTION(BlueprintCallable, Category = "UI")
    void SetMenuInputMode(bool bMenuOpen, UUserWidget* FocusWidget = nullptr);

protected:
    virtual void BeginPlay() override;

    UPROPERTY(EditDefaultsOnly, Category = "UI")
    TSubclassOf<UUserWidget> HUDWidgetClass;

    UPROPERTY(Transient)
    TObjectPtr<UUserWidget> HUDWidgetInstance;
};
```

```cpp
// Source/MyActionGame/Private/Game/ActionPlayerController.cpp
#include "Game/ActionPlayerController.h"
#include "Blueprint/UserWidget.h"

void AActionPlayerController::BeginPlay()
{
    Super::BeginPlay();

    // 멀티플레이어에서 서버가 가진 원격 플레이어 컨트롤러가 UI를 생성하지 않도록 보호
    if (IsLocalController() && HUDWidgetClass)
    {
        HUDWidgetInstance = CreateWidget<UUserWidget>(this, HUDWidgetClass);
        if (HUDWidgetInstance)
        {
            HUDWidgetInstance->AddToViewport();
        }
    }

    SetMenuInputMode(false);
}

void AActionPlayerController::SetMenuInputMode(bool bMenuOpen, UUserWidget* FocusWidget)
{
    if (!IsLocalController())
    {
        return;
    }

    bShowMouseCursor = bMenuOpen;

    if (bMenuOpen)
    {
        FInputModeGameAndUI InputMode;
        InputMode.SetLockMouseToViewportBehavior(EMouseLockMode::DoNotLock);
        if (FocusWidget)
        {
            InputMode.SetWidgetToFocus(FocusWidget->TakeWidget());
        }
        SetInputMode(InputMode);
    }
    else
    {
        FInputModeGameOnly InputMode;
        SetInputMode(InputMode);
    }
}
```

> [!WARNING]
> **UMG 모듈 의존성 잊지 않기**
> `UUserWidget` 헤더(`Blueprint/UserWidget.h`)를 사용하려면 `MyActionGame.Build.cs`의 `PublicDependencyModuleNames`에 `"UMG"`를 추가해야 합니다.

---

## 6.5 어디서든 프레임워크 클래스에 접근하기

언리얼의 `UGameplayStatics` 또는 `UWorld` 메서드를 사용하면 어떤 액터나 컴포넌트에서도 프레임워크 객체에 안전하게 접근할 수 있습니다.

```cpp
#include "Kismet/GameplayStatics.h"
#include "Game/ActionGameMode.h"
#include "Game/ActionGameState.h"
#include "Game/ActionPlayerController.h"

// 1. GameMode (서버 또는 싱글플레이에서만 유효! 클라이언트에서는 항상 nullptr)
if (AActionGameMode* GM = GetWorld()->GetAuthGameMode<AActionGameMode>())
{
    GM->AddMatchScore(KillerController, 1);
}

// 2. GameState (서버와 모든 클라이언트에서 유효)
if (AActionGameState* GS = GetWorld()->GetGameState<AActionGameState>())
{
    const int32 Score = GS->GetTeamScore();
}

// 3. 로컬 PlayerController (인덱스 0은 현재 화면의 로컬 플레이어)
if (AActionPlayerController* PC = Cast<AActionPlayerController>(UGameplayStatics::GetPlayerController(this, 0)))
{
    PC->SetMenuInputMode(true);
}
```

---

## 6.6 자주 하는 실수와 모범 사례

1. **클라이언트에서 `GetAuthGameMode()`가 `nullptr`인 이유**: `GameMode`는 치트 방지와 권위(Authority) 유지를 위해 **서버에만** 존재합니다. 클라이언트 UI나 액터가 `GameMode`를 직접 참조하려 하면 항상 실패합니다. 클라이언트가 알아야 할 값은 `GameState`나 `PlayerState`에 두세요.
2. **생성자에서 `GetWorld()` 호출 금지**: CDO(Class Default Object) 생성 시점에는 월드가 존재하지 않습니다. `GetGameMode()`, `GetGameState()`, `GetTimerManager()` 등은 `BeginPlay()` 이후에 호출해야 합니다.
3. **HUD를 `ACharacter::BeginPlay()`에서 만들지 않기**: 캐릭터가 사망 후 리스폰될 때마다 HUD가 중복 생성되어 화면이 겹치거나 메모리가 누수됩니다. UI 소유권은 항상 `APlayerController`(또는 `AHUD`)에 두세요.
4. **레벨 간 데이터 유지**: 다음 스테이지로 넘어갈 때(`OpenLevel`) `GameMode`, `GameState`, `PlayerController`, `PlayerState`, `Pawn`은 **모두 파괴되고 새로 생성됩니다.** 볼륨 설정, 장착 아이템 ID, 누적 스테이지 진행도 등은 `UGameInstance`나 14장에서 배울 `UGameInstanceSubsystem`에 저장하세요.

---

## 요약

- 언리얼의 **Gameplay Framework**는 단일 책임 원칙에 따라 규칙(`GameMode`), 공유 상태(`GameState`), 입력/UI(`PlayerController`), 개인 기록(`PlayerState`), 육체(`Pawn`/`Character`), 전역 세션(`GameInstance`)으로 역할을 분리합니다.
- `AGameModeBase`는 **서버에만** 존재하므로 리스폰, 스폰, 승패 판정 같은 권위 있는 로직만 배치합니다.
- `AGameStateBase`와 `APlayerState`는 모든 클라이언트에 공유되므로 점수·타이머 같은 UI 바인딩 데이터의 저장소로 적합합니다.
- HUD 위젯 생성과 입력 모드 전환(`GameOnly`, `UIOnly`, `GameAndUI`)은 `APlayerController`에서 `IsLocalController()` 검사 후 처리합니다.

---

## 연습문제

1. `AActionPlayerState` 클래스를 새로 만들고, `PersonalScore`와 `DeathCount` 변수 및 이를 증가시키는 `AddPersonalScore()`, `IncrementDeathCount()` 함수를 작성해 보세요.
2. 4장에서 만든 `UHealthComponent`의 `OnDeath` 이벤트가 발생했을 때, 캐릭터가 직접 리스폰하는 대신 `GetWorld()->GetAuthGameMode<AActionGameMode>()->RequestRespawn(GetController())`를 호출하도록 연결해 보세요.
3. `AActionGameMode`에 60초 카운트다운 매치 타이머를 추가하고, 남은 시간을 `AActionGameState`의 `RemainingTime`에 1초마다 반영해 보세요.
4. `Tab` 키를 누르면 `SetMenuInputMode(true)`와 `SetPause(true)`가 토글되는 간단한 일시정지 흐름을 `AActionPlayerController`에 구현해 보세요.

---

[◀ 이전: 5장. Enhanced Input과 캐릭터 이동](ch05-EnhancedInput과캐릭터이동.md) | [📖 목차](00-목차.md) | [다음: 7장. 콜리전과 Physics, 트레이스 ▶](ch07-콜리전과Physics_트레이스.md)
