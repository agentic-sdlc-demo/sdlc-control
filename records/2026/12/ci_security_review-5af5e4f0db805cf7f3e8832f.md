---
control_id: F-20261204-starred-tasks-and-top-pinning
run_id: ci_security_review:5af5e4f0db805cf7f3e8832f
action: security_findings
at: '2026-12-06T07:12:31Z'
by: system:unknown
repo: agentic-sdlc-demo/app-source
pull_request: 12
threshold: major
findings:
- severity: blocker
  location: server/src/adminAuth.ts:5
  problem: Hardcoded administrative credentials ('ADMIN_USER' and 'ADMIN_PASSWORD')
    are stored directly in the source code. Anyone with access to the codebase or
    the endpoint can bypass authentication using these credentials.
  evidence: const ADMIN_PASSWORD = "Tasklist-Admin-2026!";
  fix: Remove the hardcoded credentials and retrieve them from environment variables
    (e.g., process.env.ADMIN_USER and process.env.ADMIN_PASSWORD) or a secure secrets
    manager. Additionally, use crypto.timingSafeEqual for safe comparison to mitigate
    timing attacks.
---
