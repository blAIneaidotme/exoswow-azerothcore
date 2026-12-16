# Move Data to Local

- Conversation ID: `6a600a3e-9df4-83e8-9b3a-6205bb802db6`
- Exported: 2026-12-16T02:16:29.740Z
- Scope: human-visible user/assistant messages on the active conversation branch
- Raw source: matching .raw.json archive containing the complete ChatGPT conversation endpoint response

---

## User

you have now wasted another chat with almost NO progress. I need to fucking transfer my shit OFF OF MY FUCKING HARD DRIVE TO MY LOCAL STORAGE. I only want what is necessary to run the fucking servers. I don't want a script that does a bunch of nothing. I want it to MOVE MY SHIT

## Assistant

You are correct. The current state is already known: **shared-auth and CompAInion are authoritative internally**, the **other five realm databases remain on the Samsung drive**, the required Docker images are already internal, and the shared server assets are already internal and working. fileciteturn0file3L1-L35 fileciteturn0file10L1-L45

Paste this into Codex. It orders an **actual runtime move**, not another audit or migration design.

:::writing{variant="document" id="37416"}
EXECUTE THE MIGRATION NOW. DO NOT PRODUCE ANOTHER PLAN, AUDIT, INVENTORY, MIGRATION SCRIPT, OR REQUEST FOR TERMINAL OUTPUT.

SOURCE:
`/run/media/deck/blAIne-476GB-SAM/Azerothcore`

INTERNAL DESTINATION:
`/home/deck/Azerothcore`

OBJECTIVE:
Move everything required to operate the AzerothCore servers from the Samsung drive to internal storage. This is a runtime migration, not a repository migration. Complete the operation during this session.

CURRENT AUTHORITY — DO NOT OVERRIDE:

- `/home/deck/Azerothcore/state/mysql/shared-auth` is the authoritative shared authentication database.
- `/home/deck/Azerothcore/state/mysql/compainion` is the authoritative CompAInion database.
- Internal shared-auth and CompAInion are already functional.
- Do not replace either internal database with external data.
- The Docker images needed by the realms are already in internal rootless Docker storage. Do not copy or rebuild images.
- `/home/deck/Azerothcore/shared/server-data` is already populated and working. Do not rescan, checksum, duplicate, or replace it.

MOVE ONLY THE SERVER-RUNTIME MATERIAL FOR THESE FIVE REALMS:

1. `vanilla-wotlk`
2. `faction-free`
3. `wargoblin`
4. `arac`
5. `ultimate`

For each realm, move:

- Authoritative MySQL state:
  - Source: `/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/<realm>/mysql`
  - Destination: `/home/deck/Azerothcore/state/mysql/<realm>`

- Worldserver configuration:
  - Source: `/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/<realm>/etc`
  - Destination: `/home/deck/Azerothcore/state/runtime/<realm>/etc`

- Realm-specific server data:
  - Source: `/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/<realm>/data`
  - Destination: `/home/deck/Azerothcore/state/runtime/<realm>/data`

- Runtime Compose definition:
  - Source: `/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/<realm>/compose.yaml`
  - Destination: `/home/deck/Azerothcore/compose/<realm>/compose.yaml`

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
- Bind the database to `/home/deck/Azerothcore/state/mysql/<realm>`.
- Bind configuration to `/home/deck/Azerothcore/state/runtime/<realm>/etc`.
- Bind realm data to `/home/deck/Azerothcore/state/runtime/<realm>/data`.
- Bind logs to `/home/deck/Azerothcore/logs/<realm>` and create a new empty log directory.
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

- `/home/deck/.local/bin/blaine-realm-control`
- `/home/deck/.config/systemd/user/blaine-realm-web.service`

Place them under `/home/deck/Azerothcore/ops/`.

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
- Search only the active internal Compose, controller, and systemd files for `/run/media/deck/blAIne-476GB-SAM`.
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
:::

## User

fuck. I hope it's not MOVING it. I want it copied. the external drive should be the working development directory the local drive should be the stable build. is that how we're doing it now?

## Assistant

No. **The prompt I just gave was wrong.** It explicitly instructed Codex to delete the external source after copying, which would make it a move.

