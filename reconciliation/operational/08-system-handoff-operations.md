# System Handoff and Operations — historical reconciliation

- New Markdown `extracted_chats/Azerothcore/System Handoff and Operations_6a5daa28-6878-83e8-819d-16d1fefe158b.md` blob `d49a55d997a53678dc3abfedf9df6342bb30418e`; raw blob `2b8073c686b019800167e029c20a4c8ea6c558c3`.
- Original Markdown `exported_chats/System Handoff and Operations_6a5daa28-6878-83e8-819d-16d1fefe158b.md` blob `18598a5b8aaabb22b555da0f12edaac3a346ce63`; raw blob `69c68690fae1bba0dce737eecec4cc21b0682f88` in original repo.
- 194/194 new and 242/242 old Markdown entries matched raw node text; raw nodes active/total 485/485 new, 485/485 old; 485 shared IDs. Older tool/progress details retained in source.
- 69 new / 69 old fenced blocks; 69 distinct new / 69 distinct old. 0 older-exclusive distinct fenced blocks; 2 blocks withheld conservatively from public derivative. Screenshot binaries not recovered; do not infer visual verification.

## Findings

Worgoblin compile succeeded with constrained concurrency, mandatory SQL staged/imported after isolating recursive optional SQL subtree, pre-install DB backup, 30 DBCs installed, worldserver readiness reached. Client race selection still failed; isolated client patch and executable tests raised archive-opening error. Earlier server success does not establish end-to-end race creation. User requested AI integration governance; a local governance commit was reported, not verified remote. Offline Playerbots and Ollama module downloads were preserved but not applied. ConsolePortLK installed and controller input worked at login; Lua crash deferred. Final file-creation handoff explicitly preserves next Worgoblin priority, all services must be assumed stopped unless user reports otherwise.

## Original repository comparison

Comparison: original governance and module procedures remain S0 and are not proof of runtime. Record exact Worgoblin source/build pins and isolated realm SQL/DBC work with raw handoff. No patch assets, executable bytes, or executable patching instructions reproduced beyond sanitized archival pointers.

## Recovered standalone July 20 handoff

File: AzerothCore-Worgoblin-Handoff-2026-07-20.md. Raw file-creation node `8c55c152-5739-4326-99f3-ed861d62b1c4` contains 7819 characters of exact historical file content. Public derivative redacts local paths, private identifiers and executable-patch lines. Historical file source remains in raw archive.

# AzerothCore Handoff — Worgoblin Priority

**Date:** 2026-07-20  
**Immediate objective:** Make the Worgoblin realm work end-to-end so Goblin and Worgen races appear, can be selected, and can create/log in successfully.

## Operator authority and working rules

- The user’s direct statements about machine and server state are authoritative.
- At the start of the next chat, **do not assume any servers are running** unless the user says they started them.
- Provide **no more than one console command block at a time**.
- Do not reprint commands already available in the current chat; refer to them when appropriate.
- Commands must use clear `BEGIN` / `END` output markers.
- Do not end pasted shell blocks with a top-level `exit`; that can close Konsole.
- Avoid large terminal dumps. Send detailed output to files and print compact summaries.
- Do not alter multiple subsystems in one command.
- Do not touch **Ultimate** while Worgoblin and ARAC are independently developed.
- Do not argue that this is “only a client problem.” The user’s operational goal is a working Worgoblin server/realm experience.

## Project architecture

Project root:

`[local-project-path]`

Realms:

1. Vanilla WotLK — ID 1 — port 8085  
2. Faction Free — ID 2 — port 8086  
3. Wargoblin/Worgoblin — ID 3 — port 8087  
4. ARAC — ID 4 — port 8088  
5. Ultimate — ID 5 — port 8089  

Vanilla remains the shared authserver.

Worgoblin filesystem naming uses `wargoblin` even though the mod/project is commonly called Worgoblin.

## Worgoblin source and build state

Derived source:

`[local-project-path]`

Upstream module intake:

`[local-project-path]`

Pinned module commit:

`818ab38c0b2d99f3c6faf634f21d1e8c6c9dee1a`

Module staged at:

`modules/mod-worgoblin`

Compile succeeded with constrained `-j 2`.

Promoted images:

- `blaine-ac-wargoblin-db-import:34a8bd6655c0-ah1822d96072a5-wg818ab38c0b2d`
- `blaine-ac-wargoblin-worldserver:34a8bd6655c0-ah1822d96072a5-wg818ab38c0b2d`

Compose file:

`[local-project-path]`

## Database and server-runtime state

A dangerous recursive SQL subtree was removed from automatic updater reach and preserved at:

`[local-project-path]`

Only the mandatory Worgoblin SQL was automatically exposed.

Mandatory SQL was imported successfully. Verified results included:

- updater marker present;
- 5 creature templates;
- Rocket Barrage script present;
- quest 12742 race mask = 1;
- quest 12748 race mask = 2;
- skill 46 contains both new race bits.

Pre-install world DB backup:

`[local-project-path]`

SHA-256:

`b6b61c4ff1f37c6aae6a0da3f3d2002c58b3bdea7133a2ea30d5dd9a8c7488ca`

Thirty Worgoblin DBCs were installed into the isolated runtime:

`[local-project-path]`

Runtime DBC total after install: 246.

The isolated Worgoblin worldserver previously reached:

`WORLD: World Initialized In 0 Minutes 12 Seconds`

and:

`worldserver-daemon ready`

This proves the image and runtime can start, but does **not** prove the complete race-selection workflow works.

## Client state and current failure

Clean shared ChromieCraft client:

`[local-project-path]`

Isolated Worgoblin client:

`[local-project-path]`

The Worgoblin patch was copied as an unpacked directory:

`[local-project-path]`

It contains the expected top-level content such as:

- `DBFilesClient`
- `Interface`
- `Character`

The clean original executable was preserved as:

`[local-project-path]`

Clean executable SHA-256:

`aa63a5750d60ef16746c686b3d5e26876d98953eab08b1c026cd0faf78e88cb8`

Official patcher preserved at:

`[local-project-path]`

The user ran the patcher and its UI reported success.

When the realm/client were tested, Goblin and Worgen still did not appear.

A visible patch-load test then modified:

`Data/patch-A.MPQ/Interface/GlueXML/GlueStrings.lua`

to set the login label to:

`WORGOBLIN PATCH ACTIVE`

That test did **not** reach the login screen. The client displayed:

`Failed to open archive interface.MPQ.`

A read-only comparison showed neither the clean source client nor the isolated Worgoblin client contains an `interface.MPQ` file. Both contain the normal root MPQs:

- `common.MPQ`
- `common-2.MPQ`
- `expansion.MPQ`
- `lichking.MPQ`
- `patch.MPQ`
- `patch-2.MPQ`
- `patch-3.MPQ`
- `Patch-F.MPQ`

The isolated client’s current `Wow.exe` size is:

`7,704,216 bytes`

[private or executable-patch detail withheld]

## Recommended next action

Do **not** begin with another broad audit.

Start with one compact, read-only command that compares:

1. SHA-256 and byte size of current `Wow.exe`;
2. SHA-256 and byte size of `Wow.exe.clean-3.3.5.12340`;
[private or executable-patch detail withheld]
4. patcher log or backup artifacts in the isolated client directory;
5. whether the visible `GlueStrings.lua` test modification is still present.

The goal is to decide between:

- current `Wow.exe` was patched incorrectly/corrupted;
- the loose `patch-A.MPQ` directory is not accepted by this client under Proton;
- the patch must be packed into a real MPQ archive;
- the Worgoblin patch contents are incomplete or incompatible with the pinned server/module version.

After that determination, make one reversible correction and test the isolated client. Only then start the minimum required services: shared Vanilla database/authserver plus Worgoblin database/worldserver.

## Important side work completed but not priority

### AI governance

Governance commit created:

`5edf4d5a65c6f07c10eb0e12ede0c3dd3f7d1fa0`

Message:

`governance: establish AI integration policy`

Governance repo is clean and one commit ahead of `origin/main`. It is ready to push later.

### ConsolePort

ConsolePortLK 1.4.0 was installed into the shared AddOns set and Steam Input was successfully configured for the DualSense using:

`Keyboard (WASD) and Mouse`

The controller worked at the WoW login screen.

ConsolePort itself then threw a Lua crash:

`ConsolePort\Cursors\Interface.lua line 484: attempt to index a nil value`

This is deferred. Do not let it distract from Worgoblin.

### Playerbots and AI downloads

Offline Playerbots repositories and bundles are preserved under:

`[local-project-path]`

`mod-ollama-chat` is preserved under:

`[local-project-path]`

No Playerbots or Ollama integration has been applied to a realm.

## Success criterion

The task is complete only when:

1. the Worgoblin client launches normally;
2. Goblin and Worgen appear in character creation;
3. a character can be created;
4. the character can enter the Worgoblin realm;
5. the result is reproducible through the governed launcher/control workflow.


## Recovered fenced artifacts, ordered

### new message 3, block 1

Raw node: `ec4dec64-4b02-4830-a073-1c28e22dd2c1`. Local paths withheld where present.

```bash
{
  echo "================================================================"
  echo "BEGIN RESOURCE-RECOVERY OUTPUT"
  echo "================================================================"
  echo
  date
  uptime
  echo
  free -h
  echo
  echo "== Swap devices =="
  swapon --show
  echo
  echo "== Five-second paging check =="
  echo "si/so should remain at or near zero"
  vmstat 1 5
  echo
  echo "================================================================"
  echo "END RESOURCE-RECOVERY OUTPUT"
  echo "================================================================"
}
```

### new message 5, block 1

Raw node: `1ec18874-e38a-40a3-994c-ba155d1c924b`. Local paths withheld where present.

```bash
{
  ROOT="[local-project-path]"
  SRC="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin"
  AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
  BUILD_DOCKERFILE="$AUDIT/Dockerfile.worgoblin-compile-j2"
  LOG="$AUDIT/worgoblin-compile-$(date +%Y%m%d-%H%M%S).log"
  TAG="blaine-ac-wargoblin-worldserver:worgoblin-compile-test"

  echo "================================================================"
  echo "BEGIN WORGOBLIN COMPILE OUTPUT"
  echo "================================================================"

  mkdir -p "$AUDIT"

  python3 - "$SRC/apps/docker/Dockerfile" "$BUILD_DOCKERFILE" <<'PY'
from pathlib import Path
import sys

source = Path(sys.argv[1])
destination = Path(sys.argv[2])

text = source.read_text()
original = "-j $(($(nproc) + 1))"
limited = "-j 2"

count = text.count(original)
if count != 1:
    raise SystemExit(
        f"ABORTED: expected exactly one Docker compile-parallelism expression; found {count}"
    )

destination.write_text(text.replace(original, limited))
PY

  if [ $? -ne 0 ]; then
    echo
    echo "RESULT: ABORTED before build"
    echo "The source Dockerfile was not modified."
    echo "================================================================"
    echo "END WORGOBLIN COMPILE OUTPUT"
    echo "================================================================"
    exit 1
  fi

  echo "Build target: worldserver"
  echo "Compile jobs: 2"
  echo "Test image: $TAG"
  echo "Detailed log: $LOG"
  echo

  [local-home-path] buildx build \
    --builder blaine-ac-baseline-builder \
    --progress=plain \
    --load \
    --target worldserver \
    --file "$BUILD_DOCKERFILE" \
    --tag "$TAG" \
    "$SRC" >"$LOG" 2>&1

  RESULT=$?

  if [ "$RESULT" -eq 0 ]; then
    echo "RESULT: WORGOBLIN COMPILE SUCCEEDED"
    [local-home-path] image inspect "$TAG" \
      --format='Image ID: {{.Id}}{{println}}Created: {{.Created}}{{println}}Size: {{.Size}} bytes'
  else
    echo "RESULT: WORGOBLIN COMPILE FAILED — exit code $RESULT"
    echo
    echo "== Final build-log section =="
    tail -n 100 "$LOG"
  fi

  echo
  echo "================================================================"
  echo "END WORGOBLIN COMPILE OUTPUT"
  echo "================================================================"

  exit "$RESULT"
}
```

### new message 7, block 1

Raw node: `53b64a67-5605-4471-84a8-7c5e60cc5ef0`. Local paths withheld where present.

```bash
{
  LOG="[local-project-path]"

  echo "================================================================"
  echo "BEGIN WORGOBLIN BUILD-PROGRESS OUTPUT"
  echo "================================================================"
  echo

  echo "== Build process =="
  pgrep -af 'docker buildx build|buildctl|buildkitd' || echo "No matching host build process found."

  echo
  echo "== BuildKit activity =="
  [local-home-path] top buildx_buildkit_blaine-ac-baseline-builder0 \
    -eo pid,etime,pcpu,pmem,stat,args 2>/dev/null | tail -n 20 \
    || echo "BuildKit container is unavailable."

  echo
  echo "== Log status =="
  if [ -f "$LOG" ]; then
    stat --printf='Size: %s bytes\nLast modified: %y\n' "$LOG"
    echo
    echo "== Final 30 log lines =="
    tail -n 30 "$LOG"
  else
    echo "Log file does not exist."
  fi

  echo
  echo "================================================================"
  echo "END WORGOBLIN BUILD-PROGRESS OUTPUT"
  echo "================================================================"
}
```

### new message 13, block 1

Raw node: `661b64a2-a391-4a2a-818a-5917663f68ee`. Local paths withheld where present.

```bash
{
  echo "================================================================"
  echo "BEGIN WORGOBLIN BUILD-STATE OUTPUT"
  echo "================================================================"
  echo

  echo "== Shell jobs =="
  jobs -l 2>&1 || true

  echo
  echo "== Build client processes =="
  ps -o pid,ppid,pgid,sid,stat,etime,pcpu,pmem,wchan:24,args \
    -p 128003,128052 2>/dev/null \
    || echo "The recorded build client processes no longer exist."

  echo
  echo "== Test image status =="
  [local-home-path] image inspect \
    blaine-ac-wargoblin-worldserver:worgoblin-compile-test \
    --format='IMAGE EXISTS: {{.Id}} | Created: {{.Created}} | Size: {{.Size}} bytes' \
    2>/dev/null \
    || echo "IMAGE NOT YET AVAILABLE"

  echo
  echo "================================================================"
  echo "END WORGOBLIN BUILD-STATE OUTPUT"
  echo "================================================================"
}
```

### new message 15, block 1

Raw node: `133d9e05-d5b0-4409-8a15-852094f91eca`. Local paths withheld where present.

```bash
{
  ROOT="[local-project-path]"
  MOD="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin"
  LOG="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/worgoblin-compile-20260719-220356.log"
  IMAGE="blaine-ac-wargoblin-worldserver:worgoblin-compile-test"

  echo "================================================================"
  echo "BEGIN WORGOBLIN IMAGE-AUDIT OUTPUT"
  echo "================================================================"
  echo

  echo "== Image identity =="
  [local-home-path] image inspect "$IMAGE" \
    --format='ID: {{.Id}}{{println}}Created: {{.Created}}{{println}}Size: {{.Size}} bytes'

  echo
  echo "== Module include.sh =="
  sed -n '1,160p' "$MOD/include.sh"

  echo
  echo "== SQL files staged in source =="
  find "$MOD/data/sql" -type f -name '*.sql' -print | sort

  echo
  echo "== Build-log references to Worgoblin SQL/configuration =="
  grep -inE 'worgoblin|db-world|custom.*sql|sql.*custom' "$LOG" \
    | tail -n 80 \
    || echo "No matching build-log lines found."

  echo
  echo "== Worgoblin-related files packaged in test image =="
  [local-home-path] run --rm --entrypoint /bin/sh "$IMAGE" -lc '
    find /azerothcore -type f \
      \( -iname "*worgoblin*" -o -path "*/sql/*worgoblin*" \) \
      -print 2>/dev/null | sort

    echo
    echo "Packaged SQL file count:"
    find /azerothcore -type f -name "*.sql" -print 2>/dev/null | wc -l

    echo
    echo "Installed Worgoblin configuration:"
    for file in \
      /azerothcore/env/ref/etc/modules/mod_worgoblin.conf.dist \
      /azerothcore/env/dist/etc/modules/mod_worgoblin.conf.dist
    do
      if [ -f "$file" ]; then
        echo "--- $file"
        sed -n "1,100p" "$file"
      fi
    done
  '

  echo
  echo "================================================================"
  echo "END WORGOBLIN IMAGE-AUDIT OUTPUT"
  echo "================================================================"
}
```

### new message 17, block 1

Raw node: `195ddb85-6b5c-49e9-9b37-05b4f3b7f989`. Local paths withheld where present.

```bash
{
  ROOT="[local-project-path]"
  SRC="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin"
  MOD="$SRC/modules/mod-worgoblin"
  COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
  AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
  REPORT="$AUDIT/worgoblin-sql-wiring-audit-$(date +%Y%m%d-%H%M%S).txt"

  mkdir -p "$AUDIT"

  python3 - "$SRC" "$MOD" "$COMPOSE" >"$REPORT" <<'PY'
from pathlib import Path
import sys
import re

src = Path(sys.argv[1])
mod = Path(sys.argv[2])
compose = Path(sys.argv[3])

def section(title):
    print()
    print(f"== {title} ==")

def contextual_lines(path, patterns, radius=2, limit=160):
    if not path.is_file():
        print(f"MISSING: {path}")
        return

    lines = path.read_text(errors="replace").splitlines()
    selected = set()

    for index, line in enumerate(lines):
        if any(re.search(pattern, line, re.I) for pattern in patterns):
            for pos in range(max(0, index-radius), min(len(lines), index+radius+1)):
                selected.add(pos)

    for count, pos in enumerate(sorted(selected)):
        if count >= limit:
            print(f"... output limited after {limit} lines ...")
            break
        print(f"{pos+1:5}: {lines[pos]}")

section("Module include.sh")
include = mod / "include.sh"
if include.exists():
    data = include.read_bytes()
    print(f"Path: {include}")
    print(f"Size: {len(data)} bytes")
    print(f"Content representation: {data!r}")
else:
    print("MISSING")

section("Module SQL README guidance")
contextual_lines(
    mod / "data/sql/README.md",
    [r"install", r"world", r"workflow", r"supplement", r"optional", r"database", r"sql"],
    radius=2,
    limit=140,
)

section("Root module README SQL guidance")
contextual_lines(
    mod / "README.md",
    [r"install", r"sql", r"database", r"workflow", r"patch"],
    radius=2,
    limit=140,
)

section("Staged SQL classification")
sql_files = sorted((mod / "data/sql").rglob("*.sql"))
groups = {}
for path in sql_files:
    relative = path.relative_to(mod / "data/sql")
    group = relative.parts[0] if len(relative.parts) > 1 else "(root)"
    groups.setdefault(group, []).append(relative)

print(f"Total SQL files: {len(sql_files)}")
for group, paths in sorted(groups.items()):
    print(f"{group}: {len(paths)}")
    for path in paths:
        print(f"  {path}")

section("Main worgoblin.sql statement profile")
main_sql = mod / "data/sql/db-world/worgoblin.sql"
if main_sql.is_file():
    text = main_sql.read_text(errors="replace")
    print(f"Path: {main_sql}")
    print(f"Size: {main_sql.stat().st_size} bytes")
    print(f"Lines: {len(text.splitlines())}")
    for keyword in (
        "CREATE", "ALTER", "DROP", "TRUNCATE",
        "INSERT", "REPLACE", "UPDATE", "DELETE"
    ):
        count = len(re.findall(rf"(?im)^\s*{keyword}\b", text))
        print(f"{keyword}: {count}")
else:
    print("MISSING")

section("Worgoblin compose db-import and image wiring")
contextual_lines(
    compose,
    [
        r"db-import",
        r"image:",
        r"build:",
        r"dockerfile",
        r"target:",
        r"volume",
        r"AC_UPDATES_ENABLE_DATABASES",
        r"worldserver",
        r"database",
    ],
    radius=3,
    limit=220,
)

section("Dockerfile database and SQL-related wiring")
contextual_lines(
    src / "apps/docker/Dockerfile",
    [
        r"FROM .* AS ",
        r"db-import",
        r"database",
        r"\bsql\b",
        r"COPY .*source",
        r"COPY .*dist",
        r"worldserver",
    ],
    radius=3,
    limit=220,
)

section("Core references to module SQL discovery")
search_roots = [
    src / "apps",
    src / "cmake",
    src / "src/server/database",
]

needles = re.compile(
    r"include\.sh|data/sql/db-(?:world|auth|characters)|"
    r"AC_UPDATES_ENABLE_DATABASES|db-import|module.*sql|sql.*module",
    re.I,
)

matches = []
for root in search_roots:
    if not root.exists():
        continue
    for path in root.rglob("*"):
        if not path.is_file() or path.stat().st_size > 2_000_000:
            continue
        try:
            lines = path.read_text(errors="replace").splitlines()
        except Exception:
            continue
        for number, line in enumerate(lines, 1):
            if needles.search(line):
                matches.append((path.relative_to(src), number, line))

for path, number, line in matches[:220]:
    print(f"{path}:{number}: {line}")

if len(matches) > 220:
    print(f"... {len(matches) - 220} additional matches omitted ...")

if not matches:
    print("No matching core references found.")
PY

  RESULT=$?

  echo "================================================================"
  echo "BEGIN WORGOBLIN SQL-WIRING AUDIT OUTPUT"
  echo "================================================================"

  if [ "$RESULT" -ne 0 ]; then
    echo "RESULT: AUDIT FAILED — exit code $RESULT"
    tail -n 80 "$REPORT" 2>/dev/null || true
  else
    echo "Report: $REPORT"
    echo
    cat "$REPORT"
  fi

  echo
  echo "================================================================"
  echo "END WORGOBLIN SQL-WIRING AUDIT OUTPUT"
  echo "================================================================"

  exit "$RESULT"
}
```

### new message 19, block 1

Raw node: `e465d699-f64b-4c9b-ae83-41eeb45c130b`. Local paths withheld where present.

```bash
{
  AUDIT="[local-project-path]"
  REPORT="$(find "$AUDIT" -maxdepth 1 -type f -name 'worgoblin-sql-wiring-audit-*.txt' \
    -printf '%T@ %p\n' 2>/dev/null | sort -nr | head -n 1 | cut -d' ' -f2-)"

  echo "================================================================"
  echo "BEGIN SQL-AUDIT RECOVERY OUTPUT"
  echo "================================================================"

  if [ -z "$REPORT" ] || [ ! -f "$REPORT" ]; then
    echo "No SQL-wiring audit report was created."
  else
    echo "Report: $REPORT"
    stat --printf='Size: %s bytes\nModified: %y\n' "$REPORT"

    echo
    echo "== Report sections =="
    grep -E '^== .* ==$' "$REPORT" | head -n 30

    echo
    echo "== Final 20 lines =="
    tail -n 20 "$REPORT"
  fi

  echo
  echo "================================================================"
  echo "END SQL-AUDIT RECOVERY OUTPUT"
  echo "================================================================"
}
```

### new message 21, block 1

Raw node: `11491416-7291-44b6-978c-efe7fccea327`. Local paths withheld where present.

```bash
{
  ROOT="[local-project-path]"
  SRC="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin"
  MOD="$SRC/modules/mod-worgoblin"
  COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"

  python3 - "$SRC" "$MOD" "$COMPOSE" <<'PY'
from pathlib import Path
import re
import sys

src = Path(sys.argv[1])
mod = Path(sys.argv[2])
compose = Path(sys.argv[3])

def heading(title):
    print()
    print(f"== {title} ==")

def numbered_range(path, start, end):
    if not path.is_file():
        print(f"MISSING: {path}")
        return
    lines = path.read_text(errors="replace").splitlines()
    for number in range(start, min(end, len(lines)) + 1):
        print(f"{number:4}: {lines[number - 1]}")

print("================================================================")
print("BEGIN WORGOBLIN SQL-BEHAVIOR OUTPUT")
print("================================================================")

heading("AzerothCore module SQL discovery logic")
numbered_range(
    src / "src/server/database/Updater/UpdateFetcher.cpp",
    145,
    205,
)

heading("Docker db-import target")
numbered_range(
    src / "apps/docker/Dockerfile",
    190,
    218,
)

heading("Worgoblin compose db-import service")
if not compose.is_file():
    print(f"MISSING: {compose}")
else:
    lines = compose.read_text(errors="replace").splitlines()
    start = None
    indent = None

    for index, line in enumerate(lines):
        match = re.match(r"^(\s*)db-import:\s*$", line)
        if match:
            start = index
            indent = len(match.group(1))
            break

    if start is None:
        print("db-import service not found.")
    else:
        shown = 0
        for index in range(start, len(lines)):
            line = lines[index]

            if index > start:
                match = re.match(r"^(\s*)([A-Za-z0-9_.-]+):\s*$", line)
                if match and len(match.group(1)) == indent:
                    break

            print(f"{index + 1:4}: {line}")
            shown += 1

            if shown >= 70:
                print("... service output limited to 70 lines ...")
                break

heading("Module SQL README")
readme = mod / "data/sql/README.md"
if readme.is_file():
    for number, line in enumerate(
        readme.read_text(errors="replace").splitlines()[:100],
        1,
    ):
        print(f"{number:4}: {line}")
else:
    print("MISSING")

heading("Workflow SQL classification")
workflow = mod / "data/sql/db-world/workflow"
files = sorted(workflow.glob("*.sql")) if workflow.is_dir() else []

print(f"Workflow SQL files: {len(files)}")

statement_pattern = re.compile(
    r"^\s*(CREATE|ALTER|DROP|TRUNCATE|INSERT|REPLACE|UPDATE|DELETE)\b",
    re.I,
)

for path in files:
    text = path.read_text(errors="replace")
    statements = []

    for line in text.splitlines():
        stripped = line.strip()

        if not stripped or stripped.startswith(("--", "#", "/*", "*")):
            continue

        if statement_pattern.match(line):
            statements.append(stripped[:150])

        if len(statements) == 2:
            break

    description = " | ".join(statements) if statements else "No leading SQL statement found"
    print(f"{path.name}: {path.stat().st_size} bytes :: {description}")

heading("Main required SQL profile")
main = mod / "data/sql/db-world/worgoblin.sql"

if not main.is_file():
    print("MISSING")
else:
    text = main.read_text(errors="replace")
    print(f"Size: {main.stat().st_size} bytes")
    print(f"Lines: {len(text.splitlines())}")

    for keyword in (
        "CREATE",
        "ALTER",
        "DROP",
        "TRUNCATE",
        "INSERT",
        "REPLACE",
        "UPDATE",
        "DELETE",
    ):
        count = len(re.findall(rf"(?im)^\s*{keyword}\b", text))
        print(f"{keyword}: {count}")

print()
print("================================================================")
print("END WORGOBLIN SQL-BEHAVIOR OUTPUT")
print("================================================================")
PY
}
```

