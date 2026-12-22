# 부록. UWP 빠른 참조

📖 [◀ 이전: 18장. 실전 프로젝트: 포커스 메모 앱](ch18-실전프로젝트포커스메모앱.md) | [목차](00-목차.md)

---

이 부록은 UWP 앱을 개발·유지보수하거나 WinUI 3(Windows App SDK)로 전환할 때 자주 찾아보는 핵심 문법, 생명주기 상태, 권한(Capabilities), API 대응표를 한눈에 볼 수 있도록 정리한 빠른 참조 가이드입니다.

---

## A.1 `x:Bind` 치트시트

`x:Bind`는 XAML 컴파일 시점에 C# 코드로 생성되는 **강력한 형식의 컴파일 바인딩**입니다. 기본 모드는 **`OneTime`**이므로, 값이 변경될 때 UI가 함께 갱신되어야 한다면 `Mode=OneWay` 또는 `Mode=TwoWay`를 명시해야 합니다.

### 주요 속성 및 문법

| 패턴 | XAML 예시 | 설명 |
| :--- | :--- | :--- |
| 기본 바인딩 (`OneTime`) | `Text="{x:Bind ViewModel.Title}"` | 초기화 시 1회 평가 (가장 빠름) |
| 단방향 갱신 (`OneWay`) | `Text="{x:Bind ViewModel.Title, Mode=OneWay}"` | `INotifyPropertyChanged` 반영 |
| 양방향 갱신 (`TwoWay`) | `Text="{x:Bind ViewModel.Query, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}"` | 입력 즉시 ViewModel 갱신 |
| `DataTemplate` 타입 지정 | `<DataTemplate x:DataType="models:MemoItem">` | 템플릿 내부 `x:Bind` 필수 속성 |
| 이벤트 바인딩 | `Click="{x:Bind ViewModel.Save}"` | 코드 비하인드 없이 메서드 직접 연결 |
| 함수 바인딩 | `Text="{x:Bind FormatDate(UpdatedAt), Mode=OneWay}"` | 컨버터 대신 정적/인스턴스 메서드 호출 |
| `FallbackValue` | `Text="{x:Bind SelectedMemo.Title, FallbackValue='선택 없음'}"` | 경로가 `null`이거나 평가 실패 시 기본값 |
| `TargetNullValue` | `Text="{x:Bind Summary, TargetNullValue='내용 없음'}"` | 대상 속성 값이 `null`일 때 표시 값 |
| 단계적 렌더링 (`x:Phase`) | `x:Phase="1"` | `ListView`/`GridView` 스크롤 성능 최적화 |
| `BindBack` | `Text="{x:Bind ToText(Count), Mode=TwoWay, BindBack=FromText}"` | 함수 바인딩의 양방향 역변환 지정 |

### `x:Bind` vs `Binding` 핵심 비교

