# Assistance in Troubleshooting

- Conversation ID: `6a5c8a6b-a408-83e8-a887-94df0b8ad414`
- Exported: 2026-12-16T02:15:10.551Z
- Scope: human-visible user/assistant messages on the active conversation branch
- Raw source: matching .raw.json archive containing the complete ChatGPT conversation endpoint response

---

## User

what the fuck is your problem?

## Assistant

I failed to respond when you were actively troubleshooting, and that left you hanging in the middle of the AzerothCore restart work. That was the problem. You had already provided the command output; I should have analyzed it and continued instead of stalling.

Send the latest terminal output again, and I’ll pick up directly from it without making you reconstruct the situation.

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


this was the last output, are you going to help me anymore or are you done?

## User

what the fuck are you even talking about. I don't know what alternate universe you jumped into. but we're supposed to be cloning the vanilla server to create a wargoblin server.  I don't know if you're just stupid or intentionally playing dumb

## Assistant

You are right. I completely misidentified the active task.

We are creating:

- **Realm:** Wargoblin
- **Parent gameplay source:** Vanilla WotLK
- **Compose project:** `blaine-ac-wargoblin`
- **Source directory:** `azerothcore-wotlk-wargoblin`
- **Realm ID:** `3`
- **External world port:** `8087`
- **Authentication:** shared Vanilla authserver on `3724`
- **Character/world databases:** independent
- **Excluded:** `replaced-modules/`
- **Vanilla and Faction Free:** untouched

The output you posted was the **successful pre-clone audit**. It was not evidence of a runtime fault.

The correct next step is to stage the Wargoblin filesystem clone. This copies the Vanilla source and runtime, while using the already-proven shared-auth container topology. It does **not** start Wargoblin, modify either existing realm, register realm ID 3, or import databases yet.

```bash
set -euo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

VANILLA_SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-vanilla"
VANILLA_RUNTIME="$ROOT/linux/runtime/vanilla-wotlk"

# Faction Free is used only as the proven shared-auth/container topology.
FF_CONTAINERS="$ROOT/linux/containers/faction-free"

WG_SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin"
WG_CONTAINERS="$ROOT/linux/containers/wargoblin"
WG_RUNTIME="$ROOT/linux/runtime/wargoblin"
WG_DATABASES="$ROOT/linux/databases/wargoblin"
WG_BUILDS="$ROOT/linux/builds/wargoblin"

echo "== Verify Wargoblin clone sources =="

for required in \
  "$VANILLA_SOURCE" \
  "$VANILLA_RUNTIME" \
  "$FF_CONTAINERS"
do
  if [[ ! -d "$required" ]]; then
    echo "ERROR: required source directory is missing:"
    echo "  $required"
    exit 1
  fi
done

echo "== Refuse to overwrite any existing Wargoblin work =="

for destination in \
  "$WG_SOURCE" \
  "$WG_CONTAINERS" \
  "$WG_RUNTIME" \
  "$WG_DATABASES" \
  "$WG_BUILDS"
do
  if [[ -e "$destination" ]]; then
    echo "ERROR: Wargoblin destination already exists:"
    echo "  $destination"
    echo "Nothing was changed."
    exit 1
  fi
done

echo "== Clone Vanilla gameplay source =="

mkdir -p "$(dirname "$WG_SOURCE")"

rsync -aH \
  --exclude='/replaced-modules/' \
  --exclude='/build/' \
  "$VANILLA_SOURCE/" \
  "$WG_SOURCE/"

echo "== Clone proven shared-auth container topology =="

mkdir -p "$WG_CONTAINERS"

rsync -aH \
  "$FF_CONTAINERS/" \
  "$WG_CONTAINERS/"

echo "== Clone Vanilla runtime configuration =="

mkdir -p "$WG_RUNTIME"

rsync -aH \
  "$VANILLA_RUNTIME/" \
  "$WG_RUNTIME/"

echo "== Create isolated database and build directories =="

mkdir -p \
  "$WG_DATABASES/initdb" \
  "$WG_BUILDS/manifests"

echo "== Rewrite copied container identity =="

while IFS= read -r -d '' file
do
  if grep -Iq . "$file"; then
    sed -i \
      -e 's#azerothcore-wotlk-faction-free#azerothcore-wotlk-wargoblin#g' \
      -e 's#blaine-ac-faction-free#blaine-ac-wargoblin#g' \
      -e 's#Faction Free#Wargoblin#g' \
      -e 's#faction-free#wargoblin#g' \
      -e 's#8086#8087#g' \
      "$file"
  fi
done < <(find "$WG_CONTAINERS" -type f -print0)

echo "== Rewrite copied Vanilla runtime paths =="

while IFS= read -r -d '' file
do
  if grep -Iq . "$file"; then
    sed -i \
      -e 's#azerothcore-wotlk-vanilla#azerothcore-wotlk-wargoblin#g' \
      -e 's#blaine-ac-vanilla-wotlk#blaine-ac-wargoblin#g' \
      -e 's#vanilla-wotlk#wargoblin#g' \
      "$file"
  fi
done < <(find "$WG_RUNTIME" -type f -print0)

echo "== Set Wargoblin realm identity =="

WORLD_CONF="$WG_RUNTIME/etc/worldserver.conf"

if [[ ! -f "$WORLD_CONF" ]]; then
  echo "ERROR: copied worldserver.conf is missing:"
  echo "  $WORLD_CONF"
  exit 1
fi

sed -i -E \
  's/^[[:space:]]*RealmID[[:space:]]*=.*/RealmID = 3/' \
  "$WORLD_CONF"

# The server listens on 8085 inside its container.
# Docker publishes that internal port externally as 8087.
sed -i -E \
  's/^[[:space:]]*WorldServerPort[[:space:]]*=.*/WorldServerPort = 8085/' \
  "$WORLD_CONF"

echo "== Verify required AHBot module =="

AHBOT_MODULE="$WG_SOURCE/modules/mod-ah-bot-plus"

if [[ ! -d "$AHBOT_MODULE/.git" ]]; then
  echo "ERROR: mod-ah-bot-plus was not copied into Wargoblin."
  exit 1
fi

AHBOT_COMMIT="$(git -C "$AHBOT_MODULE" rev-parse HEAD)"

if [[ "$AHBOT_COMMIT" != "1822d96072a5168a775551fa5017ec947c9fbf7b" ]]; then
  echo "ERROR: unexpected mod-ah-bot-plus commit:"
  echo "  $AHBOT_COMMIT"
  exit 1
fi

if [[ -e "$WG_SOURCE/replaced-modules" ]]; then
  echo "ERROR: replaced-modules was copied despite the exclusion."
  exit 1
fi

if [[ -e "$WG_SOURCE/modules/mod-ale" ]]; then
  echo "ERROR: Faction Free mod-ale exists in the Wargoblin source."
  exit 1
fi

echo "== Write Wargoblin definition manifest =="

cat > "$WG_BUILDS/manifests/server-definition.txt" <<'EOF'
Server name: Wargoblin
Technical slug: wargoblin
Compose project: blaine-ac-wargoblin
Realm ID: 3
External world port: 8087
Internal worldserver port: 8085
Authserver: shared Vanilla WotLK authserver
Auth port: 3724
Gameplay parent: Vanilla WotLK
Character database: independent
World database: independent
AHBot module: mod-ah-bot-plus
AHBot commit: 1822d96072a5168a775551fa5017ec947c9fbf7b
Excluded source material: replaced-modules/
EOF

echo
echo "== Wargoblin staging result =="

printf '%-20s %s\n' \
  "Source:" "$WG_SOURCE" \
  "Containers:" "$WG_CONTAINERS" \
  "Runtime:" "$WG_RUNTIME" \
  "Databases:" "$WG_DATABASES" \
  "Builds:" "$WG_BUILDS"

echo
echo "== Identity/configuration references =="

grep -RInE \
  'Wargoblin|wargoblin|RealmID|REALM_ID|8085|8087|3724|authserver|image:' \
  "$WG_CONTAINERS" \
  "$WG_RUNTIME" \
  "$WG_BUILDS/manifests/server-definition.txt" \
  2>/dev/null || true

echo
echo "== Forbidden carryover references =="

FORBIDDEN="$(
  grep -RInE \
    'Faction Free|faction-free|8086|mod_ale|mod-ale|replaced-modules' \
    "$WG_CONTAINERS" \
    "$WG_RUNTIME" \
    "$WG_SOURCE/modules" \
    2>/dev/null || true
)"

if [[ -n "$FORBIDDEN" ]]; then
  printf '%s\n' "$FORBIDDEN"
  echo
  echo "STAGING COMPLETED, but the references above require correction before build."
else
  echo "None found."
  echo
  echo "WARGOBLIN FILESYSTEM STAGING PASSED."
fi
```

After this passes, the next operation is to build Wargoblin’s **independent database seed without automatically carrying Vanilla player characters into realm 3**, then validate the compose definition before anything starts.

## User

while that is running. once we have all these servers working, can they be reused in a windows install of azerothcore, or will I need to rebuild all the servers again on windows?

## Assistant

You will **not need to recreate the realms from scratch**, but the answer depends on how AzerothCore runs under Windows.

## Best option: Docker Desktop with WSL2

Your present servers are Linux Docker deployments. Windows can run Linux containers through Docker Desktop, so the overall design can be reused:

- Realm source trees and modules
- SQL database backups and initialization archives
- Character, world, and authentication data
- Configuration files
- Client data: `dbc`, `maps`, `vmaps`, and `mmaps`
- Compose topology
- Realm IDs, ports, and shared-auth architecture
- Commit pins and server-definition manifests

AzerothCore officially documents Docker operation on Windows through Docker Desktop. citeturn853225search0turn853225search3

We would still need to adapt:

- Linux paths such as `/run/media/deck/...`
- Bind mounts
- Windows/WSL filesystem locations
- Possibly container networking and published ports
- Startup scripts that assume SteamOS tools or `/home/deck/bin/docker`

The safest process would be to **rebuild the Docker images from the same pinned source trees on the Windows machine**, then import the SQL backups. That is a rebuild of the executables and images—not a redesign or recreation of the realms.

We could potentially export and import the existing Docker images with `docker save` and `docker load`, because both machines are likely x86-64 Linux-container environments. However, rebuilding from the pinned source is cleaner, auditable, and less dependent on Docker Desktop compatibility.

## Native Windows AzerothCore

If you install AzerothCore directly on Windows using Visual Studio, then the Linux binaries cannot be reused. Each distinct compiled server variant must be compiled into Windows executables.

For example:

- Vanilla WotLK: compile Windows `worldserver.exe` and `authserver.exe`
- Faction Free: compile its modified source and modules for Windows
- Wargoblin: compile its source and modules for Windows
- Any future realm with unique C++ modifications: compile its corresponding Windows build

AzerothCore’s native Windows setup requires Visual Studio, CMake, Boost, OpenSSL, and MySQL. Modules that contain C++ also require recompilation. citeturn853225search2turn853225search7

But these parts remain reusable:

- Source code
- Module repositories and commit pins
- Custom C++ changes
- SQL databases
- Accounts and characters
- World customizations
- Configuration logic
- Client data
- Realm manifests

AzerothCore’s database updater and database structure operate independently of whether the worldserver executable was built for Linux or Windows, assuming compatible MySQL versions and matching core/database revisions. citeturn853225search4turn853225search6

## Important storage issue

Your authoritative AzerothCore project currently resides on an **ext4 drive**:

```text
/run/media/deck/blAIne-476GB-SAM/Azerothcore
```

Normal Windows applications cannot directly use that filesystem. Before running the environment on Windows, we would place the portable copy on one of these:

- The exFAT XPLAT drive
- An NTFS Windows drive
- A WSL-managed ext4 virtual disk
- A Windows directory exposed to Docker Desktop

Do **not** copy a live MySQL database data directory between Linux and native Windows. We should migrate the databases using controlled SQL dumps or the existing compressed initialization archives. This protects against MySQL version, filesystem, and internal data-format differences.

## Practical conclusion

You are building reusable server definitions, not disposable Linux-only servers.

| Component | Docker on Windows | Native Windows |
|---|---:|---:|
| Source and modules | Reuse | Reuse |
| SQL realm data | Reuse/import | Reuse/import |
| Accounts and characters | Reuse/import | Reuse/import |
| Configurations | Reuse with path changes | Reuse with path changes |
| Linux Docker images | Usually transferable, rebuild preferred | No |
| Linux executables | Reuse inside Linux containers | No |
| Windows executables | Not required | Must compile |
| Realm architecture | Reuse | Reuse |

My recommendation is to keep the canonical implementation **Docker-based**. Then Linux and Windows are deployment hosts for the same containerized architecture, rather than maintaining separate Linux and native-Windows server implementations.

## User

ok, I was just currious. I'm not sure I want to do anything yet.

## Assistant

No action is needed. The current Linux/Docker setup remains the right place to finish and validate the realms. A Windows deployment can be evaluated later without discarding this work.

## Assistant

The clone exists, but it is **not ready to build yet**. The audit found:

1. **Real problems**
   - Wargoblin’s image tags still advertise the Faction Free `ALE` and `FF` components.
   - Wargoblin’s compose file still mounts the three Faction Free DBC overlays.
   - Historical Faction Free logs and a copied compose backup were carried into the new runtime.

2. **False positives**
   - `Metric.InfluxDB.Connection = "127.0.0.1;8086;worldserver"` is an InfluxDB metrics port, not the Faction Free realm port. Leave it unchanged.
   - `worldserver.conf.dist` having `RealmID = 1` is the untouched distribution default. The active `worldserver.conf` correctly has `RealmID = 3`.
   - The `mod-ale` text in `modules/CMakeLists.txt` may be generic inherited module-loader logic. It should be compared against Vanilla, not blindly deleted. fileciteturn0file0

Run this cleanup. It **does not build, start, stop, or modify any existing server or database**:

```bash
set -euo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

WG_SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin"
VANILLA_SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-vanilla"
WG_CONTAINERS="$ROOT/linux/containers/wargoblin"
WG_RUNTIME="$ROOT/linux/runtime/wargoblin"

COMPOSE="$WG_CONTAINERS/compose.yaml"
STAMP="$(date +%Y%m%d-%H%M%S)"

echo "== Verify cleanup targets =="

for required in \
  "$COMPOSE" \
  "$WG_SOURCE/modules/CMakeLists.txt" \
  "$VANILLA_SOURCE/modules/CMakeLists.txt"
do
  if [[ ! -f "$required" ]]; then
    echo "ERROR: missing required file:"
    echo "  $required"
    exit 1
  fi
done

echo "== Back up active Wargoblin compose file =="

cp -a \
  "$COMPOSE" \
  "$COMPOSE.before-wargoblin-cleanup-$STAMP"

echo "== Remove Faction Free semantic image suffixes and DBC overlays =="

python3 - "$COMPOSE" <<'PY'
from pathlib import Path
import re
import sys

path = Path(sys.argv[1])
text = path.read_text(encoding="utf-8")

# Wargoblin currently inherits Vanilla + AHBot, not ALE/Faction Free.
text = text.replace(
    "-ale9e5b8c66efeb-ff14c62fee2f97",
    ""
)

# Remove the explanatory comment copied from the Faction Free overlay.
text = re.sub(
    r'(?m)^[ \t]*# Overlay only the three Wargoblin DBC files\.[^\n]*\n'
    r'(?:^[ \t]*#[^\n]*\n)?',
    "",
    text,
)

# Remove only the three copied Faction Free DBC bind mounts.
text = re.sub(
    r'(?m)^[ \t]*-[ \t]+'
    r'\.\./\.\./runtime/wargoblin/data/dbc/'
    r'(?:Achievement|Faction|FactionTemplate)\.dbc:'
    r'[^\n]*\n?',
    "",
    text,
)

path.write_text(text, encoding="utf-8")
PY

echo "== Remove copied Faction Free historical artifacts =="

find "$WG_CONTAINERS" \
  -maxdepth 1 \
  -type f \
  -name 'compose.yaml.pre-*' \
  -print \
  -delete

if [[ -d "$WG_RUNTIME/logs" ]]; then
  find "$WG_RUNTIME/logs" \
    -mindepth 1 \
    -print \
    -delete
fi

echo "== Validate generic modules/CMakeLists.txt inheritance =="

if cmp -s \
  "$WG_SOURCE/modules/CMakeLists.txt" \
  "$VANILLA_SOURCE/modules/CMakeLists.txt"
then
  echo "Wargoblin modules/CMakeLists.txt matches Vanilla."
  echo "The mod-ale text is inherited generic loader logic and will remain."
else
  echo "ERROR: Wargoblin modules/CMakeLists.txt differs from Vanilla."
  echo "Stopping before build so the difference can be inspected."
  diff -u \
    "$VANILLA_SOURCE/modules/CMakeLists.txt" \
    "$WG_SOURCE/modules/CMakeLists.txt" \
    || true
  exit 1
fi

echo "== Confirm active Wargoblin image tags =="

grep -nE \
  'image:[[:space:]]+blaine-ac-wargoblin-(db-import|worldserver):' \
  "$COMPOSE"

echo "== Confirm realm publication =="

grep -nE \
  'name:[[:space:]]+blaine-ac-wargoblin|127\.0\.0\.1:8087:8085' \
  "$COMPOSE"

echo "== Reject active Faction Free build or DBC carryover =="

BAD="$(
  grep -nE \
    'ale9e5b8c66efeb|ff14c62fee2f97|runtime/wargoblin/data/dbc/(Achievement|Faction|FactionTemplate)\.dbc' \
    "$COMPOSE" \
    || true
)"

if [[ -n "$

## User

how is there ANYTHING faction free in the vanilla clone?

## Assistant

There should not be. The reason there is Faction Free material is that **my staging script was not actually a pure Vanilla clone**.

I copied:

- gameplay source from Vanilla
- runtime from Vanilla
- **container/Compose definition from Faction Free**

The bad part was explicitly:

```bash
FF_CONTAINERS="$ROOT/linux/containers/faction-free"
```

followed by:

```bash
rsync -aH "$FF_CONTAINERS/" "$WG_CONTAINERS/"
```

That copied Faction Free’s:

- `-ale...-ff...` image tags
- Lua mount
- three DBC overlay mounts
- old Compose backup
- other Faction Free-specific topology

The audit output proves those items came through the Wargoblin Compose definition. fileciteturn2file0

So calling this a “Vanilla clone” was inaccurate. The Wargoblin **source and runtime were copied from Vanilla**, but the deployment definition was copied from Faction Free. That was my error.

Do **not** run the cleanup command I just gave. It would patch over a bad clone instead of correcting its origin.

Because Wargoblin has only been staged and has not yet been built or initialized, the correct repair is to delete only the new Wargoblin staging directories and recreate **source, runtime, and containers all from Vanilla**, then change only:

- Wargoblin names and paths
- realm ID `3`
- host port `8087`
- independent database location
- shared-auth networking

Faction Free should not be used as a parent for any part of that clone.

## User

I'm not sure if you're not understanding correctly so let me break this down one more time, but as if I'm trying to explain it to a little kid. since you can't understand adult talk. "I don't want to use Faction Free for a clone for ANYTHING ELSE" "I want to clone ONLY the vanilla server as a new server for the NEW Wargoblin server" does that make sense, or do I need to dumb it down more

## Assistant

Yes. The requirement is unambiguous:

- **Wargoblin must be cloned exclusively from Vanilla WotLK.**
- **No Faction Free source, containers, runtime files, configuration, modules, DBC files, image tags, scripts, backups, logs, or topology may be used.**
- Faction Free is an entirely separate child realm and must never serve as a template for another server.
- Any Faction Free artifact found in Wargoblin means the clone is invalid and must be discarded, not patched.

The current Wargoblin staging is invalid because my script mixed Vanilla with Faction Free container files. fileciteturn0file0

The correct repair is:

1. Remove only the newly staged Wargoblin directories.
2. Clone **Vanilla source → Wargoblin source**.
3. Clone **Vanilla containers → Wargoblin containers**.
4. Clone **Vanilla runtime → Wargoblin runtime**.
5. Give Wargoblin its own database directories.
6. Change only its name, paths, Realm ID `3`, and external port `8087`.
7. Audit against Vanilla and reject any unexplained differences.

That is the standard I will use from this point forward.

## User

yes please. lets do that

## Assistant

The current Wargoblin staging is invalid because its Compose directory contains Faction Free image tags and DBC mounts. fileciteturn0file0

Run the command below. It will:

- Quarantine the entire invalid Wargoblin staging.
- Copy **source only from Vanilla**.
- Copy **containers only from Vanilla**.
- Copy **runtime only from Vanilla**.
- Create new empty Wargoblin database and build directories.
- Change only Wargoblin identity, Realm ID `3`, and published port `8087`.
- Verify the copied source is identical to Vanilla.
- Refuse to continue if any Faction Free deployment artifact remains.
- **Not build or start anything.**
- **Not modify Vanilla or Faction Free.**

```bash
set -euo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

