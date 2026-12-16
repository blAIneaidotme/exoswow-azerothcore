# Plan Ultimate Mod Integration — historical reconciliation

- New Markdown `extracted_chats/Azerothcore/Plan Ultimate Mod Integration_6a84dbd9-8e1c-83e8-96ab-ae1fcbd89d5f.md` blob `cde7510ad044ac66f000da4042ea4643f6e84653`; raw blob `4a2cfcdfd1fab7fda66379b4075c3b5b7296d032`.
- Original Markdown `exported_chats/Plan Ultimate Mod Integration_6a84dbd9-8e1c-83e8-96ab-ae1fcbd89d5f.md` blob `3ab414b55893ecedd1c7a6bab6efbdb4ce150f20`; raw blob `4a2a0669e16780710c9c0e2afa60773167ed705a` in original repo.
- 29/29 new and 71/71 old Markdown entries matched raw node text; raw active/total nodes 264/264 new, 264/264 old; 264 shared IDs. Older tool/progress details retained in source.
- 5 new / 5 old fenced blocks; 5 distinct new / 5 distinct old. 0 older-exclusive distinct fenced blocks. 0 blocks withheld conservatively or outside scope. Screenshot binaries not recovered; no visual revalidation.

## Findings

User requires original unified module, not stacking third-party code: functional Worgen/Goblins, all supported ARAC combinations, player cooperation, neutral initial major opposite-faction reputation (not friendly or automatically hostile), genuine individually earned reputation; explicit scripted/local enemies hostile and attackable. Preserve distinction player cooperation vs NPC allegiance vs quest eligibility. User chose GACP from first commit; requested handoff and result via Git instead of chat. Bootstrap and pointer commits were verified directly on original mod_ultimate, including non-main agent branch. The private GACP handoff and operation manifest survive and authorize static discovery only; no live services/db, source copying, implementation or merge. Required docs and named result JSON returned 404 on exact branches; missing result is a real unresolved governance checkpoint, not a proof no local work existed. Do not bypass or declare discovery completed.

## Original repository comparison

Original mod_ultimate main README confirms bootstrap/static discovery only and neutral reputation. Non-main branch retains coordination/CURRENT_TASK.md blob b484f5a43b6a05ca9c56089d2c6855176a6063c2, commits 3fad212efba8cf5c9b26fc2e982755160e91ee3f and c00ba1373830d8e5822ad6ad169f6c2dce862bf8 verified. Private GACP artifacts read but not copied into public derivative. No result on named path; authorized requirements/reference inventory also unavailable; owner acceptance required before implementation.

## Additional repository evidence located

- Original agent branch `agent/ultimate-bootstrap-static-discovery-20260818` survives; current task pointer exists and exact bootstrap commits verified via GitHub.
- The governed private handoff and operation manifest were retrieved from their named branch and reviewed. Their sensitivity is private; retain provenance, do not publish private payloads. The task permits bounded documentation/static evidence only, and requires independent review and owner acceptance.
- Required result JSON on named result branch, ULTIMATE-REQUIREMENTS.md and REFERENCE-INVENTORY.md on named target branch returned HTTP 404. Thus cannot certify completion of historical discovery. No writes to original/GACP repositories.
- Requirements are derived from user messages 1, 3, 5, 7, 9, 11, 19, 27. All user requirements and initial description remain in uploaded conversation; record preserves original Neutral rule.

## Recovered fenced artifacts, ordered

### new message 22, block 1

Raw node: `0a770224-9e95-5446-9023-7bb3304f7950`. Local paths withheld where present.

```bash
cd "[local-project-path]"

git pull --ff-only

./bin/gacp-codex-profile inspect
./bin/gacp-codex-profile render
./bin/gacp-codex-profile install
./bin/gacp-codex-profile verify
```

### new message 22, block 2

Raw node: `0a770224-9e95-5446-9023-7bb3304f7950`. Local paths withheld where present.

```bash
cd "[local-project-path]"

codex --profile gacp
```

### new message 29, block 1

Raw node: `dfee5be8-fcdf-50db-af8b-1ef1cca7ef0d`. Local paths withheld where present.

```bash
exit

set -euo pipefail

ultimate_repos="[local-project-path]"
ultimate_old="$ultimate_repos/mod_ultimate"
ultimate_backup="$ultimate_repos/mod_ultimate.pre-git-bootstrap-20260818"
ultimate_gacp="$ultimate_repos/governed_artifact_continuity_protocol"

cd "$ultimate_repos"

test -d "$ultimate_old"
test ! -e "$ultimate_backup"

mv -- "$ultimate_old" "$ultimate_backup"

git -c core.sshCommand='ssh -F /dev/null' clone \
  --branch agent/ultimate-bootstrap-static-discovery-20260818 \
  --single-branch \
  ssh://git@ssh.github.com:443/blainesmith33/mod_ultimate.git \
  "$ultimate_old"

git -C "$ultimate_gacp" \
  -c core.sshCommand='ssh -F /dev/null' \
  fetch origin \
  "gacp/mod-ultimate-bootstrap-static-discovery-20260818:refs/remotes/origin/gacp/mod-ultimate-bootstrap-static-discovery-20260818" \
  "gacp/mod-ultimate-bootstrap-static-discovery-result-20260818:refs/remotes/origin/gacp/mod-ultimate-bootstrap-static-discovery-result-20260818"

cd "$ultimate_old"

git status --short --branch
git rev-parse HEAD

codex --profile gacp
```

### new message 29, block 2

Raw node: `dfee5be8-fcdf-50db-af8b-1ef1cca7ef0d`. Local paths withheld where present.

```text
c00ba1373830d8e5822ad6ad169f6c2dce862bf8
```

### new message 29, block 3

Raw node: `dfee5be8-fcdf-50db-af8b-1ef1cca7ef0d`. Local paths withheld where present.

```text
Retrieve and execute the governed task identified by coordination/CURRENT_TASK.md. Use the named GACP handoff and operation manifest from Git as the authoritative substantive instruction. Do not begin implementation.
```

