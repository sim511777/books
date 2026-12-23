# 3장. C++ 리플렉션 시스템과 가비지 컬렉션(GC)

[◀ 이전: 2장. Actor와 Component, UObject 아키텍처](ch02-Actor와Component_UObject아키텍처.md) | [📖 목차](00-목차.md) | [다음: 4장. 블루프린트와 C++ 하이브리드 설계 ▶](ch04-블루프린트와Cpp하이브리드설계.md)

---

## 3.1 C++에 리플렉션 시스템이 필요한 이유

표준 C++20은 런타임에 클래스의 멤버 변수 이름, 타입, 함수 시그니처를 조회하거나 에디터의 Details 패널에 자동 노출하는 **리플렉션(Reflection)** 기능을 내장하지 않습니다. Unreal Engine 5는 **Unreal Header Tool(UHT)**이라는 코드 생성기를 빌드 파이프라인 앞단에 두어 이 문제를 해결합니다.

```text
[MyActor.h (UCLASS/UPROPERTY/UFUNCTION)]
                  │
                  ▼
      Unreal Header Tool (UHT)
                  │
                  ▼
   [MyActor.generated.h / .gen.cpp]   <-- 메타데이터(UClass, FProperty, UFunction) 자동 생성
                  │
                  ▼
      C++ 컴파일러 (MSVC / Clang)
                  │
                  ▼
   에디터 노출 · 블루프린트 연동 · 직렬화 · 네트워크 복제 · GC
```

![UE5 UObject 핵심 상속 계층](images/ue5-uobject-hierarchy.svg)

`UObject` 계층에 속한 클래스는 위와 같은 리플렉션 파이프라인 덕분에 런타임에 `StaticClass()`, `GetClass()`, `Cast<T>()` 같은 안전한 타입 조회와 자동 메모리 관리를 모두 사용할 수 있습니다.

> [!IMPORTANT]
> 헤더 파일에서 **`#include "파일명.generated.h"`는 반드시 모든 `#include` 중 가장 마지막 줄**에 위치해야 합니다. 그 아래에 다른 `#include`를 두면 UHT 빌드 에러가 발생합니다.

---

## 3.2 핵심 리플렉션 매크로: `UCLASS`, `USTRUCT`, `UENUM`

### `UCLASS()`와 `GENERATED_BODY()`

```cpp
#pragma once

#include "CoreMinimal.h"
#include "UObject/NoExportTypes.h"
#include "WeaponData.generated.h" // 반드시 마지막 include

UENUM(BlueprintType)
enum class EWeaponRarity : uint8
{
    Common      UMETA(DisplayName = "일반"),
    Rare        UMETA(DisplayName = "희귀"),
    Epic        UMETA(DisplayName = "영웅"),
    Legendary   UMETA(DisplayName = "전설")
};

USTRUCT(BlueprintType)
struct FWeaponStat
{
    GENERATED_BODY()

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Stats")
    float BaseDamage = 25.f;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Stats")
    float AttackSpeed = 1.2f;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Stats")
    float CriticalChance = 0.15f;
};

UCLASS(Blueprintable, BlueprintType)
class ACTIONLAB_API UWeaponData : public UObject
{
    GENERATED_BODY()

public:
    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Weapon")
    FText WeaponName;

    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Weapon")
    EWeaponRarity Rarity = EWeaponRarity::Common;

    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Weapon")
    FWeaponStat Stats;
};
```

- `Blueprintable`: 이 클래스를 상속해 블루프린트 에셋을 만들 수 있게 허용합니다.
- `BlueprintType`: 블루프린트 변수/파라미터 타입으로 노출합니다.
- `Abstract`: 직접 인스턴스화할 수 없는 추상 기반 클래스로 표시합니다.
- `UENUM(BlueprintType)`은 언리얼 리플렉션 제약상 **`uint8`** 기반 타입을 사용해야 합니다.

---

## 3.3 `UPROPERTY` 핵심 지정자(Specifiers)

