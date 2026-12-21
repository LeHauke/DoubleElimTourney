# SCA Heavy Combat Tournament System
## Database Schema Design

**Version:** 3.4
**Date:** 2026-12-21
**Database:** SQLite 3.45 or later (single local file, WAL mode)
**Aligned with:** [REQUIREMENTS.md](REQUIREMENTS.md) v2.5 and [ARCHITECTURE.md](ARCHITECTURE.md) v2.5

This replaces the earlier PostgreSQL design. The main changes:

- SQLite instead of PostgreSQL. No JSONB, UUID defaults, stored functions, or triggers.
- **Business rules live in the bracket engine, not in the database.** The database enforces structure (types, keys, valid combinations); the engine enforces tournament rules (who advances, when a round may be finalized).
- New `rounds` table for the round lifecycle (Draft, In Progress, Completed), with a pairing version and saved generated-pairing snapshot for Reset to Generated.
- Matches carry their bracket graph (`winner_to`, `loser_to`) and support empty slots, because the whole bracket is built up front. Draft-round assignments (drop-in destinations in particular) are provisional until the round is finalized (ARCHITECTURE 7.3, 7.4).
- Bye handling follows REQUIREMENTS FR-3: a bye is always a pass credited as a win with no loss, and every bye occurs in round 1. A bye fighter is reusable and may fight several bye bouts in the same round; registered bye fighters are still paired against bye recipients (fought byes); there is no bye-pairing between two tournament fighters - a match between two tournament fighters is always a normal match. Challenge-in can under-fill round 1; the empty positions resolve as passes or voids in later rounds.
- Passes (single-entrant advancements, credited a win like a bye) and voids (no entrant, nothing credited) can occur in either bracket when under-filled (FR-4.8).
- New `challenge_selections` and `audit_log` tables. `match_history` is now a view.
- v3.1: qualifying pools for fields of more than 128 (`qualifying_pools`, `pool_members`, `pool_bouts`, and new `tournaments` and `fighters` columns and values).
- v3.2: rounds gain `version`, `generated_slots`, and `last_change_id` for server-authoritative optimistic concurrency and Undo/Reset; `tournaments` gains `pool_stage_version`; finalize acknowledgements, Undo, and Reset are audit-logged; pool tiebreaks use a finite mini-bracket.
- v3.3: removes `grand_finals_reset` (the Grand Finals reset match is mandatory whenever the one-loss finalist wins GF1, FR-4.7); there is no tie or draw state — a completed bout or match always stores a decided winner and loser, and a double kill is re-run (FR-6.16).
- v3.4: removes bye-pairing between two tournament fighters (`is_bye_pairing`, `winner_to2_match_id`/`winner_to2_slot`) and `bye_shortage_mode`; registered bye fighters are still paired against bye recipients and are reusable, and a match between two tournament fighters is always a normal match. Renames the structural-pass value `walkover` to `pass`, which credits a win and no loss like any bye (FR-3.2, FR-3.5, FR-4.8). Rejects results for passes, voids, and unfought byes. Round status is `draft` → `in_progress` → `completed`: finalizing starts In Progress, un-finalizing before any result returns to Draft, and matches awaiting results are `in_progress` once their round is finalized.
- Tournament settings are real columns instead of a JSON blob.

---

## 1. Schema Overview

```mermaid
erDiagram
    tournaments ||--o{ fighters : has
    tournaments ||--o{ rounds : has
    tournaments ||--o{ matches : has
    tournaments ||--o{ challenge_selections : has
    tournaments ||--o{ qualifying_pools : has
    qualifying_pools ||--o{ pool_members : contains
    qualifying_pools ||--o{ pool_bouts : schedules
    fighters ||--o| pool_members : "is in one pool"
    tournaments ||--o{ audit_log : records
    rounds ||--o{ matches : "groups (by round number)"
    fighters ||--o{ matches : "fills slots"
    fighters ||--o{ challenge_selections : "selects or is selected"
    matches ||--o{ matches : "winner_to, loser_to"
```

| Table or view | Purpose |
|---|---|
| `tournaments` | One tournament, its options, and its state |
| `fighters` | Tournament fighters and bye fighters |
| `challenge_selections` | Opponent choices for challenge-in pairing |
| `qualifying_pools` | Qualifying round robin pools, used only for fields of more than 128 |
| `pool_members` | Which fighter is in which pool, their final rank, and whether they advanced |
| `pool_bouts` | Round robin and tiebreak bouts within pools (separate from `matches`) |
| `rounds` | Round status, pairing version, saved generated snapshot, Undo pointer, and finalization record |
| `matches` | Every match in the bracket, including empty future ones |
| `match_history` (view) | Completed bouts between two tournament fighters, for rematch checks |
| `audit_log` | Append-only record of administrative actions |

The application manages one tournament at a time (REQUIREMENTS C-1), but every table keeps a `tournament_id` so a file can hold more than one.

### Conventions

| Topic | Choice |
|---|---|
| Ids | `TEXT`, generated by the application (UUID v7 so they sort by creation time) |
| Timestamps | `TEXT`, ISO 8601 in UTC (`2026-12-15T20:30:00.000Z`) |
| Booleans | `INTEGER` with `CHECK (x IN (0, 1))` |
| Enumerations | `TEXT` with a `CHECK` list |
| Case | Fighter names are unique ignoring case |

### Connection settings

Run these when every connection opens:

```sql
PRAGMA foreign_keys = ON;      -- off by default in SQLite
PRAGMA journal_mode = WAL;     -- readers (spectators) never block the writer
PRAGMA synchronous = FULL;     -- a committed result survives power loss (NFR-3.2)
PRAGMA busy_timeout = 5000;
```

`synchronous = FULL` costs a few milliseconds per write, which is irrelevant at one result every few minutes, and it means an acknowledged result is on disk even if the laptop loses power.

---

## 2. Table Definitions

### 2.1 tournaments

