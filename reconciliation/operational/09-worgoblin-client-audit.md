# Worgoblin Client Audit — historical reconciliation

- New Markdown `extracted_chats/Azerothcore/Worgoblin Client Audit_6a5e3c4a-b3cc-83e8-8a26-3feaed6cb39a.md` blob `976c63a5468dc7f176b2c692975a1c93afecd685`; raw blob `8a98ec0199a1f19e2fea529c1c817a23dfdfd3c7`.
- Original Markdown `exported_chats/Worgoblin Client Audit_6a5e3c4a-b3cc-83e8-8a26-3feaed6cb39a.md` blob `a22c6f68fb12cca13f74bbddb3b6259496f27e8d`; raw blob `f4d78ed64b5bc36f55df43b4a47a22e6b75d566f` in original repo.
- 62/62 new and 78/78 old Markdown entries matched raw node text; raw nodes active/total 175/175 new, 169/169 old; 169 shared IDs. Older tool/progress details retained in source.
- 19 new / 20 old fenced blocks; 19 distinct new / 20 distinct old. 1 older-exclusive distinct fenced blocks; 5 blocks withheld conservatively from public derivative. Screenshot binaries not recovered; do not infer visual verification.

## Findings

User requested one command at a time. Isolated Worgoblin client troubleshooting initially introduced black screen; client could connect but races missing. Patch-F restoration and patch priority tests, multiple launcher/working directory attempts. User corrected premature success claim, then confirmed it appeared working after fixing existing Steam shortcut target/work directory. Last answer explicitly says shortcut is now Worgoblin-specific, not neutral. Other servers not intentionally changed, but different client-patch sets can mismatch; separate realm profiles required. Preserve rejected attempts; no binary assets or private Steam account identifiers republished.

## Original repository comparison

Compare original multi-realm and client addon/server contract: client compatibility is per-realm and not implied by server health. Single client launch vision needs safe profile activation; Worgoblin versus Faction Free and ARAC patches cannot simply stack. Source evidence of launcher-specific success is historical and does not validate all other realms.


## Recovered fenced artifacts, ordered

### new message 5, block 1

Raw node: `7af429c7-52e9-4907-9c80-b6b70c276d32`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
CLIENT="$ROOT/private/clients/worgoblin"
CURRENT="$CLIENT/Wow.exe"
CLEAN="$CLIENT/Wow.exe.clean-3.3.5.12340"
PATCH="$CLIENT/Data/patch-A.MPQ"

echo "===== BEGIN WORGOBLIN CLIENT AUDIT ====="

echo
echo "== CURRENT WOW.EXE =="
if [ -f "$CURRENT" ]; then
    stat -c 'SIZE=%s bytes  MODIFIED=%y' "$CURRENT"
    sha256sum "$CURRENT"
else
    echo "MISSING: $CURRENT"
fi

echo
echo "== CLEAN WOW.EXE BACKUP =="
if [ -f "$CLEAN" ]; then
    stat -c 'SIZE=%s bytes  MODIFIED=%y' "$CLEAN"
    sha256sum "$CLEAN"
else
    echo "MISSING: $CLEAN"
fi

echo
echo "== EXECUTABLE COMPARISON =="
if [ -f "$CURRENT" ] && [ -f "$CLEAN" ]; then
    if cmp -s "$CURRENT" "$CLEAN"; then
        echo "RESULT: CURRENT AND CLEAN EXECUTABLES ARE IDENTICAL"
    else
        echo "RESULT: CURRENT EXECUTABLE DIFFERS FROM CLEAN BACKUP"
        echo "DIFFERING BYTES: $(cmp -l "$CLEAN" "$CURRENT" | wc -l)"
        echo "FIRST 20 DIFFERENCES:"
        cmp -l "$CLEAN" "$CURRENT" | head -n 20
    fi
fi

echo
echo "== PATCH-A.MPQ =="
if [ -d "$PATCH" ]; then
    echo "RESULT: PATCH-A.MPQ IS A DIRECTORY, NOT AN MPQ FILE"
    du -sh "$PATCH"
    find "$PATCH" -mindepth 1 -maxdepth 1 -printf '%f\n' | sort
elif [ -f "$PATCH" ]; then
    echo "RESULT: PATCH-A.MPQ IS A REGULAR FILE"
    stat -c 'SIZE=%s bytes  MODIFIED=%y' "$PATCH"
    file "$PATCH"
    sha256sum "$PATCH"
else
    echo "RESULT: PATCH-A.MPQ IS MISSING"
fi

echo
echo "== VISIBLE PATCH TEST =="
GLUE="$PATCH/Interface/GlueXML/GlueStrings.lua"
if [ -f "$GLUE" ]; then
    grep -nF "WORGOBLIN PATCH ACTIVE" "$GLUE" || echo "TEST MARKER NOT PRESENT"
else
    echo "GlueStrings.lua NOT FOUND"
fi

echo
echo "== PATCHER BACKUPS OR LOGS =="
find "$CLIENT" -maxdepth 3 \
    \( -iname '*.bak' -o -iname '*.backup' -o -iname '*.old' -o -iname '*.log' -o -iname '*patcher*' \) \
    -printf '%TY-%Tm-%Td %TH:%TM  %s bytes  %p\n' |
    sort

