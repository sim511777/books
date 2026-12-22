# 16장. 비동기 네트워킹과 Room 로컬 저장

📖 [◀ 이전: 15장. ViewModel과 StateFlow 아키텍처](ch15-ViewModel과StateFlow.md) | [목차](00-목차.md) | [다음: 17장. Compose UI 테스트와 성능 최적화 ▶](ch17-테스트와성능최적화.md)

---

앞 장에서 `ViewModel`과 `StateFlow`를 활용해 화면 상태를 안전하게 관리하고, 단방향 데이터 흐름(UDF)을 구축하는 방법을 살펴보았습니다. 하지만 지금까지 다룬 데이터는 모두 앱 메모리 안에 임시로 들어 있었습니다. 앱을 종료하면 변경 사항이 사라지고, 서버에서 최신 정보를 받아올 수도 없습니다.

실제 Android 앱은 원격 서버와 통신하는 **비동기 네트워킹(Retrofit)**과 기기 내부에 데이터를 영구 보관하는 **로컬 데이터베이스(Room)**를 함께 사용합니다. 이 장에서는 두 기술을 Kotlin 코루틴 및 `Flow`와 연결하고, **저장소(Repository) 계층**으로 깔끔하게 추상화하여 Compose UI에 표시하는 전체 흐름을 학습합니다.

## 16.1 데이터 계층 아키텍처와 단일 진실 공급원

Compose UI 함수(`@Composable`) 안에서 네트워크 요청이나 데이터베이스 쿼리를 직접 실행하는 것은 좋지 않습니다. 화면이 재구성될 때마다 불필요한 요청이 반복될 수 있고, 테스트와 유지보수가 어려워지기 때문입니다.

권장하는 계층 구조는 다음과 같습니다.

1. **원격 데이터 소스(Remote Data Source)**: Retrofit을 이용해 REST API 서버와 통신합니다.
2. **로컬 데이터 소스(Local Data Source)**: Room을 이용해 SQLite 데이터베이스에 데이터를 저장하고 조회합니다.
3. **저장소(Repository)**: 원격과 로컬 데이터 소스를 조율해 `ViewModel`에 일관된 인터페이스를 제공합니다.
4. **ViewModel**: 저장소의 `Flow`나 `suspend` 함수를 호출해 화면 상태(`UiState`)로 가공하고 `StateFlow`로 노출합니다.
5. **Compose UI**: `collectAsStateWithLifecycle()`로 상태를 구독해 화면을 그립니다.

이 구조에서 **단일 진실 공급원(Single Source of Truth, SSOT)** 원칙을 적용하면 앱이 오프라인 상태에서도 매끄럽게 동작합니다. UI는 항상 Room 데이터베이스가 방출하는 `Flow`만 관찰하고, 네트워크 동기화가 성공하면 그 결과를 Room에 저장합니다. Room은 테이블이 바뀔 때마다 자동으로 새 목록을 방출하므로 UI가 별도로 상태를 수동 갱신할 필요가 없습니다.

## 16.2 의존성과 권한 설정

Gradle Version Catalog(`libs.versions.toml`)를 사용하는 프로젝트 기준으로, 모듈의 `build.gradle.kts`에 Retrofit, Kotlinx Serialization, Coil, Room 의존성을 추가합니다. Room과 Serialization은 컴파일 타임에 코드를 생성하므로 KSP 플러그인이 필요합니다.

```kotlin
// app/build.gradle.kts (핵심 의존성 예시)
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.kotlin.compose)
    alias(libs.plugins.kotlin.serialization)
    alias(libs.plugins.ksp)
}

dependencies {
    // Retrofit + Kotlinx Serialization 변환기
    implementation("com.squareup.retrofit2:retrofit:2.11.0")
    implementation("com.squareup.retrofit2:converter-kotlinx-serialization:2.11.0")
    implementation("com.squareup.okhttp3:okhttp:4.12.0")
    implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:1.7.3")

    // Coil (Compose용 비동기 이미지 로더)
    implementation("io.coil-kt:coil-compose:2.7.0")

    // Room + 코루틴/Flow 지원
    val roomVersion = "2.6.1"
    implementation("androidx.room:room-runtime:$roomVersion")
    implementation("androidx.room:room-ktx:$roomVersion")
    ksp("androidx.room:room-compiler:$roomVersion")

    // collectAsStateWithLifecycle()
    implementation("androidx.lifecycle:lifecycle-runtime-compose:2.8.7")
}
```

