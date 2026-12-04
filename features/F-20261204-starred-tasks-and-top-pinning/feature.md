---
control_id: F-20261204-starred-tasks-and-top-pinning
team: taskslist
kind: feature
summary: Starred Tasks and Top Pinning
drafted_by: shaheenks@shaheenks.altostrat.com
approved_by: shaheenks@shaheenks.altostrat.com
approved_at: '2026-12-04T18:45:23Z'
approved_in: chat
epic: TAS-32
---

# Feature: Starred Tasks and Top Pinning

Users managing tasks in a list currently cannot highlight, favorite, or keep their most critical tasks pinned at the top of the list view. This feature introduces a persistent `starred` boolean attribute for tasks across the database, API, and web interface, allowing end users to star and unstar tasks with optimistic visual feedback in under 100 milliseconds and persistent top-ordering. This capability complements list-level prioritization to allow users to prioritize critical tasks.

High-level estimate: M (about 2 to 3 weeks for one engineer, corresponding to 13 story points across 5 user stories): driven by optimistic UI updates with rollback handling, backwards-compatible SQLite schema migrations, and list sorting across task lifecycle states.

## User stories

### Database schema migration and Task model support for starred state
As an end user, I want the tasks storage to persist a starred status with migration support, so that my favorite tasks remain saved across restarts and schema upgrades.

Story points: 2 (Non-breaking SQLite schema column addition with boot migration and type definitions; supported natively by SQLite ALTER TABLE without rewriting the table).

Acceptance criteria:
- Given an existing SQLite database, when the server starts up via `server/src/db.ts`, then the server checks `PRAGMA table_info(tasks)` and executes `ALTER TABLE tasks ADD COLUMN starred INTEGER NOT NULL DEFAULT 0 CHECK (starred IN (0, 1))` if missing.
- Given `server/src/schema.sql`, when inspected, then the `tasks` table definition includes `starred INTEGER NOT NULL DEFAULT 0 CHECK (starred IN (0, 1))`.
- Given `server/src/routes/tasks.ts`, when `TaskRow` is typed, then it includes `starred: number`.
- Given newly inserted tasks via `POST /api/lists/:listId/tasks`, when created without an explicit starred value, then `starred` defaults to `0` in SQLite.

### Task mutation and prioritized query API endpoints
As an end user, I want the tasks API to update and query tasks with starred items prioritized, so that my client receives starred tasks pinned at the top.

Story points: 3 (Updating Zod validation schema, dynamic SQL update generation with rate limiting, and query sorting with boolean serialization).

Acceptance criteria:
- Given `PATCH /api/tasks/:id` with payload `{"starred": true}`, when requested, then the database updates `starred` to `1`, updates `updatedAt`, records an audit event for `task.update` using `server/src/middleware/audit.ts`, and returns HTTP 200 with `starred: true`.
- Given `PATCH /api/tasks/:id` with payload `{"starred": "yes"}` or non-boolean types, when validated, then the server rejects the request with HTTP 400 and code `validation_error`.
- Given `GET /api/lists/:listId/tasks` for a list containing both starred and unstarred tasks, when queried, then tasks are returned ordered by `starred DESC, createdAt DESC`.
- Given any task returned by `GET /api/lists/:listId/tasks` or `PATCH /api/tasks/:id`, when serialized to JSON, then a serialization helper in `server/src/routes/tasks.ts` converts SQLite integer values `0` and `1` to boolean `false` and `true`.

### Web API client and TaskRow star toggle button
As an end user, I want an interactive star button on each task row, so that I can toggle with a single click or keyboard action whether a task is starred or unstarred.

Story points: 3 (UI component integration in `TaskRow.tsx`, accessible star toggle icons, ARIA labeling, and typed client updates).

