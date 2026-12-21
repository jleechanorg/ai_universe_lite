# Repository Guidelines — AI Universe Lite

- **Startup file cap & symlinks:** Keep `AGENTS.md` **<=200 lines and <24,000 bytes** (extract detailed specs/checklists into repo-local `.claude/skills/<name>/SKILL.md`). Keep `CLAUDE.md` and `GEMINI.md` directly symlinked to `AGENTS.md`; edit `AGENTS.md` only.

**AI Universe Lite** = Gem registry + builder for AI Universe — shareable MCP servers from a prompt | TypeScript | FastMCP | Cloud Run | GCS | Firestore | Firebase Auth.
**Stack:** `backend/` (TypeScript MCP builder server) | Jest tests | Models: Cerebras, Claude (Sonnet 4), Gemini (2.5 Flash), Perplexity, OpenRouter (via Secret Manager) | GCP Cloud Run deploys.
Use the updated READMEs (`README.md`, `backend/README.md`) as the source of truth for structure, capabilities, and setup details.

## Stack Alignment & Deploy Contract (Summary)

Full alignment table, Firebase Auth notes, Cloud Run deploy contract, prod-guard snippet, and shared-libs staging: `.claude/skills/deploy-and-alignment/SKILL.md`.

- **Never deviate** from `jleechanorg/ai_universe` stack alignment (`ai-universe-2025`, `us-central1`, `gcr.io/ai-universe-2025/gem-<id>:<semver>`, Firebase Auth `ai-universe-b3551`, `@ai-universe/mcp-server-utils`, `conversation_*` toolset, `<GemEmbed>` + `/gems/:shareToken`, cloned `deploy.sh`, mirrored prod-guard, `gem-preview-pr-<N>-<gemId>`) without explicit Jeffrey approval.
- **Auth var:** `AI_UNIVERSE_FIREBASE_PROJECT_ID=ai-universe-b3551` (do not confuse with GCP project `ai-universe-2025` or `~/.bashrc` `FIREBASE_PROJECT_ID=worldarchitecture-ai`).
- **Prod-guard:** Local `prod` deploys are BLOCKED; open a PR, get review + approval, then deploy via `gem-publish.yml` GitHub Actions with manual approval.
- **Shared-libs staging:** Stage `package.json`, `tsconfig.json`, `README.md`, and `dist/` only (NEVER `src/`); CI fails if `src/` is staged (`node scripts/verify-shared-libs-staging.mjs`).

## Skills Integration Protocol

**MANDATORY:** Before starting any task, check both `.claude/skills/` (project, checked in) and `~/.claude/skills/` (user, gitignored) for relevant instructions; treat an absent directory as having no active skills. Follow matching skill instructions precisely (server ops, deployments, API credentials).
- `superpowers-brainstorming` — vendored copy; used by Stage 2 of the gem-builder pipeline
- `gem-create` — user-facing entry point: `/gem-create "<prompt>"`
- `gcp-secret-manager-keys` — how to read API keys from GCP Secret Manager
- `deploy-and-alignment` — stack alignment, Firebase Auth, Cloud Run deploy contract, prod-guard, shared-libs staging

## Project Structure & Module Organization

- `backend/`: FastMCP server (`src/server.ts`) orchestrating the 8-stage gem-builder pipeline; agents, tools, Express middleware, gem REST API.
- `templates/`: deterministic gem-server templates (`server.ts.tmpl`, `tool.ts.tmpl`, `Dockerfile.gem.tmpl`, `cloudbuild.gem.tmpl`, `deploy.gem.sh.tmpl`, etc.).
- `gems/`: generated gem source. `gems/ai-rpg/` is committed as the v1 reference demo; all other `gems/*` paths are gitignored.
- `infra/terraform/`: GCS bucket, GCR repo, Cloud Run service account, Secret Manager bindings.
- `docs/`: architecture, gem-authoring, deploy contract, reference-uploads.
- `scripts/`: operational helpers — `create-gem.sh`, `test-api-keys.sh`, `deploy-gem.sh`.
- `.claude/skills/`: vendored/project skills.
- **File placement:** Backend → `/backend/src/`, Tests → `/backend/src/test/`, Scripts → `/scripts/`, Tools → `/backend/src/tools/`, Agents → `/backend/src/agents/`, Templates → `/templates/`, Generated gems → `/gems/<gemId>/`. Never create files in project root (except config).

