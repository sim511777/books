# 13장. 설정 저장, SQLite와 안전 저장소

📖 [◀ 이전: 12장. 클립보드, 셸 연동과 프로토콜 핸들러](ch12-클립보드셸과프로토콜핸들러.md) | [목차](00-목차.md) | [다음: 14장. 성능 최적화와 UtilityProcess ▶](ch14-성능최적화와UtilityProcess.md)

---

데스크톱 애플리케이션은 창을 닫았다가 다시 열어도 사용자의 테마, 최근 열었던 파일 목록, 로컬 문서 데이터, 로그인 토큰을 그대로 유지해야 합니다. 웹 앱이라면 `localStorage`나 서버 데이터베이스에 맡기면 되지만, Electron 앱은 **오프라인 우선(offline-first)** 동작과 **네이티브 파일 시스템**, 그리고 **OS 보안 키체인**을 함께 고려해야 합니다.

이 장에서는 Electron v30+ 환경에서 앱 데이터를 어디에 저장해야 하는지부터 시작해, 파일 손상을 막는 **원자적 JSON 저장**, 대량 구조화 데이터를 위한 **SQLite(`better-sqlite3`)**, API 키와 토큰을 안전하게 암호화하는 **`safeStorage`**까지 실무 표준 패턴을 TypeScript로 구현합니다.

## 13.1 앱 데이터 저장 위치: `app.getPath('userData')`

개발 중에는 실수로 프로젝트 폴더(`__dirname`이나 `process.cwd()`)에 설정 파일을 저장해도 잘 동작하는 것처럼 보입니다. 그러나 앱을 패키징해 배포하면 설치 경로가 읽기 전용(`C:\Program Files`, `/Applications/*.app`, `app.asar`)이 되며, 업데이트할 때마다 기존 파일이 덮어씌워집니다. 따라서 사용자 데이터는 반드시 OS가 지정한 사용자별 디렉터리에 저장해야 합니다.

Electron은 `app.getPath(name)` API로 OS 관례에 맞는 표준 경로를 반환합니다.

| `app.getPath()` 이름 | Windows | macOS | Linux (XDG 기준) | 권장 용도 |
| :--- | :--- | :--- | :--- | :--- |
| `userData` | `%APPDATA%\<AppName>` | `~/Library/Application Support/<AppName>` | `~/.config/<AppName>` | 설정 JSON, SQLite DB, 암호화된 토큰 |
| `cache` / `sessionData` | `%LOCALAPPDATA%\<AppName>` | `~/Library/Caches/<AppName>` | `~/.cache/<AppName>` | 재생성 가능한 캐시, 임시 데이터 |
| `logs` | `%USERPROFILE%\AppData\Roaming\<AppName>\logs` | `~/Library/Logs/<AppName>` | `~/.config/<AppName>/logs` | 로그 파일 |
| `temp` | `%TEMP%` | `/var/folders/...` | `/tmp` | 단기 임시 파일 |
| `documents` | `%USERPROFILE%\Documents` | `~/Documents` | `~/Documents` | 사용자가 직접 열어보는 내보내기 파일 |

> **참고**: `app.getPath('userData')`가 반환하는 디렉터리는 앱 첫 실행 시 아직 생성되지 않았을 수 있습니다. 파일을 쓰기 전에 항상 `fs.mkdirSync(dir, { recursive: true })` 또는 비동기 `mkdir(dir, { recursive: true })`로 폴더 존재를 보장하세요.

또한 개발 환경과 프로덕션 환경의 데이터가 섞이지 않도록 `package.json`의 앱 이름을 구분하거나, 개발 모드에서 `userData` 경로를 분리할 수 있습니다.

```ts
// src/main/paths.ts
import { app } from 'electron'
import path from 'node:path'

export function configureAppPaths(): void {
  if (!app.isPackaged) {
    const devUserData = path.join(app.getPath('appData'), `${app.getName()}-dev`)
    app.setPath('userData', devUserData)
  }
}

export function getDataPath(...segments: string[]): string {
  return path.join(app.getPath('userData'), ...segments)
}
```

