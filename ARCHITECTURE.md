# SCA Heavy Combat Tournament System
## System Architecture Document

**Version:** 2.5
**Date:** 2026-12-21
**Enhancement:** 128 Fighter Support with Dynamic Bracket Sizing; v2.1 targets local (laptop) deployment, adds manual pairing, and corrects bye and loser's bracket handling; v2.2 adds qualifying round robin pools for fields of more than 128; v2.3 clarifies bye wins, finite pool tiebreaks, round generation, acknowledgements, versioned concurrency, and HTTPS; v2.4 makes the Grand Finals reset mandatory (the final continues until one finalist has 2 losses) and forbids tied bouts (a double kill is re-run until a winner and loser are declared); v2.5 removes bye-pairing between two tournament fighters (registered bye fighters are still paired against bye recipients and are reusable), credits a win for every pass (bye or single-entrant advancement), removes the bye-shortage setting, clarifies that draft pairings and drop-in placements commit at finalization, and states that un-finalizing round 1 returns the tournament to setup; it also starts a round's In Progress status at finalization, returns a round to Draft on un-finalize before any result, permits a rematch only when no alternative exists (typically final rounds), requires the minimap at 64+ fighters, and makes Chivalry status display-only

---

## 1. Architecture Overview

The system follows a modern web application architecture with real-time capabilities:

```
┌─────────────────────────────────────────────────────────────┐
│                     Client Layer (Browser)                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Admin UI   │  │ Spectator UI │  │  Bracket     │      │
│  │   (React)    │  │   (React)    │  │Visualization │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
                    ┌───────┴───────┐
                    │ HTTPS: REST   │
                    │ + SSE events  │
                    └───────┬───────┘
                            │
┌─────────────────────────────────────────────────────────────┐
│                    Application Layer                         │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              API Server (Node.js/Express)            │   │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐    │   │
│  │  │Tournament  │  │  Fighter   │  │   Match    │    │   │
│  │  │  Service   │  │  Service   │  │  Service   │    │   │
│  │  └────────────┘  └────────────┘  └────────────┘    │   │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐    │   │
│  │  │  Bracket   │  │  Pairing   │  │ Real-time  │    │   │
│  │  │  Service   │  │  Service   │  │  Service   │    │   │
│  │  └────────────┘  └────────────┘  └────────────┘    │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                            │
┌─────────────────────────────────────────────────────────────┐
│                      Data Layer                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │         Database (SQLite, local file)                │   │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐    │   │
│  │  │ Fighters   │  │ Matches    │  │Tournament  │    │   │
│  │  │   Table    │  │   Table    │  │   Table    │    │   │
│  │  └────────────┘  └────────────┘  └────────────┘    │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Technology Stack

These are the recommended choices for a locally hosted deployment (Section 10). Alternatives are noted where they are reasonable.

### 2.1 Frontend
- **Framework:** React 19 with TypeScript
- **Build Tool:** Vite
- **State Management:** TanStack Query for server state, Zustand for local UI state
- **UI Components:** Tailwind CSS (Material UI or Carbon are acceptable alternatives)
- **Drag and Drop:** dnd-kit (touch, keyboard, and screen reader support; see Section 3.1.4)
- **Bracket Visualization:** custom SVG/HTML with CSS transforms for pan and zoom (`brackets-viewer.js` can serve as a reference)
- **Real-time:** EventSource (Server-Sent Events) client for live spectator and admin updates; admin actions use REST
- **Offline:** PWA service worker caches the app shell (HTTPS is required for a secure context)

### 2.2 Backend
- **Runtime:** Node.js 22 LTS or newer with TypeScript
- **Framework:** Express 5 (Fastify or Hono are acceptable alternatives)
- **Real-time:** Server-Sent Events for live updates to spectators and admin clients; REST for admin actions
- **API Style:** RESTful, plus a Server-Sent Events stream
- **Validation:** Zod
- **Authentication:** per-tournament admin PIN exchanged only over HTTPS for a Secure, HttpOnly session cookie or token (JWT optional); the PIN is stored hashed and never placed in a URL
- **Bracket engine:** a pure TypeScript module with no database or HTTP dependencies, tested with property-based tests across every fighter count from 8 to 384 (the qualifying pool stage covers 129 to 384); `brackets-manager.js` is worth evaluating as a reference implementation

### 2.3 Database
- **Primary:** SQLite (WAL mode), a single local file
- **Alternative:** PostgreSQL 17+ for a hosted deployment
- **ORM:** Prisma or Drizzle (both support SQLite and PostgreSQL)
- **Business rules:** in application code, not database triggers, so they can be unit tested and stay database-independent

### 2.4 DevOps
- **Packaging:** single Node process started with one command; optional Docker image or packaged executable
- **CI/CD:** GitHub Actions
- **Hosting:** none required (cloud hosting is optional)

---

## 3. Component Architecture

### 3.1 Frontend Components

#### 3.1.1 Admin Dashboard
```
AdminDashboard/
├── FighterRegistration/
│   ├── FighterForm
│   ├── FighterList
│   └── FighterEditor
├── TournamentSetup/
│   ├── PairingStrategySelector
│   ├── BracketGenerator
│   ├── PairingAdjustment/
│   │   ├── UnassignedList          (manual pairing: fighters not yet placed in a slot)
│   │   ├── PairingList             (renders all generated match slots as cards)
│   │   ├── DraggableFighterSlot    (draggable fighter card within a match slot)
│   │   ├── DropTarget              (drop zone; highlights valid/invalid on hover)
│   │   ├── RematchWarningBadge     (flagged when a swap would create a rematch)
│   │   └── AdjustmentToolbar       (Undo, Reset to Generated, Finalize Round / Un-finalize)
│   ├── QualifyingPools/            (only for fields of more than 128; FR-10.x)
│   │   ├── PoolList                (pools with members, schedule, standings)
│   │   ├── PoolMemberDragDrop      (version-checked moves between Draft pools, same interaction as 3.1.4)
│   │   ├── PoolBoutResultForm      (round robin and tiebreak bouts; no tie or draw)
│   │   └── PoolControls            (Generate, Finalize Pools, Create Tiebreaks, Finalize Pool Results)
│   └── TournamentSettings
├── MatchManagement/
│   ├── ActiveMatches
│   ├── MatchResultForm
│   └── RoundController
└── TournamentControl/
    ├── FinalizeRound               (freezes pairings and publishes the round; see 3.1.5)
    ├── FinalizeResults             (locks results and generates the next round as a Draft)
    └── CompleteTournament          (shown after the Grand Finals)
