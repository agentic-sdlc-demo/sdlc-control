---
control_id: F-20261204-starred-tasks-and-top-pinning
kind: design
team: taskslist
drafted_by: shaheenks@shaheenks.altostrat.com
previous:
  path: features/F-20261204-starred-tasks-and-top-pinning/feature.md
  commit: 64107bd59815999f9ca3789ea518c8d6061459c5
jira:
- TAS-39
knowledge_tags:
- tasklist
approved_by: shaheenks@shaheenks.altostrat.com
approved_at: '2026-12-04T18:54:13Z'
approved_in: chat
---

# TAS-39: Starred Tasks and Top Pinning

| | |
|---|---|
| Feature | TAS-39 |
| Stories | TAS-40, TAS-41, TAS-42, TAS-43, TAS-44 |
| Target repositories | agentic-sdlc-demo/app-source |
| Knowledge tags | tasklist |
| Status | Draft |

## Context
The tasklist application provides task capture, filtering, status toggling, and prioritization across a Node.js/Express backend with SQLite (`better-sqlite3`) and a React web interface. Users currently organize tasks by priority (`low`, `medium`, `high`) and due dates, but cannot bookmark, favorite, or pin critical tasks to the top of the list view. 

This feature adds a persistent `starred` boolean attribute across the entire stack. End users can star and unstar tasks with single-click and keyboard accessibility, receive optimistic UI feedback in under 100 milliseconds, and retain top-pinned ordering for starred tasks within both open and completed sections.

## Goals
- Persist a `starred` integer flag (`0` or `1`) on tasks in SQLite with backward-compatible boot migration in `server/src/db.ts` and updated schema definitions in `server/src/schema.sql`.
- Update backend types, request validation, dynamic SQL updates, and list query ordering (`starred DESC, createdAt DESC` for open tasks, and `starred DESC, completedAt DESC` for done tasks) in `server/src/routes/tasks.ts`.
- Serialize backend SQLite integer values (`0`, `1`) to boolean (`false`, `true`) across all task API responses.
- Extend `web/src/api/client.ts` with `starred: boolean` on `Task` and `updateTask` patch parameters.
- Provide an accessible star toggle button on `web/src/components/TaskRow.tsx` that triggers without expanding task details.
- Implement sub-100ms optimistic state updates with per-task rollback and toast notifications in `web/src/App.tsx`.
- Enforce starred top-pinned ordering in `web/src/components/TaskList.tsx` for both open and completed task groups.
- Deliver automated backend and frontend test suites in `server/tests/tasks.test.ts` and `web/tests/TaskRow.test.tsx`.

## Non-goals
- Bulk starring or unstarring of multiple tasks in a single operation.
- Dedicated star filter tabs or filter chips in `FilterBar.tsx`.
- Manual drag-and-drop reordering within the pinned tasks section.
- Push notifications, starred reminder alerts, or star expiration dates.

## Design

### Components

#### 1. Database Boot Migration and Canonical Schema
- **File**: [server/src/schema.sql](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/server/src/schema.sql)
  - Updates the `tasks` DDL to define `starred INTEGER NOT NULL DEFAULT 0 CHECK (starred IN (0, 1))`.
- **File**: [server/src/db.ts](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/server/src/db.ts)
  - Introduces a migration check prior to executing schema/seed files.
  - Queries `PRAGMA table_info(tasks)`: if table exists and `starred` column is absent, it executes:
    ```sql
    ALTER TABLE tasks ADD COLUMN starred INTEGER NOT NULL DEFAULT 0 CHECK (starred IN (0, 1));
    ```

#### 2. Tasks Route Handler and Data Mapping
- **File**: [server/src/routes/tasks.ts](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/server/src/routes/tasks.ts)
  - Updates `TaskRow` interface to include `starred: number`.
  - Defines `TaskResponse` extending `Omit<TaskRow, "starred">` with `starred: boolean`.
  - Implements serialization helper `serializeTask(row: TaskRow): TaskResponse` which maps `starred: row.starred === 1`.
  - Extends `patchTaskSchema` to validate optional boolean `starred: z.boolean().optional()`.
  - Modifies `PATCH /tasks/:id` to include `"starred"` in dynamic field updates:
    ```typescript
    for (const key of ["title", "priority", "dueDate", "starred"] as const) {
      if (key in req.body) {
        fields.push(`${key} = ?`);
        params.push(key === "starred" ? (req.body.starred ? 1 : 0) : (req.body[key] ?? null));
      }
    }
    ```
  - Emits `audit("task.update", id)` and returns `serializeTask(requireTask(id))`.
  - Modifies `GET /lists/:listId/tasks`:
    - If `status === "done"`, orders by `starred DESC, completedAt DESC`.
    - Otherwise, orders by `starred DESC, createdAt DESC`.
    - Serializes all items via `serializeTask`.
  - Updates `POST /lists/:listId/tasks`, `POST /tasks/:id/complete`, and `POST /tasks/:id/reopen` to return serialized tasks with boolean `starred`.

#### 3. Web API Client
- **File**: [web/src/api/client.ts](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/web/src/api/client.ts)
  - Adds `starred: boolean` to `Task`.
  - Updates `updateTask` signature:
    ```typescript
    export async function updateTask(
      id: string,
      patch: Partial<Pick<Task, "title" | "priority" | "dueDate" | "starred">>,
    ): Promise<Task>;
    ```

