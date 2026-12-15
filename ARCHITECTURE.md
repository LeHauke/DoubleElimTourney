# SCA Heavy Combat Tournament System
## System Architecture Document

**Version:** 2.2
**Date:** 2026-12-15
**Enhancement:** 128 Fighter Support with Dynamic Bracket Sizing; v2.1 targets local (laptop) deployment, adds manual pairing, and corrects bye and loser's bracket handling; v2.2 adds qualifying round robin pools for fields of more than 128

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
                    │   WebSocket   │
                    │   Connection  │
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
- **Real-time:** EventSource (Server-Sent Events) client; Socket.io-client remains an option
- **Offline:** PWA service worker caches the app shell

### 2.2 Backend
- **Runtime:** Node.js 22 LTS or newer with TypeScript
- **Framework:** Express 5 (Fastify or Hono are acceptable alternatives)
- **Real-time:** Server-Sent Events for spectators; WebSocket or plain REST posts for admin actions
- **API Style:** RESTful, plus a real-time event stream
- **Validation:** Zod
- **Authentication:** per-tournament admin PIN or token (JWT optional)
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
│   ├── PairingAdjustment/          ← NEW
│   │   ├── UnassignedList          (manual pairing: fighters not yet placed in a slot)
│   │   ├── PairingList             (renders all generated match slots as cards)
│   │   ├── DraggableFighterSlot    (draggable fighter card within a match slot)
│   │   ├── DropTarget              (drop zone; highlights valid/invalid on hover)
│   │   ├── RematchWarningBadge     (flagged when a swap would create a rematch)
│   │   └── AdjustmentToolbar       (Undo, Reset to Generated, Finalize Round / Un-finalize)
│   └── TournamentSettings
├── MatchManagement/
│   ├── ActiveMatches
│   ├── MatchResultForm
│   └── RoundController
└── TournamentControl/
    ├── FinalizeRound               (finalizing round 1 starts the tournament; see 3.1.5)
    ├── AdvanceRound                (generates the next round as a Draft)
    └── CompleteTournament
