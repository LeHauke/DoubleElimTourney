# SCA Heavy Combat Double Elimination Tournament System

A tournament management system for SCA (Society for Creative Anachronism) heavy combat double elimination tournaments, such as Crown Tournaments. It handles fighter registration, bracket generation with four pairing methods, drag-and-drop pairing adjustment, round-by-round scoring, and live viewing, for fields of 8 to 256 fighters by default (up to 384 on request); the main bracket is 128 fighters, and larger fields first fight qualifying round robin pools.

It is designed to run on **a single laptop** at the event, run by the Minister of the Lists (MOL) and serving spectators' phones over a local network. No internet connection is needed.

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/docs-v2.5-green.svg)](REQUIREMENTS.md)
[![Status](https://img.shields.io/badge/status-planning%20complete%2C%20no%20code%20yet-yellow.svg)](DEVELOPMENT_PLAN.md)

> **Status:** requirements, architecture, and the development plan are complete. Implementation has not started, so there is nothing to install or run yet. See [DEVELOPMENT_PLAN.md](DEVELOPMENT_PLAN.md).

---

## Contents

- [How a tournament runs](#how-a-tournament-runs)
- [Key features](#key-features)
- [Documentation](#documentation)
- [Technology](#technology)
- [Planned project structure](#planned-project-structure)
- [Testing approach](#testing-approach)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

---

## How a tournament runs

1. **Register fighters.** Enter tournament fighters (with name, optional precedence, Chivalry status — display only — and notes) and, if available, bye fighters.
2. **Fighters over 128?** Run the qualifying round robin pools first (see below); they cut the field to exactly 128.
3. **Pick a pairing method** for round 1. The system chooses the bracket size (16, 32, 64, or 128) and works out how many byes are needed.
4. **Review and adjust pairings** by dragging fighters between match slots. Rematches are avoided whenever an alternative exists; any unavoidable or manually created rematch and any bye placement is flagged. The most recent manual change can be undone or the pairings reset to the generated snapshot. Changes from two admin devices are version-checked, so a stale change is rejected and resynchronized.
5. **Finalize the round.** Pairings are generated as a Draft and may be adjusted; finalizing commits and freezes them, moves the round to In Progress, and starts scoring. Spectators see the round only from this point. Before any result is recorded, the round can be un-finalized back to Draft; un-finalizing round 1 also returns the tournament to setup and unlocks registration.
6. **Score the round.** Recording a result completes that match and blocks un-finalizing the round. Every match has a declared winner and loser; a double kill (tie) is re-run rather than recorded. Results stay correctable until the next step.
7. **Finalize the results.** Once every match that needs a result has one, this locks the round's results, posts them for public view, completes the round, advances fighters, drops losers to the loser's bracket, eliminates anyone with a second loss, and generates the next round as a draft.
8. **Repeat** through the winner's bracket, loser's bracket, and Grand Finals until a champion is declared.

Finalized results cannot be reopened, because a correction could change every pairing below that point in the bracket.

---

## Key features

### Pairing methods

| Method | How it works |
|---|---|
| **Random** | Fighters are shuffled and paired; byes go to random fighters. Re-randomize before finalizing. |
| **Precedence** | Highest seed against lowest (1 v N, 2 v N−1); top seeds get the byes. |
| **Challenge-in** | In order of precedence, starting with the lowest, each fighter chooses an opponent from the top half. Leftovers pair randomly; a bye is used only for an odd leftover. |
| **Manual (Crown's choice)** | The MOL builds pairings by hand, as the Crown directs, dragging fighters from an Unassigned list into match slots. |

Every method produces pairings that can be adjusted by drag-and-drop (mouse, touch, or keyboard) until the round is finalized.

### Byes

- A bye is **always a pass**: the tournament fighter advances with no loss and is **credited with a win**, whether the bye is fought or unfought. Every single-entrant advancement in either bracket is a pass and is credited the same way; a void (nobody advances) credits nothing.
- A **fought bye** is a real bout against a designated bye fighter, so the fighter gets no extra rest compared with others. The tournament fighter still gets the win; the actual outcome of the decided bout is recorded for reference only (a double kill is re-run). Bye fighters are reusable, so one bye fighter can cover every bye in a round.
- When **no bye fighter is registered** (or the administrator elects not to use one), the shortage warning offers **unfought byes**, each a plain pass credited as a win. Registered bye fighters are still paired against bye recipients; the earlier "bye-pairing" idea (pairing two tournament fighters so both advance) is not used, and a match between two tournament fighters is always a normal match.
- Fought and unfought byes happen in round 1 only. Challenge-in pairs everyone; if that under-fills the bracket, the empty positions become passes or voids in later rounds.
- Dropping a second tournament fighter into a bye slot while round 1 is Draft converts that match into a normal match.

### Double elimination bracket

- Bracket size is chosen automatically: 8 to 16 fighters use a 16-fighter bracket, 17 to 32 use 32, 33 to 64 use 64, and 65 to 128 use 128.
- Fields of more than 128 (default maximum 256, up to 384) first fight **qualifying round robin pools** that cut the field to exactly 128, so the bracket has no byes. The top 2 of each pool advance, and fighters who are cut are listed as eliminated in qualifying.
- Winner's bracket plus loser's bracket (2 × (n − 1) rounds for n winner's rounds), then Grand Finals.
- A fighter with one loss can win the loser's bracket and reach the Grand Finals; a second loss eliminates.
- Grand Finals continue until one finalist has 2 losses: if the one-loss finalist wins the first match, a bracket-reset match between the same two fighters is always played. The reset is mandatory, not a setting.
- No bout or match can end in a tie or draw. A double kill (both fighters land a killing blow) is re-run until one fighter is declared the winner and the other the loser; this applies to every bracket, Grand Finals, fought-bye, and qualifying pool bout.
- Rematches are avoided whenever an alternative exists when dropped fighters are placed in the loser's bracket; a rematch is permitted only when unavoidable (typically only the final rounds) and is then flagged.

### Running and viewing

- Round lifecycle with explicit Finalize Round (moves the round to In Progress and makes it public) and Finalize Results (completes the round) steps, so nothing changes under the feet of the MOL, marshals, and fighters.
- Live bracket for spectators, updated as results are recorded and marked provisional until the round's results are finalized; draft pairings are never shown to spectators.
- Layouts that adapt to the size of the field (with a minimap for 64+ fighters), a mobile list view, and a printable bracket.
- Audit log of administrative actions.
- Works offline once loaded, and every result is saved before it is acknowledged.

---

## Documentation

### Core documents (current)

| Document | Description |
|---|---|
| [REQUIREMENTS.md](REQUIREMENTS.md) | Functional and non-functional requirements, glossary, and 14 acceptance scenarios (v2.5) |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Architecture, stack, components, data models, API, algorithms, deployment (v2.5) |
| [DEVELOPMENT_PLAN.md](DEVELOPMENT_PLAN.md) | Milestones, risks, quality criteria, estimates, and recorded decisions (v2.5) |

### Design documents

Where these disagree with the core documents, the core documents win.

| Document | Description |
|---|---|
| [TOURNAMENT_FLOW.md](TOURNAMENT_FLOW.md) | Flow diagrams: round lifecycle, bracket structure for each size, bye handling, Grand Finals, admin workflow, qualifying pools (v3.4, aligned with v2.5) |
| [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) | SQLite database design (v3.4, aligned with v2.5) |
| [LOSS_POOL_FORMAT.md](LOSS_POOL_FORMAT.md) | Draft summary of an alternative loss-pool format, for review only; out of scope for the current plan |

The superseded team-based plan, and the earlier bye-pairing and 128-fighter documents, are kept in [archive/](archive/) for reference.

---

## Technology

The working defaults are below (see [ARCHITECTURE.md](ARCHITECTURE.md) Section 2 for alternatives).

| Layer | Choice |
|---|---|
| Language | TypeScript throughout |
| Bracket engine | Pure TypeScript package, no database or HTTP dependencies |
| Server | Node.js 22 LTS, Express 5, Zod |
| Database | SQLite (single local file), Prisma or Drizzle |
| Real-time | Server-Sent Events; REST for admin actions |
| Web UI | React 19, Vite, TanStack Query, Zustand, Tailwind CSS, installable as a PWA |
| Drag and drop | dnd-kit |
| Tests | Vitest, fast-check, Playwright |
| CI | GitHub Actions |

---

## Planned project structure

```
DoubleElimTourney/
├── packages/
│   ├── engine/    # bracket rules and pairing logic
│   ├── server/    # API, persistence, round lifecycle, event stream
│   └── web/       # admin and spectator UI
├── REQUIREMENTS.md, ARCHITECTURE.md, DEVELOPMENT_PLAN.md, ...
└── archive/
```

None of these packages exist yet. Setup and run instructions will be added when the first milestone lands.

---

## Testing approach

Correctness matters most, since a wrong pairing can affect a Crown Tournament. The bracket engine is built and tested first:

- Property-based tests for every field size from 8 to 128 (one champion, nobody with more than two losses, no fighter in two matches, no completed match without a decided winner and loser, byes never meet, no avoidable rematches, and the Grand Finals plays the reset whenever the one-loss finalist wins the first match), and for qualifying pools from 129 to 384 (exactly 128 advance, every pair fights once)
- Simulated full tournaments with random results
- A hand-worked 16-fighter example checked against the engine
- Acceptance scenarios in [REQUIREMENTS.md](REQUIREMENTS.md) Section 10, including manual pairing, challenge-in under-fill, fought byes, loser's bracket structure, finalization acknowledgements, pool tiebreaks, and double-kill re-runs
- A full dry run of a realistic 40-50 fighter Crown tournament, plus full-scale deployed-stack rehearsals of a 128-fighter bracket and a pooled field over 128 (including a tiebreak), before first use

---

## Roadmap

**Version 2.x (planned, not started):** the system described above, delivered in the six milestones of [DEVELOPMENT_PLAN.md](DEVELOPMENT_PLAN.md) (setup, bracket engine, server, admin UI, bracket view, local deployment and dry run).

**Possible later work** (out of scope for now; see REQUIREMENTS Section 7): other tournament formats, multi-tournament support, scheduling, results export, and a hosted deployment.

---

## Contributing

1. Fork the repository
2. Create a feature branch
3. Keep changes focused, and update REQUIREMENTS.md and ARCHITECTURE.md in the same change as any rule change
4. Open a pull request

---

## License

MIT. See [LICENSE](LICENSE).

---

## Acknowledgments

- The Society for Creative Anachronism and the heavy combat community
- The Ministers of the Lists and marshals whose tournament practice shaped these requirements
