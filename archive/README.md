# Archive

Everything here is superseded and kept for reference only. None of it is maintained, and some internal links are broken.

## Original (v1.0) development plan

A 12 to 16 week, six-phase, team-based plan that assumed PostgreSQL, Redis, Socket.io, and cloud hosting. Replaced by [`../DEVELOPMENT_PLAN.md`](../DEVELOPMENT_PLAN.md) (v2.0), which targets a single local laptop and a milestone-based approach.

- `DEVELOPMENT_PLAN_PHASE1.md` to `DEVELOPMENT_PLAN_PHASE6.md`
- `DEVELOPMENT_PLAN_METRICS.md`, `DEVELOPMENT_PLAN_RESOURCES.md`, `DEVELOPMENT_PLAN_SOLO_WITH_BOB.md`
- `DEVELOPMENT_PLAN_v1_index.md`, `IMPLEMENTATION_ROADMAP.md`

## Earlier bye-pairing and 128-fighter documents

Written before the v2.1 decisions (local deployment, bye always a pass, all byes in round 1, round lifecycle, corrected loser's round counts). Their still-valid content now lives in the core documents.

| File | Replaced by |
|---|---|
| `BYE_PAIRING_FEATURE.md`, `BYE_PAIRING_FLOW.md` | [`../REQUIREMENTS.md`](../REQUIREMENTS.md) FR-3.2 to FR-3.6 and FR-3.5.1; [`../ARCHITECTURE.md`](../ARCHITECTURE.md) Section 7.2. Note: these files count bye-pairing matches incorrectly (they create one match per missing bye fighter; the correct count is the number of recipients without a bye fighter divided by two). |
| `128_FIGHTER_SUPPORT_SUMMARY.md`, `128_FIGHTER_INTEGRATION_SUMMARY.md` | [`../REQUIREMENTS.md`](../REQUIREMENTS.md) FR-1.5, FR-3.x, FR-4.x; [`../ARCHITECTURE.md`](../ARCHITECTURE.md) Section 7.1. They state the old loser's round counts (7/9/11/13; the correct counts are 6/8/10/12), multi-round byes, and a 2-fighter minimum. |