echo
echo "===== END WORGOBLIN CLIENT AUDIT ====="
```

### new message 7, block 1

Raw node: `35a829de-5728-4e59-8ab4-4ad45f230db5`. Withheld possible credential, private identifier, executable-patch or encoded material. Exact source retained.


### new message 9, block 1

Raw node: `08406225-2094-42b3-822b-0ca23a842fb3`. Withheld possible credential, private identifier, executable-patch or encoded material. Exact source retained.


### new message 10, block 1

Raw node: `0216ff52-e56e-411a-9bfb-d6d99576335b`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
CLIENT="$ROOT/private/clients/worgoblin"
UPSTREAM="$ROOT/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin"
SOURCE="$UPSTREAM/data/patch/Interface/GlueXML/GlueStrings.lua"
TARGET="$CLIENT/Data/patch-A.MPQ/Interface/GlueXML/GlueStrings.lua"
PROTON="$HOME/.local/share/Steam/steamapps/common/Proton - Experimental/proton"
PREFIX="$ROOT/private/runtime/proton/worgoblin-client"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
STAMP="$(date +%Y%m%d-%H%M%S)"
BACKUP="$AUDIT/GlueStrings.lua.visible-test-$STAMP.bak"
LOG="/tmp/worgoblin-client-retest-$STAMP.log"

echo "===== BEGIN WORGOBLIN CLIENT CORRECTION ====="

if [ ! -f "$SOURCE" ]; then
    echo "RESULT: ABORTED — upstream GlueStrings.lua is missing"
elif [ ! -f "$TARGET" ]; then
    echo "RESULT: ABORTED — installed GlueStrings.lua is missing"
elif [ ! -x "$PROTON" ]; then
    echo "RESULT: ABORTED — Proton Experimental is missing"
elif pgrep -af '[W]ow\.exe' >/dev/null; then
    echo "RESULT: ABORTED — a WoW client is already running"
    pgrep -af '[W]ow\.exe'
else
    mkdir -p "$AUDIT" "$PREFIX"

    echo
    echo "== Before correction =="
    sha256sum "$SOURCE" "$TARGET"
    grep -nF "WORGOBLIN PATCH ACTIVE" "$TARGET" || true

    cp -p "$TARGET" "$BACKUP"
    cp -p "$SOURCE" "$TARGET"

    echo
    echo "== After correction =="
    sha256sum "$SOURCE" "$TARGET"

    if ! cmp -s "$SOURCE" "$TARGET"; then
        echo "RESULT: ABORTED — restored file failed verification"
    else
        echo "GlueStrings restored: YES"
        echo "Backup: $BACKUP"

        (
            cd "$CLIENT" || return
            exec env \
                STEAM_COMPAT_DATA_PATH="$PREFIX" \
                STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.local/share/Steam" \
                "$PROTON" run "./Wow.exe"
        ) >"$LOG" 2>&1 &

        CLIENT_PID=$!
        disown "$CLIENT_PID" 2>/dev/null || true
        sleep 15

        echo
        if kill -0 "$CLIENT_PID" 2>/dev/null || pgrep -af '[W]ow\.exe' >/dev/null; then
            echo "RESULT: PATCHED CLIENT IS STILL RUNNING"
            echo "Confirm what appears in the client window."
        else
            echo "RESULT: PATCHED CLIENT EXITED"
            echo
            echo "== Launch log =="
            tail -n 80 "$LOG"
        fi

        echo "Launch log: $LOG"
    fi
fi

echo "===== END WORGOBLIN CLIENT CORRECTION ====="
```

### new message 14, block 1

Raw node: `3dbb9055-3e52-46b3-94c0-304bb5776cd5`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
CLIENT="$ROOT/private/clients/worgoblin"
LAUNCH_LOG="$(ls -1t /tmp/worgoblin-client-retest-*.log 2>/dev/null | head -n 1)"

echo "===== BEGIN WORGOBLIN BLACK-SCREEN DIAGNOSTIC ====="

echo
echo "== RUNNING WOW PROCESSES =="
pgrep -af '[W]ow\.exe|[P]roton|[W]ineserver' | head -n 30 || echo "NO MATCHING PROCESSES"

echo
echo "== MOST RECENT CLIENT LOG FILES =="
find "$CLIENT/Logs" -maxdepth 1 -type f \
    -printf '%TY-%Tm-%Td %TH:%TM:%TS  %s bytes  %f\n' 2>/dev/null |
    sort -r |
    head -n 20

echo
echo "== LAUNCH OUTPUT =="
if [ -n "$LAUNCH_LOG" ] && [ -f "$LAUNCH_LOG" ]; then
    echo "FILE=$LAUNCH_LOG"
    tail -n 100 "$LAUNCH_LOG"
else
    echo "NO LAUNCH LOG FOUND"
fi

for NAME in gx.log GlueXML.log FrameXML.log SESound.log cpu.log; do
    LOG="$CLIENT/Logs/$NAME"

    echo
    echo "== $NAME =="

    if [ -f "$LOG" ]; then
        echo "SIZE=$(stat -c '%s' "$LOG") bytes"
        echo "MODIFIED=$(stat -c '%y' "$LOG")"

        grep -Ei \
            'error|failed|unable|assert|exception|fatal|mpq|archive|glue|xml|shader|device|renderer|direct3d|opengl|vulkan' \
            "$LOG" 2>/dev/null |
            tail -n 80

        if ! grep -Eiq \
            'error|failed|unable|assert|exception|fatal|mpq|archive|glue|xml|shader|device|renderer|direct3d|opengl|vulkan' \
            "$LOG" 2>/dev/null; then
            tail -n 30 "$LOG"
        fi
    else
        echo "MISSING"
    fi
done

