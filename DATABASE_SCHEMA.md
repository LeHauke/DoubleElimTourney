# SCA Heavy Combat Tournament System
## Database Schema Design

**Version:** 2.0
**Date:** 2026-02-23
**Database:** PostgreSQL 14+
**Enhancement:** 128 Fighter Support with Dynamic Bracket Sizing

---

## 1. Schema Overview

The database consists of four primary tables that manage the tournament lifecycle:

1. **tournaments** - Tournament configuration and state
2. **fighters** - Fighter registration and information
3. **matches** - Individual match data and results
4. **match_history** - Historical record of fighter matchups

---

## 2. Table Definitions

### 2.1 tournaments

Stores tournament configuration, settings, and current state.

```sql
CREATE TABLE tournaments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    status VARCHAR(20) NOT NULL CHECK (status IN ('setup', 'in_progress', 'completed')),
    pairing_strategy VARCHAR(20) NOT NULL CHECK (pairing_strategy IN ('random', 'precedence', 'challenge')),
    current_round INTEGER NOT NULL DEFAULT 0,
    winners_bracket_round INTEGER NOT NULL DEFAULT 0,
    losers_bracket_round INTEGER NOT NULL DEFAULT 0,
    
    -- Settings stored as JSONB for flexibility
    settings JSONB NOT NULL DEFAULT '{
        "targetSize": 16,
        "bracketSize": 16,
        "allowRematches": false,
        "byeDistribution": "auto",
        "visualizationMode": "full"
    }'::jsonb,
    
    -- Tournament lifecycle timestamps
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    started_at TIMESTAMP WITH TIME ZONE,
    completed_at TIMESTAMP WITH TIME ZONE,
    
    -- Tournament champion
    champion_id UUID REFERENCES fighters(id),
    
    -- Indexes
    CONSTRAINT valid_status CHECK (
        (status = 'setup' AND started_at IS NULL AND completed_at IS NULL) OR
        (status = 'in_progress' AND started_at IS NOT NULL AND completed_at IS NULL) OR
        (status = 'completed' AND started_at IS NOT NULL AND completed_at IS NOT NULL)
    )
);

CREATE INDEX idx_tournaments_status ON tournaments(status);
CREATE INDEX idx_tournaments_created_at ON tournaments(created_at DESC);
```

### 2.2 fighters

Stores fighter registration information and tournament status.

```sql
CREATE TABLE fighters (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tournament_id UUID NOT NULL REFERENCES tournaments(id) ON DELETE CASCADE,
    
    -- Fighter identification
    name VARCHAR(255) NOT NULL,
    fighter_number INTEGER NOT NULL,
    fighter_type VARCHAR(20) NOT NULL DEFAULT 'tournament' CHECK (fighter_type IN ('tournament', 'bye')),
    
    -- Fighter attributes
    ranking INTEGER, -- Optional ranking/precedence for seeding
    is_chivalry BOOLEAN NOT NULL DEFAULT false, -- Chivalry status
    notes TEXT, -- Optional notes/special considerations
    
    -- Tournament status
    status VARCHAR(20) NOT NULL DEFAULT 'active' CHECK (status IN ('active', 'eliminated', 'champion', 'bye')),
    current_bracket VARCHAR(20) NOT NULL DEFAULT 'winners' CHECK (current_bracket IN ('winners', 'losers', 'eliminated', 'none')),
    
    -- Statistics
    losses INTEGER NOT NULL DEFAULT 0,
    wins INTEGER NOT NULL DEFAULT 0,
    
    -- Timestamps
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    
    -- Constraints
    UNIQUE(tournament_id, fighter_number),
    UNIQUE(tournament_id, name),
    
    -- Validation
    CONSTRAINT valid_losses CHECK (losses >= 0 AND losses <= 2),
    CONSTRAINT valid_wins CHECK (wins >= 0),
    CONSTRAINT valid_bracket_status CHECK (
        (fighter_type = 'tournament' AND status = 'active' AND current_bracket IN ('winners', 'losers')) OR
        (fighter_type = 'tournament' AND status = 'eliminated' AND current_bracket = 'eliminated') OR
        (fighter_type = 'tournament' AND status = 'champion') OR
        (fighter_type = 'bye' AND status = 'bye' AND current_bracket = 'none')
    )
);

CREATE INDEX idx_fighters_tournament ON fighters(tournament_id);
CREATE INDEX idx_fighters_type ON fighters(tournament_id, fighter_type);
CREATE INDEX idx_fighters_status ON fighters(tournament_id, status);
CREATE INDEX idx_fighters_bracket ON fighters(tournament_id, current_bracket);
CREATE INDEX idx_fighters_ranking ON fighters(tournament_id, ranking) WHERE ranking IS NOT NULL;
CREATE INDEX idx_fighters_chivalry ON fighters(tournament_id, is_chivalry);

-- Additional indexes for large tournament performance
CREATE INDEX idx_fighters_active ON fighters(tournament_id, status) WHERE status = 'active';
CREATE INDEX idx_fighters_tournament_type_status ON fighters(tournament_id, fighter_type, status);
```

