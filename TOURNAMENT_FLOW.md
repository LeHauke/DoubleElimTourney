# SCA Heavy Combat Tournament System
## Tournament Flow and Visual Diagrams

**Version:** 2.0
**Date:** 2026-02-23
**Enhancement:** 128 Fighter Support with Dynamic Bracket Sizing

---

## 1. Tournament Lifecycle Flow

```mermaid
stateDiagram-v2
    [*] --> Setup: Create Tournament
    Setup --> Setup: Register Fighters
    Setup --> Setup: Configure Settings
    Setup --> BracketGeneration: Generate Bracket
    
    BracketGeneration --> InProgress: Start Tournament
    
    InProgress --> InProgress: Record Match Results
    InProgress --> InProgress: Advance Rounds
    InProgress --> GrandFinals: Reach Finals
    
    GrandFinals --> BracketReset: Loser's Champion Wins
    BracketReset --> Completed: Final Match Complete
    GrandFinals --> Completed: Winner's Champion Wins
    
    Completed --> [*]
    
    note right of Setup
        - Add/Edit/Remove Fighters
        - Select Pairing Strategy
        - Configure Tournament Settings
    end note
    
    note right of InProgress
        - Record match results
        - Fighters move between brackets
        - System prevents rematches
        - Progress through rounds
    end note
    
    note right of GrandFinals
        - Winner's Champion vs Loser's Champion
        - May require bracket reset
    end note
```

---

## 2. Double Elimination Bracket Structure

### 2.1 Dynamic Bracket Size Selection

```mermaid
flowchart TD
    Start[Fighter Registration Complete] --> Count{Fighter Count?}
    
    Count -->|2-16 Fighters| B16[16-Fighter Bracket<br/>0-14 Byes Needed]
    Count -->|17-32 Fighters| B32[32-Fighter Bracket<br/>0-15 Byes Needed]
    Count -->|33-64 Fighters| B64[64-Fighter Bracket<br/>0-31 Byes Needed]
    Count -->|65-128 Fighters| B128[128-Fighter Bracket<br/>0-63 Byes Needed]
    
    B16 --> Generate[Generate Bracket Structure]
    B32 --> Generate
    B64 --> Generate
    B128 --> Generate
    
    Generate --> Distribute[Distribute Byes<br/>Across Rounds]
    Distribute --> Ready[Bracket Ready]
    
    style B16 fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style B32 fill:#1976D2,stroke:#0D47A1,stroke-width:2px,color:#fff
    style B64 fill:#F57C00,stroke:#E65100,stroke-width:2px,color:#fff
    style B128 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
```

### 2.2 16-Fighter Bracket Structure (Sweet 16)

**Winner's Bracket:** 4 rounds (Sweet 16 → Elite 8 → Semi-Finals → Finals)
**Loser's Bracket:** 6 rounds (alternating between receiving new losers and advancing existing fighters)

```mermaid
graph TD
    subgraph Winners Bracket - 4 Rounds
        W1[Sweet 16<br/>8 Matches] --> W2[Elite 8<br/>4 Matches]
        W2 --> W3[Semi-Finals<br/>2 Matches]
        W3 --> W4[Finals<br/>1 Match]
        W4 --> GF[Grand Finals]
    end
    
    subgraph Losers Bracket - 6 Rounds
        W1 -.Losers.-> L1[Losers R1<br/>4 Matches]
        L1 --> L2[Losers R2<br/>4 Matches]
        W2 -.Losers.-> L2
        L2 --> L3[Losers R3<br/>2 Matches]
        L3 --> L4[Losers R4<br/>2 Matches]
        W3 -.Losers.-> L4
        L4 --> L5[Losers R5<br/>1 Match]
        L5 --> L6[Losers Finals<br/>1 Match]
        W4 -.Losers.-> L6
        L6 --> GF
    end
    
    GF --> Champion[Tournament<br/>Champion]
    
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
    style Champion fill:#F57C00,stroke:#E65100,stroke-width:2px,color:#fff
```

### 2.3 32-Fighter Bracket Structure

**Winner's Bracket:** 5 rounds (Round of 32 → Sweet 16 → Elite 8 → Semi-Finals → Finals)
**Loser's Bracket:** 8 rounds (alternating between receiving new losers and advancing existing fighters)

```mermaid
graph TD
    subgraph Winners Bracket - 5 Rounds
        W1[Round of 32<br/>16 Matches] --> W2[Sweet 16<br/>8 Matches]
        W2 --> W3[Elite 8<br/>4 Matches]
        W3 --> W4[Semi-Finals<br/>2 Matches]
        W4 --> W5[Finals<br/>1 Match]
        W5 --> GF[Grand Finals]
    end
    
    subgraph Losers Bracket - 8 Rounds
        W1 -.Losers.-> L1[Losers R1<br/>8 Matches]
        L1 --> L2[Losers R2<br/>8 Matches]
        W2 -.Losers.-> L2
        L2 --> L3[Losers R3<br/>4 Matches]
        L3 --> L4[Losers R4<br/>4 Matches]
        W3 -.Losers.-> L4
        L4 --> L5[Losers R5<br/>2 Matches]
        L5 --> L6[Losers R6<br/>2 Matches]
        W4 -.Losers.-> L6
        L6 --> L7[Losers R7<br/>1 Match]
        L7 --> L8[Losers Finals<br/>1 Match]
        W5 -.Losers.-> L8
        L8 --> GF
    end
    
    GF --> Champion[Tournament<br/>Champion]
    
    style W1 fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style W2 fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style W3 fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style W4 fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style W5 fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style L1 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L2 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L3 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L4 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L5 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L6 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L7 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L8 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style GF fill:#F57C00,stroke:#E65100,stroke-width:2px,color:#fff
    style Champion fill:#F57C00,stroke:#E65100,stroke-width:2px,color:#fff
```

