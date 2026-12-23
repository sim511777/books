# 11장. 프리팹과 ScriptableObject 설계

[◀ 이전: 10장. 오디오 시스템과 파티클 이펙트](ch10-오디오시스템과파티클이펙트.md) | [📖 목차](00-목차.md) | [다음: 12장. 씬 관리와 비동기 리소스: Addressables ▶](ch12-씬관리와비동기리소스_Addressables.md)

---

프로젝트 규모가 커질수록 게임 오브젝트를 씬마다 복사해 붙이는 방식은 곧 유지보수 지옥으로 이어집니다. Unity는 **재사용 가능한 오브젝트 템플릿인 프리팹(Prefab)**과 **재사용 가능한 데이터·이벤트 에셋인 `ScriptableObject`**라는 두 개의 설계 기둥을 제공합니다.

이 장에서는 중첩 프리팹(Nested Prefab)과 프리팹 변형(Prefab Variant), 오버라이드 관리 규칙을 먼저 익힌 뒤, `ScriptableObject`를 활용한 데이터 주도(Data-Driven) 설계, 이벤트 채널(Event Channel) 패턴, 런타임 공유 데이터 주의사항까지 실무 아키텍처 관점에서 깊이 있게 다룹니다.

---

## 1. 프리팹(Prefab) 계층 설계: Nested & Variant

프리팹은 `GameObject` 계층 구조와 컴포넌트 설정값을 하나의 `.prefab` 에셋으로 저장해 씬 곳곳에 인스턴스화하고, 원본을 고치면 모든 인스턴스에 일괄 반영되게 해 줍니다.

### 1) Nested Prefab (중첩 프리팹)

큰 프리팹 안에 작은 독립 프리팹을 자식으로 포함하는 구조입니다.

```text
Enemy_OrcWarrior.prefab (루트)
 ├── Model_Orc.prefab        (메시·머티리얼·Animator)
 ├── Weapon_Axe.prefab       (무기 모델·히트박스)
 └── UI_WorldHealthBar.prefab (머리 위 체력바)
```

`Weapon_Axe.prefab`의 콜라이더 크기를 수정하면 이를 중첩해 사용하는 모든 적 프리팹에 자동으로 반영됩니다.

### 2) Prefab Variant (프리팹 변형)

객체지향의 **상속(Inheritance)**처럼 기본 프리팹(`Enemy_Base.prefab`)의 구조와 컴포넌트를 물려받으면서, 일부 속성이나 자식 오브젝트만 덮어쓴 파생 프리팹을 만듭니다.

```mermaid
flowchart TD
    Base["Enemy_Base.prefab<br/>(NavMeshAgent, Health, AI, HealthBar)"]
    Base --> Melee["Enemy_Goblin.prefab (Variant)<br/>HP=60, Speed=4.5, 근접 무기"]
    Base --> Ranged["Enemy_Archer.prefab (Variant)<br/>HP=45, Speed=3.8, 활 무기"]
    Base --> Boss["Enemy_Boss.prefab (Variant)<br/>HP=800, Scale=1.8, 특수 스킬"]
```

### Overrides 관리 원칙

씬에 배치된 프리팹 인스턴스를 수정하면 인스펙터에 굵은 글씨와 파란색 세로 막대로 **Override**가 표시됩니다.

- **Apply All**: 이 인스턴스의 변경 사항을 원본 프리팹 에셋에 반영합니다.
- **Revert All**: 변경 사항을 버리고 원본 프리팹 상태로 되돌립니다.
- **실무 주의**: 특정 씬에서만 필요한 위치/타겟 지정 외에는 인스턴스 오버라이드를 남기지 말고, 공통 속성은 프리팹 모드(더블 클릭 진입)에서 직접 수정하거나 Variant로 분리하세요.

---

## 2. ScriptableObject의 본질과 메모리 이점

`ScriptableObject`는 `GameObject`에 부착할 필요 없이 `Project` 창에 `.asset` 파일로 독립 존재하는 직렬화 가능한 데이터 컨테이너입니다.

### 왜 MonoBehaviour 대신 ScriptableObject인가?

적 캐릭터가 씬에 100마리 스폰된다고 가정해 봅시다.

- **`MonoBehaviour`에 고정 스탯 저장**: 100개의 인스턴스가 각각 똑같은 이름, 설명, 아이콘 참조, 공격력, 이동속도 데이터를 메모리에 중복 보관합니다.
- **`ScriptableObject`로 데이터 분리**: `EnemyDataSO` 에셋은 메모리에 **단 1개**만 존재하고, 100마리의 적은 그 에셋의 **참조(포인터)**만 공유합니다. 또한 기획자가 코드를 건드리지 않고 인스펙터에서 수치를 튜닝할 수 있습니다.

