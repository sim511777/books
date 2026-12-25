# 18장. 실전 프로젝트: 칸반 보드 및 API 클라이언트

[◀ 이전: 17장. 테스트, 디버깅, 성능 최적화와 보안](ch17-테스트_디버깅_성능최적화와보안.md) | [📖 목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)

---

지금까지 학습한 ES2024+ 문법, 비동기 통신, `Proxy` 반응형 상태 관리, `EventTarget`, DOM 드래그 앤 드롭, `localStorage` 영속성, `node:test` 단위 테스트를 모두 하나로 통합해 **모듈형 칸반 보드 애플리케이션과 REST/Mock API 클라이언트**를 구축합니다. 프레임워크 없이 순수 표준 웹 API와 현대 JavaScript만으로 유지보수 가능한 아키텍처를 설계하는 것이 목표입니다.

---

## 18.1 프로젝트 구조와 아키텍처

```text
kanban-app/
├── index.html
├── styles.css
└── src/
    ├── api/
    │   └── client.js        # fetch 래퍼 (AbortController, 타임아웃, Mock 지원)
    ├── store/
    │   └── kanbanStore.js   # Proxy + EventTarget 상태 저장소, localStorage, Object.groupBy
    ├── ui/
    │   └── boardView.js     # 안전한 DOM 렌더링, HTML5 드래그 앤 드롭
    ├── app.js               # 엔트리 포인트 (모듈 조립)
    └── kanbanStore.test.js  # node:test 단위 테스트
```

각 모듈은 단일 책임을 가지며, 상태 저장소(`kanbanStore.js`)는 DOM에 의존하지 않아 Node.js 환경에서도 그대로 단위 테스트할 수 있습니다.

---

## 18.2 API 클라이언트 (`src/api/client.js`)

`AbortController`를 활용해 타임아웃을 강제하고, `fetch` 응답 상태 코드를 일관된 에러 객체로 변환합니다. 개발 중 서버가 없을 때는 인메모리 Mock 어댑터로 자연스럽게 전환할 수 있습니다.

```javascript
// src/api/client.js
export class ApiError extends Error {
  constructor(message, status, body = null) {
    super(message);
    this.name = 'ApiError';
    this.status = status;
    this.body = body;
  }
}

export function createApiClient({ baseUrl = '/api', timeoutMs = 5000, mockTasks = null } = {}) {
  async function request(path, options = {}) {
    if (mockTasks) {
      return handleMockRequest(mockTasks, path, options);
    }

    const controller = new AbortController();
    const timer = setTimeout(() => controller.abort(new Error('요청 시간 초과')), timeoutMs);

    // 외부에서 전달한 signal과 타임아웃 signal을 함께 연결 (ES2024+ 지원 환경: AbortSignal.any)
    const signal = options.signal
      ? AbortSignal.any([options.signal, controller.signal])
      : controller.signal;

    try {
      const res = await fetch(`${baseUrl}${path}`, {
        ...options,
        signal,
        headers: {
          'Content-Type': 'application/json',
          ...options.headers,
        },
      });

      if (!res.ok) {
        const body = await res.json().catch(() => null);
        throw new ApiError(`HTTP ${res.status} 요청 실패`, res.status, body);
      }
      return res.status === 204 ? null : res.json();
    } finally {
      clearTimeout(timer);
    }
  }

  return {
    listTasks: (signal) => request('/tasks', { method: 'GET', signal }),
    createTask: (task) => request('/tasks', { method: 'POST', body: JSON.stringify(task) }),
    updateTask: (id, patch) =>
      request(`/tasks/${encodeURIComponent(id)}`, { method: 'PATCH', body: JSON.stringify(patch) }),
    deleteTask: (id) =>
      request(`/tasks/${encodeURIComponent(id)}`, { method: 'DELETE' }),
  };
}

async function handleMockRequest(store, path, options = {}) {
  await Promise.resolve(); // 비동기 흐름 유지
  const method = options.method ?? 'GET';
  if (method === 'GET' && path === '/tasks') return structuredClone(store);

  if (method === 'POST' && path === '/tasks') {
    const task = JSON.parse(options.body);
    store.push(task);
    return structuredClone(task);
  }

  const idMatch = path.match(/^\/tasks\/(.+)$/);
  if (idMatch) {
    const id = decodeURIComponent(idMatch[1]);
    const idx = store.findIndex((t) => t.id === id);
    if (idx === -1) throw new ApiError('작업을 찾을 수 없습니다.', 404);

    if (method === 'PATCH') {
      Object.assign(store[idx], JSON.parse(options.body));
      return structuredClone(store[idx]);
    }
    if (method === 'DELETE') {
      store.splice(idx, 1);
      return null;
    }
  }
  throw new ApiError(`지원하지 않는 경로: ${method} ${path}`, 400);
}
```

