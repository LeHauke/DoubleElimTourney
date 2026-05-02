# Phase 2: Core Features (Weeks 4-8)
## Development Plan - Implementation Guide

**Duration:** 5 weeks | **Effort:** 10-15 person-weeks

[← Back to Main Plan](DEVELOPMENT_PLAN.md) | [Previous: Phase 1](DEVELOPMENT_PLAN_PHASE1.md) | [Next: Phase 3 →](DEVELOPMENT_PLAN_PHASE3.md)

---

## Overview

Implement fighter management, all three pairing strategies, and bracket generation for all tournament sizes (16/32/64/128 fighters).

**Key Deliverables:**
- ✅ Fighter CRUD with validation
- ✅ Random, Precedence, Challenge pairing strategies
- ✅ Bye distribution (all bracket sizes)
- ✅ Bye-pairing feature
- ✅ Bracket generation (16/32/64/128)
- ✅ >80% test coverage

---

## Week 4: Fighter Management

### Implementation Tasks

**Fighter Service** (`src/services/fighter.service.ts`)
- [ ] Create FighterRepository with CRUD operations
- [ ] Implement FighterService with business logic
- [ ] Add validation (unique names, rankings, tournament status)
- [ ] Implement seeding/ranking management
- [ ] Handle fighter types (tournament/bye)

**API Endpoints**
```
POST   /api/tournaments/:tournamentId/fighters
GET    /api/tournaments/:tournamentId/fighters
GET    /api/tournaments/:tournamentId/fighters/:id
PUT    /api/tournaments/:tournamentId/fighters/:id
DELETE /api/tournaments/:tournamentId/fighters/:id
PUT    /api/tournaments/:tournamentId/fighters/:id/seeding
```

**Testing**
- [ ] Unit tests for FighterService (>80% coverage)
- [ ] Integration tests for API endpoints
- [ ] Test validation rules
- [ ] Test edge cases

**Deliverables:** Complete fighter management system with tests

---

## Weeks 5-6: Pairing Algorithms

### Random Pairing
- [ ] Implement Fisher-Yates shuffle
- [ ] Create random pairing logic
- [ ] Add random bye distribution
- [ ] Test randomness

### Precedence-Based Pairing
- [ ] Implement ranking sort
- [ ] Create high-vs-low pairing (seed 1 vs seed N)
- [ ] Distribute byes to top seeds
- [ ] Test with various rankings

### Challenge-Based Pairing
- [ ] Implement challenge validation
- [ ] Create challenge-based pairing
- [ ] Auto-pair unchallenged fighters
- [ ] Test edge cases

### Bye Distribution
- [ ] Calculate target bracket size (16/32/64/128)
- [ ] Calculate byes needed
- [ ] Distribute across multiple rounds (large tournaments)
- [ ] Test all bracket sizes

### Bye-Pairing Feature
- [ ] Detect bye fighter shortage
- [ ] Create bye-pairing matches (both advance)
- [ ] Create regular bye fights
- [ ] Test all scenarios from BYE_PAIRING_FEATURE.md

**Key Classes:**
- `RandomPairingService`
- `PrecedencePairingService`
- `ChallengePairingService`
- `ByeDistributionService`
- `ByePairingService`
- `PairingService` (main coordinator)

**Deliverables:** All pairing strategies with >85% test coverage

---

## Weeks 7-8: Bracket Generation

### Bracket Service Implementation

**Tasks:**
- [ ] Create Match model and repository
- [ ] Implement BracketService
- [ ] Generate initial bracket from pairings
- [ ] Create winner's bracket structure
- [ ] Create loser's bracket structure
- [ ] Calculate bracket positions
- [ ] Handle all bracket sizes (16/32/64/128)

**Bracket Structures:**

**16-Fighter Bracket:**
- Winner's: 4 rounds (Sweet 16 → Elite 8 → Semi-Finals → Finals)
- Loser's: 7 rounds

**32-Fighter Bracket:**
- Winner's: 5 rounds (Round of 32 → Sweet 16 → Elite 8 → Semi-Finals → Finals)
- Loser's: 9 rounds

**64-Fighter Bracket:**
- Winner's: 6 rounds
- Loser's: 11 rounds

**128-Fighter Bracket:**
- Winner's: 7 rounds
- Loser's: 13 rounds

**Key Methods:**
```typescript
class BracketService {
  initializeBracket(fighters, pairings, bracketSize)
  getWinnersBracket(tournamentId)
  getLosersBracket(tournamentId)
  calculateTotalRounds(bracketSize)
  getBracketStages(bracketSize)
  validateBracket(tournamentId)
}
```

**Testing:**
- [ ] Test bracket generation for all sizes
- [ ] Test match tree structure
- [ ] Test bracket validation
- [ ] Performance test with 128 fighters
- [ ] >80% test coverage

**Deliverables:** Complete bracket generation for all sizes

---

## Phase 2 Completion Checklist

### Fighter Management
- [ ] CRUD operations working
- [ ] Validation enforced
- [ ] Seeding management functional
- [ ] API documented
- [ ] Tests passing (>80%)

### Pairing Strategies
- [ ] Random pairing implemented
- [ ] Precedence pairing implemented
- [ ] Challenge pairing implemented
- [ ] Bye distribution working for all sizes
- [ ] Bye-pairing feature working
- [ ] Tests passing (>85%)

### Bracket Generation
- [ ] 16-fighter brackets generate correctly
- [ ] 32-fighter brackets generate correctly
- [ ] 64-fighter brackets generate correctly
- [ ] 128-fighter brackets generate correctly
- [ ] Winner's and loser's brackets correct
- [ ] Tests passing (>80%)

### Overall
- [ ] All APIs documented in Swagger
- [ ] Integration tests passing
- [ ] Performance acceptable (<2s for 128 fighters)
- [ ] Code reviewed
- [ ] Documentation updated

---

## Success Metrics

- ✅ All three pairing strategies functional
- ✅ Bracket generation <2s for 128 fighters
- ✅ >80% test coverage
- ✅ All API endpoints documented
- ✅ Zero critical bugs

---

[← Back to Main Plan](DEVELOPMENT_PLAN.md) | [Next: Phase 3 →](DEVELOPMENT_PLAN_PHASE3.md)