### 2.3 matches

Stores individual match information, pairings, and results.

```sql
CREATE TABLE matches (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tournament_id UUID NOT NULL REFERENCES tournaments(id) ON DELETE CASCADE,
    
    -- Match identification
    match_number INTEGER NOT NULL,
    round INTEGER NOT NULL,
    bracket_type VARCHAR(20) NOT NULL CHECK (bracket_type IN ('winners', 'losers', 'grand_finals')),
    stage VARCHAR(20) NOT NULL CHECK (stage IN ('initial', 'sweet_16', 'elite_8', 'semi_finals', 'finals')),
    
    -- Fighters
    fighter1_id UUID REFERENCES fighters(id) ON DELETE SET NULL,
    fighter2_id UUID REFERENCES fighters(id) ON DELETE SET NULL,
    
    -- Results
    winner_id UUID REFERENCES fighters(id) ON DELETE SET NULL,
    loser_id UUID REFERENCES fighters(id) ON DELETE SET NULL,
    
    -- Match status
    status VARCHAR(20) NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'in_progress', 'completed')),
    is_bye_fight BOOLEAN NOT NULL DEFAULT false, -- True if match is against a bye fighter or bye-pairing
    is_bye_pairing BOOLEAN NOT NULL DEFAULT false, -- True when two tournament fighters paired with both advancing
    bye_fighter_id UUID REFERENCES fighters(id) ON DELETE SET NULL, -- ID of bye fighter if applicable (null for bye-pairing)
    actual_outcome TEXT, -- Actual fight outcome for reference (bye fights and bye-pairing)
    
    -- Additional information
    notes TEXT,
    
    -- Timestamps
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    completed_at TIMESTAMP WITH TIME ZONE,
    
    -- Constraints
    UNIQUE(tournament_id, match_number),
    
    -- Validation
    CONSTRAINT valid_fighters CHECK (
        fighter1_id IS NOT NULL AND fighter2_id IS NOT NULL AND fighter1_id != fighter2_id
    ),
    CONSTRAINT valid_bye_fight CHECK (
        (is_bye_fight = false AND bye_fighter_id IS NULL AND is_bye_pairing = false) OR
        (is_bye_fight = true AND bye_fighter_id IS NOT NULL AND is_bye_pairing = false AND (bye_fighter_id = fighter1_id OR bye_fighter_id = fighter2_id)) OR
        (is_bye_fight = true AND bye_fighter_id IS NULL AND is_bye_pairing = true)
    ),
    CONSTRAINT valid_result CHECK (
        (status = 'completed' AND winner_id IS NOT NULL AND loser_id IS NOT NULL AND completed_at IS NOT NULL) OR
        (status != 'completed' AND winner_id IS NULL AND loser_id IS NULL)
    ),
    CONSTRAINT valid_winner CHECK (
        winner_id IS NULL OR winner_id IN (fighter1_id, fighter2_id)
    ),
    CONSTRAINT valid_loser CHECK (
        loser_id IS NULL OR loser_id IN (fighter1_id, fighter2_id)
    )
);

CREATE INDEX idx_matches_tournament ON matches(tournament_id);
CREATE INDEX idx_matches_round ON matches(tournament_id, round);
CREATE INDEX idx_matches_bracket ON matches(tournament_id, bracket_type);
CREATE INDEX idx_matches_stage ON matches(tournament_id, stage);
CREATE INDEX idx_matches_status ON matches(tournament_id, status);
CREATE INDEX idx_matches_fighters ON matches(fighter1_id, fighter2_id);
CREATE INDEX idx_matches_completed ON matches(completed_at DESC) WHERE status = 'completed';
CREATE INDEX idx_matches_bye_pairing ON matches(tournament_id, is_bye_pairing) WHERE is_bye_pairing = true;

-- Additional composite indexes for large tournament queries
CREATE INDEX idx_matches_tournament_round_status ON matches(tournament_id, round, status);
CREATE INDEX idx_matches_tournament_bracket_round ON matches(tournament_id, bracket_type, round);
CREATE INDEX idx_matches_active ON matches(tournament_id, status) WHERE status IN ('pending', 'in_progress');
```