### 2.4 64-Fighter Bracket Structure

**Winner's Bracket:** 6 rounds (Round of 64 → Round of 32 → Sweet 16 → Elite 8 → Semi-Finals → Finals)
**Loser's Bracket:** 10 rounds (alternating between receiving new losers and advancing existing fighters)

```mermaid
graph TD
    subgraph Winners Bracket - 6 Rounds
        W1[Round of 64<br/>32 Matches] --> W2[Round of 32<br/>16 Matches]
        W2 --> W3[Sweet 16<br/>8 Matches]
        W3 --> W4[Elite 8<br/>4 Matches]
        W4 --> W5[Semi-Finals<br/>2 Matches]
        W5 --> W6[Finals<br/>1 Match]
        W6 --> GF[Grand Finals]
    end
    
    subgraph Losers Bracket - 10 Rounds
        W1 -.Losers.-> L1[Losers R1<br/>16 Matches]
        L1 --> L2[Losers R2<br/>16 Matches]
        W2 -.Losers.-> L2
        L2 --> L3[Losers R3<br/>8 Matches]
        L3 --> L4[Losers R4<br/>8 Matches]
        W3 -.Losers.-> L4
        L4 --> L5[Losers R5<br/>4 Matches]
        L5 --> L6[Losers R6<br/>4 Matches]
        W4 -.Losers.-> L6
        L6 --> L7[Losers R7<br/>2 Matches]
        L7 --> L8[Losers R8<br/>2 Matches]
        W5 -.Losers.-> L8
        L8 --> L9[Losers R9<br/>1 Match]
        L9 --> L10[Losers Finals<br/>1 Match]
        W6 -.Losers.-> L10
        L10 --> GF
    end
    
    GF --> Champion[Tournament<br/>Champion]
    
    style W1 fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style W2 fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style W3 fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style W4 fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style W5 fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style W6 fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style L1 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L2 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L3 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L4 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L5 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L6 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L7 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L8 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L9 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L10 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style GF fill:#F57C00,stroke:#E65100,stroke-width:2px,color:#fff
    style Champion fill:#F57C00,stroke:#E65100,stroke-width:2px,color:#fff
```

### 2.5 128-Fighter Bracket Structure

**Winner's Bracket:** 7 rounds (Round of 128 → Round of 64 → Round of 32 → Sweet 16 → Elite 8 → Semi-Finals → Finals)
**Loser's Bracket:** 12 rounds (alternating between receiving new losers and advancing existing fighters)

```mermaid
graph TD
    subgraph Winners Bracket - 7 Rounds
        W1[Round of 128<br/>64 Matches] --> W2[Round of 64<br/>32 Matches]
        W2 --> W3[Round of 32<br/>16 Matches]
        W3 --> W4[Sweet 16<br/>8 Matches]
        W4 --> W5[Elite 8<br/>4 Matches]
        W5 --> W6[Semi-Finals<br/>2 Matches]
        W6 --> W7[Finals<br/>1 Match]
        W7 --> GF[Grand Finals]
    end
    
    subgraph Losers Bracket - 12 Rounds
        W1 -.Losers.-> L1[Losers R1<br/>32 Matches]
        L1 --> L2[Losers R2<br/>32 Matches]
        W2 -.Losers.-> L2
        L2 --> L3[Losers R3<br/>16 Matches]
        L3 --> L4[Losers R4<br/>16 Matches]
        W3 -.Losers.-> L4
        L4 --> L5[Losers R5<br/>8 Matches]
        L5 --> L6[Losers R6<br/>8 Matches]
        W4 -.Losers.-> L6
        L6 --> L7[Losers R7<br/>4 Matches]
        L7 --> L8[Losers R8<br/>4 Matches]
        W5 -.Losers.-> L8
        L8 --> L9[Losers R9<br/>2 Matches]
        L9 --> L10[Losers R10<br/>2 Matches]
        W6 -.Losers.-> L10
        L10 --> L11[Losers R11<br/>1 Match]
        L11 --> L12[Losers Finals<br/>1 Match]
        W7 -.Losers.-> L12
        L12 --> GF
    end
    
    GF --> Champion[Tournament<br/>Champion]
    
    style W1 fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style W2 fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style W3 fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style W4 fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style W5 fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style W6 fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style W7 fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style L1 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L2 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L3 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L4 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L5 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L6 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L7 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L8 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L9 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L10 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L11 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style L12 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style GF fill:#F57C00,stroke:#E65100,stroke-width:2px,color:#fff
    style Champion fill:#F57C00,stroke:#E65100,stroke-width:2px,color:#fff
```

### 2.6 Bracket Progression Rules

```mermaid
flowchart TD
    Start[Match Completed] --> Winner{Winner?}
    
    Winner -->|Winner's Bracket| WB[Stay in Winner's Bracket]
    Winner -->|Loser's Bracket| LB[Stay in Loser's Bracket]
    
    Start --> Loser{Loser?}
    
    Loser -->|From Winner's Bracket| MoveToLosers[Move to Loser's Bracket<br/>losses = 1]
    Loser -->|From Loser's Bracket| Eliminate[Eliminate from Tournament<br/>losses = 2]
    
    WB --> NextRound[Advance to Next Round]
    LB --> NextRound
    MoveToLosers --> NextRound
    Eliminate --> End[Tournament Over for Fighter]
    
    NextRound --> CheckRound{All Matches<br/>Complete?}
    CheckRound -->|Yes| GenerateNext[Generate Next Round]
    CheckRound -->|No| Wait[Wait for Other Matches]
    
    GenerateNext --> CheckFinals{Grand Finals?}
    CheckFinals -->|Yes| GrandFinals[Grand Finals Match]
    CheckFinals -->|No| PairFighters[Pair Fighters for Next Round]
    
    style MoveToLosers fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style Eliminate fill:#B71C1C,stroke:#7F0000,stroke-width:2px,color:#fff
    style GrandFinals fill:#F57C00,stroke:#E65100,stroke-width:2px,color:#fff
```

