---
control_id: F-20261201-openapi-3-1-specification-and-interactiv
kind: plan-app-source
repo: agentic-sdlc-demo/app-source
team: taskslist
drafted_by: shaheenks@shaheenks.altostrat.com
previous:
  path: features/F-20261201-openapi-3-1-specification-and-interactiv/design.md
  commit: 8f8e0d420c048efee458a9962e1c013b0a8c4e59
jira:
- TAS-33
- TAS-34
- TAS-35
- TAS-36
- TAS-37
approved_by: shaheenks@shaheenks.altostrat.com
approved_at: '2026-12-01T13:26:20Z'
approved_in: chat
---

# TAS-33: plan for agentic-sdlc-demo/app-source

| | |
|---|---|
| Design | features/F-20261201-openapi-3-1-specification-and-interactiv/design.md |
| Stories | TAS-34 (3 points), TAS-35 (3 points), TAS-36 (2 points), TAS-37 (2 points) |
| Feature Size | S (10 points total across 4 user stories) |
| Repository | agentic-sdlc-demo/app-source (changes on agentic-sdlc/feature/F-20261201-openapi-3-1-specification-and-interactiv) |

## Summary

This plan introduces an OpenAPI 3.1 specification for the Tasklist API, serves interactive Swagger UI documentation at `/docs/` (resolving assets locally from `swagger-ui-dist` and safely redirecting `/docs` to `/docs/` via `req.originalUrl`), isolates Content Security Policy (CSP) headers to documentation routes, prevents documentation routes from falling through to the React SPA handler, and integrates automated spec linting via Redocly CLI into npm scripts and CI.

## Changes

| File | Change | Story |
|---|---|---|
| `docs/openapi.yaml` | New: OpenAPI 3.1.0 specification defining paths (`/api/lists`, `/api/lists/{listId}/tasks`, `/api/tasks/{id}`, `/api/tasks/{id}/complete`, `/api/tasks/{id}/reopen`, `/healthz`, `/metrics`), query parameters, request bodies with 100kb limit, error shapes, and component schemas. | TAS-34 (3 points) |
| `redocly.yaml` | New: Redocly CLI lint configuration extending the standard `recommended` ruleset to enforce OpenAPI 3.1 rules and standards. | TAS-36 (2 points) |
| `package.json` | Update: Add `@redocly/cli` to `devDependencies`, add `\"lint:spec\": \"redocly lint docs/openapi.yaml --config redocly.yaml\"`, and update `\"lint\"` script to run `npm run lint:spec && npm run lint --workspaces`. | TAS-36 (2 points) |
| `server/package.json` | Update: Add `swagger-ui-dist` to `dependencies`, add `yaml` to `devDependencies`, and update `\"build\"` script to copy `../docs/openapi.yaml` into `dist/openapi.yaml`. | TAS-35 (3 points), TAS-34 (3 points) |
| `server/src/@types/swagger-ui-dist.d.ts` | New: Ambient TypeScript type definition declaring `getAbsoluteFSPath(): string` for module `swagger-ui-dist`. | TAS-35 (3 points) |
| `server/src/routes/docs.ts` | New: Express router mounted at `/docs` setting scoped CSP headers (`script-src 'self' 'unsafe-inline'`, `style-src 'self' 'unsafe-inline'`), registering custom HTML handlers for `/` and `/index.html` *before* mounting static assets to prevent serving the default Swagger Petstore UI, delivering raw spec at `/openapi.yaml` (inspecting filesystem errors and converting `ENOENT` errors into `AppError(404, \"not_found\", ...)` before calling `next(err)` for standard JSON error handling), redirecting `/docs` to `/docs/` with HTTP 302 by checking `req.originalUrl` to prevent infinite redirect loops, and serving static assets locally from `swagger-ui-dist` with `{ index: false }`. | TAS-35 (3 points) |
| `server/src/app.ts` | Update: Mount `docsRouter` at `/docs` before web static middleware; update SPA regex from `/^(?!\\/api).*/` to `/^(?!\\/(?:api|docs)(?:$|\\/)).*/` to enforce path boundaries and prevent documentation 404s from rendering the React SPA shell. | TAS-35 (3 points) |
| `Dockerfile` | Update: Add `COPY docs ./docs` to `server-build` stage before running `npm run build --workspace=server` so the spec file is available for the dist build. | TAS-35 (3 points) |
| `.github/workflows/ci.yml` | Update: Add OpenAPI linting step (`npm run lint:spec`) to the `build-test` CI job. | TAS-36 (2 points) |
| `server/tests/docs.test.ts` | New: Vitest and Supertest integration tests verifying `/docs/` HTML rendering with local assets, `/docs` trailing-slash redirect to `/docs/` (HTTP 302) via `req.originalUrl`, `/docs/openapi.yaml` delivery and `ENOENT` to 404 `AppError` conversion delegation to `next(err)`, YAML parsing validation using `yaml`, `/docs/invalid` 404 JSON isolation, scoped CSP headers, and preservation of SPA `index.html` serving for non-API and non-Docs client routes (e.g., `/lists/some-uuid`). | TAS-37 (2 points) |

