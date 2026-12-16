# Assistance in Troubleshooting — historical reconciliation

- New Markdown `extracted_chats/Azerothcore/Assistance in Troubleshooting_6a5c8a6b-a408-83e8-a887-94df0b8ad414.md` blob `510e9abbfd73d43348d251f22eac836c7da804eb`; raw blob `e2413f2ed754f8dc2d06f6c049854ab32cd9da95`.
- Original Markdown `exported_chats/Assistance in Troubleshooting_6a5c8a6b-a408-83e8-a887-94df0b8ad414.md` blob `2c6924bfb2bebd664f92acd0b4086c645e800f37`; raw blob `9d8d4533731e6e4da52549dd098288b450b0a262` in original repo.
- 156/156 new and 184/184 old Markdown entries matched raw node text (whitespace normalization and attachment markers); raw nodes active/total 356/370 new, 348/362 old. 362 shared IDs. Older export's tool/progress details are retained in source, not republished wholesale.
- 104 new / 104 old fenced blocks; 96 distinct new / 96 distinct old. 0 older-exclusive distinct fenced blocks. 0 blocks withheld from derivative for potential credential/private/encoded content. 6 recoverable artifact creation/patch payloads (sanitized local paths, not byte-exact as delivered); image attachments are source references, no binary recovery.

## Findings

Initial Wargoblin clone accidentally contaminated with Faction Free material; user corrected parent rule: only clean Vanilla WotLK baseline; independent DB/character state, shared auth only. Corrected build/import and world readiness; user confirmed client realm visible. Reusable clone script created then fixed SQL preflight bug; ARAC and Ultimate placeholders cloned successfully per reports, no feature mods installed; five realm menu user confirmed. Realm Control v2 wrong missing/stopped-state semantics; v3 replacements and mock validation, then user-reported all-five start/status working. One shared client addon bundle symlink repaired into correct Interface/AddOns path; no original third-party addon payloads published. July 19 handoff recovered; five realms and actual operation distinguished from future Wargoblin/ARAC/Ultimate content implementation.

## Original repository comparison

ADR-0002 shared auth and realm isolation, ADR-0016 clean baseline image build, original realm-control architecture all relevant. Executable clone/installer/controller snapshots absent by exact filename in original inventory; preserve file-creation versions and patches, including superseded v2 and distinct v3 payloads. Do not apply script variants or create real deployments.

## Recovered historical file-creation artifacts


### Historical creation or patch payload 1

Raw node `0464a87b-53ad-4f5a-9ab1-645893c4552f`, 1274 characters before path sanitization. Historical patch file-generation code. Not a runnable current release.

```python
from pathlib import Path
import re, subprocess

path = Path("/mnt/data/clone-vanilla-realm.sh")
text = path.read_text(encoding="utf-8")

text, count1 = re.subn(
    r'''CONFLICTS=\$\(\n.*?\n\)\n\n\[\[ "\$CONFLICTS" == "0" \]\]''',
    '''CONFLICTS=$(
  "$DOCKER" exec -i "$VAN_DB_CONTAINER" \\
    sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse' \\
    2>/dev/null <<SQL
SELECT COUNT(*)
FROM acore_auth.realmlist
WHERE id = $REALM_ID
   OR name = '$REALM_NAME'
   OR port = $HOST_PORT;
SQL
)

[[ "$CONFLICTS" == "0" ]]''',
    text,
    count=1,
    flags=re.S,
)

text, count2 = re.subn(
    r'''REGISTERED=\$\(\n.*?\n\)\n\[\[ "\$REGISTERED" == "1" \]\]''',
    '''REGISTERED=$(
  "$DOCKER" exec -i "$VAN_DB_CONTAINER" \\
    sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse' \\
    2>/dev/null <<SQL
SELECT COUNT(*)
FROM acore_auth.realmlist
WHERE id = $REALM_ID
  AND name = '$REALM_NAME'
  AND port = $HOST_PORT;
SQL
)
[[ "$REGISTERED" == "1" ]]''',
    text,
    count=1,
    flags=re.S,
)

print("patched blocks:", count1, count2)
path.write_text(text, encoding="utf-8")

result = subprocess.run(["bash", "-n", str(path)], capture_output=True, text=True)
print("bash -n:", "PASS" if result.returncode == 0 else "FAIL")
if result.stderr:
    print(result.stderr)

```

### Historical creation or patch payload 2

Raw node `1f00adaf-f607-4d77-bbd1-6a356c1b4b42`, 3459 characters before path sanitization. Original script literal. Not a runnable current release.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
umask 077

usage() {
  cat <<'EOF'
Usage:
  clone-vanilla-realm.sh "Realm Name" slug REALM_ID HOST_PORT

Example:
  clone-vanilla-realm.sh "Example Realm" example-realm 4 8088

Creates, builds, initializes, registers, starts, and validates one new
Vanilla-derived AzerothCore realm. It never uses another derived realm
as a clone source.
EOF
}

die() {
  echo "ERROR: $*" >&2
  exit 1
}