```sql
CREATE TABLE tournaments (
    id                TEXT PRIMARY KEY,
    name              TEXT NOT NULL CHECK (length(trim(name)) > 0),
    status            TEXT NOT NULL DEFAULT 'setup'
                      CHECK (status IN ('setup', 'in_progress', 'completed')),
    pairing_strategy  TEXT NOT NULL DEFAULT 'random'
                      CHECK (pairing_strategy IN ('random', 'precedence', 'challenge', 'manual')),

    -- Options (REQUIREMENTS FR-1.5.1)
    bracket_size      INTEGER CHECK (bracket_size IN (16, 32, 64, 128)),   -- set when pairings are generated; locked when round 1 is finalized

    -- Qualifying pools for fields of more than 128 (REQUIREMENTS FR-10.x)
    max_field_size    INTEGER NOT NULL DEFAULT 256 CHECK (max_field_size BETWEEN 128 AND 384),
    pool_stage_status TEXT NOT NULL DEFAULT 'none'
                      CHECK (pool_stage_status IN ('none', 'draft', 'in_progress', 'completed')),
                      -- none = not needed or not yet generated; draft = pools can be edited;
                      -- in_progress = pools finalized, results being recorded; completed = pool results finalized
    pool_stage_version INTEGER NOT NULL DEFAULT 0 CHECK (pool_stage_version >= 0),  -- rises with every pool membership change; optimistic concurrency

    -- No bye-shortage setting: a bye fighter is reusable, and when none is registered
    -- (or the admin elects not to use one) byes are unfought passes (FR-3.5). The
    -- Grand Finals reset is mandatory and not stored as a setting (FR-4.7).

    -- Access: a per-tournament admin PIN or token (store a hash, never the PIN)
    admin_token_hash  TEXT NOT NULL,

    current_round     INTEGER NOT NULL DEFAULT 0 CHECK (current_round >= 0),
    champion_id       TEXT REFERENCES fighters(id),

    created_at        TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now')),
    started_at        TEXT,
    completed_at      TEXT,

    CONSTRAINT valid_status CHECK (
        (status = 'setup'       AND started_at IS NULL     AND completed_at IS NULL     AND champion_id IS NULL) OR
        (status = 'in_progress' AND started_at IS NOT NULL AND completed_at IS NULL     AND champion_id IS NULL AND bracket_size IS NOT NULL) OR
        (status = 'completed'   AND started_at IS NOT NULL AND completed_at IS NOT NULL AND champion_id IS NOT NULL AND bracket_size IS NOT NULL)
    )
);
```

`tournaments` and `fighters` reference each other (`champion_id`). SQLite resolves foreign keys when rows are written, so the creation order does not matter.

Per-bracket round numbers (winner's round, loser's round) are not stored; they are derived from `matches.bracket_round`.

### 2.2 fighters

```sql
CREATE TABLE fighters (
    id             TEXT PRIMARY KEY,
    tournament_id  TEXT NOT NULL REFERENCES tournaments(id) ON DELETE CASCADE,

    name           TEXT NOT NULL CHECK (length(trim(name)) > 0),
    fighter_number INTEGER NOT NULL CHECK (fighter_number > 0),
    fighter_type   TEXT NOT NULL DEFAULT 'tournament' CHECK (fighter_type IN ('tournament', 'bye')),

    ranking        INTEGER CHECK (ranking IS NULL OR ranking > 0),   -- precedence; NULL is lowest (FR-2.2.4)
    is_chivalry    INTEGER NOT NULL DEFAULT 0 CHECK (is_chivalry IN (0, 1)),   -- display only; no rule or algorithm uses it
    notes          TEXT,

    status         TEXT NOT NULL DEFAULT 'active'
                   CHECK (status IN ('active', 'eliminated', 'eliminated_in_qualifying', 'champion', 'bye')),
    current_bracket TEXT NOT NULL DEFAULT 'winners'
                   CHECK (current_bracket IN ('winners', 'losers', 'eliminated', 'none')),

    wins           INTEGER NOT NULL DEFAULT 0 CHECK (wins >= 0),
    losses         INTEGER NOT NULL DEFAULT 0 CHECK (losses BETWEEN 0 AND 2),

    created_at     TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now')),

    UNIQUE (tournament_id, fighter_number),
    UNIQUE (tournament_id, name COLLATE NOCASE),

    CONSTRAINT valid_fighter_state CHECK (
        (fighter_type = 'bye'        AND status = 'bye'        AND current_bracket = 'none' AND wins = 0 AND losses = 0) OR
        (fighter_type = 'tournament' AND status = 'active'     AND current_bracket IN ('winners', 'losers')) OR
        (fighter_type = 'tournament' AND status = 'eliminated' AND current_bracket = 'eliminated' AND losses = 2) OR
        (fighter_type = 'tournament' AND status = 'eliminated_in_qualifying' AND current_bracket = 'eliminated' AND wins = 0 AND losses = 0) OR
        (fighter_type = 'tournament' AND status = 'champion'   AND current_bracket IN ('winners', 'losers'))
    )
);

CREATE INDEX idx_fighters_tournament_type ON fighters (tournament_id, fighter_type, status);
```

`fighter_number` is assigned by the application inside the registration transaction (`MAX(fighter_number) + 1` for the tournament).

`wins` and `losses` are changed only when a round's results are finalized (FR-6.15), together with advancement and eliminations, never while results are provisional. A regular bout or Grand Finals bout credits the winner with +1 win and the loser with +1 loss. Every bye for a tournament fighter (fought or unfought) and every pass credits +1 win and no loss; bye fighters never receive wins or losses. A void credits neither. Qualifying pool bouts never change them (FR-10.8); a fighter cut in the pools has status `eliminated_in_qualifying` and zero wins and losses.

### 2.3 challenge_selections

Records the opponent choices for challenge-in pairing (FR-2.3). Used for round 1 only.

```sql
CREATE TABLE challenge_selections (
    id                    TEXT PRIMARY KEY,
    tournament_id         TEXT NOT NULL REFERENCES tournaments(id) ON DELETE CASCADE,
    selecting_fighter_id  TEXT NOT NULL REFERENCES fighters(id) ON DELETE CASCADE,
    selected_fighter_id   TEXT NOT NULL REFERENCES fighters(id) ON DELETE CASCADE,
    selection_order       INTEGER NOT NULL CHECK (selection_order > 0),
    entered_by_admin      INTEGER NOT NULL DEFAULT 0 CHECK (entered_by_admin IN (0, 1)),   -- FR-2.3.5
    created_at            TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now')),

    CHECK (selecting_fighter_id <> selected_fighter_id),
    UNIQUE (tournament_id, selecting_fighter_id),    -- each fighter chooses once
    UNIQUE (tournament_id, selected_fighter_id),     -- and is chosen at most once (FR-2.3.3)
    UNIQUE (tournament_id, selection_order)
);
```

