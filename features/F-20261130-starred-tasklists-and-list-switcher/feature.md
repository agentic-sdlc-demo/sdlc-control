---
control_id: F-20261130-starred-tasklists-and-list-switcher
team: taskslist
kind: feature
summary: Starred Tasklists and List Switcher
drafted_by: shaheenks@shaheenks.altostrat.com
approved_by: shaheenks@shaheenks.altostrat.com
approved_at: '2026-11-30T09:49:06Z'
approved_in: chat
---

# Feature: Starred Tasklists and List Switcher

The Tasklist web application currently hardcodes the view to a single default list ("My Tasks") with no user interface to navigate or switch between multiple lists. Users managing personal, work, or backlog tasks across different lists lack the ability to prioritize frequently accessed tasklists or jump directly between them. This feature introduces a header list switcher dropdown, list starring controls, and full-stack persistence so users can favorite key lists, pin them to the top of the selector, and switch active lists directly from the header dropdown. Derived from the brief: Starred Tasklists and List Switcher.

High-level estimate: M (about 2 to 3 weeks for one fullstack engineer): Driven by cross-cutting UI state refactoring in App.tsx to support active list switching, idempotent SQLite schema migration, and end-to-end Playwright workflow verification.

## User stories

### Database schema migration and List model support for starred state
As an End user, I want the lists table to support and persist a starred status with efficient indexing, so that my favorite lists are preserved across application restarts and fast to query.

Story points: 2 (SQLite ALTER TABLE migration and PRAGMA table_info check)

Acceptance criteria:
- Given an existing SQLite database initialized from `server/src/schema.sql`, when migration runs at boot in `server/src/db.ts`, then the `lists` table includes a `starred` column defined as `INTEGER NOT NULL DEFAULT 0 CHECK (starred IN (0, 1))`.
- Given an existing database without the `starred` column, when the server starts up, then `PRAGMA table_info(lists)` detects the missing column and idempotently adds it without data loss.
- Given existing lists in SQLite prior to migration, when queried, then all existing records have `starred` defaulted to `0`.
- Given a newly created list via `POST /api/lists`, when created, then it defaults to `starred: false` and is serialized as a boolean.

### List mutation API with validation and audit logging
As an End user, I want to update a list's starred status via a PATCH endpoint, so that my changes are validated, audited, and persisted.

Story points: 3 (Adding PATCH route with Zod schema validation, audit logging, and error handling)

Acceptance criteria:
- Given `PATCH /api/lists/:id` with payload `{"starred": true}`, when the request is sent, then the server responds with HTTP 200, updates `updatedAt`, and returns the list object with `starred: true`.
- Given `PATCH /api/lists/:id` with payload `{"starred": "yes"}` or unknown fields, when validated, then the server responds with HTTP 400 and standard error code `validation_error`.
- Given `PATCH /api/lists/:id` with a non-existent list ID, when requested, then the server responds with HTTP 404 and standard error code `not_found`.
- Given a successful `PATCH /api/lists/:id` request, when executed, then rate limiting is enforced and an audit log entry for `list.update` is recorded with the list ID.

### Prioritized list retrieval API
As an End user, I want list queries to return starred lists first, so that I can easily discover and fetch my prioritized lists.

Story points: 2 (Updating GET /api/lists query logic and boolean serialization)

Acceptance criteria:
- Given lists in the database, when `GET /api/lists` is requested without explicit sort parameters, then items are returned sorted by `starred DESC, createdAt ASC`.
- Given lists in the database, when `GET /api/lists` responds with HTTP 200, then SQLite `0` and `1` integer values are serialized as boolean `false` and `true` respectively.
- Given `POST /api/lists` and `PATCH /api/lists/:id`, when responding with HTTP 201/200, then the returned list item serializes `starred` as a boolean.

### API client and application state management for multiple lists
As an End user, I want the web client to manage active list selection and list metadata, so that selecting a list loads its corresponding tasks and state.

Story points: 3 (Refactoring App.tsx state management, adding List interface and client helper methods)

Acceptance criteria:
- Given `web/src/api/client.ts`, when inspected, then the `List` type includes `starred: boolean` and exported functions include `getLists(): Promise<{ items: List[]; total: number }>` and `updateList(id: string, patch: { starred: boolean }): Promise<List>`.
- Given `web/src/App.tsx`, when the application loads, then it fetches all lists via `getLists()`, restores the active list selection from `localStorage` (falling back to `getDefaultList()` if none is saved), and loads its tasks.
- Given an active list in `web/src/App.tsx`, when the user selects a different list, then the active list state updates, the ID is stored in `localStorage`, and task items for the newly selected list are fetched and displayed.
- Given a network failure during list switching or loading, when the error occurs, then the application displays an accessible error state with a retry option.