```

#### 3.1.2 Bracket Visualization
```
BracketView/
├── WinnersBracket/
│   ├── Sweet16Display
│   ├── Elite8Display
│   ├── SemiFinalsDisplay
│   └── FinalsDisplay
├── LosersBracket/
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
├── CurrentMatches
├── TournamentProgress
└── FighterStats
```

#### 3.1.4 Pairing Adjustment UI — Interaction Design

The `PairingAdjustment` panel is shown for any round in **Draft** status, starting with the **"Review Initial Bracket"** step for round 1. It becomes read-only as soon as the round is finalized (see 3.1.5).

**Layout:**
- Each generated match is a row with two `DraggableFighterSlot` cards (`Fighter A | vs | Fighter B`).
- Bye matches show the tournament fighter slot as draggable; the bye-fighter slot is a static label.
- Rows are ordered by match number and scroll vertically.

**Drag-and-drop mechanics (dnd-kit, which supports mouse, touch, and keyboard sensors; the native HTML5 API is not used because it does not work on touch devices):**
- Dragging a slot reduces its opacity and sets `cursor: grabbing`.
- Valid `DropTarget` slots highlight in blue while hovered; invalid targets (same match, same fighter) show a red border and reject the drop.
- In manual pairing mode (FR-2.5), an **Unassigned** list sits beside the pairing list; fighters are dragged from it into empty slots or onto occupied slots (swapping the occupant back to the list). **Finalize Round** stays disabled until every slot is filled and no fighter appears twice.
- On a successful drop the client dispatches an optimistic state update, then calls the server swap endpoint. On error, the optimistic update is rolled back.

**Keyboard accessibility (FR-2.4.11):**
- Tab moves focus between fighter slots.
- Spacebar on a focused slot enters "swap mode" (selection border appears).
- Tabbing to another slot and pressing Enter confirms the swap.
- Escape cancels swap mode without changes.

**Rematch detection:**
- After each swap the client evaluates the updated pairings against match history already held in local state and renders a `RematchWarningBadge` on any match where both fighters have a prior head-to-head result in the current tournament.
- The server also validates on `PUT /api/tournaments/:id/pairings/:matchId/swap` and returns a `rematchWarnings` array in the response.

**Undo / Reset:**
- Component state holds a single prior-pairing snapshot (last swap). "Undo" restores it without a server call by re-dispatching the inverse swap.
- "Reset to Generated" calls `POST /api/tournaments/:id/pairings/generate` with the original strategy to restore server-authoritative pairings.

#### 3.1.5 Round Finalization Flow

Every round, starting with round 1, moves through a **Draft → Finalized → In progress → Completed** lifecycle (REQUIREMENTS FR-6.7 to FR-6.15; data model in 4.5).

- **Draft:** the admin sees the pairings in the `PairingAdjustment` panel and can drag, swap, undo, or reset. The match result form is disabled. Spectators do not see the round.
- **Finalize Round:** a single button in `AdjustmentToolbar`. The client shows any outstanding rematch or bye warnings and asks for acknowledgement; the server rejects the request if any slot is empty or any fighter appears twice. On success the pairings freeze, the scoring phase begins, and spectators can see the round.
- **Finalized, no results yet:** the round is not yet "open". The toolbar shows **Un-finalize** so pairings can be adjusted again.
- **In progress:** the first recorded result opens the round and removes Un-finalize. Results are provisional and can be corrected; nothing downstream changes yet. Standings shown in this state are marked provisional.
- **Finalize Results:** enabled once every match has a result. A confirmation dialog warns that the action cannot be undone. It locks the round's results, applies advancement and eliminations, and generates the next round as a Draft (or completes the tournament after the Grand Finals). The round is then **Completed**, and no function reopens it.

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
  startTournament(tournamentId)
  advanceRound(tournamentId)
  completeTournament(tournamentId)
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
- Prevent unnecessary rematches

**Key Methods:**
```javascript
class PairingService {
  generateInitialPairings(fighters, byeFighters, strategy)
  randomPairing(fighters)
  precedencePairing(fighters)
  challengeInPairing(fighters, selections) // lowest precedence selects first, from the top half
  manualPairing(fighters, assignments)     // Crown's choice: admin-assigned slots, validated on confirm
  calculateTargetBracketSize(fighterCount) // Determines 16/32/64/128
  assignByes(fighters, bracketSize, strategy)   // all byes in round 1 (see 7.2)
  resolveByeModes(recipients, byeFighters, onShortage)
  detectByeFighterShortage(tournamentFighters, byeFighters, targetSize)
  createByePairings(fighters, count, strategy)
  createRegularByeFights(fighters, byeFighters, count)
  generateNextRoundPairings(bracket, previousMatches)
  checkRematchNecessity(fighter1, fighter2, matchHistory)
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
- Manage WebSocket connections
- Broadcast tournament updates
- Handle client subscriptions
- Ensure message delivery

**Key Methods:**
```javascript
class RealtimeService {
  broadcastMatchResult(tournamentId, matchResult)
  broadcastBracketUpdate(tournamentId, bracketData)
  broadcastRoundAdvance(tournamentId, roundData)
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
  swapPoolMembers(tournamentId, fighterA, fighterB)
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
  settings: {
    bracketSize: Integer (nullable), // 16, 32, 64, or 128; set when pairings are generated, locked when round 1 is finalized
    maxFieldSize: Integer,           // default 256, hard limit 384 (FR-10.2)
    poolStageStatus: Enum['none', 'draft', 'in_progress', 'completed'], // qualifying pools, only for fields of more than 128
    byeShortageMode: Enum['pairing', 'unfought'], // when bye fighters run out (see 7.2)
    grandFinalsReset: Boolean // true: one-loss finalist must win twice
  }, // the display mode (full, focused, compact) is a UI decision derived from bracketSize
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
  isChivalry: Boolean, // Required - indicates Chivalry status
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
  winnerTo: { matchId: UUID, slot: Enum['fighter1', 'fighter2'] } (nullable), // set when the bracket graph is generated
  winnerTo2: { matchId: UUID, slot: Enum['fighter1', 'fighter2'] } (nullable), // second advancing fighter (bye-pairing only)
  loserTo: { matchId: UUID, slot: Enum['fighter1', 'fighter2'] } (nullable), // null in loser's bracket (second loss eliminates)
  fighter1Id: UUID,
  fighter2Id: UUID,
  winnerId: UUID (nullable),
  loserId: UUID (nullable),
  status: Enum['pending', 'in_progress', 'completed'],
  isByeFight: Boolean,           // True for a bout against a bye fighter, or an unfought bye (no bye fighter, auto-completed); the tournament fighter always advances. False for bye-pairing matches
  isByePairing: Boolean,         // True when two tournament fighters paired with both advancing (round 1 only)
  byeFighterId: UUID (nullable), // ID of bye fighter (null for bye-pairing and unfought byes)
  actualWinnerId: UUID (nullable), // Who actually won a fought bye or bye-pairing bout; for reference only
  autoResolution: Enum['walkover', 'void'] (nullable), // loser's bracket match resolved without a bout (REQUIREMENTS FR-4.8)
  notes: String (nullable),
  completedAt: Timestamp (nullable),
  createdAt: Timestamp
}
```

### 4.4 Match History
Match history is not a stored model. It is a database view over completed matches in completed rounds that were actual bouts between two tournament fighters (fought byes, unfought byes, walkovers, and voids are excluded). See DATABASE_SCHEMA.md.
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
  status: Enum['draft', 'finalized', 'in_progress', 'completed'],
  finalizedAt: Timestamp (nullable),         // pairings frozen
  finalizedBy: String (nullable),            // admin label from the PIN/token session, also written to the audit log
  resultsFinalizedAt: Timestamp (nullable),  // results locked (FR-6.15)
  resultsFinalizedBy: String (nullable),
  createdAt: Timestamp
}
```

Status transitions:
```
draft ──finalize──▶ finalized ──first result recorded──▶ in_progress ──finalize results──▶ completed
  ▲                     │
  └────unfinalize───────┘   (only while no result has been recorded)
