# Steam Deck Server Restart

- Conversation ID: `6a5c7488-d728-83e8-b199-9a842eda1162`
- Exported: 2026-12-16T02:15:00.473Z
- Scope: human-visible user/assistant messages on the active conversation branch
- Raw source: matching .raw.json archive containing the complete ChatGPT conversation endpoint response

---

## User

I have restarted my steam deck. I would like to start up the servers again

## Assistant

Run this in Konsole. It starts the existing Vanilla WotLK and Faction Free containers in dependency order, then reports their status:

```bash
set -u

DOCKER=/home/deck/bin/docker
PROJECT_ROOT=/run/media/deck/blAIne-476GB-SAM/blAIne/azerothcore

echo "== Verify project drive =="
if [[ ! -d "$PROJECT_ROOT" ]]; then
    echo "ERROR: AzerothCore project drive is not mounted at:"
    echo "$PROJECT_ROOT"
    exit 1
fi
echo "Project drive found."

echo
echo "== Verify Docker =="
if ! "$DOCKER" info >/dev/null 2>&1; then
    echo "ERROR: Docker is not running or is unavailable."
    exit 1
fi
echo "Docker is running."

mapfile -t DATABASES < <(
    "$DOCKER" ps -a --format '{{.Names}}' |
    awk '/^blaine-ac-(vanilla-wotlk|faction-free)-/ && /database/'
)

mapfile -t AUTHSERVERS < <(
    "$DOCKER" ps -a --format '{{.Names}}' |
    awk '/^blaine-ac-(vanilla-wotlk|faction-free)-/ && /authserver/'
)

mapfile -t WORLDSERVERS < <(
    "$DOCKER" ps -a --format '{{.Names}}' |
    awk '/^blaine-ac-(vanilla-wotlk|faction-free)-/ && /worldserver/'
)

echo
echo "== Containers found =="
printf 'Database:   %s\n' "${DATABASES[@]:-NONE}"
printf 'Authserver: %s\n' "${AUTHSERVERS[@]:-NONE}"
printf 'Worldserver:%s\n' "${WORLDSERVERS[@]:-NONE}"

if (( ${#DATABASES[@]} == 0 && ${#AUTHSERVERS[@]} == 0 && ${#WORLDSERVERS[@]} == 0 )); then
    echo
    echo "ERROR: No Vanilla WotLK or Faction Free containers were found."
    exit 1
fi

echo
echo "== Start databases =="
for container in "${DATABASES[@]}"; do
    "$DOCKER" start "$container"
done

echo "Waiting for database initialization..."
sleep 15

echo
echo "== Start authservers =="
for container in "${AUTHSERVERS[@]}"; do
    "$DOCKER" start "$container"
done

sleep 5

echo
echo "== Start worldservers =="
for container in "${WORLDSERVERS[@]}"; do
    "$DOCKER" start "$container"
done

echo
echo "Waiting for server initialization..."
sleep 15

echo
echo "== AzerothCore status =="
"$DOCKER" ps -a \
    --filter 'name=blaine-ac-vanilla-wotlk' \
    --filter 'name=blaine-ac-faction-free' \
    --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
```

Paste the complete output here. The important result is that the database containers show **healthy**, and the required authserver and worldservers show **Up** rather than **Restarting**.

## User

that crashed konsole

## Assistant

Do not rerun that script. It was unnecessarily large for this.

Reopen Konsole and run only this single read-only command:

```bash
/home/deck/bin/docker ps -a --format 'table {{.Names}}\t{{.Status}}' | grep 'blaine-ac-'
```

Paste the output here. I’ll give you the exact minimal start command based on the containers that actually exist.

## User

(deck@steamdeck ~)$ /home/deck/bin/docker ps -a --format 'table {{.Names}}\t{{.Status}}' | grep 'blaine-ac-'
blaine-ac-faction-free-worldserver            Exited (139) 25 hours ago
blaine-ac-faction-free-db-import              Exited (0) 27 hours ago
blaine-ac-faction-free-database               Exited (2) 25 hours ago
blaine-ac-vanilla-wotlk-authserver            Exited (139) 25 hours ago
blaine-ac-vanilla-wotlk-worldserver           Exited (139) 25 hours ago
blaine-ac-vanilla-wotlk-db-import             Exited (0) 31 hours ago
blaine-ac-vanilla-wotlk-database              Exited (2) 25 hours ago
blaine-ac-vanilla-wotlk-client-data-init      Exited (0) 31 hours ago
blaine-ac-baseline-worldserver                Exited (0) 33 hours ago
blaine-ac-baseline-authserver                 Exited (0) 33 hours ago
blaine-ac-baseline-client-data-init           Exited (0) 35 hours ago
blaine-ac-baseline-db-import                  Exited (0) 35 hours ago
blaine-ac-baseline-database                   Exited (3) 24 hours ago
buildx_buildkit_blaine-ac-baseline-builder0   Up 4 hours
(deck@steamdeck ~)$

## Assistant

Start only the two database containers first:

```bash
/home/deck/bin/docker start \
  blaine-ac-vanilla-wotlk-database \
  blaine-ac-faction-free-database
```

Then run:

```bash
sleep 10
/home/deck/bin/docker ps -a --format 'table {{.Names}}\t{{.Status}}' | grep -E 'vanilla-wotlk-database|faction-free-database'
```

Paste that output. We should not start the authserver or worldservers until both databases remain **Up** or **healthy**.

## User

and btw, this is ALL supposed to be working through a console/interface so I can start servers, etc. we should be making sure we have something working with the console/interface too.

## Assistant

Correct. This is **not supposed to remain a terminal-managed system**.

The intended interface is **blAIne Realm Control**. The prior design only reached the planned/read-only observatory stage; we do **not** currently have a verified working interface that can start and stop the realms. We need to treat that as unfinished, not assume it exists.

The proper operating workflow should provide:

- Start, stop, and restart per realm
- Shared authentication-service awareness
- Database, authserver, and worldserver health
- Live or recent logs
- Vanilla WotLK and Faction Free controls
- Launch the matching WoW client
- Clear failure messages without opening Konsole

For the immediate recovery, terminal commands are diagnostic only. Run this minimal command:

```bash
/home/deck/bin/docker start blaine-ac-vanilla-wotlk-database blaine-ac-faction-free-database
```

Then:

```bash
sleep 10; /home/deck/bin/docker ps -a --format 'table {{.Names}}\t{{.Status}}' | grep -E 'vanilla-wotlk-database|faction-free-database'
```

Once the databases are stable, we will start the shared authserver and both worldservers, then verify the actual **blAIne Realm Control** implementation and make the interface the normal startup mechanism.

## User

(deck@steamdeck ~)$ sleep 10
/home/deck/bin/docker ps -a --format 'table {{.Names}}\t{{.Status}}' | grep -E 'vanilla-wotlk-database|faction-free-database'
blaine-ac-faction-free-database               Up 18 seconds (healthy)
blaine-ac-vanilla-wotlk-database              Up 19 seconds (healthy)
(deck@steamdeck ~)$ 


this was the last one I was running

## Assistant

Both databases are healthy. Start the shared Vanilla authentication server next:

```bash
/home/deck/bin/docker start blaine-ac-vanilla-wotlk-authserver
```

Then verify it stays running:

```bash
sleep 5
/home/deck/bin/docker ps -a --format 'table {{.Names}}\t{{.Status}}' | grep 'blaine-ac-vanilla-wotlk-authserver'
```

Paste that single status line. Once it shows **Up**, we’ll start both worldservers. After the realms are restored, we need to locate and verify the existing Realm Control interface so routine startup no longer depends on Konsole.

## User

(deck@steamdeck ~)$ sleep 5
/home/deck/bin/docker ps -a --format 'table {{.Names}}\t{{.Status}}' | grep 'blaine-ac-vanilla-wotlk-authserver'
blaine-ac-vanilla-wotlk-authserver            Up 14 seconds
(deck@steamdeck ~)$

## Assistant

The authserver is stable. Start both worldservers:

```bash
/home/deck/bin/docker start \
  blaine-ac-vanilla-wotlk-worldserver \
  blaine-ac-faction-free-worldserver
```

Then verify all five runtime containers:

```bash
sleep 15
/home/deck/bin/docker ps -a \
  --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}' |
grep -E 'vanilla-wotlk-(database|authserver|worldserver)|faction-free-(database|worldserver)'
```

Paste the output. After the realms are confirmed running, the next task is to locate the existing Realm Control files and make the interface capable of performing this startup sequence safely.

## User

(deck@steamdeck ~)$ sleep 15
/home/deck/bin/docker ps -a \
  --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}' |
grep -E 'vanilla-wotlk-(database|authserver|worldserver)|faction-free-(database|worldserver)'
blaine-ac-faction-free-worldserver            Up 24 seconds             127.0.0.1:8086->8085/tcp
blaine-ac-faction-free-database               Up 3 minutes (healthy)    3306/tcp, 33060/tcp
blaine-ac-vanilla-wotlk-authserver            Up About a minute         127.0.0.1:3724->3724/tcp
blaine-ac-vanilla-wotlk-worldserver           Up 25 seconds             127.0.0.1:8085->8085/tcp
blaine-ac-vanilla-wotlk-database              Up 3 minutes (healthy)    3306/tcp, 33060/tcp
(deck@steamdeck ~)$

## Assistant

All required runtime services are now online:

- Vanilla database: **healthy**
- Faction Free database: **healthy**
- Shared authserver: **Up** on `127.0.0.1:3724`
- Vanilla worldserver: **Up** on `127.0.0.1:8085`
- Faction Free worldserver: **Up** on `127.0.0.1:8086`

Do not restart anything else.