| 항목 | `x:Bind` | `Binding` |
| :--- | :--- | :--- |
| 기본 모드 | `OneTime` | `OneWay` |
| 평가 시점 | 컴파일 타임 (오타 즉시 검출) | 런타임 리플렉션 |
| 바인딩 기준 | `Page`/`UserControl` 또는 `x:DataType` | `DataContext` |
| 성능 | 빠름 (생성된 C# 코드 직접 실행) | 상대적으로 느림 |
| 권장 사용 | 대부분의 신규 UWP/WinUI XAML | 동적 런타임 경로가 필요한 특수 경우 |

---

## A.2 앱 생명주기(App Lifecycle) 요약

UWP 앱은 메모리와 배터리를 효율적으로 관리하기 위해 시스템에 의해 자동으로 일시 중단되거나 종료될 수 있습니다.

### 주요 상태 및 이벤트

| 상태 / 이벤트 | 발생 시점 | 개발자 권장 처리 |
| :--- | :--- | :--- |
| `OnLaunched` | 사용자가 앱 아이콘 클릭으로 실행 | `Frame` 초기화, 이전 상태 복원 검토 |
| `OnActivated` | Toast 알림, 파일, 프로토콜 등으로 활성화 | `IActivatedEventArgs` 타입별 분기 및 딥 링크 이동 |
| `EnteredBackground` | 앱이 화면에서 가려질 때 | 불필요한 애니메이션/메모리 점유 해제 |
| `LeavingBackground` | 앱이 다시 포그라운드로 진입할 때 | 일시 정지했던 UI 리소스 복원 |
| `Suspending` | 백그라운드 전환 후 일시 중단 직전 | `SuspendingDeferral` 획득 후 데이터/세션 저장 (약 5초 내) |
| `Resuming` | 일시 중단 상태에서 재개될 때 | 오래된 네트워크/시간 데이터 새로 고침 |
| `Terminated` | 일시 중단 후 시스템 메모리 확보를 위해 종료 | `PreviousExecutionState == Terminated` 시 상태 복원 |

### `OnSuspending` Deferral 표준 패턴

```csharp
private async void OnSuspending(object sender, SuspendingEventArgs e)
{
    var deferral = e.SuspendingOperation.GetDeferral();
    try
    {
        await SaveAppStateAsync();
    }
    finally
    {
        deferral.Complete();
    }
}
```

### 주요 활성화 종류(`ActivationKind`)

- **`Launch`**: 일반 실행 (`LaunchActivatedEventArgs`)
- **`ToastNotification`**: Toast 알림 클릭 (`ToastNotificationActivatedEventArgs`)
- **`File`**: 연결된 파일 확장자 더블클릭 (`FileActivatedEventArgs`)
- **`Protocol`**: 커스텀 URI 스킴(`myapp://...`) 호출 (`ProtocolActivatedEventArgs`)
- **`BackgroundActivated`**: 인프로세스 백그라운드 작업 진입 (`App.OnBackgroundActivated`)

---

## A.3 주요 Capabilities 표

UWP 앱은 샌드박스에서 실행되므로, 민감한 리소스나 네트워크에 접근하려면 `Package.appxmanifest`에 필요한 기능(Capability)을 선언해야 합니다.

### 일반 기능 (General Capabilities)

| Capability 이름 | 매니페스트 요소 | 주요 용도 |
| :--- | :--- | :--- |
| `internetClient` | `<Capability Name="internetClient" />` | HTTP/HTTPS 등 외부 인터넷 요청 |
| `internetClientServer` | `<Capability Name="internetClientServer" />` | 외부 통신 + 인바운드 연결 수신 |
| `privateNetworkClientServer` | `<Capability Name="privateNetworkClientServer" />` | 사내망/로컬 LAN 장비 통신 |
| `picturesLibrary` | `<uap:Capability Name="picturesLibrary" />` | 사진 라이브러리 직접 접근 |
| `documentsLibrary` | `<uap:Capability Name="documentsLibrary" />` | 문서 라이브러리(파일 타입 연결 필요) |
| `musicLibrary` / `videosLibrary` | `<uap:Capability Name="musicLibrary" />` | 음악·동영상 라이브러리 접근 |
| `removableStorage` | `<uap:Capability Name="removableStorage" />` | USB 등 이동식 저장소 접근 |
| `webcam` / `microphone` | `<DeviceCapability Name="webcam" />` | 카메라·마이크 장치 사용 (런타임 동의 필요) |
| `location` | `<DeviceCapability Name="location" />` | GPS/위치 정보 접근 (런타임 동의 필요) |

### 제한 기능 (Restricted Capabilities)

제한 기능은 Microsoft Store 심사 시 **명확한 사용 사유와 소명**이 필요합니다.

| Capability 이름 | 네임스페이스 | 용도 및 심사 주의사항 |
| :--- | :--- | :--- |
| `broadFileSystemAccess` | `rescap` | 사용자가 동의한 전체 파일 시스템 경로 접근 |
| `runFullTrust` | `rescap` | Desktop Bridge(Win32 동반 프로세스) 실행 |
| `allowElevation` | `rescap` | 관리자 권한 상승 프로세스 실행 |
| `appLicensing` | `rescap` | 앱 라이선스 정보 조회 |

> **참고**: `FileOpenPicker`나 `FileSavePicker`로 사용자가 직접 선택한 파일에 접근할 때는 별도의 라이브러리 Capability를 선언할 필요가 없습니다.

---

## A.4 UWP vs WinUI 3 (Windows App SDK) API 대응표

기존 UWP 코드를 WinUI 3로 전환할 때 가장 자주 변경되는 API와 개념 대응표입니다.

| 영역 | UWP | WinUI 3 (Windows App SDK) |
| :--- | :--- | :--- |
| XAML 네임스페이스 | `Windows.UI.Xaml.*` | `Microsoft.UI.Xaml.*` |
| 기본 UI 컨트롤 | `Windows.UI.Xaml.Controls` (+ WinUI 2) | `Microsoft.UI.Xaml.Controls` (단일 통합) |
| 컴포지션/텍스트 | `Windows.UI.Composition`, `Windows.UI.Text` | `Microsoft.UI.Composition`, `Microsoft.UI.Text` |
| 창 관리 | `CoreWindow`, `ApplicationView` | `Microsoft.UI.Xaml.Window`, `Microsoft.UI.Windowing.AppWindow` |
| UI 스레드 디스패처 | `CoreDispatcher.RunAsync(...)` | `DispatcherQueue.TryEnqueue(...)` |
| 다중 창 스레드 모델 | 창마다 별도 UI 스레드 | 동일 UI 스레드 공유 |
| `FileOpenPicker` / `FileSavePicker` | 바로 호출 가능 | `InitializeWithWindow.Initialize(picker, hwnd)` 필수 |
| `MessageDialog` | `new MessageDialog(...).ShowAsync()` | `ContentDialog`(`XamlRoot` 지정) 또는 HWND 초기화 |
| `ContentDialog` | `dialog.ShowAsync()` | `dialog.XamlRoot = this.Content.XamlRoot` 필수 |
| 배경 재질 | `AcrylicBrush` (Mica 미지원) | `MicaBackdrop`, `DesktopAcrylicBackdrop` |
| 로컬 저장소 | `ApplicationData.Current.LocalFolder` | Packaged는 동일 / Unpackaged는 `Environment.SpecialFolder.LocalApplicationData` |
| 패키징·배포 | MSIX 필수 | MSIX 또는 Unpackaged(일반 exe) 선택 가능 |
| 런타임 | .NET Native (Release) | 최신 .NET (`net8.0+`) |

---

## A.5 저장소(`ApplicationData`) 및 비동기 패턴 빠른 참조

### `ApplicationData.Current` 주요 저장소 비교

| 속성 | 용량·보존 특성 | 실제 경로(Packaged) | 권장 저장 데이터 |
| :--- | :--- | :--- | :--- |
| `LocalFolder` | 영구 저장, 백업 미대상 | `...\LocalState` | JSON, SQLite DB, 사용자 문서 캐시 |
| `LocalCacheFolder` | 영구 저장, 클라우드 백업 제외 | `...\LocalCache` | 재생성 가능한 대용량 캐시 |
| `RoamingFolder` | 소용량 동기화(정책 변화 유의) | `...\RoamingState` | 레거시 호환 설정(신규는 자체 클라우드 권장) |
| `TemporaryFolder` | 시스템이 언제든 삭제 가능 | `...\TempState` | 다운로드 임시 파일, 썸네일 |
| `LocalSettings` | 키-값 사전(단일 값 8KB 권장) | `...\Settings\settings.dat` | 테마, 마지막 탭, 간단한 옵션 |

### WinRT 비동기 및 UI 스레드 요약

- **UI 스레드에서 호출 시**: `await FileIO.ReadTextAsync(file);`는 완료 후 자동으로 UI 스레드에 복귀합니다.
- **백그라운드 스레드에서 UI 속성 갱신 시**:
  - UWP: `await Dispatcher.RunAsync(CoreDispatcherPriority.Normal, () => { Status = "완료"; });`
  - WinUI 3: `_dispatcherQueue.TryEnqueue(() => { Status = "완료"; });`
- **취소 지원**: 장시간 I/O에는 `CancellationToken` 또는 `.AsTask(cts.Token)`을 연결합니다.

### `Package.appxmanifest` 핵심 구조 요약

```xml
<Package xmlns="http://schemas.microsoft.com/appx/manifest/foundation/windows10"
         xmlns:uap="http://schemas.microsoft.com/appx/manifest/uap/windows10"
         xmlns:rescap="http://schemas.microsoft.com/appx/manifest/foundation/windows10/restrictedcapabilities"
         IgnorableNamespaces="uap rescap">
  <Identity Name="MyCompany.FocusMemo" Publisher="CN=MyCompany" Version="1.0.0.0" />
  <Properties>
    <DisplayName>포커스 메모</DisplayName>
    <PublisherDisplayName>MyCompany</PublisherDisplayName>
    <Logo>Assets\StoreLogo.png</Logo>
  </Properties>
  <Dependencies>
    <TargetDeviceFamily Name="Windows.Universal" MinVersion="10.0.17763.0" MaxVersionTested="10.0.22621.0" />
  </Dependencies>
  <Capabilities>
    <Capability Name="internetClient" />
  </Capabilities>
</Package>
```

---

## A.6 자주 쓰는 도구와 디버깅 팁

- **수명 주기 강제 테스트**: Visual Studio 상단 툴바의 **수명 주기 이벤트(Lifecycle Events)** 드롭다운에서 `Suspend`, `Resume`, `Suspend and shutdown`을 눌러 `OnSuspending` 저장 로직과 상태 복원을 즉시 검증할 수 있습니다.
- **MSIX 패키징·서명 도구**:
  - `makeappx.exe pack /d <폴더> /p <출력.msix>` — 앱 폴더를 MSIX로 패킹
  - `signtool.exe sign /fd SHA256 /f <인증서.pfx> /p <암호> /tr <타임스탬프URL> /td SHA256 <파일.msix>` — 패키지 디지털 서명
- **스토어 인증 사전 검사**: Visual Studio 게시 마법사의 **Windows 앱 인증 키트(WACK)**를 `Release` 빌드 기준으로 실행해 제출 전 오류를 미리 확인합니다.
- **로컬 데이터 경로 확인**: 디버깅 중 `ApplicationData.Current.LocalFolder.Path`를 출력해 실제 `memos.json`이나 `SQLite` 파일이 저장된 AppContainer 경로(`%LOCALAPPDATA%\Packages\<PFN>\LocalState`)를 직접 열어 볼 수 있습니다.
- **XAML 라이브 비주얼 트리**: 디버깅 중 Visual Studio의 **라이브 비주얼 트리(Live Visual Tree)**와 **라이브 속성 탐색기**를 사용하면 레이아웃 여백, `ThemeResource` 브러시, 바인딩 오류를 실시간으로 점검할 수 있습니다.

---

📖 [◀ 이전: 18장. 실전 프로젝트: 포커스 메모 앱](ch18-실전프로젝트포커스메모앱.md) | [목차](00-목차.md)