---

## 3. Pairing Strategies

### 3.1 Random Pairing Flow

```mermaid
flowchart TD
    Start[Register Tournament Fighters] --> RegisterBye[Register Bye Fighters if Needed]
    RegisterBye --> Count{Tournament Fighter Count}
    
    Count -->|2-16| CalcByes16[Calculate Bye Fights Needed<br/>bye_fights = 16 - count]
    Count -->|17-32| CalcByes32[Calculate Bye Fights Needed<br/>bye_fights = 32 - count]
    Count -->|33-64| CalcByes64[Calculate Bye Fights Needed<br/>bye_fights = 64 - count]
    Count -->|65-128| CalcByes128[Calculate Bye Fights Needed<br/>bye_fights = 128 - count]
    Count -->|More than 128| Error[Error: Max 128 fighters]
    
    CalcByes16 --> CheckShortage{Enough Bye<br/>Fighters?}
    CalcByes32 --> CheckShortage
    CalcByes64 --> CheckShortage
    CalcByes128 --> CheckShortage
    
    CheckShortage -->|Yes| Shuffle[Shuffle Tournament Fighter List]
    CheckShortage -->|No| CreateByePairing[Create Bye-Pairing Matches<br/>Both Fighters Advance]
    
    CreateByePairing --> Shuffle
    Shuffle --> PairWithByes[Pair Tournament Fighters<br/>with Available Bye Fighters]
    PairWithByes --> Remaining[Remaining Tournament Fighters]
    
    Remaining --> Pair[Randomly Pair Tournament Fighters]
    Pair --> Validate{Valid Pairings?}
    
    Validate -->|Yes| CreateMatches[Create Initial Matches<br/>Bye-Pairing + Bye Fights + Regular]
    Validate -->|No| Shuffle
    
    CreateMatches --> Note[Note: Bye fights may span<br/>into second round if needed]
    Note --> BracketReady[Bracket Ready<br/>16/32/64/128 Fighter Bracket]
    
    style CalcByes16 fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style CalcByes32 fill:#1976D2,stroke:#0D47A1,stroke-width:2px,color:#fff
    style CalcByes64 fill:#F57C00,stroke:#E65100,stroke-width:2px,color:#fff
    style CalcByes128 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style CreateByePairing fill:#FFA726,stroke:#EF6C00,stroke-width:2px,color:#000
    style PairWithByes fill:#FF6F00,stroke:#E65100,stroke-width:2px,color:#fff
    style BracketReady fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
```

### 3.2 Precedence-Based Pairing Flow

```mermaid
flowchart TD
    Start[Register Tournament Fighters with Rankings] --> RegisterBye[Register Bye Fighters]
    RegisterBye --> Sort[Sort by Ranking/Precedence]
    
    Sort --> Count{Tournament Fighter Count}
    Count -->|2-16| CalcByes16[Calculate Bye Fights Needed<br/>bye_fights = 16 - count]
    Count -->|17-32| CalcByes32[Calculate Bye Fights Needed<br/>bye_fights = 32 - count]
    Count -->|33-64| CalcByes64[Calculate Bye Fights Needed<br/>bye_fights = 64 - count]
    Count -->|65-128| CalcByes128[Calculate Bye Fights Needed<br/>bye_fights = 128 - count]
    Count -->|More than 128| Error[Error: Max 128 fighters]
    
    CalcByes16 --> CheckShortage{Enough Bye<br/>Fighters?}
    CalcByes32 --> CheckShortage
    CalcByes64 --> CheckShortage
    CalcByes128 --> CheckShortage
    
    CheckShortage -->|Yes| TopSeeds[Pair Highest Ranked Fighters<br/>with Bye Fighters]
    CheckShortage -->|No| CreateByePairing[Create Bye-Pairing Matches<br/>Highest Seeds Paired<br/>Both Advance]
    
    CreateByePairing --> TopSeeds
    TopSeeds --> Remaining[Remaining Tournament Fighters]
    
    Remaining --> Pair[Pair High vs Low Seeds<br/>1 vs N, 2 vs N-1, etc.]
    Pair --> CreateMatches[Create Initial Matches<br/>Bye-Pairing + Bye Fights + Regular]
    
    CreateMatches --> Note[Note: Bye fights may span<br/>into second round if needed]
    Note --> BracketReady[Bracket Ready<br/>16/32/64/128 Fighter Bracket]
    
    style CalcByes16 fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style CalcByes32 fill:#1976D2,stroke:#0D47A1,stroke-width:2px,color:#fff
    style CalcByes64 fill:#F57C00,stroke:#E65100,stroke-width:2px,color:#fff
    style CalcByes128 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style CreateByePairing fill:#FFA726,stroke:#EF6C00,stroke-width:2px,color:#000
    style TopSeeds fill:#FF6F00,stroke:#E65100,stroke-width:2px,color:#fff
    style Pair fill:#FF8F00,stroke:#EF6C00,stroke-width:2px,color:#000
    style BracketReady fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
```

### 3.3 Challenge-Based Pairing Flow