네트워크 요청을 보내려면 `AndroidManifest.xml`에 `INTERNET` 권한을 반드시 선언해야 합니다.

```xml
<!-- app/src/main/AndroidManifest.xml -->
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.INTERNET" />

    <application ...>
        ...
    </application>
</manifest>
```

> **참고**: `INTERNET`은 일반 권한(normal permission)이므로 런타임 권한 요청 다이얼로그 없이 매니페스트 선언만으로 사용할 수 있습니다. 다만 이 선언을 빠뜨리면 실행 시 `SecurityException`이 발생합니다.

## 16.3 Retrofit으로 비동기 네트워킹 구현하기

### 16.3.1 네트워크 응답 모델(DTO) 정의

서버에서 내려오는 JSON 응답을 Kotlin 객체로 역직렬화하려면 `@Serializable` 데이터 클래스를 정의합니다. 필드 이름이 JSON 키와 다를 때는 `@SerialName` 어노테이션을 사용합니다.

```kotlin
import kotlinx.serialization.SerialName
import kotlinx.serialization.Serializable

@Serializable
data class ArticleDto(
    val id: Int,
    val title: String,
    val summary: String,
    @SerialName("thumbnail_url")
    val thumbnailUrl: String,
    @SerialName("author_name")
    val authorName: String,
    @SerialName("published_at")
    val publishedAt: String
)
```

### 16.3.2 API 인터페이스와 Retrofit 클라이언트

Retrofit 인터페이스 메서드를 `suspend` 함수로 선언하면 코루틴 안에서 자연스럽게 비동기 호출을 수행할 수 있습니다. Retrofit은 내부적으로 백그라운드 스레드에서 요청을 처리하므로 메인 스레드를 차단하지 않습니다.

```kotlin
import retrofit2.http.GET
import retrofit2.http.Path
import retrofit2.http.Query

interface ArticleApi {
    @GET("articles")
    suspend fun getArticles(
        @Query("category") category: String? = null
    ): List<ArticleDto>

    @GET("articles/{id}")
    suspend fun getArticleDetail(
        @Path("id") id: Int
    ): ArticleDto
}
```

JSON 파서 설정 시 `ignoreUnknownKeys = true`를 켜 두면 서버가 새 필드를 추가하더라도 기존 앱이 크래시하지 않고 안전하게 동작합니다.

```kotlin
import kotlinx.serialization.json.Json
import okhttp3.MediaType.Companion.toMediaType
import retrofit2.Retrofit
import retrofit2.converter.kotlinx.serialization.asConverterFactory

object NetworkModule {
    private const val BASE_URL = "https://api.example.com/v1/"

    private val json = Json {
        ignoreUnknownKeys = true
        coerceInputValues = true
    }

    val articleApi: ArticleApi by lazy {
        Retrofit.Builder()
            .baseUrl(BASE_URL)
            .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
            .build()
            .create(ArticleApi::class.java)
    }
}
```

### 16.3.3 네트워크 오류와 CancellationException 처리

코루틴에서 예외를 잡을 때 `catch (e: Exception)`을 사용하면 코루틴 취소를 알리는 `CancellationException`까지 삼켜 버릴 수 있습니다. 이렇게 되면 화면이 닫혀도 취소 신호가 상위로 전파되지 않아 리소스가 낭비됩니다.

안전한 비동기 호출 유틸리티나 `try`/`catch` 블록에서는 항상 `CancellationException`을 다시 던져야 합니다.

