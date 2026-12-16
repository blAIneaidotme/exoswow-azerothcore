# Move Data to Local — historical reconciliation

- New Markdown `extracted_chats/Azerothcore/Move Data to Local_6a600a3e-9df4-83e8-9b3a-6205bb802db6.md` blob `21eef1b324fa5a6cee79c44e964b8ea33258b687`; raw blob `6203a4e252482eb3d40d65a5e3b753b112b02e77`.
- Original Markdown `exported_chats/Move Data to Local_6a600a3e-9df4-83e8-9b3a-6205bb802db6.md` blob `6d0567a349d86b28e57b27df52ffd5bb5aeae57c`; raw blob `3b91cb189c34c560410031ccaee3530fe6aeb725` in original repo.
- 24/24 new and 28/28 old Markdown entries matched raw node text; raw active/total nodes 60/60 new, 60/60 old; 60 shared IDs. Older tool/progress details retained in source.
- 6 new / 6 old fenced blocks; 6 distinct new / 6 distinct old. 0 older-exclusive distinct fenced blocks; 0 blocks withheld conservatively from public derivative. Screenshot binaries not recovered; no visual revalidation.

## Findings

Explicit owner directive: external is authoritative development, internal stable deployment; COPY, never delete external sources. Earlier assistant prompt called for deleting external after copy; user corrected, interrupted run; later user outputs report external source retained, internal copies. Physically disconnected drive; Vanilla startup and user-confirmed gameplay passed. Controller/dashboard purportedly updated to 5.0.0 internal stack all six realms; simultaneous startup caused severe slowdown/terminal problem. User required dashboard manual selective start/stop, not automatic start-all. Final shutdown commands. Preserve opposing historical prompts as rejected vs authorized, not operational instructions.

## Original repository comparison

Original ADR-0001 authoritative roots and rootless/runtime/staging governance need later explicit resolution; user owner copy-only directive controls current migration. All six available is not all six concurrently required. No current drive or runtime validation performed.

## Narrative Codex prompts — historical, not approved to rerun

### Message 2 (raw node `5ae18cb0-e7e9-4e4e-b3f4-6883ba64506a`)

EXECUTE THE MIGRATION NOW. DO NOT PRODUCE ANOTHER PLAN, AUDIT, INVENTORY, MIGRATION SCRIPT, OR REQUEST FOR TERMINAL OUTPUT.

SOURCE:
`[local-project-path]`

INTERNAL DESTINATION:
`[local-home-path]`

OBJECTIVE:
Move everything required to operate the AzerothCore servers from the Samsung drive to internal storage. This is a runtime migration, not a repository migration. Complete the operation during this session.

CURRENT AUTHORITY — DO NOT OVERRIDE:

- `[local-home-path]` is the authoritative shared authentication database.
- `[local-home-path]` is the authoritative CompAInion database.
- Internal shared-auth and CompAInion are already functional.
- Do not replace either internal database with external data.
- The Docker images needed by the realms are already in internal rootless Docker storage. Do not copy or rebuild images.
- `[local-home-path]` is already populated and working. Do not rescan, checksum, duplicate, or replace it.

MOVE ONLY THE SERVER-RUNTIME MATERIAL FOR THESE FIVE REALMS:

1. `vanilla-wotlk`
2. `faction-free`
3. `wargoblin`
4. `arac`
5. `ultimate`

For each realm, move:

- Authoritative MySQL state:
  - Source: `[local-project-path]`
  - Destination: `[local-home-path]`

- Worldserver configuration:
  - Source: `[local-project-path]`
  - Destination: `[local-home-path]`

- Realm-specific server data:
  - Source: `[local-project-path]`
  - Destination: `[local-home-path]`

- Runtime Compose definition:
  - Source: `[local-project-path]`
  - Destination: `[local-home-path]`

The filesystem slug is `wargoblin`, even though the realm is called Worgoblin.

DATABASE MOVE REQUIREMENTS:

- Confirm the five external realm database and worldserver containers are stopped.
- Do not stop or replace the internal stable shared-auth or CompAInion services.
- Do not use ordinary host-side copying if it loses rootless-container UID/GID ownership.
- Perform each MySQL transfer from inside the rootless Docker user namespace or through a temporary rootless container.
- Preserve ownership, permissions, timestamps, hidden files, symlinks, and MySQL filesystem structure.
- Use a temporary destination directory.
- Start and health-check the moved database before deleting its external source.
- After database health succeeds, delete the original external MySQL directory so the result is a move, not a permanent duplicate.
- Do not run `db-import`.

