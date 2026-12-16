# AzerothCore Handoff — historical reconciliation

- New Markdown `extracted_chats/Azerothcore/Azerothcore Handoff_6a5d97a6-8a80-83e8-87e6-3147e07e9385.md` blob `57d39b552b11556bccdcbb7331aa3a76f998c326`; raw blob `448662bd11c66791b1df8c6e889f8bdde52de394`.
- Original Markdown `exported_chats/Azerothcore Handoff_6a5d97a6-8a80-83e8-87e6-3147e07e9385.md` blob `25277943fbf2a126cb33a23676515a20534ff91b`; raw blob `89d9f4976c228f05465ea7880847f1dc9672715f` in original repo.
- 35/35 new and 50/50 old Markdown entries matched raw node text; raw nodes active/total 97/97 new, 95/95 old; 95 shared IDs. Older tool/progress details retained in source.
- 17 new / 17 old fenced blocks; 17 distinct new / 17 distinct old. 0 older-exclusive distinct fenced blocks; 0 blocks withheld conservatively from public derivative. Screenshot binaries not recovered; do not infer visual verification.

## Findings

User explicitly directed stop all five realms, one command block at a time, compact start/end output boundaries. Worgoblin upstream intake pin 818ab38c0b2d99f3c6faf634f21d1e8c6c9dee1a; ARAC pin 3f605e09c656eb3b620ef2d70c7ef61808c1cfb0; both preserved upstream with historical AGPL-3.0 identification. Worgoblin staged server-only module, corrected SQL folder; source and local header assessment. Compile blocked by system pressure while all five realms running: near-full swap, no build log/image; user shutdown accepted. Worgoblin no successful build/SQL/DBC/client installation yet; ARAC and Ultimate untouched. Collision of three DBC files across Worgoblin and ARAC means Ultimate cannot simply stack patches. Final narrative handoff preserved.

## Original repository comparison

Original multi-realm and module-version/integration governance require pinning and isolated baselines, respecting resource scheduling. Worgoblin staged module source/assets absent in original four inventory; historical source pins and provenance only, no proprietary client assets or third-party package replication.

## Final narrative handoff

Raw node `f4d4ec71-d0ee-404c-891a-469fec9ea989`. Historical handoff exact source includes executable-patch and private filesystem references; not republished verbatim. Preserved artifact headings:
- AZEROTHCORE HANDOFF — JULY 19, 2026
- Project root
- User authority and workflow rules
- Realm architecture
- Current operational state
- Resource-pressure finding
- Source repositories
- Vanilla
- Worgoblin realm source
- ARAC realm source
- Ultimate realm source
- Authoritative upstream intake
- Worgoblin
- ARAC — All Races All Classes
- Audit locations
- Worgoblin audit results
- Worgoblin server module currently staged
- Worgoblin source/API assessment
- Worgoblin SQL inventory
- Worgoblin Docker wiring
- Client and DBC collision findings
- CharBaseInfo.dbc
- CharStartOutfit.dbc
- SkillRaceClassInfo.dbc
- Shared client and addons
- Immediate next objective
- Critical current stopping point

## Recovered fenced artifacts, ordered

### new message 3, block 1

Raw node: `97d878dc-b605-4cec-8895-f21d07960bec`. Local paths withheld where present.

```bash
set -euo pipefail

ROOT='[local-project-path]'
CONTROL='[local-home-path]'
DOCKER='[local-home-path]'

WORGOBLIN_REALM="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin"
ARAC_REALM="$ROOT/repositories/derived/azerothcore-wotlk-arac"
ULTIMATE_REALM="$ROOT/repositories/derived/azerothcore-wotlk-ultimate"

INTAKE="$ROOT/private/intake/20260719/mods"

WORGOBLIN_INTAKE="$INTAKE/worgoblin"
ARAC_INTAKE="$INTAKE/arac"

WORGOBLIN_REPO="$WORGOBLIN_INTAKE/upstream/mod-worgoblin"
ARAC_REPO="$ARAC_INTAKE/upstream/mod-arac"

echo '============================================================'
echo 'READ-ONLY REALM CHECKPOINT'
echo '============================================================'

test -d "$ROOT"
test -x "$CONTROL"

echo
echo '== Realm Control status =='
"$CONTROL" --status

echo
echo '== Docker containers =='
if test -x "$DOCKER"; then
    "$DOCKER" ps -a \
        --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
else
    docker ps -a \
        --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
fi

for entry in \
    "Worgoblin:$WORGOBLIN_REALM" \
    "ARAC:$ARAC_REALM" \
    "Ultimate:$ULTIMATE_REALM"
do
    NAME="${entry%%:*}"
    REPO="${entry#*:}"

    echo
    echo "== $NAME source Git state =="

    test -d "$REPO/.git"

    git -C "$REPO" status --short --branch
    git -C "$REPO" rev-parse HEAD
    git -C "$REPO" remote -v
done

echo
echo '============================================================'
echo 'CREATE CONTROLLED MOD INTAKE'
echo '============================================================'

mkdir -p \
    "$WORGOBLIN_INTAKE/upstream" \
    "$WORGOBLIN_INTAKE/audit" \
    "$ARAC_INTAKE/upstream" \
    "$ARAC_INTAKE/audit"

if test -e "$WORGOBLIN_REPO"; then
    echo "ERROR: Worgoblin intake path already exists:"
    echo "  $WORGOBLIN_REPO"
    echo 'Nothing was overwritten.'
    exit 1
fi

if test -e "$ARAC_REPO"; then
    echo "ERROR: ARAC intake path already exists:"
    echo "  $ARAC_REPO"
    echo 'Nothing was overwritten.'
    exit 1
fi

echo
echo '== Download authoritative Worgoblin repository =='
git clone \
    --origin upstream \
    https://github.com/heyitsbench/mod-worgoblin.git \
    "$WORGOBLIN_REPO"

echo
echo '== Download authoritative ARAC repository =='
git clone \
    --origin upstream \
    https://github.com/heyitsbench/mod-arac.git \
    "$ARAC_REPO"

echo
echo '============================================================'
echo 'RECORD EXACT UPSTREAM METADATA'
echo '============================================================'

record_metadata() {
    local NAME="$1"
    local REPO="$2"
    local AUDIT_DIR="$3"

    {
        echo "Project: $NAME"
        echo "Captured UTC: $(date -u '+%Y-%m-%dT%H:%M:%SZ')"
        echo "Local path: $REPO"
        echo

        echo '== Remote =='
        git -C "$REPO" remote -v
        echo

        echo '== Current branch =='
        git -C "$REPO" branch --show-current
        echo

        echo '== Exact commit =='
        git -C "$REPO" rev-parse HEAD
        echo

        echo '== Commit details =='
        git -C "$REPO" show \
            -s \
            --format='commit=%H%ncommit_date=%cI%nauthor=%an <%ae>%nsubject=%s' \
            HEAD
        echo

        echo '== Available branches =='
        git -C "$REPO" branch -a
        echo

        echo '== Available tags =='
        git -C "$REPO" tag --list --sort=version:refname
        echo

        echo '== Submodules =='
        if test -f "$REPO/.gitmodules"; then
            cat "$REPO/.gitmodules"
            git -C "$REPO" submodule status
        else
            echo 'No .gitmodules file.'
        fi
        echo

        echo '== Repository status =='
        git -C "$REPO" status --short --branch
    } > "$AUDIT_DIR/SOURCE-METADATA.txt"

    find "$REPO" -type f \
        \( \
            -iname 'LICENSE*' -o \
            -iname 'COPYING*' -o \
            -iname 'README*' -o \
            -iname '*.sql' -o \
            -iname '*.conf' -o \
            -iname '*.conf.dist' -o \
            -iname '*.patch' -o \
            -iname '*.diff' -o \
            -iname '*.dbc' -o \
            -iname '*.mpq' -o \
            -iname '*.cpp' -o \
            -iname '*.h' -o \
            -iname '*.cmake' -o \
            -iname 'CMakeLists.txt' \
        \) \
        -printf '%P\n' \
        | sort \
        > "$AUDIT_DIR/RELEVANT-FILES.txt"

    find "$REPO" -type f -print0 \
        | sort -z \
        | xargs -0 sha256sum \
        > "$AUDIT_DIR/SHA256SUMS.txt"

    git -C "$REPO" bundle create \
        "$AUDIT_DIR/UPSTREAM.bundle" \
        --all
}

record_metadata \
    'Worgoblin' \
    "$WORGOBLIN_REPO" \
    "$WORGOBLIN_INTAKE/audit"

record_metadata \
    'ARAC — All Races All Classes' \
    "$ARAC_REPO" \
    "$ARAC_INTAKE/audit"

echo
echo '============================================================'
echo 'VERIFY DOWNLOADS'
echo '============================================================'

for repo in "$WORGOBLIN_REPO" "$ARAC_REPO"; do
    echo
    echo "Repository: $repo"
    echo "Branch:     $(git -C "$repo" branch --show-current)"
    echo "Commit:     $(git -C "$repo" rev-parse HEAD)"
    echo "Status:"
    git -C "$repo" status --short --branch
done

echo
echo 'Controlled intake completed.'
echo
echo "Worgoblin:"
echo "  $WORGOBLIN_REPO"
echo
echo "ARAC:"
echo "  $ARAC_REPO"
echo
echo 'No realm source, runtime, database, compose file, or client was modified.'
```

