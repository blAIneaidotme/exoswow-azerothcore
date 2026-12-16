# Internal storage server move — historical reconciliation

- New Markdown `extracted_chats/Azerothcore/Internal storage server move_6a5feefc-dabc-83e8-8414-4b4f2b02205e.md` blob `4279c9aa5dba764c38ad6074f37f269fdf4afe21`; raw blob `35c193af2bbd8ea6c6ae8443b5c1b18677869d26`.
- Original Markdown `exported_chats/Internal storage server move_6a5feefc-dabc-83e8-8414-4b4f2b02205e.md` blob `456bfc9d1f55c98906b20a174f4e62bc91ade3f3`; raw blob `8e2f51877c57f7ac40e0adc5b58c561a65d30f8d` in original repo.
- 19/19 new and 23/23 old Markdown entries matched raw node text; raw active/total nodes 47/47 new, 47/47 old; 47 shared IDs. Older tool/progress details retained in source.
- 2 new / 2 old fenced blocks; 2 distinct new / 2 distinct old. 0 older-exclusive distinct fenced blocks; 0 blocks withheld conservatively from public derivative. Screenshot binaries not recovered; no visual revalidation.

## Findings

External Samsung development source; only CompAInion initially staged internally, rollback after mount mismatch; later historical audit reports internal shared auth/CompAInion working while remaining five databases external. Attempts at broad inventory/migration caused terminal memory failure and approval fatigue. User wants actual copy and minimal interaction. Final assistant retracts all-in-one prompt and proposes write-only phased script, watchdog, memory/swap ceilings, disk logs, resumable copies and pre-execution review. No evidence script actually created or phase run in this chat.

## Original repository comparison

Original rootless runtime architecture and staging governance support ext4 operational storage and scoped validations; historical plan is not a deployment result. Preserve bounded phase wrapper and rejected prompts separately; do not execute migration.

## Narrative Codex prompts — historical, not approved to rerun

### Message 4 (raw node `b3923d34-3305-44ca-9f68-735541f5b68d`)

You are working directly on my Steam Deck to repair and complete my AzerothCore storage migration.

## Objective

Move **all AzerothCore servers, databases, runtime assets, control scripts, web dashboard components, client-management infrastructure, and required supporting files** from the external Samsung drive to the Steam Deck’s internal storage so the entire multi-realm environment can operate without depending on the external drive.

The external drive should remain available as the source and rollback copy until the internal deployment is fully verified.

## Important context

The primary external AzerothCore environment has been under:

`[local-project-path]`

The intended internal root is:

`[local-home-path]`

A previous migration attempt copied at least part of the environment internally, but it was incomplete or architecturally incorrect.

Known prior issue:

- A CompAInion release was staged internally.
- Its databases restored successfully.
- Some runtime configuration no longer referenced the Samsung drive.
- Activation failed because Compose expected shared server data at:

  `[local-home-path]`

- The required `maps`, `dbc`, `vmaps`, and `mmaps` assets were located elsewhere inside the release.
- The worldserver restart-looped with:

  `Failed to find map files for starting areas.`

- The failed activation was rolled back.
- Do not assume the current internal state matches that exact stopping point. Inspect it directly.

## Existing AzerothCore architecture

There are multiple realms sharing one authentication service:

1. Vanilla WotLK — realm ID 1 — world port 8085
2. Faction Free — realm ID 2 — world port 8086
3. Worgoblin — realm ID 3 — world port 8087
4. ARAC — realm ID 4 — world port 8088
5. Ultimate — realm ID 5 — world port 8089

There is also a CompAInion development/deployment environment.

Vanilla is the only shared authserver. Derived realms must not start their own authservers.

The environment also includes:

- blAIne Realm Control
- the persistent user service `blaine-realm-web.service`
- realm-specific Compose projects
- databases
- repositories and modules
- server runtime data
- logs and backups
- client-profile switching and launcher support
- shared client addons and realm-specific client modifications

