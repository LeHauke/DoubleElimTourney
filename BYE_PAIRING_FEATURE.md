# Bye Fighter Pairing Feature
## Implementation Specification

**Version:** 1.0  
**Date:** 2026-02-23  
**Feature:** Tournament Fighter Bye Pairing

---

## 1. Feature Overview

### 1.1 Problem Statement
When there are insufficient designated bye fighters to balance the tournament bracket, the system needs a mechanism to handle the shortage. Currently, the system assumes bye fighters are always available.

### 1.2 Solution
When bye fighters are insufficient, the system will automatically pair two tournament fighters who would have received bye rounds. Both fighters will compete in an actual match, but **both will advance to the next round with a win status**, regardless of the match outcome.

### 1.3 Key Characteristics
- **Automatic Detection**: System detects when bye fighters are insufficient
- **Dual Advancement**: Both fighters advance regardless of outcome
- **Win Status**: Both fighters receive a win in their statistics
- **Bye Fight Marking**: Matches are marked as bye fights in the system
- **Actual Outcome Recording**: The real match outcome is recorded for reference

---

## 2. Technical Specifications

### 2.1 Database Schema Changes

#### 2.1.1 Modify `matches` Table
Add new field to distinguish bye-pairing matches:

```sql
ALTER TABLE matches 
ADD COLUMN is_bye_pairing BOOLEAN NOT NULL DEFAULT false;

-- Add comment for clarity
COMMENT ON COLUMN matches.is_bye_pairing IS 
'True when two tournament fighters are paired in a bye scenario where both advance';

-- Update constraint to handle bye-pairing
ALTER TABLE matches DROP CONSTRAINT IF EXISTS valid_bye_fight;

ALTER TABLE matches ADD CONSTRAINT valid_bye_fight CHECK (
    (is_bye_fight = false AND bye_fighter_id IS NULL AND is_bye_pairing = false) OR
    (is_bye_fight = true AND bye_fighter_id IS NOT NULL AND is_bye_pairing = false) OR
    (is_bye_fight = true AND bye_fighter_id IS NULL AND is_bye_pairing = true)
);
```

#### 2.1.2 Update Match Model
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
  isByeFight: Boolean,           // True for any bye scenario
  byeFighterId: UUID (nullable), // ID of bye fighter (null for bye-pairing)
  isByePairing: Boolean,         // NEW: True when both tournament fighters advance
  actualOutcome: String (nullable),
  notes: String (nullable),
  completedAt: Timestamp (nullable),
  createdAt: Timestamp
}
```

### 2.2 Pairing Service Changes

#### 2.2.1 Bye Fighter Detection Algorithm
```javascript
class PairingService {
  /**
   * Detects if there are insufficient bye fighters and determines
   * how many bye-pairing matches are needed
   */
  detectByeFighterShortage(tournamentFighters, byeFighters, targetSize = 16) {
    const totalFighters = tournamentFighters.length;
    const byesNeeded = targetSize - totalFighters;
    
    if (byesNeeded <= 0) {
      return { shortage: false, byePairingsNeeded: 0 };
    }
    
    const availableByeFighters = byeFighters.length;
    
    if (availableByeFighters >= byesNeeded) {
      return { shortage: false, byePairingsNeeded: 0 };
    }
    
    // Calculate how many bye-pairing matches are needed
    const byePairingsNeeded = byesNeeded - availableByeFighters;
    
    return {
      shortage: true,
      byePairingsNeeded,
      availableByeFighters,
      totalByesNeeded: byesNeeded
    };
  }
  
  /**
   * Generates initial pairings with bye-pairing support
   */
  generateInitialPairings(fighters, byeFighters, strategy) {
    const tournamentFighters = fighters.filter(f => f.fighterType === 'tournament');
    const shortage = this.detectByeFighterShortage(
      tournamentFighters, 
      byeFighters
    );
    
    const pairings = [];
    
    if (shortage.shortage) {
      // Create bye-pairing matches first
      const byePairings = this.createByePairings(
        tournamentFighters,
        shortage.byePairingsNeeded,
        strategy
      );
      pairings.push(...byePairings);
      
      // Remove paired fighters from pool
      const pairedFighterIds = new Set(
        byePairings.flatMap(p => [p.fighter1.id, p.fighter2.id])
      );
      const remainingFighters = tournamentFighters.filter(
        f => !pairedFighterIds.has(f.id)
      );
      
      // Create regular bye fights with available bye fighters
      const regularByeFights = this.createRegularByeFights(
        remainingFighters,
        byeFighters,
        shortage.availableByeFighters
      );
      pairings.push(...regularByeFights);
      
      // Pair remaining tournament fighters normally
      const finalRemaining = remainingFighters.slice(
        shortage.availableByeFighters
      );
      const regularPairings = this.pairFighters(finalRemaining, strategy);
      pairings.push(...regularPairings);
    } else {
      // Standard pairing logic (existing)
      pairings.push(...this.standardPairing(tournamentFighters, byeFighters, strategy));
    }
    
    return pairings;
  }
  
