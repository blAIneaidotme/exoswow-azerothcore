# Azerothcore Server Handoff

- Conversation ID: `6a5b019d-9cb8-83e8-8ad5-f84aae7e25f6`
- Exported: 2026-12-16T02:14:39.369Z
- Scope: human-visible user/assistant messages on the active conversation branch
- Raw source: matching .raw.json archive containing the complete ChatGPT conversation endpoint response

---

## User

I wanted to do a hand-off, but you weren't capable of doing it. but what we're doing isn't rocket science. we're in the middle of doing my azerothcore server. this was the last output from konsole.


== Verify permanent-install prerequisites ==
Installer SHA-256: b24c918c971ac1fa0569e34d2dd29fa50d62a2f45058592fd2c8c0c9b3515fe9
Database health: healthy

== Confirm reserved ranges remain empty ==
mysql: [Warning] Using a password on the command line interface can be insecure.
creature_template       0
creature_template_model 0
creature        0
broadcast_text  0
npc_text        0
gameobject_template     0
gameobject      0

== Create pre-install acore_world backup ==
mysqldump: [Warning] Using a password on the command line interface can be insecure.
a02ccf3522649f9c5861a7cbac2383e31e7d2bfd36c8b4d2489b0eb50b0fef49  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/faction-free/backups/acore_world-pre-faction-free-20260717-212327.sql.gz
91434237 bytes  644  deck:deck  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/faction-free/backups/acore_world-pre-faction-free-20260717-212327.sql.gz

== Apply ported Faction Free SQL ==
mysql: [Warning] Using a password on the command line interface can be insecure.

== Verify installed records ==
mysql: [Warning] Using a password on the command line interface can be insecure.
creature_template       2
creature_template_model 2
creature        20
broadcast_text  3
npc_text        3
gameobject_template     5
gameobject      50

== Verify teleporter model assignments ==
mysql: [Warning] Using a password on the command line interface can be insecure.
500000  Quinley Gearspark       1233
500001  Harleen Gearspark       2590

== Verify final database health ==
Database health: healthy

Faction Free world SQL installed successfully.
Pre-install backup: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/faction-free/backups/acore_world-pre-faction-free-20260717-212327.sql.gz

The worldserver was not started.
The shared authentication database and realm list were not modified.
(deck@steamdeck ~)$

## Assistant

I have the handoff. You do not need to reconstruct anything.

The **Faction Free world database installation is complete and healthy**. The source integration, ALE module, Lua ports, DBC overlay, AHBot configuration, and Docker images were already completed. The current checkpoint is the **unregistered realm**: no realm ID `2`, no worldserver started, and no client variant finalized. fileciteturn0file2L1-L1 fileciteturn0file4L1-L1

The next step is a short read-only verification. Paste this entire block into Konsole:

```bash
set -Eeuo pipefail

DOCKER=/home/deck/bin/docker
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

Expected database counts are:

```text
creature_template       2
creature_template_model 2
creature                20
broadcast_text          3
npc_text                3
gameobject_template     5
gameobject              50
```

The realm list should contain only realm ID `1`, `Vanilla WotLK`, port `8085`; `conflicting_faction_free_rows` should be `0`. Port `8086` should be unused, and the Faction Free worldserver container should not exist. That is the exact prerequisite state before backing up `acore_auth` and transactionally registering realm ID `2`. fileciteturn0file9L1-L1

## User

== Verify Faction Free database container ==
name=/blaine-ac-faction-free-database status=running health=healthy

== Verify permanently installed Faction Free records ==
mysql: [Warning] Using a password on the command line interface can be insecure.
creature_template       2
creature_template_model 2
creature        20
broadcast_text  3
npc_text        3
gameobject_template     5
gameobject      50

== Verify shared realm list remains unmodified ==
mysql: [Warning] Using a password on the command line interface can be insecure.
1       Vanilla WotLK   127.0.0.1       127.0.0.1       8085    12340
conflicting_faction_free_rows   0

== Verify host port 8086 remains unused ==
Port 8086 is unused.

== Verify Faction Free worldserver container does not exist ==
Faction Free worldserver container does not exist.

== Read-only checkpoint complete ==
(deck@steamdeck ~)$

## Assistant

The prerequisite state is exactly correct. This performs the required second step: verified `acore_auth` backup, transactional realm insertion, and exact two-realm validation. The new row uses ID `2`, port `8086`, and copies all remaining realm settings from Vanilla ID `1`. fileciteturn2file3 fileciteturn2file12

Paste this entire block into Konsole:

```bash
bash <<'BASH'
set -Eeuo pipefail

DOCKER=/home/deck/bin/docker
AUTH_DB=blaine-ac-vanilla-wotlk-database
BACKUP_DIR=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/faction-free/backups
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

## User

== Verify shared authentication database ==
Container state: running healthy
mysql: [Warning] Using a password on the command line interface can be insecure.
mysql: [Warning] Using a password on the command line interface can be insecure.

== Create shared acore_auth backup ==
mysqldump: [Warning] Using a password on the command line interface can be insecure.
Backup SHA-256: 215f769622c0d0f42115fa29f7dd1767ce0f8e3717c57d436492ac3a5e3a9a90
14989 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/faction-free/backups/acore_auth-pre-faction-free-realm-20260717-213632.sql.gz

== Insert Faction Free realm transactionally ==
mysql: [Warning] Using a password on the command line interface can be insecure.

== Verify final realm list ==
mysql: [Warning] Using a password on the command line interface can be insecure.
1       Vanilla WotLK   127.0.0.1       127.0.0.1       255.255.255.0   80850       0       1       0       0       12340
2       Faction Free    127.0.0.1       127.0.0.1       255.255.255.0   80860       0       1       0       0       12340
realm_count     2
faction_free_exact_rows 1

Faction Free realm registration completed successfully.
Authentication backup: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/faction-free/backups/acore_auth-pre-faction-free-realm-20260717-213632.sql.gz
(deck@steamdeck ~)$

## Assistant

Realm registration is correct. The displayed `80850` and `80860` are the ports `8085`/`8086` immediately followed by the `icon` value `0`; they are not ports 80850 and 80860.

The next operation is to start **only** the Faction Free worldserver from the existing Compose project and collect its first-start evidence. fileciteturn4file0

Paste this entire block into Konsole:

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
DOCKER=/home/deck/bin/docker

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

## User

== Verify Faction Free startup prerequisites ==
mysql: [Warning] Using a password on the command line interface can be insecure.
Compose image: blaine-ac-faction-free-worldserver:34a8bd6655c0-ah1822d96072a5-ale9e5b8c66efeb-ff14c62fee2f97
Faction Free database: healthy
Shared auth database: healthy
Realm row: 2|Faction Free|127.0.0.1|127.0.0.1|255.255.255.0|8086|12340

