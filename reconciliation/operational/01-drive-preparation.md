# Drive Preparation for AzerothCore — historical reconciliation

Status: historical recovery; not authorization to modify physical drives, publish private add-ons, or deploy services.

## Source and variant comparison

- Destination Markdown blob `eafb9e2089595a343e600a7ae669a9081365c3fb` and raw blob `12b2703663a073f408e8746f4a6a15f5d368d31e`: `extracted_chats/Azerothcore/Drive Preparation for AzerothCore_6a590fba-5358-83e8-b6d4-4fcad1db8e69.md` and corresponding .raw.json.
- Original repository Markdown blob `e86e35ba79bf59ef03f623abe777ac5ad11ab996` and raw blob `b98c2d107cd06084692937334abf8023d0d8e764`: `exported_chats/Drive Preparation for AzerothCore_6a590fba-5358-83e8-b6d4-4fcad1db8e69.md` and corresponding .raw.json in `blainesmith33/blaine-azerothcore`.
- 67/67 new Markdown and 86/86 old Markdown messages mapped to raw user/assistant text or tool-call records (whitespace-normalized); the older export includes 19 additional visible progress or tool-call entries. Neither assistant tool requests nor private reasoning are republished.
- New raw has 194/194 active nodes; old has 178/178. All 178 older IDs are present in the newer raw; 16 additional newer tool-call/response nodes. Both variants retained at their original source; they must not be treated as interchangeable.
- Both versions contain 75 fenced blocks (74 distinct normalized contents), with no unique fenced content in either variant. One referenced image, binary not supplied. User-pasted execution outputs and final handoff are narrative evidence.

## Key recovered artifacts and historical facts

1. Drive verification and storage migration: user-supplied Codex outputs report verified migration to a portable exFAT mirror; Linux-native ext4 becomes authoritative for filesystem-sensitive work. Historical material included exact drive serial/UUID, hashes, paths, and run logs; those details stay in source evidence rather than being repeated in a public derivative. No live disk check conducted here.
2. Platform vision: a local-first AI-assisted creation platform for community-authored AzerothCore changes, distinct from hosted-game service. Package manifest and SDK/validator/adapter ideas, founder-controlled commercial orchestration, community contribution/licensing options, free creation versus paid assurance. These are proposed commercial boundaries, not a public release approval.
3. Multi-realm compatibility: shared client experience, explicit per-realm capabilities; patch manifests and dependency/conflict/hash activation; isolated caches, Linux/Wine vs Windows profiles. Canonical character service concept, portable common state plus realm extensions, active realm lease, synchronize versus fork. No shared raw character database.
4. Optional private Azure deployment separated from community services. Future deployment concept, no validated hosted service.
5. Project foundation and handoff: governance, control plane, package/manifest structures, private intake, platform-specific paths, migration logs and baseline pins. Preserve user instruction excluding private family addons from GitHub; do not acquire or migrate their source. No third-party game client or game assets recovered/distributed here.
6. Deferred owner decisions: licensing, contribution agreements, public/private repository boundaries, addon publication rights, canonical client validation and patch disposition, staging promotion, retained copies, first demo. Final read-only checkpoint proposed before further changes; this reconciliation did not execute such historical commands.

## Comparison with original repository

- `records/decisions/ADR-0001-project-directory-and-platform-separation.md` (blob `cdb7ed2f57ef8dff03391ea6190108e8f4a76687`) establishes exFAT authoritative root in July 14 S0 decision. July 16 handoff says ext4 is authoritative Linux workspace and exFAT private mirror. Later explicit migration ADR/evidence must resolve this; neither override silently.
- `records/decisions/ADR-0002-multi-realm-server-architecture.md` and `docs/architecture/multi-realm-architecture.md` require unique per-realm databases and shared-compatible login if validated. The portability service design is compatible only as a separately governed service, not shared raw database. Character and patch portability manifests are recoverable conceptual artifacts, not verified code.
- `records/decisions/ADR-0009-azerothcore-project-service-and-hosting-boundary.md` permits original tooling and integration/support, prohibits selling access/hosting realms and distributing proprietary game content. Private personal Azure realm proposal is distinct from commercial hosting; no cloud implementation verified.
- `docs/governance/public-release-governance.md` requires explicit human approval, validation and sanitization. Records here are draft historical recovery, not a release. No private/family addon source, live secrets, tool-invocation payloads, or device identifiers republished.
- Original tree includes governance and staging records; no exact July 16 migration script/artifact found by name in inventoried original repositories. Source records are leads for local Codex recovery; do not fabricate missing script.