### new message 3, block 2

Raw node: `97d878dc-b605-4cec-8895-f21d07960bec`. Local paths withheld where present.

```text
[local-project-path]

[local-project-path]
```

### new message 5, block 1

Raw node: `39ca0b98-24a4-48e5-a686-b05588f7f629`. Local paths withheld where present.

```bash
set -euo pipefail

ROOT='[local-project-path]'

VANILLA_COMMIT='34a8bd6655c02448d3da6195dcd00647f634dde3'
WORGOBLIN_COMMIT='818ab38c0b2d99f3c6faf634f21d1e8c6c9dee1a'
ARAC_COMMIT='3f605e09c656eb3b620ef2d70c7ef61808c1cfb0'

WORGOBLIN_CORE="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin"
ARAC_CORE="$ROOT/repositories/derived/azerothcore-wotlk-arac"
ULTIMATE_CORE="$ROOT/repositories/derived/azerothcore-wotlk-ultimate"

WORGOBLIN_MOD="$ROOT/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin"
ARAC_MOD="$ROOT/private/intake/20260719/mods/arac/upstream/mod-arac"

AUDIT_ROOT="$ROOT/private/intake/20260719/mods/pre-install-audit"
WORGOBLIN_AUDIT="$AUDIT_ROOT/worgoblin"
ARAC_AUDIT="$AUDIT_ROOT/arac"
COLLISION_AUDIT="$AUDIT_ROOT/client-collision"

mkdir -p \
    "$WORGOBLIN_AUDIT" \
    "$ARAC_AUDIT" \
    "$COLLISION_AUDIT"

fail() {
    echo "ERROR: $*" >&2
    exit 1
}

verify_repository() {
    local name="$1"
    local repo="$2"
    local expected_commit="$3"

    test -d "$repo/.git" ||
        fail "$name is not a Git repository: $repo"

    local actual_commit
    actual_commit="$(git -C "$repo" rev-parse HEAD)"

    test "$actual_commit" = "$expected_commit" ||
        fail "$name commit mismatch: expected $expected_commit, found $actual_commit"

    test -z "$(git -C "$repo" status --porcelain)" ||
        fail "$name has uncommitted changes: $repo"

    echo "$name verified at $actual_commit"
}

echo '============================================================'
echo 'VERIFY IMMUTABLE INPUTS'
echo '============================================================'

verify_repository \
    'Worgoblin placeholder core' \
    "$WORGOBLIN_CORE" \
    "$VANILLA_COMMIT"

verify_repository \
    'ARAC placeholder core' \
    "$ARAC_CORE" \
    "$VANILLA_COMMIT"

verify_repository \
    'Ultimate placeholder core' \
    "$ULTIMATE_CORE" \
    "$VANILLA_COMMIT"

verify_repository \
    'Worgoblin upstream intake' \
    "$WORGOBLIN_MOD" \
    "$WORGOBLIN_COMMIT"

verify_repository \
    'ARAC upstream intake' \
    "$ARAC_MOD" \
    "$ARAC_COMMIT"

inventory_repository() {
    local name="$1"
    local repo="$2"
    local output="$3"

    echo
    echo "== Inventory: $name =="

    {
        echo "Project: $name"
        echo "Repository: $repo"
        echo "Captured UTC: $(date -u '+%Y-%m-%dT%H:%M:%SZ')"
        echo "Commit: $(git -C "$repo" rev-parse HEAD)"
        echo "Branch: $(git -C "$repo" branch --show-current)"
        echo
        echo 'Remotes:'
        git -C "$repo" remote -v
        echo
        echo 'Repository status:'
        git -C "$repo" status --short --branch
        echo
        echo 'Tracked file count:'
        git -C "$repo" ls-files | wc -l
        echo
        echo 'Working-tree size:'
        du -sh "$repo"
    } > "$output/OVERVIEW.txt"

    git -C "$repo" ls-files |
        sort > "$output/TRACKED-FILES.txt"

    git -C "$repo" log \
        --date=iso-strict \
        --format='%H%x09%aI%x09%an%x09%s' \
        --all > "$output/COMMIT-HISTORY.txt"

    git -C "$repo" branch -a \
        > "$output/BRANCHES.txt"

    git -C "$repo" tag --list --sort=version:refname \
        > "$output/TAGS.txt"

    (
        cd "$repo"

        git ls-files -z |
            xargs -0 -r stat \
                --printf='%s\t%n\n' |
            sort -nr
    ) > "$output/FILE-SIZES.txt"

    (
        cd "$repo"

        git ls-files -z |
            xargs -0 -r sha256sum
    ) > "$output/TRACKED-SHA256SUMS.txt"

    (
        cd "$repo"

        find . \
            -path './.git' -prune -o \
            -type f \
            \( \
                -iname 'README*' -o \
                -iname 'LICENSE*' -o \
                -iname 'COPYING*' -o \
                -iname '*.sql' -o \
                -iname '*.conf' -o \
                -iname '*.conf.dist' -o \
                -iname '*.cpp' -o \
                -iname '*.cc' -o \
                -iname '*.c' -o \
                -iname '*.h' -o \
                -iname '*.hpp' -o \
                -iname '*.cmake' -o \
                -iname 'CMakeLists.txt' -o \
                -iname '*.patch' -o \
                -iname '*.diff' -o \
                -iname '*.dbc' -o \
                -iname '*.mpq' -o \
                -iname '*.exe' -o \
                -iname '*.dll' \
            \) \
            -printf '%P\n' |
            sort
    ) > "$output/RELEVANT-FILES.txt"

    (
        cd "$repo"

        find . \
            -path './.git' -prune -o \
            -type f \
            \( \
                -iname '*.dbc' -o \
                -iname '*.mpq' -o \
                -iname '*.exe' -o \
                -iname '*.dll' -o \
                -iname '*.blp' -o \
                -iname '*.m2' -o \
                -iname '*.skin' -o \
                -iname '*.adt' -o \
                -iname '*.wdt' -o \
                -iname '*.wdl' \
            \) \
            -printf '%s\t%P\n' |
            sort -nr
    ) > "$output/CLIENT-AND-BINARY-ASSETS.txt"

    (
        cd "$repo"

        find . \
            -path './.git' -prune -o \
            -type f \
            -iname '*.sql' \
            -printf '%P\n' |
            sort
    ) > "$output/SQL-FILES.txt"

    (
        cd "$repo"

        find . \
            -path './.git' -prune -o \
            -type f \
            \( \
                -iname '*.conf' -o \
                -iname '*.conf.dist' \
            \) \
            -printf '%P\n' |
            sort
    ) > "$output/CONFIG-FILES.txt"

    (
        cd "$repo"

        find . \
            -path './.git' -prune -o \
            -type f \
            \( \
                -iname '*.cpp' -o \
                -iname '*.cc' -o \
                -iname '*.c' -o \
                -iname '*.h' -o \
                -iname '*.hpp' \
            \) \
            -printf '%P\n' |
            sort
    ) > "$output/SOURCE-FILES.txt"

    (
        cd "$repo"

        find . \
            -path './.git' -prune -o \
            -type f \
            \( \
                -iname 'CMakeLists.txt' -o \
                -iname '*.cmake' -o \
                -iname 'include.sh' \
            \) \
            -printf '%P\n' |
            sort
    ) > "$output/BUILD-INTEGRATION-FILES.txt"

    (
        cd "$repo"

        find . \
            -path './.git' -prune -o \
            -type f \
            -iname '*.sql' \
            -print0 |
            xargs -0 -r grep -hEi \
                '^[[:space:]]*(INSERT[[:space:]]+INTO|REPLACE[[:space:]]+INTO|UPDATE|DELETE[[:space:]]+FROM|ALTER[[:space:]]+TABLE|CREATE[[:space:]]+TABLE)[[:space:]]+`?[A-Za-z0-9_]+' |
            sed -E \
                's/^[[:space:]]*//;
                 s/[[:space:]]+/ /g;
                 s/`//g' |
            sort -u
    ) > "$output/SQL-OPERATIONS.txt"

    (
        cd "$repo"

        find . \
            -path './.git' -prune -o \
            -type f \
            \( \
                -iname '*.conf' -o \
                -iname '*.conf.dist' \
            \) \
            -print0 |
            xargs -0 -r grep -hE \
                '^[[:space:]]*[A-Za-z0-9_.-]+[[:space:]]*=' |
            sed -E \
                's/^[[:space:]]*//;
                 s/[[:space:]]*=.*$/=/' |
            sort -u
    ) > "$output/CONFIG-KEYS.txt"

    {
        for file in \
            "$repo"/README \
            "$repo"/README.md \
            "$repo"/README.txt
        do
            if test -f "$file"; then
                echo "============================================================"
                echo "FILE: ${file#"$repo"/}"
                echo "============================================================"
                cat "$file"
                echo
            fi
        done
    } > "$output/README-CONTENTS.txt"

    {
        for file in \
            "$repo"/LICENSE \
            "$repo"/LICENSE.md \
            "$repo"/LICENSE.txt \
            "$repo"/COPYING
        do
            if test -f "$file"; then
                echo "============================================================"
                echo "FILE: ${file#"$repo"/}"
                echo "SHA-256: $(sha256sum "$file" | awk '{print $1}')"
                echo "============================================================"
                cat "$file"
                echo
            fi
        done
    } > "$output/LICENSE-CONTENTS.txt"
}

inventory_repository \
    'Worgoblin' \
    "$WORGOBLIN_MOD" \
    "$WORGOBLIN_AUDIT"

inventory_repository \
    'ARAC — All Races All Classes' \
    "$ARAC_MOD" \
    "$ARAC_AUDIT"

echo
echo '============================================================'
echo 'WORGOBLIN SOURCE-API COMPATIBILITY PRECHECK'
echo '============================================================'

(
    cd "$WORGOBLIN_MOD"

    find src \
        -type f \
        \( \
            -iname '*.cpp' -o \
            -iname '*.cc' -o \
            -iname '*.h' -o \
            -iname '*.hpp' \
        \) \
        -print0 2>/dev/null |
        xargs -0 -r grep -hE \
            '^[[:space:]]*#[[:space:]]*include[[:space:]]*[<"][^">]+[">]' |
        sed -E \
            's/.*[<"]([^">]+)[">].*/\1/' |
        sort -u
) > "$WORGOBLIN_AUDIT/SOURCE-INCLUDES.txt"

sed 's|.*/||' \
    "$WORGOBLIN_AUDIT/SOURCE-INCLUDES.txt" |
    sort -u \
    > "$WORGOBLIN_AUDIT/SOURCE-INCLUDE-BASENAMES.txt"

find \
    "$WORGOBLIN_CORE/src" \
    "$WORGOBLIN_CORE/modules" \
    -type f \
    \( \
        -iname '*.h' -o \
        -iname '*.hpp' \
    \) \
    -printf '%f\n' 2>/dev/null |
    sort -u \
    > "$WORGOBLIN_AUDIT/CORE-HEADER-BASENAMES.txt"

comm -23 \
    "$WORGOBLIN_AUDIT/SOURCE-INCLUDE-BASENAMES.txt" \
    "$WORGOBLIN_AUDIT/CORE-HEADER-BASENAMES.txt" \
    > "$WORGOBLIN_AUDIT/INCLUDES-NOT-FOUND-BY-BASENAME.txt"

(
    cd "$WORGOBLIN_MOD"

    find src \
        -type f \
        \( \
            -iname '*.cpp' -o \
            -iname '*.cc' -o \
            -iname '*.h' -o \
            -iname '*.hpp' \
        \) \
        -print0 2>/dev/null |
        xargs -0 -r grep -hE \
            'class[[:space:]]+[A-Za-z0-9_]+[[:space:]]*:[[:space:]]*public[[:space:]]+[A-Za-z0-9_]+' |
        sed -E 's/^[[:space:]]*//' |
        sort -u
) > "$WORGOBLIN_AUDIT/SCRIPT-BASE-CLASSES.txt"

echo
echo '============================================================'
echo 'CLIENT ASSET COLLISION AUDIT'
echo '============================================================'

find "$WORGOBLIN_MOD" \
    -path "$WORGOBLIN_MOD/.git" -prune -o \
    -type f \
    -iname '*.dbc' \
    -printf '%f\n' |
    sort -u \
    > "$COLLISION_AUDIT/WORGOBLIN-DBC-BASENAMES.txt"

find "$ARAC_MOD" \
    -path "$ARAC_MOD/.git" -prune -o \
    -type f \
    -iname '*.dbc' \
    -printf '%f\n' |
    sort -u \
    > "$COLLISION_AUDIT/ARAC-DBC-BASENAMES.txt"

comm -12 \
    "$COLLISION_AUDIT/WORGOBLIN-DBC-BASENAMES.txt" \
    "$COLLISION_AUDIT/ARAC-DBC-BASENAMES.txt" \
    > "$COLLISION_AUDIT/COMMON-DBC-BASENAMES.txt"

(
    cd "$WORGOBLIN_MOD"

    find . \
        -path './.git' -prune -o \
        -type f \
        \( -iname '*.dbc' -o -iname '*.mpq' \) \
        -print0 |
        xargs -0 -r sha256sum
) > "$COLLISION_AUDIT/WORGOBLIN-CLIENT-ASSET-SHA256.txt"

(
    cd "$ARAC_MOD"

    find . \
        -path './.git' -prune -o \
        -type f \
        \( -iname '*.dbc' -o -iname '*.mpq' \) \
        -print0 |
        xargs -0 -r sha256sum
) > "$COLLISION_AUDIT/ARAC-CLIENT-ASSET-SHA256.txt"

find "$WORGOBLIN_MOD" \
    -path "$WORGOBLIN_MOD/.git" -prune -o \
    -type f \
    \( \
        -iname '*.mpq' -o \
        -iname '*.exe' -o \
        -iname '*.dll' \
    \) \
    -printf '%s\t%p\n' |
    sort -nr \
    > "$COLLISION_AUDIT/WORGOBLIN-PACKAGES-AND-EXECUTABLES.txt"

find "$ARAC_MOD" \
    -path "$ARAC_MOD/.git" -prune -o \
    -type f \
    \( \
        -iname '*.mpq' -o \
        -iname '*.exe' -o \
        -iname '*.dll' \
    \) \
    -printf '%s\t%p\n' |
    sort -nr \
    > "$COLLISION_AUDIT/ARAC-PACKAGES-AND-EXECUTABLES.txt"

echo
echo '============================================================'
echo 'AUDIT SUMMARY'
echo '============================================================'

printf '%-38s %s\n' \
    'Worgoblin tracked files:' \
    "$(wc -l < "$WORGOBLIN_AUDIT/TRACKED-FILES.txt")"

printf '%-38s %s\n' \
    'Worgoblin SQL files:' \
    "$(wc -l < "$WORGOBLIN_AUDIT/SQL-FILES.txt")"

printf '%-38s %s\n' \
    'Worgoblin source files:' \
    "$(wc -l < "$WORGOBLIN_AUDIT/SOURCE-FILES.txt")"

printf '%-38s %s\n' \
    'Worgoblin config files:' \
    "$(wc -l < "$WORGOBLIN_AUDIT/CONFIG-FILES.txt")"

printf '%-38s %s\n' \
    'ARAC tracked files:' \
    "$(wc -l < "$ARAC_AUDIT/TRACKED-FILES.txt")"

printf '%-38s %s\n' \
    'ARAC SQL files:' \
    "$(wc -l < "$ARAC_AUDIT/SQL-FILES.txt")"

printf '%-38s %s\n' \
    'ARAC source files:' \
    "$(wc -l < "$ARAC_AUDIT/SOURCE-FILES.txt")"

printf '%-38s %s\n' \
    'ARAC config files:' \
    "$(wc -l < "$ARAC_AUDIT/CONFIG-FILES.txt")"

printf '%-38s %s\n' \
    'Common DBC filenames:' \
    "$(wc -l < "$COLLISION_AUDIT/COMMON-DBC-BASENAMES.txt")"

printf '%-38s %s\n' \
    'Worgoblin include names unresolved:' \
    "$(wc -l < "$WORGOBLIN_AUDIT/INCLUDES-NOT-FOUND-BY-BASENAME.txt")"

echo
echo '== Common DBC filenames =='
if test -s "$COLLISION_AUDIT/COMMON-DBC-BASENAMES.txt"; then
    cat "$COLLISION_AUDIT/COMMON-DBC-BASENAMES.txt"
else
    echo 'None found.'
fi

echo
echo '== Worgoblin include names not found in Vanilla core =='
if test -s "$WORGOBLIN_AUDIT/INCLUDES-NOT-FOUND-BY-BASENAME.txt"; then
    cat "$WORGOBLIN_AUDIT/INCLUDES-NOT-FOUND-BY-BASENAME.txt"
else
    echo 'None found by basename.'
fi

echo
echo 'Audit reports:'
echo "  $AUDIT_ROOT"
echo
echo 'No realm, database, runtime, compose, build, or client files were modified.'
```

