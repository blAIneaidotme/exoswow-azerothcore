# ARAC server setup — historical reconciliation

- New Markdown `extracted_chats/Azerothcore/ARAC server setup_6a5e9b2a-8394-83e8-94fc-ccff08acf531.md` blob `8f2a2b85483dcd99e78d28e7e708ca1185a2c130`; raw blob `aeaaf89155c7d36b10e90e71394a24f1947d5d11`.
- Original Markdown `exported_chats/ARAC server setup_6a5e9b2a-8394-83e8-94fc-ccff08acf531.md` blob `10bc68c7fd0bfe1c98df435190bcb88c1350c2d7`; raw blob `4f8249163cce4f5609b30af9efdab60d93ed323b` in original repo.
- 110/110 new and 136/136 old Markdown entries matched raw node text; raw active/total nodes 274/274 new, 264/264 old; 264 shared IDs. Older tool/progress details retained in source.
- 51 new / 51 old fenced blocks; 48 distinct new / 48 distinct old. 0 older-exclusive distinct fenced blocks; 0 blocks withheld conservatively from public derivative. 4 additional raw file-generation payload leads. Screenshot binaries not recovered; no visual revalidation.

## Findings

ARAC independently converted from Vanilla-only placeholder to dedicated realm and client profile; user logs indicate CharVariations.dbc zero-length files, preserved rollback, independent client patch, initially failed hostname due shared auth DB stopped, then operational. User insisted one launcher. Realm Control v3.1 initial direct Proton launch caused freeze/focus issues; staged correct Steam launch with profile symlink and 64-bit game ID, multiple downloadable patch revisions. User confirmed ARAC launch working. Worgoblin later broke because patch naming incorrect and log redirection targeted container-owned path; corrected patch filename and host-writable client logs; user confirmed Worgoblin options visible again. Preserve all launcher revision payloads; no game assets or private Steam identifiers distributed.

## Original repository comparison

Original control architecture docs describe prospective server control, not tested Steam profile manager. Isolated profiles solve compatibility, but single launcher requires profile switching and safe shared-auth dependencies. Do not treat ARAC and Worgoblin separately working as evidence of merged Ultimate.


### Historical Steam-launch patch generator — `888069dc-5ba8-47c8-a40a-7dc4661da43a`

3604 characters. Preserve generator instead of guessing Python string escape semantics. 
```python
from pathlib import Path

script = r'''#!/usr/bin/env bash
set -Eeuo pipefail

SCRIPT="[local-project-path]"
STAMP="$(date +%Y%m%d-%H%M%S)"
BACKUP="${SCRIPT}.before-steam-launch-${STAMP}"

printf '\n== Validate current Realm Control ==\n'
test -f "$SCRIPT"
bash -n "$SCRIPT"
grep -q '^VERSION="3\.1\.1"$' "$SCRIPT"
grep -q 'PROTON.*run' "$SCRIPT"

printf 'Script: %s\n' "$SCRIPT"
printf 'Backup: %s\n' "$BACKUP"

cp -a "$SCRIPT" "$BACKUP"

python3 - "$SCRIPT" <<'PY'
from pathlib import Path
import sys

path = Path(sys.argv[1])
text = path.read_text()

start = text.find("launch_client() {")
end_marker = "\n}\n\nstart_and_launch()"
end = text.find(end_marker, start)

if start < 0 or end < 0:
    raise SystemExit("ERROR: launch_client function boundaries were not found.")

end += 3

new_function = r'''launch_client() {
  local slug="$1"
  local profile client_dir client_exe
  local active active_target switch_link
  local steam_bin log_dir log_file

  valid_slug "$slug" || {
    fail "Unknown realm slug: $slug"
    return 1
  }

  check_static || return 1

  profile="${CLIENT_DIRS[$slug]:-}"
  [[ -n "$profile" ]] || {
    fail "No dedicated client profile exists yet for ${NAMES[$slug]}."
    return 1
  }

  client_dir="$(client_profile_dir "$slug")"
  client_exe="$client_dir/Wow.exe"
  active="$ROOT/private/clients/worgoblin"
  active_target="profiles/$profile"
  switch_link="${active}.switch.$$"
  steam_bin="$(command -v steam 2>/dev/null || true)"
  log_dir="$ROOT/linux/runtime/$slug/logs"
  log_file="$log_dir/client-launch.log"

  [[ -s "$client_exe" ]] || {
    fail "Client executable is missing: $client_exe"
    return 1
  }

  [[ -n "$steam_bin" && -x "$steam_bin" ]] || {
    fail "Steam executable is unavailable."
    return 1
  }

  [[ -L "$active" ]] || {
    fail "Active client path is not a symbolic link: $active"
    return 1
  }

  if pgrep -x Wow.exe >/dev/null 2>&1; then
    fail "World of Warcraft is already running. Close it before switching profiles."
    return 1
  fi

  mkdir -p "$log_dir"
  rm -f "$switch_link"

  ln -s "$active_target" "$switch_link"
  mv -Tf "$switch_link" "$active"

  if [[ "$(readlink -f "$active")" != "$(readlink -f "$client_dir")" ]]; then
    fail "Active-client profile switch failed."
    return 1
  fi

  printf 'Active client profile: %s\n' "${NAMES[$slug]}"
  printf '  Profile: %s\n' "$client_dir"
  printf 'Launching through the existing Steam shortcut...\n'

  nohup "$steam_bin" "steam://rungameid/$WOW_SHORTCUT_APPID" \
    >>"$log_file" 2>&1 &

  printf 'Steam launch requested for %s.\n' "${NAMES[$slug]}"
  printf 'Client log: %s\n' "$log_file"
}'''

updated = text[:start] + new_function + text[end:]
path.write_text(updated)
PY

chmod 0755 "$SCRIPT"

if ! bash -n "$SCRIPT"; then
  printf 'ERROR: Edited script failed syntax validation. Restoring backup.\n' >&2
  cp -a "$BACKUP" "$SCRIPT"
  exit 1
fi

if grep -q 'PROTON.*run' "$SCRIPT"; then
  printf 'ERROR: Direct-Proton launch code still exists. Restoring backup.\n' >&2
  cp -a "$BACKUP" "$SCRIPT"
  exit 1
fi

printf '\n== Installed Steam launch method ==\n'
grep -nE \
  'active_target=|mv -Tf|pgrep -x Wow.exe|steam://rungameid' \
  "$SCRIPT"

printf '\n== Current active profile ==\n'
readlink -f \
  [local-project-path]

printf '\n== STEAM PROFILE LAUNCH PATCH COMPLETE ==\n'
printf 'Rollback backup: %s\n' "$BACKUP"
'''

path = Path("/mnt/data/patch_blaine_realm_control_steam_launch.sh")
path.write_text(script)
path.chmod(0o755)
print(path)

```

### Historical Steam-launch patch generator — `5a8162e4-094a-4e4d-9dd7-135571cbc210`

3673 characters. Preserve generator instead of guessing Python string escape semantics. 
```python
from pathlib import Path

script = """#!/usr/bin/env bash
set -Eeuo pipefail

SCRIPT="[local-project-path]"
STAMP="$(date +%Y%m%d-%H%M%S)"
BACKUP="${SCRIPT}.before-steam-launch-${STAMP}"

printf '\\n== Validate current Realm Control ==\\n'
test -f "$SCRIPT"
bash -n "$SCRIPT"
grep -q '^VERSION="3\\.1\\.1"$' "$SCRIPT"
grep -q 'PROTON.*run' "$SCRIPT"

printf 'Script: %s\\n' "$SCRIPT"
printf 'Backup: %s\\n' "$BACKUP"

cp -a "$SCRIPT" "$BACKUP"

python3 - "$SCRIPT" <<'PY'
from pathlib import Path
import sys

path = Path(sys.argv[1])
text = path.read_text()

start = text.find("launch_client() {")
end_marker = "\\n}\\n\\nstart_and_launch()"
end = text.find(end_marker, start)

if start < 0 or end < 0:
    raise SystemExit("ERROR: launch_client function boundaries were not found.")

end += 3

new_function = r'''launch_client() {
  local slug="$1"
  local profile client_dir client_exe
  local active active_target switch_link
  local steam_bin log_dir log_file

  valid_slug "$slug" || {
    fail "Unknown realm slug: $slug"
    return 1
  }

  check_static || return 1

  profile="${CLIENT_DIRS[$slug]:-}"
  [[ -n "$profile" ]] || {
    fail "No dedicated client profile exists yet for ${NAMES[$slug]}."
    return 1
  }

  client_dir="$(client_profile_dir "$slug")"
  client_exe="$client_dir/Wow.exe"
  active="$ROOT/private/clients/worgoblin"
  active_target="profiles/$profile"
  switch_link="${active}.switch.$$"
  steam_bin="$(command -v steam 2>/dev/null || true)"
  log_dir="$ROOT/linux/runtime/$slug/logs"
  log_file="$log_dir/client-launch.log"

  [[ -s "$client_exe" ]] || {
    fail "Client executable is missing: $client_exe"
    return 1
  }

  [[ -n "$steam_bin" && -x "$steam_bin" ]] || {
    fail "Steam executable is unavailable."
    return 1
  }

  [[ -L "$active" ]] || {
    fail "Active client path is not a symbolic link: $active"
    return 1
  }

  if pgrep -x Wow.exe >/dev/null 2>&1; then
    fail "World of Warcraft is already running. Close it before switching profiles."
    return 1
  fi

  mkdir -p "$log_dir"
  rm -f "$switch_link"

  ln -s "$active_target" "$switch_link"
  mv -Tf "$switch_link" "$active"

  if [[ "$(readlink -f "$active")" != "$(readlink -f "$client_dir")" ]]; then
    fail "Active-client profile switch failed."
    return 1
  fi

  printf 'Active client profile: %s\\n' "${NAMES[$slug]}"
  printf '  Profile: %s\\n' "$client_dir"
  printf 'Launching through the existing Steam shortcut...\\n'

  nohup "$steam_bin" "steam://rungameid/$WOW_SHORTCUT_APPID" \\
    >>"$log_file" 2>&1 &

  printf 'Steam launch requested for %s.\\n' "${NAMES[$slug]}"
  printf 'Client log: %s\\n' "$log_file"
}'''

updated = text[:start] + new_function + text[end:]
path.write_text(updated)
PY

chmod 0755 "$SCRIPT"

if ! bash -n "$SCRIPT"; then
  printf 'ERROR: Edited script failed syntax validation. Restoring backup.\\n' >&2
  cp -a "$BACKUP" "$SCRIPT"
  exit 1
fi

if grep -q 'PROTON.*run' "$SCRIPT"; then
  printf 'ERROR: Direct-Proton launch code still exists. Restoring backup.\\n' >&2
  cp -a "$BACKUP" "$SCRIPT"
  exit 1
fi

printf '\\n== Installed Steam launch method ==\\n'
grep -nE \\
  'active_target=|mv -Tf|pgrep -x Wow.exe|steam://rungameid' \\
  "$SCRIPT"

printf '\\n== Current active profile ==\\n'
readlink -f \\
  [local-project-path]

printf '\\n== STEAM PROFILE LAUNCH PATCH COMPLETE ==\\n'
printf 'Rollback backup: %s\\n' "$BACKUP"
"""

path = Path("/mnt/data/patch_blaine_realm_control_steam_launch.sh")
path.write_text(script)
path.chmod(0o755)
print(f"Created {path} ({path.stat().st_size} bytes)")

```

### Historical Steam-launch patch generator — `6e45f174-b43a-44a7-bfdf-c2ef6f063403`

3678 characters. Preserve generator instead of guessing Python string escape semantics. 
```python
from pathlib import Path

script = r'''#!/usr/bin/env bash
set -Eeuo pipefail

SCRIPT="[local-project-path]"
STAMP="$(date +%Y%m%d-%H%M%S)"
BACKUP="${SCRIPT}.before-steam-launch-v2-${STAMP}"

printf '\n== Validate current Realm Control ==\n'
test -f "$SCRIPT"
bash -n "$SCRIPT"
grep -q '^VERSION="3\.1\.1"$' "$SCRIPT"
grep -q 'PROTON.*run' "$SCRIPT"

printf 'Script: %s\n' "$SCRIPT"
printf 'Backup: %s\n' "$BACKUP"

cp -a "$SCRIPT" "$BACKUP"

python3 - "$SCRIPT" <<'PY'
from pathlib import Path
import re
import sys

path = Path(sys.argv[1])
text = path.read_text()

pattern = re.compile(
    r'^launch_client\(\) \{\n.*?(?=^start_and_launch\(\) \{\n)',
    re.MULTILINE | re.DOTALL,
)

new_function = r'''launch_client() {
  local slug="$1"
  local profile client_dir client_exe
  local active active_target switch_link
  local steam_bin log_dir log_file

  valid_slug "$slug" || {
    fail "Unknown realm slug: $slug"
    return 1
  }

  check_static || return 1

  profile="${CLIENT_DIRS[$slug]:-}"
  [[ -n "$profile" ]] || {
    fail "No dedicated client profile exists yet for ${NAMES[$slug]}."
    return 1
  }

  client_dir="$(client_profile_dir "$slug")"
  client_exe="$client_dir/Wow.exe"
  active="$ROOT/private/clients/worgoblin"
  active_target="profiles/$profile"
  switch_link="${active}.switch.$$"
  steam_bin="$(command -v steam 2>/dev/null || true)"
  log_dir="$ROOT/linux/runtime/$slug/logs"
  log_file="$log_dir/client-launch.log"

  [[ -s "$client_exe" ]] || {
    fail "Client executable is missing: $client_exe"
    return 1
  }

  [[ -n "$steam_bin" && -x "$steam_bin" ]] || {
    fail "Steam executable is unavailable."
    return 1
  }

  [[ -L "$active" ]] || {
    fail "Active client path is not a symbolic link: $active"
    return 1
  }

  if pgrep -x Wow.exe >/dev/null 2>&1; then
    fail "World of Warcraft is already running. Close it before switching profiles."
    return 1
  fi

  mkdir -p "$log_dir"
  rm -f "$switch_link"

  ln -s "$active_target" "$switch_link"
  mv -Tf "$switch_link" "$active"

  if [[ "$(readlink -f "$active")" != "$(readlink -f "$client_dir")" ]]; then
    fail "Active-client profile switch failed."
    return 1
  fi

  printf 'Active client profile: %s\n' "${NAMES[$slug]}"
  printf '  Profile: %s\n' "$client_dir"
  printf 'Launching through the existing Steam shortcut...\n'

  nohup "$steam_bin" "steam://rungameid/$WOW_SHORTCUT_APPID" \
    >>"$log_file" 2>&1 &

  printf 'Steam launch requested for %s.\n' "${NAMES[$slug]}"
  printf 'Client log: %s\n' "$log_file"
}

'''

updated, count = pattern.subn(new_function, text, count=1)

if count != 1:
    raise SystemExit(
        f"ERROR: expected one launch_client function, replaced {count}."
    )

path.write_text(updated)
PY

chmod 0755 "$SCRIPT"

if ! bash -n "$SCRIPT"; then
  printf 'ERROR: Edited script failed syntax validation. Restoring backup.\n' >&2
  cp -a "$BACKUP" "$SCRIPT"
  exit 1
fi

if grep -q 'PROTON.*run' "$SCRIPT"; then
  printf 'ERROR: Direct-Proton launch code still exists. Restoring backup.\n' >&2
  cp -a "$BACKUP" "$SCRIPT"
  exit 1
fi

printf '\n== Installed Steam launch method ==\n'
grep -nE \
  'active_target=|mv -Tf|pgrep -x Wow.exe|steam://rungameid' \
  "$SCRIPT"

printf '\n== Current active profile ==\n'
readlink -f \
  [local-project-path]

printf '\n== STEAM PROFILE LAUNCH PATCH COMPLETE ==\n'
printf 'Rollback backup: %s\n' "$BACKUP"
'''

path = Path("/mnt/data/patch_blaine_realm_control_steam_launch_v2.sh")
path.write_text(script)
path.chmod(0o755)
print(f"Created {path} ({path.stat().st_size} bytes)")

```