## Historical fenced artifacts

75 occurrences preserved in order below, with private paths/identifiers withheld as indicated. Existing uploaded archive is the exact text source. Distinct versions were not collapsed.

### New Markdown message 19, block 1 (yaml)

Raw node: `c70f8117-b20e-4b0f-97d6-76c5f117e2e4`. 

```yaml
change_type: quest_chain
target_core: azerothcore-wotlk
affected_domains:
  - world_database
  - scripts
  - localization
client_change_required: false
risk_level: moderate
```

### New Markdown message 27, block 1 (text)

Raw node: `9cba8dd8-86c5-4654-936d-60445955e1a2`. 

```text
Proprietary AI platform
        │
        │ files, manifests, Git operations,
        │ command execution, SQL plans, APIs
        ▼
Open AzerothCore adapter
        │
        ▼
AzerothCore and compatible modules
```

### New Markdown message 27, block 2 (text)

Raw node: `9cba8dd8-86c5-4654-936d-60445955e1a2`. 

```text
PUBLIC
community-spec/          Documentation and package standard
sdk/                     MIT or BSD licensed interfaces
validators/              Public validation tools
adapters/azerothcore/    GPL-compatible integration code
reference-mods/          Individually declared licenses
community-docs/          Public documentation

PRIVATE
orchestrator/            AI intent and planning engine
knowledge-packs/         Curated compatibility intelligence
desktop-app/             Commercial interface
certification/           Official validation and signing
commercial-updater/      Paid maintenance and update system
```

### New Markdown message 32, block 1 (text)

Raw node: `d7de3f81-6206-4cd0-a81a-73f249c61258`. Private local path or identifier withheld in this derivative; exact source is retained in the uploaded export.

```text
[historical-mount-path]
├── shared/
├── linux/
└── windows/
```

### New Markdown message 32, block 2 (text)

Raw node: `d7de3f81-6206-4cd0-a81a-73f249c61258`. 

```text
shared/
├── governance/
├── documentation/
├── manifests/
├── schemas/
├── upstream/
│   └── azerothcore-wotlk/
├── modules/
├── sql/
├── patches/
├── knowledge-corpus/
├── modification-packages/
├── client-assets/
├── checksums/
└── records/
```

### New Markdown message 32, block 3 (text)

Raw node: `d7de3f81-6206-4cd0-a81a-73f249c61258`. 

```text
linux/
├── checkouts/
├── build/
├── runtime/
├── containers/
├── scripts/
├── toolchains/
├── configs/
├── packages/
└── recovery/
```

### New Markdown message 32, block 4 (text)

Raw node: `d7de3f81-6206-4cd0-a81a-73f249c61258`. Private local path or identifier withheld in this derivative; exact source is retained in the uploaded export.

```text
[historical-mount-path]
```

### New Markdown message 32, block 5 (text)

Raw node: `d7de3f81-6206-4cd0-a81a-73f249c61258`. 

```text
windows/
├── checkouts/
├── build/
├── runtime/
├── containers/
├── scripts/
├── toolchains/
├── configs/
├── installers/
├── packages/
└── recovery/
```

### New Markdown message 32, block 6 (text)

Raw node: `d7de3f81-6206-4cd0-a81a-73f249c61258`. 

```text
shared/clients/
├── 3.3.5a-base/
├── manifests/
├── patches/
└── compatibility/

linux/clients/
├── launchers/
├── wine-prefix-templates/
└── linux-specific-configs/

windows/clients/
├── launchers/
├── installers/
└── windows-specific-configs/
```

