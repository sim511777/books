# 15장. 비동기 작업, 네트워크와 SQLite

📖 [◀ 이전: 14장. C++ 모델: QAbstractListModel](ch14-Cpp모델QAbstractListModel.md) | [목차](00-목차.md) | [다음: 16장. 국제화(i18n), 설정 저장과 차트 ▶](ch16-국제화설정저장과차트.md)

---

GUI 애플리케이션에서 가장 치명적인 사용자 경험 저하는 바로 **화면 멈춤(UI Freezing)**입니다. Qt Quick의 QML 엔진과 이벤트 루프는 기본적으로 메인(GUI) 스레드에서 동작합니다. 만약 버튼 클릭 핸들러 안에서 수 초가 걸리는 대량 계산, 파일 압축, 동기식 네트워크 요청, 또는 무거운 데이터베이스 쿼리를 실행하면, 그 동안 모든 애니메이션과 터치·클릭 입력이 완전히 멈추고 운영체제는 "응답 없음" 경고를 띄우게 됩니다.

이 장에서는 GUI 스레드를 단 1밀리초도 막지 않으면서 백엔드 작업을 처리하는 세 가지 핵심 기술을 익혀 보겠습니다.

1. **`QNetworkAccessManager`**를 활용한 비동기 HTTP/REST JSON 통신
2. **`QtConcurrent::run` / `QFutureWatcher`**와 **`QThread` 워커 객체**를 활용한 백그라운드 연산 및 시그널 기반 UI 업데이트
3. **`QSqlDatabase` (SQLite)**를 이용한 로컬 영속 저장소 구축과 안전한 파라미터 바인딩

## 1. CMake 모듈 추가

네트워크, 동시성, SQL 기능을 사용하려면 `CMakeLists.txt`에 해당 Qt 6 모듈을 추가하고 링크해야 합니다.

```cmake
find_package(Qt6 REQUIRED COMPONENTS Quick Network Concurrent Sql)

qt_add_qml_module(appAsyncDemo
    URI AsyncDemo
    VERSION 1.0
    QML_FILES
        Main.qml
    SOURCES
        ApiClient.hpp
        ApiClient.cpp
        HeavyWorker.hpp
        HeavyWorker.cpp
        LocalDatabase.hpp
        LocalDatabase.cpp
)

target_link_libraries(appAsyncDemo
    PRIVATE
        Qt6::Quick
        Qt6::Network
        Qt6::Concurrent
        Qt6::Sql
)
```

> **참고**: Qt 6에서 `QNetworkAccessManager`로 HTTPS(`https://`) 주소에 요청을 보낼 때는 OpenSSL 런타임 라이브러리(또는 플랫폼 네이티브 TLS 백엔드인 Schannel/SecureTransport)가 필요합니다. Windows/macOS에서는 Qt 6 기본 배포판이 OS 네이티브 TLS 백엔드를 지원합니다.

## 2. `QNetworkAccessManager`로 비동기 REST API 호출하기

`QNetworkAccessManager`는 내부적으로 비동기 이벤트 기반 I/O를 사용하므로, **별도의 스레드를 만들지 않고도** 메인 스레드에서 UI를 멈추지 않게 HTTP 요청을 처리할 수 있습니다. 요청을 보내면 즉시 `QNetworkReply*`를 반환하고, 응답이 도착하면 `finished` 시그널을 방출합니다.

### ApiClient.hpp

```cpp
#pragma once

#include <QNetworkAccessManager>
#include <QObject>
#include <QString>
#include <QtQmlIntegration>

class ApiClient : public QObject
{
    Q_OBJECT
    QML_ELEMENT

    Q_PROPERTY(bool loading READ loading NOTIFY loadingChanged FINAL)
    Q_PROPERTY(QString responseText READ responseText NOTIFY responseTextChanged FINAL)
    Q_PROPERTY(QString errorText READ errorText NOTIFY errorTextChanged FINAL)

public:
    explicit ApiClient(QObject *parent = nullptr);

    bool loading() const { return m_loading; }
    QString responseText() const { return m_responseText; }
    QString errorText() const { return m_errorText; }

    Q_INVOKABLE void fetchPost(int postId);

signals:
    void loadingChanged();
    void responseTextChanged();
    void errorTextChanged();
    void postLoaded(const QString &title, const QString &body);

private:
    void setLoading(bool loading);
    void setError(const QString &error);

    QNetworkAccessManager m_manager;
    bool m_loading{false};
    QString m_responseText;
    QString m_errorText;
};
```

