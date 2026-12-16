# Historical artifact — sanitized derivative
# Source conversation: 6a5ab32a-0730-83e8-9988-f74067eec891; raw tool request node: 2ec764e0-7ca3-43a3-88c9-ddc88dbadfa3
# Original payload 11293 characters; local paths withheld; not executable as delivered.

# AzerothCore — Faction Free Realm Handoff

**Date:** 2026-07-17  
**Project:** AzerothCore  
**User:** Blaine  
**Authoritative root:**  
`[local-project-path]`

## Operating rules for the next chat

- Own the continuity. Do not tell Blaine to search for or rerun an earlier command.
- Provide one exact terminal command at a time.
- Use `[local-home-path]`, not unqualified `docker`.
- Wrap shell scripts with:
  ```bash
  bash <<'BASH'
  set -Eeuo pipefail
  ...
  BASH
  ```
- Do not use `sudo`.
- Do not use `nano`.
- Do not confuse pasted command input with terminal output.
- If the pasted transcript has no output, state only that the transcript contains no resulting output; inspect state rather than guessing.
- Do not make Blaine reconstruct state or decide implementation details already resolved here.
- No speculative parallel work.
- Preserve the working Vanilla realm.
- Do not expose or repeat database passwords from `.env`.
- Make backups before persistent database changes.
- Verify every state-changing operation before proceeding.

---

# Current architecture

## Shared authentication

The two realms share:

- `acore_auth`
- the existing Vanilla authserver
- login port `3724`
- account credentials
- the `realmlist` table

There must be **no second authserver** and **no port 3725**.

## Vanilla realm

- Realm name: `Vanilla WotLK`
- Realm ID: `1`
- World port: `8085`
- Compose project: `blaine-ac-vanilla-wotlk`
- Compose directory:
  `[local-project-path]`
- Database container:
  `blaine-ac-vanilla-wotlk-database`
- Authserver container:
  `blaine-ac-vanilla-wotlk-authserver`
- Worldserver container:
  `blaine-ac-vanilla-wotlk-worldserver`
- Shared internal network:
  `blaine-ac-vanilla-wotlk-network`
- Host-access network:
  `blaine-ac-vanilla-wotlk-host-access`
- Vanilla remains running and verified.

## Faction Free realm

- Realm name: `Faction Free`
- Realm ID: `2`
- Host world port: `8086`
- Internal worldserver port: `8085`
- Compose project: `blaine-ac-faction-free`
- Compose directory:
  `[local-project-path]`
- Compose file:
  `[local-project-path]`
- Runtime:
  `[local-project-path]`
- Database:
  `[local-project-path]`
- Build:
  `[local-project-path]`
- Derived source:
  `[local-project-path]`

Faction Free services:

- `realm-database`
- `db-import`
- `worldserver`

It has:

- no child authserver
- no `client-data-init`
- no port `3725`

The Faction Free worldserver joins:

- child network: `blaine-ac-faction-free-network`
- shared auth network: `blaine-ac-vanilla-wotlk-network`
- host-access network: `blaine-ac-faction-free-host-access`

Database connections:

- login/auth:
  `blaine-ac-vanilla-wotlk-database;3306;root;${MYSQL_ROOT_PASSWORD};acore_auth`
- world:
  `realm-database;3306;root;${MYSQL_ROOT_PASSWORD};acore_world`
- characters:
  `realm-database;3306;root;${MYSQL_ROOT_PASSWORD};acore_characters`

---

# Source pins

- AzerothCore:
  `34a8bd6655c02448d3da6195dcd00647f634dde3`
- mod-ah-bot-plus:
  `1822d96072a5168a775551fa5017ec947c9fbf7b`
- mod-ale:
  `9e5b8c66efeb383871ec58b925e47094c92cc8d5`
- mod-Faction-Free:
  `14c62fee2f97df3bb52b3ac5ffcc5686ec05a2fa`

---

# Runtime integration completed

## AHBot