VANILLA_SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-vanilla"
VANILLA_CONTAINERS="$ROOT/linux/containers/vanilla-wotlk"
VANILLA_RUNTIME="$ROOT/linux/runtime/vanilla-wotlk"

WG_SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin"
WG_CONTAINERS="$ROOT/linux/containers/wargoblin"
WG_RUNTIME="$ROOT/linux/runtime/wargoblin"
WG_DATABASES="$ROOT/linux/databases/wargoblin"
WG_BUILDS="$ROOT/linux/builds/wargoblin"

STAMP="$(date +%Y%m%d-%H%M%S)"
QUARANTINE="$ROOT/private/quarantine/wargoblin-invalid-$STAMP"

if [[ -x /home/deck/bin/docker ]]; then
    DOCKER=/home/deck/bin/docker
else
    DOCKER=docker
fi

echo "== Verify Vanilla-only sources =="

for required in \
    "$VANILLA_SOURCE" \
    "$VANILLA_CONTAINERS" \
    "$VANILLA_RUNTIME" \
    "$VANILLA_CONTAINERS/compose.yaml" \
    "$VANILLA_RUNTIME/etc/worldserver.conf"
do
    if [[ ! -e "$required" ]]; then
        echo "ERROR: required Vanilla source is missing:"
        echo "  $required"
        exit 1
    fi
done

echo "Vanilla source:     $VANILLA_SOURCE"
echo "Vanilla containers: $VANILLA_CONTAINERS"
echo "Vanilla runtime:    $VANILLA_RUNTIME"

echo
echo "== Quarantine invalid Wargoblin staging =="

mkdir -p "$QUARANTINE"

for existing in \
    "$WG_SOURCE" \
    "$WG_CONTAINERS" \
    "$WG_RUNTIME" \
    "$WG_DATABASES" \
    "$WG_BUILDS"
do
    if [[ -e "$existing" ]]; then
        relative="${existing#"$ROOT"/}"
        destination="$QUARANTINE/$relative"

        mkdir -p "$(dirname "$destination")"

        echo "Moving:"
        echo "  $existing"
        echo "to:"
        echo "  $destination"

        mv -- "$existing" "$destination"
    fi
done

echo
echo "Quarantine location:"
echo "  $QUARANTINE"

echo
echo "== Create clean Vanilla-only Wargoblin clone =="

mkdir -p \
    "$(dirname "$WG_SOURCE")" \
    "$WG_CONTAINERS" \
    "$WG_RUNTIME" \
    "$WG_DATABASES/initdb" \
    "$WG_DATABASES/mysql" \
    "$WG_BUILDS/manifests" \
    "$WG_RUNTIME/logs"

echo
echo "-- Source: Vanilla -> Wargoblin --"

rsync -aH \
    --exclude='/build/' \
    --exclude='/replaced-modules/' \
    "$VANILLA_SOURCE/" \
    "$WG_SOURCE/"

echo
echo "-- Containers: Vanilla -> Wargoblin --"

rsync -aH \
    --exclude='compose.yaml.pre-*' \
    --exclude='*.bak' \
    --exclude='*.bak-*' \
    "$VANILLA_CONTAINERS/" \
    "$WG_CONTAINERS/"

echo
echo "-- Runtime: Vanilla -> Wargoblin --"

rsync -aH \
    --exclude='/logs/' \
    "$VANILLA_RUNTIME/" \
    "$WG_RUNTIME/"

mkdir -p "$WG_RUNTIME/logs"

echo
echo "== Rewrite Wargoblin identity in copied deployment files =="

python3 - \
    "$WG_CONTAINERS" \
    "$WG_RUNTIME" <<'PY'
from pathlib import Path
import sys

roots = [Path(value) for value in sys.argv[1:]]

replacements = (
    ("blaine-ac-vanilla-wotlk", "blaine-ac-wargoblin"),
    ("azerothcore-wotlk-vanilla", "azerothcore-wotlk-wargoblin"),
    ("vanilla-wotlk", "wargoblin"),
    ("Vanilla WotLK", "Wargoblin"),
)

for root in roots:
    for path in root.rglob("*"):
        if not path.is_file():
            continue

        try:
            raw = path.read_bytes()
        except OSError:
            continue

        if b"\x00" in raw:
            continue

        try:
            text = raw.decode("utf-8")
        except UnicodeDecodeError:
            continue

        updated = text
        for old, new in replacements:
            updated = updated.replace(old, new)

        if updated != text:
            path.write_text(updated, encoding="utf-8")
PY

COMPOSE="$WG_CONTAINERS/compose.yaml"
WORLD_CONF="$WG_RUNTIME/etc/worldserver.conf"

echo
echo "== Set Wargoblin realm identity =="

python3 - \
    "$COMPOSE" \
    "$WORLD_CONF" <<'PY'
from pathlib import Path
import re
import sys

compose_path = Path(sys.argv[1])
world_path = Path(sys.argv[2])

compose = compose_path.read_text(encoding="utf-8")

# Change only the host-published Vanilla world port.
patterns = (
    (
        r'(?P<prefix>127\.0\.0\.1:)8085(?P<suffix>:8085)',
        r'\g<prefix>8087\g<suffix>',
    ),
    (
        r'(?P<prefix>["\'])8085(?P<suffix>:8085["\'])',
        r'\g<prefix>8087\g<suffix>',
    ),
)

changed_port = False

for pattern, replacement in patterns:
    updated, count = re.subn(pattern, replacement, compose)

    if count:
        compose = updated
        changed_port = True
        break

if not changed_port:
    raise SystemExit(
        "ERROR: Vanilla worldserver publication 8085:8085 "
        "was not found in the copied Compose file."
    )

compose_path.write_text(compose, encoding="utf-8")

world = world_path.read_text(encoding="utf-8")

world, count = re.subn(
    r'(?m)^[ \t]*RealmID[ \t]*=.*$',
    "RealmID = 3",
    world,
    count=1,
)

if count != 1:
    raise SystemExit(
        "ERROR: active RealmID setting was not found exactly once."
    )

# Keep the worldserver's internal container port at 8085.
world, count = re.subn(
    r'(?m)^[ \t]*WorldServerPort[ \t]*=.*$',
    "WorldServerPort = 8085",
    world,
    count=1,
)

if count != 1:
    raise SystemExit(
        "ERROR: active WorldServerPort setting was not found exactly once."
    )

world_path.write_text(world, encoding="utf-8")
PY

echo
echo "== Write Wargoblin definition manifest =="

cat > "$WG_BUILDS/manifests/server-definition.txt" <<'EOF'
Server name: Wargoblin
Technical slug: wargoblin
Compose project: blaine-ac-wargoblin

Clone parent:
  Vanilla WotLK only

Forbidden clone parents:
  Faction Free
  Any other derived realm

Realm ID:
  3

Published worldserver port:
  127.0.0.1:8087

Internal worldserver port:
  8085

Database policy:
  Independent Wargoblin character database
  Independent Wargoblin world database
  Shared authentication architecture to be configured before startup

Current state:
  Filesystem staged only
  Not built
  Not initialized
  Not started
EOF

echo
echo "== Verify Wargoblin source is a faithful Vanilla copy =="

SOURCE_DIFF="$(
    rsync -aniH \
        --delete \
        --exclude='/build/' \
        --exclude='/replaced-modules/' \
        "$VANILLA_SOURCE/" \
        "$WG_SOURCE/"
)"

if [[ -n "$SOURCE_DIFF" ]]; then
    echo "ERROR: Wargoblin source differs from Vanilla:"
    printf '%s\n' "$SOURCE_DIFF"
    exit 1
fi

echo "PASS: Wargoblin source matches Vanilla."

echo
echo "== Verify active module directories match Vanilla =="

VANILLA_MODULES="$(
    find "$VANILLA_SOURCE/modules" \
        -mindepth 1 \
        -maxdepth 1 \
        -type d \
        -printf '%f\n' \
        | sort
)"

WG_MODULES="$(
    find "$WG_SOURCE/modules" \
        -mindepth 1 \
        -maxdepth 1 \
        -type d \
        -printf '%f\n' \
        | sort
)"

if [[ "$VANILLA_MODULES" != "$WG_MODULES" ]]; then
    echo "ERROR: Wargoblin module directories do not match Vanilla."
    echo
    echo "Vanilla:"
    printf '%s\n' "$VANILLA_MODULES"
    echo
    echo "Wargoblin:"
    printf '%s\n' "$WG_MODULES"
    exit 1
fi

echo "PASS: module directory sets match."

echo
echo "== Reject Faction Free deployment carryover =="

FORBIDDEN="$(
    grep -RInE \
        --exclude-dir='.git' \
        --exclude='*.dist' \
        'blaine-ac-faction-free|azerothcore-wotlk-faction-free|faction-free|Faction Free|ale9e5b8c66efeb|ff14c62fee2f97|127\.0\.0\.1:8086:8085|runtime/wargoblin/data/dbc/(Achievement|Faction|FactionTemplate)\.dbc' \
        "$WG_CONTAINERS" \
        "$WG_RUNTIME" \
        "$WG_BUILDS" \
        2>/dev/null \
        || true
)"

if [[ -n "$FORBIDDEN" ]]; then
    echo "ERROR: forbidden Faction Free deployment material remains:"
    printf '%s\n' "$FORBIDDEN"
    exit 1
fi

echo "PASS: no Faction Free deployment material found."

echo
echo "== Validate Wargoblin Compose syntax without starting it =="

"$DOCKER" compose \
    -f "$COMPOSE" \
    config \
    --quiet

echo "PASS: Compose syntax is valid."

echo
echo "== Staged Compose services =="

"$DOCKER" compose \
    -f "$COMPOSE" \
    config \
    --services

echo
echo "== Critical Wargoblin references =="

grep -nE \
    '^(name:|[[:space:]]+container_name:|[[:space:]]+image:)|wargoblin|127\.0\.0\.1:8087:8085' \
    "$COMPOSE" \
    || true

grep -nE \
    '^[[:space:]]*(RealmID|WorldServerPort)[[:space:]]*=' \
    "$WORLD_CONF"

echo
echo "== Final result =="

echo "CLEAN VANILLA-ONLY WARGOBLIN STAGING PASSED."
echo
echo "Nothing was built or started."
echo "Vanilla and Faction Free were not modified."
echo
echo "Paste the complete output before we configure shared authentication"
echo "and create the independent Wargoblin database seed."
```

The cloned Vanilla Compose file may still list its own `authserver` service because this step is intentionally a faithful Vanilla-only clone. Do not start it yet. The next step will convert that clean Vanilla copy to the shared-auth arrangement using only the Vanilla configuration as the source.

## User

that tab crashed

## Assistant

Do **not** rerun the full cloning command yet. It may have completed partially or fully before the tab crashed.

Open a new terminal and run this **read-only checkpoint**:

```bash
set -u

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

VANILLA_SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-vanilla"
WG_SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin"
WG_CONTAINERS="$ROOT/linux/containers/wargoblin"
WG_RUNTIME="$ROOT/linux/runtime/wargoblin"
WG_DATABASES="$ROOT/linux/databases/wargoblin"
WG_BUILDS="$ROOT/linux/builds/wargoblin"

echo "== Any clone process still running =="
ps -eo pid,etimes,cmd \
  | grep -E '[r]sync|[p]ython3 .*wargoblin|[d]ocker compose.*wargoblin' \
  || echo "None found."

echo
echo "== Current Wargoblin paths =="

for path in \
  "$WG_SOURCE" \
  "$WG_CONTAINERS" \
  "$WG_RUNTIME" \
  "$WG_DATABASES" \
  "$WG_BUILDS"
do
  if [[ -e "$path" ]]; then
    du -sh "$path" 2>/dev/null || true
  else
    echo "MISSING: $path"
  fi
done

echo
echo "== Wargoblin quarantine directories =="

find "$ROOT/private/quarantine" \
  -maxdepth 1 \
  -type d \
  -name 'wargoblin-invalid-*' \
  -printf '%TY-%Tm-%Td %TH:%TM:%TS  %p\n' \
  2>/dev/null \
  | sort \
  || true

echo
echo "== Active Compose identity =="

if [[ -f "$WG_CONTAINERS/compose.yaml" ]]; then
  grep -nE \
    '^(name:|[[:space:]]+container_name:|[[:space:]]+image:)|repositories/derived|databases/|runtime/|8085:8085|8087:8085' \
    "$WG_CONTAINERS/compose.yaml" \
    || true
else
  echo "Wargoblin compose.yaml is missing."
fi

echo
echo "== Active realm configuration =="

if [[ -f "$WG_RUNTIME/etc/worldserver.conf" ]]; then
  grep -nE \
    '^[[:space:]]*(RealmID|WorldServerPort)[[:space:]]*=' \
    "$WG_RUNTIME/etc/worldserver.conf" \
    || true
else
  echo "Wargoblin worldserver.conf is missing."
fi

echo
echo "== Forbidden Faction Free deployment references =="

if [[ -d "$WG_CONTAINERS" || -d "$WG_RUNTIME" ]]; then
  grep -RInE \
    --exclude-dir='.git' \
    --exclude='*.dist' \
    'blaine-ac-faction-free|azerothcore-wotlk-faction-free|faction-free|Faction Free|ale9e5b8c66efeb|ff14c62fee2f97|127\.0\.0\.1:8086:8085|runtime/wargoblin/data/dbc/(Achievement|Faction|FactionTemplate)\.dbc' \
    "$WG_CONTAINERS" \
    "$WG_RUNTIME" \
    2>/dev/null \
    || echo "None found."
else
  echo "Wargoblin deployment directories are not present."
fi

echo
echo "== Wargoblin Docker containers =="

if [[ -x /home/deck/bin/docker ]]; then
  /home/deck/bin/docker ps -a \
    --filter 'name=blaine-ac-wargoblin' \
    --format 'table {{.Names}}\t{{.Status}}\t{{.Image}}'
else
  docker ps -a \
    --filter 'name=blaine-ac-wargoblin' \
    --format 'table {{.Names}}\t{{.Status}}\t{{.Image}}'
fi

echo
echo "== Vanilla-source comparison =="

if [[ -d "$VANILLA_SOURCE" && -d "$WG_SOURCE" ]]; then
  DIFF="$(
    rsync -aniH \
      --delete \
      --exclude='/build/' \
      --exclude='/replaced-modules/' \
      "$VANILLA_SOURCE/" \
      "$WG_SOURCE/"
  )"

  if [[ -z "$DIFF" ]]; then
    echo "MATCH: Wargoblin source is identical to Vanilla."
  else
    echo "DIFFERENCES FOUND:"
    printf '%s\n' "$DIFF" | head -100
  fi
else
  echo "Comparison unavailable because a source directory is missing."
fi

echo
echo "== Checkpoint complete =="
```

This will determine exactly where the interrupted operation stopped without changing anything. Paste the output, and we will resume from that state rather than repeating completed work.

## User

== Current Wargoblin paths ==
2.2G    /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin
16K     /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/wargoblin
3.1G    /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin
12K     /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/wargoblin
12K     /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/wargoblin

== Wargoblin quarantine directories ==
2026-07-19 01:59:26.7962156200  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/quarantine/wargoblin-invalid-20260719-015926

== Active Compose identity ==
1:name: blaine-ac-wargoblin
4:  context: ../../../repositories/derived/azerothcore-wotlk-wargoblin
18:    container_name: blaine-ac-wargoblin-database
19:    image: mysql:8.4
23:      - ../../databases/wargoblin/mysql:/var/lib/mysql
33:    container_name: blaine-ac-wargoblin-db-import
34:    image: blaine-ac-wargoblin-db-import:34a8bd6655c0
47:      - ../../runtime/wargoblin/etc:/azerothcore/env/dist/etc
48:      - ../../runtime/wargoblin/logs:/azerothcore/env/dist/logs
55:    container_name: blaine-ac-wargoblin-client-data-init
56:    image: blaine-ac-wargoblin-client-data:34a8bd6655c0
65:      - ../../runtime/wargoblin/data:/azerothcore/env/dist/data
69:    container_name: blaine-ac-wargoblin-authserver
70:    image: blaine-ac-wargoblin-authserver:34a8bd6655c0
83:      - ../../runtime/wargoblin/etc:/azerothcore/env/dist/etc
84:      - ../../runtime/wargoblin/logs:/azerothcore/env/dist/logs
85:      - ../../runtime/wargoblin/temp:/azerothcore/env/dist/temp
97:    container_name: blaine-ac-wargoblin-worldserver
98:    image: blaine-ac-wargoblin-worldserver:34a8bd6655c0
111:      - ../../runtime/wargoblin/etc:/azerothcore/env/dist/etc
112:      - ../../runtime/wargoblin/logs:/azerothcore/env/dist/logs
113:      - ../../runtime/wargoblin/data:/azerothcore/env/dist/data:ro
116:      - "127.0.0.1:8087:8085"

== Active realm configuration ==
91:RealmID = 3
98:WorldServerPort = 8085

== Forbidden Faction Free deployment references ==
None found.

== Wargoblin Docker containers ==
NAMES     STATUS    IMAGE

== Vanilla-source comparison ==
MATCH: Wargoblin source is identical to Vanilla.

== Checkpoint complete ==
(deck@steamdeck ~)$

## Assistant

The clone is now valid.

What the checkpoint proves:

- **Wargoblin source is identical to Vanilla.**
- **Containers came from Vanilla.**
- **Runtime came from Vanilla.**
- **No Faction Free deployment references exist.**
- **Realm ID:** `3`
- **Published world port:** `8087`
- **No Wargoblin containers exist or have started.**
- The invalid mixed clone is preserved under quarantine.

The Wargoblin Compose file still contains its own `authserver` because this was a literal Vanilla clone. That is expected at this stage. We now need to convert it to use the existing shared Vanilla authentication database without guessing about the current database and network names.

Run this compact, read-only inspection:

```bash
set -euo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

VAN_COMPOSE="$ROOT/linux/containers/vanilla-wotlk/compose.yaml"
WG_COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"

VAN_WORLD="$ROOT/linux/runtime/vanilla-wotlk/etc/worldserver.conf"
VAN_AUTH="$ROOT/linux/runtime/vanilla-wotlk/etc/authserver.conf"
WG_WORLD="$ROOT/linux/runtime/wargoblin/etc/worldserver.conf"
WG_AUTH="$ROOT/linux/runtime/wargoblin/etc/authserver.conf"

if [[ -x /home/deck/bin/docker ]]; then
    DOCKER=/home/deck/bin/docker
else
    DOCKER=docker
fi

echo "== Vanilla services =="
"$DOCKER" compose -f "$VAN_COMPOSE" config --services

echo
echo "== Wargoblin services =="
"$DOCKER" compose -f "$WG_COMPOSE" config --services

echo
echo "== Vanilla networks =="
"$DOCKER" compose -f "$VAN_COMPOSE" config --networks

echo
echo "== Wargoblin networks =="
"$DOCKER" compose -f "$WG_COMPOSE" config --networks

echo
echo "== Database connection topology =="

python3 - \
    "$VAN_AUTH" \
    "$VAN_WORLD" \
    "$WG_AUTH" \
    "$WG_WORLD" <<'PY'
from pathlib import Path
import re
import sys

keys = {
    "LoginDatabaseInfo",
    "WorldDatabaseInfo",
    "CharacterDatabaseInfo",
}