[[ $# -eq 4 ]] || { usage; exit 2; }

REALM_NAME=$1
SLUG=$2
REALM_ID=$3
HOST_PORT=$4

[[ "$REALM_NAME" =~ ^[A-Za-z0-9][A-Za-z0-9._\ -]*$ ]] ||
  die "Realm name may contain letters, numbers, spaces, periods, underscores, and hyphens."

[[ "$SLUG" =~ ^[a-z0-9]+(-[a-z0-9]+)*$ ]] ||
  die "Slug must use lowercase letters, numbers, and single hyphens."

[[ "$REALM_ID" =~ ^[0-9]+$ ]] && (( REALM_ID >= 2 )) ||
  die "Realm ID must be an integer of 2 or greater."

[[ "$HOST_PORT" =~ ^[0-9]+$ ]] &&
  (( HOST_PORT >= 1024 && HOST_PORT <= 65535 )) ||
  die "Host port must be between 1024 and 65535."

ROOT=${AZEROTHCORE_ROOT:-[local-project-path]
DOCKER=${DOCKER_BIN:-[local-home-path]
[[ -x "$DOCKER" ]] || DOCKER=docker
command -v "$DOCKER" >/dev/null 2>&1 || die "Docker command not found."
command -v rsync >/dev/null 2>&1 || die "rsync is required."
command -v python3 >/dev/null 2>&1 || die "python3 is required."
command -v gzip >/dev/null 2>&1 || die "gzip is required."

VAN_SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-vanilla"
VAN_CONTAINERS="$ROOT/linux/containers/vanilla-wotlk"
VAN_RUNTIME="$ROOT/linux/runtime/vanilla-wotlk"

DST_SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-$SLUG"
DST_CONTAINERS="$ROOT/linux/containers/$SLUG"
DST_RUNTIME="$ROOT/linux/runtime/$SLUG"
DST_DATABASES="$ROOT/linux/databases/$SLUG"
DST_BUILDS="$ROOT/linux/builds/$SLUG"
COMPOSE="$DST_CONTAINERS/compose.yaml"
WORLD_CONF="$DST_RUNTIME/etc/worldserver.conf"

VAN_DB_CONTAINER=blaine-ac-vanilla-wotlk-database
DST_DB_CONTAINER="blaine-ac-$SLUG-database"
DST_WORLD_CONTAINER="blaine-ac-$SLUG-worldserver"
SHARED_NETWORK=blaine-ac-vanilla-wotlk-network

BUILD_LOG="$DST_BUILDS/logs/build.log"
IMPORT_LOG="$DST_BUILDS/logs/db-import.log"
START_LOG="$DST_BUILDS/logs/startup.log"
STAMP=$(date +%Y%m%d-%H%M%S)

echo "== Preflight =="

for required in \
  "$VAN_SOURCE" \
  "$VAN_CONTAINERS/compose.yaml" \
  "$VAN_RUNTIME/etc/worldserver.conf"
do
  [[ -e "$required" ]] || die "Missing Vanilla source: $required"
done

"$DOCKER" network inspect "$SHARED_NETWORK" >/dev/null 2>&1 ||
  die "Shared Vanilla auth network is unavailable."

"$DOCKER" inspect "$VAN_DB_CONTAINER" >/dev/null 2>&1 ||
  die "Vanilla database container is unavailable."

for destination in \
  "$DST_SOURCE" \
  "$DST_CONTAINERS" \
  "$DST_RUNTIME" \
  "$DST_DATABASES" \
  "$DST_BUILDS"
do
  [[ ! -e "$destination" ]] ||
    die "Destination already exists: $destination"
done

if "$DOCKER" ps -a --format '{{.Names}}' |
  grep -qxE "blaine-ac-${SLUG}-(database|db-import|client-data-init|worldserver|authserver)"
then
  die "A Docker container already exists for slug $SLUG."
fi

if ss -ltnH 2>/dev/null | awk '{print $4}' | grep -Eq ":${HOST_PORT}$"; then
  die "Host port $HOST_PORT is already listening."
fi

CONFLICTS=$(
  "$DOCKER" exec "$VAN_DB_CONTAINER" \
    sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
      SELECT COUNT(*)
      FROM acore_auth.realmlist
      WHERE id = '"$REALM_ID"'
         OR name = '\
```

### Historical creation or patch payload 3

Raw node `74a91f95-b795-4340-b3c3-e6b55e43b7e4`, 1755 characters before path sanitization. Historical patch file-generation code. Not a runnable current release.

```python
from pathlib import Path
import subprocess

path = Path("/mnt/data/clone-vanilla-realm.sh")
text = path.read_text(encoding="utf-8")

old = '''CONFLICTS=$(
  "$DOCKER" exec "$VAN_DB_CONTAINER" \\
    sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
      SELECT COUNT(*)
      FROM acore_auth.realmlist
      WHERE id = '"$REALM_ID"'
         OR name = '\\'''"$REALM_NAME"'\\'
         OR port = '"$HOST_PORT"';
    "' 2>/dev/null
)
'''

new = '''CONFLICTS=$(
  "$DOCKER" exec -i "$VAN_DB_CONTAINER" \\
    sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse' \\
    2>/dev/null <<SQL
SELECT COUNT(*)
FROM acore_auth.realmlist
WHERE id = $REALM_ID
   OR name = '$REALM_NAME'
   OR port = $HOST_PORT;
SQL
)
'''

if old not in text:
    raise SystemExit("Preflight query block not found")
text = text.replace(old, new, 1)

old = '''REGISTERED=$(
  "$DOCKER" exec "$VAN_DB_CONTAINER" \\
    sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
      SELECT COUNT(*)
      FROM acore_auth.realmlist
      WHERE id = '"$REALM_ID"'
        AND name = '\\'''"$REALM_NAME"'\\'
        AND port = '"$HOST_PORT"';
    "' 2>/dev/null
)
'''

new = '''REGISTERED=$(
  "$DOCKER" exec -i "$VAN_DB_CONTAINER" \\
    sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse' \\
    2>/dev/null <<SQL
SELECT COUNT(*)
FROM acore_auth.realmlist
WHERE id = $REALM_ID
  AND name = '$REALM_NAME'
  AND port = $HOST_PORT;
SQL
)
'''

if old not in text:
    raise SystemExit("Registration verification block not found")
text = text.replace(old, new, 1)

path.write_text(text, encoding="utf-8")
result = subprocess.run(["bash", "-n", str(path)], capture_output=True, text=True)
print("bash -n:", "PASS" if result.returncode == 0 else "FAIL")
if result.stderr:
    print(result.stderr)

```

### Historical creation or patch payload 4

Raw node `7bf9bfdf-49e6-4f8b-97bc-eada49678201`, 14065 characters before path sanitization. Original script literal. Not a runnable current release.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
umask 077

ROOT="[local-project-path]"
PROJECT_CONTROL="$ROOT/linux/tools/blaine-realm-control"
LOCAL_CONTROL="$HOME/.local/bin/blaine-realm-control"
DESKTOP_FILE="$HOME/Desktop/blAIne Realm Control.desktop"
STAMP="$(date +%Y%m%d-%H%M%S)"

[[ -d "$ROOT" ]] || {
  echo "ERROR: AzerothCore project drive is not mounted at:"
  echo "  $ROOT"
  exit 1
}

mkdir -p \
  "$ROOT/linux/tools" \
  "$HOME/.local/bin" \
  "$HOME/Desktop" \
  "$ROOT/private/backups/realm-control"

for existing in "$PROJECT_CONTROL" "$LOCAL_CONTROL" "$DESKTOP_FILE"; do
  if [[ -e "$existing" || -L "$existing" ]]; then
    name="$(basename "$existing")"
    cp -aL -- "$existing" \
      "$ROOT/private/backups/realm-control/${name}.${STAMP}.bak"
  fi
done

cat > "$PROJECT_CONTROL" <<'CONTROL_SCRIPT'
#!/usr/bin/env bash
set -uo pipefail

VERSION="2.0.0"
ROOT="[local-project-path]"
DOCKER="[local-home-path]"
[[ -x "$DOCKER" ]] || DOCKER="docker"

REALM_SLUGS=(
  "vanilla-wotlk"
  "faction-free"
  "wargoblin"
  "arac"
  "ultimate"
)

declare -A REALM_NAMES=(
  ["vanilla-wotlk"]="Vanilla WotLK"
  ["faction-free"]="Faction Free"
  ["wargoblin"]="Wargoblin"
  ["arac"]="ARAC"
  ["ultimate"]="Ultimate"
)

declare -A REALM_IDS=(
  ["vanilla-wotlk"]="1"
  ["faction-free"]="2"
  ["wargoblin"]="3"
  ["arac"]="4"
  ["ultimate"]="5"
)

declare -A REALM_PORTS=(
  ["vanilla-wotlk"]="8085"
  ["faction-free"]="8086"
  ["wargoblin"]="8087"
  ["arac"]="8088"
  ["ultimate"]="8089"
)

declare -A REALM_NOTES=(
  ["vanilla-wotlk"]="canonical Vanilla parent"
  ["faction-free"]="Faction Free"
  ["wargoblin"]="Vanilla placeholder; Wargoblin mod pending"
  ["arac"]="Vanilla placeholder; ARAC mod pending"
  ["ultimate"]="Vanilla placeholder; combined integration pending"
)

VANILLA_DB="blaine-ac-vanilla-wotlk-database"
VANILLA_AUTH="blaine-ac-vanilla-wotlk-authserver"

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
  printf '%s\n' "AzerothCore five-realm local manager — v${VERSION}"
  printf '%s\n\n' "Shared authentication: Vanilla WotLK only"
}

fail() {
  printf '%s\n' "${RED}ERROR:${RESET} $*" >&2
  return 1
}

realm_dir() {
  printf '%s/linux/containers/%s' "$ROOT" "$1"
}

realm_compose() {
  local slug="$1"
  shift
  local dir
  dir="$(realm_dir "$slug")"

  (
    cd "$dir" &&
    "$DOCKER" compose -f compose.yaml "$@"
  )
}

database_container() {
  printf 'blaine-ac-%s-database' "$1"
}

world_container() {
  printf 'blaine-ac-%s-worldserver' "$1"
}

container_exists() {
  "$DOCKER" inspect "$1" >/dev/null 2>&1
}

container_running() {
  [[ "$("$DOCKER" inspect -f '{{.State.Running}}' "$1" 2>/dev/null || true)" == "true" ]]
}

container_state() {
  "$DOCKER" inspect -f '{{.State.Status}}' "$1" 2>/dev/null || printf 'missing'
}

container_health() {
  "$DOCKER" inspect \
    -f '{{if .State.Health}}{{.State.Health.Status}}{{else}}none{{end}}' \
    "$1" 2>/dev/null || printf 'missing'
}

check_prerequisites() {
  command -v "$DOCKER" >/dev/null 2>&1 ||
    fail "Docker command is unavailable: $DOCKER"

  [[ -d "$ROOT" ]] ||
    fail "Project drive is not mounted at $ROOT"

  local slug compose
  for slug in "${REALM_SLUGS[@]}"; do
    compose="$(realm_dir "$slug")/compose.yaml"
    [[ -f "$compose" ]] ||
      fail "Missing realm Compose file: $compose"
  done

  "$DOCKER" info >/dev/null 2>&1 ||
    fail "Docker is not running or is unavailable."
}

wait_for_running() {
  local container="$1"
  local timeout="${2:-60}"
  local elapsed=0

  while (( elapsed < timeout )); do
    if container_running "$container"; then
      return 0
    fi

    local state
    state="$(container_state "$container")"

    if [[ "$state" == "exited" || "$state" == "dead" ]]; then
      fail "$container exited before reaching a running state."
      return 1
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

    if [[ "$state" == "running" &&
          ( "$health" == "healthy" || "$health" == "none" ) ]]; then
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
  "$DOCKER" logs --tail 80 "$container" 2>&1 || true
}

start_existing_or_compose() {
  local slug="$1"
  local db world

  db="$(database_container "$slug")"
  world="$(world_container "$slug")"

  if container_exists "$db" && container_exists "$world"; then
    if ! container_running "$db"; then
      printf '%s\n' "${CYAN}Starting ${REALM_NAMES[$slug]} database...${RESET}"
      "$DOCKER" start "$db" >/dev/null || return 1
    fi

    if ! wait_for_healthy "$db"; then
      show_failure_logs "$db"
      return 1
    fi

    if ! container_running "$world"; then
      printf '%s\n' "${CYAN}Starting ${REALM_NAMES[$slug]} worldserver...${RESET}"
      "$DOCKER" start "$world" >/dev/null || return 1
    fi
  else
    printf '%s\n' "${CYAN}Creating/starting ${REALM_NAMES[$slug]} runtime...${RESET}"
    realm_compose "$slug" up -d --no-build worldserver || return 1
  fi

  if ! wait_for_running "$world" 90; then
    show_failure_logs "$world"
    return 1
  fi
}

start_shared_services() {
  local db="$VANILLA_DB"
  local auth="$VANILLA_AUTH"

  if ! container_exists "$db"; then
    printf '%s\n' "${CYAN}Creating shared Vanilla database...${RESET}"
    realm_compose "vanilla-wotlk" up -d --no-build database || return 1
  elif ! container_running "$db"; then
    printf '%s\n' "${CYAN}Starting shared Vanilla database...${RESET}"
    "$DOCKER" start "$db" >/dev/null || return 1
  fi

  if ! wait_for_healthy "$db"; then
    show_failure_logs "$db"
    return 1
  fi

  if ! container_exists "$auth"; then
    printf '%s\n' "${CYAN}Creating shared Vanilla authserver...${RESET}"
    realm_compose "vanilla-wotlk" up -d --no-build authserver || return 1
  elif ! container_running "$auth"; then
    printf '%s\n' "${CYAN}Starting shared Vanilla authserver...${RESET}"
    "$DOCKER" start "$auth" >/dev/null || return 1
  fi

  if ! wait_for_running "$auth" 60; then
    show_failure_logs "$auth"
    return 1
  fi
}

start_realm() {
  local slug="$1"

  check_prerequisites || return 1
  start_shared_services || return 1
  start_existing_or_compose "$slug" || return 1

  printf '%s\n' "${GREEN}${REALM_NAMES[$slug]} is online on port ${REALM_PORTS[$slug]}.${RESET}"
}

any_derived_world_running() {
  local slug world

  for slug in "faction-free" "wargoblin" "arac" "ultimate"; do
    world="$(world_container "$slug")"
    if container_running "$world"; then
      return 0
    fi
  done

  return 1
}

stop_container_if_running() {
  local container="$1"

  if container_running "$container"; then
    "$DOCKER" stop "$container" >/dev/null
  fi
}

stop_realm() {
  local slug="$1"
  local db world

  check_prerequisites || return 1

  db="$(database_container "$slug")"
  world="$(world_container "$slug")"

  printf '%s\n' "${CYAN}Stopping ${REALM_NAMES[$slug]}...${RESET}"
  stop_container_if_running "$world"

  if [[ "$slug" == "vanilla-wotlk" ]]; then
    if any_derived_world_running; then
      printf '%s\n' "${YELLOW}Shared Vanilla database/authserver remain online because another realm is running.${RESET}"
    else
      stop_container_if_running "$VANILLA_AUTH"
      stop_container_if_running "$VANILLA_DB"
    fi
  else
    stop_container_if_running "$db"
  fi

  printf '%s\n' "${GREEN}${REALM_NAMES[$slug]} is stopped.${RESET}"
}

restart_realm() {
  local slug="$1"

  stop_realm "$slug" || return 1
  start_realm "$slug"
}

start_all() {
  local slug

  check_prerequisites || return 1
  start_shared_services || return 1

  for slug in "${REALM_SLUGS[@]}"; do
    start_existing_or_compose "$slug" || return 1
  done

  printf '%s\n' "${GREEN}All five realms are online.${RESET}"
}

stop_all() {
  local slug db world

  check_prerequisites || return 1
  printf '%s\n' "${CYAN}Stopping all five realms...${RESET}"

  for slug in "ultimate" "arac" "wargoblin" "faction-free" "vanilla-wotlk"; do
    world="$(world_container "$slug")"
    stop_container_if_running "$world"
  done

  for slug in "ultimate" "arac" "wargoblin" "faction-free"; do
    db="$(database_container "$slug")"
    stop_container_if_running "$db"
  done

  stop_container_if_running "$VANILLA_AUTH"
  stop_container_if_running "$VANILLA_DB"

  printf '%s\n' "${GREEN}All five realms and shared services are stopped.${RESET}"
}

status_detail() {
  local container="$1"
  local state health

  state="$(container_state "$container")"
  health="$(container_health "$container")"

  if [[ "$state" == "running" ]]; then
    if [[ "$health" == "healthy" || "$health" == "none" ]]; then
      printf '%b' "${GREEN}${state}${RESET}"
    else
      printf '%b' "${YELLOW}${state}; health=${health}${RESET}"
    fi
  elif [[ "$state" == "exited" || "$state" == "created" ]]; then
    printf '%b' "${YELLOW}${state}${RESET}"
  else
    printf '%b' "${RED}${state}${RESET}"
  fi
}

show_status() {
  local slug db world

  check_prerequisites || return 1

  printf '%s\n' "${BOLD}Shared infrastructure${RESET}"
  printf '  %-26s %b\n' "Vanilla database" "$(status_detail "$VANILLA_DB")"
  printf '  %-26s %b\n' "Authentication server" "$(status_detail "$VANILLA_AUTH")"

  printf '\n%s\n' "${BOLD}Realms${RESET}"
  printf '  %-16s %-8s %-20s %-20s %s\n' \
    "Realm" "Port" "Database" "Worldserver" "Role"

  for slug in "${REALM_SLUGS[@]}"; do
    db="$(database_container "$slug")"
    world="$(world_container "$slug")"

    printf '  %-16s %-8s %-20b %-20b %s\n' \
      "${REALM_NAMES[$slug]}" \
      "${REALM_PORTS[$slug]}" \
      "$(status_detail "$db")" \
      "$(status_detail "$world")" \
      "${REALM_NOTES[$slug]}"
  done

  printf '\n%s\n' "${BOLD}Published local ports${RESET}"
  "$DOCKER" ps --format '  {{.Names}}  {{.Ports}}' |
    grep -E 'blaine-ac-(vanilla-wotlk|faction-free|wargoblin|arac|ultimate)-(authserver|worldserver)' ||
    printf '%s\n' "  none"
}

select_realm() {
  local index=1 slug choice

  printf '%s\n' "Select realm:"
  for slug in "${REALM_SLUGS[@]}"; do
    printf '  %d) %s (ID %s, port %s)\n' \
      "$index" \
      "${REALM_NAMES[$slug]}" \
      "${REALM_IDS[$slug]}" \
      "${REALM_PORTS[$slug]}"
    ((index++))
  done

  printf '%s' "Selection: "
  read -r choice

  case "$choice" in
    1) SELECTED_SLUG="vanilla-wotlk" ;;
    2) SELECTED_SLUG="faction-free" ;;
    3) SELECTED_SLUG="wargoblin" ;;
    4) SELECTED_SLUG="arac" ;;
    5) SELECTED_SLUG="ultimate" ;;
    *)
      printf '%s\n' "${YELLOW}Invalid realm selection.${RESET}"
      return 1
      ;;
  esac
}

