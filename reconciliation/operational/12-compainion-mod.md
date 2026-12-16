# blAIne-compAInion-mod — historical reconciliation

- New Markdown `extracted_chats/Azerothcore/blAIne-compAInion-mod_6a5f60f7-2bf0-83e8-8a58-a74161c2daed.md` blob `a5c9f6005d021c7b01a2a2c503791e3ebf18e370`; raw blob `f5639c873f7d31d3627bf2c2c05ecef6b11bf57a`.
- Original Markdown `exported_chats/blAIne-compAInion-mod_6a5f60f7-2bf0-83e8-8a58-a74161c2daed.md` blob `e4a13d977411181172d4e0faf08fff34bebe8afb`; raw blob `20120b4b6c663a1b48666da4d0e2b5a61bbbce2f` in original repo.
- 106/106 new and 129/129 old Markdown entries matched raw node text; raw active/total nodes 301/314 new, 277/290 old; 290 shared IDs. Older tool/progress details retained in source.
- 61 new / 61 old fenced blocks; 60 distinct new / 60 distinct old. 0 older-exclusive distinct fenced blocks; 2 blocks withheld conservatively from public derivative. 0 additional raw file-generation payload leads. Screenshot binaries not recovered; no visual revalidation.

## Findings

User recovered local skeleton and stipulated server module first, addon second, GlueXML later. Companion concept: persistent owner identity, role vs class/profile, movement, combat, command interface, future local LLM planning for objective-based guidance; deterministic low-level server actions remain authoritative. Heirloom concept explicitly deferred. Codex milestone 0.1 compile/link reports, inspection audit, sixth derived realm from Vanilla, cache/build resource failures then constrained -j2 build and startup. User confirmed first in-game summon/follow and .cs/.cd alias success. Internal storage pilot: user requires all six realms on Steam Deck, pilot CompAInion first, zero external dependencies, persistent system directories and rollback. Pilot stage not fully activated due mount path mismatch; disconnected-drive proof and remaining realm transfer outstanding at conversation end. Display resolution persistence deferred.

## Original repository comparison

Original mod-compainion README now records milestone 0.3A (stable identity/roster slot zero, basic melee DPS, passive/defensive/aggressive, attack/follow, persistent stances, silent level initialization); actual C++/SQL/conf present. Historical v0.1 prompts are earlier stages, do not replace current 0.3A implementation. Companion Control v0.2 addon has verified command action macros and no authoritative server state; its command capability conflicts with generic read-only ExosAddons charter. LLM reasoning, class/roster, custom items and GlueXML remain conceptual. No runtime revalidation in this turn.

## Original implementation anchors

- `blainesmith33/mod-compainion/src/CompAInion.cpp` blob `09e8b40a80c58f1ad804d9579ef95e978b801a49`; README `28e52825a362488cf662834320646ef46baeb97e`.
- Character identity SQL `data/sql/db-characters/base/mod_compainion_003a_companion_identity.sql`, world base SQL and command alias update present; historical milestones must not override these later source files.
- `blainesmith33/blaine-compainion-control/BlaineCompAInionControl/BlaineCompAInionControl.lua` blob `9301273d8f7cdbe16b5a029f4bed907869a0ed31`, README `1054073af35c95fc60bcb946f2c801d8f8f4c1a0`.
- Codex implementation reports are visible source messages 50, 59, 67 onward. Large Codex prompts preserved in fenced artifacts, except blocks with private material. User-confirmed alias success in message 84.

## Recovered fenced artifacts, ordered

### new message 2, block 1

Raw node: `ca8419ed-a4ad-4ef0-859a-b43d7cac92f0`. Local paths withheld where present.

```text
.compainion summon
.compainion dismiss
.compainion follow
.compainion stay
.compainion status
```

### new message 2, block 2

Raw node: `ca8419ed-a4ad-4ef0-859a-b43d7cac92f0`. Local paths withheld where present.

```text
Player
  │
  ├── .compainion commands
  │
  └── Later: CompAInion Lua interface
            │
            ▼
      mod-compainion
            │
            ├── Companion ownership
            ├── Spawn/despawn lifecycle
            ├── Follow state machine
            ├── Combat assistance
            ├── Teleport/recovery logic
            └── Character persistence
                      │
                      ▼
             AzerothCore worldserver
```

### new message 2, block 3

Raw node: `ca8419ed-a4ad-4ef0-859a-b43d7cac92f0`. Local paths withheld where present.

```text
DISMISSED
SUMMONING
FOLLOWING
STAYING
ASSISTING
RETURNING
DEAD
```

### new message 4, block 1

Raw node: `eafe8b1f-16cb-4f89-a499-2d6ab2b25a9e`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"

echo "================================================================"
echo "BEGIN COMPAINION SKELETON SEARCH"
echo "================================================================"

find "$ROOT" -maxdepth 8 -type d \
  \( -iname "skeleton-module" \
     -o -iname "mod-skeleton" \
     -o -iname "*module*skeleton*" \
     -o -iname "*skeleton*module*" \) \
  -print |
while IFS= read -r skeleton; do
    echo
    echo "CANDIDATE: $skeleton"
    find "$skeleton" -maxdepth 2 -mindepth 1 -printf '  %y  %P\n' | sort
done

echo
echo "================================================================"
echo "END COMPAINION SKELETON SEARCH"
echo "================================================================"
```

### new message 6, block 1

Raw node: `67fbedf0-802e-4216-9077-f6ffe9968a4c`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"

echo "================================================================"
echo "BEGIN MODULE TEMPLATE SEARCH"
echo "================================================================"

for base in \
  "$ROOT/repositories" \
  "$ROOT/private" \
  "$ROOT/linux" \
  "$ROOT"
do
    [ -d "$base" ] || continue

    find "$base" \
      \( -path "$ROOT/linux/databases" -o -path "$ROOT/linux/runtime" \) -prune -o \
      -type f \
      \( -name "CMakeLists.txt" -o -name "loader.h" -o -name "*.cpp" \) \
      -print 2>/dev/null
done |
grep -Ei '/(modules?|skeleton|template)/' |
sed -E 's#/[^/]+$##' |
sort -u |
while IFS= read -r candidate; do
    echo
    echo "CANDIDATE: $candidate"
    find "$candidate" -maxdepth 2 -mindepth 1 -printf '  %y  %P\n' 2>/dev/null | sort | head -80
done

echo
echo "================================================================"
echo "END MODULE TEMPLATE SEARCH"
echo "================================================================"
```

### new message 8, block 1

Raw node: `a1385a6a-4c1e-4369-9539-45c6c52c9821`. Local paths withheld where present.

```bash
SOURCE="[local-home-path]"
ROOT="[local-project-path]"

echo "================================================================"
echo "BEGIN COMPAINION SOURCE VERIFICATION"
echo "================================================================"

echo
echo "== Skeleton structure =="
find "$SOURCE" -maxdepth 3 -mindepth 1 -printf '%y  %P\n' | sort

echo
echo "== Skeleton identifiers =="
grep -RInE \
  'skeleton|Skeleton|SKELETON|module_name|MODULE_NAME' \
  "$SOURCE" \
  --exclude-dir=.git \
  2>/dev/null || true

echo
echo "== Vanilla repository candidates =="
find "$ROOT/repositories" -maxdepth 5 -type d -name modules -print 2>/dev/null |
while IFS= read -r modules; do
    repo="${modules%/modules}"

    if [ -d "$repo/.git" ] || [ -f "$repo/CMakeLists.txt" ]; then
        echo
        echo "REPOSITORY: $repo"
        git -C "$repo" remote -v 2>/dev/null | head -2 || true
        git -C "$repo" rev-parse HEAD 2>/dev/null || true
        printf 'MODULES:    %s\n' "$modules"
    fi
done

echo
echo "================================================================"
echo "END COMPAINION SOURCE VERIFICATION"
echo "================================================================"
```

### new message 11, block 1

Raw node: `89f06385-a2cc-4836-8e69-e24a9a8322da`. Local paths withheld where present.

```bash
cd [local-project-path] && codex
```

### new message 13, block 1

Raw node: `6dea5531-d608-44dc-b0f8-31f47b2d2c3b`. Local paths withheld where present.

```text
We are creating an original AzerothCore module named mod-compainion for the Vanilla WotLK realm.

Current working repository:
  [local-project-path]

Expected pinned commit:
  34a8bd6655c02448d3da6195dcd00647f634dde3

Read-only skeleton source:
  [local-home-path]

Intended future module location:
  modules/mod-compainion

Project objective:
Build one original, owner-bound WoW follower for AzerothCore WotLK 3.3.5a. The first implementation milestone is deliberately narrow: one character can summon a harmless humanoid creature, the creature recognizes that character as its owner, follows the owner, can be dismissed, and is cleaned up safely on logout. Combat, equipment, persistence, dialogue AI, and the Lua addon are later milestones.

THIS PASS IS INSPECTION ONLY.

Do not create, copy, rename, edit, delete, format, build, install, or commit anything yet. Do not modify databases, Docker resources, runtime directories, configuration files, or the external skeleton.

Perform these checks:

1. Verify and report:
   - current working directory
   - current Git branch
   - current HEAD
   - concise Git status
   - whether any AGENTS.md files govern this repository
   - whether modules/mod-compainion already exists

2. Inspect the complete external skeleton, including:
   - include.sh
   - src/MP_loader.cpp
   - src/MyPlayer.cpp
   - conf/
   - data/sql/
   - naming and loader conventions
   - every skeleton-specific identifier that would need replacement

3. Inspect this exact AzerothCore commit for the module conventions actually used by the current source tree. Do not assume APIs from another AzerothCore version.

4. Inspect existing modules in this Vanilla repository and identify one or two good local examples of:
   - module loader registration
   - PlayerScript usage
   - CommandScript usage
   - configuration loading
   - SQL organization, if needed

5. Inspect the current core APIs relevant to the first milestone:
   - summoning a Creature or TempSummon for a Player
   - assigning or recording owner identity
   - CreatureAI ownership and lifecycle
   - following a Player through MotionMaster or the appropriate current API
   - safe unsummoning
   - player logout cleanup
   - preventing duplicate followers
   - handling follower death or invalid pointers safely

6. Determine whether the first prototype should use:
   - a database-backed creature_template entry,
   - an existing harmless creature_template entry temporarily,
   - or another core-supported approach.

Prefer the design that is deterministic, minimal, and appropriate for an original module. Explain the tradeoff, but do not implement it.

7. Return a proposed implementation plan containing:
   - exact files that would be copied, renamed, created, or removed
   - proposed C++ classes and responsibilities
   - proposed command names
   - proposed configuration keys
   - whether SQL is required for milestone 0.1
   - expected build/test procedure
   - API or compatibility risks found at this pinned commit

Constraints:
- The module name is exactly mod-compainion.
- The user-facing product name is CompAInion.
- Do not import or depend on Playerbots, NPCBots, or another third-party companion implementation.
- Existing projects may be inspected only as technical references.
- Keep milestone 0.1 small enough to compile and test before adding combat.
- Preserve all unrelated repository content.
- Do not make changes during this pass.

End with a clear heading:
READY FOR IMPLEMENTATION REVIEW

Under that heading, summarize the recommended first implementation in no more than ten bullets.
```

