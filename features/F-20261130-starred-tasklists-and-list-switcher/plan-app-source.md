---
control_id: F-20261130-starred-tasklists-and-list-switcher
kind: plan-app-source
repo: agentic-sdlc-demo/app-source
team: taskslist
drafted_by: shaheenks@shaheenks.altostrat.com
previous:
  path: features/F-20261130-starred-tasklists-and-list-switcher/design.md
  commit: bc47341c28307c1df55acbc34dcbb504da32c997
jira:
- TAS-24
- TAS-25
- TAS-26
- TAS-27
- TAS-28
- TAS-29
- TAS-30
- TAS-31
approved_by: shaheenks@shaheenks.altostrat.com
approved_at: '2026-11-30T12:15:32Z'
approved_in: chat
---

# TAS-24: plan for agentic-sdlc-demo/app-source

| | |
|---|---|
| Design | features/F-20261130-starred-tasklists-and-list-switcher/design.md |
| Stories | TAS-25 (2 pts), TAS-26 (3 pts), TAS-27 (2 pts), TAS-28 (3 pts), TAS-29 (3 pts), TAS-30 (3 pts), TAS-31 (3 pts) — Total: 19 pts |
| Repository | agentic-sdlc-demo/app-source (changes on agentic-sdlc/feature/F-20261130-starred-tasklists-and-list-switcher) |

## Summary

Add database migration and persistence for starred tasklists, expose list mutation and prioritized retrieval APIs, extend the web API client, and implement an accessible header list switcher and star toggle with optimistic UI updates, `localStorage` active list persistence, and comprehensive test coverage.

## Changes

| File | Change | Story |
|---|---|---|
| `server/src/schema.sql` | Modify: Add `starred INTEGER NOT NULL DEFAULT 0 CHECK (starred IN (0, 1))` to `lists` table definition | TAS-25 |
| `server/src/db.ts` | New: `migrateListsSchema(): void` to inspect `PRAGMA table_info(lists)`, execute `ALTER TABLE lists ADD COLUMN starred INTEGER NOT NULL DEFAULT 0` if missing, and create index `idx_lists_starred_createdAt`; call during boot before seeding | TAS-25 |
| `server/src/routes/lists.ts` | New: `ListRow`, `SerializedList`, `serializeList(row: ListRow): SerializedList`, `patchListSchema = z.object({ starred: z.boolean() }).strict()`, and `PATCH /lists/:id` route handler with `rateLimit`, `validateBody`, and `audit("list.update", req.params.id)` | TAS-26 |
| `server/src/routes/lists.ts` | Modify: Update `GET /lists` query to order by `starred DESC, createdAt ASC` and serialize rows with `serializeList`; update `POST /lists` to include `starred = 0` and return serialized boolean | TAS-27 |
| `web/src/api/client.ts` | Modify: Add `starred: boolean` to `List` interface; export `getLists(): Promise<{ items: List[]; total: number }>`; export `updateList(id: string, patch: { starred: boolean }): Promise<List>`; update `getDefaultList(): Promise<List>` to use `getLists()` | TAS-28 |
| `web/src/components/ListSwitcher.tsx` | New: Accessible dropdown component with trigger, listbox popup, pinned "Starred" grouping (`role="group"`), chronological unstarred listing, and keyboard navigation (`ArrowUp`, `ArrowDown`, `Enter`, `Escape`, `Tab`): `ListSwitcher(props: ListSwitcherProps): JSX.Element` | TAS-29 |
| `web/src/components/ListStarToggle.tsx` | New: Header toggle button rendering filled/outline star icons with `aria-label="Star <name>"` / `aria-label="Unstar <name>"` and disable state during in-flight mutations: `ListStarToggle(props: ListStarToggleProps): JSX.Element` | TAS-30 |
| `web/src/styles.css` | Modify: Add CSS styles for header layout, list switcher trigger, dropdown listbox, option items, star badge/icons, and star toggle button | TAS-29, TAS-30 |
| `web/src/App.tsx` | Modify: Refactor state to store `lists`, `activeListId`, and `listsLoading`; replace static `<h1>Tasks</h1>` with `<header className="app-header">` containing `ListSwitcher` and `ListStarToggle`; decoupled `fetchLists` (restores from `localStorage` key `"tasklist:activeListId"` with fallback to `getDefaultList()`) and `fetchTasks`; optimistic star toggling with rollback on failure | TAS-28, TAS-29, TAS-30 |
| `server/tests/lists.test.ts` | Modify: Add Supertest integration tests for schema migration default `starred: false`, `GET /api/lists` prioritization and boolean serialization, `PATCH /api/lists/:id` validation, 404, rate limiting, and audit logging | TAS-31 |
| `web/tests/ListSwitcher.test.tsx` | New: Vitest + Testing Library tests asserting active list display, starred list pinning, chronological fallback, ARIA attributes, keyboard navigation, and disabled prop handling | TAS-31 |
| `web/tests/ListStarToggle.test.tsx` | New: Vitest + Testing Library tests asserting outline/filled star states, accessibility labels, click handler dispatch, and disabled state | TAS-31 |
| `web/tests/App.test.tsx` | New: Vitest + Testing Library tests verifying initial list loading, active list switching, optimistic star toggle, error rollback, and retry on fetch failure | TAS-31 |
| `web/e2e/tasklist.spec.ts` | Modify: Add Playwright end-to-end test verifying list starring, switcher pinning, switching active list with task reloading, and persistence across browser reload | TAS-31 |

