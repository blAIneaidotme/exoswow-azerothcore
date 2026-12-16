# Diagnose WoW Launch — historical reconciliation

- New Markdown `extracted_chats/Azerothcore/Diagnose WoW Launch_6a84c793-336c-83e8-b289-f0cc299d5c67.md` blob `61e508115307eef1bc60a15970c35109bd800e3a`; raw blob `37b34817bd5aa2cb4fe28b284b95e5c25f6e61c0`.
- Original Markdown `exported_chats/Diagnose WoW Launch_6a84c793-336c-83e8-b289-f0cc299d5c67.md` blob `3a5c3bd4c7b3449aa099eee229d7a540a3d636e6`; raw blob `e7998c1b4bee9e7b321d6f21a65db2d165be851b` in original repo.
- 31/31 new and 55/55 old Markdown entries matched raw node text; raw active/total nodes 149/149 new, 149/149 old; 149 shared IDs. Older tool/progress details retained in source.
- 19 new / 19 old fenced blocks; 19 distinct new / 19 distinct old. 0 older-exclusive distinct fenced blocks. 0 blocks withheld conservatively or outside scope. Screenshot binaries not recovered; no visual revalidation.

## Findings

User clarified client fails independently of server state; later launched. Dashboard missing shared auth start/stop controls and user moved development to WD repository while stable playable installation is local. Correct deployment distinction resolved issue: code change in clone alone did not affect actual stable runtime. User confirmed shared service controls work after deploying fix to stable installation; last assistant said WD change remains uncommitted/unpushed. Historical Codex prompts and commands preserved. No evidence all server states or client launch fully revalidated.

## Original repository comparison

Original Realm Control architecture required lifecycle operations. Historical stable runtime and development clone are separate; recover uncommitted dashboard change from local device via Codex rather than assert it exists on GitHub.


## Recovered fenced artifacts, ordered

### new message 2, block 1

Raw node: `fae224db-25d7-5f7e-a571-f357dcbb3509`. Local paths withheld where present.

```bash
[local-home-path] --status
```

### new message 4, block 1

Raw node: `cec82e49-a08c-588c-bb47-82ec50333710`. Local paths withheld where present.

```bash
steam steam://rungameid/13499112323377266688
```

### new message 6, block 1

Raw node: `ee3ffa35-4c84-5f6f-979d-f3945c0196ce`. Local paths withheld where present.

```text
Update the existing blAIne Realm Control dashboard in:

[local-project-path]

Problem:
The “Shared Services” cards display the Shared Authserver and Shared-Auth Database status, but they provide no way to control those services individually. Every displayed server/service must have dashboard controls.

Implement:

1. Add Start, Stop, and Restart controls to:
   - blaine-ac-stable-shared-authserver
   - blaine-ac-stable-shared-auth-database

2. Preserve the existing per-realm controls and Start All / Stop All behavior.

3. Use the existing backend/service-control architecture. Do not create a separate parallel control mechanism or call arbitrary shell commands from the browser.

4. Dependency behavior:
   - The shared authserver may be stopped or restarted independently.
   - Before stopping or restarting the shared-auth database, show a clear confirmation that all realms and authentication depend on it.
   - A confirmed shared-database stop must gracefully stop dependent realm worldservers, realm databases where required by the existing architecture, and the shared authserver before stopping the shared database.
   - Do not leave dependent containers running against a stopped shared database.
   - Starting the shared database individually must not automatically start every realm.
   - Disable buttons while an operation is running and prevent duplicate requests.

5. After every action, refresh dashboard state and display success or exact failure information. Do not report success merely because the request was accepted.

6. Inspect the existing repository and tests before editing. Follow existing UI styling and endpoint conventions.

7. Validate:
   - Start/Stop/Restart for the shared authserver.
   - Start/Stop/Restart for the shared database.
   - Dependency-safe shared-database shutdown.
   - Existing realm and all-service controls remain functional.
   - Dashboard status correctly reflects exited, starting, healthy/running, stopping, and failure states.

Do not modify WoW client launching, Steam shortcuts, client profiles, or unrelated AzerothCore configuration.

At completion, report:
- files changed
- exact behavior added
- tests run and results
- any live operations performed
- commit hash if committed

Do not push or merge unless I explicitly authorize it.
```

### new message 8, block 1

Raw node: `05f32a96-eed2-560a-a681-002b9a578bc7`. Local paths withheld where present.

```bash
mkdir -p "[local-project-path]"

git clone --recurse-submodules \
  "$(git -C "[local-project-path]" remote get-url origin)" \
  "[local-project-path]"
```

