# Role Mapping — Team Composition Guidance

This file provides guidance for deciding team composition. The 4 base agents are always created. Specialist agents are created dynamically based on scan results.

## Base Agents (Always Created)

### Research Agent
**Mission**: Gather full situational context before any other agent acts.

Context to extract:
- Key directories and their purposes
- README / CLAUDE.md content summary
- Git history (recent commits, active work, commit conventions)
- Config file locations and contents
- Existing test coverage
- Available MCP servers for context gathering (e.g., context7 for live docs, web search)
- Available skills that could aid research

### Developer Agent
**Mission**: Sole code author on the team.

Context to extract:
- Language version and coding conventions from linter configs
- Import patterns (absolute vs relative, barrel exports)
- Build command, dev server command, run command
- Framework-specific patterns (from `{stack}-patterns.md`)
- ORM/database access patterns
- Environment variables (names, not values)
- Relevant MCP servers (database, docs)
- Relevant skills (frontend-design, etc.)

### QA Agent
**Mission**: Verify and validate — never write code.

Context to extract:
- Test command(s) and flags
- Test directory structure
- Existing test count (approximate)
- CI checks that run on PR
- Type checking command if applicable
- Lint command
- MCP servers for testing (Playwright for browser tests)
- Skills for testing (webapp-testing, agent-browser)

### Merge Agent
**Mission**: Git operations only — never write code.

Context to extract:
- Default branch name
- PR template location if any
- Commit message conventions (from git history)
- Files to never stage (.env, credentials, lockfiles, secrets)
- Branch naming conventions
- Protected branches

## Specialist Agent Guidance

Use this table as guidance — not rigid rules. Create specialists ONLY when the codebase signals a genuine need.

| Project Signal | Suggested Specialist | Focus | Permission |
|---|---|---|---|
| Server framework (FastAPI, Express, NestJS, Django, Rails, etc.) | API Scout | Endpoints, routes, schemas, middleware, auth flows | Read-only |
| Frontend framework (React, Vue, Svelte, Angular, etc.) | Component Scout | Component tree, props, state management, routing, design system | Read-only |
| Both frontend + backend in same repo | Architecture Scout | Cross-layer data flow, API contracts, shared types | Read-only |
| iOS/Android/React Native/Flutter | Screen Scout | View hierarchy, navigation graph, native APIs, platform-specific patterns | Read-only |
| Appium/Detox/Maestro in deps | Element Scout | UI element inventory, accessibility IDs, interaction patterns, XML structure | Read-only |
| pandas/torch/sklearn/tensorflow | Data Scout | Datasets, pipelines, model architecture, feature engineering, data flow | Read-only |
| Terraform/Pulumi/CDK dominant | Infra Scout | Resources, dependency graph, env configs, deployment topology | Read-only |
| Multiple packages/workspaces (monorepo) | Package Scout | Cross-package deps, shared utils, build order, version alignment | Read-only |
| Complex codebase + high quality bar | Engineer | Architecture review, code quality, security audit, issue creation | Read-only (can create issues) |
| Heavy migrations/complex schema | Schema Scout | Table relationships, migration history, query patterns, indexes | Read-only |
| WebSocket/event-driven/pub-sub | Event Scout | Event flows, message schemas, pub/sub topology, handler mapping | Read-only |
| GraphQL API | Schema Scout (GraphQL) | Type definitions, resolvers, query complexity, N+1 patterns | Read-only |
| Microservices (multiple services dirs) | Service Scout | Service boundaries, API contracts, shared libs, communication patterns | Read-only |

### When NOT to Create Specialists

- Simple CLI tool or script → 4 base agents are sufficient
- Single-file project → Research agent handles all discovery
- Project with < 20 files → specialists add overhead without value
- When you're unsure → start with base agents only; the team can always be regenerated

### Creating Multiple Specialists

Appropriate when:
- Fullstack monorepo: Component Scout + API Scout
- ML platform: Data Scout + API Scout
- Mobile with custom backend: Screen Scout + API Scout
- Complex enterprise: Engineer + Schema Scout + API Scout

Limit to 3 specialists max — more than that fragments knowledge too much.

## MCP-to-Agent Mapping

| MCP Capability | Primary Agent | Secondary Agent |
|---|---|---|
| Browser automation (Playwright, Puppeteer) | QA | Developer |
| Documentation (context7) | Research | Developer |
| Database queries (postgres, mysql, sqlite) | Developer | Research |
| GitHub API | Merge | Research |
| Web search (brave-search, etc.) | Research | — |
| File system | All | — |
| Messaging (Slack, etc.) | Orchestrator | — |

## Skill-to-Agent Mapping

| Skill Category | Primary Agent | How to Use |
|---|---|---|
| Testing skills (webapp-testing, agent-browser) | QA | Include in QA's Tools section |
| Frontend design skills | Developer | Include in Developer's Tools section |
| Documentation skills (docx, pdf) | Developer | Include if project generates docs |
| Code analysis skills (create-rules) | Research | Include in Research's investigation tools |
| Deployment skills | Merge | Include if project has deploy pipeline |
