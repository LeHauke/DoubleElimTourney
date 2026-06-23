# SCA Heavy Combat Double Elimination Tournament System
## Requirements Document

**Version:** 2.0
**Date:** 2026-02-23
**Project Type:** Web Application with Real-time Updates
**Enhancement:** 128 Fighter Support with Dynamic Bracket Sizing

---

## 1. Executive Summary

This document outlines the requirements for a web-based double elimination tournament management system designed specifically for SCA (Society for Creative Anachronism) heavy combat tournaments. The system will manage fighter registration, bracket generation with multiple pairing strategies, real-time match scoring, and complete double elimination bracket progression.

**Enhanced Capability:** The system supports tournaments from 2 to 128 fighters with automatic bracket sizing (16, 32, 64, or 128 fighter brackets), providing flexibility for events of all sizes from local competitions to major championships.

---

## 2. Functional Requirements

### 2.1 Fighter Registration

**FR-1.1:** The system shall allow administrators to register fighters for a tournament.

**FR-1.2:** Each fighter registration shall capture:
- Fighter name (required)
- Fighter ID (auto-generated, unique identifier)
- Fighter type (required, either "tournament" or "bye")
- Ranking/Precedence (optional, numeric value for precedence-based pairing)
- Chivalry status (required, boolean indicating if fighter is Chivalry)
- Notes (optional, free-text field for special considerations)

**FR-1.3:** The system shall distinguish between two types of fighters:
- Tournament fighters: Compete to progress through the bracket and win the tournament
- Bye fighters: Designated opponents who provide combat experience but do not advance

**FR-1.4:** Bye fighters shall have the following characteristics:
- Can be registered like regular fighters
- Participate in actual matches
- Do not advance regardless of match outcome
- Provide combat experience for tournament fighters
- Are not counted toward the Sweet 16 progression

**FR-1.5:** The system shall support registration of 2 to 128 tournament fighters.

**FR-1.5.1:** The system shall automatically determine the optimal bracket size based on fighter count:
- 2-16 fighters → 16-fighter bracket
- 17-32 fighters → 32-fighter bracket
- 33-64 fighters → 64-fighter bracket
- 65-128 fighters → 128-fighter bracket

**FR-1.6:** The system shall support registration of bye fighters as needed for bracket balancing.

**FR-1.7:** The system shall display a list of all registered fighters with their details, clearly indicating fighter type.

**FR-1.8:** The system shall allow editing and removal of fighter registrations before tournament start.

### 2.2 Initial Round Pairing Strategies

**FR-2.1:** The system shall support three distinct pairing methods for the initial round:

#### 2.2.1 Random Pairing
- **FR-2.1.1:** Fighters shall be randomly paired for the first round
- **FR-2.1.2:** The random pairing algorithm shall ensure no fighter is paired with themselves
- **FR-2.1.3:** The system shall provide a "re-randomize" option before tournament start

#### 2.2.2 Precedence-Based Pairing
- **FR-2.2.1:** Fighters shall be paired based on manual seeding/ranking
- **FR-2.2.2:** Higher-seeded fighters shall be paired with lower-seeded fighters (e.g., seed 1 vs seed N, seed 2 vs seed N-1)
- **FR-2.2.3:** The system shall allow administrators to manually adjust seeding order
- **FR-2.2.4:** Unseeded fighters shall be treated as lowest precedence

#### 2.2.3 Challenge-Based Pairing
- **FR-2.3.1:** Fighters shall be able to select their opponents for the first round
- **FR-2.3.2:** The system shall track which fighters have been challenged
- **FR-2.3.3:** The system shall prevent duplicate challenges (one fighter challenging multiple opponents)
- **FR-2.3.4:** Unchallenged fighters shall be paired randomly or by precedence
- **FR-2.3.5:** The system shall provide a challenge selection interface for fighters or administrators