```mermaid
flowchart TD
    Start[Register Tournament Fighters] --> RegisterBye[Register Bye Fighters]
    RegisterBye --> Enable[Enable Challenge Mode]
    
    Enable --> Select[Tournament Fighters Select Opponents]
    Select --> Record[Record Challenges]
    
    Record --> Check{All Tournament Fighters<br/>Paired?}
    
    Check -->|No| Remaining[Identify Unpaired Tournament Fighters]
    Remaining --> CheckShortage{Enough Bye<br/>Fighters?}
    CheckShortage -->|Yes| AutoPair[Auto-pair Remaining<br/>with Bye Fighters]
    CheckShortage -->|No| CreateByePairing[Create Bye-Pairing Matches<br/>Both Advance]
    
    CreateByePairing --> Validate
    AutoPair --> Validate
    
    Check -->|Yes| Validate{Valid Pairings?}
    
    Validate -->|No| Resolve[Resolve Conflicts]
    Resolve --> Select
    
    Validate -->|Yes| CalcByes[Calculate Bye Fights if Needed]
    CalcByes --> CreateMatches[Create Initial Matches<br/>Bye-Pairing + Bye Fights + Regular]
    
    CreateMatches --> Note[Note: Bye fights may span<br/>into second round if needed]
    Note --> BracketReady[Bracket Ready<br/>16/32/64/128 Fighter Bracket]
    
    style Select fill:#FFA726,stroke:#EF6C00,stroke-width:2px,color:#000
    style CreateByePairing fill:#F57C00,stroke:#E65100,stroke-width:2px,color:#fff
    style AutoPair fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style BracketReady fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
```

### 3.4 Bye-Pairing Flow (Insufficient Bye Fighters)

```mermaid
flowchart TD
    Start[Bracket Generation Started] --> Count[Count Tournament Fighters<br/>and Bye Fighters]
    
    Count --> CalcNeeded[Calculate Byes Needed:<br/>bracket_size - tournament_fighters<br/>bracket_size in 16, 32, 64, 128]
    
    CalcNeeded --> Compare{Bye Fighters >= Byes Needed?}
    
    Compare -->|Yes| StandardFlow[Use Standard Bye Fight Flow]
    Compare -->|No| CalcShortage[Calculate Shortage:<br/>shortage = byes - bye_fighters]
    
    CalcShortage --> SelectStrategy{Pairing Strategy?}
    
    SelectStrategy -->|Random| ShuffleRandom[Shuffle Tournament Fighters]
    SelectStrategy -->|Precedence| SortPrecedence[Sort by Ranking<br/>Highest First]
    SelectStrategy -->|Challenge| HandleChallenge[Use Challenge Pairings]
    
    ShuffleRandom --> CreatePairs
    SortPrecedence --> CreatePairs
    HandleChallenge --> CreatePairs
    
    CreatePairs[Create Bye-Pairing Matches<br/>Pair shortage count of fighters] --> MarkMatches[Mark Matches:<br/>is_bye_fight = true<br/>is_bye_pairing = true]
    
    MarkMatches --> CreateRegular[Create Regular Bye Fights<br/>with Available Bye Fighters]
    
    CreateRegular --> PairRemaining[Pair Remaining<br/>Tournament Fighters]
    
    StandardFlow --> Complete
    PairRemaining --> Complete[Bracket Complete]
    
    style CalcShortage fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style CreatePairs fill:#F57C00,stroke:#E65100,stroke-width:2px,color:#fff
    style MarkMatches fill:#F57C00,stroke:#E65100,stroke-width:2px,color:#fff
    style Complete fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
```

---

## 4. Match Result Recording Flow

```mermaid
flowchart TD
    Start[Match in Progress] --> Record[Admin Records Result]
    
    Record --> Validate{Valid Winner?}
    Validate -->|No| Error[Error: Invalid Winner]
    Validate -->|Yes| CheckType{Match Type?}
    
    CheckType -->|Bye-Pairing| RecordActual[Record Actual Winner<br/>for Reference]
    CheckType -->|Regular Bye| UpdateByeFight[Update Tournament Fighter<br/>wins += 1]
    CheckType -->|Regular Match| UpdateRegular[Update Winner<br/>wins += 1]
    
    RecordActual --> UpdateBoth[Update Both Fighters<br/>wins += 1 each]
    UpdateBoth --> AdvanceBoth[Advance Both Fighters<br/>to Next Round]
    
    UpdateByeFight --> AdvanceSingle[Advance Tournament Fighter]
    
    UpdateRegular --> UpdateLoser[Update Loser<br/>losses += 1]
    UpdateLoser --> CheckBracket{Current Bracket?}
    
    CheckBracket -->|Winner's| MoveLoser[Move Loser to<br/>Loser's Bracket]
    CheckBracket -->|Loser's| Eliminate[Eliminate Loser<br/>losses = 2]
    
    AdvanceBoth --> History[Record Match History]
    AdvanceSingle --> History
    MoveLoser --> History
    Eliminate --> History
    
    History --> Broadcast[Broadcast Update<br/>via WebSocket]
    
    Broadcast --> CheckRound{All Round<br/>Matches Done?}
    
    CheckRound -->|No| Wait[Wait for Other Matches]
    CheckRound -->|Yes| NextRound[Generate Next Round]
    
    NextRound --> End[Round Complete]
    
    style Record fill:#FFA726,stroke:#EF6C00,stroke-width:2px,color:#000
    style MoveLoser fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style Eliminate fill:#B71C1C,stroke:#7F0000,stroke-width:2px,color:#fff
    style Broadcast fill:#1976D2,stroke:#0D47A1,stroke-width:2px,color:#fff
```

---

## 5. Rematch Prevention Algorithm