echo
echo "== GRAPHICS SETTINGS =="
for CONFIG in "$CLIENT/WTF/Config.wtf" "$CLIENT/WTF/config.wtf"; do
    if [ -f "$CONFIG" ]; then
        echo "FILE=$CONFIG"
        grep -Ei \
            'gxApi|gxResolution|gxWindow|gxMaximize|gxRefresh|gxVSync|gxMultisample|gxColorBits|gxDepthBits|hwDetect|M2UseShaders' \
            "$CONFIG" |
            sort -fu
    fi
done

echo
echo "===== END WORGOBLIN BLACK-SCREEN DIAGNOSTIC ====="
```

### new message 16, block 1

Raw node: `a55d216f-775d-419f-870f-fb743bcc9be1`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
CLIENT="$ROOT/private/clients/worgoblin"
CONFIG="$CLIENT/WTF/Config.wtf"
PROTON="$HOME/.local/share/Steam/steamapps/common/Proton - Experimental/proton"
PREFIX="$ROOT/private/runtime/proton/worgoblin-client"
STAMP="$(date +%Y%m%d-%H%M%S)"
BACKUP="$CONFIG.before-opengl-$STAMP"
LOG="/tmp/worgoblin-opengl-test-$STAMP.log"

echo "===== BEGIN WORGOBLIN OPENGL TEST ====="

if pgrep -af '[W]ow\.exe' >/dev/null; then
    echo "RESULT: ABORTED — Wow.exe is already running"
    pgrep -af '[W]ow\.exe'
elif [ ! -f "$CONFIG" ]; then
    echo "RESULT: ABORTED — Config.wtf is missing"
elif [ ! -x "$PROTON" ]; then
    echo "RESULT: ABORTED — Proton Experimental is missing"
else
    cp -p "$CONFIG" "$BACKUP"

    python3 - "$CONFIG" <<'PY'
import sys
from pathlib import Path

path = Path(sys.argv[1])

settings = {
    "gxApi": "opengl",
    "gxWindow": "1",
    "gxMaximize": "0",
    "gxResolution": "1280x720",
    "gxRefresh": "60",
    "gxMultisample": "1",
    "gxMultisampleQuality": "0.000000",
    "gxVSync": "0",
}

lines = path.read_text(errors="replace").splitlines()
output = []

for line in lines:
    stripped = line.strip()
    if any(stripped.lower().startswith(f'set {key.lower()} ') for key in settings):
        continue
    output.append(line)

for key, value in settings.items():
    output.append(f'SET {key} "{value}"')

path.write_text("\n".join(output) + "\n")
PY

    echo
    echo "== Applied graphics settings =="
    grep -Ei \
        '^SET (gxApi|gxWindow|gxMaximize|gxResolution|gxRefresh|gxMultisample|gxMultisampleQuality|gxVSync) ' \
        "$CONFIG"

    echo
    echo "Backup: $BACKUP"
    echo "Launch log: $LOG"

    mkdir -p "$PREFIX"

    (
        cd "$CLIENT" || return
        exec env \
            STEAM_COMPAT_DATA_PATH="$PREFIX" \
            STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.local/share/Steam" \
            "$PROTON" run "./Wow.exe"
    ) >"$LOG" 2>&1 &

    PID=$!
    disown "$PID" 2>/dev/null || true
    sleep 20

    echo
    if kill -0 "$PID" 2>/dev/null || pgrep -af '[W]ow\.exe' >/dev/null; then
        echo "RESULT: CLIENT IS STILL RUNNING"
        echo "Inspect the client window now."
    else
        echo "RESULT: CLIENT EXITED"
        echo
        tail -n 100 "$LOG"
    fi
fi

echo "===== END WORGOBLIN OPENGL TEST ====="
```

### new message 18, block 1

Raw node: `b2454eff-51dc-4d9f-a2fe-68ffd9041fd1`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
WORGOBLIN="$ROOT/linux/containers/wargoblin/compose.yaml"

VANILLA="$(
    find "$ROOT/linux/containers" \
        -mindepth 2 -maxdepth 2 \
        -type f -name compose.yaml 2>/dev/null |
    grep -E '/vanilla(-wotlk)?/compose\.yaml$' |
    head -n 1
)"

echo "===== BEGIN WORGOBLIN SERVICE START ====="

if [ -z "$VANILLA" ] || [ ! -f "$VANILLA" ]; then
    echo "RESULT: ABORTED — Vanilla compose file was not found"
elif [ ! -f "$WORGOBLIN" ]; then
    echo "RESULT: ABORTED — Worgoblin compose file was not found"
