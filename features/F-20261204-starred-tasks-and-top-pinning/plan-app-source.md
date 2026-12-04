---
control_id: F-20261204-starred-tasks-and-top-pinning
kind: plan-app-source
repo: agentic-sdlc-demo/app-source
team: taskslist
drafted_by: shaheenks@shaheenks.altostrat.com
previous:
  path: features/F-20261204-starred-tasks-and-top-pinning/design.md
  commit: 24138422366f1d54a823f4ad982fc623d215d907
jira:
- TAS-39
- TAS-40
- TAS-41
- TAS-42
- TAS-43
- TAS-44
approved_by: shaheenks@shaheenks.altostrat.com
approved_at: '2026-12-04T18:59:27Z'
approved_in: chat
---

# TAS-39: plan for agentic-sdlc-demo/app-source

| | |
|---|---|
| Design | features/F-20261204-starred-tasks-and-top-pinning/design.md |
| Stories | TAS-40 (2 pts), TAS-41 (3 pts), TAS-42 (3 pts), TAS-43 (3 pts), TAS-44 (2 pts) — Total: 13 pts |
| Repository | agentic-sdlc-demo/app-source (changes on agentic-sdlc/feature/F-20261204-starred-tasks-and-top-pinning) |

## Summary

Implement persistent task starring and top-pinning across the full stack. The SQLite database schema is updated with an ALTER TABLE boot migration for existing databases and canonical DDL update. The Express backend exposes `starred` support in Zod schemas, dynamic SQL updates with audit logging, boolean JSON serialization, and list query ordering (`starred DESC, createdAt DESC` for open tasks; `starred DESC, completedAt DESC` for completed tasks). Task creation strictly creates unstarred tasks (`starred: 0`). The React web frontend adds typed API support, optimistic UI toggling with per-task error rollback and toast notification in `App.tsx`, an accessible star toggle button in `TaskRow.tsx`, pinned ordering in `TaskList.tsx`, and button styles in `styles.css`. Automated Vitest integration and component test suites cover the entire starring lifecycle.

## Changes

| File | Change | Story |
|---|---|---|
| `server/src/schema.sql` | Update `tasks` table DDL to include `starred INTEGER NOT NULL DEFAULT 0 CHECK (starred IN (0, 1))` | TAS-40 |
| `server/src/db.ts` | Add boot migration checking `PRAGMA table_info(tasks)` and applying `ALTER TABLE tasks ADD COLUMN starred INTEGER NOT NULL DEFAULT 0 CHECK (starred IN (0, 1))` if missing before schema exec | TAS-40 |
| `server/src/routes/tasks.ts` | Add `starred: number` to `TaskRow`; define `TaskResponse` and `serializeTask(row: TaskRow): TaskResponse`; add `starred: z.boolean().optional()` to `patchTaskSchema`; clarify `POST` creation strictly defaults `starred` to `0`; update `PATCH /tasks/:id` to persist integer `starred`, update `updatedAt`, and emit `audit("task.update", id)`; update `GET /lists/:listId/tasks` to sort by `starred DESC, completedAt DESC` (if `status === "done"`) or `starred DESC, createdAt DESC`, and return serialized tasks across all task routes | TAS-40, TAS-41 |
| `web/src/api/client.ts` | Add `starred: boolean` to `Task` interface; include `starred` in `updateTask(id, patch: Partial<Pick<Task, "title" \| "priority" \| "dueDate" \| "starred">>): Promise<Task>` | TAS-42 |
| `web/src/components/TaskRow.tsx` | Extend `Props` local interface to include `starred?: boolean` in `onUpdate`; render accessible star button with inline SVG icon (outline when unstarred, filled when starred), `aria-label`, `aria-pressed`, and `e.stopPropagation()` to prevent row expansion | TAS-42 |
| `web/src/styles.css` | Add styling classes `.star-btn`, `.star-btn:hover`, and `.star-btn.starred` for star toggle appearance | TAS-42 |
| `web/src/components/TaskList.tsx` | Update local `Props` signature; sort open tasks by `starred DESC, createdAt DESC` and done tasks by `starred DESC, completedAt DESC` | TAS-43 |
| `web/src/App.tsx` | Update `handleAdd` to set `starred: false` on optimistic task; update `handleUpdate` signature and implement per-task optimistic state update with rollback to previous task state and toast notification on failure | TAS-43 |
| `server/tests/tasks.test.ts` | Add integration tests verifying schema migration on boot, default `starred: false` on creation, `PATCH` with boolean `starred`, `updatedAt` refresh and audit log emission, validation failure on non-boolean types, and prioritized ordering on `GET /lists/:listId/tasks` | TAS-40, TAS-41, TAS-44 |
| `web/tests/TaskList.test.tsx` | Update `baseTask` fixture to include `starred: false`; add test verifying starred tasks sort before unstarred tasks in open and done groups | TAS-44 |
| `web/tests/TaskRow.test.tsx` | New component tests verifying star button rendering (filled vs outline), accessible labels (`Star <title>` / `Unstar <title>`), click toggle calling `onUpdate` without expanding row, keyboard activation, and failure rollback | TAS-42, TAS-43, TAS-44 |

## Order of work

1. **Database Schema & Boot Migration (TAS-40)**:
   - In `server/src/db.ts`, add `migrateSchema()` before executing schema/seeds: check `PRAGMA table_info(tasks)` and run `ALTER TABLE tasks ADD COLUMN starred INTEGER NOT NULL DEFAULT 0 CHECK (starred IN (0, 1));` if `starred` does not exist.
   - Update canonical DDL in `server/src/schema.sql`.