Faction Free runtime config contains:

```ini
AuctionHouseBot.EnableSeller = true
AuctionHouseBot.GUIDs = 2,3,4
```

The three required AHBot characters exist in the independent Faction Free character database:

- GUID `2`
- GUID `3`
- GUID `4`

Normal player characters do not need migration. Blaine will create them after the realm works.

## ALE

Installed and configured:

```ini
ALE.Enabled = true
ALE.ScriptPath = "lua_scripts"
ALE.AutoReload = false
```

Runtime Lua directory:

`[local-project-path]`

Ported scripts:

- `FactionFreeTeleports_Gnome.lua`
- `FactionFreeTeleports_Goblin.lua`

The upstream undefined `MenuId` issue was corrected in the ported copies.

## Client data

Faction Free shares the complete Vanilla data tree read-only.

Only these three Faction Free DBC files are overlaid individually:

- `Achievement.dbc`
- `Faction.dbc`
- `FactionTemplate.dbc`

Do not mount the entire child `dbc` directory over Vanilla’s full `data/dbc`, because that would hide all unmodified DBC files.

## Client patch

Upstream client patch:

`Patch-F.mpq`

SHA-256:

`4fef7ed6a3b24c90235ae902ffc8e77dc476fbee073f749469f8fa8ce193feff`

It has not yet been packaged into a final realm-specific client variant. Do not modify the authoritative Vanilla client.

---

# Images built successfully

## db-import

Image:

`blaine-ac-faction-free-db-import:34a8bd6655c0-ah1822d96072a5-ale9e5b8c66efeb-ff14c62fee2f97`

Image ID:

`sha256:f5de63b7b19b7f8c2c7fb107aad0af5a1178cb5274ecd5247dd5ba05631ba23a`

## worldserver

Image:

`blaine-ac-faction-free-worldserver:34a8bd6655c0-ah1822d96072a5-ale9e5b8c66efeb-ff14c62fee2f97`

Image ID:

`sha256:4260a2fca8876f74b478d0719e582d89661b4be62f88336057ac4ca1e7c7e6b0`

The unsupported Compose `cache_to` blocks were removed because the active Docker driver does not support local cache export. The current Compose file validates without cache declarations.

---

# Independent Faction Free database

Container:

`blaine-ac-faction-free-database`

Image:

`mysql:8.4`

State:

- running
- healthy

Schemas:

- `acore_characters`: 108 tables
- `acore_world`: 315 tables

Character state:

- total rows: 4
- AHBot GUIDs: `2,3,4`

The extra copied non-AHBot player character is not required and can be removed later, but it is not currently a blocker.

## db-import

Faction Free `db-import` completed successfully and exited with code `0`.

The database remained healthy.

---

# Faction Free SQL compatibility port

The upstream SQL was stale for the pinned AzerothCore schema.

Incompatibilities corrected:

- `creature.id1` → `creature.id`
- obsolete `creature.id2` and `creature.id3` removed
- obsolete `creature_template` columns removed
- `CreatureImmunitiesId` added
- `creature_template_model` rows added
- model mapping:
  - Quinley Gearspark → display `1233`
  - Harleen Gearspark → display `2590`

The upstream files remain unchanged.

Port directory:

`[local-project-path]`

Files:

- `FactionFree_AC_34a8bd.sql`
- `EntryChecker_AC_34a8bd.sql`
- `SQL_PORT_NOTES.txt`

Hashes:

- `FactionFree_AC_34a8bd.sql`
  `b24c918c971ac1fa0569e34d2dd29fa50d62a2f45058592fd2c8c0c9b3515fe9`
- `EntryChecker_AC_34a8bd.sql`
  `d83f7920748688cf7204bce8c7bfc6f67636e0540885f231421802942416f9a9`
- `SQL_PORT_NOTES.txt`
  `fc95299556e19f63d4e338067822bb9953b9f4bb52a776d753c32ebf0ad44407`

A transaction-wrapped dry run succeeded and rolled back cleanly.

