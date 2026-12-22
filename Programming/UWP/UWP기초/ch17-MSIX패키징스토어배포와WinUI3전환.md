# 17장. MSIX 패키징, 스토어 배포와 WinUI 3 전환

📖 [◀ 이전: 16장. 알림, 백그라운드 작업과 다중 창](ch16-알림백그라운드작업과다중창.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 포커스 메모 앱 ▶](ch18-실전프로젝트포커스메모앱.md)

---

앱 개발의 마지막 단계는 완성된 코드를 안정적으로 패키징하고 서명해 사용자에게 배포하는 일입니다. UWP는 **MSIX** 패키징 포맷을 표준으로 사용해 깔끔한 설치·업데이트·제거 경험을 제공하며, Microsoft Store와 사내 사이드로딩(Sideloading) 배포를 모두 지원합니다.

한편 오늘날 신규 Windows 데스크톱 앱 개발에서는 **WinUI 3(Windows App SDK)**가 주류 플랫폼으로 자리 잡았습니다. 따라서 기존 UWP 앱을 유지보수하는 개발자라면 배포 파이프라인뿐 아니라, 언제 어떻게 WinUI 3로 전환할지에 대한 현실적인 마이그레이션 전략도 함께 이해하고 있어야 합니다. 이 장에서는 MSIX 패키징과 서명, 스토어 배포 체크리스트, 그리고 UWP에서 WinUI 3로의 단계별 전환 방법을 다룹니다.

---

## 17.1 MSIX 패키징의 이해

**MSIX**는 기존의 `.appx`, MSI, ClickOnce 설치 기술의 장점을 결합해 Microsoft가 설계한 현대적 Windows 앱 패키징 포맷입니다. 앱 파일, 리소스, 매니페스트(`AppxManifest.xml`), 디지털 서명을 하나의 컨테이너에 담아 배포합니다.

### MSIX의 핵심 장점

- **신뢰성 있는 설치 및 제거**: 레지스트리와 파일 시스템을 가상화·추적해 앱 제거 시 잔여 파일이 거의 남지 않습니다.
- **차분 업데이트(Differential Update)**: 앱이 업데이트될 때 변경된 64KB 블록만 내려받아 네트워크 대역폭을 절약합니다.
- **디지털 서명 필수**: 모든 MSIX 패키지는 신뢰할 수 있는 인증서로 서명되어야 설치할 수 있어 무결성과 출처를 보장합니다.
- **아키텍처 번들링**: x86, x64, ARM64 빌드를 하나의 번들로 묶어 사용자 PC에 맞는 바이너리만 설치되게 할 수 있습니다.

### 주요 패키지 확장자 정리

| 확장자 | 용도 | 비고 |
| :--- | :--- | :--- |
| `.msix` | 단일 아키텍처 앱 패키지 | x64, x86, ARM64 중 하나 |
| `.msixbundle` | 다중 아키텍처 번들 | 사내 배포 및 오프라인 설치에 유용 |
| `.msixupload` | Microsoft Store 제출용 파일 | 번들 + 심볼(`.appxsym`) 포함 |
| `.appinstaller` | 자동 업데이트 메타데이터 XML | 웹/파일 서버 사이드로딩 시 활용 |

### `Package.appxmanifest` 배포 전 핵심 항목

배포 직전에 반드시 확인해야 할 매니페스트 항목은 다음과 같습니다.

```xml
<Identity
  Name="12345Contoso.FocusMemo"
  Publisher="CN=ABCD1234-5678-90EF-1234-567890ABCDEF"
  Version="1.2.0.0" />

<Properties>
  <DisplayName>포커스 메모</DisplayName>
  <PublisherDisplayName>Contoso Labs</PublisherDisplayName>
  <Logo>Assets\StoreLogo.png</Logo>
</Properties>

<Resources>
  <Resource Language="ko-KR" />
  <Resource Language="en-US" />
</Resources>
```

> **참고**: `Version`은 `Major.Minor.Build.Revision` 4자리 형식이며, UWP 스토어 배포에서는 보통 네 번째 자리(`Revision`)를 Microsoft Store가 예약하므로 `0`으로 유지합니다. 매번 새 버전을 제출할 때는 반드시 이전보다 높은 버전 번호로 올리세요.

---

## 17.2 MSIX 생성 및 디지털 서명

MSIX 패키지를 생성하는 가장 간편한 방법은 Visual Studio의 게시 마법사를 사용하는 것이며, CI/CD 자동화 환경에서는 MSBuild와 `SignTool.exe` 같은 명령줄 도구를 함께 사용합니다.

