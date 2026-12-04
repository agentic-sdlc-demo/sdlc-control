---
control_id: F-20261204-starred-tasks-and-top-pinning
run_id: ci_quality_review:55ffd2c8ffaae7a71330cd5e
action: quality_findings
at: '2026-12-04T19:22:18Z'
by: system:sdlc-bot
repo: agentic-sdlc-demo/app-source
pull_request: 8
threshold: major
findings:
- severity: major
  location: web/src/App.tsx:174
  problem: The retry mechanism in the error state is broken because it directly invokes
    loadLists() instead of a dedicated retry handler. loadLists only fetches lists
    and sets activeListId, but does not explicitly load tasks. If activeListId is
    already set to the same value (the most common case for a task-fetching failure),
    the activeListId useEffect is never triggered, leaving the task list completely
    blank on retry.
  evidence: 'web/src/App.tsx line 174: <ErrorState message={errorMessage} onRetry={loadLists}
    />'
  fix: Re-introduce a handleRetry function that first awaits loadLists() and then
    explicitly calls loadTasks(), and set onRetry={handleRetry}.
- severity: major
  location: Pull Request Title
  problem: The pull request title lacks any Jira issue reference / story key (e.g.
    TAS-39), violating traceability requirements.
  evidence: 'PR title: ''[agentic-sdlc] Starred Tasks and Top Pinning'''
  fix: Update the pull request title to prepend or append the relevant story key (e.g.,
    '[TAS-39] [agentic-sdlc] Starred Tasks and Top Pinning').
---
