---
control_id: F-20261129-openapi-specification-and-interactive-ap
kind: design
team: taskslist
drafted_by: shaheenks@shaheenks.altostrat.com
published: '2026-11-29T09:16:47Z'
previous:
  path: features/F-20261129-openapi-specification-and-interactive-ap/feature.md
  commit: cb652ebbacd9336f4ee09a701ec07899baa19761
  approved: true
jira:
- TAS-17
- TAS-18
- TAS-19
- TAS-20
- TAS-21
- TAS-22
- TAS-23
---

# TAS-17: OpenAPI Specification and Interactive API Documentation

| | |
|---|---|
| Epic | TAS-3 |
| Feature | TAS-17 |
| Stories | TAS-18, TAS-19, TAS-20, TAS-21, TAS-22, TAS-23 |
| Target repositories | agentic-sdlc-demo/app-source (pull request) |
| Status | Reviewed |

## Context
The tasklist Express backend (`server/src`) manages lists and tasks with SQLite storage (`better-sqlite3`), validated using Zod schemas (`createListSchema`, `createTaskSchema`, `patchTaskSchema`) in conjunction with route handlers and custom middleware (`validateBody`, `errorHandler`, `rateLimit`, `audit`). While runtime validation is enforced, the API lacks a machine-readable OpenAPI specification and an interactive documentation explorer. 

This absence creates drift between the backend contract and consumer implementations (web frontend, integration tests, API tooling). Furthermore, downstream automated tooling and API test runners cannot dynamically discover or assert request and response constraints. 

To resolve this, the system will introduce a code-first OpenAPI 3.1 contract leveraging `@asteasolutions/zod-to-openapi`. The OpenAPI document will be compiled once in memory to prevent per-request generation latency, exposed as JSON at `/api/openapi.json`, and rendered via a self-hosted, offline Swagger UI at `/api/docs`. The deployment will maintain strict compliance with the application's existing security baseline, specifically adapting Content Security Policy (CSP) headers exclusively for documentation routes.

## Goals
- Establish a single code-first source of truth for all API contracts in `server/src/docs/registry.ts` using `@asteasolutions/zod-to-openapi`.
- Standardize all error responses (`validation_error`, `not_found`, `already_done`, `already_open`, `rate_limited`, `internal_error`) using the nested `{ error: { code, message } }` envelope.
- Specify exact OpenAPI 3.1 operations for all operational routes: `GET /healthz`, `GET /api/lists`, `POST /api/lists`, `GET /api/lists/{listId}/tasks`, `POST /api/lists/{listId}/tasks`, `PATCH /api/tasks/{id}`, `DELETE /api/tasks/{id}`, `POST /api/tasks/{id}/complete`, and `POST /api/tasks/{id}/reopen`.
- Serve the OpenAPI 3.1 spec at `GET /api/openapi.json` from a pre-computed memory cache with explicit cache headers (`Cache-Control: public, max-age=3600`) and security headers.
- Serve interactive Swagger UI documentation at `GET /api/docs` and `GET /api/docs/` backed completely by local `swagger-ui-dist` node module assets without external network or CDN dependencies.
- Override Content Security Policy on documentation routes to allow required inline styling (`style-src 'self' 'unsafe-inline'`) while preserving restrictive default protections (`default-src 'self'`, `script-src 'self'`, `connect-src 'self'`, `img-src 'self' data:`).
- Enforce contract integrity via an automated Vitest test suite (`server/tests/openapi.test.ts`) validating specification validity with `@apidevtools/swagger-parser` and asserting complete endpoint coverage against registered Express routes.

## Non-goals
- Documenting the internal metrics route (`GET /metrics`).
- Generating automated client SDKs or publishing client packages to npm.
- Introducing external authentication or authorization schemes (OAuth2, JWT, API keys); routes remain implicit single-user.
- Custom branding or skinning of Swagger UI beyond necessary CSP-compliant layout rendering.
- Replacing existing Zod schema validation in route handlers with runtime OpenAPI validators.