| 구분 | MonoBehaviour | ScriptableObject |
| :--- | :--- | :--- |
| **부착 대상** | 씬 내 `GameObject` | `Project` 창의 `.asset` 파일 |
| **생명주기** | `Awake`, `Update`, `OnDestroy` 등 | `OnEnable`, `OnDisable`, `OnDestroy` (`Update` 없음) |
| **씬 전환 시** | 파괴됨(`DontDestroyOnLoad` 제외) | 참조가 유지되는 한 씬과 무관하게 존재 |
| **주요 용도** | 게임플레이 동작·상태 실행 | 정적 데이터 테이블, 설정, 이벤트 채널 |

---

## 3. 실전 패턴 1: 데이터 주도(Data-Driven) 에셋 설계

무기나 적 데이터를 `ScriptableObject`로 정의하고, 런타임 컴포넌트가 이를 읽어 초기화하는 패턴입니다.

```csharp
using UnityEngine;

[CreateAssetMenu(fileName = "Weapon_New", menuName = "Game/Data/Weapon Data")]
public class WeaponDataSO : ScriptableObject
{
    [Header("기본 정보")]
    public string weaponId;
    public string displayName;
    public Sprite icon;

    [Header("전투 수치")]
    [Min(1)] public int baseDamage = 10;
    [Min(0.1f)] public float attackCooldown = 0.5f;
    [Min(0.5f)] public float attackRange = 2.0f;

    [Header("연출 에셋")]
    public GameObject hitVfxPrefab;
    public AudioClip[] swingClips;
}
```

> [!WARNING]
> **런타임 데이터 변조(Mutation) 함정**
> 에디터 플레이 모드에서 `ScriptableObject` 필드를 직접 수정(예: `enemyData.currentHp -= 10`)하면 **플레이를 종료해도 원본 `.asset` 파일의 값이 바뀐 채 남아** 버립니다. `ScriptableObject`는 **읽기 전용 정의(Definition)**로 취급하고, 변하는 런타임 값(현재 체력, 쿨타임, 탄약)은 반드시 `MonoBehaviour`나 별도 C# 런타임 클래스에 복사해서 보관하세요.

```csharp
using UnityEngine;

public class WeaponController : MonoBehaviour
{
    [SerializeField] private WeaponDataSO weaponData;

    // 변하는 런타임 상태는 MonoBehaviour 내부에 분리 보관
    private float _nextAttackTime;
    private int _bonusDamage;

    public int EffectiveDamage => weaponData.baseDamage + _bonusDamage;

    public bool TryAttack()
    {
        if (weaponData == null || Time.time < _nextAttackTime)
            return false;

        _nextAttackTime = Time.time + weaponData.attackCooldown;
        Debug.Log($"[{weaponData.displayName}] 공격 실행! 데미지: {EffectiveDamage}");
        return true;
    }

    public void Equip(WeaponDataSO newWeapon)
    {
        weaponData = newWeapon;
        _nextAttackTime = Time.time;
    }
}
```

---

## 4. 실전 패턴 2: Event Channel로 결합도 낮추기

일반 C# `event`나 싱글톤을 쓰면 플레이어 프리팹과 UI 프리팹이 서로를 직접 참조하거나, `GameManager.Instance`에 강하게 결합되기 쉽습니다. **ScriptableObject Event Channel**을 중간 허브로 두면 발행자(Publisher)와 구독자(Subscriber)가 서로의 존재를 전혀 몰라도 통신할 수 있습니다.

```mermaid
flowchart LR
    P["PlayerHealth<br/>(발행자)"] -->|"Raise(current, max)"| CH["HealthChangedEventSO<br/>(프로젝트 에셋)"]
    CH -->|"OnEventRaised"| HUD["PlayerHudView<br/>(구독자)"]
    CH -->|"OnEventRaised"| SFX["DangerAudioTrigger<br/>(구독자)"]
    CH -->|"OnEventRaised"| CAM["CameraShakeController<br/>(구독자)"]
```

### 1) 매개변수 없는 이벤트 채널: `VoidEventChannelSO.cs`

```csharp
using UnityEngine;
using UnityEngine.Events;

[CreateAssetMenu(fileName = "VoidEvent", menuName = "Game/Events/Void Event Channel")]
public class VoidEventChannelSO : ScriptableObject
{
    public event UnityAction OnEventRaised;

    public void RaiseEvent()
    {
        OnEventRaised?.Invoke();
    }
}
```

### 2) 정수 쌍(현재/최대값) 이벤트 채널: `IntPairEventChannelSO.cs`

```csharp
using UnityEngine;
using UnityEngine.Events;

[CreateAssetMenu(fileName = "IntPairEvent", menuName = "Game/Events/Int Pair Event Channel")]
public class IntPairEventChannelSO : ScriptableObject
{
    public event UnityAction<int, int> OnEventRaised;

    public void RaiseEvent(int valueA, int valueB)
    {
        OnEventRaised?.Invoke(valueA, valueB);
    }
}
```

### 3) 발행자/구독자 연결 예시

