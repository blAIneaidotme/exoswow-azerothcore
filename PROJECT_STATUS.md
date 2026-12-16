# PROJECT_STATUS — ExosWoW / AzerothCore

## Current phase — historical ingestion and reconciliation

- 45/45 uploaded conversation pairs inventoried (90 files).
- Four original repository snapshots inventoried; 167 total file blobs across their trees.
- 22 matching historical conversation IDs in original AzerothCore repo; all 44 corresponding file blobs differ. Content comparisons pending.
- **22/45 first-pass artifact recovery complete (48.9%)**: 18/18 ExosWoW Mod Ecosystem incl. Ultimate index; 4/4 ExosWoW Addons Project; 0/23 operational AzerothCore.
- Ultimate index: 95/95 visible messages matched with raw JSON, 23 fenced blocks and 12 additional narrative artifacts recovered.
- 17 dedicated mod records and four addon records committed; historical user contracts distinguished from unconfirmed assistant proposals; cross-component ambiguities documented in each.
- 25 historical server-side or supporting concepts from the Ultimate index (17 have independent exports); 12 addon concepts. Eight server-side concepts have no dedicated export.
- MyGrid: 64/64 and 22/22 visible messages text-matched; 57 + 41 fenced blocks and directly pasted Core.lua preserved. Screenshots referenced but binary assets unavailable. Multiple unsuccessful versions retained. Fullscreen measurements and actual installed runtime validation remain outstanding.
- One combined historical Companion Control 0.1.0 tool source payload recovered. Current v0.2.0 remains separate.
- Open boundaries include CSA/WSA ownership, PEF mandatory audit versus optional ATR, PIDS declarations versus CSA read-only authority, and addon read-only charter versus command/input control.
- No source migration or runtime validation performed; original repositories remain intact.

## Next

1. Operational history in conversation-ID chronological order, starting with Drive Preparation for AzerothCore; pairwise comparison with corresponding historical original repo variants.
2. Confirm architecture and independently useful module boundaries after all 45 first-pass recoveries; prepare consolidated migration plan and Codex engineering handoff.

See [source inventory](reconciliation/SOURCE_INVENTORY.md), [initial findings](reconciliation/INITIAL_FINDINGS.md), [Ultimate index findings](reconciliation/ultimate-index/FINDINGS.md), [recovered index blocks](reconciliation/ultimate-index/RECOVERED_BLOCKS.md), [mod ecosystem](reconciliation/mod-ecosystem/) and [addons](reconciliation/addons/).
