# SCA Heavy Combat Tournament System
## Tournament Flow and Visual Diagrams

**Version:** 3.3
**Date:** 2026-12-19
**Aligned with:** [REQUIREMENTS.md](REQUIREMENTS.md) v2.4 and [ARCHITECTURE.md](ARCHITECTURE.md) v2.4

This document is a visual companion to the requirements. If a diagram disagrees with REQUIREMENTS or ARCHITECTURE, those documents win.

Rules these diagrams rely on:

- Fields of 8 to 128 tournament fighters are padded to a bracket of 16, 32, 64, or 128. Smaller fields are out of scope.
- Fields of more than 128 (default maximum 256, up to 384) first fight qualifying round robin pools that cut the field to exactly 128 (Section 11). The 128 bracket then has no byes.
- A bye is always a pass, credited to the tournament fighter as a win with no loss. Bye fighters are non-entrants and receive no wins or losses. Fought byes and bye-pairings occur only in round 1, and no round 1 match is bye against bye. Challenge-in can under-fill round 1; the empty positions resolve as structural passes in later rounds.
- No bout or match ever ends in a tie: every match has a declared winner and loser. A double kill (both fighters land a killing blow) is re-run until one is declared winner and the other loser (FR-6.16).
- Pairings are generated or built by hand as a **Draft**, then **finalized**. Results are recorded, then **finalized** again, which locks them and builds the next round.
- A fighter is eliminated on a second loss. A one-loss fighter can win the loser's bracket and reach the Grand Finals, which continue until one finalist has 2 losses: if the one-loss finalist wins the first Grand Finals match, a bracket-reset match is always played (FR-4.7).

---

## 1. Tournament Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Setup: Create tournament
    Setup --> Setup: Register fighters, set options
    Setup --> Qualifying: More than 128 fighters, finalize pools
    Qualifying --> Qualifying: Record decided pool bouts (Section 11)<br/>A double kill is re-run, never recorded
    Qualifying --> Setup: Finalize pool results, then set bracket options
    Setup --> InProgress: Finalize round 1
    InProgress --> InProgress: Play rounds (Section 2)
    InProgress --> Completed: Finalize results of the last round
    Completed --> [*]

    note right of Setup
        Add, edit, remove fighters
        Choose pairing method and bye shortage mode
        (the Grand Finals reset is mandatory)
    end note

    note right of InProgress
        Registration, bracket size, and
        pairing method are locked
    end note
```

---

## 2. Round Lifecycle

Every round moves through four statuses (REQUIREMENTS FR-6.7 to FR-6.15).

```mermaid
stateDiagram-v2
    [*] --> Draft: Round generated
    Draft --> Draft: Adjust pairings by drag and drop
    Draft --> Finalized: Finalize round
    Finalized --> Draft: Un-finalize (only before any result)
    Finalized --> InProgress: First result recorded
    InProgress --> InProgress: Record or correct results
    InProgress --> Completed: Finalize results
    Completed --> [*]

    note right of Draft
        Hidden from spectators
        No results accepted
    end note

    note right of Finalized
        Pairings frozen, visible to spectators
        Scoring phase begins
    end note

    note right of InProgress
        Results are provisional
        Nothing applied to later rounds yet
    end note

    note right of Completed
        Results locked, cannot be reopened
        Advancement and eliminations applied
        Next round generated as Draft
    end note
```

What happens in one round, from the administrator's point of view:

```mermaid
flowchart TD
    Gen["Next round generated as Draft"] --> Adjust{"Adjust pairings?"}
    Adjust -->|Yes| Drag["Drag and drop swaps<br/>(same round, same bracket after round 1)"]
    Drag --> Warn["Rematch and bye warnings shown,<br/>never blocking"]
    Warn --> Adjust
    Adjust -->|No| Fin["Finalize round"]
    Fin --> Check["Show every finding:<br/>empty slots, duplicate fighters,<br/>rematch and bye warnings"]
    Check --> Ack["Acknowledge each finding<br/>(if any; audit-logged)"]
    Ack --> Frozen["Pairings frozen<br/>Spectators see the round"]
    Frozen --> Result["Record decided results<br/>(round becomes In Progress)<br/>Double kill: re-run, do not record"]
    Result --> More{"All matches have a result?"}
    More -->|No| Result
    More -->|Yes| Review["Review provisional results,<br/>correct if needed"]
    Review --> FinRes["Finalize results<br/>(confirm: cannot be undone)"]
    FinRes --> Apply["One transaction:<br/>lock results, advance winners,<br/>credit wins and losses,<br/>drop losers, eliminate second losses"]
    Apply --> Last{"Was this the last round?"}
    Last -->|No| Gen
    Last -->|Yes| Done["Tournament completed"]

    style FinRes fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style Apply fill:#1976D2,stroke:#0D47A1,stroke-width:2px,color:#fff
    style Done fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
