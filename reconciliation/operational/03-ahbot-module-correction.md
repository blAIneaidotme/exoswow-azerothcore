# AHBot Module Correction — historical reconciliation

- New Markdown `extracted_chats/Azerothcore/AHBot Module Correction_6a5ab32a-0730-83e8-9988-f74067eec891.md` blob `c5cc77d7dc4e348d294a2bf791a336b84a20d957`; raw `ce8ecb2660ec00294a236a5109991e97ff3dbf66`.
- Original Markdown `exported_chats/AHBot Module Correction_6a5ab32a-0730-83e8-9988-f74067eec891.md` blob `c295f410d8b6ac69fa8301cb1caec51d079998a5`; raw `5b502713966af40eab89a838bcc3fcaff559d85f`.
- 127/127 new and 171/171 old Markdown messages mapped to raw nodes. 398 active nodes in each, 401 new total, 400 old total; 400 shared IDs. No private reasoning or unrelated tool calls republished.
- 105 new and 107 old fenced occurrences; 97 and 98 distinct exact trimmed blocks. 1 unique older content: ALE configuration (`ALE.Enabled = true`, script path, auto reload false), repeated in old export, absent from new fenced inventory.
- 5 blocks withheld conservatively for possible credentials/private network or encoded payload; public derivatives omit local paths; exact source remains available in original archives.
- Two standalone file recoveries (local paths removed; not runnable as delivered): [Faction_Free_Handoff_2026-07-17.md](ahbot-artifacts/Faction_Free_Handoff_2026-07-17.md) — 11293 characters in historical creation payload, raw node `2ec764e0-7ca3-43a3-88c9-ddc88dbadfa3`; [faction_free_compatibility_audit.sh.txt](ahbot-artifacts/faction_free_compatibility_audit.sh.txt) — 8119 characters in historical creation payload, raw node `822635e7-c61c-4d1f-81a3-a2bac0966ca7`.

## Findings

1. Correct AHBot Plus pin historically recorded as 1822d96072a5168a775551fa5017ec947c9fbf7b; module rebuilt, all three GUIDs configured. User confirmed logged in and saw auction listings (message 29), historical verification of visibility, not continuous sales behavior. User chose name Vanilla WotLK for known-good reference including AHBot. Stock clean baseline remains separate.
2. User wanted reusable immutable skeleton plus modular realm derivation, preserved parent, pinned child versions, separate source/Compose/runtime/db/builds. Faction Free child integrates AHBot Plus, ALE and Faction Free custom Lua/SQL on pinned core. Key pins preserved in recovered handoff.
3. Separate-auth proposal rejected: user wants one login and both realms listed. Shared auth while independent world and character data agrees with original ADR-0002. Child images built, DB-import and health verified by pasted outputs (message 102), but realm registration and worldserver launch remained unperformed.
4. Faction Free upstream entry checker failed on obsolete id1 column (message 106); port SQL created and successful world installation reported (message 123). Repeated attempts, existing destinations and incomplete shell heredocs caused confusion. Do not rerun historical destructive or non-idempotent blocks.
5. Final exact current checkpoint per historical file: Faction Free world database healthy and custom SQL installed; shared realm registration pending, child worldserver not started, user asked for handoff. Subsequent chat must reconcile results, not assume startup.
6. The audit and handoff were historical downloadable artifacts with exact creation content recovered from raw tool requests, not reconstructed from narrative. Encoded audit representation not republished; decoded original script text is recoverable from raw creation payload. Sanitized derivatives are not exact byte copies and do not establish current operational state.

## Original repository comparison

Original ADR-0002 and multi-realm architecture describe shared login, separated world/character data, distinct realm IDs and module/source manifests, matching the intended topology. ADR-0016 documents only clean image build; this conversation provides later user execution output for module-specific derived images and SQL. No dedicated Faction Free handoff or compatibility audit filename exists in inventoried original four repositories. Preserve source pins and outputs rather than promoting unvalidated module sources into the unified project. Upstream addon and client assets are not redistributed here.

## Ordered fenced-artifact recovery

### new message 2, block 1

Raw node: `907e7601-4460-4b83-bfeb-aaa785de4668`. Local paths withheld where present.

```ini
AuctionHouseBot.GUIDs = 2,3,4
AuctionHouseBot.EnableSeller = true
```

### new message 2, block 2

Raw node: `907e7601-4460-4b83-bfeb-aaa785de4668`. Local paths withheld where present.

```ini
AuctionHouseBot.GUIDs = 2,3,4
AuctionHouseBot.EnableSeller = true
```

### new message 3, block 1

Raw node: `3b14a2df-7fcb-4ebf-af3b-1e37a5122ddb`. Local paths withheld where present.

```bash
set -euo pipefail

BASE=[local-project-path]
COMPOSE=[local-project-path]

printf '\n== Wrong module currently installed ==\n'
if [[ -d "$BASE/modules/mod-ah-bot/.git" ]]; then
    git -C "$BASE/modules/mod-ah-bot" remote -v
    printf 'Commit: '
    git -C "$BASE/modules/mod-ah-bot" rev-parse HEAD
else
    echo 'modules/mod-ah-bot is absent'
fi

printf '\n== Correct module present? ==\n'
if [[ -d "$BASE/modules/mod-ah-bot-plus/.git" ]]; then
    git -C "$BASE/modules/mod-ah-bot-plus" remote -v
    printf 'Commit: '
    git -C "$BASE/modules/mod-ah-bot-plus" rev-parse HEAD
else
    echo 'modules/mod-ah-bot-plus is absent'
fi

printf '\n== AHBot template containers ==\n'
[local-home-path] compose \
    -p blaine-ac-ahbot-template \
    -f "$COMPOSE" \
    ps
```

### new message 5, block 1

Raw node: `ac38d0f6-7557-46b1-ba0e-87c8534eac76`. Local paths withheld where present.

```bash
set -euo pipefail

BASE=[local-project-path]
COMPOSE=[local-project-path]
WRONG="$BASE/modules/mod-ah-bot"
REPLACED="$BASE/replaced-modules"

printf '\n== Verify wrong module ==\n'

[[ -d "$WRONG/.git" ]] || {
    echo "ERROR: Wrong module checkout is missing: $WRONG" >&2
    exit 1
}

REMOTE="$(git -C "$WRONG" remote get-url origin)"
COMMIT="$(git -C "$WRONG" rev-parse HEAD)"

printf 'Remote: %s\n' "$REMOTE"
printf 'Commit: %s\n' "$COMMIT"

case "$REMOTE" in
    https://github.com/azerothcore/mod-ah-bot.git|\
    https://github.com/azerothcore/mod-ah-bot|\
    git@github.com:azerothcore/mod-ah-bot.git)
        ;;
    *)
        echo "ERROR: Refusing to move unexpected repository: $REMOTE" >&2
        exit 1
        ;;
esac

[[ "$COMMIT" == "a680cc1c98290713e9b3d3289544af78e5186dc1" ]] || {
    echo "ERROR: Refusing to move unexpected commit: $COMMIT" >&2
    exit 1
}

[[ ! -e "$BASE/modules/mod-ah-bot-plus" ]] || {
    echo "ERROR: modules/mod-ah-bot-plus already exists." >&2
    exit 1
}

printf '\n== Stop only AHBot template services ==\n'

[local-home-path] compose \
    -p blaine-ac-ahbot-template \
    -f "$COMPOSE" \
    stop

printf '\n== Quarantine wrong module ==\n'

mkdir -p "$REPLACED"

STAMP="$(date +%Y%m%d-%H%M%S)"
QUARANTINE="$REPLACED/mod-ah-bot-wrong-$STAMP"

mv "$WRONG" "$QUARANTINE"

printf '\n== Result ==\n'
printf 'Quarantined module: %s\n' "$QUARANTINE"

[[ ! -e "$WRONG" ]]
[[ -d "$QUARANTINE/.git" ]]

printf '\n== Container state ==\n'

[local-home-path] compose \
    -p blaine-ac-ahbot-template \
    -f "$COMPOSE" \
    ps -a
```

### new message 7, block 1

Raw node: `47292fad-33b3-4812-b669-9b0154569773`. Local paths withheld where present.

```bash
set -euo pipefail

BASE=[local-project-path]
CORRECT="$BASE/modules/mod-ah-bot-plus"
REMOTE=https://github.com/NathanHandley/mod-ah-bot-plus.git
PIN=1822d96072a5168a775551fa5017ec947c9fbf7b

printf '\n== Preflight ==\n'

[[ ! -e "$CORRECT" ]] || {
    echo "ERROR: Destination already exists: $CORRECT" >&2
    exit 1
}

[[ ! -e "$BASE/modules/mod-ah-bot" ]] || {
    echo "ERROR: Wrong module still exists in modules directory." >&2
    exit 1
}

printf 'Destination: %s\n' "$CORRECT"
printf 'Remote:      %s\n' "$REMOTE"
printf 'Pin:         %s\n' "$PIN"

printf '\n== Clone correct module ==\n'

git clone "$REMOTE" "$CORRECT"

printf '\n== Checkout exact pinned commit ==\n'

git -C "$CORRECT" cat-file -e "${PIN}^{commit}"
git -C "$CORRECT" checkout --detach "$PIN"

printf '\n== Verify repository identity ==\n'

ACTUAL_REMOTE="$(git -C "$CORRECT" remote get-url origin)"
ACTUAL_COMMIT="$(git -C "$CORRECT" rev-parse HEAD)"

printf 'Remote: %s\n' "$ACTUAL_REMOTE"
printf 'Commit: %s\n' "$ACTUAL_COMMIT"

[[ "$ACTUAL_REMOTE" == "$REMOTE" ]] || {
    echo "ERROR: Unexpected module remote." >&2
    exit 1
}

[[ "$ACTUAL_COMMIT" == "$PIN" ]] || {
    echo "ERROR: Exact pinned commit was not checked out." >&2
    exit 1
}

printf '\n== Verify multi-GUID configuration contract ==\n'

CONF="$CORRECT/conf/mod_ahbot.conf.dist"

[[ -f "$CONF" ]] || {
    echo "ERROR: Configuration distribution file is missing: $CONF" >&2
    exit 1
}

grep -Fq 'AuctionHouseBot.GUIDs' "$CONF"
grep -Fq 'multiple values that are separated by a' "$CONF"
grep -Fq 'comma (do not have spaces!)' "$CONF"
grep -Fq 'AuctionHouseBot.GUIDs = 3,4' "$CONF"

grep -nE \
    'AuctionHouseBot\.GUIDs|multiple values|comma \(do not have spaces|Both characters' \
    "$CONF" |
    head -n 12

printf '\n== Installed module status ==\n'

git -C "$CORRECT" status --short
git -C "$CORRECT" log -1 --oneline --decorate

printf '\nCorrect module installed and verified at:\n%s\n' "$CORRECT"
```

### new message 9, block 1

Raw node: `5509e235-5ba3-4523-935c-e6d1700407c2`. Local paths withheld where present.

```text
1822d96072a5168a775551fa5017ec947c9fbf7b
```

### new message 9, block 2

Raw node: `5509e235-5ba3-4523-935c-e6d1700407c2`. Local paths withheld where present.

```ini
AuctionHouseBot.GUIDs = 3,4
```

### new message 9, block 3

Raw node: `5509e235-5ba3-4523-935c-e6d1700407c2`. Local paths withheld where present.

```bash
set -euo pipefail

ROOT=[local-project-path]
BASE="$ROOT/repositories/derived/azerothcore-wotlk-ahbot"
COMPOSE_DIR="$ROOT/linux/containers/ahbot-template"
COMPOSE="$COMPOSE_DIR/compose.yaml"
BUILD="$ROOT/linux/builds/ahbot-template"
RUNTIME="$ROOT/linux/runtime/ahbot-template"

printf '\n== Compose file ==\n'
sed -n '1,260p' "$COMPOSE"

printf '\n== Resolved Compose configuration ==\n'
[local-home-path] compose \
    -p blaine-ac-ahbot-template \
    -f "$COMPOSE" \
    config

printf '\n== Container build files ==\n'
find "$COMPOSE_DIR" \
    -maxdepth 3 \
    -type f \
    \( -name 'Dockerfile*' -o -name '*.sh' -o -name '*.env' -o -name 'compose*.yml' -o -name 'compose*.yaml' \) \
    -print \
    | sort

printf '\n== Build directory contents ==\n'
if [[ -d "$BUILD" ]]; then
    find "$BUILD" -maxdepth 3 -mindepth 1 -printf '%y %p\n' | sort | head -n 250
else
    echo "Build directory absent: $BUILD"
fi

printf '\n== Existing AHBot configuration files ==\n'
find \
    "$COMPOSE_DIR" \
    "$RUNTIME" \
    "$BUILD" \
    "$BASE" \
    -type f \
    \( -name 'mod_ahbot.conf' -o -name 'mod_ahbot.conf.dist' -o -iname '*ahbot*.conf' \) \
    -print 2>/dev/null \
    | sort

printf '\n== Existing AHBot identity settings ==\n'
grep -RInE \
    '^[[:space:]]*AuctionHouseBot\.(GUIDs?|Account|EnableSeller)[[:space:]]*=' \
    "$COMPOSE_DIR" \
    "$RUNTIME" \
    "$BUILD" \
    "$BASE" \
    2>/dev/null || true

printf '\n== Correct module remains pinned ==\n'
git -C "$BASE/modules/mod-ah-bot-plus" remote get-url origin
git -C "$BASE/modules/mod-ah-bot-plus" rev-parse HEAD

printf '\n== Containers remain stopped ==\n'
[local-home-path] compose \
    -p blaine-ac-ahbot-template \
    -f "$COMPOSE" \
    ps -a
```

### new message 10, block 1

Raw node: `8b7f495f-af02-448d-995a-5cefa4bd6588`. Local paths withheld where present.

```bash
set -euo pipefail

ROOT=[local-project-path]
BASE="$ROOT/repositories/derived/azerothcore-wotlk-ahbot"
MODULE="$BASE/modules/mod-ah-bot-plus"
RUNTIME_MODULES="$ROOT/linux/runtime/ahbot-template/etc/modules"
BUILD="$ROOT/linux/builds/ahbot-template"

SOURCE_CONF="$MODULE/conf/mod_ahbot.conf.dist"
LIVE_CONF="$RUNTIME_MODULES/mod_ahbot.conf"
LIVE_DIST="$RUNTIME_MODULES/mod_ahbot.conf.dist"

PIN=1822d96072a5168a775551fa5017ec947c9fbf7b
STAMP="$(date +%Y%m%d-%H%M%S)"

printf '\n== Verify correct module ==\n'

[[ -f "$SOURCE_CONF" ]] || {
    echo "ERROR: Correct module configuration is missing." >&2
    exit 1
}

[[ "$(git -C "$MODULE" rev-parse HEAD)" == "$PIN" ]] || {
    echo "ERROR: Correct module is not at the required pinned commit." >&2
    exit 1
}

grep -Fq 'AuctionHouseBot.GUIDs = 0' "$SOURCE_CONF"
grep -Fq 'AuctionHouseBot.EnableSeller = false' "$SOURCE_CONF"

printf 'Module commit: %s\n' "$(git -C "$MODULE" rev-parse HEAD)"

printf '\n== Backup old runtime AHBot configuration ==\n'

BACKUP="$RUNTIME_MODULES/replaced-ahbot-config-$STAMP"
mkdir -p "$BACKUP"

[[ -f "$LIVE_CONF" ]] && mv "$LIVE_CONF" "$BACKUP/"
[[ -f "$LIVE_DIST" ]] && mv "$LIVE_DIST" "$BACKUP/"

printf 'Backup directory: %s\n' "$BACKUP"

printf '\n== Install correct module configuration ==\n'

install -m 0644 "$SOURCE_CONF" "$LIVE_DIST"
install -m 0644 "$SOURCE_CONF" "$LIVE_CONF"

sed -i \
    -e 's/^[[:space:]]*AuctionHouseBot\.EnableSeller[[:space:]]*=.*/AuctionHouseBot.EnableSeller = true/' \
    -e 's/^[[:space:]]*AuctionHouseBot\.GUIDs[[:space:]]*=.*/AuctionHouseBot.GUIDs = 2,3,4/' \
    "$LIVE_CONF"

printf '\n== Verify effective configuration ==\n'

grep -nE \
    '^[[:space:]]*AuctionHouseBot\.(EnableSeller|GUIDs|GUID|Account)[[:space:]]*=' \
    "$LIVE_CONF"

grep -Fxq 'AuctionHouseBot.EnableSeller = true' "$LIVE_CONF"
grep -Fxq 'AuctionHouseBot.GUIDs = 2,3,4' "$LIVE_CONF"

if grep -Eq \
    '^[[:space:]]*AuctionHouseBot\.(GUID|Account)[[:space:]]*=' \
    "$LIVE_CONF"; then
    echo "ERROR: Old singular GUID or Account key remains." >&2
    exit 1
fi

printf '\n== Invalidate stale BuildKit cache ==\n'

if [[ -d "$BUILD/buildkit-cache" ]]; then
    OLD_CACHE="$BUILD/buildkit-cache-wrong-module-$STAMP"
    mv "$BUILD/buildkit-cache" "$OLD_CACHE"
    printf 'Old cache moved to: %s\n' "$OLD_CACHE"
else
    echo 'No existing buildkit-cache directory was present.'
fi

mkdir -p "$BUILD/buildkit-cache"

printf '\n== Final state ==\n'
printf 'Effective config: %s\n' "$LIVE_CONF"
printf 'GUID setting:     '
grep -F 'AuctionHouseBot.GUIDs =' "$LIVE_CONF"
printf 'Seller setting:   '
grep -F 'AuctionHouseBot.EnableSeller =' "$LIVE_CONF"

printf '\nContainers remain stopped; no database files were touched.\n'
```

### new message 12, block 1

Raw node: `6b9dc55b-2ca4-47dc-95f5-f9ff443ac02c`. Local paths withheld where present.

```bash
bash <<'BASH'
ROOT=[local-project-path]
BASE="$ROOT/repositories/derived/azerothcore-wotlk-ahbot"
MODULE="$BASE/modules/mod-ah-bot-plus"
RUNTIME_MODULES="$ROOT/linux/runtime/ahbot-template/etc/modules"
BUILD="$ROOT/linux/builds/ahbot-template"
COMPOSE="$ROOT/linux/containers/ahbot-template/compose.yaml"

echo
echo '== Correct module =='
if [[ -d "$MODULE/.git" ]]; then
    git -C "$MODULE" remote get-url origin 2>&1 || true
    git -C "$MODULE" rev-parse HEAD 2>&1 || true
else
    echo "MISSING: $MODULE"
fi

echo
echo '== Runtime configuration files =='
ls -la "$RUNTIME_MODULES"/mod_ahbot.conf* 2>&1 || true

echo
echo '== Effective AHBot settings =='
if [[ -f "$RUNTIME_MODULES/mod_ahbot.conf" ]]; then
    grep -nE \
        '^[[:space:]]*AuctionHouseBot\.(EnableSeller|GUIDs?|Account)[[:space:]]*=' \
        "$RUNTIME_MODULES/mod_ahbot.conf" 2>&1 || true
else
    echo 'mod_ahbot.conf is currently missing'
fi

echo
echo '== Configuration backups =='
find "$RUNTIME_MODULES" \
    -maxdepth 1 \
    -type d \
    -name 'replaced-ahbot-config-*' \
    -print 2>/dev/null | sort

echo
echo '== Build cache directories =='
find "$BUILD" \
    -maxdepth 1 \
    -type d \
    -name 'buildkit-cache*' \
    -print 2>/dev/null | sort

echo
echo '== AHBot containers =='
[local-home-path] compose \
    -p blaine-ac-ahbot-template \
    -f "$COMPOSE" \
    ps -a 2>&1 || true

echo
echo '== Check complete =='
BASH
```

### new message 14, block 1

Raw node: `f27d480c-48ff-43c0-84ed-8b6412022aa6`. Local paths withheld where present.

```bash
bash <<'BASH'
ROOT=[local-project-path]
MODULE="$ROOT/repositories/derived/azerothcore-wotlk-ahbot/modules/mod-ah-bot-plus"
RUNTIME_MODULES="$ROOT/linux/runtime/ahbot-template/etc/modules"

SOURCE_CONF="$MODULE/conf/mod_ahbot.conf.dist"
LIVE_CONF="$RUNTIME_MODULES/mod_ahbot.conf"
LIVE_DIST="$RUNTIME_MODULES/mod_ahbot.conf.dist"
PIN=1822d96072a5168a775551fa5017ec947c9fbf7b

fail() {
    echo
    echo "ERROR: $1" >&2
    exit 1
}

echo
echo '== Verify source module =='

[[ -f "$SOURCE_CONF" ]] ||
    fail "Missing source configuration: $SOURCE_CONF"

ACTUAL_PIN="$(git -C "$MODULE" rev-parse HEAD 2>/dev/null)" ||
    fail "Could not read module commit"

[[ "$ACTUAL_PIN" == "$PIN" ]] ||
    fail "Module commit is $ACTUAL_PIN, expected $PIN"

grep -Fq 'AuctionHouseBot.EnableSeller = false' "$SOURCE_CONF" ||
    fail 'Correct EnableSeller setting was not found in source config'

grep -Fq 'AuctionHouseBot.GUIDs = 0' "$SOURCE_CONF" ||
    fail 'Correct GUIDs setting was not found in source config'

echo "Module commit verified: $ACTUAL_PIN"

echo
echo '== Create and verify replacement config =='

TMP_CONF="$(mktemp /tmp/mod_ahbot.conf.XXXXXX)" ||
    fail 'Could not create temporary file'

trap 'rm -f "$TMP_CONF"' EXIT

cp "$SOURCE_CONF" "$TMP_CONF" ||
    fail 'Could not copy source configuration'

sed -i \
    -e 's/^[[:space:]]*AuctionHouseBot\.EnableSeller[[:space:]]*=.*/AuctionHouseBot.EnableSeller = true/' \
    -e 's/^[[:space:]]*AuctionHouseBot\.GUIDs[[:space:]]*=.*/AuctionHouseBot.GUIDs = 2,3,4/' \
    "$TMP_CONF" ||
    fail 'Could not modify temporary configuration'

grep -Fxq 'AuctionHouseBot.EnableSeller = true' "$TMP_CONF" ||
    fail 'Temporary seller setting is incorrect'

grep -Fxq 'AuctionHouseBot.GUIDs = 2,3,4' "$TMP_CONF" ||
    fail 'Temporary GUID setting is incorrect'

if grep -Eq \
    '^[[:space:]]*AuctionHouseBot\.(GUID|Account)[[:space:]]*=' \
    "$TMP_CONF"; then
    fail 'Old singular GUID or Account setting remains in temporary config'
fi

grep -nE \
    '^[[:space:]]*AuctionHouseBot\.(EnableSeller|GUIDs)[[:space:]]*=' \
    "$TMP_CONF"

echo
echo '== Request permission for runtime replacement =='

sudo -v || fail 'sudo authorization failed'

STAMP="$(date +%Y%m%d-%H%M%S)"
BACKUP="$RUNTIME_MODULES/replaced-ahbot-config-$STAMP"

OWNER_UID="$(stat -c '%u' "$LIVE_CONF" 2>/dev/null || printf '100999')"
OWNER_GID="$(stat -c '%g' "$LIVE_CONF" 2>/dev/null || printf '100999')"

sudo mkdir -p "$BACKUP" ||
    fail "Could not create backup directory: $BACKUP"

[[ ! -f "$LIVE_CONF" ]] ||
    sudo cp -a "$LIVE_CONF" "$BACKUP/mod_ahbot.conf.old" ||
    fail 'Could not back up existing mod_ahbot.conf'

[[ ! -f "$LIVE_DIST" ]] ||
    sudo cp -a "$LIVE_DIST" "$BACKUP/mod_ahbot.conf.dist.old" ||
    fail 'Could not back up existing mod_ahbot.conf.dist'

sudo install \
    -o "$OWNER_UID" \
    -g "$OWNER_GID" \
    -m 0644 \
    "$SOURCE_CONF" \
    "$LIVE_DIST" ||
    fail 'Could not install the correct distribution config'

sudo install \
    -o "$OWNER_UID" \
    -g "$OWNER_GID" \
    -m 0644 \
    "$TMP_CONF" \
    "$LIVE_CONF" ||
    fail 'Could not install the effective AHBot config'

echo
echo '== Verify installed configuration =='

grep -nE \
    '^[[:space:]]*AuctionHouseBot\.(EnableSeller|GUIDs?|Account)[[:space:]]*=' \
    "$LIVE_CONF" ||
    fail 'Could not read installed settings'

grep -Fxq 'AuctionHouseBot.EnableSeller = true' "$LIVE_CONF" ||
    fail 'Installed seller setting is incorrect'

grep -Fxq 'AuctionHouseBot.GUIDs = 2,3,4' "$LIVE_CONF" ||
    fail 'Installed GUID setting is incorrect'

if grep -Eq \
    '^[[:space:]]*AuctionHouseBot\.(GUID|Account)[[:space:]]*=' \
    "$LIVE_CONF"; then
    fail 'Old singular GUID or Account setting remains in installed config'
fi

echo
echo "Backup:          $BACKUP"
echo "Effective config: $LIVE_CONF"
echo 'Configuration replacement completed successfully.'
BASH
```

### new message 14, block 2

Raw node: `f27d480c-48ff-43c0-84ed-8b6412022aa6`. Local paths withheld where present.

```ini
AuctionHouseBot.EnableSeller = true
AuctionHouseBot.GUIDs = 2,3,4
```

### new message 16, block 1

Raw node: `a9d2c60e-a2c5-420d-ba1d-bd9d2850b03a`. Local paths withheld where present.