else
    echo "Vanilla compose: $VANILLA"
    echo "Worgoblin compose: $WORGOBLIN"

    echo
    echo "== Starting shared database and authserver =="
    [local-home-path] compose \
        -f "$VANILLA" \
        up -d database authserver

    VANILLA_RESULT=$?

    echo
    echo "== Starting Worgoblin database and worldserver =="
    [local-home-path] compose \
        -f "$WORGOBLIN" \
        up -d database worldserver

    WORGOBLIN_RESULT=$?

    if [ "$VANILLA_RESULT" -ne 0 ] || [ "$WORGOBLIN_RESULT" -ne 0 ]; then
        echo
        echo "RESULT: SERVICE START COMMAND FAILED"
    else
        AUTH_READY="NO"
        WORLD_READY="NO"

        echo
        echo "Waiting for authentication and Worgoblin world services..."

        for ATTEMPT in $(seq 1 120); do
            if timeout 1 bash -c '</dev/tcp/127.0.0.1/3724' 2>/dev/null; then
                AUTH_READY="YES"
            fi

            if timeout 1 bash -c '</dev/tcp/127.0.0.1/8087' 2>/dev/null; then
                WORLD_READY="YES"
            elif [local-home-path] compose \
                    -f "$WORGOBLIN" \
                    logs worldserver 2>&1 |
                    grep -q 'worldserver-daemon.*ready'; then
                WORLD_READY="YES"
            fi

            if [ "$AUTH_READY" = "YES" ] && [ "$WORLD_READY" = "YES" ]; then
                break
            fi

            sleep 1
        done

        echo
        echo "== Readiness =="
        echo "Shared authserver: $AUTH_READY"
        echo "Worgoblin worldserver: $WORLD_READY"

        echo
        echo "== Vanilla services =="
        [local-home-path] compose \
            -f "$VANILLA" \
            ps --format 'table {{.Service}}\t{{.State}}\t{{.Status}}'

        echo
        echo "== Worgoblin services =="
        [local-home-path] compose \
            -f "$WORGOBLIN" \
            ps --format 'table {{.Service}}\t{{.State}}\t{{.Status}}'

        if [ "$AUTH_READY" = "YES" ] && [ "$WORLD_READY" = "YES" ]; then
            echo
            echo "RESULT: WORGOBLIN LOGIN SERVICES READY"
        else
            echo
            echo "RESULT: ONE OR MORE SERVICES DID NOT BECOME READY"

            echo
            echo "== Authserver tail =="
            [local-home-path] compose \
                -f "$VANILLA" \
                logs --tail 30 authserver 2>&1

            echo
            echo "== Worgoblin worldserver tail =="
            [local-home-path] compose \
                -f "$WORGOBLIN" \
                logs --tail 40 worldserver 2>&1
        fi
    fi
fi

echo "===== END WORGOBLIN SERVICE START ====="
```

### new message 22, block 1

Raw node: `68383812-a711-44f1-8c22-0ca6c9aca301`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
CLIENT="$ROOT/private/clients/worgoblin"
GLUE="$CLIENT/Data/patch-A.MPQ/Interface/GlueXML/GlueStrings.lua"
PROTON="$HOME/.local/share/Steam/steamapps/common/Proton - Experimental/proton"
PREFIX="$ROOT/private/runtime/proton/worgoblin-client"
STAMP="$(date +%Y%m%d-%H%M%S)"
BACKUP="$GLUE.before-load-test-$STAMP"
LOG="/tmp/worgoblin-patch-load-test-$STAMP.log"

echo "===== BEGIN WORGOBLIN PATCH-LOAD TEST ====="

if pgrep -af '[W]ow\.exe' >/dev/null; then
    echo "RESULT: ABORTED — close the currently running WoW client first"
elif [ ! -f "$GLUE" ]; then
    echo "RESULT: ABORTED — GlueStrings.lua is missing"
elif [ ! -x "$PROTON" ]; then
    echo "RESULT: ABORTED — Proton Experimental is missing"
else
    cp -p "$GLUE" "$BACKUP"

    python3 - "$GLUE" <<'PY'
import re
import sys
from pathlib import Path

path = Path(sys.argv[1])
text = path.read_text(errors="strict")

updated, count = re.subn(
    r'(?m)^LOGIN\s*=\s*"[^"]*";\s*$',
    'LOGIN = "WORGOBLIN PATCH LOADED";',
    text,
    count=1,
)

if count != 1:
    raise SystemExit("Could not locate exactly one LOGIN string")

path.write_text(updated)
PY

    if grep -qF 'LOGIN = "WORGOBLIN PATCH LOADED";' "$GLUE"; then
        echo "Marker installed: YES"
        echo "Backup: $BACKUP"

        (
            cd "$CLIENT" || return
            exec env \
                STEAM_COMPAT_DATA_PATH="$PREFIX" \
                STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.local/share/Steam" \
                "$PROTON" run "./Wow.exe"
        ) >"$LOG" 2>&1 &

        PID=$!
        disown "$PID" 2>/dev/null || true
        sleep 15

        echo "RESULT: CLIENT LAUNCHED"
        echo "Launch log: $LOG"
    else
        cp -p "$BACKUP" "$GLUE"
        echo "RESULT: ABORTED — marker verification failed; original restored"
    fi
fi

echo "===== END WORGOBLIN PATCH-LOAD TEST ====="
```

### new message 24, block 1

Raw node: `03774d93-b243-442b-ba4b-e25eb66d055e`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
MODULE="$ROOT/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin"
SOURCE="$MODULE/data/patch"
CLIENT="$ROOT/private/clients/worgoblin"
INSTALLED="$CLIENT/Data/patch-A.MPQ"
RUNTIME="$ROOT/linux/runtime/wargoblin/data/dbc"
DIFF="/tmp/worgoblin-race-payload-diff-$(date +%Y%m%d-%H%M%S).txt"

echo "===== BEGIN WORGOBLIN RACE-PAYLOAD AUDIT ====="

echo
echo "== COMPLETE PATCH COMPARISON =="
rsync -aHnci --delete "$SOURCE/" "$INSTALLED/" >"$DIFF" 2>&1
DIFF_COUNT="$(wc -l <"$DIFF")"
echo "DIFFERENCE_COUNT=$DIFF_COUNT"

if [ "$DIFF_COUNT" -gt 0 ]; then
    echo "FIRST_DIFFERENCES:"
    head -n 40 "$DIFF"
else
    echo "RESULT: INSTALLED CLIENT PATCH EXACTLY MATCHES PINNED MODULE"
fi

echo
echo "== CHRRACES.DBC FILES =="

for FILE in \
    "$SOURCE/DBFilesClient/ChrRaces.dbc" \
    "$INSTALLED/DBFilesClient/ChrRaces.dbc" \
    "$RUNTIME/ChrRaces.dbc"
