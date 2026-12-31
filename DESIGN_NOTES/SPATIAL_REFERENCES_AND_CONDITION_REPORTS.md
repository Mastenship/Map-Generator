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

Every item in a slice carries a neutral, character-facing reference beside its description. The software privately matches it to the real map object.

| | Character sees | Software keeps |
| --- | --- | --- |
| Reference | `OBJ_07` | The internal map identity |
| Description | An overturned steel gurney | Asset, history, DM notes |

Names and format are illustrative.

- **Don't use the internal ID as the reference.** IDs in authored maps often say too much, as `SECRET_DOOR_02` would.
- **Don't identify people the character hasn't recognized.** Describe a disguised acquaintance as a stranger.
- **Don't announce sameness.** Reusing a reference on a later visit tells the character it is the same object. Whether to do so is open.

### The return trip

```mermaid
flowchart LR
  S["Slice: OBJ_07, an overturned gurney"] --> C["Character attempts: hide behind OBJ_07"]
  C --> M["Software finds the real object and highlights it for the DM"]
  M --> D["DM resolves the attempt"]
  D --> W["World map updated if something changed"]
```

The character's choice never changes the map by itself. If it names something not in its slice, or tries something nobody anticipated, the DM handles it as usual.

## 2. Condition reports

### Problem

ChaOS spatial effects last until something changes: a threat is no longer near, confinement ends, an ally leaves. The map can supply the facts behind those conditions. It can also give away secrets while doing so.

### Proposed

Send plain, perceivable facts with the slice:

- distance, or a distance band, to each perceived person or object;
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

- Do references last for one turn, one scene, or the life of the object?
- Exact distances or bands? ChaOS reasons in qualitative bands, while the map measures.
- How is a group described, such as a crowd or a pile of debris?
- How are heard or smelled things referenced when the source is unseen?
- If ChaOS adopts its own spatial ID prefix, does the parser use it directly or translate?