  /**
   * Creates bye-pairing matches between tournament fighters
   */
  createByePairings(fighters, count, strategy) {
    const byePairings = [];
    let availableFighters = [...fighters];
    
    // Sort based on strategy
    if (strategy === 'precedence') {
      availableFighters.sort((a, b) => (a.ranking || 999) - (b.ranking || 999));
    } else if (strategy === 'random') {
      availableFighters = this.shuffle(availableFighters);
    }
    
    // Create bye-pairing matches
    for (let i = 0; i < count; i++) {
      if (availableFighters.length < 2) break;
      
      const fighter1 = availableFighters.shift();
      const fighter2 = availableFighters.shift();
      
      byePairings.push({
        fighter1,
        fighter2,
        isByeFight: true,
        isByePairing: true,
        byeFighterId: null,
        type: 'bye_pairing'
      });
    }
    
    return byePairings;
  }
  
  /**
   * Creates regular bye fights with designated bye fighters
   */
  createRegularByeFights(fighters, byeFighters, count) {
    const byeFights = [];
    
    for (let i = 0; i < count && i < fighters.length && i < byeFighters.length; i++) {
      byeFights.push({
        fighter1: fighters[i],
        fighter2: byeFighters[i],
        isByeFight: true,
        isByePairing: false,
        byeFighterId: byeFighters[i].id,
        type: 'bye_fight'
      });
    }
    
    return byeFights;
  }
}
```

### 2.3 Match Service Changes

#### 2.3.1 Match Creation
```javascript
class MatchService {
  /**
   * Creates a match with bye-pairing support
   */
  async createMatch(matchData) {
    const {
      tournamentId,
      fighter1Id,
      fighter2Id,
      round,
      bracketType,
      stage,
      isByeFight = false,
      isByePairing = false,
      byeFighterId = null
    } = matchData;
    
    // Validation
    if (isByePairing && byeFighterId !== null) {
      throw new Error('Bye-pairing matches cannot have a bye fighter ID');
    }
    
    if (isByePairing && !isByeFight) {
      throw new Error('Bye-pairing matches must be marked as bye fights');
    }
    
    const match = await db.matches.create({
      data: {
        tournamentId,
        fighter1Id,
        fighter2Id,
        round,
        bracketType,
        stage,
        isByeFight,
        isByePairing,
        byeFighterId,
        status: 'pending',
        matchNumber: await this.getNextMatchNumber(tournamentId)
      }
    });
    
    return match;
  }
  