do
    if [ -f "$FILE" ]; then
        stat -c 'PATH=%n%nSIZE=%s bytes%nMODIFIED=%y' "$FILE"
        sha256sum "$FILE"
    else
        echo "MISSING: $FILE"
    fi
    echo
done

echo "== CHRRACES.DBC RECORD IDS =="

python3 - \
    "$SOURCE/DBFilesClient/ChrRaces.dbc" \
    "$INSTALLED/DBFilesClient/ChrRaces.dbc" \
    "$RUNTIME/ChrRaces.dbc" <<'PY'
import struct
import sys
from pathlib import Path

for name in sys.argv[1:]:
    path = Path(name)
    print(f"FILE={path}")

    if not path.is_file():
        print("RESULT=MISSING")
        print()
        continue

    data = path.read_bytes()

    if len(data) < 20:
        print("RESULT=INVALID_TOO_SMALL")
        print()
        continue

    magic, records, fields, record_size, strings_size = struct.unpack_from(
        "<4s4I", data, 0
    )

    print(f"MAGIC={magic!r}")
    print(f"RECORDS={records}")
    print(f"FIELDS={fields}")
    print(f"RECORD_SIZE={record_size}")
    print(f"STRING_BLOCK_SIZE={strings_size}")

    expected = 20 + records * record_size + strings_size
    print(f"EXPECTED_SIZE={expected}")
    print(f"ACTUAL_SIZE={len(data)}")

    if magic != b"WDBC" or record_size < 4:
        print("RESULT=INVALID_WDBC")
        print()
        continue

    ids = []
    for index in range(records):
        offset = 20 + index * record_size
        if offset + 4 <= len(data):
            ids.append(struct.unpack_from("<I", data, offset)[0])

    print("RACE_IDS=" + ",".join(map(str, ids)))
    print(f"GOBLIN_ID_9_PRESENT={'YES' if 9 in ids else 'NO'}")
    print(f"WORGEN_ID_22_PRESENT={'YES' if 22 in ids else 'NO'}")
    print()
PY

echo "== PATCHED GLUEXML FILES =="
if [ -d "$INSTALLED/Interface/GlueXML" ]; then
    find "$INSTALLED/Interface/GlueXML" \
        -maxdepth 1 -type f \
        -printf '%f\n' |
        sort
else
    echo "MISSING: $INSTALLED/Interface/GlueXML"
fi

echo
echo "== GOBLIN/WORGEN GLUEXML REFERENCES =="
grep -RInE \
    'GOBLIN|Goblin|goblin|WORGEN|Worgen|worgen|RACE_GOBLIN|RACE_WORGEN' \
    "$INSTALLED/Interface/GlueXML" \
    --include='*.lua' --include='*.xml' 2>/dev/null |
    head -n 120

echo
echo "Difference report: $DIFF"
echo "===== END WORGOBLIN RACE-PAYLOAD AUDIT ====="
```

### new message 26, block 1

Raw node: `49e6a544-6773-44fc-a42b-88ff243f67b5`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
SEARCH_ROOTS=(
  "$ROOT/private/intake/20260719/mods/worgoblin"
  "$ROOT/repositories/derived/azerothcore-wotlk-wargoblin/modules"
  "$ROOT/private/clients/worgoblin"
  "$ROOT/linux/runtime/wargoblin"
  "$ROOT/linux/runtime/vanilla-wotlk"
)

LIST="/tmp/worgoblin-chrraces-files-$$.txt"

echo "===== BEGIN WORGOBLIN CHRRACES SOURCE AUDIT ====="

find "${SEARCH_ROOTS[@]}" \
  -type f -iname 'ChrRaces.dbc' \
  -print 2>/dev/null |
  sort -u >"$LIST"

echo
echo "== ALL LOCAL CHRRACES.DBC COPIES =="

if [ ! -s "$LIST" ]; then
    echo "NONE FOUND"
else
    while IFS= read -r FILE; do
        stat -c 'PATH=%n  SIZE=%s bytes' "$FILE"
        sha256sum "$FILE"
    done <"$LIST"
fi

echo
echo "== RECORD 1, 9, 10, 11 AND 22 DETAILS =="

python3 - "$LIST" <<'PY'
import struct
import sys
from pathlib import Path

list_file = Path(sys.argv[1])

for filename in list_file.read_text().splitlines():
    path = Path(filename)
    data = path.read_bytes()

    print()
    print(f"FILE={path}")

    if len(data) < 20:
        print("RESULT=INVALID")
        continue

    magic, records, fields, record_size, string_size = struct.unpack_from(
        "<4s4I", data, 0
    )

    print(
        f"HEADER magic={magic!r} records={records} "
        f"fields={fields} record_size={record_size} strings={string_size}"
    )

    if magic != b"WDBC":
        print("RESULT=NOT_WDBC")
        continue

    string_start = 20 + records * record_size
    string_block = data[string_start:string_start + string_size]

    records_by_id = {}

    for index in range(records):
        offset = 20 + index * record_size
        values = struct.unpack_from(
            f"<{record_size // 4}I", data, offset
        )
        records_by_id[values[0]] = values

    print("IDS=" + ",".join(str(x) for x in sorted(records_by_id)))

    for race_id in (1, 9, 10, 11, 22):
        values = records_by_id.get(race_id)

        if values is None:
            print(f"RACE={race_id} MISSING")
            continue

        discovered_strings = []

        for field_index, value in enumerate(values):
            if value <= 0 or value >= len(string_block):
                continue

            end = string_block.find(b"\0", value)
            if end == -1:
                continue

            raw = string_block[value:end]

            if not raw:
                continue

            try:
                text = raw.decode("utf-8")
            except UnicodeDecodeError:
                continue

            if all(character.isprintable() for character in text):
                discovered_strings.append(f"{field_index}:{text}")

        first_fields = ",".join(
            f"{index}={value}"
            for index, value in enumerate(values[:16])
        )

        print(f"RACE={race_id}")
        print(f"  FIRST_FIELDS {first_fields}")
        print(
            "  STRINGS "
            + (" | ".join(discovered_strings) if discovered_strings else "NONE")
        )
PY

echo
echo "== MODULE SOURCE REFERENCES =="

grep -RInE \
  'RACE_(GOBLIN|WORGEN)|Goblin|Worgen|ChrRaces|race[[:space:]_]*22|RACE_MASK' \
  "$ROOT/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin" \
  "$ROOT/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin" \
  --include='*.h' --include='*.hpp' --include='*.cpp' \
  --include='*.sql' --include='*.md' --include='*.txt' 2>/dev/null |
  head -n 160

echo
echo "== CHRRACES FILE HISTORY =="

REPO="$ROOT/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin"

if git -C "$REPO" rev-parse --is-inside-work-tree >/dev/null 2>&1; then
    git -C "$REPO" log \
      --all \
      --oneline \
      --decorate \
      --follow \
      -- data/patch/DBFilesClient/ChrRaces.dbc |
      head -n 30
else
    echo "UPSTREAM INTAKE IS NOT A GIT WORKTREE"
fi

echo
echo "===== END WORGOBLIN CHRRACES SOURCE AUDIT ====="
```