### New Markdown message 40, block 1 (text)

Raw node: `2524cfca-1a11-4b3c-9133-cded8eac6759`. 

```text
Shared WoW 3.3.5a client
        │
        ├── Realm A profile
        ├── Realm B profile
        ├── Realm C profile
        └── Realm D profile
```

### New Markdown message 40, block 2 (yaml)

Raw node: `2524cfca-1a11-4b3c-9133-cded8eac6759`. 

```yaml
character_id: CHR-000184
required_capabilities:
  core:
    - azerothcore-wotlk
  races:
    - human
  classes:
    - warrior
  modules:
    - transmog
    - custom-professions-v2
  items:
    - standard-wotlk
    - smith-custom-weapons-v1
  maps:
    - standard-wotlk
  client_patches:
    - custom-items-pack-v1
```

### New Markdown message 40, block 3 (yaml)

Raw node: `2524cfca-1a11-4b3c-9133-cded8eac6759`. 

```yaml
realm_id: REALM-CREATIVE-01
supported_capabilities:
  modules:
    - transmog
    - custom-professions-v2
  items:
    - standard-wotlk
    - smith-custom-weapons-v1
  maps:
    - standard-wotlk
```

### New Markdown message 40, block 4 (text)

Raw node: `2524cfca-1a11-4b3c-9133-cded8eac6759`. 

```text
character requirements ⊆ realm capabilities
```

### New Markdown message 40, block 5 (text)

Raw node: `2524cfca-1a11-4b3c-9133-cded8eac6759`. 

```text
Global identity
├── name
├── account ownership
├── race
├── class
├── appearance
├── level
├── common inventory
├── common skills
└── portable progression

Realm-specific extensions
├── realm reputation
├── realm quests
├── custom currencies
├── custom achievements
├── custom items
└── module-owned data
```

### New Markdown message 40, block 6 (text)

Raw node: `2524cfca-1a11-4b3c-9133-cded8eac6759`. 

```text
Canonical character service
          │
          ├── Realm A adapter
          ├── Realm B adapter
          └── Realm C adapter
```

### New Markdown message 40, block 7 (text)

Raw node: `2524cfca-1a11-4b3c-9133-cded8eac6759`. 

```text
Character CHR-000184
Active realm: REALM-B
Lease state: LOCKED
```

### New Markdown message 40, block 8 (text)

Raw node: `2524cfca-1a11-4b3c-9133-cded8eac6759`. 

```text
Aldren — Level 42 Human Warrior
✓ Standard Realm
✓ Professions Realm
✕ Custom Classes Realm
  Missing: smith-custom-weapons-v1
```

### New Markdown message 40, block 9 (text)

Raw node: `2524cfca-1a11-4b3c-9133-cded8eac6759`. 

```text
Nyra — Level 63 Custom Chronomancer
✕ Standard Realm
✕ Professions Realm
✓ Experimental Realm
```

### New Markdown message 40, block 10 (text)

Raw node: `2524cfca-1a11-4b3c-9133-cded8eac6759`. 

```text
Move/synchronize character
```

### New Markdown message 40, block 11 (text)

Raw node: `2524cfca-1a11-4b3c-9133-cded8eac6759`. 

```text
Fork character into realm
```

### New Markdown message 42, block 1 (text)

Raw node: `8bf7b105-3ec1-4174-86f0-dda209308933`. 

```text
Select character or realm
        ↓
Read character requirements
        ↓
Compare with realm capabilities
        ↓
Determine required client patch bundle
        ↓
Activate that client profile
        ↓
Launch WoW and connect
```

### New Markdown message 42, block 2 (yaml)

Raw node: `8bf7b105-3ec1-4174-86f0-dda209308933`. 

```yaml
required_client_capabilities:
  - custom-items-v2
  - expanded-races-v1
  - custom-interface-v3
```

### New Markdown message 42, block 3 (yaml)

Raw node: `8bf7b105-3ec1-4174-86f0-dda209308933`. 

```yaml
realm: Experimental Realm
client_profile: experimental-v4
patches:
  - custom-items-v2
  - expanded-races-v1
  - custom-interface-v3
```

