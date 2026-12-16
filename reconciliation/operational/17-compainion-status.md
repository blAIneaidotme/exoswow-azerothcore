# blAIne-compAInion Status — historical reconciliation

- New Markdown `extracted_chats/Azerothcore/blAIne-compAInion Status_6a691c86-7914-83e8-b419-04fbca3a22bb.md` blob `5211beb2f3c3ea9687a4804bd542c261c2df595e`; raw blob `c7e070cc915e99da612bfad8c50a496a537c9f83`.
- Original Markdown `exported_chats/blAIne-compAInion Status_6a691c86-7914-83e8-b419-04fbca3a22bb.md` blob `f03eb535571a49d22d2cf5d1ec0a5b9057019806`; raw blob `23325a499f2a5b6e6c082ef9ab7d41b31864083c` in original repo.
- 91/91 new and 120/120 old Markdown entries matched raw node text; raw active/total nodes 246/246 new, 246/246 old; 246 shared IDs. Older tool/progress details retained in source.
- 0 new / 0 old fenced blocks; 0 distinct new / 0 distinct old. 0 older-exclusive distinct fenced blocks; 0 blocks withheld conservatively or outside scope. Screenshot binaries not recovered; no visual revalidation.

## Findings

Milestone 0.2 compile/deployment succeeded but combat failed repeatedly; user confirmed summon/follow only. Removal of UNIT_FLAG_PACIFIED alone insufficient. Diagnostics demonstrated combat relationships and legality checks passed while ordinary-creature status rejected AttackStart; owner-bound player-controlled flag correction then confirmed successful melee by user. Roles vs combat profiles vs loadouts vs stances separated; one stable companion ID, future roster, four companions concept only. 0.3A user confirms passive/aggressive/defensive, commands, recall/persistence tests; repeated false level-up animation fixed by initial owner level before AddToMap, user confirmed restart/repeated summon. Codex remote safety stop: origin was local checkout not GitHub. User created actual mod and addon repos. Preserve seven narrative Codex prompts, user test evidence and denied guesses. No exhaustive lifecycle, tank/healer or roster/LLM implemented.

## Original repository comparison

Original mod-compainion README matches 0.3A manual verification, stable companion identity, config and SQL. Existing CompAInion.cpp/SQL remain authoritative implementation. Later addon repository separate. Do not overwrite current module with earlier diagnostic or speculative role design.

## Narrative Codex prompts — historical, not approved to rerun

### Message 4 (raw node `897a61af-4029-5089-9b72-974c11a85356`)

We are continuing development of the AzerothCore server-side module **blAIne-compAInion**.

Authoritative development workspace:

`[local-project-path]`

CompAInion test realm:

`[local-project-path]`

Module repository:

`[local-project-path]`

The module’s technical slug must remain `mod-compainion`. The user-facing name is **blAIne-compAInion**.

## Verified existing milestone

Milestone 0.1 already works in-game:

- `.cs` summons the companion.
- `.cd` dismisses it.
- The long-form `.compainion summon` and `.compainion dismiss` commands remain available.
- The companion recognizes and follows its owner.
- Duplicate summons are rejected.
- Creature entry `900000` uses `npc_compainion_follower`.
- Do not regress this behavior.

## Objective

Implement **milestone 0.2: safe basic combat participation**.

The companion should:

1. Assist only when its owner enters combat with a valid hostile target.
2. Attack the owner’s current hostile target.
3. Never initiate combat independently.
4. Ignore friendly, dead, invalid, inaccessible, or otherwise illegal targets.
5. Stop attacking when the target dies, becomes invalid, or combat ends.
6. Return to following its owner after combat.
7. Remain associated exclusively with its owner.
8. Use conservative level and stat scaling suitable for testing without becoming overpowered.
9. Handle owner death, companion death, dismissal, logout, teleport/map change, and disconnect safely.
10. Avoid leaving orphaned creatures, stale ownership state, or duplicate companions.
11. Preserve all existing summon, duplicate-rejection, follow, dismiss, and command-alias behavior.

This milestone is only the reliable baseline combat loop. Do not implement Tank/Healer/DPS role selection, equipment, inventory, an addon interface, race/class selection, or LLM functionality yet.

## Required workflow

Begin with read-only inspection:

- Check Git status in both the AzerothCore realm repository and the nested module repository.
- Inspect the complete current module implementation, configuration, SQL, README, and recent commit history.
- Inspect the applicable AzerothCore APIs and existing core/module examples before selecting hooks or creature-AI behavior.
- Identify any existing user changes and preserve them.
- Confirm the current build and runtime arrangement rather than reconstructing it from assumptions.