### 저장소 선택 기준

모든 데이터를 한곳에 몰아넣으면 성능과 보안이 모두 떨어집니다. 데이터 특성에 따라 적절한 저장소를 고르는 기준은 다음과 같습니다.

| 저장소 | 적합한 데이터 | 장점 | 주의점 |
| :--- | :--- | :--- | :--- |
| JSON 파일 / `electron-store` | 테마, 창 크기·위치, 최근 파일 목록 | 가볍고 사람이 읽기 쉬움, 의존성 최소 | 수 MB 이상·빈번한 부분 수정에 비효율적 |
| SQLite (`better-sqlite3`) | 노트, 검색 인덱스, 메시지, 히스토리 | ACID 트랜잭션, 인덱싱, 빠른 쿼리 | 네이티브 모듈 빌드(rebuild) 필요 |
| `safeStorage` + 파일/DB | OAuth 토큰, API 키, 비밀번호 해시 재료 | OS 키체인(DPAPI/Keychain/libsecret) 활용 | 동기 API, Linux 환경에서 백엔드 확인 필수 |
| `localStorage` / `IndexedDB` | UI 임시 상태, Renderer 전용 캐시 | Main 프로세스 IPC 없이 접근 가능 | origin·`userData` 초기화 시 함께 소실, Main에서 직접 읽기 어려움 |

## 13.2 원자적 JSON 저장소와 `electron-store`

단순한 설정 파일이라도 `fs.writeFileSync('settings.json', json)`을 직접 호출하면 위험합니다. 파일을 쓰는 도중 앱이 강제 종료되거나 전원이 꺼지면 내용이 절반만 기록된 깨진 JSON 파일이 남고, 다음 실행에서 `JSON.parse` 예외로 앱이 아예 시작되지 않을 수 있습니다.

### 원자적 쓰기(Atomic Write) 직접 구현하기

이 문제를 해결하는 표준 기법이 **원자적 쓰기(atomic write)**입니다.

1. 같은 디렉터리에 임시 파일(`settings.json.<pid>.tmp`)을 생성하고 전체 JSON을 기록합니다.
2. 가능하면 `fsync`로 디스크 플러시를 보장합니다.
3. `rename`으로 기존 파일을 한 번에 교체합니다. 같은 파일 시스템 내의 `rename`은 OS 수준에서 원자적으로 처리됩니다.