### new message 15, block 1

Raw node: `b1d15c0d-e7cf-417e-8906-e0286c8e1f38`. Local paths withheld where present.

```cpp
enum class CompAInionRole
{
    Tank,
    Healer,
    Damage
};
```

### new message 15, block 2

Raw node: `b1d15c0d-e7cf-417e-8906-e0286c8e1f38`. Local paths withheld where present.

```text
WarriorTank
WarriorDamage
PaladinTank
PaladinHealer
PaladinDamage
PriestHealer
PriestDamage
MageDamage
RogueDamage
```

### new message 18, block 1

Raw node: `727acd40-124a-4c7e-b2da-15edf0facae4`. Local paths withheld where present.

```text
┌───────────────────────────────────────────────────────────┐
│                     CREATE COMPAINION                      │
├──────────────┬───────────────────────┬────────────────────┤
│ Race         │                       │ Role               │
│ Human        │      3D COMPANION     │ Tank               │
│ Dwarf        │         MODEL         │ Healer             │
│ Night Elf    │                       │ Damage             │
│ Orc          │                       │                    │
├──────────────┤                       ├────────────────────┤
│ Class        │                       │ Appearance         │
│ Warrior      │                       │ Gender             │
│ Paladin      │                       │ Skin               │
│ Priest       │                       │ Face               │
│ Mage         │                       │ Hair               │
├──────────────┴───────────────────────┴────────────────────┤
│ Name: [________________]        [Create CompAInion]       │
└───────────────────────────────────────────────────────────┘
```

### new message 18, block 2

Raw node: `727acd40-124a-4c7e-b2da-15edf0facae4`. Local paths withheld where present.

```text
CompAInions
────────────────────────────────────────
1. Alora
   Human Paladin — Healer
   Level 24
   [Summon] [Customize] [Behavior]

2. Empty Slot
   [Create New CompAInion]
```

### new message 18, block 3

Raw node: `727acd40-124a-4c7e-b2da-15edf0facae4`. Local paths withheld where present.

```text
owner character
companion name
race
gender
class
combat role
appearance values
level
active/inactive state
```

### new message 26, block 1

Raw node: `b4ca220a-3ff7-4a26-a084-a1f04b55cf6c`. Local paths withheld where present.

```json
{
  "intent": "PROTECT_OWNER",
  "stance": "DEFENSIVE",
  "target_priority": "ENEMY_ATTACKING_OWNER",
  "dialogue": "Stay behind me. I'll hold their attention."
}
```

### new message 26, block 2

Raw node: `b4ca220a-3ff7-4a26-a084-a1f04b55cf6c`. Local paths withheld where present.

```text
WotLK Client
    │
    ├── CompAInion addon — later
    │
    ▼
mod-compainion
    │
    ├── Deterministic movement/combat AI
    ├── State and ownership
    ├── Safety validation
    └── Structured event interface
                │
                ▼
CompAInion Brain Service
    │
    ├── Context construction
    ├── Memory retrieval
    ├── JSON validation
    └── llama.cpp API
                │
                ▼
        Quantized local model
```

### new message 28, block 1

Raw node: `908a2e03-60b6-4f5b-b0d9-f6698c13ce43`. Local paths withheld where present.

```json
{
  "zone": "The Barrens",
  "playerLevel": 14,
  "activeQuest": {
    "id": 845,
    "title": "The Zhevra",
    "objectives": [
      {
        "description": "Collect Zhevra Hooves",
        "current": 2,
        "required": 4
      }
    ]
  }
}
```

### new message 30, block 1

Raw node: `7e067345-367f-43e5-ac78-ba866ee459d9`. Local paths withheld where present.

```json
{
  "goal": "obtain_rare_mount",
  "target": "Time-Lost Proto-Drake",
  "constraints": {
    "realm": "Vanilla WotLK",
    "player_level": 80,
    "current_location": "Dalaran"
  }
}
```

### new message 30, block 2

Raw node: `7e067345-367f-43e5-ac78-ba866ee459d9`. Local paths withheld where present.

```text
Goal: Reach level 20

Stage 1 — Levels 12–15
Area: Northern Barrens
Targets: Selected level-appropriate beasts
Reason: Dense spawns, short travel distance, nearby vendor
Exit condition: Player reaches level 15

Stage 2 — Levels 15–18
Area: Stonetalon foothills
Reason: Better experience per kill with manageable danger
Exit condition: Player reaches level 18

Stage 3 — Levels 18–20
Area: Southern Barrens
Reason: Higher mob density and reduced travel between pulls
Exit condition: Player reaches level 20
```

### new message 30, block 3

Raw node: `7e067345-367f-43e5-ac78-ba866ee459d9`. Local paths withheld where present.

```text
Player states a goal
        ↓
CompAInion interprets the goal
        ↓
Retrieves authoritative game knowledge
        ↓
Builds a staged plan
        ↓
Observes live progress
        ↓
Adapts the plan
        ↓
Remembers unfinished work across sessions
```

### new message 32, block 1

Raw node: `6e01ea39-d45f-4182-8160-476c5f8041a4`. Local paths withheld where present.

```text
Effective XP/hour =
    experience earned
    ÷
    total active time
```

### new message 32, block 2

Raw node: `6e01ea39-d45f-4182-8160-476c5f8041a4`. Local paths withheld where present.

```text
combat
+ recovery
+ corpse runs
+ travel between targets
+ waiting for respawns
+ vendoring
+ failed pulls
```

### new message 32, block 3

Raw node: `6e01ea39-d45f-4182-8160-476c5f8041a4`. Local paths withheld where present.

```text
Pull control: developing
Average reaction speed: moderate
Preferred risk: low
Downtime tolerance: low
Multi-enemy performance: poor
Single-target performance: strong
Navigation confidence: developing
```

### new message 32, block 4

Raw node: `6e01ea39-d45f-4182-8160-476c5f8041a4`. Local paths withheld where present.

```text
Current stage: Levels 13–15
Area: Low-risk, high-density camp
Reason: Fast kills and minimal recovery

Move condition:
- Reach level 15, or
- XP/hour falls below target, or
- Spawn competition becomes excessive

Next stage: Levels 15–18
Area chosen using current performance profile

Final stage: Levels 18–20
Recalculate after gear, skills, and companion performance change
```

### new message 37, block 1

Raw node: `ec124e35-b989-4dae-a742-4d711390a3f9`. Local paths withheld where present.

```text
Naming correction:

The user-facing product name is exactly:

blAIne-compAInion

Use that exact capitalization in README text, configuration descriptions, command responses, creature naming, and other player-visible text.

Keep the technical AzerothCore module directory and loader names unchanged:

modules/mod-compainion
Addmod_compainionScripts()

Do not rename the technical module slug unless explicitly instructed later.
```

### new message 43, block 1

Raw node: `62640338-befe-469c-85f3-91ab5594068e`. Local paths withheld where present.

```text
Blade of the CompAInion — Guardian
Blade of the CompAInion — Restoration
Blade of the CompAInion — Assault
```

### new message 45, block 1

Raw node: `2cd6f1b4-dfae-4a22-a9b6-0b0827cc766a`. Local paths withheld where present.

```text
Custom heirloom item
        ↓
Applied custom enchantment
        ↓
SpellItemEnchantment.ItemVisual
        ↓
ItemVisuals attachment layout
        ↓
ItemVisualEffects visual asset
        ↓
Effect model and textures
```

### new message 47, block 1

Raw node: `a93685c2-6098-4c21-bc56-f82302097ccc`. Local paths withheld where present.

```text
modules/mod-compainion
modules/mod-compainion-content
```

### new message 51, block 1

Raw node: `262f8420-0f30-4dd4-a705-37c5e1010a44`. Local paths withheld where present.