2. **API Routes & Serialization (TAS-41, TAS-40)**:
   - In `server/src/routes/tasks.ts`, update `TaskRow` interface with `starred: number`.
   - Introduce `TaskResponse` and `serializeTask(row: TaskRow): TaskResponse` converting integer `starred` to boolean.
   - Update `patchTaskSchema` to validate optional boolean `starred`.
   - Update `PATCH /tasks/:id` to include `starred` in SQL update generation (`starred ? 1 : 0`), update `updatedAt`, record audit log, and return serialized response.
   - Update `GET /lists/:listId/tasks` sorting logic to order by `starred DESC, completedAt DESC` when `status === "done"`, otherwise `starred DESC, createdAt DESC`, mapping items through `serializeTask`.
   - Update `POST /lists/:listId/tasks`, `POST /tasks/:id/complete`, and `POST /tasks/:id/reopen` to return serialized responses. Ensure `POST` creation strictly defaults `starred` to `0`.
3. **Web API Client & Styling (TAS-42)**:
   - Update `Task` interface and `updateTask` patch parameter type in `web/src/api/client.ts`.
   - Add `.star-btn` styles in `web/src/styles.css`.
4. **TaskRow Component (TAS-42)**:
   - Update `Props` in `web/src/components/TaskRow.tsx` to permit `starred?: boolean` on `onUpdate`.
   - Implement the star button with SVG icon, stopping click event propagation so task detail expansion is not triggered.
5. **TaskList & App State Management (TAS-43)**:
   - Update `web/src/components/TaskList.tsx` `onUpdate` prop type and apply sorting by `starred` flag for open and done sections.
   - In `web/src/App.tsx`, set `starred: false` in `handleAdd` and update `handleUpdate` to optimistically toggle task fields with per-task rollback and toast notification on catch.
6. **Backend and Frontend Automated Tests (TAS-44)**:
   - Add backend test cases to `server/tests/tasks.test.ts` for boot migration, PATCH validation, updatedAt changes, audit logging, and GET ordering.
   - Update `web/tests/TaskList.test.tsx` fixtures and add tests for section sorting.
   - Create `web/tests/TaskRow.test.tsx` to verify component rendering, accessibility attributes, click/keyboard interactions, and optimistic state handling.

## Tests

- `server/tests/tasks.test.ts` (TAS-40, TAS-41, TAS-44):
  - Verify boot migration safely adds `starred` column if absent.
  - Verify new tasks created via `POST /api/lists/:listId/tasks` return `starred: false`.
  - Verify `PATCH /api/tasks/:id` with `{ starred: true }` updates `updatedAt`, emits structured audit log, and returns HTTP 200 with `starred: true`.
  - Verify `PATCH /api/tasks/:id` with `{ starred: false }` returns HTTP 200 with `starred: false`.
  - Verify `PATCH /api/tasks/:id` with invalid type `{ starred: "yes" }` or `{ starred: 1 }` returns HTTP 400 with `validation_error`.
  - Verify `GET /api/lists/:listId/tasks` returns starred tasks before unstarred tasks for open tasks (`starred DESC, createdAt DESC`) and for completed tasks (`starred DESC, completedAt DESC`).
- `web/tests/TaskRow.test.tsx` (TAS-42, TAS-44):
  - Verify unstarred task renders outline star with `aria-label="Star <title>"` and `aria-pressed="false"`.
  - Verify starred task renders filled star with `aria-label="Unstar <title>"` and `aria-pressed="true"`.
  - Verify clicking star button invokes `onUpdate` with `{ starred: true }` (or `{ starred: false }`) and does not expand task detail view.
  - Verify Enter/Space key navigation triggers `onUpdate`.
- `web/tests/TaskList.test.tsx` (TAS-43, TAS-44):
  - Verify open tasks group renders starred tasks above unstarred tasks.
  - Verify done tasks group renders starred tasks above unstarred tasks.

## Risks

- **SQLite Schema Migration Race/Idempotency**: Running `ALTER TABLE` on an existing database if column already exists can throw an error.
  - *Mitigation*: Query `PRAGMA table_info(tasks)` before attempting `ALTER TABLE tasks ADD COLUMN starred...` in `server/src/db.ts`.
- **Serialization Inconsistencies**: SQLite stores boolean flags as `0` or `1`, while web client expects `boolean`.
  - *Mitigation*: Centralize task serialization in `serializeTask` in `server/src/routes/tasks.ts` and apply to all JSON output routes.
- **Event Bubbling in UI**: Clicking the star button might inadvertently trigger the task expansion toggle if not stopped.
  - *Mitigation*: Call `e.stopPropagation()` in the button's `onClick` handler.
- **Optimistic State Consistency**:
  - *Mitigation*: Roll back only the specific updated task state on failure to avoid clobbering other concurrent updates.

## Out of scope

- Bulk starring or unstarring of multiple tasks at once.
- Star-specific filter chips or tabs in `FilterBar.tsx`.
- Manual drag-and-drop custom reordering within the pinned section.
- Star notifications, reminders, or star expiration dates.

## Open questions

- None. Secondary sorting is confirmed as `createdAt DESC` for open tasks and `completedAt DESC` for completed tasks.
