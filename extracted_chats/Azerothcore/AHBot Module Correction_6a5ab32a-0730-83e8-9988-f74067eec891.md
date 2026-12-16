# AHBot Module Correction

- Conversation ID: `6a5ab32a-0730-83e8-9988-f74067eec891`
- Exported: 2026-12-16T02:14:30.739Z
- Scope: human-visible user/assistant messages on the active conversation branch
- Raw source: matching .raw.json archive containing the complete ChatGPT conversation endpoint response

---

## User

so apparently you're not no longer able to think. I need you to fix this problem. we needed a new chat, but it wasn't worth a hand-off because you weren't getting it anyway. you downloaded the wrong version of ahbot. I need the version that can be comma separated

## Assistant

You are correct. The installed module is wrong.

The required module is **`NathanHandley/mod-ah-bot-plus`**, not `azerothcore/mod-ah-bot`. Its configuration explicitly accepts multiple GUIDs separated by commas **without spaces**:

```ini
AuctionHouseBot.GUIDs = 2,3,4
AuctionHouseBot.EnableSeller = true
```

The module documents both `AuctionHouseBot.GUIDs = 3,4` and multiple-AHBot support. The current pinned upstream commit is `1822d96072a5168a775551fa5017ec947c9fbf7b`. citeturn659341view0turn234775view0turn620332view0

Give Codex this exact correction:

:::writing{variant="document" id="38417"}
The AHBot template was built with the wrong module.

The installed module:

- Repository: `https://github.com/azerothcore/mod-ah-bot`
- Current path: `/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-ahbot/modules/mod-ah-bot`
- Current wrong commit: `a680cc1c98290713e9b3d3289544af78e5186dc1`

must be replaced with:

- Repository: `https://github.com/NathanHandley/mod-ah-bot-plus.git`
- Required path: `/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-ahbot/modules/mod-ah-bot-plus`
- Pin commit: `1822d96072a5168a775551fa5017ec947c9fbf7b`

The required configuration is:

```ini
AuctionHouseBot.GUIDs = 2,3,4
AuctionHouseBot.EnableSeller = true
```

There must be no spaces between the GUIDs. All three characters—GUIDs 2, 3, and 4—are intentional AHBot identities.

Perform the complete correction under these constraints:

1. Work only in:
   - `/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-ahbot`
   - `/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/ahbot-template`
   - `/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/ahbot-template`
   - `/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/ahbot-template`

2. Stop only the Docker Compose project `blaine-ac-ahbot-template`.

3. Verify that the existing `modules/mod-ah-bot` remote is the wrong `azerothcore/mod-ah-bot` repository before moving it.

4. Move the wrong module outside the `modules` directory into a timestamped quarantine directory under:
   `/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-ahbot/replaced-modules/`

5. Clone `NathanHandley/mod-ah-bot-plus` into `modules/mod-ah-bot-plus` and checkout the exact pinned commit.

6. Verify directly from `conf/mod_ahbot.conf.dist` that:
   - `AuctionHouseBot.GUIDs` exists.
   - It supports comma-separated GUIDs.
   - The example for multiple GUIDs is present.

7. Remove or invalidate the AHBot template’s stale compiled build artifacts so no binary from the wrong module can be reused.

8. Rebuild the AHBot template cleanly through the existing Compose configuration:
   `/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/ahbot-template/compose.yaml`

   Use `/home/deck/bin/docker`, not an unqualified `docker` command.

9. Preserve the existing AHBot database, AHBot account, and characters. Do not delete:
   - `/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/ahbot-template`
   - account ID 2
   - character GUIDs 2, 3, and 4

10. Locate the deployed `mod_ahbot.conf` used by the rebuilt worldserver. Change only the required AHBot identity and seller settings:
    - `AuctionHouseBot.GUIDs = 2,3,4`
    - `AuctionHouseBot.EnableSeller = true`

11. Do not introduce the old keys `AuctionHouseBot.Account` or singular `AuctionHouseBot.GUID`.

12. Recreate and start the AHBot template services.

13. Verify:
    - The running image was rebuilt after the module replacement.
    - The worldserver loads `mod-ah-bot-plus`.
    - The effective configuration contains `AuctionHouseBot.GUIDs = 2,3,4`.
    - No startup error reports missing or invalid AHBot GUIDs.
    - The database still contains the three AHBot characters.

14. Report:
    - quarantined wrong-module path
    - correct module remote
    - correct module commit
    - effective configuration path
    - exact GUID configuration
    - rebuilt image IDs
    - container status
    - relevant worldserver log lines

Do not commit, push, delete the database, modify the baseline template, or alter unrelated configuration.
:::

This replaces the wrong implementation rather than attempting to adapt its singular-GUID configuration.

## Assistant

You pasted the **Codex instruction prompt into Bash**. That was my mistake—I gave you operational instructions rather than executable shell commands without making the distinction explicit.

The transcript shows that the correction **did not happen**:

- Bash attempted to execute the English sentences as commands.
- `/home/deck/bin/docker` ran without arguments and only printed its help text.
- `compose.yaml` was incorrectly treated as an executable file.
- No actual `git clone`, `git checkout`, `mv`, build cleanup, or `docker compose` command ran. fileciteturn0file0

Therefore, the wrong module and existing containers should still be unchanged.

Run this single **read-only checkpoint** in the terminal:

```bash
set -euo pipefail

BASE=/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-ahbot
COMPOSE=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/ahbot-template/compose.yaml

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
/home/deck/bin/docker compose \
    -p blaine-ac-ahbot-template \
    -f "$COMPOSE" \
    ps
```

This confirms the exact unchanged state before Codex performs the real replacement. The long correction prompt belongs in the **Codex input**, not at the `(deck@steamdeck ~)$` Bash prompt.

## User

(deck@steamdeck ~)$ set -euo pipefail

BASE=/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-ahbot
COMPOSE=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/ahbot-template/compose.yaml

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
/home/deck/bin/docker compose \
    -p blaine-ac-ahbot-template \
    -f "$COMPOSE" \
    ps

== Wrong module currently installed ==
origin  https://github.com/azerothcore/mod-ah-bot.git (fetch)
origin  https://github.com/azerothcore/mod-ah-bot.git (push)
Commit: a680cc1c98290713e9b3d3289544af78e5186dc1

== Correct module present? ==
modules/mod-ah-bot-plus is absent

== AHBot template containers ==
NAME                                   IMAGE                                               COMMAND                  SERVICE       CREATED             STATUS                       PORTS
blaine-ac-ahbot-template-authserver    blaine-ac-ahbot-template-authserver:34a8bd6655c0    "/usr/bin/env bash /…"   authserver    48 minutes ago      Up 48 minutes                127.0.0.1:3724->3724/tcp
blaine-ac-ahbot-template-database      mysql:8.4                                           "docker-entrypoint.s…"   database      About an hour ago   Up About an hour (healthy)   3306/tcp, 33060/tcp
blaine-ac-ahbot-template-worldserver   blaine-ac-ahbot-template-worldserver:34a8bd6655c0   "/usr/bin/env bash /…"   worldserver   48 minutes ago      Up 46 minutes                127.0.0.1:8085->8085/tcp
(deck@steamdeck ~)$

## Assistant

The checkpoint is clean. The correct replacement module supports multiple AHBot identities; the original module is the single-account/GUID implementation. citeturn128194search0turn128194search2

Paste this **entire block into the terminal**. It stops only the AHBot template and quarantines the wrong module; it does not touch the database or clone anything yet.

```bash
set -euo pipefail

BASE=/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-ahbot
COMPOSE=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/ahbot-template/compose.yaml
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

/home/deck/bin/docker compose \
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

/home/deck/bin/docker compose \
    -p blaine-ac-ahbot-template \
    -f "$COMPOSE" \
    ps -a
```

The expected result is three stopped AHBot-template containers and a reported quarantine path ending in `mod-ah-bot-wrong-<timestamp>`.

## User

(deck@steamdeck ~)$ set -euo pipefail

BASE=/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-ahbot
COMPOSE=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/ahbot-template/compose.yaml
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

/home/deck/bin/docker compose \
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

/home/deck/bin/docker compose \
    -p blaine-ac-ahbot-template \
    -f "$COMPOSE" \
    ps -a

== Verify wrong module ==
Remote: https://github.com/azerothcore/mod-ah-bot.git
Commit: a680cc1c98290713e9b3d3289544af78e5186dc1

== Stop only AHBot template services ==
[+] stop 4/4
 ✔ Container blaine-ac-ahbot-template-worldserver Stopped               1.1s
 ✔ Container blaine-ac-ahbot-template-authserver  Stopped               0.2s
 ✔ Container blaine-ac-ahbot-template-db-import   Stopped               0.0s
 ✔ Container blaine-ac-ahbot-template-database    Stopped               1.3s

== Quarantine wrong module ==

== Result ==
Quarantined module: /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-ahbot/replaced-modules/mod-ah-bot-wrong-20260717-161915

== Container state ==
NAME                                   IMAGE                                               COMMAND                  SERVICE       CREATED             STATUS                              PORTS
blaine-ac-ahbot-template-authserver    blaine-ac-ahbot-template-authserver:34a8bd6655c0    "/usr/bin/env bash /…"   authserver    54 minutes ago      Exited (0) 2 seconds ago            
blaine-ac-ahbot-template-database      mysql:8.4                                           "docker-entrypoint.s…"   database      About an hour ago   Exited (0) Less than a second ago   
blaine-ac-ahbot-template-db-import     blaine-ac-ahbot-template-db-import:34a8bd6655c0     "/usr/bin/env bash /…"   db-import     About an hour ago   Exited (0) About an hour ago        
blaine-ac-ahbot-template-worldserver   blaine-ac-ahbot-template-worldserver:34a8bd6655c0   "/usr/bin/env bash /…"   worldserver   54 minutes ago      Exited (0) 1 second ago             
(deck@steamdeck ~)$

## Assistant

The pinned commit exists, and its configuration explicitly states that `AuctionHouseBot.GUIDs` accepts multiple comma-separated values with no spaces, including the example `3,4`. citeturn293218view0turn293218view1

Paste this entire block into the terminal:

```bash
set -euo pipefail

BASE=/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-ahbot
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

This installs and verifies the correct source only. It does not rebuild, modify configuration, or restart the containers yet.

## User

(deck@steamdeck ~)$ set -euo pipefail

BASE=/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-ahbot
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

== Preflight ==
Destination: /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-ahbot/modules/mod-ah-bot-plus
Remote:      https://github.com/NathanHandley/mod-ah-bot-plus.git
Pin:         1822d96072a5168a775551fa5017ec947c9fbf7b

== Clone correct module ==
Cloning into '/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-ahbot/modules/mod-ah-bot-plus'...
remote: Enumerating objects: 1450, done.
remote: Counting objects: 100% (538/538), done.
remote: Compressing objects: 100% (95/95), done.
remote: Total 1450 (delta 491), reused 443 (delta 443), pack-reused 912 (from 1)
Receiving objects: 100% (1450/1450), 841.60 KiB | 915.00 KiB/s, done.
Resolving deltas: 100% (884/884), done.

== Checkout exact pinned commit ==
HEAD is now at 1822d96 Fix typo in mod_ahbot.conf.dist comments

== Verify repository identity ==
Remote: https://github.com/NathanHandley/mod-ah-bot-plus.git
Commit: 1822d96072a5168a775551fa5017ec947c9fbf7b

== Verify multi-GUID configuration contract ==
49:#    AuctionHouseBot.GUIDs
52:#        It can be a single value or multiple values that are separated by a
53:#        comma (do not have spaces!).  Note: a GUID of "0" will be ignored!
57:#        AuctionHouseBot.GUIDs = 3 <- Only character with GUID 3
58:#        AuctionHouseBot.GUIDs = 3,4 <- Both characters with GUID 3 and 4
79:AuctionHouseBot.GUIDs = 0

== Installed module status ==
1822d96 (HEAD) Fix typo in mod_ahbot.conf.dist comments

Correct module installed and verified at:
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-ahbot/modules/mod-ah-bot-plus
(deck@steamdec

## Assistant

The correct module is now installed and pinned exactly at:

```text
1822d96072a5168a775551fa5017ec947c9fbf7b
```

The multi-GUID contract is verified, including:

```ini
AuctionHouseBot.GUIDs = 3,4
```

Before deleting build artifacts, inspect the Compose build wiring and locate every existing AHBot configuration file. Paste this entire block into the terminal:

```bash
set -euo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
BASE="$ROOT/repositories/derived/azerothcore-wotlk-ahbot"
COMPOSE_DIR="$ROOT/linux/containers/ahbot-template"
COMPOSE="$COMPOSE_DIR/compose.yaml"
BUILD="$ROOT/linux/builds/ahbot-template"
RUNTIME="$ROOT/linux/runtime/ahbot-template"

printf '\n== Compose file ==\n'
sed -n '1,260p' "$COMPOSE"

printf '\n== Resolved Compose configuration ==\n'
/home/deck/bin/docker compose \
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
/home/deck/bin/docker compose \
    -p blaine-ac-ahbot-template \
    -f "$COMPOSE" \
    ps -a
```

This is read-only. It will reveal exactly which build directory must be invalidated and where the effective `mod_ahbot.conf` is generated or mounted.

## Assistant

The inspection identified the exact issue:

- The effective worldserver config is `/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/ahbot-template/etc/modules/mod_ahbot.conf`.
- Both runtime AHBot files still belong to the old module and contain `AuctionHouseBot.Account` plus singular `AuctionHouseBot.GUID`.
- The stale build cache is isolated under `linux/builds/ahbot-template/buildkit-cache`. fileciteturn1file0

Paste this entire block into the terminal. It backs up the old module configs, installs the correct config, sets GUIDs `2,3,4`, and invalidates the old build cache without deleting it.

```bash
set -euo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

One security issue surfaced: `docker compose config` expanded and printed the MySQL root password in the uploaded terminal output. Do not repost that output; the credential should be rotated after the AHBot recovery is complete.

## User

that crashed

## Assistant

Yes. I caused that by telling you to run `set -euo pipefail` directly in your interactive terminal. When one verification command failed, Bash exited and likely closed the terminal session.

Open a new terminal and run this **read-only recovery check**. It is isolated in a subshell and cannot close your terminal:

```bash
bash <<'BASH'
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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
/home/deck/bin/docker compose \
    -p blaine-ac-ahbot-template \
    -f "$COMPOSE" \
    ps -a 2>&1 || true

echo
echo '== Check complete =='
BASH
```

This will establish exactly how far the previous block got before it failed. Do not rerun the failed block.

## User

(deck@steamdeck ~)$ bash <<'BASH'
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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
/home/deck/bin/docker compose \
    -p blaine-ac-ahbot-template \
    -f "$COMPOSE" \
    ps -a 2>&1 || true

echo
echo '== Check complete =='
BASH

== Correct module ==
https://github.com/NathanHandley/mod-ah-bot-plus.git
1822d96072a5168a775551fa5017ec947c9fbf7b

== Runtime configuration files ==
-rw-r--r-- 1 100999 100999 12424 Jul 17 15:26 /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/ahbot-template/etc/modules/mod_ahbot.conf
-rw-r--r-- 1 100999 100999 12424 Jul 17 14:59 /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/ahbot-template/etc/modules/mod_ahbot.conf.dist

== Effective AHBot settings ==
107:AuctionHouseBot.EnableSeller = 0
113:AuctionHouseBot.Account = 0
114:AuctionHouseBot.GUID = 0

== Configuration backups ==

== Build cache directories ==
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/ahbot-template/buildkit-cache

== AHBot containers ==
NAME                                   IMAGE                                               COMMAND                  SERVICE       CREATED             STATUS                         PORTS
blaine-ac-ahbot-template-authserver    blaine-ac-ahbot-template-authserver:34a8bd6655c0    "/usr/bin/env bash /…"   authserver    58 minutes ago      Exited (0) 4 minutes ago       
blaine-ac-ahbot-template-database      mysql:8.4                                           "docker-entrypoint.s…"   database      About an hour ago   Exited (0) 4 minutes ago       
blaine-ac-ahbot-template-db-import     blaine-ac-ahbot-template-db-import:34a8bd6655c0     "/usr/bin/env bash /…"   db-import     About an hour ago   Exited (0) About an hour ago   
blaine-ac-ahbot-template-worldserver   blaine-ac-ahbot-template-worldserver:34a8bd6655c0   "/usr/bin/env bash /…"   worldserver   58 minutes ago      Exited (0) 4 minutes ago       

== Check complete ==
(deck@steamdeck ~)$

## Assistant

The failed block made **no changes**. The first write step never completed. The likely cause is that the runtime files are owned by UID/GID `100999`, so the `deck` user could not create the backup directory or replace them directly.

Use this safer block. It runs inside a separate Bash process, uses `sudo` only for the protected runtime directory, and cannot close your terminal.

```bash
bash <<'BASH'
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

Expected effective settings:

```ini
AuctionHouseBot.EnableSeller = true
AuctionHouseBot.GUIDs = 2,3,4
```

## User

(deck@steamdeck ~)$ bash <<'BASH'
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

== Verify source module ==
Module commit verified: 1822d96072a5168a775551fa5017ec947c9fbf7b

== Create and verify replacement config ==
77:AuctionHouseBot.EnableSeller = true
79:AuctionHouseBot.GUIDs = 2,3,4

== Request permission for runtime replacement ==

We trust you have received the usual lecture from the local System
Administrator. It usually boils down to these three things:

    #1) Respect the privacy of others.
    #2) Think before you type.
    #3) With great power comes great responsibility.

For security reasons, the password you type will not be visible.

[sudo] password for deck: 
Sorry, try again.
[sudo] password for deck:

## Assistant

Press **Ctrl+C** to cancel the current password prompt. Nothing has been changed yet because `sudo -v` failed before the backup or replacement steps.

Then run this block. It uses the existing worldserver image as container UID `1000`, which corresponds to the host ownership shown as UID `100999`.

```bash
bash <<'BASH'
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

/home/deck/bin/docker image inspect "$IMAGE" >/dev/null 2>&1 ||
    fail "Required local image is missing: $IMAGE"

echo "Module pin: $PIN"
echo "Runtime ownership:"
stat -c '  %u:%g %a %n' \
    "$RUNTIME_MODULES" \
    "$RUNTIME_MODULES/mod_ahbot.conf" \
    "$RUNTIME_MODULES/mod_ahbot.conf.dist"

echo
echo '== Replace configuration through container ownership =='

/home/deck/bin/docker run --rm \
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

This only replaces the two runtime AHBot configuration files. It does not alter the build cache, database, images, or stopped containers.

## User

(deck@steamdeck ~)$ bash <<'BASH'
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

/home/deck/bin/docker image inspect "$IMAGE" >/dev/null 2>&1 ||
    fail "Required local image is missing: $IMAGE"

echo "Module pin: $PIN"
echo "Runtime ownership:"
stat -c '  %u:%g %a %n' \
    "$RUNTIME_MODULES" \
    "$RUNTIME_MODULES/mod_ahbot.conf" \
    "$RUNTIME_MODULES/mod_ahbot.conf.dist"

echo
echo '== Replace configuration through container ownership =='

/home/deck/bin/docker run --rm \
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

== Preflight ==
Module pin: 1822d96072a5168a775551fa5017ec947c9fbf7b
Runtime ownership:
  100999:100999 755 /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/ahbot-template/etc/modules
  100999:100999 644 /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/ahbot-template/etc/modules/mod_ahbot.conf
  100999:100999 644 /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/ahbot-template/etc/modules/mod_ahbot.conf.dist

== Replace configuration through container ownership ==
Backup: /runtime/replaced-ahbot-config-20260717-163032

== Verify effective configuration ==
77:AuctionHouseBot.EnableSeller = true
79:AuctionHouseBot.GUIDs = 2,3,4

Configuration replacement completed.
Backup directory:
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/ahbot-template/etc/modules/replaced-ahbot-config-20260717-163032
(deck@steamdeck ~)$

## Assistant

The configuration correction succeeded:

```ini
AuctionHouseBot.EnableSeller = true
AuctionHouseBot.GUIDs = 2,3,4
```

The old configuration is preserved at:

```text
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/ahbot-template/etc/modules/replaced-ahbot-config-20260717-163032
```

Now rebuild from the corrected source. This block runs in an isolated Bash process, keeps the containers stopped, quarantines the old cache, and records the full build log.

```bash
bash <<'BASH'
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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
    /home/deck/bin/docker compose \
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
    if /home/deck/bin/docker image inspect "$IMAGE" >/dev/null 2>&1; then
        /home/deck/bin/docker image inspect \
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

/home/deck/bin/docker compose \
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
    /home/deck/bin/docker image inspect \
        --format '{{.RepoTags}} {{.Id}} {{.Created}}' \
        "$IMAGE" ||
        fail "Expected rebuilt image is missing: $IMAGE"
done

echo
echo '== Container state =='

/home/deck/bin/docker compose \
    -p blaine-ac-ahbot-template \
    -f "$COMPOSE" \
    ps -a

echo
echo 'Clean rebuild completed.'
echo "Build log: $LOG"
echo 'Containers remain stopped.'
BASH
```

Do not start the containers until the rebuild reports `Clean rebuild completed.`

## User

(deck@steamdeck ~)$ bash <<'BASH'
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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
    /home/deck/bin/docker compose \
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
    if /home/deck/bin/docker image inspect "$IMAGE" >/dev/null 2>&1; then
        /home/deck/bin/docker image inspect \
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

/home/deck/bin/docker compose \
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
    /home/deck/bin/docker image inspect \
        --format '{{.RepoTags}} {{.Id}} {{.Created}}' \
        "$IMAGE" ||
        fail "Expected rebuilt image is missing: $IMAGE"
done

echo
echo '== Container state =='

/home/deck/bin/docker compose \
    -p blaine-ac-ahbot-template \
    -f "$COMPOSE" \
    ps -a

echo
echo 'Clean rebuild completed.'
echo "Build log: $LOG"
echo 'Containers remain stopped.'
BASH

== Preflight verification ==
Module commit: 1822d96072a5168a775551fa5017ec947c9fbf7b
Effective config: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/ahbot-template/etc/modules/mod_ahbot.conf
All AHBot-template containers are stopped.

== Existing image IDs ==
[blaine-ac-ahbot-template-db-import:34a8bd6655c0] sha256:8ae6706c3691454f05b57a8582899436cd776da0137f92e3119bc407e2acb90e 2026-07-17T22:04:19.061699649Z
Image absent: blaine-ac-ahbot-template-client-data:34a8bd6655c0
[blaine-ac-ahbot-template-authserver:34a8bd6655c0] sha256:614c75b832decbab2caebb1baa285a520d9d4b110e7baf0a52f8b9f4d08a3576 2026-07-17T21:34:37.33816771Z
[blaine-ac-ahbot-template-worldserver:34a8bd6655c0] sha256:df335f658d72b978dfdc02e7c93adeda6eebe90408d6ace927c38269ba4542a8 2026-07-17T21:34:37.540903958Z

== Quarantine stale BuildKit cache ==
Old cache moved to: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/ahbot-template/buildkit-cache-wrong-module-20260717-163148

== Clean rebuild from corrected source ==
Build log: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/ahbot-template/rebuild-mod-ah-bot-plus-20260717-163148.log

