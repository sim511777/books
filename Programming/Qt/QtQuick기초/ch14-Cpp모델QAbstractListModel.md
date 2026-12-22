# 14장. C++ 모델: QAbstractListModel

📖 [◀ 이전: 13장. QML과 C++ 연동 기초(QML_ELEMENT)](ch13-QML과Cpp연동기초.md) | [목차](00-목차.md) | [다음: 15장. 비동기 작업, 네트워크와 SQLite ▶](ch15-비동기작업네트워크와SQLite.md)

---

10장에서 우리는 QML의 `ListModel`과 `ListView`/`GridView`, 그리고 `delegate`를 결합해 리스트 UI를 구성하는 방법을 배웠습니다. 하지만 실무 애플리케이션에서 다루는 데이터는 수천~수만 건의 로그, 센서 목록, 데이터베이스 조회 결과, 실시간 갱신되는 주문 내역 등 QML의 `ListModel`로 감당하기 어려운 규모와 복잡도를 지닙니다.

이때 필요한 것이 바로 C++의 **`QAbstractListModel`**입니다. `QAbstractListModel`을 구현하면 C++ `std::vector`나 `QList`에 담긴 데이터를 불필요하게 복사하지 않고 QML 뷰(`ListView`, `GridView`, `Repeater`)에 직접 노출할 수 있으며, 항목이 추가·삭제·수정될 때 변경된 행만 정밀하게 갱신하여 60fps 이상의 부드러운 스크롤을 유지할 수 있습니다.

이 장에서는 Model / View / Delegate 아키텍처를 다시 정리하고, `roleNames()`, `data()`, `setData()`, `beginInsertRows`/`endInsertRows`, 그리고 `QSortFilterProxyModel`을 활용한 실시간 검색·필터·정렬까지 완벽하게 구현해 보겠습니다.

## 1. Qt Quick Model / View / Delegate 아키텍처

Qt의 모델/뷰 아키텍처는 **데이터 저장·관리(Model)**, **배치·스크롤·재활용(View)**, **개별 항목의 시각화(Delegate)** 세 역할을 철저히 분리합니다.

![Qt Quick Model / View / Delegate 아키텍처](images/ch14-model-view-delegate.svg)

`QAbstractListModel`은 이 구조에서 C++ 백엔드와 QML `ListView` 사이의 표준 계약(인터페이스) 역할을 합니다. QML 뷰는 모델에게 "전체 몇 행인가요(`rowCount`)?", "어떤 이름의 필드(역할, Role)들이 있나요(`roleNames`)?", "3번 행의 `name` 값은 무엇인가요(`data`)?"라고 물어볼 뿐이며, 모델이 데이터를 `std::vector`에 보관하든 SQLite에서 읽어오든 신경 쓰지 않습니다.

### 왜 단순 `Q_PROPERTY(QVariantList ...)` 대신 `QAbstractListModel`인가?

초보자들이 자주 묻는 질문입니다. 두 방식의 차이를 비교해 보면 이유가 명확해집니다.

| 비교 항목 | `QVariantList` / `QList<T>` 프로퍼티 | `QAbstractListModel` |
| :--- | :--- | :--- |
| 항목 1개 추가/삭제 시 | 전체 배열이 다시 평가되며 **모든 델리게이트 재생성** | `beginInsertRows` / `endInsertRows`로 **해당 행만 증분 갱신** |
| 스크롤 위치 유지 | 갱신 시 스크롤 위치가 초기화되기 쉬움 | 기존 스크롤 위치와 델리게이트 상태 완벽 유지 |
| 애니메이션 (`add`/`remove`) | 기본 전환 애니메이션 미동작 | `ListView.add`, `remove`, `displaced` 애니메이션 자동 연동 |
| 대용량 데이터(1만 건+) | JS 엔진으로 전체 복사되어 메모리·CPU 부담 급증 | 화면에 보이는 행만 `data()` 호출(지연 로딩) |
| 정렬·필터 | 매번 JS 또는 C++에서 새 배열 생성 | `QSortFilterProxyModel`과 자연스럽게 결합 |

## 2. `QAbstractListModel`의 필수 구현 메서드

