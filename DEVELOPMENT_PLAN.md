# SCA Heavy Combat Tournament System
## Development Plan

**Version:** 2.1
**Date:** 2026-12-15
**Status:** Ready to begin implementation
**Supersedes:** the 6-phase, team-based plan (v1.0, 2026-05-02), now in [`archive/`](archive/)

This plan builds the system described in [REQUIREMENTS.md](REQUIREMENTS.md) (v2.2) using the design in [ARCHITECTURE.md](ARCHITECTURE.md) (v2.2). Requirement IDs (FR-x, NFR-x) refer to that document.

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
- [ ] Bracket size selection (16/32/64/128) and bye count (FR-1.5.1, FR-3.1)
- [ ] Generate the complete bracket graph up front: winner's bracket, loser's bracket (2 × (n − 1) rounds), Grand Finals with optional reset, every match carrying `winnerTo` / `loserTo` (FR-4.x)
- [ ] Loser's bracket drop-in placement with rotation to avoid rematches (FR-5.4.1)

**Pairing and byes**
- [ ] Random, precedence, challenge-in, and manual pairing (FR-2.x)
- [ ] Bye assignment, all in round 1, never bye-versus-bye (FR-3.4, FR-3.6)
- [ ] Fought byes, bye-pairing, and unfought byes; a bye is always a pass (FR-3.2, FR-3.3, FR-3.5)
- [ ] Swap validation for drag-and-drop: no self-pairing, atomic, rematch flags (FR-2.4.x)

**Round lifecycle**
- [ ] Round state machine: draft → finalized → in progress → completed, including un-finalize before the first result (FR-6.7 to FR-6.15)
- [ ] Record or correct a result (provisional), then `finalizeRoundResults` applying advancement, drops, and eliminations in one step (ARCHITECTURE 7.4)

**Tests**
- [ ] Property-based tests across every field size from 8 to 128: one champion, nobody with more than 2 losses, no fighter in two matches, byes never meet, no rematches before the Grand Finals unless forced
- [ ] Simulated full tournaments with random results for every size, both with and without the bracket reset
- [ ] A hand-worked 16-fighter double elimination, checked line by line against the engine
- [ ] Generation time under 2 seconds for 128 fighters (NFR-1.1); expected to be far faster

**Qualifying pools (fields of more than 128)**
- [ ] `calculatePoolLayout` for 129 to 384 fighters, with the maximum field size setting (default 256, hard limit 384) (FR-10.2, FR-10.3)
- [ ] Snake seeding, round robin scheduling (each fighter in at most one bout per pool round), standings, tiebreak bouts, and finalize pool results (FR-10.4 to FR-10.9)
- [ ] Round 1 pairing for the 128 entrants avoids pool-mates, with warnings when unavoidable (FR-10.10)
- [ ] Property-based tests for every field size from 129 to 384: exactly 128 entrants, pool sizes differ by at most 1, every pair fights once, no fighter in two pools, pool results never change wins and losses

**Done when:** all of REQUIREMENTS test scenarios 1, 2, 3, 4, 7, 9, 11, 12, and 13 pass against the engine alone, and the full-tournament simulations pass for every size.

### M2: Server and persistence

**Goal:** the engine behind an API with durable storage.

- [ ] Implement the SQLite schema in [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) as the first migration (`0001_init.sql`); business rules stay in the engine, not in database triggers
- [ ] Endpoints per ARCHITECTURE Section 5, including pairing swap/assign, round finalize/unfinalize, and finalize-results
- [ ] Each recorded result committed before it is acknowledged (NFR-3.2); finalize-results runs in a single transaction
- [ ] Admin authentication with a per-tournament PIN or token; spectators read-only (NFR-4.x)
- [ ] Audit log of all administrative actions, including who finalized which round and when (NFR-4.3)
- [ ] SSE event stream with the events in ARCHITECTURE Section 6; Draft rounds are never sent to spectators (FR-6.13)
- [ ] Automatic backup of the database file after each result
- [ ] Qualifying pool endpoints, tables, and `FIELD_TOO_LARGE` rejection (ARCHITECTURE 5.6, DATABASE_SCHEMA 2.8)

**Done when:** the whole tournament lifecycle runs through the API in integration tests, including a server restart in the middle of a round with no lost results.

### M3: Admin UI

**Goal:** a Minister of the Lists (MOL) can run a tournament from a tablet or laptop.

- [ ] Fighter registration and editing, with fighter types and seeding (FR-1.x)
- [ ] Pairing strategy selection and pairing review
- [ ] Drag-and-drop pairing adjustment with Unassigned list, swap, undo, reset, rematch flags, touch and keyboard operation (FR-2.4.x, FR-2.5.x)
- [ ] Finalize Round and Un-finalize (FR-6.9, FR-6.10)
- [ ] Result entry and correction, with provisional standings clearly marked
- [ ] Finalize Results with its irreversible-action confirmation (FR-6.15)
- [ ] Clear errors and validation messages (NFR-2.4)
- [ ] Qualifying pool screens for fields of more than 128: generate and review pools, drag fighters between pools, finalize pools, enter pool and tiebreak results, finalize pool results (FR-10.x)