### new message 28, block 1

Raw node: `4d0c340d-4ca5-447a-ad51-e1eb269ab0ce`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
CLIENT="$ROOT/private/clients/worgoblin"
PATCHF="$CLIENT/Data/Patch-F.MPQ"
PROTON="$HOME/.local/share/Steam/steamapps/common/Proton - Experimental/proton"
PREFIX="$ROOT/private/runtime/proton/worgoblin-client"
STAMP="$(date +%Y%m%d-%H%M%S)"
DISABLED="$CLIENT/Data/Patch-F.MPQ.disabled-worgoblin-$STAMP"
LOG="/tmp/worgoblin-without-patch-f-$STAMP.log"

echo "===== BEGIN WORGOBLIN PATCH-F CONFLICT TEST ====="

if pgrep -af '[W]ow\.exe' >/dev/null; then
    echo "RESULT: ABORTED — close WoW first"
elif [ ! -f "$PATCHF" ]; then
    echo "RESULT: ABORTED — Patch-F.MPQ was not found"
elif [ ! -x "$PROTON" ]; then
    echo "RESULT: ABORTED — Proton Experimental was not found"
else
    mv "$PATCHF" "$DISABLED"

    echo "Patch-F temporarily disabled:"
    echo "$DISABLED"

    (
        cd "$CLIENT" || return
        exec env \
            STEAM_COMPAT_DATA_PATH="$PREFIX" \
            STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.local/share/Steam" \
            "$PROTON" run "./Wow.exe"
    ) >"$LOG" 2>&1 &

    PID=$!
    disown "$PID" 2>/dev/null || true
    sleep 15

    if kill -0 "$PID" 2>/dev/null || pgrep -af '[W]ow\.exe' >/dev/null; then
        echo "RESULT: CLIENT LAUNCHED WITHOUT PATCH-F.MPQ"
        echo "Log in and inspect character creation."
    else
        echo "RESULT: CLIENT EXITED"
        tail -n 40 "$LOG"
    fi

    echo "Launch log: $LOG"
fi

echo "===== END WORGOBLIN PATCH-F CONFLICT TEST ====="
```

### new message 30, block 1

Raw node: `05a56e0a-4128-4b26-a2ba-76f2e5a8c1b7`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
DATA="$ROOT/private/clients/worgoblin/Data"
ACTIVE="$DATA/Patch-F.MPQ"

echo "===== BEGIN PATCH-F RESTORE ====="

if pgrep -af '[W]ow\.exe' >/dev/null; then
    echo "RESULT: ABORTED — close WoW first"
else
    DISABLED="$(
        find "$DATA" -maxdepth 1 -type f \
            -name 'Patch-F.MPQ.disabled-worgoblin-*' \
            -printf '%T@ %p\n' |
        sort -nr |
        head -n 1 |
        cut -d' ' -f2-
    )"

    if [ -f "$ACTIVE" ]; then
        echo "RESULT: Patch-F.MPQ is already restored"
    elif [ -z "$DISABLED" ] || [ ! -f "$DISABLED" ]; then
        echo "RESULT: ABORTED — disabled Patch-F backup was not found"
    else
        mv "$DISABLED" "$ACTIVE"

        if [ -f "$ACTIVE" ]; then
            echo "RESULT: PATCH-F RESTORED"
            stat -c 'SIZE=%s bytes  MODIFIED=%y  PATH=%n' "$ACTIVE"
            sha256sum "$ACTIVE"
        else
            echo "RESULT: RESTORE FAILED"
        fi
    fi
fi

echo "===== END PATCH-F RESTORE ====="
```

### new message 32, block 1

Raw node: `848bb106-32b8-4555-a641-1e9078503d22`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
DATA="$ROOT/private/clients/worgoblin/Data"
OLD="$DATA/patch-A.MPQ"
NEW="$DATA/patch-Z.MPQ"

echo "===== BEGIN WORGOBLIN PATCH-PRIORITY FIX ====="