```ts
// src/main/stores/jsonStore.ts
import { app } from 'electron'
import { mkdir, readFile, rename, open, copyFile } from 'node:fs/promises'
import path from 'node:path'

export interface AppSettings {
  theme: 'system' | 'light' | 'dark'
  fontSize: number
  autoSave: boolean
  recentFiles: string[]
  windowBounds?: {
    x?: number
    y?: number
    width: number
    height: number
  }
}

export const DEFAULT_SETTINGS: AppSettings = {
  theme: 'system',
  fontSize: 15,
  autoSave: true,
  recentFiles: []
}

async function atomicWriteFile(filePath: string, content: string): Promise<void> {
  const dir = path.dirname(filePath)
  await mkdir(dir, { recursive: true })

  const tempPath = `${filePath}.${process.pid}.${Date.now()}.tmp`
  const handle = await open(tempPath, 'w', 0o600)
  try {
    await handle.writeFile(content, 'utf-8')
    await handle.sync()
  } finally {
    await handle.close()
  }
  await rename(tempPath, filePath)
}

export class SettingsStore {
  private readonly filePath: string
  private cache: AppSettings = { ...DEFAULT_SETTINGS }

  constructor(filename = 'settings.json') {
    this.filePath = path.join(app.getPath('userData'), filename)
  }

  async load(): Promise<AppSettings> {
    try {
      const raw = await readFile(this.filePath, 'utf-8')
      const parsed = JSON.parse(raw) as Partial<AppSettings>
      this.cache = this.mergeWithDefaults(parsed)
    } catch (err) {
      const error = err as NodeJS.ErrnoException
      if (error.code === 'ENOENT') {
        this.cache = { ...DEFAULT_SETTINGS }
        await this.save()
      } else {
        // 깨진 파일은 분석·복구용으로 백업한 뒤 기본값으로 복원합니다.
        const backupPath = `${this.filePath}.corrupted.${Date.now()}`
        await copyFile(this.filePath, backupPath).catch(() => undefined)
        this.cache = { ...DEFAULT_SETTINGS }
        await this.save()
      }
    }
    return this.getAll()
  }

  getAll(): AppSettings {
    return structuredClone(this.cache)
  }

  get<K extends keyof AppSettings>(key: K): AppSettings[K] {
    return structuredClone(this.cache[key])
  }

  async update(patch: Partial<AppSettings>): Promise<AppSettings> {
    this.cache = this.mergeWithDefaults({ ...this.cache, ...patch })
    await this.save()
    return this.getAll()
  }

  private async save(): Promise<void> {
    const serialized = JSON.stringify(this.cache, null, 2)
    await atomicWriteFile(this.filePath, serialized)
  }

  private mergeWithDefaults(input: Partial<AppSettings>): AppSettings {
    return {
      theme:
        input.theme === 'light' || input.theme === 'dark' || input.theme === 'system'
          ? input.theme
          : DEFAULT_SETTINGS.theme,
      fontSize:
        typeof input.fontSize === 'number' && input.fontSize >= 10 && input.fontSize <= 32
          ? input.fontSize
          : DEFAULT_SETTINGS.fontSize,
      autoSave:
        typeof input.autoSave === 'boolean' ? input.autoSave : DEFAULT_SETTINGS.autoSave,
      recentFiles: Array.isArray(input.recentFiles)
        ? input.recentFiles.filter((item): item is string => typeof item === 'string').slice(0, 10)
        : [],
      windowBounds: input.windowBounds
    }
  }
}
```

위 구현은 세 가지 실무 방어 장치를 갖추고 있습니다.

- `0o600` 권한으로 임시 파일을 만들어 다른 로컬 사용자의 읽기 권한을 최소화합니다.
- 손상된 JSON을 발견하면 곧바로 덮어쓰지 않고 `.corrupted.<timestamp>` 백업을 남깁니다.
- `structuredClone()`으로 내부 캐시 객체를 보호해 외부 코드가 의도치 않게 캐시를 변경하지 못하게 합니다.

### `electron-store` 활용과 ESM 주의사항

스키마 검증(JSON Schema), 버전 마이그레이션, 점 표기법(`store.get('ui.theme')`)을 바로 쓰고 싶다면 `electron-store`가 가장 널리 쓰이는 선택지입니다.

```bash
npm install electron-store
```

`electron-store` v9 이후는 **순수 ESM 패키지**입니다. `electron-vite` 기반의 TypeScript 프로젝트에서 Main 프로세스가 CJS로 번들링된다면 `vite.config`의 `externalizeDepsPlugin` 설정 때문에 `require()` 오류가 발생할 수 있습니다. 이때는 `electron-store`를 번들 대상에 포함(`exclude: ['electron-store']`)하거나 Main 프로세스를 ESM으로 출력하도록 구성하세요.

```ts
// src/main/stores/electronStore.ts
import Store from 'electron-store'

interface StoreSchema {
  theme: 'system' | 'light' | 'dark'
  fontSize: number
  lastOpenedNoteId: string | null
}

export const appStore = new Store<StoreSchema>({
  name: 'preferences',
  defaults: {
    theme: 'system',
    fontSize: 15,
    lastOpenedNoteId: null
  },
  schema: {
    theme: { type: 'string', enum: ['system', 'light', 'dark'] },
    fontSize: { type: 'number', minimum: 10, maximum: 32 },
    lastOpenedNoteId: { type: ['string', 'null'] }
  },
  migrations: {
    '1.1.0': (store) => {
      if (typeof store.get('fontSize') !== 'number') {
        store.set('fontSize', 15)
      }
    }
  }
})
```