### new message 7, block 1

Raw node: `539dd319-2e11-4e4f-b802-8c3c2d67cde2`. Local paths withheld where present.

```bash
set -euo pipefail

ROOT='[local-project-path]'

WORG_CORE="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin"
WORG_COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
WORG_RUNTIME="$ROOT/linux/runtime/wargoblin"
WORG_DATABASE="$ROOT/linux/databases/wargoblin"
WORG_BUILD="$ROOT/linux/builds/wargoblin"

WORG_MOD="$ROOT/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin"
ARAC_MOD="$ROOT/private/intake/20260719/mods/arac/upstream/mod-arac"

REPORT_DIR="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-install-surface"
REPORT="$REPORT_DIR/INSTALL-SURFACE.txt"

mkdir -p "$REPORT_DIR"

exec > >(tee "$REPORT") 2>&1

fail() {
    echo "ERROR: $*" >&2
    exit 1
}

show_file() {
    local file="$1"

    echo
    echo "------------------------------------------------------------"
    echo "FILE: ${file#$ROOT/}"
    echo "SIZE: $(stat -c '%s bytes' "$file")"
    echo "SHA256: $(sha256sum "$file" | awk '{print $1}')"
    echo "------------------------------------------------------------"

    sed -n '1,240p' "$file"
}

echo '============================================================'
echo 'VERIFY INPUTS'
echo '============================================================'

test -d "$WORG_CORE/.git" ||
    fail "Missing Worgoblin placeholder source"

test -f "$WORG_COMPOSE" ||
    fail "Missing Worgoblin compose.yaml"

test -d "$WORG_MOD/.git" ||
    fail "Missing Worgoblin intake repository"

test -d "$ARAC_MOD/.git" ||
    fail "Missing ARAC intake repository"

test "$(git -C "$WORG_CORE" rev-parse HEAD)" = \
    '34a8bd6655c02448d3da6195dcd00647f634dde3' ||
    fail "Worgoblin placeholder core is no longer at the Vanilla pin"

test -z "$(git -C "$WORG_CORE" status --porcelain)" ||
    fail "Worgoblin placeholder core is not clean"

test "$(git -C "$WORG_MOD" rev-parse HEAD)" = \
    '818ab38c0b2d99f3c6faf634f21d1e8c6c9dee1a' ||
    fail "Worgoblin intake commit changed"

test -z "$(git -C "$WORG_MOD" status --porcelain)" ||
    fail "Worgoblin intake repository is not clean"

echo "Worgoblin placeholder: $(git -C "$WORG_CORE" rev-parse HEAD)"
echo "Worgoblin upstream:    $(git -C "$WORG_MOD" rev-parse HEAD)"
echo

echo '============================================================'
echo 'WORGOBLIN TOP-LEVEL STRUCTURE'
echo '============================================================'

find "$WORG_MOD" \
    -path "$WORG_MOD/.git" -prune -o \
    -mindepth 1 \
    -maxdepth 4 \
    -printf '%y\t%s\t%P\n' |
    sort

echo
echo '============================================================'
echo 'WORGOBLIN MODULE BUILD FILES'
echo '============================================================'

while IFS= read -r file; do
    show_file "$file"
done < <(
    find "$WORG_MOD" \
        -path "$WORG_MOD/.git" -prune -o \
        -type f \
        \( \
            -name 'include.sh' -o \
            -name 'CMakeLists.txt' -o \
            -iname '*.cmake' \
        \) \
        -print |
        sort
)

echo
echo '============================================================'
echo 'WORGOBLIN C++ SOURCE'
echo '============================================================'

while IFS= read -r file; do
    show_file "$file"
done < <(
    find "$WORG_MOD/src" \
        -type f \
        \( \
            -iname '*.cpp' -o \
            -iname '*.cc' -o \
            -iname '*.c' -o \
            -iname '*.h' -o \
            -iname '*.hpp' \
        \) \
        -print 2>/dev/null |
        sort
)

echo
echo '============================================================'
echo 'WORGOBLIN CONFIGURATION'
echo '============================================================'

while IFS= read -r file; do
    show_file "$file"
done < <(
    find "$WORG_MOD/conf" \
        -type f \
        -print 2>/dev/null |
        sort
)

echo
echo '============================================================'
echo 'WORGOBLIN SQL INVENTORY'
echo '============================================================'

while IFS= read -r file; do
    relative="${file#$WORG_MOD/}"

    echo
    echo "SQL: $relative"
    echo "Size: $(stat -c '%s' "$file") bytes"
    echo "SHA256: $(sha256sum "$file" | awk '{print $1}')"

    echo 'Database/table references:'
    grep -Eio \
        '(USE[[:space:]]+`?[A-Za-z0-9_]+`?|INSERT[[:space:]]+INTO[[:space:]]+`?[A-Za-z0-9_]+`?|REPLACE[[:space:]]+INTO[[:space:]]+`?[A-Za-z0-9_]+`?|UPDATE[[:space:]]+`?[A-Za-z0-9_]+`?|DELETE[[:space:]]+FROM[[:space:]]+`?[A-Za-z0-9_]+`?|ALTER[[:space:]]+TABLE[[:space:]]+`?[A-Za-z0-9_]+`?|CREATE[[:space:]]+TABLE[[:space:]]+`?[A-Za-z0-9_]+`?)' \
        "$file" |
        sed -E 's/[[:space:]]+/ /g' |
        sort -fu |
        sed 's/^/  /' ||
        true

    echo 'First 30 nonblank, noncomment lines:'
    grep -Ev \
        '^[[:space:]]*(--|#|/\*|\*|$)' \
        "$file" |
        head -n 30 |
        sed 's/^/  /' ||
        true

done < <(
    find "$WORG_MOD" \
        -path "$WORG_MOD/.git" -prune -o \
        -type f \
        -iname '*.sql' \
        -print |
        sort
)

echo
echo '============================================================'
echo 'WORGOBLIN SERVER DBC INVENTORY'
echo '============================================================'

find "$WORG_MOD" \
    -path "$WORG_MOD/.git" -prune -o \
    -type f \
    -iname '*.dbc' \
    -printf '%s\t%p\n' |
    sort -nr |
while IFS=$'\t' read -r size file; do
    printf '%12s  %s  %s\n' \
        "$size" \
        "$(sha256sum "$file" | awk '{print $1}')" \
        "${file#$WORG_MOD/}"
done

echo
echo '============================================================'
echo 'WORGOBLIN CLIENT PACKAGE INVENTORY'
echo '============================================================'

find "$WORG_MOD" \
    -path "$WORG_MOD/.git" -prune -o \
    -type f \
    \( \
        -iname '*.mpq' -o \
        -iname '*.exe' -o \
        -iname '*.dll' -o \
        -iname '*.app' -o \
        -iname '*.zip' -o \
        -iname '*.7z' \
    \) \
    -printf '%s\t%p\n' |
    sort -nr |
while IFS=$'\t' read -r size file; do
    printf '%12s  %s  %s\n' \
        "$size" \
        "$(sha256sum "$file" | awk '{print $1}')" \
        "${file#$WORG_MOD/}"
done

echo
echo '============================================================'
echo 'COMMON WORGOBLIN/ARAC DBC COMPARISON'
echo '============================================================'

for dbc in \
    CharBaseInfo.dbc \
    CharStartOutfit.dbc \
    SkillRaceClassInfo.dbc
do
    echo
    echo "== $dbc =="

    echo 'Worgoblin copies:'
    while IFS= read -r file; do
        printf '  %s  %s bytes  %s\n' \
            "$(sha256sum "$file" | awk '{print $1}')" \
            "$(stat -c '%s' "$file")" \
            "${file#$WORG_MOD/}"
    done < <(
        find "$WORG_MOD" \
            -path "$WORG_MOD/.git" -prune -o \
            -type f \
            -iname "$dbc" \
            -print |
            sort
    )

    echo 'ARAC copies:'
    while IFS= read -r file; do
        printf '  %s  %s bytes  %s\n' \
            "$(sha256sum "$file" | awk '{print $1}')" \
            "$(stat -c '%s' "$file")" \
            "${file#$ARAC_MOD/}"
    done < <(
        find "$ARAC_MOD" \
            -path "$ARAC_MOD/.git" -prune -o \
            -type f \
            -iname "$dbc" \
            -print |
            sort
    )
done

echo
echo '============================================================'
echo 'CURRENT WORGOBLIN REALM MODULES'
echo '============================================================'

if test -d "$WORG_CORE/modules"; then
    find "$WORG_CORE/modules" \
        -mindepth 1 \
        -maxdepth 3 \
        -printf '%y\t%P\n' |
        sort
else
    echo 'No modules directory found.'
fi

echo
echo '============================================================'
echo 'CURRENT WORGOBLIN COMPOSE WIRING'
echo '============================================================'

cat "$WORG_COMPOSE"

echo
echo '============================================================'
echo 'CURRENT WORGOBLIN RUNTIME FILES'
echo '============================================================'

find "$WORG_RUNTIME" \
    -maxdepth 4 \
    -printf '%y\t%s\t%P\n' 2>/dev/null |
    sort

echo
echo '============================================================'
echo 'CURRENT WORGOBLIN RUNTIME CONFIGURATION REFERENCES'
echo '============================================================'

find "$WORG_RUNTIME" \
    -type f \
    \( \
        -iname '*.conf' -o \
        -iname '*.dist' -o \
        -iname '*.env' -o \
        -name '.env' \
    \) \
    -print0 2>/dev/null |
while IFS= read -r -d '' file; do
    echo
    echo "FILE: ${file#$ROOT/}"

    grep -nEi \
        'DataDir|DBC|Config|Module|Updates|Database|WorldDatabase|CharacterDatabase|LoginDatabase|AuthDatabase' \
        "$file" ||
        true
done

echo
echo '============================================================'
echo 'CURRENT WORGOBLIN BUILD FILES'
echo '============================================================'

find "$WORG_BUILD" \
    -maxdepth 4 \
    -printf '%y\t%s\t%P\n' 2>/dev/null |
    sort

echo
echo '============================================================'
echo 'CURRENT WORGOBLIN DATABASE INITIALIZATION FILES'
echo '============================================================'

find "$WORG_DATABASE" \
    -maxdepth 4 \
    -printf '%y\t%s\t%P\n' 2>/dev/null |
    sort

echo
echo '============================================================'
echo 'INSTALLATION SURFACE SUMMARY'
echo '============================================================'

printf '%-40s %s\n' \
    'Module C/C++ files:' \
    "$(find "$WORG_MOD/src" -type f \( -iname '*.cpp' -o -iname '*.h' -o -iname '*.hpp' \) 2>/dev/null | wc -l)"

printf '%-40s %s\n' \
    'Module configuration files:' \
    "$(find "$WORG_MOD/conf" -type f 2>/dev/null | wc -l)"

printf '%-40s %s\n' \
    'Module SQL files:' \
    "$(find "$WORG_MOD" -type f -iname '*.sql' -not -path '*/.git/*' | wc -l)"

printf '%-40s %s\n' \
    'Module DBC files:' \
    "$(find "$WORG_MOD" -type f -iname '*.dbc' -not -path '*/.git/*' | wc -l)"

printf '%-40s %s\n' \
    'Module MPQ files:' \
    "$(find "$WORG_MOD" -type f -iname '*.mpq' -not -path '*/.git/*' | wc -l)"

printf '%-40s %s\n' \
    'Current placeholder modules:' \
    "$(find "$WORG_CORE/modules" -mindepth 1 -maxdepth 1 -type d 2>/dev/null | wc -l)"

echo
echo "Full report:"
echo "  $REPORT"
echo
echo 'No realm source, runtime, database, compose, build, or client was modified.'
```