```kotlin
import kotlinx.coroutines.CancellationException

suspend fun <T> safeApiCall(block: suspend () -> T): Result<T> {
    return try {
        Result.success(block())
    } catch (e: CancellationException) {
        throw e
    } catch (e: Exception) {
        Result.failure(e)
    }
}
```

## 16.4 Coil로 원격 이미지 표시하기

네트워크에서 받아온 이미지 URL을 Compose에서 표시할 때는 **Coil**의 `AsyncImage`가 가장 간편합니다. 메모리/디스크 캐싱, 크기 최적화, 생명주기 연동이 기본으로 제공됩니다.

```kotlin
import androidx.compose.foundation.layout.aspectRatio
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.res.painterResource
import androidx.compose.ui.unit.dp
import coil.compose.AsyncImage
import coil.request.ImageRequest

@Composable
fun ArticleThumbnail(
    imageUrl: String,
    contentDescription: String,
    modifier: Modifier = Modifier
) {
    AsyncImage(
        model = ImageRequest.Builder(LocalContext.current)
            .data(imageUrl)
            .crossfade(true)
            .build(),
        contentDescription = contentDescription,
        placeholder = painterResource(id = R.drawable.ic_image_placeholder),
        error = painterResource(id = R.drawable.ic_image_error),
        contentScale = ContentScale.Crop,
        modifier = modifier
            .fillMaxWidth()
            .aspectRatio(16f / 9f)
            .clip(RoundedCornerShape(12.dp))
    )
}
```

`aspectRatio(16f / 9f)`처럼 영역의 크기를 미리 확정해 두면 이미지가 로드된 뒤 레이아웃이 갑자기 밀리는 현상(레이아웃 시프트)을 방지할 수 있습니다.

## 16.5 Room으로 로컬 데이터베이스 구축하기

Room은 SQLite 위에 컴파일 타임 SQL 검증과 Kotlin 코루틴/`Flow` 지원을 얹은 Jetpack 라이브러리입니다. 핵심 구성 요소는 **Entity**, **DAO**, **Database** 세 가지입니다.

| 구성 요소 | 어노테이션 | 역할 |
| --- | --- | --- |
| Entity | `@Entity` | 데이터베이스 테이블과 1:1로 매핑되는 데이터 클래스 |
| DAO | `@Dao` | 조회·삽입·수정·삭제 쿼리를 정의하는 인터페이스 |
| Database | `@Database` | 테이블 목록과 버전을 관리하고 DAO 인스턴스를 제공하는 추상 클래스 |

### 16.5.1 Entity와 매핑 함수

네트워크 DTO와 Room Entity를 분리해 두면 서버 응답 스키마 변경이 로컬 DB나 UI 코드까지 번지는 것을 막을 수 있습니다.

```kotlin
import androidx.room.Entity
import androidx.room.PrimaryKey

@Entity(tableName = "articles")
data class ArticleEntity(
    @PrimaryKey val id: Int,
    val title: String,
    val summary: String,
    val thumbnailUrl: String,
    val authorName: String,
    val publishedAt: String,
    val isBookmarked: Boolean = false
)

fun ArticleDto.toEntity(keepBookmarked: Boolean = false): ArticleEntity {
    return ArticleEntity(
        id = id,
        title = title,
        summary = summary,
        thumbnailUrl = thumbnailUrl,
        authorName = authorName,
        publishedAt = publishedAt,
        isBookmarked = keepBookmarked
    )
}
```

### 16.5.2 DAO 인터페이스

조회 함수의 반환 타입을 `Flow<List<ArticleEntity>>`로 지정하면 `articles` 테이블에 변경이 생길 때마다 Room이 자동으로 최신 목록을 방출합니다. 단발성 쓰기 작업은 `suspend` 함수로 선언합니다.