---

## 18.3 반응형 상태 저장소 (`src/store/kanbanStore.js`)

`EventTarget`을 상속해 변경 이벤트를 발행하고, 내부 상태는 `Proxy`로 감싸 변경 시 자동으로 `localStorage` 영속화와 구독자 알림을 수행합니다. 컬럼별 그룹화에는 ES2024 `Object.groupBy`를 사용합니다.

```javascript
// src/store/kanbanStore.js
export const COLUMNS = ['todo', 'in-progress', 'done'];
const STORAGE_KEY = 'kanban-board-v1';

export class KanbanStore extends EventTarget {
  #storage;
  #state;

  constructor({ initialTasks = [], storage = globalThis.localStorage } = {}) {
    super();
    this.#storage = storage;

    const rawState = {
      tasks: this.#loadFromStorage() ?? initialTasks,
      filter: '',
      priorityFilter: 'all',
    };

    // Proxy로 최상위 상태 프로퍼티 변경을 가로채 자동 저장 및 이벤트 발행
    this.#state = new Proxy(rawState, {
      set: (target, prop, value, receiver) => {
        const result = Reflect.set(target, prop, value, receiver);
        if (result) {
          if (prop === 'tasks') this.#saveToStorage(value);
          this.#emitChange();
        }
        return result;
      },
    });
  }

  #loadFromStorage() {
    if (!this.#storage) return null;
    try {
      const saved = this.#storage.getItem(STORAGE_KEY);
      return saved ? JSON.parse(saved) : null;
    } catch {
      return null;
    }
  }

  #saveToStorage(tasks) {
    if (!this.#storage) return;
    try {
      this.#storage.setItem(STORAGE_KEY, JSON.stringify(tasks));
    } catch {
      // 용량 초과 또는 시크릿 모드 차단 시 조용히 무시
    }
  }

  #emitChange() {
    this.dispatchEvent(new CustomEvent('change', { detail: this.getGroupedTasks() }));
  }

  getTasks() {
    return structuredClone(this.#state.tasks);
  }

  setFilter(keyword) {
    this.#state.filter = keyword.trim().toLowerCase();
  }

  setPriorityFilter(priority) {
    this.#state.priorityFilter = priority;
  }

  getGroupedTasks() {
    const filtered = this.#state.tasks.filter((task) => {
      const matchesKeyword =
        !this.#state.filter || task.title.toLowerCase().includes(this.#state.filter);
      const matchesPriority =
        this.#state.priorityFilter === 'all' || task.priority === this.#state.priorityFilter;
      return matchesKeyword && matchesPriority;
    });

    const grouped = Object.groupBy(filtered, (task) => task.status);
    return {
      todo: grouped.todo ?? [],
      'in-progress': grouped['in-progress'] ?? [],
      done: grouped.done ?? [],
    };
  }

  replaceAll(tasks) {
    this.#state.tasks = structuredClone(tasks);
  }

  addTask({ title, priority = 'medium', status = 'todo' }) {
    const cleanTitle = title.trim();
    if (!cleanTitle) {
      throw new Error('작업 제목은 비워 둘 수 없습니다.');
    }
    const newTask = {
      id: crypto.randomUUID(),
      title: cleanTitle,
      priority,
      status: COLUMNS.includes(status) ? status : 'todo',
      createdAt: new Date().toISOString(),
    };
    this.#state.tasks = [...this.#state.tasks, newTask];
    return newTask;
  }

  moveTask(id, nextStatus) {
    if (!COLUMNS.includes(nextStatus)) {
      throw new Error(`유효하지 않은 상태입니다: ${nextStatus}`);
    }
    this.#state.tasks = this.#state.tasks.map((task) =>
      task.id === id ? { ...task, status: nextStatus } : task
    );
  }

  deleteTask(id) {
    this.#state.tasks = this.#state.tasks.filter((task) => task.id !== id);
  }
}
```