```

A **round** is every match whose participants are all known once the previous round's results are finalized, across both brackets (Section 3.4 lists the rounds for each size).

---

## 3. Double Elimination Bracket Structure

### 3.1 Bracket size selection

```mermaid
flowchart TD
    Start["Registration complete"] --> Count{"Tournament fighters?"}
    Count -->|"Fewer than 8"| Out["Out of scope:<br/>use another format"]
    Count -->|"8 to 16"| B16["16 bracket<br/>0 to 8 byes"]
    Count -->|"17 to 32"| B32["32 bracket<br/>0 to 15 byes"]
    Count -->|"33 to 64"| B64["64 bracket<br/>0 to 31 byes"]
    Count -->|"65 to 128"| B128["128 bracket<br/>0 to 63 byes"]
    Count -->|"More than 128"| Pools["Qualifying pools first (Section 11),<br/>then a 128 bracket with 0 byes"]
    Pools --> B128
    B16 --> Gen["Generate bracket graph<br/>and round 1 Draft"]
    B32 --> Gen
    B64 --> Gen
    B128 --> Gen
    Gen --> Byes["Fought byes and bye-pairings placed in round 1<br/>(challenge-in may under-fill round 1)"]

    style B16 fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style B32 fill:#1976D2,stroke:#0D47A1,stroke-width:2px,color:#fff
    style B64 fill:#F57C00,stroke:#E65100,stroke-width:2px,color:#fff
    style B128 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
```

### 3.2 The 16 bracket

Winner's bracket: 4 rounds (Sweet 16, Elite 8, Semi-Finals, Finals). Loser's bracket: 6 rounds, alternating between a **drop-in** round (survivors meet fighters who just lost in the winner's bracket) and a **consolidation** round (survivors meet each other). Loser's round 1 is the exception: it pairs the first-round losers against each other. The Grand Finals follows.

```mermaid
graph TD
    subgraph WB["Winner's bracket: 4 rounds"]
        W1["W1 Sweet 16<br/>8 matches"] --> W2["W2 Elite 8<br/>4 matches"]
        W2 --> W3["W3 Semi-Finals<br/>2 matches"]
        W3 --> W4["W4 Finals<br/>1 match"]
    end

    subgraph LB["Loser's bracket: 6 rounds"]
        L1["L1<br/>4 matches"] --> L2["L2 drop-in<br/>4 matches"]
        L2 --> L3["L3<br/>2 matches"]
        L3 --> L4["L4 drop-in<br/>2 matches"]
        L4 --> L5["L5<br/>1 match"]
        L5 --> L6["L6 drop-in<br/>1 match"]
    end

    W1 -.losers.-> L1
    W2 -.losers.-> L2
    W3 -.losers.-> L4
    W4 -.loser.-> L6
    W4 --> GF["Grand Finals"]
    L6 --> GF
    GF --> Champ["Champion"]

    style W1 fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style W2 fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style W3 fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style W4 fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style L1 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L2 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L3 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L4 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L5 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L6 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style GF fill:#F57C00,stroke:#E65100,stroke-width:2px,color:#fff
    style Champ fill:#F57C00,stroke:#E65100,stroke-width:2px,color:#fff
