# Steam Deck Server Restart — historical reconciliation

- New Markdown `extracted_chats/Azerothcore/Steam Deck Server Restart_6a5c7488-d728-83e8-b199-9a842eda1162.md` blob `5f1dbc0415b2dc7592223a16fff6555696cd2a39`; raw blob `61e0816fa48330f474ba322a2f4657c81fe4aba6`.
- Original Markdown `exported_chats/Steam Deck Server Restart_6a5c7488-d728-83e8-b199-9a842eda1162.md` blob `b6441d0fe9607dbfa6b6baf337dc95bd86092f25`; raw blob `2cacf2cb25434a80f8013589776781c4ac1995e4` in original repo.
- 69/69 new and 88/88 old Markdown entries matched raw node text (whitespace normalization and attachment markers); raw nodes active/total 198/198 new, 196/196 old. 196 shared IDs. Older export's tool/progress details are retained in source, not republished wholesale.
- 38 new / 38 old fenced blocks; 38 distinct new / 38 distinct old. 0 older-exclusive distinct fenced blocks. 0 blocks withheld from derivative for potential credential/private/encoded content. 1 recoverable artifact creation/patch payloads (sanitized local paths, not byte-exact as delivered); image attachments are source references, no binary recovery.

## Findings

User required restart via real control panel not manually typed commands. Both DBs, shared auth and worlds started in order; existing documents did not provide executable controller. Historical initial Realm Control desktop installer survived in raw Python creation payload; user installed and confirmed live two-realm interactive status. Faction Free green/red name mismatch resolved by required historical client patch (user confirmed screenshot and result); previous server-side hostility/viewport explanations not sufficient. No proprietary client patch bytes copied. User explicitly chose independent character databases, optional deliberate clone-to-realm if eligible; deletion and creation on Faction Free personally confirmed correct realm count. Wargoblin planned as vanilla-only derived realm ID 3, distinct port and new DB; no Wargoblin files initially. Last exchange stalled during seed audit; no completed Wargoblin realm in this chat.

## Original repository comparison

Original blaine-realm-control architecture is a concept, not installer code. Compare ADR-0002 isolation and shared auth; character clone explicitly chosen, not automatic duplication. Preserve actual Realm Control v1 source separately from later versions; client patch ownership/provenance release boundary remains.

## Recovered historical file-creation artifacts


### Historical creation or patch payload 1

Raw node `e693811a-542a-44ab-8930-918ff2b1257a`, 10337 characters before path sanitization. Original script literal. Not a runnable current release.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

INSTALL_DIR="${HOME}/.local/bin"
CONTROL="${INSTALL_DIR}/blaine-realm-control"
DESKTOP_DIR="${HOME}/Desktop"
DESKTOP_FILE="${DESKTOP_DIR}/blAIne Realm Control.desktop"

mkdir -p "$INSTALL_DIR" "$DESKTOP_DIR"

cat > "$CONTROL" <<'CONTROL_SCRIPT'
#!/usr/bin/env bash
set -uo pipefail

DOCKER="[local-home-path]"
ROOT="[local-project-path]"
VANILLA_DIR="$ROOT/linux/containers/vanilla-wotlk"
FACTION_DIR="$ROOT/linux/containers/faction-free"

VANILLA_DB="blaine-ac-vanilla-wotlk-database"
VANILLA_AUTH="blaine-ac-vanilla-wotlk-authserver"
VANILLA_WORLD="blaine-ac-vanilla-wotlk-worldserver"
FACTION_DB="blaine-ac-faction-free-database"
FACTION_WORLD="blaine-ac-faction-free-worldserver"

RED=$'\033[31m'
GREEN=$'\033[32m'
YELLOW=$'\033[33m'
CYAN=$'\033[36m'
BOLD=$'\033[1m'
RESET=$'\033[0m'

pause() {
    printf '\nPress Enter to continue...'
    read -r _
}

header() {
    clear
    printf '%s\n' "${BOLD}${CYAN}blAIne Realm Control${RESET}"
    printf '%s\n\n' "AzerothCore local realm manager"
}

fail() {
    printf '%s\n' "${RED}ERROR:${RESET} $*" >&2
    return 1
}