#### 2.2.4 Pairing Adjustment (Drag-and-Drop)
- **FR-2.4.1:** After any initial bracket is generated (and before the tournament is started), the system shall display the generated pairings in an editable pairing list.
- **FR-2.4.2:** Administrators shall be able to manually adjust any pairing by dragging a fighter card from one match slot and dropping it onto a fighter card in a different match slot, swapping the two fighters' positions.
- **FR-2.4.3:** A valid drop target is any match slot that is not already occupied by the same fighter being dragged.
- **FR-2.4.4:** Swapping shall update both affected pairings atomically — no fighter shall appear in two pairings or in zero pairings after a swap.
- **FR-2.4.5:** The system shall prevent a swap that would result in a fighter being paired against themselves.
- **FR-2.4.6:** After a drag-and-drop swap, the system shall re-evaluate and visually flag any pairing that introduces a rematch (two fighters who have previously met in the current tournament).
- **FR-2.4.7:** Bye-type slots (matches involving a designated bye fighter) shall be valid drop targets, allowing an administrator to redirect which tournament fighter receives a bye fight.
- **FR-2.4.8:** The adjustment interface shall provide an Undo (single-level) action to revert the most recent swap.
- **FR-2.4.9:** The adjustment interface shall provide a "Reset to Generated" action to restore the original algorithmically-generated pairing.
- **FR-2.4.10:** Pairing adjustments shall not be possible once the tournament has been started (i.e., once any match result has been recorded).
- **FR-2.4.11:** The interface shall provide keyboard-accessible alternatives to drag-and-drop for accessibility compliance (e.g., select fighter → select swap target via button or keyboard shortcut).

**FR-2.4:** The administrator shall select one pairing method before generating the initial bracket, and may manually adjust the generated pairings before starting the tournament.

### 2.3 Bye System and Bracket Balancing

**FR-3.1:** The system shall automatically calculate the number of bye fights needed to reach the target bracket size (16, 32, 64, or 128 fighters).

**FR-3.1.1:** Bracket size determination:
- For 2-16 fighters: Target = 16 (requires 0-14 byes)
- For 17-32 fighters: Target = 32 (requires 0-15 byes)
- For 33-64 fighters: Target = 64 (requires 0-31 byes)
- For 65-128 fighters: Target = 128 (requires 0-63 byes)

**FR-3.2:** Bye fights are actual matches against designated bye fighters who do not progress through the tournament.

**FR-3.3:** The bye fighter system shall work as follows:
- Bye fighters are designated opponents who participate in matches but do not advance
- Tournament fighters paired with bye fighters automatically win, regardless of actual fight outcome
- Bye fighters provide combat experience but do not affect bracket progression
- The system shall track which fighters are designated as "bye fighters"

**FR-3.4:** The bye distribution algorithm shall:
- Calculate bye fights needed: target_size - (number of tournament fighters)
- Distribute bye fights across multiple rounds as needed for large tournaments
- For precedence-based pairing, assign bye fights to highest-seeded tournament fighters
- For random/challenge pairing, distribute bye fights randomly or to specific tournament fighters
- Support up to 128 starting fighters (requiring 0-63 bye fights for 128 bracket)
- Efficiently distribute large numbers of byes across early rounds

**FR-3.5:** When there are insufficient designated bye fighters, the system shall support bye-pairing:
- Detect when the number of available bye fighters is less than the number of byes needed
- Automatically pair two tournament fighters who would have received byes
- Both fighters in a bye-pairing match shall compete in an actual match
- Both fighters shall advance to the next round regardless of the match outcome
- Both fighters shall receive a win in their statistics
- The actual match outcome shall be recorded for reference purposes
- Bye-pairing matches shall be clearly marked and distinguished from regular matches

**FR-3.6:** Bye fights may span multiple rounds:
- If many bye fights are needed, they may extend into multiple early rounds
- The system shall manage bye fight distribution across rounds to reach the target bracket size
- Tournament fighters advance automatically from bye fights
- Bye-pairing matches follow the same round distribution rules
- For large tournaments (64-128 fighters), byes may be distributed across 2-3 initial rounds

**FR-3.7:** The system shall ensure the correct number of tournament fighters reach the main bracket rounds based on bracket size.

**FR-3.8:** Tournament progression stages by bracket size:

**16-Fighter Bracket:**
- Sweet 16 (16 fighters) → Elite 8 (8) → Semi-Finals (4) → Finals (2)