### Historical Steam-launch patch generator — `7324c95c-2cad-458e-9859-706200c37ad3`

3709 characters. Preserve generator instead of guessing Python string escape semantics. 
```python
from pathlib import Path

script = """#!/usr/bin/env bash
set -Eeuo pipefail

SCRIPT="[local-project-path]"
STAMP="$(date +%Y%m%d-%H%M%S)"
BACKUP="${SCRIPT}.before-steam-launch-v2-${STAMP}"

printf '\\n== Validate current Realm Control ==\\n'
test -f "$SCRIPT"
bash -n "$SCRIPT"
grep -q '^VERSION="3\\.1\\.1"$' "$SCRIPT"
grep -q 'PROTON.*run' "$SCRIPT"

printf 'Script: %s\\n' "$SCRIPT"
printf 'Backup: %s\\n' "$BACKUP"

cp -a "$SCRIPT" "$BACKUP"

python3 - "$SCRIPT" <<'PY'
from pathlib import Path
import re
import sys

path = Path(sys.argv[1])
text = path.read_text()

pattern = re.compile(
    r'^launch_client\\(\\) \\{\\n.*?(?=^start_and_launch\\(\\) \\{\\n)',
    re.MULTILINE | re.DOTALL,
)

new_function = r'''launch_client() {
  local slug="$1"
  local profile client_dir client_exe
  local active active_target switch_link
  local steam_bin log_dir log_file

  valid_slug "$slug" || {
    fail "Unknown realm slug: $slug"
    return 1
  }

  check_static || return 1

  profile="${CLIENT_DIRS[$slug]:-}"
  [[ -n "$profile" ]] || {
    fail "No dedicated client profile exists yet for ${NAMES[$slug]}."
    return 1
  }

  client_dir="$(client_profile_dir "$slug")"
  client_exe="$client_dir/Wow.exe"
  active="$ROOT/private/clients/worgoblin"
  active_target="profiles/$profile"
  switch_link="${active}.switch.$$"
  steam_bin="$(command -v steam 2>/dev/null || true)"
  log_dir="$ROOT/linux/runtime/$slug/logs"
  log_file="$log_dir/client-launch.log"

  [[ -s "$client_exe" ]] || {
    fail "Client executable is missing: $client_exe"
    return 1
  }

  [[ -n "$steam_bin" && -x "$steam_bin" ]] || {
    fail "Steam executable is unavailable."
    return 1
  }

  [[ -L "$active" ]] || {
    fail "Active client path is not a symbolic link: $active"
    return 1
  }

  if pgrep -x Wow.exe >/dev/null 2>&1; then
    fail "World of Warcraft is already running. Close it before switching profiles."
    return 1
  fi

  mkdir -p "$log_dir"
  rm -f "$switch_link"

  ln -s "$active_target" "$switch_link"
  mv -Tf "$switch_link" "$active"

  if [[ "$(readlink -f "$active")" != "$(readlink -f "$client_dir")" ]]; then
    fail "Active-client profile switch failed."
    return 1
  fi

  printf 'Active client profile: %s\\n' "${NAMES[$slug]}"
  printf '  Profile: %s\\n' "$client_dir"
  printf 'Launching through the existing Steam shortcut...\\n'

  nohup "$steam_bin" "steam://rungameid/$WOW_SHORTCUT_APPID" \\
    >>"$log_file" 2>&1 &

  printf 'Steam launch requested for %s.\\n' "${NAMES[$slug]}"
  printf 'Client log: %s\\n' "$log_file"
}

'''

updated, count = pattern.subn(new_function, text, count=1)

if count != 1:
    raise SystemExit(
        f"ERROR: expected one launch_client function, replaced {count}."
    )

path.write_text(updated)
PY

chmod 0755 "$SCRIPT"

if ! bash -n "$SCRIPT"; then
  printf 'ERROR: Edited script failed syntax validation. Restoring backup.\\n' >&2
  cp -a "$BACKUP" "$SCRIPT"
  exit 1
fi

if grep -q 'PROTON.*run' "$SCRIPT"; then
  printf 'ERROR: Direct-Proton launch code still exists. Restoring backup.\\n' >&2
  cp -a "$BACKUP" "$SCRIPT"
  exit 1
fi

printf '\\n== Installed Steam launch method ==\\n'
grep -nE \\
  'active_target=|mv -Tf|pgrep -x Wow.exe|steam://rungameid' \\
  "$SCRIPT"

printf '\\n== Current active profile ==\\n'
readlink -f \\
  [local-project-path]

printf '\\n== STEAM PROFILE LAUNCH PATCH COMPLETE ==\\n'
printf 'Rollback backup: %s\\n' "$BACKUP"
"""

path = Path("/mnt/data/patch_blaine_realm_control_steam_launch_v2.sh")
path.write_text(script)
path.chmod(0o755)
print(f"Created {path} ({path.stat().st_size} bytes)")

```

## Recovered fenced artifacts, ordered

### new message 2, block 1

Raw node: `6cf1d5de-cd4e-4441-b590-03be3d3790f1`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"

printf '\n== ARAC/template directories ==\n'
find "$ROOT" -maxdepth 6 -type d \
  \( -iname '*arac*' -o -iname '*template*' \) \
  -print 2>/dev/null | sort

printf '\n== ARAC/template containers ==\n'
[local-home-path] ps -a \
  --format '{{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}' |
  grep -Ei 'arac|template' || true

printf '\n== ARAC realm/config references ==\n'
grep -RInE \
  'ARAC|arac|8088|REALM_ID[^0-9]*4|blaine-ac-arac' \
  "$ROOT/linux/containers" \
  "$ROOT/linux/runtime" \
  "$ROOT/linux/databases" \
  "$ROOT/repositories/derived" \
  2>/dev/null | head -n 300
```

### new message 6, block 1

Raw node: `430df700-78df-4d3b-aeee-4fb6bf0bc228`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"

printf '\n== ARAC/template directories ==\n'
find "$ROOT" -maxdepth 6 -type d \
  \( -iname '*arac*' -o -iname '*template*' \) \
  -print 2>/dev/null | sort

printf '\n== ARAC/template containers ==\n'
[local-home-path] ps -a \
  --format '{{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}' |
  grep -Ei 'arac|template' || true

printf '\n== ARAC realm/config references ==\n'
grep -RInE \
  'ARAC|arac|8088|REALM_ID[^0-9]*4|blaine-ac-arac' \
  "$ROOT/linux/containers" \
  "$ROOT/linux/runtime" \
  "$ROOT/linux/databases" \
  "$ROOT/repositories/derived" \
  2>/dev/null | head -n 300
```

### new message 7, block 1

Raw node: `7e2cfb78-894f-404b-91bf-195e6e56130f`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
SRC="$ROOT/repositories/derived/azerothcore-wotlk-arac"
INTAKE="$ROOT/private/intake/20260719/mods/arac"
PREAUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/arac"
COMPOSE="$ROOT/linux/containers/arac/compose.yaml"
RUNTIME="$ROOT/linux/runtime/arac"

printf '\n== ARAC source repository ==\n'
git -C "$SRC" status --short --branch
printf 'HEAD: '
git -C "$SRC" rev-parse HEAD
git -C "$SRC" log -1 --format='Commit: %H%nDate: %cI%nSubject: %s'
printf '\nRemotes:\n'
git -C "$SRC" remote -v

printf '\n== Modules currently present in ARAC source ==\n'
find "$SRC/modules" \
  -mindepth 1 -maxdepth 2 \
  -printf '%y  %p\n' 2>/dev/null | sort

printf '\n== ARAC-specific paths already in source ==\n'
find "$SRC" -maxdepth 5 \
  \( -iname '*arac*' -o -iname '*all*race*class*' \) \
  -printf '%y  %p\n' 2>/dev/null | sort

printf '\n== Private ARAC intake contents ==\n'
find "$INTAKE" -type f \
  -printf '%10s bytes  %p\n' 2>/dev/null | sort

printf '\n== ARAC pre-install audit contents ==\n'
find "$PREAUDIT" -type f \
  -printf '%10s bytes  %p\n' 2>/dev/null | sort

printf '\n== Intake file signatures ==\n'
find "$INTAKE" "$PREAUDIT" -type f -print0 2>/dev/null |
  sort -z |
  xargs -0 -r sha256sum

printf '\n== ARAC compose definition ==\n'
sed -n '1,180p' "$COMPOSE"