check_prerequisites() {
    [[ -x "$DOCKER" ]] || fail "Docker wrapper not found at $DOCKER"
    [[ -d "$ROOT" ]] || fail "Project drive is not mounted at $ROOT"
    [[ -f "$VANILLA_DIR/compose.yaml" && -f "$VANILLA_DIR/.env" ]] ||
        fail "Vanilla Compose definition is incomplete."
    [[ -f "$FACTION_DIR/compose.yaml" && -f "$FACTION_DIR/.env" ]] ||
        fail "Faction Free Compose definition is incomplete."
    "$DOCKER" info >/dev/null 2>&1 || fail "Docker is not running or is unavailable."
}

vanilla_compose() {
    (
        cd "$VANILLA_DIR" &&
        "$DOCKER" compose --env-file .env -f compose.yaml "$@"
    )
}

faction_compose() {
    (
        cd "$FACTION_DIR" &&
        "$DOCKER" compose --env-file .env -f compose.yaml "$@"
    )
}

container_running() {
    [[ "$("$DOCKER" inspect -f '{{.State.Running}}' "$1" 2>/dev/null || true)" == "true" ]]
}

container_state() {
    "$DOCKER" inspect -f '{{.State.Status}}' "$1" 2>/dev/null || printf 'missing'
}

container_health() {
    "$DOCKER" inspect -f '{{if .State.Health}}{{.State.Health.Status}}{{else}}none{{end}}' "$1" 2>/dev/null || printf 'missing'
}

wait_for_running() {
    local container="$1"
    local timeout="${2:-45}"
    local elapsed=0

    while (( elapsed < timeout )); do
        if container_running "$container"; then
            return 0
        fi
        sleep 1
        ((elapsed++))
    done

    fail "$container did not remain running within ${timeout}s."
}

wait_for_healthy() {
    local container="$1"
    local timeout="${2:-120}"
    local elapsed=0
    local state health

    while (( elapsed < timeout )); do
        state="$(container_state "$container")"
        health="$(container_health "$container")"

        if [[ "$state" == "running" && "$health" == "healthy" ]]; then
            return 0
        fi

        if [[ "$state" == "exited" || "$state" == "dead" ]]; then
            fail "$container exited before becoming healthy."
            return 1
        fi

        sleep 2
        ((elapsed+=2))
    done

    fail "$container did not become healthy within ${timeout}s."
}

show_failure_logs() {
    local container="$1"
    printf '\n%s\n' "${YELLOW}Recent logs for $container:${RESET}"
    "$DOCKER" logs --tail 60 "$container" 2>&1 || true
}

start_shared_services() {
    printf '%s\n' "${CYAN}Starting shared database...${RESET}"
    vanilla_compose start database >/dev/null ||
        vanilla_compose up -d --no-deps database
    if ! wait_for_healthy "$VANILLA_DB"; then
        show_failure_logs "$VANILLA_DB"
        return 1
    fi

    printf '%s\n' "${CYAN}Starting shared authentication server...${RESET}"
    vanilla_compose start authserver >/dev/null ||
        vanilla_compose up -d --no-deps authserver
    if ! wait_for_running "$VANILLA_AUTH"; then
        show_failure_logs "$VANILLA_AUTH"
        return 1
    fi
}

start_vanilla() {
    check_prerequisites || return 1
    start_shared_services || return 1

    printf '%s\n' "${CYAN}Starting Vanilla WotLK worldserver...${RESET}"
    vanilla_compose start worldserver >/dev/null ||
        vanilla_compose up -d --no-deps worldserver
    if ! wait_for_running "$VANILLA_WORLD"; then
        show_failure_logs "$VANILLA_WORLD"
        return 1
    fi

    printf '%s\n' "${GREEN}Vanilla WotLK is online.${RESET}"
}

start_faction() {
    check_prerequisites || return 1
    start_shared_services || return 1

    printf '%s\n' "${CYAN}Starting Faction Free database...${RESET}"
    faction_compose start realm-database >/dev/null ||
        faction_compose up -d --no-deps realm-database
    if ! wait_for_healthy "$FACTION_DB"; then
        show_failure_logs "$FACTION_DB"
        return 1
    fi

    printf '%s\n' "${CYAN}Starting Faction Free worldserver...${RESET}"
    faction_compose start worldserver >/dev/null ||
        faction_compose up -d --no-deps worldserver
    if ! wait_for_running "$FACTION_WORLD"; then
        show_failure_logs "$FACTION_WORLD"
        return 1
    fi

    printf '%s\n' "${GREEN}Faction Free is online.${RESET}"
}