### new message 9, block 1

Raw node: `85cbf6f2-fa97-4069-9119-af7e7a78dc3c`. Local paths withheld where present.

```bash
ROOT='[local-project-path]'
WORG="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin"

git -C "$WORG" status --short --branch
git -C "$WORG" rev-parse HEAD
[local-home-path] --status
```

### new message 9, block 2

Raw node: `85cbf6f2-fa97-4069-9119-af7e7a78dc3c`. Local paths withheld where present.

```text
## HEAD (no branch)
34a8bd6655c02448d3da6195dcd00647f634dde3
```

### new message 9, block 3

Raw node: `85cbf6f2-fa97-4069-9119-af7e7a78dc3c`. Local paths withheld where present.

```bash
set -euo pipefail

ROOT='[local-project-path]'
MOD="$ROOT/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin"
ARAC="$ROOT/private/intake/20260719/mods/arac/upstream/mod-arac"
OUT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"

mkdir -p "$OUT"

# Compact file inventories
find "$MOD" -path "$MOD/.git" -prune -o -type f -iname '*.sql' \
  -printf '%P\n' | sort > "$OUT/sql-files.txt"

find "$MOD" -path "$MOD/.git" -prune -o -type f \
  \( -iname '*.cpp' -o -iname '*.h' -o -iname '*.hpp' \) \
  -printf '%P\n' | sort > "$OUT/source-files.txt"

find "$MOD" -path "$MOD/.git" -prune -o -type f \
  \( -iname '*.conf' -o -iname '*.conf.dist' \) \
  -printf '%P\n' | sort > "$OUT/config-files.txt"

find "$MOD" -path "$MOD/.git" -prune -o -type f -iname '*.dbc' \
  -printf '%s\t%P\n' | sort -nr > "$OUT/dbc-files.txt"

find "$MOD" -path "$MOD/.git" -prune -o -type f \
  \( -iname '*.mpq' -o -iname '*.exe' -o -iname '*.dll' \) \
  -printf '%s\t%P\n' | sort -nr > "$OUT/client-files.txt"

# Extract only SQL target operations
while IFS= read -r relative; do
  file="$MOD/$relative"
  echo "===== $relative ====="
  grep -Eio \
    '(USE[[:space:]]+`?[A-Za-z0-9_]+`?|INSERT[[:space:]]+INTO[[:space:]]+`?[A-Za-z0-9_]+`?|REPLACE[[:space:]]+INTO[[:space:]]+`?[A-Za-z0-9_]+`?|UPDATE[[:space:]]+`?[A-Za-z0-9_]+`?|DELETE[[:space:]]+FROM[[:space:]]+`?[A-Za-z0-9_]+`?|ALTER[[:space:]]+TABLE[[:space:]]+`?[A-Za-z0-9_]+`?|CREATE[[:space:]]+TABLE[[:space:]]+`?[A-Za-z0-9_]+`?)' \
    "$file" | sort -fu || true
  echo
done < "$OUT/sql-files.txt" > "$OUT/sql-targets.txt"

# Compare only the three overlapping DBCs
: > "$OUT/common-dbc-comparison.txt"

for dbc in CharBaseInfo.dbc CharStartOutfit.dbc SkillRaceClassInfo.dbc; do
  {
    echo "===== $dbc ====="

    echo "Worgoblin:"
    find "$MOD" -path "$MOD/.git" -prune -o -type f -iname "$dbc" -print0 |
      while IFS= read -r -d '' file; do
        printf '%s  %s bytes  %s\n' \
          "$(sha256sum "$file" | awk '{print $1}')" \
          "$(stat -c '%s' "$file")" \
          "${file#$MOD/}"
      done

    echo "ARAC:"
    find "$ARAC" -path "$ARAC/.git" -prune -o -type f -iname "$dbc" -print0 |
      while IFS= read -r -d '' file; do
        printf '%s  %s bytes  %s\n' \
          "$(sha256sum "$file" | awk '{print $1}')" \
          "$(stat -c '%s' "$file")" \
          "${file#$ARAC/}"
      done

    echo
  } >> "$OUT/common-dbc-comparison.txt"
done

echo
echo 'Worgoblin safe audit complete'
printf 'SQL files:       %s\n' "$(wc -l < "$OUT/sql-files.txt")"
printf 'Source files:    %s\n' "$(wc -l < "$OUT/source-files.txt")"
printf 'Config files:    %s\n' "$(wc -l < "$OUT/config-files.txt")"
printf 'DBC files:       %s\n' "$(wc -l < "$OUT/dbc-files.txt")"
printf 'Client packages: %s\n' "$(wc -l < "$OUT/client-files.txt")"

echo
echo 'SQL files:'
cat "$OUT/sql-files.txt"

echo
echo 'Source files:'
cat "$OUT/source-files.txt"

echo
echo 'Config files:'
cat "$OUT/config-files.txt"

echo
echo 'Client packages:'
cat "$OUT/client-files.txt"

echo
echo 'Overlapping DBC comparison:'
cat "$OUT/common-dbc-comparison.txt"

echo
echo "Detailed SQL targets were written to:"
echo "  $OUT/sql-targets.txt"
```