```
Finalizing round 1 also sets the tournament status to `in_progress` and locks registration, bracket size, and pairing strategy.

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
POST   /api/tournaments/:id/start
POST   /api/tournaments/:id/advance-round
POST   /api/tournaments/:id/complete
GET    /api/tournaments/:id/state
```

### 5.2 Fighter Endpoints

```
POST   /api/tournaments/:tournamentId/fighters
GET    /api/tournaments/:tournamentId/fighters
GET    /api/tournaments/:tournamentId/fighters/:id
PUT    /api/tournaments/:tournamentId/fighters/:id
DELETE /api/tournaments/:tournamentId/fighters/:id
PUT    /api/tournaments/:tournamentId/fighters/:id/seeding
```

### 5.3 Bracket Endpoints

```
GET    /api/tournaments/:tournamentId/bracket
GET    /api/tournaments/:tournamentId/bracket/winners
GET    /api/tournaments/:tournamentId/bracket/losers
POST   /api/tournaments/:tournamentId/bracket/generate
GET    /api/tournaments/:tournamentId/bracket/current-round
```

### 5.4 Match Endpoints

```
POST   /api/tournaments/:tournamentId/matches
GET    /api/tournaments/:tournamentId/matches
GET    /api/tournaments/:tournamentId/matches/:id
PUT    /api/tournaments/:tournamentId/matches/:id/result   (records or corrects a result; rejected with ROUND_NOT_FINALIZED or RESULTS_LOCKED)
GET    /api/tournaments/:tournamentId/matches/active
GET    /api/tournaments/:tournamentId/matches/history
```

### 5.5 Pairing Endpoints

```
POST   /api/tournaments/:tournamentId/pairings/generate
POST   /api/tournaments/:tournamentId/pairings/challenges
GET    /api/tournaments/:tournamentId/pairings/preview
PUT    /api/tournaments/:tournamentId/pairings/swap     ← NEW
PUT    /api/tournaments/:tournamentId/pairings/assign   ← NEW (manual pairing: unassigned list → slot)
POST   /api/tournaments/:tournamentId/rounds/:round/finalize    ← NEW (freezes pairings, starts scoring phase; rejects if any slot is empty or duplicated; body lists acknowledged warnings)
POST   /api/tournaments/:tournamentId/rounds/:round/unfinalize  ← NEW (back to Draft; rejected once any result is recorded)
POST   /api/tournaments/:tournamentId/rounds/:round/finalize-results ← NEW (locks results, applies advancement, generates the next Draft; rejected with RESULTS_INCOMPLETE if any match lacks a result)
GET    /api/tournaments/:tournamentId/rounds                    ← NEW (round statuses; spectators get finalized rounds only)
```