start_all() {
    check_prerequisites || return 1
    start_vanilla || return 1
    start_faction || return 1
    printf '%s\n' "${GREEN}Both realms are online.${RESET}"
}

stop_faction() {
    check_prerequisites || return 1
    printf '%s\n' "${CYAN}Stopping Faction Free...${RESET}"
    faction_compose stop worldserver realm-database
    printf '%s\n' "${GREEN}Faction Free is stopped.${RESET}"
}

stop_vanilla() {
    check_prerequisites || return 1

    if container_running "$FACTION_WORLD"; then
        fail "Faction Free is still running and depends on Vanilla's shared services. Stop Faction Free or use Stop All."
        return 1
    fi

    printf '%s\n' "${CYAN}Stopping Vanilla WotLK and shared services...${RESET}"
    vanilla_compose stop worldserver authserver database
    printf '%s\n' "${GREEN}Vanilla WotLK and shared services are stopped.${RESET}"
}

stop_all() {
    check_prerequisites || return 1
    printf '%s\n' "${CYAN}Stopping both realms...${RESET}"
    faction_compose stop worldserver realm-database || true
    vanilla_compose stop worldserver authserver database || true
    printf '%s\n' "${GREEN}Both realms are stopped.${RESET}"
}

restart_vanilla() {
    check_prerequisites || return 1
    if container_running "$FACTION_WORLD"; then
        printf '%s\n' "${YELLOW}Faction Free is online; shared services will remain running.${RESET}"
        vanilla_compose stop worldserver
        start_vanilla
    else
        stop_vanilla && start_vanilla
    fi
}

restart_faction() {
    stop_faction && start_faction
}

status_line() {
    local label="$1"
    local container="$2"
    local state health detail

    state="$(container_state "$container")"
    health="$(container_health "$container")"

    if [[ "$state" == "running" ]]; then
        if [[ "$health" == "healthy" || "$health" == "none" ]]; then
            detail="${GREEN}${state}${RESET}"
        else
            detail="${YELLOW}${state}; health=${health}${RESET}"
        fi
    elif [[ "$state" == "exited" ]]; then
        detail="${YELLOW}${state}${RESET}"
    else
        detail="${RED}${state}${RESET}"
    fi

    printf '  %-30s %b\n' "$label" "$detail"
}

show_status() {
    check_prerequisites || return 1
    printf '%s\n' "${BOLD}Shared infrastructure${RESET}"
    status_line "Vanilla database" "$VANILLA_DB"
    status_line "Authentication server" "$VANILLA_AUTH"

    printf '\n%s\n' "${BOLD}Vanilla WotLK${RESET}"
    status_line "Worldserver" "$VANILLA_WORLD"

    printf '\n%s\n' "${BOLD}Faction Free${RESET}"
    status_line "Realm database" "$FACTION_DB"
    status_line "Worldserver" "$FACTION_WORLD"

    printf '\n%s\n' "${BOLD}Published local ports${RESET}"
    "$DOCKER" ps --format '  {{.Names}}  {{.Ports}}' |
        grep -E 'blaine-ac-(vanilla-wotlk|faction-free)-(authserver|worldserver)' || true
}

show_logs() {
    check_prerequisites || return 1
    printf '%s\n' "1) Vanilla WotLK worldserver"
    printf '%s\n' "2) Faction Free worldserver"
    printf '%s\n' "3) Authentication server"
    printf '%s\n' "4) Vanilla database"
    printf '%s\n' "5) Faction Free database"
    printf '%s' "Select: "
    read -r choice

    case "$choice" in
        1) "$DOCKER" logs --tail 120 "$VANILLA_WORLD" 2>&1 ;;
        2) "$DOCKER" logs --tail 120 "$FACTION_WORLD" 2>&1 ;;
        3) "$DOCKER" logs --tail 120 "$VANILLA_AUTH" 2>&1 ;;
        4) "$DOCKER" logs --tail 120 "$VANILLA_DB" 2>&1 ;;
        5) "$DOCKER" logs --tail 120 "$FACTION_DB" 2>&1 ;;
        *) printf '%s\n' "${YELLOW}Invalid selection.${RESET}" ;;
    esac
}

