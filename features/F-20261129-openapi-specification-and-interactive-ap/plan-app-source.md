---
control_id: F-20261129-openapi-specification-and-interactive-ap
kind: plan
repo: agentic-sdlc-demo/app-source
team: taskslist
drafted_by: shaheenks@shaheenks.altostrat.com
published: '2026-11-29T09:26:36Z'
previous:
  path: features/F-20261129-openapi-specification-and-interactive-ap/design.md
  commit: 465538526f96c2b40d1c5b9b89cf6e6f614173a5
  merged_by: shaheenks
jira:
- TAS-17
- TAS-18
- TAS-19
- TAS-20
- TAS-21
- TAS-22
- TAS-23
---

# TAS-17: plan for agentic-sdlc-demo/app-source

| | |
|---|---|
| Design | features/F-20261129-openapi-specification-and-interactive-ap/design.md |
| Stories | TAS-18, TAS-19, TAS-20, TAS-21, TAS-22, TAS-23 |
| Repository | agentic-sdlc-demo/app-source, branch feature/F-20261129-openapi-specification-and-interactive-ap |

## Summary

Implement a code-first OpenAPI 3.1 contract and an interactive Swagger UI documentation explorer for the tasklist backend service. Uses `@asteasolutions/zod-to-openapi` to declare data models, request/response envelopes, standard error responses, and endpoint operations in `server/src/docs/registry.ts`. The compiled specification is pre-computed in memory via `server/src/docs/openapi.ts` and served at `GET /api/openapi.json` with HTTP caching and security headers. Local Swagger UI assets from `swagger-ui-dist` are hosted at `GET /api/docs` via `server/src/routes/docs.ts` with a route-scoped Content Security Policy override allowing inline styles while preserving strict script restrictions. Contract validity and route coverage are enforced via an automated Vitest test suite using `@apidevtools/swagger-parser`.

## Changes

| File | Change | Story |
|---|---|---|
| `server/package.json` | Add dependencies (`@asteasolutions/zod-to-openapi`, `swagger-ui-dist`) and devDependencies (`@apidevtools/swagger-parser`, `@types/swagger-ui-dist`) | TAS-18, TAS-21, TAS-22, TAS-23 |
| `server/src/docs/registry.ts` | New: Initialize `OpenAPIRegistry`, extend Zod via `extendZodWithOpenApi(z)`, export model schemas (`List`, `Task`, `PaginationQuery`, error response envelopes), and register OpenAPI operations for health, lists, and tasks routes | TAS-18, TAS-19, TAS-20 |
| `server/src/docs/openapi.ts` | New: Generate and export pre-computed OpenAPI 3.1.0 document object and serialized JSON buffer using `OpenApiGeneratorV31` | TAS-21 |
| `server/src/routes/docs.ts` | New: Express router mounting `GET /api/openapi.json` (with `Cache-Control: public, max-age=3600`), Swagger UI static assets from `swagger-ui-dist`, and `GET /api/docs` / `GET /api/docs/` with route-scoped CSP override (`style-src 'self' 'unsafe-inline'`) | TAS-21, TAS-22 |
| `server/src/app.ts` | Mount `docsRouter` under `/api` before the SPA catch-all handler | TAS-21, TAS-22 |
| `server/tests/openapi.test.ts` | New: Vitest test suite validating OpenAPI 3.1 document structure with `@apidevtools/swagger-parser`, verifying route/method coverage, asserting `/metrics` is excluded, and testing HTTP response headers and CSP directives for `/api/openapi.json` and `/api/docs` | TAS-23 |

## Order of work

1. **Install documentation dependencies (`server/package.json`)**: Add `@asteasolutions/zod-to-openapi` and `swagger-ui-dist` to `dependencies`; add `@apidevtools/swagger-parser` and `@types/swagger-ui-dist` to `devDependencies`. Install dependencies via package manager.
2. **Implement OpenAPI registry and model definitions (`server/src/docs/registry.ts`)**:
   - Initialize `OpenAPIRegistry` and extend global Zod with OpenAPI helpers.
   - Define and export standard error envelope helper and schemas for `ValidationError` (400), `NotFoundError` (404), `ConflictAlreadyDoneError` (409), `ConflictAlreadyOpenError` (409), `RateLimitedError` (429), and `InternalError` (500).
   - Define and register models: `List`, `Task`, `PaginationQuerySchema`, `CreateListBodySchema`, `CreateTaskBodySchema`, `PatchTaskBodySchema`.
   - Register route operations:
     - `GET /healthz`
     - `GET /api/lists`, `POST /api/lists`
     - `GET /api/lists/{listId}/tasks`, `POST /api/lists/{listId}/tasks`
     - `PATCH /api/tasks/{id}`, `DELETE /api/tasks/{id}`, `POST /api/tasks/{id}/complete`, `POST /api/tasks/{id}/reopen`
3. **Implement OpenAPI specification compiler and singleton cache (`server/src/docs/openapi.ts`)**:
   - Instantiate `OpenApiGeneratorV31` with `registry.definitions`.
   - Compile document with metadata (`openapi: "3.1.0"`, `title: "Tasklist API"`, `version: "1.0.0"`).
   - Export pre-computed document object and stringified JSON payload.