`GET .../pairings/preview` also returns a `byeShortage` object (`{ byesNeeded, byeFightersAvailable, byePairings, unfoughtByes }`) so the UI can show the shortage warning (REQUIREMENTS FR-3.5.1) before round 1 is finalized.

**`PUT /api/tournaments/:tournamentId/pairings/swap`**

Atomically swaps two fighter slots across any two matches in the same Draft round.

Request body:
```json
{
  "slotA": { "matchId": "uuid", "position": "fighter1" | "fighter2" },
  "slotB": { "matchId": "uuid", "position": "fighter1" | "fighter2" }
}
```

Response `200 OK`:
```json
{
  "matches": [ <updated matchA>, <updated matchB> ],
  "rematchWarnings": [ { "matchId": "uuid", "fighter1Id": "uuid", "fighter2Id": "uuid" } ]
}
```

Validation errors (400):
- `SAME_SLOT` — both slots refer to the same match position.
- `SELF_PAIRING` — swap would result in a fighter facing themselves.
- `ROUND_NOT_DRAFT` — the round is finalized or later; its pairings are frozen.
- `DIFFERENT_ROUND_OR_BRACKET` — after round 1, swaps are limited to the same round and bracket (FR-6.14).

### 5.6 Qualifying Pool Endpoints

Used only when more than 128 tournament fighters are registered (REQUIREMENTS FR-10.x).

```
POST   /api/tournaments/:tournamentId/pools/generate              (builds pools, snake seeds, schedules; rejected with FIELD_TOO_LARGE above the maximum field size)
GET    /api/tournaments/:tournamentId/pools                       (pools with members, schedules, standings; spectators only after pools are finalized)
PUT    /api/tournaments/:tournamentId/pools/swap                  (move or swap fighters between pools while pools are in Draft; same validation style as pairings/swap)
POST   /api/tournaments/:tournamentId/pools/finalize              (locks registration and membership; makes pools visible; pool results can then be recorded)
PUT    /api/tournaments/:tournamentId/pools/bouts/:id/result      (records or corrects a pool bout; rejected with POOLS_NOT_FINALIZED or POOL_RESULTS_LOCKED)
POST   /api/tournaments/:tournamentId/pools/tiebreaks             (creates the sudden-death bouts for any unresolved tie)
POST   /api/tournaments/:tournamentId/pools/finalize-results      (rejected with POOL_TIES_UNRESOLVED or POOL_RESULTS_INCOMPLETE; sets advancing and cut fighters)
PUT    /api/tournaments/:tournamentId/settings/max-field-size     (default 256, hard limit 384; locked once pools are finalized)
```

Registering a fighter beyond `maxFieldSize` is rejected with `FIELD_TOO_LARGE`; the message names the maximum.

---

## 6. Real-time Events

Event names and payloads below are transport-independent. Spectators receive them over Server-Sent Events; admin clients may send commands over REST or WebSocket. Clients that reconnect resynchronize from the latest tournament state.

### 6.1 Client → Server Events

```javascript
// Subscribe to tournament updates
socket.emit('subscribe:tournament', { tournamentId })

// Unsubscribe from tournament
socket.emit('unsubscribe:tournament', { tournamentId })

// Admin: Record match result
socket.emit('match:result', { matchId, winnerId, notes })
```

### 6.2 Server → Client Events

```javascript
// Match result recorded
socket.on('match:completed', { matchId, winnerId, loserId, timestamp })

// Bracket updated
socket.on('bracket:updated', { tournamentId, bracket })

// Round advanced
socket.on('round:advanced', { tournamentId, newRound, matches })

// Round status changed (draft → finalized → in_progress → completed; completed means results are locked).
// Spectators receive events for a round only once it is finalized (FR-6.13).
socket.on('round:status', { tournamentId, round, status })

// Tournament completed
socket.on('tournament:completed', { tournamentId, championId })

// Fighter status changed
socket.on('fighter:status', { fighterId, status, bracket })

// Qualifying pools (more than 128 fighters). Spectators receive these only after the pools are finalized.
socket.on('pool:bout-completed', { tournamentId, poolId, boutId, winnerId, loserId })
socket.on('pool:stage-status', { tournamentId, status })   // draft → in_progress → completed
```

