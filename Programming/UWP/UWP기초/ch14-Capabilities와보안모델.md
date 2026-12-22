# 14장. Capabilities와 보안 모델

📖 [◀ 이전: 13장. 앱 샌드박스와 파일 시스템](ch13-앱샌드박스와파일시스템.md) | [목차](00-목차.md) | [다음: 15장. 설정, 로컬 저장소와 네트워크 ▶](ch15-설정로컬저장소와네트워크.md)

---

13장에서는 앱 샌드박스(AppContainer)가 파일 시스템 접근을 어떻게 격리하는지 살펴보았습니다. 그런데 실제 앱은 파일 외에도 인터넷 통신, 사진 라이브러리, 웹캠, 마이크, 위치 정보(GPS) 등 다양한 시스템 리소스를 필요로 합니다. UWP는 **최소 권한 원칙(Principle of Least Privilege)**에 따라 앱이 사용할 리소스 권한을 패키지 매니페스트(`Package.appxmanifest`)에 **Capability(기능)**로 명시적으로 선언하도록 강제합니다.

이 장에서는 `Package.appxmanifest`에서 일반·장치·제한(Restricted) 기능을 선언하는 방법과 Microsoft Store 심사 시 주의사항, 런타임에 사용자 동의를 요청하고 권한 상태를 확인하는 API, 그리고 API 키·토큰·비밀번호 같은 민감한 자격 증명을 안전하게 보관하는 `PasswordVault` 활용법을 다룹니다.

---

## 14.1 UWP 보안 모델과 최소 권한 원칙

UWP의 보안 경계는 세 계층으로 동작합니다.

1. **선언적 권한(`Package.appxmanifest`)**: 앱이 어떤 시스템 리소스나 라이브러리, 네트워크에 접근할 수 있는지를 빌드 시점에 매니페스트에 선언합니다. 선언되지 않은 리소스에 접근하는 API 호출은 OS 수준에서 즉시 거부됩니다.
2. **사용자 동의 프롬프트(런타임)**: 카메라, 마이크, 위치 정보, 파일 시스템 광역 접근 등 프라이버시에 민감한 리소스는 매니페스트에 선언했더라도 앱 실행 중 사용자에게 최초 1회 허용 여부를 묻는 시스템 대화상자가 표시됩니다. 또한 사용자는 언제든지 Windows **설정 > 개인 정보 및 보안**에서 권한을 철회할 수 있습니다.
3. **AppContainer 격리**: 모든 권한을 통과하더라도 앱은 전용 격리 토큰으로 실행되므로, 허용된 범위 밖의 프로세스 메모리, 레지스트리, 다른 앱의 저장소에 접근할 수 없습니다.

> **참고**: Visual Studio에서 `Package.appxmanifest`를 더블 클릭하고 **기능(Capabilities)** 탭에서 체크박스를 선택하면, 내부적으로 XML 파일에 해당 요소가 자동 추가됩니다. 다만 **제한 기능(Restricted Capabilities)**은 GUI 탭에 표시되지 않는 경우가 많으므로 XML 편집기로 직접 선언해야 합니다.

---

## 14.2 Capabilities 분류와 Package.appxmanifest 선언

UWP의 Capabilities는 크게 **일반 기능(General)**, **장치 기능(Device)**, **제한 기능(Restricted)** 세 범주로 나뉩니다.

### 주요 일반 기능과 장치 기능

| 범주 | Capability 이름 | XML 네임스페이스 | 용도 |
| --- | --- | --- | --- |
| 일반 | `internetClient` | 기본 | 외부 인터넷(아웃바운드) HTTP/HTTPS 요청 |
| 일반 | `internetClientServer` | 기본 | 인바운드/아웃바운드 인터넷 통신 |
| 일반 | `privateNetworkClientServer` | 기본 | 사내 LAN·로컬 네트워크 장치 통신 |
| 일반 | `picturesLibrary` | `uap` | 사진 라이브러리(`KnownFolders.PicturesLibrary`) 접근 |
| 일반 | `videosLibrary` | `uap` | 비디오 라이브러리 접근 |
| 일반 | `musicLibrary` | `uap` | 음악 라이브러리 접근 |
| 일반 | `removableStorage` | `uap` | USB 메모리·외장 드라이브 접근 |
| 장치 | `webcam` | 기본 | 카메라(웹캠) 사용 |
| 장치 | `microphone` | 기본 | 마이크 녹음 사용 |
| 장치 | `location` | 기본 | GPS·Wi-Fi 기반 위치 정보 접근 |
| 장치 | `bluetooth` | 기본 | 블루투스 장치 통신 |

