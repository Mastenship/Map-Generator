# Map rebuild brainstorm — Semantic objects, LLM authoring and live DM improvisation

**Recorded:** 2026-12-30  
**Status:** Brainstorming / exploratory design notes. The architect explicitly wants ideas preserved for later comparison, not a finalized schema, technology decision, implementation plan or new constitutional law.  
**Companion:** [Graphical direction and runtime information flow](WORLD_EDITOR_AND_RUNTIME_INFORMATION_FLOW.md). Continue to preserve the historical generator and working drafts.  
**Follow-ups (2026-12-31):** [Character-facing prose and the turn sequence](CHARACTER_FACING_PROSE_AND_TURN_SEQUENCE.md), [Spatial references and condition reports](SPATIAL_REFERENCES_AND_CONDITION_REPORTS.md), [Last-seen place record](LAST_SEEN_PLACE_RECORD.md). For carried items, see ChaOS [WIP 02 — Inventory](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/blob/main/CHARACTER_OPERATING_SYSTEM_WIP_NOTES/02_INVENTORY_DISCOVERY.md).

## 1. Directions from the Dungeon Master

The following record the architect's expressed interests and intended workflow in this conversation. Specific implementations below are proposals to investigate, not approved designs.

- Could an LLM work with a 3D graphical library such as Three.js through the new software to help generate maps, instead of merely importing a finished map into a generic editor?
- Investigate whether the original layered generator can provide the contextual **construction STATE** from which the LLM can then build a spatial map. It may be a useful intellectual foundation despite the need to rebuild the practical software.
- The map file should retain rich non-graphical details, including taphonomic signatures, descriptive and sensory properties, and individual objects' significance within the environment. These should be inspectable by selecting objects in the DM's graphical map.
- There should be a dedicated DM-notes section and a separate surface for the information to be passed to the character LLM. The architect envisages a small, table-like property inspector, with rows and columns of distinct properties for an object. The character must receive selected perceptual evidence, not automatically all of the DM's knowledge.
- During gameplay the DM wants to leave the current map open, respond to a character's proposed action, improvise, and alter the map on the fly **before** the parser produces the slice accompanying the next DM narrative. The software must not restrict the DM to only the situations contemplated during map authoring.
- Preserve the agreed separation: parser supplies character-dependent perceptions, the DM can supply extraordinary unsupported results, and ChaOS interprets evidence and governs proposed character-state changes. Complete the map tool/parser first, before beginning the ChaOS Stage Three implementation.

## 2. Possible division of labor: backdrop and construction

**ASSISTANT PROPOSAL:** Treat the existing generator's layered reasoning as a potential producer of contextual construction state, rather than require its old output format to be the final 3D map. Investigate which COTs can be reused with revised interfaces and which need new responsibilities. This is not evidence that the old generator already produces correctly situated, valid geometry or performs exceptionally well.

The [historical merged generator](../SOURCE/merged_output.txt) already defines world physical premises, terrain, climate, hydrology, asset libraries, settlement founding logic, history, and indoor foundational parameters, room functions and asset variants. Its indoor foundational parameters include building purpose, material base, history and major requirements; asset variants inherit contextual definitions and sensory characteristics. The [indoor pass-through draft](REVISED_COT_PASSTHROUGH_WORKING_DRAFT.txt) adds habitation/history, architectural space program and separate taphonomy/traces. The [outdoor draft](OUTDOOR_COT_PASSTHROUGH_WORKING_DRAFT.txt) similarly distinguishes geology, geography, land use, history and taphonomy.

Candidate handoff:

```mermaid
flowchart TD
  A["DM and LLM: layered domain discovery"] --> B["Construction STATE: context, requirements, assets, established facts"]
  B --> C["LLM-assisted spatial authoring"]
  C --> D["Construction tools / geometry validation"]
  D --> E["Structured, authoritative working map"]
  E --> F["3D graphical DM editor"]
  F --> E
  E --> C
  E --> G["Publish authored baseline"]
```

The construction state is an authoring condition/input, **not** ChaOS character STATE and not necessarily final world truth. Establish which contextual facts and constraints the DM has already adopted, which requirements are provisional, and which geometry still needs to be worked out. If a parent map already fixes a river, settlement, street, or building location, do not silently replace it with a new invention. If a rough building grid or room count is merely preliminary, allow it to be revised with the DM.

