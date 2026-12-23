# 4장. Transform, 좌표계, 입력 시스템

[◀ 이전: 3장. C# 스크립팅과 생명주기](ch03-CSharp스크립팅과생명주기.md) | [📖 목차](00-목차.md) | [다음: 5장. 2D 게임 개발: Sprite와 Tilemap ▶](ch05-2D게임개발_Sprite와Tilemap.md)

---

게임 속 모든 오브젝트는 공간 어딘가에 존재하고, 일정한 방향을 바라보며, 크기를 가집니다. 플레이어의 키보드·마우스·게임패드 입력을 받아 캐릭터를 이동시키고 회전시키려면 먼저 **Unity의 좌표계**와 **Transform 컴포넌트**, 그리고 **New Input System**을 정확히 이해해야 합니다.

이 장에서는 왼손 좌표계 기반의 공간 표현 방식부터 월드/로컬 좌표 변환, `Quaternion` 회전의 원리, 그리고 Unity 6 LTS에서 표준으로 채택된 **Input System** 패키지를 활용한 실전 캐릭터 이동·카메라 제어 패턴을 다룹니다.

---

## 4.1 Unity의 좌표계: 왼손 좌표계와 공간의 종류

### 왼손 좌표계 (Left-Handed Coordinate System)

Unity는 **왼손 좌표계(Y-Up)** 를 사용합니다. 왼손 엄지를 `+X`(오른쪽), 검지를 `+Y`(위쪽)으로 펼쳤을 때 중지가 가리키는 방향이 `+Z`(앞쪽)입니다. 회전 방향 역시 왼손 엄지가 회전축의 양(+)의 방향을 가리킬 때 나머지 손가락이 감기는 방향(시계 방향)이 양의 회전각입니다.

| 축 / 방향 | 벡터 상수 | 의미 |
| --- | --- | --- |
| `+X` / `-X` | `Vector3.right` / `Vector3.left` | 오른쪽 / 왼쪽 |
| `+Y` / `-Y` | `Vector3.up` / `Vector3.down` | 위쪽 / 아래쪽 |
| `+Z` / `-Z` | `Vector3.forward` / `Vector3.back` | 앞쪽 / 뒤쪽 |

> **참고:** Blender, Maya, Unreal 등 외부 툴이나 다른 엔진과 에셋을 주고받을 때 축 방향이 다를 수 있습니다. 예를 들어 Blender는 오른손 좌표계(Z-Up)를 사용하므로 FBX 내보내기/가져오기 시 축 변환 옵션(Bake Axis Conversion)을 확인해야 합니다.

### 게임 개발에서 다루는 4가지 좌표 공간

| 좌표 공간 | 기준점 | 주요 사용처 |
| --- | --- | --- |
| **월드 공간 (World Space)** | 씬의 원점 `(0, 0, 0)` | 전역 위치 배치, 물리 시뮬레이션, AI 경로 탐색 |
| **로컬 공간 (Local Space)** | 부모 `Transform`의 원점과 축 | 무기 장착, 캐릭터 자식 본(Bone), 상대 이동 |
| **뷰포트 공간 (Viewport Space)** | 카메라 화면 `(0, 0)` ~ `(1, 1)` | 정규화된 화면 비율 계산, 미니맵 마커, 화면 이탈 감지 |
| **스크린 공간 (Screen Space)** | 게임 창 픽셀 `(0, 0)` ~ `(Screen.width, Screen.height)` | 마우스 포인터 위치, 레이캐스트 발사, uGUI 배치 |

```mermaid
flowchart LR
    Local["로컬 공간 (Local)"] -->|TransformPoint| World["월드 공간 (World)"]
    World -->|WorldToViewportPoint| Viewport["뷰포트 공간 (0~1)"]
    World -->|WorldToScreenPoint| Screen["스크린 공간 (px)"]
    Screen -->|ScreenPointToRay| Ray["월드 레이 (Ray)"]
```

---

## 4.2 Transform 컴포넌트 완전 정복

모든 `GameObject`는 반드시 하나의 `Transform` 컴포넌트를 가집니다(UI 오브젝트는 `Transform`을 상속한 `RectTransform`). `Transform`은 **위치(`position`)**, **회전(`rotation`)**, **크기(`localScale`)** 세 가지 핵심 속성과 부모-자식 계층 구조를 관리합니다.

### 월드 속성 vs 로컬 속성

| 항목 | 월드 기준 | 로컬(부모) 기준 | 비고 |
| --- | --- | --- | --- |
| 위치 | `transform.position` | `transform.localPosition` | 부모가 없으면 동일 |
| 회전 | `transform.rotation` | `transform.localRotation` | `Quaternion` 타입 |
| 오일러각 | `transform.eulerAngles` | `transform.localEulerAngles` | 읽기/직관적 표시용 `Vector3` |
| 크기 | `transform.lossyScale` (읽기 전용) | `transform.localScale` | 비균등 스케일은 회전과 결합 시 왜곡 유발 |
| 방향 벡터 | `transform.forward / right / up` | — | 항상 월드 기준 정규화(길이 1) 벡터 |

### 좌표 변환 메서드

오브젝트의 앞쪽 2미터 지점에 발사체를 생성하거나, 월드 좌표를 로컬 좌표로 바꿔야 할 때 다음 메서드를 사용합니다.

```csharp
using UnityEngine;

public class CoordinateExample : MonoBehaviour
{
    [SerializeField] private Transform muzzlePoint;

    private void Start()
    {
        // 로컬 좌표 (0, 0, 2)를 월드 좌표로 변환 (위치 + 회전 + 스케일 반영)
        Vector3 worldAhead = transform.TransformPoint(new Vector3(0f, 0f, 2f));

        // 월드 좌표를 이 오브젝트 기준 로컬 좌표로 역변환
        Vector3 localFromWorld = transform.InverseTransformPoint(worldAhead);

        // 방향만 변환 (위치와 스케일은 무시)
        Vector3 worldDir = transform.TransformDirection(Vector3.forward);

        // 위치는 무시하고 회전 + 스케일만 반영
        Vector3 worldVec = transform.TransformVector(new Vector3(1f, 0f, 0f));

        Debug.Log($"worldAhead={worldAhead}, local={localFromWorld}, dir={worldDir}, vec={worldVec}");
    }

    private void Update()
    {
        // 마우스 커서가 가리키는 3D 월드 지점 계산 (Unity 6 Input System 방식도 뒤에서 다룸)
        if (Camera.main != null && muzzlePoint != null)
        {
            Debug.DrawRay(muzzlePoint.position, muzzlePoint.forward * 5f, Color.cyan);
        }
    }
}
```

### 부모-자식 계층과 성능 주의점

`transform.SetParent(parent, worldPositionStays)`를 호출하면 런타임에 계층을 바꿀 수 있습니다.
- `worldPositionStays: true` (기본값): 현재 월드 위치를 유지하도록 `localPosition`/`localRotation`/`localScale`을 자동 재계산합니다.
- `worldPositionStays: false`: 기존 로컬 값을 그대로 유지한 채 새 부모 기준으로 붙습니다(UI 프리팹을 `Canvas` 아래에 붙일 때 자주 사용).

> **주의 (Pitfall):** `transform.position`이나 `transform.rotation`을 한 프레임에 여러 번 수정하면 내부적으로 계층 행렬(Matrix)을 다시 계산해야 하므로, 이동량과 회전량을 지역 변수에 누적한 뒤 프레임당 한 번씩 대입하거나 `transform.SetPositionAndRotation(pos, rot)`을 사용하는 것이 효율적입니다.

---

## 4.3 벡터 연산과 회전(Quaternion vs Euler Angles)

### 벡터의 핵심 연산

게임 프로그래밍에서 가장 많이 쓰는 벡터 연산은 **정규화**, **거리**, **내적(Dot)**, **외적(Cross)** 입니다.

```csharp
Vector3 toTarget = target.position - transform.position;

// 1. 거리 비교 최적화: 제곱 거리(sqrMagnitude)로 Sqrt 연산 회피
float detectionRange = 10f;
bool inRange = toTarget.sqrMagnitude <= detectionRange * detectionRange;

// 2. 정규화: 대각선 이동 속도가 sqrt(2)배 빨라지는 현상 방지
Vector3 dir = toTarget.normalized;

// 3. 내적(Dot Product): 시야각(FOV) 판정 (-1 ~ +1)
// 1: 같은 방향, 0: 수직, -1: 반대 방향
float dot = Vector3.Dot(transform.forward, dir);
float halfFovCos = Mathf.Cos(60f * Mathf.Deg2Rad); // 전방 120도 시야
bool isVisible = inRange && dot >= halfFovCos;

// 4. 외적(Cross Product): 좌/우 판정 및 수직 벡터 계산
Vector3 cross = Vector3.Cross(transform.forward, dir);
bool isOnRightSide = cross.y > 0f;
```

### 오일러각의 짐벌 락(Gimbal Lock)과 쿼터니언

인스펙터에는 회전이 `X, Y, Z` 오일러각(Euler Angles)으로 보이지만, Unity 내부에서는 **쿼터니언(`Quaternion`)** 으로 회전을 저장합니다. 오일러각은 두 회전축이 겹치며 한 축의 자유도를 잃는 **짐벌 락(Gimbal Lock)** 현상과 `359° → 1°` 보간 시 반대 방향으로 358° 도는 문제가 발생합니다.

따라서 스크립트에서 회전을 다룰 때는 `Quaternion` 메서드를 사용하는 것이 원칙입니다.

| 목적 | 권장 API | 설명 |
| --- | --- | --- |
| 오일러각 → 쿼터니언 | `Quaternion.Euler(pitch, yaw, roll)` | 특정 각도로 회전 생성 |
| 특정 방향 바라보기 | `Quaternion.LookRotation(forward, up)` | `forward`가 영벡터일 때 경고 발생 주의 |
| 부드러운 회전 (일정 속도) | `Quaternion.RotateTowards(from, to, maxDeg)` | 프레임 독립적 일정 각속도 회전 |
| 부드러운 회전 (비율 보간) | `Quaternion.Slerp(from, to, t)` | 구면 선형 보간, 감속 효과 |
| 축 기준 상대 회전 | `Quaternion.AngleAxis(angle, axis)` | 임의 축을 기준으로 각도만큼 회전 |
| 회전 결합 | `q1 * q2` | **교환법칙 불성립!** (`q1` 적용 후 `q2` 로컬 적용) |

> **팁:** `transform.eulerAngles.x += 1f;` 같은 코드는 컴파일 오류이거나, 임시 변수로 꺼내 수정한 뒤 다시 넣어도 0~360° 정규화 때문에 의도대로 작동하지 않습니다. `transform.Rotate(Vector3.right, speed * Time.deltaTime, Space.Self);` 또는 `Quaternion` 곱셈을 사용하세요.

---

## 4.4 프레임 독립적인 이동과 보간

`Update()`는 기기 성능에 따라 호출 간격이 달라집니다. 따라서 이동·회전·타이머 계산에는 반드시 `Time.deltaTime`을 곱해야 60 FPS와 144 FPS 환경에서 동일한 속도로 움직입니다.

```csharp
using UnityEngine;

public class SmoothMover : MonoBehaviour
{
    [SerializeField] private float moveSpeed = 6f;
    [SerializeField] private float turnSpeed = 540f; // 초당 도(degree)
    [SerializeField] private Transform target;

    private void Update()
    {
        if (target == null) return;

        // 1. 일정 속도로 목표 지점까지 이동
        transform.position = Vector3.MoveTowards(
            transform.position,
            target.position,
            moveSpeed * Time.deltaTime
        );

        // 2. 목표 방향을 바라보도록 일정 각속도로 회전
        Vector3 direction = target.position - transform.position;
        direction.y = 0f; // 수평면 회전만 허용

        if (direction.sqrMagnitude > 0.0001f)
        {
            Quaternion targetRot = Quaternion.LookRotation(direction);
            transform.rotation = Quaternion.RotateTowards(
                transform.rotation,
                targetRot,
                turnSpeed * Time.deltaTime
            );
        }
    }
}
```

### `Lerp` 사용 시 흔한 실수

`pos = Vector3.Lerp(pos, target, Time.deltaTime * speed);`는 간단하지만 프레임레이트에 완전히 독립적이지는 않습니다. 수학적으로 정확한 지수 감쇠 보간이 필요하면 다음과 같이 작성합니다.

```csharp
float damping = 10f;
float t = 1f - Mathf.Exp(-damping * Time.deltaTime);
transform.position = Vector3.Lerp(transform.position, target.position, t);
```

---

## 4.5 New Input System 아키텍처

Unity 6 LTS에서는 기존 `Input.GetAxis()` / `Input.GetKey()` 방식(Input Manager) 대신 **Input System** 패키지가 기본 표준입니다. 키보드·마우스·게임패드·터치 등 다양한 입력 장치를 **액션(Action)** 단위로 추상화하여 멀티 플랫폼 대응과 키 리바인딩을 손쉽게 구현할 수 있습니다.

### 설치 및 활성화 확인

1. **Edit > Project Settings > Player > Other Settings > Active Input Handling**이 `Input System Package (New)` 또는 `Both`인지 확인합니다.
2. Unity 6 URP 템플릿에는 기본적으로 `InputSystem_Actions.inputactions` 에셋이 프로젝트 루트에 포함되어 있습니다.

### 핵심 개념 계층

```mermaid
flowchart TD
    Asset["InputActionAsset (.inputactions)"] --> Map1["Action Map: Player"]
    Asset --> Map2["Action Map: UI"]
    Map1 --> A1["Move (Value / Vector2)"]
    Map1 --> A2["Look (Value / Vector2)"]
    Map1 --> A3["Jump (Button)"]
    Map1 --> A4["Attack (Button)"]
    A1 --> B1["2D Vector Composite: WASD / Arrow Keys"]
    A1 --> B2["Gamepad Left Stick"]
    A3 --> B3["Keyboard Space / Gamepad South"]
```

| 개념 | 역할 | 예시 |
| --- | --- | --- |
| **Action Asset** | 여러 Action Map을 묶은 `.inputactions` 파일 | `PlayerInputActions` |
| **Action Map** | 게임 상태별 입력 그룹 (런타임에 On/Off 전환) | `Player`, `UI`, `Vehicle` |
| **Input Action** | 논리적인 입력 의도 | `Move`, `Jump`, `Interact` |
| **Binding / Composite** | 실제 물리 장치 입력과 액션의 연결 | `WASD` 2D Vector, `Left Stick` |
| **Control Scheme** | 입력 장치 조합 프리셋 | `Keyboard&Mouse`, `Gamepad` |

### Action Type 3가지

- **Value**: 매 프레임 연속적인 값 변화를 추적합니다(이동 스틱, 마우스 델타). 여러 장치가 연결되어 있으면 가장 강한 입력(Disambiguation)을 선택합니다.
- **Button**: 눌림/뗌 이벤트 중심의 이산 입력입니다(점프, 공격, 상호작용). Press, Hold, Tap 같은 Interactions와 함께 씁니다.
- **Pass Through**: Value와 비슷하지만 장치 간 충돌 해결을 하지 않고 모든 입력 이벤트를 그대로 통과시킵니다(여러 포인터·터치 동시 처리 등).

---

## 4.6 Input System 실전 패턴

### C# 스크립트에서 InputActionReference 직접 연결 (권장)

`.inputactions` 에셋에서 액션을 드래그하여 연결하거나 `PlayerInput` 컴포넌트를 사용할 수 있습니다. 아래 예제는 `PlayerInput` 컴포넌트 없이 `InputActionReference`를 직렬화해 메모리 누수 없이 생명주기를 직접 제어하는 실무 패턴입니다.

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

[RequireComponent(typeof(CharacterController))]
public class PlayerLocomotion : MonoBehaviour
{
    [Header("Input Actions")]
    [SerializeField] private InputActionReference moveAction;
    [SerializeField] private InputActionReference jumpAction;
    [SerializeField] private InputActionReference sprintAction;

    [Header("Movement Settings")]
    [SerializeField] private float walkSpeed = 5f;
    [SerializeField] private float sprintSpeed = 8.5f;
    [SerializeField] private float rotationSpeed = 720f;
    [SerializeField] private float jumpHeight = 1.6f;
    [SerializeField] private float gravity = -20f;

    [Header("Camera Reference")]
    [SerializeField] private Transform cameraTransform;

    private CharacterController controller;
    private float verticalVelocity;
    private Vector2 moveInput;

    private void Awake()
    {
        controller = GetComponent<CharacterController>();
        if (cameraTransform == null && Camera.main != null)
        {
            cameraTransform = Camera.main.transform;
        }
    }

    private void OnEnable()
    {
        moveAction.action.Enable();
        jumpAction.action.Enable();
        sprintAction.action.Enable();

        // 버튼 이벤트 구독
        jumpAction.action.performed += OnJumpPerformed;
    }

    private void OnDisable()
    {
        // 반드시 구독 해제 (메모리 누수 및 비활성 오브젝트 호출 방지)
        jumpAction.action.performed -= OnJumpPerformed;

        moveAction.action.Disable();
        jumpAction.action.Disable();
        sprintAction.action.Disable();
    }

    private void Update()
    {
        // 연속 값 폴링
        moveInput = moveAction.action.ReadValue<Vector2>();

        // 1. 카메라 기준 수평 이동 방향 계산
        Vector3 moveDir = GetCameraRelativeDirection(moveInput);
        bool isSprinting = sprintAction.action.IsPressed();
        float currentSpeed = isSprinting ? sprintSpeed : walkSpeed;

        // 2. 캐릭터 회전
        if (moveDir.sqrMagnitude > 0.001f)
        {
            Quaternion targetRotation = Quaternion.LookRotation(moveDir);
            transform.rotation = Quaternion.RotateTowards(
                transform.rotation,
                targetRotation,
                rotationSpeed * Time.deltaTime
            );
        }

        // 3. 중력 적용 (지면 밀착 유지)
        if (controller.isGrounded && verticalVelocity < 0f)
        {
            verticalVelocity = -2f;
        }
        verticalVelocity += gravity * Time.deltaTime;

        // 4. 최종 이동 (수평 + 수직 한 번에 호출)
        Vector3 velocity = moveDir * currentSpeed;
        velocity.y = verticalVelocity;
        controller.Move(velocity * Time.deltaTime);
    }

    private void OnJumpPerformed(InputAction.CallbackContext context)
    {
        if (controller.isGrounded)
        {
            // v = sqrt(2 * g * h)
            verticalVelocity = Mathf.Sqrt(jumpHeight * -2f * gravity);
        }
    }

    private Vector3 GetCameraRelativeDirection(Vector2 input)
    {
        if (cameraTransform == null)
        {
            return new Vector3(input.x, 0f, input.y).normalized;
        }

        Vector3 camForward = cameraTransform.forward;
        Vector3 camRight = cameraTransform.right;
        camForward.y = 0f;
        camRight.y = 0f;
        camForward.Normalize();
        camRight.Normalize();

        Vector3 direction = camForward * input.y + camRight * input.x;
        return direction.sqrMagnitude > 1f ? direction.normalized : direction;
    }
}
```

### 입력 이벤트 생명주기: `started`, `performed`, `canceled`

| 콜백 | 발생 시점 | 활용 예 |
| --- | --- | --- |
| `started` | 입력이 처음 감지됨 (Hold 시작 등) | 차지(Charge) 스킬 모으기 시작 |
| `performed` | 입력 조건이 충족됨 (Press 즉시, Hold 시간 도달) | 점프, 발사, 차지 공격 발동 |
| `canceled` | 입력이 해제되거나 중단됨 | 달리기 해제, 활 시위 놓기 |

### Action Map 전환 (게임 플레이 ↔ 일시정지 UI)

일시정지 메뉴를 열었을 때 캐릭터가 움직이지 않도록 Action Map을 전환합니다.

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class InputModeSwitcher : MonoBehaviour
{
    [SerializeField] private InputActionAsset inputActions;

    private InputActionMap playerMap;
    private InputActionMap uiMap;

    private void Awake()
    {
        playerMap = inputActions.FindActionMap("Player", throwIfNotFound: true);
        uiMap = inputActions.FindActionMap("UI", throwIfNotFound: true);
    }

    public void SwitchToGameplay()
    {
        uiMap.Disable();
        playerMap.Enable();
        Cursor.lockState = CursorLockMode.Locked;
        Cursor.visible = false;
    }

    public void SwitchToUI()
    {
        playerMap.Disable();
        uiMap.Enable();
        Cursor.lockState = CursorLockMode.None;
        Cursor.visible = true;
    }
}
```

---

## 4.7 흔한 실수와 디버깅 팁

| 증상 | 원인 | 해결 방법 |
| --- | --- | --- |
| 대각선 이동이 더 빠름 | `(1, 1)` 벡터 크기가 `√2 ≈ 1.414` | `if (dir.sqrMagnitude > 1f) dir.Normalize();` (아날로그 스틱 감도 유지) |
| 카메라가 위아래를 볼 때 이동이 느려짐 | `cam.forward`의 `y` 성분을 제거하지 않음 | `camForward.y = 0f;` 후 반드시 `Normalize()` |
| 비활성 오브젝트가 키 입력에 반응 | `OnDisable()`에서 이벤트 구독 해제 누락 | `performed -= ...` 패턴 철저히 준수 |
| `InputSystem` 에셋을 수정했는데 반영 안 됨 | 인스펙터의 `Save Asset` 미클릭 또는 Auto-Save 꺼짐 | Input Actions 에디터 상단의 **Save Asset** 클릭 |
| 마우스 위치가 게임 창 밖에서 튐 | `Pointer.current == null` 체크 누락 | `if (Pointer.current != null)` 방어 코드 작성 |

---

## 요약

1. Unity는 **왼손 좌표계(Y-Up)** 를 사용하며, 월드·로컬·뷰포트·스크린 4가지 좌표 공간을 `TransformPoint`, `WorldToScreenPoint` 등으로 변환합니다.
2. 회전은 짐벌 락과 보간 오류를 피하기 위해 내부적으로 **`Quaternion`** 으로 처리하며, `LookRotation`·`RotateTowards`·`Slerp`를 활용합니다.
3. 프레임레이트 독립성을 위해 이동·회전에 **`Time.deltaTime`** 을 곱하고, 대각선 정규화와 `sqrMagnitude` 거리 비교를 습관화합니다.
4. **New Input System**은 `Action Map` → `Action` → `Binding` 계층으로 입력을 추상화하며, `OnEnable`/`OnDisable`에서 액션 활성화와 이벤트 구독 해제를 쌍으로 관리합니다.

---

## 연습문제

1. **시야각(FOV) 감지기 구현**: `Vector3.Dot`과 `sqrMagnitude`를 사용해 전방 90도, 거리 8m 이내에 플레이어가 들어오면 Gizmo 선 색상을 초록색에서 빨간색으로 바꾸는 `EnemyVision` 컴포넌트를 작성하세요.
2. **궤도 카메라(Orbit Camera) 컨트롤러**: New Input System의 `Look` 액션(`Vector2`)을 받아 타깃 오브젝트 주변을 수평(Yaw)과 수직(Pitch, `-30° ~ 60°` 제한)으로 공전하는 스크립트를 작성하세요.
3. **코요테 타임(Coyote Time) 추가**: 4.6절의 `PlayerLocomotion` 스크립트에서 절벽에서 떨어진 직후 `0.15초` 동안은 점프가 가능하도록 개선하세요.
4. **Action Map 전환 실습**: `Escape` 키(또는 게임패드 `Start` 버튼)를 눌렀을 때 `Player`와 `UI` Action Map이 번갈아 전환되고, `Time.timeScale`이 `0`/`1`로 토글되는 일시정지 컨트롤러를 구현하세요.

---

[◀ 이전: 3장. C# 스크립팅과 생명주기](ch03-CSharp스크립팅과생명주기.md) | [📖 목차](00-목차.md) | [다음: 5장. 2D 게임 개발: Sprite와 Tilemap ▶](ch05-2D게임개발_Sprite와Tilemap.md)