--progress is a global compose flag, better use `docker compose --progress xx build ...
 Image blaine-ac-ahbot-template-db-import:34a8bd6655c0 Building 
 Image blaine-ac-ahbot-template-client-data:34a8bd6655c0 Building 
 Image blaine-ac-ahbot-template-authserver:34a8bd6655c0 Building 
 Image blaine-ac-ahbot-template-worldserver:34a8bd6655c0 Building 
#1 [internal] load local bake definitions
#1 reading from stdin 4.51kB done
#1 DONE 0.0s
Cache export is not supported for the docker driver.

Switch to a different driver, or turn on the containerd image store, and try again.

Learn more at https://docs.docker.com/go/build-cache-backends/


ERROR: Docker Compose build failed with status 1. Log: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/ahbot-template/rebuild-mod-ah-bot-plus-20260717-163148.log
(1)(deck@steamdeck ~)$

## Assistant

The source code did not fail. Docker stopped before any Dockerfile stage ran because the Compose file requests a local cache export, while the active default `docker` builder cannot export that cache unless the containerd image store is enabled. citeturn744636search3turn744636search4

The old cache is safely quarantined. The existing images were not replaced.

Run this. It creates a temporary Compose copy with only `cache_from` and `cache_to` removed, validates it without exposing the database password, performs the clean rebuild, and deletes the temporary file afterward. The original `compose.yaml` remains unchanged.

```bash
bash <<'BASH'
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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
    /home/deck/bin/docker compose \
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

/home/deck/bin/docker compose \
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

/home/deck/bin/docker compose \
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
    /home/deck/bin/docker image inspect \
        --format '{{.RepoTags}} {{.Id}} {{.Created}}' \
        "$IMAGE" ||
        fail "Expected rebuilt image is missing: $IMAGE"
done

echo
echo '== Container state =='

/home/deck/bin/docker compose \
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

A successful run will end with `Clean rebuild completed successfully.` Docker documents `--no-cache` as the supported mechanism for forcing Compose to rebuild all Dockerfile layers. citeturn744636search0turn744636search1

## User

what I'm hoping is that we can get a successful skeleton/template, and bust out a server with a mod added to the skeleton

## Assistant

Yes. That is the correct target architecture.

The AHBot work should produce the **first validated server-template pipeline**, not merely one working AHBot server. Once complete, adding another module should be a controlled derivation rather than rebuilding the entire architecture manually.

The intended flow should be:

1. **Immutable skeleton**
   - Clean AzerothCore checkout at the approved core commit.
   - Standard Dockerfile and Compose structure.
   - Standard runtime, logs, data, database, and build directories.
   - No module-specific code or configuration.

2. **Derived server source**
   - Copy or worktree the skeleton into a named derived source tree.
   - Clone the selected module into `modules/`.
   - Pin the module to an exact commit.
   - Record the core and module provenance.

3. **Dedicated server instance**
   - Separate Compose project name.
   - Separate database directory.
   - Separate runtime configuration.
   - Separate logs, client data, ports, networks, and BuildKit cache.
   - Images tagged for that server instance.

4. **Automated module configuration**
   - Populate the module’s actual `.conf.dist`.
   - Generate its effective `.conf`.
   - Apply only declared overrides.
   - Never reuse configuration from a different module with a similar name.

5. **Build and verification**
   - Build from the derived source.
   - Initialize or upgrade the dedicated databases.
   - Start the server.
   - Confirm the module loaded.
   - Confirm its configuration is effective.
   - Confirm expected database state and gameplay behavior.

The final experience should effectively be:

```text
Create server: ahbot-template
Core source: approved skeleton
Module: NathanHandley/mod-ah-bot-plus
Module commit: 1822d960...
Config overrides:
  AuctionHouseBot.EnableSeller = true
  AuctionHouseBot.GUIDs = 2,3,4
```

Then the system produces:

```text
repositories/derived/azerothcore-wotlk-ahbot/
linux/containers/ahbot-template/
linux/runtime/ahbot-template/
linux/databases/ahbot-template/
linux/builds/ahbot-template/
```

The current AHBot instance is the **reference implementation** for proving that process. The wrong-module problem exposed several requirements the finished template must handle automatically:

- Exact repository and commit validation.
- Module-specific configuration replacement.
- Prevention of stale compiled-module reuse.
- Compatible Docker builder behavior.
- Isolated databases and runtime files.
- Post-start module and configuration verification.

Once AHBot works, we should convert the successful procedure into a repeatable scaffold command or Codex workflow. At that point, “busting out a server with a mod” should mean supplying the server name, module repository, commit, and configuration overrides—not manually reconstructing Docker, directories, and database wiring every time.

## User

#24 835.2 [100%] Built target worldserver
#24 835.3 -- Installing: /azerothcore/env/dist/etc/authserver.conf.dist
#24 835.3 -- Installing: /azerothcore/env/dist/bin/authserver
#24 835.3 -- Set non-toolchain portion of runtime path of "/azerothcore/env/dist/bin/authserver" to "/azerothcore/env/dist/lib"
#24 835.3 -- Installing: /azerothcore/env/dist/etc/worldserver.conf.dist
#24 835.3 -- Installing: /azerothcore/env/dist/bin/worldserver
#24 836.9 -- Set non-toolchain portion of runtime path of "/azerothcore/env/dist/bin/worldserver" to "/azerothcore/env/dist/lib"
#24 836.9 -- Installing: /azerothcore/env/dist/etc/dbimport.conf.dist
#24 836.9 -- Installing: /azerothcore/env/dist/bin/dbimport
#24 836.9 -- Set non-toolchain portion of runtime path of "/azerothcore/env/dist/bin/dbimport" to "/azerothcore/env/dist/lib"
#24 836.9 -- Installing: /azerothcore/env/dist/bin/map_extractor
#24 837.0 -- Set non-toolchain portion of runtime path of "/azerothcore/env/dist/bin/map_extractor" to "/azerothcore/env/dist/lib"
#24 837.0 -- Installing: /azerothcore/env/dist/bin/mmaps_generator
#24 837.1 -- Set non-toolchain portion of runtime path of "/azerothcore/env/dist/bin/mmaps_generator" to "/azerothcore/env/dist/lib"
#24 837.1 -- Installing: /azerothcore/env/dist/bin/mmaps-config.yaml
#24 837.1 -- Installing: /azerothcore/env/dist/bin/vmap4_assembler
#24 837.1 -- Set non-toolchain portion of runtime path of "/azerothcore/env/dist/bin/vmap4_assembler" to "/azerothcore/env/dist/lib"
#24 837.1 -- Installing: /azerothcore/env/dist/bin/vmap4_extractor
#24 837.1 -- Set non-toolchain portion of runtime path of "/azerothcore/env/dist/bin/vmap4_extractor" to "/azerothcore/env/dist/lib"
#24 837.1 -- Installing: /azerothcore/env/dist/etc/modules/mod_ahbot.conf.dist
#24 DONE 837.8s

#25 [authserver runtime 2/4] COPY --from=build /azerothcore/env/dist/etc/ /azerothcore/env/ref/etc
#25 DONE 0.0s

#26 [db-import runtime 3/4] RUN userdel --remove ubuntu   && addgroup --gid "1000" "acore"   && adduser --disabled-password --gecos '' --uid "1000" --gid "1000" "acore"   && passwd -d "acore"   && chown -R "acore:acore" /azerothcore
#26 0.237 userdel: ubuntu mail spool (/var/mail/ubuntu) not found
#26 0.319 info: Adding group `acore' (GID 1000) ...
#26 0.387 info: Adding user `acore' ...
#26 0.391 info: Adding new user `acore' (1000) with group `acore (1000)' ...
#26 0.431 info: Creating home directory `/home/acore' ...
#26 0.437 info: Copying files from `/etc/skel' ...
#26 0.479 info: Adding new user `acore' to supplemental / extra groups `users' ...
#26 0.483 info: Adding user `acore' to group `users' ...
#26 0.522 passwd: password changed.
#26 DONE 0.6s

#27 [worldserver runtime 4/4] COPY --chown=1000:1000      --chmod=755      apps/docker/entrypoint.sh /azerothcore/entrypoint.sh
#27 DONE 0.0s

#28 [db-import build 7/8] WORKDIR /azerothcore/build
#28 CACHED

#29 [db-import build 4/8] COPY deps /azerothcore/deps
#29 CACHED

#30 [db-import build 2/8] COPY CMakeLists.txt /azerothcore/CMakeLists.txt
#30 CACHED

#31 [db-import build 5/8] COPY src /azerothcore/src
#31 CACHED

#32 [db-import build 3/8] COPY conf /azerothcore/conf
#32 CACHED

#33 [db-import build 8/8] RUN --mount=type=cache,target=/ccache,sharing=locked     --mount=type=bind,target=/azerothcore/.git,source=.git     git config --global --add safe.directory /azerothcore     && cmake /azerothcore        -DCMAKE_INSTALL_PREFIX="/azerothcore/env/dist"         -DAPPS_BUILD="all"                                     -DTOOLS_BUILD="all"                          -DSCRIPTS="static"                                  -DMODULES="static"                                  -DWITH_WARNINGS="ON"                      -DCMAKE_BUILD_TYPE="RelWithDebInfo"                            -DCMAKE_CXX_COMPILER="clang++"                         -DCMAKE_C_COMPILER="clang"                             -DCMAKE_CXX_COMPILER_LAUNCHER="ccache"                 -DCMAKE_C_COMPILER_LAUNCHER="ccache"                   -DBoost_USE_STATIC_LIBS="ON"                        && cmake --build . --config "RelWithDebInfo" -j $(($(nproc) + 1))     && cmake --install . --config "RelWithDebInfo"
#33 CACHED

#34 [db-import runtime 2/4] COPY --from=build /azerothcore/env/dist/etc/ /azerothcore/env/ref/etc
#34 CACHED

#35 [db-import runtime 3/4] RUN userdel --remove ubuntu   && addgroup --gid "1000" "acore"   && adduser --disabled-password --gecos '' --uid "1000" --gid "1000" "acore"   && passwd -d "acore"   && chown -R "acore:acore" /azerothcore
#35 CACHED

#36 [db-import runtime 4/4] COPY --chown=1000:1000      --chmod=755      apps/docker/entrypoint.sh /azerothcore/entrypoint.sh
#36 CACHED

#37 [db-import build 6/8] COPY modules /azerothcore/modules
#37 CACHED

#38 [authserver authserver 1/1] COPY --chown=acore:acore      --from=build      /azerothcore/env/dist/bin/authserver /azerothcore/env/dist/bin/authserver
#38 DONE 0.1s

#39 [db-import db-import 1/3] COPY --chown=acore:acore     data data
#39 ...

#40 [worldserver worldserver 1/1] COPY --chown=acore:acore      --from=build      /azerothcore/env/dist/bin/worldserver /azerothcore/env/dist/bin/worldserver
#40 DONE 1.2s

#41 [worldserver] exporting to image
#41 exporting layers
#41 exporting layers 5.2s done
#41 writing image sha256:0a4a3914fbcd03cff1677062810d7667550ccd45bc24ac5477cdd5ba6636e9b3 0.0s done
#41 naming to docker.io/library/blaine-ac-ahbot-template-worldserver:34a8bd6655c0
#41 naming to docker.io/library/blaine-ac-ahbot-template-worldserver:34a8bd6655c0 0.1s done
#41 ...

#42 [authserver] exporting to image
#42 exporting layers 6.2s done
#42 writing image sha256:85d74be5bce60501fb5a42e15f1985aaae8719023133bd9751167684395c9c84 0.1s done
#42 naming to docker.io/library/blaine-ac-ahbot-template-authserver:34a8bd6655c0 0.1s done
#42 DONE 6.7s

#41 [worldserver] exporting to image
#41 DONE 6.0s

#39 [db-import db-import 1/3] COPY --chown=acore:acore     data data
#39 ...

#43 [authserver] resolving provenance for metadata file
#43 DONE 0.3s

#39 [db-import db-import 1/3] COPY --chown=acore:acore     data data
#39 ...

#44 [worldserver] resolving provenance for metadata file
#44 DONE 0.0s

#39 [db-import db-import 1/3] COPY --chown=acore:acore     data data
#39 DONE 18.7s

#45 [db-import db-import 2/3] COPY --chown=acore:acore     modules modules
#45 DONE 0.2s

#46 [db-import db-import 3/3] COPY --chown=acore:acore     --from=build      /azerothcore/env/dist/bin/dbimport /azerothcore/env/dist/bin/dbimport
#46 DONE 0.1s

#47 [db-import] exporting to image
#47 exporting layers
#47 exporting layers 6.6s done
#47 writing image sha256:cd9abd886d3dee951448e91bec2378a27ba51218b095a8dfd0abea264ec956f7 done
#47 naming to docker.io/library/blaine-ac-ahbot-template-db-import:34a8bd6655c0 done
#47 DONE 6.6s

#48 [db-import] resolving provenance for metadata file
#48 DONE 0.0s
 Image blaine-ac-ahbot-template-db-import:34a8bd6655c0 Built 
 Image blaine-ac-ahbot-template-worldserver:34a8bd6655c0 Built 
 Image blaine-ac-ahbot-template-authserver:34a8bd6655c0 Built 
 Image blaine-ac-ahbot-template-client-data:34a8bd6655c0 Built 

== Rebuilt image IDs ==
[blaine-ac-ahbot-template-db-import:34a8bd6655c0] sha256:cd9abd886d3dee951448e91bec2378a27ba51218b095a8dfd0abea264ec956f7 2026-07-17T16:50:36.046683948-07:00
[blaine-ac-ahbot-template-client-data:34a8bd6655c0] sha256:e93ae2b346fd24c7acbc83df6e84b7199ca07128726c2bdea5f13b2c09d1152e 2026-07-17T16:34:58.330461345-07:00
[blaine-ac-ahbot-template-authserver:34a8bd6655c0] sha256:85d74be5bce60501fb5a42e15f1985aaae8719023133bd9751167684395c9c84 2026-07-17T16:50:17.17805702-07:00
[blaine-ac-ahbot-template-worldserver:34a8bd6655c0] sha256:0a4a3914fbcd03cff1677062810d7667550ccd45bc24ac5477cdd5ba6636e9b3 2026-07-17T16:50:18.267377195-07:00

== Container state ==
NAME                                   IMAGE                                                                     COMMAND                  SERVICE       CREATED             STATUS                      PORTS
blaine-ac-ahbot-template-authserver    sha256:614c75b832decbab2caebb1baa285a520d9d4b110e7baf0a52f8b9f4d08a3576   "/usr/bin/env bash /…"   authserver    About an hour ago   Exited (0) 31 minutes ago   
blaine-ac-ahbot-template-database      mysql:8.4                                                                 "docker-entrypoint.s…"   database      2 hours ago         Exited (0) 31 minutes ago   
blaine-ac-ahbot-template-db-import     sha256:8ae6706c3691454f05b57a8582899436cd776da0137f92e3119bc407e2acb90e   "/usr/bin/env bash /…"   db-import     2 hours ago         Exited (0) 2 hours ago      
blaine-ac-ahbot-template-worldserver   sha256:df335f658d72b978dfdc02e7c93adeda6eebe90408d6ace927c38269ba4542a8   "/usr/bin/env bash /…"   worldserver   About an hour ago   Exited (0) 31 minutes ago   

Clean rebuild completed successfully.
Build log: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/ahbot-template/rebuild-mod-ah-bot-plus-no-external-cache-20260717-163411.log
Containers remain stopped.
(deck@steamdeck ~

## Assistant

The corrected module compiled successfully. The old stopped containers still reference the obsolete images, so the next operation must **recreate** them from the new image IDs.

Paste this block into the terminal:

```bash
bash <<'BASH'
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

/home/deck/bin/docker compose \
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
        /home/deck/bin/docker inspect \
            --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
            "$DATABASE" 2>/dev/null || true
    )"

    DBIMPORT_STATUS="$(
        /home/deck/bin/docker inspect \
            --format '{{.State.Status}}:{{.State.ExitCode}}' \
            "$DBIMPORT" 2>/dev/null || true
    )"

    CLIENTDATA_STATUS="$(
        /home/deck/bin/docker inspect \
            --format '{{.State.Status}}:{{.State.ExitCode}}' \
            "$CLIENTDATA" 2>/dev/null || true
    )"

    AUTH_STATUS="$(
        /home/deck/bin/docker inspect \
            --format '{{.State.Status}}' \
            "$AUTHSERVER" 2>/dev/null || true
    )"

    WORLD_STATUS="$(
        /home/deck/bin/docker inspect \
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
        /home/deck/bin/docker inspect \
            --format '{{.Image}}' \
            "$CONTAINER"
    )"

    EXPECTED_ID="$(
        /home/deck/bin/docker image inspect \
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

/home/deck/bin/docker exec "$WORLDSERVER" \
    grep -nE \
    '^[[:space:]]*AuctionHouseBot\.(EnableSeller|GUIDs?|Account)[[:space:]]*=' \
    /azerothcore/env/dist/etc/modules/mod_ahbot.conf ||
    fail 'Could not read AHBot configuration inside worldserver'

/home/deck/bin/docker exec "$WORLDSERVER" \
    grep -Fxq \
    'AuctionHouseBot.EnableSeller = true' \
    /azerothcore/env/dist/etc/modules/mod_ahbot.conf ||
    fail 'Worldserver seller setting is incorrect'

/home/deck/bin/docker exec "$WORLDSERVER" \
    grep -Fxq \
    'AuctionHouseBot.GUIDs = 2,3,4' \
    /azerothcore/env/dist/etc/modules/mod_ahbot.conf ||
    fail 'Worldserver GUID setting is incorrect'

echo
echo '== Verify preserved AHBot account and characters =='

/home/deck/bin/docker exec "$DATABASE" \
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
    /home/deck/bin/docker logs "$WORLDSERVER" 2>&1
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

/home/deck/bin/docker compose \
    -p "$PROJECT" \
    -f "$COMPOSE" \
    ps -a

echo
echo 'AHBot template recreation and primary verification completed.'
BASH
```

The key success conditions are:

- `db-import` and `client-data-init` exit with code `0`.
- `authserver` and `worldserver` are running.
- The running containers use the newly rebuilt image hashes.
- The worldserver sees `AuctionHouseBot.GUIDs = 2,3,4`.
- Account `2` and characters `2`, `3`, and `4` remain in the database.
- No AHBot-specific startup error appears.

This is the point where the AHBot instance either becomes the first successful derived-server template or exposes the final module-specific database/runtime issue.

## User

(deck@steamdeck ~)$ bash <<'BASH'
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

/home/deck/bin/docker compose \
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
        /home/deck/bin/docker inspect \
            --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
            "$DATABASE" 2>/dev/null || true
    )"

    DBIMPORT_STATUS="$(
        /home/deck/bin/docker inspect \
            --format '{{.State.Status}}:{{.State.ExitCode}}' \
            "$DBIMPORT" 2>/dev/null || true
    )"

    CLIENTDATA_STATUS="$(
        /home/deck/bin/docker inspect \
            --format '{{.State.Status}}:{{.State.ExitCode}}' \
            "$CLIENTDATA" 2>/dev/null || true
    )"

    AUTH_STATUS="$(
        /home/deck/bin/docker inspect \
            --format '{{.State.Status}}' \
            "$AUTHSERVER" 2>/dev/null || true
    )"

    WORLD_STATUS="$(
        /home/deck/bin/docker inspect \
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
        /home/deck/bin/docker inspect \
            --format '{{.Image}}' \
            "$CONTAINER"
    )"

    EXPECTED_ID="$(
        /home/deck/bin/docker image inspect \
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

/home/deck/bin/docker exec "$WORLDSERVER" \
    grep -nE \
    '^[[:space:]]*AuctionHouseBot\.(EnableSeller|GUIDs?|Account)[[:space:]]*=' \
    /azerothcore/env/dist/etc/modules/mod_ahbot.conf ||
    fail 'Could not read AHBot configuration inside worldserver'

/home/deck/bin/docker exec "$WORLDSERVER" \
    grep -Fxq \
    'AuctionHouseBot.EnableSeller = true' \
    /azerothcore/env/dist/etc/modules/mod_ahbot.conf ||
    fail 'Worldserver seller setting is incorrect'

/home/deck/bin/docker exec "$WORLDSERVER" \
    grep -Fxq \
    'AuctionHouseBot.GUIDs = 2,3,4' \
    /azerothcore/env/dist/etc/modules/mod_ahbot.conf ||
    fail 'Worldserver GUID setting is incorrect'

echo
echo '== Verify preserved AHBot account and characters =='

/home/deck/bin/docker exec "$DATABASE" \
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
    /home/deck/bin/docker logs "$WORLDSERVER" 2>&1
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

/home/deck/bin/docker compose \
    -p "$PROJECT" \
    -f "$COMPOSE" \
    ps -a

echo
echo 'AHBot template recreation and primary verification completed.'
BASH

== Preflight ==
Effective configuration verified:
77:AuctionHouseBot.EnableSeller = true
79:AuctionHouseBot.GUIDs = 2,3,4

== Recreate services from rebuilt images ==
[+] up 5/5
 ✔ Container blaine-ac-ahbot-template-client-data-init Exited           6.6s
 ✔ Container blaine-ac-ahbot-template-database         Healthy          6.6s
 ✔ Container blaine-ac-ahbot-template-db-import        Exited           7.1s
 ✔ Container blaine-ac-ahbot-template-worldserver      Started          7.3s
 ✔ Container blaine-ac-ahbot-template-authserver       Started          7.3s

== Verify initialization and startup ==
Database=healthy    DB-import=exited:0   Client-data=exited:0   Auth=running    World=running   

== Verify containers use rebuilt images ==
blaine-ac-ahbot-template-db-import            sha256:cd9abd886d3dee951448e91bec2378a27ba51218b095a8dfd0abea264ec956f7
blaine-ac-ahbot-template-client-data-init     sha256:e93ae2b346fd24c7acbc83df6e84b7199ca07128726c2bdea5f13b2c09d1152e
blaine-ac-ahbot-template-authserver           sha256:85d74be5bce60501fb5a42e15f1985aaae8719023133bd9751167684395c9c84
blaine-ac-ahbot-template-worldserver          sha256:0a4a3914fbcd03cff1677062810d7667550ccd45bc24ac5477cdd5ba6636e9b3

== Verify effective configuration inside worldserver ==
77:AuctionHouseBot.EnableSeller = true
79:AuctionHouseBot.GUIDs = 2,3,4

== Verify preserved AHBot account and characters ==
mysql: [Warning] Using a password on the command line interface can be insecure.
2       AHBOT
2       2       Pillips 5       8       1
3       2       Lohuuk  6       3       1
4       2       Dezaredor       4       5       1

== AHBot-related worldserver log lines ==
> mod_ahbot.conf

== AHBot-specific startup errors ==
No AHBot-specific startup errors detected.

== Final Compose state ==
NAME                                        IMAGE                                               COMMAND                  SERVICE            CREATED         STATUS                     PORTS
blaine-ac-ahbot-template-authserver         blaine-ac-ahbot-template-authserver:34a8bd6655c0    "/usr/bin/env bash /…"   authserver         8 seconds ago   Up 1 second                127.0.0.1:3724->3724/tcp
blaine-ac-ahbot-template-client-data-init   blaine-ac-ahbot-template-client-data:34a8bd6655c0   "bash -c 'source /az…"   client-data-init   9 seconds ago   Exited (0) 7 seconds ago   
blaine-ac-ahbot-template-database           mysql:8.4                                           "docker-entrypoint.s…"   database           9 seconds ago   Up 8 seconds (healthy)     3306/tcp, 33060/tcp
blaine-ac-ahbot-template-db-import          blaine-ac-ahbot-template-db-import:34a8bd6655c0     "/usr/bin/env bash /…"   db-import          9 seconds ago   Exited (0) 1 second ago    
blaine-ac-ahbot-template-worldserver        blaine-ac-ahbot-template-worldserver:34a8bd6655c0   "/usr/bin/env bash /…"   worldserver        8 seconds ago   Up 1 second                127.0.0.1:8085->8085/tcp

