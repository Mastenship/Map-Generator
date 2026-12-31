# Map-Generator

A world generator, map editor and parser for tabletop play. The Dungeon Master and an LLM build a map together. The DM views and changes it in a simple 3D editor. The parser then tells each character only what that character can perceive.

It is being built first because it gives the [Character Operating System (ChaOS)](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS) a world to perceive. ChaOS Stage Three follows once this works.

**Status:** Design notes, the original generator source, reference material and grid tools. The new editor and parser have not been built.

## Where to start

**When notes disagree, the newer one governs.** Older notes are kept on purpose, as a record of how the ideas developed.

| Read | For |
| --- | --- |
| 1. [World editor and runtime information flow](DESIGN_NOTES/WORLD_EDITOR_AND_RUNTIME_INFORMATION_FLOW.md) | The current direction: 3D editor, parser, and what happens during play |
| 2. [Incremental construction, validation and live rendering](DESIGN_NOTES/INCREMENTAL_MAP_CONSTRUCTION_VALIDATION_AND_LIVE_RENDERING.md) | Building a map in layers, checking it, and seeing it after each step |
| 3. [Semantic objects and live DM authoring](DESIGN_NOTES/SEMANTIC_OBJECTS_AND_LIVE_DM_AUTHORING_BRAINSTORM.md) | What an object holds, private DM notes, and changing the map in play |
| 4. [Character-facing prose and the turn sequence](DESIGN_NOTES/CHARACTER_FACING_PROSE_AND_TURN_SEQUENCE.md) | **The rule that no code reaches the character**, and the order of a turn |
| 5. [Spatial references and condition reports](DESIGN_NOTES/SPATIAL_REFERENCES_AND_CONDITION_REPORTS.md) | How a character points at things, and what the parser must not reveal |
| 6. [Last-seen place record](DESIGN_NOTES/LAST_SEEN_PLACE_RECORD.md) | What a character remembers of places it has left |
| [Rebuild design notebook](DESIGN_NOTES/World_Generator_Rebuild_Design_Notebook.md) | The full history of the discussion, newest direction at the top |

Working drafts and reference: [indoor stages](DESIGN_NOTES/REVISED_COT_PASSTHROUGH_WORKING_DRAFT.txt), [outdoor stages](DESIGN_NOTES/OUTDOOR_COT_PASSTHROUGH_WORKING_DRAFT.txt), [scientific foundations](DESIGN_NOTES/COT_SCIENTIFIC_FOUNDATIONS_WORKING_DRAFT.txt), and [grid coordinates](DESIGN_NOTES/GRID_COORDINATES_AND_MAP_READING_WORKING_REFERENCE.md).

## How these notes pair with ChaOS

Each pair describes one idea from two sides. If you change one, check the other.

| Idea | Here: the world and parser | There: the character |
| --- | --- | --- |
| Prose, never code; order of a turn | [Character-facing prose](DESIGN_NOTES/CHARACTER_FACING_PROSE_AND_TURN_SEQUENCE.md) | [WIP 07 — Turn input and Shadow scan](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/blob/main/CHARACTER_OPERATING_SYSTEM_WIP_NOTES/07_TURN_INPUT_AND_SHADOW_SCAN.md) |
| Pointing at things; when effects end | [Spatial references](DESIGN_NOTES/SPATIAL_REFERENCES_AND_CONDITION_REPORTS.md) | [WIP 06 — Spatial references and effect expiry](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/blob/main/CHARACTER_OPERATING_SYSTEM_WIP_NOTES/06_SPATIAL_REFERENCES_AND_EFFECT_EXPIRY.md) |
| Memory of places | [Last-seen place record](DESIGN_NOTES/LAST_SEEN_PLACE_RECORD.md) | [WIP 05 — Place memory](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/blob/main/CHARACTER_OPERATING_SYSTEM_WIP_NOTES/05_PLACE_MEMORY.md) |
| Controls on the DM's screen | [World editor, section 7](DESIGN_NOTES/WORLD_EDITOR_AND_RUNTIME_INFORMATION_FLOW.md#7-dm-screen-controls-that-chaos-will-need) | [WIP 08 — Memory reframing and context](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/blob/main/CHARACTER_OPERATING_SYSTEM_WIP_NOTES/08_MEMORY_REFRAMING_AND_CONTEXT.md) and [Stage Three 06](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/blob/main/CHAOS_STAGE_3_PROJECT/06_CONTEXT_AND_MEMORY_RETRIEVAL.md) |
| Items, light and what a tool does | [Semantic objects](DESIGN_NOTES/SEMANTIC_OBJECTS_AND_LIVE_DM_AUTHORING_BRAINSTORM.md) | [WIP 02 — Inventory, section 9](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/blob/main/CHARACTER_OPERATING_SYSTEM_WIP_NOTES/02_INVENTORY_DISCOVERY.md) |

The full ChaOS side is indexed in its [WIP notes](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/blob/main/CHARACTER_OPERATING_SYSTEM_WIP_NOTES/README.md) and [Stage Three project](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/blob/main/CHAOS_STAGE_3_PROJECT/README.md).

## Folders

| Folder | Contents |
| --- | --- |
| `DESIGN_NOTES` | The notes above |
| `SOURCE` | The original generator, preserved |
| `REFERENCE_MAPS` | Black Mesa Facility, an earlier generated map |
| `GRID_TOOLS` | Square and hex grid drawing scripts |
| `WM` | Exported planet images: climate, heightmap, land mask and satellite view. Not yet described in the notes |