**Bye-Pairing Fields:**
- `is_bye_pairing`: Boolean flag indicating this is a bye-pairing match where both tournament fighters advance
- When `is_bye_pairing` is true:
  - `is_bye_fight` must also be true
  - `bye_fighter_id` must be null (no designated bye fighter)
  - Both `fighter1_id` and `fighter2_id` are tournament fighters
  - Both fighters receive wins and advance regardless of actual outcome
  - `actual_outcome` records which fighter actually won for reference

### 2.4 match_history

Tracks all fighter matchups to prevent unnecessary rematches.

```sql
CREATE TABLE match_history (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tournament_id UUID NOT NULL REFERENCES tournaments(id) ON DELETE CASCADE,
    match_id UUID NOT NULL REFERENCES matches(id) ON DELETE CASCADE,
    
    -- Fighter pairing (normalized: fighter1_id < fighter2_id)
    fighter1_id UUID NOT NULL REFERENCES fighters(id) ON DELETE CASCADE,
    fighter2_id UUID NOT NULL REFERENCES fighters(id) ON DELETE CASCADE,
    
    -- Match context
    round INTEGER NOT NULL,
    bracket_type VARCHAR(20) NOT NULL,
    
    -- Timestamp
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    
    -- Constraints
    CONSTRAINT valid_fighter_order CHECK (fighter1_id < fighter2_id),
    UNIQUE(tournament_id, fighter1_id, fighter2_id, match_id)
);

CREATE INDEX idx_match_history_tournament ON match_history(tournament_id);
CREATE INDEX idx_match_history_fighters ON match_history(tournament_id, fighter1_id, fighter2_id);
CREATE INDEX idx_match_history_match ON match_history(match_id);

-- Additional index for rematch checking in large tournaments
CREATE INDEX idx_match_history_fighter_pairs ON match_history(fighter1_id, fighter2_id);
```

---

## 3. Database Functions and Triggers

### 3.1 Auto-generate Fighter Number

```sql
CREATE OR REPLACE FUNCTION generate_fighter_number()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.fighter_number IS NULL THEN
        SELECT COALESCE(MAX(fighter_number), 0) + 1
        INTO NEW.fighter_number
        FROM fighters
        WHERE tournament_id = NEW.tournament_id;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER set_fighter_number
    BEFORE INSERT ON fighters
    FOR EACH ROW
    EXECUTE FUNCTION generate_fighter_number();
```

### 3.2 Auto-create Match History

```sql
CREATE OR REPLACE FUNCTION create_match_history()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.status = 'completed' AND NEW.is_bye = false THEN
        INSERT INTO match_history (
            tournament_id,
            match_id,
            fighter1_id,
            fighter2_id,
            round,
            bracket_type
        ) VALUES (
            NEW.tournament_id,
            NEW.id,
            LEAST(NEW.fighter1_id, NEW.fighter2_id),
            GREATEST(NEW.fighter1_id, NEW.fighter2_id),
            NEW.round,
            NEW.bracket_type
        )
        ON CONFLICT DO NOTHING;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER record_match_history
    AFTER UPDATE ON matches
    FOR EACH ROW
    WHEN (NEW.status = 'completed' AND OLD.status != 'completed')
    EXECUTE FUNCTION create_match_history();
```

### 3.3 Update Fighter Statistics

```sql
CREATE OR REPLACE FUNCTION update_fighter_stats()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.status = 'completed' AND OLD.status != 'completed' THEN
        -- Update winner stats
        UPDATE fighters
        SET wins = wins + 1
        WHERE id = NEW.winner_id;
        
        -- Update loser stats
        UPDATE fighters
        SET losses = losses + 1
        WHERE id = NEW.loser_id;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_stats_on_match_complete
    AFTER UPDATE ON matches
    FOR EACH ROW
    WHEN (NEW.status = 'completed' AND OLD.status != 'completed')
    EXECUTE FUNCTION update_fighter_stats();
```

---

## 4. Common Queries

### 4.1 Get Active Tournament with Fighters

```sql
SELECT
    t.*,
    t.settings->>'bracketSize' as bracket_size,
    t.settings->>'visualizationMode' as visualization_mode,
    json_agg(
        json_build_object(
            'id', f.id,
            'name', f.name,
            'fighterNumber', f.fighter_number,
            'fighterType', f.fighter_type,
            'ranking', f.ranking,
            'isChivalry', f.is_chivalry,
            'status', f.status,
            'currentBracket', f.current_bracket,
            'wins', f.wins,
            'losses', f.losses
        ) ORDER BY f.fighter_number
    ) as fighters
FROM tournaments t
LEFT JOIN fighters f ON f.tournament_id = t.id
WHERE t.status = 'in_progress'
GROUP BY t.id;
```