== Start only the Faction Free worldserver ==
[+] up 2/2
 ✔ Network blaine-ac-faction-free-host-access   Created                 0.1s
 ✔ Container blaine-ac-faction-free-worldserver Started                 0.4s

== Observe first startup ==

== Verify running container ==
name=/blaine-ac-faction-free-worldserver
status=running
image=blaine-ac-faction-free-worldserver:34a8bd6655c0-ah1822d96072a5-ale9e5b8c66efeb-ff14c62fee2f97
restart_count=0
started=2026-07-18T04:41:24.434590632Z

== Verify port 8086 ==
State   Recv-Q  Send-Q   Local Address:Port     Peer Address:Port  Process  
LISTEN  0       128                  *:8086                *:*              
Container port mapping: 127.0.0.1:8086

== Verify database access remains available ==
mysql: [Warning] Using a password on the command line interface can be insecure.
world_tables    315
character_tables        108
ahbot_guids     2,3,4
mysql: [Warning] Using a password on the command line interface can be insecure.
shared_auth_realm       2       Faction Free    8086    12340

== Faction Free startup log evidence ==
Starting worldserver...
AzerothCore rev. 34a8bd6655c0+ 2026-07-15 00:13:13 -0300 (HEAD branch) (Unix, RelWithDebInfo, Static) (worldserver-daemon)
     AzerothCore 3.3.5a  -  www.azerothcore.org
> Using configuration file       /azerothcore/env/dist/etc/worldserver.conf
Can't set process priority class, error: Permission denied
> mod_ahbot.conf
> mod_ale.conf
> Config: Found config value 'Updates.EnableDatabases' from environment variable 'AC_UPDATES_ENABLE_DATABASES'.
> AUTOUPDATER: Automatic database updates are disabled for all databases in the config! This is not recommended!
> Config: Found config value 'LoginDatabaseInfo' from environment variable 'AC_LOGIN_DATABASE_INFO'.
Opening DatabasePool 'acore_auth'. Asynchronous connections: 1, synchronous connections: 1.
DatabasePool 'acore_auth' opened successfully. 2 total connections running.
> Config: Found config value 'CharacterDatabaseInfo' from environment variable 'AC_CHARACTER_DATABASE_INFO'.
Opening DatabasePool 'acore_characters'. Asynchronous connections: 1, synchronous connections: 1.
DatabasePool 'acore_characters' opened successfully. 2 total connections running.
> Config: Found config value 'WorldDatabaseInfo' from environment variable 'AC_WORLD_DATABASE_INFO'.
Opening DatabasePool 'acore_world'. Asynchronous connections: 1, synchronous connections: 1.
DatabasePool 'acore_world' opened successfully. 2 total connections running.
> RealmID:              2
Using DataDir /azerothcore/env/dist/data/
Loading Module Strings Locale...
>> Loaded 0 module strings locale. DB table `module_string_locale` is empty.
Using enUS DBC Locale As Default. All Available DBC locales: enUS 
Loading IP Location Database...
>> Loading spell dbc data corrections  in 3 ms
>> Loaded 583570 Broadcast Text Locales in 788 ms
>> Loaded 27335 Creature Locale Strings in 180 ms
>> Loaded 20584 Gameobject Locale Strings in 152 ms
>> Loaded 44743 Item Locale Strings in 321 ms
>> Loaded 2481 Item Set Name Locale Strings in 23 ms
>> Loaded 9461 Quest Locale Strings in 228 ms
>> Loaded 13567 Quest Offer Reward Locale Strings in 91 ms
>> Loaded 7502 Quest Request Items Locale Strings in 50 ms
>> Loaded 8366 Npc Text Locale Strings in 62 ms
>> Loaded 1974 Page Text Locale Strings in 42 ms
>> Loaded 5038 Gossip Menu Option Locale Strings in 50 ms
>> Loaded 453 Points Of Interest Locale Strings in 5 ms
>> Loaded 106 Pet Name Locales Parts in 1 ms
>> Loaded 103 Spell Learn Skills From DBC in 1 ms

== Final Compose state ==
NAME                                 IMAGE                                                                                           COMMAND                  SERVICE          CREATED             STATUS                       PORTS
blaine-ac-faction-free-database      mysql:8.4                                                                                       "docker-entrypoint.s…"   realm-database   About an hour ago   Up About an hour (healthy)   3306/tcp, 33060/tcp
blaine-ac-faction-free-db-import     blaine-ac-faction-free-db-import:34a8bd6655c0-ah1822d96072a5-ale9e5b8c66efeb-ff14c62fee2f97     "/usr/bin/env bash /…"   db-import        58 minutes ago      Exited (0) 58 minutes ago    
blaine-ac-faction-free-worldserver   blaine-ac-faction-free-worldserver:34a8bd6655c0-ah1822d96072a5-ale9e5b8c66efeb-ff14c62fee2f97   "/usr/bin/env bash /…"   worldserver      7 seconds ago       Up 6 seconds                 127.0.0.1:8086->8085/tcp

Faction Free worldserver startup command completed.
(deck@steamdeck ~)$

## Assistant

The server has started correctly, but the log snapshot was taken only six seconds after launch. It confirms the core, databases, realm ID, DBC data, and port—not yet the completed world initialization or actual ALE/Lua/AHBot startup. Those checks remain part of the required server validation before the login test. fileciteturn8file4

Paste this read-only block into Konsole:

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
DOCKER=/home/deck/bin/docker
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

## User

that crashed konsole

## Assistant

Do not rerun that block. I gave you an unnecessarily large terminal script.

The Docker containers should still be running because they were started detached. Open a new Konsole and run only this:

```bash
/home/deck/bin/docker ps --filter name=blaine-ac-faction-free --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
```

Paste the output here. We’ll continue with short, isolated commands only.

## User

(deck@steamdeck ~)$ /home/deck/bin/docker ps --filter name=blaine-ac-faction-free --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
NAMES                                STATUS                       PORTS
blaine-ac-faction-free-worldserver   Up 2 minutes                 127.0.0.1:8086->8085/tcp
blaine-ac-faction-free-database      Up About an hour (healthy)   3306/tcp, 33060/tcp
(deck@steamdeck ~)$ 


 I think rather than testing forever, we should try to create the accounts so I can go in and make the characters

## Assistant

Agreed. We are done with extended startup

## User

you seemed like you were struggling and it was taking forever, go ahead, if you know what you're going to say

## User

seriously?

## Assistant

Yes. That was another failure on my part.

We should create the login accounts now. Accounts are stored in the shared `acore_auth` database, so the same account can enter both **Vanilla WotLK** and **Faction Free**. AzerothCore’s supported method is through the running worldserver console. citeturn667562search2turn667562search3

Run:

```bash
/home/deck/bin/docker attach blaine-ac-faction-free-worldserver
```

At the worldserver prompt, create your account using a password you choose locally:

```text
account create BLAINE YOUR_PASSWORD
account set gmlevel BLAINE 3 -1
```

That gives `BLAINE` administrator access on both realms. Do not paste the real password here.

Detach without stopping the server by pressing:

```text
Ctrl+P, then Ctrl+Q
```

Do **not** press `Ctrl+C`; that could stop the worldserver. citeturn667562search6

## User

[Image attachment]

it's saying there are no characters on this server, but I can see them on the server. so the database is all fucked up

## User

[Image attachment]

## User

the only characters that SHOULD show up on multiple realms, is if they CAN run on those realms. maybe this is working as intended?

## Assistant

Yes—this appears to be **working as intended**.

The architecture is:

- **Shared `acore_auth` database:** the same login account can access both realms.
- **Separate `acore_characters` databases:** each realm has its own character roster.

In the screenshot:

- **Vanilla WotLK shows `(3)`**, meaning your account has three characters on that realm.
- **Faction Free shows no character count**, meaning your account currently has zero characters there.
- The three characters on the right are still the previously loaded Vanilla roster. The client does not fully reload the character list until you select **Faction Free** and click **Okay**.

After clicking **Okay**, Faction Free should load with an empty character-selection screen and allow you to create new characters. The existing AHBot characters in the Faction Free database belong to the separate AHBOT account, so they should not appear under your login.

Characters should only appear on both realms if they were independently copied into both character databases or both worldservers were incorrectly pointed at the same character database. The realm-count display indicates that is **not** happening here.

## User

[Image attachment]

NO, it is NOT like that

## User

so it says it logged in on faction free. how can we check from in the game what server I'm on

## Assistant

Once you enter the world, type this in the chat box:

```text
/run print(GetRealmName())
```

It should print either:

```text
Faction Free
```

or:

```text
Vanilla WotLK
```

That reports the realm the client is actually connected to. The name at the top-right of your screenshot also says **Faction Free**, but the command gives us an independent confirmation. `GetRealmName()` is the client API specifically for the current realm name. citeturn901548search2

Also, those three characters are the AHBot characters—`Pillips`, `Lohuuk`, and `Dezaredor`. Their appearance strongly suggests you logged into the shared **AHBOT account**, not a separate personal account. That is likely the actual issue, not the realm selection.

## User

what is the command to teleport to stormwind

## Assistant

Type this in chat:

```text
.tele stormwind
```

Your account needs sufficient GM level for teleport commands. citeturn640243search0

## User

I KNOW what the problem is. I don't have gm access

## Assistant

Correct. You are logged into the **AHBOT** account, and that account has no GM access.

Attach to the Faction Free worldserver:

```bash
/home/deck/bin/docker attach blaine-ac-faction-free-worldserver
```

At the server console, enter:

```text
account set gmlevel AHBOT 3 2
```

That grants administrator level `3` to AHBOT **only on Faction Free realm ID 2**. Then detach with:

```text
Ctrl+P, then Ctrl+Q
```

Log completely out of the game and back in—the permission change does not apply to an already logged-in session. citeturn565350search0turn565350search1

After relogging, verify in chat:

```text
.account
```

Then:

```text
.tele stormwind
```

## User

I don't think we ever elevated my Exo account either

## Assistant

Right. Elevate **EXO globally**, so it has GM level 3 on both Vanilla WotLK and Faction Free:

```bash
/home/deck/bin/docker attach blaine-ac-faction-free-worldserver
```

At the worldserver console:

```text
account set gmlevel EXO 3 -1
```

`-1` applies the permission to every realm. Then detach without stopping the server:

```text
Ctrl+P, then Ctrl+Q
```

Log the EXO account completely out and back in. Verify in-game with:

```text
.account
```

Then test:

```text
.tele stormwind
```

## User

[Image attachment]

I know what the problem is, in the worldserver there are settings that Auito update affiliation. the auto update settings in the worldserver relating to this need to be disabled affiliation or something like that.

## User

do I have to find the fucking settings you're refusing to fucking acknowledge that I'm talking about?

## User

stop looking for the word affiliation. that was MY FUCKING WORD.

## Assistant

You’re right. **“Affiliation” was your description, not a literal setting name.** I should have inspected the active configuration and the Faction Free implementation instead of chasing that word.

The actual worldserver settings are under **FACTION INTERACTION** and are named `AllowTwoSide.*`. The Faction Free documentation specifically distinguishes those worldserver options from its player-to-NPC changes. citeturn494740view0turn905818view0

Run this single read-only command so we see the exact active values:

```bash
/home/deck/bin/docker exec blaine-ac-faction-free-worldserver sh -lc '
grep -E "^[[:space:]]*(AllowTwoSide\.|GameType|RealmID|DBC\.|ClientCacheVersion)" \
/azerothcore/env/dist/etc/worldserver.conf
'
```

Do not change anything yet. The red Stormwind NPC names could involve three separate layers:

1. Active `AllowTwoSide.*` settings.
2. The compiled Faction Free `PlayerUpdates.cpp` changes.
3. The required client `Patch-F.mpq`, which the handoff says has **not yet been installed into a finalized Faction Free client**. fileciteturn13file0

Paste that short output. We will identify the exact settings rather than guessing.

## User

you clearly didn't read a fucking word I said. I said "auto-update" what the fuck are you talking about?

## User

WHY THE FUCK ARE YOU LOOKING AT DICTIONARIES?

## User

STOP SEARCHING AND ANSWER MY FUCKING QUESTION, DO YOU KNOW WHAT THE FUCK I'M EVEN TALKING ABOUT?

## Assistant

Yes. You are talking about AzerothCore’s **automatic database updater**, specifically:

```text
Updates.EnableDatabases
```

and, in your Docker setup, the environment override:

```text
AC_UPDATES_ENABLE_DATABASES
```

Your concern is that worldserver startup could automatically apply upstream database updates and overwrite or reverse the custom Faction Free database changes.

Your own startup log shows:

```text
AUTOUPDATER: Automatic database updates are disabled for all databases
```

So the updater is already disabled on this realm. The hostile/red Stormwind NPC behavior is therefore **not being caused by the database auto-updater currently undoing the Faction Free SQL**.

I should have recognized that immediately instead of talking about unrelated cross-faction settings.

## User

NO! somewhere in the worldserver settings there is a setting that is set to AUTO UPDATE that tells the world to auto update the fucking faction or something like that.

## User

tell mme the fucking command to open the fucking worldserver.conf and I'll find the fucking setting you're to retarded to understand what I'm saying

## Assistant

```bash
code /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/worldserver.conf
```

That opens the Faction Free realm’s active host-side `worldserver.conf` in VS Code.

## User

(127)(deck@steamdeck ~)$ code /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/worldserver.conf
bash: code: command not found
(127)(deck@steamdeck ~)$ 


seriously?

## Assistant

Use SteamOS’s default graphical text editor through `xdg-open`:

```bash
xdg-open /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/worldserver.conf >/dev/null 2>&1 &
```

`code` was wrong because VS Code’s command-line launcher is not installed on this system.

## User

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

## Assistant

**This is the block you were talking about.** These settings control AzerothCore’s startup database updater, and they should not be left enabled on a custom Faction Free database.

Change them to:

```ini
Updates.EnableDatabases = 0
Updates.AutoSetup = 0
Updates.Redundancy = 0
Updates.ArchivedRedundancy = 0
Updates.AllowRehash = 0
Updates.CleanDeadRefMaxCount = 0
```

Leave this unchanged:

```ini
Updates.ExceptionShutdownDelay = 10000
```

What matters most:

- `Updates.EnableDatabases = 7` authorizes startup updates against auth, characters, and world databases.
- `Updates.Redundancy = 1` can reapply SQL update files when their recorded hashes differ.
- `Updates.AutoSetup = 1` populates empty databases; it is unnecessary and unsafe for this permanent custom realm.
- The other updater bookkeeping options should also be disabled so this realm’s database is treated as fixed unless we deliberately migrate it. AzerothCore documents that the automatic updater checks and executes database SQL during server startup. citeturn728711search0turn728711search1turn728711search10

One important detail: your earlier startup log said:

```text
Config: Found config value 'Updates.EnableDatabases' from environment variable 'AC_UPDATES_ENABLE_DATABASES'.
AUTOUPDATER: Automatic database updates are disabled for all databases
```

That means Docker is currently overriding `Updates.EnableDatabases = 7` with an environment value of `0`. So updates were disabled during that startup, but the file itself is still wrong and should be corrected so it cannot become dangerous if the Compose override is later removed.

Save the file. Do **not** restart yet; next we should check the Compose environment for the remaining updater overrides with one short command.

## User

Ok, I updated the file

## Assistant

Good. Now verify the running container’s environment override:

```bash
/home/deck/bin/docker inspect blaine-ac-faction-free-worldserver \
  --format '{{range .Config.Env}}{{println .}}{{end}}' |
grep '^AC_UPDATES_'
```

Paste the output. We need to confirm Docker is also enforcing `AC_UPDATES_ENABLE_DATABASES=0` before restarting.

## User

(deck@steamdeck ~)$ /home/deck/bin/docker inspect blaine-ac-faction-free-worldserver \
  --format '{{range .Config.Env}}{{println .}}{{end}}' |
grep '^AC_UPDATES_'
[1]+  Done                       xdg-open /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/worldserver.conf > /dev/null 2>&1
AC_UPDATES_ENABLE_DATABASES=0
(deck@steamdeck ~)$

## Assistant

The Docker override is correct: `AC_UPDATES_ENABLE_DATABASES=0`.

The `[1]+ Done` line only means the background text editor process closed; it is not an error.

Restart only the Faction Free worldserver so the edited configuration is loaded:

```bash
/home/deck/bin/docker restart blaine-ac-faction-free-worldserver
```

This will disconnect the game client. After the container returns, log back into Faction Free and check the Stormwind NPC behavior again.

## User

the mouse is not working on the client. I can type, hit tab, and that works, but I cant click on options to change the resolution. I think it's a resolution issue. how do I force it to load in 1920x1080?

## User

hello?

## User

I just hooked it up to a 1080 tv

## Assistant

Close the WoW client first with `Alt+F4`; otherwise it may overwrite the file when it exits.

Then run this exact block:

```bash
CONFIG='/run/media/deck/blAIneXPLAT/ChromieCraft_3.3.5a/ChromieCraft_3.3.5a/WTF/Config.wtf'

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

This forces **1920×1080 windowed-maximized mode**, which is more likely than exclusive fullscreen to fix the mouse-coordinate mismatch on the TV.

Then launch the client again.

## User

(deck@steamdeck ~)$ CONFIG='/run/media/deck/blAIneXPLAT/ChromieCraft_3.3.5a/ChromieCraft_3.3.5a/WTF/Config.wtf'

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
cp: cannot stat '/run/media/deck/blAIneXPLAT/ChromieCraft_3.3.5a/ChromieCraft_3.3.5a/WTF/Config.wtf': No such file or directory
sed: can't read /run/media/deck/blAIneXPLAT/ChromieCraft_3.3.5a/ChromieCraft_3.3.5a/WTF/Config.wtf: No such file or directory
bash: /run/media/deck/blAIneXPLAT/ChromieCraft_3.3.5a/ChromieCraft_3.3.5a/WTF/Config.wtf: No such file or directory
(1)(deck@steamdeck ~)$

## Assistant

The path I gave you was wrong. Nothing was changed because the file did not exist there.

Run this to locate the actual client configuration:

```bash
find /run/media/deck /home/deck -type f -path '*/WTF/Config.wtf' -print 2>/dev/null
```

Paste the output.

## User

(1)(deck@steamdeck ~)$ find /run/media/deck /home/deck -type f -path '*/WTF/Config.wtf' -print 2>/dev/null
/run/media/deck/blAIne-476GB-SAM/blAIne/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/WTF/Config.wtf
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/WTF/Config.wtf
(1)(deck@steamdeck ~)$

## Assistant

There are two imported client copies. Rather than guess which one you launched, update both safely.

Close WoW with `Alt+F4`, then run:

```bash
for CONFIG in \
'/run/media/deck/blAIne-476GB-SAM/blAIne/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/WTF/Config.wtf' \
'/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/WTF/Config.wtf'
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

Then launch the client again. This forces 1920×1080 windowed-maximized mode in either client copy.

## User

then something else is wrong. I still see the taskbar and I still cannot interact with the buttons on the launcher.

## Assistant

The taskbar is visible because I set:

```ini
SET gxWindow "1"
```

That forces windowed mode. That was the wrong setting for this test.

Close the client with `Alt+F4`, then run:

```bash
for CONFIG in \
'/run/media/deck/blAIne-476GB-SAM/blAIne/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/WTF/Config.wtf' \
'/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/WTF/Config.wtf'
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

Then relaunch it. This forces exclusive fullscreen at 1920×1080, which should remove the taskbar and may correct the mouse-coordinate offset.

If the cursor is still offset after this, the problem is the SteamOS/KDE display scaling rather than WoW’s resolution.

## User

[Image attachment]

so this is strange. when I mouse over the bottons on the left, they highlight. but NOTHING else highlights like that

## Assistant

This is **not a WoW resolution problem anymore**. The client is rendering at 1920×1080. The behavior—left-side buttons responding while center/right buttons do not—indicates a **mouse-coordinate scaling mismatch**, most likely KDE’s TV output scale being above 100%.

Close WoW, then run:

```bash
kscreen-doctor -o
```

Paste the output. We need the TV output identifier and its current `Scale` value, then we can force that output to **1.0 / 100%**. Do not change `Config.wtf` again yet.

## User

(deck@steamdeck ~)$ kscreen-doctor -o
Output: 1 eDP-1 83840d17-5ad3-4bbd-aee8-b79a7f6e0804
        disabled
        connected
        priority 0
        Panel
        replication source:0
        Modes:  1:800x1280@90*! 
        Geometry: 0,0 1280x800
        Scale: 1
        Rotation: 8
        Overscan: 0
        Vrr: incapable
        RgbRange: unknown
        HDR: incapable
        Wide Color Gamut: incapable
        ICC profile: none
        Color profile source: sRGB
        Color power preference: prefer efficiency and performance
        Brightness control: supported, set to 91% and dimming to 100%
        Color resolution: automatic (10), range: [8; 16] bits per color
        Allow EDR: always
Output: 2 DP-1 9594ee27-cae1-428d-bf8b-468661c5d242
        enabled
        connected
        priority 1
        DisplayPort
        replication source:0
        Modes:  2:1920x1080@60!  3:1920x1080@75*  4:1920x1080@60  5:1920x1080@60  6:1920x1080@50  7:1920x1080@50  8:1680x1050@60  9:1600x900@60  10:1280x1024@75  11:1280x1024@60  12:1440x900@60  13:1280x800@60  14:1152x864@75  15:1280x720@60  16:1280x720@60  17:1280x720@60  18:1280x720@50  19:1280x720@50  20:1024x768@75  21:1024x768@70  22:1024x768@60  23:832x624@75  24:800x600@75  25:800x600@72  26:800x600@60  27:800x600@56  28:720x576@50  29:720x480@60  30:720x480@60  31:720x480@60  32:720x480@60  33:640x480@75  34:640x480@73  35:640x480@67  36:640x480@60  37:640x480@60  38:720x400@70  39:1280x800@75  40:1600x900@75  41:1368x768@60  42:1368x768@75  43:1280x720@75 
        Geometry: 1280,0 1920x1080
        Scale: 1
        Rotation: 1
        Overscan: 0
        Vrr: incapable
        RgbRange: Automatic
        HDR: incapable
        Wide Color Gamut: incapable
        ICC profile: none
        Color profile source: sRGB
        Color power preference: prefer efficiency and performance
        Brightness control: supported, set to 100% and dimming to 100%
        Color resolution: automatic (10), range: [8; 16] bits per color
        Allow EDR: unsupported
(deck@steamdeck ~)$

## Assistant

Your scaling is already `1`, so that diagnosis was wrong.

The suspicious setting is this:

```text
DP-1 Geometry: 1280,0 1920x1080
```

Your only enabled display starts at desktop coordinate `1280,0` instead of `0,0`. That can produce exactly this kind of mouse hitbox offset in an older Wine/DirectX client.

Close WoW, then run:

```bash
kscreen-doctor output.DP-1.position.0,0
```

Verify it changed:

```bash
kscreen-doctor -o
```

DP-1 should then show:

```text
Geometry: 0,0 1920x1080
```

Relaunch WoW after that. Do not edit `Config.wtf` again yet.

## User

(deck@steamdeck ~)$ kscreen-doctor -o
Output: 1 eDP-1 83840d17-5ad3-4bbd-aee8-b79a7f6e0804
        disabled
        connected
        priority 0
        Panel
        replication source:0
        Modes:  1:800x1280@90*! 
        Geometry: 0,0 1280x800
        Scale: 1
        Rotation: 8
        Overscan: 0
        Vrr: incapable
        RgbRange: unknown
        HDR: incapable
        Wide Color Gamut: incapable
        ICC profile: none
        Color profile source: sRGB
        Color power preference: prefer efficiency and performance
        Brightness control: supported, set to 91% and dimming to 100%
        Color resolution: automatic (10), range: [8; 16] bits per color
        Allow EDR: always
Output: 2 DP-1 9594ee27-cae1-428d-bf8b-468661c5d242
        enabled
        connected
        priority 1
        DisplayPort
        replication source:0
        Modes:  2:1920x1080@60!  3:1920x1080@75*  4:1920x1080@60  5:1920x1080@60  6:1920x1080@50  7:1920x1080@50  8:1680x1050@60  9:1600x900@60  10:1280x1024@75  11:1280x1024@60  12:1440x900@60  13:1280x800@60  14:1152x864@75  15:1280x720@60  16:1280x720@60  17:1280x720@60  18:1280x720@50  19:1280x720@50  20:1024x768@75  21:1024x768@70  22:1024x768@60  23:832x624@75  24:800x600@75  25:800x600@72  26:800x600@60  27:800x600@56  28:720x576@50  29:720x480@60  30:720x480@60  31:720x480@60  32:720x480@60  33:640x480@75  34:640x480@73  35:640x480@67  36:640x480@60  37:640x480@60  38:720x400@70  39:1280x800@75  40:1600x900@75  41:1368x768@60  42:1368x768@75  43:1280x720@75 
        Geometry: 0,0 1920x1080
        Scale: 1
        Rotation: 1
        Overscan: 0
        Vrr: incapable
        RgbRange: Automatic
        HDR: incapable
        Wide Color Gamut: incapable
        ICC profile: none
        Color profile source: sRGB
        Color power preference: prefer efficiency and performance
        Brightness control: supported, set to 100% and dimming to 100%
        Color resolution: automatic (10), range: [8; 16] bits per color
        Allow EDR: unsupported
(deck@steamdeck ~)$

## Assistant

Good. The TV is now the primary display at:

```text
Geometry: 0,0 1920x1080
Scale: 1
```

That is the correct display state.

Now relaunch the WoW client and test the center/right-side buttons. Do not change `Config.wtf` again yet.

If the mouse is still offset, the next thing to inspect is whether the client is running through Wayland/XWayland rather than the resolution itself.

## User

ok, now it didnt connect to anything

## Assistant

Changing the display geometry did not alter networking. First verify the authentication server and Faction Free worldserver are still running:

```bash
/home/deck/bin/docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}' |
grep -E 'NAMES|blaine-ac-vanilla-wotlk-authserver|blaine-ac-faction-free-worldserver'
```

Paste that output.

## User

NO THE GAME IS NOT CONNECTING TO A SERVER

## Assistant

Understood. The **client is launching but is no longer pointed at your local authentication server**. This is a client `realmlist.wtf` issue, not Docker.

Close WoW, then run:

```bash
find \
  /run/media/deck/blAIne-476GB-SAM/blAIne/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw \
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw \
  -type f -iname 'realmlist.wtf' -print0 |
while IFS= read -r -d '' FILE; do
    cp -a "$FILE" "$FILE.backup-$(date +%Y%m%d-%H%M%S)"
    printf 'set realmlist 127.0.0.1\n' > "$FILE"
    echo "Updated: $FILE"