Whose turn it is, and that a selected fighter cannot also choose, are engine rules (FR-2.3.1 to FR-2.3.3).

### 2.4 rounds

One row per round, created when the round is generated as a Draft (REQUIREMENTS FR-6.7 to FR-6.15). Finalizing moves it to `in_progress` (pairings frozen and public); finalizing results moves it to `completed`. Un-finalizing before any result returns it to `draft` and its unfinished matches to `pending`.

```sql
CREATE TABLE rounds (
    tournament_id          TEXT NOT NULL REFERENCES tournaments(id) ON DELETE CASCADE,
    round                  INTEGER NOT NULL CHECK (round >= 1),
    status                 TEXT NOT NULL DEFAULT 'draft'
                           CHECK (status IN ('draft', 'in_progress', 'completed')),
    version                INTEGER NOT NULL DEFAULT 1 CHECK (version >= 1),   -- pairing revision for optimistic concurrency (FR-2.4.13)
    generated_slots        TEXT CHECK (generated_slots IS NULL OR json_valid(generated_slots)),  -- snapshot for Reset to Generated
    last_change_id         TEXT,             -- latest undoable swap/assignment id; cleared by undo or reset

    finalized_at           TEXT,    -- pairings frozen
    finalized_by           TEXT,    -- admin label from the PIN or token session
    results_finalized_at   TEXT,    -- results locked
    results_finalized_by   TEXT,
    created_at             TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now')),

    PRIMARY KEY (tournament_id, round),

    CONSTRAINT valid_finalized CHECK (
        status = 'draft' OR (finalized_at IS NOT NULL AND finalized_by IS NOT NULL)
    ),
    CONSTRAINT valid_completed CHECK (
        status <> 'completed' OR (results_finalized_at IS NOT NULL AND results_finalized_by IS NOT NULL)
    )
);
```

Status transitions are enforced by the engine:

```
draft ──finalize──▶ in_progress ──finalize results──▶ completed
  ▲                       │
  └───── unfinalize ──────┘   (only while no result is recorded; clears finalized_at and finalized_by, returns unfinished matches to pending)
```

Rows exist only for rounds that have been generated. Future rounds appear in `matches` (as empty slots) but have no `rounds` row yet, which is how spectators are kept from seeing them (Section 5.3).

Un-finalizing round 1 before any result is recorded clears `finalized_at`, `finalized_by`, sets `rounds.status = 'draft'`, and returns the tournament to setup (`status = 'setup'`, `started_at = NULL`), unlocking registration, bracket size, and pairing strategy (FR-6.10). Any registration or setting change then regenerates round 1 and the bracket graph (Section 4).

`version` starts at 1 and rises with every swap, assignment, undo, or reset in the Draft round; a mutation carrying a stale `expectedVersion` is rejected and changes nothing. `generated_slots` stores the slot snapshot saved when the round was generated (`NULL` for a manual round built from an empty bracket), which Reset to Generated restores. `last_change_id` records the latest undoable swap or assignment and is cleared by undo or reset.

### 2.5 matches

The whole bracket graph is inserted when pairings are generated, in one transaction. Later rounds start with empty slots (`fighter1_id` and `fighter2_id` are NULL) that are filled as results are finalized.

