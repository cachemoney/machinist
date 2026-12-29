# 0004: Deploys are deliberate — the control point is the fork-main gate

Fork syncs land on fork `main` whenever upstream is absorbed (ADR 0002). The homelab runs
machinist built from a resolved fork commit by its Daily Update Channel (homelab-infra
ADR 0015): daily at 09:00 UTC the channel resolves `cachemoney/machinist@refs/heads/main`
HEAD to an exact version (never a floating tag), builds the control-plane and runner images
in lockstep, runtime-smokes them, and lands the new digest pins as a single commit behind
one standing PR. Any failure skips the day; the cluster keeps Last-Known-Good.

The deliberate control point is therefore fork `main`: nothing reaches the homelab except
commits that passed the full verification gate (ADR 0002). Merging a sync through the gate
IS the deploy decision — the operator knows the homelab absorbs the merge within a day.
The channel downstream of the gate is trusted machinery, not a second decision.

This ADR originally required a hand-written `MACHINIST_COMMIT` bump per deploy and rejected
any auto-roll. That contradicted homelab ADR 0015, which already enrolls machinist in the
daily channel. Reconciled 2026-12-29 (sync design session, Q7): keep the channel;
deliberateness lives at the fork-main gate.

## Consequences

- Sync cadence and deploy cadence stay decoupled in the way that matters: the gate decides
  what may deploy; the channel decides only when it lands (within a day of the merge).
- If a synced change must not reach the homelab yet, the operator holds the merge — not a
  deploy.
- Auto-bump workflows and floating builds inside the fork remain rejected; the channel's
  exact-version resolution and digest pinning are the required discipline downstream.
- To restore strict per-deploy intent, un-enroll machinist in homelab-infra (amending
  homelab ADR 0015, as its own rules require); the fork-side gate is unchanged.