```mermaid
flowchart TD
    Start[Generate Next Round Pairings] --> GetFighters[Get Active Fighters in Bracket]
    
    GetFighters --> GetHistory[Get Match History]
    GetHistory --> Sort[Sort Fighters by Position]
    
    Sort --> Loop{More Fighters<br/>to Pair?}
    
    Loop -->|Yes| SelectFirst[Select First Fighter]
    SelectFirst --> FindOpponent[Find Opponent Who<br/>Has Not Fought Fighter]
    
    FindOpponent --> Found{Opponent<br/>Found?}
    
    Found -->|Yes| CreatePair[Create Pairing]
    Found -->|No| ForceRematch[Force Rematch<br/>Flag as Necessary]
    
    CreatePair --> RemoveFromPool[Remove Both from Pool]
    ForceRematch --> RemoveFromPool
    
    RemoveFromPool --> Loop
    
    Loop -->|No| Validate{All Fighters<br/>Paired?}
    
    Validate -->|Yes| Complete[Pairings Complete]
    Validate -->|No| Error[Error: Odd Number]
    
    style FindOpponent fill:#FFA726,stroke:#EF6C00,stroke-width:2px,color:#000
    style ForceRematch fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style Complete fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
```

---

## 6. User Interface Flow

### 6.1 Administrator Workflow

```mermaid
flowchart TD
    Start[Login as Admin] --> Dashboard[Admin Dashboard]
    
    Dashboard --> Setup[Tournament Setup]
    Setup --> Register[Register Fighters]
    Register --> AddFighter[Add Fighter Details<br/>Name, Ranking, Chivalry]
    
    AddFighter --> More{More Fighters?}
    More -->|Yes| Register
    More -->|No| SelectStrategy[Select Pairing Strategy]
    
    SelectStrategy --> Generate[Generate Bracket]
    Generate --> Review[Review Initial Pairings<br/>in Pairing Adjustment Panel]
    
    Review --> Approve{Approve<br/>Pairings?}
    
    Approve -->|Regenerate| Generate
    Approve -->|Adjust Manually| AdjustPanel[Open Pairing Adjustment Panel]
    
    AdjustPanel --> DragDrop[Drag Fighter from one slot<br/>and drop onto another slot]
    DragDrop --> SwapValid{Valid Swap?}
    SwapValid -->|No - Self Pairing| DragDrop
    SwapValid -->|Yes| ApplySwap[Apply Swap Atomically<br/>Both matches updated]
    ApplySwap --> RematchCheck{Rematch<br/>Introduced?}
    RematchCheck -->|Yes| WarnRematch[Show Rematch Warning Badge<br/>on affected match]
    RematchCheck -->|No| MoreAdjust
    WarnRematch --> MoreAdjust{More<br/>Adjustments?}
    MoreAdjust -->|Undo Last Swap| UndoSwap[Revert last swap<br/>from undo stack]
    UndoSwap --> MoreAdjust
    MoreAdjust -->|Reset All| Generate
    MoreAdjust -->|Done| Review
    
    Approve -->|Yes| StartTourney[Start Tournament<br/>Pairings Locked]
    
    StartTourney --> Monitor[Monitor Active Matches]
    Monitor --> RecordResult[Record Match Result]
    RecordResult --> CheckRound{Round Complete?}
    
    CheckRound -->|No| Monitor
    CheckRound -->|Yes| AdvanceRound[Advance to Next Round]
    
    AdvanceRound --> CheckFinals{Grand Finals?}
    CheckFinals -->|No| Monitor
    CheckFinals -->|Yes| CompleteTourney[Complete Tournament]
    
    CompleteTourney --> ViewResults[View Final Results]
    
    style Register fill:#FFA726,stroke:#EF6C00,stroke-width:2px,color:#000
    style AdjustPanel fill:#7B1FA2,stroke:#4A148C,stroke-width:2px,color:#fff
    style DragDrop fill:#7B1FA2,stroke:#4A148C,stroke-width:2px,color:#fff
    style ApplySwap fill:#7B1FA2,stroke:#4A148C,stroke-width:2px,color:#fff
    style WarnRematch fill:#FFA726,stroke:#EF6C00,stroke-width:2px,color:#000
    style RecordResult fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style CompleteTourney fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style StartTourney fill:#1976D2,stroke:#0D47A1,stroke-width:2px,color:#fff
```

### 6.2 Spectator Workflow

```mermaid
flowchart TD
    Start[Open Application] --> View[View Tournament Bracket]
    
    View --> Select{What to View?}
    
    Select -->|Winner's Bracket| Winners[View Winner's Bracket]
    Select -->|Loser's Bracket| Losers[View Loser's Bracket]
    Select -->|Current Matches| Current[View Active Matches]
    Select -->|Fighter Info| Fighters[View Fighter List]
    
    Winners --> Updates[Receive Real-time Updates]
    Losers --> Updates
    Current --> Updates
    Fighters --> Updates
    
    Updates --> Refresh{Match<br/>Completed?}
    
    Refresh -->|Yes| Animate[Animate Bracket Update]
    Refresh -->|No| Wait[Wait for Updates]
    
    Animate --> View
    Wait --> Updates
    
    style View fill:#1976D2,stroke:#0D47A1,stroke-width:2px,color:#fff
    style Updates fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style Animate fill:#F57C00,stroke:#E65100,stroke-width:2px,color:#fff
```

---

## 7. Bye Distribution Examples

### 7.1 Example: 13 Fighters → 16-Fighter Bracket (3 Byes Needed)