Now we need to locate the existing control-interface implementation rather than rebuilding it blindly. Run this read-only search:

```bash
find /run/media/deck/blAIne-476GB-SAM/blAIne/azerothcore \
  -maxdepth 5 \
  \( -iname '*control*' \
     -o -iname '*console*' \
     -o -iname '*launcher*' \
     -o -iname 'package.json' \
     -o -iname '*.desktop' \) \
  -print 2>/dev/null | sort | head -200
```

Paste the output. That will show whether the Realm Control interface already exists, where it lives, and what technology it uses.

## User

(deck@steamdeck ~)$ find /run/media/deck/blAIne-476GB-SAM/blAIne/azerothcore \
  -maxdepth 5 \
  \( -iname '*control*' \
     -o -iname '*console*' \
     -o -iname '*launcher*' \
     -o -iname 'package.json' \
     -o -iname '*.desktop' \) \
  -print 2>/dev/null | sort | head -200
(deck@steamdeck ~)$

## Assistant

That confirms there is **no control interface inside the authoritative Azer

## User

why don't we print out the tree to see what is already done

## Assistant

Yes. That is the correct next step. Because the project may be split across the two Samsung paths, print both trees to a file rather than flooding Konsole.

Run:

```bash
OUT=/home/deck/Desktop/azerothcore-directory-tree.txt

{
  for ROOT in \
    /run/media/deck/blAIne-476GB-SAM/blAIne/azerothcore \
    /run/media/deck/blAIne-476GB-SAM/Azerothcore
  do
    echo
    echo "============================================================"
    echo "ROOT: $ROOT"
    echo "============================================================"

    if [[ -d "$ROOT" ]]; then
      find "$ROOT" \
        -maxdepth 6 \
        -type d \
        ! -path '*/.git/*' \
        ! -path '*/node_modules/*' \
        ! -path '*/build/*' \
        ! -path '*/runtime/*' \
        ! -path '*/databases/*' \
        -print |
      sort
    else
      echo "NOT FOUND"
    fi
  done
} > "$OUT"

echo "Saved directory tree to:"
echo "$OUT"
echo
sed -n '1,300p' "$OUT"
```

This will:

- Inspect both known AzerothCore locations
- Show directories down to six levels
- Exclude large generated directories that could overwhelm Konsole
- Save the complete result to `azerothcore-directory-tree.txt` on your Desktop
- Display only the first 300 lines initially

Paste the displayed output here.

## Assistant

You were right to print the tree. My earlier conclusion was wrong because I searched the obsolete lowercase path:

```text
/run/media/deck/blAIne-476GB-SAM/blAIne/azerothcore
```

The actual active root is:

```text
/run/media/deck/blAIne-476GB-SAM/Azerothcore
```

The output shows that interface-related work does exist:

- Promoted scaffold: `Azerothcore/control-plane/`
- Staged control-plane material containing `backend`, `frontend`, `configuration`, `command-catalog`, `tests`, and other components
- `linux/clients/launchers/`
- `linux/scripts/`
- Existing container definitions for Baseline, Vanilla WotLK, and Faction Free

However, the command printed directories only, so it does not yet tell us whether those folders contain functional code or empty scaffolding. fileciteturn0file0

The database permission warnings are harmless. `find` suppressed those paths from the printed results but still tried to traverse them.

Run this targeted file inventory:

```bash
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
OUT=/home/deck/Desktop/azerothcore-control-files.txt

find \
  "$ROOT/control-plane" \
  "$ROOT/intake/20260716/samsung-staging/raw/control-plane" \
  "$ROOT/linux/clients/launchers" \
  "$ROOT/linux/scripts" \
  -maxdepth 6 \
  \( -type f -o -type l \) \
  -printf '%10s bytes  %p\n' \
  2>/dev/null |
sort > "$OUT"

echo "Files found:"
wc -l < "$OUT"
echo
sed -n '1,300p' "$OUT"
```

This will determine whether the control interface was actually implemented, partially implemented, or only architected as directories.

## User

Files found:
31

      1338 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/command-catalog/templates/command-definition-template.yaml
      1348 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/command-catalog/examples/realm-status-concept.yaml
      1488 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/presets/examples/level-15-dungeon-party-concept.yaml
      1775 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/command-catalog/examples/character-level-concept.yaml
       300 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/presets/README.md
       304 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/migrations/README.md
       305 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/backend/adapters/container-runtime/README.md
       307 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/backend/README.md
       310 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/backend/adapters/metrics/README.md
       313 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/backend/adapters/azerothcore/README.md
       313 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/backend/api/README.md
       317 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/backend/adapters/README.md
       319 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/backend/adapters/database/README.md
       321 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/backend/services/README.md
       322 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/tests/README.md
       323 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/records/README.md
       324 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/backend/authorization/README.md
       327 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/backend/adapters/filesystem/README.md
       328 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/documentation/README.md
       329 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/backend/adapters/host/README.md
       331 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/configuration/control-plane.env.example
       334 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/backend/command-broker/README.md
       341 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/command-catalog/README.md
       344 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/configuration/README.md
       357 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/schemas/README.md
       378 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/frontend/README.md
       408 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/README.md
       611 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/schemas/operation-result.schema.yaml
       797 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/schemas/command-definition.schema.yaml
       881 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/presets/templates/preset-definition-template.yaml
       989 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/control-plane/schemas/operation-request.schema.yaml
(deck@steamdeck ~)$

## Assistant

This confirms the control interface was **designed but never implemented**.

All 31 files are documentation, schemas, templates, and conceptual YAML examples. There is no executable backend, frontend application, launcher, service definition, or control script.

More specifically:

- `Azerothcore/control-plane/` contributed **zero files**
- `Azerothcore/linux/clients/launchers/` contributed **zero files**
- `Azerothcore/linux/scripts/` contributed **zero files**
- The staged `frontend/` contains only a `README.md`
- The staged `backend/` contains only `README.md` placeholders
- The command catalog contains concepts, not working commands

So the current state is:

1. The Docker-based Vanilla and Faction Free realms work.
2. Manual startup through Konsole works.
3. The architecture for a control plane exists.
4. The actual server-control interface does not yet exist.

The next useful inspection is the Docker Compose configuration already controlling the realms. That is what the interface must wrap rather than inventing a second management system.

Run:

```bash
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

find \
  "$ROOT/linux/containers/vanilla-wotlk" \
  "$ROOT/linux/containers/faction-free" \
  "$ROOT/linux/containers/baseline" \
  -maxdepth 3 \
  -type f \
  -printf '%p\n' \
  2>/dev/null |
sort
```

That will identify the actual Compose files, environment files, and service configuration from which we can build a minimal working Realm Control interface.

## User

/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/baseline/compose.yaml
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/baseline/compose.yaml.before-host-access
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/baseline/.env
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/faction-free/compose.yaml
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/faction-free/compose.yaml.pre-cache-fix-20260717-200956
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/faction-free/.env
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/vanilla-wotlk/compose.yaml
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/vanilla-wotlk/.env
(deck@steamdeck ~)$

## Assistant

Those are the real deployment definitions the interface must control. The next step is to extract service names and lifecycle relationships without exposing `.env` values.

Run:

```bash
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

for STACK in vanilla-wotlk faction-free
do
  DIR="$ROOT/linux/containers/$STACK"

  echo
  echo "============================================================"
  echo "STACK: $STACK"
  echo "============================================================"

  echo "-- Docker Compose services --"
  (
    cd "$DIR" &&
    /home/deck/bin/docker compose \
      --env-file .env \
      -f compose.yaml \
      config --services
  )

  echo
  echo "-- Control-relevant configuration --"
  grep -nE \
    '^[[:space:]]*(name:|services:|container_name:|depends_on:|restart:|ports:|healthcheck:|profiles:)' \
    "$DIR/compose.yaml"
done
```

This should show:

- The exact Compose service names
- Whether each stack has its own database, authserver, and worldserver
- Dependencies and health checks
- Restart behavior
- Host port mappings

It does **not** print the `.env` file or its passwords. Paste the output, and we can define the first functional Realm Control operations around the existing Compose stacks rather than raw container names.

## User

============================================================
STACK: vanilla-wotlk
============================================================
-- Docker Compose services --
database
db-import
authserver
client-data-init
worldserver

-- Control-relevant configuration --
1:name: blaine-ac-vanilla-wotlk
16:services:
18:    container_name: blaine-ac-vanilla-wotlk-database
25:    restart: unless-stopped
26:    healthcheck:
33:    container_name: blaine-ac-vanilla-wotlk-db-import
50:    depends_on:
55:    container_name: blaine-ac-vanilla-wotlk-client-data-init
69:    container_name: blaine-ac-vanilla-wotlk-authserver
87:    ports:
89:    restart: unless-stopped
90:    depends_on:
97:    container_name: blaine-ac-vanilla-wotlk-worldserver
115:    ports:
119:    restart: unless-stopped
120:    depends_on:
130:    name: blaine-ac-vanilla-wotlk-network
134:    name: blaine-ac-vanilla-wotlk-host-access

============================================================
STACK: faction-free
============================================================
-- Docker Compose services --
realm-database
db-import
worldserver

-- Control-relevant configuration --
1:name: blaine-ac-faction-free
16:services:
18:    container_name: blaine-ac-faction-free-database
26:    restart: unless-stopped
27:    healthcheck:
36:    container_name: blaine-ac-faction-free-db-import
49:    depends_on:
54:    container_name: blaine-ac-faction-free-worldserver
77:    ports:
81:    restart: unless-stopped
82:    depends_on:
90:    name: blaine-ac-faction-free-network
94:    name: blaine-ac-vanilla-wotlk-network
98:    name: blaine-ac-faction-free-host-access
(deck@steamdeck ~)$