show_logs() {
  local choice container

  check_prerequisites || return 1

  printf '%s\n' "Log target:"
  printf '%s\n' "  1) Realm worldserver"
  printf '%s\n' "  2) Realm database"
  printf '%s\n' "  3) Shared authentication server"
  printf '%s' "Selection: "
  read -r choice

  case "$choice" in
    1)
      select_realm || return 1
      container="$(world_container "$SELECTED_SLUG")"
      ;;
    2)
      select_realm || return 1
      container="$(database_container "$SELECTED_SLUG")"
      ;;
    3)
      container="$VANILLA_AUTH"
      ;;
    *)
      printf '%s\n' "${YELLOW}Invalid log selection.${RESET}"
      return 1
      ;;
  esac

  printf '\n%s\n' "${BOLD}Recent logs: $container${RESET}"
  "$DOCKER" logs --tail 120 "$container" 2>&1 ||
    printf '%s\n' "${RED}Container is missing or logs are unavailable.${RESET}"
}

main_menu() {
  local action

  while true; do
    header
    show_status 2>/dev/null || true

    printf '\n%s\n' "${BOLD}Actions${RESET}"
    printf '%s\n' "  1) Start all five realms"
    printf '%s\n' "  2) Stop all five realms"
    printf '%s\n' "  3) Start one realm"
    printf '%s\n' "  4) Stop one realm"
    printf '%s\n' "  5) Restart one realm"
    printf '%s\n' "  6) View recent logs"
    printf '%s\n' "  7) Refresh status"
    printf '%s\n' "  0) Exit"
    printf '\n%s' "Select: "
    read -r action

    printf '\n'
    case "$action" in
      1) start_all; pause ;;
      2) stop_all; pause ;;
      3) select_realm && start_realm "$SELECTED_SLUG"; pause ;;
      4) select_realm && stop_realm "$SELECTED_SLUG"; pause ;;
      5) select_realm && restart_realm "$SELECTED_SLUG"; pause ;;
      6) show_logs; pause ;;
      7) ;;
      0) exit 0 ;;
      *) printf '%s\n' "${YELLOW}Invalid selection.${RESET}"; pause ;;
    esac
  done
}

case "${1:-}" in
  --status)
    show_status
    ;;
  --version)
    printf '%s\n' "blAIne Realm Control $VERSION"
    ;;
  "")
    main_menu
    ;;
  *)
    printf '%s\n' "Usage: blaine-realm-control [--status|--version]" >&2
    exit 2
    ;;
esac
CONTROL_SCRIPT

chmod 700 "$PROJECT_CONTROL"

rm -f "$LOCAL_CONTROL"
ln -s "$PROJECT_CONTROL" "$LOCAL_CONTROL"

cat > "$DESKTOP_FILE" <<DESKTOP
[Desktop Entry]
Type=Application
Name=blAIne Realm Control
Comment=Manage all five local AzerothCore realms
Exec=konsole -e $LOCAL_CONTROL
Icon=utilities-terminal
Terminal=false
Categories=Game;Utility;
StartupNotify=true
DESKTOP

chmod 700 "$DESKTOP_FILE"

bash -n "$PROJECT_CONTROL"

"$PROJECT_CONTROL" --version

echo
echo "INSTALL: PASS"
echo "Project executable:"
echo "  $PROJECT_CONTROL"
echo "Local launcher:"
echo "  $LOCAL_CONTROL"
echo "Desktop shortcut:"
echo "  $DESKTOP_FILE"
echo "Backup directory:"
echo "  $ROOT/private/backups/realm-control"

```

### Historical creation or patch payload 5

Raw node `7ccaa4eb-adb0-4fe3-a421-4e8e2007eee6`, 13150 characters before path sanitization. Original script literal. Not a runnable current release.

```bash
#!/usr/bin/env bash
set -uo pipefail

VERSION="3.0.0"
ROOT="${BLAINE_AZEROTHCORE_ROOT:-[local-project-path]"
DOCKER="${BLAINE_DOCKER_BIN:-[local-home-path]"
[[ -x "$DOCKER" ]] || DOCKER="docker"

REALMS=(vanilla-wotlk faction-free wargoblin arac ultimate)

declare -A NAMES=(
  [vanilla-wotlk]="Vanilla WotLK"
  [faction-free]="Faction Free"
  [wargoblin]="Wargoblin"
  [arac]="ARAC"
  [ultimate]="Ultimate"
)

declare -A IDS=(
  [vanilla-wotlk]=1
  [faction-free]=2
  [wargoblin]=3
  [arac]=4
  [ultimate]=5
)

declare -A PORTS=(
  [vanilla-wotlk]=8085
  [faction-free]=8086
  [wargoblin]=8087
  [arac]=8088
  [ultimate]=8089
)

declare -A ROLES=(
  [vanilla-wotlk]="canonical Vanilla parent"
  [faction-free]="Faction Free"
  [wargoblin]="Vanilla placeholder; Wargoblin mod pending"
  [arac]="Vanilla placeholder; ARAC mod pending"
  [ultimate]="Vanilla placeholder; combined integration pending"
)

VANILLA_DB="blaine-ac-vanilla-wotlk-database"
VANILLA_AUTH="blaine-ac-vanilla-wotlk-authserver"

pause() {
  printf '\nPress Enter to continue...'
  read -r _ || true
}

fail() {
  printf 'ERROR: %s\n' "$*" >&2
  return 1
}

realm_dir() {
  printf '%s/linux/containers/%s' "$ROOT" "$1"
}

compose_file() {
  printf '%s/compose.yaml' "$(realm_dir "$1")"
}

db_container() {
  printf 'blaine-ac-%s-database' "$1"
}

world_container() {
  printf 'blaine-ac-%s-worldserver' "$1"
}

valid_slug() {
  local candidate="${1:-}"
  local slug
  for slug in "${REALMS[@]}"; do
    [[ "$candidate" == "$slug" ]] && return 0
  done
  return 1
}

compose() {
  local slug="$1"
  shift
  local dir
  dir="$(realm_dir "$slug")"

  (
    cd "$dir" &&
    "$DOCKER" compose -f compose.yaml "$@"
  )
}

docker_ready() {
  "$DOCKER" info >/dev/null 2>&1
}

container_exists() {
  "$DOCKER" inspect "$1" >/dev/null 2>&1
}

container_running() {
  [[ "$("$DOCKER" inspect -f '{{.State.Running}}' "$1" 2>/dev/null || true)" == "true" ]]
}

container_raw_state() {
  "$DOCKER" inspect -f '{{.State.Status}}' "$1" 2>/dev/null || true
}

container_raw_health() {
  "$DOCKER" inspect \
    -f '{{if .State.Health}}{{.State.Health.Status}}{{else}}none{{end}}' \
    "$1" 2>/dev/null || true
}

display_state() {
  local container="$1"
  local state health

  if ! container_exists "$container"; then
    printf 'stopped'
    return 0
  fi

  state="$(container_raw_state "$container")"
  health="$(container_raw_health "$container")"

  case "$state" in
    running)
      case "$health" in
        healthy|none|"") printf 'running' ;;
        starting) printf 'starting' ;;
        unhealthy) printf 'unhealthy' ;;
        *) printf 'running/%s' "$health" ;;
      esac
      ;;
    restarting) printf 'restarting' ;;
    paused) printf 'paused' ;;
    created|exited|dead|"") printf 'stopped' ;;
    *) printf '%s' "$state" ;;
  esac
}

check_static() {
  [[ -d "$ROOT" ]] || {
    fail "Project drive is not mounted at $ROOT"
    return 1
  }

  local slug file
  for slug in "${REALMS[@]}"; do
    file="$(compose_file "$slug")"
    [[ -f "$file" ]] || {
      fail "Missing Compose definition for ${NAMES[$slug]}: $file"
      return 1
    }
  done

  return 0
}

check_operational() {
  check_static || return 1

  command -v "$DOCKER" >/dev/null 2>&1 || {
    fail "Docker command is unavailable: $DOCKER"
    return 1
  }

  docker_ready || {
    fail "Docker is not running or cannot be reached."
    return 1
  }

  return 0
}

wait_running() {
  local container="$1"
  local timeout="${2:-90}"
  local elapsed=0
  local state

  while (( elapsed < timeout )); do
    container_running "$container" && return 0

    state="$(container_raw_state "$container")"
    if [[ "$state" == "exited" || "$state" == "dead" ]]; then
      return 1
    fi

    sleep 1
    ((elapsed++))
  done

  return 1
}

wait_healthy() {
  local container="$1"
  local timeout="${2:-120}"
  local elapsed=0
  local state health

  while (( elapsed < timeout )); do
    state="$(container_raw_state "$container")"
    health="$(container_raw_health "$container")"

    if [[ "$state" == "running" &&
          ( "$health" == "healthy" || "$health" == "none" || -z "$health" ) ]]; then
      return 0
    fi

    if [[ "$state" == "exited" || "$state" == "dead" ]]; then
      return 1
    fi

    sleep 2
    ((elapsed+=2))
  done

  return 1
}