### new message 13, block 1

Raw node: `02907a6e-6322-4da9-90d1-d1f401da7373`. Local paths withheld where present.

```bash
set -euo pipefail

ROOT='[local-project-path]'
MOD="$ROOT/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin"
COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
OUT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/install-instructions.txt"

{
    echo '===== README INSTALLATION REFERENCES ====='
    find "$MOD" -maxdepth 2 -type f -iname 'README*' -print0 |
      while IFS= read -r -d '' file; do
        echo
        echo "--- ${file#$MOD/} ---"
        grep -niE \
          'install|module|sql|database|dbc|patch|mpq|client|server|config|cmake|build|optional|supplementary' \
          "$file" || true
      done

    echo
    echo '===== BUILD INTEGRATION FILES ====='
    find "$MOD" -type f \
      \( -name 'CMakeLists.txt' -o -name 'include.sh' -o -iname '*.cmake' \) \
      -not -path '*/.git/*' -print0 |
      while IFS= read -r -d '' file; do
        echo
        echo "--- ${file#$MOD/} ---"
        sed -n '1,180p' "$file"
      done

    echo
    echo '===== MODULE SOURCE STRUCTURE ====='
    grep -nE \
      '#include|class |public |void Add|Register|OnConfig|OnStartup|WorldScript|PlayerScript|CreatureScript|CommandScript' \
      "$MOD/src/Worgoblin.cpp" \
      "$MOD/src/worgoblin_loader.h" || true

    echo
    echo '===== CONFIGURATION KEYS ====='
    grep -nEv '^[[:space:]]*(#|;|$)' \
      "$MOD/conf/mod_worgoblin.conf.dist" || true

    echo
    echo '===== SQL FILE CLASSIFICATION ====='
    find "$MOD/data/sql" -type f -iname '*.sql' -printf '%P\n' | sort

    echo
    echo '===== CURRENT COMPOSE WIRING ====='
    grep -nE \
      '^[[:space:]]{0,8}[A-Za-z0-9_.-]+:|image:|build:|context:|dockerfile:|volumes:|environment:|ports:|depends_on:|command:|entrypoint:|source:|target:' \
      "$COMPOSE" || true
} > "$OUT"

cat "$OUT"
```

