# ExosWoW — AzerothCore

Consolidation and historical reconciliation workspace for Blaine Smith's AzerothCore and ExosWoW projects.

The first historical pass is complete: 45 paired conversations and 22 corresponding older operational export variants reconciled. This repository preserves source evidence and proposed component boundaries. It is not yet a merged or deployable server; the [proposed consolidation plan](reconciliation/CONSOLIDATION_PLAN.md) requires owner review before source/history migration.

## Sources

- [Extracted historical chats](extracted_chats/) — 45 paired Markdown/raw JSON conversations at initial import, organized by historical project folders.
- [Source inventory](reconciliation/SOURCE_INVENTORY.md) — pinned Git trees and file-level identities.
- [Initial reconciliation findings](reconciliation/INITIAL_FINDINGS.md) — early evidence and unresolved authority boundary.
- [Ultimate Mod Ecosystem index reconciliation](reconciliation/ultimate-index/FINDINGS.md) — recovered 25-component concept catalog, 12-addon catalog, and unresolved architectural boundaries.
- [Recovered index blocks](reconciliation/ultimate-index/RECOVERED_BLOCKS.md) — 23 historical governance/concept blocks and 12 narrative artifacts, pinned to source nodes.
- [Server mod concept and contract reconciliation](reconciliation/mod-ecosystem/) — 17 dedicated conversations, including CSA, PEF, Unified Races / Classes, Cata Races, IBS, ABG, and optional authority, explanation, telemetry, UI and transport concepts.
- [Addon reconciliation](reconciliation/addons/) — four conversations; ExosAddons charter, ExosInsight, and both MyGrid histories with 98 fenced artifacts plus directly pasted Core.lua.
- [Operational conversation reconciliation](reconciliation/operational/) — historical realm builds, AHBot/derived realms, launcher and control-plane development, source variant comparison, historical file-creation payloads and sanitized recovery records.
- [Proposed modular monorepo structure and migration gates](reconciliation/CONSOLIDATION_PLAN.md).
- [Project status](PROJECT_STATUS.md).

Original repositories remain independent evidence sources:
- [blaine-azerothcore](https://github.com/blainesmith33/blaine-azerothcore)
- [mod-compainion](https://github.com/blainesmith33/mod-compainion)
- [blaine-compainion-control](https://github.com/blainesmith33/blaine-compainion-control)
- [mod_ultimate](https://github.com/blainesmith33/mod_ultimate)

## Reconciliation policy

Preserve source exports, historical variants, provenance, implementation evidence and unresolved contradictions. Do not assume a more recent export supersedes an older one. Distinguish intended features from verified implementation. No final monorepo layout or retirement of the original repositories until the reconciliation and migration plan are reviewed.