> **참고**: `electron-store`의 `encryptionKey` 옵션은 설정 파일을 실수로 열어보지 못하게 난독화하는 수준이며, 소스 코드에 키가 하드코딩되어 있다면 진정한 보안 암호화가 아닙니다. 민감한 자격 증명은 13.4절의 `safeStorage`를 사용해야 합니다.

## 13.3 SQLite 연동: `better-sqlite3`

노트 목록, 전문 검색(FTS5), 태그 관계, 동기화 큐처럼 구조화된 데이터가 많아지면 JSON 파일로는 금방 한계에 부딪힙니다. Electron 환경에서 가장 검증된 SQLite 라이브러리는 동기식·고성능 바인딩을 제공하는 **`better-sqlite3`**입니다.

### 설치와 네이티브 모듈 리빌드

`better-sqlite3`는 C++ 네이티브 애드온이므로 일반 Node.js ABI가 아니라 **설치된 Electron 버전의 ABI**에 맞춰 빌드해야 합니다.

```bash
npm install better-sqlite3
npm install -D @types/better-sqlite3 @electron/rebuild
```

`package.json` 스크립트에 리빌드 명령을 등록합니다.

```json
{
  "scripts": {
    "rebuild": "electron-rebuild -f -w better-sqlite3",
    "postinstall": "electron-builder install-app-deps"
  }
}
```

버전 불일치로 `NODE_MODULE_VERSION` 오류가 발생하면 `npm run rebuild`를 실행해 Electron 헤더에 맞춰 다시 컴파일합니다. 패키징 단계에서는 `electron-builder`가 `postinstall` 또는 빌드 시 자동으로 리빌드를 수행합니다.

### WAL 모드, 마이그레이션, 트랜잭션

프로덕션 수준의 SQLite 모듈은 다음 네 가지 원칙을 기본으로 적용해야 합니다.

1. **WAL(Write-Ahead Logging) 모드 활성화**: `PRAGMA journal_mode = WAL;`을 설정하면 읽기/쓰기 동시성이 좋아지고 디스크 I/O 안정성이 높아집니다.
2. **외래 키 제약 활성화**: SQLite는 기본값이 OFF이므로 `PRAGMA foreign_keys = ON;`을 명시합니다.
3. **스키마 버전 관리**: `PRAGMA user_version`에 정수 버전을 저장하고 순차 마이그레이션을 적용합니다.
4. **준비된 문장(Prepared Statement)과 트랜잭션**: SQL 인젝션을 원천 차단하고 대량 삽입 성능을 크게 끌어올립니다.