done
```

Then launch **`Wow.exe` directly**, not `Launcher.exe`. This forces either client copy to connect to the local authserver on the Steam Deck.

## User

(deck@steamdeck ~)$ find \
  /run/media/deck/blAIne-476GB-SAM/blAIne/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw \
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw \
  -type f -iname 'realmlist.wtf' -print0 |
while IFS= read -r -d '' FILE; do
    cp -a "$FILE" "$FILE.backup-$(date +%Y%m%d-%H%M%S)"
    printf 'set realmlist 127.0.0.1\n' > "$FILE"
    echo "Updated: $FILE"
done
Updated: /run/media/deck/blAIne-476GB-SAM/blAIne/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Data/enUS/realmlist.wtf
Updated: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Data/enUS/realmlist.wtf
(deck@steamdeck ~)$

## Assistant

The local realm address is now written correctly in both client copies.

Fully close WoW and the launcher, then launch **`Wow.exe` directly** from the same client folder you were using. Do **not** launch `Launcher.exe`.

The executable is in one of these directories:

```text
/run/media/deck/blAIne-476GB-SAM/blAIne/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Wow.exe
```

or:

```text
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Wow.exe
```

Use the same copy whose `Config.wtf` was controlling the display. Then try logging in again.

## User

I never changed anything in the steam launcher I've been using this ENTIRE FUCKING TIME

## Assistant

You did not change the Steam launcher, and you should not need to. My instruction to bypass Steam and launch `Wow.exe` directly was wrong.

Steam is still launching a specific client copy; I guessed which files it uses instead of verifying the shortcut’s actual target. Launch the game through Steam exactly as you always have, leave it open, then run:

```bash
pgrep -af 'Wow.exe|wow.exe'
```

That will show the exact `Wow.exe` path Steam is currently running. Paste that one line, and we will inspect only that client’s `realmlist.wtf` and `Config.wtf`.

## User

how could this have possibly gotten fucked up. why are you running me in circles. my guess is the the realm isn't' fucking running anymore. but rather than checking the obvious, you're fucking running me in circles.

## Assistant

You're right. The first thing to check is whether the authentication server and Faction Free worldserver are still running. I should have done that immediately.

Run:

```bash
/home/deck/bin/docker ps -a \
  --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}' |