#### 4. Web UI Components
- **File**: [web/src/components/TaskRow.tsx](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/web/src/components/TaskRow.tsx)
  - Updates local `Props` interface so `onUpdate` accepts `starred?: boolean`.
  - Renders a button next to the checkbox:
    ```tsx
    <button
      type="button"
      className={`star-btn ${task.starred ? "starred" : ""}`}
      onClick={(e) => {
        e.stopPropagation();
        onUpdate(task.id, { starred: !task.starred });
      }}
      aria-label={task.starred ? `Unstar ${task.title}` : `Star ${task.title}`}
      aria-pressed={task.starred}
    >
      <svg width="18" height="18" viewBox="0 0 24 24" fill={task.starred ? "currentColor" : "none"} stroke="currentColor" strokeWidth="2">
        <polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2" />
      </svg>
    </button>
    ```
- **File**: [web/src/components/TaskList.tsx](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/web/src/components/TaskList.tsx)
  - Updates local `Props` interface to accept `starred` in `onUpdate`.
  - Partitions open and done tasks:
    - Open: `items.filter(t => t.status === "open").sort((a, b) => (b.starred ? 1 : 0) - (a.starred ? 1 : 0) || (b.createdAt || "").localeCompare(a.createdAt || ""))`
    - Done: `items.filter(t => t.status === "done").sort((a, b) => (b.starred ? 1 : 0) - (a.starred ? 1 : 0) || (b.completedAt || "").localeCompare(a.completedAt || ""))`
- **File**: [web/src/App.tsx](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/web/src/App.tsx)
  - Updates `handleAdd` to set `starred: false` on optimistic tasks.
  - Updates `handleUpdate`:
    ```typescript
    async function handleUpdate(id: string, patch: Partial<Pick<Task, "title" | "priority" | "dueDate" | "starred">>) {
      const original = tasks.find((t) => t.id === id);
      if (!original) return;
      setTasks((prev) => prev.map((t) => (t.id === id ? { ...t, ...patch } : t)));
      try {
        const updated = await updateTask(id, patch);
        setTasks((prev) => prev.map((t) => (t.id === id ? updated : t)));
      } catch (err) {
        setTasks((prev) => prev.map((t) => (t.id === id ? original : t)));
        showToast(err instanceof ApiError ? err.message : "Couldn't save changes");
      }
    }
    ```
- **File**: [web/src/styles.css](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/web/src/styles.css)
  - Adds styles for `.star-btn`:
    ```css
    .star-btn {
      background: none;
      border: none;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 0.2rem;
      color: var(--muted);
      border-radius: 4px;
    }
    .star-btn:hover {
      color: var(--fg);
    }
    .star-btn.starred {
      color: #eab308;
    }
    ```

## Security and privacy
- **Input Validation**: Strict schema validation with Zod in `patchTaskSchema`.
- **SQL Injection Prevention**: Parameterized queries with `better-sqlite3`.
- **Rate Limiting**: Mutations protected by token-bucket rate limiter in `server/src/middleware/rateLimit.ts`.
- **Audit Logging**: Emits `audit("task.update", id)` in `server/src/middleware/audit.ts`.

## Test approach
- **Backend Tests** (`server/tests/tasks.test.ts`):
  - Migration check on boot.
  - `PATCH /api/tasks/:id` validation, persistence, and audit logging.
  - `GET /api/lists/:listId/tasks` sorting for open and completed tasks with boolean serialization.
- **Frontend Tests** (`web/tests/TaskRow.test.tsx` and `web/tests/TaskList.test.tsx`):
  - Star toggle rendering, accessibility, and click handling.
  - List sorting with starred tasks pinned to the top.
  - Mock updates in `web/tests/TaskList.test.tsx` to include `starred: false` on base task fixture.

## Story coverage

| Story | Sections |
|---|---|
| TAS-40 | Database Boot Migration, Schema Definitions, Migration Logic, Backend Tests |
| TAS-41 | Tasks Route Handler, REST Endpoints, Serialization, Security, Backend Tests |
| TAS-42 | Web API Client, TaskRow Component, Styles, Frontend Tests |
| TAS-43 | TaskList Component, App.tsx Optimistic Updates, Sorting Logic, Frontend Tests |
| TAS-44 | Test approach (Backend & Frontend Suites) |

## Sources
- [server/src/schema.sql](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/server/src/schema.sql)
- [server/src/db.ts](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/server/src/db.ts)
- [server/src/routes/tasks.ts](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/server/src/routes/tasks.ts)
- [server/src/middleware/audit.ts](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/server/src/middleware/audit.ts)
- [server/src/middleware/rateLimit.ts](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/server/src/middleware/rateLimit.ts)
- [web/src/api/client.ts](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/web/src/api/client.ts)
- [web/src/components/TaskRow.tsx](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/web/src/components/TaskRow.tsx)
- [web/src/components/TaskList.tsx](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/web/src/components/TaskList.tsx)
- [web/src/App.tsx](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/web/src/App.tsx)
- [web/src/styles.css](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/web/src/styles.css)
- [server/tests/tasks.test.ts](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/server/tests/tasks.test.ts)
- [web/tests/TaskList.test.tsx](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/web/tests/TaskList.test.tsx)
- web/tests/TaskRow.test.tsx (new file)