Illustrative existing-generator example: the blacksmith workshop COTs establish a long-lived workshop with attached living quarters, local timber/stone, older foundations, a forge rebuilt after a previous fire, and functional requirements. Those details can guide architectural layout, hearth location, furnaces, storage, circulation, light, smell, traces of rebuilding and everyday occupation. They are causal context, not just decorative prose.

A COT can produce substantive semantic detail even when its stage has no immediate graphical output. Revisit its material constraints and dependent records when geometry changes. Retain the original human–LLM iterative review method and the separation of actual environmental facts from fictional character interpretation.

### Candidate tool interface

An LLM does not need to generate a new JavaScript renderer or manipulate raw mesh vertices for every wall. A custom application might expose constrained, composable tools that operate on the world model, validate geometry and cause Three.js (if selected) to display it. Both DM direct edits and LLM-assisted authoring could use the same underlying application operations.

| Illustrative tool | Candidate responsibility |
| --- | --- |
| CREATE_SPACE / CONNECT_SPACES | Build a room, route, opening or multi-level connection from dimensions and relationships |
| PLACE_ASSET / EDIT_OBJECT | Instantiate a defined asset or modify authorized world properties |
| SET_ORIENTED_FEATURE | Place a feature against a wall, on a surface or relative to an existing spatial reference |
| INSPECT_REGION / INSPECT_OBJECT | Return actual relevant geometry, identities, properties and constraints to the authoring LLM |
| ADD_TRACE | Associate a non-graphical or renderable physical signature with a feature, surface or region |
| VALIDATE_GEOMETRY | Identify overlaps, disconnected access, inconsistent dimensions or other checkable contradictions |
| PREVIEW_OBSERVER | Obtain the parser output for a selected character position and sensory profile |

Tool names and arguments are deliberately illustrative. The result should reflect actual execution and any validation error, not "success" solely because a model said it succeeded. The DM remains in control of revisions. Explore both direct LLM/tool integration and generating structured instructions in an existing interactive LLM session for the application to consume; cost, transport, and integration are unsettled. Three.js would only provide graphical capabilities, not the entire editor, parser or world database. No platform is selected.

## 3. Semantic object records: the inspector is not just a geometry editor

**DM direction:** A small table associated with each selectable object should expose attributes that need not have any graphical representation, including DM-only notes and what is meaningfully available to a character.

**ASSISTANT PROPOSAL:** Think of the editor as a spatial viewport plus a *semantic object inspector*. Each object instance has a stable identity and structured records, which the inspector renders as rows/columns. This does not imply creating a separate physical SQL table for every object. A database, document format, or hybrid could implement shared records and flexible property lists; storage design remains open. Keep machine-readable values for mechanically relevant properties, and text for nuance that does not have to be mechanically calculated. Do not require every object to instantiate every conceivable field.

Candidate inspector sections:

| Section | Possible content | Who uses it? |
| --- | --- | --- |
| Identity and spatial form | Object reference, asset/type, position, orientation, dimensions, parent space, support/container relationships | DM/editor; parser resolves what is perceptible |
| Physical and functional properties | Material, present condition, open/closed, contents, movable, actual light source, relevant sensory/mechanical properties | DM/world and parser calculations; not automatically character knowledge |
| Observational descriptions | Feature-specific visual, sound, smell, touch or other sensory descriptors, inspectability/conditions | DM and authorized parser projection |
| Taphonomic signatures | Wear, scratches, repairs, residues, displacement, causal associations and physical location | DM; character-visible evidence only where observable |
| DM-only notes and history | Narrative significance, secrets, causal explanations, intended context, unresolved possibilities | DM/authorized authoring workflow only |
| Runtime/revision information | Current world changes, provenance or links to prior events, if recorded | DM/runtime and independent inspection as appropriate |