COMPOSE CONVERSION REQUIREMENTS:

Convert each copied Compose definition into an internal runtime-only definition:

- Remove all `build`, `context`, `cache_from`, `cache_to`, source-repository, build-cache, and Samsung-drive references.
- Use the existing internal Docker image tags already associated with that realm.
- Bind the database to `[local-home-path]`.
- Bind configuration to `[local-home-path]`.
- Bind realm data to `[local-home-path]`.
- Bind logs to `[local-home-path]` and create a new empty log directory.
- Connect every worldserver to the existing external network `blaine-ac-stable-auth-network`.
- Point `LoginDatabaseInfo` to the internal stable shared-auth database.
- Vanilla must not define or start another authserver.
- Preserve these realm IDs and host ports:
  - Vanilla: realm 1, port 8085
  - Faction Free: realm 2, port 8086
  - Worgoblin: realm 3, port 8087
  - ARAC: realm 4, port 8088
  - Ultimate: realm 5, port 8089
- Do not change CompAInion realm 6 or port 8090.

CONTROL PLANE:

Move only the operational controller and exact dashboard files currently referenced by:

- `[local-home-path]`
- `[local-home-path]`

Place them under `[local-home-path]`.

Replace the external controller symlink with an internal symlink. Update the user service so it contains no Samsung-drive path. Reload the user systemd daemon and restart the web service only after its paths are internal.

DO NOT MOVE:

- WoW clients
- `repositories/`
- Git histories or source trees
- `private/intake/`
- module intake archives
- `linux/builds/`
- build caches
- Docker storage or Docker images
- old logs
- backups
- quarantine
- records
- governance documents
- documentation
- test artifacts
- temporary files
- staging debris

VALIDATION:

Validate one migrated realm at a time:

1. Start its internal database.
2. Confirm MySQL becomes healthy.
3. Start its internal worldserver.
4. Confirm it reaches its normal world-ready state and does not restart-loop.
5. Confirm its expected loopback port is listening.
6. Stop that realm again before validating the next one.

Do not start all five worldservers simultaneously.

After all five validate:

- Leave internal shared-auth and CompAInion in their current operational state.
- Leave the other five migrated realms stopped.
- Confirm the internal controller can address all six realms.
- Search only the active internal Compose, controller, and systemd files for `[local-project-path]`.
- Correct any remaining operational reference.
- Remove empty source directories created by the completed moves, but do not delete excluded material or the external project root.

OUTPUT CONTROL:

- Do not print recursive listings.
- Do not calculate full-tree checksums.
- Do not create another general-purpose migration script.
- Do not ask me to inspect or paste output.
- Do not stop after preparing files.
- Execute the moves.
- Stop only for a concrete command failure that prevents safe continuation.
- At completion, report only:
  - five database destinations
  - five runtime destinations
  - validation result for each realm
  - controller/service internal paths
  - whether any active Samsung-drive dependency remains
  - whether the original moved source directories were removed

### Message 4 (raw node `d97db3b3-56cc-46c7-b545-e916437f870d`)

CORRECTION: THIS IS A COPY-BASED DEPLOYMENT, NOT A MOVE.

The external Samsung drive must remain the authoritative working development directory:

`[local-project-path]`

The internal directory must be the independent stable server deployment:

`[local-home-path]`

Copy only the files required to operate the servers from external development storage to internal stable storage.

ABSOLUTE RULES:

- Do not delete, rename, relocate, or modify any source directory on the external Samsung drive.
- Do not use `mv`.
- Do not use `rsync --remove-source-files`.
- Do not remove external files after validation.
- Do not replace external directories with symlinks.
- Do not make the internal stable deployment depend on external-drive paths.
- Preserve the complete external project as the ongoing development workspace.
- Treat internal storage as a separately deployed stable build.
- Existing authoritative internal shared-auth and CompAInion databases must not be overwritten.
- Copy and validate the five remaining realm runtimes one realm at a time.
- After validation, leave both the external development copy and internal stable deployment intact.
- Report any active internal configuration that still references the Samsung drive and correct that reference without deleting the external source.

The intended result is:

EXTERNAL = DEVELOPMENT  
INTERNAL = STABLE DEPLOYMENT  
DEPLOYMENT METHOD = COPY  
SOURCE DELETION = NEVER

### Message 6 (raw node `d8324212-e76b-4d53-9224-460de742acbf`)

EMERGENCY CORRECTION — STOP THE CURRENT MIGRATION.