## Design

### Components

The architecture adds a documentation subsystem under `server/src/docs/` and a dedicated route handler under `server/src/routes/docs.ts`:

1. **Schema and Route Registry (`server/src/docs/registry.ts`)**:
   - Initializes `OpenAPIRegistry` from `@asteasolutions/zod-to-openapi`.
   - Extends the global Zod instance (`extendZodWithOpenApi(z)`).
   - Declares and exports reusable data schemas (`List`, `Task`, `PaginationQuery`, `ErrorEnvelope`).
   - Declares and exports parameter definitions and response envelopes.
   - Registers all OpenAPI 3.1 route paths, parameters, request bodies, and error response mappings.

2. **OpenAPI Generator and Cache (`server/src/docs/openapi.ts`)**:
   - Uses `OpenApiGeneratorV31` from `@asteasolutions/zod-to-openapi` to compile the registry into an OpenAPI 3.1.0 document.
   - Executes generation once upon module initialization (singleton pattern).
   - Serializes and stores both the JavaScript object and pre-stringified JSON buffer in memory to eliminate CPU overhead on `GET /api/openapi.json`.

3. **Documentation Router (`server/src/routes/docs.ts`)**:
   - Implements an Express `Router` mounted at `/api` in `server/src/app.ts`.
   - Exposes `GET /api/openapi.json` serving the pre-computed OpenAPI specification.
   - Exposes `GET /api/docs` and `GET /api/docs/` serving a self-contained HTML wrapper for Swagger UI.
   - Mounts `express.static` resolving assets directly from `swagger-ui-dist` (`getAbsoluteFSPath()`).
   - Injects a route-level CSP middleware that permits Swagger UI styles (`'unsafe-inline'`) and data URIs (`img-src data:`).

4. **Application Assembly Updates (`server/src/app.ts`)**:
   - Mounts `docsRouter` alongside `listsRouter` and `tasksRouter` under `/api`.
   - Ensures docs routes precede the wildcard SPA fallback (`app.get(/^(?!\/api).*/, ...)`).

5. **OpenAPI Test Suite (`server/tests/openapi.test.ts`)**:
   - Validates the generated specification using `@apidevtools/swagger-parser`.
   - Checks endpoint coverage to verify every public application endpoint is represented.
   - Tests HTTP endpoints for correct headers (`Content-Type`, `Cache-Control`, `Content-Security-Policy`).

### Interfaces

#### Dependency Changes (`server/package.json`)
```json
{
  "dependencies": {
    "@asteasolutions/zod-to-openapi": "^7.1.1",
    "better-sqlite3": "^11.3.0",
    "express": "^4.19.2",
    "swagger-ui-dist": "^5.17.14",
    "zod": "^3.23.8"
  },
  "devDependencies": {
    "@apidevtools/swagger-parser": "^10.1.0",
    "@types/better-sqlite3": "^7.6.11",
    "@types/express": "^4.17.21",
    "@types/node": "^20.14.10",
    "@types/supertest": "^6.0.2",
    "@types/swagger-ui-dist": "^3.35.9",
    "supertest": "^7.0.0",
    "tsx": "^4.16.2",
    "typescript": "^5.5.4",
    "vitest": "^2.0.5"
  }
}
```

#### HTTP Endpoints

##### 1. `GET /api/openapi.json`
- **Request**: No query parameters or body.
- **Response Headers**:
  - `Content-Type: application/json; charset=utf-8`
  - `Cache-Control: public, max-age=3600`
  - `X-Content-Type-Options: nosniff`
  - `X-Frame-Options: DENY`
- **Status**: `200 OK`
- **Body**: Complete OpenAPI 3.1.0 JSON object containing `openapi`, `info`, `servers`, `paths`, and `components`.