### 4.2 Get Current Round Matches (Optimized for Large Tournaments)

```sql
SELECT
    m.*,
    f1.name as fighter1_name,
    f1.is_chivalry as fighter1_chivalry,
    f1.fighter_type as fighter1_type,
    f2.name as fighter2_name,
    f2.is_chivalry as fighter2_chivalry,
    f2.fighter_type as fighter2_type
FROM matches m
LEFT JOIN fighters f1 ON m.fighter1_id = f1.id
LEFT JOIN fighters f2 ON m.fighter2_id = f2.id
WHERE m.tournament_id = $1
    AND m.round = $2
    AND m.status IN ('pending', 'in_progress')
ORDER BY m.match_number
LIMIT 50 OFFSET $3; -- Pagination for large tournaments
```

### 4.3 Check for Previous Matchup

```sql
SELECT EXISTS(
    SELECT 1 FROM match_history
    WHERE tournament_id = $1
        AND fighter1_id = LEAST($2, $3)
        AND fighter2_id = GREATEST($2, $3)
) as has_fought;
```

### 4.4 Get Winner's Bracket

```sql
SELECT 
    m.*,
    f1.name as fighter1_name,
    f2.name as fighter2_name,
    w.name as winner_name
FROM matches m
LEFT JOIN fighters f1 ON m.fighter1_id = f1.id
LEFT JOIN fighters f2 ON m.fighter2_id = f2.id
LEFT JOIN fighters w ON m.winner_id = w.id
WHERE m.tournament_id = $1
    AND m.bracket_type = 'winners'
ORDER BY m.round, m.match_number;
```

### 4.5 Get Loser's Bracket

```sql
SELECT 
    m.*,
    f1.name as fighter1_name,
    f2.name as fighter2_name,
    w.name as winner_name
FROM matches m
LEFT JOIN fighters f1 ON m.fighter1_id = f1.id
LEFT JOIN fighters f2 ON m.fighter2_id = f2.id
LEFT JOIN fighters w ON m.winner_id = w.id
WHERE m.tournament_id = $1
    AND m.bracket_type = 'losers'
ORDER BY m.round, m.match_number;
```

### 4.6 Get Tournament Statistics

```sql
SELECT 
    t.id,
    t.name,
    t.status,
    COUNT(DISTINCT f.id) as total_fighters,
    COUNT(DISTINCT CASE WHEN f.status = 'active' THEN f.id END) as active_fighters,
    COUNT(DISTINCT CASE WHEN f.status = 'eliminated' THEN f.id END) as eliminated_fighters,
    COUNT(DISTINCT m.id) as total_matches,
    COUNT(DISTINCT CASE WHEN m.status = 'completed' THEN m.id END) as completed_matches,
    t.current_round,
    t.winners_bracket_round,
    t.losers_bracket_round
FROM tournaments t
LEFT JOIN fighters f ON f.tournament_id = t.id
LEFT JOIN matches m ON m.tournament_id = t.id
WHERE t.id = $1
GROUP BY t.id;
```

### 4.7 Get Bracket Size and Configuration

```sql
SELECT
    id,
    name,
    status,
    settings->>'bracketSize' as bracket_size,
    settings->>'targetSize' as target_size,
    settings->>'visualizationMode' as visualization_mode,
    (SELECT COUNT(*) FROM fighters WHERE tournament_id = t.id AND fighter_type = 'tournament') as tournament_fighter_count,
    (SELECT COUNT(*) FROM fighters WHERE tournament_id = t.id AND fighter_type = 'bye') as bye_fighter_count
FROM tournaments t
WHERE id = $1;
```

### 4.8 Get Matches with Pagination (Large Tournaments)

```sql
SELECT
    m.*,
    f1.name as fighter1_name,
    f2.name as fighter2_name,
    w.name as winner_name
FROM matches m
LEFT JOIN fighters f1 ON m.fighter1_id = f1.id
LEFT JOIN fighters f2 ON m.fighter2_id = f2.id
LEFT JOIN fighters w ON m.winner_id = w.id
WHERE m.tournament_id = $1
    AND ($2::varchar IS NULL OR m.bracket_type = $2)
    AND ($3::integer IS NULL OR m.round = $3)
ORDER BY m.round, m.match_number
LIMIT $4 OFFSET $5;
```

### 4.9 Count Total Matches by Bracket Size