for filename in sys.argv[1:]:
    path = Path(filename)

    print(f"\n-- {path} --")

    if not path.is_file():
        print("MISSING")
        continue

    found = False

    for line in path.read_text(
        encoding="utf-8",
        errors="replace",
    ).splitlines():
        match = re.match(
            r"\s*(LoginDatabaseInfo|WorldDatabaseInfo|"
            r"CharacterDatabaseInfo)\s*=\s*\"([^\"]*)\"",
            line,
        )

        if not match:
            continue

        found = True
        key, value = match.groups()
        parts = value.split(";")

        host = parts[0] if len(parts) > 0 else "?"
        port = parts[1] if len(parts) > 1 else "?"
        database = parts[4] if len(parts) > 4 else "?"

        print(
            f"{key}: "
            f"host={host} port={port} database={database}"
        )

    if not found:
        print("No active database connection lines found.")
PY

echo
echo "== Vanilla realmlist rows =="

"$DOCKER" exec \
  blaine-ac-vanilla-wotlk-database \
  sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
    SELECT
      id,
      name,
      address,
      localAddress,
      localSubnetMask,
      port,
      gamebuild
    FROM acore_auth.realmlist
    ORDER BY id;
  "'

echo
echo "== Existing shared-network memberships =="

for container in \
    blaine-ac-vanilla-wotlk-database \
    blaine-ac-vanilla-wotlk-authserver \
    blaine-ac-vanilla-wotlk-worldserver
do
    echo
    echo "-- $container --"

    "$DOCKER" inspect \
      --format '{{range $name, $value := .NetworkSettings.Networks}}{{println $name}}{{end}}' \
      "$container" \
      2>/dev/null \
      || echo "Container unavailable."
done

echo
echo "== Inspection complete =="
```

This does not modify anything. The resulting output will let us perform the shared-auth conversion using **Vanilla only**, while keeping Wargoblin’s character and world databases independent.

## User

== Vanilla services ==
database
db-import
authserver
client-data-init
worldserver

== Wargoblin services ==
client-data-init
database
db-import
worldserver
authserver

== Vanilla networks ==
baseline
host-access

== Wargoblin networks ==
baseline
host-access

== Database connection topology ==

-- /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/authserver.conf --
LoginDatabaseInfo: host=127.0.0.1 port=3306 database=acore_auth

-- /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/etc/worldserver.conf --
LoginDatabaseInfo: host=127.0.0.1 port=3306 database=acore_auth
WorldDatabaseInfo: host=127.0.0.1 port=3306 database=acore_world
CharacterDatabaseInfo: host=127.0.0.1 port=3306 database=acore_characters

-- /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/etc/authserver.conf --
LoginDatabaseInfo: host=127.0.0.1 port=3306 database=acore_auth

-- /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/etc/worldserver.conf --
LoginDatabaseInfo: host=127.0.0.1 port=3306 database=acore_auth
WorldDatabaseInfo: host=127.0.0.1 port=3306 database=acore_world
CharacterDatabaseInfo: host=127.0.0.1 port=3306 database=acore_characters

== Vanilla realmlist rows ==
mysql: [Warning] Using a password on the command line interface can be insecure.
1       Vanilla WotLK   127.0.0.1       127.0.0.1       255.255.255.0   8085    12340
2       Faction Free    127.0.0.1       127.0.0.1       255.255.255.0   8086    12340

== Existing shared-network memberships ==

-- blaine-ac-vanilla-wotlk-database --
blaine-ac-vanilla-wotlk-network


-- blaine-ac-vanilla-wotlk-authserver --
blaine-ac-vanilla-wotlk-host-access
blaine-ac-vanilla-wotlk-network


-- blaine-ac-vanilla-wotlk-worldserver --
blaine-ac-vanilla-wotlk-host-access
blaine-ac-vanilla-wotlk-network


== Inspection complete ==
(deck@steamdeck ~)$

## Assistant

This output confirms the intended architecture:

- Vanilla’s `acore_auth` already contains realm rows `1` and `2`.
- Wargoblin must add realm row `3` to that same Vanilla auth database.
- Wargoblin must use its own `acore_world` and `acore_characters`.
- Wargoblin’s cloned `authserver` service must not be started; Vanilla’s existing authserver remains authoritative.
- The active `.conf` files all show `127.0.0.1`, so Compose environment overrides are likely supplying the actual container database endpoints.

Before editing, run this read-only inspection so we use the exact existing variable names and networking:

```bash
set -euo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

VAN_COMPOSE="$ROOT/linux/containers/vanilla-wotlk/compose.yaml"
WG_COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"

if [[ -x /home/deck/bin/docker ]]; then
    DOCKER=/home/deck/bin/docker
else
    DOCKER=docker
fi

inspect_compose() {
    local label="$1"
    local compose="$2"

    echo
    echo "============================================================"
    echo "$label"
    echo "============================================================"

    "$DOCKER" compose \
        -f "$compose" \
        config \
        --format json |
    python3 -c '
import json
import re
import sys

data = json.load(sys.stdin)

for name, service in data.get("services", {}).items():
    print(f"\n-- service: {name} --")

    for field in (
        "image",
        "container_name",
        "network_mode",
        "ports",
        "networks",
        "extra_hosts",
        "depends_on",
        "volumes",
    ):
        value = service.get(field)

        if value not in (None, {}, []):
            print(f"{field}: {value}")

    environment = service.get("environment") or {}

    if isinstance(environment, list):
        parsed = {}

        for item in environment:
            key, _, value = item.partition("=")
            parsed[key] = value

        environment = parsed

    interesting = {}

    for key, value in environment.items():
        if re.search(
            r"(DATABASE|MYSQL|REALM|PORT|UPDATES|AUTH)",
            key,
            re.IGNORECASE,
        ):
            if re.search(
                r"(PASSWORD|PASS|SECRET|TOKEN|KEY)",
                key,
                re.IGNORECASE,
            ):
                value = "<redacted>"

            interesting[key] = value

    if interesting:
        print("environment:")

        for key in sorted(interesting):
            print(f"  {key}={interesting[key]}")
'
}

inspect_compose \
    "RESOLVED VANILLA COMPOSE" \
    "$VAN_COMPOSE"

inspect_compose \
    "RESOLVED WARGOBLIN COMPOSE" \
    "$WG_COMPOSE"

echo
echo "============================================================"
echo "LIVE VANILLA CONTAINER OVERRIDES"
echo "============================================================"

for container in \
    blaine-ac-vanilla-wotlk-database \
    blaine-ac-vanilla-wotlk-db-import \
    blaine-ac-vanilla-wotlk-authserver \
    blaine-ac-vanilla-wotlk-worldserver
do
    echo
    echo "-- $container --"

    "$DOCKER" inspect \
        --format '{{range .Config.Env}}{{println .}}{{end}}' \
        "$container" \
        2>/dev/null |
    grep -Ei \
        'DATABASE|MYSQL|REALM|PORT|UPDATES|AUTH' |
    sed -E \
        's/^([^=]*(PASSWORD|PASS|SECRET|TOKEN|KEY)[^=]*)=.*/\1=<redacted>/I' \
        || echo "Container unavailable or no matching variables."
done

echo
echo "============================================================"
echo "LIVE VANILLA NETWORK DETAILS"
echo "============================================================"

for network in \
    blaine-ac-vanilla-wotlk-network \
    blaine-ac-vanilla-wotlk-host-access
do
    echo
    echo "-- $network --"

    "$DOCKER" network inspect "$network" |
    python3 -c '
import json
import sys

networks = json.load(sys.stdin)

for network in networks:
    print("name:", network.get("Name"))
    print("driver:", network.get("Driver"))
    print("internal:", network.get("Internal"))
    print("attachable:", network.get("Attachable"))
    print("ipam:", network.get("IPAM", {}).get("Config"))

    print("containers:")

    containers = network.get("Containers") or {}

    if not containers:
        print("  none")
    else:
        for value in containers.values():
            print(
                " ",
                value.get("Name"),
                value.get("IPv4Address"),
            )
'
done

echo
echo "== Read-only shared-auth inspection complete =="
```

Paste the complete output. The subsequent modification will be limited to the clean Wargoblin deployment and one new `realmlist` row in Vanilla’s shared authentication database.

## Assistant

The inspection now gives enough information to make the shared-auth conversion without using Faction Free for anything.

The clean Wargoblin clone currently has its own cloned authserver, but the live shared authentication database is inside `blaine-ac-vanilla-wotlk-database`. Wargoblin’s database importer and worldserver therefore need explicit access to the existing Vanilla network, while Wargoblin’s world and character databases remain on its own network. fileciteturn2file0

Run this. It modifies **only Wargoblin’s `compose.yaml`**. It does not build, initialize, start, or alter either existing realm.

```bash
set -euo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
WG_COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
STAMP="$(date +%Y%m%d-%H%M%S)"
BACKUP="$WG_COMPOSE.before-shared-auth-$STAMP"

if [[ -x /home/deck/bin/docker ]]; then
    DOCKER=/home/deck/bin/docker
else
    DOCKER=docker
fi

echo "== Verify prerequisites =="

for required in \
    "$WG_COMPOSE" \
    "$ROOT/linux/containers/vanilla-wotlk/compose.yaml"
do
    if [[ ! -f "$required" ]]; then
        echo "ERROR: missing required file:"
        echo "  $required"
        exit 1
    fi
done

if ! "$DOCKER" network inspect \
    blaine-ac-vanilla-wotlk-network \
    >/dev/null 2>&1
then
    echo "ERROR: shared Vanilla network does not exist."
    exit 1
fi

if "$DOCKER" ps -a \
    --format '{{.Names}}' |
    grep -qx 'blaine-ac-wargoblin-authserver'
then
    echo "ERROR: a Wargoblin authserver container already exists."
    echo "Stopping without changing Compose."
    exit 1
fi

cp -a "$WG_COMPOSE" "$BACKUP"

echo "Backup:"
echo "  $BACKUP"

echo
echo "== Convert Wargoblin to shared Vanilla authentication =="

python3 - "$WG_COMPOSE" <<'PY'
from pathlib import Path
import re
import sys

path = Path(sys.argv[1])
text = path.read_text(encoding="utf-8")

service_header = re.compile(r"(?m)^  ([A-Za-z0-9_-]+):[ \t]*$")
services_match = re.search(r"(?m)^services:[ \t]*$", text)
networks_match = re.search(r"(?m)^networks:[ \t]*$", text)

if not services_match or not networks_match:
    raise SystemExit(
        "ERROR: expected top-level services and networks sections "
        "were not found."
    )

services_start = services_match.end()
networks_start = networks_match.start()

service_text = text[services_start:networks_start]
network_text = text[networks_start:]

headers = list(service_header.finditer(service_text))
service_blocks = {}

for index, match in enumerate(headers):
    name = match.group(1)
    start = match.start()
    end = (
        headers[index + 1].start()
        if index + 1 < len(headers)
        else len(service_text)
    )
    service_blocks[name] = service_text[start:end]

required_services = {
    "database",
    "db-import",
    "client-data-init",
    "authserver",
    "worldserver",
}

missing = required_services.difference(service_blocks)

if missing:
    raise SystemExit(
        "ERROR: expected services are missing: "
        + ", ".join(sorted(missing))
    )


def rewrite_login_host(block: str, service: str) -> str:
    patterns = [
        (
            r"(?m)^([ \t]*(?:-[ \t]*)?"
            r"AC_LOGIN_DATABASE_INFO[ \t]*:[ \t]*"
            r"[\"']?)database;",
            r"\1blaine-ac-vanilla-wotlk-database;",
        ),
        (
            r"(?m)^([ \t]*-[ \t]*"
            r"AC_LOGIN_DATABASE_INFO=)"
            r"database;",
            r"\1blaine-ac-vanilla-wotlk-database;",
        ),
    ]

    total = 0

    for pattern, replacement in patterns:
        block, count = re.subn(pattern, replacement, block)
        total += count

    if total != 1:
        raise SystemExit(
            f"ERROR: expected exactly one login database setting "
            f"in {service}; found {total}."
        )

    return block


def set_environment_value(
    block: str,
    key: str,
    value: str,
    service: str,
) -> str:
    mapping_pattern = re.compile(
        rf"(?m)^([ \t]+){re.escape(key)}"
        rf"[ \t]*:[ \t]*.*$"
    )
    list_pattern = re.compile(
        rf"(?m)^([ \t]+)-[ \t]*{re.escape(key)}=.*$"
    )

    block, mapping_count = mapping_pattern.subn(
        lambda match: (
            f"{match.group(1)}{key}: {value}"
        ),
        block,
    )

    block, list_count = list_pattern.subn(
        lambda match: (
            f"{match.group(1)}- {key}={value}"
        ),
        block,
    )

    if mapping_count + list_count > 1:
        raise SystemExit(
            f"ERROR: duplicate {key} values found in {service}."
        )

    if mapping_count + list_count == 1:
        return block

    env_match = re.search(
        r"(?m)^([ \t]+)environment:[ \t]*$",
        block,
    )

    if not env_match:
        raise SystemExit(
            f"ERROR: environment section missing in {service}."
        )

    env_indent = env_match.group(1)
    insertion = env_match.end()

    remainder = block[insertion:]
    first_nonempty = re.search(r"\n([ \t]+)(?:-|[A-Za-z_])", remainder)

    if not first_nonempty:
        raise SystemExit(
            f"ERROR: unable to determine environment style in {service}."
        )

    item_indent = first_nonempty.group(1)
    first_line = remainder[
        first_nonempty.start():
        first_nonempty.end()
    ]

    if "-" in first_line:
        new_line = f"\n{item_indent}- {key}={value}"
    else:
        new_line = f"\n{item_indent}{key}: {value}"

    return block[:insertion] + new_line + block[insertion:]


def add_network(block: str, network: str, service: str) -> str:
    if re.search(
        rf"(?m)^[ \t]+(?:-[ \t]*)?"
        rf"{re.escape(network)}:[ \t]*$",
        block,
    ) or re.search(
        rf"(?m)^[ \t]+-[ \t]*{re.escape(network)}[ \t]*$",
        block,
    ):
        return block

    network_match = re.search(
        r"(?m)^([ \t]+)networks:[ \t]*$",
        block,
    )

    if not network_match:
        raise SystemExit(
            f"ERROR: networks section missing in {service}."
        )

    section_indent = len(network_match.group(1))
    section_start = network_match.end()

    lines = block[section_start:].splitlines(keepends=True)
    insertion_offset = section_start
    detected_style = None
    item_indent = None

    for line in lines:
        stripped = line.strip()

        if not stripped:
            insertion_offset += len(line)
            continue

        current_indent = len(line) - len(line.lstrip(" "))

        if current_indent <= section_indent:
            break

        if detected_style is None:
            item_indent = " " * current_indent
            detected_style = (
                "list"
                if line.lstrip().startswith("-")
                else "mapping"
            )

        insertion_offset += len(line)

    if detected_style is None or item_indent is None:
        raise SystemExit(
            f"ERROR: unable to determine network style in {service}."
        )

    if detected_style == "list":
        addition = f"{item_indent}- {network}\n"
    else:
        addition = f"{item_indent}{network}:\n"

    return (
        block[:insertion_offset]
        + addition
        + block[insertion_offset:]
    )


db_import = service_blocks["db-import"]
db_import = rewrite_login_host(db_import, "db-import")
db_import = set_environment_value(
    db_import,
    "AC_UPDATES_ENABLE_DATABASES",
    "6",
    "db-import",
)
db_import = add_network(
    db_import,
    "shared-auth",
    "db-import",
)

worldserver = service_blocks["worldserver"]
worldserver = rewrite_login_host(
    worldserver,
    "worldserver",
)
worldserver = set_environment_value(
    worldserver,
    "AC_UPDATES_ENABLE_DATABASES",
    "0",
    "worldserver",
)
worldserver = add_network(
    worldserver,
    "shared-auth",
    "worldserver",
)

new_blocks = []

for match in headers:
    name = match.group(1)

    if name == "authserver":
        continue

    if name == "db-import":
        new_blocks.append(db_import)
    elif name == "worldserver":
        new_blocks.append(worldserver)
    else:
        new_blocks.append(service_blocks[name])

new_service_text = "".join(new_blocks)

if re.search(
    r"(?m)^  shared-auth:[ \t]*$",
    network_text,
):
    raise SystemExit(
        "ERROR: shared-auth network already exists unexpectedly."
    )

network_text = network_text.rstrip() + """

  shared-auth:
    external: true
    name: blaine-ac-vanilla-wotlk-network
"""

updated = (
    text[:services_start]
    + new_service_text
    + network_text
)

for forbidden in (
    "  authserver:",
    "blaine-ac-wargoblin-authserver",
    '127.0.0.1:3724:3724',
):
    if forbidden in updated:
        raise SystemExit(
            f"ERROR: removed authserver material remains: {forbidden}"
        )

path.write_text(updated, encoding="utf-8")
PY

echo
echo "== Validate Compose syntax =="

"$DOCKER" compose \
    -f "$WG_COMPOSE" \
    config \
    --quiet

echo "PASS: Compose syntax is valid."

echo
echo "== Validate Wargoblin services =="

SERVICES="$(
    "$DOCKER" compose \
        -f "$WG_COMPOSE" \
        config \
        --services
)"

printf '%s\n' "$SERVICES"

if printf '%s\n' "$SERVICES" | grep -qx authserver; then
    echo "ERROR: Wargoblin authserver still exists."
    exit 1
fi

for required in \
    database \
    db-import \
    client-data-init \
    worldserver
do
    if ! printf '%s\n' "$SERVICES" | grep -qx "$required"; then
        echo "ERROR: expected service missing: $required"
        exit 1
    fi
done

echo
echo "== Validate resolved shared-auth wiring =="

"$DOCKER" compose \
    -f "$WG_COMPOSE" \
    config \
    --format json |
python3 -c '
import json
import sys

data = json.load(sys.stdin)
services = data["services"]

for name in ("db-import", "worldserver"):
    service = services[name]
    env = service.get("environment") or {}
    networks = service.get("networks") or {}

    login = env.get("AC_LOGIN_DATABASE_INFO", "")
    world = env.get("AC_WORLD_DATABASE_INFO", "")
    characters = env.get("AC_CHARACTER_DATABASE_INFO", "")
    updates = env.get("AC_UPDATES_ENABLE_DATABASES")

    def safe_connection(value):
        parts = value.split(";")
        return {
            "host": parts[0] if len(parts) > 0 else "?",
            "port": parts[1] if len(parts) > 1 else "?",
            "database": parts[4] if len(parts) > 4 else "?",
        }

    print(f"\n-- {name} --")
    print("networks:", ", ".join(networks))
    print("login:", safe_connection(login))
    print("world:", safe_connection(world))
    print("characters:", safe_connection(characters))
    print("updates:", updates)

    assert (
        safe_connection(login)["host"]
        == "blaine-ac-vanilla-wotlk-database"
    )
    assert safe_connection(login)["database"] == "acore_auth"
    assert safe_connection(world)["host"] == "database"
    assert safe_connection(world)["database"] == "acore_world"
    assert safe_connection(characters)["host"] == "database"
    assert safe_connection(characters)["database"] == "acore_characters"
    assert "shared-auth" in networks

assert (
    services["db-import"]["environment"]
    ["AC_UPDATES_ENABLE_DATABASES"]
    == "6"
)

assert (
    services["worldserver"]["environment"]
    ["AC_UPDATES_ENABLE_DATABASES"]
    == "0"
)

networks = data.get("networks") or {}
shared = networks.get("shared-auth") or {}

assert shared.get("external") is True
assert shared.get("name") == "blaine-ac-vanilla-wotlk-network"

print("\nPASS: resolved shared-auth topology is correct.")
'

echo
echo "== Reject Faction Free material =="

FORBIDDEN="$(
    grep -RInE \
        --exclude='compose.yaml.before-*' \
        'Faction Free|faction-free|ale9e5b8c66efeb|ff14c62fee2f97|8086:8085' \
        "$WG_COMPOSE" \
        2>/dev/null \
        || true
)"

if [[ -n "$FORBIDDEN" ]]; then
    printf '%s\n' "$FORBIDDEN"
    echo "ERROR: forbidden Faction Free material found."
    exit 1
fi

echo "PASS: no Faction Free material found."

echo
echo "== Final result =="

