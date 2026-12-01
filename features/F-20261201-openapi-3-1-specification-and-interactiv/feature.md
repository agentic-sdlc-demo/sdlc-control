---
control_id: F-20261201-openapi-3-1-specification-and-interactiv
team: taskslist
kind: feature
summary: OpenAPI 3.1 Specification and Interactive Documentation
drafted_by: shaheenks@shaheenks.altostrat.com
approved_by: shaheenks@shaheenks.altostrat.com
approved_at: '2026-12-01T06:20:27Z'
approved_in: chat
---

# Feature: OpenAPI 3.1 Specification and Interactive Documentation

The Tasklist API currently lacks a formal, machine-readable specification and interactive interface, complicating client integration, test development, and endpoint discovery. Frontend developers, backend engineers, and QA teams need clear, single-source-of-truth documentation to build and verify API integrations efficiently. This feature introduces an OpenAPI 3.1 specification covering all existing endpoints, serves interactive Swagger UI documentation at `/docs` with Content Security Policy accommodations, and adds automated CI schema validation.

High-level estimate: S (about 1 to 2 weeks for one engineer, corresponding to 10 story points across 4 user stories): Mapping all route contracts and schemas in YAML and tuning Express CSP headers for Swagger UI assets drive the effort.

## User stories

### Author comprehensive OpenAPI 3.1 specification for all endpoints
As a frontend and backend developer, I want a complete OpenAPI 3.1 YAML document describing all Tasklist routes, so that I have a machine-readable source of truth for request parameters, payloads, and response structures.

Story points: 3 (Comprehensive schema modeling across 8 API routes plus 2 health/metrics routes, query filters, and error shapes against existing Zod definitions)

Acceptance criteria:
- Given the specification file at `docs/openapi.yaml`, when validated against the OpenAPI 3.1 standard, then it parses with zero schema syntax errors.
- Given the routes in `server/src/routes/lists.ts` and `server/src/routes/tasks.ts`, when inspected in `docs/openapi.yaml`, then the following endpoints explicitly specify their HTTP methods, path parameters, query parameters (`limit`, `offset`, `status`, `priority`, `dueBefore`), request bodies (with 100kb payload limit), and response status codes (200, 201, 204, 400, 404, 409, 429, 500):
  - `GET /api/lists`
  - `POST /api/lists`
  - `GET /api/lists/{listId}/tasks`
  - `POST /api/lists/{listId}/tasks`
  - `PATCH /api/tasks/{id}`
  - `DELETE /api/tasks/{id}`
  - `POST /api/tasks/{id}/complete`
  - `POST /api/tasks/{id}/reopen`
- Given operational endpoints in `server/src/routes/health.ts`, when inspected in `docs/openapi.yaml`, then `GET /healthz` and `GET /metrics` are documented with their respective 200 response payloads.
- Given standard error responses defined in `server/src/middleware/errors.ts`, when referenced in `docs/openapi.yaml`, then errors conform to the standard `{ error: { code: string, message: string } }` schema component, documenting specific error codes (`validation_error`, `not_found`, `already_done`, `already_open`, `rate_limited`, `internal_error`).

### Serve interactive Swagger UI documentation with scoped CSP configuration
As a developer or QA engineer, I want to access interactive API documentation at `/docs`, so that I can explore and test endpoints in a browser without CSP violations.

Story points: 3 (Mounting Swagger UI static assets in Express via `server/src/routes/docs.ts`, adjusting CSP headers specifically for `/docs`, and bypassing SPA client route fallbacks)