Before editing, report:

- The current implementation state.
- The proposed combat state machine.
- The files that need modification.
- Any important AzerothCore lifecycle or ownership risks.
- Whether milestone 0.2 requires a database migration or can remain entirely in C++ and configuration.

Then implement the smallest maintainable change that satisfies the objective.

## Engineering constraints

- Keep combat authority server-side.
- Prefer standard AzerothCore creature AI, ownership, combat, and lifecycle APIs.
- Do not patch AzerothCore core files if this can be implemented within `mod-compainion`.
- Do not alter Vanilla, shared authentication, unrelated realms, or unrelated databases.
- Do not copy character data between realms.
- Do not add third-party dependencies.
- Do not use unsafe raw pointers or create ownership state that can outlive the corresponding game objects.
- Do not silently guess an API when the installed AzerothCore source can be inspected.
- Keep configurable values in `mod_compainion.conf.dist` where appropriate.
- Update the README to describe milestone 0.2 behavior and its current limitations.
- Add or update module SQL only if genuinely required.
- Follow the existing module’s naming and formatting conventions.

## Validation

After implementation:

1. Run the module’s code-format/style checks.
2. Reconfigure or rebuild through the established CompAInion build workflow as required.
3. Confirm `mod-compainion` is included in the worldserver module graph.
4. Start only the services needed for the CompAInion test realm.
5. Examine startup logs for module, script, configuration, SQL, and creature-template errors.
6. Do not claim in-game success without an actual in-game test performed by me.
7. Provide a concise manual test checklist covering:
   - Summon and normal follow
   - Duplicate-summon rejection
   - Owner attacks a hostile target
   - Companion joins combat
   - Target dies
   - Companion returns to owner
   - Owner changes targets
   - Owner leaves combat
   - Owner dies
   - Companion dies
   - Teleport or map change
   - Dismiss during combat
   - Logout with companion active
   - Re-login and summon again
   - Existing short and long commands

Commit only the module repository changes after automated validation passes. Use a focused milestone 0.2 commit message and report the exact commit hash. Leave the realm’s parent repository untouched unless a necessary tracked integration change is identified and explained first.

Work autonomously through inspection, implementation, build validation, and preparation for the manual in-game test. Stop and explain the evidence if an actual blocker requires my decision.

### Message 18 (raw node `04b8f736-f11f-5a16-95d4-bcc67c101020`)

The deployed blAIne-compAInion milestone 0.2 has failed its first in-game combat test.

Verified behavior:

- `.cs` successfully summons the companion.
- The companion follows its owner normally.
- The player selects and attacks a hostile creature.
- The player enters combat.
- The companion does not help fight at all.

Treat milestone 0.2 as failed and diagnose the actual cause.

Authoritative module repository:

`[local-project-path]`

Failed milestone commit:

`3b26994b6eb806b179282170f0913c1dca441738`

Active test image:

`blaine-ac-compainion-worldserver:milestone-0.2-validation`

## Required diagnosis

Inspect the milestone 0.2 implementation, especially:

- The AI update loop and assistance timer
- Owner resolution
- Owner combat-state detection
- Owner target and victim resolution
- The “direct combat with owner” requirement
- Hostility and legal-attack predicates
- Map, phase, visibility, line-of-sight, accessibility and distance checks
- Calls intended to transition the creature from follow movement into combat
- Whether the selected AzerothCore hooks and APIs behave as assumed for a player attacking a normal hostile creature

Determine which exact condition prevents combat assistance.

Do not merely remove several validation checks and hope it works. Add temporary, narrowly scoped diagnostic logging or a GM-accessible diagnostic command that reports the decision path for the owner’s selected target. It should reveal:

- Whether the AI update loop runs
- Whether an owner is resolved
- Whether the owner is considered in combat
- The owner’s selected target GUID
- The owner’s active victim or combat opponent
- Whether the target is considered directly engaged with the owner
- Each eligibility predicate’s pass/fail result
- Whether `AttackStart` or its equivalent is reached
- Whether chase and melee execution begin

Keep diagnostics rate-limited so the server log is not flooded.

## Fix requirements

Once the failed predicate or transition is proven:

- Make the smallest evidence-based correction.
- The companion must assist a normal hostile creature after its owner begins fighting it.
- It must not attack merely because the owner selected an unengaged hostile target.
- It must never independently select another enemy.
- Preserve summon, follow, duplicate rejection, dismissal and cleanup behavior.
- Preserve the rule that the owner initiates combat.
- Use the AzerothCore source and existing working creature-AI examples to verify the correct API behavior.
- Remove temporary noisy diagnostics after proving the cause, or retain only a disabled configuration-controlled diagnostic facility if it has ongoing value.
- Do not change databases, shared authentication, Vanilla or unrelated realms.