```text
Perform a focused read-only implementation audit of milestone 0.1.

Do not edit, create, delete, format, stage, commit, build, install, or run anything during this pass.

Repository:
  [local-project-path]

Module:
  modules/mod-compainion

Branch:
  feature/mod-compainion-v0.1

Expected HEAD:
  34a8bd6655c02448d3da6195dcd00647f634dde3

Review the actual contents of all eight module files. Validate them against the exact pinned AzerothCore source APIs and database schemas.

Audit specifically for:

1. Registry and concurrency safety
   - lock scope;
   - deadlock or recursive-lock risks;
   - stale GUID handling;
   - race conditions between death, removal, logout, teleport, dismiss, and summon;
   - whether any world-object lookup occurs while holding a mutex longer than necessary.

2. Pointer and object-lifetime safety
   - confirm no world-object pointer is retained across callbacks;
   - confirm every resolved Creature or TempSummon is validated before use;
   - confirm repeated cleanup is genuinely idempotent;
   - confirm deferred UnSummon/map removal cannot invalidate an object still being accessed.

3. Summoning and ownership
   - validate the spawn-position calculation;
   - validate summoner GUID and owner GUID usage;
   - validate inherited faction;
   - validate ordinary visibility;
   - validate duplicate detection;
   - confirm the creature cannot attack, be attacked, enter combat, or be selected in unintended ways.

4. Movement and lifecycle
   - validate MoveFollow arguments and motion slot;
   - confirm behavior if the owner dies;
   - confirm behavior if the owner disconnects unexpectedly;
   - confirm behavior during same-map teleport;
   - confirm map-changing teleport cleanup;
   - confirm missing-owner cleanup;
   - identify any scenario that could leave an orphaned creature.

5. Script hooks
   - validate all PlayerScript, CreatureAI, AllCreatureScript, WorldScript, and CommandScript hook names and signatures;
   - confirm registration occurs exactly once;
   - confirm configuration reload behavior;
   - confirm no hook could affect unrelated creatures or players.

6. Commands
   - validate ordinary-player permissions;
   - validate Console::No behavior;
   - validate root command help;
   - validate disabled-module responses;
   - validate command-table names exactly match registered C++ commands.

7. SQL
   - validate every column and value against the exact pinned creature_template, creature_template_model, and command schemas;
   - confirm display ID 6074 is valid for this template;
   - confirm ScriptName exactly matches the registered AI;
   - confirm flags, faction, type, level, health, damage, and movement values are internally consistent;
   - confirm the SQL is safe when run once;
   - explain what happens if it is accidentally run twice;
   - confirm it cannot overwrite unrelated records;
   - identify any updater compatibility issue caused by the SQL location or filename.

8. Configuration and packaging
   - validate the .conf.dist format and key loading;
   - validate include.sh and loader naming;
   - validate CMake/module discovery;
   - validate README claims against the actual implementation;
   - explain the consequence of the parent repository ignoring modules/*.

9. Runtime test plan
   Produce an exact ordered checklist for realm integration and runtime testing, including:
   - live database collision query;
   - backup point;
   - SQL updater behavior;
   - configuration installation;
   - image/build integration;
   - startup log checks;
   - two-character testing;
   - summon, duplicate, dismiss, logout, death, teleport, reconnect, and restart tests;
   - rollback criteria.

Report findings by severity:

- BLOCKER
- HIGH
- MEDIUM
- LOW
- INFORMATIONAL

For every finding, cite the exact module file and line number and explain the concrete failure mode.

Do not propose speculative future features. Limit the review to milestone 0.1 and preparation for safe Vanilla realm integration.

End with exactly one of:

APPROVED FOR REALM INTEGRATION

or

CHANGES REQUIRED BEFORE REALM INTEGRATION
```

### new message 56, block 1

Raw node: `76435f4a-e799-4a2d-a56f-26e6ce28ca06`. Local paths withheld where present.

```text
External authoritative workspace
        ↓ test and approve
Stable release manifest
        ↓ promote
Internal runtime deployment
```

### new message 60, block 1

Raw node: `d3bc2cbf-cf6d-43e6-9bdd-c923f9da0d9d`. Local paths withheld where present.

```text
repositories/derived/azerothcore-wotlk-compainion/modules/mod-compainion
```

### new message 60, block 2

Raw node: `d3bc2cbf-cf6d-43e6-9bdd-c923f9da0d9d`. Local paths withheld where present.

```text
External development workspace
├── Vanilla parent core
├── Independent mod-compainion repository
└── Dedicated CompAInion derived realm
```

### new message 64, block 1

Raw node: `62251406-dcc8-4321-85a7-21937c2c64df`. Local paths withheld where present.

```text
.compainion
.compainion summon
.compainion dismiss
```

### new message 69, block 1

Raw node: `7327d908-1d86-4e11-aa48-29844c7a0b4a`. Local paths withheld where present.

```text
Resume the blAIne-compAInion integration using a temporary build-only Dockerfile with an explicit two-job compiler limit.

The previous attempt was interrupted because the standard AzerothCore Dockerfile executes its build with:

  -j $(($(nproc) + 1))

The Docker-driver builder ignored the requested CPU affinity for nproc purposes. No final image, container, database, backup, auth row, runtime service, or source change resulted.

Authoritative source:
  [local-project-path]

Expected core HEAD:
  34a8bd6655c02448d3da6195dcd00647f634dde3

Expected module:
  modules/mod-compainion
  branch main
  commit fca1d10c6b26790834b00a1fe19ae4a21ad2386b

Compose directory:
  [local-project-path]

Build log directory:
  [local-project-path]

Realm:
  blAIne-compAInion
  Realm ID 6
  Port 8090
  Client build 12340

TEMPORARY BUILDFILE

1. Reverify:
   - exact clean core and module commits;
   - empty CompAInion database directories;
   - no CompAInion images or containers;
   - port 8090 unbound;
   - unrelated realm services stopped.

2. Create a temporary directory outside every Git repository:

   /tmp/blaine-compainion-build-j2

3. Copy the authoritative AzerothCore Dockerfile to:

   /tmp/blaine-compainion-build-j2/Dockerfile.j2

4. Modify only the compiler parallelism expression in the temporary copy.

Replace every build invocation equivalent to:

   -j $(($(nproc) + 1))

with:

   -j 2

Do not modify any source-repository Dockerfile, CMake file, shell script, Compose file, module file, configuration, or runtime file.

5. Before building:
   - save SHA-256 hashes of the original and temporary Dockerfiles;
   - produce a unified diff;
   - verify that the only semantic change is the parallel-job value;
   - stop if any other line differs unexpectedly.

BUILD

Use the temporary Dockerfile with the original source repository as the build context.

Do not use:

  --cache-to
  --cache-from
  --resource cpuset-cpus

Build these targets separately:

1. db-import
2. worldserver

Use:

  [local-home-path] buildx build
  --builder rootless
  --progress plain
  --load

Tags:

  blaine-ac-compainion-db-import:34a8bd6655c0-compfca1d10c6b26
  blaine-ac-compainion-worldserver:34a8bd6655c0-compfca1d10c6b26

Write complete new timestamped logs under:

  [local-project-path]

Do not overwrite either prior failed log.

During the builds confirm:

- the log explicitly shows a two-job build invocation;
- mod-compainion is discovered;
- mod_compainion.conf is included;
- Addmod_compainionScripts() is present in the generated module loader;
- the module compiles and links without warnings;
- db-import completes successfully;
- worldserver completes successfully.

Stop without editing source if any compiler, linker, CMake, or packaging failure occurs.

After successful image creation, record:

- image tag;
- image ID;
- creation timestamp;
- size;
- Dockerfile hashes;
- temporary-Dockerfile diff;
- build log paths.

CONTINUE INTEGRATION

Only after both images build successfully, continue the previously approved integration:

1. Start only:
   - Vanilla shared-auth database;
   - CompAInion database.

2. Wait for health checks.

3. Perform shared-auth realmlist preflight for:
   - ID 6;
   - name blAIne-compAInion;
   - port 8090;
   - conflicting address/port rows;
   - exact schema and existing local conventions.

4. Run the CompAInion db-import service once with update mask 6.

5. Verify the new databases:
   - clean acore_world;
   - clean acore_characters;
   - no local auth schema.

6. Verify module SQL:
   - creature_template entry 900000;
   - name blAIne-compAInion;
   - ScriptName npc_compainion_follower;
   - display ID 6074;
   - commands compainion, compainion summon, and compainion dismiss;
   - module updater record for mod_compainion_001.sql.

7. Verify no copied characters exist.

8. Create and validate compressed backups plus SHA-256 files for:
   - shared acore_auth before registration;
   - new CompAInion acore_world baseline;
   - new CompAInion acore_characters baseline.

9. Transactionally register realm ID 6:
   - name blAIne-compAInion;
   - port 8090;
   - build 12340;
   - established local address conventions;
   - no REPLACE or unrelated overwrite.

10. Start only:
    - Vanilla shared authserver;
    - CompAInion worldserver.

11. Leave running:
    - Vanilla shared-auth database;
    - Vanilla shared authserver;
    - CompAInion database;
    - CompAInion worldserver.

12. Leave CompAInion db-import exited successfully.

13. Keep the original Vanilla worldserver and all other derived realms stopped.

AUDIT

Confirm:

- port 8090 is listening;
- shared authentication is ready;
- CompAInion worldserver reaches normal ready state;
- realm ID 6 is accepted;
- mod-compainion loads;
- CompAInion.Enable = 1;
- no missing AI binding, model, SQL, command, configuration, or database error;
- no crash or restart loop.

Do not modify clients, Realm Control, the dashboard, systemd, Steam, addons, GlueXML, active symlinks, source, or Git history.

Remove the temporary Dockerfile directory only after recording its hashes and exact diff. Its removal must not affect the created images or build logs.

FINAL REPORT

Return:

- critical preconditions;
- original and temporary Dockerfile hashes;
- exact temporary diff;
- build commands and log paths;
- explicit proof that compilation used two jobs;
- image metadata;
- database and db-import results;
- module SQL verification;
- backup paths and checksums;
- realmlist before and after;
- final containers and listeners;
- startup-log findings;
- rollback procedure;
- player test instructions.

Confirm explicitly that no source repository file was changed.

End with exactly one of:

READY FOR IN-GAME COMPAINION TEST

or

COMPAINION INTEGRATION FAILED
```

### new message 70, block 1

Raw node: `aa18e076-34d1-4436-9653-2de59263a246`. Local paths withheld where present.

```text
/tmp/blaine-compainion-build-j2/Dockerfile.j2
```

### new message 70, block 2

Raw node: `aa18e076-34d1-4436-9653-2de59263a246`. Local paths withheld where present.