### ApiClient.cpp

```cpp
#include "ApiClient.hpp"

#include <QJsonDocument>
#include <QJsonObject>
#include <QNetworkReply>
#include <QNetworkRequest>
#include <QUrl>

ApiClient::ApiClient(QObject *parent)
    : QObject(parent)
{
}

void ApiClient::fetchPost(int postId)
{
    if (m_loading)
        return;

    setLoading(true);
    setError({});

    const QUrl url(QStringLiteral("https://jsonplaceholder.typicode.com/posts/%1").arg(postId));
    QNetworkRequest request(url);
    request.setHeader(QNetworkRequest::UserAgentHeader, QStringLiteral("QtQuickAsyncDemo/1.0"));
    request.setTransferTimeout(5000); // 5초 타임아웃

    QNetworkReply *reply = m_manager.get(request);

    connect(reply, &QNetworkReply::finished, this, [this, reply]() {
        // 반드시 이벤트 루프 복귀 후 메모리 해제
        reply->deleteLater();
        setLoading(false);

        if (reply->error() != QNetworkReply::NoError) {
            setError(QStringLiteral("네트워크 오류: %1").arg(reply->errorString()));
            return;
        }

        const QByteArray payload = reply->readAll();
        QJsonParseError parseError{};
        const QJsonDocument doc = QJsonDocument::fromJson(payload, &parseError);

        if (parseError.error != QJsonParseError::NoError || !doc.isObject()) {
            setError(QStringLiteral("JSON 파싱 실패: %1").arg(parseError.errorString()));
            return;
        }

        const QJsonObject obj = doc.object();
        const QString title = obj.value(QStringLiteral("title")).toString();
        const QString body = obj.value(QStringLiteral("body")).toString();

        m_responseText = QStringLiteral("[%1]\n%2").arg(title, body);
        emit responseTextChanged();
        emit postLoaded(title, body);
    });
}

void ApiClient::setLoading(bool loading)
{
    if (m_loading == loading)
        return;
    m_loading = loading;
    emit loadingChanged();
}

void ApiClient::setError(const QString &error)
{
    if (m_errorText == error)
        return;
    m_errorText = error;
    emit errorTextChanged();
}
```

### `QNetworkReply` 메모리 관리 핵심

`QNetworkAccessManager::get()`이 반환한 `QNetworkReply*`의 소유권은 호출자에게 있습니다. `finished` 슬롯에서 `delete reply`를 직접 호출하면 내부 시그널 정리 중에 크래시가 날 수 있으므로, 반드시 **`reply->deleteLater()`**를 호출해야 합니다. 또한 `setTransferTimeout()`을 설정해 서버 무응답 시 요청이 영원히 대기하지 않도록 보호합니다.

## 3. CPU 집약 작업 오프로딩: `QtConcurrent` vs `QThread`

네트워크 I/O와 달리 이미지 필터링, 대용량 파일 해시 계산, 수치 시뮬레이션 같은 **CPU 집약 작업**은 별도의 스레드에서 실행해야 합니다. Qt는 상황에 따라 두 가지 대표 패턴을 제공합니다.

| 기준 | `QtConcurrent::run` + `QFutureWatcher` | `QThread` + 워커 객체 (`moveToThread`) |
| :--- | :--- | :--- |
| 적합한 작업 | 단발성 계산, 병렬 매핑/축소, 파일 파싱 | 장시간 유지되는 루프, 시리얼/소켓 통신, 상태 머신 |
| 스레드 수명 | 전역 스레드 풀(`QThreadPool`) 재사용 | 전용 스레드 직접 생성·종료 관리 |
| 코드 복잡도 | 매우 간결 | 중간 (종료/시그널 연결 주의 필요) |
| 진행률 보고 | 별도 시그널 또는 `QPromise` 필요 | 워커에서 `emit progress(int)` 자연스럽게 방출 |

### 3.1 `QtConcurrent::run`과 `QFutureWatcher` 예제

Qt 6에서는 `QtConcurrent::run`과 `QFutureWatcher<T>`를 조합하면 백그라운드 스레드 결과를 **메인 스레드 슬롯에서 안전하게** 수신해 `Q_PROPERTY`를 갱신할 수 있습니다.

