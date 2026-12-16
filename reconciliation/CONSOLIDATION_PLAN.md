# ExosWoW / AzerothCore — proposed consolidation plan

Status: **first-pass conversation reconciliation complete; structure proposed, not approved or materialized.** No original repository retirement, live deployment change, source migration or implementation authorized by this record.

## Evidence baseline

- 45 uploaded Markdown/raw pairs reviewed; per-conversation reconciliation records preserve source blob IDs, message/node provenance, artifacts, limits and open decisions.
- 18 mod ecosystem conversations, 4 addon conversations, 23 operational conversations.
- 22 paired operational variants compared against original `blaine-azerothcore` exports. The final November diagnosis only has the uploaded variant.
- 1,055 newer-export fenced block occurrences identified; 2 additional distinct older-only fenced contents identified. Counts are occurrences, not unique finished files. Recovered blocks include code, commands, config, documentation, examples, and failed revisions; sensitive or out-of-scope content is withheld or referenced. Exact uploaded archives are retained, not rewritten.
- Historical file-creation payloads include Faction Free audit/handoff, Realm Control installer/controller revisions, clone script and patches, ARAC launch patch generators, and Worgoblin handoff. These are historical sanitized derivatives, not byte-exact production files.
- Original four default-branch trees: 167 blobs inventoried; additional Ultimate agent branch and governed task pointer verified. Private GACP handoff and manifest reviewed without republishing their contents. Expected historical discovery result and named docs were not found on their expected branch paths.
- No proprietary WoW client binaries, client data, art, third-party addons/mods, live databases or credentials should be materialized in consolidated Git. Public derivatives exclude identified credentials; already-imported archive history may contain sensitive material, requiring a separate explicit sanitization/rotation decision.

## Proposed repository layout

A single repository is a shared engineering and governance boundary, not a monolithic executable. Create directories only when their first actual artifacts are migrated.

```text
exoswow-azerothcore/
├── README.md
├── PROJECT_STATUS.md
├── docs/
│   ├── architecture/
│   ├── governance/
│   ├── requirements/
│   └── operations/
├── server/
│   ├── modules/
│   │   ├── compainion/      # original module, separately buildable
│   │   └── ultimate/        # original integration, gated discovery first
│   └── compatibility/       # schemas, module/core pin manifests, evidence
├── client/
│   ├── addons/
│   │   ├── compainion-control/
│   │   ├── mygrid/          # historical recovery only until selected/validated
│   │   └── exosinsight/      # optional concept; no implementation implied
│   └── profiles/            # manifests and launcher integration, no client assets
├── control-plane/
│   ├── realm-control/       # CLI and lifecycle backend
│   └── web-dashboard/       # local front end, delegates to governed backend
├── deployments/             # templates, manifests, scripts; no live state
├── tests/                   # meaningful project-wide/integration tests
├── records/                 # decisions, runs, validation, provenance
├── extracted_chats/         # original immutable historical evidence
└── reconciliation/          # findings, historical artifacts, source inventory
```

This is a proposed logical map; do not create empty component directories or pretend designs are implemented. Preserve module source layout, build conventions, SQL and per-component tests inside existing component boundaries; adjust the final names after owner review.

## Current implementation versus intended functionality

| Component | Evidence-backed condition | Consolidation treatment |
|---|---|---|
| Original blaine AzerothCore governance and setup | Original default branch contains extensive S0 governance/build records; later historical operational evidence exceeds stated S0. | Import approved docs, requirements, decisions, validation, manifests and original authored deployment source where found. Do not rewrite older records as current. |
| CompAInion | Existing server module 0.3A C++/config/world + character SQL, historical manual core behavior documented. | Preserve entire original module and history independently. No roster/LLM, tank/healer or additional profiles claimed. |
| CompAInion Control | Existing v0.2 Lua/TOC, audited seven actions, validation scripts; no authoritative companion state. | Preserve addon separately, document explicit server command boundary. |
| Ultimate | Main docs only; older working branch task pointer requires GACP static-discovery result; missing result/deliverables. | Preserve branch and requirements; request owner decision to recover/complete old governed discovery. No implementation. |
| ExosWoW component concept set | 25 historical server/support concepts; 17 independent mod conversations; 12 addon concepts. | Preserve documentation/requirements; only implement after authority and interface decisions. |
| MyGrid, ExosInsight, Legacy Gear | MyGrid historical Lua variants but unresolved center/snap behavior; ExosInsight and Legacy Gear concept artifacts. | Keep historical variants and concept records; no fabricated implementations. |
| Realm Control and web dashboard | Historical v1–v5 progression, Steam profile switching, v3 five realm verification and later six-realm internal update; recovery includes several source generation payloads. | Locate actual local current originals/unique uncommitted dashboard change before selecting canonical source; preserve historical candidates, reconstruct only when evidence supports it. |
| November deployment incident | User reports startup works, functional issues remain; 7 backup files created/verified but not restore-tested. | Separate incident branch/workstream, targeted ARAC investigation after safe recovery-point checks, no indiscriminate rebuild or current-state assumptions. |

