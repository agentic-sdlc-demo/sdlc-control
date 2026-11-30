---
control_id: F-20261130-starred-tasklists-and-list-switcher
run_id: ci_quality_review:86de4382cf825df1007bb03b
action: quality_findings
at: '2026-11-30T13:33:27Z'
by: system:sdlc-bot
repo: agentic-sdlc-demo/app-source
pull_request: 6
threshold: major
findings:
- severity: blocker
  location: web/src/App.tsx:4
  problem: 'The ''ApiError'' import from ''./api/client'' was removed in the modified
    imports block, but ''ApiError'' is still used extensively throughout App.tsx for
    type checking in catch blocks (e.g., ''err instanceof ApiError''). This will lead
    to a runtime ''ReferenceError: ApiError is not defined''.'
  evidence: In web/src/App.tsx, ApiError was removed from the imports list on lines
    4-15 but is still referenced on lines 46, 73, 102, 114, 126, etc.
  fix: Restore 'ApiError' to the curly braces import list from './api/client' in web/src/App.tsx.
- severity: major
  location: Pull Request Title
  problem: The pull request title carries no Jira key of a story or feature (such
    as TAS-24), violating the traceability rule.
  evidence: The title is '[agentic-sdlc] Starred Tasklists and List Switcher'
  fix: Prepend the Jira epic/feature key to the PR title, e.g., '[TAS-24] Starred
    Tasklists and List Switcher'.
---