---

## 18.4 DOM 뷰와 드래그 앤 드롭 (`src/ui/boardView.js`)

XSS를 원천 차단하기 위해 `innerHTML` 대신 `createElement`와 `textContent`만 사용해 카드를 렌더링하고, HTML5 Drag and Drop API로 컬럼 간 이동을 처리합니다.

```javascript
// src/ui/boardView.js
import { COLUMNS } from '../store/kanbanStore.js';

const COLUMN_LABELS = {
  todo: '할 일',
  'in-progress': '진행 중',
  done: '완료',
};

export function mountBoardView(rootEl, store, api) {
  const controller = new AbortController();

  function render() {
    const grouped = store.getGroupedTasks();
    const fragment = document.createDocumentFragment();

    for (const status of COLUMNS) {
      const col = document.createElement('section');
      col.className = 'kanban-column';
      col.dataset.status = status;

      const header = document.createElement('h2');
      header.textContent = `${COLUMN_LABELS[status]} (${grouped[status].length})`;
      col.appendChild(header);

      const list = document.createElement('div');
      list.className = 'kanban-list';

      for (const task of grouped[status]) {
        list.appendChild(createCardElement(task));
      }

      col.appendChild(list);
      bindDropZone(col, status);
      fragment.appendChild(col);
    }

    rootEl.replaceChildren(fragment);
  }

  function createCardElement(task) {
    const card = document.createElement('article');
    card.className = `kanban-card priority-${task.priority}`;
    card.draggable = true;
    card.dataset.id = task.id;

    const title = document.createElement('p');
    title.textContent = task.title; // XSS 안전한 텍스트 바인딩

    const delBtn = document.createElement('button');
    delBtn.type = 'button';
    delBtn.textContent = '삭제';
    delBtn.addEventListener('click', async () => {
      await api.deleteTask(task.id);
      store.deleteTask(task.id);
    });

    card.addEventListener('dragstart', (event) => {
      event.dataTransfer.setData('text/plain', task.id);
      event.dataTransfer.effectAllowed = 'move';
      card.classList.add('dragging');
    });
    card.addEventListener('dragend', () => card.classList.remove('dragging'));

    card.append(title, delBtn);
    return card;
  }

  function bindDropZone(col, status) {
    col.addEventListener('dragover', (event) => {
      event.preventDefault(); // drop 이벤트 허용 필수
      event.dataTransfer.dropEffect = 'move';
      col.classList.add('drag-over');
    });
    col.addEventListener('dragleave', () => col.classList.remove('drag-over'));
    col.addEventListener('drop', async (event) => {
      event.preventDefault();
      col.classList.remove('drag-over');
      const taskId = event.dataTransfer.getData('text/plain');
      if (!taskId) return;

      store.moveTask(taskId, status);
      await api.updateTask(taskId, { status });
    });
  }

  store.addEventListener('change', render, { signal: controller.signal });
  render();

  return () => controller.abort();
}
```

---

## 18.5 엔트리 포인트 (`src/app.js`)

```javascript
// src/app.js
import { createApiClient } from './api/client.js';
import { KanbanStore } from './store/kanbanStore.js';
import { mountBoardView } from './ui/boardView.js';

const mockSeed = [
  { id: 't-1', title: 'ES2024 groupBy 학습하기', priority: 'high', status: 'done' },
  { id: 't-2', title: 'Proxy 기반 Store 리팩터링', priority: 'medium', status: 'in-progress' },
  { id: 't-3', title: 'node:test 커버리지 90% 달성', priority: 'high', status: 'todo' },
];

const api = createApiClient({ mockTasks: mockSeed });
const store = new KanbanStore();

const boardEl = document.querySelector('#board');
const formEl = document.querySelector('#task-form');
const searchEl = document.querySelector('#search-input');

mountBoardView(boardEl, store, api);

// 초기 데이터 동기화
const initial = await api.listTasks();
store.replaceAll(initial);

formEl?.addEventListener('submit', async (event) => {
  event.preventDefault();
  const data = new FormData(formEl);
  const title = String(data.get('title') ?? '');
  const priority = String(data.get('priority') ?? 'medium');
  const created = store.addTask({ title, priority });
  await api.createTask(created);
  formEl.reset();
});

searchEl?.addEventListener('input', (event) => {
  store.setFilter(event.target.value);
});
```