```cpp
// HeavyWorker.hpp
#pragma once

#include <QFutureWatcher>
#include <QObject>
#include <QString>
#include <QtQmlIntegration>

class HeavyWorker : public QObject
{
    Q_OBJECT
    QML_ELEMENT

    Q_PROPERTY(bool busy READ busy NOTIFY busyChanged FINAL)
    Q_PROPERTY(int primeCount READ primeCount NOTIFY primeCountChanged FINAL)
    Q_PROPERTY(qint64 elapsedMs READ elapsedMs NOTIFY elapsedMsChanged FINAL)

public:
    explicit HeavyWorker(QObject *parent = nullptr);

    bool busy() const { return m_busy; }
    int primeCount() const { return m_primeCount; }
    qint64 elapsedMs() const { return m_elapsedMs; }

    Q_INVOKABLE void countPrimesUpTo(int limit);

signals:
    void busyChanged();
    void primeCountChanged();
    void elapsedMsChanged();

private:
    struct Result {
        int count{0};
        qint64 elapsedMs{0};
    };

    static Result computePrimes(int limit);

    QFutureWatcher<Result> m_watcher;
    bool m_busy{false};
    int m_primeCount{0};
    qint64 m_elapsedMs{0};
};
```

```cpp
// HeavyWorker.cpp
#include "HeavyWorker.hpp"

#include <QElapsedTimer>
#include <QtConcurrent>

HeavyWorker::HeavyWorker(QObject *parent)
    : QObject(parent)
{
    connect(&m_watcher, &QFutureWatcher<Result>::finished, this, [this]() {
        const Result r = m_watcher.result();
        m_primeCount = r.count;
        m_elapsedMs = r.elapsedMs;
        m_busy = false;
        emit primeCountChanged();
        emit elapsedMsChanged();
        emit busyChanged();
    });
}

void HeavyWorker::countPrimesUpTo(int limit)
{
    if (m_busy || limit < 2)
        return;

    m_busy = true;
    emit busyChanged();

    // 백그라운드 스레드 풀에서 실행
    QFuture<Result> future = QtConcurrent::run(&HeavyWorker::computePrimes, limit);
    m_watcher.setFuture(future);
}

HeavyWorker::Result HeavyWorker::computePrimes(int limit)
{
    QElapsedTimer timer;
    timer.start();

    int count = 0;
    for (int n = 2; n <= limit; ++n) {
        bool isPrime = true;
        for (int d = 2; d * d <= n; ++d) {
            if (n % d == 0) {
                isPrime = false;
                break;
            }
        }
        if (isPrime)
            ++count;
    }

    return Result{.count = count, .elapsedMs = timer.elapsed()};
}
```

### 3.2 `QThread` 워커 객체 패턴 핵심 규칙

장시간 동작하는 워커가 필요하다면 `QThread`를 상속해 `run()`을 오버라이드하기보다, **`QObject` 워커를 만들어 `moveToThread()`로 옮기는 방식**이 Qt의 정석입니다.

```cpp
auto *thread = new QThread(this);
auto *worker = new SerialWorker(); // parent는 반드시 nullptr!
worker->moveToThread(thread);

connect(thread, &QThread::started, worker, &SerialWorker::startLoop);
connect(worker, &SerialWorker::dataReady, this, &Controller::handleData);
connect(worker, &SerialWorker::finished, thread, &QThread::quit);
connect(thread, &QThread::finished, worker, &QObject::deleteLater);
connect(thread, &QThread::finished, thread, &QObject::deleteLater);

thread->start();
```

> **주의**: 워커 스레드에서 QML 객체나 GUI 관련 프로퍼티를 **직접 읽고 쓰면 절대 안 됩니다.** 워커는 오직 `emit dataReady(...)`처럼 시그널만 방출해야 합니다. Qt의 `Qt::AutoConnection`이 송신자/수신자 스레드가 다를 경우 자동으로 `Qt::QueuedConnection`으로 전환해 메인 스레드에서 슬롯을 안전하게 실행해 줍니다.

## 4. `QSqlDatabase`와 SQLite로 로컬 데이터 저장하기

SQLite는 별도 서버 설치 없이 단일 파일로 동작하는 가볍고 강력한 임베디드 데이터베이스로, Qt 6에 `QSQLITE` 드라이버가 기본 포함되어 있습니다. 앱의 기록, 오프라인 캐시, 검색 히스토리, 로그 저장에 매우 유용합니다.

