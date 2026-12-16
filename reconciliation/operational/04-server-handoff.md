# AzerothCore Server Handoff — historical reconciliation

- New Markdown `extracted_chats/Azerothcore/Azerothcore Server Handoff_6a5b019d-9cb8-83e8-8ad5-f84aae7e25f6.md` blob `26b4ac9f603aa57bb71331076a4cad7399af25e8`; raw blob `7d72de15c87db65fcb749432cd7587be11fbbb5c`.
- Original Markdown `exported_chats/Azerothcore Server Handoff_6a5b019d-9cb8-83e8-8ad5-f84aae7e25f6.md` blob `4197c889ad4cb1725d180266f410872a59e986b5`; raw blob `79fad613ba2cf5a0b3fbf85a0c48ed17a2460ee7` in original repo.
- 91/91 new and 121/121 old Markdown entries matched raw node text (whitespace normalization and attachment markers); raw nodes active/total 248/248 new, 248/248 old. 248 shared IDs. Older export's tool/progress details are retained in source, not republished wholesale.
- 60 new / 60 old fenced blocks; 52 distinct new / 52 distinct old. 0 older-exclusive distinct fenced blocks. 1 blocks withheld from derivative for potential credential/private/encoded content. 0 recoverable artifact creation/patch payloads (sanitized local paths, not byte-exact as delivered); image attachments are source references, no binary recovery.

## Findings

Continuation from Faction Free SQL install: user-pasted outputs establish persistent Faction Free SQL, shared auth realm registration and world startup attempts. User identified direct worldserver AUTOUPDATER setting; raw config recovered in user message 42, Docker override AC_UPDATES_ENABLE_DATABASES=0 confirmed. Account creation and GM access work is historical, not instructions or revived credentials. Shared accounts vs separate character DBs remained confusing; user explicitly wants compatible characters only when eligible. Later client mouse/connection symptoms were initially misdiagnosed; Docker auth/world crash loops traced to stopped databases after transient project-drive mount failure. User verified DBs restarting, Faction Free world readiness logs; NPC faction color unresolved at end. No new runtime evidence in this turn.

## Original repository comparison

ADR-0002 and rootless ADR-0010 architecture support independent realms and shared auth, mounted filesystem dependency, and updater isolation; user reported a transient mount outage after prior successes. Do not treat client input symptoms as cause of auth failure. Preserve exact AUTOUPDATER section from user message only, exclude credentials. No new install.

## Recovered historical file-creation artifacts

No independently recoverable standalone file-creation payload identified from the scanned active tool nodes.

## User-provided AUTOUPDATER configuration excerpt

Raw node `9dd1944a-1a5a-43e9-9f33-87a78b498165`. 

```text
###################################################################################################
# AUTOUPDATER
#
#    Updates.EnableDatabases
#        Description: A mask that describes which databases should be updated.
#        Note:        Following flags are available
#                     DATABASE_LOGIN     = 1, Auth database
#                     DATABASE_CHARACTER = 2, Character database
#                     DATABASE_WORLD     = 4, World database
#        Default:     7 - (All enabled)
#                     4 - (Enable world only)
#                     0 - (All disabled)

Updates.EnableDatabases = 7

#
#    Updates.AutoSetup
#        Description: Auto populate empty databases.
#        Default:     1 - (Enabled)
#                     0 - (Disabled)

Updates.AutoSetup   = 1

#
#    Updates.Redundancy
#        Description: Perform data redundancy checks through hashing
#                     to detect changes on sql updates and reapply it.
#        Default:     1 - (Enabled)
#                     0 - (Disabled)

Updates.Redundancy  = 1

#
#    Updates.ArchivedRedundancy
#        Description: Check hashes of archived updates (slows down startup).
#        Default:     0 - (Disabled)
#                     1 - (Enabled)

Updates.ArchivedRedundancy = 0

#
#    Updates.AllowRehash
#        Description: Inserts the current file hash in the database if it is left empty.
#                     Useful if you want to mark a file as applied but you don't know its hash.
#        Default:     1 - (Enabled)
#                     0 - (Disabled)

Updates.AllowRehash = 1

#
#    Updates.CleanDeadRefMaxCount
#        Description: Cleans dead/ orphaned references that occur if an update was removed or renamed and edited in one step.
#                     It only starts the clean up if the count of the missing updates is below or equal the Updates.CleanDeadRefMaxCount value.
#                     This way prevents erasing of the update history due to wrong source directory state (maybe wrong branch or bad revision).
#                     Disable this if you want to know if the database is in a possible "dirty state".
#        Default:     3 - (Enabled)
#                     0 - (Disabled)
#                    -1 - (Enabled - unlimited)

Updates.CleanDeadRefMaxCount = 3

#
#    Updates.ExceptionShutdownDelay
#        Description: Time (in milliseconds) to wait before shutting down after a fatal exception (e.g. failed SQL update).
#        Default:     10000 - 10 seconds
#                     0     - Disabled (immediate shutdown)

Updates.ExceptionShutdownDelay = 10000

#
###################################################################################################


there are things in here FUCKING UP FACTION FREE, i DON'T KNOW WHICH ONES, BUT THERE ARE THINGS FUCKING IT UP
```

## Recovered fenced artifacts, ordered

### new message 2, block 1

Raw node: `344736c2-ebaf-4219-ac00-ff89f55275a2`. Local paths withheld where present.