##### 2. `GET /api/docs` and `GET /api/docs/`
- **Request**: Accepts standard browser requests.
- **Response Headers**:
  - `Content-Type: text/html; charset=utf-8`
  - `Content-Security-Policy: default-src 'self'; style-src 'self' 'unsafe-inline'; script-src 'self'; img-src 'self' data:; connect-src 'self'`
  - `X-Content-Type-Options: nosniff`
  - `X-Frame-Options: DENY`
- **Status**: `200 OK`
- **Body**: Custom HTML payload loading local Swagger UI bundle and stylesheet from `/api/docs/assets/`, initialized to query `/api/openapi.json`.

##### 3. `GET /api/docs/assets/*`
- Static assets streamed directly from `swagger-ui-dist`:
  - `swagger-ui.css`
  - `swagger-ui-bundle.js`
  - `swagger-ui-standalone-preset.js`
  - `favicon-32x32.png`, `favicon-16x16.png`

#### OpenAPI Registry Specification Definitions (`server/src/docs/registry.ts`)

```typescript
import { OpenAPIRegistry, extendZodWithOpenApi } from "@asteasolutions/zod-to-openapi";
import { z } from "zod";

extendZodWithOpenApi(z);

export const registry = new OpenAPIRegistry();

// Error response helper
export function createErrorResponseSchema(code: string, messageExample: string) {
  return z
    .object({
      error: z.object({
        code: z.literal(code).openapi({ example: code, description: "Machine-readable error code" }),
        message: z.string().openapi({ example: messageExample, description: "Human-readable error description" }),
      }),
    })
    .openapi({ description: `Error response for ${code}` });
}

// Standard Error Components
export const ValidationErrorSchema = registry.register(
  "ValidationError",
  createErrorResponseSchema("validation_error", "title: Required")
);
export const NotFoundErrorSchema = registry.register(
  "NotFoundError",
  createErrorResponseSchema("not_found", "Task not found")
);
export const ConflictAlreadyDoneSchema = registry.register(
  "ConflictAlreadyDoneError",
  createErrorResponseSchema("already_done", "Task is already complete")
);
export const ConflictAlreadyOpenSchema = registry.register(
  "ConflictAlreadyOpenError",
  createErrorResponseSchema("already_open", "Task is already open")
);
export const RateLimitedErrorSchema = registry.register(
  "RateLimitedError",
  createErrorResponseSchema("rate_limited", "Too many requests")
);
export const InternalErrorSchema = registry.register(
  "InternalError",
  createErrorResponseSchema("internal_error", "Something went wrong")
);

// Models
export const ListSchema = registry.register(
  "List",
  z.object({
    id: z.string().uuid().openapi({ example: "123e4567-e89b-12d3-a456-426614174000", description: "Unique list identifier" }),
    name: z.string().min(1).max(100).openapi({ example: "Work Tasks", description: "List name" }),
    createdAt: z.string().datetime().openapi({ example: "2026-03-30T12:00:00.000Z", description: "ISO-8601 creation timestamp" }),
    updatedAt: z.string().datetime().openapi({ example: "2026-03-30T12:00:00.000Z", description: "ISO-8601 last update timestamp" }),
  })
);

export const PriorityEnum = z.enum(["low", "medium", "high"]);
export const StatusEnum = z.enum(["open", "done"]);

export const TaskSchema = registry.register(
  "Task",
  z.object({
    id: z.string().uuid().openapi({ example: "123e4567-e89b-12d3-a456-426614174001", description: "Unique task identifier" }),
    listId: z.string().uuid().openapi({ example: "123e4567-e89b-12d3-a456-426614174000", description: "Identifier of the containing list" }),
    title: z.string().min(1).max(200).openapi({ example: "Submit quarterly report", description: "Task title" }),
    status: StatusEnum.openapi({ example: "open", description: "Current status" }),
    priority: PriorityEnum.openapi({ example: "medium", description: "Task priority" }),
    dueDate: z.string().regex(/^\d{4}-\d{2}-\d{2}$/).nullable().openapi({ example: "2026-04-15", description: "Due date in YYYY-MM-DD format, or null" }),
    createdAt: z.string().datetime().openapi({ example: "2026-03-30T12:00:00.000Z", description: "ISO-8601 creation timestamp" }),
    updatedAt: z.string().datetime().openapi({ example: "2026-03-30T12:00:00.000Z", description: "ISO-8601 last update timestamp" }),
    completedAt: z.string().datetime().nullable().openapi({ example: null, description: "ISO-8601 completion timestamp, or null if open" }),
  })
);

// Pagination Query Schemas
export const PaginationQuerySchema = z.object({
  limit: z.coerce.number().int().min(1).max(200).default(50).openapi({ description: "Maximum number of items to return" }),
  offset: z.coerce.number().int().min(0).default(0).openapi({ description: "Number of items to skip" }),
});

// Request Body Schemas
export const CreateListBodySchema = registry.register(
  "CreateListRequest",
  z.object({
    name: z.string().trim().min(1).max(100).openapi({ example: "Groceries", description: "List title" }),
  }).strict()
);

export const CreateTaskBodySchema = registry.register(
  "CreateTaskRequest",
  z.object({
    title: z.string().trim().min(1).max(200).openapi({ example: "Buy oat milk", description: "Task title" }),
    priority: PriorityEnum.optional().default("medium").openapi({ description: "Task priority", default: "medium" }),
    dueDate: z.string().regex(/^\d{4}-\d{2}-\d{2}$/).optional().openapi({ example: "2026-04-01", description: "Due date in YYYY-MM-DD format" }),
  }).strict()
);

export const PatchTaskBodySchema = registry.register(
  "PatchTaskRequest",
  z.object({
    title: z.string().trim().min(1).max(200).optional().openapi({ example: "Buy almond milk" }),
    priority: PriorityEnum.optional().openapi({ example: "high" }),
    dueDate: z.string().regex(/^\d{4}-\d{2}-\d{2}$/).nullable().optional().openapi({ example: "2026-04-02" }),
  }).strict().openapi({ description: "At least one property must be provided" })
);
```

