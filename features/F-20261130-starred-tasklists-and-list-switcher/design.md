---
control_id: F-20261130-starred-tasklists-and-list-switcher
kind: design
team: taskslist
drafted_by: shaheenks@shaheenks.altostrat.com
previous:
  path: features/F-20261130-starred-tasklists-and-list-switcher/feature.md
  commit: ac96efe8f175fd3660732a3947e9477cc7665fe0
jira:
- TAS-24
approved_by: shaheenks@shaheenks.altostrat.com
approved_at: '2026-11-30T10:25:21Z'
approved_in: chat
---

# TAS-24: Starred Tasklists and List Switcher

| | |
|---|---|
| Feature | TAS-24 |
| Stories | TAS-25, TAS-26, TAS-27, TAS-28, TAS-29, TAS-30, TAS-31 |
| Target repositories | agentic-sdlc-demo/app-source |
| Status | Draft |

## Context

The Tasklist web application currently hardcodes client views to a single default list ("My Tasks") fetched on application load via `getDefaultList()` in `web/src/App.tsx`. The underlying SQLite schema in `server/src/schema.sql` defines `lists` with only `id`, `name`, `createdAt`, and `updatedAt`. Although users can have multiple task lists created in the database, the server only exposes `GET /api/lists` (sorted strictly by `createdAt ASC`) and `POST /api/lists`, with no update route, no prioritization metadata, and no frontend interface for navigating or switching active lists.

TAS-24 introduces list starring and active list switching. Users can favorite lists to pin them to the top of list queries and switch between lists using a dropdown selector in the header. Active list selection is maintained across browser reloads via `localStorage`.

## Goals

- Idempotently extend the SQLite `lists` table with a `starred` column and composite index without data loss or startup failure.
- Expose a `PATCH /api/lists/:id` endpoint protected by rate limiting (60 req/min per IP), validated with strict Zod schemas, audited via structured `audit("list.update", listId)` logging, and returning serialized boolean flags.
- Update `GET /api/lists` to return lists prioritized by `starred DESC, createdAt ASC` with integer-to-boolean serialization.
- Expand `web/src/api/client.ts` to expose typed list methods (`List` interface, `getLists`, `updateList`).
- Refactor `web/src/App.tsx` state management to support active list selection, dynamic task reloading, decoupled list vs task fetching, and `localStorage` persistence falling back to the first available list when a saved list ID is missing or invalid.
- Build an accessible header list switcher (`ListSwitcher`) dropdown adhering to WAI-ARIA listbox patterns with visual grouping for pinned starred lists.
- Implement an active list star toggle button (`ListStarToggle`) with optimistic visual feedback (<100ms), debouncing against rapid clicks, and automatic error rollback.
- Provide test coverage across backend integration (Supertest/Vitest), component unit tests (React Testing Library/Vitest), and end-to-end user workflows (Playwright).

## Non-goals

- Starring or prioritizing individual tasks within a list (tracked separately in TAS-11).
- Drag-and-drop manual reordering of tasklists.
- Deleting or archiving lists.
- Multi-user collaboration, list permissions, or access control lists.

## Design

### Components

#### 1. Database and Migration (`server/src/db.ts` & `server/src/schema.sql`)
- Update `server/src/schema.sql` to include `starred INTEGER NOT NULL DEFAULT 0 CHECK (starred IN (0, 1))` in the base `lists` table definition for new databases.
- Update `server/src/db.ts` to execute programmatic migration checks **before** running any index creation:
  - Check SQLite metadata via `PRAGMA table_info(lists)`.
  - If the `starred` column is missing, run `ALTER TABLE lists ADD COLUMN starred INTEGER NOT NULL DEFAULT 0` (note: SQLite `ALTER TABLE ADD COLUMN` does not support adding check constraints post-creation; data integrity is enforced via Zod validation and query parameter binding).
  - Idempotently create the index: `CREATE INDEX IF NOT EXISTS idx_lists_starred_createdAt ON lists(starred DESC, createdAt ASC)`.

#### 2. Lists Router (`server/src/routes/lists.ts`)
- `GET /api/lists`: Update the query to `SELECT * FROM lists ORDER BY starred DESC, createdAt ASC LIMIT ? OFFSET ?`. Map database rows through `serializeList` ensuring `starred: Boolean(row.starred)`.
- `POST /api/lists`: Include `starred = 0` during insert and return serialized `starred: false` with HTTP 201.
- `PATCH /api/lists/:id`: Add route with `rateLimit` (60 req/min) and `validateBody(patchListSchema)`. Validates input, updates `starred` and `updatedAt`, logs audit event `audit("list.update", req.params.id)`, and returns the serialized list.