```bash
bash <<'BASH'
ROOT=[local-project-path]
MODULE="$ROOT/repositories/derived/azerothcore-wotlk-ahbot/modules/mod-ah-bot-plus"
RUNTIME_MODULES="$ROOT/linux/runtime/ahbot-template/etc/modules"
IMAGE="blaine-ac-ahbot-template-worldserver:34a8bd6655c0"
PIN=1822d96072a5168a775551fa5017ec947c9fbf7b
STAMP="$(date +%Y%m%d-%H%M%S)"

fail() {
    echo
    echo "ERROR: $1" >&2
    exit 1
}

echo
echo '== Preflight =='

[[ -f "$MODULE/conf/mod_ahbot.conf.dist" ]] ||
    fail 'Correct module configuration is missing'

[[ "$(git -C "$MODULE" rev-parse HEAD 2>/dev/null)" == "$PIN" ]] ||
    fail 'Correct module is not at the required pinned commit'

[local-home-path] image inspect "$IMAGE" >/dev/null 2>&1 ||
    fail "Required local image is missing: $IMAGE"

echo "Module pin: $PIN"
echo "Runtime ownership:"
stat -c '  %u:%g %a %n' \
    "$RUNTIME_MODULES" \
    "$RUNTIME_MODULES/mod_ahbot.conf" \
    "$RUNTIME_MODULES/mod_ahbot.conf.dist"

echo
echo '== Replace configuration through container ownership =='

[local-home-path] run --rm \
    --user 1000:1000 \
    --entrypoint /usr/bin/env \
    -e STAMP="$STAMP" \
    -v "$MODULE/conf:/source:ro" \
    -v "$RUNTIME_MODULES:/runtime" \
    "$IMAGE" \
    bash -lc '
        set -eu

        BACKUP="/runtime/replaced-ahbot-config-$STAMP"
        mkdir -p "$BACKUP"

        if [ -f /runtime/mod_ahbot.conf ]; then
            cp -a /runtime/mod_ahbot.conf \
                "$BACKUP/mod_ahbot.conf.old"
        fi

        if [ -f /runtime/mod_ahbot.conf.dist ]; then
            cp -a /runtime/mod_ahbot.conf.dist \
                "$BACKUP/mod_ahbot.conf.dist.old"
        fi

        cp /source/mod_ahbot.conf.dist \
            /runtime/.mod_ahbot.conf.dist.new

        cp /source/mod_ahbot.conf.dist \
            /runtime/.mod_ahbot.conf.new

        sed -i \
            -e "s/^[[:space:]]*AuctionHouseBot\.EnableSeller[[:space:]]*=.*/AuctionHouseBot.EnableSeller = true/" \
            -e "s/^[[:space:]]*AuctionHouseBot\.GUIDs[[:space:]]*=.*/AuctionHouseBot.GUIDs = 2,3,4/" \
            /runtime/.mod_ahbot.conf.new

        grep -Fxq \
            "AuctionHouseBot.EnableSeller = true" \
            /runtime/.mod_ahbot.conf.new

        grep -Fxq \
            "AuctionHouseBot.GUIDs = 2,3,4" \
            /runtime/.mod_ahbot.conf.new

        if grep -Eq \
            "^[[:space:]]*AuctionHouseBot\.(GUID|Account)[[:space:]]*=" \
            /runtime/.mod_ahbot.conf.new
        then
            echo "Old AHBot identity key remains" >&2
            exit 1
        fi

        chmod 0644 \
            /runtime/.mod_ahbot.conf.new \
            /runtime/.mod_ahbot.conf.dist.new

        mv -f \
            /runtime/.mod_ahbot.conf.dist.new \
            /runtime/mod_ahbot.conf.dist

        mv -f \
            /runtime/.mod_ahbot.conf.new \
            /runtime/mod_ahbot.conf

        echo "Backup: $BACKUP"
    ' || fail 'Container-based configuration replacement failed'

echo
echo '== Verify effective configuration =='

grep -nE \
    '^[[:space:]]*AuctionHouseBot\.(EnableSeller|GUIDs?|Account)[[:space:]]*=' \
    "$RUNTIME_MODULES/mod_ahbot.conf" ||
    fail 'Unable to read effective AHBot settings'

grep -Fxq \
    'AuctionHouseBot.EnableSeller = true' \
    "$RUNTIME_MODULES/mod_ahbot.conf" ||
    fail 'Seller setting is incorrect'

grep -Fxq \
    'AuctionHouseBot.GUIDs = 2,3,4' \
    "$RUNTIME_MODULES/mod_ahbot.conf" ||
    fail 'GUID list is incorrect'

if grep -Eq \
    '^[[:space:]]*AuctionHouseBot\.(GUID|Account)[[:space:]]*=' \
    "$RUNTIME_MODULES/mod_ahbot.conf"
then
    fail 'Old Account or singular GUID key remains'
fi

echo
echo 'Configuration replacement completed.'
echo "Backup directory:"
echo "$RUNTIME_MODULES/replaced-ahbot-config-$STAMP"
BASH
```

### new message 18, block 1

Raw node: `b8c2db2d-a882-48ba-89fd-59fc700ea322`. Local paths withheld where present.

```ini
AuctionHouseBot.EnableSeller = true
AuctionHouseBot.GUIDs = 2,3,4
```

### new message 18, block 2

Raw node: `b8c2db2d-a882-48ba-89fd-59fc700ea322`. Local paths withheld where present.

```text
[local-project-path]
```

### new message 18, block 3

Raw node: `b8c2db2d-a882-48ba-89fd-59fc700ea322`. Local paths withheld where present.

```bash
bash <<'BASH'
ROOT=[local-project-path]
BASE="$ROOT/repositories/derived/azerothcore-wotlk-ahbot"
MODULE="$BASE/modules/mod-ah-bot-plus"
COMPOSE="$ROOT/linux/containers/ahbot-template/compose.yaml"
BUILD="$ROOT/linux/builds/ahbot-template"
CACHE="$BUILD/buildkit-cache"
RUNTIME_CONF="$ROOT/linux/runtime/ahbot-template/etc/modules/mod_ahbot.conf"

PIN=1822d96072a5168a775551fa5017ec947c9fbf7b
STAMP="$(date +%Y%m%d-%H%M%S)"
LOG="$BUILD/rebuild-mod-ah-bot-plus-$STAMP.log"

fail() {
    echo
    echo "ERROR: $1" >&2
    exit 1
}

echo
echo '== Preflight verification =='

[[ -f "$COMPOSE" ]] ||
    fail "Compose file is missing: $COMPOSE"

[[ -d "$MODULE/.git" ]] ||
    fail "Correct module is missing: $MODULE"

ACTUAL_PIN="$(git -C "$MODULE" rev-parse HEAD 2>/dev/null)" ||
    fail 'Unable to read module commit'

[[ "$ACTUAL_PIN" == "$PIN" ]] ||
    fail "Module commit is $ACTUAL_PIN instead of $PIN"

grep -Fxq \
    'AuctionHouseBot.EnableSeller = true' \
    "$RUNTIME_CONF" ||
    fail 'Effective EnableSeller setting is incorrect'

grep -Fxq \
    'AuctionHouseBot.GUIDs = 2,3,4' \
    "$RUNTIME_CONF" ||
    fail 'Effective GUID list is incorrect'

if grep -Eq \
    '^[[:space:]]*AuctionHouseBot\.(GUID|Account)[[:space:]]*=' \
    "$RUNTIME_CONF"
then
    fail 'An obsolete Account or singular GUID key remains'
fi

RUNNING="$(
    [local-home-path] compose \
        -p blaine-ac-ahbot-template \
        -f "$COMPOSE" \
        ps --status running -q 2>/dev/null
)"

[[ -z "$RUNNING" ]] ||
    fail 'One or more AHBot-template containers are still running'

echo "Module commit: $ACTUAL_PIN"
echo "Effective config: $RUNTIME_CONF"
echo 'All AHBot-template containers are stopped.'

echo
echo '== Existing image IDs =='

for IMAGE in \
    blaine-ac-ahbot-template-db-import:34a8bd6655c0 \
    blaine-ac-ahbot-template-client-data:34a8bd6655c0 \
    blaine-ac-ahbot-template-authserver:34a8bd6655c0 \
    blaine-ac-ahbot-template-worldserver:34a8bd6655c0
do
    if [local-home-path] image inspect "$IMAGE" >/dev/null 2>&1; then
        [local-home-path] image inspect \
            --format '{{.RepoTags}} {{.Id}} {{.Created}}' \
            "$IMAGE"
    else
        echo "Image absent: $IMAGE"
    fi
done

echo
echo '== Quarantine stale BuildKit cache =='

mkdir -p "$BUILD" ||
    fail "Could not access build directory: $BUILD"

if [[ -d "$CACHE" ]]; then
    OLD_CACHE="$BUILD/buildkit-cache-wrong-module-$STAMP"

    [[ ! -e "$OLD_CACHE" ]] ||
        fail "Cache quarantine destination already exists: $OLD_CACHE"

    mv "$CACHE" "$OLD_CACHE" ||
        fail 'Could not quarantine the stale BuildKit cache'

    echo "Old cache moved to: $OLD_CACHE"
else
    echo 'No existing BuildKit cache was present.'
fi

echo
echo '== Clean rebuild from corrected source =='
echo "Build log: $LOG"
echo

set -o pipefail

[local-home-path] compose \
    -p blaine-ac-ahbot-template \
    -f "$COMPOSE" \
    build \
    --no-cache \
    --progress=plain \
    2>&1 | tee "$LOG"

BUILD_STATUS="${PIPESTATUS[0]}"

set +o pipefail

[[ "$BUILD_STATUS" -eq 0 ]] ||
    fail "Docker Compose build failed with status $BUILD_STATUS. Log: $LOG"

echo
echo '== Rebuilt image IDs =='

for IMAGE in \
    blaine-ac-ahbot-template-db-import:34a8bd6655c0 \
    blaine-ac-ahbot-template-client-data:34a8bd6655c0 \
    blaine-ac-ahbot-template-authserver:34a8bd6655c0 \
    blaine-ac-ahbot-template-worldserver:34a8bd6655c0
do
    [local-home-path] image inspect \
        --format '{{.RepoTags}} {{.Id}} {{.Created}}' \
        "$IMAGE" ||
        fail "Expected rebuilt image is missing: $IMAGE"
done

echo
echo '== Container state =='

[local-home-path] compose \
    -p blaine-ac-ahbot-template \
    -f "$COMPOSE" \
    ps -a

echo
echo 'Clean rebuild completed.'
echo "Build log: $LOG"
echo 'Containers remain stopped.'
BASH
```

### new message 20, block 1

Raw node: `73b8c0af-8893-4124-91d5-e74ff63a20d3`. Local paths withheld where present.

```bash
bash <<'BASH'
ROOT=[local-project-path]
COMPOSE_DIR="$ROOT/linux/containers/ahbot-template"
ORIGINAL_COMPOSE="$COMPOSE_DIR/compose.yaml"
BUILD="$ROOT/linux/builds/ahbot-template"
STAMP="$(date +%Y%m%d-%H%M%S)"
LOG="$BUILD/rebuild-mod-ah-bot-plus-no-external-cache-$STAMP.log"

fail() {
    echo
    echo "ERROR: $1" >&2
    exit 1
}

echo
echo '== Preflight =='

[[ -f "$ORIGINAL_COMPOSE" ]] ||
    fail "Missing Compose file: $ORIGINAL_COMPOSE"

RUNNING="$(
    [local-home-path] compose \
        --project-directory "$COMPOSE_DIR" \
        -p blaine-ac-ahbot-template \
        -f "$ORIGINAL_COMPOSE" \
        ps --status running -q 2>/dev/null
)"

[[ -z "$RUNNING" ]] ||
    fail 'AHBot-template containers are unexpectedly running'

TEMP_COMPOSE="$(
    mktemp "$COMPOSE_DIR/.compose-no-external-cache-$STAMP-XXXXXX.yaml"
)" || fail 'Could not create temporary Compose file'

trap 'rm -f "$TEMP_COMPOSE"' EXIT

echo "Temporary Compose file: $TEMP_COMPOSE"
echo "Build log: $LOG"

echo
echo '== Remove unsupported external-cache directives from temporary copy =='

sed -E \
    '/^[[:space:]]+cache_(from|to):[[:space:]]*$/,+1d' \
    "$ORIGINAL_COMPOSE" > "$TEMP_COMPOSE" ||
    fail 'Could not create temporary Compose configuration'

if grep -Eq \
    'cache_(from|to):|type=local,(src|dest)=' \
    "$TEMP_COMPOSE"
then
    fail 'A cache directive remains in the temporary Compose file'
fi

echo 'External cache directives removed from temporary copy.'

echo
echo '== Validate temporary Compose configuration =='

[local-home-path] compose \
    --project-directory "$COMPOSE_DIR" \
    -p blaine-ac-ahbot-template \
    -f "$TEMP_COMPOSE" \
    config -q ||
    fail 'Temporary Compose configuration is invalid'

echo 'Temporary Compose configuration is valid.'

echo
echo '== Clean rebuild from corrected source =='
echo

set -o pipefail

[local-home-path] compose \
    --progress plain \
    --project-directory "$COMPOSE_DIR" \
    -p blaine-ac-ahbot-template \
    -f "$TEMP_COMPOSE" \
    build --no-cache \
    2>&1 | tee "$LOG"

BUILD_STATUS="${PIPESTATUS[0]}"

set +o pipefail

[[ "$BUILD_STATUS" -eq 0 ]] ||
    fail "Build failed with status $BUILD_STATUS. Log: $LOG"

echo
echo '== Rebuilt image IDs =='

for IMAGE in \
    blaine-ac-ahbot-template-db-import:34a8bd6655c0 \
    blaine-ac-ahbot-template-client-data:34a8bd6655c0 \
    blaine-ac-ahbot-template-authserver:34a8bd6655c0 \
    blaine-ac-ahbot-template-worldserver:34a8bd6655c0
do
    [local-home-path] image inspect \
        --format '{{.RepoTags}} {{.Id}} {{.Created}}' \
        "$IMAGE" ||
        fail "Expected rebuilt image is missing: $IMAGE"
done

echo
echo '== Container state =='

[local-home-path] compose \
    --project-directory "$COMPOSE_DIR" \
    -p blaine-ac-ahbot-template \
    -f "$ORIGINAL_COMPOSE" \
    ps -a

echo
echo 'Clean rebuild completed successfully.'
echo "Build log: $LOG"
echo 'Containers remain stopped.'
BASH
```

### new message 22, block 1

Raw node: `78e0d0b6-6c12-45cb-af40-e77d5108299b`. Local paths withheld where present.

```text
Create server: ahbot-template
Core source: approved skeleton
Module: NathanHandley/mod-ah-bot-plus
Module commit: 1822d960...
Config overrides:
  AuctionHouseBot.EnableSeller = true
  AuctionHouseBot.GUIDs = 2,3,4
```

### new message 22, block 2

Raw node: `78e0d0b6-6c12-45cb-af40-e77d5108299b`. Local paths withheld where present.

```text
repositories/derived/azerothcore-wotlk-ahbot/
linux/containers/ahbot-template/
linux/runtime/ahbot-template/
linux/databases/ahbot-template/
linux/builds/ahbot-template/
```

### new message 24, block 1

Raw node: `51aa2611-7a14-4b34-b3d7-db9eb3245777`. Local paths withheld where present.

```bash
bash <<'BASH'
ROOT=[local-project-path]
COMPOSE="$ROOT/linux/containers/ahbot-template/compose.yaml"
RUNTIME_CONF="$ROOT/linux/runtime/ahbot-template/etc/modules/mod_ahbot.conf"

PROJECT=blaine-ac-ahbot-template
DATABASE="${PROJECT}-database"
DBIMPORT="${PROJECT}-db-import"
CLIENTDATA="${PROJECT}-client-data-init"
AUTHSERVER="${PROJECT}-authserver"
WORLDSERVER="${PROJECT}-worldserver"

fail() {
    echo
    echo "ERROR: $1" >&2
    exit 1
}

echo
echo '== Preflight =='

grep -Fxq \
    'AuctionHouseBot.EnableSeller = true' \
    "$RUNTIME_CONF" ||
    fail 'Effective seller configuration is incorrect'

grep -Fxq \
    'AuctionHouseBot.GUIDs = 2,3,4' \
    "$RUNTIME_CONF" ||
    fail 'Effective GUID configuration is incorrect'

if grep -Eq \
    '^[[:space:]]*AuctionHouseBot\.(Account|GUID)[[:space:]]*=' \
    "$RUNTIME_CONF"
then
    fail 'Obsolete Account or singular GUID setting remains'
fi

echo 'Effective configuration verified:'
grep -nE \
    '^[[:space:]]*AuctionHouseBot\.(EnableSeller|GUIDs)[[:space:]]*=' \
    "$RUNTIME_CONF"

echo
echo '== Recreate services from rebuilt images =='

[local-home-path] compose \
    -p "$PROJECT" \
    -f "$COMPOSE" \
    up -d \
    --force-recreate \
    --no-build ||
    fail 'Docker Compose recreation failed'

echo
echo '== Verify initialization and startup =='

READY=0

for ATTEMPT in $(seq 1 180); do
    DB_HEALTH="$(
        [local-home-path] inspect \
            --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
            "$DATABASE" 2>/dev/null || true
    )"

    DBIMPORT_STATUS="$(
        [local-home-path] inspect \
            --format '{{.State.Status}}:{{.State.ExitCode}}' \
            "$DBIMPORT" 2>/dev/null || true
    )"

    CLIENTDATA_STATUS="$(
        [local-home-path] inspect \
            --format '{{.State.Status}}:{{.State.ExitCode}}' \
            "$CLIENTDATA" 2>/dev/null || true
    )"

    AUTH_STATUS="$(
        [local-home-path] inspect \
            --format '{{.State.Status}}' \
            "$AUTHSERVER" 2>/dev/null || true
    )"

    WORLD_STATUS="$(
        [local-home-path] inspect \
            --format '{{.State.Status}}' \
            "$WORLDSERVER" 2>/dev/null || true
    )"

    printf '\rDatabase=%-10s DB-import=%-10s Client-data=%-10s Auth=%-10s World=%-10s' \
        "$DB_HEALTH" \
        "$DBIMPORT_STATUS" \
        "$CLIENTDATA_STATUS" \
        "$AUTH_STATUS" \
        "$WORLD_STATUS"

    if [[ "$DB_HEALTH" == "healthy" &&
          "$DBIMPORT_STATUS" == "exited:0" &&
          "$CLIENTDATA_STATUS" == "exited:0" &&
          "$AUTH_STATUS" == "running" &&
          "$WORLD_STATUS" == "running" ]]; then
        READY=1
        break
    fi

    if [[ "$DBIMPORT_STATUS" == exited:* &&
          "$DBIMPORT_STATUS" != "exited:0" ]]; then
        echo
        fail "Database import failed: $DBIMPORT_STATUS"
    fi

    if [[ "$CLIENTDATA_STATUS" == exited:* &&
          "$CLIENTDATA_STATUS" != "exited:0" ]]; then
        echo
        fail "Client-data initialization failed: $CLIENTDATA_STATUS"
    fi

    sleep 5
done

echo

[[ "$READY" -eq 1 ]] ||
    fail 'Services did not reach the required healthy state'

echo
echo '== Verify containers use rebuilt images =='

check_image() {
    CONTAINER="$1"
    IMAGE_TAG="$2"

    RUNNING_ID="$(
        [local-home-path] inspect \
            --format '{{.Image}}' \
            "$CONTAINER"
    )"

    EXPECTED_ID="$(
        [local-home-path] image inspect \
            --format '{{.Id}}' \
            "$IMAGE_TAG"
    )"

    printf '%-45s %s\n' "$CONTAINER" "$RUNNING_ID"

    [[ "$RUNNING_ID" == "$EXPECTED_ID" ]] ||
        fail "$CONTAINER is not using rebuilt image $IMAGE_TAG"
}

check_image \
    "$DBIMPORT" \
    'blaine-ac-ahbot-template-db-import:34a8bd6655c0'

check_image \
    "$CLIENTDATA" \
    'blaine-ac-ahbot-template-client-data:34a8bd6655c0'

check_image \
    "$AUTHSERVER" \
    'blaine-ac-ahbot-template-authserver:34a8bd6655c0'

check_image \
    "$WORLDSERVER" \
    'blaine-ac-ahbot-template-worldserver:34a8bd6655c0'

echo
echo '== Verify effective configuration inside worldserver =='

[local-home-path] exec "$WORLDSERVER" \
    grep -nE \
    '^[[:space:]]*AuctionHouseBot\.(EnableSeller|GUIDs?|Account)[[:space:]]*=' \
    /azerothcore/env/dist/etc/modules/mod_ahbot.conf ||
    fail 'Could not read AHBot configuration inside worldserver'

[local-home-path] exec "$WORLDSERVER" \
    grep -Fxq \
    'AuctionHouseBot.EnableSeller = true' \
    /azerothcore/env/dist/etc/modules/mod_ahbot.conf ||
    fail 'Worldserver seller setting is incorrect'

[local-home-path] exec "$WORLDSERVER" \
    grep -Fxq \
    'AuctionHouseBot.GUIDs = 2,3,4' \
    /azerothcore/env/dist/etc/modules/mod_ahbot.conf ||
    fail 'Worldserver GUID setting is incorrect'

echo
echo '== Verify preserved AHBot account and characters =='

[local-home-path] exec "$DATABASE" \
    sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
        SELECT id, username
        FROM acore_auth.account
        WHERE id = 2;

        SELECT
            guid,
            account,
            name,
            race,
            class,
            level
        FROM acore_characters.characters
        WHERE guid IN (2,3,4)
        ORDER BY guid;
    "' ||
    fail 'Database verification query failed'

echo
echo '== AHBot-related worldserver log lines =='

WORLD_LOG="$(
    [local-home-path] logs "$WORLDSERVER" 2>&1
)"

printf '%s\n' "$WORLD_LOG" |
    grep -Ei \
        'ahbot|auction.?house.?bot|mod[_-]?ah[_-]?bot' |
    tail -n 120 || true

echo
echo '== AHBot-specific startup errors =='

AHBOT_ERRORS="$(
    printf '%s\n' "$WORLD_LOG" |
        grep -Ei \
        '(ahbot|auction.?house.?bot).*(error|invalid|missing|failed|fatal)|(error|invalid|missing|failed|fatal).*(ahbot|auction.?house.?bot)' ||
        true
)"

if [[ -n "$AHBOT_ERRORS" ]]; then
    printf '%s\n' "$AHBOT_ERRORS"
    fail 'AHBot-related startup errors were detected'
else
    echo 'No AHBot-specific startup errors detected.'
fi

echo
echo '== Final Compose state =='

[local-home-path] compose \
    -p "$PROJECT" \
    -f "$COMPOSE" \
    ps -a

echo
echo 'AHBot template recreation and primary verification completed.'
BASH
```

### new message 26, block 1

Raw node: `17620d8d-f64e-45a8-9fc3-f36c7b96cb2a`. Local paths withheld where present.

```text
Repository: https://github.com/NathanHandley/mod-ah-bot-plus.git
Commit:     1822d96072a5168a775551fa5017ec947c9fbf7b
```

### new message 26, block 2

Raw node: `17620d8d-f64e-45a8-9fc3-f36c7b96cb2a`. Local paths withheld where present.

```ini
AuctionHouseBot.EnableSeller = true
AuctionHouseBot.GUIDs = 2,3,4
```

### new message 26, block 3

Raw node: `17620d8d-f64e-45a8-9fc3-f36c7b96cb2a`. Local paths withheld where present.

```text
db-import:   sha256:cd9abd886d3dee951448e91bec2378a27ba51218b095a8dfd0abea264ec956f7
client-data: sha256:e93ae2b346fd24c7acbc83df6e84b7199ca07128726c2bdea5f13b2c09d1152e
authserver:  sha256:85d74be5bce60501fb5a42e15f1985aaae8719023133bd9751167684395c9c84
worldserver: sha256:0a4a3914fbcd03cff1677062810d7667550ccd45bc24ac5477cdd5ba6636e9b3
```

### new message 26, block 4

Raw node: `17620d8d-f64e-45a8-9fc3-f36c7b96cb2a`. Local paths withheld where present.

```text
approved AzerothCore skeleton
        ↓
create named derived source
        ↓
clone and pin module
        ↓
generate isolated Compose/runtime/database/build directories
        ↓
install module configuration
        ↓
clean build
        ↓
initialize databases and client data
        ↓
recreate and verify services
```

### new message 26, block 5

Raw node: `17620d8d-f64e-45a8-9fc3-f36c7b96cb2a`. Local paths withheld where present.

```yaml
server:
  name: ahbot-template
  core_commit: 34a8bd6655c02448d3da6195dcd00647f634dde3

modules:
  - name: mod-ah-bot-plus
    repository: https://github.com/NathanHandley/mod-ah-bot-plus.git
    commit: 1822d96072a5168a775551fa5017ec947c9fbf7b
    config:
      AuctionHouseBot.EnableSeller: true
      AuctionHouseBot.GUIDs: 2,3,4
```

### new message 28, block 1

Raw node: `350ae8c1-5de5-440f-8480-855245d8a4d4`. Local paths withheld where present.

```ini
AuctionHouseBot.EnableSeller = true
AuctionHouseBot.GUIDs = 2,3,4
```

### new message 33, block 1

Raw node: `90b035a9-08bd-49b1-bdc8-be554f194179`. Local paths withheld where present.

```text
Display/realm name: Vanilla WotLK
Technical slug:     vanilla-wotlk
Compose project:    blaine-ac-vanilla-wotlk
```

### new message 33, block 2

Raw node: `90b035a9-08bd-49b1-bdc8-be554f194179`. Local paths withheld where present.

```bash
bash <<'BASH'
ROOT=[local-project-path]
OLD_PROJECT=blaine-ac-ahbot-template
COMPOSE="$ROOT/linux/containers/ahbot-template/compose.yaml"
DATABASE="${OLD_PROJECT}-database"

echo
echo '== Current server directories =='
for PATHNAME in \
    "$ROOT/repositories/derived/azerothcore-wotlk-ahbot" \
    "$ROOT/linux/containers/ahbot-template" \
    "$ROOT/linux/runtime/ahbot-template" \
    "$ROOT/linux/databases/ahbot-template" \
    "$ROOT/linux/builds/ahbot-template"
do
    if [[ -e "$PATHNAME" ]]; then
        stat -c '%F %U:%G %a %n' "$PATHNAME"
    else
        echo "MISSING: $PATHNAME"
    fi
done

echo
echo '== Current Compose services =='
[local-home-path] compose \
    -p "$OLD_PROJECT" \
    -f "$COMPOSE" \
    ps -a 2>&1 || true

echo
echo '== Current project containers and image references =='
[local-home-path] ps -a \
    --filter "name=${OLD_PROJECT}" \
    --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}'

echo
echo '== Current project networks =='
[local-home-path] network ls \
    --filter "name=${OLD_PROJECT}" \
    --format 'table {{.Name}}\t{{.Driver}}\t{{.Scope}}'

echo
echo '== Current realm database entry =='
if [local-home-path] inspect "$DATABASE" >/dev/null 2>&1; then
    [local-home-path] exec "$DATABASE" \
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
        "' 2>&1 || true
else
    echo "Database container is absent: $DATABASE"
fi

echo
echo '== Active configuration references =='
grep -RInE \
    'ahbot-template|blaine-ac-ahbot-template|azerothcore-wotlk-ahbot' \
    "$ROOT/linux/containers/ahbot-template" \
    "$ROOT/linux/runtime/ahbot-template" \
    2>/dev/null || true

echo
echo '== Top-level matching directories and files =='
find \
    "$ROOT/repositories/derived" \
    "$ROOT/linux/containers" \
    "$ROOT/linux/runtime" \
    "$ROOT/linux/databases" \
    "$ROOT/linux/builds" \
    -maxdepth 2 \
    \( -iname '*ahbot*' -o -iname '*vanilla*wotlk*' \) \
    -print 2>/dev/null |
    sort

echo
echo '== Census complete; no changes made =='
BASH
```

### new message 34, block 1

Raw node: `38ef2b6b-c6f0-45da-a343-1ab85187ab2e`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]
CORE_TAG=34a8bd6655c0
STAMP="$(date +%Y%m%d-%H%M%S)"