### new message 23, block 1

Raw node: `226da7ca-eed9-4157-928e-2e07e8b7014b`. Local paths withheld where present.

```bash
{
  SRC="[local-project-path]"
  UPDATER="$SRC/src/server/database/Updater"

  echo "================================================================"
  echo "BEGIN SQL-RECURSION INSPECTION OUTPUT"
  echo "================================================================"

  python3 - "$UPDATER" <<'PY'
from pathlib import Path
import re
import sys

root = Path(sys.argv[1])
patterns = re.compile(
    r"recursive_directory_iterator|directory_iterator|"
    r"\.sql|extension\(|ReceiveIncludedDirectories|"
    r"GetFile|UpdateFetcher|Apply|updates_include",
    re.I,
)

selected = []

for path in sorted(root.glob("*")):
    if not path.is_file() or path.suffix not in {".cpp", ".h"}:
        continue

    lines = path.read_text(errors="replace").splitlines()
    indexes = set()

    for i, line in enumerate(lines):
        if patterns.search(line):
            indexes.update(range(max(0, i - 4), min(len(lines), i + 5)))

    if indexes:
        selected.append((path, lines, sorted(indexes)))

printed = 0
limit = 180

for path, lines, indexes in selected:
    print()
    print(f"== {path.name} ==")

    previous = None
    for i in indexes:
        if printed >= limit:
            print("... output limited to 180 source lines ...")
            raise SystemExit(0)

        if previous is not None and i > previous + 1:
            print("     ...")

        print(f"{i + 1:5}: {lines[i]}")
        printed += 1
        previous = i

if printed == 0:
    print("No matching updater logic found.")
PY

  echo
  echo "================================================================"
  echo "END SQL-RECURSION INSPECTION OUTPUT"
  echo "================================================================"
}
```

### new message 25, block 1

Raw node: `99dfe31a-1cad-4f9c-938e-07c57653d920`. Local paths withheld where present.

```bash
{
  FILE="[local-project-path]"

  echo "================================================================"
  echo "BEGIN UPDATEFETCHER TRAVERSAL OUTPUT"
  echo "================================================================"

  python3 - "$FILE" <<'PY'
from pathlib import Path
import re
import sys

path = Path(sys.argv[1])
lines = path.read_text(errors="replace").splitlines()

pattern = re.compile(
    r"recursive_directory_iterator|directory_iterator|"
    r"GetFile|UpdateFile|ReceiveIncludedDirectories|"
    r"extension\(\)|is_regular_file|\.sql",
    re.I,
)

indexes = set()

for i, line in enumerate(lines):
    if pattern.search(line):
        indexes.update(range(max(0, i - 7), min(len(lines), i + 8)))

previous = None
printed = 0

for i in sorted(indexes):
    if printed >= 140:
        print("... output limited to 140 lines ...")
        break

    if previous is not None and i > previous + 1:
        print("     ...")

    print(f"{i + 1:5}: {lines[i]}")
    previous = i
    printed += 1

if printed == 0:
    print("No traversal-related code found.")

PY

  echo
  echo "================================================================"
  echo "END UPDATEFETCHER TRAVERSAL OUTPUT"
  echo "================================================================"
}
```

### new message 27, block 1

Raw node: `31a03915-2980-4461-9751-9925c146376b`. Local paths withheld where present.

```bash
{
  ROOT="[local-project-path]"
  MOD="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin"
  SOURCE="$MOD/data/sql/db-world/workflow"
  QUARANTINE="$ROOT/private/intake/20260719/mods/worgoblin/upstream/workflow-sql-preserved"
  MANIFEST="$QUARANTINE/SHA256SUMS"

  echo "================================================================"
  echo "BEGIN WORGOBLIN WORKFLOW-SQL CORRECTION OUTPUT"
  echo "================================================================"

  if [ ! -d "$SOURCE" ]; then
    echo "RESULT: ABORTED"
    echo "Source workflow directory does not exist:"
    echo "$SOURCE"
    echo "================================================================"
    echo "END WORGOBLIN WORKFLOW-SQL CORRECTION OUTPUT"
    echo "================================================================"
    exit 1
  fi

  if [ -e "$QUARANTINE" ]; then
    echo "RESULT: ABORTED"
    echo "Preservation destination already exists:"
    echo "$QUARANTINE"
    echo "No files were moved."
    echo "================================================================"
    echo "END WORGOBLIN WORKFLOW-SQL CORRECTION OUTPUT"
    echo "================================================================"
    exit 1
  fi

  mkdir -p "$(dirname "$QUARANTINE")" &&
  mv "$SOURCE" "$QUARANTINE" &&
  find "$QUARANTINE" -maxdepth 1 -type f -name '*.sql' -print0 \
    | sort -z \
    | xargs -0 sha256sum > "$MANIFEST"

  RESULT=$?

  if [ "$RESULT" -ne 0 ]; then
    echo "RESULT: CORRECTION FAILED — exit code $RESULT"
  else
    echo "RESULT: WORKFLOW SQL REMOVED FROM AUTO-UPDATE PATH"
    echo
    echo "Preserved at:"
    echo "$QUARANTINE"
    echo
    echo "Preserved SQL files:"
    find "$QUARANTINE" -maxdepth 1 -type f -name '*.sql' | wc -l
    echo
    echo "Automatic db-world SQL now present:"
    find "$MOD/data/sql/db-world" -maxdepth 1 -type f -name '*.sql' \
      -printf '%f\n' | sort
    echo
    echo "Supplementary SQL remains manual:"
    find "$MOD/data/sql/supplementary" -maxdepth 1 -type f -name '*.sql' \
      -printf '%f\n' | sort
  fi

  echo
  echo "================================================================"
  echo "END WORGOBLIN WORKFLOW-SQL CORRECTION OUTPUT"
  echo "================================================================"

  exit "$RESULT"
}
```

### new message 29, block 1

Raw node: `50fc21ae-6128-4637-a342-c02b0874e86b`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
MOD="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin"
SRC="$MOD/data/sql/db-world/workflow"
DST="$ROOT/private/intake/20260719/mods/worgoblin/upstream/workflow-sql-preserved"

echo "================================================================"
echo "BEGIN WORKFLOW-SQL STATE OUTPUT"
echo "================================================================"

[ -d "$SRC" ] && echo "SOURCE: PRESENT" || echo "SOURCE: ABSENT"
[ -d "$DST" ] && echo "PRESERVED COPY: PRESENT" || echo "PRESERVED COPY: ABSENT"

echo
echo "db-world contents:"
ls -1 "$MOD/data/sql/db-world" 2>/dev/null

echo "================================================================"
echo "END WORKFLOW-SQL STATE OUTPUT"
echo "================================================================"
```

### new message 31, block 1

Raw node: `63b6bdc5-bd4c-47d4-8c57-520e2a1b8965`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
SRC="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
DOCKERFILE="$AUDIT/Dockerfile.worgoblin-compile-j2"
LOG="$AUDIT/worgoblin-db-import-build-$(date +%Y%m%d-%H%M%S).log"
IMAGE="blaine-ac-wargoblin-db-import:worgoblin-test"

echo "================================================================"
echo "BEGIN WORGOBLIN DB-IMPORT BUILD OUTPUT"
echo "================================================================"

if [ ! -f "$DOCKERFILE" ]; then
  echo "RESULT: ABORTED — constrained Dockerfile is missing"
  echo "================================================================"
  echo "END WORGOBLIN DB-IMPORT BUILD OUTPUT"
  echo "================================================================"
  exit 1
fi

echo "Building image only; no SQL will be executed."
echo "Detailed log: $LOG"

[local-home-path] buildx build \
  --builder blaine-ac-baseline-builder \
  --progress=plain \
  --load \
  --target db-import \
  --file "$DOCKERFILE" \
  --tag "$IMAGE" \
  "$SRC" >"$LOG" 2>&1 &

BUILD_PID=$!

while kill -0 "$BUILD_PID" 2>/dev/null; do
  sleep 30
  printf 'Still building: %s | log: %s bytes\n' \
    "$(date +%H:%M:%S)" \
    "$(stat -c '%s' "$LOG" 2>/dev/null || echo 0)"
done

wait "$BUILD_PID"
RESULT=$?

if [ "$RESULT" -eq 0 ]; then
  echo "RESULT: DB-IMPORT IMAGE BUILD SUCCEEDED"
  [local-home-path] image inspect "$IMAGE" \
    --format='Image ID: {{.Id}}{{println}}Created: {{.Created}}{{println}}Size: {{.Size}} bytes'
else
  echo "RESULT: DB-IMPORT IMAGE BUILD FAILED — exit code $RESULT"
  echo
  echo "== Final 40 log lines =="
  tail -n 40 "$LOG"
fi

echo "================================================================"
echo "END WORGOBLIN DB-IMPORT BUILD OUTPUT"
echo "================================================================"

exit "$RESULT"
```

### new message 33, block 1

Raw node: `f4d2320a-3172-4dbd-81c1-7d6df5a32a6e`. Local paths withheld where present.

```bash
AUDIT="[local-project-path]"
IMAGE="blaine-ac-wargoblin-db-import:worgoblin-test"
LOG="$(find "$AUDIT" -maxdepth 1 -type f -name 'worgoblin-db-import-build-*.log' -printf '%T@ %p\n' 2>/dev/null | sort -nr | head -n 1 | cut -d' ' -f2-)"

echo "================================================================"
echo "BEGIN DB-IMPORT BUILD-STATE OUTPUT"
echo "================================================================"

pgrep -af 'docker buildx build|buildctl dial-stdio' \
  || echo "BUILD PROCESS: NOT RUNNING"

if [local-home-path] image inspect "$IMAGE" >/dev/null 2>&1; then
  echo "IMAGE: EXISTS"
  [local-home-path] image inspect "$IMAGE" \
    --format='ID: {{.Id}} | Created: {{.Created}} | Size: {{.Size}} bytes'
else
  echo "IMAGE: ABSENT"
fi

if [ -n "$LOG" ] && [ -f "$LOG" ]; then
  echo "LOG: $LOG"
  stat --printf='Size: %s bytes | Modified: %y\n' "$LOG"
  echo
  tail -n 20 "$LOG"
else
  echo "LOG: NOT FOUND"
fi

echo "================================================================"
echo "END DB-IMPORT BUILD-STATE OUTPUT"
echo "================================================================"
```

### new message 35, block 1

Raw node: `dbb43255-ba8e-4fc1-bf03-71051e36e9d0`. Local paths withheld where present.

```bash
IMAGE="blaine-ac-wargoblin-db-import:worgoblin-test"

echo "================================================================"
echo "BEGIN DB-IMPORT IMAGE SQL OUTPUT"
echo "================================================================"

[local-home-path] run --rm --entrypoint /bin/sh "$IMAGE" -lc '
  echo "Automatic Worgoblin world SQL:"
  find /azerothcore/modules/mod-worgoblin/data/sql/db-world \
    -maxdepth 1 -type f -name "*.sql" -printf "%f\n" 2>/dev/null | sort

  echo
  echo "Workflow directory:"
  if [ -d /azerothcore/modules/mod-worgoblin/data/sql/db-world/workflow ]; then
    echo "PRESENT"
  else
    echo "ABSENT"
  fi

  echo
  echo "Supplementary SQL:"
  find /azerothcore/modules/mod-worgoblin/data/sql/supplementary \
    -maxdepth 1 -type f -name "*.sql" -printf "%f\n" 2>/dev/null | sort
'

echo "================================================================"
echo "END DB-IMPORT IMAGE SQL OUTPUT"
echo "================================================================"
```

### new message 37, block 1

Raw node: `c8820ccd-2e8f-4956-8fa9-ca5263bc3959`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
SQL="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/worgoblin.sql"
REPORT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/worgoblin-mandatory-sql-summary.txt"

python3 - "$SQL" "$REPORT" <<'PY'
from pathlib import Path
from collections import Counter, defaultdict
import re
import sys

sql_path = Path(sys.argv[1])
report_path = Path(sys.argv[2])

text = sql_path.read_text(errors="replace")
statements = re.split(r";\s*(?:\n|$)", text)

operations = Counter()
tables = Counter()
examples = defaultdict(list)

pattern = re.compile(
    r"^\s*(INSERT\s+INTO|UPDATE|DELETE\s+FROM|REPLACE\s+INTO|"
    r"CREATE\s+TABLE|ALTER\s+TABLE|DROP\s+TABLE)\s+`?([A-Za-z0-9_]+)`?",
    re.I | re.S,
)

for statement in statements:
    cleaned = re.sub(r"(?m)^\s*(?:--|#).*$", "", statement).strip()
    if not cleaned:
        continue

    match = pattern.match(cleaned)
    if not match:
        continue

    operation = re.sub(r"\s+", " ", match.group(1).upper())
    table = match.group(2)

    operations[operation] += 1
    tables[table] += 1

    if len(examples[table]) < 3:
        examples[table].append(re.sub(r"\s+", " ", cleaned)[:300])

with report_path.open("w") as report:
    report.write(f"SQL file: {sql_path}\n")
    report.write(f"Size: {sql_path.stat().st_size} bytes\n")
    report.write(f"Recognized statements: {sum(operations.values())}\n\n")

    report.write("OPERATIONS\n")
    for name, count in sorted(operations.items()):
        report.write(f"{name}: {count}\n")

    report.write("\nTABLE TARGETS\n")
    for table, count in sorted(tables.items()):
        report.write(f"{table}: {count} statements\n")
        for example in examples[table]:
            report.write(f"  {example}\n")

print("================================================================")
print("BEGIN WORGOBLIN MANDATORY-SQL AUDIT OUTPUT")
print("================================================================")
print(f"SQL file: {sql_path}")
print(f"Detailed report: {report_path}")
print(f"Recognized statements: {sum(operations.values())}")
print()
print("Operations:")
for name, count in sorted(operations.items()):
    print(f"  {name}: {count}")
print()
print("Target tables:")
for table, count in sorted(tables.items()):
    print(f"  {table}: {count}")
print("================================================================")
print("END WORGOBLIN MANDATORY-SQL AUDIT OUTPUT")
print("================================================================")
PY
```

### new message 39, block 1

Raw node: `f07345b3-3d40-4723-af5e-fc6ec5edb255`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
DB="blaine-ac-wargoblin-database"
SQL="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/worgoblin.sql"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
QUERY="$AUDIT/worgoblin-collision-check.sql"
REPORT="$AUDIT/worgoblin-collision-check.tsv"

echo "================================================================"
echo "BEGIN WORGOBLIN COLLISION-CHECK OUTPUT"
echo "================================================================"

echo "Starting only the Worgoblin database..."
[local-home-path] compose -f "$COMPOSE" up -d database >/dev/null 2>&1

STATUS=""
for i in $(seq 1 60); do
  STATUS=$([local-home-path] inspect \
    --format='{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
    "$DB" 2>/dev/null)

  [ "$STATUS" = "healthy" ] && break
  sleep 1
done

if [ "$STATUS" != "healthy" ]; then
  echo "RESULT: DATABASE DID NOT BECOME HEALTHY"
  echo "Status: ${STATUS:-unavailable}"
else
  python3 - "$SQL" "$QUERY" <<'PY'
from pathlib import Path
import re
import sys

source = Path(sys.argv[1])
destination = Path(sys.argv[2])

text = source.read_text(errors="replace")
text = re.sub(r"(?m)^\s*(?:--|#).*$", "", text)

checks = []

for statement in text.split(";"):
    statement = statement.strip()
    if not statement:
        continue

    delete = re.match(
        r"DELETE\s+FROM\s+`?([A-Za-z0-9_]+)`?\s+WHERE\s+(.+)$",
        statement,
        re.I | re.S,
    )

    if delete:
        table = delete.group(1)
        condition = re.sub(r"\s+", " ", delete.group(2)).strip()
        checks.append(("DELETE", table, condition))
        continue

    update = re.match(
        r"UPDATE\s+`?([A-Za-z0-9_]+)`?\s+SET\s+.+?\s+WHERE\s+(.+)$",
        statement,
        re.I | re.S,
    )

    if update:
        table = update.group(1)
        condition = re.sub(r"\s+", " ", update.group(2)).strip()
        checks.append(("UPDATE", table, condition))

lines = [
    "SELECT 0, 'UPDATE-MARKER', 'updates', COUNT(*) "
    "FROM `updates` WHERE `name` = 'worgoblin.sql';"
]

for number, (operation, table, condition) in enumerate(checks, 1):
    lines.append(
        f"SELECT {number}, '{operation}', '{table}', COUNT(*) "
        f"FROM `{table}` WHERE {condition};"
    )

destination.write_text("\n".join(lines) + "\n")
PY

  printf 'CHECK\tOPERATION\tTABLE\tMATCHING_ROWS\n' > "$REPORT"

  [local-home-path] exec -i "$DB" sh -lc \
    'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -N acore_world' \
    < "$QUERY" >> "$REPORT" 2>"$AUDIT/worgoblin-collision-check.err"

  RESULT=$?

  if [ "$RESULT" -eq 0 ]; then
    echo "RESULT: READ-ONLY COLLISION CHECK COMPLETED"
    echo
    column -t -s $'\t' "$REPORT"
  else
    echo "RESULT: COLLISION CHECK FAILED"
    tail -n 20 "$AUDIT/worgoblin-collision-check.err"
  fi
fi

echo
echo "All worldservers and authservers remain stopped."
echo "No Worgoblin SQL was applied."
echo "================================================================"
echo "END WORGOBLIN COLLISION-CHECK OUTPUT"
echo "================================================================"
```

### new message 41, block 1

Raw node: `17921679-c64c-4370-9ef3-2f73e1ddad27`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
SQL="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/worgoblin.sql"
REPORT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/worgoblin-sql-semantics.txt"

python3 - "$SQL" "$REPORT" <<'PY'
from collections import Counter
from pathlib import Path
import re
import sys

source = Path(sys.argv[1])
report = Path(sys.argv[2])

text = source.read_text(errors="replace")

# Remove whole-line SQL comments.
text = re.sub(r"(?m)^\s*(?:--|#).*$", "", text)

def split_statements(data):
    statements = []
    current = []
    quote = None
    escaped = False

    for char in data:
        current.append(char)

        if escaped:
            escaped = False
            continue

        if char == "\\" and quote:
            escaped = True
            continue

        if quote:
            if char == quote:
                quote = None
            continue

        if char in ("'", '"', "`"):
            quote = char
        elif char == ";":
            statement = "".join(current[:-1]).strip()
            if statement:
                statements.append(statement)
            current = []

    remainder = "".join(current).strip()
    if remainder:
        statements.append(remainder)

    return statements

recognized = []
counts = Counter()
updates = []

pattern = re.compile(
    r"^\s*(DELETE\s+FROM|INSERT\s+INTO|UPDATE)\s+`?([A-Za-z0-9_]+)`?",
    re.I | re.S,
)

for number, statement in enumerate(split_statements(text), 1):
    normalized = re.sub(r"\s+", " ", statement).strip()
    match = pattern.match(normalized)

    if not match:
        continue

    operation = re.sub(r"\s+", " ", match.group(1).upper())
    table = match.group(2)

    recognized.append((number, operation, table, normalized))
    counts[(operation, table)] += 1

    if operation == "UPDATE":
        update_match = re.match(
            r"UPDATE\s+`?[A-Za-z0-9_]+`?\s+SET\s+(.+?)\s+WHERE\s+(.+)$",
            normalized,
            re.I,
        )

        if update_match:
            updates.append(
                (number, table, update_match.group(1), update_match.group(2))
            )
        else:
            updates.append((number, table, normalized, "UNPARSED"))

with report.open("w") as handle:
    handle.write(f"Source: {source}\n\n")

    for number, operation, table, statement in recognized:
        handle.write(f"[{number}] {operation} {table}\n")
        handle.write(statement + ";\n\n")

print("================================================================")
print("BEGIN WORGOBLIN SQL-SEMANTICS OUTPUT")
print("================================================================")
print(f"Detailed report: {report}")
print(f"Recognized statements: {len(recognized)}")

print()
print("== Exact UPDATE effects ==")

for number, table, set_clause, where_clause in updates:
    print(f"[{number}] {table}")
    print(f"  SET:   {set_clause}")
    print(f"  WHERE: {where_clause}")

print()
print("== INSERT and DELETE statement counts ==")

for (operation, table), count in sorted(counts.items()):
    if operation != "UPDATE":
        print(f"{operation:<11} {table:<28} {count}")

print("================================================================")
print("END WORGOBLIN SQL-SEMANTICS OUTPUT")
print("================================================================")
PY
```

### new message 43, block 1

Raw node: `cc61cedd-c415-4d60-98cb-f2eef64e4d62`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
SQL="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/worgoblin.sql"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
DB="blaine-ac-wargoblin-database"
TABLES="$AUDIT/worgoblin-insert-tables.txt"
KEYS="$AUDIT/worgoblin-primary-keys.tsv"
QUERY="$AUDIT/worgoblin-insert-collision-check.sql"
REPORT="$AUDIT/worgoblin-insert-collision-check.tsv"

python3 - "$SQL" "$TABLES" <<'PY'
from pathlib import Path
import re
import sys

text = Path(sys.argv[1]).read_text(errors="replace")
tables = sorted(set(re.findall(
    r"(?is)\bINSERT\s+INTO\s+`?([A-Za-z0-9_]+)`?",
    text
)))
Path(sys.argv[2]).write_text("\n".join(tables) + "\n")
PY

TABLE_LIST="$(paste -sd, "$TABLES" | sed "s/,/','/g")"

[local-home-path] exec "$DB" sh -lc \
  "mysql -uroot -p\"\$MYSQL_ROOT_PASSWORD\" -Nse \"
    SELECT
      TABLE_NAME,
      COLUMN_NAME,
      SEQ_IN_INDEX
    FROM information_schema.STATISTICS
    WHERE TABLE_SCHEMA = 'acore_world'
      AND INDEX_NAME = 'PRIMARY'
      AND TABLE_NAME IN ('$TABLE_LIST')
    ORDER BY TABLE_NAME, SEQ_IN_INDEX;
  \"" > "$KEYS" 2>/dev/null

python3 - "$SQL" "$KEYS" "$QUERY" <<'PY'
from pathlib import Path
import csv
import re
import sys

sql_path = Path(sys.argv[1])
keys_path = Path(sys.argv[2])
query_path = Path(sys.argv[3])

primary = {}
with keys_path.open() as handle:
    for table, column, sequence in csv.reader(handle, delimiter="\t"):
        primary.setdefault(table, []).append((int(sequence), column))

primary = {
    table: [column for _, column in sorted(columns)]
    for table, columns in primary.items()
}

text = sql_path.read_text(errors="replace")
text = re.sub(r"(?m)^\s*(?:--|#).*$", "", text)

def split_statements(data):
    result, current = [], []
    quote = None
    escaped = False

    for char in data:
        if escaped:
            current.append(char)
            escaped = False
            continue

        if quote and char == "\\":
            current.append(char)
            escaped = True
            continue

        if quote:
            current.append(char)
            if char == quote:
                quote = None
            continue

        if char in ("'", '"', "`"):
            quote = char
            current.append(char)
        elif char == ";":
            statement = "".join(current).strip()
            if statement:
                result.append(statement)
            current = []
        else:
            current.append(char)

    return result

