# SCA Heavy Combat Tournament System
## System Architecture Document

**Version:** 2.0
**Date:** 2026-02-23
**Enhancement:** 128 Fighter Support with Dynamic Bracket Sizing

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
│  │         Database (PostgreSQL/MongoDB)                │   │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐    │   │
│  │  │ Fighters   │  │ Matches    │  │Tournament  │    │   │
│  │  │   Table    │  │   Table    │  │   Table    │    │   │
│  │  └────────────┘  └────────────┘  └────────────┘    │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Technology Stack

### 2.1 Frontend
- **Framework:** React 18+
- **State Management:** Redux Toolkit or Zustand
- **UI Components:** Material-UI or Tailwind CSS
- **Bracket Visualization:** D3.js or custom SVG rendering
- **Real-time:** Socket.io-client
- **Build Tool:** Vite or Create React App

### 2.2 Backend
- **Runtime:** Node.js 18+
- **Framework:** Express.js
- **Real-time:** Socket.io
- **API Style:** RESTful with WebSocket events
- **Validation:** Joi or Zod
- **Authentication:** JWT (for admin access)

### 2.3 Database
- **Primary Option:** PostgreSQL 14+ (relational data, ACID compliance)
- **Alternative:** MongoDB (document-based, flexible schema)
- **ORM/ODM:** Prisma (PostgreSQL) or Mongoose (MongoDB)

### 2.4 DevOps
- **Containerization:** Docker
- **Hosting:** Cloud platform (AWS, Azure, DigitalOcean)
- **CI/CD:** GitHub Actions or GitLab CI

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
│   │   ├── PairingList             (renders all generated match slots as cards)
│   │   ├── DraggableFighterSlot    (draggable fighter card within a match slot)
│   │   ├── DropTarget              (drop zone; highlights valid/invalid on hover)
│   │   ├── RematchWarningBadge     (flagged when a swap would create a rematch)
│   │   └── AdjustmentToolbar       (Undo, Reset to Generated, Confirm Pairings)
│   └── TournamentSettings
├── MatchManagement/
│   ├── ActiveMatches
│   ├── MatchResultForm
│   └── RoundController
└── TournamentControl/
    ├── StartTournament
    ├── AdvanceRound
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

The `PairingAdjustment` panel is shown in the **"Review Initial Bracket"** step, before the tournament is started. It is hidden once any match result has been recorded.

**Layout:**
- Each generated match is a row with two `DraggableFighterSlot` cards (`Fighter A | vs | Fighter B`).
- Bye matches show the tournament fighter slot as draggable; the bye-fighter slot is a static label.
- Rows are ordered by match number and scroll vertically.

**Drag-and-drop mechanics (HTML5 Drag and Drop API):**
- Dragging a slot reduces its opacity and sets `cursor: grabbing`.
- Valid `DropTarget` slots highlight in blue on `dragover`; invalid targets (same match, same fighter) show a red border and reject the `drop` event.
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
  challengePairing(fighters, challenges)
  calculateTargetBracketSize(fighterCount) // NEW: Determines 16/32/64/128
  distributeByes(fighters, targetCount)
  distributeByesAcrossRounds(fighters, byeCount, maxRounds) // NEW: Multi-round bye distribution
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

---

## 4. Data Models

### 4.1 Tournament Model
```javascript
{
  id: UUID,
  name: String,
  status: Enum['setup', 'in_progress', 'completed'],
  pairingStrategy: Enum['random', 'precedence', 'challenge'],
  currentRound: Integer,
  winnersBracketRound: Integer,
  losersBracketRound: Integer,
  settings: {
    targetSize: Integer, // 16, 32, 64, or 128 (auto-calculated)
    bracketSize: Integer, // Actual bracket size used
    allowRematches: Boolean,
    byeDistribution: String,
    visualizationMode: String // 'full', 'focused', 'compact' based on size
  },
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
  status: Enum['active', 'eliminated', 'champion', 'bye'],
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
  round: Integer,
  bracketType: Enum['winners', 'losers', 'grand_finals'],
  stage: Enum['initial', 'sweet_16', 'elite_8', 'semi_finals', 'finals'],
  fighter1Id: UUID,
  fighter2Id: UUID,
  winnerId: UUID (nullable),
  loserId: UUID (nullable),
  status: Enum['pending', 'in_progress', 'completed'],
  isByeFight: Boolean,           // True if match is against bye fighter or bye-pairing
  isByePairing: Boolean,         // True when two tournament fighters paired with both advancing
  byeFighterId: UUID (nullable), // ID of bye fighter (null for bye-pairing)
  actualOutcome: String (nullable), // Actual fight outcome for reference
  notes: String (nullable),
  completedAt: Timestamp (nullable),
  createdAt: Timestamp
}
```