---

## 7. Algorithms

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

### 7.2 Bye Assignment (all byes in round 1)

```javascript
// With at least bracketSize / 2 fighters, byes never exceed the number of round 1
// matches, so each round 1 match has at most one bye slot (REQUIREMENTS FR-3.6).
function assignByes(fighters, bracketSize, strategy) {
  const byesNeeded = bracketSize - fighters.length;
  if (byesNeeded < 0) throw new Error('Too many fighters for bracket size');
  if (byesNeeded > bracketSize / 2) throw new Error('Too few fighters for bracket size');

  let recipients;
  if (strategy === 'precedence') {
    recipients = [...fighters].sort(byPrecedence).slice(0, byesNeeded); // top seeds
  } else if (strategy === 'random') {
    recipients = shuffle([...fighters]).slice(0, byesNeeded);
  } else {
    recipients = []; // challenge-in / manual: unpaired fighters or admin-chosen
  }
  return { recipients, byesNeeded };
}

// A bye is always a pass. Decide how each bye is played:
//   'fought'   - a bye fighter is available; the bout is fought (no extra rest
//                for the recipient) but the recipient always advances
//   'pairing'  - no bye fighter left; two recipients fight, both advance
//   'unfought' - no bye fighter left and the admin elects a plain pass
function resolveByeModes(recipients, byeFighters, onShortage /* 'pairing' | 'unfought' */) {
  const fought = recipients.slice(0, byeFighters.length).map((fighter, i) => ({
    type: 'fought', fighter, byeFighter: byeFighters[i]
  }));
  const rest = recipients.slice(byeFighters.length);

  if (onShortage === 'unfought') {
    return [...fought, ...rest.map(fighter => ({ type: 'unfought', fighter }))];
  }

  const pairings = [];
  for (let i = 0; i + 1 < rest.length; i += 2) {
    pairings.push({ type: 'pairing', fighters: [rest[i], rest[i + 1]] });
  }
  if (rest.length % 2 === 1) {
    pairings.push({ type: 'unfought', fighter: rest[rest.length - 1] }); // odd one out
  }
  return [...fought, ...pairings];
}
```

### 7.3 Rematch Avoidance

Winner's bracket pairings are fixed by bracket position and are never rearranged. Rematch avoidance applies only to where fighters who just lost in the winner's bracket are placed in loser's bracket drop-in rounds (REQUIREMENTS FR-5.4.1). It runs when the drop-in round is generated, once all inputs are known.

```javascript
function placeDropIns(dropIns, survivorSlots, matchHistory) {
  // dropIns: fighters who just lost in the winner's bracket
  // survivorSlots: loser's bracket survivors already waiting, one per drop-in slot
  const candidates = [dropIns, [...dropIns].reverse(), ...rotations(dropIns)];
  let best = null;

  for (const order of candidates) {
    const rematches = survivorSlots.filter((slot, i) =>
      hasMatchHistory(slot.fighterId, order[i].id, matchHistory)
    ).length;
    if (!best || rematches < best.rematches) best = { order, rematches };
    if (rematches === 0) break;
  }
  return best; // rematches > 0: flag each one to the admin (FR-5.5), do not block
}

function hasMatchHistory(fighter1Id, fighter2Id, history) {
  return history.some(match =>
    (match.fighter1Id === fighter1Id && match.fighter2Id === fighter2Id) ||
    (match.fighter1Id === fighter2Id && match.fighter2Id === fighter1Id)
  );
}
```

### 7.4 Double Elimination Bracket Progression

The full bracket graph (winner's bracket, loser's bracket, grand finals) is generated up front. Every match records where its winner and loser go (`winnerTo`, `loserTo`). A match is created before its participants are known, never on demand.

Recording a result and applying its consequences are two separate steps. While a round is in progress its results are provisional and can be corrected. Nothing downstream is touched until the administrator finalizes the round's results, after which they are locked. This is because a correction after the next round exists could change every pairing below that point (REQUIREMENTS FR-6.6, FR-6.15).