### New Markdown message 42, block 4 (text)

Raw node: `8bf7b105-3ec1-4174-86f0-dda209308933`. 

```text
clients/shared/3.3.5a-base/
```

### New Markdown message 42, block 5 (text)

Raw node: `8bf7b105-3ec1-4174-86f0-dda209308933`. 

```text
clients/shared/patches/
├── custom-items-v2/
├── expanded-races-v1/
├── custom-interface-v3/
└── high-resolution-models-v1/
```

### New Markdown message 42, block 6 (text)

Raw node: `8bf7b105-3ec1-4174-86f0-dda209308933`. 

```text
clients/shared/profiles/
├── standard/
├── professions/
├── experimental/
└── custom-classes/
```

### New Markdown message 42, block 7 (text)

Raw node: `8bf7b105-3ec1-4174-86f0-dda209308933`. 

```text
clients/runtime/active/
```

### New Markdown message 42, block 8 (text)

Raw node: `8bf7b105-3ec1-4174-86f0-dda209308933`. 

```text
character requirements ⊆ realm capabilities
```

### New Markdown message 42, block 9 (text)

Raw node: `8bf7b105-3ec1-4174-86f0-dda209308933`. 

```text
realm client requirements ⊆ available patch bundles
```

### New Markdown message 42, block 10 (text)

Raw node: `8bf7b105-3ec1-4174-86f0-dda209308933`. 

```text
Character unavailable

Realm support: PASS
Client support: FAIL

Missing patch:
expanded-races-v1
```

### New Markdown message 46, block 1 (text)

Raw node: `d9b9381f-e55b-4c5e-b3fe-d5bc1a85caab`. 

```text
LOCAL SYSTEMS
├── AzerothCore servers and databases
├── WoW clients and patch overlays
├── Local AI models
├── Source builds and testing
├── Character portability service
└── Private projects and knowledge corpora

AZURE FREE-TIER LAYER
├── Public project website
├── Community documentation
├── Package and capability registry
├── Manifest validation API
├── Realm/profile metadata
├── Project planning
└── Lightweight monitoring
```

### New Markdown message 46, block 2 (text)

Raw node: `d9b9381f-e55b-4c5e-b3fe-d5bc1a85caab`. 

```text
creators
packages
package_versions
realm_capabilities
client_profiles
patch_dependencies
compatibility_results
certification_records
```

### New Markdown message 46, block 3 (text)

Raw node: `d9b9381f-e55b-4c5e-b3fe-d5bc1a85caab`. 

```text
Azure Static Web Apps
└── Public site and registry interface

Azure Container Apps
└── Read-only validation and compatibility API

Cosmos DB Free Tier
└── Public manifests and capability metadata
```

### New Markdown message 46, block 4 (text)

Raw node: `d9b9381f-e55b-4c5e-b3fe-d5bc1a85caab`. 

```text
User submits modification manifest
                ↓
Container Apps validator
                ↓
Schema, dependency and capability checks
                ↓
Cosmos DB registry lookup
                ↓
Validation report returned to website
```

### New Markdown message 46, block 5 (text)

Raw node: `d9b9381f-e55b-4c5e-b3fe-d5bc1a85caab`. 

```text
Server compatibility: PASS
Client compatibility: PASS
Character portability: CONDITIONAL

Required:
- custom-items-v2
- expanded-professions-v1

Conflict:
- patch-models-v3 conflicts with patch-models-legacy
```

### New Markdown message 46, block 6 (text)

Raw node: `d9b9381f-e55b-4c5e-b3fe-d5bc1a85caab`. 

```text
shared/platform/cloud/azure/
├── README.md
├── architecture/
│   ├── free-tier-boundary.md
│   ├── data-classification.md
│   └── threat-model.md
├── infrastructure/
│   └── bicep/
├── registry-api/
├── registry-web/
├── schemas/
└── operations/
    ├── cost-guardrails.md
    └── teardown.md
```

### New Markdown message 48, block 1 (text)

Raw node: `c2a483e4-38a0-4497-94ea-9c951bed0033`. 