Do not delete, move, rename, truncate, or modify anything under:

`[local-project-path]`

The external Samsung directory is the authoritative development workspace and must remain intact.

Any files already copied to `[local-home-path]` may remain. Treat them as a partial stable deployment.

Immediately cancel all pending source cleanup, `mv`, `rm`, `rsync --remove-source-files`, source-directory removal, or symlink replacement operations.

From this point forward:

- External Samsung drive = development workspace
- Internal storage = stable deployed runtime
- Deployment method = copy only
- External source deletion = prohibited
- Internal runtime dependencies on the external drive = prohibited

Do not restart the migration yet. First determine whether any external source files were already deleted or moved, using concise checks only. Restore anything removed from the external development workspace using the internal copy where possible. Do not overwrite newer external development files.

### Message 7 (raw node `9d982291-8163-4607-9521-5491cba3f6e3`)

CORRECTION — CONTINUE AS COPY-ONLY STABLE DEPLOYMENT.

The prior instruction to remove external source directories was incorrect.

AUTHORITATIVE ARCHITECTURE:

- External Samsung drive:
  `[local-project-path]`
  This remains the complete authoritative DEVELOPMENT workspace.

- Internal storage:
  `[local-home-path]`
  This is the independent STABLE deployed runtime.

ABSOLUTE RULES:

- Do not delete, move, rename, truncate, replace, or modify anything under the external AzerothCore root.
- Do not use `mv` on external source material.
- Do not use `rsync --remove-source-files`.
- Do not use source cleanup commands.
- Do not remove external MySQL, runtime, Compose, repository, client, or development directories.
- Do not replace external directories with symlinks.
- Do not make the internal deployment depend on external paths.
- All deployment transfers are copies from external development storage to internal stable storage.

The previous run was interrupted immediately after the first silent transfer command.

Before continuing, perform only a concise existence check confirming that these external source directories still exist:

- `linux/databases/vanilla-wotlk/mysql`
- `linux/runtime/vanilla-wotlk/etc`
- `linux/runtime/vanilla-wotlk/data`

Do not recursively list or checksum them.

If all three exist, continue the stable deployment using COPY operations only.

If any source directory is missing, stop all migration work and restore that missing external directory from the internal copy where possible. Do not overwrite any external directory that still exists.

Continue copying and validating the five realms one at a time:

1. Vanilla WotLK
2. Faction Free
3. Wargoblin
4. ARAC
5. Ultimate

For every realm:

- Preserve the external development source unchanged.
- Copy required database and runtime state to internal storage.
- Preserve rootless-container ownership and permissions.
- Validate the internal database.
- Validate the internal worldserver.
- Leave the external source intact after successful validation.

Keep shared-auth and CompAInion in their current internal operational state.

At completion:

- External development workspace remains complete.
- Internal stable deployment runs independently.
- No active internal runtime file references the Samsung drive.
- Do not perform any external cleanup.
- Report whether all external source directories remain present.

### Message 17 (raw node `3a484e28-0590-4173-bb2f-b68bd0070f6b`)

UPDATE blAIne REALM CONTROL TO MANAGE THE COMPLETE INTERNAL SERVER STACK, THEN START EVERYTHING.

Do not create a replacement controller. Modify the existing installed internal controller and dashboard in place:

- Controller:
  `[local-home-path]`

- Installed controller symlink:
  `[local-home-path]`

- Dashboard:
  `[local-home-path]`

- Dashboard service:
  `[local-home-path]`

The Samsung development drive is disconnected. Do not reference, mount, search for, or depend on it.

## COMPLETE SERVER INVENTORY

### Shared Authentication

- Shared-auth database
- Shared authserver
- Internal Compose definition:
  `[local-home-path]`

Shared authentication is infrastructure, not a selectable game realm.

### Realm 1 — Vanilla WotLK

- Slug: `vanilla-wotlk`
- Port: `8085`
- Compose:
  `[local-home-path]`

### Realm 2 — Faction Free

- Slug: `faction-free`
- Port: `8086`
- Compose:
  `[local-home-path]`

### Realm 3 — Worgoblin

- Filesystem slug: `wargoblin`
- Display name: `Worgoblin`
- Port: `8087`
- Compose:
  `[local-home-path]`

### Realm 4 — ARAC

- Slug: `arac`
- Port: `8088`
- Compose:
  `[local-home-path]`

### Realm 5 — Ultimate

- Slug: `ultimate`
- Port: `8089`
- Compose:
  `[local-home-path]`

