# 18장. 실전 프로젝트: 타입 안전한 할 일 CLI 앱

📖 [◀ 이전: 17장. tsconfig.json과 빌드·테스트 도구](ch17-tsconfig와빌드테스트도구.md) | [목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)

---

앞선 장들에서 기본 타입, 유니온과 타입 좁히기, `as const`, 제네릭, 유틸리티 타입, 타입 가드, 비동기 `async/await`, 그리고 `tsconfig.json`과 테스트 도구까지 TypeScript의 핵심 개념을 모두 살펴보았습니다. 이제 이 지식들을 하나로 엮어 **실제로 동작하는 타입 안전한 할 일(Todo) CLI 앱**을 처음부터 끝까지 만들어 보겠습니다.

이 프로젝트의 목표는 단순히 기능만 돌아가는 스크립트가 아니라, **외부 데이터(CLI 인수와 JSON 파일)를 신뢰하지 않고 안전하게 검증**하며, **판별 유니온과 `Result` 패턴으로 오류를 명시적으로 다루는** 실무 수준의 TypeScript 구조를 경험하는 것입니다.

---

## 18.1 프로젝트 설계와 디렉터리 구조

만들 앱은 터미널에서 다음 명령을 지원합니다.

- `add <제목> [--priority high|medium|low]`: 새 할 일 추가
- `list [--pending|--done]`: 할 일 목록 조회
- `done <번호>`: 할 일을 완료 상태로 표시
- `remove <번호>`: 할 일 삭제

파일 구조는 역할별로 명확하게 분리합니다.

```text
todo-cli/
├── package.json
├── tsconfig.json
└── src/
    ├── types.ts        # 도메인 타입, Result 타입, 판별 유니온 Command
    ├── store.ts        # JSON 파일 읽기/쓰기 및 런타임 타입 가드 검증
    ├── parser.ts       # process.argv 파싱 → Result<Command, string>
    ├── commands.ts     # 비즈니스 로직 (순수 함수 위주)
    ├── index.ts        # 진입점(CLI 입출력 연결)
    └── commands.test.ts # Vitest 단위 테스트
```

### 환경 초기화 (`package.json`, `tsconfig.json`)

```bash
mkdir todo-cli && cd todo-cli
npm init -y
npm install -D typescript @types/node tsx vitest
```

```json
// package.json (일부)
{
  "name": "todo-cli",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "tsx src/index.ts",
    "typecheck": "tsc --noEmit",
    "build": "tsc",
    "test": "vitest run"
  }
}
```

```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "rootDir": "./src",
    "outDir": "./dist",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "verbatimModuleSyntax": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

---

## 18.2 도메인 모델과 판별 유니온 정의 (`src/types.ts`)

먼저 앱 전체가 공유할 타입 계약을 작성합니다. `as const`로 우선순위 상수를 만들고, 명령어(`Command`)와 처리 결과(`Result<T, E>`)를 판별 유니온(Discriminated Union)으로 설계합니다.

```ts
// src/types.ts
export const PRIORITIES = ["low", "medium", "high"] as const;
export type Priority = (typeof PRIORITIES)[number];

export interface Todo {
  readonly id: number;
  title: string;
  priority: Priority;
  done: boolean;
  readonly createdAt: string;
}

export type ListFilter = "all" | "pending" | "done";

export type Command =
  | { type: "add"; title: string; priority: Priority }
  | { type: "list"; filter: ListFilter }
  | { type: "done"; id: number }
  | { type: "remove"; id: number }
  | { type: "help" };

export type Result<T, E = string> =
  | { ok: true; value: T }
  | { ok: false; error: E };

export const ok = <T>(value: T): Result<T, never> => ({ ok: true, value });
export const err = <E>(error: E): Result<never, E> => ({ ok: false, error });
```

이 설계의 장점은 명확합니다.

- `PRIORITIES`에서 `Priority` 타입을 파생시켜, 런타임 검증과 정적 타입의 단일 진실 공급원(Single Source of Truth)을 유지합니다.
- `Result<T, E>`를 사용하면 예외(`throw`)에 의존하지 않고, 호출하는 쪽이 성공과 실패를 반드시 분기 처리하도록 컴파일러가 강제합니다.

---

## 18.3 저장소와 런타임 검증 (`src/store.ts`)

JSON 파일에서 읽어 온 데이터는 컴파일러가 구조를 보장할 수 없습니다. 따라서 `JSON.parse(raw) as Todo[]`처럼 단언하지 않고, `unknown`으로 받은 뒤 **타입 가드**로 검증합니다.

```ts
// src/store.ts
import { readFile, writeFile } from "node:fs/promises";
import { PRIORITIES, type Priority, type Todo } from "./types.js";

