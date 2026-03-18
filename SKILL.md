---
name: team-create
description: "Meta-skill that scans any codebase and generates a project-specific multi-agent team skill. Detects stack, frameworks, MCP servers, existing skills, then dynamically composes a team of Research + Developer + QA + Merge agents plus any specialist agents the codebase needs (API Scout, Component Scout, Schema Scout, Engineer, etc.). TRIGGER when: user says 'team-create', 'create team', 'generate team', 'new agent team', or wants to set up a multi-agent workflow for a project."
---

# Team Create — Dynamic Agent Team Generator

When triggered, YOU become the Team Generator. Follow these 5 phases sequentially.

## Phase 1: SCAN

Scan the codebase at the current working directory AND the user's Claude environment. Read [references/scanning-checklist.md](references/scanning-checklist.md) FIRST — it contains the complete detection tables.

### Codebase Detection

1. **Manifests** — Glob for `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `*.csproj`, `Gemfile`, `build.gradle`, `pom.xml`, `mix.exs`, `pubspec.yaml`
2. **Framework configs** — Glob for `next.config.*`, `vite.config.*`, `nuxt.config.*`, `angular.json`, `svelte.config.*`, `astro.config.*`, `remix.config.*`
3. **Lockfiles** — Glob for `pnpm-lock.yaml`, `yarn.lock`, `package-lock.json`, `uv.lock`, `poetry.lock`, `Pipfile.lock`, `Cargo.lock`, `go.sum`, `Gemfile.lock`
4. **Test configs** — Glob for `jest.config.*`, `vitest.config.*`, `pytest.ini`, `pyproject.toml` [tool.pytest], `playwright.config.*`, `.rspec`, `phpunit.xml`
5. **CI/CD** — Glob for `.github/workflows/*.yml`, `Dockerfile`, `docker-compose.*`, `vercel.json`, `netlify.toml`, `fly.toml`, `render.yaml`
6. **Key directories** — `ls` 2 levels deep from project root
7. **Existing docs** — Read `CLAUDE.md`, `README.md`, `.env.example` if they exist
8. **Git history** — `git log --oneline -20`

### Environment Detection

9. **MCP servers** — Read `~/.claude/config.json` and `.claude/config.json` (project-level) for `mcpServers`
10. **Existing skills** — Glob `~/.claude/skills/*/SKILL.md`, read frontmatter descriptions

### Output

Display a structured scan summary to the user:

```
## Scan Results

### Stack
- Language: {lang} {version}
- Framework: {framework}
- Package Manager: {pm}
- Test Framework: {test_fw}
- CI/CD: {ci}

### Key Directories
{2-level directory listing}

### MCP Servers Available
- {server}: {capability}

### Relevant Skills
- /{skill}: {description}
```

## Phase 2: CLASSIFY + COMPOSE TEAM

Read [references/role-mapping.md](references/role-mapping.md) for guidance on team composition.

**4 base agents** always present: Research, Developer, QA, Merge.

Analyze scan results and decide which **specialist agents** to create. Read the role-mapping reference for signal-to-specialist guidance, but make the final decision based on what THIS codebase actually needs. You may create 0, 1, or multiple specialists.

For each specialist, decide:
- Name (e.g., `api-scout`, `component-scout`, `schema-scout`, `engineer`)
- Mission (what it investigates/produces)
- Search targets (where it looks in the codebase)
- Output format (how it reports findings)

Display the proposed team to the user:

```
## Proposed Team: team-{project}

| Agent | Role | Focus |
|---|---|---|
| Research | Context gathering | {focus} |
| {specialist} | {role} | {focus} |
| Developer | Code authoring | {focus} |
| QA | Verification | {focus} |
| Merge | Git operations | {focus} |

Total: {N} agents
```

## Phase 3: INTERVIEW

Ask 2-3 clarifying questions ONLY if the scan revealed ambiguity:

- Multiple frameworks detected → "Fullstack monorepo or separate projects?"
- Multiple test frameworks → "Prioritize which, or run both?"
- No tests found → "What testing approach for QA?"
- Always ask: "Any conventions or constraints to encode into agent instructions?"
- Always confirm: "Generate team-{project} with {N} agents? (y/n)"

If scan is unambiguous, skip to confirmation only.

## Phase 4: GENERATE

Read [references/orchestrator-primitives.md](references/orchestrator-primitives.md) for enforcement mechanisms that MUST be in every generated skill.

For each file to generate:

1. Read the corresponding template from `templates/`
2. Fill ALL placeholders with project-specific values from the scan
3. Write to `~/.claude/skills/team-{project}/`
4. Verify no `{placeholder}` markers remain in the written file

### Generation Order

```
1. ~/.claude/skills/team-{project}/SKILL.md          ← from templates/orchestrator.md.tmpl
2. ~/.claude/skills/team-{project}/references/research-agent.md    ← from templates/research-agent.md.tmpl
3. ~/.claude/skills/team-{project}/references/{specialist}-agent.md ← from templates/specialist-agent.md.tmpl (one per specialist)
4. ~/.claude/skills/team-{project}/references/developer-agent.md   ← from templates/developer-agent.md.tmpl
5. ~/.claude/skills/team-{project}/references/qa-agent.md          ← from templates/qa-agent.md.tmpl
6. ~/.claude/skills/team-{project}/references/merge-agent.md       ← from templates/merge-agent.md.tmpl
7. ~/.claude/skills/team-{project}/references/{stack}-patterns.md  ← shared reference (write directly, no template)
8. ~/.claude/skills/team-{project}/memory/{agent}.md               ← for every agent
9. ~/.claude/skills/team-{project}/claude/{agent}.md               ← for every agent
```

### MCP/Skills Integration

For each agent, include relevant MCP servers and skills in its "Tools & Integrations" section:
- Research → context7 (docs), web search MCP if available
- Developer → context7, database MCP, relevant coding skills
- QA → Playwright MCP, `/webapp-testing`, `/agent-browser`
- Merge → (typically none beyond git)
- Specialists → whatever MCP/skills match their domain

### Stack Patterns File

Write a `{stack}-patterns.md` shared reference with framework-specific patterns extracted from the scan (import conventions, project structure, common patterns). This gets referenced by Developer and specialist agents.

## Phase 5: VERIFY + REPORT

1. Read back the generated `SKILL.md`
2. Grep for any remaining `{placeholder}` or `{project` markers across all generated files
3. Verify all file paths referenced in SKILL.md actually exist
4. Check that every agent has corresponding `memory/` and `claude/` files

### Idempotency

If `~/.claude/skills/team-{project}/` already exists, ask: "Team skill already exists. Overwrite, update, or cancel?"

### Report

```
## Team Created: team-{project}

Skill location: ~/.claude/skills/team-{project}/
Trigger command: /team-{project}

### Agents ({N} total)
- Research Agent — {focus}
- {Specialist(s)} — {focus}
- Developer Agent — {focus}
- QA Agent — {focus}
- Merge Agent — {focus}

### Files Generated
- SKILL.md (orchestrator)
- {N} agent reference files
- {N} memory files
- {N} claude session files
- 1 shared patterns file

Ready to use: just run /team-{project}
```