while true; do
    header
    show_status 2>/dev/null || true

    printf '\n%s\n' "${BOLD}Actions${RESET}"
    printf '%s\n' "  1) Start all realms"
    printf '%s\n' "  2) Stop all realms"
    printf '%s\n' "  3) Start Vanilla WotLK"
    printf '%s\n' "  4) Stop Vanilla WotLK"
    printf '%s\n' "  5) Restart Vanilla WotLK"
    printf '%s\n' "  6) Start Faction Free"
    printf '%s\n' "  7) Stop Faction Free"
    printf '%s\n' "  8) Restart Faction Free"
    printf '%s\n' "  9) Refresh status"
    printf '%s\n' " 10) View recent logs"
    printf '%s\n' "  0) Exit"
    printf '\n%s' "Select: "
    read -r action

    printf '\n'
    case "$action" in
        1) start_all; pause ;;
        2) stop_all; pause ;;
        3) start_vanilla; pause ;;
        4) stop_vanilla; pause ;;
        5) restart_vanilla; pause ;;
        6) start_faction; pause ;;
        7) stop_faction; pause ;;
        8) restart_faction; pause ;;
        9) ;;
        10) show_logs; pause ;;
        0) exit 0 ;;
        *) printf '%s\n' "${YELLOW}Invalid selection.${RESET}"; pause ;;
    esac
done
CONTROL_SCRIPT

chmod +x "$CONTROL"

cat > "$DESKTOP_FILE" <<DESKTOP
[Desktop Entry]
Type=Application
Name=blAIne Realm Control
Comment=Start, stop, inspect, and restart local AzerothCore realms
Exec=konsole -e ${CONTROL}
Icon=utilities-terminal
Terminal=false
Categories=Game;Utility;
StartupNotify=true
DESKTOP

chmod +x "$DESKTOP_FILE"

printf '\nInstalled:\n'
printf '  %s\n' "$CONTROL"
printf '  %s\n' "$DESKTOP_FILE"
printf '\nOpen "blAIne Realm Control" from the Desktop.\n'

```


## Recovered fenced artifacts, ordered

### new message 2, block 1

Raw node: `fe1846d5-d30b-4be2-a551-9e5c39441dbe`. Local paths withheld where present.

```bash
set -u

DOCKER=[local-home-path]
PROJECT_ROOT=[local-project-path]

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

### new message 4, block 1

Raw node: `de6e696e-8a1f-4ab0-801b-2beb05e04454`. Local paths withheld where present.

```bash
[local-home-path] ps -a --format 'table {{.Names}}\t{{.Status}}' | grep 'blaine-ac-'
```

### new message 6, block 1

Raw node: `0eab630a-d0be-4e81-91be-d9000d400fe4`. Local paths withheld where present.

```bash
[local-home-path] start \
  blaine-ac-vanilla-wotlk-database \
  blaine-ac-faction-free-database
```

### new message 6, block 2

Raw node: `0eab630a-d0be-4e81-91be-d9000d400fe4`. Local paths withheld where present.

```bash
sleep 10
[local-home-path] ps -a --format 'table {{.Names}}\t{{.Status}}' | grep -E 'vanilla-wotlk-database|faction-free-database'
```

### new message 8, block 1

Raw node: `c99562dd-5220-4abb-8224-ae393180403d`. Local paths withheld where present.

```bash
[local-home-path] start blaine-ac-vanilla-wotlk-database blaine-ac-faction-free-database
```

### new message 8, block 2

Raw node: `c99562dd-5220-4abb-8224-ae393180403d`. Local paths withheld where present.

```bash
sleep 10; [local-home-path] ps -a --format 'table {{.Names}}\t{{.Status}}' | grep -E 'vanilla-wotlk-database|faction-free-database'
```

### new message 10, block 1

Raw node: `9935243f-0a7f-4f83-aaf8-c693c421bc40`. Local paths withheld where present.

```bash
[local-home-path] start blaine-ac-vanilla-wotlk-authserver
```

### new message 10, block 2

Raw node: `9935243f-0a7f-4f83-aaf8-c693c421bc40`. Local paths withheld where present.