## Order of work

1. **Specification authoring and lint configuration (TAS-34, TAS-36)**:
   - Create `docs/openapi.yaml` with OpenAPI 3.1.0 syntax describing all 8 REST endpoints, 2 operational endpoints (`/healthz`, `/metrics`), query parameters, and component schemas (`ErrorResponse`, `List`, `Task`, `ListCollection`, `TaskCollection`, `CreateListRequest`, `CreateTaskRequest`, `PatchTaskRequest`).
   - Create `redocly.yaml` extending the `recommended` ruleset.
   - Add `@redocly/cli` to root `devDependencies` in `package.json`, and add `\"lint:spec\"` and updated `\"lint\"` scripts. Verify with `npm run lint:spec`.

2. **Server dependencies and type declarations (TAS-35, TAS-34)**:
   - Add `swagger-ui-dist` to `dependencies` and `yaml` to `devDependencies` in `server/package.json`.
   - Create `server/src/@types/swagger-ui-dist.d.ts` so TypeScript compiles under `strict: true` and `rootDir: src`.
   - Update `server/package.json` `\"build\"` script to include `cp ../docs/openapi.yaml dist/openapi.yaml`.

3. **Documentation router implementation and app mounting (TAS-35)**:
   - Implement `server/src/routes/docs.ts`:
     - Apply router middleware setting `Content-Security-Policy: default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data:;`.
     - Trailing slash redirect: Check `req.originalUrl` to safely detect a missing trailing slash and redirect `/docs` to `/docs/` explicitly using HTTP 302, preventing infinite redirect loops.
     - Custom HTML route registration: Register `GET /` and `GET /index.html` *before* mounting static assets, returning custom HTML rendering Swagger UI targeting `/docs/openapi.yaml`. Ensure assets (`swagger-ui-bundle.js`, `swagger-ui-standalone-preset.js`, `swagger-ui.css`) are loaded strictly from `/docs/` static assets without external public CDNs.
     - Route `GET /openapi.yaml`: Resolve spec path in development (`../../../docs/openapi.yaml`) and production (`../openapi.yaml`), returning YAML with `Content-Type: application/yaml`. Convert `ENOENT` errors from `res.sendFile` into `AppError(404, \"not_found\", \"Specification file not found\")` before calling `next(err)`.
     - Mount static assets via `express.static(swaggerUiDistPath, { index: false })` *after* custom routes.
     - Allow unmatched `/docs/*` routes to fall through to `notFound` middleware.
   - In `server/src/app.ts`:
     - Import and register `docsRouter` at `/docs`.
     - Update SPA catch-all route regex to `/^(?!\\/(?:api|docs)(?:$|\\/)).*/` to enforce path boundaries.

4. **Packaging and CI workflow updates (TAS-35, TAS-36)**:
   - Update `Dockerfile` `server-build` stage to copy `docs` directory prior to server build.
   - Update `.github/workflows/ci.yml` `build-test` job to run `npm run lint:spec`.