#### Documented API Routes Summary
| Operation ID | Method | Path | Summary / Description | Expected Success | Documented Errors |
|---|---|---|---|---|---|
| `getHealth` | GET | `/healthz` | Liveness check | 200 `{ status: "ok" }` | 500 |
| `getLists` | GET | `/api/lists` | List lists | 200 `{ items: List[], total: number }` | 400, 500 |
| `createList` | POST | `/api/lists` | Create list | 201 `List` (`Location: /api/lists/{id}`) | 400, 429, 500 |
| `getTasks` | GET | `/api/lists/{listId}/tasks` | Get tasks for list | 200 `{ items: Task[], total: number }` | 400, 404, 500 |
| `createTask` | POST | `/api/lists/{listId}/tasks` | Create task in list | 201 `Task` (`Location: /api/tasks/{id}`) | 400, 404, 429, 500 |
| `patchTask` | PATCH | `/api/tasks/{id}` | Update task | 200 `Task` | 400, 404, 429, 500 |
| `deleteTask` | DELETE | `/api/tasks/{id}` | Delete task | 204 No Content | 404, 429, 500 |
| `completeTask` | POST | `/api/tasks/{id}/complete` | Mark task complete | 200 `Task` | 404, 409 (`already_done`), 429, 500 |
| `reopenTask` | POST | `/api/tasks/{id}/reopen` | Reopen completed task | 200 `Task` | 404, 409 (`already_open`), 429, 500 |

### Data

The documentation system does not introduce new database tables. It consumes existing database models and reflects them into OpenAPI schema contracts:

```
+-----------------------------------------------------------+
|                          List                             |
+--------------------+--------------------------------------+
| id                 | UUID (string)                        |
| name               | string (1-100 characters)            |
| createdAt          | ISO-8601 string                      |
| updatedAt          | ISO-8601 string                      |
+--------------------+--------------------------------------+

+-----------------------------------------------------------+
|                          Task                             |
+--------------------+--------------------------------------+
| id                 | UUID (string)                        |
| listId             | UUID (string)                        |
| title              | string (1-200 characters)            |
| status             | "open" | "done"                      |
| priority           | "low" | "medium" | "high"            |
| dueDate            | "YYYY-MM-DD" | null                  |
| createdAt          | ISO-8601 string                      |
| updatedAt          | ISO-8601 string                      |
| completedAt        | ISO-8601 string | null               |
+--------------------+--------------------------------------+

+-----------------------------------------------------------+
|                      ErrorEnvelope                        |
+--------------------+--------------------------------------+
| error.code         | string (enum-like error code)        |
| error.message      | string                               |
+--------------------+--------------------------------------+
```

### Flows

#### 1. Specification Pre-Computation on Server Boot
```
Server Boot (server/src/index.ts or import app.ts)
  │
  ▼
Evaluate server/src/docs/openapi.ts
  │
  ├─► Import registry from server/src/docs/registry.ts
  │     └─► Register models, error schemas, route operations
  │
  ├─► Instantiate OpenApiGeneratorV31(registry.definitions)
  │
  ├─► Execute generator.generateDocument({ openapi: '3.1.0', ... })
  │
  └─► Store openApiDocument (Object) and openApiJson (JSON string) in memory
```

#### 2. Specification Retrieval Flow (`GET /api/openapi.json`)
```
Client / Test Runner
  │
  │ HTTP GET /api/openapi.json
  ▼
Express App (server/src/app.ts)
  │
  ├─► Global Security Middleware (sets nosniff, DENY, default CSP)
  │
  ├─► Metrics Middleware (starts timer)
  │
  └─► docsRouter (server/src/routes/docs.ts)
        │
        ├─► Set Header: "Content-Type: application/json; charset=utf-8"
        ├─► Set Header: "Cache-Control: public, max-age=3600"
        └─► Send cached openApiJson string directly
```

#### 3. Interactive Documentation UI Retrieval Flow (`GET /api/docs`)
```
Developer Web Browser
  │
  │ HTTP GET /api/docs or /api/docs/
  ▼
Express App (server/src/app.ts)
  │
  ├─► Global Security Middleware
  │
  └─► docsRouter (server/src/routes/docs.ts)
        │
        ├─► Documentation CSP Middleware:
        │     res.setHeader("Content-Security-Policy",
        │       "default-src 'self'; style-src 'self' 'unsafe-inline'; script-src 'self'; img-src 'self' data:; connect-src 'self'"
        │     )
        │
        ├─► Send Swagger UI HTML document referencing:
        │     - /api/docs/assets/swagger-ui.css
        │     - /api/docs/assets/swagger-ui-bundle.js
        │     - /api/docs/assets/swagger-ui-standalone-preset.js
        │
        └─► Browser renders UI and issues GET /api/openapi.json to populate interactive endpoints
```

## Alternatives considered
- **JSDoc / Swagger-JSDoc code comments**: Rejected. Writing OpenAPI annotations inside docstrings duplicates Zod definitions, easily drifts from actual validation logic, and is prone to syntax errors that cannot be type-checked at compile time.
- **Dynamic OpenAPI generation per request**: Rejected. Parsing schemas and generating OpenAPI 3.1 JSON on every HTTP request consumes CPU cycles and increases p95 response latencies. Generating the document once during module initialization provides sub-millisecond responses.
- **External CDN for Swagger UI (e.g., unpkg or cdnjs)**: Rejected. Violates security baseline requirements (air-gapped / offline support, external supply-chain exposure) and requires loosening CSP to allow external script domains. Serving assets locally via `swagger-ui-dist` keeps all dependencies self-contained.
- **Express-openapi-validator for request validation**: Rejected. The application already possesses an efficient, tested Zod validation middleware (`server/src/middleware/validate.ts`). Adding a second validation layer at runtime would introduce redundant overhead and risks conflicting with existing error handling.