```

### 3.3 Larger brackets follow the same pattern

For a bracket with `n` winner's rounds, the loser's bracket has `2 × (n − 1)` rounds:

| Bracket | Winner's rounds | Loser's rounds | Winner's round names | Total matches |
|---|---|---|---|---|
| 16 | 4 | 6 | Sweet 16, Elite 8, Semi-Finals, Finals | 30 (31 with reset) |
| 32 | 5 | 8 | Round of 32, then as above | 62 (63) |
| 64 | 6 | 10 | Round of 64, Round of 32, then as above | 126 (127) |
| 128 | 7 | 12 | Round of 128, Round of 64, Round of 32, then as above | 254 (255) |

Loser's round 1 pairs the first-round losers. After that, every pair of loser's rounds (consolidation, then drop-in) has half as many matches as the pair before. Winner's round 1 losers go to loser's round 1, and winner's round `k` losers (for `k` of 2 or more) drop into loser's round `2 × (k − 1)`. Stage names are labels only and do not change the structure.

### 3.4 Rounds as played

A round holds every match that is ready once the previous round is finalized. In practice, loser's round `k` is played in round `k + 1`, the Grand Finals comes after the last loser's round, and a reset match (if needed) comes after that. Numbers are the most matches a round can hold; walkovers and voids (Section 3.6) reduce the number actually played.

**16 bracket (8 rounds)**

| Round | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| Winner's | 8 | 4 | 2 | 1 | | | | |
| Loser's | | 4 | 4 | 2 | 2 | 1 | 1 | |
| Grand Finals | | | | | | | | 1 |

**32 bracket (10 rounds)**

| Round | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| Winner's | 16 | 8 | 4 | 2 | 1 | | | | | |
| Loser's | | 8 | 8 | 4 | 4 | 2 | 2 | 1 | 1 | |
| Grand Finals | | | | | | | | | | 1 |

**64 bracket (12 rounds)**

| Round | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Winner's | 32 | 16 | 8 | 4 | 2 | 1 | | | | | | |
| Loser's | | 16 | 16 | 8 | 8 | 4 | 4 | 2 | 2 | 1 | 1 | |
| Grand Finals | | | | | | | | | | | | 1 |

**128 bracket (14 rounds)**

| Round | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Winner's | 64 | 32 | 16 | 8 | 4 | 2 | 1 | | | | | | | |
| Loser's | | 32 | 32 | 16 | 16 | 8 | 8 | 4 | 4 | 2 | 2 | 1 | 1 | |
| Grand Finals | | | | | | | | | | | | | | 1 |

If the one-loss finalist wins the first Grand Finals match, one more round (a single reset match) always follows; the final continues until one finalist has 2 losses (FR-4.7).

These tables are the maximum for a full bracket. Challenge-in pairs every entrant (FR-2.3.1), so round 1 can be under-filled; the empty positions become structural passes in later rounds (Section 3.6). The bracket shape and the number of rounds do not change.

### 3.5 What happens when a round's results are finalized

```mermaid
flowchart TD
    Start["Results finalized"] --> Each["For each match in the round"]
    Each --> Type{"Match type?"}

    Type -->|"Bye fight or unfought bye"| ByeAdv["Tournament fighter advances<br/>Win credited, no loss recorded"]
    Type -->|"Bye pairing"| PairAdv["Both fighters advance<br/>Both credited with a win"]
    Type -->|"Walkover or void"| Pass["Walkover: one fighter advances<br/>Void: nobody advances<br/>No win or loss recorded"]
    Type -->|"Winner's bracket"| WB["Winner advances in winner's bracket<br/>Winner credited with a win<br/>Loser gets first loss<br/>and drops to the loser's bracket"]
    Type -->|"Loser's bracket"| LB["Winner advances in loser's bracket<br/>Winner credited with a win<br/>Loser gets second loss<br/>and is eliminated"]
    Type -->|"Grand Finals"| GF["See Section 8"]

    ByeAdv --> Next["Slots in later matches filled<br/>using winnerTo, winnerTo2, loserTo"]
    PairAdv --> Next
    Pass --> Next
    WB --> Next
    LB --> Next
    GF --> Next
    Next --> Gen["Next round generated as Draft<br/>Drop-in placement avoids rematches"]

    style WB fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style LB fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style GF fill:#F57C00,stroke:#E65100,stroke-width:2px,color:#fff
```

### 3.6 Structural passes (walkovers and voids)

A bye in winner's round 1 produces no loser, so some loser's bracket slots can never be filled. Challenge-in can also under-fill winner's round 1, so some winners' bracket slots can never be filled. A match with fewer than two possible participants is settled automatically when its round is generated (REQUIREMENTS FR-4.8, ARCHITECTURE 7.5):

| Feeders that will supply a fighter | Result | Effect |
|---|---|---|
| Two | Regular match | Played |
| One | **Walkover** | The one fighter advances. No bout, no win or loss recorded |
| None | **Void** | Nobody is placed. Nothing is played |

A match is settled only once every feeder is settled, so a walkover or void can cascade into the next round. Walkovers and voids are shown to the administrator and spectators as passes, are not counted in the matches played, and are not rematch history.

In a full winners' bracket after round 1 every match has two participants, so passes occur in the winners' bracket only when challenge-in under-fills round 1. They occur in the loser's bracket whenever a bye or an earlier pass leaves a slot empty.

Example, 16 bracket with 13 fighters (3 byes): the three bye matches in winner's round 1 produce no loser. Of the four loser's round 1 matches, those fed by a bye match have fewer than two losers coming, so they become walkovers or voids. See Section 5.5 for a challenge-in example in the winners' bracket.

---

## 4. Pairing Methods

Every method produces round 1 as a Draft. The administrator can always adjust it by drag and drop before finalizing (REQUIREMENTS FR-2.4, FR-2.5).

```mermaid
flowchart TD
    Start["Registration complete"] --> Method{"Pairing method"}
    Method -->|Random| Rand["Shuffle fighters,<br/>fill bracket positions"]
    Method -->|Precedence| Prec["Sort by precedence,<br/>top seeds get byes,<br/>high plays low"]
    Method -->|Challenge-in| Chal["Fighters choose opponents<br/>in selection order"]
    Method -->|"Manual (Crown's choice)"| Man["All fighters start in an<br/>Unassigned list"]

    Chal --> Left["Unchosen fighters are paired randomly;<br/>a bye only if the count is odd"]
    Man --> Drop["Administrator drags fighters<br/>into match slots, including bye slots"]

    Rand --> Draft["Round 1 Draft"]
    Prec --> Draft
    Left --> Draft
    Drop --> Draft

    Draft --> Adjust["Optional drag and drop adjustments:<br/>swap, undo, reset"]
    Adjust --> Short{"Bye fighters short?"}
    Short -->|Yes| Warn["Shortage warning (Section 5.2)"]
    Short -->|No| Fin["Finalize round 1<br/>(acknowledge any findings)"]
    Warn --> Fin

    style Man fill:#7B1FA2,stroke:#4A148C,stroke-width:2px,color:#fff
    style Drop fill:#7B1FA2,stroke:#4A148C,stroke-width:2px,color:#fff
    style Fin fill:#1976D2,stroke:#0D47A1,stroke-width:2px,color:#fff