```ts
// src/main/db/notesDb.ts
import { app } from 'electron'
import Database from 'better-sqlite3'
import { mkdirSync } from 'node:fs'
import path from 'node:path'

export interface NoteRecord {
  id: number
  title: string
  content: string
  tags: string[]
  updatedAt: string
}

interface NoteRow {
  id: number
  title: string
  content: string
  tags_json: string
  updated_at: string
}

export class NotesDatabase {
  private db: Database.Database

  constructor(filename = 'notes.db') {
    const userDataDir = app.getPath('userData')
    mkdirSync(userDataDir, { recursive: true })
    const dbPath = path.join(userDataDir, filename)

    this.db = new Database(dbPath)
    this.db.pragma('journal_mode = WAL')
    this.db.pragma('foreign_keys = ON')
    this.db.pragma('busy_timeout = 5000')
    this.migrate()
  }

  private migrate(): void {
    const currentVersion = this.db.pragma('user_version', { simple: true }) as number

    const migrations: Array<{ version: number; sql: string }> = [
      {
        version: 1,
        sql: `
          CREATE TABLE IF NOT EXISTS notes (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            title TEXT NOT NULL,
            content TEXT NOT NULL DEFAULT '',
            tags_json TEXT NOT NULL DEFAULT '[]',
            updated_at TEXT NOT NULL DEFAULT (datetime('now'))
          );
          CREATE INDEX IF NOT EXISTS idx_notes_updated_at ON notes(updated_at DESC);
        `
      },
      {
        version: 2,
        sql: `
          ALTER TABLE notes ADD COLUMN pinned INTEGER NOT NULL DEFAULT 0;
        `
      }
    ]

    const runMigration = this.db.transaction((sql: string, version: number) => {
      this.db.exec(sql)
      this.db.pragma(`user_version = ${version}`)
    })

    for (const migration of migrations) {
      if (currentVersion < migration.version) {
        runMigration(migration.sql, migration.version)
      }
    }
  }

  listNotes(limit = 100): NoteRecord[] {
    const stmt = this.db.prepare<number, NoteRow>(`
      SELECT id, title, content, tags_json, updated_at
      FROM notes
      ORDER BY updated_at DESC
      LIMIT ?
    `)
    return stmt.all(limit).map(this.toRecord)
  }

  createNote(title: string, content: string, tags: string[] = []): NoteRecord {
    const insert = this.db.prepare(`
      INSERT INTO notes (title, content, tags_json, updated_at)
      VALUES (?, ?, ?, datetime('now'))
    `)
    const info = insert.run(title, content, JSON.stringify(tags))
    const created = this.getNoteById(Number(info.lastInsertRowid))
    if (!created) {
      throw new Error('생성된 노트를 조회할 수 없습니다.')
    }
    return created
  }

  bulkImport(items: Array<{ title: string; content: string; tags?: string[] }>): number {
    const insert = this.db.prepare(`
      INSERT INTO notes (title, content, tags_json, updated_at)
      VALUES (?, ?, ?, datetime('now'))
    `)
    const transaction = this.db.transaction((rows: typeof items) => {
      for (const row of rows) {
        insert.run(row.title, row.content, JSON.stringify(row.tags ?? []))
      }
      return rows.length
    })
    return transaction(items)
  }

  getNoteById(id: number): NoteRecord | null {
    const row = this.db
      .prepare<number, NoteRow>(
        'SELECT id, title, content, tags_json, updated_at FROM notes WHERE id = ?'
      )
      .get(id)
    return row ? this.toRecord(row) : null
  }

  close(): void {
    this.db.close()
  }

  private toRecord(row: NoteRow): NoteRecord {
    return {
      id: row.id,
      title: row.title,
      content: row.content,
      tags: JSON.parse(row.tags_json) as string[],
      updatedAt: row.updated_at
    }
  }
}
```

앱이 종료될 때(`app.on('before-quit', ...)`) 반드시 `notesDb.close()`를 호출해야 WAL 파일이 정상적으로 체크포인트되어 데이터가 안전하게 반영됩니다.

### IPC로 안전하게 노출하기

Renderer 프로세스는 SQLite에 직접 접근해서는 안 됩니다. Main 프로세스에서 `ipcMain.handle`로 필요한 작업만 화이트리스트 형태로 열어주고, 입력값을 검증합니다.

```ts
// src/main/ipc/storageIpc.ts
import { ipcMain } from 'electron'
import type { NotesDatabase } from '../db/notesDb'

export function registerStorageIpc(db: NotesDatabase): void {
  ipcMain.handle('notes:list', (_event, limit?: unknown) => {
    const safeLimit =
      typeof limit === 'number' && Number.isInteger(limit) && limit > 0 && limit <= 500
        ? limit
        : 100
    return db.listNotes(safeLimit)
  })

  ipcMain.handle(
    'notes:create',
    (_event, payload: { title: string; content: string; tags?: string[] }) => {
      if (typeof payload?.title !== 'string' || payload.title.trim().length === 0) {
        throw new Error('노트 제목은 비어 있을 수 없습니다.')
      }
      const tags = Array.isArray(payload.tags)
        ? payload.tags.filter((t): t is string => typeof t === 'string')
        : []
      return db.createNote(payload.title.trim(), String(payload.content ?? ''), tags)
    }
  )
}
```