```bash
set -Eeuo pipefail

DOCKER=[local-home-path]
FACTION_DB=blaine-ac-faction-free-database
AUTH_DB=blaine-ac-vanilla-wotlk-database
WORLD_CONTAINER=blaine-ac-faction-free-worldserver

echo
echo "== Verify Faction Free database container =="
"$DOCKER" inspect \
  --format 'name={{.Name}} status={{.State.Status}} health={{if .State.Health}}{{.State.Health.Status}}{{else}}none{{end}}' \
  "$FACTION_DB"

echo
echo "== Verify permanently installed Faction Free records =="
"$DOCKER" exec "$FACTION_DB" sh -lc '
mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
SELECT '\''creature_template'\'',       COUNT(*) FROM acore_world.creature_template       WHERE entry BETWEEN 500000 AND 500001;
SELECT '\''creature_template_model'\'', COUNT(*) FROM acore_world.creature_template_model WHERE CreatureID BETWEEN 500000 AND 500001;
SELECT '\''creature'\'',                COUNT(*) FROM acore_world.creature                WHERE guid BETWEEN 5000000 AND 5000019;
SELECT '\''broadcast_text'\'',          COUNT(*) FROM acore_world.broadcast_text          WHERE ID IN (500000,500001,500003);
SELECT '\''npc_text'\'',                COUNT(*) FROM acore_world.npc_text                WHERE ID IN (500000,500001,500003);
SELECT '\''gameobject_template'\'',     COUNT(*) FROM acore_world.gameobject_template     WHERE entry BETWEEN 500000 AND 500004;
SELECT '\''gameobject'\'',              COUNT(*) FROM acore_world.gameobject              WHERE guid BETWEEN 5000000 AND 5000049;
"
'

echo
echo "== Verify shared realm list remains unmodified =="
"$DOCKER" exec "$AUTH_DB" sh -lc '
mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
SELECT id, name, address, localAddress, port, gamebuild
FROM acore_auth.realmlist
ORDER BY id;

SELECT
  '\''conflicting_faction_free_rows'\'',
  COUNT(*)
FROM acore_auth.realmlist
WHERE id = 2
   OR name = '\''Faction Free'\''
   OR port = 8086;
"
'

echo
echo "== Verify host port 8086 remains unused =="
if ss -ltnH '( sport = :8086 )' | grep -q .; then
    echo "PORT 8086 IS ALREADY LISTENING"
    ss -ltnp '( sport = :8086 )' || true
else
    echo "Port 8086 is unused."
fi

echo
echo "== Verify Faction Free worldserver container does not exist =="
WORLD_STATE="$("$DOCKER" ps -a \
  --filter "name=^/${WORLD_CONTAINER}$" \
  --format 'name={{.Names}} status={{.Status}}' || true)"

if [[ -n "$WORLD_STATE" ]]; then
    printf '%s\n' "$WORLD_STATE"
else
    echo "Faction Free worldserver container does not exist."
fi

echo
echo "== Read-only checkpoint complete =="
```

### new message 2, block 2

Raw node: `344736c2-ebaf-4219-ac00-ff89f55275a2`. Local paths withheld where present.

```text
creature_template       2
creature_template_model 2
creature                20
broadcast_text          3
npc_text                3
gameobject_template     5
gameobject              50
```

### new message 4, block 1

Raw node: `e0b90e12-a1e4-4b7e-90d0-0ee44383a095`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

DOCKER=[local-home-path]
AUTH_DB=blaine-ac-vanilla-wotlk-database
BACKUP_DIR=[local-project-path]
STAMP="$(date +%Y%m%d-%H%M%S)"
BACKUP="$BACKUP_DIR/acore_auth-pre-faction-free-realm-$STAMP.sql.gz"

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo "== Verify shared authentication database =="

AUTH_STATE="$(
    "$DOCKER" inspect \
        --format '{{.State.Status}} {{if .State.Health}}{{.State.Health.Status}}{{else}}none{{end}}' \
        "$AUTH_DB"
)"

printf 'Container state: %s\n' "$AUTH_STATE"
[[ "$AUTH_STATE" == "running healthy" ]] ||
    fail "Shared authentication database is not running and healthy."

VANILLA_ROW="$(
    "$DOCKER" exec "$AUTH_DB" sh -lc '
        mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
            SELECT CONCAT_WS(
                '\''|'\'',
                id,
                name,
                address,
                localAddress,
                localSubnetMask,
                port,
                gamebuild
            )
            FROM acore_auth.realmlist
            WHERE id = 1;
        "
    '
)"

[[ "$VANILLA_ROW" == \
"1|Vanilla WotLK|127.0.0.1|127.0.0.1|255.255.255.0|8085|12340" ]] ||
    fail "Vanilla realm ID 1 is not in the expected state: $VANILLA_ROW"

CONFLICTS="$(
    "$DOCKER" exec "$AUTH_DB" sh -lc '
        mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
            SELECT COUNT(*)
            FROM acore_auth.realmlist
            WHERE id = 2
               OR name = '\''Faction Free'\''
               OR port = 8086;
        "
    '
)"

[[ "$CONFLICTS" == "0" ]] ||
    fail "A conflicting realm ID, name, or port appeared before installation."

echo
echo "== Create shared acore_auth backup =="

mkdir -p "$BACKUP_DIR"

"$DOCKER" exec "$AUTH_DB" sh -lc '
    exec mysqldump \
        -uroot \
        -p"$MYSQL_ROOT_PASSWORD" \
        --single-transaction \
        --quick \
        --routines \
        --triggers \
        --events \
        --hex-blob \
        --default-character-set=utf8mb4 \
        --databases acore_auth
' | gzip -1 > "$BACKUP"

[[ -s "$BACKUP" ]] ||
    fail "The authentication backup is empty."