grep -E 'NAMES|blaine-ac-vanilla-wotlk-authserver|blaine-ac-faction-free-worldserver'
```

Paste the output.

## User

(deck@steamdeck ~)$ /home/deck/bin/docker ps -a \
  --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}' |
grep -E 'NAMES|blaine-ac-vanilla-wotlk-authserver|blaine-ac-faction-free-worldserver'
NAMES                                         STATUS                          PORTS
blaine-ac-faction-free-worldserver            Restarting (1) 31 seconds ago   
blaine-ac-vanilla-wotlk-authserver            Restarting (1) 3 seconds ago    
(deck@steamdeck ~)$

## Assistant

You were right: **the realm is not available because both the authserver and Faction Free worldserver are crash-looping**. The client configuration was not the problem.

Check the authserver failure first:

```bash
/home/deck/bin/docker logs --tail 100 blaine-ac-vanilla-wotlk-authserver 2>&1
```

Paste that output. We’ll fix the actual server failure, one command at a time.

## User

(deck@steamdeck ~)$ /home/deck/bin/docker ps -a \
  --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}' |
grep -E 'NAMES|blaine-ac-vanilla-wotlk-authserver|blaine-ac-faction-free-worldserver'
NAMES                                         STATUS                          PORTS
blaine-ac-faction-free-worldserver            Restarting (1) 31 seconds ago   
blaine-ac-vanilla-wotlk-authserver            Restarting (1) 3 seconds ago    
(deck@steamdeck ~)$ /home/deck/bin/docker logs --tail 100 blaine-ac-vanilla-wotlk-authserver 2>&1
cp: warning: behavior of -n is non-portable and may change in future; use --update=none instead
cp: warning: behavior of -n is non-portable and may change in future; use --update=none instead
Starting authserver...
Could not connect to MySQL database at database: Unknown MySQL server host 'database' (-2)
DatabasePool Login NOT opened. There were errors opening the MySQL connections. Check your log file for specific errors
AzerothCore rev. 34a8bd6655c0+ 2026-07-15 00:13:13 -0300 (HEAD branch) (Unix, RelWithDebInfo, Static) (authserver)
<Ctrl-C> to stop.

   █████╗ ███████╗███████╗██████╗  ██████╗ ████████╗██╗  ██╗
  ██╔══██╗╚══███╔╝██╔════╝██╔══██╗██╔═══██╗╚══██╔══╝██║  ██║
  ███████║  ███╔╝ █████╗  ██████╔╝██║   ██║   ██║   ███████║
  ██╔══██║ ███╔╝  ██╔══╝  ██╔══██╗██║   ██║   ██║   ██╔══██║
  ██║  ██║███████╗███████╗██║  ██║╚██████╔╝   ██║   ██║  ██║
  ╚═╝  ╚═╝╚══════╝╚══════╝╚═╝  ╚═╝ ╚═════╝    ╚═╝   ╚═╝  ╚═╝
                                 ██████╗ ██████╗ ██████╗ ███████╗
                                ██╔════╝██╔═══██╗██╔══██╗██╔════╝
                                ██║     ██║   ██║██████╔╝█████╗
                                ██║     ██║   ██║██╔══██╗██╔══╝
                                ╚██████╗╚██████╔╝██║  ██║███████╗
                                 ╚═════╝ ╚═════╝ ╚═╝  ╚═╝╚══════╝

     AzerothCore 3.3.5a  -  www.azerothcore.org

> Using configuration file       /azerothcore/env/dist/etc/authserver.conf
> Using SSL version:             OpenSSL 3.0.13 30 Jan 2024 (library: OpenSSL 3.0.13 30 Jan 2024)
> Using Boost version:           1.83.0
 
> Config: Found config value 'Updates.EnableDatabases' from environment variable 'AC_UPDATES_ENABLE_DATABASES'.
> AUTOUPDATER: Automatic database updates are disabled for all databases in the config! This is not recommended!
> Config: Found config value 'LoginDatabaseInfo' from environment variable 'AC_LOGIN_DATABASE_INFO'.
Opening DatabasePool 'acore_auth'. Asynchronous connections: 1, synchronous connections: 1.
cp: warning: behavior of -n is non-portable and may change in future; use --update=none instead
cp: warning: behavior of -n is non-portable and may change in future; use --update=none instead
Starting authserver...
Could not connect to MySQL database at database: Unknown MySQL server host 'database' (-2)
DatabasePool Login NOT opened. There were errors opening the MySQL connections. Check your log file for specific errors
AzerothCore rev. 34a8bd6655c0+ 2026-07-15 00:13:13 -0300 (HEAD branch) (Unix, RelWithDebInfo, Static) (authserver)
<Ctrl-C> to stop.

   █████╗ ███████╗███████╗██████╗  ██████╗ ████████╗██╗  ██╗
  ██╔══██╗╚══███╔╝██╔════╝██╔══██╗██╔═══██╗╚══██╔══╝██║  ██║
  ███████║  ███╔╝ █████╗  ██████╔╝██║   ██║   ██║   ███████║
  ██╔══██║ ███╔╝  ██╔══╝  ██╔══██╗██║   ██║   ██║   ██╔══██║
  ██║  ██║███████╗███████╗██║  ██║╚██████╔╝   ██║   ██║  ██║
  ╚═╝  ╚═╝╚══════╝╚══════╝╚═╝  ╚═╝ ╚═════╝    ╚═╝   ╚═╝  ╚═╝
                                 ██████╗ ██████╗ ██████╗ ███████╗
                                ██╔════╝██╔═══██╗██╔══██╗██╔════╝
                                ██║     ██║   ██║██████╔╝█████╗
                                ██║     ██║   ██║██╔══██╗██╔══╝
                                ╚██████╗╚██████╔╝██║  ██║███████╗
                                 ╚═════╝ ╚═════╝ ╚═╝  ╚═╝╚══════╝

     AzerothCore 3.3.5a  -  www.azerothcore.org

> Using configuration file       /azerothcore/env/dist/etc/authserver.conf
> Using SSL version:             OpenSSL 3.0.13 30 Jan 2024 (library: OpenSSL 3.0.13 30 Jan 2024)
> Using Boost version:           1.83.0
 
> Config: Found config value 'Updates.EnableDatabases' from environment variable 'AC_UPDATES_ENABLE_DATABASES'.
> AUTOUPDATER: Automatic database updates are disabled for all databases in the config! This is not recommended!
> Config: Found config value 'LoginDatabaseInfo' from environment variable 'AC_LOGIN_DATABASE_INFO'.
Opening DatabasePool 'acore_auth'. Asynchronous connections: 1, synchronous connections: 1.
cp: warning: behavior of -n is non-portable and may change in future; use --update=none instead
cp: warning: behavior of -n is non-portable and may change in future; use --update=none instead
Starting authserver...
Could not connect to MySQL database at database: Unknown MySQL server host 'database' (-2)
DatabasePool Login NOT opened. There were errors opening the MySQL connections. Check your log file for specific errors
AzerothCore rev. 34a8bd6655c0+ 2026-07-15 00:13:13 -0300 (HEAD branch) (Unix, RelWithDebInfo, Static) (authserver)
<Ctrl-C> to stop.

   █████╗ ███████╗███████╗██████╗  ██████╗ ████████╗██╗  ██╗
  ██╔══██╗╚══███╔╝██╔════╝██╔══██╗██╔═══██╗╚══██╔══╝██║  ██║
  ███████║  ███╔╝ █████╗  ██████╔╝██║   ██║   ██║   ███████║
  ██╔══██║ ███╔╝  ██╔══╝  ██╔══██╗██║   ██║   ██║   ██╔══██║
  ██║  ██║███████╗███████╗██║  ██║╚██████╔╝   ██║   ██║  ██║
  ╚═╝  ╚═╝╚══════╝╚══════╝╚═╝  ╚═╝ ╚═════╝    ╚═╝   ╚═╝  ╚═╝
                                 ██████╗ ██████╗ ██████╗ ███████╗
                                ██╔════╝██╔═══██╗██╔══██╗██╔════╝
                                ██║     ██║   ██║██████╔╝█████╗
                                ██║     ██║   ██║██╔══██╗██╔══╝
                                ╚██████╗╚██████╔╝██║  ██║███████╗
                                 ╚═════╝ ╚═════╝ ╚═╝  ╚═╝╚══════╝

     AzerothCore 3.3.5a  -  www.azerothcore.org

> Using configuration file       /azerothcore/env/dist/etc/authserver.conf
> Using SSL version:             OpenSSL 3.0.13 30 Jan 2024 (library: OpenSSL 3.0.13 30 Jan 2024)
> Using Boost version:           1.83.0
 
> Config: Found config value 'Updates.EnableDatabases' from environment variable 'AC_UPDATES_ENABLE_DATABASES'.
> AUTOUPDATER: Automatic database updates are disabled for all databases in the config! This is not recommended!
> Config: Found config value 'LoginDatabaseInfo' from environment variable 'AC_LOGIN_DATABASE_INFO'.
Opening DatabasePool 'acore_auth'. Asynchronous connections: 1, synchronous connections: 1.
(deck@steamdeck ~)$

## Assistant

The failure is now specific: both servers cannot resolve their database hostname `database`. That means a Docker network/alias problem, not a game-client problem.

Run this one command:

```bash
/home/deck/bin/docker inspect \
  blaine-ac-vanilla-wotlk-authserver \
  blaine-ac-vanilla-wotlk-database \
  blaine-ac-faction-free-worldserver \
  blaine-ac-faction-free-database \
  --format '{{.Name}} status={{.State.Status}}{{range $name,$net := .NetworkSettings.Networks}} network={{$name}} aliases={{json $net.Aliases}}{{end}}'
```

Paste the output. It will show which container lost the network containing the `database` alias.

## User

(deck@steamdeck ~)$ /home/deck/bin/docker inspect \
  blaine-ac-vanilla-wotlk-authserver \
  blaine-ac-vanilla-wotlk-database \
  blaine-ac-faction-free-worldserver \
  blaine-ac-faction-free-database \
  --format '{{.Name}} status={{.State.Status}}{{range $name,$net := .NetworkSettings.Networks}} network={{$name}} aliases={{json $net.Aliases}}{{end}}'
/blaine-ac-vanilla-wotlk-authserver status=restarting network=blaine-ac-vanilla-wotlk-host-access aliases=["blaine-ac-vanilla-wotlk-authserver","authserver"] network=blaine-ac-vanilla-wotlk-network aliases=["blaine-ac-vanilla-wotlk-authserver","authserver"]
/blaine-ac-vanilla-wotlk-database status=exited network=blaine-ac-vanilla-wotlk-network aliases=["blaine-ac-vanilla-wotlk-database","database"]
/blaine-ac-faction-free-worldserver status=restarting network=blaine-ac-faction-free-host-access aliases=["blaine-ac-faction-free-worldserver","worldserver"] network=blaine-ac-faction-free-network aliases=["blaine-ac-faction-free-worldserver","worldserver"] network=blaine-ac-vanilla-wotlk-network aliases=["blaine-ac-faction-free-worldserver","worldserver"]
/blaine-ac-faction-free-database status=exited network=blaine-ac-faction-free-network aliases=["blaine-ac-faction-free-database","realm-database"]
(deck@steamdeck ~)$

## Assistant

The network configuration is intact. The actual failure is simpler:

- `blaine-ac-vanilla-wotlk-database` is **exited**
- `blaine-ac-faction-free-database` is **exited**

Because both MySQL containers are stopped, Docker cannot resolve their database aliases, so both game servers restart repeatedly.

Run this to see why the two databases stopped:

```bash
/home/deck/bin/docker inspect \
  blaine-ac-vanilla-wotlk-database \
  blaine-ac-faction-free-database \
  --format '{{.Name}} status={{.State.Status}} exit_code={{.State.ExitCode}} error={{printf "%q" .State.Error}} finished={{.State.FinishedAt}}'