```sql
CREATE TABLE matches (
    id             TEXT PRIMARY KEY,
    tournament_id  TEXT NOT NULL REFERENCES tournaments(id) ON DELETE CASCADE,

    -- Identification
    match_number   INTEGER NOT NULL CHECK (match_number > 0),
    round          INTEGER NOT NULL CHECK (round >= 1),     -- round played together across both brackets
    bracket_type   TEXT NOT NULL CHECK (bracket_type IN ('winners', 'losers', 'grand_finals')),
    bracket_round  INTEGER NOT NULL CHECK (bracket_round >= 1),   -- round within its own bracket (FR-4.6); grand finals: 1, or 2 for the reset
    position       INTEGER NOT NULL CHECK (position >= 1),        -- position within that bracket round
    stage          TEXT,                                          -- display label only: 'Sweet 16', 'Elite 8', 'Round of 64', ...

    -- Where the fighters go. Structural pointers are written when the graph is generated;
    -- for a loser's drop-in round the destination is chosen when the round is generated
    -- (minimizing rematches, ARCHITECTURE 7.3) and becomes final when that round is finalized.
    winner_to_match_id   TEXT REFERENCES matches(id) DEFERRABLE INITIALLY DEFERRED,
    winner_to_slot       TEXT CHECK (winner_to_slot IN ('fighter1', 'fighter2')),
    loser_to_match_id    TEXT REFERENCES matches(id) DEFERRABLE INITIALLY DEFERRED,   -- winner's bracket only; second loss eliminates
    loser_to_slot        TEXT CHECK (loser_to_slot IN ('fighter1', 'fighter2')),

    -- Participants (NULL until known)
    fighter1_id    TEXT REFERENCES fighters(id),
    fighter2_id    TEXT REFERENCES fighters(id),

    -- Result (provisional until the round's results are finalized)
    -- status: pending while the round is Draft (including after un-finalize); in_progress once the round is
    -- finalized and the match awaits a result; completed when a result is recorded
    -- (or a pass/void is generated, or an unfought bye is completed at Finalize Results).
    winner_id      TEXT REFERENCES fighters(id),
    loser_id       TEXT REFERENCES fighters(id),
    status         TEXT NOT NULL DEFAULT 'pending'
                   CHECK (status IN ('pending', 'in_progress', 'completed')),

    -- Byes (REQUIREMENTS FR-3)
    is_bye_fight     INTEGER NOT NULL DEFAULT 0 CHECK (is_bye_fight IN (0, 1)),      -- fought bye (bye_fighter_id set) or unfought bye (NULL)
    bye_fighter_id   TEXT REFERENCES fighters(id),   -- the matched bye fighter; null for an unfought bye
    actual_winner_id TEXT REFERENCES fighters(id),   -- who really won a fought bye bout; reference only

    -- Passes and voids (FR-4.8): one participant = pass (credits a win like a bye),
    -- none = void (credits nothing). Used in the loser's bracket after a bye, and in
    -- the winners' bracket when challenge-in leaves round 1 under-filled.
    auto_resolution  TEXT CHECK (auto_resolution IN ('pass', 'void')),

    notes          TEXT,
    created_at     TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now')),
    completed_at   TEXT,

    UNIQUE (tournament_id, match_number),
    UNIQUE (tournament_id, bracket_type, bracket_round, position),

    -- Slots and pointers
    CONSTRAINT distinct_fighters CHECK (
        fighter1_id IS NULL OR fighter2_id IS NULL OR fighter1_id <> fighter2_id
    ),
    CONSTRAINT pointers_paired CHECK (
        (winner_to_match_id IS NULL) = (winner_to_slot IS NULL) AND
        (loser_to_match_id  IS NULL) = (loser_to_slot  IS NULL)
    ),
    CONSTRAINT loser_pointer_only_in_winners CHECK (
        bracket_type = 'winners' OR loser_to_match_id IS NULL
    ),

    -- Byes: flags are consistent; fought and unfought byes occur only in round 1
    CONSTRAINT valid_bye CHECK (
        (is_bye_fight = 0 AND bye_fighter_id IS NULL AND actual_winner_id IS NULL) OR
        (is_bye_fight = 1 AND bye_fighter_id IS NOT NULL
             AND fighter1_id IS NOT NULL AND fighter2_id IS NOT NULL
             AND bye_fighter_id IN (fighter1_id, fighter2_id)) OR                        -- fought bye
        (is_bye_fight = 1 AND bye_fighter_id IS NULL AND actual_winner_id IS NULL
             AND (fighter1_id IS NULL) <> (fighter2_id IS NULL))                         -- unfought bye: one tournament fighter, one empty slot
    ),
    CONSTRAINT byes_only_in_round_1 CHECK (
        is_bye_fight = 0 OR (round = 1 AND bracket_type = 'winners')
    ),

    -- Results
    CONSTRAINT valid_participants_in_result CHECK (
        (winner_id IS NULL OR COALESCE(winner_id IN (fighter1_id, fighter2_id), 0)) AND
        (loser_id  IS NULL OR COALESCE(loser_id  IN (fighter1_id, fighter2_id), 0)) AND
        (actual_winner_id IS NULL OR COALESCE(actual_winner_id IN (fighter1_id, fighter2_id), 0)) AND
        (winner_id IS NULL OR loser_id IS NULL OR winner_id <> loser_id)
    ),
    CONSTRAINT valid_result_state CHECK (
        (status <> 'completed' AND winner_id IS NULL AND loser_id IS NULL AND completed_at IS NULL
                               AND actual_winner_id IS NULL AND auto_resolution IS NULL) OR
        (status = 'completed'  AND completed_at IS NOT NULL AND winner_id IS NOT NULL
                               AND auto_resolution IS NULL AND (
            (is_bye_fight = 0 AND loser_id IS NOT NULL) OR                         -- regular match: winner and loser
            (is_bye_fight = 1 AND loser_id IS NULL)                                -- bye (fought or unfought): win, no loser
        )) OR
        (status = 'completed'  AND completed_at IS NOT NULL AND loser_id IS NULL
                               AND is_bye_fight = 0 AND auto_resolution IS NOT NULL AND (
            (auto_resolution = 'pass' AND winner_id IS NOT NULL) OR
            (auto_resolution = 'void' AND winner_id IS NULL)
        ))
    )
);

CREATE INDEX idx_matches_round    ON matches (tournament_id, round, status);
CREATE INDEX idx_matches_bracket  ON matches (tournament_id, bracket_type, bracket_round);
CREATE INDEX idx_matches_fighter1 ON matches (fighter1_id);
CREATE INDEX idx_matches_fighter2 ON matches (fighter2_id);
CREATE INDEX idx_matches_winner_to  ON matches (winner_to_match_id);
CREATE INDEX idx_matches_loser_to   ON matches (loser_to_match_id);
```

How the byes and passes are stored:

| Kind | `is_bye_fight` | `bye_fighter_id` | `auto_resolution` | `loser_id` | Notes |
|---|---|---|---|---|---|
| Regular match | 0 | NULL | NULL | set | Winner advances, loser drops or is eliminated |
| Fought bye | 1 | the bye fighter | NULL | NULL | Both slots filled; the tournament fighter is always `winner_id`; `actual_winner_id` records who really won |
| Unfought bye | 1 | NULL | NULL | NULL | One tournament fighter, one empty slot; auto-completed at Finalize Results; `winner_id` is the tournament fighter |
| Pass | 0 | NULL | `'pass'` | NULL | One participant; created completed when the round is generated; credits a win and no loss |
| Void | 0 | NULL | `'void'` | NULL | No participants, no winner, credits nothing; created completed |

A match between two tournament fighters is never a bye: it is a regular match with `is_bye_fight = 0`. Bye fighters are reusable; nothing limits the number of bye bouts a single bye fighter may appear in.

A completed regular match always stores both `winner_id` and `loser_id` (the `CHECK` constraints enforce it). There is no tie or draw state: a double kill is not recorded as a result and the bout is re-run until a winner and loser are declared (FR-6.16). For a fought bye, `actual_winner_id` is the decided real-bout winner; a double kill there is re-run before it is recorded. `notes` may record that a re-run occurred.

Round-1 byes fill the single empty slot of their match and are always `is_bye_fight = 1`; they are never rewritten as passes or voids. Placing a second tournament fighter into a bye slot converts the match to a regular match (`is_bye_fight = 0`, `bye_fighter_id = NULL`, both slots filled). Challenge-in can leave round-1 positions with no match row; the matches those empty positions feed resolve as passes or voids. The Grand Finals reset match is the other graph exception: it is inserted on demand after GF1 whenever the one-loss finalist wins (Section 4, step 7), not generated with the original graph; it is mandatory.

Not enforced in the database, because they depend on the state of the whole tournament: every fighter appears in at most one match per round, the correct number of byes (one per bye recipient, never two in one match), and that a pass or void occurs only where the bracket is under-filled (challenge-in in the winners' bracket, or a bye or earlier pass in the loser's bracket). These belong to the engine (Section 3).

### 2.6 match_history (view)

Used for rematch checks (FR-5.1, FR-5.4.1, FR-5.5). It lists only real bouts between two tournament fighters in rounds whose results are final. Fought and unfought byes, passes, and voids are excluded.

