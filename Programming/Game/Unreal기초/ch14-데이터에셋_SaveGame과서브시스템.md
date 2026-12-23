# 14장. 데이터 에셋, SaveGame과 서브시스템

[◀ 이전: 13장. Gameplay Ability System(GAS) 입문](ch13-GameplayAbilitySystem_GAS입문.md) | [📖 목차](00-목차.md) | [다음: 15장. 멀티플레이어 네트워킹 기초 ▶](ch15-멀티플레이어네트워킹기초.md)

---

규모가 커진 게임 프로젝트에서 흔히 나타나는 두 가지 안티패턴이 있습니다. 하나는 아이템·무기·몬스터 수치를 코드나 블루프린트에 하드코딩하는 것이고, 다른 하나는 모든 전역 기능을 거대한 `UMyGameInstance` 하나에 몰아넣어 스파게티 코드를 만드는 것입니다.

이 장에서는 UE 5에서 이를 깔끔하게 해결하는 3대 아키텍처 도구인 **`UPrimaryDataAsset` & Asset Manager**, **`USaveGame` 직렬화/비동기 저장**, 그리고 **Subsystem(`UGameInstanceSubsystem`, `UWorldSubsystem`, `ULocalPlayerSubsystem`)**을 실전 C++ 코드와 함께 익힙니다.

---

## 14.1 UDataAsset과 UPrimaryDataAsset, Asset Manager

### UDataAsset vs UPrimaryDataAsset

- **`UDataAsset`**: 에디터에서 생성·편집하는 가벼운 데이터 컨테이너 에셋입니다. 무기 능력치나 카메라 프리셋처럼 다른 에셋이 직접 참조(Hard Reference)하는 경우에 적합합니다.
- **`UPrimaryDataAsset`**: `FPrimaryAssetId`를 반환하여 **Asset Manager**가 등록·검색·비동기 로딩·청킹(DLC/패치 단위 분리)을 수행할 수 있는 데이터 에셋입니다.

```cpp
// ItemDataAsset.h
#pragma once

#include "CoreMinimal.h"
#include "Engine/DataAsset.h"
#include "ItemDataAsset.generated.h"

class UTexture2D;
class UStaticMesh;

UENUM(BlueprintType)
enum class EItemRarity : uint8
{
    Common,
    Rare,
    Epic,
    Legendary
};

UCLASS(BlueprintType)
class MYGAME_API UItemDataAsset : public UPrimaryDataAsset
{
    GENERATED_BODY()

public:
    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Item")
    FText DisplayName;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Item")
    EItemRarity Rarity = EItemRarity::Common;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Item", meta = (ClampMin = "1"))
    int32 MaxStackCount = 1;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Item")
    float Weight = 0.5f;

    // Soft Reference 사용: 아이템 정의가 로드될 때 고해상도 텍스처/메시가 메모리에 한꺼번에 올라오지 않도록 방지
    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Item|Visual")
    TSoftObjectPtr<UTexture2D> IconTexture;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Item|Visual")
    TSoftObjectPtr<UStaticMesh> WorldMesh;

    // Asset Manager가 식별할 고유 ID 반환
    virtual FPrimaryAssetId GetPrimaryAssetId() const override
    {
        return FPrimaryAssetId(TEXT("Item"), GetFName());
    }
};
```

> **팁**: **Hard Reference(`UTexture2D*`, `TObjectPtr<UTexture2D>`)**는 데이터 에셋이 메모리에 올라오는 즉시 참조된 리소스까지 전부 로드합니다. 수백 종의 아이템이 있는 게임에서는 반드시 **`TSoftObjectPtr`**(또는 클래스라면 `TSoftClassPtr`)을 사용해 실제로 UI를 열거나 드롭할 때만 비동기 로드하세요.

### Asset Manager 등록과 비동기 로딩

에디터의 **Project Settings → Engine → Asset Manager → Primary Asset Types to Scan**에 아래 항목을 추가합니다.
- **Primary Asset Type**: `Item`
- **Asset Base Class**: `ItemDataAsset`
- **Directories**: `/Game/Data/Items`

등록이 끝나면 `UAssetManager`로 Primary Asset을 비동기 로딩할 수 있습니다.

