# blAIne-compAInion-mod

- Conversation ID: `6a5f60f7-2bf0-83e8-8a58-a74161c2daed`
- Exported: 2026-12-16T02:16:10.540Z
- Scope: human-visible user/assistant messages on the active conversation branch
- Raw source: matching .raw.json archive containing the complete ChatGPT conversation endpoint response

---

## User

a long time ago we tried to create a companion in WoW. we weren't able to do it. but we didn't use codex for it either. I think I want to try a new addon for a vanilla wotlk server. I want to get a single "follower/compAInion" working inside wow

## Assistant

Yes. This is feasible now, but we need to define it correctly:

## It cannot be only a WoW addon

A WotLK Lua addon can provide buttons, dialogue, status panels, and commands. It cannot independently create a persistent NPC, control server pathfinding, participate in combat, or save a follower’s state.

The working system should have two components:

- **`mod-compainion`** — an original AzerothCore C++ server module that owns the follower.
- **`CompAInion`** — a later client addon providing the interface.

AzerothCore explicitly supports custom C++ modules, scripts, configuration files, database additions, and server hooks. Its skeleton-module repository is designed as the starting point for this type of work. citeturn234455view2turn234455view3turn234455view4

## The correct first prototype

We should not begin with conversational AI, long-term memory, generated dialogue, multiple classes, equipment, or autonomous questing.

The first milestone should be:

> One named humanoid follower can be summoned by one character, follows that character through the world, helps in basic combat, recovers when separated, and can be dismissed without crashing or corrupting the realm.

### Version 0.1 capabilities

The follower should:

1. Spawn beside its owner.
2. Recognize only that character as its owner.
3. Follow at a controlled distance.
4. Assist when the owner enters combat.
5. Attack the owner’s hostile target.
6. Stop combat when the encounter ends.
7. teleport back when pathfinding or distance fails.
8. Follow the owner across ordinary map changes where practical.
9. Despawn on logout.
10. Be manually summoned, dismissed, told to follow, or told to stay.

Initial commands could be:

```text
.compainion summon
.compainion dismiss
.compainion follow
.compainion stay
.compainion status
```

We would use commands first because they isolate the server implementation. Once those commands work reliably, the addon can replace them with buttons and a companion portrait.

## What the follower should be initially

The first follower should be intentionally simple:

- Humanoid creature
- Melee combat
- Owner’s level
- Scaled health and damage
- Basic auto-attack
- One defensive ability at most
- No equipment inventory
- No quests
- No looting
- No independent decisions
- One follower maximum per character

That gives us a narrow test of spawning, ownership, movement, combat, persistence, and cleanup—the systems that previously prevented us from reaching a functioning companion.

## Why we should not install Playerbots or NPCBots

Playerbots can log alternate characters in as bots, form groups, level, raid, and perform many player-like activities, but the current project requires its own AzerothCore fork rather than the standard core. It is much larger than the single-follower requirement. citeturn234455view0

NPCBots already implements hireable pet-like followers with combat, healing, grouping, equipment, roles, formations, dungeon support, teleport recovery, and many other systems. Its AzerothCore installation is based on a patched core or pre-patched repository. citeturn234455view1

Those projects are valuable **behavioral and technical references**, but I do not recommend making either one the foundation. We should build an original, bounded `mod-compainion` against your pinned Vanilla core. That preserves ownership and avoids importing an enormous bot architecture merely to obtain one follower.

## Proposed architecture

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

The module should have a small state machine:

```text
DISMISSED
SUMMONING
FOLLOWING
STAYING
ASSISTING
RETURNING
DEAD
```

The companion AI—not the addon—would decide movement and combat transitions. The player remains in control through explicit commands.

## Development order

### Phase 1 — Physical existence

Spawn and dismiss one harmless follower. Confirm correct ownership and cleanup.

### Phase 2 — Movement

Follow, stay, resume, recover from excessive distance, and handle teleport/map transitions.

### Phase 3 — Combat

Assist the owner, select only valid hostile targets, stop correctly, and avoid pulling enemies independently.

### Phase 4 — Persistence

Store the companion identity and basic state per character. Do not keep the creature spawned while the owner is offline.

### Phase 5 — Client addon

Add:

- Companion portrait
- Health display
- Summon/dismiss button
- Follow/stay toggle
- Assist/passive toggle
- Simple dialogue panel

### Phase 6 — Actual compAInion behavior

Only after the follower is mechanically reliable:

- Contextual comments
- Relationship progression
- Session continuity
- Player preferences
- Local AI service integration
- Personality and memory

## Recommendation

Create this as a **separate proof-of-concept on the Vanilla WotLK realm**, not as part of Ultimate and not as another third-party module installation.

The immediate engineering target should be:

> `mod-compainion` v0.1: one owner-bound, summonable, dismissible, noncombat humanoid that follows reliably.

Once that works, we add combat. Once combat works, we build the Lua addon. Codex can then work directly against the pinned Vanilla repository, inspect the exact AzerothCore interfaces available at that commit, generate the module scaffold, and iterate through compilation errors instead of designing against assumptions.

## User

ok, in my azerothcore folder there is already a mod skeleton we can duplicate and turn into this first mod

## Assistant

Good. We will use the **existing local skeleton as the authoritative template**, duplicate it into the Vanilla core, and transform the copy into `mod-compainion`. We will not download another template.

First, locate the exact skeleton and inspect its top-level structure without changing anything:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"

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

Paste the complete marked output. The next step will duplicate the correct directory and rename every skeleton identifier consistently.

## User

================================================================
BEGIN COMPAINION SKELETON SEARCH
================================================================
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/faction-free/mysql/acore_world’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/faction-free/mysql/performance_schema’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/faction-free/mysql/#innodb_temp’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/faction-free/mysql/mysql’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/faction-free/mysql/sys’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/faction-free/mysql/#innodb_redo’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/faction-free/mysql/acore_characters’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/ultimate/mysql’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/arac/mysql’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/wargoblin/mysql/acore_world’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/wargoblin/mysql/performance_schema’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/wargoblin/mysql/#innodb_temp’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/wargoblin/mysql/mysql’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/wargoblin/mysql/sys’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/wargoblin/mysql/#innodb_redo’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/wargoblin/mysql/acore_characters’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/vanilla-wotlk/mysql/acore_world’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/vanilla-wotlk/mysql/performance_schema’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/vanilla-wotlk/mysql/acore_auth’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/vanilla-wotlk/mysql/#innodb_temp’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/vanilla-wotlk/mysql/mysql’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/vanilla-wotlk/mysql/sys’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/vanilla-wotlk/mysql/#innodb_redo’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/vanilla-wotlk/mysql/acore_characters’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/baseline/mysql/acore_world’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/baseline/mysql/performance_schema’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/baseline/mysql/acore_auth’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/baseline/mysql/#innodb_temp’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/baseline/mysql/mysql’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/baseline/mysql/sys’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/baseline/mysql/#innodb_redo’: Permission denied
find: ‘/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/baseline/mysql/acore_characters’: Permission denied

================================================================
END COMPAINION SKELETON SEARCH
================================================================
(deck@steamdeck ~)$

## Assistant

The search only hit protected database directories and found no matching skeleton name. Search the code/repository areas directly and exclude runtime databases:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"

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

Paste the marked output. This searches by **module file structure**, not merely by directory name, so it should locate the existing skeleton even if it was renamed.

## User

/home/deck/Old-Drive-Import/Additional-Top-Level/Project_repositories/cics_v2/corpora/coding/sources/azerothcore_docs/official/skeleton-module/

## Assistant

That is the skeleton we need. It sits outside the active AzerothCore workspace, so we will copy it rather than modify the original.

First, identify the exact Vanilla source repository and inspect the skeleton’s rename points:

```bash
SOURCE="/home/deck/Old-Drive-Import/Additional-Top-Level/Project_repositories/cics_v2/corpora/coding/sources/azerothcore_docs/official/skeleton-module"
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"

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

Paste the marked output. The following command will create `modules/mod-compainion` inside the verified Vanilla repository and leave the original skeleton untouched.

## User

================================================================
BEGIN COMPAINION SOURCE VERIFICATION
================================================================

== Skeleton structure ==
d  apps
d  apps/ci
d  conf
d  data
d  data/sql
d  data/sql/db-auth
d  data/sql/db-characters
d  data/sql/db-world
d  src
f  apps/ci/ci-codestyle.sh
f  apps/ci/.gitkeep
f  apps/.gitkeep
f  conf/.gitkeep
f  conf/my_custom.conf.dist
f  data/.gitkeep
f  include.sh
f  LICENSE
f  src/MP_loader.cpp
f  src/MyPlayer.cpp

== Skeleton identifiers ==
/home/deck/Old-Drive-Import/Additional-Top-Level/Project_repositories/cics_v2/corpora/coding/sources/azerothcore_docs/official/skeleton-module/data/sql/db-world/skeleton_module_acore_string.sql:4:(@ENTRY, 'Hello World from Skeleton-Module!', '', '', '', '', '', '¡Hola Mundo desde Skeleton-Module!', '¡Hola Mundo desde Skeleton-Module!', '');
/home/deck/Old-Drive-Import/Additional-Top-Level/Project_repositories/cics_v2/corpora/coding/sources/azerothcore_docs/official/skeleton-module/src/MP_loader.cpp:11:void Addskeleton_moduleScripts()

== Vanilla repository candidates ==

REPOSITORY: /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-arac
origin  https://github.com/azerothcore/azerothcore-wotlk.git (fetch)
origin  https://github.com/azerothcore/azerothcore-wotlk.git (push)
34a8bd6655c02448d3da6195dcd00647f634dde3
MODULES:    /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-arac/modules

REPOSITORY: /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free
origin  https://github.com/azerothcore/azerothcore-wotlk.git (fetch)
origin  https://github.com/azerothcore/azerothcore-wotlk.git (push)
34a8bd6655c02448d3da6195dcd00647f634dde3
MODULES:    /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/modules

REPOSITORY: /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin
origin  https://github.com/azerothcore/azerothcore-wotlk.git (fetch)
origin  https://github.com/azerothcore/azerothcore-wotlk.git (push)
34a8bd6655c02448d3da6195dcd00647f634dde3
MODULES:    /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/modules

REPOSITORY: /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-ultimate
origin  https://github.com/azerothcore/azerothcore-wotlk.git (fetch)
origin  https://github.com/azerothcore/azerothcore-wotlk.git (push)
34a8bd6655c02448d3da6195dcd00647f634dde3
MODULES:    /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-ultimate/modules

REPOSITORY: /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla
origin  https://github.com/azerothcore/azerothcore-wotlk.git (fetch)
origin  https://github.com/azerothcore/azerothcore-wotlk.git (push)
34a8bd6655c02448d3da6195dcd00647f634dde3
MODULES:    /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/modules

REPOSITORY: /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/upstream/azerothcore-wotlk
origin  https://github.com/azerothcore/azerothcore-wotlk.git (fetch)
origin  https://github.com/azerothcore/azerothcore-wotlk.git (push)
34a8bd6655c02448d3da6195dcd00647f634dde3
MODULES:    /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/upstream/azerothcore-wotlk/modules

================================================================
END COMPAINION SOURCE VERIFICATION
================================================================
(deck@steamdeck ~)$

## User

don't forget, we're using codex for this

## Assistant

Correct. **Codex will perform the repository inspection, file creation, renaming, implementation, and build-error corrections.** I will define the architecture, write the Codex task prompts, and verify its output. We will not generate the module through large shell scripts.

Codex CLI operates locally inside the selected repository, so start it from the pinned Vanilla source tree. citeturn332444search1turn332444search4

```bash
cd /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla && codex
```

Once Codex is open, the first prompt will instruct it to inspect both the existing skeleton and the Vanilla core before making any changes.

## User

I have it open

## Assistant

Paste this into Codex. The first pass is **inspection-only** so it grounds the module in your pinned repository before changing files. Codex is intended to operate from the selected local repository and follow repository-level instructions such as `AGENTS.md`. citeturn789048search1turn789048search11

```text
We are creating an original AzerothCore module named mod-compainion for the Vanilla WotLK realm.

Current working repository:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla

Expected pinned commit:
  34a8bd6655c02448d3da6195dcd00647f634dde3

Read-only skeleton source:
  /home/deck/Old-Drive-Import/Additional-Top-Level/Project_repositories/cics_v2/corpora/coding/sources/azerothcore_docs/official/skeleton-module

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

Return Codex’s full response here before authorizing it to edit anything.

## User

I was just thinking when while this was running. I think when you pick your companion in the game, you should be able to choose between tank, healer, or dps as it's main function. maybe even be able to pick race and class as well?

## Assistant

That is the right long-term model, but we should separate **identity**, **combat role**, and **implementation class** so the system does not become rigid.

The companion should eventually have three configurable dimensions:

- **Role:** Tank, Healer, or DPS
- **Class:** Warrior, Paladin, Priest, Mage, Rogue, etc.
- **Race:** Any race supported by the realm and client

## Role should be the primary choice

The player’s first meaningful decision should be:

- **Tank** — holds threat, protects the owner, uses defensive abilities
- **Healer** — prioritizes healing and survival, avoids unnecessary combat
- **DPS** — focuses on killing the owner’s target efficiently

Role should control behavior. Class should control **how** that role is performed.

Examples:

| Race | Class | Role | Behavior |
|---|---|---|---|
| Human | Paladin | Tank | Shield, threat, defensive cooldowns |
| Blood Elf | Paladin | Healer | Direct heals, cleansing, buffs |
| Orc | Warrior | DPS | Melee damage and interrupts |
| Undead | Priest | Healer | Healing and support spells |
| Night Elf | Druid | Tank | Bear-form behavior |
| Gnome | Mage | DPS | Ranged spell damage and crowd control |

This avoids assuming that every class only has one function.

## Recommended selection flow

Eventually, the in-game process could be:

1. Meet or summon the CompAInion registrar.
2. Choose a race.
3. Choose a class valid for that race.
4. Choose one of the supported roles for that class.
5. Choose appearance and name.
6. Confirm the companion.
7. Summon it.

The server must validate every selection. The addon should never be trusted as the authority.

## Important architectural distinction

The companion should **look like a player character**, but it should initially remain a server-controlled creature.

Trying to create a true artificial player immediately would drag us toward Playerbots-level complexity:

- Player inventory
- Equipment rules
- Talents
- Spellbooks
- Character database records
- Group systems
- Quest state
- Player packets
- Client visibility rules

A creature-based companion can still have:

- Player-race models
- Class-themed abilities
- Equipment visuals
- Role-based AI
- Levels and stat scaling
- A name
- Persistent configuration

That gives the player the experience of choosing a race, class, and role without requiring the companion to be a real logged-in character.

## How we should phase it

For the first working version:

- One fixed humanoid appearance
- One fixed melee behavior
- No combat initially
- Summon, follow, dismiss, cleanup

Then:

### Milestone 0.2 — Role framework

Add the internal role enum even before all roles work:

```cpp
enum class CompAInionRole
{
    Tank,
    Healer,
    Damage
};
```

Implement DPS first because it is the simplest combat loop.

### Milestone 0.3 — Three roles

Add:

- Basic tank threat behavior
- Basic healer target evaluation
- Basic DPS target assistance

### Milestone 0.4 — Class profiles

Create data-driven profiles such as:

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

Each profile defines spells, distance, armor style, resource assumptions, and AI priorities.

### Milestone 0.5 — Race and appearance

Race should primarily affect:

- Display model
- Voice/text personality
- Starting appearance
- Allowed class combinations
- Potential racial abilities later

Race should not require separate AI implementations.

## What Codex should account for now

Do not interrupt the inspection run. When Codex returns, we should amend the implementation plan so milestone 0.1 remains simple but does not block this future structure.

Specifically, the design should leave room for:

- `CompAInionRole`
- `CompAInionClass`
- `CompAInionRace`
- A per-owner companion profile
- Role-specific AI strategies
- Server-side race/class/role validation
- A future selection interface
- A future character-database persistence table

The first follower does not need all of that working, but the naming and ownership architecture should not assume that every CompAInion is permanently the same creature entry or the same melee archetype.

## User

or maybe even another character creation screen for the follower, is that possible?

## User

how about an addon that changes the look of the character screen? can we make a section for followers?

## Assistant

Yes, with one important distinction:

## Actual login character-selection screen

A normal `Interface/AddOns` addon **cannot modify the screen shown before entering the world**. Third-party addons load only after a character begins entering the game. The login and character-selection interface is a separate Lua environment called **GlueXML**. citeturn537803search0turn537803search2

For WotLK 3.3.5a, the actual character-selection layout and behavior are defined by files such as `Interface/GlueXML/CharacterSelect.lua` and its XML counterpart. Extracted Blizzard interface code confirms that this is a separate client interface subsystem. citeturn534751search1turn534751search7

Therefore, putting a real **Followers** section on that screen would require a **custom client patch**, not merely an addon.

It could visually add:

- Characters
- Followers
- A follower portrait/model
- Race, class, and role
- Companion name
- Summon status

However, the pre-login GlueXML environment does not naturally have access to our custom follower database. Making the tab display live, server-authoritative follower records would probably require custom client/server protocol work. That is substantially more invasive than the companion module itself. This is an engineering inference from the separate GlueXML environment and its character-selection code path. citeturn537803search0turn534751search1

## Better design: an in-game companion-creation screen

We can create a normal WotLK addon that opens **after entering the world** and deliberately resembles the character-creation screen.

It could be nearly full-screen:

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

Then the addon could provide a permanent **CompAInions** panel containing follower slots:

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

The server module would remain authoritative for:

- Ownership
- Allowed race/class combinations
- Role selection
- Companion name
- Appearance values
- Level and statistics
- Spawn/despawn state
- Combat behavior
- Persistence

The addon would only present the interface and send validated requests to `mod-compainion`.

## Recommended architecture

We should eventually build three connected layers:

1. **`mod-compainion`**  
   Creates, owns, saves, and controls followers.

2. **`CompAInion` addon**  
   Provides the follower list, creation interface, commands, status, and behavior controls.

3. **Optional GlueXML patch much later**  
   Adds a Followers button to the true character-selection screen, primarily as a visual entry point.

For now, the full-screen in-game creation interface is the stronger design. It can look like a second character-creation screen without forcing us to modify login protocols or make the shared client dependent on fragile GlueXML changes.

The current Codex inspection should continue unchanged. When it returns, we should add a design requirement that a companion profile must eventually support:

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

Milestone 0.1 can still use one fixed test follower, but its ownership and storage design should not prevent the later follower-creation screen.

## User

I like it. mod now, addon later, gluexml after

## Assistant

Agreed. The architecture is now fixed:

1. **`mod-compainion` first**  
   Server-authoritative follower creation, ownership, movement, roles, combat behavior, and persistence.

2. **`CompAInion` addon second**  
   In-game follower creation screen, companion roster, summon controls, role settings, appearance, and status.

3. **GlueXML integration last**  
   Optional Followers section on the actual character-selection interface after the server module and addon are stable.

For the current Codex run, we should keep milestone 0.1 narrow: summon, follow, dismiss, ownership, and cleanup. Race, class, role, and appearance should be accommodated by the design but not implemented until the base follower works.

Send me Codex’s inspection response when it finishes.

## User

so is codex researching what is actually possible to control the companion?

## Assistant

Yes. That inspection prompt specifically tells Codex to determine what the **pinned AzerothCore commit actually allows us to control**, rather than designing from assumptions.

It is examining:

- How to summon a `Creature` or `TempSummon` for a player.
- How to associate the follower with its owning character.
- How custom `CreatureAI` can control behavior and lifecycle.
- How to make it follow through `MotionMaster` or the correct API for this commit.
- How to stop, stay, resume, and safely unsummon it.
- How to remove it when the owner logs out.
- How to prevent multiple duplicate followers.
- How to handle death, invalid references, map changes, and failed pathfinding safely.
- Whether the prototype needs its own `creature_template` SQL entry.
- Which existing local modules demonstrate the correct hooks and conventions.

It is **not yet implementing or testing the follower**. This first run is mapping the available control surface and proposing the safest design.

When Codex returns, its answer should tell us whether we can reliably control:

- Movement
- Target selection
- Combat participation
- Threat
- Spell casting
- Following distance
- Teleport recovery
- Death and respawning
- Ownership
- Persistence

Then we authorize the smallest implementation based on the APIs it actually found.

## User

so much more efficient then our first run

## Assistant

Yes. The first attempt was largely speculative—we were trying to design behavior without continuously validating it against the exact AzerothCore source and compiler.

This time:

- Codex is reading the pinned core APIs directly.
- It can inspect working local module examples.
- It can make the changes inside the correct repository.
- It can compile immediately and correct API mismatches.
- We are separating the project into small, testable milestones.
- The addon and GlueXML work are deferred until the server-side follower is proven.

That should eliminate most of the guesswork that stalled the original attempt.

## User

I would like to consider the idea of putting a small LLM behind the companion for reasoning. I'm not sure what a 3B model running with a server and a client on a steam deck would do, but it would be interesting to see if we could get a companion that actually reasons

## Assistant

Yes. A small local LLM could give the CompAInion **deliberative behavior**, provided we do not make it responsible for frame-by-frame game mechanics.

## Correct division of responsibility

The companion should have two “brains”:

### Deterministic game AI

`mod-compainion` remains responsible for:

- Following and pathfinding
- Threat and target validation
- Healing thresholds
- Spell cooldowns
- Attack timing
- Staying within legal range
- Owner protection
- Death, dismissal, and cleanup
- Rejecting unsafe or impossible actions

### LLM reasoning layer

A separate local process could handle:

- Conversation and personality
- Remembering recent adventures
- Commenting on locations, quests, enemies, and loot
- Choosing between approved high-level goals
- Suggesting when to rest, retreat, heal, or change tactics
- Expressing preferences
- Deciding how to respond to the player
- Longer-term relationship development

The important rule is:

> The LLM may propose intentions; the server module decides whether and how they are executed.

For example, the LLM could return:

```json
{
  "intent": "PROTECT_OWNER",
  "stance": "DEFENSIVE",
  "target_priority": "ENEMY_ATTACKING_OWNER",
  "dialogue": "Stay behind me. I'll hold their attention."
}
```

The module would validate those fields against a strict whitelist. It would not allow the model to issue raw AzerothCore commands, creature IDs, SQL, arbitrary spell casts, or movement coordinates.

