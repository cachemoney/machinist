# 0005: The fork's CI verifies Linux — the platform it deploys to

Upstream's CI gates every PR on Linux, macOS and PostgreSQL 16 jobs with a `check` job that
requires all three (upstream WORKFLOW.md). The fork deploys machinist to exactly one platform:
Linux containers. The homelab runs it on k3s from linux/amd64 images built by the Daily Update
Channel (homelab ADR 0015), and local development already runs the full `just check` suite on
the developer's macOS machine.

So the fork's ci.yml drops the `macos` job. The fork's required checks are `Linux checks`,
`PostgreSQL 16 tests` and `check`. ci.yml also keeps the `workflow_dispatch` trigger added
during the 2026-12-29 sync, when GitHub was dropping push and pull_request events for the
fork and manual dispatch was the only way to run CI.

## Consequences

- The gate is the deliberate deploy control point (ADR 0004); it now verifies the platform the
  homelab runs, not one the fork never ships to.
- ci.yml is fork-divergent. On syncs where upstream edits it, resolve toward the fork shape:
  `workflow_dispatch` present, no `macos` job.
- The fork's Actions set is deliberately small: `ci.yml` and `legacy-pg-compat.yml` run here.
  The upstream delivery workflows stay disabled at the repository level — `deploy-gke` (fires
  on every completed main CI run toward a GKE the fork never uses), `pages` (publishes the
  marketing site), `release` (tag-triggered) disabled manually, and `nightly` fork-disabled —
  rather than edited in the tree, so upstream changes to them merge cleanly and remain inert.
  Re-enable only by amending this ADR.
- Upstream's WORKFLOW.md keeps listing macOS as required; the fork's deviation lives here and
  in the sync runbook, not in a rewritten WORKFLOW.md (same pattern as ADR 0002's squash
  deviation).
- macOS regressions would surface in local `just check`, not CI. If the fork ever ships a
  darwin artifact, reinstate the job by amending this ADR.
