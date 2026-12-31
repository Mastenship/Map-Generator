# Spatial references and condition reports: what the parser gives the character to act on

**Recorded:** 2026-12-31  
**Status:** Exploratory design note. Nothing here is implemented, and no schema or technology is selected.  
**ChaOS companion:** [Spatial References and Ending Spatial Effects (ChaOS WIP notes)](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/blob/main/CHARACTER_OPERATING_SYSTEM_WIP_NOTES/06_SPATIAL_REFERENCES_AND_EFFECT_EXPIRY.md). That file covers what these mean inside the character. This one covers what the parser would supply.  
**Related notes here:** [Last-seen place record](LAST_SEEN_PLACE_RECORD.md), [World editor and runtime information flow](WORLD_EDITOR_AND_RUNTIME_INFORMATION_FLOW.md), [Semantic objects and live DM authoring](SEMANTIC_OBJECTS_AND_LIVE_DM_AUTHORING_BRAINSTORM.md).

**DM ACCEPTED (2026-12-31):** Both problems are important and belong in the notes. The mechanisms below are **PROPOSED**.

## 1. References the character can point with

### Problem

The parser can describe a gurney, but the character has no agreed way to say "that one" when it acts. The information flow note leaves open how action outcomes and position changes feed back from play. This is part of that return path.

### Proposed

**Corrected 2026-12-31:** The character is never shown a label such as `OBJ_07`. See [Character-facing prose and the turn sequence](CHARACTER_FACING_PROSE_AND_TURN_SEQUENCE.md).

Each thing the character perceives is described in plain, neutral words that stay the same from turn to turn. The character uses those words when it acts, and the software privately matches them to the real map object.

| | Character sees | Software keeps |
| --- | --- | --- |
| What it is called | "the overturned steel gurney" | The internal map identity |
| What is known about it | What the character has perceived | Asset, history, DM notes |

- **Never show the internal ID.** It is code, and it can also say too much, as `SECRET_DOOR_02` would.
- **Word similar things apart.** "The chair by the window" and "the chair by the door," not two identical chairs.
- **Don't identify people the character hasn't recognized.** Describe a disguised acquaintance as a stranger.
- **Don't announce sameness.** Within a scene, steady wording helps. On a much later visit, wording such as "the same chair as before" does the character's recognizing for it. Whether and when to do so is open.

### The return trip

```mermaid
flowchart LR
  S["Character reads: an overturned steel gurney"] --> C["Character attempts: I duck behind the overturned gurney"]
  C --> M["Software matches the words to the real object and highlights it for the DM"]
  M --> D["DM resolves the attempt"]
  D --> W["World map updated if something changed"]
```

The character's choice never changes the map by itself. If it names something it was not shown, or tries something nobody anticipated, the DM handles it as usual.

## 2. Condition reports

### Problem

ChaOS spatial effects last until something changes: a threat is no longer near, confinement ends, an ally leaves. The map can supply the facts behind those conditions. It can also give away secrets while doing so.

### Proposed

Send plain, perceivable facts with the slice:

- how far away each perceived person or object is, in words such as "a few steps ahead";
- whether it is in view now, and if not, when it was last perceived;
- exits the character can perceive or remembers;
- clear space around the character.

**The rule that matters:** compute these from what the character can perceive, plus its last-seen record. Never report that a condition ended because of something it could not perceive.

| Real event | Report | Never report |
| --- | --- | --- |
| Enemy walks out in plain sight | "Left through the north door" | |
| Enemy slips away unseen | "Last seen behind the lockers" | "No longer nearby" |
| Enemy hides within reach | "Not in view" | "Still close" |

The parser does not label anything a threat, an ally, or safe. ChaOS decides that, along with whether the character's fear lifts.

## 3. Small test

This extends the two-room prototype and the last-seen test.

1. Send a slice with two similar chairs. The character names one. Confirm that the software highlights the right one.
2. Give an object a revealing internal ID and DM note. Confirm that neither reaches the character.
3. Place a threat in view, then move it out unseen. Confirm that the report still gives where it was last seen and does not say it left.
4. Repeat with the threat leaving in plain sight. Confirm that the departure is reported.
5. Place two threats and remove one in view. Confirm that the report distinguishes them.
6. Have the character name something outside its slice. Confirm that the DM is told and nothing changes on the map.

## 4. Open questions

- How long should an object keep the same wording: one scene, or as long as it is unchanged?
- Which everyday phrases stand for which measured distances?
- How is a group described, such as a crowd or a pile of debris?
- How are heard or smelled things referenced when the source is unseen?
- If ChaOS adopts its own spatial ID prefix, how does the software connect it to the plain wording without showing it in the environment passage?
- Some effects end with the scene, not with distance. The proposed "End scene" control is in [World editor, section 7](WORLD_EDITOR_AND_RUNTIME_INFORMATION_FLOW.md#7-dm-screen-controls-that-chaos-will-need).