### Visual Studio 게시 마법사 흐름

1. 솔루션 탐색기에서 UWP 프로젝트를 우클릭하고 **게시(Publish) → 앱 패키지 만들기(Create App Packages)**를 선택합니다.
2. 배포 대상을 선택합니다.
   - **Microsoft Store**: Partner Center에 예약한 앱 이름과 연결해 `.msixupload`를 생성합니다.
   - **사이드로딩(Sideloading)**: 사내 배포나 테스트용 `.msix`/`.msixbundle`을 생성합니다.
3. 서명 인증서를 지정합니다(사이드로딩 시).
   - 테스트용이라면 **임시 인증서 생성**으로 `.pfx`를 만듭니다.
   - 실제 사내 배포라면 사내 CA 또는 공인 코드 서명 인증서를 선택합니다.
4. 출력 아키텍처를 선택합니다. 데스크톱 대상이라면 일반적으로 `x64`와 `ARM64`를 **Release** 구성으로 포함합니다.
5. **만들기**를 클릭하면 패키지 생성과 함께 선택적으로 **Windows 앱 인증 키트(WACK)**를 바로 실행할 수 있습니다.

### 명령줄에서 패키징·서명하기(CI/CD 참고)

Windows SDK에 포함된 `MakeAppx.exe`와 `SignTool.exe`를 사용하면 스크립트로 패키징과 서명을 자동화할 수 있습니다.

```powershell
# 1. 개발용 자체 서명 인증서 생성 (최초 1회)
$cert = New-SelfSignedCertificate `
    -Type Custom `
    -Subject "CN=ContosoDev" `
    -KeyUsage DigitalSignature `
    -FriendlyName "FocusMemo Dev Cert" `
    -CertStoreLocation "Cert:\CurrentUser\My" `
    -TextExtension @("2.5.29.37={text}1.3.6.1.5.5.7.3.3", "2.5.29.19={text}")

# 2. PFX 파일로 내보내기
$password = ConvertTo-SecureString -String "ChangeMe123!" -Force -AsPlainText
Export-PfxCertificate -Cert $cert -FilePath ".\FocusMemoDev.pfx" -Password $password

# 3. 폴더 내용을 .msix 패키지로 패킹
& "C:\Program Files (x86)\Windows Kits\10\bin\10.0.22621.0\x64\makeappx.exe" pack `
    /d ".\AppFiles" `
    /p ".\FocusMemo_1.2.0.0_x64.msix"

# 4. SignTool로 디지털 서명 (타임스탬프 포함 권장)
& "C:\Program Files (x86)\Windows Kits\10\bin\10.0.22621.0\x64\signtool.exe" sign `
    /fd SHA256 `
    /a `
    /f ".\FocusMemoDev.pfx" `
    /p "ChangeMe123!" `
    /tr "http://timestamp.digicert.com" `
    /td SHA256 `
    ".\FocusMemo_1.2.0.0_x64.msix"
```

> **주의**: 실제 배포용 `.pfx` 파일과 비밀번호는 절대로 Git 저장소에 커밋하지 마세요. Azure DevOps Secure Files, GitHub Actions Secrets 또는 HSM 기반 서명 서비스(Azure Trusted Signing 등)를 사용해야 합니다.

### 사내 자동 업데이트(`.appinstaller`) 구성

Microsoft Store를 거치지 않는 사내 배포 환경에서는 `.appinstaller` XML 파일을 웹 서버나 공유 폴더에 함께 두어 앱 실행 시 자동 업데이트를 유도할 수 있습니다.

```xml
<?xml version="1.0" encoding="utf-8"?>
<AppInstaller
    xmlns="http://schemas.microsoft.com/appx/appinstaller/2018"
    Version="1.2.0.0"
    Uri="https://intranet.contoso.com/apps/FocusMemo.appinstaller">
  <MainBundle
      Name="12345Contoso.FocusMemo"
      Publisher="CN=ContosoDev"
      Version="1.2.0.0"
      Uri="https://intranet.contoso.com/apps/FocusMemo_1.2.0.0.msixbundle" />
  <UpdateSettings>
    <OnLaunch HoursBetweenUpdateChecks="12" ShowPrompt="true" />
  </UpdateSettings>
