# ARAC server setup

- Conversation ID: `6a5e9b2a-8394-83e8-94fc-ccff08acf531`
- Exported: 2026-12-16T02:15:53.599Z
- Scope: human-visible user/assistant messages on the active conversation branch
- Raw source: matching .raw.json archive containing the complete ChatGPT conversation endpoint response

---

## User

ok, I figured this is the perfect time to change over to a new chat. the worgoblin server IS working. I want to start fresh with changing the other template server to ARAC

## Assistant

Good. **Worgoblin is now confirmed operational**, and we will leave it untouched.

The ARAC conversion will use `heyitsbench/mod-arac`. Its installation requires three coordinated pieces: applying its SQL to the realm’s world database, replacing the server-side DBC files, and loading its client MPQ patch. We will not blindly retain the repository’s `Patch-A.MPQ` filename; the Worgoblin work already demonstrated why patch load order must be controlled. citeturn355499view0

First, establish exactly what currently exists for the ARAC template realm—expected realm ID **4** and world port **8088**—without modifying anything:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"

printf '\n== ARAC/template directories ==\n'
find "$ROOT" -maxdepth 6 -type d \
  \( -iname '*arac*' -o -iname '*template*' \) \
  -print 2>/dev/null | sort

printf '\n== ARAC/template containers ==\n'
/home/deck/bin/docker ps -a \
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

Paste the complete output. The next step will identify the exact template source, containers, databases, and build state before creating the ARAC-specific baseline.

## User

one of the things I want you to do is give me a spacer between the prompt and the output please.

## Assistant

Understood. From now on, I’ll put a clear spacer between the command block and the output area so they do not run together visually.

## User

lets do it for this one

## Assistant

Run this read-only inventory:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"

printf '\n== ARAC/template directories ==\n'
find "$ROOT" -maxdepth 6 -type d \
  \( -iname '*arac*' -o -iname '*template*' \) \
  -print 2>/dev/null | sort

printf '\n== ARAC/template containers ==\n'
/home/deck/bin/docker ps -a \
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


---

**Paste the complete output below this spacer.**

## Assistant

The earlier search was noisy because it matched generic character-related text in Faction Free. This next audit targets only the ARAC source, intake package, runtime, and compose definition. It remains read-only.

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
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


---

**Paste the complete output below this spacer.**

## Assistant

The uploaded output contains only the final runtime-data section; the repository, module intake, and compose sections were not captured. One important finding is already visible: `CharVariations.dbc` is currently **zero bytes**, so we must not build or start ARAC until the client-data state is corrected. fileciteturn1file0

Run this smaller read-only audit:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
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


---

**Paste the complete output below this spacer.**

## User