echo "WARGOBLIN SHARED-AUTH COMPOSE CONVERSION PASSED."
echo
echo "Nothing was built or started."
echo "No database was modified."
echo "Vanilla and Faction Free were not modified."
```

After this passes, the next stage is:

1. Build Wargoblin’s Vanilla-derived images.
2. Initialize only its independent world and character databases.
3. Add realm ID `3` to Vanilla’s shared `realmlist`.
4. Start only the Wargoblin worldserver.
5. Confirm all three realms appear through the one Vanilla authserver.

## User

that crashed the tab

## Assistant

That script was too large and fragile. Do **not** rerun it.

Run this small read-only checkpoint:

```bash
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
WG="$ROOT/linux/containers/wargoblin/compose.yaml"
DOCKER=/home/deck/bin/docker
[[ -x "$DOCKER" ]] || DOCKER=docker

echo "== Compose syntax =="
"$DOCKER" compose -f "$WG" config --quiet \
  && echo "PASS" \
  || echo "FAIL"

echo
echo "== Services =="
"$DOCKER" compose -f "$WG" config --services 2>&1

echo
echo "== Shared-auth references =="
grep -nE \
  '^  authserver:|wargoblin-authserver|3724:3724|shared-auth|AC_LOGIN_DATABASE_INFO|AC_UPDATES_ENABLE_DATABASES' \
  "$WG" \
  || echo "None found."

echo
echo "== Recent backups =="
ls -1t "$WG".before-shared-auth-* 2>/dev/null | head -3 \
  || echo "No shared-auth backup found."

echo
echo "== Wargoblin containers =="
"$DOCKER" ps -a \
  --filter 'name=blaine-ac-wargoblin' \
  --format 'table {{.Names}}\t{{.Status}}\t{{.Image}}'
```

This changes nothing. It will tell us whether the conversion completed, failed before editing, or left a partial Compose file. From here forward, we will use short, individually verifiable commands instead of another monolithic script.

## User

== Compose syntax ==
PASS

== Services ==
database
db-import
authserver
client-data-init
worldserver

== Shared-auth references ==
12:  AC_LOGIN_DATABASE_INFO: "database;3306;root;${MYSQL_ROOT_PASSWORD};acore_auth"
68:  authserver:
69:    container_name: blaine-ac-wargoblin-authserver
70:    image: blaine-ac-wargoblin-authserver:34a8bd6655c0
88:      - "127.0.0.1:3724:3724"

== Recent backups ==
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/wargoblin/compose.yaml.before-shared-auth-20260719-020748

== Wargoblin containers ==
NAMES     STATUS    IMAGE
(deck@steamdeck ~)$

## Assistant

First, remove only the cloned Wargoblin `authserver` service. This does not touch Vanilla, Faction Free, databases, or running containers.

```bash
set -euo pipefail

WG=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/wargoblin/compose.yaml
DOCKER=/home/deck/bin/docker
[[ -x "$DOCKER" ]] || DOCKER=docker

cp -a "$WG" "$WG.before-remove-authserver-$(date +%Y%m%d-%H%M%S)"

python3 - "$WG" <<'PY'
from pathlib import Path
import re
import sys

path = Path(sys.argv[1])
text = path.read_text()

updated, count = re.subn(
    r'(?ms)^  authserver:\n.*?(?=^  [A-Za-z0-9_-]+:\n|^networks:\n)',
    '',
    text,
    count=1,
)

if count != 1:
    raise SystemExit(f"ERROR: expected one authserver service; found {count}")

path.write_text(updated)
PY

echo "== Syntax =="
"$DOCKER" compose -f "$WG" config --quiet
echo "PASS"

echo
echo "== Services =="
"$DOCKER" compose -f "$WG" config --services

echo
echo "== Forbidden authserver references =="
grep -nE \
  '^  authserver:|blaine-ac-wargoblin-authserver|127\.0\.0\.1:3724:3724' \
  "$WG" \
  || echo "None found."
```

Expected services:

```text
database
db-import
client-data-init
worldserver
```

Nothing should be built or started. Paste that output before we add the shared Vanilla authentication network.

## User

== Syntax ==
PASS

== Services ==
client-data-init
database
db-import
worldserver

== Forbidden authserver references ==
None found.
(deck@steamdeck ~)$

## Assistant

The authserver service is gone and the Compose file is still valid.

Before editing the network blocks, show their exact current indentation and format:

```bash
WG=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/wargoblin/compose.yaml

echo "== db-import block =="
sed -n '/^  db-import:/,/^  [A-Za-z0-9_-]\+:/p' "$WG"

echo
echo "== worldserver block =="
sed -n '/^  worldserver:/,/^networks:/p' "$WG"

echo
echo "== top-level networks =="
sed -n '/^networks:/,$p' "$WG"
```

This is read-only. Paste the output, and the next edit will be a short targeted network change rather than another large script.

## User

== db-import block ==
  db-import:
    container_name: blaine-ac-wargoblin-db-import
    image: blaine-ac-wargoblin-db-import:34a8bd6655c0
    build:
      <<: *source-build
      target: db-import
      cache_from:
        - type=local,src=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/wargoblin/buildkit-cache/db-import
      cache_to:
        - type=local,dest=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/wargoblin/buildkit-cache/db-import,mode=max
    environment:
      <<: *database-environment
      AC_DATA_DIR: /azerothcore/env/dist/data
      AC_LOGS_DIR: /azerothcore/env/dist/logs
    volumes:
      - ../../runtime/wargoblin/etc:/azerothcore/env/dist/etc
      - ../../runtime/wargoblin/logs:/azerothcore/env/dist/logs
    networks: [baseline]
    depends_on:
      database:
        condition: service_healthy

  client-data-init:

== worldserver block ==
  worldserver:
    container_name: blaine-ac-wargoblin-worldserver
    image: blaine-ac-wargoblin-worldserver:34a8bd6655c0
    build:
      <<: *source-build
      target: worldserver
      cache_from:
        - type=local,src=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/wargoblin/buildkit-cache/worldserver
      cache_to:
        - type=local,dest=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/wargoblin/buildkit-cache/worldserver,mode=max
    environment:
      <<: *database-environment
      AC_DATA_DIR: /azerothcore/env/dist/data
      AC_LOGS_DIR: /azerothcore/env/dist/logs
    volumes:
      - ../../runtime/wargoblin/etc:/azerothcore/env/dist/etc
      - ../../runtime/wargoblin/logs:/azerothcore/env/dist/logs
      - ../../runtime/wargoblin/data:/azerothcore/env/dist/data:ro
    networks: [baseline, host-access]
    ports:
      - "127.0.0.1:8087:8085"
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

== top-level networks ==
networks:
  baseline:
    name: blaine-ac-wargoblin-network
    internal: true

  host-access:
    name: blaine-ac-wargoblin-host-access
    driver: bridge
(deck@steamdeck ~)$

## Assistant

Add the shared Vanilla network only. This still does not change database connection values or start anything.

```bash
set -euo pipefail

WG=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/wargoblin/compose.yaml
DOCKER=/home/deck/bin/docker
[[ -x "$DOCKER" ]] || DOCKER=docker

echo "== Verify Vanilla shared network exists =="

"$DOCKER" network inspect \
  blaine-ac-vanilla-wotlk-network \
  >/dev/null

cp -a \
  "$WG" \
  "$WG.before-shared-network-$(date +%Y%m%d-%H%M%S)"

python3 - "$WG" <<'PY'
from pathlib import Path
import sys

path = Path(sys.argv[1])
text = path.read_text(encoding="utf-8")

old_db_import = """    networks: [baseline]
    depends_on:
      database:
        condition: service_healthy
"""

new_db_import = """    networks: [baseline, shared-auth]
    depends_on:
      database:
        condition: service_healthy
"""

if text.count(old_db_import) != 1:
    raise SystemExit(
        "ERROR: expected db-import network block was not found exactly once."
    )

text = text.replace(old_db_import, new_db_import, 1)

old_worldserver = """    networks: [baseline, host-access]
    ports:
      - "127.0.0.1:8087:8085"
"""

new_worldserver = """    networks: [baseline, host-access, shared-auth]
    ports:
      - "127.0.0.1:8087:8085"
"""

if text.count(old_worldserver) != 1:
    raise SystemExit(
        "ERROR: expected worldserver network block was not found exactly once."
    )

text = text.replace(old_worldserver, new_worldserver, 1)

if "\n  shared-auth:\n" in text:
    raise SystemExit("ERROR: shared-auth is already defined.")

text = text.rstrip() + """

  shared-auth:
    external: true
    name: blaine-ac-vanilla-wotlk-network
"""

path.write_text(text, encoding="utf-8")
PY

echo
echo "== Compose syntax =="

"$DOCKER" compose -f "$WG" config --quiet
echo "PASS"

echo
echo "== Resolved networks =="

"$DOCKER" compose -f "$WG" config --networks

echo
echo "== Service network assignments =="

"$DOCKER" compose \
  -f "$WG" \
  config \
  --format json |
python3 -c '
import json
import sys

data = json.load(sys.stdin)

for service_name in ("database", "db-import", "worldserver"):
    networks = data["services"][service_name].get("networks", {})
    print(f"{service_name}: {', '.join(networks)}")

shared = data["networks"]["shared-auth"]

assert shared["external"] is True
assert shared["name"] == "blaine-ac-vanilla-wotlk-network"
assert "shared-auth" in data["services"]["db-import"]["networks"]
assert "shared-auth" in data["services"]["worldserver"]["networks"]
assert "shared-auth" not in data["services"]["database"]["networks"]

print("PASS: shared network assignments are correct.")
'
```

Expected assignments:

```text
database: baseline
db-import: baseline, shared-auth
worldserver: baseline, host-access, shared-auth
PASS: shared network assignments are correct.
```

## User

that crashed the tab

## Assistant

Do **not** rerun it. Check whether the edit completed:

```bash
WG=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/wargoblin/compose.yaml

grep -nE 'networks: \[|shared-auth|blaine-ac-vanilla-wotlk-network' "$WG"
```

Then verify syntax:

```bash
/home/deck/bin/docker compose -f "$WG" config --quiet && echo PASS
```

Paste only those results. We’ll keep every step this small from here forward.

## User

(deck@steamdeck ~)$ WG=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/wargoblin/compose.yaml

grep -nE 'networks: \[|shared-auth|blaine-ac-vanilla-wotlk-network' "$WG"
24:    networks: [baseline]
49:    networks: [baseline, shared-auth]
86:    networks: [baseline, host-access, shared-auth]
109:  shared-auth:
111:    name: blaine-ac-vanilla-wotlk-network
(deck@steamdeck ~)$

## Assistant

The network edit completed correctly:

- `database`: `baseline` only
- `db-import`: `baseline, shared-auth`
- `worldserver`: `baseline, host-access, shared-auth`
- `shared-auth` points to `blaine-ac-vanilla-wotlk-network`

Now run only this syntax check:

```bash
/home/deck/bin/docker compose \
  -f /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/wargoblin/compose.yaml \
  config --quiet && echo PASS
```

No changes are made by that command.

## User

(deck@steamdeck ~)$ /home/deck/bin/docker compose \
  -f /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/wargoblin/compose.yaml \
  config --quiet && echo PASS
PASS
(deck@steamdeck ~)$

## Assistant

PASS. The shared network configuration is valid.

Now change only Wargoblin’s **login/auth database host** to the Vanilla database container. Its world and character connections remain pointed at Wargoblin’s own `database`.

```bash
WG=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/wargoblin/compose.yaml

cp -a "$WG" "$WG.before-login-host-$(date +%Y%m%d-%H%M%S)"

sed -i \
  's#AC_LOGIN_DATABASE_INFO: "database;#AC_LOGIN_DATABASE_INFO: "blaine-ac-vanilla-wotlk-database;#' \
  "$WG"

grep -nE 'AC_(LOGIN|WORLD|CHARACTER)_DATABASE_INFO' "$WG"

/home/deck/bin/docker compose -f "$WG" config --quiet && echo PASS
```

Expected result:

```text
AC_LOGIN_DATABASE_INFO: "blaine-ac-vanilla-wotlk-database;..."
AC_WORLD_DATABASE_INFO: "database;..."
AC_CHARACTER_DATABASE_INFO: "database;..."
PASS
```

Nothing is built or started by this command.

## User

/home/deck/bin/docker compose -f "$WG" config --quiet && echo PASS
12:  AC_LOGIN_DATABASE_INFO: "blaine-ac-vanilla-wotlk-database;3306;root;${MYSQL_ROOT_PASSWORD};acore_auth"
13:  AC_WORLD_DATABASE_INFO: "database;3306;root;${MYSQL_ROOT_PASSWORD};acore_world"
14:  AC_CHARACTER_DATABASE_INFO: "database;3306;root;${MYSQL_ROOT_PASSWORD};acore_characters"
PASS
(deck@steamdeck ~)$

## Assistant

The database routing is now correct:

- Login/auth → Vanilla database
- World → Wargoblin database
- Characters → Wargoblin database

Next, prevent Wargoblin’s importer from modifying the shared authentication schema. It should initialize/update only world and character databases.

```bash
WG=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/wargoblin/compose.yaml

cp -a "$WG" "$WG.before-update-mask-$(date +%Y%m%d-%H%M%S)"

sed -i \
  '/^  db-import:/,/^  client-data-init:/ {
    /^      <<: \*database-environment$/a\      AC_UPDATES_ENABLE_DATABASES: "6"
  }
  /^  worldserver:/,/^networks:/ {
    /^      <<: \*database-environment$/a\      AC_UPDATES_ENABLE_DATABASES: "0"
  }' \
  "$WG"

grep -nE \
  '^  (db-import|worldserver):|AC_UPDATES_ENABLE_DATABASES' \
  "$WG"

/home/deck/bin/docker compose \
  -f "$WG" \
  config --quiet && echo PASS
```

Expected:

```text
db-import:
AC_UPDATES_ENABLE_DATABASES: "6"

worldserver:
AC_UPDATES_ENABLE_DATABASES: "0"

PASS
```

`6` means character and world databases only. `0` prevents the running worldserver from applying database updates after initialization.

## User

32:  db-import:
44:      AC_UPDATES_ENABLE_DATABASES: "6"
69:  worldserver:
81:      AC_UPDATES_ENABLE_DATABASES: "0"
PASS
(deck@steamdeck ~)$

## Assistant

That passed.

Build only the three Wargoblin images that remain in its Compose definition. Output is redirected to a log to prevent another overloaded tab.

```bash
set -euo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
WG="$ROOT/linux/containers/wargoblin"
LOG="$ROOT/linux/builds/wargoblin/wargoblin-build.log"

cd "$WG"

echo "Building Wargoblin from the Vanilla-derived source..."

if /home/deck/bin/docker compose build \
    db-import \
    client-data-init \
    worldserver \
    >"$LOG" 2>&1
then
    echo "WARGOBLIN BUILD: PASS"
else
    echo "WARGOBLIN BUILD: FAIL"
fi

echo
echo "== Last 60 build-log lines =="
tail -n 60 "$LOG"
```

This does not start any containers or modify any databases. Paste the `PASS` or `FAIL` result and the final log lines.

## User

Building Wargoblin from the Vanilla-derived source...
WARGOBLIN BUILD: FAIL

== Last 60 build-log lines ==
 Image blaine-ac-wargoblin-client-data:34a8bd6655c0 Building 
 Image blaine-ac-wargoblin-worldserver:34a8bd6655c0 Building 
 Image blaine-ac-wargoblin-db-import:34a8bd6655c0 Building 
#1 [internal] load local bake definitions
#1 reading from stdin 3.30kB done
#1 DONE 0.0s
Cache export is not supported for the docker driver.

Switch to a different driver, or turn on the containerd image store, and try again.

Learn more at https://docs.docker.com/go/build-cache-backends/

(deck@steamdeck wargoblin)$

## Assistant

The build failed before compilation started. The cause is only the `cache_to` directives: the current Docker builder cannot export local BuildKit caches.

Remove those Wargoblin-only cache export lines:

```bash
WG=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/wargoblin/compose.yaml

cp -a "$WG" "$WG.before-remove-cache-export-$(date +%Y%m%d-%H%M%S)"

sed -i \
  '/^[[:space:]]*cache_to:[[:space:]]*$/,+1d' \
  "$WG"

echo "== Remaining cache directives =="
grep -nE 'cache_from:|cache_to:|type=local' "$WG" || true

/home/deck/bin/docker compose -f "$WG" config --quiet && echo PASS
```

Expected:

- `cache_from` lines may remain.
- No `cache_to` lines should remain.
- Final result should be `PASS`.

Nothing was built, started, or written to a database during the failed attempt.

## User

== Remaining cache directives ==
38:      cache_from:
39:        - type=local,src=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/wargoblin/buildkit-cache/db-import
59:      cache_from:
60:        - type=local,src=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/wargoblin/buildkit-cache/client-data
71:      cache_from:
72:        - type=local,src=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/wargoblin/buildkit-cache/worldserver
PASS
(deck@steamdeck wargoblin)$

## Assistant

The Compose file is valid and the unsupported cache exports are gone.

Rerun the build:

```bash
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
WG="$ROOT/linux/containers/wargoblin"
LOG="$ROOT/linux/builds/wargoblin/wargoblin-build.log"

cd "$WG"

/home/deck/bin/docker compose build \
  db-import \
  client-data-init \
  worldserver \
  >"$LOG" 2>&1

STATUS=$?

if [[ $STATUS -eq 0 ]]; then
  echo "WARGOBLIN BUILD: PASS"
else
  echo "WARGOBLIN BUILD: FAIL ($STATUS)"
fi

tail -n 40 "$LOG"
```

This only builds the Wargoblin images. It does not start containers or modify databases.

## User

that is running. I imagine this is just spinning up a server called Wargoblin, but it's just vanilla since we don't actually have the woragoblin mod downloaded (which I don't have the bandwidth to do anyway, right now) is that right?

## Assistant

Correct, with one important distinction: **it is building the Wargoblin server images, not starting the server yet.**

At this stage, Wargoblin is:

- Named **Wargoblin**
- Realm ID `3`
- Published on port `8087`
- Using the shared Vanilla authentication database
- Intended to have its own world and character databases
- Otherwise functionally **identical to Vanilla WotLK**

No Wargoblin gameplay mod has been downloaded or installed. The source tree currently matches Vanilla exactly, so once initialized and started, it will behave like a separate Vanilla realm called Wargoblin.

Later, when bandwidth is available, we can:

1. Download the actual Wargoblin module or patch.
2. Add it only to the Wargoblin source tree.
3. Apply any required SQL and client-file changes.
4. Rebuild only the Wargoblin images.

Vanilla and Faction Free would remain unchanged.

## User

WARGOBLIN BUILD: PASS
#37 CACHED

#38 [db-import build 4/8] COPY deps /azerothcore/deps
#38 CACHED

#39 [db-import runtime 2/4] COPY --from=build /azerothcore/env/dist/etc/ /azerothcore/env/ref/etc
#39 CACHED

#40 [db-import build 5/8] COPY src /azerothcore/src
#40 CACHED

#41 [db-import build 6/8] COPY modules /azerothcore/modules
#41 CACHED

#8 [db-import skeleton 3/4] RUN apt-get update                                                           && apt-get install -y --no-install-recommends tzdata ca-certificates     && ln -snf "/usr/share/zoneinfo/Etc/UTC" /etc/localtime                      && echo "Etc/UTC" > /etc/timezone                                              && dpkg-reconfigure --frontend noninteractive tzdata                     && rm -rf /var/lib/apt/lists/*
#8 CACHED

#19 [db-import runtime 1/4] RUN apt-get update     && apt-get install -y --no-install-recommends       libmysqlclient21 libreadline8 libicu74 libncurses5-dev       gettext-base default-mysql-client       adduser     && rm -rf /var/lib/apt/lists/*
#19 CACHED

#42 [db-import build 7/8] WORKDIR /azerothcore/build
#42 CACHED

#16 [db-import build 1/8] RUN apt-get update                                                         && apt-get install -y --no-install-recommends                                 build-essential ccache libtool cmake-data make cmake clang            git lsb-base curl unzip default-mysql-client openssl                          default-libmysqlclient-dev libboost-all-dev libssl-dev libmysql++-dev         libreadline-dev zlib1g-dev libbz2-dev libncurses5-dev liblzma-dev      && rm -rf /var/lib/apt/lists/*
#16 CACHED

#43 [db-import db-import 3/3] COPY --chown=acore:acore     --from=build      /azerothcore/env/dist/bin/dbimport /azerothcore/env/dist/bin/dbimport
#43 CACHED

#44 [db-import] exporting to image
#44 exporting layers done
#44 writing image sha256:99f1f754cebd57925921420c5a5a322e192a5e7da44dfea085e32e8204c9c285 done
#44 naming to docker.io/library/blaine-ac-wargoblin-db-import:34a8bd6655c0 done
#44 DONE 0.0s

#45 [db-import] resolving provenance for metadata file
#45 DONE 0.0s
 Image blaine-ac-wargoblin-client-data:34a8bd6655c0 Built 
 Image blaine-ac-wargoblin-worldserver:34a8bd6655c0 Built 
 Image blaine-ac-wargoblin-db-import:34a8bd6655c0 Built 
(deck@steamdeck wargoblin)$

## Assistant

The Wargoblin images built successfully from the Vanilla-derived source.

Next, start **only the new Wargoblin MySQL container**. This will not start a worldserver or authserver and will not modify Vanilla or Faction Free.

```bash
WG=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/wargoblin/compose.yaml