show_failure_logs() {
  local container="$1"
  printf '\nRecent logs for %s:\n' "$container"
  "$DOCKER" logs --tail 80 "$container" 2>&1 || true
}

start_shared() {
  printf 'Starting shared Vanilla database and authentication services...\n'

  if container_exists "$VANILLA_DB"; then
    container_running "$VANILLA_DB" ||
      "$DOCKER" start "$VANILLA_DB" >/dev/null ||
      return 1
  else
    compose vanilla-wotlk up -d --no-build database ||
      return 1
  fi

  if ! wait_healthy "$VANILLA_DB"; then
    show_failure_logs "$VANILLA_DB"
    fail "Shared Vanilla database did not become healthy."
    return 1
  fi

  if container_exists "$VANILLA_AUTH"; then
    container_running "$VANILLA_AUTH" ||
      "$DOCKER" start "$VANILLA_AUTH" >/dev/null ||
      return 1
  else
    compose vanilla-wotlk up -d --no-build authserver ||
      return 1
  fi

  if ! wait_running "$VANILLA_AUTH" 60; then
    show_failure_logs "$VANILLA_AUTH"
    fail "Shared authentication server did not remain running."
    return 1
  fi
}

start_runtime() {
  local slug="$1"
  local world

  world="$(world_container "$slug")"
  printf 'Starting %s...\n' "${NAMES[$slug]}"

  compose "$slug" up -d --no-build worldserver ||
    return 1

  if ! wait_running "$world" 120; then
    show_failure_logs "$world"
    fail "${NAMES[$slug]} worldserver did not remain running."
    return 1
  fi
}

start_realm() {
  local slug="$1"

  valid_slug "$slug" || {
    fail "Unknown realm slug: $slug"
    return 1
  }

  check_operational || return 1
  start_shared || return 1
  start_runtime "$slug" || return 1

  printf '%s is online on port %s.\n' "${NAMES[$slug]}" "${PORTS[$slug]}"
}

derived_world_running() {
  local slug
  for slug in faction-free wargoblin arac ultimate; do
    container_running "$(world_container "$slug")" && return 0
  done
  return 1
}

stop_service_if_present() {
  local slug="$1"
  local service="$2"
  local container="$3"

  if container_exists "$container"; then
    compose "$slug" stop "$service" >/dev/null 2>&1 ||
      "$DOCKER" stop "$container" >/dev/null 2>&1 ||
      true
  fi
}

stop_realm() {
  local slug="$1"
  local db world

  valid_slug "$slug" || {
    fail "Unknown realm slug: $slug"
    return 1
  }

  check_operational || return 1

  db="$(db_container "$slug")"
  world="$(world_container "$slug")"

  printf 'Stopping %s...\n' "${NAMES[$slug]}"
  stop_service_if_present "$slug" worldserver "$world"

  if [[ "$slug" == "vanilla-wotlk" ]]; then
    if derived_world_running; then
      printf 'Shared Vanilla database and authserver remain online because another realm is running.\n'
    else
      stop_service_if_present vanilla-wotlk authserver "$VANILLA_AUTH"
      stop_service_if_present vanilla-wotlk database "$VANILLA_DB"
    fi
  else
    stop_service_if_present "$slug" database "$db"
  fi

  printf '%s is stopped.\n' "${NAMES[$slug]}"
}

restart_realm() {
  local slug="$1"
  stop_realm "$slug" || return 1
  start_realm "$slug"
}

start_all() {
  local slug

  check_operational || return 1
  start_shared || return 1

  for slug in "${REALMS[@]}"; do
    start_runtime "$slug" || return 1
  done

  printf 'All five realms are online.\n'
}

stop_all() {
  local slug

  check_operational || return 1
  printf 'Stopping all five realms...\n'

  for slug in ultimate arac wargoblin faction-free vanilla-wotlk; do
    stop_service_if_present \
      "$slug" \
      worldserver \
      "$(world_container "$slug")"
  done

  for slug in ultimate arac wargoblin faction-free; do
    stop_service_if_present \
      "$slug" \
      database \
      "$(db_container "$slug")"
  done

  stop_service_if_present vanilla-wotlk authserver "$VANILLA_AUTH"
  stop_service_if_present vanilla-wotlk database "$VANILLA_DB"

  printf 'All five realms and shared services are stopped.\n'
}

show_status() {
  local slug

  check_static || return 1

  printf 'blAIne Realm Control %s\n\n' "$VERSION"

  if ! command -v "$DOCKER" >/dev/null 2>&1 || ! docker_ready; then
    printf 'Docker: unavailable\n'
    return 1
  fi

  printf 'Shared infrastructure\n'
  printf '  %-28s %s\n' \
    "Vanilla database" \
    "$(display_state "$VANILLA_DB")"
  printf '  %-28s %s\n' \
    "Authentication server" \
    "$(display_state "$VANILLA_AUTH")"

  printf '\nRealms\n'
  printf '  %-16s %-4s %-6s %-12s %-12s %s\n' \
    "Realm" "ID" "Port" "Database" "Worldserver" "Role"

  for slug in "${REALMS[@]}"; do
    printf '  %-16s %-4s %-6s %-12s %-12s %s\n' \
      "${NAMES[$slug]}" \
      "${IDS[$slug]}" \
      "${PORTS[$slug]}" \
      "$(display_state "$(db_container "$slug")")" \
      "$(display_state "$(world_container "$slug")")" \
      "${ROLES[$slug]}"
  done
}

show_logs() {
  local slug="$1"
  local target="${2:-worldserver}"
  local container

  valid_slug "$slug" || {
    fail "Unknown realm slug: $slug"
    return 1
  }

  check_operational || return 1

  case "$target" in
    worldserver)
      container="$(world_container "$slug")"
      ;;
    database)
      container="$(db_container "$slug")"
      ;;
    authserver)
      container="$VANILLA_AUTH"
      ;;
    *)
      fail "Unknown log target: $target"
      return 1
      ;;
  esac

  if ! container_exists "$container"; then
    printf '%s is stopped and has no current container object.\n' "$container"
    return 0
  fi

  "$DOCKER" logs --tail 120 "$container" 2>&1
}

select_realm() {
  local choice

  printf '  1) Vanilla WotLK (ID 1, port 8085)\n'
  printf '  2) Faction Free  (ID 2, port 8086)\n'
  printf '  3) Wargoblin     (ID 3, port 8087)\n'
  printf '  4) ARAC          (ID 4, port 8088)\n'
  printf '  5) Ultimate      (ID 5, port 8089)\n'
  printf 'Selection: '
  read -r choice || return 1

  case "$choice" in
    1) SELECTED_REALM="vanilla-wotlk" ;;
    2) SELECTED_REALM="faction-free" ;;
    3) SELECTED_REALM="wargoblin" ;;
    4) SELECTED_REALM="arac" ;;
    5) SELECTED_REALM="ultimate" ;;
    *)
      printf 'Invalid realm selection.\n'
      return 1
      ;;
  esac
}

interactive_logs() {
  local choice target

  select_realm || return 1

  printf '\n  1) Worldserver\n'
  printf '  2) Database\n'
  printf '  3) Shared authserver\n'
  printf 'Selection: '
  read -r choice || return 1

  case "$choice" in
    1) target="worldserver" ;;
    2) target="database" ;;
    3) target="authserver" ;;
    *)
      printf 'Invalid log target.\n'
      return 1
      ;;
  esac

  show_logs "$SELECTED_REALM" "$target"
}

header() {
  clear 2>/dev/null || true
  printf 'blAIne Realm Control\n'
  printf 'Five-realm AzerothCore manager — v%s\n' "$VERSION"
  printf 'Shared authentication: Vanilla WotLK only\n\n'
}

menu() {
  local action

  while true; do
    header
    show_status || true

    printf '\nActions\n'
    printf '  1) Start all five realms\n'
    printf '  2) Stop all five realms\n'
    printf '  3) Start one realm\n'
    printf '  4) Stop one realm\n'
    printf '  5) Restart one realm\n'
    printf '  6) View recent logs\n'
    printf '  7) Refresh status\n'
    printf '  0) Exit\n'
    printf '\nSelect: '

    read -r action || exit 0
    printf '\n'

    case "$action" in
      1) start_all; pause ;;
      2) stop_all; pause ;;
      3)
        select_realm &&
          start_realm "$SELECTED_REALM"
        pause
        ;;
      4)
        select_realm &&
          stop_realm "$SELECTED_REALM"
        pause
        ;;
      5)
        select_realm &&
          restart_realm "$SELECTED_REALM"
        pause
        ;;
      6)
        interactive_logs
        pause
        ;;
      7) ;;
      0) exit 0 ;;
      *)
        printf 'Invalid selection.\n'
        pause
        ;;
    esac
  done
}

usage() {
  cat <<'EOF'
Usage:
  blaine-realm-control
  blaine-realm-control --status
  blaine-realm-control --start-all
  blaine-realm-control --stop-all
  blaine-realm-control --start <realm-slug>
  blaine-realm-control --stop <realm-slug>
  blaine-realm-control --restart <realm-slug>
  blaine-realm-control --logs <realm-slug> [worldserver|database|authserver]
  blaine-realm-control --version

Realm slugs:
  vanilla-wotlk
  faction-free
  wargoblin
  arac
  ultimate
EOF
}

