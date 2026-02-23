# Bye Fighter Pairing Flow Diagrams

**Version:** 1.0  
**Date:** 2026-02-23

---

## 1. Bye Fighter Shortage Detection Flow

```mermaid
flowchart TD
    Start[Start Bracket Generation] --> CountFighters[Count Tournament Fighters]
    CountFighters --> CalcByes[Calculate Byes Needed<br/>byes = 16 - fighters]
    
    CalcByes --> CheckByes{Byes Needed > 0?}
    CheckByes -->|No| NormalPairing[Use Standard Pairing]
    CheckByes -->|Yes| CountByeFighters[Count Available Bye Fighters]
    
    CountByeFighters --> CheckShortage{Bye Fighters >= Byes Needed?}
    
    CheckShortage -->|Yes| StandardBye[Create Standard Bye Fights]
    CheckShortage -->|No| CalcShortage[Calculate Shortage<br/>shortage = byes - bye_fighters]
    
    CalcShortage --> CreateByePairing[Create Bye-Pairing Matches<br/>count = shortage]
    CreateByePairing --> CreateRegularBye[Create Regular Bye Fights<br/>count = available bye fighters]
    CreateRegularBye --> PairRemaining[Pair Remaining Fighters]
    
    StandardBye --> PairRemaining
    NormalPairing --> Complete[Bracket Complete]
    PairRemaining --> Complete
    
    style CalcShortage fill:#FFB6C1
    style CreateByePairing fill:#FFD700
    style Complete fill:#90EE90
```

---

## 2. Bye-Pairing Match Creation Flow

```mermaid
flowchart TD
    Start[Bye-Pairing Needed] --> Strategy{Pairing Strategy?}
    
    Strategy -->|Random| ShuffleRandom[Shuffle Tournament Fighters]
    Strategy -->|Precedence| SortPrecedence[Sort by Ranking<br/>Highest First]
    Strategy -->|Challenge| HandleChallenge[Handle Challenge Logic]
    
    ShuffleRandom --> SelectPairs
    SortPrecedence --> SelectPairs
    HandleChallenge --> SelectPairs
    
    SelectPairs[Select First Two Fighters] --> CreateMatch[Create Match Record]
    
    CreateMatch --> SetFlags[Set Match Flags:<br/>is_bye_fight = true<br/>is_bye_pairing = true<br/>bye_fighter_id = null]
    
    SetFlags --> MorePairs{More Bye-Pairings<br/>Needed?}
    
    MorePairs -->|Yes| SelectPairs
    MorePairs -->|No| Complete[All Bye-Pairings Created]
    
    style CreateMatch fill:#FFE4B5
    style SetFlags fill:#FFD700
    style Complete fill:#90EE90
```

---

## 3. Bye-Pairing Match Result Recording Flow

```mermaid
flowchart TD
    Start[Admin Records Match Result] --> Validate[Validate Winner is Participant]
    
    Validate --> CheckType{Match Type?}
    
    CheckType -->|Bye-Pairing| RecordActual[Record Actual Outcome<br/>for Reference]
    CheckType -->|Regular Bye| RecordByeWin[Tournament Fighter Wins]
    CheckType -->|Regular Match| RecordNormal[Winner/Loser Normal]
    
    RecordActual --> BothWin[Update Both Fighters:<br/>wins += 1]
    RecordByeWin --> SingleWin[Update Tournament Fighter:<br/>wins += 1]
    RecordNormal --> NormalStats[Winner: wins += 1<br/>Loser: losses += 1]
    
    BothWin --> AdvanceBoth[Advance Both Fighters<br/>to Next Round]
    SingleWin --> AdvanceSingle[Advance Tournament Fighter]
    NormalStats --> AdvanceWinner[Advance Winner]
    
    AdvanceWinner --> HandleLoser{Current Bracket?}
    HandleLoser -->|Winners| MoveLoser[Move Loser to<br/>Losers Bracket]
    HandleLoser -->|Losers| Eliminate[Eliminate Loser]
    
    AdvanceBoth --> Broadcast
    AdvanceSingle --> Broadcast
    MoveLoser --> Broadcast
    Eliminate --> Broadcast
    
    Broadcast[Broadcast Updates<br/>via WebSocket] --> Complete[Match Complete]
    
    style BothWin fill:#FFD700
    style AdvanceBoth fill:#FFD700
    style Complete fill:#90EE90
```