def split_top_level(data, delimiter=","):
    parts, current = [], []
    quote = None
    escaped = False
    depth = 0

    for char in data:
        if escaped:
            current.append(char)
            escaped = False
            continue

        if quote and char == "\\":
            current.append(char)
            escaped = True
            continue

        if quote:
            current.append(char)
            if char == quote:
                quote = None
            continue

        if char in ("'", '"', "`"):
            quote = char
            current.append(char)
        elif char == "(":
            depth += 1
            current.append(char)
        elif char == ")":
            depth -= 1
            current.append(char)
        elif char == delimiter and depth == 0:
            parts.append("".join(current).strip())
            current = []
        else:
            current.append(char)

    parts.append("".join(current).strip())
    return parts

queries = [
    "SELECT 'TABLE','PRIMARY_KEY','INSERT_ROWS','EXISTING_COLLISIONS';"
]

for statement in split_statements(text):
    match = re.match(
        r"(?is)^\s*INSERT\s+INTO\s+`?([A-Za-z0-9_]+)`?"
        r"\s*\((.*?)\)\s*VALUES\s*(.+)$",
        statement,
    )
    if not match:
        continue

    table = match.group(1)
    columns = [
        column.strip().strip("`")
        for column in split_top_level(match.group(2))
    ]
    pk_columns = primary.get(table, [])

    if not pk_columns or any(column not in columns for column in pk_columns):
        queries.append(
            f"SELECT '{table}','UNRESOLVED',0,-1;"
        )
        continue

    rows = []
    values_text = match.group(3).strip()
    tuples = split_top_level(values_text)

    for value_tuple in tuples:
        value_tuple = value_tuple.strip()
        if value_tuple.startswith("(") and value_tuple.endswith(")"):
            value_tuple = value_tuple[1:-1]

        values = split_top_level(value_tuple)
        row = dict(zip(columns, values))

        predicates = [
            f"`{column}` <=> {row[column]}"
            for column in pk_columns
        ]
        rows.append("(" + " AND ".join(predicates) + ")")

    key_label = ",".join(pk_columns).replace("'", "''")
    where = " OR ".join(rows)

    queries.append(
        f"SELECT '{table}','{key_label}',{len(rows)},COUNT(*) "
        f"FROM `{table}` WHERE {where};"
    )

query_path.write_text("\n".join(queries) + "\n")
PY

[local-home-path] exec -i "$DB" sh -lc \
  'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -N acore_world' \
  < "$QUERY" > "$REPORT" 2>"$AUDIT/worgoblin-insert-collision-check.err"

echo "================================================================"
echo "BEGIN WORGOBLIN INSERT-COLLISION OUTPUT"
echo "================================================================"

if [ -s "$REPORT" ]; then
  column -t -s $'\t' "$REPORT"
else
  echo "Collision check produced no report."
  tail -n 10 "$AUDIT/worgoblin-insert-collision-check.err"
fi

echo
echo "No SQL was applied."
echo "================================================================"
echo "END WORGOBLIN INSERT-COLLISION OUTPUT"
echo "================================================================"
```

### new message 45, block 1

Raw node: `e8c9187d-a508-4a12-94ba-a02a85cdb403`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"

echo "================================================================"
echo "BEGIN INSERT-COLLISION ARTIFACT OUTPUT"
echo "================================================================"

for NAME in \
  worgoblin-insert-tables.txt \
  worgoblin-primary-keys.tsv \
  worgoblin-insert-collision-check.sql \
  worgoblin-insert-collision-check.tsv \
  worgoblin-insert-collision-check.err
do
  FILE="$AUDIT/$NAME"

  if [ -f "$FILE" ]; then
    printf '%-44s PRESENT  %s bytes\n' "$NAME" "$(stat -c '%s' "$FILE")"
  else
    printf '%-44s ABSENT\n' "$NAME"
  fi
done

echo
echo "== Insert tables =="
sed -n '1,20p' "$AUDIT/worgoblin-insert-tables.txt" 2>/dev/null \
  || echo "Unavailable"

echo
echo "== Primary-key data =="
sed -n '1,20p' "$AUDIT/worgoblin-primary-keys.tsv" 2>/dev/null \
  || echo "Unavailable"

echo
echo "================================================================"
echo "END INSERT-COLLISION ARTIFACT OUTPUT"
echo "================================================================"
```

### new message 47, block 1

Raw node: `9269232f-edf3-4c13-b1a2-1e68964bf318`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
SQL="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/worgoblin.sql"

echo "================================================================"
echo "BEGIN UNRESOLVED INSERTS OUTPUT"
echo "================================================================"

python3 - "$SQL" <<'PY'
from pathlib import Path
import re
import sys

text = Path(sys.argv[1]).read_text(errors="replace")

for table in ("creature_template", "spell_script_names"):
    print()
    print(f"== {table} ==")

    match = re.search(
        rf"(?is)\bINSERT\s+INTO\s+`?{re.escape(table)}`?"
        rf"\s*(?:\([^;]*?\))?\s*VALUES\s*.*?;",
        text,
    )

    if not match:
        print("INSERT statement not found.")
        continue

    statement = re.sub(r"\s+", " ", match.group(0)).strip()

    if len(statement) > 1800:
        statement = statement[:1800] + " ... [truncated]"

    print(statement)

print()
print("================================================================")
print("END UNRESOLVED INSERTS OUTPUT")
print("================================================================")
PY
```

### new message 49, block 1

Raw node: `24e161c4-84af-47c6-b8f7-a1882f073ded`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
SQL="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/worgoblin.sql"
DB="blaine-ac-wargoblin-database"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
IDS="$AUDIT/worgoblin-creature-template-entries.txt"

python3 - "$SQL" "$IDS" <<'PY'
from pathlib import Path
import re
import sys

text = Path(sys.argv[1]).read_text(errors="replace")

match = re.search(
    r"(?is)INSERT\s+INTO\s+`creature_template`\s*\([^;]+?\)\s*VALUES\s*(.+?);",
    text,
)

if not match:
    raise SystemExit("creature_template INSERT not found")

values = match.group(1)
entries = []

depth = 0
quote = None
escaped = False
current = []

for char in values:
    if escaped:
        current.append(char)
        escaped = False
        continue

    if quote:
        current.append(char)
        if char == "\\":
            escaped = True
        elif char == quote:
            quote = None
        continue

    if char in ("'", '"'):
        quote = char
        current.append(char)
    elif char == "(":
        if depth == 0:
            current = []
        else:
            current.append(char)
        depth += 1
    elif char == ")":
        depth -= 1
        if depth == 0:
            row = "".join(current).strip()
            first = row.split(",", 1)[0].strip()
            if first.isdigit():
                entries.append(first)
        else:
            current.append(char)
    elif depth:
        current.append(char)

Path(sys.argv[2]).write_text("\n".join(entries) + "\n")
PY

ID_LIST="$(paste -sd, "$IDS")"

echo "================================================================"
echo "BEGIN WORGOBLIN FINAL-COLLISION OUTPUT"
echo "================================================================"

echo
echo "== creature_template IDs requested by module =="
cat "$IDS"

echo
echo "== Existing creature_template collisions =="
[local-home-path] exec "$DB" sh -lc \
  "mysql -uroot -p\"\$MYSQL_ROOT_PASSWORD\" -Nse \"
    SELECT entry, name
    FROM acore_world.creature_template
    WHERE entry IN ($ID_LIST)
    ORDER BY entry;
  \"" 2>/dev/null

echo
echo "== spell_script_names collision =="
[local-home-path] exec "$DB" sh -lc \
  'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
    SELECT spell_id, ScriptName
    FROM acore_world.spell_script_names
    WHERE spell_id = 69041
       OR ScriptName = '\''spell_rocket_barrage'\''
    ORDER BY spell_id, ScriptName;
  "' 2>/dev/null

echo
echo "No SQL was applied."
echo "================================================================"
echo "END WORGOBLIN FINAL-COLLISION OUTPUT"
echo "================================================================"
```

### new message 51, block 1

Raw node: `0be2e0ec-a435-499b-869d-d86705c1c609`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
DB="blaine-ac-wargoblin-database"
BACKUP_DIR="$ROOT/linux/databases/wargoblin/backups"
STAMP="$(date +%Y%m%d-%H%M%S)"
FINAL="$BACKUP_DIR/acore_world-pre-worgoblin-$STAMP.sql.gz"
TEMP="$FINAL.partial"

echo "================================================================"
echo "BEGIN WORGOBLIN PRE-INSTALL BACKUP OUTPUT"
echo "================================================================"

STATUS=$([local-home-path] inspect \
  --format='{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
  "$DB" 2>/dev/null)

if [ "$STATUS" != "healthy" ]; then
  echo "RESULT: BACKUP NOT CREATED"
  echo "Database status: ${STATUS:-unavailable}"
else
  mkdir -p "$BACKUP_DIR"
  rm -f "$TEMP"

  if [local-home-path] exec "$DB" sh -lc '
      exec mysqldump \
        -uroot -p"$MYSQL_ROOT_PASSWORD" \
        --single-transaction \
        --quick \
        --routines \
        --triggers \
        --events \
        --hex-blob \
        acore_world
    ' 2>"$BACKUP_DIR/acore_world-pre-worgoblin-$STAMP.err" \
    | gzip -1 > "$TEMP"
  then
    if gzip -t "$TEMP"; then
      mv "$TEMP" "$FINAL"
      rm -f "$BACKUP_DIR/acore_world-pre-worgoblin-$STAMP.err"

      echo "RESULT: VERIFIED BACKUP CREATED"
      echo "File: $FINAL"
      stat --printf='Compressed size: %s bytes\n' "$FINAL"
      printf 'SHA-256: '
      sha256sum "$FINAL" | awk '{print $1}'

      echo
      echo "Database declaration:"
      gzip -cd "$FINAL" \
        | grep -m 1 -E '^-- Current Database:|^USE `|^CREATE DATABASE' \
        || echo "Database declaration not emitted by this dump mode."
    else
      echo "RESULT: BACKUP FAILED GZIP VALIDATION"
      rm -f "$TEMP"
    fi
  else
    echo "RESULT: MYSQLDUMP FAILED"
    rm -f "$TEMP"
    tail -n 10 "$BACKUP_DIR/acore_world-pre-worgoblin-$STAMP.err" 2>/dev/null
  fi
fi

echo "================================================================"
echo "END WORGOBLIN PRE-INSTALL BACKUP OUTPUT"
echo "================================================================"
```

### new message 53, block 1

Raw node: `f326c44e-bc94-4299-92e6-3ec919b21612`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
OVERRIDE="$AUDIT/compose.db-import-worgoblin-test.yaml"
MERGED="$AUDIT/compose.db-import-worgoblin-test.json"
STAMP="$(date +%Y%m%d-%H%M%S)"
LOG="$AUDIT/worgoblin-db-import-$STAMP.log"
IMAGE="blaine-ac-wargoblin-db-import:worgoblin-test"
DB="blaine-ac-wargoblin-database"

echo "================================================================"
echo "BEGIN WORGOBLIN CONTROLLED-IMPORT OUTPUT"
echo "================================================================"

cat > "$OVERRIDE" <<'YAML'
services:
  db-import:
    image: blaine-ac-wargoblin-db-import:worgoblin-test
    build: null
YAML

[local-home-path] compose \
  -f "$COMPOSE" \
  -f "$OVERRIDE" \
  config --format json > "$MERGED" 2>"$AUDIT/worgoblin-compose-validation.err"

VALIDATION="$(python3 - "$MERGED" "$IMAGE" <<'PY'
import json
import sys
from pathlib import Path

path = Path(sys.argv[1])
expected = sys.argv[2]

try:
    config = json.loads(path.read_text())
    service = config["services"]["db-import"]
except Exception as error:
    print(f"INVALID:{error}")
    raise SystemExit

image = service.get("image")
build = service.get("build")

if image != expected:
    print(f"INVALID:image={image!r}")
elif build not in (None, {}):
    print(f"INVALID:build={build!r}")
else:
    print("VALID")
PY
)"

if [ "$VALIDATION" != "VALID" ]; then
  echo "RESULT: IMPORT ABORTED BEFORE DATABASE ACCESS"
  echo "Compose validation: $VALIDATION"
  tail -n 10 "$AUDIT/worgoblin-compose-validation.err" 2>/dev/null
else
  echo "Compose image: $IMAGE"
  echo "Backup:"
  echo "$ROOT/linux/databases/wargoblin/backups/acore_world-pre-worgoblin-20260719-231625.sql.gz"
  echo "Detailed import log: $LOG"
  echo
  echo "Running database importer..."

  [local-home-path] compose \
    -f "$COMPOSE" \
    -f "$OVERRIDE" \
    run --rm --no-deps db-import >"$LOG" 2>&1 &

  IMPORT_PID=$!

  while kill -0 "$IMPORT_PID" 2>/dev/null; do
    sleep 10
    printf 'Importer active: %s | log: %s bytes\n' \
      "$(date +%H:%M:%S)" \
      "$(stat -c '%s' "$LOG" 2>/dev/null || echo 0)"
  done

  wait "$IMPORT_PID"
  RESULT=$?

  if [ "$RESULT" -ne 0 ]; then
    echo
    echo "RESULT: DATABASE IMPORT FAILED — exit code $RESULT"
    echo
    echo "== Final 50 import-log lines =="
    tail -n 50 "$LOG"
    echo
    echo "The pre-install backup remains available for restoration."
  else
    echo
    echo "RESULT: DATABASE IMPORT COMMAND SUCCEEDED"
    echo
    echo "== Post-import verification =="

    [local-home-path] exec "$DB" sh -lc '
      mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
        SELECT '\''Updater marker'\'', COUNT(*)
        FROM acore_world.updates
        WHERE name = '\''worgoblin.sql'\'';

        SELECT '\''Creature templates'\'', COUNT(*)
        FROM acore_world.creature_template
        WHERE entry IN (36613,46754,46755,55272,55273);

        SELECT '\''Rocket Barrage script'\'', COUNT(*)
        FROM acore_world.spell_script_names
        WHERE spell_id = 69041
          AND ScriptName = '\''spell_rocket_barrage'\'';

        SELECT '\''Quest 12742 mask'\'', AllowableRaces
        FROM acore_world.quest_template
        WHERE ID = 12742;

        SELECT '\''Quest 12748 mask'\'', AllowableRaces
        FROM acore_world.quest_template
        WHERE ID = 12748;

        SELECT '\''Skill 46 masks containing both races'\'', COUNT(*)
        FROM acore_world.playercreateinfo_skills
        WHERE skill = 46
          AND (racemask & 256) = 256
          AND (racemask & 2048) = 2048;
      "
    ' 2>/dev/null

    echo
    echo "== Import-log result lines =="
    grep -Ei 'worgoblin|update.*applied|imported.*update|database.*updated|error|fatal' "$LOG" \
      | tail -n 30 \
      || true
  fi

  echo
  echo "Stopping the Worgoblin database container..."
  [local-home-path] compose -f "$COMPOSE" stop database >/dev/null 2>&1

  DB_STATE=$([local-home-path] inspect \
    --format='{{.State.Status}}' "$DB" 2>/dev/null || echo "absent")

  echo "Worgoblin database container state: $DB_STATE"
  echo "No authserver or worldserver was started."
fi

echo "================================================================"
echo "END WORGOBLIN CONTROLLED-IMPORT OUTPUT"
echo "================================================================"
```

### new message 55, block 1

Raw node: `5ceb1d7f-3cfd-4bd0-a8cf-46e85d136e06`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
OVERRIDE="$AUDIT/compose.db-import-worgoblin-test.yaml"
STAMP="$(date +%Y%m%d-%H%M%S)"
LOG="$AUDIT/worgoblin-db-import-$STAMP.log"
IMAGE="blaine-ac-wargoblin-db-import:worgoblin-test"
DB="blaine-ac-wargoblin-database"

echo "================================================================"
echo "BEGIN WORGOBLIN CONTROLLED-IMPORT OUTPUT"
echo "================================================================"

cat > "$OVERRIDE" <<'YAML'
services:
  db-import:
    image: blaine-ac-wargoblin-db-import:worgoblin-test
YAML

RESOLVED_IMAGE="$(
  [local-home-path] compose \
    -f "$COMPOSE" \
    -f "$OVERRIDE" \
    config --format json 2>/dev/null |
  python3 -c '
import json, sys
try:
    print(json.load(sys.stdin)["services"]["db-import"]["image"])
except Exception:
    print("INVALID")
'
)"

if [ "$RESOLVED_IMAGE" != "$IMAGE" ]; then
  echo "RESULT: IMPORT ABORTED"
  echo "Resolved image: $RESOLVED_IMAGE"
else
  echo "Resolved importer image: $RESOLVED_IMAGE"
  echo "Image rebuilding: DISABLED"
  echo "Detailed log: $LOG"
  echo
  echo "Starting only the Worgoblin database..."

  if ! [local-home-path] compose -f "$COMPOSE" up -d database >/dev/null 2>&1; then
    echo "RESULT: DATABASE START FAILED"
  else
    STATUS=""

    for i in $(seq 1 60); do
      STATUS="$(
        [local-home-path] inspect \
          --format='{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
          "$DB" 2>/dev/null
      )"

      [ "$STATUS" = "healthy" ] && break
      sleep 1
    done

    if [ "$STATUS" != "healthy" ]; then
      echo "RESULT: DATABASE DID NOT BECOME HEALTHY"
      echo "Status: ${STATUS:-unavailable}"
    else
      echo "Database status: healthy"
      echo "Running corrected db-import image..."

      [local-home-path] compose \
        -f "$COMPOSE" \
        -f "$OVERRIDE" \
        run --rm --no-deps --no-build db-import >"$LOG" 2>&1 &

      IMPORT_PID=$!

      while kill -0 "$IMPORT_PID" 2>/dev/null; do
        sleep 10
        printf 'Importer active: %s | log: %s bytes\n' \
          "$(date +%H:%M:%S)" \
          "$(stat -c '%s' "$LOG" 2>/dev/null || echo 0)"
      done

      wait "$IMPORT_PID"
      RESULT=$?

      if [ "$RESULT" -ne 0 ]; then
        echo
        echo "RESULT: DATABASE IMPORT FAILED — code $RESULT"
        echo
        echo "== Final 40 import-log lines =="
        tail -n 40 "$LOG"
      else
        echo
        echo "RESULT: DATABASE IMPORT COMMAND SUCCEEDED"
        echo
        echo "== Post-import verification =="

        [local-home-path] exec "$DB" sh -lc '
          mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
            SELECT '\''Updater marker'\'', COUNT(*)
            FROM acore_world.updates
            WHERE name = '\''worgoblin.sql'\'';

            SELECT '\''Creature templates'\'', COUNT(*)
            FROM acore_world.creature_template
            WHERE entry IN (36613,46754,46755,55272,55273);

            SELECT '\''Rocket Barrage script'\'', COUNT(*)
            FROM acore_world.spell_script_names
            WHERE spell_id = 69041
              AND ScriptName = '\''spell_rocket_barrage'\'';

            SELECT '\''Quest 12742 mask'\'', AllowableRaces
            FROM acore_world.quest_template
            WHERE ID = 12742;

            SELECT '\''Quest 12748 mask'\'', AllowableRaces
            FROM acore_world.quest_template
            WHERE ID = 12748;

            SELECT '\''Skill 46 with both race bits'\'', COUNT(*)
            FROM acore_world.playercreateinfo_skills
            WHERE skill = 46
              AND (racemask & 256) = 256
              AND (racemask & 2048) = 2048;
          "
        ' 2>/dev/null

        echo
        echo "== Relevant importer log lines =="
        grep -Ei 'worgoblin|imported.*update|update.*applied|error|fatal' "$LOG" \
          | tail -n 25 || true
      fi
    fi

    echo
    echo "Stopping the Worgoblin database..."
    [local-home-path] compose -f "$COMPOSE" stop database >/dev/null 2>&1

    DB_STATE="$(
      [local-home-path] inspect \
        --format='{{.State.Status}}' "$DB" 2>/dev/null || echo "absent"
    )"

    echo "Worgoblin database state: $DB_STATE"
    echo "No authserver or worldserver was started."
  fi
fi

echo "================================================================"
echo "END WORGOBLIN CONTROLLED-IMPORT OUTPUT"
echo "================================================================"
```

### new message 59, block 1

Raw node: `fa252705-531c-4e77-9d10-6ea956513382`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
OVERRIDE="$AUDIT/compose.db-import-worgoblin-test.yaml"
LOG="$AUDIT/worgoblin-db-import-$(date +%Y%m%d-%H%M%S).log"
IMAGE="blaine-ac-wargoblin-db-import:worgoblin-test"
DB="blaine-ac-wargoblin-database"

echo "================================================================"
echo "BEGIN WORGOBLIN CONTROLLED-IMPORT OUTPUT"
echo "================================================================"

RESOLVED_IMAGE="$(
  [local-home-path] compose \
    -f "$COMPOSE" \
    -f "$OVERRIDE" \
    config --format json 2>/dev/null |
  python3 -c 'import json,sys; print(json.load(sys.stdin)["services"]["db-import"]["image"])'
)"

if [ "$RESOLVED_IMAGE" != "$IMAGE" ]; then
  echo "RESULT: IMPORT ABORTED"
  echo "Resolved image: $RESOLVED_IMAGE"
else
  echo "Importer image: $RESOLVED_IMAGE"
  echo "Detailed log: $LOG"
  echo
  echo "Starting only the Worgoblin database..."

  [local-home-path] compose -f "$COMPOSE" up -d database >/dev/null 2>&1

  STATUS=""
  for i in $(seq 1 60); do
    STATUS="$(
      [local-home-path] inspect \
        --format='{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$DB" 2>/dev/null
    )"
    [ "$STATUS" = "healthy" ] && break
    sleep 1
  done

  if [ "$STATUS" != "healthy" ]; then
    echo "RESULT: DATABASE DID NOT BECOME HEALTHY"
    echo "Status: ${STATUS:-unavailable}"
  else
    echo "Database status: healthy"
    echo "Running importer..."

    [local-home-path] compose \
      -f "$COMPOSE" \
      -f "$OVERRIDE" \
      run --rm --no-deps db-import >"$LOG" 2>&1

    RESULT=$?

    if [ "$RESULT" -ne 0 ]; then
      echo
      echo "RESULT: DATABASE IMPORT FAILED — code $RESULT"
      echo
      echo "== Final 40 import-log lines =="
      tail -n 40 "$LOG"
    else
      echo
      echo "RESULT: DATABASE IMPORT SUCCEEDED"
      echo
      echo "== Post-import verification =="

      [local-home-path] exec "$DB" sh -lc '
        mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
          SELECT '\''Updater marker'\'', COUNT(*)
          FROM acore_world.updates
          WHERE name = '\''worgoblin.sql'\'';

          SELECT '\''Creature templates'\'', COUNT(*)
          FROM acore_world.creature_template
          WHERE entry IN (36613,46754,46755,55272,55273);

          SELECT '\''Rocket Barrage script'\'', COUNT(*)
          FROM acore_world.spell_script_names
          WHERE spell_id = 69041
            AND ScriptName = '\''spell_rocket_barrage'\'';

          SELECT '\''Quest 12742 mask'\'', AllowableRaces
          FROM acore_world.quest_template
          WHERE ID = 12742;

          SELECT '\''Quest 12748 mask'\'', AllowableRaces
          FROM acore_world.quest_template
          WHERE ID = 12748;

          SELECT '\''Skill 46 with both race bits'\'', COUNT(*)
          FROM acore_world.playercreateinfo_skills
          WHERE skill = 46
            AND (racemask & 256) = 256
            AND (racemask & 2048) = 2048;
        "
      ' 2>/dev/null

      echo
      echo "== Relevant importer log lines =="
      grep -Ei 'worgoblin|applied|imported|error|fatal' "$LOG" \
        | tail -n 25 || true
    fi
  fi

  echo
  echo "Stopping the Worgoblin database..."
  [local-home-path] compose -f "$COMPOSE" stop database >/dev/null 2>&1

  DB_STATE="$(
    [local-home-path] inspect \
      --format='{{.State.Status}}' "$DB" 2>/dev/null || echo "absent"
  )"

  echo "Worgoblin database state: $DB_STATE"
  echo "No authserver or worldserver was started."
fi

echo "================================================================"
echo "END WORGOBLIN CONTROLLED-IMPORT OUTPUT"
echo "================================================================"
```

### new message 61, block 1

Raw node: `a09479b2-a295-4d4a-a765-6a73311a6916`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
ETC="$ROOT/linux/runtime/wargoblin/etc"
LOGS="$ROOT/linux/runtime/wargoblin/logs"

echo "================================================================"
echo "BEGIN WORGOBLIN RUNTIME-PERMISSION REPAIR OUTPUT"
echo "================================================================"

echo "== Before =="
stat -c '%U:%G %u:%g %a %n' "$ETC" "$LOGS"

sudo chown -R 1000:1000 "$ETC" "$LOGS"

echo
echo "== After =="
stat -c '%U:%G %u:%g %a %n' "$ETC" "$LOGS"

echo
echo "== Remaining non-1000 ownership =="
find "$ETC" "$LOGS" -xdev \
  \( ! -uid 1000 -o ! -gid 1000 \) \
  -printf '%u:%g %p\n' 2>/dev/null | head -n 20