> **참고**: UWP 프로젝트 템플릿은 기본적으로 `internetClient`를 포함합니다. 반면 `documentsLibrary`는 일반 기능이 아닌 **제한 기능**으로 분류되므로, 단순한 문서 열기/저장에는 Capability를 선언하기보다 13장의 `FileOpenPicker`·`FileSavePicker`를 사용하는 것이 훨씬 바람직합니다.

### Package.appxmanifest XML 예제

`Package.appxmanifest`에서 네임스페이스(`xmlns:uap`, `xmlns:rescap`)를 확인하고 `IgnorableNamespaces`에 포함해야 패키징 오류가 발생하지 않습니다.

```xml
<?xml version="1.0" encoding="utf-8"?>
<Package
  xmlns="http://schemas.microsoft.com/appx/manifest/foundation/windows10"
  xmlns:uap="http://schemas.microsoft.com/appx/manifest/uap/windows10"
  xmlns:rescap="http://schemas.microsoft.com/appx/manifest/foundation/windows10/restrictedcapabilities"
  IgnorableNamespaces="uap rescap">

  <!-- Identity, Properties, Applications 생략 -->

  <Capabilities>
    <!-- 일반 기능 -->
    <Capability Name="internetClient" />
    <uap:Capability Name="picturesLibrary" />

    <!-- 장치 기능 -->
    <DeviceCapability Name="microphone" />
    <DeviceCapability Name="webcam" />
    <DeviceCapability Name="location" />

    <!-- 제한 기능 (꼭 필요한 경우에만 선언) -->
    <rescap:Capability Name="broadFileSystemAccess" />
  </Capabilities>
</Package>
```

### 제한 기능(Restricted Capabilities)과 스토어 심사

제한 기능은 보안·프라이버시 영향이 큰 권한으로, Microsoft Store에 제출할 때 **Partner Center에서 해당 권한이 꼭 필요한 이유를 서면으로 소명하고 승인**받아야 합니다.

| 제한 기능 | 설명 | 대안 검토 |
| --- | --- | --- |
| `broadFileSystemAccess` | 사용자가 Windows 설정에서 허용한 경우 전체 파일 시스템에 `StorageFile`로 접근 | `FileOpenPicker`/`FolderPicker` + `FutureAccessList` |
| `documentsLibrary` | `KnownFolders.DocumentsLibrary` 직접 접근 | `FileOpenPicker`/`FileSavePicker` |
| `runFullTrust` | 데스크톱 브리지(Win32 보조 프로세스) 실행 | 가능하면 UWP API 또는 앱 서비스로 대체 |
| `allowElevation` | 관리자 권한으로 보조 프로세스 실행 | 기업용/사내 도구 외에는 스토어 승인 극히 어려움 |

실무에서는 "편리하니까 `broadFileSystemAccess`를 켜 두자"는 접근을 피해야 합니다. 사용자가 파일 시스템 접근 설정을 꺼 두면 앱이 여전히 `UnauthorizedAccessException`을 만나게 되며, 스토어 심사 거절의 가장 흔한 원인이 되기 때문입니다.

---

## 14.3 런타임 권한 확인 및 요청 패턴

매니페스트에 장치 기능이나 민감한 권한을 선언하더라도, 앱 실행 도중 사용자가 권한을 거부하거나 나중에 Windows 설정에서 끌 수 있습니다. 따라서 기능 호출 전에 현재 권한 상태를 확인하고, 거부된 경우 설정 페이지로 친절하게 안내하는 패턴이 필수입니다.

### 위치 정보 권한 요청 (`Geolocator.RequestAccessAsync`)

