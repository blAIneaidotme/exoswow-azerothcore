# 04 — cata-races reconciliation

Source: `extracted_chats/ExosWoW Mod Ecosystem/4. Cata Races (WOTLK)_6977f34a-afec-832f-a0f5-c555009f8b83.md` and matching raw JSON. Visible text matched 7/7 after outer whitespace/line-ending normalization; 8 raw nodes, 8 active. 0 fenced reference block(s). No tool-generated implementation payload in the active raw text of this concept archive.

## Findings

Worgen and Goblin mechanical implementation, models/transforms/racials, starting experiences and emulated WotLK-compatible race-specific behavior; content has no permission or faction-policy authority. CSA facts and PEF outputs are public-contract inputs; standalone defaults conservative; no dependency on IBS/ABG for correctness. Owner explicitly inserts ABG advisory bounded parameter contract (message 6): clamp, ignore or use local content logic; no authoritative persistence or hard dependency; removing ABG leaves legal progression and content intact. This is exact carry-forward from ABG, not an implementation. The original mod_ultimate README proposes playable Worgen/Goblins, but current tree is documentation only. Original server operational Worgoblin audit and Ultimate integration chats need later comparison. Scope ambiguity: server-only original charter excludes client patches, but race visuals and compatibility may require client-side work; separate content, client compatibility and policy boundaries. No actual race code or client asset payload in this conceptual chat.

## Recovered narrative artifacts

Substantive user/assistant contract messages as retrieved (routine continuation acknowledgements remain in source). Historical semantics and revisions are preserved. No implementation promoted.

### Message 1 — User
Raw mapping node: `75294677-c121-4fe9-b905-f108ec4ca242`.

🧬 Cata Races (WOTLK)
README‑Ready Summary
Cata Races (WOTLK) is an implementation mod that enables Cataclysm races (Worgen and Goblin) to function correctly within a WOTLK server environment.

It focuses exclusively on mechanics, visuals, and race‑specific behavior required for parity, while remaining fully decoupled from race/class permission rules and server policy.

Scope + Boundaries (Opening Chat Message)
Scope

Worgen and Goblin race implementation

Models, transforms, racials

Starting experiences

Required Cataclysm‑era mechanics emulated in WOTLK

Explicitly Out of Scope

Race/class permission decisions

Faction policy

Difficulty tuning

AI behavior

Rule enforcement

This mod defines how races work, not who may use them.

---

### Message 2 — Assistant
Raw mapping node: `5e0ff504-b12d-4139-8928-0dd4376e7c13`.

Below is a clean, README-ready version with tightened language, explicit boundaries, and consistent architectural framing aligned with the ExosWoW ecosystem.

---

# 🧬 Cata Races (WOTLK)

## README-Ready Summary

**Cata Races (WOTLK)** is an implementation-only mod that enables **Cataclysm races (Worgen and Goblin)** to function correctly within a **WOTLK server environment**.

This mod provides full mechanical, visual, and behavioral parity required for these races to operate as first-class citizens in WOTLK, while remaining **fully decoupled from race/class permissions, faction policy, and server rules**.

It defines **how these races work**, never **who is allowed to use them**.

---

## Scope & Boundaries  
*(Opening Chat Message)*

### In Scope

- Worgen and Goblin race implementation  
- Race models, forms, and transformations  
- Racial abilities and passives  
- Starting zones and introductory experiences  
- Emulation of required Cataclysm-era mechanics within WOTLK constraints  
- Client/server compatibility shims necessary for correct behavior  

---

### Explicitly Out of Scope

- Race or class permission decisions  
- Faction assignment or policy  
- Difficulty or balance tuning  
- AI behavior or encounter logic  
- Rule enforcement or eligibility checks  

---

## Architectural Principle

This mod is **purely mechanical and visual**.

All permissioning, eligibility, and enforcement decisions are the responsibility of **policy and enforcement layers elsewhere in the ecosystem**.  
No assumptions are made about server rules, custom races, or progression models.

---

## Design Contract

- **Implements behavior, not policy**  
- **Consumes authoritative state, never invents it**  
- **May be enabled or disabled without affecting governance logic**  
- **Safe to compose with custom race/class systems and rule engines**  

---

If you want, the next logical step would be to add a short **“Integration Expectations”** section (e.g., what other mods must provide: CSA facts, spawn hooks, policy decisions), but as written, this is conceptually complete and README-clean.

---

### Message 3 — User
Raw mapping node: `0b9ce3ff-c072-4be0-8987-059d0a7cb3f8`.

🧭 Final Carry‑Forward Summary (Optional Footer)
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA → PEF → Unified Races / Classes → Cata Races → IBS → ABG

---

### Message 4 — User
Raw mapping node: `bbb219bf-a528-499c-b64c-58da569e8ded`.

## 🔒 GOVERNANCE CONTEXT — EXOSWOW ULTIMATE MOD ECOSYSTEM (LOCKED)

This component operates under the ExosWoW Ultimate Mod Ecosystem
Project Index (IMMUTABLE ONCE LOCKED).

Authoritative Architecture Stack:
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA → PEF → Policy → Cata Races → IBS → ABG

GLOBAL NON-NEGOTIABLES (ACKNOWLEDGED BY THIS CHAT):

1. Authority Gradient (LOCKED)
- Cata Races consumes facts from CSA.
- Cata Races MAY receive enforcement outcomes from PEF.
- Cata Races MUST NOT define policy or enforce rules independently.
- Cata Races MUST NOT depend on behavior (IBS) or tuning (ABG).