## Security and privacy
- **Content Security Policy (CSP)**:
  - The application applies `default-src 'self'` globally in `server/src/app.ts`.
  - Swagger UI requires inline styles to render its schema trees and parameter forms.
  - The documentation router overrides the CSP specifically for `/api/docs`:
    `default-src 'self'; style-src 'self' 'unsafe-inline'; script-src 'self'; img-src 'self' data:; connect-src 'self'`.
  - `script-src` remains strictly pinned to `'self'`. No `unsafe-eval` or external scripts are allowed.
  - Non-documentation routes (`/api/lists`, `/api/tasks`, `/healthz`, and web frontend routes) retain the restrictive `default-src 'self'` header.
- **Standard Security Headers**:
  - `X-Content-Type-Options: nosniff` and `X-Frame-Options: DENY` remain active on all documentation endpoints.
- **Data Protection & Information Disclosure**:
  - No internal server filesystem paths, stack traces, database schema specifics, or environment variables are published in the OpenAPI document.
  - The internal `/metrics` route is explicitly excluded from the public OpenAPI documentation to prevent information disclosure regarding operational traffic patterns.
- **Supply Chain**:
  - `swagger-ui-dist` and `@asteasolutions/zod-to-openapi` are locked in `server/package.json` with pinned versions and validated via package lockfiles.

## Test approach
Automated testing will be implemented in `server/tests/openapi.test.ts` running under Vitest:

1. **Specification Schema Validation (TAS-23 / TAS-9)**:
   - Load the compiled specification from `server/src/docs/openapi.ts`.
   - Validate using `@apidevtools/swagger-parser` (`SwaggerParser.validate(JSON.parse(JSON.stringify(spec)))`).
   - Assert validation succeeds without schema errors or broken component references.

2. **Route and Method Coverage Validation (TAS-19, TAS-20, TAS-23 / TAS-5, TAS-6, TAS-9)**:
   - Define expected non-meta application route signatures:
     - `GET /healthz`
     - `GET /api/lists`
     - `POST /api/lists`
     - `GET /api/lists/{listId}/tasks`
     - `POST /api/lists/{listId}/tasks`
     - `PATCH /api/tasks/{id}`
     - `DELETE /api/tasks/{id}`
     - `POST /api/tasks/{id}/complete`
     - `POST /api/tasks/{id}/reopen`
   - Assert that each path and method is registered in `spec.paths`.
   - Assert that `spec.paths['/metrics']` is `undefined`.

3. **HTTP Endpoint Contract & Header Tests (TAS-21, TAS-22 / TAS-7, TAS-8)**:
   - Issue `GET /api/openapi.json`:
     - Verify status `200`.
     - Verify `Content-Type` includes `application/json`.
     - Verify `Cache-Control` header contains `public, max-age=3600`.
     - Verify `spec.openapi` is `"3.1.0"`.
     - Verify `spec.info.title` is `"Tasklist API"`.
     - Verify `spec.info.version` is `"1.0.0"`.
   - Issue `GET /api/docs` and `GET /api/docs/`:
     - Verify status `200`.
     - Verify `Content-Type` includes `text/html`.
     - Verify `Content-Security-Policy` header contains `style-src 'self' 'unsafe-inline'`.
     - Verify HTML body references `/api/openapi.json` and local assets.

4. **Schema Envelope & Error Model Assertions (TAS-18 / TAS-4)**:
   - Assert `components.schemas` contains `List`, `Task`, `ValidationError`, `NotFoundError`, `ConflictAlreadyDoneError`, `ConflictAlreadyOpenError`, `RateLimitedError`, and `InternalError`.
   - Assert that each error schema matches the structure `{ error: { code, message } }`.