if pgrep -af '[W]ow\.exe' >/dev/null; then
    echo "RESULT: ABORTED — close WoW first"
elif [ ! -f "$DATA/Patch-F.MPQ" ]; then
    echo "RESULT: ABORTED — Patch-F.MPQ is not active"
elif [ -e "$NEW" ]; then
    echo "RESULT: ABORTED — patch-Z.MPQ already exists"
elif [ ! -d "$OLD" ]; then
    echo "RESULT: ABORTED — patch-A.MPQ directory was not found"
else
    mv "$OLD" "$NEW"

    if [ -d "$NEW" ] && [ ! -e "$OLD" ]; then
        echo "RESULT: WORGOBLIN PATCH NOW HAS HIGHEST PRIORITY"
        echo
        echo "Active patches:"
        find "$DATA" -maxdepth 1 \
            \( -type f -o -type d \) \
            -iname 'patch*.mpq' \
            -printf '%f\n' |
            sort -f
        echo
        echo "Worgoblin ChrRaces:"
        sha256sum "$NEW/DBFilesClient/ChrRaces.dbc"
    else
        echo "RESULT: MOVE FAILED"
    fi
fi

echo "===== END WORGOBLIN PATCH-PRIORITY FIX ====="
```

### new message 40, block 1

Raw node: `74d4c7fd-639f-4d3e-9417-0b9c61c60458`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
PATCH="$ROOT/private/clients/worgoblin/Data/patch-Z.MPQ"
FILE="$PATCH/Interface/GlueXML/GlueParent.lua"
STAMP="$(date +%Y%m%d-%H%M%S)"
BACKUP="$PATCH/Interface/GlueXML/GlueParent.lua.disabled-$STAMP"

echo "===== BEGIN WORGOBLIN GLUEPARENT COMPATIBILITY FIX ====="

if pgrep -af '[W]ow\.exe' >/dev/null; then
    echo "RESULT: ABORTED — close WoW first"
elif [ ! -f "$FILE" ]; then
    echo "RESULT: ABORTED — Worgoblin GlueParent.lua was not found"
else
    echo
    echo "== Conflicting call near line 384 =="
    nl -ba "$FILE" | sed -n '374,392p'

    mv "$FILE" "$BACKUP"

    if [ ! -f "$FILE" ] && [ -f "$BACKUP" ]; then
        echo
        echo "RESULT: WORGOBLIN GLUEPARENT OVERRIDE DISABLED"
        echo "Race DBC, models, textures, CharacterCreate.lua, and CharacterCreate.xml remain active."
        echo "Backup: $BACKUP"
    else
        echo "RESULT: FAILED — file move did not complete"
    fi
fi

echo "===== END WORGOBLIN GLUEPARENT COMPATIBILITY FIX ====="
```

### new message 44, block 1

Raw node: `b2399e2f-f590-4d0d-a8e5-b97a39cf7699`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
PATCH="$ROOT/private/clients/worgoblin/Data/patch-Z.MPQ"
ACTIVE="$PATCH/Interface/GlueXML/GlueParent.lua"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
STAMP="$(date +%Y%m%d-%H%M%S)"
BACKUP="$AUDIT/GlueParent.lua.before-ambience-guard-$STAMP"

echo "===== BEGIN WORGOBLIN AMBIENCE FIX ====="

if pgrep -af '[W]ow\.exe' >/dev/null; then
    echo "RESULT: ABORTED — close WoW first"
else
    if [ ! -f "$ACTIVE" ]; then
        DISABLED="$(
            find "$PATCH/Interface/GlueXML" -maxdepth 1 -type f \
                -name 'GlueParent.lua.disabled-*' \
                -printf '%T@ %p\n' |
            sort -nr |
            head -n 1 |
            cut -d' ' -f2-
        )"

        if [ -z "$DISABLED" ] || [ ! -f "$DISABLED" ]; then
            echo "RESULT: ABORTED — disabled GlueParent.lua backup not found"
            echo "===== END WORGOBLIN AMBIENCE FIX ====="
            return 2>/dev/null || true
        fi

        mv "$DISABLED" "$ACTIVE"
        echo "Worgoblin GlueParent.lua restored."
    fi

    mkdir -p "$AUDIT"
    cp -p "$ACTIVE" "$BACKUP"

    python3 - "$ACTIVE" <<'PY'
import sys
from pathlib import Path

path = Path(sys.argv[1])
text = path.read_text()

old = "PlayGlueAmbience(GlueAmbienceTracks[nameupper], 4.0);"
new = """local ambience = GlueAmbienceTracks and GlueAmbienceTracks[nameupper];
        if ( ambience ) then
                PlayGlueAmbience(ambience, 4.0);
        end"""

count = text.count(old)

if count != 1:
    raise SystemExit(f"Expected exactly one ambience call; found {count}")

path.write_text(text.replace(old, new, 1))
PY

    RESULT=$?

    if [ "$RESULT" -ne 0 ]; then
        cp -p "$BACKUP" "$ACTIVE"
        echo "RESULT: FAILED — original file restored"
    else
        echo
        echo "== Corrected SetBackgroundModel function =="
        nl -ba "$ACTIVE" | sed -n '382,399p'
        echo
        echo "RESULT: AMBIENCE NIL-GUARD INSTALLED"
        echo "Backup: $BACKUP"
    fi
fi