## Autonomy, CI & Initiative

**Be HIGHLY AUTONOMOUS. Act first, ask later.** Complete tasks 100% (code → test → fix → commit → push → PR), follow existing `ai_universe` patterns, and fix bugs/issues proactively.
- **Permission NOT required for:** adding tests, fixing bugs/test failures, following conventions, improving error handling/type safety, committing, pushing feature branches, opening PRs, updating docs for changed code.
- **Only ask when:** genuinely ambiguous requirements with multiple valid interpretations, breaking public API changes, major architectural shifts (new services/DB changes), trade-offs with significant downstream impact, or uncertain security-sensitive operations.
- **CI failure rule:** **ANY CI failure MUST be fixed. ZERO excuses.** Never say "pre-existing" or "unrelated" — just FIX IT.

## Zero-Tolerance Policy & Absolute Requirements

- ❌ NEVER return fabricated, placeholder, simulated, or hypothetical code — production-grade only.
- ❌ Avoid describing theoretical implementations without delivering concrete edits.
- ❌ NEVER create files in project root (except config).
- ✅ ALWAYS prefer editing existing files over creating new ones; ALWAYS search first before creating files.
- ✅ If requirements are genuinely unclear AND wrong assumptions would waste significant work, request clarification. Otherwise use best judgment based on codebase patterns.

## Beads Issue Tracking (bd)

Use Beads for issue tracking and git-backed JSONL cross-session memory (`gem-builder-v1` epic, 28 sub-beads in `.beads/`):

```bash
export PATH="$PATH:$HOME/go/bin"
bd ready --json
bd create "Implement feature X" -t feature -p 1 --json
bd dep add <id1> <id2> --type blocks
bd update <id> --status in_progress
bd close <id> --reason "Done"
```

- **Auto-discovery protocol:** Auto-create bugs (P0) for crashes, test failures (P1), missing deps (P1), TODOs (P2). Link with `dep(..., type="discovered-from")`.
- **Session end:** ALWAYS `sync()` or work is LOST.
- **Required checks:** `npm run type-check`, `npm run lint`, `npm run build`, `npm run test`, `npm run test:integration`, security audit. **ALL checks MUST be green to merge — NO exceptions.**

## PR Workflow & Cross-PR Sync

1. Branch from `main`: `git checkout -b feature/<slug>`
2. Code, test, commit (conventional commits: `feat:`, `fix:`, `chore:`, `docs:`, `test:`)
3. Push: `git push -u origin <branch>`
4. Open PR: `gh pr create --base main --head <branch> --title "..." --body-file <file>`
5. Wait for CI green + review approval
6. Merge via squash (default) or merge commit

- **Never merge your own PR for production-impacting changes** — get Jeffrey's review.
- **Cross-PR sync:** When changes require `ai_universe_frontend` (e.g. `<GemEmbed>` + `/gems/:shareToken`), ship the frontend PR as a **separate** cross-repo PR after the gem registry is live.

## Coding Style

- 2-space indentation, TypeScript ESM modules
- PascalCase types, camelCase symbols, kebab-case filenames
- Trailing commas, double-quoted strings
- Zod schemas for all input/output; never trust runtime input
- Self-explanatory code; JSDoc only on public helpers

## Security

- Load all secrets via Secret Manager (`@google-cloud/secret-manager`); never commit real keys
- Per-gem rate limiting (Cloud Run ingress + per-gem service)
- Reference-file uploads: 50 MB/file, 200 MB/gem, MIME whitelist
- Production gem deploys require manual approval via `gem-publish.yml`
- Per-gem soft-delete: share URL returns 410 Gone (recoverable)
- Public visibility promotion: manual via `gem_promote` admin tool (Jeffrey-only, audit-logged)