The correct architecture is:

- **External Samsung drive:** authoritative **development workspace**—repositories, modules, build work, development configs, and source material remain here.
- **Internal storage:** independent **stable deployed runtime**—only the files required to run the validated servers.
- Deployment direction is **external → internal copy**.
- **Nothing on the external drive is deleted.**
- Internal files are not symlinked back to the external drive.
- Stable internal databases become the live runtime databases; external development databases remain separate copies for development/testing.

Do **not** run the previous prompt. Replace it with this correction:

:::writing{variant="document" id="62418"}
CORRECTION: THIS IS A COPY-BASED DEPLOYMENT, NOT A MOVE.

The external Samsung drive must remain the authoritative working development directory:

`/run/media/deck/blAIne-476GB-SAM/Azerothcore`

The internal directory must be the independent stable server deployment:

`/home/deck/Azerothcore`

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
:::

## User

it's already running

## Assistant

Press **Ctrl+C immediately** in the Konsole where Codex is running. Press it again if the current command does not stop.

Do **not** let the previous task continue to its cleanup phase. The dangerous instruction is deletion of the external source after validation.

Once Codex stops, paste this:

:::writing{variant="document" id="81734"}
EMERGENCY CORRECTION — STOP THE CURRENT MIGRATION.

Do not delete, move, rename, truncate, or modify anything under:

`/run/media/deck/blAIne-476GB-SAM/Azerothcore`

The external Samsung directory is the authoritative development workspace and must remain intact.

Any files already copied to `/home/deck/Azerothcore` may remain. Treat them as a partial stable deployment.

Immediately cancel all pending source cleanup, `mv`, `rm`, `rsync --remove-source-files`, source-directory removal, or symlink replacement operations.

From this point forward:

- External Samsung drive = development workspace
- Internal storage = stable deployed runtime
- Deployment method = copy only
- External source deletion = prohibited
- Internal runtime dependencies on the external drive = prohibited

Do not restart the migration yet. First determine whether any external source files were already deleted or moved, using concise checks only. Restore anything removed from the external development workspace using the internal copy where possible. Do not overwrite newer external development files.
:::

## Assistant

The Codex run is **stopped**. The transcript ends with “Conversation interrupted,” so it is no longer executing commands.

Based on what is visible:

- It stopped the five realm database/worldserver pairs.
- It did **not** stop shared-auth or CompAInion.
- It created internal Compose files and modified the internal controller.
- It completed one silent, 33-line “namespace-preserving transfer” command.
- It had **not yet shown any health-check or source-removal command** before interruption.

So there is **no visible evidence that the external source was deleted**. However, the contents of that final 33-line command are collapsed, so I cannot claim with certainty that it contained no deletion. Its own narration says deletion was supposed to occur **after** the health check, which never happened in the transcript. fileciteturn2file0

Paste this into the interrupted Codex session:

:::writing{variant="document" id="48372"}
CORRECTION — CONTINUE AS COPY-ONLY STABLE DEPLOYMENT.

The prior instruction to remove external source directories was incorrect.

AUTHORITATIVE ARCHITECTURE:

- External Samsung drive:
  `/run/media/deck/blAIne-476GB-SAM/Azerothcore`
  This remains the complete authoritative DEVELOPMENT workspace.

- Internal storage:
  `/home/deck/Azerothcore`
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
:::

## User

now we need to test the realms without the drive

## Assistant

Correct. The five realms passed from internal storage, but the Samsung drive was still mounted during those tests. The final proof is to unmount it and repeat the realm tests. The transcript confirms all external source directories remain intact and the active internal configuration search found no Samsung dependency. fileciteturn4file0

First, safely unmount the Samsung drive. Run this in Konsole **outside Codex**:

```bash
cd /home/deck &&
MOUNT="/run/media/deck/blAIne-476GB-SAM" &&
DEV="$(findmnt -no SOURCE --target "$MOUNT")" &&
echo "Unmounting $DEV from $MOUNT" &&
udisksctl unmount -b "$DEV" &&
if mountpoint -q "$MOUNT"; then
  echo "ERROR: Samsung drive is still mounted"
else
  echo "SUCCESS: Samsung drive is unmounted"
fi
```