```
Initial Registration: 13 tournament fighters
Target: 16-fighter bracket
Byes Needed: 16 - 13 = 3 byes

Precedence-Based Distribution:
┌─────────────────────────────────┐
│ Seed 1  → BYE (auto-advance)    │
│ Seed 2  → BYE (auto-advance)    │
│ Seed 3  → BYE (auto-advance)    │
│ Seed 4  vs Seed 13              │
│ Seed 5  vs Seed 12              │
│ Seed 6  vs Seed 11              │
│ Seed 7  vs Seed 10              │
│ Seed 8  vs Seed 9               │
└─────────────────────────────────┘

Result: 8 matches + 3 byes = 11 fighters advance
Next Round: 11 fighters (need 5 more byes to reach 16)
```

### 7.2 Example: 25 Fighters → 32-Fighter Bracket (7 Byes Needed)

```
Initial Registration: 25 tournament fighters
Target: 32-fighter bracket
Byes Needed: 32 - 25 = 7 byes

Precedence-Based Distribution:
┌─────────────────────────────────┐
│ Round 1:                        │
│ Seeds 1-7  → BYE (auto-advance) │
│ Seed 8  vs Seed 25              │
│ Seed 9  vs Seed 24              │
│ Seed 10 vs Seed 23              │
│ ...                             │
│ Seed 16 vs Seed 17              │
└─────────────────────────────────┘

Result: 7 byes + 9 winners = 16 fighters advance
Next Round: 16 fighters compete in Round of 16
```

### 7.3 Example: 47 Fighters → 64-Fighter Bracket (17 Byes Needed)

```
Initial Registration: 47 tournament fighters
Target: 64-fighter bracket
Byes Needed: 64 - 47 = 17 byes

Multi-Round Bye Distribution:
┌─────────────────────────────────┐
│ Round 1:                        │
│ Seeds 1-17 → BYE (auto-advance) │
│ Remaining 30 fighters compete   │
│ 15 matches → 15 winners         │
└─────────────────────────────────┘

After Round 1: 17 (byes) + 15 (winners) = 32 fighters

┌─────────────────────────────────┐
│ Round 2 (Round of 32):          │
│ 32 fighters compete             │
│ 16 matches → 16 winners         │
└─────────────────────────────────┘

Continue through bracket to grand finals
```

### 7.4 Example: 83 Fighters → 128-Fighter Bracket (45 Byes Needed)

```
Initial Registration: 83 tournament fighters
Target: 128-fighter bracket
Byes Needed: 128 - 83 = 45 byes

Large-Scale Bye Distribution:
┌─────────────────────────────────┐
│ Round 1:                        │
│ Seeds 1-45 → BYE (auto-advance) │
│ Remaining 38 fighters compete   │
│ 19 matches → 19 winners         │
└─────────────────────────────────┘

After Round 1: 45 (byes) + 19 (winners) = 64 fighters

┌─────────────────────────────────┐
│ Round 2 (Round of 64):          │
│ 64 fighters compete             │
│ 32 matches → 32 winners         │
└─────────────────────────────────┘

┌─────────────────────────────────┐
│ Round 3 (Round of 32):          │
│ 32 fighters compete             │
│ 16 matches → 16 winners         │
└─────────────────────────────────┘

Continue through 7 winner's rounds and 13 loser's rounds
Total matches: ~254 matches
Duration: 6-8 hours
```

### 7.5 Example: 115 Fighters → 128-Fighter Bracket (13 Byes Needed)

```
Initial Registration: 115 tournament fighters
Target: 128-fighter bracket
Byes Needed: 128 - 115 = 13 byes

Minimal Bye Distribution:
┌─────────────────────────────────┐
│ Round 1:                        │
│ Seeds 1-13 → BYE (auto-advance) │
│ Remaining 102 fighters compete  │
│ 51 matches → 51 winners         │
└─────────────────────────────────┘

After Round 1: 13 (byes) + 51 (winners) = 64 fighters

Proceed with standard 64-fighter bracket progression
Total matches: ~254 matches
Duration: 8-10 hours
```

### 7.6 Example: 20 Fighters → 32-Fighter Bracket (12 Byes Needed)

```
Initial Registration: 20 fighters
Target: 32-fighter bracket
Byes Needed: 32 - 20 = 12 byes

Solution: Play-in Round
┌─────────────────────────────────┐
│ Play-in Round (4 matches):      │
│ Seed 17 vs Seed 20              │
│ Seed 18 vs Seed 19              │
│ Seed 13 vs Seed 16              │
│ Seed 14 vs Seed 15              │
│                                 │
│ Seeds 1-12 → BYE to Sweet 16    │
│ 4 Play-in Winners → Sweet 16    │
└─────────────────────────────────┘

Result: 12 byes + 4 winners = 16 fighters in Sweet 16
```

---

## 8. Grand Finals Scenarios

### 8.1 Scenario 1: Winner's Champion Wins

```mermaid
flowchart LR
    WC[Winner's Bracket<br/>Champion<br/>0 losses] --> GF[Grand Finals<br/>Match 1]
    LC[Loser's Bracket<br/>Champion<br/>1 loss] --> GF
    
    GF --> Result{Winner?}
    Result -->|Winner's Champion| Champion[Tournament Champion<br/>Winner's Champion]
    Result -->|Loser's Champion| Reset[Bracket Reset Required]
    
    style WC fill:#2E7D32,stroke:#1B5E20,stroke-width:2px,color:#fff
    style LC fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style Champion fill:#F57C00,stroke:#E65100,stroke-width:2px,color:#fff
    style Reset fill:#FFA726,stroke:#EF6C00,stroke-width:2px,color:#000
```

### 8.2 Scenario 2: Loser's Champion Wins (Bracket Reset)