AHBot template recreation and primary verification completed.
(deck@steamdeck ~)$

## Assistant

This is the successful reference implementation we were aiming for.

What is now proven:

- A clean derived AzerothCore source can receive a pinned module.
- The module compiles statically into the server.
- Module-specific configuration is deployed separately from the source.
- Existing database state survives rebuild and recreation.
- All generated services use the rebuilt images.
- One-shot initialization services complete successfully.
- Long-running database, authserver, and worldserver services start correctly.
- The three AHBot character GUIDs are preserved and visible.
- No AHBot-specific startup errors occurred.

The validated module identity is:

```text
Repository: https://github.com/NathanHandley/mod-ah-bot-plus.git
Commit:     1822d96072a5168a775551fa5017ec947c9fbf7b
```

The validated configuration is:

```ini
AuctionHouseBot.EnableSeller = true
AuctionHouseBot.GUIDs = 2,3,4
```

The new running images are:

```text
db-import:   sha256:cd9abd886d3dee951448e91bec2378a27ba51218b095a8dfd0abea264ec956f7
client-data: sha256:e93ae2b346fd24c7acbc83df6e84b7199ca07128726c2bdea5f13b2c09d1152e
authserver:  sha256:85d74be5bce60501fb5a42e15f1985aaae8719023133bd9751167684395c9c84
worldserver: sha256:0a4a3914fbcd03cff1677062810d7667550ccd45bc24ac5477cdd5ba6636e9b3
```

## What this means for the skeleton

We now have a repeatable conceptual pipeline:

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

The next implementation should convert this manually proven procedure into a server-definition contract, approximately:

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

From that definition, the system should generate the server-specific directories, clone the module, build the images, initialize the database, and produce a verification report.

One distinction remains: we have validated the **build, deployment, configuration, database preservation, and startup pipeline**. We have not yet demonstrated that the three bots are actively populating the auction houses in-game. That is the final functional validation for this module, but the reusable server-template infrastructure itself has now worked successfully.

## User

so it's running with the ah working?

## Assistant

The server is **running with `mod-ah-bot-plus` compiled and configured correctly**:

```ini
AuctionHouseBot.EnableSeller = true
AuctionHouseBot.GUIDs = 2,3,4
```

All three AHBot characters still exist, the worldserver is running, and there were no AHBot startup errors.

What is **not yet proven** is that the bots have actually populated the auction houses with listings. So:

**Server running:** yes.  
**AHBot module loaded/configured:** yes.  
**Auctions visibly being created:** not yet verified.

## User

I have logged in, and verified that I can SEE items in the ah. my guess is everything works there.

## Assistant

Yes. At this point, the AHBot server is operational.

You have verified:

- The rebuilt worldserver is running.
- `mod-ah-bot-plus` is compiled in.
- GUIDs `2,3,4` are configured.
- All three bot characters still exist.
- No AHBot startup errors occurred.
- You can log in and see auction listings.

That is sufficient to treat the AHBot template as **functionally working**.

The only stricter test would be confirming that listing counts or inventory change over time, proving the module is actively refreshing auctions rather than only displaying previously stored listings. That is useful verification, but it is not a blocker for declaring this server successful.

## User

I'm confident it's working. I've not seen it get this far, and be broken anywhere after.

## User

the next thing I'd like to do is work on duping this server. lets rename this server Vanilla WotLK

## Assistant

Agreed. We will define the working server as:

```text
Display/realm name: Vanilla WotLK
Technical slug:     vanilla-wotlk
Compose project:    blaine-ac-vanilla-wotlk
```

In this project, **Vanilla WotLK** will mean the base playable WotLK server template. AHBot remains installed as part of that base server.

Before renaming directories, containers, networks, images, and the database realm entry, run this read-only census:

```bash
bash <<'BASH'
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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
/home/deck/bin/docker compose \
    -p "$OLD_PROJECT" \
    -f "$COMPOSE" \
    ps -a 2>&1 || true

echo
echo '== Current project containers and image references =='
/home/deck/bin/docker ps -a \
    --filter "name=${OLD_PROJECT}" \
    --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}'

echo
echo '== Current project networks =='
/home/deck/bin/docker network ls \
    --filter "name=${OLD_PROJECT}" \
    --format 'table {{.Name}}\t{{.Driver}}\t{{.Scope}}'

echo
echo '== Current realm database entry =='
if /home/deck/bin/docker inspect "$DATABASE" >/dev/null 2>&1; then
    /home/deck/bin/docker exec "$DATABASE" \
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

This will establish the full rename surface. We will then rename the running instance without rebuilding the working server or copying the database unnecessarily.

## Assistant

This first phase renames the infrastructure to **Vanilla WotLK** without rebuilding or copying the database. It intentionally leaves the server stopped so we can validate the rename before starting it under the new identity.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

    /home/deck/bin/docker image inspect \
        "$OLD_IMAGE" >/dev/null 2>&1 ||
        fail "Working image is missing: $OLD_IMAGE"

    if /home/deck/bin/docker image inspect \
        "$NEW_IMAGE" >/dev/null 2>&1
    then
        fail "New image tag already exists: $NEW_IMAGE"
    fi

    /home/deck/bin/docker tag \
        "$OLD_IMAGE" \
        "$NEW_IMAGE" ||
        fail "Could not create new tag: $NEW_IMAGE"

    printf '%-60s ' "$NEW_IMAGE"
    /home/deck/bin/docker image inspect \
        --format '{{.Id}}' \
        "$NEW_IMAGE"
done

echo
echo '== Stop and remove old Compose containers and networks =='

/home/deck/bin/docker compose \
    -p "$OLD_PROJECT" \
    -f "$OLD_COMPOSE" \
    down ||
    fail 'Could not shut down the old Compose project'

if /home/deck/bin/docker ps -a \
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

/home/deck/bin/docker compose \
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

/home/deck/bin/docker compose \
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

Expected ending:

```text
Infrastructure rename completed.
Server display name: Vanilla WotLK
Technical slug:     vanilla-wotlk
Compose project:    blaine-ac-vanilla-wotlk
The server is intentionally stopped pending restart verification.
```

## Assistant

The rename operation completed. The failure was only the verification rule finding the intentionally preserved pre-rename Compose backup inside the active Compose directory. fileciteturn3file0

Run this block to relocate that backup, start the server under its new identity, and rename the in-game realm to **Vanilla WotLK**:

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

/home/deck/bin/docker compose \
    --project-directory "$COMPOSE_DIR" \
    -p "$PROJECT" \
    -f "$COMPOSE" \
    config -q ||
    fail 'Renamed Compose configuration is invalid'

echo
echo '== Start Vanilla WotLK =='

/home/deck/bin/docker compose \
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
        /home/deck/bin/docker inspect \
            --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
            "$DATABASE" 2>/dev/null || true
    )"

    DBIMPORT_STATUS="$(
        /home/deck/bin/docker inspect \
            --format '{{.State.Status}}:{{.State.ExitCode}}' \
            "$DBIMPORT" 2>/dev/null || true
    )"

    CLIENTDATA_STATUS="$(
        /home/deck/bin/docker inspect \
            --format '{{.State.Status}}:{{.State.ExitCode}}' \
            "$CLIENTDATA" 2>/dev/null || true
    )"

    AUTH_STATUS="$(
        /home/deck/bin/docker inspect \
            --format '{{.State.Status}}' \
            "$AUTHSERVER" 2>/dev/null || true
    )"

    WORLD_STATUS="$(
        /home/deck/bin/docker inspect \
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

/home/deck/bin/docker exec "$DATABASE" \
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
        /home/deck/bin/docker inspect \
            --format '{{.Image}}' \
            "$CONTAINER"
    )"

    EXPECTED_ID="$(
        /home/deck/bin/docker image inspect \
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

/home/deck/bin/docker exec "$WORLDSERVER" \
    grep -nE \
    '^[[:space:]]*AuctionHouseBot\.(EnableSeller|GUIDs)[[:space:]]*=' \
    /azerothcore/env/dist/etc/modules/mod_ahbot.conf ||
    fail 'Could not verify AHBot configuration'

/home/deck/bin/docker exec "$WORLDSERVER" \
    grep -Fxq \
    'AuctionHouseBot.EnableSeller = true' \
    /azerothcore/env/dist/etc/modules/mod_ahbot.conf ||
    fail 'AHBot seller setting changed unexpectedly'

/home/deck/bin/docker exec "$WORLDSERVER" \
    grep -Fxq \
    'AuctionHouseBot.GUIDs = 2,3,4' \
    /azerothcore/env/dist/etc/modules/mod_ahbot.conf ||
    fail 'AHBot GUID setting changed unexpectedly'

echo
echo '== Confirm old Docker identity is absent =='

if /home/deck/bin/docker ps -a \
    --format '{{.Names}}' |
    grep -Fq 'blaine-ac-ahbot-template'
then
    fail 'An old AHBot-template container remains'
fi

if /home/deck/bin/docker network ls \
    --format '{{.Name}}' |
    grep -Fq 'blaine-ac-ahbot-template'
then
    fail 'An old AHBot-template network remains'
fi

echo 'Old Docker project identity is absent.'

echo
echo '== Final Vanilla WotLK state =='

/home/deck/bin/docker compose \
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

This does not rebuild anything. It reuses the exact working images and database under the new **Vanilla WotLK** identity.

## User

bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

/home/deck/bin/docker compose \
    --project-directory "$COMPOSE_DIR" \
    -p "$PROJECT" \
    -f "$COMPOSE" \
    config -q ||
    fail 'Renamed Compose configuration is invalid'

echo
echo '== Start Vanilla WotLK =='

/home/deck/bin/docker compose \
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
        /home/deck/bin/docker inspect \
            --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
            "$DATABASE" 2>/dev/null || true
    )"

    DBIMPORT_STATUS="$(
        /home/deck/bin/docker inspect \
            --format '{{.State.Status}}:{{.State.ExitCode}}' \
            "$DBIMPORT" 2>/dev/null || true
    )"

    CLIENTDATA_STATUS="$(
        /home/deck/bin/docker inspect \
            --format '{{.State.Status}}:{{.State.ExitCode}}' \
            "$CLIENTDATA" 2>/dev/null || true
    )"

    AUTH_STATUS="$(
        /home/deck/bin/docker inspect \
            --format '{{.State.Status}}' \
            "$AUTHSERVER" 2>/dev/null || true
    )"

    WORLD_STATUS="$(
        /home/deck/bin/docker inspect \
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

/home/deck/bin/docker exec "$DATABASE" \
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
        /home/deck/bin/docker inspect \
            --format '{{.Image}}' \
            "$CONTAINER"
    )"

    EXPECTED_ID="$(
        /home/deck/bin/docker image inspect \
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

/home/deck/bin/docker exec "$WORLDSERVER" \
    grep -nE \
    '^[[:space:]]*AuctionHouseBot\.(EnableSeller|GUIDs)[[:space:]]*=' \
    /azerothcore/env/dist/etc/modules/mod_ahbot.conf ||
    fail 'Could not verify AHBot configuration'

/home/deck/bin/docker exec "$WORLDSERVER" \
    grep -Fxq \
    'AuctionHouseBot.EnableSeller = true' \
    /azerothcore/env/dist/etc/modules/mod_ahbot.conf ||
    fail 'AHBot seller setting changed unexpectedly'

/home/deck/bin/docker exec "$WORLDSERVER" \
    grep -Fxq \
    'AuctionHouseBot.GUIDs = 2,3,4' \
    /azerothcore/env/dist/etc/modules/mod_ahbot.conf ||
    fail 'AHBot GUID setting changed unexpectedly'

echo
echo '== Confirm old Docker identity is absent =='

if /home/deck/bin/docker ps -a \
    --format '{{.Names}}' |
    grep -Fq 'blaine-ac-ahbot-template'
then
    fail 'An old AHBot-template container remains'
fi

if /home/deck/bin/docker network ls \
    --format '{{.Name}}' |
    grep -Fq 'blaine-ac-ahbot-template'
then
    fail 'An old AHBot-template network remains'
fi

echo 'Old Docker project identity is absent.'

echo
echo '== Final Vanilla WotLK state =='

/home/deck/bin/docker compose \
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

## Assistant

I only see the command block, not its terminal output.

Run it in the terminal. When it finishes, paste everything from:

```text
== Verify renamed infrastructure ==
```

through the final line or any error.

## Assistant

The rename completed successfully. **Vanilla WotLK is now the working reference server.** fileciteturn4file0

Current validated identity:

```text
Realm name:      Vanilla WotLK
Technical slug:  vanilla-wotlk
Compose project: blaine-ac-vanilla-wotlk
Source:          repositories/derived/azerothcore-wotlk-vanilla
```

Current health:

```text
Database:         healthy
DB import:        exited 0
Client data init: exited 0
Authserver:       running
Worldserver:      running
AHBot seller:     enabled
AHBot GUIDs:      2,3,4
```

The old `ahbot-template` directories, containers, and networks are gone. The known-working images and database were preserved under the new name.

## Next phase: duplicate Vanilla WotLK

Vanilla WotLK should now remain untouched as the known-good parent. A duplicate should receive its own:

- Derived source directory
- Compose project and container names
- Runtime configuration
- Database copy
- Build directory and cache
- Realm name
- Ports
- Docker image tags
- Module checkout and configuration

The duplicate should be created from this working state, not by rebuilding the infrastructure manually.

What should the first duplicate server be called, and which module are we adding to it?

## User

faction free

## Assistant

Good. The first duplicate will be:

```text
Realm name:      Faction Free
Technical slug:  faction-free
Compose project: blaine-ac-faction-free
Derived source:  azerothcore-wotlk-faction-free
```

One important distinction: `gitdalisar/mod-Faction-Free` is **not a normal drop-in AzerothCore module**. Its installation requires server-side DBC replacements, world-database SQL, Lua scripts with Eluna, a replacement `PlayerUpdates.cpp`, a server rebuild, and a client-side MPQ patch. citeturn517763view0

That makes it a useful test of whether our skeleton can produce a genuinely modified server, but we must duplicate Vanilla WotLK first and never alter the working parent.

Run this read-only preflight:

```bash
bash <<'BASH'
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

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

/home/deck/bin/docker compose \
    --project-directory "$ROOT/linux/containers/vanilla-wotlk" \
    -p blaine-ac-vanilla-wotlk \
    -f "$PARENT_COMPOSE" \
    ps -a 2>&1 || true

echo
echo '== Faction Free preflight complete; no persistent changes made =='
BASH
```

This determines the exact repository commit, Eluna requirement, client-patch conflict risk, storage footprint, and whether all duplicate destinations are clear before copying anything.

## User

(deck@steamdeck ~)$ bash <<'BASH'
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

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

/home/deck/bin/docker compose \
    --project-directory "$ROOT/linux/containers/vanilla-wotlk" \
    -p blaine-ac-vanilla-wotlk \
    -f "$PARENT_COMPOSE" \
    ps -a 2>&1 || true

echo
echo '== Faction Free preflight complete; no persistent changes made =='
BASH

== Vanilla WotLK parent ==
directory deck:deck 755 /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla
regular file deck:deck 644 /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/vanilla-wotlk/compose.yaml
directory deck:deck 755 /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk
directory deck:deck 755 /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/vanilla-wotlk
directory deck:deck 755 /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/vanilla-wotlk

== Faction Free destinations ==
AVAILABLE: /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free
AVAILABLE: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/faction-free
AVAILABLE: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free
AVAILABLE: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/faction-free
AVAILABLE: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/faction-free

== Vanilla source identity ==
origin  https://github.com/azerothcore/azerothcore-wotlk.git (fetch)
origin  https://github.com/azerothcore/azerothcore-wotlk.git (push)
Core commit: 34a8bd6655c02448d3da6195dcd00647f634dde3
AHBot commit: 1822d96072a5168a775551fa5017ec947c9fbf7b

== Eluna availability ==
mod-eluna is not installed in Vanilla WotLK.

== Faction Free remote HEAD ==
14c62fee2f97df3bb52b3ac5ffcc5686ec05a2fa        HEAD
14c62fee2f97df3bb52b3ac5ffcc5686ec05a2fa        refs/heads/main

== Repository requirements visible remotely ==
dbc/Achievement.dbc
dbc/Faction.dbc
dbc/FactionTemplate.dbc
lua/FactionFreeTeleports_Gnome.lua
lua/FactionFreeTeleports_Goblin.lua
README.md
sql/world/EntryChecker_RUN_FIRST.sql
sql/world/FactionFree.sql

Fetched commit: 14c62fee2f97df3bb52b3ac5ffcc5686ec05a2fa

== Existing client MPQ conflicts ==

== Parent storage footprint ==
2.2G    /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla
3.1G    /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk
398M    /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/vanilla-wotlk
4.2G    /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/vanilla-wotlk

== Vanilla WotLK service state ==
NAME                                       IMAGE                                              COMMAND                  SERVICE            CREATED         STATUS                     PORTS
blaine-ac-vanilla-wotlk-authserver         blaine-ac-vanilla-wotlk-authserver:34a8bd6655c0    "/usr/bin/env bash /…"   authserver         6 minutes ago   Up 5 minutes               127.0.0.1:3724->3724/tcp
blaine-ac-vanilla-wotlk-client-data-init   blaine-ac-vanilla-wotlk-client-data:34a8bd6655c0   "bash -c 'source /az…"   client-data-init   6 minutes ago   Exited (0) 5 minutes ago   
blaine-ac-vanilla-wotlk-database           mysql:8.4                                          "docker-entrypoint.s…"   database           6 minutes ago   Up 5 minutes (healthy)     3306/tcp, 33060/tcp
blaine-ac-vanilla-wotlk-db-import          blaine-ac-vanilla-wotlk-db-import:34a8bd6655c0     "/usr/bin/env bash /…"   db-import          6 minutes ago   Exited (0) 5 minutes ago   
blaine-ac-vanilla-wotlk-worldserver        blaine-ac-vanilla-wotlk-worldserver:34a8bd6655c0   "/usr/bin/env bash /…"   worldserver        6 minutes ago   Up 5 minutes               127.0.0.1:8085->8085/tcp

== Faction Free preflight complete; no persistent changes made ==
(deck@steamdeck ~)$

## Assistant

Faction Free requires five modifications: replacement DBCs, world SQL, Lua scripts, a client MPQ, and a modified `PlayerUpdates.cpp`. Its last stated AzerothCore compatibility update was February 15, 2025, so blindly replacing the July 2026 core file would be unsafe. citeturn438245view0

Also, current AzerothCore uses **`mod-ale`** as its supported Lua engine; the older `mod-eluna-lua-engine` repository is deprecated. citeturn599737search0turn599737search2turn599737search6

Run this read-only compatibility audit:

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

/home/deck/bin/docker inspect "$DATABASE" >/dev/null 2>&1 ||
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

/home/deck/bin/docker exec "$DATABASE" \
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

/home/deck/bin/docker exec "$DATABASE" \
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

The decisive outputs are:

- Number and scope of `PlayerUpdates.cpp` differences.
- Whether any reserved SQL IDs already exist.
- Whether the Lua scripts use APIs available in current `mod-ale`.
- Whether the repository’s `Patch-F.mpq` and three DBC files are intact.
- Available storage before duplication.

After this, we can duplicate Vanilla WotLK safely and either apply the Faction Free C++ change directly or port only its intended modifications into the current core file.

## Assistant

The previous command did not alter anything. The preflight ran successfully, then its **output** was accidentally pasted back into Bash. Vanilla WotLK remained running and the Faction Free destinations remained unused. fileciteturn5file0

Faction Free is not a conventional module: its documented installation includes replacement DBCs, SQL, Lua scripts, a client MPQ, and replacement/porting of `PlayerUpdates.cpp`. Its README was last updated for AzerothCore’s core structure in February 2025. citeturn394979view0turn394979view1

Also, current ALE explicitly states that it is **not compatible with standard Eluna scripts**, so the audit checks both ALE and the standard-Eluna-compatible AzerothCore path rather than assuming either engine. citeturn128354view1turn896896view0

### Run the packaged audit

[Download the Faction Free compatibility audit](sandbox:/mnt/data/faction_free_compatibility_audit.sh)

After saving it in `~/Downloads`, run only this command:

```bash
bash ~/Downloads/faction_free_compatibility_audit.sh \
  |& tee ~/Downloads/faction-free-audit-output.txt
```

The script runs in a separate Bash process, clones only into `/tmp`, performs read-only database checks, compares the C++ and DBC files, checks SQL ID collisions and Lua compatibility, then removes its temporary checkout. It does not create the Faction Free server or modify Vanilla WotLK.

When it finishes, upload `~/Downloads/faction-free-audit-output.txt`.

## User

(2)(deck@steamdeck ~)$ bash ~/Downloads/faction_free_compatibility_audit.sh \
  |& tee ~/Downloads/faction-free-audit-output.txt
bash: /home/deck/Downloads/faction_free_compatibility_audit.sh: No such file or directory
(deck@steamdeck ~)$

## Assistant

The script was never downloaded onto the Steam Deck. The `sandbox:` file exists in this chat, not automatically in `/home/deck/Downloads`.

Click this link and save it to **Downloads**:

[Download `faction_free_compatibility_audit.sh`](sandbox:/mnt/data/faction_free_compatibility_audit.sh)

Then confirm the actual filename:

```bash
find ~/Downloads -maxdepth 1 \
  -iname 'faction_free_compatibility_audit*' \
  -printf '%p\n'
```

Once it shows:

```text
/home/deck/Downloads/faction_free_compatibility_audit.sh
```

run:

```bash
bash ~/Downloads/faction_free_compatibility_audit.sh \
  |& tee ~/Downloads/faction-free-audit-output.txt
```

## User

(deck@steamdeck ~)$ bash ~/Downloads/faction_free_compatibility_audit.sh \
  |& tee ~/Downloads/faction-free-audit-output.txt
bash: /home/deck/Downloads/faction_free_compatibility_audit.sh: No such file or directory
(deck@steamdeck ~)$

## Assistant

The file never reached your Steam Deck. Use this block instead; it creates the audit script directly in `~/Downloads` and runs it.

Paste **only this block**:

```bash
mkdir -p ~/Downloads

cat <<'AUDIT_GZ_B64' \
  | base64 -d \
  | gzip -d \
  > ~/Downloads/faction_free_compatibility_audit.sh