  /**
   * Records match result with bye-pairing logic
   */
  async recordResult(matchId, winnerId, notes = null) {
    const match = await this.getMatch(matchId);
    
    if (!match) {
      throw new Error('Match not found');
    }
    
    if (match.status === 'completed') {
      throw new Error('Match already completed');
    }
    
    // Validate winner is a participant
    if (winnerId !== match.fighter1Id && winnerId !== match.fighter2Id) {
      throw new Error('Winner must be one of the match participants');
    }
    
    const loserId = winnerId === match.fighter1Id ? 
      match.fighter2Id : match.fighter1Id;
    
    // Update match
    await db.matches.update({
      where: { id: matchId },
      data: {
        winnerId,
        loserId,
        status: 'completed',
        completedAt: new Date(),
        notes,
        actualOutcome: match.isByeFight ? 
          `Actual winner: ${winnerId === match.fighter1Id ? 'Fighter 1' : 'Fighter 2'}` : 
          null
      }
    });
    
    // Update fighter statistics
    if (match.isByePairing) {
      // BOTH fighters get wins in bye-pairing
      await this.updateFighterStats(match.fighter1Id, { wins: 1 });
      await this.updateFighterStats(match.fighter2Id, { wins: 1 });
    } else if (match.isByeFight) {
      // Regular bye fight: only tournament fighter gets win
      const tournamentFighterId = match.byeFighterId === match.fighter1Id ? 
        match.fighter2Id : match.fighter1Id;
      await this.updateFighterStats(tournamentFighterId, { wins: 1 });
    } else {
      // Regular match: winner gets win, loser gets loss
      await this.updateFighterStats(winnerId, { wins: 1 });
      await this.updateFighterStats(loserId, { losses: 1 });
    }
    
    return match;
  }
}
```

### 2.4 Bracket Service Changes

#### 2.4.1 Fighter Advancement Logic
```javascript
class BracketService {
  /**
   * Advances fighters after match completion
   */
  async advanceFighter(matchId, winnerId) {
    const match = await matchService.getMatch(matchId);
    
    if (match.isByePairing) {
      // BOTH fighters advance in bye-pairing
      await this.advanceInBracket(match.fighter1Id, match.bracketType, match.stage);
      await this.advanceInBracket(match.fighter2Id, match.bracketType, match.stage);
      
      // No loser to handle
      return {
        advancedFighters: [match.fighter1Id, match.fighter2Id],
        eliminatedFighters: []
      };
    } else if (match.isByeFight) {
      // Regular bye fight: only tournament fighter advances
      const tournamentFighterId = match.byeFighterId === match.fighter1Id ? 
        match.fighter2Id : match.fighter1Id;
      
      await this.advanceInBracket(tournamentFighterId, match.bracketType, match.stage);
      
      return {
        advancedFighters: [tournamentFighterId],
        eliminatedFighters: []
      };
    } else {
      // Regular match logic
      const loserId = winnerId === match.fighter1Id ? 
        match.fighter2Id : match.fighter1Id;
      
      await this.advanceInBracket(winnerId, match.bracketType, match.stage);
      
      if (match.bracketType === 'winners') {
        await this.moveFighterToLosersBracket(loserId, match.stage);
      } else {
        await this.eliminateFighter(loserId);
      }
      
      return {
        advancedFighters: [winnerId],
        eliminatedFighters: match.bracketType === 'losers' ? [loserId] : []
      };
    }
  }
}
```

---

## 3. API Changes

### 3.1 New Endpoints

```
GET /api/tournaments/:tournamentId/bye-shortage
```
**Response:**
```json
{
  "hasShortage": true,
  "byePairingsNeeded": 2,
  "availableByeFighters": 1,
  "totalByesNeeded": 3,
  "tournamentFighterCount": 13
}
```

### 3.2 Modified Endpoints

#### Match Creation Response
```json
{
  "id": "uuid",
  "matchNumber": 1,
  "round": 1,
  "bracketType": "winners",
  "fighter1": { "id": "uuid", "name": "Fighter A" },
  "fighter2": { "id": "uuid", "name": "Fighter B" },
  "isByeFight": true,
  "isByePairing": true,
  "byeFighterId": null,
  "status": "pending"
}
```

---

## 4. Validation Rules

### 4.1 Match Creation Validation
- If `isByePairing` is true, `isByeFight` must be true
- If `isByePairing` is true, `byeFighterId` must be null
- If `isByePairing` is true, both fighters must be tournament fighters
- Bye-pairing matches can only occur in initial rounds

### 4.2 Match Result Validation
- Bye-pairing matches must record an actual winner
- Both fighters in bye-pairing must advance
- Both fighters in bye-pairing must receive wins

---

## 5. User Interface Changes

### 5.1 Bracket Visualization
- Bye-pairing matches should be visually distinguished
- Display indicator: "Bye Pairing - Both Advance"
- Show actual match outcome in tooltip or details
- Use distinct color or icon for bye-pairing matches

### 5.2 Admin Dashboard
- Display bye fighter shortage warning during setup
- Show count of bye-pairing matches to be created
- Allow admin to add more bye fighters to avoid bye-pairing
- Display bye-pairing matches clearly in match list

### 5.3 Match Result Form
- For bye-pairing matches, show message: "Both fighters will advance"
- Still require winner selection for record-keeping
- Display actual outcome prominently

---

## 6. Testing Scenarios

### 6.1 Unit Tests
```javascript
describe('Bye-Pairing Feature', () => {
  test('detects bye fighter shortage correctly', () => {
    const result = pairingService.detectByeFighterShortage(
      13, // tournament fighters
      1,  // bye fighters
      16  // target size
    );
    expect(result.shortage).toBe(true);
    expect(result.byePairingsNeeded).toBe(2);
  });
  
  test('creates bye-pairing matches when needed', () => {
    const pairings = pairingService.createByePairings(fighters, 2, 'random');
    expect(pairings).toHaveLength(2);
    expect(pairings[0].isByePairing).toBe(true);
  });
  
  test('both fighters advance in bye-pairing', async () => {
    const match = await createByePairingMatch();
    await matchService.recordResult(match.id, match.fighter1Id);
    
    const fighter1 = await getFighter(match.fighter1Id);
    const fighter2 = await getFighter(match.fighter2Id);
    
    expect(fighter1.wins).toBe(1);
    expect(fighter2.wins).toBe(1);
    expect(fighter1.status).toBe('active');
    expect(fighter2.status).toBe('active');
  });
});
```

### 6.2 Integration Tests
- **Scenario 1**: 13 tournament fighters, 1 bye fighter
  - Expected: 2 bye-pairing matches, 1 regular bye fight, 5 regular matches
  - Verify: All 13 fighters advance to next round
  
- **Scenario 2**: 14 tournament fighters, 0 bye fighters
  - Expected: 2 bye-pairing matches, 6 regular matches
  - Verify: All 14 fighters advance appropriately
  
- **Scenario 3**: 11 tournament fighters, 3 bye fighters
  - Expected: 2 bye-pairing matches, 3 regular bye fights, 3 regular matches
  - Verify: Correct progression to Sweet 16

### 6.3 Edge Cases
- Odd number of fighters requiring bye-pairing
- All fighters need byes (no regular matches)
- Bye-pairing in precedence-based strategy (highest seeds paired)
- Bye-pairing in challenge-based strategy

---

## 7. Documentation Updates

### 7.1 Files to Update
- [`REQUIREMENTS.md`](REQUIREMENTS.md) - Add bye-pairing requirements
- [`TOURNAMENT_FLOW.md`](TOURNAMENT_FLOW.md) - Update pairing flow diagrams
- [`DATABASE_SCHEMA.md`](DATABASE_SCHEMA.md) - Document schema changes
- [`ARCHITECTURE.md`](ARCHITECTURE.md) - Update service methods
- API documentation - Add new endpoints and response formats

### 7.2 New Documentation
- User guide for bye-pairing scenarios
- Admin guide for managing bye fighter shortages
- Troubleshooting guide for bye-pairing issues

---

## 8. Migration Strategy

### 8.1 Database Migration
```sql
-- Migration: Add bye-pairing support
-- Version: 1.1.0
-- Date: 2026-02-23