OLD_PROJECT=blaine-ac-ahbot-template
NEW_PROJECT=blaine-ac-vanilla-wotlk

OLD_SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-ahbot"
NEW_SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-vanilla"

OLD_COMPOSE_DIR="$ROOT/linux/containers/ahbot-template"
NEW_COMPOSE_DIR="$ROOT/linux/containers/vanilla-wotlk"

OLD_RUNTIME="$ROOT/linux/runtime/ahbot-template"
NEW_RUNTIME="$ROOT/linux/runtime/vanilla-wotlk"

OLD_DATABASE="$ROOT/linux/databases/ahbot-template"
NEW_DATABASE="$ROOT/linux/databases/vanilla-wotlk"

OLD_BUILD="$ROOT/linux/builds/ahbot-template"
NEW_BUILD="$ROOT/linux/builds/vanilla-wotlk"

OLD_COMPOSE="$OLD_COMPOSE_DIR/compose.yaml"
NEW_COMPOSE="$NEW_COMPOSE_DIR/compose.yaml"

fail() {
    echo
    echo "ERROR: $1" >&2
    exit 1
}

echo
echo '== Preflight: old paths exist =='

for PATHNAME in \
    "$OLD_SOURCE" \
    "$OLD_COMPOSE_DIR" \
    "$OLD_RUNTIME" \
    "$OLD_DATABASE" \
    "$OLD_BUILD" \
    "$OLD_COMPOSE"
do
    [[ -e "$PATHNAME" ]] ||
        fail "Required old path is missing: $PATHNAME"

    echo "$PATHNAME"
done

echo
echo '== Preflight: new paths are unused =='

for PATHNAME in \
    "$NEW_SOURCE" \
    "$NEW_COMPOSE_DIR" \
    "$NEW_RUNTIME" \
    "$NEW_DATABASE" \
    "$NEW_BUILD"
do
    [[ ! -e "$PATHNAME" ]] ||
        fail "New destination already exists: $PATHNAME"

    echo "Available: $PATHNAME"
done

echo
echo '== Verify current Compose identity =='

grep -Fxq \
    'name: blaine-ac-ahbot-template' \
    "$OLD_COMPOSE" ||
    fail 'Current Compose project identity is unexpected'

grep -Fq \
    'repositories/derived/azerothcore-wotlk-ahbot' \
    "$OLD_COMPOSE" ||
    fail 'Current source path reference is unexpected'

echo 'Current Compose identity verified.'

echo
echo '== Verify working source module =='

[[ -d "$OLD_SOURCE/modules/mod-ah-bot-plus/.git" ]] ||
    fail 'mod-ah-bot-plus is missing from the working source'

git -C "$OLD_SOURCE/modules/mod-ah-bot-plus" remote get-url origin
git -C "$OLD_SOURCE/modules/mod-ah-bot-plus" rev-parse HEAD

echo
echo '== Verify and tag working images under new names =='

for SERVICE in \
    db-import \
    client-data \
    authserver \
    worldserver
do
    OLD_IMAGE="${OLD_PROJECT}-${SERVICE}:${CORE_TAG}"
    NEW_IMAGE="${NEW_PROJECT}-${SERVICE}:${CORE_TAG}"

    [local-home-path] image inspect \
        "$OLD_IMAGE" >/dev/null 2>&1 ||
        fail "Working image is missing: $OLD_IMAGE"

    if [local-home-path] image inspect \
        "$NEW_IMAGE" >/dev/null 2>&1
    then
        fail "New image tag already exists: $NEW_IMAGE"
    fi

    [local-home-path] tag \
        "$OLD_IMAGE" \
        "$NEW_IMAGE" ||
        fail "Could not create new tag: $NEW_IMAGE"

    printf '%-60s ' "$NEW_IMAGE"
    [local-home-path] image inspect \
        --format '{{.Id}}' \
        "$NEW_IMAGE"
done

echo
echo '== Stop and remove old Compose containers and networks =='

[local-home-path] compose \
    -p "$OLD_PROJECT" \
    -f "$OLD_COMPOSE" \
    down ||
    fail 'Could not shut down the old Compose project'

if [local-home-path] ps -a \
    --format '{{.Names}}' |
    grep -Fxq \
        "${OLD_PROJECT}-worldserver"
then
    fail 'Old project containers still remain'
fi

echo 'Old containers and networks removed.'
echo 'Bind-mounted runtime and database data remain intact.'

echo
echo '== Rename server directories =='

mv "$OLD_SOURCE" "$NEW_SOURCE" ||
    fail 'Could not rename the derived source directory'

mv "$OLD_RUNTIME" "$NEW_RUNTIME" ||
    fail 'Could not rename the runtime directory'

mv "$OLD_DATABASE" "$NEW_DATABASE" ||
    fail 'Could not rename the database directory'

mv "$OLD_BUILD" "$NEW_BUILD" ||
    fail 'Could not rename the build directory'

mv "$OLD_COMPOSE_DIR" "$NEW_COMPOSE_DIR" ||
    fail 'Could not rename the Compose directory'

echo
echo '== Update Compose identity and paths =='

cp -a \
    "$NEW_COMPOSE" \
    "$NEW_COMPOSE.pre-vanilla-wotlk-$STAMP" ||
    fail 'Could not back up compose.yaml'

python3 - "$NEW_COMPOSE" <<'PY'
from pathlib import Path
import sys

path = Path(sys.argv[1])
text = path.read_text(encoding="utf-8")

replacements = (
    ("blaine-ac-ahbot-template", "blaine-ac-vanilla-wotlk"),
    ("azerothcore-wotlk-ahbot", "azerothcore-wotlk-vanilla"),
    ("ahbot-template", "vanilla-wotlk"),
)

for old, new in replacements:
    if old not in text:
        raise SystemExit(f"Expected Compose reference is missing: {old}")
    text = text.replace(old, new)

for obsolete in (
    "blaine-ac-ahbot-template",
    "azerothcore-wotlk-ahbot",
    "ahbot-template",
):
    if obsolete in text:
        raise SystemExit(f"Obsolete Compose reference remains: {obsolete}")

path.write_text(text, encoding="utf-8")
PY

echo
echo '== Validate renamed Compose configuration =='

[local-home-path] compose \
    --project-directory "$NEW_COMPOSE_DIR" \
    -p "$NEW_PROJECT" \
    -f "$NEW_COMPOSE" \
    config -q ||
    fail 'Renamed Compose configuration is invalid'

echo 'Renamed Compose configuration is valid.'

echo
echo '== Verify active identity references =='

grep -nE \
    '^(name:|[[:space:]]+container_name:|[[:space:]]+image:|[[:space:]]+context:|[[:space:]]+name:)' \
    "$NEW_COMPOSE"

echo
echo '== Verify no old server identity remains in active paths =='

OLD_REFERENCES="$(
    grep -RIlE \
        'ahbot-template|blaine-ac-ahbot-template|azerothcore-wotlk-ahbot' \
        "$NEW_COMPOSE_DIR" \
        "$NEW_RUNTIME" \
        2>/dev/null || true
)"

if [[ -n "$OLD_REFERENCES" ]]; then
    echo "$OLD_REFERENCES"
    fail 'An old active server-identity reference remains'
fi

echo 'No old active server-identity references remain.'

echo
echo '== Renamed server directories =='

for PATHNAME in \
    "$NEW_SOURCE" \
    "$NEW_COMPOSE_DIR" \
    "$NEW_RUNTIME" \
    "$NEW_DATABASE" \
    "$NEW_BUILD"
do
    stat -c '%F %U:%G %a %n' "$PATHNAME"
done

echo
echo '== Current container state =='

[local-home-path] compose \
    --project-directory "$NEW_COMPOSE_DIR" \
    -p "$NEW_PROJECT" \
    -f "$NEW_COMPOSE" \
    ps -a

echo
echo 'Infrastructure rename completed.'
echo 'Server display name: Vanilla WotLK'
echo "Technical slug:     vanilla-wotlk"
echo "Compose project:    $NEW_PROJECT"
echo 'The server is intentionally stopped pending restart verification.'
BASH
```

### new message 34, block 2

Raw node: `38ef2b6b-c6f0-45da-a343-1ab85187ab2e`. Local paths withheld where present.

```text
Infrastructure rename completed.
Server display name: Vanilla WotLK
Technical slug:     vanilla-wotlk
Compose project:    blaine-ac-vanilla-wotlk
The server is intentionally stopped pending restart verification.
```

### new message 35, block 1

Raw node: `37205685-5e29-4efe-8fe9-660c30d59898`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]
PROJECT=blaine-ac-vanilla-wotlk

SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-vanilla"
COMPOSE_DIR="$ROOT/linux/containers/vanilla-wotlk"
COMPOSE="$COMPOSE_DIR/compose.yaml"
RUNTIME="$ROOT/linux/runtime/vanilla-wotlk"
DATABASE_DIR="$ROOT/linux/databases/vanilla-wotlk"
BUILD="$ROOT/linux/builds/vanilla-wotlk"

DATABASE="${PROJECT}-database"
DBIMPORT="${PROJECT}-db-import"
CLIENTDATA="${PROJECT}-client-data-init"
AUTHSERVER="${PROJECT}-authserver"
WORLDSERVER="${PROJECT}-worldserver"

CORE_TAG=34a8bd6655c0

fail() {
    echo
    echo "ERROR: $1" >&2
    exit 1
}

echo
echo '== Verify renamed infrastructure =='

for PATHNAME in \
    "$SOURCE" \
    "$COMPOSE_DIR" \
    "$RUNTIME" \
    "$DATABASE_DIR" \
    "$BUILD" \
    "$COMPOSE"
do
    [[ -e "$PATHNAME" ]] ||
        fail "Renamed path is missing: $PATHNAME"

    echo "$PATHNAME"
done

grep -Fxq \
    'name: blaine-ac-vanilla-wotlk' \
    "$COMPOSE" ||
    fail 'New Compose identity is incorrect'

echo
echo '== Relocate pre-rename Compose backup =='

BACKUP_DIR="$BUILD/rename-backups"
mkdir -p "$BACKUP_DIR"

FOUND_BACKUP=0

while IFS= read -r -d '' BACKUP; do
    FOUND_BACKUP=1
    TARGET="$BACKUP_DIR/$(basename "$BACKUP")"

    [[ ! -e "$TARGET" ]] ||
        fail "Backup destination already exists: $TARGET"

    mv "$BACKUP" "$TARGET"
    echo "Moved: $TARGET"
done < <(
    find "$COMPOSE_DIR" \
        -maxdepth 1 \
        -type f \
        -name 'compose.yaml.pre-vanilla-wotlk-*' \
        -print0
)

if [[ "$FOUND_BACKUP" -eq 0 ]]; then
    echo 'No pre-rename Compose backup remained in the active directory.'
fi

echo
echo '== Verify active Compose references =='

if grep -nE \
    'ahbot-template|blaine-ac-ahbot-template|azerothcore-wotlk-ahbot' \
    "$COMPOSE"
then
    fail 'Old identity remains in the active compose.yaml'
fi

grep -nE \
    'vanilla-wotlk|azerothcore-wotlk-vanilla' \
    "$COMPOSE"

echo
echo '== Verify old directories are absent =='

for PATHNAME in \
    "$ROOT/repositories/derived/azerothcore-wotlk-ahbot" \
    "$ROOT/linux/containers/ahbot-template" \
    "$ROOT/linux/runtime/ahbot-template" \
    "$ROOT/linux/databases/ahbot-template" \
    "$ROOT/linux/builds/ahbot-template"
do
    [[ ! -e "$PATHNAME" ]] ||
        fail "Old path still exists: $PATHNAME"

    echo "Absent: $PATHNAME"
done

echo
echo '== Validate renamed Compose configuration =='

[local-home-path] compose \
    --project-directory "$COMPOSE_DIR" \
    -p "$PROJECT" \
    -f "$COMPOSE" \
    config -q ||
    fail 'Renamed Compose configuration is invalid'

echo
echo '== Start Vanilla WotLK =='

[local-home-path] compose \
    --project-directory "$COMPOSE_DIR" \
    -p "$PROJECT" \
    -f "$COMPOSE" \
    up -d \
    --force-recreate \
    --no-build ||
    fail 'Vanilla WotLK startup failed'

echo
echo '== Wait for services =='

READY=0

for ATTEMPT in $(seq 1 180); do
    DB_HEALTH="$(
        [local-home-path] inspect \
            --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
            "$DATABASE" 2>/dev/null || true
    )"

    DBIMPORT_STATUS="$(
        [local-home-path] inspect \
            --format '{{.State.Status}}:{{.State.ExitCode}}' \
            "$DBIMPORT" 2>/dev/null || true
    )"

    CLIENTDATA_STATUS="$(
        [local-home-path] inspect \
            --format '{{.State.Status}}:{{.State.ExitCode}}' \
            "$CLIENTDATA" 2>/dev/null || true
    )"

    AUTH_STATUS="$(
        [local-home-path] inspect \
            --format '{{.State.Status}}' \
            "$AUTHSERVER" 2>/dev/null || true
    )"

    WORLD_STATUS="$(
        [local-home-path] inspect \
            --format '{{.State.Status}}' \
            "$WORLDSERVER" 2>/dev/null || true
    )"

    printf '\rDatabase=%-10s DB-import=%-10s Client-data=%-10s Auth=%-10s World=%-10s' \
        "$DB_HEALTH" \
        "$DBIMPORT_STATUS" \
        "$CLIENTDATA_STATUS" \
        "$AUTH_STATUS" \
        "$WORLD_STATUS"

    if [[ "$DB_HEALTH" == "healthy" &&
          "$DBIMPORT_STATUS" == "exited:0" &&
          "$CLIENTDATA_STATUS" == "exited:0" &&
          "$AUTH_STATUS" == "running" &&
          "$WORLD_STATUS" == "running" ]]; then
        READY=1
        break
    fi

    if [[ "$DBIMPORT_STATUS" == exited:* &&
          "$DBIMPORT_STATUS" != "exited:0" ]]; then
        echo
        fail "Database import failed: $DBIMPORT_STATUS"
    fi

    if [[ "$CLIENTDATA_STATUS" == exited:* &&
          "$CLIENTDATA_STATUS" != "exited:0" ]]; then
        echo
        fail "Client-data initialization failed: $CLIENTDATA_STATUS"
    fi

    sleep 5
done

echo

[[ "$READY" -eq 1 ]] ||
    fail 'Vanilla WotLK services did not reach the required state'

echo
echo '== Rename realm in database =='

[local-home-path] exec "$DATABASE" \
    sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
        UPDATE acore_auth.realmlist
        SET name = '\''Vanilla WotLK'\''
        WHERE id = 1;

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
    "' ||
    fail 'Could not update or verify the realm name'

echo
echo '== Verify new image identity =='

check_image() {
    local CONTAINER="$1"
    local IMAGE="$2"
    local RUNNING_ID
    local EXPECTED_ID

    RUNNING_ID="$(
        [local-home-path] inspect \
            --format '{{.Image}}' \
            "$CONTAINER"
    )"

    EXPECTED_ID="$(
        [local-home-path] image inspect \
            --format '{{.Id}}' \
            "$IMAGE"
    )"

    printf '%-48s %s\n' "$CONTAINER" "$RUNNING_ID"

    [[ "$RUNNING_ID" == "$EXPECTED_ID" ]] ||
        fail "$CONTAINER is not using $IMAGE"
}

check_image \
    "$DBIMPORT" \
    "${PROJECT}-db-import:${CORE_TAG}"

check_image \
    "$CLIENTDATA" \
    "${PROJECT}-client-data:${CORE_TAG}"

check_image \
    "$AUTHSERVER" \
    "${PROJECT}-authserver:${CORE_TAG}"

check_image \
    "$WORLDSERVER" \
    "${PROJECT}-worldserver:${CORE_TAG}"

echo
echo '== Verify AHBot remains configured =='

[local-home-path] exec "$WORLDSERVER" \
    grep -nE \
    '^[[:space:]]*AuctionHouseBot\.(EnableSeller|GUIDs)[[:space:]]*=' \
    /azerothcore/env/dist/etc/modules/mod_ahbot.conf ||
    fail 'Could not verify AHBot configuration'

[local-home-path] exec "$WORLDSERVER" \
    grep -Fxq \
    'AuctionHouseBot.EnableSeller = true' \
    /azerothcore/env/dist/etc/modules/mod_ahbot.conf ||
    fail 'AHBot seller setting changed unexpectedly'

[local-home-path] exec "$WORLDSERVER" \
    grep -Fxq \
    'AuctionHouseBot.GUIDs = 2,3,4' \
    /azerothcore/env/dist/etc/modules/mod_ahbot.conf ||
    fail 'AHBot GUID setting changed unexpectedly'

echo
echo '== Confirm old Docker identity is absent =='

if [local-home-path] ps -a \
    --format '{{.Names}}' |
    grep -Fq 'blaine-ac-ahbot-template'
then
    fail 'An old AHBot-template container remains'
fi

if [local-home-path] network ls \
    --format '{{.Name}}' |
    grep -Fq 'blaine-ac-ahbot-template'
then
    fail 'An old AHBot-template network remains'
fi

echo 'Old Docker project identity is absent.'

echo
echo '== Final Vanilla WotLK state =='

[local-home-path] compose \
    --project-directory "$COMPOSE_DIR" \
    -p "$PROJECT" \
    -f "$COMPOSE" \
    ps -a

echo
echo 'Vanilla WotLK rename and restart completed.'
echo 'Realm name:       Vanilla WotLK'
echo 'Technical slug:   vanilla-wotlk'
echo "Compose project:  $PROJECT"
echo "Source directory: $SOURCE"
BASH
```

### new message 37, block 1

Raw node: `8fb38a4e-4ab7-4064-a51f-b16d11224103`. Local paths withheld where present.

```text
== Verify renamed infrastructure ==
```

### new message 38, block 1

Raw node: `99051e06-ed5b-494d-aca7-0afde2a3c8cf`. Local paths withheld where present.

```text
Realm name:      Vanilla WotLK
Technical slug:  vanilla-wotlk
Compose project: blaine-ac-vanilla-wotlk
Source:          repositories/derived/azerothcore-wotlk-vanilla
```

### new message 38, block 2

Raw node: `99051e06-ed5b-494d-aca7-0afde2a3c8cf`. Local paths withheld where present.

```text
Database:         healthy
DB import:        exited 0
Client data init: exited 0
Authserver:       running
Worldserver:      running
AHBot seller:     enabled
AHBot GUIDs:      2,3,4
```

### new message 40, block 1

Raw node: `66b39c95-8ba3-4575-984e-11f8dc12d86e`. Local paths withheld where present.

```text
Realm name:      Faction Free
Technical slug:  faction-free
Compose project: blaine-ac-faction-free
Derived source:  azerothcore-wotlk-faction-free
```

### new message 40, block 2

Raw node: `66b39c95-8ba3-4575-984e-11f8dc12d86e`. Local paths withheld where present.

```bash
bash <<'BASH'
ROOT=[local-project-path]

PARENT_SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-vanilla"
PARENT_COMPOSE="$ROOT/linux/containers/vanilla-wotlk/compose.yaml"
PARENT_RUNTIME="$ROOT/linux/runtime/vanilla-wotlk"
PARENT_DATABASE="$ROOT/linux/databases/vanilla-wotlk"
PARENT_BUILD="$ROOT/linux/builds/vanilla-wotlk"

CHILD_SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-faction-free"
CHILD_COMPOSE="$ROOT/linux/containers/faction-free"
CHILD_RUNTIME="$ROOT/linux/runtime/faction-free"
CHILD_DATABASE="$ROOT/linux/databases/faction-free"
CHILD_BUILD="$ROOT/linux/builds/faction-free"

REMOTE=https://github.com/gitdalisar/mod-Faction-Free.git

echo
echo '== Vanilla WotLK parent =='

for PATHNAME in \
    "$PARENT_SOURCE" \
    "$PARENT_COMPOSE" \
    "$PARENT_RUNTIME" \
    "$PARENT_DATABASE" \
    "$PARENT_BUILD"
do
    if [[ -e "$PATHNAME" ]]; then
        stat -c '%F %U:%G %a %n' "$PATHNAME"
    else
        echo "MISSING: $PATHNAME"
    fi
done

echo
echo '== Faction Free destinations =='

for PATHNAME in \
    "$CHILD_SOURCE" \
    "$CHILD_COMPOSE" \
    "$CHILD_RUNTIME" \
    "$CHILD_DATABASE" \
    "$CHILD_BUILD"
do
    if [[ -e "$PATHNAME" ]]; then
        echo "ALREADY EXISTS: $PATHNAME"
    else
        echo "AVAILABLE: $PATHNAME"
    fi
done

echo
echo '== Vanilla source identity =='

git -C "$PARENT_SOURCE" remote -v 2>&1 || true

printf 'Core commit: '
git -C "$PARENT_SOURCE" rev-parse HEAD 2>&1 || true

printf 'AHBot commit: '
git -C "$PARENT_SOURCE/modules/mod-ah-bot-plus" rev-parse HEAD 2>&1 || true

echo
echo '== Eluna availability =='

if [[ -d "$PARENT_SOURCE/modules/mod-eluna/.git" ]]; then
    echo 'mod-eluna is already installed:'
    git -C "$PARENT_SOURCE/modules/mod-eluna" remote -v 2>&1 || true
    git -C "$PARENT_SOURCE/modules/mod-eluna" rev-parse HEAD 2>&1 || true
else
    echo 'mod-eluna is not installed in Vanilla WotLK.'
fi

echo
echo '== Faction Free remote HEAD =='

git ls-remote "$REMOTE" HEAD refs/heads/main 2>&1 || true

echo
echo '== Repository requirements visible remotely =='

TMP="$(mktemp -d /tmp/faction-free-preflight.XXXXXX)"

if git clone --depth 1 "$REMOTE" "$TMP/repo" >/dev/null 2>&1; then
    find "$TMP/repo" \
        -maxdepth 4 \
        -type f \
        \( -name '*.sql' \
        -o -name '*.dbc' \
        -o -name '*.lua' \
        -o -name '*.MPQ' \
        -o -name 'PlayerUpdates.cpp' \
        -o -name 'README.md' \) \
        -printf '%P\n' |
        sort

    printf '\nFetched commit: '
    git -C "$TMP/repo" rev-parse HEAD
else
    echo 'Could not inspect the remote repository.'
fi

rm -rf "$TMP"

echo
echo '== Existing client MPQ conflicts =='

find "$ROOT" \
    -maxdepth 8 \
    -type f \
    \( -iname 'Patch-F.MPQ' -o -iname 'patch-f.mpq' \) \
    -print 2>/dev/null |
    sort

echo
echo '== Parent storage footprint =='

du -sh \
    "$PARENT_SOURCE" \
    "$PARENT_RUNTIME" \
    "$PARENT_DATABASE" \
    "$PARENT_BUILD" \
    2>/dev/null || true

echo
echo '== Vanilla WotLK service state =='

[local-home-path] compose \
    --project-directory "$ROOT/linux/containers/vanilla-wotlk" \
    -p blaine-ac-vanilla-wotlk \
    -f "$PARENT_COMPOSE" \
    ps -a 2>&1 || true

echo
echo '== Faction Free preflight complete; no persistent changes made =='
BASH
```

### new message 42, block 1

Raw node: `d10f85fe-5438-442f-b03a-8949a7862e3a`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]
PARENT_SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-vanilla"
PARENT_RUNTIME="$ROOT/linux/runtime/vanilla-wotlk"
DATABASE=blaine-ac-vanilla-wotlk-database

FF_REMOTE=https://github.com/gitdalisar/mod-Faction-Free.git
FF_PIN=14c62fee2f97df3bb52b3ac5ffcc5686ec05a2fa
ALE_REMOTE=https://github.com/azerothcore/mod-ale.git

CURRENT_CPP="$PARENT_SOURCE/src/server/game/Entities/Player/PlayerUpdates.cpp"

fail() {
    echo
    echo "ERROR: $1" >&2
    exit 1
}

TMP="$(mktemp -d /tmp/faction-free-audit.XXXXXX)"
trap 'rm -rf "$TMP"' EXIT

FF="$TMP/mod-Faction-Free"
DIFF="$TMP/PlayerUpdates.diff"

echo
echo '== Verify Vanilla WotLK parent =='

[[ -d "$PARENT_SOURCE/.git" ]] ||
    fail "Missing parent source: $PARENT_SOURCE"

[[ -f "$CURRENT_CPP" ]] ||
    fail "Missing current PlayerUpdates.cpp: $CURRENT_CPP"

[local-home-path] inspect "$DATABASE" >/dev/null 2>&1 ||
    fail "Vanilla database container is missing: $DATABASE"

printf 'Core commit: '
git -C "$PARENT_SOURCE" rev-parse HEAD

printf 'Core status:\n'
git -C "$PARENT_SOURCE" status --short

echo
echo '== Clone exact Faction Free revision =='

git clone "$FF_REMOTE" "$FF"
git -C "$FF" checkout --detach "$FF_PIN"

ACTUAL_PIN="$(git -C "$FF" rev-parse HEAD)"
[[ "$ACTUAL_PIN" == "$FF_PIN" ]] ||
    fail "Faction Free pin mismatch: $ACTUAL_PIN"

printf 'Remote: '
git -C "$FF" remote get-url origin
printf 'Commit: '
git -C "$FF" rev-parse HEAD

FF_CPP="$FF/cpp/src/server/game/Entities/Player/PlayerUpdates.cpp"

[[ -f "$FF_CPP" ]] ||
    fail 'Faction Free PlayerUpdates.cpp is missing'

echo
echo '== PlayerUpdates.cpp compatibility surface =='

printf 'Current core file:  '
sha256sum "$CURRENT_CPP"

printf 'Faction Free file:  '
sha256sum "$FF_CPP"

set +e
diff -u \
    --label current-core/PlayerUpdates.cpp \
    --label faction-free/PlayerUpdates.cpp \
    "$CURRENT_CPP" \
    "$FF_CPP" > "$DIFF"
DIFF_STATUS=$?
set -e

case "$DIFF_STATUS" in
    0)
        echo 'Files are identical.'
        ;;
    1)
        echo 'Files differ.'
        ;;
    *)
        fail "diff failed with status $DIFF_STATUS"
        ;;
esac

printf 'Current lines:      '
wc -l < "$CURRENT_CPP"

printf 'Faction Free lines: '
wc -l < "$FF_CPP"

printf 'Diff lines:         '
wc -l < "$DIFF"

echo
echo 'Changed function regions:'
grep '^@@' "$DIFF" | head -n 100 || true

echo
echo 'Faction-related added/removed lines:'
grep -Ei \
    '^[+-].*(faction|reputation|language|hostile|friendly|pvp|mount|quest|item)' \
    "$DIFF" |
    head -n 160 || true

echo
echo 'First 220 lines of structural diff:'
sed -n '1,220p' "$DIFF"

echo
echo '== Current official Lua engine revision =='

