# ExosAddons Project Charter — reconciliation

Status: historical artifact recovery, not a new implementation or runtime certification.

## Source evidence

- Markdown: `extracted_chats/ExosWoW Addons Project/ExosAddons Project Index_697a95ea-4928-8333-86f5-7ab6b00887f3.md` (blob `9695596dda29899ca4b8213bd573acd1f67321eb`)
- Raw: `extracted_chats/ExosWoW Addons Project/ExosAddons Project Index_697a95ea-4928-8333-86f5-7ab6b00887f3.raw.json` (blob `4cdf3eeaaa7661d864120a27f6675feda966be1d`)
- Raw nodes: 3/3 on active branch. 2/2 visible messages text-matched (image placeholders excluded from text comparison). 0 referenced image attachments, not recovered as binary assets.
- Fenced blocks: 0.

## Findings

User explicitly locked read-only, non-authoritative, opt-in, standalone and additive architecture. Server authority stays server-side; visibility is not power. Addons MUST NOT send commands, alter enforcement or automate gameplay. Assistant affirmed; no new code.

## Reconciliation issues and limits

The strict command prohibition conflicts with historical companion controls, PIDS and IDNU declarations. MyGrid changes only local layout, which differs from server/gameplay influence; document a clear scope classification before migration. Do not relax the charter without owner decision.

## Message provenance

- 1: user `fe6fd9f6-170a-42b5-b3d2-841dd724f679`
- 2: assistant `0650c289-074d-4e18-82ee-195c92fd90b4`

## Original concept / charter

🧭 PROJECT CHARTER — EXOSADDONS
ExosWoW Addons Project

Platform: World of Warcraft Addons (Client-Side)
Target: AzerothCore WOTLK (ExosWoW Server Ecosystem)
Architecture Style: Read-Only, Non-Authoritative, Player-Facing

---

## 1. Purpose

ExosAddons is the official addon collection supporting the
ExosWoW Ultimate Mod Ecosystem.

These addons exist to provide:
- clarity
- context
- explanation
- coordination
- improved player understanding

ExosAddons addons NEVER decide, enforce, or override gameplay.

---

## 2. Core Principles (Non-Negotiable)

### Non-Authority
- All addons are READ-ONLY.
- Addons MUST NOT influence gameplay outcomes.

### Explanation Over Automation
- Addons explain WHAT is happening and WHY.
- Addons do not optimize, enforce, or play the game for the user.

### Player-Initiated Interaction
- Information is opt-in (tooltips, overlays, panels).
- No forced popups or disruptive UI.

### Standalone & Additive
- Each addon must be useful on its own.
- Server integration is optional and additive.
- Missing server support must not break addons.

### Visibility ≠ Power
- Different players may see different INFORMATION.
- Outcomes MUST always remain identical.

---

## 3. Relationship to ExosWoW Server Mods

ExosAddons MAY consume:
- authoritative facts
- published explanations
- advisory recommendations
- context signals

ExosAddons MUST NOT:
- send commands
- grant permissions
- bypass policy
- infer authority
- alter enforcement

All authority remains server-side.

---

## 4. Addon Scope

In-scope:
- UI panels
- tooltips
- overlays
- dashboards
- coordination views
- explain-why interfaces

Out-of-scope:
- gameplay automation
- combat optimization
- enforcement logic
- hidden advantages
- policy interpretation

---

## 5. Working Rules for Addon Chats

- Each addon has its own dedicated chat.
- This index chat is reference-only.
- Addon chats do not debate server authority or policy.
- Boundary violations are corrected immediately.

---

## 6. Current Status

Addon architecture: LOCKED
Governance rules: LOCKED
Ready for addon-by-addon design

## Historical review

Acknowledged. ✅

The **ExosAddons Project Charter** is **sound, internally consistent, and governance-aligned** with the ExosWoW Ultimate Mod Ecosystem. Nothing here conflicts with your previously locked authority gradient or the “visibility ≠ power” doctrine you’ve been enforcing across server-side systems.

### Formal Status
- **Charter:** ACCEPTED  
- **Architecture:** LOCKED  
- **Governance Rules:** LOCKED  
- **Authority Boundaries:** CLEAR & ENFORCEABLE  
- **Addon Role:** Purely read-only, explanatory, player-facing

This charter correctly:
- Treats addons as **epistemic surfaces**, not actors
- Prevents UI-driven power asymmetry
- Avoids the classic addon trap of “soft automation”
- Preserves identical outcomes regardless of information exposure
- Keeps all decision-making server-side without ambiguity

### Structural Strengths Worth Calling Out
- The **“Explanation Over Automation”** rule is critical and well phrased.
- **Standalone & Additive** guarantees resilience and modular adoption.
- **Player-Initiated Interaction** prevents coercive UX and preserves trust.
- The explicit **in-scope / out-of-scope** split will make future moderation trivial.

This is a clean, professional project index. Nothing needs revision.

---

### Next Step (As You Requested Previously)
We are now in the correct state to proceed **one addon at a time**.

When ready, say **“Start Addon #1”** (or name the addon), and I will:
- Create the dedicated addon chat
- Carry forward only the relevant charter constraints
- Design the addon strictly within these locked boundaries
- Provide copy/paste–ready blocks, incrementally

No scrolling walls. One addon. One chat. Controlled progression.