```

| Method | Who gets byes | Notes |
|---|---|---|
| Random | Chosen at random | Not every tournament draws randomly; see manual |
| Precedence | Highest-ranked fighters | Pairs high against low |
| Challenge-in | Only an odd leftover, after random pairing | The MOL closes the challenge phase; the selection pool is recorded in DEVELOPMENT_PLAN Section 7 |
| Manual | Whoever the administrator places in a bye slot | Finalize shows any empty-slot or duplicate-fighter finding, along with warnings; the administrator must acknowledge every finding before pairings freeze (explicit override, audit-logged) |

Because challenge-in pairs everyone, a 16/32/64/128 bracket can be under-filled in round 1; the empty positions become structural passes in later rounds (Section 3.6).

---

## 5. Byes

### 5.1 How byes work

- A bye is always a pass. The tournament fighter advances with no loss and is credited with a win, whether the bye is fought or unfought.
- **Fought bye:** the fighter fights a designated bye fighter in round 1, so they get no extra recovery time. The tournament fighter still gets the win; the actual outcome of the decided bout is recorded for reference only. A double kill is re-run like any other bout (FR-6.16). Bye fighters get no wins or losses.
- **Unfought bye:** a plain pass with no bout; the tournament fighter gets the win.
- **Bye pairing:** used when bye fighters run out. Two bye recipients fight each other and both advance, each credited with a win and no loss. This uses two bye slots, so each bye-pairing match covers two recipients. The two advancers are placed in different round-2 matches; see Section 5.4 for the wiring.
- Bye fighters never advance and receive no wins or losses.
- Because the minimum field is 8, byes never outnumber round 1 matches, so no match is bye against bye.
- Challenge-in pairs every entrant, so the bracket can be under-filled in round 1; those empty positions become structural passes in later rounds (Section 3.6).

### 5.2 Shortage of bye fighters

```mermaid
flowchart TD
    Start["Round 1 being built"] --> Need["Byes needed =<br/>bracket size minus tournament fighters"]
    Need --> Any{"Byes needed above 0?"}
    Any -->|No| Reg["Regular matches only"]
    Any -->|Yes| Enough{"Bye fighters at least<br/>byes needed?"}
    Enough -->|Yes| Fought["Every bye is a fought bye"]
    Enough -->|No| Short["Shortage =<br/>byes needed minus bye fighters"]
    Short --> Warn["Warning: byes needed, bye fighters<br/>available, and what will result"]
    Warn --> Choice{"Administrator chooses"}
    Choice -->|"Register more bye fighters"| Need
    Choice -->|"Bye pairing (default)"| BP["Shortage divided by 2, rounded down:<br/>bye-pairing matches<br/>One left over: unfought bye"]
    Choice -->|"Unfought byes"| UF["Every shortage recipient<br/>gets an unfought bye"]
    Choice -->|Cancel| Cancel["Back to setup"]

    Fought --> Rest["Remaining fighters play regular matches"]
    BP --> Rest
    UF --> Rest
    Reg --> Done["Round 1 Draft complete"]
    Rest --> Done

    style Short fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style BP fill:#F57C00,stroke:#E65100,stroke-width:2px,color:#fff
    style Done fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