> **참고**: `better-sqlite3`는 동기 API라서 수만 건의 복잡한 조인이나 대량 FTS 인덱싱을 Main 프로세스에서 직접 실행하면 UI IPC 응답이 잠시 멈출 수 있습니다. 무거운 DB 작업은 14장에서 다룰 `UtilityProcess`로 분리하는 것이 좋습니다.

## 13.4 민감 정보 암호화: `safeStorage`

OAuth 리프레시 토큰, API 키, 개인 동기화 암호처럼 유출되면 심각한 피해가 발생하는 값은 평문 JSON이나 SQLite에 저장하면 안 됩니다. Electron 내장 모듈인 **`safeStorage`**는 각 운영체제의 기본 보안 저장소(Windows DPAPI, macOS Keychain, Linux `libsecret`/KWallet)를 활용해 문자열을 암호화하고 복호화합니다.

### 플랫폼별 동작 차이

| OS | 내부 암호화 백엔드 | 특징 |
| :--- | :--- | :--- |
| Windows | DPAPI (Data Protection API) | 현재 Windows 사용자 계정에 묶여 암호화 |
| macOS | Keychain (`<AppName> Safe Storage`) | 키체인 접근 권한을 OS가 관리 |
| Linux | `gnome_libsecret`, `kwallet5`, `kwallet6` 등 | 데스크톱 환경에 키링이 없으면 `basic_text`(취약한 평문 수준)로 폴백 가능 |

`safeStorage`는 반드시 **`app.whenReady()` 이후**에 호출해야 합니다. 특히 Linux 환경에서는 `safeStorage.isEncryptionAvailable()`이 `true`를 반환하더라도 실제로는 `basic_text` 백엔드를 쓰고 있을 수 있으므로, Electron v30+에서 제공하는 `safeStorage.getSelectedStorageBackend()`로 상태를 확인하는 습관이 중요합니다.

```ts
// src/main/stores/secretStore.ts
import { app, safeStorage } from 'electron'
import { mkdir, readFile, writeFile } from 'node:fs/promises'
import path from 'node:path'

interface EncryptedSecretMap {
  [key: string]: string // Base64 인코딩된 암호문
}

export class SecretStore {
  private readonly filePath: string

  constructor(filename = 'secrets.enc.json') {
    this.filePath = path.join(app.getPath('userData'), filename)
  }

  private assertStrongEncryption(): void {
    if (!safeStorage.isEncryptionAvailable()) {
      throw new Error('이 시스템에서는 safeStorage 암호화를 사용할 수 없습니다.')
    }
    if (process.platform === 'linux') {
      const backend = safeStorage.getSelectedStorageBackend()
      if (backend === 'basic_text') {
        throw new Error(
          'Linux 키링(libsecret/KWallet)을 찾을 수 없어 안전한 암호화를 수행할 수 없습니다.'
        )
      }
    }
  }

  async setSecret(key: string, plaintext: string): Promise<void> {
    this.assertStrongEncryption()
    const map = await this.readMap()
    const encryptedBuffer = safeStorage.encryptString(plaintext)
    map[key] = encryptedBuffer.toString('base64')
    await this.writeMap(map)
  }

  async getSecret(key: string): Promise<string | null> {
    this.assertStrongEncryption()
    const map = await this.readMap()
    const base64 = map[key]
    if (!base64) return null

    const buffer = Buffer.from(base64, 'base64')
    return safeStorage.decryptString(buffer)
  }

  async deleteSecret(key: string): Promise<void> {
    const map = await this.readMap()
    if (key in map) {
      delete map[key]
      await this.writeMap(map)
    }
  }

  private async readMap(): Promise<EncryptedSecretMap> {
    try {
      const raw = await readFile(this.filePath, 'utf-8')
      return JSON.parse(raw) as EncryptedSecretMap
    } catch {
      return {}
    }
  }

  private async writeMap(map: EncryptedSecretMap): Promise<void> {
    await mkdir(path.dirname(this.filePath), { recursive: true })
    await writeFile(this.filePath, JSON.stringify(map, null, 2), {
      encoding: 'utf-8',
      mode: 0o600
    })
  }
}
```

