# GHA workflow execution — certification checklist

Status: planner certified by tests; live execution **not yet enabled**
in staging. Local Docker verification (no Kubernetes) succeeded on
2026-12-23 — see below. This document records what is proven and the
exact operator steps to enable it.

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

## Local Docker verification (2026-12-23, no Kubernetes)

The server was run as a plain `rust:1.90-bookworm` container
(`cargo run --release`, source mounted at `/src`, Docker socket mounted)
with `BUILD_SERVER_GHA_WORKFLOW_EXECUTION_ENABLED=true`, a local
`SERVER_AUTH_SECRET`, `BUILD_SERVER_ALLOWED_REPO_PREFIXES` and a
`rust-verify`-only profile rule for `atto-studio/atto-harness.rs`.
A local `nerdctl` shim translated the `nerdctl run` invocations to
`docker run` (dropping the containerd namespace and prepending a cargo
`PATH` export, which `/etc/profile` in the rust image otherwise
overwrites). The work root was a host directory mounted at the same
absolute path inside the container so nested `docker run` bind mounts
resolve.

Evidence:

- Authenticated `GET /gha/workflows/capabilities` reported
  `"executionEnabled": true` with 15 profiles; unauthenticated
  requests returned `401`.
- `POST /gha/workflows/runs` with a pinned `actions/checkout@<40-hex>`
  workflow for `atto-studio/atto-harness.rs` at
  `11fa229aa0a29894050cabbc10089f463426ee88` was accepted (`202`,
  `executable: true`, profile `rust-verify`) and completed:
  run `gha-1798046245148-1`, build `build-1798046245149-1`, status
  `succeeded`. The build log shows `cargo fmt --all -- --check`,
  `cargo clippy --locked --all-targets --all-features -- -D warnings`,
  and `cargo test --locked --all-targets --all-features` all exiting
  0 (25 + 6 + 14 tests passed).
- The same workflow with mutable `actions/checkout@v4` was rejected
  with `422` ("must use an exact 40-hex commit SHA").

This proves the execution path end to end without Kubernetes, but it
is **not** staging enablement: the live deployment still needs the
operator steps above, and the `nerdctl` shim is a local test aid, not
part of the production path.