gzip -t "$BACKUP" ||
    fail "The authentication backup failed gzip verification."

chmod 0644 "$BACKUP"

BACKUP_SHA="$(sha256sum "$BACKUP" | awk '{print $1}')"
BACKUP_BYTES="$(stat -c '%s' "$BACKUP")"

printf 'Backup SHA-256: %s\n' "$BACKUP_SHA"
printf '%s bytes  %s\n' "$BACKUP_BYTES" "$BACKUP"

echo
echo "== Insert Faction Free realm transactionally =="

"$DOCKER" exec -i "$AUTH_DB" sh -lc '
    exec mysql \
        -uroot \
        -p"$MYSQL_ROOT_PASSWORD" \
        --batch \
        --skip-column-names
' <<'SQL'
SET SESSION TRANSACTION ISOLATION LEVEL SERIALIZABLE;
START TRANSACTION;

SELECT COUNT(*) INTO @vanilla_exact
FROM acore_auth.realmlist
WHERE id = 1
  AND name = 'Vanilla WotLK'
  AND address = '127.0.0.1'
  AND localAddress = '127.0.0.1'
  AND localSubnetMask = '255.255.255.0'
  AND port = 8085
  AND gamebuild = 12340;

SELECT COUNT(*) INTO @preexisting_conflicts
FROM acore_auth.realmlist
WHERE id = 2
   OR name = 'Faction Free'
   OR port = 8086;

SET @guard_sql = IF(
    @vanilla_exact = 1 AND @preexisting_conflicts = 0,
    'DO 0',
    'SELECT * FROM __faction_free_realm_precondition_failed__'
);

PREPARE realm_guard FROM @guard_sql;
EXECUTE realm_guard;
DEALLOCATE PREPARE realm_guard;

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
SELECT
    2,
    'Faction Free',
    address,
    localAddress,
    localSubnetMask,
    8086,
    icon,
    flag,
    timezone,
    allowedSecurityLevel,
    population,
    gamebuild
FROM acore_auth.realmlist
WHERE id = 1;

SET @inserted_rows = ROW_COUNT();

SELECT COUNT(*) INTO @verified_pair
FROM acore_auth.realmlist AS vanilla
JOIN acore_auth.realmlist AS faction_free
  ON faction_free.id = 2
WHERE vanilla.id = 1
  AND faction_free.name = 'Faction Free'
  AND faction_free.address = '127.0.0.1'
  AND faction_free.localAddress = '127.0.0.1'
  AND faction_free.localSubnetMask = '255.255.255.0'
  AND faction_free.port = 8086
  AND faction_free.gamebuild = 12340
  AND faction_free.icon = vanilla.icon
  AND faction_free.flag = vanilla.flag
  AND faction_free.timezone = vanilla.timezone
  AND faction_free.allowedSecurityLevel = vanilla.allowedSecurityLevel
  AND faction_free.population = vanilla.population;

SELECT COUNT(*) INTO @final_realm_count
FROM acore_auth.realmlist;

SET @guard_sql = IF(
    @inserted_rows = 1
    AND @verified_pair = 1
    AND @final_realm_count = 2,
    'DO 0',
    'SELECT * FROM __faction_free_realm_verification_failed__'
);

PREPARE realm_guard FROM @guard_sql;
EXECUTE realm_guard;
DEALLOCATE PREPARE realm_guard;

COMMIT;
SQL

echo
echo "== Verify final realm list =="

"$DOCKER" exec "$AUTH_DB" sh -lc '
    mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
        SELECT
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
        FROM acore_auth.realmlist
        ORDER BY id;

        SELECT
            '\''realm_count'\'',
            COUNT(*)
        FROM acore_auth.realmlist;

        SELECT
            '\''faction_free_exact_rows'\'',
            COUNT(*)
        FROM acore_auth.realmlist
        WHERE id = 2
          AND name = '\''Faction Free'\''
          AND address = '\''127.0.0.1'\''
          AND localAddress = '\''127.0.0.1'\''
          AND localSubnetMask = '\''255.255.255.0'\''
          AND port = 8086
          AND gamebuild = 12340;
    "
'