```csharp
using System;
using System.Threading.Tasks;
using Windows.Devices.Geolocation;
using Windows.System;

public sealed class LocationPermissionHelper
{
    public async Task<Geoposition> TryGetCurrentPositionAsync()
    {
        GeolocationAccessStatus status = await Geolocator.RequestAccessAsync();

        switch (status)
        {
            case GeolocationAccessStatus.Allowed:
                var geolocator = new Geolocator { DesiredAccuracy = PositionAccuracy.Default };
                return await geolocator.GetGeopositionAsync();

            case GeolocationAccessStatus.Denied:
                // 사용자가 권한을 거부했으므로 Windows 위치 설정 화면으로 유도할 수 있습니다.
                return null;

            case GeolocationAccessStatus.Unspecified:
            default:
                return null;
        }
    }

    public Task<bool> OpenLocationSettingsAsync()
    {
        return Launcher.LaunchUriAsync(new Uri("ms-settings:privacy-location")).AsTask();
    }
}
```

### AppCapability로 다양한 권한 상태 조회하기

Windows 10 1803(빌드 17134)부터는 `Windows.Security.Authorization.AppCapabilityAccess.AppCapability` API로 `broadFileSystemAccess`, `documentsLibrary`, `microphone`, `webcam` 등 여러 권한의 허용 여부를 일관된 인터페이스로 확인하고 요청할 수 있습니다.

```csharp
using System;
using System.Threading.Tasks;
using Windows.Security.Authorization.AppCapabilityAccess;
using Windows.System;

public static class CapabilityChecker
{
    public static async Task<bool> EnsureBroadFileSystemAccessAsync()
    {
        AppCapability capability = AppCapability.Create("broadFileSystemAccess");
        AppCapabilityAccessStatus status = capability.CheckAccess();

        if (status == AppCapabilityAccessStatus.Allowed)
        {
            return true;
        }

        if (status == AppCapabilityAccessStatus.UserPromptRequired)
        {
            status = await capability.RequestAccessAsync();
            return status == AppCapabilityAccessStatus.Allowed;
        }

        // DeniedByUser 또는 DeniedBySystem인 경우 설정 화면으로 안내합니다.
        return false;
    }

    public static Task<bool> OpenFileSystemPrivacySettingsAsync()
    {
        return Launcher.LaunchUriAsync(new Uri("ms-settings:privacy-broadfilesystemaccess")).AsTask();
    }
}
```

> **참고**: `ms-settings:` URI 스킴을 사용하면 사용자를 Windows 설정의 정확한 개인 정보 페이지로 바로 이동시킬 수 있습니다. 자주 쓰는 URI로는 `ms-settings:privacy-microphone`, `ms-settings:privacy-webcam`, `ms-settings:privacy-location`, `ms-settings:privacy-broadfilesystemaccess` 등이 있습니다.

### 장치 권한 변경 감지 (`DeviceAccessInformation`)

카메라나 마이크처럼 실행 도중 다른 설정 창에서 권한이 바뀔 수 있는 장치는 `DeviceAccessInformation.AccessChanged` 이벤트를 구독해 UI 상태를 동기화할 수 있습니다.

```csharp
using Windows.Devices.Enumeration;

public sealed class MicrophoneMonitor
{
    private readonly DeviceAccessInformation _accessInfo;

    public MicrophoneMonitor()
    {
        _accessInfo = DeviceAccessInformation.CreateFromDeviceClass(DeviceClass.AudioCapture);
        _accessInfo.AccessChanged += OnAccessChanged;
    }

    public bool IsAllowed => _accessInfo.CurrentStatus == DeviceAccessStatus.Allowed;

    private void OnAccessChanged(DeviceAccessInformation sender, DeviceAccessChangedEventArgs args)
    {
        // UI를 갱신해야 할 때는 CoreDispatcher.RunAsync로 UI 스레드로 전환합니다.
        bool allowed = args.Status == DeviceAccessStatus.Allowed;
        System.Diagnostics.Debug.WriteLine($"마이크 권한 변경됨: {allowed}");
    }
}
```

---

## 14.4 안전한 자격 증명 저장: PasswordVault