printf '\n== Existing ARAC runtime data summary ==\n'
du -sh "$RUNTIME"/* 2>/dev/null
find "$RUNTIME/data" -maxdepth 2 -type f \
  -printf '%10s bytes  %p\n' 2>/dev/null |
  sort | head -n 120
```

### new message 8, block 1

Raw node: `b7c1dd1a-f9cf-4724-99d0-b0798256b63b`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
SRC="$ROOT/repositories/derived/azerothcore-wotlk-arac"
INTAKE="$ROOT/private/intake/20260719/mods/arac"
PREAUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/arac"
COMPOSE="$ROOT/linux/containers/arac/compose.yaml"
DBC="$ROOT/linux/runtime/arac/data/dbc"

printf '\n== ARAC SOURCE STATUS ==\n'
git -C "$SRC" status --short --branch
printf 'HEAD: '
git -C "$SRC" rev-parse HEAD
git -C "$SRC" log -1 --format='DATE: %cI%nSUBJECT: %s'
printf '\nREMOTES:\n'
git -C "$SRC" remote -v

printf '\n== CURRENT SOURCE MODULES ==\n'
find "$SRC/modules" -mindepth 1 -maxdepth 1 -type d \
  -printf '%f\n' 2>/dev/null | sort

printf '\n== ARAC INTAKE DIRECTORY STRUCTURE ==\n'
find "$INTAKE" "$PREAUDIT" -maxdepth 3 \
  -printf '%y  %p\n' 2>/dev/null | sort | head -n 160

printf '\n== ARAC INSTALLATION ARTIFACTS ==\n'
find "$INTAKE" "$PREAUDIT" -type f \
  \( -iname 'README*' \
     -o -iname '*.sql' \
     -o -iname '*.dbc' \
     -o -iname '*.mpq' \
     -o -iname '*.patch' \
     -o -iname 'CMakeLists.txt' \) \
  -printf '%10s bytes  %p\n' 2>/dev/null | sort

printf '\n== COMPOSE BUILD AND IMAGE SETTINGS ==\n'
grep -nE \
  'context:|dockerfile:|image:|container_name:|AC_REALM_ID|8088|runtime/arac|builds/arac' \
  "$COMPOSE"

printf '\n== ZERO-BYTE ARAC DBC FILES ==\n'
find "$DBC" -maxdepth 1 -type f -size 0 \
  -printf '%f\n' 2>/dev/null | sort

printf '\n== DBC TOTALS ==\n'
printf 'DBC files: '
find "$DBC" -maxdepth 1 -type f 2>/dev/null | wc -l
printf 'Zero-byte DBC files: '
find "$DBC" -maxdepth 1 -type f -size 0 2>/dev/null | wc -l
```

### new message 10, block 1

Raw node: `f2889ff1-7407-4eff-8b19-99bb7a1efd80`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
MOD="$ROOT/private/intake/20260719/mods/arac/upstream/mod-arac"
SQL="$MOD/data/sql/db-world/arac.sql"
DBC_SRC="$MOD/patch-contents/DBFilesContent"
DBC_DST="$ROOT/linux/runtime/arac/data/dbc"
COMPOSE="$ROOT/linux/containers/arac/compose.yaml"
SRC="$ROOT/repositories/derived/azerothcore-wotlk-arac"

printf '\n== ARAC UPSTREAM REVISION ==\n'
git -C "$MOD" status --short --branch
printf 'HEAD: '
git -C "$MOD" rev-parse HEAD
git -C "$MOD" log -1 --format='DATE: %cI%nSUBJECT: %s'
printf '\nREMOTES:\n'
git -C "$MOD" remote -v

printf '\n== README ==\n'
cat "$MOD/README.md"

printf '\n== SQL STATEMENT SUMMARY ==\n'
grep -Ein \
  '^[[:space:]]*(CREATE|DROP|ALTER|TRUNCATE|REPLACE|INSERT|UPDATE|DELETE|RENAME|SET|USE)[[:space:]]' \
  "$SQL" | head -n 240

printf '\n== SQL TABLES REFERENCED ==\n'
grep -Eio \
  '(FROM|INTO|UPDATE|TABLE|JOIN)[[:space:]]+`?[A-Za-z0-9_]+' \
  "$SQL" |
  sed -E 's/^(FROM|INTO|UPDATE|TABLE|JOIN)[[:space:]]+`?//I' |
  sort -u

printf '\n== REQUIRED DBC COMPARISON ==\n'
for dbc in CharBaseInfo.dbc CharStartOutfit.dbc SkillRaceClassInfo.dbc; do
  printf '\n-- %s --\n' "$dbc"

  if [ -f "$DBC_SRC/$dbc" ]; then
    stat -c 'ARAC source:  %s bytes  %n' "$DBC_SRC/$dbc"
    sha256sum "$DBC_SRC/$dbc"
  else
    echo 'ARAC source: MISSING'
  fi

  if [ -f "$DBC_DST/$dbc" ]; then
    stat -c 'Runtime copy: %s bytes  %n' "$DBC_DST/$dbc"
    sha256sum "$DBC_DST/$dbc"
  else
    echo 'Runtime copy: MISSING'
  fi

  if cmp -s "$DBC_SRC/$dbc" "$DBC_DST/$dbc"; then
    echo 'Comparison: IDENTICAL'
  else
    echo 'Comparison: DIFFERENT'
  fi
done

printf '\n== CLIENT-DATA INITIALIZER DEFINITION ==\n'
sed -n '48,65p' "$COMPOSE"

printf '\n== CLIENT-DATA DOCKERFILE LOGIC ==\n'
grep -RInE \
  'client-data|dbc|maps|vmaps|mmaps|COPY|rsync|cp ' \
  "$SRC/apps/docker" \
  2>/dev/null | head -n 240
```

### new message 11, block 1

Raw node: `aabe52bb-d3df-4cd1-8d04-0ef5dea88d87`. Local paths withheld where present.

```bash id="jmq6yq"
set -Eeuo pipefail

ROOT="[local-project-path]"
COMPOSE_DIR="$ROOT/linux/containers/arac"
MOD="$ROOT/private/intake/20260719/mods/arac/upstream/mod-arac"
SQL="$MOD/data/sql/db-world/arac.sql"
DBC_SRC="$MOD/patch-contents/DBFilesContent"
DBC_DST="$ROOT/linux/runtime/arac/data/dbc"
STAMP="$(date +%Y%m%d-%H%M%S)"
BACKUP="$ROOT/linux/backups/arac/pre-mod-arac-$STAMP"
DOCKER="[local-home-path]"
DB_CONTAINER="blaine-ac-arac-database"

printf '\n== Validate ARAC installation sources ==\n'

test -s "$SQL"

for dbc in \
  CharBaseInfo.dbc \
  CharStartOutfit.dbc \
  SkillRaceClassInfo.dbc
do
  test -s "$DBC_SRC/$dbc"
  test -f "$DBC_DST/$dbc"
done

printf 'ARAC revision: '
git -C "$MOD" rev-parse HEAD

printf 'SQL SHA-256: '
sha256sum "$SQL"

printf '\n== Create rollback directory ==\n'

mkdir -p "$BACKUP/original-dbc"

cp -a \
  "$DBC_DST/CharBaseInfo.dbc" \
  "$DBC_DST/CharStartOutfit.dbc" \
  "$DBC_DST/SkillRaceClassInfo.dbc" \
  "$BACKUP/original-dbc/"

printf 'Rollback directory: %s\n' "$BACKUP"

printf '\n== Start only the ARAC database ==\n'

cd "$COMPOSE_DIR"
"$DOCKER" compose up -d database

DB_HEALTH=""

for attempt in $(seq 1 60); do
  DB_HEALTH="$("$DOCKER" inspect \
    --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
    "$DB_CONTAINER" 2>/dev/null || true)"

  [ "$DB_HEALTH" = "healthy" ] && break
  sleep 2
done

if [ "$DB_HEALTH" != "healthy" ]; then
  echo "ERROR: ARAC database did not become healthy."
  "$DOCKER" logs --tail 100 "$DB_CONTAINER" 2>&1 || true
  exit 1
fi

echo "Database health: $DB_HEALTH"

printf '\n== Back up complete ARAC world database ==\n'

"$DOCKER" exec "$DB_CONTAINER" sh -lc \
  'mysqldump --single-transaction --routines --triggers --events \
     -uroot -p"$MYSQL_ROOT_PASSWORD" acore_world' |
  gzip -1 > "$BACKUP/acore_world-before-mod-arac.sql.gz"

gzip -t "$BACKUP/acore_world-before-mod-arac.sql.gz"

stat -c 'Backup size: %s bytes' \
  "$BACKUP/acore_world-before-mod-arac.sql.gz"

sha256sum \
  "$BACKUP/acore_world-before-mod-arac.sql.gz" |
  tee "$BACKUP/acore_world-before-mod-arac.sql.gz.sha256"

printf '\n== Apply upstream ARAC world SQL ==\n'

"$DOCKER" exec -i "$DB_CONTAINER" sh -lc \
  'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" acore_world' \
  < "$SQL"

printf '\n== Verify affected database tables ==\n'

"$DOCKER" exec "$DB_CONTAINER" sh -lc \
  'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
    SELECT '\''playercreateinfo'\'', COUNT(*)
      FROM acore_world.playercreateinfo;

    SELECT '\''playercreateinfo_action'\'', COUNT(*)
      FROM acore_world.playercreateinfo_action;

    SELECT '\''playercreateinfo_spell_custom'\'', COUNT(*)
      FROM acore_world.playercreateinfo_spell_custom;

    SELECT '\''unrestricted_skill_rows'\'', COUNT(*)
      FROM acore_world.playercreateinfo_skills
      WHERE raceMask = 0;

    SELECT '\''ARAC_totem_models'\'', COUNT(*)
      FROM acore_world.player_totem_model
      WHERE RaceID IN (1,4,5,7,10);

    SELECT '\''ARAC_quest_race_masks'\'', COUNT(*)
      FROM acore_world.quest_template qt
      INNER JOIN acore_world.quest_template_addon qta
        ON qta.ID = qt.ID
      WHERE qta.AllowableRaces = 1791;
  "'

printf '\n== Install ARAC server DBC files ==\n'

for dbc in \
  CharBaseInfo.dbc \
  CharStartOutfit.dbc \
  SkillRaceClassInfo.dbc
do
  install -m 0644 "$DBC_SRC/$dbc" "$DBC_DST/$dbc"

  if ! cmp -s "$DBC_SRC/$dbc" "$DBC_DST/$dbc"; then
    echo "ERROR: DBC verification failed: $dbc"
    exit 1
  fi

  stat -c '%n  %s bytes' "$DBC_DST/$dbc"
  sha256sum "$DBC_DST/$dbc"
done

printf '\n== Record installation provenance ==\n'

{
  echo "Installed: $(date --iso-8601=seconds)"
  echo "ARAC revision: $(git -C "$MOD" rev-parse HEAD)"
  echo "Core revision: $(git -C "$ROOT/repositories/derived/azerothcore-wotlk-arac" rev-parse HEAD)"
  echo "SQL source: $SQL"
  echo "SQL SHA-256: $(sha256sum "$SQL" | awk '{print $1}')"
  echo "Rollback directory: $BACKUP"
  echo
  echo "Installed DBC files:"
  sha256sum \
    "$DBC_DST/CharBaseInfo.dbc" \
    "$DBC_DST/CharStartOutfit.dbc" \
    "$DBC_DST/SkillRaceClassInfo.dbc"
} | tee "$BACKUP/INSTALLATION.txt"

printf '\n== Stop ARAC database ==\n'

"$DOCKER" compose stop database

printf '\n== SERVER-SIDE ARAC INSTALLATION COMPLETE ==\n'
printf 'Rollback assets: %s\n' "$BACKUP"
printf 'ARAC worldserver remains stopped pending client preparation.\n'
```

### new message 13, block 1

Raw node: `36d75c08-9598-49ba-b8cc-fb690bd5e6cc`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
DOCKER="[local-home-path]"
MOD="$ROOT/private/intake/20260719/mods/arac/upstream/mod-arac"
DBC_SRC="$MOD/patch-contents/DBFilesContent"
DBC_DST="$ROOT/linux/runtime/arac/data/dbc"
BACKUPS="$ROOT/linux/backups/arac"
DB="blaine-ac-arac-database"

printf '\n== ARAC CONTAINER STATUS ==\n'
"$DOCKER" ps -a \
  --filter 'name=blaine-ac-arac' \
  --format '{{.Names}}\t{{.Status}}\t{{.Image}}' \
  2>&1

printf '\n== LATEST ARAC BACKUP DIRECTORY ==\n'
LATEST_BACKUP="$(
  find "$BACKUPS" -mindepth 1 -maxdepth 1 -type d \
    -name 'pre-mod-arac-*' -printf '%T@ %p\n' 2>/dev/null |
  sort -nr |
  head -n 1 |
  cut -d' ' -f2-
)"

if [ -n "$LATEST_BACKUP" ]; then
  echo "$LATEST_BACKUP"
  find "$LATEST_BACKUP" -maxdepth 2 -type f \
    -printf '%10s bytes  %p\n' 2>/dev/null | sort

  if [ -f "$LATEST_BACKUP/acore_world-before-mod-arac.sql.gz" ]; then
    printf '\nDatabase backup test: '
    if gzip -t "$LATEST_BACKUP/acore_world-before-mod-arac.sql.gz" 2>/dev/null; then
      echo "VALID"
    else
      echo "INVALID OR INCOMPLETE"
    fi
  fi
else
  echo "No ARAC installation backup directory was created."
fi

printf '\n== CURRENT ARAC DBC STATE ==\n'
for dbc in \
  CharBaseInfo.dbc \
  CharStartOutfit.dbc \
  SkillRaceClassInfo.dbc
do
  printf '\n-- %s --\n' "$dbc"

  stat -c 'Runtime: %s bytes' "$DBC_DST/$dbc" 2>/dev/null ||
    echo "Runtime: MISSING"

  if cmp -s "$DBC_SRC/$dbc" "$DBC_DST/$dbc" 2>/dev/null; then
    echo "ARAC replacement: INSTALLED"
  else
    echo "ARAC replacement: NOT INSTALLED"
  fi
done

printf '\n== DATABASE AVAILABILITY ==\n'
DB_RUNNING="$("$DOCKER" inspect -f '{{.State.Running}}' "$DB" 2>/dev/null)"

if [ "$DB_RUNNING" = "true" ]; then
  echo "ARAC database is running."

  printf '\n== POSSIBLE ARAC SQL RESULTS ==\n'
  "$DOCKER" exec "$DB" sh -lc \
    'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
      SELECT '\''playercreateinfo_rows'\'', COUNT(*)
        FROM acore_world.playercreateinfo;

      SELECT '\''unrestricted_skill_rows'\'', COUNT(*)
        FROM acore_world.playercreateinfo_skills
        WHERE raceMask = 0;

      SELECT '\''ARAC_totem_models'\'', COUNT(*)
        FROM acore_world.player_totem_model
        WHERE RaceID IN (1,4,5,7,10);
    "' 2>&1
else
  echo "ARAC database is not running, so SQL state was not queried."
fi

printf '\n== RECENT DATABASE LOGS ==\n'
"$DOCKER" logs --tail 60 "$DB" 2>&1 || true

printf '\n== AUDIT COMPLETE ==\n'
printf 'Press Enter to return to the prompt: '
read -r
```

### new message 15, block 1

Raw node: `274c8c55-4676-4f8b-a7ce-a2bb756b8d0f`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"

printf '\n== CharVariations.dbc across realms ==\n'

for realm in \
  vanilla-wotlk \
  faction-free \
  wargoblin \
  arac \
  ultimate
do
  FILE="$ROOT/linux/runtime/$realm/data/dbc/CharVariations.dbc"

  printf '\n-- %s --\n' "$realm"

  if [ -f "$FILE" ]; then
    stat -c 'Size: %s bytes' "$FILE"
    sha256sum "$FILE"
  else
    echo "MISSING"
  fi
done
```

### new message 17, block 1

Raw node: `6c04f757-1c1b-4036-b000-e47277ca21a3`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
DOCKER="[local-home-path]"
COMPOSE_DIR="$ROOT/linux/containers/arac"
MOD="$ROOT/private/intake/20260719/mods/arac/upstream/mod-arac"
DBC_SRC="$MOD/patch-contents/DBFilesContent"
DBC_DST="$ROOT/linux/runtime/arac/data/dbc"

BACKUP="$(
  find "$ROOT/linux/backups/arac" \
    -mindepth 1 -maxdepth 1 -type d \
    -name 'pre-mod-arac-*' \
    -printf '%T@ %p\n' 2>/dev/null |
  sort -nr |
  head -n 1 |
  cut -d' ' -f2-
)"

printf '\n== Validate existing rollback backup ==\n'

if [ -z "$BACKUP" ]; then
  echo "ERROR: No ARAC rollback directory found."
else
  echo "Rollback directory: $BACKUP"
fi

if gzip -t "$BACKUP/acore_world-before-mod-arac.sql.gz" 2>/dev/null; then
  echo "Database backup: VALID"
else
  echo "ERROR: Database backup is invalid or missing."
fi

printf '\n== Install ARAC server DBC files ==\n'

INSTALL_OK=1

for dbc in \
  CharBaseInfo.dbc \
  CharStartOutfit.dbc \
  SkillRaceClassInfo.dbc
do
  printf '\n-- %s --\n' "$dbc"

  if [ ! -s "$DBC_SRC/$dbc" ]; then
    echo "ERROR: ARAC source file missing or empty."
    INSTALL_OK=0
    continue
  fi

  install -m 0644 "$DBC_SRC/$dbc" "$DBC_DST/$dbc"

  if cmp -s "$DBC_SRC/$dbc" "$DBC_DST/$dbc"; then
    echo "Installation: VERIFIED"
    stat -c 'Runtime size: %s bytes' "$DBC_DST/$dbc"
    sha256sum "$DBC_DST/$dbc"
  else
    echo "ERROR: Installed file does not match ARAC source."
    INSTALL_OK=0
  fi
done

printf '\n== Record installation provenance ==\n'

if [ "$INSTALL_OK" -eq 1 ]; then
  {
    echo "Installed: $(date --iso-8601=seconds)"
    echo "ARAC revision: $(git -C "$MOD" rev-parse HEAD)"
    echo "Core revision: $(git -C "$ROOT/repositories/derived/azerothcore-wotlk-arac" rev-parse HEAD)"
    echo "Database SQL: $MOD/data/sql/db-world/arac.sql"
    echo "Database backup: $BACKUP/acore_world-before-mod-arac.sql.gz"
    echo
    echo "Installed DBC files:"
    sha256sum \
      "$DBC_DST/CharBaseInfo.dbc" \
      "$DBC_DST/CharStartOutfit.dbc" \
      "$DBC_DST/SkillRaceClassInfo.dbc"
  } | tee "$BACKUP/INSTALLATION.txt"

  printf '\n== Stop ARAC database pending client preparation ==\n'

  cd "$COMPOSE_DIR"
  "$DOCKER" compose stop database

  printf '\n== ARAC CONTAINER STATUS ==\n'
  "$DOCKER" ps -a \
    --filter 'name=blaine-ac-arac' \
    --format '{{.Names}}\t{{.Status}}'

  printf '\n== SERVER DBC INSTALLATION COMPLETE ==\n'
else
  printf '\nDBC installation failed. Database was left running.\n'
fi

printf '\nPress Enter to return to the prompt: '
read -r
```

### new message 19, block 1

Raw node: `4bddb4e3-bec5-4317-a5c3-40d7330567a9`. Local paths withheld where present.

```bash id="gjq4q2"
ROOT="[local-project-path]"
CLIENTS="$ROOT/private/clients"
ARAC_MOD="$ROOT/private/intake/20260719/mods/arac/upstream/mod-arac"

printf '\n== AVAILABLE PRIVATE CLIENTS ==\n'
find "$CLIENTS" -mindepth 1 -maxdepth 1 -type d \
  -printf '%f\n' 2>/dev/null | sort

printf '\n== CLIENT EXECUTABLES ==\n'
find "$CLIENTS" -mindepth 2 -maxdepth 2 -type f \
  -iname 'Wow.exe' \
  -printf '%10s bytes  %p\n' 2>/dev/null | sort

printf '\n== CLIENT REALMLISTS ==\n'
find "$CLIENTS" -mindepth 3 -maxdepth 3 -type f \
  -iname 'realmlist.wtf' \
  -print -exec sed -n '1,10p' {} \; 2>/dev/null

printf '\n== EXISTING CLIENT PATCH FILES ==\n'
find "$CLIENTS" -mindepth 3 -maxdepth 3 \
  \( -type f -o -type d \) \
  -iname 'patch-*.MPQ' \
  -printf '%y  %10s bytes  %p\n' 2>/dev/null | sort

printf '\n== ARAC CLIENT PATCH SOURCE ==\n'
stat -c 'Size: %s bytes%nPath: %n' "$ARAC_MOD/Patch-A.MPQ"
sha256sum "$ARAC_MOD/Patch-A.MPQ"

printf '\n== ARAC PATCH CONTENT DIRECTORY ==\n'
find "$ARAC_MOD/patch-contents" -type f \
  -printf '%10s bytes  %P\n' 2>/dev/null | sort

printf '\n== CLIENT STORAGE AVAILABILITY ==\n'
du -sh "$CLIENTS"/* 2>/dev/null | sort
df -h "$CLIENTS" | tail -n 1
```

### new message 21, block 1

Raw node: `b504f07a-dcfc-4fda-aa7d-c045e3b1f628`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"

printf '\n== WOW CLIENT CANDIDATES ==\n'

find "$ROOT/private" \
  -type f -iname 'Wow.exe' \
  -printf '%10s bytes  %h\n' 2>/dev/null |
  sort -u

printf '\n== CANDIDATE CLIENT DETAILS ==\n'

while IFS= read -r WOW; do
  CLIENT="${WOW%/Wow.exe}"

  printf '\n============================================================\n'
  printf 'CLIENT: %s\n' "$CLIENT"
  printf '============================================================\n'

  stat -c 'Wow.exe: %s bytes' "$WOW"

  printf '\nRealmlist files:\n'
  find "$CLIENT/Data" -maxdepth 3 -type f \
    -iname 'realmlist.wtf' \
    -print -exec sed -n '1,5p' {} \; 2>/dev/null

  printf '\nPatch files and directories:\n'
  find "$CLIENT/Data" -maxdepth 1 \
    \( -type f -o -type d \) \
    -iname 'patch-*.MPQ' \
    -printf '%y  %10s bytes  %f\n' 2>/dev/null |
    sort

  printf '\nClient size:\n'
  du -sh "$CLIENT" 2>/dev/null
done < <(
  find "$ROOT/private" \
    -type f -iname 'Wow.exe' \
    -print 2>/dev/null |
  sort
)
```

### new message 23, block 1

Raw node: `b7881b0c-3464-4386-b9f9-29c30b71acfc`. Local paths withheld where present.

```bash
set -Eeuo pipefail

ROOT="[local-project-path]"
SRC="$ROOT/private/intake/20260716/client/imported-chromiecraft-20260716/raw"
DST="$ROOT/private/clients/arac"
MOD="$ROOT/private/intake/20260719/mods/arac/upstream/mod-arac"
PATCH_SRC="$MOD/Patch-A.MPQ"
PATCH_DST="$DST/Data/patch-Z.MPQ"

printf '\n== Validate sources ==\n'

test -s "$SRC/Wow.exe"
test -d "$SRC/Data"
test -s "$PATCH_SRC"

if [ -e "$DST" ]; then
  echo "ERROR: ARAC client destination already exists:"
  echo "$DST"
  exit 1
fi

printf 'Clean client: %s\n' "$SRC"
printf 'ARAC patch:   %s\n' "$PATCH_SRC"
sha256sum "$PATCH_SRC"

printf '\n== Create dedicated ARAC client ==\n'

mkdir -p "$DST"

rsync -aH \
  --info=progress2 \
  --exclude='Cache/' \
  --exclude='Errors/' \
  --exclude='Logs/' \
  --exclude='Screenshots/' \
  "$SRC/" "$DST/"

printf '\n== Install ARAC client patch ==\n'

install -m 0644 "$PATCH_SRC" "$PATCH_DST"

printf '\n== Enforce local realmlist ==\n'

mkdir -p "$DST/Data/enUS"
printf 'set realmlist 127.0.0.1\n' \
  > "$DST/Data/enUS/realmlist.wtf"

printf '\n== Verify ARAC client ==\n'

test -s "$DST/Wow.exe"

if cmp -s "$PATCH_SRC" "$PATCH_DST"; then
  echo "ARAC patch installation: VERIFIED"
else
  echo "ERROR: ARAC client patch verification failed."
  exit 1
fi

stat -c 'Wow.exe:     %s bytes  %n' "$DST/Wow.exe"
stat -c 'ARAC patch:  %s bytes  %n' "$PATCH_DST"
sha256sum "$PATCH_DST"

printf '\nRealmlist:\n'
cat "$DST/Data/enUS/realmlist.wtf"

printf '\nClient patch order:\n'
find "$DST/Data" -maxdepth 1 \
  \( -type f -o -type d \) \
  -iname 'patch-*.MPQ' \
  -printf '%y  %10s bytes  %f\n' |
  sort -f

printf '\nClient size:\n'
du -sh "$DST"

printf '\n== ARAC CLIENT PREPARATION COMPLETE ==\n'
printf 'Client executable: %s\n' "$DST/Wow.exe"

printf '\nPress Enter to return to the prompt: '
read -r
```

### new message 29, block 1

Raw node: `57f3abd4-45cc-4150-8230-3e5788760c17`. Local paths withheld where present.

```bash id="y6m4cw"
ROOT="[local-project-path]"
COMPOSE_DIR="$ROOT/linux/containers/arac"
DOCKER="[local-home-path]"
DB="blaine-ac-arac-database"
WORLD="blaine-ac-arac-worldserver"

cd "$COMPOSE_DIR"

printf '\n== Start ARAC database ==\n'
"$DOCKER" compose up -d database

printf '\n== Wait for database health ==\n'
DB_HEALTH=""

for attempt in $(seq 1 60); do
  DB_HEALTH="$(
    "$DOCKER" inspect \
      --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
      "$DB" 2>/dev/null
  )"

  printf 'Attempt %s: %s\n' "$attempt" "$DB_HEALTH"

  [ "$DB_HEALTH" = "healthy" ] && break
  sleep 2
done

if [ "$DB_HEALTH" != "healthy" ]; then
  printf '\nERROR: ARAC database did not become healthy.\n'
  "$DOCKER" logs --tail 80 "$DB" 2>&1
else
  printf '\n== Start ARAC worldserver without initializer dependencies ==\n'
  "$DOCKER" compose up -d --no-deps worldserver

  printf '\n== Allow worldserver initialization ==\n'
  sleep 20

  printf '\n== ARAC container status ==\n'
  "$DOCKER" ps -a \
    --filter 'name=blaine-ac-arac' \
    --format '{{.Names}}\t{{.Status}}\t{{.Image}}'

  printf '\n== Port 8088 status ==\n'
  ss -ltn 2>/dev/null | grep -E '[:.]8088[[:space:]]' ||
    echo 'Port 8088 is not listening yet.'

  printf '\n== Recent ARAC worldserver log ==\n'
  "$DOCKER" logs --tail 140 "$WORLD" 2>&1
fi

printf '\nPress Enter to return to the prompt: '
read -r
```

### new message 31, block 1

Raw node: `1f425c09-a252-4202-958e-93ede9d0e6fa`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
DOCKER="[local-home-path]"
ARAC_COMPOSE="$ROOT/linux/containers/arac"

printf '\n== Stop ARAC worldserver restart loop ==\n'
cd "$ARAC_COMPOSE"
"$DOCKER" compose stop worldserver

printf '\n== Relevant container status ==\n'
"$DOCKER" ps -a \
  --format '{{.Names}}\t{{.Status}}\t{{.Networks}}' |
  grep -E 'blaine-ac-(arac|vanilla-wotlk)-(database|authserver|worldserver)' ||
  true

printf '\n== ARAC worldserver network attachments ==\n'
"$DOCKER" inspect \
  --format '{{range $name, $data := .NetworkSettings.Networks}}{{println $name}}{{end}}' \
  blaine-ac-arac-worldserver 2>/dev/null || true

printf '\n== Vanilla database network attachments ==\n'
"$DOCKER" inspect \
  --format '{{range $name, $data := .NetworkSettings.Networks}}{{println $name}}{{end}}' \
  blaine-ac-vanilla-wotlk-database 2>/dev/null || true

printf '\n== Shared-auth network members ==\n'
"$DOCKER" network inspect blaine-ac-shared-auth \
  --format '{{range $id, $container := .Containers}}{{println $container.Name}}{{end}}' \
  2>/dev/null ||
  echo 'Shared-auth network not found under expected name.'

printf '\n== ARAC worldserver restart configuration ==\n'
"$DOCKER" inspect \
  --format 'Restart policy: {{.HostConfig.RestartPolicy.Name}} | Restart count: {{.RestartCount}}' \
  blaine-ac-arac-worldserver 2>/dev/null || true
```

### new message 33, block 1

Raw node: `b4530a60-d3bc-4431-83f1-f1badc9e9c55`. Local paths withheld where present.

```bash id="6h6dmb"
ROOT="[local-project-path]"
DOCKER="[local-home-path]"

VANILLA_COMPOSE="$ROOT/linux/containers/vanilla-wotlk"
ARAC_COMPOSE="$ROOT/linux/containers/arac"

VANILLA_DB="blaine-ac-vanilla-wotlk-database"
VANILLA_AUTH="blaine-ac-vanilla-wotlk-authserver"
ARAC_WORLD="blaine-ac-arac-worldserver"

printf '\n== Start shared Vanilla database ==\n'
cd "$VANILLA_COMPOSE"
"$DOCKER" compose up -d database

printf '\n== Wait for shared database health ==\n'
DB_HEALTH=""

for attempt in $(seq 1 60); do
  DB_HEALTH="$(
    "$DOCKER" inspect \
      --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
      "$VANILLA_DB" 2>/dev/null || true
  )"

  printf 'Attempt %s: %s\n' "$attempt" "$DB_HEALTH"

  [ "$DB_HEALTH" = "healthy" ] && break
  sleep 2
done

if [ "$DB_HEALTH" != "healthy" ]; then
  printf '\nERROR: Shared Vanilla database did not become healthy.\n'
  "$DOCKER" logs --tail 100 "$VANILLA_DB" 2>&1
else
  printf '\n== Start shared authserver ==\n'
  "$DOCKER" compose up -d --no-deps authserver

  sleep 8

  printf '\n== Shared authentication status ==\n'
  "$DOCKER" ps -a \
    --filter "name=$VANILLA_DB" \
    --filter "name=$VANILLA_AUTH" \
    --format '{{.Names}}\t{{.Status}}\t{{.Networks}}'

  printf '\n== Authentication port 3724 ==\n'
  ss -ltn 2>/dev/null | grep -E '[:.]3724[[:space:]]' ||
    echo 'Port 3724 is not listening.'

  printf '\n== Recent authserver log ==\n'
  "$DOCKER" logs --tail 80 "$VANILLA_AUTH" 2>&1

  printf '\n== Start ARAC worldserver ==\n'
  cd "$ARAC_COMPOSE"
  "$DOCKER" compose up -d --no-deps worldserver

  sleep 25

  printf '\n== ARAC status ==\n'
  "$DOCKER" ps -a \
    --filter "name=$ARAC_WORLD" \
    --format '{{.Names}}\t{{.Status}}\t{{.Image}}\t{{.Networks}}'

  printf '\n== ARAC port 8088 ==\n'
  ss -ltn 2>/dev/null | grep -E '[:.]8088[[:space:]]' ||
    echo 'Port 8088 is not listening.'

  printf '\n== Recent ARAC worldserver log ==\n'
  "$DOCKER" logs --tail 180 "$ARAC_WORLD" 2>&1
fi

printf '\nPress Enter to return to the prompt: '
read -r
```

### new message 38, block 1

Raw node: `5a87c46a-617e-4d15-85d9-2e9829d1ff5d`. Local paths withheld where present.

```bash id="launcher-audit"
ROOT="[local-project-path]"

printf '\n== CONTROL PLANE FILES ==\n'
find "$ROOT/control-plane" \
  -maxdepth 4 -type f \
  -printf '%p\n' 2>/dev/null | sort

printf '\n== CURRENT CLIENT AND REALM REFERENCES ==\n'
grep -RInE \
  'worgoblin|Wargoblin|Wow\.exe|private/clients|8087|Launch Client|launch.client' \
  "$ROOT/control-plane" \
  "$ROOT/bin" \
  "$ROOT/scripts" \
  2>/dev/null | head -n 300

printf '\n== DESKTOP AND APPLICATION LAUNCHERS ==\n'
find \
  "$HOME/.local/share/applications" \
  "$HOME/Desktop" \
  -maxdepth 2 -type f \
  \( -iname '*.desktop' -o -iname '*.sh' \) \
  -print 2>/dev/null |
while IFS= read -r FILE; do
  if grep -Eqi \
    'Azeroth|Realm Control|worgoblin|Wow\.exe|private/clients' \
    "$FILE" 2>/dev/null
  then
    printf '\n--- %s ---\n' "$FILE"
    sed -n '1,220p' "$FILE"
  fi
done
```

### new message 40, block 1

Raw node: `e31c7ed0-8f19-4133-8e7c-d3e39aea7ccd`. Local paths withheld where present.

```bash
printf '\n== INSTALLED REALM CONTROL SCRIPT ==\n'
stat -c '%A  %U:%G  %s bytes  %n' \
  [local-home-path]

sed -n '1,320p' \
  [local-home-path]

printf '\n== REFERENCED LOCAL FILES AND COMMANDS ==\n'
grep -nE \
  '/home/deck|/run/media|Wow\.exe|Steam|steam|client|launch|realm|exec|source|bash|python' \
  [local-home-path]
```

### new message 44, block 1

Raw node: `d4570bcf-57c6-45c6-8616-e8bc93b86780`. Local paths withheld where present.

```bash
printf '\n== COMPLETE REALM CONTROL SCRIPT ==\n'
cat -n [local-home-path]
```

### new message 45, block 1

Raw node: `84d7451b-6a26-4f5c-adcd-3a35fb5e27b3`. Local paths withheld where present.

```bash id="steam-proton-audit"
STEAM="$HOME/.local/share/Steam"
APPID="3143007011"

printf '\n== STEAM ROOT ==\n'
readlink -f "$STEAM" 2>/dev/null || printf '%s\n' "$STEAM"

printf '\n== WORGOBLIN SHORTCUT RECORD ==\n'
while IFS= read -r FILE; do
  printf '\n--- %s ---\n' "$FILE"
  strings -a "$FILE" |
    grep -Ei -B 8 -A 16 \
      'worgoblin|3143007011|private/clients/.*/Wow\.exe' ||
    true