git ls-remote "$ALE_REMOTE" HEAD refs/heads/master refs/heads/main

echo
echo '== Lua API calls used by Faction Free =='

grep -RhoE \
    '\b(Register[A-Za-z]+Event|CreateLuaEvent|PerformIngameSpawn|[A-Za-z]+:[A-Za-z][A-Za-z0-9_]*)\b' \
    "$FF/lua" |
    sort -u || true

echo
echo '== Faction Free asset inventory =='

find "$FF" \
    -type f \
    -not -path '*/.git/*' \
    -printf '%10s  %P\n' |
    sort -k2

echo
echo '== MPQ verification =='

find "$FF/mpq" \
    -maxdepth 1 \
    -type f \
    -print \
    -exec file {} \; \
    -exec sha256sum {} \;

echo
echo '== Replacement DBC comparison =='

for DBC in \
    Achievement.dbc \
    Faction.dbc \
    FactionTemplate.dbc
do
    FF_DBC="$FF/dbc/$DBC"
    LIVE_DBC="$PARENT_RUNTIME/data/dbc/$DBC"

    echo
    echo "-- $DBC --"

    [[ -f "$FF_DBC" ]] ||
        fail "Faction Free DBC is missing: $FF_DBC"

    if [[ -f "$LIVE_DBC" ]]; then
        sha256sum "$LIVE_DBC" "$FF_DBC"
        stat -c '%s bytes  %n' "$LIVE_DBC" "$FF_DBC"
    else
        echo "Parent runtime DBC not found at: $LIVE_DBC"
    fi
done

echo
echo '== Included SQL files =='

for SQL in \
    "$FF/sql/world/EntryChecker_RUN_FIRST.sql" \
    "$FF/sql/world/FactionFree.sql"
do
    echo
    echo "-- $(basename "$SQL") --"
    wc -l "$SQL"
    sed -n '1,220p' "$SQL"
done

echo
echo '== Live database collision audit =='

[local-home-path] exec "$DATABASE" \
    sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
        SELECT '\''creature_template 500000-500001'\'', COUNT(*)
          FROM acore_world.creature_template
         WHERE entry BETWEEN 500000 AND 500001;

        SELECT '\''gameobject_template 500000-500004'\'', COUNT(*)
          FROM acore_world.gameobject_template
         WHERE entry BETWEEN 500000 AND 500004;

        SELECT '\''broadcast_text 500000-500003'\'', COUNT(*)
          FROM acore_world.broadcast_text
         WHERE ID IN (500000,500001,500003);

        SELECT '\''npc_text 500000-500003'\'', COUNT(*)
          FROM acore_world.npc_text
         WHERE ID IN (500000,500001,500003);

        SELECT '\''creature GUID 5000000-5000019'\'', COUNT(*)
          FROM acore_world.creature
         WHERE guid BETWEEN 5000000 AND 5000019;

        SELECT '\''gameobject GUID 5000000-5000049'\'', COUNT(*)
          FROM acore_world.gameobject
         WHERE guid BETWEEN 5000000 AND 5000049;
    "'

echo
echo '== Exact conflicting rows, if any =='

[local-home-path] exec "$DATABASE" \
    sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
        SELECT '\''creature_template'\'', entry
          FROM acore_world.creature_template
         WHERE entry BETWEEN 500000 AND 500001;

        SELECT '\''gameobject_template'\'', entry
          FROM acore_world.gameobject_template
         WHERE entry BETWEEN 500000 AND 500004;

        SELECT '\''broadcast_text'\'', ID
          FROM acore_world.broadcast_text
         WHERE ID IN (500000,500001,500003);

        SELECT '\''npc_text'\'', ID
          FROM acore_world.npc_text
         WHERE ID IN (500000,500001,500003);

        SELECT '\''creature'\'', guid
          FROM acore_world.creature
         WHERE guid BETWEEN 5000000 AND 5000019;

        SELECT '\''gameobject'\'', guid
          FROM acore_world.gameobject
         WHERE guid BETWEEN 5000000 AND 5000049;
    "'

echo
echo '== Storage capacity before duplication =='

df -h "$ROOT"
df -B1 "$ROOT" |
    awk 'NR==2 {
        print "Available bytes: " $4
    }'

du -sh \
    "$PARENT_SOURCE" \
    "$PARENT_RUNTIME" \
    "$ROOT/linux/databases/vanilla-wotlk"

echo
echo '== Child destinations remain unused =='

for PATHNAME in \
    "$ROOT/repositories/derived/azerothcore-wotlk-faction-free" \
    "$ROOT/linux/containers/faction-free" \
    "$ROOT/linux/runtime/faction-free" \
    "$ROOT/linux/databases/faction-free" \
    "$ROOT/linux/builds/faction-free"
do
    if [[ -e "$PATHNAME" ]]; then
        echo "ALREADY EXISTS: $PATHNAME"
    else
        echo "AVAILABLE: $PATHNAME"
    fi
done

echo
echo '== Audit complete; no persistent changes made =='
BASH
```

### new message 43, block 1

Raw node: `49ac8837-847b-492d-9554-29c60bc31ddc`. Local paths withheld where present.

```bash
bash ~/Downloads/faction_free_compatibility_audit.sh \
  |& tee ~/Downloads/faction-free-audit-output.txt
```

### new message 45, block 1

Raw node: `88f27dd9-a964-4ca4-9784-38eae978b327`. Local paths withheld where present.

```bash
find ~/Downloads -maxdepth 1 \
  -iname 'faction_free_compatibility_audit*' \
  -printf '%p\n'
```

### new message 45, block 2

Raw node: `88f27dd9-a964-4ca4-9784-38eae978b327`. Local paths withheld where present.

```text
[local-home-path]
```

### new message 45, block 3

Raw node: `88f27dd9-a964-4ca4-9784-38eae978b327`. Local paths withheld where present.

```bash
bash ~/Downloads/faction_free_compatibility_audit.sh \
  |& tee ~/Downloads/faction-free-audit-output.txt
```

### new message 47, block 1

Raw node: `947977d1-efe8-4c96-98a0-026258926fa0`. Withheld credential/network/encoded payload block; refer to preserved source through authorized private recovery.


### new message 47, block 2

Raw node: `947977d1-efe8-4c96-98a0-026258926fa0`. Local paths withheld where present.

```text
== Verify Vanilla WotLK parent ==
```

### new message 48, block 1

Raw node: `1ae79e30-becc-484e-8d4e-5f421c0056e8`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]

PARENT="$ROOT/repositories/derived/azerothcore-wotlk-vanilla"
CHILD="$ROOT/repositories/derived/azerothcore-wotlk-faction-free"

CORE_PIN=34a8bd6655c02448d3da6195dcd00647f634dde3
AHBOT_PIN=1822d96072a5168a775551fa5017ec947c9fbf7b
ALE_PIN=9e5b8c66efeb383871ec58b925e47094c92cc8d5
FF_PIN=14c62fee2f97df3bb52b3ac5ffcc5686ec05a2fa

ALE_REMOTE=https://github.com/azerothcore/mod-ale.git
FF_REMOTE=https://github.com/gitdalisar/mod-Faction-Free.git

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Preflight =='

[[ -d "$PARENT/.git" ]] ||
    fail "Vanilla source is missing: $PARENT"

[[ ! -e "$CHILD" ]] ||
    fail "Faction Free source already exists: $CHILD"

[[ "$(git -C "$PARENT" rev-parse HEAD)" == "$CORE_PIN" ]] ||
    fail 'Vanilla core commit changed unexpectedly'

[[ -d "$PARENT/modules/mod-ah-bot-plus/.git" ]] ||
    fail 'Vanilla AHBot module is missing'

[[ "$(git -C "$PARENT/modules/mod-ah-bot-plus" rev-parse HEAD)" == "$AHBOT_PIN" ]] ||
    fail 'Vanilla AHBot module commit changed unexpectedly'

echo "Parent core:  $CORE_PIN"
echo "Parent AHBot: $AHBOT_PIN"

echo
echo '== Duplicate Vanilla source =='

mkdir -p "$CHILD"

rsync -a \
    --exclude='/replaced-modules/' \
    --info=progress2 \
    "$PARENT/" \
    "$CHILD/"

[[ ! -e "$CHILD/replaced-modules" ]] ||
    fail 'The quarantined wrong AHBot module was copied'

[[ "$(git -C "$CHILD" rev-parse HEAD)" == "$CORE_PIN" ]] ||
    fail 'Child core commit does not match Vanilla'

[[ "$(git -C "$CHILD/modules/mod-ah-bot-plus" rev-parse HEAD)" == "$AHBOT_PIN" ]] ||
    fail 'Child AHBot module does not match Vanilla'

echo
echo '== Add pinned ALE module =='

[[ ! -e "$CHILD/modules/mod-ale" ]] ||
    fail 'mod-ale already exists in child source'

git clone "$ALE_REMOTE" "$CHILD/modules/mod-ale"
git -C "$CHILD/modules/mod-ale" checkout --detach "$ALE_PIN"

[[ "$(git -C "$CHILD/modules/mod-ale" rev-parse HEAD)" == "$ALE_PIN" ]] ||
    fail 'ALE checkout is not at the required pin'

echo
echo '== Preserve pinned Faction Free upstream =='

FF_ROOT="$CHILD/custom/faction-free"
FF_UPSTREAM="$FF_ROOT/upstream"

mkdir -p "$FF_ROOT"

git clone "$FF_REMOTE" "$FF_UPSTREAM"
git -C "$FF_UPSTREAM" checkout --detach "$FF_PIN"

[[ "$(git -C "$FF_UPSTREAM" rev-parse HEAD)" == "$FF_PIN" ]] ||
    fail 'Faction Free checkout is not at the required pin'

echo
echo '== Apply targeted current-core C++ port =='

PLAYER_UPDATES="$CHILD/src/server/game/Entities/Player/PlayerUpdates.cpp"

python3 - "$PLAYER_UPDATES" <<'PY'
from pathlib import Path
import sys

path = Path(sys.argv[1])
text = path.read_text(encoding="utf-8")

old = """    case AREATEAM_ALLY:
        pvpInfo.IsInHostileArea =
            GetTeamId(true) != TEAM_ALLIANCE &&
            (sWorld->IsPvPRealm() || zone->flags & AREA_FLAG_CAPITAL);
        break;
    case AREATEAM_HORDE:
        pvpInfo.IsInHostileArea =
            GetTeamId(true) != TEAM_HORDE &&
            (sWorld->IsPvPRealm() || zone->flags & AREA_FLAG_CAPITAL);
        break;
    case AREATEAM_NONE:
"""

new = """    // Faction Free: opposing-faction capitals do not make players hostile.
    case AREATEAM_ALLY:
    case AREATEAM_HORDE:
        pvpInfo.IsInHostileArea = false;
        break;
    case AREATEAM_NONE:
"""

count = text.count(old)
if count != 1:
    raise SystemExit(
        f"Expected exactly one current-core faction hostility block; found {count}"
    )

path.write_text(text.replace(old, new, 1), encoding="utf-8")
PY

grep -n -A8 -B3 \
    'Faction Free: opposing-faction capitals' \
    "$PLAYER_UPDATES"

echo
echo '== Record source provenance =='

cat > "$FF_ROOT/PORT_NOTES.txt" <<EOF
Faction Free derived-server source

Parent server:
  Vanilla WotLK
  AzerothCore commit: $CORE_PIN

Inherited module:
  mod-ah-bot-plus
  Commit: $AHBOT_PIN

Lua engine:
  Repository: $ALE_REMOTE
  Commit: $ALE_PIN

Faction Free upstream:
  Repository: $FF_REMOTE
  Commit: $FF_PIN

C++ integration:
  The upstream PlayerUpdates.cpp was not copied.
  Only the opposing-capital hostility logic was ported into the current core.
EOF

echo
echo '== Verify resulting source =='

printf 'Core:         '
git -C "$CHILD" rev-parse HEAD

printf 'AHBot:        '
git -C "$CHILD/modules/mod-ah-bot-plus" rev-parse HEAD

printf 'ALE:          '
git -C "$CHILD/modules/mod-ale" rev-parse HEAD

printf 'Faction Free: '
git -C "$FF_UPSTREAM" rev-parse HEAD

echo
echo 'Root working-tree changes:'
git -C "$CHILD" status --short

echo
echo 'Faction Free source created successfully.'
echo "Source: $CHILD"
echo 'Vanilla WotLK was not stopped or modified.'
BASH
```

### new message 50, block 1

Raw node: `67672f74-35a5-4d74-a6d1-1c71d91a7e88`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]
CORE_TAG=34a8bd6655c0

PARENT_PROJECT=blaine-ac-vanilla-wotlk
PARENT_RUNTIME="$ROOT/linux/runtime/vanilla-wotlk"
PARENT_COMPOSE_DIR="$ROOT/linux/containers/vanilla-wotlk"
PARENT_COMPOSE="$PARENT_COMPOSE_DIR/compose.yaml"
PARENT_DATABASE="${PARENT_PROJECT}-database"
PARENT_IMAGE="${PARENT_PROJECT}-worldserver:${CORE_TAG}"

CHILD_PROJECT=blaine-ac-faction-free
CHILD_SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-faction-free"
CHILD_RUNTIME="$ROOT/linux/runtime/faction-free"
CHILD_COMPOSE_DIR="$ROOT/linux/containers/faction-free"
CHILD_COMPOSE="$CHILD_COMPOSE_DIR/compose.yaml"
CHILD_DATABASE="$ROOT/linux/databases/faction-free"
CHILD_BUILD="$ROOT/linux/builds/faction-free"
CHILD_SEED="$CHILD_DATABASE/seed"

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Preflight =='

[[ -d "$CHILD_SOURCE/.git" ]] ||
    fail "Faction Free source is missing: $CHILD_SOURCE"

[[ -d "$PARENT_RUNTIME" ]] ||
    fail "Vanilla runtime is missing: $PARENT_RUNTIME"

[[ -f "$PARENT_COMPOSE" ]] ||
    fail "Vanilla Compose file is missing: $PARENT_COMPOSE"

[local-home-path] inspect "$PARENT_DATABASE" >/dev/null 2>&1 ||
    fail "Vanilla database container is missing: $PARENT_DATABASE"

[local-home-path] image inspect "$PARENT_IMAGE" >/dev/null 2>&1 ||
    fail "Vanilla worldserver image is missing: $PARENT_IMAGE"

for DESTINATION in \
    "$CHILD_RUNTIME" \
    "$CHILD_COMPOSE_DIR" \
    "$CHILD_DATABASE" \
    "$CHILD_BUILD"
do
    [[ ! -e "$DESTINATION" ]] ||
        fail "Destination already exists: $DESTINATION"
done

echo 'Faction Free destinations are available.'

echo
echo '== Verify Vanilla WotLK remains healthy =='

VANILLA_DB_HEALTH="$(
    [local-home-path] inspect \
        --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$PARENT_DATABASE"
)"

[[ "$VANILLA_DB_HEALTH" == "healthy" ]] ||
    fail "Vanilla database is not healthy: $VANILLA_DB_HEALTH"

VANILLA_WORLD_STATUS="$(
    [local-home-path] inspect \
        --format '{{.State.Status}}' \
        "${PARENT_PROJECT}-worldserver"
)"

[[ "$VANILLA_WORLD_STATUS" == "running" ]] ||
    fail "Vanilla worldserver is not running: $VANILLA_WORLD_STATUS"

echo 'Vanilla WotLK is healthy and remains online.'

echo
echo '== Copy Vanilla runtime into isolated Faction Free runtime =='

mkdir -p "$CHILD_RUNTIME"
chmod 0777 "$CHILD_RUNTIME"

[local-home-path] run --rm \
    --user 1000:1000 \
    --entrypoint /usr/bin/env \
    -v "$PARENT_RUNTIME:/source:ro" \
    -v "$CHILD_RUNTIME:/destination" \
    "$PARENT_IMAGE" \
    bash -lc '
        set -eu

        cp -a \
            --no-preserve=ownership \
            /source/. \
            /destination/

        rm -rf \
            /destination/logs/* \
            /destination/temp/*

        mkdir -p \
            /destination/logs \
            /destination/temp
    ' ||
    fail 'Runtime duplication failed'

chmod 0755 "$CHILD_RUNTIME"

grep -Fxq \
    'AuctionHouseBot.EnableSeller = true' \
    "$CHILD_RUNTIME/etc/modules/mod_ahbot.conf" ||
    fail 'AHBot seller configuration was not preserved'

grep -Fxq \
    'AuctionHouseBot.GUIDs = 2,3,4' \
    "$CHILD_RUNTIME/etc/modules/mod_ahbot.conf" ||
    fail 'AHBot GUID configuration was not preserved'

echo 'Runtime duplicated and AHBot configuration preserved.'

echo
echo '== Create independent database seed dumps =='

mkdir -p \
    "$CHILD_DATABASE/mysql" \
    "$CHILD_SEED"

for DB_NAME in \
    acore_auth \
    acore_characters \
    acore_world
do
    OUTPUT="$CHILD_SEED/${DB_NAME}.sql.gz"

    echo "Dumping $DB_NAME ..."

    [local-home-path] exec \
        -e DB_NAME="$DB_NAME" \
        "$PARENT_DATABASE" \
        sh -lc '
            exec mysqldump \
                -uroot \
                -p"$MYSQL_ROOT_PASSWORD" \
                --single-transaction \
                --quick \
                --routines \
                --events \
                --triggers \
                --hex-blob \
                --set-gtid-purged=OFF \
                "$DB_NAME"
        ' |
        gzip -1 > "$OUTPUT"

    [[ -s "$OUTPUT" ]] ||
        fail "Database dump is empty: $OUTPUT"

    gzip -t "$OUTPUT" ||
        fail "Database dump is corrupt: $OUTPUT"

    stat -c '%s bytes  %n' "$OUTPUT"
done

echo
echo '== Create Faction Free Compose definition =='

mkdir -p "$CHILD_COMPOSE_DIR"

cp -a \
    "$PARENT_COMPOSE_DIR/." \
    "$CHILD_COMPOSE_DIR/"

python3 - "$CHILD_COMPOSE" <<'PY'
from pathlib import Path
import re
import sys

path = Path(sys.argv[1])
text = path.read_text(encoding="utf-8")

replacements = (
    ("blaine-ac-vanilla-wotlk", "blaine-ac-faction-free"),
    ("azerothcore-wotlk-vanilla", "azerothcore-wotlk-faction-free"),
    ("vanilla-wotlk", "faction-free"),
    ('"127.0.0.1:3724:3724"', '"127.0.0.1:3725:3724"'),
    ('"127.0.0.1:8085:8085"', '"127.0.0.1:8086:8085"'),
)

for old, new in replacements:
    if old not in text:
        raise SystemExit(f"Expected Compose value is missing: {old}")
    text = text.replace(old, new)

text = re.sub(
    r"(?m)^[ \t]+cache_(?:from|to):[ \t]*\n"
    r"[ \t]+-[ \t]+type=local,[^\n]*\n",
    "",
    text,
)

obsolete = (
    "blaine-ac-vanilla-wotlk",
    "azerothcore-wotlk-vanilla",
    "vanilla-wotlk",
    "cache_from:",
    "cache_to:",
)

for value in obsolete:
    if value in text:
        raise SystemExit(f"Obsolete Compose value remains: {value}")

path.write_text(text, encoding="utf-8")
PY

[local-home-path] compose \
    --project-directory "$CHILD_COMPOSE_DIR" \
    -p "$CHILD_PROJECT" \
    -f "$CHILD_COMPOSE" \
    config -q ||
    fail 'Faction Free Compose definition is invalid'

echo 'Faction Free Compose definition is valid.'

echo
echo '== Create fresh build area =='

mkdir -p \
    "$CHILD_BUILD/logs" \
    "$CHILD_BUILD/manifests"

cat > "$CHILD_BUILD/manifests/server-definition.txt" <<'EOF'
Server name: Faction Free
Technical slug: faction-free
Compose project: blaine-ac-faction-free

Parent:
  Vanilla WotLK

AzerothCore:
  34a8bd6655c02448d3da6195dcd00647f634dde3

Inherited AHBot:
  1822d96072a5168a775551fa5017ec947c9fbf7b

ALE:
  9e5b8c66efeb383871ec58b925e47094c92cc8d5

Faction Free upstream:
  14c62fee2f97df3bb52b3ac5ffcc5686ec05a2fa

Ports:
  Authserver host port: 3725
  Worldserver host port: 8086

Database:
  Independent logical seed copied from Vanilla WotLK
EOF

echo
echo '== Verify isolation =='

grep -nE \
    '^(name:|[[:space:]]+container_name:|[[:space:]]+image:|[[:space:]]+context:|[[:space:]]+ports:|[[:space:]]+- "127\.0\.0\.1:)' \
    "$CHILD_COMPOSE"

if grep -Eq \
    'blaine-ac-vanilla-wotlk|azerothcore-wotlk-vanilla|runtime/vanilla-wotlk|databases/vanilla-wotlk|builds/vanilla-wotlk' \
    "$CHILD_COMPOSE"
then
    fail 'Faction Free Compose still references Vanilla WotLK'
fi

echo
echo '== Faction Free destinations =='

du -sh \
    "$CHILD_SOURCE" \
    "$CHILD_RUNTIME" \
    "$CHILD_DATABASE" \
    "$CHILD_BUILD"

echo
echo '== Vanilla WotLK remains running =='

[local-home-path] compose \
    --project-directory "$PARENT_COMPOSE_DIR" \
    -p "$PARENT_PROJECT" \
    -f "$PARENT_COMPOSE" \
    ps -a

echo
echo '== Faction Free remains stopped =='

[local-home-path] compose \
    --project-directory "$CHILD_COMPOSE_DIR" \
    -p "$CHILD_PROJECT" \
    -f "$CHILD_COMPOSE" \
    ps -a

echo
echo 'Faction Free infrastructure duplication completed.'
echo "Source:   $CHILD_SOURCE"
echo "Runtime:  $CHILD_RUNTIME"
echo "Database: $CHILD_DATABASE"
echo "Compose:  $CHILD_COMPOSE"
echo "Build:    $CHILD_BUILD"
echo 'Faction Free is intentionally stopped pending asset and database integration.'
BASH
```

### new message 52, block 1

Raw node: `1fea72b2-6c5b-4ec3-97f9-5d58a3146ed8`. Local paths withheld where present.

```text
Vanilla WotLK
Faction Free
```

### new message 52, block 2

Raw node: `1fea72b2-6c5b-4ec3-97f9-5d58a3146ed8`. Local paths withheld where present.

```text
Shared authserver — port 3724
Shared acore_auth database
Shared player accounts
Shared realm list
```

### new message 52, block 3

Raw node: `1fea72b2-6c5b-4ec3-97f9-5d58a3146ed8`. Local paths withheld where present.

```text
Vanilla WotLK
├── independent acore_world
├── independent acore_characters
├── independent worldserver
└── worldserver port 8085

Faction Free
├── independent acore_world
├── independent acore_characters
├── independent worldserver
└── worldserver port 8086
```

### new message 52, block 4

Raw node: `1fea72b2-6c5b-4ec3-97f9-5d58a3146ed8`. Local paths withheld where present.

```text
ID  Realm
1   Vanilla WotLK
2   Faction Free
```

### new message 54, block 1

Raw node: `3dc2c9a9-70fb-48f9-bef1-2ff632fbd8a0`. Local paths withheld where present.

```bash
bash <<'BASH'
ROOT=[local-project-path]

CHILD_SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-faction-free"
CHILD_RUNTIME="$ROOT/linux/runtime/faction-free"
CHILD_COMPOSE="$ROOT/linux/containers/faction-free"
CHILD_DATABASE="$ROOT/linux/databases/faction-free"
CHILD_BUILD="$ROOT/linux/builds/faction-free"

echo
echo '== Current partial state =='

for PATHNAME in \
    "$CHILD_SOURCE" \
    "$CHILD_RUNTIME" \
    "$CHILD_COMPOSE" \
    "$CHILD_DATABASE" \
    "$CHILD_BUILD"
do
    if [[ -e "$PATHNAME" ]]; then
        stat -c '%F %U:%G %a %n' "$PATHNAME"
    else
        echo "ABSENT: $PATHNAME"
    fi
done

echo
echo '== Remove only partial runtime copy =='

if [[ -d "$CHILD_RUNTIME" ]]; then
    rm -rf --one-file-system "$CHILD_RUNTIME"
    echo "Removed: $CHILD_RUNTIME"
else
    echo 'No partial runtime directory existed.'
fi

echo
echo '== Verify derived source remains intact =='

git -C "$CHILD_SOURCE" rev-parse HEAD

git -C "$CHILD_SOURCE/modules/mod-ah-bot-plus" rev-parse HEAD
git -C "$CHILD_SOURCE/modules/mod-ale" rev-parse HEAD
git -C "$CHILD_SOURCE/custom/faction-free/upstream" rev-parse HEAD

grep -n -A5 -B2 \
    'Faction Free: opposing-faction capitals' \
    "$CHILD_SOURCE/src/server/game/Entities/Player/PlayerUpdates.cpp"

echo
echo '== Verify Vanilla WotLK remains online =='

[local-home-path] compose \
    --project-directory "$ROOT/linux/containers/vanilla-wotlk" \
    -p blaine-ac-vanilla-wotlk \
    -f "$ROOT/linux/containers/vanilla-wotlk/compose.yaml" \
    ps -a

echo
echo 'Recovery complete.'
echo 'Faction Free source preserved.'
echo 'Partial runtime removed.'
echo 'No database or Compose child should exist yet.'
BASH
```

### new message 54, block 2

Raw node: `3dc2c9a9-70fb-48f9-bef1-2ff632fbd8a0`. Local paths withheld where present.

```text
Shared:
  acore_auth
  authserver on 3724
  account credentials
  realmlist

Vanilla WotLK:
  acore_world
  acore_characters
  worldserver on 8085

Faction Free:
  independent acore_world
  independent acore_characters
  worldserver on 8086
```

### new message 55, block 1

Raw node: `b62f6f6c-5106-4f81-9400-58a34cbdebc8`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]
RUNTIME="$ROOT/linux/runtime/faction-free"
IMAGE=blaine-ac-vanilla-wotlk-worldserver:34a8bd6655c0

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Verify cleanup target =='

[[ "$RUNTIME" == "$ROOT/linux/runtime/faction-free" ]] ||
    fail 'Unexpected cleanup path'

if [[ ! -d "$RUNTIME" ]]; then
    echo 'Faction Free runtime is already absent.'
    exit 0
fi

stat -c '%F %U:%G %a %n' "$RUNTIME"

echo
echo '== Remove protected runtime contents through Docker =='

[local-home-path] run --rm \
    --user 0:0 \
    --entrypoint /usr/bin/env \
    -v "$RUNTIME:/target" \
    "$IMAGE" \
    bash -lc '
        set -eu
        find /target -mindepth 1 -delete
    ' ||
    fail 'Docker cleanup failed'

echo
echo '== Remove empty runtime directory =='

rmdir "$RUNTIME" ||
    fail 'Runtime directory is not empty after Docker cleanup'

echo
echo '== Verify corrected state =='

[[ ! -e "$RUNTIME" ]] ||
    fail 'Faction Free runtime still exists'

for PATHNAME in \
    "$ROOT/linux/containers/faction-free" \
    "$ROOT/linux/databases/faction-free" \
    "$ROOT/linux/builds/faction-free"
do
    if [[ -e "$PATHNAME" ]]; then
        echo "UNEXPECTEDLY EXISTS: $PATHNAME"
    else
        echo "Absent: $PATHNAME"
    fi
done

echo
echo 'Faction Free partial runtime is fully removed.'
echo 'Faction Free derived source remains preserved.'
BASH
```

### new message 57, block 1

Raw node: `f597c83d-d745-4a2b-bce9-29d466875437`. Local paths withheld where present.

```text
Vanilla WotLK: running and unchanged
Faction Free source: preserved
Faction Free runtime: absent
Faction Free database: absent
Faction Free Compose project: absent
Faction Free build area: absent
```

### new message 57, block 2

Raw node: `f597c83d-d745-4a2b-bce9-29d466875437`. Withheld credential/network/encoded payload block; refer to preserved source through authorized private recovery.


### new message 59, block 1

Raw node: `0c253e7f-8c97-45da-af8e-6e9e65568d26`. Local paths withheld where present.

```text
== Verify current state ==
```

### new message 59, block 2

Raw node: `0c253e7f-8c97-45da-af8e-6e9e65568d26`. Local paths withheld where present.

```text
== Shared-auth architecture census complete ==
```

### new message 60, block 1

Raw node: `b64eed42-b06d-4f18-931d-023e15ffa955`. Withheld credential/network/encoded payload block; refer to preserved source through authorized private recovery.


### new message 61, block 1

Raw node: `8a58bc99-0788-428e-aca2-64b620f9f8e5`. Local paths withheld where present.

```text
Vanilla data/maps, mmaps, vmaps, etc. — shared read-only
Faction Free DBC directory              — independent overlay
Faction Free configuration              — independent
Faction Free world/character databases  — independent
Authentication/accounts/realm list      — shared
```

### new message 61, block 2

Raw node: `8a58bc99-0788-428e-aca2-64b620f9f8e5`. Withheld credential/network/encoded payload block; refer to preserved source through authorized private recovery.


### new message 62, block 1

Raw node: `a13578d6-eb19-4514-b7d4-5ec8dc3bc581`. Local paths withheld where present.

```bash
bash <<'BASH'
```

### new message 64, block 1

Raw node: `d8360a40-1e3b-4c49-b966-3bf790ed7fdd`. Local paths withheld where present.

```text
(1)(deck@steamdeck ~)$ 3bash <<'BASH'
```

### new message 66, block 1

Raw node: `96e7c465-9891-46f3-a7cd-b003b292cf96`. Local paths withheld where present.

```bash
fc -s 3bash=bash
```

### new message 67, block 1

Raw node: `9704a9d0-9dca-4467-bc6e-4f45cb32b33e`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]

RUNTIME="$ROOT/linux/runtime/faction-free"
UPSTREAM="$ROOT/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/upstream"
IMAGE=blaine-ac-vanilla-wotlk-worldserver:34a8bd6655c0

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Verify partial runtime state =='

[[ -d "$RUNTIME/etc" ]] ||
    fail "Faction Free configuration is missing: $RUNTIME/etc"

[[ -d "$RUNTIME/data/dbc" ]] ||
    fail "Faction Free DBC directory is missing: $RUNTIME/data/dbc"

[[ -d "$UPSTREAM/dbc" ]] ||
    fail "Faction Free upstream DBC directory is missing: $UPSTREAM/dbc"

for PATHNAME in \
    "$ROOT/linux/databases/faction-free" \
    "$ROOT/linux/containers/faction-free" \
    "$ROOT/linux/builds/faction-free"
do
    [[ ! -e "$PATHNAME" ]] ||
        fail "Unexpected later-stage destination already exists: $PATHNAME"
done

echo 'Partial runtime is present; later stages remain absent.'

echo
echo '== Install DBC overlay through Docker =='

[local-home-path] run --rm \
    --user 0:0 \
    --entrypoint /usr/bin/env \
    -v "$RUNTIME:/runtime" \
    -v "$UPSTREAM:/faction-free:ro" \
    "$IMAGE" \
    bash -lc '
        set -eu

        mkdir -p /runtime/data/dbc

        for dbc in \
            Achievement.dbc \
            Faction.dbc \
            FactionTemplate.dbc
        do
            cp \
                "/faction-free/dbc/$dbc" \
                "/runtime/data/dbc/$dbc"

            chmod 0644 "/runtime/data/dbc/$dbc"
        done
    ' ||
    fail 'Docker could not install the Faction Free DBC files'

echo
echo '== Configure RealmID 2 through Docker =='

[local-home-path] run --rm \
    --user 0:0 \
    --entrypoint /usr/bin/env \
    -v "$RUNTIME:/runtime" \
    "$IMAGE" \
    bash -lc '
        set -eu

        CONF=/runtime/etc/worldserver.conf

        grep -Eq \
            "^[[:space:]]*RealmID[[:space:]]*=" \
            "$CONF"

        grep -Eq \
            "^[[:space:]]*WorldServerPort[[:space:]]*=[[:space:]]*8085" \
            "$CONF"

        sed -i -E \
            "s/^[[:space:]]*RealmID[[:space:]]*=.*/RealmID = 2/" \
            "$CONF"

        chmod 0644 "$CONF"

        grep -Eq \
            "^[[:space:]]*RealmID[[:space:]]*=[[:space:]]*2" \
            "$CONF"
    ' ||
    fail 'Docker could not configure RealmID 2'