```mermaid
flowchart LR
    GF1[Grand Finals<br/>Match 1] --> LC1[Loser's Champion Wins]
    
    LC1 --> Reset[Bracket Reset<br/>Both have 1 loss]
    Reset --> GF2[Grand Finals<br/>Match 2]
    
    GF2 --> Final{Winner?}
    Final --> Champion[Tournament Champion]
    
    style LC1 fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#fff
    style Reset fill:#FFA726,stroke:#EF6C00,stroke-width:2px,color:#000
    style Champion fill:#F57C00,stroke:#E65100,stroke-width:2px,color:#fff
```

---

## 9. Real-time Update Flow

```mermaid
sequenceDiagram
    participant Admin
    participant Server
    participant Database
    participant WebSocket
    participant Spectators
    
    Admin->>Server: Record Match Result
    Server->>Database: Update Match
    Database-->>Server: Confirm Update
    
    Server->>Database: Update Fighter Stats
    Database-->>Server: Confirm Update
    
    Server->>Database: Create Match History
    Database-->>Server: Confirm Creation
    
    Server->>WebSocket: Broadcast Update
    WebSocket->>Spectators: Push Match Result
    WebSocket->>Spectators: Push Bracket Update
    
    Spectators->>Spectators: Animate Bracket Change
    
    Server->>Admin: Confirm Success
    
    Note over Server,Database: All updates in transaction
    Note over WebSocket,Spectators: Real-time < 1 second
```

---

## 11. Bye Fight System Examples

### 11.1 Example: 13 Tournament Fighters (3 Bye Fights Needed)

```
Initial Registration:
- 13 Tournament Fighters
- 3 Bye Fighters (registered specifically for bye fights)

Target: 16 fighters in Sweet 16
Bye Fights Needed: 16 - 13 = 3 bye fights

Round 1 Matches:
┌─────────────────────────────────────────────┐
│ Bye Fights (3 matches):                     │
│ Tournament Fighter 1 vs Bye Fighter A       │
│   → Tournament Fighter 1 wins (automatic)   │
│ Tournament Fighter 2 vs Bye Fighter B       │
│   → Tournament Fighter 2 wins (automatic)   │
│ Tournament Fighter 3 vs Bye Fighter C       │
│   → Tournament Fighter 3 wins (automatic)   │
│                                             │
│ Regular Matches (5 matches):                │
│ Tournament Fighter 4 vs Tournament Fighter 5│
│ Tournament Fighter 6 vs Tournament Fighter 7│
│ Tournament Fighter 8 vs Tournament Fighter 9│
│ Tournament Fighter 10 vs Tournament Fighter 11│
│ Tournament Fighter 12 vs Tournament Fighter 13│
└─────────────────────────────────────────────┘

After Round 1:
- 3 automatic winners from bye fights
- 5 winners from regular matches
- Total: 8 fighters advance

Round 2:
- 8 fighters compete in 4 matches
- 4 winners advance to Sweet 16

Sweet 16:
- 4 winners from Round 2
- Need 12 more fighters...
- ERROR: This example shows the complexity!

CORRECTED APPROACH:
With 13 tournament fighters, we need 3 bye fights.
These can be distributed across rounds to reach exactly 16.

Round 1: 10 fighters compete (5 matches) → 5 winners
         3 fighters get bye fights → 3 automatic winners
         Total after Round 1: 8 fighters

Round 2: 8 fighters compete (4 matches) → 4 winners
         4 fighters advance → 4 fighters
         Total after Round 2: 8 fighters

This still doesn't reach 16. The system needs to be designed
to handle the progression properly to reach Sweet 16.
```

### 11.2 Example: 20 Tournament Fighters (Need to Reduce to 16)

```
Initial Registration:
- 20 Tournament Fighters
- 4 Bye Fighters for elimination round

Target: 16 fighters in Sweet 16
Elimination Needed: 20 - 16 = 4 fighters must be eliminated

Round 1 - Play-in Round (4 matches):
┌─────────────────────────────────────────────┐
│ Lowest Seeds compete:                       │
│ Tournament Fighter 17 vs Tournament Fighter 20│
│ Tournament Fighter 18 vs Tournament Fighter 19│
│ Tournament Fighter 13 vs Tournament Fighter 16│
│ Tournament Fighter 14 vs Tournament Fighter 15│
│                                             │
│ 4 Winners advance                           │
│ 4 Losers eliminated                         │
└─────────────────────────────────────────────┘

Alternatively with Bye Fights:
┌─────────────────────────────────────────────┐
│ 4 Lowest Seeds fight bye fighters:          │
│ Tournament Fighter 17 vs Bye Fighter A      │
│   → Bye Fighter A wins (actual outcome)     │
│   → Tournament Fighter 17 eliminated        │
│ Tournament Fighter 18 vs Bye Fighter B      │
│   → Bye Fighter B wins (actual outcome)     │
│   → Tournament Fighter 18 eliminated        │
│ Tournament Fighter 19 vs Bye Fighter C      │
│   → Bye Fighter C wins (actual outcome)     │
│   → Tournament Fighter 19 eliminated        │
│ Tournament Fighter 20 vs Bye Fighter D      │
│   → Bye Fighter D wins (actual outcome)     │
│   → Tournament Fighter 20 eliminated        │
└─────────────────────────────────────────────┘

Sweet 16: Top 16 tournament fighters advance
```

### 11.3 Bye Fight Mechanics