`QAbstractListModel`을 상속한 커스텀 리스트 모델에서 최소한 구현해야 하는 가상 함수는 다음 세 가지입니다.

1. **`rowCount(const QModelIndex &parent = QModelIndex()) const`**: 리스트의 전체 항목 수를 반환합니다. 트리 모델이 아닌 리스트 모델에서는 `if (parent.isValid()) return 0;`로 방어하는 것이 관례입니다.
2. **`data(const QModelIndex &index, int role = Qt::DisplayRole) const`**: 지정한 행(`index.row()`)과 역할(`role`)에 해당하는 값을 `QVariant`로 반환합니다.
3. **`roleNames() const`**: 정수 `role` 값과 QML 델리게이트에서 사용할 문자열 이름(`QByteArray`)의 매핑 테이블(`QHash<int, QByteArray>`)을 반환합니다.

여기에 **수정 가능한 모델**을 만들려면 다음을 추가합니다.

4. **`setData(const QModelIndex &index, const QVariant &value, int role = Qt::EditRole)`**: 값을 갱신하고 성공 시 `emit dataChanged(index, index, {role});`를 방출한 뒤 `true`를 반환합니다.
5. **`flags(const QModelIndex &index) const`**: `Qt::ItemIsEditable` 플래그를 포함시킵니다.

### 사용자 정의 Role 설계 원칙

Qt는 `Qt::DisplayRole`, `Qt::ToolTipRole` 같은 내장 역할을 정의해 두었지만, QML용 커스텀 역할은 반드시 **`Qt::UserRole + 1`** 이상부터 정의해야 충돌을 피할 수 있습니다.

```cpp
enum Roles {
    IdRole = Qt::UserRole + 1,
    NameRole,
    CategoryRole,
    PriceRole,
    InStockRole,
    QuantityRole
};
Q_ENUM(Roles)
```

> **참고**: `QML_ELEMENT`와 `Q_OBJECT`가 선언된 모델 클래스에서는 QML `delegate` 안에서 `required property string name`처럼 **required property**를 선언하면, `roleNames()`의 키와 자동 매핑될 뿐 아니라 `qmllint`의 타입 검사와 AOT 최적화까지 받을 수 있습니다.

## 3. 실전 예제: `TaskListModel` 구현하기

할 일 목록(작업명, 카테고리, 완료 여부, 우선순위)을 관리하는 C++20 `TaskListModel`을 작성해 보겠습니다. 추가, 삭제, 토글, 전체 삭제, 카운트 프로퍼티까지 실무에서 꼭 필요한 기능을 모두 담습니다.

### TaskListModel.hpp

```cpp
#pragma once

#include <QAbstractListModel>
#include <QString>
#include <QtQmlIntegration>
#include <vector>

struct TaskItem {
    int id{0};
    QString title;
    QString category;
    int priority{1}; // 1(낮음) ~ 3(높음)
    bool done{false};
};

class TaskListModel : public QAbstractListModel
{
    Q_OBJECT
    QML_ELEMENT

    Q_PROPERTY(int count READ rowCount NOTIFY countChanged FINAL)
    Q_PROPERTY(int completedCount READ completedCount NOTIFY completedCountChanged FINAL)

public:
    enum TaskRoles {
        IdRole = Qt::UserRole + 1,
        TitleRole,
        CategoryRole,
        PriorityRole,
        DoneRole
    };
    Q_ENUM(TaskRoles)

    explicit TaskListModel(QObject *parent = nullptr);

    // QAbstractListModel 필수 오버라이드
    int rowCount(const QModelIndex &parent = QModelIndex()) const override;
    QVariant data(const QModelIndex &index, int role = Qt::DisplayRole) const override;
    bool setData(const QModelIndex &index, const QVariant &value, int role = Qt::EditRole) override;
    Qt::ItemFlags flags(const QModelIndex &index) const override;
    QHash<int, QByteArray> roleNames() const override;

    int completedCount() const;

    // QML에서 호출 가능한 조작 API
    Q_INVOKABLE void addTask(const QString &title, const QString &category, int priority = 2);
    Q_INVOKABLE void removeTask(int row);
    Q_INVOKABLE void toggleDone(int row);
    Q_INVOKABLE void clearCompleted();

signals:
    void countChanged();
    void completedCountChanged();

private:
    std::vector<TaskItem> m_items;
    int m_nextId{1};
};
```

