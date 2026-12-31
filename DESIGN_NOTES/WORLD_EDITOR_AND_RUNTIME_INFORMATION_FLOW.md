# World Editor Rebuild — Graphical Direction and Information Flow

**Recorded:** 2026-12-30  
**Status:** Design discussion and working directions. Not an adopted software stack, schema, implementation, or replacement for all prior research.  
**Relationship:** This is a dated extension of the [World Generator Rebuild Design Notebook](World_Generator_Rebuild_Design_Notebook.md). It supersedes the earlier SVG-first DM-display direction where inconsistent, while preserving the historical COT source, working drafts and grid reference for review.

**Follow-up brainstorming (2026-12-30):** [Semantic objects, LLM authoring and live DM improvisation](SEMANTIC_OBJECTS_AND_LIVE_DM_AUTHORING_BRAINSTORM.md) records the architect's subsequent questions about the original generator as construction-state context, specialized LLM construction tools, table-like object inspectors, DM-only notes vs character perceptual properties, taphonomic signatures, and editing the map before the next parser/narrative input. It also preserves optional implementation ideas and open questions; none is a selected schema or technology.

**Follow-up (2026-12-31):** [Last-seen place record](LAST_SEEN_PLACE_RECORD.md) proposes how the parser side could keep what each character remembers of places it has left. It is paired with the ChaOS [Place Memory](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/blob/main/CHARACTER_OPERATING_SYSTEM_WIP_NOTES/05_PLACE_MEMORY.md) note.

**Follow-up (2026-12-31):** [Spatial references and condition reports](SPATIAL_REFERENCES_AND_CONDITION_REPORTS.md) proposes how the character points at things in its slice, and how the parser reports changing conditions without revealing what the character cannot perceive. It is paired with the ChaOS [spatial references](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/blob/main/CHARACTER_OPERATING_SYSTEM_WIP_NOTES/06_SPATIAL_REFERENCES_AND_EFFECT_EXPIRY.md) note.

**DM-established rule (2026-12-31):** No code reaches the character. The parser side ends by turning its result into rich, steady prose and marrying it to the DM's input. See [Character-facing prose and the turn sequence](CHARACTER_FACING_PROSE_AND_TURN_SEQUENCE.md), paired with the ChaOS [turn input and Shadow scan](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/blob/main/CHARACTER_OPERATING_SYSTEM_WIP_NOTES/07_TURN_INPUT_AND_SHADOW_SCAN.md) note.

## 1. Problem and current direction

**DM ACCEPTED / USER-ESTABLISHED:** The historical generator is not suitable as the implementation of the desired new application. Rebuild the generator and parser from a fresh engineering foundation. Preserve the spirit of layered, causally grounded LLM-assisted map creation: the human DM should not have to design every detail unaided. The DM collaborates with LLMs when creating maps and can inspect, correct and change the resulting environment.

Move away from manually generating/composing SVGs as the primary DM-facing map display. The desired interface is an interactive, movable 3D view/editor with multiple camera angles, selectable overlays, and opportunities for direct modification of the environment. Simple wireframes, block/line geometry, selective colors and labels are sufficient. No requirement for AAA-style game maps, photorealism, elaborate artwork, game-engine simulation or a particular graphics framework.

**DM ACCEPTED / previously established:** Complete the Map Generator, parser and useful DM interface before beginning the Stage Three ChaOS implementation. The map is the external environment consumed by ChaOS, not all of the character's cognition or governance. Keep a rich, observer-independent authored map and a separate, character-dependent slice. See [ChaOS Stage Three companion notes](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/blob/main/CHAOS_STAGE_3_PROJECT/05_COGNITIVE_INPUT_AND_SHADOW_RETRIEVAL.md).

## 2. Preserve the conceptual layered method

The [historical COT source](../SOURCE/merged_output.txt) and [indoor](REVISED_COT_PASSTHROUGH_WORKING_DRAFT.txt), [outdoor](OUTDOOR_COT_PASSTHROUGH_WORKING_DRAFT.txt) and [scientific foundations](COT_SCIENTIFIC_FOUNDATIONS_WORKING_DRAFT.txt) working drafts establish useful intellectual lineage. The new implementation should be free to reconsider sequence, granularity, data shape, tools and physical allocation.

- Outdoor construction can proceed through physical premises, geology, terrain/elevation, climate, hydrology, soils, biomes/ecology, land use/history, settlements/infrastructure and present environmental conditions. The point is causal interdependence, not a ratified stage count.
- Indoor construction can build from purpose, history, habitability and space needs into structure, rooms, circulation, utilities, furnishings, environmental sources and conditions.
- The DM's corrected choices must inform subsequent authoring stages; preserve relevant inherited geography and asset-library context when refining scales.
- Keep the existing distinction between an authored static map and approved changes during play. Do not require a full WorldState, narrative plot, or complete ecological/physical simulator to make the first useful map.