```

Challenge-in does not use this flow: it pairs every entrant (randomly for leftovers) and gives a bye only when the count is odd (Section 4). If the bracket is under-filled, the empty positions are resolved as structural passes, not as bye-fighter shortages (Section 3.6).

### 5.3 Worked examples

All of these use a bracket padded to the next power of two with standard pairing. Round 1 has `bracket size ÷ 2` matches. The challenge-in under-fill example is in Section 5.5.

**13 fighters, 3 bye fighters (16 bracket, 3 byes)**

| Round 1 matches (8) | Fighters | Advancing |
|---|---|---|
| 3 fought byes | 3 | 3 |
| 5 regular matches | 10 | 5 |
| Total | 13 | 8 |

**13 fighters, 1 bye fighter (16 bracket, 3 byes, shortage of 2; wiring in Section 5.4)**

| Round 1 matches (7 played, filling 8 round 2 slots) | Fighters | Advancing |
|---|---|---|
| 1 fought bye | 1 | 1 |
| 1 bye-pairing match | 2 | 2 (both) |
| 5 regular matches | 10 | 5 |
| Total | 13 | 8 |

**15 fighters, no bye fighters (16 bracket, 1 bye)**: 1 unfought bye plus 7 regular matches, 8 advance.

**20 fighters, 12 bye fighters (32 bracket, 12 byes)**: 12 fought byes plus 4 regular matches (8 fighters), 16 advance.

**47 fighters (64 bracket, 17 byes)**: 17 byes plus 15 regular matches (30 fighters), 32 advance.

**83 fighters (128 bracket, 45 byes)**: 45 byes plus 19 regular matches (38 fighters), 64 advance.

### 5.4 Bye-pairing wiring (13 fighters, 1 bye fighter)

The three bye recipients are A, B, and C. A fights the bye fighter (a fought bye). B and C are paired with each other (a bye-pairing); both advance. The other 10 fighters play five regular matches. Seven matches are played and fill all eight round-2 slots.

A bye-pairing collapses two round-1 positions into one match, so its two advancers must go to **different** round-2 matches; otherwise they would meet each other again in round 2. The engine pairs recipients whose normal round-1 positions feed different round-2 matches. In this example the bye-pairing occupies position 1 and collapses position 3:

| Round 1 position | Match | Feeds |
|---|---|---|
| 1 | **Bye-pairing: B vs C** (both advance) | B -> R2 match 1 slot 1; C -> R2 match 2 slot 1 |
| 2 | Regular | R2 match 1 slot 2 |
| 3 | *(omitted, collapsed into position 1)* | — |
| 4 | Regular | R2 match 2 slot 2 |
| 5 | **Fought bye: A vs bye fighter** (A advances) | R2 match 3 slot 1 |
| 6 | Regular | R2 match 3 slot 2 |
| 7 | Regular | R2 match 4 slot 1 |
| 8 | Regular | R2 match 4 slot 2 |

The eight round-2 slots are B, winner of position 2, C, winner of position 4, A, winner of position 6, winner of position 7, and winner of position 8. No slot is filled twice and neither bye-pairing advancer meets the other in round 2. The omitted position 3 leaves a gap in `matches.position`; the UI and queries order by position and do not assume positions are contiguous.

This is the one case where round 1 is not a simple one-match-per-position layout. The full graph is still built up front; the bye-pairing match simply carries a second advancement pointer (`winnerTo2`). The Grand Finals reset match is the other exception: it is inserted after GF1 when the one-loss finalist wins.

### 5.5 Challenge-in under-filled winners' bracket (10 fighters)

Challenge-in pairs every entrant (FR-2.3.1). With 10 fighters, five round-1 matches are played and no round-1 bye is needed (a bye is used only for an odd leftover). The 16 bracket has eight round-1 positions, so positions 6 to 8 are empty.

| Round 1 position | Match | Feeds |
|---|---|---|
| 1 | Regular | R2 match 1 slot 1 |
| 2 | Regular | R2 match 1 slot 2 |
| 3 | Regular | R2 match 2 slot 1 |
| 4 | Regular | R2 match 2 slot 2 |
| 5 | Regular | R2 match 3 slot 1 |
| 6 | *(empty)* | R2 match 3 slot 2 |
| 7 | *(empty)* | R2 match 4 slot 1 |
| 8 | *(empty)* | R2 match 4 slot 2 |

Round 2 therefore contains two real matches (positions 1 v 2 and 3 v 4), one walkover (position 5, because position 6 is empty), and one void (positions 7 and 8 are both empty). The walkover winner and the two real-match winners advance to round 3; the void produces nothing. Round 3 then has one real match and one walkover (the round-2 walkover winner against the void), and round 4 is played between the two remaining winners. The five round-1 losers enter the loser's bracket, where the same pass rules apply (Section 3.6).

The exact positions occupied by the five matches depend on how the pairings are placed; the example assumes they fill positions 1 to 5. Whatever the placement, three positions are empty and the round-2 matches they feed resolve as passes.

---

## 6. Rematch Avoidance

Winner's bracket pairings are fixed by bracket position and are never rearranged (REQUIREMENTS FR-5.4.1). Avoidance applies only where fighters who just lost in the winner's bracket drop into a loser's bracket drop-in round.

```mermaid
flowchart TD
    Start["Drop-in round being generated"] --> Inputs["Dropped fighters and waiting<br/>loser's bracket survivors known"]
    Inputs --> Try["Solve minimum-cost assignment<br/>(Hungarian algorithm)"]
    Try --> Count["Minimum total rematches"]
    Count --> Zero{"Zero-rematch<br/>assignment exists?"}
    Zero -->|Yes| Use["Use that assignment"]
    Zero -->|No| Best["Use the minimum-rematch assignment"]
    Best --> Flag["Flag each remaining rematch<br/>to the administrator"]
    Use --> Draft["Round Draft"]
    Flag --> Draft
    Draft --> Manual["Administrator may still swap fighters<br/>within the same round and bracket"]

    style Zero fill:#FFA726,stroke:#EF6C00,stroke-width:2px,color:#000
    style Flag fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
