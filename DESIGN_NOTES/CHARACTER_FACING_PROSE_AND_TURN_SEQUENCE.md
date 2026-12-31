# Character-facing prose and the turn sequence

**Recorded:** 2026-12-31  
**Status:** The rule in section 1 is DM-established. The mechanisms are exploratory; nothing here is implemented.  
**ChaOS companion:** [Turn Input and the Shadow Memory Scan (ChaOS WIP notes)](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/blob/main/CHARACTER_OPERATING_SYSTEM_WIP_NOTES/07_TURN_INPUT_AND_SHADOW_SCAN.md). That file covers what happens inside the character. This one covers what the parser side produces.  
**Related notes here:** [Spatial references and condition reports](SPATIAL_REFERENCES_AND_CONDITION_REPORTS.md), [Last-seen place record](LAST_SEEN_PLACE_RECORD.md), [World editor and runtime information flow](WORLD_EDITOR_AND_RUNTIME_INFORMATION_FLOW.md).

## 1. The rule: no code reaches the character

**DM ACCEPTED (2026-12-31):** The LLM playing the character must never be handed JSON, object IDs, coordinates, field names or other code as its picture of the environment. What the parser delivers must be as semantically rich and stable as the DM's own narration. Turning the parser's result into prose is the last thing the parser side does.

**Pitfall to avoid:** An earlier version of the spatial references note had the character reading labels such as `OBJ_07`. That is corrected. A label that is convenient for software is still code to the character.

> **Behind the screen:** damp cellar; one torch, lit; crate 2 m north; scraping sound, source hidden
>
> **What the character reads:** The air is damp and smells of old wood. Your torch reaches as far as a crate a few steps ahead. Somewhere past it, metal scrapes on stone.

Structured data is still right *behind* the screen: for the map record, the LLM's authoring output, the checks and the editor. The rule is about what crosses to the character.

## 2. What "rich and stable" asks for

**PROPOSED:**

- **Rich:** The DM and the authoring LLM write descriptions while building the map, covering sight, sound, smell, touch and warmth. In play, software selects the ones this character can perceive and joins them. It does not strip them down to a list.
- **Stable:** The same thing keeps the same wording from turn to turn. If "the overturned steel gurney" becomes "a metal trolley," the character may reasonably take it for a different object. The wording changes when the object changes, or when the character learns more about it.
- **Honest:** The prose adds nothing the parser did not supply. Missing information is never filled in.
- **Distances as a person would say them:** "a few steps ahead," not "2.0 m."

A second LLM could smooth the wording. It might also invent details, so the first version should do without one.

## 3. How a turn runs

**DM ACCEPTED:** When the DM presses Enter, everything runs through the parser first. It marries the DM's input to the environmental details every turn. The character LLM is then expected to call for a scan of its low-salience memories, using the input and the environmental cues, to see whether the Shadow COT should fire.

**PROPOSED detail:**

```mermaid
flowchart TD
  E["DM presses Enter"] --> P["Parser works out what this character can perceive"]
  P --> W["Prose step: DM's words kept as written, environment woven around them"]
  W --> C["Character LLM reads one passage"]
  C --> S["Spatial COT"]
  S --> Q["LLM calls for the memory scan, using cues from the passage"]
  Q --> M["ChaOS side searches low-salience memories"]
  M --> H["Shadow COT fires, or does not"]
  H --> R["Rest of the ChaOS cycle"]
```

- The DM's words are not rewritten.
- Remembered places from the last-seen record are worded as memory, not as present perception.
- The memory scan belongs to ChaOS, not to the parser. The parser knows the world; it should not hold the character's memories. A small program that runs the turn can call each in order.

## 4. Matching words back to objects

When the character says "I duck behind the overturned gurney," software matches the phrase to the real object, using the wording it just sent. If two things could match, the DM decides. Two similar chairs should already have been worded apart, such as "the chair by the window" and "the chair by the door."

## 5. Small test

1. Search every passage sent to the character for braces, underscores, IDs and coordinates. There should be none.
2. Describe an unchanged room on three turns. The same objects should keep the same wording.
3. Compare the passage with the parser's result. Everything in the passage should come from the result or from the DM.
4. Confirm that the DM's words arrive exactly as typed.
5. Put two similar chairs in a room. The character should be able to choose one in plain words, and the software should pick the right one.

## 6. Open questions

- How much should be repeated each turn when nothing has changed?
- Where does the environment go around a long piece of DM narration: before, after, or between parts?
- What happens if the DM's words and the map disagree? A warning to the DM before the turn is sent is one candidate.