### 안전한 SQLite 래퍼: `LocalDatabase`

SQL 쿼리를 작성할 때는 문자열을 직접 이어 붙이지 말고, 반드시 `prepare()` + `bindValue()` **파라미터 바인딩**을 사용해야 SQL 인젝션 취약점과 특수문자 파싱 오류를 막을 수 있습니다.

```cpp
// LocalDatabase.hpp
#pragma once

#include <QObject>
#include <QSqlDatabase>
#include <QString>
#include <QStringList>
#include <QtQmlIntegration>

class LocalDatabase : public QObject
{
    Q_OBJECT
    QML_ELEMENT

    Q_PROPERTY(QStringList notes READ notes NOTIFY notesChanged FINAL)
    Q_PROPERTY(QString lastError READ lastError NOTIFY lastErrorChanged FINAL)

public:
    explicit LocalDatabase(QObject *parent = nullptr);
    ~LocalDatabase() override;

    QStringList notes() const { return m_notes; }
    QString lastError() const { return m_lastError; }

    Q_INVOKABLE bool init();
    Q_INVOKABLE bool addNote(const QString &title, const QString &content);
    Q_INVOKABLE void reloadNotes();
    Q_INVOKABLE bool clearNotes();

signals:
    void notesChanged();
    void lastErrorChanged();

private:
    void setLastError(const QString &err);

    QString m_connectionName;
    QStringList m_notes;
    QString m_lastError;
};
```

```cpp
// LocalDatabase.cpp
#include "LocalDatabase.hpp"

#include <QDir>
#include <QSqlError>
#include <QSqlQuery>
#include <QStandardPaths>
#include <QUuid>

LocalDatabase::LocalDatabase(QObject *parent)
    : QObject(parent)
    , m_connectionName(QStringLiteral("app_db_") + QUuid::createUuid().toString(QUuid::Id128))
{
}

LocalDatabase::~LocalDatabase()
{
    if (QSqlDatabase::contains(m_connectionName)) {
        {
            QSqlDatabase db = QSqlDatabase::database(m_connectionName);
            if (db.isOpen())
                db.close();
        }
        // db 지역 변수가 스코프를 벗어난 뒤 removeDatabase() 호출!
        QSqlDatabase::removeDatabase(m_connectionName);
    }
}

bool LocalDatabase::init()
{
    const QString dataDir = QStandardPaths::writableLocation(QStandardPaths::AppDataLocation);
    if (!QDir().mkpath(dataDir)) {
        setLastError(QStringLiteral("데이터 디렉터리를 생성할 수 없습니다: %1").arg(dataDir));
        return false;
    }

    QSqlDatabase db = QSqlDatabase::addDatabase(QStringLiteral("QSQLITE"), m_connectionName);
    db.setDatabaseName(dataDir + QStringLiteral("/notes.sqlite"));

    if (!db.open()) {
        setLastError(QStringLiteral("DB 열기 실패: %1").arg(db.lastError().text()));
        return false;
    }

    QSqlQuery query(db);
    const QString sql = QStringLiteral(
        "CREATE TABLE IF NOT EXISTS notes ("
        "  id INTEGER PRIMARY KEY AUTOINCREMENT,"
        "  title TEXT NOT NULL,"
        "  content TEXT NOT NULL,"
        "  created_at DATETIME DEFAULT CURRENT_TIMESTAMP"
        ")");

    if (!query.exec(sql)) {
        setLastError(QStringLiteral("테이블 생성 실패: %1").arg(query.lastError().text()));
        return false;
    }

    reloadNotes();
    return true;
}

bool LocalDatabase::addNote(const QString &title, const QString &content)
{
    QSqlDatabase db = QSqlDatabase::database(m_connectionName);
    if (!db.isOpen())
        return false;

    QSqlQuery query(db);
    query.prepare(QStringLiteral("INSERT INTO notes (title, content) VALUES (:title, :content)"));
    query.bindValue(QStringLiteral(":title"), title.trimmed());
    query.bindValue(QStringLiteral(":content"), content.trimmed());

    if (!query.exec()) {
        setLastError(QStringLiteral("메모 저장 실패: %1").arg(query.lastError().text()));
        return false;
    }

    reloadNotes();
    return true;
}

void LocalDatabase::reloadNotes()
{
    QSqlDatabase db = QSqlDatabase::database(m_connectionName);
    if (!db.isOpen())
        return;

    QStringList loaded;
    QSqlQuery query(db);
    if (!query.exec(QStringLiteral("SELECT id, title, created_at FROM notes ORDER BY id DESC LIMIT 50"))) {
        setLastError(QStringLiteral("조회 실패: %1").arg(query.lastError().text()));
        return;
    }

    while (query.next()) {
        loaded.append(QStringLiteral("#%1 %2 (%3)")
                          .arg(query.value(0).toInt())
                          .arg(query.value(1).toString())
                          .arg(query.value(2).toString()));
    }

    m_notes = loaded;
    emit notesChanged();
}

bool LocalDatabase::clearNotes()
{
    QSqlDatabase db = QSqlDatabase::database(m_connectionName);
    if (!db.isOpen())
        return false;

    QSqlQuery query(db);
    if (!query.exec(QStringLiteral("DELETE FROM notes"))) {
        setLastError(QStringLiteral("삭제 실패: %1").arg(query.lastError().text()));
        return false;
    }

    reloadNotes();
    return true;
}

void LocalDatabase::setLastError(const QString &err)
{
    if (m_lastError == err)
        return;
    m_lastError = err;
    emit lastErrorChanged();
}
```