```bash
sleep 5
[local-home-path] ps -a --format 'table {{.Names}}\t{{.Status}}' | grep 'blaine-ac-vanilla-wotlk-authserver'
```

### new message 12, block 1

Raw node: `5a8016cd-dbc1-418d-90ac-f64ef9099b67`. Local paths withheld where present.

```bash
[local-home-path] start \
  blaine-ac-vanilla-wotlk-worldserver \
  blaine-ac-faction-free-worldserver
```

### new message 12, block 2

Raw node: `5a8016cd-dbc1-418d-90ac-f64ef9099b67`. Local paths withheld where present.

```bash
sleep 15
[local-home-path] ps -a \
  --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}' |
grep -E 'vanilla-wotlk-(database|authserver|worldserver)|faction-free-(database|worldserver)'
```

### new message 14, block 1

Raw node: `1172c500-d84b-43be-aa8f-5bb06d030acc`. Local paths withheld where present.

```bash
find [local-project-path] \
  -maxdepth 5 \
  \( -iname '*control*' \
     -o -iname '*console*' \
     -o -iname '*launcher*' \
     -o -iname 'package.json' \
     -o -iname '*.desktop' \) \
  -print 2>/dev/null | sort | head -200
```

### new message 18, block 1

Raw node: `9afd6e26-2e7a-4b2d-8554-a416d06f8ff5`. Local paths withheld where present.

```bash
OUT=[local-home-path]

{
  for ROOT in \
    [local-project-path] \
    [local-project-path]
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

### new message 19, block 1

Raw node: `f7c1adce-7ce1-4571-b1ab-5236ed9cd467`. Local paths withheld where present.

```text
[local-project-path]
```

### new message 19, block 2

Raw node: `f7c1adce-7ce1-4571-b1ab-5236ed9cd467`. Local paths withheld where present.

```text
[local-project-path]
```

### new message 19, block 3

Raw node: `f7c1adce-7ce1-4571-b1ab-5236ed9cd467`. Local paths withheld where present.

```bash
ROOT=[local-project-path]
OUT=[local-home-path]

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

### new message 21, block 1

Raw node: `64ae0674-58c3-4383-8481-bf9fde699730`. Local paths withheld where present.

```bash
ROOT=[local-project-path]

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

### new message 23, block 1

Raw node: `fbda25a8-6e11-453c-8163-7f0c30dfe173`. Local paths withheld where present.

```bash
ROOT=[local-project-path]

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
    [local-home-path] compose \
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

### new message 25, block 1

Raw node: `9675ecb9-cdd3-473f-b62c-ce98750e88e2`. Local paths withheld where present.

```bash
chmod +x ~/Downloads/install-blaine-realm-control.sh
~/Downloads/install-blaine-realm-control.sh
```

### new message 25, block 2

Raw node: `9675ecb9-cdd3-473f-b62c-ce98750e88e2`. Local paths withheld where present.

```text
[local-home-path]
[local-home-path] Realm Control.desktop
```

### new message 29, block 1

Raw node: `dd39ff50-3fc2-4abe-b43e-836cf28740ba`. Local paths withheld where present.

```text
[local-project-path]
```

### new message 36, block 1

Raw node: `c6788393-3961-4511-a524-9c769b3fff56`. Local paths withheld where present.

```text
Can this NPC attack the opposing-faction player?
```

### new message 36, block 2

Raw node: `c6788393-3961-4511-a524-9c769b3fff56`. Local paths withheld where present.

```text
What reaction should the client display for this NPC?
```

### new message 36, block 3

Raw node: `c6788393-3961-4511-a524-9c769b3fff56`. Local paths withheld where present.

```bash
ROOT=[local-project-path]
SRC="$ROOT/repositories/derived/azerothcore-wotlk-faction-free"
OUT=[local-home-path]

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
  [local-home-path] exec \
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

### new message 37, block 1

Raw node: `650a07af-7b44-49bc-a6cb-7f0e21e14686`. Local paths withheld where present.

```cpp
pvpInfo.IsInHostileArea = false;
```

### new message 37, block 2

Raw node: `650a07af-7b44-49bc-a6cb-7f0e21e14686`. Local paths withheld where present.

```bash
ROOT=[local-project-path]
SRC="$ROOT/repositories/derived/azerothcore-wotlk-faction-free"
OUT=[local-home-path]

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

### new message 38, block 1