echo
echo '== Verify Faction Free runtime =='

for DBC in \
    Achievement.dbc \
    Faction.dbc \
    FactionTemplate.dbc
do
    TARGET="$RUNTIME/data/dbc/$DBC"
    SOURCE="$UPSTREAM/dbc/$DBC"

    cmp -s "$TARGET" "$SOURCE" ||
        fail "$DBC does not match Faction Free upstream"

    sha256sum "$TARGET"
done

grep -E \
    '^[[:space:]]*(RealmID|WorldServerPort)[[:space:]]*=' \
    "$RUNTIME/etc/worldserver.conf"

grep -Fx \
    'AuctionHouseBot.EnableSeller = true' \
    "$RUNTIME/etc/modules/mod_ahbot.conf"

grep -Fx \
    'AuctionHouseBot.GUIDs = 2,3,4' \
    "$RUNTIME/etc/modules/mod_ahbot.conf"

echo
echo 'Faction Free runtime repair completed.'
echo 'RealmID: 2'
echo 'Container world port: 8085'
echo 'Future host world port: 8086'
echo
echo 'No database, Compose project, build, or realm-list entry was created.'
BASH
```

### new message 69, block 1

Raw node: `614cea6e-70ee-4442-b79b-c3d9f3363788`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]

PARENT_DATABASE=blaine-ac-vanilla-wotlk-database
CHILD_DATABASE="$ROOT/linux/databases/faction-free"
CHILD_MYSQL="$CHILD_DATABASE/mysql"
CHILD_INITDB="$CHILD_DATABASE/initdb"

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Verify database seed destination =='

[[ ! -e "$CHILD_DATABASE" ]] ||
    fail "Faction Free database destination already exists: $CHILD_DATABASE"

[local-home-path] inspect "$PARENT_DATABASE" >/dev/null 2>&1 ||
    fail "Vanilla database container is missing: $PARENT_DATABASE"

HEALTH="$(
    [local-home-path] inspect \
        --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$PARENT_DATABASE"
)"

[[ "$HEALTH" == "healthy" ]] ||
    fail "Vanilla database is not healthy: $HEALTH"

echo 'Vanilla database is healthy.'

echo
echo '== Create Faction Free database directories =='

mkdir -p \
    "$CHILD_MYSQL" \
    "$CHILD_INITDB"

# MySQL runs through Docker user-namespace remapping and must be able
# to initialize this otherwise empty directory.
chmod 0777 "$CHILD_MYSQL"

echo
echo '== Export independent realm databases =='

for DB_NAME in \
    acore_characters \
    acore_world
do
    case "$DB_NAME" in
        acore_characters)
            PREFIX=10
            ;;
        acore_world)
            PREFIX=20
            ;;
        *)
            fail "Unexpected database name: $DB_NAME"
            ;;
    esac

    OUTPUT="$CHILD_INITDB/${PREFIX}-${DB_NAME}.sql.gz"

    echo "Exporting $DB_NAME ..."

    [local-home-path] exec \
        -e DB_NAME="$DB_NAME" \
        "$PARENT_DATABASE" \
        sh -lc '
            exec mysqldump \
                -uroot \
                -p"$MYSQL_ROOT_PASSWORD" \
                --databases "$DB_NAME" \
                --single-transaction \
                --quick \
                --routines \
                --events \
                --triggers \
                --hex-blob \
                --set-gtid-purged=OFF
        ' |
        gzip -1 > "$OUTPUT"

    [[ -s "$OUTPUT" ]] ||
        fail "Database export is empty: $OUTPUT"

    gzip -t "$OUTPUT" ||
        fail "Database export failed integrity verification: $OUTPUT"

    stat -c '%s bytes  %U:%G  %a  %n' "$OUTPUT"
done

echo
echo '== Verify seed contents =='

for ARCHIVE in "$CHILD_INITDB"/*.sql.gz; do
    echo
    echo "-- $(basename "$ARCHIVE") --"

    gzip -cd "$ARCHIVE" |
        grep -m1 -E '^CREATE DATABASE|^USE ' ||
        fail "Database declaration was not found in $ARCHIVE"
done

echo
echo '== Database seed footprint =='

du -sh "$CHILD_DATABASE"

echo
echo 'Faction Free database seed created successfully.'
echo "MySQL data directory: $CHILD_MYSQL"
echo "Initialization files: $CHILD_INITDB"
echo
echo 'No database container was started.'
echo 'No shared authentication data was copied or modified.'
echo 'Vanilla WotLK remained online.'
BASH
```

### new message 69, block 2

Raw node: `614cea6e-70ee-4442-b79b-c3d9f3363788`. Local paths withheld where present.

```text
Shared:      acore_auth and login accounts
Vanilla:     its own acore_world and acore_characters
Faction Free: its own copied acore_world and acore_characters
```

### new message 71, block 1

Raw node: `2962ac7b-962c-4fbc-b1e2-a57e953f5de2`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]
DATABASE="$ROOT/linux/databases/faction-free"
INITDB="$DATABASE/initdb"

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Verify existing Faction Free database exports =='

for ARCHIVE in \
    "$INITDB/10-acore_characters.sql.gz" \
    "$INITDB/20-acore_world.sql.gz"
do
    [[ -s "$ARCHIVE" ]] ||
        fail "Missing or empty archive: $ARCHIVE"

    gzip -t "$ARCHIVE" ||
        fail "Corrupt gzip archive: $ARCHIVE"

    echo
    echo "-- $(basename "$ARCHIVE") --"

    python3 - "$ARCHIVE" <<'PY'
import gzip
import sys

path = sys.argv[1]
declaration = None

with gzip.open(path, "rt", encoding="utf-8", errors="replace") as handle:
    for line in handle:
        if line.startswith("CREATE DATABASE") or line.startswith("USE "):
            declaration = line.rstrip()
            break

if declaration is None:
    raise SystemExit(f"No database declaration found in {path}")

print(declaration)
PY

    stat -c '%s bytes  %U:%G  %a  %n' "$ARCHIVE"
done

echo
echo '== Database seed footprint =='

du -sh "$DATABASE"

echo
echo 'Faction Free database seed is valid.'
echo 'Both independent realm databases were exported successfully.'
echo 'No database container has been started.'
echo 'Shared authentication data remains unchanged.'
BASH
```

### new message 73, block 1

Raw node: `564fdc48-0c13-4c4f-ae2b-ae05c58d50b1`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]
SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-faction-free"
ALE="$SOURCE/modules/mod-ale"
FF_LUA="$SOURCE/custom/faction-free/upstream/lua"

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Verify pinned sources =='

[[ -d "$ALE/.git" ]] ||
    fail "ALE module is missing: $ALE"

[[ -d "$FF_LUA" ]] ||
    fail "Faction Free Lua directory is missing: $FF_LUA"

printf 'ALE pin: '
git -C "$ALE" rev-parse HEAD

printf 'Faction Free pin: '
git -C "$SOURCE/custom/faction-free/upstream" rev-parse HEAD

echo
echo '== ALE module file structure =='

find "$ALE" \
    -maxdepth 4 \
    -type f \
    -printf '%P\n' |
    sort |
    sed -n '1,240p'

echo
echo '== ALE build and runtime path declarations =='

grep -RInE \
    'lua|script|Script|directory|Directory|path|Path|conf|Config' \
    "$ALE/CMakeLists.txt" \
    "$ALE"/src \
    "$ALE"/conf \
    "$ALE"/data \
    2>/dev/null |
    sed -n '1,260p' ||
    true

echo
echo '== ALE configuration templates =='

find "$ALE" \
    -type f \
    \( -iname '*.conf*' -o -iname '*config*' \) \
    -print0 |
while IFS= read -r -d '' FILE; do
    echo
    echo "-- $FILE --"
    sed -n '1,220p' "$FILE"
done

echo
echo '== Required Lua API implementations =='

for API in \
    RegisterCreatureGossipEvent \
    GossipMenuAddItem \
    GossipSendMenu \
    Teleport
do
    echo
    echo "-- $API --"

    grep -RIn \
        --exclude-dir=.git \
        "$API" \
        "$ALE" |
        sed -n '1,80p' ||
        true
done

echo
echo '== Faction Free Lua scripts =='

for FILE in "$FF_LUA"/*.lua; do
    echo
    echo "-- $FILE --"
    sed -n '1,260p' "$FILE"
done

echo
echo 'ALE integration audit complete.'
echo 'No files or services were changed.'
BASH
```

### new message 74, block 1

Raw node: `f9b6ecc5-d875-4c54-8afc-72074095f5af`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]
SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-faction-free"
ALE="$SOURCE/modules/mod-ale"
LUA_DIR="$SOURCE/custom/faction-free/upstream/lua"

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Verify source files =='

for FILE in \
    "$LUA_DIR/FactionFreeTeleports_Gnome.lua" \
    "$LUA_DIR/FactionFreeTeleports_Goblin.lua"
do
    [[ -f "$FILE" ]] ||
        fail "Missing Lua file: $FILE"
done

METHODS="$ALE/src/LuaEngine/methods/PlayerMethods.h"

[[ -f "$METHODS" ]] ||
    fail "ALE PlayerMethods source is missing: $METHODS"

echo
echo '== ALE GossipSendMenu implementation =='

sed -n '3655,3690p' "$METHODS"

echo
echo '== Complete Lua registration and menu-call audit =='

for FILE in \
    "$LUA_DIR/FactionFreeTeleports_Gnome.lua" \
    "$LUA_DIR/FactionFreeTeleports_Goblin.lua"
do
    echo
    echo "-- $(basename "$FILE") --"

    wc -l "$FILE"

    echo
    echo 'Relevant identifiers:'

    grep -nE \
        'creatureID|MenuId|menuid|GossipSendMenu|RegisterCreatureGossipEvent' \
        "$FILE" ||
        true

    echo
    echo 'Final 80 lines:'

    tail -n 80 "$FILE"
done

echo
echo '== Exact uppercase MenuId definitions =='

if grep -RInE \
    '^[[:space:]]*(local[[:space:]]+)?MenuId[[:space:]]*=' \
    "$LUA_DIR"
then
    echo 'An explicit MenuId definition exists.'
else
    echo 'No explicit MenuId definition exists.'
fi

echo
echo 'Targeted ALE/Lua audit complete.'
echo 'No files or services were changed.'
BASH
```

### new message 75, block 1

Raw node: `dbfa3ed1-7cf4-499c-8d55-baedc623f94d`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]
SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-faction-free"

UPSTREAM="$SOURCE/custom/faction-free/upstream/lua"
PORTED_ROOT="$SOURCE/custom/faction-free/ported"
PORTED="$PORTED_ROOT/lua"
NOTES="$PORTED_ROOT/LUA_PORT_NOTES.txt"

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Verify Lua port destination =='

[[ -d "$UPSTREAM" ]] ||
    fail "Upstream Lua directory is missing: $UPSTREAM"

[[ ! -e "$PORTED_ROOT" ]] ||
    fail "Ported Lua destination already exists: $PORTED_ROOT"

for NAME in \
    FactionFreeTeleports_Gnome.lua \
    FactionFreeTeleports_Goblin.lua
do
    [[ -f "$UPSTREAM/$NAME" ]] ||
        fail "Missing upstream Lua script: $NAME"
done

echo 'Upstream scripts are present and the port destination is unused.'

echo
echo '== Create corrected ported copies =='

mkdir -p "$PORTED"

python3 - "$UPSTREAM" "$PORTED" <<'PY'
from pathlib import Path
import sys

source_dir = Path(sys.argv[1])
target_dir = Path(sys.argv[2])

names = [
    "FactionFreeTeleports_Gnome.lua",
    "FactionFreeTeleports_Goblin.lua",
]

for name in names:
    source = source_dir / name
    target = target_dir / name

    text = source.read_text(encoding="utf-8")

    replacements = {
        "player:GossipSendMenu(500001, object, MenuId)":
            "player:GossipSendMenu(500001, object)",
        "player:GossipSendMenu(500000, object, MenuId)":
            "player:GossipSendMenu(500000, object)",
        "player:GossipSendMenu(500003,object,MenuId)":
            "player:GossipSendMenu(500003, object)",
    }

    changed = 0

    for old, new in replacements.items():
        count = text.count(old)

        if count:
            text = text.replace(old, new)
            changed += count

    if changed != 2:
        raise SystemExit(
            f"{name}: expected exactly 2 GossipSendMenu repairs; "
            f"made {changed}"
        )

    if "MenuId" in text:
        raise SystemExit(
            f"{name}: uppercase MenuId remains after repair"
        )

    target.write_text(text, encoding="utf-8")

    print(f"{name}: repaired {changed} calls")
PY

chmod 0644 "$PORTED"/*.lua

echo
echo '== Record port rationale =='

cat > "$NOTES" <<'EOF'
Faction Free Lua port notes

Upstream source:
  gitdalisar/mod-Faction-Free
  commit 14c62fee2f97df3bb52b3ac5ffcc5686ec05a2fa

ALE source:
  azerothcore/mod-ale
  commit 9e5b8c66efeb383871ec58b925e47094c92cc8d5

Repair applied:
  Removed the undefined third argument MenuId from four
  Player:GossipSendMenu calls across the two Lua scripts.

Reason:
  ALE requires menu_id only when the gossip sender is a Player.
  These scripts pass the creature gossip object as the sender.
  The two-argument form is therefore the correct ALE API form.

The pinned upstream checkout remains unchanged.
EOF

echo
echo '== Verify upstream remains unchanged =='

git -C "$SOURCE/custom/faction-free/upstream" status --short

[[ -z "$(
    git -C "$SOURCE/custom/faction-free/upstream" status --short
)" ]] ||
    fail 'Pinned Faction Free upstream checkout was modified'

echo
echo '== Verify corrected Lua calls =='

for FILE in "$PORTED"/*.lua; do
    echo
    echo "-- $(basename "$FILE") --"

    grep -nE \
        'GossipSendMenu|RegisterCreatureGossipEvent' \
        "$FILE"

    if grep -q 'MenuId' "$FILE"; then
        fail "Undefined MenuId remains in $FILE"
    fi
done

echo
echo '== Ported file hashes =='

sha256sum "$PORTED"/*.lua "$NOTES"

echo
echo 'Faction Free Lua port created successfully.'
echo "Corrected scripts: $PORTED"
echo 'Pinned upstream files remain unchanged.'
echo 'No runtime, database, container, or realm-list state was changed.'
BASH
```

### new message 77, block 1

Raw node: `08ec75c3-3338-4cd5-88cc-6e6df6ae9314`. Local paths withheld where present.

```text
== Verify Lua port destination ==
```

### new message 77, block 2

Raw node: `08ec75c3-3338-4cd5-88cc-6e6df6ae9314`. Local paths withheld where present.

```text
Faction Free Lua port created successfully.
```

### new message 79, block 1

Raw node: `39cf0805-defc-47f1-9916-67f0b9d3243b`. Local paths withheld where present.

```text
BASH
```

### new message 79, block 2

Raw node: `39cf0805-defc-47f1-9916-67f0b9d3243b`. Local paths withheld where present.

```text
(deck@steamdeck ~)$
```

### new message 79, block 3

Raw node: `39cf0805-defc-47f1-9916-67f0b9d3243b`. Local paths withheld where present.

```text
>
```

### new message 79, block 4

Raw node: `39cf0805-defc-47f1-9916-67f0b9d3243b`. Local paths withheld where present.

```text
BASH
```

### new message 79, block 5

Raw node: `39cf0805-defc-47f1-9916-67f0b9d3243b`. Local paths withheld where present.

```text
== Verify Lua port destination ==
```

### new message 81, block 1

Raw node: `2d6ba34f-8bdb-44f6-b1db-3bdb4f66d5c1`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]
PORTED="$ROOT/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported"

echo '== Existing ported files =='
find "$PORTED" -maxdepth 3 -type f -printf '%P\n' | sort

echo
echo '== Remaining undefined MenuId references =='
grep -RIn 'MenuId' "$PORTED" || true

echo
echo '== GossipSendMenu calls =='
grep -RIn 'GossipSendMenu' "$PORTED" || true

echo
echo '== Registration lines =='
grep -RIn 'RegisterCreatureGossipEvent' "$PORTED" || true

echo
echo '== Port notes =='
if [[ -f "$PORTED/LUA_PORT_NOTES.txt" ]]; then
    cat "$PORTED/LUA_PORT_NOTES.txt"
else
    echo 'LUA_PORT_NOTES.txt is missing.'
fi

echo
echo '== File hashes =='
find "$PORTED" -type f -print0 | sort -z | xargs -0 sha256sum
BASH
```

### new message 83, block 1

Raw node: `9a611ef5-0e11-45a2-8102-b1c8501113a5`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]
ALE="$ROOT/repositories/derived/azerothcore-wotlk-faction-free/modules/mod-ale"

echo '== Registration implementation =='

grep -RIn \
    --exclude-dir=.git \
    'RegisterCreatureGossipEvent' \
    "$ALE/src" |
    sed -n '1,120p'

echo
echo '== Event storage and dispatch references =='

grep -RInE \
    --exclude-dir=.git \
    'CreatureGossip|GOSSIP_EVENT|GossipEvent|CREATURE_EVENT_ON_GOSSIP' \
    "$ALE/src" |
    sed -n '1,260p'

echo
echo '== Binding container operations =='

grep -RInE \
    --exclude-dir=.git \
    'push_back|emplace_back|insert|overwrite|erase|clear|operator\[\]' \
    "$ALE/src/LuaEngine" |
    grep -Ei \
    'event|binding|gossip|creature' |
    sed -n '1,220p' ||
    true

echo
echo 'ALE multi-handler audit complete.'
echo 'No files or services were changed.'
BASH
```

### new message 84, block 1

Raw node: `05519718-c6d8-4981-86d3-0111583cdd5e`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]

SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-faction-free"
ALE="$SOURCE/modules/mod-ale"
PORTED="$SOURCE/custom/faction-free/ported/lua"
RUNTIME="$ROOT/linux/runtime/faction-free"

IMAGE=blaine-ac-vanilla-wotlk-worldserver:34a8bd6655c0

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Verify ALE runtime inputs =='

[[ -d "$ALE/conf" ]] ||
    fail "ALE configuration directory is missing: $ALE/conf"

[[ -d "$PORTED" ]] ||
    fail "Corrected Lua directory is missing: $PORTED"

[[ -d "$RUNTIME/etc/modules" ]] ||
    fail "Faction Free module configuration directory is missing"

for LUA_FILE in \
    FactionFreeTeleports_Gnome.lua \
    FactionFreeTeleports_Goblin.lua
do
    [[ -f "$PORTED/$LUA_FILE" ]] ||
        fail "Corrected Lua script is missing: $LUA_FILE"

    if grep -q 'MenuId' "$PORTED/$LUA_FILE"; then
        fail "Undefined MenuId remains in $LUA_FILE"
    fi
done

mapfile -t ALE_CONFIGS < <(
    grep -Rl \
        --include='*.conf.dist' \
        '^ALE.Enabled = true$' \
        "$ALE/conf"
)

[[ "${#ALE_CONFIGS[@]}" -eq 1 ]] ||
    fail "Expected exactly one ALE configuration template; found ${#ALE_CONFIGS[@]}"

ALE_CONFIG="${ALE_CONFIGS[0]}"
ALE_CONFIG_NAME="$(basename "$ALE_CONFIG" .dist)"
RUNTIME_CONFIG="$RUNTIME/etc/modules/$ALE_CONFIG_NAME"

echo "ALE template: $ALE_CONFIG"
echo "Runtime config: $RUNTIME_CONFIG"

[[ ! -e "$RUNTIME_CONFIG" ]] ||
    fail "ALE runtime configuration already exists: $RUNTIME_CONFIG"

echo
echo '== Install ALE scripts and configuration =='

[local-home-path] run --rm \
    --user 0:0 \
    --entrypoint /usr/bin/env \
    -v "$PORTED:/ported:ro" \
    -v "$ALE_CONFIG:/ale-config:ro" \
    -v "$RUNTIME:/runtime" \
    "$IMAGE" \
    bash -lc '
        set -eu

        mkdir -p \
            /runtime/lua_scripts \
            /runtime/etc/modules

        cp /ported/FactionFreeTeleports_Gnome.lua \
            /runtime/lua_scripts/FactionFreeTeleports_Gnome.lua

        cp /ported/FactionFreeTeleports_Goblin.lua \
            /runtime/lua_scripts/FactionFreeTeleports_Goblin.lua

        cp /ale-config \
            "/runtime/etc/modules/'"$ALE_CONFIG_NAME"'"

        chmod 0644 \
            /runtime/lua_scripts/FactionFreeTeleports_Gnome.lua \
            /runtime/lua_scripts/FactionFreeTeleports_Goblin.lua \
            "/runtime/etc/modules/'"$ALE_CONFIG_NAME"'"
    ' ||
    fail 'Could not install ALE runtime files'

echo
echo '== Verify installed Lua scripts =='

for LUA_FILE in \
    FactionFreeTeleports_Gnome.lua \
    FactionFreeTeleports_Goblin.lua
do
    SOURCE_FILE="$PORTED/$LUA_FILE"
    RUNTIME_FILE="$RUNTIME/lua_scripts/$LUA_FILE"

    cmp -s "$SOURCE_FILE" "$RUNTIME_FILE" ||
        fail "Runtime copy differs from corrected source: $LUA_FILE"

    echo
    echo "-- $LUA_FILE --"

    sha256sum "$RUNTIME_FILE"

    grep -nE \
        'GossipSendMenu|RegisterCreatureGossipEvent' \
        "$RUNTIME_FILE"