done < <(
  find "$STEAM/userdata" -type f \
    -path '*/config/shortcuts.vdf' 2>/dev/null |
  sort
)

printf '\n== COMPATIBILITY TOOL MAPPING ==\n'
while IFS= read -r FILE; do
  if grep -q "$APPID" "$FILE" 2>/dev/null; then
    printf '\n--- %s ---\n' "$FILE"
    grep -n -B 6 -A 12 "$APPID" "$FILE"
  fi
done < <(
  find "$STEAM/userdata" -type f \
    \( -name 'localconfig.vdf' -o -name 'config.vdf' \) \
    2>/dev/null |
  sort
)

printf '\n== EXISTING WORGOBLIN PROTON PREFIX ==\n'
PREFIX="$STEAM/steamapps/compatdata/$APPID"

if [ -d "$PREFIX" ]; then
  du -sh "$PREFIX"
  find "$PREFIX" -maxdepth 2 -type f \
    \( -name 'config_info' -o -name 'version' -o -name 'tracked_files' \) \
    -print 2>/dev/null |
  while IFS= read -r FILE; do
    printf '\n--- %s ---\n' "$FILE"
    sed -n '1,40p' "$FILE"
  done
else
  echo "Prefix not found at $PREFIX"
fi

printf '\n== INSTALLED PROTON EXECUTABLES ==\n'
find \
  "$STEAM/steamapps/common" \
  "$STEAM/compatibilitytools.d" \
  -maxdepth 3 -type f -name proton \
  -printf '%T@  %p\n' 2>/dev/null |
sort -nr |
cut -d' ' -f2-

printf '\n== STEAM COMMAND ==\n'
command -v steam || true
```

### new message 46, block 1

Raw node: `52edc993-fcd7-4e2c-b5a3-b895b421fc5f`. Local paths withheld where present.

```bash id="realm-control-3-1"
set -Eeuo pipefail

SCRIPT="[local-home-path]"
STAMP="$(date +%Y%m%d-%H%M%S)"
BACKUP="${SCRIPT}.before-client-launch-${STAMP}"

printf '\n== Back up Realm Control ==\n'
cp -a "$SCRIPT" "$BACKUP"
printf 'Backup: %s\n' "$BACKUP"