#### 3. Frontend API Client (`web/src/api/client.ts`)
- Define `List` interface with `id`, `name`, `starred`, `createdAt`, `updatedAt`.
- Add `getLists()` returning `Promise<{ items: List[]; total: number }>`.
- Add `updateList(id: string, patch: { starred: boolean })` returning `Promise<List>`.
- Maintain `getDefaultList()` for backward compatibility: calls `getLists()` and returns `items[0]` if present, or throws `ApiError("not_found", "No lists available")`.

#### 4. Header List Switcher (`web/src/components/ListSwitcher.tsx`)
- Render an accessible dropdown trigger displaying the currently active list name and an expand indicator.
- When open, render options grouped into "Starred" (pinned at top with `role="group"` and `aria-label="Starred Lists"`) and "All Lists" (or chronological by `createdAt ASC` if no lists are starred).
- Implement ARIA combobox/listbox semantics: `role="combobox"`, `aria-haspopup="listbox"`, `aria-expanded`, options with `role="option"`, and keyboard handlers (`ArrowUp`, `ArrowDown`, `Enter`, `Escape`, `Tab`).

#### 5. Header Star Toggle (`web/src/components/ListStarToggle.tsx`)
- Render a button adjacent to the list switcher.
- Displays an outline star icon with `aria-label="Star <list name>"` when unstarred, or a filled star icon with `aria-label="Unstar <list name>"` when starred.
- Accepts `onToggle: (id: string, nextStarred: boolean) => Promise<void>` and disables during in-flight requests to prevent race conditions.

#### 6. Application State Orchestrator (`web/src/App.tsx`)
- State additions:
  - `lists: List[]`
  - `activeListId: string | null`
  - `listsLoading: boolean`
- Decoupled fetching:
  - `fetchLists`: Called once on mount. Resolves `activeListId` from `localStorage.getItem("tasklist:activeListId")` if that ID exists in `lists`. If missing or invalid, falls back to `lists[0]?.id ?? null`.
  - `fetchTasks`: Called whenever `activeListId` or `filters` change.
- State transitions:
  - Switch List: Update `activeListId`, store in `localStorage`, and fetch tasks for the new list.
  - Toggle Star: Apply optimistic update to `lists` state immediately (<100ms). Invoke `updateList()`. On failure, roll back to prior state and trigger `showToast("Couldn't update list starred status")`.

---

### Interfaces

#### Server HTTP API

##### `GET /api/lists`
- **Description:** Retrieve paginated lists ordered by starred status descending, then creation date ascending.
- **Request Parameters:**
  - `limit` (query integer, optional, default 50, clamp 1–200)
  - `offset` (query integer, optional, default 0, min 0)
- **Response 200 OK:**
  ```json
  {
    "items": [
      {
        "id": "c1f10c5a-2e40-4f51-871d-5bfa269d0458",
        "name": "Groceries",
        "starred": true,
        "createdAt": "2026-03-30T10:00:00.000Z",
        "updatedAt": "2026-03-30T10:15:00.000Z"
      },
      {
        "id": "e2e8e3c1-7f99-49ba-9a99-b1dca5ff72d4",
        "name": "My Tasks",
        "starred": false,
        "createdAt": "2026-03-30T09:00:00.000Z",
        "updatedAt": "2026-03-30T09:00:00.000Z"
      }
    ],
    "total": 2
  }
  ```

##### `POST /api/lists`
- **Description:** Create a new list. Defaults `starred` to `false`.
- **Request Headers:** `Content-Type: application/json`
- **Request Body (Zod: `createListSchema`):**
  ```json
  {
    "name": "Project Roadmap"
  }
  ```
- **Response 201 Created:**
  - **Header:** `Location: /api/lists/:id`
  - **Body:**
    ```json
    {
      "id": "a93bc451-b0e2-411a-8ff6-4fa2c6596e70",
      "name": "Project Roadmap",
      "starred": false,
      "createdAt": "2026-03-30T11:00:00.000Z",
      "updatedAt": "2026-03-30T11:00:00.000Z"
    }
    ```

##### `PATCH /api/lists/:id`
- **Description:** Update list fields (starred state).
- **Request Headers:** `Content-Type: application/json`
- **Request Body (Zod: `patchListSchema`):**
  ```json
  {
    "starred": true
  }
  ```
- **Validation Schema:**
  ```ts
  const patchListSchema = z.object({
    starred: z.boolean(),
  }).strict();
  ```