Acceptance criteria:
- Given `web/src/api/client.ts`, when inspected, then the `Task` interface includes `starred: boolean` and `updateTask` accepts `patch: Partial<Pick<Task, "title" | "priority" | "dueDate" | "starred">>`.
- Given `onUpdate` prop signatures in `web/src/components/TaskRow.tsx` and `web/src/components/TaskList.tsx`, when typed, then they accept `starred` in the patch payload.
- Given an unstarred task row rendered in `TaskRow.tsx`, when viewed, then an outline star button is visible with `aria-label="Star <title>"`.
- Given a starred task row rendered in `TaskRow.tsx`, when viewed, then a filled star button is visible with `aria-label="Unstar <title>"`.
- Given a user navigates using keyboard Tab and Enter/Space, when focused on the star button, then the toggle action triggers without expanding or collapsing the task details row.

### Optimistic star toggle and pinned list ordering in the web UI
As an end user, I want task star toggles to reflect in under 100 milliseconds in the interface and maintain top-pinned ordering, so that task interactions are uninterrupted by network requests.

Story points: 3 (Optimistic UI state updating under 100ms in `App.tsx`, error rollback with toast notification, and list ordering preservation in `TaskList.tsx`).

Acceptance criteria:
- Given a task in the list, when the user clicks its star toggle button, then the visual star state toggles in under 100 milliseconds before backend confirmation.
- Given an optimistic star toggle that fails on the server (such as network failure or HTTP 500), when the error occurs, then `handleUpdate` in `web/src/App.tsx` restores the prior task list state and displays an error toast.
- Given the task list loaded in `web/src/components/TaskList.tsx`, when tasks are rendered into open and done sections, then starred tasks are displayed at the top of their respective section (sorted by `createdAt DESC` for open tasks, and `completedAt DESC` for completed tasks).
- Given the page is refreshed after starring a task, when tasks reload from `GET /api/lists/:listId/tasks`, then the starred tasks remain pinned at the top.

### Automated test coverage for task starring lifecycle
As an engineer, I want automated backend and frontend test suites for task starring, so that regressions in persistence, sorting, and UI toggling are prevented.

Story points: 2 (Vitest API integration tests for migration, PATCH, and GET sorting, alongside Vitest/React Testing Library tests for TaskRow toggle).

Acceptance criteria:
- Given integration tests in `server/tests/tasks.test.ts`, when executed via `npm test`, then tests verify `PATCH /api/tasks/:id` accepts `{ starred: true }` / `{ starred: false }`, rejects invalid types with HTTP 400, and returns boolean `starred`.
- Given integration tests in `server/tests/tasks.test.ts`, when executed, then tests verify `GET /api/lists/:listId/tasks` returns starred tasks before unstarred tasks.
- Given component tests in `web/tests/TaskRow.test.tsx`, when executed via `npm test`, then tests verify the star button renders appropriate filled/unfilled states and accessible labels.
- Given component tests in `web/tests/TaskRow.test.tsx`, when the star button is clicked or activated via keyboard, then tests verify the update callback is invoked with `{ starred: !current }` without triggering task expansion.

## Jira
- Epic: [TAS-10: Task Prioritization and Organization](https://shaheenks.atlassian.net/browse/TAS-10)
- Extends open feature: none
- Possible duplicate stories: none

## Out of scope
- Bulk-starring or unstarring of multiple tasks at once.
- Star-specific reminders, notifications, or dedicated filter chips.
- Manual drag-and-drop custom ordering within the pinned section.

## Open questions
- None (secondary sorting confirmed as `createdAt DESC` for open tasks and `completedAt DESC` for done tasks).

## Sources
- [server/src/schema.sql](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/server/src/schema.sql)
- [server/src/db.ts](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/server/src/db.ts)
- [server/src/routes/tasks.ts](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/server/src/routes/tasks.ts)
- [web/src/api/client.ts](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/web/src/api/client.ts)
- [web/src/components/TaskRow.tsx](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/web/src/components/TaskRow.tsx)
- [web/src/components/TaskList.tsx](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/web/src/components/TaskList.tsx)
- [web/src/App.tsx](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/web/src/App.tsx)
- [server/tests/tasks.test.ts](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/server/tests/tasks.test.ts)
- web/tests/TaskRow.test.tsx (new file)

Knowledge tags: tasklist