echo "================================================================"
echo "END WORGOBLIN RUNTIME-PERMISSION REPAIR OUTPUT"
echo "================================================================"
```

### new message 63, block 1

Raw node: `5181e6b9-11d5-4d40-b0f1-103725bbb9ac`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
ETC="$ROOT/linux/runtime/wargoblin/etc"
LOGS="$ROOT/linux/runtime/wargoblin/logs"
IMAGE="blaine-ac-wargoblin-db-import:worgoblin-test"

echo "================================================================"
echo "BEGIN WORGOBLIN BIND-MOUNT PERMISSION TEST OUTPUT"
echo "================================================================"

echo "== Image configured user =="
[local-home-path] image inspect "$IMAGE" \
  --format='{{printf "%q" .Config.User}}'

echo
echo "== Host paths =="
stat -c '%U:%G %u:%g %a %n' "$ETC" "$LOGS"
findmnt -T "$ETC" -o TARGET,SOURCE,FSTYPE,OPTIONS -n

echo
echo "== Inside container =="
[local-home-path] run --rm \
  --entrypoint /bin/sh \
  -v "$ETC:/azerothcore/env/dist/etc" \
  -v "$LOGS:/azerothcore/env/dist/logs" \
  "$IMAGE" -lc '
    id
    stat -c "%U:%G %u:%g %a %n" \
      /azerothcore/env/dist/etc \
      /azerothcore/env/dist/logs

    printf "etc write test: "
    if touch /azerothcore/env/dist/etc/.permission-test 2>&1; then
      echo "SUCCESS"
      rm -f /azerothcore/env/dist/etc/.permission-test
    else
      echo "FAILED"
    fi

    printf "logs write test: "
    if touch /azerothcore/env/dist/logs/.permission-test 2>&1; then
      echo "SUCCESS"
      rm -f /azerothcore/env/dist/logs/.permission-test
    else
      echo "FAILED"
    fi
  '

echo
echo "================================================================"
echo "END WORGOBLIN BIND-MOUNT PERMISSION TEST OUTPUT"
echo "================================================================"
```

### new message 65, block 1

Raw node: `43095e03-7633-4e6e-beb6-ea7423def528`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
ETC="$ROOT/linux/runtime/wargoblin/etc"
LOGS="$ROOT/linux/runtime/wargoblin/logs"
IMAGE="blaine-ac-wargoblin-db-import:worgoblin-test"

echo "================================================================"
echo "BEGIN DOCKER USER-MAPPING TEST OUTPUT"
echo "================================================================"

echo "== Docker security mode =="
[local-home-path] info \
  --format '{{range .SecurityOptions}}{{println .}}{{end}}' 2>/dev/null

echo
echo "== Container-root mapping and write test =="
[local-home-path] run --rm \
  --user 0:0 \
  --entrypoint /bin/sh \
  -v "$ETC:/azerothcore/env/dist/etc" \
  -v "$LOGS:/azerothcore/env/dist/logs" \
  "$IMAGE" -lc '
    id
    echo "UID map:"
    cat /proc/self/uid_map

    printf "etc as container root: "
    if touch /azerothcore/env/dist/etc/.root-write-test 2>/dev/null; then
      rm -f /azerothcore/env/dist/etc/.root-write-test
      echo "SUCCESS"
    else
      echo "FAILED"
    fi

    printf "logs as container root: "
    if touch /azerothcore/env/dist/logs/.root-write-test 2>/dev/null; then
      rm -f /azerothcore/env/dist/logs/.root-write-test
      echo "SUCCESS"
    else
      echo "FAILED"
    fi
  '

echo "================================================================"
echo "END DOCKER USER-MAPPING TEST OUTPUT"
echo "================================================================"
```

### new message 67, block 1

Raw node: `84dfdfc5-4e7c-4bce-8133-3d964bc84aac`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
OVERRIDE="$AUDIT/compose.db-import-worgoblin-rootless.yaml"
LOG="$AUDIT/worgoblin-db-import-$(date +%Y%m%d-%H%M%S).log"
DB="blaine-ac-wargoblin-database"

echo "================================================================"
echo "BEGIN WORGOBLIN CONTROLLED-IMPORT OUTPUT"
echo "================================================================"

cat > "$OVERRIDE" <<'YAML'
services:
  db-import:
    image: blaine-ac-wargoblin-db-import:worgoblin-test
    user: "0:0"
YAML

echo "Starting only the Worgoblin database..."
[local-home-path] compose -f "$COMPOSE" up -d database >/dev/null 2>&1

STATUS=""
for i in $(seq 1 60); do
  STATUS=$([local-home-path] inspect \
    --format='{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
    "$DB" 2>/dev/null)
  [ "$STATUS" = "healthy" ] && break
  sleep 1
done

if [ "$STATUS" != "healthy" ]; then
  echo "RESULT: DATABASE DID NOT BECOME HEALTHY"
  echo "Status: ${STATUS:-unavailable}"
else
  echo "Database status: healthy"
  echo "Running importer as rootless container UID 0..."
  echo "Detailed log: $LOG"

  [local-home-path] compose \
    -f "$COMPOSE" \
    -f "$OVERRIDE" \
    run --rm --no-deps db-import >"$LOG" 2>&1

  RESULT=$?

  if [ "$RESULT" -ne 0 ]; then
    echo
    echo "RESULT: DATABASE IMPORT FAILED — code $RESULT"
    echo
    echo "== Final 40 import-log lines =="
    tail -n 40 "$LOG"
  else
    echo
    echo "RESULT: DATABASE IMPORT SUCCEEDED"
    echo
    echo "== Post-import verification =="

    [local-home-path] exec "$DB" sh -lc '
      mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
        SELECT '\''Updater marker'\'', COUNT(*)
        FROM acore_world.updates
        WHERE name = '\''worgoblin.sql'\'';

        SELECT '\''Creature templates'\'', COUNT(*)
        FROM acore_world.creature_template
        WHERE entry IN (36613,46754,46755,55272,55273);

        SELECT '\''Rocket Barrage script'\'', COUNT(*)
        FROM acore_world.spell_script_names
        WHERE spell_id = 69041
          AND ScriptName = '\''spell_rocket_barrage'\'';

        SELECT '\''Quest 12742 mask'\'', AllowableRaces
        FROM acore_world.quest_template
        WHERE ID = 12742;

        SELECT '\''Quest 12748 mask'\'', AllowableRaces
        FROM acore_world.quest_template
        WHERE ID = 12748;

        SELECT '\''Skill 46 with both race bits'\'', COUNT(*)
        FROM acore_world.playercreateinfo_skills
        WHERE skill = 46
          AND (racemask & 256) = 256
          AND (racemask & 2048) = 2048;
      "
    ' 2>/dev/null

    echo
    echo "== Relevant importer log lines =="
    grep -Ei 'worgoblin|applied|imported|error|fatal' "$LOG" \
      | tail -n 30 || true
  fi
fi

echo
echo "Stopping the Worgoblin database..."
[local-home-path] compose -f "$COMPOSE" stop database >/dev/null 2>&1

DB_STATE=$([local-home-path] inspect \
  --format='{{.State.Status}}' "$DB" 2>/dev/null || echo "absent")

echo "Worgoblin database state: $DB_STATE"
echo "No authserver or worldserver was started."
echo "================================================================"
echo "END WORGOBLIN CONTROLLED-IMPORT OUTPUT"
echo "================================================================"
```

### new message 69, block 1

Raw node: `78fa0b79-8819-4d03-aab3-e6a0005b7fae`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
VANILLA_COMPOSE="$ROOT/linux/containers/vanilla-wotlk/compose.yaml"
WORGOBLIN_COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
OVERRIDE="$AUDIT/compose.db-import-worgoblin-rootless.yaml"
LOG="$AUDIT/worgoblin-db-import-$(date +%Y%m%d-%H%M%S).log"

VANILLA_DB="blaine-ac-vanilla-wotlk-database"
WORGOBLIN_DB="blaine-ac-wargoblin-database"

echo "================================================================"
echo "BEGIN WORGOBLIN CONTROLLED-IMPORT OUTPUT"
echo "================================================================"

echo "Starting the shared Vanilla auth database and Worgoblin database..."
[local-home-path] compose -f "$VANILLA_COMPOSE" up -d database >/dev/null 2>&1
[local-home-path] compose -f "$WORGOBLIN_COMPOSE" up -d database >/dev/null 2>&1

VANILLA_STATUS=""
WORGOBLIN_STATUS=""

for i in $(seq 1 60); do
  VANILLA_STATUS=$(
    [local-home-path] inspect \
      --format='{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
      "$VANILLA_DB" 2>/dev/null
  )

  WORGOBLIN_STATUS=$(
    [local-home-path] inspect \
      --format='{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
      "$WORGOBLIN_DB" 2>/dev/null
  )

  [ "$VANILLA_STATUS" = "healthy" ] &&
  [ "$WORGOBLIN_STATUS" = "healthy" ] &&
  break

  sleep 1
done

echo "Vanilla database: ${VANILLA_STATUS:-unavailable}"
echo "Worgoblin database: ${WORGOBLIN_STATUS:-unavailable}"

if [ "$VANILLA_STATUS" != "healthy" ] || [ "$WORGOBLIN_STATUS" != "healthy" ]; then
  echo
  echo "RESULT: IMPORT ABORTED — REQUIRED DATABASE NOT HEALTHY"
else
  echo
  echo "Running corrected Worgoblin importer..."
  echo "Detailed log: $LOG"

  [local-home-path] compose \
    -f "$WORGOBLIN_COMPOSE" \
    -f "$OVERRIDE" \
    run --rm --no-deps db-import >"$LOG" 2>&1

  RESULT=$?

  if [ "$RESULT" -ne 0 ]; then
    echo
    echo "RESULT: DATABASE IMPORT FAILED — code $RESULT"
    echo
    echo "== Final 40 import-log lines =="
    tail -n 40 "$LOG"
  else
    echo
    echo "RESULT: DATABASE IMPORT SUCCEEDED"
    echo
    echo "== Post-import verification =="

    [local-home-path] exec "$WORGOBLIN_DB" sh -lc '
      mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
        SELECT '\''Updater marker'\'', COUNT(*)
        FROM acore_world.updates
        WHERE name = '\''worgoblin.sql'\'';

        SELECT '\''Creature templates'\'', COUNT(*)
        FROM acore_world.creature_template
        WHERE entry IN (36613,46754,46755,55272,55273);

        SELECT '\''Rocket Barrage script'\'', COUNT(*)
        FROM acore_world.spell_script_names
        WHERE spell_id = 69041
          AND ScriptName = '\''spell_rocket_barrage'\'';

        SELECT '\''Quest 12742 mask'\'', AllowableRaces
        FROM acore_world.quest_template
        WHERE ID = 12742;

        SELECT '\''Quest 12748 mask'\'', AllowableRaces
        FROM acore_world.quest_template
        WHERE ID = 12748;

        SELECT '\''Skill 46 with both race bits'\'', COUNT(*)
        FROM acore_world.playercreateinfo_skills
        WHERE skill = 46
          AND (racemask & 256) = 256
          AND (racemask & 2048) = 2048;
      "
    ' 2>/dev/null

    echo
    echo "== Relevant importer log lines =="
    grep -Ei 'worgoblin|applied|imported|error|fatal' "$LOG" \
      | tail -n 30 || true
  fi
fi

echo
echo "Stopping both database containers..."
[local-home-path] compose -f "$WORGOBLIN_COMPOSE" stop database >/dev/null 2>&1
[local-home-path] compose -f "$VANILLA_COMPOSE" stop database >/dev/null 2>&1

echo "Vanilla database state: $(
  [local-home-path] inspect --format='{{.State.Status}}' "$VANILLA_DB" 2>/dev/null ||
  echo absent
)"
echo "Worgoblin database state: $(
  [local-home-path] inspect --format='{{.State.Status}}' "$WORGOBLIN_DB" 2>/dev/null ||
  echo absent
)"
echo "No authserver or worldserver was started."
echo "================================================================"
echo "END WORGOBLIN CONTROLLED-IMPORT OUTPUT"
echo "================================================================"
```

### new message 75, block 1

Raw node: `306e6d3c-1ae0-4f42-9cad-f1d983af9069`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
UPSTREAM="$ROOT/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin"
COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
REPORT="$AUDIT/worgoblin-dbc-runtime-audit.txt"

echo "================================================================"
echo "BEGIN WORGOBLIN DBC-RUNTIME AUDIT OUTPUT"
echo "================================================================"

if python3 - "$ROOT" "$UPSTREAM" "$COMPOSE" "$REPORT" <<'PY'
from pathlib import Path
from collections import defaultdict
import hashlib
import re
import sys

root = Path(sys.argv[1])
upstream = Path(sys.argv[2])
compose = Path(sys.argv[3])
report = Path(sys.argv[4])

def sha256(path):
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(1024 * 1024), b""):
            digest.update(chunk)
    return digest.hexdigest()

def dbc_files(base):
    results = []
    if not base.exists():
        return results

    for path in base.rglob("*"):
        if ".git" in path.parts:
            continue
        if path.is_file() and path.suffix.lower() == ".dbc":
            results.append(path)

    return sorted(results)

compose_text = compose.read_text(errors="replace") if compose.is_file() else ""
compose_lines = compose_text.splitlines()

mount_sources = []

for line in compose_lines:
    match = re.match(
        r'^\s*-\s*["\']?([^:"\']+)'
        r':/azerothcore/env/dist/data(?::[^"\']+)?["\']?\s*$',
        line,
    )
    if not match:
        continue

    source = Path(match.group(1))
    if not source.is_absolute():
        source = (compose.parent / source).resolve()

    mount_sources.append(source)

fallback = root / "linux/runtime/wargoblin/data"
if fallback.exists() and fallback not in mount_sources:
    mount_sources.append(fallback)

upstream_dbcs = dbc_files(upstream)

runtime_dbcs = []
for source in mount_sources:
    runtime_dbcs.extend(dbc_files(source))

runtime_index = defaultdict(list)
for path in runtime_dbcs:
    runtime_index[path.name.lower()].append(path)

upstream_name_index = defaultdict(list)
for path in upstream_dbcs:
    upstream_name_index[path.name.lower()].append(path)

same = 0
different = 0
missing = 0

with report.open("w") as out:
    out.write("WORGOBLIN DBC / RUNTIME AUDIT\n\n")

    out.write("COMPOSE DATA WIRING\n")
    relevant = [
        (number, line)
        for number, line in enumerate(compose_lines, 1)
        if re.search(
            r"AC_DATA_DIR|/azerothcore/env/dist/data|^\s*volumes:",
            line,
            re.I,
        )
    ]

    if relevant:
        for number, line in relevant[:40]:
            out.write(f"{number:4}: {line}\n")
    else:
        out.write("No explicit data-directory wiring found.\n")

    out.write("\nHOST DATA SOURCES\n")
    if mount_sources:
        for source in mount_sources:
            out.write(
                f"{source} :: "
                f"{'PRESENT' if source.exists() else 'ABSENT'}\n"
            )
    else:
        out.write("No host bind mount for /azerothcore/env/dist/data found.\n")

    out.write("\nDBC COUNTS\n")
    out.write(f"Upstream Worgoblin DBC files: {len(upstream_dbcs)}\n")
    out.write(f"Mounted runtime DBC files: {len(runtime_dbcs)}\n")

    duplicates = {
        name: paths
        for name, paths in upstream_name_index.items()
        if len(paths) > 1
    }

    out.write(f"Duplicate upstream DBC basenames: {len(duplicates)}\n")

    out.write("\nWORGOBLIN DBC COMPARISON\n")

    for source in upstream_dbcs:
        source_hash = sha256(source)
        candidates = runtime_index.get(source.name.lower(), [])

        matching = [
            candidate
            for candidate in candidates
            if sha256(candidate) == source_hash
        ]

        relative = source.relative_to(upstream)

        if matching:
            status = "SAME"
            same += 1
            detail = str(matching[0])
        elif candidates:
            status = "DIFFERENT"
            different += 1
            detail = str(candidates[0])
        else:
            status = "MISSING"
            missing += 1
            detail = "-"

        out.write(
            f"{status:<9} "
            f"{source.stat().st_size:>9} bytes  "
            f"{relative}  ::  {detail}\n"
        )

    if duplicates:
        out.write("\nDUPLICATE UPSTREAM BASENAMES\n")
        for name, paths in sorted(duplicates.items()):
            out.write(f"{name}\n")
            for path in paths:
                out.write(f"  {path.relative_to(upstream)}\n")

    out.write("\nSUMMARY\n")
    out.write(f"Same: {same}\n")
    out.write(f"Different: {different}\n")
    out.write(f"Missing: {missing}\n")

print(
    f"REPORT={report}\n"
    f"UPSTREAM_DBC={len(upstream_dbcs)}\n"
    f"RUNTIME_DBC={len(runtime_dbcs)}\n"
    f"SAME={same}\n"
    f"DIFFERENT={different}\n"
    f"MISSING={missing}"
)
PY
then
  echo
  echo "== Compact report =="
  sed -n '1,120p' "$REPORT"
else
  echo "RESULT: DBC-RUNTIME AUDIT FAILED"
fi

echo
echo "No files, containers, databases, or clients were modified."
echo "================================================================"
echo "END WORGOBLIN DBC-RUNTIME AUDIT OUTPUT"
echo "================================================================"
```

### new message 77, block 1

Raw node: `72656308-0c50-4483-8020-e26f6d3486da`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
SRC="$ROOT/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin/data/patch/DBFilesClient"
DST="$ROOT/linux/runtime/wargoblin/data/dbc"
STAMP="$(date +%Y%m%d-%H%M%S)"
BACKUP="$ROOT/linux/runtime/wargoblin/backups/dbc-pre-worgoblin-$STAMP"

echo "================================================================"
echo "BEGIN WORGOBLIN DBC-INSTALL OUTPUT"
echo "================================================================"

python3 - "$SRC" "$DST" "$BACKUP" <<'PY'
from pathlib import Path
import hashlib
import os
import shutil
import sys

source = Path(sys.argv[1])
destination = Path(sys.argv[2])
backup = Path(sys.argv[3])
stage = destination / f".worgoblin-stage-{backup.name.rsplit('-', 2)[-1]}"

def sha256(path: Path) -> str:
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(1024 * 1024), b""):
            digest.update(chunk)
    return digest.hexdigest()

try:
    source_files = sorted(
        path for path in source.iterdir()
        if path.is_file() and path.suffix.lower() == ".dbc"
    )

    if len(source_files) != 30:
        raise RuntimeError(
            f"Expected 30 Worgoblin DBC files; found {len(source_files)}"
        )

    missing_targets = [
        path.name for path in source_files
        if not (destination / path.name).is_file()
    ]

    if missing_targets:
        raise RuntimeError(
            "Runtime targets missing: " + ", ".join(missing_targets)
        )

    if backup.exists():
        raise RuntimeError(f"Backup path already exists: {backup}")

    backup.mkdir(parents=True)
    stage.mkdir()

    before_manifest = []
    source_manifest = []

    for src in source_files:
        target = destination / src.name
        saved = backup / src.name
        staged = stage / src.name

        shutil.copy2(target, saved)
        shutil.copy2(src, staged)

        before_manifest.append(
            f"{sha256(saved)}  {src.name}"
        )
        source_manifest.append(
            f"{sha256(src)}  {src.name}"
        )

    (backup / "SHA256SUMS.before").write_text(
        "\n".join(before_manifest) + "\n"
    )
    (backup / "SHA256SUMS.worgoblin").write_text(
        "\n".join(source_manifest) + "\n"
    )

    changed = []

    try:
        for src in source_files:
            staged = stage / src.name
            target = destination / src.name
            os.replace(staged, target)
            changed.append(src.name)
    except Exception:
        for name in changed:
            shutil.copy2(backup / name, destination / name)
        raise

    shutil.rmtree(stage)

    mismatches = []

    for src in source_files:
        target = destination / src.name
        if sha256(src) != sha256(target):
            mismatches.append(src.name)

    if mismatches:
        for src in source_files:
            shutil.copy2(backup / src.name, destination / src.name)
        raise RuntimeError(
            "Verification failed; original DBCs restored. Mismatches: "
            + ", ".join(mismatches)
        )

    print("RESULT: WORGOBLIN DBC INSTALL SUCCEEDED")
    print(f"Installed and verified: {len(source_files)} files")
    print(f"Runtime directory: {destination}")
    print(f"Original DBC backup: {backup}")
    print(f"Runtime DBC total: {len(list(destination.glob('*.dbc')))}")
    print("Shared client modified: NO")
    print("Other realm runtimes modified: NO")

except Exception as error:
    if stage.exists():
        shutil.rmtree(stage, ignore_errors=True)

    print("RESULT: WORGOBLIN DBC INSTALL FAILED")
    print(f"Reason: {error}")
PY

echo "================================================================"
echo "END WORGOBLIN DBC-INSTALL OUTPUT"
echo "================================================================"
```

### new message 79, block 1

Raw node: `65528261-b292-4e8b-bc84-9d8d1af77a98`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
VANILLA_COMPOSE="$ROOT/linux/containers/vanilla-wotlk/compose.yaml"
WORGOBLIN_COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
OVERRIDE="$AUDIT/compose.worldserver-worgoblin-test.yaml"

VANILLA_DB="blaine-ac-vanilla-wotlk-database"
AUTHSERVER="blaine-ac-vanilla-wotlk-authserver"
WORGOBLIN_DB="blaine-ac-wargoblin-database"
WORLDSERVER="blaine-ac-wargoblin-worldserver"
IMAGE="blaine-ac-wargoblin-worldserver:worgoblin-compile-test"

echo "================================================================"
echo "BEGIN WORGOBLIN ISOLATED-STARTUP OUTPUT"
echo "================================================================"

cat > "$OVERRIDE" <<'YAML'
services:
  worldserver:
    image: blaine-ac-wargoblin-worldserver:worgoblin-compile-test
    user: "0:0"
YAML

RESOLVED_IMAGE="$(
  [local-home-path] compose \
    -f "$WORGOBLIN_COMPOSE" \
    -f "$OVERRIDE" \
    config --format json 2>/dev/null |
  python3 -c '
import json, sys
try:
    print(json.load(sys.stdin)["services"]["worldserver"]["image"])
except Exception:
    print("INVALID")
'
)"

if [ "$RESOLVED_IMAGE" != "$IMAGE" ]; then
  echo "RESULT: STARTUP TEST ABORTED"
  echo "Resolved worldserver image: $RESOLVED_IMAGE"
else
  echo "Worldserver image: $RESOLVED_IMAGE"
  echo "Starting only required infrastructure..."

  [local-home-path] compose \
    -f "$VANILLA_COMPOSE" up -d database >/dev/null 2>&1

  [local-home-path] compose \
    -f "$WORGOBLIN_COMPOSE" up -d database >/dev/null 2>&1

  VANILLA_STATUS=""
  WORGOBLIN_STATUS=""

  for i in $(seq 1 60); do
    VANILLA_STATUS="$(
      [local-home-path] inspect \
        --format='{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$VANILLA_DB" 2>/dev/null
    )"

    WORGOBLIN_STATUS="$(
      [local-home-path] inspect \
        --format='{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$WORGOBLIN_DB" 2>/dev/null
    )"

    [ "$VANILLA_STATUS" = "healthy" ] &&
    [ "$WORGOBLIN_STATUS" = "healthy" ] &&
    break

    sleep 1
  done

  echo "Vanilla database: ${VANILLA_STATUS:-unavailable}"
  echo "Worgoblin database: ${WORGOBLIN_STATUS:-unavailable}"

  if [ "$VANILLA_STATUS" != "healthy" ] || [ "$WORGOBLIN_STATUS" != "healthy" ]; then
    echo "RESULT: STARTUP TEST ABORTED — DATABASE NOT HEALTHY"
  else
    [local-home-path] compose \
      -f "$VANILLA_COMPOSE" up -d authserver >/dev/null 2>&1

    sleep 5

    AUTH_STATE="$(
      [local-home-path] inspect \
        --format='{{.State.Status}}' "$AUTHSERVER" 2>/dev/null ||
      echo unavailable
    )"

    echo "Shared authserver: $AUTH_STATE"

    if [ "$AUTH_STATE" != "running" ]; then
      echo "RESULT: STARTUP TEST ABORTED — AUTHSERVER NOT RUNNING"
      [local-home-path] logs --tail 40 "$AUTHSERVER" 2>&1
    else
      echo "Starting isolated Worgoblin worldserver..."

      [local-home-path] compose \
        -f "$WORGOBLIN_COMPOSE" \
        -f "$OVERRIDE" \
        up -d --no-deps worldserver >/dev/null 2>&1

      RESULT="TIMEOUT"

      for i in $(seq 1 180); do
        WORLD_STATE="$(
          [local-home-path] inspect \
            --format='{{.State.Status}}' "$WORLDSERVER" 2>/dev/null ||
          echo absent
        )"

        if [ "$WORLD_STATE" != "running" ]; then
          RESULT="EXITED"
          break
        fi

        if ss -ltn 2>/dev/null | grep -qE '127\.0\.0\.1:8087[[:space:]]'; then
          RESULT="READY"
          break
        fi

        sleep 1
      done

      echo
      echo "Worldserver state: ${WORLD_STATE:-unknown}"
      echo "Port 8087 listening: $(
        ss -ltn 2>/dev/null | grep -qE '127\.0\.0\.1:8087[[:space:]]' &&
        echo YES || echo NO
      )"

      if [ "$RESULT" = "READY" ]; then
        echo "RESULT: WORGOBLIN ISOLATED STARTUP SUCCEEDED"
        echo
        echo "== Key startup log lines =="
        [local-home-path] logs "$WORLDSERVER" 2>&1 |
          grep -Ei \
            'worgoblin|world initialized|server is ready|listening|realm|error|fatal' |
          tail -n 40
      else
        echo "RESULT: WORGOBLIN ISOLATED STARTUP FAILED — $RESULT"
        echo
        echo "== Final 80 worldserver log lines =="
        [local-home-path] logs --tail 80 "$WORLDSERVER" 2>&1
      fi
    fi
  fi
fi

echo
echo "Stopping temporary startup-test services..."
[local-home-path] compose \
  -f "$WORGOBLIN_COMPOSE" \
  -f "$OVERRIDE" \
  stop worldserver >/dev/null 2>&1

[local-home-path] compose \
  -f "$WORGOBLIN_COMPOSE" \
  stop database >/dev/null 2>&1

[local-home-path] compose \
  -f "$VANILLA_COMPOSE" \
  stop authserver database >/dev/null 2>&1

echo "Vanilla database: $(
  [local-home-path] inspect --format='{{.State.Status}}' "$VANILLA_DB" 2>/dev/null ||
  echo absent
)"
echo "Shared authserver: $(
  [local-home-path] inspect --format='{{.State.Status}}' "$AUTHSERVER" 2>/dev/null ||
  echo absent
)"
echo "Worgoblin database: $(
  [local-home-path] inspect --format='{{.State.Status}}' "$WORGOBLIN_DB" 2>/dev/null ||
  echo absent
)"
echo "Worgoblin worldserver: $(
  [local-home-path] inspect --format='{{.State.Status}}' "$WORLDSERVER" 2>/dev/null ||
  echo absent
)"

echo "================================================================"
echo "END WORGOBLIN ISOLATED-STARTUP OUTPUT"
echo "================================================================"
```