- **Response 200 OK:**
  ```json
  {
    "id": "a93bc451-b0e2-411a-8ff6-4fa2c6596e70",
    "name": "Project Roadmap",
    "starred": true,
    "createdAt": "2026-03-30T11:00:00.000Z",
    "updatedAt": "2026-03-30T11:05:00.000Z"
  }
  ```
- **Error Responses:**
  - `400 Bad Request` (`validation_error`): Non-boolean payload or unexpected fields:
    ```json
    {
      "error": {
        "code": "validation_error",
        "message": "Expected boolean, received string"
      }
    }
    ```
  - `404 Not Found` (`not_found`):
    ```json
    {
      "error": {
        "code": "not_found",
        "message": "List not found"
      }
    }
    ```
  - `429 Too Many Requests` (`rate_limited`): Exceeded 60 requests per minute per IP.

---

#### Client TypeScript Interfaces (`web/src/api/client.ts`)

```ts
export interface List {
  id: string;
  name: string;
  starred: boolean;
  createdAt: string;
  updatedAt: string;
}

export async function getLists(): Promise<{ items: List[]; total: number }>;
export async function updateList(id: string, patch: { starred: boolean }): Promise<List>;
export async function getDefaultList(): Promise<List>;
```

#### React Component Signatures

```tsx
// web/src/components/ListSwitcher.tsx
export interface ListSwitcherProps {
  lists: List[];
  activeListId: string | null;
  onSelectList: (id: string) => void;
  disabled?: boolean;
}
export function ListSwitcher(props: ListSwitcherProps): JSX.Element;

// web/src/components/ListStarToggle.tsx
export interface ListStarToggleProps {
  list: List;
  onToggle: (id: string, nextStarred: boolean) => Promise<void>;
  disabled?: boolean;
}
export function ListStarToggle(props: ListStarToggleProps): JSX.Element;
```

---

### Data

#### Schema Definitions (`server/src/schema.sql`)
```sql
CREATE TABLE IF NOT EXISTS lists (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  starred INTEGER NOT NULL DEFAULT 0 CHECK (starred IN (0, 1)),
  createdAt TEXT NOT NULL,
  updatedAt TEXT NOT NULL
);
```

#### Boot Migration Logic (`server/src/db.ts`)
```ts
export function migrateListsSchema(): void {
  const table = db.prepare("SELECT name FROM sqlite_master WHERE type='table' AND name='lists'").get();
  if (table) {
    const tableCols = db.prepare("PRAGMA table_info(lists)").all() as { name: string }[];
    const hasStarred = tableCols.some((col) => col.name === "starred");
    if (!hasStarred) {
      db.prepare("ALTER TABLE lists ADD COLUMN starred INTEGER NOT NULL DEFAULT 0").run();
    }
  }
  db.prepare("CREATE INDEX IF NOT EXISTS idx_lists_starred_createdAt ON lists(starred DESC, createdAt ASC)").run();
}
```

#### Serialization Helper (`server/src/routes/lists.ts`)
```ts
export interface ListRow {
  id: string;
  name: string;
  starred: number;
  createdAt: string;
  updatedAt: string;
}

export interface SerializedList {
  id: string;
  name: string;
  starred: boolean;
  createdAt: string;
  updatedAt: string;
}

export function serializeList(row: ListRow): SerializedList {
  return {
    ...row,
    starred: Boolean(row.starred),
  };
}
```

#### Client Storage Schema
- Key: `"tasklist:activeListId"`
- Type: `string` (UUID)
- Fallback: First list returned from `getLists()`.

---

### Flows

#### 1. Initial Load and List Resolution Flow
```
User -> Browser -> App.tsx (mount)
App -> fetchLists() -> getLists() -> GET /api/lists
GET /api/lists -> Server -> Database (SELECT * ORDER BY starred DESC, createdAt ASC)
Server -> App: { items: List[], total: number }
App -> localStorage.getItem("tasklist:activeListId")
  - If stored ID exists in items: activeId = storedId
  - If stored ID missing/invalid and items.length > 0: activeId = items[0].id -> localStorage.setItem(activeId)
  - If items is empty: activeId = null
App -> listTasks(activeId, filters) -> GET /api/lists/:id/tasks
App -> Render header (ListSwitcher with activeId, ListStarToggle) + TaskList
```

#### 2. Switching Active List Flow
```
User -> Clicks ListSwitcher dropdown trigger
ListSwitcher -> Displays dropdown listbox (Starred pinned on top)
User -> Selects target list (clicks or keyboard Enter)
ListSwitcher -> onSelectList(selectedListId)
App -> setListId(selectedListId)
App -> localStorage.setItem("tasklist:activeListId", selectedListId)
App -> listTasks(selectedListId, filters) -> Update tasks state
```