---

## 18.6 단위 테스트 (`src/kanbanStore.test.js`)

DOM 없이 Node.js에서 `node --test`로 바로 실행 가능한 테스트입니다.

```javascript
// src/kanbanStore.test.js
import { describe, it } from 'node:test';
import assert from 'node:assert/strict';
import { KanbanStore } from './store/kanbanStore.js';

function createMemoryStorage() {
  const map = new Map();
  return {
    getItem: (k) => map.get(k) ?? null,
    setItem: (k, v) => map.set(k, v),
  };
}

describe('KanbanStore', () => {
  it('작업을 추가하고 상태별로 groupBy 한다', () => {
    const store = new KanbanStore({ storage: createMemoryStorage() });
    const t1 = store.addTask({ title: 'API 래퍼 구현', priority: 'high' });
    store.moveTask(t1.id, 'in-progress');

    const grouped = store.getGroupedTasks();
    assert.equal(grouped.todo.length, 0);
    assert.equal(grouped['in-progress'].length, 1);
    assert.equal(grouped['in-progress'][0].title, 'API 래퍼 구현');
  });

  it('키워드 및 우선순위 필터를 적용한다', () => {
    const store = new KanbanStore({ storage: createMemoryStorage() });
    store.addTask({ title: '문서 작성', priority: 'low' });
    store.addTask({ title: '보안 점검', priority: 'high' });

    store.setPriorityFilter('high');
    const grouped = store.getGroupedTasks();
    assert.equal(grouped.todo.length, 1);
    assert.equal(grouped.todo[0].title, '보안 점검');
  });

  it('상태 변경 시 change 이벤트를 발행하고 storage에 저장한다', () => {
    const storage = createMemoryStorage();
    const store = new KanbanStore({ storage });
    let notified = 0;
    store.addEventListener('change', () => {
      notified += 1;
    });

    store.addTask({ title: '테스트 작성' });
    assert.equal(notified, 1);
    assert.ok(storage.getItem('kanban-board-v1').includes('테스트 작성'));
  });
});
```

---

## 요약

- API 클라이언트(`client.js`), 반응형 저장소(`kanbanStore.js`), DOM 뷰(`boardView.js`)를 분리하면 프레임워크 없이도 테스트 가능하고 유지보수하기 쉬운 구조가 됩니다.
- `AbortSignal.any()`와 타임아웃 `AbortController`를 조합해 안정적인 네트워크 계층을 구현했습니다.
- `Proxy` + `EventTarget` + `Object.groupBy`로 상태 변경 자동 저장, 이벤트 발행, 컬럼별 그룹화를 깔끔하게 연결했습니다.
- 모든 사용자 입력은 `textContent`로 바인딩하여 XSS 위험을 차단했습니다.

## 연습문제

1. `kanbanStore.js`에 작업 이동이 API 호출에 실패할 경우 이전 상태로 되돌리는 **낙관적 업데이트 롤백(optimistic rollback)** 기능을 추가하세요.
2. `app.js`의 검색 입력(`searchEl`)에 17장에서 만든 `debounce()`를 적용해 빠른 타이핑 시 불필요한 재렌더링을 줄여 보세요.
3. 컬럼 내부에서 카드의 정렬 순서를 바꾸는 기능(드래그 위치 기준 순서 변경)을 구현하고 `order` 필드를 `localStorage`에 영속화하세요.
4. `src/api/client.js`에 대해 `globalThis.fetch`를 `mock.method()`로 모킹하여 타임아웃과 404 에러 처리를 검증하는 `client.test.js`를 작성하세요.

---

[◀ 이전: 17장. 테스트, 디버깅, 성능 최적화와 보안](ch17-테스트_디버깅_성능최적화와보안.md) | [📖 목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)
