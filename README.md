# CollectOps sample application

CollectOps is the fictional collection application used by ResolveAI for evidence-based investigation and safe patch review.

- `backend/` contains the FastAPI service and seeded defects.
- `frontend/` contains the Next.js dashboard.
- `business-rules/` contains the fictional organisation policy.
- `trusted-tests/` contains regression expectations kept outside the agent's writable sandbox workspace.

The collection total, daily report, and productivity calculations intentionally fail the corresponding trusted tests until reviewed fixes are applied. The 19:00 calling restriction is an intentional policy rule.