```
Bye Fight Process:
1. Tournament Fighter is paired with Bye Fighter
2. Actual combat occurs (for experience/practice)
3. Actual outcome is recorded for reference
4. Tournament Fighter is ALWAYS declared winner
5. Tournament Fighter advances to next round
6. Bye Fighter does not advance (never progresses)

Example Match Record:
┌─────────────────────────────────────────────┐
│ Match #1 - Bye Fight                        │
│ Tournament Fighter: Sir John                │
│ Bye Fighter: Practice Fighter A             │
│                                             │
│ Actual Outcome: Practice Fighter A won      │
│ Official Result: Sir John wins (automatic)  │
│ Advancement: Sir John → Next Round          │
│ Advancement: Practice Fighter A → None      │
└─────────────────────────────────────────────┘

Benefits of Bye Fights:
- Tournament fighters get combat experience
- More realistic than automatic advancement
- Bye fighters provide valuable practice
- Maintains tournament integrity
- Allows for skill assessment
```

---

## 12. Bracket Size Comparison

### 12.1 Tournament Statistics by Bracket Size

```
┌──────────────────────────────────────────────────────────────┐
│ Bracket Size Comparison                                      │
├──────────┬─────────┬──────────┬──────────┬──────────────────┤
│ Bracket  │ Winners │ Losers   │ Total    │ Estimated        │
│ Size     │ Rounds  │ Rounds   │ Matches  │ Duration         │
├──────────┼─────────┼──────────┼──────────┼──────────────────┤
│ 16       │ 4       │ 7        │ ~30      │ 2-3 hours        │
│ 32       │ 5       │ 9        │ ~62      │ 3-5 hours        │
│ 64       │ 6       │ 11       │ ~126     │ 5-7 hours        │
│ 128      │ 7       │ 13       │ ~254     │ 8-12 hours       │
└──────────┴─────────┴──────────┴──────────┴──────────────────┘

Notes:
- Match counts are approximate (depends on bye distribution)
- Duration assumes 5-7 minutes per match average
- Large tournaments may span multiple days
- Concurrent rings can reduce total duration
```

### 12.2 Performance Considerations by Size

```
┌──────────────────────────────────────────────────────────────┐
│ Performance Metrics                                          │
├──────────┬──────────────┬──────────────┬───────────────────┤
│ Bracket  │ Generation   │ Page Load    │ Visualization     │
│ Size     │ Time         │ Time         │ Mode              │
├──────────┼──────────────┼──────────────┼───────────────────┤
│ 16       │ < 0.5s       │ < 2s         │ Full (animated)   │
│ 32       │ < 1s         │ < 2.5s       │ Full (animated)   │
│ 64       │ < 1.5s       │ < 3s         │ Focused (compact) │
│ 128      │ < 2s         │ < 4s         │ Compact (minimap) │
└──────────┴──────────────┴──────────────┴───────────────────┘
```

### 12.3 UI Adaptation by Bracket Size

```
Small Brackets (16-32 fighters):
├─ Full bracket visualization
├─ Animated transitions
├─ Detailed match cards
├─ Real-time score updates
└─ Mobile: Scrollable full view

Medium Brackets (33-64 fighters):
├─ Focused view (active rounds)
├─ Collapsible completed rounds
├─ Simplified match cards
├─ Batch updates (every 2-3 seconds)
└─ Mobile: List view with filters

Large Brackets (65-128 fighters):
├─ Compact visualization
├─ Minimap navigation
├─ Virtual scrolling
├─ Paginated match lists
├─ Delayed updates (every 5 seconds)
└─ Mobile: List view only
```

---

## 10. Tournament Stages Visualization

```
Tournament Progression (16 Fighters):

Round 1: Sweet 16
┌─────────────────────────────────────────┐
│  8 Matches (Winner's Bracket)           │
│  ↓                                      │
│  8 Winners → Elite 8                    │
│  8 Losers → Loser's Bracket Round 1     │
└─────────────────────────────────────────┘

Round 2: Elite 8 + Loser's Round 1
┌─────────────────────────────────────────┐
│  Winner's: 4 Matches                    │
│  ↓                                      │
│  4 Winners → Semi-Finals                │
│  4 Losers → Loser's Bracket Round 2     │
│                                         │
│  Loser's: 8 Matches (8 from Round 1)   │
│  ↓                                      │
│  8 Winners → Loser's Round 2            │
│  8 Losers → Eliminated                  │
└─────────────────────────────────────────┘

Round 3: Semi-Finals + Loser's Round 2
┌─────────────────────────────────────────┐
│  Winner's: 2 Matches                    │
│  ↓                                      │
│  2 Winners → Finals                     │
│  2 Losers → Loser's Bracket Round 3     │
│                                         │
│  Loser's: 4 Matches (8 winners + 4     │
│           new losers = 12, pair to 6)   │
│  ↓                                      │
│  4 Winners → Loser's Round 3            │
│  4 Losers → Eliminated                  │
└─────────────────────────────────────────┘

Round 4: Finals + Loser's Round 3
┌─────────────────────────────────────────┐
│  Winner's: 1 Match                      │
│  ↓                                      │
│  1 Winner → Grand Finals                │
│  1 Loser → Loser's Bracket Round 4      │
│                                         │
│  Loser's: 2 Matches (4 winners + 2     │
│           new losers = 6, pair to 3)    │
│  ↓                                      │
│  2 Winners → Loser's Finals             │
│  2 Losers → Eliminated                  │
└─────────────────────────────────────────┘

Round 5: Grand Finals
┌─────────────────────────────────────────┐
│  Loser's Finals: 1 Match                │
│  ↓                                      │
│  1 Winner → Grand Finals                │
│  1 Loser → Eliminated (3rd place)       │
│                                         │
│  Grand Finals: 1-2 Matches              │
│  Winner's Champion vs Loser's Champion  │
│  ↓                                      │
│  Tournament Champion                    │
└─────────────────────────────────────────┘
```

---

**Document End**