```javascript
// Step 1: record (or correct) a result. Affects only this match.
function recordResult(matchId, winnerId, notes) {
  const match = getMatch(matchId);

  // Results are accepted only in the scoring phase (FR-6.11) and only until
  // the round's results are finalized (FR-6.6). The first recorded result
  // opens the round (FR-6.10). Unfought byes are resolved at step 2 and do
  // not open the round.
  const round = getRound(match.tournamentId, match.round);
  if (round.status === 'completed') throw new ApiError('RESULTS_LOCKED');
  if (round.status === 'draft') throw new ApiError('ROUND_NOT_FINALIZED');
  if (round.status === 'finalized') setRoundStatus(round, 'in_progress');

  // A bye is always a pass: the tournament fighter advances with no loss,
  // whatever the bout outcome. The actual outcome is kept for reference.
  if (match.isByeFight) {
    updateMatch(matchId, {
      winnerId: tournamentFighterOf(match), loserId: null,
      actualWinnerId: winnerId, notes, status: 'completed'
    });
    return;
  }

  // Bye-pairing: both fighters advance; the actual outcome is kept for reference
  if (match.isByePairing) {
    updateMatch(matchId, { winnerId, actualWinnerId: winnerId, loserId: null, notes, status: 'completed' });
    return;
  }

  const loserId = match.fighter1Id === winnerId ? match.fighter2Id : match.fighter1Id;
  updateMatch(matchId, { winnerId, loserId, notes, status: 'completed' });
}

// Step 2: finalize the round's results (FR-6.15). One transaction; irreversible.
function finalizeRoundResults(tournamentId, roundNumber) {
  const round = getRound(tournamentId, roundNumber);
  const matches = getRoundMatches(tournamentId, roundNumber);

  if (round.status !== 'in_progress' && round.status !== 'finalized') {
    throw new ApiError('ROUND_NOT_OPEN');
  }
  resolveUnfoughtByes(matches);                      // completes byes that have no bout
  if (matches.some(m => m.status !== 'completed')) {
    throw new ApiError('RESULTS_INCOMPLETE');
  }

  transaction(() => {
    for (const match of matches) applyProgression(match);
    setRoundStatus(round, 'completed');              // results are now locked
    if (isFinalRound(tournamentId, roundNumber)) {
      completeTournament(tournamentId);
    } else {
      generateNextRoundDraft(tournamentId);          // Draft; also resolves structural passes (below)
    }
  });
}

function applyProgression(match) {
  if (match.isByeFight) {
    fillSlot(match.winnerTo, match.winnerId);        // no loss recorded
  } else if (match.isByePairing) {
    fillSlot(match.winnerTo, match.fighter1Id);
    fillSlot(match.winnerTo2, match.fighter2Id);
  } else if (match.bracketType === 'winners') {
    fillSlot(match.winnerTo, match.winnerId);
    incrementLosses(match.loserId);
    fillSlot(match.loserTo, match.loserId);          // drops into a pre-built loser's bracket slot
  } else if (match.bracketType === 'losers') {
    fillSlot(match.winnerTo, match.winnerId);
    eliminateFighter(match.loserId);                 // second loss
  } else if (match.bracketType === 'grand_finals') {
    handleGrandFinalsResult(match);                  // creates the reset match when the one-loss
  }                                                  // fighter wins (if enabled)
}
```

### 7.5 Structural Passes in the Loser's Bracket

A bye in winner's round 1 produces no loser, so the loser's bracket slot it feeds is never filled (REQUIREMENTS FR-4.8). The bracket graph is built with every `loserTo` pointer in place; whether a slot will ever be filled is decided later, from the feeder matches.