### 자주 겪는 실수와 주의사항

1. **암호화 결과를 `utf-8` 문자열로 바로 저장하는 실수**: `safeStorage.encryptString()`은 임의의 바이너리 `Buffer`를 반환합니다. 반드시 `.toString('base64')`로 변환해 저장하고, 복호화할 때 `Buffer.from(value, 'base64')`로 되돌려야 합니다.
2. **복호화된 비밀을 Renderer에 그대로 반환하는 실수**: API 키는 가능하면 Main 프로세스 내부에서만 복호화해 외부 API 요청에 사용하고, Renderer에는 "저장됨/미저장" 여부나 마스킹된 값(`sk-...4f9a`)만 전달하세요.
3. **macOS 개발 빌드에서 키체인 팝업 반복**: 코드 서명이 없는 개발 바이너리는 빌드할 때마다 서명 해시가 바뀌어 키체인 접근 확인 창이 다시 뜰 수 있습니다. 17장에서 다룰 코드 서명을 적용하면 배포 앱에서는 이 문제가 사라집니다.

## 요약

- 사용자 데이터는 설치 폴더나 ASAR 내부가 아니라 반드시 `app.getPath('userData')` 하위에 저장합니다.
- JSON 설정 파일은 임시 파일에 쓰고 `rename`으로 교체하는 **원자적 쓰기**와 손상 파일 백업 전략을 적용해야 안전합니다.
- `electron-store`는 스키마 검증과 마이그레이션을 간편하게 제공하지만, v9+의 순수 ESM 구조와 번들러 설정을 확인해야 합니다.
- 구조화·대량 데이터에는 `better-sqlite3`가 적합하며, Electron ABI 리빌드, WAL 모드, `PRAGMA user_version` 마이그레이션, 트랜잭션, 종료 시 `close()` 호출이 핵심입니다.
- API 키와 토큰은 `safeStorage`로 암호화해 Base64 형태로 저장하고, Linux 환경에서는 `getSelectedStorageBackend()`가 `basic_text`인지 점검해야 합니다.

## 연습문제

1. `SettingsStore`를 확장해 `recentFiles` 배열에 새 파일 경로를 추가할 때 중복을 제거하고 가장 최근 항목이 맨 앞에 오며 최대 10개까지만 유지하는 `addRecentFile(filePath: string)` 메서드를 작성해 보세요.
2. `NotesDatabase`에 버전 3 마이그레이션을 추가해 `notes` 테이블의 `title`과 `content`를 검색하는 SQLite FTS5 가상 테이블(`notes_fts`)을 생성하고, 키워드 검색 메서드 `searchNotes(query: string)`을 구현해 보세요.
3. `electron-store` v9+를 사용하는 프로젝트에서 Main 프로세스 실행 시 `ERR_REQUIRE_ESM` 오류가 발생했을 때 해결할 수 있는 두 가지 방법을 설명해 보세요.
4. `SecretStore`가 저장한 API 키를 Renderer 프로세스의 설정 화면에 보여줄 때, 평문 전체를 노출하지 않고 마스킹된 미리보기 문자열과 저장 여부만 반환하는 IPC 핸들러를 설계해 보세요.
5. Windows에서 암호화한 `secrets.enc.json` 파일을 그대로 다른 사용자의 PC로 복사했을 때 복호화가 실패하는 이유를 `safeStorage`의 OS 백엔드 관점에서 설명해 보세요.

---

📖 [◀ 이전: 12장. 클립보드, 셸 연동과 프로토콜 핸들러](ch12-클립보드셸과프로토콜핸들러.md) | [목차](00-목차.md) | [다음: 14장. 성능 최적화와 UtilityProcess ▶](ch14-성능최적화와UtilityProcess.md)
