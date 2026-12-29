# Upstream sync: design & runbook

How the cachemoney/machinist fork absorbs changes from owainlewis/machinist — forever — without
losing fork-only work. Decided 2026-12-29 (grill-with-docs session); see the ADRs for rationale.

## Summary & purpose

The fork is a standing one-way consumer of upstream: it always syncs from upstream, adds its own
features on top (opencode harness, configurable kuberunner, CI tooling), and never contributes
back. Every sync is a true merge commit through the full verification gate; the homelab
tracks the gated fork `main` via its Daily Update Channel (homelab ADR 0015).

## Architecture decisions locked

| Decision | Where |
| --- | --- |
| One-way consumer; fork features never upstreamed | [ADR 0001](../adr/0001-one-way-downstream-fork.md) |
| Syncs land as merge commits (never squash/rebase) through the full gate | [ADR 0002](../adr/0002-upstream-syncs-land-as-merge-commits.md) |
| dist is regenerated from merged src, never hand-merged | [ADR 0003](../adr/0003-dist-is-regenerated-never-merged.md) |
| Deploys are deliberate at the fork-main gate; the homelab channel tracks gated commits | [ADR 0004](../adr/0004-deploys-are-deliberate.md) |
| The fork's CI verifies Linux; the macOS job stays upstream-only | [ADR 0005](../adr/0005-fork-ci-verifies-linux.md) |

## The sync runbook

1. **Prep**: `git fetch upstream` (remote `upstream` is configured). Branch from `origin/main`
   (e.g. `feat/sync-upstream-<date>`).
2. **Merge**: `git merge upstream/main`. Expect conflicts only in `internal/controlplane/web/dist/`
   (generated bundles); every tracked source file should auto-merge — that cleanliness is a
   hazard, not a verdict.
3. **Resolve dist**: take upstream's dist tree wholesale, then **rebuild dist from the merged
   src** (web build; see Justfile) and commit the rebuild. Never hand-resolve bundle markers,
   never keep one side's dist without rebuilding.
4. **Gate — `just check`**: run until 0. The fork's UI/Go harness parity test is the tripwire
   for semantic drift between the harness registry and the UI.
5. **Gate — focused review**: fresh read-only reviewer on `git diff origin/main...HEAD` scoped to
   the harness/factory overlap (harness registry, factory agent validation, shared test files),
   per the code-review skill + PRINCIPLES/SECURITY, no author context. Fix confirmed P1/P2 and
   re-run `just check`.
6. **PR**: push the branch; PR with a Conventional Commit title. Required checks: Linux,
   PostgreSQL 16, check — the fork's ci.yml has no `macos` job (ADR 0005).
7. **Merge as a merge commit**: `gh pr merge <n> --merge --match-head-commit <reviewed-sha>` —
   `--merge`, not `--squash` (ADR 0002 is the documented deviation from the squash rule).
8. **Parent workspace**: push the submodule, then commit and push the parent pin bump.

## Known hazards, handled by the gate

- Upstream's harness registry work (codex_sandbox, `CodexWorkspaceWrite`, cross-harness override
  validation) lands next to the fork's opencode harness; validate that merged validation treats
  opencode correctly.
- Both sides edit shared test files (`harness_test.go`, `factory_test.go`, `consolidated_test.go`)
  — merged tests must compile and pass.
- `ARCHITECTURE.md` was edited by both sides; read the merged result for coherence.
- Toolchain: `.mise.toml` pins Go 1.26.6, identical to upstream `go.mod` — verified aligned.
- `.github/workflows/ci.yml` is fork-divergent: `workflow_dispatch` trigger, no `macos` job
  (ADR 0005). Resolve upstream edits toward the fork shape.

## Deployment tail (the channel follows the gate)

No per-sync deploy work. Once a gated sync merges to fork `main`, the homelab's Daily Update
Channel (homelab ADR 0015) absorbs it on its next run — within a day: resolve fork main HEAD to
an exact version, build control-plane and runner in lockstep, runtime-smoke, digest-pin, land
behind the standing PR; any failure skips the day and the cluster keeps Last-Known-Good. A
manual `MACHINIST_COMMIT` bump remains the out-of-band path (channel skip, pinned rollback).
Anything the homelab must not absorb yet is held at the fork-main gate, not downstream;
see ADR 0004.

## Out of scope

- Contributing fork work upstream (rejected — ADR 0001).
- Auto-roll automation triggered from inside the fork (rejected — ADR 0004); the homelab's
  Daily Update Channel is the accepted downstream.
- Scheduled/calendar syncs (on-demand is the chosen cadence; at least per upstream minor release).
- Nightly tags and upstream's non-mainline branches.

## Notes

- The stray T3 checkpoint ref (`refs/t3/orchestration-v2/checkpoints/...` at `a44922f`) is
  tooling-local, points at no branch, and does not affect the sync.
- Upstream's `WORKFLOW.md` squash rule and AGENTS.md standing authorization apply to feature PRs;
  sync PRs deviate deliberately per ADR 0002.