### 4.4 Match History Model
```javascript
{
  id: UUID,
  tournamentId: UUID,
  fighter1Id: UUID,
  fighter2Id: UUID,
  matchId: UUID,
  round: Integer,
  bracketType: String,
  createdAt: Timestamp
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
PUT    /api/tournaments/:tournamentId/matches/:id/result
GET    /api/tournaments/:tournamentId/matches/active
GET    /api/tournaments/:tournamentId/matches/history
```

### 5.5 Pairing Endpoints

```
POST   /api/tournaments/:tournamentId/pairings/generate
POST   /api/tournaments/:tournamentId/pairings/challenges
GET    /api/tournaments/:tournamentId/pairings/preview
PUT    /api/tournaments/:tournamentId/pairings/swap     ← NEW
```

**`PUT /api/tournaments/:tournamentId/pairings/swap`**

Atomically swaps two fighter slots across any two pending (pre-start) matches.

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
- `TOURNAMENT_STARTED` — tournament is already in progress; swaps are locked.

---

## 6. WebSocket Events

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

// Tournament completed
socket.on('tournament:completed', { tournamentId, championId })

// Fighter status changed
socket.on('fighter:status', { fighterId, status, bracket })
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
    throw new Error('Maximum 128 fighters supported');
  }
  
  // Determine target bracket size (next power of 2: 16, 32, 64, or 128)
  if (fighterCount <= 16) return 16;
  if (fighterCount <= 32) return 32;
  if (fighterCount <= 64) return 64;
  return 128;
}
```

### 7.2 Enhanced Bye Distribution Algorithm

```javascript
function distributeByes(fighters, targetSize, strategy) {
  const byesNeeded = targetSize - fighters.length;
  
  if (byesNeeded < 0) {
    throw new Error('Too many fighters for target bracket size');
  }
  
  if (byesNeeded === 0) {
    return { fighters, byes: [] };
  }
  
  // For large bye counts, distribute across multiple rounds
  const maxByesPerRound = Math.floor(targetSize / 2);
  const rounds = Math.ceil(byesNeeded / maxByesPerRound);
  
  // For precedence-based: assign byes to highest seeds
  if (strategy === 'precedence') {
    const sorted = fighters.sort((a, b) => a.seeding - b.seeding);
    const byeFighters = sorted.slice(0, byesNeeded);
    const activeFighters = sorted.slice(byesNeeded);
    return {
      fighters: activeFighters,
      byes: byeFighters,
      byeRounds: distributeByesAcrossRounds(byeFighters, rounds)
    };
  }
  
  // For random: randomly select bye recipients
  const shuffled = shuffle(fighters);
  const byeFighters = shuffled.slice(0, byesNeeded);
  const activeFighters = shuffled.slice(byesNeeded);
  return {
    fighters: activeFighters,
    byes: byeFighters,
    byeRounds: distributeByesAcrossRounds(byeFighters, rounds)
  };
}

function distributeByesAcrossRounds(byeFighters, rounds) {
  const byesPerRound = Math.ceil(byeFighters.length / rounds);
  const distribution = [];
  
  for (let i = 0; i < rounds; i++) {
    const start = i * byesPerRound;
    const end = Math.min(start + byesPerRound, byeFighters.length);
    distribution.push(byeFighters.slice(start, end));
  }
  
  return distribution;
}
```

### 7.3 Rematch Prevention Algorithm

```javascript
function generatePairings(fighters, matchHistory) {
  const pairings = [];
  const available = [...fighters];
  
  while (available.length >= 2) {
    const fighter1 = available.shift();
    
    // Find opponent who hasn't faced fighter1
    let opponentIndex = available.findIndex(f => 
      !hasMatchHistory(fighter1.id, f.id, matchHistory)
    );
    
    // If no non-rematch available, take first available
    if (opponentIndex === -1) {
      opponentIndex = 0;
      console.warn(`Rematch necessary: ${fighter1.name} vs ${available[0].name}`);
    }
    
    const fighter2 = available.splice(opponentIndex, 1)[0];
    pairings.push({ fighter1, fighter2, isRematch: opponentIndex === -1 });
  }
  
  return pairings;
}