### new message 81, block 1

Raw node: `342a2b1f-60ba-4f10-8b0b-2c4beb8c5412`. Local paths withheld where present.

```bash
echo "================================================================"
echo "BEGIN WORGOBLIN LIVE-STARTUP STATE"
echo "================================================================"

echo "Container state:"
[local-home-path] inspect \
  --format='Status={{.State.Status}} Restarting={{.State.Restarting}} ExitCode={{.State.ExitCode}} Started={{.State.StartedAt}}' \
  blaine-ac-wargoblin-worldserver 2>/dev/null \
  || echo "Worldserver container not found."

echo
echo "Port 8087:"
ss -ltn 2>/dev/null | grep '127.0.0.1:8087' \
  || echo "Not listening yet."

echo
echo "Latest worldserver log:"
[local-home-path] logs --tail 40 \
  blaine-ac-wargoblin-worldserver 2>&1

echo "================================================================"
echo "END WORGOBLIN LIVE-STARTUP STATE"
echo "================================================================"
```

### new message 85, block 1

Raw node: `05dfc815-b785-4a16-85c0-099bf6a20a8e`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
VANILLA="$ROOT/linux/containers/vanilla-wotlk/compose.yaml"
WORGOBLIN="$ROOT/linux/containers/wargoblin/compose.yaml"
OVERRIDE="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/compose.worldserver-worgoblin-test.yaml"

echo "================================================================"
echo "BEGIN WORGOBLIN STARTUP-TEST CLEANUP OUTPUT"
echo "================================================================"

# Stop only the services used by the temporary startup test.
[local-home-path] compose \
  -f "$WORGOBLIN" \
  -f "$OVERRIDE" \
  stop worldserver >/dev/null 2>&1

[local-home-path] compose \
  -f "$WORGOBLIN" \
  stop database >/dev/null 2>&1

[local-home-path] compose \
  -f "$VANILLA" \
  stop authserver database >/dev/null 2>&1

echo "Vanilla database: $(
  [local-home-path] inspect \
    --format='{{.State.Status}}' \
    blaine-ac-vanilla-wotlk-database 2>/dev/null || echo absent
)"

echo "Shared authserver: $(
  [local-home-path] inspect \
    --format='{{.State.Status}}' \
    blaine-ac-vanilla-wotlk-authserver 2>/dev/null || echo absent
)"

echo "Worgoblin database: $(
  [local-home-path] inspect \
    --format='{{.State.Status}}' \
    blaine-ac-wargoblin-database 2>/dev/null || echo absent
)"

echo "Worgoblin worldserver: $(
  [local-home-path] inspect \
    --format='{{.State.Status}}' \
    blaine-ac-wargoblin-worldserver 2>/dev/null || echo absent
)"

echo
echo "Worgoblin isolated startup result: SUCCEEDED"
echo "================================================================"
echo "END WORGOBLIN STARTUP-TEST CLEANUP OUTPUT"
echo "================================================================"
```

### new message 87, block 1

Raw node: `831202ae-138f-4380-9702-42aa93681379`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"

echo "================================================================"
echo "BEGIN WORGOBLIN PROMOTION-PREFLIGHT OUTPUT"
echo "================================================================"

for REALM in vanilla-wotlk faction-free wargoblin; do
  FILE="$ROOT/linux/containers/$REALM/compose.yaml"

  echo
  echo "== $REALM =="

  [local-home-path] compose -f "$FILE" config --format json 2>/dev/null |
    python3 -c '
import json, sys
config = json.load(sys.stdin)

for name in ("db-import", "authserver", "worldserver"):
    service = config.get("services", {}).get(name)
    if not service:
        continue

    print(
        f"{name}: "
        f"image={service.get(\"image\", \"-\")} "
        f"user={service.get(\"user\", \"IMAGE_DEFAULT\")}"
    )
'

  RUNTIME="$ROOT/linux/runtime/$REALM"

  for DIR in etc logs data; do
    [ -d "$RUNTIME/$DIR" ] &&
      stat -c "$DIR: %U:%G %u:%g %a" "$RUNTIME/$DIR"
  done
done

echo
echo "== Verified Worgoblin test images =="
[local-home-path] image inspect \
  blaine-ac-wargoblin-worldserver:worgoblin-compile-test \
  blaine-ac-wargoblin-db-import:worgoblin-test \
  --format='{{index .RepoTags 0}} | {{.Id}} | {{.Size}} bytes'

echo
echo "================================================================"
echo "END WORGOBLIN PROMOTION-PREFLIGHT OUTPUT"
echo "================================================================"
```

### new message 89, block 1

Raw node: `42ddcadb-1671-4594-99ac-f36787c3cc7d`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
RUNTIME="$ROOT/linux/runtime/wargoblin"
IMAGE="blaine-ac-wargoblin-worldserver:worgoblin-compile-test"

echo "================================================================"
echo "BEGIN WORGOBLIN ROOTLESS-OWNERSHIP REPAIR OUTPUT"
echo "================================================================"

echo "== Before =="
stat -c '%u:%g %a %n' \
  "$RUNTIME/etc" \
  "$RUNTIME/logs" \
  "$RUNTIME/data"

sudo chown -R 100999:100999 \
  "$RUNTIME/etc" \
  "$RUNTIME/logs" \
  "$RUNTIME/data"

echo
echo "== After =="
stat -c '%u:%g %a %n' \
  "$RUNTIME/etc" \
  "$RUNTIME/logs" \
  "$RUNTIME/data"

echo
echo "== Default acore-user mount test =="
[local-home-path] run --rm \
  --entrypoint /bin/sh \
  -v "$RUNTIME/etc:/azerothcore/env/dist/etc" \
  -v "$RUNTIME/logs:/azerothcore/env/dist/logs" \
  -v "$RUNTIME/data:/azerothcore/env/dist/data:ro" \
  "$IMAGE" -lc '
    id

    printf "etc write: "
    if touch /azerothcore/env/dist/etc/.permission-test 2>/dev/null; then
      rm -f /azerothcore/env/dist/etc/.permission-test
      echo SUCCESS
    else
      echo FAILED
    fi

    printf "logs write: "
    if touch /azerothcore/env/dist/logs/.permission-test 2>/dev/null; then
      rm -f /azerothcore/env/dist/logs/.permission-test
      echo SUCCESS
    else
      echo FAILED
    fi

    printf "DBC read: "
    if test -r /azerothcore/env/dist/data/dbc/ChrRaces.dbc; then
      echo SUCCESS
    else
      echo FAILED
    fi
  '

echo
echo "No containers were left running."
echo "================================================================"
echo "END WORGOBLIN ROOTLESS-OWNERSHIP REPAIR OUTPUT"
echo "================================================================"
```

### new message 91, block 1

Raw node: `850ab49d-2de1-4418-aa98-f6f46be45022`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
TMP="/tmp/worgoblin-compose-config-$$.json"

echo "================================================================"
echo "BEGIN WORGOBLIN COMPOSE-PROMOTION AUDIT OUTPUT"
echo "================================================================"

if [local-home-path] compose \
  -f "$COMPOSE" \
  config --format json > "$TMP" 2>/dev/null
then
  python3 - "$TMP" <<'PY'
import json
import sys
from pathlib import Path

config = json.loads(Path(sys.argv[1]).read_text())
services = config.get("services", {})

for name in ("database", "db-import", "worldserver"):
    service = services.get(name)

    print()
    print(f"== {name} ==")

    if not service:
        print("SERVICE ABSENT")
        continue

    print(f"image: {service.get('image', '-')}")
    print(f"user: {service.get('user', 'IMAGE_DEFAULT')}")
    print(f"restart: {service.get('restart', '-')}")
    print(f"network_mode: {service.get('network_mode', '-')}")

    build = service.get("build")
    if isinstance(build, dict):
        print(f"build context: {build.get('context', '-')}")
        print(f"build dockerfile: {build.get('dockerfile', '-')}")
        print(f"build target: {build.get('target', '-')}")
    else:
        print(f"build: {build if build is not None else '-'}")

    ports = service.get("ports", [])
    if ports:
        print("ports:")
        for port in ports:
            print(f"  {port}")

    volumes = service.get("volumes", [])
    if volumes:
        print("volumes:")
        for volume in volumes:
            if isinstance(volume, dict):
                source = volume.get("source", "-")
                target = volume.get("target", "-")
                mode = "read_only" if volume.get("read_only") else "read_write"
                print(f"  {source} -> {target} ({mode})")
            else:
                print(f"  {volume}")
PY
else
  echo "RESULT: COMPOSE CONFIG COULD NOT BE RESOLVED"
fi

rm -f "$TMP"

echo
echo "== Verified promotion candidates =="
[local-home-path] image inspect \
  blaine-ac-wargoblin-worldserver:worgoblin-compile-test \
  blaine-ac-wargoblin-db-import:worgoblin-test \
  --format='{{index .RepoTags 0}} | {{.Id}} | {{.Size}} bytes'

echo
echo "No files or containers were modified."
echo "================================================================"
echo "END WORGOBLIN COMPOSE-PROMOTION AUDIT OUTPUT"
echo "================================================================"
```

### new message 93, block 1

Raw node: `88aa56fe-7b06-47c1-b143-e0a44cd9aac6`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
STAMP="$(date +%Y%m%d-%H%M%S)"

WORLD_TEST="blaine-ac-wargoblin-worldserver:worgoblin-compile-test"
DBIMPORT_TEST="blaine-ac-wargoblin-db-import:worgoblin-test"

VERSION="34a8bd6655c0-ah1822d96072a5-wg818ab38c0b2d"
WORLD_FINAL="blaine-ac-wargoblin-worldserver:$VERSION"
DBIMPORT_FINAL="blaine-ac-wargoblin-db-import:$VERSION"

WORLD_OLD="blaine-ac-wargoblin-worldserver:34a8bd6655c0"
DBIMPORT_OLD="blaine-ac-wargoblin-db-import:34a8bd6655c0"

BACKUP="$AUDIT/compose.yaml.pre-worgoblin-promotion-$STAMP"
MANIFEST="$AUDIT/worgoblin-promotion-$STAMP.txt"
CONFIG_JSON="/tmp/worgoblin-promotion-config-$$.json"

echo "================================================================"
echo "BEGIN WORGOBLIN IMAGE-PROMOTION OUTPUT"
echo "================================================================"

STATUS="READY"

if ! [local-home-path] image inspect \
  "$WORLD_TEST" "$DBIMPORT_TEST" >/dev/null 2>&1
then
  STATUS="FAILED: verified test image missing"
fi

if [ "$STATUS" = "READY" ]; then
  cp -a "$COMPOSE" "$BACKUP"

  [local-home-path] image tag "$WORLD_TEST" "$WORLD_FINAL"
  [local-home-path] image tag "$DBIMPORT_TEST" "$DBIMPORT_FINAL"

  PATCH_RESULT="$(
    python3 - "$COMPOSE" "$WORLD_OLD" "$WORLD_FINAL" "$DBIMPORT_OLD" "$DBIMPORT_FINAL" <<'PY'
from pathlib import Path
import sys

path = Path(sys.argv[1])
world_old = sys.argv[2]
world_new = sys.argv[3]
db_old = sys.argv[4]
db_new = sys.argv[5]

text = path.read_text()

world_count = text.count(world_old)
db_count = text.count(db_old)

if world_count != 1 or db_count != 1:
    print(
        "INVALID_COUNTS world={} dbimport={}".format(
            world_count,
            db_count,
        )
    )
else:
    updated = text.replace(world_old, world_new)
    updated = updated.replace(db_old, db_new)

    temporary = path.with_suffix(path.suffix + ".promotion.tmp")
    temporary.write_text(updated)
    temporary.replace(path)

    print("PATCHED")
PY
  )"

  if [ "$PATCH_RESULT" != "PATCHED" ]; then
    cp -a "$BACKUP" "$COMPOSE"
    [local-home-path] image rm "$WORLD_FINAL" "$DBIMPORT_FINAL" \
      >/dev/null 2>&1
    STATUS="FAILED: $PATCH_RESULT"
  fi
fi

if [ "$STATUS" = "READY" ]; then
  if ! [local-home-path] compose \
    -f "$COMPOSE" \
    config --format json > "$CONFIG_JSON" 2>/dev/null
  then
    cp -a "$BACKUP" "$COMPOSE"
    [local-home-path] image rm "$WORLD_FINAL" "$DBIMPORT_FINAL" \
      >/dev/null 2>&1
    STATUS="FAILED: promoted Compose file is invalid"
  else
    VALIDATION="$(
      python3 - "$CONFIG_JSON" "$WORLD_FINAL" "$DBIMPORT_FINAL" <<'PY'
import json
import sys
from pathlib import Path

config = json.loads(Path(sys.argv[1]).read_text())
expected_world = sys.argv[2]
expected_dbimport = sys.argv[3]

services = config.get("services", {})
world = services.get("worldserver", {}).get("image")
dbimport = services.get("db-import", {}).get("image")

if world == expected_world and dbimport == expected_dbimport:
    print("VALID")
else:
    print(
        "INVALID world={} dbimport={}".format(
            world,
            dbimport,
        )
    )
PY
    )"

    if [ "$VALIDATION" != "VALID" ]; then
      cp -a "$BACKUP" "$COMPOSE"
      [local-home-path] image rm "$WORLD_FINAL" "$DBIMPORT_FINAL" \
        >/dev/null 2>&1
      STATUS="FAILED: $VALIDATION"
    fi
  fi
fi

rm -f "$CONFIG_JSON"

if [ "$STATUS" = "READY" ]; then
  {
    echo "Worgoblin permanent image promotion"
    echo "Date: $(date --iso-8601=seconds)"
    echo "Compose file: $COMPOSE"
    echo "Compose backup: $BACKUP"
    echo "Version: $VERSION"
    echo
    [local-home-path] image inspect \
      "$WORLD_FINAL" "$DBIMPORT_FINAL" \
      --format='{{index .RepoTags 0}} | {{.Id}} | {{.Created}} | {{.Size}} bytes'
    echo
    sha256sum "$COMPOSE" "$BACKUP"
  } > "$MANIFEST"

  echo "RESULT: WORGOBLIN IMAGE PROMOTION SUCCEEDED"
  echo
  echo "Permanent version: $VERSION"
  echo "Compose backup: $BACKUP"
  echo "Promotion manifest: $MANIFEST"
  echo
  echo "Resolved images:"
  [local-home-path] compose \
    -f "$COMPOSE" \
    config --format json 2>/dev/null |
  python3 -c '
import json
import sys

services = json.load(sys.stdin)["services"]
print("db-import:  " + services["db-import"]["image"])
print("worldserver: " + services["worldserver"]["image"])
'
  echo
  echo "Image identities:"
  [local-home-path] image inspect \
    "$WORLD_FINAL" "$DBIMPORT_FINAL" \
    --format='{{index .RepoTags 0}} | {{.Id}} | {{.Size}} bytes'
else
  echo "RESULT: WORGOBLIN IMAGE PROMOTION $STATUS"
  echo "The original Compose file was restored."
fi

echo
echo "No containers were started."
echo "ARAC, Ultimate, and the shared client were not modified."
echo "================================================================"
echo "END WORGOBLIN IMAGE-PROMOTION OUTPUT"
echo "================================================================"
```

### new message 97, block 1

Raw node: `52a7bdef-2b4c-461e-84ef-3a8afe96d9ed`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
BACKUP="$COMPOSE.before-worgoblin-promotion-$(date +%Y%m%d-%H%M%S)"

WORLD_TEST="blaine-ac-wargoblin-worldserver:worgoblin-compile-test"
IMPORT_TEST="blaine-ac-wargoblin-db-import:worgoblin-test"

VERSION="34a8bd6655c0-ah1822d96072a5-wg818ab38c0b2d"
WORLD_FINAL="blaine-ac-wargoblin-worldserver:$VERSION"
IMPORT_FINAL="blaine-ac-wargoblin-db-import:$VERSION"

echo "================================================================"
echo "BEGIN WORGOBLIN PROMOTION OUTPUT"
echo "================================================================"

[local-home-path] image tag "$WORLD_TEST" "$WORLD_FINAL"
[local-home-path] image tag "$IMPORT_TEST" "$IMPORT_FINAL"

cp -a "$COMPOSE" "$BACKUP"

python3 - "$COMPOSE" "$WORLD_FINAL" "$IMPORT_FINAL" <<'PY'
from pathlib import Path
import sys

path = Path(sys.argv[1])
world_image = sys.argv[2]
import_image = sys.argv[3]
text = path.read_text()

old_world = "blaine-ac-wargoblin-worldserver:34a8bd6655c0"
old_import = "blaine-ac-wargoblin-db-import:34a8bd6655c0"

if text.count(old_world) != 1 or text.count(old_import) != 1:
    raise SystemExit("ABORTED: expected image lines were not found exactly once")

text = text.replace(old_world, world_image)
text = text.replace(old_import, import_image)
path.write_text(text)
PY

if [local-home-path] compose -f "$COMPOSE" config >/dev/null 2>&1; then
  echo "RESULT: WORGOBLIN IMAGES PROMOTED"
  echo "Compose backup: $BACKUP"
  echo
  grep -E 'image: blaine-ac-wargoblin-(worldserver|db-import):' "$COMPOSE"
else
  cp -a "$BACKUP" "$COMPOSE"
  echo "RESULT: PROMOTION FAILED — COMPOSE RESTORED"
fi

echo
echo "No containers were started."
echo "================================================================"
echo "END WORGOBLIN PROMOTION OUTPUT"
echo "================================================================"
```

### new message 99, block 1

Raw node: `c00953bf-570e-402b-9f79-a3cbea29a50a`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
BAD_BACKUP="$COMPOSE.bad-double-tag-$(date +%Y%m%d-%H%M%S)"

VERSION="34a8bd6655c0-ah1822d96072a5-wg818ab38c0b2d"
WORLD="blaine-ac-wargoblin-worldserver:$VERSION"
DBIMPORT="blaine-ac-wargoblin-db-import:$VERSION"

echo "================================================================"
echo "BEGIN WORGOBLIN TAG-CORRECTION OUTPUT"
echo "================================================================"

cp -a "$COMPOSE" "$BAD_BACKUP"

python3 - "$COMPOSE" "$WORLD" "$DBIMPORT" <<'PY'
from pathlib import Path
import re
import sys

path = Path(sys.argv[1])
world = sys.argv[2]
dbimport = sys.argv[3]

text = path.read_text()

text, db_count = re.subn(
    r'(?m)^(\s*image:\s*)blaine-ac-wargoblin-db-import:\S+\s*$',
    rf'\1{dbimport}',
    text,
)

text, world_count = re.subn(
    r'(?m)^(\s*image:\s*)blaine-ac-wargoblin-worldserver:\S+\s*$',
    rf'\1{world}',
    text,
)

if db_count != 1 or world_count != 1:
    raise SystemExit(
        f"ABORTED: db-import matches={db_count}, worldserver matches={world_count}"
    )

path.write_text(text)
PY

if [local-home-path] compose -f "$COMPOSE" config >/dev/null 2>&1; then
  echo "RESULT: IMAGE TAGS CORRECTED"
  echo
  grep -E 'image: blaine-ac-wargoblin-(db-import|worldserver):' "$COMPOSE"
  echo
  echo "Bad double-tag file preserved at:"
  echo "$BAD_BACKUP"
else
  cp -a "$BAD_BACKUP" "$COMPOSE"
  echo "RESULT: CORRECTION FAILED — PREVIOUS FILE RESTORED"
fi

echo
echo "No containers were started."
echo "================================================================"
echo "END WORGOBLIN TAG-CORRECTION OUTPUT"
echo "================================================================"
```

### new message 101, block 1

Raw node: `7c563927-3441-40ef-850a-f309cce27a15`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
UPSTREAM="$ROOT/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin"
CLIENT="$ROOT/private/intake/20260716/client/imported-chromiecraft-20260716/raw"

echo "================================================================"
echo "BEGIN WORGOBLIN CLIENT-PACKAGE OUTPUT"
echo "================================================================"

echo
echo "== Existing client =="
[ -f "$CLIENT/Wow.exe" ] && echo "Wow.exe: PRESENT" || echo "Wow.exe: MISSING"
[ -d "$CLIENT/Data" ] && echo "Data directory: PRESENT" || echo "Data directory: MISSING"
du -sh "$CLIENT" 2>/dev/null

echo
echo "== Worgoblin patch payload =="
if [ -d "$UPSTREAM/data/patch" ]; then
  echo "Patch directory: PRESENT"
  du -sh "$UPSTREAM/data/patch"
  echo "Top-level contents:"
  find "$UPSTREAM/data/patch" -mindepth 1 -maxdepth 2 \
    -printf '%y %P\n' | sort | head -n 80
else
  echo "Patch directory: MISSING"
fi

echo
echo "== Executables and packaged archives in Worgoblin intake =="
find "$UPSTREAM" -type f \
  \( -iname '*.exe' -o -iname '*.mpq' -o -iname '*.zip' \
     -o -iname '*.7z' -o -iname '*.rar' \) \
  -printf '%s bytes  %P\n' | sort -n | head -n 40

echo
echo "== Installation guidance =="
grep -RniE \
  'patch-A|patch.*MPQ|Wow\.exe|signature|client.*install|Data directory' \
  "$UPSTREAM/README.md" "$UPSTREAM/data" 2>/dev/null |
  head -n 80

echo
echo "No files were modified."
echo "================================================================"
echo "END WORGOBLIN CLIENT-PACKAGE OUTPUT"
echo "================================================================"
```

### new message 103, block 1

Raw node: `35c0ce7c-8590-4244-a459-e845e9ad5975`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
SOURCE="$ROOT/private/intake/20260716/client/imported-chromiecraft-20260716/raw"
PATCH="$ROOT/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin/data/patch"
DEST="$ROOT/private/clients/worgoblin"
PARTIAL="$DEST.partial"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
LOG="$AUDIT/worgoblin-client-install-$(date +%Y%m%d-%H%M%S).log"
VERIFY="/tmp/worgoblin-client-verify-$$.txt"

echo "================================================================"
echo "BEGIN WORGOBLIN CLIENT-INSTALL OUTPUT"
echo "================================================================"

if [ -e "$DEST" ] || [ -e "$PARTIAL" ]; then
  echo "RESULT: ABORTED"
  echo "A Worgoblin client or partial copy already exists:"
  [ -e "$DEST" ] && echo "$DEST"
  [ -e "$PARTIAL" ] && echo "$PARTIAL"
elif [ ! -f "$SOURCE/Wow.exe" ] || [ ! -d "$SOURCE/Data" ]; then
  echo "RESULT: ABORTED — SOURCE CLIENT IS INCOMPLETE"