```kotlin
import androidx.room.Dao
import androidx.room.Query
import androidx.room.Upsert
import kotlinx.coroutines.flow.Flow

@Dao
interface ArticleDao {
    @Query("SELECT * FROM articles ORDER BY publishedAt DESC")
    fun observeArticles(): Flow<List<ArticleEntity>>

    @Query("SELECT * FROM articles WHERE isBookmarked = 1 ORDER BY publishedAt DESC")
    fun observeBookmarkedArticles(): Flow<List<ArticleEntity>>

    @Query("SELECT id FROM articles WHERE isBookmarked = 1")
    suspend fun getBookmarkedIds(): List<Int>

    @Upsert
    suspend fun upsertAll(articles: List<ArticleEntity>)

    @Query("UPDATE articles SET isBookmarked = :bookmarked WHERE id = :id")
    suspend fun updateBookmark(id: Int, bookmarked: Boolean)
}
```

`@Upsert`는 기본 키가 없으면 삽입하고, 이미 존재하면 수정해 주는 편리한 어노테이션입니다.

### 16.5.3 Database 클래스

`RoomDatabase` 인스턴스는 생성 비용이 높으므로 앱 전체에서 싱글톤으로 유지하는 것이 일반적입니다.

```kotlin
import android.content.Context
import androidx.room.Database
import androidx.room.Room
import androidx.room.RoomDatabase

@Database(
    entities = [ArticleEntity::class],
    version = 1,
    exportSchema = false
)
abstract class AppDatabase : RoomDatabase() {
    abstract fun articleDao(): ArticleDao

    companion object {
        @Volatile
        private var INSTANCE: AppDatabase? = null

        fun getInstance(context: Context): AppDatabase {
            return INSTANCE ?: synchronized(this) {
                INSTANCE ?: Room.databaseBuilder(
                    context.applicationContext,
                    AppDatabase::class.java,
                    "app_database.db"
                ).build().also { INSTANCE = it }
            }
        }
    }
}
```

> **참고**: 반드시 `context.applicationContext`를 전달해야 `Activity` 참조가 남아 발생하는 메모리 누수를 예방할 수 있습니다. 또한 배포된 앱에서 스키마를 변경할 때는 `version`을 올리고 `Migration`을 작성해야 기존 사용자의 데이터가 유지됩니다.

## 16.6 Repository로 원격·로컬 데이터 통합하기

이제 Retrofit API와 Room DAO를 하나의 `ArticleRepository`로 묶습니다. 새로고침(`refreshArticles`) 시 서버 데이터를 가져와 기존 북마크 여부를 보존한 채 Room에 저장합니다.

```kotlin
import kotlinx.coroutines.flow.Flow

class ArticleRepository(
    private val api: ArticleApi,
    private val dao: ArticleDao
) {
    val articles: Flow<List<ArticleEntity>> = dao.observeArticles()

    suspend fun refreshArticles(): Result<Unit> = safeApiCall {
        val remoteArticles = api.getArticles()
        val bookmarkedIds = dao.getBookmarkedIds().toSet()
        val entities = remoteArticles.map { dto ->
            dto.toEntity(keepBookmarked = dto.id in bookmarkedIds)
        }
        dao.upsertAll(entities)
    }

    suspend fun toggleBookmark(article: ArticleEntity) {
        dao.updateBookmark(id = article.id, bookmarked = !article.isBookmarked)
    }
}
```

이 설계의 장점은 명확합니다.

- 네트워크가 끊겨도 Room에 캐싱된 이전 기사가 즉시 화면에 표시됩니다.
- 북마크 토글 시 네트워크 응답을 기다릴 필요 없이 로컬 DB가 갱신되고, `Flow`를 구독하는 모든 화면이 자동으로 동기화됩니다.
- 테스트할 때 가짜 `ArticleApi`나 인메모리 Room DB를 주입하기 쉽습니다.

## 16.7 ViewModel과 Compose UI 연결

화면 상태를 `data class`로 정의하고, Room의 `Flow`와 새로고침/오류 상태를 결합해 단일 `StateFlow`로 노출합니다.