printf '\n== Install Realm Control 3.1.0 changes ==\n'

python3 - "$SCRIPT" <<'PY'
from pathlib import Path
import sys

path = Path(sys.argv[1])
text = path.read_text()

def replace_once(old: str, new: str, label: str) -> None:
    global text
    count = text.count(old)
    if count != 1:
        raise RuntimeError(
            f"{label}: expected exactly one match, found {count}"
        )
    text = text.replace(old, new, 1)

replace_once(
    'VERSION="3.0.0"\n'
    'ROOT="${BLAINE_AZEROTHCORE_ROOT:-[local-project-path]"\n'
    'DOCKER="${BLAINE_DOCKER_BIN:-[local-home-path]"\n'
    '[[ -x "$DOCKER" ]] || DOCKER="docker"\n',
    'VERSION="3.1.0"\n'
    'ROOT="${BLAINE_AZEROTHCORE_ROOT:-[local-project-path]"\n'
    'DOCKER="${BLAINE_DOCKER_BIN:-[local-home-path]"\n'
    '[[ -x "$DOCKER" ]] || DOCKER="docker"\n'
    '\n'
    'STEAM_ROOT="${BLAINE_STEAM_ROOT:-$HOME/.local/share/Steam}"\n'
    'WOW_SHORTCUT_APPID="${BLAINE_WOW_APPID:-3143007011}"\n'
    'PROTON="${BLAINE_PROTON_BIN:-$STEAM_ROOT/steamapps/common/Proton - Experimental/proton}"\n'
    'PROTON_PREFIX="${BLAINE_PROTON_PREFIX:-$STEAM_ROOT/steamapps/compatdata/$WOW_SHORTCUT_APPID}"\n',
    "version and Proton configuration",
)

replace_once(
    'declare -A ROLES=(\n'
    '  [vanilla-wotlk]="canonical Vanilla parent"\n'
    '  [faction-free]="Faction Free"\n'
    '  [wargoblin]="Vanilla placeholder; Wargoblin mod pending"\n'
    '  [arac]="Vanilla placeholder; ARAC mod pending"\n'
    '  [ultimate]="Vanilla placeholder; combined integration pending"\n'
    ')\n',
    'declare -A ROLES=(\n'
    '  [vanilla-wotlk]="canonical Vanilla parent"\n'
    '  [faction-free]="Faction Free"\n'
    '  [wargoblin]="Worgoblin operational"\n'
    '  [arac]="ARAC operational; in-game validation pending"\n'
    '  [ultimate]="Vanilla placeholder; combined integration pending"\n'
    ')\n'
    '\n'
    'declare -A CLIENT_DIRS=(\n'
    '  [wargoblin]="worgoblin"\n'
    '  [arac]="arac"\n'
    ')\n',
    "realm roles and client profiles",
)

replace_once(
    'db_container() { printf \'blaine-ac-%s-database\' "$1"; }\n'
    'world_container() { printf \'blaine-ac-%s-worldserver\' "$1"; }\n',
    'db_container() { printf \'blaine-ac-%s-database\' "$1"; }\n'
    'world_container() { printf \'blaine-ac-%s-worldserver\' "$1"; }\n'
    'client_profile_dir() {\n'
    '  local slug="$1" profile="${CLIENT_DIRS[$slug]:-}"\n'
    '  [[ -n "$profile" ]] || return 1\n'
    '  printf \'%s/private/clients/%s\' "$ROOT" "$profile"\n'
    '}\n',
    "client profile helper",
)

replace_once(
    'wait_healthy() {\n'
    '  local c="$1" timeout="${2:-120}" i s h\n'
    '  for ((i=0; i<timeout; i+=2)); do\n'
    '    s="$(raw_state "$c")"\n'
    '    h="$(raw_health "$c")"\n'
    '    [[ "$s" == "running" && ( "$h" == "healthy" || "$h" == "none" || -z "$h" ) ]] &&\n'
    '      return 0\n'
    '    [[ "$s" == "exited" || "$s" == "dead" ]] && return 1\n'
    '    sleep 2\n'
    '  done\n'
    '  return 1\n'
    '}\n',
    'wait_healthy() {\n'
    '  local c="$1" timeout="${2:-120}" i s h\n'
    '  for ((i=0; i<timeout; i+=2)); do\n'
    '    s="$(raw_state "$c")"\n'
    '    h="$(raw_health "$c")"\n'
    '    [[ "$s" == "running" && ( "$h" == "healthy" || "$h" == "none" || -z "$h" ) ]] &&\n'
    '      return 0\n'
    '    [[ "$s" == "exited" || "$s" == "dead" ]] && return 1\n'
    '    sleep 2\n'
    '  done\n'
    '  return 1\n'
    '}\n'
    '\n'
    'wait_world_ready() {\n'
    '  local c="$1" timeout="${2:-180}" i state\n'
    '  for ((i=0; i<timeout; i+=2)); do\n'
    '    state="$(raw_state "$c")"\n'
    '    [[ "$state" == "exited" || "$state" == "dead" ]] && return 1\n'
    '\n'
    '    if container_running "$c" &&\n'
    '       "$DOCKER" logs --tail 120 "$c" 2>&1 |\n'
    '         grep -Eq \'WORLD: World Initialized|worldserver-daemon\\) ready\'; then\n'
    '      return 0\n'
    '    fi\n'
    '\n'
    '    sleep 2\n'
    '  done\n'
    '  return 1\n'
    '}\n',
    "worldserver readiness check",
)

replace_once(
    'start_runtime() {\n'
    '  local slug="$1" world\n'
    '  world="$(world_container "$slug")"\n'
    '  printf \'Starting %s...\\n\' "${NAMES[$slug]}"\n'
    '  compose "$slug" up -d --no-build worldserver || return 1\n'
    '  wait_running "$world" 120 || {\n'
    '    failure_logs "$world"\n'
    '    fail "${NAMES[$slug]} worldserver did not remain running."\n'
    '    return 1\n'
    '  }\n'
    '}\n',
    'start_runtime() {\n'
    '  local slug="$1" world db\n'
    '  world="$(world_container "$slug")"\n'
    '\n'
    '  if [[ "$slug" != "vanilla-wotlk" ]]; then\n'
    '    db="$(db_container "$slug")"\n'
    '    printf \'Starting %s database...\\n\' "${NAMES[$slug]}"\n'
    '\n'
    '    if container_exists "$db"; then\n'
    '      container_running "$db" ||\n'
    '        "$DOCKER" start "$db" >/dev/null || return 1\n'
    '    else\n'
    '      compose "$slug" up -d --no-build database || return 1\n'
    '    fi\n'
    '\n'
    '    wait_healthy "$db" || {\n'
    '      failure_logs "$db"\n'
    '      fail "${NAMES[$slug]} database did not become healthy."\n'
    '      return 1\n'
    '    }\n'
    '  fi\n'
    '\n'
    '  printf \'Starting %s worldserver...\\n\' "${NAMES[$slug]}"\n'
    '  compose "$slug" up -d --no-build --no-deps worldserver || return 1\n'
    '\n'
    '  wait_running "$world" 120 || {\n'
    '    failure_logs "$world"\n'
    '    fail "${NAMES[$slug]} worldserver did not remain running."\n'
    '    return 1\n'
    '  }\n'
    '\n'
    '  printf \'Waiting for %s world initialization...\\n\' "${NAMES[$slug]}"\n'
    '  wait_world_ready "$world" 180 || {\n'
    '    failure_logs "$world"\n'
    '    fail "${NAMES[$slug]} worldserver did not report ready."\n'
    '    return 1\n'
    '  }\n'
    '}\n',
    "safe realm startup",
)

replace_once(
    'restart_realm() {\n'
    '  stop_realm "$1" || return 1\n'
    '  start_realm "$1"\n'
    '}\n',
    'restart_realm() {\n'
    '  stop_realm "$1" || return 1\n'
    '  start_realm "$1"\n'
    '}\n'
    '\n'
    'launch_client() {\n'
    '  local slug="$1" client_dir client_exe log_dir log_file pid_file\n'
    '\n'
    '  valid_slug "$slug" || {\n'
    '    fail "Unknown realm slug: $slug"\n'
    '    return 1\n'
    '  }\n'
    '\n'
    '  check_static || return 1\n'
    '\n'
    '  if ! client_dir="$(client_profile_dir "$slug")"; then\n'
    '    fail "No dedicated client profile exists yet for ${NAMES[$slug]}."\n'
    '    return 1\n'
    '  fi\n'
    '\n'
    '  client_exe="$client_dir/Wow.exe"\n'
    '  log_dir="$ROOT/linux/runtime/$slug/logs"\n'
    '  log_file="$log_dir/client-launch.log"\n'
    '  pid_file="$ROOT/linux/runtime/$slug/client.pid"\n'
    '\n'
    '  [[ -s "$client_exe" ]] || {\n'
    '    fail "Client executable is missing: $client_exe"\n'
    '    return 1\n'
    '  }\n'
    '\n'
    '  [[ -x "$PROTON" ]] || {\n'
    '    fail "Proton executable is unavailable: $PROTON"\n'
    '    return 1\n'
    '  }\n'
    '\n'
    '  [[ -d "$PROTON_PREFIX" ]] || {\n'
    '    fail "Proton prefix is unavailable: $PROTON_PREFIX"\n'
    '    return 1\n'
    '  }\n'
    '\n'
    '  mkdir -p "$log_dir"\n'
    '\n'
    '  printf \'Launching %s client...\\n\' "${NAMES[$slug]}"\n'
    '  printf \'  Client: %s\\n\' "$client_exe"\n'
    '  printf \'  Proton: %s\\n\' "$PROTON"\n'
    '\n'
    '  (\n'
    '    cd "$client_dir" || exit 1\n'
    '\n'
    '    nohup env \\\n'
    '      STEAM_COMPAT_CLIENT_INSTALL_PATH="$STEAM_ROOT" \\\n'
    '      STEAM_COMPAT_DATA_PATH="$PROTON_PREFIX" \\\n'
    '      STEAM_COMPAT_INSTALL_PATH="$client_dir" \\\n'
    '      STEAM_COMPAT_APP_ID="$WOW_SHORTCUT_APPID" \\\n'
    '      SteamAppId="$WOW_SHORTCUT_APPID" \\\n'
    '      SteamGameId="$WOW_SHORTCUT_APPID" \\\n'
    '      "$PROTON" run "$client_exe" \\\n'
    '      >>"$log_file" 2>&1 &\n'
    '\n'
    '    printf \'%s\\n\' "$!" > "$pid_file"\n'
    '  )\n'
    '\n'
    '  printf \'%s client launch requested.\\n\' "${NAMES[$slug]}"\n'
    '  printf \'Client log: %s\\n\' "$log_file"\n'
    '}\n'
    '\n'
    'start_and_launch() {\n'
    '  local slug="$1"\n'
    '  start_realm "$slug" || return 1\n'
    '  launch_client "$slug"\n'
    '}\n',
    "client launch functions",
)

replace_once(
    "    printf 'blAIne Realm Control\\nFive-realm AzerothCore manager — v%s\\n' \"$VERSION\"\n",
    "    printf 'blAIne Realm Control\\nFive-realm AzerothCore server and client manager — v%s\\n' \"$VERSION\"\n",
    "menu heading",
)

replace_once(
    "    printf '  6) View recent logs\\n'\n"
    "    printf '  7) Refresh status\\n'\n"
    "    printf '  0) Exit\\n'\n",
    "    printf '  6) View recent logs\\n'\n"
    "    printf '  7) Refresh status\\n'\n"
    "    printf '  8) Start one realm and launch its client\\n'\n"
    "    printf '  9) Launch one client only\\n'\n"
    "    printf '  0) Exit\\n'\n",
    "menu client actions",
)

replace_once(
    "        6) interactive_logs; pause ;;\n"
    "        7) ;;\n"
    "        0) exit 0 ;;\n",
    "        6) interactive_logs; pause ;;\n"
    "        7) ;;\n"
    "        8) select_realm && start_and_launch \"$SELECTED_REALM\"; pause ;;\n"
    "        9) select_realm && launch_client \"$SELECTED_REALM\"; pause ;;\n"
    "        0) exit 0 ;;\n",
    "menu dispatch",
)

replace_once(
    '  blaine-realm-control --restart <realm-slug>\n'
    '  blaine-realm-control --logs <realm-slug> [worldserver|database|authserver]\n'
    '  blaine-realm-control --version\n',
    '  blaine-realm-control --restart <realm-slug>\n'
    '  blaine-realm-control --launch <realm-slug>\n'
    '  blaine-realm-control --start-and-launch <realm-slug>\n'
    '  blaine-realm-control --logs <realm-slug> [worldserver|database|authserver]\n'
    '  blaine-realm-control --version\n',
    "command-line usage",
)

replace_once(
    '  --logs)\n'
    '    [[ $# -ge 2 && $# -le 3 ]] || { usage >&2; exit 2; }\n'
    '    show_logs "$2" "${3:-worldserver}"\n'
    '    ;;\n'
    '  --version) printf \'blAIne Realm Control %s\\n\' "$VERSION" ;;\n',
    '  --launch)\n'
    '    [[ $# -eq 2 ]] || { usage >&2; exit 2; }\n'
    '    launch_client "$2"\n'
    '    ;;\n'
    '  --start-and-launch)\n'
    '    [[ $# -eq 2 ]] || { usage >&2; exit 2; }\n'
    '    start_and_launch "$2"\n'
    '    ;;\n'
    '  --logs)\n'
    '    [[ $# -ge 2 && $# -le 3 ]] || { usage >&2; exit 2; }\n'
    '    show_logs "$2" "${3:-worldserver}"\n'
    '    ;;\n'
    '  --version) printf \'blAIne Realm Control %s\\n\' "$VERSION" ;;\n',
    "command-line dispatch",
)

path.write_text(text)
PY

chmod 0755 "$SCRIPT"

printf '\n== Validate edited script ==\n'

if bash -n "$SCRIPT"; then
  echo "Shell syntax: VALID"
else
  echo "ERROR: Shell syntax validation failed."
  cp -a "$BACKUP" "$SCRIPT"
  echo "Original script restored."
  exit 1
fi

printf '\n== Installed version ==\n'
"$SCRIPT" --version

printf '\n== Installed client profiles ==\n'
grep -n -A5 'declare -A CLIENT_DIRS' "$SCRIPT"

printf '\n== Safe startup command ==\n'
grep -n 'no-build --no-deps worldserver' "$SCRIPT"

printf '\n== New menu actions ==\n'
grep -nE \
  'Start one realm and launch|Launch one client only|--start-and-launch|--launch' \
  "$SCRIPT"

printf '\n== REALM CONTROL 3.1.0 INSTALLED ==\n'
printf 'Backup retained at: %s\n' "$BACKUP"
```

### new message 48, block 1

Raw node: `25b2e853-054a-41ed-aef5-ed425d0f7564`. Local paths withheld where present.

```bash
SCRIPT="[local-home-path]"

printf '\n== CURRENT VERSION ==\n'
grep -n '^VERSION=' "$SCRIPT"

printf '\n== SHELL SYNTAX ==\n'
if bash -n "$SCRIPT"; then
  echo "VALID"
else
  echo "INVALID"
fi

printf '\n== RECENT BACKUPS ==\n'
find [local-home-path] \
  -maxdepth 1 -type f \
  -name 'blaine-realm-control.before-client-launch-*' \
  -printf '%T@  %p\n' 2>/dev/null |
sort -nr |
head -n 5 |
cut -d' ' -f2-