```

#### 3.1.2 Bracket Visualization
```
BracketView/
├── WinnersBracket/                (all rounds for the bracket size)
│   ├── RoundOf128Display
│   ├── RoundOf64Display
│   ├── RoundOf32Display
│   ├── Sweet16Display
│   ├── Elite8Display
│   ├── SemiFinalsDisplay
│   └── FinalsDisplay
├── LosersBracket/                 (all loser's bracket rounds for the bracket size)
│   ├── LosersRounds
│   └── LosersProgression
├── MatchCard/
│   ├── FighterDisplay
│   ├── MatchStatus
│   └── ResultDisplay
└── BracketControls/
    ├── ZoomControl
    ├── PanControl
    └── PrintView
```

#### 3.1.3 Spectator View
```
SpectatorView/
├── LiveBracket
├── PoolView                       (qualifying pools: one page per pool, usable on a phone; visible after pools are finalized)
├── CurrentMatches
├── TournamentProgress
└── FighterStats
```

#### 3.1.4 Pairing Adjustment UI — Interaction Design

The `PairingAdjustment` panel is shown for any round in **Draft** status, starting with the **"Review Initial Bracket"** step for round 1. It becomes read-only as soon as the round is finalized (see 3.1.5).

**Layout:**
- Each generated match is a row with two `DraggableFighterSlot` cards (`Fighter A | vs | Fighter B`).
- Bye matches show the tournament fighter slot as draggable; a matched bye fighter's slot is a static label, and an unfought bye's empty slot is a valid drop target. Dropping a second tournament fighter into a bye slot converts the match into a normal round 1 match (FR-2.4.7, FR-3.5).
- Rows are ordered by match number and scroll vertically.

**Drag-and-drop mechanics (dnd-kit, which supports mouse, touch, and keyboard sensors; the native HTML5 API is not used because it does not work on touch devices):**
- Dragging a slot reduces its opacity and sets `cursor: grabbing`.
- Valid `DropTarget` slots highlight in blue while hovered; invalid targets (same match, same fighter) show a red border and reject the drop.
- In manual pairing mode (FR-2.5), an **Unassigned** list sits beside the pairing list; fighters are dragged from it into empty slots or onto occupied slots (swapping the occupant back to the list). **Finalize Round** remains available and shows any empty-slot or duplicate-fighter finding (along with rematch and bye warnings); the administrator must acknowledge each finding before pairings freeze (FR-2.5.3, FR-6.9).
- On a successful drop the client dispatches an optimistic state update, then calls the server swap endpoint with the round's expected version. On error (including `409 STALE_STATE`), the optimistic update is rolled back and the client resynchronizes.

**Keyboard accessibility (FR-2.4.11):**
- Tab moves focus between fighter slots.
- Spacebar on a focused slot enters "swap mode" (selection border appears).
- Tabbing to another slot and pressing Enter confirms the swap.
- Escape cancels swap mode without changes.

**Rematch detection:**
- After each swap the client evaluates the updated pairings against match history already held in local state and renders a `RematchWarningBadge` on any match where both fighters have a prior head-to-head result in the current tournament.
- The server also validates on `PUT /api/tournaments/:id/pairings/:matchId/swap` and returns a `rematchWarnings` array in the response.

**Undo / Reset / Concurrency:**
- Each Draft round has a server-tracked pairing version. Swaps, assignments, undo, and reset send the expected version; a stale request returns `409 STALE_STATE` and the client resynchronizes over SSE. Every change is audit-logged.
- "Undo" calls `POST /api/tournaments/:id/pairings/undo` with the round, change id, and expected version. The server reverses the most recent swap or assignment only if it has not been superseded by a later change; otherwise it returns `STALE_STATE`. Undo is single-level.
- "Reset to Generated" calls `POST /api/tournaments/:id/pairings/reset` with the round and expected version. The server restores the pairing snapshot saved when the round was generated and clears undo history. It is disabled for a manual round built from an empty bracket with no generated snapshot.
- The same version check applies to pool membership swaps (`FR-2.4.13`).

#### 3.1.5 Round Finalization Flow

Every round, starting with round 1, moves through a **Draft → In Progress → Completed** lifecycle (REQUIREMENTS FR-6.7 to FR-6.15; data model in 4.5).

- **Draft:** the admin sees the pairings in the `PairingAdjustment` panel and can drag, swap, undo, or reset. The match result form is disabled. Spectators do not see the round.
- **Finalize Round:** a single button in `AdjustmentToolbar`. The client shows any outstanding empty-slot, duplicate-fighter, rematch, or bye findings and asks for acknowledgement of each; acknowledgements are audit-logged. Empty-slot and duplicate-fighter acknowledgements are explicit overrides. Finalization is rejected while any finding is unacknowledged. On success the pairings freeze, the round moves to **In Progress**, the scoring phase begins, and spectators can see the round. Its matches waiting for a result become `in_progress`.
- **In Progress, no results yet:** the toolbar shows **Un-finalize**, which returns the round to Draft (and its unfinished matches to `pending`) so pairings can be adjusted again.
- **In Progress with results:** the first recorded result disables **Un-finalize**. Results are provisional and can be corrected; nothing downstream changes yet. Standings shown in this state are marked provisional.
- **Finalize Results:** enabled once every match in the round that requires a result has one (passes, voids, and unfought byes need none). A confirmation dialog warns that the action cannot be undone. It locks the round's results, applies advancement, drops, eliminations, and win/loss counts, posts the final results for public view, and generates the next round as a Draft (or completes the tournament after the Grand Finals). The round is then **Completed**, and no function reopens it.

### 3.2 Backend Services

#### 3.2.1 Tournament Service
**Responsibilities:**
- Create and manage tournament lifecycle
- Track tournament state and progress
- Coordinate between other services
- Validate tournament operations

**Key Methods:**
```javascript
class TournamentService {
  createTournament(settings)
  completeTournament(tournamentId)   // internal, called by finalize-results
  getTournamentState(tournamentId)
  validateTournamentState(tournamentId)
}
```

#### 3.2.2 Fighter Service
**Responsibilities:**
- Register and manage fighters
- Store fighter information
- Track fighter status in tournament
- Manage seeding and rankings

**Key Methods:**
```javascript
class FighterService {
  registerFighter(fighterData)
  updateFighter(fighterId, updates)
  deleteFighter(fighterId)
  getFighters(tournamentId)
  assignSeeding(fighterId, seed)
  getFighterHistory(fighterId, tournamentId)
}
```

#### 3.2.3 Pairing Service
**Responsibilities:**
- Generate initial round pairings
- Implement pairing strategies (random, precedence, challenge)
- Calculate and distribute byes
- Avoid rematches whenever an alternative pairing exists; permit one only when unavoidable (typically final rounds) and flag it

**Key Methods:**
```javascript
class PairingService {
  generateInitialPairings(fighters, byeFighters, strategy, seed)
  randomPairing(fighters)
  precedencePairing(fighters)
  challengeInPairing(fighters, selections) // lowest precedence selects first, from the top half; leftovers pair randomly, a bye only for an odd leftover
  closeChallengePhase(fighters, seed)      // MOL closes the phase; leftovers pair randomly, bye only for an odd leftover
  manualPairing(fighters, assignments)     // Crown's choice: admin-assigned slots, validated on confirm
  calculateTargetBracketSize(fighterCount) // Determines 16/32/64/128
  assignByes(fighters, bracketSize, strategy, seed)   // bye recipients and their round-1 placement (see 7.2)
  resolveByeModes(recipients, byeFighters)      // fought vs unfought byes (see 7.2)
  detectByeFighterShortage(tournamentFighters, byeFighters, targetSize)
  generateNextRoundPairings(bracket, previousMatches)
  swapPairingSlots(tournamentId, matchId, fromSlot, toMatchId, toSlot, expectedVersion)
  assignPairingSlot(tournamentId, fighterId, matchId, slot, expectedVersion)
  undoLastPairingChange(tournamentId, round, changeId, expectedVersion)
  resetPairings(tournamentId, round, expectedVersion) // restores generatedSlots; disabled when none
  checkRematchNecessity(fighter1, fighter2, matchHistory, poolMembership) // includes the pool-mates check (7.6)
}
```

#### 3.2.4 Bracket Service
**Responsibilities:**
- Manage double elimination bracket structure
- Track winner's and loser's brackets
- Handle bracket progression
- Manage Sweet 16, Elite 8, Semi-Finals, Finals stages

**Key Methods:**
```javascript
class BracketService {
  initializeBracket(fighters, pairings, bracketSize) // UPDATED: Include bracket size
  getWinnersBracket(tournamentId)
  getLosersBracket(tournamentId)
  advanceFighter(matchId, winnerId)
  moveFighterToLosersBracket(fighterId, stage)
  getCurrentRound(bracketType)
  isRoundComplete(tournamentId, round)
  getGrandFinalsParticipants(tournamentId)
  calculateTotalRounds(bracketSize) // NEW: Calculate rounds for bracket size
  getBracketStages(bracketSize) // NEW: Get stage names for bracket size
  optimizeBracketLayout(bracketSize) // NEW: Determine optimal visualization
}
```

#### 3.2.5 Match Service
**Responsibilities:**
- Create and manage matches
- Record match results
- Track match history
- Validate match operations

**Key Methods:**
```javascript
class MatchService {
  createMatch(fighter1Id, fighter2Id, round, bracketType)
  recordResult(matchId, winnerId, notes)
  getMatch(matchId)
  getActiveMatches(tournamentId)
  getMatchHistory(tournamentId)
  updateMatch(matchId, updates)
  validateMatchResult(matchId, winnerId)
}
```

#### 3.2.6 Real-time Service
**Responsibilities:**
- Manage Server-Sent Events streams for spectators and admin clients
- Broadcast tournament updates after commit
- Handle client subscriptions and reconnect/resync
- Ensure message delivery

**Key Methods:**
```javascript
class RealtimeService {
  broadcastMatchResult(tournamentId, matchResult)
  broadcastBracketUpdate(tournamentId, bracketData)
  broadcastRoundGenerated(tournamentId, roundData)
  broadcastRoundStatus(tournamentId, roundData)
  subscribeToTournament(clientId, tournamentId)
  unsubscribeFromTournament(clientId, tournamentId)
}
```

#### 3.2.7 Qualifying Pool Service
**Responsibilities:**
- Decide pool layout for fields of more than 128 fighters (see 7.6)
- Snake seed fighters and generate each pool's round robin schedule
- Record pool bouts, compute standings, and create tiebreak bouts
- Finalize pool results and return the 128 entrants of the main bracket
- Keep pool results separate from the double elimination records

**Key Methods:**
```javascript
class QualifyingPoolService {
  calculatePoolLayout(fighterCount, maxFieldSize)   // pure; see 7.6
  generatePools(tournamentId)
  swapPoolMembers(tournamentId, fighterA, fighterB, expectedVersion)
  finalizePools(tournamentId)
  recordPoolBoutResult(boutId, winnerId)
  calculateStandings(poolId)
  createTiebreakBouts(poolId)
  finalizePoolResults(tournamentId)                 // returns the 128 entrants
}
```

---

## 4. Data Models

### 4.1 Tournament Model
```javascript
{
  id: UUID,
  name: String,
  status: Enum['setup', 'in_progress', 'completed'],
  pairingStrategy: Enum['random', 'precedence', 'challenge', 'manual'],
  currentRound: Integer,          // per-bracket round numbers are derived from matches, not stored
  bracketSize: Integer (nullable), // 16, 32, 64, or 128; set when pairings are generated, locked when round 1 is finalized
  maxFieldSize: Integer,           // default 256, hard limit 384 (FR-10.2)
  poolStageStatus: Enum['none', 'draft', 'in_progress', 'completed'], // qualifying pools, only for fields of more than 128
  poolStageVersion: Integer,      // rises with every pool membership change; optimistic concurrency
  // stored as real columns, not a JSON settings blob; the display mode (full, focused, compact) is a UI decision
  // derived from bracketSize, and the Grand Finals reset is mandatory, not a setting (FR-4.7). The admin token hash is
  // stored but never serialized in models or responses.
  createdAt: Timestamp,
  startedAt: Timestamp,
  completedAt: Timestamp,
  championId: UUID (nullable)
}
```

### 4.2 Fighter Model
```javascript
{
  id: UUID, // Auto-generated unique identifier
  tournamentId: UUID,
  name: String, // Required
  fighterNumber: Integer, // Auto-generated sequential number
  fighterType: Enum['tournament', 'bye'], // Required - tournament or bye fighter
  ranking: Integer (nullable), // Optional ranking/precedence for seeding
  isChivalry: Boolean, // Required - display only; no pairing, seeding, bye, scoring, or standings rule uses it
  notes: String (nullable), // Optional notes/special considerations
  status: Enum['active', 'eliminated', 'eliminated_in_qualifying', 'champion', 'bye'], // eliminated_in_qualifying: cut in the pools, no double elimination record
  currentBracket: Enum['winners', 'losers', 'eliminated', 'none'],
  losses: Integer,
  wins: Integer,
  createdAt: Timestamp
}
```

### 4.3 Match Model
```javascript
{
  id: UUID,
  tournamentId: UUID,
  matchNumber: Integer,
  round: Integer,                // the round (played together across both brackets) this match belongs to
  bracketType: Enum['winners', 'losers', 'grand_finals'],
  bracketRound: Integer,         // round number within its own bracket (FR-4.6); grand finals: 1, or 2 for the reset match
  position: Integer,             // position within that bracket round
  stage: String (nullable),      // display label only, for example 'Sweet 16', 'Elite 8', 'Round of 64'
  winnerTo: { matchId: UUID, slot: Enum['fighter1', 'fighter2'] } (nullable), // structural advance; drop-in destinations are assigned when the round is generated and committed at finalization
  loserTo: { matchId: UUID, slot: Enum['fighter1', 'fighter2'] } (nullable), // structural drop; for a loser's drop-in round the destination is assigned at generation and committed at finalization; null in loser's bracket (second loss eliminates)
  fighter1Id: UUID,
  fighter2Id: UUID,
  winnerId: UUID (nullable),     // required when completed; must be one of the two fighters (no tie or draw, FR-6.16)
  loserId: UUID (nullable),
  status: Enum['pending', 'in_progress', 'completed'], // pending: round is Draft or has been un-finalized; in_progress: round is In Progress, awaiting a result; completed: result recorded. A double kill is not a result: the bout is re-run until a winner and loser are declared
  isByeFight: Boolean,           // True for a round-1 bye: a bout against a bye fighter, or an unfought bye (no opponent). The tournament fighter always advances with a win and no loss (FR-3.2, FR-3.3)
  byeFighterId: UUID (nullable), // ID of the matched bye fighter; null for unfought byes and non-byes
  actualWinnerId: UUID (nullable), // Who actually won a fought bye bout; for reference only
  autoResolution: Enum['pass', 'void'] (nullable), // slot the graph cannot fill: a pass (one participant advances, credited a win and no loss) or a void (none advances), set when the round is generated (REQUIREMENTS FR-4.8)
  notes: String (nullable),
  completedAt: Timestamp (nullable),
  createdAt: Timestamp
}
```

### 4.4 Match History
Match history is not a stored model. It is a database view over completed matches in completed rounds that were actual bouts between two tournament fighters (fought byes, unfought byes, passes, and voids are excluded). See DATABASE_SCHEMA.md.
```javascript
{
  tournamentId: UUID,
  matchId: UUID,
  fighterAId: UUID,   // the lower of the two ids
  fighterBId: UUID,
  round: Integer,
  bracketType: String
}
```

### 4.5 Round Model
```javascript
{
  tournamentId: UUID,             // with round, the key
  round: Integer,                 // matches Match.round; one record per round played together across both brackets
  status: Enum['draft', 'in_progress', 'completed'],
  version: Integer,                          // pairing revision for optimistic concurrency (FR-2.4.13)
  generatedSlots: JSON (nullable),           // saved original generated pairing for Reset to Generated
  lastChangeId: UUID (nullable),             // id of the latest undoable swap/assignment; cleared by undo or reset
  finalizedAt: Timestamp (nullable),         // pairings frozen (finalize moves draft -> in_progress)
  finalizedBy: String (nullable),            // admin label from the PIN/token session, also written to the audit log
  resultsFinalizedAt: Timestamp (nullable),  // results locked (FR-6.15; finalize results moves in_progress -> completed)
  resultsFinalizedBy: String (nullable),
  createdAt: Timestamp
}
```

Status transitions:
```
draft ──finalize──▶ in_progress ──finalize results──▶ completed
  ▲                       │
  └────unfinalize─────────┘   (only while no result has been recorded)
```
Finalizing a round starts its In Progress state: pairings are frozen and public, results may be recorded, and unfinished matches become `in_progress`. The first recorded result blocks un-finalizing. Un-finalizing a round with no recorded results returns it to Draft and its unfinished matches to `pending`. Finalizing results completes the round, posts its final results, and generates the next Draft. Un-finalizing round 1 before any result is recorded also returns the tournament to `setup` and unlocks registration, bracket size, and pairing strategy (FR-6.10).

### 4.6 Challenge Selection Model
```javascript
{
  id: UUID,
  tournamentId: UUID,
  selectingFighterId: UUID,
  selectedFighterId: UUID,
  selectionOrder: Integer,        // order in which choices were made
  enteredByAdmin: Boolean,        // true when the administrator entered it on the fighter's behalf (FR-2.3.5)
  createdAt: Timestamp
}
```

### 4.7 Audit Log Entry
```javascript
{
  id: Integer,                    // auto-increment, append-only
  tournamentId: UUID (nullable),
  occurredAt: Timestamp,
  actor: String,                  // admin label
  action: String,                 // for example 'fighter.add', 'pairing.swap', 'round.finalize', 'round.finalize_results'
  entityType: String (nullable),
  entityId: String (nullable),
  details: String (nullable)      // JSON text
}
```

### 4.8 Qualifying Pool Models
```javascript
// Pool
{
  id: UUID,
  tournamentId: UUID,
  poolNumber: Integer                 // 1 to 64
}

// Pool member (one row per pooled fighter)
{
  fighterId: UUID,
  poolId: UUID,
  tournamentId: UUID,
  poolSeed: Integer,                  // position from snake seeding
  finalRank: Integer (nullable),      // set when pool results are finalized
  advanced: Boolean (nullable)        // null until pool results are finalized; true = top 2
}

// Pool bout (separate from Match; never part of the bracket graph)
{
  id: UUID,
  tournamentId: UUID,
  poolId: UUID,
  boutType: Enum['round_robin', 'tiebreak'],
  poolRound: Integer,                 // a fighter is in at most one bout per pool round
  fighter1Id: UUID,
  fighter2Id: UUID,
  status: Enum['pending', 'completed'],
  winnerId: UUID (nullable),
  loserId: UUID (nullable),
  completedAt: Timestamp (nullable)
}
```

---

## 5. API Endpoints

### 5.1 Tournament Endpoints

```
POST   /api/tournaments
GET    /api/tournaments/:id
PUT    /api/tournaments/:id
DELETE /api/tournaments/:id
GET    /api/tournaments/:id/state
```

Tournament start and completion follow the round lifecycle: finalizing round 1 starts the tournament, and finalizing the last round's results completes it. There is no separate advance-round or start endpoint.

### 5.1.1 Authentication and Health Endpoints

```
POST   /api/auth/login     (body: per-tournament admin PIN, over HTTPS only; sets a Secure, HttpOnly, SameSite session cookie or returns a token; rate-limited; NFR-4.4)
POST   /api/auth/logout    (invalidates the session)
GET    /health             (server status, database status, connected client count; Section 11)
```

The PIN is never accepted in a URL or query string. Every endpoint that changes state, and every admin-only read (for example Draft rounds), requires a valid session; the spectator read endpoints and the event stream need none (Section 8).

### 5.2 Fighter Endpoints

```
POST   /api/tournaments/:id/fighters
GET    /api/tournaments/:id/fighters
GET    /api/tournaments/:id/fighters/:fighterId
PUT    /api/tournaments/:id/fighters/:fighterId
DELETE /api/tournaments/:id/fighters/:fighterId
PUT    /api/tournaments/:id/fighters/:fighterId/seeding
```

### 5.3 Bracket Endpoints

```
GET    /api/tournaments/:id/bracket
GET    /api/tournaments/:id/bracket/winners
GET    /api/tournaments/:id/bracket/losers
GET    /api/tournaments/:id/bracket/current-round
```

The bracket graph is created by `POST /api/tournaments/:id/pairings/generate` (Section 5.5).

### 5.4 Match Endpoints

```
POST   /api/tournaments/:id/matches
GET    /api/tournaments/:id/matches
GET    /api/tournaments/:id/matches/:matchId
PUT    /api/tournaments/:id/matches/:matchId/result   (records or corrects a decided result; winnerId must be a participant; rejected with ROUND_NOT_FINALIZED, RESULTS_LOCKED, INVALID_WINNER, or MATCH_ALREADY_COMPLETED for a pass, void, or unfought bye; a double kill is re-run, not recorded — FR-6.16)
GET    /api/tournaments/:id/matches/active
GET    /api/tournaments/:id/matches/history
```

### 5.5 Pairing Endpoints

```
POST   /api/tournaments/:id/pairings/generate
POST   /api/tournaments/:id/pairings/challenges          (record one challenge selection; enteredByAdmin when the MOL enters it for a fighter)
POST   /api/tournaments/:id/pairings/challenges/close    (MOL closes the challenge phase; leftovers pair randomly, a bye only for an odd leftover; FR-2.3.1)
GET    /api/tournaments/:id/pairings/preview
PUT    /api/tournaments/:id/pairings/:matchId/swap
PUT    /api/tournaments/:id/pairings/assign              (manual pairing: unassigned list → slot)
POST   /api/tournaments/:id/pairings/undo                (undo the most recent swap/assignment if not superseded)
POST   /api/tournaments/:id/pairings/reset               (restore the saved generated snapshot; clears undo)
POST   /api/tournaments/:id/rounds/:round/finalize       (freezes pairings, moves the round to In Progress, starts scoring, and publishes it; body lists all acknowledged findings)
POST   /api/tournaments/:id/rounds/:round/unfinalize     (In Progress → Draft only while no result is recorded; rejected with ROUND_NOT_OPEN unless the round is In Progress with no result recorded; un-finalizing round 1 returns the tournament to setup and unlocks registration, bracket size, and pairing strategy — FR-6.10)
POST   /api/tournaments/:id/rounds/:round/finalize-results (locks results, posts final results, applies advancement/wins/losses, marks the round Completed, generates the next Draft; rejected with RESULTS_INCOMPLETE if any match that needs a result still lacks one — passes and voids are already complete, and unfought byes are completed here)
GET    /api/tournaments/:id/rounds                       (round statuses; spectators get In Progress and Completed rounds only)
```

`GET .../pairings/preview` also returns a `byeShortage` object (`{ byesNeeded, byeFighterAvailable, foughtByes, unfoughtByes }`) so the UI can show the shortage warning (REQUIREMENTS FR-3.5.1) before round 1 is finalized. A single bye fighter covers every bye in the round; `byeFighterAvailable` is false only when no bye fighter is registered.

**`PUT /api/tournaments/:id/pairings/:matchId/swap`**

Atomically swaps two fighter slots across any two matches in the same Draft round. `:matchId` is the first match; the round's current pairing version is required.

Request body:
```json
{
  "fromSlot": "fighter1" | "fighter2",
  "toMatchId": "uuid",
  "toSlot": "fighter1" | "fighter2",
  "expectedVersion": 4
}
```

Response `200 OK`:
```json
{
  "version": 5,
  "changeId": "uuid",
  "matches": [ <updated matchA>, <updated matchB> ],
  "rematchWarnings": [ { "matchId": "uuid", "fighter1Id": "uuid", "fighter2Id": "uuid" } ]
}
```

Validation errors (400 or 409):
- `SAME_SLOT` — both slots refer to the same match position.
- `SELF_PAIRING` — swap would result in a fighter facing themselves.
- `ROUND_NOT_DRAFT` — the round is In Progress or Completed; its pairings are frozen.
- `ROUND_NOT_OPEN` — un-finalize requested after a result has been recorded, or finalize-results requested for a round that is not In Progress.
- `DIFFERENT_ROUND_OR_BRACKET` — after round 1, swaps are limited to the same round and bracket (FR-6.14).
- `STALE_STATE` (409) — `expectedVersion` does not match the round; the client resynchronizes (FR-2.4.13).

**`POST /api/tournaments/:id/pairings/undo`** — body `{ "round": 2, "changeId": "uuid", "expectedVersion": 5 }`. Succeeds only if `changeId` identifies the round's latest swap or assignment and the version matches; returns the updated matches and version, or `409 STALE_STATE`. Undo is single-level.

**`POST /api/tournaments/:id/pairings/reset`** — body `{ "round": 2, "expectedVersion": 5 }`. Restores the `generatedSlots` snapshot saved when the round was generated and clears the undo history; returns the updated matches and version, or `409 STALE_STATE`.

**`POST /api/tournaments/:id/rounds/:round/finalize`** — body lists all acknowledged findings (`emptySlots`, `duplicateFighters`, `rematchWarnings`, `byeWarnings`). Finalization is rejected while any finding is unacknowledged; acknowledgements are written to `audit_log` (FR-6.9). Acknowledging an empty-slot or duplicate-fighter finding is an explicit override. On success the round becomes In Progress, its unfinished matches become `in_progress`, and the pairings are public.

**`POST /api/tournaments/:id/rounds/:round/unfinalize`** — returns the round to Draft and its unfinished matches to `pending`, clearing `finalized_at` and `finalized_by`; allowed only while the round is In Progress and no result is recorded (otherwise `ROUND_NOT_OPEN`). Un-finalizing round 1 also returns the tournament to `setup` and unlocks registration, bracket size, and pairing strategy (FR-6.10).

### 5.6 Qualifying Pool Endpoints

Used only when more than 128 tournament fighters are registered (REQUIREMENTS FR-10.x).

```
POST   /api/tournaments/:id/pools/generate              (builds pools, snake seeds, schedules; rejected with FIELD_TOO_LARGE above the maximum field size)
GET    /api/tournaments/:id/pools                       (pools with members, schedules, standings; spectators only after pools are finalized)
PUT    /api/tournaments/:id/pools/swap                  (move or swap fighters between pools while pools are in Draft; version-checked; same validation style as pairings/swap)
POST   /api/tournaments/:id/pools/finalize              (locks registration and membership; makes pools visible; pool results can then be recorded)
PUT    /api/tournaments/:id/pools/bouts/:boutId/result  (records or corrects a decided pool bout; winnerId must be a participant; no tie or draw; rejected with POOLS_NOT_FINALIZED, POOL_RESULTS_LOCKED, or INVALID_WINNER — a double kill is re-run, FR-6.16)
POST   /api/tournaments/:id/pools/tiebreaks             (creates the sudden-death bouts for any unresolved tie)
POST   /api/tournaments/:id/pools/finalize-results      (rejected with POOL_TIES_UNRESOLVED or POOL_RESULTS_INCOMPLETE; sets advancing and cut fighters)
PUT    /api/tournaments/:id/settings/max-field-size     (default 256, hard limit 384; locked once pools are finalized)
```

Pool membership mutations send the current `poolStageVersion` and increment it on success; a stale request returns `409 STALE_STATE` (FR-2.4.13). Registering a fighter beyond `maxFieldSize` is rejected with `FIELD_TOO_LARGE`; the message names the maximum.

---

## 6. Real-time Events

Event names and payloads below are transport-independent. Spectators and admin clients receive them over Server-Sent Events; admin clients send commands over REST (Section 5). Clients that reconnect resynchronize from the latest tournament state.

### 6.1 Admin Commands

Commands are REST requests (Section 5); for example:
```
PUT /api/tournaments/:id/matches/:matchId/result
PUT /api/tournaments/:id/pairings/:matchId/swap
```
The server commits the change and then broadcasts the resulting events to all subscribed clients.

### 6.2 Server → Client Events

Events are sent as Server-Sent Events (`event:` and `data:` lines):

```text
event: match:completed
data: {"matchId":"...","winnerId":"...","loserId":"...","timestamp":"..."}

event: bracket:updated
data: {"tournamentId":"...","bracket":{...}}

event: round:generated
data: {"tournamentId":"...","round":2,"matches":[...]}   // generated as a Draft after finalize-results; admin clients only until the round is finalized (FR-6.13)

event: round:status
data: {"tournamentId":"...","round":2,"status":"in_progress"}
// draft -> in_progress -> completed (finalize starts In Progress; finalize results completes and locks).
// Spectators receive events for a round only once it is finalized (FR-6.13).

event: pairing:updated
data: {"tournamentId":"...","round":2,"version":6}
// admin clients only; carries the round version so a stale client resynchronizes

event: tournament:completed
data: {"tournamentId":"...","championId":"..."}

event: fighter:status
data: {"fighterId":"...","status":"...","bracket":"..."}

event: pool:bout-completed
data: {"tournamentId":"...","poolId":"...","boutId":"...","winnerId":"...","loserId":"..."}

event: pool:stage-status
data: {"tournamentId":"...","status":"in_progress"}
// draft -> in_progress -> completed

event: pool:updated
data: {"tournamentId":"...","poolStageVersion":3}
// admin clients only while pools are in draft; carries the pool stage version
```

Qualifying pool events are sent only after the pools are finalized, except `pool:updated` (admin clients while editing draft pools). Pairing and pool update events carry the new round version or `poolStageVersion`, so clients can discard stale local state.

---

## 7. Algorithms

### 7.0 Engine Boundary (pure functions)

The `engine` package is pure. It has no database, HTTP, clock, or filesystem access. Randomness (random pairing, random bye recipients, random assignment within the unseeded group) is passed in as a seeded generator, so a test can reproduce any run.

The engine works in one direction only:

```
EngineState + command  ->  { EngineState, EnginePlan }
```

- **`EngineState`** is an immutable snapshot: tournament settings, fighters, rounds, matches, match history, and pool data. It is plain data, not ORM entities.
- **`EnginePlan`** is the list of changes the server must persist in one transaction: `matchUpdates`, `fighterUpdates`, `roundUpdates`, `insertedMatches`, and the real-time `events` to broadcast after commit. It also carries findings and warnings (empty slots, duplicate fighters, rematches, bye shortages, pool-mate pairings) for the UI.
- The server validates the command, loads the snapshot, calls the engine, and applies the plan atomically. It never mutates tournament state outside a plan.

The complete set of pure entry points:

```typescript
// Round 1 pairing and adjustment
generateInitialPairings(state: EngineState, command: { strategy: 'random' | 'precedence' | 'challenge' | 'manual'; seed: number; assignments?: SlotAssignment[] }): EngineResult
recordChallengeSelection(state: EngineState, selection: { selectingFighterId: string; selectedFighterId: string; enteredByAdmin?: boolean }): EngineResult
closeChallengePhase(state: EngineState, command: { seed: number }): EngineResult  // leftover fighters pair randomly; bye only for an odd leftover
swapPairingSlots(state: EngineState, command: { matchId: string; fromSlot: Slot; toMatchId: string; toSlot: Slot; expectedVersion: number }): EngineResult
assignPairingSlot(state: EngineState, command: { fighterId: string; matchId: string; slot: Slot; expectedVersion: number }): EngineResult
undoLastPairingChange(state: EngineState, command: { round: number; changeId: string; expectedVersion: number }): EngineResult  // latest swap/assignment only
resetPairings(state: EngineState, command: { round: number; expectedVersion: number }): EngineResult  // restores generatedSlots; clears undo

// Round lifecycle
finalizeRound(state: EngineState, roundNumber: number, acknowledgements: FinalizeAcknowledgements): EngineResult
unfinalizeRound(state: EngineState, roundNumber: number): EngineResult
recordResult(state: EngineState, matchId: string, winnerId: string, notes?: string): EngineResult
finalizeRoundResults(state: EngineState, roundNumber: number): EngineResult
generateRound(state: EngineState, roundNumber: number): EngineResult
resolvePassesAndVoids(state: EngineState, roundNumber: number): EngineResult
placeDropIns(state: EngineState, roundNumber: number): EngineResult

// Qualifying pools (more than 128 fighters)
generatePools(state: EngineState, command: { seed: number }): EngineResult
swapPoolMembers(state: EngineState, command: { fighterIdA: string; fighterIdB: string; expectedVersion: number }): EngineResult
finalizePools(state: EngineState): EngineResult
recordPoolBoutResult(state: EngineState, boutId: string, winnerId: string): EngineResult
createTiebreakBouts(state: EngineState, poolId: string): EngineResult  // finite single-elimination mini-brackets for ties spanning an advancing place
finalizePoolResults(state: EngineState): EngineResult
```

`Slot` is `'fighter1' | 'fighter2'`. `FinalizeAcknowledgements` lists every finding the administrator acknowledged (empty slots, duplicate fighters, rematches, bye warnings). `EngineResult` is `{ state: EngineState, plan: EnginePlan }`. Version checks return a stale-state error rather than a plan. The algorithms in 7.4 and 7.5 are written as orchestration pseudocode for readability; the implementation keeps the rule logic in these pure functions and the transaction and broadcast in the server (Section 3.2).

### 7.1 Dynamic Bracket Size Calculation

```javascript
function calculateTargetBracketSize(fighterCount) {
  if (fighterCount <= 0) {
    throw new Error('Fighter count must be positive');
  }
  if (fighterCount > 128) {
    // Fields of more than 128 are cut to exactly 128 by the qualifying pools (7.6) before this runs
    throw new Error('Main bracket supports at most 128 fighters');
  }
  
  // Determine target bracket size (next power of 2: 16, 32, 64, or 128)
  if (fighterCount <= 16) return 16;
  if (fighterCount <= 32) return 32;
  if (fighterCount <= 64) return 64;
  return 128;
}
```

### 7.2 Bye Assignment (fought and unfought byes in round 1)

```javascript
// With at least bracketSize / 2 fighters, byes never exceed the number of round 1
// matches, so each round 1 match has at most one bye slot (REQUIREMENTS FR-3.6).
// A bye recipient is placed in a match of its own; no match holds two bye recipients.
function assignByes(fighters, bracketSize, strategy, seed) {
  const byesNeeded = bracketSize - fighters.length;
  if (byesNeeded < 0) throw new Error('Too many fighters for bracket size');
  if (byesNeeded > bracketSize / 2) throw new Error('Too few fighters for bracket size');

  let recipients;
  if (strategy === 'precedence') {
    recipients = [...fighters].sort(byPrecedence).slice(0, byesNeeded); // top seeds
  } else if (strategy === 'random') {
    recipients = shuffle([...fighters], seed).slice(0, byesNeeded);
  } else {
    recipients = []; // challenge-in pairs everyone (FR-2.3.1); manual: admin-chosen
  }
  return { recipients, byesNeeded };
}

// Challenge-in does not use this function to hand out byes. Every entrant is paired
// (randomly for leftovers; one bye only if the count is odd). If the bracket is
// under-filled, the empty round-1 positions become passes or voids in later rounds (7.5).

// Every bye is a pass credited as a win with no loss (FR-3.2). Decide how each bye
// is played. A bye fighter is reusable and may fight several byes in the round, so
// every bye is fought whenever at least one bye fighter is registered and used;
// when none is available (or the admin elects not to use one) every bye is unfought.
function resolveByeModes(recipients, byeFighters) {
  if (byeFighters.length === 0) {
    return recipients.map(fighter => ({ type: 'unfought', fighter, byeFighter: null }));
  }
  return recipients.map((fighter, i) => ({
    type: 'fought',
    fighter,
    byeFighter: byeFighters[i % byeFighters.length] // reused when fewer bye fighters than byes
  }));
}
```

A match between two tournament fighters is always a normal match (winner advances, loser takes a first loss and drops to the loser's bracket, FR-3.5); the engine never pairs two bye recipients to give both a bye. Registered bye fighters are still paired: when one is available and used, every bye recipient gets a fought bye against a bye fighter (reused as needed), and only when none is available does the shortage warning offer unfought byes (FR-3.3, FR-3.5.1). Placing a second tournament fighter into a bye slot while round 1 is Draft converts the match into a normal match (FR-2.4.7). The choice to use bye fighters is reflected in the round-1 match rows themselves, so no persistent setting is stored; re-generating round 1 re-offers the choice.

### 7.3 Rematch Avoidance

Winner's bracket pairings are fixed by bracket position and are never rearranged. Rematch avoidance applies only to where fighters who just lost in the winner's bracket are placed in loser's bracket drop-in rounds (REQUIREMENTS FR-5.4.1). It runs when the drop-in round is generated, once all inputs are known; the resulting pointers (`loserTo` from the winner's-bracket round and the matching slots) are provisional while the drop-in round is Draft and are committed when it is finalized (see 7.4). The administrator may still change the pairings before finalization (FR-6.14); rematches are avoided whenever an alternative exists, and any unavoidable rematch is flagged.

Placement is solved as a **minimum-cost assignment**, not a rotation heuristic. For each drop-in and each waiting survivor slot, the cost is 1 if the two fighters have already met in the tournament and 0 otherwise. The engine finds a perfect matching with the lowest total cost using the Hungarian algorithm (O(n³); n is at most 64, so this is well under a millisecond). If a zero-rematch matching exists, it is found. A rematch is flagged only when every possible matching has at least one.

```javascript
// dropIns: fighters who just lost in the winner's bracket
// survivorSlots: waiting loser's bracket survivors, one per slot
// Returns { placements, rematches }; rematches > 0 means no zero-rematch assignment exists, so the minimum-rematch assignment is used and its rematches are flagged to the admin.
function assignDropIns(dropIns, survivorSlots, matchHistory) {
  // A slot left empty by a pass or void has no survivor; skip it here.
  const slots = survivorSlots.filter(Boolean);
  const n = Math.min(dropIns.length, slots.length);

  // cost[i][j] = 1 when dropIns[i] and slots[j] have already fought
  const cost = dropIns.slice(0, n).map(dropIn =>
    slots.slice(0, n).map(slot =>
      hasMatchHistory(dropIn.id, slot.fighterId, matchHistory) ? 1 : 0
    )
  );

  const assignment = minCostPerfectMatching(cost); // Hungarian algorithm
  const placements = assignment.map((slotIndex, i) => ({
    dropIn: dropIns[i],
    slot: slots[slotIndex]
  }));
  const rematches = assignment.reduce(
    (count, slotIndex, i) => count + cost[i][slotIndex], 0
  );
  return { placements, rematches };
}
```

If passes or voids leave fewer survivors than drop-ins, the extra drop-ins are settled by the pass and void rules in 7.5; the engine never forces a rematch just to fill a slot. The assignment is deterministic for a given state and seed.

```javascript
function hasMatchHistory(fighter1Id, fighter2Id, history) {
  return history.some(match =>
    (match.fighterAId === fighter1Id && match.fighterBId === fighter2Id) ||
    (match.fighterAId === fighter2Id && match.fighterBId === fighter1Id)
  );
}
```

### 7.4 Double Elimination Bracket Progression

The full bracket graph (winner's bracket, loser's bracket, grand finals) is generated up front. Every match records where its winner and loser go (`winnerTo`, `loserTo`). A match is created before its participants are known. There are two explicit exceptions:

- **Challenge-in** pairs every entrant, so round 1 can be under-filled: the empty positions have no match row, and the matches they feed resolve as passes or voids in later rounds (7.5).
- The **Grand Finals reset match** is inserted after GF1 whenever the one-loss finalist wins GF1; the reset is mandatory, not a setting. The Grand Finals continues until one finalist has 2 losses (FR-4.7).

Each round's pairings are generated as a **Draft** and are not public until the round is finalized (FR-6.8, FR-6.13). The structurally fixed slots come from the graph; anything that depends on who actually advanced — the placement of loser's-bracket drop-ins in particular (7.3) — is chosen when the round is generated, may be adjusted by the administrator while the round is Draft (FR-6.14), and is committed when the round is finalized. The stored pointers (`winnerTo`, `loserTo`) reflect the current Draft assignment and are frozen at finalization.

The functions below are orchestration pseudocode that shows the rules. The pure engine versions (Section 7.0) take an `EngineState` snapshot and return an `EnginePlan`; the server applies the plan in one transaction and then broadcasts events.

Recording a result and applying its consequences are two separate steps. Finalizing a round moves it to In Progress and marks its unfinished matches `in_progress`; recording a result completes that match. While a round is in progress its results are provisional and can be corrected, and the first result blocks un-finalizing the round; un-finalizing a round with no results returns its unfinished matches to `pending`. Nothing downstream is touched until the administrator finalizes the round's results, after which they are locked. This is because a correction after the next round exists could change every pairing below that point (REQUIREMENTS FR-6.6, FR-6.15).

```javascript
// Step 1: record (or correct) a result. Affects only this match.
// No bout or match ends in a tie or draw (FR-6.16). A double kill is not a
// result: the bout is re-run until one fighter is declared winner and the
// other loser. Nothing is recorded for the double kill itself (the re-run may
// be noted in notes), and a double-kill entry is rejected.
function recordResult(matchId, winnerId, notes) {
  const match = getMatch(matchId);

  // Results are accepted only while the round is In Progress (FR-6.7, FR-6.11)
  // and only until the round's results are finalized (FR-6.6). Finalizing the
  // round starts In Progress; the first recorded result blocks un-finalizing
  // (FR-6.10). Unfought byes are resolved at step 2.
  const round = getRound(match.tournamentId, match.round);
  if (round.status === 'completed') throw new ApiError('RESULTS_LOCKED');
  if (round.status === 'draft') throw new ApiError('ROUND_NOT_FINALIZED');
  // Passes, voids, and unfought byes are completed without a bout; no result is entered for them.
  if (match.autoResolution || (match.isByeFight && !match.byeFighterId)) {
    throw new ApiError('MATCH_ALREADY_COMPLETED');
  }
  if (winnerId !== match.fighter1Id && winnerId !== match.fighter2Id) {
    throw new ApiError('INVALID_WINNER');            // includes any attempt to record a tie/draw
  }

  // A fought bye is a pass: the tournament fighter advances with a win and no loss,
  // whatever the bout outcome. The actual outcome is kept for reference only.
  // Win credit is applied at step 2. Bye fighters receive no wins or losses.
  if (match.isByeFight) {
    updateMatch(matchId, {
      winnerId: tournamentFighterOf(match), loserId: null,
      actualWinnerId: winnerId, notes, status: 'completed'
    });
    return;
  }

  const loserId = match.fighter1Id === winnerId ? match.fighter2Id : match.fighter1Id;
  updateMatch(matchId, { winnerId, loserId, notes, status: 'completed' });
}

// Step 2: finalize the round's results (FR-6.15). One transaction; irreversible.
function finalizeRoundResults(tournamentId, roundNumber) {
  const round = getRound(tournamentId, roundNumber);
  const matches = getRoundMatches(tournamentId, roundNumber);

  if (round.status !== 'in_progress') {
    throw new ApiError('ROUND_NOT_OPEN');
  }
  resolveUnfoughtByes(matches);                      // completes unfought byes: winner = the lone entrant, no loss
  if (matches.some(m => m.status !== 'completed')) {
    throw new ApiError('RESULTS_INCOMPLETE');
  }

  transaction(() => {
    for (const match of matches) applyProgression(match);
    setRoundStatus(round, 'completed');              // results are now locked
    if (hasDeclaredChampion(tournamentId)) {
      completeTournament(tournamentId);              // a finalist has 2 losses: set completed_at/status
    } else {
      generateNextRoundDraft(tournamentId);          // Draft; saves generatedSlots; resolves passes and voids (7.5)
    }                                                  // After GF1 won by the one-loss finalist, this is the reset round (one match)
  });
}

function applyProgression(match) {
  if (match.isByeFight) {
    fillSlot(match.winnerTo, match.winnerId);        // fought or unfought bye
    incrementWins(match.winnerId);                   // every bye for an entrant is a win; no loss
  } else if (match.autoResolution) {
    if (match.autoResolution === 'pass') {
      fillSlot(match.winnerTo, match.winnerId);      // single-entrant pass: advances, +1 win, no loss
      incrementWins(match.winnerId);
    }
    // void: nothing advances and nothing is credited
  } else if (match.bracketType === 'winners') {
    fillSlot(match.winnerTo, match.winnerId);
    incrementWins(match.winnerId);
    incrementLosses(match.loserId);
    fillSlot(match.loserTo, match.loserId);          // drops into the loser's bracket drop-in slot
  } else if (match.bracketType === 'losers') {
    fillSlot(match.winnerTo, match.winnerId);
    incrementWins(match.winnerId);
    incrementLosses(match.loserId);                  // second loss
    eliminateFighter(match.loserId);
  } else if (match.bracketType === 'grand_finals') {
    incrementWins(match.winnerId);
    incrementLosses(match.loserId);
    handleGrandFinalsResult(match);                  // declares champion, or creates the reset match (below)
  }
}

// FR-4.7: the Grand Finals continues until one finalist has 2 losses. The
// reset is mandatory; there is no setting that skips it.
function handleGrandFinalsResult(match) {
  const loser = getFighter(match.loserId);
  if (match.bracketRound === 1 && loser.losses === 1) {
    // The one-loss finalist beat the undefeated champion in GF1. Both now
    // have 1 loss, so the reset match (bracketRound 2) between the same two
    // fighters is always created and becomes the next Draft round.
    createGrandFinalsResetMatch(match);
  } else {
    // GF1 won by the undefeated champion, or any result of the reset match:
    // the loser has a second loss and the winner is champion.
    eliminateFighter(match.loserId);
    setTournamentChampion(match.winnerId);
  }
}
```

A double kill is never stored as a result: it is re-run, and only the decided outcome is recorded. The winner/loser pair drives win and loss credit exactly as in the table below.

Win and loss credit is applied only at Finalize Results, for both brackets and every match type:

| Situation | Winner / advancing fighter | Loser / other fighter |
|---|---|---|
| Regular bout (winner's or loser's bracket) | +1 win | +1 loss |
| Grand Finals bout or reset bout | +1 win | +1 loss |
| Fought bye | Tournament fighter: +1 win, no loss; actual bout outcome stored for reference only | Bye fighter: no win or loss |
| Unfought bye | Tournament fighter: +1 win, no loss | — |
| Pass (single entrant in a later round) | Tournament fighter: +1 win, no loss | — |
| Void (no entrant) | No win or loss | No win or loss |

Bye fighters are non-entrants: they never advance and receive no wins or losses in any situation. A regular loser in the winner's bracket takes a first loss and drops; a loser's bracket loser takes a second loss and is eliminated.

### 7.5 Passes and Voids

A bye in winner's round 1 produces no loser, so the loser's bracket slot it feeds is never filled. Challenge-in can also under-fill winner's round 1, so some winners' bracket slots are never filled (REQUIREMENTS FR-2.3.1, FR-3.6, FR-4.8). The bracket graph is built with its structural `winnerTo`/`loserTo` pointers in place; whether a slot will ever be filled is decided later, from the feeder matches.

```javascript
// Called while generating a round's Draft, after the previous round's results were applied.
function resolvePassesAndVoids(tournamentId, roundNumber) {
  const matches = getRoundMatches(tournamentId, roundNumber)
    .filter(m => m.bracketType === 'winners' || m.bracketType === 'losers')
    .filter(m => !m.isByeFight);       // round-1 byes are never rewritten as later-round passes/voids

  for (const match of matches) {                     // a pass resolved now is settled input for later rounds
    const feeders = getFeeders(match);               // matches whose winnerTo or loserTo point at this match
    if (feeders.some(f => f.status !== 'completed')) continue;   // an input is still unknown

    const fighters = [match.fighter1Id, match.fighter2Id].filter(Boolean);
    if (fighters.length === 2) continue;             // a real match

    if (fighters.length === 1) {
      updateMatch(match.id, {
        autoResolution: 'pass', winnerId: fighters[0], loserId: null, status: 'completed'
      });
      fillSlot(match.winnerTo, fighters[0]);         // advances with no bout; win credited at Finalize Results
    } else {
      updateMatch(match.id, { autoResolution: 'void', winnerId: null, loserId: null, status: 'completed' });
      // nothing is passed on; the match it feeds is settled by the same rule
    }
  }
}
```

Round-1 byes are not resolved by this function: a fought bye is completed when its actual outcome is recorded, and an unfought bye when results are finalized; both credit the tournament fighter a win and no loss (FR-3.2, FR-3.3). A round-1 match between two tournament fighters is a normal match and has two participants.

Passes and voids are created already completed, so they never block finalizing a round or finalizing results. A pass credits a win and no loss, exactly like a bye (FR-3.2); a void credits nothing. They are excluded from match history (they are not bouts) and are drawn as passes (or voids) in the bracket view. In a full winners' bracket after round 1 every match has two participants, so passes occur there only when challenge-in under-fills round 1. A missing feeder position (an empty round-1 slot) is a settled empty, not an unknown match.

### 7.6 Qualifying Pools (More Than 128 Fighters)

Runs before round 1 when the tournament has more than 128 tournament fighters (REQUIREMENTS FR-10.x). It is a pure function over the fighter list, so it lives in the bracket engine module and is covered by the same property-based tests.

```javascript
const MAIN_BRACKET_SIZE = 128;
const ADVANCE_PER_POOL = 2;
const POOLS_FOR_LARGE_FIELD = 64; // 64 pools x 2 advancing = 128

// Returns { pools: [{ number, size }], skipping: Integer }
function calculatePoolLayout(fighterCount, maxFieldSize = 256) {
  if (maxFieldSize > 384) throw new Error(`Maximum field size is ${maxFieldSize}`);
  if (fighterCount <= MAIN_BRACKET_SIZE) return { pools: [], skipping: fighterCount };
  if (fighterCount > maxFieldSize) {
    throw new Error(`Maximum field size is ${maxFieldSize}`);
  }

  if (fighterCount <= 192) {
    // Cut exactly (N - 128) fighters with pools of 3, each cutting one
    const poolCount = fighterCount - MAIN_BRACKET_SIZE;
    return {
      pools: Array.from({ length: poolCount }, (_, i) => ({ number: i + 1, size: 3 })),
      skipping: fighterCount - poolCount * 3
    };
  }

  // 193 to 384: 64 pools whose sizes differ by at most 1
  const base = Math.floor(fighterCount / POOLS_FOR_LARGE_FIELD);
  const larger = fighterCount % POOLS_FOR_LARGE_FIELD;      // this many pools get one extra fighter
  return {
    pools: Array.from({ length: POOLS_FOR_LARGE_FIELD }, (_, i) => ({
      number: i + 1,
      size: i < larger ? base + 1 : base
    })),
    skipping: 0
  };
}
```

Steps:

1. **Choose the pooled fighters.** For 129 to 192 fighters, the pooled fighters are the lowest-precedence `3 × (N − 128)`; everyone else skips. For 193 or more, everyone is pooled. Unseeded fighters count as lowest precedence, ordered randomly.
2. **Snake seed.** Sort the pooled fighters by precedence and deal them across the pools as 1 to P, then P to 1, and so on, skipping a pool once it is full. Each pool gets a similar spread of strong and weak fighters.
3. **Generate the schedule.** Use the circle method for each pool: pools of 4 and 6 give `n - 1` rounds of `n / 2` bouts, and pools of 3 and 5 add a bye slot so one fighter rests each round. Every pair meets once and a fighter is in at most one bout per pool round. A pool bout that ends in a double kill is not recorded: it is re-run until a winner and loser are declared (FR-6.16).
4. **Standings.** These are pool standings only; bracket matches always have a winner and a loser. Rank by wins, then head-to-head between exactly two tied fighters (head-to-head takes precedence even when the two-way tie spans the last advancing place; if the two fighters split or did not meet, the tie is unresolved and goes to the mini-bracket below). Any tie among three or more fighters, or any two-way tie whose head-to-head does not break it, including any such tie spanning the last advancing place, creates tiebreak bouts (`bout_type = 'tiebreak'`) as one finite single-elimination mini-bracket: every tied fighter enters, ordered by precedence (random for unseeded fighters), with byes to the highest precedence as needed. It finishes in at most `k − 1` bouts for `k` tied fighters; the finalists take two tied advancing places, or the winner takes one. Tiebreak bouts continue the `pool_round` numbering after the group schedule (each mini-bracket round is one further `pool_round`), so a fighter is still in at most one bout per `pool_round`. `final_rank` of tied fighters follows the mini-bracket: winner, then runner-up, then fighters grouped by the mini-bracket round they were eliminated in, ordered within a group by precedence (random for unseeded). Ties that do not affect an advancing place need no extra bouts and are ordered by precedence (random for unseeded) for `final_rank`. Tiebreak bouts are excluded from pool standings and never count as bracket losses. Finalizing pool results is rejected with `POOL_TIES_UNRESOLVED` while any tie remains.
5. **Advance.** Finalizing pool results writes `final_rank` and `advanced`, sets cut fighters to `eliminated_in_qualifying`, and returns the 128 entrants: the 2 advancers from each pool plus the fighters who skipped. Pool results never change `wins` or `losses`.
6. **Round 1 pairing.** The normal pairing strategies run on the 128 entrants with an extra rule: when a choice exists, do not pair two fighters from the same pool (the `pool-mates` check in `checkRematchNecessity`). Unavoidable or manual pool-mate pairings are warnings, never blocked.

Test invariants: the number of entrants always equals exactly 128, the largest and smallest pool differ by at most 1, and no fighter is in two pools.

---

## 8. Security Considerations

Admin access is protected by a per-tournament PIN (stored hashed). All network traffic is served over HTTPS on the local network using a locally generated certificate or local CA whose trust is installed on the admin devices during deployment; plain HTTP only redirects to HTTPS (NFR-4.4). Spectator pages are read-only.

### 8.1 Authentication & Sessions
- Admin endpoints require a session obtained by submitting the per-tournament admin PIN by POST over HTTPS; the PIN is never placed in a URL or query string
- On success the server issues a Secure, HttpOnly, SameSite session cookie (or token); sessions expire, and logout invalidates them
- PIN attempts and session use are rate-limited to resist guessing
- Spectator endpoints are read-only and need no authentication
- CORS configuration for allowed origins

### 8.2 Data Validation
- Input validation on all API endpoints
- Sanitization of user-provided data
- Tournament state validation before operations
- Match result validation (winner must be participant)
- Expected pairing or pool version checked on every mutation; stale requests return `409 STALE_STATE` and change nothing (FR-2.4.13)

### 8.3 SSE Stream Security
- The event stream is read-only, served over the same HTTPS origin, and never accepts state changes
- Spectators receive no Draft-round data (FR-6.13); any admin-scoped events use the same session cookie/token as admin REST calls
- Connection attempts are rate-limited and idle connections are closed; clients reconnect with backoff and resynchronize from a state snapshot

---

## 9. Performance Optimization

A 128-fighter double elimination bracket has about 254 matches, so the data is small. The target is one local server (see Section 10). Optimize only where measurement shows a need.

### 9.1 Database
- SQLite in WAL mode; indexes on `tournamentId`, `fighterId`, and `matchId`
- Transactional writes for every result, including the winner/loser slot updates
- No separate caching layer; a full bracket read is a single small query
- Paginate match lists (50 per page) and virtualize them (NFR-1.7)

### 9.2 Real-time Updates
- Broadcast only to clients subscribed to the tournament
- Send deltas (changed matches and affected fighters) rather than the full bracket
- Coalesce rapid updates; clients reconnect and resynchronize from the latest state
- Capacity is limited mainly by the local Wi-Fi network; test with 200 concurrent viewers

### 9.3 Frontend
- Lazy load the bracket view and the admin pairing tools
- Memoize expensive layout calculations
- Optimistic UI updates for the admin, rolled back on server error
- Cache the app shell with a service worker so the UI loads without internet

### 9.4 Bracket Visualization
- Render the bracket as SVG or HTML/CSS at every size; canvas is not needed for about 254 matches
- Pan and zoom with CSS transforms (debounced)
- Small brackets (≤32): full view with detailed match cards
- Medium brackets (33-63 fighters): focused view with collapsible completed rounds
- Large brackets (64+ fighters; the main bracket is at most 128): compact view with minimap and viewport culling
- Mobile: list view with expandable match details

---

## 10. Deployment Architecture

The primary deployment is a single local laptop (or similar device) that runs the whole system and serves other devices over a local Wi-Fi network or hotspot. No internet connection is required (REQUIREMENTS C-7, A-2).

```
┌─────────────────────────────────────────────┐
│          Laptop (tournament server)         │
│  ┌───────────────────────────────────────┐  │
│  │  Node.js process                      │  │
│  │  - REST API                           │  │
│  │  - Real-time channel (SSE) over HTTPS │  │
│  │  - Static web UI (PWA)                │  │
│  └───────────────────┬───────────────────┘  │
│                      │                      │
│            ┌─────────▼─────────┐            │
│            │  SQLite DB file   │            │
│            └───────────────────┘            │
└──────────────────────┬──────────────────────┘
                       │ Local Wi-Fi / hotspot
        ┌──────────────┼──────────────┐
        │              │              │
 ┌──────▼──────┐ ┌─────▼─────┐ ┌──────▼──────┐
 │ Admin (MOL) │ │ MOL       │ │ Spectator   │
 │ laptop/     │ │ deputy    │ │ phones and  │
 │ tablet      │ │ tablet    │ │ tablets     │
 └─────────────┘ └───────────┘ └─────────────┘
```

### 10.1 Operations
- Start with a single command (or a packaged executable / Docker image); one process, one database file
- **HTTPS on the local network:** the server presents a locally generated certificate or local CA, and its trust is installed on the admin devices during deployment. Plain HTTP redirects to HTTPS. The admin PIN is submitted only over HTTPS and exchanged for a Secure, HttpOnly, SameSite session cookie or token (NFR-4.4)
- Every recorded result is committed to SQLite (WAL mode) before it is acknowledged (NFR-3.2)
- The database file is copied to a second location after every result (for example a USB drive, or cloud storage when internet is available)
- The admin UI is protected by a per-tournament admin PIN or token; spectator pages are read-only
- The web UI is installable as a PWA from the trusted HTTPS secure context, so the app shell loads even if the server briefly restarts

### 10.2 Optional hosted deployment
Hosting in the cloud is not a requirement. If it is added later, the same application can run on one small server; swap SQLite for PostgreSQL 17+ through the ORM, and add Redis, replicas, or a worker only if measurements show a need.

---

## 11. Monitoring & Logging

- Structured application and error logs written to local files
- Audit log of every administrative action (who, what, when) satisfying NFR-4.3
- A `/health` endpoint reporting server status, database status, and connected client count
- Optional: error tracking (for example Sentry) when internet is available
- Bracket generation time is logged, to confirm the performance targets in NFR-1.1/1.2

---

**Document End**