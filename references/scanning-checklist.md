# Scanning Checklist

Follow these detection tables systematically. Do NOT run scripts — use Glob, Read, and Grep to detect each category.

## 1. Language Detection (via manifest files)

| Manifest File | Language |
|---|---|
| `package.json` | JavaScript/TypeScript |
| `tsconfig.json` | TypeScript (confirm) |
| `pyproject.toml` | Python |
| `setup.py` / `setup.cfg` | Python |
| `Cargo.toml` | Rust |
| `go.mod` | Go |
| `*.csproj` / `*.sln` | C# / .NET |
| `Gemfile` | Ruby |
| `build.gradle` / `build.gradle.kts` | Java/Kotlin |
| `pom.xml` | Java |
| `mix.exs` | Elixir |
| `pubspec.yaml` | Dart/Flutter |
| `composer.json` | PHP |
| `Package.swift` | Swift |
| `*.xcodeproj` / `*.xcworkspace` | iOS/macOS (Swift/ObjC) |

## 2. Framework Detection (via config files)

| Config File | Framework |
|---|---|
| `next.config.*` | Next.js |
| `nuxt.config.*` | Nuxt |
| `vite.config.*` | Vite (check deps for React/Vue/Svelte) |
| `angular.json` | Angular |
| `svelte.config.*` | SvelteKit |
| `astro.config.*` | Astro |
| `remix.config.*` | Remix |
| `gatsby-config.*` | Gatsby |
| `vue.config.*` | Vue CLI |

### Framework Detection (via dependency names)

| Dependency | Framework |
|---|---|
| `fastapi` | FastAPI |
| `flask` | Flask |
| `django` | Django |
| `express` | Express.js |
| `hono` | Hono |
| `nestjs` or `@nestjs/*` | NestJS |
| `rails` | Ruby on Rails |
| `phoenix` | Phoenix (Elixir) |
| `actix-web` | Actix Web (Rust) |
| `axum` | Axum (Rust) |
| `gin-gonic/gin` | Gin (Go) |
| `fiber` | Fiber (Go) |
| `spring-boot` | Spring Boot |
| `laravel` | Laravel (PHP) |

### Frontend Library Detection (via dependency names)

| Dependency | Library |
|---|---|
| `react` / `react-dom` | React |
| `vue` | Vue |
| `svelte` | Svelte |
| `@angular/core` | Angular |
| `solid-js` | Solid |
| `preact` | Preact |
| `htmx.org` | HTMX |

## 3. Package Manager Detection (via lockfiles)

| Lockfile | Package Manager |
|---|---|
| `pnpm-lock.yaml` | pnpm |
| `yarn.lock` | yarn |
| `package-lock.json` | npm |
| `bun.lockb` / `bun.lock` | bun |
| `uv.lock` | uv |
| `poetry.lock` | poetry |
| `Pipfile.lock` | pipenv |
| `Cargo.lock` | cargo |
| `go.sum` | go modules |
| `Gemfile.lock` | bundler |
| `composer.lock` | composer |

## 4. Test Framework Detection

| Config / File Pattern | Test Framework |
|---|---|
| `jest.config.*` or `"jest"` in package.json | Jest |
| `vitest.config.*` or `vitest` in deps | Vitest |
| `playwright.config.*` or `@playwright/test` in deps | Playwright |
| `cypress.config.*` or `cypress` in deps | Cypress |
| `pytest.ini` or `[tool.pytest]` in pyproject.toml | pytest |
| `conftest.py` in tests/ | pytest (confirm) |
| `.rspec` | RSpec |
| `phpunit.xml` | PHPUnit |
| `*_test.go` files | Go testing |
| `*_test.rs` files or `#[cfg(test)]` | Rust testing |

### Test Directory Patterns

- `tests/`, `test/`, `__tests__/`, `spec/`
- `*.test.{ts,js,tsx,jsx}`, `*.spec.{ts,js,tsx,jsx}`
- `test_*.py`, `*_test.py`
- `*_test.go`, `*_test.rs`

## 5. ORM / Database Detection

| Dependency / File | ORM/Database |
|---|---|
| `sqlalchemy` | SQLAlchemy |
| `alembic` / `alembic.ini` | Alembic (migrations) |
| `prisma` / `schema.prisma` | Prisma |
| `drizzle-orm` / `drizzle.config.*` | Drizzle |
| `typeorm` | TypeORM |
| `sequelize` | Sequelize |
| `mongoose` | Mongoose (MongoDB) |
| `django.db` | Django ORM |
| `activerecord` | ActiveRecord (Rails) |
| `ecto` | Ecto (Elixir) |
| `diesel` | Diesel (Rust) |
| `gorm` | GORM (Go) |
| `supabase` in deps | Supabase |
| `migrations/` directory | Database migrations present |