case "${1:-}" in
  "")
    menu
    ;;
  --status)
    show_status
    ;;
  --start-all)
    start_all
    ;;
  --stop-all)
    stop_all
    ;;
  --start)
    [[ $# -eq 2 ]] || { usage >&2; exit 2; }
    start_realm "$2"
    ;;
  --stop)
    [[ $# -eq 2 ]] || { usage >&2; exit 2; }
    stop_realm "$2"
    ;;
  --restart)
    [[ $# -eq 2 ]] || { usage >&2; exit 2; }
    restart_realm "$2"
    ;;
  --logs)
    [[ $# -ge 2 && $# -le 3 ]] || { usage >&2; exit 2; }
    show_logs "$2" "${3:-worldserver}"
    ;;
  --version)
    printf 'blAIne Realm Control %s\n' "$VERSION"
    ;;
  --help|-h)
    usage
    ;;
  *)
    usage >&2
    exit 2
    ;;
esac

```

### Historical creation or patch payload 6

Raw node `f433841f-511b-4df4-b82c-415dc3022c67`, 11588 characters before path sanitization. Original script literal. Not a runnable current release.

```bash
#!/usr/bin/env bash
set -uo pipefail

VERSION="3.0.0"
ROOT="${BLAINE_AZEROTHCORE_ROOT:-[local-project-path]"
DOCKER="${BLAINE_DOCKER_BIN:-[local-home-path]"
[[ -x "$DOCKER" ]] || DOCKER="docker"

REALMS=(vanilla-wotlk faction-free wargoblin arac ultimate)
declare -A NAMES=(
  [vanilla-wotlk]="Vanilla WotLK"
  [faction-free]="Faction Free"
  [wargoblin]="Wargoblin"
  [arac]="ARAC"
  [ultimate]="Ultimate"
)
declare -A IDS=(
  [vanilla-wotlk]=1
  [faction-free]=2
  [wargoblin]=3
  [arac]=4
  [ultimate]=5
)
declare -A PORTS=(
  [vanilla-wotlk]=8085
  [faction-free]=8086
  [wargoblin]=8087
  [arac]=8088
  [ultimate]=8089
)
declare -A ROLES=(
  [vanilla-wotlk]="canonical Vanilla parent"
  [faction-free]="Faction Free"
  [wargoblin]="Vanilla placeholder; Wargoblin mod pending"
  [arac]="Vanilla placeholder; ARAC mod pending"
  [ultimate]="Vanilla placeholder; combined integration pending"
)

VANILLA_DB="blaine-ac-vanilla-wotlk-database"
VANILLA_AUTH="blaine-ac-vanilla-wotlk-authserver"

pause() { printf '\nPress Enter to continue...'; read -r _ || true; }
fail() { printf 'ERROR: %s\n' "$*" >&2; return 1; }
realm_dir() { printf '%s/linux/containers/%s' "$ROOT" "$1"; }
db_container() { printf 'blaine-ac-%s-database' "$1"; }
world_container() { printf 'blaine-ac-%s-worldserver' "$1"; }

valid_slug() {
  local candidate="${1:-}" slug
  for slug in "${REALMS[@]}"; do
    [[ "$candidate" == "$slug" ]] && return 0
  done
  return 1
}

compose() {
  local slug="$1"; shift
  (cd "$(realm_dir "$slug")" && "$DOCKER" compose -f compose.yaml "$@")
}

container_exists() { "$DOCKER" inspect "$1" >/dev/null 2>&1; }
container_running() {
  [[ "$("$DOCKER" inspect -f '{{.State.Running}}' "$1" 2>/dev/null || true)" == "true" ]]
}
raw_state() { "$DOCKER" inspect -f '{{.State.Status}}' "$1" 2>/dev/null || true; }
raw_health() {
  "$DOCKER" inspect \
    -f '{{if .State.Health}}{{.State.Health.Status}}{{else}}none{{end}}' \
    "$1" 2>/dev/null || true
}

display_state() {
  local c="$1" s h
  if ! container_exists "$c"; then
    printf 'stopped'
    return
  fi
  s="$(raw_state "$c")"
  h="$(raw_health "$c")"
  case "$s" in
    running)
      case "$h" in
        healthy|none|"") printf 'running' ;;
        starting) printf 'starting' ;;
        unhealthy) printf 'unhealthy' ;;
        *) printf 'running/%s' "$h" ;;
      esac
      ;;
    restarting) printf 'restarting' ;;
    paused) printf 'paused' ;;
    *) printf 'stopped' ;;
  esac
}

check_static() {
  [[ -d "$ROOT" ]] || { fail "Project drive is not mounted at $ROOT"; return 1; }
  local slug
  for slug in "${REALMS[@]}"; do
    [[ -f "$(realm_dir "$slug")/compose.yaml" ]] || {
      fail "Missing Compose definition for ${NAMES[$slug]}."
      return 1
    }
  done
}

check_operational() {
  check_static || return 1
  command -v "$DOCKER" >/dev/null 2>&1 || {
    fail "Docker command is unavailable."
    return 1
  }
  "$DOCKER" info >/dev/null 2>&1 || {
    fail "Docker is not running or cannot be reached."
    return 1
  }
}

wait_running() {
  local c="$1" timeout="${2:-120}" i s
  for ((i=0; i<timeout; i++)); do
    container_running "$c" && return 0
    s="$(raw_state "$c")"
    [[ "$s" == "exited" || "$s" == "dead" ]] && return 1
    sleep 1
  done
  return 1
}

wait_healthy() {
  local c="$1" timeout="${2:-120}" i s h
  for ((i=0; i<timeout; i+=2)); do
    s="$(raw_state "$c")"
    h="$(raw_health "$c")"
    [[ "$s" == "running" && ( "$h" == "healthy" || "$h" == "none" || -z "$h" ) ]] &&
      return 0
    [[ "$s" == "exited" || "$s" == "dead" ]] && return 1
    sleep 2
  done
  return 1
}

failure_logs() {
  printf '\nRecent logs for %s:\n' "$1"
  "$DOCKER" logs --tail 80 "$1" 2>&1 || true
}

start_shared() {
  printf 'Starting shared Vanilla database and authentication services...\n'

  if container_exists "$VANILLA_DB"; then
    container_running "$VANILLA_DB" ||
      "$DOCKER" start "$VANILLA_DB" >/dev/null || return 1
  else
    compose vanilla-wotlk up -d --no-build database || return 1
  fi

  wait_healthy "$VANILLA_DB" || {
    failure_logs "$VANILLA_DB"
    fail "Shared Vanilla database did not become healthy."
    return 1
  }

  if container_exists "$VANILLA_AUTH"; then
    container_running "$VANILLA_AUTH" ||
      "$DOCKER" start "$VANILLA_AUTH" >/dev/null || return 1
  else
    compose vanilla-wotlk up -d --no-build authserver || return 1
  fi

  wait_running "$VANILLA_AUTH" 60 || {
    failure_logs "$VANILLA_AUTH"
    fail "Shared authserver did not remain running."
    return 1
  }
}

start_runtime() {
  local slug="$1" world
  world="$(world_container "$slug")"
  printf 'Starting %s...\n' "${NAMES[$slug]}"
  compose "$slug" up -d --no-build worldserver || return 1
  wait_running "$world" 120 || {
    failure_logs "$world"
    fail "${NAMES[$slug]} worldserver did not remain running."
    return 1
  }
}

start_realm() {
  local slug="$1"
  valid_slug "$slug" || { fail "Unknown realm slug: $slug"; return 1; }
  check_operational || return 1
  start_shared || return 1
  start_runtime "$slug" || return 1
  printf '%s is online on port %s.\n' "${NAMES[$slug]}" "${PORTS[$slug]}"
}

derived_running() {
  local slug
  for slug in faction-free wargoblin arac ultimate; do
    container_running "$(world_container "$slug")" && return 0
  done
  return 1
}

stop_service() {
  local slug="$1" service="$2" container="$3"
  if container_exists "$container"; then
    compose "$slug" stop "$service" >/dev/null 2>&1 ||
      "$DOCKER" stop "$container" >/dev/null 2>&1 || true
  fi
}

stop_realm() {
  local slug="$1"
  valid_slug "$slug" || { fail "Unknown realm slug: $slug"; return 1; }
  check_operational || return 1

  printf 'Stopping %s...\n' "${NAMES[$slug]}"
  stop_service "$slug" worldserver "$(world_container "$slug")"

  if [[ "$slug" == "vanilla-wotlk" ]]; then
    if derived_running; then
      printf 'Shared Vanilla services remain online because another realm is running.\n'
    else
      stop_service vanilla-wotlk authserver "$VANILLA_AUTH"
      stop_service vanilla-wotlk database "$VANILLA_DB"
    fi
  else
    stop_service "$slug" database "$(db_container "$slug")"
  fi

  printf '%s is stopped.\n' "${NAMES[$slug]}"
}

restart_realm() {
  stop_realm "$1" || return 1
  start_realm "$1"
}

start_all() {
  local slug
  check_operational || return 1
  start_shared || return 1
  for slug in "${REALMS[@]}"; do
    start_runtime "$slug" || return 1
  done
  printf 'All five realms are online.\n'
}

stop_all() {
  local slug
  check_operational || return 1
  printf 'Stopping all five realms...\n'

  for slug in ultimate arac wargoblin faction-free vanilla-wotlk; do
    stop_service "$slug" worldserver "$(world_container "$slug")"
  done
  for slug in ultimate arac wargoblin faction-free; do
    stop_service "$slug" database "$(db_container "$slug")"
  done
  stop_service vanilla-wotlk authserver "$VANILLA_AUTH"
  stop_service vanilla-wotlk database "$VANILLA_DB"

  printf 'All five realms and shared services are stopped.\n'
}

show_status() {
  local slug
  check_static || return 1

  printf 'blAIne Realm Control %s\n\n' "$VERSION"
  if ! command -v "$DOCKER" >/dev/null 2>&1 ||
     ! "$DOCKER" info >/dev/null 2>&1; then
    printf 'Docker: unavailable\n'
    return 1
  fi

  printf 'Shared infrastructure\n'
  printf '  %-28s %s\n' "Vanilla database" "$(display_state "$VANILLA_DB")"
  printf '  %-28s %s\n' "Authentication server" "$(display_state "$VANILLA_AUTH")"

  printf '\nRealms\n'
  printf '  %-16s %-4s %-6s %-12s %-12s %s\n' \
    "Realm" "ID" "Port" "Database" "Worldserver" "Role"

  for slug in "${REALMS[@]}"; do
    printf '  %-16s %-4s %-6s %-12s %-12s %s\n' \
      "${NAMES[$slug]}" "${IDS[$slug]}" "${PORTS[$slug]}" \
      "$(display_state "$(db_container "$slug")")" \
      "$(display_state "$(world_container "$slug")")" \
      "${ROLES[$slug]}"
  done
}

show_logs() {
  local slug="$1" target="${2:-worldserver}" container
  valid_slug "$slug" || { fail "Unknown realm slug: $slug"; return 1; }
  check_operational || return 1

  case "$target" in
    worldserver) container="$(world_container "$slug")" ;;
    database) container="$(db_container "$slug")" ;;
    authserver) container="$VANILLA_AUTH" ;;
    *) fail "Unknown log target: $target"; return 1 ;;
  esac

  if ! container_exists "$container"; then
    printf '%s is stopped and has no current container object.\n' "$container"
    return 0
  fi

  "$DOCKER" logs --tail 120 "$container" 2>&1
}

select_realm() {
  local choice
  printf '  1) Vanilla WotLK (ID 1, port 8085)\n'
  printf '  2) Faction Free  (ID 2, port 8086)\n'
  printf '  3) Wargoblin     (ID 3, port 8087)\n'
  printf '  4) ARAC          (ID 4, port 8088)\n'
  printf '  5) Ultimate      (ID 5, port 8089)\n'
  printf 'Selection: '
  read -r choice || return 1
  case "$choice" in
    1) SELECTED_REALM=vanilla-wotlk ;;
    2) SELECTED_REALM=faction-free ;;
    3) SELECTED_REALM=wargoblin ;;
    4) SELECTED_REALM=arac ;;
    5) SELECTED_REALM=ultimate ;;
    *) printf 'Invalid realm selection.\n'; return 1 ;;
  esac
}

interactive_logs() {
  local choice target
  select_realm || return 1
  printf '\n  1) Worldserver\n  2) Database\n  3) Shared authserver\nSelection: '
  read -r choice || return 1
  case "$choice" in
    1) target=worldserver ;;
    2) target=database ;;
    3) target=authserver ;;
    *) printf 'Invalid log target.\n'; return 1 ;;
  esac
  show_logs "$SELECTED_REALM" "$target"
}