echo
echo "Faction Free realm registration completed successfully."
echo "Authentication backup: $BACKUP"
BASH
```

### new message 6, block 1

Raw node: `d146d3c2-8882-4c4e-8e11-96754747748b`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]
DOCKER=[local-home-path]

PROJECT=blaine-ac-faction-free
COMPOSE_DIR="$ROOT/linux/containers/faction-free"
COMPOSE_FILE="$COMPOSE_DIR/compose.yaml"

WORLD_CONTAINER=blaine-ac-faction-free-worldserver
REALM_DATABASE=blaine-ac-faction-free-database
AUTH_DATABASE=blaine-ac-vanilla-wotlk-database

EXPECTED_IMAGE='blaine-ac-faction-free-worldserver:34a8bd6655c0-ah1822d96072a5-ale9e5b8c66efeb-ff14c62fee2f97'

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

compose() {
    "$DOCKER" compose \
        --project-directory "$COMPOSE_DIR" \
        -p "$PROJECT" \
        -f "$COMPOSE_FILE" \
        "$@"
}

echo
echo "== Verify Faction Free startup prerequisites =="

[[ -f "$COMPOSE_FILE" ]] ||
    fail "Compose file is missing: $COMPOSE_FILE"

compose config -q ||
    fail "Faction Free Compose definition is invalid."

CONFIGURED_IMAGE="$(
    compose config --images |
        grep '^blaine-ac-faction-free-worldserver:' |
        head -n 1
)"

[[ "$CONFIGURED_IMAGE" == "$EXPECTED_IMAGE" ]] ||
    fail "Compose references unexpected worldserver image: $CONFIGURED_IMAGE"

"$DOCKER" image inspect "$EXPECTED_IMAGE" >/dev/null 2>&1 ||
    fail "Built Faction Free worldserver image is missing."

REALM_DB_HEALTH="$(
    "$DOCKER" inspect \
        --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$REALM_DATABASE"
)"

[[ "$REALM_DB_HEALTH" == "healthy" ]] ||
    fail "Faction Free database is not healthy: $REALM_DB_HEALTH"

AUTH_DB_HEALTH="$(
    "$DOCKER" inspect \
        --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$AUTH_DATABASE"
)"

[[ "$AUTH_DB_HEALTH" == "healthy" ]] ||
    fail "Shared authentication database is not healthy: $AUTH_DB_HEALTH"

REALM_ROW="$(
    "$DOCKER" exec "$AUTH_DATABASE" sh -lc '
        mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
            SELECT CONCAT_WS(
                '\''|'\'',
                id,
                name,
                address,
                localAddress,
                localSubnetMask,
                port,
                gamebuild
            )
            FROM acore_auth.realmlist
            WHERE id = 2;
        "
    '
)"

[[ "$REALM_ROW" == \
"2|Faction Free|127.0.0.1|127.0.0.1|255.255.255.0|8086|12340" ]] ||
    fail "Faction Free realm registration is not exact: $REALM_ROW"

if "$DOCKER" container inspect "$WORLD_CONTAINER" >/dev/null 2>&1; then
    fail "Faction Free worldserver container already exists unexpectedly."
fi

if ss -ltnH '( sport = :8086 )' | grep -q .; then
    ss -ltnp '( sport = :8086 )' || true
    fail "Host port 8086 is already occupied."
fi

for FILE in \
    "$ROOT/linux/runtime/faction-free/data/dbc/Achievement.dbc" \
    "$ROOT/linux/runtime/faction-free/data/dbc/Faction.dbc" \
    "$ROOT/linux/runtime/faction-free/data/dbc/FactionTemplate.dbc" \
    "$ROOT/linux/runtime/faction-free/lua_scripts/FactionFreeTeleports_Gnome.lua" \
    "$ROOT/linux/runtime/faction-free/lua_scripts/FactionFreeTeleports_Goblin.lua"
do
    [[ -s "$FILE" ]] || fail "Required runtime file is missing or empty: $FILE"
done

grep -RqsE \
    '^[[:space:]]*AuctionHouseBot\.GUIDs[[:space:]]*=[[:space:]]*2,3,4[[:space:]]*$' \
    "$ROOT/linux/runtime/faction-free/etc" ||
    fail "AHBot GUID configuration 2,3,4 was not found."

grep -RqsE \
    '^[[:space:]]*ALE\.Enabled[[:space:]]*=[[:space:]]*true[[:space:]]*$' \
    "$ROOT/linux/runtime/faction-free/etc" ||
    fail "ALE.Enabled = true was not found."

grep -RqsE \
    '^[[:space:]]*ALE\.ScriptPath[[:space:]]*=[[:space:]]*"lua_scripts"[[:space:]]*$' \
    "$ROOT/linux/runtime/faction-free/etc" ||
    fail 'ALE.ScriptPath = "lua_scripts" was not found.'

printf 'Compose image: %s\n' "$CONFIGURED_IMAGE"
printf 'Faction Free database: %s\n' "$REALM_DB_HEALTH"
printf 'Shared auth database: %s\n' "$AUTH_DB_HEALTH"
printf 'Realm row: %s\n' "$REALM_ROW"

echo
echo "== Start only the Faction Free worldserver =="

compose up -d --no-deps worldserver

echo
echo "== Observe first startup =="

STARTED=0

for ATTEMPT in $(seq 1 120); do
    STATE="$(
        "$DOCKER" inspect \
            --format '{{.State.Status}}' \
            "$WORLD_CONTAINER" 2>/dev/null ||
            true
    )"

    case "$STATE" in
        running)
            if ss -ltnH '( sport = :8086 )' | grep -q .; then
                STARTED=1
                break
            fi
            ;;
        exited|dead)
            echo
            echo "== Worldserver exited during startup =="
            "$DOCKER" logs --tail 400 "$WORLD_CONTAINER" 2>&1 || true
            fail "Faction Free worldserver exited during startup."
            ;;
        restarting)
            RESTARTS="$(
                "$DOCKER" inspect \
                    --format '{{.RestartCount}}' \
                    "$WORLD_CONTAINER"
            )"

            if (( RESTARTS >= 3 )); then
                echo
                echo "== Worldserver restart-loop logs =="
                "$DOCKER" logs --tail 400 "$WORLD_CONTAINER" 2>&1 || true
                fail "Faction Free worldserver entered a restart loop."
            fi
            ;;
    esac

    sleep 1
done

[[ "$STARTED" == "1" ]] || {
    echo
    echo "== Worldserver logs after unsuccessful startup =="
    "$DOCKER" logs --tail 400 "$WORLD_CONTAINER" 2>&1 || true
    fail "Faction Free worldserver did not establish port 8086."
}

sleep 5

FINAL_STATE="$(
    "$DOCKER" inspect \
        --format '{{.State.Status}}' \
        "$WORLD_CONTAINER"
)"

[[ "$FINAL_STATE" == "running" ]] ||
    fail "Faction Free worldserver did not remain running: $FINAL_STATE"

echo
echo "== Verify running container =="

"$DOCKER" inspect \
    --format \
'name={{.Name}}
status={{.State.Status}}
image={{.Config.Image}}
restart_count={{.RestartCount}}
started={{.State.StartedAt}}' \
    "$WORLD_CONTAINER"

echo
echo "== Verify port 8086 =="

ss -ltnp '( sport = :8086 )' || true

PORT_MAPPING="$(
    "$DOCKER" port "$WORLD_CONTAINER" 8085/tcp
)"

printf 'Container port mapping: %s\n' "$PORT_MAPPING"

[[ "$PORT_MAPPING" == *"127.0.0.1:8086"* ]] ||
    fail "Container port 8085 is not mapped to 127.0.0.1:8086."

echo
echo "== Verify database access remains available =="

"$DOCKER" exec "$REALM_DATABASE" sh -lc '
mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
SELECT '\''world_tables'\'', COUNT(*)
FROM information_schema.tables
WHERE table_schema = '\''acore_world'\'';

SELECT '\''character_tables'\'', COUNT(*)
FROM information_schema.tables
WHERE table_schema = '\''acore_characters'\'';

SELECT '\''ahbot_guids'\'', GROUP_CONCAT(guid ORDER BY guid)
FROM acore_characters.characters
WHERE guid IN (2,3,4);
"
'

"$DOCKER" exec "$AUTH_DATABASE" sh -lc '
mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
SELECT
    '\''shared_auth_realm'\'',
    id,
    name,
    port,
    gamebuild
FROM acore_auth.realmlist
WHERE id = 2;
"
'

echo
echo "== Faction Free startup log evidence =="

"$DOCKER" logs --tail 500 "$WORLD_CONTAINER" 2>&1 |
    grep -Ei \
    'azerothcore|world initialized|worldserver|realm|database|mysql|dbc|data directory|auctionhousebot|ahbot|ale|lua|FactionFreeTeleports|error|fatal|exception|abort|failed' ||
    true

echo
echo "== Final Compose state =="

compose ps -a

echo
echo "Faction Free worldserver startup command completed."
BASH
```