**PROPOSED:** Instead of treating a long text scratchpad and an assembled drawing as the only shared artifacts, use a structured spatial/semantic world model as the shared working record. LLM-assisted authoring stages can propose or perform authorized operations within the application (e.g. create a room, connect spaces, place an asset, inspect existing facts, modify terrain); deterministic geometry tools resolve/check the spatial encoding, and the DM inspects and edits it. The DM may also work manually or import source material. No separate, mandatory map import/export step is inherent to this approach. Saving and publishing the map preserves the actual geometry and metadata, not just the picture.

Keep generative stages, authoritative data structures and the DM's visual overlays separate; they need not align one-to-one. Dependency-aware revision of affected features, without overwriting unrelated DM decisions, is a candidate approach, not a requirement proven feasible. Do not import the entire ChaOS proposal/commit architecture into map authoring; respect the established DM-stepped collaborative workflow.

## 3. Candidate graphical interface

**PROPOSED engineering design:** DM-facing spatial editor, more akin to CAD or an interactive tabletop map than a game. Render from common authoritative data, not from individually LLM-generated SVG overlays.

| Candidate surface | Purpose |
| --- | --- |
| Viewport | Orbit/free camera, pan/zoom, top-down and perspective views; isolate floors or hide obstructions for inspection |
| Geometric overlay | Walls, openings, stairs, elevations, structural boundaries and grid/scale guides |
| Object overlay | Visible and hidden objects, movable furniture, containers, doors, character position |
| Environmental overlays | Relevant light, visibility, movement/obstructions, sound or other sensory fields, world changes; add incrementally |
| Inspector and editor | Select an object or spatial feature, view/edit its identity, dimensions, location, properties and state; move or rotate when permitted |
| LLM-assisted authoring | Interactive generation/revision from user instructions and existing map facts; deterministic validation/rendering where appropriate |

Camera position and layer visibility affect what the DM sees, not the world facts or a character's actual sensory access. A DM-authorized change to an object's location or condition updates the underlying world record, then rendering and parsing reflect that same change. Do not silently convert a transient rendering transform into an authoritative edit.

