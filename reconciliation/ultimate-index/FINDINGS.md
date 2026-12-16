# Ultimate Mod Ecosystem — index reconciliation

Source: `extracted_chats/ExosWoW Mod Ecosystem/Project Index_ ExosWoW Ultimate Mod Ecosystem_6977f18b-5388-832e-96ee-871fdb39cd3e.md` and matching raw JSON. Initial archive Git tree `25c7db36aa2f7c1329deb3fa7abca5af7265ad10`.

## Evidence and recovery result

- 95 visible user/assistant messages (48 user, 47 assistant); all 95 matched the raw message sequence after normalizing line endings and outer whitespace.
- Raw conversation mapping has 108 nodes, all on the active ancestry path. Its additional records include empty text nodes, web search request/result records and internal non-user-visible records. No implementation payload identified in the 23 fenced blocks. No private reasoning reproduced.
- All 23 fenced copy/paste governance/concept blocks recovered with raw-node provenance in [RECOVERED_BLOCKS.md](RECOVERED_BLOCKS.md), with 12 separately preserved narrative messages (including owner charter and decisions, catalogs and refined addon concepts).
- Original `mod_ultimate` tree at initial inventory has README and PROJECT_STATUS only. Its documented intended implementation is narrower than this historical ecosystem (race/class and cross-faction). No source or runtime implementation of the conceptual catalog is verified here.

## Owner-confirmed constraints

The charter (message 1) and clarifications (7, 12, 14, 18, 34) establish AzerothCore WotLK, a modular policy-driven server-side design, independently useful modules, additive contract-based integration, immutable versioned charter and exact baseline pins with a shared machine-readable manifest. The owner chose strictness over convenience. The assistant consolidated that preference as startup refusal for missing/incompatible hard dependencies, optional integration disabling, conservative defaults, explicit interfaces/no reach-in, and enforcement through PEF. Conservative default is an assistant interpretation of the strictness selection, not a separately answered question. The terminal tuning role of ABG and its non-interference with correctness, legality and progression are explicitly user-authored. No exact compatible integrated core/DB commit set is selected in this conversation merely by choosing the pinning method; later evidence must establish the actual pins and validation.

Initial authority stack: CSA (facts) → PEF (enforcement) → Unified Races / Classes (declarative rules) → Cata Races (content) → IBS (behavior) → ABG (tuning). This is an authority flow, not a final build graph.

## Mod and server-facing component inventory

This is based on the historical 24-item catalog (message 49) plus the subsequent AID concept (74–81). The owner explicitly requested parking optional concepts for possible later adoption/removal (50), so an idea's presence does not establish approval or implementation.

| Group | Components | Dedicated uploaded conversation? |
|---|---|---|
| Original six | CSA, PEF, Unified Races / Classes, Cata Races, IBS, ABG | All six |
| Architecture/support | WSA, ESB, PCI, SVF, PLC, ATR | Five; SVF absent |
| Gameplay enhancements | DEM, WRS, TCD, AQL, EDR, RREM | None of these six located |
| Player-interactive/UI-facing concepts | GCH, EWOS, PIDS, RFCU, SMWSD, IDNU | All six |
| AI-enhanced dialogue | AID | No dedicated export located |

**25 historical concepts**, of which 17 have dedicated conversation exports (including the unnumbered ESB Concept Review). Eight lack dedicated exports: SVF (Safety & Validation Framework), DEM (Dynamic Encounter Modifiers), WRS (World Reactivity System), TCD (Tactical Combat Depth), AQL (Adaptive Quest Logic), EDR (Enhanced Dungeon Roles), RREM (Risk / Reward Exploration Mod), AID (AI-Enhanced Dialogue). SVF and AID have complete historical copy/paste concept blocks in the index; the six gameplay-enhancement concepts have narrative proposals in messages 43 and 49, not separate fenced charters. Do not silently create approved specs for missing concepts.