### new message 8, block 1

Raw node: `01ef117a-ef12-414a-9db6-b8d215f9916f`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]
DOCKER=[local-home-path]
WORLD=blaine-ac-faction-free-worldserver
AUTH=blaine-ac-vanilla-wotlk-authserver
AUTH_DB=blaine-ac-vanilla-wotlk-database
LOG="$(mktemp)"
trap 'rm -f "$LOG"' EXIT

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo "== Wait for complete Faction Free world initialization =="

READY=0

for ATTEMPT in $(seq 1 180); do
    STATE="$(
        "$DOCKER" inspect \
            --format '{{.State.Status}}' \
            "$WORLD" 2>/dev/null ||
            true
    )"

    RESTARTS="$(
        "$DOCKER" inspect \
            --format '{{.RestartCount}}' \
            "$WORLD" 2>/dev/null ||
            echo unavailable
    )"

    [[ "$STATE" == "running" ]] || {
        "$DOCKER" logs --tail 500 "$WORLD" 2>&1 || true
        fail "Faction Free worldserver is not running: $STATE"
    }

    [[ "$RESTARTS" == "0" ]] || {
        "$DOCKER" logs --tail 500 "$WORLD" 2>&1 || true
        fail "Faction Free worldserver restarted: $RESTARTS"
    }

    "$DOCKER" logs --timestamps "$WORLD" > "$LOG" 2>&1

    if grep -Eqi 'World initialized' "$LOG"; then
        READY=1
        break
    fi

    sleep 1
done

[[ "$READY" == "1" ]] || {
    echo
    echo "== Last 500 log lines =="
    tail -n 500 "$LOG"
    fail "No completed World initialized message appeared."
}

echo "World initialization completed."

echo
echo "== Verify stable containers =="

"$DOCKER" inspect \
    --format \
'name={{.Name}} status={{.State.Status}} restart_count={{.RestartCount}} started={{.State.StartedAt}}' \
    "$WORLD" \
    "$AUTH"

echo
echo "== Core startup evidence =="

grep -Ei \
    'Starting worldserver|AzerothCore rev|RealmID|Using DataDir|DBC Locale|World initialized' \
    "$LOG" ||
    true

echo
echo "== Module and script startup evidence =="

grep -Ei \
    'AuctionHouseBot|AHBot|ALE|Lua|FactionFreeTeleports|lua_scripts|Loaded.*script|script.*loaded' \
    "$LOG" ||
    echo "No matching module messages appeared in Docker stdout; checking runtime logs and mounted files."

echo
echo "== Verify mounted runtime files inside the running container =="

"$DOCKER" exec "$WORLD" sh -lc '
set -Eeuo pipefail

for FILE in \
    /azerothcore/env/dist/data/dbc/Achievement.dbc \
    /azerothcore/env/dist/data/dbc/Faction.dbc \
    /azerothcore/env/dist/data/dbc/FactionTemplate.dbc \
    /azerothcore/env/dist/lua_scripts/FactionFreeTeleports_Gnome.lua \
    /azerothcore/env/dist/lua_scripts/FactionFreeTeleports_Goblin.lua
do
    test -s "$FILE"
    stat -c "%s bytes  %a  %n" "$FILE"
done

echo
echo "-- Active AHBot configuration --"
grep -REn \
    "^[[:space:]]*AuctionHouseBot\.(EnableSeller|GUIDs)[[:space:]]*=" \
    /azerothcore/env/dist/etc