**32-Fighter Bracket:**
- Round of 32 (32 fighters) → Sweet 16 (16) → Elite 8 (8) → Semi-Finals (4) → Finals (2)

**64-Fighter Bracket:**
- Round of 64 (64 fighters) → Round of 32 (32) → Sweet 16 (16) → Elite 8 (8) → Semi-Finals (4) → Finals (2)

**128-Fighter Bracket:**
- Round of 128 (128 fighters) → Round of 64 (64) → Round of 32 (32) → Sweet 16 (16) → Elite 8 (8) → Semi-Finals (4) → Finals (2)

### 2.4 Double Elimination Bracket Structure

**FR-4.1:** The system shall maintain two separate brackets:
- Winner's Bracket (upper bracket)
- Loser's Bracket (lower bracket)

**FR-4.2:** Winner's Bracket Structure varies by bracket size:

**16-Fighter Bracket (4 rounds):**
- Round 1: Sweet 16 - 16 fighters compete (8 matches)
- Round 2: Elite 8 - 8 fighters compete (4 matches)
- Round 3: Semi-Finals - 4 fighters compete (2 matches)
- Round 4: Finals - 2 fighters compete (1 match)

**32-Fighter Bracket (5 rounds):**
- Round 1: Round of 32 - 32 fighters compete (16 matches)
- Round 2: Sweet 16 - 16 fighters compete (8 matches)
- Round 3: Elite 8 - 8 fighters compete (4 matches)
- Round 4: Semi-Finals - 4 fighters compete (2 matches)
- Round 5: Finals - 2 fighters compete (1 match)

**64-Fighter Bracket (6 rounds):**
- Round 1: Round of 64 - 64 fighters compete (32 matches)
- Round 2: Round of 32 - 32 fighters compete (16 matches)
- Round 3: Sweet 16 - 16 fighters compete (8 matches)
- Round 4: Elite 8 - 8 fighters compete (4 matches)
- Round 5: Semi-Finals - 4 fighters compete (2 matches)
- Round 6: Finals - 2 fighters compete (1 match)

**128-Fighter Bracket (7 rounds):**
- Round 1: Round of 128 - 128 fighters compete (64 matches)
- Round 2: Round of 64 - 64 fighters compete (32 matches)
- Round 3: Round of 32 - 32 fighters compete (16 matches)
- Round 4: Sweet 16 - 16 fighters compete (8 matches)
- Round 5: Elite 8 - 8 fighters compete (4 matches)
- Round 6: Semi-Finals - 4 fighters compete (2 matches)
- Round 7: Finals - 2 fighters compete (1 match)

**Note:** Initial rounds may include bye fights to reach the target bracket size. Byes are distributed in early rounds before the main bracket progression begins.

**FR-4.3:** Winner's Bracket Rules:
- Winners advance to the next round in the winner's bracket
- Losers drop to the loser's bracket at the appropriate stage

**FR-4.4:** Loser's Bracket Structure varies by bracket size:

**16-Fighter Bracket:** 7 loser's bracket rounds
**32-Fighter Bracket:** 9 loser's bracket rounds
**64-Fighter Bracket:** 11 loser's bracket rounds
**128-Fighter Bracket:** 13 loser's bracket rounds

**Loser's Bracket Rules:**
- Winners advance to the next round in the loser's bracket
- Losers are eliminated from the tournament (second loss)
- The loser's bracket runs parallel to the winner's bracket
- Losers from winner's bracket enter loser's bracket at corresponding stages
- Loser's bracket has approximately 2n-1 rounds where n is the number of winner's bracket rounds

**FR-4.5:** Semi-Finals Stage Complexity:
- At the semi-finals stage, matches may include:
  - Winner's bracket semi-finals (2 matches)
  - Loser's bracket matches running concurrently
  - Mixed pairings where winner's bracket losers face loser's bracket winners
- The system shall handle the complexity of multiple bracket interactions at this stage

**FR-4.6:** The system shall track the round number separately for each bracket.

**FR-4.7:** Grand Finals:
- The winner's bracket champion faces the loser's bracket champion
- If the loser's bracket champion wins, a second grand final match is required (bracket reset)
- The winner of the final match is the tournament champion