</AppInstaller>
```

사용자가 `.appinstaller` 링크를 통해 앱을 한 번 설치하면, 이후에는 12시간 간격으로 실행 시 새 버전 여부를 확인하고 변경된 블록만 내려받아 업데이트합니다.

---

## 17.3 Microsoft Store 배포 체크리스트

Microsoft Store에 앱을 등록하면 Store가 패키지를 자체 인증서로 다시 서명하므로 별도의 유료 코드 서명 인증서를 구매하지 않아도 됩니다. 대신 심사 통과를 위해 아래 항목을 꼼꼼히 점검해야 합니다.

### 필수 준비 체크리스트

- **Partner Center 앱 이름 예약**: 개발자 계정으로 앱 이름을 미리 예약하고 Visual Studio 프로젝트와 연결합니다(이때 `Identity Name`, `Publisher`가 자동 갱신됩니다).
- **WACK(Windows App Certification Kit) 통과**: 로컬에서 Debug가 아닌 **Release** 빌드를 기준으로 WACK 테스트를 실행해 오류(Failed)가 0건인지 확인합니다.
- **시각 자산(Visual Assets) 완성**: `StoreLogo`, `Square44x44Logo`, `Square150x150Logo`, `Wide310x150Logo`, `SplashScreen`이 깨지지 않도록 배율별(`scale-100`, `scale-200` 등) 이미지를 준비합니다.
- **스토어 등록 정보**: 앱 설명, 주요 기능 요약, 실제 실행 화면 스크린샷(최소 1장 이상, 라이트/다크 모두 권장), 검색 키워드를 작성합니다.
- **개인정보처리방침 URL**: 인터넷 접근(`internetClient`) 등 사용자 데이터를 다루거나 네트워크를 사용하는 앱은 반드시 유효한 개인정보처리방침 URL을 제공해야 합니다.
- **연령 등급 설문(IARC)**: Partner Center의 설문을 완료해 지역별 연령 등급을 발급받습니다.
- **제한 기능(Restricted Capabilities) 소명**: `broadFileSystemAccess`, `runFullTrust` 같은 제한 기능을 선언한 경우, 심사 메모에 왜 반드시 필요한지 구체적으로 작성해야 합니다.

### 단계적 출시(Phased Rollout)

기존 사용자가 많은 앱을 업데이트할 때는 한 번에 100% 배포하기보다 **10% → 25% → 50% → 100%** 순서의 단계적 출시를 활용하는 것이 안전합니다. 초기 배포에서 예기치 않은 크래시나 회귀 버그가 발견되면 Partner Center의 건강(Health) 지표에서 즉시 확인하고 롤아웃을 일시 중지할 수 있습니다.

---

## 17.4 UWP에서 WinUI 3(Windows App SDK)로의 전환 전략

UWP는 여전히 Windows 10과 Windows 11에서 실행되며 기존 스토어 앱을 유지보수하는 데 문제가 없습니다. 하지만 Microsoft는 신규 Windows UI 혁신과 최신 .NET 생태계(.NET 8/9+) 지원을 **WinUI 3(Windows App SDK)**에 집중하고 있습니다.

### UWP와 WinUI 3의 핵심 차이

| 비교 항목 | UWP | WinUI 3 (Windows App SDK) |
| :--- | :--- | :--- |
| 런타임 | .NET Native(Release), 구형 생태계 | 최신 .NET (`net8.0-windows10.0.19041.0` 등) |
| 실행 권한 모델 | AppContainer 샌드박스 기본 | 데스크톱 완전 신뢰(Full Trust) 기본 |
| UI 프레임워크 | `Windows.UI.Xaml` (+ WinUI 2 선택) | `Microsoft.UI.Xaml` (OS와 분리 업데이트) |
| 배포 방식 | MSIX 필수 | MSIX **또는** Unpackaged(일반 실행 파일) |
| 창/스레드 모델 | `CoreWindow` / `CoreDispatcher` | `Window` / `AppWindow` / `DispatcherQueue` |
| 다중 창 | 창별 별도 UI 스레드 | 동일 UI 스레드 기반 다중 창 |
| Windows API 접근 | WinRT API (제한된 Win32) | WinRT + Win32 전체 API 자유롭게 호출 |

### 단계별 마이그레이션 로드맵

한 번에 모든 코드를 갈아엎기보다는 위험을 최소화하는 **6단계 전략**을 권장합니다.

1. **1단계: WinUI 2 및 최신 MVVM 적용**
   UWP 상태에서 먼저 `Microsoft.UI.Xaml`(WinUI 2) 컨트롤(`NavigationView`, `InfoBar`, `NumberBox` 등)과 `CommunityToolkit.Mvvm`을 도입합니다. UI 컨트롤과 아키텍처가 WinUI 3와 거의 같아집니다.
2. **2단계: 비즈니스 로직 분리**
   Models, ViewModels, HTTP/JSON/SQLite 서비스 등 플랫폼 비의존 코드를 **`netstandard2.0` 또는 `net8.0` 클래스 라이브러리**로 분리합니다. 이 프로젝트는 UWP와 WinUI 3에서 그대로 공유할 수 있습니다.
3. **3단계: 의존 API 사전 감사**
   코드베이스에서 `CoreDispatcher`, `ApplicationView`, `CoreWindow`, `Windows.UI.Xaml`, `Windows.UI.Popups.MessageDialog` 등의 사용처를 검색해 대체 방안을 목록화합니다.
4. **4단계: WinUI 3 프로젝트 생성 및 XAML 이전**
   Visual Studio에서 **Blank App, Packaged (WinUI 3 in Desktop)** 프로젝트를 만들고, `Views`, `Styles`, `Assets`를 이전합니다.
5. **5단계: 네임스페이스 및 창/피커 API 교체**
   `Windows.UI.Xaml.*` 네임스페이스를 `Microsoft.UI.Xaml.*`로 교체하고, 아래 예제처럼 창 핸들(`HWND`) 기반 API로 수정합니다.
6. **6단계: 패키징·성능·테마 검증**
   MSIX 서명과 설치 테스트를 수행하고, 라이트/다크 테마·고DPI 스케일링·Mica/Acrylic 배경을 Windows 10과 11 양쪽에서 점검합니다.

> **참고**: Visual Studio에서 **.NET Upgrade Assistant** 확장 도구를 사용하면 UWP 프로젝트의 네임스페이스 치환과 기본 구조 분석 작업을 부분적으로 자동화할 수 있습니다. 다만 `ApplicationView`, `CoreDispatcher`, 커스텀 `Style` 등은 수동 점검이 반드시 필요합니다.

### 대표 API 변환 코드 비교

가장 자주 마주치는 두 가지 변환 패턴인 **UI 스레드 디스패처**와 **파일 선택기(`FileOpenPicker`)** 비교입니다.

#### 1) UI 스레드 호출: `CoreDispatcher` → `DispatcherQueue`

```csharp
// [UWP] CoreDispatcher 사용
await Windows.ApplicationModel.Core.CoreApplication.MainView.CoreWindow.Dispatcher
    .RunAsync(Windows.UI.Core.CoreDispatcherPriority.Normal, () =>
    {
        StatusText = "저장 완료";
    });