```sql
SELECT
    bracket_type,
    COUNT(*) as match_count,
    COUNT(*) FILTER (WHERE status = 'completed') as completed_count,
    COUNT(*) FILTER (WHERE status = 'pending') as pending_count
FROM matches
WHERE tournament_id = $1
GROUP BY bracket_type;
```

---

## 5. Data Integrity Rules

### 5.1 Tournament Lifecycle
- Tournament must be in 'setup' status to add/remove fighters
- Tournament must be in 'setup' status to generate initial bracket
- Tournament can only advance rounds when all current round matches are completed
- Tournament can only be completed when grand finals are finished

### 5.2 Fighter Management
- Fighter names must be unique within a tournament
- Fighter numbers are auto-generated and sequential
- Fighters cannot be deleted once tournament has started
- Fighter status must match their current bracket

### 5.3 Match Management
- Matches cannot be created for eliminated fighters
- Match results can only be recorded once
- Winner must be one of the two fighters in the match
- Bye matches automatically advance the single fighter

### 5.4 Match History
- Match history is automatically created when match is completed
- Fighter pairs are normalized (lower ID first) for efficient lookup
- Match history is used to prevent unnecessary rematches

---

## 6. Backup and Recovery

### 6.1 Backup Strategy
```sql
-- Full database backup
pg_dump -U username -d tournament_db -F c -f backup_$(date +%Y%m%d_%H%M%S).dump

-- Tournament-specific backup
pg_dump -U username -d tournament_db -t tournaments -t fighters -t matches -t match_history \
    --data-only -F c -f tournament_backup.dump
```

### 6.2 Point-in-Time Recovery
```sql
-- Enable WAL archiving in postgresql.conf
wal_level = replica
archive_mode = on
archive_command = 'cp %p /path/to/archive/%f'
```

---

## 7. Performance Considerations

### 7.1 Indexes
- All foreign keys have indexes for efficient joins
- Composite indexes on frequently queried combinations
- Partial indexes for specific query patterns

### 7.2 Query Optimization
- Use prepared statements for repeated queries
- Leverage JSONB indexes for settings queries
- Use connection pooling (scale with tournament size):
  - Small tournaments (≤32): 10-15 connections
  - Medium tournaments (33-64): 15-25 connections
  - Large tournaments (65-128): 25-40 connections
- Implement query result caching for frequently accessed data
- Use EXPLAIN ANALYZE to optimize slow queries
- Consider materialized views for complex bracket queries

### 7.3 Monitoring
```sql
-- Check table sizes
SELECT
    schemaname,
    tablename,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size,
    pg_size_pretty(pg_relation_size(schemaname||'.'||tablename)) AS table_size,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename) - pg_relation_size(schemaname||'.'||tablename)) AS index_size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;

-- Check index usage
SELECT
    schemaname,
    tablename,
    indexname,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch,
    pg_size_pretty(pg_relation_size(indexrelid)) as index_size
FROM pg_stat_user_indexes
ORDER BY idx_scan DESC;

-- Monitor query performance for large tournaments
SELECT
    query,
    calls,
    total_time,
    mean_time,
    max_time
FROM pg_stat_statements
WHERE query LIKE '%tournament%'
ORDER BY mean_time DESC
LIMIT 20;

-- Check for slow queries
SELECT
    pid,
    now() - query_start as duration,
    query,
    state
FROM pg_stat_activity
WHERE state != 'idle'
    AND now() - query_start > interval '2 seconds'
ORDER BY duration DESC;
```

---

## 8. Migration Strategy

### 8.1 Initial Schema Creation
```sql
-- Run in order:
1. Create tables (tournaments, fighters, matches, match_history)
2. Create indexes
3. Create functions
4. Create triggers
```

### 8.2 Schema Versioning
- Use migration tool (e.g., Flyway, Liquibase, or Prisma Migrate)
- Version all schema changes
- Test migrations on staging before production
- Keep rollback scripts for each migration

### 8.3 Performance Tuning for Large Tournaments

```sql
-- Increase work_mem for complex queries (large tournaments)
SET work_mem = '256MB';

-- Adjust shared_buffers for better caching
-- In postgresql.conf: shared_buffers = 4GB (for dedicated server)

-- Enable parallel query execution
SET max_parallel_workers_per_gather = 4;

-- Optimize for large result sets
SET effective_cache_size = '8GB';

-- Create partial indexes for common queries
CREATE INDEX idx_matches_active_large
ON matches(tournament_id, round, bracket_type)
WHERE status IN ('pending', 'in_progress');

-- Analyze tables regularly
ANALYZE fighters;
ANALYZE matches;
ANALYZE match_history;
```

---

**Document End**