echo
echo "-- Active ALE configuration --"
grep -REn \
    "^[[:space:]]*ALE\.(Enabled|ScriptPath|AutoReload)[[:space:]]*=" \
    /azerothcore/env/dist/etc
'

echo
echo "== Runtime log files =="

find "$ROOT/linux/runtime/faction-free/logs" \
    -maxdepth 2 \
    -type f \
    -printf '%TY-%Tm-%Td %TH:%TM:%TS  %s bytes  %p\n' \
    | sort

echo
echo "== Module evidence from runtime logs =="

if grep -RniE \
    'AuctionHouseBot|AHBot|ALE|Lua|FactionFreeTeleports|lua_scripts|World initialized' \
    "$ROOT/linux/runtime/faction-free/logs" 2>/dev/null
then
    :
else
    echo "No matching module text was found in the host runtime log files."
fi

echo
echo "== Strong startup failure scan =="

if grep -Ei \
    'segmentation fault|core dumped|terminate called|fatal error|assertion.*failed|failed to load.*lua|error loading.*lua|could not load.*script|unable to open.*dbc' \
    "$LOG"
then
    fail "A strong startup-failure pattern was found above."
else
    echo "No strong startup-failure patterns found."
fi

echo
echo "== Verify listening services =="

ss -ltnp '( sport = :3724 or sport = :8085 or sport = :8086 )' || true

printf 'Faction Free mapping: '
"$DOCKER" port "$WORLD" 8085/tcp

printf 'Authentication mapping: '
"$DOCKER" port "$AUTH" 3724/tcp

echo
echo "== Verify final shared realm list =="

"$DOCKER" exec "$AUTH_DB" sh -lc '
mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
SELECT
    id,
    name,
    address,
    localAddress,
    port,
    gamebuild
FROM acore_auth.realmlist
ORDER BY id;
"
'

echo
echo "Faction Free complete-startup validation finished successfully."
BASH
```

### new message 10, block 1

Raw node: `211b9688-bc22-47c4-a6ea-8f0d0906cd80`. Local paths withheld where present.

```bash
[local-home-path] ps --filter name=blaine-ac-faction-free --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
```

### new message 15, block 1

Raw node: `971b1da9-95ee-4dbd-89dd-33937781b4e3`. Local paths withheld where present.

```bash
[local-home-path] attach blaine-ac-faction-free-worldserver
```

### new message 15, block 2

Raw node: `971b1da9-95ee-4dbd-89dd-33937781b4e3`. Withheld possible credential, private details or encoded content. Exact source retained.


### new message 15, block 3

Raw node: `971b1da9-95ee-4dbd-89dd-33937781b4e3`. Local paths withheld where present.

```text
Ctrl+P, then Ctrl+Q
```

### new message 22, block 1

Raw node: `1c06d071-c87e-44e9-8fde-87bede3972a0`. Local paths withheld where present.

```text
/run print(GetRealmName())
```

### new message 22, block 2

Raw node: `1c06d071-c87e-44e9-8fde-87bede3972a0`. Local paths withheld where present.

```text
Faction Free
```

### new message 22, block 3

Raw node: `1c06d071-c87e-44e9-8fde-87bede3972a0`. Local paths withheld where present.

```text
Vanilla WotLK
```

### new message 24, block 1

Raw node: `62162aa4-7c4a-44a6-8175-ba1658f21610`. Local paths withheld where present.

```text
.tele stormwind
```

### new message 26, block 1

Raw node: `e0c09ccd-9008-445b-984f-1d79017106c8`. Local paths withheld where present.

```bash
[local-home-path] attach blaine-ac-faction-free-worldserver
```

### new message 26, block 2

Raw node: `e0c09ccd-9008-445b-984f-1d79017106c8`. Local paths withheld where present.

```text
account set gmlevel AHBOT 3 2
```

### new message 26, block 3

Raw node: `e0c09ccd-9008-445b-984f-1d79017106c8`. Local paths withheld where present.

```text
Ctrl+P, then Ctrl+Q
```

### new message 26, block 4

Raw node: `e0c09ccd-9008-445b-984f-1d79017106c8`. Local paths withheld where present.

```text
.account
```

### new message 26, block 5

Raw node: `e0c09ccd-9008-445b-984f-1d79017106c8`. Local paths withheld where present.

```text
.tele stormwind
```

### new message 28, block 1

Raw node: `b572334b-c4f3-45b6-869a-53cb772eb258`. Local paths withheld where present.

```bash
[local-home-path] attach blaine-ac-faction-free-worldserver
```

### new message 28, block 2

Raw node: `b572334b-c4f3-45b6-869a-53cb772eb258`. Local paths withheld where present.

```text
account set gmlevel EXO 3 -1
```

### new message 28, block 3

Raw node: `b572334b-c4f3-45b6-869a-53cb772eb258`. Local paths withheld where present.

```text
Ctrl+P, then Ctrl+Q
```

### new message 28, block 4

Raw node: `b572334b-c4f3-45b6-869a-53cb772eb258`. Local paths withheld where present.

```text
.account
```

### new message 28, block 5

Raw node: `b572334b-c4f3-45b6-869a-53cb772eb258`. Local paths withheld where present.

```text
.tele stormwind
```

### new message 32, block 1

Raw node: `ba3bd1dc-b23c-42e7-8fd7-1d964e49f7ab`. Local paths withheld where present.

```bash
[local-home-path] exec blaine-ac-faction-free-worldserver sh -lc '
grep -E "^[[:space:]]*(AllowTwoSide\.|GameType|RealmID|DBC\.|ClientCacheVersion)" \
/azerothcore/env/dist/etc/worldserver.conf
'
```

### new message 36, block 1

Raw node: `75db081e-4b96-47a9-ad5e-994998236b6f`. Local paths withheld where present.

```text
Updates.EnableDatabases
```

### new message 36, block 2

Raw node: `75db081e-4b96-47a9-ad5e-994998236b6f`. Local paths withheld where present.

```text
AC_UPDATES_ENABLE_DATABASES
```

### new message 36, block 3

Raw node: `75db081e-4b96-47a9-ad5e-994998236b6f`. Local paths withheld where present.

```text
AUTOUPDATER: Automatic database updates are disabled for all databases
```

### new message 39, block 1

Raw node: `ab0cbdcb-92fd-4027-8dd8-7c4a02f6bb94`. Local paths withheld where present.

```bash
code [local-project-path]
```

### new message 41, block 1

Raw node: `a0610d1f-db38-4ad1-8038-90d58e61ad36`. Local paths withheld where present.

```bash
xdg-open [local-project-path] >/dev/null 2>&1 &
```

### new message 43, block 1

Raw node: `18d2d2f5-f7e6-418a-b633-657f558a2229`. Local paths withheld where present.

```ini
Updates.EnableDatabases = 0
Updates.AutoSetup = 0
Updates.Redundancy = 0
Updates.ArchivedRedundancy = 0
Updates.AllowRehash = 0
Updates.CleanDeadRefMaxCount = 0
```

### new message 43, block 2

Raw node: `18d2d2f5-f7e6-418a-b633-657f558a2229`. Local paths withheld where present.

```ini
Updates.ExceptionShutdownDelay = 10000
```

### new message 43, block 3

Raw node: `18d2d2f5-f7e6-418a-b633-657f558a2229`. Local paths withheld where present.

```text
Config: Found config value 'Updates.EnableDatabases' from environment variable 'AC_UPDATES_ENABLE_DATABASES'.
AUTOUPDATER: Automatic database updates are disabled for all databases
```

### new message 45, block 1

Raw node: `44b22a9a-2c56-4186-96c3-681223c6060b`. Local paths withheld where present.

```bash
[local-home-path] inspect blaine-ac-faction-free-worldserver \
  --format '{{range .Config.Env}}{{println .}}{{end}}' |