## Your responsibilities

Do not ask me to manually inspect paths or paste command output unless a decision genuinely cannot be made from the machine.

You have terminal access. Perform the inspection yourself.

### Phase 1 — Audit

Inspect both:

`[local-home-path]`

and:

`[local-project-path]`

Determine:

- what was already copied internally
- whether internal files are complete, partial, stale, duplicated, or incorrectly arranged
- all active Compose files and project names
- all bind mounts and absolute paths
- all systemd user services
- all scripts, symlinks, environment files, configuration files, and launcher paths
- all database storage locations and database containers
- all server-data locations containing `dbc`, `maps`, `vmaps`, `mmaps`, and Cameras
- all references to the external Samsung path
- disk-space requirements
- ownership and permissions
- which external directories are authoritative
- whether any internal services are currently active

Do not modify anything until the audit is complete.

### Phase 2 — Design the internal layout

Create a coherent internal architecture under:

`[local-home-path]`

The layout must support all realms and CompAInion without accidental path coupling.

Prefer stable shared locations for assets that are truly common, such as:

`[local-home-path]`

Only share files when they are actually compatible across realms.

Keep realm-specific configuration, modules, databases, logs, and runtime state isolated.

Do not preserve a broken release structure merely because it already exists.

Document the final directory structure before applying it.

### Phase 3 — Safe migration

Perform the migration using a staged, resumable method such as `rsync`.

Requirements:

- preserve permissions, timestamps, symlinks, and executable bits
- do not delete the external source
- do not overwrite newer or authoritative data without validation
- back up internal files before replacing questionable existing copies
- stop only the services necessary for consistency
- ensure database migration is transactionally safe
- avoid running both external and internal instances of the same realm simultaneously
- update absolute paths in Compose files, environment files, scripts, systemd units, launcher configuration, and web-dashboard configuration
- ensure Docker bind mounts reference internal paths
- ensure databases persist internally
- ensure shared authserver architecture remains intact
- ensure only Vanilla starts the authserver

### Phase 4 — Validation

Validate each internal component independently.

For every realm:

- Compose configuration renders successfully
- containers start without restart loops
- correct database is used
- correct realm ID and world port are used
- required server data is mounted and readable
- worldserver reaches a stable running state
- no path under `[local-project-path]` is required
- logs do not show missing maps, database failures, permission errors, or incorrect auth configuration

Also validate:

- blAIne Realm Control
- `blaine-realm-web.service`
- web dashboard access
- per-realm start, stop, restart, status, and logs
- shared client launcher and profile switching
- Steam shortcut integration
- CompAInion summon/dismiss deployment if it is part of the active internal environment

Search the entire internal environment for remaining Samsung-drive references after migration.

### Phase 5 — Cutover

Only after all internal services pass validation:

- set the internal environment as authoritative
- enable the correct systemd user services
- ensure startup behavior is intentional
- leave the external copy untouched as rollback storage
- produce a concise migration report

## Operational rules

- You are responsible for running the commands and interpreting results.
- Do not shift routine inspection work to me.
- Do not request confirmation for low-risk corrective actions that are clearly required.
- Pause only before destructive deletion, irreversible database replacement, or an architectural choice with multiple materially different valid outcomes.
- Do not delete the external environment.
- Do not erase working data.
- Do not claim success until every active realm and control component has been verified from internal storage.
- Use visible BEGIN and END markers in important diagnostic logs.
- Keep a detailed migration log under `[local-home-path]`.
- Commit repository changes where appropriate, with clear commit messages.
- If you find conflicting copies, determine authority using file contents, runtime configuration, database state, timestamps, and active deployment behavior rather than timestamps alone.

Begin by performing the audit yourself. Then present the discovered state, the proposed internal architecture, identified risks, and the exact migration plan before making disruptive changes.

### Message 5 (raw node `33eed85c-34f9-4a61-a990-9d1dec1c3346`)