## Validation and deployment

After implementing the fix:

1. Run codestyle and `git diff --check`.
2. Perform the full warnings-enabled rebuild.
3. Verify module inclusion and clean worldserver startup.
4. Commit the fix separately with a focused message.
5. Build a new uniquely tagged image.
6. Perform a controlled cutover of only `blaine-ac-stable-compainion-worldserver`.
7. Preserve all databases, mounts, configuration and unrelated services.
8. Confirm the running container uses the new image and reaches `WORLD: World Initialized`.
9. Leave the realm running for another in-game test.

Do not claim the combat behavior is fixed based only on compilation or startup. Report:

- The proven root cause
- The failed condition or incorrect API assumption
- The exact code correction
- The new commit hash
- The new image tag and ID
- The active container ID
- Any temporary diagnostic command or logging I must use
- A short retest sequence

The retest must begin with:

1. `.cs`
2. Select an unengaged hostile creature and confirm no attack.
3. Attack that creature.
4. Confirm whether the companion joins combat.
5. Kill the creature and confirm the companion returns to follow.

### Message 24 (raw node `99791de8-2e9d-5125-a075-6441177ddfe8`)

The second in-game milestone 0.2 test failed.

Observed behavior:

- `.cs` summons successfully.
- The companion follows normally.
- I select and attack a hostile creature.
- The companion does absolutely nothing except continue following.
- It does not approach, chase, swing at, or damage the enemy.

Commit `f79d4873f3bb7848dd73bee778990287ca0b24af` removed a real pacification blocker, but it was not proven to be the sole root cause. Do not describe milestone 0.2 as fixed.

## Objective

Capture the follower AI’s complete live decision path while I reproduce the failure in-game. Do not perform another speculative production fix first.

Repository:

`[local-project-path]`

Active container:

`blaine-ac-stable-compainion-worldserver`

## Instrumentation requirements

Add temporary, configuration-controlled, rate-limited diagnostics for the summoned companion. During a combat attempt, record:

- AI `UpdateAI` execution
- Companion GUID
- Owner resolution and owner GUID
- Owner alive/dead state
- Owner `IsInCombat()` result
- Owner selected-target GUID
- Owner victim GUID, if any
- Relevant owner combat-manager references or attackers
- Candidate target GUID and type
- Whether the candidate is the owner’s selected target, victim, attacker, or combat reference
- Direct-engagement predicate result
- Hostility result
- Legal-attack result
- Target alive state
- Same-map and same-phase results
- Visibility result
- Line-of-sight result
- Accessibility/pathing result
- Distance
- Companion react state
- Companion unit flags, including pacification
- Current movement-generator type
- Current companion victim
- The exact rejection reason when engagement does not occur
- Whether `AttackStart` is reached
- State immediately after `AttackStart`
- Whether `UpdateVictim()` succeeds afterward
- Whether chase starts
- Whether the melee-ready/attack execution path is reached

Log state transitions and rejection reasons, not an unrestricted message every 250 ms. The output must still be sufficient to identify the first failed condition.

## Workflow

1. Inspect the implementation and AzerothCore player combat APIs.
2. Add the temporary instrumentation.
3. Build a uniquely tagged diagnostic image.
4. Deploy only the CompAInion worldserver, preserving all databases, mounts, shared authentication, configuration and unrelated services.
5. Enable the diagnostics.
6. Confirm clean startup.
7. Tell me when the diagnostic realm is ready.
8. Then stop and wait while I perform this exact reproduction:
   - `.cs`
   - Select an unengaged hostile creature.
   - Attack it and remain in combat for approximately ten seconds.
   - Kill it or leave combat.
9. After I tell you the test is complete, inspect the resulting server log.
10. Identify the first failed decision or state transition using the captured runtime evidence.

Do not implement or deploy the behavioral fix until the live diagnostic evidence has been collected and analyzed. Do not remove the diagnostics before collecting that evidence. Do not claim a root cause based solely on source inspection, compilation, startup, flags, or assumptions about AzerothCore API behavior.

Once the evidence is available, report:

- Whether `UpdateAI` ran
- Whether the owner was detected as in combat
- How AzerothCore represented the player’s live opponent
- Which candidate target was selected
- The first predicate or transition that failed
- The relevant diagnostic log lines
- The smallest evidence-based correction

Wait for my approval before applying that correction.

### Message 42 (raw node `fc977ec9-2312-5da7-87a8-a07f7cb4812b`)