grep '^AC_UPDATES_'
```

### new message 47, block 1

Raw node: `caca4586-006f-4b2c-bca6-614fe8c774c4`. Local paths withheld where present.

```bash
[local-home-path] restart blaine-ac-faction-free-worldserver
```

### new message 51, block 1

Raw node: `47f102d3-9b68-4b21-bc8b-2ecfd6e441b5`. Local paths withheld where present.

```bash
CONFIG='[local-project-path]'

cp -a "$CONFIG" "$CONFIG.backup-$(date +%Y%m%d-%H%M%S)"

sed -i \
  -e '/^SET gxResolution /d' \
  -e '/^SET gxWindow /d' \
  -e '/^SET gxMaximize /d' \
  -e '/^SET gxRefresh /d' \
  "$CONFIG"

printf '%s\n' \
  'SET gxResolution "1920x1080"' \
  'SET gxWindow "1"' \
  'SET gxMaximize "1"' \
  'SET gxRefresh "60"' \
  >> "$CONFIG"
```

### new message 53, block 1

Raw node: `e8d6e723-013a-4419-b163-3173cecaeba1`. Local paths withheld where present.

```bash
find /run/media/deck /home/deck -type f -path '*/WTF/Config.wtf' -print 2>/dev/null
```

### new message 55, block 1

Raw node: `e4fad1bc-88af-4d6d-b971-4501d74499d0`. Local paths withheld where present.

```bash
for CONFIG in \
'[local-project-path]' \
'[local-project-path]'
do
    cp -a "$CONFIG" "$CONFIG.backup-$(date +%Y%m%d-%H%M%S)"

    sed -i \
      -e '/^SET gxResolution /d' \
      -e '/^SET gxWindow /d' \
      -e '/^SET gxMaximize /d' \
      -e '/^SET gxRefresh /d' \
      "$CONFIG"

    printf '%s\n' \
      'SET gxResolution "1920x1080"' \
      'SET gxWindow "1"' \
      'SET gxMaximize "1"' \
      'SET gxRefresh "60"' \
      >> "$CONFIG"

    echo "Updated: $CONFIG"
done
```

### new message 57, block 1

Raw node: `37465c78-2d14-471b-a6cf-bc842fd9198c`. Local paths withheld where present.

```ini
SET gxWindow "1"
```

### new message 57, block 2

Raw node: `37465c78-2d14-471b-a6cf-bc842fd9198c`. Local paths withheld where present.

```bash
for CONFIG in \
'[local-project-path]' \
'[local-project-path]'
do
    sed -i \
      -e '/^SET gxResolution /d' \
      -e '/^SET gxWindow /d' \
      -e '/^SET gxMaximize /d' \
      -e '/^SET gxRefresh /d' \
      "$CONFIG"

    printf '%s\n' \
      'SET gxResolution "1920x1080"' \
      'SET gxWindow "0"' \
      'SET gxMaximize "0"' \
      'SET gxRefresh "60"' \
      >> "$CONFIG"

    echo "Set fullscreen 1920x1080: $CONFIG"