#### 3. Star Toggle with Optimistic UI & Reversal Flow
```
User -> Clicks ListStarToggle button
ListStarToggle -> Invokes onToggle(activeListId, !currentStarred)
App -> Optimistically updates local `lists` state (under 100ms)
App -> updateList(activeListId, { starred: !currentStarred }) -> PATCH /api/lists/:id
  Success:
    Server returns 200 with updated list
    Audit log recorded: audit("list.update", listId)
    App reconciles `lists` state with server record
  Failure:
    Server returns error or network fails
    App reverts local `lists` state to original value
    App calls showToast("Couldn't update list starred status")
```

---

## Alternatives considered

1. **Client-only starred persistence via `localStorage`:**
   - *Considered:* Storing an array of starred list IDs in `localStorage`.
   - *Rejected:* Starred states would not synchronize across devices or sessions. Server-side prioritized list retrieval (`GET /api/lists`) would be impossible without sending client preferences on every request.
2. **Native HTML `<select>` element for list switching:**
   - *Considered:* Using `<select>` with `<optgroup label="Starred">`.
   - *Rejected:* Native `<select>` elements provide inconsistent styling across browsers, prevent custom star icons inside options, and lack responsive dropdown interaction required for desktop and mobile viewports.
3. **Full page navigation (`window.location.search`) on list switch:**
   - *Considered:* Updating query parameters (e.g. `?listId=...`) triggering a page load.
   - *Rejected:* Full reloads degrade UX by discarding local UI state (such as filter bar selections) and add unnecessary round-trip latency compared to client-side state switching.

---

## Security and privacy

- **Rate Limiting:** `PATCH /api/lists/:id` uses `rateLimit` middleware (enforcing a maximum of 60 requests per minute per IP), preventing denial-of-service and state-flipping attacks.
- **Strict Payload Validation:** Uses Zod `.strict()` schema to strip and reject unauthorized or unmodeled attributes, guarding against mass-assignment vulnerabilities.
- **SQL Injection Prevention:** All SQL queries in `server/src/routes/lists.ts` and `server/src/db.ts` use parameterized statements (`?` parameters with `better-sqlite3`).
- **Audit Logging:** Every list mutation logs an entry via `audit("list.update", listId)` from `server/src/middleware/audit.ts` recording the mutated resource ID and timestamp.
- **XSS Mitigation:** List names in `ListSwitcher` are rendered through standard React JSX string interpolation, escaping HTML special characters.

---

## Test approach

### 1. Backend Integration Tests (`server/tests/lists.test.ts`)
- **Schema Migration:** Verify database starts without errors with existing data and `starred` column defaults to `0`.
- **Query Sorting:** Create multiple lists, star a subset, and assert `GET /api/lists` returns starred items before unstarred items, maintaining `createdAt ASC` secondary ordering.
- **Boolean Serialization:** Verify `GET /api/lists`, `POST /api/lists`, and `PATCH /api/lists/:id` serialize `starred` as a JavaScript boolean (`true`/`false`) rather than `1`/`0`.
- **PATCH Validation & Error Handling:**
  - Valid payload `{"starred": true}` returns HTTP 200 with updated `updatedAt`.
  - Non-boolean payload `{"starred": "yes"}` returns HTTP 400 with code `validation_error`.
  - Unknown fields `{"starred": true, "extra": 123}` return HTTP 400 with code `validation_error`.
  - Non-existent list ID returns HTTP 404 with code `not_found`.
- **Rate Limiting:** Exceeding 60 requests per minute returns HTTP 429 with error code `rate_limited`.
- **Audit Logging:** Verify that successful `PATCH` requests generate an audit log record for `list.update`.

### 2. Frontend Component Unit & Integration Tests
- **`ListSwitcher.test.tsx`:**
  - Renders active list name.
  - Groups starred lists at the top under a "Starred" section with `role="group"` and `aria-label="Starred Lists"` when starred lists exist.
  - Presents lists chronologically by `createdAt ASC` when zero lists are starred.
  - Supports keyboard navigation: `ArrowDown`/`ArrowUp` navigation, `Enter`/`Space` selection, `Escape` closing.
  - Validates ARIA attributes (`role="combobox"`, `aria-expanded`, `role="listbox"`, `role="option"`).
- **`ListStarToggle.test.tsx`:**
  - Renders outline star icon with `aria-label="Star <list name>"` for unstarred lists.
  - Renders filled star icon with `aria-label="Unstar <list name>"` for starred lists.
  - Disables button and ignores clicks when `disabled` prop is true.
  - Fires `onToggle` callback with correct ID and inverted boolean.