## Assistant

I created the first functional **blAIne Realm Control** interface. It wraps the existing Compose deployments and does not rerun `db-import` or `client-data-init`.

[Download the Realm Control installer](sandbox:/mnt/data/install-blaine-realm-control.sh)

After downloading it on the Steam Deck, run:

```bash
chmod +x ~/Downloads/install-blaine-realm-control.sh
~/Downloads/install-blaine-realm-control.sh
```

It installs:

```text
/home/deck/.local/bin/blaine-realm-control
/home/deck/Desktop/blAIne Realm Control.desktop
```

The interface provides:

- Start or stop both realms
- Start, stop, or restart Vanilla WotLK
- Start, stop, or restart Faction Free
- Shared authentication-service dependency handling
- Database health checks
- Current container and port status
- Recent logs for each persistent service
- Protection against stopping Vanilla’s shared services while Faction Free is running

Your servers are already online, so installing this should not stop or restart them. After installation, open **blAIne Realm Control** from the Desktop. Client launching is not included yet because the authoritative client executable and Wine launch configuration still need to be verified.

## User

(deck@steamdeck ~)$ chmod +x ~/Downloads/install-blaine-realm-control.sh
~/Downloads/install-blaine-realm-control.sh

Installed:
  /home/deck/.local/bin/blaine-realm-control
  /home/deck/Desktop/blAIne Realm Control.desktop

Open "blAIne Realm Control" from the Desktop.
(deck@steamdeck ~)$

## Assistant

Installation succeeded.

Open **blAIne Realm Control** from the Desktop. It should launch a Konsole-based menu showing the current status of:

- Vanilla database
- Shared authserver
- Vanilla worldserver
- Faction Free database
- Faction Free worldserver

Because the servers are already running, the initial screen should show them as `running`, with both databases healthy.

Open it and paste the first screen if anything looks incorrect.

## User

blAIne Realm Control
AzerothCore local realm manager

Shared infrastructure
  Vanilla database               running
  Authentication server          running

Vanilla WotLK
  Worldserver                    running

Faction Free
  Realm database                 running
  Worldserver                    running

Published local ports
blaine-ac-faction-free-worldserver  127.0.0.1:8086->8085/tcp
blaine-ac-vanilla-wotlk-authserver  127.0.0.1:3724->3724/tcp
blaine-ac-vanilla-wotlk-worldserver  127.0.0.1:8085->8085/tcp

Actions
  1) Start all realms
  2) Stop all realms
  3) Start Vanilla WotLK
  4) Stop Vanilla WotLK
  5) Restart Vanilla WotLK
  6) Start Faction Free
  7) Stop Faction Free
  8) Restart Faction Free
  9) Refresh status
 10) View recent logs
  0) Exit

Select:

## Assistant

The interface is working correctly. It is reading the live Docker state and shows all five runtime services online with the expected ports.

The safest functional control test is Faction Free:

1. Select `7` to stop Faction Free.
2. Confirm its database and worldserver change to `exited`.
3. Select `6` to start Faction Free again.
4. Confirm both return to `running`.

Vanilla and the shared authentication server should remain online throughout that test.

After validation, the control script should be copied into the authoritative project under:

```text
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/scripts/
```

so it becomes part of the managed project rather than existing only in `/home/deck/.local/bin`.

## User

thats fucking cool

## Assistant

Yeah. That is the first real **operator-facing control surface** for the project—not just infrastructure hidden behind Docker commands.

Now the realms behave like a system you operate, not a collection of containers you manually babysit. The next major upgrade is a proper graphical interface with realm cards, status indicators, logs, client launch buttons, and startup-on-boot controls.

## User

ok, now I still need a way to launch the client as well

## User

nvm, i forgot I added it to steam

## Assistant

That works. Use **blAIne Realm Control** to start the servers, then launch the client from Steam. That is already a practical operating workflow.

## User

[Image attachment]

we need to figure out why the faction free server is still showing red for the names.

## Assistant

The screenshot narrows this down significantly.

The guards are **not attacking you**, so the earlier Faction Free hostility patch is affecting behavior. But their names remain red because the client still receives a **hostile faction reaction** for those NPCs. AzerothCore derives creature friendliness/hostility from `FactionTemplate` relationships, including hostile masks and enemy-faction entries. citeturn297835search2

So we likely fixed:

```text
Can this NPC attack the opposing-faction player?
```

but not:

```text
What reaction should the client display for this NPC?
```

The correction probably belongs in either:

- per-player update-field handling for `UNIT_FIELD_FACTIONTEMPLATE`, or
- `Unit::GetReactionTo` / faction-reaction logic,

rather than the capital-hostility check we changed earlier.

Run this **read-only audit**:

```bash
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
SRC="$ROOT/repositories/derived/azerothcore-wotlk-faction-free"
OUT=/home/deck/Desktop/faction-free-reaction-audit.txt

{
  echo "== Source path =="
  echo "$SRC"

  echo
  echo "== Git state =="
  git -C "$SRC" status --short 2>&1

  echo
  echo "== Relevant PlayerUpdates code =="
  grep -nE -C 8 \
    'Faction Free|faction.?free|hostile|Hostile|capital|Capital|UNIT_FIELD_FACTIONTEMPLATE|GetReaction' \
    "$SRC/src/server/game/Entities/Player/PlayerUpdates.cpp" 2>&1

  echo
  echo "== Core reaction functions =="
  grep -RInE -C 4 \
    'GetReactionTo|GetFactionReactionTo|IsHostileTo|IsFriendlyTo|UNIT_FIELD_FACTIONTEMPLATE' \
    "$SRC/src/server/game/Entities/Unit" \
    "$SRC/src/server/game/Entities/Player" \
    2>/dev/null | head -220

  echo
  echo "== Faction Free module/upstream references =="
  grep -RInE -C 4 \
    'reaction|hostile|friendly|FactionTemplate|UNIT_FIELD_FACTIONTEMPLATE|capital' \
    "$ROOT/custom/faction-free/upstream" \
    "$SRC/modules" \
    2>/dev/null | head -220

  echo
  echo "== Effective Faction Free configuration =="
  /home/deck/bin/docker exec \
    blaine-ac-faction-free-worldserver \
    sh -lc '
      CONF=$(find / -type f -name worldserver.conf 2>/dev/null | head -1)
      echo "CONF=$CONF"
      test -n "$CONF" &&
        grep -niE "faction|reaction|hostile|friendly|interfaction|cross.?faction" "$CONF" |
        head -160
    ' 2>&1
} > "$OUT"

echo "Saved:"
echo "$OUT"
echo
sed -n '1,300p' "$OUT"
```

Paste that output. We should identify the exact missing reaction path before changing or rebuilding anything.

## Assistant

The audit confirms the current patch is aimed at the wrong subsystem.

`PlayerUpdates.cpp` only changes whether Stormwind is treated as a hostile PvP area:

```cpp
pvpInfo.IsInHostileArea = false;
```

That does **not** change the faction template sent to the client. The client still sees those guards as Alliance units while your character is Horde, so it renders their names red. Meanwhile, the server-side reaction path still reaches `FactionTemplateEntry::IsHostileTo()` and can return `REP_HOSTILE`. fileciteturn1file0

We should **not** blindly modify `Unit::GetReactionTo()`. That function also controls attack validity, healing, dispels, assistance, spell range, threat, and other combat behavior. A broad override there could cause substantial side effects.

The correct target is likely the viewer-specific update-field path: when the Faction Free worldserver sends `UNIT_FIELD_FACTIONTEMPLATE` to a player, it needs to present an appropriate friendly faction template without globally changing the NPC’s actual faction.

Run this read-only source extraction:

```bash
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
SRC="$ROOT/repositories/derived/azerothcore-wotlk-faction-free"
OUT=/home/deck/Desktop/faction-free-update-field-audit.txt

{
  echo "== BuildValues update implementations =="
  grep -RInE \
    'BuildValues(Update|Create)|BuildCreateUpdateBlockForPlayer|BuildFieldsUpdate' \
    "$SRC/src/server/game/Entities" \
    "$SRC/src/server/game/Server" \
    2>/dev/null

  echo
  echo "== Faction-template update-field references =="
  grep -RInE -C 8 \
    'UNIT_FIELD_FACTIONTEMPLATE' \
    "$SRC/src/server/game" \
    2>/dev/null

  echo
  echo "== Full reaction implementation =="
  sed -n '7100,7272p' \
    "$SRC/src/server/game/Entities/Unit/Unit.cpp"

  echo
  echo "== Existing viewer-specific field substitutions =="
  grep -RInE -C 6 \
    'target.*Player|receiver.*Player|viewer.*Player|update.*field|field.*value' \
    "$SRC/src/server/game/Entities/Object" \
    "$SRC/src/server/game/Entities/Unit" \
    "$SRC/src/server/game/Entities/Creature" \
    2>/dev/null | head -300
} > "$OUT"

echo "Saved:"
echo "$OUT"
echo
sed -n '1,360p' "$OUT"
```

That should expose the exact function where AzerothCore already alters values per receiving player. Once we identify that hook, we can implement the color correction narrowly for the Faction Free build instead of destabilizing the entire reaction system.

## Assistant

We found the correct mechanism.

The pinned core already has a **viewer-specific faction-template patch hook**:

```cpp
UnitScript::OnPatchValuesUpdate(
    Unit const* unit,
    ByteBuffer& valuesUpdateBuf,
    BuildValuesCachePosPointers& posPointers,
    Player* target
)
```

`Unit::PatchValuesUpdate()` tracks the precise packet position of `UNIT_FIELD_FACTIONTEMPLATE`, then calls that module hook. AzerothCore itself already uses the same technique for cross-faction group members: it sends the receiving player’s faction template instead of the unit’s actual faction template. citeturn966513view0turn966513view1turn772275view0

