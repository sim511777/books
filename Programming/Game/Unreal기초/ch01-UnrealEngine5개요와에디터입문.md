# 1장. Unreal Engine 5 개요와 에디터 입문

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. Actor와 Component, UObject 아키텍처 ▶](ch02-Actor와Component_UObject아키텍처.md)

---

## 1.1 Unreal Engine 5의 핵심 아키텍처와 진화

Unreal Engine 5(UE5)는 고사양 3D 액션, 오픈월드 RPG, 슈터, 시뮬레이션, 영화·버추얼 프로덕션에 이르기까지 폭넓게 사용되는 C++ 기반 게임 엔진입니다. UE4의 검증된 게임플레이 프레임워크를 계승하면서도, 대규모 씬의 렌더링과 월드 구성을 근본적으로 바꾼 네 가지 핵심 기술이 통합되어 있습니다.

| 핵심 기술 | 역할 | 실무적 장점 |
|---|---|---|
| **Nanite** | 가상화된 마이크로 폴리곤 지오메트리 시스템 | 수백만~수천만 폴리곤 메시를 수동 LOD 작업 없이 실시간 렌더링 |
| **Lumen** | 완전 동적 글로벌 일루미네이션(GI) 및 리플렉션 | 라이트맵 베이크 없이 시간대/조명 변화에 즉시 반응하는 사실적 간접광 |
| **World Partition** | 그리드 기반 자동 월드 분할 및 스트리밍 | 오픈월드에서 팀원들이 One File Per Actor(OFPA) 단위로 동시 작업 |
| **Chaos / Niagara / MetaSound** | 차세대 물리, GPU 파티클 VFX, 절차적 오디오 | 물리·이펙트·사운드를 아티스트와 프로그래머가 유연하게 협업·최적화 |

UE 5.4+ 버전에서는 여기에 더해 **C++20 표준 지원 강화**, **Enhanced Input 기본화**, **StateTree와 Chooser 기반 AI/애니메이션 워크플로**, 그리고 **향상된 Unreal Insights 프로파일링**이 실무 표준으로 자리 잡았습니다.

> [!NOTE]
> 이 책의 모든 코드와 프로젝트 설정은 **Unreal Engine 5.4+** 및 **Visual Studio 2022(MSVC v143) / JetBrains Rider** 환경을 기준으로 작성되었습니다.

---

## 1.2 개발 환경 구축 및 프로젝트 생성

### 필수 설치 구성 요소 (Windows 기준)

1. **Epic Games Launcher** → Unreal Engine 5.4 이상 설치
   - 옵션(Options)에서 **Editor symbols for debugging**(디버깅용 심볼)을 함께 설치하면 크래시 콜스택 분석이 매우 쉬워집니다.
2. **Visual Studio 2022 Community 이상**
   - 워크로드: **C++를 사용한 데스크톱 개발**, **C++를 사용한 게임 개발**
   - 개별 구성 요소: 최신 MSVC v143 x64 빌드 도구, Windows 10/11 SDK, **.NET 데스크톱 개발 / .NET 6.0~8.0 런타임**(UnrealBuildTool 실행에 필요)
3. **IDE 팁**: 대형 C++ 프로젝트에서는 IntelliSense가 느릴 수 있으므로 Visual Assist 또는 JetBrains Rider 사용을 고려하면 생산성이 크게 향상됩니다.

### C++ 프로젝트 디렉터리 구조

`Games` → `Third Person` 또는 `Blank` 템플릿에서 **C++** 프로젝트로 `ActionLab`을 생성하면 다음과 같은 폴더 구조가 만들어집니다.

```text
ActionLab/
├── ActionLab.uproject          # 프로젝트 메타데이터, 엔진 버전, 플러그인 목록
├── Config/                     # INI 설정 파일 (DefaultEngine.ini, DefaultInput.ini 등)
├── Content/                    # 바이너리 에셋 (.uasset, .umap)
├── Source/
│   ├── ActionLab.Target.cs     # 게임 빌드 타깃 정의
│   ├── ActionLabEditor.Target.cs # 에디터 빌드 타깃 정의
│   └── ActionLab/              # 메인 게임 모듈
│       ├── ActionLab.Build.cs  # 모듈 의존성(Public/PrivateDependencyModuleNames)
│       ├── ActionLab.h
│       └── ActionLab.cpp
├── Binaries/                   # 컴파일된 DLL/EXE 산출물 (Git 제외)
├── Intermediate/               # UHT 생성 코드, 임시 빌드 파일 (Git 제외)
└── Saved/                      # 로그, 크래시 덤프, 자동 저장 (Git 제외)
```