## 6. Auth Pattern Detection

| Dependency / File | Auth System |
|---|---|
| `next-auth` / `@auth/*` | NextAuth / Auth.js |
| `passport` | Passport.js |
| `@supabase/auth-helpers` | Supabase Auth |
| `firebase-admin` / `firebase/auth` | Firebase Auth |
| `clerk` / `@clerk/*` | Clerk |
| `django.contrib.auth` | Django Auth |
| `devise` | Devise (Rails) |
| `bcrypt` + `jsonwebtoken` in deps | Custom JWT auth |

## 7. CI/CD Detection

| File / Directory | CI/CD System |
|---|---|
| `.github/workflows/*.yml` | GitHub Actions |
| `.gitlab-ci.yml` | GitLab CI |
| `Jenkinsfile` | Jenkins |
| `.circleci/config.yml` | CircleCI |
| `Dockerfile` | Docker |
| `docker-compose.*` | Docker Compose |
| `vercel.json` or `"vercel"` in deps | Vercel |
| `netlify.toml` | Netlify |
| `fly.toml` | Fly.io |
| `render.yaml` | Render |
| `railway.json` | Railway |
| `Procfile` | Heroku |
| `terraform/` or `*.tf` | Terraform |
| `k8s/` or `*.yaml` in deploy/ | Kubernetes |

## 8. Linter/Formatter Detection

| File | Tool |
|---|---|
| `.eslintrc.*` / `eslint.config.*` | ESLint |
| `.prettierrc*` / `prettier.config.*` | Prettier |
| `biome.json` / `biome.jsonc` | Biome |
| `.flake8` / `[tool.flake8]` | Flake8 |
| `[tool.ruff]` in pyproject.toml | Ruff |
| `[tool.black]` in pyproject.toml | Black |
| `[tool.mypy]` in pyproject.toml / `mypy.ini` | mypy |
| `rustfmt.toml` | rustfmt |
| `clippy.toml` | Clippy |
| `.rubocop.yml` | RuboCop |
| `.golangci.yml` | golangci-lint |

## 9. MCP Server Detection

Read these files for MCP server configuration:
- `~/.claude/config.json` → global MCP servers
- `.claude/config.json` (project-level) → project-specific MCP servers

In each, look for the `mcpServers` key. For each server, extract:
- Server name
- What it provides (infer from name and command/args)

### Common MCP Server Capabilities

| Server Name Pattern | Capability | Relevant To |
|---|---|---|
| `playwright` | Browser automation, screenshots, testing | QA, Developer |
| `context7` | Live documentation fetching | Research, Developer |
| `postgres` / `mysql` / `sqlite` | Database queries | Developer, Research |
| `github` | GitHub API operations | Merge, Research |
| `slack` | Team messaging | Orchestrator |
| `filesystem` | File system access | All agents |
| `puppeteer` | Browser automation | QA, Developer |
| `brave-search` / `web-search` | Web search | Research |
| `memory` | Persistent memory | All agents |

## 10. Existing Skills Detection

Glob `~/.claude/skills/*/SKILL.md` and read the `description` field from each skill's YAML frontmatter.

### Common Skill-to-Agent Mappings

| Skill Pattern | Relevant To |
|---|---|
| `agent-browser` / `webapp-testing` | QA (browser testing) |
| `frontend-design` | Developer (UI quality) |
| `skill-creator` | Orchestrator (self-improvement) |
| `docx` / `pdf` | Developer (document generation) |
| `create-rules` | Research (codebase analysis) |

## 11. Key Directories (2 levels deep)

Run `ls` or use Glob to identify:
- Source root: `src/`, `app/`, `lib/`, `pkg/`, `internal/`, `cmd/`
- Tests: `tests/`, `test/`, `__tests__/`, `spec/`, `e2e/`
- Config: `config/`, `.config/`, `settings/`
- Migrations: `migrations/`, `alembic/`, `prisma/migrations/`, `db/migrate/`
- Public/static: `public/`, `static/`, `assets/`, `dist/`, `build/`
- CI/CD: `.github/`, `.docker/`, `deploy/`, `infra/`
- Documentation: `docs/`, `doc/`

## 12. Git History Context

Run `git log --oneline -20` to understand:
- Recent work focus areas
- Commit message conventions (conventional commits? free-form?)
- Active contributors
- Default branch name (`git branch --show-current` or `git symbolic-ref refs/remotes/origin/HEAD`)