### TaskListModel.cpp

```cpp
#include "TaskListModel.hpp"

#include <algorithm>

TaskListModel::TaskListModel(QObject *parent)
    : QAbstractListModel(parent)
{
    // 초기 샘플 데이터
    addTask(QStringLiteral("CMake qt_add_qml_module 설정"), QStringLiteral("개발"), 3);
    addTask(QStringLiteral("QAbstractListModel 단위 테스트 작성"), QStringLiteral("테스트"), 3);
    addTask(QStringLiteral("UI 다크 모드 컬러 토큰 검토"), QStringLiteral("디자인"), 2);
    addTask(QStringLiteral("릴리스 노트 초안 정리"), QStringLiteral("문서"), 1);
}

int TaskListModel::rowCount(const QModelIndex &parent) const
{
    if (parent.isValid())
        return 0;
    return static_cast<int>(m_items.size());
}

QVariant TaskListModel::data(const QModelIndex &index, int role) const
{
    if (!index.isValid())
        return {};

    const int row = index.row();
    if (row < 0 || row >= static_cast<int>(m_items.size()))
        return {};

    const TaskItem &item = m_items[static_cast<std::size_t>(row)];

    switch (role) {
    case IdRole:       return item.id;
    case TitleRole:    return item.title;
    case CategoryRole: return item.category;
    case PriorityRole: return item.priority;
    case DoneRole:     return item.done;
    default:           return {};
    }
}

bool TaskListModel::setData(const QModelIndex &index, const QVariant &value, int role)
{
    if (!index.isValid())
        return false;

    const int row = index.row();
    if (row < 0 || row >= static_cast<int>(m_items.size()))
        return false;

    TaskItem &item = m_items[static_cast<std::size_t>(row)];
    bool changed = false;

    switch (role) {
    case TitleRole: {
        const QString v = value.toString();
        if (item.title != v) {
            item.title = v;
            changed = true;
        }
        break;
    }
    case CategoryRole: {
        const QString v = value.toString();
        if (item.category != v) {
            item.category = v;
            changed = true;
        }
        break;
    }
    case PriorityRole: {
        const int v = std::clamp(value.toInt(), 1, 3);
        if (item.priority != v) {
            item.priority = v;
            changed = true;
        }
        break;
    }
    case DoneRole: {
        const bool v = value.toBool();
        if (item.done != v) {
            item.done = v;
            changed = true;
        }
        break;
    }
    default:
        return false;
    }

    if (!changed)
        return false;

    emit dataChanged(index, index, {role});
    if (role == DoneRole)
        emit completedCountChanged();
    return true;
}

Qt::ItemFlags TaskListModel::flags(const QModelIndex &index) const
{
    if (!index.isValid())
        return Qt::NoItemFlags;
    return QAbstractListModel::flags(index) | Qt::ItemIsEditable;
}

QHash<int, QByteArray> TaskListModel::roleNames() const
{
    return {
        { IdRole,       "taskId" },
        { TitleRole,    "title" },
        { CategoryRole, "category" },
        { PriorityRole, "priority" },
        { DoneRole,     "done" }
    };
}

int TaskListModel::completedCount() const
{
    return static_cast<int>(std::ranges::count_if(m_items, [](const TaskItem &item) {
        return item.done;
    }));
}

void TaskListModel::addTask(const QString &title, const QString &category, int priority)
{
    const QString trimmed = title.trimmed();
    if (trimmed.isEmpty())
        return;

    const int insertRow = static_cast<int>(m_items.size());
    beginInsertRows(QModelIndex(), insertRow, insertRow);
    m_items.push_back(TaskItem{
        .id = m_nextId++,
        .title = trimmed,
        .category = category.trimmed().isEmpty() ? QStringLiteral("일반") : category.trimmed(),
        .priority = std::clamp(priority, 1, 3),
        .done = false
    });
    endInsertRows();

    emit countChanged();
}

void TaskListModel::removeTask(int row)
{
    if (row < 0 || row >= static_cast<int>(m_items.size()))
        return;

    const bool wasDone = m_items[static_cast<std::size_t>(row)].done;

    beginRemoveRows(QModelIndex(), row, row);
    m_items.erase(m_items.begin() + row);
    endRemoveRows();

    emit countChanged();
    if (wasDone)
        emit completedCountChanged();
}

void TaskListModel::toggleDone(int row)
{
    const QModelIndex idx = index(row, 0);
    if (!idx.isValid())
        return;

    const bool current = m_items[static_cast<std::size_t>(row)].done;
    setData(idx, !current, DoneRole);
}

void TaskListModel::clearCompleted()
{
    bool removedAny = false;
    // 뒤에서부터 삭제해야 인덱스가 밀리지 않습니다.
    for (int i = static_cast<int>(m_items.size()) - 1; i >= 0; --i) {
        if (m_items[static_cast<std::size_t>(i)].done) {
            beginRemoveRows(QModelIndex(), i, i);
            m_items.erase(m_items.begin() + i);
            endRemoveRows();
            removedAny = true;
        }
    }

    if (removedAny) {
        emit countChanged();
        emit completedCountChanged();
    }
}
```

