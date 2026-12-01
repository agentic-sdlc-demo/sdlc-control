---
control_id: F-20261201-openapi-3-1-specification-and-interactiv
kind: design
team: taskslist
drafted_by: shaheenks@shaheenks.altostrat.com
previous:
  path: features/F-20261201-openapi-3-1-specification-and-interactiv/feature.md
  commit: cb5b76f172e6bdf467779e48bf776a83b7fa690a
jira:
- TAS-33
knowledge_tags: []
approved_by: shaheenks@shaheenks.altostrat.com
approved_at: '2026-12-01T11:51:24Z'
approved_in: chat
---

# TAS-33: OpenAPI 3.1 Specification and Interactive Documentation

| | |
|---|---|
| Feature | TAS-33 |
| Stories | TAS-34, TAS-35, TAS-36, TAS-37 |
| Target repositories | agentic-sdlc-demo/app-source |
| Status | Draft |

## Context

The Tasklist application provides REST endpoints (`/api/lists`, `/api/tasks`, `/healthz`, `/metrics`) implemented in Express with SQLite storage, validated using Zod, and tested with Vitest and Supertest. While the API runtime behavior is strictly typed internally, the service lacks an external machine-readable schema definition and an interactive exploratory interface. External consumers, QA engineers, and frontend developers currently rely on inspecting server implementation code (`server/src/routes/lists.ts`, `server/src/routes/tasks.ts`) to understand query parameters, payload schemas, error formats, and status codes.

Furthermore, the server enforces baseline security headers (`server/src/app.ts`), specifically `Content-Security-Policy: default-src 'self'`. Serving interactive API documentation like Swagger UI requires specific Content Security Policy (CSP) policy adjustments (`unsafe-inline` styles and scripts) without weakening security boundaries on API endpoints (`/api/*`) or Single Page Application (SPA) routes.

This feature establishes an OpenAPI 3.1 specification at `docs/openapi.yaml`, serves Swagger UI directly from Express at `/docs/`, isolates CSP modifications to documentation routes, prevents documentation route fall-through into the SPA frontend, and adds automated schema validation to CI using Redocly CLI.

## Goals

- Author an OpenAPI 3.1 specification at `docs/openapi.yaml` covering all 10 defined routes: Lists (GET, POST), Tasks (GET, POST, PATCH, DELETE, complete, reopen), operational routes (`/healthz`, `/metrics`), request payloads, query parameters, and standard error responses.
- Serve interactive Swagger UI documentation at `/docs/` and the raw specification file at `/docs/openapi.yaml` using assets from `swagger-ui-dist`.
- Redirect `/docs` to `/docs/` and allow unmatched `/docs/*` requests to fall through to standard 404 error middleware without hitting the client SPA route.
- Scope Content Security Policy overrides (`script-src 'self' 'unsafe-inline'`, `style-src 'self' 'unsafe-inline'`) strictly to `/docs/*` while maintaining `default-src 'self'` on `/api/*` and SPA routes.
- Integrate `@redocly/cli` schema linting into repository npm scripts (`npm run lint:spec`, chained to `npm run lint`) and GitHub Actions pull request CI (`.github/workflows/ci.yml`).
- Update `Dockerfile` and server build scripts to bundle `docs/openapi.yaml` into the server distribution and production container image.
- Add automated Vitest integration tests in `server/tests/docs.test.ts` verifying HTML delivery, redirects, spec retrieval, 404 isolation, and CSP headers.

## Non-goals

- Dynamic code generation (client SDKs or TypeScript types) from the OpenAPI specification during build.
- Replacing existing runtime Zod validation middleware (`server/src/middleware/validate.ts`) with OpenAPI validator middleware.
- Introducing authentication or authorization mechanisms (e.g., Bearer tokens, API keys) into `securitySchemes`, as the Tasklist service is currently unauthenticated.
- Modifying existing REST API URI structures, JSON payload shapes, or error codes.
- Modifying frontend Single Page Application React code.

## Design

### Components

1. **OpenAPI 3.1 Specification File (`docs/openapi.yaml`)**:
   - Resides in repository root under `docs/`.
   - Written in YAML conforming to OpenAPI 3.1.0 (`openapi: 3.1.0`).
   - Declares paths, operations, parameters, request bodies (with 100kb payload constraints), responses (200, 201, 204, 400, 404, 409, 429, 500), and reusable component schemas (`ErrorResponse`, `List`, `Task`, `ListCollection`, `TaskCollection`, `CreateListRequest`, `CreateTaskRequest`, `PatchTaskRequest`).

