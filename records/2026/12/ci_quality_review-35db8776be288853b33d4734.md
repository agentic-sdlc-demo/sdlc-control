---
control_id: F-20261204-starred-tasks-and-top-pinning
run_id: ci_quality_review:35db8776be288853b33d4734
action: quality_findings
at: '2026-12-06T07:25:06Z'
by: system:unknown
repo: agentic-sdlc-demo/app-source
pull_request: 12
threshold: major
findings:
- severity: major
  location: Pull Request Title & Description
  problem: The pull request title contains no Jira key, and both the title and description
    incorrectly state that a 'seeded vulnerability' (basic auth with a hard-coded
    password) has been added. The actual branch code contains no admin endpoints or
    hardcoded credentials, and instead implements the 'Starred Tasks and Top Pinning'
    feature (TAS-39) perfectly. This mismatch violates traceability guidelines and
    introduces severe confusion.
  evidence: 'PR Title: ''Test: seeded vulnerability for the exit gate (do not merge)''
    and Description references to ''DEC-0018'''
  fix: Update the pull request title to include a Jira key (e.g., '[TAS-39] Implement
    Starred Tasks and Top Pinning') and revise the description to accurately represent
    the starred tasks implementation, removing references to any non-existent basic
    auth vulnerability.
---