function isPriority(value: unknown): value is Priority {
  return (
    typeof value === "string" &&
    (PRIORITIES as readonly string[]).includes(value)
  );
}

export function isTodo(value: unknown): value is Todo {
  if (typeof value !== "object" || value === null) return false;
  const record = value as Record<string, unknown>;

  return (
    typeof record.id === "number" &&
    typeof record.title === "string" &&
    isPriority(record.priority) &&
    typeof record.done === "boolean" &&
    typeof record.createdAt === "string"
  );
}

export async function loadTodos(filePath: string): Promise<Todo[]> {
  try {
    const raw = await readFile(filePath, "utf-8");
    const parsed: unknown = JSON.parse(raw);

    if (!Array.isArray(parsed) || !parsed.every(isTodo)) {
      throw new Error(`저장소 파일 형식이 올바르지 않습니다: ${filePath}`);
    }
    return parsed;
  } catch (error: unknown) {
    if (
      typeof error === "object" &&
      error !== null &&
      "code" in error &&
      error.code === "ENOENT"
    ) {
      return [];
    }
    throw error;
  }
}

export async function saveTodos(filePath: string, todos: Todo[]): Promise<void> {
  await writeFile(filePath, JSON.stringify(todos, null, 2), "utf-8");
}
```

> **참고**: Node.js에서 파일이 없을 때 발생하는 오류는 `ENOENT` 코드를 가집니다. `error`를 `unknown`으로 받아 안전하게 좁힌 뒤 빈 배열을 반환하므로, 첫 실행 시 파일이 없어도 자연스럽게 동작합니다.

---

## 18.4 CLI 인수 파서 (`src/parser.ts`)

사용자가 입력한 문자열 배열(`string[]`)을 `Result<Command, string>`으로 변환합니다. `noUncheckedIndexedAccess: true`가 켜져 있으므로 배열 요소 접근 시 `undefined`를 꼼꼼히 처리합니다.

```ts
// src/parser.ts
import {
  PRIORITIES,
  err,
  ok,
  type Command,
  type ListFilter,
  type Priority,
  type Result,
} from "./types.js";

function parseId(raw: string | undefined): Result<number> {
  if (!raw) return err("할 일 번호를 입력해 주세요.");
  const id = Number(raw);
  if (!Number.isInteger(id) || id <= 0) {
    return err(`유효하지 않은 번호입니다: ${raw}`);
  }
  return ok(id);
}

export function parseArgs(argv: readonly string[]): Result<Command> {
  const [subcommand, ...rest] = argv;

  if (!subcommand || subcommand === "help" || subcommand === "--help") {
    return ok({ type: "help" });
  }

  switch (subcommand) {
    case "add": {
      const priorityIndex = rest.indexOf("--priority");
      let priority: Priority = "medium";
      let titleParts = [...rest];

      if (priorityIndex !== -1) {
        const value = rest[priorityIndex + 1];
        if (
          typeof value !== "string" ||
          !(PRIORITIES as readonly string[]).includes(value)
        ) {
          return err(`우선순위는 ${PRIORITIES.join(" | ")} 중 하나여야 합니다.`);
        }
        priority = value as Priority;
        titleParts = [
          ...rest.slice(0, priorityIndex),
          ...rest.slice(priorityIndex + 2),
        ];
      }

      const title = titleParts.join(" ").trim();
      if (!title) return err("할 일 제목을 입력해 주세요.");
      return ok({ type: "add", title, priority });
    }

    case "list": {
      let filter: ListFilter = "all";
      if (rest.includes("--pending")) filter = "pending";
      else if (rest.includes("--done")) filter = "done";
      return ok({ type: "list", filter });
    }

    case "done": {
      const idResult = parseId(rest[0]);
      if (!idResult.ok) return idResult;
      return ok({ type: "done", id: idResult.value });
    }

    case "remove": {
      const idResult = parseId(rest[0]);
      if (!idResult.ok) return idResult;
      return ok({ type: "remove", id: idResult.value });
    }

    default:
      return err(`알 수 없는 명령입니다: ${subcommand} (help로 사용법 확인)`);
  }
}
```

---

## 18.5 명령 실행 로직 (`src/commands.ts`)

비즈니스 로직은 파일 I/O나 `console.log`에서 분리해 **순수 함수**로 작성합니다. 이렇게 하면 테스트가 매우 쉬워지고, `Command`의 모든 케이스를 누락 없이 처리했는지 `never` 타입으로 컴파일 타임에 검증할 수 있습니다.

```ts
// src/commands.ts
import { err, ok, type Command, type Result, type Todo } from "./types.js";