**PROPOSED technology options:** [Three.js](https://threejs.org/) is an open-source JavaScript 3D graphics library usable in a browser. Its [online editor](https://threejs.org/editor/), [orbit controls](https://threejs.org/docs/pages/OrbitControls.html) and [object transforms](https://threejs.org/docs/pages/TransformControls.html) illustrate graphical capabilities already available; they do not supply this project's world model, parser or authoring workflow. A custom software application could construct geometry directly from structured map data and render it with such a library, rather than requiring the DM to import a finished map into a generic editor. Godot or other platforms remain candidates. Three.js is an assistant recommendation, **not a DM-ratified implementation choice**. Deployment (local/hosted), storage, rendering stack and exact interaction design remain open.

Earlier SVG grid tools and map-coordinate conventions are historical/research assets; no deletion is authorized. Their geometry and measurement conventions may still prove useful. SVG export is not prohibited, but SVG is no longer the intended primary interaction surface.

## 4. Information flow: authoring versus live gameplay

**DM ACCEPTED / USER-ESTABLISHED:** The DM and LLM collaborate to author the maps for the software. The parser uses the current map and relevant character capabilities to provide what that specific character can perceive. The DM input, parsed information and relevant committed character STATE must arrive together for ChaOS cognitive processing.

**PROPOSED representation of the boundaries, not a final transport contract:**

```mermaid
flowchart TD
  DM["DM + LLM-assisted authoring"] --> Gen["Layered Map Generator / editor"]
  Gen --> Auth["Published static map + asset library"]
  Auth --> Current["Current world view"]
  Changes["DM-authorized changes / established world events"] --> Current
  Current --> View["3D DM viewer/editor"]
  Current --> Parser["Map parser"]
  Char["Observer position and applicable committed character capabilities"] --> Parser
  Parser --> Slice["Character-specific MAP_DATA"]
  Slice --> Cycle["ChaOS cycle input"]
  Narr["Character-available DM narrative / supplemental perception"] --> Cycle
  State["Relevant committed character STATE"] --> Cycle
  Cycle --> Cog["ChaOS cognition, including Spatial COT"]
  Cog --> Prop["Character proposals and selected actions"]
  Prop --> Gov["ChaOS governance / DM world resolution as applicable"]
```

**Update (2026-12-31):** Between "Character-specific MAP_DATA" and "ChaOS cycle input" there is now a prose step. The slice is turned into rich, steady prose and married to the DM's input before the character sees it. See [Character-facing prose and the turn sequence](CHARACTER_FACING_PROSE_AND_TURN_SEQUENCE.md).

During play the map generator need not generate a new map every turn. Preserve the static authored baseline and authoritative runtime changes (opened doors, relocated objects, resolved movement, elapsed-time events). The DM-facing visual editor and parser access the same current world representation while serving different functions. Ordinary maintenance of an occupied inn can return furnishings to their previous arrangement if a relevant intervening activity is established; a chair in an abandoned farmhouse does not move merely because time passes.

If the DM establishes a door opening, record that actual world change, recompute the relevant accessible geometry/perception and send the permitted narrative and parser slice together with the pertinent committed character state. The exact synchronization of these inputs (including snapshot identifiers and any changed abilities in the same cycle) is an open engineering question. Do not leak the full map or unobserved changes to the character.

### Two sources of perception — DM-established clarification

- The parser is responsible for routine, computationally supported environmental observations within defined sensory and spatial rules. DM narration ordinarily does not countermand those.
- The DM can provide exceptional or as-yet-unsupported perceptions and authoritative adjudicated events directly. Example: an X-ray vision spell allows a character to perceive a chest and occupants through an opaque wall, for which the parser does not yet implement that magical modality. The ordinary visual result and extraordinary observation are distinct sensory channels and can coexist. Do not treat unsupported calculation as evidence of absence or automatically expose the whole hidden map.
- The DM remains free to adjudicate world events and mechanics not implemented in software. ChaOS already has epistemic proposal typing and governance for its own character-state consequences. Do not duplicate all of that machinery in the parser.

## 5. Initial consumer and parser scope

The relevant canonical consumer is [ChaOS 026 — COT_SPATIAL_EMBODIMENT_PROCESSING](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/blob/main/CHARACTER_OPERATING_SYSTEM/026_COT_SPATIAL_EMBODIMENT_PROCESSING.txt). It consumes MAP_DATA (external input, not a canonical root), scene geometry, narrative input and relevant character state/law. It concerns proximity, exposure/concealment, crowding/confinement, escape and movement options, and temporary contextual effects; spatial references are currently in JUSTIFICATION unless a canonical spatial namespace is later introduced. It has no dedicated Spatial SCHEME, DYNAMICS or STATE. Our working interpretation is that the outside environment is not a separate character-state domain within ChaOS. Interpretation of the evidence and proposals about its consequences belong in ChaOS. It is a reference for the *initial interface*, not a maximum specification of the map.

**PROPOSED parser responsibilities and growth:** Resolve observer position/orientation, geometry, lighting, obstructions and accessible objects/routes from the current map. Use relevant authorized character capabilities and conditions (including active Alterations, and equipment when available) rather than universal visibility. Expand supported acoustic, thermal, atmospheric or other sensory models incrementally. The map may retain richer sensory/contextual data than any given character or parser version consumes. Objective environmental effects can also occur without conscious perception; their resolution is separate from granting knowledge.

The parser does not adjudicate psychological significance, trust, fear or durable character-state changes. It provides bounded observations/affordances and their relevant limitations; ChaOS interprets them in conjunction with DM input and character STATE. Preserve ordinary epistemic and authority separation.

## 6. Practical candidate prototype and open questions

**PROPOSED, not an imposed scope limit:** Begin with two connected rooms, a door, a movable chair, a light and a character marker. Establish a shared coordinate convention and world records; display their geometry in a basic interactive viewport; demonstrate camera changes and DM-authorized edits; save/reload; then show different parser slices from different positions, door/light conditions and sensory-capability fixtures. Include a DM-supplemented unsupported perception case. Later reconnect layered assisted generation (e.g. authorize a room or object through a structured tool) and broaden map scope. Use mock character capability records to test the parser before lifting ChaOS.

**OPEN:** Data model for 3D geometry, object identities, parent/child maps, floor/elevation and coordinate frames; reusable asset definitions versus instances; persistence, runtime overlay and revision model; selection and authoring tools; visibility and occlusion; sensory/profile exchange and epistemic limits; DM-only vs character-permitted channels; how action outcomes and position changes feed back from play; exact frontend, storage and implementation stack. Decide the first engineering slice with the DM. No graphics editor, generator, parser, or ChaOS lift has been built or measured by these notes.

## 7. DM-screen controls that ChaOS will need

**Added 2026-12-31.** These come from the ChaOS side. None is needed for the first map prototype. They are recorded here so the DM's screen leaves room for them.

| Control | What it does | Status |
| --- | --- | --- |
| Context dial | Sets how much of the earlier scene the character's LLM keeps in view: little for an errand, much more for a deep or important scene | DM-established need; form is open |
| End scene | Lets the DM say a scene is over. It would close the scene for the dial, and end ChaOS effects that last until a "scene transition" | PROPOSED |
| Shadow display | Shows the DM which old memory caused a feeling. The character only feels it | DM-established need; a later add-on |

Leaving a room is a map fact. Ending a scene is the DM's judgment, so the map should not decide it alone.

ChaOS side: [WIP 08 — Memory reframing and context](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/blob/main/CHARACTER_OPERATING_SYSTEM_WIP_NOTES/08_MEMORY_REFRAMING_AND_CONTEXT.md), [Stage Three 06 — Context and memory retrieval](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/blob/main/CHAOS_STAGE_3_PROJECT/06_CONTEXT_AND_MEMORY_RETRIEVAL.md) and [WIP 06 — Spatial effects](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/blob/main/CHARACTER_OPERATING_SYSTEM_WIP_NOTES/06_SPATIAL_REFERENCES_AND_EFFECT_EXPIRY.md).