`llama.cpp` is well suited to this experiment because it supports low-bit quantization, Vulkan, CPU/GPU hybrid inference, a local HTTP server, and grammar-constrained output such as structured JSON. citeturn521190view0

## What a 3B model could realistically do

A competent 3B-class instruct model should be adequate for:

- Short contextual dialogue
- Personality consistency
- Selecting from several tactical options
- Summarizing recent events
- Reacting to player instructions
- Maintaining compact memories
- Basic planning over a constrained set of actions

It should not be trusted for:

- Real-time healing calculations
- Millisecond combat reactions
- Pathfinding
- Reliable threat assessment without structured data
- Knowing the full WoW database from memory
- Inventing arbitrary plans and executing them directly

It can “reason,” but only over the information and choices we provide. A 3B model will also hallucinate, misunderstand state, or produce inconsistent decisions occasionally. The deterministic layer makes those failures harmless.

## Steam Deck feasibility

Your Steam Deck OLED has a four-core/eight-thread Zen 2 CPU, an eight-CU RDNA 2 integrated GPU, and 16 GB of unified memory. The APU operates within a relatively constrained power envelope, so the game client, AzerothCore, database, and LLM would all compete for the same CPU, memory, and thermal budget. citeturn519928search5

A quantized 3B model would roughly require:

- Approximately **1.5–2.2 GB** for quantized weights
- Approximately **2.5–4 GB total working memory**, depending on context length, cache format, and runtime settings

Those are planning estimates, not measured Steam Deck results.

Running:

- One Vanilla worldserver
- The shared authserver
- MariaDB
- The WotLK client through Proton
- A carefully limited 1B–3B model

is plausible.

Running the model while all five worldservers are active would be impractical based on your earlier measurements of roughly 1.3–1.5 GB per worldserver.

## CPU versus GPU

There are two likely approaches:

### CPU inference

Advantages:

- Does not contend directly with WoW rendering
- Simpler initial setup
- Predictable compatibility

Disadvantages:

- Uses the same four CPU cores needed by AzerothCore and Proton
- May cause server tick or client responsiveness issues during generation

We would cap inference to perhaps two or three threads and generate only during infrequent events.

### Vulkan GPU offload

`llama.cpp` supports Vulkan and partial CPU/GPU offloading. citeturn521190view0

Advantages:

- Potentially faster generation
- Reduces CPU inference load

Disadvantages:

- WoW and the model share the Steam Deck GPU
- Both share unified memory bandwidth
- Generation could cause frame-time spikes

We would need to benchmark both rather than assume GPU offload is superior.

## Event-driven reasoning

The model should not run continuously. It should wake only for meaningful events:

- The player talks to the CompAInion
- A quest is accepted or completed
- The party enters a new zone
- Combat ends
- The owner nearly dies
- A boss is encountered
- Valuable loot drops
- The player changes the companion’s role
- Several minutes have passed without interaction

During normal combat, the deterministic AI continues operating without waiting for the LLM.

This prevents an inference delay from freezing the companion or blocking the worldserver.

## Proposed architecture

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

The LLM must run **outside the worldserver process**. If the model crashes, stalls, unloads, or exceeds its response deadline, the companion simply continues using deterministic behavior.

## Development sequence

The present Codex work remains unchanged:

1. Get one deterministic follower working.
2. Add role-based deterministic combat.
3. Add race, class, identity, and persistence.
4. Build the in-game addon.
5. Create a standalone `compainion-brain` service.
6. Connect dialogue only.
7. Add contextual memories.
8. Permit constrained high-level decisions.
9. Benchmark 1B and 3B models while the server and client are running.
10. Consider GlueXML integration last.

We should leave a clean future interface in `mod-compainion`, but we should **not add model integration to milestone 0.1**. The first LLM experiment should be conversational only; it should observe the game and speak without controlling anything. Once that is stable, we can gradually authorize specific structured intentions.

## User

I was thinking it could be my first prototype of compAInion integration, it could help with walkthroughs etc.

## Assistant

Yes. This is probably the strongest first **real compAInion prototype** because WoW provides a bounded environment with observable state, known rules, repeatable tasks, and clear measures of whether the assistant is useful.

The follower would not merely be an NPC with generated dialogue. It could become an **in-world interface to a game-aware reasoning system**.

## What it could eventually do

The CompAInion could observe structured game context such as:

- Current zone and coordinates
- Active quests and objectives
- Targeted NPC or enemy
- Party composition
- Player health, level, class, and inventory state
- Nearby creatures and interactable objects
- Recent deaths or failed encounters
- Dungeon or quest progression
- The player’s stated goal

It could then help with questions like:

- “Where do I go next?”
- “What am I missing for this quest?”
- “Which quest should we finish first?”
- “Can I solo this?”
- “What should I bring into this dungeon?”
- “Why didn’t that objective update?”
- “What abilities should I use here?”
- “Walk me through this quest chain.”
- “Remind me what we were doing yesterday.”

The answer could appear as companion dialogue in chat at first:

> “The next objective is northwest of Crossroads. We still need four Plainstrider Beaks, and the nearest eligible mobs are along the road.”

Later, the addon could add:

- A walkthrough panel
- Highlighted current objective
- Step-by-step instructions
- Map markers
- Suggested inventory items
- Progress summaries
- A conversation window
- “Explain this quest” and “What next?” buttons

## The system needs three kinds of intelligence

### 1. Live game awareness

The module and addon collect authoritative state from the server and client.

The LLM should not guess which quest is active or whether an objective is complete. It should receive structured facts:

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

### 2. Grounded walkthrough knowledge

A 3B model will not reliably know every WotLK quest, dungeon, item, coordinate, prerequisite, or server customization from its weights.

It needs retrieval from an authoritative knowledge base containing:

- AzerothCore world database data
- Quest chains and prerequisites
- NPC and creature locations
- Item sources
- Dungeon mechanics
- Class guidance
- Curated walkthroughs
- Realm-specific changes
- Notes learned from previous player sessions

The model reasons over retrieved information instead of inventing an answer.

### 3. Personal continuity

This is where it becomes a true compAInion rather than a generic guide.

It could remember:

- What the player was working on
- Preferred level of guidance
- Whether spoilers are allowed
- Frequent mistakes
- Favorite zones or playstyles
- Which quests were skipped
- Whether the player prefers exploration or direct coordinates
- Past conversations and decisions

For example:

> “Last time, you decided to postpone Wailing Caverns until level 18. We can continue the Barrens quest chain or head to Stonetalon now.”

## Why WoW is an excellent prototype

It tests nearly every major compAInion capability in a controlled domain:

| Capability | WoW prototype |
|---|---|
| Context awareness | Character, quest, target, zone, inventory |
| Retrieval | Quest and world database |
| Reasoning | Select useful next actions |
| Memory | Track player goals and history |
| Personality | Express guidance through the follower |
| Tool use | Query server data and addon state |
| Governance | Server validates all actions |
| Continuity | Companion persists across sessions |
| Evaluation | Determine whether advice was correct |

It also gives us a clean separation between **advice** and **authority**. The model can explain and recommend, while AzerothCore controls the actual world.

## Recommended prototype progression

The current deterministic module remains the foundation:

1. Summon, follow, dismiss, and cleanup.
2. Give the follower a persistent identity.
3. Let it observe player and quest events.
4. Emit simple deterministic comments.
5. Connect an external LLM for conversation only.
6. Add retrieval from quest and world data.
7. Add walkthrough reasoning.
8. Add compact long-term player memory.
9. Build the addon interface around those capabilities.
10. Carefully authorize selected high-level companion decisions.

The first genuinely useful LLM milestone could be:

> The player asks the companion about the currently tracked quest, and the companion returns a grounded next-step explanation using live quest progress and retrieved AzerothCore data.

That would be a real vertical slice of compAInion: context, retrieval, reasoning, personality, memory potential, and human-controlled assistance—all operating inside a game you already manage.

## User

right, I could say something like "I want to hunt the Time Lost Proto Drake" or "I'd like to find the best place to grind for exp till we hit 15, change over to a new zone till we hit 20, etc"

## Assistant

Exactly. That moves the CompAInion from a reactive guide into a **goal-driven planning agent**.

You give it an objective in ordinary language:

> “I want to hunt the Time-Lost Proto-Drake.”

The system translates that into a structured goal:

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

Then it builds and maintains a plan:

- Verify prerequisites.
- Retrieve the exact creature and spawn data used by our realm.
- Identify patrol routes and observation points.
- Determine whether the player can reach the area.
- Track the current search route.
- Record locations already checked.
- Warn about competing threats.
- Suggest breaks or route changes.
- Resume the hunt during a later session.

Because we control the server, it could eventually be more accurate than a generic online walkthrough. It can use the **actual AzerothCore database and realm configuration**, rather than assuming the private realm perfectly matches retail behavior.

For leveling, you could say:

> “Find the best place to grind until we reach 15, then move somewhere else until 20.”

The CompAInion could evaluate:

- Current level and experience
- Class and combat role
- Companion role
- Equipped gear
- Mob levels
- Mob density and respawn rates
- Travel time
- Nearby vendors and repair access
- Death risk
- Rested experience
- Available quests
- Whether you prefer pure grinding or quest-assisted grinding

It might return:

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

The important part is that this would not be a static guide. The plan could adapt:

- “These enemies are taking too long to kill.”
- “Your bags are nearly full.”
- “We have died twice in this area.”
- “You gained a weapon upgrade, so the higher-level route is now efficient.”
- “This spawn area is crowded; I recommend moving east.”
- “You reached level 15. Our next stage is ready.”

## Core compAInion loop

The prototype would demonstrate the broader system clearly:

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

The LLM handles interpretation, explanation, and planning. Deterministic tools provide factual information:

- `GetPlayerState`
- `GetQuestProgress`
- `FindCreatureSpawns`
- `FindLevelingAreas`
- `EstimateTravelRoute`
- `InspectInventory`
- `CalculateExperienceProgress`
- `SaveCurrentGoal`
- `UpdatePlanCheckpoint`

That is the right first prototype for compAInion integration: not merely an NPC that talks, but an assistant that understands **what you are trying to accomplish**, develops a plan, accompanies you while executing it, and adjusts when the situation changes.

## User

my goal with the level grinding is because if a player is not very experienced, they'll go into an area that is more difficult to kill things and struggle while a more experienced player may go to a lower level area where the exp per hour is better and grind through at a faster pace, but a less experienced player will stay in a zone too long and the exp dropps off

## Assistant

Exactly. The objective is not “send the player to mobs near their level.” It is:

> **Keep the player in the highest sustainable experience-per-hour range for their actual ability and current character.**

That makes the CompAInion an adaptive leveling coach rather than a static walkthrough.

## What it should measure

The server can observe the real variables that determine leveling efficiency:

- Average kill time
- Time spent recovering health or mana
- Death frequency
- Travel time between targets
- Mob density and respawn delay
- Experience gained per kill
- Looting and inventory downtime
- Gear quality
- Player class and build
- Companion role
- Whether enemies require careful pulling
- How often multiple mobs are accidentally engaged

A more experienced player may efficiently kill orange or yellow enemies. A newer player may gain more experience per hour by rapidly killing green enemies with almost no downtime.

The CompAInion should recommend based on observed performance, not theoretical capability.

## The central metric

Conceptually:

```text
Effective XP/hour =
    experience earned
    ÷
    total active time
```

Total active time includes more than combat:

```text
combat
+ recovery
+ corpse runs
+ travel between targets
+ waiting for respawns
+ vendoring
+ failed pulls
```

A level 17 mob might award more experience than a level 14 mob, but it may still be worse when it takes three times as long to kill and forces the player to recover afterward.

## Detecting when the player should move

The CompAInion could maintain a rolling performance window and notice:

- XP per kill is dropping as enemies turn green or gray.
- Kill speed is high, but the area no longer awards enough XP.
- Mob density is insufficient.
- The player spends too much time traveling between enemies.
- Deaths are reducing actual progress.
- A nearby area has a better estimated XP/hour.
- The player has improved enough to advance to a harder route.
- The player is struggling and should temporarily step down.

It could say:

> “These enemies are still easy, but our experience rate has fallen by about 20% since level 14. We should move to the next area.”

Or:

> “The higher-level camp gives more experience per kill, but our deaths and recovery time are making it slower overall. The eastern route should level us faster.”

## It should learn the player

The system should gradually develop a performance profile:

```text
Pull control: developing
Average reaction speed: moderate
Preferred risk: low
Downtime tolerance: low
Multi-enemy performance: poor
Single-target performance: strong
Navigation confidence: developing
```

This profile should not be judgmental or permanent. It is simply operational context used to select better routes.

As the player improves, recommendations change automatically.

## Deterministic data plus LLM explanation

The LLM should not calculate leveling efficiency from intuition alone.

A deterministic subsystem should calculate:

- Recent XP/hour
- Kill duration
- Recovery percentage
- Death cost
- Candidate-zone estimates
- Level-range suitability
- Expected travel cost

The LLM then interprets those results and explains the recommendation naturally:

> “We can technically handle the Venture Co. enemies, but each fight is taking too long. The harpies west of here give slightly less experience individually, yet we can defeat them almost twice as quickly. That should get us to level 18 sooner.”

## Adaptive route planning

A request such as:

> “Help me grind efficiently until level 20.”

could become a live plan:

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

The system should not lock in the full route at the beginning. It should reevaluate at each level and after meaningful changes.

This is a strong compAInion use case because it combines live observation, individual adaptation, planning, explanation, and continuity. A guide tells everyone where to level. The CompAInion determines where **this player** will level most effectively.

## User

I think you get it :)


We are creating an original AzerothCore module named mod-compainion for the Vanilla WotLK realm.

Current working repository:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla

Expected pinned commit:
  34a8bd6655c02448d3da6195dcd00647f634dde3

Read-only skeleton source:
  /home/deck/Old-Drive-Import/Additional-Top-Level/Project_repositories/cics_v2/corpora/coding/sources/azerothcore_docs/official/skeleton-module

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

## Assistant

Yes. That inspection prompt is correctly scoped for the **mechanical foundation** and should remain unchanged.

It deliberately avoids mixing in:

- Race/class/role selection
- Combat AI
- Companion persistence
- The addon
- GlueXML
- LLM integration
- Walkthrough and leveling intelligence

Those are now part of the roadmap, but adding them to this first pass would distract Codex from the immediate question: **Can this pinned AzerothCore build reliably create, own, follow, dismiss, and clean up one companion?**

When Codex returns, we will review its findings and ensure the implementation leaves clean extension points for:

- Persistent companion profiles
- Tank/healer/DPS strategies
- Race, class, and appearance
- Structured game-state observation
- Goal and progress tracking
- External CompAInion brain service
- Grounded walkthrough retrieval
- Adaptive XP-per-hour coaching
- The in-game addon
- Optional GlueXML integration

The current prompt is the correct starting point. Paste Codex’s complete inspection response here when it finishes.

## User

wrong paste

## User

I think it should be called blAIne-compAInion fyi

## Assistant

Use **`blAIne-compAInion`** as the product and in-game name.

For technical stability, I recommend this naming split:

- Module directory: `modules/mod-compainion`
- Loader: `Addmod_compainionScripts()`
- Configuration namespace: `CompAInion.*`
- User-facing name: `blAIne-compAInion`
- Future addon: `blAIne-compAInion`
- Future GlueXML section: `blAIne-compAInion`

That preserves AzerothCore’s clean module conventions while branding the actual system correctly.

Add this correction to the Codex implementation prompt:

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

## User

ok, sorry for the interruption. lets go ahead and review what the last codex output was and how to implement what we've been discussing with the next codex move

## Assistant

## Review of the Codex inspection

The inspection was strong. Codex did what we needed: it validated the design against the exact pinned AzerothCore source rather than relying on generic module assumptions.

It confirmed:

- The repository is at the correct commit, but currently on a **detached HEAD**.
- `modules/mod-compainion` does not exist.
- The existing `replaced-modules/` directory is untracked and must remain untouched.
- The module loader must be exactly `Addmod_compainionScripts()`.
- A player-summoned `TempSummon` can retain the player’s summoner GUID, receive an owner GUID, inherit faction, and use the current `MoveFollow()` API.
- Logout cleanup should use `OnPlayerBeforeLogout`.
- Map-changing teleports should dismiss the prototype rather than attempt cross-map transfer.
- The safest runtime registry stores only owner and follower GUIDs—not persistent raw pointers.
- The skeleton’s sample SQL must not be copied because its string ID collides with an existing core record.
- Milestone 0.1 needs a dedicated `creature_template` and world SQL, but no character or authentication tables. fileciteturn4file0

The core design is approved.

## Adjustments before implementation

Four changes should be incorporated into the implementation pass:

1. **Create a development branch first.**  
   We should not develop on detached HEAD.

2. **Use the finalized branding.**  
   The product and visible creature name are exactly `blAIne-compAInion`; the technical module remains `mod-compainion`.

3. **Future-proof without implementing future features.**  
   The internal manager should have clean boundaries for later profiles, roles, race/class selection, game-state observation, and an external reasoning service. It should not add unused role enums, persistence tables, LLM calls, or addon protocol code yet.

4. **Do not install SQL or restart the realm during this pass.**  
   Codex should create and compile the module. Database backup, SQL installation, image promotion, and live testing will be a separate controlled operation.

Paste this into the existing Codex session:

:::writing{variant="document" id="48317"}
Implement milestone 0.1 of the original AzerothCore module now.

You have already completed the read-only inspection. Use the APIs and signatures found at the pinned AzerothCore commit. Do not repeat broad exploratory research unless implementation exposes a specific uncertainty.

Repository:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla

Required starting commit:
  34a8bd6655c02448d3da6195dcd00647f634dde3

Read-only skeleton:
  /home/deck/Old-Drive-Import/Additional-Top-Level/Project_repositories/cics_v2/corpora/coding/sources/azerothcore_docs/official/skeleton-module

Technical module location:
  modules/mod-compainion

Technical module slug:
  mod-compainion

Exact user-facing product name:
  blAIne-compAInion

MILESTONE OBJECTIVE

Implement one owner-bound, harmless humanoid follower that:

- can be summoned by a normal player;
- recognizes and records that player as its owner;
- follows the owner;
- rejects duplicate active followers for the same owner;
- can be dismissed;
- is removed safely when it dies;
- is removed safely when the owner logs out;
- is removed before a map-changing teleport;
- leaves no persistent follower after a worldserver restart.

This milestone has no combat, healing, tanking, equipment, leveling, race selection, class selection, appearance selection, character persistence, addon protocol, GlueXML work, LLM integration, walkthrough logic, or autonomous planning.

PRECONDITIONS AND GIT SAFETY

1. Verify that HEAD is still:
   34a8bd6655c02448d3da6195dcd00647f634dde3

2. Verify that the only existing untracked repository item is replaced-modules/ and that there are no tracked modifications.

3. Leave replaced-modules/ completely untouched. Do not inspect, move, stage, delete, rename, or modify it.

4. The repository is currently detached. Create and switch to:
   feature/mod-compainion-v0.1

5. If that branch already exists:
   - switch to it only if it is safely based on the required pinned commit;
   - if it contains divergent work, stop without modifying files and report the conflict.

6. Do not commit or push during this pass.

MODULE CREATION

Copy the external skeleton into modules/mod-compainion without modifying the external source.

Preserve reusable skeleton material where appropriate, but remove all example behavior and all skeleton-specific identifiers.

The skeleton SQL file using acore_string ID 35410 must not be copied into the completed module because that ID already belongs to the core.

Expected module contents should remain compact:

- LICENSE
- README.md
- include.sh
- apps/ci/ci-codestyle.sh
- conf/mod_compainion.conf.dist
- src/mod_compainion_loader.cpp
- src/CompAInion.cpp
- data/sql/db-world/base/mod_compainion_001.sql

Remove unused copied .gitkeep files and empty auth/character SQL directories.

No tracked source file outside modules/mod-compainion may be modified.

NAMING

Use these exact technical names:

- Module directory: mod-compainion
- Loader entry point: Addmod_compainionScripts()
- Main registration function: AddCompAInionScripts()
- Configuration namespace: CompAInion
- AI script binding: npc_compainion_follower

Use this exact player-visible branding:

- blAIne-compAInion

Use blAIne-compAInion in:

- the creature name;
- player-facing command responses;
- README title and descriptions;
- configuration comments and descriptions.

Do not change the technical module slug to match the branding.

IMPLEMENTATION DESIGN

Use an internal CompAInion manager or equivalent cohesive service responsible for:

- owner GUID to follower GUID association;
- summon validation;
- summon creation;
- duplicate detection;
- stale-record cleanup;
- dismiss operations;
- lifecycle cleanup.

The implementation may contain a smaller internal registry, but summon and lifecycle operations should not be scattered across unrelated script classes.

Store only ObjectGuid values across callbacks.

Never persist or cache Player*, Creature*, TempSummon*, Unit*, Map*, or other world-object pointers across callbacks.

Use a mutex or the exact safe synchronization mechanism appropriate to this pinned threaded-map implementation.

Resolve GUIDs against the current map before operating on an object.

Use the pinned APIs identified during inspection:

- Player/WorldObject SummonCreature
- TEMPSUMMON_MANUAL_DESPAWN
- TempSummon summoner GUID
- SetOwnerGUID
- owner faction inheritance
- REACT_PASSIVE
- SetImmuneToAll or the exact inspected equivalent
- non-attackable and pacified flags
- MotionMaster::MoveFollow
- PET_FOLLOW_DIST
- MINI_PET_FOLLOW_ANGLE
- MOTION_SLOT_CONTROLLED
- TempSummon::UnSummon or the exact safe inspected equivalent

Use NullCreatureAI unless compilation or exact lifecycle requirements demonstrate that another inspected base is necessary.

The follower must be visible to nearby players under ordinary creature visibility rules. Do not enable owner-only visibility unless required by an exact API constraint, and explain any such constraint.

Place the follower beside the owner using a safe nearby-position API rather than directly overlapping the player.

LIFECYCLE

Implement idempotent cleanup for:

- explicit dismiss;
- follower death;
- creature removal from the world;
- OnPlayerBeforeLogout;
- map-changing teleport;
- invalid or missing owner;
- stale registry records.