2. **Documentation Router (`server/src/routes/docs.ts`)**:
   - Express router mounted at `/docs` in `server/src/app.ts`.
   - Locates Swagger UI distribution assets via `swagger-ui-dist.getAbsoluteFSPath()`.
   - Adds router-level middleware setting scoped CSP headers:
     `Content-Security-Policy: default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data:;`
   - Maps:
     - `GET /` (redirect from `/docs` to `/docs/`).
     - `GET /` and `GET /index.html`: Returns custom HTML template string configuring `SwaggerUIBundle` to load `/docs/openapi.yaml`.
     - `GET /openapi.yaml`: Serves `openapi.yaml` via `res.sendFile()`.
     - Static assets: Mounted via `express.static(swaggerUiDistPath, { index: false })` to avoid serving the default Swagger Petstore index.
   - Any unmatched paths under `/docs/*` pass to subsequent middleware (`notFound` and `errorHandler`), returning standard 404 JSON.

3. **TypeScript Module Declarations (`server/src/@types/swagger-ui-dist.d.ts`)**:
   - Adds type declaration `declare module "swagger-ui-dist" { export function getAbsoluteFSPath(): string; }` to satisfy `strict: true` TypeScript compilation.

4. **Express Application Integration (`server/src/app.ts`)**:
   - Imports and mounts `docsRouter` at `/docs` before static web asset serving.
   - Adjusts the SPA route regular expression from `/^(?!\/api).*/` to `/^(?!\/(?:api|docs)).*/`, preventing `/docs` requests from falling through to the React SPA index handler.

5. **Build and Packaging Scripts**:
   - In `server/package.json`, update `"build"` script to copy `docs/openapi.yaml`:
     `"build": "tsc -p tsconfig.json && cp src/schema.sql dist/schema.sql && cp ../docs/openapi.yaml dist/openapi.yaml"`
   - At runtime, `docs.ts` resolves the spec deterministically: in development `path.resolve(__dirname, "../../../docs/openapi.yaml")` and in production `path.resolve(__dirname, "../openapi.yaml")`.
   - In `Dockerfile`, add `COPY docs ./docs` to ensure root spec availability in container builds.

6. **Redocly Linting Configuration (`redocly.yaml` & `package.json`)**:
   - Configuration file `redocly.yaml` at repo root configuring Redocly CLI lint rules against OpenAPI 3.1.
   - Root `package.json` script: `"lint:spec": "redocly lint docs/openapi.yaml --config redocly.yaml"`.
   - Root `package.json` lint script updated to include spec linting: `"lint": "npm run lint:spec && npm run lint --workspaces"`.
   - Root devDependency: `@redocly/cli`.
   - Server dependency: `swagger-ui-dist` added to `server/package.json`.

7. **CI Automation (`.github/workflows/ci.yml`)**:
   - Ensures `npm ci` is executed before running `npm run lint:spec` and test steps.

### Interfaces

#### 1. OpenAPI Specification Endpoints Contract (`docs/openapi.yaml`)

- `GET /api/lists`:
  - Query parameters:
    - `limit`: integer, optional, default: 50, minimum: 1, maximum: 200.
    - `offset`: integer, optional, default: 0, minimum: 0.
  - Responses:
    - `200`: Returns `ListCollection`.
    - `500`: Returns `ErrorResponse` (`internal_error`).

- `POST /api/lists`:
  - Request body: `application/json`, required, schema `CreateListRequest` (`name`: string, minLength: 1, maxLength: 100, no additional properties).
  - Responses:
    - `201`: Returns `List`, headers: `Location: {type: string, description: "/api/lists/{id}"}`.
    - `400`: Returns `ErrorResponse` (`validation_error`).
    - `429`: Returns `ErrorResponse` (`rate_limited`).
    - `500`: Returns `ErrorResponse` (`internal_error`).

