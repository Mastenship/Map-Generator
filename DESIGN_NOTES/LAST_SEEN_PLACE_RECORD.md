# Last-seen place record: what each character remembers of the map

**Recorded:** 2026-12-31  
**Status:** Exploratory design note. Nothing here is implemented, and no schema or technology is selected.  
**ChaOS companion:** [Place Memory (ChaOS WIP notes)](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/blob/main/CHARACTER_OPERATING_SYSTEM_WIP_NOTES/05_PLACE_MEMORY.md). That file covers what place memory means for the character. This one covers how the parser side could build, store and deliver it.  
**Related notes here:** [Spatial references and condition reports](SPATIAL_REFERENCES_AND_CONDITION_REPORTS.md), [World editor and runtime information flow](WORLD_EDITOR_AND_RUNTIME_INFORMATION_FLOW.md), [Semantic objects and live DM authoring](SEMANTIC_OBJECTS_AND_LIVE_DM_AUTHORING_BRAINSTORM.md), [Incremental construction and live rendering](INCREMENTAL_MAP_CONSTRUCTION_VALIDATION_AND_LIVE_RENDERING.md).

## 1. Direction and problem

**DM ACCEPTED (2026-12-31):** Pursue memory of locations, and link this note with the ChaOS WIP notes.

Everything below is **PROPOSED** unless marked otherwise.

The parser sends what a character can perceive now. Once the character leaves a room, that room drops out of the slice. ChaOS does not keep ordinary layout either: its memory rules turn away routine scenery on purpose. So the character can lose track of an exit it used two rooms ago, while a human player simply remembers it.

## 2. Proposed record

Keep one record per character of what that character has actually been shown, in the condition it was last seen.

| Kept for each remembered feature | Why |
| --- | --- |
| Which character | Records are private to each character |
| Internal map and feature reference | Lets the software match it later; not shown to the character |
| Character-facing description | "A weathered desk," not "the magistrate's secret desk" |
| Condition and position as last seen | The part that can go stale |
| When it was seen, and the map revision | Supports elapsed time and debugging |
| How it was learned | Sensed, granted by the DM, or told by someone |

The field list is illustrative.

## 3. Rules that keep it honest

1. **Write only what was delivered.** An entry is made when a slice or DM-supplied perception is actually sent.
2. **Previews never write.** The proposed observer preview lets the DM check a view before play. The character has not seen it.
3. **Never refresh from the true map.** If staff move a chair while the character is away, the record still shows the old position until the character looks again.
4. **Not seen is not the same as absent.** Unvisited space stays unknown.
5. **Label it as remembered.** Word it as memory, apart from what is perceived now, so it cannot be mistaken for present perception. It reaches the character as [prose, not data](CHARACTER_FACING_PROSE_AND_TURN_SEQUENCE.md).
6. **Keep it out of the map file.** The world map stays independent of any observer. The record is separate play data.

## 4. How DM edits affect it

The semantic objects note separates four kinds of change. Each treats the record differently:

| Change | Effect on the record |
| --- | --- |
| Realized world event | None, until the character perceives the result |
| Previously unspecified detail | None, until perceived |
| Revelation of an existing fact | Added when the character perceives it |
| Correction of an authoring mistake | The DM chooses whether the character's record is corrected too |

The last row matters. If the DM fixes a misplaced wall, the character should not conclude that the wall moved.

## 5. Information flow

```mermaid
flowchart TD
  W["Current world map"] --> P["Parser"]
  C["Character position and senses"] --> P
  P --> S["Current slice: perceived now"]
  D["DM-supplied perception"] --> I["Next-turn input"]
  S --> I
  R["Last-seen place record"] --> M["Relevant remembered places"]
  M --> I
  I --> X["ChaOS cognition"]
  I -->|"after it is sent"| R
```

The record is read before the turn is sent and written after. The remembered part is not written back as if it had been seen again.

## 6. Useful side effects

- **DM overlay.** The editor could show what a chosen character has seen and where their memory is out of date.
- **Human players.** The same record could drive a "revealed so far" view, supporting the accepted player parity requirement.
- **Returning to a place.** Comparing the record with the new slice shows what changed. Whether the character *notices* is a separate question.

## 7. Small test

This extends the two-room prototype already proposed.

1. The character enters Room A, sees the exit and a chair, then moves to Room B.
2. Confirm that the Room A exit is absent from the current slice and present as remembered.
3. The DM moves the chair in Room A. Confirm that the record still shows the old position.
4. The character returns. Confirm that the slice shows the new position and the record then updates.
5. Run an observer preview of an unvisited space. Confirm that nothing is recorded.
6. Give a second character the same map. Confirm that the two records stay separate.
7. Save and reload. Confirm that the map and both records survive.

## 8. Open questions

- How much remembered space should be sent each turn: this building, the route back, or only what bears on the current situation?
- Should the record hold geometry, a simple list of connected places, or both?
- How should a remembered feature be matched if it was destroyed, replaced, or renamed?
- How is hearsay, or a map the character was handed, represented when it may be wrong?
- Does the record stay in the map runtime, or does some of it belong in ChaOS? The [companion note](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/blob/main/CHARACTER_OPERATING_SYSTEM_WIP_NOTES/05_PLACE_MEMORY.md) compares the options. If place memory is to fade or distort, that part should be governed there.
