---
control_id: F-20261201-openapi-3-1-specification-and-interactiv
run_id: ci_quality_review:7b9bb21321d2f7024f17e19d
action: quality_findings
at: '2026-12-01T19:35:06Z'
by: system:sdlc-bot
repo: agentic-sdlc-demo/app-source
pull_request: 7
threshold: major
findings:
- severity: major
  location: Pull Request
  problem: The pull request title and description do not contain any Jira keys (e.g.,
    TAS-33), which violates traceability rules.
  evidence: 'Title: ''[agentic-sdlc] OpenAPI 3.1 Specification and Interactive Documentation'''
  fix: Prefix the pull request title with the corresponding Jira story or feature
    key, such as '[TAS-33] [agentic-sdlc] OpenAPI...'.
---