/home/deck/bin/docker compose -f "$WG" up -d database

/home/deck/bin/docker compose -f "$WG" ps
```

Expected result: `blaine-ac-wargoblin-database` should show `Up` and eventually `healthy`. Paste that output before we run the Wargoblin database importer.

## User

(deck@steamdeck wargoblin)$ WG=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/wargoblin/compose.yaml

/home/deck/bin/docker compose -f "$WG" up -d database

/home/deck/bin/docker compose -f "$WG" ps
[+] up 2/2
 ✔ Network blaine-ac-wargoblin-network    Created                                                                                                       0.1s
 ✔ Container blaine-ac-wargoblin-database Started                                                                                                       0.3s
NAME                           IMAGE       COMMAND                  SERVICE    CREATED                  STATUS                                     PORTS
blaine-ac-wargoblin-database   mysql:8.4   "docker-entrypoint.s…"   database   Less than a second ago   Up Less than a second (health: starting)   3306/tcp, 33060/tcp
(deck@steamdeck wargoblin)$

## Assistant

The Wargoblin database container started correctly. Its health check is still initializing.

Run this small command to confirm it becomes healthy:

```bash
/home/deck/bin/docker inspect \
  --format '{{.State.Health.Status}}' \
  blaine-ac-wargoblin-database
```

When the result is:

```text
healthy
```

run the database importer with output redirected to a log:

```bash
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
WG="$ROOT/linux/containers/wargoblin/compose.yaml"
LOG="$ROOT/linux/builds/wargoblin/wargoblin-db-import.log"

/home/deck/bin/docker compose -f "$WG" up \
  --no-build \
  --abort-on-container-exit \
  --exit-code-from db-import \
  db-import >"$LOG" 2>&1

STATUS=$?

echo "DB IMPORT EXIT: $STATUS"
tail -n 40 "$LOG"
```

This importer is configured with database mask `6`, so it initializes only Wargoblin’s independent:

- `acore_world`
- `acore_characters`

It connects to Vanilla’s `acore_auth`, but it is not authorized to update that shared authentication database.

## User

DB IMPORT EXIT: 0
blaine-ac-wargoblin-db-import  | Opening DatabasePool 'acore_characters'. Asynchronous connections: 1, synchronous connections: 1.
blaine-ac-wargoblin-db-import  | MySQL client library: 8.0.46
blaine-ac-wargoblin-db-import  | MySQL server ver: 8.4.10 
blaine-ac-wargoblin-db-import  | Connected to MySQL database at database
blaine-ac-wargoblin-db-import  | MySQL client library: 8.0.46
blaine-ac-wargoblin-db-import  | MySQL server ver: 8.4.10 
blaine-ac-wargoblin-db-import  | Connected to MySQL database at database
blaine-ac-wargoblin-db-import  | DatabasePool 'acore_characters' opened successfully. 2 total connections running.
blaine-ac-wargoblin-db-import  |  
blaine-ac-wargoblin-db-import  | Opening DatabasePool 'acore_world'. Asynchronous connections: 1, synchronous connections: 1.
blaine-ac-wargoblin-db-import  | MySQL client library: 8.0.46
blaine-ac-wargoblin-db-import  | MySQL server ver: 8.4.10 
blaine-ac-wargoblin-db-import  | Connected to MySQL database at database
blaine-ac-wargoblin-db-import  | MySQL client library: 8.0.46
blaine-ac-wargoblin-db-import  | MySQL server ver: 8.4.10 
blaine-ac-wargoblin-db-import  | Connected to MySQL database at database
blaine-ac-wargoblin-db-import  | DatabasePool 'acore_world' opened successfully. 2 total connections running.
blaine-ac-wargoblin-db-import  |  
blaine-ac-wargoblin-db-import  | Updating Character database...
blaine-ac-wargoblin-db-import  | >> Character database is up-to-date! Containing 18 new and 3 archived updates.
blaine-ac-wargoblin-db-import  |  
blaine-ac-wargoblin-db-import  | Updating World database...
blaine-ac-wargoblin-db-import  | >> World database is up-to-date! Containing 1373 new and 1387 archived updates.
blaine-ac-wargoblin-db-import  |  
blaine-ac-wargoblin-db-import  | Started database connection pool.
blaine-ac-wargoblin-db-import  | Halting process...
blaine-ac-wargoblin-db-import  | Closing down DatabasePool 'acore_characters'. Waiting for 0 queries to finish...
blaine-ac-wargoblin-db-import  | Asynchronous connections on DatabasePool 'acore_characters' terminated. Proceeding with synchronous connections.
blaine-ac-wargoblin-db-import  | All connections on DatabasePool 'acore_characters' closed.
blaine-ac-wargoblin-db-import  | Closing down DatabasePool 'acore_world'. Waiting for 0 queries to finish...
blaine-ac-wargoblin-db-import  | Asynchronous connections on DatabasePool 'acore_world' terminated. Proceeding with synchronous connections.
blaine-ac-wargoblin-db-import  | All connections on DatabasePool 'acore_world' closed.
blaine-ac-wargoblin-db-import  | Closing down DatabasePool 'acore_auth'. Waiting for 0 queries to finish...
blaine-ac-wargoblin-db-import  | Asynchronous connections on DatabasePool 'acore_auth' terminated. Proceeding with synchronous connections.
blaine-ac-wargoblin-db-import  | All connections on DatabasePool 'acore_auth' closed.
blaine-ac-wargoblin-db-import  | 
blaine-ac-wargoblin-db-import exited with code 0
 Compose Stopping Aborting on container exit...
 Container blaine-ac-wargoblin-db-import Stopping 
 Container blaine-ac-wargoblin-db-import Stopped 
(deck@steamdeck wargoblin)$

## Assistant

The database import passed cleanly. Wargoblin’s independent world and character schemas are initialized, while the shared authentication database was only connected—not updated.

Before registering realm ID `3`, verify the new databases and confirm the character database starts empty:

```bash
echo "== Wargoblin database state =="

/home/deck/bin/docker exec \
  blaine-ac-wargoblin-database \
  sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
    SELECT '\''world tables'\'', COUNT(*)
    FROM information_schema.tables
    WHERE table_schema = '\''acore_world'\'';

    SELECT '\''character tables'\'', COUNT(*)
    FROM information_schema.tables
    WHERE table_schema = '\''acore_characters'\'';

    SELECT '\''characters'\'', COUNT(*)
    FROM acore_characters.characters;
  "'

echo
echo "== Shared realm rows =="

/home/deck/bin/docker exec \
  blaine-ac-vanilla-wotlk-database \
  sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
    SELECT id, name, address, port, gamebuild
    FROM acore_auth.realmlist
    ORDER BY id;
  "'
```

Expected:

- World and character table counts greater than zero.
- Wargoblin character count `0`.
- Shared realm list still contains only Vanilla and Faction Free.

## User

that crashed the tab

## Assistant

Do not rerun the longer command. It was read-only, so the crash did not alter anything.

Run only this first:

```bash
/home/deck/bin/docker exec blaine-ac-wargoblin-database \
sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
SELECT COUNT(*) FROM acore_characters.characters;
"'
```

Expected result:

```text
0
```

Paste that single number.

## User

(deck@steamdeck ~)$ /home/deck/bin/docker exec blaine-ac-wargoblin-database \
sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
SELECT COUNT(*) FROM acore_characters.characters;
"'
mysql: [Warning] Using a password on the command line interface can be insecure.
ERROR 1049 (42000) at line 2: Unknown database 'acore_characters'
(1)(deck@steamdeck ~)$

## Assistant

That exposes the real problem: `db-import` resolved the ambiguous hostname `database` to the **Vanilla database** through the shared network, instead of Wargoblin’s database.

So the importer reported success, but Wargoblin’s MySQL container never received `acore_world` or `acore_characters`. My network design created that hostname collision.

Nothing indicates player data was deleted; the importer reported the existing databases were already up to date. But we must correct the routing before continuing.

First, confirm exactly what exists in the Wargoblin database container:

```bash
/home/deck/bin/docker exec \
  blaine-ac-wargoblin-database \
  sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "SHOW DATABASES;"'
```

It will probably show only:

```text
information_schema
mysql
performance_schema
sys
```

Paste that output. Then we will replace all three database hostnames with explicit container names:

- Auth: `blaine-ac-vanilla-wotlk-database`
- World: `blaine-ac-wargoblin-database`
- Characters: `blaine-ac-wargoblin-database`

That removes the Docker DNS ambiguity entirely.

## User

mysql: [Warning] Using a password on the command line interface can be insecure.
information_schema
mysql
performance_schema
sys
(deck@steamdeck ~)$

## Assistant

Confirmed: the Wargoblin MySQL container is clean and currently contains only MySQL system databases. The previous importer connected to Vanilla because both networks exposed the hostname `database`.

Fix the two remaining hostnames explicitly:

```bash
WG=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/wargoblin/compose.yaml

cp -a "$WG" "$WG.before-explicit-db-hosts-$(date +%Y%m%d-%H%M%S)"

sed -i \
  -e 's#AC_WORLD_DATABASE_INFO: "database;#AC_WORLD_DATABASE_INFO: "blaine-ac-wargoblin-database;#' \
  -e 's#AC_CHARACTER_DATABASE_INFO: "database;#AC_CHARACTER_DATABASE_INFO: "blaine-ac-wargoblin-database;#' \
  "$WG"

grep -nE 'AC_(LOGIN|WORLD|CHARACTER)_DATABASE_INFO' "$WG"

/home/deck/bin/docker compose -f "$WG" config --quiet && echo PASS
```

Expected routing:

```text
LOGIN     → blaine-ac-vanilla-wotlk-database
WORLD     → blaine-ac-wargoblin-database
CHARACTER → blaine-ac-wargoblin-database
PASS
```

This only edits and validates Wargoblin’s Compose file. It does not start the importer or modify a database.

## User

12:  AC_LOGIN_DATABASE_INFO: "blaine-ac-vanilla-wotlk-database;3306;root;${MYSQL_ROOT_PASSWORD};acore_auth"
13:  AC_WORLD_DATABASE_INFO: "blaine-ac-wargoblin-database;3306;root;${MYSQL_ROOT_PASSWORD};acore_world"
14:  AC_CHARACTER_DATABASE_INFO: "blaine-ac-wargoblin-database;3306;root;${MYSQL_ROOT_PASSWORD};acore_characters"
PASS
(deck@steamdeck ~)$

## Assistant

The routing is now explicit and correct. Rerun the importer so it initializes Wargoblin’s own databases:

```bash
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
WG="$ROOT/linux/containers/wargoblin/compose.yaml"
LOG="$ROOT/linux/builds/wargoblin/wargoblin-db-import-2.log"

/home/deck/bin/docker compose -f "$WG" up \
  --no-build \
  --abort-on-container-exit \
  --exit-code-from db-import \
  db-import >"$LOG" 2>&1

echo "DB IMPORT EXIT: $?"
tail -n 30 "$LOG"
```

Expected log routing:

```text
acore_auth       → blaine-ac-vanilla-wotlk-database
acore_world      → blaine-ac-wargoblin-database
acore_characters → blaine-ac-wargoblin-database
```

The update mask remains `6`, so the importer will not alter the shared authentication schema.

## User

that is running. how close are we with this clone. it seems like we took the scenic route on this one

## Assistant

Yes. We took the scenic route because I introduced two avoidable problems:

- I initially contaminated the clone with Faction Free deployment files.
- I then created a Docker DNS collision by leaving the hostname as `database` on two networks.

Those are now corrected.

We are roughly **85–90% finished** with the Vanilla-only Wargoblin clone.

What is already complete:

- Clean Vanilla-only source clone
- Clean Vanilla-only container/runtime clone
- Realm ID `3`
- External world port `8087`
- Shared Vanilla authentication design
- Wargoblin authserver removed
- Wargoblin images built successfully
- Independent Wargoblin MySQL container running
- Explicit database routing corrected
- Importer currently initializing Wargoblin’s own world and character databases

After the importer finishes, the remaining work is small:

1. Verify `acore_world` and `acore_characters` now exist in the Wargoblin database.
2. Confirm Wargoblin starts with zero player characters.
3. Add realm row `3`, named `Wargoblin`, to Vanilla’s shared `acore_auth.realmlist`.
4. Start Wargoblin’s client-data initializer and worldserver.
5. Verify port `8087`, Realm ID `3`, and clean startup logs.
6. Confirm Vanilla, Faction Free, and Wargoblin all appear through the same login server.
7. Log into Wargoblin and verify it behaves as a separate Vanilla realm.

Assuming this importer exits successfully and the worldserver does not expose a configuration problem, we are probably only a few commands from a working clone.

## User

ok, well, I was hoping that we could get this resolved because I wanted to do it again, but not in a fucked up way, so that we can create one more clone of the vanilla server to make another modded server. then the next time I have fast internet, we can update the last two servers with the appropriate mods

## Assistant

That is the correct next move.

Once Wargoblin finishes, we will:

1. Verify its independent databases.
2. Register realm ID `3`.
3. Start and test Wargoblin.
4. Capture the **working Vanilla-to-derived-realm procedure** as a repeatable clone process.
5. Clone Vanilla again for the fourth realm using only a few variables:
   - realm name
   - directory slug
   - Realm ID `4`
   - host port `8088`
6. Initialize its independent world and character databases.
7. Register and test it through the shared Vanilla authserver.

The next clone will use:

- **Vanilla source only**
- **Vanilla Compose only**
- **Vanilla runtime only**
- Explicit database container names from the beginning
- No cloned authserver
- Shared Vanilla auth network
- Independent world and character databases
- No Faction Free or Wargoblin files whatsoever

Both new realms can operate as plain Vanilla placeholders now. When fast internet is available, we install each realm’s intended module into its own source tree and rebuild only that realm.

After the current importer completes, we should finish Wargoblin before beginning realm four so the procedure is based on a fully validated result rather than another partially tested clone.

## User

DB IMPORT EXIT: 0
blaine-ac-wargoblin-db-import  | >> Applying update "2026_07_06_00.sql" '8177A68'...
blaine-ac-wargoblin-db-import  | >> Applying update "2026_07_11_00.sql" 'B749121'...
blaine-ac-wargoblin-db-import  | >> Applying update "2026_07_12_00.sql" '78B3A04'...
blaine-ac-wargoblin-db-import  | >> Applying update "2026_07_12_01.sql" 'BE1639B'...
blaine-ac-wargoblin-db-import  | >> Applying update "2026_07_12_02.sql" '9CD7E81'...
blaine-ac-wargoblin-db-import  | >> Applying update "2026_07_13_00.sql" '3F2B0E1'...
blaine-ac-wargoblin-db-import  | >> Applying update "2026_07_14_00.sql" '46AD7A7'...
blaine-ac-wargoblin-db-import  | >> Applying update "2026_07_14_01.sql" '212CA5E'...
blaine-ac-wargoblin-db-import  | >> Applying update "2026_07_14_02.sql" '311C401'...
blaine-ac-wargoblin-db-import  | >> Applying update "2026_07_14_03.sql" '78F41E0'...
blaine-ac-wargoblin-db-import  | >> Applying update "2026_07_15_00.sql" '6BCF495'...
blaine-ac-wargoblin-db-import  | >> Applied 86 queries. Containing 1287 new and 1384 archived updates.
blaine-ac-wargoblin-db-import  |  
blaine-ac-wargoblin-db-import  | Started database connection pool.
blaine-ac-wargoblin-db-import  | Halting process...
blaine-ac-wargoblin-db-import  | Closing down DatabasePool 'acore_characters'. Waiting for 0 queries to finish...
blaine-ac-wargoblin-db-import  | Asynchronous connections on DatabasePool 'acore_characters' terminated. Proceeding with synchronous connections.
blaine-ac-wargoblin-db-import  | All connections on DatabasePool 'acore_characters' closed.
blaine-ac-wargoblin-db-import  | Closing down DatabasePool 'acore_world'. Waiting for 0 queries to finish...
blaine-ac-wargoblin-db-import  | Asynchronous connections on DatabasePool 'acore_world' terminated. Proceeding with synchronous connections.
blaine-ac-wargoblin-db-import  | All connections on DatabasePool 'acore_world' closed.
blaine-ac-wargoblin-db-import  | Closing down DatabasePool 'acore_auth'. Waiting for 0 queries to finish...
blaine-ac-wargoblin-db-import  | Asynchronous connections on DatabasePool 'acore_auth' terminated. Proceeding with synchronous connections.
blaine-ac-wargoblin-db-import  | All connections on DatabasePool 'acore_auth' closed.
blaine-ac-wargoblin-db-import  | 
blaine-ac-wargoblin-db-import  | 
blaine-ac-wargoblin-db-import exited with code 0
 Compose Stopping Aborting on container exit...
 Container blaine-ac-wargoblin-db-import Stopping 
 Container blaine-ac-wargoblin-db-import Stopped 
(deck@steamdeck ~)$

## Assistant

Good. That was the **correct import** into Wargoblin’s own database container. Exit code `0`, and it applied the current Vanilla database updates.

Now verify the databases exist and the character realm is empty:

```bash
/home/deck/bin/docker exec blaine-ac-wargoblin-database \
sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
SELECT '\''world tables'\'', COUNT(*)
FROM information_schema.tables
WHERE table_schema = '\''acore_world'\'';

SELECT '\''character tables'\'', COUNT(*)
FROM information_schema.tables
WHERE table_schema = '\''acore_characters'\'';

SELECT '\''characters'\'', COUNT(*)
FROM acore_characters.characters;
"'
```

Expected:

```text
world tables       [large number]
character tables   [large number]
characters         0
```

After that, we add the single `Wargoblin` realm row to the shared Vanilla authentication database.

## User

mysql: [Warning] Using a password on the command line interface can be insecure.
world tables    312
character tables        108
characters      0
(deck@steamdeck ~)$

## Assistant

Perfect. Wargoblin now has:

- `312` world tables
- `108` character tables
- `0` characters

Register realm ID `3` in the shared Vanilla authentication database:

```bash
/home/deck/bin/docker exec blaine-ac-vanilla-wotlk-database \
sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "
INSERT INTO acore_auth.realmlist
(
  id,
  name,
  address,
  localAddress,
  localSubnetMask,
  port,
  icon,
  flag,
  timezone,
  allowedSecurityLevel,
  population,
  gamebuild
)
VALUES
(
  3,
  '\''Wargoblin'\'',
  '\''127.0.0.1'\'',
  '\''127.0.0.1'\'',
  '\''255.255.255.0'\'',
  8087,
  1,
  0,
  1,
  0,
  0,
  12340
);
"'
```

Then verify all three realm rows:

```bash
/home/deck/bin/docker exec blaine-ac-vanilla-wotlk-database \
sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
SELECT id, name, address, port, gamebuild
FROM acore_auth.realmlist
ORDER BY id;
"'
```

Expected:

```text
1  Vanilla WotLK  127.0.0.1  8085  12340
2  Faction Free   127.0.0.1  8086  12340
3  Wargoblin      127.0.0.1  8087  12340
```

## User

mysql: [Warning] Using a password on the command line interface can be insecure.
1       Vanilla WotLK   127.0.0.1       8085    12340
2       Faction Free    127.0.0.1       8086    12340
3       Wargoblin       127.0.0.1       8087    12340
(deck@steamdeck ~)$

## Assistant

Realm registration is correct. Wargoblin is now visible to the shared authentication database as realm `3` on port `8087`.

Start only Wargoblin’s remaining runtime services:

```bash
WG=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/wargoblin/compose.yaml