H4sICA3MWmoAA2ZhY3Rpb25fZnJlZV9jb21wYXRpYmlsaXR5X2F1ZGl0LnNoAM1Z21rbSBK+11P0KiQCElnABGYD40yEERN/a8Bjm2RmCcu2pRbWolPUEoTBefet6tbZBkKyF+sb61BdVV2Hv6paz/5mZDwxpl5osPCaTCmfKZylRLdYFpHYi5lLPV9RRicnk66RZKERMMejhsPsK2Pqm/2Q6a9/3vltXx+bR4b5F0uidGZHCVOG5sg6nlyMT05HPaurriAHI2FxxL00SjzGgUfiXTPHoNUq/SZK/Sv9moae71O1YDI6PZ70j0ouvhdmX1CZ1AuYkRPLpapyYE7MfXNsdac+9UA7ausNCt2hKYV9MkU5PLwYWUcnE6s7S9OY7xrGpZfOsmnHjgK8dKjvcZoYQeToh9ROvSjUDxPGOvAOFw/7x93N1/bOlsvYlvvmZ8f9aTrd3pr+RO1t17Xt7Z2/7zB7Y5tuuVQxB9YD0mo2EOKoL6VYg9Nj88LsPbDU8rOQDjJqhZewX3lbc4Rg0zsdCUP2hkMwYsM1Bk9sg7PkmiXGJQV7WmDWFP0z9OktPJR/pzHYjfGOHceqomBQrK6RO4XAL068MHWJ9im0RqOT0S55zj+FGlFXNlXy9sWWoGFfvJRsKl8VZXKEKqwGVykLYqI7xEiD2HBz87pgXp1mjpd2/hC/NVVJExoTLQmInrjAFRioGrH+6E/AB11xv+AhCIM+OOiwP7ByiuYuHM91YRuV5t0u+QDh6N6SDzJYyMcoHfyDxDRhYUq6XdiRcnaG+rbthwZWyfk5mc8J2oWoRx7nXnhZLOZRlthslzTXqYIdbqjmnOV87CwRjBY8ATzrixVjFoEDZW5CRjuRfcUS4oU8ZnYKkorcAL8A1bURZr5Ptt6+2KxkFtsvsoTYUZhiIgEfTgKpEcgtWZVG7EGwAXUQeOku0RSwCtF7bWupJGHXOhgGOL+3zIPmap7SNOO7aOv7lksSout8FiUp6p0mGWu5sudHIYOYg4ggeVgQDAsU7nG8kw5FIbag1fXPmcfQRiUoqOJGrTSBG2LPwLhRlpYLdN1hKbVnciUggqqYvcmpORDoAIHeWN7c/JqIAXWlWqCCYhWnRjA09hF7IfoioKk9A2fUGJSGGLEgSlnDE1IDfEwuWapniU8AiQE1al5YcN+i2i1j90PwCYSM0A5iDfwhNOW5kT2XFJF+eGiMgMGR1Qkc3N0eSWcsFADBmUP0kGibr7Z2NmKtTawwHxBbIIk9i2B3xZtaVHY0xfVayi2kDEZoDLpOPd9LbwnPEoAelqsKdpcIuep6oZNvXk9vY0Zc0A7QcQlDXQgkGA+p9CjsQ/hQJPSLF8XeFxJca/h0kXO1Na3yUI4FCO3E9XxWwW0DCgr6hogmfa6Rwmd0a3uHZ0Ebi2okEOkvmYKwSfQMgt6nU+YXwKSLsrXEMjlZHdyXkN0nlbxFyCpwPIf08cScnI67K7/KNoUpNoJUTidfqhCFIlQ21vJoOYR9cwJoTDwH9PVs6nc0srcnqDabVLhHllSv19fyBBSbx0uI1BsovwUUNUXDKsapveAv6FkY3yXipyk3NtF98ss3OS1fWV9UuKWgP0DV6hJaQmpGrLKjN6PhJezFzUIpLWGXmLYSfqFTI9q/3r3TGsvJnMwYFZm6ubFRom/FtCjCCQNAAObUcaDDQ9CBTi9XseSvWx7IOHupn3fWV/MgmcOLLBVgMvdBwYxesvks4inYfe5C3xg6/u08vo7nQQQN4Pxzxng696CZWLtX1a3lqnoJTwmgjVSLRC6R2JUl1BdhIDRdBKaaNZtgA00YYaILa6GMTUPHEwGfA40MOGgJyWreqmH907FOe65nE3PY3yNhlGKMhQ5NHCLaupKtz9Z2JUb7XM8hHepI2WKqAqjBoy430ArcCChPoYY3nkARKcwiFWr3jmT1HvlyW3A5W6ZHq2l9sjILRgVzgA19n5MM3TG9bVb1Rp2RsG34GW1VGBlyo1lkAefp6giiHbU4M/V/Uv2v85fWNeTpvJcw8BO20+J2yBI3SoJ+iK3xOKY34bxcsFtc5f8b+puL8/W1T1OtpsIc2j/oUwA0S1M3K9lxRIAQ4i2BHi1KbokLce0sq2WNPVOO+OeFqCWukjZYWrYgjHR0FdHWRbNqrGt50QLOzzc3OCHPh1gSCl2vtlqSj4a/k2tsjwE506p9CmiMFQVtrmlINAa0+WVp7fRE8dTWO0H8uZC+sYY+W11duXuGa8/enX/F9mdjba3mtdJIqIOQJuwDO0cabIRCiIhyrrwFw5UGBs+JZR7W47tChrpHnEgpYFKwVFfgpVo+qxfE8oUDbeKiT0Ys9qF/CBDiD/Z7MkESj5c2Qh3wBehg2jOPXQvajjO1C3/WrycwEyFw4rNSTUAb4NAVMQXPjRW4kzoN+h+s/F1zUjawfW8RV3rrOvQAUJ1lG1ASVF0a8nyg+xT7qQ8D+QrBpdbuFeq1ErFt4opMbXASdFAKiG5DnHJIewRQ8lxofd+i0vll8KhDOYbl5wVCe8wJGUcUut2K2eNy67IgGkRUtPth28+g6pHx7wPoL4OALqanwT/77c4SkgOeFslRJONcuZlhiPYPx10IcyxoCXIuo+M+t94B0TMhS/0q1ZX9gLoCL5oRMWLQ8bDQBp1h6PPzEl1hpuVBCq72j8fWaHJ2tstjiPjd8/OX/ePJyfx0CKOgNT+wBtbEqr89HJ0crdUf/PvXOlC+1HJVcKdYYwGWudFZb64wDG0JhNaVH9DkkpEwCwCf7Ly/cz2WLGwiQtg/A9nndzuvvkqULuQL/iEIgJoGRYHo3HlF9FLeEi8PvGtWDcnTJALP2JHvy/FSnGDkTl8+lLMvzG5M5HwG3oGAC24hCmCzSSRwGxDoT9DyAg++LobmePzxZHQAoXOMXa/Y3hgs35uAWppmY/HKEnaR5jhCtjfwp8PfmzdvkOQV6Z0ARqxCW4sOIhTr/MVNlPhOZ3H5x/fWyIKeJoUQ3rcmHy3rOGdJzOMDItnutdXAWhlN/wP17DsVWcbg+1QRjoERARl9SZ+mRWutVKB/8ATpYWx/h9xy1XdILFxIfjvtH+T0Qu5T/J8Lvsw8pyW6lP2I379LfG35tyqgapijskc4qE6sijSE4QAbKjGz7YnDH3ZDuD1jATUE0hFEXqhkNMygvcTmoZnlljhCSqIbjgVcZnnCxGkpXOD8xP8PslwaVqbG/yqpCShgjcj+n5LwW3L8QTW+O6UfU6SZpVIHiL0fz+ZKcP/g3sy+X94TsvhBSYX/pCSREj+auJU8pHzAtQ/JfHK2tqXWc1fkmQ559uMpO4YpgEJHYFPoInBKnTIXR1kni/3m+OJA54Xntph0qrjb3yxuoROgN1cweIy63S1yJ7sNoprXoJjQQjSFu0QlK6/JV+CVQc8wWzyubjfmKml8wyoaCN7+itU6z4YW0CEO4ynMUfJsFYZtHJmzUEzE1awxNCfvj80jC/Hqk/Ds0z691c/q1CYHqXL5PYAbj9IWn+geJazs8CjpNANbtOiUvBfOZw8mzC7tsGT2kFOBOcAz5D/xQ9J4MhZfZ/IV980R5gezPzD3B9YC8fJBoPklSTqM4xgS4kedh8oGTpERQL/cvg4TQYSJpleHBPe5pBlGBYOY3PMxtCBwv42hkSvWuaWBX3CPYeagra2bov9Fap+lDI+ySAzc8MAFz65nsnIG1CkOb/4Le/6yD4geAAA=
AUDIT_GZ_B64

chmod +x ~/Downloads/faction_free_compatibility_audit.sh

bash ~/Downloads/faction_free_compatibility_audit.sh \
  |& tee ~/Downloads/faction-free-audit-output.txt
```

It should begin with:

```text
== Verify Vanilla WotLK parent ==
```

When complete, upload `~/Downloads/faction-free-audit-output.txt`.

## Assistant

The audit gives us a viable implementation path.

- The reserved SQL entry/GUID ranges are completely unused.
- The MPQ is valid, and all three replacement DBCs have the expected sizes.
- There is ample storage—about **386 GB available**.
- The audit stopped only because `du` encountered protected MySQL files under `set -e`; it did not indicate corruption or a compatibility failure.
- The upstream `PlayerUpdates.cpp` must **not** replace the current file. It differs across roughly twenty unrelated core regions; only the capital-city hostility block is relevant to Faction Free. fileciteturn8file0
- Although ALE warns that general Eluna scripts are not automatically interchangeable, the exact four API calls used by these Faction Free scripts—`RegisterCreatureGossipEvent`, `GossipMenuAddItem`, `GossipSendMenu`, and `Teleport`—are all present in the current ALE API. We can therefore use pinned `mod-ale`, then verify the two scripts at startup. citeturn398227view0turn138578search0turn138578search2turn138578search4

This next step creates only the **Faction Free derived source**. Vanilla WotLK remains running and untouched.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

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

A successful result should show `PlayerUpdates.cpp` modified, the `custom/faction-free` provenance directory, and the three exact dependency pins.

## User

(deck@steamdeck ~)$ bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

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

== Preflight ==
Parent core:  34a8bd6655c02448d3da6195dcd00647f634dde3
Parent AHBot: 1822d96072a5168a775551fa5017ec947c9fbf7b

== Duplicate Vanilla source ==
  2,232,360,716  99%  158.65MB/s    0:00:13 (xfr#10089, to-chk=0/10606)  

== Add pinned ALE module ==
Cloning into '/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/modules/mod-ale'...
remote: Enumerating objects: 5948, done.
remote: Counting objects: 100% (31/31), done.
remote: Compressing objects: 100% (26/26), done.
remote: Total 5948 (delta 21), reused 6 (delta 5), pack-reused 5917 (from 3)
Receiving objects: 100% (5948/5948), 4.16 MiB | 4.21 MiB/s, done.
Resolving deltas: 100% (4089/4089), done.
HEAD is now at 9e5b8c6 fix(PlayerMethods): corrected SetSkill argument order (#391)

== Preserve pinned Faction Free upstream ==
Cloning into '/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/upstream'...
remote: Enumerating objects: 264, done.
remote: Counting objects: 100% (89/89), done.
remote: Compressing objects: 100% (41/41), done.
remote: Total 264 (delta 36), reused 36 (delta 14), pack-reused 175 (from 1)
Receiving objects: 100% (264/264), 8.38 MiB | 6.78 MiB/s, done.
Resolving deltas: 100% (110/110), done.
HEAD is now at 14c62fe Merge pull request #26 from Saincrad95/main

== Apply targeted current-core C++ port ==
1300-    // in PvE, only opposition team capital
1301-    switch (zone->team)
1302-    {
1303:    // Faction Free: opposing-faction capitals do not make players hostile.
1304-    case AREATEAM_ALLY:
1305-    case AREATEAM_HORDE:
1306-        pvpInfo.IsInHostileArea = false;
1307-        break;
1308-    case AREATEAM_NONE:
1309-        // overwrite for battlegrounds, maybe batter some zone flags but current
1310-        // known not 100% fit to this
1311-        pvpInfo.IsInHostileArea = sWorld->IsPvPRealm() || InBattleground() ||

== Record source provenance ==

== Verify resulting source ==
Core:         34a8bd6655c02448d3da6195dcd00647f634dde3
AHBot:        1822d96072a5168a775551fa5017ec947c9fbf7b
ALE:          9e5b8c66efeb383871ec58b925e47094c92cc8d5
Faction Free: 14c62fee2f97df3bb52b3ac5ffcc5686ec05a2fa

Root working-tree changes:
Refresh index: 100% (10011/10011), done.
 M src/server/game/Entities/Player/PlayerUpdates.cpp
?? custom/

Faction Free source created successfully.
Source: /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free
Vanilla WotLK was not stopped or modified.
(deck@steamdeck ~)$

## Assistant

The source duplication succeeded exactly as intended. Vanilla WotLK remains untouched and running.

Now create the isolated Faction Free infrastructure:

- Runtime copied from Vanilla WotLK
- Fresh MySQL directory
- Logical database seed dumps
- New Compose project
- New ports: **3725** and **8086**
- Fresh build directory
- No unsupported external BuildKit cache directives
- Child remains stopped until its modifications are applied

Paste this block:

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

/home/deck/bin/docker inspect "$PARENT_DATABASE" >/dev/null 2>&1 ||
    fail "Vanilla database container is missing: $PARENT_DATABASE"

/home/deck/bin/docker image inspect "$PARENT_IMAGE" >/dev/null 2>&1 ||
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
    /home/deck/bin/docker inspect \
        --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$PARENT_DATABASE"
)"

[[ "$VANILLA_DB_HEALTH" == "healthy" ]] ||
    fail "Vanilla database is not healthy: $VANILLA_DB_HEALTH"

VANILLA_WORLD_STATUS="$(
    /home/deck/bin/docker inspect \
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

/home/deck/bin/docker run --rm \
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

    /home/deck/bin/docker exec \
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

/home/deck/bin/docker compose \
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

/home/deck/bin/docker compose \
    --project-directory "$PARENT_COMPOSE_DIR" \
    -p "$PARENT_PROJECT" \
    -f "$PARENT_COMPOSE" \
    ps -a

echo
echo '== Faction Free remains stopped =='

/home/deck/bin/docker compose \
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

This creates a true child server rather than another alias of Vanilla WotLK. The next phase will install the three DBCs, Lua scripts, SQL, client MPQ package, and ALE runtime configuration before the first build.

## User

so this is all being built modularly, for lack of better word, so that it everything can work together. I should see this server in my realm list correct

## Assistant

Yes—**that should be the goal**: log in once and see both realms:

```text
Vanilla WotLK
Faction Free
```

But the infrastructure block I just gave you would create a completely isolated second authentication database and authserver. In that arrangement, **Faction Free would not automatically appear beside Vanilla WotLK in the same realm list**. You would have to point the client at a different authserver port to see it.

That is not the architecture you want. **Do not run that duplication block yet.**

## Correct modular architecture

We should keep one shared authentication layer:

```text
Shared authserver — port 3724
Shared acore_auth database
Shared player accounts
Shared realm list
```

Then each realm gets its own isolated gameplay stack:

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

The shared `acore_auth.realmlist` table would contain:

```text
ID  Realm
1   Vanilla WotLK
2   Faction Free
```

That gives us the behavior you expect:

- One login
- One account database
- Both servers visible in the realm list
- Separate characters per realm
- Separate world databases
- Separate modules, DBCs, configurations, logs, and builds
- Changes to Faction Free cannot alter Vanilla WotLK gameplay data

AHBot account credentials can remain shared because accounts live in `acore_auth`, while each realm’s three AHBot characters live independently in that realm’s `acore_characters`.

So yes, everything is being designed modularly—but we caught an important boundary before implementing the duplicate. The **auth layer should be shared**, while the **realm gameplay layers should be isolated**. That is the architecture we should build next.

## User

(deck@steamdeck ~)$ bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

/home/deck/bin/docker inspect "$PARENT_DATABASE" >/dev/null 2>&1 ||
    fail "Vanilla database container is missing: $PARENT_DATABASE"

/home/deck/bin/docker image inspect "$PARENT_IMAGE" >/dev/null 2>&1 ||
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
    /home/deck/bin/docker inspect \
        --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$PARENT_DATABASE"
)"

[[ "$VANILLA_DB_HEALTH" == "healthy" ]] ||
    fail "Vanilla database is not healthy: $VANILLA_DB_HEALTH"

VANILLA_WORLD_STATUS="$(
    /home/deck/bin/docker inspect \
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

/home/deck/bin/docker run --rm \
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

    /home/deck/bin/docker exec \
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

/home/deck/bin/docker compose \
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

/home/deck/bin/docker compose \
    --project-directory "$PARENT_COMPOSE_DIR" \
    -p "$PARENT_PROJECT" \
    -f "$PARENT_COMPOSE" \
    ps -a

echo
echo '== Faction Free remains stopped =='

/home/deck/bin/docker compose \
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

== Preflight ==
Faction Free destinations are available.

== Verify Vanilla WotLK remains healthy ==
Vanilla WotLK is healthy and remains online.

== Copy Vanilla runtime into isolated Faction Free runtime ==
cp: preserving times for '/destination/.': Operation not permitted

ERROR: Runtime duplication failed
(1)(deck@steamdeck ~)$

## Assistant

The failure happened during the **first write step**. The copy likely transferred most files, then failed when `cp -a` tried to preserve the timestamp on the destination directory itself.

Because the script exited immediately:

- The Faction Free source remains valid.
- A partial `linux/runtime/faction-free` directory now exists.
- No Faction Free database seed was created.
- No Faction Free Compose definition was created.
- No build directory was created.
- Vanilla WotLK remains running.

Also, that block represented the old fully isolated-auth design. Since you want both realms in one realm list, we should discard only the partial runtime and continue with the corrected **shared-auth architecture**.

Run this recovery block:

```bash
bash <<'BASH'
ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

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

/home/deck/bin/docker compose \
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

After this, we will build the corrected structure:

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

That design will put **Vanilla WotLK** and **Faction Free** together in the same realm list.

## Assistant

The source is intact and Vanilla WotLK remains healthy. However, the partial runtime was **not actually removed**: the many `Permission denied` messages mean protected files remain. The script printed `Removed:` unconditionally, so that line is not proof of deletion. fileciteturn8file0

Use Docker as root to clean only that partial runtime. Paste this block:

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

/home/deck/bin/docker run --rm \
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

After this cleanup, we can construct the corrected shared-auth design so both **Vanilla WotLK** and **Faction Free** appear in the same realm list.

## User

(deck@steamdeck ~)$ bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

/home/deck/bin/docker run --rm \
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

== Verify cleanup target ==
Faction Free runtime is already absent.
(deck@steamdeck ~)$

## Assistant

Good. The partial runtime is fully gone. The valid state is now:

```text
Vanilla WotLK: running and unchanged
Faction Free source: preserved
Faction Free runtime: absent
Faction Free database: absent
Faction Free Compose project: absent
Faction Free build area: absent
```

Do **not** rerun the previous isolated-server duplication block.

The next step is a read-only architecture census. It will identify the exact shared-auth connection and Docker-network changes required for both realms to appear in one realm list.

Paste only this block:

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

PROJECT=blaine-ac-vanilla-wotlk
COMPOSE_DIR="$ROOT/linux/containers/vanilla-wotlk"
COMPOSE="$COMPOSE_DIR/compose.yaml"
RUNTIME="$ROOT/linux/runtime/vanilla-wotlk"
SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-vanilla"

DATABASE="${PROJECT}-database"
AUTHSERVER="${PROJECT}-authserver"
WORLDSERVER="${PROJECT}-worldserver"

FF_SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-faction-free"
FF_RUNTIME="$ROOT/linux/runtime/faction-free"
FF_DATABASE="$ROOT/linux/databases/faction-free"
FF_COMPOSE="$ROOT/linux/containers/faction-free"
FF_BUILD="$ROOT/linux/builds/faction-free"

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Verify current state =='

[[ -f "$COMPOSE" ]] ||
    fail "Vanilla Compose file is missing: $COMPOSE"

[[ -d "$RUNTIME" ]] ||
    fail "Vanilla runtime is missing: $RUNTIME"

[[ -d "$FF_SOURCE/.git" ]] ||
    fail "Faction Free source is missing: $FF_SOURCE"

for PATHNAME in \
    "$FF_RUNTIME" \
    "$FF_DATABASE" \
    "$FF_COMPOSE" \
    "$FF_BUILD"
do
    if [[ -e "$PATHNAME" ]]; then
        echo "UNEXPECTEDLY EXISTS: $PATHNAME"
    else
        echo "Absent: $PATHNAME"
    fi
done

echo
echo '== Vanilla Compose services =='

/home/deck/bin/docker compose \
    --project-directory "$COMPOSE_DIR" \
    -p "$PROJECT" \
    -f "$COMPOSE" \
    config --services

echo
echo '== Redacted Vanilla Compose definition =='

python3 - "$COMPOSE" <<'PY'
from pathlib import Path
import re
import sys

path = Path(sys.argv[1])

sensitive_key = re.compile(
    r"(?i)(password|passwd|secret|token|private[_-]?key|api[_-]?key)"
)

database_info = re.compile(
    r'(?P<prefix>.*(?:Login|World|Character)DatabaseInfo[^"\']*["\'])'
    r'(?P<value>[^"\']+)'
    r'(?P<suffix>["\'].*)',
    re.IGNORECASE,
)

for line in path.read_text(encoding="utf-8").splitlines():
    match = database_info.match(line)

    if match:
        parts = match.group("value").split(";")

        if len(parts) >= 5:
            parts[2] = "<redacted-user>"
            parts[3] = "<redacted-password>"

        print(
            match.group("prefix")
            + ";".join(parts)
            + match.group("suffix")
        )
        continue

    if ":" in line:
        key, value = line.split(":", 1)

        if sensitive_key.search(key):
            print(f"{key}: <redacted>")
            continue

    if "=" in line:
        key, value = line.split("=", 1)

        if sensitive_key.search(key):
            print(f"{key}=<redacted>")
            continue

    print(line)
PY

echo
echo '== Running container network membership =='

for CONTAINER in \
    "$DATABASE" \
    "$AUTHSERVER" \
    "$WORLDSERVER"
do
    echo
    echo "-- $CONTAINER --"

    /home/deck/bin/docker inspect \
        --format 'Status={{.State.Status}} Image={{.Config.Image}}' \
        "$CONTAINER"

    /home/deck/bin/docker inspect \
        --format '{{range $name, $network := .NetworkSettings.Networks}}Network={{$name}} IP={{$network.IPAddress}} Aliases={{json $network.Aliases}}{{println}}{{end}}' \
        "$CONTAINER"

    /home/deck/bin/docker inspect \
        --format '{{range .Mounts}}Mount={{.Source}} -> {{.Destination}} RW={{.RW}}{{println}}{{end}}' \
        "$CONTAINER"
done

echo
echo '== Effective server database connections =='

python3 - "$RUNTIME" <<'PY'
from pathlib import Path
import re
import sys

runtime = Path(sys.argv[1])

wanted = {
    "LoginDatabaseInfo",
    "WorldDatabaseInfo",
    "CharacterDatabaseInfo",
    "RealmID",
    "WorldServerPort",
    "BindIP",
    "DataDir",
}

files = sorted(
    path
    for path in runtime.rglob("*.conf")
    if path.is_file()
)

found_any = False

for path in files:
    lines = []

    for raw in path.read_text(
        encoding="utf-8",
        errors="replace",
    ).splitlines():
        stripped = raw.strip()

        if not stripped or stripped.startswith("#"):
            continue

        if "=" not in stripped:
            continue

        key, value = stripped.split("=", 1)
        key = key.strip()
        value = value.strip()

        if key not in wanted:
            continue

        if key.endswith("DatabaseInfo"):
            quote = value.strip().strip('"').strip("'")
            parts = quote.split(";")

            if len(parts) >= 5:
                safe = {
                    "host": parts[0],
                    "port": parts[1],
                    "database": parts[4],
                }
                value = (
                    f'host={safe["host"]};'
                    f'port={safe["port"]};'
                    f'user=<redacted>;'
                    f'password=<redacted>;'
                    f'database={safe["database"]}'
                )
            else:
                value = "<unrecognized database format>"

        lines.append(f"{key} = {value}")

    if lines:
        found_any = True
        print(f"\n-- {path} --")
        print("\n".join(lines))