menu() {
  local action
  while true; do
    clear 2>/dev/null || true
    printf 'blAIne Realm Control\nFive-realm AzerothCore manager — v%s\n' "$VERSION"
    printf 'Shared authentication: Vanilla WotLK only\n\n'
    show_status || true

    printf '\nActions\n'
    printf '  1) Start all five realms\n'
    printf '  2) Stop all five realms\n'
    printf '  3) Start one realm\n'
    printf '  4) Stop one realm\n'
    printf '  5) Restart one realm\n'
    printf '  6) View recent logs\n'
    printf '  7) Refresh status\n'
    printf '  0) Exit\n'
    printf '\nSelect: '
    read -r action || exit 0
    printf '\n'

    case "$action" in
      1) start_all; pause ;;
      2) stop_all; pause ;;
      3) select_realm && start_realm "$SELECTED_REALM"; pause ;;
      4) select_realm && stop_realm "$SELECTED_REALM"; pause ;;
      5) select_realm && restart_realm "$SELECTED_REALM"; pause ;;
      6) interactive_logs; pause ;;
      7) ;;
      0) exit 0 ;;
      *) printf 'Invalid selection.\n'; pause ;;
    esac
  done
}

usage() {
  cat <<'EOF'
Usage:
  blaine-realm-control
  blaine-realm-control --status
  blaine-realm-control --start-all
  blaine-realm-control --stop-all
  blaine-realm-control --start <realm-slug>
  blaine-realm-control --stop <realm-slug>
  blaine-realm-control --restart <realm-slug>
  blaine-realm-control --logs <realm-slug> [worldserver|database|authserver]
  blaine-realm-control --version

Realm slugs:
  vanilla-wotlk
  faction-free
  wargoblin
  arac
  ultimate
EOF
}