Continue development of the AzerothCore server-side module **blAIne-compAInion**.

Authoritative module repository:

`[local-project-path]`

Current combat-fix commit:

`6f20d47645e66b60fb0544a6a96dd83e6aa436ab`

## Verified in-game result

The latest player-controlled correction passed its core in-game test:

- `.cs` summoned the companion.
- Its name color visibly changed after becoming player-controlled.
- It remained passive toward a merely selected hostile creature.
- After the owner attacked, the companion successfully joined combat and punched the target.

Treat this as verification of the basic engagement and melee path, but not yet verification of every death, teleport, logout, distance, line-of-sight, dismissal, or target-switching edge case.

## Milestone 0.3A objective

Implement the durable **companion identity, role/profile foundation, and stance-control system** for exactly one active companion per player.

Do not implement a full party, multiple active companions, an addon interface, or complete class ability kits in this milestone.

The architecture must distinguish:

- **Role:** Tank, Healer, or DPS
- **Combat profile:** The specific behavior and class-style kit
- **Loadout:** Weapons, equipment appearance, spells, resources, and tuning
- **Stance:** Passive, Defensive, or Aggressive
- **Runtime instance:** The currently summoned creature
- **Persistent companion:** The durable record that will eventually belong to a roster

DPS must not be modeled as inherently melee. The profile layer must eventually support:

- Melee physical DPS
- Ranged physical DPS
- Ranged caster DPS
- Hybrid profiles later

## Phase 1: reconcile milestone 0.2

Before editing:

1. Inspect both the realm and nested module Git status and recent history.
2. Preserve all existing user work.
3. Inspect the successful diagnostic log and confirm the player-controlled follower reached `AttackStart`, chase, victim update, and melee execution.
4. Reconcile the temporary diagnostic instrumentation:
   - Retain it only if it is cleanly configuration-controlled and useful.
   - Default diagnostic logging to disabled.
   - Do not leave unconditional or noisy logging.
5. Confirm the current source state corresponding to the deployed successful image.
6. Inspect existing AzerothCore pet/minion, command, characters-database, equipment-display, spellcasting, and AI-reaction patterns before designing the new foundation.

## Persistent identity foundation

Create a durable companion record appropriate for eventual expansion to a roster.

Although only one companion may be owned/active in this milestone, do not design the data as one set of fields directly embedded against the owner with no companion identity.

The durable model should include at minimum:

- Stable companion ID
- Owner character GUID
- Roster slot or equivalent future-safe ordering field
- Role
- Combat profile
- Stance
- Creation and update metadata where appropriate

Use the correct AzerothCore database domain for per-character companion state. Follow the module updater conventions already used by the installed core. Use a module-owned table name that will not collide with AzerothCore or other modules.

For milestone 0.3A:

- Enforce only one persistent and one active companion per player.
- Make the schema capable of supporting additional roster entries later.
- Existing players without a record must receive a safe default record when appropriate.
- Default role: `DPS`
- Default profile: `basic-melee`
- Default stance: `Defensive`
- Summoning must load the persistent record.
- Changing stance must persist.
- Never copy or alter unrelated character data.

If a database migration is required:

- Back up the affected database first.
- Validate backup integrity.
- Apply the change through the established module database-updater mechanism.
- Do not manually patch only the live database.
- Do not reset or recreate any database.

## Stance behavior

Implement these independently of role and profile:

### Passive

- Never automatically joins combat.
- Never independently acquires a target.
- May attack only after a valid explicit attack command.
- Returns to following when its commanded target is no longer valid.

### Defensive

- This is the default.
- Preserve the currently verified behavior: assist only after the owner directly engages a valid hostile target.
- Never independently pull another creature.
- Never select a replacement enemy on its own.

### Aggressive

- May autonomously acquire a valid hostile target within a configurable acquisition radius.
- Must remain within a configurable leash distance of its owner.
- Must not select neutral, friendly, dead, invalid, inaccessible, out-of-phase, out-of-LOS, evading, crowd-controlled, or otherwise illegal targets.
- Must not attack targets claimed by unrelated players when AzerothCore exposes a reliable ownership/tap check.
- Must stop and return when no eligible target remains or the leash is exceeded.
- This stance must require explicit player selection and must never be the default.

Reuse the corrected player-controlled legal-attack semantics. Preserve `UNIT_FLAG_NON_ATTACKABLE` and the established runtime pacification correction.

## Commands

Add discoverable long-form commands:

- `.compainion stance`
- `.compainion stance passive`
- `.compainion stance defensive`
- `.compainion stance aggressive`
- `.compainion attack`
- `.compainion follow`
- `.compainion role`
- `.compainion profile`

