---
control_id: F-20261201-openapi-3-1-specification-and-interactiv
run_id: ci_quality_review:4fbe47238264d376b351fef4
action: quality_findings
at: '2026-12-01T13:37:38Z'
by: system:sdlc-bot
repo: agentic-sdlc-demo/app-source
pull_request: 7
threshold: major
findings:
- severity: major
  location: Title
  problem: The pull request title or description does not contain a Jira story/feature
    key (e.g., TAS-33), violating the traceability policy.
  evidence: 'Title: ''[agentic-sdlc] OpenAPI 3.1 Specification and Interactive Documentation'''
  fix: Prepend the correct Jira key to the PR title, such as '[TAS-33] [agentic-sdlc]
    OpenAPI 3.1 Specification...'
---