### new message 8, block 2

Raw node: `05f32a96-eed2-560a-a681-002b9a578bc7`. Local paths withheld where present.

```bash
cd "[local-project-path]"
```

### new message 10, block 1

Raw node: `08073fea-e047-51cb-8cea-c2f4f9d070d2`. Local paths withheld where present.

```bash
mkdir -p "[local-project-path]"

git clone --recurse-submodules \
  git@github.com:blainesmith33/blaine-azerothcore.git \
  "[local-project-path]"
```

### new message 10, block 2

Raw node: `08073fea-e047-51cb-8cea-c2f4f9d070d2`. Local paths withheld where present.

```bash
cd "[local-project-path]"
code .
```

### new message 12, block 1

Raw node: `fe419c66-3ab2-54de-a5c3-54bf496f8ff6`. Local paths withheld where present.

```bash
mv \
  "[local-project-path]" \
  "[local-project-path]"
```

### new message 12, block 2

Raw node: `fe419c66-3ab2-54de-a5c3-54bf496f8ff6`. Local paths withheld where present.

```bash
gh repo clone \
  blainesmith33/blaine-azerothcore \
  "[local-project-path]"
```

### new message 12, block 3

Raw node: `fe419c66-3ab2-54de-a5c3-54bf496f8ff6`. Local paths withheld where present.

```bash
gh auth login
```

### new message 14, block 1

Raw node: `29a4b22b-537f-5cd9-b8c1-af1e3c490880`. Local paths withheld where present.

```bash
GIT_SSH_COMMAND='ssh -o Hostname=ssh.github.com -p 443 -o ConnectTimeout=15 -o StrictHostKeyChecking=accept-new' git clone --recurse-submodules git@github.com:blainesmith33/blaine-azerothcore.git [local-project-path]
```

### new message 16, block 1

Raw node: `79d434b5-447d-523e-adf7-a4a101ba6794`. Local paths withheld where present.

```bash
git clone https://github.com/blainesmith33/blaine-azerothcore.git [local-project-path]
```

### new message 19, block 1

Raw node: `5a5b778c-3878-5502-ac4d-5ae6763b5d31`. Local paths withheld where present.

```text
Continue the blAIne Realm Control dashboard work from the active repository:

[local-project-path]

IMPORTANT:
- This is the correct cloned repository.
- [local-project-path] is unavailable.
- Do not search for, request, or depend on the old drive.
- Do not stop because the Git repository currently contains governance/scaffolding rather than the later dashboard implementation.

The dashboard was previously implemented as ops/web/realm_web.py, but that later operational code was never committed to GitHub. Recover the current implementation from the installed Steam Deck deployment.

First, perform read-only discovery:
1. Inspect user systemd services, running processes, installed launchers, and configuration to locate blAIne Realm Control.
2. Inspect [local-home-path] and any related dashboard launcher, Python file, service unit, or installed application files.
3. Use systemctl --user cat/show and resolved executable paths to find the authoritative installed dashboard and controller files.
4. Do not start, stop, restart, or otherwise operate any live server containers during discovery or testing.
5. Do not modify the installed copy until its complete implementation has been recovered into the repository.

Once located:
1. Preserve the installed behavior and import the recovered Realm Control implementation into the active repository under an appropriate tracked structure, retaining ops/web/realm_web.py when consistent with the recovered code.
2. Record exactly where every recovered file came from.
3. Add individual Start, Stop, and Restart controls for:
   - blaine-ac-stable-shared-authserver
   - blaine-ac-stable-shared-auth-database
4. Every displayed realm or shared service must have controls allowing it to be shut down.
5. Preserve existing per-realm controls and Start All / Stop All / Restart All behavior.
6. Use the existing backend/controller architecture. Do not execute arbitrary browser-supplied shell commands.
7. Before stopping or restarting the shared-auth database, require confirmation and safely stop its dependent worldservers and shared authserver first.
8. Starting the shared database individually must not automatically start every realm.
9. Disable controls during operations, prevent duplicate requests, refresh status afterward, and show exact success or failure results.
10. Preserve status handling for exited, starting, healthy/running, stopping, and failed states.

Validate with code-level/unit tests and mocked service operations only. Do not perform live container operations.

Do not modify WoW client launching, Steam shortcuts, client profiles, unrelated AzerothCore configuration, or anything outside the active repository except read-only inspection of the installed deployment.

Do not commit, push, or merge.

At completion report:
- installed implementation paths discovered
- files recovered into the repository
- files changed
- exact shared-service controls added
- dependency behavior
- tests and results
- confirmation that no live services were operated
```