done

echo
echo '== Verify ALE configuration =='

grep -Fx \
    'ALE.Enabled = true' \
    "$RUNTIME_CONFIG"

grep -Fx \
    'ALE.ScriptPath = "lua_scripts"' \
    "$RUNTIME_CONFIG"

grep -Fx \
    'ALE.AutoReload = false' \
    "$RUNTIME_CONFIG"

echo
echo '== Installed runtime files =='

find \
    "$RUNTIME/lua_scripts" \
    "$RUNTIME/etc/modules" \
    -maxdepth 1 \
    -type f \
    \( -name 'FactionFreeTeleports_*.lua' -o -name "$ALE_CONFIG_NAME" \) \
    -printf '%M %u:%g %s bytes  %p\n' |
    sort

echo
echo 'Faction Free ALE runtime integration completed.'
echo "Lua directory: $RUNTIME/lua_scripts"
echo "ALE configuration: $RUNTIME_CONFIG"
echo
echo 'No container was built or started.'
echo 'No database or realm-list state was changed.'
BASH
```

### new message 84, block 2

Raw node: `05519718-c6d8-4981-86d3-0111583cdd5e`. Local paths withheld where present.

```text
/azerothcore/env/dist/lua_scripts
```

### new message 86, block 1

Raw node: `e762164f-ebf1-4239-b9e8-d40fdd4c2543`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]

VANILLA_COMPOSE="$ROOT/linux/containers/vanilla-wotlk"
VANILLA_BUILD="$ROOT/linux/builds/vanilla-wotlk"
VANILLA_RUNTIME="$ROOT/linux/runtime/vanilla-wotlk"
VANILLA_SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-vanilla"

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Verify Vanilla deployment inputs =='

[[ -f "$VANILLA_COMPOSE/compose.yaml" ]] ||
    fail "Vanilla compose.yaml is missing"

[[ -d "$VANILLA_BUILD" ]] ||
    fail "Vanilla build directory is missing"

[[ -d "$VANILLA_RUNTIME" ]] ||
    fail "Vanilla runtime directory is missing"

[[ -d "$VANILLA_SOURCE" ]] ||
    fail "Vanilla source directory is missing"

echo 'Vanilla deployment inputs are present.'

echo
echo '== Vanilla Compose files =='

find "$VANILLA_COMPOSE" \
    -maxdepth 2 \
    -type f \
    -printf '%P\n' |
    sort

for FILE in \
    "$VANILLA_COMPOSE/compose.yaml" \
    "$VANILLA_COMPOSE/.env"
do
    if [[ -f "$FILE" ]]; then
        echo
        echo "-- $FILE --"
        sed -n '1,320p' "$FILE"
    fi
done

echo
echo '== Vanilla build files =='

find "$VANILLA_BUILD" \
    -maxdepth 3 \
    -type f \
    -printf '%P\n' |
    sort

while IFS= read -r FILE; do
    echo
    echo "-- $FILE --"
    sed -n '1,280p' "$FILE"
done < <(
    find "$VANILLA_BUILD" \
        -maxdepth 3 \
        -type f \
        \( \
            -iname 'Dockerfile*' \
            -o -iname '*.sh' \
            -o -iname '*.yaml' \
            -o -iname '*.yml' \
            -o -iname '*.env' \
        \) |
        sort
)

echo
echo '== Active Vanilla service definitions =='

[local-home-path] compose \
    --project-directory "$VANILLA_COMPOSE" \
    -f "$VANILLA_COMPOSE/compose.yaml" \
    config \
    --services

echo
echo '== Active Vanilla networks =='

[local-home-path] network inspect \
    blaine-ac-vanilla-wotlk-network \
    --format '
Name: {{.Name}}
Driver: {{.Driver}}
Internal: {{.Internal}}
Scope: {{.Scope}}
Labels:
{{range $key, $value := .Labels}}  {{$key}}={{$value}}
{{end}}'

echo
echo '== Active Vanilla container images and networks =='

for CONTAINER in \
    blaine-ac-vanilla-wotlk-database \
    blaine-ac-vanilla-wotlk-db-import \
    blaine-ac-vanilla-wotlk-authserver \
    blaine-ac-vanilla-wotlk-worldserver
do
    if [local-home-path] inspect "$CONTAINER" >/dev/null 2>&1; then
        echo
        echo "-- $CONTAINER --"

        [local-home-path] inspect "$CONTAINER" \
            --format 'Image={{.Config.Image}}
Status={{.State.Status}}
{{range $name, $network := .NetworkSettings.Networks}}Network={{$name}} Aliases={{json $network.Aliases}}
{{end}}'
    fi
done

echo
echo 'Vanilla deployment audit complete.'
echo 'No files, images, containers, networks, or databases were changed.'
BASH
```

### new message 87, block 1

Raw node: `92280930-9ba7-485a-b4c6-2b73090bc935`. Withheld credential/network/encoded payload block; refer to preserved source through authorized private recovery.


### new message 89, block 1

Raw node: `9b70d3e3-7aaa-4362-9331-ed641dd60630`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]

COMPOSE_DIR="$ROOT/linux/containers/faction-free"
COMPOSE_FILE="$COMPOSE_DIR/compose.yaml"
BUILD_DIR="$ROOT/linux/builds/faction-free"

DB_IMAGE=blaine-ac-faction-free-db-import:34a8bd6655c0-ah1822d96072a5-ale9e5b8c66efeb-ff14c62fee2f97
WORLD_IMAGE=blaine-ac-faction-free-worldserver:34a8bd6655c0-ah1822d96072a5-ale9e5b8c66efeb-ff14c62fee2f97

TIMESTAMP="$(date +%Y%m%d-%H%M%S)"
LOG="$BUILD_DIR/faction-free-build-$TIMESTAMP.log"

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Verify build inputs =='

[[ -f "$COMPOSE_FILE" ]] ||
    fail "Faction Free compose.yaml is missing"

[[ -d "$BUILD_DIR" ]] ||
    fail "Faction Free build directory is missing"

[[ -d "$ROOT/repositories/derived/azerothcore-wotlk-faction-free/modules/mod-ale" ]] ||
    fail 'ALE module is missing from the Faction Free source'

[[ -d "$ROOT/repositories/derived/azerothcore-wotlk-faction-free/modules/mod-ah-bot-plus" ]] ||
    fail 'AHBot module is missing from the Faction Free source'

echo 'Build inputs are present.'
echo "Build log: $LOG"

echo
echo '== Build Faction Free images =='

[local-home-path] compose \
    --project-directory "$COMPOSE_DIR" \
    -f "$COMPOSE_FILE" \
    build \
    --progress plain \
    db-import \
    worldserver \
    2>&1 |
    tee "$LOG" ||
    fail "Faction Free image build failed; inspect $LOG"

echo
echo '== Verify resulting images =='

for IMAGE in \
    "$DB_IMAGE" \
    "$WORLD_IMAGE"
do
    [local-home-path] image inspect "$IMAGE" >/dev/null 2>&1 ||
        fail "Expected image was not created: $IMAGE"

    [local-home-path] image inspect "$IMAGE" \
        --format 'Image={{index .RepoTags 0}}
ID={{.Id}}
Created={{.Created}}
Size={{.Size}} bytes'
done

echo
echo '== Verify worldserver image installation =='

[local-home-path] run --rm \
    --entrypoint /usr/bin/env \
    "$WORLD_IMAGE" \
    bash -lc '
        set -eu

        echo "Worldserver executable:"
        find /azerothcore/env/dist \
            -type f \
            -name worldserver \
            -perm -0100 \
            -print

        echo
        echo "Installed module configuration templates:"
        find /azerothcore/env/dist/etc \
            -maxdepth 3 \
            -type f \
            \( \
                -iname "*ale*.conf*" \
                -o -iname "*ahbot*.conf*" \
                -o -iname "*ah-bot*.conf*" \
            \) \
            -print |
            sort

        test -x /azerothcore/env/dist/bin/worldserver

        find /azerothcore/env/dist/etc \
            -maxdepth 3 \
            -type f \
            -iname "*ale*.conf*" |
            grep -q .

        find /azerothcore/env/dist/etc \
            -maxdepth 3 \
            -type f \
            \( -iname "*ahbot*.conf*" -o -iname "*ah-bot*.conf*" \) |
            grep -q .
    ' ||
    fail 'Built worldserver image is missing its executable or module configuration templates'

echo
echo 'Faction Free images built and verified successfully.'
echo "Build log: $LOG"
echo
echo 'No containers were started.'
echo 'No database was initialized.'
echo 'No realm-list entry was created.'
BASH
```

### new message 91, block 1

Raw node: `9bb5ccfa-293d-4195-a7c6-e26f3d6421eb`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]
COMPOSE="$ROOT/linux/containers/faction-free/compose.yaml"
BACKUP="$COMPOSE.pre-cache-fix-$(date +%Y%m%d-%H%M%S)"

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Verify current cache configuration =='

[[ -f "$COMPOSE" ]] ||
    fail "Compose file is missing: $COMPOSE"

CACHE_TO_COUNT="$(
    grep -c '^[[:space:]]*cache_to:' "$COMPOSE" || true
)"

[[ "$CACHE_TO_COUNT" -eq 2 ]] ||
    fail "Expected exactly two cache_to blocks; found $CACHE_TO_COUNT"

echo "Unsupported cache_to blocks found: $CACHE_TO_COUNT"

echo
echo '== Back up and remove unsupported cache exports =='

cp -a "$COMPOSE" "$BACKUP"

python3 - "$COMPOSE" <<'PY'
from pathlib import Path
import sys

path = Path(sys.argv[1])
lines = path.read_text(encoding="utf-8").splitlines(keepends=True)

result = []
removed_blocks = 0
index = 0

while index < len(lines):
    line = lines[index]

    if line.lstrip().startswith("cache_to:"):
        indent = len(line) - len(line.lstrip())
        removed_blocks += 1
        index += 1

        while index < len(lines):
            next_line = lines[index]
            stripped = next_line.strip()

            if not stripped:
                index += 1
                continue

            next_indent = len(next_line) - len(next_line.lstrip())

            if next_indent > indent:
                index += 1
                continue

            break

        continue

    result.append(line)
    index += 1

if removed_blocks != 2:
    raise SystemExit(
        f"Expected to remove 2 cache_to blocks; removed {removed_blocks}"
    )

path.write_text("".join(result), encoding="utf-8")
print(f"Removed cache_to blocks: {removed_blocks}")
PY

echo
echo '== Validate corrected Compose file =='

if grep -q '^[[:space:]]*cache_to:' "$COMPOSE"; then
    fail 'A cache_to declaration remains'
fi

[local-home-path] compose \
    --project-directory "$(dirname "$COMPOSE")" \
    -f "$COMPOSE" \
    config \
    --quiet ||
    fail 'Corrected Compose file failed validation'

echo
echo '== Confirm services =='

[local-home-path] compose \
    --project-directory "$(dirname "$COMPOSE")" \
    -f "$COMPOSE" \
    config \
    --services

echo
echo 'Faction Free Compose cache configuration repaired.'
echo "Backup: $BACKUP"
echo
echo 'No images were built.'
echo 'No containers were started.'
echo 'No databases or realm-list entries were changed.'
BASH
```

### new message 93, block 1

Raw node: `4a50517c-7cd5-47dd-a2a0-284d3d7e02cb`. Local paths withheld where present.

```bash
--project-directory "$(dirname "$COMPOSE")" \
```

### new message 93, block 2

Raw node: `4a50517c-7cd5-47dd-a2a0-284d3d7e02cb`. Local paths withheld where present.

```text
Ctrl+C
```

### new message 93, block 3

Raw node: `4a50517c-7cd5-47dd-a2a0-284d3d7e02cb`. Local paths withheld where present.

```text
(deck@steamdeck ~)$
```

### new message 95, block 1

Raw node: `13eab0da-277d-4616-96ba-e577fb252988`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]
COMPOSE_DIR="$ROOT/linux/containers/faction-free"
COMPOSE="$COMPOSE_DIR/compose.yaml"

echo '== Current cache declarations =='
grep -nE 'cache_(from|to):' "$COMPOSE" || echo 'No cache declarations present.'

echo
echo '== Compose validation =='
[local-home-path] compose \
    --project-directory "$COMPOSE_DIR" \
    -f "$COMPOSE" \
    config \
    --quiet

echo 'Compose validation: passed'

echo
echo '== Services =='
[local-home-path] compose \
    --project-directory "$COMPOSE_DIR" \
    -f "$COMPOSE" \
    config \
    --services

echo
echo '== Available cache-fix backups =='
find "$COMPOSE_DIR" \
    -maxdepth 1 \
    -type f \
    -name 'compose.yaml.pre-cache-fix-*' \
    -printf '%TY-%Tm-%Td %TH:%TM:%TS  %f\n' |
    sort || true

echo
echo 'Faction Free Compose file is ready for another build attempt.'
BASH
```

### new message 97, block 1

Raw node: `9dd0cfcf-609a-40e7-a2d1-d83252d5b18b`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]
COMPOSE_DIR="$ROOT/linux/containers/faction-free"
COMPOSE_FILE="$COMPOSE_DIR/compose.yaml"
BUILD_DIR="$ROOT/linux/builds/faction-free"

DB_IMAGE=blaine-ac-faction-free-db-import:34a8bd6655c0-ah1822d96072a5-ale9e5b8c66efeb-ff14c62fee2f97
WORLD_IMAGE=blaine-ac-faction-free-worldserver:34a8bd6655c0-ah1822d96072a5-ale9e5b8c66efeb-ff14c62fee2f97

LOG="$BUILD_DIR/faction-free-build-$(date +%Y%m%d-%H%M%S).log"

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Verify corrected build configuration =='

[[ -f "$COMPOSE_FILE" ]] ||
    fail "Compose file is missing: $COMPOSE_FILE"

if grep -qE '^[[:space:]]*cache_(from|to):' "$COMPOSE_FILE"; then
    fail 'Unsupported cache configuration remains in compose.yaml'
fi

[local-home-path] compose \
    --project-directory "$COMPOSE_DIR" \
    -f "$COMPOSE_FILE" \
    config \
    --quiet ||
    fail 'Compose validation failed'

echo 'Compose validation passed.'
echo "Build log: $LOG"

echo
echo '== Build Faction Free images =='

[local-home-path] compose \
    --progress plain \
    --project-directory "$COMPOSE_DIR" \
    -f "$COMPOSE_FILE" \
    build \
    db-import \
    worldserver \
    2>&1 |
    tee "$LOG" ||
    fail "Faction Free image build failed; inspect $LOG"

echo
echo '== Verify resulting images =='

for IMAGE in \
    "$DB_IMAGE" \
    "$WORLD_IMAGE"
do
    [local-home-path] image inspect "$IMAGE" >/dev/null 2>&1 ||
        fail "Expected image was not created: $IMAGE"

    echo
    [local-home-path] image inspect "$IMAGE" \
        --format 'Image={{index .RepoTags 0}}
ID={{.Id}}
Created={{.Created}}
Size={{.Size}} bytes'
done

echo
echo 'Faction Free images built successfully.'
echo "Build log: $LOG"
echo
echo 'No containers were started.'
echo 'No database was initialized.'
echo 'No realm-list entry was created.'
BASH
```

### new message 99, block 1

Raw node: `94600375-070b-4a3e-8a19-bc9a465b2329`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]

COMPOSE_DIR="$ROOT/linux/containers/faction-free"
COMPOSE_FILE="$COMPOSE_DIR/compose.yaml"
DATABASE_DIR="$ROOT/linux/databases/faction-free"
MYSQL_DIR="$DATABASE_DIR/mysql"
INITDB_DIR="$DATABASE_DIR/initdb"

DATABASE_CONTAINER=blaine-ac-faction-free-database

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Verify database initialization inputs =='

[[ -f "$COMPOSE_FILE" ]] ||
    fail "Faction Free Compose file is missing"

[[ -d "$MYSQL_DIR" ]] ||
    fail "Faction Free MySQL directory is missing"

for SEED in \
    "$INITDB_DIR/10-acore_characters.sql.gz" \
    "$INITDB_DIR/20-acore_world.sql.gz"
do
    [[ -s "$SEED" ]] ||
        fail "Database seed is missing or empty: $SEED"

    gzip -t "$SEED" ||
        fail "Database seed is corrupt: $SEED"
done

if [local-home-path] inspect "$DATABASE_CONTAINER" >/dev/null 2>&1; then
    fail "Faction Free database container already exists: $DATABASE_CONTAINER"
fi

if find "$MYSQL_DIR" -mindepth 1 -print -quit | grep -q .; then
    fail "Faction Free MySQL directory is not empty: $MYSQL_DIR"
fi

echo 'Database seeds are valid.'
echo 'Faction Free MySQL directory is empty.'

echo
echo '== Start Faction Free database initialization =='

[local-home-path] compose \
    --project-directory "$COMPOSE_DIR" \
    -f "$COMPOSE_FILE" \
    up \
    -d \
    --no-build \
    realm-database ||
    fail 'Could not start the Faction Free database container'

echo
echo '== Wait for database health =='

HEALTH='starting'

for ATTEMPT in $(seq 1 180); do
    STATE="$(
        [local-home-path] inspect \
            --format '{{.State.Status}}' \
            "$DATABASE_CONTAINER"
    )"

    HEALTH="$(
        [local-home-path] inspect \
            --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}none{{end}}' \
            "$DATABASE_CONTAINER"
    )"

    printf 'Attempt %03d: state=%s health=%s\n' \
        "$ATTEMPT" "$STATE" "$HEALTH"

    if [[ "$HEALTH" == "healthy" ]]; then
        break
    fi

    if [[ "$STATE" == "exited" || "$HEALTH" == "unhealthy" ]]; then
        echo
        echo '== Database failure logs =='
        [local-home-path] logs \
            --tail 240 \
            "$DATABASE_CONTAINER" || true

        fail "Faction Free database initialization failed"
    fi

    sleep 5
done

[[ "$HEALTH" == "healthy" ]] || {
    echo
    echo '== Database timeout logs =='
    [local-home-path] logs \
        --tail 240 \
        "$DATABASE_CONTAINER" || true

    fail 'Faction Free database did not become healthy'
}

echo
echo '== Verify initialized schemas =='

[local-home-path] exec \
    "$DATABASE_CONTAINER" \
    sh -lc '
        set -eu

        mysql \
            -uroot \
            -p"$MYSQL_ROOT_PASSWORD" \
            -Nse "
                SELECT
                    TABLE_SCHEMA,
                    COUNT(*) AS table_count
                FROM information_schema.tables
                WHERE TABLE_SCHEMA IN (
                    '\''acore_characters'\'',
                    '\''acore_world'\''
                )
                GROUP BY TABLE_SCHEMA
                ORDER BY TABLE_SCHEMA;
            "
    '

echo
echo '== Verify copied character state =='

CHARACTER_TOTAL="$(
    [local-home-path] exec \
        "$DATABASE_CONTAINER" \
        sh -lc '
            mysql \
                -uroot \
                -p"$MYSQL_ROOT_PASSWORD" \
                -Nse "
                    SELECT COUNT(*)
                    FROM acore_characters.characters;
                "
        '
)"

AHBOT_GUIDS="$(
    [local-home-path] exec \
        "$DATABASE_CONTAINER" \
        sh -lc '
            mysql \
                -uroot \
                -p"$MYSQL_ROOT_PASSWORD" \
                -Nse "
                    SELECT GROUP_CONCAT(guid ORDER BY guid)
                    FROM acore_characters.characters
                    WHERE account = 2
                      AND guid IN (2,3,4);
                "
        '
)"

echo "Character rows: $CHARACTER_TOTAL"
echo "AHBot GUIDs: $AHBOT_GUIDS"

[[ "$AHBOT_GUIDS" == "2,3,4" ]] ||
    fail "Expected AHBot GUIDs 2,3,4; found: $AHBOT_GUIDS"

echo
echo '== Container status =='

[local-home-path] ps \
    --filter "name=^/${DATABASE_CONTAINER}$" \
    --format 'Name={{.Names}}  Status={{.Status}}  Image={{.Image}}'

echo
echo 'Faction Free database initialized successfully.'
echo 'Independent acore_world: present'
echo 'Independent acore_characters: present'
echo 'AHBot character GUIDs: 2,3,4'
echo
echo 'The Faction Free db-import service was not run.'
echo 'The Faction Free worldserver was not started.'
echo 'Shared authentication and the realm list were not modified.'
BASH
```

### new message 101, block 1

Raw node: `68390002-f39d-4ddc-aa5b-4b0a8b9ad3cc`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]

COMPOSE_DIR="$ROOT/linux/containers/faction-free"
COMPOSE_FILE="$COMPOSE_DIR/compose.yaml"

DATABASE_CONTAINER=blaine-ac-faction-free-database
IMPORT_CONTAINER=blaine-ac-faction-free-db-import

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Verify db-import prerequisites =='

[[ -f "$COMPOSE_FILE" ]] ||
    fail "Faction Free Compose file is missing"

DATABASE_HEALTH="$(
    [local-home-path] inspect \
        --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$DATABASE_CONTAINER"
)"

[[ "$DATABASE_HEALTH" == "healthy" ]] ||
    fail "Faction Free database is not healthy: $DATABASE_HEALTH"

if [local-home-path] inspect "$IMPORT_CONTAINER" >/dev/null 2>&1; then
    IMPORT_STATE="$(
        [local-home-path] inspect \
            --format '{{.State.Status}}' \
            "$IMPORT_CONTAINER"
    )"

    fail "db-import container already exists with state: $IMPORT_STATE"
fi

echo 'Faction Free database is healthy.'
echo 'db-import container does not yet exist.'

echo
echo '== Start Faction Free db-import =='

[local-home-path] compose \
    --project-directory "$COMPOSE_DIR" \
    -f "$COMPOSE_FILE" \
    up \
    -d \
    --no-build \
    --no-deps \
    db-import ||
    fail 'Could not start the Faction Free db-import service'

echo
echo '== Wait for db-import completion =='

STATE=running
EXIT_CODE=''

for ATTEMPT in $(seq 1 180); do
    STATE="$(
        [local-home-path] inspect \
            --format '{{.State.Status}}' \
            "$IMPORT_CONTAINER"
    )"

    EXIT_CODE="$(
        [local-home-path] inspect \
            --format '{{.State.ExitCode}}' \
            "$IMPORT_CONTAINER"
    )"

    printf 'Attempt %03d: state=%s exit=%s\n' \
        "$ATTEMPT" "$STATE" "$EXIT_CODE"

    if [[ "$STATE" == "exited" ]]; then
        break
    fi

    sleep 5
done

if [[ "$STATE" != "exited" ]]; then
    echo
    echo '== db-import timeout logs =='
    [local-home-path] logs \
        --tail 300 \
        "$IMPORT_CONTAINER" || true

    fail 'Faction Free db-import did not finish'
fi

echo
echo '== db-import logs =='

[local-home-path] logs \
    --tail 300 \
    "$IMPORT_CONTAINER"

[[ "$EXIT_CODE" == "0" ]] ||
    fail "Faction Free db-import exited with code $EXIT_CODE"

echo
echo '== Verify database remains healthy =='

DATABASE_HEALTH="$(
    [local-home-path] inspect \
        --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$DATABASE_CONTAINER"
)"

[[ "$DATABASE_HEALTH" == "healthy" ]] ||
    fail "Faction Free database is no longer healthy: $DATABASE_HEALTH"

echo "Database health: $DATABASE_HEALTH"

echo
echo '== Verify realm database schemas =='

[local-home-path] exec \
    "$DATABASE_CONTAINER" \
    sh -lc '
        mysql \
            -uroot \
            -p"$MYSQL_ROOT_PASSWORD" \
            -Nse "
                SELECT
                    TABLE_SCHEMA,
                    COUNT(*)
                FROM information_schema.tables
                WHERE TABLE_SCHEMA IN (
                    '\''acore_characters'\'',
                    '\''acore_world'\''
                )
                GROUP BY TABLE_SCHEMA
                ORDER BY TABLE_SCHEMA;
            "
    '

echo
echo 'Faction Free db-import completed successfully.'
echo 'The worldserver was not started.'
echo 'Faction Free custom SQL was not yet applied.'
echo 'The shared realm list was not modified.'
BASH
```

### new message 103, block 1

Raw node: `8040da91-1cb7-495d-8e07-3b13b54e43dd`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]
SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-faction-free"
UPSTREAM="$SOURCE/custom/faction-free/upstream"
DATABASE_CONTAINER=blaine-ac-faction-free-database

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Locate Faction Free SQL scripts =='

mapfile -t SQL_FILES < <(
    find "$UPSTREAM" \
        -type f \
        -iname '*.sql' \
        -print |
        sort
)

[[ "${#SQL_FILES[@]}" -gt 0 ]] ||
    fail "No SQL files found under $UPSTREAM"

printf '%s\n' "${SQL_FILES[@]}"

echo
echo '== File hashes and sizes =='

for FILE in "${SQL_FILES[@]}"; do
    sha256sum "$FILE"
    stat -c '%s bytes  %n' "$FILE"
done

echo
echo '== SQL database-selection statements =='

for FILE in "${SQL_FILES[@]}"; do
    echo
    echo "-- $(basename "$FILE") --"

    grep -nEi \
        '^[[:space:]]*(USE|CREATE[[:space:]]+DATABASE|DROP[[:space:]]+DATABASE)' \
        "$FILE" ||
        echo 'No explicit database-selection statement.'
done

echo
echo '== SQL table operations =='

for FILE in "${SQL_FILES[@]}"; do
    echo
    echo "-- $(basename "$FILE") --"

    grep -nEi \
        '^[[:space:]]*(INSERT|REPLACE|UPDATE|DELETE|ALTER|CREATE|DROP|TRUNCATE)[[:space:]]+' \
        "$FILE" |
        sed -n '1,260p' ||
        true
done

echo
echo '== Potential non-world database references =='

grep -RInEi \
    --include='*.sql' \
    'acore_auth|acore_characters|realmlist|realmcharacters|account' \
    "$UPSTREAM" ||
    echo 'No authentication or character-database references found.'

echo
echo '== Expected script names =='

for NAME in \
    EntryChecker_RUN_FIRST.sql \
    FactionFree.sql
do
    COUNT="$(
        find "$UPSTREAM" \
            -type f \
            -name "$NAME" |
            wc -l
    )"

    [[ "$COUNT" -eq 1 ]] ||
        fail "Expected exactly one $NAME; found $COUNT"

    find "$UPSTREAM" -type f -name "$NAME"
done

echo
echo '== Verify target database health =='

HEALTH="$(
    [local-home-path] inspect \
        --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$DATABASE_CONTAINER"
)"

[[ "$HEALTH" == "healthy" ]] ||
    fail "Faction Free database is not healthy: $HEALTH"

echo "Database health: $HEALTH"