### new message 15, block 1

Raw node: `cbf018f8-821b-4e51-a2ba-c31cf6e50d6c`. Local paths withheld where present.

```bash
ROOT='[local-project-path]'; CORE="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin"; for module in "$CORE"/modules/*; do test -d "$module" || continue; echo; echo "===== $(basename "$module") ====="; du -sh "$module"; find "$module" -mindepth 1 -maxdepth 2 \( -type d -o -name 'include.sh' -o -name 'CMakeLists.txt' -o -name '*.conf.dist' \) -printf '%y  %P\n' | sort; done
```

### new message 17, block 1

Raw node: `f2ddccff-d878-43e7-b0ee-b77f6f613f84`. Local paths withheld where present.

```bash
set -euo pipefail

ROOT='[local-project-path]'
SRC="$ROOT/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin"
DST="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin"
EXPECTED='818ab38c0b2d99f3c6faf634f21d1e8c6c9dee1a'

test "$(git -C "$SRC" rev-parse HEAD)" = "$EXPECTED"
test -z "$(git -C "$SRC" status --porcelain)"
test ! -e "$DST"

mkdir -p "$DST"

rsync -a \
  "$SRC/src" \
  "$SRC/conf" \
  "$SRC/data/sql" \
  "$DST/"

cp "$SRC/include.sh" "$DST/include.sh"

for file in README README.md README.txt LICENSE LICENSE.md LICENSE.txt COPYING; do
  test -f "$SRC/$file" && cp "$SRC/$file" "$DST/$file"
done

cat > "$DST/UPSTREAM-METADATA.txt" <<EOF
Project: mod-worgoblin
Repository: https://github.com/heyitsbench/mod-worgoblin.git
Commit: $EXPECTED
Branch at intake: master
Controlled intake: $SRC
Installed scope: src, conf, data/sql, include.sh, documentation, license
Excluded: data/patch, client DBCs, client assets, Git metadata
EOF

echo 'Worgoblin server module staged:'
du -sh "$DST"
find "$DST" -maxdepth 3 -type f -printf '%P\n' | sort
echo
git -C "$ROOT/repositories/derived/azerothcore-wotlk-wargoblin" status --short
```