function hasMatchHistory(fighter1Id, fighter2Id, history) {
  return history.some(match => 
    (match.fighter1Id === fighter1Id && match.fighter2Id === fighter2Id) ||
    (match.fighter1Id === fighter2Id && match.fighter2Id === fighter1Id)
  );
}
```

### 7.4 Double Elimination Bracket Progression

```javascript
function advanceFighter(matchId, winnerId) {
  const match = getMatch(matchId);
  const loserId = match.fighter1Id === winnerId ? 
    match.fighter2Id : match.fighter1Id;
  
  // Update match result
  updateMatch(matchId, { winnerId, loserId, status: 'completed' });
  
  // Winner stays in or advances in current bracket
  if (match.bracketType === 'winners') {
    advanceInWinnersBracket(winnerId, match.stage);
    moveFighterToLosersBracket(loserId, match.stage);
  } else if (match.bracketType === 'losers') {
    advanceInLosersBracket(winnerId, match.stage);
    eliminateFighter(loserId);
  } else if (match.bracketType === 'grand_finals') {
    handleGrandFinalsResult(winnerId, loserId, match);
  }
  
  // Check if round is complete
  if (isRoundComplete(match.tournamentId, match.round)) {
    generateNextRound(match.tournamentId);
  }
}

function moveFighterToLosersBracket(fighterId, winnersBracketStage) {
  updateFighter(fighterId, {
    currentBracket: 'losers',
    losses: increment(1)
  });
  
  // Place in appropriate loser's bracket round based on stage
  const losersRound = calculateLosersRound(winnersBracketStage);
  createLosersBracketMatch(fighterId, losersRound);
}
```

---

## 8. Security Considerations

### 8.1 Authentication & Authorization
- Admin endpoints require JWT authentication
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

### 9.1 Database
- Indexes on frequently queried fields (tournamentId, fighterId, matchId)
- Composite indexes for large tournament queries
- Connection pooling (scale based on tournament size)
- Query optimization for bracket retrieval
- Caching of tournament state and bracket structure
- Pagination for match lists (50 matches per page)
- Database query result caching (Redis) for large brackets

### 9.2 Real-time Updates
- Efficient WebSocket message batching
- Selective broadcasting (only to subscribed clients)
- Message compression for large bracket updates (especially 64+ fighter brackets)
- Debouncing of rapid updates
- Delta updates (send only changes, not full bracket)
- Client-side caching with invalidation strategy

### 9.3 Frontend
- Lazy loading of bracket components
- Virtual scrolling for large fighter lists and match lists (100+ items)
- Memoization of expensive calculations
- Optimistic UI updates
- Progressive rendering for large brackets
- Code splitting by bracket size (load compact view only when needed)
- Image/asset lazy loading
- Service worker caching for static assets
- Bracket structure caching in IndexedDB

### 9.4 Bracket Visualization Optimization
- **Small Brackets (≤32):** Full SVG rendering with animations
- **Medium Brackets (33-64):** Hybrid approach with canvas for static elements
- **Large Brackets (65-128):** Canvas-based rendering with minimap
- Viewport culling (only render visible portions)
- Level-of-detail rendering (simplified view when zoomed out)
- Debounced zoom/pan operations

---

## 10. Deployment Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Load Balancer                         │
│                   (nginx/AWS ALB)                        │
└─────────────────────────────────────────────────────────┘
                          │
        ┌─────────────────┼─────────────────┐
        │                 │                 │
┌───────▼──────┐  ┌───────▼──────┐  ┌──────▼───────┐
│  App Server  │  │  App Server  │  │  App Server  │
│   Instance   │  │   Instance   │  │   Instance   │
│   (Docker)   │  │   (Docker)   │  │   (Docker)   │
└──────────────┘  └──────────────┘  └──────────────┘
        │                 │                 │
        └─────────────────┼─────────────────┘
                          │
                ┌─────────▼─────────┐
                │    Database       │
                │   (PostgreSQL)    │
                │  (Primary/Replica)│
                └───────────────────┘
```

### 10.1 Scaling Strategy
- Horizontal scaling of application servers (auto-scale based on tournament size)
- Database read replicas for spectator queries
- Redis for session management, caching, and real-time data
- CDN for static assets
- Load balancer with sticky sessions for WebSocket connections
- Separate worker processes for bracket generation (large tournaments)
- Queue system for match result processing (high-volume tournaments)

---

## 11. Monitoring & Logging

### 11.1 Application Monitoring
- Request/response logging
- Error tracking (Sentry or similar)
- Performance metrics (response times, throughput)
- WebSocket connection monitoring
- Bracket generation time tracking by size
- Memory usage monitoring (especially for large brackets)
- Client-side performance monitoring (Core Web Vitals)

### 11.2 Business Metrics
- Active tournaments by size (16/32/64/128)
- Concurrent users per tournament size
- Match completion rate
- Average tournament duration by bracket size
- Bracket generation performance by size
- User engagement by tournament size
- Browser performance metrics by bracket size

---

**Document End**