const USAGE = `사용법:
  todo add <제목> [--priority low|medium|high]
  todo list [--pending|--done]
  todo done <번호>
  todo remove <번호>
  todo help`;

export interface CommandOutput {
  todos: Todo[];
  message: string;
}

function formatTodos(todos: readonly Todo[]): string {
  if (todos.length === 0) return "표시할 할 일이 없습니다.";
  return todos
    .map((t) => {
      const mark = t.done ? "[x]" : "[ ]";
      return `${mark} #${t.id} (${t.priority}) ${t.title}`;
    })
    .join("\n");
}

function assertNever(value: never): never {
  throw new Error(`처리되지 않은 명령: ${JSON.stringify(value)}`);
}

export function executeCommand(
  command: Command,
  currentTodos: readonly Todo[],
  nowIso: string = new Date().toISOString(),
): Result<CommandOutput> {
  switch (command.type) {
    case "help":
      return ok({ todos: [...currentTodos], message: USAGE });

    case "add": {
      const nextId =
        currentTodos.reduce((max, t) => Math.max(max, t.id), 0) + 1;
      const newTodo: Todo = {
        id: nextId,
        title: command.title,
        priority: command.priority,
        done: false,
        createdAt: nowIso,
      };
      return ok({
        todos: [...currentTodos, newTodo],
        message: `추가됨: #${newTodo.id} ${newTodo.title} (${newTodo.priority})`,
      });
    }

    case "list": {
      const filtered = currentTodos.filter((t) => {
        if (command.filter === "pending") return !t.done;
        if (command.filter === "done") return t.done;
        return true;
      });
      return ok({ todos: [...currentTodos], message: formatTodos(filtered) });
    }

    case "done": {
      const exists = currentTodos.some((t) => t.id === command.id);
      if (!exists) return err(`#${command.id} 할 일을 찾을 수 없습니다.`);
      const updated = currentTodos.map((t) =>
        t.id === command.id ? { ...t, done: true } : t,
      );
      return ok({
        todos: updated,
        message: `완료 처리됨: #${command.id}`,
      });
    }

    case "remove": {
      const exists = currentTodos.some((t) => t.id === command.id);
      if (!exists) return err(`#${command.id} 할 일을 찾을 수 없습니다.`);
      const remaining = currentTodos.filter((t) => t.id !== command.id);
      return ok({
        todos: remaining,
        message: `삭제됨: #${command.id}`,
      });
    }

    default:
      return assertNever(command);
  }
}
```

---

## 18.6 진입점 연결과 실행 (`src/index.ts`)

이제 파서, 저장소, 명령 실행기를 `src/index.ts`에서 하나로 엮습니다.

```ts
// src/index.ts
import { resolve } from "node:path";
import { executeCommand } from "./commands.js";
import { parseArgs } from "./parser.js";
import { loadTodos, saveTodos } from "./store.js";

const DATA_FILE = resolve(process.cwd(), "todos.json");

async function main(): Promise<void> {
  const parsed = parseArgs(process.argv.slice(2));
  if (!parsed.ok) {
    console.error(`오류: ${parsed.error}`);
    process.exitCode = 1;
    return;
  }

  const command = parsed.value;
  const currentTodos = await loadTodos(DATA_FILE);
  const result = executeCommand(command, currentTodos);

  if (!result.ok) {
    console.error(`오류: ${result.error}`);
    process.exitCode = 1;
    return;
  }

  if (command.type !== "list" && command.type !== "help") {
    await saveTodos(DATA_FILE, result.value.todos);
  }

  console.log(result.value.message);
}

main().catch((error: unknown) => {
  const message = error instanceof Error ? error.message : String(error);
  console.error(`예기치 않은 오류: ${message}`);
  process.exitCode = 1;
});
```

### 실행 예시

```bash
npm run dev -- add "TypeScript 책 완독하기" --priority high
# 추가됨: #1 TypeScript 책 완독하기 (high)

npm run dev -- add "유틸리티 타입 복습하기"
# 추가됨: #2 유틸리티 타입 복습하기 (medium)