```text
-j 2
```

### new message 72, block 1

Raw node: `0daded83-8ec2-4676-aefc-f7384e061a9e`. Local paths withheld where present.

```text
.compainion
```

### new message 72, block 2

Raw node: `0daded83-8ec2-4676-aefc-f7384e061a9e`. Local paths withheld where present.

```text
.compainion summon
```

### new message 72, block 3

Raw node: `0daded83-8ec2-4676-aefc-f7384e061a9e`. Local paths withheld where present.

```text
.compainion summon
```

### new message 72, block 4

Raw node: `0daded83-8ec2-4676-aefc-f7384e061a9e`. Local paths withheld where present.

```text
.compainion dismiss
```

### new message 76, block 1

Raw node: `6aa66f9f-977d-4143-907f-63b9513d8816`. Local paths withheld where present.

```text
.cs                     summon
.cd                     dismiss
.compainion              help/status
.compainion summon       long-form alias
.compainion dismiss      long-form alias
```

### new message 76, block 2

Raw node: `6aa66f9f-977d-4143-907f-63b9513d8816`. Local paths withheld where present.

```text
Add concise command aliases to blAIne-compAInion milestone 0.1.

Authoritative module repository:
  [local-project-path]

Expected branch:
  main

Expected current commit:
  fca1d10c6b26790834b00a1fe19ae4a21ad2386b

Dedicated realm source:
  [local-project-path]

Dedicated realm module clone:
  [local-project-path]

OBJECTIVE

Add these top-level player commands:

  .cs
    Calls the existing companion summon handler.

  .cd
    Calls the existing companion dismiss handler.

Preserve all existing commands unchanged:

  .compainion
  .compainion summon
  .compainion dismiss

Do not duplicate summon or dismiss logic. Both short and long commands must call the same underlying handlers.

PREFLIGHT

1. Verify the authoritative module repository is clean on main at the expected commit.
2. Verify the dedicated realm module clone is clean at the same commit.
3. Perform a read-only check of the running CompAInion world database command table for exact command names:
   - cs
   - cd
4. Search the pinned AzerothCore command tree and installed modules for existing top-level `cs` or `cd` command registrations.
5. Stop without editing anything if either alias collides with an unrelated command.

IMPLEMENTATION

Modify only the authoritative module repository.

1. Add top-level ChatCommand registrations:
   - cs → existing summon handler
   - cd → existing dismiss handler

2. Both aliases must:
   - use security level 0;
   - be usable by ordinary players;
   - enforce the same enabled-state, ownership, duplicate-summon, and dismissal behavior as the long commands;
   - produce the same player-facing results as the long commands.

3. Add a new world database update:

   data/sql/db-world/updates/mod_compainion_002_command_aliases.sql

4. The SQL update must add command metadata for exactly:
   - cs
   - cd

5. Do not alter or replace `mod_compainion_001.sql`.
6. Do not delete or overwrite unrelated command rows.
7. Update README.md to document the short and long command forms.
8. Do not change companion behavior, creature data, configuration keys, ownership rules, AI, movement, or cleanup logic.

VALIDATION

Run:

- module codestyle;
- shell syntax checks;
- git diff --check;
- SQL review for unintended destructive operations;
- command collision review;
- a full worldserver compile/link test with no more than two build jobs.

Confirm:

- `.cs` and `.compainion summon` resolve to the same handler;
- `.cd` and `.compainion dismiss` resolve to the same handler;
- the module loader still includes Addmod_compainionScripts();
- no compiler warnings or linker errors are introduced.

COMMIT

Before committing, report:

- changed files;
- diff summary;
- collision results;
- validation results.

Then create one local commit on main with exact subject:

  feat: add short companion command aliases

Do not push or tag.

Do not modify the dedicated realm clone, databases, Docker images, Compose files, runtime configuration, running services, client, Realm Control, dashboard, Steam, addons, or systemd during this source checkpoint.

Final report must include:

- new commit hash;
- complete changed-file list;
- exact alias mapping;
- SQL filename and rows;
- validation results;
- confirmation that the authoritative repository is clean;
- confirmation that runtime state was untouched.

End with:

READY FOR COMPAINION ALIAS DEPLOYMENT
```

### new message 78, block 1

Raw node: `b8c836d6-6cc4-4f3a-b85c-ba0a8d4b9053`. Local paths withheld where present.