Required behavior:

- `stance` reports the current stance.
- `role` reports the current role.
- `profile` reports the current combat profile.
- `attack` orders the active companion to attack the owner’s currently selected valid hostile target, including while Passive.
- `follow` immediately cancels the companion’s current combat, clears threat/chase state, and recalls it to the owner.
- Clearly define and document how `follow` prevents immediate reacquisition while Aggressive. Do not allow it to cancel combat and then instantly select the same target again.
- Invalid or unavailable arguments must produce useful help rather than silently falling back.

Do not add short aliases without first checking for collisions. Preserve `.cs`, `.cd`, and all existing long-form commands.

In milestone 0.3A, `role` and `profile` are reporting/foundation commands. Do not pretend Tank, Healer, or caster behavior exists before those profiles are implemented. The only implemented combat profile remains `basic-melee`, classified as DPS.

## Future profile compatibility

Design the profile interface so later milestones can add profiles such as:

- `warrior-protection` → Tank
- `priest-holy` → Healer
- `warrior-arms` or `rogue` → melee DPS
- `hunter` → ranged physical DPS
- `mage` or `warlock` → ranged caster DPS

Do not implement those complete profiles yet. Do not hard-code the stance engine specifically around melee movement, rage, mana, or one class.

## Configuration

Add documented configuration values where appropriate, including:

- Aggressive acquisition radius
- Owner leash distance
- Diagnostic logging default
- Any safe recall/reacquisition suppression interval

Validate ranges and provide conservative defaults.

## Safety and lifecycle requirements

All stance and persistence behavior must remain safe across:

- Duplicate summon attempts
- Dismissal
- Dismissal during combat
- Companion death
- Owner death
- Logout/disconnect
- Same-map teleport
- Map change
- Target death
- Owner target switch
- Distance or LOS loss
- Server restart

No orphaned creatures, stale runtime GUIDs, duplicate persistent records, or duplicate active companions may remain.

## Validation and delivery

After implementation:

1. Run module codestyle and `git diff --check`.
2. Perform the established warnings-enabled build.
3. Confirm `mod-compainion` remains in the static worldserver graph.
4. Validate any migration against the correct database type.
5. Commit the module changes with a focused milestone 0.3A message.
6. Build a uniquely tagged image.
7. Perform a controlled cutover of only the CompAInion worldserver.
8. Preserve the database, mounts, shared authentication, and unrelated realm services.
9. Confirm clean world initialization and inspect startup logs.
10. Leave the realm running for manual in-game testing.
11. Do not claim stance behavior works in-game until I verify it.

Report:

- The persistent model and why it is future-safe
- Exact stance semantics
- Command behavior
- Migration and backup results
- Commit hash
- Image tag and ID
- Container ID
- Any known limitations
- A concise manual test sequence covering Passive, explicit Attack, Follow/recall, Defensive, Aggressive, persistence after resummoning, and the existing milestone 0.2 lifecycle behavior

Stop and explain before proceeding only if the installed AzerothCore APIs or database-updater layout make the requested persistence model unsafe or materially different from this design.

### Message 66 (raw node `d4e99b23-08bf-5e13-b556-c28637520d67`)

Milestone 0.3A passed its core in-game stance test:

- Passive correctly prevents automatic assistance.
- Aggressive correctly acquires and attacks enemies.
- Defensive correctly assists/defends the owner.
- `.compainion attack` correctly forces an attack.
- `.compainion follow` and stance persistence across dismiss/resummon work.

A new lifecycle bug was discovered:

1. The player leveled up.
2. The companion was dismissed.
3. The companion was summoned again.
4. The companion displayed the level-up animation on summon.
5. Every subsequent dismiss and resummon displays the level-up animation again.

The companion should silently initialize at the owner’s current level when summoned. Repeated summons at the same owner level must not look like new level-up events.

Repository:

`[local-project-path]`

Current milestone commit:

`77d4033c68eb01945ebd83a0c6eed3088c4d79e5`

## Required diagnosis

Inspect:

- Every companion-level assignment and scaling-refresh path.
- The initial creature-template level.
- The timing of owner binding, map insertion, visibility, level assignment, and client value updates.
- AzerothCore’s `Creature::SetLevel`, unit-field updates, summon creation, pet/minion initialization, and any level-up visual or packet behavior.
- Whether a newly summoned creature is first exposed to the client at its template level and then changed to the owner’s level.
- Whether the persistent companion record incorrectly treats each new runtime instance as a new level transition.
- Whether scaling refresh repeatedly calls a level-changing API unnecessarily.