Proceed with the migration using the completed audit and proposed architecture.

You are authorized to perform Phases 2 through 5 now.

## Confirmed authority rules

Treat these as authoritative and do not replace them with external copies:

- `[local-home-path]`
- `[local-home-path]`
- The currently active internal shared-auth configuration
- The currently working internal CompAInion deployment

Treat the stopped external databases as authoritative only for:

- Vanilla WotLK
- Faction Free
- Worgoblin
- ARAC
- Ultimate

The external CompAInion and external auth data are rollback sources only.

Do not start the external baseline Compose project. It must not run a second authserver or claim ports 3724 or 8085.

## Execution objective

Complete the move of the entire operational AzerothCore environment to:

`[local-home-path]`

The finished environment must operate without the Samsung drive mounted.

This includes:

- Shared authentication
- Vanilla WotLK
- Faction Free
- Worgoblin
- ARAC
- Ultimate
- CompAInion
- blAIne Realm Control
- `blaine-realm-web.service`
- Web dashboard
- Repositories and dirty worktrees
- Build caches required for continued development
- Runtime configuration
- Databases
- Logs and backups
- Shared server assets
- Realm-specific DBC overlays
- Client profiles
- Shared AddOns
- Steam launcher integration
- Profile switching
- Required local Git remotes and symlinks

## Required migration behavior

Perform the work yourself through the terminal.

Do not ask me to paste routine output.

Do not stop merely to report intermediate findings unless:

- destructive deletion is required
- an irreversible database replacement is proposed
- the audit was materially wrong
- there are two genuinely different architectures requiring owner selection

Otherwise, make the safest technically justified choice and continue.

## Migration implementation requirements

### 1. Preserve the current working internal deployment

Before changing anything:

- Create a timestamped migration workspace.
- Record all current symlink targets.
- Back up the current internal Compose files.
- Back up the dashboard unit.
- Back up the Realm Control launcher and symlink.
- Back up Steam `shortcuts.vdf`.
- Create fresh logical dumps of internal shared-auth and CompAInion.
- Record container inspection, mounts, image IDs, restart policies, networks, listeners, and health.
- Save all evidence under:

`[local-home-path]`

Use clear BEGIN and END markers.

### 2. Build stable shared storage

Replace the current release-coupled server-data link with a stable real directory:

`[local-home-path]`

It must contain the verified common:

- `maps`
- `vmaps`
- `mmaps`
- `Cameras`
- base `dbc`

Create realm-specific DBC overlays for:

- Faction Free
- Worgoblin
- ARAC

Ultimate and CompAInion may use the Vanilla-compatible base DBC set unless runtime validation proves otherwise.

Do not duplicate the large common map/vmap/mmap sets unnecessarily.

Use read-only mounts where appropriate.

### 3. Stage the complete internal source and operational trees

Create and populate:

- `[local-home-path]`
- `[local-home-path]`
- `[local-home-path]`
- `[local-home-path]`
- `[local-home-path]`
- `[local-home-path]`
- `[local-home-path]`
- `[local-home-path]`
- `[local-home-path]`
- `[local-home-path]`
- `[local-home-path]`
- `[local-home-path]`

Use `rsync` with preservation and resumability.

Preserve:

- permissions
- timestamps
- symlinks
- executable bits
- hard links where present
- numeric ownership where required
- uncommitted repository changes
- untracked files

Do not substitute clean Git clones for dirty authoritative worktrees.

Generate manifests and verify copies before promotion.

### 4. Create one production shared-auth project

The final production architecture must have exactly one authserver.

Create a dedicated internal shared-auth Compose project containing:

- shared auth database
- one authserver
- the production shared Docker network

Remove the authserver service from the production Vanilla realm definition.

Keep the baseline development project disabled and unable to bind production ports.

All six realm rows must remain present in `realmlist`.

### 5. Create internal realm projects

Create separate internal Compose projects for:

- Vanilla WotLK
- Faction Free
- Worgoblin
- ARAC
- Ultimate
- CompAInion

Each realm must have isolated:

- database state
- runtime configuration
- logs
- worldserver
- module behavior
- DBC overlay where applicable

Each realm must join the shared-auth network.

Use these required realm IDs and host ports:

- Vanilla: ID 1, port 8085
- Faction Free: ID 2, port 8086
- Worgoblin: ID 3, port 8087
- ARAC: ID 4, port 8088
- Ultimate: ID 5, port 8089
- CompAInion: ID 6, port 8090

### 6. Migrate the five stopped external databases safely

Move the physical data for:

- Vanilla
- Faction Free
- Worgoblin
- ARAC
- Ultimate

Perform this from the correct rootless Docker user namespace so numeric ownership remains valid.

Do not copy these MySQL directories as the ordinary desktop UID.

For each database:

- preserve the original external datadir
- copy into a new empty internal destination
- start the database alone
- verify expected schemas
- run appropriate MySQL checks
- produce a logical dump
- record database size and table counts
- stop it cleanly before the next migration stage

Do not overwrite the live internal shared-auth or CompAInion datadirs.

### 7. Build and promote an internal release

Create a new multi-realm release under:

`[local-home-path]`

The release should contain immutable operational definitions and tooling, while mutable data remains in stable `state`, `logs`, `clients`, `shared`, and `backups` paths.

Only update:

`[local-home-path]`

after the staged release passes static verification.

Retain the current CompAInion release as rollback material.

### 8. Validate realms sequentially

Validate in this order:

1. Shared auth
2. CompAInion
3. Vanilla
4. Faction Free
5. Worgoblin
6. ARAC
7. Ultimate

For each realm verify:

- Compose renders
- database becomes healthy
- worldserver remains running
- restart count is stable
- correct realm ID
- correct port
- correct database
- correct shared-auth connection
- correct server-data mount
- correct DBC overlay
- world initialization completes
- no missing maps
- no database import loop
- no permission errors
- no duplicate authserver
- no external Samsung bind mounts

For CompAInion, also verify the already-established command behavior remains functional:

- `.cs`
- duplicate `.cs`
- `.cd`
- duplicate `.cd`
- long-form summon
- long-form dismiss

Do not regress the verified CompAInion module deployment.

### 9. Validate simultaneous operation

After individual validation, run:

- shared auth
- Vanilla
- Faction Free
- Worgoblin
- ARAC
- Ultimate
- CompAInion

Verify listeners:

- 3724
- 8085
- 8086
- 8087
- 8088
- 8089
- 8090

Verify there is only one authserver process.

### 10. Move Realm Control internally

Install the active controller under the internal operational tree.

Update:

`[local-home-path]`

so it resolves only to an internal path.

Update the controller to understand:

- shared auth
- Vanilla
- Faction Free
- Worgoblin
- ARAC
- Ultimate
- CompAInion

It must provide working:

- start
- stop
- restart
- status
- logs
- all-realms operations
- client profile selection
- Steam client launch

Preserve existing concise CompAInion aliases and current launcher behavior.

### 11. Move the dashboard internally

Copy the dashboard source into the internal operational tree.

Update:

`[local-home-path]`

so its `WorkingDirectory`, `ExecStart`, scripts, and dependencies use only internal paths.

Update the dashboard to report the actual internal Compose projects and shared-auth status.

It must recognize CompAInion and no longer report internal shared auth as stopped.

Reload the user daemon and validate the service at:

`127.0.0.1:8765`

### 12. Move client infrastructure internally

Copy the three existing client profiles:

- CompAInion
- Worgoblin
- ARAC

Materialize the shared AddOns directory internally and replace absolute external AddOns links with valid internal links.

Create:

`[local-home-path]`

as a relative symlink to the selected internal profile.

Correct stale saved realm selections where they cause the wrong realm to be chosen.

