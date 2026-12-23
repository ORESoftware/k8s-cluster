# GHA workflow execution — certification checklist

Status: planner certified by tests; live execution **not yet enabled**
in staging. This document records what is proven and the exact
operator steps to enable it.

## Certified (tests in `src/gha_workflow.rs` and `src/config.rs`)

- Execution is disabled by default: `BUILD_SERVER_GHA_WORKFLOW_EXECUTION_ENABLED`
  defaults to `false` through `env_bool`, which returns the fallback
  when the variable is unset and rejects every non-affirmative value
  (`false`, `0`, `no`, `off`, garbage). `POST /gha/workflows/runs`
  returns `503` while disabled and records no run.
- Planning is fail-closed: mutable action/repository refs, secrets or
  expression contexts, matrices, reusable workflows, services, job
  containers, environments, working directories, conditions,
  continue-on-error, and mixed-language jobs are rejected before any
  execution. Unknown profiles are rejected, not guessed.
- Plans are deterministic: `plan_id` is stable for identical YAML and
  changes when the YAML changes; jobs execute in topological order
  through fixed, operator-reviewed profiles only.
- Repo/image/namespace allowlists fail closed on empty policy
  (`src/http.rs` tests).

## Staging enablement (operator steps, not yet performed)

1. Set `BUILD_SERVER_GHA_WORKFLOW_EXECUTION_ENABLED=true` on the
   staging deployment only, with the repo/profile allowlists already
   reviewed for that environment.
2. Verify `GET /gha/workflows/capabilities` (authenticated) reports
   `"executionEnabled": true` and the expected profile list.
3. Submit one static, pinned-checkout `cargo test` workflow via
   `POST /gha/workflows/runs`; confirm it is accepted (not `503`/`422`)
   and completes through the fixed `rust-verify` profile.
4. Confirm a mutable-ref workflow still returns `400` and a
   non-executable plan returns `422`.
5. Record the run id and profile in the staging change log, then
   decide on production enablement separately.

Until steps 1–4 are performed and recorded, execution must be
described as disabled, not certified live.