printf '\n== POSSIBLE NEW LAUNCHER CONTENT ==\n'
grep -nE \
  'CLIENT_DIRS|launch_client|start_and_launch|Proton|--launch|3\.1\.0' \
  "$SCRIPT" 2>/dev/null || echo "No launcher changes detected."
```

### new message 50, block 1

Raw node: `0254184a-8cdd-41aa-b063-8a91989f0749`. Local paths withheld where present.

```bash id="realm-control-stage-1"
set -e

SCRIPT="[local-home-path]"
BACKUP="${SCRIPT}.before-client-launch"

printf '\n== Create stable backup ==\n'

if [ ! -f "$BACKUP" ]; then
  cp -a "$SCRIPT" "$BACKUP"
  echo "Created: $BACKUP"
else
  echo "Existing backup retained: $BACKUP"
fi

printf '\n== Add launcher configuration ==\n'

python3 - "$SCRIPT" <<'PY'
from pathlib import Path
import sys

path = Path(sys.argv[1])
text = path.read_text()

if 'STEAM_ROOT="${BLAINE_STEAM_ROOT' not in text:
    anchor = '[[ -x "$DOCKER" ]] || DOCKER="docker"\n'

    addition = '''[[ -x "$DOCKER" ]] || DOCKER="docker"

STEAM_ROOT="${BLAINE_STEAM_ROOT:-$HOME/.local/share/Steam}"
WOW_SHORTCUT_APPID="${BLAINE_WOW_APPID:-3143007011}"
PROTON="${BLAINE_PROTON_BIN:-$STEAM_ROOT/steamapps/common/Proton - Experimental/proton}"
PROTON_PREFIX="${BLAINE_PROTON_PREFIX:-$STEAM_ROOT/steamapps/compatdata/$WOW_SHORTCUT_APPID}"
'''

    if text.count(anchor) != 1:
        raise SystemExit("ERROR: Docker configuration anchor not found.")

    text = text.replace(anchor, addition, 1)

if 'declare -A CLIENT_DIRS=' not in text:
    anchor = '''declare -A ROLES=(
  [vanilla-wotlk]="canonical Vanilla parent"
  [faction-free]="Faction Free"
  [wargoblin]="Vanilla placeholder; Wargoblin mod pending"
  [arac]="Vanilla placeholder; ARAC mod pending"
  [ultimate]="Vanilla placeholder; combined integration pending"
)
'''

    replacement = '''declare -A ROLES=(
  [vanilla-wotlk]="canonical Vanilla parent"
  [faction-free]="Faction Free"
  [wargoblin]="Worgoblin operational"
  [arac]="ARAC operational; in-game validation pending"
  [ultimate]="Vanilla placeholder; combined integration pending"
)

declare -A CLIENT_DIRS=(
  [wargoblin]="worgoblin"
  [arac]="arac"
)
'''

    if text.count(anchor) != 1:
        raise SystemExit("ERROR: Realm-role anchor not found.")

    text = text.replace(anchor, replacement, 1)

path.write_text(text)
PY

chmod 0755 "$SCRIPT"

printf '\n== Validate stage 1 ==\n'

bash -n "$SCRIPT"
echo "Shell syntax: VALID"

grep -nE \
  '^STEAM_ROOT=|^WOW_SHORTCUT_APPID=|^PROTON=|^PROTON_PREFIX=|CLIENT_DIRS|Worgoblin operational|ARAC operational' \
  "$SCRIPT"

printf '\n== STAGE 1 COMPLETE ==\n'
```

### new message 52, block 1

Raw node: `ac67a49a-2d11-4cab-b651-9e24f408f21d`. Local paths withheld where present.

```bash
set -e

SCRIPT="[local-home-path]"

printf '\n== Install safe realm startup ==\n'

python3 - "$SCRIPT" <<'PY'
from pathlib import Path
import sys

path = Path(sys.argv[1])
text = path.read_text()

old = '''start_runtime() {
  local slug="$1" world
  world="$(world_container "$slug")"
  printf 'Starting %s...\\n' "${NAMES[$slug]}"
  compose "$slug" up -d --no-build worldserver || return 1
  wait_running "$world" 120 || {
    failure_logs "$world"
    fail "${NAMES[$slug]} worldserver did not remain running."
    return 1
  }
}
'''

new = '''start_runtime() {
  local slug="$1" world db
  world="$(world_container "$slug")"

  if [[ "$slug" != "vanilla-wotlk" ]]; then
    db="$(db_container "$slug")"
    printf 'Starting %s database...\\n' "${NAMES[$slug]}"

    if container_exists "$db"; then
      container_running "$db" ||
        "$DOCKER" start "$db" >/dev/null || return 1
    else
      compose "$slug" up -d --no-build database || return 1
    fi

    wait_healthy "$db" || {
      failure_logs "$db"
      fail "${NAMES[$slug]} database did not become healthy."
      return 1
    }
  fi

  printf 'Starting %s worldserver...\\n' "${NAMES[$slug]}"
  compose "$slug" up -d --no-build --no-deps worldserver || return 1

  wait_running "$world" 120 || {
    failure_logs "$world"
    fail "${NAMES[$slug]} worldserver did not remain running."
    return 1
  }
}
'''

if old not in text:
    if '--no-build --no-deps worldserver' in text:
        print("Safe startup logic is already installed.")
    else:
        raise SystemExit("ERROR: Original start_runtime function was not found.")
else:
    text = text.replace(old, new, 1)
    path.write_text(text)
    print("Safe startup logic installed.")
PY

chmod 0755 "$SCRIPT"

printf '\n== Validate stage 2 ==\n'

if bash -n "$SCRIPT"; then
  echo "Shell syntax: VALID"
else
  echo "ERROR: Syntax validation failed."
  cp -a "${SCRIPT}.before-client-launch" "$SCRIPT"
  echo "Original version restored."
  exit 1
fi

printf '\n== Updated start_runtime function ==\n'
sed -n '/^start_runtime()/,/^}/p' "$SCRIPT"

printf '\n== STAGE 2 COMPLETE ==\n'
```

### new message 54, block 1

Raw node: `d342d712-9c16-47b4-869a-1ef58c79156a`. Local paths withheld where present.

```bash id="realm-control-stage-3"
set -e

SCRIPT="[local-home-path]"

printf '\n== Add client profile helper and launch command ==\n'

python3 - "$SCRIPT" <<'PY'
from pathlib import Path
import sys

path = Path(sys.argv[1])
text = path.read_text()

if 'client_profile_dir()' not in text:
    anchor = '''db_container() { printf 'blaine-ac-%s-database' "$1"; }
world_container() { printf 'blaine-ac-%s-worldserver' "$1"; }
'''

    replacement = '''db_container() { printf 'blaine-ac-%s-database' "$1"; }
world_container() { printf 'blaine-ac-%s-worldserver' "$1"; }

client_profile_dir() {
  local slug="$1" profile="${CLIENT_DIRS[$slug]:-}"
  [[ -n "$profile" ]] || return 1
  printf '%s/private/clients/%s' "$ROOT" "$profile"
}
'''

    if text.count(anchor) != 1:
        raise SystemExit("ERROR: Container-helper anchor not found.")

    text = text.replace(anchor, replacement, 1)

if 'launch_client()' not in text:
    anchor = '''restart_realm() {
  stop_realm "$1" || return 1
  start_realm "$1"
}
'''

    addition = '''restart_realm() {
  stop_realm "$1" || return 1
  start_realm "$1"
}

launch_client() {
  local slug="$1"
  local client_dir client_exe log_dir log_file pid_file

  valid_slug "$slug" || {
    fail "Unknown realm slug: $slug"
    return 1
  }

  check_static || return 1

  if ! client_dir="$(client_profile_dir "$slug")"; then
    fail "No dedicated client profile exists yet for ${NAMES[$slug]}."
    return 1
  fi

  client_exe="$client_dir/Wow.exe"
  log_dir="$ROOT/linux/runtime/$slug/logs"
  log_file="$log_dir/client-launch.log"
  pid_file="$ROOT/linux/runtime/$slug/client.pid"

  [[ -s "$client_exe" ]] || {
    fail "Client executable is missing: $client_exe"
    return 1
  }

  [[ -x "$PROTON" ]] || {
    fail "Proton executable is unavailable: $PROTON"
    return 1
  }

  [[ -d "$PROTON_PREFIX" ]] || {
    fail "Proton prefix is unavailable: $PROTON_PREFIX"
    return 1
  }

  mkdir -p "$log_dir"

  printf 'Launching %s client...\\n' "${NAMES[$slug]}"
  printf '  Client: %s\\n' "$client_exe"
  printf '  Proton: %s\\n' "$PROTON"

  (
    cd "$client_dir" || exit 1

    nohup env \
      STEAM_COMPAT_CLIENT_INSTALL_PATH="$STEAM_ROOT" \
      STEAM_COMPAT_DATA_PATH="$PROTON_PREFIX" \
      STEAM_COMPAT_INSTALL_PATH="$client_dir" \
      STEAM_COMPAT_APP_ID="$WOW_SHORTCUT_APPID" \
      SteamAppId="$WOW_SHORTCUT_APPID" \
      SteamGameId="$WOW_SHORTCUT_APPID" \
      "$PROTON" run "$client_exe" \
      >>"$log_file" 2>&1 &

    printf '%s\\n' "$!" > "$pid_file"
  )

  printf '%s client launch requested.\\n' "${NAMES[$slug]}"
  printf 'Client log: %s\\n' "$log_file"
}
'''

    if text.count(anchor) != 1:
        raise SystemExit("ERROR: restart_realm anchor not found.")

    text = text.replace(anchor, addition, 1)

if 'blaine-realm-control --launch <realm-slug>' not in text:
    anchor = '''  blaine-realm-control --restart <realm-slug>
  blaine-realm-control --logs <realm-slug> [worldserver|database|authserver]
'''

    replacement = '''  blaine-realm-control --restart <realm-slug>
  blaine-realm-control --launch <realm-slug>
  blaine-realm-control --logs <realm-slug> [worldserver|database|authserver]
'''

    if text.count(anchor) != 1:
        raise SystemExit("ERROR: Usage anchor not found.")

    text = text.replace(anchor, replacement, 1)

if '  --launch)' not in text:
    anchor = '''  --logs)
    [[ $# -ge 2 && $# -le 3 ]] || { usage >&2; exit 2; }
'''

    replacement = '''  --launch)
    [[ $# -eq 2 ]] || { usage >&2; exit 2; }
    launch_client "$2"
    ;;
  --logs)
    [[ $# -ge 2 && $# -le 3 ]] || { usage >&2; exit 2; }
'''

    if text.count(anchor) != 1:
        raise SystemExit("ERROR: Command dispatch anchor not found.")

    text = text.replace(anchor, replacement, 1)

path.write_text(text)
PY

chmod 0755 "$SCRIPT"

printf '\n== Validate stage 3 ==\n'

if bash -n "$SCRIPT"; then
  echo "Shell syntax: VALID"
else
  echo "ERROR: Syntax validation failed."
  cp -a "${SCRIPT}.before-client-launch" "$SCRIPT"
  echo "Original script restored."
  exit 1
fi

printf '\n== Client profiles detected ==\n'

for realm in wargoblin arac; do
  CLIENT="$(
    case "$realm" in
      wargoblin) printf '%s/private/clients/worgoblin/Wow.exe' \
        "[local-project-path]" ;;
      arac) printf '%s/private/clients/arac/Wow.exe' \
        "[local-project-path]" ;;
    esac
  )"

  if [ -s "$CLIENT" ]; then
    stat -c "$realm: %s bytes  %n" "$CLIENT"
  else
    echo "$realm: MISSING"
  fi
done

printf '\n== New command installed ==\n'
grep -nE \
  '^client_profile_dir|^launch_client|--launch' \
  "$SCRIPT"

printf '\n== STAGE 3 COMPLETE ==\n'
printf 'Do not test the client yet; paste this output first.\n'
```

### new message 56, block 1

Raw node: `08f899a1-1406-4bfd-9297-1e0da255fa50`. Local paths withheld where present.

```bash id="realm-control-stage-4"
set -e

SCRIPT="[local-home-path]"

printf '\n== Add client actions to Realm Control menu ==\n'

python3 - "$SCRIPT" <<'PY'
from pathlib import Path
import sys

path = Path(sys.argv[1])
text = path.read_text()

text = text.replace('VERSION="3.0.0"', 'VERSION="3.1.0"', 1)

if 'start_and_launch()' not in text:
    anchor = '\nstart_all() {\n'
    addition = '''
start_and_launch() {
  local slug="$1"

  start_realm "$slug" || return 1
  launch_client "$slug"
}

start_all() {
'''

    if text.count(anchor) != 1:
        raise SystemExit("ERROR: start_all anchor not found.")

    text = text.replace(anchor, '\n' + addition, 1)

old_heading = (
    "    printf 'blAIne Realm Control\\n"
    "Five-realm AzerothCore manager — v%s\\n' \"$VERSION\"\n"
)
new_heading = (
    "    printf 'blAIne Realm Control\\n"
    "Five-realm AzerothCore server and client manager — v%s\\n' \"$VERSION\"\n"
)

if old_heading in text:
    text = text.replace(old_heading, new_heading, 1)

if "Start one realm and launch its client" not in text:
    old_menu = '''    printf '  6) View recent logs\\n'
    printf '  7) Refresh status\\n'
    printf '  0) Exit\\n'
'''

    new_menu = '''    printf '  6) View recent logs\\n'
    printf '  7) Refresh status\\n'
    printf '  8) Start one realm and launch its client\\n'
    printf '  9) Launch one client only\\n'
    printf '  0) Exit\\n'
'''

    if text.count(old_menu) != 1:
        raise SystemExit("ERROR: Menu action anchor not found.")

    text = text.replace(old_menu, new_menu, 1)

if '8) select_realm && start_and_launch' not in text:
    old_dispatch = '''      6) interactive_logs; pause ;;
      7) ;;
      0) exit 0 ;;
'''

    new_dispatch = '''      6) interactive_logs; pause ;;
      7) ;;
      8) select_realm && start_and_launch "$SELECTED_REALM"; pause ;;
      9) select_realm && launch_client "$SELECTED_REALM"; pause ;;
      0) exit 0 ;;
'''

    if text.count(old_dispatch) != 1:
        raise SystemExit("ERROR: Menu dispatch anchor not found.")

    text = text.replace(old_dispatch, new_dispatch, 1)

if 'blaine-realm-control --start-and-launch <realm-slug>' not in text:
    old_usage = '''  blaine-realm-control --launch <realm-slug>
  blaine-realm-control --logs <realm-slug> [worldserver|database|authserver]
'''

    new_usage = '''  blaine-realm-control --launch <realm-slug>
  blaine-realm-control --start-and-launch <realm-slug>
  blaine-realm-control --logs <realm-slug> [worldserver|database|authserver]
'''

    if text.count(old_usage) != 1:
        raise SystemExit("ERROR: Usage anchor not found.")

    text = text.replace(old_usage, new_usage, 1)

if '  --start-and-launch)' not in text:
    old_cli = '''  --launch)
    [[ $# -eq 2 ]] || { usage >&2; exit 2; }
    launch_client "$2"
    ;;
'''

    new_cli = '''  --launch)
    [[ $# -eq 2 ]] || { usage >&2; exit 2; }
    launch_client "$2"
    ;;
  --start-and-launch)
    [[ $# -eq 2 ]] || { usage >&2; exit 2; }
    start_and_launch "$2"
    ;;
'''

    if text.count(old_cli) != 1:
        raise SystemExit("ERROR: Launch command anchor not found.")

    text = text.replace(old_cli, new_cli, 1)