`UPROPERTY`는 에디터 편집 권한, 블루프린트 접근 권한, 직렬화, **가비지 컬렉션 참조 추적**을 동시에 제어합니다.

### 에디터 편집 권한 (둘 중 하나 선택)

| 지정자 | 클래스 디폴트(BP/CDO) | 월드 인스턴스(레벨 배치) | 주 용도 |
|---|---|---|---|
| **`EditAnywhere`** | 수정 가능 | 수정 가능 | 액터마다 달라질 수 있는 일반 속성 |
| **`EditDefaultsOnly`** | 수정 가능 | 수정 불가 | 체력 최대치, 데미지 공식 등 설계 값 |
| **`EditInstanceOnly`** | 수정 불가 | 수정 가능 | 레벨에 놓인 개별 스위치/스폰 ID |
| **`VisibleAnywhere`** | 읽기 전용(표시) | 읽기 전용(표시) | 생성자로 만든 컴포넌트 포인터 |
| **`VisibleInstanceOnly`** | 표시 안 됨 | 읽기 전용(표시) | 런타임 현재 체력 등 디버깅 값 |

### 블루프린트 접근 권한

| 지정자 | 설명 |
|---|---|
| **`BlueprintReadOnly`** | 블루프린트에서 Get(읽기)만 허용 |
| **`BlueprintReadWrite`** | 블루프린트에서 Get/Set(읽기/쓰기) 모두 허용 |
| **`BlueprintAssignable`** | 다이나믹 멀티캐스트 델리게이트를 블루프린트에 바인딩 허용 |

### 메모리/직렬화/메타 지정자

- `Transient`: 디스크에 저장(직렬화)하지 않는 런타임 임시 값
- `meta = (AllowPrivateAccess = "true")`: `private` 멤버라도 블루프린트에 안전하게 노출
- `meta = (ClampMin = "0.0", ClampMax = "100.0")`: 에디터 입력 값의 허용 범위 제한
- `meta = (EditCondition = "bUseCustomSpeed")`: 특정 불리언이 `true`일 때만 디테일 패널에서 편집 활성화

---

## 3.4 `UFUNCTION` 핵심 지정자

```cpp
UCLASS()
class ACTIONLAB_API ACombatDummy : public AActor
{
    GENERATED_BODY()

public:
    // 실행 핀이 있는 일반 호출 가능 함수
    UFUNCTION(BlueprintCallable, Category = "Combat")
    void ResetDummy();

    // 실행 핀이 없는 순수 조회 함수 (const 권장)
    UFUNCTION(BlueprintPure, Category = "Combat")
    float GetTotalDamageTaken() const { return TotalDamageTaken; }

    // 에디터 Details 패널에 버튼으로 노출 (PIE 없이 테스트할 때 유용)
    UFUNCTION(CallInEditor, Category = "Debug")
    void TriggerTestHit();

    // 선언만 C++, 구현은 블루프린트에서 수행
    UFUNCTION(BlueprintImplementableEvent, Category = "Combat|Events")
    void OnHitVisualEffect(FVector HitLocation);

    // 기본 구현은 C++(_Implementation), 필요 시 블루프린트에서 오버라이드 가능
    UFUNCTION(BlueprintNativeEvent, Category = "Combat|Events")
    void OnDummyDestroyed();
    virtual void OnDummyDestroyed_Implementation();

private:
    UPROPERTY(VisibleInstanceOnly, Category = "Combat")
    float TotalDamageTaken = 0.f;
};
```

```cpp
#include "CombatDummy.h"
#include "ActionLab.h"

void ACombatDummy::ResetDummy()
{
    TotalDamageTaken = 0.f;
    UE_LOG(LogActionLab, Log, TEXT("[%s] 더미 누적 데미지 초기화"), *GetName());
}

void ACombatDummy::TriggerTestHit()
{
    TotalDamageTaken += 25.f;
    OnHitVisualEffect(GetActorLocation() + FVector(0.f, 0.f, 80.f));

    if (TotalDamageTaken >= 100.f)
    {
        OnDummyDestroyed(); // _Implementation 또는 BP 오버라이드 호출
    }
}

void ACombatDummy::OnDummyDestroyed_Implementation()
{
    UE_LOG(LogActionLab, Display, TEXT("[%s] 기본 C++ 파괴 처리 실행"), *GetName());
}
```