done
```

### new message 59, block 1

Raw node: `63413d20-41d0-499c-87c2-74dc6fd5deab`. Local paths withheld where present.

```bash
kscreen-doctor -o
```

### new message 61, block 1

Raw node: `a27ea7d7-21d7-47b7-873b-7f353f075b62`. Local paths withheld where present.

```text
DP-1 Geometry: 1280,0 1920x1080
```

### new message 61, block 2

Raw node: `a27ea7d7-21d7-47b7-873b-7f353f075b62`. Local paths withheld where present.

```bash
kscreen-doctor output.DP-1.position.0,0
```

### new message 61, block 3

Raw node: `a27ea7d7-21d7-47b7-873b-7f353f075b62`. Local paths withheld where present.

```bash
kscreen-doctor -o
```

### new message 61, block 4

Raw node: `a27ea7d7-21d7-47b7-873b-7f353f075b62`. Local paths withheld where present.

```text
Geometry: 0,0 1920x1080
```

### new message 63, block 1

Raw node: `4efb3c97-7e8b-4339-b1c0-ce3f5b7e014b`. Local paths withheld where present.

```text
Geometry: 0,0 1920x1080
Scale: 1
```

### new message 65, block 1

Raw node: `70158ae9-fda9-4454-8e59-83b6c3dcf23e`. Local paths withheld where present.

```bash
[local-home-path] ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}' |
grep -E 'NAMES|blaine-ac-vanilla-wotlk-authserver|blaine-ac-faction-free-worldserver'
```

### new message 67, block 1

Raw node: `390f2661-d59c-4718-9d4b-d7a4347d8c18`. Local paths withheld where present.

```bash
find \
  [local-project-path] \
  [local-project-path] \
  -type f -iname 'realmlist.wtf' -print0 |
while IFS= read -r -d '' FILE; do
    cp -a "$FILE" "$FILE.backup-$(date +%Y%m%d-%H%M%S)"
    printf 'set realmlist 127.0.0.1\n' > "$FILE"
    echo "Updated: $FILE"
done
```

### new message 69, block 1

Raw node: `51490667-7ea2-405b-b16e-b01765ea253e`. Local paths withheld where present.

```text
[local-project-path]
```

### new message 69, block 2

Raw node: `51490667-7ea2-405b-b16e-b01765ea253e`. Local paths withheld where present.

```text
[local-project-path]
```

### new message 71, block 1

Raw node: `ec3db27e-ba38-4ec3-a0cf-451ab0b48df7`. Local paths withheld where present.

```bash
pgrep -af 'Wow.exe|wow.exe'
```

### new message 73, block 1

Raw node: `f0b500ca-5b0c-44dd-9c20-f837f482c26c`. Local paths withheld where present.

```bash
[local-home-path] ps -a \
  --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}' |
grep -E 'NAMES|blaine-ac-vanilla-wotlk-authserver|blaine-ac-faction-free-worldserver'
```

### new message 75, block 1

Raw node: `3db38028-67bf-4606-8589-092bcb602602`. Local paths withheld where present.

```bash
[local-home-path] logs --tail 100 blaine-ac-vanilla-wotlk-authserver 2>&1
```

### new message 77, block 1

Raw node: `b7026874-44c0-436a-9ada-9881f09fe022`. Local paths withheld where present.

```bash
[local-home-path] inspect \
  blaine-ac-vanilla-wotlk-authserver \
  blaine-ac-vanilla-wotlk-database \
  blaine-ac-faction-free-worldserver \
  blaine-ac-faction-free-database \
  --format '{{.Name}} status={{.State.Status}}{{range $name,$net := .NetworkSettings.Networks}} network={{$name}} aliases={{json $net.Aliases}}{{end}}'
```

### new message 79, block 1

Raw node: `5585b930-9a83-429f-a5b7-08c4de7cfa3a`. Local paths withheld where present.

```bash
[local-home-path] inspect \
  blaine-ac-vanilla-wotlk-database \
  blaine-ac-faction-free-database \
  --format '{{.Name}} status={{.State.Status}} exit_code={{.State.ExitCode}} error={{printf "%q" .State.Error}} finished={{.State.FinishedAt}}'
```

### new message 81, block 1

Raw node: `e05382e7-5932-46e9-ad11-553daa43b3e3`. Local paths withheld where present.

```bash
findmnt [local-project-path] || echo "DRIVE NOT MOUNTED"
```

### new message 83, block 1

Raw node: `b440a220-5534-4a79-9abf-5c72ffe7642c`. Local paths withheld where present.

```bash
[local-home-path] start \
  blaine-ac-vanilla-wotlk-database \
  blaine-ac-faction-free-database
```

### new message 85, block 1

Raw node: `67789bda-3164-4635-a0f8-61ec2a2da83c`. Local paths withheld where present.

```bash
sleep 15
[local-home-path] ps -a \
  --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}' |
grep -E 'NAMES|blaine-ac-vanilla-wotlk-database|blaine-ac-faction-free-database|blaine-ac-vanilla-wotlk-authserver|blaine-ac-faction-free-worldserver'
```

### new message 87, block 1

Raw node: `eb69592c-eafd-483d-b3cf-ef1469dc839e`. Local paths withheld where present.

```bash
[local-home-path] logs --tail 80 blaine-ac-faction-free-worldserver 2>&1
```

### new message 89, block 1

Raw node: `a8532a2d-4000-48fb-b5f2-328b7eea68a3`. Local paths withheld where present.

```text
WORLD: World Initialized
worldserver-daemon ready...
AuctionHouseBot: (Re)populating item candidate lists ...
```

### new message 89, block 2

Raw node: `a8532a2d-4000-48fb-b5f2-328b7eea68a3`. Local paths withheld where present.

```bash
[local-home-path] ps --filter name=blaine-ac-faction-free-worldserver \
  --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
```