```

Rematches are flagged, never blocked.

---

## 7. Administrator and Spectator Workflows

### 7.1 Administrator (Minister of the Lists)

The administrator is the Minister of the Lists (MOL), who runs the tournament and keeps its records. The Crown and marshals give input, but the MOL operates the system.

```mermaid
flowchart TD
    Start["Open admin UI, enter PIN"] --> Setup["Create tournament"]
    Setup --> Register["Register tournament fighters and bye fighters<br/>(name, precedence, Chivalry status)"]
    Register --> Over{"More than 128 tournament fighters?"}
    Over -->|Yes| Pools["Qualifying pools (Section 11)"]
    Over -->|No| Options
    Pools --> Options["Choose pairing method and<br/>bye shortage mode"]
    Options --> Round1["Round 1 Draft generated or built by hand"]
    Round1 --> Loop["Round loop (Section 2)"]
    Loop --> Edit["Adjust pairings by drag and drop"]
    Edit --> Finalize["Finalize round<br/>(show and acknowledge any findings)"]
    Finalize --> Record["Record decided results as bouts finish<br/>(double kill: re-run, do not record)"]
    Record --> FinishResults["Finalize results"]
    FinishResults --> More{"Tournament over?"}
    More -->|No| Loop
    More -->|Yes| Final["View champion, standings, and summary"]

    style Edit fill:#7B1FA2,stroke:#4A148C,stroke-width:2px,color:#fff
    style Finalize fill:#1976D2,stroke:#0D47A1,stroke-width:2px,color:#fff
    style FinishResults fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style Final fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
```

The drag-and-drop panel (REQUIREMENTS FR-2.4):

```mermaid
flowchart TD
    Drag["Drag a fighter from a slot or the Unassigned list"] --> Drop["Drop on another slot"]
    Drop --> Valid{"Valid swap?"}
    Valid -->|"Same slot or self pairing"| Reject["Rejected"]
    Valid -->|"Round not Draft"| Frozen["Rejected: pairings are frozen"]
    Valid -->|Yes| Apply["Swap applied atomically"]
    Apply --> Check{"Rematch or bye warning?"}
    Check -->|Yes| Badge["Warning badge on the affected match"]
    Check -->|No| Next["Ready for more changes"]
    Badge --> Next
    Next --> Undo["Undo last manual change<br/>or Reset to Generated"]

    style Apply fill:#7B1FA2,stroke:#4A148C,stroke-width:2px,color:#fff
    style Badge fill:#FFA726,stroke:#EF6C00,stroke-width:2px,color:#000
```

Undo and Reset to Generated are server-side calls that carry the round's expected pairing version; a stale request is rejected (`409 STALE_STATE`) and the client resynchronizes. Every swap, assignment, undo, and reset is audit-logged. Undo reverts only the most recent swap or assignment if no later change has superseded it; Reset restores the snapshot saved when the round was generated (or is disabled when there is no snapshot).

### 7.2 Spectator

```mermaid
flowchart TD
    Start["Open the spectator page on the local network"] --> View["View bracket"]
    View --> Choose{"What to view?"}
    Choose -->|"Winner's bracket"| W["Winner's bracket"]
    Choose -->|"Loser's bracket"| L["Loser's bracket"]
    Choose -->|"Current matches"| C["Matches in the finalized round"]
    Choose -->|Fighters| F["Fighter list and status"]
    W --> Live["Live updates"]
    L --> Live
    C --> Live
    F --> Live
    Live --> Seen["A round appears only once it is finalized,<br/>and results appear as they are recorded"]
    Seen --> View

    style View fill:#1976D2,stroke:#0D47A1,stroke-width:2px,color:#fff
    style Live fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