## Order of work

1. **Database schema and migration (`server/src/schema.sql`, `server/src/db.ts`)**
   - Update `server/src/schema.sql` with `starred INTEGER NOT NULL DEFAULT 0 CHECK (starred IN (0, 1))`.
   - Implement `migrateListsSchema()` in `server/src/db.ts` checking `PRAGMA table_info(lists)`, adding column via `ALTER TABLE` if absent, and creating composite index `idx_lists_starred_createdAt ON lists(starred DESC, createdAt ASC)`.
   - Execute `migrateListsSchema()` prior to seeding in `server/src/db.ts`.

2. **Server routes and serialization (`server/src/routes/lists.ts`)**
   - Define `ListRow`, `SerializedList`, and `serializeList(row: ListRow): SerializedList`.
   - Update `GET /lists` query to `SELECT * FROM lists ORDER BY starred DESC, createdAt ASC LIMIT ? OFFSET ?` and serialize items.
   - Update `POST /lists` to insert `starred = 0` and return serialized boolean `starred: false`.
   - Add `patchListSchema` with strict Zod validation (`{ starred: z.boolean() }`).
   - Implement `PATCH /lists/:id` with `rateLimit` (60 req/min), `validateBody(patchListSchema)`, timestamp update, `audit("list.update", req.params.id)`, and standard 404/400 handling.

3. **Backend integration tests (`server/tests/lists.test.ts`)**
   - Test default `starred: false` on list creation.
   - Test `GET /api/lists` sorting (starred first, then `createdAt ASC`) and boolean serialization.
   - Test `PATCH /api/lists/:id` for valid boolean update, invalid payload (400 `validation_error`), missing list (404 `not_found`), rate limiting, and audit logging.

4. **Frontend API client (`web/src/api/client.ts`)**
   - Export typed `List` interface with boolean `starred`.
   - Implement `getLists(): Promise<{ items: List[]; total: number }>`.
   - Implement `updateList(id: string, patch: { starred: boolean }): Promise<List>`.
   - Update `getDefaultList(): Promise<List>` to fetch via `getLists()`.

5. **UI components and styles (`web/src/components/`, `web/src/styles.css`)**
   - Implement `web/src/components/ListSwitcher.tsx` with ARIA combobox/listbox attributes, pinned "Starred" section, unstarred section, keyboard navigation (`ArrowDown`, `ArrowUp`, `Enter`, `Escape`, `Tab`), and disabled prop handling.
   - Implement `web/src/components/ListStarToggle.tsx` with outline and filled star icons, accessible labels (`Star <name>` / `Unstar <name>`), and disabled handling.
   - Add styling rules in `web/src/styles.css` for header alignment, switcher dropdown, and star toggle.

6. **Application state orchestration (`web/src/App.tsx`)**
   - Add state for `lists: List[]`, `activeListId: string | null`, and `listsLoading: boolean`.
   - Implement `fetchLists` on mount: load lists, resolve active list ID from `localStorage.getItem("tasklist:activeListId")` if valid, otherwise fallback to `getDefaultList()`, and save selection.
   - Hook `fetchTasks` to run when `activeListId` or `filters` change.
   - Replace static `<h1>Tasks</h1>` with header containing `ListSwitcher` and `ListStarToggle`.
   - Implement `handleStarToggle`: optimistic state update (<100ms), dispatch `updateList`, reconcile on success, rollback and `showToast("Couldn't update list starred status")` on error.