```cpp
#include "Engine/AssetManager.h"
#include "ItemDataAsset.h"

void LoadItemAssetAsync(const FPrimaryAssetId& ItemId, TFunction<void(UItemDataAsset*)> OnLoaded)
{
    UAssetManager& AssetManager = UAssetManager::Get();
    const TArray<FName> Bundles; // 필요 시 "UI", "World" 등 AssetBundle 지정

    AssetManager.LoadPrimaryAsset(
        ItemId,
        Bundles,
        FStreamableDelegate::CreateLambda([&AssetManager, ItemId, OnLoaded]()
        {
            UItemDataAsset* LoadedItem = Cast<UItemDataAsset>(AssetManager.GetPrimaryAssetObject(ItemId));
            OnLoaded(LoadedItem);
        }));
}
```

---

## 14.2 USaveGame을 이용한 저장/불러오기 시스템

UE 5의 `USaveGame`은 `UPROPERTY()`로 표시된 멤버 변수들을 바이너리 `.sav` 파일로 직렬화합니다. 저장 파일은 Windows 기준 `<Project>/Saved/SaveGames/<SlotName>.sav`에 생성됩니다.

```cpp
// MySaveGame.h
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/SaveGame.h"
#include "MySaveGame.generated.h"

USTRUCT(BlueprintType)
struct FInventorySlotSaveData
{
    GENERATED_BODY()

    UPROPERTY(VisibleAnywhere, BlueprintReadWrite, Category = "Save")
    FPrimaryAssetId ItemId;

    UPROPERTY(VisibleAnywhere, BlueprintReadWrite, Category = "Save")
    int32 Quantity = 0;
};

UCLASS()
class MYGAME_API UMySaveGame : public USaveGame
{
    GENERATED_BODY()

public:
    UPROPERTY(VisibleAnywhere, BlueprintReadWrite, Category = "Save|Meta")
    int32 SaveVersion = 1;

    UPROPERTY(VisibleAnywhere, BlueprintReadWrite, Category = "Save|Meta")
    FDateTime SavedAtUtc;

    UPROPERTY(VisibleAnywhere, BlueprintReadWrite, Category = "Save|Player")
    FName LastLevelName = TEXT("LV_Start");

    UPROPERTY(VisibleAnywhere, BlueprintReadWrite, Category = "Save|Player")
    FTransform PlayerTransform;

    UPROPERTY(VisibleAnywhere, BlueprintReadWrite, Category = "Save|Player")
    float Health = 100.0f;

    UPROPERTY(VisibleAnywhere, BlueprintReadWrite, Category = "Save|Inventory")
    TArray<FInventorySlotSaveData> InventorySlots;
};
```

> **주의**: `USaveGame` 안에 `AActor*`나 `UObject*` 같은 런타임 월드 포인터를 저장하지 마세요. 레벨이 전환되거나 재실행되면 해당 메모리 주소는 유효하지 않습니다. 반드시 `FPrimaryAssetId`, `FName`, `FTransform`, 원시 데이터 구조체(POD) 형태로 저장해야 합니다.

---

## 14.3 UE 5 Subsystem 아키텍처

**Subsystem**은 싱글턴(Singleton)의 단점(초기화 순서 불명확, 수동 메모리 해제, 멀티플레이어 PIE 환경에서의 전역 변수 오염)을 해결하기 위해 UE가 제공하는 **엔진 관리형 자동 수명주기 클래스**입니다.

| 서브시스템 클래스 | 수명주기 | 접근 방법 | 대표 활용 예시 |
| :--- | :--- | :--- | :--- |
| **`UEngineSubsystem`** | 엔진 시작 ~ 종료 | `GEngine->GetEngineSubsystem<T>()` | 에디터/런타임 공통 유틸, 글로벌 플러그인 서비스 |
| **`UGameInstanceSubsystem`** | 게임 실행 ~ 종료 (레벨 전환 유지) | `GI->GetSubsystem<T>()` | Save/Load 매니저, 오디오 설정, 로그인/세션 |
| **`UWorldSubsystem`** | 월드(레벨) 생성 ~ 파괴 | `World->GetSubsystem<T>()` | 오브젝트 풀, 전투 매니저, 웨이브 스포너 |
| **`ULocalPlayerSubsystem`** | 로컬 플레이어 생성 ~ 제거 | `LP->GetSubsystem<T>()` | 로컬 인풋 설정, UI 내비게이션, 분할화면 HUD |

```mermaid
flowchart LR
    Engine["UEngineSubsystem\n(프로세스 전체)"] --> GI["UGameInstanceSubsystem\n(레벨 전환에도 유지)"]
    GI --> World["UWorldSubsystem\n(현재 레벨 단위)"]
    GI --> LP["ULocalPlayerSubsystem\n(로컬 플레이어 단위)"]
```

### 실전 예제: `USaveGameSubsystem` (비동기 저장/불러오기)