BEGIN;

-- Add new column
ALTER TABLE matches 
ADD COLUMN is_bye_pairing BOOLEAN NOT NULL DEFAULT false;

-- Update constraint
ALTER TABLE matches DROP CONSTRAINT IF EXISTS valid_bye_fight;

ALTER TABLE matches ADD CONSTRAINT valid_bye_fight CHECK (
    (is_bye_fight = false AND bye_fighter_id IS NULL AND is_bye_pairing = false) OR
    (is_bye_fight = true AND bye_fighter_id IS NOT NULL AND is_bye_pairing = false) OR
    (is_bye_fight = true AND bye_fighter_id IS NULL AND is_bye_pairing = true)
);

-- Add index for performance
CREATE INDEX idx_matches_bye_pairing ON matches(tournament_id, is_bye_pairing) 
WHERE is_bye_pairing = true;

-- Add comment
COMMENT ON COLUMN matches.is_bye_pairing IS 
'True when two tournament fighters are paired in a bye scenario where both advance';

COMMIT;
```

### 8.2 Rollback Plan
```sql
BEGIN;

-- Remove index
DROP INDEX IF EXISTS idx_matches_bye_pairing;

-- Restore old constraint
ALTER TABLE matches DROP CONSTRAINT IF EXISTS valid_bye_fight;

ALTER TABLE matches ADD CONSTRAINT valid_bye_fight CHECK (
    (is_bye_fight = false AND bye_fighter_id IS NULL) OR
    (is_bye_fight = true AND bye_fighter_id IS NOT NULL)
);

-- Remove column
ALTER TABLE matches DROP COLUMN IF EXISTS is_bye_pairing;

COMMIT;
```

---

## 9. Implementation Checklist

- [ ] Update database schema with `is_bye_pairing` column
- [ ] Implement `detectByeFighterShortage()` method
- [ ] Implement `createByePairings()` method
- [ ] Update `generateInitialPairings()` to handle bye-pairing
- [ ] Modify `createMatch()` to support bye-pairing
- [ ] Update `recordResult()` to handle dual advancement
- [ ] Modify `advanceFighter()` for bye-pairing logic
- [ ] Create new API endpoint for bye shortage detection
- [ ] Update match creation API response
- [ ] Add validation rules for bye-pairing
- [ ] Update bracket visualization for bye-pairing
- [ ] Add admin dashboard warnings
- [ ] Update match result form UI
- [ ] Write unit tests for bye-pairing logic
- [ ] Write integration tests for complete scenarios
- [ ] Test edge cases
- [ ] Update all documentation
- [ ] Create migration scripts
- [ ] Perform UAT with stakeholders

---

## 10. Success Criteria

- [ ] System correctly detects bye fighter shortage
- [ ] Bye-pairing matches are created automatically
- [ ] Both fighters in bye-pairing receive wins
- [ ] Both fighters in bye-pairing advance to next round
- [ ] Bye-pairing matches are visually distinguished
- [ ] All test scenarios pass
- [ ] Documentation is complete and accurate
- [ ] No regression in existing bye fight functionality

---

**Document End**