---
control_id: F-20261201-openapi-3-1-specification-and-interactiv
run_id: ci_quality_review:705f584ee284f95f6a9fef94
action: quality_findings
at: '2026-12-01T19:15:49Z'
by: system:sdlc-bot
repo: agentic-sdlc-demo/app-source
pull_request: 7
threshold: major
findings:
- severity: major
  location: Title
  problem: The pull request title does not carry any JIRA key of a story or feature,
    violating the traceability requirement.
  evidence: 'Title: [agentic-sdlc] OpenAPI 3.1 Specification and Interactive Documentation'
  fix: Rename the pull request title to include the JIRA key, e.g., '[TAS-33] OpenAPI
    3.1 Specification and Interactive Documentation'.
- severity: major
  location: docs/openapi.yaml:521
  problem: The specific error codes ('validation_error', 'not_found', 'already_done',
    'already_open', 'rate_limited', 'internal_error') are not documented in the ErrorResponse
    schema component, failing to meet the user story's acceptance criteria for TAS-34.
  evidence: In components/schemas/ErrorResponse, the 'code' property has no enum or
    description listing the required error codes.
  fix: Add an enum or list these specific error codes in the description of the 'code'
    property under components/schemas/ErrorResponse.
- severity: major
  location: package.json
  problem: New dependencies (@redocly/cli, swagger-ui-dist, yaml) were added to package.json
    and server/package.json, but package-lock.json was not updated in this pull request.
    This causes lockfile drift and is the reason why the CI build-test job failed.
  evidence: package-lock.json is not modified in the pull request changed files list,
    while package.json and server/package.json are.
  fix: Run 'npm install' locally to update package-lock.json and commit the changes
    to the pull request.
---