로그인 액세스 토큰, 리프레시 토큰, API 키, 비밀번호를 `LocalSettings`나 일반 JSON 파일에 평문으로 저장하는 것은 심각한 보안 취약점입니다. UWP에서는 Windows 자격 증명 관리자(Credential Manager)에 암호화되어 보관되는 **`Windows.Security.Credentials.PasswordVault`**를 사용해야 합니다.

### PasswordVault 기본 동작과 제약

- 모든 항목은 `(Resource, UserName, Password)` 세 개의 문자열로 식별됩니다.
- 저장된 비밀번호는 OS의 DPAPI 기반으로 현재 Windows 사용자 계정에 묶여 암호화됩니다.
- **중요 제약**: 앱당 최대 **20개**의 자격 증명만 저장할 수 있습니다. (단, 20개 초과 시 예외가 발생하므로 다수의 API 키를 저장해야 한다면 단일 JSON으로 묶어 하나의 자격 증명으로 저장하거나 `DataProtectionProvider`로 파일을 암호화해야 합니다.)
- 조회할 항목이 없을 때 `Retrieve` / `FindAllByResource` 메서드는 `null` 대신 `Exception`(HRESULT `0x80070490`, Element not found)을 던지므로 예외 처리를 감싸야 합니다.

### TokenVaultService 실전 래퍼 클래스

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using Windows.Security.Credentials;

public sealed class TokenVaultService
{
    private const string DefaultResource = "FocusNotesApp.AuthToken";
    private readonly PasswordVault _vault = new PasswordVault();

    public void SaveToken(string userName, string accessToken, string resource = DefaultResource)
    {
        if (string.IsNullOrWhiteSpace(userName))
            throw new ArgumentException("사용자 이름은 비어 있을 수 없습니다.", nameof(userName));
        if (string.IsNullOrWhiteSpace(accessToken))
            throw new ArgumentException("토큰은 비어 있을 수 없습니다.", nameof(accessToken));

        // 동일 Resource + UserName 조합이 있으면 덮어씁니다.
        _vault.Add(new PasswordCredential(resource, userName, accessToken));
    }

    public string GetToken(string userName, string resource = DefaultResource)
    {
        try
        {
            PasswordCredential credential = _vault.Retrieve(resource, userName);
            // Retrieve 호출 직후에는 Password가 비어 있으므로 반드시 RetrievePassword()를 호출합니다.
            credential.RetrievePassword();
            return credential.Password;
        }
        catch (Exception)
        {
            return null;
        }
    }

    public IReadOnlyList<string> GetSavedUsers(string resource = DefaultResource)
    {
        try
        {
            return _vault.FindAllByResource(resource)
                         .Select(c => c.UserName)
                         .ToList();
        }
        catch (Exception)
        {
            return Array.Empty<string>();
        }
    }

    public void RemoveToken(string userName, string resource = DefaultResource)
    {
        try
        {
            PasswordCredential credential = _vault.Retrieve(resource, userName);
            _vault.Remove(credential);
        }
        catch (Exception)
        {
            // 이미 삭제된 항목이면 무시합니다.
        }
    }
}
```

> **참고**: `PasswordVault.Retrieve`로 반환된 `PasswordCredential` 객체는 보안상 `Password` 속성이 기본으로 비어 있습니다. 반드시 `credential.RetrievePassword()`를 호출해야 실제 비밀번호/토큰 문자열이 메모리에 채워집니다.

---

## 14.5 데이터 보호(DataProtectionProvider)와 보안 체크리스트

`PasswordVault`의 20개 제한을 넘거나 대용량 민감 파일(예: 암호화된 메모 내보내기, 오프라인 캐시)을 보호해야 할 때는 `Windows.Security.Cryptography.DataProtection.DataProtectionProvider`를 사용할 수 있습니다. `"LOCAL=user"` 보호 디스크립터를 사용하면 현재 Windows 사용자 계정만 복호화할 수 있는 바이너리를 손쉽게 생성할 수 있습니다.

```csharp
using System;
using System.Threading.Tasks;
using Windows.Security.Cryptography;
using Windows.Security.Cryptography.DataProtection;
using Windows.Storage.Streams;

public static class LocalSecretProtector
{
    private const string UserDescriptor = "LOCAL=user";