```text
Perform two coordinated workstreams for blAIne-compAInion:

A. Add, deploy, and validate concise player command aliases.
B. Prepare the Steam Deck internal storage architecture for a later stable deployment.

Do not delete games and do not promote the working realm to internal storage during this pass.

AUTHORITATIVE PROJECT

External authoritative root:
  [local-project-path]

Authoritative module repository:
  [local-project-path]

Expected module branch:
  main

Expected module commit:
  fca1d10c6b26790834b00a1fe19ae4a21ad2386b

Dedicated realm source:
  [local-project-path]

Dedicated realm module clone:
  [local-project-path]

CompAInion Compose directory:
  [local-project-path]

Current realm:
  Name: blAIne-compAInion
  Realm ID: 6
  Port: 8090

Current verified module behavior:
  - character creation and login work;
  - `.compainion summon` works;
  - duplicate summon is rejected;
  - `.compainion dismiss` works.

CURRENT REQUIRED SERVICES

Expected running:
  - blaine-ac-vanilla-wotlk-database
  - blaine-ac-vanilla-wotlk-authserver
  - blaine-ac-compainion-database
  - blaine-ac-compainion-worldserver

Expected exited successfully:
  - blaine-ac-compainion-db-import

All unrelated realm worldservers should remain stopped.

GENERAL SAFETY

- Use `[local-home-path]` for every Docker operation.
- Never expose passwords or `.env` contents.
- Do not push or tag.
- Do not modify the WoW client, addons, GlueXML, Steam shortcuts, active client symlink, Realm Control, dashboard, or systemd during this pass.
- Do not delete or uninstall any Steam game.
- Do not move existing Steam libraries.
- Do not prune Docker images, containers, volumes, or build caches.
- Do not copy the complete stable runtime to internal storage yet.
- Keep the external Samsung workspace authoritative.
- Stop on unexpected command collisions, database conflicts, build failures, or path ambiguity.

================================================================
WORKSTREAM A — COMMAND ALIASES
================================================================

OBJECTIVE

Add:

  .cs
    Summons the owner’s companion.

  .cd
    Dismisses the owner’s companion.

Preserve unchanged:

  .compainion
  .compainion summon
  .compainion dismiss

The short and long forms must call the same underlying handlers. Do not duplicate summon or dismiss logic.

A1. PREFLIGHT

Verify:

1. The authoritative module is clean on main at the expected commit.
2. The dedicated realm module clone is clean at the same commit.
3. Exact command names `cs` and `cd` do not exist in:
   - the running CompAInion world database command table;
   - AzerothCore’s built-in command definitions;
   - installed modules;
   - the current module implementation.
4. Stop without editing if either exact top-level command collides.

A2. IMPLEMENTATION

Modify only the authoritative module repository initially.

1. Add top-level command registrations:
   - `cs` mapped to the existing summon handler;
   - `cd` mapped to the existing dismiss handler.

2. Both aliases must:
   - use security level 0;
   - work for ordinary players;
   - retain all current enable-state, owner, duplicate, cleanup, and error behavior;
   - return the same player-facing result as the corresponding long command.

3. Create:

   data/sql/db-world/updates/mod_compainion_002_command_aliases.sql

4. Add command metadata for exactly:
   - cs
   - cd

5. Do not alter:
   - mod_compainion_001.sql;
   - creature entry 900000;
   - model data;
   - configuration keys;
   - companion AI, movement, visibility, ownership, or cleanup behavior.

6. Update README.md with:

   .cs
   .cd
   .compainion
   .compainion summon
   .compainion dismiss

A3. SOURCE VALIDATION AND COMMIT

Run:

- module codestyle;
- shell syntax;
- git diff --check;
- SQL destructive-operation review;
- secret and generated-artifact review;
- full worldserver compile/link validation using exactly `-j 2`.

Use the already established temporary build-only Dockerfile method outside the repositories. Do not edit the authoritative AzerothCore Dockerfile.

Before committing, report:

- changed files;
- diff summary;
- collision results;
- SQL contents at a semantic level;
- validation results.

Create one local authoritative-module commit with exact subject:

  feat: add short companion command aliases

Do not push or tag.

Record the new full commit hash.

A4. DEPLOY TO DEDICATED REALM

After the authoritative commit succeeds:

1. Update the dedicated realm’s nested `mod-compainion` clone to the exact new authoritative commit.
2. Require a clean worktree afterward.
3. Do not copy files manually around Git.
4. Record the old and new module commit hashes.

A5. BUILD DEPLOYMENT IMAGES

Build revised:

- db-import image;
- worldserver image.

Requirements:

- use a temporary build-only Dockerfile outside the repositories;
- make exactly one semantic change from the authoritative Dockerfile:
  `-j $(($(nproc) + 1))` → `-j 2`;
- preserve hashes and a unified diff under the CompAInion build-record directory;
- use no unsupported cache export;
- build with at most two compiler jobs;
- preserve timestamped build logs;
- do not overwrite the currently working image tags.

Create new immutable image tags incorporating:

- core short hash `34a8bd6655c0`;
- new module short hash.

Record image IDs, timestamps, and sizes.

Verify:

- mod-compainion is detected;
- loader calls `Addmod_compainionScripts()`;
- alias implementation compiles;
- no compiler or linker warnings arise from the module.

A6. DATABASE UPDATE AND RUNTIME SWITCH

Before updating:

1. Confirm `.cs` and `.cd` remain absent from the live command table.
2. Create a timestamped compressed pre-alias backup of:
   - CompAInion acore_world;
   - CompAInion acore_characters.
3. Create and verify SHA-256 files.

Then:

1. Stop only the CompAInion worldserver.
2. Keep shared auth and both required databases running.
3. Update the CompAInion Compose image references to the new immutable tags.
4. Preserve a timestamped backup and diff of Compose before changing it.
5. Run the revised one-shot db-import image once.
6. Require exit code 0.
7. Verify the updater records:
   `mod_compainion_002_command_aliases.sql`
8. Verify command table rows:
   - cs, security 0;
   - cd, security 0;
   - all three existing long-form command rows remain intact.
9. Start the revised CompAInion worldserver.
10. Verify normal ready state, realm ID 6, zero restart loop, empty fatal/error findings, and port 8090.

Do not start another realm worldserver.

A7. ALIAS TEST CHECKPOINT

Codex cannot perform the player-input test, so leave the realm running and provide this test sequence:

  .cs
  .cs
  .cd
  .cd
  .compainion summon
  .compainion dismiss

Expected:

- first `.cs` summons;
- second `.cs` rejects duplicate summon;
- first `.cd` dismisses;
- second `.cd` reports no active companion;
- both long commands still work.

Do not declare the alias deployment stable until the user performs this test.

================================================================
WORKSTREAM B — INTERNAL STABLE-RUNTIME PREPARATION
================================================================

PURPOSE

Prepare a deterministic internal-storage deployment architecture so the stable AzerothCore runtime and WoW client can later operate without the external Samsung drive.

The external project remains the authoritative development source.

The internal deployment must be promoted from tested releases. It must not become a second manually edited development tree.

B1. INTERNAL STORAGE INVENTORY

Determine and report:

1. The filesystem and mount containing `/home/deck`.
2. Total, used, available, and reserved internal capacity.
3. Inode availability.
4. Internal Steam library roots.
5. Per-game installed size using Steam app manifests and actual directory usage.
6. The ten largest installed games.
7. Major compatibility-prefix sizes.
8. Shader-cache sizes.
9. Downloads or incomplete Steam content consuming significant space.
10. Docker rootless storage path.
11. Docker image, container, volume, and build-cache usage using read-only reporting.
12. Whether existing AzerothCore images already reside on internal storage.
13. Current external CompAInion/Vanilla runtime component sizes.

Do not delete, prune, move, or compress anything.

When reporting removable game candidates, list only:

- game name;
- AppID;
- installed size;
- likely reclaimed space.

Do not recommend deleting compatibility data separately from an installed game unless it is clearly orphaned, and do not remove it.

B2. DEPLOYMENT DEPENDENCY AUDIT

Find every external-drive dependency required to run the current working Vanilla-auth plus CompAInion environment, including:

- Compose files;
- MySQL bind mounts;
- runtime configuration;
- module configuration;
- logs;
- DBC/maps/vmaps/mmaps data;
- Docker image availability;
- client executable and Data directory;
- Interface/AddOns relationship;
- realmlist.wtf;
- Realm Control paths;
- web dashboard paths;
- systemd service paths;
- active client-profile symlink;
- Steam non-Steam shortcut target and working directory;
- Proton prefix and launch path;
- backups needed for recovery.

Produce a relocation matrix with:

- current external path;
- purpose;
- required for stable runtime: yes/no;
- proposed internal path;
- mutable or immutable;
- promotion method;
- verification method;
- rollback method.

Explicitly identify hard-coded external absolute paths.

Do not edit those consumers during this pass.

B3. STABLE DEPLOYMENT SIZE MODEL

Calculate separate size totals for:

1. Minimum CompAInion-only stable runtime.
2. Shared Vanilla-auth plus CompAInion runtime.
3. Runtime plus one complete WoW client.
4. Runtime plus client and required backups.
5. Optional inclusion of all six realm databases and runtime data.
6. Excluded development material:
   - Git repositories;
   - build contexts;
   - intake archives;
   - BuildKit caches;
   - obsolete images;
   - source trees;
   - test logs;
   - quarantine content.

For each deployment model include:

- current byte count;
- expected near-term database/log growth;
- backup allowance;
- 20% operational headroom;
- required internal free space;
- current surplus or shortfall.

B4. INTERNAL ROOT SELECTION

Evaluate this candidate internal release root:

  [local-home-path]

Before creating anything:

- verify it does not already contain unrelated data;
- verify it is on internal storage;
- verify the selected deployment model fits with operational headroom.

Use this candidate unless a concrete filesystem or collision issue makes it unsuitable. If unsuitable, stop and propose a better exact internal path rather than improvising silently.

B5. NON-DESTRUCTIVE INTERNAL SCAFFOLD

Only if the path is safe and sufficient space exists, create an empty deployment scaffold:

  [local-home-path]
    releases/
    staging/
    current/
    shared/
    backups/
    state/
    logs/

Do not copy runtime payloads into it yet.

Requirements:

- user ownership appropriate for `deck`;
- no world-writable permissions;
- no symlink named `current` yet unless an empty-directory convention is explicitly selected and documented;
- no database initialization;
- no client copy;
- no service or launcher changes.

Create a marker file documenting:

- this is a promoted stable-runtime destination;
- external Samsung workspace remains authoritative;
- manual edits are prohibited;
- promotion must use manifests, checksums, health checks, and rollback.

B6. EXTERNAL DEPLOYMENT CONTROL FILES

Create a deployment-preparation directory under the authoritative external project:

  [local-project-path]

Create:

1. `README.md`
   - architecture and authority rules;
   - internal release model;
   - mutable versus immutable data;
   - promotion lifecycle;
   - rollback lifecycle.

2. `storage-inventory.txt`
   - timestamped internal capacity and major usage findings;
   - no secrets.

3. `deployment-manifest.tsv`
   Columns:
   - component
   - source
   - destination
   - type
   - mutable
   - required
   - size_bytes
   - checksum_strategy
   - owner
   - mode
   - notes

4. `relocation-matrix.tsv`
   - all external absolute path dependencies and proposed internal replacements.

5. `exclude-patterns.txt`
   Must exclude development-only and unsafe runtime material.

6. `promotion-plan.md`
   Exact future sequence:
   - preflight;
   - stage;
   - checksum;
   - stop services;
   - database backup;
   - data synchronization;
   - configuration rendering;
   - client deployment;
   - atomic release activation;
   - start;
   - health tests;
   - login test;
   - rollback.

7. `rollback-plan.md`
   - exact release rollback model;
   - database rollback boundaries;
   - warning against replacing live databases with stale dumps casually.

8. `verify-release.sh`
   A non-destructive verification script that:
   - accepts a staged release directory;
   - verifies required files and directories;
   - verifies checksums from a supplied manifest;
   - verifies ownership/modes where practical;
   - checks that no external-drive paths remain in rendered runtime files;
   - does not start, stop, copy, delete, or alter services.

9. `promotion-state.example`
   - release ID;
   - core commit;
   - module commit;
   - image IDs;
   - database schema/update versions;
   - client checksum;
   - promotion timestamp;
   - rollback release ID.

Run shell syntax and non-destructive tests for created scripts.

Do not include credentials, database dumps, client binaries, or runtime data in this preparation directory.

B7. NO PROMOTION YET

Do not:

- copy the WoW client internally;
- copy databases internally;
- change Docker Compose bind mounts;
- alter Realm Control;
- alter web dashboard paths;
- alter systemd;
- alter Steam shortcuts;
- switch the client symlink;
- delete games;
- prune Docker;
- activate an internal release.

The final stable payload promotion is a separate task after the user confirms `.cs` and `.cd` in-game.

================================================================
FINAL REPORT
================================================================

Return two distinct sections.

SECTION A — ALIAS DEPLOYMENT

Include:

- collision results;
- authoritative module commit;
- changed files;
- SQL update filename;
- dedicated clone old/new commit;
- image tags, IDs, timestamps, and sizes;
- build log paths;
- database backup paths and checksums;
- updater result;
- command-table verification;
- final service state;
- startup audit;
- rollback procedure;
- exact in-game alias test.

End this section with:

  READY FOR IN-GAME ALIAS TEST

or:

  COMPAINION ALIAS DEPLOYMENT FAILED

SECTION B — INTERNAL STORAGE PREPARATION

Include:

- internal filesystem capacity;
- Steam and Docker usage summary;
- ten largest games;
- required stable-runtime components;
- deployment size models;
- recommended minimum free-space threshold;
- current surplus or shortfall;
- selected internal root;
- scaffold created or reason it was not created;
- deployment-control files created;
- hard-coded external dependency summary;
- exact next promotion task after alias testing.

End this section with:

  INTERNAL STABLE DEPLOYMENT PREPARED

or:

  INTERNAL STORAGE PREPARATION BLOCKED

Confirm explicitly:

- no game was removed;
- no Docker pruning occurred;
- no stable runtime payload was copied internally;
- external development workspace remains authoritative;
- unrelated realms remained stopped;
- no client or control-plane path was changed;
- nothing was pushed or tagged.
```

### new message 80, block 1

Raw node: `62ba36d8-4d74-48a5-97a2-625be9d2552f`. Local paths withheld where present.

```text
[local-home-path]
[local-home-path]
[local-home-path]
[local-home-path]
```

### new message 80, block 2

Raw node: `62ba36d8-4d74-48a5-97a2-625be9d2552f`. Local paths withheld where present.

```text
/usr
/etc
/opt
```

### new message 82, block 1

Raw node: `1ee42bc1-b330-4ade-bd87-2bde08ceda21`. Local paths withheld where present.

```text
external source → internal destination → checksum → ownership → mode → verification
```

### new message 83, block 1

Raw node: `16989da5-5e2a-4793-9011-93adce9b6d4d`. Local paths withheld where present.

```text
.cs   → summon
.cd   → dismiss
```

### new message 83, block 2

Raw node: `16989da5-5e2a-4793-9011-93adce9b6d4d`. Local paths withheld where present.

```text
ae3c79a52f35d96c1ccdd40a56a25616b606ce65
```

### new message 83, block 3