## Boundaries that must survive consolidation

1. **One canonical source repository; independent runtime units.** Each realm gets its own world/character state; one shared authentication service, Vanilla is the only approved derivation parent. Stock clean baseline and Vanilla+AHBot template are distinct.
2. **Server authority versus player UI.** CSA/WSA fact ownership, PEF policy/enforcement, IBS behavior, ABG advisory tuning. No authority bleed. Clarify CSA read-only vs PIDS declarations, WSA versus CSA world facts, PEF mandatory local audit versus optional ATR, ESB optional vs hard dependency, PCI/EWOS/GCH presentation overlaps. Explicitly classify Companion Control and IDNU/PIDS command/signal boundaries rather than silently weakening ExosAddons read-only charter.
3. **Ultimate original implementation.** Demonstrated experiences are behavioral references, not copied or stacked third-party modules. Worgen/Goblin and ARAC client DBC collision requires compatibility and deliberate record-level design. Separate player cooperation, NPC allegiance, actual independent reputation gain, quest eligibility, explicit local hostility and scripted enemies. Neutral is not friendly.
4. **Client profiles versus client distribution.** One launcher with isolated compatible profile activation; manifests, checksums and dependency information—not proprietary MPQs/DBC/client binaries or third-party copied content. No cross-realm character exposure simply because account login is shared; explicit compatible clone/portability operation is its own future service.
5. **Platform and deployment.** External development source, internal stable runtime: COPY only, no automatic deletion of development originals. Host filesystem paths are local environment data, not portable canonical configs. Do not touch internal active deployment during repository migration. Running all six simultaneously is not required; manual lifecycle and concurrency controls, no unsolicited auto-start. Preserve independent local service and database state outside Git.
6. **Governance and recovery.** Source paths/pins, local working trees, uncommitted files, chronology, authorization, provenance and rejected variants remain explicit. No new release or production claims without evidence. Preserve private material privately, credential rotation and history sanitization are separate explicit decisions.

## Proposed migration phases (Codex handoff gate)

1. **Owner accepts/modifies this layout.** Check original default and non-default branches, tags, commit reachability, licenses, nested Git repositories, remote identities and local working-tree status. Identify exact local source for Realm Control, clone script, dashboard and unique changes. No move/delete, no full drive hash, no production runtime access.
2. **Design source import and history preservation.** Create an isolated reconciliation/migration branch of destination. Keep old branch/tags in a verified archive or import history through an appropriate Git history-preserving strategy; do not flatten without owner approval. Plan paths and collision report. Existing tracked exports and current reconciliation files remain unchanged.
3. **Migrate original authored components in controlled groups.** Governance/records first; server module and client companion control with existing tests and SQL; Ultimate docs and GACP pointer separately. Exact source versions and license/provenance recorded. Recover local-only implementations as separate evidence-backed artifacts, not generated third-party/runtime content.
4. **Consolidated documentation and component validation.** Verify Git tree, manifest/hash comparisons, no secret/private identifiers, no copied client/server data, preserved tests, component-local build interfaces. Run only safe offline validations and record results. Runtime tests and all service/db changes remain separately authorized.
5. **Resolve the open Ultimate discovery gate and operational incident.** Restore/find GACP discovery result or authorize a new read-only discovery; do not bypass owner acceptance. ARAC failed-creation evidence and backup restore-test plan require their own engineering handoff. No replacement of databases or active deployment from this repo migration.
6. **Final owner review and only then decide archival/retirement.** Keep original repos accessible until all history, unique files, license boundaries and references are demonstrably accounted for. No force-push, deletion or archival of originals as part of this first pass.

## Next decision

Confirm the logical repository structure and authorize only Phase 1 (read-only source/history/local reconciliation). The first pass does not certify every inactive raw branch, attachment binary, tool output, missing local-only file, implementation or runtime behavior. Any later migration needs verification against the actual original Git and local source trees.