/home/deck/bin/docker compose -f "$WG" up -d --no-build worldserver

/home/deck/bin/docker compose -f "$WG" ps
```

This will:

- Keep the existing Wargoblin database running.
- Run the one-time client-data initializer if needed.
- Confirm the database importer has completed.
- Start the Wargoblin worldserver.
- Not start a Wargoblin authserver.
- Not modify Vanilla or Faction Free.

Paste the status output.

## User

[+] up 5/5
 ✔ Network blaine-ac-wargoblin-host-access        Created                                                                                               0.1s
 ✔ Container blaine-ac-wargoblin-database         Healthy                                                                                               1.3s
 ✔ Container blaine-ac-wargoblin-client-data-init Exited                                                                                                1.3s
 ✔ Container blaine-ac-wargoblin-worldserver      Started                                                                                               2.1s
 ✔ Container blaine-ac-wargoblin-db-import        Exited                                                                                                1.3s
NAME                              IMAGE                                          COMMAND                  SERVICE       CREATED          STATUS                    PORTS
blaine-ac-wargoblin-database      mysql:8.4                                      "docker-entrypoint.s…"   database      11 minutes ago   Up 11 minutes (healthy)   3306/tcp, 33060/tcp
blaine-ac-wargoblin-worldserver   blaine-ac-wargoblin-worldserver:34a8bd6655c0   "/usr/bin/env bash /…"   worldserver   2 seconds ago    Up Less than a second     127.0.0.1:8087->8085/tcp
(deck@steamdeck ~)$

## User

?

## Assistant

Wargoblin is running.

The status is correct:

- Database: **healthy**
- Client data initializer: **completed and exited normally**
- Database importer: **completed and exited normally**
- Worldserver: **running**
- Host port: `127.0.0.1:8087`
- No separate Wargoblin authserver was started

Now verify the worldserver completed startup:

```bash
/home/deck/bin/docker logs --tail 60 blaine-ac-wargoblin-worldserver 2>&1
```

We are looking for normal final startup lines such as map initialization and the worldserver becoming ready, with no database or Realm ID errors. Paste that output.

## User

Player::DeleteOldChars: Deleting all characters which have been deleted 30 days before...
 
Initializing Opcodes...
Loading Arena Season Rewards...
>> Loaded 39 arena season rewards in 6 ms
 
Loading Active Arena Season...
Arena Season 8 loaded...
 
Starting Battleground System
>> Loaded 13 battlegrounds in 2 ms
 
Starting Outdoor PvP System
>> Loaded 7 outdoor PvP definitions in 1 ms
 
Starting Battlefield System
Battlefield: Wintergrasp successfully initiated.
 
Loading Transports...
>> Spawned 20 continent motion transports in 659 ms
Loading Warden Checks...
>> Loaded 793 warden checks.
 
Loading Warden Action Overrides...
>> Loaded 1 warden action overrides.
 
Deleting Expired Bans...
Calculate Next Daily Quest Reset Time...
Calculate Next Weekly Quest Reset Time...
Calculate Next Monthly Quest Reset Time...
Calculate Random Battleground Reset Time...
Calculate Deletion Of Old Calendar Events Time...
Calculate Guild Cap Reset Time...
 
Load Petitions...
>> Loaded 0 Petitions!
 
Load Petition Signs...
>> Loaded 0 Petition signs!
 
Load Stored Loot Items...
>> Loaded 0 stored items!
 
Load Channel Rights...
>> Loaded 0 Channel Rights!
 
Load Channels...
>> Loaded 0 channels. DB table `channels` is empty.
Loading AntiDos opcode policies
>> Loaded 102 AntiDos Opcode Policies in 2 ms
 
 
WORLD: World Initialized In 0 Minutes 11 Seconds
 
AzerothCore rev. 34a8bd6655c0+ 2026-07-15 00:13:13 -0300 (HEAD branch) (Unix, RelWithDebInfo, Static) (worldserver-daemon) ready...
AuctionHouseBot: (Re)populating item candidate lists ...
Monthly quests reset for all characters.
Calendar deletion of old events.
Guild Daily Cap reset.
AC> > Config: Found config value 'LogsDir' from environment variable 'AC_LOGS_DIR'.
(deck@steamdeck ~)$

## Assistant

Wargoblin is fully operational.

The log confirms:

- World initialized successfully in 11 seconds.
- Worldserver reached `ready`.
- Realm ID and database routing produced no errors.
- AHBot loaded and began repopulating.
- Wargoblin is running independently on `127.0.0.1:8087`.
- Vanilla’s shared authserver remains authoritative.
- Wargoblin has its own empty character database and its own Vanilla world database.

The only remaining validation is inside the client:

1. Log in through the normal shared login.
2. Confirm the realm list shows:
   - Vanilla WotLK
   - Faction Free
   - Wargoblin
3. Select Wargoblin.
4. Confirm its character list is empty.
5. Create a temporary character and enter the world.

Once that passes, this clone is complete. We can then turn the corrected process into a compact reusable Vanilla-cloning script for realm ID `4` and port `8088`, avoiding the errors and unnecessary detours from this attempt.

## User

[Image attachment]

it works

## Assistant

Confirmed. The screenshot shows all three realms through the shared authserver:

- Vanilla WotLK
- Faction Free
- Wargoblin

Wargoblin is reachable, selected, and has its own character data. The clone is complete.

Next, we should turn the corrected process into a compact reusable Vanilla-clone script, then use it for realm ID `4` on port `8088` without repeating the detours.

## User

do it

## Assistant

Done. I created and syntax-validated the reusable end-to-end clone script:

[Download `clone-vanilla-realm.sh`](sandbox:/mnt/data/clone-vanilla-realm.sh)

SHA-256:

```text
30d68befdb0d3fdfd4da33f106546adc9d509f6d91945080ba3b0002ce13722d
```

It now handles the corrected process automatically:

- Uses **only Vanilla** as the source for source code, Compose, and runtime.
- Never references Faction Free, Wargoblin, or another derived realm.
- Removes the cloned authserver.
- Uses the existing Vanilla authserver and `acore_auth`.
- Uses explicit database container names, avoiding the Docker `database` hostname collision.
- Creates independent world and character databases.
- Removes unsupported `cache_to` directives.
- Builds with heavy output redirected to logs.
- Initializes and verifies empty character data.
- Backs up `acore_auth` before registering the realm.
- Registers the new realm transactionally.
- Starts the worldserver and waits for the `ready` state.
- Refuses to overwrite existing paths, containers, realm IDs, names, or ports.

This preserves the shared-auth/no-second-authserver architecture and verifies persistent changes before proceeding. fileciteturn4file0

Realm ID `4` and port `8088` are fixed. **What should the fourth realm be called?** I’ll derive the technical slug from the name.

## User

I downloaded that, I'm not sure how to use it. but I actually want to do 2 clones. one for a server with the ARAC (all races all classes) mod. and that is the last of the official released mods I'm concerned about, then I want one other clone for my "Ultimate" mod that consists of all the previous mods. so it will be one server that combines: arac, faction free, and wargoblin all in ONE. THAT is when I'll need codex to look over all the current configurations that exist to create one Ultimate mod

## Assistant

Yes. The final realm plan is:

| Realm ID | Realm | Port | Current state | Later purpose |
|---:|---|---:|---|---|
| 1 | Vanilla WotLK | 8085 | Working | Canonical parent |
| 2 | Faction Free | 8086 | Working | Faction Free |
| 3 | Wargoblin | 8087 | Working | Wargoblin mod later |
| 4 | ARAC | 8088 | Create now as Vanilla | All Races All Classes later |
| 5 | Ultimate | 8089 | Create now as Vanilla | ARAC + Faction Free + Wargoblin |

## Install the downloaded script

Run this first. It finds the most recently downloaded copy and installs it into the authoritative AzerothCore project:

```bash
set -euo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

SRC="$(
  find "$HOME/Downloads" \
    -maxdepth 1 \
    -type f \
    -name 'clone-vanilla-realm*.sh' \
    -printf '%T@ %p\n' \
  | sort -nr \
  | head -1 \
  | cut -d' ' -f2-
)"

[[ -n "$SRC" && -f "$SRC" ]] || {
  echo "ERROR: clone script not found in $HOME/Downloads"
  exit 1
}

install -Dm700 \
  "$SRC" \
  "$ROOT/linux/tools/clone-vanilla-realm.sh"

bash -n "$ROOT/linux/tools/clone-vanilla-realm.sh"

echo "SCRIPT INSTALL: PASS"
echo "Installed at:"
echo "  $ROOT/linux/tools/clone-vanilla-realm.sh"
```

## Create ARAC first

Run only this clone first:

```bash
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/clone-vanilla-realm.sh \
  "ARAC" \
  arac \
  4 \
  8088
```

The script performs the complete corrected process:

- Clones only Vanilla.
- Creates independent world and character databases.
- Uses the existing shared Vanilla authserver.
- Registers realm ID `4`.
- Builds and starts ARAC.
- Waits for the worldserver to report ready.
- Redirects large build/import output into log files.

Do not run the Ultimate clone simultaneously. Once ARAC finishes and appears in the client, the second invocation will be:

```bash
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/clone-vanilla-realm.sh \
  "Ultimate" \
  ultimate \
  5 \
  8089
```

## Ultimate integration later

Ultimate will remain a clean Vanilla placeholder for now. It will **not** be cloned from Faction Free, Wargoblin, or ARAC.

When the modules are available, Codex should compare each derived implementation against Vanilla:

- Vanilla → Faction Free source and configuration differences
- Vanilla → Wargoblin module, patches, SQL, DBC, and client changes
- Vanilla → ARAC module, SQL, configuration, and client requirements
- Conflicting C++ hooks
- Overlapping SQL table changes
- Module configuration interactions
- Race/class validation logic
- Faction and reputation behavior
- DBC/client patch collisions
- Build and initialization order

Codex should then implement those capabilities deliberately inside the Vanilla-derived `ultimate` source tree. It should not copy one modified realm over another or blindly combine their folders.

## User

Installed at:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/clone-vanilla-realm.sh
(deck@steamdeck ~)$

## Assistant

Good. The script is installed and ready.

Create the ARAC placeholder realm now:

```bash
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/clone-vanilla-realm.sh \
  "ARAC" \
  arac \
  4 \
  8088
```

This should perform the entire corrected clone process:

- Clone only Vanilla
- Build ARAC images
- Create independent world and character databases
- Connect to the shared Vanilla authentication database
- Register realm ID `4`
- Start ARAC on `127.0.0.1:8088`
- Wait for the worldserver to reach ready state

The large build and import output will be written under:

```text
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/arac/logs/
```

Paste the terminal output when it finishes or stops on an error.

## User

that crashed the tab

## Assistant

Do not rerun it. The clone process may still be running even though the ChatGPT tab crashed.

Run only this read-only check:

```bash
pgrep -af 'clone-vanilla-realm.sh.*ARAC|docker compose.*arac' \
  || echo "No ARAC clone process is running."
```

Paste that result.

## User

(deck@steamdeck ~)$ pgrep -af 'clone-vanilla-realm.sh.*ARAC|docker compose.*arac' \
  || echo "No ARAC clone process is running."
No ARAC clone process is running.
(deck@steamdeck ~)$

## Assistant

The script stopped rather than continuing in the background. Do not rerun it yet.

Run this short checkpoint to identify where it stopped:

```bash
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

echo "== ARAC paths =="
for p in \
  "$ROOT/repositories/derived/azerothcore-wotlk-arac" \
  "$ROOT/linux/containers/arac" \
  "$ROOT/linux/runtime/arac" \
  "$ROOT/linux/databases/arac" \
  "$ROOT/linux/builds/arac"
do
  [[ -e "$p" ]] && echo "EXISTS: $p" || echo "MISSING: $p"
done

echo
echo "== ARAC containers =="
/home/deck/bin/docker ps -a \
  --filter 'name=blaine-ac-arac' \
  --format 'table {{.Names}}\t{{.Status}}\t{{.Image}}'

echo
echo "== Latest ARAC log output =="
find "$ROOT/linux/builds/arac/logs" \
  -maxdepth 1 -type f -printf '%T@ %p\n' 2>/dev/null \
  | sort -nr | head -1 | cut -d' ' -f2- \
  | xargs -r tail -n 30

echo
echo "== Realm ID 4 =="
/home/deck/bin/docker exec blaine-ac-vanilla-wotlk-database \
  sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
    SELECT id,name,port
    FROM acore_auth.realmlist
    WHERE id=4 OR name='\''ARAC'\'' OR port=8088;
  "' 2>/dev/null
```

Paste that output. It will show whether the script stopped during cloning, build, database initialization, registration, or startup.

## User

== ARAC paths ==
MISSING: /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-arac
MISSING: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/arac
MISSING: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/arac
MISSING: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/arac
MISSING: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/arac

== ARAC containers ==
NAMES     STATUS    IMAGE

== Latest ARAC log output ==

== Realm ID 4 ==
(deck@steamdeck ~)$

## Assistant

The checkpoint confirms the ARAC script never made any changes. There is nothing to clean up or recover.

Start it detached from the terminal so a tab or terminal closure cannot kill it:

```bash
LOG=/tmp/arac-clone.log

nohup /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/clone-vanilla-realm.sh \
  "ARAC" arac 4 8088 \
  >"$LOG" 2>&1 &

echo "PID: $!"
echo "LOG: $LOG"
```

Then check its progress with:

```bash
tail -n 30 /tmp/arac-clone.log
```

The clone will continue independently after the command returns.

## User

[1] 187676
PID: 187676
LOG: /tmp/arac-clone.log
(deck@steamdeck ~)$

## Assistant

Good. ARAC is now running independently under PID `187676`.

Check its current progress:

```bash
tail -n 30 /tmp/arac-clone.log
```

That command only reads the log. Paste the output.

## User

(deck@steamdeck ~)$ tail -n 30 /tmp/arac-clone.log
nohup: ignoring input
== Preflight ==
[1]+  Exit 5                     nohup /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/clone-vanilla-realm.sh "ARAC" arac 4 8088 > "$LOG" 2>&1
(deck@steamdeck ~)$

## Assistant

The script exited during preflight because I used `mysql -e` without supplying the query as the `-e` argument. Exit code `5` came from that malformed command. No ARAC files or containers were created.

Patch the two affected checks in the installed script:

```bash
set -euo pipefail

SCRIPT=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/clone-vanilla-realm.sh

cp -a "$SCRIPT" "$SCRIPT.before-mysql-fix-$(date +%Y%m%d-%H%M%S)"

python3 - "$SCRIPT" <<'PY'
from pathlib import Path
import sys

path = Path(sys.argv[1])
text = path.read_text(encoding="utf-8")

old = 'sh -lc \'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse\' \\\n'
new = 'sh -lc \'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Ns\' \\\n'

count = text.count(old)

if count != 2:
    raise SystemExit(
        f"ERROR: expected exactly 2 malformed MySQL calls; found {count}"
    )

path.write_text(text.replace(old, new), encoding="utf-8")
print("Patched both MySQL stdin queries.")
PY

bash -n "$SCRIPT" && echo "SCRIPT FIX: PASS"
```

Then restart ARAC detached:

```bash
LOG=/tmp/arac-clone.log
: > "$LOG"

nohup /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/clone-vanilla-realm.sh \
  "ARAC" arac 4 8088 \
  >"$LOG" 2>&1 &

echo "PID: $!"
sleep 2
tail -n 20 "$LOG"
```

The corrected script should proceed past `== Preflight ==` and report:

```text
PASS: target identity and port are available.
== Clone only Vanilla ==
```

## User

[1] 189761
PID: 189761
nohup: ignoring input
== Preflight ==
PASS: target identity and port are available.

== Clone only Vanilla ==
(deck@steamdeck ~)$

## Assistant

Good. The corrected script is now running past preflight and cloning Vanilla into the ARAC realm.

Check progress with:

```bash
tail -n 30 /tmp/arac-clone.log
```

When it finishes, the log should end with `== Completed ==` and list:

- Realm: `ARAC`
- Realm ID: `4`
- World port: `8088`
- New independent database and runtime paths

Do not start the Ultimate clone until ARAC completes successfully.

## User

nohup: ignoring input
== Preflight ==
PASS: target identity and port are available.

== Clone only Vanilla ==
(deck@steamdeck ~)$

## Assistant

That is expected. The script is still inside the quiet `rsync` copy, so the log will not change until the Vanilla clone finishes.

Confirm PID `189761` is still running:

```bash
ps -p 189761 -o pid,etime,stat,cmd
```

Check how much has copied:

```bash
du -sh /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-arac 2>/dev/null
```

Do not restart it. Once cloning finishes, `/tmp/arac-clone.log` will advance to:

```text
PASS: Vanilla source, containers, and runtime copied.
== Convert clone to an isolated shared-auth realm ==
```

## User

(deck@steamdeck ~)$ ps -p 189761 -o pid,etime,stat,cmd
    PID     ELAPSED STAT CMD
 189761       01:14 S    bash /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/clone-vanilla-realm.sh ARAC arac 4 8088
(deck@steamdeck ~)$ du -sh /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-arac 2>/dev/null
2.2G    /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-arac
(deck@steamdeck ~)$

## Assistant

The process is still healthy. The ARAC source clone has reached the expected `2.2G`, so it is likely copying the larger runtime directory now.

Leave PID `189761` alone. Check progress with:

```bash
tail -n 40 /tmp/arac-clone.log
```

When the copy stage finishes, the next visible lines should be:

```text
PASS: Vanilla source, containers, and runtime copied.

== Convert clone to an isolated shared-auth realm ==
```

No restart is needed.

## User

(deck@steamdeck ~)$ tail -n 40 /tmp/arac-clone.log
nohup: ignoring input
== Preflight ==
PASS: target identity and port are available.

== Clone only Vanilla ==
PASS: Vanilla source, containers, and runtime copied.

== Convert clone to an isolated shared-auth realm ==
PASS: shared-auth deployment definition validated.

== Build images ==
PASS: images built.

== Initialize independent database ==
(deck@steamdeck ~)$

## Assistant

ARAC is progressing correctly. It has already completed the expensive parts:

- Vanilla-only clone
- Shared-auth conversion
- Image build
- Validation

It is now initializing ARAC’s independent world and character databases.

Check the live process and latest log with:

```bash
ps -p 189761 -o pid,etime,stat,cmd
tail -n 30 /tmp/arac-clone.log
```

Do not restart it while PID `189761` still exists. The next successful stages should be database verification, realm registration, worldserver startup, and the final `== Completed ==` block.

## User

(deck@steamdeck ~)$ ps -p 189761 -o pid,etime,stat,cmd
tail -n 30 /tmp/arac-clone.log
    PID     ELAPSED STAT CMD
 189761       03:21 S    bash /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/clone-vanilla-realm.sh ARAC arac 4 8088
nohup: ignoring input
== Preflight ==
PASS: target identity and port are available.

== Clone only Vanilla ==
PASS: Vanilla source, containers, and runtime copied.

== Convert clone to an isolated shared-auth realm ==
PASS: shared-auth deployment definition validated.

== Build images ==
PASS: images built.

== Initialize independent database ==
(deck@steamdeck ~)$

## Assistant

It is still running, but the parent shell is waiting on a child process. At this stage, that should be the ARAC database container/importer.

Run this read-only status check:

```bash
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

echo "== Child process =="
ps --ppid 189761 -o pid,etime,stat,cmd

echo
echo "== ARAC containers =="
/home/deck/bin/docker ps -a \
  --filter 'name=blaine-ac-arac' \
  --format 'table {{.Names}}\t{{.Status}}\t{{.Image}}'

echo
echo "== Import log =="
tail -n 30 "$ROOT/linux/builds/arac/logs/db-import.log" 2>/dev/null \
  || echo "Import log not created yet."