동기식 `SaveGameToSlot`은 데이터가 커지면 게임 화면이 잠깐 멈추는(Hitch) 현상을 유발할 수 있습니다. 실무에서는 `AsyncSaveGameToSlot` / `AsyncLoadGameFromSlot`을 `UGameInstanceSubsystem`으로 감싸 사용하는 것이 표준입니다.

```cpp
// SaveGameSubsystem.h
#pragma once

#include "CoreMinimal.h"
#include "Subsystems/GameInstanceSubsystem.h"
#include "SaveGameSubsystem.generated.h"

class UMySaveGame;

DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(FOnSaveGameLoaded, UMySaveGame*, LoadedData);
DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(FOnSaveGameSaved, bool, bSuccess);

UCLASS()
class MYGAME_API USaveGameSubsystem : public UGameInstanceSubsystem
{
    GENERATED_BODY()

public:
    virtual void Initialize(FSubsystemCollectionBase& Collection) override;
    virtual void Deinitialize() override;

    UFUNCTION(BlueprintCallable, Category = "SaveGame")
    void SaveCurrentGameAsync(const FString& SlotName = TEXT("Slot0"), int32 UserIndex = 0);

    UFUNCTION(BlueprintCallable, Category = "SaveGame")
    void LoadGameAsync(const FString& SlotName = TEXT("Slot0"), int32 UserIndex = 0);

    UFUNCTION(BlueprintPure, Category = "SaveGame")
    UMySaveGame* GetCurrentSaveData() const { return CurrentSaveData; }

    UPROPERTY(BlueprintAssignable, Category = "SaveGame")
    FOnSaveGameLoaded OnSaveGameLoaded;

    UPROPERTY(BlueprintAssignable, Category = "SaveGame")
    FOnSaveGameSaved OnSaveGameSaved;

private:
    void HandleSaveFinished(const FString& SlotName, int32 UserIndex, bool bSuccess);
    void HandleLoadFinished(const FString& SlotName, int32 UserIndex, USaveGame* LoadedGame);

    UPROPERTY()
    TObjectPtr<UMySaveGame> CurrentSaveData;
};
```

```cpp
// SaveGameSubsystem.cpp
#include "SaveGameSubsystem.h"
#include "MySaveGame.h"
#include "Kismet/GameplayStatics.h"

void USaveGameSubsystem::Initialize(FSubsystemCollectionBase& Collection)
{
    Super::Initialize(Collection);

    CurrentSaveData = Cast<UMySaveGame>(
        UGameplayStatics::CreateSaveGameObject(UMySaveGame::StaticClass()));
}

void USaveGameSubsystem::Deinitialize()
{
    CurrentSaveData = nullptr;
    Super::Deinitialize();
}

void USaveGameSubsystem::SaveCurrentGameAsync(const FString& SlotName, int32 UserIndex)
{
    if (!CurrentSaveData)
    {
        CurrentSaveData = Cast<UMySaveGame>(
            UGameplayStatics::CreateSaveGameObject(UMySaveGame::StaticClass()));
    }

    CurrentSaveData->SavedAtUtc = FDateTime::UtcNow();

    FAsyncSaveGameToSlotDelegate SavedDelegate;
    SavedDelegate.BindUObject(this, &USaveGameSubsystem::HandleSaveFinished);
    UGameplayStatics::AsyncSaveGameToSlot(CurrentSaveData, SlotName, UserIndex, SavedDelegate);
}

void USaveGameSubsystem::LoadGameAsync(const FString& SlotName, int32 UserIndex)
{
    if (!UGameplayStatics::DoesSaveGameExist(SlotName, UserIndex))
    {
        CurrentSaveData = Cast<UMySaveGame>(
            UGameplayStatics::CreateSaveGameObject(UMySaveGame::StaticClass()));
        OnSaveGameLoaded.Broadcast(CurrentSaveData);
        return;
    }

    FAsyncLoadGameFromSlotDelegate LoadedDelegate;
    LoadedDelegate.BindUObject(this, &USaveGameSubsystem::HandleLoadFinished);
    UGameplayStatics::AsyncLoadGameFromSlot(SlotName, UserIndex, LoadedDelegate);
}

void USaveGameSubsystem::HandleSaveFinished(const FString& SlotName, int32 UserIndex, bool bSuccess)
{
    UE_LOG(LogTemp, Log, TEXT("[Save] Slot='%s' Success=%d"), *SlotName, bSuccess ? 1 : 0);
    OnSaveGameSaved.Broadcast(bSuccess);
}

void USaveGameSubsystem::HandleLoadFinished(const FString& SlotName, int32 UserIndex, USaveGame* LoadedGame)
{
    if (UMySaveGame* MySave = Cast<UMySaveGame>(LoadedGame))
    {
        CurrentSaveData = MySave;
    }
    OnSaveGameLoaded.Broadcast(CurrentSaveData);
}
```