**Done when:** a full 20-fighter tournament can be run from the admin UI on a tablet, using manual pairing (scenario 10 and 13).

### M4: Bracket view and live updates

**Goal:** spectators can follow the tournament; the bracket can be printed.

- [ ] SVG/HTML bracket for winner's and loser's brackets with highlighted winners, active matches, bye markers, and rematch indicators (FR-9.x)
- [ ] Layout modes by size (full, focused, compact with minimap), pan and zoom, mobile list view
- [ ] Printable bracket for each size (FR-9.5)
- [ ] Live updates over SSE with automatic reconnect and resync (FR-7.x)
- [ ] Round status shown to the audience; Draft rounds hidden
- [ ] Qualifying pool view: pools with schedule, results, and standings; a pool page for each pool, usable on a phone (FR-10.11)
- [ ] Accessibility pass: keyboard operation, screen reader labels, colour-independent status indicators (NFR-2.x)

**Done when:** scenarios 5 and 8 pass, and a 128-fighter bracket stays usable on a phone and a tablet.

### M5: Local deployment and dry run

**Goal:** it works at an event, not just on a developer machine.

- [ ] One-command start for the laptop (packaged or Docker), documented setup for the Wi-Fi hotspot, and how spectators join
- [ ] Installable PWA so the UI loads without internet
- [ ] Load test with 200 simulated viewers on a local network (NFR-1.4)
- [ ] Failure drills: kill the server mid-round, drop the Wi-Fi, restore from backup
- [ ] Browser checks on current Chrome, Firefox, Safari, and Edge (C-2)
- [ ] **Dry run:** run a mock Crown tournament with a realistic field (for example 40 to 50 fighters), with manual pairing and byes, ideally with a Minister of the Lists as the operator
- [ ] Operator guide and a one-page quick reference for the MOL

**Done when:** the dry run completes from registration to champion with no manual workarounds, and the operator guide is signed off by the person who ran it.

---

## 4. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Rules differ between kingdoms or events (selection pool for challenge-in, grand final reset, how byes are handled) | Wrong behaviour on the day | Keep these as settings (FR-2.3.1, FR-4.7, bye shortage mode); confirm with the Minister of the Lists before M1 starts |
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
| Qualifying pools (spread across M1 to M4, see below) | about 1 week |
| **Total** | **about 8 to 11 weeks** |

M1 carries the most uncertainty and the most value. If it overruns, shrink M4 (layout modes beyond a single scrollable view) rather than M1.

### Cost

Development is the only significant cost. There are no hosting fees for the primary deployment. Optional extras: a domain or cloud hosting if a hosted deployment is added later, and error tracking.

---

## 7. Decisions to confirm before M1

1. **Challenge-in selection pool:** lowest precedence picks first from the top half of the precedence order. Confirm this against the Crown's rules (FR-2.3.1).
2. **Minimum field:** the requirements allow 8 to 128 tournament fighters. Confirm 8 is acceptable as the floor (FR-1.5).
3. **Bye shortage mode:** when bye fighters run out, the default is bye-pairing, with an unfought pass as the alternative. Confirm the default.
4. **Grand Finals reset:** on by default. Confirm.
5. **Stack:** SQLite and SSE are recommendations. Confirm or substitute before M2.
6. **Walkovers and voids (FR-4.8):** a loser's bracket match with one possible participant is a walkover, and with none is void. This is needed because byes produce no loser. Confirm the rule.
7. **Definition of a round (FR-6.7):** a round is every match whose participants are known once the previous round is finalized (loser's round `k` is played in round `k + 1`), giving 8, 10, 12 and 14 rounds for the 16, 32, 64 and 128 brackets. Confirm this matches how Crown tournaments are run.
8. **Qualifying pools (FR-10.x):** fields of more than 128 fight round robin pools that cut the field to exactly 128; the top 2 of each pool advance, and fighters who are cut are only listed as eliminated in qualifying. The default maximum field is 256 (hard limit 384). Confirm the tiebreak order (wins, then head-to-head, then sudden death) and whether the 129 to 192 range should use pools of 3 as designed.

---

## 8. Documents to align

All design documents now match the v2.2 requirements. [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) (v3.1) and [TOURNAMENT_FLOW.md](TOURNAMENT_FLOW.md) (v3.1) were rewritten, and the earlier bye-pairing and 128-fighter documents were reviewed, their valid content merged into REQUIREMENTS and ARCHITECTURE, and the files moved to [archive/](archive/). Version 2.2 adds qualifying pools for fields of more than 128.

---

## 9. Out of scope

See REQUIREMENTS Section 7 for the full list. Notable items: multi-tournament support, cross-tournament statistics, automated scheduling, fighter self-registration, native mobile apps, and other tournament formats (for example the loss-pool format used at some Crown tournaments, or round robin for small fields). The engine is organised so a second format could be added later without touching the persistence or UI layers, but none is planned.

---

**Document Version:** 2.1
**Last Updated:** 2026-12-15