echo "===== END WORGOBLIN AMBIENCE FIX ====="
```

### new message 49, block 1

Raw node: `57ddb70b-eb1d-446d-9178-50bc55d6b6a7`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
EXPECTED_CLIENT="$ROOT/private/clients/worgoblin"
EXPECTED_PREFIX="$ROOT/private/runtime/proton/worgoblin-client"

echo "===== BEGIN WORGOBLIN LAUNCHER PATH AUDIT ====="

PIDS="$(pgrep -f '[W]ow\.exe' || true)"

if [ -z "$PIDS" ]; then
    echo "RESULT: NO RUNNING WOW.EXE FOUND"
else
    for PID in $PIDS; do
        echo
        echo "== PROCESS $PID =="

        printf 'COMMAND: '
        tr '\0' ' ' <"/proc/$PID/cmdline" 2>/dev/null
        echo

        printf 'WORKING_DIRECTORY: '
        readlink -f "/proc/$PID/cwd" 2>/dev/null || echo "UNAVAILABLE"

        printf 'EXECUTABLE: '
        readlink -f "/proc/$PID/exe" 2>/dev/null || echo "UNAVAILABLE"

        echo "ENVIRONMENT:"
        tr '\0' '\n' <"/proc/$PID/environ" 2>/dev/null |
            grep -E '^(STEAM_COMPAT_DATA_PATH|STEAM_COMPAT_CLIENT_INSTALL_PATH|WINEPREFIX|PWD)=' ||
            echo "NO RELEVANT VARIABLES FOUND"

        echo "PARENT_CHAIN:"
        CURRENT="$PID"
        for STEP in 1 2 3 4 5; do
            [ -r "/proc/$CURRENT/status" ] || break
            PPID_VALUE="$(awk '/^PPid:/ {print $2}' "/proc/$CURRENT/status")"
            printf 'PID=%s  ' "$CURRENT"
            tr '\0' ' ' <"/proc/$CURRENT/cmdline" 2>/dev/null
            echo
            [ "$PPID_VALUE" = "0" ] && break
            CURRENT="$PPID_VALUE"
        done
    done
fi

echo
echo "== EXPECTED MANUAL-LAUNCH VALUES =="
echo "WORKING_DIRECTORY=$EXPECTED_CLIENT"
echo "STEAM_COMPAT_DATA_PATH=$EXPECTED_PREFIX"
echo "EXECUTABLE=$EXPECTED_CLIENT/Wow.exe"

echo
echo "===== END WORGOBLIN LAUNCHER PATH AUDIT ====="
```

### new message 50, block 1

Raw node: `bb660615-5f4c-4fc4-adfc-e37973c2b772`. Local paths withheld where present.

```bash
TARGET_APPID=3143007011

echo "===== BEGIN STEAM WORGOBLIN SHORTCUT INSPECTION ====="

python3 - "$TARGET_APPID" <<'PY'
import struct
import sys
from pathlib import Path

target_unsigned = int(sys.argv[1])
target_signed = target_unsigned - (1 << 32) if target_unsigned >= (1 << 31) else target_unsigned

files = sorted(
    Path.home().glob(".local/share/Steam/userdata/*/config/shortcuts.vdf")
)

def read_cstring(data, pos):
    end = data.find(b"\x00", pos)
    if end < 0:
        raise ValueError("unterminated string")
    return data[pos:end].decode("utf-8", errors="replace"), end + 1

def parse_object(data, pos=0):
    result = {}

    while pos < len(data):
        field_type = data[pos]
        pos += 1

        if field_type == 8:
            return result, pos

        key, pos = read_cstring(data, pos)

        if field_type == 0:
            value, pos = parse_object(data, pos)
        elif field_type == 1:
            value, pos = read_cstring(data, pos)
        elif field_type == 2:
            value = struct.unpack_from("<i", data, pos)[0]
            pos += 4
        elif field_type == 7:
            value = struct.unpack_from("<Q", data, pos)[0]
            pos += 8
        else:
            raise ValueError(f"unsupported field type {field_type} for {key!r}")

        result[key] = value

    return result, pos

found = False

for path in files:
    try:
        parsed, _ = parse_object(path.read_bytes())
    except Exception as exc:
        print(f"PARSE_ERROR={path}: {exc}")
        continue

    shortcuts = parsed.get("shortcuts", {})

    for index, entry in shortcuts.items():
        appid = entry.get("appid")

        if appid not in (target_signed, target_unsigned):
            continue

        found = True
        print(f"FILE={path}")
        print(f"ENTRY={index}")
        print(f"APPID_SIGNED={appid}")
        print(f"APPID_UNSIGNED={appid & 0xFFFFFFFF}")
        print(f"APPNAME={entry.get('AppName', '')}")
        print(f"EXE={entry.get('Exe', '')}")
        print(f"STARTDIR={entry.get('StartDir', '')}")
        print(f"LAUNCHOPTIONS={entry.get('LaunchOptions', '')}")
        print(f"ICON={entry.get('icon', '')}")
        print()

if not found:
    print("RESULT: MATCHING STEAM SHORTCUT NOT FOUND")
else:
    print("RESULT: MATCHING STEAM SHORTCUT FOUND")

PY

echo "===== END STEAM WORGOBLIN SHORTCUT INSPECTION ====="
```

### new message 52, block 1

Raw node: `97285dc0-7fd2-49f9-808a-503450babd1b`. Withheld possible credential, private identifier, executable-patch or encoded material. Exact source retained.


### new message 56, block 1

Raw node: `3b922398-3715-4e93-9b3f-6a674fc770a7`. Withheld possible credential, private identifier, executable-patch or encoded material. Exact source retained.


### old message 2, block 1

Raw node: `7c21fd05-db40-47a8-b725-ba1851cfc523`. Withheld possible credential, private identifier, executable-patch or encoded material. Exact source retained.