Raw node: `16989da5-5e2a-4793-9011-93adce9b6d4d`. Local paths withheld where present.

```text
.cs
.cs
.cd
.cd
.compainion summon
.compainion dismiss
```

### new message 83, block 4

Raw node: `16989da5-5e2a-4793-9011-93adce9b6d4d`. Local paths withheld where present.

```text
[local-home-path]
```

### new message 83, block 5

Raw node: `16989da5-5e2a-4793-9011-93adce9b6d4d`. Local paths withheld where present.

```text
private/clients/profiles/worgoblin
```

### new message 85, block 1

Raw node: `8df2e910-42af-43a6-af47-7bfecc9f8e78`. Local paths withheld where present.

```text
Perform the final client correction and internal stable deployment for blAIne-compAInion.

The in-game alias test has passed:

  .cs
  duplicate .cs rejection
  .cd
  duplicate .cd handling
  .compainion summon
  .compainion dismiss

The module deployment at commit:

  ae3c79a52f35d96c1ccdd40a56a25616b606ce65

is now verified stable.

The user has removed several Steam games. Re-measure internal free space before promotion, but do not remove or move any additional games.

AUTHORITATIVE EXTERNAL ROOT

  [local-project-path]

INTERNAL STABLE ROOT

  [local-home-path]

DEPLOYMENT CONTROLS

  [local-project-path]

CURRENT WORKING REALM

  Name: blAIne-compAInion
  Realm ID: 6
  World port: 8090
  Core commit: 34a8bd6655c02448d3da6195dcd00647f634dde3
  Module commit: ae3c79a52f35d96c1ccdd40a56a25616b606ce65

CURRENT REQUIRED SERVICES

  blaine-ac-vanilla-wotlk-database
  blaine-ac-vanilla-wotlk-authserver
  blaine-ac-compainion-database
  blaine-ac-compainion-worldserver

All unrelated realm worldservers must remain stopped.

GENERAL SAFETY

- Use `[local-home-path]` for all Docker commands.
- Never print passwords or `.env` contents.
- Do not delete games.
- Do not prune Docker.
- Do not modify source code.
- Do not push or tag.
- Do not copy Git repositories, build caches, intake archives, quarantine content, or development trees internally.
- Do not use the Worgoblin-specific client patch as part of the CompAInion stable client.
- Preserve rollback paths at every activation step.
- Stop on client-source ambiguity, checksum failure, database failure, or startup failure.

================================================================
PHASE 1 — RE-MEASURE INTERNAL CAPACITY
================================================================

Re-run the internal storage inventory after the user’s game removals.

Report:

- total, used, and available internal capacity;
- Steam common-content size;
- Docker usage;
- updated largest installed games;
- required free space for the selected deployment model;
- final surplus.

Update:

  deployments/internal-steamdeck/storage-inventory.txt

Do not delete or move anything.

================================================================
PHASE 2 — CLEAN COMPAINION CLIENT AUDIT
================================================================

The currently used Worgoblin profile produced a visibly damaged character-creation screen with blank or incorrect race icons.

CompAInion milestone 0.1 requires no custom client MPQ patch.

Inspect all available client bases and profiles, including:

  [local-project-path]
  [local-project-path]
  [local-project-path]

Determine:

1. Which client tree is the clean, working 3.3.5a build 12340 baseline.
2. Which Worgoblin-only files or MPQ directories alter character creation or race icons.
3. Which client files are required for:
   - normal startup;
   - login;
   - character creation;
   - addons;
   - ConsolePort/controller support;
   - realmlist access.
4. Which files are cache, logs, screenshots, crash output, or otherwise unnecessary.

Do not assume the clean source path. Verify it by:

- Wow.exe version/build;
- hashes;
- Data directory structure;
- MPQ inventory;
- GlueXML/FrameXML differences;
- absence of Worgoblin race patches;
- absence of broken symlinks.

Produce a written client-difference report under:

  deployments/internal-steamdeck/client-audit.txt

================================================================
PHASE 3 — CREATE DEDICATED EXTERNAL TEST PROFILE
================================================================

Create a dedicated profile:

  [local-project-path]

Requirements:

- derive it from the verified clean 3.3.5a baseline;
- no Worgoblin, Goblin, Worgen, ARAC, or other realm-specific client patch;
- realmlist.wtf must point to 127.0.0.1;
- preserve required controller and addon support;
- use the existing authoritative addon collection;
- do not copy Cache, Logs, Screenshots, Errors, or crash files;
- do not inherit broken GlueXML or character-selection modifications;
- preserve exact ownership and safe permissions;
- create a complete SHA-256 manifest;
- verify no file or symlink resolves outside intended project paths unexpectedly.

Do not alter the active client link yet.

Update the internal deployment manifest and relocation matrix so the stable client source becomes:

  private/clients/profiles/compainion

and not:

  private/clients/profiles/worgoblin

================================================================
PHASE 4 — EXTERNAL CLIENT PROFILE TEST ACTIVATION
================================================================

After the new profile validates:

1. Record the current active client symlink target.
2. Atomically switch the active shared-launcher client link to the new CompAInion profile using the established Realm Control/profile convention.
3. Do not edit the Steam shortcut directly if the established shared-client symlink architecture already handles profile selection.
4. Verify:
   - active symlink target;
   - Wow.exe exists;
   - working directory resolves;
   - realmlist is correct;
   - addon directory resolves;
   - no Worgoblin patch is present.

Leave the CompAInion realm running.

Provide the user with a checkpoint to test:

- launch the existing Steam WoW shortcut;
- confirm the character creation icons display correctly;
- enter blAIne-compAInion;
- run `.cs` and `.cd`.

Do not begin final internal activation until the client can be verified structurally. Since Codex cannot inspect the user-visible screen directly, record this as a required user validation.

However, continue with staging the internal release without activating it.

================================================================
PHASE 5 — STAGE INTERNAL RELEASE
================================================================

Create a release ID such as:

  YYYYMMDD-HHMMSS-compainion

Stage under:

  [local-home-path]

Copy only manifest-listed components.

Required immutable release content:

- stable no-build shared-auth Compose;
- stable no-build CompAInion Compose;
- rendered configuration templates without embedded credentials;
- release metadata;
- image IDs and immutable tags;
- verification tools;
- exact checksum manifests.

Required shared immutable data:

- DBC;
- maps;
- vmaps;
- mmaps;
- cameras if required;
- verified CompAInion client program/Data tree;
- materialized Interface/AddOns;
- realmlist.wtf.

Required mutable state:

- shared-auth MySQL state;
- CompAInion MySQL state;
- shared-auth runtime etc/temp/logs;
- CompAInion runtime etc/logs;
- verified recovery backups.

Do not copy:

- repositories;
- source;
- build contexts;
- BuildKit cache;
- intake archives;
- quarantine;
- other realm databases;
- other realm runtime trees;
- old logs;
- client Cache;
- client Logs;
- screenshots;
- crash files.

Use the deployment manifest and exclude patterns already created.

Generate:

- complete relative-path SHA-256 manifests;
- ownership/mode report;
- release promotion-state file;
- exact source-to-destination record;
- external-path scan.

Run:

  deployments/internal-steamdeck/verify-release.sh

The staged release must contain no `/run/media/` or Samsung-drive dependency in rendered Compose, runtime configuration, launch scripts, or active internal paths.

================================================================
PHASE 6 — DATABASE CUTOVER PREPARATION
================================================================

Before moving mutable database state:

1. Create fresh compressed backups of:
   - shared acore_auth;
   - CompAInion acore_world;
   - CompAInion acore_characters.
2. Generate SHA-256 files.
3. Run gzip validation.
4. Record current updater rows and character count.
5. Stop in this order:
   - CompAInion worldserver;
   - shared authserver;
   - CompAInion database;
   - shared-auth database.
6. Verify all four are stopped.

Populate internal MySQL state using one approved method:

- stopped datadir synchronization; or
- clean internal initialization followed by logical dump restoration.

Never copy a live MySQL datadir.

Do not include unused Vanilla world or Vanilla character schemas in the internal shared-auth database unless inspection proves the current shared-auth container cannot operate without them.

Prefer a minimal internal shared-auth database containing only required shared-auth state when technically safe.

Verify internal database ownership from the rootless-container UID mapping.

================================================================
PHASE 7 — INTERNAL STABLE COMPOSE
================================================================

Render internal Compose definitions with:

- no build sections;
- no source contexts;
- no BuildKit cache references;
- no external-drive bind mounts;
- immutable image tags;
- internal MySQL paths;
- internal runtime paths;
- internal shared server-data path;
- loopback bindings:
  - 127.0.0.1:3724
  - 127.0.0.1:8090;
- only these services:
  - shared-auth database;
  - shared authserver;
  - CompAInion database;
  - CompAInion db-import, one-shot only;
  - CompAInion worldserver.

Validate with:

  [local-home-path] compose config --quiet

Confirm the service list contains no Vanilla worldserver and no unrelated derived realm.

================================================================
PHASE 8 — ATOMIC ACTIVATION
================================================================

Only after staged verification succeeds:

1. Rename the staged release to:

   [local-home-path]

2. Atomically activate:

   [local-home-path]

using the release-symlink method documented in the promotion plan.

The existing empty `current/` directory may need to be removed only after verifying it is exactly the empty scaffold directory created during preparation.

3. Record previous release target or external fallback target.

4. Start only:
   - internal shared-auth database;
   - internal CompAInion database;
   - internal shared authserver;
   - internal CompAInion worldserver.

5. Verify:
   - database health;
   - exact image IDs;
   - zero restart loops;
   - auth ready state;
   - RealmID 6;
   - port 3724;
   - port 8090;
   - module configuration;
   - alias SQL update;
   - character count;
   - empty fatal/error findings.

Do not run db-import unless the release declares a pending update.

================================================================
PHASE 9 — CLIENT AND CONTROL PATH CUTOVER
================================================================

After the internal server passes health checks:

1. Atomically switch the active client link to:

   [local-home-path]

or the verified internal client generation path established by the release layout.

2. Update the Steam non-Steam shortcut only if required by the existing launcher architecture.
3. Preserve its previous target and working directory for rollback.
4. Update Realm Control, dashboard, and user systemd paths only after:
   - internal server health passes;
   - internal client files verify;
   - no external-drive dependency remains.

Add CompAInion realm ID 6 to Realm Control and dashboard registries during this final control-plane pass.

Do not break control of the existing external realms. The control plane should clearly distinguish:

- internal stable CompAInion;
- external development realms.

Preserve backups and diffs of every changed control-plane file.

================================================================
PHASE 10 — EXTERNAL-DRIVE INDEPENDENCE TEST
================================================================

Before claiming success:

1. Scan all active CompAInion server, client, launcher, dashboard, systemd, and Compose paths for:
   - `/run/media/`
   - `blAIne-476GB-SAM`
2. Require zero active dependencies.
3. Stop the internal services.
4. Verify they can restart using only internal paths.
5. Do not unmount or modify the external drive automatically.
6. Provide the user with instructions to disconnect or unmount the Samsung drive for the final manual test.
7. After the user disconnects it, required manual verification will be:
   - start internal stable services;
   - launch WoW;
   - log in;
   - select blAIne-compAInion;
   - enter the existing character;
   - run `.cs`;
   - run `.cd`.

================================================================
ROLLBACK
================================================================

Maintain rollback for:

- release symlink;
- Compose definitions;
- database state;
- client active symlink;
- Steam shortcut;
- Realm Control;
- dashboard;
- systemd service paths.

A code/config rollback must not automatically restore stale character databases.

Take fresh backups before any database restoration.

If activation fails:

- stop internal services;
- restore the previous active paths;
- restart the known-working external services;
- preserve the failed internal release and logs for diagnosis.

================================================================
FINAL REPORT
================================================================

Return:

1. Updated internal free-space inventory.
2. Clean client source selected and why.
3. Worgoblin files excluded.
4. Dedicated CompAInion profile path and checksum manifest.
5. Client audit report path.
6. Deployment manifest changes.
7. Release ID.
8. Exact files/components promoted.
9. Exact exclusions.
10. Database backup paths and checksums.
11. Internal database method used.
12. Internal Compose paths and services.
13. Image tags and IDs.
14. Release verification results.
15. Active release target.
16. Client and control-plane path changes.
17. External-path scan results.
18. Final service states.
19. Rollback state.
20. Required manual client-screen and disconnected-drive test instructions.

Confirm explicitly:

- no games were deleted in this pass;
- no Docker pruning occurred;
- no source repositories were copied internally;
- no unrelated realm was started;
- external Samsung workspace remains authoritative development source;
- internal deployment is a promoted stable runtime, not a manually edited development tree;
- nothing was pushed or tagged.

End with exactly one of:

READY FOR CLEAN CLIENT TEST

READY FOR INTERNAL DISCONNECTED-DRIVE TEST

or

INTERNAL STABLE PROMOTION FAILED
```