> **주의**: `beginInsertRows(parent, first, last)`와 `beginRemoveRows(parent, first, last)`의 `last` 인자는 **포함(inclusive)** 인덱스입니다. 예를 들어 1개를 추가할 때는 `(QModelIndex(), row, row)`로 호출해야 합니다. 또한 반드시 **내부 컨테이너 변경 전에 `begin...`**, **변경 직후에 `end...`**를 짝지어 호출해야 뷰가 내부 인덱스를 안전하게 갱신합니다.

### 전체 교체 시에는 `beginResetModel` / `endResetModel`

네트워크에서 전혀 새로운 목록을 통째로 받아오거나 대량으로 갈아엎을 때는 개별 `beginInsertRows` 대신 `beginResetModel()`과 `endResetModel()` 쌍을 사용합니다. 단, 모델 리셋은 뷰의 스크롤 위치와 현재 선택을 초기화하므로 **정말 전체를 교체할 때만** 사용해야 합니다.

## 4. `QSortFilterProxyModel`로 검색·필터·정렬 구현하기

원본 모델(`TaskListModel`)의 데이터를 직접 건드리거나 재배열하면 인덱스가 뒤바뀌고 원본 순서가 사라집니다. 이때 **`QSortFilterProxyModel`**을 원본 모델과 뷰 사이에 끼워 넣으면, 원본 데이터를 보존한 채 **실시간 검색, 카테고리 필터, 우선순위 정렬**을 매우 깔끔하게 처리할 수 있습니다.

### TaskFilterProxyModel.hpp

```cpp
#pragma once

#include <QSortFilterProxyModel>
#include <QString>
#include <QtQmlIntegration>

class TaskFilterProxyModel : public QSortFilterProxyModel
{
    Q_OBJECT
    QML_ELEMENT

    Q_PROPERTY(QString searchText READ searchText WRITE setSearchText NOTIFY searchTextChanged FINAL)
    Q_PROPERTY(bool hideCompleted READ hideCompleted WRITE setHideCompleted NOTIFY hideCompletedChanged FINAL)
    Q_PROPERTY(bool sortByPriority READ sortByPriority WRITE setSortByPriority NOTIFY sortByPriorityChanged FINAL)

public:
    explicit TaskFilterProxyModel(QObject *parent = nullptr);

    QString searchText() const { return m_searchText; }
    void setSearchText(const QString &text);

    bool hideCompleted() const { return m_hideCompleted; }
    void setHideCompleted(bool hide);

    bool sortByPriority() const { return m_sortByPriority; }
    void setSortByPriority(bool enabled);

    // 프록시 행 번호를 원본 모델 행 번호로 변환해 QML에서 안전하게 삭제/토글
    Q_INVOKABLE int sourceRowForProxyRow(int proxyRow) const;

signals:
    void searchTextChanged();
    void hideCompletedChanged();
    void sortByPriorityChanged();

protected:
    bool filterAcceptsRow(int sourceRow, const QModelIndex &sourceParent) const override;
    bool lessThan(const QModelIndex &sourceLeft, const QModelIndex &sourceRight) const override;

private:
    QString m_searchText;
    bool m_hideCompleted{false};
    bool m_sortByPriority{false};
};
```

