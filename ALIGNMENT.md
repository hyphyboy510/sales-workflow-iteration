# ALIGNMENT — sales-workflow-iteration

> Added by the Swarm Coordinator repo-alignment pass, 2026-12-01 (America/Los_Angeles). Documentation only; no code behavior changes.

| Field | Value |
|---|---|
| Canonical repo | `hyphyboy510/sales-workflow-iteration` (branch `main`) |
| Cloudflare account | ForeverForward (`d51e2866aa3dbe6170822ed213a6bc00`) |
| Worker | `sales-workflow-iteration` (Workflow `sales-workflow`) |
| Domain / URL | workers.dev only; no custom domain. |
| Repo vs. deployed (checked 2026-12-01) | DRIFT, repo is AHEAD. Live Worker (898 bytes, created 2026-11-02) is an older version without `src/workflow.js`, `/audit` or the Workflow binding. |

## Before the first CI deploy
`POST /checkout` triggers a durable Workflow with an unvalidated body and no auth. Today the live version has no Workflow bound, so it is harmless; once this repo deploys it is not. Add auth + input validation first.

## Rules for bots and humans (no drift)

1. **Edit here, in place.** This repo is the one canonical source for the Worker above. Do not start a new repo, a `-v2`, a `-copy` or a `-public` mirror for the same app. Open a branch + PR against `main` instead.
2. **Deploy only from `main` through CI** (`.github/workflows/deploy.yml`). Do not paste code into the Cloudflare dashboard. If someone must hot-fix in the dashboard, copy the deployed script back into this repo in the same day.
3. **Before changing a Worker, diff it against what is live** (download the deployed script and compare) so the repo never silently falls behind the deployed code.
4. **Keep the Solan / Lumari lanes intact.** Solan = the creative / pitch lane. Lumari = the grounded / audit lane. A change that touches one lane should say how the other lane still checks it.
5. **No secrets in this repo.** CI needs two repository secrets: `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` (`d51e2866aa3dbe6170822ed213a6bc00`, account ForeverForward).
6. **Domain move:** `solveriegnhelix.com` is moving to `sovereignhelix.com` (not yet registered as of 2026-12-01). Update routes and canonical URLs only after that domain exists.

Full map of every Worker and repo: `REPO-MAP.md` in the Sovereign Helix ops folder (copied into the PR description).