### new message 19, block 1

Raw node: `b4d83941-c352-48ed-b5b7-b78b746aa2a2`. Local paths withheld where present.

```bash
set -euo pipefail

ROOT='[local-project-path]'
DST="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin"

test -d "$DST/sql"
test ! -e "$DST/data"

mkdir -p "$DST/data"
mv "$DST/sql" "$DST/data/sql"

echo 'Corrected Worgoblin module layout:'
find "$DST" -maxdepth 4 -type f -printf '%P\n' | sort
```

### new message 21, block 1

Raw node: `69bae13e-7b42-442a-b1e6-5c5f8670de73`. Local paths withheld where present.

```bash
set -euo pipefail

ROOT='[local-project-path]'
CORE="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin"
LOG="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/compile-test.log"
IMAGE='blaine-ac-wargoblin-worldserver:worgoblin-818ab38-compile-test'
DOCKER='[local-home-path]'

STATUS="$(git -C "$CORE" status --porcelain --untracked-files=normal)"
test "$STATUS" = '?? modules/mod-worgoblin/' || {
  echo 'Unexpected source changes:'
  printf '%s\n' "$STATUS"
  exit 1
}

mkdir -p "$(dirname "$LOG")"

echo 'Building isolated Worgoblin compile-test image...'

if "$DOCKER" build \
    --target worldserver \
    --build-arg USER_ID=1000 \
    --build-arg GROUP_ID=1000 \
    --build-arg DOCKER_USER=acore \
    --tag "$IMAGE" \
    --file "$CORE/apps/docker/Dockerfile" \
    "$CORE" >"$LOG" 2>&1
then
    echo
    echo 'WORGOBLIN COMPILE TEST: PASSED'
    "$DOCKER" image inspect "$IMAGE" \
      --format 'Image={{.RepoTags}} Size={{.Size}} Created={{.Created}}'
else
    rc=$?
    echo
    echo "WORGOBLIN COMPILE TEST: FAILED — exit $rc"
    echo 'Last 80 build-log lines:'
    tail -n 80 "$LOG"
    exit "$rc"
fi

echo
echo "Full build log: $LOG"
```