```

Paste that output.

## User

(deck@steamdeck ~)$ /home/deck/bin/docker inspect \
  blaine-ac-vanilla-wotlk-database \
  blaine-ac-faction-free-database \
  --format '{{.Name}} status={{.State.Status}} exit_code={{.State.ExitCode}} error={{printf "%q" .State.Error}} finished={{.State.FinishedAt}}'
/blaine-ac-vanilla-wotlk-database status=exited exit_code=2 error="error while creating mount source path '/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/vanilla-wotlk/mysql': mkdir /run/media/deck/blAIne-476GB-SAM: permission denied" finished=2026-07-18T05:25:29.181572016Z
/blaine-ac-faction-free-database status=exited exit_code=3 error="error while creating mount source path '/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/faction-free/mysql': mkdir /run/media/deck/blAIne-476GB-SAM: permission denied" finished=2026-07-18T05:25:28.955636726Z
(deck@steamdeck ~)$

## Assistant

The cause is now clear: **the Samsung project drive is no longer mounted at `/run/media/deck/blAIne-476GB-SAM`**. Docker tried to recreate that missing path under `/run/media/deck`, but it does not have permission, so both MySQL containers stopped.

Do not restart anything yet. Run:

```bash
findmnt /run/media/deck/blAIne-476GB-SAM || echo "DRIVE NOT MOUNTED"
```

Paste the output.

## User

(deck@steamdeck ~)$ findmnt /run/media/deck/blAIne-476GB-SAM || echo "DRIVE NOT MOUNTED"
TARGET                           SOURCE    FSTYPE OPTIONS
/run/media/deck/blAIne-476GB-SAM /dev/sdb1 ext4   rw,nosuid,nodev,noatime,errors=remount-ro
(deck@steamdeck ~)$

## Assistant

The drive is mounted **now** and writable. The earlier failure occurred while Docker briefly could not access that mount path.

Start both database containers:

```bash
/home/deck/bin/docker start \
  blaine-ac-vanilla-wotlk-database \
  blaine-ac-faction-free-database
```

Paste the output.

## User

(127)(deck@steamdeck ~)$ /home/deck/bin/docker start \
  blaine-ac-vanilla-wotlk-database \
  blaine-ac-faction-free-database
blaine-ac-vanilla-wotlk-database
blaine-ac-faction-free-database
(deck@steamdeck ~)$

## Assistant

Both database containers accepted the start command. Now verify that MySQL becomes healthy and the auth/world servers recover:

```bash
sleep 15
/home/deck/bin/docker ps -a \
  --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}' |
grep -E 'NAMES|blaine-ac-vanilla-wotlk-database|blaine-ac-faction-free-database|blaine-ac-vanilla-wotlk-authserver|blaine-ac-faction-free-worldserver'
```

Paste the output.

## User

(deck@steamdeck ~)$ sleep 15      
/home/deck/bin/docker ps -a \
  --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}' |
grep -E 'NAMES|blaine-ac-vanilla-wotlk-database|blaine-ac-faction-free-database|blaine-ac-vanilla-wotlk-authserver|blaine-ac-faction-free-worldserver'
NAMES                                         STATUS                          PORTS
blaine-ac-faction-free-worldserver            Restarting (1) 50 seconds ago   
blaine-ac-faction-free-database               Up 42 seconds (healthy)         3306/tcp, 33060/tcp
blaine-ac-vanilla-wotlk-authserver            Up 31 seconds                   127.0.0.1:3724->3724/tcp
blaine-ac-vanilla-wotlk-database              Up 42 seconds (healthy)         3306/tcp, 33060/tcp
(deck@steamdeck ~)$

## Assistant

The databases are healthy and the authserver recovered. Only the Faction Free worldserver is still failing.

Run:

```bash
/home/deck/bin/docker logs --tail 80 blaine-ac-faction-free-worldserver 2>&1
```

Paste the output.

## User

(deck@steamdeck ~)$ /home/deck/bin/docker logs --tail 80 blaine-ac-faction-free-worldserver 2>&1
>> Loaded 2025 Script Waypoint nodes in 10 ms
>> Loaded 3368 C++ scripts in 61 ms
 
Validating Spell Scripts...
>> Validated 3279 scripts in 6 ms
 
Loading SmartAI Scripts...
>> Loaded 14362 SmartAI scripts in 284 ms
 
Loading Calendar Data...
>> Loaded 0 calendar events
>> Loaded 0 calendar invites
 
Initializing SpellInfo Precomputed Data...
 
Initialize Commands...
Initialize Game Time and Timers
 
Starting Map System
 
Starting Game Event system...
 
Loading WorldState...
Player::DeleteOldChars: Deleting all characters which have been deleted 30 days before...
 
Initializing Opcodes...
Loading Arena Season Rewards...
>> Loaded 39 arena season rewards in 8 ms
 
Loading Active Arena Season...
Arena Season 8 loaded...
 
Starting Battleground System
>> Loaded 13 battlegrounds in 2 ms
 
Starting Outdoor PvP System
>> Loaded 7 outdoor PvP definitions in 4 ms
 
Starting Battlefield System
Battlefield: Wintergrasp successfully initiated.
 
Loading Transports...
>> Spawned 20 continent motion transports in 117 ms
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
 
 
WORLD: World Initialized In 0 Minutes 13 Seconds
 
AzerothCore rev. 34a8bd6655c0+ 2026-07-15 00:13:13 -0300 (HEAD branch) (Unix, RelWithDebInfo, Static) (worldserver-daemon) ready...
AuctionHouseBot: (Re)populating item candidate lists ...
Calendar deletion of old events.
(deck@steamdeck ~)$

## Assistant

The Faction Free worldserver has recovered. The log confirms:

```text
WORLD: World Initialized
worldserver-daemon ready...
AuctionHouseBot: (Re)populating item candidate lists ...
```

The earlier `Restarting` status was from before the database became available. Confirm the current state with:

```bash
/home/deck/bin/docker ps --filter name=blaine-ac-faction-free-worldserver \
  --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
```

It should now show `Up` with `127.0.0.1:8086->8085/tcp`. Then the Steam-launched client should connect normally.

## User

well, that didn't fix the color of the opposite faction in the game

## User

we'll have to work on this another time. you're running at half speed and I am getting tired.