## Rollout and operations
- **Build and Deployment**:
  - Dependencies are added to `server/package.json`. Running `npm install` within the server workspace installs `@asteasolutions/zod-to-openapi` and `swagger-ui-dist`.
  - In `server/package.json`, TypeScript build (`npm run build`) bundles the new documentation modules into `dist/`.
  - Docker builds continue to package the server cleanly. Because assets are served directly from `node_modules/swagger-ui-dist`, no external asset copy steps are required if `node_modules` is preserved in production. Alternatively, static asset paths can be resolved via `require.resolve('swagger-ui-dist')` or `swagger-ui-dist.getAbsoluteFSPath()`.
- **Operational Impact**:
  - Memory consumption: Less than 1 MB for caching the parsed OpenAPI specification object and JSON string.
  - Performance: Spec serving at `/api/openapi.json` operates as an instant memory read, incurring zero serialization latency per request.

## Risks
| Risk | Severity | Mitigation |
|---|---|---|
| Route drift between route implementations in `routes/*.ts` and OpenAPI specifications in `docs/registry.ts` | Medium | Automated route coverage test in `server/tests/openapi.test.ts` fails CI if any non-meta route or method is missing from the spec. |
| Global CSP conflict breaking Swagger UI styling | Medium | Route-scoped middleware on `/api/docs` overrides CSP for Swagger UI while retaining strict `'self'` policy everywhere else. Verified via automated test. |
| Breaking changes in `@asteasolutions/zod-to-openapi` or OpenAPI 3.1 tooling | Low | Version pinned in `package.json`; spec validated against official OpenAPI schema using `@apidevtools/swagger-parser` during test runs. |
| Unintentional leakage of internal `/metrics` route | Low | Explicitly excluded from `registry.ts` and verified absent via test assertion in `openapi.test.ts`. |

## Open questions
None. All route requirements, error codes, response shapes, CSP directives, and test criteria are concrete and resolved.

## Story coverage

| Story | Sections |
|---|---|
| TAS-18 (TAS-4) | Context, Goals, Design > Components, Design > Interfaces, Design > Data, Test approach |
| TAS-19 (TAS-5) | Context, Goals, Design > Components, Design > Interfaces, Test approach |
| TAS-20 (TAS-6) | Context, Goals, Design > Components, Design > Interfaces, Test approach |
| TAS-21 (TAS-7) | Goals, Design > Components, Design > Interfaces, Design > Flows, Test approach, Rollout and operations |
| TAS-22 (TAS-8) | Context, Goals, Design > Components, Design > Interfaces, Design > Flows, Security and privacy, Test approach |
| TAS-23 (TAS-9) | Goals, Design > Components, Test approach, Risks |

## Sources
- [server/src/app.ts](https://github.com/agentic-sdlc-demo/app-source/blob/main/server/src/app.ts)
- [server/src/routes/lists.ts](https://github.com/agentic-sdlc-demo/app-source/blob/main/server/src/routes/lists.ts)
- [server/src/routes/tasks.ts](https://github.com/agentic-sdlc-demo/app-source/blob/main/server/src/routes/tasks.ts)
- [server/src/routes/health.ts](https://github.com/agentic-sdlc-demo/app-source/blob/main/server/src/routes/health.ts)
- [server/src/middleware/errors.ts](https://github.com/agentic-sdlc-demo/app-source/blob/main/server/src/middleware/errors.ts)
- [server/src/middleware/validate.ts](https://github.com/agentic-sdlc-demo/app-source/blob/main/server/src/middleware/validate.ts)
- [server/package.json](https://github.com/agentic-sdlc-demo/app-source/blob/main/server/package.json)
- [server/tests/security.test.ts](https://github.com/agentic-sdlc-demo/app-source/blob/main/server/tests/security.test.ts)
- [server/tests/validation.test.ts](https://github.com/agentic-sdlc-demo/app-source/blob/main/server/tests/validation.test.ts)