---

## 4. Example Scenario: 13 Fighters, 1 Bye Fighter

```mermaid
flowchart TD
    Start[13 Tournament Fighters<br/>1 Bye Fighter] --> Calculate[Calculate Byes Needed:<br/>16 - 13 = 3 byes]
    
    Calculate --> Shortage[Shortage Detected:<br/>Need 3 byes, Have 1<br/>Shortage = 2]
    
    Shortage --> Create2BP[Create 2 Bye-Pairing Matches]
    Create2BP --> BP1[Bye-Pairing Match 1:<br/>Fighter A vs Fighter B<br/>Both Advance]
    Create2BP --> BP2[Bye-Pairing Match 2:<br/>Fighter C vs Fighter D<br/>Both Advance]
    
    BP1 --> Create1BF[Create 1 Regular Bye Fight]
    BP2 --> Create1BF
    
    Create1BF --> BF1[Bye Fight:<br/>Fighter E vs Bye Fighter<br/>Fighter E Advances]
    
    BF1 --> Remaining[8 Fighters Remaining]
    
    Remaining --> Regular[Create 4 Regular Matches:<br/>8 fighters → 4 winners]
    
    Regular --> Round1Complete[Round 1 Complete:<br/>4 from bye-pairing<br/>1 from bye fight<br/>4 from regular matches<br/>= 9 fighters advance]
    
    Round1Complete --> Round2[Round 2:<br/>Need 7 more byes to reach 16]
    
    style Shortage fill:#FFB6C1
    style BP1 fill:#FFD700
    style BP2 fill:#FFD700
    style Round1Complete fill:#90EE90
```

---

## 5. Bracket Visualization Example

```
Round 1 Matches (13 Tournament Fighters, 1 Bye Fighter):

┌─────────────────────────────────────────────────────┐
│ BYE-PAIRING MATCHES (Both Advance)                  │
├─────────────────────────────────────────────────────┤
│ Match 1: Fighter A vs Fighter B  [BYE-PAIRING] ⭐   │
│   → Fighter A advances (actual winner)              │
│   → Fighter B advances (both get wins)              │
│                                                      │
│ Match 2: Fighter C vs Fighter D  [BYE-PAIRING] ⭐   │
│   → Fighter C advances (actual winner)              │
│   → Fighter D advances (both get wins)              │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│ REGULAR BYE FIGHTS (Tournament Fighter Advances)    │
├─────────────────────────────────────────────────────┤
│ Match 3: Fighter E vs Bye Fighter  [BYE FIGHT]      │
│   → Fighter E advances (automatic win)              │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│ REGULAR MATCHES (Winner Advances)                   │
├─────────────────────────────────────────────────────┤
│ Match 4: Fighter F vs Fighter G                     │
│ Match 5: Fighter H vs Fighter I                     │
│ Match 6: Fighter J vs Fighter K                     │
│ Match 7: Fighter L vs Fighter M                     │
└─────────────────────────────────────────────────────┘

Result: 9 fighters advance to Round 2
```

---

## 6. Database State Example

### Before Match Completion (Bye-Pairing)

```sql
-- Match Record
{
  id: 'match-uuid-1',
  tournament_id: 'tournament-uuid',
  match_number: 1,
  round: 1,
  bracket_type: 'winners',
  fighter1_id: 'fighter-a-uuid',
  fighter2_id: 'fighter-b-uuid',
  winner_id: null,
  loser_id: null,
  status: 'pending',
  is_bye_fight: true,
  is_bye_pairing: true,
  bye_fighter_id: null,
  actual_outcome: null
}

-- Fighter A
{
  id: 'fighter-a-uuid',
  name: 'Fighter A',
  wins: 0,
  losses: 0,
  status: 'active',
  current_bracket: 'winners'
}

-- Fighter B
{
  id: 'fighter-b-uuid',
  name: 'Fighter B',
  wins: 0,
  losses: 0,
  status: 'active',
  current_bracket: 'winners'
}
```

### After Match Completion (Fighter A wins actual fight)