npm run dev -- list
# [ ] #1 (high) TypeScript 책 완독하기
# [ ] #2 (medium) 유틸리티 타입 복습하기

npm run dev -- done 1
# 완료 처리됨: #1

npm run dev -- list --pending
# [ ] #2 (medium) 유틸리티 타입 복습하기
```

---

## 18.7 Vitest 단위 테스트 (`src/commands.test.ts`)

`executeCommand`와 `parseArgs`가 순수 함수이므로, 파일 시스템 없이도 빠르게 핵심 시나리오를 검증할 수 있습니다.

```ts
// src/commands.test.ts
import { describe, expect, it } from "vitest";
import { executeCommand } from "./commands.js";
import { parseArgs } from "./parser.js";

describe("todo CLI", () => {
  it("할 일을 추가하고 완료 처리한 뒤 삭제한다", () => {
    const added = executeCommand(
      { type: "add", title: "테스트 작성", priority: "high" },
      [],
      "2026-01-01T00:00:00.000Z",
    );
    expect(added.ok).toBe(true);
    if (!added.ok) return;
    expect(added.value.todos).toHaveLength(1);
    expect(added.value.todos[0]?.id).toBe(1);

    const completed = executeCommand({ type: "done", id: 1 }, added.value.todos);
    expect(completed.ok).toBe(true);
    if (!completed.ok) return;
    expect(completed.value.todos[0]?.done).toBe(true);

    const removed = executeCommand(
      { type: "remove", id: 1 },
      completed.value.todos,
    );
    expect(removed.ok).toBe(true);
    if (!removed.ok) return;
    expect(removed.value.todos).toHaveLength(0);
  });

  it("잘못된 우선순위 인수를 거부한다", () => {
    const parsed = parseArgs(["add", "공부하기", "--priority", "urgent"]);
    expect(parsed.ok).toBe(false);
  });

  it("존재하지 않는 ID 완료 요청은 오류를 반환한다", () => {
    const result = executeCommand({ type: "done", id: 99 }, []);
    expect(result.ok).toBe(false);
  });
});
```

마지막으로 타입 검사, 빌드, 테스트를 차례로 실행해 모든 검증을 통과하는지 확인합니다.

```bash
npm run typecheck
npm run test
npm run build
```

---

## 요약

- `as const` 상수 배열에서 유니온 타입을 파생시키면 런타임 검증과 컴파일 타임 타입이 항상 일치합니다.
- `Result<T, E>` 판별 유니온 패턴을 쓰면 예상 가능한 오류를 예외 없이 명시적으로 다룰 수 있습니다.
- `JSON.parse` 같은 외부 입력은 반드시 `unknown`으로 받은 뒤 타입 가드로 검증해 안전성을 확보합니다.
- 비즈니스 로직(`executeCommand`)과 입출력(`store.ts`, `index.ts`)을 분리하면 코드가 간결해지고 Vitest로 손쉽게 테스트할 수 있습니다.
- `switch` 문의 `default` 분기에서 `assertNever(command)`를 호출하면 새 명령을 추가했을 때 누락된 처리를 컴파일러가 즉시 잡아냅니다.

---

## 연습문제

1. **검색 기능 추가**: `Command` 유니온에 `{ type: "search"; keyword: string }`을 추가하고, `parser.ts`와 `commands.ts`를 확장해 제목에 키워드가 포함된 할 일만 출력하도록 구현하세요. (우선 `Command`만 수정했을 때 `assertNever`가 오류를 내는지 확인해 보세요.)
2. **우선순위 정렬**: `list` 명령에 `--sort priority` 옵션을 추가하여 `high` → `medium` → `low` 순서로 정렬해 출력하도록 확장하세요.
3. **데이터 수정(`edit`) 명령**: `todo edit <번호> <새 제목>` 명령을 추가하고, 존재하지 않는 번호나 빈 제목에 대한 단위 테스트를 작성하세요.
4. **환경 변수로 저장 경로 지정**: `process.env.TODO_FILE`이 설정되어 있으면 그 경로를, 없으면 기본값 `todos.json`을 사용하도록 `index.ts`를 개선하세요.
5. **타입 가드 테스트**: `store.ts`의 `isTodo` 함수를 대상으로 정상 객체, `priority`가 잘못된 객체, `null`, 필드가 누락된 객체를 검증하는 Vitest 테스트를 작성하세요.

---

📖 [◀ 이전: 17장. tsconfig.json과 빌드·테스트 도구](ch17-tsconfig와빌드테스트도구.md) | [목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)