> [!TIP]
> Git으로 프로젝트를 관리할 때는 `Binaries/`, `Intermediate/`, `Saved/`, `DerivedDataCache/`, `.vs/` 폴더를 `.gitignore`에 반드시 제외하고, 대용량 `.uasset`/`.umap` 파일에는 **Git LFS**를 적용하세요.

---

## 1.3 Unreal Build Tool(UBT)과 모듈 시스템

UE5의 C++ 프로젝트는 일반적인 CMake나 단순 MSVC 솔루션과 달리 **모듈(Module)** 단위로 컴파일되며, 이 전체 과정을 **Unreal Build Tool(UBT)**이 제어합니다.

### `.uproject` 파일 구조

```json
{
  "FileVersion": 3,
  "EngineAssociation": "5.4",
  "Category": "",
  "Description": "UE5 C++ 실무 학습 프로젝트",
  "Modules": [
    {
      "Name": "ActionLab",
      "Type": "Runtime",
      "LoadingPhase": "Default"
    }
  ],
  "Plugins": [
    {
      "Name": "ModelingToolsEditorMode",
      "Enabled": true,
      "TargetAllowList": ["Editor"]
    }
  ]
}
```

### `ActionLab.Build.cs`에서 모듈 의존성 관리

새 엔진 기능(예: Enhanced Input, UMG, Niagara, GameplayAbilities)을 C++에서 `#include` 하려면 먼저 `.Build.cs` 파일에 해당 모듈을 등록해야 합니다.

```csharp
using UnrealBuildTool;

public class ActionLab : ModuleRules
{
    public ActionLab(ReadOnlyTargetRules Target) : base(Target)
    {
        PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;
        CppStandard = CppStandardVersion.Cpp20; // UE 5.4+ C++20 명시

        // 다른 모듈이 이 모듈의 public 헤더를 include할 때 함께 노출되는 의존성
        PublicDependencyModuleNames.AddRange(new string[]
        {
            "Core",
            "CoreUObject",
            "Engine",
            "InputCore",
            "EnhancedInput"
        });

        // 이 모듈 내부(.cpp)에서만 사용하는 의존성
        PrivateDependencyModuleNames.AddRange(new string[]
        {
            "Slate",
            "SlateCore"
        });
    }
}
```

### Target.cs 파일과 빌드 구성(Configuration)

`ActionLabEditor.Target.cs`는 에디터용 DLL을, `ActionLab.Target.cs`는 패키징된 독립 실행 파일을 정의합니다.

```csharp
using UnrealBuildTool;
using System.Collections.Generic;

public class ActionLabEditorTarget : TargetRules
{
    public ActionLabEditorTarget(TargetInfo Target) : base(Target)
    {
        Type = TargetType.Editor;
        DefaultBuildSettings = BuildSettingsVersion.V5;
        IncludeOrderVersion = EngineIncludeOrderVersion.Unreal5_4;
        ExtraModuleNames.Add("ActionLab");
    }
}
```

| 빌드 구성 | 최적화 | 어설션(`check`) | 로그/콘솔 | 주 용도 |
|---|---|---|---|---|
| **DebugGame Editor** | 게임 모듈 비최적화 | 활성 | 활성 | C++ 브레이크포인트 및 변수 조사 |
| **Development Editor** | 균형 최적화 | 활성 | 활성 | 평소 에디터 작업 및 PIE 테스트 |
| **Development** | 균형 최적화 | 활성 | 활성 | QA 빌드, 프로파일링(Unreal Insights) |
| **Shipping** | 최대 최적화 | 비활성 | 기본 비활성 | 최종 출시/배포 빌드 |

> [!WARNING]
> `.Build.cs`나 `.uproject`를 수정하거나 헤더 파일을 수동으로 추가/삭제했다면 `.uproject` 파일을 우클릭하고 **Generate Visual Studio project files**를 실행해 솔루션과 프로젝트를 다시 생성해야 IDE가 변경 사항을 인식합니다.

---

## 1.4 Live Coding vs 전체 빌드, 그리고 C++ 프로젝트 컴파일 워크플로

UE5 에디터는 실행 중에도 C++ 코드 변경 사항을 빠르게 반영할 수 있는 **Live Coding(`Ctrl + Alt + F11`)** 기능을 제공합니다.