case "${1:-}" in
  "") menu ;;
  --status) show_status ;;
  --start-all) start_all ;;
  --stop-all) stop_all ;;
  --start)
    [[ $# -eq 2 ]] || { usage >&2; exit 2; }
    start_realm "$2"
    ;;
  --stop)
    [[ $# -eq 2 ]] || { usage >&2; exit 2; }
    stop_realm "$2"
    ;;
  --restart)
    [[ $# -eq 2 ]] || { usage >&2; exit 2; }
    restart_realm "$2"
    ;;
  --logs)
    [[ $# -ge 2 && $# -le 3 ]] || { usage >&2; exit 2; }
    show_logs "$2" "${3:-worldserver}"
    ;;
  --version) printf 'blAIne Realm Control %s\n' "$VERSION" ;;
  --help|-h) usage ;;
  *) usage >&2; exit 2 ;;
esac

```


## Recovered fenced artifacts, ordered

### new message 5, block 1

Raw node: `a64f35c4-24a3-41e1-8988-6f1c8a0786cd`. Local paths withheld where present.

```bash
set -euo pipefail

ROOT=[local-project-path]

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

### new message 7, block 1

Raw node: `b796556c-39b9-4f2b-ba9b-06063213f769`. Local paths withheld where present.

```text
[local-project-path]
```

### new message 12, block 1

Raw node: `5f97e379-2590-4cb8-873e-1ccfc65d3ea2`. Local paths withheld where present.

```bash
FF_CONTAINERS="$ROOT/linux/containers/faction-free"
```

### new message 12, block 2

Raw node: `5f97e379-2590-4cb8-873e-1ccfc65d3ea2`. Local paths withheld where present.

```bash
rsync -aH "$FF_CONTAINERS/" "$WG_CONTAINERS/"
```

### new message 16, block 1

Raw node: `d9c52e74-4756-4dbc-ac21-239ffc1339cf`. Local paths withheld where present.

```bash
set -euo pipefail

ROOT=[local-project-path]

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

if [[ -x [local-home-path] ]]; then
    DOCKER=[local-home-path]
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

### new message 18, block 1

Raw node: `2ab085a1-a5e7-428a-b78e-a01d9c42df71`. Local paths withheld where present.

```bash
set -u

ROOT=[local-project-path]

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

if [[ -x [local-home-path] ]]; then
  [local-home-path] ps -a \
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

### new message 20, block 1

Raw node: `00fc0986-3455-4e15-805c-660a5da89e8d`. Local paths withheld where present.

```bash
set -euo pipefail

ROOT=[local-project-path]

VAN_COMPOSE="$ROOT/linux/containers/vanilla-wotlk/compose.yaml"
WG_COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"

VAN_WORLD="$ROOT/linux/runtime/vanilla-wotlk/etc/worldserver.conf"
VAN_AUTH="$ROOT/linux/runtime/vanilla-wotlk/etc/authserver.conf"
WG_WORLD="$ROOT/linux/runtime/wargoblin/etc/worldserver.conf"
WG_AUTH="$ROOT/linux/runtime/wargoblin/etc/authserver.conf"

if [[ -x [local-home-path] ]]; then
    DOCKER=[local-home-path]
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

### new message 22, block 1

Raw node: `2b2f7f0a-3ca4-49de-84d0-b7c8c4087623`. Local paths withheld where present.

```bash
set -euo pipefail

ROOT=[local-project-path]

VAN_COMPOSE="$ROOT/linux/containers/vanilla-wotlk/compose.yaml"
WG_COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"

if [[ -x [local-home-path] ]]; then
    DOCKER=[local-home-path]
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

### new message 23, block 1

Raw node: `0e41a146-7094-4fe9-835e-e3a649cb3ae0`. Local paths withheld where present.

```bash
set -euo pipefail

ROOT=[local-project-path]
WG_COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
STAMP="$(date +%Y%m%d-%H%M%S)"
BACKUP="$WG_COMPOSE.before-shared-auth-$STAMP"

if [[ -x [local-home-path] ]]; then
    DOCKER=[local-home-path]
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

### new message 25, block 1

Raw node: `1b096f62-608b-4145-afd0-e8226a4cab78`. Local paths withheld where present.

```bash
ROOT=[local-project-path]
WG="$ROOT/linux/containers/wargoblin/compose.yaml"
DOCKER=[local-home-path]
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

### new message 27, block 1

Raw node: `1caedfef-424a-44fd-a928-70b4ab392b42`. Local paths withheld where present.

```bash
set -euo pipefail

WG=[local-project-path]
DOCKER=[local-home-path]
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

### new message 27, block 2

Raw node: `1caedfef-424a-44fd-a928-70b4ab392b42`. Local paths withheld where present.

```text
database
db-import
client-data-init
worldserver
```

### new message 29, block 1

Raw node: `6860a0b3-ac93-47e2-b93d-3837928352d9`. Local paths withheld where present.

```bash
WG=[local-project-path]

echo "== db-import block =="
sed -n '/^  db-import:/,/^  [A-Za-z0-9_-]\+:/p' "$WG"

echo
echo "== worldserver block =="
sed -n '/^  worldserver:/,/^networks:/p' "$WG"

echo
echo "== top-level networks =="
sed -n '/^networks:/,$p' "$WG"
```

### new message 31, block 1

Raw node: `b4324d43-dc76-4314-a4cd-ed8618421fb1`. Local paths withheld where present.

```bash
set -euo pipefail

WG=[local-project-path]
DOCKER=[local-home-path]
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

### new message 31, block 2

Raw node: `b4324d43-dc76-4314-a4cd-ed8618421fb1`. Local paths withheld where present.

```text
database: baseline
db-import: baseline, shared-auth
worldserver: baseline, host-access, shared-auth
PASS: shared network assignments are correct.
```

### new message 33, block 1

Raw node: `bcdda253-ef57-423c-b848-c97146f59d8f`. Local paths withheld where present.

```bash
WG=[local-project-path]

grep -nE 'networks: \[|shared-auth|blaine-ac-vanilla-wotlk-network' "$WG"
```

### new message 33, block 2

Raw node: `bcdda253-ef57-423c-b848-c97146f59d8f`. Local paths withheld where present.

```bash
[local-home-path] compose -f "$WG" config --quiet && echo PASS
```

### new message 35, block 1

Raw node: `8d6df3ff-cfc2-4c6b-9b01-e347f716d670`. Local paths withheld where present.

```bash
[local-home-path] compose \
  -f [local-project-path] \
  config --quiet && echo PASS
```

### new message 37, block 1

Raw node: `0b84e5b7-3be2-4abd-82a2-25825f5ccf01`. Local paths withheld where present.

```bash
WG=[local-project-path]

cp -a "$WG" "$WG.before-login-host-$(date +%Y%m%d-%H%M%S)"

sed -i \
  's#AC_LOGIN_DATABASE_INFO: "database;#AC_LOGIN_DATABASE_INFO: "blaine-ac-vanilla-wotlk-database;#' \
  "$WG"

grep -nE 'AC_(LOGIN|WORLD|CHARACTER)_DATABASE_INFO' "$WG"

[local-home-path] compose -f "$WG" config --quiet && echo PASS
```

### new message 37, block 2

Raw node: `0b84e5b7-3be2-4abd-82a2-25825f5ccf01`. Local paths withheld where present.

```text
AC_LOGIN_DATABASE_INFO: "blaine-ac-vanilla-wotlk-database;..."
AC_WORLD_DATABASE_INFO: "database;..."
AC_CHARACTER_DATABASE_INFO: "database;..."
PASS
```

### new message 39, block 1

Raw node: `36873a90-951c-4259-8c79-0e8b0aedba6a`. Local paths withheld where present.

```bash
WG=[local-project-path]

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

[local-home-path] compose \
  -f "$WG" \
  config --quiet && echo PASS
```

### new message 39, block 2

Raw node: `36873a90-951c-4259-8c79-0e8b0aedba6a`. Local paths withheld where present.

```text
db-import:
AC_UPDATES_ENABLE_DATABASES: "6"

worldserver:
AC_UPDATES_ENABLE_DATABASES: "0"

PASS
```

### new message 41, block 1

Raw node: `836980f2-455d-4263-846e-b89a12380442`. Local paths withheld where present.

```bash
set -euo pipefail

ROOT=[local-project-path]
WG="$ROOT/linux/containers/wargoblin"
LOG="$ROOT/linux/builds/wargoblin/wargoblin-build.log"

cd "$WG"

echo "Building Wargoblin from the Vanilla-derived source..."

if [local-home-path] compose build \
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

### new message 43, block 1

Raw node: `7a5e2158-eafe-4f07-b7e4-47e01b5c6c5b`. Local paths withheld where present.

```bash
WG=[local-project-path]

cp -a "$WG" "$WG.before-remove-cache-export-$(date +%Y%m%d-%H%M%S)"

sed -i \
  '/^[[:space:]]*cache_to:[[:space:]]*$/,+1d' \
  "$WG"

echo "== Remaining cache directives =="
grep -nE 'cache_from:|cache_to:|type=local' "$WG" || true

[local-home-path] compose -f "$WG" config --quiet && echo PASS
```

### new message 45, block 1

Raw node: `774eb80e-0891-408a-bc5a-9d6c9b5d88ab`. Local paths withheld where present.

```bash
ROOT=[local-project-path]
WG="$ROOT/linux/containers/wargoblin"
LOG="$ROOT/linux/builds/wargoblin/wargoblin-build.log"

cd "$WG"

[local-home-path] compose build \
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

### new message 49, block 1

Raw node: `46d131a4-117e-40f0-be1b-9c6167b09f0d`. Local paths withheld where present.

```bash
WG=[local-project-path]

[local-home-path] compose -f "$WG" up -d database

[local-home-path] compose -f "$WG" ps
```

### new message 51, block 1

Raw node: `2a4d924e-1953-48b0-ad6a-9336dd42f30d`. Local paths withheld where present.

```bash
[local-home-path] inspect \
  --format '{{.State.Health.Status}}' \
  blaine-ac-wargoblin-database
```

### new message 51, block 2

Raw node: `2a4d924e-1953-48b0-ad6a-9336dd42f30d`. Local paths withheld where present.

```text
healthy
```

### new message 51, block 3

Raw node: `2a4d924e-1953-48b0-ad6a-9336dd42f30d`. Local paths withheld where present.

```bash
ROOT=[local-project-path]
WG="$ROOT/linux/containers/wargoblin/compose.yaml"
LOG="$ROOT/linux/builds/wargoblin/wargoblin-db-import.log"

[local-home-path] compose -f "$WG" up \
  --no-build \
  --abort-on-container-exit \
  --exit-code-from db-import \
  db-import >"$LOG" 2>&1

STATUS=$?

echo "DB IMPORT EXIT: $STATUS"
tail -n 40 "$LOG"
```

### new message 53, block 1

Raw node: `d5e84e61-a857-4334-87d0-bf7fff67021e`. Local paths withheld where present.

```bash
echo "== Wargoblin database state =="

[local-home-path] exec \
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

[local-home-path] exec \
  blaine-ac-vanilla-wotlk-database \
  sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
    SELECT id, name, address, port, gamebuild
    FROM acore_auth.realmlist
    ORDER BY id;
  "'
```

### new message 55, block 1

Raw node: `2718f5d2-c644-4dd8-86fa-5a38a4ab8ab4`. Local paths withheld where present.

```bash
[local-home-path] exec blaine-ac-wargoblin-database \
sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
SELECT COUNT(*) FROM acore_characters.characters;
"'
```

### new message 55, block 2

Raw node: `2718f5d2-c644-4dd8-86fa-5a38a4ab8ab4`. Local paths withheld where present.

```text
0
```

### new message 57, block 1

Raw node: `3becfbdc-d36b-47c2-87ea-16e7f7f0d701`. Local paths withheld where present.

```bash
[local-home-path] exec \
  blaine-ac-wargoblin-database \
  sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "SHOW DATABASES;"'
```

### new message 57, block 2

Raw node: `3becfbdc-d36b-47c2-87ea-16e7f7f0d701`. Local paths withheld where present.

```text
information_schema
mysql
performance_schema
sys
```

### new message 59, block 1

Raw node: `84b46ea4-9680-42ab-af12-917a37ae3b22`. Local paths withheld where present.

```bash
WG=[local-project-path]

cp -a "$WG" "$WG.before-explicit-db-hosts-$(date +%Y%m%d-%H%M%S)"

sed -i \
  -e 's#AC_WORLD_DATABASE_INFO: "database;#AC_WORLD_DATABASE_INFO: "blaine-ac-wargoblin-database;#' \
  -e 's#AC_CHARACTER_DATABASE_INFO: "database;#AC_CHARACTER_DATABASE_INFO: "blaine-ac-wargoblin-database;#' \
  "$WG"

grep -nE 'AC_(LOGIN|WORLD|CHARACTER)_DATABASE_INFO' "$WG"

[local-home-path] compose -f "$WG" config --quiet && echo PASS
```

### new message 59, block 2

Raw node: `84b46ea4-9680-42ab-af12-917a37ae3b22`. Local paths withheld where present.

```text
LOGIN     → blaine-ac-vanilla-wotlk-database
WORLD     → blaine-ac-wargoblin-database
CHARACTER → blaine-ac-wargoblin-database
PASS
```

### new message 61, block 1

Raw node: `46aee43d-36a9-4d21-a352-17e2fcc4d5bf`. Local paths withheld where present.

```bash
ROOT=[local-project-path]
WG="$ROOT/linux/containers/wargoblin/compose.yaml"
LOG="$ROOT/linux/builds/wargoblin/wargoblin-db-import-2.log"

[local-home-path] compose -f "$WG" up \
  --no-build \
  --abort-on-container-exit \
  --exit-code-from db-import \
  db-import >"$LOG" 2>&1

echo "DB IMPORT EXIT: $?"
tail -n 30 "$LOG"
```

### new message 61, block 2

Raw node: `46aee43d-36a9-4d21-a352-17e2fcc4d5bf`. Local paths withheld where present.

```text
acore_auth       → blaine-ac-vanilla-wotlk-database
acore_world      → blaine-ac-wargoblin-database
acore_characters → blaine-ac-wargoblin-database
```

### new message 67, block 1

Raw node: `3f9b4f3e-4221-44bb-b0ae-b19cb7db843c`. Local paths withheld where present.

```bash
[local-home-path] exec blaine-ac-wargoblin-database \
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

### new message 67, block 2

Raw node: `3f9b4f3e-4221-44bb-b0ae-b19cb7db843c`. Local paths withheld where present.

```text
world tables       [large number]
character tables   [large number]
characters         0
```

### new message 69, block 1

Raw node: `8f30a4a9-e42a-432f-bdd4-b28702bddc03`. Local paths withheld where present.

```bash
[local-home-path] exec blaine-ac-vanilla-wotlk-database \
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

### new message 69, block 2

Raw node: `8f30a4a9-e42a-432f-bdd4-b28702bddc03`. Local paths withheld where present.

```bash
[local-home-path] exec blaine-ac-vanilla-wotlk-database \
sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
SELECT id, name, address, port, gamebuild
FROM acore_auth.realmlist
ORDER BY id;
"'
```

### new message 69, block 3

Raw node: `8f30a4a9-e42a-432f-bdd4-b28702bddc03`. Local paths withheld where present.

```text
1  Vanilla WotLK  127.0.0.1  8085  12340
2  Faction Free   127.0.0.1  8086  12340
3  Wargoblin      127.0.0.1  8087  12340
```

### new message 71, block 1

Raw node: `b5c463f5-c2ca-4870-97f3-a4a1a781a9bb`. Local paths withheld where present.

```bash
WG=[local-project-path]

[local-home-path] compose -f "$WG" up -d --no-build worldserver

[local-home-path] compose -f "$WG" ps
```

### new message 74, block 1

Raw node: `a7a127f9-f707-4a84-bf20-f3aa4ddb534d`. Local paths withheld where present.

```bash
[local-home-path] logs --tail 60 blaine-ac-wargoblin-worldserver 2>&1
```

### new message 80, block 1

Raw node: `e0c3d813-5ccc-4661-b87c-47935f72a82b`. Local paths withheld where present.

```text
30d68befdb0d3fdfd4da33f106546adc9d509f6d91945080ba3b0002ce13722d
```

### new message 82, block 1

Raw node: `bfc1f9cd-0b37-4f8b-b05a-51f0c3fa9dc2`. Local paths withheld where present.

```bash
set -euo pipefail

ROOT=[local-project-path]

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

### new message 82, block 2

Raw node: `bfc1f9cd-0b37-4f8b-b05a-51f0c3fa9dc2`. Local paths withheld where present.

```bash
[local-project-path] \
  "ARAC" \
  arac \
  4 \
  8088
```

### new message 82, block 3

Raw node: `bfc1f9cd-0b37-4f8b-b05a-51f0c3fa9dc2`. Local paths withheld where present.

```bash
[local-project-path] \
  "Ultimate" \
  ultimate \
  5 \
  8089
```

### new message 84, block 1

Raw node: `f0f3c724-f1c6-4bcb-8eaa-e1d0f9c07ced`. Local paths withheld where present.

```bash
[local-project-path] \
  "ARAC" \
  arac \
  4 \
  8088
```

### new message 84, block 2

Raw node: `f0f3c724-f1c6-4bcb-8eaa-e1d0f9c07ced`. Local paths withheld where present.

```text
[local-project-path]
```

### new message 86, block 1

Raw node: `8b19d136-7e3d-4fba-9116-213b5a982077`. Local paths withheld where present.

```bash
pgrep -af 'clone-vanilla-realm.sh.*ARAC|docker compose.*arac' \
  || echo "No ARAC clone process is running."
```

### new message 88, block 1

Raw node: `76457567-e754-4ea8-8cb1-30fb990c4705`. Local paths withheld where present.

```bash
ROOT=[local-project-path]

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
[local-home-path] ps -a \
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
[local-home-path] exec blaine-ac-vanilla-wotlk-database \
  sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
    SELECT id,name,port
    FROM acore_auth.realmlist
    WHERE id=4 OR name='\''ARAC'\'' OR port=8088;
  "' 2>/dev/null
```

### new message 90, block 1

Raw node: `f7e4c053-0ead-4dbf-858d-1ef8eeb612f2`. Local paths withheld where present.

```bash
LOG=/tmp/arac-clone.log

nohup [local-project-path] \
  "ARAC" arac 4 8088 \
  >"$LOG" 2>&1 &

echo "PID: $!"
echo "LOG: $LOG"
```

### new message 90, block 2

Raw node: `f7e4c053-0ead-4dbf-858d-1ef8eeb612f2`. Local paths withheld where present.

```bash
tail -n 30 /tmp/arac-clone.log
```

### new message 92, block 1

Raw node: `ed6aae77-73d1-4899-9efb-b0f93fec929b`. Local paths withheld where present.

```bash
tail -n 30 /tmp/arac-clone.log
```

### new message 94, block 1

Raw node: `b2a83689-6b03-4856-9204-f8338b24c722`. Local paths withheld where present.

```bash
set -euo pipefail

SCRIPT=[local-project-path]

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

### new message 94, block 2

Raw node: `b2a83689-6b03-4856-9204-f8338b24c722`. Local paths withheld where present.

```bash
LOG=/tmp/arac-clone.log
: > "$LOG"

nohup [local-project-path] \
  "ARAC" arac 4 8088 \
  >"$LOG" 2>&1 &

echo "PID: $!"
sleep 2
tail -n 20 "$LOG"
```

### new message 94, block 3

Raw node: `b2a83689-6b03-4856-9204-f8338b24c722`. Local paths withheld where present.

```text
PASS: target identity and port are available.
== Clone only Vanilla ==
```

### new message 96, block 1

Raw node: `e1a5e9de-dd4f-4809-b65d-c25ef91a6927`. Local paths withheld where present.

```bash
tail -n 30 /tmp/arac-clone.log
```

### new message 98, block 1

Raw node: `13b42d0c-34bd-4b6a-b3bd-d7cca751acf2`. Local paths withheld where present.

```bash
ps -p 189761 -o pid,etime,stat,cmd
```

### new message 98, block 2

Raw node: `13b42d0c-34bd-4b6a-b3bd-d7cca751acf2`. Local paths withheld where present.

```bash
du -sh [local-project-path] 2>/dev/null
```

### new message 98, block 3

Raw node: `13b42d0c-34bd-4b6a-b3bd-d7cca751acf2`. Local paths withheld where present.

```text
PASS: Vanilla source, containers, and runtime copied.
== Convert clone to an isolated shared-auth realm ==
```

### new message 100, block 1

Raw node: `8b3ca2a7-484c-4a55-96eb-ce9d80a93264`. Local paths withheld where present.

```bash
tail -n 40 /tmp/arac-clone.log
```

### new message 100, block 2

Raw node: `8b3ca2a7-484c-4a55-96eb-ce9d80a93264`. Local paths withheld where present.

```text
PASS: Vanilla source, containers, and runtime copied.

== Convert clone to an isolated shared-auth realm ==
```

### new message 102, block 1

Raw node: `784f8053-1bc9-491d-a56e-068752614f6c`. Local paths withheld where present.

```bash
ps -p 189761 -o pid,etime,stat,cmd
tail -n 30 /tmp/arac-clone.log
```

### new message 104, block 1

Raw node: `c47baed7-2482-4df3-a4b4-91e54f0921bf`. Local paths withheld where present.

```bash
ROOT=[local-project-path]

echo "== Child process =="
ps --ppid 189761 -o pid,etime,stat,cmd

echo
echo "== ARAC containers =="
[local-home-path] ps -a \
  --filter 'name=blaine-ac-arac' \
  --format 'table {{.Names}}\t{{.Status}}\t{{.Image}}'

echo
echo "== Import log =="
tail -n 30 "$ROOT/linux/builds/arac/logs/db-import.log" 2>/dev/null \
  || echo "Import log not created yet."
```

### new message 106, block 1

Raw node: `29891296-1977-41e0-a615-c21a74107812`. Local paths withheld where present.

```bash
tail -n 40 /tmp/arac-clone.log

[local-home-path] exec blaine-ac-vanilla-wotlk-database \
  sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
    SELECT id,name,port
    FROM acore_auth.realmlist
    WHERE id=4;
  "'
```

### new message 106, block 2

Raw node: `29891296-1977-41e0-a615-c21a74107812`. Local paths withheld where present.

```text
4    ARAC    8088
```

### new message 106, block 3

Raw node: `29891296-1977-41e0-a615-c21a74107812`. Local paths withheld where present.

```text
== Completed ==
Realm:       ARAC
Realm ID:    4
World port:  8088
```

### new message 108, block 1

Raw node: `207065cc-f5df-4e6a-bf69-ce1153a1b4d1`. Local paths withheld where present.

```bash
LOG=/tmp/ultimate-clone.log
: > "$LOG"

nohup [local-project-path] \
  "Ultimate" ultimate 5 8089 \
  >"$LOG" 2>&1 &

echo "PID: $!"
echo "LOG: $LOG"
```

### new message 108, block 2

Raw node: `207065cc-f5df-4e6a-bf69-ce1153a1b4d1`. Local paths withheld where present.

```bash
tail -n 40 /tmp/ultimate-clone.log
```

### new message 108, block 3

Raw node: `207065cc-f5df-4e6a-bf69-ce1153a1b4d1`. Local paths withheld where present.

```text
== Completed ==
Realm:       Ultimate
Slug:        ultimate
Realm ID:    5
World port:  8089
```

### new message 110, block 1

Raw node: `a5784c19-35c8-4538-b703-79c36307b182`. Local paths withheld where present.

```bash
tail -n 40 /tmp/ultimate-clone.log
```

### new message 110, block 2

Raw node: `a5784c19-35c8-4538-b703-79c36307b182`. Local paths withheld where present.

```bash
ps -p 206095 -o pid,etime,stat,cmd
```

### new message 110, block 3

Raw node: `a5784c19-35c8-4538-b703-79c36307b182`. Local paths withheld where present.

```text
== Completed ==
Realm:       Ultimate
Slug:        ultimate
Realm ID:    5
World port:  8089
```

### new message 112, block 1

Raw node: `03bead94-6b97-4ba4-8ae2-97dda4510616`. Local paths withheld where present.

```bash
echo "== Shared realm list =="

[local-home-path] exec blaine-ac-vanilla-wotlk-database \
  sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
    SELECT id,name,port
    FROM acore_auth.realmlist
    ORDER BY id;
  "'

echo
echo "== Realm worldservers =="

[local-home-path] ps \
  --filter 'name=worldserver' \
  --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
```

### new message 118, block 1

Raw node: `03b579ec-3fcc-4d22-b8d9-46038f4b77e7`. Local paths withheld where present.

```bash
set -euo pipefail

ROOT=[local-project-path]
DOCKER=[local-home-path]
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

### new message 120, block 1

Raw node: `7c8eeff7-dfbe-4d83-9773-238d68b7d58d`. Local paths withheld where present.

```bash
set -euo pipefail

ROOT=[local-project-path]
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

### new message 120, block 2

Raw node: `7c8eeff7-dfbe-4d83-9773-238d68b7d58d`. Local paths withheld where present.

```bash
[local-home-path] --status
```

### new message 122, block 1

Raw node: `1f2d570d-2586-4fd0-a36b-72a288cdd4d2`. Local paths withheld where present.

```bash
[local-home-path] --status
```

### new message 122, block 2

Raw node: `1f2d570d-2586-4fd0-a36b-72a288cdd4d2`. Local paths withheld where present.

```text
blAIne Realm Control
```

### new message 124, block 1

Raw node: `782dd2bd-61f3-4279-b394-39b06e9bca44`. Local paths withheld where present.

```bash
[local-home-path] ps -a \
  --format '{{.Names}} | {{.Status}}' \
  | grep -E 'blaine-ac-(wargoblin|arac|ultimate)' \
  || echo "NO NEW-REALM CONTAINERS PRESENT"
```

### new message 126, block 1

Raw node: `941d91c4-4380-4f7d-9e6e-501965857c93`. Local paths withheld where present.

```bash
set -euo pipefail

CONTROL=[local-project-path]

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

### new message 126, block 2

Raw node: `941d91c4-4380-4f7d-9e6e-501965857c93`. Local paths withheld where present.

```bash
[local-home-path] --status
```

### new message 126, block 3

Raw node: `941d91c4-4380-4f7d-9e6e-501965857c93`. Local paths withheld where present.

```text
Vanilla WotLK    stopped
Faction Free     stopped
Wargoblin        stopped
ARAC             stopped
Ultimate         stopped
```

### new message 128, block 1

Raw node: `05b0cdc3-a07c-4bd1-a74e-2ee21733ef90`. Local paths withheld where present.

```bash
CONTROL=[local-project-path]
bash -n "$CONTROL"
echo "EXIT: $?"
```

### new message 128, block 2

Raw node: `05b0cdc3-a07c-4bd1-a74e-2ee21733ef90`. Local paths withheld where present.

```bash
grep -n -A35 '^status_detail()' "$CONTROL"
```

### new message 133, block 1

Raw node: `86c4e059-0300-447a-aff9-2812f0b26835`. Local paths withheld where present.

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

### new message 133, block 2

Raw node: `86c4e059-0300-447a-aff9-2812f0b26835`. Local paths withheld where present.

```text
Vanilla WotLK    stopped
Faction Free     stopped
Wargoblin        stopped
ARAC             stopped
Ultimate         stopped
```

### new message 136, block 1

Raw node: `d3bc237e-7865-4ea8-b8ad-c03de9c731b3`. Local paths withheld where present.

```bash
[local-home-path]
```

### new message 144, block 1

Raw node: `a7398021-6b0d-456a-9ce8-a4dbf24d6ac5`. Local paths withheld where present.

```text
One shared AddOns directory
        ↓
Client A/Interface/AddOns -> shared directory
Client B/Interface/AddOns -> shared directory
Client C/Interface/AddOns -> shared directory
```

### new message 144, block 2

Raw node: `a7398021-6b0d-456a-9ce8-a4dbf24d6ac5`. Local paths withheld where present.

```bash
ROOT=[local-project-path]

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

### new message 146, block 1

Raw node: `67f069bc-780f-4582-81d4-c8195fb7683a`. Local paths withheld where present.

```text
<folder containing Wow.exe>/Interface/AddOns/
```

### new message 146, block 2

Raw node: `67f069bc-780f-4582-81d4-c8195fb7683a`. Local paths withheld where present.

```bash
ROOT=[local-project-path]

echo "== CLIENTS =="
find "$ROOT/client" -type f -iname 'Wow.exe' -printf '%h\n'

echo
echo "== ADDON BUNDLE =="
find "$ROOT/addons" -maxdepth 3 -type f -iname '*.toc' -printf '%h\n' |
sort -u |
head -100
```

### new message 148, block 1

Raw node: `a59ac1aa-900d-4aa4-bbc5-9bba8091b3f5`. Local paths withheld where present.

```text
.../private/intake/20260716/
├── addons
└── client
```

### new message 148, block 2

Raw node: `a59ac1aa-900d-4aa4-bbc5-9bba8091b3f5`. Local paths withheld where present.

```text
client/.../Interface/AddOns
```

### new message 148, block 3

Raw node: `a59ac1aa-900d-4aa4-bbc5-9bba8091b3f5`. Local paths withheld where present.

```bash
set -euo pipefail

BASE=[local-project-path]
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

### new message 150, block 1

Raw node: `39f9d0e0-ca44-446c-8653-aa928aaed82f`. Local paths withheld where present.

```text
.../addons/raw/
```

### new message 150, block 2

Raw node: `39f9d0e0-ca44-446c-8653-aa928aaed82f`. Local paths withheld where present.

```bash
set -euo pipefail

BASE=[local-project-path]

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

### new message 152, block 1

Raw node: `1415346f-3108-4a88-8750-63110ea6a93f`. Local paths withheld where present.

```bash
TARGET="[local-project-path]"

ls -ld "$TARGET" 2>&1
readlink "$TARGET" 2>&1
```

### new message 152, block 2

Raw node: `1415346f-3108-4a88-8750-63110ea6a93f`. Local paths withheld where present.

```text
[local-project-path]
```

### new message 154, block 1

Raw node: `35d21caf-24a4-405c-92c7-0cfc62094145`. Local paths withheld where present.

```text
Interface/AddOns
    -> [local-project-path]
```

### new message 156, block 1

Raw node: `3f24cdf5-e78c-4e8d-a1a8-7a196f335fe0`. Local paths withheld where present.

```text
AZEROTHCORE HANDOFF — JULY 19, 2026

Project root:
`[local-project-path]`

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
`[local-home-path]`

Read-only status:
`[local-home-path] --status`

REALM LOCATIONS

Vanilla:
Source:
`[local-project-path]`
Compose:
`[local-project-path]`

Faction Free:
Source:
`[local-project-path]`
Compose:
`[local-project-path]`

Wargoblin:
Source:
`[local-project-path]`
Compose:
`[local-project-path]`
Runtime:
`[local-project-path]`
Database:
`[local-project-path]`
Build:
`[local-project-path]`

ARAC:
Source:
`[local-project-path]`
Compose:
`[local-project-path]`
Runtime:
`[local-project-path]`
Database:
`[local-project-path]`
Build:
`[local-project-path]`

Ultimate:
Source:
`[local-project-path]`
Compose:
`[local-project-path]`
Runtime:
`[local-project-path]`
Database:
`[local-project-path]`
Build:
`[local-project-path]`

SHARED ADDONS

The addons are now working for all realms through one symbolic link:

Client AddOns path:
`[local-project-path]`

Points to:
`[local-project-path]`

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

