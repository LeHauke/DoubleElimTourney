# Loss-Pool Tournament Format
## Summary for Review

**Status:** Draft for review. Not part of the current scope; nothing in REQUIREMENTS, ARCHITECTURE, or DATABASE_SCHEMA depends on it.
**Date:** 2026-12-15

---

## 1. A note on the name

"Loss pool" is not a standard term in the sources I could find. I use it here for double-elimination formats that have **no bracket tree**: fighters stay in one pool, are re-paired every round, and are removed on a second loss. The one published example I found is the Northshield Fall 2025 Crown Tournament (Section 2). A variant that groups fighters by loss count (Section 3) is my own extension and is **not verified against any Kingdom's rules**. Please correct anything here that does not match the format you have in mind.

Other formats seen in published Crown rules are not loss-pool formats: round-robin pools that seed a bracket (East Kingdom, Atlantia), and best-of-3 or best-of-5 rounds with forgiven losses in the late rounds. They are out of scope for this note.

---

## 2. Reference example: Northshield, Fall 2025

Source: [Fall 2025 Crown List Requirements, Kingdom of Northshield](https://sca-northshield.org/Posts/Display.aspx?ID=76338). The rules, as published:

| Rule | Detail |
|---|---|
| Elimination | Double elimination. A fighter is removed from the pool on the second loss |
| Pool | All fighters in a single pool, regardless of wins or losses |
| Bout | One fight per pairing |
| Pairing | A random draw each round. The Lists table records all pairings by round |
| Rematch avoidance | After round 1, if the draw repeats a pairing from the immediately previous round, all pairings are redrawn. If that repeats, redraw once more. The third draw is final and is fought |
| Odd number of fighters | A non-destructive by-fight with a fighter designated by the Crown |
| End | Rounds continue until one fighter remains |
| Finals | May be a fighter with no losses against one with one loss. The one-loss fighter must win twice. No losses are cleared for the semifinals or finals |

Because every loss counts and none is cleared, the "must win twice" rule needs no special handling. If the one-loss fighter wins, both have one loss and they fight again.

---

## 3. Variant: pairing within loss groups (unverified)

A common refinement is to pair within groups of equal loss count first: zero-loss fighters against each other, one-loss fighters against each other, and cross-group only when a group has an odd fighter left. This keeps the undefeated fighters moving toward each other and gives a result closer to a bracket. Whether any Crown uses this exact rule is unconfirmed.

---

## 4. How it differs from the bracketed format

| Topic | Bracketed (current design) | Loss pool |
|---|---|---|
| Structure | Fixed tree of 16, 32, 64, or 128 slots, built up front | None. Each round is created from the fighters still active |
| Round count | Fixed: 8, 10, 12, or 14 | Not fixed; depends on results |
| Total bouts | 2n − 2, or 2n − 1 with a reset | Same: 2n − 2, or 2n − 1 (every bout produces exactly one loss, and the champion has at most one) |
| Byes | Round 1 only; fought, unfought, or paired | An odd fighter in any round gets a by-fight |
| Loser's bracket, walkovers, voids | Yes | None |
| Grand Finals reset | Mandatory: the final continues until one finalist has 2 losses (FR-4.7) | Not needed as a separate step; falls out of the rules |
| Spectator view | Bracket tree | Standings by loss count, and the current round's pairings |
| Seeding | Precedence, challenge-in, and manual placement matter in round 1 only | Applies only if a method is chosen for the draw |
| Bracket size | Padded to a power of 2, up to 128 | Any number of fighters |

The loss pool is simpler in structure and handles any field size without padding. Its costs are an unpredictable end time and, with random draws, an uneven path: one fighter may meet stronger opponents earlier than another.

---

## 5. What would change in this project

**Reused as is:** fighters, the round lifecycle (Draft, Finalized, In progress, Completed), finalize and un-finalize, recording and correcting results, drag-and-drop pairing adjustment, rematch checks and the `match_history` view, the audit log, spectator hiding of Draft rounds, live updates, and backups.

**Not used:** the bracket graph (`winner_to`, `winner_to2`, `loser_to`), `bracket_size`, the loser's bracket, walkovers and voids (FR-4.8), bye-pairing, and the Grand Finals reset.

**New or changed:**

- A tournament format setting (`bracket` or `loss_pool`).
- A pairing step that runs at the end of each round, not once at the start. It draws the next round from active fighters, applies the redraw rule, and picks the by-fight fighter.
- Match rows created per round with no pointers, so the `matches` constraints about pointers and "fought byes and bye-pairings only in round 1" must depend on the format.
- A standings view in place of the bracket tree.
- The engine keeps its rules in pure TypeScript, so this is a second pairing and progression module behind the same interface. REQUIREMENTS Section 7 already lists other formats as out of scope; adding this one would be a scope change.

---

## 6. Questions to settle before any design work

1. Is the Northshield single-pool format what you meant, or the loss-group variant in Section 3, or something else?
2. Who is chosen for the by-fight when the count is odd? The Northshield rules say "designated by the Crown". Can the same fighter receive it more than once? Does it ever count as a win?
3. Is the redraw limit (two redraws, then fight the repeat) fixed, or should it be configurable?
4. Is the first round seeded (precedence or challenge-in), or random like later rounds?
5. With two or three fighters left, is there any special rule? Three fighters with one loss each would otherwise give a by-fight and a bout every round.
6. Is this a feature you want in the first release, or a later addition? If later, the current design needs no change.