- `GET /api/lists/{listId}/tasks`:
  - Path parameters:
    - `listId`: string (UUID), required.
  - Query parameters:
    - `limit`: integer, optional, default: 50, minimum: 1, maximum: 200.
    - `offset`: integer, optional, default: 0, minimum: 0.
    - `status`: string, enum: `["open", "done"]`, optional.
    - `priority`: string, enum: `["low", "medium", "high"]`, optional.
    - `dueBefore`: string, format: `date` (`YYYY-MM-DD`), optional.
  - Responses:
    - `200`: Returns `TaskCollection`.
    - `400`: Returns `ErrorResponse` (`validation_error`).
    - `404`: Returns `ErrorResponse` (`not_found`).
    - `500`: Returns `ErrorResponse` (`internal_error`).

- `POST /api/lists/{listId}/tasks`:
  - Path parameters:
    - `listId`: string (UUID), required.
  - Request body: `application/json`, required, schema `CreateTaskRequest` (`title`: string min 1 max 200, `priority`: enum `["low", "medium", "high"]` default `medium`, `dueDate`: string regex `^\d{4}-\d{2}-\d{2}$`, no additional properties).
  - Responses:
    - `201`: Returns `Task`, headers: `Location: {type: string, description: "/api/tasks/{id}"}`.
    - `400`: Returns `ErrorResponse` (`validation_error`).
    - `404`: Returns `ErrorResponse` (`not_found`).
    - `429`: Returns `ErrorResponse` (`rate_limited`).
    - `500`: Returns `ErrorResponse` (`internal_error`).

- `PATCH /api/tasks/{id}`:
  - Path parameters:
    - `id`: string (UUID), required.
  - Request body: `application/json`, required, schema `PatchTaskRequest` (`title` optional, `priority` optional, `dueDate` nullable optional, minProperties: 1, no additional properties).
  - Responses:
    - `200`: Returns updated `Task`.
    - `400`: Returns `ErrorResponse` (`validation_error`).
    - `404`: Returns `ErrorResponse` (`not_found`).
    - `429`: Returns `ErrorResponse` (`rate_limited`).
    - `500`: Returns `ErrorResponse` (`internal_error`).

- `DELETE /api/tasks/{id}`:
  - Path parameters:
    - `id`: string (UUID), required.
  - Responses:
    - `204`: No Content.
    - `404`: Returns `ErrorResponse` (`not_found`).
    - `429`: Returns `ErrorResponse` (`rate_limited`).
    - `500`: Returns `ErrorResponse` (`internal_error`).

- `POST /api/tasks/{id}/complete`:
  - Path parameters:
    - `id`: string (UUID), required.
  - Responses:
    - `200`: Returns updated `Task` (`status: "done"`, `completedAt: "<ISO-8601>"`).
    - `404`: Returns `ErrorResponse` (`not_found`).
    - `409`: Returns `ErrorResponse` (`already_done`).
    - `429`: Returns `ErrorResponse` (`rate_limited`).
    - `500`: Returns `ErrorResponse` (`internal_error`).

- `POST /api/tasks/{id}/reopen`:
  - Path parameters:
    - `id`: string (UUID), required.
  - Responses:
    - `200`: Returns updated `Task` (`status: "open"`, `completedAt: null`).
    - `404`: Returns `ErrorResponse` (`not_found`).
    - `409`: Returns `ErrorResponse` (`already_open`).
    - `429`: Returns `ErrorResponse` (`rate_limited`).
    - `500`: Returns `ErrorResponse` (`internal_error`).

- `GET /healthz`:
  - Responses:
    - `200`: Returns `{ status: "ok" }`.

- `GET /metrics`:
  - Responses:
    - `200`: Returns metrics matching `server/src/metrics.ts`:
      - `requestCount`: integer
      - `errorCount`: integer
      - `p50_ms`: number
      - `p95_ms`: number
      - `p99_ms`: number

#### 2. Documentation HTTP Server Endpoints (`server/src/routes/docs.ts`)

- `GET /docs`: Redirects to `/docs/` (HTTP 301/302).
- `GET /docs/` and `GET /docs/index.html`: Returns custom HTML template string with Swagger UI initialization.
- `GET /docs/openapi.yaml`: Serves specification via `res.sendFile()`.
- Static assets under `/docs/*`: Served via `express.static(swaggerUiDistPath, { index: false })`.
- Unmatched paths under `/docs/*`: Fall through to Express `notFound` middleware, returning standard 404 JSON `{ error: { code: "not_found", message: "Resource not found" } }`.