echo
echo 'Faction Free SQL audit completed.'
echo 'No SQL was executed.'
echo 'No database, container, or realm-list state was changed.'
BASH
```

### new message 105, block 1

Raw node: `f34c1d65-305a-45cb-8ce3-695750fdac64`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]

SQL_DIR="$ROOT/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/upstream/sql/world"
CHECKER="$SQL_DIR/EntryChecker_RUN_FIRST.sql"
INSTALLER="$SQL_DIR/FactionFree.sql"

DATABASE_CONTAINER=blaine-ac-faction-free-database
BACKUP_DIR="$ROOT/linux/databases/faction-free/backups"
BACKUP="$BACKUP_DIR/acore_world-pre-faction-free-$(date +%Y%m%d-%H%M%S).sql.gz"

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Verify Faction Free SQL inputs =='

[[ -f "$CHECKER" ]] ||
    fail "Entry checker is missing: $CHECKER"

[[ -f "$INSTALLER" ]] ||
    fail "Faction Free installer is missing: $INSTALLER"

[[ "$(sha256sum "$CHECKER" | awk '{print $1}')" == \
   "3ff61b97845e0e800a95f39407e71a0479b17dd8f56bb7979837820ead69ffdd" ]] ||
    fail 'Entry checker hash does not match the audited source'

[[ "$(sha256sum "$INSTALLER" | awk '{print $1}')" == \
   "e075b95f425819df306df5f55b1df2f4f0d6f75db41d92c090ee4495cf7fef56" ]] ||
    fail 'FactionFree.sql hash does not match the audited source'

HEALTH="$(
    [local-home-path] inspect \
        --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$DATABASE_CONTAINER"
)"

[[ "$HEALTH" == "healthy" ]] ||
    fail "Faction Free database is not healthy: $HEALTH"

if grep -Eqi \
    '^[[:space:]]*(START[[:space:]]+TRANSACTION|BEGIN|COMMIT|ROLLBACK|LOCK[[:space:]]+TABLES|UNLOCK[[:space:]]+TABLES)' \
    "$INSTALLER"
then
    fail 'FactionFree.sql contains transaction or table-lock controls'
fi

echo 'SQL hashes verified.'
echo 'Faction Free database is healthy.'

echo
echo '== Run upstream entry checker =='

CHECK_OUTPUT="$(
    [local-home-path] exec -i \
        "$DATABASE_CONTAINER" \
        sh -lc '
            exec mysql \
                --default-character-set=utf8mb4 \
                --batch \
                --raw \
                --skip-column-names \
                -uroot \
                -p"$MYSQL_ROOT_PASSWORD" \
                acore_world
        ' < "$CHECKER"
)"

if [[ -n "$CHECK_OUTPUT" ]]; then
    echo
    echo 'Conflicting records were found:'
    printf '%s\n' "$CHECK_OUTPUT"

    fail 'Faction Free ID/GUID ranges are not unused'
fi

echo 'Entry checker returned no conflicting records.'

echo
echo '== Create pre-install world database backup =='

mkdir -p "$BACKUP_DIR"

if ! [local-home-path] exec \
        "$DATABASE_CONTAINER" \
        sh -lc '
            exec mysqldump \
                -uroot \
                -p"$MYSQL_ROOT_PASSWORD" \
                --databases acore_world \
                --single-transaction \
                --quick \
                --routines \
                --events \
                --triggers \
                --hex-blob \
                --set-gtid-purged=OFF
        ' |
        gzip -1 > "$BACKUP"
then
    rm -f "$BACKUP"
    fail 'Could not create the pre-install world database backup'
fi

[[ -s "$BACKUP" ]] ||
    fail "Backup is empty: $BACKUP"

gzip -t "$BACKUP" ||
    fail "Backup failed gzip verification: $BACKUP"

stat -c '%s bytes  %U:%G  %a  %n' "$BACKUP"

echo
echo '== Apply FactionFree.sql transactionally =='

{
    printf '%s\n' \
        'SET autocommit = 0;' \
        'START TRANSACTION;'

    cat "$INSTALLER"

    printf '\n%s\n' \
        'COMMIT;' \
        'SET autocommit = 1;'
} |
[local-home-path] exec -i \
    "$DATABASE_CONTAINER" \
    sh -lc '
        exec mysql \
            --default-character-set=utf8mb4 \
            --show-warnings \
            -uroot \
            -p"$MYSQL_ROOT_PASSWORD" \
            acore_world
    ' ||
    fail 'FactionFree.sql failed; the open transaction was rolled back'

echo
echo '== Verify installed Faction Free records =='

RESULTS="$(
    [local-home-path] exec \
        "$DATABASE_CONTAINER" \
        sh -lc '
            mysql \
                --default-character-set=utf8mb4 \
                -uroot \
                -p"$MYSQL_ROOT_PASSWORD" \
                -Nse "
                    SELECT '\''creature_template'\'', COUNT(*)
                    FROM acore_world.creature_template
                    WHERE entry IN (500000,500001);

                    SELECT '\''creature'\'', COUNT(*)
                    FROM acore_world.creature
                    WHERE guid BETWEEN 5000000 AND 5000019;

                    SELECT '\''broadcast_text'\'', COUNT(*)
                    FROM acore_world.broadcast_text
                    WHERE ID IN (500000,500001,500003);

                    SELECT '\''npc_text'\'', COUNT(*)
                    FROM acore_world.npc_text
                    WHERE ID IN (500000,500001,500003);

                    SELECT '\''gameobject_template'\'', COUNT(*)
                    FROM acore_world.gameobject_template
                    WHERE entry BETWEEN 500000 AND 500004;

                    SELECT '\''gameobject'\'', COUNT(*)
                    FROM acore_world.gameobject
                    WHERE guid BETWEEN 5000000 AND 5000049;
                "
        '
)"

printf '%s\n' "$RESULTS"

EXPECTED=$'creature_template\t2\ncreature\t20\nbroadcast_text\t3\nnpc_text\t3\ngameobject_template\t5\ngameobject\t50'

[[ "$RESULTS" == "$EXPECTED" ]] ||
    fail 'Post-install record counts do not match the expected Faction Free data'

echo
echo '== Verify database health =='

HEALTH="$(
    [local-home-path] inspect \
        --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$DATABASE_CONTAINER"
)"

[[ "$HEALTH" == "healthy" ]] ||
    fail "Faction Free database is no longer healthy: $HEALTH"

echo "Database health: $HEALTH"

echo
echo 'Faction Free world SQL applied successfully.'
echo "Pre-install backup: $BACKUP"
echo
echo 'The worldserver was not started.'
echo 'The shared authentication database and realm list were not modified.'
BASH
```

### new message 108, block 1

Raw node: `ae36c867-0be0-4d00-96ed-c0d77a6b0f04`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]
CHECKER="$ROOT/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/upstream/sql/world/EntryChecker_RUN_FIRST.sql"
DATABASE_CONTAINER=blaine-ac-faction-free-database

echo '== Upstream entry checker =='
nl -ba "$CHECKER"

echo
echo '== Relevant current table columns =='

[local-home-path] exec \
    "$DATABASE_CONTAINER" \
    sh -lc '
        mysql \
            -uroot \
            -p"$MYSQL_ROOT_PASSWORD" \
            -Nse "
                SELECT TABLE_NAME, ORDINAL_POSITION, COLUMN_NAME
                FROM information_schema.columns
                WHERE TABLE_SCHEMA = '\''acore_world'\''
                  AND TABLE_NAME IN (
                      '\''creature_template'\'',
                      '\''creature'\'',
                      '\''gameobject_template'\'',
                      '\''gameobject'\'',
                      '\''broadcast_text'\'',
                      '\''npc_text'\''
                  )
                ORDER BY TABLE_NAME, ORDINAL_POSITION;
            "
    '

echo
echo 'Read-only checker compatibility inspection complete.'
echo 'No SQL was applied and no database state was changed.'
BASH
```

### new message 109, block 1

Raw node: `26b7c212-bc1d-473b-aadb-324bee157f96`. Local paths withheld where present.

```bash id="yr3d9k"
bash <<'BASH'
set -Eeuo pipefail

DATABASE_CONTAINER=blaine-ac-faction-free-database

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Verify database health =='

HEALTH="$(
    [local-home-path] inspect \
        --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$DATABASE_CONTAINER"
)"

[[ "$HEALTH" == "healthy" ]] ||
    fail "Faction Free database is not healthy: $HEALTH"

echo "Database health: $HEALTH"

echo
echo '== Compatible reserved-range collision check =='

COLLISIONS="$(
    [local-home-path] exec \
        "$DATABASE_CONTAINER" \
        sh -lc '
            mysql \
                -uroot \
                -p"$MYSQL_ROOT_PASSWORD" \
                --batch \
                --raw \
                --skip-column-names \
                acore_world \
                -e "
                    SELECT '\''creature_template'\'', COUNT(*)
                    FROM creature_template
                    WHERE entry BETWEEN 500000 AND 500001;

                    SELECT '\''creature'\'', COUNT(*)
                    FROM creature
                    WHERE guid BETWEEN 5000000 AND 5000019;

                    SELECT '\''broadcast_text'\'', COUNT(*)
                    FROM broadcast_text
                    WHERE ID IN (500000,500001,500003);

                    SELECT '\''npc_text'\'', COUNT(*)
                    FROM npc_text
                    WHERE ID IN (500000,500001,500003);

                    SELECT '\''gameobject_template'\'', COUNT(*)
                    FROM gameobject_template
                    WHERE entry BETWEEN 500000 AND 500004;

                    SELECT '\''gameobject'\'', COUNT(*)
                    FROM gameobject
                    WHERE guid BETWEEN 5000000 AND 5000049;
                "
        '
)"

printf '%s\n' "$COLLISIONS"

if printf '%s\n' "$COLLISIONS" |
    awk '$2 != 0 { found=1 } END { exit !found }'
then
    fail 'One or more Faction Free reserved ranges are already occupied'
fi

echo 'All Faction Free reserved ranges are unused.'

echo
echo '== creature_template_model schema =='

[local-home-path] exec \
    "$DATABASE_CONTAINER" \
    sh -lc '
        mysql \
            -uroot \
            -p"$MYSQL_ROOT_PASSWORD" \
            -e "
                SHOW CREATE TABLE
                    acore_world.creature_template_model\G
            "
    '

echo
echo '== Candidate Gnome, Goblin, and engineering NPC models =='

[local-home-path] exec \
    "$DATABASE_CONTAINER" \
    sh -lc '
        mysql \
            -uroot \
            -p"$MYSQL_ROOT_PASSWORD" \
            --table \
            acore_world \
            -e "
                SELECT
                    ct.entry,
                    ct.name,
                    ct.subname,
                    ct.faction,
                    ctm.*
                FROM creature_template AS ct
                JOIN creature_template_model AS ctm
                  ON ctm.CreatureID = ct.entry
                WHERE
                    ct.name REGEXP '\''Gnome|Goblin'\''
                    OR ct.subname REGEXP '\''Engineer|Engineering|Mechanic'\''
                ORDER BY
                    CASE
                        WHEN ct.name REGEXP '\''Gnome|Goblin'\'' THEN 0
                        ELSE 1
                    END,
                    ct.entry
                LIMIT 60;
            "
    '

echo
echo 'Read-only Faction Free model inspection complete.'
echo 'No SQL was applied.'
echo 'No character, realm-list, or server state was changed.'
BASH
```

### new message 110, block 1

Raw node: `95692cd8-e759-4a6e-b58f-7e7f658f5867`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]
SOURCE_ROOT="$ROOT/repositories/derived/azerothcore-wotlk-faction-free"

UPSTREAM_DIR="$SOURCE_ROOT/custom/faction-free/upstream/sql/world"
PORTED_DIR="$SOURCE_ROOT/custom/faction-free/ported/sql/world"

UPSTREAM_INSTALLER="$UPSTREAM_DIR/FactionFree.sql"
UPSTREAM_CHECKER="$UPSTREAM_DIR/EntryChecker_RUN_FIRST.sql"

PORTED_INSTALLER="$PORTED_DIR/FactionFree_AC_34a8bd.sql"
PORTED_CHECKER="$PORTED_DIR/EntryChecker_AC_34a8bd.sql"
PORT_NOTES="$PORTED_DIR/SQL_PORT_NOTES.txt"

DATABASE_CONTAINER=blaine-ac-faction-free-database

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Verify port inputs =='

[[ -f "$UPSTREAM_INSTALLER" ]] ||
    fail "Upstream installer is missing"

[[ -f "$UPSTREAM_CHECKER" ]] ||
    fail "Upstream checker is missing"

[[ "$(sha256sum "$UPSTREAM_INSTALLER" | awk '{print $1}')" == \
   "e075b95f425819df306df5f55b1df2f4f0d6f75db41d92c090ee4495cf7fef56" ]] ||
    fail 'Upstream FactionFree.sql hash changed'

[[ "$(sha256sum "$UPSTREAM_CHECKER" | awk '{print $1}')" == \
   "3ff61b97845e0e800a95f39407e71a0479b17dd8f56bb7979837820ead69ffdd" ]] ||
    fail 'Upstream entry-checker hash changed'

HEALTH="$(
    [local-home-path] inspect \
        --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$DATABASE_CONTAINER"
)"

[[ "$HEALTH" == "healthy" ]] ||
    fail "Faction Free database is not healthy: $HEALTH"

mkdir -p "$PORTED_DIR"

for FILE in \
    "$PORTED_INSTALLER" \
    "$PORTED_CHECKER" \
    "$PORT_NOTES"
do
    [[ ! -e "$FILE" ]] ||
        fail "Port destination already exists: $FILE"
done

echo 'Source hashes verified.'
echo 'Faction Free database is healthy.'

echo
echo '== Generate AzerothCore-compatible SQL port =='

python3 - \
    "$UPSTREAM_INSTALLER" \
    "$UPSTREAM_CHECKER" \
    "$PORTED_INSTALLER" \
    "$PORTED_CHECKER" \
    "$PORT_NOTES" <<'PY'
from pathlib import Path
import hashlib
import os
import re
import sys

(
    source_installer_path,
    source_checker_path,
    ported_installer_path,
    ported_checker_path,
    notes_path,
) = map(Path, sys.argv[1:])

EXPECTED_INSTALLER_HASH = (
    "e075b95f425819df306df5f55b1df2f4"
    "f0d6f75db41d92c090ee4495cf7fef56"
)
EXPECTED_CHECKER_HASH = (
    "3ff61b97845e0e800a95f39407e71a047"
    "9b17dd8f56bb7979837820ead69ffdd"
)

def sha256(path: Path) -> str:
    return hashlib.sha256(path.read_bytes()).hexdigest()

def split_sql_csv(text: str) -> list[str]:
    items: list[str] = []
    buffer: list[str] = []
    quote: str | None = None
    escaped = False
    depth = 0

    for char in text:
        if quote is not None:
            buffer.append(char)

            if escaped:
                escaped = False
            elif char == "\\":
                escaped = True
            elif char == quote:
                quote = None

            continue

        if char in ("'", '"', "`"):
            quote = char
            buffer.append(char)
        elif char == "(":
            depth += 1
            buffer.append(char)
        elif char == ")":
            depth -= 1
            buffer.append(char)
        elif char == "," and depth == 0:
            items.append("".join(buffer).strip())
            buffer = []
        else:
            buffer.append(char)

    if buffer:
        items.append("".join(buffer).strip())

    if quote is not None or depth != 0:
        raise RuntimeError("Unbalanced SQL expression list")

    return items

def normalize_column(column: str) -> str:
    return column.strip().strip("`").lower()

def render_insert(
    table: str,
    columns: list[str],
    values: list[str],
) -> str:
    return (
        f"INSERT INTO `acore_world`.`{table}` "
        f"({', '.join(columns)}) "
        f"VALUES ({', '.join(values)});"
    )

if sha256(source_installer_path) != EXPECTED_INSTALLER_HASH:
    raise SystemExit("Installer source hash mismatch")

if sha256(source_checker_path) != EXPECTED_CHECKER_HASH:
    raise SystemExit("Checker source hash mismatch")

source = source_installer_path.read_text(encoding="utf-8")
checker = source_checker_path.read_text(encoding="utf-8")

counts = {
    "creature_template": 0,
    "creature": 0,
}

obsolete_template_columns = {
    "scale",
    "trainer_type",
    "trainer_spell",
    "trainer_class",
    "trainer_race",
    "mechanic_immune_mask",
    "spell_school_immune_mask",
}

expected_template_columns = [
    "entry",
    "difficulty_entry_1",
    "difficulty_entry_2",
    "difficulty_entry_3",
    "killcredit1",
    "killcredit2",
    "name",
    "subname",
    "iconname",
    "gossip_menu_id",
    "minlevel",
    "maxlevel",
    "exp",
    "faction",
    "npcflag",
    "speed_walk",
    "speed_run",
    "speed_swim",
    "speed_flight",
    "detection_range",
    "rank",
    "dmgschool",
    "damagemodifier",
    "baseattacktime",
    "rangeattacktime",
    "basevariance",
    "rangevariance",
    "unit_class",
    "unit_flags",
    "unit_flags2",
    "dynamicflags",
    "family",
    "type",
    "type_flags",
    "lootid",
    "pickpocketloot",
    "skinloot",
    "petspelldataid",
    "vehicleid",
    "mingold",
    "maxgold",
    "ainame",
    "movementtype",
    "hoverheight",
    "healthmodifier",
    "manamodifier",
    "armormodifier",
    "experiencemodifier",
    "racialleader",
    "movementid",
    "regenhealth",
    "creatureimmunitiesid",
    "flags_extra",
    "scriptname",
    "verifiedbuild",
]

expected_creature_columns = [
    "guid",
    "id",
    "map",
    "zoneid",
    "areaid",
    "spawnmask",
    "phasemask",
    "equipment_id",
    "position_x",
    "position_y",
    "position_z",
    "orientation",
    "spawntimesecs",
    "wander_distance",
    "currentwaypoint",
    "curhealth",
    "curmana",
    "movementtype",
    "npcflag",
    "unit_flags",
    "dynamicflags",
    "scriptname",
    "verifiedbuild",
    "createobject",
    "comment",
]

template_pattern = re.compile(
    r"INSERT\s+INTO\s+`acore_world`\.`creature_template`\s*"
    r"\((?P<columns>.*?)\)\s*"
    r"VALUES\s*\((?P<values>.*?)\);",
    flags=re.IGNORECASE | re.DOTALL,
)

def replace_template_insert(match: re.Match[str]) -> str:
    columns = split_sql_csv(match.group("columns"))
    values = split_sql_csv(match.group("values"))

    if len(columns) != len(values):
        raise RuntimeError("creature_template column/value mismatch")

    converted: list[tuple[str, str]] = []

    for column, value in zip(columns, values):
        normalized = normalize_column(column)

        if normalized in obsolete_template_columns:
            continue

        if normalized == "flags_extra":
            converted.append(("`CreatureImmunitiesId`", "0"))

        converted.append((column, value))

    new_columns = [column for column, _ in converted]
    new_values = [value for _, value in converted]

    normalized_columns = [
        normalize_column(column)
        for column in new_columns
    ]

    if normalized_columns != expected_template_columns:
        raise RuntimeError(
            "Ported creature_template columns do not match "
            "the pinned AzerothCore schema"
        )

    counts["creature_template"] += 1

    return render_insert(
        "creature_template",
        new_columns,
        new_values,
    )

ported = template_pattern.sub(replace_template_insert, source)

creature_pattern = re.compile(
    r"INSERT\s+INTO\s+`acore_world`\.`creature`\s*"
    r"\((?P<columns>.*?)\)\s*"
    r"VALUES\s*\((?P<values>.*?)\);",
    flags=re.IGNORECASE | re.DOTALL,
)

def replace_creature_insert(match: re.Match[str]) -> str:
    columns = split_sql_csv(match.group("columns"))
    values = split_sql_csv(match.group("values"))

    if len(columns) != len(values):
        raise RuntimeError("creature column/value mismatch")

    converted: list[tuple[str, str]] = []

    for column, value in zip(columns, values):
        normalized = normalize_column(column)

        if normalized == "id1":
            converted.append(("`id`", value))
        elif normalized in {"id2", "id3"}:
            if value.strip() != "0":
                raise RuntimeError(
                    f"Cannot discard nonzero {normalized}: {value}"
                )
        else:
            converted.append((column, value))

    new_columns = [column for column, _ in converted]
    new_values = [value for _, value in converted]

    normalized_columns = [
        normalize_column(column)
        for column in new_columns
    ]

    if normalized_columns != expected_creature_columns:
        raise RuntimeError(
            "Ported creature columns do not match "
            "the pinned AzerothCore schema"
        )

    counts["creature"] += 1

    return render_insert(
        "creature",
        new_columns,
        new_values,
    )

ported = creature_pattern.sub(replace_creature_insert, ported)

if counts["creature_template"] != 2:
    raise SystemExit(
        "Expected 2 creature_template inserts; "
        f"ported {counts['creature_template']}"
    )

if counts["creature"] != 20:
    raise SystemExit(
        "Expected 20 creature inserts; "
        f"ported {counts['creature']}"
    )

template_delete = (
    "DELETE FROM `acore_world`.`creature_template` "
    "WHERE `entry` BETWEEN 500000 AND 500001;"
)

if ported.count(template_delete) != 1:
    raise SystemExit("Could not identify creature_template delete")

ported = ported.replace(
    template_delete,
    (
        "DELETE FROM `acore_world`.`creature_template_model` "
        "WHERE `CreatureID` BETWEEN 500000 AND 500001;\n"
        + template_delete
    ),
    1,
)

gameobject_marker = (
    "/*This will create a series of objects "
    "in gameobject_template"
)

if ported.count(gameobject_marker) != 1:
    raise SystemExit("Could not identify model-insert location")

model_insert = """
DELETE FROM `acore_world`.`creature_template_model`
WHERE `CreatureID` BETWEEN 500000 AND 500001;

INSERT INTO `acore_world`.`creature_template_model`
(
    `CreatureID`,
    `Idx`,
    `CreatureDisplayID`,
    `DisplayScale`,
    `Probability`,
    `VerifiedBuild`
)
VALUES
    (500000, 0, 1233, 1, 1, 12340),
    (500001, 0, 2590, 1, 1, 12340);

"""

ported = ported.replace(
    gameobject_marker,
    model_insert + gameobject_marker,
    1,
)

header = """/*
AzerothCore compatibility port for the pinned Faction Free realm.

Source module commit:
14c62fee2f97df3bb52b3ac5ffcc5686ec05a2fa

Core commit:
34a8bd6655c02448d3da6195dcd00647f634dde3

Port changes:
- creature.id1 became creature.id
- obsolete creature.id2 and creature.id3 values were removed
- obsolete creature_template columns were removed
- CreatureImmunitiesId was added
- creature_template_model rows were added
- display 1233 is used for Quinley Gearspark
- display 2590 is used for Harleen Gearspark

The original upstream SQL remains unchanged.
*/

"""

ported = header + ported

checker_replacements = checker.count("`id1`")

if checker_replacements != 1:
    raise SystemExit(
        "Expected one checker id1 reference; "
        f"found {checker_replacements}"
    )

ported_checker = checker.replace("`id1`", "`id`", 1)

for stale_column in (
    "`id1`",
    "`id2`",
    "`id3`",
    "`trainer_type`",
    "`trainer_spell`",
    "`trainer_class`",
    "`trainer_race`",
    "`mechanic_immune_mask`",
    "`spell_school_immune_mask`",
):
    if stale_column in ported:
        raise SystemExit(
            f"Stale column remains in ported installer: {stale_column}"
        )

notes = f"""Faction Free SQL compatibility port

Upstream module commit:
14c62fee2f97df3bb52b3ac5ffcc5686ec05a2fa

AzerothCore commit:
34a8bd6655c02448d3da6195dcd00647f634dde3

Upstream FactionFree.sql SHA-256:
{EXPECTED_INSTALLER_HASH}

Upstream EntryChecker_RUN_FIRST.sql SHA-256:
{EXPECTED_CHECKER_HASH}

Ported creature_template inserts:
{counts["creature_template"]}

Ported creature spawn inserts:
{counts["creature"]}

Creature model mapping:
500000 Quinley Gearspark -> display 1233
500001 Harleen Gearspark -> display 2590

The upstream files were not modified.
"""

temporary_files = {
    ported_installer_path.with_suffix(".sql.tmp"): ported,
    ported_checker_path.with_suffix(".sql.tmp"): ported_checker,
    notes_path.with_suffix(".txt.tmp"): notes,
}

for temporary_path, content in temporary_files.items():
    temporary_path.write_text(content, encoding="utf-8")

os.replace(
    ported_installer_path.with_suffix(".sql.tmp"),
    ported_installer_path,
)
os.replace(
    ported_checker_path.with_suffix(".sql.tmp"),
    ported_checker_path,
)
os.replace(
    notes_path.with_suffix(".txt.tmp"),
    notes_path,
)

print(
    "Ported creature_template inserts:",
    counts["creature_template"],
)
print(
    "Ported creature inserts:",
    counts["creature"],
)
PY

chmod 0644 \
    "$PORTED_INSTALLER" \
    "$PORTED_CHECKER" \
    "$PORT_NOTES"

echo
echo '== Verify generated port files =='

sha256sum \
    "$UPSTREAM_INSTALLER" \
    "$UPSTREAM_CHECKER" \
    "$PORTED_INSTALLER" \
    "$PORTED_CHECKER" \
    "$PORT_NOTES"

echo
echo '== Dry-run ported installer with rollback =='

{
    printf '%s\n' \
        'SET autocommit = 0;' \
        'START TRANSACTION;'

    cat "$PORTED_INSTALLER"

    printf '\n%s\n' \
        'ROLLBACK;' \
        'SET autocommit = 1;'
} |
[local-home-path] exec -i \
    "$DATABASE_CONTAINER" \
    sh -lc '
        exec mysql \
            --default-character-set=utf8mb4 \
            --show-warnings \
            -uroot \
            -p"$MYSQL_ROOT_PASSWORD" \
            acore_world
    ' ||
    fail 'Ported Faction Free SQL dry-run failed'

echo
echo '== Verify dry-run rollback =='

ROLLBACK_COUNTS="$(
    [local-home-path] exec \
        "$DATABASE_CONTAINER" \
        sh -lc '
            mysql \
                -uroot \
                -p"$MYSQL_ROOT_PASSWORD" \
                -Nse "
                    SELECT '\''creature_template'\'', COUNT(*)
                    FROM acore_world.creature_template
                    WHERE entry BETWEEN 500000 AND 500001;

                    SELECT '\''creature_template_model'\'', COUNT(*)
                    FROM acore_world.creature_template_model
                    WHERE CreatureID BETWEEN 500000 AND 500001;

                    SELECT '\''creature'\'', COUNT(*)
                    FROM acore_world.creature
                    WHERE guid BETWEEN 5000000 AND 5000019;

                    SELECT '\''broadcast_text'\'', COUNT(*)
                    FROM acore_world.broadcast_text
                    WHERE ID IN (500000,500001,500003);

                    SELECT '\''npc_text'\'', COUNT(*)
                    FROM acore_world.npc_text
                    WHERE ID IN (500000,500001,500003);

                    SELECT '\''gameobject_template'\'', COUNT(*)
                    FROM acore_world.gameobject_template
                    WHERE entry BETWEEN 500000 AND 500004;

                    SELECT '\''gameobject'\'', COUNT(*)
                    FROM acore_world.gameobject
                    WHERE guid BETWEEN 5000000 AND 5000049;
                "
        '
)"