| 상황 | 권장 빌드 방식 | 이유 |
|---|---|---|
| `.cpp` 내부 로직, 수치, 로그 수정 | **Live Coding** (`Ctrl + Alt + F11`) | 에디터 재시작 없이 수 초 내 반영 |
| `UPROPERTY` / `UFUNCTION` 추가·삭제 | **에디터 종료 후 전체 빌드** | 리플렉션 데이터 및 CDO 레이아웃 변경 필요 |
| 새 C++ 클래스(.h/.cpp) 생성 및 상속 구조 변경 | **에디터 종료 후 전체 빌드** | Live Coding 패치만으로는 블루프린트/에셋 직렬화 꼬임 위험 |
| 패키징 전 최종 검증 | **에디터 종료 후 전체 빌드** | 실제 바이너리 일치성 보장 |

> [!CAUTION]
> Live Coding은 에디터 세션에 임시 패치 DLL을 주입하는 방식이므로, **헤더의 메모리 레이아웃(`UPROPERTY` 추가/순서 변경)**을 바꾼 상태로 저장하면 에셋이 손상되거나 다음 실행 시 크래시가 발생할 수 있습니다. 헤더 변경 후에는 반드시 에디터를 닫고 IDE에서 빌드하세요.

명령줄에서 직접 빌드할 때는 `Build.bat`을 호출하면 됩니다.

```bash
# Windows PowerShell 기준 (엔진 설치 경로에 맞게 수정)
& "C:\Program Files\Epic Games\UE_5.4\Engine\Build\BatchFiles\Build.bat" `
    ActionLabEditor Win64 Development `
    -Project="C:\Projects\ActionLab\ActionLab.uproject" `
    -WaitMutex -FromMsBuild
```

빌드 로그가 아래와 같이 끝나면 정상적으로 컴파일된 것입니다.

```text
Using Unreal Build Tool...
Building ActionLabEditor...
[1/4] Compile [x64] Module.ActionLab.cpp
[2/4] Link [x64] UnrealEditor-ActionLab.dll
[3/4] WriteMetadata ActionLabEditor.target
Result: Succeeded
Total execution time: 8.42 seconds
```

---

## 1.5 UE5 에디터 핵심 인터페이스와 좌표계

### 핵심 패널 구성

- **Viewport(뷰포트)**: 3D 씬 배치 및 탐색. `우클릭 + WASD`로 비행 이동, `Q/E`로 상하 이동, `F`로 선택 액터 포커스.
- **Outliner(아웃라이너)**: 현재 월드(레벨)에 배치된 모든 액터의 계층 트리. 폴더로 깔끔하게 정리하는 습관이 중요합니다.
- **Details(디테일)**: 선택한 액터나 컴포넌트의 `UPROPERTY` 값을 실시간 편집.
- **Content Browser(콘텐츠 브라우저)**: `Ctrl + Space`로 드로어 형태로 호출. 에셋 생성, 이름 변경, 폴더 이동을 담당합니다.
- **Output Log(출력 로그)**: `UE_LOG` 메시지와 엔진 경고/에러를 확인하는 창.

### 언리얼 엔진의 좌표계와 단위

UE5는 **왼손 좌표계(Left-Handed Z-Up)**를 사용하며, 기본 거리 단위는 **센티미터(cm)**입니다.

| 축 | 방향 | 회전 이름 (`FRotator`) | Unity와 비교 |
|---|---|---|---|
| **+X** | 전방(Forward) | **Roll** (X축 회전) | Unity는 +Z가 전방 |
| **+Y** | 우측(Right) | **Pitch** (Y축 회전) | Unity는 +X가 우측 |
| **+Z** | 상방(Up) | **Yaw** (Z축 회전) | Unity는 +Y가 상방 |

> [!TIP]
> C++에서 `FRotator` 생성자의 파라미터 순서는 `(Pitch, Yaw, Roll)`입니다. X, Y, Z 순서인 `FVector(X, Y, Z)`와 다르므로 초기에 자주 헷갈립니다!

---

## 1.6 첫 번째 C++ 로그 출력과 콘솔 명령 확인

C++ 모듈을 이해하고 있는지 확인하는 가장 좋은 방법은 `GameMode`나 `Actor`의 `BeginPlay()`에서 커스텀 로그 카테고리를 출력해 보는 것입니다.

### `ActionLab.h` — 커스텀 로그 카테고리 선언

```cpp
#pragma once

#include "CoreMinimal.h"

// 커스텀 로그 카테고리 선언 (이름, 기본 상세도, 컴파일 타임 최대 상세도)
DECLARE_LOG_CATEGORY_EXTERN(LogActionLab, Log, All);
```

### `ActionLab.cpp` — 커스텀 로그 카테고리 정의

```cpp
#include "ActionLab.h"
#include "Modules/ModuleManager.h"