path.write_text(text)
PY

chmod 0755 "$SCRIPT"

printf '\n== Validate stage 4 ==\n'

if bash -n "$SCRIPT"; then
  echo "Shell syntax: VALID"
else
  echo "ERROR: Syntax validation failed."
  cp -a "${SCRIPT}.before-client-launch" "$SCRIPT"
  echo "Original version restored."
  exit 1
fi

printf '\n== Installed version ==\n'
"$SCRIPT" --version

printf '\n== Launcher actions installed ==\n'
grep -nE \
  'start_and_launch|Start one realm and launch|Launch one client only|--start-and-launch' \
  "$SCRIPT"

printf '\n== STAGE 4 COMPLETE ==\n'
```

### new message 58, block 1

Raw node: `40565681-659e-4f0a-bd08-aa4dd7da6a9e`. Local paths withheld where present.

```bash id="test-arac-launch"
CONTROL="[local-home-path]"
ROOT="[local-project-path]"

printf '\n== Launch ARAC client through Realm Control ==\n'
"$CONTROL" --launch arac

sleep 5

printf '\n== Recorded client PID ==\n'
cat "$ROOT/linux/runtime/arac/client.pid" 2>/dev/null ||
  echo "No client PID was recorded."

printf '\n== Client process check ==\n'
PID="$(cat "$ROOT/linux/runtime/arac/client.pid" 2>/dev/null || true)"

if [ -n "$PID" ] && kill -0 "$PID" 2>/dev/null; then
  echo "ARAC client process is running: PID $PID"
else
  echo "ARAC client process is not currently running."
fi

printf '\n== Recent client-launch log ==\n'
tail -n 60 "$ROOT/linux/runtime/arac/logs/client-launch.log" 2>/dev/null ||
  echo "No client-launch log exists."
```

### new message 60, block 1

Raw node: `50d8e605-7db2-42c1-a8a5-2e4e8ccfe823`. Local paths withheld where present.

```bash id="stop-direct-arac-client"
ROOT="[local-project-path]"
PID_FILE="$ROOT/linux/runtime/arac/client.pid"

printf '\n== Stop directly launched ARAC client ==\n'

kill_tree() {
  local parent="$1" child

  while IFS= read -r child; do
    [ -n "$child" ] && kill_tree "$child"
  done < <(pgrep -P "$parent" 2>/dev/null || true)

  kill "$parent" 2>/dev/null || true
}

PID="$(cat "$PID_FILE" 2>/dev/null || true)"

if [ -n "$PID" ] && kill -0 "$PID" 2>/dev/null; then
  echo "Stopping launcher process tree rooted at PID $PID..."
  kill_tree "$PID"
  sleep 3
else
  echo "Recorded launcher process is already stopped."
fi

printf '\n== Remaining ARAC client processes ==\n'
pgrep -af \
  '[local-project-path]' \
  2>/dev/null || echo "No matching ARAC/WoW processes remain."

rm -f "$PID_FILE"

printf '\n== DIRECT CLIENT TEST STOPPED ==\n'
```

### new message 62, block 1

Raw node: `71864cd1-fcae-4ef3-808d-3c3cd529fe9e`. Local paths withheld where present.

```bash id="client-profile-layout"
set -Eeuo pipefail

ROOT="[local-project-path]"
CLIENTS="$ROOT/private/clients"
PROFILES="$CLIENTS/profiles"
ACTIVE="$CLIENTS/worgoblin"

printf '\n== Confirm no WoW client is running ==\n'

if pgrep -af 'Wow\.exe|private/clients/(worgoblin|arac)' >/dev/null 2>&1; then
  echo "ERROR: A WoW client process is still running."
  pgrep -af 'Wow\.exe|private/clients/(worgoblin|arac)' || true
  exit 1
fi

echo "No WoW client process is running."

printf '\n== Validate current client directories ==\n'

if [ -L "$ACTIVE" ]; then
  echo "ERROR: Active path is already a symbolic link:"
  ls -ld "$ACTIVE"
  exit 1
fi

test -s "$CLIENTS/worgoblin/Wow.exe"
test -s "$CLIENTS/arac/Wow.exe"

du -sh \
  "$CLIENTS/worgoblin" \
  "$CLIENTS/arac"

printf '\n== Create permanent client-profile storage ==\n'

mkdir -p "$PROFILES"

if [ -e "$PROFILES/worgoblin" ] || [ -e "$PROFILES/arac" ]; then
  echo "ERROR: A destination profile already exists."
  find "$PROFILES" -mindepth 1 -maxdepth 1 -printf '%y  %p\n'
  exit 1
fi

mv "$CLIENTS/worgoblin" "$PROFILES/worgoblin"
mv "$CLIENTS/arac" "$PROFILES/arac"

printf '\n== Restore existing Steam shortcut path as active link ==\n'

ln -s "profiles/worgoblin" "$ACTIVE"

printf '\n== Verify client-profile layout ==\n'

ls -ld \
  "$ACTIVE" \
  "$PROFILES/worgoblin" \
  "$PROFILES/arac"

printf '\nActive profile resolves to:\n'
readlink -f "$ACTIVE"

printf '\nActive Wow.exe:\n'
stat -c '%s bytes  %n' "$ACTIVE/Wow.exe"

printf '\nPermanent profiles:\n'
for realm in worgoblin arac; do
  stat -c "$realm: %s bytes  %n" "$PROFILES/$realm/Wow.exe"
done

printf '\n== CLIENT PROFILE LAYOUT COMPLETE ==\n'
echo "The existing Steam shortcut still points to:"
echo "$ACTIVE/Wow.exe"
echo
echo "It currently resolves to the Worgoblin profile."
```

### new message 64, block 1

Raw node: `99d12b96-bcc8-45b4-8663-7f79f3eba771`. Local paths withheld where present.

```bash id="realm-control-stage-5"
set -e

SCRIPT="[local-home-path]"
BACKUP="${SCRIPT}.before-steam-profile-launch"

printf '\n== Back up current Realm Control 3.1.0 ==\n'

if [ ! -f "$BACKUP" ]; then
  cp -a "$SCRIPT" "$BACKUP"
  echo "Created: $BACKUP"
else
  echo "Existing backup retained: $BACKUP"
fi

printf '\n== Install Steam profile-switching launcher ==\n'

python3 - "$SCRIPT" <<'PY'
from pathlib import Path
import sys

path = Path(sys.argv[1])
text = path.read_text()

text = text.replace('VERSION="3.1.0"', 'VERSION="3.1.1"', 1)

old_helper = '''client_profile_dir() {
  local slug="$1" profile="${CLIENT_DIRS[$slug]:-}"
  [[ -n "$profile" ]] || return 1
  printf '%s/private/clients/%s' "$ROOT" "$profile"
}
'''

new_helper = '''client_profile_dir() {
  local slug="$1" profile="${CLIENT_DIRS[$slug]:-}"
  [[ -n "$profile" ]] || return 1
  printf '%s/private/clients/profiles/%s' "$ROOT" "$profile"
}
'''

if old_helper in text:
    text = text.replace(old_helper, new_helper, 1)
elif 'private/clients/profiles/%s' not in text:
    raise SystemExit("ERROR: client_profile_dir function was not found.")

start = text.find('launch_client() {')
end = text.find('\n}\n\nstart_and_launch()', start)

if start == -1 or end == -1:
    raise SystemExit("ERROR: launch_client function boundaries were not found.")

end += 3

new_launch = '''launch_client() {
  local slug="$1"
  local profile client_dir client_exe active active_target
  local switch_link steam_bin log_dir log_file

  valid_slug "$slug" || {
    fail "Unknown realm slug: $slug"
    return 1
  }

  check_static || return 1

  profile="${CLIENT_DIRS[$slug]:-}"

  if [[ -z "$profile" ]]; then
    fail "No dedicated client profile exists yet for ${NAMES[$slug]}."
    return 1
  fi

  client_dir="$(client_profile_dir "$slug")"
  client_exe="$client_dir/Wow.exe"
  active="$ROOT/private/clients/worgoblin"
  active_target="profiles/$profile"
  switch_link="${active}.switch.$$"
  steam_bin="$(command -v steam 2>/dev/null || true)"
  log_dir="$ROOT/linux/runtime/$slug/logs"
  log_file="$log_dir/client-launch.log"

  [[ -s "$client_exe" ]] || {
    fail "Client executable is missing: $client_exe"
    return 1
  }

  [[ -n "$steam_bin" && -x "$steam_bin" ]] || {
    fail "Steam executable is unavailable."
    return 1
  }

  [[ -L "$active" ]] || {
    fail "Active client path is not a symbolic link: $active"
    return 1
  }

  if pgrep -x Wow.exe >/dev/null 2>&1; then
    fail "World of Warcraft is already running. Close it before switching profiles."
    return 1
  fi

  mkdir -p "$log_dir"
  rm -f "$switch_link"

  ln -s "$active_target" "$switch_link"
  mv -Tf "$switch_link" "$active"

  if [[ "$(readlink -f "$active")" != "$(readlink -f "$client_dir")" ]]; then
    fail "Active-client profile switch failed."
    return 1
  fi

  rm -f "$ROOT/linux/runtime/$slug/client.pid"

  printf 'Active client profile: %s\\n' "${NAMES[$slug]}"
  printf '  Profile: %s\\n' "$client_dir"
  printf '  Steam shortcut path: %s/Wow.exe\\n' "$active"

  nohup "$steam_bin" -applaunch "$WOW_SHORTCUT_APPID" \
    >>"$log_file" 2>&1 &

  printf 'Steam launch requested for %s.\\n' "${NAMES[$slug]}"
  printf 'Client log: %s\\n' "$log_file"
}
'''

text = text[:start] + new_launch + text[end:]
path.write_text(text)
PY

chmod 0755 "$SCRIPT"

printf '\n== Validate stage 5 ==\n'

if bash -n "$SCRIPT"; then
  echo "Shell syntax: VALID"
else
  echo "ERROR: Syntax validation failed."
  cp -a "$BACKUP" "$SCRIPT"
  echo "Realm Control 3.1.0 restored."
  exit 1
fi

printf '\n== Installed version ==\n'
"$SCRIPT" --version

printf '\n== Client profile helper ==\n'
sed -n '/^client_profile_dir()/,/^}/p' "$SCRIPT"

printf '\n== Steam launch method ==\n'
grep -nE \
  'active_target=|mv -Tf|pgrep -x Wow.exe|steam_bin=.*command -v steam|-applaunch' \
  "$SCRIPT"

printf '\n== Current active profile remains ==\n'
readlink -f \
  [local-project-path]

printf '\n== STAGE 5 COMPLETE ==\n'
```

### new message 66, block 1

Raw node: `8823fe6f-8587-4000-b75f-7081e529b356`. Local paths withheld where present.

```bash
SCRIPT="[local-home-path]"

printf '\n== CURRENT VERSION ==\n'
grep -n '^VERSION=' "$SCRIPT"

printf '\n== SHELL SYNTAX ==\n'
if bash -n "$SCRIPT"; then
  echo "VALID"
else
  echo "INVALID"
fi

printf '\n== STEAM LAUNCH CODE ==\n'
grep -nE \
  'private/clients/profiles|active_target=|mv -Tf|pgrep -x Wow.exe|-applaunch|PROTON.*run' \
  "$SCRIPT" 2>/dev/null || echo "No Stage 5 launcher changes detected."

printf '\n== CURRENT ACTIVE CLIENT ==\n'
readlink -f \
  [local-project-path]

printf '\n== STAGE 5 BACKUP ==\n'
ls -l \
  [local-home-path] \
  2>/dev/null || echo "No Stage 5 backup exists."
```

### new message 68, block 1

Raw node: `f9d07c64-57a5-4390-b971-0ea202585606`. Local paths withheld where present.

```bash
SCRIPT="[local-home-path]"
TARGET="$(readlink -f "$SCRIPT")"
BACKUP="${TARGET}.backup-3.1.0-$(date +%Y%m%d-%H%M%S)"

printf '\n== REALM CONTROL PATHS ==\n'
printf 'Installed link: %s\n' "$SCRIPT"
printf 'Real script:    %s\n' "$TARGET"

printf '\n== CREATE REAL BACKUP ==\n'
cp -L "$SCRIPT" "$BACKUP"
chmod 0755 "$BACKUP"

printf 'Backup: %s\n' "$BACKUP"

printf '\n== VERIFY BACKUP ==\n'
test -f "$BACKUP" && test ! -L "$BACKUP" &&
  echo "Backup is an independent regular file."

cmp -s "$TARGET" "$BACKUP" &&
  echo "Backup exactly matches the current script."

bash -n "$BACKUP" &&
  echo "Backup shell syntax: VALID"

printf '\n== CURRENT SCRIPT STATE ==\n'
grep -n '^VERSION=' "$TARGET"
grep -n 'PROTON.*run' "$TARGET" || true
```

### new message 70, block 1

Raw node: `dfa6e070-5efa-4c37-a7d0-629d286c4583`. Local paths withheld where present.

```bash
set -e

SCRIPT="[local-project-path]"

printf '\n== Update client profile path ==\n'

sed -i \
  's|VERSION="3.1.0"|VERSION="3.1.1"|; s|%s/private/clients/%s|%s/private/clients/profiles/%s|' \
  "$SCRIPT"

printf '\n== Validate script ==\n'

bash -n "$SCRIPT"
echo "Shell syntax: VALID"

printf '\n== Current version and profile helper ==\n'

grep -n '^VERSION=' "$SCRIPT"
sed -n '/^client_profile_dir()/,/^}/p' "$SCRIPT"

printf '\n== STAGE 5A COMPLETE ==\n'
```

### new message 72, block 1

Raw node: `301a2e43-83ac-44cf-8673-fcc8b266797f`. Local paths withheld where present.

```bash id="launch-function-audit"
SCRIPT="[local-project-path]"

printf '\n== CURRENT launch_client FUNCTION ==\n'
sed -n '/^launch_client()/,/^}/p' "$SCRIPT"
```

### new message 74, block 1

Raw node: `1f945df0-e200-4bf3-bbcb-d1e1d9937b91`. Local paths withheld where present.

```bash id="realm-control-stage-5b"
set -e

SCRIPT="[local-project-path]"

printf '\n== Replace direct-Proton launcher ==\n'

python3 - "$SCRIPT" <<'PY'
from pathlib import Path
import sys

path = Path(sys.argv[1])
text = path.read_text()

start = text.index("launch_client() {")
end = text.index("\n}\n\nstart_and_launch()", start) + 3