AID is flavor/style enhancement for existing authored NPC gossip, not unrestricted real conversation or authoritative dialogue. Preserve facts, quest state, options, eligibility and outcomes; any generated text remains subordinate to the authored meaning. The owner specifically wanted atmospheric variation that could reinforce dangerous-world context (74, 76, 78).

## Addon project and inventory

The owner wanted a distinct addon project supporting multiple mods, rather than one client addon per server mod. The initial 11 addon ideas (83) are ExosContext; ExosExplain (subsequently renamed ExosInsight at 86); ExosIntent; ExosGroupPrep; ExosDialogueFX; ExosWorldMood; ExosCoach; ExosReplay / ExosTimeline (alternative names for one idea); ExosServerStatus; ExosAdminLite; ExosAPI. ExosGuildOps is a twelfth concept proposed in response to the owner's guild-officer question (84–85). The project naming evolved from proposed ExosWoW Insight & Interface Project to ExosAddons after the owner asked for a simpler name (90). All three historical charter blocks are preserved (89,91,93), rather than replacing them with a synthetic single version.

Only ExosInsight has a dedicated exported concept chat in the initial addon group; MyGrid Overlay Implementation and UI grid system design are separate historical conversations requiring reconciliation. The owner selected ExosInsight and asked for ExosIntent plus ABG difficulty recommendations (86), not silent automatic client authority. The assistant proposed preview/accept/decline/vote within policy bounds (87).

## Open ambiguities and reconciliation findings

1. **Fact authority:** Initial charter assigns both character and world facts to CSA; WSA is later proposed as parallel world authority. Domain ownership and overlap must be resolved without silently rewriting the original charter.
2. **Dependency arrow:** The index describes the diagram as downward dependency flow while higher layers consume lower-layer published contracts. Explicitly distinguish authority/information flow from dependency direction in the future manifest.
3. **Standalone vs hard dependencies:** All mods must have independently useful features, yet some hard dependencies might refuse startup. Distinguish baseline dependencies, independent feature sets and enabled integrations.
4. **Enforcement vs policy:** PEF is the monopoly on enforcement, but the stack depicts PEF before policy. Distinguish evaluation, enforcement and information flow and verify in the component chats.
5. **SVF authority ambiguity:** The first suggestion calls SVF a pre-action gate which is advisory unless explicitly enabled; its dedicated block defines advisory-only validation. Do not infer a second enforcement authority.
6. **ABG intent:** Historical suggestions initially allow tuning around player preferences; the later owner asks for difficulty suggestions, and the assistant proposes non-binding recommendations and policy-mediated opt-in. Recover the ABG component's actual design before deciding whether automatic tuning, recommendations and consent are separate modes.
7. **Client scope:** Original server project excludes client patches and addon rewrites, while later related projects involve races/client compatibility and addons. Treat these as explicit scope boundaries or later revisions, not proof of a contradiction resolved by merging repos.
8. **Read-only addon vs input:** Charter forbids command sending but ExosIntent, IDNU and later Companion Control include player input. Distinguish non-authoritative player requests from authority, and require server-side validation. No permission or authority should be inferred from client presentation.
9. **Visibility vs access:** Proposed role-specific UI hiding is not a security boundary if protected data are delivered to clients. Need server-side authorization of any role-restricted data; no implementation has been verified.
10. **Catalog vs implementation:** The index calls the initial six existing and architecture locked, yet the index is design/reference-only; exact baseline compatibility, integration code and runtime tests remain separate evidence.

## Status

Index first-pass artifact recovery complete: all 23 fenced blocks indexed and copied, visible text/raw parity established, selected narrative artifacts preserved, missing dedicated conversations identified. Narrative design decisions still require subsystem-by-subsystem and repository-history reconciliation. The eight concepts without separate exports are recorded rather than treated as missing code. No implementation files in original repositories modified, no server deployed, no gameplay or runtime tests performed.

Next: 1. CSA Character State Authority.