That means:

- We do **not** need to rewrite `Unit::GetReactionTo()`.
- We do **not** need another broad core patch.
- We can fix the red names inside the Faction Free module.
- The NPC’s real server-side faction can remain unchanged.
- Only the faction value presented to that specific client is substituted.

Your local output confirms that the normal reaction code still returns hostile based on the faction templates, which explains the red names. fileciteturn2file0

The only unresolved issue is **which NPCs should receive the visual substitution**. We must inspect the existing Faction Free code so hostile monsters do not accidentally become visually friendly.

Run this targeted audit:

```bash
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
SRC="$ROOT/repositories/derived/azerothcore-wotlk-faction-free"
OUT=/home/deck/Desktop/faction-free-module-audit.txt

{
  echo "== Faction Free implementation files =="

  for DIR in \
    "$SRC/custom" \
    "$SRC/modules" \
    "$ROOT/custom/faction-free/upstream"
  do
    if [[ -d "$DIR" ]]; then
      echo
      echo "-- $DIR --"
      find "$DIR" \
        -maxdepth 5 \
        -type f \
        \( -name '*.cpp' -o -name '*.h' -o -name '*.conf' \
           -o -name '*.dist' -o -name 'CMakeLists.txt' \
           -o -name '*.md' \) \
        -print
    fi
  done | sort

  echo
  echo "== Existing faction and reaction logic =="

  grep -RInE -C 7 \
    'OnPatchValuesUpdate|IfNormalReaction|UnitScript|FactionTemplate|GetFaction|GetTeam|TEAM_ALLIANCE|TEAM_HORDE|ALLIANCE|HORDE|IsGuard|NPC_FLAG|hostile|friendly' \
    "$SRC/custom" \
    "$SRC/modules" \
    "$ROOT/custom/faction-free/upstream" \
    2>/dev/null |
  head -400

  echo
  echo "== Local update-packet hook API =="

  grep -nE -C 12 \
    'IsCustomBuildValuesUpdate|ShouldTrackValuesUpdatePosByIndex|OnPatchValuesUpdate' \
    "$SRC/src/server/game/Scripting/ScriptDefines/UnitScript.h"

  echo
  echo "== Local faction-template packet patch =="

  grep -nE -C 55 \
    'void Unit::PatchValuesUpdate|UNIT_FIELD_FACTIONTEMPLATE|OnPatchValuesUpdate' \
    "$SRC/src/server/game/Entities/Unit/Unit.cpp" |
  head -260

  echo
  echo "== Packet-position structure =="

  grep -RInE -C 20 \
    'struct BuildValuesCachePosPointers|UnitFieldFactionTemplatePos' \
    "$SRC/src/server/game/Entities" \
    2>/dev/null |
  head -180
} > "$OUT"

echo "Saved:"
echo "$OUT"
echo
sed -n '1,420p' "$OUT"
```

This should give us enough information to write the actual narrow module patch next.

## Assistant

We found the likely cause. The original Faction Free package is **not server-only**.

Its SQL remaps Alliance NPCs to faction `11` and Horde NPCs to faction `85`, while its changelog explicitly says it rebuilt **`Patch-F.MPQ` with a corrected `FactionTemplate.dbc`**. The NPC behavior indicates the SQL side is working; the red names strongly indicate the Steam-launched client is still loading the stock faction table. fileciteturn3file0

So we should verify the client patch before writing any new C++ code. The previous file inventory excluded `.MPQ` files, meaning the required patch may already be preserved in the project but never installed into the client Steam launches.

Leave the game open and run this read-only check:

```bash
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

echo "== Running WoW processes =="
FOUND=0
for PID in $(pgrep -f '[W]ow\.exe' 2>/dev/null); do
    FOUND=1
    echo
    echo "PID: $PID"
    echo -n "Working directory: "
    readlink -f "/proc/$PID/cwd" 2>/dev/null || echo "unavailable"
    echo -n "Command: "
    tr '\0' ' ' < "/proc/$PID/cmdline" 2>/dev/null
    echo
done

if [[ "$FOUND" -eq 0 ]]; then
    echo "No running Wow.exe process found."
fi

echo
echo "== Preserved Patch-F.MPQ files =="
find \
  "$ROOT" \
  /run/media/deck/blAIneXPLAT/azerothcore \
  -type f \
  -iname 'Patch-F.MPQ' \
  -printf '%10s bytes  %p\n' \
  2>/dev/null |
sort

echo
echo "== Known WoW clients =="
find \
  "$ROOT" \
  /run/media/deck/blAIneXPLAT/azerothcore \
  -type f \
  -iname 'Wow.exe' \
  -printf '%p\n' \
  2>/dev/null |
sort
```

Paste the output. Once we have the exact Steam client directory and the preserved patch location, we can install it into that client’s `Data` directory and test again without rebuilding the server.

## User

== Running WoW processes ==

PID: 56702
Working directory: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw
Command: /home/deck/.local/share/Steam/ubuntu12_32/reaper SteamLaunch AppId=3143007011 -- /home/deck/.local/share/Steam/steamapps/common/SteamLinuxRuntime_4/_v2-entry-point --verb=waitforexitandrun -- /home/deck/.local/share/Steam/steamapps/common/Proton - Experimental/proton waitforexitandrun /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Wow.exe 

PID: 56703
Working directory: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw
Command: /home/deck/.local/share/Steam/steamapps/common/SteamLinuxRuntime_4/pressure-vessel/libexec/steam-runtime-tools-0/srt-bwrap --args 26 /usr/lib/pressure-vessel/from-host/libexec/steam-runtime-tools-0/pv-adverb --prefix=/usr/lib/pressure-vessel/from-host --generate-locales --fd 11 --regenerate-ld.so-cache /var/pressure-vessel/ldso --add-ld.so-path /usr/lib/pressure-vessel/overrides/lib/x86_64-linux-gnu --add-ld.so-path /usr/lib/pressure-vessel/overrides/lib/i386-linux-gnu --set-ld-library-path /usr/lib/pressure-vessel/overrides/lib/x86_64-linux-gnu/aliases:/usr/lib/pressure-vessel/overrides/lib/i386-linux-gnu/aliases --overrides-path /usr/lib/pressure-vessel/overrides --assign-fd=1=3 --assign-fd=2=4 --ld-preload=/home/deck/.local/share/Steam/ubuntu12_32/gameoverlayrenderer.so --ld-preload=/home/deck/.local/share/Steam/ubuntu12_64/gameoverlayrenderer.so -- /home/deck/.local/share/Steam/steamapps/common/Proton - Experimental/proton waitforexitandrun /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Wow.exe 

PID: 56801
Working directory: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw
Command: /usr/lib/pressure-vessel/from-host/libexec/steam-runtime-tools-0/pv-adverb --prefix=/usr/lib/pressure-vessel/from-host --generate-locales --fd 11 --regenerate-ld.so-cache /var/pressure-vessel/ldso --add-ld.so-path /usr/lib/pressure-vessel/overrides/lib/x86_64-linux-gnu --add-ld.so-path /usr/lib/pressure-vessel/overrides/lib/i386-linux-gnu --set-ld-library-path /usr/lib/pressure-vessel/overrides/lib/x86_64-linux-gnu/aliases:/usr/lib/pressure-vessel/overrides/lib/i386-linux-gnu/aliases --overrides-path /usr/lib/pressure-vessel/overrides --assign-fd=1=3 --assign-fd=2=4 --ld-preload=/home/deck/.local/share/Steam/ubuntu12_32/gameoverlayrenderer.so --ld-preload=/home/deck/.local/share/Steam/ubuntu12_64/gameoverlayrenderer.so -- /home/deck/.local/share/Steam/steamapps/common/Proton - Experimental/proton waitforexitandrun /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Wow.exe 

PID: 56825
Working directory: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw
Command: python3 /home/deck/.local/share/Steam/steamapps/common/Proton - Experimental/proton waitforexitandrun /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Wow.exe 

PID: 56829
Working directory: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw
Command: c:\windows\system32\steam.exe /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Wow.exe                                                                                                                                                                                                                       

PID: 56937
Working directory: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw
Command: Z:\run\media\deck\blAIne-476GB-SAM\Azerothcore\private\intake\20260716\client\imported-chromiecraft-20260716\raw\Wow.exe                                                                                                                                                                                                                 

== Preserved Patch-F.MPQ files ==
   9124021 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/upstream/mpq/Patch-F.mpq

== Known WoW clients ==
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Wow.exe
/run/media/deck/blAIneXPLAT/azerothcore/private/intake/20260716/client/ChromieCraft_3.3.5a/ChromieCraft_3.3.5a/Wow.exe
/run/media/deck/blAIneXPLAT/azerothcore/private/intake/20260716/client/ChromieCraft_3.3.5a.__verified-copy-precutover__/ChromieCraft_3.3.5a/Wow.exe
(deck@steamdeck ~)$

## Assistant

That confirms the missing piece:

- Steam launches this client:  
  `/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Wow.exe`
- The required Faction Free client patch exists here:  
  `/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/upstream/mpq/Patch-F.mpq`

The upstream package explicitly says this MPQ contains the corrected `FactionTemplate.dbc`, which is what controls the client-side faction-name colors. fileciteturn3file0

Close WoW completely, then run:

```bash
CLIENT=/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw
PATCH=/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/upstream/mpq/Patch-F.mpq
DEST="$CLIENT/Data/Patch-F.MPQ"

if pgrep -f '[W]ow\.exe' >/dev/null; then
    echo "ERROR: WoW is still running. Close it before installing the patch."
else
    EXISTING="$(find "$CLIENT/Data" -maxdepth 1 -type f -iname 'patch-f.mpq' -print -quit)"

    if [[ -n "$EXISTING" ]]; then
        BACKUP="${EXISTING}.backup-$(date +%Y%m%d-%H%M%S)"
        cp -a "$EXISTING" "$BACKUP"
        rm -f "$EXISTING"
        echo "Backed up existing patch to: $BACKUP"
    fi

    install -m 0644 "$PATCH" "$DEST"
    sync

    echo
    sha256sum "$PATCH" "$DEST"
fi
```

The two SHA-256 values should match. Then relaunch WoW from Steam and enter Faction Free again.

Stormwind NPC names should no longer appear hostile red. They may display green or yellow depending on the faction relationship encoded in the patch.

This is currently a **shared-client test**. While `Patch-F.MPQ` is installed, it will also affect Vanilla WotLK when launched through this same Steam shortcut. After validation, we should create separate Vanilla and Faction Free client profiles so the appropriate MPQ is automatically enabled for each realm.

## User

4fef7ed6a3b24c90235ae902ffc8e77dc476fbee073f749469f8fa8ce193feff  /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/upstream/mpq/Patch-F.mpq
4fef7ed6a3b24c90235ae902ffc8e77dc476fbee073f749469f8fa8ce193feff  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Data/Patch-F.MPQ
(deck@steamdeck ~)$

## Assistant

The patch copied correctly. The matching SHA-256 hashes confirm the client’s `Data/Patch-F.MPQ` is byte-for-byte identical to the preserved Faction Free patch.

Now:

1. Make sure every WoW/Proton process has closed.
2. Relaunch the client from Steam.
3. Log into **Faction Free**.
4. Return to Stormwind and check the NPC name colors.

No server rebuild or restart is required for this test because the change is entirely client-side.

If the names are still red after a full client restart, the next checks are MPQ load order and whether the ChromieCraft client already contains another faction DBC patch overriding `Patch-F.MPQ`.

## User

[Image attachment]

that worked. I now have a successful Faction Free server as well as a vanilla wotlk

## Assistant

Confirmed. The screenshot shows the Faction Free client patch is loading correctly—the NPC name is now green rather than hostile red.

You now have:

- A functioning **Vanilla WotLK** realm
- A functioning **Faction Free** realm
- Shared authentication with separate realm databases and worldservers
- A working **blAIne Realm Control** interface
- The required Faction Free server changes and matching client-side `Patch-F.MPQ`

The remaining architectural cleanup is client separation. The current Steam client has the Faction Free MPQ installed globally, so launching Vanilla through that same client may still use Faction Free visual/faction data. The next step should be separate **Vanilla** and **Faction Free** client profiles or launchers, with the patch enabled only for Faction Free.

## User

[Image attachment]

[Image attachment]

I'm not sure why there is a 1 on vanilla, and nothing on faction free. I was able to log into both, I see different experience bars for each realm. I would imagine they would retain separate inventories and level gains independantly?

## Assistant

The `(1)` is the **character count for your account on Vanilla WotLK**.

The blank Faction Free column does **not** mean the character is missing. It means the shared authserver currently has no count—or a zero/stale count—in `acore_auth.realmcharacters` for realm ID 2.

Your actual character data is separate:

- Vanilla inventory, level, XP, quests, gold, position, mail, cooldowns, etc. live in the Vanilla `acore_characters` database.
- Faction Free has its own `acore_characters` database.
- Only the login account, password, account security/GM level, and realm list are shared.

The different XP bars already demonstrate that the two character records are diverging independently. Changes made on one realm should not affect the other.

The likely reason for the blank count is that Faction Free was cloned with an existing character, but the shared auth database’s realm-character summary was never synchronized for realm 2.

Run this read-only audit:

```bash
ACCOUNT_ID="$(
  /home/deck/bin/docker exec \
    blaine-ac-vanilla-wotlk-database \
    sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
      SELECT id
      FROM acore_auth.account
      WHERE UPPER(username) = UPPER('\''Exo'\'')
      LIMIT 1;
    "'
)"

echo "Account ID: $ACCOUNT_ID"

echo
echo "== Shared auth realm counts =="
/home/deck/bin/docker exec \
  blaine-ac-vanilla-wotlk-database \
  sh -lc 'id="$1"; mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
    SELECT realmid, acctid, numchars
    FROM acore_auth.realmcharacters
    WHERE acctid = ${id}
    ORDER BY realmid;
  "' _ "$ACCOUNT_ID"

echo
echo "== Vanilla actual characters =="
/home/deck/bin/docker exec \
  blaine-ac-vanilla-wotlk-database \
  sh -lc 'id="$1"; mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
    SELECT guid, name, level, xp, money
    FROM acore_characters.characters
    WHERE account = ${id};
  "' _ "$ACCOUNT_ID"

echo
echo "== Faction Free actual characters =="
/home/deck/bin/docker exec \
  blaine-ac-faction-free-database \
  sh -lc 'id="$1"; mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
    SELECT guid, name, level, xp, money
    FROM acore_characters.characters
    WHERE account = ${id};
  "' _ "$ACCOUNT_ID"
```

That will verify both independent character records and identify the exact missing realm-count row before we repair the display.

## User

so then I feel like there is a fundamental issue with this. if I make a character on vanilla, I don't think it should AUTO create a character of the same name/looks on Faction Free. I guess the requirement to have characters available on whatever servers they can run on doesn't really make sense.

## Assistant

Yes. Your revised conclusion is the better architecture.

The character on Faction Free was almost certainly **copied when the Faction Free character database was cloned from Vanilla**. It is not being continuously auto-created or synchronized. The different XP bars show the two records are already independent.

The correct model should be:

- **Shared account/authentication**
  - Same username and password
  - Same account security/GM permissions
  - One realm-selection screen

- **Realm-local characters**
  - Characters are created separately on each realm
  - Level, XP, inventory, gold, quests, location, mail, professions, and achievements remain isolated
  - The same character name may exist independently on multiple realms because each realm has its own character database

- **Optional explicit portability**
  - “Copy character to realm”
  - “Clone character for testing”
  - “Transfer character”
  - Only when manually requested and compatibility checks pass
  - Never automatic and never live-synchronized

The earlier requirement that characters should automatically appear on every compatible realm is risky. Even two apparently compatible realms can diverge in:

- Item IDs or custom items
- Spells and talents
- Quest state
- Reputation rules
- Race/faction restrictions
- Modules and custom database content
- Maps, locations, and progression systems

So the revised requirement should be:

> Accounts are shared across realms. Character state is realm-specific by default. Character copying or transfer is an explicit, audited operation subject to compatibility validation.

The `(1)` beside Vanilla is merely the authserver’s cached realm-character count. The blank Faction Free count is a separate bookkeeping issue and does not imply shared character state.

For the existing copied `Exo`, there are two reasonable choices:

1. Keep both records as independent test characters.
2. Delete the Faction Free copy and create a fresh Faction Free character, which better validates the intended realm isolation.

For a clean architecture test, option 2 is preferable.

## User

YES, that is the appropriate method, have a "clone to realm" option, IF the character can be used on other servers.

## Assistant

Agreed. That should be the canonical design:

### Default behavior

Characters belong to one realm only.

Creating a character on Vanilla must not automatically create or expose it on Faction Free.

### Explicit portability

The control interface can later provide:

**Clone to Realm**

That operation should:

- Verify the destination realm supports the character’s race and class
- Validate items, spells, talents, quests, reputations, professions, currencies, and location
- Detect custom content that does not exist on the destination
- Show incompatibilities before copying
- Create a separate destination character record
- Preserve the source character unchanged
- Never establish live synchronization

The destination clone would become an independent character from the moment it is created.

A useful compatibility result would look like:

```text
Exo → Faction Free

Compatible:
- Race and class
- Level and XP
- Standard inventory
- Professions
- Gold

Requires conversion:
- Alliance/Horde reputation mappings
- Current location

Unsupported:
- 2 realm-specific items

Result: Clone blocked until unsupported items are removed or replaced
```

This also means we should clean up the current accidental Faction Free copy and create a fresh character there, so the system accurately reflects the new realm-local model.

## User

agreed. do I need to delete the character?

## Assistant

For a clean test of the new realm-local model, delete **only the Faction Free copy**.

Do it from the character-selection screen after confirming **Faction Free** is the selected realm. Deleting it there affects only the Faction Free character database; the Vanilla character remains intact.

You do not strictly have to delete it, but keeping the cloned copy makes it harder to verify that future characters are being created independently. After deletion:

1. Confirm Vanilla still shows the original character.
2. Switch to Faction Free.
3. Create a new character there manually.
4. Verify its level, inventory, XP, and progress remain independent.

## User

I have confirmed the deletion and creation of a new character on Faction Free

## Assistant

That confirms the intended architecture is working:

- Shared account authentication
- Separate character databases per realm
- Deleting the Faction Free character did not affect Vanilla
- Creating a new Faction Free character produced an independent character state

The current model is now:

> Accounts are shared. Characters are realm-local. Cross-realm availability happens only through an explicit future **Clone to Realm** operation.

After logging out to the realm list, Faction Free may now show `(1)` in the Characters column. If it remains blank, that is only the shared auth database’s `realmcharacters` count not updating correctly; the actual character isolation is already verified.

## User

yes, there is a 1 on the faction free realm

## Assistant

Good. That confirms the realm-character count is updating correctly too.

Current state is now clean:

- Vanilla WotLK: 1 independent character
- Faction Free: 1 independent character
- Shared login account
- Separate XP, inventory, gold, quests, and progression
- No automatic character synchronization
- Future portability reserved for an explicit **Clone to Realm** workflow only