```kotlin
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.SharingStarted
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.combine
import kotlinx.coroutines.flow.stateIn
import kotlinx.coroutines.launch

data class ArticleListUiState(
    val articles: List<ArticleEntity> = emptyList(),
    val isRefreshing: Boolean = false,
    val errorMessage: String? = null
)

class ArticleListViewModel(
    private val repository: ArticleRepository
) : ViewModel() {

    private val isRefreshing = MutableStateFlow(false)
    private val errorMessage = MutableStateFlow<String?>(null)

    val uiState: StateFlow<ArticleListUiState> = combine(
        repository.articles,
        isRefreshing,
        errorMessage
    ) { articles, refreshing, error ->
        ArticleListUiState(
            articles = articles,
            isRefreshing = refreshing,
            errorMessage = error
        )
    }.stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5_000),
        initialValue = ArticleListUiState(isRefreshing = true)
    )

    init {
        refresh()
    }

    fun refresh() {
        viewModelScope.launch {
            isRefreshing.value = true
            errorMessage.value = null
            repository.refreshArticles()
                .onFailure { error ->
                    errorMessage.value = error.localizedMessage ?: "데이터를 불러오지 못했습니다."
                }
            isRefreshing.value = false
        }
    }

    fun onToggleBookmark(article: ArticleEntity) {
        viewModelScope.launch {
            repository.toggleBookmark(article)
        }
    }

    fun clearError() {
        errorMessage.value = null
    }
}
```

Compose 화면에서는 `collectAsStateWithLifecycle()`로 `uiState`를 구독해 앱이 백그라운드로 이동할 때 불필요한 수집을 자동으로 중단합니다.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.PaddingValues
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Bookmark
import androidx.compose.material.icons.outlined.BookmarkBorder
import androidx.compose.material3.Card
import androidx.compose.material3.CircularProgressIndicator
import androidx.compose.material3.Icon
import androidx.compose.material3.IconButton
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.SnackbarHost
import androidx.compose.material3.SnackbarHostState
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.getValue
import androidx.compose.runtime.remember
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.lifecycle.compose.collectAsStateWithLifecycle

@Composable
fun ArticleListRoute(viewModel: ArticleListViewModel) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    val snackbarHostState = remember { SnackbarHostState() }

    LaunchedEffect(uiState.errorMessage) {
        uiState.errorMessage?.let { message ->
            snackbarHostState.showSnackbar(message)
            viewModel.clearError()
        }
    }

    Scaffold(
        snackbarHost = { SnackbarHost(snackbarHostState) }
    ) { innerPadding ->
        ArticleListScreen(
            uiState = uiState,
            onToggleBookmark = viewModel::onToggleBookmark,
            modifier = Modifier.padding(innerPadding)
        )
    }
}

@Composable
fun ArticleListScreen(
    uiState: ArticleListUiState,
    onToggleBookmark: (ArticleEntity) -> Unit,
    modifier: Modifier = Modifier
) {
    Box(modifier = modifier.fillMaxSize()) {
        if (uiState.isRefreshing && uiState.articles.isEmpty()) {
            CircularProgressIndicator(modifier = Modifier.align(Alignment.Center))
        } else {
            LazyColumn(
                contentPadding = PaddingValues(16.dp),
                verticalArrangement = Arrangement.spacedBy(12.dp)
            ) {
                items(items = uiState.articles, key = { it.id }) { article ->
                    ArticleCard(
                        article = article,
                        onToggleBookmark = { onToggleBookmark(article) }
                    )
                }
            }
        }
    }
}