### Data

Component schemas defined in `#/components/schemas`: `ErrorResponse`, `List`, `Task`, `ListCollection`, `TaskCollection`, `CreateListRequest`, `CreateTaskRequest`, `PatchTaskRequest`.

### Alternatives considered

1. **`swagger-ui-express` vs. `swagger-ui-dist` with custom route handler**:
   - `swagger-ui-express` abstracts asset serving but has issues with trailing-slash redirects, custom CSP headers, and 404 fall-through.
   - *Decision*: Use `swagger-ui-dist` directly with an explicit Express router (`server/src/routes/docs.ts`).
2. **Serving OpenAPI Spec as JSON vs. YAML**:
   - *Decision*: Author and serve `docs/openapi.yaml` directly as YAML with `Content-Type: application/yaml`. YAML is human-readable and produces clean Git diffs.
3. **Global CSP modification vs. Scoped Documentation Router CSP**:
   - *Decision*: Preserve global `Content-Security-Policy: default-src 'self'` in `server/src/app.ts`, and override CSP only within the `docsRouter` middleware for `/docs/*`.

### Security and privacy

1. **Content Security Policy Scoping**:
   - Global CSP remains `default-src 'self'`.
   - `docsRouter` sets scoped CSP: `default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data:;`.
   - API routes (`/api/*`) and React web routes continue to enforce strict `default-src 'self'`.
2. **Path Traversal Prevention**:
   - `docs/openapi.yaml` is delivered via a static relative resolution to `__dirname`, with no user-controlled paths.
3. **Error Handling**:
   - Unmatched `/docs` subpaths return standard JSON error response without exposing internal paths or stack traces.

### Test approach

Automated tests in `server/tests/docs.test.ts` using Vitest and Supertest:
1. `GET /docs/`: Returns HTTP 200 with HTML content and Swagger UI mount container.
2. `GET /docs`: Redirects to `/docs/` with HTTP 301/302.
3. `GET /docs/openapi.yaml`: Returns HTTP 200 with `application/yaml` content matching `docs/openapi.yaml`.
4. `GET /docs/nonexistent`: Returns HTTP 404 with JSON `{ error: { code: "not_found", message: "Resource not found" } }` rather than client SPA HTML.
5. Header assertions: Verify CSP headers on `GET /docs/` allow Swagger UI assets, while `GET /api/lists` enforces `default-src 'self'`.
6. Spec validation: `npm run lint:spec` verifies `docs/openapi.yaml` against Redocly rules in CI with zero errors.

### Rollout and operations

1. **Dependencies**:
   - Root: Add `@redocly/cli` to `devDependencies`. Add `\"lint:spec\"` script.
   - Server: Add `swagger-ui-dist` to `dependencies`. Add `@types/swagger-ui-dist.d.ts`.
2. **Packaging**:
   - Copy `docs/openapi.yaml` to `dist/openapi.yaml` during server build.
   - Update `Dockerfile` to copy `docs ./docs`.
3. **CI Pipeline**:
   - Run `npm run lint:spec` during PR validation.
4. **Rollback**:
   - Additive changes; rollback is instantaneous via previous Docker image tag or git revert.

### Story coverage

| Story | Sections |
|---|---|
| TAS-34 | Design > Components, Design > Interfaces, Design > Data |
| TAS-35 | Design > Components, Design > Interfaces, Security and privacy, Rollout and operations |
| TAS-36 | Design > Components, Rollout and operations, Test approach |
| TAS-37 | Design > Interfaces, Test approach, Security and privacy |

### Sources

- [CLAUDE.md](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/CLAUDE.md)
- [plan.md](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/plan.md)
- [server/src/app.ts](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/server/src/app.ts)
- [server/src/routes/lists.ts](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/server/src/routes/lists.ts)
- [server/src/routes/tasks.ts](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/server/src/routes/tasks.ts)
- [server/src/routes/health.ts](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/server/src/routes/health.ts)
- [server/src/middleware/errors.ts](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/server/src/middleware/errors.ts)
- [server/tests/security.test.ts](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/server/tests/security.test.ts)
- [Dockerfile](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/Dockerfile)
- [.github/workflows/ci.yml](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/.github/workflows/ci.yml)