Raw node: `70acbb70-66a6-450a-b22e-c95421980227`. Local paths withheld where present.

```cpp
UnitScript::OnPatchValuesUpdate(
    Unit const* unit,
    ByteBuffer& valuesUpdateBuf,
    BuildValuesCachePosPointers& posPointers,
    Player* target
)
```

### new message 38, block 2

Raw node: `70acbb70-66a6-450a-b22e-c95421980227`. Local paths withheld where present.

```bash
ROOT=[local-project-path]
SRC="$ROOT/repositories/derived/azerothcore-wotlk-faction-free"
OUT=[local-home-path]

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

### new message 39, block 1

Raw node: `2db10e32-f424-41dd-8465-fcf2d18d5b6a`. Local paths withheld where present.

```bash
ROOT=[local-project-path]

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
  [local-project-path] \
  -type f \
  -iname 'Patch-F.MPQ' \
  -printf '%10s bytes  %p\n' \
  2>/dev/null |
sort

echo
echo "== Known WoW clients =="
find \
  "$ROOT" \
  [local-project-path] \
  -type f \
  -iname 'Wow.exe' \
  -printf '%p\n' \
  2>/dev/null |
sort
```

### new message 41, block 1

Raw node: `cafa0e94-920a-4435-87c2-071f6371365d`. Local paths withheld where present.

```bash
CLIENT=[local-project-path]
PATCH=[local-project-path]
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

### new message 47, block 1

Raw node: `1f7d721a-5bb1-4593-8978-17387a683049`. Local paths withheld where present.

```bash
ACCOUNT_ID="$(
  [local-home-path] exec \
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
[local-home-path] exec \
  blaine-ac-vanilla-wotlk-database \
  sh -lc 'id="$1"; mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
    SELECT realmid, acctid, numchars
    FROM acore_auth.realmcharacters
    WHERE acctid = ${id}
    ORDER BY realmid;
  "' _ "$ACCOUNT_ID"

echo
echo "== Vanilla actual characters =="
[local-home-path] exec \
  blaine-ac-vanilla-wotlk-database \
  sh -lc 'id="$1"; mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
    SELECT guid, name, level, xp, money
    FROM acore_characters.characters
    WHERE account = ${id};
  "' _ "$ACCOUNT_ID"

echo
echo "== Faction Free actual characters =="
[local-home-path] exec \
  blaine-ac-faction-free-database \
  sh -lc 'id="$1"; mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
    SELECT guid, name, level, xp, money
    FROM acore_characters.characters
    WHERE account = ${id};
  "' _ "$ACCOUNT_ID"
```

### new message 51, block 1

Raw node: `c83665df-d684-4930-80e6-14bbedc8674d`. Local paths withheld where present.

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

### new message 59, block 1

Raw node: `4ec306e5-2a52-4c9e-822e-94eb60936bd9`. Local paths withheld where present.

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

### new message 59, block 2

Raw node: `4ec306e5-2a52-4c9e-822e-94eb60936bd9`. Local paths withheld where present.

```bash
ROOT=[local-project-path]
DOCKER=[local-home-path]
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

### new message 61, block 1

Raw node: `e4afccbf-69ee-4759-aa3d-990f75845cdd`. Local paths withheld where present.

```bash
ROOT=[local-project-path]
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

### new message 61, block 2

Raw node: `e4afccbf-69ee-4759-aa3d-990f75845cdd`. Local paths withheld where present.

```text
repositories/derived/azerothcore-wotlk-wargoblin
linux/containers/wargoblin
linux/runtime/wargoblin
linux/databases/wargoblin
linux/builds/wargoblin
```

### new message 63, block 1

Raw node: `cd6ad531-0cb3-4116-9945-3476e75a4e57`. Local paths withheld where present.

```bash
ROOT=[local-project-path]
OUT=[local-home-path]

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

### new message 65, block 1

Raw node: `f32ae29d-fe87-40b8-a81a-3891a23d4f85`. Local paths withheld where present.

```bash
ROOT=[local-project-path]
OUT=[local-home-path]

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

### new message 66, block 1

Raw node: `5bb5d7fd-b34d-4743-99a8-757e090bd2ec`. Local paths withheld where present.

```bash
ROOT=[local-project-path]
DOCKER=[local-home-path]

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