### Realm 6 — CompAInion

- Slug: `compainion`
- Display name: `CompAInion`
- Port: `8090`
- Internal Compose definition:
  `[local-home-path]`

## REQUIRED CLI OPERATIONS

The controller must support:

- `--start all`
- `--stop all`
- `--restart all`
- `--status`
- `--start <realm>`
- `--stop <realm>`
- `--restart <realm>`
- `--logs <realm>`

Accepted individual realm names:

- `vanilla-wotlk`
- `faction-free`
- `wargoblin`
- `arac`
- `ultimate`
- `compainion`

Preserve any currently working aliases and operations.

## START-ALL BEHAVIOR

`--start all` must:

1. Start shared-auth first.
2. Wait until the shared-auth database is healthy.
3. Confirm the authserver remains running.
4. Start all six realms sequentially so startup load is controlled.
5. For each realm:
   - Start its database.
   - Wait for database health.
   - Start its worldserver.
   - Confirm the worldserver remains running.
   - Confirm its expected loopback port is listening.
6. Leave every successfully started realm running.
7. Do not stop previously started realms while continuing through the list.
8. If one realm fails, continue attempting the remaining realms.
9. Return a final concise result showing success or failure for every realm.

Do not launch six databases and worldservers concurrently with one uncontrolled Compose operation. Sequential startup is required, but all successful realms must remain online together when the command completes.

## STOP-ALL BEHAVIOR

`--stop all` must:

1. Stop all six worldservers.
2. Stop their six realm databases.
3. Leave shared-auth running by default.

Preserve a separate explicit operation for stopping shared-auth if one already exists. Do not casually stop shared authentication during ordinary realm testing.

## STATUS DISPLAY

The CLI and dashboard must show:

- Shared-auth database
- Shared authserver
- Vanilla WotLK
- Faction Free
- Worgoblin
- ARAC
- Ultimate
- CompAInion

For each realm, show:

- Realm ID
- Expected port
- Database state and health
- Worldserver state
- Restart count
- Whether the expected port is listening

## DASHBOARD

Update the web dashboard so it visibly includes:

- Shared Authentication
- All six realms
- Start All
- Stop All
- Restart All
- Individual start, stop, restart, status, and logs controls

The dashboard must call the existing internal controller rather than duplicate controller logic.

## SAFETY AND SCOPE

- Internal stable deployment only.
- Do not modify external development data.
- Do not rebuild Docker images.
- Do not run database imports.
- Do not overwrite databases.
- Do not recreate healthy database state.
- Do not change realm IDs or ports.
- Do not create a second authserver.
- Do not add Samsung-drive paths.
- Do not produce a plan and stop.
- Make the changes, validate them, and continue.

## EXECUTION

After updating the controller and dashboard:

1. Run a syntax check on the controller.
2. Reload and restart `blaine-realm-web.service`.
3. Run:
   `[local-home-path] --start all`
4. Run:
   `[local-home-path] --status`
5. Leave all successfully started servers running.

Report only:

- Controller version
- Shared-auth state
- State of all six realms
- Ports listening
- Any failed realm and its concrete failure
- Dashboard service state
- Confirmation that no active internal file references the Samsung drive

### Message 22 (raw node `43298910-114c-47f1-84df-c59cfa265dec`)

UPDATE THE EXISTING blAIne REALM CONTROL WEB DASHBOARD FOR MANUAL SERVER CONTROL.

Do not start, stop, restart, or test any servers as part of this task.

Modify only the installed internal dashboard and any controller integration required for its buttons to work:

- Dashboard:
  `[local-home-path]`

- Controller:
  `[local-home-path]`

- Service:
  `[local-home-path]`

The dashboard must show these components:

## Shared Infrastructure

- Shared-auth database
- Shared authserver

Provide controls for:

- Start Shared Auth
- Stop Shared Auth
- Restart Shared Auth
- View authserver logs
- View shared-auth database logs

## Realm 1 — Vanilla WotLK

- Slug: `vanilla-wotlk`
- Port: `8085`

## Realm 2 — Faction Free

- Slug: `faction-free`
- Port: `8086`

## Realm 3 — Worgoblin

- Filesystem slug: `wargoblin`
- Display name: `Worgoblin`
- Port: `8087`

## Realm 4 — ARAC

- Slug: `arac`
- Port: `8088`

## Realm 5 — Ultimate

- Slug: `ultimate`
- Port: `8089`

## Realm 6 — CompAInion