```csharp
// 발행자: PlayerHealth.cs (UI나 Audio를 전혀 알지 못함)
using UnityEngine;

public class PlayerHealth : MonoBehaviour
{
    [SerializeField] private int maxHealth = 100;
    [SerializeField] private IntPairEventChannelSO onHealthChanged;
    [SerializeField] private VoidEventChannelSO onPlayerDied;

    private int _currentHealth;

    private void Start()
    {
        _currentHealth = maxHealth;
        onHealthChanged?.RaiseEvent(_currentHealth, maxHealth);
    }

    public void TakeDamage(int amount)
    {
        if (_currentHealth <= 0) return;

        _currentHealth = Mathf.Max(0, _currentHealth - amount);
        onHealthChanged?.RaiseEvent(_currentHealth, maxHealth);

        if (_currentHealth == 0)
        {
            onPlayerDied?.RaiseEvent();
        }
    }
}
```

```csharp
// 구독자: HealthChannelListener.cs (필요한 UI나 SFX 오브젝트에 부착)
using UnityEngine;

public class HealthChannelListener : MonoBehaviour
{
    [SerializeField] private IntPairEventChannelSO onHealthChanged;
    [SerializeField] private PlayerHudView hudView;

    private void OnEnable()
    {
        if (onHealthChanged != null)
            onHealthChanged.OnEventRaised += HandleHealthChanged;
    }

    private void OnDisable()
    {
        if (onHealthChanged != null)
            onHealthChanged.OnEventRaised -= HandleHealthChanged;
    }

    private void HandleHealthChanged(int current, int max)
    {
        hudView.SetHealth(current, max);
    }
}
```

> [!TIP]
> **테스트 독립성**: Event Channel을 쓰면 HUD 씬이나 테스트 씬에서 플레이어 프리팹 없이도 인스펙터 테스트 버튼(또는 작은 디버그 스크립트)만으로 `RaiseEvent(30, 100)`을 호출해 UI와 오디오를 즉시 검증할 수 있습니다.

---

## 5. 프리팹 + ScriptableObject 권장 폴더 구조

```text
Assets/
└── _Project/
    ├── Data/
    │   ├── Weapons/          # Weapon_Sword.asset, Weapon_Bow.asset
    │   ├── Enemies/          # Enemy_Goblin.asset, Enemy_Boss.asset
    │   └── Events/           # Ev_PlayerHealthChanged.asset, Ev_PlayerDied.asset
    ├── Prefabs/
    │   ├── Characters/       # Enemy_Base.prefab, Variants/
    │   ├── Props/
    │   └── UI/
    └── Scripts/
        ├── Data/             # WeaponDataSO.cs, EnemyDataSO.cs
        ├── Events/           # VoidEventChannelSO.cs, IntPairEventChannelSO.cs
        └── Gameplay/
```

> [!NOTE]
> `ScriptableObject`는 에디터가 아닌 **빌드된 게임 실행 중**에 디스크에 영구 저장되는 파일이 아닙니다. 플레이어의 세이브 데이터(현재 레벨, 획득 아이템, 설정값)는 14장에서 다루는 JSON/파일 직렬화 시스템으로 별도 저장해야 합니다.

---

## 요약

- **Nested Prefab**으로 조립 단위를 재사용하고, **Prefab Variant**로 공통 베이스에서 파생된 변형을 체계적으로 관리합니다.
- **ScriptableObject**는 메모리를 중복 사용하지 않는 독립 데이터 에셋으로, 기획 수치 분리와 인스펙터 튜닝에 최적화되어 있습니다.
- `ScriptableObject` 필드는 **불변(읽기 전용) 정의 데이터**로만 사용하고, 변하는 런타임 상태는 컴포넌트나 별도 객체로 분리해야 합니다.
- **Event Channel SO** 패턴으로 발행자와 구독자 간 직접 참조와 싱글톤 의존성을 제거해 테스트와 유지보수가 쉬운 아키텍처를 만들 수 있습니다.

## 연습문제

1. `Enemy_Base.prefab`을 만들고, 이를 상속받는 **Prefab Variant** 2종(`Enemy_Fast`, `Enemy_Tank`)을 구성한 뒤 `Enemy_Base`에 `AudioSource`를 추가해 두 변형 모두에 자동 반영되는지 확인하세요.
2. `EnemyDataSO`를 작성해 이름, 최대 체력, 이동 속도, 처치 점수를 담고, `Enemy_Fast`와 `Enemy_Tank`에 각각 다른 `.asset`을 할당해 스폰해 보세요.
3. `IntEventChannelSO`를 만들어 적이 처치될 때마다 `점수`를 발행하고, UI 스크립트가 `Enemy`를 직접 참조하지 않고도 점수를 누적 표시하도록 구현해 보세요.
4. `OnPlayerDied` 이벤트 채널을 만들어 사망 시 UI 게임 오버 패널 표시와 배경음악 일시 정지 스냅샷 전환이 동시에 일어나도록 연결해 보세요.

---

[◀ 이전: 10장. 오디오 시스템과 파티클 이펙트](ch10-오디오시스템과파티클이펙트.md) | [📖 목차](00-목차.md) | [다음: 12장. 씬 관리와 비동기 리소스: Addressables ▶](ch12-씬관리와비동기리소스_Addressables.md)