```

---

## 8. Grand Finals

The undefeated winner's bracket champion (0 losses) meets the loser's bracket champion (1 loss). The Grand Finals continues until one finalist has 2 losses. If the one-loss finalist wins the first match (GF1), both finalists have 1 loss and the bracket-reset match (GF2) is always played; there is no setting to skip it (FR-4.7).

```mermaid
flowchart LR
    WC["Winner's champion<br/>0 losses"] --> GF1["Grand Finals match 1"]
    LC["Loser's champion<br/>1 loss"] --> GF1
    GF1 --> R1{"Who wins?"}
    R1 -->|"Winner's champion"| Champ1["Winner's champion<br/>is the tournament champion<br/>(loser has 2 losses)"]
    R1 -->|"Loser's champion"| GF2["Bracket reset match (GF2)<br/>Both fighters now have 1 loss"]
    GF2 --> R2{"Who wins?"}
    R2 -->|"Either finalist"| Champ3["Winner is the<br/>tournament champion<br/>(loser has 2 losses)"]

    style WC fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style LC fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style GF2 fill:#FFA726,stroke:#EF6C00,stroke-width:2px,color:#000
    style Champ1 fill:#F57C00,stroke:#E65100,stroke-width:2px,color:#fff
    style Champ3 fill:#F57C00,stroke:#E65100,stroke-width:2px,color:#fff
```

A double kill in either Grand Finals match is not a result: the match is re-run until a winner and loser are declared (FR-6.16). A tournament ends only when one finalist has 2 losses.

---

## 9. Real-time Updates

```mermaid
sequenceDiagram
    participant Admin
    participant Server
    participant DB as SQLite
    participant Spectators

    Admin->>Server: Record decided result<br/>(a double kill is re-run; not recorded)
    Server->>DB: Save provisional result
    DB-->>Server: Committed
    Server-->>Admin: Acknowledged
    Server-->>Spectators: Event: match result (SSE)

    Admin->>Server: Finalize results
    Server->>DB: One transaction: lock results,<br/>advance, drop, eliminate,<br/>generate next Draft
    DB-->>Server: Committed
    Server-->>Admin: Round completed, next Draft ready
    Server-->>Spectators: Events: round status, bracket progression
    Note over Server,Spectators: The next Draft is not sent to spectators<br/>until it is finalized
```

Every result is committed before it is acknowledged, so a server restart loses nothing (NFR-3.2). All traffic, including SSE streams, is served over HTTPS. Clients reconnect and resynchronize automatically; admin clients also resynchronize on a stale pairing or pool version after another admin device edits.

---

## 10. Size Comparison

| Bracket | Fighters | Winner's rounds | Loser's rounds | Rounds as played | Matches (with reset match if needed) |
|---|---|---|---|---|---|
| 16 | 8 to 16 | 4 | 6 | 8 | 30 (31) |
| 32 | 17 to 32 | 5 | 8 | 10 | 62 (63) |
| 64 | 33 to 64 | 6 | 10 | 12 | 126 (127) |
| 128 | 65 to 128 | 7 | 12 | 14 | 254 (255) |

**Rough time estimate.** Duration is roughly `matches × minutes per match ÷ rings`. At about 6 minutes per match including changeover:

| Bracket | 1 ring | 4 rings |
|---|---|---|
| 16 | about 3 hours | under 1 hour |
| 32 | about 6 hours | about 1.5 hours |
| 64 | about 12.5 hours | about 3 hours |
| 128 | about 25 hours | about 6.5 hours |

These are planning figures only. Ring assignment and scheduling are out of scope (REQUIREMENTS Section 7). Match counts include byes that are fought; unfought byes and bye-pairing matches reduce the total slightly. Challenge-in can leave round 1 under-filled, and the empty positions become passes in later rounds, so the played match count can be lower still.

Performance targets and display modes by size are in REQUIREMENTS NFR-1.x and FR-9.3.

---

## 11. Qualifying Pools (More Than 128 Fighters)

When more than 128 tournament fighters are registered, a qualifying round robin cuts the field to exactly 128 before round 1 (REQUIREMENTS Section 2.3.1, FR-10.x). The 128 bracket then has no byes. The default maximum field is 256; the administrator may raise it to 384.

### 11.1 Pool layout

Let N be the number of tournament fighters.

| Fighters (N) | Pools | Who is in a pool | Who skips | Advance from each pool |
|---|---|---|---|---|
| 129 to 192 | N − 128 pools of 3 | The lowest-precedence 3 × (N − 128) fighters | The rest | Top 2 |
| 193 to 255 | 64 pools of 3 and 4 | Everyone | Nobody | Top 2 |
| 256 | 64 pools of 4 | Everyone | Nobody | Top 2 |
| 257 to 319 | 64 pools of 4 and 5 | Everyone | Nobody | Top 2 |
| 320 | 64 pools of 5 | Everyone | Nobody | Top 2 |
| 321 to 384 | 64 pools of 5 and 6 | Everyone | Nobody | Top 2 |

Each pool cuts the field by (pool size − 2), and the fighters who skip the pools plus 2 per pool always total 128.

Examples:

| Fighters | Pools | Fighters who skip | Advance | Qualifying bouts |
|---|---|---|---|---|
| 129 | 1 pool of 3 | 126 | 126 + 2 = 128 | 3 |
| 150 | 22 pools of 3 | 84 | 84 + 44 = 128 | 66 |
| 192 | 64 pools of 3 | 0 | 128 | 192 |
| 230 | 38 pools of 4, 26 pools of 3 | 0 | 128 | 306 |
| 256 | 64 pools of 4 | 0 | 128 | 384 |
| 320 | 64 pools of 5 | 0 | 128 | 640 |
| 384 | 64 pools of 6 | 0 | 128 | 960 |

A pool of 3 has 3 bouts, 4 has 6, 5 has 10, and 6 has 15.

### 11.2 Flow

```mermaid
flowchart TD
    Reg["Registration complete,<br/>more than 128 tournament fighters"] --> Max{"Within the maximum field size?<br/>(default 256, up to 384)"}
    Max -->|No| Rej["Rejected: show the maximum"]
    Max -->|Yes| Lay["Compute pool layout (Section 11.1)"]
    Lay --> Seed["Snake seed fighters into pools by precedence"]
    Seed --> Draft["Pools in Draft, hidden from spectators<br/>Administrator may drag fighters between pools"]
    Draft --> FinPools["Finalize pools<br/>(locks registration and membership,<br/>visible to spectators)"]
    FinPools --> Bouts["Record decided pool bouts<br/>(a double kill is re-run; not recorded)"]
    Bouts --> Tie{"Any tie spanning<br/>an advancing place?"}
    Tie -->|Yes| SD["Finite single-elimination<br/>sudden-death mini-bracket created;<br/>administrator records it"]
    SD --> Resolved["Tie resolved"]
    Tie -->|No| Resolved
    Resolved --> All{"Every pool resolved?"}
    All -->|No| Bouts
    All -->|Yes| FinRes["Finalize pool results<br/>(cannot be undone)"]
    FinRes --> Adv["Top 2 of each pool advance<br/>Others listed as Eliminated in qualifying"]
    Adv --> Entry["128 entrants: advancers plus fighters who skipped"]
    Entry --> R1["Round 1 pairing (Section 4)<br/>Avoid pool-mates, warn if unavoidable"]
    R1 --> Loop["Round loop (Section 2)"]

    style FinRes fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style Adv fill:#1976D2,stroke:#0D47A1,stroke-width:2px,color:#fff
    style Loop fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