### 2.5 Pairing Logic for Subsequent Rounds

**FR-5.1:** The system shall track all previous matchups within the current tournament.

**FR-5.2:** When pairing fighters for subsequent rounds, the system shall:
- Prioritize pairing fighters who have not faced each other
- Only allow rematches when mathematically necessary (typically in final rounds)
- Maintain bracket integrity (position-based pairing)

**FR-5.3:** For winner's bracket subsequent rounds:
- Pair winners from adjacent matches in the previous round
- Follow standard single-elimination bracket structure

**FR-5.4:** For loser's bracket subsequent rounds:
- Alternate between receiving new losers from winner's bracket and advancing existing loser's bracket fighters
- Maintain proper bracket flow to ensure correct number of rounds

**FR-5.5:** The system shall provide visual indication when a rematch is unavoidable.

### 2.6 Match Management and Scoring

**FR-6.1:** The system shall display current active matches for each round.

**FR-6.2:** For each match, the system shall:
- Display both fighter names
- Show match number and round
- Indicate which bracket (winner's or loser's)
- Provide interface to record match result

**FR-6.3:** Match results shall include:
- Winner selection (required)
- Match notes (optional)
- Timestamp of result entry
- Indication if match was a bye fight

**FR-6.4:** For bye fights, the system shall:
- Automatically designate the tournament fighter as the winner
- Record the actual fight outcome for reference
- Ensure the bye fighter does not advance
- Mark the match as a bye fight in the system

**FR-6.5:** The system shall prevent advancing to the next round until all current round matches are completed.

**FR-6.6:** The system shall allow editing of match results before the next round begins.

### 2.7 Real-time Updates

**FR-7.1:** The system shall update the bracket display in real-time as match results are entered.

**FR-7.2:** Multiple users viewing the bracket shall see synchronized updates.

**FR-7.3:** The system shall display current match status (pending, in progress, completed).

**FR-7.4:** Real-time updates shall include:
- Match results
- Bracket progression
- Current round status
- Fighter advancement

### 2.8 Tournament Progression and Completion

**FR-8.1:** The system shall automatically generate the next round of matches when all current matches are complete.

**FR-8.2:** The system shall track tournament progress:
- Current round in winner's bracket
- Current round in loser's bracket
- Number of fighters remaining
- Number of fighters eliminated

**FR-8.3:** The system shall identify when the tournament reaches the grand finals.

**FR-8.4:** Upon tournament completion, the system shall:
- Display the tournament champion
- Show final bracket standings
- Provide tournament summary statistics

### 2.9 Bracket Visualization

**FR-9.1:** The system shall display a visual representation of both brackets with adaptive rendering based on tournament size.

**FR-9.2:** The bracket display shall show:
- All matches with fighter names
- Match results (winner highlighted)
- Current active matches
- Bye assignments
- Bracket progression lines

**FR-9.3:** Bracket visualization modes by tournament size:
- **Small (≤32 fighters):** Full bracket view with animations and detailed match cards
- **Medium (33-64 fighters):** Focused view showing active rounds with collapsible completed rounds
- **Large (65-128 fighters):** Compact view with minimap navigation and virtual scrolling
- **Mobile:** List view for all sizes with expandable match details

**FR-9.4:** The system shall support zooming and panning for large brackets.

**FR-9.5:** The system shall provide a printable bracket view optimized for each bracket size.

**FR-9.6:** The system shall provide a minimap overview for tournaments with 64+ fighters.

---

## 3. Non-Functional Requirements

### 3.1 Performance

**NFR-1.1:** The system shall generate initial brackets for up to 128 fighters within 2 seconds.

**NFR-1.2:** Bracket generation performance targets:
- 2-16 fighters: < 0.5 seconds
- 17-32 fighters: < 1 second
- 33-64 fighters: < 1.5 seconds
- 65-128 fighters: < 2 seconds

**NFR-1.3:** Real-time updates shall propagate to all clients within acceptable timeframes:
- Small tournaments (100 viewers): < 1 second
- Medium tournaments (150 viewers): < 1.5 seconds
- Large tournaments (200 viewers): < 2 seconds

