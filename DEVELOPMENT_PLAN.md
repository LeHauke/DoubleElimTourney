# SCA Heavy Combat Tournament System
## Development Plan

**Version:** 2.5
**Date:** 2026-12-21
**Status:** Planning complete; ready to begin implementation (M0)
**Supersedes:** the 6-phase, team-based plan (v1.0, 2026-05-02), now in [`archive/`](archive/)

This plan builds the system described in [REQUIREMENTS.md](REQUIREMENTS.md) (v2.5) using the design in [ARCHITECTURE.md](ARCHITECTURE.md) (v2.5). Requirement IDs (FR-x, NFR-x) refer to that document.

---

## 1. Approach

The system runs on **one laptop** that serves the admin device and spectator devices over a local network (REQUIREMENTS C-7). The plan reflects that:

- **Build the bracket engine first, on its own.** All the hard rules (bye placement, loser's bracket structure, round lifecycle, rematch avoidance) live in a pure TypeScript module with no database or HTTP. It is tested exhaustively before anything else depends on it.
- **Work in vertical slices.** After the engine, each milestone delivers something usable end to end, so the whole path (register → pair → finalize → score → view) works early.
- **Keep the stack small.** One Node process, one SQLite file, no external services.
- **Test against real use.** The final milestone is a full dry run with a realistic field, run the way a Crown tournament is run.

### Working model

One experienced developer working with IBM Bob. Bob drafts boilerplate, tests, and documentation; the developer owns design decisions, the tournament rules, and review. The effort figures below are estimates for planning, not commitments; see Section 6.

---

## 2. Stack

Chosen in [ARCHITECTURE.md](ARCHITECTURE.md) Section 2; these are the working defaults and can be swapped without changing the engine.

| Layer | Choice |
|---|---|
| Language | TypeScript (strict) throughout |
| Engine | Pure TypeScript package, no I/O |
| Server | Node.js 22 LTS, Express 5, Zod |
| Database | SQLite (WAL mode), Prisma or Drizzle |
| Real-time | Server-Sent Events (spectators), REST for admin actions |
| Web UI | React 19, Vite, TanStack Query, Zustand, Tailwind CSS |
| Drag and drop | dnd-kit (mouse, touch, keyboard) |
| Bracket drawing | SVG/HTML with CSS transforms for pan and zoom |
| Tests | Vitest, fast-check (property-based), Playwright (end to end) |
| CI | GitHub Actions |

### Repository layout

```
DoubleElimTourney/
├── packages/
│   ├── engine/    # pure bracket engine and rules (no I/O)
│   ├── server/    # API, persistence, round lifecycle, SSE
│   └── web/       # admin and spectator UI (PWA)
├── *.md           # design documents at the repo root (see README)
└── archive/       # superseded planning documents
```

---

## 3. Milestones

```
M0  Setup                  ██
M1  Bracket engine         ██████████
M2  Server and persistence ██████
M3  Admin UI               ████████
M4  Bracket view and live  ██████
M5  Local deployment and   ██████
    dry run
```

### M0: Setup

**Goal:** a repo that builds, lints, and tests on every push.

- [ ] Monorepo with `engine`, `server`, `web` packages and strict TypeScript
- [ ] ESLint, Prettier, Vitest, and a GitHub Actions workflow
- [ ] A one-command dev start (`npm run dev`)

**Done when:** CI is green on an empty skeleton.

### M1: Bracket engine

**Goal:** a correct, fully tested engine for every field size from 8 to 128, plus the qualifying pool stage that cuts 129 to 384 fighters to 128. No database, no UI.

**Bracket structure**
- [ ] Define the pure engine API: `EngineState` in, `EnginePlan` out; no database, HTTP, clock, or unseeded randomness (ARCHITECTURE 7.0). Include entry points for initial pairing, challenge selection/closure, swap/assign/undo/reset, round finalize/unfinalize, result recording, progression, pool generation/membership/finalization, and tiebreak creation
- [ ] Bracket size selection (16/32/64/128) and bye count (FR-1.5.1, FR-3.1)
- [ ] Generate the complete bracket graph up front: winner's bracket, loser's bracket (2 × (n − 1) rounds), Grand Finals with the mandatory reset match when needed (the final continues until one finalist has 2 losses), every match carrying `winnerTo` / `loserTo` (FR-4.x). Documented exceptions: challenge-in can under-fill round 1 (empty positions have no match row and resolve as passes or voids in later rounds); the Grand Finals reset match is inserted after GF1 whenever the one-loss finalist wins (FR-4.7). Pairings and drop-in destinations are generated as Draft and committed at finalization (FR-6.8, FR-6.13)
- [ ] Loser's bracket drop-in placement using an optimal minimum-rematch assignment (Hungarian algorithm; at most 64 drop-ins), chosen when the drop-in round is generated and provisional until the round is finalized (FR-5.4.1)

**Pairing and byes**
- [ ] Random, precedence, challenge-in, and manual pairing (FR-2.x)
- [ ] Challenge-in: pair every entrant (leftovers randomly; a bye only for an odd leftover, resolved as an unfought bye credited a win), close the challenge phase on the MOL's command, and allow an under-filled round 1 (FR-2.3.1, FR-2.3.4)
- [ ] Bye assignment, fought and unfought byes only in round 1, never bye-versus-bye, and a match between two tournament fighters is always a regular match (FR-3.4, FR-3.5, FR-3.6)
- [ ] Bye fighters are reusable within round 1; fought byes, unfought byes, and every pass credit one win and no loss; bye fighters are non-entrants with no wins or losses (FR-3.2, FR-3.3, FR-3.5)
- [ ] Dropping a second tournament fighter into a bye slot while Draft converts the match into a regular round 1 match (FR-2.4.7, FR-3.5)
- [ ] Passes and voids in either bracket when under-filled; a pass credits a win and no loss, a void credits neither; round-1 byes are never rewritten as passes/voids; no pass in a full winners' bracket after round 1 (FR-4.8)
- [ ] Swap validation for drag-and-drop: no self-pairing, atomic, rematch flags; rematches avoided whenever an alternative exists and permitted only when unavoidable (typically final rounds) (FR-2.4.x, FR-5.2)
- [ ] Versioned pairing mutations: save the generated pairing snapshot for Reset to Generated; server-validated single-level Undo for the most recent swap or assignment; stale versions rejected (FR-2.4.8, FR-2.4.9, FR-2.4.13)

**Round lifecycle**
- [ ] Round state machine: draft → in progress → completed; finalizing moves the round to In Progress and marks its unfinished matches `in_progress`; un-finalizing before any result returns the round to Draft and its unfinished matches to `pending`, and un-finalizing round 1 also returns the tournament to setup and unlocks registration, bracket size, and pairing strategy; the first recorded result blocks un-finalize; finalizing results completes the round (FR-6.7 to FR-6.15)
- [ ] Finalize Round checks and acknowledgements for empty slots, duplicate fighters, rematch warnings, and bye warnings; acknowledgements become audit records (FR-6.9)
- [ ] No-tie rule: every bout and match (brackets, Grand Finals and reset, fought byes, pool and tiebreak bouts) requires a declared winner and loser; a double kill is rejected as a result and re-run, never recorded as a tie or as a win/loss (FR-6.16)
- [ ] Pure transitions for recording or correcting a decided result (provisional) and for `finalizeRoundResults`, applying regular win/loss counts, dropping/eliminating fighters, and generating the next Draft; unfought byes, fought byes, and passes credit a win and no loss, while voids credit neither; results are rejected for passes, voids, and unfought byes (ARCHITECTURE 7.0, 7.4)
- [ ] Grand Finals rule: if the one-loss finalist wins GF1, create the mandatory reset match (both finalists have 1 loss); declare a champion only when one finalist has 2 losses — no setting skips the reset (FR-4.7)

**Tests**
- [ ] Property-based tests across every field size from 8 to 128: one champion, nobody with more than 2 losses, win/loss counts match the ARCHITECTURE 7.4 outcome table (including every bye type — fought and unfought — pass, void, Grand Finals, and reset), no fighter in two matches, no completed match without a winner and loser (no ties/draws), byes never meet and never pair two tournament fighters as a bye, and the drop-in assignment is optimal (zero rematches whenever a zero-rematch matching exists; otherwise the minimum is flagged)
- [ ] Round lifecycle test: finalize moves Draft → In Progress, marks unfinished matches `in_progress`, and publishes; un-finalize returns to Draft (and unfinished matches to `pending`) only before any result; the first result blocks un-finalize; finalize-results is available only when every required result exists and moves the round to Completed, generating the next Draft (FR-6.7 to FR-6.15)
- [ ] Simulated full tournaments with random results for every size, covering both tournaments that end in the first Grand Finals match and tournaments that require the reset match (never completing with the losing finalist below 2 losses)
- [ ] Grand Finals test: one-loss finalist wins GF1, verify both finalists have 1 loss, the reset match is always created, and the tournament completes only when one finalist has 2 losses; also verify an undefeated champion winning GF1 completes with no reset
- [ ] Double-kill test: an attempted tie result is rejected in a bracket match, fought bye, pool bout, and tiebreak bout; the bout stays pending for a re-run and only the decided outcome is recorded
- [ ] A hand-worked 16-fighter double elimination, checked line by line against the engine
- [ ] A hand-worked challenge-in under-fill (10 fighters: 5 round-1 matches, then a pass and a void in round 2 cascading to a pass in round 3), checked line by line against the engine
- [ ] Generation time under 2 seconds for 128 fighters (NFR-1.1); expected to be far faster

**Qualifying pools (fields of more than 128)**
- [ ] `calculatePoolLayout` for 129 to 384 fighters, with the maximum field size setting (default 256, hard limit 384) (FR-10.2, FR-10.3)
- [ ] Snake seeding, round robin scheduling (each fighter in at most one bout per pool round), standings, finite single-elimination tiebreak mini-brackets of any size, and finalize pool results (FR-10.4 to FR-10.9)
- [ ] Round 1 pairing for the 128 entrants avoids pool-mates, with warnings when unavoidable (FR-10.10)
- [ ] Property-based tests for every field size from 129 to 384: exactly 128 entrants, pool sizes differ by at most 1, every pair fights once, no fighter in two pools, pool results never change wins and losses, and tiebreaks terminate and pick the advancing fighters

**Done when:** all of REQUIREMENTS test scenarios 1, 2, 3, 4, 7, 9, 11, 12, and 14 pass against the engine alone, plus scenario 5's generation and round-structure checks and the engine-side checks of scenarios 10 and 13 (draft, finalize, un-finalize, findings and acknowledgements; audit-log, SSE, and UI assertions are verified in M2–M4), and the full-tournament simulations pass for every size.

### M2: Server and persistence

**Goal:** the engine behind an API with durable storage.

- [ ] Implement the SQLite schema in [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) as the first migration (`0001_init.sql`); business rules stay in the engine, not in database triggers
- [ ] Apply every engine plan in one transaction; no tournament state changes outside a plan (ARCHITECTURE 7.0)
- [ ] Endpoints per ARCHITECTURE Section 5, including pairing swap/assign/undo/reset, round finalize/unfinalize, and finalize-results
- [ ] Each recorded result committed before it is acknowledged (NFR-3.2); finalize-results runs in a single transaction
- [ ] Version-checked pairing and pool membership mutations: stale requests return `409 STALE_STATE` and the client resynchronizes; Undo and Reset to Generated are server-authoritative (FR-2.4.8, FR-2.4.9, FR-2.4.13)
- [ ] Admin authentication over HTTPS: exchange the per-tournament PIN by POST for a Secure, HttpOnly, SameSite session cookie/token, rate-limit attempts, expire sessions, and never put the PIN in a URL (NFR-4.4); spectators read-only
- [ ] Audit log of all administrative actions, including who finalized which round and when, finalize acknowledgements (empty slots, duplicate fighters, rematch and bye warnings), undo/reset, and pool finalization (NFR-4.3)
- [ ] SSE event stream with the events in ARCHITECTURE Section 6; Draft rounds are never sent to spectators (FR-6.13)
- [ ] Automatic backup of the database file after each result
- [ ] Qualifying pool endpoints, tables, and `FIELD_TOO_LARGE` rejection; tiebreak bouts use a finite single-elimination mini-bracket and pool finalization rejects unresolved ties (ARCHITECTURE 5.6, 7.6; DATABASE_SCHEMA 2.8)

**Done when:** the whole tournament lifecycle runs through the API in integration tests, including a server restart in the middle of a round with no lost results.

### M3: Admin UI

**Goal:** a Minister of the Lists (MOL) can run a tournament from a tablet or laptop.

- [ ] Fighter registration and editing, with fighter types and seeding (FR-1.x)
- [ ] Pairing strategy selection and pairing review
- [ ] Drag-and-drop pairing adjustment with Unassigned list, swap, server-backed Undo, Reset to Generated, rematch flags, touch and keyboard operation, and stale-state resynchronization when a second admin device has changed the round (FR-2.4.x, FR-2.5.x)
- [ ] Finalize Round and Un-finalize: show all empty-slot, duplicate-fighter, rematch, and bye findings and require acknowledgement of each; acknowledgements are audit-logged (FR-6.9, FR-6.10)
- [ ] Result entry and correction, with provisional standings clearly marked
- [ ] Finalize Results with its irreversible-action confirmation (FR-6.15)
- [ ] Clear errors and validation messages (NFR-2.4)
- [ ] Qualifying pool screens for fields of more than 128: generate and review pools, version-checked drag between pools, finalize pools, enter pool results, create/record finite sudden-death tiebreak mini-brackets, and finalize pool results (FR-10.x)

**Done when:** a full 20-fighter tournament can be run from the admin UI on a tablet, using manual pairing (scenarios 10 and 13), including version conflict handling with a second admin device.

### M4: Bracket view and live updates

**Goal:** spectators can follow the tournament; the bracket can be printed.

- [ ] SVG/HTML bracket for winner's, loser's, and Grand Finals rounds at every bracket size, including Round of 128, Round of 64, and Round of 32 displays, with highlighted winners, active matches, bye/pass markers, and rematch indicators (FR-9.x)
- [ ] Layout modes by size (full, focused, compact with minimap for 64+ fighters), pan and zoom, mobile list view
- [ ] Printable bracket for each size (FR-9.5)
- [ ] Live updates over HTTPS/SSE with automatic reconnect and resync; admin clients also receive pairing/pool version updates (FR-7.x)
- [ ] Round status shown to the audience; Draft rounds hidden
- [ ] Qualifying pool view: pools with schedule, results, standings, and sudden-death tiebreak bouts; a pool page for each pool, usable on a phone (FR-10.11)
- [ ] Accessibility pass: keyboard operation, screen reader labels, colour-independent status indicators (NFR-2.x)

**Done when:** scenarios 5 and 8 pass, and a 128-fighter bracket stays usable on a phone and a tablet.

### M5: Local deployment and dry run

**Goal:** it works at an event, not just on a developer machine.

- [ ] One-command start for the laptop (packaged or Docker), documented setup for the Wi-Fi hotspot, and how spectators join
- [ ] HTTPS on the local network with a locally generated certificate or local CA, HTTP-to-HTTPS redirect, and documented certificate-trust setup for admin devices (needed for PIN protection and PWA installation; NFR-4.4)
- [ ] Installable PWA served from a trusted HTTPS secure context so the UI loads without internet
- [ ] Load test with 200 simulated viewers on a local network (NFR-1.4)
- [ ] Failure drills: kill the server mid-round, drop the Wi-Fi, restore from backup
- [ ] Browser checks on current Chrome, Firefox, Safari, and Edge (C-2)
- [ ] **Dry run:** run a mock Crown tournament with a realistic field (for example 40 to 50 fighters), with manual pairing and byes, ideally with a Minister of the Lists as the operator
- [ ] **Full-scale deployed-stack rehearsal:** on the deployed laptop, run one full 128-fighter bracket (for example 83 or 128 fighters) and one pooled field over 128 (for example 150 or 200 fighters), exercising the compact 128-bracket view, minimap, pool screens, pool-mate warnings, and a pool tiebreak path
- [ ] Automated end-to-end coverage of acceptance scenarios 5 and 14 against the deployed server and UI, not only the engine
- [ ] Operator guide and a one-page quick reference for the MOL

**Done when:** the 40-50 fighter dry run and both full-scale rehearsals complete from registration to champion with no manual workarounds, scenarios 5 and 14 pass end to end on the deployed stack, admin devices trust HTTPS, and the operator guide is signed off by the person who ran it.

---

## 4. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Rules differ between kingdoms or events (selection pool for challenge-in, how byes are handled when no bye fighter is registered) | Wrong behaviour on the day | Bye handling is fixed by rule (bye fighters are reusable; with none registered the warning offers unfought byes, FR-3.5.1), and the challenge-in selection pool is a recorded default (FR-2.3.1). Both are listed in Section 7 and confirmed with the Minister of the Lists before the event. The Grand Finals reset is not configurable: the final always continues until one finalist has 2 losses (FR-4.7) |
| Loser's bracket and bye logic is subtle | Incorrect pairings that surface mid-event | Engine built first, property-based tests, simulations for every field size, hand-worked example |
| A wrong result is entered and finalized | Wrong fighter advances; no way to undo (FR-6.6) | Confirmation dialog on Finalize Results, provisional standings during the round, clear review screen before finalizing |
| Server or Wi-Fi fails during an event | Lost results or stalled tournament | Persist before acknowledging, automatic backups, restart drill, offline-capable UI, printable bracket as a paper fallback |
| Touch drag-and-drop is awkward on tablets | Slow or error-prone pairing | dnd-kit with touch sensors, plus the keyboard-style "select then swap" alternative as a button flow |
| Scope creep (scheduling, statistics, self-registration) | Late delivery | Out-of-scope list in REQUIREMENTS Section 7; revisit after the dry run |
| Design documents drift out of sync with the code | Confusion for contributors | Update REQUIREMENTS and ARCHITECTURE in the same change as any rule change |

---

## 5. Quality and success criteria

**Correctness (most important)**
- Every engine invariant holds in simulation for all sizes from 8 to 128, and for qualifying pools from 129 to 384
- All 14 acceptance scenarios in REQUIREMENTS Section 10 pass
- The dry run completes with no workarounds

**Performance**
- Bracket generation under 2 seconds for 128 fighters (NFR-1.1/1.2)
- Live updates reach 200 viewers on the local network within 2 seconds (NFR-1.3)
- Bracket page loads in under 4 seconds for the largest size (NFR-1.5)

**Reliability**
- No result lost after a forced server restart (NFR-3.2)
- Database restores from backup in a drill

**Quality bar**
- Strict TypeScript, linted, with CI on every push
- The engine is covered thoroughly (aim for effectively all branches); the rest is covered by integration and end-to-end tests of the main flows. A single blanket coverage percentage is not a goal.

---

## 6. Effort and schedule

Estimates for one developer working with Bob, assuming roughly 20 to 30 focused hours a week. Treat them as planning ranges and revisit after M1.

| Milestone | Estimate |
|---|---|
| M0 Setup | 2 to 3 days |
| M1 Bracket engine | 2 to 3 weeks |
| M2 Server and persistence | 1 to 1.5 weeks |
| M3 Admin UI | 1.5 to 2 weeks |
| M4 Bracket view and live updates | 1 to 1.5 weeks |
| M5 Local deployment and dry run | 1 to 1.5 weeks |
| Qualifying pools (work inside M1 to M4; estimate added) | about 1 week |
| **Total** | **about 8 to 11 weeks** |

M1 carries the most uncertainty and the most value. If it overruns, shrink M4 (layout modes beyond a single scrollable view) rather than M1.

Qualifying pool work is not a separate milestone: its engine and property tests are in M1, persistence and API in M2, admin screens in M3, and spectator pool views in M4. The separate about-1-week estimate is added to the M1 to M4 ranges to produce the total.

### Cost

Development is the only significant cost. There are no hosting fees for the primary deployment. Optional extras: a domain or cloud hosting if a hosted deployment is added later, and error tracking.

---

## 7. Recorded decisions before M1

These design choices were reviewed and recorded in v2.3. Where noted they are defaults/settings and can be changed with the MOL before an event without changing the engine boundary.

1. **Challenge-in selection pool:** lowest precedence picks first from the top half of the precedence order (confirm the exact pool against the Crown's rules). The MOL has final authority and closes the phase; remaining fighters pair randomly, a bye is used only for an odd leftover, and an under-filled bracket resolves as passes or voids (FR-2.3.1, FR-3.6).
2. **Minimum field:** 8 tournament fighters, with a 16-fighter minimum bracket; smaller fields use another format (FR-1.5).
3. **Byes:** a bye is always a win, fought or unfought. Bye fighters are reusable, so every bye is fought whenever one is registered; with none registered the shortage warning offers unfought byes (FR-3.5.1). Registered bye fighters are paired against bye recipients; a match between two tournament fighters is always a regular match, never a bye-pairing. Bye fighters never advance and have no wins or losses (FR-3.2, FR-3.3, FR-3.5).
4. **Grand Finals:** the final continues until one finalist has 2 losses; the reset match is mandatory, not a setting. If the one-loss finalist wins GF1, both finalists have 1 loss and the reset match is always played (FR-4.7).
5. **Stack:** SQLite, Express/Node, and Server-Sent Events with REST for admin actions; one local HTTPS server (ARCHITECTURE Section 2; NFR-4.4).
6. **Passes and voids:** a match with one possible participant is a pass, credited a win and no loss; with none it is a void, crediting neither. They may occur in either bracket when under-filled, and round-1 byes are never rewritten as passes or voids (FR-4.8).
7. **Definition of a round:** every match whose participants are known once the previous round is finalized; 8, 10, 12, and 14 rounds for the 16, 32, 64, and 128 brackets (FR-6.7). A round's pairings are generated as a Draft, hidden from spectators and editable; finalizing moves the round to In Progress, freezes and publishes the pairings, and starts scoring. Before any result is recorded the round may be un-finalized back to Draft; once any result is recorded, un-finalize is blocked. A next round is generated only as a Draft when the previous round's results are finalized (FR-6.8, FR-6.15, FR-8.1). Finalizing results requires every match that needs a result to have one, locks and posts the results, completes the round, and triggers the next Draft; un-finalizing round 1 before any result also returns the tournament to setup and unlocks registration (FR-6.10).
8. **Qualifying pools:** fields over 128 cut to exactly 128 by pools; top 2 advance; default maximum 256 (hard limit 384); pools of 3 for 129 to 192, then 64 pools with sizes differing by at most 1 (FR-10.2 to FR-10.4). Pool ties rank by wins, then head-to-head for exactly two (even across the last advancing place), and a finite single-elimination sudden-death mini-bracket for any tie among three or more or any unresolved two-way tie; pool results never count toward bracket losses (FR-10.7 to FR-10.9).
9. **Pairing edits and finalize:** Undo is server-validated for the most recent manual swap or assignment, and Reset to Generated restores the saved generated snapshot; both are version-checked so concurrent admin devices resynchronize (FR-2.4.8, FR-2.4.9, FR-2.4.13). Finalize shows all findings and requires acknowledgement, including explicit override acknowledgements for empty slots and duplicate fighters (FR-6.9).
10. **No ties; double kills are re-run:** every bout and match has a declared winner and loser. A double kill (simultaneous killing blows) is not a result and is never recorded as a tie or as a win or loss; the bout is re-run until one fighter is declared the winner and the other the loser. This covers brackets, Grand Finals and the reset match, fought byes, and qualifying pool and tiebreak bouts (FR-6.16).

---

## 8. Documents to align

All core and design documents are aligned as of 2026-12-21: [REQUIREMENTS.md](REQUIREMENTS.md) v2.5, [ARCHITECTURE.md](ARCHITECTURE.md) v2.5, this plan v2.5, [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) v3.4, and [TOURNAMENT_FLOW.md](TOURNAMENT_FLOW.md) v3.4 are all consistent with REQUIREMENTS v2.5 and ARCHITECTURE v2.5. The earlier bye-pairing and 128-fighter documents were reviewed, their valid content merged into REQUIREMENTS and ARCHITECTURE, and the files moved to [archive/](archive/). Version 2.2 added qualifying pools for fields of more than 128; v2.3 added the clarifications recorded above; v2.4 made the Grand Finals reset mandatory and added the no-tie double-kill rule; v2.5 removed bye-pairing between two tournament fighters (registered bye fighters are still paired against bye recipients and are reusable), made every pass (bye or single-entrant advancement) credit a win, removed the bye-shortage setting, and clarified that draft pairings commit at finalization and that un-finalizing round 1 returns the tournament to setup. It also aligned the round lifecycle (finalize starts In Progress; un-finalize returns to Draft only before any result; finalizing results completes the round and posts results), tightened rematch avoidance to permit a rematch only when no alternative exists (typically final rounds), required the minimap at 64+ fighters, and made Chivalry status display-only.

---

## 9. Out of scope

See REQUIREMENTS Section 7 for the full list. Notable items: multi-tournament support, cross-tournament statistics, automated scheduling, fighter self-registration, native mobile apps, and other tournament formats (for example the loss-pool format used at some Crown tournaments, summarized for review in [LOSS_POOL_FORMAT.md](LOSS_POOL_FORMAT.md), or round robin for small fields). The engine is organised so a second format could be added later without touching the persistence or UI layers, but none is planned.

---

**Document Version:** 2.5
**Last Updated:** 2026-12-21