2. Standalone + Additive Integration (LOCKED)
- Cata Races MUST be fully useful as a standalone content mod.
- In standalone mode, Cata race functionality operates using
  conservative, non-assumptive defaults.
- Integration with policy (Unified Races / Classes) and PEF is
  explicit, additive, and contract-based.

3. No Reach-In Rule (LOCKED)
- Cata Races MUST NOT read or mutate internal state of other mods.
- Cata Races exposes content functionality only through published
  content interfaces and hooks.

4. Enforcement Prohibition (LOCKED)
- Cata Races implements race mechanics, visuals, and gameplay content.
- It MUST NOT:
  - decide permission
  - bypass PEF
  - apply policy outcomes directly
- All allow/deny/modify decisions flow through PEF when present.

5. Conservative-By-Default Posture (LOCKED)
- In absence of policy or enforcement, Cata Races defaults to the
  safest non-permissive behavior appropriate to content.
- No implicit allowance or inference is permitted.

6. Dependency Failure Policy (STRICT — LOCKED)
- HARD dependency missing/incompatible → this mod MUST refuse to load.
- OPTIONAL dependency missing/incompatible → operate in STANDALONE mode.
- Runtime dependency failure is prohibited.

7. Shared Dependency Manifest (LOCKED)
- All hard/optional dependencies and exported content hooks are declared
  via the shared manifest schema.
- Silent assumptions of policy, enforcement, or behavior presence
  are prohibited.

8. Index Governance (LOCKED)
- This chat is scoped strictly to content implementation.
- Global assumptions are not re-litigated here.
- Boundary violations are corrected immediately.

---

### Message 5 — Assistant
Raw mapping node: `7f765223-a958-4d46-ba8a-0ebd2168a776`.

✅ **Acknowledged. This governance context is internally consistent and lock-ready.**

Below is the **validated, final carry-forward footer** that correctly matches the governance text you just provided and the architectural role of **Cata Races** as a **content implementation mod**.

---

## 🧭 Final Carry-Forward Summary (LOCKED)

**Authoritative Architecture Stack**  
Facts → Enforcement → Rules → Content → Behavior → Tuning  

**Concrete Mod Chain**  
CSA → PEF → Policy → **Cata Races** → IBS → ABG

---

### Validation Notes (No Action Required)

- **Cata Races is correctly positioned at *Content***  
  - Below policy (Unified Races / Classes)  
  - Above behavior (IBS)  
  - Above tuning (ABG)

- **Authority Gradient is clean**
  - Consumes facts (CSA)
  - May receive enforcement outcomes (PEF)
  - Does **not** define or enforce rules

- **Standalone posture is conservative and non-permissive**
  - No implicit race allowance
  - No inference of policy presence
  - No bypass paths

- **Dependency policy is strict and unambiguous**
  - Hard vs optional dependencies clearly separated
  - Runtime dependency failure explicitly prohibited

- **Scope isolation is correct**
  - Content-only
  - No re-litigation of global governance
  - Boundary violations are explicitly disallowed

---

### Final Determination

✔ No questions  
✔ No suggestions  
✔ No corrections required  
✔ Nothing further to transfer to other chats  

This component is **conceptually complete and hardened**.  
You are clear to proceed to the **next chat** or to **code implementation** when ready.

---

### Message 6 — User
Raw mapping node: `bbb2190c-47b1-4d5a-9802-c687c4725c6d`.

## 🔒 OPTIONAL GAMEPLAY TUNING — ABG (LOCKED)

ABG (Auto-Balance Gameplay) provides optional, non-authoritative
gameplay tuning outputs.

Content and encounter systems MAY consume ABG outputs
only as bounded, advisory scaling parameters.

Content systems MAY:
- clamp ABG outputs to safe ranges
- ignore ABG outputs entirely
- override ABG outputs with content-local logic

Content systems MUST NOT:
- assume ABG presence for correctness, balance, or legality
- encode hard dependencies on ABG outputs
- persist ABG outputs as authoritative state

Removal or disablement of ABG MUST NOT invalidate
encounters, scripts, or progression.

---

### Message 7 — Assistant
Raw mapping node: `06f15da9-729a-4116-8466-8c9ecb283200`.

✅ **Acknowledged. This addendum is valid, consistent, and lock-ready.**

The **OPTIONAL GAMEPLAY TUNING — ABG** contract is correctly scoped and fully compatible with the previously locked governance for **Cata Races** and the wider ExosWoW architecture.

---

## Validation Summary (No Changes Required)

- **ABG is explicitly non-authoritative**
  - Outputs are advisory only
  - No persistence as authoritative state
  - No legality, permission, or correctness implications

- **Consumption rules are correctly bounded**
  - Content may clamp, ignore, or override ABG outputs
  - No assumptions of ABG presence
  - No hard or soft dependency leakage

- **Failure / removal semantics are correct**
  - ABG disablement does not invalidate content
  - No progression, script, or encounter breakage allowed

- **Authority gradient remains intact**
  - ABG remains strictly at *Tuning*
  - No upward influence into Content, Rules, Enforcement, or Facts

---

## Determination

✔ No questions  
✔ No suggestions  
✔ No conflicts with existing locks  
✔ Nothing to transfer to other chats  

This addendum is **conceptually complete** and may be treated as **LOCKED**.

---

## Fenced artifact index