@Composable
private fun ArticleCard(
    article: ArticleEntity,
    onToggleBookmark: () -> Unit
) {
    Card(modifier = Modifier.fillMaxWidth()) {
        Column(modifier = Modifier.padding(16.dp)) {
            ArticleThumbnail(
                imageUrl = article.thumbnailUrl,
                contentDescription = article.title
            )
            Row(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(top = 12.dp),
                verticalAlignment = Alignment.CenterVertically
            ) {
                Column(modifier = Modifier.weight(1f)) {
                    Text(text = article.title, style = MaterialTheme.typography.titleMedium)
                    Text(
                        text = article.summary,
                        style = MaterialTheme.typography.bodyMedium,
                        color = MaterialTheme.colorScheme.onSurfaceVariant
                    )
                }
                IconButton(onClick = onToggleBookmark) {
                    Icon(
                        imageVector = if (article.isBookmarked) {
                            Icons.Filled.Bookmark
                        } else {
                            Icons.Outlined.BookmarkBorder
                        },
                        contentDescription = if (article.isBookmarked) "북마크 해제" else "북마크 추가"
                    )
                }
            }
        }
    }
}
```

> **참고**: `ArticleListRoute`와 `ArticleListScreen`을 분리하면 상태 없는(stateless) 화면 컴포넌트인 `ArticleListScreen`을 `@Preview`로 쉽게 확인하고 UI 테스트도 작성할 수 있습니다.

## 16.8 자주 하는 실수와 점검 목록

- **`@Composable` 내부에서 네트워크/DB 호출**: 리컴포지션마다 요청이 반복됩니다. 항상 `Repository`와 `ViewModel`로 내립니다.
- **`CancellationException` 삼킴**: `try`/`catch` 블록에서 취소 예외를 반드시 다시 던져 코루틴 협력적 취소를 지킵니다.
- **`Activity` Context 전달**: Room DB나 싱글톤 객체에는 반드시 `context.applicationContext`를 전달합니다.
- **DTO와 Entity 혼용**: 네트워크 스키마가 바뀔 때 로컬 테이블과 UI까지 수정해야 하므로 매핑 함수를 분리합니다.
- **`LazyColumn`의 `key` 누락**: `items(..., key = { it.id })`를 지정해야 북마크 토글이나 목록 갱신 시 불필요한 재구성을 줄일 수 있습니다.

## 요약

- 원격 API(Retrofit)와 로컬 DB(Room)는 `Repository` 계층으로 통합해 단일 진실 공급원(SSOT)을 유지합니다.
- Retrofit `suspend` 함수와 `Json { ignoreUnknownKeys = true }` 설정으로 안전하고 간결한 비동기 네트워킹을 구현합니다.
- 예외 처리 시에는 `CancellationException`을 반드시 다시 던져 코루틴 취소 흐름을 보호합니다.
- Room DAO에서 `Flow<List<Entity>>`를 반환하면 테이블 변경이 Compose UI에 자동으로 반영됩니다.
- `Coil`의 `AsyncImage`로 원격 이미지를 비동기로 로드할 때는 `aspectRatio`와 `placeholder`/`error`를 함께 지정합니다.
- `ViewModel`에서 `combine`과 `stateIn(SharingStarted.WhileSubscribed(5_000))`으로 단일 `StateFlow`를 노출하고, Compose에서는 `collectAsStateWithLifecycle()`로 구독합니다.

## 연습문제

1. `ArticleApi`에 키워드 검색을 위한 `@GET("articles/search")` `suspend` 함수를 추가하고, `Repository`에서 결과를 처리하는 코드를 작성해 보세요.
2. `ArticleDao`에 특정 기사를 삭제하는 `@Query` 또는 `@Delete` 함수를 추가하고, 모든 기사를 지우는 `clearAll()` 함수도 정의해 보세요.
3. 오프라인 상태에서 `refreshArticles()`가 실패하더라도 Room에 저장된 기존 기사 목록이 화면에 유지되는 이유를 데이터 흐름 중심으로 설명해 보세요.
4. `ArticleEntity`에 `readCount: Int` 컬럼을 추가할 때 기존 사용자의 데이터를 잃지 않으려면 `AppDatabase`에서 어떤 절차를 밟아야 하는지 정리해 보세요.
5. `ArticleListRoute`에 `pullToRefresh` 또는 새로고침 `IconButton`을 연결해 사용자가 직접 `viewModel.refresh()`를 호출할 수 있도록 확장해 보세요.

---

📖 [◀ 이전: 15장. ViewModel과 StateFlow 아키텍처](ch15-ViewModel과StateFlow.md) | [목차](00-목차.md) | [다음: 17장. Compose UI 테스트와 성능 최적화 ▶](ch17-테스트와성능최적화.md)