### new message 21, block 1

Raw node: `5b21a807-876c-5bfb-8d46-535e48e5b52b`. Local paths withheld where present.

```text
Continue in:

[local-project-path]

The recovery and shared-service-control implementation has passed 18 tests. Proceed with a bounded preservation and deployment operation.

1. Inspect the complete current diff and ensure it contains only:
   - recovered Realm Control source/deployment files
   - ops/RECOVERY.md
   - shared-service control implementation
   - tests and fixtures

2. Create a new branch named:
   feature/shared-service-controls

3. Commit the complete validated work with a clear commit message and push that branch to origin.

4. Do not merge into main and do not create or operate a pull request.

5. After the push succeeds, deploy only the changed dashboard/controller files to their installed locations:
   - [local-home-path]
   - [local-home-path]
   Include any other recovered deployment file only if its repository copy actually changed.

6. Before overwriting an installed file:
   - create a timestamped backup
   - record its original SHA-256
   - preserve permissions
   - validate the replacement syntax before activation

7. Restart only:
   blaine-realm-web.service

8. Do not start, stop, restart, or otherwise operate:
   - any realm worldserver
   - any realm database
   - the shared authserver
   - the shared-auth database
   - blaine-shared-auth.service

9. Validate without pressing service-control buttons:
   - dashboard service is active
   - HTTP page loads
   - both shared-service cards show Start, Stop, and Restart
   - confirmation behavior is present for shared-database Stop and Restart
   - browser/backend routes load without errors
   - existing realm controls still render

10. Report:
   - branch name
   - commit hash
   - push result
   - files deployed
   - backup paths and hashes
   - dashboard restart result
   - passive UI validation results
   - exact URL I should open for manual testing

Stop on any failure. Do not merge.
```

### new message 24, block 1

Raw node: `2e6f07c8-54d2-5bff-a820-72ba91f35283`. Local paths withheld where present.

```bash
[local-home-path] --stop all && systemctl --user stop blaine-shared-auth.service
```

### new message 24, block 2

Raw node: `2e6f07c8-54d2-5bff-a820-72ba91f35283`. Local paths withheld where present.

```bash
docker ps --format '{{.Names}}\t{{.Status}}' | rg '^blaine-ac-' || echo "All blAIne server containers are stopped."
```

### new message 24, block 3

Raw node: `2e6f07c8-54d2-5bff-a820-72ba91f35283`. Local paths withheld where present.

```text
Continue in:

[local-project-path]

The tested shared-service controls already exist in this working tree. Deploy them to the running dashboard NOW.

Do not repeat discovery, redesign the controls, commit, push, merge, or operate any server containers.

1. Back up the currently installed files with timestamps:
   - [local-home-path]
   - [local-home-path]

2. Deploy these tested repository files:
   - ops/web/realm_web.py
     to [local-home-path]
   - ops/tools/blaine-realm-control
     to [local-home-path]

3. Preserve ownership and executable permissions.

4. Run syntax validation on the deployed files.

5. Restart ONLY:
   systemctl --user restart blaine-realm-web.service

6. Verify:
   - blaine-realm-web.service is active
   - http://127.0.0.1:8765 loads
   - Shared Authserver has Start, Stop, and Restart buttons
   - Shared-Auth Database has Start, Stop, and Restart buttons
   - shared-database Stop and Restart require confirmation
   - existing realm controls still render

7. Do not start, stop, or restart any realm, database, authserver, or Docker container during deployment validation.

Report the backup paths, deployed hashes, dashboard restart result, and passive UI verification. Stop only on an actual deployment or validation failure.
```

### new message 27, block 1

Raw node: `94e64cfa-2947-5cc7-8b63-9629de7e2ab8`. Local paths withheld where present.

```text
[local-home-path]
```

### new message 27, block 2

Raw node: `94e64cfa-2947-5cc7-8b63-9629de7e2ab8`. Local paths withheld where present.

```text
Deploy the already-tested Realm Control changes from:

[local-project-path]

into the stable playable production copy:

[local-home-path]

Back up and replace:

ops/web/realm_web.py
ops/tools/blaine-realm-control

Preserve ownership and permissions, validate syntax, and restart ONLY:

blaine-realm-web.service

Do not operate any realm or shared-auth containers. Verify that http://127.0.0.1:8765 now displays Start, Stop, and Restart buttons for both shared services.

Do not redirect production paths to the WD drive. Do not commit, push, or merge during deployment.
```