```text
Your Steam Deck / Windows system
        │
        │ private VPN or tightly restricted access
        ▼
Azure private realm network
├── AzerothCore authserver
├── AzerothCore worldserver
└── Azure Database for MySQL
```

### New Markdown message 48, block 2 (text)

Raw node: `c2a483e4-38a0-4497-94ea-9c951bed0033`. 

```text
Private Azure VNet
├── VM
│   ├── authserver
│   └── worldserver
│
└── MySQL Flexible Server
    ├── acore_auth
    ├── acore_characters
    └── acore_world
```

### New Markdown message 48, block 3 (text)

Raw node: `c2a483e4-38a0-4497-94ea-9c951bed0033`. 

```text
Local Development
        ↓
Build and verify
        ↓
Create signed deployment package
        ↓
Deploy to private Azure realm
        ↓
Run smoke and compatibility tests
        ↓
Connect through private client profile
```

### New Markdown message 48, block 4 (yaml)

Raw node: `c2a483e4-38a0-4497-94ea-9c951bed0033`. 

```yaml
deployment_id: DEPLOY-AZURE-PRIVATE-001
visibility: private
provider: azure
realm_profile: personal-experimental
allowed_identities:
  - blaine-steamdeck
  - blaine-windows
public_listing: false
public_registration: false
```

### New Markdown message 50, block 1 (text)

Raw node: `087d1410-6c96-4169-a850-843fb18147a8`. Private local path or identifier withheld in this derivative; exact source is retained in the uploaded export.

```text
[historical-mount-path]
├── governance/
│   ├── project/
│   ├── architecture/
│   ├── decisions/
│   └── licensing/
│
├── repositories/
│   ├── reference-environment/
│   ├── public-platform/
│   ├── private-orchestrator/
│   └── adapters/
│
├── platform/
│   ├── schemas/
│   ├── validators/
│   ├── package-system/
│   ├── ai-adapters/
│   ├── orchestration/
│   └── services/
│
├── control-plane/
│   ├── realms/
│   ├── capabilities/
│   ├── client-profiles/
│   ├── compatibility/
│   ├── character-portability/
│   ├── leases/
│   └── deployments/
│
├── shared/
│   ├── upstream/
│   │   └── azerothcore-wotlk/
│   ├── clients/
│   │   └── wow/
│   │       └── 3.3.5a-12340/
│   │           ├── bases/
│   │           ├── patches/
│   │           ├── profiles/
│   │           └── addons/
│   ├── modules/
│   ├── mods/
│   ├── packages/
│   ├── capability-catalog/
│   └── knowledge/
│
├── linux/
│   ├── checkouts/
│   ├── builds/
│   ├── containers/
│   ├── runtime/
│   ├── scripts/
│   ├── toolchains/
│   └── client-runtimes/
│
├── windows/
│   ├── manifests/
│   ├── source-management/
│   └── compatibility/
│
├── deployments/
│   ├── local/
│   ├── azure-private/
│   └── community-services/
│
├── intake/
│   └── 2026-07-16-root-transfer/
│
└── records/
    ├── audits/
    ├── inventories/
    ├── checksums/
    ├── migrations/
    ├── imported-patches/
    ├── quarantine/
    └── legacy/
```

### New Markdown message 50, block 2 (text)

Raw node: `087d1410-6c96-4169-a850-843fb18147a8`. Private local path or identifier withheld in this derivative; exact source is retained in the uploaded export.