> **주의**: `QSqlDatabase` 연결은 **생성한 스레드에서만 사용해야 합니다.** 만약 SQLite 쿼리를 백그라운드 스레드에서 실행하고 싶다면, 해당 스레드 내부에서 고유한 `connectionName`으로 별도의 `QSqlDatabase` 연결을 열어 사용해야 합니다. 또한 소멸자에서 `QSqlDatabase::removeDatabase()`를 호출하기 전에 반드시 `QSqlDatabase` 지역 변수가 먼저 스코프를 벗어나도록 `{ ... }` 블록으로 감싸야 경고 메시지가 발생하지 않습니다.

## 5. QML에서 비동기 작업 통합하기

세 백엔드 클래스(`ApiClient`, `HeavyWorker`, `LocalDatabase`)를 하나의 QML 화면에 연결해 보면, 네트워크 요청 중에도·소수 계산 중에도 상단의 회전 인디케이터와 버튼이 전혀 멈추지 않고 매끄럽게 동작하는 것을 확인할 수 있습니다.

```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
import AsyncDemo

ApplicationWindow {
    width: 680
    height: 560
    visible: true
    title: "비동기 작업 · 네트워크 · SQLite 데모"

    ApiClient {
        id: api
        onPostLoaded: (title, body) => {
            localDb.addNote(title, body)
        }
    }

    HeavyWorker {
        id: worker
    }

    LocalDatabase {
        id: localDb
        Component.onCompleted: init()
    }

    ColumnLayout {
        anchors.fill: parent
        anchors.margins: 20
        spacing: 16

        // 1. 네트워크 요청 카드
        GroupBox {
            Layout.fillWidth: true
            title: "REST API 비동기 조회 (결과를 SQLite에 자동 저장)"

            ColumnLayout {
                anchors.fill: parent
                spacing: 8

                RowLayout {
                    SpinBox { id: postIdBox; from: 1; to: 100; value: 1 }
                    Button {
                        text: api.loading ? "불러오는 중..." : "게시글 조회"
                        enabled: !api.loading
                        onClicked: api.fetchPost(postIdBox.value)
                    }
                    BusyIndicator {
                        running: api.loading
                        implicitWidth: 28
                        implicitHeight: 28
                    }
                }

                Label {
                    Layout.fillWidth: true
                    text: api.errorText !== "" ? api.errorText : api.responseText
                    color: api.errorText !== "" ? "#DC2626" : "#1E293B"
                    wrapMode: Text.Wrap
                }
            }
        }

        // 2. CPU 집약 작업 카드
        GroupBox {
            Layout.fillWidth: true
            title: "백그라운드 연산 (QtConcurrent::run)"

            RowLayout {
                anchors.fill: parent
                spacing: 12

                Button {
                    text: worker.busy ? "계산 중..." : "소수 개수 계산 (1~500,000)"
                    enabled: !worker.busy
                    onClicked: worker.countPrimesUpTo(500000)
                }
                BusyIndicator {
                    running: worker.busy
                    implicitWidth: 28
                    implicitHeight: 28
                }
                Label {
                    text: worker.elapsedMs > 0
                        ? "결과: " + worker.primeCount + "개 (" + worker.elapsedMs + " ms)"
                        : "대기 중"
                    Layout.fillWidth: true
                }
            }
        }

        // 3. SQLite 저장 기록
        GroupBox {
            Layout.fillWidth: true
            Layout.fillHeight: true
            title: "SQLite 로컬 저장 기록"

            ColumnLayout {
                anchors.fill: parent
                spacing: 8

                ListView {
                    Layout.fillWidth: true
                    Layout.fillHeight: true
                    clip: true
                    model: localDb.notes
                    delegate: Label {
                        required property string modelData
                        width: ListView.view.width
                        text: modelData
                        elide: Text.ElideRight
                        padding: 4
                    }
                }

                RowLayout {
                    Layout.fillWidth: true
                    Label {
                        text: localDb.lastError
                        color: "#DC2626"
                        Layout.fillWidth: true
                    }
                    Button {
                        text: "전체 삭제"
                        onClicked: localDb.clearNotes()
                    }
                }
            }
        }
    }
}
```

