# Initial reconciliation findings — addon authority and historical milestone 0.1

## Evidence reviewed

- `extracted_chats/ExosWoW Addons Project/ExosAddons Project Index_697a95ea-4928-8333-86f5-7ab6b00887f3.md` and matching raw JSON (3 mapping nodes).
- `extracted_chats/ExosWoW Addons Project/1. ExosInsight_697a9639-0b54-8330-a5ab-b838dc2d1ee2.md` and matching raw JSON (3 mapping nodes).
- `extracted_chats/Azerothcore/Addon creation and control_6a695db8-0820-83e8-a1d0-b9c6016682c7.md` and matching raw JSON (48 mapping nodes); older same-ID Markdown export in `blainesmith33/blaine-azerothcore/exported_chats/`.
- Current `blainesmith33/blaine-compainion-control` Lua/TOC and PROJECT_STATUS.md.

## Historical governance

The user-authored ExosAddons charter defines client-side, read-only, non-authoritative player-facing surfaces. No command sending, automation, enforcement, policy interpretation or influence over gameplay outcomes. Information is opt-in; server integration is optional; addons should remain standalone and removable. This charter is historical locked design evidence, not an assertion that every subsequent addon obeys it.

ExosInsight is a player-initiated explanation interface, consuming optional published EWOS explanations, PCI context, ABG advice and ATR summaries. It does not decide or enforce. Missing data degrades to “No additional information available.” The assistant's three proposed hardening additions are suggestions, not confirmed user approvals.

## Companion control is not the same kind of client component

The later user explicitly requests clickable companion controls. Initially the server module supports .cs and .cd; the addon repository has no implementation. The proposed first milestone uses a draggable panel, Summon/Dismiss commands, /cai and no unverified companion state.

The original Markdown export includes assistant statements and tool invocations omitted in the later human-visible Markdown. The later raw JSON includes an actual tool output showing a loose historical version 0.1.0 source tree (Lua, TOC, README, gitignore and license). The recorded workspace was not a working Git repository; there is no proof of a push in that conversation. Exact tool text is preserved under [historical-compainion-control-0.1-output.txt](historical-compainion-control-0.1-output.txt). Source: raw mapping node `5a7f7832-e5c4-4a6b-9d63-183512516afe`, `message.content.text`; command node `201d9bf2-e3d1-4c59-bcac-ccf790b99b35`. The combined output is preserved as evidence, not promoted to an active implementation.

The current addon has a different folder/file naming scheme and TOC version 0.2.0. Its Lua contains seven command-backed actions and macro handling. The observed 0.1 historical prototype uses direct SendChatMessage for .cs/.cd and saved settings under a differently capitalized variable. This is a meaningful historical variant, not a replacement for 0.2.0. Git history comparison remains pending.

## Unresolved authority boundary

The historical ExosAddons charter forbids sending server commands; the later companion-control addon explicitly sends commands. Do not silently revise or discard either design. A plausible future distinction is read-only explanatory ExosAddons versus explicit player-command control interfaces, with all permission and enforcement server-side. This is a candidate architecture only; further conversation recovery and owner approval are required.

## Status

Initial targeted review only. No claim that all payloads or branch variants in these three conversations have been reconciled. No original repository, live server, or addon runtime was modified or tested. Continue with the Ultimate Mod Ecosystem index and subsystem conversations, while reconciling duplicate operational exports and preserving historical artifacts.