```text
[historical-mount-path]
├── governance/
│   ├── bundles/
│   ├── source-archives/
│   └── manifests/
│
├── platform/
│   ├── public/
│   ├── private-releases/
│   ├── schemas/
│   └── manifests/
│
├── shared/
│   ├── upstream/
│   ├── clients/
│   │   └── wow/
│   │       └── 3.3.5a-12340/
│   │           ├── bases/
│   │           ├── patches/
│   │           ├── profiles/
│   │           └── addons/
│   ├── modules/
│   ├── mods/
│   ├── packages/
│   ├── capability-catalog/
│   └── knowledge/
│
├── linux/
│   ├── launchers/
│   ├── scripts/
│   ├── containers/
│   │   └── manifests/
│   ├── builds/
│   │   └── manifests/
│   ├── runtime/
│   │   └── manifests/
│   └── clients/
│       └── profiles/
│
├── windows/
│   ├── launchers/
│   │   ├── powershell/
│   │   └── batch/
│   ├── installers/
│   ├── builds/
│   │   └── manifests/
│   ├── runtime/
│   │   └── manifests/
│   └── clients/
│       └── profiles/
│
├── deployments/
│   ├── local/
│   ├── azure-private/
│   └── community-services/
│
├── intake/
│   └── 2026-07-16-root-transfer/
│
└── records/
    ├── audits/
    ├── inventories/
    ├── checksums/
    ├── migrations/
    ├── quarantine/
    └── legacy/
```

### New Markdown message 50, block 3 (text)

Raw node: `087d1410-6c96-4169-a850-843fb18147a8`. 

```text
shared/clients/.../ChromieCraft/base/
```

### New Markdown message 50, block 4 (text)

Raw node: `087d1410-6c96-4169-a850-843fb18147a8`. 

```text
shared/clients/wow/3.3.5a-12340/
├── bases/
│   ├── imported-chromiecraft-20260716/
│   └── canonical-base/              # created only after validation
├── patches/
├── profiles/
└── addons/
```

### New Markdown message 50, block 5 (text)

Raw node: `087d1410-6c96-4169-a850-843fb18147a8`. 

```text
control-plane/realms/REALM-001/realm.yaml
control-plane/capabilities/catalog/
control-plane/client-profiles/PROFILE-001/profile.yaml
control-plane/character-portability/schemas/
control-plane/compatibility/rules/
control-plane/leases/
```

### New Markdown message 50, block 6 (text)

Raw node: `087d1410-6c96-4169-a850-843fb18147a8`. 

```text
deployments/
├── local/
│   ├── steamdeck/
│   └── workstation/
├── azure-private/
│   ├── infrastructure/
│   ├── realm-manifests/
│   ├── networking/
│   ├── deployment/
│   └── teardown/
└── community-services/
    ├── registry/
    ├── validation-api/
    └── documentation-site/
```

### New Markdown message 67, block 1 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. Private local path or identifier withheld in this derivative; exact source is retained in the uploaded export.

```text
[historical-mount-path]
```

### New Markdown message 67, block 2 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. Private local path or identifier withheld in this derivative; exact source is retained in the uploaded export.

```text
Samsung SSD 830 Series
Serial: [identifier withheld]
Filesystem: ext4
UUID: [identifier withheld]
```

### New Markdown message 67, block 3 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. Private local path or identifier withheld in this derivative; exact source is retained in the uploaded export.

```text
[historical-mount-path]
```

### New Markdown message 67, block 4 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. Private local path or identifier withheld in this derivative; exact source is retained in the uploaded export.

```text
Toshiba MQ04ABF100
Serial: [identifier withheld]
WWN: [identifier withheld]
Filesystem: exFAT
UUID: [identifier withheld]
```

### New Markdown message 67, block 5 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. Private local path or identifier withheld in this derivative; exact source is retained in the uploaded export.

```text
[historical-home-path]
```

### New Markdown message 67, block 6 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. 

```text
82864e6d1aaa749a5dafebcaf31343584bb76a328bf37bf82f832e91569cf488
```

### New Markdown message 67, block 7 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. 

```text
d20adabed68023e845938a8d1faa643bbb5eca06c0845a2f8b48082cc39f0cc8
```

### New Markdown message 67, block 8 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. Private local path or identifier withheld in this derivative; exact source is retained in the uploaded export.

```text
[historical-home-path]
```

### New Markdown message 67, block 9 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. Private local path or identifier withheld in this derivative; exact source is retained in the uploaded export.

```text
[historical-home-path]
[historical-home-path]
```

### New Markdown message 67, block 10 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. Private local path or identifier withheld in this derivative; exact source is retained in the uploaded export.

