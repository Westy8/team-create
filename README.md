# `/team-create` — Auto-Generate Agent Teams for Any Codebase

A [Claude Code](https://claude.com/claude-code) skill that scans any project and generates a **project-specific multi-agent team** using [Claude Code Agent Teams](https://code.claude.com/docs/en/agent-teams).

You run `/team-create` once on a project. It scans the stack, interviews you briefly, and outputs a fully wired team skill. Then you run `/team-{project}` anytime you want the whole team to spin up — orchestrator, shared task list, split-pane teammates, direct inter-agent messaging, the works.

## What It Does

```
/team-create                        ← run once per project
    ↓
  Phase 1: SCAN        Detects language, framework, tests, CI, MCP servers, existing skills
  Phase 2: COMPOSE     Picks 4 base agents + 0-N specialists based on what the codebase needs
  Phase 3: INTERVIEW   2-3 clarifying questions (skipped if scan is unambiguous)
  Phase 4: GENERATE    Writes all skill files, memory files, session files
  Phase 5: VERIFY      Checks for leftover placeholders, validates all paths
    ↓
~/.claude/skills/team-{project}/    ← generated skill

/team-{project}                     ← run anytime to launch the team
    ↓
  TeamCreate → TaskCreate (with deps) → Spawn all teammates → Monitor → Persist → Cleanup
```

### Base Agents (always created)
| Agent | Role |
|---|---|
| **Research** | Scans codebase, git history, configs — produces context report |
| **Developer** | Sole code author — writes implementation + tests |
| **QA** | Verifies code, runs tests, reports PASS/FAIL — never writes code |
| **Merge** | Git staging + commit on QA PASS — never writes code |

### Specialist Agents (created when the codebase needs them)
| Signal | Specialist |
|---|---|
| Server framework (FastAPI, Express, etc.) | API Scout |
| Frontend framework (React, Vue, etc.) | Component Scout |
| iOS/Android/React Native | Screen Scout |
| Appium/Detox in deps | Element Scout |
| pandas/torch/sklearn | Data Scout |
| Terraform/Docker dominant | Infra Scout |
| Complex schema + migrations | Schema Scout |
| Monorepo / multiple packages | Package Scout |
| High quality bar | Engineer |

The orchestrator can also **create new agents on the fly** mid-session if the task demands it.

## Install

```bash
git clone https://github.com/Westy8/team-create.git ~/.claude/skills/team-create
```

### Requirements

1. **Claude Code v2.1.32+** — check with `claude --version`
2. **Agent Teams enabled** — add this to `~/.claude/settings.json`:

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

That's it. No dependencies, no build step.

## Usage

### Generate a team for your project

```bash
cd /path/to/your/project
claude
> /team-create
```

Claude scans your codebase, shows you the detected stack + proposed team, asks 2-3 questions, and generates everything to `~/.claude/skills/team-{project}/`.

### Launch the team

```bash
cd /path/to/your/project
claude
> /team-{project}
```

This spins up the orchestrator, creates the Agent Team (split panes!), builds a shared task list with dependencies, spawns all teammates, and coordinates the full pipeline.

### Example: FastAPI backend

```
> /team-create

## Scan Results
- Language: Python 3.11
- Framework: FastAPI
- Package Manager: uv
- Test Framework: pytest
- DB: SQLAlchemy 2.0 + Alembic

## Proposed Team: team-order-api (6 agents)
- Research, API Scout, Schema Scout, Developer, QA, Merge

Generate? (y/n)
```

Then later:

```
> /team-order-api
```

Full team launches in split panes, Research runs first, scouts investigate in parallel, Developer implements, QA verifies, Merge commits.

## File Structure

```
team-create/
├── SKILL.md                              # Main 5-phase flow
├── references/
│   ├── scanning-checklist.md             # What to detect (12 categories)
│   ├── role-mapping.md                   # Agent composition guidance
│   └── orchestrator-primitives.md        # Enforcement mechanisms
└── templates/
    ├── orchestrator.md.tmpl              # Generated SKILL.md template
    ├── research-agent.md.tmpl            # Research agent template
    ├── specialist-agent.md.tmpl          # Dynamic specialist template
    ├── developer-agent.md.tmpl           # Developer agent template
    ├── qa-agent.md.tmpl                  # QA agent template
    └── merge-agent.md.tmpl              # Merge agent template
```

### What gets generated

```
~/.claude/skills/team-{project}/
├── SKILL.md                    # Orchestrator — TeamCreate, TaskCreate, spawn, coordinate
├── references/
│   ├── research-agent.md       # Project-specific investigation targets
│   ├── {specialist}-agent.md   # 0-N specialists based on scan
│   ├── developer-agent.md      # Coding conventions, build commands, framework patterns
│   ├── qa-agent.md             # Test commands, verification checklists
│   ├── merge-agent.md          # Never-stage list, commit format, branch conventions
│   └── {stack}-patterns.md     # Shared framework reference
├── memory/                     # Durable knowledge (persists across sessions)
└── claude/                     # Session scratchpad (overwritten each session)
```

## Key Features

- **Dynamic team composition** — only creates specialists the codebase actually needs
- **MCP-aware** — detects your MCP servers (Playwright, context7, database, etc.) and maps them to the right agents
- **Skills-aware** — finds your existing Claude skills and includes relevant ones in agent instructions
- **Session persistence** — agents write memory + scratchpad files; knowledge grows over time
- **Self-improvement** — agents can propose changes to their own instructions (reviewed by orchestrator)
- **Proper Agent Teams API** — uses TeamCreate, TaskCreate with dependencies, SendMessage for direct inter-agent communication, split-pane display

## Optional: Split Panes

For the best experience, teammates show in split panes. Add to `~/.claude/settings.json`:

```json
{
  "preferences": {
    "tmuxSplitPanes": true
  }
}
```

Requires [tmux](https://github.com/tmux/tmux/wiki) or iTerm2. Without it, teammates run in-process (cycle with Shift+Down).

## License

MIT