> [!TIP]
> `BlueprintNativeEvent`를 C++에서 호출할 때는 반드시 `_Implementation`을 붙이지 않은 **원래 함수명(`OnDummyDestroyed()`)**으로 호출해야 블루프린트 오버라이드까지 정상 실행됩니다.

---

## 3.5 언리얼 가비지 컬렉션(GC) 내부 동작

UE5의 GC는 주기적으로(기본 약 60초 간격, `gc.TimeBetweenPurgingPendingKillObjects`) 실행되는 **Mark-and-Sweep(도달 가능성 분석)** 방식입니다.

```text
[Root Set (GC 루트)]
  - 현재 로드된 UWorld 및 레벨의 액터들
  - GameInstance / Subsystem
  - AddToRoot()로 명시 등록된 UObject
           │
           │  UPROPERTY() 참조 그래프 따라 탐색 (Mark)
           ▼
   [도달 가능 객체: 생존]
   [도달 불가 객체: Sweep -> BeginDestroy -> 메모리 해제]
```

### GC 안전 포인터 vs 비안전 포인터

`UObject*`나 `TObjectPtr<UObject>` 멤버 변수에 **`UPROPERTY()`를 붙이지 않으면**, GC는 그 참조를 전혀 알지 못합니다. 참조 중인 객체가 언제든 수거되어 **댕글링 포인터(Dangling Pointer) 크래시**를 일으킬 수 있습니다.

| 포인터 / 컨테이너 타입 | GC 유지 여부 | 주 용도 |
|---|---|---|
| **`UPROPERTY() TObjectPtr<T>`** | **강한 참조(유지)** | 액터/컴포넌트가 소유·유지해야 하는 `UObject` |
| **`TWeakObjectPtr<T>`** | 약한 참조(유지 안 함) | 타깃 적, 캐시된 컨트롤러 등 수명을 소유하지 않는 참조 |
| **`TSoftObjectPtr<T>`** | 에셋 경로만 보관 | 필요 시 비동기 로드할 대형 메시/사운드/텍스처 |
| **`TSubclassOf<T>`** | `UClass*` 타입 안전 참조 | 스폰할 블루프린트/C++ 클래스 선택 |
| **`TStrongObjectPtr<T>`** | 강한 참조(비-`UObject`용) | 일반 C++ 클래스 내부에서 `UObject`를 안전하게 유지 |

### `IsValid()` vs `!= nullptr`

`AActor::Destroy()`를 호출하면 즉시 메모리가 `delete`되는 것이 아니라 GC 대기 상태(`Garbage` 플래그)로 표시됩니다. 따라서 단순 `Ptr != nullptr` 검사는 이미 파괴 요청된 액터를 통과시켜 버릴 수 있습니다.

```cpp
// 권장: null 검사와 PendingKill/Garbage 상태를 동시에 확인
if (IsValid(TargetEnemy))
{
    TargetEnemy->ReceiveHit(15.f);
}

// 약한 포인터 사용 패턴
TWeakObjectPtr<AActor> WeakTarget = TargetEnemy;
if (AActor* ResolvedTarget = WeakTarget.Get())
{
    // ResolvedTarget은 유효하고 파괴 대기 중이 아님이 보장됨
    UE_LOG(LogActionLab, Log, TEXT("유효한 타깃: %s"), *ResolvedTarget->GetName());
}
```

### `Cast<T>`의 안전한 타입 변환

`UObject` 계열 간 형변환에는 C++의 `dynamic_cast` 대신 엔진 리플렉션 기반의 **`Cast<T>()`**를 사용합니다. 훨씬 빠르고 실패 시 `nullptr`을 반환합니다.