- Slug: `compainion`
- Display name: `CompAInion`
- Port: `8090`

Each realm card must have independent buttons for:

- Start
- Stop
- Restart
- Worldserver logs
- Database logs
- Launch client, where an existing launch action is configured

Each realm card must show:

- Realm name
- Realm ID
- Expected port
- Database state
- Database health
- Worldserver state
- Worldserver restart count
- Whether the expected port is listening

## GLOBAL CONTROLS

The dashboard may retain:

- Start All
- Stop All
- Restart All

But these global controls must require a confirmation dialog before executing.

Do not automatically execute any global action when the dashboard opens.

## STATUS REFRESH

- Refresh status automatically at a reasonable interval no faster than once every 10 seconds.
- Do not launch overlapping status requests.
- If a status request is still running, skip that refresh cycle.
- Do not repeatedly start subprocesses faster than the polling interval.
- Do not retain unlimited command output, logs, status history, DOM entries, timers, or subprocess objects.
- Keep only the latest status response and latest action result in memory.
- Log viewers must request a bounded number of recent lines, such as 100–200 lines.
- Do not continuously stream or accumulate logs in the browser.
- Stop dashboard polling when the browser tab is hidden, and resume when visible.
- Ensure only one polling timer exists.

## RESOURCE SAFETY

The previous full-stack test caused the Steam Deck to become progressively slower and freeze.

Do not assume the servers themselves are the cause.

Audit the dashboard code specifically for:

- Duplicate polling timers
- Overlapping HTTP requests
- Unbounded status history
- Unbounded log accumulation
- Repeated Docker subprocesses
- Orphaned subprocesses
- Repeated event-handler registration
- DOM elements appended without replacement
- Memory retained after dialogs or log views close

Correct any such issue found.

Do not add continuous Docker stats polling.

Do not calculate recursive disk usage.

Do not execute `docker stats` continuously.

## EXECUTION LIMITS

- Do not start any realm.
- Do not stop any realm.
- Do not restart any realm.
- Do not run Start All.
- Do not conduct a server load test.
- Do not modify databases.
- Do not modify Compose files.
- Do not rebuild images.
- Do not reference the disconnected Samsung drive.
- Do not replace the dashboard with a new project.
- Preserve all existing working client-launch functions and command aliases.

After editing:

1. Validate Python syntax.
2. Validate controller syntax only if it was modified.
3. Reload the user systemd daemon.
4. Restart only `blaine-realm-web.service`.
5. Confirm the dashboard responds at:
   `http://127.0.0.1:8765`
6. Confirm the status API lists shared authentication and all six realms.
7. Do not operate any server controls.

Report only:

- Dashboard service state
- All displayed servers
- Available controls
- Polling interval
- Memory/resource defects found and corrected
- Confirmation that no realm was started, stopped, or restarted
## Recovered fenced artifacts, ordered

### new message 9, block 1

Raw node: `c6b2a9c2-c5e2-41e9-8d46-2964481e0248`. Local paths withheld where present.

```bash
cd /home/deck &&
MOUNT="[local-project-path]" &&
DEV="$(findmnt -no SOURCE --target "$MOUNT")" &&
echo "Unmounting $DEV from $MOUNT" &&
udisksctl unmount -b "$DEV" &&
if mountpoint -q "$MOUNT"; then
  echo "ERROR: Samsung drive is still mounted"
else
  echo "SUCCESS: Samsung drive is unmounted"
fi
```

### new message 9, block 2

Raw node: `c6b2a9c2-c5e2-41e9-8d46-2964481e0248`. Local paths withheld where present.

```text
SUCCESS: Samsung drive is unmounted
```

### new message 11, block 1

Raw node: `2822d9d5-ae7a-4e3c-b0c9-8886f5ccf4e8`. Local paths withheld where present.

```bash
[local-home-path] --start vanilla-wotlk
```

### new message 15, block 1

Raw node: `bed300fe-27e0-4e28-83b4-22fc564d5574`. Local paths withheld where present.

```bash
[local-home-path] --stop vanilla-wotlk &&
[local-home-path] --start faction-free
```

### new message 20, block 1

Raw node: `ad401a65-d1a5-4f63-9abd-db91fbf1934a`. Local paths withheld where present.

```bash
[local-home-path] --stop all
```

### new message 24, block 1

Raw node: `09b2941a-9149-4b5d-b379-af01fd8f5a27`. Local paths withheld where present.

```bash
[local-home-path] --stop all &&
[local-home-path] --stop-shared
```