### new message 89, block 1

Raw node: `22b82720-81ec-40b5-a240-0a576e2ffaf8`. Local paths withheld where present.

```text
Vanilla
Faction Free
Worgoblin
ARAC
Ultimate
CompAInion
```

### new message 92, block 1

Raw node: `abe6120b-af24-49c0-beb6-9c8abe0ba8bf`. Local paths withheld where present.

```text
[local-project-path]
```

### new message 92, block 2

Raw node: `abe6120b-af24-49c0-beb6-9c8abe0ba8bf`. Local paths withheld where present.

```text
[local-home-path]
```

### new message 92, block 3

Raw node: `abe6120b-af24-49c0-beb6-9c8abe0ba8bf`. Local paths withheld where present.

```text
.cs
.cd
```

### new message 94, block 1

Raw node: `d1c3ee6e-dbfb-430c-a0c8-af6914a79f00`. Local paths withheld where present.

```text
Complete the internal blAIne-compAInion pilot activation now that both required
in-game gates have passed.

VERIFIED USER TESTS

- Clean client character-creation screen displays correctly.
- Login to blAIne-compAInion works.
- .cs works.
- .cd works.
- Long-form commands remain functional.

AUTHORITATIVE EXTERNAL ROOT

  [local-project-path]

INTERNAL ROOT

  [local-home-path]

STAGED RELEASE

  [local-home-path]

CORE COMMIT

  34a8bd6655c02448d3da6195dcd00647f634dde3

MODULE COMMIT

  ae3c79a52f35d96c1ccdd40a56a25616b606ce65

GENERAL RULES

- Use [local-home-path] for every Docker operation.
- Do not expose credentials.
- Do not delete games.
- Do not prune Docker.
- Do not alter source repositories.
- Do not push or tag.
- Do not start unrelated realm worldservers.
- Preserve the working external deployment as the rollback target.
- The internal deployment is a promoted stable runtime, not a development tree.
- Stop immediately on checksum, database, path, display-mode, or startup failure.

================================================================
PHASE 1 — PRE-ACTIVATION VERIFICATION
================================================================

1. Verify the staged release still passes:

   [local-project-path]

2. Verify its final SHA-256 manifest remains:

   4bea3628720ec895dd6c01b340118124b17071b6d6ea5ed4a797512959656c3d

3. Verify the active external client link still resolves to:

   private/clients/profiles/compainion

4. Verify the clean Wow.exe hash remains:

   aa63a5750d60ef16746c686b3d5e26876d98953eab08b1c026cd0faf78e88cb8

5. Verify the four expected external services are healthy/running:

   - Vanilla shared-auth database
   - Vanilla shared authserver
   - CompAInion database
   - CompAInion worldserver

6. Verify unrelated realm worldservers remain stopped.

================================================================
PHASE 2 — FRESH CUTOVER BACKUPS
================================================================

Create fresh timestamped compressed logical backups of:

- shared acore_auth;
- CompAInion acore_world;
- CompAInion acore_characters.

For every backup:

- run gzip -t;
- generate SHA-256;
- record size;
- record schema/update versions;
- record realmlist row 6;
- record character count.

Store copies in both:

- the authoritative external backup hierarchy;
- [local-home-path]

Do not restore or replace any database unless later validation requires it.

================================================================
PHASE 3 — STOP EXTERNAL SERVICES
================================================================

Stop only, in this order:

1. CompAInion worldserver
2. Shared authserver
3. CompAInion database
4. Shared-auth database

Verify all four are stopped and ports 3724 and 8090 are free.

Do not stop, start, remove, or alter unrelated realm containers.

================================================================
PHASE 4 — INTERNAL DATABASE INITIALIZATION
================================================================

Populate internal database storage safely.

Required internal paths:

  [local-home-path]
  [local-home-path]

Preferred method:

- initialize clean internal MySQL storage;
- restore the verified fresh logical dumps.

Do not copy a live datadir.

Shared-auth internal storage should contain the required acore_auth state. Do not
carry unused Vanilla world or character schemas unless technical inspection proves
the selected authserver image requires them.

CompAInion internal storage must contain:

- acore_world;
- acore_characters;
- no local acore_auth.

Verify rootless-container UID/GID ownership and perform safe container-visible
write checks before startup.

Create the secure internal environment file at the staged Compose path expected by:

  [local-home-path]

Requirements:

- mode 0600;
- owned by deck;
- no credentials printed in logs or final report;
- values derived from the working external configuration without exposing them.

================================================================
PHASE 5 — RENDER INTERNAL RUNTIME
================================================================

Create and validate:

  [local-home-path]
  [local-home-path]
  [local-home-path]
  [local-home-path]
  [local-home-path]

Render the staged templates using the working external configuration as reference.

Requirements:

- no /run/media paths;
- no Samsung-drive paths;
- RealmID 6;
- port 8090;
- CompAInion.Enable = 1;
- shared auth only;
- correct internal database hostnames;
- container-visible UID 1000 ownership;
- writable logs/temp;
- configuration files not world-writable.

Validate both staged Compose definitions with the real internal secret file while
suppressing secret output.

================================================================
PHASE 6 — ACTIVATE RELEASE
================================================================

The current path is presently an empty scaffold directory:

  [local-home-path]

Before changing it:

1. Verify it is exactly the empty scaffold directory created by preparation.
2. Verify it contains no unknown files or symlinks.
3. Remove only that verified empty directory.
4. Rename:

   staging/20260721-102019-compainion

   to:

   releases/20260721-102019-compainion

5. Create current.new pointing to the release.
6. Atomically rename current.new to current.
7. Record the external working runtime as the rollback target.

Do not edit the immutable release after activation.

================================================================
PHASE 7 — START INTERNAL SERVICES
================================================================

Start only:

1. Internal shared-auth database
2. Internal CompAInion database
3. Internal shared authserver
4. Internal CompAInion worldserver

Do not run db-import unless inspection proves a pending update exists.

Verify:

- both databases healthy;
- exact pinned images;
- zero restart loops;
- authserver ready;
- RealmID 6;
- blAIne-compAInion realmlist row;
- 127.0.0.1:3724;
- 127.0.0.1:8090;
- mod_compainion.conf loaded;
- mod_compainion_002_command_aliases.sql recorded;
- expected character count preserved;
- world initialized normally;
- no fatal, assertion, missing binding, model, SQL, or database errors.

================================================================
PHASE 8 — DESKTOP-MODE DISPLAY POLICY
================================================================

The user requires:

  Desktop Mode with their external monitor:
    2560 x 1440 at 120 Hz

  Gaming Mode:
    untouched; the external-monitor policy must not execute or alter Gaming Mode.

This is a Desktop Mode display-output requirement. Do not hard-code the WoW client
to 2560x1440 in a way that could break handheld Gaming Mode.

A. AUDIT

While operating in KDE Desktop Mode:

1. Record:
   - XDG_SESSION_TYPE;
   - XDG_CURRENT_DESKTOP;
   - KDE session indicators;
   - connected outputs;
   - connector names;
   - monitor EDID/vendor/model identity;
   - available modes and refresh rates;
   - current primary output;
   - internal-panel enabled/disabled state;
   - scale and rotation.

2. Prefer KDE-native inspection such as:

   kscreen-doctor -o

Use another read-only method only when necessary.

3. Identify the user’s external monitor by EDID identity, not only by a potentially
changing connector name.

4. Verify it advertises 2560x1440 at nominal 120 Hz.

Refresh values such as 119.88, 119.95, 119.98, or 120.00 may represent the monitor’s
nominal 120 Hz mode. Record the exact value exposed by KDE.

5. Do not create a custom modeline if the display, cable, dock, or GPU does not
advertise a suitable mode. Stop and report DISPLAY MODE UNAVAILABLE instead.

B. APPLY KDE DESKTOP MODE

Using KDE/KScreen-supported configuration:

- set the identified external monitor to 2560x1440;
- select its advertised nominal 120 Hz mode;
- make it the primary Desktop Mode display;
- use normal rotation;
- preserve the current scaling unless it is invalid;
- preserve the current internal-panel enabled/disabled topology;
- do not modify unrelated monitor profiles.

Create a timestamped backup of the relevant existing user KScreen configuration
before changing it.

C. PERSISTENT DESKTOP-ONLY ENFORCEMENT

Create:

  [local-home-path]

and a KDE Desktop Mode autostart entry under:

  [local-home-path]

The script must:

1. Exit successfully without changing anything unless the session is KDE Plasma
   Desktop Mode.
2. Exit successfully if the target external-monitor EDID is not connected.
3. Exit successfully if the required mode is unavailable.
4. Use the exact KDE-advertised 2560x1440 nominal-120-Hz mode.
5. Make no Gamescope or Gaming Mode changes.
6. Never execute against the handheld Gaming Mode session.
7. Never require root.
8. Store logs under:

   [local-home-path]

9. Retry briefly after Plasma startup to avoid a display-detection race.
10. Be idempotent.
11. Preserve and document rollback.

Use safe user-owned modes:

- script: 0755;
- autostart file: 0644;
- state/log directory: 0700 where appropriate.

Run:

- bash -n;
- static path review;
- manual Desktop Mode execution;
- post-execution kscreen-doctor verification.

Confirm the resulting external output reports:

- 2560x1440;
- nominal 120 Hz;
- primary status.

Do not switch to Gaming Mode automatically. Provide a manual validation step for
the user to confirm Gaming Mode remains on the handheld screen.

================================================================
PHASE 9 — INTERNAL CLIENT ACTIVATION
================================================================

Create the internal active-client link using the established shared-client
architecture.

Required internal profile:

  [local-home-path]

Required active target:

  [local-home-path]

The active link must resolve to the clean CompAInion profile.

Verify:

- clean Wow.exe hash;
- realmlist 127.0.0.1;
- materialized AddOns;
- no Worgoblin patch-A;
- no ARAC patch-Z;
- no external symlink;
- no client Cache or Logs in the immutable payload.

Update the Steam shortcut only if preserving the existing shared-link convention
cannot make it launch the internal client.

Back up the previous Steam shortcut target and working directory before any edit.

================================================================
PHASE 10 — CONTROL PLANE
================================================================

After internal server and client validation:

- update Realm Control for the internal stable CompAInion deployment;
- register realm ID 6;
- update the dashboard;
- update the user systemd web service paths where required.

The control plane must distinguish:

- internal stable CompAInion;
- external development realms.

Do not remove or break control of external realms.

Back up and diff every changed control-plane file.

All installed operational scripts and user services must reside under persistent
/home/deck paths.

================================================================
PHASE 11 — EXTERNAL-DEPENDENCY AUDIT
================================================================

Scan active internal:

- Compose;
- runtime configuration;
- client links;
- Steam shortcut;
- Realm Control;
- dashboard;
- systemd user units;
- display script and autostart;
- database paths.

Require zero active references to:

  /run/media/
  blAIne-476GB-SAM

Historical provenance documents inside release metadata may retain source paths,
but they must not be executed or consumed by the runtime.

Restart the four internal services once using only internal paths and repeat all
health checks.

Do not automatically unmount the Samsung drive.

================================================================
FINAL REPORT
================================================================

Report:

1. Fresh backup paths, sizes, and SHA-256 values.
2. Internal database initialization method.
3. Internal database schema and character validation.
4. Activated release path and current symlink target.
5. Internal Compose paths and exact services.
6. Image tags and IDs.
7. Runtime configuration paths.
8. Final container health and ports.
9. Internal client path and Wow.exe checksum.
10. Steam shortcut changes or confirmation none were needed.
11. Realm Control, dashboard, and systemd changes.
12. External-path scan results.
13. Desktop monitor EDID identity.
14. Exact KDE output/connector detected.
15. Exact 2560x1440 refresh value selected.
16. KScreen backup path.
17. Display script and KDE autostart paths.
18. Confirmation that Gaming Mode was not modified.
19. Rollback instructions for server, database, client, control plane, and display.
20. Manual disconnected-drive and Gaming Mode validation steps.

Confirm explicitly:

- no games were removed;
- Docker was not pruned;
- source repositories were not copied internally;
- unrelated realms remained stopped;
- external Samsung workspace remains authoritative development source;
- internal deployment is a promoted stable runtime;
- Gaming Mode display configuration was not modified;
- nothing was pushed or tagged.

End with exactly one of:

READY FOR INTERNAL DISCONNECTED-DRIVE TEST

DISPLAY MODE UNAVAILABLE

or

INTERNAL STABLE PROMOTION FAILED
```