```javascript
// Called while generating a round's Draft, after the previous round's results were applied.
function resolveStructuralPasses(tournamentId, roundNumber) {
  const matches = getRoundMatches(tournamentId, roundNumber)
    .filter(m => m.bracketType === 'losers');

  for (const match of matches) {                     // a pass resolved now is settled input for later rounds
    const feeders = getFeeders(match);               // matches whose winnerTo, winnerTo2, or loserTo point at this match
    if (feeders.some(f => f.status !== 'completed')) continue;   // an input is still unknown

    const fighters = [match.fighter1Id, match.fighter2Id].filter(Boolean);
    if (fighters.length === 2) continue;             // a real match

    if (fighters.length === 1) {
      updateMatch(match.id, {
        autoResolution: 'walkover', winnerId: fighters[0], loserId: null, status: 'completed'
      });
      fillSlot(match.winnerTo, fighters[0]);         // advances with no bout and no loss
    } else {
      updateMatch(match.id, { autoResolution: 'void', winnerId: null, loserId: null, status: 'completed' });
      // nothing is passed on; the match it feeds is settled by the same rule
    }
  }
}
```

Walkovers and voids are created already completed, so they never block finalizing a round or finalizing results. They are excluded from match history (they are not bouts) and are drawn as passes in the bracket view. Winner's bracket matches after round 1 always have two participants, so this applies to the loser's bracket only.

### 7.6 Qualifying Pools (More Than 128 Fighters)

Runs before round 1 when the tournament has more than 128 tournament fighters (REQUIREMENTS FR-10.x). It is a pure function over the fighter list, so it lives in the bracket engine module and is covered by the same property-based tests.

```javascript
const MAIN_BRACKET_SIZE = 128;
const ADVANCE_PER_POOL = 2;
const POOLS_FOR_LARGE_FIELD = 64; // 64 pools x 2 advancing = 128

// Returns { pools: [{ number, size }], skipping: Integer }
function calculatePoolLayout(fighterCount, maxFieldSize = 256) {
  if (fighterCount <= MAIN_BRACKET_SIZE) return { pools: [], skipping: fighterCount };
  if (fighterCount > maxFieldSize || maxFieldSize > 384) {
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
3. **Generate the schedule.** Use the circle method for each pool: pools of 4 and 6 give `n − 1` rounds of `n / 2` bouts, and pools of 3 and 5 add a bye slot so one fighter rests each round. Every pair meets once and a fighter is in at most one bout per pool round.
4. **Standings.** Rank by wins, then head-to-head between exactly two tied fighters. A three-way tie, or a tie across the last advancing place, creates tiebreak bouts (`bout_type = 'tiebreak'`): one sudden-death bout for two tied fighters, or a sudden-death round robin among three tied fighters, repeated until the order is decided. Finalizing pool results is rejected with `POOL_TIES_UNRESOLVED` while any tie remains.
5. **Advance.** Finalizing pool results writes `final_rank` and `advanced`, sets cut fighters to `eliminated_in_qualifying`, and returns the 128 entrants: the 2 advancers from each pool plus the fighters who skipped. Pool results never change `wins` or `losses`.
6. **Round 1 pairing.** The normal pairing strategies run on the 128 entrants with an extra rule: when a choice exists, do not pair two fighters from the same pool (the `pool-mates` check in `checkRematchNecessity`). Unavoidable or manual pool-mate pairings are warnings, never blocked.

Test invariants: the number of entrants always equals exactly 128, the largest and smallest pool differ by at most 1, and no fighter is in two pools.

---

## 8. Security Considerations

### 8.1 Authentication & Authorization
- Admin endpoints require the per-tournament admin PIN/token (or JWT)
- Spectator endpoints are read-only, no authentication required
- Rate limiting on all endpoints
- CORS configuration for allowed origins

### 8.2 Data Validation
- Input validation on all API endpoints
- Sanitization of user-provided data
- Tournament state validation before operations
- Match result validation (winner must be participant)

### 8.3 WebSocket Security
- Authentication for admin WebSocket connections
- Message validation and sanitization
- Connection rate limiting
- Automatic disconnection of idle connections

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
- Medium brackets (33-64): focused view with collapsible completed rounds
- Large brackets (65-128): compact view with minimap and viewport culling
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
│  │  - Real-time channel (SSE/WebSocket)  │  │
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
- Every recorded result is committed to SQLite (WAL mode) before it is acknowledged (NFR-3.2)
- The database file is copied to a second location after every result (for example a USB drive, or cloud storage when internet is available)
- The admin UI is protected by a per-tournament admin PIN or token; spectator pages are read-only
- The web UI is installable as a PWA so the app shell loads even if the server briefly restarts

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