if not found_any:
    raise SystemExit(
        "No database or realm settings were found in runtime configuration."
    )
PY

echo
echo '== Shared authentication database state =='

/home/deck/bin/docker exec "$DATABASE" \
    sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
        SELECT DATABASE();

        SHOW DATABASES;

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

        SELECT
            COLUMN_NAME,
            COLUMN_TYPE,
            IS_NULLABLE,
            COLUMN_DEFAULT
        FROM information_schema.COLUMNS
        WHERE TABLE_SCHEMA = '\''acore_auth'\''
          AND TABLE_NAME = '\''realmlist'\''
        ORDER BY ORDINAL_POSITION;

        SELECT
            User,
            Host
        FROM mysql.user
        ORDER BY User, Host;
    "' ||
    fail 'Could not inspect the Vanilla authentication database'

echo
echo '== Current realm and account totals =='

/home/deck/bin/docker exec "$DATABASE" \
    sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
        SELECT '\''realms'\'', COUNT(*)
        FROM acore_auth.realmlist;

        SELECT '\''accounts'\'', COUNT(*)
        FROM acore_auth.account;

        SELECT '\''vanilla characters'\'', COUNT(*)
        FROM acore_characters.characters;
    "' ||
    fail 'Could not inspect current database totals'

echo
echo '== Current local port bindings =='

/home/deck/bin/docker ps \
    --format 'table {{.Names}}\t{{.Ports}}' |
    grep -E \
        'NAMES|blaine-ac-vanilla-wotlk|3724|3725|8085|8086' ||
    true

echo
echo '== Candidate Faction Free host ports =='

for PORT in 3725 8086; do
    if ss -ltnH |
        awk '{print $4}' |
        grep -Eq "[:.]${PORT}$"
    then
        echo "IN USE: $PORT"
    else
        echo "AVAILABLE: $PORT"
    fi
done

echo
echo '== Faction Free source pins =='

printf 'Core:         '
git -C "$FF_SOURCE" rev-parse HEAD

printf 'AHBot:        '
git -C "$FF_SOURCE/modules/mod-ah-bot-plus" rev-parse HEAD

printf 'ALE:          '
git -C "$FF_SOURCE/modules/mod-ale" rev-parse HEAD

printf 'Faction Free: '
git -C "$FF_SOURCE/custom/faction-free/upstream" rev-parse HEAD

echo
echo '== Shared-auth architecture census complete =='
echo 'No files, databases, containers, networks, or configurations were changed.'
BASH
```

This will establish exactly how to connect the future Faction Free worldserver to the existing `acore_auth` database while keeping its world and character databases independent.

## User

bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

PROJECT=blaine-ac-vanilla-wotlk
COMPOSE_DIR="$ROOT/linux/containers/vanilla-wotlk"
COMPOSE="$COMPOSE_DIR/compose.yaml"
RUNTIME="$ROOT/linux/runtime/vanilla-wotlk"
SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-vanilla"

DATABASE="${PROJECT}-database"
AUTHSERVER="${PROJECT}-authserver"
WORLDSERVER="${PROJECT}-worldserver"

FF_SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-faction-free"
FF_RUNTIME="$ROOT/linux/runtime/faction-free"
FF_DATABASE="$ROOT/linux/databases/faction-free"
FF_COMPOSE="$ROOT/linux/containers/faction-free"
FF_BUILD="$ROOT/linux/builds/faction-free"

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Verify current state =='

[[ -f "$COMPOSE" ]] ||
    fail "Vanilla Compose file is missing: $COMPOSE"

[[ -d "$RUNTIME" ]] ||
    fail "Vanilla runtime is missing: $RUNTIME"

[[ -d "$FF_SOURCE/.git" ]] ||
    fail "Faction Free source is missing: $FF_SOURCE"

for PATHNAME in \
    "$FF_RUNTIME" \
    "$FF_DATABASE" \
    "$FF_COMPOSE" \
    "$FF_BUILD"
do
    if [[ -e "$PATHNAME" ]]; then
        echo "UNEXPECTEDLY EXISTS: $PATHNAME"
    else
        echo "Absent: $PATHNAME"
    fi
done

echo
echo '== Vanilla Compose services =='

/home/deck/bin/docker compose \
    --project-directory "$COMPOSE_DIR" \
    -p "$PROJECT" \
    -f "$COMPOSE" \
    config --services

echo
echo '== Redacted Vanilla Compose definition =='

python3 - "$COMPOSE" <<'PY'
from pathlib import Path
import re
import sys

path = Path(sys.argv[1])

sensitive_key = re.compile(
    r"(?i)(password|passwd|secret|token|private[_-]?key|api[_-]?key)"
)

database_info = re.compile(
    r'(?P<prefix>.*(?:Login|World|Character)DatabaseInfo[^"\']*["\'])'
    r'(?P<value>[^"\']+)'
    r'(?P<suffix>["\'].*)',
    re.IGNORECASE,
)

for line in path.read_text(encoding="utf-8").splitlines():
    match = database_info.match(line)

    if match:
        parts = match.group("value").split(";")

        if len(parts) >= 5:
            parts[2] = "<redacted-user>"
            parts[3] = "<redacted-password>"

        print(
            match.group("prefix")
            + ";".join(parts)
            + match.group("suffix")
        )
        continue

    if ":" in line:
        key, value = line.split(":", 1)

        if sensitive_key.search(key):
            print(f"{key}: <redacted>")
            continue

    if "=" in line:
        key, value = line.split("=", 1)

        if sensitive_key.search(key):
            print(f"{key}=<redacted>")
            continue

    print(line)
PY

echo
echo '== Running container network membership =='

for CONTAINER in \
    "$DATABASE" \
    "$AUTHSERVER" \
    "$WORLDSERVER"
do
    echo
    echo "-- $CONTAINER --"

    /home/deck/bin/docker inspect \
        --format 'Status={{.State.Status}} Image={{.Config.Image}}' \
        "$CONTAINER"

    /home/deck/bin/docker inspect \
        --format '{{range $name, $network := .NetworkSettings.Networks}}Network={{$name}} IP={{$network.IPAddress}} Aliases={{json $network.Aliases}}{{println}}{{end}}' \
        "$CONTAINER"

    /home/deck/bin/docker inspect \
        --format '{{range .Mounts}}Mount={{.Source}} -> {{.Destination}} RW={{.RW}}{{println}}{{end}}' \
        "$CONTAINER"
done

echo
echo '== Effective server database connections =='

python3 - "$RUNTIME" <<'PY'
from pathlib import Path
import re
import sys

runtime = Path(sys.argv[1])

wanted = {
    "LoginDatabaseInfo",
    "WorldDatabaseInfo",
    "CharacterDatabaseInfo",
    "RealmID",
    "WorldServerPort",
    "BindIP",
    "DataDir",
}

files = sorted(
    path
    for path in runtime.rglob("*.conf")
    if path.is_file()
)

found_any = False

for path in files:
    lines = []

    for raw in path.read_text(
        encoding="utf-8",
        errors="replace",
    ).splitlines():
        stripped = raw.strip()

        if not stripped or stripped.startswith("#"):
            continue

        if "=" not in stripped:
            continue

        key, value = stripped.split("=", 1)
        key = key.strip()
        value = value.strip()

        if key not in wanted:
            continue

        if key.endswith("DatabaseInfo"):
            quote = value.strip().strip('"').strip("'")
            parts = quote.split(";")

            if len(parts) >= 5:
                safe = {
                    "host": parts[0],
                    "port": parts[1],
                    "database": parts[4],
                }
                value = (
                    f'host={safe["host"]};'
                    f'port={safe["port"]};'
                    f'user=<redacted>;'
                    f'password=<redacted>;'
                    f'database={safe["database"]}'
                )
            else:
                value = "<unrecognized database format>"

        lines.append(f"{key} = {value}")

    if lines:
        found_any = True
        print(f"\n-- {path} --")
        print("\n".join(lines))

if not found_any:
    raise SystemExit(
        "No database or realm settings were found in runtime configuration."
    )
PY

echo
echo '== Shared authentication database state =='

/home/deck/bin/docker exec "$DATABASE" \
    sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
        SELECT DATABASE();

        SHOW DATABASES;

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

        SELECT
            COLUMN_NAME,
            COLUMN_TYPE,
            IS_NULLABLE,
            COLUMN_DEFAULT
        FROM information_schema.COLUMNS
        WHERE TABLE_SCHEMA = '\''acore_auth'\''
          AND TABLE_NAME = '\''realmlist'\''
        ORDER BY ORDINAL_POSITION;

        SELECT
            User,
            Host
        FROM mysql.user
        ORDER BY User, Host;
    "' ||
    fail 'Could not inspect the Vanilla authentication database'

echo
echo '== Current realm and account totals =='

/home/deck/bin/docker exec "$DATABASE" \
    sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
        SELECT '\''realms'\'', COUNT(*)
        FROM acore_auth.realmlist;

        SELECT '\''accounts'\'', COUNT(*)
        FROM acore_auth.account;

        SELECT '\''vanilla characters'\'', COUNT(*)
        FROM acore_characters.characters;
    "' ||
    fail 'Could not inspect current database totals'

echo
echo '== Current local port bindings =='

/home/deck/bin/docker ps \
    --format 'table {{.Names}}\t{{.Ports}}' |
    grep -E \
        'NAMES|blaine-ac-vanilla-wotlk|3724|3725|8085|8086' ||
    true

echo
echo '== Candidate Faction Free host ports =='

for PORT in 3725 8086; do
    if ss -ltnH |
        awk '{print $4}' |
        grep -Eq "[:.]${PORT}$"
    then
        echo "IN USE: $PORT"
    else
        echo "AVAILABLE: $PORT"
    fi
done

echo
echo '== Faction Free source pins =='

printf 'Core:         '
git -C "$FF_SOURCE" rev-parse HEAD

printf 'AHBot:        '
git -C "$FF_SOURCE/modules/mod-ah-bot-plus" rev-parse HEAD

printf 'ALE:          '
git -C "$FF_SOURCE/modules/mod-ale" rev-parse HEAD

printf 'Faction Free: '
git -C "$FF_SOURCE/custom/faction-free/upstream" rev-parse HEAD

echo
echo '== Shared-auth architecture census complete =='
echo 'No files, databases, containers, networks, or configurations were changed.'
BASH

## Assistant

I only see the command block, not the terminal output.

Run **only that block** in the terminal. When it finishes, paste everything from:

```text
== Verify current state ==
```

through:

```text
== Shared-auth architecture census complete ==
```

or through the first `ERROR:` line if it stops early.

## Assistant

The census confirms the correct architecture:

- Existing authserver remains on **3724**.
- Existing `acore_auth` remains the authoritative account and realm database.
- Faction Free receives **RealmID 2** and host world port **8086**.
- Faction Free does **not** receive another authserver.
- Its world and character databases remain independent.
- Its worldserver joins the existing internal auth network.
- Port **3725 is not needed**.
- After the second realm row is added, one login will show both realms. fileciteturn9file0

This next block creates that shared-auth child skeleton but does not build, start, or add the realm-list entry yet.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
CORE_TAG=34a8bd6655c0

PARENT_PROJECT=blaine-ac-vanilla-wotlk
PARENT_COMPOSE_DIR="$ROOT/linux/containers/vanilla-wotlk"
PARENT_COMPOSE="$PARENT_COMPOSE_DIR/compose.yaml"
PARENT_RUNTIME="$ROOT/linux/runtime/vanilla-wotlk"
PARENT_DATABASE="${PARENT_PROJECT}-database"
PARENT_WORLD_IMAGE="${PARENT_PROJECT}-worldserver:${CORE_TAG}"
SHARED_AUTH_NETWORK="${PARENT_PROJECT}-network"

CHILD_PROJECT=blaine-ac-faction-free
CHILD_SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-faction-free"
CHILD_RUNTIME="$ROOT/linux/runtime/faction-free"
CHILD_DATABASE="$ROOT/linux/databases/faction-free"
CHILD_INITDB="$CHILD_DATABASE/initdb"
CHILD_COMPOSE_DIR="$ROOT/linux/containers/faction-free"
CHILD_COMPOSE="$CHILD_COMPOSE_DIR/compose.yaml"
CHILD_BUILD="$ROOT/linux/builds/faction-free"

FF_UPSTREAM="$CHILD_SOURCE/custom/faction-free/upstream"

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Shared-auth Faction Free preflight =='

[[ -d "$CHILD_SOURCE/.git" ]] ||
    fail "Faction Free source is missing: $CHILD_SOURCE"

[[ -d "$FF_UPSTREAM/.git" ]] ||
    fail "Faction Free upstream checkout is missing: $FF_UPSTREAM"

[[ -d "$PARENT_RUNTIME" ]] ||
    fail "Vanilla runtime is missing: $PARENT_RUNTIME"

[[ -f "$PARENT_COMPOSE" ]] ||
    fail "Vanilla Compose definition is missing: $PARENT_COMPOSE"

/home/deck/bin/docker inspect "$PARENT_DATABASE" >/dev/null 2>&1 ||
    fail "Vanilla database container is missing: $PARENT_DATABASE"

/home/deck/bin/docker image inspect "$PARENT_WORLD_IMAGE" >/dev/null 2>&1 ||
    fail "Vanilla worldserver image is missing: $PARENT_WORLD_IMAGE"

/home/deck/bin/docker network inspect "$SHARED_AUTH_NETWORK" >/dev/null 2>&1 ||
    fail "Shared authentication network is missing: $SHARED_AUTH_NETWORK"

for DESTINATION in \
    "$CHILD_RUNTIME" \
    "$CHILD_DATABASE" \
    "$CHILD_COMPOSE_DIR" \
    "$CHILD_BUILD"
do
    [[ ! -e "$DESTINATION" ]] ||
        fail "Destination already exists: $DESTINATION"
done

echo 'All Faction Free destinations are available.'

echo
echo '== Create independent runtime configuration =='

mkdir -p "$CHILD_RUNTIME"
chmod 0777 "$CHILD_RUNTIME"

/home/deck/bin/docker run --rm \
    --user 1000:1000 \
    --entrypoint /usr/bin/env \
    -v "$PARENT_RUNTIME:/source:ro" \
    -v "$CHILD_RUNTIME:/destination" \
    "$PARENT_WORLD_IMAGE" \
    bash -lc '
        set -eu

        mkdir -p \
            /destination/etc \
            /destination/logs \
            /destination/temp

        cp -R \
            --no-preserve=ownership,mode,timestamps \
            /source/etc/. \
            /destination/etc/
    ' ||
    fail 'Could not copy the independent runtime configuration'

echo
echo '== Create storage-efficient shared client-data tree =='

/home/deck/bin/docker run --rm \
    --user 0:0 \
    --entrypoint /usr/bin/env \
    -v "$PARENT_RUNTIME:/source:ro" \
    -v "$CHILD_RUNTIME:/destination" \
    -v "$FF_UPSTREAM:/faction-free:ro" \
    "$PARENT_WORLD_IMAGE" \
    bash -lc '
        set -eu

        mkdir -p /destination/data

        cp -R -l \
            /source/data/. \
            /destination/data/

        for dbc in \
            Achievement.dbc \
            Faction.dbc \
            FactionTemplate.dbc
        do
            rm -f "/destination/data/dbc/$dbc"

            cp \
                "/faction-free/dbc/$dbc" \
                "/destination/data/dbc/$dbc"
        done

        chmod -R a+rX /destination/data
    ' ||
    fail 'Could not create the Faction Free client-data tree'

echo
echo '== Configure Faction Free as RealmID 2 =='

/home/deck/bin/docker run --rm \
    --user 1000:1000 \
    --entrypoint /usr/bin/env \
    -v "$CHILD_RUNTIME:/runtime" \
    "$PARENT_WORLD_IMAGE" \
    bash -lc '
        set -eu

        CONF=/runtime/etc/worldserver.conf

        grep -Eq \
            "^[[:space:]]*RealmID[[:space:]]*=" \
            "$CONF"

        sed -i -E \
            "s/^[[:space:]]*RealmID[[:space:]]*=.*/RealmID = 2/" \
            "$CONF"

        grep -Eq \
            "^[[:space:]]*WorldServerPort[[:space:]]*=[[:space:]]*8085" \
            "$CONF"
    ' ||
    fail 'Could not configure the Faction Free realm identity'

grep -Fxq \
    'AuctionHouseBot.EnableSeller = true' \
    "$CHILD_RUNTIME/etc/modules/mod_ahbot.conf" ||
    fail 'AHBot seller configuration was not preserved'

grep -Fxq \
    'AuctionHouseBot.GUIDs = 2,3,4' \
    "$CHILD_RUNTIME/etc/modules/mod_ahbot.conf" ||
    fail 'AHBot GUID configuration was not preserved'

grep -Eq \
    '^[[:space:]]*RealmID[[:space:]]*=[[:space:]]*2' \
    "$CHILD_RUNTIME/etc/worldserver.conf" ||
    fail 'Faction Free RealmID was not set to 2'

echo 'Runtime configuration created with RealmID 2.'

echo
echo '== Verify modified DBC files =='

for DBC in \
    Achievement.dbc \
    Faction.dbc \
    FactionTemplate.dbc
do
    CHILD_DBC="$CHILD_RUNTIME/data/dbc/$DBC"
    UPSTREAM_DBC="$FF_UPSTREAM/dbc/$DBC"
    PARENT_DBC="$PARENT_RUNTIME/data/dbc/$DBC"

    cmp -s "$CHILD_DBC" "$UPSTREAM_DBC" ||
        fail "$DBC does not match Faction Free upstream"

    if cmp -s "$CHILD_DBC" "$PARENT_DBC"; then
        fail "$DBC unexpectedly still matches Vanilla WotLK"
    fi

    sha256sum "$CHILD_DBC"
done

echo
echo '== Create isolated database seed =='

mkdir -p \
    "$CHILD_DATABASE/mysql" \
    "$CHILD_INITDB"

for DB_NAME in \
    acore_auth \
    acore_characters \
    acore_world
do
    case "$DB_NAME" in
        acore_auth)
            PREFIX=00
            ;;
        acore_characters)
            PREFIX=10
            ;;
        acore_world)
            PREFIX=20
            ;;
    esac

    OUTPUT="$CHILD_INITDB/${PREFIX}-${DB_NAME}.sql.gz"

    echo "Dumping $DB_NAME ..."

    /home/deck/bin/docker exec \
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
        fail "Database seed is empty: $OUTPUT"

    gzip -t "$OUTPUT" ||
        fail "Database seed is corrupt: $OUTPUT"

    stat -c '%s bytes  %n' "$OUTPUT"
done

echo
echo '== Create shared-auth Compose definition =='

mkdir -p "$CHILD_COMPOSE_DIR"

if [[ -f "$PARENT_COMPOSE_DIR/.env" ]]; then
    cp -p \
        "$PARENT_COMPOSE_DIR/.env" \
        "$CHILD_COMPOSE_DIR/.env"
fi

python3 - "$PARENT_COMPOSE" "$CHILD_COMPOSE" <<'PY'
from pathlib import Path
import re
import sys
import textwrap

parent_path = Path(sys.argv[1])
child_path = Path(sys.argv[2])

parent_text = parent_path.read_text(encoding="utf-8")

password_match = re.search(
    r"(?m)^[ \t]+MYSQL_ROOT_PASSWORD:[ \t]*(.+)$",
    parent_text,
)

if not password_match:
    raise SystemExit(
        "Could not preserve the parent MYSQL_ROOT_PASSWORD expression"
    )

password_expression = password_match.group(1).strip()

compose = f"""
name: blaine-ac-faction-free

x-source-build: &source-build
  context: ../../../repositories/derived/azerothcore-wotlk-faction-free
  dockerfile: apps/docker/Dockerfile
  args:
    USER_ID: "1000"
    GROUP_ID: "1000"
    DOCKER_USER: acore

services:
  realm-database:
    container_name: blaine-ac-faction-free-database
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: {password_expression}
    volumes:
      - ../../databases/faction-free/mysql:/var/lib/mysql
      - ../../databases/faction-free/initdb:/docker-entrypoint-initdb.d:ro
    networks:
      realm:
        aliases:
          - realm-database
    restart: unless-stopped
    healthcheck:
      test:
        - CMD-SHELL
        - mysqladmin ping -h 127.0.0.1 -uroot -p$$MYSQL_ROOT_PASSWORD --silent
      interval: 5s
      timeout: 10s
      retries: 60

  db-import:
    container_name: blaine-ac-faction-free-db-import
    image: blaine-ac-faction-free-db-import:34a8bd6655c0
    build:
      <<: *source-build
      target: db-import
    environment:
      AC_LOGIN_DATABASE_INFO: "realm-database;3306;root;${{MYSQL_ROOT_PASSWORD}};acore_auth"
      AC_WORLD_DATABASE_INFO: "realm-database;3306;root;${{MYSQL_ROOT_PASSWORD}};acore_world"
      AC_CHARACTER_DATABASE_INFO: "realm-database;3306;root;${{MYSQL_ROOT_PASSWORD}};acore_characters"
      AC_DATA_DIR: /azerothcore/env/dist/data
      AC_LOGS_DIR: /azerothcore/env/dist/logs
    volumes:
      - ../../runtime/faction-free/etc:/azerothcore/env/dist/etc
      - ../../runtime/faction-free/logs:/azerothcore/env/dist/logs
    networks:
      - realm
    depends_on:
      realm-database:
        condition: service_healthy

  worldserver:
    container_name: blaine-ac-faction-free-worldserver
    image: blaine-ac-faction-free-worldserver:34a8bd6655c0
    build:
      <<: *source-build
      target: worldserver
    environment:
      AC_LOGIN_DATABASE_INFO: "blaine-ac-vanilla-wotlk-database;3306;root;${{MYSQL_ROOT_PASSWORD}};acore_auth"
      AC_WORLD_DATABASE_INFO: "realm-database;3306;root;${{MYSQL_ROOT_PASSWORD}};acore_world"
      AC_CHARACTER_DATABASE_INFO: "realm-database;3306;root;${{MYSQL_ROOT_PASSWORD}};acore_characters"
      AC_DATA_DIR: /azerothcore/env/dist/data
      AC_LOGS_DIR: /azerothcore/env/dist/logs
    volumes:
      - ../../runtime/faction-free/etc:/azerothcore/env/dist/etc
      - ../../runtime/faction-free/logs:/azerothcore/env/dist/logs
      - ../../runtime/faction-free/data:/azerothcore/env/dist/data:ro
    networks:
      - realm
      - shared-auth
      - host-access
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
    external: true
    name: blaine-ac-vanilla-wotlk-network

  host-access:
    name: blaine-ac-faction-free-host-access
    driver: bridge
"""

child_path.write_text(
    textwrap.dedent(compose).lstrip(),
    encoding="utf-8",
)
PY

/home/deck/bin/docker compose \
    --project-directory "$CHILD_COMPOSE_DIR" \
    -p "$CHILD_PROJECT" \
    -f "$CHILD_COMPOSE" \
    config -q ||
    fail 'Faction Free shared-auth Compose definition is invalid'

echo 'Faction Free Compose definition is valid.'

echo
echo '== Create build and provenance area =='

mkdir -p \
    "$CHILD_BUILD/logs" \
    "$CHILD_BUILD/manifests"

cat > "$CHILD_BUILD/manifests/server-definition.txt" <<'EOF'
Server name: Faction Free
Technical slug: faction-free
Compose project: blaine-ac-faction-free

Realm architecture:
  Shared authserver: blaine-ac-vanilla-wotlk-authserver
  Shared authentication database: acore_auth
  Shared authserver host port: 3724
  Realm ID: 2

Independent realm services:
  World database: Faction Free MySQL
  Character database: Faction Free MySQL
  Worldserver host port: 8086
  Worldserver container port: 8085

AzerothCore:
  34a8bd6655c02448d3da6195dcd00647f634dde3

Inherited AHBot:
  1822d96072a5168a775551fa5017ec947c9fbf7b

ALE:
  9e5b8c66efeb383871ec58b925e47094c92cc8d5

Faction Free upstream:
  14c62fee2f97df3bb52b3ac5ffcc5686ec05a2fa

Client-data strategy:
  Vanilla client-data files are hard-linked to avoid duplicate storage.
  The three Faction Free DBC files are independent replacements.
EOF

echo
echo '== Verify shared-auth architecture =='

if grep -q 'authserver:' "$CHILD_COMPOSE"; then
    fail 'Faction Free Compose unexpectedly defines an authserver'
fi

if grep -q '3725' "$CHILD_COMPOSE"; then
    fail 'Faction Free Compose unexpectedly uses a second authserver port'
fi

grep -nE \
    '^(name:|  realm-database:|  db-import:|  worldserver:|[[:space:]]+AC_(LOGIN|WORLD|CHARACTER)_DATABASE_INFO:|[[:space:]]+- "127\.0\.0\.1:8086:8085"|[[:space:]]+name: blaine-ac-vanilla-wotlk-network)' \
    "$CHILD_COMPOSE"

echo
echo '== Created Faction Free footprint =='

du -sh \
    "$CHILD_SOURCE" \
    "$CHILD_RUNTIME" \
    "$CHILD_DATABASE" \
    "$CHILD_COMPOSE_DIR" \
    "$CHILD_BUILD"

echo
echo '== Confirm Faction Free remains stopped =='

/home/deck/bin/docker compose \
    --project-directory "$CHILD_COMPOSE_DIR" \
    -p "$CHILD_PROJECT" \
    -f "$CHILD_COMPOSE" \
    ps -a

echo
echo 'Shared-auth Faction Free skeleton created successfully.'
echo
echo 'Shared login port: 3724'
echo 'Faction Free RealmID: 2'
echo 'Faction Free world port: 8086'
echo
echo 'No Faction Free containers were built or started.'
echo 'No second realm-list row was inserted yet.'
echo 'Vanilla WotLK remained online.'
BASH
```