printf '%s\n' "$ROLLBACK_COUNTS"

if printf '%s\n' "$ROLLBACK_COUNTS" |
    awk '$2 != 0 { found=1 } END { exit !found }'
then
    fail 'Dry-run records persisted despite rollback'
fi

echo
echo 'Faction Free SQL compatibility port created.'
echo 'Dry-run completed successfully and rolled back.'
echo "Ported installer: $PORTED_INSTALLER"
echo "Ported checker: $PORTED_CHECKER"
echo "Port notes: $PORT_NOTES"
echo
echo 'No Faction Free world SQL changes were committed.'
echo 'No worldserver or realm-list state was changed.'
BASH
```

### new message 112, block 1

Raw node: `022160cf-ffda-4a67-a786-ca17d574886c`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]
PORTED_DIR="$ROOT/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported/sql/world"
DATABASE_CONTAINER=blaine-ac-faction-free-database

INSTALLER="$PORTED_DIR/FactionFree_AC_34a8bd.sql"
CHECKER="$PORTED_DIR/EntryChecker_AC_34a8bd.sql"
NOTES="$PORTED_DIR/SQL_PORT_NOTES.txt"

echo
echo '== Existing port directory =='

if [[ -d "$PORTED_DIR" ]]; then
    find "$PORTED_DIR" \
        -maxdepth 1 \
        -type f \
        -printf '%TY-%Tm-%Td %TH:%TM:%TS  %s bytes  %f\n' |
        sort
else
    echo "Directory does not exist: $PORTED_DIR"
fi

echo
echo '== Expected port files =='

for FILE in \
    "$INSTALLER" \
    "$CHECKER" \
    "$NOTES"
do
    echo
    echo "-- $FILE --"

    if [[ -f "$FILE" ]]; then
        stat -c 'Size=%s bytes  Mode=%a  Owner=%U:%G  Modified=%y' "$FILE"
        sha256sum "$FILE"
    else
        echo 'MISSING'
    fi
done

echo
echo '== Installer compatibility markers =='

if [[ -f "$INSTALLER" ]]; then
    grep -nE \
        'AzerothCore compatibility port|creature_template_model|CreatureDisplayID|`id1`|`id2`|`id3`|trainer_type|mechanic_immune_mask' \
        "$INSTALLER" |
        sed -n '1,160p' ||
        true

    echo
    echo 'Insert counts:'

    printf 'creature_template inserts: '
    grep -c 'INSERT INTO `acore_world`.`creature_template`' "$INSTALLER" || true

    printf 'creature_template_model inserts: '
    grep -c 'INSERT INTO `acore_world`.`creature_template_model`' "$INSTALLER" || true

    printf 'creature inserts: '
    grep -c 'INSERT INTO `acore_world`.`creature`' "$INSTALLER" || true
fi

echo
echo '== Checker compatibility marker =='

if [[ -f "$CHECKER" ]]; then
    grep -nE \
        'SELECT `guid`, `(id|id1)`' \
        "$CHECKER" ||
        true
fi

echo
echo '== Temporary or partial files =='

find "$PORTED_DIR" \
    -maxdepth 1 \
    -type f \
    \( -name '*.tmp' -o -name '*.partial' -o -name '*~' \) \
    -printf '%s bytes  %f\n' |
    sort || true

echo
echo '== Verify reserved database ranges remain empty =='

[local-home-path] exec \
    "$DATABASE_CONTAINER" \
    sh -lc '
        mysql \
            -uroot \
            -p"$MYSQL_ROOT_PASSWORD" \
            -Nse "
                SELECT '\''creature_template'\'', COUNT(*)
                FROM acore_world.creature_template
                WHERE entry BETWEEN 500000 AND 500001;

                SELECT '\''creature_template_model'\'', COUNT(*)
                FROM acore_world.creature_template_model
                WHERE CreatureID BETWEEN 500000 AND 500001;

                SELECT '\''creature'\'', COUNT(*)
                FROM acore_world.creature
                WHERE guid BETWEEN 5000000 AND 5000019;

                SELECT '\''broadcast_text'\'', COUNT(*)
                FROM acore_world.broadcast_text
                WHERE ID IN (500000,500001,500003);

                SELECT '\''npc_text'\'', COUNT(*)
                FROM acore_world.npc_text
                WHERE ID IN (500000,500001,500003);

                SELECT '\''gameobject_template'\'', COUNT(*)
                FROM acore_world.gameobject_template
                WHERE entry BETWEEN 500000 AND 500004;

                SELECT '\''gameobject'\'', COUNT(*)
                FROM acore_world.gameobject
                WHERE guid BETWEEN 5000000 AND 5000049;
            "
    '

echo
echo 'Existing SQL port inspection complete.'
echo 'No files or databases were changed.'
BASH
```

### new message 114, block 1

Raw node: `9d5bb0f7-498f-42f2-9530-ce6ab1d0e587`. Local paths withheld where present.

```text
== Existing port directory ==
```

### new message 114, block 2

Raw node: `9d5bb0f7-498f-42f2-9530-ce6ab1d0e587`. Local paths withheld where present.

```text
Existing SQL port inspection complete.
```

### new message 116, block 1

Raw node: `48573a0b-c651-47fc-851f-1964d90af95e`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]
DIR="$ROOT/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported/sql/world"

echo '== Existing port files =='

find "$DIR" \
    -maxdepth 1 \
    -type f \
    -printf '%TY-%Tm-%Td %TH:%TM:%TS  %s bytes  %f\n' |
    sort

echo
echo '== Hashes =='

for FILE in \
    "$DIR/FactionFree_AC_34a8bd.sql" \
    "$DIR/EntryChecker_AC_34a8bd.sql" \
    "$DIR/SQL_PORT_NOTES.txt"
do
    if [[ -f "$FILE" ]]; then
        sha256sum "$FILE"
    else
        echo "MISSING: $FILE"
    fi
done

echo
echo '== Port markers =='

grep -nE \
    'AzerothCore compatibility port|creature_template_model|CreatureDisplayID|`id1`|`id2`|`id3`|trainer_type|mechanic_immune_mask' \
    "$DIR/FactionFree_AC_34a8bd.sql" 2>/dev/null |
    sed -n '1,120p' || true

echo
echo '== Insert counts =='

printf 'creature_template: '
grep -c 'INSERT INTO `acore_world`.`creature_template`' \
    "$DIR/FactionFree_AC_34a8bd.sql" 2>/dev/null || true

printf 'creature_template_model: '
grep -c 'INSERT INTO `acore_world`.`creature_template_model`' \
    "$DIR/FactionFree_AC_34a8bd.sql" 2>/dev/null || true

printf 'creature: '
grep -c 'INSERT INTO `acore_world`.`creature`' \
    "$DIR/FactionFree_AC_34a8bd.sql" 2>/dev/null || true

echo
echo 'Read-only inspection complete.'
BASH
```

### new message 118, block 1

Raw node: `18d0a113-4d23-469a-83e0-e3f031f457f3`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]
PORTED_DIR="$ROOT/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported/sql/world"

INSTALLER="$PORTED_DIR/FactionFree_AC_34a8bd.sql"
CHECKER="$PORTED_DIR/EntryChecker_AC_34a8bd.sql"

DATABASE_CONTAINER=blaine-ac-faction-free-database

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Verify existing SQL port =='

[[ -f "$INSTALLER" ]] ||
    fail "Ported installer is missing"

[[ -f "$CHECKER" ]] ||
    fail "Ported checker is missing"

if grep -Eq \
    '`id1`|`id2`|`id3`|`trainer_type`|`trainer_spell`|`trainer_class`|`trainer_race`|`mechanic_immune_mask`|`spell_school_immune_mask`' \
    "$INSTALLER"
then
    fail 'A stale schema column remains in the ported installer'
fi

HEALTH="$(
    [local-home-path] inspect \
        --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$DATABASE_CONTAINER"
)"

[[ "$HEALTH" == "healthy" ]] ||
    fail "Faction Free database is not healthy: $HEALTH"

echo 'Ported SQL passed structural checks.'
echo "Database health: $HEALTH"

echo
echo '== Run ported collision checker =='

CHECK_OUTPUT="$(
    [local-home-path] exec -i \
        "$DATABASE_CONTAINER" \
        sh -lc '
            exec mysql \
                --default-character-set=utf8mb4 \
                --batch \
                --raw \
                --skip-column-names \
                -uroot \
                -p"$MYSQL_ROOT_PASSWORD" \
                acore_world
        ' < "$CHECKER"
)"

if [[ -n "$CHECK_OUTPUT" ]]; then
    echo
    echo 'Reserved-range collisions:'
    printf '%s\n' "$CHECK_OUTPUT"

    fail 'Faction Free reserved IDs or GUIDs are already occupied'
fi

echo 'No reserved-range collisions found.'

echo
echo '== Capture pre-test database state =='

BEFORE="$(
    [local-home-path] exec \
        "$DATABASE_CONTAINER" \
        sh -lc '
            mysql \
                -uroot \
                -p"$MYSQL_ROOT_PASSWORD" \
                -Nse "
                    SELECT '\''creature_template'\'', COUNT(*)
                    FROM acore_world.creature_template
                    WHERE entry BETWEEN 500000 AND 500001;

                    SELECT '\''creature_template_model'\'', COUNT(*)
                    FROM acore_world.creature_template_model
                    WHERE CreatureID BETWEEN 500000 AND 500001;

                    SELECT '\''creature'\'', COUNT(*)
                    FROM acore_world.creature
                    WHERE guid BETWEEN 5000000 AND 5000019;

                    SELECT '\''broadcast_text'\'', COUNT(*)
                    FROM acore_world.broadcast_text
                    WHERE ID IN (500000,500001,500003);

                    SELECT '\''npc_text'\'', COUNT(*)
                    FROM acore_world.npc_text
                    WHERE ID IN (500000,500001,500003);

                    SELECT '\''gameobject_template'\'', COUNT(*)
                    FROM acore_world.gameobject_template
                    WHERE entry BETWEEN 500000 AND 500004;

                    SELECT '\''gameobject'\'', COUNT(*)
                    FROM acore_world.gameobject
                    WHERE guid BETWEEN 5000000 AND 5000049;
                "
        '
)"

printf '%s\n' "$BEFORE"

echo
echo '== Execute ported installer and roll back =='

{
    printf '%s\n' \
        'SET autocommit = 0;' \
        'START TRANSACTION;'

    cat "$INSTALLER"

    printf '\n%s\n' \
        'ROLLBACK;' \
        'SET autocommit = 1;'
} |
[local-home-path] exec -i \
    "$DATABASE_CONTAINER" \
    sh -lc '
        exec mysql \
            --default-character-set=utf8mb4 \
            --show-warnings \
            -uroot \
            -p"$MYSQL_ROOT_PASSWORD" \
            acore_world
    ' ||
    fail 'Ported Faction Free SQL dry-run failed'

echo
echo '== Verify rollback =='

AFTER="$(
    [local-home-path] exec \
        "$DATABASE_CONTAINER" \
        sh -lc '
            mysql \
                -uroot \
                -p"$MYSQL_ROOT_PASSWORD" \
                -Nse "
                    SELECT '\''creature_template'\'', COUNT(*)
                    FROM acore_world.creature_template
                    WHERE entry BETWEEN 500000 AND 500001;

                    SELECT '\''creature_template_model'\'', COUNT(*)
                    FROM acore_world.creature_template_model
                    WHERE CreatureID BETWEEN 500000 AND 500001;

                    SELECT '\''creature'\'', COUNT(*)
                    FROM acore_world.creature
                    WHERE guid BETWEEN 5000000 AND 5000019;

                    SELECT '\''broadcast_text'\'', COUNT(*)
                    FROM acore_world.broadcast_text
                    WHERE ID IN (500000,500001,500003);

                    SELECT '\''npc_text'\'', COUNT(*)
                    FROM acore_world.npc_text
                    WHERE ID IN (500000,500001,500003);

                    SELECT '\''gameobject_template'\'', COUNT(*)
                    FROM acore_world.gameobject_template
                    WHERE entry BETWEEN 500000 AND 500004;

                    SELECT '\''gameobject'\'', COUNT(*)
                    FROM acore_world.gameobject
                    WHERE guid BETWEEN 5000000 AND 5000049;
                "
        '
)"

printf '%s\n' "$AFTER"

[[ "$AFTER" == "$BEFORE" ]] ||
    fail 'Database state differs after rollback'

echo
echo 'Ported Faction Free SQL dry-run succeeded.'
echo 'All test changes were rolled back.'
echo 'No worldserver or realm-list state was changed.'
BASH
```

### new message 120, block 1

Raw node: `e9bd9ac3-c799-47cf-851f-b4baa3dec528`. Local paths withheld where present.

```bash id="7vn0fr"
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]

PORTED_DIR="$ROOT/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported/sql/world"
INSTALLER="$PORTED_DIR/FactionFree_AC_34a8bd.sql"

DATABASE_CONTAINER=blaine-ac-faction-free-database
BACKUP_DIR="$ROOT/linux/databases/faction-free/backups"
TIMESTAMP="$(date +%Y%m%d-%H%M%S)"
BACKUP="$BACKUP_DIR/acore_world-pre-faction-free-$TIMESTAMP.sql.gz"

EXPECTED_INSTALLER_HASH=b24c918c971ac1fa0569e34d2dd29fa50d62a2f45058592fd2c8c0c9b3515fe9

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Verify permanent-install prerequisites =='

[[ -f "$INSTALLER" ]] ||
    fail "Ported installer is missing: $INSTALLER"

ACTUAL_HASH="$(sha256sum "$INSTALLER" | awk '{print $1}')"

[[ "$ACTUAL_HASH" == "$EXPECTED_INSTALLER_HASH" ]] ||
    fail "Ported installer hash mismatch: $ACTUAL_HASH"

HEALTH="$(
    [local-home-path] inspect \
        --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$DATABASE_CONTAINER"
)"

[[ "$HEALTH" == "healthy" ]] ||
    fail "Faction Free database is not healthy: $HEALTH"

echo "Installer SHA-256: $ACTUAL_HASH"
echo "Database health: $HEALTH"

echo
echo '== Confirm reserved ranges remain empty =='

BEFORE="$(
    [local-home-path] exec \
        "$DATABASE_CONTAINER" \
        sh -lc '
            mysql \
                -uroot \
                -p"$MYSQL_ROOT_PASSWORD" \
                -Nse "
                    SELECT '\''creature_template'\'', COUNT(*)
                    FROM acore_world.creature_template
                    WHERE entry BETWEEN 500000 AND 500001;

                    SELECT '\''creature_template_model'\'', COUNT(*)
                    FROM acore_world.creature_template_model
                    WHERE CreatureID BETWEEN 500000 AND 500001;

                    SELECT '\''creature'\'', COUNT(*)
                    FROM acore_world.creature
                    WHERE guid BETWEEN 5000000 AND 5000019;

                    SELECT '\''broadcast_text'\'', COUNT(*)
                    FROM acore_world.broadcast_text
                    WHERE ID IN (500000,500001,500003);

                    SELECT '\''npc_text'\'', COUNT(*)
                    FROM acore_world.npc_text
                    WHERE ID IN (500000,500001,500003);

                    SELECT '\''gameobject_template'\'', COUNT(*)
                    FROM acore_world.gameobject_template
                    WHERE entry BETWEEN 500000 AND 500004;

                    SELECT '\''gameobject'\'', COUNT(*)
                    FROM acore_world.gameobject
                    WHERE guid BETWEEN 5000000 AND 5000049;
                "
        '
)"

printf '%s\n' "$BEFORE"

EXPECTED_EMPTY=$'creature_template\t0\ncreature_template_model\t0\ncreature\t0\nbroadcast_text\t0\nnpc_text\t0\ngameobject_template\t0\ngameobject\t0'

[[ "$BEFORE" == "$EXPECTED_EMPTY" ]] ||
    fail 'One or more reserved ranges are no longer empty'

echo
echo '== Create pre-install acore_world backup =='

mkdir -p "$BACKUP_DIR"

if ! [local-home-path] exec \
        "$DATABASE_CONTAINER" \
        sh -lc '
            exec mysqldump \
                -uroot \
                -p"$MYSQL_ROOT_PASSWORD" \
                --single-transaction \
                --quick \
                --routines \
                --events \
                --triggers \
                --hex-blob \
                --set-gtid-purged=OFF \
                --databases acore_world
        ' |
        gzip -1 > "$BACKUP"
then
    rm -f "$BACKUP"
    fail 'Pre-install database backup failed'
fi

[[ -s "$BACKUP" ]] ||
    fail "Backup is empty: $BACKUP"

gzip -t "$BACKUP" ||
    fail "Backup failed gzip verification: $BACKUP"

sha256sum "$BACKUP"
stat -c '%s bytes  %a  %U:%G  %n' "$BACKUP"

echo
echo '== Apply ported Faction Free SQL =='

{
    printf '%s\n' \
        'SET autocommit = 0;' \
        'START TRANSACTION;'

    cat "$INSTALLER"

    printf '\n%s\n' \
        'COMMIT;' \
        'SET autocommit = 1;'
} |
[local-home-path] exec -i \
    "$DATABASE_CONTAINER" \
    sh -lc '
        exec mysql \
            --default-character-set=utf8mb4 \
            --show-warnings \
            -uroot \
            -p"$MYSQL_ROOT_PASSWORD" \
            acore_world
    ' ||
    fail "Faction Free SQL installation failed; backup is $BACKUP"

echo
echo '== Verify installed records =='

AFTER="$(
    [local-home-path] exec \
        "$DATABASE_CONTAINER" \
        sh -lc '
            mysql \
                -uroot \
                -p"$MYSQL_ROOT_PASSWORD" \
                -Nse "
                    SELECT '\''creature_template'\'', COUNT(*)
                    FROM acore_world.creature_template
                    WHERE entry BETWEEN 500000 AND 500001;

                    SELECT '\''creature_template_model'\'', COUNT(*)
                    FROM acore_world.creature_template_model
                    WHERE CreatureID BETWEEN 500000 AND 500001;

                    SELECT '\''creature'\'', COUNT(*)
                    FROM acore_world.creature
                    WHERE guid BETWEEN 5000000 AND 5000019;

                    SELECT '\''broadcast_text'\'', COUNT(*)
                    FROM acore_world.broadcast_text
                    WHERE ID IN (500000,500001,500003);

                    SELECT '\''npc_text'\'', COUNT(*)
                    FROM acore_world.npc_text
                    WHERE ID IN (500000,500001,500003);

                    SELECT '\''gameobject_template'\'', COUNT(*)
                    FROM acore_world.gameobject_template
                    WHERE entry BETWEEN 500000 AND 500004;

                    SELECT '\''gameobject'\'', COUNT(*)
                    FROM acore_world.gameobject
                    WHERE guid BETWEEN 5000000 AND 5000049;
                "
        '
)"

printf '%s\n' "$AFTER"

EXPECTED_INSTALLED=$'creature_template\t2\ncreature_template_model\t2\ncreature\t20\nbroadcast_text\t3\nnpc_text\t3\ngameobject_template\t5\ngameobject\t50'

[[ "$AFTER" == "$EXPECTED_INSTALLED" ]] ||
    fail "Installed record counts are incorrect; backup is $BACKUP"

echo
echo '== Verify teleporter model assignments =='

MODELS="$(
    [local-home-path] exec \
        "$DATABASE_CONTAINER" \
        sh -lc '
            mysql \
                -uroot \
                -p"$MYSQL_ROOT_PASSWORD" \
                -Nse "
                    SELECT
                        ct.entry,
                        ct.name,
                        ctm.CreatureDisplayID
                    FROM acore_world.creature_template AS ct
                    JOIN acore_world.creature_template_model AS ctm
                      ON ctm.CreatureID = ct.entry
                    WHERE ct.entry BETWEEN 500000 AND 500001
                    ORDER BY ct.entry;
                "
        '
)"

printf '%s\n' "$MODELS"

EXPECTED_MODELS=$'500000\tQuinley Gearspark\t1233\n500001\tHarleen Gearspark\t2590'

[[ "$MODELS" == "$EXPECTED_MODELS" ]] ||
    fail 'Teleporter NPC model assignments are incorrect'

echo
echo '== Verify final database health =='

HEALTH="$(
    [local-home-path] inspect \
        --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$DATABASE_CONTAINER"
)"

[[ "$HEALTH" == "healthy" ]] ||
    fail "Faction Free database is no longer healthy: $HEALTH"

echo "Database health: $HEALTH"

echo
echo 'Faction Free world SQL installed successfully.'
echo "Pre-install backup: $BACKUP"
echo
echo 'The worldserver was not started.'
echo 'The shared authentication database and realm list were not modified.'
BASH
```

### new message 122, block 1

Raw node: `67e66269-ba9e-4a96-8112-923665b4079d`. Local paths withheld where present.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=[local-project-path]

AUTH_CONTAINER=blaine-ac-vanilla-wotlk-database
AUTH_BACKUP_DIR="$ROOT/linux/databases/vanilla-wotlk/backups"
TIMESTAMP="$(date +%Y%m%d-%H%M%S)"
AUTH_BACKUP="$AUTH_BACKUP_DIR/acore_auth-pre-faction-free-$TIMESTAMP.sql.gz"

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Verify shared authentication database =='

HEALTH="$(
    [local-home-path] inspect \
        --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$AUTH_CONTAINER"
)"

[[ "$HEALTH" == "healthy" ]] ||
    fail "Shared authentication database is not healthy: $HEALTH"

echo "Database health: $HEALTH"

echo
echo '== Current realm list =='

CURRENT_REALMS="$(
    [local-home-path] exec \
        "$AUTH_CONTAINER" \
        sh -lc '
            mysql \
                -uroot \
                -p"$MYSQL_ROOT_PASSWORD" \
                -Nse "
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
                "
        '
)"

printf '%s\n' "$CURRENT_REALMS"

REALM_ONE_COUNT="$(
    [local-home-path] exec \
        "$AUTH_CONTAINER" \
        sh -lc '
            mysql \
                -uroot \
                -p"$MYSQL_ROOT_PASSWORD" \
                -Nse "
                    SELECT COUNT(*)
                    FROM acore_auth.realmlist
                    WHERE id = 1
                      AND name = '\''Vanilla WotLK'\'';
                "
        '
)"

[[ "$REALM_ONE_COUNT" == "1" ]] ||
    fail 'Expected Vanilla realm ID 1 was not found exactly once'

REALM_TWO_COUNT="$(
    [local-home-path] exec \
        "$AUTH_CONTAINER" \
        sh -lc '
            mysql \
                -uroot \
                -p"$MYSQL_ROOT_PASSWORD" \
                -Nse "
                    SELECT COUNT(*)
                    FROM acore_auth.realmlist
                    WHERE id = 2
                       OR name = '\''Faction Free'\''
                       OR port = 8086;
                "
        '
)"

[[ "$REALM_TWO_COUNT" == "0" ]] ||
    fail 'Realm ID 2, name Faction Free, or port 8086 is already registered'

echo 'Realm ID 2, name Faction Free, and port 8086 are available.'

echo
echo '== Back up shared authentication database =='

mkdir -p "$AUTH_BACKUP_DIR"

if ! [local-home-path] exec \
        "$AUTH_CONTAINER" \
        sh -lc '
            exec mysqldump \
                -uroot \
                -p"$MYSQL_ROOT_PASSWORD" \
                --single-transaction \
                --quick \
                --routines \
                --events \
                --triggers \
                --hex-blob \
                --set-gtid-purged=OFF \
                --databases acore_auth
        ' |
        gzip -1 > "$AUTH_BACKUP"
then
    rm -f "$AUTH_BACKUP"
    fail 'Shared authentication database backup failed'
fi

[[ -s "$AUTH_BACKUP" ]] ||
    fail "Authentication backup is empty: $AUTH_BACKUP"

gzip -t "$AUTH_BACKUP" ||
    fail "Authentication backup failed verification: $AUTH_BACKUP"

sha256sum "$AUTH_BACKUP"
stat -c '%s bytes  %a  %U:%G  %n' "$AUTH_BACKUP"

echo
echo '== Register Faction Free realm =='

[local-home-path] exec \
    "$AUTH_CONTAINER" \
    sh -lc '
        mysql \
            -uroot \
            -p"$MYSQL_ROOT_PASSWORD" \
            --show-warnings \
            acore_auth <<'\''SQL'\''
START TRANSACTION;

INSERT INTO realmlist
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
    '\''Faction Free'\'',
    '\''127.0.0.1'\'',
    '\''127.0.0.1'\'',
    localSubnetMask,
    8086,
    icon,
    flag,
    timezone,
    allowedSecurityLevel,
    0,
    gamebuild
FROM realmlist
WHERE id = 1
  AND name = '\''Vanilla WotLK'\'';

SET @inserted_rows = ROW_COUNT();

COMMIT;

SELECT @inserted_rows;
SQL
    ' ||
    fail "Faction Free realm registration failed; backup is $AUTH_BACKUP"

echo
echo '== Verify shared realm list =='

FINAL_REALMS="$(
    [local-home-path] exec \
        "$AUTH_CONTAINER" \
        sh -lc '
            mysql \
                -uroot \
                -p"$MYSQL_ROOT_PASSWORD" \
                -Nse "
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
)"

printf '%s\n' "$FINAL_REALMS"

EXPECTED_REALMS=$'1\tVanilla WotLK\t127.0.0.1\t127.0.0.1\t8085\t12340\n2\tFaction Free\t127.0.0.1\t127.0.0.1\t8086\t12340'

[[ "$FINAL_REALMS" == "$EXPECTED_REALMS" ]] ||
    fail "Final realm list is incorrect; backup is $AUTH_BACKUP"

echo
echo 'Faction Free realm registered successfully.'
echo "Authentication backup: $AUTH_BACKUP"
echo
echo 'Vanilla WotLK: realm ID 1, port 8085'
echo 'Faction Free: realm ID 2, port 8086'
echo
echo 'The Faction Free worldserver was not started.'
BASH
```

### new message 124, block 1

Raw node: `c97e102a-edd1-488c-adbe-284ea3692b33`. Local paths withheld where present.

```bash
AUTH_CONTAINER=blaine-ac-vanilla-wotlk-database
```

### new message 124, block 2

Raw node: `c97e102a-edd1-488c-adbe-284ea3692b33`. Local paths withheld where present.

```text
== Verify shared authentication database ==
```

### old message 169, block 2

Raw node: `2ec764e0-7ca3-43a3-88c9-ddc88dbadfa3`. Local paths withheld where present.

```ini
ALE.Enabled = true
ALE.ScriptPath = "lua_scripts"
ALE.AutoReload = false
```