- **`App.test.tsx`:**
  - Validates optimistic star state update within 100ms.
  - Validates error rollback and `showToast` notification on network failure.
  - Validates error state and retry button when list fetching fails.

### 3. End-to-End Tests (`web/e2e/tasklist.spec.ts`)
- Exercise full lifecycle using Playwright:
  1. Load app, verify default list is selected.
  2. Click star toggle button, verify star icon fills immediately.
  3. Open list switcher dropdown, verify active list appears under pinned starred section.
  4. Select a different list, verify tasks for the new list load and active list name updates.
  5. Reload page, verify selected list and starred status persist from `localStorage` and backend.

---

## Rollout and operations

- **Zero-Downtime Migration:** Migration runs automatically in `server/src/db.ts` upon container start. SQLite column additions via `ALTER TABLE ADD COLUMN` with constant default values are instantaneous metadata operations in SQLite.
- **Backward Compatibility:** `GET /api/lists` responses retain existing fields (`id`, `name`, `createdAt`, `updatedAt`) while adding `starred`. Existing API consumers are unaffected. `getDefaultList()` is retained.
- **Telemetry & Monitoring:** Request durations and error rates for `PATCH /api/lists/:id` are automatically captured by `recordRequest` middleware in `server/src/metrics.ts`.

---

## Risks

| Risk | Impact | Likelihood | Mitigation |
|---|---|---|---|
| Rapid clicking on star toggle causing out-of-order state updates | Medium | Medium | Disable the toggle button while a mutation is in flight. Reconcile with latest server response on completion. |
| Corrupt or deleted active list ID in client `localStorage` | Low | Low | State initializer checks if `localStorage` ID exists in fetched lists; falls back to `items[0]?.id ?? null` if not found. |
| SQLite locking during concurrent startup | Low | Low | `WAL` mode is enabled; migrations are executed sequentially in synchronous initialization before accepting HTTP traffic. |

---

## Open questions

*No open questions. All design choices (default star state as `false`, chronological fallback when no lists are starred, and `localStorage` persistence) have been settled.*

---

## Story coverage

| Story | Sections |
|---|---|
| TAS-25 | Design > Components, Design > Data, Rollout and operations, Test approach |
| TAS-26 | Design > Components, Design > Interfaces, Security and privacy, Test approach |
| TAS-27 | Design > Interfaces, Design > Data, Test approach |
| TAS-28 | Design > Components, Design > Interfaces, Design > Flows, Test approach |
| TAS-29 | Design > Components, Design > Interfaces, Design > Flows, Test approach |
| TAS-30 | Design > Components, Design > Interfaces, Design > Flows, Test approach |
| TAS-31 | Test approach |

---

## Sources

- [server/src/schema.sql](https://github.com/agentic-sdlc-demo/app-source/blob/main/server/src/schema.sql)
- [server/src/db.ts](https://github.com/agentic-sdlc-demo/app-source/blob/main/server/src/db.ts)
- [server/src/routes/lists.ts](https://github.com/agentic-sdlc-demo/app-source/blob/main/server/src/routes/lists.ts)
- [server/src/routes/tasks.ts](https://github.com/agentic-sdlc-demo/app-source/blob/main/server/src/routes/tasks.ts)
- [server/src/middleware/rateLimit.ts](https://github.com/agentic-sdlc-demo/app-source/blob/main/server/src/middleware/rateLimit.ts)
- [server/src/middleware/audit.ts](https://github.com/agentic-sdlc-demo/app-source/blob/main/server/src/middleware/audit.ts)
- [server/src/metrics.ts](https://github.com/agentic-sdlc-demo/app-source/blob/main/server/src/metrics.ts)
- [server/src/app.ts](https://github.com/agentic-sdlc-demo/app-source/blob/main/server/src/app.ts)
- [web/src/api/client.ts](https://github.com/agentic-sdlc-demo/app-source/blob/main/web/src/api/client.ts)
- [web/src/App.tsx](https://github.com/agentic-sdlc-demo/app-source/blob/main/web/src/App.tsx)
- [server/tests/lists.test.ts](https://github.com/agentic-sdlc-demo/app-source/blob/main/server/tests/lists.test.ts)
- [web/e2e/tasklist.spec.ts](https://github.com/agentic-sdlc-demo/app-source/blob/main/web/e2e/tasklist.spec.ts)
- [plan.md](https://github.com/agentic-sdlc-demo/app-source/blob/main/plan.md)