Do not attempt cross-map follower transfer in milestone 0.1.

If the owner remains on the same map and the follower is valid, it should continue following normally.

CONFIGURATION

Implement only:

  CompAInion.Enable = 1

Use the exact configuration pattern supported by the pinned core and the inspected local module example.

Configuration loading should be reload-safe if the current hook system supports it cleanly.

When disabled:

- new summons must be rejected with a clear player-facing response;
- existing followers should be safely dismissed on configuration reload if this can be implemented without broad global scans or unsafe object access;
- otherwise document the exact limitation.

Do not add configurable entry IDs, models, follow distances, roles, classes, races, spells, or LLM settings yet.

COMMANDS

Implement:

- .compainion
- .compainion summon
- .compainion dismiss

The parent command should display concise usage help.

Commands must:

- be available to ordinary players;
- be unavailable from the server console;
- validate that the invoking player exists and is in-world;
- return clear blAIne-compAInion-branded responses;
- avoid exposing internal GUIDs or implementation details to players.

Do not add status, debug, GM, combat, addon, or AI commands during this milestone.

DATABASE SQL

Use a dedicated world-database creature template.

Preferred provisional entry:
  900000

Before finalizing that entry:

1. Check the repository SQL and installed module SQL again.
2. If the running Vanilla database container already exists and is running, perform a read-only collision check against its acore_world tables without starting, stopping, or modifying the container.
3. Use /home/deck/bin/docker rather than an unqualified docker command.
4. Do not expose or print database passwords.
5. If live database access is unavailable, retain 900000 provisionally and state clearly that live collision validation remains required before installation.
6. If 900000 is occupied, select an unused entry in 900000–900099 and document the choice.
7. Never delete, replace, or update an unrelated existing row.

Use the locally verified client display ID 6074 unless a more exact source-level validation shows it is unsuitable.

Create only the SQL required for:

- the dedicated creature_template;
- its creature_template_model relationship;
- command-table help or permission rows only if the exact inspected command system requires them.

Do not add auth or character SQL.

Do not reuse or delete acore_string ID 35410.

Make SQL rerun behavior explicit and safe. It must never silently overwrite an unrelated row.

FUTURE ARCHITECTURE

The README should document—but the code must not yet implement—the intended progression:

1. Persistent companion identity
2. Tank, healer, and DPS behavior profiles
3. Race, class, gender, and appearance selection
4. In-game blAIne-compAInion addon
5. Structured game-state observation
6. Grounded walkthrough and leveling guidance
7. External local reasoning service
8. Goal planning and adaptive XP-per-hour coaching
9. Optional GlueXML integration

Keep the current implementation extensible through clear manager and lifecycle boundaries.

Do not create unused enums, empty persistence abstractions, speculative networking code, placeholder LLM classes, addon messages, or dead scaffolding.

VALIDATION

After implementation:

1. Run the module codestyle script.
2. Run git diff --check.
3. Verify no skeleton identifiers remain except legitimate references in historical/license text.
4. Verify no tracked file outside modules/mod-compainion changed.
5. Verify replaced-modules/ remains untouched and untracked.
6. Reconfigure as needed so the new module is discovered.
7. Compile the worldserver against the pinned core.
8. Never exceed two parallel compilation jobs on this machine.
9. If compilation fails, repair only the module implementation and repeat until it compiles or a concrete pinned-core blocker is identified.
10. Do not apply SQL.
11. Do not start, stop, restart, rebuild, or modify Docker services or realm runtime state.
12. Do not install configuration into the active runtime.
13. Do not commit or push.

FINAL REPORT

Return:

- branch and HEAD;
- exact files created;
- concise architecture summary;
- selected creature entry and collision-check result;
- whether command-table SQL was actually necessary;
- codestyle result;
- git diff --check result;
- compile command used;
- compile result;
- warnings or unresolved risks;
- concise git status;
- confirmation that no files outside modules/mod-compainion changed;
- confirmation that no database, Docker, runtime, or external-skeleton changes occurred.

Include a concise diff summary, but do not dump complete source files unless explaining a failure.

End with:

READY FOR REALM INTEGRATION REVIEW
:::

This pass should produce a compiled, reviewable module without touching the working Vanilla database or runtime. Paste Codex’s completion report here before any database installation or server restart.

## User

I don't think any servers are running at the moment

## Assistant

That is fine. We should treat **all realms as stopped** and not have Codex start anything.

The implementation prompt already says:

- Do not start, stop, or restart Docker services.
- Only check the live database if the existing Vanilla container is already running.
- Otherwise keep creature entry `900000` provisional and report that live collision validation remains pending.

So Codex should simply skip the container/database check and continue with:

- Module creation
- C++ implementation
- Static SQL creation
- Codestyle validation
- Compilation

The database collision check and SQL installation will happen later during the controlled Vanilla realm integration step.

## User

here is an idea. is it possible to make custom wepons/looks? maybe create specific quest-lines that lead to unique items. can we create heirloom items and choose the perks?

## Assistant

Yes. We can create **custom weapons, custom quest chains, heirloom-style scaling items, and selectable perks**. This could become a major part of `blAIne-compAInion`.

## Custom weapons and appearances

There are two levels of customization.

### Reuse an existing WoW weapon model

This is the easier path. We create a new item with its own:

- Name
- Quality
- Damage
- Speed
- Stats
- Required class/race
- Bind behavior
- Description
- On-equip effect
- Chance-on-hit effect
- Use ability

AzerothCore’s `item_template` supports a display ID, ten stat slots, scaling fields, and up to five triggered spells per item. citeturn358794view0turn358794view2

The weapon can look like an existing sword, axe, staff, bow, or other item while having completely different properties.

### Create an entirely new weapon appearance

We can also make a genuinely original model, texture, and icon. That requires client-side work:

- Custom model and texture assets
- `Item.dbc` or related DBC entries
- Item display information
- Custom icon
- An MPQ client patch

Every player using the realm would need that patch installed. AzerothCore community documentation for custom 3.3.5a items uses an `item_template` entry, an `Item.dbc` update, and an MPQ patch distributed to every client. citeturn821454view2

That fits our roadmap because the shared client launcher can eventually apply the correct `blAIne-compAInion` client profile automatically.

## Custom quest lines

We can create complete original quest chains containing:

- Custom NPC quest givers
- Dialogue
- Kill objectives
- Collection objectives
- Exploration objectives
- Escort or scripted encounters
- Prerequisite quests
- Branching reward choices
- Class-, race-, level-, or companion-role restrictions
- Custom item rewards

AzerothCore supports chained quests, reward items, choice rewards, required NPCs or objects, required items, quest text, and scripted objectives through its world database and server scripts. citeturn821454view1turn486774search11turn486774search36

Most quest text and mechanics can be server-side. A client patch becomes necessary when the quest introduces genuinely new item art, icons, models, spells, or interface assets.

## Custom heirloom items

WotLK already has the mechanical foundation for heirloom-style items. `item_template` contains `ScalingStatDistribution` and `ScalingStatValue`, specifically intended for stats that grow with the player’s level. It also supports bind-to-account behavior. citeturn358794view2

We could create items such as:

- **Blade of the CompAInion**
- **CompAInion’s Bulwark**
- **Staff of Shared Purpose**
- **Legacy Bow of the Pathfinder**
- **The blAIne-compAInion Keystone**

They could scale from a low level through level 80.

## Choosing perks

Yes, although there is an important implementation detail.

An item template normally has the same stats and effects for everyone. Therefore, the cleanest way to support a permanent perk choice is to create separate item variants:

```text
Blade of the CompAInion — Guardian
Blade of the CompAInion — Restoration
Blade of the CompAInion — Assault
```

Each variant can have different:

- Scaling stats
- Proc effects
- On-equip effects
- Sockets
- Damage profile
- Armor
- Spell power
- Threat or defensive behavior
- Visual appearance

Item templates can define fixed stats and up to five spell effects triggered on use, on equip, or on hit. citeturn358794view0turn358794view2

For more advanced customization, we could instead use:

- Permanent enchantments
- Socket choices
- A scripted item that records the chosen path
- An upgrade NPC that exchanges one version for another
- Companion-specific talent data
- Custom spells and a client patch

Separate item variants are the safest first implementation because the result is visible, deterministic, and easy to balance.

## A strong CompAInion quest concept

The player could receive a companion-linked heirloom through a progression chain.

### Stage 1 — The Bond

The player successfully creates and summons their companion.

Reward:

> **Unfinished CompAInion Armament**

It has minimal stats and a plain appearance.

### Stage 2 — Choose a purpose

The player chooses the companion’s role:

- Guardian — tank
- Mend — healer
- Assault — DPS

The armament transforms into the matching heirloom variant.

### Stage 3 — Prove the role

The quest objectives depend on the selection:

- Guardian: survive or protect someone during an encounter
- Healer: keep an NPC or party member alive
- DPS: defeat a target within a controlled time limit

### Stage 4 — Choose a perk

For example:

**Guardian**

- Increased stamina
- Defensive proc
- Threat-support effect

**Healer**

- Intellect and spell power
- Mana-restoration proc
- Emergency healing effect

**DPS**

- Strength, agility, or spell power
- Critical strike or haste
- Damage proc

### Stage 5 — Visual evolution

The item’s appearance could evolve after major accomplishments:

- Initial
- Tempered
- Awakened
- Veteran
- Legendary bond

Initially, those stages could reuse existing WoW weapon appearances. Later, the client patch could replace them with unique `blAIne-compAInion` models.

## Best long-term concept

The weapon should not merely be loot. It could be a **physical representation of the relationship between the player and companion**.

Its progression could reflect:

- Time spent together
- Companion role
- Major quests completed
- Saved allies
- Bosses defeated
- Exploration milestones
- Player decisions
- Relationship or trust level

The companion could remember why the player chose a particular path:

> “You chose the Guardian’s Edge because you wanted me to keep others safe. We have done that together ever since.”

This should remain outside milestone 0.1, but it belongs in the roadmap as a later vertical slice:

> **Custom companion quest chain → role selection → scaling heirloom reward → chosen perk path → evolving visual identity.**

That would connect the server module, companion identity, custom content, addon interface, memory system, and eventual client patch into one coherent feature.

## User

my thought was create heirloom items that use existing skins existing effects, but maybe manipulate colors so instead of the agility glow being green we can change the color to red or blue?

## Assistant

Yes. That is much more practical than creating entirely new weapon models.

We can build **custom heirlooms using existing weapon skins and existing effects**, then create color variants such as:

- Agility version — green glow
- Strength version — red glow
- Intellect/healing version — blue glow
- Tank version — gold, white, or icy-blue glow

## What is easy

AzerothCore can create a new heirloom item with an existing weapon `displayid`, custom scaling stats, triggered effects, binding rules, name, and description. The item’s `displayid` controls its base model and icon, while heirloom scaling uses the item template’s scaling-stat fields. citeturn332044view3

We could therefore make:

> **blAIne-compAInion Legacy Blade — Agility**

using an existing sword appearance, heirloom scaling, and a green weapon glow.

Then create parallel red and blue variants with different perk packages.

## Reusing an existing red or blue glow

This is the simplest visual approach.

Weapon enchantments contain an `ItemVisual` reference. That visual leads to an `ItemVisuals` record, which selects up to five effects attached to locations on the weapon; those effects in turn reference client-side visual-effect model files. citeturn332044view0turn686763search2turn686763search5

That means we can inspect the existing 3.3.5a enchant visuals and select:

- an existing green glow;
- an existing red glow;
- an existing blue glow;
- an existing frost, fire, shadow, holy, or arcane-looking effect.

This would reuse Blizzard assets and require much less art work.

The item’s statistics and the glow do not have to match the original enchant. We could assign an existing red visual to our custom Strength heirloom while independently giving the item the stats and perks we choose.

## Recoloring one exact glow

Suppose we like the shape and motion of the green agility effect but want that **same effect in red or blue**.

That is also possible, but it becomes client-patch work.

The effective chain is approximately:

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

`ItemVisualEffects.dbc` points to the visual-effect model asset, while `ItemVisuals.dbc` determines which effects are attached to the weapon. citeturn686763search2turn686763search5

For a true recolor, we would typically:

1. Duplicate the effect asset under a new filename.
2. Duplicate or recolor its texture assets.
3. Add custom `ItemVisualEffects` and `ItemVisuals` records.
4. Add a custom `SpellItemEnchantment` record pointing to the new visual.
5. Package the DBC changes and assets in the realm’s client patch.
6. Apply that enchantment permanently to the heirloom item.

Every player would need the patched client to see the custom color correctly. Without the patch, the server could still know the item exists, but the client would not have the custom visual records or assets.

## We should use permanent hidden enchantments

A clean implementation would make the glow an inherent part of the heirloom rather than forcing the player to enchant it manually.

WotLK item instances have a permanent enchantment slot, and the stored enchantment ID corresponds to a `SpellItemEnchantment.dbc` entry. citeturn332044view4

So our item creation or reward script could:

- award the heirloom;
- apply its role/perk-specific permanent enchantment;
- prevent that visual enchant from being lost during upgrades;
- swap it when the player chooses another evolution path.

For example:

| Heirloom path | Stats | Glow |
|---|---|---|
| Predator | Agility, crit | Green |
| Vanguard | Strength, stamina | Red |
| Sage | Intellect, spell power | Blue |
| Guardian | Stamina, defense | Gold |
| Void | Spell power, haste | Purple |

## Best development path

We should use this progression:

### First visual prototype

Use one existing weapon model and three existing enchant glows. No new visual assets.

This proves:

- Custom heirloom scaling
- Permanent visual enchantment
- Quest reward creation
- Perk variants
- Client display behavior

### Second visual prototype

Take one preferred glow and create a recolored duplicate through the custom client patch.

### Final system

Create families of evolving `blAIne-compAInion` heirlooms where:

- The quest choice determines the stats and perk.
- The item receives a matching colored glow.
- Later milestones upgrade its appearance.
- The player can recognize its role visually without reading the tooltip.

This does not need to alter the current `mod-compainion` v0.1 task. After the follower foundation works, a good Codex assignment would be to **audit the Vanilla client’s existing weapon-enchant visuals and produce a catalog of usable green, red, blue, gold, purple, frost, and fire effects before we edit any client assets**.

## User

ok, I was just wondering if ANYTHING about this idea needs to be integrated in what we're building now or should that just remain a separate project?

## Assistant

Nothing from the heirloom/glow concept needs to enter the current `mod-compainion` v0.1 implementation.

The Codex plan already establishes the right foundation: a cohesive companion manager, owner/follower identity, lifecycle hooks, dedicated SQL, and clean extension boundaries. It explicitly excludes equipment, progression, persistence, and client work from this milestone. fileciteturn0file0

## Recommended separation

Treat it as a **separate component within the same blAIne-compAInion ecosystem**:

### `mod-compainion`

Responsible for:

- Companion ownership
- Summoning and dismissal
- Movement and combat
- Tank/healer/DPS behavior
- Companion identity and progression
- Later communication with the addon and reasoning service

### Companion content package

Responsible for:

- Custom quest chains
- Heirloom item templates
- Scaling statistics
- Perk variants
- Permanent enchant/glow assignment
- Reward and upgrade scripts
- Custom NPCs and dialogue

This might eventually become:

```text
modules/mod-compainion
modules/mod-compainion-content
```

Or the content could initially remain a managed SQL/script package alongside the main module. We should decide that after the follower and persistence systems exist.

### Client visual package

Responsible for:

- Existing-model catalog
- Existing glow selection
- Custom recolored visual effects
- DBC changes
- MPQ assets
- Icons and future custom models

That belongs with the future shared-client profile and should not be compiled into the server module.

## What should be preserved now

Only three architectural ideas matter today:

1. **The companion must eventually have persistent identity.**  
   Quest progress and companion-linked items will need a stable owner/companion relationship.

2. **Future systems must be able to observe companion progression events.**  
   Examples include companion created, role chosen, bond level increased, milestone completed, and item path selected.

3. **The module should not assume the companion is permanently one fixed archetype.**  
   The current fixed harmless humanoid is only a prototype.

The current Codex prompt already says to keep clean manager and lifecycle boundaries without creating speculative enums, APIs, persistence classes, or dead scaffolding. That is exactly correct.

## Current decision

Do **not** interrupt or expand the current Codex implementation.

At most, the README roadmap can mention:

> Companion-linked quests, scaling heirlooms, selectable perk paths, and evolving visual effects.

No item SQL, quest SQL, enchantment code, progression tables, or client files should be added now. The concept remains part of the same product vision, but it should be developed as a later, separately testable workstream.

## User

I'll let you know when that finishes

## Assistant

Understood. Send Codex’s completion report when it finishes, and I’ll review the implementation before any SQL installation or realm integration.

## User