### Header list switcher dropdown with pinned starred lists
As an End user, I want a dropdown switcher in the header with starred lists pinned to the top, so that I can switch between my favorite and standard task lists.

Story points: 3 (Building accessible ListSwitcher component with keyboard navigation and visual grouping)

Acceptance criteria:
- Given the application header, when rendered, then an accessible list switcher dropdown displays the currently active list name and allows choosing from all available lists.
- Given multiple lists where some are starred and some unstarred, when opening the list switcher dropdown, then starred lists are visually grouped or pinned at the top above unstarred lists.
- Given zero lists are starred, when opening the list switcher dropdown, then all lists are presented chronologically by creation date.
- Given the list switcher component, when interacting via keyboard (Tab, Enter, Escape, Arrow keys), then focus management and ARIA attributes (e.g. `aria-haspopup="listbox"`, `aria-expanded`) meet accessibility standards.

### Active list star toggle button with optimistic UI updates
As an End user, I want a star toggle button next to the active list name, so that I can favorite or unfavorite the current list with optimistic visual updates under 100ms.

Story points: 3 (Developing Header star button with optimistic UI updates and server reconciliation)

Acceptance criteria:
- Given an active unstarred list, when viewed in the header, then an outline star icon button is displayed with `aria-label="Star <list name>"`.
- Given a user clicks the star button on an unstarred list, when clicked, then the icon updates to a filled star in under 100ms and sends `PATCH /api/lists/:id` with `{"starred": true}`.
- Given an active starred list, when viewed in the header, then a filled star icon button is displayed with `aria-label="Unstar <list name>"`.
- Given a user clicks the star button on an already starred list, when clicked, then the icon reverts to outline in under 100ms and sends `PATCH /api/lists/:id` with `{"starred": false}`.
- Given rapid clicks on the star button, when triggered, then in-flight requests are debounced or disabled to prevent out-of-order race conditions.
- Given a star toggle network request fails, when the error is received, then the UI rolls back to the previous starred state and displays an error toast notification via `showToast`.

### Automated test coverage for list starring and switching lifecycle
As an End user, I want integration, unit, and E2E test suites, so that list starring and switching functionality is validated against requirements and guarded against regressions.

Story points: 3 (Writing Supertest integration tests, component unit tests, and Playwright E2E workflows)

Acceptance criteria:
- Given backend integration tests in `server/tests/lists.test.ts`, when executed with Vitest and Supertest, then tests verify schema migration defaults, `PATCH /api/lists/:id` validation/updates, audit log generation for `list.update`, and `GET /api/lists` sorting.
- Given component unit tests in `web/tests/`, when executed with Vitest, then unit tests assert correct rendering, grouping, keyboard accessibility, and interaction of the list switcher and header star toggle.
- Given the Playwright test suite in `web/e2e/tasklist.spec.ts`, when run, then the end-to-end workflow verifies creating/loading lists, toggling list stars, confirming switcher pinning, and persisting state across browser reload via `localStorage`.

## Jira
- Epic: TAS-10: Task Prioritization and Organization
- Extends open feature: none
- Possible duplicate stories: none

## Out of scope
- Starring individual tasks (tracked separately in TAS-11).
- Manual drag-and-drop reordering of lists.
- Deleting lists or list archiving.
- Multi-user list permissions and sharing.

## Open questions
- Default star state for newly created lists: default to unstarred (`starred: false`).
- Handling zero starred lists: when no lists are starred, all lists are displayed chronologically in the switcher.
- Active list persistence: persisted in `localStorage` across browser reloads, falling back to default list if not found.

## Sources
- [server/src/schema.sql](https://github.com/agentic-sdlc-demo/app-source/blob/main/server/src/schema.sql)
- [server/src/db.ts](https://github.com/agentic-sdlc-demo/app-source/blob/main/server/src/db.ts)
- [server/src/routes/lists.ts](https://github.com/agentic-sdlc-demo/app-source/blob/main/server/src/routes/lists.ts)
- [web/src/api/client.ts](https://github.com/agentic-sdlc-demo/app-source/blob/main/web/src/api/client.ts)
- [web/src/App.tsx](https://github.com/agentic-sdlc-demo/app-source/blob/main/web/src/App.tsx)
- [plan.md](https://github.com/agentic-sdlc-demo/app-source/blob/main/plan.md)