DEFINE_LOG_CATEGORY(LogActionLab);

IMPLEMENT_PRIMARY_GAME_MODULE(FDefaultGameModuleImpl, ActionLab, "ActionLab");
```

### 로그 출력 예시

```cpp
#include "ActionLab.h"

// 다양한 상세도(Verbosity)로 Output Log에 기록
UE_LOG(LogActionLab, Log, TEXT("게임 모듈이 초기화되었습니다. 엔진 버전: %s"), TEXT("UE 5.4"));
UE_LOG(LogActionLab, Warning, TEXT("현재 체력이 낮습니다: %.1f"), 18.5f);
UE_LOG(LogActionLab, Error, TEXT("필수 데이터 에셋을 찾을 수 없습니다!"));

// 화면 좌상단에 디버그 메시지 출력 (개발 중 빠른 확인용)
if (GEngine)
{
    GEngine->AddOnScreenDebugMessage(
        -1,                     // Key (-1이면 새 줄 추가)
        5.0f,                   // 표시 시간(초)
        FColor::Cyan,           // 글자 색상
        TEXT("ActionLab Ready!")
    );
}
```

Output Log에는 다음과 같이 출력됩니다.

```text
LogActionLab: 게임 모듈이 초기화되었습니다. 엔진 버전: UE 5.4
LogActionLab: Warning: 현재 체력이 낮습니다: 18.5
LogActionLab: Error: 필수 데이터 에셋을 찾을 수 없습니다!
```

### 자주 쓰는 에디터 콘솔 명령 (`` ` `` 키)

- `stat fps` : 현재 FPS와 프레임 시간(ms) 표시
- `stat unit` : Game / Draw / RHIT / GPU 스레드별 소요 시간 표시
- `showflag.Collision 1` : 월드 내 콜리전 와이어프레임 시각화
- `Log LogActionLab Verbose` : 런타임에 특정 로그 카테고리의 출력 상세도 변경

---

## 요약

- UE5는 **Nanite, Lumen, World Partition, Chaos/Niagara/MetaSound**를 통합한 고사양 C++20 기반 게임 엔진이다.
- 프로젝트는 **모듈(`Build.cs`)**과 **타깃(`Target.cs`)**으로 구성되며, 새 엔진 기능을 쓰려면 `.Build.cs`에 모듈 의존성을 먼저 추가해야 한다.
- `.cpp` 내부 로직 수정은 **Live Coding**으로 빠르게 확인하고, 헤더의 `UPROPERTY`/`UFUNCTION`이나 클래스 구조가 바뀌면 **에디터를 닫고 전체 빌드**한다.
- UE5는 **왼손 좌표계, +X 전방, +Y 우측, +Z 상방, 1단위 = 1cm**를 사용하며, `FRotator` 생성자 인자는 `(Pitch, Yaw, Roll)` 순서다.
- 프로젝트 전용 로그 카테고리(`DECLARE_LOG_CATEGORY_EXTERN` / `DEFINE_LOG_CATEGORY`)를 초기부터 정의하면 디버깅과 필터링이 훨씬 쉬워진다.

---

## 연습문제

1. 빈 C++ 프로젝트 `ActionLab`을 UE 5.4+로 생성하고 `ActionLab.Build.cs`에 `CppStandard = CppStandardVersion.Cpp20;`을 추가한 뒤, `.uproject`에서 프로젝트 파일을 재생성하고 정상 컴파일되는지 확인하세요.
2. `LogActionLab` 커스텀 로그 카테고리를 정의하고, 에디터에서 PIE 실행 시 **Output Log**에 `Display`, `Warning`, `Error` 수준의 로그를 각각 한 줄씩 출력해 필터링 기능을 테스트해 보세요.
3. 뷰포트에서 `Cube` 액터 하나를 `(100, 0, 100)`에 배치하고, `stat fps`와 `stat unit` 콘솔 명령을 입력해 현재 환경에서 Game/Draw/GPU 스레드 중 어디가 가장 많은 시간을 쓰는지 확인하세요.
4. `.gitignore` 파일을 작성하여 `Binaries/`, `Intermediate/`, `Saved/`, `DerivedDataCache/`, `.vs/`가 Git 추적에서 제외되도록 설정하세요.

---

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. Actor와 Component, UObject 아키텍처 ▶](ch02-Actor와Component_UObject아키텍처.md)