4. **Implement documentation route handler (`server/src/routes/docs.ts`)**:
   - Create Express router `docsRouter`.
   - Expose `GET /openapi.json` returning cached JSON with `Content-Type: application/json; charset=utf-8` and `Cache-Control: public, max-age=3600`.
   - Mount static asset handler serving files directly from `swagger-ui-dist.getAbsoluteFSPath()` under `/docs/assets`.
   - Expose `GET /docs` and `GET /docs/` serving CSP-compliant Swagger UI HTML initialized to fetch `/api/openapi.json`.
   - Apply route-scoped CSP header: `default-src 'self'; style-src 'self' 'unsafe-inline'; script-src 'self'; img-src 'self' data:; connect-src 'self'`.
5. **Mount router in application (`server/src/app.ts`)**:
   - Import and mount `docsRouter` on `/api` prior to SPA catch-all static handlers.
6. **Implement automated test suite (`server/tests/openapi.test.ts`)**:
   - Implement spec schema validation with `@apidevtools/swagger-parser`.
   - Implement endpoint and method coverage checks against defined application routes.
   - Assert exclusion of internal `/metrics` endpoint.
   - Implement Supertest assertions for status codes, headers, and CSP directives across `/api/openapi.json` and `/api/docs`.
7. **Verification**: Run `npm run lint` and `npm run test` across workspace to ensure no regressions.

## Tests

All tests will be implemented in `server/tests/openapi.test.ts` following existing Vitest and Supertest patterns from `server/tests/security.test.ts` and `server/tests/lists.test.ts`:

- **TAS-18 (Core schemas & error envelopes)**:
  - Assert `components.schemas` contains `List`, `Task`, `ValidationError`, `NotFoundError`, `ConflictAlreadyDoneError`, `ConflictAlreadyOpenError`, `RateLimitedError`, and `InternalError`.
  - Assert that each error schema matches the `{ error: { code, message } }` envelope.
  - Assert constraints and types on `List` and `Task` properties (UUID formats, date patterns, string length limits).
- **TAS-19 (Health and list endpoint contracts)**:
  - Assert `spec.paths["/healthz"].get` defines a 200 response with `{ status: "ok" }`.
  - Assert `spec.paths["/api/lists"].get` defines `limit` and `offset` query parameters and returns `{ items: List[], total: number }`.
  - Assert `spec.paths["/api/lists"].post` specifies request body with `name` and 201 response with `Location` header.
- **TAS-20 (Task endpoint contracts)**:
  - Assert `spec.paths["/api/lists/{listId}/tasks"].get` documents path param `listId`, queries (`status`, `priority`, `dueBefore`, `limit`, `offset`), and 200 response.
  - Assert `spec.paths["/api/lists/{listId}/tasks"].post` documents path param `listId`, body schema (`title`, `priority`, `dueDate`), and 201 response with `Location` header.
  - Assert `spec.paths["/api/tasks/{id}"].patch` documents optional fields and 200 response.
  - Assert `spec.paths["/api/tasks/{id}"].delete` documents 204 response.
  - Assert `spec.paths["/api/tasks/{id}/complete"].post` and `/api/tasks/{id}/reopen` document 200 response and 409 conflict schema.
- **TAS-21 (OpenAPI JSON endpoint and cache)**:
  - Supertest `GET /api/openapi.json` returns status 200.
  - Assert `Content-Type` contains `application/json`.
  - Assert `Cache-Control` header equals `public, max-age=3600`.
  - Assert `X-Content-Type-Options: nosniff` and `X-Frame-Options: DENY`.
  - Assert spec root attributes (`openapi: "3.1.0"`, `info.title: "Tasklist API"`, `info.version: "1.0.0"`).
- **TAS-22 (Swagger UI and route-scoped CSP)**:
  - Supertest `GET /api/docs` and `GET /api/docs/` return status 200 with `Content-Type: text/html`.
  - Assert `Content-Security-Policy` header contains `style-src 'self' 'unsafe-inline'`.
  - Supertest `GET /api/docs/assets/swagger-ui.css` returns status 200.
  - Supertest `GET /api/lists` retains default CSP (`Content-Security-Policy: default-src 'self'`).
- **TAS-23 (Automated schema validity and coverage)**:
  - Execute `@apidevtools/swagger-parser.validate()` against the generated specification and assert no validation errors.
  - Assert that all operational routes (`GET /healthz`, `GET /api/lists`, `POST /api/lists`, `GET /api/lists/{listId}/tasks`, `POST /api/lists/{listId}/tasks`, `PATCH /api/tasks/{id}`, `DELETE /api/tasks/{id}`, `POST /api/tasks/{id}/complete`, `POST /api/tasks/{id}/reopen`) are registered in `spec.paths`.
  - Assert that `spec.paths["/metrics"]` is `undefined`.

## Risks

| Risk | Severity | Mitigation |
|---|---|---|
| Route drift between actual Express route implementations and OpenAPI specifications | Medium | Automated route coverage test in `server/tests/openapi.test.ts` asserts every non-meta route exists in the spec. |
| Global CSP conflict preventing Swagger UI stylesheet rendering | Medium | Route-scoped middleware on `/api/docs` selectively overrides CSP for documentation routes while leaving global security baseline untouched; asserted in `openapi.test.ts`. |
| Memory bloat or per-request latency from OpenAPI schema generation | Low | Pre-computes specification object and JSON string once at module initialization in `server/src/docs/openapi.ts`. |
| Unintended exposure of internal metrics | Low | `/metrics` is excluded from the registry and verified absent in `openapi.test.ts`. |

## Out of scope

- Documenting the internal `/metrics` endpoint.
- Automated client SDK generation or npm package distribution.
- External OAuth/JWT authentication schemes.
- Custom Swagger UI themes or branding beyond standard CSP-compliant rendering.

## Open questions

None. All route requirements, error codes, response shapes, CSP directives, and test criteria are concrete and resolved.