    public static async Task<IBuffer> ProtectTextAsync(string plainText)
    {
        var provider = new DataProtectionProvider(UserDescriptor);
        IBuffer input = CryptographicBuffer.ConvertStringToBinary(
            plainText,
            BinaryStringEncoding.Utf8);

        return await provider.ProtectAsync(input);
    }

    public static async Task<string> UnprotectTextAsync(IBuffer protectedBuffer)
    {
        var provider = new DataProtectionProvider();
        IBuffer unprotected = await provider.UnprotectAsync(protectedBuffer);

        return CryptographicBuffer.ConvertBinaryToString(
            BinaryStringEncoding.Utf8,
            unprotected);
    }
}
```

### UWP 앱 보안 점검 체크리스트

| 점검 항목 | 권장 조치 |
| --- | --- |
| 불필요한 Capability | 사용하지 않는 기능은 `Package.appxmanifest`에서 즉시 제거 |
| 외부 파일 접근 | `broadFileSystemAccess` 대신 Picker + `FutureAccessList` 우선 사용 |
| 자격 증명·토큰 | `LocalSettings` 금지, `PasswordVault` 또는 `DataProtectionProvider` 사용 |
| 네트워크 통신 | 평문 HTTP 대신 HTTPS 사용, 자체 서명 인증서 예외 코드는 디버그 빌드에만 한정 |
| 소스 코드 비밀값 | 클라이언트 바이너리에 서버 마스터 API 키를 하드코딩하지 않음 |
| 권한 거부 UX | 거부 시 앱이 크래시하지 않도록 `InfoBar`와 `ms-settings:` 링크 제공 |

---

## 요약

- UWP는 `Package.appxmanifest`의 선언적 권한, 런타임 사용자 동의 프롬프트, AppContainer 격리의 3계층 보안 모델을 따릅니다.
- Capabilities는 일반 기능(`internetClient`, `picturesLibrary` 등), 장치 기능(`webcam`, `microphone`, `location` 등), 제한 기능(`broadFileSystemAccess`, `documentsLibrary`, `runFullTrust` 등)으로 나뉩니다.
- 제한 기능은 Microsoft Store 심사 시 명확한 사유가 필요하므로 가능한 한 Picker API 같은 안전한 대안을 먼저 검토합니다.
- 런타임에는 `Geolocator.RequestAccessAsync`나 `AppCapability`로 권한 상태를 확인하고, 거부된 경우 `ms-settings:` URI로 설정 화면을 안내합니다.
- 액세스 토큰과 비밀번호는 평문 저장 대신 `PasswordVault`에 보관하며, `RetrievePassword()` 호출과 앱당 20개 제한을 기억해야 합니다.

## 연습문제

1. 일반 기능(General), 장치 기능(Device), 제한 기능(Restricted)의 차이점을 설명하고, 각각 대표적인 Capability를 두 가지씩 들어보세요.
2. 문서 편집기 앱이 사용자의 문서 폴더에 있는 파일을 열고 저장해야 할 때, `documentsLibrary` 제한 기능 대신 `FileOpenPicker`/`FileSavePicker`를 사용하는 것이 왜 유리한지 설명해보세요.
3. `CapabilityChecker` 패턴을 참고하여, 마이크 권한(`microphone`) 상태를 확인하고 거부되었을 때 `ms-settings:privacy-microphone`으로 이동하는 메서드를 작성해보세요.
4. `TokenVaultService`를 확장하여 로그아웃 시 특정 `Resource`에 속한 모든 사용자 토큰을 한꺼번에 삭제하는 `ClearAllTokens(string resource)` 메서드를 구현해보세요.
5. `LocalSecretProtector`를 사용해 JSON 문자열을 암호화하여 `LocalFolder`에 `secret.bin`으로 저장하고, 다시 읽어 복호화하는 간단한 테스트 메서드를 작성해보세요.

---

📖 [◀ 이전: 13장. 앱 샌드박스와 파일 시스템](ch13-앱샌드박스와파일시스템.md) | [목차](00-목차.md) | [다음: 15장. 설정, 로컬 저장소와 네트워크 ▶](ch15-설정로컬저장소와네트워크.md)