Once this succeeds, the remaining sequence is:

1. Integrate and validate the ALE Lua scripts.
2. Build the Faction Free images.
3. Initialize its private database.
4. Apply the Faction Free SQL.
5. Start its worldserver.
6. Insert realm ID `2` into the shared `acore_auth.realmlist`.
7. Confirm both realms appear under the same login.

## Assistant

The failure occurred only during the client-data hard-link step. Linux treated the two Docker bind mounts as separate filesystems and returned `Invalid cross-device link`. No database, Compose project, build area, or realm-list entry was created. fileciteturn10file0

The better modular layout is:

```text
Vanilla data/maps, mmaps, vmaps, etc. — shared read-only
Faction Free DBC directory              — independent overlay
Faction Free configuration              — independent
Faction Free world/character databases  — independent
Authentication/accounts/realm list      — shared
```

This avoids duplicating roughly 3 GB per realm while ensuring Faction Free cannot modify Vanilla’s data.

Paste only this replacement block:

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
CORE_TAG=34a8bd6655c0

PARENT_PROJECT=blaine-ac-vanilla-wotlk
PARENT_COMPOSE_DIR="$ROOT/linux/containers/vanilla-wotlk"
PARENT_COMPOSE="$PARENT_COMPOSE_DIR/compose.yaml"
PARENT_RUNTIME="$ROOT/linux/runtime/vanilla-wotlk"
PARENT_DATA="$PARENT_RUNTIME/data"
PARENT_DATABASE="${PARENT_PROJECT}-database"
PARENT_WORLD_IMAGE="${PARENT_PROJECT}-worldserver:${CORE_TAG}"
SHARED_AUTH_NETWORK="${PARENT_PROJECT}-network"

CHILD_PROJECT=blaine-ac-faction-free
CHILD_SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-faction-free"
CHILD_RUNTIME="$ROOT/linux/runtime/faction-free"
CHILD_DATABASE="$ROOT/linux/databases/faction-free"
CHILD_INITDB="$CHILD_DATABASE/initdb"
CHILD_COMPOSE_DIR="$ROOT/linux/containers/faction-free"
CHILD_COMPOSE="$CHILD_COMPOSE_DIR/compose.yaml"
CHILD_BUILD="$ROOT/linux/builds/faction-free"

FF_UPSTREAM="$CHILD_SOURCE/custom/faction-free/upstream"

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Verify existing architecture =='

[[ -d "$CHILD_SOURCE/.git" ]] ||
    fail "Faction Free source is missing: $CHILD_SOURCE"

[[ -d "$FF_UPSTREAM/.git" ]] ||
    fail "Faction Free upstream checkout is missing: $FF_UPSTREAM"

[[ -d "$PARENT_RUNTIME" ]] ||
    fail "Vanilla runtime is missing: $PARENT_RUNTIME"

[[ -d "$PARENT_DATA/dbc" ]] ||
    fail "Vanilla data directory is incomplete: $PARENT_DATA"

[[ -f "$PARENT_COMPOSE" ]] ||
    fail "Vanilla Compose definition is missing: $PARENT_COMPOSE"

/home/deck/bin/docker inspect "$PARENT_DATABASE" >/dev/null 2>&1 ||
    fail "Shared database container is missing: $PARENT_DATABASE"

/home/deck/bin/docker image inspect "$PARENT_WORLD_IMAGE" >/dev/null 2>&1 ||
    fail "Vanilla worldserver image is missing: $PARENT_WORLD_IMAGE"

/home/deck/bin/docker network inspect "$SHARED_AUTH_NETWORK" >/dev/null 2>&1 ||
    fail "Shared authentication network is missing: $SHARED_AUTH_NETWORK"

DB_HEALTH="$(
    /home/deck/bin/docker inspect \
        --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$PARENT_DATABASE"
)"

[[ "$DB_HEALTH" == "healthy" ]] ||
    fail "Shared database is not healthy: $DB_HEALTH"

echo 'Vanilla WotLK and the shared authentication database are healthy.'

echo
echo '== Remove partial Faction Free runtime =='

if [[ -d "$CHILD_RUNTIME" ]]; then
    /home/deck/bin/docker run --rm \
        --user 0:0 \
        --entrypoint /usr/bin/env \
        -v "$CHILD_RUNTIME:/target" \
        "$PARENT_WORLD_IMAGE" \
        bash -lc '
            set -eu
            find /target -mindepth 1 -delete
        ' ||
        fail 'Could not remove the partial runtime contents'

    rmdir "$CHILD_RUNTIME" ||
        fail 'Partial runtime directory remained after cleanup'

    echo "Removed partial runtime: $CHILD_RUNTIME"
else
    echo 'No partial runtime required cleanup.'
fi

for DESTINATION in \
    "$CHILD_DATABASE" \
    "$CHILD_COMPOSE_DIR" \
    "$CHILD_BUILD"
do
    [[ ! -e "$DESTINATION" ]] ||
        fail "Unexpected child destination already exists: $DESTINATION"
done

echo
echo '== Create independent Faction Free runtime =='

mkdir -p "$CHILD_RUNTIME"
chmod 0777 "$CHILD_RUNTIME"

/home/deck/bin/docker run --rm \
    --user 1000:1000 \
    --entrypoint /usr/bin/env \
    -v "$PARENT_RUNTIME:/source:ro" \
    -v "$CHILD_RUNTIME:/destination" \
    "$PARENT_WORLD_IMAGE" \
    bash -lc '
        set -eu

        mkdir -p \
            /destination/etc \
            /destination/logs \
            /destination/temp \
            /destination/data/dbc

        cp -R \
            --no-preserve=ownership,mode,timestamps \
            /source/etc/. \
            /destination/etc/
    ' ||
    fail 'Could not create the independent runtime configuration'

echo
echo '== Install only the independent Faction Free DBC overlay =='

for DBC in \
    Achievement.dbc \
    Faction.dbc \
    FactionTemplate.dbc
do
    SOURCE_DBC="$FF_UPSTREAM/dbc/$DBC"
    TARGET_DBC="$CHILD_RUNTIME/data/dbc/$DBC"

    [[ -f "$SOURCE_DBC" ]] ||
        fail "Faction Free DBC is missing: $SOURCE_DBC"

    cp "$SOURCE_DBC" "$TARGET_DBC"

    cmp -s "$SOURCE_DBC" "$TARGET_DBC" ||
        fail "DBC copy verification failed: $DBC"

    if cmp -s "$TARGET_DBC" "$PARENT_DATA/dbc/$DBC"; then
        fail "$DBC unexpectedly matches the Vanilla DBC"
    fi

    sha256sum "$TARGET_DBC"
done

chmod -R a+rX "$CHILD_RUNTIME/data"

echo
echo '== Configure Faction Free as RealmID 2 =='

python3 - "$CHILD_RUNTIME/etc/worldserver.conf" <<'PY'
from pathlib import Path
import re
import sys

path = Path(sys.argv[1])
text = path.read_text(encoding="utf-8")

text, realm_count = re.subn(
    r"(?m)^[ \t]*RealmID[ \t]*=.*$",
    "RealmID = 2",
    text,
)

if realm_count != 1:
    raise SystemExit(
        f"Expected one active RealmID setting; changed {realm_count}"
    )

port_matches = re.findall(
    r"(?m)^[ \t]*WorldServerPort[ \t]*=[ \t]*(\d+)",
    text,
)

if port_matches != ["8085"]:
    raise SystemExit(
        f"Unexpected WorldServerPort setting: {port_matches}"
    )

path.write_text(text, encoding="utf-8")
PY

grep -Eq \
    '^[[:space:]]*RealmID[[:space:]]*=[[:space:]]*2' \
    "$CHILD_RUNTIME/etc/worldserver.conf" ||
    fail 'Faction Free RealmID was not set to 2'

grep -Fxq \
    'AuctionHouseBot.EnableSeller = true' \
    "$CHILD_RUNTIME/etc/modules/mod_ahbot.conf" ||
    fail 'AHBot seller setting was not preserved'

grep -Fxq \
    'AuctionHouseBot.GUIDs = 2,3,4' \
    "$CHILD_RUNTIME/etc/modules/mod_ahbot.conf" ||
    fail 'AHBot GUID list was not preserved'

echo 'RealmID 2 and AHBot configuration are correct.'

echo
echo '== Create independent world and character database seeds =='

mkdir -p \
    "$CHILD_DATABASE/mysql" \
    "$CHILD_INITDB"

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
            fail "Unexpected seed database: $DB_NAME"
            ;;
    esac

    OUTPUT="$CHILD_INITDB/${PREFIX}-${DB_NAME}.sql.gz"

    echo "Dumping $DB_NAME ..."

    /home/deck/bin/docker exec \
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
        fail "Database seed is empty: $OUTPUT"

    gzip -t "$OUTPUT" ||
        fail "Database seed is corrupt: $OUTPUT"

    stat -c '%s bytes  %n' "$OUTPUT"
done

echo
echo '== Create shared-auth Compose definition =='

mkdir -p "$CHILD_COMPOSE_DIR"

if [[ -f "$PARENT_COMPOSE_DIR/.env" ]]; then
    cp -p \
        "$PARENT_COMPOSE_DIR/.env" \
        "$CHILD_COMPOSE_DIR/.env"
fi

python3 - \
    "$PARENT_COMPOSE" \
    "$CHILD_COMPOSE" \
    "$PARENT_DATA" <<'PY'
from pathlib import Path
import re
import sys
import textwrap

parent_path = Path(sys.argv[1])
child_path = Path(sys.argv[2])
parent_data = sys.argv[3]

parent_text = parent_path.read_text(encoding="utf-8")

password_match = re.search(
    r"(?m)^[ \t]+MYSQL_ROOT_PASSWORD:[ \t]*(.+)$",
    parent_text,
)

if not password_match:
    raise SystemExit(
        "Could not preserve the parent MYSQL_ROOT_PASSWORD expression"
    )

password_expression = password_match.group(1).strip()

compose = f"""
name: blaine-ac-faction-free

x-source-build: &source-build
  context: ../../../repositories/derived/azerothcore-wotlk-faction-free
  dockerfile: apps/docker/Dockerfile
  args:
    USER_ID: "1000"
    GROUP_ID: "1000"
    DOCKER_USER: acore

services:
  realm-database:
    container_name: blaine-ac-faction-free-database
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: {password_expression}
    volumes:
      - ../../databases/faction-free/mysql:/var/lib/mysql
      - ../../databases/faction-free/initdb:/docker-entrypoint-initdb.d:ro
    networks:
      realm:
        aliases:
          - realm-database
    restart: unless-stopped
    healthcheck:
      test:
        - CMD-SHELL
        - mysqladmin ping -h 127.0.0.1 -uroot -p$$MYSQL_ROOT_PASSWORD --silent
      interval: 5s
      timeout: 10s
      retries: 60

  db-import:
    container_name: blaine-ac-faction-free-db-import
    image: blaine-ac-faction-free-db-import:34a8bd6655c0
    build:
      <<: *source-build
      target: db-import
    environment:
      AC_LOGIN_DATABASE_INFO: "blaine-ac-vanilla-wotlk-database;3306;root;${{MYSQL_ROOT_PASSWORD}};acore_auth"
      AC_WORLD_DATABASE_INFO: "realm-database;3306;root;${{MYSQL_ROOT_PASSWORD}};acore_world"
      AC_CHARACTER_DATABASE_INFO: "realm-database;3306;root;${{MYSQL_ROOT_PASSWORD}};acore_characters"
      AC_DATA_DIR: /azerothcore/env/dist/data
      AC_LOGS_DIR: /azerothcore/env/dist/logs
    volumes:
      - ../../runtime/faction-free/etc:/azerothcore/env/dist/etc
      - ../../runtime/faction-free/logs:/azerothcore/env/dist/logs
      - {parent_data}:/azerothcore/env/dist/data:ro
      - ../../runtime/faction-free/data/dbc:/azerothcore/env/dist/data/dbc:ro
    networks:
      - realm
      - shared-auth
    depends_on:
      realm-database:
        condition: service_healthy

  worldserver:
    container_name: blaine-ac-faction-free-worldserver
    image: blaine-ac-faction-free-worldserver:34a8bd6655c0
    build:
      <<: *source-build
      target: worldserver
    environment:
      AC_LOGIN_DATABASE_INFO: "blaine-ac-vanilla-wotlk-database;3306;root;${{MYSQL_ROOT_PASSWORD}};acore_auth"
      AC_WORLD_DATABASE_INFO: "realm-database;3306;root;${{MYSQL_ROOT_PASSWORD}};acore_world"
      AC_CHARACTER_DATABASE_INFO: "realm-database;3306;root;${{MYSQL_ROOT_PASSWORD}};acore_characters"
      AC_DATA_DIR: /azerothcore/env/dist/data
      AC_LOGS_DIR: /azerothcore/env/dist/logs
    volumes:
      - ../../runtime/faction-free/etc:/azerothcore/env/dist/etc
      - ../../runtime/faction-free/logs:/azerothcore/env/dist/logs
      - {parent_data}:/azerothcore/env/dist/data:ro
      - ../../runtime/faction-free/data/dbc:/azerothcore/env/dist/data/dbc:ro
    networks:
      - realm
      - shared-auth
      - host-access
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
    external: true
    name: blaine-ac-vanilla-wotlk-network

  host-access:
    name: blaine-ac-faction-free-host-access
    driver: bridge
"""

child_path.write_text(
    textwrap.dedent(compose).lstrip(),
    encoding="utf-8",
)
PY

/home/deck/bin/docker compose \
    --project-directory "$CHILD_COMPOSE_DIR" \
    -p "$CHILD_PROJECT" \
    -f "$CHILD_COMPOSE" \
    config -q ||
    fail 'Faction Free shared-auth Compose definition is invalid'

echo 'Faction Free Compose definition is valid.'

echo
echo '== Create build and provenance area =='

mkdir -p \
    "$CHILD_BUILD/logs" \
    "$CHILD_BUILD/manifests"

cat > "$CHILD_BUILD/manifests/server-definition.txt" <<EOF
Server name: Faction Free
Technical slug: faction-free
Compose project: blaine-ac-faction-free

Authentication:
  Shared authserver: blaine-ac-vanilla-wotlk-authserver
  Shared database: acore_auth
  Shared login port: 3724
  Realm ID: 2

Independent realm services:
  Database container: blaine-ac-faction-free-database
  World database: acore_world
  Character database: acore_characters
  Worldserver host port: 8086
  Worldserver container port: 8085

Client-data architecture:
  Shared Vanilla data root: $PARENT_DATA
  Shared data is mounted read-only.
  Faction Free provides an independent DBC overlay containing:
    Achievement.dbc
    Faction.dbc
    FactionTemplate.dbc

AzerothCore:
  34a8bd6655c02448d3da6195dcd00647f634dde3

Inherited AHBot:
  1822d96072a5168a775551fa5017ec947c9fbf7b

ALE:
  9e5b8c66efeb383871ec58b925e47094c92cc8d5

Faction Free upstream:
  14c62fee2f97df3bb52b3ac5ffcc5686ec05a2fa
EOF

echo
echo '== Verify architecture =='

if grep -Eq \
    '^[[:space:]]{2}authserver:' \
    "$CHILD_COMPOSE"
then
    fail 'Faction Free unexpectedly defines an authserver service'
fi

if grep -q '3725' "$CHILD_COMPOSE"; then
    fail 'Faction Free unexpectedly uses a second login port'
fi

grep -Fq \
    "$PARENT_DATA:/azerothcore/env/dist/data:ro" \
    "$CHILD_COMPOSE" ||
    fail 'Shared read-only Vanilla data mount is missing'

grep -Fq \
    '../../runtime/faction-free/data/dbc:/azerothcore/env/dist/data/dbc:ro' \
    "$CHILD_COMPOSE" ||
    fail 'Faction Free DBC overlay mount is missing'

echo
echo 'Compose architecture:'

grep -nE \
    '^(name:|  realm-database:|  db-import:|  worldserver:|[[:space:]]+AC_(LOGIN|WORLD|CHARACTER)_DATABASE_INFO:|[[:space:]]+- "127\.0\.0\.1:8086:8085"|[[:space:]]+name: blaine-ac-vanilla-wotlk-network)' \
    "$CHILD_COMPOSE"

echo
echo '== Created footprint =='

du -sh \
    "$CHILD_SOURCE" \
    "$CHILD_RUNTIME" \
    "$CHILD_DATABASE" \
    "$CHILD_COMPOSE_DIR" \
    "$CHILD_BUILD"

echo
echo '== Confirm Faction Free remains stopped =='

/home/deck/bin/docker compose \
    --project-directory "$CHILD_COMPOSE_DIR" \
    -p "$CHILD_PROJECT" \
    -f "$CHILD_COMPOSE" \
    ps -a

