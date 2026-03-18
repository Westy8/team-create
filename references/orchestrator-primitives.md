# Orchestrator Primitives

These enforcement mechanisms MUST be included in every generated team skill. They ensure agents stay on track, share context, and retain knowledge across sessions.

## 1. Force-Read Initialization

Every agent prompt MUST start with this preamble (filled with actual paths):

```
MANDATORY FIRST STEP — do this before ANYTHING else:
1. Read your skill file COMPLETELY: ~/.claude/skills/team-{project}/references/{agent}-agent.md
2. Read your durable memory: ~/.claude/skills/team-{project}/memory/{agent}.md
3. Read your session scratchpad: ~/.claude/skills/team-{project}/claude/{agent}.md
Do not skip any file. Do not summarize. Read every line.
If any file is empty or has only template content, that's fine — proceed with your task.
```

This goes at the TOP of every agent prompt the orchestrator constructs, before the context brief and task description.

## 2. Force-Reload

When the orchestrator updates an agent's skill file mid-session, send this message to the agent:

```
RELOAD: Your skill file has been updated. Re-read the following file NOW:
~/.claude/skills/team-{project}/references/{agent}-agent.md

Changes: {brief description of what changed and why}

After re-reading, confirm you've incorporated the changes and continue your current task.
```

## 3. Session Persistence Protocol

Before team shutdown, the orchestrator MUST send each active agent this message:

```
SESSION ENDING — Complete these steps before shutdown:

1. SCRATCHPAD: Write your current session state to:
   ~/.claude/skills/team-{project}/claude/{agent}.md
   Include: current progress, open questions, observations, what you were working on,
   what the next session should pick up.

2. MEMORY: Write validated knowledge to:
   ~/.claude/skills/team-{project}/memory/{agent}.md
   Include: proven patterns, confirmed gotchas, project-specific insights,
   things that worked/failed. Only add knowledge you're confident about.
   APPEND to existing content — never delete previous entries.

3. SKILL PROPOSALS (optional): If you learned something that should change your
   permanent instructions, write a proposal to:
   ~/.claude/skills/team-{project}/claude/{agent}-skill-proposal.md
   Format:
   ---
   ## Proposed Change
   {what to change in references/{agent}-agent.md}

   ## Evidence
   {what happened this session that justifies the change}

   ## Risk
   {what could go wrong if this change is applied}
   ---

4. Confirm completion of all steps.
```

## 4. Dynamic Agent Creation (Orchestrator-Only)

The orchestrator is NOT limited to the pre-generated agent roster. It can create new specialized agents at any point during execution.

### Creation Protocol

1. **Identify the need** — an agent report reveals an uncovered domain, the user requests something outside the current roster, or a task is too cross-cutting for existing agents.

2. **Author the skill file** — Write `references/{new-agent}-agent.md` using:
   - The specialist template at `~/.claude/skills/team-create/templates/specialist-agent.md.tmpl` as structural guide
   - The `/skill-creator` skill for quality standards
   - Project-specific details from the Phase 0 context brief and previous agent reports
   - Relevant MCP servers and skills from the scan (see `~/.claude/skills/team-create/references/scanning-checklist.md`)

   **Quality rules** (from `/skill-creator`):
   - No generic instructions — every line references THIS project's files, stack, conventions
   - Prescriptive commands — "run `pytest tests/ -v`", not "run the test suite"
   - Full context — the agent's skill file IS its entire project knowledge
   - Clear role boundaries — what it can/cannot do
   - Self-improvement paths — memory, scratchpad, and proposal file paths

3. **Initialize persistence files**:
   - `memory/{new-agent}.md` — empty durable memory template
   - `claude/{new-agent}.md` — empty session scratchpad template

4. **Spawn the agent** — standard prompt construction with force-read preamble

5. **Track the new agent** — add it to the active roster so Phase 3 (persistence) and Phase 4 (cleanup) include it

### What the Orchestrator Can Create

No restrictions on agent types. The orchestrator decides based on need:
- Additional scouts for newly discovered domains
- Specialized engineers (security, performance, accessibility)
- Utility agents (docs, i18n, migration, data)
- Domain-specific agents unique to the project
- Even a second Developer agent if parallel code work on independent areas is warranted

### Skill Resources Available to the Orchestrator

| Resource | Location | Purpose |
|---|---|---|
| Specialist template | `~/.claude/skills/team-create/templates/specialist-agent.md.tmpl` | Structural guide for new agents |
| Skill creator skill | `/skill-creator` | Quality standards for skill files |
| Scanning checklist | `~/.claude/skills/team-create/references/scanning-checklist.md` | MCP/skills/stack detection tables |
| Role mapping | `~/.claude/skills/team-create/references/role-mapping.md` | Agent archetype guidance |
| All base templates | `~/.claude/skills/team-create/templates/*.md.tmpl` | Can use any as a starting point |

## 5. Self-Improvement Safety Rules

### Write Permissions

| Agent | Can Write | Cannot Write |
|---|---|---|
| Any agent | `memory/{own-agent}.md` | `memory/{other-agent}.md` |
| Any agent | `claude/{own-agent}.md` | `claude/{other-agent}.md` |
| Any agent | `claude/{own-agent}-skill-proposal.md` | `references/*.md` directly |
| Orchestrator | All `references/*.md` files | — |
| Orchestrator | New `references/{agent}-agent.md` files | — |
| Orchestrator | New `memory/{agent}.md` + `claude/{agent}.md` | — |
| Orchestrator | `SKILL.md` (with caution) | — |

### Proposal Review Process

After collecting all agent proposals during shutdown:

1. Read each `claude/{agent}-skill-proposal.md`
2. Evaluate against session outcomes — did the proposed change address a real problem?
3. If validated, apply the change to `references/{agent}-agent.md`
4. If rejected, note why in `memory/{agent}.md` so the agent knows
5. Delete the proposal file after processing

### Safety Invariants

- **Never delete existing learnings** — only append or refine in memory files
- **Memory is durable** — accumulates across sessions, represents validated knowledge
- **Claude (scratchpad) is session-scoped** — overwritten each session, represents transient state
- **Proposals require orchestrator review** — no agent can change its own instructions unilaterally
- **All changes are tracked** — orchestrator logs what proposals were applied/rejected

## 6. Orchestrator Phase Structure

Every generated orchestrator SKILL.md must follow this phase structure, aligned with the official Claude Code Agent Teams API.

### Phase 0: Context Gathering
- Read CLAUDE.md / README.md at project root
- Read git log for recent work
- Read project-specific config files
- Read agent memory files from prior sessions
- Synthesize a context brief

### Phase 1: Team Setup + Task Planning
- **TeamCreate** → get team_name
- Read each agent's reference file from `references/`
- **TaskCreate** for each work item WITH DEPENDENCIES:
  - Research task: no deps (runs immediately)
  - Specialist task(s): depend on Research
  - Developer task: depends on Research + Specialists
  - QA task: depends on Developer
  - Merge task: depends on QA
- Confirm task graph + team roster with user

### Phase 2: Parallel Spawn + Coordinate
- **Spawn ALL teammates upfront** — do NOT wait for one to finish before spawning the next
- Task dependencies control execution order automatically (Research runs first because it has no deps; others wait for their deps to resolve)
- Each teammate's prompt includes: force-read preamble + context brief + role assignment + inter-agent messaging instructions
- **Teammates message each other directly** via SendMessage (Research → Developer, Specialist → Developer, Developer → QA, QA → Merge)
- Lead receives all messages automatically and can intervene/redirect
- Handle QA FAIL: send failure details to Developer via SendMessage, Developer fixes + marks new task complete, QA re-verifies (max 3 loops)
- Spawn additional teammates dynamically if needed (see Dynamic Agent Creation)

### Phase 3: Session Persistence
- SendMessage the persistence protocol to each active teammate
- Wait for all confirmations
- Process skill proposals from `claude/*-skill-proposal.md`

### Phase 4: Cleanup (STRICT ORDER)
1. Apply validated proposals to reference files
2. **Ask each teammate to shut down** (they must approve the shutdown request)
3. Wait for all teammates to confirm shutdown
4. **Only after all teammates are shut down**: TeamDelete to clean up team resources
5. Report summary to user

**IMPORTANT**: Always shut down all teammates BEFORE TeamDelete. TeamDelete fails if active teammates exist. Only the lead (orchestrator) runs cleanup — never a teammate.

## 7. Role Boundary Table

Every generated SKILL.md must include this table (adapted for actual agents):

```
| Role | Can Write Code | Can Write Tests | Can Run Tests | Can Git Commit |
|---|---|---|---|---|
| Research | No | No | No | No |
| {Specialist} | No | No | No | No |
| Developer | YES | YES | Yes | No |
| QA | No | No | Yes (read-only) | No |
| Merge | No | No | No | YES |
```

Specialists are always read-only (no code writing, no git). They can write to their own memory/claude files only.

## 8. Message Flow Pattern

Every generated SKILL.md must include a message flow diagram showing both direct teammate messaging and lead coordination:

```
Task dependency flow (shared task list controls ordering):
  research-context (no deps) → {specialist-tasks} (dep: research) → develop-implementation (dep: research + specialists) → qa-verification (dep: develop) → merge-commit (dep: qa)

Direct teammate messaging (via SendMessage):
  Research ──→ Developer (context report, key files, conventions)
  Research ──→ {Specialist}(s) (relevant findings for their domain)
  {Specialist}(s) ──→ Developer (domain report: element maps, API inventory, etc.)
  Developer ──→ QA ("implementation complete, files changed: [list]")
  QA ──→ Developer (on FAIL: specific issues with file:line refs)
  QA ──→ Merge (on PASS: "QA PASS, ready to commit")

Lead coordination (automatic + on-demand):
  All teammates ──→ Lead (messages delivered automatically)
  Lead ──→ Any teammate (redirect, context injection, interventions)
  Lead ──broadcast→ All teammates (sparingly — costs scale with team size)

QA failure loop (max 3 iterations):
  QA sends FAIL to Developer → Developer fixes → Developer sends "ready" to QA → QA re-verifies
  Lead monitors and intervenes if loop exceeds 3 attempts
```

### Key Agent Teams API Notes

- **TeamCreate**: Creates the team, returns team_name. One team per session.
- **TaskCreate**: Creates tasks in the shared task list. Tasks can depend on other tasks. Blocked tasks auto-unblock when deps complete.
- **Agent with team_name**: Spawns a teammate in the team. Each teammate is a full, independent Claude Code session with its own context window.
- **SendMessage**: Teammates message each other directly. Messages are delivered automatically to recipients.
- **Broadcast**: Sends to ALL teammates. Use sparingly — token cost scales with team size.
- **Task claiming**: Teammates self-claim tasks from the shared task list. File locking prevents race conditions.
- **Shutdown**: Ask teammate to shut down (they can approve/reject). Shut down ALL teammates before TeamDelete.
- **TeamDelete**: Cleans up team resources. Fails if active teammates exist. Only the lead runs this.
- **No nested teams**: Teammates cannot create their own teams or spawn their own teammates. Only the lead manages the team.