**Important refinement:** The authored potentially observable descriptions and the parser's actual outgoing slice are different things. The latter is derived for a specific observer and moment; don't maintain two independent competing accounts of a single physical fact. Some mechanically relevant facts (the existence of a hidden compartment, a material's occult properties, a secret lock mechanism) may be necessary for the software to calculate results without being available to the character. Restrict the outgoing projection rather than relying on a character LLM to ignore forbidden DM notes. Treat free DM notes as narrative/planning context, not automatically machine-actionable truth. Distinguish a secret that is already established from a possible idea the DM has not decided.

The authoring collaborator and the character LLM play different roles. The former may be given authorized private context to construct the world; the latter must not automatically inherit it.

### Candidate reuse and instance properties

The old generator's asset library contains reusable definitions, historical parentage, sensory data, affordances and taphonomic state. An asset definition could provide dimensions/default materials and common sensory descriptors; a placed instance references it and records distinct properties and actual current state. A tavern's dozen chairs may use one shared design, but one chair has a damaged leg, another has an inscription under its seat, and a third has been moved upstairs. Changing the template must not silently rewrite established individual histories; evaluate inheritance, revisions and local overrides explicitly.

Avoid a massive universal object ontology before a few working examples clarify which typed properties are truly required. A candidate hybrid is a small core schema plus validated extensible property/trace groups, with descriptive text for the long tail of fictional properties. The exact vocabulary and data format—including JSON, relational records, or an export package—are open.

## 4. Taphonomic signatures: the map as observable evidence

The [indoor taphonomy stage](REVISED_COT_PASSTHROUGH_WORKING_DRAFT.txt) already passes forward scratches, wear, dust, corrosion, fractures, residues, repairs, displacements, damage patterns, affected feature references and possible event/process associations. The [outdoor taphonomy stage](OUTDOOR_COT_PASSTHROUGH_WORKING_DRAFT.txt) does comparable work for land use, weathering, ruins, vegetation, soil and historical remnants. Preserve normal occupation, maintenance and ordinary material history, not only dramatic plots. Causal explanations are not automatically part of the character's perception.

**ASSISTANT PROPOSAL:** Represent traces as attachable, addressable semantic records. Many can be descriptive and need never be modeled into the mesh. A trace can reference an object, a specific surface/local position, a structural feature, a physical region, or multiple related features as appropriate. Distinguish:

- What is physically present now: a burn, broken hinge, stain, worn finish, displaced item, residue, repaired patch.
- What can be observed: description of shapes, textures, smells/sounds, location, size and any known observational constraints. Record which modality or inspection could reveal it. Do not encode the explanation in the observable wording if it isn't itself perceived.
- How it came to be: a DM-established cause, chronological relation or linked historical event when known; leave genuinely unknown causes unspecified. This may be secret, or an interpretation rather than a settled fact.
- Whether it materially changes geometry or mechanics: e.g., a paint chip is a semantic trace; a destroyed door is also a physical change to the world representation. Do not let a note and the geometry contradict one another silently.

For a small first example (schema and names are illustrative, not approved). **This record stays behind the screen.** The character receives [prose, never code](CHARACTER_FACING_PROSE_AND_TURN_SEQUENCE.md):

```yaml
object_id: OBJ_0042
asset_reference: OAK_WRITING_DESK
material: OAK
condition: WEATHERED
properties:
  drawers: 3
  locked_drawers: 1
observations:
  - descriptor: Faded varnish on the exposed surface
    modality: VISUAL
    access: ORDINARY_VISIBLE
  - descriptor: Carved initials on the underside
    modality: VISUAL
    access: INSPECT_UNDERSIDE
traces:
  - trace_id: TRC_0081
    attached_to: EASTERN_DRAWER_LOCK
    visible_description: Several short irregular gouges around the lock
    modality: VISUAL_TACTILE
    access: CLOSE_INSPECTION
    dm_only_cause_reference: EVENT_0021
dm_only_notes:
  established_history: Formerly belonged to the missing magistrate
  event_0021: The lock was damaged during an unsuccessful attempt to force it
  brainstorming: Possible significance to the character's investigation; not itself a world event
```

The DM inspector might show every row and causal link, while an exploration character merely receives "a weathered desk with faded varnish." If they approach and inspect, the parser may add "several short irregular gouges around the drawer lock." If they look underneath, the initials may become perceptible. They must infer or discover the history separately; a scratch alone does not establish who made it or why. The fixture can test both inclusion and non-disclosure.

The ability to observe an object does not necessarily convey all its properties. An identity label such as "magistrate's secret desk" might itself leak knowledge; use appropriately neutral character-facing referents and preserve stable internal identity for tracking. The parser should convey within-supported-modality limitations, not imply that omitted or imperceptible properties do not exist. A strong fictional sense beyond implemented mechanics can be supplied by the DM.

A physical trace can move with a specific object when the object moves; a mark on the floor should remain anchored in the correct world location. Structural or surface changes may require reconciliation or a new projection. Multiple marks may reference one event without the character being told that they are connected. Those are candidates for spatial/semantic lineage, not a mandate for a complete causal simulation.

## 5. Live gameplay and improvisation

**DM direction:** With the map open, allow the DM to alter it before the parser sends the next perceptual slice with the next input. A character may request an action or prompt an unexpected idea. The DM should not have to regenerate the map or open an external text editor to improvise.

Examples: add a letter to a drawer, move a chair, introduce an unusual sound source, reveal a hidden compartment, add a taphonomic detail, change lighting or choose an alternate outcome. This is compatible with the prior separation of authored static baseline and authorized runtime overlay, but the exact persistence design needs exploration.

**ASSISTANT PROPOSAL:** Provide a unified working editor that makes ordinary world updates and newly established detail easy, rather than a cumbersome mandatory workflow. Distinguish the following possible underlying change histories even if the DM uses the same interaction to edit:

| Change | Example |
| --- | --- |
| Realized world event | A character breaks a window or actually moves a chair |
| Previously unspecified detail established by the DM | The DM decides an unopened drawer contains an old letter |
| Revelation of an existing fact | A hidden feature was already present but becomes perceptible |
| Correction/revision | The DM repairs a mistaken wall position or changes an earlier authoring choice |

A reveal may alter epistemic access without altering the underlying object. A newly authored historical fact is not necessarily a physical change occurring at the present time. A character's attempted action does not itself establish the outcome or acquire world write authority. Do not silently make previous perception histories "as if" they were always different. Keep these distinctions recoverable to the extent needed, but avoid requiring the DM to classify every trivial edit manually. Explore lightweight defaults and optional explicit history.

**ASSISTANT PROPOSAL — Send Next Turn:** The DM edits the current map and composes narrative/exceptional perceptions, then triggers preparation of a coherent cycle. At that boundary, take the relevant current world revision and character position/capability state, calculate the character's perceptual slice, and assemble it with the DM narrative and relevant committed ChaOS STATE. Version identity and any edit after capture are open implementation issues. The DM direct input is not subordinate to the parser; the DM may provide extraordinary sensory results the parser does not support. Normal parser calculations and DM-supplied exceptional narrative can coexist. The character's cognition and persistent proposals remain governed by ChaOS.

```mermaid
flowchart TD
  A["Character attempts an action"] --> B["DM resolves / improvises in live editor"]
  B --> C["Authorized current map and relevant changes"]
  B --> D["Character-available DM narrative"]
  C --> E["Map parser: current observer and environment"]
  F["Relevant committed character STATE / capabilities"] --> E
  E --> G["Next-cycle input package"]
  D --> G
  F --> G
  G --> H["ChaOS cognition / proposals"]
```

This must not cause the parser to disclose private inspector fields or newly authored facts before their perceptual conditions are met. A world effect may occur without conscious perception; physical consequence and knowledge are separate questions. The parser doesn't need to duplicate ChaOS's mutation governance.

## 6. Additional ideas worth exploring (ASSISTANT PROPOSALS, not requirements)

1. **Observer preview and visibility debugger.** A DM selects a character, position, orientation, illumination and available senses. The UI shows the exact pending parser output and perhaps, in a separate DM-only view, explains why a detail is included/excluded. Compare ordinary sight, torchlight and a supported special ability. A preview alone is not an actual in-game observation sent to the character. This could reveal leaks or missing detail before play.
2. **Layered semantic overlays.** In addition to geometry, allow overlays for traces, objects/containers, inspectable or hidden features, light sources, accessible routes, sound sources, and changed state. A taphonomic trace marker is enough to point the DM to its property table; no realistic scratch texture is required. Camera clipping, hidden roofs, layer filters and DM-only overlays affect the display, not external world truth or character perception.
3. **Two views of a selected object.** A "DM inspector" shows authoritative properties, authored descriptions and private notes; a "character preview" shows only the projection available under specified conditions. A quick reveal/DM supplement action is useful for improvised extraordinary perceptions. Keep DM-only action controls visibly distinct from character output.
4. **Reusable semantic prefabs and linked asset libraries.** A desk, ordinary door, hearth or wagon may have both a simple geometric template and inherited semantic defaults; the DM or authoring LLM can instantiate and customize them. Reuse country/region/site asset libraries and contextual inheritance, including specified materials/architectural traditions, without losing unique object histories. Don't assume all chairs, doors or maps use the same property group.
5. **Local editing and constrained authoring tools.** The DM can select a room or object, ask "add evidence of ordinary occupation without inventing a tragedy," and review proposed details/placements. Tool calls should operate on that scope and return actual results, not regenerate unrelated rooms or overwrite prior choices. An alternative to direct integration is structured patches/imports from an interactive LLM session. The amount of automation is up to the DM.
6. **Evidence relationship view.** Optionally connect several traces to an established event or process in the inspector (e.g., soot, a repaired beam and new floorboards after an old fire). This is an authoring and diagnostic aid for maintaining causal consistency; the parser sends only observed traces. No requirement to force each environment to have a secret plot.
7. **Change history / undo / checkpoints.** Explore local undo and save/reopen of DM edits; maintain the identity of moved or modified objects. Present a simple distinction between current edits, an authored map baseline, and play history. Distinguish editing mistakes/authoring revisions from established in-world events; decide how to handle revision after a character already perceived something. Do not require the DM to perform extensive administrative work or introduce blanket OTTC-style approvals.
8. **Inspection granularity.** Broad scene overview, nearby visual detail, deliberate inspection, manipulation, and extraordinary senses may warrant different observation granularity. The parser could supply concise ambient observations automatically and return more detail when an action, new position or relevant cue warrants it. Test missed evidence and false disclosure: do not truncate important cues solely for token economy or treat a search result as proof of absence. How inspection requests reach the DM/parser and how dice/mundane checks are resolved remains open.
9. **Structured spatial affordances.** Consider queryable support, containment, adjacency, access, cover and relative position. A chair can be sittable; a drawer might be locked; a hidden object need not be visible. The parser should provide supported observable affordances/limitations, and DM adjudication determines actual attempted-action outcomes. The character may try something not anticipated in any tool list.
10. **A compact initial map test and replay.** Two rooms, a door, a desk or table, a movable object, a light, a character marker, a hidden mark/compartment and an improvised change. Verify that moving the object updates the common world representation, changing camera alone does not, different views yield different parser slices, secrets remain hidden unless authorized, the DM can override a missing mechanic, and save/reload preserves semantics and identity. Compare a generated backdrop-to-build handoff with manual construction. This is a candidate first practical exercise, not a scope limit for the eventual generator.

## 7. Open questions for the next brainstorming session

- What contextual construction STATE should existing indoor and outdoor stages output at each resolution? Which fields are now constraints, descriptive context, candidate geometry or established placements?
- How should a small, extensible object/property schema participate in asset inheritance and actual map geometry without creating contradictory duplicate records?
- What fields are private to the DM, what are descriptive but potentially observable, and what are mechanically needed but not automatically discloseable? How is a new ad hoc property typed or made available to the parser without changing the entire library?
- Which geometrical coordinates and per-feature/local anchors matter for a trace, object placement and later world edits? What visibility/access criteria should be supported first?
- How will the authoring LLM obtain actual results, inspect current map data and apply authorized changes? Which tools are needed first, how are errors repaired and what costs does API integration impose?
- How should the DM preview, commit, amend or undo an edit before the next parser slice, and how will evidence and world-state history be retained after the character has actually received an observation?
- What initial DM interface and file/database choice make practical construction easiest while supporting export, future richer maps and ChaOS integration? No technology has been selected.

The first implementation should be informed by these questions, not constrained by this brainstorming note. None of these candidate mechanisms has been implemented, qualified, or empirically measured.

**Related ChaOS sources:** [026 — Spatial Embodiment Processing](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/blob/main/CHARACTER_OPERATING_SYSTEM/026_COT_SPATIAL_EMBODIMENT_PROCESSING.txt); [Stage Three cognitive input and Shadow retrieval notes](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/blob/main/CHAOS_STAGE_3_PROJECT/05_COGNITIVE_INPUT_AND_SHADOW_RETRIEVAL.md). The map tool/parser are external environment infrastructure; character cognition and measurement continue to be separate workstreams.