echo
echo 'Shared-auth Faction Free skeleton created successfully.'
echo
echo 'One shared login:        127.0.0.1:3724'
echo 'Vanilla WotLK RealmID:   1'
echo 'Faction Free RealmID:    2'
echo 'Vanilla world port:      8085'
echo 'Faction Free world port: 8086'
echo
echo 'No Faction Free container was built or started.'
echo 'No Faction Free realm-list row was inserted yet.'
echo 'Vanilla WotLK remained online.'
BASH
```

This corrected version is more modular than the hard-link approach: the large immutable client-data set is mounted once and shared, while realm-specific DBC changes remain isolated.

## Assistant

Nothing ran. The shell saw `3bash` instead of `bash`, so it stopped immediately with `command not found`. No files or services were changed. fileciteturn11file0

Run the same block again, but make sure the first line is exactly:

```bash
bash <<'BASH'
```

There must be **no `3` before `bash`**.

## User

echo 'Faction Free world port: 8086'
echo
echo 'No Faction Free container was built or started.'
echo 'No Faction Free realm-list row was inserted yet.'
echo 'Vanilla WotLK remained online.'
BASH
bash: 3bash: command not found
(127)(deck@steamdeck ~)$ 


that was not the command block

## Assistant

You’re right. Those lines were only the **end of the heredoc and the resulting error**, not the command block itself.

The actual problem is at the very first line of the transcript:

```text
(1)(deck@steamdeck ~)$ 3bash <<'BASH'
```

Bash accepted the entire heredoc until the closing `BASH`, then attempted to execute a command literally named `3bash`, which does not exist. Therefore **none of the commands inside the block ran**.

The block itself was not the problem. Only the accidental leading `3` before `bash` prevented execution.

## User

so...

## Assistant

So the full block is still in your Bash history. Run this one line:

```bash
fc -s 3bash=bash
```

That replaces `3bash` with `bash` in the previous command and executes the entire original block.

## Assistant

The runtime itself is valid. Only the host-side DBC write failed because `data/dbc` is owned through Docker’s remapped UID. No database, Compose, build, or realm-list changes occurred. fileciteturn12file0

We will repair **only the runtime** through Docker. Paste this block:

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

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

/home/deck/bin/docker run --rm \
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

/home/deck/bin/docker run --rm \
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

A successful result should display the three DBC hashes, `RealmID = 2`, `WorldServerPort = 8085`, and both AHBot settings.

## User

(1)(deck@steamdeck ~)$ bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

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

/home/deck/bin/docker run --rm \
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

/home/deck/bin/docker run --rm \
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

== Verify partial runtime state ==
Partial runtime is present; later stages remain absent.

== Install DBC overlay through Docker ==

== Configure RealmID 2 through Docker ==

== Verify Faction Free runtime ==
19dd6685e4f867eadaafd1b0afa5070985011bdcd724ad68cb48076f46412dd6  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/data/dbc/Achievement.dbc
cb17db4d0b90e0d8f4801dc8ea926f05b73b8a8d512bae851bba6d28b79a8bd9  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/data/dbc/Faction.dbc
a344d5546ce50f977170606f24a193066663c0675cdb893a93a6a6a9f21e3c5a  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/data/dbc/FactionTemplate.dbc
RealmID = 2
WorldServerPort = 8085
AuctionHouseBot.EnableSeller = true
AuctionHouseBot.GUIDs = 2,3,4

Faction Free runtime repair completed.
RealmID: 2
Container world port: 8085
Future host world port: 8086

No database, Compose project, build, or realm-list entry was created.
(deck@steamdeck ~)$

## Assistant

The Faction Free runtime is now correct:

- Faction Free DBC replacements installed and verified.
- `RealmID = 2`.
- Internal worldserver port remains `8085`; Docker will expose it as host port `8086`.
- AHBot retains GUIDs `2,3,4`.
- Vanilla remains untouched.

Next, create only the independent Faction Free database seed. This copies Vanilla’s current world and character databases as the starting point—including the three AHBot characters—but they become independent afterward.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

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

/home/deck/bin/docker inspect "$PARENT_DATABASE" >/dev/null 2>&1 ||
    fail "Vanilla database container is missing: $PARENT_DATABASE"

HEALTH="$(
    /home/deck/bin/docker inspect \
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

    /home/deck/bin/docker exec \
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

This establishes the intended separation:

```text
Shared:      acore_auth and login accounts
Vanilla:     its own acore_world and acore_characters
Faction Free: its own copied acore_world and acore_characters
```

## User

(deck@steamdeck ~)$ bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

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

/home/deck/bin/docker inspect "$PARENT_DATABASE" >/dev/null 2>&1 ||
    fail "Vanilla database container is missing: $PARENT_DATABASE"

HEALTH="$(
    /home/deck/bin/docker inspect \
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

    /home/deck/bin/docker exec \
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

== Verify database seed destination ==
Vanilla database is healthy.

== Create Faction Free database directories ==

== Export independent realm databases ==
Exporting acore_characters ...
mysqldump: [Warning] Using a password on the command line interface can be insecure.
1378122 bytes  deck:deck  644  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/faction-free/initdb/10-acore_characters.sql.gz
Exporting acore_world ...
mysqldump: [Warning] Using a password on the command line interface can be insecure.
91434248 bytes  deck:deck  644  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/faction-free/initdb/20-acore_world.sql.gz

== Verify seed contents ==

-- 10-acore_characters.sql.gz --
CREATE DATABASE /*!32312 IF NOT EXISTS*/ `acore_characters` /*!40100 DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci */ /*!80016 DEFAULT ENCRYPTION='N' */;

ERROR: Database declaration was not found in /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/faction-free/initdb/10-acore_characters.sql.gz
(1)(deck@steamdeck ~)$

## Assistant

The database exports succeeded. The verification logic was faulty.

`grep -m1` found and printed the correct `CREATE DATABASE` line, then exited immediately. Because `pipefail` was enabled, `gzip` receiving a closed pipe was treated as an error, so the script incorrectly called `fail`.

Do **not** recreate or delete the exports. Run this verification-only block:

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

The existing files—approximately **1.38 MB** for characters and **91.4 MB** for world—should remain in place.

## User

(1)(deck@steamdeck ~)$ bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

== Verify existing Faction Free database exports ==

-- 10-acore_characters.sql.gz --
CREATE DATABASE /*!32312 IF NOT EXISTS*/ `acore_characters` /*!40100 DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci */ /*!80016 DEFAULT ENCRYPTION='N' */;
1378122 bytes  deck:deck  644  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/faction-free/initdb/10-acore_characters.sql.gz

-- 20-acore_world.sql.gz --
CREATE DATABASE /*!32312 IF NOT EXISTS*/ `acore_world` /*!40100 DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci */ /*!80016 DEFAULT ENCRYPTION='N' */;
91434248 bytes  deck:deck  644  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/faction-free/initdb/20-acore_world.sql.gz

== Database seed footprint ==
89M     /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/faction-free

Faction Free database seed is valid.
Both independent realm databases were exported successfully.
No database container has been started.
Shared authentication data remains unchanged.
(deck@steamdeck ~)$

## Assistant

The independent database seed is valid. Nothing in shared authentication was changed.

The next step is a **read-only ALE integration audit**. We need the pinned module’s exact Lua directory and configuration names before copying the two Faction Free teleport scripts.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

This will establish the correct script installation path and whether any ALE configuration must be enabled before the Faction Free images are built.

## Assistant

The ALE audit succeeded, but the Lua scripts are **not ready to install unchanged**.

Confirmed:

- `ALE.Enabled = true`
- `ALE.ScriptPath = "lua_scripts"`
- All four required APIs exist in the pinned ALE source.
- Both Faction Free scripts call `GossipSendMenu(..., MenuId)`, but `MenuId` is not defined in the displayed code. Lua variable names are case-sensitive; the callback parameter is `menuid`, lowercase.
- The audit truncated the scripts before their registration blocks, so those handlers still need verification. fileciteturn13file0

Do not copy the Lua files yet. Run this read-only targeted audit:

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

This will determine whether the correct repair is to remove the optional third argument or replace `MenuId` with the callback’s lowercase `menuid`.

## Assistant

The audit resolves the `MenuId` issue definitively:

- `MenuId` is undefined in both scripts.
- Replacing it with lowercase `menuid` would still leave `OnGossipHello` broken because that callback has no `menuid` argument.
- ALE only requires the third `menu_id` argument when the gossip sender is a **Player**. These scripts pass the creature `object`, so the correct call uses only two arguments.
- Both scripts otherwise contain their expected registration blocks. fileciteturn15file0

Preserve the pinned upstream files unchanged and create corrected ported copies:

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

The duplicate event-2 registrations remain intentionally untouched until we verify ALE’s multi-handler dispatch behavior.

## User

bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

## Assistant

I only see the command block, not its terminal output.

Run that block in the terminal. Then paste the output beginning with:

```text
== Verify Lua port destination ==
```

and ending with either:

```text
Faction Free Lua port created successfully.
```

or the first `ERROR:` line.

## User

are you too broken to do this. you give me a command, I input it into konsole I paste what I get back and you say I'm giving you the prompt back. so that means that it's not doing anything

## Assistant

No. The transcript shows the block was pasted into Konsole, but it had **not executed yet** when you copied it back here.

The key evidence is that your paste ends at:

```text
BASH
```

There is no output below it and no returned prompt such as:

```text
(deck@steamdeck ~)$
```

Do **not** paste the block again. Go back to Konsole and press **Enter once**. That should submit the final `BASH` line and run the script.

If Konsole instead shows a continuation prompt like:

```text
>
```

type this by itself and press Enter:

```text
BASH
```

Once it runs, output will begin with:

```text
== Verify Lua port destination ==
```

## User

== Verify Lua port destination ==

ERROR: Ported Lua destination already exists: /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported
(1)(deck@steamdeck ~)$

## Assistant

That error means the previous run **did create the ported directory before you copied the output**. So it was doing something; the transcript just did not include the resulting output.

Do not delete anything yet. Run this read-only inspection:

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

This will tell us whether the previous run completed successfully or stopped partway through.

## User

(1)(deck@steamdeck ~)$ bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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
== Existing ported files ==
lua/FactionFreeTeleports_Gnome.lua
lua/FactionFreeTeleports_Goblin.lua
LUA_PORT_NOTES.txt

== Remaining undefined MenuId references ==
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported/LUA_PORT_NOTES.txt:12:  Removed the undefined third argument MenuId from four

== GossipSendMenu calls ==
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported/lua/FactionFreeTeleports_Gnome.lua:4:when calling the GossipSendMenu option.
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported/lua/FactionFreeTeleports_Gnome.lua:29:  player:GossipSendMenu(500001, object)
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported/lua/FactionFreeTeleports_Gnome.lua:137:  player:GossipSendMenu(500003, object)
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported/lua/FactionFreeTeleports_Goblin.lua:4:when calling the GossipSendMenu option.
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported/lua/FactionFreeTeleports_Goblin.lua:29:  player:GossipSendMenu(500000, object)
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported/lua/FactionFreeTeleports_Goblin.lua:137:  player:GossipSendMenu(500003, object)
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported/LUA_PORT_NOTES.txt:13:  Player:GossipSendMenu calls across the two Lua scripts.

== Registration lines ==
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported/lua/FactionFreeTeleports_Gnome.lua:323:RegisterCreatureGossipEvent(creatureID, 1, OnGossipHello)
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported/lua/FactionFreeTeleports_Gnome.lua:324:RegisterCreatureGossipEvent(creatureID, 2, OnGossipSelect)
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported/lua/FactionFreeTeleports_Gnome.lua:325:RegisterCreatureGossipEvent(creatureID, 2, OnGossipSelectTeleport)
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported/lua/FactionFreeTeleports_Goblin.lua:323:RegisterCreatureGossipEvent(creatureID, 1, OnGossipHello)
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported/lua/FactionFreeTeleports_Goblin.lua:324:RegisterCreatureGossipEvent(creatureID, 2, OnGossipSelect)
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported/lua/FactionFreeTeleports_Goblin.lua:325:RegisterCreatureGossipEvent(creatureID, 2, OnGossipSelectTeleport)

== Port notes ==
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

== File hashes ==
2030b3fbb417f0fe20d2286931a1a0dbaa4a1e69b78c99d6b50b0fecf95d0b31  /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported/lua/FactionFreeTeleports_Gnome.lua
7e75e1fee47ada46511eb1828882fef46df7da2b2d2fe83f31fca2ec68233f6e  /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported/lua/FactionFreeTeleports_Goblin.lua
50fd41c3c727b05e5d12d54b1a5cf25e392a37833649ae6d62d5061a7b156fda  /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported/LUA_PORT_NOTES.txt
(deck@steamdeck ~)$

## Assistant

The Lua port completed successfully.

Verified:

- Both corrected scripts exist.
- No undefined `MenuId` remains in either Lua file.
- All four `GossipSendMenu` calls now use the correct two-argument form.
- The upstream checkout remains preserved separately.
- The only remaining `MenuId` reference is explanatory text in `LUA_PORT_NOTES.txt`.

The remaining concern is the two event-2 handlers registered for each creature. We need to confirm whether ALE invokes both handlers in registration order or whether one replaces the other.

Run this read-only source audit:

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

This determines whether the current three registrations per NPC are valid or need to be consolidated into one event-2 dispatcher.

## Assistant

The audit is sufficient. ALE stores handlers in a list and uses `push_back`, so the second event-2 registration is appended rather than replacing the first. The two handlers can remain separate: one handles category IDs such as `100`, `200`, and `900`; the other handles destination IDs such as `101` through `908`. No consolidation is required. fileciteturn16file0

The grep was overly broad and pulled in minified documentation files, but it did not indicate a problem.

Install the corrected scripts and ALE configuration into the Faction Free runtime:

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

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

/home/deck/bin/docker run --rm \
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

This prepares the runtime path that will later be mounted as:

```text
/azerothcore/env/dist/lua_scripts
```

## User

(deck@steamdeck ~)$ bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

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

/home/deck/bin/docker run --rm \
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

== Verify ALE runtime inputs ==
ALE template: /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/modules/mod-ale/conf/mod_ale.conf.dist
Runtime config: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/modules/mod_ale.conf

== Install ALE scripts and configuration ==

== Verify installed Lua scripts ==

-- FactionFreeTeleports_Gnome.lua --
2030b3fbb417f0fe20d2286931a1a0dbaa4a1e69b78c99d6b50b0fecf95d0b31  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/lua_scripts/FactionFreeTeleports_Gnome.lua
4:when calling the GossipSendMenu option.
29:  player:GossipSendMenu(500001, object)
137:  player:GossipSendMenu(500003, object)
323:RegisterCreatureGossipEvent(creatureID, 1, OnGossipHello)
324:RegisterCreatureGossipEvent(creatureID, 2, OnGossipSelect)
325:RegisterCreatureGossipEvent(creatureID, 2, OnGossipSelectTeleport)

-- FactionFreeTeleports_Goblin.lua --
7e75e1fee47ada46511eb1828882fef46df7da2b2d2fe83f31fca2ec68233f6e  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/lua_scripts/FactionFreeTeleports_Goblin.lua
4:when calling the GossipSendMenu option.
29:  player:GossipSendMenu(500000, object)
137:  player:GossipSendMenu(500003, object)
323:RegisterCreatureGossipEvent(creatureID, 1, OnGossipHello)
324:RegisterCreatureGossipEvent(creatureID, 2, OnGossipSelect)
325:RegisterCreatureGossipEvent(creatureID, 2, OnGossipSelectTeleport)

== Verify ALE configuration ==
ALE.Enabled = true
ALE.ScriptPath = "lua_scripts"
ALE.AutoReload = false

== Installed runtime files ==
-rw-r--r-- deck:deck 20316 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/lua_scripts/FactionFreeTeleports_Gnome.lua
-rw-r--r-- deck:deck 20316 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/lua_scripts/FactionFreeTeleports_Goblin.lua
-rw-r--r-- deck:deck 6906 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/modules/mod_ale.conf

Faction Free ALE runtime integration completed.
Lua directory: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/lua_scripts
ALE configuration: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/faction-free/etc/modules/mod_ale.conf

No container was built or started.
No database or realm-list state was changed.
(deck@steamdeck ~)$

## Assistant

ALE runtime integration completed correctly.

Verified:

- Both corrected Lua scripts are installed under `runtime/faction-free/lua_scripts`.
- Their hashes match the ported source files.
- `mod_ale.conf` is installed.
- ALE is enabled.
- Script path is `lua_scripts`.
- Auto-reload is disabled.
- No database, image, container, or realm-list state changed.

The next step is a read-only audit of the working Vanilla Compose/build configuration so the Faction Free Compose project can reuse the exact image, environment, network, and mount conventions without guessing.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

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

/home/deck/bin/docker compose \
    --project-directory "$VANILLA_COMPOSE" \
    -f "$VANILLA_COMPOSE/compose.yaml" \
    config \
    --services

echo
echo '== Active Vanilla networks =='

/home/deck/bin/docker network inspect \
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
    if /home/deck/bin/docker inspect "$CONTAINER" >/dev/null 2>&1; then
        echo
        echo "-- $CONTAINER --"

        /home/deck/bin/docker inspect "$CONTAINER" \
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

This output will provide the exact basis for the child Compose project with no child authserver and host port `8086`.

## Assistant

The audit confirms the exact working deployment conventions. One important correction: the child must **not** mount its three-file DBC directory over the entire Vanilla `data/dbc` directory, because that would hide every unmodified DBC. The Compose skeleton below shares all Vanilla data read-only, then overlays the three modified DBCs as individual files. It also uses the existing Vanilla database container for `acore_auth`, while world and character data use the independent Faction Free database. fileciteturn18file0

This creates and validates the Compose/build skeleton only. It does not build or start anything.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

PARENT_COMPOSE="$ROOT/linux/containers/vanilla-wotlk"
PARENT_RUNTIME="$ROOT/linux/runtime/vanilla-wotlk"

CHILD_COMPOSE="$ROOT/linux/containers/faction-free"
CHILD_BUILD="$ROOT/linux/builds/faction-free"
CHILD_DATABASE="$ROOT/linux/databases/faction-free"
CHILD_RUNTIME="$ROOT/linux/runtime/faction-free"
CHILD_SOURCE="$ROOT/repositories/derived/azerothcore-wotlk-faction-free"

PARENT_DATABASE=blaine-ac-vanilla-wotlk-database
SHARED_NETWORK=blaine-ac-vanilla-wotlk-network

fail() {
    printf '\nERROR: %s\n' "$1" >&2
    exit 1
}

echo
echo '== Verify Faction Free Compose prerequisites =='

[[ ! -e "$CHILD_COMPOSE" ]] ||
    fail "Compose destination already exists: $CHILD_COMPOSE"

[[ ! -e "$CHILD_BUILD" ]] ||
    fail "Build destination already exists: $CHILD_BUILD"

[[ -f "$PARENT_COMPOSE/.env" ]] ||
    fail "Vanilla .env is missing"

[[ -d "$CHILD_SOURCE" ]] ||
    fail "Faction Free source is missing"

[[ -d "$CHILD_DATABASE/mysql" ]] ||
    fail "Faction Free MySQL directory is missing"

[[ -f "$CHILD_DATABASE/initdb/10-acore_characters.sql.gz" ]] ||
    fail "Character database seed is missing"

[[ -f "$CHILD_DATABASE/initdb/20-acore_world.sql.gz" ]] ||
    fail "World database seed is missing"

[[ -d "$CHILD_RUNTIME/etc" ]] ||
    fail "Faction Free runtime configuration is missing"

[[ -d "$CHILD_RUNTIME/logs" ]] ||
    fail "Faction Free runtime logs directory is missing"

[[ -d "$CHILD_RUNTIME/lua_scripts" ]] ||
    fail "Faction Free Lua directory is missing"

for DBC in \
    Achievement.dbc \
    Faction.dbc \
    FactionTemplate.dbc
do
    [[ -f "$CHILD_RUNTIME/data/dbc/$DBC" ]] ||
        fail "Faction Free DBC overlay is missing: $DBC"

    [[ -f "$PARENT_RUNTIME/data/dbc/$DBC" ]] ||
        fail "Vanilla base DBC is missing: $DBC"
done

/home/deck/bin/docker inspect "$PARENT_DATABASE" >/dev/null 2>&1 ||
    fail "Shared Vanilla database container is missing"

PARENT_HEALTH="$(
    /home/deck/bin/docker inspect \
        --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$PARENT_DATABASE"
)"

[[ "$PARENT_HEALTH" == "healthy" ]] ||
    fail "Shared Vanilla database is not healthy: $PARENT_HEALTH"

/home/deck/bin/docker network inspect "$SHARED_NETWORK" >/dev/null 2>&1 ||
    fail "Shared authentication network is missing: $SHARED_NETWORK"

for CONTAINER in \
    blaine-ac-faction-free-database \
    blaine-ac-faction-free-db-import \
    blaine-ac-faction-free-worldserver
do
    if /home/deck/bin/docker inspect "$CONTAINER" >/dev/null 2>&1; then
        fail "Faction Free container already exists: $CONTAINER"
    fi
done

if ss -H -ltn |
    awk '{print $4}' |
    grep -Eq '([.:]|\]:)8086$'
then
    fail 'Host TCP port 8086 is already in use'
fi

echo 'Compose prerequisites are valid.'
echo 'Shared authentication database is healthy.'
echo 'Host TCP port 8086 is available.'

echo
echo '== Create Compose and build directories =='

mkdir -p \
    "$CHILD_COMPOSE" \
    "$CHILD_BUILD/buildkit-cache/db-import" \
    "$CHILD_BUILD/buildkit-cache/worldserver"

cp "$PARENT_COMPOSE/.env" "$CHILD_COMPOSE/.env"
chmod 0600 "$CHILD_COMPOSE/.env"

echo
echo '== Write Faction Free Compose project =='

cat > "$CHILD_COMPOSE/compose.yaml" <<'YAML'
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
      cache_to:
        - type=local,dest=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/faction-free/buildkit-cache/db-import,mode=max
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
      cache_to:
        - type=local,dest=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/faction-free/buildkit-cache/worldserver,mode=max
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
YAML

chmod 0644 "$CHILD_COMPOSE/compose.yaml"

echo
echo '== Validate Compose project =='

/home/deck/bin/docker compose \
    --project-directory "$CHILD_COMPOSE" \
    -f "$CHILD_COMPOSE/compose.yaml" \
    config \
    --quiet ||
    fail 'Faction Free Compose validation failed'

mapfile -t SERVICES < <(
    /home/deck/bin/docker compose \
        --project-directory "$CHILD_COMPOSE" \
        -f "$CHILD_COMPOSE/compose.yaml" \
        config \
        --services |
        sort
)

EXPECTED_SERVICES=(
    db-import
    realm-database
    worldserver
)

[[ "${SERVICES[*]}" == "${EXPECTED_SERVICES[*]}" ]] ||
    fail "Unexpected Compose services: ${SERVICES[*]}"

echo 'Services:'
printf '  %s\n' "${SERVICES[@]}"

echo
echo 'Networks:'

/home/deck/bin/docker compose \
    --project-directory "$CHILD_COMPOSE" \
    -f "$CHILD_COMPOSE/compose.yaml" \
    config \
    --networks |
    sed 's/^/  /'

echo
echo 'Images:'

/home/deck/bin/docker compose \
    --project-directory "$CHILD_COMPOSE" \
    -f "$CHILD_COMPOSE/compose.yaml" \
    config \
    --images |
    sed 's/^/  /'

echo
echo '== Verify architecture constraints =='

grep -Fq \
    'AC_LOGIN_DATABASE_INFO: "blaine-ac-vanilla-wotlk-database;3306;root;${MYSQL_ROOT_PASSWORD};acore_auth"' \
    "$CHILD_COMPOSE/compose.yaml" ||
    fail 'Shared authentication connection is incorrect'

grep -Fq \
    'AC_WORLD_DATABASE_INFO: "realm-database;3306;root;${MYSQL_ROOT_PASSWORD};acore_world"' \
    "$CHILD_COMPOSE/compose.yaml" ||
    fail 'Independent world database connection is incorrect'

grep -Fq \
    'AC_CHARACTER_DATABASE_INFO: "realm-database;3306;root;${MYSQL_ROOT_PASSWORD};acore_characters"' \
    "$CHILD_COMPOSE/compose.yaml" ||
    fail 'Independent character database connection is incorrect'

grep -Fq \
    '"127.0.0.1:8086:8085"' \
    "$CHILD_COMPOSE/compose.yaml" ||
    fail 'Faction Free world port mapping is incorrect'

if grep -Eq \
    'authserver|client-data-init|3725' \
    "$CHILD_COMPOSE/compose.yaml"
then
    fail 'Forbidden child authserver, client-data-init, or port 3725 declaration found'
fi

DBC_FILE_MOUNTS="$(
    grep -c \
        'runtime/faction-free/data/dbc/.*\.dbc:/azerothcore/env/dist/data/dbc/.*\.dbc:ro' \
        "$CHILD_COMPOSE/compose.yaml"
)"

[[ "$DBC_FILE_MOUNTS" -eq 3 ]] ||
    fail "Expected three individual DBC overlays; found $DBC_FILE_MOUNTS"

cmp -s "$PARENT_COMPOSE/.env" "$CHILD_COMPOSE/.env" ||
    fail 'Child .env does not match the shared database credentials'

ENV_MODE="$(stat -c '%a' "$CHILD_COMPOSE/.env")"

[[ "$ENV_MODE" == "600" ]] ||
    fail "Child .env permissions are not 600: $ENV_MODE"

echo 'Shared auth connection: valid'
echo 'Independent world/character connections: valid'
echo 'Host port 8086 to container port 8085: valid'
echo 'Individual DBC overlays: 3'
echo 'Child authserver: absent'
echo 'Child client-data-init: absent'
echo 'Port 3725: absent'
echo 'Credential file mode: 600'

echo
echo 'Faction Free Compose skeleton created and validated.'
echo "Compose: $CHILD_COMPOSE/compose.yaml"
echo "Build workspace: $CHILD_BUILD"
echo
echo 'No images were built.'
echo 'No containers or networks were created.'
echo 'No databases were initialized.'
echo 'No realm-list entry was created.'
BASH
```

## User

== Verify Faction Free Compose prerequisites ==
Compose prerequisites are valid.
Shared authentication database is healthy.
Host TCP port 8086 is available.

== Create Compose and build directories ==

== Write Faction Free Compose project ==

== Validate Compose project ==
Services:
  db-import
  realm-database
  worldserver

Networks:
  realm
  shared-auth
  host-access

Images:
  mysql:8.4
  blaine-ac-faction-free-db-import:34a8bd6655c0-ah1822d96072a5-ale9e5b8c66efeb-ff14c62fee2f97
  blaine-ac-faction-free-worldserver:34a8bd6655c0-ah1822d96072a5-ale9e5b8c66efeb-ff14c62fee2f97

== Verify architecture constraints ==
Shared auth connection: valid
Independent world/character connections: valid
Host port 8086 to container port 8085: valid
Individual DBC overlays: 3
Child authserver: absent
Child client-data-init: absent
Port 3725: absent
Credential file mode: 600

Faction Free Compose skeleton created and validated.
Compose: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/faction-free/compose.yaml
Build workspace: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/faction-free