### new message 23, block 1

Raw node: `19844e74-5ebd-498a-a223-a6d3de109dae`. Local paths withheld where present.

```bash
set -euo pipefail

ROOT='[local-project-path]'
CORE="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin"
LOG="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/compile-test.log"
IMAGE='blaine-ac-wargoblin-worldserver:worgoblin-818ab38-compile-test'
DOCKER='[local-home-path]'

printf '\n\n'
echo '================================================================'
echo 'BEGIN WORGOBLIN COMPILE-TEST OUTPUT'
echo '================================================================'

finish() {
    rc=$?

    printf '\n'
    echo '================================================================'
    echo "END WORGOBLIN COMPILE-TEST OUTPUT — EXIT STATUS: $rc"
    echo '================================================================'
    printf '\n'

    exit "$rc"
}

trap finish EXIT

STATUS="$(git -C "$CORE" status --porcelain --untracked-files=normal)"

test "$STATUS" = '?? modules/mod-worgoblin/' || {
    echo 'Unexpected source changes:'
    printf '%s\n' "$STATUS"
    exit 1
}

mkdir -p "$(dirname "$LOG")"

echo
echo 'Building isolated Worgoblin compile-test image...'
echo "Build log: $LOG"
echo

if "$DOCKER" build \
    --target worldserver \
    --build-arg USER_ID=1000 \
    --build-arg GROUP_ID=1000 \
    --build-arg DOCKER_USER=acore \
    --tag "$IMAGE" \
    --file "$CORE/apps/docker/Dockerfile" \
    "$CORE" >"$LOG" 2>&1
then
    echo 'WORGOBLIN COMPILE TEST: PASSED'
    echo

    "$DOCKER" image inspect "$IMAGE" \
        --format 'Image={{.RepoTags}} Size={{.Size}} Created={{.Created}}'

    echo
    echo "Full build log: $LOG"
else
    rc=$?

    echo "WORGOBLIN COMPILE TEST: FAILED — EXIT STATUS: $rc"
    echo
    echo 'Last 80 build-log lines:'
    echo '----------------------------------------------------------------'
    tail -n 80 "$LOG"
    echo '----------------------------------------------------------------'
    echo
    echo "Full build log: $LOG"

    exit "$rc"
fi
```

### new message 25, block 1

Raw node: `20a24dd6-f10a-4954-b5e4-68b56fd9a58a`. Local paths withheld where present.

```bash
printf '\n\n================================================================\nBEGIN CRASH DIAGNOSTIC OUTPUT\n================================================================\n'; \
echo; echo '== Memory =='; free -h; \
echo; echo '== Possible out-of-memory events =='; \
journalctl -b -k --no-pager 2>/dev/null | grep -Ei 'out of memory|oom-kill|killed process' | tail -n 20 || true; \
echo; echo '== Compile-test image =='; \
[local-home-path] image inspect \
  blaine-ac-wargoblin-worldserver:worgoblin-818ab38-compile-test \
  --format 'EXISTS: {{.RepoTags}} Size={{.Size}} Created={{.Created}}' 2>/dev/null \
  || echo 'Compile-test image does not exist.'; \
echo; echo '== End of build log =='; \
tail -n 40 \
  [local-project-path] \
  2>/dev/null || echo 'Build log does not exist.'; \
printf '\n================================================================\nEND CRASH DIAGNOSTIC OUTPUT\n================================================================\n\n'
```

### new message 27, block 1

Raw node: `6c49e151-473a-4d53-94c1-a02709f081fb`. Local paths withheld where present.

```bash
printf '\n\n================================================================\nBEGIN MEMORY-CONSUMER OUTPUT\n================================================================\n\n'; \
ps -eo pid,ppid,comm,%mem,rss,args --sort=-rss | head -n 25; \
printf '\n== Docker containers and memory ==\n'; \
[local-home-path] stats --no-stream \
  --format 'table {{.Name}}\t{{.MemUsage}}\t{{.MemPerc}}\t{{.CPUPerc}}'; \
printf '\n================================================================\nEND MEMORY-CONSUMER OUTPUT\n================================================================\n\n'
```

### new message 29, block 1

Raw node: `118212d9-ee5f-4d61-9fb0-9fd53ee9f79a`. Local paths withheld where present.

```bash
printf '\n\n================================================================\nBEGIN REALM SHUTDOWN\n================================================================\n\n'; [local-home-path]
```

### new message 35, block 1

Raw node: `f4d4ec71-d0ee-404c-891a-469fec9ea989`. Local paths withheld where present.

```text
conf/mod_worgoblin.conf.dist
data/sql/db-world/worgoblin.sql
data/sql/README.md
data/sql/supplementary/dk-quests.sql
data/sql/supplementary/optional-class-quests.sql
data/sql/supplementary/optional-class-trainers.sql
data/sql/supplementary/optional-mount-vendor.sql
include.sh
LICENSE
README.md
src/Worgoblin.cpp
src/worgoblin_loader.h
UPSTREAM-METADATA.txt
```