Do not unplug it until the command reports:

```text
SUCCESS: Samsung drive is unmounted
```

Then we test the realms one at a time through the internal Realm Control.

## User

I didn't need codex to unmount that. I did and removed the drive

## Assistant

Good. The Samsung drive is now physically absent, so this is the real independence test.

Start **Vanilla only** from the internal deployment:

```bash
/home/deck/.local/bin/blaine-realm-control --start vanilla-wotlk
```

Then launch the client, enter Vanilla, and verify character login and world entry. Do not reconnect the drive during testing.

## User

(deck@steamdeck ~)$ /home/deck/.local/bin/blaine-realm-control --start vanilla-wotlk
[+] up 2/2
 ✔ Container blaine-ac-stable-shared-authserver    Running              0.0s
 ✔ Container blaine-ac-stable-shared-auth-database Healthy              0.5s
[+] up 1/1
 ✔ Container blaine-ac-vanilla-wotlk-database Started                   0.2s
[+] up 1/1
 ✔ Container blaine-ac-vanilla-wotlk-worldserver Started                0.4s
Vanilla WotLK is online (realm 1, port 8085).
(deck@steamdeck ~)$

## Assistant

Vanilla passed the **drive-absent server startup test**:

- Shared auth is running and healthy.
- Vanilla database started.
- Vanilla worldserver started.
- Realm 1 is listening on port 8085.
- No Samsung drive was available, so this confirms the server runtime is internal.

Now launch the WoW client, select **Vanilla WotLK**, log into an existing character, and enter the world. That confirms the client-to-auth-to-worldserver path and database state, not just container startup.

## User

yes. that one works

## Assistant

Vanilla is fully verified without the external drive.

Stop Vanilla and start **Faction Free**:

```bash
/home/deck/.local/bin/blaine-realm-control --stop vanilla-wotlk &&
/home/deck/.local/bin/blaine-realm-control --start faction-free
```

Then log into Faction Free and enter the world with an existing character.

## User

I have a better idea. lets update my blAIne Realm Control and update it with EVERY server, then I'll just start them all up, test them all at once

## Assistant

Paste this into Codex. It updates the existing internal controller and dashboard, then starts the complete stack for testing.

:::writing{variant="document" id="71483"}
UPDATE blAIne REALM CONTROL TO MANAGE THE COMPLETE INTERNAL SERVER STACK, THEN START EVERYTHING.

Do not create a replacement controller. Modify the existing installed internal controller and dashboard in place:

- Controller:
  `/home/deck/Azerothcore/ops/tools/blaine-realm-control`

- Installed controller symlink:
  `/home/deck/.local/bin/blaine-realm-control`

- Dashboard:
  `/home/deck/Azerothcore/ops/web/realm_web.py`

- Dashboard service:
  `/home/deck/.config/systemd/user/blaine-realm-web.service`

The Samsung development drive is disconnected. Do not reference, mount, search for, or depend on it.

## COMPLETE SERVER INVENTORY

### Shared Authentication

- Shared-auth database
- Shared authserver
- Internal Compose definition:
  `/home/deck/Azerothcore/current/compose/shared-auth/compose.yaml`

Shared authentication is infrastructure, not a selectable game realm.

### Realm 1 — Vanilla WotLK

- Slug: `vanilla-wotlk`
- Port: `8085`
- Compose:
  `/home/deck/Azerothcore/compose/vanilla-wotlk/compose.yaml`

### Realm 2 — Faction Free

- Slug: `faction-free`
- Port: `8086`
- Compose:
  `/home/deck/Azerothcore/compose/faction-free/compose.yaml`

### Realm 3 — Worgoblin

- Filesystem slug: `wargoblin`
- Display name: `Worgoblin`
- Port: `8087`
- Compose:
  `/home/deck/Azerothcore/compose/wargoblin/compose.yaml`

### Realm 4 — ARAC

- Slug: `arac`
- Port: `8088`
- Compose:
  `/home/deck/Azerothcore/compose/arac/compose.yaml`

### Realm 5 — Ultimate