### TaskFilterProxyModel.cpp

```cpp
#include "TaskFilterProxyModel.hpp"
#include "TaskListModel.hpp"

TaskFilterProxyModel::TaskFilterProxyModel(QObject *parent)
    : QSortFilterProxyModel(parent)
{
    setDynamicSortFilter(true);
    setFilterCaseSensitivity(Qt::CaseInsensitive);
}

void TaskFilterProxyModel::setSearchText(const QString &text)
{
    if (m_searchText == text)
        return;
    m_searchText = text;
    invalidateFilter();
    emit searchTextChanged();
}

void TaskFilterProxyModel::setHideCompleted(bool hide)
{
    if (m_hideCompleted == hide)
        return;
    m_hideCompleted = hide;
    invalidateFilter();
    emit hideCompletedChanged();
}

void TaskFilterProxyModel::setSortByPriority(bool enabled)
{
    if (m_sortByPriority == enabled)
        return;
    m_sortByPriority = enabled;
    sort(enabled ? 0 : -1, enabled ? Qt::DescendingOrder : Qt::AscendingOrder);
    emit sortByPriorityChanged();
}

int TaskFilterProxyModel::sourceRowForProxyRow(int proxyRow) const
{
    const QModelIndex proxyIdx = index(proxyRow, 0);
    if (!proxyIdx.isValid())
        return -1;
    return mapToSource(proxyIdx).row();
}

bool TaskFilterProxyModel::filterAcceptsRow(int sourceRow, const QModelIndex &sourceParent) const
{
    const QAbstractItemModel *src = sourceModel();
    if (!src)
        return false;

    const QModelIndex idx = src->index(sourceRow, 0, sourceParent);
    if (m_hideCompleted && src->data(idx, TaskListModel::DoneRole).toBool())
        return false;

    if (!m_searchText.isEmpty()) {
        const QString title = src->data(idx, TaskListModel::TitleRole).toString();
        const QString category = src->data(idx, TaskListModel::CategoryRole).toString();
        if (!title.contains(m_searchText, Qt::CaseInsensitive) &&
            !category.contains(m_searchText, Qt::CaseInsensitive)) {
            return false;
        }
    }
    return true;
}

bool TaskFilterProxyModel::lessThan(const QModelIndex &sourceLeft, const QModelIndex &sourceRight) const
{
    if (!m_sortByPriority)
        return sourceLeft.row() < sourceRight.row();

    const int leftPrio = sourceModel()->data(sourceLeft, TaskListModel::PriorityRole).toInt();
    const int rightPrio = sourceModel()->data(sourceRight, TaskListModel::PriorityRole).toInt();
    if (leftPrio != rightPrio)
        return leftPrio < rightPrio;

    const int leftId = sourceModel()->data(sourceLeft, TaskListModel::IdRole).toInt();
    const int rightId = sourceModel()->data(sourceRight, TaskListModel::IdRole).toInt();
    return leftId < rightId;
}
```

> **팁**: Qt 6.9 이상에서는 `beginFilterChange()` / `endFilterChange()`가 권장되며, 이전 Qt 6.x에서는 `invalidateFilter()`가 표준입니다. 프로젝트의 최소 지원 버전에 맞춰 선택하세요.

## 5. QML에서 프록시 모델과 `ListView` 연결하기

이제 `Main.qml`에서 `TaskListModel`을 `TaskFilterProxyModel`의 `sourceModel`로 연결하고, 검색·필터·정렬·추가·완료 토글·삭제가 자연스럽게 동작하는 UI를 완성해 보겠습니다.