elif [ ! -d "$PATCH/DBFilesClient" ]; then
  echo "RESULT: ABORTED — WORGOBLIN PATCH PAYLOAD IS INCOMPLETE"
else
  SOURCE_BYTES="$(du -sb "$SOURCE" | awk '{print $1}')"
  PATCH_BYTES="$(du -sb "$PATCH" | awk '{print $1}')"
  AVAILABLE_BYTES="$(df -B1 --output=avail "$ROOT" | tail -n 1 | tr -d ' ')"
  REQUIRED_BYTES=$((SOURCE_BYTES + PATCH_BYTES + 2147483648))

  echo "Source client: $(du -sh "$SOURCE" | awk '{print $1}')"
  echo "Worgoblin patch: $(du -sh "$PATCH" | awk '{print $1}')"
  echo "Available space: $(df -h --output=avail "$ROOT" | tail -n 1 | tr -d ' ')"
  echo "Detailed log: $LOG"
  echo

  if [ "$AVAILABLE_BYTES" -lt "$REQUIRED_BYTES" ]; then
    echo "RESULT: ABORTED — INSUFFICIENT FREE SPACE"
  else
    mkdir -p "$(dirname "$DEST")"

    rsync -aH "$SOURCE/" "$PARTIAL/" >"$LOG" 2>&1 &
    COPY_PID=$!

    while kill -0 "$COPY_PID" 2>/dev/null; do
      sleep 30
      echo "Client copy active: $(date +%H:%M:%S)"
    done

    wait "$COPY_PID"
    COPY_RESULT=$?

    if [ "$COPY_RESULT" -ne 0 ]; then
      echo "RESULT: CLIENT COPY FAILED — code $COPY_RESULT"
      echo "Partial copy retained for diagnosis:"
      echo "$PARTIAL"
      tail -n 20 "$LOG"
    else
      echo "Base client copy completed."
      echo "Installing Data/patch-A.MPQ..."

      mkdir -p "$PARTIAL/Data/patch-A.MPQ"

      rsync -aH --delete \
        "$PATCH/" \
        "$PARTIAL/Data/patch-A.MPQ/" >>"$LOG" 2>&1

      PATCH_RESULT=$?

      if [ "$PATCH_RESULT" -ne 0 ]; then
        echo "RESULT: PATCH INSTALL FAILED — code $PATCH_RESULT"
        tail -n 20 "$LOG"
      else
        rsync -aHnci --delete \
          "$PATCH/" \
          "$PARTIAL/Data/patch-A.MPQ/" >"$VERIFY"

        SOURCE_WOW_SHA="$(sha256sum "$SOURCE/Wow.exe" | awk '{print $1}')"
        CLIENT_WOW_SHA="$(sha256sum "$PARTIAL/Wow.exe" | awk '{print $1}')"

        if [ -s "$VERIFY" ]; then
          echo "RESULT: PATCH VERIFICATION FAILED"
          head -n 20 "$VERIFY"
        elif [ "$SOURCE_WOW_SHA" != "$CLIENT_WOW_SHA" ]; then
          echo "RESULT: WOW.EXE COPY VERIFICATION FAILED"
        else
          mv "$PARTIAL" "$DEST"

          echo
          echo "RESULT: ISOLATED WORGOBLIN CLIENT CREATED"
          echo "Client: $DEST"
          echo "Client size: $(du -sh "$DEST" | awk '{print $1}')"
          echo "Patch files: $(find "$DEST/Data/patch-A.MPQ" -type f | wc -l)"
          echo "Patch size: $(du -sh "$DEST/Data/patch-A.MPQ" | awk '{print $1}')"
          echo "Wow.exe unchanged: YES"
          echo "Shared client modified: NO"

          echo
          echo "AddOns link:"
          if [ -L "$DEST/Interface/AddOns" ]; then
            readlink "$DEST/Interface/AddOns"
          else
            echo "Not a symbolic link"
          fi

          echo
          echo "Realmlist:"
          grep -hEi '^[[:space:]]*set[[:space:]]+realmlist' \
            "$DEST"/Data/*/realmlist.wtf 2>/dev/null |
            head -n 2
        fi
      fi
    fi
  fi
fi

rm -f "$VERIFY"

echo
echo "================================================================"
echo "END WORGOBLIN CLIENT-INSTALL OUTPUT"
echo "================================================================"
```

### new message 105, block 1

Raw node: `e2afda7b-e43a-4add-bbed-d8e315241d0f`. Local paths withheld where present.

```bash
CLIENT="[local-project-path]"
EXPECTED="aa63a5750d60ef16746c686b3d5e26876d98953eab08b1c026cd0faf78e88cb8"
ACTUAL="$(sha256sum "$CLIENT/Wow.exe" | awk '{print $1}')"

echo "================================================================"
echo "BEGIN WORGOBLIN WOW.EXE CHECK OUTPUT"
echo "================================================================"

echo "Wow.exe SHA-256: $ACTUAL"

if [ "$ACTUAL" = "$EXPECTED" ]; then
  echo "Clean 3.3.5.12340 executable: YES"
else
  echo "Clean 3.3.5.12340 executable: NO"
fi

echo
file "$CLIENT/Wow.exe"

echo
printf 'Wine: '
command -v wine 2>/dev/null || echo "NOT INSTALLED"

printf 'Protontricks: '
command -v protontricks 2>/dev/null || echo "NOT INSTALLED"

echo "================================================================"
echo "END WORGOBLIN WOW.EXE CHECK OUTPUT"
echo "================================================================"
```

### new message 110, block 1

Raw node: `dce344fb-3bd0-405e-a673-c848f6337173`. Withheld possible credential, private identifier, executable-patch or encoded material. Exact source retained.


### new message 112, block 1

Raw node: `b909072a-e21a-4976-9544-8d530604505c`. Local paths withheld where present.

```bash
echo "================================================================"
echo "BEGIN PROTON RUNTIME CHECK OUTPUT"
echo "================================================================"

find \
  "$HOME/.local/share/Steam/steamapps/common" \
  "$HOME/.steam/root/steamapps/common" \
  -maxdepth 3 -type f -name proton -printf '%T@ %p\n' 2>/dev/null \
  | sort -nr \
  | cut -d' ' -f2-

echo
echo "Steam compatibility directories:"
find \
  "$HOME/.local/share/Steam/steamapps/common" \
  "$HOME/.steam/root/steamapps/common" \
  -maxdepth 1 -type d \( -iname 'Proton*' -o -iname 'GE-Proton*' \) \
  -printf '%p\n' 2>/dev/null | sort

echo "================================================================"
echo "END PROTON RUNTIME CHECK OUTPUT"
echo "================================================================"
```

### new message 114, block 1

Raw node: `1605e124-3e58-499c-96d3-cafc2af8c4f8`. Withheld possible credential, private identifier, executable-patch or encoded material. Exact source retained.


### new message 116, block 1

Raw node: `f5ffd510-243f-4954-965e-6ef87baf56ac`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
CLIENT="$ROOT/private/clients/worgoblin"
VANILLA="$ROOT/linux/containers/vanilla-wotlk/compose.yaml"
WORGOBLIN="$ROOT/linux/containers/wargoblin/compose.yaml"
PROTON="$HOME/.local/share/Steam/steamapps/common/Proton - Experimental/proton"
PREFIX="$ROOT/private/runtime/proton/worgoblin-client"
CLEAN_SHA="aa63a5750d60ef16746c686b3d5e26876d98953eab08b1c026cd0faf78e88cb8"

echo "================================================================"
echo "BEGIN WORGOBLIN LOGIN LAUNCH OUTPUT"
echo "================================================================"

PATCHED_SHA="$(sha256sum "$CLIENT/Wow.exe" | awk '{print $1}')"
BACKUP_SHA="$(sha256sum "$CLIENT/Wow.exe.clean-3.3.5.12340" 2>/dev/null | awk '{print $1}')"

echo "Clean backup valid: $([ "$BACKUP_SHA" = "$CLEAN_SHA" ] && echo YES || echo NO)"
echo "Wow.exe patched: $([ "$PATCHED_SHA" != "$CLEAN_SHA" ] && echo YES || echo NO)"

if [ "$BACKUP_SHA" != "$CLEAN_SHA" ] || [ "$PATCHED_SHA" = "$CLEAN_SHA" ]; then
  echo "RESULT: ABORTED — PATCHED EXECUTABLE WAS NOT VERIFIED"
else
  echo
  echo "Starting shared authentication database and authserver..."
  [local-home-path] compose -f "$VANILLA" up -d database authserver

  echo
  echo "Starting Worgoblin database and worldserver..."
  [local-home-path] compose -f "$WORGOBLIN" up -d database worldserver

  READY="NO"

  for i in $(seq 1 90); do
    STATE="$(
      [local-home-path] inspect \
        --format='{{.State.Status}}' \
        blaine-ac-wargoblin-worldserver 2>/dev/null
    )"

    if [ "$STATE" != "running" ]; then
      break
    fi

    if [local-home-path] logs \
      blaine-ac-wargoblin-worldserver 2>&1 |
      grep -q 'worldserver-daemon.*ready'; then
      READY="YES"
      break
    fi

    sleep 1
  done

  echo
  echo "Worgoblin worldserver ready: $READY"

  if [ "$READY" = "YES" ]; then
    echo "Launching isolated Worgoblin client..."

    mkdir -p "$PREFIX"

    (
      cd "$CLIENT" || return
      exec env \
        STEAM_COMPAT_DATA_PATH="$PREFIX" \
        STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.local/share/Steam" \
        "$PROTON" run "./Wow.exe"
    ) >/tmp/worgoblin-client-launch.log 2>&1 &

    disown 2>/dev/null || true

    echo "RESULT: WORGOBLIN CLIENT LAUNCHED"
    echo "Log in with your existing shared AzerothCore account."
    echo "Select the Worgoblin realm."
  else
    echo "RESULT: WORLDSERVER DID NOT BECOME READY"
    echo
    [local-home-path] logs --tail 40 \
      blaine-ac-wargoblin-worldserver 2>&1
  fi
fi

echo "================================================================"
echo "END WORGOBLIN LOGIN LAUNCH OUTPUT"
echo "================================================================"
```

### new message 118, block 1

Raw node: `c381fc32-def0-44d9-aa7b-3974f3997c79`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
REPO="$ROOT/private/intake/20260719/mods/arac/upstream/mod-arac"
BACKUP="$ROOT/private/intake/20260719/mods/arac/upstream/mod-arac-offline.bundle"
PIN="3f605e09c656eb3b620ef2d70c7ef61808c1cfb0"

echo "================================================================"
echo "BEGIN ARAC OFFLINE-PRESERVATION OUTPUT"
echo "================================================================"

if [ ! -d "$REPO/.git" ]; then
  echo "RESULT: ARAC REPOSITORY IS MISSING"
else
  echo "Refreshing remote objects..."
  git -C "$REPO" fetch --all --tags --prune

  HEAD="$(git -C "$REPO" rev-parse HEAD)"
  echo
  echo "Current commit: $HEAD"
  echo "Expected commit: $PIN"

  echo
  echo "Repository integrity:"
  git -C "$REPO" fsck --full

  echo
  echo "Creating offline bundle..."
  git -C "$REPO" bundle create "$BACKUP" --all

  if git bundle verify "$BACKUP" >/dev/null 2>&1; then
    echo
    echo "RESULT: ARAC IS AVAILABLE OFFLINE"
    echo "Repository: $REPO"
    echo "Offline bundle: $BACKUP"
    echo "Bundle size: $(du -sh "$BACKUP" | awk '{print $1}')"
    echo "Bundle SHA-256: $(sha256sum "$BACKUP" | awk '{print $1}')"
  else
    echo "RESULT: OFFLINE BUNDLE VERIFICATION FAILED"
  fi
fi

echo "================================================================"
echo "END ARAC OFFLINE-PRESERVATION OUTPUT"
echo "================================================================"
```

### new message 120, block 1

Raw node: `1002609b-a68f-4975-a912-ef30d26f0815`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
REPO="$ROOT/private/intake/20260719/mods/arac/upstream/mod-arac"
BUNDLE="$ROOT/private/intake/20260719/mods/arac/upstream/mod-arac-offline.bundle"
PIN="3f605e09c656eb3b620ef2d70c7ef61808c1cfb0"
TEST="/tmp/arac-bundle-test-$$"

echo "================================================================"
echo "BEGIN ARAC OFFLINE-BUNDLE VALIDATION OUTPUT"
echo "================================================================"

if [ ! -f "$BUNDLE" ]; then
  echo "RESULT: BUNDLE IS MISSING"
elif ! git -C "$REPO" bundle verify "$BUNDLE" >/tmp/arac-bundle-verify-$$.log 2>&1; then
  echo "RESULT: BUNDLE VERIFICATION FAILED"
  tail -n 15 /tmp/arac-bundle-verify-$$.log
else
  rm -rf "$TEST"

  if git clone --quiet "$BUNDLE" "$TEST" 2>/tmp/arac-bundle-clone-$$.log; then
    TEST_HEAD="$(git -C "$TEST" rev-parse HEAD)"

    echo "Bundle structure: VALID"
    echo "Offline clone: SUCCESS"
    echo "Cloned commit: $TEST_HEAD"
    echo "Expected commit: $PIN"
    echo "Bundle size: $(du -sh "$BUNDLE" | awk '{print $1}')"
    echo "Bundle SHA-256: $(sha256sum "$BUNDLE" | awk '{print $1}')"

    if [ "$TEST_HEAD" = "$PIN" ]; then
      echo
      echo "RESULT: ARAC IS FULLY PRESERVED FOR OFFLINE USE"
    else
      echo
      echo "RESULT: BUNDLE VALID, BUT CLONED HEAD DIFFERS FROM PIN"
    fi
  else
    echo "RESULT: BUNDLE VERIFIED BUT OFFLINE CLONE FAILED"
    tail -n 15 /tmp/arac-bundle-clone-$$.log
  fi
fi

rm -rf "$TEST"
rm -f /tmp/arac-bundle-verify-$$.log /tmp/arac-bundle-clone-$$.log

echo "================================================================"
echo "END ARAC OFFLINE-BUNDLE VALIDATION OUTPUT"
echo "================================================================"
```

### new message 122, block 1

Raw node: `727c8ced-3edf-4f10-9b63-45f7b68afb0b`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
CLIENT="$ROOT/private/clients/worgoblin"
PATCH="$CLIENT/Data/patch-A.MPQ"
CLEAN="aa63a5750d60ef16746c686b3d5e26876d98953eab08b1c026cd0faf78e88cb8"

echo "================================================================"
echo "BEGIN WORGOBLIN CLIENT-LOAD CHECK OUTPUT"
echo "================================================================"

echo "== Executable state =="
CURRENT="$(sha256sum "$CLIENT/Wow.exe" | awk '{print $1}')"
echo "Current Wow.exe: $CURRENT"
echo "Differs from clean executable: $([ "$CURRENT" != "$CLEAN" ] && echo YES || echo NO)"

find "$CLIENT" -maxdepth 1 -type f \
  \( -iname 'Wow*.exe' -o -iname '*.bak' -o -iname '*.backup' \) \
  -printf '%f  %s bytes\n' | sort

echo
echo "== Patch structure =="
[ -d "$PATCH" ] && echo "patch-A.MPQ: PRESENT" || echo "patch-A.MPQ: MISSING"
[ -f "$PATCH/DBFilesClient/ChrRaces.dbc" ] \
  && echo "ChrRaces.dbc: CORRECT DEPTH" \
  || echo "ChrRaces.dbc: MISSING OR NESTED INCORRECTLY"

[ -d "$PATCH/Interface/GlueXML" ] \
  && echo "GlueXML: PRESENT" \
  || echo "GlueXML: MISSING"

echo "Patch files: $(find "$PATCH" -type f 2>/dev/null | wc -l)"
echo "Patch size: $(du -sh "$PATCH" 2>/dev/null | awk '{print $1}')"

echo
echo "== Custom-race interface references =="
grep -RniE 'goblin|worgen' \
  "$PATCH/Interface/GlueXML" \
  "$PATCH/Interface/GLUES" 2>/dev/null |
  head -n 30

echo
echo "== Realmlist =="
grep -hEi '^[[:space:]]*set[[:space:]]+realmlist' \
  "$CLIENT"/Data/*/realmlist.wtf 2>/dev/null |
  head -n 2

echo "================================================================"
echo "END WORGOBLIN CLIENT-LOAD CHECK OUTPUT"
echo "================================================================"
```

### new message 126, block 1

Raw node: `50231e93-7258-474d-a8c1-930f34018f73`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
BASE="$ROOT/private/intake/20260720/mods/playerbots"
UPSTREAM="$BASE/upstream"
BUNDLES="$BASE/offline-bundles"
LOGS="$BASE/logs"
METADATA="$BASE/OFFLINE-METADATA.txt"

CORE="$UPSTREAM/azerothcore-wotlk-playerbot"
MODULE="$UPSTREAM/mod-playerbots"
WIKI="$UPSTREAM/mod-playerbots-wiki"

CORE_URL="https://github.com/mod-playerbots/azerothcore-wotlk.git"
MODULE_URL="https://github.com/mod-playerbots/mod-playerbots.git"
WIKI_URL="https://github.com/mod-playerbots/mod-playerbots.wiki.git"

echo "================================================================"
echo "BEGIN PLAYERBOTS OFFLINE-DOWNLOAD OUTPUT"
echo "================================================================"

mkdir -p "$UPSTREAM" "$BUNDLES" "$LOGS"

clone_with_progress() {
  LABEL="$1"
  URL="$2"
  BRANCH="$3"
  DEST="$4"
  LOG="$5"
  PARTIAL="$DEST.partial"

  if [ -e "$DEST" ] || [ -e "$PARTIAL" ]; then
    echo "$LABEL: ABORTED — destination already exists"
    return 1
  fi

  echo
  echo "Downloading $LABEL..."
  echo "Branch: $BRANCH"
  echo "Log: $LOG"

  git clone --branch "$BRANCH" "$URL" "$PARTIAL" >"$LOG" 2>&1 &
  PID=$!

  while kill -0 "$PID" 2>/dev/null; do
    sleep 20
    printf '%s download active: %s | received: %s\n' \
      "$LABEL" \
      "$(date +%H:%M:%S)" \
      "$(du -sh "$PARTIAL" 2>/dev/null | awk '{print $1}' || echo 0)"
  done

  wait "$PID"
  RESULT=$?

  if [ "$RESULT" -ne 0 ]; then
    echo "$LABEL: DOWNLOAD FAILED — code $RESULT"
    tail -n 20 "$LOG"
    return 1
  fi

  mv "$PARTIAL" "$DEST"
  echo "$LABEL: DOWNLOAD COMPLETE"
}

STATUS="READY"

clone_with_progress \
  "Playerbots AzerothCore fork" \
  "$CORE_URL" \
  "Playerbot" \
  "$CORE" \
  "$LOGS/azerothcore-wotlk-playerbot-clone.log" \
  || STATUS="FAILED"

if [ "$STATUS" = "READY" ]; then
  clone_with_progress \
    "mod-playerbots module" \
    "$MODULE_URL" \
    "master" \
    "$MODULE" \
    "$LOGS/mod-playerbots-clone.log" \
    || STATUS="FAILED"
fi

if [ "$STATUS" = "READY" ]; then
  clone_with_progress \
    "mod-playerbots wiki" \
    "$WIKI_URL" \
    "master" \
    "$WIKI" \
    "$LOGS/mod-playerbots-wiki-clone.log" \
    || STATUS="FAILED"
fi

if [ "$STATUS" = "READY" ]; then
  echo
  echo "Initializing any repository submodules..."

  for REPO in "$CORE" "$MODULE" "$WIKI"; do
    NAME="$(basename "$REPO")"

    if ! git -C "$REPO" submodule update --init --recursive \
      >"$LOGS/$NAME-submodules.log" 2>&1
    then
      echo "$NAME: SUBMODULE DOWNLOAD FAILED"
      tail -n 20 "$LOGS/$NAME-submodules.log"
      STATUS="FAILED"
      break
    fi
  done
fi

if [ "$STATUS" = "READY" ]; then
  echo
  echo "Checking repository integrity..."

  for REPO in "$CORE" "$MODULE" "$WIKI"; do
    NAME="$(basename "$REPO")"

    if ! git -C "$REPO" fsck --full \
      >"$LOGS/$NAME-fsck.log" 2>&1
    then
      echo "$NAME: INTEGRITY CHECK FAILED"
      tail -n 20 "$LOGS/$NAME-fsck.log"
      STATUS="FAILED"
      break
    fi
  done
fi

if [ "$STATUS" = "READY" ]; then
  CORE_COMMIT="$(git -C "$CORE" rev-parse HEAD)"
  MODULE_COMMIT="$(git -C "$MODULE" rev-parse HEAD)"
  WIKI_COMMIT="$(git -C "$WIKI" rev-parse HEAD)"

  CORE_BUNDLE="$BUNDLES/azerothcore-wotlk-playerbot-$CORE_COMMIT.bundle"
  MODULE_BUNDLE="$BUNDLES/mod-playerbots-$MODULE_COMMIT.bundle"
  WIKI_BUNDLE="$BUNDLES/mod-playerbots-wiki-$WIKI_COMMIT.bundle"

  echo
  echo "Creating complete offline Git bundles..."

  git -C "$CORE" bundle create "$CORE_BUNDLE" --all \
    >"$LOGS/core-bundle.log" 2>&1 &&
  git -C "$MODULE" bundle create "$MODULE_BUNDLE" --all \
    >"$LOGS/module-bundle.log" 2>&1 &&
  git -C "$WIKI" bundle create "$WIKI_BUNDLE" --all \
    >"$LOGS/wiki-bundle.log" 2>&1

  if [ $? -ne 0 ]; then
    echo "Offline bundle creation failed."
    STATUS="FAILED"
  elif ! git -C "$CORE" bundle verify "$CORE_BUNDLE" >/dev/null 2>&1 ||
       ! git -C "$MODULE" bundle verify "$MODULE_BUNDLE" >/dev/null 2>&1 ||
       ! git -C "$WIKI" bundle verify "$WIKI_BUNDLE" >/dev/null 2>&1
  then
    echo "Offline bundle verification failed."
    STATUS="FAILED"
  fi
fi

if [ "$STATUS" = "READY" ]; then
  {
    echo "Playerbots offline development snapshot"
    echo "Created: $(date --iso-8601=seconds)"
    echo
    echo "CORE"
    echo "URL: $CORE_URL"
    echo "Required branch: Playerbot"
    echo "Commit: $CORE_COMMIT"
    echo "Repository: $CORE"
    echo "Bundle: $CORE_BUNDLE"
    echo "Bundle SHA-256: $(sha256sum "$CORE_BUNDLE" | awk '{print $1}')"
    echo
    echo "MODULE"
    echo "URL: $MODULE_URL"
    echo "Required branch: master"
    echo "Commit: $MODULE_COMMIT"
    echo "Repository: $MODULE"
    echo "Bundle: $MODULE_BUNDLE"
    echo "Bundle SHA-256: $(sha256sum "$MODULE_BUNDLE" | awk '{print $1}')"
    echo
    echo "WIKI"
    echo "URL: $WIKI_URL"
    echo "Commit: $WIKI_COMMIT"
    echo "Repository: $WIKI"
    echo "Bundle: $WIKI_BUNDLE"
    echo "Bundle SHA-256: $(sha256sum "$WIKI_BUNDLE" | awk '{print $1}')"
  } >"$METADATA"

  echo
  echo "RESULT: PLAYERBOTS FULLY PRESERVED FOR OFFLINE DEVELOPMENT"
  echo
  echo "AzerothCore Playerbot branch:"
  echo "  Commit: $CORE_COMMIT"
  echo "  Size: $(du -sh "$CORE" | awk '{print $1}')"
  echo
  echo "mod-playerbots:"
  echo "  Commit: $MODULE_COMMIT"
  echo "  Size: $(du -sh "$MODULE" | awk '{print $1}')"
  echo
  echo "Offline wiki:"
  echo "  Commit: $WIKI_COMMIT"
  echo "  Size: $(du -sh "$WIKI" | awk '{print $1}')"
  echo
  echo "Bundles:"
  du -sh "$CORE_BUNDLE" "$MODULE_BUNDLE" "$WIKI_BUNDLE"
  echo
  echo "Metadata:"
  echo "$METADATA"
else
  echo
  echo "RESULT: PLAYERBOTS OFFLINE PRESERVATION INCOMPLETE"
  echo "Review the compact failure above and logs under:"
  echo "$LOGS"
fi

echo
echo "No realm source, database, runtime, client, or container was modified."
echo "================================================================"
echo "END PLAYERBOTS OFFLINE-DOWNLOAD OUTPUT"
echo "================================================================"

unset -f clone_with_progress
```

### new message 132, block 1

Raw node: `a75f9785-e183-49d2-9fe4-ea75977ab457`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
BASE="$ROOT/private/intake/20260720/mods/ollama-chat"
REPO="$BASE/upstream/mod-ollama-chat"
BUNDLES="$BASE/offline-bundles"
LOG="$BASE/mod-ollama-chat-download.log"
METADATA="$BASE/OFFLINE-METADATA.txt"
URL="https://github.com/DustinHendrickson/mod-ollama-chat.git"