### Subsystem 초기화 순서 보장하기

다른 서브시스템이 먼저 초기화되어야 한다면 `Initialize` 안에서 `Collection.InitializeDependency<UOtherSubsystem>()`을 호출하세요. UE가 의존성 순서에 맞춰 초기화를 보장합니다.

---

## 14.4 실무 모범 사례 및 자주 발생하는 함정

1. **세이브 버전 마이그레이션**: 출시 후 패치로 `UMySaveGame`에 새 필드가 추가되거나 기존 구조가 바뀔 수 있습니다. `SaveVersion` 필드를 반드시 두고, 로드 직후 `if (Loaded->SaveVersion < 2)` 형태로 이전 버전 데이터를 보정하는 마이그레이션 함수를 마련하세요.
2. **비동기 저장 중 데이터 수정 방지**: `AsyncSaveGameToSlot` 호출 직후 메인 스레드에서 `CurrentSaveData` 배열을 수정하면 직렬화 경합이 발생할 수 있습니다. 스냅샷 객체를 복제해 전달하거나, 저장 중 플래그(`bIsSaving`)로 중복 저장을 막으세요.
3. **데이터 테이블(`UDataTable`) vs 데이터 에셋(`UPrimaryDataAsset`)**: 수천 행의 CSV/JSON 밸런스 수치를 일괄 임포트해야 한다면 `UDataTable`이 유리하고, 각 항목이 고유한 서브 오브젝트·소프트 레퍼런스·블루프린트 편집 화면을 가져야 한다면 `UPrimaryDataAsset`이 훨씬 유연합니다.
4. **Subsystem 남용 주의**: 모든 로직을 `UGameInstanceSubsystem`에 넣으면 레벨 간 상태가 남아 버그가 생길 수 있습니다. 레벨 안에서만 살아야 하는 매니저는 반드시 `UWorldSubsystem`을 사용하세요.

---

## 요약

- **`UPrimaryDataAsset`**과 **Asset Manager**를 결합하면 하드 레퍼런스 폭발 없이 데이터 주도적 리소스 관리와 비동기 로딩이 가능합니다.
- **`USaveGame`**에는 런타임 포인터 대신 `FPrimaryAssetId`, `FTransform`, `SaveVersion` 같은 순수 직렬화 데이터만 저장해야 합니다.
- **Subsystem**은 `Engine`, `GameInstance`, `World`, `LocalPlayer` 단위로 수명주기가 자동 관리되는 현대 UE 5의 핵심 아키텍처입니다.
- 실무에서는 `AsyncSaveGameToSlot` / `AsyncLoadGameFromSlot`을 `UGameInstanceSubsystem`에 캡슐화하여 프레임 히치 없이 저장/복원을 처리합니다.

---

## 연습문제

1. **Asset Bundle 분리**: `UItemDataAsset`의 `IconTexture`에는 `meta = (AssetBundles = "UI")`, `WorldMesh`에는 `meta = (AssetBundles = "World")`를 지정하고, 인벤토리를 열 때 `"UI"` 번들만 비동기 로드하는 헬퍼 함수를 작성해 보세요.
2. **세이브 버전 업그레이드**: `UMySaveGame`에 `int32 Gold = 0;`을 추가하고 `SaveVersion`을 `2`로 올린 뒤, 버전 `1` 세이브 파일을 로드할 때 기본 골드 `100`을 지급하는 마이그레이션 로직을 구현해 보세요.
3. **UWorldSubsystem 실습**: 현재 레벨에서 스폰된 모든 적 액터를 추적하고, 남은 적의 수를 브로드캐스트하는 `UEnemyRosterSubsystem : public UWorldSubsystem`을 설계·구현해 보세요.
4. **다중 슬롯 메타데이터**: 세이브 슬롯 목록 UI를 위해 전체 인벤토리 없이 `SavedAtUtc`, `LastLevelName`, 플레이 시간만 담는 가벼운 인덱스 세이브 파일(`SaveSlotIndex`) 구조를 설계해 보세요.

---

[◀ 이전: 13장. Gameplay Ability System(GAS) 입문](ch13-GameplayAbilitySystem_GAS입문.md) | [📖 목차](00-목차.md) | [다음: 15장. 멀티플레이어 네트워킹 기초 ▶](ch15-멀티플레이어네트워킹기초.md)