```cpp
if (ACharacter* PlayerChar = Cast<ACharacter>(OtherActor))
{
    // OtherActor가 ACharacter 또는 그 하위 클래스임이 보장됨
}
```

---

## 3.6 흔한 실수와 베스트 프랙티스

1. **원시 `UObject*` 멤버에 `UPROPERTY()` 누락**: 가장 흔한 크래시 원인 중 하나입니다. 소유 관계라면 `UPROPERTY() TObjectPtr<T>`, 비소유 관계라면 `TWeakObjectPtr<T>`를 사용하세요.
2. **비-`UObject` 구조체에 `TArray<UObject*>` 보관**: `USTRUCT` 안의 `UPROPERTY() TArray<TObjectPtr<UObject>>`는 GC가 추적하지만, 일반 C++ `struct`나 지역 컨테이너는 추적하지 못합니다.
3. **`TSharedPtr`로 `UObject` 감싸기 금지**: `TSharedPtr`/`TUniquePtr`는 일반 C++(`F` 타입) 객체용입니다. `UObject`는 반드시 UE GC 포인터(`TObjectPtr`, `TWeakObjectPtr`, `TStrongObjectPtr`)로 관리하세요.
4. **에디터 프로퍼티로 모든 에셋을 하드 레퍼런스(`TObjectPtr`)로 물리기**: 게임 시작 시 참조된 모든 메시·텍스처가 메모리에 한꺼번에 올라가 로딩이 길어집니다. 당장 쓰지 않는 대형 에셋은 `TSoftObjectPtr` / `TSoftClassPtr`로 분리하세요.

---

## 요약

- UE5는 **UHT(`*.generated.h`)**를 통해 C++에 리플렉션을 제공하며, `*.generated.h`는 항상 헤더의 **마지막 `#include`**여야 한다.
- `UCLASS`, `USTRUCT`, `UENUM`, `UPROPERTY`, `UFUNCTION` 지정자는 에디터 노출, 블루프린트 연동, 직렬화, GC 추적을 선언적으로 제어한다.
- **`BlueprintNativeEvent`**는 C++ 기본 구현(`_Implementation`)과 블루프린트 오버라이드를 동시에 지원한다.
- UE5 GC는 **Root Set 기반 Mark-and-Sweep** 방식이며, 모든 강한 `UObject` 참조에는 반드시 `UPROPERTY()`와 `TObjectPtr<T>`를 붙여야 한다.
- 비소유 참조는 `TWeakObjectPtr<T>`, 유효성 검사는 **`IsValid()`**, 타입 변환은 **`Cast<T>()`**를 사용한다.

---

## 연습문제

1. `EWeaponRarity` 열거형과 `FWeaponStat` 구조체를 정의하고, 이를 멤버로 갖는 `UWeaponData` 클래스를 작성해 보세요.
2. `ACombatDummy`에 `BlueprintNativeEvent` 함수 `OnResetCompleted()`를 추가하고, C++ 기본 구현과 블루프린트 오버라이드(화면 로그 출력)가 모두 정상 동작하는지 확인하세요.
3. `CallInEditor` 지정자를 이용해 에디터 Details 패널의 버튼 클릭만으로 `ACombatDummy`의 누적 데미지가 증가하고 초기화되도록 구성해 보세요.
4. `TWeakObjectPtr<AActor>`를 멤버 변수로 두고, 대상 액터가 `Destroy()`로 파괴된 다음 프레임에 `WeakPtr.IsValid()`와 `IsValid()`가 어떻게 동작하는지 로그로 검증해 보세요.

---

[◀ 이전: 2장. Actor와 Component, UObject 아키텍처](ch02-Actor와Component_UObject아키텍처.md) | [📖 목차](00-목차.md) | [다음: 4장. 블루프린트와 C++ 하이브리드 설계 ▶](ch04-블루프린트와Cpp하이브리드설계.md)