```sql
-- Match Record
{
  id: 'match-uuid-1',
  tournament_id: 'tournament-uuid',
  match_number: 1,
  round: 1,
  bracket_type: 'winners',
  fighter1_id: 'fighter-a-uuid',
  fighter2_id: 'fighter-b-uuid',
  winner_id: 'fighter-a-uuid',      -- Actual winner recorded
  loser_id: 'fighter-b-uuid',        -- Actual loser recorded
  status: 'completed',
  is_bye_fight: true,
  is_bye_pairing: true,
  bye_fighter_id: null,
  actual_outcome: 'Actual winner: Fighter A',
  completed_at: '2026-02-23T10:30:00Z'
}

-- Fighter A (BOTH fighters get wins)
{
  id: 'fighter-a-uuid',
  name: 'Fighter A',
  wins: 1,                           -- Incremented
  losses: 0,                         -- NOT incremented
  status: 'active',
  current_bracket: 'winners'
}

-- Fighter B (BOTH fighters get wins)
{
  id: 'fighter-b-uuid',
  name: 'Fighter B',
  wins: 1,                           -- Incremented
  losses: 0,                         -- NOT incremented
  status: 'active',
  current_bracket: 'winners'
}
```

---

## 7. UI Mockup - Bye-Pairing Match Display

```
┌────────────────────────────────────────────────────┐
│ Match #1 - Round 1 (Winners Bracket)              │
│ ⭐ BYE-PAIRING MATCH - BOTH FIGHTERS ADVANCE ⭐    │
├────────────────────────────────────────────────────┤
│                                                    │
│  Fighter A                    Fighter B            │
│  ┌──────────────┐            ┌──────────────┐     │
│  │   Rank: 1    │            │   Rank: 2    │     │
│  │   Wins: 0    │     VS     │   Wins: 0    │     │
│  │  Losses: 0   │            │  Losses: 0   │     │
│  └──────────────┘            └──────────────┘     │
│                                                    │
│  ✓ Both fighters will advance regardless          │
│    of match outcome                                │
│                                                    │
│  Actual Winner: [Select Fighter ▼]                │
│  Notes: ________________________________           │
│                                                    │
│  [Record Result]                                   │
│                                                    │
└────────────────────────────────────────────────────┘
```

---

## 8. Admin Dashboard Warning

```
┌────────────────────────────────────────────────────┐
│ ⚠️  BYE FIGHTER SHORTAGE DETECTED                  │
├────────────────────────────────────────────────────┤
│                                                    │
│  Tournament Fighters: 13                           │
│  Byes Needed: 3                                    │
│  Available Bye Fighters: 1                         │
│  Shortage: 2 bye-pairing matches needed            │
│                                                    │
│  The system will automatically create 2 matches    │
│  where both tournament fighters advance.           │
│                                                    │
│  Options:                                          │
│  • [Add More Bye Fighters] (Recommended)           │
│  • [Proceed with Bye-Pairing]                      │
│  • [Cancel Bracket Generation]                     │
│                                                    │
└────────────────────────────────────────────────────┘
```

---

## 9. Comparison: Regular Bye vs Bye-Pairing

### Regular Bye Fight
```
Tournament Fighter vs Bye Fighter
├─ Tournament Fighter: Automatic Win
├─ Tournament Fighter: Advances
├─ Bye Fighter: Does Not Advance
└─ Result: 1 fighter advances
```

### Bye-Pairing Match
```
Tournament Fighter A vs Tournament Fighter B
├─ Actual match occurs
├─ Actual winner recorded
├─ Fighter A: Gets Win, Advances
├─ Fighter B: Gets Win, Advances
└─ Result: 2 fighters advance
```

---

## 10. Integration Points

```mermaid
flowchart LR
    subgraph Frontend
        UI[Admin UI]
        Bracket[Bracket Display]
    end
    
    subgraph Backend Services
        PS[Pairing Service]
        MS[Match Service]
        BS[Bracket Service]
    end
    
    subgraph Database
        DB[(PostgreSQL)]
    end
    
    UI -->|Generate Bracket| PS
    PS -->|Detect Shortage| PS
    PS -->|Create Bye-Pairing| MS
    MS -->|Store Match| DB
    
    UI -->|Record Result| MS
    MS -->|Update Stats| DB
    MS -->|Advance Fighters| BS
    BS -->|Update Bracket| DB
    
    DB -->|Real-time Updates| Bracket
    
    style PS fill:#FFE4B5
    style MS fill:#FFD700
    style BS fill:#90EE90
```

---

**Document End**