### new message 96, block 1

Raw node: `e0e34acd-84b4-4904-9d48-35e127f84af7`. Local paths withheld where present.

```text
================================================================
PHASE 8 — PERSISTENT DESKTOP DISPLAY CONFIGURATION
================================================================

KNOWN VERIFIED REQUIREMENT

The user repeatedly selects and successfully operates the external monitor at:

  2560 x 1440
  nominal 120 Hz

The monitor, Steam Deck, dock/cable path, and KDE session are already proven capable
of this mode. Do not treat support for this mode as an open question merely because
KDE sometimes resets or forgets it.

The problem to solve is persistence.

Gaming Mode must remain untouched.

A. CAPTURE THE WORKING KDE MODE

While in KDE Desktop Mode:

1. Use `kscreen-doctor -o` to identify:
   - the connected external monitor;
   - its connector;
   - EDID/vendor/model identity;
   - the exact 2560x1440 nominal-120-Hz mode ID;
   - the exact reported refresh value, which may be approximately 119.88–120.00 Hz;
   - current scale, rotation, position, primary status, and internal-panel state.

2. Select the exact advertised mode matching:
   - width 2560;
   - height 1440;
   - refresh nearest 120 Hz.

3. Do not create a custom modeline.

4. If KDE temporarily fails to enumerate the known mode during startup, retry display
   detection for up to 30 seconds rather than aborting immediately.

5. Only report a failure if the monitor remains connected and the mode is still absent
   after the retry period.

B. APPLY THE DESKTOP PROFILE

Set the external display to:

  2560x1440 at the exact KDE-advertised nominal-120-Hz mode

Also:

- make it primary;
- retain normal rotation;
- retain the user’s current preferred scaling;
- retain the current internal-panel enabled/disabled arrangement;
- do not alter unrelated displays;
- verify the selected mode after application.

Create a timestamped backup of the current KScreen user configuration before making
changes.

C. CREATE PERSISTENT ENFORCEMENT

Create:

  [local-home-path]

Create a KDE autostart entry under:

  [local-home-path]

The script must:

1. Run only in KDE Plasma Desktop Mode.
2. Never run in Gamescope or Steam Gaming Mode.
3. Identify the monitor primarily by EDID identity.
4. Resolve its current connector dynamically.
5. Retry monitor detection and mode enumeration briefly after login.
6. Apply the exact saved 2560x1440 nominal-120-Hz KDE mode.
7. Make the external monitor primary.
8. Preserve the recorded scale and internal-panel topology.
9. Be idempotent.
10. Reapply the profile when invoked after monitor or dock reconnection.
11. Log under:

    [local-home-path]

12. Require no root access.
13. Store all scripts, configuration, logs, and autostart files under persistent
    `/home/deck` locations.

Modes:

- script: 0755
- autostart file: 0644
- state directory: 0700

D. VALIDATION

Run:

- `bash -n` on the script;
- one manual execution in KDE Desktop Mode;
- `kscreen-doctor -o` after application.

Require confirmation that the external output is:

- 2560x1440;
- nominal 120 Hz;
- primary.

Run the script a second time and confirm it makes no harmful or conflicting changes.

Do not switch to Gaming Mode automatically and do not edit any Gamescope, Steam,
Gaming Mode, or handheld display configuration.

Record:

- monitor EDID identity;
- connector detected;
- exact KDE mode ID;
- exact refresh reported;
- KScreen backup path;
- script path;
- autostart path;
- validation output;
- rollback procedure.
```

### new message 100, block 1

Raw node: `de14428c-c945-4d73-929c-262a0a5dacfa`. Local paths withheld where present.

```text
Compose expected:
[local-home-path]

Verified data actually existed at:
[local-home-path]
```

### new message 102, block 1

Raw node: `fa9be740-5bc4-44db-989a-f025c995008a`. Withheld possible credential, private identifier, executable-patch or encoded material. Exact source retained.


### new message 104, block 1

Raw node: `e453ba14-647b-4ff0-a7c8-934ab7984c21`. Local paths withheld where present.

```text
READY FOR INTERNAL DISCONNECTED-DRIVE TEST
```

### new message 106, block 1

Raw node: `f797921e-45d5-4b89-9906-30e247b7e530`. Withheld possible credential, private identifier, executable-patch or encoded material. Exact source retained.