**NFR-1.4:** The system shall support concurrent viewers based on tournament size:
- Small tournaments (≤32): 100+ concurrent viewers
- Medium tournaments (33-64): 150+ concurrent viewers
- Large tournaments (65-128): 200+ concurrent viewers

**Note:** Larger tournaments typically attract more spectators. The system must scale to handle increased viewer load for major championship events. Real-time update latency may increase slightly with viewer count due to WebSocket broadcast overhead, but shall remain within acceptable limits.

**NFR-1.5:** Page load time for bracket visualization:
- Small brackets: < 2 seconds
- Medium brackets: < 3 seconds
- Large brackets: < 4 seconds

**NFR-1.6:** The system shall use caching strategies to optimize performance for large brackets.

**NFR-1.7:** The system shall implement virtual scrolling for match lists exceeding 50 items.

### 3.2 Usability

**NFR-2.1:** The user interface shall be intuitive and require minimal training.

**NFR-2.2:** The system shall be responsive and work on desktop, tablet, and mobile devices.

**NFR-2.3:** The bracket visualization shall be clear and easy to follow.

**NFR-2.4:** The system shall provide helpful error messages and validation feedback.

### 3.3 Reliability

**NFR-3.1:** The system shall maintain data integrity throughout the tournament.

**NFR-3.2:** The system shall prevent data loss in case of network interruption.

**NFR-3.3:** The system shall validate all user inputs to prevent invalid tournament states.

### 3.4 Security

**NFR-4.1:** Only authorized administrators shall be able to modify tournament data.

**NFR-4.2:** The system shall support read-only access for spectators.

**NFR-4.3:** The system shall log all administrative actions for audit purposes.

### 3.5 Maintainability

**NFR-5.1:** The codebase shall follow modern web development best practices.

**NFR-5.2:** The system shall be modular and extensible for future enhancements.

**NFR-5.3:** The system shall include comprehensive documentation.

---

## 4. User Roles and Permissions

### 4.1 Administrator
- Register and manage fighters
- Select pairing strategy
- Generate brackets
- Record match results
- Edit tournament settings
- View all tournament data

### 4.2 Spectator (Read-only)
- View current bracket
- View match results
- View fighter information
- View tournament progress

---

## 5. System Constraints

**C-1:** The system shall focus on managing a single tournament at a time.

**C-2:** The system shall be web-based and accessible via modern browsers (Chrome, Firefox, Safari, Edge - latest 2 versions).

**C-3:** The system shall not require mobile app installation.

**C-4:** Fighter profiles shall be basic (name, seeding) without extensive historical data.

**C-5:** Match history tracking shall be limited to the current tournament only.

**C-6:** Maximum tournament size is limited to 128 fighters to ensure optimal performance and usability.

**C-7:** Browser memory requirements increase with tournament size:
- Small tournaments (≤32): Standard browser memory
- Medium tournaments (33-64): 2GB+ recommended
- Large tournaments (65-128): 4GB+ recommended

---

## 6. Assumptions and Dependencies

**A-1:** Administrators have basic computer literacy and web browser access.

**A-2:** Internet connectivity is available during tournament operation.

**A-3:** Match results are entered manually by administrators.

**A-4:** The system does not need to integrate with external tournament management systems.

**A-5:** SCA heavy combat follows standard double elimination tournament rules.

---

## 7. Future Enhancements (Out of Scope for v2.0)

- Multi-tournament support
- Historical fighter statistics across tournaments
- Automated scheduling with time slots
- Fighter self-registration portal
- Mobile native applications
- Integration with scoring devices
- Video replay integration
- Spectator betting/predictions
- Export to external tournament platforms
- Advanced analytics and reporting
- Support for tournaments larger than 128 fighters
- AI-powered bracket optimization
- Automated bracket balancing recommendations

---

## 8. Success Criteria

The system shall be considered successful when:

1. Administrators can register fighters and generate brackets using all three pairing methods
2. The double elimination bracket correctly manages winner's and loser's brackets
3. Byes are properly distributed to reach power-of-2 bracket sizes
4. The system prevents unnecessary rematches until final rounds
5. Real-time updates work reliably for all connected users
6. The tournament can progress from start to completion without manual intervention
7. The bracket visualization is clear and easy to understand
8. The system handles edge cases (odd numbers, byes, grand finals) correctly