```text
[historical-mount-path]
```

### New Markdown message 67, block 11 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. 

```text
HEAD: fe8b078de121c48bf450817aac6eed210f444fc6
Branch: main
Status: clean
Remote: git@github.com:blainesmith33/blaine-azerothcore.git
Strict fsck: passed
```

### New Markdown message 67, block 12 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. Private local path or identifier withheld in this derivative; exact source is retained in the uploaded export.

```text
[historical-mount-path]
```

### New Markdown message 67, block 13 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. 

```text
HEAD: 34a8bd6655c02448d3da6195dcd00647f634dde3
HEAD state: detached
Status: clean
Remote: https://github.com/azerothcore/azerothcore-wotlk.git
Strict fsck: passed
```

### New Markdown message 67, block 14 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. 

```text
f94052992af25cde0aac2339cbc9c9b5cd3b61606ff983ea938be22b315bc22d
```

### New Markdown message 67, block 15 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. Private local path or identifier withheld in this derivative; exact source is retained in the uploaded export.

```text
[historical-mount-path]
blaine-azerothcore-fe8b078de121c48bf450817aac6eed210f444fc6.bundle
```

### New Markdown message 67, block 16 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. 

```text
9e2602cb5ffb2d7d5866079b1cf5f62642d7e87b40b294ccb8b8e806e40bce1e
```

### New Markdown message 67, block 17 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. 

```text
7be592d225ea59f65c78928b6ed35a9e584e96cccdc9a94421f4347562f97ec7
```

### New Markdown message 67, block 18 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. Private local path or identifier withheld in this derivative; exact source is retained in the uploaded export.

```text
[historical-mount-path]
azerothcore-wotlk-34a8bd6655c02448d3da6195dcd00647f634dde3.bundle
```

### New Markdown message 67, block 19 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. 

```text
9d1ce1dd8533534ec92d45add3c2d846033c3f0dfaeabfded3c9908c836df88b
```

### New Markdown message 67, block 20 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. Private local path or identifier withheld in this derivative; exact source is retained in the uploaded export.

```text
[historical-mount-path]
```

### New Markdown message 67, block 21 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. Private local path or identifier withheld in this derivative; exact source is retained in the uploaded export.

```text
[historical-mount-path]
```

### New Markdown message 67, block 22 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. Private local path or identifier withheld in this derivative; exact source is retained in the uploaded export.

```text
[historical-mount-path]
```

### New Markdown message 67, block 23 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. Private local path or identifier withheld in this derivative; exact source is retained in the uploaded export.

```text
[historical-mount-path]
```

### New Markdown message 67, block 24 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. Private local path or identifier withheld in this derivative; exact source is retained in the uploaded export.

```text
[historical-mount-path]
```

### New Markdown message 67, block 25 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. 

```text
World of Warcraft 3.3.5a
Build: 12340
Locale: enUS
Imported client candidate
```

### New Markdown message 67, block 26 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. Private local path or identifier withheld in this derivative; exact source is retained in the uploaded export.

```text
[historical-mount-path]
```

### New Markdown message 67, block 27 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. Private local path or identifier withheld in this derivative; exact source is retained in the uploaded export.

```text
[historical-mount-path]
```

### New Markdown message 67, block 28 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. 

```text
character.required_capabilities ⊆ realm.supported_capabilities
```

### New Markdown message 67, block 29 (text)

Raw node: `4c06572c-17f3-498c-ad39-fd274826b9d5`. 

```text
deployments/local/
deployments/azure-private/
deployments/community-services/
```


## Narrative artifact pointers

- New messages 6, 8, 49, 55 and surrounding user-pasted Codex output: migration and verification history. See source message nodes and exact text.
- New message 67 (raw node `4c06572c-17f3-498c-ad39-fd274826b9d5`): final July 16 project handoff; architecture, operating constraints, open decisions and next checkpoint. Private operational details are not duplicated.
- Old-only exported entries: 19 progress/tool-call entries; no old-exclusive fenced blocks. Retain old source rather than publishing internal tool requests or private contextual material.
