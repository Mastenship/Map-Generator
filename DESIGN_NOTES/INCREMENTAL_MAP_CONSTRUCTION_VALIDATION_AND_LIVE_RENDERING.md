# Incremental map construction, deterministic validation and live rendering

**Recorded:** 2026-12-30  
**Status:** DM-endorsed direction and exploratory engineering notes, not an implemented architecture or finalized data contract.  
**Companions:** [Rebuild design notebook](World_Generator_Rebuild_Design_Notebook.md), [World editor and runtime information flow](WORLD_EDITOR_AND_RUNTIME_INFORMATION_FLOW.md), [Semantic objects and live DM authoring brainstorm](SEMANTIC_OBJECTS_AND_LIVE_DM_AUTHORING_BRAINSTORM.md).

## 1. Problem and decisions from the discussion

The historical generator is an accumulated, layered, DM-editable authoring process, not a one-shot LLM prompt. See the [indoor](REVISED_COT_PASSTHROUGH_WORKING_DRAFT.txt) and [outdoor](OUTDOOR_COT_PASSTHROUGH_WORKING_DRAFT.txt) pass-through drafts. Each COT reads established facts, produces its own contribution, writes it into the evolving scratchpad, and exposes it to the DM for review or correction. Earlier notes describe intermediate drawings as optional previews and the final synthesis as a distinct step.

**DM ACCEPTED — updated direction:** Retain collaborative, step-by-step COT construction, but have the evolving map represented in a structured working file/model. A completed COT adds or changes the relevant portion of that record. Deterministic machinery checks the result independently of the LLM, and the graphical editor refreshes after each completed COT so the DM can see what has been built thus far. The renderer and parser ultimately consume the same authoritative map product. Reusable asset libraries are created and saved to make later maps easier to assemble.

**Important distinction:** "Append to the file" means add or update its logical records, preserving identities and established facts; it does not require appending raw bytes to a text file, duplicating world facts, or regenerating unrelated sections. A COT can introduce a layer, extend a prior layer or revise earlier data when a dependency demands it. The DM can inspect and correct the working map at any point.

This adds a live visual feedback loop to the original assembly-line method. It does not introduce a mandatory ChaOS-style proposal/commit process into map authoring, insist on a new formal approval interaction for each write, or replace the science-informed COTs with a renderer.

**PROPOSED / OPEN:** The exact working/final file format, editor technology, validation machinery, update transport, asset serialization and parser contract are not yet selected. Three.js remains a candidate graphics library, not an adopted platform.

## 2. Information flow during construction

```mermaid
flowchart TD
    A["DM instructions + current working map + relevant contextual construction STATE"] --> B["LLM executes next authoring COT"]
    B --> C["Structured contribution: additions / revisions"]
    C --> D["Independent deterministic checks"]
    D --> E["Updated working map"]
    E --> F["Refresh DM viewport, overlays and object inspector"]
    F --> G["DM review and edits"]
    G --> A
    D --> H["Report missing prerequisites, warnings or invalid changes"]
    H --> B
    H --> G
    E --> I["Final completeness checks and publication"]
    I --> J["One authoritative map file/package"]
    J --> K["DM display/editor"]
    J --> L["Map parser"]
```

- The historical generator may supply the conceptual backdrop/construction STATE: physical and geographic setting, material resources, cultural and historical circumstances, function, occupancy, inherited map facts and selected asset definitions. Test how much of its existing work can be retained or adapted rather than assuming its old output is directly renderable.
- Each authoring COT operates on relevant current facts and context. It should not have to recreate the entire map from memory or repaste all preceding textual artifacts. The original COT's responsibility, dependencies, significant decisions and DM corrections remain meaningful.
- A COT output can include geometric records, asset definitions and instances, relationships, property values, environmental sources, contextual descriptions and other non-graphical data. Not every COT will visibly alter the geometry.
- **Candidate:** Use structured additions/updates expressed through constrained editor operations or structured stage outputs. Deterministic code applies them to the persistent record and can serialize the entire resulting file as needed. The LLM may generate the complete map through its sequence of contributions; it need not manually retype the complete serialized file after every stage. This is a possible implementation of the DM's intended final LLM-assisted map product, not an adopted transport or storage decision.
- The viewport reads the resulting world model, not free-form narrative or untrusted executable renderer code. Display choices (camera, clipping, overlays, selected object) do not change world truth. A deliberate DM geometry/property edit does.

## 3. Independent deterministic verification

**Problem:** Fluent LLM output and a visually plausible map are not proof that data is valid, spatially consistent, usable by rendering machinery, or consumable by the parser.