The ported SQL was then installed permanently.

Installed record counts:

- `creature_template`: 2
- `creature_template_model`: 2
- `creature`: 20
- `broadcast_text`: 3
- `npc_text`: 3
- `gameobject_template`: 5
- `gameobject`: 50

Model verification:

- `500000  Quinley Gearspark  1233`
- `500001  Harleen Gearspark  2590`

The Faction Free database remained healthy.

## Pre-install world backup

Path:

`[local-project-path]`

SHA-256:

`a02ccf3522649f9c5861a7cbac2383e31e7d2bfd36c8b4d2489b0eb50b0fef49`

Size:

`91434237` bytes

---

# Exact current checkpoint

The following are complete:

- Faction Free Compose skeleton
- Faction Free images
- independent MySQL initialization
- core db-import
- AHBot character verification
- ALE runtime integration
- DBC overlay
- Lua port
- Faction Free SQL compatibility port
- permanent Faction Free world SQL installation

The following have **not** occurred:

- no Faction Free `realmlist` row has been inserted
- no shared-auth database backup for that insert has been made
- no Faction Free worldserver has been started
- no live realm-list login test has been performed
- no Faction Free client variant has been finalized

The shared `acore_auth.realmlist` should still contain only:

- realm ID `1`
- `Vanilla WotLK`
- port `8085`
- gamebuild `12340`

The intended new row is:

- realm ID `2`
- name `Faction Free`
- address `127.0.0.1`
- localAddress `127.0.0.1`
- port `8086`
- gamebuild `12340`
- other settings copied from Vanilla realm ID `1`

---

# Required next action

The next chat must take responsibility for continuing.

## First step

Perform a short **read-only checkpoint** that verifies:

1. `blaine-ac-faction-free-database` is healthy.
2. Faction Free installed SQL counts remain correct.
3. `acore_auth.realmlist` still has no realm ID `2`, no `Faction Free` row, and no port `8086`.
4. Host port `8086` remains unused.
5. The Faction Free worldserver container does not already exist.

Do not ask Blaine to locate or reuse an earlier command.

## Second step

Create and verify a compressed backup of shared `acore_auth`, then insert the Faction Free `realmlist` row transactionally.

Verify the final two-row realm list exactly.

## Third step

Start only the Faction Free worldserver using the already-built image and existing Compose project.

Verify:

- container remains running
- port `127.0.0.1:8086` is listening
- connection to child world/character DB succeeds
- connection to shared auth DB succeeds
- ALE loads
- both Lua files load
- AHBot config is read
- DBC overlay is accepted
- no fatal startup errors occur
- realm ID is `2`

If startup fails, inspect logs and repair the actual issue without asking Blaine to reconstruct prior work.

## Fourth step

Verify one login shows both realms:

- `Vanilla WotLK`
- `Faction Free`

Do not alter the Vanilla worldserver or authserver unless evidence proves a change is required.

## Fifth step

Create a realm-specific Faction Free client variant containing `Patch-F.mpq`, preserving the authoritative Vanilla client unchanged.

---

# Important likely mount/path checks

The worldserver Compose mount currently expects:

- Vanilla data:
  `/azerothcore/env/dist/data`
- individual child DBC overlays:
  `/azerothcore/env/dist/data/dbc/<file>`
- Lua scripts:
  `/azerothcore/env/dist/lua_scripts`
- configuration:
  `/azerothcore/env/dist/etc`
- logs:
  `/azerothcore/env/dist/logs`

If ALE cannot find scripts, inspect the actual worldserver working directory and ALE path resolution. Do not assume or blindly relocate files.

---

# User-facing continuation instruction

Begin the new chat by saying, in substance:

> I have the handoff. The Faction Free world database is complete and healthy. I will continue from the unregistered realm checkpoint, starting with a short read-only verification and then providing the exact realm-registration command. You do not need to reconstruct or find anything from the previous chat.

Then proceed with the work.