```sql
CREATE VIEW match_history AS
SELECT m.tournament_id,
       m.id AS match_id,
       min(m.fighter1_id, m.fighter2_id) AS fighter_a_id,   -- normalized so each pair has one form
       max(m.fighter1_id, m.fighter2_id) AS fighter_b_id,
       m.round,
       m.bracket_type
FROM matches m
JOIN rounds r ON r.tournament_id = m.tournament_id AND r.round = m.round
WHERE r.status = 'completed'
  AND m.status = 'completed'
  AND m.is_bye_fight = 0
  AND m.auto_resolution IS NULL
  AND m.fighter1_id IS NOT NULL
  AND m.fighter2_id IS NOT NULL;
```

There is no table to keep in sync and no trigger.

### 2.7 audit_log

Append-only record of every administrative action (NFR-4.3). The application only inserts into it.

```sql
CREATE TABLE audit_log (
    id             INTEGER PRIMARY KEY AUTOINCREMENT,
    tournament_id  TEXT REFERENCES tournaments(id) ON DELETE SET NULL,
    occurred_at    TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now')),
    actor          TEXT NOT NULL,          -- admin label from the session
    action         TEXT NOT NULL,          -- 'fighter.add', 'pairing.swap', 'round.finalize', 'round.finalize_results', ...
    entity_type    TEXT,                   -- 'fighter', 'match', 'round', ...
    entity_id      TEXT,
    details        TEXT CHECK (details IS NULL OR json_valid(details))
);

CREATE INDEX idx_audit_tournament_time ON audit_log (tournament_id, occurred_at);
```

Actions that must be logged include fighter changes, pairing swaps and assignments, Undo and Reset to Generated, round finalize (with each acknowledged finding, who, and when) and un-finalize, each recorded result and correction, and finalize results (with who and when, FR-6.9 and FR-6.15). Pool changes are logged too: pool membership moves, finalize pools, each pool result, tiebreak bout creation/results, and finalize pool results. Undo is server-authoritative: the browser holds no undo stack; it submits the last change id and expected version, and the server rejects stale or superseded requests. The audit log keeps the permanent record.

### 2.8 qualifying_pools, pool_members, pool_bouts

Used only when more than 128 tournament fighters are registered (REQUIREMENTS Section 2.3.1). These tables are separate from `matches`, so pool bouts are never part of the bracket graph, never count toward the two-loss rule, and never appear in `match_history`.

```sql
CREATE TABLE qualifying_pools (
    id             TEXT PRIMARY KEY,
    tournament_id  TEXT NOT NULL REFERENCES tournaments(id) ON DELETE CASCADE,
    pool_number    INTEGER NOT NULL CHECK (pool_number > 0),       -- 1 to 64 (1 to N-128 when N is 129 to 192)
    UNIQUE (tournament_id, pool_number)
);

CREATE TABLE pool_members (
    fighter_id     TEXT PRIMARY KEY REFERENCES fighters(id) ON DELETE CASCADE,   -- one pool per fighter
    pool_id        TEXT NOT NULL REFERENCES qualifying_pools(id) ON DELETE CASCADE,
    tournament_id  TEXT NOT NULL REFERENCES tournaments(id) ON DELETE CASCADE,
    pool_seed      INTEGER NOT NULL CHECK (pool_seed > 0),         -- position from snake seeding
    final_rank     INTEGER CHECK (final_rank IS NULL OR final_rank > 0),   -- set when pool results are finalized
    advanced       INTEGER CHECK (advanced IS NULL OR advanced IN (0, 1)), -- NULL until pool results are finalized; 1 = top 2
    UNIQUE (pool_id, pool_seed)
);

CREATE TABLE pool_bouts (
    id             TEXT PRIMARY KEY,
    tournament_id  TEXT NOT NULL REFERENCES tournaments(id) ON DELETE CASCADE,
    pool_id        TEXT NOT NULL REFERENCES qualifying_pools(id) ON DELETE CASCADE,
    bout_type      TEXT NOT NULL DEFAULT 'round_robin' CHECK (bout_type IN ('round_robin', 'tiebreak')),
    pool_round     INTEGER NOT NULL CHECK (pool_round > 0),        -- a fighter is in at most one bout per pool_round
    fighter1_id    TEXT NOT NULL REFERENCES fighters(id),
    fighter2_id    TEXT NOT NULL REFERENCES fighters(id),
    status         TEXT NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'completed')),
    winner_id      TEXT REFERENCES fighters(id),
    loser_id       TEXT REFERENCES fighters(id),
    completed_at   TEXT,

    CONSTRAINT different_fighters CHECK (fighter1_id <> fighter2_id),
    CONSTRAINT valid_pool_result CHECK (
        (status = 'pending'   AND winner_id IS NULL AND loser_id IS NULL AND completed_at IS NULL) OR
        (status = 'completed' AND winner_id IS NOT NULL AND loser_id IS NOT NULL AND winner_id <> loser_id
                              AND winner_id IN (fighter1_id, fighter2_id) AND loser_id IN (fighter1_id, fighter2_id)
                              AND completed_at IS NOT NULL)
    )
);

CREATE INDEX idx_pool_members_pool ON pool_members (pool_id);
CREATE INDEX idx_pool_bouts_pool   ON pool_bouts (pool_id, pool_round);
```

A round robin pair appears once per pool; this is checked by the engine when it generates the schedule (a pool of 3 has 3 bouts, 4 has 6, 5 has 10, 6 has 15). Tiebreak bouts (`bout_type = 'tiebreak'`) are added by the engine as a finite single-elimination sudden-death mini-bracket when a tie among three or more fighters occurs, or when a two-way tie spanning an advancing place is not resolved by head-to-head (FR-10.7); the pair may repeat there, and tiebreak bouts continue `pool_round` numbering after the group schedule. Ties not affecting advancement need no tiebreak bouts. That is why uniqueness of a pair is not a database constraint. A completed pool bout always stores a decided winner and loser (the `CHECK` constraint enforces it); there is no tie or draw state, and a double kill is re-run until a winner and loser are declared (FR-6.16).

---

## 3. Application Rules and Where They Are Enforced