Prove the actual cause from the installed AzerothCore source and current module implementation. Do not assume that `SetLevel` alone is responsible without tracing the initialization sequence.

## Required behavior

Implement the smallest module-local correction satisfying all of these:

1. A newly summoned companion begins at the owner’s current level.
2. Initial summon does not display a false level-up animation.
3. Dismiss/resummon at the same owner level does not display the animation.
4. Repeating dismiss/resummon never creates another false level-up event.
5. The companion’s health, armor, melee damage, and other configured scaling remain correct.
6. If the owner genuinely levels while the companion is active, the companion refreshes its level and scaling exactly once.
7. A genuine owner level change must not create a repeated update loop.
8. Stance, role, profile, stable identity, and persistence remain unchanged.
9. Existing summon, combat, attack, follow, dismissal, and cleanup behavior must not regress.
10. Do not patch AzerothCore core files or hard-code the creature template to one player level.
11. Do not reset or recreate any database.

Prefer the established AzerothCore pet/minion initialization pattern if it solves the client-visible transition safely.

## Validation and deployment

- Run codestyle and `git diff --check`.
- Perform the warnings-enabled build.
- Commit this as a separate focused lifecycle fix.
- Build a uniquely tagged image.
- Recreate only the CompAInion worldserver.
- Preserve all databases, mounts, shared authentication, and unrelated services.
- Verify clean world initialization and startup logs.
- Leave the realm ready for manual testing.
- Do not claim the visual bug is fixed until I verify it in-game.

Report:

- Proven cause
- Exact initialization/scaling correction
- Commit hash
- Image tag and ID
- Container ID
- A short retest:
  1. Summon
  2. Dismiss
  3. Resummon repeatedly
  4. Confirm level and stats
  5. Level the owner if practical
  6. Confirm stance persistence and one combat check

Do not push the repository yet. We will push after this fix passes its in-game test.

### Message 70 (raw node `9e5e5abf-07e5-5692-b492-fc9c61702e4f`)

Audit and push the **blAIne-compAInion module repository** to its existing GitHub remote.

Module repository:

`[local-project-path]`

Do not push or modify the parent AzerothCore repository.

## Verified in-game state

Record the current state accurately:

- Summoning and following work.
- Duplicate summons are rejected.
- Dismissal works.
- The companion assists its owner in combat and deals basic melee damage.
- Passive stance prevents automatic assistance.
- Defensive stance assists when the owner engages.
- Aggressive stance autonomously acquires eligible nearby hostiles.
- `.compainion attack` successfully forces an attack.
- `.compainion follow` recalls the companion.
- Stance selection persists across dismissal and resummoning.
- The false level-up animation previously repeated on every summon.
- Commit `0d6487fcdba629fe917f690b57e5926a13c91180` corrected initialization before map insertion.
- Repeated summon/dismiss cycles no longer display the false level-up animation, including after the client had previously been restarted.
- The companion still displays the correct owner-matched level and performs combat after the correction.

Do not claim that every lifecycle edge case has been exhaustively tested.

Current limitations must remain clear:

- Only one active companion per player
- Only the `basic-melee` DPS combat profile
- No Tank or Healer behavior yet
- No melee/ranged/caster DPS profile selection yet
- No weapons, class ability kits, equipment management, or progression
- No full AI party
- No addon interface
- Diagnostic logging is configuration-controlled and disabled by default

## Repository audit

Before pushing:

1. Confirm the exact repository root.
2. Inspect `git status`, branch, recent history, remotes, and upstream tracking.
3. Confirm the parent AzerothCore repository remains untouched.
4. Confirm no build artifacts, runtime logs, database dumps, backups, credentials, generated images, temporary diagnostics, or unrelated files are staged or untracked for inclusion.
5. Run the module codestyle check and `git diff --check`.
6. Inspect the README and existing project documentation.
7. If the documentation does not accurately reflect the verified milestone 0.3A state and limitations above, update it concisely and create a separate focused documentation commit.
8. Confirm the working tree is clean before pushing.

## Remote safety

- Verify GitHub authentication.
- Show the existing remote URL without changing it.
- Fetch the remote branch.
- Compare local and remote history.
- Do not force-push.
- Do not rewrite, squash, amend, or rebase the validated commits.
- Do not create a different GitHub repository.
- If no remote exists, authentication fails, the remote targets an unexpected repository, or local and remote histories have diverged, stop and report the exact condition before making changes.

If the existing remote and history are correct, push the current branch and set upstream tracking only if it is not already configured.

After pushing, verify the remote branch resolves to the expected local tip.

Report:

- Repository path
- Remote URL
- Branch
- Any documentation commit created
- Exact pushed commit range
- Final local commit hash
- Final remote commit hash
- Clean working-tree status
- Confirmation that the parent AzerothCore repository was not modified or pushed

### Message 76 (raw node `2e38c4ae-93bc-54e9-9330-84e5b45203ea`)

An AzerothCore WotLK module adding persistent, player-controlled AI companions with summoning, following, combat assistance, commands, and configurable stances—built as the foundation for role-based profiles and full AI parties.

### Message 80 (raw node `012a53cf-ca83-5855-8f51-5111b1e47da9`)

The new GitHub repository has been created:

`https://github.com/blainesmith33/mod-compainion`

It was intentionally created without a GitHub-generated README, `.gitignore`, or license so the existing local history can be pushed without conflict.

Local module repository:

`[local-project-path]`

## Remote configuration

1. Confirm the local repository is still clean and on `main`.
2. Confirm the current `origin` is the local Vanilla module checkout previously identified.
3. Preserve that relationship by renaming the existing remote:
   - `origin` → `vanilla-local`
4. Add the new GitHub repository as `origin`, using the authenticated GitHub protocol already configured on this machine.
5. Verify the GitHub repository identity, owner, visibility, and default branch.
6. Confirm the GitHub repository is empty before pushing.
7. Do not force-push or rewrite history.

## Documentation

The README was previously found to be missing the latest verified status. Update it accurately before pushing.

Record these verified in-game capabilities:

- One persistent companion per player
- Summon, follow, duplicate-summon rejection, and dismiss
- Owner-bound combat assistance
- Basic melee damage
- Passive, Defensive, and Aggressive stances
- Explicit Attack and Follow/recall commands
- Persistent stance across dismissal and resummoning
- Stable companion identity, owner GUID, and roster-slot foundation
- Role/profile/loadout separation
- Correct silent initialization at the owner’s level
- False level-up animation fixed and verified across repeated summons
- Configuration-controlled diagnostics disabled by default

Record these current limitations:

- Only one active companion
- Only the `basic-melee` DPS profile
- No Tank or Healer behavior yet
- No melee/ranged/caster DPS profile selection yet
- No class ability kits, weapons, equipment management, or progression
- No full AI party
- No addon interface
- No persistent custom companion naming yet
- Not every lifecycle edge case has been exhaustively verified

Document the current commands, including:

- `.cs`
- `.cd`
- `.compainion`
- `.compainion summon`
- `.compainion dismiss`
- `.compainion stance`
- `.compainion stance passive`
- `.compainion stance defensive`
- `.compainion stance aggressive`
- `.compainion attack`
- `.compainion follow`
- `.compainion role`
- `.compainion profile`

Do not change licensing in this pass. Preserve the existing license and source notices exactly.

Create a separate focused documentation commit after running codestyle and `git diff --check`.

## Push and verification

- Verify GitHub authentication for `blainesmith33`.
- Fetch or inspect the empty remote safely.
- Push local `main` to GitHub `origin/main` and set upstream tracking.
- Do not push the parent AzerothCore repository.
- Do not push build artifacts, logs, database backups, runtime state, credentials, or temporary files.
- After pushing, verify that local `main` and GitHub `origin/main` resolve to the same commit.
- Confirm the working tree is clean.
- Confirm `vanilla-local` still points to the preserved local checkout.
- Do not create a release or tag yet.

Report:

- GitHub remote URL
- Preserved local remote URL
- Documentation commit hash
- Exact pushed commit range
- Final local and remote hashes
- Upstream tracking state
- Clean working-tree status
- Confirmation that the parent AzerothCore repository was neither modified nor pushed

### Message 86 (raw node `ce0695b4-f07d-56e4-bf6f-ea39a195cc82`)

A WoW 3.3.5 addon providing button-based controls and status for the blAIne-compAInion AzerothCore module, with summon, dismiss, attack, follow, stance management, and future full-party support.

## Confirmed combat and level-fix evidence

### Message 32 (raw node `fc58ab85-d54a-52ec-a694-6f0e993cc075`)

Yes. This time the logs conclusively captured the failure.

The companion:

- Recognized that you were fighting creature `1512`.
- Correctly found the enemy through every relevant combat relationship.
- Passed distance, map, phase, visibility, line-of-sight, accessibility, and owner-legality checks.
- Rejected the attack because AzerothCore still regarded the companion as an ordinary creature rather than a player-controlled follower.

Therefore `AttackStart` was never called.

