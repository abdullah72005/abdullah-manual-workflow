# Abdullah Architect & Implementer

### Two clear roles. One human in control.

A pair of portable agent skills for software engineering: one session plans and independently reviews; another implements an approved, file-based handoff. You choose when each session starts, and you carry the handoff and report between them.

**Manual by design.** These skills do not run Abdullah Orchestrator, start an Implementer on your behalf, or automatically advance a pipeline. They are useful when you want clear boundaries and direct control over each step.

```mermaid
flowchart LR
    H[Human] -->|requirements| A[Architect session]
    A -->|plan and handoff file| H
    H -->|handoff| I[Implementer session]
    I -->|code, tests and report| H
    H -->|report| A
    A -->|review and verdict| H
```

## The roles

| | Abdullah Architect | Abdullah Implementer |
|---|---|---|
| **Owns** | Requirements, design decisions, acceptance criteria and independent review | Implementation, integration, focused verification and a factual report |
| **Produces** | A saved handoff and a short launch prompt; review verdicts and focused fix briefs | Code, test evidence, local commits and a copyable Architect handoff report |
| **Does not do** | Automatically launch or supervise the Implementer; silently take over implementation | Override consequential design decisions or claim Architect approval |

The skills are model-, language- and framework-agnostic. They work with your project's instructions and existing tools. Optional parallel work by the Implementer is subject to your permission and the capabilities of your environment.

## Get started

### 1. Install the skills

Clone the repository and copy both skill directories into your agent's global skills directory. For Codex:

```bash
git clone https://github.com/abdullah72005/abdullah-manual-workflow.git
mkdir -p ~/.codex/skills
cp -R abdullah-manual-workflow/skills/abdullah-architect ~/.codex/skills/
cp -R abdullah-manual-workflow/skills/abdullah-implementer ~/.codex/skills/
```

On Windows PowerShell:

```powershell
git clone https://github.com/abdullah72005/abdullah-manual-workflow.git
New-Item -ItemType Directory -Force "$HOME\.codex\skills" | Out-Null
Copy-Item -Recurse abdullah-manual-workflow\skills\abdullah-architect "$HOME\.codex\skills\"
Copy-Item -Recurse abdullah-manual-workflow\skills\abdullah-implementer "$HOME\.codex\skills\"
```

For Claude Code, copy the same two folders into `~/.claude/skills` instead.

The testing rule and the optional `abdullah-skills` picks come from the personal `abdullah-skills` skill in `~/.agents/skills/abdullah-skills`. Without it, the implementer uses the short testing fallback in [test-design.md](skills/abdullah-implementer/references/test-design.md).

These commands assume the destination names are not already installed. Back up or remove older copies deliberately before replacing them. For other agents, copy the directories into their supported skills location. Reload your agent or start a new session if the skills do not appear.

### 2. Plan with the Architect

Open an Architect session in your project and provide the task:

```text
Use $abdullah-architect to plan this task and write an implementation handoff:
<describe the outcome and relevant constraints>
```

The Architect investigates, resolves consequential decisions, saves a brief in the repository and gives you a short prompt for the Implementer.

### 3. Implement in a separate session

Start a separate Implementer session in the same project and paste the Architect's prompt. For example:

```text
Use $abdullah-implementer to execute the approved handoff at
<path-to-handoff>. Return the Architect handoff report in chat.
```

The Implementer reads the brief, makes the changes, runs appropriate checks and returns a report with evidence and Git state. It does not push or deploy without authorization.

### 4. Return for independent review

Bring the report to the Architect session. The Architect checks the actual changes and relevant evidence against the brief, then gives a verdict: **APPROVED**, **APPROVED WITH KNOWN LIMITATIONS**, **CHANGES REQUIRED**, **BLOCKED**, or **NOT REVIEWABLE**. If fixes are needed, carry the focused correction brief back to an Implementer session and repeat.

## How this differs from Abdullah Orchestrator

These skills are a **manual workflow**. The human opens the sessions, moves the handoffs and controls transitions. Abdullah Orchestrator is a separate automated workflow with its own supervisor and MCP tools. Installing these skills does not require it, and invoking them does not implicitly start it. You can explicitly choose the orchestrator instead when that is the workflow you want.

## Repository map

```text
skills/
  abdullah-architect/
    SKILL.md              # Role, handoff and review workflow
    references/           # Handoff contract and review gates
    agents/openai.yaml    # Codex skill metadata
  abdullah-implementer/
    SKILL.md              # Execution and reporting workflow
    references/           # Report and verification guidance
    agents/openai.yaml    # Codex skill metadata
```

## Working principles

- **A real contract:** the saved handoff carries scope, constraints and acceptance criteria.
- **Independent review:** the Architect checks the actual diff and evidence, not just a summary.
- **Focused verification:** run the checks that answer the relevant questions; report what was not verified.
- **Honest boundaries:** escalation is for material decisions, and a review verdict states exactly what passed.
- **Human agency:** transitions between the two roles remain yours to initiate.

---

Built for deliberate software delivery, one handoff at a time.
