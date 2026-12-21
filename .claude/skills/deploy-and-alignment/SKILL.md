---
name: deploy-and-alignment
description: Stack alignment with jleechanorg/ai_universe, Firebase Auth config, Cloud Run deploy contract, and production deploy guard for ai_universe_lite.
---

# Deploy Contract & Stack Alignment — ai_universe_lite

## Stack alignment with `jleechanorg/ai_universe`

| Concern | `ai_universe` | `ai_universe_lite` (this repo) |
|---------|---------------|-------------------------------|
| Project | `ai-universe-2025` | `ai-universe-2025` (same) |
| Region | `us-central1` | `us-central1` (same) |
| Registry | `gcr.io/ai-universe-2025/...` | `gcr.io/ai-universe-2025/gem-<id>:<semver>` (same) |
| Auth | Firebase `ai-universe-b3551` | Firebase `ai-universe-b3551` (same) |
| Shared lib | `@ai-universe/mcp-server-utils` | `@ai-universe/mcp-server-utils` (reused via npm workspace) |
| Convo MCP | `ai_universe_convo_mcp` | Reuses same `conversation_*` toolset |
| Frontend | `ai_universe_frontend` (Vite+React) | Adds `<GemEmbed>` + `/gems/:shareToken` route |
| Deploy | `ai_universe/deploy.sh` (cloned) | `deploy.sh` in this repo (cloned pattern) |
| Prod guard | Local `prod` blocked | Local `prod` blocked (mirrored) |
| PR preview | `repo-dev-pr-<N>` | `gem-preview-pr-<N>-<gemId>` |

**Never deviate from this alignment** without explicit Jeffrey approval.

## Firebase Project

| Project | Purpose | ID |
|---------|---------|-----|
| Firebase Auth (all) | User authentication | `ai-universe-b3551` |

- **Auth var:** `AI_UNIVERSE_FIREBASE_PROJECT_ID=ai-universe-b3551`
- **Common mistake:** Using `ai-universe-2025` (the GCP project) for Firebase auth = HTTP 401
- **Local shells:** `~/.bashrc` may have `FIREBASE_PROJECT_ID=worldarchitecture-ai`. Keep AI Universe vars prefixed `AI_UNIVERSE_`.

## Deploy Contract

**Mirror of `jleechanorg/ai_universe/deploy.sh`. Same parameters, same secrets, same prod-guard.**

- **Project:** `ai-universe-2025`
- **Region:** `us-central1`
- **Registry:** GCR (`gcr.io/ai-universe-2025/gem-<id>:<semver>`)
- **Service account:** default compute SA with `roles/secretmanager.secretAccessor`
- **Redis:** opt-in to `ai-universe-redis-dev` / `ai-universe-redis-prod`; default `MCP_SESSION_STORE=memory`
- **Resources:** 1 vCPU, 512Mi memory, 300s timeout, min 0, max 10, concurrency 80, port 8080
- **Env vars (set at deploy time):** `NODE_ENV=production,PORT=8080,MCP_SESSION_STORE=memory,GEM_ID,GEM_VERSION,REF_BUCKET,FIREBASE_PROJECT_ID=ai-universe-b3551,MCP_SERVER_PORT=8080,STORAGE_TYPE=firestore,FIRESTORE_PROJECT_ID=ai-universe-b3551`
- **Secrets (Secret Manager):** `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GEMINI_API_KEY`, `PERPLEXITY_API_KEY`, `OPENROUTER_API_KEY`, `GROK_API_KEY` (whatever the gem needs)
- **Prod-guard:** local `prod` deploys blocked; must use `gem-publish.yml` GitHub Actions with manual approval
- **PR previews:** `gem-preview-pr-<PR_NUMBER>-<gemId>`, 6h auto-cleanup, 1h idle shutoff

## Production Deploy Guard

**Local `prod` deploys are BLOCKED.** This repo mirrors `ai_universe/deploy.sh` lines 162-193.

```bash
if [[ "$ENVIRONMENT" == "prod" ]] && [[ "${GITHUB_ACTIONS:-false}" != "true" ]]; then
    echo "❌ PRODUCTION GEM DEPLOY BLOCKED"
    echo "Use: https://github.com/jleechanorg/ai_universe_lite/actions/workflows/gem-publish.yml"
    exit 1
fi
```

**To deploy to production:** open a PR, get review + approval, then use the `gem-publish.yml` workflow with manual approval. Audit trail in GitHub Actions history.

## Shared-libs Staging

`backend/scripts/prepare_shared_libs.sh` mirrors `ai_universe`'s flow:

1. `cd backend && npm run prepare:shared-libs` — builds each `shared-libs/packages/*/dist` once
2. For each package, copy `package.json` + `tsconfig.json` + `README.md` + `dist/` (NEVER `src/`) into the build context
3. `node scripts/verify-shared-libs-staging.mjs` validates (fails if `src/` accidentally staged)
4. CI gate: build fails if `src/` is in any staged package