**PROPOSED:** Define machine-checkable contracts for the structured contributions and working map. Evaluate the actual produced data and actual tool results, not an LLM's assertion that its output is valid. Checks should be relevant to the current COT and the dependencies already established.

| Check family | Illustrative responsibilities |
| --- | --- |
| Structure | Required fields for the current kind of record; recognized types; numeric values and units; schema version; distinguish unspecified, incomplete and deliberately absent details. |
| Identity and references | Unique stable feature/asset IDs; valid links to existing or explicitly deferred records; correct parent/child references; retain local instance overrides. |
| Coordinates and geometry | Finite coordinates; coherent units, origin, scale, floor elevations and transforms; valid geometric primitives; positive dimensions; known shared walls, openings, connectivity, containment and support. |
| Physical and spatial relationships | Check applicable collision/overlap, clearances, actual wall faces, room extents and other explicitly encoded constraints; flag dependencies invalidated by changed upstream facts. Intentional intersections, fictional exceptions and not-yet-built dependencies require appropriate handling rather than blanket rejection. |
| Renderer usability | Check that relevant geometry/material definitions are representable by the adapter; required asset references resolve; scene creation succeeds or returns usable diagnostics. Rendering visual plausibility alone is insufficient. |
| Parser usability | Independently check that applicable queryable geometry, entity IDs, spatial relationships and observation properties are structurally consumable by the parser; do not assume renderability guarantees parseability. |
| Publication | Check completeness for the declared map scope and supported consumer contracts, resolve required references, preserve asset dependencies, validate save/reload and make the defined baseline available to both consumers. |

These are candidate check families, not a universal object ontology or a claim that every spatial relation can be determined from a preliminary schema.

**Boundary:** Deterministic verification can establish whether a record satisfies an explicit contract or violates a modeled constraint. It cannot independently establish that a particular cultural history, settlement choice, architectural style, narrative placement or inferred taphonomic cause is appropriate merely because the file is valid. These require domain-informed DM/LLM discussion and, where appropriate, specialist knowledge. Preserve intended fictional exceptions explicitly; do not infer exceptions simply to make erroneous geometry pass.

### Incomplete drafts vs completed maps

A foundation can be valid before any furniture exists; the renderer can depict the foundation and the parser's later furniture queries can be unsatisfied. Distinguish "not constructed yet" from "invalid" and from "absent by design." Before the relevant dependencies exist, defer their associated checks; once they do, re-run the affected checks. Final publication has a stronger completeness requirement than an intermediate construction stage. Validation should not prevent the DM from seeing a useful partial map.

**Candidate error handling:** Return specific field/record IDs, violated constraints and diagnostic values to the authoring LLM and DM. Distinguish blocking malformed data, warnings, missing/deferred dependencies and valid results. If a contribution cannot be applied or rendered coherently, retain access to the last usable representation and visibly report what could not be processed; never quietly portray it as the current valid map. The DM can correct the data or ask the LLM to repair the relevant contribution. Preserve the original live-edit workflow rather than adding an automatic governance approval cycle. Recovery, storage of invalid drafts, rollback/checkpoint policy and validation scheduling are open.

## 4. Refresh the graphical editor after each COT

**DM ACCEPTED:** At the completion of each COT, expose the current accumulated map in the graphical editor. This is a working assembly view, not a claim that intermediate stages constitute finished maps. It allows the DM to discover spatial or interpretive errors early, before subsequent stages build on them.

- A terrain, room, circulation or furnishing COT can visibly add or alter geometry.
- A history, asset-library or taphonomy COT might only add property records, evidence markers, or semantic overlays. Its update should still be inspectable.
- Direct DM edits use the same authoritative world representation; the next COT should consume the revised facts.
- A simple renderer can initially regenerate its display from the current structured model after each COT. Later, an implementation might update only changed scene elements or inspector data and preserve the camera, selections and display settings, rather than reconstruct the entire scene. Do not mandate an optimization before a prototype establishes the need.
- The viewport must not become a separate independently authored map. Two views of the same map may differ in selected layers or point of view but must describe the same world.

**Open:** Exact refresh trigger and automation interface; how reference/dependency changes propagate; which incomplete features to display, label or suppress; how validation diagnostics appear in the UI; and whether DM edits also trigger the same validation/refresh path. The latter is a strong candidate for consistency.

## 5. One authoritative map product, reusable assets and final assembly

The intended final product is a complete map record rich enough for the DM display and for the parser to slice from the character's perspective. The parser does not read screenshots, reconstruct the world from triangles, or expose DM-only notes to the character. A renderer-specific scene/cache can be derived from the map without becoming a second source of world truth.

