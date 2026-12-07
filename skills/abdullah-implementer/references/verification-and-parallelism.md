# Lean verification and safe parallel execution

## Choosing tests by risk, not habit

A sensible progression (stop when confidence is sufficient unless scope/risk requires more):

1. Reproduction/red test for the new behavior or bug; verify meaningful expected failure when feasible.
2. Fastest directly changed unit/feature tests; check assertions actually prove the behavior.
3. Adjacent tests exercising callers, critical conditions, or changed contracts.
4. Narrow integration/contract tests at affected boundaries (DB, API, queue, auth, external adapters) where risk warrants them.
5. Broader suite or CI **once**, only when explicitly required or when the change's blast radius justifies its runtime.

No universal commands: discover the repository's test runner, fixtures, markers, and CI configuration. Use test selection (file, test function, marker, path, impacted package) rather than executing every test repeatedly. Do not use an overly narrow mock-only test to claim a changed database transaction or API boundary is fully verified.

Record exactly which tests ran, pass/fail/skip counts if known, and any unrun suites. Never infer “all tests pass” from a partial run. A failed unrelated baseline test is a disclosed limitation, not an invitation to change unrelated code.

**TDD exceptions:** If a real failure cannot be reproduced locally due to external dependencies, record the limitation, add the closest deterministic regression, and ask for a human/external verification gate when relevant. Avoid fake red tests that fail only because of typos or missing setup.

## Parallel-work decision

Parallelize when **all** of the following are reasonably true:

- Workstreams are independently scoped and parallel speedup outweighs dispatch/merge overhead.
- Interfaces and shared invariants are explicit and stable.
- File/module ownership does not overlap, or true isolated worktrees/branches and a merge plan exist.
- Each worker can return concrete diff/commit and test evidence; one Integrator owns final assembly.

Tell each worker to keep its TDD tests as uncommitted `tdd_scratch` files per [test-design.md](test-design.md) and to report their paths. The Integrator writes the regression suite once, over the combined change.

If tasks share migrations, schema definitions, authentication contracts, broad refactors, or the same central files, prefer serial or architecture-led sequencing. Never run multiple writers against the same working tree without coordination. Use as few workers as genuinely beneficial; do not hardcode an agent count.

## Progress tracking with delegated work

When OpenCode's native `todowrite` tool is available, represent delegated work as bounded outcomes in the **primary session's** list. Mark a delegated milestone in progress when dispatched; update it after receiving evidence and integrating the result, not merely when the subagent exits. Record newly found blockers or necessary follow-up tasks as they arise. General subagents may lack native TODO access by default; the parent must synchronize the visible list. Before the final Architect report, ensure every list item accurately represents completed, remaining, blocked, or intentionally cancelled work. Avoid an extra file-based checklist unless a project specifically requires one.

## Skill/tool cooperation

Superpowers TDD, debugging, execution-plans, or subagent capabilities can be reused as *mechanisms* if available (what happens to TDD tests afterwards follows [test-design.md](test-design.md)). This workflow's scope/ownership and independent Architect review remain the controlling contract: do not accidentally launch redundant independent reviewers inside Implementer workers. Sentry skills or observability tools are optional and should be invoked only when the task touches relevant failure diagnostics or instrumentation.

If a tool is unavailable, execute its essential engineering intent directly rather than blocking solely for the plugin.
