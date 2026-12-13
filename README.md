# CollectOps sample application

CollectOps is the fictional collection application used by ResolveAI for evidence-based investigation and safe patch review.

- `backend/` contains the FastAPI service and seeded defects.
- `frontend/` contains the Next.js dashboard.
- `business-rules/` contains the fictional organisation policy.
- `trusted-tests/` contains regression expectations kept outside the agent's writable sandbox workspace.

The collection total, daily report, and productivity calculations intentionally fail the corresponding trusted tests until reviewed fixes are applied. The 19:00 calling restriction is an intentional policy rule.

## Run with ResolveAI

The supported local Compose stack lives in the companion ResolveAI repository. From that repository run `scripts/start-local.ps1`, then open `http://localhost:3001`. Its API is on `http://localhost:8001`; `GET /health` checks the process and `GET /ready` checks its database. `scripts/test-local.ps1` checks the fixture through the platform's read-only investigation tools. The stack applies migrations and seeds sample records at startup. `scripts/reset-demo.ps1` restores the sample records.

The trusted tests are expected to expose three separate defects in this baseline: pending payments enter the collection total, the daily report uses a UTC boundary, and failed calls enter the productivity count. Keep the business rules and trusted tests outside any candidate patch workspace. A proposed fix should pass its targeted regression without making another passing test fail. ResolveAI creates draft PRs for human review; it does not merge or deploy them.

## Check ResolveAI from the sample dashboard

The CollectOps home page includes three request starters: investigate the collection total, define a weekly collector report, and explain the configured calling window. Each opens the ResolveAI request form with a suggested prompt. The collection comparison is calculated from the current payment API response, so it changes with the sample data. Submitting a prompt creates a real ResolveAI request; results depend on the actual workflow. Set `RESOLVEAI_WEB_URL` for a non-local ResolveAI address (the local default is `http://localhost:3000`).