Acceptance criteria:
- Given a running Express server, when a user sends a `GET` request to `/docs/`, then the server responds with HTTP 200 and renders the Swagger UI HTML shell loaded with `docs/openapi.yaml`.
- Given `GET /docs` without a trailing slash, when requested, then the server redirects to `/docs/`.
- Given an invalid subpath under `/docs/` (e.g. `/docs/invalid`), then the server returns a 404 response rather than falling through to the client SPA route.
- Given the security headers middleware in `server/src/app.ts`, when accessing `/docs/` and its sub-resources, then the Content Security Policy allows Swagger UI required styles and scripts (`script-src 'self' 'unsafe-inline'`, `style-src 'self' 'unsafe-inline'`) while preserving default security headers (`default-src 'self'`) on `/api/*` and Single Page Application (SPA) web routes.
- Given the raw specification endpoint at `/docs/openapi.yaml`, when requested via `GET`, then the raw OpenAPI specification is returned with `Content-Type: application/yaml`.
- Given client-side Single Page Application (SPA) routing regex in `server/src/app.ts`, when a user accesses `/docs` or `/docs/*`, then the request is handled by the documentation router registered before the SPA wildcard route handler.
- Given the multi-stage Dockerfile, when building the production container image, then `docs/openapi.yaml` is copied into the runtime environment so that `/docs` functions correctly in containerized deployments.

### Add CI workflow and npm scripts for OpenAPI linting and schema validation
As an integration engineer, I want automated OpenAPI linting in CI, so that pull requests introducing invalid schemas or breaking specification rules are automatically caught.

Story points: 2 (Redocly CLI integration into root and server `package.json`, plus GitHub Actions CI workflow step)

Acceptance criteria:
- Given the root repository scripts, when executing `npm run lint:spec`, then Redocly CLI (`@redocly/cli`) validates `docs/openapi.yaml` against its configuration (`redocly.yaml`) and reports zero errors and zero warnings.
- Given an invalid or malformed schema entry intentionally added to `docs/openapi.yaml`, when `npm run lint:spec` executes, then the command exits with a non-zero exit code and outputs line-specific diagnostic errors.
- Given pull request CI runs in `.github/workflows/ci.yml`, when a pull request is created or updated, then the workflow runs `npm run lint:spec` and fails if the spec is invalid.

### Add integration test coverage for docs routing and spec delivery
As a backend engineer, I want automated tests verifying documentation endpoints, so that changes to server configuration or middleware do not break documentation availability or security headers.

Story points: 2 (Writing Supertest integration tests in Vitest covering `/docs` rendering, redirect, raw YAML endpoint, 404 handling, and CSP header assertions)

Acceptance criteria:
- Given backend integration tests in `server/tests/docs.test.ts`, when executed with Vitest, then tests verify `GET /docs/` returns HTTP 200 with HTML content.
- Given backend integration tests in `server/tests/docs.test.ts`, when `GET /docs` is called, it redirects to `/docs/` with HTTP 301/302.
- Given backend integration tests in `server/tests/docs.test.ts`, when `GET /docs/openapi.yaml` is queried, then it responds with HTTP 200 and matches the contents of `docs/openapi.yaml`.
- Given CSP assertions in `server/tests/docs.test.ts`, when checking response headers of `GET /docs/`, then headers include CSP directives permitting Swagger UI bundle execution while `GET /api/lists` retains `default-src 'self'`.

## Jira
- Proposed epic: Developer Experience and API Platform: Tooling, documentation, and interface specifications to streamline developer workflows and API adoption.
- Extends open feature: none
- Possible duplicate stories: none

## Out of scope
- Automated client SDK generation or TypeScript client code generation from the OpenAPI spec.
- Express runtime request/response validation against OpenAPI schema definitions (existing Zod validators remain in place).
- Authentication or API key mechanisms in the OpenAPI securitySchemes (the service is currently unauthenticated).
- Changes to existing REST API URI structures, JSON shapes, or status code behaviors.

## Open questions
- None. Spec-first YAML approach, Swagger UI at `/docs`, and CI validation tooling requirements are confirmed.

## Sources
- [CLAUDE.md](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/CLAUDE.md)
- [plan.md](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/plan.md)
- [server/src/app.ts](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/server/src/app.ts)
- [server/src/routes/lists.ts](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/server/src/routes/lists.ts)
- [server/src/routes/tasks.ts](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/server/src/routes/tasks.ts)
- [server/src/routes/health.ts](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/server/src/routes/health.ts)
- [server/src/middleware/errors.ts](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/server/src/middleware/errors.ts)
- [server/tests/security.test.ts](https://github.com/agentic-sdlc-demo/app-source/blob/8f5daa669687671a6c33243f1cde96dafe87d0ef/server/tests/security.test.ts)