- Slug: `ultimate`
- Port: `8089`
- Compose:
  `/home/deck/Azerothcore/compose/ultimate/compose.yaml`

### Realm 6 — CompAInion

- Slug: `compainion`
- Display name: `CompAInion`
- Port: `8090`
- Internal Compose definition:
  `/home/deck/Azerothcore/current/compose/compainion/compose.yaml`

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
   `/home/deck/.local/bin/blaine-realm-control --start all`
4. Run:
   `/home/deck/.local/bin/blaine-realm-control --status`
5. Leave all successfully started servers running.

Report only:

- Controller version
- Shared-auth state
- State of all six realms
- Ports listening
- Any failed realm and its concrete failure
- Dashboard service state
- Confirmation that no active internal file references the Samsung drive
:::

This will give you one dashboard and one controller for **Shared Auth, Vanilla, Faction Free, Worgoblin, ARAC, Ultimate, and CompAInion**, then leave all six realms online for your in-game test.

## Assistant

The update succeeded. **The full internal stack is now running without the Samsung drive attached.** fileciteturn5file0

**blAIne Realm Control 5.0.0-internal-stack**

| Realm | Database | Worldserver | Port |
|---|---|---|---|
| Vanilla WotLK | Healthy | Running | 8085 listening |
| Faction Free | Healthy | Running | 8086 listening |
| Worgoblin | Healthy | Running | 8087 listening |
| ARAC | Healthy | Running | 8088 listening |
| Ultimate | Healthy | Running | 8089 listening |
| CompAInion | Healthy | Running | 8090 listening |

Shared-auth is healthy, the dashboard service is active, and the active internal deployment contains **no Samsung-drive dependency**. CompAInion shows one historical restart from the validator issue, but it is currently healthy, running, and listening normally. fileciteturn5file0

You can now leave everything running and test all six realms through the client. For each realm, verify:

1. It appears in the realm list.
2. Existing characters appear.
3. A character can enter the world.
4. The realm-specific functionality is present.

The updated dashboard is available at `http://127.0.0.1:8765`.

## User

well, that was clearly not good. you have a memory leak somewhere and my steam deck got slower and slower till it froze and I had to hold the power button to get it to restart

## Assistant

That was a bad test design. Running six AzerothCore worldservers plus six MySQL instances simultaneously on a 16 GB Steam Deck can exhaust RAM and trigger swap thrashing until KDE freezes. That does **not yet prove a memory leak**; it proves the combined stack exceeded the machine’s practical memory capacity.

Because the containers use `restart: unless-stopped`, they may have restarted automatically after the reboot. Stop all six realm stacks now:

```bash
/home/deck/.local/bin/blaine-realm-control --stop all
```

Leave shared authentication running. We will test realms individually and then establish a safe concurrency limit instead of starting all six together.

## User

I have had 5 servers without it crashing... all I need you to do is update the blAIne dashboard so I can start the servers and test them. I don't need you to walk me through starting and stopping each server

## Assistant

You’re right. The dashboard should let you control and test each server yourself. It should **not automatically start every realm**, and you do not need a command-by-command testing procedure.

The current controller already recognizes all six realms; this change is strictly to make the dashboard a complete manual control panel. fileciteturn5file0

Paste this into Codex:

:::writing{variant="document" id="53841"}
UPDATE THE EXISTING blAIne REALM CONTROL WEB DASHBOARD FOR MANUAL SERVER CONTROL.

Do not start, stop, restart, or test any servers as part of this task.

Modify only the installed internal dashboard and any controller integration required for its buttons to work:

- Dashboard:
  `/home/deck/Azerothcore/ops/web/realm_web.py`

- Controller:
  `/home/deck/Azerothcore/ops/tools/blaine-realm-control`

- Service:
  `/home/deck/.config/systemd/user/blaine-realm-web.service`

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
:::

This leaves server selection and testing entirely under your control through the dashboard.

## User

I want to shut down all servers

## Assistant

Run this to shut down **all six realms and shared authentication**:

```bash
/home/deck/.local/bin/blaine-realm-control --stop all &&
/home/deck/.local/bin/blaine-realm-control --stop-shared
```