```

```csharp
// [WinUI 3] DispatcherQueue 사용 (MainWindow 등에서 보관한 인스턴스)
_dispatcherQueue.TryEnqueue(() =>
{
    StatusText = "저장 완료";
});
```

#### 2) 파일 선택기: `FileOpenPicker` 초기화

WinUI 3 데스크톱 앱에서는 어떤 창 위에 대화상자를 띄울지 **`InitializeWithWindow.Initialize`**로 명시해야 합니다.

```csharp
// [UWP] 창 핸들 지정 불필요
var picker = new Windows.Storage.Pickers.FileOpenPicker();
picker.FileTypeFilter.Add(".json");
var file = await picker.PickSingleFileAsync();
```

```csharp
// [WinUI 3] HWND 초기화 필수
var picker = new Windows.Storage.Pickers.FileOpenPicker();
IntPtr hwnd = WinRT.Interop.WindowNative.GetWindowHandle(App.MainWindow);
WinRT.Interop.InitializeWithWindow.Initialize(picker, hwnd);

picker.FileTypeFilter.Add(".json");
var file = await picker.PickSingleFileAsync();
```

#### 3) `ContentDialog`와 `XamlRoot` 지정

WinUI 3에서는 다중 창을 지원하므로, 대화상자(`ContentDialog`)가 어느 창의 시각 트리에 표시될지 **`XamlRoot`**를 명시해야 합니다. 이를 빼먹으면 런타임 예외가 발생합니다.

```csharp
// [UWP] XamlRoot 지정 없이 표시
var dialog = new Windows.UI.Xaml.Controls.ContentDialog
{
    Title = "삭제 확인",
    Content = "선택한 메모를 삭제하시겠습니까?",
    PrimaryButtonText = "삭제",
    CloseButtonText = "취소"
};
await dialog.ShowAsync();
```

```csharp
// [WinUI 3] XamlRoot 명시 필수
var dialog = new Microsoft.UI.Xaml.Controls.ContentDialog
{
    Title = "삭제 확인",
    Content = "선택한 메모를 삭제하시겠습니까?",
    PrimaryButtonText = "삭제",
    CloseButtonText = "취소",
    XamlRoot = this.Content.XamlRoot
};
await dialog.ShowAsync();
```

#### 4) 창 크기 및 제목 설정: `ApplicationView` → `AppWindow`

```csharp
// [UWP] ApplicationView 사용
var view = Windows.UI.ViewManagement.ApplicationView.GetForCurrentView();
view.Title = "포커스 메모";
view.TryResizeView(new Windows.Foundation.Size(1200, 760));
```

```csharp
// [WinUI 3] AppWindow 사용
this.Title = "포커스 메모";
this.AppWindow.Resize(new Windows.Graphics.SizeInt32(1200, 760));
```

#### 5) `ApplicationData`와 샌드박스 차이 주의

Unpackaged(비패키지) WinUI 3 앱으로 배포할 경우 **패키지 ID가 없기 때문에** `ApplicationData.Current.LocalFolder`를 호출하면 예외가 발생합니다. MSIX 패키징을 유지하면 그대로 사용할 수 있지만, Unpackaged 배포를 염두에 둔다면 `Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData)` 기반으로 저장소 경로를 추상화해 두는 것이 안전합니다.

### 언제 UWP를 유지하고, 언제 전환할까?

- **UWP 유지가 적합한 경우**: 기존 사내/스토어 앱이 안정적으로 운영 중이고, Xbox/HoloLens 등 특수 Windows 디바이스를 지원해야 하며, 신규 대형 기능 계획이 없는 경우
- **WinUI 3 전환이 적합한 경우**: .NET 8/9 기반 최신 라이브러리와 NuGet 패키지가 필요하거나, Win32 API·시스템 트레이·Unpackaged 배포·Windows 11 Mica 등 최신 데스크톱 기능이 필요한 경우

---

## 요약

- **MSIX**는 깔끔한 설치·제거, 차분 업데이트, 디지털 서명을 지원하는 현대적 Windows 앱 패키징 포맷이며, Store 제출 시에는 `.msixupload` 파일을 사용합니다.
- 사이드로딩 배포는 `MakeAppx.exe`와 `SignTool.exe`로 자동화할 수 있지만, 서명 인증서(`.pfx`)와 비밀번호는 반드시 보안 저장소로 관리해야 합니다.
- **Microsoft Store** 배포 전에는 Partner Center 앱 예약, WACK 테스트 통과, 시각 자산, 개인정보처리방침 URL, 연령 등급, 제한 기능 소명 항목을 점검해야 합니다.
- **WinUI 3(Windows App SDK)**는 최신 .NET, 완전 신뢰 데스크톱 권한, MSIX/Unpackaged 선택 배포, 분리 업데이트되는 `Microsoft.UI.Xaml` UI를 제공합니다.
- 전환 시에는 **WinUI 2 적용 → 비즈니스 로직 라이브러리 분리 → API 감사 → WinUI 3 이전 → HWND/DispatcherQueue 교체** 순서로 진행하면 리스크를 크게 줄일 수 있습니다.

---

## 연습문제

1. **매니페스트 점검**: 출시 중인 UWP 앱의 버전이 `1.0.3.0`일 때, 기능 추가 업데이트 버전을 어떻게 지정해야 하며 `Revision`(마지막 자리)을 `0`으로 두는 이유를 설명해 보세요.
2. **서명 스크립트**: PowerShell과 `SignTool.exe`를 이용해 SHA-256 해시 알고리즘과 타임스탬프 서버를 지정하여 `.msix` 파일에 서명하는 명령을 작성해 보세요.
3. **스토어 심사 준비**: `internetClient`와 `broadFileSystemAccess`를 동시에 사용하는 메모 앱을 Microsoft Store에 제출하려 합니다. 심사 반려를 방지하기 위해 사전에 준비해야 할 항목 3가지를 정리해 보세요.
4. **WinUI 3 변환 실습**: 다음 UWP 코드를 WinUI 3(`InitializeWithWindow` 포함)에서 동작하도록 수정해 보세요.
   - `FileSavePicker`로 `.txt` 파일을 저장하는 메서드
   - 백그라운드 스레드에서 UI 속성 `IsBusy = false;`를 갱신하는 코드
5. **아키텍처 설계**: 향후 UWP에서 WinUI 3(Unpackaged 포함)으로 전환할 계획이 있는 앱에서, 파일 저장소 서비스(`IMemoStorageService`)의 경로 결정 로직을 어떻게 추상화하면 좋을지 인터페이스와 구현 전략을 설명해 보세요.

---

📖 [◀ 이전: 16장. 알림, 백그라운드 작업과 다중 창](ch16-알림백그라운드작업과다중창.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 포커스 메모 앱 ▶](ch18-실전프로젝트포커스메모앱.md)