5. **Integration test coverage (TAS-37)**:
   - Implement `server/tests/docs.test.ts` using Vitest, Supertest, and `yaml` following existing patterns in `server/tests/security.test.ts`.
   - Run `npm test --workspace=server` and `npm run lint` across the workspace to verify tests and build.

## Tests

Tests use Vitest and Supertest in `server/tests/docs.test.ts`, extending patterns from `server/tests/security.test.ts`:

- **TAS-34 (3 points - OpenAPI 3.1 Specification completeness)**:
  - Validated via `npm run lint:spec` (runs `redocly lint docs/openapi.yaml --config redocly.yaml`), asserting zero errors and zero warnings.
  - Integration assertion in `server/tests/docs.test.ts` checking that `GET /docs/openapi.yaml` parses valid YAML (parsed using `yaml` dependency) containing required path keys (`/api/lists`, `/api/tasks`, `/healthz`, `/metrics`) and schemas.

- **TAS-35 (3 points - Swagger UI delivery, redirection, CSP scoping, SPA isolation)**:
  - `GET /docs/`: Expect status 200, header `Content-Type` matching `text/html`, response body containing `<div id=\"swagger-ui\"></div>` and `SwaggerUIBundle`, and assert that asset tags load strictly from local `/docs/` paths backed by `swagger-ui-dist` with no external CDN dependencies.
  - `GET /docs`: Expect status 302 redirecting to `/docs/`, verifying safe trailing-slash detection via `req.originalUrl` without infinite loops.
  - `GET /docs/openapi.yaml`: Expect status 200, `Content-Type` containing `yaml`, matching the file contents of `docs/openapi.yaml`. Verify missing file `ENOENT` errors convert to `AppError(404, \"not_found\", ...)` and return standard JSON 404 responses.
  - `GET /docs/nonexistent`: Expect status 404 with JSON error `{ error: { code: \"not_found\", message: \"Resource not found\" } }` instead of SPA index HTML.
  - Non-API and non-Docs SPA client route preservation: `GET /lists/some-uuid` expects status 200 with `Content-Type` matching `text/html` serving `index.html`.
  - Scoped CSP assertion: Verify `res.headers[\"content-security-policy\"]` on `GET /docs/` contains `'unsafe-inline'` for script and style, while `GET /api/lists` and `GET /healthz` retain strict `default-src 'self'`.

- **TAS-36 (2 points - Automated schema validation in CI and npm scripts)**:
  - Verified by running `npm run lint:spec` in repository root.
  - Deliberately passing invalid YAML schema to Redocly CLI yields non-zero exit code.
  - CI execution step in `.github/workflows/ci.yml` under `build-test` job ensures lint failure breaks the PR build.

- **TAS-37 (2 points - Docs integration suite)**:
  - All test cases above reside in `server/tests/docs.test.ts`, executed as part of `npm run test --workspace=server`.

## Risks

- **Swagger UI asset resolution and spec retrieval in Docker / production**: Mitigated by explicit build step `cp ../docs/openapi.yaml dist/openapi.yaml`, `COPY docs ./docs` in Dockerfile, deterministic path fallback in `docs.ts`, serving assets locally from `swagger-ui-dist` static mount without external CDN dependencies, converting `ENOENT` errors to `AppError(404, \"not_found\", ...)`, and test verification.
- **CSP regression on non-doc routes**: Mitigated by applying CSP overrides strictly inside `docsRouter` middleware, accompanied by regression assertions in `server/tests/docs.test.ts` for `/api/lists`.

## Out of scope

- Fetching Swagger UI JavaScript or CSS assets from external CDNs (all assets must be bundled and served locally via `swagger-ui-dist`).
- Runtime request/response payload validation against the OpenAPI spec.
- Automated client SDK generation or TypeScript interface generation.
- Authentication or API key schemes in `securitySchemes`.
- Changes to existing REST API URL structures, error formats, or database schema.

## Open questions

None. The specification schema, route structure, CSP policy, and CI linting tooling are fully defined by the approved design.
