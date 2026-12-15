# Phase 3: Tournament Logic (Weeks 9-11)
## Development Plan - Implementation Guide

**Duration:** 3 weeks | **Effort:** 6-9 person-weeks

[← Back to Main Plan](DEVELOPMENT_PLAN.md) | [Previous: Phase 2](DEVELOPMENT_PLAN_PHASE2.md) | [Next: Phase 4 →](DEVELOPMENT_PLAN_PHASE4.md)

---

## Overview

Implement match management, double elimination logic, and rematch prevention.

**Key Deliverables:**
- ✅ Match management with result recording
- ✅ Double elimination bracket flow
- ✅ Grand Finals with bracket reset
- ✅ Rematch prevention algorithm
- ✅ >85% test coverage

---

## Week 9: Match Management

### Match Service Implementation

**Tasks:**
- [ ] Create MatchService with CRUD operations
- [ ] Implement match result recording
- [ ] Handle bye fights (tournament fighter auto-advances)
- [ ] Handle bye-pairing (both fighters advance)
- [ ] Update fighter statistics (wins/losses)
- [ ] Create match history tracking
- [ ] Implement match status management

**Key Methods:**
```typescript
class MatchService {
  createMatch(data: MatchInput)
  recordResult(matchId, winnerId, notes)
  getMatch(matchId)
  getActiveMatches(tournamentId)
  getMatchHistory(tournamentId)
  validateMatchResult(matchId, winnerId)
}
```

**Match Result Logic:**
- Regular match: Winner advances, loser drops to loser's bracket or eliminated
- Bye fight: Tournament fighter advances, bye fighter doesn't progress
- Bye-pairing: BOTH fighters advance with wins

**Testing:**
- [ ] Test regular match results
- [ ] Test bye fight logic
- [ ] Test bye-pairing logic (both advance)
- [ ] Test validation
- [ ] >80% coverage

---

## Weeks 10-11: Double Elimination Logic

### Winner's Bracket Logic

**Tasks:**
- [ ] Implement winner advancement to next round
- [ ] Create loser drop-down to loser's bracket
- [ ] Calculate loser's bracket entry point
- [ ] Handle round progression
- [ ] Manage stage transitions (Sweet 16 → Elite 8 → Semi-Finals → Finals)

### Loser's Bracket Logic

**Tasks:**
- [ ] Implement loser bracket entry points
- [ ] Create loser advancement logic
- [ ] Build elimination logic (2 losses = out)
- [ ] Handle loser bracket rounds
- [ ] Alternate new losers with existing losers

### Grand Finals

**Tasks:**
- [ ] Match winner's champion vs loser's champion
- [ ] Implement bracket reset if loser's champion wins
- [ ] Create second grand final match after reset
- [ ] Determine tournament champion
- [ ] Update tournament status to COMPLETED

**Grand Finals Scenarios:**
1. Winner's champion wins → Champion declared
2. Loser's champion wins → Bracket reset, second match required

### Round Management

**Tasks:**
- [ ] Detect round completion (all matches finished)
- [ ] Generate next round matches
- [ ] Pair fighters correctly
- [ ] Apply rematch prevention
- [ ] Validate bracket integrity

**Key Service:**
```typescript
class TournamentService {
  advanceRound(tournamentId)
  handleWinnerAdvancement(matchId, winnerId)
  handleLoserDropdown(matchId, loserId)
  createGrandFinals(tournamentId)
  handleBracketReset(tournamentId)
  determineTournamentComplete(tournamentId)
  declareChampion(tournamentId, championId)
}
```

---

## Week 11: Rematch Prevention

### Implementation

**Tasks:**
- [ ] Record all matchups in match_history table
- [ ] Implement rematch detection query
- [ ] Build pairing algorithm with rematch prevention
- [ ] Detect when rematch is mathematically necessary
- [ ] Add visual indicators for necessary rematches
- [ ] Optimize pairing selection

**Key Methods:**
```typescript
class RematchService {
  recordMatchup(tournamentId, fighter1Id, fighter2Id, matchId)
  hasMatchHistory(tournamentId, fighter1Id, fighter2Id)
  findNonRematchOpponent(fighterId, availableFighters, tournamentId)
  isRematchNecessary(fighter1Id, fighter2Id, tournamentId)
  optimizePairings(fighters, tournamentId)
}
```

**Algorithm:**
1. Check match history before pairing
2. Find opponents who haven't faced each other
3. Only allow rematches when no other option exists
4. Flag necessary rematches for admin awareness

**Testing:**
- [ ] Test rematch detection
- [ ] Test prevention algorithm
- [ ] Test necessity detection
- [ ] Test in small tournaments (high rematch probability)
- [ ] Test in grand finals scenarios
- [ ] >85% coverage

---

## Phase 3 Completion Checklist

### Match Management
- [ ] Match creation working
- [ ] Result recording working
- [ ] Bye fight logic correct
- [ ] Bye-pairing logic correct (both advance)
- [ ] Statistics updated correctly
- [ ] Match history tracked
- [ ] Tests passing (>80%)

### Double Elimination
- [ ] Winner advancement working
- [ ] Loser drop-down working
- [ ] Loser bracket progression correct
- [ ] Grand Finals working
- [ ] Bracket reset working
- [ ] Champion determination correct
- [ ] Tests passing (>85%)

### Rematch Prevention
- [ ] Match history recording
- [ ] Rematch detection working
- [ ] Prevention algorithm effective
- [ ] Necessary rematches flagged
- [ ] Tests passing (>85%)

### Integration
- [ ] Complete tournament flow works
- [ ] All bracket sizes tested
- [ ] Edge cases handled
- [ ] Performance acceptable
- [ ] Documentation complete

---

## Success Metrics

- ✅ Complete tournament lifecycle functional
- ✅ Double elimination rules correct
- ✅ Rematch prevention effective
- ✅ >85% test coverage
- ✅ Zero critical bugs

---

[← Back to Main Plan](DEVELOPMENT_PLAN.md) | [Next: Phase 4 →](DEVELOPMENT_PLAN_PHASE4.md)