**DM ACCEPTED / existing direction:** Build asset libraries during the layered process, save and retrieve them for later maps, and preserve each map's own relevant assets/context so child maps can inherit meaningful established world facts. See the notebook's portable asset-library and scale-inheritance discussions and the COT working drafts.

**Proposed refinements:**

- Distinguish reusable asset definition, placed instance and graphical representation. Reuse geometry and semantic defaults without transferring an unrelated object's damage, history, unique identity or current location.
- Package or explicitly resolve the exact asset definitions the map depends on. A saved map should remain reproducible without silently acquiring a different asset version. Pinning versions, embedding definitions or preserving equivalent snapshots are candidate techniques; do not force a central asset registry.
- Keep relevant asset/parent-map provenance and meaningful shared feature identities to support geographic continuity. Later revisions to a template should not rewrite an already established map or unique object history by accident.
- Ensure environmental sources, operating conditions and derived fields are distinguishable. Example: a working forge might produce light, noise, heat and smoke; if extinguished, its current effects change. The original object and its historical traces do not disappear. Runtime derivation depends on available machinery and the map's declared facts.
- **Candidate final assembly:** Once the required COT layers are complete and DM-reviewed, deterministic serialization/assembly publishes a complete coherent map file/package from accumulated records, alongside any useful derived display artifacts. The LLM can supply a final semantic synthesis where needed, but should not be required to rewrite every established coordinate, asset or field just to create a file. This differs from the older "LLM reads the scratchpad and synthesizes a final map" design; compare both in the rebuild. No exact format (JSON, database-backed export, scene format or other package) is selected.

## 6. Relation to the parser and gameplay

Construction is not the same as a character's cognitive cycle. The DM ultimately opens the authoritative map and may edit it on the fly. When the next gameplay input is prepared, the parser takes the pertinent current world revision and authorized character position/capabilities, calculates a perceptual slice, and supplies it alongside the DM's narrative and relevant committed ChaOS STATE. **Update (2026-12-31):** the slice reaches the character as [prose, never code](CHARACTER_FACING_PROSE_AND_TURN_SEQUENCE.md). The structured records described in this note are for the software, the DM and the authoring LLM.

The parser checks discussed here concern structural compatibility and actual query execution, not certification that the character's interpretation is correct. Use separate tests for visibility and permitted sensory projections, including DM-only information leakage, unsupported sensory modes, and changes in the environment. The DM retains authority to supply extraordinary perceptions the software does not yet model. Do not duplicate the ChaOS governance mechanism inside the generator.

## 7. Candidate practical demonstration

Start with an illustrative map of two connected rooms, a wall/door, one reusable furniture asset, a light source, a hidden trace and a character marker. The following is a proposed engineering test, not a reduction of the intended map-generator scope:

1. Establish the contextual construction STATE and create the working map with units and stable identities.
2. Run successive COT contributions for room geometry, openings, assets, placement, light and semantic trace properties. After each completed stage, independently validate its data and refresh the DM-facing view/inspector.
3. Intentionally introduce a duplicate ID, an out-of-range/invalid placement, an unresolved required asset reference and a later edit that changes a dependent record. Verify precise failure/warning/dependency reports. Demonstrate an incomplete-but-valid stage, not just fully completed maps.
4. Correct the working map in the DM editor; verify the next COT reads the corrected values and the viewport reflects them. Confirm that changing camera alone cannot mutate world data.
5. Publish, save and reload the final map with its relevant asset definitions. Verify renderer and parser consume the same map revision and preserve object identities. Reuse an asset on another map without inadvertently altering the original.
6. Query different observer positions or capabilities; verify different lawful perceptual slices, no access to DM-only notes, and correct incorporation of a permitted DM-supplied exception. Change the map before the next parser request and check that the new slice reflects the intended revision.

Success criteria should be measurable using concrete fixtures and expected outputs, not merely a demonstration that the LLM or UI says the process worked. This is a staged construction and contract-verification test; it is not a claim of exhaustive semantic correctness.

## 8. Open decisions for future engineering

- Map model/schema and serialization, working draft versus final file, update operations and version/dependency conventions.
- Which historical COT outputs can establish usable construction STATE; which responsibilities need replacement or reordering.
- Coordinate conventions at different scales, numerical tolerances, geometry representation, assets and inheritance.
- Independent validation rule set, incremental applicability and diagnostic/recovery UX.
- Editor/renderer selection (Three.js is still a candidate), rendering adapters, and refresh granularity.
- Parser data/observer contracts, confidentiality of DM notes, environmental source/field derivation and tests.
- Whether to implement machine-driven final assembly as proposed, and exact asset-library packaging.

No software changes, production architecture, benchmarks or completed validation implementations are asserted by this note. The source and historical COT working drafts remain intact; this document records the newer direction for the rebuild.
