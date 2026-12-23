# 1장. Unity 엔진 개요와 에디터 입문

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. GameObject와 Component 아키텍처 ▶](ch02-GameObject와Component아키텍처.md)

---

## 학습 목표

이 장을 마치면 다음을 할 수 있습니다.

- Unity 엔진의 내부 구조(런타임, C# 스크립팅, 렌더 파이프라인)와 **Unity 6 LTS**의 주요 특징을 설명할 수 있다.
- Unity Hub로 Unity 6 LTS와 코드 에디터를 설치하고, 프로젝트 목적에 맞는 템플릿(URP 2D/3D)을 선택할 수 있다.
- Scene, Game, Hierarchy, Inspector, Project, Console 창의 역할과 핵심 단축키를 익혀 에디터를 능숙하게 다룰 수 있다.
- 협업과 유지보수에 유리한 프로젝트 폴더 구조, 버전 관리(`.gitignore`), 에디터 설정을 구성할 수 있다.

---

## 1.1 Unity 엔진이란 무엇인가?

Unity는 2D·3D 게임뿐 아니라 시뮬레이션, 건축 시각화, XR(VR/AR) 애플리케이션까지 제작할 수 있는 크로스플랫폼 실시간 엔진입니다. 개발자는 **C#**으로 게임 로직을 작성하고, Unity 에디터에서 씬·에셋·물리·조명·애니메이션·UI를 통합적으로 조립한 뒤 Windows, macOS, Linux, Android, iOS, Web, 콘솔 등 다양한 플랫폼으로 빌드할 수 있습니다.

### 엔진 내부 계층 이해하기

Unity의 동작을 크게 네 층으로 나누어 보면 전체 그림이 명확해집니다.

1. **네이티브 코어 엔진(C++):** 메모리 관리, 렌더링 파이프라인, 물리 엔진(PhysX / Box2D), 오디오, 씬 그래프, 직렬화 등 고성능 연산을 담당합니다.
2. **스크립팅 런타임(C# / .NET):** 개발자가 작성하는 `MonoBehaviour`, `ScriptableObject` 등의 C# 코드가 실행되는 계층입니다. 에디터에서는 Mono 기반으로 빠르게 컴파일하고, 릴리스 빌드에서는 **IL2CPP**(C# IL → C++ 변환 후 네이티브 컴파일)를 선택해 성능과 보안을 높일 수 있습니다.
3. **에디터 도구(Unity Editor):** 시각적으로 오브젝트를 배치하고, 프로파일링하고, 패키지를 관리하는 저작 환경입니다.
4. **에셋·패키지 생태계:** Input System, Cinemachine, Addressables, URP, AI Navigation 등 모듈화된 공식 패키지를 Unity Package Manager(UPM)로 필요한 만큼만 설치해 사용합니다.

> **참고:** Unity 6 LTS(`6000.0 LTS` 계열)부터는 기존 `2022.3 LTS` 식 연도 표기 대신 세대 번호 체계를 사용합니다. **URP(Universal Render Pipeline)**가 사실상 표준 파이프라인으로 자리 잡았으며, UI Toolkit의 런타임 안정화, 멀티스레드 성능 개선, Build Profiles 도입 등 실무 생산성이 크게 향상되었습니다.

### 렌더 파이프라인 비교

새 프로젝트를 만들 때 가장 먼저 마주하는 선택지가 렌더 파이프라인입니다.

| 파이프라인 | 주요 대상 | 특징 및 장점 | 선택 기준 |
| --- | --- | --- | --- |
| **URP (Universal)** | 모바일, 인디 2D/3D, PC, Web, XR | 가볍고 확장성이 뛰어나며 Shader Graph·2D Renderer·Post-Processing 완벽 지원 | **대부분의 신규 프로젝트 권장** |
| **HDRP (High Definition)** | 하이엔드 PC, 콘솔, 사실적 시뮬레이션 | 레이 트레이싱, 고급 볼류메트릭, 물리 기반 라이팅 최적화 | 고사양 타깃 및 극실사 그래픽 필수 시 |
| **Built-in (레거시)** | 기존 구형 프로젝트 유지보수 | 오래된 에셋 호환성이 좋으나 신규 기능 추가 종료 | 레거시 프로젝트 외 신규 사용 비권장 |

---

## 1.2 개발 환경 구축: Unity Hub와 Unity 6 LTS

Unity는 여러 프로젝트가 서로 다른 엔진 버전을 요구하는 경우가 많으므로, 반드시 **Unity Hub**를 통해 버전을 관리합니다.

### 설치 순서

1. Unity 공식 사이트에서 **Unity Hub**를 설치하고 로그인합니다.
2. **Installs → Install Editor**에서 **Unity 6 LTS** 버전을 선택합니다.
3. 추가 모듈(Add modules)에서 필요한 항목만 선택해 설치 시간을 줄입니다.
   - **필수:** 개발 중인 OS에 맞는 Build Support(Windows/Mac), Documentation(선택)
   - **코드 에디터:** Microsoft Visual Studio Community 2022 (또는 별도로 JetBrains Rider / VS Code + C# Dev Kit)
   - **모바일 빌드 예정 시:** Android Build Support(OpenJDK, SDK & NDK Tools 포함) 또는 iOS Build Support(macOS 전용)
4. **Projects → New project**를 클릭해 이 책의 실습용 프로젝트를 생성합니다.
   - **템플릿:** `Universal 3D` (2D 전용 실습 시에는 `Universal 2D` 프로젝트도 하나 더 생성 가능)
   - **Project name:** `UnityFoundations`
   - **Location:** **한글과 공백이 없는 짧은 경로** 권장 (예: `C:\UnityProjects\UnityFoundations`)

> **경고:** Windows 환경에서 프로젝트 경로에 한글, 공백, 또는 너무 깊은 하위 폴더가 포함되면 일부 Android NDK/Gradle 빌드 도구나 외부 스크립팅 도구에서 예기치 않은 경로 오류가 발생할 수 있습니다.

### 외부 코드 에디터 연결 확인

Unity 에디터 상단 메뉴에서 `Edit → Preferences → External Tools`로 이동해 **External Script Editor**가 Visual Studio 2022, Rider, 또는 VS Code로 지정되어 있는지 확인합니다. 자동 완성과 오류 밑줄이 정상 동작하려면 에디터와 IDE의 연결이 가장 중요합니다.

---

## 1.3 Unity 에디터 인터페이스 완전 정복

Unity 에디터는 도킹(Docking) 가능한 여러 창으로 구성됩니다. 기본 레이아웃에서 반드시 익혀야 할 핵심 창 6가지는 다음과 같습니다.

| 창 이름 | 역할 | 실무 활용 팁 |
| --- | --- | --- |
| **Scene** | 3D/2D 월드를 편집하고 오브젝트를 배치하는 작업 공간 | 기즈모(Gizmo), 와이어프레임, 2D 토글 버튼 활용 |
| **Game** | 실제 플레이어가 보게 될 카메라 화면과 플레이 테스트 창 | 해상도 드롭다운에서 `16:9` / `1920x1080` 등 고정 비율 설정 |
| **Hierarchy** | 현재 열린 씬(Scene)의 모든 `GameObject`를 계층 트리로 표시 | 빈 오브젝트를 폴더처럼 사용해 씬을 구역별로 정리 |
| **Inspector** | 선택한 오브젝트·에셋의 컴포넌트와 직렬화 필드 편집 | 우상단 자물쇠(Lock) 아이콘으로 창을 고정해 드래그 앤 드롭 편리화 |
| **Project** | 디스크의 `Assets/` 및 `Packages/` 폴더 파일 탐색기 | 우클릭 → `Show in Explorer`로 실제 파일 경로 즉시 확인 |
| **Console** | `Debug.Log`, 경고, 컴파일 오류, 런타임 예외 출력 | `Collapse`(중복 묶기)와 `Error Pause`(오류 시 일시정지) 적극 활용 |

### Scene 뷰 이동과 조작 단축키

Scene 뷰에서 빠르게 움직일 수 있어야 레벨 디자인과 디버깅 속도가 확연히 올라갑니다.

| 조작 | 기능 |
| --- | --- |
| `Q` / `W` / `E` / `R` / `T` | Hand(화면 이동) / Move(이동) / Rotate(회전) / Scale(크기) / Rect(2D·UI) 도구 |
| `F` | Hierarchy 또는 Scene에서 선택한 오브젝트로 카메라 포커스 이동 |
| 마우스 우클릭 + `W/A/S/D` (`Q/E`) | FPS 게임처럼 시점 회전 및 자유 비행 (`Shift` 가속) |
| 마우스 휠 드래그 | 화면 평행 이동(Pan) |
| `Alt` + 좌클릭 드래그 | 현재 포커스 지점을 중심으로 궤도 회전(Orbit) |
| `Ctrl + P` (`Cmd + P`) | Play Mode 진입/종료 |
| `Ctrl + Shift + P` | Play Mode 일시정지/재개 |
| `Ctrl + D` | 선택한 GameObject 또는 에셋 복제 |

> **팁:** Play Mode 상태에서 Inspector 값을 수정해 테스트하는 것은 매우 편리하지만, **Play Mode를 종료하면 씬의 변경 사항이 모두 초기화**됩니다. 실수로 Play Mode에서 긴 작업을 하지 않도록 `Edit → Preferences → Colors → Playmode tint`에서 상단 바 색상을 연한 파란색이나 붉은색으로 바꿔 두는 것이 현업의 기본 습관입니다.

---

## 1.4 프로젝트 디렉터리 구조와 Git 버전 관리

Unity 프로젝트를 디스크에서 열어 보면 여러 폴더가 보입니다. 이 중 어떤 폴더가 직접 관리할 소스이고, 어떤 폴더가 재생성 가능한 캐시인지 반드시 구분해야 합니다.

### 루트 폴더 역할

| 폴더 | 역할 | Git 포함 여부 |
| --- | --- | --- |
| `Assets/` | 씬, 스크립트, 프리팹, 텍스처, 오디오, 머티리얼 등 실제 게임 에셋 | **포함** |
| `Packages/` | `manifest.json`, `packages-lock.json` 등 패키지 의존성 정보 | **포함** |
| `ProjectSettings/` | 태그, 레이어, 물리 설정, 입력 설정, 빌드 설정 등 | **포함** |
| `Library/` | 임포트된 에셋 캐시 및 컴파일 중간 산출물 (용량이 매우 큼) | **제외** |
| `Temp/` | 에디터 실행 중 임시 파일 | **제외** |
| `Logs/`, `Obj/`, `Build/` | 로그, IDE 중간 빌드, 최종 빌드 결과물 | **제외** |

### `.meta` 파일의 중요성

Unity는 `Assets/` 안의 **모든 파일과 폴더마다 동일한 이름의 `.meta` 파일**을 생성합니다. `.meta` 파일 안에는 고유 식별자(**GUID**)와 임포트 설정이 들어 있습니다.

- 씬이나 프리팹은 파일 경로가 아니라 이 **GUID**로 에셋을 참조합니다.
- 따라서 파일 이름을 바꾸거나 폴더를 옮길 때는 **반드시 Unity 에디터의 Project 창 안에서 이동**하거나, 탐색기에서 옮길 때 `.meta` 파일도 함께 옮겨야 참조가 깨지지 않습니다(Missing Reference 방지).
- Git을 쓸 때는 `.meta` 파일을 절대 삭제하거나 무시하지 말고 항상 원본 파일과 함께 커밋해야 합니다.

### 권장 `Assets/` 내부 폴더 구조

프로젝트가 커져도 한눈에 찾을 수 있도록 기능과 유형을 절충한 구조를 권장합니다.

```text
Assets/
  _Project/                 # 외부 에셋과 내 프로젝트를 구분하는 최상위 폴더
    Art/
      Materials/
      Models/
      Sprites/
      Textures/
    Audio/
      BGM/
      SFX/
    Prefabs/
    Scenes/
      Ch01_Intro.unity
    ScriptableObjects/
    Scripts/
      Core/
      Gameplay/
      UI/
    Settings/               # URP Asset, Input Actions 등
  ThirdParty/               # Asset Store 등에서 가져온 외부 패키지
```

### 실무용 `.gitignore` 핵심 항목

```gitignore
/[Ll]ibrary/
/[Tt]emp/
/[Oo]bj/
/[Bb]uild/
/[Bb]uilds/
/[Ll]ogs/
/[Uu]ser[Ss]ettings/

# IDE 자동 생성 파일
.vs/
.vscode/
.idea/
*.csproj
*.sln
*.user
*.pidb
*.booproj
```

---

## 1.5 첫 씬 구성과 첫 C# 스크립트 실행하기

이제 실제로 빈 씬에서 큐브 하나를 만들고, C# 스크립트로 회전시키며 Console 로그를 확인해 보겠습니다.

1. `Assets/_Project/Scenes/`에 새 씬 `Ch01_Intro`를 생성하고 엽니다.
2. `Hierarchy` 창에서 우클릭 → `3D Object → Cube`를 추가합니다.
3. Inspector의 `Transform`에서 `Position`을 `(0, 0, 0)`으로 초기화합니다(우측 점 3개 메뉴 → `Reset`).
4. `Assets/_Project/Scripts/`에서 우클릭 → `Create → Scripting → MonoBehaviour Script`를 선택하고 이름을 `SimpleSpinner`로 지정합니다.
5. 파일을 열어 아래 코드를 작성합니다.

```csharp
using UnityEngine;

namespace UnityFoundations.Ch01
{
    /// <summary>
    /// 연결된 GameObject를 Y축 기준으로 일정 속도로 회전시키는 간단한 컴포넌트입니다.
    /// </summary>
    public class SimpleSpinner : MonoBehaviour
    {
        [SerializeField] private float rotationSpeed = 45f;

        private void Start()
        {
            Debug.Log($"{gameObject.name} 회전 시작! 속도: {rotationSpeed}도/초", this);
        }

        private void Update()
        {
            transform.Rotate(0f, rotationSpeed * Time.deltaTime, 0f, Space.Self);
        }
    }
}
```

### 코드 핵심 포인트

- `namespace UnityFoundations.Ch01`: 클래스 이름 충돌을 방지하고 장별·모듈별 코드를 깔끔하게 구분합니다.
- **파일 이름과 클래스 이름 일치:** Unity에서는 `SimpleSpinner.cs` 파일 안에 `public class SimpleSpinner : MonoBehaviour`가 반드시 같은 이름으로 존재해야 Inspector에 붙일 수 있습니다.
- `[SerializeField] private float rotationSpeed = 45f;`: `private`로 캡슐화를 유지하면서도 Inspector에서 값을 조절할 수 있게 노출합니다.
- `Time.deltaTime`: 이전 프레임과 현재 프레임 사이의 경과 시간(초)입니다. 회전 속도에 곱해 주면 60 FPS 환경이든 144 FPS 환경이든 **항상 초당 45도**로 동일하게 회전합니다.
- `Debug.Log(..., this)`: 두 번째 인자로 `this`를 넘기면 Console에서 해당 로그를 클릭했을 때 **어떤 GameObject가 출력했는지 Hierarchy에서 즉시 강조**됩니다.

### 예상 실행 결과

`SimpleSpinner` 스크립트를 Hierarchy의 `Cube`에 드래그해 붙인 뒤 `Ctrl + P`로 Play Mode를 실행하면, 큐브가 부드럽게 회전하며 Console 창에 아래와 같은 로그가 1회 출력됩니다.

```text
[12:04:11] Cube 회전 시작! 속도: 45도/초
UnityEngine.Debug:Log (object,UnityEngine.Object)
UnityFoundations.Ch01.SimpleSpinner:Start () (at Assets/_Project/Scripts/SimpleSpinner.cs:14)
```

---

## 1.6 Unity Package Manager(UPM) 기초

에디터 상단 메뉴 `Window → Package Manager`에서는 Unity 공식 패키지 및 외부 패키지를 설치·업데이트·제거할 수 있습니다.

- **In Project:** 현재 프로젝트에 설치된 패키지 목록
- **Unity Registry:** Unity가 공식 제공하는 패키지(Input System, Cinemachine, Addressables, Test Framework 등)
- **My Assets:** Unity Asset Store에서 구매/추가한 에셋

> **주의:** 프로젝트 도중 패키지의 메이저 버전을 함부로 올리면 API 변경으로 컴파일 오류가 발생할 수 있습니다. 패키지 업데이트 전에는 반드시 Git 커밋으로 복구 지점을 만들어 두세요.

---

## 1.7 자주 하는 실수와 모범 사례

### 흔한 실수

1. **한글·공백 경로에 프로젝트 생성:** 외부 빌드 도구가 깨지는 가장 흔한 원인입니다.
2. **Play Mode에서 씬을 열심히 편집:** Play Mode를 끄는 순간 모든 수정이 날아갑니다. Playmode tint를 꼭 설정하세요.
3. **외부 탐색기에서 `.meta` 파일 누락 이동:** 프리팹과 씬의 스크립트·머티리얼 참조가 모두 `Missing`으로 깨집니다.
4. **모든 스크립트와 에셋을 `Assets/` 루트에 방치:** 파일이 50개만 넘어가도 검색과 협업이 급격히 어려워집니다.

### 모범 사례 체크리스트

- [ ] 프로젝트 경로는 영문·숫자·밑줄만 사용한다.
- [ ] `Assets/_Project/` 아래에 자체 에셋과 `ThirdParty/`를 명확히 분리한다.
- [ ] Playmode tint 색상을 눈에 띄게 설정한다.
- [ ] 에디터 시작 직후 Git 저장소를 초기화하고 Unity용 `.gitignore`를 적용한다.
- [ ] Inspector에 노출할 변수는 `public` 남발 대신 `[SerializeField] private`를 기본으로 사용한다.

---

## 요약

- Unity는 C++ 네이티브 코어와 C# 스크립팅 런타임이 결합된 크로스플랫폼 엔진이며, Unity 6 LTS에서는 **URP**가 표준 렌더 파이프라인입니다.
- **Scene / Game / Hierarchy / Inspector / Project / Console**의 6개 기본 창과 단축키(`Q/W/E/R`, `F`, `Ctrl+P`)는 모든 작업의 기반입니다.
- `Assets/`, `Packages/`, `ProjectSettings/`와 모든 `.meta` 파일은 버전 관리 대상이며, `Library/` 등 캐시 폴더는 `.gitignore`로 제외합니다.
- `MonoBehaviour` 스크립트는 파일명과 클래스명이 일치해야 하며, 프레임 독립적인 동작을 위해 `Time.deltaTime`을 곱합니다.

---

## 연습문제

1. `UnityFoundations` 프로젝트에 `Assets/_Project/Scenes/Ch01_Intro.unity` 씬을 만들고, 바닥(`Plane`) 위에 서로 다른 색상의 큐브 3개를 배치해 보세요.
2. `SimpleSpinner` 스크립트를 확장해 회전 축(`Vector3 rotationAxis`)도 Inspector에서 바꿀 수 있게 수정하고, 3개의 큐브가 각기 다른 축과 속도로 회전하도록 설정하세요.
3. Project 창에서 `SimpleSpinner.cs`의 이름을 탐색기가 아닌 Unity 에디터 안에서 변경해 보고, 큐브에 연결된 컴포넌트 참조가 깨지지 않는 이유를 `.meta` 파일의 GUID 관점에서 설명해 보세요.
4. Play Mode에서 `rotationSpeed` 값을 `180`으로 변경해 본 뒤 Play Mode를 종료하면 값이 어떻게 되는지 확인하고, 이를 런타임 테스트에 안전하게 활용하는 방법을 정리해 보세요.

---

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. GameObject와 Component 아키텍처 ▶](ch02-GameObject와Component아키텍처.md)