• Implemented milestone 0.1 successfully.

  ## Git state

  - Branch: feature/mod-compainion-v0.1
  - HEAD: 34a8bd6655c02448d3da6195dcd00647f634dde3
  - No commits or pushes performed.
  - Concise status:

  ## feature/mod-compainion-v0.1
  ?? replaced-modules/

  replaced-modules/ remained uninspected, unmodified, and untracked. The parent repository ignores /modules/*, so the new module does not appear in ordinary
  Git status and will require intentional staging in a future pass.

  ## Files created

  - modules/mod-compainion/LICENSE
  - modules/mod-compainion/README.md
  - modules/mod-compainion/include.sh
  - modules/mod-compainion/apps/ci/ci-codestyle.sh
  - modules/mod-compainion/conf/mod_compainion.conf.dist
  - modules/mod-compainion/src/mod_compainion_loader.cpp
  - modules/mod-compainion/src/CompAInion.cpp
  - modules/mod-compainion/data/sql/db-world/base/mod_compainion_001.sql

  Diff summary: eight module files, 587 lines across seven nonempty files, plus the required empty include.sh. No unused .gitkeep, auth SQL, or character
  SQL remained.

  ## Architecture

  - CompAInionMgr owns the mutex-protected owner-GUID-to-follower-GUID registry and centralizes summon, duplicate rejection, stale cleanup, binding,
    dismissal, and lifecycle removal.

  - Only ObjectGuid values persist between callbacks; world-object pointers are resolved against the current map when needed.
  - npc_compainion_follower uses NullCreatureAI, passive reaction, inherited owner faction, full immunity, non-attackable/pacified flags, and controlled-
    slot MoveFollow.

  - The follower uses ordinary creature visibility and spawns at a safe nearby collision position.
  - Player hooks dismiss it before logout and map-changing teleport.
  - Creature removal, death, missing owner, stale records, and explicit dismissal are idempotently handled.
  - Commands are .compainion, .compainion summon, and .compainion dismiss, available to normal in-world players but not the console.
  - CompAInion.Enable is the only configuration key. Reload affects new summons; existing followers are not globally swept and this limitation is
    documented.

  ## Database result

  - Selected provisional creature entry: 900000
  - Display ID: 6074
  - No collision was found in tracked repository SQL or installed module SQL.
  - No running Vanilla database container was available; only the BuildKit container was running. Live collision validation therefore remains required
    before SQL installation.

  - SQL is insert-only and will not overwrite an occupied entry or unrelated command row.
  - No acore_string row is used, including ID 35410.
  - Three command rows were included. C++ registration alone can execute the commands, but this pinned command loader obtains string help/security overrides
    from the world command table and warns when help metadata is absent.

  ## Validation

  - Module codestyle: passed — “Everything looks good.”
  - git diff --check: passed.
  - Skeleton-identifier sweep: passed; none remained.
  - SQL destructive-operation/acore-string sweep: passed.
  - Generated module loader contains and invokes Addmod_compainionScripts().
  - Full worldserver compilation: passed, including final link.
  - No module compiler warnings were emitted.

  Final build command:

  bwrap --ro-bind /home/deck/.local/share/docker/volumes/buildx_buildkit_blaine-ac-baseline-builder0_state/_data/runc-native/snapshots/snapshots/10 / \
    --dev /dev --proc /proc --tmpfs /tmp \
    --bind /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla /azerothcore \
    --chdir /azerothcore \
    /bin/sh -c 'cmake --build var/build/bwrap-obj --target worldserver -j 2'

  No tracked files outside modules/mod-compainion changed. Build validation created only ignored artifacts under var/build; no repository source or
  configuration outside the module was altered.

  No SQL was applied, no configuration was installed, no realm process was run, and no database, Docker service, runtime directory, or external skeleton
  content was modified. Runtime behavior remains intentionally untested until entry collision validation and realm integration are approved.

  # READY FOR REALM INTEGRATION REVIEW

─ Worked for 55m 56s ───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 
 
› Implement {feature}
 
  gpt-5.6-sol high · /run/media/deck/blAIne-476GB-SAM/Az

## Assistant

The implementation report is strong. The module compiled and linked successfully against the pinned core, which confirms the basic API design is viable.

Two issues need attention before realm integration:

- `modules/*` is ignored by the parent repository, so `mod-compainion` is currently **outside normal Git tracking**. We must intentionally force-add it later or adjust repository policy.
- Creature entry `900000` is still provisional because the Vanilla world database was stopped and could not be checked.

Before SQL installation, I want Codex to perform one focused **read-only code review of the actual implementation**. A successful compile does not prove that lifecycle ordering, registry locking, SQL column values, or command behavior are correct at runtime.

Paste this into the same Codex session:

```text
Perform a focused read-only implementation audit of milestone 0.1.

Do not edit, create, delete, format, stage, commit, build, install, or run anything during this pass.

Repository:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla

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

Do not authorize edits yet. Bring back that audit result first.

## Assistant

The audit found **no blocker or high-severity defect**. The compiled module is approved for realm integration. The remaining risks are operational, not architectural:

- Entry `900000`, its model row, and the three command names must be checked against the live Vanilla database before SQL runs.
- `modules/*` is ignored by the core repository, so the module currently has no durable version-control history.
- Long-distance same-map teleports need runtime observation, but they cannot leave a persistent follower because removal clears the registry. fileciteturn4file0

## Next Codex move: preserve the module

Before database or Docker integration, `mod-compainion` should become an independent Git repository inside `modules/mod-compainion`, following the same packaging convention as the existing modules. This creates a recoverable baseline before runtime testing.

Paste this into Codex:

:::writing{variant="document" id="73148"}
Create a durable local version-control checkpoint for the completed mod-compainion milestone 0.1.

Core repository:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla

Module:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/modules/mod-compainion

Core branch:
  feature/mod-compainion-v0.1

Expected core HEAD:
  34a8bd6655c02448d3da6195dcd00647f634dde3

Exact product name:
  blAIne-compAInion

Objective:
Preserve the compiled and audited milestone 0.1 module as an independent local Git repository before realm integration.

Do not modify module source behavior, SQL content, configuration behavior, Docker resources, databases, runtime configuration, or realm processes during this pass.

1. Verify:
   - the core branch and HEAD;
   - the module still contains the eight audited files;
   - the module codestyle still passes;
   - git diff --check still passes for its source files;
   - the parent repository still has no tracked modifications;
   - replaced-modules/ remains untouched and untracked.

2. Inspect how the installed mod-ah-bot-plus directory is version-controlled:
   - determine whether it is an independent Git repository, submodule, or ignored working-tree directory;
   - do not modify mod-ah-bot-plus;
   - report the convention found.

3. Package mod-compainion as an independent Git repository unless the inspected local convention demonstrates a materially better appropriate pattern.

4. If modules/mod-compainion is not already a Git repository:
   - initialize it as one;
   - use branch name main;
   - preserve all existing files exactly;
   - add a module-local .gitignore only if needed for generated files, build artifacts, editor files, or credentials;
   - do not add broad rules that hide module source, SQL, configuration distribution files, documentation, or scripts.

5. Review README.md only for repository metadata:
   - ensure its title uses exactly blAIne-compAInion;
   - ensure it identifies the technical AzerothCore module as mod-compainion;
   - ensure milestone 0.1 scope and the future roadmap are accurately described;
   - do not expand implementation scope or add speculative code.

6. Stage all legitimate module files in the module repository.

7. Before committing, report:
   - staged file list;
   - concise staged diff summary;
   - confirmation that no secrets, passwords, runtime configuration, database data, binaries, build output, or external files are staged.

8. Create one local commit with this exact subject:
   feat: add blAIne-compAInion milestone 0.1

9. Do not create or configure a remote.
10. Do not push.
11. Do not tag a release yet.
12. Do not stage the module inside the parent AzerothCore repository.
13. Do not alter the parent .gitignore.
14. Do not initialize or modify Git state inside replaced-modules/.

Final report:

- convention found for mod-ah-bot-plus;
- module repository path;
- module branch;
- module commit hash;
- committed file list;
- commit summary;
- module git status;
- parent core git status;
- confirmation that parent tracked files were unchanged;
- confirmation that no source behavior, SQL, Docker, database, runtime, or external skeleton content changed.

End with:

READY FOR VANILLA REALM INTEGRATION
:::

After that checkpoint, the following Codex pass will perform the live collision queries, backup, Vanilla image integration, configuration installation, startup, and initial smoke test.

## User

that is running, the next step we should do is clone the vanilla wotlk realm and get it ready for my compAInion mod

## Assistant

Yes. The correct next move is a **sixth derived realm dedicated to `blAIne-compAInion`**, not installation into the existing Vanilla realm.

## Target architecture

- **Realm name:** `blAIne-compAInion`
- **Realm slug:** `compainion`
- **Core source:** cloned from the pinned Vanilla WotLK repository
- **Core path:** `repositories/derived/azerothcore-wotlk-compainion`
- **Docker project:** `blaine-ac-compainion`
- **Provisional realm ID:** `6`
- **Provisional world port:** `8090`
- **Authentication:** existing shared Vanilla authserver
- **World database:** independent clone of the Vanilla world baseline
- **Character database:** new realm-local database, without automatically copying Vanilla characters
- **Accounts:** shared through the existing auth database
- **Module:** local clone of the new `mod-compainion` Git repository
- **Client:** ordinary Vanilla client initially; no client patch is required for milestone 0.1

This preserves the original Vanilla realm as the canonical parent and gives us an isolated place to develop companion behavior. The implementation audit already approved the module for integration. fileciteturn4file0

After the current Codex checkpoint finishes, paste this next prompt:

:::writing{variant="document" id="84261"}
Prepare a new dedicated AzerothCore derived realm for blAIne-compAInion.

This pass creates and validates the filesystem, source, configuration, and database-initialization scaffold. It must not start services, modify a live database, install SQL into a running database, or alter any existing realm.

Authoritative project root:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore

Canonical Vanilla source repository:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla

Canonical Vanilla core commit:
  34a8bd6655c02448d3da6195dcd00647f634dde3

Completed local module repository:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/modules/mod-compainion

New realm identity:

  User-facing realm name: blAIne-compAInion
  Realm slug: compainion
  Technical core repository: azerothcore-wotlk-compainion
  Docker/Compose project prefix: blaine-ac-compainion
  Provisional realm ID: 6
  Provisional worldserver port: 8090

OBJECTIVE

Create a new derived realm based only on the Vanilla WotLK parent and prepare it to compile and run mod-compainion.

The original Vanilla realm must remain unchanged.

The new realm must:

- use the existing shared Vanilla authserver;
- never define or start its own authserver;
- have an independent world database;
- have an independent, initially clean character database;
- share accounts but not automatically share characters;
- use the pinned Vanilla core commit;
- contain mod-compainion as an independent nested Git repository;
- remain stopped at the end of this pass.

PRECONDITIONS

1. Verify the canonical Vanilla source HEAD is:
   34a8bd6655c02448d3da6195dcd00647f634dde3

2. Verify the mod-compainion repository:
   - is an independent Git repository;
   - is on branch main;
   - has a clean worktree;
   - contains the successful milestone 0.1 commit;
   - contains no secrets, runtime configuration, binaries, or database files.

3. Inspect the authoritative project structure and determine the exact local conventions used by:

   - Vanilla WotLK;
   - Faction Free;
   - Wargoblin;
   - ARAC;
   - Ultimate.

Inspect only what is required to understand:

- derived source-repository creation;
- Docker Compose naming;
- image/build definitions;
- worldserver-only derived realm topology;
- shared-auth connections;
- per-realm world and character databases;
- initialization archives;
- configuration locations;
- runtime directories;
- ports;
- realm IDs;
- build contexts;
- module inclusion.

Do not modify any existing realm.

COLLISION PREFLIGHT

Before creating files, check the existing project configuration for conflicts involving:

- realm slug compainion;
- realm ID 6;
- port 8090;
- source path azerothcore-wotlk-compainion;
- Docker project/container names beginning blaine-ac-compainion;
- database paths or volume names containing compainion;
- runtime paths containing compainion;
- existing client profile names containing compainion.

Because the realm databases are stopped, do not start them merely to check the live auth realmlist table. Treat realm ID 6 as provisional until the controlled database-integration pass.

If a filesystem, port, project-name, or configured-ID collision exists, stop before creating the new realm and report it precisely.

SOURCE REPOSITORY

Create:

  /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-compainion

Use a clean local Git clone or worktree strategy consistent with the existing derived repositories.

Requirements:

- base it on the canonical Vanilla repository;
- ensure HEAD is exactly the pinned commit;
- create an appropriate local development branch for the realm if local convention requires one;
- do not copy Vanilla build artifacts, runtime files, database files, logs, or credentials;
- do not inherit unrelated untracked directories such as replaced-modules/;
- do not include third-party realm modules.

Install mod-compainion into:

  repositories/derived/azerothcore-wotlk-compainion/modules/mod-compainion

Use a local Git clone from the completed module repository so it remains independently version-controlled.

Verify the nested module commit exactly matches the completed milestone 0.1 commit.

Do not flatten the module into ordinary untracked files.

REALM TOPOLOGY

Create the filesystem and Compose/configuration scaffold using the proven local pattern.

The new derived realm must include only the services required for:

- its own worldserver;
- its own world database;
- its own character database;
- connectivity to the existing shared Vanilla auth database/authserver.

It must not define another authserver.

Use unique names based on:

  blaine-ac-compainion

Use the provisional worldserver port:

  8090

Do not bind or expose another authentication port.

DATABASE DESIGN

Prepare—but do not start or import—the database initialization layout.

World database:

- derive from the canonical Vanilla world baseline;
- include the normal AzerothCore world initialization/update mechanism;
- allow mod_compainion_001.sql to be discovered by the module updater;
- do not manually merge the module SQL into the Vanilla base archive.

Character database:

- create from a clean AzerothCore character schema/init baseline;
- do not copy existing Vanilla character rows;
- do not copy characters from any other realm.

Authentication:

- do not create or clone an auth database;
- point the new worldserver toward the existing shared Vanilla auth database using the established secure local convention;
- do not print credentials in output;
- do not copy secrets into Git-tracked files.

CONFIGURATION

Prepare a worldserver configuration for the new realm using the established derived-realm pattern.

It must include:

- realm ID 6 provisionally;
- worldserver port 8090;
- independent world and character database names/connections;
- the shared auth database connection;
- module configuration discovery;
- blAIne-compAInion branding where realm-visible;
- CompAInion.Enable = 1 in the correct module configuration location.

Do not install configuration into an active running container.

Do not expose credentials in generated reports.

CLIENT SCOPE

Milestone 0.1 is server-only.

Do not modify the WoW client, GlueXML, DBC files, MPQ files, addons, or the active client symlink.

Inspect the existing client-profile convention and report what will later be required for a dedicated compainion profile, but do not create or activate that profile during this pass unless the realm-control architecture strictly requires a profile directory for registration.

Do not launch the WoW client.

CONTROL PLANE

Do not modify the installed Realm Control script, web dashboard service, systemd service, Steam shortcut, or active realm registry during this pass.

Instead, report the exact files and fields that will need to be updated after the new realm successfully builds and starts.

This prevents the control panel from advertising a realm that has not yet passed integration testing.

VALIDATION

Perform only non-runtime validation:

1. Verify the new source repository HEAD and branch.
2. Verify the nested mod-compainion repository commit and clean status.
3. Confirm no third-party modules were inherited.
4. Confirm no authserver service exists in the new realm definition.
5. Confirm all project, service, container, network, volume, database, and runtime names are unique.
6. Confirm port 8090 is not assigned elsewhere in project configuration.
7. Confirm realm ID 6 is not assigned elsewhere in tracked project configuration.
8. Validate Compose syntax without starting services, using:
   /home/deck/bin/docker compose config
   or the exact equivalent required by the local layout.
9. Validate shell/config syntax where applicable.
10. Confirm module configuration will be included in the future image/runtime.
11. Confirm module SQL remains separate and updater-discoverable.
12. Confirm the character initialization does not contain copied player-character data.
13. Confirm no existing realm files changed.
14. Confirm no database, container, image, service, runtime, client, systemd, or Steam process was started or modified.
15. Do not build the new image during this pass unless build-context validation cannot otherwise be completed. If no build is performed, state that clearly.

FINAL REPORT

Return:

- source repository path;
- source branch and HEAD;
- module repository commit;
- complete list of new realm scaffold files and directories;
- topology summary;
- proposed database names;
- provisional realm ID and port;
- collision-preflight results;
- Compose validation result;
- confirmation that no authserver is defined;
- confirmation that character data is initially clean;
- confirmation that the module configuration and SQL will be discovered;
- exact control-plane registrations deferred to a later pass;
- unresolved assumptions or risks;
- concise status for every new Git repository;
- confirmation that all existing realms remained unchanged;
- confirmation that no service, database, container, image, runtime, client, systemd unit, or Steam shortcut was changed or started.

End with:

READY FOR COMPAINION REALM BUILD AND DATABASE INTEGRATION
:::

This gives us a reproducible realm scaffold first. The pass after that will build the image, initialize its world and character databases, validate entry `900000`, add realm ID `6` to the shared authentication database, and perform the first controlled startup.

## User

I just thought of something else. I would like to take whatever I need to from this project and move a "stable working build" to my internal storage on this system so I don't need the external drive to run servers or wow. but I want to keep the external drive as the authoritative working directory where all modifications are made, then we'll update the stable build with new updates as needed. sorry the first codex hasn't finished yet, but I don't want to forget about this either

## Assistant

That is a sound deployment model, and it should remain separate from the current Codex task.

## Final storage model

**External Samsung drive — authoritative development**

`/run/media/deck/blAIne-476GB-SAM/Azerothcore`

This remains the only place where we:

- Edit source
- Develop `mod-compainion`
- Build and test new realm changes
- Maintain Git history
- Modify database initialization
- Create client patches and addons
- Prepare releases

**Steam Deck internal storage — promoted stable runtime**

This would contain only what is needed to run:

- The stable AzerothCore realm set
- Databases
- Runtime configuration
- Extracted game data
- The stable WoW client
- Realm Control and launcher integration
- Logs and backups appropriate to runtime

The internal copy should not be edited manually. Updates should flow in one direction:

```text
External authoritative workspace
        ↓ test and approve
Stable release manifest
        ↓ promote
Internal runtime deployment
```

## Important implementation rules

The promotion process should:

- Stop the affected internal realm cleanly.
- Back up its internal databases and configuration.
- Copy only approved files.
- Verify checksums.
- Preserve runtime-owned logs and database data unless a migration explicitly replaces them.
- Apply database migrations once.
- Start the realm and run health checks.
- Roll back automatically or manually if validation fails.

The WoW client should follow the same principle: the external client is the development/staging source, while the internal client is the stable playable copy.

We should not merely mirror the entire external project tree to internal storage. Source repositories, build caches, intake archives, old backups, and experimental realms would waste space and blur the authority boundary.

After the CompAInion realm is working, we should audit internal free space and produce a deployment manifest showing exactly which server, database, data, client, and launcher directories must be promoted.

## User

I have a bunch of games installed, but can remove stuff if needed for space.

## Assistant

Do not uninstall anything yet.

Once the current Codex work finishes, we should measure:

- Internal free space
- Current game usage
- WoW client size
- Required Docker images and extracted map data
- Database size
- Runtime/log growth
- Backup allowance

Then we can define a minimum internal deployment and determine whether any games actually need removal. With the Steam Deck’s 2 TB internal drive, there may already be enough space for a stable WoW client plus one or more selected realms without copying the entire development workspace.

## User

here is the first codex output. I'm running the clone of the vanilla realm to make into compainion and then after that we can fix the stable build on my steam deck


• I’ll preserve the audited eight-file tree unchanged, first verify the parent and the installed module convention, then initialize a standalone main
  repository only if needed. I’ll stage and inspect the exact checkpoint contents before creating the requested single local commit; no remote, parent
  staging, build, or runtime action will be involved.

• Updated Plan
  └ □ Verify core state, module inventory, codestyle, whitespace, and parent cleanliness
    □ Inspect mod-ah-bot-plus Git convention without modifying it
    □ Initialize mod-compainion standalone repository on main if needed
    □ Stage and audit legitimate module files for secrets and unwanted artifacts
    □ Create the requested local commit and perform final parent/module audits

• Ran git branch --show-current
  └ feature/mod-compainion-v0.1

• Ran git diff --name-only
  └ (no output)

• Ran git diff --cached --name-only
  └ (no output)

• Ran git rev-parse HEAD
  └ 34a8bd6655c02448d3da6195dcd00647f634dde3

• Ran git rev-parse --show-toplevel
  └ /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla

• Ran git status --short --untracked-files=normal
  └ ?? replaced-modules/

• Explored
  └ Search ./.git/* in .
    List mod-ah-bot-plus

• Ran git diff --no-index --check /dev/null src/CompAInion.cpp
  └ (no output)

• Ran git -C modules/mod-ah-bot-plus rev-parse --git-dir
  └ .git

• Ran git -C modules/mod-ah-bot-plus rev-parse --show-toplevel
  └ /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/modules/mod-ah-bot-plus

• Explored
  └ Search ./.git/* in .

• Ran git config --file .gitmodules --get-regexp 'submodule\..*\.(path|url)'
  └ (no output)

• Ran git check-ignore -v modules/mod-ah-bot-plus/README.md
  └ .gitignore:8:/modules/*    modules/mod-ah-bot-plus/README.md

• Ran bash apps/ci/ci-codestyle.sh
  └ Codestyle check script:

    … +5 lines (ctrl + t to view transcript)

    Everything looks good

────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

• The installed convention is clear: mod-ah-bot-plus is a full independent Git repository with its own .git, while the parent merely ignores it; it is
  neither parent-tracked nor a submodule. mod-compainion currently resolves only to the parent repository, so I’m applying that same standalone-repository
  convention on branch main, without adding a module .gitignore because the audited tree contains no generated, credential, or runtime paths that need one.

• Ran git init -b main .
  └ Initialized empty Git repository in /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/modules/
    mod-compainion/.git/

• Ran git add LICENSE README.md include.sh apps/ci/ci-codestyle.sh conf/mod_compainion.conf.dist src/mod_compainion_loader.cpp src/CompAInion.cpp data/sql/
  │ db-world/base/mod_compainion_001.sql
  └ (no output)

• Ran git diff --cached --numstat
  └ 21    0    LICENSE
    53    0    README.md
    … +4 lines (ctrl + t to view transcript)
    396    0    src/CompAInion.cpp
    10    0    src/mod_compainion_loader.cpp

• Ran git diff --cached --stat
  └  LICENSE                                       |  21 ++
     README.md                                     |  53 ++++
    … +5 lines (ctrl + t to view transcript)
     src/mod_compainion_loader.cpp                 |  10 +
     8 files changed, 587 insertions(+)

• Ran git diff --cached --check
  └ (no output)

• Ran git diff --cached --name-status
  └ A    LICENSE
    A    README.md
    … +4 lines (ctrl + t to view transcript)
    A    src/CompAInion.cpp
    A    src/mod_compainion_loader.cpp

• Ran git status --short
  └ A  LICENSE
    A  README.md
    … +4 lines (ctrl + t to view transcript)
    A  src/CompAInion.cpp
    A  src/mod_compainion_loader.cpp

• Ran git branch --show-current
  └ main

• Ran git config user.email
  └ blainesmith.33@gmail.com

• Ran file LICENSE README.md include.sh apps/ci/ci-codestyle.sh conf/mod_compainion.conf.dist src/mod_compainion_loader.cpp src/CompAInion.cpp data/sql/
  │ db-world/base/mod_compainion_001.sql
  └ LICENSE:                                       ASCII text
    README.md:                                     ASCII text
    … +4 lines (ctrl + t to view transcript)
    src/CompAInion.cpp:                            C++ source, ASCII text
    data/sql/db-world/base/mod_compainion_001.sql: ASCII text

• Ran git diff --name-only
  └ (no output)

• Explored
  └ Read README.md
    Search (password\s*=|passwd\s*=|secret\s*=|api[_-]?key\s*=|access[_-]?token\s*=|private[_-]?key|BEGIN (RSA |EC |OPENSSH )?PRIVATE KEY) in LICENSE

• Ran git remote -v
  └ (no output)

• Ran git status --short --untracked-files=normal
  └ ?? replaced-modules/

• Ran git config user.name
  └ Blaine Smith

────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

• Pre-commit checkpoint is clean:

  - Staged: the exact eight audited files—LICENSE, README.md, include.sh, CI codestyle script, configuration distribution, world SQL, main C++, and loader
    C++.

  - Staged summary: 8 new files, 587 insertions; include.sh remains intentionally empty.
  - git diff --cached --check: passed.
  - Codestyle: passed.
  - Secret scan: no matches.
  - File inspection: text/source/script files only; no binaries, build output, runtime configuration, credentials, database data, or external files.
  - README metadata already has exact blAIne-compAInion branding, identifies mod-compainion, and accurately describes milestone 0.1 and its roadmap, so no
    edit was needed.

  - No remote is configured, and the parent remains unchanged with only replaced-modules/ shown as untracked.

  I’m now creating the single requested local commit with the exact subject.

• Updated Plan
  └ Core/module verification and the mod-ah-bot-plus convention check passed. The standalone module repository is initialized on main and its exact eight
    files have passed staged validation.
    ✔ Verify core state, module inventory, codestyle, whitespace, and parent cleanliness
    ✔ Inspect mod-ah-bot-plus Git convention without modifying it
    ✔ Initialize mod-compainion standalone repository on main if needed
    ✔ Stage and audit legitimate module files for secrets and unwanted artifacts
    □ Create the requested local commit and perform final parent/module audits

• Ran git commit -m 'feat: add blAIne-compAInion milestone 0.1'
  └ [main (root-commit) fca1d10] feat: add blAIne-compAInion milestone 0.1
     8 files changed, 587 insertions(+)
    … +6 lines (ctrl + t to view transcript)
     create mode 100644 src/CompAInion.cpp
     create mode 100644 src/mod_compainion_loader.cpp

• Ran git rev-parse HEAD
  └ fca1d10c6b26790834b00a1fe19ae4a21ad2386b

• Ran git branch --show-current
  └ (no output)

• Ran git status --short --branch
  └ ## main

• Ran git tag --list
  └ (no output)

• Ran git rev-parse HEAD
  └ 34a8bd6655c02448d3da6195dcd00647f634dde3

• Ran git show --stat --oneline --summary HEAD
  └ fca1d10 feat: add blAIne-compAInion milestone 0.1
     LICENSE                                       |  21 ++
    … +14 lines (ctrl + t to view transcript)
     create mode 100644 src/CompAInion.cpp
     create mode 100644 src/mod_compainion_loader.cpp

• Explored
  └ List mod-compainion

• Ran git diff --cached --name-only
  └ (no output)

• Ran git -C modules/mod-ah-bot-plus status --short --branch
  └ ## HEAD (no branch)

• Ran git ls-tree -r --name-only HEAD
  └ LICENSE
    README.md
    … +4 lines (ctrl + t to view transcript)
    src/CompAInion.cpp
    src/mod_compainion_loader.cpp

• Ran git diff --name-only
  └ (no output)

• Ran git branch --show-current
  └ feature/mod-compainion-v0.1

• Ran git show -s --format='%H%n%s%n%an <%ae>%n%cd' --date=iso-strict HEAD
  └ fca1d10c6b26790834b00a1fe19ae4a21ad2386b
    feat: add blAIne-compAInion milestone 0.1
    Blaine Smith <blainesmith.33@gmail.com>
    2026-07-21T07:59:52-07:00

• Ran git remote -v
  └ (no output)

• Ran git status --short --branch --untracked-files=normal
  └ ## feature/mod-compainion-v0.1
    ?? replaced-modules/

────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

• The standalone checkpoint is committed and clean. The module is on main at fca1d10c6b26790834b00a1fe19ae4a21ad2386b; it has no remote and no tags. Final
  parent checks still show the pinned core branch/HEAD, no tracked or staged changes, no parent index entry for modules/mod-compainion, and only untouched
  replaced-modules/ as untracked.

• Updated Plan
  └ The independent module repository has one audited root commit on main, no remote or tags, and both module and parent final-state checks are clean.
    ✔ Verify core state, module inventory, codestyle, whitespace, and parent cleanliness
    ✔ Inspect mod-ah-bot-plus Git convention without modifying it
    ✔ Initialize mod-compainion standalone repository on main if needed
    ✔ Stage and audit legitimate module files for secrets and unwanted artifacts
    ✔ Create the requested local commit and perform final parent/module audits

────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

• Created the durable standalone Git checkpoint.

  - Convention found: mod-ah-bot-plus is an independent Git repository inside the parent’s ignored modules/ directory. It is not a submodule or parent-
    tracked directory.

  - Module repository: /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/modules/mod-compainion
  - Module branch: main
  - Commit: fca1d10c6b26790834b00a1fe19ae4a21ad2386b
  - Subject: feat: add blAIne-compAInion milestone 0.1
  - Summary: 8 files, 587 insertions.
  - Module status: clean.
  - Remotes: none.
  - Tags: none.

  Committed files:

  LICENSE
  README.md
  apps/ci/ci-codestyle.sh
  conf/mod_compainion.conf.dist
  data/sql/db-world/base/mod_compainion_001.sql
  include.sh
  src/CompAInion.cpp
  src/mod_compainion_loader.cpp

  Validation:

  - Codestyle passed.
  - Staged git diff --check passed.
  - No secrets, credentials, runtime configuration, database data, binaries, build output, or external files were committed.
  - No module-local .gitignore was needed.
  - README metadata already met the requested branding and scope.

  Parent core remains:

  Branch: feature/mod-compainion-v0.1
  HEAD:   34a8bd6655c02448d3da6195dcd00647f634dde3

  ## feature/mod-compainion-v0.1
  ?? replaced-modules/

  No parent files were modified or staged, and the module was not added to the parent index. replaced-modules/ remained untouched and untracked.

  No source behavior, SQL, configuration behavior, Docker resources, databases, runtime state, realm processes, or external skeleton content changed.
  Nothing was pushed or tagged.

  READY FOR VANILLA REALM INTEGRATION

─ Worked for 18m 23s ───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

## Assistant

The first Codex task completed correctly.

`mod-compainion` now has a durable local baseline:

- Repository: `/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/modules/mod-compainion`
- Branch: `main`
- Commit: `fca1d10c6b26790834b00a1fe19ae4a21ad2386b`
- Status: clean
- Remote: none
- Files: eight audited module files
- No parent-core, database, Docker, runtime, or client changes

The CompAInion realm clone should copy or locally clone **that exact module commit** into:

```text
repositories/derived/azerothcore-wotlk-compainion/modules/mod-compainion
```

That gives us three clean authority levels:

```text
External development workspace
├── Vanilla parent core
├── Independent mod-compainion repository
└── Dedicated CompAInion derived realm
```

After the realm-clone task finishes, we should review its complete output before building or starting anything. The next controlled phase will be:

1. Validate the new CompAInion realm scaffold.
2. Build its worldserver image with module commit `fca1d10`.
3. Initialize independent world and character databases.
4. Register realm ID `6` with the shared auth database.
5. Start only the shared Vanilla authserver and CompAInion realm.
6. Test summon, follow, duplicate rejection, dismiss, logout, teleport, and restart behavior.
7. Promote only a verified working release to internal storage.

## Internal stable build afterward

The internal Steam Deck deployment should eventually contain:

- Stable WoW client
- Stable CompAInion worldserver image
- Shared authserver runtime
- CompAInion world and character databases
- Required AzerothCore game data
- Runtime configuration
- Realm Control integration
- Promotion manifest and checksums

It should **not** contain:

- Source repositories
- Codex worktrees
- Build caches
- Intake archives
- Experimental database copies
- Unapproved modules
- Development client patches

The external drive remains authoritative. Internal storage becomes a release target that can run independently when the external drive is disconnected.

Send the realm-clone Codex output when it completes.

## User

we should test my mod before we fix the internal storage issue

## Assistant

Correct. The order should be:

1. Finish creating the dedicated `blAIne-compAInion` realm.
2. Build and initialize that realm.
3. Test `mod-compainion` end-to-end.
4. Fix any module or realm defects found during testing.
5. Commit a verified working milestone.
6. Only then design and promote the stable internal-storage deployment.

We should not copy an untested build to internal storage. The first promotion candidate should require:

- Realm starts cleanly.
- Shared authentication works.
- The client can enter the CompAInion realm.
- `.compainion` help works.
- Summon works.
- The follower appears and follows.
- Duplicate summon is rejected.
- Dismiss works.
- Logout removes the follower.
- Map-changing teleport removes it.
- Two characters can each own an independent follower.
- Restart leaves no persisted follower.
- No crashes, SQL errors, missing-script warnings, or orphaned creatures occur.

Once those tests pass, we can call that **blAIne-compAInion milestone 0.1 stable** and use it as the first internal deployment baseline.

## User

what are we doing?

## Assistant

We have finished creating the **dedicated stopped `blAIne-compAInion` realm scaffold**.

Current state:

- New source realm exists at `repositories/derived/azerothcore-wotlk-compainion`
- It is pinned to AzerothCore commit `34a8bd6655c...`
- It contains `mod-compainion` commit `fca1d10c6b...`
- Realm ID is provisionally `6`
- World port is `8090`
- It has its own world and character databases
- It shares the existing Vanilla authserver
- It does **not** have its own authserver
- No CompAInion containers or services have been started yet
- No client or control-panel changes have been made fileciteturn7file1

## What we do next

The next Codex pass should:

1. Build the CompAInion database-import and worldserver images.
2. Start only the new CompAInion database.
3. Initialize clean world and character databases.
4. Verify creature entry `900000` and command names are free.
5. Apply `mod_compainion_001.sql`.
6. Back up shared auth.
7. Add realm ID `6` as **blAIne-compAInion**.
8. Start the shared Vanilla authserver and the new CompAInion worldserver.
9. Verify clean startup.

Then you log in and test:

```text
.compainion
.compainion summon
.compainion dismiss
```

We are **testing the mod next**. The internal-storage stable build comes only after the follower works.

## User

lets do it

## Assistant

The scaffold is ready for controlled build, database initialization, shared-auth registration, and startup. No CompAInion service has run yet. fileciteturn5file0

Paste this into Codex:

:::writing{variant="document" id="62418"}
Build, initialize, register, and start the dedicated blAIne-compAInion realm for its first runtime test.

Authoritative project root:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore

Realm source:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-compainion

Expected AzerothCore HEAD:
  34a8bd6655c02448d3da6195dcd00647f634dde3

Nested module:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-compainion/modules/mod-compainion

Expected module branch:
  main

Expected module commit:
  fca1d10c6b26790834b00a1fe19ae4a21ad2386b

Compose directory:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/compainion

New database directory:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/compainion

Runtime directory:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/compainion

Build directory:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/compainion

Realm identity:
  Name: blAIne-compAInion
  Realm ID: 6
  World port: 8090
  Client build: 12340

OBJECTIVE

Perform the first controlled integration of the dedicated blAIne-compAInion realm:

1. Build its db-import and worldserver images.
2. Initialize its clean world and character databases.
3. Validate the installed mod-compainion SQL.
4. Back up the shared authentication database.
5. Register realm ID 6 in the shared realmlist.
6. Start the existing shared Vanilla authserver.
7. Start the new CompAInion worldserver.
8. Verify clean startup and leave the required services running for player testing.

Do not modify, start, or restart the Faction Free, Wargoblin, ARAC, Ultimate, or original Vanilla worldserver services.

The original Vanilla world and character databases must remain unchanged.

TOOLING AND SAFETY

- Use `/home/deck/bin/docker` for every Docker command.
- Never print passwords, secrets, full database connection strings, or `.env` contents.
- Never use an unqualified `docker` command.
- Do not modify the installed Realm Control script, web dashboard, systemd services, Steam shortcuts, client profiles, active client symlink, GlueXML, addons, or WoW client.
- Do not commit or push source changes.
- Do not modify the external authoritative module repository.
- Do not modify module or core source unless a concrete build failure proves the audited source cannot compile. If source modification would be required, stop and report the exact failure instead of editing it.
- Do not run more than two compiler jobs.
- Keep all unrelated realm containers stopped.
- Do not manually import module SQL if the normal AzerothCore updater applies it.
- Stop immediately on an unexpected database collision, schema mismatch, destructive updater behavior, build failure, or shared-auth ambiguity.

PRECONDITIONS

Verify and report:

1. Realm source HEAD is exactly:
   34a8bd6655c02448d3da6195dcd00647f634dde3

2. Nested module is clean on `main` at:
   fca1d10c6b26790834b00a1fe19ae4a21ad2386b

3. The CompAInion Compose configuration resolves successfully.

4. Runtime configuration contains:
   - RealmID = 6
   - WorldServerPort = 8090
   - CompAInion.Enable = 1

5. The new database `mysql/` and `initdb/` directories are still empty before initialization.

6. No existing CompAInion containers or images conflict with the intended names.

7. Port 8090 is not currently bound.

8. Existing non-CompAInion worldservers are stopped.

9. Identify the exact Vanilla Compose directory and services providing:
   - the shared auth database;
   - the shared authserver.

Do not assume service names when they can be inspected.

BUILD

From the CompAInion Compose directory:

1. Build only:
   - db-import
   - worldserver

2. Restrict compilation parallelism to at most two jobs using the supported build environment or build arguments.

3. Preserve complete build logs under:
   /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/compainion

4. Confirm:
   - mod-compainion is discovered by CMake;
   - Addmod_compainionScripts() appears in the generated module loader;
   - both images finish successfully;
   - no module compiler warning or link error occurs.

5. Record final image IDs, tags, creation timestamps, and sizes.

Do not start the worldserver yet.

START REQUIRED DATABASE SERVICES

Start only:

- the existing Vanilla shared-auth database service;
- the new CompAInion database service.

Do not start the original Vanilla worldserver at any point.

Wait until both database services are healthy.

SHARED AUTH PREFLIGHT

Using the shared auth database, perform read-only checks for:

- realmlist ID 6;
- realm name `blAIne-compAInion`;
- port 8090;
- any row whose address/localAddress and port combination would conflict;
- the exact current `realmlist` schema;
- the established field values used by the existing local realms.

Do not guess field names or defaults.

If realm ID 6, the exact name, or port 8090 belongs to an unrelated row, stop before modifying auth.

NEW DATABASE INITIALIZATION

Run the new realm’s normal db-import service exactly once.

Requirements:

- update mask remains 6, so shared auth is not initialized or updated by this realm;
- initialize clean `acore_world` and `acore_characters`;
- allow the updater to discover and apply:
  `mod_compainion_001.sql`;
- do not manually import the module SQL in addition to the updater;
- require db-import to exit successfully.

After completion, verify in the new world database:

1. `creature_template` entry 900000 exists and is owned by this module.
2. Its name is exactly `blAIne-compAInion`.
3. Its ScriptName is exactly `npc_compainion_follower`.
4. `creature_template_model` contains the expected row for entry 900000 and display ID 6074.
5. The command table contains exactly:
   - compainion
   - compainion summon
   - compainion dismiss
6. The command permissions allow ordinary players as designed.
7. The updates table records `mod_compainion_001.sql` as a module update.
8. The character database contains only the initialized schema and no copied player characters.
9. No auth tables were created in the new realm-local database service.

If the module rows are missing, collided, malformed, or associated with an unexpected updater state, stop before realm registration or worldserver startup.

BACKUPS

Before modifying shared auth:

1. Create a timestamped compressed backup of the complete shared `acore_auth` database under the established project backup hierarchy.
2. Create a SHA-256 checksum beside it.
3. Validate the compressed dump.
4. Record its path, checksum, and size without exposing credentials.

After successful new world/character initialization:

1. Create a timestamped compressed baseline backup of the new:
   - `acore_world`
   - `acore_characters`
2. Create and verify SHA-256 checksums.

SHARED REALM REGISTRATION

Insert a new realmlist row only after all preflight checks and backups pass.

Requirements:

- ID: 6
- Name: blAIne-compAInion
- Address and localAddress: use the exact established local convention from the existing working realms.
- Port: 8090
- Game build: 12340
- Populate every other field according to the current schema and established local realm convention.
- Use a transaction.
- Do not overwrite, replace, or delete another row.
- Do not use `REPLACE`.
- Do not update an unrelated existing ID.
- Verify the inserted row after commit.

If ID 6 already contains this exact intended CompAInion registration from a prior partial attempt, verify every field and do not duplicate it. Report that it was reused.

START AUTH AND WORLD SERVICES

Start only:

- the existing shared Vanilla authserver;
- the CompAInion worldserver.

The CompAInion database must remain running.

The one-shot CompAInion db-import service should remain exited successfully.

The original Vanilla worldserver and all other derived worldservers must remain stopped.

Verify:

- shared authserver is running and listening on its established authentication port;
- CompAInion worldserver is running;
- host port 8090 is listening;
- worldserver connects to shared auth and its own world/character databases;
- realm ID 6 is accepted;
- the worldserver reaches its normal ready state.

STARTUP LOG AUDIT

Inspect relevant authserver, db-import, database, and CompAInion worldserver logs.

Fail the integration for any of these:

- missing `npc_compainion_follower` script binding;
- missing creature template or display model;
- failed module configuration load;
- SQL updater failure;
- duplicate update filename;
- database connection failure;
- realm ID mismatch;
- command registration/security errors;
- missing command help metadata;
- module loader failure;
- assertion, crash, repeated restart, or fatal error.

Confirm positively:

- `mod-compainion` is loaded;
- `CompAInion.Enable = 1` is active;
- the three commands are registered;
- worldserver is ready for login.

SERVICE-STATE REQUIREMENT AT END

Leave running only the AzerothCore services required for the test:

- Vanilla shared-auth database
- Vanilla shared authserver
- CompAInion database
- CompAInion worldserver

The CompAInion db-import container should be exited successfully.

All other realm worldservers and derived databases should remain stopped unless the existing shared-auth topology strictly requires another specifically identified service. Do not start services merely for convenience.

PLAYER TEST INSTRUCTIONS

At the end, provide concise instructions for the user:

1. Launch the existing Vanilla WotLK client/profile.
2. Log in through the shared authserver.
3. Select `blAIne-compAInion`.
4. Create or enter a character.
5. Run:
   `.compainion`
6. Run:
   `.compainion summon`
7. Observe the follower.
8. Move around and confirm it follows.
9. Run summon again and confirm duplicate rejection.
10. Run:
    `.compainion dismiss`

Do not modify client or control-plane configuration during this pass.

FINAL REPORT

Return:

- precondition results;
- build commands used;
- build log paths;
- image tags, IDs, timestamps, and sizes;
- database service health;
- db-import result;
- module SQL verification results;
- clean-character-database verification;
- shared-auth backup path and checksum;
- CompAInion database backup paths and checksums;
- realmlist row before and after;
- services started;
- final container state;
- port/listener verification;
- important startup log excerpts;
- any warnings or deviations;
- exact rollback procedure;
- player test instructions.

Confirm explicitly:

- original Vanilla world and character databases were unchanged;
- original Vanilla worldserver was not started;
- Faction Free, Wargoblin, ARAC, and Ultimate remained stopped;
- no client, Realm Control, dashboard, systemd, Steam, addon, or GlueXML file changed;
- no source file was modified;
- nothing was committed or pushed.

End with exactly one of:

READY FOR IN-GAME COMPAINION TEST

or

COMPAINION INTEGRATION FAILED
:::

Bring back Codex’s complete report before changing Realm Control or internal-storage deployment.

## User

• I’ll gate this in strict phases: verify every source/config/container precondition first, then determine a build method that truly caps compiler
  parallelism at two before any database service is started. After the build, I’ll initialize and validate the isolated databases before touching shared
  auth; shared-auth registration will occur only after verified backups exist. Any collision or ambiguous schema state will stop the integration.

• Updated Plan
  └ □ Verify source, module, Compose, runtime, empty databases, ports, images, and stopped realm preconditions
    □ Build only db-import and worldserver with at most two compiler jobs and audit logs/images
    □ Start only shared-auth and CompAInion databases; inspect shared auth schema/collisions
    □ Run one-shot db-import and validate module SQL plus clean character/auth isolation
    □ Create and verify shared-auth and CompAInion baseline backups
    □ Transactionally register realm ID 6 and verify the row
    □ Start shared authserver and CompAInion worldserver; audit listeners, logs, and final state

• Ran /home/deck/bin/docker build --help
  └ Usage:  docker buildx build [OPTIONS] PATH | URL | -

    … +73 lines (ctrl + t to view transcript)
          --target string                 Set the target build stage to build
          --ulimit ulimit                 Ulimit options (default [])

• Ran git rev-parse --show-toplevel && git branch --show-current && git rev-parse HEAD && git status --short --branch
  └ /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-compainion/modules/mod-compainion
    main
    fca1d10c6b26790834b00a1fe19ae4a21ad2386b
    ## main...origin/main

• Explored
  └ List mysql
    Search ^(RealmID|WorldServerPort)[[:space:]]*= in worldserver.conf
    Search ^CompAInion.Enable[[:space:]]*= in mod_compainion.conf

• Ran git rev-parse HEAD && git branch --show-current && git status --short --branch
  └ ## HEAD (no branch)

• Ran /home/deck/bin/docker compose -f compose.yaml config --services
  └ client-data-init
    database
    db-import
    worldserver
    authserver

• Ran /home/deck/bin/docker compose -f compose.yaml config --quiet && /home/deck/bin/docker compose -f compose.yaml config --services
  └ database
    db-import
    worldserver

✔ You approved codex to run /home/deck/bin/docker ps -a --format '{{.Names}}\t{{.State}}\t{{.Status}}\t{{... this time

• Ran /home/deck/bin/docker ps -a --format '{{.Names}}\t{{.State}}\t{{.Status}}\t{{.Ports}}'
  └ blaine-ac-wargoblin-worldserver    exited    Exited (0) 4 hours ago
    blaine-ac-wargoblin-db-import    exited    Exited (0) 18 hours ago
    … +22 lines (ctrl + t to view transcript)
    blaine-ac-baseline-database    exited    Exited (128) 15 hours ago
    buildx_buildkit_blaine-ac-baseline-builder0    running    Up 6 hours

✔ You approved codex to run /home/deck/bin/docker image ls --format '{{.Repository}}:{{.Tag}}\t{{.ID}}\t{... this time

• Ran /home/deck/bin/docker image ls --format '{{.Repository}}:{{.Tag}}\t{{.ID}}\t{{.CreatedAt}}\t{{.Size}}'
  └ blaine-ac-wargoblin-db-import:34a8bd6655c0-ah1822d96072a5-wg818ab38c0b2d    af36bb742033    2026-07-19 22:56:26 -0700 MST    1.08GB
    blaine-ac-wargoblin-db-import:worgoblin-test    af36bb742033    2026-07-19 22:56:26 -0700 MST    1.08GB
    … +29 lines (ctrl + t to view transcript)
    blaine-azerothcore-authserver:src-34a8bd6655c0-clean    a4c91cbe3105    2026-07-14 23:56:27 -0700 MST    231MB
    blaine-azerothcore-worldserver:src-34a8bd6655c0-clean    0ff979e8b647    2026-07-14 23:55:45 -0700 MST    534MB

────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

• All preconditions pass. The new source and module are clean at the expected commits; Compose resolves; RealmID/port/module-enable values are correct; both
  database initialization directories are empty; there are no CompAInion containers or images; port 8090 is unbound; and every existing realm worldserver is
  exited. The inspected shared services are Vanilla Compose service database (blaine-ac-vanilla-wotlk-database) and service authserver (blaine-ac-vanilla-
  wotlk-authserver). For the hard two-job limit, I’ll build with BuildKit’s supported cpuset-cpus=0 resource constraint: the Dockerfile’s nproc + 1 then
  resolves to exactly two jobs.

• Ran date +%Y%m%d-%H%M%S
  └ 20260721-082510

✔ You approved codex to run set -o pipefail; /home/deck/bin/docker buildx build --builder rootless --reso... this time

• Ran set -o pipefail; /home/deck/bin/docker buildx build --builder rootless --resource cpuset-cpus=0 --progress plain --load --target db-import --tag
  │ blaine-ac-compainion-db-import:34a8bd6655c0-compfca1d10c6b26 --cache-from type=local,src=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/
  │ compainion/buildkit-cache/db-import --cache-to type=local,dest=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/compainion/buildkit-cache/
  │ … +3 lines
  └ ERROR: failed to build: Cache export is not supported for the docker driver.
    Switch to a different driver, or turn on the containerd image store, and try again.
    Learn more at https://docs.docker.com/go/build-cache-backends/

────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

• The integration has stopped at the first build command, before any database or service action. BuildKit rejected the configured local cache export because
  the active rootless builder uses the Docker driver, which does not support that cache backend. This occurred before compilation began; I will not retry
  with altered build settings in this pass because your safety gate requires an immediate stop on any unexpected build failure.

• Updated Plan
  └ Stopped at the first build command as required. The active Docker-driver builder rejected the configured local cache export before compilation; no
    images, databases, auth rows, or services were touched.
    ✔ Verify source, module, Compose, runtime, empty databases, ports, images, and stopped realm preconditions
    □ Build only db-import and worldserver with at most two compiler jobs and audit logs/images
    □ Start only shared-auth and CompAInion databases; inspect shared auth schema/collisions
    □ Run one-shot db-import and validate module SQL plus clean character/auth isolation
    □ Create and verify shared-auth and CompAInion baseline backups
    □ Transactionally register realm ID 6 and verify the row
    □ Start shared authserver and CompAInion worldserver; audit listeners, logs, and final state

────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

• ## Integration stopped safely

  The first image build failed before compilation. Per the requested safety gate, no retry, database initialization, backup, registration, or service
  startup was attempted.

  ### Preconditions

  - Core HEAD: 34a8bd6655c02448d3da6195dcd00647f634dde3
  - Core status: clean, detached HEAD
  - Module branch: main
  - Module commit: fca1d10c6b26790834b00a1fe19ae4a21ad2386b
  - Module status: clean
  - Compose validation: passed
  - Runtime configuration:
      - RealmID = 6
      - WorldServerPort = 8090
      - CompAInion.Enable = 1

  - mysql/ and initdb/: empty
  - Conflicting CompAInion containers/images: none
  - Port 8090: unbound
  - All existing realm worldservers: stopped
  - Shared services identified:
      - Vanilla Compose service database
      - Vanilla Compose service authserver

  ### Build failure

  Attempted from the CompAInion Compose directory using a one-CPU BuildKit affinity, causing the Dockerfile’s nproc + 1 expression to select at most two
  compiler jobs:

  /home/deck/bin/docker buildx build
    --builder rootless
    --resource cpuset-cpus=0
    --progress plain
    --load
    --target db-import
    --tag blaine-ac-compainion-db-import:34a8bd6655c0-compfca1d10c6b26
    --cache-from type=local,src=.../buildkit-cache/db-import
    --cache-to type=local,dest=.../buildkit-cache/db-import,mode=max
    --file .../apps/docker/Dockerfile
    .../azerothcore-wotlk-compainion

  Build log:

  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/compainion/db-import-20260721-082510.log

  Failure:

  Cache export is not supported for the docker driver.
  Switch to a different driver, or turn on the containerd image store.

  Compilation never began. No module compiler warnings or source errors occurred.

  ### Resulting state

  - CompAInion images created: none
  - CompAInion containers created: none
  - Database services started: none
  - db-import run: no
  - Module SQL applied: no
  - Shared-auth preflight or modification: no
  - Backups created: none
  - realmlist before/after: not queried or changed
  - Authserver/worldserver startup: not attempted
  - Port 8090: remains unbound
  - Startup logs: not applicable

  ### Recovery for a subsequent pass

  No database or service rollback is required. The only new artifact from this pass is the failed build log.

  The next controlled attempt must either:

  1. build without the unsupported cache-to export while retaining --resource cpuset-cpus=0; or
  2. use a compatible container-backed BuildKit builder.

  This requires no source modification.

  Confirmed:

  - Original Vanilla world and character databases were unchanged.
  - Original Vanilla worldserver was not started.
  - Faction Free, Wargoblin, ARAC, and Ultimate remained stopped.
  - No client, Realm Control, dashboard, systemd, Steam, addon, GlueXML, core source, or module source file changed.
  - Nothing was committed or pushed.

  COMPAINION INTEGRATION FAILED

─ Worked for 2m 46s ─────────────

## Assistant

This was not a CompAInion build failure. The build never reached CMake or compilation. Docker rejected only the unsupported **local cache export** option.

The correct retry is to continue the same integration plan while removing `--cache-to` and `--cache-from`. Keep the one-CPU BuildKit constraint so compilation remains capped at two jobs.

Paste this into Codex:

:::writing{variant="document" id="41726"}
Resume the controlled blAIne-compAInion integration from the previous safe stop.

The previous attempt failed before compilation because the active Docker-driver BuildKit builder does not support:

  --cache-to type=local,...

No source, image, container, database, authentication row, service, runtime configuration, or client state was changed.

Do not repeat the full exploratory audit. Reverify the critical preconditions, then continue the existing integration plan.

Authoritative project root:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore

Realm source:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-compainion

Expected core HEAD:
  34a8bd6655c02448d3da6195dcd00647f634dde3

Nested module:
  modules/mod-compainion

Expected module branch:
  main

Expected module commit:
  fca1d10c6b26790834b00a1fe19ae4a21ad2386b

Compose directory:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/compainion

Realm:
  blAIne-compAInion
  Realm ID 6
  Port 8090
  Client build 12340

BUILD CORRECTION

Retry the db-import and worldserver builds using the same rootless builder and CPU restriction:

  --builder rootless
  --resource cpuset-cpus=0
  --progress plain
  --load

Do not use either of these options:

  --cache-to
  --cache-from

The build must therefore run without external cache import/export.

Preserve complete logs under:

  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/compainion

Use new timestamped log filenames. Do not overwrite the previous failed log.

Build only:

1. db-import
2. worldserver

Use the existing intended image tags:

  blaine-ac-compainion-db-import:34a8bd6655c0-compfca1d10c6b26
  blaine-ac-compainion-worldserver:34a8bd6655c0-compfca1d10c6b26

Confirm during the build:

- mod-compainion is detected;
- Addmod_compainionScripts() is generated into the module loader;
- compilation uses no more than two jobs;
- both targets compile and link successfully;
- no module compiler warnings appear.

If either build fails because of source, CMake, compiler, or linker errors, stop and report the exact failure without editing source.

CONTINUE THE APPROVED INTEGRATION

After both images build successfully, continue the previously approved controlled integration:

1. Start only:
   - Vanilla shared-auth database
   - CompAInion database

2. Wait for both databases to become healthy.

3. Perform shared-auth realmlist preflight for:
   - ID 6
   - name blAIne-compAInion
   - port 8090
   - conflicting address and port rows
   - exact current schema and established local values

4. Run the CompAInion db-import service once with update mask 6.

5. Require successful initialization of:
   - clean acore_world
   - clean acore_characters

6. Verify module SQL installed:
   - creature_template entry 900000
   - name exactly blAIne-compAInion
   - ScriptName exactly npc_compainion_follower
   - creature_template_model display ID 6074
   - commands:
     - compainion
     - compainion summon
     - compainion dismiss
   - updates record for mod_compainion_001.sql

7. Verify:
   - no copied player characters exist;
   - no auth schema was initialized in the CompAInion database.

8. Create and validate:
   - compressed shared acore_auth backup plus SHA-256
   - compressed CompAInion acore_world baseline backup plus SHA-256
   - compressed CompAInion acore_characters baseline backup plus SHA-256

9. Transactionally register realm ID 6 in shared auth using the established local convention:
   - Name: blAIne-compAInion
   - Port: 8090
   - Build: 12340
   - No REPLACE
   - No overwrite of unrelated rows

10. Start only:
    - Vanilla shared authserver
    - CompAInion worldserver

11. Do not start the original Vanilla worldserver or any other derived realm.

12. Audit logs and listeners for:
    - authserver readiness
    - worldserver readiness
    - port 8090
    - module configuration load
    - module loader registration
    - SQL updater success
    - command registration
    - missing script/model/database errors
    - crashes or restart loops

LEAVE RUNNING FOR TESTING

At completion, leave running only:

- Vanilla shared-auth database
- Vanilla shared authserver
- CompAInion database
- CompAInion worldserver

The CompAInion db-import container should be exited successfully.

SAFETY

- Use /home/deck/bin/docker for every Docker operation.
- Never print credentials or `.env` contents.
- Do not edit source.
- Do not modify Realm Control, dashboard, systemd, Steam, clients, addons, GlueXML, or active client links.
- Do not commit or push.
- Stop on any database collision, updater ambiguity, build error, or startup failure.

FINAL REPORT

Return:

- revalidated preconditions;
- corrected build commands;
- build log paths;
- image metadata;
- build and module results;
- database health;
- db-import result;
- installed module SQL verification;
- clean-character verification;
- backup paths and checksums;
- realmlist before and after;
- final container states;
- listener checks;
- startup-log audit;
- rollback procedure;
- concise player test steps.

Confirm explicitly that all unrelated realms remained stopped and unchanged.

End with exactly one of:

READY FOR IN-GAME COMPAINION TEST

or

COMPAINION INTEGRATION FAILED
:::

This should resume cleanly from the existing state; no rollback is required before retrying.

## Assistant

This is still **not a module failure**. Codex confirmed that:

- CMake detected `mod-compainion`.
- The module static library linked successfully.
- No module warning appeared.
- The stop occurred only because the inherited AzerothCore Dockerfile forced excessive parallel compilation. fileciteturn7file0

Codex made the correct decision to interrupt it. The next attempt should use a temporary build-only Dockerfile that changes exactly one thing: force `-j 2`.

Paste this into Codex:

```text
Resume the blAIne-compAInion integration using a temporary build-only Dockerfile with an explicit two-job compiler limit.

The previous attempt was interrupted because the standard AzerothCore Dockerfile executes its build with:

  -j $(($(nproc) + 1))

The Docker-driver builder ignored the requested CPU affinity for nproc purposes. No final image, container, database, backup, auth row, runtime service, or source change resulted.

Authoritative source:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-compainion

Expected core HEAD:
  34a8bd6655c02448d3da6195dcd00647f634dde3

Expected module:
  modules/mod-compainion
  branch main
  commit fca1d10c6b26790834b00a1fe19ae4a21ad2386b

Compose directory:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/compainion

Build log directory:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/compainion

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

  /home/deck/bin/docker buildx build
  --builder rootless
  --progress plain
  --load

Tags:

  blaine-ac-compainion-db-import:34a8bd6655c0-compfca1d10c6b26
  blaine-ac-compainion-worldserver:34a8bd6655c0-compfca1d10c6b26

Write complete new timestamped logs under:

  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/compainion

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

This keeps the two-job safety limit without altering the authoritative AzerothCore or module repositories.

## Assistant

This is the **same second failed build report** we already reviewed—the `cpuset-cpus=0` attempt that still launched excessive compiler jobs. It is not the result from the temporary `Dockerfile.j2` prompt. fileciteturn8file0

No new damage occurred:

- No images were completed.
- No databases were started or initialized.
- Shared auth was untouched.
- No realm services were started.
- The module itself compiled and linked before Codex interrupted the larger build.

The next valid output should mention creating:

```text
/tmp/blaine-compainion-build-j2/Dockerfile.j2
```

and show a diff replacing the Dockerfile’s dynamic `-j` expression with exactly:

```text
-j 2
```

Run the temporary-Dockerfile prompt from my previous message, or send its completion report if that task has already finished.

## Assistant

The actual module and images are good:

- Both `db-import` and `worldserver` images built successfully with `-j 2`.
- `mod-compainion` compiled and linked without warnings.
- Binary inspection verified the loader chain reaches `AddCompAInionScripts()`.
- The failure occurred before AzerothCore’s database importer ran because the mounted `etc` and `logs` directories were not writable by container UID/GID `1000:1000`.
- Shared auth was only read; realm ID `6` was not registered. fileciteturn9file0

Paste this into Codex:

:::writing{variant="document" id="59372"}
Resume the controlled blAIne-compAInion integration after the runtime-directory permission failure.

Do not rebuild either image. Both images have already built successfully and passed module-loader validation.

Authoritative project root:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore

Compose directory:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/compainion

Database directory:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/compainion

Runtime directory:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/compainion

Expected images:

  blaine-ac-compainion-db-import:34a8bd6655c0-compfca1d10c6b26
  Image ID:
  sha256:2754d934ab573dce3d094d515452ad745505248b15a804dd23be42ad2d803da3

  blaine-ac-compainion-worldserver:34a8bd6655c0-compfca1d10c6b26
  Image ID:
  sha256:c327af0f75e54620f0fdaae9aaab5a87cf6619a0622c39786e73585b316019a3

Realm identity:

  Name: blAIne-compAInion
  Realm ID: 6
  Port: 8090
  Client build: 12340

CURRENT SAFE-STOP STATE

Expected current state:

- Vanilla shared-auth database: running and healthy
- CompAInion database: running and healthy
- CompAInion db-import: exited with code 1
- Vanilla authserver: stopped
- Original Vanilla worldserver: stopped
- CompAInion worldserver: not started
- Other derived realms: stopped
- Shared realmlist: unchanged, IDs 1–5 only
- No CompAInion world or character schemas were imported
- CompAInion mysql/ contains only MySQL system initialization from the failed attempt

The previous db-import failed before running AzerothCore because:

  /azerothcore/env/dist/etc
  /azerothcore/env/dist/logs

were not writable by container UID/GID 1000:1000.

OBJECTIVE

1. Correct only the CompAInion runtime-directory ownership and permissions.
2. Reset only the new CompAInion database storage to a pristine first-initialization state.
3. Rerun db-import exactly once.
4. Validate the module SQL and clean character database.
5. Create required backups.
6. Register realm ID 6 transactionally in shared auth.
7. Start shared authserver and CompAInion worldserver.
8. Leave the realm running for the first in-game module test.

SAFETY

- Use `/home/deck/bin/docker` for every Docker command.
- Never print passwords, `.env` contents, or complete database connection strings.
- Do not rebuild images.
- Do not edit source, module code, Dockerfiles, Compose, runtime configuration contents, or Git history.
- Do not modify or start the original Vanilla worldserver.
- Do not start Faction Free, Wargoblin, ARAC, or Ultimate.
- Do not modify clients, Realm Control, the web dashboard, systemd, Steam, addons, GlueXML, or active client symlinks.
- Stop on any unexpected path, ownership anomaly, database collision, SQL error, or startup failure.

PRECONDITION RECHECK

Verify:

1. Both expected images exist with the exact expected IDs.
2. Shared realmlist still has IDs 1–5 only.
3. Realm ID 6, name blAIne-compAInion, and port 8090 remain unused.
4. Port 8090 is unbound.
5. No CompAInion worldserver exists or is running.
6. The failed db-import container exited before executing AzerothCore.
7. The CompAInion database contains no `acore_world` or `acore_characters` schemas.
8. All unrelated realm services remain stopped.

PERMISSION CORRECTION

Inspect the ownership and modes used by the proven ARAC and Ultimate runtime `etc` and `logs` directories.

Correct only:

  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/compainion/etc
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/compainion/logs

Requirements:

- Container UID/GID 1000:1000 must be able to create, copy, modify, and remove files inside both mounted directories.
- Apply ownership recursively to the CompAInion `etc` and `logs` trees only.
- Preserve all existing configuration file contents.
- Use directory and file modes consistent with the working ARAC/Ultimate runtime pattern.
- Keep the module configuration readable and writable by UID 1000.
- Do not loosen permissions globally or use mode 777.
- Verify write access using a temporary file as UID 1000, then remove the test file.
- Report ownership and modes before and after without displaying configuration contents.

PRISTINE DATABASE RESET

Because this is the first initialization and db-import never ran, reset only the CompAInion database.

1. Remove the failed CompAInion db-import container.
2. Stop the CompAInion database container.
3. Remove the stopped CompAInion database container.
4. Before deleting anything, resolve and print the exact target directory and verify it is exactly:

   /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/compainion/mysql

5. Verify it is not a symlink and is underneath the authoritative project root.
6. Remove only the contents beneath that exact `mysql/` directory.
7. Do not remove the `mysql/` directory itself.
8. Do not touch:
   - Vanilla database storage
   - shared auth data
   - another realm’s database
   - CompAInion `initdb/`
   - backups
9. Verify the CompAInion `mysql/` directory is empty.
10. Recreate and start only the CompAInion database service.
11. Wait for it to become healthy.
12. Confirm it contains only MySQL system schemas before db-import.

Do not stop the already-running shared Vanilla auth database unless a concrete requirement makes that necessary.

DB-IMPORT RETRY

Run the existing CompAInion db-import image exactly once through Compose:

- no build;
- no dependencies beyond the already healthy database services;
- update mask 6;
- complete timestamped runtime log;
- require exit code 0.

Do not manually import module SQL.

After db-import succeeds, verify:

### World database

- `acore_world` exists.
- `creature_template.entry = 900000` exists.
- Its name is exactly `blAIne-compAInion`.
- Its ScriptName is exactly `npc_compainion_follower`.
- `creature_template_model` contains entry 900000 with display ID 6074.
- Command table contains exactly:
  - `compainion`
  - `compainion summon`
  - `compainion dismiss`
- Command security permits ordinary players.
- `updates` records `mod_compainion_001.sql` as a module update.
- There are no duplicate or malformed module rows.

### Character database

- `acore_characters` exists.
- It contains the initialized schema.
- The player-character count is zero.
- No accounts, characters, items, mail, guilds, or copied realm data were imported.

### Isolation

- The CompAInion database service does not contain `acore_auth`.
- Shared auth was not updated by db-import.
- Original Vanilla world and character databases remain unchanged.

Stop immediately if any validation fails.

BACKUPS

After successful db-import validation and before changing shared auth:

1. Create a complete timestamped compressed backup of shared `acore_auth`.
2. Store it in the established shared-auth backup hierarchy.
3. Create a SHA-256 checksum.
4. Validate the gzip archive.
5. Record path, checksum, and size without exposing credentials.

Create timestamped compressed baseline backups of:

- CompAInion `acore_world`
- CompAInion `acore_characters`

For each:

- create SHA-256;
- validate gzip;
- record path, checksum, and size.

REALM REGISTRATION

Re-run the shared-auth collision check immediately before insertion.

Insert realm ID 6 transactionally using the established local values:

- id = 6
- name = blAIne-compAInion
- address = 127.0.0.1
- localAddress = 127.0.0.1
- localSubnetMask = 255.255.255.0
- port = 8090
- icon = 0
- flag = 2
- timezone = 1
- allowedSecurityLevel = 0
- population = 0
- gamebuild = 12340

Requirements:

- Do not use `REPLACE`.
- Do not delete or overwrite another row.
- Use an explicit transaction.
- Verify affected-row count.
- Query and report the completed row after commit.
- If an identical row already exists unexpectedly, verify every field and do not duplicate it.
- Stop if ID 6, the name, or port belongs to anything else.

STARTUP

Start only:

- existing Vanilla shared authserver;
- CompAInion worldserver.

Keep running:

- Vanilla shared-auth database;
- Vanilla shared authserver;
- CompAInion database;
- CompAInion worldserver.

The CompAInion db-import container must remain exited successfully.

Keep stopped:

- original Vanilla worldserver;
- Faction Free;
- Wargoblin;
- ARAC;
- Ultimate.

STARTUP AUDIT

Verify:

- shared authserver reaches ready state;
- CompAInion worldserver connects to:
  - shared auth;
  - its own world database;
  - its own character database;
- realm ID 6 is accepted;
- port 8090 is listening on 127.0.0.1;
- worldserver reaches normal ready state;
- `mod-compainion` is loaded;
- `CompAInion.Enable = 1` is active;
- no missing `npc_compainion_follower` binding;
- no missing display model or creature template;
- no command help/security warning;
- no updater failure;
- no database connection failure;
- no assertion, crash, or restart loop.

FINAL STATE

Leave the required four services running for testing:

- blaine-ac-vanilla-wotlk-database
- blaine-ac-vanilla-wotlk-authserver
- blaine-ac-compainion-database
- blaine-ac-compainion-worldserver

PLAYER TEST STEPS

Provide these concise instructions:

1. Launch the existing Vanilla WotLK client/profile.
2. Log in normally.
3. Select `blAIne-compAInion`.
4. Create or enter a character.
5. Run `.compainion`.
6. Run `.compainion summon`.
7. Confirm the follower appears.
8. Move and confirm it follows.
9. Run summon again and confirm duplicate rejection.
10. Run `.compainion dismiss`.

FINAL REPORT

Return:

- precondition results;
- permission ownership/modes before and after;
- exact database-reset actions;
- db-import command, exit code, and log path;
- module SQL verification;
- clean-character and auth-isolation verification;
- backup paths, checksums, and sizes;
- realmlist before and after;
- services started;
- final container states;
- listener verification;
- startup-log audit;
- warnings or deviations;
- exact rollback procedure;
- player test instructions.

Confirm explicitly:

- no image rebuild occurred;
- no source or configuration content changed;
- original Vanilla world/characters remained unchanged;
- unrelated realms remained stopped;
- no client or control-plane files changed;
- nothing was committed or pushed.

End with exactly one of:

READY FOR IN-GAME COMPAINION TEST

or

COMPAINION INTEGRATION FAILED
:::

This should be the final infrastructure correction before the first in-game test.

## Assistant

The infrastructure phase succeeded. The dedicated **blAIne-compAInion** realm is now live and ready for its first in-game test:

- Shared authserver is running on `127.0.0.1:3724`.
- CompAInion worldserver is running on `127.0.0.1:8090`.
- Realm ID `6` is registered as **blAIne-compAInion**.
- `mod-compainion` loaded successfully.
- Creature entry `900000`, display `6074`, and all three commands are installed.
- The worldserver reached ready state with an empty error log.
- All unrelated realm worldservers remain stopped. fileciteturn10file0

## Test it now

Launch the existing **Vanilla WotLK client/profile**. At the realm list, select **blAIne-compAInion** and create a new test character.

Once in the world, run these individually:

```text
.compainion
```

Then:

```text
.compainion summon
```

Check that:

- A humanoid named **blAIne-compAInion** appears nearby.
- It is selectable but cannot be attacked.
- It follows as you move.
- Other players would be able to see it.

Run summon again and confirm it rejects the duplicate:

```text
.compainion summon
```

Then dismiss it:

```text
.compainion dismiss
```

Report exactly what appears in chat and what the follower does after the first `.compainion summon`. We will test logout, teleport, death, and restart only after basic summon/follow/dismiss works.

## User

[Image attachment]

the only thing I see is that the character screen is messed up a little bit, but I was able to make a toon, log in, summon, can't resummon, and I dismissed it. that all worked just perfectly

## Assistant

That is a successful first in-game test.

Verified

## User

we need better abreviated commands like .cs and .cd or something instead of spelling out .compainion summon etc.

## Assistant

Agreed. The command set should be:

```text
.cs                     summon
.cd                     dismiss
.compainion              help/status
.compainion summon       long-form alias
.compainion dismiss      long-form alias
```

The long forms should remain for compatibility and documentation. `.c` is too broad and collision-prone.

Use this Codex task:

```text
Add concise command aliases to blAIne-compAInion milestone 0.1.

Authoritative module repository:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/modules/mod-compainion

Expected branch:
  main

Expected current commit:
  fca1d10c6b26790834b00a1fe19ae4a21ad2386b

Dedicated realm source:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-compainion

Dedicated realm module clone:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-compainion/modules/mod-compainion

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

## User

I feel like we can make better use of codex. that is a minor change. we should do that but we should also go ahead and prepare the internal storage for the stable build work

## Assistant

Agreed. The alias change is too small to justify an isolated Codex cycle. We should combine it with:

1. Implementing and deploying `.cs` and `.cd`.
2. Rebuilding and updating the live CompAInion realm.
3. Verifying the aliases without disturbing the working long commands.
4. Auditing internal storage and Steam game usage.
5. Creating the internal stable-runtime directory structure, relocation map, deployment manifest, promotion procedure, and rollback design.
6. Making **no game deletions and no stable payload copy yet**.

The stable copy should happen only after `.cs` and `.cd` pass in-game.

Paste this into Codex:

```text
Perform two coordinated workstreams for blAIne-compAInion:

A. Add, deploy, and validate concise player command aliases.
B. Prepare the Steam Deck internal storage architecture for a later stable deployment.

Do not delete games and do not promote the working realm to internal storage during this pass.

AUTHORITATIVE PROJECT

External authoritative root:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore

Authoritative module repository:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/modules/mod-compainion

Expected module branch:
  main

Expected module commit:
  fca1d10c6b26790834b00a1fe19ae4a21ad2386b

Dedicated realm source:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-compainion

Dedicated realm module clone:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-compainion/modules/mod-compainion

CompAInion Compose directory:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/compainion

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

- Use `/home/deck/bin/docker` for every Docker operation.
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

  /home/deck/Azerothcore

Before creating anything:

- verify it does not already contain unrelated data;
- verify it is on internal storage;
- verify the selected deployment model fits with operational headroom.

Use this candidate unless a concrete filesystem or collision issue makes it unsuitable. If unsuitable, stop and propose a better exact internal path rather than improvising silently.

B5. NON-DESTRUCTIVE INTERNAL SCAFFOLD

Only if the path is safe and sufficient space exists, create an empty deployment scaffold:

  /home/deck/Azerothcore/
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

  /run/media/deck/blAIne-476GB-SAM/Azerothcore/deployments/internal-steamdeck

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

This uses Codex for a complete deployment checkpoint rather than spending a run only adding two command aliases.

## User

and this will make my local storage persisitant through steam os updates correct?

## Assistant

Yes—with one important boundary.

The planned internal deployment root, `/home/deck/Azerothcore`, is inside the Steam Deck’s persistent user-data partition. Normal SteamOS image updates replace the read-only operating-system image but are designed to preserve user data under `/home/deck`. Valve specifically warns that modifications made to the system image, such as packages installed through `pacman`, may be wiped by updates; that is why we are keeping the realm, configuration, launcher support, and deployment tooling out of the system partition. citeturn482102search4

Our final deployment will therefore keep persistent components in locations such as:

```text
/home/deck/Azerothcore
/home/deck/.local/bin
/home/deck/.config/systemd/user
/home/deck/.local/share/...
```

It will avoid depending on manually installed files under locations such as:

```text
/usr
/etc
/opt
```

Normal SteamOS updates should not remove the internal CompAInion deployment. However, a **factory reset or SteamOS re-image does erase installed games, applications, and personal data**. Valve’s “Repair SteamOS” option attempts to preserve games and personal content, but a full re-image explicitly wipes them. Hardware failure would also remain a risk. citeturn316708search10

The Codex task currently running only **audits and prepares** the persistent structure. It does not yet copy or activate the stable realm. After the alias test passes, the promotion task will place the complete runtime under `/home/deck`, eliminate required external-drive paths, verify checksums, and confirm the realm can start with the Samsung drive disconnected.

## User

and then codex is now going through to determine what EXACTLY is being used so that the server and client can function and moving only the necessary components?

## Assistant

Yes, with one correction: **the Codex task is currently auditing and mapping exactly what is required, but it is not moving the working payload yet.**

It is determining:

- Which Docker images are actually required.
- Which database directories hold shared auth and CompAInion data.
- Which runtime configuration and module files are required.
- Which DBC, map, vmap, and mmap files the worldserver uses.
- Which WoW client files are required.
- How the client profile, addons, `realmlist.wtf`, Steam shortcut, Proton prefix, Realm Control, dashboard, and systemd service currently depend on external-drive paths.
- Which files are development-only and should **not** be copied.
- The exact size and internal-space requirement for the minimal functional deployment.

It will then create the deployment manifest and relocation matrix that define precisely:

```text
external source → internal destination → checksum → ownership → mode → verification
```

It is **not yet** doing these actions:

- Copying the WoW client.
- Copying the databases.
- Changing Docker bind mounts.
- Changing Steam launch paths.
- Switching Realm Control or the dashboard.
- Activating the internal version.
- Deleting games.

That separation is intentional. First Codex proves what is required. After `.cs` and `.cd` pass in-game, the next promotion task will stage only the manifest-listed components internally, verify them, switch the runtime paths, and test the entire server and client with the Samsung drive disconnected.

So the final internal deployment will not be a blind copy of the external AzerothCore project. It should contain only the components required to:

1. Start the shared authentication database and authserver.
2. Start the CompAInion database and worldserver.
3. Launch the appropriate WoW client.
4. Log in and select the CompAInion realm.
5. Preserve characters and database state.
6. Operate Realm Control and the dashboard.
7. Recover or roll back the release.

The source repositories, intake files, build caches, quarantine data, experimental realms, and other development material remain on the external drive.

## Assistant

Both workstreams completed successfully. fileciteturn11file0

## Alias deployment

The live CompAInion realm now includes:

```text
.cs   → summon
.cd   → dismiss
```

The existing long commands remain intact. The module is committed at:

```text
ae3c79a52f35d96c1ccdd40a56a25616b606ce65
```

The revised worldserver is running normally with zero restarts and an empty runtime error log.

Test these in order:

```text
.cs
.cs
.cd
.cd
.compainion summon
.compainion dismiss
```

## Internal deployment preparation

Codex audited the actual server, database, client, Docker, Steam, launcher, Proton, addon, control-plane, and filesystem dependencies. It created:

```text
/home/deck/Azerothcore/
```

with only the empty deployment scaffold. No client, database, or runtime payload has been copied yet.

Internal storage currently has about **879 GB available**. The recommended deployment model—server runtime, complete client, and two database backup generations—requires approximately **39.6 GB** including growth and operational headroom. No games need to be removed.

## One issue before promotion

The generated manifest currently selects this as the stable client source:

```text
private/clients/profiles/worgoblin
```

That should not be promoted blindly.

CompAInion does not require the Worgoblin client patch, and the character-selection screen already showed broken race icons. The Worgoblin profile is therefore a likely source of unnecessary client modifications.

Before copying the stable client internally, we should:

1. Complete the `.cs` and `.cd` test.
2. Audit the client files causing the broken character screen.
3. Create a dedicated `compainion` client profile from the clean Vanilla client.
4. Materialize the shared addons into that profile.
5. Confirm no Worgoblin race patch or unrelated MPQ is present.
6. Update the internal deployment manifest to use the verified CompAInion profile.
7. Then perform the actual internal promotion.

The server-side deployment plan is ready. The client source needs that final correction before anything is copied.

## User

YES, THAT FUCKING WORKS! ok. I uninstalled several games, there should be plenty of room

## Assistant

Good. The alias deployment is now verified stable, and storage is no longer the limiting factor.

The next pass should do two things in one controlled workflow:

1. Create and test a dedicated **clean CompAInion client profile** so the broken character screen is not carried forward.
2. Promote only the verified server, database, data, client, and control components to `/home/deck/Azerothcore`.

Do **not** use the Worgoblin client profile as the stable CompAInion client source.

Paste this into Codex:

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

  /run/media/deck/blAIne-476GB-SAM/Azerothcore

INTERNAL STABLE ROOT

  /home/deck/Azerothcore

DEPLOYMENT CONTROLS

  /run/media/deck/blAIne-476GB-SAM/Azerothcore/deployments/internal-steamdeck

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

- Use `/home/deck/bin/docker` for all Docker commands.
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

  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/profiles
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/worgoblin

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

  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/profiles/compainion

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

  /home/deck/Azerothcore/staging/<release-id>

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

  /home/deck/bin/docker compose config --quiet

Confirm the service list contains no Vanilla worldserver and no unrelated derived realm.

================================================================
PHASE 8 — ATOMIC ACTIVATION
================================================================

Only after staged verification succeeds:

1. Rename the staged release to:

   /home/deck/Azerothcore/releases/<release-id>

2. Atomically activate:

   /home/deck/Azerothcore/current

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

   /home/deck/Azerothcore/shared/client/compainion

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

The correct stopping point is likely **READY FOR CLEAN CLIENT TEST** first. After you confirm the character screen is fixed, Codex can complete or finalize the internal cutover.

## User

I do want ALL servers available on the steam deck, did you understand that?

## Assistant

No. My last promotion plan was too narrow because it treated **CompAInion as the only realm to deploy internally**.

The correct requirement is:

- Vanilla WotLK
- Faction Free
- Worgoblin
- ARAC
- Ultimate
- blAIne-compAInion

All six must be installed on the Steam Deck’s internal storage, persistent through normal SteamOS updates, and available through Realm Control. The external Samsung drive remains the development workspace, but it must not be required to run any stable realm or client.

“Available” should mean each realm has its internal:

- Worldserver image
- World and character databases
- Runtime configuration
- Logs and backups
- Required server data
- Realm-specific client profile and patches
- Realm Control and dashboard registration

They will continue sharing one internal Vanilla authentication database and authserver. They do not all need to run continuously, but Realm Control must be able to start one realm, several realms, or all six without the external drive attached.

Do **not** run the previous Codex promotion prompt as written. It would deploy only shared auth plus CompAInion. The corrected internal deployment must use the audited **all-six-realm model**, which Codex already estimated at roughly **64.7 GB including the client, database backup allowance, growth, and operational headroom**. You have far more space than required.

The clean CompAInion client correction still needs to happen, but it is only one part of the larger deployment:

- Vanilla gets its clean client profile.
- Faction Free gets its appropriate profile.
- Worgoblin retains its required client patch.
- ARAC retains its required client modifications.
- Ultimate gets its own eventual profile.
- CompAInion gets a clean profile without the Worgoblin race patch.

The next Codex prompt must therefore stage and promote **all six realm runtimes, all six database sets, all required client profiles, shared authentication, Realm Control, and the dashboard** to internal storage.

## User

tha'ts fine, we can do this as a test run. then we can figure out what is needed for the rest of the servers and make sure I free up enough space for it after

## Assistant

That works.

We will treat the **CompAInion internal promotion as the pilot deployment**, not the final architecture. It will prove:

- Internal server and database cutover
- Internal client launch
- SteamOS-update-persistent paths
- Checksum and release activation
- Rollback
- Operation with the Samsung drive disconnected

The pilot must still use a layout that can later add:

```text
Vanilla
Faction Free
Worgoblin
ARAC
Ultimate
CompAInion
```

So Codex should not create a CompAInion-specific dead end. Shared assets such as server data, clients, backups, Docker images, control-plane files, and authentication should remain reusable by the other realms.

After the pilot passes, Codex can audit each remaining realm individually to determine:

- Exact database size
- Exact image requirements
- Runtime configuration
- Required client patch/profile
- Shared versus realm-specific files
- Additional internal-space requirement

Then we can decide whether more games need removal. Given the previous audit showed roughly **879 GB free before your additional uninstallations**, space is already unlikely to be a problem.

The immediate sequence remains:

1. Build the clean CompAInion client profile.
2. Test its character screen.
3. Promote CompAInion and shared auth internally.
4. Disconnect the Samsung drive and verify server/client operation.
5. Use the proven promotion process for the other five realms.

## User

[Image attachment]

this is my current available space on my internal drive

## Assistant

Yes. **863.0 GiB free** is more than enough.

Based on Codex’s prior estimates:

- CompAInion pilot with client and two backup generations: about **40 GB**
- Estimated all-six-realm deployment with client, backups, database growth, and 20% headroom: about **65 GB**

Even allowing for substantially more client profiles, database growth, logs, release generations, and imperfect estimates, you have several hundred gigabytes of margin.

The plan remains:

1. Use CompAInion as the internal deployment pilot.
2. Verify clean client, internal server operation, persistence, rollback, and external-drive independence.
3. Measure each remaining realm precisely.
4. Promote Vanilla, Faction Free, Worgoblin, ARAC, and Ultimate using the proven process.

Codex should record **863 GiB free** as the new pre-promotion storage baseline. There is no current need to uninstall anything else.

## Assistant

The pilot is staged correctly and stopped at the right checkpoint. Nothing internal has been activated yet. fileciteturn12file0

What changed:

- A clean CompAInion client profile was created from the verified 3.3.5a build `12340`.
- The Worgoblin `patch-A.MPQ`, patched `Wow.exe`, GlueXML changes, race-selection textures, and ARAC patch were excluded.
- The shared Steam launcher link now resolves to:

```text
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/profiles/compainion
```

- The internal release is fully staged at:

```text
/home/deck/Azerothcore/staging/20260721-102019-compainion
```

- The staged payload is about `21.45 GB`.
- Full checksum, ownership, mode, symlink, Compose, and external-runtime-path validation passed.
- Databases have not been moved.
- `/home/deck/Azerothcore/current` is still inactive.
- The working external servers remain running.

## Test now

Launch the existing Steam WoW shortcut.

Confirm these three things:

1. Open character creation and verify the race icons are no longer blank or damaged.
2. Log into **blAIne-compAInion** using the existing character.
3. Run:

```text
.cs
.cd
```

Once you confirm that the character screen and commands work, the next Codex pass will:

- take fresh database backups;
- populate the internal MySQL state safely;
- activate the staged internal release;
- switch the active client and required control paths;
- verify startup entirely from `/home/deck/Azerothcore`;
- prepare the final test with the Samsung drive disconnected.

## User

yes it worked. one thing I want though is I want the default resolution to be 2560 x 1440 120Hz, unless I'm in gaming mode. if I'm in gaming mode, I'm not using it on my external monitor. so yes. lets make sure that's part of this next pass please

## Assistant

Yes. I’m treating that as a hard requirement for the activation pass:

- **Desktop Mode + your external monitor:** `2560×1440 @ 120 Hz`
- **Gaming Mode:** untouched; use the Steam Deck’s handheld display behavior
- Configuration stored under `/home/deck`, not the SteamOS system image
- No transient `xrandr`-only fix
- No changes to Gamescope or Gaming Mode display settings

Valve treats Desktop Mode as a normal PC environment, while Gaming Mode manages displays separately, so isolating the configuration to KDE Desktop Mode is the correct design. citeturn239933search0turn239933search4

Use this for the next Codex pass:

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

  /run/media/deck/blAIne-476GB-SAM/Azerothcore

INTERNAL ROOT

  /home/deck/Azerothcore

STAGED RELEASE

  /home/deck/Azerothcore/staging/20260721-102019-compainion

CORE COMMIT

  34a8bd6655c02448d3da6195dcd00647f634dde3

MODULE COMMIT

  ae3c79a52f35d96c1ccdd40a56a25616b606ce65

GENERAL RULES

- Use /home/deck/bin/docker for every Docker operation.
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

   /run/media/deck/blAIne-476GB-SAM/Azerothcore/deployments/internal-steamdeck/verify-release.sh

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
- /home/deck/Azerothcore/backups/cutover/<timestamp>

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

  /home/deck/Azerothcore/state/mysql/shared-auth
  /home/deck/Azerothcore/state/mysql/compainion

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

  /home/deck/Azerothcore/state/secrets/database.env

Requirements:

- mode 0600;
- owned by deck;
- no credentials printed in logs or final report;
- values derived from the working external configuration without exposing them.

================================================================
PHASE 5 — RENDER INTERNAL RUNTIME
================================================================

Create and validate:

  /home/deck/Azerothcore/state/runtime/shared-auth/etc
  /home/deck/Azerothcore/state/runtime/shared-auth/temp
  /home/deck/Azerothcore/state/runtime/compainion/etc
  /home/deck/Azerothcore/logs/shared-auth
  /home/deck/Azerothcore/logs/compainion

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

  /home/deck/Azerothcore/current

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

  /home/deck/.local/bin/blaine-desktop-display

and a KDE Desktop Mode autostart entry under:

  /home/deck/.config/autostart/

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

   /home/deck/.local/state/blaine/display/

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

  /home/deck/Azerothcore/shared/client/compainion

Required active target:

  /home/deck/Azerothcore/shared/client/current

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

The external monitor must actually advertise a suitable 1440p/120 mode through the current cable or dock. Codex should verify that rather than forcing an unsafe custom mode.

## User

I have to keep changing the fucking resolution. it can handle it

## Assistant

You’re right. The display **already runs at 2560×1440, 120 Hz** when you select it manually. The issue is persistence, not hardware capability.

Codex should treat the mode as verified and:

- Capture the exact KDE mode ID while it is available.
- Set it as the external monitor’s saved Desktop Mode profile.
- Reapply it automatically after Plasma login, monitor reconnection, dock reconnection, and display detection delays.
- Retry if KDE briefly fails to enumerate the mode during startup.
- Leave Gaming Mode completely untouched.

Replace the display section of the previous Codex prompt with this:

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

  /home/deck/.local/bin/blaine-desktop-display

Create a KDE autostart entry under:

  /home/deck/.config/autostart/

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

    /home/deck/.local/state/blaine/display/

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

That directs Codex to **fix the recurring reset**, rather than debating whether the display supports the resolution.

## User

it's already running

## Assistant

Then let it finish. Do not interrupt the current Codex run.

When it reports back, I’ll check whether it actually:

- set Desktop Mode to `2560×1440 @ 120 Hz`;
- created persistent KDE reapplication under `/home/deck`;
- left Gaming Mode untouched;
- completed the internal CompAInion cutover safely.

If it stops because it claims the display mode is unavailable, we will correct that specific step afterward—the mode is already proven working.

## User

seems like it shouldn't be this difficult to make this work on my local machine. and doing stuff, just to roll it back is extremely inefficient, except for token usage.

## Assistant

You’re right. This was overengineered.

The rollback protected the working external server, but the failure was only a **single mount-path mistake**:

```text
Compose expected:
/home/deck/Azerothcore/shared/server-data

Verified data actually existed at:
/home/deck/Azerothcore/releases/20260721-102019-compainion/shared/server-data
```

That mismatch should have been detected before startup. Instead, the process bundled staging, database migration, activation, display persistence, client switching, control-plane changes, and rollback policy into one oversized operation. That created unnecessary checks, duplicated work, and excessive token use.

Nothing important was lost:

- The external server is working again.
- The internal databases are already restored and validated.
- The internal runtime configuration already exists.
- The internal release payload is intact.
- Fresh backups exist internally and externally.
- The only failed component was the server-data mount. fileciteturn13file0

The next pass should **not rebuild, restage, restore databases again, or repeat the entire audit**. It should:

1. Point the internal worldserver at the existing verified server-data directory.
2. Start the preserved internal databases and servers.
3. Verify login and `.cs`/`.cd`.
4. Switch the internal client.
5. Handle the Desktop Mode resolution as a separate small task.
6. Leave the external deployment available as fallback until the disconnected-drive test passes.

Use this much narrower Codex instruction:

```text
Resume the existing internal CompAInion deployment. Do not repeat staging,
backups, database restoration, client audit, image builds, or storage inventory.

Existing preserved release:
  /home/deck/Azerothcore/releases/20260721-102019-compainion

Existing internal databases:
  /home/deck/Azerothcore/state/mysql/shared-auth
  /home/deck/Azerothcore/state/mysql/compainion

Existing rendered runtime:
  /home/deck/Azerothcore/state/runtime

Root cause of the failed activation:
  The CompAInion Compose mounted:
    /home/deck/Azerothcore/shared/server-data
  but the verified server data is located at:
    /home/deck/Azerothcore/releases/20260721-102019-compainion/shared/server-data

Perform only these actions:

1. Verify the preserved server-data directory contains dbc, maps, vmaps, and mmaps.
2. Make the internal stable runtime use that verified data.
   Prefer a stable symlink:
     /home/deck/Azerothcore/shared/server-data
       -> /home/deck/Azerothcore/releases/20260721-102019-compainion/shared/server-data
   Do not duplicate the 3.23 GB payload.
3. Verify the symlink resolves internally and contains no external-drive dependency.
4. Recreate /home/deck/Azerothcore/current as an atomic symlink to the preserved release.
5. Start only the internal shared-auth database, CompAInion database, authserver,
   and CompAInion worldserver.
6. Verify database health, RealmID 6, character count 1, port 3724, port 8090,
   world readiness, zero restart loop, and empty fatal errors.
7. If healthy, switch the internal active-client link to the already staged clean
   CompAInion client. Do not rebuild or recopy it.
8. Do not modify Realm Control, dashboard, systemd, or Steam unless required for
   the immediate internal client launch.
9. Do not perform another rollback merely because a noncritical later task fails.
   Keep the healthy internal server running and report the remaining issue.
10. Do not work on display settings in this pass.

If the internal server cannot start after correcting the data path, stop and report
the exact new error without repeating prior work.

End with:
READY FOR INTERNAL LOGIN TEST
or

## User

I want to test the realm without the drive attached and start transferring the rest of the servers over. lets make sure THAT is the priority

## Assistant

Agreed. The order is now:

1. **Get CompAInion running entirely from internal storage.**
2. **Verify zero active Samsung-drive dependencies.**
3. **Have you disconnect the Samsung drive and test login, character persistence, `.cs`, and `.cd`.**
4. **Immediately begin staging the other five realms internally using the proven layout.**
5. Display persistence and cosmetic control-plane work come afterward.

The preserved internal databases, runtime configuration, client, release, and backups are already valid. The previous failure was only the incorrect server-data mount path. fileciteturn13file0

Use this focused Codex task:

```text
PRIORITY: complete the internal CompAInion disconnected-drive test, then begin
transferring the remaining five realms to internal storage.

Do not repeat completed audits, builds, backups, database restores, client creation,
storage inventories, or source validation unless a specific current-state check fails.

Do not work on display resolution in this pass.

EXTERNAL AUTHORITATIVE ROOT

  /run/media/deck/blAIne-476GB-SAM/Azerothcore

INTERNAL ROOT

  /home/deck/Azerothcore

PRESERVED INTERNAL RELEASE

  /home/deck/Azerothcore/releases/20260721-102019-compainion

PRESERVED INTERNAL DATABASES

  /home/deck/Azerothcore/state/mysql/shared-auth
  /home/deck/Azerothcore/state/mysql/compainion

PRESERVED INTERNAL RUNTIME

  /home/deck/Azerothcore/state/runtime/shared-auth
  /home/deck/Azerothcore/state/runtime/compainion

PRESERVED INTERNAL CLIENT

  /home/deck/Azerothcore/releases/20260721-102019-compainion/shared/client/compainion

KNOWN FAILURE

The previous internal worldserver failed only because Compose mounted:

  /home/deck/Azerothcore/shared/server-data

while the verified data was located at:

  /home/deck/Azerothcore/releases/20260721-102019-compainion/shared/server-data

The external working deployment was restored. The internal databases and release were
preserved and validated.

GENERAL RULES

- Use /home/deck/bin/docker for all Docker commands.
- Never print secrets.
- Do not rebuild images.
- Do not rerun db-import.
- Do not restore databases again.
- Do not copy live MySQL datadirs.
- Do not prune Docker.
- Do not delete games.
- Do not push or tag.
- Do not modify source repositories.
- Do not work on KDE resolution, Gaming Mode, or display automation.
- Do not roll back a healthy internal CompAInion runtime merely because a later
  unrelated-realm staging task fails.
- Keep all unrelated realm worldservers stopped during the CompAInion activation test.

================================================================
PHASE 1 — CORRECT THE INTERNAL SHARED ASSET PATHS
================================================================

1. Verify this existing directory contains complete verified server data:

   /home/deck/Azerothcore/releases/20260721-102019-compainion/shared/server-data

2. Require:

   - dbc
   - maps
   - vmaps
   - mmaps
   - Cameras if present
   - data-version if present

3. Create the reusable internal shared-data generation link:

   /home/deck/Azerothcore/shared/server-data

   pointing to:

   /home/deck/Azerothcore/releases/20260721-102019-compainion/shared/server-data

4. Use an atomic symlink replacement.
5. Do not duplicate the 3.23 GB server-data payload.
6. Verify the target remains entirely under /home/deck/Azerothcore.
7. Verify no broken links and no /run/media dependency.

Create the reusable internal CompAInion client link:

   /home/deck/Azerothcore/shared/client/compainion

pointing to:

   /home/deck/Azerothcore/releases/20260721-102019-compainion/shared/client/compainion

Create:

   /home/deck/Azerothcore/shared/client/current

pointing to the internal CompAInion client.

Verify:

- Wow.exe hash:
  aa63a5750d60ef16746c686b3d5e26876d98953eab08b1c026cd0faf78e88cb8
- realmlist is 127.0.0.1;
- AddOns are materialized internally;
- no Worgoblin patch-A;
- no ARAC patch-Z;
- no external symlinks.

================================================================
PHASE 2 — ACTIVATE THE PRESERVED RELEASE
================================================================

1. Verify:

   /home/deck/Azerothcore/current

   is still only the empty inactive scaffold directory.

2. Remove only that verified empty directory.
3. Create an atomic current symlink pointing to:

   /home/deck/Azerothcore/releases/20260721-102019-compainion

4. Validate the preserved internal Compose files with the existing internal secret:

   /home/deck/Azerothcore/state/secrets/database.env

5. Confirm Compose mounts:

   /home/deck/Azerothcore/shared/server-data

and that the path resolves to the verified internal release data.

6. Confirm there are no:

   - build sections;
   - source contexts;
   - external-drive bind mounts;
   - unrelated realm services.

================================================================
PHASE 3 — SWITCH FROM EXTERNAL TO INTERNAL SERVICES
================================================================

The known-working external services are currently running.

Stop only:

1. blaine-ac-compainion-worldserver
2. blaine-ac-vanilla-wotlk-authserver
3. blaine-ac-compainion-database
4. blaine-ac-vanilla-wotlk-database

Verify ports 3724 and 8090 are free.

Start only the preserved internal services:

1. blaine-ac-stable-shared-auth-database
2. blaine-ac-stable-compainion-database
3. blaine-ac-stable-shared-authserver
4. blaine-ac-stable-compainion-worldserver

Do not start db-import.

Validate:

- both databases healthy;
- restart count remains zero;
- shared database contains acore_auth;
- CompAInion database contains acore_world and acore_characters;
- CompAInion database has no acore_auth;
- Realm ID 6 exists;
- character count is 1;
- creature 900000 uses display 6074;
- commands cs, cd, compainion, compainion summon, and compainion dismiss exist;
- both module updates remain recorded;
- mod_compainion.conf is enabled;
- worldserver reaches ready;
- maps load successfully;
- port 3724 listens on loopback;
- port 8090 listens on loopback;
- no restart loop;
- no fatal, assertion, missing map, SQL, model, command, or database errors.

If this phase fails, report the exact new error. Do not repeat old work automatically.

================================================================
PHASE 4 — ACTIVATE THE INTERNAL CLIENT
================================================================

Preserve the current Steam shortcut and shared-launcher values before changing anything.

Prefer keeping the established shared-link architecture.

Make the existing Steam WoW shortcut launch the internal clean client through:

  /home/deck/Azerothcore/shared/client/current/Wow.exe

with working directory:

  /home/deck/Azerothcore/shared/client/current/

Update the Steam shortcut only if necessary.

Do not point Steam back through an external-drive link.

Verify:

- shortcut target;
- working directory;
- Wow.exe hash;
- Proton prefix AppID 3143007011 remains internal;
- realmlist is 127.0.0.1;
- no active client path resolves under /run/media.

Do not change addons or client content during this phase.

================================================================
PHASE 5 — EXTERNAL-DRIVE INDEPENDENCE AUDIT
================================================================

Scan every active CompAInion dependency:

- current release link;
- Compose files;
- server-data link;
- runtime configuration;
- database datadirs;
- logs;
- secret file;
- active client link;
- Steam shortcut;
- Proton prefix;
- Docker image storage.

Require zero active references to:

  /run/media/
  blAIne-476GB-SAM

Historical provenance files inside release metadata may retain source paths but must
not be executable runtime dependencies.

Use process and open-file inspection to determine whether anything still actively
uses the Samsung mount.

Do not unmount the Samsung drive automatically.

Leave the healthy internal services running.

Provide the user this exact manual test checkpoint:

1. Close any file manager or terminal currently browsing the Samsung drive.
2. Safely unmount or disconnect the Samsung drive.
3. Confirm the drive is absent.
4. Launch WoW through Steam.
5. Log in using the shared account.
6. Select blAIne-compAInion.
7. Enter the existing character.
8. Confirm the character is present.
9. Run `.cs`.
10. Run `.cd`.
11. Log out and back in once.
12. Confirm the internal services remain running.

End this phase with:

READY FOR INTERNAL DISCONNECTED-DRIVE TEST

Do not restore the external deployment after reaching this checkpoint.

================================================================
PHASE 6 — BEGIN TRANSFERRING THE OTHER FIVE REALMS
================================================================

After the internal CompAInion runtime is healthy, begin preparing these realms for
internal deployment:

1. Vanilla WotLK
2. Faction Free
3. Worgoblin
4. ARAC
5. Ultimate

This phase begins transfer preparation and immutable staging. It does not activate
their worldservers yet.

For each realm, determine from the existing external deployment:

- realm ID;
- port;
- Compose path;
- current image tag and image ID;
- database path;
- runtime configuration path;
- database size;
- character count;
- required module configuration;
- required client profile;
- realm-specific client patches;
- whether the required Docker image is already internal;
- external absolute-path dependencies.

Reuse the already-internal shared assets whenever correct:

- shared authserver;
- acore_auth;
- server data;
- Docker storage;
- Proton prefix;
- clean baseline client content.

Do not create redundant copies of shared server data.

Create internal staging roots:

  /home/deck/Azerothcore/staging/vanilla-wotlk
  /home/deck/Azerothcore/staging/faction-free
  /home/deck/Azerothcore/staging/worgoblin
  /home/deck/Azerothcore/staging/arac
  /home/deck/Azerothcore/staging/ultimate

For each realm:

1. Render a no-build internal Compose definition.
2. Remove source contexts and BuildKit cache references.
3. Point to internal paths only.
4. Preserve the realm’s exact ID and port:
   - Vanilla: ID 1, port 8085
   - Faction Free: ID 2, port 8086
   - Worgoblin: ID 3, port 8087
   - ARAC: ID 4, port 8088
   - Ultimate: ID 5, port 8089
5. Create a realm-specific relocation manifest.
6. Create a database backup plan.
7. Identify the exact client source/profile.
8. Verify realm-specific patches are not mixed into other profiles.
9. Calculate the exact additional internal space required.

Begin copying only immutable, verified, realm-specific runtime/client material that is
already clearly classified.

Do not copy live database datadirs.

Fresh database backups and logical restoration for the five realms should occur only
in their later controlled cutover steps.

Do not start any of these five worldservers during this pass.

If one realm has ambiguous client or module requirements, mark that realm blocked and
continue preparing the others. Do not disturb the healthy internal CompAInion runtime.

================================================================
FINAL REPORT
================================================================

Report first:

COMPAINION INTERNAL STATUS

- current release target;
- server-data target;
- internal client target;
- exact running containers;
- ports;
- character count;
- image IDs;
- external dependency scan;
- Steam shortcut target;
- readiness for physical Samsung-drive disconnection.

Then report:

REMAINING REALM TRANSFER STATUS

For Vanilla, Faction Free, Worgoblin, ARAC, and Ultimate include:

- current external size;
- expected additional internal size;
- image availability;
- database backup status;
- runtime staging status;
- client profile status;
- blockers;
- next cutover action.

Explicitly confirm:

- CompAInion remained internal and healthy during later staging;
- the external deployment was not restarted after internal success;
- no display work occurred;
- no games were removed;
- Docker was not pruned;
- no source repositories were copied;
- no unrelated worldserver was started;
- nothing was pushed or tagged.

End with exactly:

READY FOR INTERNAL DISCONNECTED-DRIVE TEST

or, if the internal CompAInion runtime cannot be made healthy:

INTERNAL COMPAINION ACTIVATION FAILED
```

## User

lets do it

## Assistant

Run the focused Codex prompt directly above.

The stopping point is:

```text
READY FOR INTERNAL DISCONNECTED-DRIVE TEST
```

Do not disconnect the Samsung drive until Codex reaches that exact checkpoint and confirms:

- Internal CompAInion containers are healthy.
- The client launches from `/home/deck/Azerothcore`.
- No active path references `/run/media/`.
- Ports `3724` and `8090` are listening.
- The remaining five realms have begun internal staging without being started.

Send me Codex’s complete report when it finishes.

## User

I moved locations. please give me the prompt again

## Assistant

Paste this into Codex. Moving locations does not change the deployment plan; Codex should verify the current mount and service state before making changes.

```text
PRIORITY: complete the internal CompAInion disconnected-drive test, then begin
transferring the remaining five realms to internal storage.

Do not repeat completed audits, builds, backups, database restores, client creation,
storage inventories, or source validation unless a specific current-state check fails.

Do not work on display resolution in this pass.

EXTERNAL AUTHORITATIVE ROOT

  /run/media/deck/blAIne-476GB-SAM/Azerothcore

INTERNAL ROOT

  /home/deck/Azerothcore

PRESERVED INTERNAL RELEASE

  /home/deck/Azerothcore/releases/20260721-102019-compainion

PRESERVED INTERNAL DATABASES

  /home/deck/Azerothcore/state/mysql/shared-auth
  /home/deck/Azerothcore/state/mysql/compainion

PRESERVED INTERNAL RUNTIME

  /home/deck/Azerothcore/state/runtime/shared-auth
  /home/deck/Azerothcore/state/runtime/compainion

PRESERVED INTERNAL CLIENT

  /home/deck/Azerothcore/releases/20260721-102019-compainion/shared/client/compainion

KNOWN FAILURE

The previous internal worldserver failed only because Compose mounted:

  /home/deck/Azerothcore/shared/server-data

while the verified data was located at:

  /home/deck/Azerothcore/releases/20260721-102019-compainion/shared/server-data

The external working deployment was restored. The internal databases and release were
preserved and validated.

GENERAL RULES

- Use /home/deck/bin/docker for all Docker commands.
- Never print secrets.
- Do not rebuild images.
- Do not rerun db-import.
- Do not restore databases again.
- Do not copy live MySQL datadirs.
- Do not prune Docker.
- Do not delete games.
- Do not push or tag.
- Do not modify source repositories.
- Do not work on KDE resolution, Gaming Mode, or display automation.
- Do not roll back a healthy internal CompAInion runtime merely because a later
  unrelated-realm staging task fails.
- Keep all unrelated realm worldservers stopped during the CompAInion activation test.
- Because the machine has changed physical locations, verify current mounts, Docker
  state, and active services before changing anything.
- If the Samsung drive is not mounted at the authoritative path, do not guess another
  source path. Internal CompAInion activation may continue from preserved internal
  assets, but remaining-realm staging must be deferred until the drive is reconnected.

================================================================
PHASE 0 — CURRENT-STATE CHECK
================================================================

Verify:

1. /home/deck/Azerothcore exists.
2. The preserved release exists.
3. Both preserved internal MySQL datadirs exist.
4. The rendered internal runtime exists.
5. The internal secret file exists with mode 0600.
6. The Samsung drive mount is either:
   - present at the authoritative path; or
   - explicitly recorded as unavailable.
7. Record current relevant Docker containers.
8. Record whether ports 3724 and 8090 are currently occupied.
9. Confirm the current external or internal active state before stopping anything.

Do not rerun prior storage, client, or source audits.

================================================================
PHASE 1 — CORRECT THE INTERNAL SHARED ASSET PATHS
================================================================

1. Verify this existing directory contains complete verified server data:

   /home/deck/Azerothcore/releases/20260721-102019-compainion/shared/server-data

2. Require:

   - dbc
   - maps
   - vmaps
   - mmaps
   - Cameras if present
   - data-version if present

3. Create the reusable internal shared-data generation link:

   /home/deck/Azerothcore/shared/server-data

   pointing to:

   /home/deck/Azerothcore/releases/20260721-102019-compainion/shared/server-data

4. Use an atomic symlink replacement.
5. Do not duplicate the 3.23 GB server-data payload.
6. Verify the target remains entirely under /home/deck/Azerothcore.
7. Verify no broken links and no /run/media dependency.

Create the reusable internal CompAInion client link:

   /home/deck/Azerothcore/shared/client/compainion

pointing to:

   /home/deck/Azerothcore/releases/20260721-102019-compainion/shared/client/compainion

Create:

   /home/deck/Azerothcore/shared/client/current

pointing to the internal CompAInion client.

Verify:

- Wow.exe SHA-256:
  aa63a5750d60ef16746c686b3d5e26876d98953eab08b1c026cd0faf78e88cb8
- realmlist is 127.0.0.1;
- AddOns are materialized internally;
- no Worgoblin patch-A;
- no ARAC patch-Z;
- no external symlinks.

================================================================
PHASE 2 — ACTIVATE THE PRESERVED RELEASE
================================================================

1. Inspect:

   /home/deck/Azerothcore/current

2. If it is the previously restored empty inactive scaffold directory:
   - verify it is empty;
   - remove only that empty directory.

3. If it is already the correct internal release symlink:
   - leave it unchanged.

4. Otherwise stop and report the unexpected current-path state.

5. Atomically create current pointing to:

   /home/deck/Azerothcore/releases/20260721-102019-compainion

6. Validate the preserved internal Compose files with the existing internal secret:

   /home/deck/Azerothcore/state/secrets/database.env

7. Confirm Compose mounts:

   /home/deck/Azerothcore/shared/server-data

and that the path resolves to the verified internal release data.

8. Confirm there are no:

   - build sections;
   - source contexts;
   - external-drive bind mounts;
   - unrelated realm services.

================================================================
PHASE 3 — SWITCH FROM EXTERNAL TO INTERNAL SERVICES
================================================================

Determine whether the known-working external services are currently running.

If running, stop only:

1. blaine-ac-compainion-worldserver
2. blaine-ac-vanilla-wotlk-authserver
3. blaine-ac-compainion-database
4. blaine-ac-vanilla-wotlk-database

If already stopped, do not treat that as an error.

Verify ports 3724 and 8090 are free before starting the internal services.

Start only:

1. blaine-ac-stable-shared-auth-database
2. blaine-ac-stable-compainion-database
3. blaine-ac-stable-shared-authserver
4. blaine-ac-stable-compainion-worldserver

Do not start db-import.

Validate:

- both databases healthy;
- restart count remains zero;
- shared database contains acore_auth;
- CompAInion database contains acore_world and acore_characters;
- CompAInion database has no acore_auth;
- Realm ID 6 exists;
- character count is 1;
- creature 900000 uses display 6074;
- commands cs, cd, compainion, compainion summon, and compainion dismiss exist;
- both module updates remain recorded;
- mod_compainion.conf is enabled;
- worldserver reaches ready;
- maps load successfully;
- port 3724 listens on loopback;
- port 8090 listens on loopback;
- no restart loop;
- no fatal, assertion, missing map, SQL, model, command, or database errors.

If this phase fails, report the exact new error. Do not repeat completed work
automatically.

================================================================
PHASE 4 — ACTIVATE THE INTERNAL CLIENT
================================================================

Preserve the current Steam shortcut and shared-launcher values before changing anything.

Prefer keeping the established shared-link architecture.

Make the existing Steam WoW shortcut launch the internal clean client through:

  /home/deck/Azerothcore/shared/client/current/Wow.exe

with working directory:

  /home/deck/Azerothcore/shared/client/current/

Update the Steam shortcut only if necessary.

Do not point Steam through an external-drive link.

Verify:

- shortcut target;
- working directory;
- Wow.exe hash;
- Proton prefix AppID 3143007011 remains internal;
- realmlist is 127.0.0.1;
- no active client path resolves under /run/media.

Do not change addons or client content during this phase.

================================================================
PHASE 5 — EXTERNAL-DRIVE INDEPENDENCE AUDIT
================================================================

Scan every active CompAInion dependency:

- current release link;
- Compose files;
- server-data link;
- runtime configuration;
- database datadirs;
- logs;
- secret file;
- active client link;
- Steam shortcut;
- Proton prefix;
- Docker image storage.

Require zero active references to:

  /run/media/
  blAIne-476GB-SAM

Historical provenance files inside release metadata may retain source paths but must
not be executable runtime dependencies.

Use process and open-file inspection to determine whether anything still actively
uses the Samsung mount.

Do not unmount the Samsung drive automatically.

Leave the healthy internal services running.

================================================================
PHASE 6 — BEGIN TRANSFERRING THE OTHER FIVE REALMS
================================================================

Run this phase only if:

- internal CompAInion is healthy; and
- the Samsung drive is currently mounted at the authoritative path.

If the Samsung drive is unavailable, skip this phase without disturbing internal
CompAInion and report that remaining-realm staging is waiting for reconnection.

Prepare these realms for internal deployment:

1. Vanilla WotLK
2. Faction Free
3. Worgoblin
4. ARAC
5. Ultimate

This phase performs inventory, internal configuration rendering, and immutable staging.
It does not activate their worldservers.

For each realm, determine from the existing external deployment:

- realm ID;
- port;
- Compose path;
- current image tag and image ID;
- database path;
- runtime configuration path;
- database size;
- character count;
- required module configuration;
- required client profile;
- realm-specific client patches;
- whether the required Docker image is already internal;
- external absolute-path dependencies.

Reuse the already-internal shared assets whenever technically correct:

- shared authserver;
- acore_auth;
- server data;
- Docker storage;
- Proton prefix;
- clean baseline client content.

Do not create redundant copies of shared server data.

Create internal staging roots:

  /home/deck/Azerothcore/staging/vanilla-wotlk
  /home/deck/Azerothcore/staging/faction-free
  /home/deck/Azerothcore/staging/worgoblin
  /home/deck/Azerothcore/staging/arac
  /home/deck/Azerothcore/staging/ultimate

For each realm:

1. Render a no-build internal Compose definition.
2. Remove source contexts and BuildKit cache references.
3. Point to internal paths only.
4. Preserve the exact realm ID and port:
   - Vanilla: ID 1, port 8085
   - Faction Free: ID 2, port 8086
   - Worgoblin: ID 3, port 8087
   - ARAC: ID 4, port 8088
   - Ultimate: ID 5, port 8089
5. Create a realm-specific relocation manifest.
6. Create a database backup and logical-restoration plan.
7. Identify the exact client source/profile.
8. Verify realm-specific patches are not mixed into other profiles.
9. Calculate exact additional internal space required.
10. Verify whether required Docker images are already stored internally.

Begin copying only immutable, verified, realm-specific runtime and client material
that is already clearly classified.

Do not copy live database datadirs.

Do not start any of these five worldservers.

If one realm has ambiguous client or module requirements, mark that realm blocked and
continue preparing the others. Do not disturb healthy internal CompAInion.

================================================================
PHASE 7 — MANUAL DISCONNECTED-DRIVE CHECKPOINT
================================================================

After internal CompAInion is healthy and any safe remaining-realm staging is complete,
provide the user this exact manual test:

1. Close any file manager or terminal currently browsing the Samsung drive.
2. Safely unmount or disconnect the Samsung drive.
3. Confirm the drive is absent.
4. Launch WoW through Steam.
5. Log in using the shared account.
6. Select blAIne-compAInion.
7. Enter the existing character.
8. Confirm the character is present.
9. Run `.cs`.
10. Run `.cd`.
11. Log out and back in once.
12. Confirm the internal services remain running.

Do not restore the external deployment after reaching this checkpoint.

================================================================
FINAL REPORT
================================================================

Report first:

COMPAINION INTERNAL STATUS

- current release target;
- server-data target;
- internal client target;
- exact running containers;
- ports;
- character count;
- image IDs;
- external dependency scan;
- Steam shortcut target;
- readiness for physical Samsung-drive disconnection.

Then report:

REMAINING REALM TRANSFER STATUS

For Vanilla, Faction Free, Worgoblin, ARAC, and Ultimate include:

- current external size;
- expected additional internal size;
- image availability;
- database backup status;
- runtime staging status;
- client profile status;
- blockers;
- next cutover action.

Explicitly confirm:

- CompAInion remained internal and healthy during later staging;
- the external deployment was not restarted after internal success;
- no display work occurred;
- no games were removed;
- Docker was not pruned;
- no source repositories were copied;
- no unrelated worldserver was started;
- nothing was pushed or tagged.

End with exactly one of:

READY FOR INTERNAL DISCONNECTED-DRIVE TEST

or

INTERNAL COMPAINION ACTIVATION FAILED
```