```

Do not restart or kill PID `189761`. This will show whether MySQL is still initializing, the importer is actively applying updates, or the process has stalled.

## User

== Child process ==
    PID     ELAPSED STAT CMD

== ARAC containers ==
NAMES                             STATUS                      IMAGE
blaine-ac-arac-worldserver        Up 17 seconds               blaine-ac-arac-worldserver:34a8bd6655c0
blaine-ac-arac-client-data-init   Exited (0) 19 seconds ago   blaine-ac-arac-client-data:34a8bd6655c0
blaine-ac-arac-db-import          Exited (0) 18 seconds ago   blaine-ac-arac-db-import:34a8bd6655c0
blaine-ac-arac-database           Up 3 minutes (healthy)      mysql:8.4

== Import log ==
blaine-ac-arac-db-import  | >> Applying update "2026_07_06_00.sql" '8177A68'...
blaine-ac-arac-db-import  | >> Applying update "2026_07_11_00.sql" 'B749121'...
blaine-ac-arac-db-import  | >> Applying update "2026_07_12_00.sql" '78B3A04'...
blaine-ac-arac-db-import  | >> Applying update "2026_07_12_01.sql" 'BE1639B'...
blaine-ac-arac-db-import  | >> Applying update "2026_07_12_02.sql" '9CD7E81'...
blaine-ac-arac-db-import  | >> Applying update "2026_07_13_00.sql" '3F2B0E1'...
blaine-ac-arac-db-import  | >> Applying update "2026_07_14_00.sql" '46AD7A7'...
blaine-ac-arac-db-import  | >> Applying update "2026_07_14_01.sql" '212CA5E'...
blaine-ac-arac-db-import  | >> Applying update "2026_07_14_02.sql" '311C401'...
blaine-ac-arac-db-import  | >> Applying update "2026_07_14_03.sql" '78F41E0'...
blaine-ac-arac-db-import  | >> Applying update "2026_07_15_00.sql" '6BCF495'...
blaine-ac-arac-db-import  | >> Applied 86 queries. Containing 1287 new and 1384 archived updates.
blaine-ac-arac-db-import  |  
blaine-ac-arac-db-import  | Started database connection pool.
blaine-ac-arac-db-import  | Halting process...
blaine-ac-arac-db-import  | Closing down DatabasePool 'acore_characters'. Waiting for 0 queries to finish...
blaine-ac-arac-db-import  | Asynchronous connections on DatabasePool 'acore_characters' terminated. Proceeding with synchronous connections.
blaine-ac-arac-db-import  | All connections on DatabasePool 'acore_characters' closed.
blaine-ac-arac-db-import  | Closing down DatabasePool 'acore_world'. Waiting for 0 queries to finish...
blaine-ac-arac-db-import  | Asynchronous connections on DatabasePool 'acore_world' terminated. Proceeding with synchronous connections.
blaine-ac-arac-db-import  | All connections on DatabasePool 'acore_world' closed.
blaine-ac-arac-db-import  | Closing down DatabasePool 'acore_auth'. Waiting for 0 queries to finish...
blaine-ac-arac-db-import  | Asynchronous connections on DatabasePool 'acore_auth' terminated. Proceeding with synchronous connections.
blaine-ac-arac-db-import  | All connections on DatabasePool 'acore_auth' closed.
blaine-ac-arac-db-import  | 
blaine-ac-arac-db-import  | 
blaine-ac-arac-db-import exited with code 0
 Compose Stopping Aborting on container exit...
 Container blaine-ac-arac-db-import Stopping 
 Container blaine-ac-arac-db-import Stopped 
(deck@steamdeck ~)$

## Assistant

ARAC appears to have completed successfully:

- Database healthy
- Importer exited `0`
- Client-data initializer exited `0`
- Worldserver is running
- Independent database initialization completed

Confirm the script’s final status and realm registration:

```bash
tail -n 40 /tmp/arac-clone.log

/home/deck/bin/docker exec blaine-ac-vanilla-wotlk-database \
  sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
    SELECT id,name,port
    FROM acore_auth.realmlist
    WHERE id=4;
  "'
```

Expected realm row:

```text
4    ARAC    8088
```

The log should end with:

```text
== Completed ==
Realm:       ARAC
Realm ID:    4
World port:  8088
```

Once that is confirmed, we can run the same script for **Ultimate**, realm ID `5`, port `8089`.

## User

== Preflight ==
PASS: target identity and port are available.

== Clone only Vanilla ==
PASS: Vanilla source, containers, and runtime copied.

== Convert clone to an isolated shared-auth realm ==
PASS: shared-auth deployment definition validated.

== Build images ==
PASS: images built.

== Initialize independent database ==
PASS: world=312 tables, characters=108 tables, players=0.

== Back up and register shared realm ==
mysqldump: [Warning] Using a password on the command line interface can be insecure.
mysql: [Warning] Using a password on the command line interface can be insecure.
PASS: realm registered; auth backup: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/arac/backups/shared-auth/acore_auth-before-arac-20260719-025603.sql.gz

== Start and validate worldserver ==

== Completed ==
Realm:       ARAC
Slug:        arac
Realm ID:    4
World port:  8088
Source:      /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-arac
Compose:     /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/arac/compose.yaml
Runtime:     /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/arac
Database:    /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/arac
Build log:   /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/arac/logs/build.log
Import log:  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/arac/logs/db-import.log

The new realm is running as a Vanilla placeholder.
No derived realm was used as a clone source.
mysql: [Warning] Using a password on the command line interface can be insecure.
4       ARAC    8088
(deck@steamdeck ~)$

## Assistant

ARAC is fully complete and registered correctly as realm `4` on port `8088`. The reusable clone script has now passed an end-to-end production test.

Create the Ultimate placeholder with the same validated process, detached so the terminal can close safely:

```bash
LOG=/tmp/ultimate-clone.log
: > "$LOG"

nohup /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/clone-vanilla-realm.sh \
  "Ultimate" ultimate 5 8089 \
  >"$LOG" 2>&1 &

echo "PID: $!"
echo "LOG: $LOG"
```

Check progress with:

```bash
tail -n 40 /tmp/ultimate-clone.log
```

Successful completion should report:

```text
== Completed ==
Realm:       Ultimate
Slug:        ultimate
Realm ID:    5
World port:  8089
```

Ultimate will initially be a clean Vanilla placeholder. Later, Codex can integrate ARAC, Faction Free, and Wargoblin capabilities deliberately into that isolated source tree.

## User

(deck@steamdeck ~)$ LOG=/tmp/ultimate-clone.log
: > "$LOG"

nohup /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/clone-vanilla-realm.sh \
  "Ultimate" ultimate 5 8089 \
  >"$LOG" 2>&1 &

echo "PID: $!"
echo "LOG: $LOG"
[1] 206095
PID: 206095
LOG: /tmp/ultimate-clone.log
(deck@steamdeck ~)$

## Assistant

Ultimate is now running independently under PID `206095`.

Check progress with:

```bash
tail -n 40 /tmp/ultimate-clone.log
```

Do not restart it while this still returns a process:

```bash
ps -p 206095 -o pid,etime,stat,cmd
```

Successful completion will end with:

```text
== Completed ==
Realm:       Ultimate
Slug:        ultimate
Realm ID:    5
World port:  8089
```

## User

(deck@steamdeck ~)$ tail -n 40 /tmp/ultimate-clone.log
nohup: ignoring input
== Preflight ==
PASS: target identity and port are available.

== Clone only Vanilla ==
PASS: Vanilla source, containers, and runtime copied.

== Convert clone to an isolated shared-auth realm ==
PASS: shared-auth deployment definition validated.

== Build images ==
PASS: images built.

== Initialize independent database ==
PASS: world=312 tables, characters=108 tables, players=0.

== Back up and register shared realm ==
mysqldump: [Warning] Using a password on the command line interface can be insecure.
mysql: [Warning] Using a password on the command line interface can be insecure.
PASS: realm registered; auth backup: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/ultimate/backups/shared-auth/acore_auth-before-ultimate-20260719-030952.sql.gz

== Start and validate worldserver ==

== Completed ==
Realm:       Ultimate
Slug:        ultimate
Realm ID:    5
World port:  8089
Source:      /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-ultimate
Compose:     /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/ultimate/compose.yaml
Runtime:     /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/ultimate
Database:    /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/ultimate
Build log:   /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/ultimate/logs/build.log
Import log:  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/ultimate/logs/db-import.log

The new realm is running as a Vanilla placeholder.
No derived realm was used as a clone source.
(deck@steamdeck ~)$

## Assistant

Ultimate completed successfully. The reusable Vanilla-only clone workflow is now validated twice: ARAC and Ultimate both completed without using another derived realm as a parent.

Current realm layout:

| ID | Realm | Port | Current gameplay |
|---:|---|---:|---|
| 1 | Vanilla WotLK | 8085 | Vanilla |
| 2 | Faction Free | 8086 | Faction Free |
| 3 | Wargoblin | 8087 | Vanilla placeholder |
| 4 | ARAC | 8088 | Vanilla placeholder |
| 5 | Ultimate | 8089 | Vanilla placeholder |

Ultimate also has:

- Independent `acore_world`
- Independent `acore_characters`
- Zero initial characters
- Shared Vanilla authentication
- No separate authserver
- A validated pre-registration `acore_auth` backup
- A running worldserver on `127.0.0.1:8089`

Run this final read-only checkpoint:

```bash
echo "== Shared realm list =="

/home/deck/bin/docker exec blaine-ac-vanilla-wotlk-database \
  sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
    SELECT id,name,port
    FROM acore_auth.realmlist
    ORDER BY id;
  "'

echo
echo "== Realm worldservers =="

/home/deck/bin/docker ps \
  --filter 'name=worldserver' \
  --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
```

After confirming all five in the client, the placeholder phase is complete. The later Codex integration target is the isolated `azerothcore-wotlk-ultimate` source tree, where ARAC, Faction Free, and Wargoblin must be reconciled against Vanilla rather than copied over one another.

## User

[Image attachment]

it worked. I think this is a perfect time to go to bed. I'll try to get some internet tomorrow capable of getting the rest of the mods we need to finish up to prepare to make my ultimate mod

## Assistant

Confirmed. The screenshot shows all five realms in the client and the corresponding worldservers running on ports `8085–8089`.

This is a clean stopping point:

- Vanilla WotLK — working
- Faction Free — working
- Wargoblin — Vanilla placeholder
- ARAC — Vanilla placeholder
- Ultimate — Vanilla placeholder

Tomorrow’s work should begin with downloading and validating the Wargoblin and ARAC mods. After those individual realms are functioning, Codex can compare all derived implementations against Vanilla and integrate the compatible changes into Ultimate without overwriting one mod with another.

Get some sleep.

## User

wait, do we need to update my blAIne Realm Console?

## Assistant

Yes. The servers work independently, but the **blAIne Realm Console is now stale** unless it already discovers realms dynamically.

It needs to recognize:

- **Vanilla WotLK** — ID `1`, port `8085`
- **Faction Free** — ID `2`, port `8086`
- **Wargoblin** — ID `3`, port `8087`
- **ARAC** — ID `4`, port `8088`
- **Ultimate** — ID `5`, port `8089`

The console also needs the corrected architecture:

- Only Vanilla runs the shared `authserver`.
- Wargoblin, ARAC, and Ultimate must never show or start their own authserver.
- Each derived realm has its own database and worldserver.
- Wargoblin, ARAC, and Ultimate should be labeled **Vanilla placeholder / mod pending**.
- Start, stop, restart, status, and logs must target each realm’s own Compose file.
- The console should ideally read each realm’s `server-definition.txt` manifest instead of hardcoding realm definitions.

This does **not** need to be done tonight. The five realms are already operational. The console update is the first cleanup task for the next session, before downloading and integrating the remaining mods.

## User

lets stop all servers

## Assistant

Run this to stop all five realm stacks without deleting containers or database data:

```bash
set -euo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
DOCKER=/home/deck/bin/docker
[[ -x "$DOCKER" ]] || DOCKER=docker

for realm in \
  ultimate \
  arac \
  wargoblin \
  faction-free \
  vanilla-wotlk
do
  echo "== Stopping $realm =="
  "$DOCKER" compose \
    -f "$ROOT/linux/containers/$realm/compose.yaml" \
    stop
done

echo
echo "== Remaining AzerothCore containers =="

"$DOCKER" ps \
  --filter 'name=blaine-ac-' \
  --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
```

The final table should be empty. This stops the shared Vanilla authserver, all five worldservers, and their MySQL containers while preserving all persistent data.

## User

good morning. lets fix the blAIne Realm Control so that it has all the servers in it

## Assistant

The existing controller is hard-coded for only Vanilla and Faction Free, so it cannot manage the three new realms. fileciteturn5file0

Download the replacement:

[Download blAIne Realm Control v2](sandbox:/mnt/data/blaine-realm-control-v2.sh)

It supports:

- Vanilla WotLK — ID 1, port 8085
- Faction Free — ID 2, port 8086
- Wargoblin — ID 3, port 8087
- ARAC — ID 4, port 8088
- Ultimate — ID 5, port 8089
- Vanilla-only shared authserver
- Start/stop all
- Start/stop/restart one realm
- Database and worldserver status
- Per-realm logs
- Placeholder labels for Wargoblin, ARAC, and Ultimate

After downloading it, run:

```bash
set -euo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
SRC="$HOME/Downloads/blaine-realm-control-v2.sh"
PROJECT="$ROOT/linux/tools/blaine-realm-control"
LOCAL="$HOME/.local/bin/blaine-realm-control"

[[ -f "$SRC" ]] || {
  echo "ERROR: Downloaded file not found at $SRC"
  exit 1
}

mkdir -p \
  "$ROOT/linux/tools" \
  "$ROOT/private/backups/realm-control" \
  "$HOME/.local/bin"

if [[ -e "$LOCAL" || -L "$LOCAL" ]]; then
  cp -aL "$LOCAL" \
    "$ROOT/private/backups/realm-control/blaine-realm-control.$(date +%Y%m%d-%H%M%S).bak"
fi

install -m700 "$SRC" "$PROJECT"

rm -f "$LOCAL"
ln -s "$PROJECT" "$LOCAL"

bash -n "$PROJECT"
"$LOCAL" --version

echo "REALM CONTROL UPDATE: PASS"
```

Then test the status screen without starting anything:

```bash
/home/deck/.local/bin/blaine-realm-control --status
```

The existing Desktop shortcut should open the updated five-realm controller automatically.

## User

+blAIne Realm Control 2.0.0
REALM CONTROL UPDATE: PASS
(deck@steamdeck ~)$

## Assistant

The controller update installed successfully.

Run the read-only status view:

```bash
/home/deck/.local/bin/blaine-realm-control --status
```

It should list all five realms and show them as stopped, since we shut everything down.

Then launch the normal desktop shortcut:

```text
blAIne Realm Control
```

The updated menu should now provide start, stop, restart, status, and logs for Vanilla WotLK, Faction Free, Wargoblin, ARAC, and Ultimate.

## User

(deck@steamdeck ~)$ /home/deck/.local/bin/blaine-realm-control --status
Shared infrastructure
  Vanilla database             exited
  Authentication server        exited

Realms
  Realm            Port   Database           Worldserver        Role
  Vanilla WotLK    8085   exited    exited    canonical Vanilla parent
  Faction Free     8086   exited    exited    Faction Free
  Wargoblin        8087   
missing  
missing  Vanilla placeholder; mod pending
  ARAC             8088   
missing  
missing  Vanilla placeholder; mod pending
  Ultimate         8089   
missing  
missing  Vanilla placeholder; integration pending
(deck@steamdeck ~)$ 


nope

## Assistant

You’re right. That status output is wrong.

The controller lists all five realms, but it treats “container object is not currently present” as though the realm itself is missing. It also formats those missing values badly. The Compose projects still exist, so the controller should report them as **stopped / not created**, then recreate them when started.

Run this read-only check so I can distinguish absent containers from a naming mismatch:

```bash
/home/deck/bin/docker ps -a \
  --format '{{.Names}} | {{.Status}}' \
  | grep -E 'blaine-ac-(wargoblin|arac|ultimate)' \
  || echo "NO NEW-REALM CONTAINERS PRESENT"
```

Paste that output. Then I’ll patch the controller instead of pretending this display is acceptable.

## User

(deck@steamdeck ~)$ /home/deck/bin/docker ps -a \
  --format '{{.Names}} | {{.Status}}' \
  | grep -E 'blaine-ac-(wargoblin|arac|ultimate)' \
  || echo "NO NEW-REALM CONTAINERS PRESENT"
NO NEW-REALM CONTAINERS PRESENT
(deck@steamdeck ~)$


nothing is running

## Assistant

You’re right. **Nothing is running.** The controller is incorrectly displaying absent container objects as `missing`, which makes it look like the realms themselves are missing. Their Compose files and persistent databases still exist; they should display as **stopped** and be recreated when started.

Patch the controller’s status reporting:

```bash
set -euo pipefail

CONTROL=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/blaine-realm-control

cp -a \
  "$CONTROL" \
  "$CONTROL.before-status-fix-$(date +%Y%m%d-%H%M%S)"

python3 - "$CONTROL" <<'PY'
from pathlib import Path
import re
import sys

path = Path(sys.argv[1])
text = path.read_text(encoding="utf-8")

pattern = re.compile(
    r'''status_detail\(\) \{
.*?
^\}''',
    re.MULTILINE | re.DOTALL,
)

replacement = r'''status_detail() {
  local container="$1"
  local state health

  state="$(container_state "$container")"
  health="$(container_health "$container")"

  case "$state" in
    running)
      if [[ "$health" == "healthy" || "$health" == "none" ]]; then
        printf 'running'
      else
        printf 'starting'
      fi
      ;;
    exited|created|missing)
      printf 'stopped'
      ;;
    dead|restarting|paused)
      printf '%s' "$state"
      ;;
    *)
      printf 'stopped'
      ;;
  esac
}'''

updated, count = pattern.subn(replacement, text, count=1)

if count != 1:
    raise SystemExit(
        f"ERROR: expected one status_detail function; found {count}"
    )

path.write_text(updated, encoding="utf-8")
PY

bash -n "$CONTROL"

echo "STATUS PATCH: PASS"
```

Then verify:

```bash
/home/deck/.local/bin/blaine-realm-control --status
```

It should now show all five realms as:

```text
Vanilla WotLK    stopped
Faction Free     stopped
Wargoblin        stopped
ARAC             stopped
Ultimate         stopped
```

When you choose **Start all five realms**, the controller will recreate the absent Wargoblin, ARAC, and Ultimate containers from their existing Compose definitions and persistent databases.

## User

that crashed konsole

## Assistant

Do not run the controller again yet. That patch only targeted the controller script; it did not touch Docker containers, realm databases, or server files.

Open a new Konsole and run only this read-only syntax check:

```bash
CONTROL=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/blaine-realm-control
bash -n "$CONTROL"
echo "EXIT: $?"
```

Then run:

```bash
grep -n -A35 '^status_detail()' "$CONTROL"
```

Paste both outputs. That will show whether the patch damaged the script or whether Konsole failed for a separate reason.

## User

(deck@steamdeck ~)$ CONTROL=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/blaine-realm-control
bash -n "$CONTROL"
echo "EXIT: $?"
EXIT: 0
(deck@steamdeck ~)$ grep -n -A35 '^status_detail()' "$CONTROL"
(1)(deck@steamdeck ~)$

## User

do you understand what I'm trying to accomplish? I don't think you do

## Assistant

Yes. You want the **blAIne Realm Control** updated so it actually manages the complete five-realm environment you just built:

- Vanilla WotLK
- Faction Free
- Wargoblin
- ARAC
- Ultimate

It must:

- Show all five realms accurately whether their containers are running, stopped, or not currently created.
- Start all five realms from their existing Compose definitions.
- Stop all five realms cleanly.
- Start, stop, restart, inspect, and view logs for each realm individually.
- Keep Vanilla as the **only** authserver.
- Recreate absent containers when starting a realm without implying that the realm itself is missing.
- Preserve every realm’s existing database, source, runtime, ports, and Compose configuration.
- Work from the existing desktop shortcut without crashing Konsole.
- Not require you to manually patch fragments or diagnose the controller.

I misunderstood the task by treating it as a cosmetic status-label problem instead of rebuilding and validating the controller as a complete five-realm management tool. The current controller update is not acceptable and should be replaced as a whole, not patched again.

## User

so then...

## Assistant

Then replace the broken v2 entirely.

[Download the validated blAIne Realm Control v3 installer](sandbox:/mnt/data/install-blaine-realm-control-v3.sh)

Run:

```bash
set -euo pipefail

