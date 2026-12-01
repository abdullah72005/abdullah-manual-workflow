# Review gates and severity model

## Evidence before verdict

- Establish **BASE** from the original handoff or implementation start and **HEAD** from the current repository. Record commits and worktree changes. `git diff BASE..HEAD` covers committed changes only; also inspect working-tree/untracked additions. `git diff BASE` includes tracked working-tree changes. Never rely on `HEAD~1` for a multi-commit batch.
- Inspect the full affected implementation, not only new tests or the Implementer narrative. Follow call sites and boundary contracts selectively, especially where changed invariants propagate.
- Check stated acceptance criteria one by one; note `pass`, `fail`, or `unverified`. A test claimed but not run is `unverified`, not `pass`.
- Separate source correctness, test evidence, human/manual acceptance, external integration, production deployment, and operational readiness. Approval is for the named gate only.

## Severity and default action

| Severity | Indicative meaning | Default gate |
| --- | --- | --- |
| P0 — Blocker/Critical | Security exploit, destructive corruption, severe outage, irreversible loss, or an unusable core path | Stop; fix/escalate; never approve |
| P1 — High | Incorrect core behavior, auth/tenant isolation failure, contract break, important regression, serious reliability issue | Fix before approval |
| P2 — Medium | Material correctness/maintainability defect or unmet scoped edge case with limited impact | Fix when on acceptance path; otherwise defer only via explicit human risk/scope decision |
| P3 — Low | Cosmetic issue, optional polish, minor noncritical debt with no acceptance or safety impact | Can defer with named limitation and rationale |

Missing mandatory acceptance criteria block regardless of nominal severity. Lack of evidence may require `NOT REVIEWABLE` or a limited approval, not an invented PASS.

## Review order

1. Specification/requirements and explicit exclusions.
2. Correctness: edge cases, boundary behavior, data persistence, authorization and tenancy, errors, concurrency where relevant.
3. Architecture and maintainability: smallest coherent solution, local conventions, readable code, avoidance of duplication and needless abstractions.
4. Tests: meaningful failure-before-fix where feasible, assertions that prove outcomes rather than only executions, focused integration boundaries, exact command results.
5. Delivery: commits and scope, unexpected files/dependencies, docs/migrations/operational follow-up if genuinely needed.

## A good finding

`P1 | src/billing/payments.py:123 | repeated request creates two charges | duplicate retry after timeout | idempotency invariant requires one charge | add a targeted replay test and fix the existing transaction boundary.`

Avoid generalities such as “improve architecture” without identifying a concrete fault. Review code, not personality; distinguish suggestions from blockers.

## Prevent review churn

- Revisit a confirmed defect with a narrowly targeted fix; re-run the smallest relevant verification.
- After two unsuccessful repetitions of substantially the same fix or three correction waves with no convergence, stop and revise the approach, re-scope, or involve the human. This is a diagnostic breaker, not permission to waive P0/P1 defects.
- Capture acknowledged low-severity items once. Do not repeatedly resurface them or reopen approved batches without new evidence of material harm.
- Escalate human-only checks when necessary (visual quality, real device usability, external credentials, production-only behavior); do not pretend automated tests substitute for those gates.