| Rule | Enforced by |
|---|---|
| Names unique within a tournament; at most 2 losses; valid status and bracket combinations | Database (`UNIQUE`, `CHECK`) |
| Bye flags consistent; fought and unfought byes only in winner's round 1; unfought bye has exactly one tournament fighter; a played bye has a bye fighter in one slot; no bye-pairing between two tournament fighters | Database (`CHECK`) |
| Winner and loser must be participants and different; completed matches have the right result fields; no tie or draw result exists (FR-6.16) | Database (`CHECK`) |
| A double kill (tie) is never recorded; the bout is re-run until a winner and loser are declared (FR-6.16) | Engine + API (`INVALID_WINNER` for any non-participant or tie input) |
| Each fighter chooses once and is chosen at most once (challenge-in) | Database (`UNIQUE`) |
| Registration locked, bracket size locked, pairing method locked once round 1 is finalized (FR-6.12); un-finalizing round 1 before any result returns the tournament to setup and unlocks them (FR-6.10) | Engine |
| Pool layout (pool count and sizes by field size), snake seeding, and maximum field size (FR-10.2 to FR-10.4) | Engine |
| Every pair in a pool fights once; no pool result before pools are finalized; no finalizing results with an unresolved tie; any tie among 3+ or any unresolved two-way tie is resolved by a finite single-elimination mini-bracket (FR-10.6, FR-10.7, FR-10.9) | Engine |
| Pool results never touch `fighters.wins` or `fighters.losses` (FR-10.8) | Engine |
| A pooled fighter belongs to exactly one pool; pool bout participants and winners are valid | Database (`UNIQUE`, `CHECK`) |
| Every fighter normally in exactly one slot, no unexpected empty slot except a pass or an unfought bye, no duplicates; any empty-slot or duplicate-fighter finding is shown and must be acknowledged before finalize as an explicit override, and the acknowledgement is audit-logged (FR-6.9, FR-2.5.3, FR-3.3, FR-4.8) | Engine, at finalize |
| Pairing, Undo/Reset, and pool membership mutations are version-checked and server-authoritative; stale requests return `STALE_STATE` and change nothing (FR-2.4.8, FR-2.4.9, FR-2.4.13) | Engine + API layer |
| Results accepted only in In Progress rounds; locked once Completed; no result accepted for a pass, void, or unfought bye (FR-6.6, FR-6.11, FR-6.16) | Engine |
| Advancement, drops, eliminations, and win and loss counts (including bye and pass wins, and no stats for bye fighters or voids; a void credits nothing) applied only at Finalize Results, in one transaction (FR-6.15, ARCHITECTURE 7.4) | Engine |
| Bye count and placement: one bye per recipient, never two in one match, all in round 1; no match between two tournament fighters is a bye (FR-3.4, FR-3.5, FR-3.6) | Engine |
| A round-1 bye is never rewritten as a later-round pass or void (FR-3.3, FR-4.8) | Engine (ARCHITECTURE 7.5) |
| Pass and void resolution in either bracket when under-filled; a pass credits a win, a void credits nothing (FR-4.8) | Engine (ARCHITECTURE 7.5) |
| Rematch avoidance and warnings (FR-5.x) | Engine, using `match_history` |
| Draft rounds hidden from spectators (FR-6.13) | API layer, using the masking query in Section 5.3 |

---

## 4. Lifecycle of the Data

1. **Setup.** Fighters are inserted. The tournament row is `setup`; `bracket_size` is NULL.
   **Qualifying pools (more than 128 tournament fighters only).** The engine sets `pool_stage_status = 'draft'` and, in one transaction, inserts `qualifying_pools`, `pool_members` (snake seeded), and every round robin row in `pool_bouts`. Finalizing the pools sets `'in_progress'`, which locks registration. Pool results and tiebreak bouts are recorded in `pool_bouts`. Finalizing the pool results sets `'completed'`, writes `pool_members.advanced`, `final_rank`, and sets `fighters.status = 'eliminated_in_qualifying'` for the fighters who were cut. Steps 2 onward then run with the 128 advancing and skipping fighters only.
2. **Generate pairings.** In one transaction: set `bracket_size`, insert the full bracket graph into `matches` (all rounds, with empty slots and structural pointers), insert round 1 into `rounds` as `draft` with `version = 1`, save the generated slot snapshot in `generated_slots` (`NULL` for a manual round built from an empty bracket), fill the round 1 slots, and mark byes (`is_bye_fight`; a fought bye gets `bye_fighter_id`, an unfought bye leaves its slot empty). For challenge-in, fill only the positions that have pairings; the remaining round-1 positions have no match row and resolve as passes or voids in later rounds (Section 2.5, ARCHITECTURE 7.5). Because the graph references itself, the pointer foreign keys are deferred until commit.
3. **Adjust.** Drag-and-drop swaps and assignments update `fighter1_id` and `fighter2_id` of one or two matches in one transaction, increment `rounds.version`, set `rounds.last_change_id`, and check the expected version; a stale version returns `409 STALE_STATE` and changes nothing. Placing a second tournament fighter into a bye slot converts the match to a regular match (clear `is_bye_fight` and `bye_fighter_id`). Undo reverses only the latest swap/assignment if it has not been superseded; Reset to Generated restores `generated_slots` and clears undo history. Each mutation is written to `audit_log`.
4. **Finalize round.** The system collects empty-slot, duplicate-fighter, rematch, and bye findings. The administrator must acknowledge each finding; acknowledgements (including explicit overrides of empty-slot or duplicate-fighter findings) are written to `audit_log`. The `rounds` row then becomes `in_progress`, its unfinished matches become `in_progress`, and pairing mutations are rejected; the round's pairings (including any provisional drop-in pointers) are now committed and public. For round 1, the tournament becomes `in_progress`. Un-finalizing a round before any result is recorded returns it to `draft` (clearing `finalized_at` and `finalized_by`; its unfinished matches return to `pending`); un-finalizing round 1 also returns the tournament to `setup` and unlocks registration, bracket size, and pairing strategy (FR-6.10).
5. **Record results.** Each result updates one match (`winner_id`, `loser_id`, `status = 'completed'`). The round stays `in_progress`; the first result blocks un-finalizing. Nothing downstream changes; wins, losses, and later slots are untouched. Passes, voids, and unfought byes accept no result.
6. **Finalize results.** In one transaction: complete unfought byes (winner = the lone tournament fighter, no loser), apply progression (fill `winner_to` and `loser_to` slots; update `wins`, `losses`, `status`, `current_bracket` using the ARCHITECTURE 7.4 outcome table, crediting a win for every bye and every pass and nothing for a void), set the round to `completed`, then generate the next round: insert its `rounds` row as `draft` with `version = 1` and `generated_slots`, place drop-ins (choosing provisional `loser_to` destinations and slots), and resolve passes and voids.
7. **Grand Finals and completion.** The Grand Finals continues until one finalist has 2 losses. If the one-loss finalist wins GF1, the reset match (`bracket_type = 'grand_finals'`, `bracket_round = 2`, same two fighters) is always inserted on demand as the next Draft round; the reset is mandatory. After the last result is finalized (the loser now has a second loss), set the winner's `status = 'champion'`, then set `champion_id` and `completed_at`.