== ARAC SOURCE STATUS ==
## HEAD (no branch)
HEAD: 34a8bd6655c02448d3da6195dcd00647f634dde3
DATE: 2026-07-15T00:13:13-03:00
SUBJECT: fix(Core/Calendar): correct malformed mail subject when deleting a ca… (#26615)

REMOTES:
origin  https://github.com/azerothcore/azerothcore-wotlk.git (fetch)
origin  https://github.com/azerothcore/azerothcore-wotlk.git (push)

== CURRENT SOURCE MODULES ==
mod-ah-bot-plus

== ARAC INTAKE DIRECTORY STRUCTURE ==
d  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac
d  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/audit
d  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream
d  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac
d  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac/data
d  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac/.git
d  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac/.github
d  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac/images
d  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac/patch-contents
d  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/arac
f  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/audit/RELEVANT-FILES.txt
f  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/audit/SHA256SUMS.txt
f  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/audit/SOURCE-METADATA.txt
f  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/audit/UPSTREAM.bundle
f  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac/icon.png
f  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac/icons.png
f  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac/LICENSE
f  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac-offline.bundle
f  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac/Patch-A.MPQ
f  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac/README.md
f  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/arac/BRANCHES.txt
f  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/arac/BUILD-INTEGRATION-FILES.txt
f  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/arac/CLIENT-AND-BINARY-ASSETS.txt
f  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/arac/COMMIT-HISTORY.txt
f  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/arac/CONFIG-FILES.txt
f  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/arac/CONFIG-KEYS.txt
f  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/arac/FILE-SIZES.txt
f  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/arac/LICENSE-CONTENTS.txt
f  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/arac/OVERVIEW.txt
f  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/arac/README-CONTENTS.txt
f  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/arac/RELEVANT-FILES.txt
f  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/arac/SOURCE-FILES.txt
f  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/arac/SQL-FILES.txt
f  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/arac/SQL-OPERATIONS.txt
f  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/arac/TAGS.txt
f  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/arac/TRACKED-FILES.txt
f  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/arac/TRACKED-SHA256SUMS.txt

== ARAC INSTALLATION ARTIFACTS ==
      1172 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac/data/sql/Copy for Custom Race.sql
      1172 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac/data/sql/db-world/(Optional)/Copy for Custom Race.sql
      1552 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac/README.md
      1691 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/arac/README-CONTENTS.txt
       221 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac/patch-contents/DBFilesContent/CharBaseInfo.dbc
    247780 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac/data/sql/db-world/arac.sql
     26685 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac/Patch-A.MPQ
     65733 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac/patch-contents/DBFilesContent/CharStartOutfit.dbc
      7733 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac/patch-contents/DBFilesContent/SkillRaceClassInfo.dbc

== COMPOSE BUILD AND IMAGE SETTINGS ==
4:  context: ../../../repositories/derived/azerothcore-wotlk-arac
5:  dockerfile: apps/docker/Dockerfile
18:    container_name: blaine-ac-arac-database
19:    image: mysql:8.4
33:    container_name: blaine-ac-arac-db-import
34:    image: blaine-ac-arac-db-import:34a8bd6655c0
39:        - type=local,src=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/arac/buildkit-cache/db-import
46:      - ../../runtime/arac/etc:/azerothcore/env/dist/etc
47:      - ../../runtime/arac/logs:/azerothcore/env/dist/logs
54:    container_name: blaine-ac-arac-client-data-init
55:    image: blaine-ac-arac-client-data:34a8bd6655c0
60:        - type=local,src=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/arac/buildkit-cache/client-data
62:      - ../../runtime/arac/data:/azerothcore/env/dist/data
66:    container_name: blaine-ac-arac-worldserver
67:    image: blaine-ac-arac-worldserver:34a8bd6655c0
72:        - type=local,src=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/arac/buildkit-cache/worldserver
79:      - ../../runtime/arac/etc:/azerothcore/env/dist/etc
80:      - ../../runtime/arac/logs:/azerothcore/env/dist/logs
81:      - ../../runtime/arac/data:/azerothcore/env/dist/data:ro
84:      - "127.0.0.1:8088:8085"

== ZERO-BYTE ARAC DBC FILES ==
CharVariations.dbc

== DBC TOTALS ==
DBC files: 247
Zero-byte DBC files: 1
(deck@steamdeck ~)$

## Assistant

The source is still clean at the Vanilla core pin, and ARAC has not yet been installed. The package contains:

- One world-database SQL file.
- Three modified DBC files.
- One client MPQ patch.
- No compiled server module.
- Existing AHBot remains present.
- `CharVariations.dbc` is zero bytes, but ARAC does not appear to replace that file.

Before making changes, audit the exact SQL operations and compare the three required DBCs against the current server copies:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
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


---

**Paste the complete output below this spacer.**

## Assistant

The server-side ARAC installation can now proceed without rebuilding the core. This command affects only the stopped ARAC realm. It creates a full compressed world-database backup, preserves the original DBCs, applies the upstream SQL, installs the three ARAC DBC files, verifies every replacement, and stops the database afterward. The client patch will be handled separately so it cannot contaminate Worgoblin or the clean client. fileciteturn2file0

```bash id="jmq6yq"
set -Eeuo pipefail

ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
COMPOSE_DIR="$ROOT/linux/containers/arac"
MOD="$ROOT/private/intake/20260719/mods/arac/upstream/mod-arac"
SQL="$MOD/data/sql/db-world/arac.sql"
DBC_SRC="$MOD/patch-contents/DBFilesContent"
DBC_DST="$ROOT/linux/runtime/arac/data/dbc"
STAMP="$(date +%Y%m%d-%H%M%S)"
BACKUP="$ROOT/linux/backups/arac/pre-mod-arac-$STAMP"
DOCKER="/home/deck/bin/docker"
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


---

**Paste the complete output below this spacer.**

## User

it ran for a sec and crashed konsole

## Assistant

Do **not** rerun the installation command. This audit only checks what completed and keeps Konsole open afterward.

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
DOCKER="/home/deck/bin/docker"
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


---

**Paste the complete output below this spacer.**

## User

== ARAC CONTAINER STATUS ==
blaine-ac-arac-worldserver      Exited (0) 10 minutes ago       blaine-ac-arac-worldserver:34a8bd6655c0
blaine-ac-arac-db-import        Exited (0) 59 minutes ago       blaine-ac-arac-db-import:34a8bd6655c0
blaine-ac-arac-database Up About a minute (healthy)     mysql:8.4
blaine-ac-arac-client-data-init Exited (0) 59 minutes ago       blaine-ac-arac-client-data:34a8bd6655c0

== LATEST ARAC BACKUP DIRECTORY ==
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/backups/arac/pre-mod-arac-20260720-151501
       145 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/backups/arac/pre-mod-arac-20260720-151501/original-dbc/CharBaseInfo.dbc
       194 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/backups/arac/pre-mod-arac-20260720-151501/acore_world-before-mod-arac.sql.gz.sha256
     37317 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/backups/arac/pre-mod-arac-20260720-151501/original-dbc/CharStartOutfit.dbc
      7733 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/backups/arac/pre-mod-arac-20260720-151501/original-dbc/SkillRaceClassInfo.dbc
  91373867 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/backups/arac/pre-mod-arac-20260720-151501/acore_world-before-mod-arac.sql.gz

Database backup test: VALID

== CURRENT ARAC DBC STATE ==

-- CharBaseInfo.dbc --
Runtime: 145 bytes
ARAC replacement: NOT INSTALLED

-- CharStartOutfit.dbc --
Runtime: 37317 bytes
ARAC replacement: NOT INSTALLED

-- SkillRaceClassInfo.dbc --
Runtime: 7733 bytes
ARAC replacement: NOT INSTALLED

== DATABASE AVAILABILITY ==
ARAC database is running.

== POSSIBLE ARAC SQL RESULTS ==
mysql: [Warning] Using a password on the command line interface can be insecure.
playercreateinfo_rows   100
unrestricted_skill_rows 57
ARAC_totem_models       20

== RECENT DATABASE LOGS ==
2026-07-20 08:21:40+00:00 [Note] [Entrypoint]: Switching to dedicated user 'mysql'
2026-07-20 08:21:40+00:00 [Note] [Entrypoint]: Entrypoint script for MySQL Server 8.4.10-1.el9 started.
'/var/lib/mysql/mysql.sock' -> '/var/run/mysqld/mysqld.sock'
2026-07-20T08:21:40.582120Z 0 [System] [MY-015015] [Server] MySQL Server - start.
2026-07-20T08:21:40.809787Z 0 [System] [MY-010116] [Server] /usr/sbin/mysqld (mysqld 8.4.10) starting as process 1
2026-07-20T08:21:40.820873Z 1 [System] [MY-013576] [InnoDB] InnoDB initialization has started.
2026-07-20T08:21:43.119110Z 1 [System] [MY-013577] [InnoDB] InnoDB initialization has ended.
2026-07-20T08:21:43.964317Z 0 [Warning] [MY-010068] [Server] CA certificate ca.pem is self signed.
2026-07-20T08:21:43.964365Z 0 [System] [MY-013602] [Server] Channel mysql_main configured to support TLS. Encrypted connections are now supported for this channel.
2026-07-20T08:21:43.971150Z 0 [Warning] [MY-011810] [Server] Insecure configuration for --pid-file: Location '/var/run/mysqld' in the path is accessible to all OS users. Consider choosing a different directory.
2026-07-20T08:21:44.024968Z 0 [System] [MY-011323] [Server] X Plugin ready for connections. Bind-address: '::' port: 33060, socket: /var/run/mysqld/mysqlx.sock
2026-07-20T08:21:44.025135Z 0 [System] [MY-010931] [Server] /usr/sbin/mysqld: ready for connections. Version: '8.4.10'  socket: '/var/run/mysqld/mysqld.sock'  port: 3306  MySQL Community Server - GPL.
2026-07-20T15:15:27.513752Z 0 [System] [MY-013172] [Server] Received SHUTDOWN from user <via user signal>. Shutting down mysqld (Version: 8.4.10).
2026-07-20T15:15:28.504268Z 0 [System] [MY-010910] [Server] /usr/sbin/mysqld: Shutdown complete (mysqld 8.4.10)  MySQL Community Server - GPL.
2026-07-20T15:15:28.504366Z 0 [System] [MY-015016] [Server] MySQL Server - end.
2026-07-20 15:22:17+00:00 [Note] [Entrypoint]: Entrypoint script for MySQL Server 8.4.10-1.el9 started.
2026-07-20 15:22:18+00:00 [Note] [Entrypoint]: Switching to dedicated user 'mysql'
2026-07-20 15:22:18+00:00 [Note] [Entrypoint]: Entrypoint script for MySQL Server 8.4.10-1.el9 started.
'/var/lib/mysql/mysql.sock' -> '/var/run/mysqld/mysqld.sock'
2026-07-20T15:22:18.450771Z 0 [System] [MY-015015] [Server] MySQL Server - start.
2026-07-20T15:22:18.664358Z 0 [System] [MY-010116] [Server] /usr/sbin/mysqld (mysqld 8.4.10) starting as process 1
2026-07-20T15:22:18.672452Z 1 [System] [MY-013576] [InnoDB] InnoDB initialization has started.
2026-07-20T15:22:19.847932Z 1 [System] [MY-013577] [InnoDB] InnoDB initialization has ended.
2026-07-20T15:22:20.407128Z 0 [Warning] [MY-010068] [Server] CA certificate ca.pem is self signed.
2026-07-20T15:22:20.407181Z 0 [System] [MY-013602] [Server] Channel mysql_main configured to support TLS. Encrypted connections are now supported for this channel.
2026-07-20T15:22:20.415562Z 0 [Warning] [MY-011810] [Server] Insecure configuration for --pid-file: Location '/var/run/mysqld' in the path is accessible to all OS users. Consider choosing a different directory.
2026-07-20T15:22:20.474833Z 0 [System] [MY-011323] [Server] X Plugin ready for connections. Bind-address: '::' port: 33060, socket: /var/run/mysqld/mysqlx.sock
2026-07-20T15:22:20.474929Z 0 [System] [MY-010931] [Server] /usr/sbin/mysqld: ready for connections. Version: '8.4.10'  socket: '/var/run/mysqld/mysqld.sock'  port: 3306  MySQL Community Server - GPL.
2026-07-20T17:36:09.948909Z 0 [System] [MY-013172] [Server] Received SHUTDOWN from user <via user signal>. Shutting down mysqld (Version: 8.4.10).
2026-07-20T17:36:11.091066Z 0 [System] [MY-010910] [Server] /usr/sbin/mysqld: Shutdown complete (mysqld 8.4.10)  MySQL Community Server - GPL.
2026-07-20T17:36:11.091156Z 0 [System] [MY-015016] [Server] MySQL Server - end.
2026-07-20 21:16:51+00:00 [Note] [Entrypoint]: Entrypoint script for MySQL Server 8.4.10-1.el9 started.
2026-07-20 21:16:51+00:00 [Note] [Entrypoint]: Switching to dedicated user 'mysql'
2026-07-20 21:16:51+00:00 [Note] [Entrypoint]: Entrypoint script for MySQL Server 8.4.10-1.el9 started.
'/var/lib/mysql/mysql.sock' -> '/var/run/mysqld/mysqld.sock'
2026-07-20T21:16:52.141496Z 0 [System] [MY-015015] [Server] MySQL Server - start.
2026-07-20T21:16:52.383540Z 0 [System] [MY-010116] [Server] /usr/sbin/mysqld (mysqld 8.4.10) starting as process 1
2026-07-20T21:16:52.393199Z 1 [System] [MY-013576] [InnoDB] InnoDB initialization has started.
2026-07-20T21:16:53.468619Z 1 [System] [MY-013577] [InnoDB] InnoDB initialization has ended.
2026-07-20T21:16:54.019316Z 0 [Warning] [MY-010068] [Server] CA certificate ca.pem is self signed.
2026-07-20T21:16:54.019392Z 0 [System] [MY-013602] [Server] Channel mysql_main configured to support TLS. Encrypted connections are now supported for this channel.
2026-07-20T21:16:54.025497Z 0 [Warning] [MY-011810] [Server] Insecure configuration for --pid-file: Location '/var/run/mysqld' in the path is accessible to all OS users. Consider choosing a different directory.
2026-07-20T21:16:54.074974Z 0 [System] [MY-011323] [Server] X Plugin ready for connections. Bind-address: '::' port: 33060, socket: /var/run/mysqld/mysqlx.sock
2026-07-20T21:16:54.075143Z 0 [System] [MY-010931] [Server] /usr/sbin/mysqld: ready for connections. Version: '8.4.10'  socket: '/var/run/mysqld/mysqld.sock'  port: 3306  MySQL Community Server - GPL.
2026-07-20T22:05:39.423302Z 0 [System] [MY-013172] [Server] Received SHUTDOWN from user <via user signal>. Shutting down mysqld (Version: 8.4.10).
2026-07-20T22:05:41.099392Z 0 [System] [MY-010910] [Server] /usr/sbin/mysqld: Shutdown complete (mysqld 8.4.10)  MySQL Community Server - GPL.
2026-07-20T22:05:41.099468Z 0 [System] [MY-015016] [Server] MySQL Server - end.
2026-07-20 22:15:02+00:00 [Note] [Entrypoint]: Entrypoint script for MySQL Server 8.4.10-1.el9 started.
2026-07-20 22:15:02+00:00 [Note] [Entrypoint]: Switching to dedicated user 'mysql'
2026-07-20 22:15:02+00:00 [Note] [Entrypoint]: Entrypoint script for MySQL Server 8.4.10-1.el9 started.
'/var/lib/mysql/mysql.sock' -> '/var/run/mysqld/mysqld.sock'
2026-07-20T22:15:03.014781Z 0 [System] [MY-015015] [Server] MySQL Server - start.
2026-07-20T22:15:03.239449Z 0 [System] [MY-010116] [Server] /usr/sbin/mysqld (mysqld 8.4.10) starting as process 1
2026-07-20T22:15:03.252159Z 1 [System] [MY-013576] [InnoDB] InnoDB initialization has started.
2026-07-20T22:15:04.137034Z 1 [System] [MY-013577] [InnoDB] InnoDB initialization has ended.
2026-07-20T22:15:04.616509Z 0 [Warning] [MY-010068] [Server] CA certificate ca.pem is self signed.
2026-07-20T22:15:04.616548Z 0 [System] [MY-013602] [Server] Channel mysql_main configured to support TLS. Encrypted connections are now supported for this channel.
2026-07-20T22:15:04.620938Z 0 [Warning] [MY-011810] [Server] Insecure configuration for --pid-file: Location '/var/run/mysqld' in the path is accessible to all OS users. Consider choosing a different directory.
2026-07-20T22:15:04.665959Z 0 [System] [MY-011323] [Server] X Plugin ready for connections. Bind-address: '::' port: 33060, socket: /var/run/mysqld/mysqlx.sock
2026-07-20T22:15:04.666071Z 0 [System] [MY-010931] [Server] /usr/sbin/mysqld: ready for connections. Version: '8.4.10'  socket: '/var/run/mysqld/mysqld.sock'  port: 3306  MySQL Community Server - GPL.

== AUDIT COMPLETE ==
Press Enter to return to the prompt: 
(deck@steamdeck ~)$

## Assistant

The crash occurred **after** the database backup and ARAC SQL installation, but **before** the DBC replacement stage.

Current state:

- Database backup: valid.
- ARAC SQL: appears installed.
- ARAC database: healthy and still running.
- Three ARAC DBC files: not installed yet.
- `CharVariations.dbc`: still zero bytes and must be repaired before starting the worldserver.

First, identify a valid replacement for `CharVariations.dbc` from one of the working realms:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"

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


---

**Paste the complete output below this spacer.**

## User

== CharVariations.dbc across realms ==

-- vanilla-wotlk --
Size: 0 bytes
e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/vanilla-wotlk/data/dbc/CharVariations.dbc

-- faction-free --
MISSING

-- wargoblin --
Size: 0 bytes
e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/CharVariations.dbc

-- arac --
Size: 0 bytes
e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/arac/data/dbc/CharVariations.dbc

-- ultimate --
Size: 0 bytes
e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/ultimate/data/dbc/CharVariations.dbc
(deck@steamdeck ~)$

## Assistant

That confirms `CharVariations.dbc` is a normal zero-byte placeholder in this deployment. Worgoblin works with the same file, so my earlier concern about it was misplaced.

The SQL installation completed. We only need to install the three ARAC DBC files, verify them, record the installation, and stop the ARAC database.

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
DOCKER="/home/deck/bin/docker"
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


---

**Paste the complete output below this spacer.**

## User

== Validate existing rollback backup ==
Rollback directory: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/backups/arac/pre-mod-arac-20260720-151501
Database backup: VALID

== Install ARAC server DBC files ==

-- CharBaseInfo.dbc --
Installation: VERIFIED
Runtime size: 221 bytes
b9d097d725ceb80bf9b35232babedb4caecae56991ba7f502b534c1c4c8141d1  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/arac/data/dbc/CharBaseInfo.dbc

-- CharStartOutfit.dbc --
Installation: VERIFIED
Runtime size: 65733 bytes
5c382f9fe162ef47a27a7e5fbdf16b4f9b3cfc67cf7ec08e484111bce96bfaf8  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/arac/data/dbc/CharStartOutfit.dbc

-- SkillRaceClassInfo.dbc --
Installation: VERIFIED
Runtime size: 7733 bytes
3205b7b579b98abe114ef5aff0824ebc2a61f8804a24d4d6c28025bc77f726b7  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/arac/data/dbc/SkillRaceClassInfo.dbc

== Record installation provenance ==
Installed: 2026-07-20T15:19:20-07:00
ARAC revision: 3f605e09c656eb3b620ef2d70c7ef61808c1cfb0
Core revision: 34a8bd6655c02448d3da6195dcd00647f634dde3
Database SQL: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac/data/sql/db-world/arac.sql
Database backup: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/backups/arac/pre-mod-arac-20260720-151501/acore_world-before-mod-arac.sql.gz

Installed DBC files:
b9d097d725ceb80bf9b35232babedb4caecae56991ba7f502b534c1c4c8141d1  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/arac/data/dbc/CharBaseInfo.dbc
5c382f9fe162ef47a27a7e5fbdf16b4f9b3cfc67cf7ec08e484111bce96bfaf8  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/arac/data/dbc/CharStartOutfit.dbc
3205b7b579b98abe114ef5aff0824ebc2a61f8804a24d4d6c28025bc77f726b7  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/arac/data/dbc/SkillRaceClassInfo.dbc

== Stop ARAC database pending client preparation ==
[+] stop 1/1
 ✔ Container blaine-ac-arac-database Stopped                            1.0s

== ARAC CONTAINER STATUS ==
blaine-ac-arac-worldserver      Exited (0) 13 minutes ago
blaine-ac-arac-db-import        Exited (0) About an hour ago
blaine-ac-arac-database Exited (0) Less than a second ago
blaine-ac-arac-client-data-init Exited (0) About an hour ago

== SERVER DBC INSTALLATION COMPLETE ==

Press Enter to return to the prompt

## Assistant

Server-side ARAC installation is complete and verified. The realm remains stopped, which is correct. Next we need establish the client source and patch-load order before creating the dedicated ARAC client.

Run this read-only client audit:

```bash id="gjq4q2"
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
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


---

**Paste the complete output below this spacer.**

## User

f -h "$CLIENTS" | tail -n 1(deck@steamdeck arac)$ CLIENTS="$ROOT/private/clients"
(deck@steamdeck arac)$ ARAC_MOD="$ROOT/private/intake/20260719/mods/arac/upstream/mod-arac"
(deck@steamdeck arac)$ 
(deck@steamdeck arac)$ printf '\n== AVAILABLE PRIVATE CLIENTS ==\n'

== AVAILABLE PRIVATE CLIENTS ==
(deck@steamdeck arac)$ find "$CLIENTS" -mindepth 1 -maxdepth 1 -type d \
>   -printf '%f\n' 2>/dev/null | sort
worgoblin
(deck@steamdeck arac)$ 
(deck@steamdeck arac)$ printf '\n== CLIENT EXECUTABLES ==\n'

== CLIENT EXECUTABLES ==
(deck@steamdeck arac)$ find "$CLIENTS" -mindepth 2 -maxdepth 2 -type f \
>   -iname 'Wow.exe' \
>   -printf '%10s bytes  %p\n' 2>/dev/null | sort
   7704216 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/worgoblin/Wow.exe
(deck@steamdeck arac)$ 
(deck@steamdeck arac)$ printf '\n== CLIENT REALMLISTS ==\n'

== CLIENT REALMLISTS ==
(deck@steamdeck arac)$ find "$CLIENTS" -mindepth 3 -maxdepth 3 -type f \
>   -iname 'realmlist.wtf' \
>   -print -exec sed -n '1,10p' {} \; 2>/dev/null
(deck@steamdeck arac)$ 
(deck@steamdeck arac)$ printf '\n== EXISTING CLIENT PATCH FILES ==\n'

== EXISTING CLIENT PATCH FILES ==
(deck@steamdeck arac)$ find "$CLIENTS" -mindepth 3 -maxdepth 3 \
>   \( -type f -o -type d \) \
>   -iname 'patch-*.MPQ' \
>   -printf '%y  %10s bytes  %p\n' 2>/dev/null | sort
d        4096 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/worgoblin/Data/patch-Z.MPQ
f  1401729059 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/worgoblin/Data/patch-2.MPQ
f   605089137 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/worgoblin/Data/patch-3.MPQ
f     9124021 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/worgoblin/Data/Patch-F.MPQ
(deck@steamdeck arac)$ 
(deck@steamdeck arac)$ printf '\n== ARAC CLIENT PATCH SOURCE ==\n'

== ARAC CLIENT PATCH SOURCE ==
(deck@steamdeck arac)$ stat -c 'Size: %s bytes%nPath: %n' "$ARAC_MOD/Patch-A.MPQ"
Size: 26685 bytes/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac/Patch-A.MPQPath: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac/Patch-A.MPQ
(deck@steamdeck arac)$ sha256sum "$ARAC_MOD/Patch-A.MPQ"
b0d920ea5a8a7c2d592328d8bc64c5d4aa43c06efe0a92318312165d3608d305  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac/Patch-A.MPQ
(deck@steamdeck arac)$ 
(deck@steamdeck arac)$ printf '\n== ARAC PATCH CONTENT DIRECTORY ==\n'

== ARAC PATCH CONTENT DIRECTORY ==
(deck@steamdeck arac)$ find "$ARAC_MOD/patch-contents" -type f \
>   -printf '%10s bytes  %P\n' 2>/dev/null | sort
       221 bytes  DBFilesContent/CharBaseInfo.dbc
     65733 bytes  DBFilesContent/CharStartOutfit.dbc
      7733 bytes  DBFilesContent/SkillRaceClassInfo.dbc
(deck@steamdeck arac)$ 
(deck@steamdeck arac)$ printf '\n== CLIENT STORAGE AVAILABILITY ==\n'

== CLIENT STORAGE AVAILABILITY ==
(deck@steamdeck arac)$ du -sh "$CLIENTS"/* 2>/dev/null | sort
17G     /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/worgoblin
(deck@steamdeck arac)$ df -h "$CLIENTS" | tail -n 1
/dev/sda1       469G  112G  334G  26% /run/media/deck/blAIne-476GB-SAM
(deck@steamdeck arac)$

## Assistant

Run this read-only search for clean client candidates:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"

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


---

**Paste the complete output below this spacer.**

## User

== WOW CLIENT CANDIDATES ==
   7704216 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/worgoblin
   7704216 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw

== CANDIDATE CLIENT DETAILS ==

============================================================
CLIENT: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/worgoblin
============================================================
Wow.exe: 7704216 bytes

Realmlist files:
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/worgoblin/Data/enUS/realmlist.wtf
set realmlist 127.0.0.1

Patch files and directories:
d        4096 bytes  patch-Z.MPQ
f  1401729059 bytes  patch-2.MPQ
f   605089137 bytes  patch-3.MPQ
f     9124021 bytes  Patch-F.MPQ

Client size:
17G     /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/worgoblin

============================================================
CLIENT: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw
============================================================
Wow.exe: 7704216 bytes

Realmlist files:
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Data/enUS/realmlist.wtf
set realmlist 127.0.0.1

Patch files and directories:
f  1401729059 bytes  patch-2.MPQ
f   605089137 bytes  patch-3.MPQ
f     9124021 bytes  Patch-F.MPQ

Client size:
17G     /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw
(deck@steamdeck

## Assistant

Create the dedicated ARAC client from the clean imported client and install the client patch with the verified load-order filename:

```bash
set -Eeuo pipefail

ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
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


---

**Paste the complete output below this spacer.**

## User

sorry what exactly is this doing?

## Assistant

It creates a **separate ARAC game client** so ARAC does not interfere with the working Worgoblin client.

Specifically, it would:

1. Copy the clean 17 GB ChromieCraft client from:

   `/private/intake/20260716/client/imported-chromiecraft-20260716/raw`

   into:

   `/private/clients/arac`

2. Exclude disposable folders such as `Cache`, `Errors`, `Logs`, and `Screenshots`.

3. Copy ARAC’s `Patch-A.MPQ` into the new client as:

   `/private/clients/arac/Data/patch-Z.MPQ`

   It is renamed to `patch-Z.MPQ` so it loads after the existing `Patch-F.MPQ`, using the same load-order lesson that fixed Worgoblin.

4. Set the ARAC client’s realmlist to:

   `127.0.0.1`

5. Verify that:
   - `Wow.exe` exists.
   - The copied ARAC patch exactly matches the upstream patch.
   - The client patch files are present.
   - The new client directory has a valid size.

It does **not** modify:

- The working Worgoblin client.
- The clean intake client.
- Any server database.
- Any server configuration.
- The Steam shortcut.

The main consequence is that it creates another full client copy, approximately **17 GB**. Since you have about **334 GB free**, storage is not a problem. Nothing from that command has changed yet unless you already ran it.

## User

right right, so basically the real difficulty where we need codex is to then find out where all of these function, figure out how to get them to work together, and build it out after

## Assistant

Exactly.

What we are doing now is the relatively straightforward part: make each realm function **independently** with its own known-good server data and dedicated client.

The harder engineering phase comes afterward:

- Determine exactly what each modification changes:
  - Server source code
  - World/character/auth database tables
  - DBC files
  - Client MPQ contents
  - Lua/interface files
  - Configuration and startup behavior
- Identify collisions between Worgoblin, ARAC, Faction Free, Ultimate, AHBot, and future modules.
- Determine which modifications can coexist in one client and which require realm-specific activation.
- Resolve MPQ load order and overlapping files rather than simply stacking patches.
- Build a reproducible client composition process instead of manually copying files.
- Create capability metadata describing what each realm supports.
- Build the launcher/control plane so it selects the correct client profile, patch set, server, and character compatibility rules.
- Add automated validation so one realm’s modifications cannot silently break another.

That is where Codex becomes particularly useful: repository-wide code search, tracing race/class validation through the core, comparing SQL and DBC changes, finding conflicting patches, and building the scripts and control-plane software around them.

The correct sequence is:

1. Finish ARAC as a verified standalone realm.
2. Finish Ultimate as a verified standalone realm.
3. Preserve known-good snapshots for every realm.
4. Perform a full cross-realm modification audit.
5. Design the unified client/launcher architecture.
6. Implement and test the integration systematically.

So yes: **we are currently establishing the functional components. The major Codex-assisted task is understanding their internals and engineering them into one coherent multi-realm system afterward.**

## User

== Validate sources ==
Clean client: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw
ARAC patch:   /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac/Patch-A.MPQ
b0d920ea5a8a7c2d592328d8bc64c5d4aa43c06efe0a92318312165d3608d305  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac/Patch-A.MPQ

== Create dedicated ARAC client ==
 17,866,388,137  99%  177.29MB/s    0:01:36 (xfr#470, to-chk=0/544)  

== Install ARAC client patch ==

== Enforce local realmlist ==

== Verify ARAC client ==
ARAC patch installation: VERIFIED
Wow.exe:     7704216 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/arac/Wow.exe
ARAC patch:  26685 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/arac/Data/patch-Z.MPQ
b0d920ea5a8a7c2d592328d8bc64c5d4aa43c06efe0a92318312165d3608d305  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/arac/Data/patch-Z.MPQ

Realmlist:
set realmlist 127.0.0.1

Client patch order:
f  1401729059 bytes  patch-2.MPQ
f       26685 bytes  patch-Z.MPQ
f   605089137 bytes  patch-3.MPQ
f     9124021 bytes  Patch-F.MPQ

Client size:
17G     /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/arac

== ARAC CLIENT PREPARATION COMPLETE ==
Client executable: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/arac/Wow.exe

Press Enter to return to the prompt: 
(deck@steamdeck ara

## Assistant

The client copy completed correctly:

- Dedicated ARAC client created.
- ARAC patch verified at `Data/patch-Z.MPQ`.
- Realmlist points to `127.0.0.1`.
- Worgoblin and the clean intake client were not modified.

Now start only the ARAC database and worldserver. This intentionally **does not run** `db-import` or `client-data-init`, so the installed SQL and ARAC DBC files remain intact.

```bash id="y6m4cw"
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
COMPOSE_DIR="$ROOT/linux/containers/arac"
DOCKER="/home/deck/bin/docker"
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


---

**Paste the complete output below this spacer.**

## User

== Start ARAC database ==
[+] up 1/1
 ✔ Container blaine-ac-arac-database Started                            0.2s

== Wait for database health ==
Attempt 1: starting
Attempt 2: starting
Attempt 3: starting
Attempt 4: healthy

== Start ARAC worldserver without initializer dependencies ==
[+] up 1/1
 ✔ Container blaine-ac-arac-worldserver Started                         0.4s

== Allow worldserver initialization ==

== ARAC container status ==
blaine-ac-arac-worldserver      Up 1 second     blaine-ac-arac-worldserver:34a8bd6655c0
blaine-ac-arac-db-import        Exited (0) About an hour ago    blaine-ac-arac-db-import:34a8bd6655c0
blaine-ac-arac-database Up 26 seconds (healthy) mysql:8.4
blaine-ac-arac-client-data-init Exited (0) About an hour ago    blaine-ac-arac-client-data:34a8bd6655c0

== Port 8088 status ==
LISTEN 0      128                *:8088             *:*   

== Recent ARAC worldserver log ==
Loading Modules Configuration...
 
Using modules configuration:
> mod_ahbot.conf
 
Initializing Scripts...
> Loading C++ scripts
 
> Config: Found config value 'Updates.EnableDatabases' from environment variable 'AC_UPDATES_ENABLE_DATABASES'.
> AUTOUPDATER: Automatic database updates are disabled for all databases in the config! This is not recommended!
> Config: Found config value 'LoginDatabaseInfo' from environment variable 'AC_LOGIN_DATABASE_INFO'.
Opening DatabasePool 'acore_auth'. Asynchronous connections: 1, synchronous connections: 1.
Could not connect to MySQL database at blaine-ac-vanilla-wotlk-database: Unknown MySQL server host 'blaine-ac-vanilla-wotlk-database' (-2)
DatabasePool Login NOT opened. There were errors opening the MySQL connections. Check your log file for specific errors
touch: cannot touch '/azerothcore/env/dist/etc/.write-test': Permission denied
===== WARNING =====
The current user doesn't have write permissions for
the configuration dir (/azerothcore/env/dist/etc) or logs dir (/azerothcore/env/dist/logs).
It's likely that services will fail due to this.

This is usually caused by cloning the repository as root,
so the files are owned by root (uid 0).

To resolve this, you can set the ownership of the
configuration directory with the command on the host machine.
Note that if the files are owned as root, the ownership must
be changed as root (hence sudo).

$ sudo chown -R 1000:1000 /path/to/azerothcore/env/dist/etc /path/to/azerothcore/env/dist/logs

Alternatively, you can set the DOCKER_USER environment
variable (on the host machine) to "root", though this
isn't recommended.

$ DOCKER_USER=root docker-compose up -d
====================
cp: warning: behavior of -n is non-portable and may change in future; use --update=none instead
cp: warning: behavior of -n is non-portable and may change in future; use --update=none instead
Starting worldserver...
AzerothCore rev. 34a8bd6655c0+ 2026-07-15 00:13:13 -0300 (HEAD branch) (Unix, RelWithDebInfo, Static) (worldserver-daemon)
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

> Using configuration file       /azerothcore/env/dist/etc/worldserver.conf
> Using SSL version:             OpenSSL 3.0.13 30 Jan 2024 (library: OpenSSL 3.0.13 30 Jan 2024)
> Using Boost version:           1.83.0
 
Can't set process priority class, error: Permission denied
 
Loading Modules Configuration...
 
Using modules configuration:
> mod_ahbot.conf
 
Initializing Scripts...
> Loading C++ scripts
 
> Config: Found config value 'Updates.EnableDatabases' from environment variable 'AC_UPDATES_ENABLE_DATABASES'.
> AUTOUPDATER: Automatic database updates are disabled for all databases in the config! This is not recommended!
> Config: Found config value 'LoginDatabaseInfo' from environment variable 'AC_LOGIN_DATABASE_INFO'.
Opening DatabasePool 'acore_auth'. Asynchronous connections: 1, synchronous connections: 1.
Could not connect to MySQL database at blaine-ac-vanilla-wotlk-database: Unknown MySQL server host 'blaine-ac-vanilla-wotlk-database' (-2)
DatabasePool Login NOT opened. There were errors opening the MySQL connections. Check your log file for specific errors
touch: cannot touch '/azerothcore/env/dist/etc/.write-test': Permission denied
===== WARNING =====
The current user doesn't have write permissions for
the configuration dir (/azerothcore/env/dist/etc) or logs dir (/azerothcore/env/dist/logs).
It's likely that services will fail due to this.

This is usually caused by cloning the repository as root,
so the files are owned by root (uid 0).

To resolve this, you can set the ownership of the
configuration directory with the command on the host machine.
Note that if the files are owned as root, the ownership must
be changed as root (hence sudo).

$ sudo chown -R 1000:1000 /path/to/azerothcore/env/dist/etc /path/to/azerothcore/env/dist/logs

Alternatively, you can set the DOCKER_USER environment
variable (on the host machine) to "root", though this
isn't recommended.

$ DOCKER_USER=root docker-compose up -d
====================
cp: warning: behavior of -n is non-portable and may change in future; use --update=none instead
cp: warning: behavior of -n is non-portable and may change in future; use --update=none instead
Starting worldserver...
AzerothCore rev. 34a8bd6655c0+ 2026-07-15 00:13:13 -0300 (HEAD branch) (Unix, RelWithDebInfo, Static) (worldserver-daemon)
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

> Using configuration file       /azerothcore/env/dist/etc/worldserver.conf
> Using SSL version:             OpenSSL 3.0.13 30 Jan 2024 (library: OpenSSL 3.0.13 30 Jan 2024)
> Using Boost version:           1.83.0
 
Can't set process priority class, error: Permission denied
 
Loading Modules Configuration...
 
Using modules configuration:
> mod_ahbot.conf
 
Initializing Scripts...
> Loading C++ scripts
 
> Config: Found config value 'Updates.EnableDatabases' from environment variable 'AC_UPDATES_ENABLE_DATABASES'.
> AUTOUPDATER: Automatic database updates are disabled for all databases in the config! This is not recommended!
> Config: Found config value 'LoginDatabaseInfo' from environment variable 'AC_LOGIN_DATABASE_INFO'.
Opening DatabasePool 'acore_auth'. Asynchronous connections: 1, synchronous connections: 1.

Press Enter to return to the prompt: 
(deck@steamdeck arac)$

## Assistant

The ARAC worldserver did **not** complete startup. It is restarting because it cannot resolve the shared authentication database hostname:

`blaine-ac-vanilla-wotlk-database`

The open `8088` port is only Docker’s published port; it does not prove the worldserver is operational. The permissions warning is secondary. First, stop the restart loop and inspect the shared-auth network and Vanilla database state.

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
DOCKER="/home/deck/bin/docker"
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


---

**Paste the complete output below this spacer.**

## User

== Stop ARAC worldserver restart loop ==
[+] stop 1/1
 ✔ Container blaine-ac-arac-worldserver Stopped                         0.0s

== Relevant container status ==
blaine-ac-arac-worldserver      Exited (1) 10 seconds ago       blaine-ac-arac-host-access,blaine-ac-arac-network,blaine-ac-vanilla-wotlk-network
blaine-ac-arac-database Up About a minute (healthy)     blaine-ac-arac-network
blaine-ac-vanilla-wotlk-worldserver     Exited (0) 26 minutes ago       blaine-ac-vanilla-wotlk-host-access,blaine-ac-vanilla-wotlk-network
blaine-ac-vanilla-wotlk-authserver      Exited (0) 26 minutes ago       blaine-ac-vanilla-wotlk-host-access,blaine-ac-vanilla-wotlk-network
blaine-ac-vanilla-wotlk-database        Exited (0) 26 minutes ago       blaine-ac-vanilla-wotlk-network

== ARAC worldserver network attachments ==
blaine-ac-arac-host-access
blaine-ac-arac-network
blaine-ac-vanilla-wotlk-network


== Vanilla database network attachments ==
blaine-ac-vanilla-wotlk-network


== Shared-auth network members ==

Shared-auth network not found under expected name.

== ARAC worldserver restart configuration ==
Restart policy: unless-stopped | Restart count: 10
(deck@steamdeck arac)$

## Assistant

The network configuration is correct. ARAC is already attached to `blaine-ac-vanilla-wotlk-network`, but the shared Vanilla database and authserver were stopped. That is why the hostname could not resolve.

Start only the shared authentication infrastructure, then restart ARAC:

```bash id="6h6dmb"
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
DOCKER="/home/deck/bin/docker"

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


---

**Paste the complete output below this spacer.**

## User

I'm glad I got the hardest ones out of the way. this has been a painless experience for this one

## Assistant

Exactly. Worgoblin exposed the difficult infrastructure issues—client isolation, MPQ load order, shared authentication networking, realm ports, and Docker startup behavior. ARAC could reuse those established patterns.

ARAC itself is comparatively simple because it is primarily:

- One world-database SQL installation
- Three server DBC replacements
- One matching client patch
- No custom C++ module or core rebuild

The remaining work is just to start the shared auth infrastructure, confirm ARAC reaches full worldserver initialization, then test login and verify that the expanded race/class combinations can actually be created and entered into the world.

## Assistant

ARAC is now **server-operational**:

- Shared Vanilla database is healthy.
- Authserver is listening on port `3724`.
- ARAC is registered at `127.0.0.1:8088`.
- ARAC worldserver reached `WORLD: World Initialized`.
- The server reported `ready`.
- AHBot initialized afterward. fileciteturn3file0

The only remaining step before calling ARAC fully verified is the in-game test.

### Client test

Add this executable to Steam as a non-Steam game:

`/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/arac/Wow.exe`

Set its **Start In** directory to:

`/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/arac/`

Use the same Proton compatibility version as the working Worgoblin shortcut.

Then:

1. Launch the dedicated ARAC client.
2. Log in with the existing account.
3. Select the **ARAC** realm.
4. Create a normally invalid WotLK combination, such as **Human Druid**.
5. Confirm the character appears in the list.
6. Enter the world.
7. Confirm the starting outfit, action bar, spells, and starting location load normally.

A stronger secondary test is **Human Shaman**, because that also exercises the added nonstandard totem configuration.

Do not launch `client-data-init` again; it could replace the installed ARAC server DBC files.

## User

wtf are you talking about. here comes the pain. I thought this was supposed to share my launcher?

## Assistant

Yes. It is supposed to use the **same launcher**.

The separate ARAC client directory is only the launcher’s backend client profile. You should **not** create another Steam shortcut. My instruction to do that was wrong.

The intended structure is:

- One launcher/control panel
- One shared login/auth system
- Realm selection in the launcher
- Launcher starts the matching client profile:
  - Worgoblin → `private/clients/worgoblin/Wow.exe`
  - ARAC → `private/clients/arac/Wow.exe`

We now need to add ARAC to the existing launcher configuration rather than bypassing it.

Run this read-only audit so I can identify exactly where the current Worgoblin launch entry is defined:

```bash id="launcher-audit"
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"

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


---

**Paste the complete output below this spacer.**

## User

== CONTROL PLANE FILES ==

== CURRENT CLIENT AND REALM REFERENCES ==

== DESKTOP AND APPLICATION LAUNCHERS ==

--- /home/deck/Desktop/blAIne Realm Control.desktop ---
[Desktop Entry]
Type=Application
Name=blAIne Realm Control
Comment=Manage all five local AzerothCore realms
Exec=konsole --hold -e /home/deck/.local/bin/blaine-realm-control
Icon=utilities-terminal
Terminal=false
Categories=Game;Utility;
StartupNotify=true
(deck@steamdeck ~)$

## Assistant

You were right. The launcher is not inside the project tree; it is the installed script:

`/home/deck/.local/bin/blaine-realm-control`

My previous audit searched the wrong location.

Read the actual launcher and any files it invokes:

```bash
printf '\n== INSTALLED REALM CONTROL SCRIPT ==\n'
stat -c '%A  %U:%G  %s bytes  %n' \
  /home/deck/.local/bin/blaine-realm-control

sed -n '1,320p' \
  /home/deck/.local/bin/blaine-realm-control

printf '\n== REFERENCED LOCAL FILES AND COMMANDS ==\n'
grep -nE \
  '/home/deck|/run/media|Wow\.exe|Steam|steam|client|launch|realm|exec|source|bash|python' \
  /home/deck/.local/bin/blaine-realm-control
```


---

**Paste the complete output below this spacer.**

## User

== REFERENCED LOCAL FILES AND COMMANDS ==
1:#!/usr/bin/env bash
5:ROOT="${BLAINE_AZEROTHCORE_ROOT:-/run/media/deck/blAIne-476GB-SAM/Azerothcore}"
6:DOCKER="${BLAINE_DOCKER_BIN:-/home/deck/bin/docker}"
44:realm_dir() { printf '%s/linux/containers/%s' "$ROOT" "$1"; }
58:  (cd "$(realm_dir "$slug")" && "$DOCKER" compose -f compose.yaml "$@")
99:    [[ -f "$(realm_dir "$slug")/compose.yaml" ]] || {
189:start_realm() {
191:  valid_slug "$slug" || { fail "Unknown realm slug: $slug"; return 1; }
214:stop_realm() {
216:  valid_slug "$slug" || { fail "Unknown realm slug: $slug"; return 1; }
224:      printf 'Shared Vanilla services remain online because another realm is running.\n'
236:restart_realm() {
237:  stop_realm "$1" || return 1
238:  start_realm "$1"
248:  printf 'All five realms are online.\n'
254:  printf 'Stopping all five realms...\n'
265:  printf 'All five realms and shared services are stopped.\n'
298:  valid_slug "$slug" || { fail "Unknown realm slug: $slug"; return 1; }
316:select_realm() {
331:    *) printf 'Invalid realm selection.\n'; return 1 ;;
337:  select_realm || return 1
353:    printf 'blAIne Realm Control\nFive-realm AzerothCore manager — v%s\n' "$VERSION"
358:    printf '  1) Start all five realms\n'
359:    printf '  2) Stop all five realms\n'
360:    printf '  3) Start one realm\n'
361:    printf '  4) Stop one realm\n'
362:    printf '  5) Restart one realm\n'
373:      3) select_realm && start_realm "$SELECTED_REALM"; pause ;;
374:      4) select_realm && stop_realm "$SELECTED_REALM"; pause ;;
375:      5) select_realm && restart_realm "$SELECTED_REALM"; pause ;;
387:  blaine-realm-control
388:  blaine-realm-control --status
389:  blaine-realm-control --start-all
390:  blaine-realm-control --stop-all
391:  blaine-realm-control --start <realm-slug>
392:  blaine-realm-control --stop <realm-slug>
393:  blaine-realm-control --restart <realm-slug>
394:  blaine-realm-control --logs <realm-slug> [worldserver|database|authserver]
395:  blaine-realm-control --version
413:    start_realm "$2"
417:    stop_realm "$2"
421:    restart_realm "$2"
(deck@steamdeck ~)$

## Assistant

The output confirms the problem: **`blAIne Realm Control` is currently only a server manager. It does not launch WoW at all.**

You presently have:

- One desktop entry that opens `blaine-realm-control`.
- That script starts/stops Docker realms.
- A separate Steam shortcut that directly launches the Worgoblin `Wow.exe`.
- No unified client-launch selection has been implemented yet.

So ARAC was not supposed to get another permanent Steam shortcut. The dedicated ARAC client directory is still correct—it gives the future launcher a clean ARAC profile—but the existing launcher must now be extended to use it.

The intended launcher behavior should be:

- **Worgoblin**
  - Start Worgoblin server if necessary.
  - Launch `private/clients/worgoblin/Wow.exe`.

- **ARAC**
  - Start shared Vanilla database/authserver and ARAC worldserver.
  - Launch `private/clients/arac/Wow.exe`.

- Later, the same launcher handles Vanilla, Faction Free, and Ultimate.

The next change should add menu actions such as:

- `Launch Realm Client`
- `Start Realm and Launch Client`

This would keep **one visible launcher/control panel** while the separate client profiles remain hidden implementation details. The current ARAC work did not break that architecture; I incorrectly treated its backend client profile as something you should launch manually.

## User

ok. lets do it

## Assistant

Run this read-only command to capture the complete installed control script:

```bash
printf '\n== COMPLETE REALM CONTROL SCRIPT ==\n'
cat -n /home/deck/.local/bin/blaine-realm-control
```


---

**Paste the complete output below this spacer.**

## Assistant

The current script confirms two changes are required:

1. Add client launching to Realm Control.
2. Correct realm startup so ARAC and Worgoblin do **not** rerun their data initializers and overwrite installed modifications. fileciteturn4file0

Run this read-only Steam/Proton audit:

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


---

**Paste the complete output below this spacer.**

## Assistant

The current Realm Control script has no client-launch logic, and its existing `start_runtime` can invoke Compose dependencies—including client-data initialization. The patch below fixes both issues. fileciteturn4file0

It will:

- Back up version `3.0.0`.
- Upgrade Realm Control to `3.1.0`.
- Reuse Proton Experimental and the working WoW prefix.
- Add Worgoblin and ARAC client profiles.
- Add **Start realm and launch client**.
- Add **Launch client only**.
- Start realm databases explicitly.
- Start worldservers with `--no-deps`, protecting custom DBC files.
- Wait until the worldserver reports `ready` before launching WoW.
- Restore the backup automatically if the edited script fails syntax validation.

```bash id="realm-control-3-1"
set -Eeuo pipefail

SCRIPT="/home/deck/.local/bin/blaine-realm-control"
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
    'ROOT="${BLAINE_AZEROTHCORE_ROOT:-/run/media/deck/blAIne-476GB-SAM/Azerothcore}"\n'
    'DOCKER="${BLAINE_DOCKER_BIN:-/home/deck/bin/docker}"\n'
    '[[ -x "$DOCKER" ]] || DOCKER="docker"\n',
    'VERSION="3.1.0"\n'
    'ROOT="${BLAINE_AZEROTHCORE_ROOT:-/run/media/deck/blAIne-476GB-SAM/Azerothcore}"\n'
    'DOCKER="${BLAINE_DOCKER_BIN:-/home/deck/bin/docker}"\n'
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


---

**Paste the complete output below this spacer.**

## User

that crashes konsole

## Assistant

The command was too large to paste safely into Konsole. That was the wrong delivery method. We will split the launcher update into small, recoverable steps.

First, check whether anything changed before Konsole closed:

```bash
SCRIPT="/home/deck/.local/bin/blaine-realm-control"

printf '\n== CURRENT VERSION ==\n'
grep -n '^VERSION=' "$SCRIPT"

printf '\n== SHELL SYNTAX ==\n'
if bash -n "$SCRIPT"; then
  echo "VALID"
else
  echo "INVALID"
fi

printf '\n== RECENT BACKUPS ==\n'
find /home/deck/.local/bin \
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


---

**Paste the complete output below this spacer.**

## User

== CURRENT VERSION ==
4:VERSION="3.0.0"

== SHELL SYNTAX ==
VALID

== RECENT BACKUPS ==

== POSSIBLE NEW LAUNCHER CONTENT ==
No launcher changes detected.
(deck@steamdeck ~)$

## Assistant

The script is unchanged and valid. We’ll apply the launcher upgrade in small stages.

This first stage only creates a backup and adds the Steam/Proton and client-profile definitions. It does not alter the menu or startup behavior yet.

```bash id="realm-control-stage-1"
set -e

SCRIPT="/home/deck/.local/bin/blaine-realm-control"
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


---

**Paste the complete output below this spacer.**

## User

== Create stable backup ==
Created: /home/deck/.local/bin/blaine-realm-control.before-client-launch

== Add launcher configuration ==

== Validate stage 1 ==
Shell syntax: VALID
9:STEAM_ROOT="${BLAINE_STEAM_ROOT:-$HOME/.local/share/Steam}"
10:WOW_SHORTCUT_APPID="${BLAINE_WOW_APPID:-3143007011}"
11:PROTON="${BLAINE_PROTON_BIN:-$STEAM_ROOT/steamapps/common/Proton - Experimental/proton}"
12:PROTON_PREFIX="${BLAINE_PROTON_PREFIX:-$STEAM_ROOT/steamapps/compatdata/$WOW_SHORTCUT_APPID}"
39:  [wargoblin]="Worgoblin operational"
40:  [arac]="ARAC operational; in-game validation pending"
44:declare -A CLIENT_DIRS=(

== STAGE 1 COMPLETE ==
(deck@steamdeck ~)$

## Assistant

Stage 1 is installed correctly. Stage 2 will make realm startup safe for modified realms by starting the realm database explicitly and launching the worldserver with `--no-deps`. This prevents Compose from rerunning `client-data-init` and overwriting ARAC or Worgoblin files.

```bash
set -e

SCRIPT="/home/deck/.local/bin/blaine-realm-control"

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


---

**Paste the complete output below this spacer.**

## User

== Install safe realm startup ==
Safe startup logic installed.

== Validate stage 2 ==
Shell syntax: VALID

== Updated start_runtime function ==
start_runtime() {
  local slug="$1" world db
  world="$(world_container "$slug")"

  if [[ "$slug" != "vanilla-wotlk" ]]; then
    db="$(db_container "$slug")"
    printf 'Starting %s database...\n' "${NAMES[$slug]}"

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

  printf 'Starting %s worldserver...\n' "${NAMES[$slug]}"
  compose "$slug" up -d --no-build --no-deps worldserver || return 1

  wait_running "$world" 120 || {
    failure_logs "$world"
    fail "${NAMES[$slug]} worldserver did not remain running."
    return 1
  }
}

== STAGE 2 COMPLETE ==
(deck@steamdeck ~)$

## Assistant

Stage 2 is correct. Stage 3 adds client launching for **Worgoblin and ARAC only**, plus a temporary command-line test. It does not change the menu yet.

```bash id="realm-control-stage-3"
set -e

SCRIPT="/home/deck/.local/bin/blaine-realm-control"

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
        "/run/media/deck/blAIne-476GB-SAM/Azerothcore" ;;
      arac) printf '%s/private/clients/arac/Wow.exe' \
        "/run/media/deck/blAIne-476GB-SAM/Azerothcore" ;;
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


---

**Paste the complete output below this spacer.**

## User

== Add client profile helper and launch command ==

== Validate stage 3 ==
Shell syntax: VALID

== Client profiles detected ==
wargoblin: 7704216 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/worgoblin/Wow.exe
arac: 7704216 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/arac/Wow.exe

== New command installed ==
58:client_profile_dir() {
277:launch_client() {
484:  blaine-realm-control --launch <realm-slug>
514:  --launch)

== STAGE 3 COMPLETE ==
Do not test the client yet; paste this output first.
(deck@steamdeck ~)$

## Assistant

Stage 3 is correct. Stage 4 adds the launcher actions to the visible Realm Control menu, adds **Start and launch**, and updates the version to `3.1.0`.

```bash id="realm-control-stage-4"
set -e

SCRIPT="/home/deck/.local/bin/blaine-realm-control"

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


---

**Paste the complete output below this spacer.**

## User

== Add client actions to Realm Control menu ==

== Validate stage 4 ==
Shell syntax: VALID

== Installed version ==
blAIne Realm Control 3.1.0

== Launcher actions installed ==
332:start_and_launch() {
463:    printf '  8) Start one realm and launch its client\n'
464:    printf '  9) Launch one client only\n'
478:      8) select_realm && start_and_launch "$SELECTED_REALM"; pause ;;
497:  blaine-realm-control --start-and-launch <realm-slug>
531:  --start-and-launch)
533:    start_and_launch "$2"

== STAGE 4 COMPLETE ==
(deck@steamde

## Assistant

Realm Control **3.1.0** is installed. Now test the new launcher without changing server state:

```bash id="test-arac-launch"
CONTROL="/home/deck/.local/bin/blaine-realm-control"
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"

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


---

The ARAC client should open on screen. Paste the terminal output below this spacer, and state whether the game window opened.

## User

it freezes when I click on the screen, and is active and running when it's in the background

## Assistant

That behavior confirms the problem: **launching Proton directly was the wrong architecture**. It bypasses Steam’s normal focus, Steam Input, and window-management integration. The game continues rendering in the background but locks when it receives foreground input.

We should use the existing Steam shortcut as the single execution path. Realm Control will switch which client profile that shortcut points to, then ask Steam to launch app ID `3143007011`.

First, stop the directly launched ARAC client cleanly:

```bash id="stop-direct-arac-client"
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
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
  '/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/arac|Wow\.exe' \
  2>/dev/null || echo "No matching ARAC/WoW processes remain."

rm -f "$PID_FILE"

printf '\n== DIRECT CLIENT TEST STOPPED ==\n'
```


---

**Paste the complete output below this spacer. Do not use menu option 9 again until we replace it with Steam-based launching.**

## User

== Stop directly launched ARAC client ==
Recorded launcher process is already stopped.

== Remaining ARAC client processes ==
No matching ARAC/WoW processes remain.

== DIRECT CLIENT TEST STOPPED ==
(deck@steamdeck ~)$

## Assistant

This reorganizes the two client folders without copying 34 GB:

- Moves the real clients into `private/clients/profiles/`.
- Recreates `private/clients/worgoblin` as the active-client symlink.
- Initially points that symlink back to the Worgoblin profile, so the existing Steam shortcut continues working exactly as before.
- Does not launch anything or modify Steam configuration.

```bash id="client-profile-layout"
set -Eeuo pipefail

ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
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


---

**Paste the complete output below this spacer.**

## User

== Confirm no WoW client is running ==
No WoW client process is running.

== Validate current client directories ==
17G     /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/worgoblin
17G     /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/arac

== Create permanent client-profile storage ==

== Restore existing Steam shortcut path as active link ==

== Verify client-profile layout ==
drwxr-xr-x 7 deck deck 4096 Jul 20 15:57 /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/profiles/arac
drwxr-xr-x 7 deck deck 4096 Jul 20 00:08 /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/profiles/worgoblin
lrwxrwxrwx 1 deck deck   18 Jul 20 16:00 /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/worgoblin -> profiles/worgoblin

Active profile resolves to:
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/profiles/worgoblin

Active Wow.exe:
7704216 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/worgoblin/Wow.exe

Permanent profiles:
worgoblin: 7704216 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/profiles/worgoblin/Wow.exe
arac: 7704216 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/profiles/arac/Wow.exe

== CLIENT PROFILE LAYOUT COMPLETE ==
The existing Steam shortcut still points to:
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/worgoblin/Wow.exe

It currently resolves to the Worgoblin profile.
(deck@steamdeck ~)$

## Assistant

Stage 5 replaces the direct-Proton launcher with Steam-based profile switching. It does not launch the game yet.

```bash id="realm-control-stage-5"
set -e

SCRIPT="/home/deck/.local/bin/blaine-realm-control"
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
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/worgoblin

printf '\n== STAGE 5 COMPLETE ==\n'
```


---

**Paste the complete output below this spacer.**

## User

that crashed konsole

## Assistant

Do not rerun that command. It was still too large for Konsole.

Check whether Stage 5 changed anything:

```bash
SCRIPT="/home/deck/.local/bin/blaine-realm-control"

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
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/worgoblin

printf '\n== STAGE 5 BACKUP ==\n'
ls -l \
  /home/deck/.local/bin/blaine-realm-control.before-steam-profile-launch \
  2>/dev/null || echo "No Stage 5 backup exists."
```


---

**Paste the complete output below this spacer.**

## User

== CURRENT VERSION ==
4:VERSION="3.1.0"

== SHELL SYNTAX ==
VALID

== STEAM LAUNCH CODE ==
322:    nohup env       STEAM_COMPAT_CLIENT_INSTALL_PATH="$STEAM_ROOT"       STEAM_COMPAT_DATA_PATH="$PROTON_PREFIX"       STEAM_COMPAT_INSTALL_PATH="$client_dir"       STEAM_COMPAT_APP_ID="$WOW_SHORTCUT_APPID"       SteamAppId="$WOW_SHORTCUT_APPID"       SteamGameId="$WOW_SHORTCUT_APPID"       "$PROTON" run "$client_exe"       >>"$log_file" 2>&1 &

== CURRENT ACTIVE CLIENT ==
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/profiles/worgoblin

== STAGE 5 BACKUP ==
lrwxrwxrwx 1 deck deck 77 Jul 19 09:04 /home/deck/.local/bin/blaine-realm-control.before-steam-profile-launch -> /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/blaine-realm-control
(deck@steamdeck ~)$

## Assistant

Stage 5 made no changes. The existing direct-Proton launcher is still present.

There is a more important issue: the “backup” is only another symbolic link to the live script, so it is **not an independent rollback copy**. Fix that first.

```bash
SCRIPT="/home/deck/.local/bin/blaine-realm-control"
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


---

**Paste the complete output below this spacer. Do not use launcher options 8 or 9 yet.**

## User

== REALM CONTROL PATHS ==
Installed link: /home/deck/.local/bin/blaine-realm-control
Real script:    /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/blaine-realm-control

== CREATE REAL BACKUP ==
Backup: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/blaine-realm-control.backup-3.1.0-20260720-160520

== VERIFY BACKUP ==
Backup is an independent regular file.
Backup exactly matches the current script.
Backup shell syntax: VALID

== CURRENT SCRIPT STATE ==
4:VERSION="3.1.0"
322:    nohup env       STEAM_COMPAT_CLIENT_INSTALL_PATH="$STEAM_ROOT"       STEAM_COMPAT_DATA_PATH="$PROTON_PREFIX"       STEAM_COMPAT_INSTALL_PATH="$client_dir"       STEAM_COMPAT_APP_ID="$WOW_SHORTCUT_APPID"       SteamAppId="$WOW_SHORTCUT_APPID"       SteamGameId="$WOW_SHORTCUT_APPID"       "$PROTON" run "$client_exe"       >>"$log_file" 2>&1 &
(deck@steamdeck ~)

## Assistant

The real rollback copy is now valid. We’ll replace the launcher in two smaller stages.

This first stage only updates the profile path and version. It does not change launch behavior yet.

```bash
set -e

SCRIPT="/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/blaine-realm-control"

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


---

**Paste the complete output below this spacer.**

## User

== Update client profile path ==

== Validate script ==
Shell syntax: VALID

== Current version and profile helper ==
4:VERSION="3.1.1"
client_profile_dir() {
  local slug="$1" profile="${CLIENT_DIRS[$slug]:-}"
  [[ -n "$profile" ]] || return 1
  printf '%s/private/clients/profiles/%s' "$ROOT" "$profile"
}

== STAGE 5A COMPLETE ==
(deck@steamdeck ~)$

## Assistant

Run this read-only command:

```bash id="launch-function-audit"
SCRIPT="/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/blaine-realm-control"

printf '\n== CURRENT launch_client FUNCTION ==\n'
sed -n '/^launch_client()/,/^}/p' "$SCRIPT"
```


---

**Paste the complete output below this spacer.**

## User

== CURRENT launch_client FUNCTION ==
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

  printf 'Launching %s client...\n' "${NAMES[$slug]}"
  printf '  Client: %s\n' "$client_exe"
  printf '  Proton: %s\n' "$PROTON"

  (
    cd "$client_dir" || exit 1

    nohup env       STEAM_COMPAT_CLIENT_INSTALL_PATH="$STEAM_ROOT"       STEAM_COMPAT_DATA_PATH="$PROTON_PREFIX"       STEAM_COMPAT_INSTALL_PATH="$client_dir"       STEAM_COMPAT_APP_ID="$WOW_SHORTCUT_APPID"       SteamAppId="$WOW_SHORTCUT_APPID"       SteamGameId="$WOW_SHORTCUT_APPID"       "$PROTON" run "$client_exe"       >>"$log_file" 2>&1 &

    printf '%s\n' "$!" > "$pid_file"
  )

  printf '%s client launch requested.\n' "${NAMES[$slug]}"
  printf 'Client log: %s\n' "$log_file"
}
(deck@steamdeck ~)$

## Assistant

The current function is isolated. Replace only that function with Steam-based profile switching:

```bash id="realm-control-stage-5b"
set -e

SCRIPT="/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/blaine-realm-control"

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
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/worgoblin

printf '\n== STAGE 5B COMPLETE ==\n'
```


---

**Paste the complete output below this spacer. Do not launch the client yet.**

## User

crashes my konsole

## Assistant

The Konsole crashes are caused by pasting large multi-line scripts. Use this downloadable patch instead:

[Download the Steam-launch patch](sandbox:/mnt/data/patch_blaine_realm_control_steam_launch.sh)

After it is downloaded, run this single short command:

```bash
bash "$HOME/Downloads/patch_blaine_realm_control_steam_launch.sh"
```


---

**Paste the complete output below this spacer. Do not launch WoW yet.**

## User

== Validate current Realm Control ==
Script: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/blaine-realm-control
Backup: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/blaine-realm-control.before-steam-launch-20260720-160956
ERROR: launch_client function boundaries were not found.
(1)(deck@steamdeck ~)$

## Assistant

The first patch stopped before editing; Realm Control remains intact. Use the corrected patch:

[Download the corrected Steam-launch patch](sandbox:/mnt/data/patch_blaine_realm_control_steam_launch_v2.sh)

Then run:

```bash id="run-steam-launch-patch-v2"
bash "$HOME/Downloads/patch_blaine_realm_control_steam_launch_v2.sh"
```


---

**Paste the complete output below this spacer. Do not launch WoW yet.**

## User

== Validate current Realm Control ==
Script: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/blaine-realm-control
Backup: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/blaine-realm-control.before-steam-launch-v2-20260720-161127

== Installed Steam launch method ==
299:  active_target="profiles/$profile"
320:  if pgrep -x Wow.exe >/dev/null 2>&1; then
329:  mv -Tf "$switch_link" "$active"
343:  nohup "$steam_bin" "steam://rungameid/$WOW_SHORTCUT_APPID" \

== Current active profile ==
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/profiles/worgoblin

== STEAM PROFILE LAUNCH PATCH COMPLETE ==
Rollback backup: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/blaine-realm-control.before-steam-launch-v2-20260720-161127
(deck@steamdeck ~)$

## Assistant

The Steam-based launcher patch installed correctly. The active profile still points to Worgoblin, so nothing changed until a realm client is selected.

Test ARAC through Realm Control:

```bash
/home/deck/.local/bin/blaine-realm-control --launch arac
```


---

The launcher should switch the active client link to ARAC and open WoW through the existing Steam shortcut.

Report:

- Whether the WoW window opened.
- Whether clicking inside the window still freezes it.
- Any terminal output from the command.

## User

(deck@steamdeck ~)$ /home/deck/.local/bin/blaine-realm-control --launch arac
Active client profile: ARAC
  Profile: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/profiles/arac
Launching through the existing Steam shortcut...
Steam launch requested for ARAC.
Client log: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/arac/logs/client-launch.log
(deck@steamdeck ~)$ 



did nothing

## Assistant

The profile switch worked; Steam ignored the `steam://rungameid/...` request. Check the launch log and Steam state before changing the command:

```bash id="steam-launch-diagnostic"
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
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


---

Paste the complete output.

## User

== CLIENT LAUNCH LOG ==
ntsync: up and running.

== STEAM EXECUTABLE ==
/usr/bin/steam

== RUNNING STEAM PROCESSES ==
974 /usr/bin/earlyoom -P /usr/lib/holo-earlyoom/steamos-earlyoom-prehook -N /usr/lib/holo-earlyoom/holo-earlyoom-logger.sh -M 409600,307200 -S 409600,307200 -r 3600 -n --avoid (^|/)(init|systemd|Xorg|sshd)$
975 avahi-daemon: running [steamdeck.local]
1030 /usr/bin/python -m steamos_log_submitter.daemon
1042 /usr/lib/steamos-manager -r
2457 /usr/lib/steamos-manager
96502 bash /home/deck/.local/share/Steam/steam.sh -srt-logger-opened -steamdeck -pipewire
96527 /home/deck/.local/share/Steam/ubuntu12_32/steam-runtime/usr/libexec/steam-runtime-tools-0/srt-logger --sh-syntax --rotate=8388608 --log-directory /home/deck/.local/share/Steam/logs --filename console-linux.txt --log-fd=7 --journal-fd=5 --parse-level-prefix
96743 /home/deck/.local/share/Steam/ubuntu12_32/steam -srt-logger-opened -steamdeck -pipewire
96788 /home/deck/.local/share/Steam/steamrt64/pv-runtime/steam-runtime-steamrt/pressure-vessel/libexec/steam-runtime-tools-0/srt-bwrap --args 26 /usr/lib/pressure-vessel/from-host/libexec/steam-runtime-tools-0/pv-adverb --prefix=/usr/lib/pressure-vessel/from-host --generate-locales --fd 11 --regenerate-ld.so-cache /var/pressure-vessel/ldso --add-ld.so-path /usr/lib/pressure-vessel/overrides/lib/x86_64-linux-gnu --add-ld.so-path /usr/lib/pressure-vessel/overrides/lib/i386-linux-gnu --set-ld-library-path /usr/lib/pressure-vessel/overrides/lib/x86_64-linux-gnu/aliases:/usr/lib/pressure-vessel/overrides/lib/i386-linux-gnu/aliases --overrides-path /usr/lib/pressure-vessel/overrides --assign-fd=1=3 --assign-fd=2=4 -- /home/deck/.local/share/Steam/ubuntu12_64/steamwebhelper_sniper_wrap.sh -nocrashdialog -lang=en_US -cachedir=/home/deck/.local/share/Steam/config/htmlcache -steampid=96743 -buildid=1782861641 -steamid=0 -logdir=/home/deck/.local/share/Steam/logs -uimode=7 -startcount=0 -steamuniverse=Public -realm=Global -clientui=/home/deck/.local/share/Steam/clientui -steampath=/home/deck/.local/share/Steam/ubuntu12_32/steam -launcher=0 --valve-enable-accessibility --valve-enable-site-isolation --enable-smooth-scrolling --no-sandbox --password-store=basic --log-file=/home/deck/.local/share/Steam/logs/cef_log.txt --disable-quick-menu --disable-component-update --gaia-url=http://disabled.invalid --enable-features=PlatformHEVCDecoderSupport --disable-features=WinRetrieveSuggestionsOnlyOnDemand,SpareRendererForSitePerProcess,DcheckIsFatal,BlockPromptsIfIgnoredOften,WebUsbDeviceDetection,ValveFFmpegAllowLowDelayHEVC
96800 /home/deck/.local/share/Steam/ubuntu12_32/steam-runtime/usr/libexec/steam-runtime-tools-0/srt-logger --sh-syntax --rotate=8388608 --log-directory /home/deck/.steam/steam/logs --filename webhelper-linux.txt --log-fd=7 --journal-fd=5 --parse-level-prefix --journal-level=info
96910 steam-runtime-launcher-service --alongside-steam
97086 /usr/lib/pressure-vessel/from-host/libexec/steam-runtime-tools-0/pv-adverb --prefix=/usr/lib/pressure-vessel/from-host --generate-locales --fd 11 --regenerate-ld.so-cache /var/pressure-vessel/ldso --add-ld.so-path /usr/lib/pressure-vessel/overrides/lib/x86_64-linux-gnu --add-ld.so-path /usr/lib/pressure-vessel/overrides/lib/i386-linux-gnu --set-ld-library-path /usr/lib/pressure-vessel/overrides/lib/x86_64-linux-gnu/aliases:/usr/lib/pressure-vessel/overrides/lib/i386-linux-gnu/aliases --overrides-path /usr/lib/pressure-vessel/overrides --assign-fd=1=3 --assign-fd=2=4 -- /home/deck/.local/share/Steam/ubuntu12_64/steamwebhelper_sniper_wrap.sh -nocrashdialog -lang=en_US -cachedir=/home/deck/.local/share/Steam/config/htmlcache -steampid=96743 -buildid=1782861641 -steamid=0 -logdir=/home/deck/.local/share/Steam/logs -uimode=7 -startcount=0 -steamuniverse=Public -realm=Global -clientui=/home/deck/.local/share/Steam/clientui -steampath=/home/deck/.local/share/Steam/ubuntu12_32/steam -launcher=0 --valve-enable-accessibility --valve-enable-site-isolation --enable-smooth-scrolling --no-sandbox --password-store=basic --log-file=/home/deck/.local/share/Steam/logs/cef_log.txt --disable-quick-menu --disable-component-update --gaia-url=http://disabled.invalid --enable-features=PlatformHEVCDecoderSupport --disable-features=WinRetrieveSuggestionsOnlyOnDemand,SpareRendererForSitePerProcess,DcheckIsFatal,BlockPromptsIfIgnoredOften,WebUsbDeviceDetection,ValveFFmpegAllowLowDelayHEVC
97114 ./steamwebhelper -nocrashdialog -lang=en_US -cachedir=/home/deck/.local/share/Steam/config/htmlcache -steampid=96743 -buildid=1782861641 -steamid=0 -logdir=/home/deck/.local/share/Steam/logs -uimode=7 -startcount=0 -steamuniverse=Public -realm=Global -clientui=/home/deck/.local/share/Steam/clientui -steampath=/home/deck/.local/share/Steam/ubuntu12_32/steam -launcher=0 --valve-enable-accessibility --valve-enable-site-isolation --enable-smooth-scrolling --no-sandbox --password-store=basic --log-file=/home/deck/.local/share/Steam/logs/cef_log.txt --disable-quick-menu --disable-component-update --gaia-url=http://disabled.invalid --enable-features=PlatformHEVCDecoderSupport --disable-features=WinRetrieveSuggestionsOnlyOnDemand,SpareRendererForSitePerProcess,DcheckIsFatal,BlockPromptsIfIgnoredOften,WebUsbDeviceDetection,ValveFFmpegAllowLowDelayHEVC
97117 /home/deck/.local/share/Steam/ubuntu12_64/steamwebhelper --monitor-self-annotation=ptype=crashpad-handler --type=crashpad-handler --max-uploads=5 --max-db-size=20 --max-db-age=5 --database=/tmp/dumps --url=https://crash.steampowered.com/submit --annotation=lsb-release=Steam Runtime 3c (steamrt3c) --annotation=platform=linux64 --annotation=product=cefwebhelper --annotation=version=1782861641 --initial-client-fd=7 --shared-client-connection
97123 /home/deck/.local/share/Steam/ubuntu12_64/steamwebhelper --type=zygote --no-zygote-sandbox --no-sandbox --crashpad-handler-pid=97117 --enable-crash-reporter=, --change-stack-guard-on-fork=enable --enable-chrome-runtime --user-data-dir=/home/deck/.local/share/Steam/config/htmlcache --user-agent-product=Valve Steam Client --buildid=1782861641 --steamid=0
97124 /home/deck/.local/share/Steam/ubuntu12_64/steamwebhelper --type=zygote --no-sandbox --crashpad-handler-pid=97117 --enable-crash-reporter=, --change-stack-guard-on-fork=enable --enable-chrome-runtime --user-data-dir=/home/deck/.local/share/Steam/config/htmlcache --user-agent-product=Valve Steam Client --buildid=1782861641 --steamid=0
97145 /home/deck/.local/share/Steam/ubuntu12_64/steamwebhelper --type=zygote --no-zygote-sandbox --no-sandbox --crashpad-handler-pid=97117 --enable-crash-reporter=, --change-stack-guard-on-fork=enable --enable-chrome-runtime --user-data-dir=/home/deck/.local/share/Steam/config/htmlcache --user-agent-product=Valve Steam Client --buildid=1782861641 --steamid=0
97229 /proc/self/exe --type=utility --utility-sub-type=network.mojom.NetworkService --lang=en-US --service-sandbox-type=none --no-sandbox --crashpad-handler-pid=97117 --enable-crash-reporter=, --change-stack-guard-on-fork=enable --enable-chrome-runtime --user-data-dir=/home/deck/.local/share/Steam/config/htmlcache --user-agent-product=Valve Steam Client --buildid=1782861641 --steamid=0 --shared-files --field-trial-handle=3,i,15027853863354090465,4959983683668236511,262144 --enable-features=PlatformHEVCDecoderSupport --disable-features=BlockPromptsIfIgnoredOften,DcheckIsFatal,SpareRendererForSitePerProcess,ValveFFmpegAllowLowDelayHEVC,WebUsbDeviceDetection,WinRetrieveSuggestionsOnlyOnDemand --variations-seed-version --log-file=/home/deck/.local/share/Steam/logs/cef_log.txt
97238 /home/deck/.local/share/Steam/ubuntu12_64/steamwebhelper --type=zygote --no-sandbox --crashpad-handler-pid=97117 --enable-crash-reporter=, --change-stack-guard-on-fork=enable --enable-chrome-runtime --user-data-dir=/home/deck/.local/share/Steam/config/htmlcache --user-agent-product=Valve Steam Client --buildid=1782861641 --steamid=0
97287 /home/deck/.local/share/Steam/ubuntu12_64/steamwebhelper --type=zygote --no-sandbox --crashpad-handler-pid=97117 --enable-crash-reporter=, --change-stack-guard-on-fork=enable --enable-chrome-runtime --user-data-dir=/home/deck/.local/share/Steam/config/htmlcache --user-agent-product=Valve Steam Client --buildid=1782861641 --steamid=0
98265 /home/deck/.local/share/Steam/ubuntu12_64/steamwebhelper --type=zygote --no-sandbox --crashpad-handler-pid=97117 --enable-crash-reporter=, --change-stack-guard-on-fork=enable --enable-chrome-runtime --user-data-dir=/home/deck/.local/share/Steam/config/htmlcache --user-agent-product=Valve Steam Client --buildid=1782861641 --steamid=0

== ACTIVE CLIENT PROFILE ==
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/profiles/arac

== WOW PROCESS CHECK ==
No WoW/Proton processes found.
(deck@steamdeck ~)$

## Assistant

The launch URI used the wrong identifier. Non-Steam shortcuts require the **64-bit game ID**, not the 32-bit shortcut AppID. For AppID `3143007011`, the correct game ID is `13499112323377266688`. citeturn927381search0turn927381search6

Test the corrected ID directly:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
GAME_ID="13499112323377266688"

printf '\n== ACTIVE CLIENT ==\n'
readlink -f "$ROOT/private/clients/worgoblin"

printf '\n== LAUNCH THROUGH STEAM ==\n'
/usr/bin/steam "steam://rungameid/$GAME_ID"

sleep 8

printf '\n== WOW PROCESS CHECK ==\n'
pgrep -af 'Wow\.exe|proton' || echo "No WoW/Proton process started."
```


---

Paste the complete output and report whether the WoW window opens.

## User

yes that launched

## Assistant

That confirms the profile-switching architecture works through Steam. The remaining defect is only the identifier stored in Realm Control.

Apply the confirmed 64-bit Steam game ID:

```bash id="patch-steam-game-id"
set -e

SCRIPT="/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/blaine-realm-control"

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


---

**Paste the complete output. Leave the currently launched WoW client open only if it is responding normally.**

## User

== STEAM IDENTIFIERS ==
10:WOW_SHORTCUT_APPID="${BLAINE_WOW_APPID:-3143007011}"
11:WOW_SHORTCUT_GAMEID="${BLAINE_WOW_GAMEID:-13499112323377266688}"

== LAUNCH COMMAND ==
344:  nohup "$steam_bin" "steam://rungameid/$WOW_SHORTCUT_GAMEID" \

== PATCH COMPLETE ==
Shell syntax: VALID
(deck@steamdeck ~)$

## Assistant

The confirmed 64-bit Steam game ID is now installed, and the script is syntactically valid.

Close the currently running WoW client completely, then perform the final Realm Control launch test:

```bash id="final-arac-launch-test"
/home/deck/.local/bin/blaine-realm-control --launch arac
```

---

Confirm whether:

1. WoW opens.
2. Clicking or focusing the window works normally.
3. The ARAC client profile loads.

## User

yes that launched it, and it works

## Assistant

The shared launcher is now working correctly.

Confirmed state:

- Realm Control switches the active client profile by symlink.
- ARAC launches through the existing Steam shortcut.
- Steam focus and input behave normally.
- The correct non-Steam game ID is `13499112323377266688`.
- Direct Proton launching is no longer used.
- Realm Control `--launch arac` is verified operational.

This launcher issue is resolved.

## User

[Image attachment]

the launcher is broken again for wargoblin

## Assistant

Steam is launching the selected profile. The failure is now inside the **Worgoblin client’s login-screen code**: `GlueParent.lua` is calling `PlayGlueAmbience` with an invalid or missing sound identifier. That usually means the Worgoblin client patch set or extracted interface files no longer match the executable/client data.

Run this read-only audit:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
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

---

Paste the complete output. Do not delete the Worgoblin patch or copy ARAC files over it yet.

## User

================================================================
BEGIN WORGOBLIN CLIENT AUDIT
================================================================

== Active client profile ==
lrwxrwxrwx 1 deck deck 13 Jul 20 16:20 /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/worgoblin -> profiles/arac
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/profiles/arac

== worgoblin executable ==
7814f172e6162308905938623708b1c548715b1a59d53c6d430040a49be7736d  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/profiles/worgoblin/Wow.exe

== worgoblin client patches ==
1401729059 bytes  patch-2.MPQ
4004713057 bytes  patch.MPQ
 605089137 bytes  patch-3.MPQ
   9124021 bytes  Patch-F.MPQ

== worgoblin loose GlueXML files ==
No loose Interface/GlueXML/GlueParent.lua

== arac executable ==
aa63a5750d60ef16746c686b3d5e26876d98953eab08b1c026cd0faf78e88cb8  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/profiles/arac/Wow.exe

== arac client patches ==
1401729059 bytes  patch-2.MPQ
     26685 bytes  patch-Z.MPQ
4004713057 bytes  patch.MPQ
 605089137 bytes  patch-3.MPQ
   9124021 bytes  Patch-F.MPQ

== arac loose GlueXML files ==
No loose Interface/GlueXML/GlueParent.lua

================================================================
END WORGOBLIN CLIENT AUDIT
================================================================
(deck@steamdeck ~)$

## Assistant

The launcher itself is still switching profiles correctly. The Worgoblin client payload is broken.

The audit shows the key discrepancy:

- ARAC has its custom `patch-Z.MPQ`.
- Worgoblin has **no custom late-loading patch** at all.
- Its modified `Wow.exe` is present, but only the shared `Patch-F.MPQ` remains.
- The Lua error is therefore consistent with the Worgoblin executable loading incompatible or incomplete login-screen data.

Locate every preserved Worgoblin patch before restoring anything:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"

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


---

Paste the complete output. Do not rename or copy any MPQ yet.

## User

================================================================
BEGIN WORGOBLIN PATCH SEARCH
================================================================
2026-07-19 20:47:17.8091080320         26685 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac/Patch-A.MPQ
2026-07-20 15:27:24.1316170680         26685 bytes  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/profiles/arac/Data/patch-Z.MPQ

== Worgoblin profile Data directory ==
2026-03-01 07:56:05.7500000000    1810430636 bytes  common-2.MPQ
2026-03-01 07:56:35.0300000000    2881154862 bytes  common.MPQ
2026-03-01 07:57:05.4500000000    2553948549 bytes  lichking.MPQ
2026-03-01 07:57:11.5600000000     605089137 bytes  patch-3.MPQ
2026-03-01 07:57:52.5200000000    4004713057 bytes  patch.MPQ
2026-03-01 07:58:15.3900000000    1921219911 bytes  expansion.MPQ
2026-03-01 07:58:30.0600000000    1401729059 bytes  patch-2.MPQ
2026-07-19 00:54:36.6030980210       9124021 bytes  Patch-F.MPQ

================================================================
END WORGOBLIN PATCH SEARCH
================================================================
(deck@steamdeck ~)$

## Assistant

The Worgoblin client patch is missing from the entire AzerothCore root. The next step is to inspect the preserved Worgoblin source and intake for its client assets or an archive that contains them.

Run this read-only audit:

```bash id="worgoblin-source-client-audit"
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"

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

---

Paste the complete output.

## Assistant

I misread the previous audit: it listed only `-type f`, so it could not show Worgoblin’s unpacked `patch-Z.MPQ` **directory**. The preserved handoff confirms the client patch was installed as a directory, and the current source audit confirms the problematic `GlueParent.lua` exists inside that patch tree. fileciteturn8file0 fileciteturn8file1

The Lua error therefore indicates the patch is loading, but its ambience call is not safely handling the selected login-screen name.

Run this compact, read-only check:

```bash id="audit-worgoblin-glueparent"
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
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

---

Paste the complete output.

## User

================================================================
BEGIN WORGOBLIN GLUEPARENT AUDIT
================================================================

== Active launcher profile ==
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/profiles/arac

== Directory-based client patches ==
enUS
patch-Z.MPQ

== Patch directory ==
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/profiles/worgoblin/Data/patch-Z.MPQ
312M    /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/profiles/worgoblin/Data/patch-Z.MPQ

== GlueParent checksums ==
60b7431f9a10fd24846b29f41c232113f50fd7ab4c33871725a58d65961e7c09  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/profiles/worgoblin/Data/patch-Z.MPQ/Interface/GlueXML/GlueParent.lua
519ecc17eb4c95b64ba2d794e8699eb42ba9a7094410ab984f290e363e430d9e  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin/data/patch/Interface/GlueXML/GlueParent.lua
519ecc17eb4c95b64ba2d794e8699eb42ba9a7094410ab984f290e363e430d9e  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/GlueParent.lua.before-ambience-guard-20260720-144330

== Active GlueParent lines 376-398 ==
   376                                  end
   377                          end
   378                  end
   379          end
   380  end
   381
   382  -- Function to set the background model for character select and create screens
   383  function SetBackgroundModel(model, name)
   384      local nameupper = strupper(name);
   385      local path = "Interface\\Glues\\Models\\UI_"..name.."\\UI_"..name..".m2";
   386          if ( model == CharacterCreate ) then
   387                  SetCharCustomizeBackground(path);
   388          else
   389                  SetCharSelectBackground(path);
   390          end
   391          local ambience = GlueAmbienceTracks and GlueAmbienceTracks[nameupper];
   392          if ( ambience ) then
   393                  PlayGlueAmbience(ambience, 4.0);
   394          end
   395          SetLighting(model, nameupper)
   396  end
   397
   398  function SecondsToTime(seconds, noSeconds)

================================================================
END WORGOBLIN GLUEPARENT AUDIT
================================================================
(deck@steamdeck ~)$

## Assistant

The active Worgoblin `GlueParent.lua` already contains the guard we previously added at the final call. The remaining likely cause is one of the **three earlier unguarded `PlayGlueAmbience` calls** in the same file. The reported line number can differ from the on-disk line number once the client loads the script.

Run this read-only audit:

```bash id="audit-all-glue-ambience-calls"
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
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

---

Paste the complete output. This will tell us whether to guard all ambience calls or whether the launcher selected the wrong profile.

## Assistant

The launcher is switching profiles correctly. The Worgoblin **client patch is named incorrectly**.

Your audit shows:

- The module explicitly requires the unpacked folder to be named `patch-A.MPQ`.
- The installed Worgoblin folder is currently named `patch-Z.MPQ`.
- The error reports `GlueParent.lua:384`, which does not match the guarded file inside `patch-Z.MPQ`; that means WoW is loading the base GlueXML instead of the Worgoblin override. fileciteturn8file0

Rename it back to the module’s required name:

```bash id="restore-worgoblin-patch-name"
set -e

CLIENT="/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/profiles/worgoblin"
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


---

Paste the output. Do not launch it until this rename is verified.

## User

== Confirm WoW is closed ==

== Validate current patch ==
312M    /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/profiles/worgoblin/Data/patch-Z.MPQ
60b7431f9a10fd24846b29f41c232113f50fd7ab4c33871725a58d65961e7c09  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/profiles/worgoblin/Data/patch-Z.MPQ/Interface/GlueXML/GlueParent.lua

== Restore documented Worgoblin patch name ==

== Verify ==
drwxr-xr-x 11 deck deck 4096 Jul 19 20:47 /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/profiles/worgoblin/Data/patch-A.MPQ
60b7431f9a10fd24846b29f41c232113f50fd7ab4c33871725a58d65961e7c09  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/profiles/worgoblin/Data/patch-A.MPQ/Interface/GlueXML/GlueParent.lua

== WORGOBLIN PATCH RESTORED AS patch-A.MPQ ==
(deck@steamdeck ~)$

## Assistant

The rename is verified. Now test the Worgoblin profile through Realm Control:

```bash
/home/deck/.local/bin/blaine-realm-control --launch wargoblin
```

---

Report whether:

- The `GlueParent.lua` error is gone.
- The login screen loads normally.
- Goblin and Worgen appear on character creation.

## User

Active client profile: Wargoblin
  Profile: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/profiles/worgoblin
Launching through the existing Steam shortcut...
Steam launch requested for Wargoblin.
Client log: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/logs/client-launch.log
/home/deck/.local/bin/blaine-realm-control: line 344: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/logs/client-launch.log: Permission denied
(deck@steamdeck ~)$

## Assistant

The Steam launch did **not** execute. Shell redirection failed first because the Wargoblin log directory or existing log file is not writable by `deck`.

Run this audit:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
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

---

Paste the complete output.

## User

== WARGOBLIN LOG PERMISSIONS ==
drwxr-xr-x 7 deck   deck   4096 Jul 19 23:37 /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin
drwxr-xr-x 2 100999 100999 4096 Jul 20 16:23 /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/logs
ls: cannot access '/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/logs/client-launch.log': No such file or directory

== OWNERSHIP DETAILS ==
deck:deck  755  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin
UNKNOWN:UNKNOWN  755  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/logs
(deck@steamdeck ~)$

## Assistant

The failure is isolated: `logs/` is container-owned (`100999:100999`). Realm Control should not write client-launch logs into that server-managed directory.

Move client-launch logging to a separate host-owned `client-logs/` directory:

```bash
set -e

SCRIPT="/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/blaine-realm-control"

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

---

Paste the complete output.

## User

== Update client log directory ==

== Verify ==
303:  log_dir="$ROOT/linux/runtime/$slug/client-logs"

== CLIENT LOG PATH FIXED ==
Shell syntax: VALID
(deck@steamdeck ~)$

## Assistant

The logging path is now host-owned and writable. Retry the Worgoblin launch:

```bash
/home/deck/.local/bin/blaine-realm-control --launch wargoblin
```

---

Report whether the Lua error is gone and whether the Worgoblin login/character-creation screens load correctly.

## User

yes, that launched and shows the worgoblin characters again

## Assistant

Worgoblin is restored.

Confirmed fixes:

- The client patch is correctly named `Data/patch-A.MPQ`.
- Realm Control now writes client logs to `linux/runtime/wargoblin/client-logs`.
- Steam launches the Worgoblin profile correctly.
- The Worgoblin character options are visible again.

The Worgoblin launcher/client issue is resolved.