```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
import ModelDemo

ApplicationWindow {
    width: 640
    height: 520
    visible: true
    title: "QAbstractListModel + QSortFilterProxyModel"

    TaskListModel {
        id: taskModel
    }

    TaskFilterProxyModel {
        id: filteredModel
        sourceModel: taskModel
        searchText: searchField.text
        hideCompleted: hideDoneCheck.checked
        sortByPriority: sortPrioCheck.checked
    }

    ColumnLayout {
        anchors.fill: parent
        anchors.margins: 16
        spacing: 12

        // 상단 입력 바
        RowLayout {
            Layout.fillWidth: true
            TextField {
                id: newTitleField
                Layout.fillWidth: true
                placeholderText: "새 할 일을 입력하세요..."
                onAccepted: addButton.clicked()
            }
            ComboBox {
                id: priorityBox
                model: ["낮음", "보통", "높음"]
                currentIndex: 1
            }
            Button {
                id: addButton
                text: "추가"
                onClicked: {
                    taskModel.addTask(newTitleField.text, "업무", priorityBox.currentIndex + 1)
                    newTitleField.clear()
                }
            }
        }

        // 검색 및 필터 바
        RowLayout {
            Layout.fillWidth: true
            TextField {
                id: searchField
                Layout.fillWidth: true
                placeholderText: "제목 또는 카테고리 검색..."
            }
            CheckBox {
                id: hideDoneCheck
                text: "완료 숨기기"
            }
            CheckBox {
                id: sortPrioCheck
                text: "우선순위 정렬"
            }
        }

        // 리스트 뷰
        ListView {
            id: listView
            Layout.fillWidth: true
            Layout.fillHeight: true
            clip: true
            spacing: 8
            model: filteredModel

            add: Transition {
                NumberAnimation { properties: "opacity"; from: 0; to: 1; duration: 180 }
            }
            remove: Transition {
                NumberAnimation { properties: "opacity"; to: 0; duration: 160 }
            }
            displaced: Transition {
                NumberAnimation { properties: "y"; duration: 200; easing.type: Easing.OutCubic }
            }

            delegate: Rectangle {
                id: delegateRoot
                required property int index
                required property int taskId
                required property string title
                required property string category
                required property int priority
                required property bool done

                width: listView.width
                height: 56
                radius: 8
                color: delegateRoot.done ? "#F1F5F9" : "#FFFFFF"
                border.color: "#CBD5E1"

                RowLayout {
                    anchors.fill: parent
                    anchors.margins: 12
                    spacing: 10

                    CheckBox {
                        checked: delegateRoot.done
                        onToggled: {
                            const srcRow = filteredModel.sourceRowForProxyRow(delegateRoot.index)
                            taskModel.toggleDone(srcRow)
                        }
                    }

                    Label {
                        text: delegateRoot.title
                        Layout.fillWidth: true
                        elide: Text.ElideRight
                        font.strikeout: delegateRoot.done
                        color: delegateRoot.done ? "#94A3B8" : "#0F172A"
                    }

                    Label {
                        text: delegateRoot.category
                        font.pixelSize: 12
                        color: "#475569"
                    }

                    Label {
                        text: "P" + delegateRoot.priority
                        font.bold: true
                        color: delegateRoot.priority === 3 ? "#DC2626"
                             : delegateRoot.priority === 2 ? "#D97706" : "#0284C7"
                    }

                    Button {
                        text: "삭제"
                        onClicked: {
                            const srcRow = filteredModel.sourceRowForProxyRow(delegateRoot.index)
                            taskModel.removeTask(srcRow)
                        }
                    }
                }
            }
        }

        // 하단 상태 바
        RowLayout {
            Layout.fillWidth: true
            Label {
                text: "전체 " + taskModel.count + "건 · 완료 " + taskModel.completedCount + "건 · 표시 중 " + listView.count + "건"
                Layout.fillWidth: true
            }
            Button {
                text: "완료 항목 정리"
                enabled: taskModel.completedCount > 0
                onClicked: taskModel.clearCompleted()
            }
        }
    }
}
```

### 핵심 포인트: 프록시 인덱스 vs 원본 인덱스

