# PROJECT_STATUS — ExosWoW / AzerothCore

## Current phase — historical ingestion and reconciliation

- 45/45 uploaded conversation pairs inventoried (90 files).
- Four original repository snapshots inventoried; 167 total file blobs across their trees.
- 22 matching historical conversation IDs in original AzerothCore repo; all 44 corresponding file blobs differ. Content comparisons pending.
- **1/45 first-pass artifact recovery complete**: Ultimate Mod Ecosystem project index (95/95 visible messages matched with raw JSON, 23 fenced blocks and 12 additional narrative artifacts recovered).
- Three additional conversations had initial targeted reviews: ExosAddons Project Index, ExosInsight, Addon creation and control; full artifact reconciliation pending.
- 25 historical server-side or supporting concepts from the Ultimate index (17 have independent exports); 12 addon concepts. Eight server-side concepts have no dedicated export in the supplied set; preserve the catalog and available concept blocks.
- One combined historical Companion Control 0.1.0 tool source payload recovered. Current v0.2.0 remains separate.
- Ten architectural ambiguities recorded in the Ultimate index findings, including fact authority, dependency direction, and addon read-only versus command/input boundaries.
- No source migration or runtime validation performed; original repositories remain intact.

## Next

1. CSA — Character State Authority. Continue the numbered mod conversations and recover artifacts with original provenance.
2. Reconcile the 22 corresponding operational source variants, retaining both when they differ.
3. Confirm architecture decisions and independently useful module boundaries; prepare a consolidated migration plan and Codex engineering handoff.

See [source inventory](reconciliation/SOURCE_INVENTORY.md), [initial findings](reconciliation/INITIAL_FINDINGS.md), [Ultimate index findings](reconciliation/ultimate-index/FINDINGS.md), and [recovered index blocks](reconciliation/ultimate-index/RECOVERED_BLOCKS.md).