Do not assume the current external `worgoblin` symlink name represents the selected realm; audit showed it currently resolves to CompAInion.

### 13. Update Steam integration

Stop Steam before modifying `shortcuts.vdf`.

Preserve the existing Steam non-Steam game ID and Proton prefix.

Update the WoW shortcut so it launches the internal active client path.

Keep using Steam/Proton launch integration. Do not replace it with direct Proton execution.

Remove or neutralize the obsolete Samsung drive-letter link in the Proton prefix only after verifying it is not required.

Test launching each relevant client profile through the existing Steam shortcut.

### 14. Remove operational Samsung dependencies

Search all relevant locations for:

`[local-project-path]`

Inspect:

- active Compose output
- container mounts
- environment files
- user systemd units
- Realm Control
- dashboard
- local launchers
- Steam shortcuts
- Proton prefix
- client symlinks
- AddOns links
- internal Git remotes
- build-cache configuration

Historical provenance files and migration records may retain the old path, but no active runtime component may depend on it.

Prove the migration by validating operation with the external path unavailable, without deleting or altering the external copy.

### 15. Startup behavior

Enable only intentional infrastructure startup:

- rootless Docker
- shared auth
- dashboard

Do not automatically start all realm worldservers unless that was already the established operator behavior.

Ensure retired external containers cannot restart automatically.

### 16. Version control

Commit operational source changes in the appropriate internal repository.

Use clear commits for:

- internal path migration
- shared-auth separation
- realm Compose definitions
- controller updates
- dashboard updates
- client/profile migration
- validation tooling

Do not commit secrets, database contents, logs, private client binaries, or private CompAInion material to public repositories.

### 17. Final report

Do not claim completion until all active components have passed validation.

Produce a concise final report containing:

- final internal architecture
- release ID
- authoritative database locations
- realm IDs and ports
- running container names
- service status
- client launcher status
- remaining historical Samsung references
- backup locations
- rollback procedure
- Git commits created
- any item that could not be validated

Begin execution now from the completed audit checkpoint.

### Message 7 (raw node `8cc57518-fe9b-4c1b-a688-6942b04e6c77`)

Recover the AzerothCore migration after the previous Codex/Konsole session crashed from excessive memory usage.

## Critical operating constraint

The previous session produced excessive terminal output and likely exhausted Konsole memory.

From this point forward:

- Never print recursive inventories, full Compose output, complete container inspections, large file lists, checksums, logs, or search results to the terminal.
- Redirect detailed output to files.
- Show only concise summaries of no more than approximately 30 terminal lines at a time.
- Do not use commands that accumulate the complete output in shell variables.
- Do not use unrestricted recursive `find`, `rg`, `docker inspect`, `journalctl`, or checksum output in the terminal.
- Use `--quiet`, `--count`, targeted paths, bounded results, and output files.
- Process one migration phase at a time.
- Maintain a resumable state file so a terminal crash does not lose progress.
- Do not rerun the completed full audit.

## Existing audit conclusions

Use these findings as the working baseline:

- Internal shared authentication is already active and authoritative.
- Internal CompAInion is already active and authoritative.
- Vanilla, Faction Free, Worgoblin, ARAC, and Ultimate remain authoritative on the external Samsung drive.
- The external drive must remain untouched as rollback storage.
- Internal root:

  `[local-home-path]`

- External source:

  `[local-project-path]`

- Internal shared-auth database:

  `[local-home-path]`

- Internal CompAInion database:

  `[local-home-path]`

- Do not overwrite either internal database with an external copy.
- Do not start the baseline Compose project.
- There must be exactly one production authserver.
- The large common map, vmap, mmap, and Cameras data can be shared.
- Faction Free, Worgoblin, and ARAC require realm-specific DBC handling.
- The dashboard, Realm Control, clients, AddOns links, Steam shortcut, repositories, and the other five realms still require migration.

## Recovery initialization