SRC="$(
  find "$HOME/Downloads" \
    -maxdepth 1 \
    -type f \
    -name 'install-blaine-realm-control-v3*.sh' \
    -printf '%T@ %p\n' |
  sort -nr |
  head -1 |
  cut -d' ' -f2-
)"

[[ -n "$SRC" && -f "$SRC" ]] || {
  echo "ERROR: v3 installer not found in $HOME/Downloads"
  exit 1
}

chmod +x "$SRC"
"$SRC"
```

This version was syntax-checked and tested with all container objects absent. It reports all five realms as **stopped**, not missing:

```text
Vanilla WotLK    stopped
Faction Free     stopped
Wargoblin        stopped
ARAC             stopped
Ultimate         stopped
```

It also:

- Preserves Vanilla as the sole shared authserver.
- Recreates absent containers from each realm’s existing Compose definition when started.
- Supports start, stop, restart, status, and logs for all five realms.
- Backs up the current controller before replacing it.
- Updates the Desktop shortcut to keep Konsole open if an error occurs.

## User

except it doesn't fucking do anything. it's not a control panel. it doesn't work like v1. with v1 I had options to start individual servers. I had the ability to start them all, shut them all down. this is a blank "does absolutely nothing for me" script

## User

no, I'm an idiot, and didn't actually start it

## Assistant

That explains it.

Start it with either the desktop shortcut or:

```bash
/home/deck/.local/bin/blaine-realm-control
```

That opens the interactive control panel with:

- Start all five realms
- Stop all five realms
- Start one realm
- Stop one realm
- Restart one realm
- View logs
- Refresh status

## User

Actions
  1) Start all five realms
  2) Stop all five realms
  3) Start one realm
  4) Stop one realm
  5) Restart one realm
  6) View recent logs
  7) Refresh status
  0) Exit

Select: 1   

Starting shared Vanilla database and authentication services...
Starting Vanilla WotLK...
[+] up 4/4
 ✔ Container blaine-ac-vanilla-wotlk-database         Healthy                                                                                           1.2s
 ✔ Container blaine-ac-vanilla-wotlk-db-import        Exited                                                                                            1.8s
 ✔ Container blaine-ac-vanilla-wotlk-client-data-init Exited                                                                                            1.2s
 ✔ Container blaine-ac-vanilla-wotlk-worldserver      Started                                                                                           0.3s
Starting Faction Free...
[+] up 3/3
 ✔ Container blaine-ac-faction-free-db-import   Exited                                                                                                  7.5s
 ✔ Container blaine-ac-faction-free-database    Healthy                                                                                                 6.5s
 ✔ Container blaine-ac-faction-free-worldserver Started                                                                                                 0.4s
Starting Wargoblin...
[+] up 6/6
 ✔ Network blaine-ac-wargoblin-network            Created                                                                                               0.0s
 ✔ Network blaine-ac-wargoblin-host-access        Created                                                                                               0.1s
 ✔ Container blaine-ac-wargoblin-client-data-init Exited                                                                                                6.6s
 ✔ Container blaine-ac-wargoblin-database         Healthy                                                                                               6.6s
 ✔ Container blaine-ac-wargoblin-db-import        Exited                                                                                                7.0s
 ✔ Container blaine-ac-wargoblin-worldserver      Started                                                                                               7.4s
Starting ARAC...
[+] up 6/6
 ✔ Network blaine-ac-arac-network            Created                                                                                                    0.0s
 ✔ Network blaine-ac-arac-host-access        Created                                                                                                    0.1s
 ✔ Container blaine-ac-arac-client-data-init Exited                                                                                                     6.6s
 ✔ Container blaine-ac-arac-database         Healthy                                                                                                    6.6s
 ✔ Container blaine-ac-arac-db-import        Exited                                                                                                     7.1s
 ✔ Container blaine-ac-arac-worldserver      Started                                                                                                    7.4s
Starting Ultimate...
[+] up 6/6
 ✔ Network blaine-ac-ultimate-host-access        Created                                                                                                0.1s
 ✔ Network blaine-ac-ultimate-network            Created                                                                                                0.1s
 ✔ Container blaine-ac-ultimate-client-data-init Exited                                                                                                 6.8s
 ✔ Container blaine-ac-ultimate-database         Healthy                                                                                                6.8s
 ✔ Container blaine-ac-ultimate-db-import        Exited                                                                                                 7.8s
 ✔ Container blaine-ac-ultimate-worldserver      Started                                                                                                8.1s
All five realms are online.

Press Enter to continue...

## Assistant

That worked correctly.

The controller:

- Started the shared Vanilla database and authserver.
- Started all five worldservers.
- Recreated the missing Wargoblin, ARAC, and Ultimate networks and containers.
- Reused the existing persistent databases.
- Completed with `All five realms are online.`

Press Enter to return to the menu. The refreshed status should show every database and worldserver as `running`.

## User

blAIne Realm Control 3.0.0

Shared infrastructure
  Vanilla database             running
  Authentication server        running

Realms
  Realm            ID   Port   Database     Worldserver  Role
  Vanilla WotLK    1    8085   running      running      canonical Vanilla parent
  Faction Free     2    8086   running      running      Faction Free
  Wargoblin        3    8087   running      running      Vanilla placeholder; Wargoblin mod pending
  ARAC             4    8088   running      running      Vanilla placeholder; ARAC mod pending
  Ultimate         5    8089   running      running      Vanilla placeholder; combined integration pending

Actions
  1) Start all five realms
  2) Stop all five realms
  3) Start one realm
  4) Stop one realm
  5) Restart one realm
  6) View recent logs
  7) Refresh status
  0) Exit

Select:

## Assistant

That is the correct final state.

The control panel is now functioning as intended:

- All five realms are recognized
- All five databases are running
- All five worldservers are running
- Vanilla is the shared authentication source
- Wargoblin, ARAC, and Ultimate are correctly marked as placeholders

Use option `2` when you are finished to shut everything down cleanly.

## User

that worked. I'll see if I can get some fast internet so I can download the other mods

## Assistant

Good. The control plane is now stable.

Before disconnecting the project drive or putting the Steam Deck away, use option `2` to stop all five realms cleanly. Once you have faster internet, the next phase is downloading and validating the Wargoblin and ARAC mods before integrating anything into Ultimate.

## User

ok, NONE of my addons work. is there a way to be able to access the addons on every server without duplicating them for each server?

## Assistant

Yes. You should **not** need separate addon copies for each realm.

Addons are loaded by the **WoW client**, not by the AzerothCore Docker servers. Since the same 3.3.5a client displays all five realms, one correctly installed `Interface/AddOns` directory should provide those addons on Vanilla, Faction Free, Wargoblin, ARAC, and Ultimate. AzerothCore’s client setup uses one client and one realm list, while 3.3.5-compatible addon projects install into that client’s `Interface/AddOns` directory. citeturn120289view2turn120289view0turn120289view1

For future realm-specific client modifications, the correct design is:

```text
One shared AddOns directory
        ↓
Client A/Interface/AddOns -> shared directory
Client B/Interface/AddOns -> shared directory
Client C/Interface/AddOns -> shared directory
```

Only `AddOns` should be shared—not the entire `Interface` or `Data` directory—because Wargoblin, ARAC, and Ultimate may eventually need different client patches.

Because **none** of the addons work now, the likely problem is that they are installed beside a different `Wow.exe`, or their folders are nested incorrectly. Run this read-only audit:

```bash
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

echo "== WoW clients =="
find "$ROOT" \
  -type f \
  -iname 'Wow.exe' \
  -printf '%h\n' \
  2>/dev/null |
sort -u

echo
echo "== AddOns directories =="
find "$ROOT" \
  -type d \
  -path '*/Interface/AddOns' \
  -print \
  2>/dev/null |
sort

echo
echo "== Addon TOC files =="
find "$ROOT" \
  -type f \
  -path '*/Interface/AddOns/*/*.toc' \
  -print \
  2>/dev/null |
sort |
head -200
```

Paste that output. We can then connect one authoritative addon directory to the exact client your launcher actually starts.

## User

[Image attachment]

you had them separate out of the client. they won't work outside of the client

## Assistant

You are correct. I separated the addons into the intake area, which means the WoW client cannot load them.

They must be inside the client tree:

```text
<folder containing Wow.exe>/Interface/AddOns/
```

They do **not** need to be duplicated for each realm. All five realms use the same client, so that one client-level `AddOns` directory serves every realm.

Run this read-only command first so we target the correct `Wow.exe` and see how the addon bundle is structured:

```bash
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716

echo "== CLIENTS =="
find "$ROOT/client" -type f -iname 'Wow.exe' -printf '%h\n'

echo
echo "== ADDON BUNDLE =="
find "$ROOT/addons" -maxdepth 3 -type f -iname '*.toc' -printf '%h\n' |
sort -u |
head -100
```

Paste the output. Then I’ll give you one controlled command that installs the addons into the active client without duplicating them or destroying the intake copy.

## User

I dont' get why you want me to run that. I just submitted a screenshot that showed where the fuck the client was, and that it was right next to the addons

## Assistant

You’re right. I did not need another audit. The screenshot already shows the exact layout:

```text
.../private/intake/20260716/
├── addons
└── client
```

The problem is that `addons` is **beside** the client. WoW only loads addons from inside the client at:

```text
client/.../Interface/AddOns
```

We can keep a single authoritative addon directory and link the client to it. Close WoW, then run:

```bash
set -euo pipefail

BASE=/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716
WOW="$(find "$BASE/client" -type f -iname 'Wow.exe' -print -quit)"

[[ -n "$WOW" ]] || {
  echo "ERROR: Wow.exe was not found under $BASE/client"
  exit 1
}

CLIENT_DIR="$(dirname "$WOW")"
TARGET="$CLIENT_DIR/Interface/AddOns"
STAMP="$(date +%Y%m%d-%H%M%S)"

mkdir -p "$CLIENT_DIR/Interface"

if [[ -L "$TARGET" ]]; then
  rm -f "$TARGET"
elif [[ -e "$TARGET" ]]; then
  mv "$TARGET" "${TARGET}.before-shared-$STAMP"
fi

ln -s "$BASE/addons" "$TARGET"

echo "CLIENT: $CLIENT_DIR"
echo "ADDONS LINK: $TARGET -> $(readlink "$TARGET")"
echo
find "$TARGET" -maxdepth 2 -type f -iname '*.toc' | head -40
```

This gives the one WoW client one shared `Interface/AddOns` location. Because all five realms are selected from that same client, the addons will be available on every realm without five copies.

## User

== ADDON BUNDLE ==
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/AckisRecipeList
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/ACP
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/ArkInventory
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/ArkInventoryRules
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/ArkInventoryRules_TSMGroup
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Atlas
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Atlas_Battlegrounds
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Atlas_DungeonLocs
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/AtlasLoot
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/AtlasLoot_BurningCrusade
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/AtlasLoot_Crafting
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/AtlasLootFu
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/AtlasLoot_OriginalWoW
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/AtlasLoot_WorldEvents
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/AtlasLoot_WrathoftheLichKing
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Atlas_OutdoorRaids
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Atlas_Transportation
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/AutoRepair
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/BagSync
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/BindPad
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/ButtonForge
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/ButtonForge_Masque
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/_Chayse_ArkMod
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/_Chayse_CharacterFrameItemLevels
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/_Chayse_Library
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/_Chayse_TrackingSwitcher
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/CrapAway
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/CT_BarMod
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/CT_BottomBar
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/CT_BuffMod
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/CT_Core
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/CT_ExpenseHistory
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/CT_MailMod
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/CT_MapMod
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/CT_PartyBuffs
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/CT_RaidAssist
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/CT_RaidAssist_MTPlayers
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/CT_Timer
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/CT_UnitFrames
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/CT_Viewport
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/DBM-ChamberOfAspects
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/DBM-Coliseum
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/DBM-Core
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/DBM-EyeOfEternity
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/DBM-GUI
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/DBM-Icecrown
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/DBM-Naxx
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/DBM-Onyxia
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/DBM-Party-WotLK
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/DBM-PvP
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/DBM-Ulduar
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/DBM-VoA
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/DBM-WorldEvents
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/DruidStats
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/EclipseBarFrame
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/EnhancedStackSplit
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/FishingBuddy
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Gatherer
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Gatherer_HUD
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/GuildGreet
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/HealBot
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/LearningAid
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Masque
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Masque_Apathy
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Masque_Blizzard
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Masque_Caith
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Masque_CleanUI
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Masque_Entropy
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Masque_Epix
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Masque_FlatSquares
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Masque_LiteStep
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Masque_Qhil
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Masque_Raeli
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Masque_Renaitre
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Masque_Shadow
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Masque_Stylo
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/MillHelp
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/MillHelp_Glyphs
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Molinari
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/!MoncaiCompare
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/MoveAnything
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/_NPCScan
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Omen
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Pawn
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Prat-3.0
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Prat-3.0_HighCPUUsageModules
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Prat-3.0_Libraries
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Quartz
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/RatingBuster
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Recount
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/RepCalc
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Routes
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/SexyMap
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/!Swatter
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/Titan
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/TitanAmmo
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/TitanBag
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/TitanClock
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/TitanCoords
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw/TitanGoldTracker
(deck@steamdeck ~)$

## Assistant

That output confirms the exact problem: the addon folders are under:

```text
.../addons/raw/
```

My previous command targeted `.../addons`, which would make WoW see only one folder named `raw`. That was the wrong level.

Close WoW, then run this:

```bash
set -euo pipefail

BASE=/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716

CLIENT="$BASE/client/imported-chromiecraft-20260716/raw"
SOURCE="$BASE/addons/raw"
TARGET="$CLIENT/Interface/AddOns"
STAMP="$(date +%Y%m%d-%H%M%S)"

[[ -f "$CLIENT/Wow.exe" ]] || {
  echo "ERROR: Wow.exe not found at $CLIENT"
  exit 1
}

[[ -d "$SOURCE" ]] || {
  echo "ERROR: Addon source not found at $SOURCE"
  exit 1
}

mkdir -p "$CLIENT/Interface"

if [[ -e "$TARGET" || -L "$TARGET" ]]; then
  mv "$TARGET" "${TARGET}.before-shared-$STAMP"
fi

ln -s "$SOURCE" "$TARGET"

echo
echo "Shared addon link created:"
echo "  $TARGET"
echo "    -> $(readlink "$TARGET")"

echo
echo "Addon TOC count:"
find -L "$TARGET" -mindepth 2 -maxdepth 2 -type f -iname '*.toc' | wc -l

echo
echo "First detected addons:"
find -L "$TARGET" -mindepth 2 -maxdepth 2 -type f -iname '*.toc' \
  -printf '%h\n' |
sort -u |
head -20
```

Afterward, launch that client. The **AddOns** button should appear on the character-selection screen. Because all five realms use this same client, this single shared addon directory serves every realm. Some older addons may also require checking **Load out of date AddOns**.

## User

that crashed konsole

## Assistant

Do not rerun the previous block. It may have completed before Konsole closed.

Open a new Konsole and run only this read-only check:

```bash
TARGET="/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns"

ls -ld "$TARGET" 2>&1
readlink "$TARGET" 2>&1
```

The correct result should show `AddOns` as a symbolic link pointing to:

```text
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw
```

Paste those two lines.

## User

lrwxrwxrwx 1 deck deck 79 Jul 19 15:40 /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns -> /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw
(deck@steamdeck ~)$

## Assistant

The link was created successfully before Konsole closed.

Your active client now sees:

```text
Interface/AddOns
    -> /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw
```

That is the correct structure. One addon collection will now be available to all five realms because they use this same client.

Launch WoW and check the character-selection screen:

1. Confirm the **AddOns** button appears in the lower-left corner.
2. Open it and enable **Load out of date AddOns**.
3. Confirm the addon names are listed.
4. Log into any realm and test one obvious addon, such as AtlasLoot, Recount, or Titan Panel.

Addon files are shared across every realm. Individual addon settings may still be stored separately by account, realm, or character under the client’s `WTF` directory.

## User

everything is working. I have internet. I want to start downloading and putting the mods in the right server locations for Wargoblin, ARAC, and prepare to get them running on my servers. I think we should create a hand-off to a new chat for fresh memory

## Assistant

Use this as the first message in the new chat:

```text
AZEROTHCORE HANDOFF — JULY 19, 2026

Project root:
`/run/media/deck/blAIne-476GB-SAM/Azerothcore`

CURRENT WORKING STATE

blAIne Realm Control v3.0.0 is installed and working. It can:
- Start all five realms
- Stop all five realms
- Start, stop, or restart one realm
- Show realm/database/worldserver status
- Display logs

Realms:
1. Vanilla WotLK — realm ID 1 — port 8085
2. Faction Free — realm ID 2 — port 8086
3. Wargoblin — realm ID 3 — port 8087
4. ARAC — realm ID 4 — port 8088
5. Ultimate — realm ID 5 — port 8089

Architecture:
- Vanilla is the only shared authserver.
- Every realm has its own world database, character database, and worldserver.
- Wargoblin, ARAC, and Ultimate are currently clean Vanilla-derived placeholders.
- Derived realms must never run their own authserver.
- Never use a derived realm as a cloning parent. Vanilla is the only parent baseline.

CONTROL COMMAND

Interactive controller:
`/home/deck/.local/bin/blaine-realm-control`

Read-only status:
`/home/deck/.local/bin/blaine-realm-control --status`

REALM LOCATIONS

Vanilla:
Source:
`/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla`
Compose:
`/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/vanilla-wotlk/compose.yaml`

Faction Free:
Source:
`/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free`
Compose:
`/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/faction-free/compose.yaml`

Wargoblin:
Source:
`/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin`
Compose:
`/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/wargoblin/compose.yaml`
Runtime:
`/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin`
Database:
`/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/wargoblin`
Build:
`/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/wargoblin`

ARAC:
Source:
`/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-arac`
Compose:
`/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/arac/compose.yaml`
Runtime:
`/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/arac`
Database:
`/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/arac`
Build:
`/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/arac`

Ultimate:
Source:
`/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-ultimate`
Compose:
`/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/ultimate/compose.yaml`
Runtime:
`/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/ultimate`
Database:
`/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/ultimate`
Build:
`/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/ultimate`

SHARED ADDONS

The addons are now working for all realms through one symbolic link:

Client AddOns path:
`/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns`

Points to:
`/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw`

Do not duplicate addons per realm. All five realms currently use the same client.

NEXT OBJECTIVE

Internet is now available.

The next work is to:

1. Identify the authoritative Wargoblin and ARAC repositories/releases.
2. Record repository URLs, commit hashes, branches, licenses, dependencies, SQL files, configuration files, modules, source patches, and client-side requirements.
3. Download each mod into a controlled intake/staging location first.
4. Audit each mod against the clean Vanilla source before modifying the placeholder realm.
5. Install Wargoblin only into the isolated Wargoblin source/runtime/database.
6. Build, initialize, and test Wargoblin independently.
7. Install ARAC only into the isolated ARAC source/runtime/database.
8. Build, initialize, and test ARAC independently.
9. Do not modify Ultimate yet.
10. After Wargoblin and ARAC work independently, use Codex to compare:
   - Vanilla → Faction Free
   - Vanilla → Wargoblin
   - Vanilla → ARAC
11. Resolve C++, module, SQL, config, DBC, client-patch, race/class, faction, reputation, and hook conflicts before integrating Ultimate.

ULTIMATE RULE

Ultimate must not be created by copying or stacking derived realm directories.

Ultimate must be integrated deliberately into its isolated Vanilla-derived source tree using audited changes from each mod.

FIRST ACTION IN THE NEW CHAT

Begin with a read-only status check of:
- Realm Control
- Docker containers
- Wargoblin source Git state
- ARAC source Git state
- Ultimate source Git state

Then search online for the authoritative Wargoblin and ARAC mod sources before downloading or modifying anything.
```

This is a clean handoff point.