---

## 9. Glossary

- **Bye:** A round where a fighter automatically advances without competing
- **Bye Fighter:** A designated opponent who participates in matches but does not advance through the tournament
- **Bye-Pairing:** A match between two tournament fighters where both advance regardless of outcome, used when bye fighters are insufficient
- **Double Elimination:** Tournament format where a fighter must lose twice to be eliminated
- **Grand Finals:** Final match between winner's bracket and loser's bracket champions
- **Precedence:** Priority or ranking used for initial pairing
- **Seeding:** Pre-tournament ranking of fighters
- **Winner's Bracket:** Upper bracket where undefeated fighters compete
- **Loser's Bracket:** Lower bracket where fighters with one loss compete
- **SCA:** Society for Creative Anachronism
- **Power of 2:** Numbers like 2, 4, 8, 16, 32, 64, 128 (2^n)

---

## 10. Acceptance Criteria

### Test Scenario 1: Random Pairing with Byes (Small Tournament)
- Register 13 fighters
- Select random pairing
- Verify 3 byes are assigned (to reach 16-fighter bracket)
- Verify bracket generates correctly with Sweet 16, Elite 8, Final 4, and Finals
- Complete tournament to grand finals

### Test Scenario 2: Precedence-Based Pairing (Medium Tournament)
- Register 47 fighters with seeding
- Select precedence pairing
- Verify 17 byes are assigned (to reach 64-fighter bracket)
- Verify highest seeds get byes
- Verify proper seed matchups
- Verify progression through all rounds to grand finals
- Complete tournament to grand finals

### Test Scenario 3: Challenge-Based Pairing
- Register 10 fighters
- Allow fighters to select opponents
- Verify 6 byes are assigned (to reach Sweet 16)
- Verify challenges are recorded
- Verify remaining fighters are paired appropriately
- Verify progression through Sweet 16, Elite 8, Final 4, and Finals
- Complete tournament to grand finals

### Test Scenario 4: Bye-Pairing with Insufficient Bye Fighters (Small Tournament)
- Register 13 tournament fighters
- Register only 1 bye fighter (need 3 byes total)
- Select random pairing
- Verify system detects shortage: 2 bye-pairing matches needed
- Verify 2 bye-pairing matches are created between tournament fighters
- Verify 1 regular bye fight is created with the available bye fighter
- Record results for bye-pairing matches
- Verify both fighters in each bye-pairing match receive wins
- Verify both fighters in each bye-pairing match advance to next round
- Verify bracket progresses correctly to 16-fighter bracket
- Complete tournament to grand finals

### Test Scenario 5: Large Tournament (128 Fighters)
- Register 83 tournament fighters
- Register sufficient bye fighters or use bye-pairing
- Select precedence pairing
- Verify 45 byes are assigned (to reach 128-fighter bracket)
- Verify bracket generates with 7 winner's rounds and 13 loser's rounds
- Verify performance meets requirements (< 2 second generation)
- Verify UI renders correctly with compact view and minimap
- Record match results across multiple rounds
- Verify real-time updates work efficiently
- Complete tournament to grand finals

### Test Scenario 6: Performance Testing
- Test bracket generation time for 16, 32, 64, and 128 fighter tournaments
- Verify all generation times meet performance requirements
- Test concurrent viewer support at each bracket size
- Verify page load times meet requirements
- Test virtual scrolling with 100+ matches
- Verify caching effectiveness for large brackets

### Test Scenario 7: Rematch Prevention
- Track all matchups throughout tournament
- Verify no rematches occur until mathematically necessary
- Verify system indicates when rematch is unavoidable

### Test Scenario 8: Real-time Updates
- Open bracket view in multiple browser windows
- Record match result in one window
- Verify all windows update within 1 second
- Verify bracket progression is synchronized

### Test Scenario 9: Semi-Finals Complexity
- Progress tournament to semi-finals stage
- Verify correct handling of winner's bracket semi-finals
- Verify correct handling of loser's bracket matches at same stage
- Verify proper interaction between brackets
- Complete to grand finals

---

**Document End**