echo "================================================================"
echo "BEGIN OLLAMA-CHAT OFFLINE-DOWNLOAD OUTPUT"
echo "================================================================"

mkdir -p "$BASE/upstream" "$BUNDLES"

if [ -d "$REPO/.git" ]; then
  echo "Repository already exists; refreshing all branches and tags..."

  if git -C "$REPO" fetch --all --tags --prune --progress 2>&1 | tee "$LOG"; then
    DOWNLOAD_OK="YES"
  else
    DOWNLOAD_OK="NO"
  fi
elif [ -e "$REPO" ]; then
  echo "RESULT: ABORTED"
  echo "Destination exists but is not a Git repository:"
  echo "$REPO"
  DOWNLOAD_OK="NO"
else
  echo "Downloading mod-ollama-chat..."

  if GIT_TERMINAL_PROMPT=0 \
    git clone --progress "$URL" "$REPO" 2>&1 | tee "$LOG"
  then
    DOWNLOAD_OK="YES"
  else
    DOWNLOAD_OK="NO"
  fi
fi

if [ "$DOWNLOAD_OK" = "YES" ]; then
  echo
  echo "Downloading any submodules..."

  if git -C "$REPO" submodule update --init --recursive --progress; then
    COMMIT="$(git -C "$REPO" rev-parse HEAD)"
    BRANCH="$(git -C "$REPO" branch --show-current)"
    DESCRIBE="$(git -C "$REPO" describe --tags --always 2>/dev/null)"
    BUNDLE="$BUNDLES/mod-ollama-chat-$COMMIT.bundle"

    echo
    echo "Checking repository integrity..."

    if git -C "$REPO" fsck --full &&
       git -C "$REPO" bundle create "$BUNDLE" --all &&
       git -C "$REPO" bundle verify "$BUNDLE" >/dev/null 2>&1
    then
      {
        echo "mod-ollama-chat offline development snapshot"
        echo "Created: $(date --iso-8601=seconds)"
        echo "URL: $URL"
        echo "Branch: $BRANCH"
        echo "Commit: $COMMIT"
        echo "Describe: $DESCRIBE"
        echo "Repository: $REPO"
        echo "Bundle: $BUNDLE"
        echo "Repository license:"
        git -C "$REPO" show HEAD:LICENSE 2>/dev/null | head -n 3
        echo "Bundle SHA-256: $(sha256sum "$BUNDLE" | awk '{print $1}')"
      } > "$METADATA"

      echo
      echo "RESULT: OLLAMA-CHAT FULLY PRESERVED FOR OFFLINE DEVELOPMENT"
      echo "Branch: ${BRANCH:-detached}"
      echo "Commit: $COMMIT"
      echo "Version: $DESCRIBE"
      echo "Repository size: $(du -sh "$REPO" | awk '{print $1}')"
      echo "Bundle size: $(du -sh "$BUNDLE" | awk '{print $1}')"
      echo "Bundle SHA-256: $(sha256sum "$BUNDLE" | awk '{print $1}')"
      echo "Metadata: $METADATA"
    else
      echo
      echo "RESULT: REPOSITORY DOWNLOADED, BUT OFFLINE BUNDLE FAILED"
    fi
  else
    echo
    echo "RESULT: REPOSITORY DOWNLOADED, BUT SUBMODULE DOWNLOAD FAILED"
  fi
else
  echo
  echo "RESULT: OLLAMA-CHAT DOWNLOAD FAILED"
  tail -n 20 "$LOG" 2>/dev/null
fi

echo
echo "No realm source, database, runtime, client, or container was modified."
echo "================================================================"
echo "END OLLAMA-CHAT OFFLINE-DOWNLOAD OUTPUT"
echo "================================================================"
```

### new message 136, block 1

Raw node: `ac659a9a-8b26-4089-af58-f29016f392d6`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
BASE="$ROOT/private/intake/20260720/mods/playerbots"

echo "================================================================"
echo "BEGIN PLAYERBOTS DOWNLOAD-STATE OUTPUT"
echo "================================================================"

echo "Active download processes:"
pgrep -af 'git clone.*playerbot|git.*mod-playerbots|playerbots offline' \
  || echo "NONE"

echo
echo "Local repositories:"
for NAME in \
  azerothcore-wotlk-playerbot \
  mod-playerbots \
  mod-playerbots-wiki
do
  REPO="$BASE/upstream/$NAME"

  if [ -d "$REPO/.git" ]; then
    echo "$NAME: PRESENT | $(git -C "$REPO" rev-parse --short=12 HEAD 2>/dev/null)"
  elif [ -e "$REPO.partial" ]; then
    echo "$NAME: PARTIAL"
  else
    echo "$NAME: ABSENT"
  fi
done

echo
echo "Offline bundles:"
find "$BASE/offline-bundles" -maxdepth 1 -type f -name '*.bundle' \
  -printf '%f | %s bytes\n' 2>/dev/null \
  || true

echo
echo "Metadata:"
[ -f "$BASE/OFFLINE-METADATA.txt" ] \
  && echo "PRESENT" \
  || echo "ABSENT"

echo "================================================================"
echo "END PLAYERBOTS DOWNLOAD-STATE OUTPUT"
echo "================================================================"
```

### new message 142, block 1

Raw node: `20e35537-ad37-4d00-82d8-5177d94b2e7f`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
CLIENT="$ROOT/private/clients/worgoblin"
GLUE="$CLIENT/Data/patch-A.MPQ/Interface/GlueXML/GlueStrings.lua"
BACKUP="$GLUE.before-load-test"
PROTON="$HOME/.local/share/Steam/steamapps/common/Proton - Experimental/proton"
PREFIX="$ROOT/private/runtime/proton/worgoblin-client"

echo "================================================================"
echo "BEGIN WORGOBLIN CLIENT-PATCH LOAD TEST"
echo "================================================================"

if [ ! -f "$GLUE" ]; then
  echo "RESULT: ABORTED — GlueStrings.lua is missing"
elif [ ! -f "$CLIENT/Wow.exe" ]; then
  echo "RESULT: ABORTED — isolated Wow.exe is missing"
else
  [ -f "$BACKUP" ] || cp -p "$GLUE" "$BACKUP"

  sed -i '/WORGOBLIN PATCH ACTIVE/d' "$GLUE"
  printf '\nLOGIN = "WORGOBLIN PATCH ACTIVE";\n' >> "$GLUE"

  echo "Launching this exact client:"
  echo "$CLIENT/Wow.exe"
  echo
  echo "Check the login button text."

  (
    cd "$CLIENT" || return
    exec env \
      STEAM_COMPAT_DATA_PATH="$PREFIX" \
      STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.local/share/Steam" \
      "$PROTON" run "./Wow.exe"
  ) >/tmp/worgoblin-patch-load-test.log 2>&1 &

  disown 2>/dev/null || true

  echo "RESULT: ISOLATED CLIENT LAUNCHED"
  echo "Expected login-button text: WORGOBLIN PATCH ACTIVE"
fi

echo "================================================================"
echo "END WORGOBLIN CLIENT-PATCH LOAD TEST"
echo "================================================================"
```

### new message 150, block 1

Raw node: `05dd787d-371b-4a35-8187-53a27167cf0a`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
CLIENT="$ROOT/private/clients/worgoblin"
GLUE="$CLIENT/Data/patch-A.MPQ/Interface/GlueXML/GlueStrings.lua"
PROTON="$HOME/.local/share/Steam/steamapps/common/Proton - Experimental/proton"
PREFIX="$ROOT/private/runtime/proton/worgoblin-client"

echo "================================================================"
echo "BEGIN WORGOBLIN CLIENT-PATCH TEST OUTPUT"
echo "================================================================"

if [ ! -f "$GLUE" ]; then
  echo "RESULT: patch GlueStrings.lua is missing"
elif [ ! -f "$CLIENT/Wow.exe" ]; then
  echo "RESULT: isolated Worgoblin Wow.exe is missing"
else
  [ -f "$GLUE.before-load-test" ] || cp -p "$GLUE" "$GLUE.before-load-test"

  sed -i '/WORGOBLIN PATCH ACTIVE/d' "$GLUE"
  printf '\nLOGIN = "WORGOBLIN PATCH ACTIVE";\n' >> "$GLUE"

  (
    cd "$CLIENT" || return
    env \
      STEAM_COMPAT_DATA_PATH="$PREFIX" \
      STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.local/share/Steam" \
      "$PROTON" run "./Wow.exe"
  ) >/tmp/worgoblin-client-patch-test.log 2>&1 &

  disown 2>/dev/null || true

  echo "RESULT: isolated Worgoblin client launched"
  echo "Look at the login button in the game window."
  echo "It should say: WORGOBLIN PATCH ACTIVE"
fi

echo "================================================================"
echo "END WORGOBLIN CLIENT-PATCH TEST OUTPUT"
echo "================================================================"
```

### new message 152, block 1

Raw node: `e53db70c-cc4d-45d8-b661-41e8065aea52`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
SOURCE="$ROOT/private/intake/20260716/client/imported-chromiecraft-20260716/raw"
CLIENT="$ROOT/private/clients/worgoblin"

echo "================================================================"
echo "BEGIN INTERFACE-MPQ DIAGNOSIS OUTPUT"
echo "================================================================"

for LABEL in "WORKING SOURCE:$SOURCE" "WORGOBLIN CLIENT:$CLIENT"; do
  NAME="${LABEL%%:*}"
  DIR="${LABEL#*:}"

  echo
  echo "== $NAME =="

  echo "Data directory:"
  stat -c '%u:%g %a %n' "$DIR/Data" 2>/dev/null || echo "MISSING"

  echo
  echo "Interface MPQ matches:"
  find "$DIR/Data" -maxdepth 2 \
    \( -type f -o -type l \) \
    -iname 'interface*.mpq' \
    -printf '%y  %P  %s bytes\n' 2>/dev/null \
    | sort

  echo
  echo "Core root-level MPQs:"
  find "$DIR/Data" -maxdepth 1 -type f \
    -printf '%f\n' 2>/dev/null \
    | grep -Ei '^(common|common-2|expansion|lichking|interface|patch[^/]*)\.mpq$' \
    | sort

  echo
  echo "Readable interface archives:"
  while IFS= read -r -d '' FILE; do
    printf '%s | ' "${FILE#"$DIR/"}"

    if dd if="$FILE" of=/dev/null bs=4096 count=1 status=none 2>/dev/null; then
      echo "READABLE | $(sha256sum "$FILE" | awk '{print $1}')"
    else
      echo "UNREADABLE"
    fi
  done < <(
    find "$DIR/Data" -maxdepth 2 -type f \
      -iname 'interface*.mpq' -print0 2>/dev/null
  )
done

echo
echo "== Worgoblin executable files =="
find "$CLIENT" -maxdepth 1 -type f \
  \( -iname 'Wow*.exe' -o -iname '*.bak' -o -iname '*.backup' \) \
  -printf '%f  %s bytes\n' 2>/dev/null |
  sort

echo
echo "No files or servers were modified."
echo "================================================================"
echo "END INTERFACE-MPQ DIAGNOSIS OUTPUT"
echo "================================================================"
```

### new message 156, block 1

Raw node: `72c787bb-634d-4209-9163-dcb8ab48c9de`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"

echo "================================================================"
echo "BEGIN AI-GOVERNANCE PREFLIGHT OUTPUT"
echo "================================================================"

echo
echo "== Git repositories near project root =="
find "$ROOT" -maxdepth 4 -type d -name .git \
  -printf '%h\n' 2>/dev/null |
  sort |
  head -n 30

echo
echo "== Existing governance and architecture documents =="
find "$ROOT" -maxdepth 5 -type f \
  \( -iname 'README*' \
     -o -iname '*governance*' \
     -o -iname '*architecture*' \
     -o -iname '*policy*' \
     -o -iname '*decision*' \
     -o -iname '*principle*' \) \
  ! -path '*/.git/*' \
  ! -path '*/private/intake/*' \
  ! -path '*/linux/runtime/*' \
  ! -path '*/linux/databases/*' \
  ! -path '*/linux/builds/*' \
  -printf '%p\n' 2>/dev/null |
  sort |
  head -n 80

echo
echo "== Existing AI-related governance references =="
grep -RIlE \
  'AI governance|artificial intelligence|LLM|Ollama|model provider|human oversight|auditability' \
  "$ROOT" \
  --include='*.md' \
  --include='*.txt' \
  --exclude-dir=.git \
  --exclude-dir=intake \
  --exclude-dir=runtime \
  --exclude-dir=databases \
  --exclude-dir=builds \
  2>/dev/null |
  sort |
  head -n 40

echo
echo "No files were modified."
echo "================================================================"
echo "END AI-GOVERNANCE PREFLIGHT OUTPUT"
echo "================================================================"
```

### new message 158, block 1

Raw node: `e5753616-1d36-4fae-a300-9e59222ce030`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
POLICY="$ROOT/docs/governance/ai-integration-model-and-agent-governance.md"
INDEX="$ROOT/GOVERNANCE.md"
BACKUP="$ROOT/GOVERNANCE.md.before-ai-governance-$(date +%Y%m%d-%H%M%S)"

echo "================================================================"
echo "BEGIN AI-GOVERNANCE CREATION OUTPUT"
echo "================================================================"

python3 - "$POLICY" "$INDEX" "$BACKUP" <<'PY'
from pathlib import Path
from datetime import datetime
import shutil
import sys

policy = Path(sys.argv[1])
index = Path(sys.argv[2])
backup = Path(sys.argv[3])

if policy.exists():
    raise SystemExit(f"ABORTED: policy already exists: {policy}")

if not index.is_file():
    raise SystemExit(f"ABORTED: governance index is missing: {index}")

content = """# AI Integration, Model, and Agent Governance

**Status:** Active  
**Authority:** Project owner and designated operators  
**Scope:** All AzerothCore realms, modules, tools, launchers, control-plane services, Playerbots integrations, NPC systems, and future AI-assisted modifications

## Purpose

This policy establishes the architectural and operational boundary for integrating artificial intelligence into the AzerothCore system.

The system may use AI for dialogue, roleplay, planning, recommendations, content generation, intent interpretation, testing, diagnostics, and other explicitly authorized capabilities. AI does not become an implicit authority over deterministic gameplay, infrastructure, databases, security, or governance.

Ollama and `mod-ollama-chat` are initial implementations, not permanent architectural dependencies.

## Governing principles

### 1. Human authority

The project owner retains final authority over:

- realm creation, promotion, modification, and deletion;
- server and database lifecycle operations;
- gameplay policy;
- model selection;
- capability approval;
- data retention;
- external network access;
- acceptance or rejection of AI-generated actions.

An AI-generated statement, plan, command, or intent is not authorization by itself.

### 2. Deterministic gameplay remains authoritative

Core AzerothCore logic, validated module logic, database constraints, and explicit server configuration remain authoritative.

AI may supplement gameplay but must not silently replace deterministic systems responsible for:

- combat resolution;
- loot generation;
- character state;
- authentication;
- permissions;
- economy integrity;
- database migrations;
- realm compatibility;
- security controls.

Playerbots combat and dungeon behavior remains governed by Playerbots code. An LLM may provide dialogue, personality, memory, or recommendations without becoming the combat authority.

### 3. Provider-neutral integration

Mods must not be permanently coupled to one model vendor or runtime.

AI-capable modules should use a governed adapter boundary supporting interchangeable providers such as:

- local Ollama;
- a future private blAIne AI service;
- another explicitly approved local inference runtime;
- an external provider only when separately authorized.

Ollama is the first reference adapter. It is not the system architecture.

### 4. Local-first and private-by-default

AI processing must remain local unless the project owner explicitly authorizes an external service.

Without explicit authorization:

- prompts must not leave the controlled environment;
- chat, character, account, database, and operational data must not be transmitted externally;
- telemetry must remain disabled;
- external model APIs must remain unconfigured;
- secrets must never be included in prompts or logs.

### 5. Explicit capability manifests

Every AI-enabled module or service must declare what it may:

- read;
- remember;
- generate;
- recommend;
- request;
- modify;
- execute.

Capabilities not explicitly granted are prohibited.

Dialogue-only integrations are read/generate systems. They do not gain database, GM-command, filesystem, process-control, or realm-control authority merely because they can interpret natural language.

### 6. Action validation boundary

AI output must be treated as untrusted proposed intent until validated.

Any AI-requested action affecting gameplay or infrastructure must pass through deterministic validation that checks:

- actor identity and authorization;
- realm and character scope;
- allowed action type;
- parameter bounds;
- current state;
- compatibility;
- rate limits;
- rollback requirements;
- audit requirements.

AI must never directly:

- execute arbitrary shell commands;
- write directly to AzerothCore databases;
- issue unrestricted GM commands;
- modify Compose files;
- start or stop realms;
- alter authentication;
- install modules;
- overwrite client assets.

Those actions require an approved deterministic interface and explicit capability.

### 7. Realm and character isolation

AI state is realm-local by default.

Character memory is character-local by default. Party, guild, account, or cross-realm memory requires an explicit policy and compatibility decision.

No AI module may create undeclared live synchronization between realms.

Worgoblin, ARAC, Faction Free, Vanilla, Ultimate, and future realms must retain independent AI capability declarations.

### 8. Model and prompt provenance

Every deployed AI configuration must identify:

- provider;
- model name;
- model version or digest when available;
- quantization;
- context limit;
- prompt-template version;
- module version;
- configuration version;
- source and license;
- date approved;
- realms where approved.

Changing the model or material prompt behavior is a governed version change, not an invisible implementation detail.

### 9. Auditability

AI-enabled actions and material dialogue events should be auditable at a level appropriate to their risk.

High-risk records must include:

- timestamp;
- realm;
- originating module;
- player, bot, character, or NPC identifier;
- provider and model identity;
- prompt-template version;
- requested capability;
- generated result or action proposal;
- validator decision;
- execution result;
- failure or fallback condition.

Secrets and unnecessarily sensitive content must be excluded or redacted.

### 10. Fail-safe operation

AI availability must not be required for core realm operation unless a realm is explicitly designed and approved around that dependency.

When the AI provider is unavailable, overloaded, invalid, or times out:

- gameplay must continue;
- Playerbots combat must continue using deterministic behavior;
- dialogue must fall back to scripted behavior, silence, or another declared fallback;
- requests must fail closed rather than gain additional authority;
- the worldserver must not wait indefinitely.

### 11. Resource governance

Each deployment must have explicit limits for:

- model memory;
- total system memory;
- context size;
- concurrent requests;
- request queue depth;
- timeout;
- response length;
- generation frequency;
- log growth;
- CPU or GPU utilization.

On the Steam Deck, AI testing must normally use one active realm and a small local model. `llama3.2:1b` is the initial reference model for Ollama Chat testing, not a permanent mandate.

Resource exhaustion must not be allowed to destabilize databases, authserver, worldserver, the desktop session, or realm-control services.

### 12. Security and prompt-injection resistance

Player chat, addon messages, NPC text, imported data, and model output are untrusted inputs.

Natural-language content must not be able to:

- expand its own capabilities;
- override governance;
- expose secrets;
- bypass permission checks;
- invoke tools outside its manifest;
- change system prompts or policies;
- cross realm boundaries;
- cause arbitrary code execution.

Deterministic authorization must occur outside the model.

### 13. Licensing and provenance

AI modules, models, datasets, prompt packs, and generated assets must comply with project provenance and licensing policy.

Before deployment, preserve:

- upstream repository;
- pinned commit or release;
- license;
- model source;
- model license;
- offline recovery artifact where practical;
- integration notes;
- compatibility findings.

### 14. AI-mod integration contract

Future AI-enabled mods should depend on a shared AI adapter contract rather than implementing provider calls independently.

The contract should provide:

- provider health;
- model identity;
- bounded generation requests;
- cancellation and timeout;
- structured response support;
- capability identity;
- realm and actor context;
- audit hooks;
- deterministic fallback;
- resource accounting.

This permits a future private blAIne AI implementation to replace Ollama without rewriting every mod.

## Capability risk classes

### Class A — Dialogue only

May generate non-authoritative dialogue or roleplay. No state mutation.

Examples:

- Playerbot conversation;
- NPC ambient chatter;
- personality and memory summaries.

### Class B — Advisory

May analyze state and recommend actions. Execution requires the player or operator.

Examples:

- dungeon strategy suggestions;
- build recommendations;
- diagnostics;
- proposed configuration changes.

### Class C — Validated gameplay actions

May request predefined gameplay actions through deterministic validation.

Examples:

- selecting an approved bot strategy;
- requesting a permitted companion command;
- choosing from bounded dialogue outcomes.

Requires an explicit capability manifest and audit trail.

### Class D — Privileged operations

Includes database writes, GM authority, filesystem modification, process control, authentication changes, module installation, and realm lifecycle control.

AI receives no direct Class D authority. Such operations require separate operator authorization and deterministic tooling.

## Initial governed implementation

The initial experimental implementation consists of:

- the Playerbots AzerothCore fork;
- `mod-playerbots`;
- `mod-ollama-chat`;
- a local Ollama provider;
- `llama3.2:1b` as the first Steam Deck resource-profile candidate.

This implementation is experimental until separately integrated, compiled, validated, resource-tested, and promoted.

Its initial permitted capability is Class A dialogue only.

## Deployment gate

An AI integration may be promoted only after:

1. provenance and licensing are recorded;
2. source and required dependencies are preserved;
3. capability class is declared;
4. realm scope is declared;
5. deterministic fallback is verified;
6. resource limits are established;
7. privacy and network behavior are validated;
8. failure behavior is tested;
9. rollback is documented;
10. the project owner approves promotion.

## Prohibited assumptions

No module may assume that:

- Ollama is always installed;
- a GPU is present;
- internet access exists;
- all realms share AI memory;
- all models follow instructions reliably;
- generated text is factually correct;
- generated actions are safe;
- an AI response grants authorization.

## Governance outcome

AI is a replaceable, bounded, observable subsystem operating under explicit human authority. It may enrich the AzerothCore experience without becoming an uncontrolled dependency or bypassing deterministic governance.
"""

policy.parent.mkdir(parents=True, exist_ok=True)
policy.write_text(content, encoding="utf-8")

shutil.copy2(index, backup)

link = "- [AI Integration, Model, and Agent Governance](docs/governance/ai-integration-model-and-agent-governance.md)"
index_text = index.read_text(encoding="utf-8")

if link not in index_text:
    addition = (
        "\n\n## AI integration governance\n\n"
        f"{link}\n"
    )
    index.write_text(index_text.rstrip() + addition, encoding="utf-8")

print("RESULT: AI GOVERNANCE POLICY CREATED")
print(f"Policy: {policy}")
print(f"Index updated: {index}")
print(f"Index backup: {backup}")
PY

RESULT=$?

echo
if [ "$RESULT" -eq 0 ]; then
  echo "== Validation =="
  git -C "$ROOT" diff --check &&
  echo "Git diff check: PASS" ||
  echo "Git diff check: FAILED"

  echo
  echo "== Changed files =="
  git -C "$ROOT" status --short

  echo
  echo "== Diff summary =="
  git -C "$ROOT" diff --stat
else
  echo "RESULT: AI GOVERNANCE CREATION FAILED"
fi

echo
echo "No realm, model, database, runtime, or client was modified."
echo "================================================================"
echo "END AI-GOVERNANCE CREATION OUTPUT"
echo "================================================================"
```

### new message 160, block 1

Raw node: `2697fda8-a7c2-4074-94ad-a831e3e9ff24`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
GOV="$ROOT/governance"
POLICY="docs/governance/ai-integration-model-and-agent-governance.md"
BACKUP="$(find "$GOV" -maxdepth 1 -type f \
  -name 'GOVERNANCE.md.before-ai-governance-*' \
  -printf '%T@ %p\n' 2>/dev/null |
  sort -nr | head -n 1 | cut -d' ' -f2-)"
ARCHIVE="$ROOT/private/intake/20260720/governance/backups"

echo "================================================================"
echo "BEGIN AI-GOVERNANCE COMMIT OUTPUT"
echo "================================================================"

if [ ! -f "$GOV/$POLICY" ]; then
  echo "RESULT: ABORTED — AI governance policy is missing"
elif [ ! -f "$GOV/GOVERNANCE.md" ]; then
  echo "RESULT: ABORTED — governance index is missing"
else
  if [ -n "$BACKUP" ] && [ -f "$BACKUP" ]; then
    mkdir -p "$ARCHIVE"
    mv "$BACKUP" "$ARCHIVE/"
    echo "Temporary backup archived outside Git:"
    echo "$ARCHIVE/$(basename "$BACKUP")"
    echo
  fi

  STATUS="$(
    git -C "$GOV" status --short \
      -- GOVERNANCE.md "$POLICY"
  )"

  echo "Intended changes:"
  printf '%s\n' "$STATUS"
  echo

  if ! git -C "$GOV" diff --check; then
    echo "RESULT: ABORTED — Git diff validation failed"
  else
    git -C "$GOV" add GOVERNANCE.md "$POLICY"

    if git -C "$GOV" commit \
      -m "governance: establish AI integration policy"
    then
      echo
      echo "RESULT: AI GOVERNANCE COMMITTED"
      echo "Commit: $(git -C "$GOV" rev-parse HEAD)"
      echo
      echo "Repository status:"
      git -C "$GOV" status --short
    else
      echo
      echo "RESULT: COMMIT FAILED"
      echo "The intended files remain staged."
    fi
  fi
fi

echo "================================================================"
echo "END AI-GOVERNANCE COMMIT OUTPUT"
echo "================================================================"
```