## User

ok, the next step I think is to clone the vanilla server again, and prepare to make a Wargoblin server

## Assistant

Yes. The correct parent is **Vanilla WotLK**, not Faction Free.

I am treating **Wargoblin** as the planned realm that adds playable Worgen and Goblin support to the WotLK 3.3.5a base. Those races were introduced as playable races in Cataclysm, so this realm will likely require both server-side changes and a realm-specific client patch bundle. citeturn794929search5

Proposed identity:

```text
Realm name:       Wargoblin
Realm ID:         3
World port:       8087
Compose project:  blaine-ac-wargoblin
Source:           azerothcore-wotlk-wargoblin
Parent:           Vanilla WotLK
Authentication:   shared Vanilla authserver
Characters DB:    independent Wargoblin database
Client profile:   separate from Vanilla and Faction Free
```

It should inherit the validated Vanilla baseline and AHBot, but **none** of the Faction Free SQL, source patch, or `Patch-F.MPQ`.

Before cloning, run this single read-only preflight:

```bash
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
DOCKER=/home/deck/bin/docker
SRC="$ROOT/repositories/derived/azerothcore-wotlk-vanilla"

echo "== Existing Wargoblin material =="
find "$ROOT" -maxdepth 5 -iname '*wargoblin*' -print 2>/dev/null

echo
echo "== Existing Wargoblin containers =="
"$DOCKER" ps -a --format '{{.Names}}' | grep -i wargoblin || echo "NONE"

echo
echo "== Realm IDs and ports =="
"$DOCKER" exec blaine-ac-vanilla-wotlk-database \
  sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
    SELECT id, name, address, port
    FROM acore_auth.realmlist
    ORDER BY id;
  "'

echo
echo "== Vanilla source state =="
git -C "$SRC" status --short
git -C "$SRC" rev-parse HEAD
git -C "$SRC/modules/mod-ah-bot-plus" rev-parse HEAD
```

This verifies that realm ID `3`, port `8087`, and the Wargoblin paths are unused, while also confirming the exact parent source state. Paste the output, and the next operation will create the isolated Wargoblin clone without touching the two working realms.

## User

== Existing Wargoblin material ==

== Existing Wargoblin containers ==
NONE

== Realm IDs and ports ==
mysql: [Warning] Using a password on the command line interface can be insecure.
1       Vanilla WotLK   127.0.0.1       8085
2       Faction Free    127.0.0.1       8086

== Vanilla source state ==
?? replaced-modules/
34a8bd6655c02448d3da6195dcd00647f634dde3
1822d96072a5168a775551fa5017ec947c9fbf7b
(deck@steamdeck ~)$

## Assistant

The namespace is clear:

- Realm ID `3` is free.
- Port `8087` is free.
- No Wargoblin files or containers exist.
- Vanilla core and AHBot pins are correct.

The only issue is the untracked `replaced-modules/` directory. We should determine whether it is merely the quarantined wrong AHBot module before cloning. Run this read-only check:

```bash
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
SRC="$ROOT/repositories/derived/azerothcore-wotlk-vanilla"

echo "== replaced-modules inventory =="
if [[ -d "$SRC/replaced-modules" ]]; then
    du -sh "$SRC/replaced-modules"
    find "$SRC/replaced-modules" \
      -maxdepth 4 \
      \( -type f -o -type l \) \
      -printf '%p\n' |
    sort |
    head -200
else
    echo "NOT FOUND"
fi

echo
echo "== Active modules =="
find "$SRC/modules" \
  -mindepth 1 \
  -maxdepth 1 \
  -type d \
  -printf '%f\n' |
sort

echo
echo "== Git view of replaced-modules =="
git -C "$SRC" status --short --untracked-files=all -- replaced-modules | head -200
```

If that directory contains only the previously rejected AHBot module, we will exclude it from the Wargoblin clone rather than copy or delete it. Then we can create:

```text
repositories/derived/azerothcore-wotlk-wargoblin
linux/containers/wargoblin
linux/runtime/wargoblin
linux/databases/wargoblin
linux/builds/wargoblin
```

with an independent character database and the shared Vanilla authentication network.

## User

(deck@steamdeck ~)$ ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
SRC="$ROOT/repositories/derived/azerothcore-wotlk-vanilla"

echo "== replaced-modules inventory =="
if [[ -d "$SRC/replaced-modules" ]]; then
    du -sh "$SRC/replaced-modules"
    find "$SRC/replaced-modules" \
      -maxdepth 4 \
      \( -type f -o -type l \) \
      -printf '%p\n' |
    sort |
    head -200
else
    echo "NOT FOUND"
fi

echo
echo "== Active modules =="
find "$SRC/modules" \
  -mindepth 1 \
  -maxdepth 1 \
  -type d \
  -printf '%f\n' |
sort

echo
echo "== Git view of replaced-modules =="
git -C "$SRC" status --short --untracked-files=all -- replaced-modules | head -200
== replaced-modules inventory ==
868K    /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/conf/mod_ahbot.conf.dist
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/.editorconfig
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/.gitattributes
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/.git/config
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/.git/description
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/.git/HEAD
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/.git/hooks/applypatch-msg.sample
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/.git/hooks/commit-msg.sample
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/.git/hooks/fsmonitor-watchman.sample
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/.git/hooks/post-update.sample
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/.git/hooks/pre-applypatch.sample
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/.git/hooks/pre-commit.sample
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/.git/hooks/pre-merge-commit.sample
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/.git/hooks/prepare-commit-msg.sample
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/.git/hooks/pre-push.sample
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/.git/hooks/pre-rebase.sample
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/.git/hooks/pre-receive.sample
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/.git/hooks/push-to-checkout.sample
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/.git/hooks/sendemail-validate.sample
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/.git/hooks/update.sample
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/.github/ISSUE_TEMPLATE/bug_report.yml
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/.github/ISSUE_TEMPLATE/feature_request.yml
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/.github/workflows/core-build.yml
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/.gitignore
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/.git/index
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/.git/info/exclude
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/.git/logs/HEAD
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/.git/packed-refs
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/include.sh
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/pull_request_template.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/README.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/src/ah_bot_loader.cpp
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/src/AuctionHouseBotAuctionHouseScript.cpp
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/src/AuctionHouseBotAuctionHouseScript.h
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/src/AuctionHouseBotCommon.cpp
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/src/AuctionHouseBotCommon.h
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/src/AuctionHouseBotConfig.cpp
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/src/AuctionHouseBotConfig.h
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/src/AuctionHouseBot.cpp
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/src/AuctionHouseBot.h
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/src/AuctionHouseBotMailScript.cpp
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/src/AuctionHouseBotMailScript.h
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/src/AuctionHouseBotScript.cpp
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/src/AuctionHouseBotWorldScript.cpp
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/src/AuctionHouseBotWorldScript.h
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915/src/cs_ah_bot.cpp

== Active modules ==
mod-ah-bot-plus

== Git view of replaced-modules ==
?? replaced-modules/mod-ah-bot-wrong-20260717-161915/
(deck@steamdeck ~)$

## Assistant

Confirmed. `replaced-modules/` contains only the rejected AHBot implementation. It should remain preserved in Vanilla but be **excluded from the Wargoblin clone**. The active Vanilla module set is clean: only `mod-ah-bot-plus` at the validated pin.

Before creating anything, we need the exact deployment definitions so Wargoblin becomes a proper child realm with:

- Its own database and worldserver
- Shared Vanilla authentication
- No duplicate authserver
- Realm ID `3`
- Port `8087`
- Independent characters
- No Faction Free modifications

Run this read-only capture:

```bash
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
OUT=/home/deck/Desktop/wargoblin-clone-inputs.txt

{
  for STACK in vanilla-wotlk faction-free
  do
    DIR="$ROOT/linux/containers/$STACK"

    echo
    echo "============================================================"
    echo "STACK: $STACK"
    echo "============================================================"

    echo
    echo "== compose.yaml =="
    cat "$DIR/compose.yaml"

    echo
    echo "== .env keys and non-secret deployment values =="
    awk -F= '
      /^[[:space:]]*#/ || /^[[:space:]]*$/ { next }
      {
        key=$1
        value=substr($0, index($0, "=")+1)

        if (key ~ /(PASS|PASSWORD|SECRET|TOKEN|KEY|CREDENTIAL)/)
          value="<REDACTED>"

        printf "%s=%s\n", key, value
      }
    ' "$DIR/.env"
  done
} > "$OUT"

echo "Saved:"
echo "$OUT"
echo
sed -n '1,420p' "$OUT"
```

Paste the output. I will then produce one guarded clone operation that excludes `replaced-modules/`, creates the Wargoblin source and runtime structure, assigns realm ID `3` and port `8087`, and leaves both working realms untouched.

## User

============================================================
STACK: vanilla-wotlk
============================================================

== compose.yaml ==
name: blaine-ac-vanilla-wotlk

x-source-build: &source-build
  context: ../../../repositories/derived/azerothcore-wotlk-vanilla
  dockerfile: apps/docker/Dockerfile
  args:
    USER_ID: "1000"
    GROUP_ID: "1000"
    DOCKER_USER: acore

x-database-environment: &database-environment
  AC_LOGIN_DATABASE_INFO: "database;3306;root;${MYSQL_ROOT_PASSWORD};acore_auth"
  AC_WORLD_DATABASE_INFO: "database;3306;root;${MYSQL_ROOT_PASSWORD};acore_world"
  AC_CHARACTER_DATABASE_INFO: "database;3306;root;${MYSQL_ROOT_PASSWORD};acore_characters"