new = r'''launch_client() {
  local slug="$1"
  local profile client_dir client_exe
  local active active_target switch_link
  local steam_bin log_dir log_file

  valid_slug "$slug" || {
    fail "Unknown realm slug: $slug"
    return 1
  }

  check_static || return 1

  profile="${CLIENT_DIRS[$slug]:-}"
  [[ -n "$profile" ]] || {
    fail "No dedicated client profile exists yet for ${NAMES[$slug]}."
    return 1
  }

  client_dir="$(client_profile_dir "$slug")"
  client_exe="$client_dir/Wow.exe"
  active="$ROOT/private/clients/worgoblin"
  active_target="profiles/$profile"
  switch_link="${active}.switch.$$"
  steam_bin="$(command -v steam 2>/dev/null || true)"
  log_dir="$ROOT/linux/runtime/$slug/logs"
  log_file="$log_dir/client-launch.log"

  [[ -s "$client_exe" ]] || {
    fail "Client executable is missing: $client_exe"
    return 1
  }

  [[ -n "$steam_bin" && -x "$steam_bin" ]] || {
    fail "Steam executable is unavailable."
    return 1
  }

  [[ -L "$active" ]] || {
    fail "Active client path is not a symbolic link: $active"
    return 1
  }

  if pgrep -x Wow.exe >/dev/null 2>&1; then
    fail "World of Warcraft is already running. Close it before switching profiles."
    return 1
  fi

  mkdir -p "$log_dir"
  rm -f "$switch_link"

  ln -s "$active_target" "$switch_link"
  mv -Tf "$switch_link" "$active"

  if [[ "$(readlink -f "$active")" != "$(readlink -f "$client_dir")" ]]; then
    fail "Active-client profile switch failed."
    return 1
  fi

  printf 'Active client profile: %s\n' "${NAMES[$slug]}"
  printf '  Profile: %s\n' "$client_dir"
  printf 'Launching through the existing Steam shortcut...\n'

  nohup "$steam_bin" "steam://rungameid/$WOW_SHORTCUT_APPID" \
    >>"$log_file" 2>&1 &

  printf 'Steam launch requested for %s.\n' "${NAMES[$slug]}"
  printf 'Client log: %s\n' "$log_file"
}'''

path.write_text(text[:start] + new + text[end:])
PY

chmod 0755 "$SCRIPT"

printf '\n== Validate Stage 5B ==\n'

bash -n "$SCRIPT"
echo "Shell syntax: VALID"

printf '\n== Installed launch method ==\n'
grep -nE \
  'active_target=|mv -Tf|pgrep -x Wow.exe|steam://rungameid|PROTON.*run' \
  "$SCRIPT"

printf '\n== Current active profile ==\n'
readlink -f \
  [local-project-path]

printf '\n== STAGE 5B COMPLETE ==\n'
```

### new message 76, block 1

Raw node: `d510a1bb-2c5b-477f-bf86-96a9cd74f193`. Local paths withheld where present.

```bash
bash "$HOME/Downloads/patch_blaine_realm_control_steam_launch.sh"
```

### new message 78, block 1

Raw node: `965fa075-4f87-4369-b481-d4fc28a60b1c`. Local paths withheld where present.

```bash id="run-steam-launch-patch-v2"
bash "$HOME/Downloads/patch_blaine_realm_control_steam_launch_v2.sh"
```

### new message 80, block 1

Raw node: `38aa34c2-25af-42e3-9530-5b7a56eddf87`. Local paths withheld where present.

```bash
[local-home-path] --launch arac
```

### new message 82, block 1

Raw node: `9e616407-3a0d-4b5c-9790-ddda11c68433`. Local paths withheld where present.

```bash id="steam-launch-diagnostic"
ROOT="[local-project-path]"
LOG="$ROOT/linux/runtime/arac/logs/client-launch.log"

printf '\n== CLIENT LAUNCH LOG ==\n'
if [ -s "$LOG" ]; then
  cat "$LOG"
else
  echo "Log is empty or missing."
fi

printf '\n== STEAM EXECUTABLE ==\n'
command -v steam || true

printf '\n== RUNNING STEAM PROCESSES ==\n'
pgrep -af 'steam|Steam' | head -30 || echo "No Steam processes found."

printf '\n== ACTIVE CLIENT PROFILE ==\n'
readlink -f "$ROOT/private/clients/worgoblin"

printf '\n== WOW PROCESS CHECK ==\n'
pgrep -af 'Wow\.exe|wineserver|proton' || echo "No WoW/Proton processes found."
```

### new message 84, block 1

Raw node: `0dbd6c11-98f2-4f11-9444-c0145ec1c23f`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
GAME_ID="13499112323377266688"

printf '\n== ACTIVE CLIENT ==\n'
readlink -f "$ROOT/private/clients/worgoblin"

printf '\n== LAUNCH THROUGH STEAM ==\n'
/usr/bin/steam "steam://rungameid/$GAME_ID"

sleep 8

printf '\n== WOW PROCESS CHECK ==\n'
pgrep -af 'Wow\.exe|proton' || echo "No WoW/Proton process started."
```

### new message 86, block 1

Raw node: `c2b45017-5de6-40e1-8cd1-c185ec5feb31`. Local paths withheld where present.

```bash id="patch-steam-game-id"
set -e

SCRIPT="[local-project-path]"

sed -i \
  '/^WOW_SHORTCUT_APPID=/a WOW_SHORTCUT_GAMEID="${BLAINE_WOW_GAMEID:-13499112323377266688}"' \
  "$SCRIPT"

sed -i \
  's|steam://rungameid/$WOW_SHORTCUT_APPID|steam://rungameid/$WOW_SHORTCUT_GAMEID|' \
  "$SCRIPT"

bash -n "$SCRIPT"

printf '\n== STEAM IDENTIFIERS ==\n'
grep -n '^WOW_SHORTCUT_.*ID=' "$SCRIPT"

printf '\n== LAUNCH COMMAND ==\n'
grep -n 'steam://rungameid' "$SCRIPT"

printf '\n== PATCH COMPLETE ==\n'
echo "Shell syntax: VALID"
```

### new message 88, block 1

Raw node: `3f321267-7ffc-4cb9-8eba-2a55308ff5bb`. Local paths withheld where present.

```bash id="final-arac-launch-test"
[local-home-path] --launch arac
```

### new message 92, block 1

Raw node: `caeaeb42-2748-463a-9f2c-a3dba8c47de9`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
PROFILES="$ROOT/private/clients/profiles"
ACTIVE="$ROOT/private/clients/worgoblin"

printf '\n================================================================\n'
printf 'BEGIN WORGOBLIN CLIENT AUDIT\n'
printf '================================================================\n'

printf '\n== Active client profile ==\n'
ls -ld "$ACTIVE"
readlink -f "$ACTIVE"

for PROFILE in worgoblin arac; do
  CLIENT="$PROFILES/$PROFILE"

  printf '\n== %s executable ==\n' "$PROFILE"
  sha256sum "$CLIENT/Wow.exe"

  printf '\n== %s client patches ==\n' "$PROFILE"
  find "$CLIENT/Data" -maxdepth 1 -type f \
    \( -iname 'patch*.mpq' -o -iname 'locale*.mpq' \) \
    -printf '%10s bytes  %f\n' |
    sort

  printf '\n== %s loose GlueXML files ==\n' "$PROFILE"
  if [ -f "$CLIENT/Interface/GlueXML/GlueParent.lua" ]; then
    stat -c '%s bytes  %y  %n' \
      "$CLIENT/Interface/GlueXML/GlueParent.lua"

    printf '%s\n' '-- GlueParent.lua lines 375-390 --'
    nl -ba "$CLIENT/Interface/GlueXML/GlueParent.lua" |
      sed -n '375,390p'
  else
    echo "No loose Interface/GlueXML/GlueParent.lua"
  fi
done

printf '\n================================================================\n'
printf 'END WORGOBLIN CLIENT AUDIT\n'
printf '================================================================\n'
```

### new message 94, block 1

Raw node: `4d2858d6-50ca-47bf-9749-d3697ca55b37`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"

printf '\n================================================================\n'
printf 'BEGIN WORGOBLIN PATCH SEARCH\n'
printf '================================================================\n'

find "$ROOT" -type f \
  \( -iname 'patch-a.mpq' \
     -o -iname 'patch-z.mpq' \
     -o -iname '*worgoblin*.mpq' \
     -o -iname '*wargoblin*.mpq' \) \
  -printf '%TY-%Tm-%Td %TH:%TM:%TS  %12s bytes  %p\n' \
  2>/dev/null |
sort

printf '\n== Worgoblin profile Data directory ==\n'
find "$ROOT/private/clients/profiles/worgoblin/Data" \
  -maxdepth 1 -type f \
  -printf '%TY-%Tm-%Td %TH:%TM:%TS  %12s bytes  %f\n' |
sort

printf '\n================================================================\n'
printf 'END WORGOBLIN PATCH SEARCH\n'
printf '================================================================\n'
```

### new message 96, block 1

Raw node: `6b8090ad-c790-4449-8d4b-ea4a8f59dfa2`. Local paths withheld where present.

```bash id="worgoblin-source-client-audit"
ROOT="[local-project-path]"

printf '\n================================================================\n'
printf 'BEGIN WORGOBLIN SOURCE CLIENT AUDIT\n'
printf '================================================================\n'

for BASE in \
  "$ROOT/private/intake" \
  "$ROOT/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin"
do
  printf '\n== Search root: %s ==\n' "$BASE"

  if [ ! -d "$BASE" ]; then
    echo "Directory not found."
    continue
  fi

  find "$BASE" -type f \
    \( -iname '*.mpq' \
       -o -iname '*.zip' \
       -o -iname '*.7z' \
       -o -iname '*.rar' \
       -o -iname '*client*' \
       -o -iname '*patch*' \
       -o -iname '*glue*' \
       -o -iname 'readme*' \) \
    -printf '%12s bytes  %p\n' \
    2>/dev/null |
    sort
done

printf '\n== References to client patches or GlueXML ==\n'

grep -RInE \
  'patch-[A-Z]\.MPQ|patch-[a-z]\.MPQ|GlueXML|GlueParent|PlayGlueAmbience|client patch|custom client' \
  "$ROOT/private/intake" \
  "$ROOT/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin" \
  2>/dev/null |
  head -200 || true

printf '\n================================================================\n'
printf 'END WORGOBLIN SOURCE CLIENT AUDIT\n'
printf '================================================================\n'
```

### new message 97, block 1

Raw node: `7cf5ae86-9279-4d03-af26-b7cdb6328990`. Local paths withheld where present.

```bash id="audit-worgoblin-glueparent"
ROOT="[local-project-path]"
CLIENT="$ROOT/private/clients/profiles/worgoblin"
UPSTREAM="$ROOT/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin/data/patch/Interface/GlueXML/GlueParent.lua"
BACKUP="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/GlueParent.lua.before-ambience-guard-20260720-144330"

printf '\n================================================================\n'
printf 'BEGIN WORGOBLIN GLUEPARENT AUDIT\n'
printf '================================================================\n'

printf '\n== Active launcher profile ==\n'
readlink -f "$ROOT/private/clients/worgoblin"

printf '\n== Directory-based client patches ==\n'
find "$CLIENT/Data" -mindepth 1 -maxdepth 1 -type d \
  -printf '%f\n' | sort

for PATCH in "$CLIENT/Data/patch-A.MPQ" "$CLIENT/Data/patch-Z.MPQ"; do
  [ -d "$PATCH" ] || continue

  GLUE="$PATCH/Interface/GlueXML/GlueParent.lua"

  printf '\n== Patch directory ==\n%s\n' "$PATCH"
  du -sh "$PATCH"

  printf '\n== GlueParent checksums ==\n'
  if [ -f "$GLUE" ]; then
    sha256sum "$GLUE"
    [ -f "$UPSTREAM" ] && sha256sum "$UPSTREAM"
    [ -f "$BACKUP" ] && sha256sum "$BACKUP"

    printf '\n== Active GlueParent lines 376-398 ==\n'
    nl -ba "$GLUE" | sed -n '376,398p'
  else
    echo "GlueParent.lua is missing from this patch directory."
  fi
done

printf '\n================================================================\n'
printf 'END WORGOBLIN GLUEPARENT AUDIT\n'
printf '================================================================\n'
```

### new message 99, block 1

Raw node: `d996b6bc-fd08-4b5f-bd35-a431c00ce792`. Local paths withheld where present.

```bash id="audit-all-glue-ambience-calls"
ROOT="[local-project-path]"
GLUE="$ROOT/private/clients/profiles/worgoblin/Data/patch-Z.MPQ/Interface/GlueXML/GlueParent.lua"

printf '\n== ALL PlayGlueAmbience CALLS ==\n'
grep -n -C 4 'PlayGlueAmbience' "$GLUE"

printf '\n== GlueAmbienceTracks DEFINITIONS ==\n'
grep -RIn -C 3 'GlueAmbienceTracks' \
  "$ROOT/private/clients/profiles/worgoblin/Data/patch-Z.MPQ/Interface/GlueXML" \
  2>/dev/null | head -160

printf '\n== ACTIVE PROFILE MAP IN REALM CONTROL ==\n'
grep -n -A6 -B2 'CLIENT_DIRS=' \
  "$ROOT/linux/tools/blaine-realm-control"
```

### new message 100, block 1

Raw node: `1709d57a-fa34-4408-a659-a170b9958364`. Local paths withheld where present.

```bash id="restore-worgoblin-patch-name"
set -e

CLIENT="[local-project-path]"
OLD="$CLIENT/Data/patch-Z.MPQ"
NEW="$CLIENT/Data/patch-A.MPQ"

printf '\n== Confirm WoW is closed ==\n'

if pgrep -af 'Wow\.exe' >/dev/null 2>&1; then
  echo "ERROR: WoW is still running. Close it first."
  pgrep -af 'Wow\.exe'
  exit 1
fi

printf '\n== Validate current patch ==\n'

test -d "$OLD"
test ! -e "$NEW"

du -sh "$OLD"
sha256sum "$OLD/Interface/GlueXML/GlueParent.lua"

printf '\n== Restore documented Worgoblin patch name ==\n'

mv "$OLD" "$NEW"

printf '\n== Verify ==\n'

ls -ld "$NEW"
sha256sum "$NEW/Interface/GlueXML/GlueParent.lua"

printf '\n== WORGOBLIN PATCH RESTORED AS patch-A.MPQ ==\n'
```

### new message 102, block 1

Raw node: `d65c439b-3cd1-45e1-ac71-b188c61ffa71`. Local paths withheld where present.

```bash
[local-home-path] --launch wargoblin
```

### new message 104, block 1

Raw node: `bb22ffae-612b-40d3-ba37-eb4975317586`. Local paths withheld where present.

```bash
ROOT="[local-project-path]"
DIR="$ROOT/linux/runtime/wargoblin/logs"
LOG="$DIR/client-launch.log"

printf '\n== WARGOBLIN LOG PERMISSIONS ==\n'
ls -ld \
  "$ROOT/linux/runtime/wargoblin" \
  "$DIR" 2>&1 || true

ls -l "$LOG" 2>&1 || true

printf '\n== OWNERSHIP DETAILS ==\n'
stat -c '%U:%G  %a  %n' \
  "$ROOT/linux/runtime/wargoblin" \
  "$DIR" \
  "$LOG" 2>/dev/null || true
```

### new message 106, block 1

Raw node: `99ea6d16-fe71-406f-aa94-4aa5fc06672a`. Local paths withheld where present.

```bash
set -e

SCRIPT="[local-project-path]"

printf '\n== Update client log directory ==\n'

sed -i \
  's|log_dir="$ROOT/linux/runtime/$slug/logs"|log_dir="$ROOT/linux/runtime/$slug/client-logs"|' \
  "$SCRIPT"

bash -n "$SCRIPT"

printf '\n== Verify ==\n'
grep -n 'log_dir=.*client-logs' "$SCRIPT"

printf '\n== CLIENT LOG PATH FIXED ==\n'
echo "Shell syntax: VALID"
```

### new message 108, block 1

Raw node: `22597768-ac18-4f76-b001-fcdde5a54477`. Local paths withheld where present.

```bash
[local-home-path] --launch wargoblin
```