```

### 11.3 Pool standings and tiebreaks

There are no ties in the double-elimination bracket itself: every bracket match has a winner and a loser. Ties can arise only before the bracket, in qualifying pool standings, where fighters can finish with equal win counts.

1. Rank by number of wins.
2. If exactly two fighters are tied, their head-to-head result decides.
3. Any tie among three or more fighters, or any tie that spans the last advancing place (including four or more tied fighters in pools of 4 to 6), is settled by sudden-death bouts in a **finite single-elimination mini-bracket**:
   - All fighters in the tied group enter. Order them by precedence (random for unseeded fighters), giving byes to the highest precedence as needed.
   - The mini-bracket finishes in at most `k − 1` bouts for `k` tied fighters. When two advancing places are at stake, the finalists take them; when one place is at stake, the winner takes it.
   - The system creates the bouts (`bout_type = 'tiebreak'`) and the administrator records the results. Tiebreak bouts are excluded from pool standings and never count toward the two-loss rule.
4. Ties that do not affect an advancing place need no extra bouts; order them by precedence (random for unseeded fighters) for `final_rank`.
5. Pool results never count as losses toward the two-loss rule.
6. No pool bout or tiebreak bout ends in a tie: a double kill is re-run until a winner and loser are declared (FR-6.16). The standings ties above are ties on win counts between fighters, not tied bouts.

Pool schedules are arranged in rounds with each fighter in at most one bout per round: a pool of 3 has 3 rounds of 1 bout, a pool of 4 has 3 rounds of 2 bouts, a pool of 5 has 5 rounds of 2 bouts, and a pool of 6 has 5 rounds of 3 bouts. In a pool of 3, one fighter rests each round.

### 11.4 Size and time

| Fighters | Qualifying bouts | Bracket matches (with reset match if needed) | Total | 1 ring (6 min per bout) | 4 rings |
|---|---|---|---|---|---|
| 192 | 192 | 254 (255) | about 447 | about 45 hours | about 11 hours |
| 256 | 384 | 254 (255) | about 639 | about 64 hours | about 16 hours |
| 384 | 960 | 254 (255) | about 1,215 | about 122 hours | about 30 hours |

The pool stage alone takes about 19, 38, and 96 hours on one ring (or about 5, 10, and 24 hours on four rings). These are planning figures only; ring assignment and scheduling are out of scope (REQUIREMENTS Section 7). They show why the default maximum is 256: the pool stage grows quickly beyond that (960 bouts at 384), and larger fields need many rings to finish in a day.

---

**Document End**