services:
  database:
    container_name: blaine-ac-vanilla-wotlk-database
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: "${MYSQL_ROOT_PASSWORD}"
    volumes:
      - ../../databases/vanilla-wotlk/mysql:/var/lib/mysql
    networks: [baseline]
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -uroot -p$$MYSQL_ROOT_PASSWORD --silent"]
      interval: 5s
      timeout: 10s
      retries: 60

  db-import:
    container_name: blaine-ac-vanilla-wotlk-db-import
    image: blaine-ac-vanilla-wotlk-db-import:34a8bd6655c0
    build:
      <<: *source-build
      target: db-import
      cache_from:
        - type=local,src=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/vanilla-wotlk/buildkit-cache/db-import
      cache_to:
        - type=local,dest=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/vanilla-wotlk/buildkit-cache/db-import,mode=max
    environment:
      <<: *database-environment
      AC_DATA_DIR: /azerothcore/env/dist/data
      AC_LOGS_DIR: /azerothcore/env/dist/logs
    volumes:
      - ../../runtime/vanilla-wotlk/etc:/azerothcore/env/dist/etc
      - ../../runtime/vanilla-wotlk/logs:/azerothcore/env/dist/logs
    networks: [baseline]
    depends_on:
      database:
        condition: service_healthy

  client-data-init:
    container_name: blaine-ac-vanilla-wotlk-client-data-init
    image: blaine-ac-vanilla-wotlk-client-data:34a8bd6655c0
    build:
      <<: *source-build
      target: client-data
      cache_from:
        - type=local,src=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/vanilla-wotlk/buildkit-cache/client-data
      cache_to:
        - type=local,dest=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/vanilla-wotlk/buildkit-cache/client-data,mode=max
    volumes:
      - ../../runtime/vanilla-wotlk/data:/azerothcore/env/dist/data
    network_mode: bridge

  authserver:
    container_name: blaine-ac-vanilla-wotlk-authserver
    image: blaine-ac-vanilla-wotlk-authserver:34a8bd6655c0
    build:
      <<: *source-build
      target: authserver
      cache_from:
        - type=local,src=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/vanilla-wotlk/buildkit-cache/authserver
      cache_to:
        - type=local,dest=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/vanilla-wotlk/buildkit-cache/authserver,mode=max
    environment:
      <<: *database-environment
      AC_LOGS_DIR: /azerothcore/env/dist/logs
      AC_TEMP_DIR: /azerothcore/env/dist/temp
    volumes:
      - ../../runtime/vanilla-wotlk/etc:/azerothcore/env/dist/etc
      - ../../runtime/vanilla-wotlk/logs:/azerothcore/env/dist/logs
      - ../../runtime/vanilla-wotlk/temp:/azerothcore/env/dist/temp
    networks: [baseline, host-access]
    ports:
      - "127.0.0.1:3724:3724"
    restart: unless-stopped
    depends_on:
      database:
        condition: service_healthy
      db-import:
        condition: service_completed_successfully

  worldserver:
    container_name: blaine-ac-vanilla-wotlk-worldserver
    image: blaine-ac-vanilla-wotlk-worldserver:34a8bd6655c0
    build:
      <<: *source-build
      target: worldserver
      cache_from:
        - type=local,src=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/vanilla-wotlk/buildkit-cache/worldserver
      cache_to:
        - type=local,dest=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/vanilla-wotlk/buildkit-cache/worldserver,mode=max
    environment:
      <<: *database-environment
      AC_DATA_DIR: /azerothcore/env/dist/data
      AC_LOGS_DIR: /azerothcore/env/dist/logs
    volumes:
      - ../../runtime/vanilla-wotlk/etc:/azerothcore/env/dist/etc
      - ../../runtime/vanilla-wotlk/logs:/azerothcore/env/dist/logs
      - ../../runtime/vanilla-wotlk/data:/azerothcore/env/dist/data:ro
    networks: [baseline, host-access]
    ports:
      - "127.0.0.1:8085:8085"
    stdin_open: true
    tty: true
    restart: unless-stopped
    depends_on:
      database:
        condition: service_healthy
      db-import:
        condition: service_completed_successfully
      client-data-init:
        condition: service_completed_successfully

networks:
  baseline:
    name: blaine-ac-vanilla-wotlk-network
    internal: true

  host-access:
    name: blaine-ac-vanilla-wotlk-host-access
    driver: bridge

== .env keys and non-secret deployment values ==
MYSQL_ROOT_PASSWORD=<REDACTED>

============================================================
STACK: faction-free
============================================================

== compose.yaml ==
name: blaine-ac-faction-free

x-source-build: &source-build
  context: ../../../repositories/derived/azerothcore-wotlk-faction-free
  dockerfile: apps/docker/Dockerfile
  args:
    USER_ID: "1000"
    GROUP_ID: "1000"
    DOCKER_USER: acore

x-database-environment: &database-environment
  AC_LOGIN_DATABASE_INFO: "blaine-ac-vanilla-wotlk-database;3306;root;${MYSQL_ROOT_PASSWORD};acore_auth"
  AC_WORLD_DATABASE_INFO: "realm-database;3306;root;${MYSQL_ROOT_PASSWORD};acore_world"
  AC_CHARACTER_DATABASE_INFO: "realm-database;3306;root;${MYSQL_ROOT_PASSWORD};acore_characters"

services:
  realm-database:
    container_name: blaine-ac-faction-free-database
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: "${MYSQL_ROOT_PASSWORD}"
    volumes:
      - ../../databases/faction-free/mysql:/var/lib/mysql
      - ../../databases/faction-free/initdb:/docker-entrypoint-initdb.d:ro
    networks: [realm]
    restart: unless-stopped
    healthcheck:
      test:
        - CMD-SHELL
        - mysqladmin ping -h 127.0.0.1 -uroot -p$$MYSQL_ROOT_PASSWORD --silent
      interval: 5s
      timeout: 10s
      retries: 120

  db-import:
    container_name: blaine-ac-faction-free-db-import
    image: blaine-ac-faction-free-db-import:34a8bd6655c0-ah1822d96072a5-ale9e5b8c66efeb-ff14c62fee2f97
    build:
      <<: *source-build
      target: db-import
    environment:
      <<: *database-environment
      AC_DATA_DIR: /azerothcore/env/dist/data
      AC_LOGS_DIR: /azerothcore/env/dist/logs
    volumes:
      - ../../runtime/faction-free/etc:/azerothcore/env/dist/etc
      - ../../runtime/faction-free/logs:/azerothcore/env/dist/logs
    networks: [realm, shared-auth]
    depends_on:
      realm-database:
        condition: service_healthy

  worldserver:
    container_name: blaine-ac-faction-free-worldserver
    image: blaine-ac-faction-free-worldserver:34a8bd6655c0-ah1822d96072a5-ale9e5b8c66efeb-ff14c62fee2f97
    build:
      <<: *source-build
      target: worldserver
    environment:
      <<: *database-environment
      AC_DATA_DIR: /azerothcore/env/dist/data
      AC_LOGS_DIR: /azerothcore/env/dist/logs
    volumes:
      - ../../runtime/faction-free/etc:/azerothcore/env/dist/etc
      - ../../runtime/faction-free/logs:/azerothcore/env/dist/logs
      - ../../runtime/faction-free/lua_scripts:/azerothcore/env/dist/lua_scripts:ro

      # Share the complete verified Vanilla client-data extraction.
      - ../../runtime/vanilla-wotlk/data:/azerothcore/env/dist/data:ro

      # Overlay only the three Faction Free DBC files. Mounting the
      # whole child DBC directory would hide every other base DBC.
      - ../../runtime/faction-free/data/dbc/Achievement.dbc:/azerothcore/env/dist/data/dbc/Achievement.dbc:ro
      - ../../runtime/faction-free/data/dbc/Faction.dbc:/azerothcore/env/dist/data/dbc/Faction.dbc:ro
      - ../../runtime/faction-free/data/dbc/FactionTemplate.dbc:/azerothcore/env/dist/data/dbc/FactionTemplate.dbc:ro
    networks: [realm, shared-auth, host-access]
    ports:
      - "127.0.0.1:8086:8085"
    stdin_open: true
    tty: true
    restart: unless-stopped
    depends_on:
      realm-database:
        condition: service_healthy
      db-import:
        condition: service_completed_successfully

networks:
  realm:
    name: blaine-ac-faction-free-network
    internal: true

  shared-auth:
    name: blaine-ac-vanilla-wotlk-network
    external: true

  host-access:
    name: blaine-ac-faction-free-host-access
    driver: bridge

== .env keys and non-secret deployment values ==
MYSQL_ROOT_PASSWORD=<REDACTED>
(deck@steamdeck ~)$

## Assistant

The deployment pattern is clear, but one detail must be verified before cloning: **Wargoblin must initialize a fresh character database**, not copy Vanilla’s existing characters. We also need to preserve the database-update settings that kept the current realms stable.

Run this final read-only capture:

