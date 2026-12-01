# Architect → Implementer handoff contract

Use this when writing a new batch or correction document. The task file must be understandable to a fresh Implementer session with access to the same repository. Be concise; omit sections that genuinely do not apply, but never omit the goal, acceptance criteria, permissions, or reporting contract.

## Storage and naming

Prefer an established project planning directory. Otherwise use:

- `docs/agent-handoffs/<task-slug>/batch-01.md` — approved batch brief
- `docs/agent-handoffs/<task-slug>/batch-02.md` — later batch
- `docs/agent-handoffs/<task-slug>/fix-b01-r01.md` — first review corrections

Choose stable, short names. Do not create a new meta-document for every small decision. Do not automatically commit temporary handoff artifacts unless project policy calls for it. Paths must be real and reachable from the Implementer's checkout; when environments are separate, transfer the actual brief instead of assuming a shared filesystem.

## Minimum batch-brief shape

```markdown
# <Task> — Batch <N>
Status: APPROVED FOR IMPLEMENTATION
Baseline: <branch and known base SHA, or 'Implementer: report actual baseline'>

## Outcome and scope
<What success looks like; explicit exclusions. Link the authoritative spec/requirements.>

## Approved decisions and invariants
<Only decisions that change implementation behavior; exact business/security/data rules.>

## Work items and contracts
<Logical steps, affected boundaries, interfaces/dependencies, ordering; file hints as helpful, not false certainties.>

## Acceptance criteria
- [ ] <Observable behavior, including important negative/edge cases>

## Verification
<What focused tests to add/run, crucial integration paths, when broader suite is warranted; no automatic repeated full suite.>

## Parallelism and scope control
<Independent workstreams + ownership/integration rules, or 'Single worker preferred'.>
<Decisions to escalate; forbidden actions (e.g. deploy, push, migrations without authorization).>

## Delivery
<Implement in repo; cohesive local commits; no push. Return the standard copyable Architect report in chat including baseline, HEAD, changes, exact test evidence, deviations, risks, and unresolved items.>
```

Do not overspecify implementation line-by-line when the Implementer can safely choose details. Include literal values or exact schema decisions when ambiguity would cause a business defect. If your brief depends on a separate spec, link its path and identify which document wins on conflict.

## Fix brief

Use the same contract but **narrow the scope** to numbered review findings. For each finding, provide: severity, file/behavior, reproduction or evidence, expected correction, required focused regression test, and allowed touch points. Preserve already-accepted decisions. Do not mix unrelated polish into a fix wave.

## Copy-paste launch pointer

Prefer a 2–4-line message such as:

```text
Use the abdullah-implementer skill. In this repository, read and execute `docs/agent-handoffs/<task-slug>/batch-01.md` as the authoritative approved brief.
Implement fully, commit coherent local changes, do not push, and return the copyable Architect review report in chat.
Escalate only consequential design/scope blockers; otherwise work autonomously.
```

The pointer refers to the *actual saved filename*, not a generic placeholder. If the file cannot be created, present the full brief in chat and disclose that no local file was saved.