## 6. 실무 팁: 대량 쓰기에는 트랜잭션 사용하기

SQLite에 수백~수천 건의 레코드를 한 번에 삽입할 때 `exec()`를 건건이 호출하면 매번 디스크 동기화(fsync)가 일어나 매우 느려집니다. 이럴 때는 `db.transaction()`과 `db.commit()`으로 묶어 처리하면 수십 배 이상 빨라집니다.

```cpp
if (db.transaction()) {
    QSqlQuery query(db);
    query.prepare(QStringLiteral("INSERT INTO notes (title, content) VALUES (?, ?)"));
    for (const auto &item : items) {
        query.addBindValue(item.title);
        query.addBindValue(item.content);
        query.exec();
    }
    if (!db.commit()) {
        db.rollback();
    }
}
```

---

## 요약

- GUI 스레드를 블로킹하지 않아야 애니메이션과 사용자 입력이 끊김 없이 유지됩니다.
- 네트워크 통신에는 `QNetworkAccessManager`의 비동기 시그널(`finished`)과 `reply->deleteLater()`, `setTransferTimeout()`을 함께 사용합니다.
- 단발성 CPU 연산은 `QtConcurrent::run` + `QFutureWatcher`, 장시간 상태 유지 작업은 `QThread` + `moveToThread()` 워커 객체 패턴으로 오프로딩합니다.
- 백그라운드 스레드에서는 UI에 직접 접근하지 말고 반드시 시그널을 방출해 메인 스레드에서 갱신합니다.
- `QSqlDatabase`(SQLite)는 `QStandardPaths::AppDataLocation` 경로에 저장하고, `prepare()` + `bindValue()` 파라미터 바인딩과 스레드별 고유 연결 이름을 사용해 안전하게 관리합니다.

## 연습문제

1. `ApiClient`에 진행 중인 요청을 취소할 수 있는 `Q_INVOKABLE void cancel()` 메서드를 추가하고, `QPointer<QNetworkReply>`로 현재 요청을 추적해 안전하게 `abort()`하도록 개선해 보세요.
2. `HeavyWorker`에 `std::atomic_bool` 취소 플래그를 추가해 계산 도중 사용자가 취소 버튼을 누르면 루프를 조기 종료하도록 구현해 보세요.
3. `LocalDatabase`의 `notes` 프로퍼티를 단순 `QStringList` 대신 14장에서 배운 `QAbstractListModel`로 교체해 메모 제목·본문·생성 시각을 각각 역할(Role)로 노출해 보세요.
4. `LocalDatabase`에 `Q_INVOKABLE bool addNotesBatch(const QStringList &titles)`를 추가하고, `db.transaction()` / `db.commit()`을 적용해 1,000건 삽입 속도를 트랜잭션 미적용 시와 비교해 보세요.
5. `ApiClient`에서 `postLoaded` 시그널이 발생할 때 SQLite에 중복 저장되는 것을 막기 위해 `notes` 테이블에 `post_id INTEGER UNIQUE` 컬럼을 추가하고 `INSERT OR IGNORE` 쿼리를 작성해 보세요.

---

📖 [◀ 이전: 14장. C++ 모델: QAbstractListModel](ch14-Cpp모델QAbstractListModel.md) | [목차](00-목차.md) | [다음: 16장. 국제화(i18n), 설정 저장과 차트 ▶](ch16-국제화설정저장과차트.md)