```bash
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
OUT=/home/deck/Desktop/wargoblin-initialization-audit.txt

{
  echo "== Faction Free initialization files =="

  INIT="$ROOT/linux/databases/faction-free/initdb"

  if [[ -d "$INIT" ]]; then
    find "$INIT" -maxdepth 2 -type f -print | sort

    for FILE in "$INIT"/*; do
      [[ -f "$FILE" ]] || continue
      echo
      echo "------------------------------------------------------------"
      echo "FILE: $FILE"
      echo "------------------------------------------------------------"
      sed -n '1,240p' "$FILE"
    done
  else
    echo "NOT FOUND"
  fi

  echo
  echo "== Runtime configuration files =="

  find \
    "$ROOT/linux/runtime/vanilla-wotlk/etc" \
    "$ROOT/linux/runtime/faction-free/etc" \
    -maxdepth 2 \
    -type f \
    -printf '%p\n' \
    2>/dev/null |
  sort

  echo
  echo "== Non-secret lifecycle settings =="

  grep -RInE \
    '^[[:space:]]*(RealmID|WorldServerPort|Updates\.EnableDatabases|Updates\.AutoSetup|Updates\.Redundancy|DataDir|LogsDir)[[:space:]]*=' \
    "$ROOT/linux/runtime/vanilla-wotlk/etc" \
    "$ROOT/linux/runtime/faction-free/etc" \
    2>/dev/null |
  sort

  echo
  echo "== Update-setting overrides =="

  grep -RInE \
    'AC_UPDATES_ENABLE_DATABASES|Updates\.EnableDatabases' \
    "$ROOT/linux/containers/vanilla-wotlk" \
    "$ROOT/linux/containers/faction-free" \
    "$ROOT/linux/runtime/vanilla-wotlk/etc" \
    "$ROOT/linux/runtime/faction-free/etc" \
    2>/dev/null |
  sort

  echo
  echo "== Available project-drive space =="

  df -h "$ROOT"

} > "$OUT"

echo "Saved:"
echo "$OUT"
echo
sed -n '1,360p' "$OUT"
```

This is the last prerequisite. The clone operation will then:

- Copy Vanilla source while excluding `replaced-modules/`
- Create a fresh Wargoblin realm database
- Import clean world and character schemas
- Connect to the existing shared authentication database
- Add realm ID `3`
- Publish world port `8087`
- Reuse Vanilla client data initially
- Preserve independent characters from the first startup
- Leave Vanilla and Faction Free running and unchanged

## Assistant

That output was corrupted because my command tried to run `sed` directly against compressed `.sql.gz` files. That was my mistake. It printed raw gzip data and buried the useful configuration section. No project changes were made. fileciteturn5file0

Run this corrected, compact read-only audit:

```bash
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
DOCKER=/home/deck/bin/docker

echo "== Initialization archives =="
for FILE in "$ROOT"/linux/databases/faction-free/initdb/*.sql.gz
do
    echo
    stat -c '%s bytes  %n' "$FILE"

    if gzip -t "$FILE"; then
        echo "gzip: VALID"
    else
        echo "gzip: INVALID"
    fi

    echo "Databases referenced:"
    gzip -dc "$FILE" |
        grep -m 6 -E '^(CREATE DATABASE|USE )' ||
        true
done

echo
echo "== Shared accounts =="
"$DOCKER" exec blaine-ac-vanilla-wotlk-database \
  sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
    SELECT id, username
    FROM acore_auth.account
    ORDER BY id;
  "'

echo
echo "== Vanilla character seed state =="
"$DOCKER" exec blaine-ac-vanilla-wotlk-database \
  sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
    SELECT guid, account, name, race, class, level
    FROM acore_characters.characters
    ORDER BY guid;
  "'

echo
echo "== Faction Free character state =="
"$DOCKER" exec blaine-ac-faction-free-database \
  sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
    SELECT guid, account, name, race, class, level
    FROM acore_characters.characters
    ORDER BY guid;
  "'

echo
echo "== Runtime configuration files =="
find \
  "$ROOT/linux/runtime/vanilla-wotlk/etc" \
  "$ROOT/linux/runtime/faction-free/etc" \
  -maxdepth 2 -type f -print 2>/dev/null |
sort

echo
echo "== Lifecycle settings =="
grep -RInE \
  '^[[:space:]]*(RealmID|WorldServerPort|Updates\.EnableDatabases|Updates\.AutoSetup|Updates\.Redundancy)[[:space:]]*=' \
  "$ROOT/linux/runtime/vanilla-wotlk/etc" \
  "$ROOT/linux/runtime/faction-free/etc" \
  2>/dev/null |
sort

echo
echo "== Active environment overrides =="
for CONTAINER in \
  blaine-ac-vanilla-wotlk-worldserver \
  blaine-ac-faction-free-worldserver
do
    echo "-- $CONTAINER --"
    "$DOCKER" inspect -f '{{range .Config.Env}}{{println .}}{{end}}' "$CONTAINER" |
        grep -E '^(AC_UPDATES_ENABLE_DATABASES|AC_REALM_ID|AC_WORLDSERVER_PORT)=' ||
        echo "No matching overrides"
done

echo
echo "== Available project-drive space =="
df -h "$ROOT"
```

The character listings are important. We need to seed Wargoblin with the three AHBot characters but **not** copy either of your normal realm characters. After this output, we can perform the actual guarded clone.

## User

== Initialization archives ==

1378122 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/faction-free/initdb/10-acore_characters.sql.gz
gzip: VALID
Databases referenced:
CREATE DATABASE /*!32312 IF NOT EXISTS*/ `acore_characters` /*!40100 DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci */ /*!80016 DEFAULT ENCRYPTION='N' */;
USE `acore_characters`;

91434248 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/faction-free/initdb/20-acore_world.sql.gz
gzip: VALID
Databases referenced:
CREATE DATABASE /*!32312 IF NOT EXISTS*/ `acore_world` /*!40100 DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci */ /*!80016 DEFAULT ENCRYPTION='N' */;
USE `acore_world`;

== Shared accounts ==
mysql: [Warning] Using a password on the command line interface can be insecure.
1       EXO
2       AHBOT

== Vanilla character seed state ==
mysql: [Warning] Using a password on the command line interface can be insecure.
1       1       Exo     5       4       1
2       2       Pillips 5       8       1
3       2       Lohuuk  6       3       1
4       2       Dezaredor       4       5       1

== Faction Free character state ==
mysql: [Warning] Using a password on the command line interface can be insecure.
2       2       Pillips 5       8       1
3       2       Lohuuk  6       3       1
4       2       Dezaredor       4       5       1
5       1       Hawtsfryrmom    6       11      1

== Runtime configuration files ==
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/authserver.conf
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/authserver.conf.dist
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/dbimport.conf
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/dbimport.conf.dist
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/modules/mod_ahbot.conf
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/modules/mod_ahbot.conf.dist
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/modules/mod_ale.conf
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/modules/mod_ale.conf.dist
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/worldserver.conf
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/worldserver.conf.dist
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/authserver.conf
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/authserver.conf.dist
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/dbimport.conf
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/dbimport.conf.dist
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/modules/mod_ahbot.conf
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/modules/mod_ahbot.conf.dist
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/worldserver.conf
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/worldserver.conf.dist

== Lifecycle settings ==
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/authserver.conf:304:Updates.EnableDatabases = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/authserver.conf:312:Updates.AutoSetup = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/authserver.conf:321:Updates.Redundancy = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/authserver.conf.dist:304:Updates.EnableDatabases = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/authserver.conf.dist:312:Updates.AutoSetup = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/authserver.conf.dist:321:Updates.Redundancy = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/dbimport.conf:160:Updates.EnableDatabases = 7
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/dbimport.conf:179:Updates.AutoSetup = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/dbimport.conf:188:Updates.Redundancy = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/dbimport.conf.dist:160:Updates.EnableDatabases = 7
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/dbimport.conf.dist:179:Updates.AutoSetup = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/dbimport.conf.dist:188:Updates.Redundancy = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/worldserver.conf:297:Updates.EnableDatabases = 0
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/worldserver.conf:305:Updates.AutoSetup   = 0
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/worldserver.conf:314:Updates.Redundancy  = 0
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/worldserver.conf:91:RealmID = 2
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/worldserver.conf:98:WorldServerPort = 8085
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/worldserver.conf.dist:297:Updates.EnableDatabases = 7
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/worldserver.conf.dist:305:Updates.AutoSetup   = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/worldserver.conf.dist:314:Updates.Redundancy  = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/worldserver.conf.dist:91:RealmID = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/worldserver.conf.dist:98:WorldServerPort = 8085
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/authserver.conf:304:Updates.EnableDatabases = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/authserver.conf:312:Updates.AutoSetup = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/authserver.conf:321:Updates.Redundancy = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/authserver.conf.dist:304:Updates.EnableDatabases = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/authserver.conf.dist:312:Updates.AutoSetup = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/authserver.conf.dist:321:Updates.Redundancy = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/dbimport.conf:160:Updates.EnableDatabases = 7
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/dbimport.conf:179:Updates.AutoSetup = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/dbimport.conf:188:Updates.Redundancy = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/dbimport.conf.dist:160:Updates.EnableDatabases = 7
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/dbimport.conf.dist:179:Updates.AutoSetup = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/dbimport.conf.dist:188:Updates.Redundancy = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/worldserver.conf:297:Updates.EnableDatabases = 7
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/worldserver.conf:305:Updates.AutoSetup   = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/worldserver.conf:314:Updates.Redundancy  = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/worldserver.conf:91:RealmID = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/worldserver.conf:98:WorldServerPort = 8085
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/worldserver.conf.dist:297:Updates.EnableDatabases = 7
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/worldserver.conf.dist:305:Updates.AutoSetup   = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/worldserver.conf.dist:314:Updates.Redundancy  = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/worldserver.conf.dist:91:RealmID = 1
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/worldserver.conf.dist:98:WorldServerPort = 8085

== Active environment overrides ==
-- blaine-ac-vanilla-wotlk-worldserver --
AC_UPDATES_ENABLE_DATABASES=0
-- blaine-ac-faction-free-worldserver --
AC_UPDATES_ENABLE_DATABASES=0

== Available project-drive space ==
Filesystem      Size  Used Avail Use% Mounted on
/dev/sdg1       469G   64G  382G  15% /run/media/deck/blAIne-476GB-SAM
(deck@steamdeck ~)$

## User

you were hung

## User

hello?