7. **Frontend unit and component tests (`web/tests/`)**
   - Implement `web/tests/ListSwitcher.test.tsx` verifying grouping, keyboard selection, ARIA roles, and disabled prop.
   - Implement `web/tests/ListStarToggle.test.tsx` verifying visual states, accessible naming, and click dispatch.
   - Implement `web/tests/App.test.tsx` verifying multi-list loading, switching, optimistic star toggle, and rollback.

8. **End-to-end test verification (`web/e2e/tasklist.spec.ts`)**
   - Add Playwright E2E scenario covering starring a list, verifying switcher pinning, switching active list, adding tasks to the selected list, and reloading to verify persistence.

## Tests

- `server/tests/lists.test.ts`:
  - `TAS-25`: Database initialization verifies `lists` table contains `starred` column defaulting to `0` for pre-existing and new rows.
  - `TAS-26`: `PATCH /api/lists/:id` updates `starred` to `true`/`false`, updates `updatedAt`, generates `list.update` audit log, rejects non-boolean or unknown properties with 400 `validation_error`, and returns 404 `not_found` for non-existent IDs.
  - `TAS-27`: `GET /api/lists` returns starred lists before unstarred lists sorted secondarily by `createdAt ASC`; returns `starred` as JavaScript booleans across GET, POST, and PATCH endpoints.
- `web/tests/ListSwitcher.test.tsx`:
  - `TAS-29`: Displays active list name in trigger button; groups starred lists under a pinned "Starred" section (`role="group"`) when starred lists exist; renders chronologically when no lists are starred.
  - `TAS-29`: Interacting via keyboard (`ArrowDown`, `ArrowUp`, `Enter`, `Escape`) manages focus and updates selection; verifies ARIA attributes (`role="combobox"`, `aria-haspopup="listbox"`, `aria-expanded`); verifies disabled prop ignores interactions.
- `web/tests/ListStarToggle.test.tsx`:
  - `TAS-30`: Displays outline star with `aria-label="Star <name>"` when unstarred, filled star with `aria-label="Unstar <name>"` when starred; dispatches `onToggle` with inverted boolean; disables during in-flight requests.
- `web/tests/App.test.tsx`:
  - `TAS-28`: Loads lists on mount, resolves active list from `localStorage` or falls back to `getDefaultList()`, fetches tasks for the active list, and renders error state with retry on failure.
  - `TAS-30`: Optimistically toggles active list star state immediately; rolls back local state and displays error toast if `updateList` rejects.
- `web/e2e/tasklist.spec.ts`:
  - `TAS-31`: End-to-end workflow navigating lists, toggling list star status, confirming pinning in `ListSwitcher`, switching active list to see distinct tasks, and reloading browser to confirm `localStorage` active list persistence.

## Rollout and rollback plan

- **Rollout**:
  - Container deployment runs `migrateListsSchema()` in `server/src/db.ts` upon startup.
  - SQLite column additions via `ALTER TABLE ADD COLUMN` with a default value are instantaneous metadata updates.
  - Backward compatibility is maintained: `getDefaultList()` remains functional.
- **Rollback**:
  - If server code is rolled back, existing code executing `SELECT * FROM lists` safely ignores the extra `starred` column.
  - The index `idx_lists_starred_createdAt` can remain without affecting legacy queries.
  - On the client side, if rolled back, any stored `"tasklist:activeListId"` in `localStorage` is simply ignored by older bundle versions.

## Risks

| Risk | Impact | Likelihood | Mitigation |
|---|---|---|---|
| Concurrent star clicks causing race conditions or out-of-order updates | Medium | Medium | Disable the star toggle button while request is in flight and reconcile state with server response. |
| Incompatible `ALTER TABLE` in SQLite versions lacking check constraint support on add column | Low | Low | Column is added with `INTEGER NOT NULL DEFAULT 0`; check constraints and type safety are enforced via Zod schema validation in route handlers. |
| Invalid or deleted active list ID stored in client `localStorage` | Low | Low | State initializer validates stored ID against fetched list IDs; falls back to `getDefaultList()` if not found. |

## Out of scope

- Starring individual tasks (tracked in TAS-11).
- Manual drag-and-drop reordering of tasklists.
- Deleting lists or list archiving.
- Multi-user list permissions and sharing.

## Open questions

None. All requirements, interface contracts, and design choices are specified.