First, inspect only enough state to determine whether the previous session made any changes after the audit checkpoint.

Do not perform another broad audit.

Create:

`[local-home-path]`

Use:

- `state.env` for the current phase and completion flags
- `actions.log` for concise action records
- `details/` for large command output
- `backups/` for configuration backups
- `manifests/` for copy verification

Determine whether an existing migration-state directory or partially staged multi-realm release already exists.

Record findings in files and print only this summary:

- current active release target
- running internal services
- any newly created staging or release directory
- current migration phase, if recoverable
- whether it is safe to resume

## Execution model

Complete only one bounded phase per Codex run.

At the end of each phase:

1. Write the completion result to `state.env`.
2. Record commands and results in `actions.log`.
3. Print a summary of no more than 20 lines.
4. Stop cleanly.
5. Provide the exact short continuation prompt for the next Codex session.

Do not attempt the entire migration in one session.

## Phase order

Use this sequence:

1. Recovery and checkpoint initialization
2. Configuration and database safety backups
3. Stable shared server-data layout
4. Source repositories and operational files
5. Vanilla database and deployment
6. Faction Free database and deployment
7. Worgoblin database and deployment
8. ARAC database and deployment
9. Ultimate database and deployment
10. Realm Control and dashboard
11. Client profiles, AddOns, and Steam launcher
12. Full simultaneous validation
13. External-drive independence test
14. Final promotion and report

## Current task

Perform **Phase 1 only: Recovery and checkpoint initialization**.

Do not copy the 122 GB tree.

Do not migrate databases.

Do not stop working services.

Do not change Compose files, systemd units, Steam configuration, symlinks, or launcher paths.

Do not calculate full-tree checksums.

Establish the resumable migration state, determine whether the crashed session changed anything after the completed audit, write detailed evidence to files, print the bounded summary, and stop.
## Recovered fenced artifacts, ordered

### new message 2, block 1

Raw node: `aacecc7c-2e59-4673-a96d-5d866f901aca`. Local paths withheld where present.

```bash
echo "================================================================"
echo "BEGIN INTERNAL AZEROTHCORE STATE AUDIT"
echo "================================================================"

echo
echo "== Internal root =="
ls -la [local-home-path] 2>&1

echo
echo "== Internal directory tree, depth 3 =="
find [local-home-path] \
  -maxdepth 3 \
  -mindepth 1 \
  -printf '%y %p -> %l\n' 2>&1 | sort

echo
echo "== Current and release targets =="
readlink -f [local-home-path] 2>&1 || true
find [local-home-path] \
  -maxdepth 2 \
  -type f \
  \( -name 'compose.yml' -o -name 'docker-compose.yml' -o -name 'docker-compose.yaml' \) \
  -print 2>&1

echo
echo "== Internal server-data locations =="
find [local-home-path] \
  -maxdepth 5 \
  -type d \
  \( -name maps -o -name vmaps -o -name mmaps -o -name dbc -o -name Cameras \) \
  -printf '%p\n' 2>&1 | sort

echo
echo "== AzerothCore containers =="
docker ps -a \
  --format 'table {{.Names}}\t{{.Status}}\t{{.Image}}\t{{.Mounts}}' 2>&1

echo
echo "== Internal filesystem usage =="
df -h /home/deck [local-home-path] 2>&1
du -sh [local-home-path] 2>/dev/null | sort -h

echo
echo "================================================================"
echo "END INTERNAL AZEROTHCORE STATE AUDIT"
echo "================================================================"
```

### new message 19, block 1

Raw node: `51e9febe-cbc1-4a7d-a29d-cf9d17e701a4`. Local paths withheld where present.

```bash
systemd-run --user --scope \
  -p MemoryMax=4G \
  -p MemorySwapMax=2G \
  timeout --signal=INT --kill-after=30s 20m \
  [local-home-path] --phase 1 \
  >"[local-home-path]" 2>&1
```