`filteredModel`을 `ListView.model`로 사용할 때 델리게이트의 `index`는 **프록시 모델의 행 번호**입니다. 만약 이 번호를 그대로 `taskModel.removeTask(index)`에 넘기면, 필터가 걸려 있거나 정렬된 상태에서 **전혀 다른 항목이 삭제되는 치명적 버그**가 발생합니다. 반드시 `filteredModel.sourceRowForProxyRow(index)`로 원본 행 번호로 변환해 호출해야 합니다.

## 6. 실무 성능 체크리스트

- **`dataChanged()`의 세 번째 인자(`roles`)를 명시하세요**: `{DoneRole}`처럼 실제 바뀐 역할만 알려야 델리게이트의 다른 바인딩이 불필요하게 재평가되지 않습니다.
- **`std::vector::reserve()` 활용**: 대량 데이터를 한 번에 적재할 때는 미리 메모리를 예약해 재할당 비용을 없애세요.
- **배치 삽입**: 100건을 추가할 때는 루프 안에서 `beginInsertRows`를 100번 호출하지 말고, `beginInsertRows(QModelIndex(), start, start + 99)`로 한 번만 감싸는 것이 훨씬 빠릅니다.
- **CMake 등록**: `TaskListModel.hpp/.cpp`와 `TaskFilterProxyModel.hpp/.cpp`를 모두 `qt_add_qml_module(... SOURCES ...)`에 추가하고, `target_link_libraries`에 `Qt6::Quick`이 링크되어 있는지 확인하세요. (`QSortFilterProxyModel`은 `Qt6::Core`에 포함되어 있습니다.)

---

## 요약

- `QAbstractListModel`은 대량 데이터와 실시간 갱신이 필요한 리스트를 복사 없이 효율적으로 QML 뷰에 연결하는 표준 인터페이스입니다.
- 필수 메서드는 `rowCount()`, `data()`, `roleNames()`이며, 양방향 편집이 필요하면 `setData()`와 `flags()`를 추가합니다.
- 행 추가/삭제 시에는 반드시 컨테이너 수정 전후를 `beginInsertRows`/`endInsertRows`, `beginRemoveRows`/`endRemoveRows`로 감싸 증분 갱신을 보장합니다.
- `QSortFilterProxyModel`을 원본 모델과 뷰 사이에 배치하면 원본 순서를 훼손하지 않고 실시간 검색, 필터, 정렬을 깔끔하게 구현할 수 있습니다.
- 프록시 모델 사용 시 QML 델리게이트의 `index`는 프록시 기준이므로, 원본 모델 조작 전에는 항상 `mapToSource()`로 변환해야 합니다.

## 연습문제

1. `TaskListModel`에 `Q_INVOKABLE void updateTitle(int row, const QString &newTitle)`을 추가하고, QML에서 항목을 더블클릭하면 제목을 인라인으로 편집할 수 있도록 확장해 보세요.
2. `TaskFilterProxyModel`에 `QString categoryFilter` 프로퍼티를 추가하고, `ComboBox`로 `"전체"`, `"개발"`, `"테스트"`, `"디자인"`, `"문서"`를 선택해 필터링되도록 구현해 보세요.
3. `TaskListModel`에 100개의 더미 항목을 한 번에 추가하는 `Q_INVOKABLE void addBulkTasks(int count)`를 작성하되, `beginInsertRows`를 단 한 번만 호출하는 배치 삽입으로 구현해 보세요.
4. `filteredModel.sourceRowForProxyRow()`를 사용하지 않고 `index`를 직접 `taskModel.removeTask()`에 넘겼을 때, 정렬 또는 검색 상태에서 어떤 버그가 재현되는지 확인해 보세요.
5. `TaskItem`에 `QDateTime createdAt` 필드를 추가하고, `roleNames()`에 `"createdAtText"` 역할을 노출해 델리게이트에 `yyyy-MM-dd HH:mm` 형식으로 표시되도록 수정해 보세요.

---

📖 [◀ 이전: 13장. QML과 C++ 연동 기초(QML_ELEMENT)](ch13-QML과Cpp연동기초.md) | [목차](00-목차.md) | [다음: 15장. 비동기 작업, 네트워크와 SQLite ▶](ch15-비동기작업네트워크와SQLite.md)
