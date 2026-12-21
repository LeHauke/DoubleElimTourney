# SCA Heavy Combat Double Elimination Tournament System
## Requirements Document

**Version:** 2.5
**Date:** 2026-12-21
**Project Type:** Locally hosted web application (laptop server) with real-time updates
**Enhancement:** 128 Fighter Support with Dynamic Bracket Sizing; v2.1 adds manual (Crown's choice) pairing, clarified bye rules, corrected loser's bracket round counts, and local deployment; v2.2 adds qualifying round robin pools for fields of more than 128; v2.3 clarifies bye win credit, finite pool tiebreaks, round generation, finalization acknowledgements, versioned concurrency, and HTTPS; v2.4 makes the Grand Finals reset mandatory (the final continues until one finalist has 2 losses) and forbids tied bouts (a double kill is re-run until a winner and loser are declared); v2.5 removes bye-pairing between two tournament fighters (registered bye fighters are still paired against bye recipients and are reusable), credits a win for every pass (bye or single-entrant advancement), clarifies that draft pairings are provisional until finalized, and states that un-finalizing round 1 returns the tournament to setup; it also starts a round's In Progress status at finalization, returns a round to Draft on un-finalize before any result, permits a rematch only when no alternative exists (typically final rounds), requires the minimap at 64+ fighters, and makes Chivalry status display-only

---

## 1. Executive Summary

This document outlines the requirements for a web-based double elimination tournament management system designed specifically for SCA (Society for Creative Anachronism) heavy combat tournaments. The system will manage fighter registration, bracket generation with multiple pairing strategies, real-time match scoring, and complete double elimination bracket progression.

**Enhanced Capability:** The system supports tournaments from 8 to 256 fighters (up to 384 on request) with automatic bracket sizing (16, 32, 64, or 128 fighter brackets). Fields of more than 128 first fight qualifying round robin pools that cut the field to exactly 128, providing flexibility for events of all sizes from local competitions to major championships.

---

## 2. Functional Requirements

### 2.1 Fighter Registration

**FR-1.1:** The system shall allow administrators to register fighters for a tournament.

**FR-1.2:** Each fighter registration shall capture:
- Fighter name (required)
- Fighter ID (auto-generated, unique identifier)
- Fighter type (required, either "tournament" or "bye")
- Ranking/Precedence (optional, numeric value for precedence-based pairing)
- Chivalry status (required, boolean indicating if fighter is Chivalry; display only — no pairing, seeding, bye, scoring, or standings rule uses it)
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

**FR-1.5:** The system shall support registration of 8 to 256 tournament fighters by default (adjustable up to 384, see FR-10.2). The minimum bracket is 16 fighters; 8 tournament fighters is the smallest field for which no first-round match can be bye-versus-bye. Smaller fields should use a different tournament format, which is out of scope. The main double elimination bracket holds at most 128 fighters; a field of more than 128 first runs the qualifying pool stage (Section 2.3.1).

**FR-1.5.1:** The system shall automatically determine the optimal bracket size based on fighter count:
- 8-16 fighters → 16-fighter bracket
- 17-32 fighters → 32-fighter bracket
- 33-64 fighters → 64-fighter bracket
- 65-128 fighters → 128-fighter bracket
- 129 or more fighters → qualifying pools first (Section 2.3.1), then a 128-fighter bracket with no byes

**FR-1.6:** The system shall support registration of bye fighters as needed for bracket balancing.

**FR-1.7:** The system shall display a list of all registered fighters with their details, clearly indicating fighter type.

**FR-1.8:** The system shall allow editing and removal of fighter registrations until round 1 is finalized (or, for a tournament with qualifying pools, until the pools are finalized, FR-10.4). Un-finalizing round 1 before any result is recorded unlocks them again (FR-6.10).

### 2.2 Initial Round Pairing Strategies

**FR-2.1:** The system shall support four distinct pairing methods for the initial round (random, precedence-based, challenge-in, and manual):

#### 2.2.1 Random Pairing
- **FR-2.1.1:** Fighters shall be randomly paired for the first round
- **FR-2.1.2:** The random pairing algorithm shall ensure no fighter is paired with themselves
- **FR-2.1.3:** The system shall provide a "re-randomize" option before tournament start

#### 2.2.2 Precedence-Based Pairing
- **FR-2.2.1:** Fighters shall be paired based on manual seeding/ranking
- **FR-2.2.2:** Higher-seeded fighters shall be paired with lower-seeded fighters (e.g., seed 1 vs seed N, seed 2 vs seed N-1)
- **FR-2.2.3:** The system shall allow administrators to manually adjust seeding order
- **FR-2.2.4:** Unseeded fighters shall be treated as lowest precedence

#### 2.2.3 Challenge-In Pairing
- **FR-2.3.1:** Fighters shall select their opponents for the first round in order of precedence, starting with the lowest-precedence fighter, each choosing from the top half of the precedence order (SCA Crown Tournament practice; exact selection pool to be confirmed with the Crown's rules). The MOL has final authority over the challenge phase and closes it once all challenges have been made and accepted. Any fighter not paired by an accepted challenge shall then be paired randomly. If an odd number of fighters remains after those random pairings, one fighter receives a bye.
- **FR-2.3.2:** The system shall show whose turn it is to choose and track which fighters have already been selected
- **FR-2.3.3:** The system shall prevent a fighter from being selected more than once, and prevent a fighter who has been selected from choosing
- **FR-2.3.4:** Fighters left unpaired after the challenge phase shall be paired randomly. A bye is used only when an odd number of fighters remains, so that every fighter has a partner.
- **FR-2.3.5:** The administrator shall be able to enter the selections on the fighters' behalf through the challenge selection interface

#### 2.2.4 Pairing Adjustment (Drag-and-Drop)
- **FR-2.4.1:** After any initial bracket is generated (and before the round is finalized), the system shall display the generated pairings in an editable pairing list.
- **FR-2.4.2:** Administrators shall be able to manually adjust any pairing by dragging a fighter card from one match slot and dropping it onto a fighter card in a different match slot, swapping the two fighters' positions.
- **FR-2.4.3:** A valid drop target is any match slot that is not already occupied by the same fighter being dragged.
- **FR-2.4.4:** Swapping shall update both affected pairings atomically — no fighter shall appear in two pairings or in zero pairings after a swap.
- **FR-2.4.5:** The system shall prevent a swap that would result in a fighter being paired against themselves.
- **FR-2.4.6:** After a drag-and-drop swap, the system shall re-evaluate and visually flag any pairing that introduces a rematch (two fighters who have previously met in the current tournament).
- **FR-2.4.7:** Bye-type slots (a slot holding a designated bye fighter, or the empty slot of an unfought bye) shall be valid drop targets, allowing an administrator to redirect which tournament fighter receives a bye or to fill an empty slot. Bye fighters are non-entrants for advancement and scoring (FR-3.2). Placing a second tournament fighter in the empty slot of an unfought bye, or in place of a matched bye fighter, converts that match into a normal round 1 match: the winner advances and the loser drops to the loser's bracket (FR-3.5); the bye fighter, if any, is removed from the match
- **FR-2.4.8:** The adjustment interface shall provide an Undo (single-level) action to revert the most recent manual pairing change (swap or assignment), subject to the version check in FR-2.4.13 so it cannot overwrite a later change by another administrator
- **FR-2.4.9:** The adjustment interface shall provide a "Reset to Generated" action to restore the algorithmically-generated pairing snapshot that the server saved when the round was generated. Reset is disabled for a manual round built from an empty bracket with no generated snapshot.
- **FR-2.4.10:** Pairing adjustments shall be possible for any round only while the round is in Draft status. Once a round is finalized, its pairings are frozen; a finalized round with no results recorded may be un-finalized (FR-6.10).
- **FR-2.4.11:** The interface shall provide keyboard-accessible alternatives to drag-and-drop for accessibility compliance (e.g., select fighter → select swap target via button or keyboard shortcut).
- **FR-2.4.12:** Drag-and-drop shall work on touch devices (tablets) as well as with a mouse.
- **FR-2.4.13:** Pairing swaps, assignments, resets, undo, and pool membership swaps shall be version-checked. A request based on stale state shall be rejected and the client shall resynchronize before retrying.

**FR-2.4:** The administrator shall select one pairing method before generating the initial bracket, and may manually adjust the generated pairings until the round is finalized (FR-6.7 to FR-6.10).

#### 2.2.5 Manual Pairing (Crown's Choice)
- **FR-2.5.1:** The administrator shall be able to build the first-round pairings entirely by hand, either from an empty bracket or by starting from any generated pairing.
- **FR-2.5.2:** Fighters not yet assigned shall appear in an "Unassigned" list; the administrator drags fighters from this list into match slots (and between slots, per FR-2.4).
- **FR-2.5.3:** The system shall normally require every tournament fighter to occupy exactly one slot and every bye slot that is to be fought to hold a bye fighter, but any empty-slot or duplicate-fighter finding (other than an unfought bye's own empty slot, FR-3.3, or a pass, FR-4.8) shall be shown and explicitly acknowledged before finalization can proceed (FR-6.9). The acknowledgement is an explicit override recorded in the audit log.
- **FR-2.5.4:** Rematches are avoided by the automatic pairing and placement rules whenever an alternative exists (FR-5.2). Any rematch that is unavoidable or created manually, along with bye placements and precedence mismatches, shall be flagged as a warning.
- **FR-2.5.5:** Manual pairing shall use the same interface, validation, undo, and keyboard-accessible alternatives as pairing adjustment (FR-2.4.x).


### 2.3 Bye System and Bracket Balancing

**FR-3.1:** The system shall automatically calculate the number of bye fights needed to reach the target bracket size (16, 32, 64, or 128 fighters).

**FR-3.1.1:** Bracket size determination:
- For 8-16 fighters: Target = 16 (requires 0-8 byes)
- For 17-32 fighters: Target = 32 (requires 0-15 byes)
- For 33-64 fighters: Target = 64 (requires 0-31 byes)
- For 65-128 fighters: Target = 128 (requires 0-63 byes)

**FR-3.2:** A bye is always a pass for the tournament fighter. The fighter advances without a loss and is credited with a win in their statistics, whether the bye is fought or unfought, and regardless of the actual bout outcome. Every single-entrant advancement in either bracket is a pass and is credited the same way. Bye fighters are non-entrants: they never advance and receive no wins or losses.

**FR-3.3:** The bye fighter system shall work as follows:
- A fought bye is an actual bout against a designated bye fighter, held in the scheduled round so that the tournament fighter has no extra recovery time compared with other entrants
- The tournament fighter always advances from a fought bye, whatever the bout outcome; the outcome is recorded for reference only, and the tournament fighter is credited with a win and no loss
- A bye fighter may fight in several bye bouts in the same round; bye fighters are non-entrants and are not counted in scoring
- Bye fighters never advance and receive no wins or losses; they do not affect bracket progression or scoring
- An unfought bye (a plain pass with no bout) shall be supported for use when no bye fighter is registered or the administrator elects not to use one; the tournament fighter advances with a win and no loss
- The system shall track which fighters are designated as "bye fighters"

**FR-3.4:** The bye distribution algorithm shall:
- Calculate byes needed: target_size - (number of tournament fighters)
- Place fought byes and unfought byes in round 1 (see FR-3.6)
- For precedence-based pairing, assign byes to highest-seeded tournament fighters
- For random pairing, distribute byes randomly
- For manual pairing, byes go to the fighters the administrator assigns. Challenge-in pairs every entrant instead of assigning byes (FR-2.3.1); only an odd leftover receives a bye, and an under-filled bracket resolves as passes (FR-4.8).
- Support up to 128 starting fighters (requiring 0-63 byes for a 128 bracket)

**FR-3.5:** When no bye fighter is registered, or the administrator elects not to use one, every bye recipient receives an unfought bye (a single-entrant pass, FR-3.3):
- Bye fighters are reusable, so a shortage exists only when none is available; the number of bye bouts is not limited by the number of bye fighters
- The system shall detect that no bye fighter is available before the round 1 pairings are finalized
- A match between two tournament fighters is always a normal match: the winner advances with a win and the loser takes a loss and drops to the loser's bracket (FR-4.3). It is never a bye for either fighter, even if both would otherwise have received one
- Unfought byes are marked as passes and are not fought

**FR-3.5.1:** When no bye fighter is available and round 1 contains bye recipients, the system shall warn the administrator before the round 1 pairings are finalized. The warning shall show the byes needed, that no bye fighter is registered, and the number of unfought byes that will result, and offer these choices:
- Register a bye fighter (recommended)
- Proceed with unfought byes (default)
- Cancel

**FR-3.5.2:** Removing bye-pairing shall not reduce the use of bye fighters. Whenever a bye fighter is registered and the administrator uses one, every bye recipient is paired against a bye fighter as a fought bye (FR-3.3). "Bye-pairing" in the earlier sense — pairing two tournament fighters who both would have received a bye and advancing both with a win — is not supported; any match between two tournament fighters is a normal match (FR-3.5, FR-3.6).

**FR-3.6:** Fought byes and unfought byes occur only in round 1 of the bracket:
- With at least 8 tournament fighters, the number of byes never exceeds the number of round 1 matches, so every round 1 match has at most one bye slot and no match is bye-versus-bye
- Tournament fighters advance from byes with a win credited and no loss recorded
- Because every bye is placed in round 1, a full bracket has an even number of fighters in every later round; challenge-in under-fill is the exception (FR-4.8)
- A round 1 match between two tournament fighters is a normal match (FR-3.5); the engine never pairs two bye recipients to give both a bye
- **Challenge-in exception:** because challenge-in pairs every entrant (FR-2.3.1), the bracket may be under-filled in round 1. The empty positions are not fought byes; they are passes resolved in later rounds (FR-4.8). This is the only case in which a later winners' bracket round can contain a pass.
- (Earlier drafts spread byes across 2-3 initial rounds for large tournaments; this is unnecessary and has been removed)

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

### 2.3.1 Qualifying Pools (More Than 128 Entrants)

**FR-10.1:** When more than 128 tournament fighters are registered, the system shall run a qualifying pool stage before round 1 of the double elimination bracket. Each pool is a round robin. The stage shall cut the field to exactly 128 fighters, so the 128 bracket has no byes.

**FR-10.2:** The maximum field size shall default to 256 tournament fighters. The administrator may raise the maximum, up to a hard limit of 384. Registration beyond the current maximum shall be rejected with a message naming the maximum.

**FR-10.3:** Let N be the number of tournament fighters. The system shall assign pools as follows:
- **129 to 192 fighters:** E = N − 128 pools of 3. The E × 3 lowest-precedence fighters are placed in the pools. Every other fighter skips the pools and enters the bracket directly. The top 2 of each pool advance, so the field is cut by exactly E.
- **193 to 384 fighters:** exactly 64 pools. Pool sizes differ by at most 1, so N = 193 to 255 gives pools of 3 and 4, N = 256 gives 64 pools of 4, N = 257 to 319 gives pools of 4 and 5, N = 320 gives 64 pools of 5, and N = 321 to 384 gives pools of 5 and 6. Everyone is in a pool. The top 2 of each pool advance (64 × 2 = 128).
- At N = 192 the two rules agree: 64 pools of 3 and nobody skips.

**FR-10.4:** Fighters shall be assigned to pools by snake seeding on precedence, so that each pool has a similar spread of strong and weak fighters. Unseeded fighters are treated as lowest precedence (FR-2.2.4). Within the unseeded group, assignment is random. The administrator may adjust pool membership by drag-and-drop, as in FR-2.4, until the administrator finalizes the pools; pool membership swaps use the version check in FR-2.4.13. Finalizing the pools locks fighter registration and pool membership and makes the pools visible to spectators; pool results can be recorded only after this.

**FR-10.5:** Bye fighters shall not be used in qualifying pools. Bye fighters are only used in round 1 of the bracket (FR-3.3), and the 128 bracket has no byes after the pool stage.

**FR-10.6:** Within a pool, every pair of members shall fight exactly once. The system shall arrange each pool's schedule in rounds so that each fighter fights at most once per round: a pool of 3 has 3 rounds of 1 bout (one fighter rests each round), a pool of 4 has 3 rounds of 2 bouts, a pool of 5 has 5 rounds of 2 bouts, and a pool of 6 has 5 rounds of 3 bouts. Ring assignment and scheduling beyond this are out of scope (Section 7).

**FR-10.7:** Pool standings (not bracket matches, which always have a winner and loser) shall rank fighters by number of wins. If exactly two fighters are tied on wins, their head-to-head result decides (this takes precedence even when the tie spans the last advancing place). Any tie among three or more fighters, or any two-way tie whose head-to-head result does not break it, shall be resolved by sudden-death bouts that the system creates as a finite single-elimination mini-bracket and the administrator records:
- All fighters in the tied group enter the mini-bracket; it is ordered by precedence (random for unseeded fighters), with byes to the highest precedence as needed
- The mini-bracket finishes in at most `k − 1` bouts for `k` tied fighters and decides who takes the tied advancing place(s): the finalists advance when two places are at stake, and the winner advances when one is at stake
- Tiebreak bouts continue the `pool_round` numbering after the group schedule (each mini-bracket round is one further `pool_round`), so each fighter still fights at most once per round. `final_rank` of the tied fighters follows the mini-bracket: winner, then runner-up, then fighters grouped by the mini-bracket round in which they were eliminated, ordered within a group by precedence (random for unseeded fighters)
- Ties that do not affect an advancing place need no tiebreak bouts and are ordered by precedence (random for unseeded fighters) for `final_rank`
- Tiebreak bouts are excluded from pool standings (only round-robin bouts count) and never count as bracket losses

The pool stage cannot be finalized while any pool has an unresolved tie.

**FR-10.8:** Pool bouts and results are recorded separately from bracket matches. No pool bout can end in a tie; a double kill is re-run until a winner and loser are declared (FR-6.16). A pool loss is not a loss for the purposes of the two-loss elimination rule, and shall not appear in a fighter's double elimination record.

**FR-10.9:** The administrator shall finalize the pool results explicitly, once every pool bout and tiebreak bout has a decided result. Finalizing shall lock the pool results, mark the top 2 of each pool as advancing, and mark all other pooled fighters as "Eliminated in qualifying". Eliminated fighters are only listed; no consolation or placement bracket is provided.

**FR-10.10:** Finalizing the pool stage shall make the advancing fighters, together with the fighters who skipped the pools, the 128 entrants of the main bracket. The pairing methods of Section 2.2 then apply to those 128 fighters. Pairings for round 1 shall avoid matching two fighters who were in the same pool, and any such pairing that cannot be avoided, including one created by manual adjustment, shall be flagged as a warning in the same way as a rematch (FR-2.4.6) but shall not be blocked.

**FR-10.11:** The pool stage shall show each pool with its members, schedule, results and standings. Pools are hidden from spectators while in Draft and become visible when the pools are finalized (FR-10.4), following the same rule as rounds (FR-6.13). Pool results shall be updated in real time (FR-7.1).

**FR-10.12:** The fighter list (FR-1.7) shall show each fighter's pool, pool record, and qualifying status (advancing, eliminated in qualifying, or skipped pools).

**FR-10.13:** Fighter registration and the maximum field size shall be locked when the pools are finalized (FR-10.4). Until then, the administrator may edit registrations and regenerate pools.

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

**Note:** Fought byes and unfought byes occur in round 1 of the padded bracket (FR-3.6). Challenge-in may under-fill round 1; the empty positions resolve as passes in later rounds (FR-4.8).

**FR-4.3:** Winner's Bracket Rules:
- Winners advance to the next round in the winner's bracket
- Losers drop to the loser's bracket at the appropriate stage

**FR-4.4:** Loser's Bracket Structure varies by bracket size. The loser's bracket has 2 × (n − 1) rounds, where n is the number of winner's bracket rounds; the Grand Finals follows it:

**16-Fighter Bracket:** 6 loser's bracket rounds
**32-Fighter Bracket:** 8 loser's bracket rounds
**64-Fighter Bracket:** 10 loser's bracket rounds
**128-Fighter Bracket:** 12 loser's bracket rounds

(Earlier drafts listed 7, 9, 11, and 13 rounds; those figures included the Grand Finals.)

**Loser's Bracket Rules:**
- Winners advance to the next round in the loser's bracket
- Losers are eliminated from the tournament (second loss)
- The loser's bracket runs parallel to the winner's bracket
- Losers from winner's bracket enter loser's bracket at corresponding stages
- The loser's bracket alternates between two kinds of round:
  - Consolidation rounds, where surviving loser's bracket fighters play each other (the first round is an exception: it pairs the first-round losers from the winner's bracket against each other)
  - Drop-in rounds, where loser's bracket survivors play fighters who have just lost in the winner's bracket
- Example (16-fighter bracket, 6 loser's rounds): round 1 has 4 matches (8 first-round losers), round 2 has 4 (4 survivors vs 4 winner's round 2 losers), round 3 has 2, round 4 has 2 (vs the 2 semi-final losers), round 5 has 1, and round 6 has 1 (vs the winner's bracket finals loser)
- Stage names (Sweet 16, Elite 8, Semi-Finals, Finals) are labels only and do not affect bracket structure

**FR-4.5:** Semi-Finals Stage Complexity:
- At the semi-finals stage, matches may include:
  - Winner's bracket semi-finals (2 matches)
  - Loser's bracket matches running concurrently
  - Mixed pairings where winner's bracket losers face loser's bracket winners
- The system shall handle the complexity of multiple bracket interactions at this stage

**FR-4.6:** The system shall track the round number separately for each bracket.

**FR-4.7:** Grand Finals:
- The winner's bracket champion (0 losses) faces the loser's bracket champion (1 loss)
- A fighter with one loss may win the loser's bracket and reach the Grand Finals; fighters are eliminated only on their second loss
- The Grand Finals shall continue until one finalist has 2 losses: if the one-loss finalist wins the first Grand Finals match, both finalists then have 1 loss and a bracket-reset match between the same two fighters shall be played
- The bracket reset is mandatory, not a per-tournament setting; a champion shall never be declared while the other finalist has fewer than 2 losses
- The winner of the final match is the tournament champion

**FR-4.8:** Passes and voids. A bye in winner's round 1 produces no loser, so some loser's bracket slots can never be filled. Challenge-in can also leave round 1 under-filled, so some winners' bracket slots can never be filled. The system shall resolve such matches automatically, without a bout:
- A match with exactly one participant after all of its feeder matches are settled is a **pass**: that fighter advances, is credited with a win and no loss (the same credit as any other bye, FR-3.2), and is shown as a pass rather than as a played match
- A match with no participants is a **void**: it produces no advancing fighter and credits nothing, which can make the match it feeds a pass or void in turn
- Passes and voids are resolved when the round containing them is generated, and do not count as matchups for rematch checking
- Empty slots caused by passes and voids do not block finalizing a round (FR-6.9)
- In a full winners' bracket after round 1, passes do not occur. They occur in the winners' bracket only when challenge-in under-fills round 1, and in the loser's bracket whenever a bye or an earlier pass leaves a slot empty.

### 2.5 Pairing Logic for Subsequent Rounds

**FR-5.1:** The system shall track all previous matchups within the current tournament.

**FR-5.2:** When pairing fighters for subsequent rounds, the system shall:
- Prioritize pairing fighters who have not faced each other
- Avoid rematches whenever any alternative pairing exists; permit a rematch only when no alternative exists (typically only in the final rounds), and flag it (FR-5.5)
- Maintain bracket integrity (position-based pairing)

**FR-5.3:** For winner's bracket subsequent rounds:
- Pair winners from adjacent matches in the previous round
- Follow standard single-elimination bracket structure

**FR-5.4:** For loser's bracket subsequent rounds:
- Alternate between receiving new losers from winner's bracket and advancing existing loser's bracket fighters
- Maintain proper bracket flow to ensure correct number of rounds

**FR-5.4.1:** Loser's bracket drop-down placement:
- Fighters dropping from the winner's bracket shall be placed into loser's bracket slots using an optimal minimum-rematch assignment, not a rotation heuristic, so that a dropped fighter is not placed against a fighter they already faced where any alternative placement exists.
- The assignment shall minimize the total number of rematches, using zero rematches whenever a zero-rematch assignment exists. A rematch shall be permitted only when every possible assignment has at least one; it is then flagged (FR-5.5). Rematches are typically avoidable until the final rounds.
- Rematch avoidance shall never move a fighter out of their fixed winner's bracket position.


**FR-5.5:** The system shall provide visual indication when a rematch is unavoidable.

### 2.6 Match Management and Scoring

**FR-6.1:** The system shall display current active matches for each round.

**FR-6.2:** For each match, the system shall:
- Display both fighter names
- Show match number and round
- Indicate which bracket (winner's or loser's)
- Provide interface to record match result

**FR-6.3:** Match results shall include:
- Winner selection (required); the other participant is the loser
- Match notes (optional)
- Timestamp of result entry
- Indication if match was a bye fight
- No tie or draw is a valid result; a double kill is re-run (FR-6.16)

**FR-6.4:** For bye fights, the system shall:
- Automatically designate the tournament fighter as the winner
- Record the actual fight outcome for reference (a fought bye that ends in a double kill is re-run first, FR-6.16)
- Ensure the bye fighter does not advance
- Mark the match as a bye fight in the system
- Credit the tournament fighter with a win and no loss; the bye fighter receives no win or loss (FR-3.2, FR-3.3)

**FR-6.5:** The system shall prevent advancing to the next round until all current round matches are completed.

**FR-6.6:** The system shall allow editing of match results only until the round's results are finalized (FR-6.15). Once results are finalized they are locked and the system shall not provide a way to reopen or correct them, because a correction could change every pairing below that point in the bracket.

#### 2.6.1 Round Lifecycle and Finalization

**FR-6.7:** Every round shall have one of the statuses below. A round is the set of matches played together across both brackets: every match whose participants are all known once the previous round's results are finalized (round 1 is winner's round 1; for a 16 bracket, round 2 is winner's round 2 plus loser's round 1, and so on; see TOURNAMENT_FLOW Section 3.4).
- **Draft:** pairings are generated or built by hand and can be adjusted; the round is hidden from spectators and no results may be recorded
- **In progress:** the round has been finalized: pairings are frozen and visible to spectators, and the scoring phase of the round is underway; results may be entered
- **Completed:** every match in the round that requires a result has one and the administrator has finalized the results; results are locked (FR-6.15)

**FR-6.8:** Each new round shall be created in Draft status. When the administrator finalizes the previous round's results (FR-6.15), the system shall generate the next round's pairings as a Draft; it shall not start scoring automatically.

**FR-6.9:** The administrator shall explicitly finalize each round. Finalizing shall:
- Check for empty slots (other than a slot left empty by a pass, FR-4.8, or by an unfought bye, FR-3.3), fighters appearing in more than one match, and outstanding rematch or bye warnings
- Require the administrator to acknowledge every finding before finalizing; the acknowledgement is recorded with who made it and when (NFR-4.3). Acknowledging an empty-slot or duplicate-fighter finding is an explicit override
- Reject finalization while any finding is unacknowledged
- Freeze the round's pairings, start the scoring phase, and move the round to In Progress
- Record who finalized the round and when (NFR-4.3)

**FR-6.10:** Finalizing a round shall move it from Draft to In Progress. Until any result is recorded, the administrator may un-finalize the round, returning it to Draft (and its unfinished matches to pending) to adjust pairings again. Once any result is recorded, the round shall not be un-finalized and its pairings shall not be changed (corrections to results follow FR-6.6). Un-finalizing round 1 before any result is recorded also returns the tournament to setup and unlocks registration, bracket size, and pairing strategy (FR-6.12); any registration change requires round 1 to be generated again.

**FR-6.11:** The system shall reject result entry for any match in a round that is not In Progress.

**FR-6.12:** Finalizing round 1 shall start the tournament: fighter registration, bracket size, and pairing strategy become locked. Un-finalizing round 1 before any result is recorded reverses this (FR-6.10).

**FR-6.13:** Draft rounds shall be hidden from spectators; a round's pairings become visible to spectators when the round is finalized (In Progress).

**FR-6.14:** In Draft rounds after round 1, the administrator may adjust pairings with the drag-and-drop interface (FR-2.4) by swapping fighters within the same round and the same bracket (winner's or loser's). Rematches created or left by manual adjustments shall be flagged (FR-5.5). Bye placement can only be changed in round 1.

**FR-6.15:** The administrator shall explicitly finalize each round's results before the next round starts:
- The action shall be available only when every match in the round that requires a result has one (passes, voids, and unfought byes are completed without a reported result)
- The system shall ask for confirmation and state that results cannot be changed afterwards
- Until results are finalized, recorded results are provisional: they can be corrected, and advancement, win and loss counts, and eliminations are not applied to later rounds
- Finalizing results shall, in one transaction, lock the round's results, apply advancement, drops to the loser's bracket, eliminations, and win and loss counts, and generate the next round as a Draft (or complete the tournament after the Grand Finals); the round then becomes Completed and its results are posted for public view
- The system shall record who finalized the results and when (NFR-4.3)

**FR-6.16:** No bout or match shall end in a tie or draw. Every individual match shall have a declared winner and loser:
- A **double kill** (both fighters land a killing blow in the same exchange) is not a result: the bout shall be re-run until one fighter is declared the winner and the other the loser
- This applies to every bout and match: winner's bracket, loser's bracket, Grand Finals and the reset match, fought byes, and qualifying pool bouts (including tiebreak bouts)
- A double kill shall not be recorded as a result or as a win or loss; the re-run may be noted in the match notes
- The system shall not offer a tie or draw outcome in result entry; standings ties in qualifying pools (FR-10.7) are ties on win counts, not tied bouts

### 2.7 Real-time Updates

**FR-7.1:** The system shall update the bracket display in real-time as match results are entered.

**FR-7.2:** Multiple users viewing the bracket shall see synchronized updates.

**FR-7.3:** The system shall display current match status (pending, in progress, completed) and current round status (draft, in progress, completed). Spectators shall see a round's pairings only once the round is finalized (In Progress, FR-6.13).

**FR-7.4:** Real-time updates shall include:
- Match results
- Bracket progression
- Current round status
- Fighter advancement

### 2.8 Tournament Progression and Completion

**FR-8.1:** When the administrator finalizes a round's results, the system shall generate the next round of matches as a Draft (FR-6.8, FR-6.15). It shall not advance when the last match result is recorded; the next round's Draft pairings are adjusted if needed, then finalized before scoring begins.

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
- **Medium (33-63 fighters):** Focused view showing active rounds with collapsible completed rounds
- **Large (64+ fighters; the main bracket is at most 128):** Compact view with minimap navigation and virtual scrolling
- **Mobile:** List view for all sizes with expandable match details

**FR-9.4:** The system shall support zooming and panning for large brackets.

**FR-9.5:** The system shall provide a printable bracket view optimized for each bracket size.

**FR-9.6:** The system shall provide a minimap overview in the Large visualization mode (64+ fighters, FR-9.3).

---

## 3. Non-Functional Requirements

### 3.1 Performance

**NFR-1.1:** The system shall generate initial brackets for up to 128 fighters within 2 seconds.

**NFR-1.2:** Bracket generation performance targets:
- 8-16 fighters: < 0.5 seconds
- 17-32 fighters: < 1 second
- 33-64 fighters: < 1.5 seconds
- 65-128 fighters: < 2 seconds
- 129-384 fighters (qualifying pool assignment and schedules): < 2 seconds

**NFR-1.3:** Real-time updates shall propagate to all clients within acceptable timeframes:
- Small tournaments (100 viewers): < 1 second
- Medium tournaments (150 viewers): < 1.5 seconds
- Large tournaments (200 viewers): < 2 seconds

**NFR-1.4:** The system shall support concurrent viewers based on tournament size:
- Small tournaments (≤32): 100+ concurrent viewers
- Medium tournaments (33-63): 150+ concurrent viewers
- Large tournaments (64+ in the bracket, and fields up to 384 in the qualifying stage): 200+ concurrent viewers

**Note:** Larger tournaments typically attract more spectators. The system must scale to handle increased viewer load for major championship events. Real-time update latency may increase slightly with viewer count due to Server-Sent Events (SSE) broadcast overhead, but shall remain within acceptable limits.

**NFR-1.5:** Page load time for bracket visualization:
- Small brackets: < 2 seconds
- Medium brackets: < 3 seconds
- Large brackets: < 4 seconds

**NFR-1.6:** Caching shall be added only where measurement shows a need; the target deployment is a single local server (see C-7).

**NFR-1.7:** The system shall implement virtual scrolling for match lists exceeding 50 items.

### 3.2 Usability

**NFR-2.1:** The user interface shall be intuitive and require minimal training.

**NFR-2.2:** The system shall be responsive and work on desktop, tablet, and mobile devices.

**NFR-2.3:** The bracket visualization shall be clear and easy to follow.

**NFR-2.4:** The system shall provide helpful error messages and validation feedback.

### 3.3 Reliability

**NFR-3.1:** The system shall maintain data integrity throughout the tournament.

**NFR-3.2:** The system shall prevent data loss in case of network interruption or server restart: every recorded result shall be persisted to local storage before it is acknowledged, and clients shall reconnect and resynchronize automatically.

**NFR-3.3:** The system shall validate all user inputs to prevent invalid tournament states.

### 3.4 Security

**NFR-4.1:** Only authorized administrators shall be able to modify tournament data.

**NFR-4.2:** The system shall support read-only access for spectators.

**NFR-4.3:** The system shall log all administrative actions for audit purposes.

**NFR-4.4:** All network traffic shall be served over HTTPS using a locally generated certificate or local CA whose trust is set up on the admin devices during deployment; plain HTTP shall only redirect to HTTPS. The admin PIN shall be submitted only over HTTPS by POST and exchanged for a Secure, HttpOnly, SameSite session cookie or token; the PIN shall never appear in a URL or query string. Authentication attempts and sessions shall be rate-limited, sessions shall expire, and logout shall invalidate them.

### 3.5 Maintainability

**NFR-5.1:** The codebase shall follow modern web development best practices.

**NFR-5.2:** The system shall be modular and extensible for future enhancements.

**NFR-5.3:** The system shall include comprehensive documentation.

---

## 4. User Roles and Permissions

### 4.1 Administrator (Minister of the Lists)
The administrator is the Minister of the Lists (MOL) or the MOL's deputies. The MOL runs the tournament and keeps track of everything. The Crown and the marshals may give input (for example, the Crown's choice of pairings, or a marshal's ruling on a bout), but they act through the MOL and have no separate role in the system.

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

**C-6:** The main double elimination bracket is limited to 128 fighters. Fields of more than 128 are reduced to exactly 128 by the qualifying pool stage (Section 2.3.1). The maximum field size defaults to 256 and the administrator may raise it, up to a hard limit of 384.

**C-7:** The primary deployment is a single local laptop (or similar device) acting as the server for the admin device and spectator devices on a local network or hotspot. No external services (cloud database, cache, message broker) shall be required to run a tournament.

---

## 6. Assumptions and Dependencies

**A-1:** Administrators (the Minister of the Lists and deputies) have basic computer literacy and web browser access.

**A-2:** The system runs on a local laptop (or similar device) that serves other devices over a local network or hotspot. Internet connectivity is optional and shall not be required during tournament operation.

**A-3:** Match results are entered manually by administrators.

**A-4:** The system does not need to integrate with external tournament management systems.

**A-5:** SCA heavy combat follows standard double elimination tournament rules.

---

## 7. Future Enhancements (Out of Scope for v2.0)

- Other tournament formats (for example the loss-pool format, see [LOSS_POOL_FORMAT.md](LOSS_POOL_FORMAT.md), or a round robin for fields smaller than 8)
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
- Support for tournaments larger than 384 fighters
- Hosted (cloud) deployment; the primary deployment is a single local laptop (C-7)
- AI-powered bracket optimization
- Automated bracket balancing recommendations

---

## 8. Success Criteria

The system shall be considered successful when:

1. Administrators can register fighters and generate brackets using all four pairing methods (random, precedence, challenge-in, manual) and adjust them by drag-and-drop
2. The double elimination bracket correctly manages winner's and loser's brackets
3. Byes are properly distributed to reach power-of-2 bracket sizes
4. The system avoids rematches whenever an alternative exists and permits one only when unavoidable (typically final rounds)
5. Real-time updates work reliably for all connected users
6. The tournament can progress from start to completion without manual intervention
7. The bracket visualization is clear and easy to understand
8. The system handles edge cases (odd numbers, byes, grand finals) correctly

---

## 9. Glossary

- **MOL (Minister of the Lists):** The officer who runs the tournament and keeps its records. The MOL is the administrator of the system. The Crown and marshals give input but do not operate it.
- **Bye:** An automatic advance to the next round, credited to the tournament fighter as a win with no loss; it is either fought against a bye fighter or unfought
- **Bye Fighter:** A designated non-entrant opponent who fights in a bye bout but does not advance through the tournament and receives no wins or losses
- **Bye Pairing (not supported):** An earlier proposal to pair two tournament fighters who both would have received a bye and advance both with a win. This system does not use it: registered bye fighters are paired against bye recipients instead (FR-3.3), and any match between two tournament fighters is a normal match with a winner and a loser (FR-3.5).
- **Pass:** A single-entrant advancement in a later round (or a bye); the fighter advances and is credited with a win and no loss (FR-4.8)
- **Void:** A match with no participants; nothing is played and nothing is credited (FR-4.8)
- **Rematch:** A pairing of two fighters who have already faced each other in the current tournament; avoided whenever an alternative exists and permitted only when unavoidable (FR-5.2)
- **Chivalry Status:** A display-only label recorded for a fighter; no pairing, seeding, bye, scoring, or standings rule uses it
- **Double Elimination:** Tournament format where a fighter must lose twice to be eliminated
- **Double Kill:** A bout in which both fighters land a killing blow in the same exchange (a tie). It is not a result: the bout is re-run until one fighter is declared the winner and the other the loser (FR-6.16)
- **Grand Finals:** The final match(es) between the winner's bracket champion (0 losses) and the loser's bracket champion (1 loss). Played until one finalist has 2 losses, including a bracket reset when the one-loss finalist wins the first match (FR-4.7)
- **Bracket Reset:** The second Grand Finals match, played when the one-loss finalist wins the first Grand Finals match; both finalists then have one loss, and the loser of the reset match is eliminated with a second loss (FR-4.7)
- **Precedence:** Priority or ranking used for initial pairing
- **Seeding:** Pre-tournament ranking of fighters
- **Winner's Bracket:** Upper bracket where undefeated fighters compete
- **Loser's Bracket:** Lower bracket where fighters with one loss compete
- **SCA:** Society for Creative Anachronism
- **Power of 2:** Numbers like 2, 4, 8, 16, 32, 64, 128 (2^n)
- **Qualifying Pool:** A small group (3 to 6 fighters) that fights a round robin before the main bracket, used only when there are more than 128 entrants; the top fighters in each pool advance
- **Round Robin:** A format in which every fighter in a group fights every other fighter in the group once
- **Snake Seeding:** Distributing fighters across pools in the order 1 to P, then P to 1, and so on, so each pool has a similar spread of strong and weak fighters

---

## 10. Acceptance Criteria

### Test Scenario 1: Random Pairing with Byes (Small Tournament)
- Register 13 fighters
- Select random pairing
- Verify 3 byes are assigned (to reach 16-fighter bracket)
- Verify bracket generates correctly with Sweet 16, Elite 8, Semi-Finals, and Finals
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
- Allow fighters to select opponents, then close the challenge phase
- Pair any remaining fighters randomly; with 10 fighters, verify 5 round-1 matches and no round-1 bye (a bye is used only for an odd leftover)
- Verify challenges are recorded
- Verify the 16 bracket is under-filled: 5 round-1 matches fill 5 of the 8 positions; the 3 empty positions cause round 2 to contain one pass and one void, which cascades to a pass in round 3 (FR-4.8)
- Verify progression through the under-filled winners' bracket and the loser's bracket to the Grand Finals
- Complete tournament to grand finals

### Test Scenario 4: Unfought Byes and Bye-Fighter Reuse (Small Tournament)
- Register 13 tournament fighters
- Register 1 bye fighter (need 3 byes total)
- Select random pairing
- Verify the 1 bye fighter can cover all 3 byes; a bye fighter is reusable and is not consumed by a bye bout
- Verify round 1 has 8 matches (3 fought byes, 5 regular) and produces 8 advancing fighters
- Repeat with 13 tournament fighters and 0 bye fighters: verify the shortage warning from FR-3.5.1 appears, and 3 unfought byes are created
- Verify every tournament fighter receiving any bye (fought or unfought) receives a win and no loss, and bye fighters receive no wins or losses
- Verify two tournament fighters are never paired as a bye: any such pairing is a normal match
- Verify bracket progresses correctly to the 16-fighter bracket
- Complete tournament to grand finals

### Test Scenario 5: Large Tournament (128 Fighters)
- Register 83 tournament fighters
- Register a bye fighter, or accept unfought byes
- Select precedence pairing
- Verify 45 byes are assigned (to reach 128-fighter bracket)
- Verify bracket generates with 7 winner's rounds and 12 loser's rounds (followed by Grand Finals)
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
- Verify large brackets meet the page load targets without a caching layer (NFR-1.6)

### Test Scenario 7: Rematch Prevention
- Track all matchups throughout tournament
- Verify no rematch occurs when an alternative pairing exists
- Verify rematches are permitted only when unavoidable (typically the final rounds) and that the system indicates when a rematch is unavoidable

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

### Test Scenario 10: Manual (Crown's Choice) Pairing
- Register 20 tournament fighters
- Select manual pairing
- Verify the admin can drag fighters from an unassigned list into first-round match slots
- Verify the bracket cannot be confirmed without addressing empty slots and duplicate fighters; verify each finding is shown and must be acknowledged, and the acknowledgement is recorded
- Verify rematches are avoided whenever an alternative exists, and that any unavoidable or manually created rematch, or bye placement, is flagged as a warning
- Verify drag-and-drop swaps, server-backed Undo, and Reset to Generated work, and that a stale change from a second admin device is rejected and resynchronized
- Verify keyboard-only operation is possible

### Test Scenario 11: Fought Bye Is Always a Pass
- Register 13 tournament fighters and 3 bye fighters
- Verify all 3 byes occur in round 1 and no match has two byes
- Record a result where the bye fighter "wins" a fought bye
- Verify the tournament fighter still advances with a win credited and no loss recorded
- Verify the bye fighter is never advanced, receives no win or loss, and the actual outcome is stored for reference

### Test Scenario 12: Loser's Bracket Structure
- Generate brackets for 16, 32, 64, and 128 fighters
- Verify the loser's bracket has 6, 8, 10, and 12 rounds respectively, followed by Grand Finals
- Verify a fighter with one loss can win the loser's bracket and reach Grand Finals
- Verify a second loss eliminates a fighter at any stage
- With 13 fighters (3 byes), verify loser's round 1 has only 5 first-round losers, that matches with one participant resolve as passes (win credited, no loss, no bout), and that matches with none are void
- Verify passes and voids do not appear as played matches and are not flagged as rematches
- Reach the Grand Finals with the loser's bracket champion (1 loss) against the undefeated winner's bracket champion (0 losses); verify that if the one-loss finalist wins the first Grand Finals match, both finalists have 1 loss and a bracket-reset match is automatically created, and the tournament completes only when one finalist has 2 losses
- Verify the other outcome: if the undefeated finalist wins the first Grand Finals match, the one-loss finalist is eliminated with a second loss and the tournament completes with no reset match
- Verify no tournament setting can skip the reset match when the one-loss finalist wins the first Grand Finals match
- Record a double kill in a winner's bracket, loser's bracket, and Grand Finals match; verify the match is not completed with a tie, remains pending for a re-run, and only the decided re-run outcome is recorded as a win and loss

### Test Scenario 13: Round Finalization
- Register 20 tournament fighters, select manual pairing, and build round 1 pairings
- Verify the round is Draft and result entry is rejected
- Verify Finalize reports any empty slot or duplicate fighter and requires acknowledgement; verify the acknowledgements are recorded in the audit log
- Finalize the round; verify pairings can no longer be dragged or swapped, the round is In Progress, and spectators now see the pairings
- Verify Un-finalize returns the round to Draft with pairings editable and unfinished matches back to pending, while no result is recorded
- Record the first result; verify Un-finalize is no longer available and the round remains In Progress
- Attempt to record a double kill (tie); verify no tie or draw can be recorded, the match remains pending for a re-run, and no win or loss is applied until a decided winner and loser are entered
- Complete all matches; verify Finalize Results is enabled only when every match that requires a result has one (passes, voids, and unfought byes need none), and that results can be corrected until then without changing any later round
- Finalize results and confirm the warning; verify the round becomes Completed, results are locked and posted for public view, advancement and eliminations are applied, and the next round is generated as a Draft that is not visible to spectators
- Swap two fighters within the same bracket in the new Draft round, verify a rematch warning appears when applicable, then finalize it

### Test Scenario 14: Qualifying Pools (More Than 128 Entrants)
- Register 150 tournament fighters; verify the system reports 22 qualifying pools of 3, 22 × 3 = 66 pooled fighters, and 84 fighters who skip the pools, and that the pools are filled from the lowest-precedence fighters
- Verify a field of 129 yields one pool of 3, and a field of 192 yields 64 pools of 3 with nobody skipping
- Register 230 tournament fighters; verify 64 pools (38 of 4 and 26 of 3) with seeds distributed by snake seeding
- Verify registration of 257 fighters is rejected while the maximum field size is 256, and accepted after the administrator raises the maximum (up to 384)
- Verify each pool's schedule has every pair of members meeting exactly once
- Record pool results; verify standings rank by wins, then head-to-head for exactly two tied fighters; verify any tie among three or more fighters or spanning the last advancing place creates a finite single-elimination sudden-death mini-bracket (at most `k − 1` bouts for `k` tied fighters) that decides the advancing place(s); verify ties not affecting advancement need no extra bouts and tiebreak bouts are excluded from pool standings
- Attempt to record a double kill in a round-robin bout and in a tiebreak bout; verify neither can be recorded as a tie and each is re-run until a winner and loser are declared
- Verify the pool stage cannot be completed while any pool has an unresolved tie or any bout lacks a decided winner and loser
- Complete the pool stage; verify exactly 128 fighters advance, the others are listed as "Eliminated in qualifying", and the 128 bracket has 0 byes
- Verify pool results are not counted as losses toward the two-loss rule, and that fighters cut in the pools have no double elimination record
- Verify bracket pairing avoids first-round matches between pool-mates, and that any unavoidable pool-mate match is flagged as a warning, not blocked
- Verify bye fighters are not used in pools



---

**Document End**