The proposed correction—adding `UNIT_FLAG_PLAYER_CONTROLLED` when the companion binds to its owner—is consistent with AzerothCore’s pet/minion model. Tell Codex:

> Approved. Apply the smallest correction by marking the successfully owner-bound follower as player-controlled using the established AzerothCore pet/minion pattern. Preserve `UNIT_FLAG_NON_ATTACKABLE`, continue removing runtime pacification as already implemented, and do not change the database.
>
> Keep the existing diagnostics enabled through the next in-game test. Build, validate, commit, create a uniquely tagged image, and deploy only the CompAInion worldserver. Confirm clean startup and leave it ready for testing.
>
> Do not claim combat success until I verify it in-game. After deployment, provide only the new commit, image, container ID, and short five-step retest.

This is now an evidence-based correction, not another guessed fix.

### Message 35 (raw node `86558f1e-7305-4c19-9587-1240edbd8f83`)

well, I could tell as soon as I summoned the companion something was different because it's name was the same color as my toons name. and yes, it successfully started punching my target. so we'll need to create a way to assign a role to the follower so that it uses abilities/weapons correctly.

### Message 36 (raw node `f29295ed-6f00-5489-94d2-8ade6c8b3149`)

That confirms the core combat loop works. The changed name color comes from `UNIT_FLAG_PLAYER_CONTROLLED`, and the successful punching confirms the companion now reaches `AttackStart` and executes melee attacks.

Before expanding it, we should tell Codex the test passed, inspect the diagnostic log once to confirm the complete combat path, and disable/remove the temporary diagnostics. The remaining milestone 0.2 lifecycle tests—dismissal during combat, death, teleport, logout, target switching, distance, and line of sight—still need verification.

For the next milestone, we should separate three concepts:

- **Role:** Tank, Healer, or DPS
- **Combat profile:** the actual behavior and ability set, such as Warrior Tank or Priest Healer
- **Loadout:** weapons, armor appearance, spells, and tuning used by that profile

A role alone cannot determine abilities and weapons. “DPS,” for example, could mean a sword-wielding melee fighter, hunter, or mage.

My recommendation for milestone 0.3 is:

1. Give the companion a stable companion identity rather than storing everything directly against its owner.
2. Add role commands:
   - `.compainion role`
   - `.compainion role tank`
   - `.compainion role healer`
   - `.compainion role dps`
3. Persist the selected role by companion ID.
4. Initially map each role to one controlled combat profile:
   - Tank → melee weapon and shield
   - Healer → ranged positioning and healing spell kit
   - DPS → two-handed or dual-wield melee profile
5. Make role-specific abilities, equipment appearance, resources, positioning, threat, and decision priorities configurable.
6. Continue allowing only one active companion during this milestone.

Using a stable companion ID now is important. When we later support a roster and four active CompAInions, each one can have its own role, profile, equipment, and progression without replacing an owner-keyed single-companion design.

I would build the roles individually—Tank first, then Healer, then DPS—because healer targeting and spellcasting will introduce very different AI behavior from melee combat.

### Message 63 (raw node `fea4c71e-2ffd-43e4-8910-8a8c4d97d6ae`)

yes, I can set it to passive and it does not attack when I do, I can set it to aggressive and it will attack on it's own, and I can set it to defensive and it will defend me. and I can force the compAInion to attack

### Message 65 (raw node `36bd8e3e-07db-4586-977d-1546351363bc`)

yes, I can do that. one thing I did notice however, is that I leveled up, and now when the compAInion is dismissed, and re-summoned, it shows the level up animation, as many times as I dismiss and summon it

### Message 68 (raw node `4746067a-5843-5850-b9cb-8721dc2eaf05`)

The cause is well established: the client saw a level-1 creature before owner scaling changed it. Moving initial level assignment before `AddToMap()` is the correct lifecycle point.

Please test:

1. Run `.cs` and watch for the animation.
2. Run `.cd`, then `.cs` several times.
3. Confirm:
   - No level-up animation occurs.
   - The companion’s displayed level matches yours.
4. Check `.compainion stance` and confirm the saved stance remains correct.
5. Attack one enemy and confirm the companion still follows its stance behavior.

If those pass, we can mark the fix verified and proceed with the repository audit and push. The genuine live-owner level-up test is useful but does not need to block the push if leveling again would be inconvenient.

### Message 69 (raw node `4fcb1f2d-97da-49f5-b689-00b5dea8ece7`)

yes that works. ya, I don't feel the need to test it further. I closed out the game and opened it up before, and the animation persisted. now that it's not doing it, I can tell that is fixed
## Recovered fenced artifacts, ordered

No fenced blocks; narrative artifacts and source archive are the evidence.