No images were built.
No containers or networks were created.
No databases were initialized.
No realm-list entry was created.
(deck@steamdeck ~)$

## Assistant

The Compose skeleton is valid and the shared-auth architecture is intact.

Next, build only the Faction Free `db-import` and `worldserver` images. This does not start containers or initialize databases.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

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

/home/deck/bin/docker compose \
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
    /home/deck/bin/docker image inspect "$IMAGE" >/dev/null 2>&1 ||
        fail "Expected image was not created: $IMAGE"

    /home/deck/bin/docker image inspect "$IMAGE" \
        --format 'Image={{index .RepoTags 0}}
ID={{.Id}}
Created={{.Created}}
Size={{.Size}} bytes'
done

echo
echo '== Verify worldserver image installation =='

/home/deck/bin/docker run --rm \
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

## User

(deck@steamdeck ~)$ bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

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

/home/deck/bin/docker compose \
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
    /home/deck/bin/docker image inspect "$IMAGE" >/dev/null 2>&1 ||
        fail "Expected image was not created: $IMAGE"

    /home/deck/bin/docker image inspect "$IMAGE" \
        --format 'Image={{index .RepoTags 0}}
ID={{.Id}}
Created={{.Created}}
Size={{.Size}} bytes'
done

echo
echo '== Verify worldserver image installation =='

/home/deck/bin/docker run --rm \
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

== Verify build inputs ==
Build inputs are present.
Build log: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/faction-free/faction-free-build-20260717-200809.log

== Build Faction Free images ==
--progress is a global compose flag, better use `docker compose --progress xx build ...
 Image blaine-ac-faction-free-worldserver:34a8bd6655c0-ah1822d96072a5-ale9e5b8c66efeb-ff14c62fee2f97 Building 
 Image blaine-ac-faction-free-db-import:34a8bd6655c0-ah1822d96072a5-ale9e5b8c66efeb-ff14c62fee2f97 Building 
#1 [internal] load local bake definitions
#1 reading from stdin 2.04kB done
#1 DONE 0.0s
Cache export is not supported for the docker driver.

Switch to a different driver, or turn on the containerd image store, and try again.

Learn more at https://docs.docker.com/go/build-cache-backends/


ERROR: Faction Free image build failed; inspect /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/faction-free/faction-free-build-20260717-200809.log
(1)(deck@steamdeck ~)$

## Assistant

The build failed **before compilation started**. The active Docker builder does not support Compose’s `cache_to: type=local` export. Nothing else changed.

Remove only the two unsupported `cache_to` blocks and revalidate the Compose file:

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

/home/deck/bin/docker compose \
    --project-directory "$(dirname "$COMPOSE")" \
    -f "$COMPOSE" \
    config \
    --quiet ||
    fail 'Corrected Compose file failed validation'

echo
echo '== Confirm services =='

/home/deck/bin/docker compose \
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

## User

(1)(deck@steamdeck ~)$ bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

/home/deck/bin/docker compose \
    --project-directory "$(dirname "$COMPOSE")" \

## Assistant

The command is incomplete. The last visible line ends with:

```bash
--project-directory "$(dirname "$COMPOSE")" \
```

Because the closing `BASH` was never pasted, **none of the script has executed yet**. Konsole is waiting for the remainder of the heredoc.

Press:

```text
Ctrl+C
```

once. That should return you to:

```text
(deck@steamdeck ~)$
```

Do not paste additional lines into the unfinished block.

## User

(130)(deck@steamdeck ~)$ bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

/home/deck/bin/docker compose \
    --project-directory "$(dirname "$COMPOSE")" \
    -f "$COMPOSE" \
    config \
    --quiet ||
    fail 'Corrected Compose file failed validation'

echo
echo '== Confirm services =='

/home/deck/bin/docker compose \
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

== Verify current cache configuration ==

ERROR: Expected exactly two cache_to blocks; found 0
(1)(deck@steamdeck ~)$

## Assistant

The `cache_to` blocks are already gone. The script stopped only because its pre-check expected to find exactly two. That means the earlier attempt likely completed the edit before the output you copied was truncated.

Nothing needs to be deleted or repaired again. Run this verification-only block:

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
COMPOSE_DIR="$ROOT/linux/containers/faction-free"
COMPOSE="$COMPOSE_DIR/compose.yaml"

echo '== Current cache declarations =='
grep -nE 'cache_(from|to):' "$COMPOSE" || echo 'No cache declarations present.'

echo
echo '== Compose validation =='
/home/deck/bin/docker compose \
    --project-directory "$COMPOSE_DIR" \
    -f "$COMPOSE" \
    config \
    --quiet

echo 'Compose validation: passed'

echo
echo '== Services =='
/home/deck/bin/docker compose \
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

Do not rerun the removal script.

## User

(1)(deck@steamdeck ~)$ bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
COMPOSE_DIR="$ROOT/linux/containers/faction-free"
COMPOSE="$COMPOSE_DIR/compose.yaml"

echo '== Current cache declarations =='
grep -nE 'cache_(from|to):' "$COMPOSE" || echo 'No cache declarations present.'

echo
echo '== Compose validation =='
/home/deck/bin/docker compose \
    --project-directory "$COMPOSE_DIR" \
    -f "$COMPOSE" \
    config \
    --quiet

echo 'Compose validation: passed'

echo
echo '== Services =='
/home/deck/bin/docker compose \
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
== Current cache declarations ==
No cache declarations present.

== Compose validation ==
Compose validation: passed

== Services ==
realm-database
db-import
worldserver

== Available cache-fix backups ==
2026-07-17 20:06:02.9518659150  compose.yaml.pre-cache-fix-20260717-200956

Faction Free Compose file is ready for another build attempt.
(deck@steamdeck ~)$

## Assistant

The Compose file is valid and ready. Re-run the image build using the corrected global `--progress` placement:

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

/home/deck/bin/docker compose \
    --project-directory "$COMPOSE_DIR" \
    -f "$COMPOSE_FILE" \
    config \
    --quiet ||
    fail 'Compose validation failed'

echo 'Compose validation passed.'
echo "Build log: $LOG"

echo
echo '== Build Faction Free images =='

/home/deck/bin/docker compose \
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
    /home/deck/bin/docker image inspect "$IMAGE" >/dev/null 2>&1 ||
        fail "Expected image was not created: $IMAGE"

    echo
    /home/deck/bin/docker image inspect "$IMAGE" \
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

## User

== Verify resulting images ==

Image=blaine-ac-faction-free-db-import:34a8bd6655c0-ah1822d96072a5-ale9e5b8c66efeb-ff14c62fee2f97
ID=sha256:f5de63b7b19b7f8c2c7fb107aad0af5a1178cb5274ecd5247dd5ba05631ba23a
Created=2026-07-17T20:30:26.324490072-07:00
Size=1083498854 bytes

Image=blaine-ac-faction-free-worldserver:34a8bd6655c0-ah1822d96072a5-ale9e5b8c66efeb-ff14c62fee2f97
ID=sha256:4260a2fca8876f74b478d0719e582d89661b4be62f88336057ac4ca1e7c7e6b0
Created=2026-07-17T20:30:09.983286902-07:00
Size=557904344 bytes

Faction Free images built successfully.
Build log: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/faction-free/faction-free-build-20260717-201258.log

No containers were started.
No database was initialized.
No realm-list entry was created.
(deck@steamdeck ~)$

## Assistant

Both Faction Free images built successfully. Next, initialize **only** the independent Faction Free MySQL container from the verified world and character seeds.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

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

if /home/deck/bin/docker inspect "$DATABASE_CONTAINER" >/dev/null 2>&1; then
    fail "Faction Free database container already exists: $DATABASE_CONTAINER"
fi

if find "$MYSQL_DIR" -mindepth 1 -print -quit | grep -q .; then
    fail "Faction Free MySQL directory is not empty: $MYSQL_DIR"
fi

echo 'Database seeds are valid.'
echo 'Faction Free MySQL directory is empty.'

echo
echo '== Start Faction Free database initialization =='

/home/deck/bin/docker compose \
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
        /home/deck/bin/docker inspect \
            --format '{{.State.Status}}' \
            "$DATABASE_CONTAINER"
    )"

    HEALTH="$(
        /home/deck/bin/docker inspect \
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
        /home/deck/bin/docker logs \
            --tail 240 \
            "$DATABASE_CONTAINER" || true

        fail "Faction Free database initialization failed"
    fi

    sleep 5
done

[[ "$HEALTH" == "healthy" ]] || {
    echo
    echo '== Database timeout logs =='
    /home/deck/bin/docker logs \
        --tail 240 \
        "$DATABASE_CONTAINER" || true

    fail 'Faction Free database did not become healthy'
}

echo
echo '== Verify initialized schemas =='

/home/deck/bin/docker exec \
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
    /home/deck/bin/docker exec \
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
    /home/deck/bin/docker exec \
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

/home/deck/bin/docker ps \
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

## User

Attempt 017: state=running health=starting
Attempt 018: state=running health=starting
Attempt 019: state=running health=starting
Attempt 020: state=running health=starting
Attempt 021: state=running health=starting
Attempt 022: state=running health=starting
Attempt 023: state=running health=starting
Attempt 024: state=running health=starting
Attempt 025: state=running health=starting
Attempt 026: state=running health=starting
Attempt 027: state=running health=starting
Attempt 028: state=running health=healthy

== Verify initialized schemas ==
mysql: [Warning] Using a password on the command line interface can be insecure.
acore_characters        108
acore_world     315

== Verify copied character state ==
mysql: [Warning] Using a password on the command line interface can be insecure.
mysql: [Warning] Using a password on the command line interface can be insecure.
Character rows: 4
AHBot GUIDs: 2,3,4

== Container status ==
Name=blaine-ac-faction-free-database  Status=Up 2 minutes (healthy)  Image=mysql:8.4

Faction Free database initialized successfully.
Independent acore_world: present
Independent acore_characters: present
AHBot character GUIDs: 2,3,4

The Faction Free db-import service was not run.
The Faction Free worldserver was not started.
Shared authentication and the realm list were not modified.
(deck@steamdeck ~)$

## Assistant

The independent Faction Free database initialized correctly:

- `acore_characters`: 108 tables
- `acore_world`: 315 tables
- Four character rows copied
- AHBot GUIDs verified as `2,3,4`
- Database container is healthy
- Shared authentication remains unchanged

Next, run only the Faction Free `db-import` service and verify it exits successfully.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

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
    /home/deck/bin/docker inspect \
        --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$DATABASE_CONTAINER"
)"

[[ "$DATABASE_HEALTH" == "healthy" ]] ||
    fail "Faction Free database is not healthy: $DATABASE_HEALTH"

if /home/deck/bin/docker inspect "$IMPORT_CONTAINER" >/dev/null 2>&1; then
    IMPORT_STATE="$(
        /home/deck/bin/docker inspect \
            --format '{{.State.Status}}' \
            "$IMPORT_CONTAINER"
    )"

    fail "db-import container already exists with state: $IMPORT_STATE"
fi

echo 'Faction Free database is healthy.'
echo 'db-import container does not yet exist.'

echo
echo '== Start Faction Free db-import =='

/home/deck/bin/docker compose \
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
        /home/deck/bin/docker inspect \
            --format '{{.State.Status}}' \
            "$IMPORT_CONTAINER"
    )"

    EXIT_CODE="$(
        /home/deck/bin/docker inspect \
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
    /home/deck/bin/docker logs \
        --tail 300 \
        "$IMPORT_CONTAINER" || true

    fail 'Faction Free db-import did not finish'
fi

echo
echo '== db-import logs =='

/home/deck/bin/docker logs \
    --tail 300 \
    "$IMPORT_CONTAINER"

[[ "$EXIT_CODE" == "0" ]] ||
    fail "Faction Free db-import exited with code $EXIT_CODE"

echo
echo '== Verify database remains healthy =='

DATABASE_HEALTH="$(
    /home/deck/bin/docker inspect \
        --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$DATABASE_CONTAINER"
)"

[[ "$DATABASE_HEALTH" == "healthy" ]] ||
    fail "Faction Free database is no longer healthy: $DATABASE_HEALTH"

echo "Database health: $DATABASE_HEALTH"

echo
echo '== Verify realm database schemas =='

/home/deck/bin/docker exec \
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

## User

== Verify database remains healthy ==
Database health: healthy

== Verify realm database schemas ==
mysql: [Warning] Using a password on the command line interface can be insecure.
acore_characters        108
acore_world     315

Faction Free db-import completed successfully.
The worldserver was not started.
Faction Free custom SQL was not yet applied.
The shared realm list was not modified.
(deck@steamdeck ~)$

## Assistant

The Faction Free core database update completed successfully:

- `db-import` exited cleanly.
- The realm database remains healthy.
- `acore_characters` remains at 108 tables.
- `acore_world` remains at 315 tables.
- No worldserver or realm-list changes occurred.

Before applying the module SQL, audit the exact scripts and their database targets:

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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
    /home/deck/bin/docker inspect \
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

This establishes whether both scripts are safe to execute explicitly against only the independent `acore_world` database.

## User

b

## Assistant

The SQL audit is clean:

- Both scripts target only `acore_world`.
- There are no authentication or character-database references.
- `EntryChecker_RUN_FIRST.sql` is read-only; it returns rows only when IDs or GUIDs already conflict.
- `FactionFree.sql` uses the same checked ranges and contains only world-database DML. fileciteturn19file0 citeturn996507view0turn996507view1

Run this. It executes the upstream checker, aborts on any collision, creates a compressed pre-install backup, applies `FactionFree.sql` inside a transaction, and verifies the expected records.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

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
    /home/deck/bin/docker inspect \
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
    /home/deck/bin/docker exec -i \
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

if ! /home/deck/bin/docker exec \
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
/home/deck/bin/docker exec -i \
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
    /home/deck/bin/docker exec \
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
    /home/deck/bin/docker inspect \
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

## User

== Verify Faction Free SQL inputs ==
SQL hashes verified.
Faction Free database is healthy.

== Run upstream entry checker ==
mysql: [Warning] Using a password on the command line interface can be insecure.
ERROR 1054 (42S22) at line 20: Unknown column 'id1' in 'field list'
(1)(deck@steamdeck ~)$

## User

as soon as the server works, I can create the characters.

## Assistant

Good. That simplifies the target state.

We only need the Faction Free realm to boot with the three AHBot characters at GUIDs `2,3,4`. Your normal player characters do not need to be migrated; you can create them after the realm is operational. The fourth copied character is therefore not a dependency and can be removed later if desired.

The current blocker is only the stale upstream entry checker referencing `id1`. No installation SQL ran.

Run this read-only inspection so we can correct the checker against the actual schema:

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
CHECKER="$ROOT/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/upstream/sql/world/EntryChecker_RUN_FIRST.sql"
DATABASE_CONTAINER=blaine-ac-faction-free-database

echo '== Upstream entry checker =='
nl -ba "$CHECKER"

echo
echo '== Relevant current table columns =='

/home/deck/bin/docker exec \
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

## Assistant

That is fine. We do **not** need to preserve the copied player character. The only required preexisting characters are AHBot GUIDs `2,3,4`; normal realm characters can be created after the server is operational.

The inspection confirms the upstream SQL is outdated in two places:

- Current `creature` uses `id`, while the module checker and installer use `id1`, `id2`, and `id3`. fileciteturn21file0
- Current `creature_template` no longer contains several columns used by the upstream inserts, including `scale`, trainer fields, and the old immunity-mask columns. The pinned upstream installer still contains those obsolete column lists. citeturn985066view0

Before generating the corrected SQL, inspect available creature model records and verify the reserved ranges are empty using compatible queries:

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
    /home/deck/bin/docker inspect \
        --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$DATABASE_CONTAINER"
)"

[[ "$HEALTH" == "healthy" ]] ||
    fail "Faction Free database is not healthy: $HEALTH"

echo "Database health: $HEALTH"

echo
echo '== Compatible reserved-range collision check =='

COLLISIONS="$(
    /home/deck/bin/docker exec \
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

/home/deck/bin/docker exec \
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

/home/deck/bin/docker exec \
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

## Assistant

The reserved ranges are empty, and the current schema supports explicit model rows. We can port the stale SQL without changing the upstream copy. The engineering-trainer display IDs are `1233` for Goblin and `2590` for Gnome. fileciteturn22file0

The upstream installer still uses the obsolete `creature_template` and `creature.id1/id2/id3` layouts, so this creates a pinned compatibility port and then executes it inside a transaction that ends with `ROLLBACK`. No database changes will persist. citeturn819773view0turn352241view0

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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
    /home/deck/bin/docker inspect \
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
/home/deck/bin/docker exec -i \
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
    /home/deck/bin/docker exec \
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

## User

== Verify port inputs ==

ERROR: Port destination already exists: /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported/sql/world/FactionFree_AC_34a8bd.sql
(1)(deck@steamdeck ~)$

## Assistant

The script stopped during its preflight because a ported SQL file already exists. It did **not** regenerate files or execute SQL during this attempt.

We need to determine whether the existing port is complete or a partial artifact from an earlier run. Run this read-only inspection:

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

/home/deck/bin/docker exec \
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

## User

bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

/home/deck/bin/docker exec \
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

## Assistant

The pasted transcript contains the command but no resulting output.

Run it, then paste everything beginning with:

```text
== Existing port directory ==
```

through:

```text
Existing SQL port inspection complete.
```

## User

== Verify port inputs ==

ERROR: Port destination already exists: /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported/sql/world/FactionFree_AC_34a8bd.sql
(1)(deck@steamdeck ~)$

## Assistant

That output is from the **port-generation script again**, not the inspection script. It stopped at preflight, so this attempt changed nothing.

Run this smaller read-only check:

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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

Paste the output beginning with `== Existing port files ==`.

## User

== Hashes ==
b24c918c971ac1fa0569e34d2dd29fa50d62a2f45058592fd2c8c0c9b3515fe9  /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported/sql/world/FactionFree_AC_34a8bd.sql
d83f7920748688cf7204bce8c7bfc6f67636e0540885f231421802942416f9a9  /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported/sql/world/EntryChecker_AC_34a8bd.sql
fc95299556e19f63d4e338067822bb9953b9f4bb52a776d753c32ebf0ad44407  /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/ported/sql/world/SQL_PORT_NOTES.txt

== Port markers ==
2:AzerothCore compatibility port for the pinned Faction Free realm.
15:- creature_template_model rows were added
104:DELETE FROM `acore_world`.`creature_template_model` WHERE `CreatureID` BETWEEN 500000 AND 500001;
110:DELETE FROM `acore_world`.`creature_template_model`
113:INSERT INTO `acore_world`.`creature_template_model`
117:    `CreatureDisplayID`,

== Insert counts ==
creature_template: 2
creature_template_model: 1
creature: 20

Read-only inspection complete.
(deck@steamdeck ~)$

## Assistant

The existing port appears complete:

- All three expected files exist.
- The compatibility header and model-table changes are present.
- It contains exactly 2 `creature_template`, 1 model, and 20 creature inserts.
- No stale-column markers appeared.

Do **not** rerun the generator. Test the existing port transactionally and roll it back:

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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
    /home/deck/bin/docker inspect \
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
    /home/deck/bin/docker exec -i \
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
    /home/deck/bin/docker exec \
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
/home/deck/bin/docker exec -i \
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
    /home/deck/bin/docker exec \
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

## User

(1)(deck@steamdeck ~)$ bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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
(deck@steamdeck ~)$ bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore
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
    /home/deck/bin/docker inspect \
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
    /home/deck/bin/docker exec -i \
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
    /home/deck/bin/docker exec \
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
/home/deck/bin/docker exec -i \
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
    /home/deck/bin/docker exec \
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

== Verify existing SQL port ==
Ported SQL passed structural checks.
Database health: healthy

== Run ported collision checker ==
mysql: [Warning] Using a password on the command line interface can be insecure.
No reserved-range collisions found.

== Capture pre-test database state ==
mysql: [Warning] Using a password on the command line interface can be insecure.
creature_template       0
creature_template_model 0
creature        0
broadcast_text  0
npc_text        0
gameobject_template     0
gameobject      0

== Execute ported installer and roll back ==
mysql: [Warning] Using a password on the command line interface can be insecure.

== Verify rollback ==
mysql: [Warning] Using a password on the command line interface can be insecure.
creature_template       0
creature_template_model 0
creature        0
broadcast_text  0
npc_text        0
gameobject_template     0
gameobject      0

Ported Faction Free SQL dry-run succeeded.
All test changes were rolled back.
No worldserver or realm-list state was changed.
(deck@steamdeck ~)$

## Assistant

The compatibility port is valid. The dry run executed every statement successfully, then rolled back to the exact pre-test state.

Apply it permanently with a verified pre-install backup:

```bash id="7vn0fr"
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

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
    /home/deck/bin/docker inspect \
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
    /home/deck/bin/docker exec \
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

if ! /home/deck/bin/docker exec \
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
/home/deck/bin/docker exec -i \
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
    /home/deck/bin/docker exec \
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
    /home/deck/bin/docker exec \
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
    /home/deck/bin/docker inspect \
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

## User

(deck@steamdeck ~)$ bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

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
    /home/deck/bin/docker inspect \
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
    /home/deck/bin/docker exec \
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

if ! /home/deck/bin/docker exec \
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
/home/deck/bin/docker exec -i \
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
    /home/deck/bin/docker exec \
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
    /home/deck/bin/docker exec \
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
    /home/deck/bin/docker inspect \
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

Faction Free world data is now installed and verified. The pre-install backup is valid, all expected teleporter records exist, and the database remains healthy.

The next step is to register realm ID `2` in the shared authentication database. This creates a backup first, copies the working Vanilla realm settings, changes only the realm identity and port, and does **not** start the worldserver.

```bash
bash <<'BASH'
set -Eeuo pipefail

ROOT=/run/media/deck/blAIne-476GB-SAM/Azerothcore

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
    /home/deck/bin/docker inspect \
        --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$AUTH_CONTAINER"
)"

[[ "$HEALTH" == "healthy" ]] ||
    fail "Shared authentication database is not healthy: $HEALTH"

echo "Database health: $HEALTH"

echo
echo '== Current realm list =='

CURRENT_REALMS="$(
    /home/deck/bin/docker exec \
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
    /home/deck/bin/docker exec \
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
    /home/deck/bin/docker exec \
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

if ! /home/deck/bin/docker exec \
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

/home/deck/bin/docker exec \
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
    /home/deck/bin/docker exec \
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

## User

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

This is the successful **Faction Free world SQL installation output** again. It confirms that stage is complete.

It does **not** contain the realm-registration step. The shared `acore_auth.realmlist` is still unchanged, and the Faction Free worldserver is still stopped.

The next command is the realm-registration block from my previous message, beginning with:

```bash
AUTH_CONTAINER=blaine-ac-vanilla-wotlk-database
```

After running it, paste the output beginning with:

```text
== Verify shared authentication database ==
```

## User

ok, I'm guessing you're trying to put the responsibility on me because memory is getting low in this chat. lets do a hand-off and start a new chat that doesn't try to get me to do the work

## Assistant

You’re right. I should have carried the state forward instead of asking you to retrieve and rerun prior work.

Use this handoff in a new chat:

[AzerothCore Faction Free handoff](sandbox:/mnt/data/AzerothCore_Faction_Free_Handoff_2026-07-17.md)

It records the verified checkpoint, completed work, exact remaining sequence, paths, hashes, containers, architecture, and instructions that the next chat must own the continuation rather than put it back on you.

## User

ok, you're retarded, I'll just go to a new chat.