### new message 163, block 1

Raw node: `add3b824-3fec-4512-ba99-da3d33aec211`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"

echo "================================================================"
echo "BEGIN GIT PUSH-PREFLIGHT OUTPUT"
echo "================================================================"

find "$ROOT" -maxdepth 4 -type d -name .git -printf '%h\n' 2>/dev/null |
sort |
while IFS= read -r REPO; do
  NAME="${REPO#"$ROOT"/}"

  echo
  echo "== $NAME =="

  BRANCH="$(git -C "$REPO" branch --show-current 2>/dev/null)"
  [ -n "$BRANCH" ] || BRANCH="DETACHED"

  echo "Branch: $BRANCH"
  echo "HEAD: $(git -C "$REPO" rev-parse --short=12 HEAD 2>/dev/null)"

  REMOTE="$(git -C "$REPO" remote get-url origin 2>/dev/null)"
  if [ -n "$REMOTE" ]; then
    echo "Origin: $REMOTE"

    git -C "$REPO" fetch origin --prune --quiet 2>/dev/null \
      && echo "Fetch: SUCCESS" \
      || echo "Fetch: FAILED"
  else
    echo "Origin: NONE"
  fi

  UPSTREAM="$(git -C "$REPO" rev-parse --abbrev-ref '@{upstream}' 2>/dev/null)"

  if [ -n "$UPSTREAM" ]; then
    COUNTS="$(git -C "$REPO" rev-list --left-right --count "$UPSTREAM...HEAD")"
    BEHIND="$(printf '%s' "$COUNTS" | awk '{print $1}')"
    AHEAD="$(printf '%s' "$COUNTS" | awk '{print $2}')"

    echo "Upstream: $UPSTREAM"
    echo "Ahead: $AHEAD"
    echo "Behind: $BEHIND"

    if [ "$AHEAD" -gt 0 ]; then
      echo "Unpushed commits:"
      git -C "$REPO" log \
        --oneline \
        --no-decorate \
        "$UPSTREAM..HEAD" |
      head -n 10
    fi
  else
    echo "Upstream: NONE"
  fi

  STATUS="$(git -C "$REPO" status --short 2>/dev/null)"

  if [ -n "$STATUS" ]; then
    echo "Working tree changes:"
    printf '%s\n' "$STATUS" | head -n 20
  else
    echo "Working tree: CLEAN"
  fi
done

echo
echo "================================================================"
echo "END GIT PUSH-PREFLIGHT OUTPUT"
echo "================================================================"
```

### new message 165, block 1

Raw node: `360c1d45-deaf-45d5-9e27-90e90f6e1f2f`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
ADDONS="$ROOT/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns"
BASE="$ROOT/private/intake/20260720/client-tools/consoleport"
DOWNLOADS="$BASE/downloads"
STAGE="$BASE/stage"
BACKUPS="$BASE/backups"
WOWPADX="$ROOT/private/tools/wowpadx/1.0.0"
STAMP="$(date +%Y%m%d-%H%M%S)"

echo "================================================================"
echo "BEGIN CONSOLEPORTLK INSTALL OUTPUT"
echo "================================================================"

mkdir -p "$DOWNLOADS" "$STAGE" "$BACKUPS" "$WOWPADX"

CP_API="https://api.github.com/repos/leoaviana/ConsolePortLK/releases/tags/1.4.0"
WP_API="https://api.github.com/repos/leoaviana/WoWpadX/releases/tags/1.0.0"

curl -fL --retry 3 "$CP_API" -o "$DOWNLOADS/ConsolePortLK-1.4.0-release.json"
curl -fL --retry 3 "$WP_API" -o "$DOWNLOADS/WoWpadX-1.0.0-release.json"

CP_URL="$(
  python3 - "$DOWNLOADS/ConsolePortLK-1.4.0-release.json" <<'PY'
import json, sys
data = json.load(open(sys.argv[1]))
for asset in data.get("assets", []):
    name = asset.get("name", "")
    if name.lower().endswith(".zip") and "source" not in name.lower():
        print(asset["browser_download_url"])
        break
PY
)"

WP_URL="$(
  python3 - "$DOWNLOADS/WoWpadX-1.0.0-release.json" <<'PY'
import json, sys
data = json.load(open(sys.argv[1]))
for asset in data.get("assets", []):
    name = asset.get("name", "")
    if name.lower().endswith(".zip") and "x64" in name.lower():
        print(asset["browser_download_url"])
        break
PY
)"

if [ -z "$CP_URL" ] || [ -z "$WP_URL" ]; then
  echo "RESULT: FAILED — release ZIP URL could not be resolved"
else
  curl -fL --retry 3 "$CP_URL" -o "$DOWNLOADS/ConsolePortLK-1.4.0.zip"
  curl -fL --retry 3 "$WP_URL" -o "$DOWNLOADS/WoWpadX-1.0.0-x64.zip"

  if unzip -tq "$DOWNLOADS/ConsolePortLK-1.4.0.zip" >/dev/null &&
     unzip -tq "$DOWNLOADS/WoWpadX-1.0.0-x64.zip" >/dev/null; then

    rm -rf "$STAGE/ConsolePortLK-1.4.0"
    mkdir -p "$STAGE/ConsolePortLK-1.4.0"
    unzip -q "$DOWNLOADS/ConsolePortLK-1.4.0.zip" \
      -d "$STAGE/ConsolePortLK-1.4.0"

    mapfile -t CP_DIRS < <(
      find "$STAGE/ConsolePortLK-1.4.0" \
        -type f -name '*.toc' -printf '%h\n' |
      sort -u |
      grep '/ConsolePort[^/]*$'
    )

    if [ "${#CP_DIRS[@]}" -eq 0 ]; then
      echo "RESULT: FAILED — no ConsolePort addon folders found"
    else
      mkdir -p "$BACKUPS/$STAMP"

      for SRC in "${CP_DIRS[@]}"; do
        NAME="$(basename "$SRC")"

        if [ -e "$ADDONS/$NAME" ]; then
          mv "$ADDONS/$NAME" "$BACKUPS/$STAMP/$NAME"
        fi

        cp -a "$SRC" "$ADDONS/$NAME"
      done

      rm -rf "$WOWPADX"/*
      unzip -q "$DOWNLOADS/WoWpadX-1.0.0-x64.zip" -d "$WOWPADX"

      echo
      echo "Installed ConsolePort folders:"
      find "$ADDONS" -maxdepth 1 -mindepth 1 -type d \
        -name 'ConsolePort*' -printf '%f\n' |
      sort

      echo
      echo "WoWpadX executable:"
      find "$WOWPADX" -type f -iname 'WoWpadX.exe' -printf '%p\n'

      echo
      echo "Archive checksums:"
      sha256sum \
        "$DOWNLOADS/ConsolePortLK-1.4.0.zip" \
        "$DOWNLOADS/WoWpadX-1.0.0-x64.zip"

      echo
      echo "RESULT: CONSOLEPORTLK AND WOWPADX INSTALLED"
    fi
  else
    echo "RESULT: FAILED — one or both downloaded ZIP files are invalid"
  fi
fi

echo
echo "No servers or game clients were started."
echo "================================================================"
echo "END CONSOLEPORTLK INSTALL OUTPUT"
echo "================================================================"
```

### new message 169, block 1

Raw node: `0530de9d-37ef-4ab1-b3ba-f2d04086dd95`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
ADDONS="$ROOT/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns"
BASE="$ROOT/private/intake/20260720/client-tools/consoleport"
DOWNLOADS="$BASE/downloads"
STAGE="$BASE/stage"
BACKUPS="$BASE/backups"
TOOLS="$ROOT/private/tools/wowpadx"
WOWPADX="$TOOLS/1.0.0"
STAMP="$(date +%Y%m%d-%H%M%S)"

CP_JSON="$DOWNLOADS/ConsolePortLK-1.4.0-release.json"
WP_JSON="$DOWNLOADS/WoWpadX-1.0.0-release.json"
CP_ZIP="$DOWNLOADS/ConsolePortLK-1.4.0.zip"
WP_ZIP="$DOWNLOADS/WoWpadX-1.0.0-x64.zip"

echo "================================================================"
echo "BEGIN CONSOLEPORT RESUMABLE INSTALL OUTPUT"
echo "================================================================"

mkdir -p "$DOWNLOADS" "$STAGE" "$BACKUPS" "$TOOLS"

FAILED=0

if [ ! -f "$CP_JSON" ] || [ ! -f "$WP_JSON" ]; then
  echo "RESULT: FAILED — saved GitHub release metadata is missing"
  FAILED=1
fi

if [ "$FAILED" -eq 0 ]; then
  IFS=$'\t' read -r CP_URL CP_SIZE CP_NAME < <(
    python3 - "$CP_JSON" <<'PY'
import json, sys
with open(sys.argv[1], encoding="utf-8") as f:
    data = json.load(f)

for asset in data.get("assets", []):
    if asset.get("name", "").lower() == "consoleportlk-1.4.0.zip":
        print(
            asset["browser_download_url"],
            asset["size"],
            asset["name"],
            sep="\t",
        )
        break
PY
  )

  IFS=$'\t' read -r WP_URL WP_SIZE WP_NAME < <(
    python3 - "$WP_JSON" <<'PY'
import json, sys
with open(sys.argv[1], encoding="utf-8") as f:
    data = json.load(f)

for asset in data.get("assets", []):
    if asset.get("name", "").lower() == "wowpadx-1.0.0-x64.zip":
        print(
            asset["browser_download_url"],
            asset["size"],
            asset["name"],
            sep="\t",
        )
        break
PY
  )

  if [ -z "$CP_URL" ] || [ -z "$CP_SIZE" ] ||
     [ -z "$WP_URL" ] || [ -z "$WP_SIZE" ]; then
    echo "RESULT: FAILED — release assets could not be resolved"
    FAILED=1
  fi
fi

download_resumable() {
  local LABEL="$1"
  local URL="$2"
  local EXPECTED="$3"
  local OUTPUT="$4"
  local ATTEMPT=0
  local CURRENT=0
  local RC=0

  if [ -f "$OUTPUT" ]; then
    CURRENT="$(stat -c '%s' "$OUTPUT" 2>/dev/null || echo 0)"

    if [ "$CURRENT" -gt "$EXPECTED" ]; then
      mv "$OUTPUT" "$OUTPUT.invalid-$STAMP"
      CURRENT=0
    fi
  fi

  echo
  echo "== $LABEL =="
  echo "Expected: $EXPECTED bytes"
  echo "Existing: $CURRENT bytes"

  while [ "$CURRENT" -ne "$EXPECTED" ] && [ "$ATTEMPT" -lt 50 ]; do
    ATTEMPT=$((ATTEMPT + 1))

    echo
    echo "Download attempt $ATTEMPT — resuming at $CURRENT bytes"

    curl \
      --http1.1 \
      -fL \
      -C - \
      --connect-timeout 30 \
      --retry 10 \
      --retry-all-errors \
      --retry-delay 5 \
      --speed-limit 256 \
      --speed-time 180 \
      --progress-bar \
      "$URL" \
      -o "$OUTPUT"

    RC=$?
    CURRENT="$(stat -c '%s' "$OUTPUT" 2>/dev/null || echo 0)"

    echo
    echo "Current size: $CURRENT / $EXPECTED bytes"

    if [ "$CURRENT" -eq "$EXPECTED" ]; then
      break
    fi

    if [ "$RC" -eq 33 ]; then
      echo "Server rejected resume; preserving partial file and restarting cleanly."
      mv "$OUTPUT" "$OUTPUT.partial-$STAMP"
      CURRENT=0
    else
      echo "Connection interrupted; retrying without discarding progress."
    fi

    sleep 5
  done

  if [ "$CURRENT" -ne "$EXPECTED" ]; then
    echo "RESULT: FAILED — $LABEL did not complete"
    return 1
  fi

  if ! unzip -tq "$OUTPUT" >/dev/null; then
    echo "RESULT: FAILED — $LABEL completed but ZIP validation failed"
    return 1
  fi

  echo "ZIP validation: PASS"
  return 0
}

if [ "$FAILED" -eq 0 ]; then
  download_resumable \
    "ConsolePortLK 1.4.0" \
    "$CP_URL" \
    "$CP_SIZE" \
    "$CP_ZIP" || FAILED=1
fi

if [ "$FAILED" -eq 0 ]; then
  download_resumable \
    "WoWpadX 1.0.0 x64" \
    "$WP_URL" \
    "$WP_SIZE" \
    "$WP_ZIP" || FAILED=1
fi

if [ "$FAILED" -eq 0 ]; then
  echo
  echo "== Installing ConsolePortLK =="

  rm -rf "$STAGE/ConsolePortLK-1.4.0"
  mkdir -p "$STAGE/ConsolePortLK-1.4.0"

  unzip -q "$CP_ZIP" -d "$STAGE/ConsolePortLK-1.4.0"

  mapfile -d '' CP_DIRS < <(
    find "$STAGE/ConsolePortLK-1.4.0" \
      -type f \
      -name '*.toc' \
      -printf '%h\0' |
    sort -zu
  )

  VALID_DIRS=()

  for DIR in "${CP_DIRS[@]}"; do
    NAME="$(basename "$DIR")"

    case "$NAME" in
      ConsolePort*)
        VALID_DIRS+=("$DIR")
        ;;
    esac
  done

  if [ "${#VALID_DIRS[@]}" -eq 0 ]; then
    echo "RESULT: FAILED — no ConsolePort addon directories were found"
    FAILED=1
  else
    mkdir -p "$BACKUPS/$STAMP/addons"

    for SRC in "${VALID_DIRS[@]}"; do
      NAME="$(basename "$SRC")"

      if [ -e "$ADDONS/$NAME" ]; then
        mv "$ADDONS/$NAME" "$BACKUPS/$STAMP/addons/$NAME"
      fi

      cp -a "$SRC" "$ADDONS/$NAME"
    done
  fi
fi

if [ "$FAILED" -eq 0 ]; then
  echo
  echo "== Installing WoWpadX =="

  if [ -d "$WOWPADX" ] &&
     find "$WOWPADX" -mindepth 1 -print -quit | grep -q .; then
    mkdir -p "$BACKUPS/$STAMP"
    mv "$WOWPADX" "$BACKUPS/$STAMP/wowpadx-1.0.0"
  fi

  mkdir -p "$WOWPADX"
  unzip -q "$WP_ZIP" -d "$WOWPADX"

  WOWPAD_EXE="$(
    find "$WOWPADX" -type f -iname 'WoWpadX.exe' -print -quit
  )"

  if [ -z "$WOWPAD_EXE" ]; then
    echo "RESULT: FAILED — WoWpadX.exe was not found after extraction"
    FAILED=1
  fi
fi

echo
if [ "$FAILED" -eq 0 ]; then
  echo "Installed ConsolePort addons:"
  find "$ADDONS" \
    -maxdepth 1 \
    -mindepth 1 \
    -type d \
    -name 'ConsolePort*' \
    -printf '%f\n' |
  sort

  echo
  echo "WoWpadX executable:"
  echo "$WOWPAD_EXE"

  echo
  echo "Archive checksums:"
  sha256sum "$CP_ZIP" "$WP_ZIP"

  echo
  echo "RESULT: CONSOLEPORTLK AND WOWPADX INSTALLED"
else
  echo "RESULT: CONSOLEPORTLK INSTALLATION DID NOT COMPLETE"
fi

echo
echo "No servers or game clients were started."
echo "================================================================"
echo "END CONSOLEPORT RESUMABLE INSTALL OUTPUT"
echo "================================================================"
```

### new message 171, block 1

Raw node: `d95bafb1-3c0a-4429-b070-ac29e128b393`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
ADDONS="$ROOT/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns"
WOWPADX="$ROOT/private/tools/wowpadx/1.0.0/WoWpadX"

echo "================================================================"
echo "BEGIN CONSOLEPORT AND CONTROLLER CHECK OUTPUT"
echo "================================================================"

echo
echo "== Shared AddOns path =="
printf 'Configured path: %s\n' "$ADDONS"
printf 'Resolved path:   %s\n' "$(readlink -f "$ADDONS")"
ls -ld "$ADDONS"

echo
echo "== Installed ConsolePort addon folders =="
find -L "$ADDONS" \
  -maxdepth 2 \
  -type f \
  -iname '*.toc' \
  -path '*/ConsolePort*/*' \
  -printf '%h\n' 2>/dev/null |
sort -u

echo
echo "== ConsolePort TOC files =="
find -L "$ADDONS" \
  -maxdepth 2 \
  -type f \
  -iname '*.toc' \
  -path '*/ConsolePort*/*' \
  -printf '%p\n' 2>/dev/null |
sort

echo
echo "== WoWpadX files =="
find "$WOWPADX" -maxdepth 2 -type f \
  \( -iname '*.exe' -o -iname '*.dll' -o -iname '*.json' -o -iname '*.ini' \) \
  -printf '%P\n' 2>/dev/null |
sort

echo
echo "== Bluetooth devices =="
bluetoothctl devices 2>/dev/null || true

echo
echo "== Connected Bluetooth devices =="
while read -r _ MAC NAME; do
  CONNECTED="$(bluetoothctl info "$MAC" 2>/dev/null |
    awk -F': ' '/^[[:space:]]*Connected:/ {print $2}')"

  if [ "$CONNECTED" = "yes" ]; then
    printf '%s | %s | CONNECTED\n' "$MAC" "$NAME"
  fi
done < <(bluetoothctl devices 2>/dev/null)

echo
echo "== Linux controller input devices =="
awk '
  /^N: Name=/ {
    name=$0
    gsub(/^N: Name="/, "", name)
    gsub(/"$/, "", name)
  }
  /^H: Handlers=/ &&
  ($0 ~ /js[0-9]/ || $0 ~ /event[0-9]/) {
    if (tolower(name) ~ /(controller|gamepad|xbox|dualshock|dualsense|8bitdo|pro controller|steam)/)
      print name " | " $0
  }
' /proc/bus/input/devices

echo
echo "No files, controllers, servers, or repositories were modified."
echo "================================================================"
echo "END CONSOLEPORT AND CONTROLLER CHECK OUTPUT"
echo "================================================================"
```

### new message 173, block 1

Raw node: `80dabb09-5b23-44cf-8262-dc58d55402cc`. Local paths withheld where present.

```bash
CONTROLLER="88:03:4C:7D:F8:9D"

echo "================================================================"
echo "BEGIN DUALSENSE BLUETOOTH CONNECTION OUTPUT"
echo "================================================================"

bluetoothctl power on
bluetoothctl trust "$CONTROLLER"
bluetoothctl connect "$CONTROLLER"

sleep 4

echo
echo "== Bluetooth status =="
bluetoothctl info "$CONTROLLER" |
grep -E 'Name:|Alias:|Paired:|Bonded:|Trusted:|Connected:'

echo
echo "== Linux controller devices =="
awk '
  /^N: Name=/ {
    name=$0
    sub(/^N: Name="/, "", name)
    sub(/"$/, "", name)
  }
  /^H: Handlers=/ {
    if (tolower(name) ~ /(dualsense|wireless controller|gamepad)/)
      print name " | " $0
  }
' /proc/bus/input/devices

echo
echo "================================================================"
echo "END DUALSENSE BLUETOOTH CONNECTION OUTPUT"
echo "================================================================"
```

### new message 175, block 1

Raw node: `a684c667-b962-4aff-ab2c-474f3813a8e6`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
CLIENT="$ROOT/private/intake/20260716/client/imported-chromiecraft-20260716/raw"
PADDIR="$ROOT/private/tools/wowpadx/1.0.0/WoWpadX"
PAD="$PADDIR/WoWpadX.exe"
PREFIX="$ROOT/private/runtime/proton/consoleport-client"
PROTON="$HOME/.local/share/Steam/steamapps/common/Proton - Experimental/proton"
CONTROLLER="88:03:4C:7D:F8:9D"
LOG="/tmp/wowpadx-consoleport-launch.log"

echo "================================================================"
echo "BEGIN CONSOLEPORT CONTROLLER LAUNCH OUTPUT"
echo "================================================================"

CONNECTED="$(
  bluetoothctl info "$CONTROLLER" 2>/dev/null |
  awk -F': ' '/^[[:space:]]*Connected:/ {print $2}'
)"

if [ "$CONNECTED" != "yes" ]; then
  echo "RESULT: DUALSENSE IS NOT CONNECTED"
  echo "Press the PS button, then rerun this command."
elif [ ! -f "$PAD" ]; then
  echo "RESULT: WOWPADX.EXE IS MISSING"
elif [ ! -f "$CLIENT/Wow.exe" ]; then
  echo "RESULT: WORKING WOW.EXE IS MISSING"
else
  mkdir -p "$PREFIX"

  WOW_WIN="$(
    python3 - "$CLIENT/Wow.exe" <<'PY'
import sys
print("Z:" + sys.argv[1].replace("/", "\\"))
PY
  )"

  echo "Controller: CONNECTED"
  echo "WoWpadX: $PAD"
  echo "WoW client: $CLIENT/Wow.exe"
  echo "Proton prefix: $PREFIX"
  echo

  (
    cd "$PADDIR" || return
    env \
      STEAM_COMPAT_DATA_PATH="$PREFIX" \
      STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.local/share/Steam" \
      "$PROTON" run "$PAD" -l "$WOW_WIN"
  ) >"$LOG" 2>&1 &

  LAUNCH_PID=$!
  disown "$LAUNCH_PID" 2>/dev/null || true

  sleep 5

  echo "RESULT: WOWPADX LAUNCH REQUEST SENT"
  echo "Launcher PID: $LAUNCH_PID"
  echo "Log: $LOG"
  echo
  echo "WoWpadX and World of Warcraft should now open."
fi

echo "================================================================"
echo "END CONSOLEPORT CONTROLLER LAUNCH OUTPUT"
echo "================================================================"
```

### new message 177, block 1

Raw node: `fc8f9eda-96e0-4f37-a3d2-a1c5a8ef38fb`. Local paths withheld where present.

```bash
PREFIX="[local-project-path]"

echo "================================================================"
echo "BEGIN FAILED WOWPADX TEST CLEANUP OUTPUT"
echo "================================================================"

mapfile -t PIDS < <(
  for PROC in /proc/[0-9]*; do
    [ -r "$PROC/environ" ] || continue

    if tr '\0' '\n' < "$PROC/environ" 2>/dev/null |
       grep -Fxq "STEAM_COMPAT_DATA_PATH=$PREFIX"; then
      basename "$PROC"
    fi
  done |
  sort -n -u
)

if [ "${#PIDS[@]}" -eq 0 ]; then
  echo "RESULT: NO TEST-PREFIX PROCESSES ARE RUNNING"
else
  echo "Stopping test-prefix processes:"
  for PID in "${PIDS[@]}"; do
    printf '%s | ' "$PID"
    ps -p "$PID" -o comm= 2>/dev/null || echo "unknown"
  done

  kill -TERM "${PIDS[@]}" 2>/dev/null || true
  sleep 3

  for PID in "${PIDS[@]}"; do
    if kill -0 "$PID" 2>/dev/null; then
      kill -KILL "$PID" 2>/dev/null || true
    fi
  done

  echo "RESULT: FAILED WOWPADX TEST STOPPED"
fi

echo
echo "No servers, databases, clients, or project files were modified."
echo "================================================================"
echo "END FAILED WOWPADX TEST CLEANUP OUTPUT"
echo "================================================================"
```

### new message 192, block 1

Raw node: `cda5f84f-c244-4093-959f-6c9e6c39651a`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
ADDONS="$ROOT/private/intake/20260716/addons/raw"
INTERFACE="$ADDONS/ConsolePort/Cursors/Interface.lua"
TOTEM="$ADDONS/ConsolePort/Frames/Totem.lua"

echo "================================================================"
echo "BEGIN CONSOLEPORT LUA-CRASH INSPECTION OUTPUT"
echo "================================================================"

echo
echo "== Interface.lua lines 470-495 =="
nl -ba "$INTERFACE" | sed -n '470,495p'

echo
echo "== Totem.lua lines 380-405 =="
nl -ba "$TOTEM" | sed -n '380,405p'

echo
echo "== Relevant frame and cursor references =="
grep -nE \
  'ClickWrapper:SetObject|UIControl|CPTotemManagerFrame|ConsolePortTotemManagerFrame|ConsolePortTotemSelectionPanel' \
  "$INTERFACE" "$TOTEM" 2>/dev/null

echo
echo "No files, addons, clients, or servers were modified."
echo "================================================================"
echo "END CONSOLEPORT LUA-CRASH INSPECTION OUTPUT"
echo "================================================================"
```

