# Implementer → Architect chat report

This is the **copy-paste handoff**. Do not put its only copy in a file. Aim for a concise, reproducible review index; not a transcript, wall of logs, or code dump. Include exact identifiers when available and say `unavailable` rather than inventing them.

```markdown
## Developer summary
<2–5 lines: what changed, why it matters, and whether review is ready.>

--- ARCHITECT HANDOFF REPORT ---
Task / brief: <path to approved batch/fix document>
Status: <READY FOR ARCHITECT REVIEW | IMPLEMENTATION INCOMPLETE | BLOCKED — DECISION REQUIRED>
Repo / branch: <repo identity or path; branch>
Review baseline (BASE): <exact SHA or reason unavailable>
Current HEAD: <exact SHA>
Local state: <clean | modified/untracked paths; preserve existing changes>
Commits: <SHA + concise subject for each relevant commit>

Implemented:
- <changes grouped by outcome, not narrative of every edit>

Acceptance criteria:
- <criterion>: <verified / failed / not verified> — <evidence/reference>

Verification:
- `<exact test/lint/build command>` — <pass/fail, counts/duration if known>
- Not run: <important suites or manual/integration gates omitted and why>

Test changes:
- TDD working tests: <count written; removed, or paths left behind and why>
- Suite added / extended / removed: <counts; runtime impact if measured>
- `<test path or group>` — <the bug it guards; how it was seen to fail; for removals, what still covers it>

Changes to inspect:
- `<path>` — <why it changed>

Deviations / risks / limitations:
- <none, or explicit items with impact and mitigation>

Open blockers or Architect decisions:
- <none, or precise question with preferred option>

Suggested review focus:
- <1–3 actual high-risk contracts or paths>
--- END ARCHITECT HANDOFF REPORT ---
```

The first human summary should be immediately useful even without reading the entire report. The Architect report should support independent review without needing to re-explain this session. Never present test claims from before the final changes as proof of the final code; clearly note when tests were executed relative to commits. If separate workers contributed, integrate and report the **single final review scope**, not disconnected worker summaries.