---

## 5. Common Queries

### 5.1 Matches in a round, with fighter names (administrator)

```sql
SELECT m.*,
       f1.name AS fighter1_name, f1.is_chivalry AS fighter1_chivalry,
       f2.name AS fighter2_name, f2.is_chivalry AS fighter2_chivalry
FROM matches m
LEFT JOIN fighters f1 ON f1.id = m.fighter1_id
LEFT JOIN fighters f2 ON f2.id = m.fighter2_id
WHERE m.tournament_id = :tournament_id AND m.round = :round
ORDER BY m.match_number;
```

### 5.2 Whole bracket for one side

```sql
SELECT m.*, f1.name AS fighter1_name, f2.name AS fighter2_name, w.name AS winner_name
FROM matches m
LEFT JOIN fighters f1 ON f1.id = m.fighter1_id
LEFT JOIN fighters f2 ON f2.id = m.fighter2_id
LEFT JOIN fighters w  ON w.id  = m.winner_id
WHERE m.tournament_id = :tournament_id AND m.bracket_type = :bracket_type   -- 'winners' or 'losers'
ORDER BY m.bracket_round, m.position;
```

A full bracket is at most about 255 rows, so no paging is needed on the server. The UI virtualizes long lists (NFR-1.7).

### 5.3 Spectator view (Draft rounds and future rounds are hidden)

Fighter names appear only for rounds that are In Progress or Completed. Future rounds have no `rounds` row, so their slots are masked too.

```sql
WITH visible_round AS (
    SELECT tournament_id, round FROM rounds
    WHERE status IN ('in_progress', 'completed')
)
SELECT m.id, m.match_number, m.round, m.bracket_type, m.bracket_round, m.position, m.stage,
       m.status, m.is_bye_fight, m.auto_resolution,
       CASE WHEN vr.round IS NOT NULL THEN m.fighter1_id END AS fighter1_id,
       CASE WHEN vr.round IS NOT NULL THEN f1.name END       AS fighter1_name,
       CASE WHEN vr.round IS NOT NULL THEN m.fighter2_id END AS fighter2_id,
       CASE WHEN vr.round IS NOT NULL THEN f2.name END       AS fighter2_name,
       CASE WHEN vr.round IS NOT NULL THEN m.winner_id END   AS winner_id,
       COALESCE(r.status, 'not_generated') AS round_status
FROM matches m
LEFT JOIN rounds r         ON r.tournament_id  = m.tournament_id AND r.round  = m.round
LEFT JOIN visible_round vr ON vr.tournament_id = m.tournament_id AND vr.round = m.round
LEFT JOIN fighters f1      ON f1.id = m.fighter1_id
LEFT JOIN fighters f2      ON f2.id = m.fighter2_id
WHERE m.tournament_id = :tournament_id
ORDER BY m.bracket_type, m.bracket_round, m.position;
```

The API layer may instead run query 5.2 and blank the fighter fields for rounds that are not visible. Whichever is used, spectator endpoints must never return fighter ids for Draft or ungenerated rounds.

### 5.4 Has this pair already fought? (rematch check)

```sql
SELECT EXISTS (
    SELECT 1 FROM match_history
    WHERE tournament_id = :tournament_id
      AND fighter_a_id = min(:fighter1_id, :fighter2_id)
      AND fighter_b_id = max(:fighter1_id, :fighter2_id)
) AS has_fought;
```

### 5.5 Rematch warnings for a Draft round

```sql
SELECT m.id AS match_id, m.fighter1_id, m.fighter2_id
FROM matches m
JOIN match_history h
  ON h.tournament_id = m.tournament_id
 AND h.fighter_a_id = min(m.fighter1_id, m.fighter2_id)
 AND h.fighter_b_id = max(m.fighter1_id, m.fighter2_id)
WHERE m.tournament_id = :tournament_id
  AND m.round = :round
  AND m.is_bye_fight = 0
  AND m.auto_resolution IS NULL;
```

### 5.6 Can the results of a round be finalized?

```sql
SELECT COUNT(*) AS missing_results
FROM matches
WHERE tournament_id = :tournament_id AND round = :round AND status <> 'completed';
-- Finalize Results is allowed only for an In Progress round with missing_results = 0 (after unfought byes are completed; passes and voids are already completed)
```

### 5.7 Can the pairings of a round be finalized? (slot check)

```sql
-- Finalize Round is allowed only for a Draft round. Empty slots in the round (a slot left empty by a pass or void is excluded; an unfought bye has one empty slot by design)
SELECT m.id,
       (m.fighter1_id IS NULL) + (m.fighter2_id IS NULL) AS empty_slots
FROM matches m
WHERE m.tournament_id = :tournament_id AND m.round = :round
  AND m.auto_resolution IS NULL
  AND (m.fighter1_id IS NULL OR m.fighter2_id IS NULL)
  AND NOT (m.is_bye_fight = 1 AND m.bye_fighter_id IS NULL);   -- an unfought bye has one empty slot by design

-- Fighters placed more than once in the round
SELECT fighter_id, COUNT(*) AS placements FROM (
    SELECT fighter1_id AS fighter_id FROM matches WHERE tournament_id = :tournament_id AND round = :round AND fighter1_id IS NOT NULL
    UNION ALL
    SELECT fighter2_id FROM matches WHERE tournament_id = :tournament_id AND round = :round AND fighter2_id IS NOT NULL
) GROUP BY fighter_id HAVING COUNT(*) > 1;
```

The engine runs these checks when the administrator attempts to finalize. Any rows returned are shown as findings, and each must be acknowledged before finalization can proceed; acknowledging an empty-slot or duplicate-fighter finding is an explicit override recorded in `audit_log` (FR-6.9, FR-2.5.3).

### 5.8 Feeders of a match (for pass and void resolution)

```sql
SELECT id, status, winner_id, loser_id
FROM matches
WHERE tournament_id = :tournament_id
  AND :match_id IN (winner_to_match_id, loser_to_match_id);
```

### 5.9 Fighters still in the tournament

```sql
SELECT id, name, fighter_number, ranking, current_bracket, wins, losses
FROM fighters
WHERE tournament_id = :tournament_id AND fighter_type = 'tournament' AND status = 'active'
ORDER BY current_bracket, ranking IS NULL, ranking, name;
```

### 5.10 Tournament progress

```sql
SELECT
    (SELECT COUNT(*) FROM fighters WHERE tournament_id = :t AND fighter_type = 'tournament') AS tournament_fighters,
    (SELECT COUNT(*) FROM fighters WHERE tournament_id = :t AND fighter_type = 'bye')        AS bye_fighters,
    (SELECT COUNT(*) FROM fighters WHERE tournament_id = :t AND status = 'active')           AS active_fighters,
    (SELECT COUNT(*) FROM fighters WHERE tournament_id = :t AND status = 'eliminated')       AS eliminated_fighters,
    (SELECT MAX(bracket_round) FROM matches m JOIN rounds r ON r.tournament_id = m.tournament_id AND r.round = m.round
        WHERE m.tournament_id = :t AND m.bracket_type = 'winners' AND r.status <> 'draft')   AS winners_round,
    (SELECT MAX(bracket_round) FROM matches m JOIN rounds r ON r.tournament_id = m.tournament_id AND r.round = m.round
        WHERE m.tournament_id = :t AND m.bracket_type = 'losers' AND r.status <> 'draft')    AS losers_round,
    (SELECT COUNT(*) FROM matches WHERE tournament_id = :t AND status = 'completed' AND auto_resolution IS NULL) AS matches_recorded;
```

### 5.11 Pool-mates meeting in round 1 (FR-10.10)

Flags first-round pairings between two fighters who were in the same qualifying pool. These are warnings, never blocked.

```sql
SELECT m.id AS match_id, m.fighter1_id, m.fighter2_id, pm1.pool_id
FROM matches m
JOIN pool_members pm1 ON pm1.fighter_id = m.fighter1_id
JOIN pool_members pm2 ON pm2.fighter_id = m.fighter2_id AND pm2.pool_id = pm1.pool_id
WHERE m.tournament_id = :t AND m.round = 1;
```

### 5.12 Pool standings (FR-10.7)

Counts wins per pooled fighter from completed round robin bouts only. Head-to-head for two tied fighters, and the finite single-elimination mini-bracket for any tie among three or more fighters or spanning an advancing place, are resolved by the engine (FR-10.7); tiebreak bouts are excluded from standings and never count as bracket losses.

```sql
SELECT pm.pool_id, pm.fighter_id,
       COUNT(CASE WHEN pb.winner_id = pm.fighter_id THEN 1 END) AS wins,
       COUNT(CASE WHEN pb.loser_id  = pm.fighter_id THEN 1 END) AS losses
FROM pool_members pm
LEFT JOIN pool_bouts pb
       ON pb.pool_id = pm.pool_id
      AND pb.bout_type = 'round_robin'
      AND pb.status = 'completed'
      AND pm.fighter_id IN (pb.fighter1_id, pb.fighter2_id)
WHERE pm.tournament_id = :t
GROUP BY pm.pool_id, pm.fighter_id
ORDER BY pm.pool_id, wins DESC;
```

---

## 6. Reliability and Operations

### 6.1 Writes

- Every state change is one transaction. Recording a result, swapping two fighters, finalizing a round, and finalizing results are each atomic, so a crash never leaves a half-applied round (NFR-3.1).
- The API acknowledges a request only after the transaction commits (NFR-3.2).
- One writer process, many readers. WAL mode lets spectator reads run while the administrator writes.

### 6.2 Backup

After every committed result, take a consistent copy of the database:

```sql
VACUUM INTO '/path/to/backup/tournament-2026-12-15-1930.db';
```

`VACUUM INTO` (or the SQLite online backup API from the driver) produces a consistent snapshot without stopping the server. Keep the last several copies, write them to a second location (for example a USB drive), and copy to cloud storage when internet is available. Restoring is replacing the database file while the server is stopped; the restore procedure is part of the failure drills in DEVELOPMENT_PLAN M5.

### 6.3 Migrations

- The schema in this document is the starting point (`0001_init.sql`).
- Use the ORM's migration tool (Drizzle or Prisma) or numbered SQL files, and record the version with `PRAGMA user_version`.
- Because a tournament file is short-lived, a migration that cannot be applied to an in-progress file may require finishing the event on the old version. State this in the release notes.

### 6.4 Integrity checks

```sql
PRAGMA integrity_check;
PRAGMA foreign_key_check;
```

Run both at startup and before each backup is trusted.

### 6.5 Size and performance

A 128 bracket has about 255 match rows and at most about 190 fighter rows. A 384-fighter field adds at most 384 fighter rows, 64 pool rows, and about 1,000 pool bout rows (960 round robin bouts plus any tiebreak bouts). The whole database is still well under a few megabytes. No tuning is needed beyond the indexes above. Query performance is not a concern at this size; the performance targets in NFR-1.x are met by the application design, not by the database.

---

## 7. Changes From the Previous Design

| Previous (PostgreSQL) | Now (SQLite) |
|---|---|
| UUID defaults, `JSONB` settings | App-generated ids; settings as columns |
| Triggers for fighter numbers, match history, and statistics | Application code in one transaction; `match_history` is a view |
| `tournaments.pairing_strategy` had 3 values | 4 values: adds `manual` |
| `settings.targetSize`, `allowRematches`, `visualizationMode`, `byeDistribution`, `bye_shortage_mode` | Removed (the Grand Finals reset is fixed, not a setting; byes are fought when a bye fighter is registered and unfought otherwise, FR-3.5) |
| `winners_bracket_round`, `losers_bracket_round` stored | Derived from `matches.bracket_round` |
| No rounds table | `rounds` with the three-status lifecycle and who and when |
| Matches created round by round, fighters required | Whole graph up front, empty slots allowed, with `winner_to` and `loser_to` |
| `stage` was a fixed enum | Free display label; `bracket_round` and `position` carry the structure |
| `is_bye_pairing` and a second advance pointer | Removed; a match between two tournament fighters is always a regular match, and a bye fighter is reusable |
| `actual_outcome` free text | `actual_winner_id` |
| Byes could appear in any early round | `byes_only_in_round_1` constraint |
| Pagination, connection pooling, `pg_stat` monitoring, partitioning hints | Removed; unnecessary at this size |
| `pg_dump` backups and WAL archiving | `VACUUM INTO` after every result |

---

**Document End**
