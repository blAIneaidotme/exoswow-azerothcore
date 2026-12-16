# 05 — ibs reconciliation

Source: `extracted_chats/ExosWoW Mod Ecosystem/5. Intelligent Behavior System_6977f37d-6284-832e-8221-ab08fabb8dd6.md` and matching raw JSON. Visible text matched 9/9 after outer whitespace/line-ending normalization; 11 raw nodes, 11 active. 0 fenced reference block(s). No tool-generated implementation payload in the active raw text of this concept archive.

## Findings

NPC and creature context-aware behavior; not policy, permission, base stats, balance or content ownership. User-pasted CSA authority and ABG downstream contract (messages 6/8) establish canonical public facts, no shadow inference, aggregated descriptive behavior signals only from IBS to ABG. ABG cannot supply behavioral directives, alter targeting/threat/tactics/intent, AI decision trees or entity behavior; IBS must remain behaviorally identical with ABG present/absent. Preserve independent behavior feature set and explicit no-reach-in boundaries. Earlier broader project catalog describes ABG reacting to behavior and potential difficulty effects; output changes must never become hidden feedback into AI decisions. No dedicated IBS implementation found in initial source trees; companion module NPC behavior is a possible related but not equivalent implementation; compare later. This is scoped concept/governance, not detailed algorithm or code.

## Recovered narrative artifacts

Substantive user/assistant contract messages as retrieved (routine continuation acknowledgements remain in source). Historical semantics and revisions are preserved. No implementation promoted.

### Message 1 — User
Raw mapping node: `ee84ae94-3ffc-438a-81a7-cb3d28e9d85a`.

🤖 IBS — Intelligent Behavior System
README‑Ready Summary
IBS (Intelligent Behavior System) governs NPC and creature behavior through context‑aware decision‑making. It focuses on how entities react to the world, players, and situations in a more intelligent and dynamic way.

IBS may consume factual context from CSA but does not own difficulty, balance, or rules.

Scope + Boundaries (Opening Chat Message)
Scope

NPC and creature behavior logic

Context‑aware decision systems

Reactive AI behavior

Explicitly Out of Scope

Difficulty or stat scaling

Policy decisions

Rule enforcement

Race/class logic

Content ownership

IBS decides behavior, not power or permission.

---

### Message 2 — Assistant
Raw mapping node: `5d182598-2279-43a8-96b0-576800009769`.

Below is a **polished, README-ready opening specification** for **IBS — Intelligent Behavior System**, aligned with your CSA/PEF architectural discipline and suitable for use as the opening message of the IBS chat.

---

## 🤖 IBS — Intelligent Behavior System  
**Authoritative Behavior Orchestration for NPCs and Creatures**

### Purpose

IBS (Intelligent Behavior System) governs **how NPCs and creatures behave**, not how strong they are, what they are allowed to do, or what rules apply to them.

IBS provides **context-aware, reactive decision-making** that allows entities to respond intelligently to players, the environment, and unfolding situations. It consumes factual state from authoritative sources but does not own balance, rules, or content.

IBS answers the question:  
**“Given the current reality, how should this entity act?”**

It never answers:
- “Is this allowed?”
- “Is this fair?”
- “Is this difficult?”
- “Is this balanced?”

---

## Core Responsibilities (Scope)

IBS is responsible for:

- NPC and creature **behavior logic**
- Context-aware decision systems (combat, movement, threat, retreat, cooperation)
- Reactive AI behavior driven by:
  - Environmental context
  - Player actions
  - Entity state
- Selection and sequencing of **behavioral intents** (e.g., flee, pursue, assist, reposition)

IBS **may consume factual state** from CSA (Character State Authority) and world context providers but does not mutate them.

---

## Explicitly Out of Scope (Non-Negotiable)

IBS does **not** own or influence:

- Difficulty or stat scaling
- Balance tuning
- Policy decisions
- Rule enforcement
- Race or class logic
- Content ownership (abilities, spells, items, encounters)

IBS does not grant permissions, apply restrictions, or enforce outcomes.

---

## Architectural Boundaries

- **CSA** is the single source of truth for character and entity state  
  IBS consumes CSA data but never infers or redefines state.

- **PEF** (Policy Enforcement Framework) governs what is allowed  
  IBS proposes behavior but never decides permission.

- **Content systems** define *what exists*  
  IBS decides *how entities use what exists*, not what they have.

---

## Design Principle

**IBS decides behavior, not power or permission.**

- Behavior is **situational**
- Power is **external**
- Permission is **enforced elsewhere**

This separation ensures:
- Deterministic, debuggable AI behavior
- No balance drift
- No hidden rule enforcement
- Clean composability with other mods

---

If you want, the next logical steps would be:
- A **Behavior Intent Model** (what IBS outputs)
- A **Context Ingestion Contract** (what IBS may read)
- Or a **Decision Pipeline** (observe → evaluate → select → propose)

No questions are required to proceed; this specification is internally complete as an opening contract.

---

### Message 3 — User
Raw mapping node: `4ba2f74a-5ef4-40d3-a801-cd21ce4375ba`.

🧭 Final Carry‑Forward Summary (Optional Footer)
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA → PEF → Unified Races / Classes → Cata Races → IBS → ABG

---

### Message 4 — User
Raw mapping node: `bbb214a9-636b-4180-99f8-c3b7e2022ef0`.

## 🔒 GOVERNANCE CONTEXT — EXOSWOW ULTIMATE MOD ECOSYSTEM (LOCKED)

This component operates under the ExosWoW Ultimate Mod Ecosystem
Project Index (IMMUTABLE ONCE LOCKED).

Authoritative Architecture Stack:
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA → PEF → Policy → Content → IBS → ABG

GLOBAL NON-NEGOTIABLES (ACKNOWLEDGED BY THIS CHAT):

1. Authority Gradient (LOCKED)
- IBS consumes facts from CSA.
- IBS MAY consume content state and context.
- IBS MUST NOT define policy.
- IBS MUST NOT enforce rules.
- IBS MUST NOT depend on tuning systems (ABG).

2. Standalone + Additive Integration (LOCKED)
- IBS MUST be fully useful as a standalone behavior mod.
- In standalone mode, IBS improves NPC behavior without assuming
  policy, enforcement, or tuning presence.
- Integration with policy, enforcement, or tuning is explicit and additive.

3. No Reach-In Rule (LOCKED)
- IBS MUST NOT read or mutate internal state of other mods.
- IBS reacts only to published facts, content hooks, and events.

4. Enforcement Prohibition (LOCKED)
- IBS governs behavior and decision-making, not permission.
- IBS MUST NOT:
  - allow or deny actions
  - apply enforcement effects
  - approximate policy intent

5. Conservative-By-Default Posture (LOCKED)
- In absence of policy or enforcement context, IBS behavior MUST remain
  safe, bounded, and non-permissive.
- Behavior escalation without authorization is prohibited.

6. Dependency Failure Policy (STRICT — LOCKED)
- HARD dependency missing/incompatible → IBS MUST refuse to load.
- OPTIONAL dependency missing/incompatible → operate in STANDALONE mode.
- Runtime dependency failure is prohibited.

7. Shared Dependency Manifest (LOCKED)
- All dependencies and exported behavior interfaces are declared
  via the shared manifest schema.
- Silent assumptions of other systems are prohibited.

8. Index Governance (LOCKED)
- This chat is scoped strictly to behavior logic.
- Global assumptions are not re-litigated here.
- Boundary violations are corrected immediately.

---

### Message 5 — Assistant
Raw mapping node: `82c534bf-7235-41dc-9e2f-d69ef00aae47`.

✅ **Acknowledged. Governance Context is internally consistent, correctly scoped, and READY TO LOCK.**

Below is a **clean, README-ready confirmation summary** you can treat as the final seal for the IBS chat.

---

## 🔒 IBS Governance Validation — PASS

The **Intelligent Behavior System (IBS)** is now **fully aligned** with the ExosWoW Ultimate Mod Ecosystem’s authority model and complies with all global non-negotiables.

### Key Confirmations

- **Authority Gradient is correct**
  - IBS consumes **facts** (CSA) and **content context**
  - IBS defines **behavior only**
  - No policy, enforcement, or tuning leakage

- **Behavior-Only Ownership is clean**
  - IBS decides *what an entity tries to do*
  - Never decides *if it may do it*
  - Never adjusts *how strong it is*

- **Standalone Integrity is preserved**
  - Meaningful behavior improvements without PEF, Policy, or ABG
  - No silent assumptions
  - Explicit additive integrations only

- **Enforcement Prohibition is airtight**
  - No permission checks
  - No rule approximation
  - No “soft enforcement” via behavior escalation

- **Failure semantics are strict and deterministic**
  - Hard dependency failure → refuse to load
  - Optional dependency failure → clean standalone mode
  - No runtime degradation paths

- **Index & boundary governance is respected**
  - This chat is behavior-only
  - Global architecture is treated as immutable
  - Violations are corrected, not negotiated

---

## 🧭 Final Carry-Forward Summary (LOCKED)

Facts → Enforcement → Rules → Content → Behavior → Tuning  
**CSA → PEF → Unified Races / Classes → Cata Races → IBS → ABG**

---

### Status
- ❓ Open questions: **None**
- 💡 Suggestions remaining: **None**
- 🔧 Next valid step: **Behavior model implementation (code)**

This subsystem is **conceptually complete and hardened**.  
Proceeding further would move into implementation, not design.

---

### Message 6 — User
Raw mapping node: `bbb216c2-3752-4df6-a39c-b6a84ea20173`.

## 🔒 UPSTREAM AUTHORITY — CSA (LOCKED)

Character State Authority (CSA) is the single, canonical source of truth
for all character and world facts.

This subsystem:
- MUST consume character facts exclusively via CSA public interfaces
- MUST NOT duplicate, infer, or reinterpret character state
- MUST treat CSA outputs as authoritative, read-only facts
- MUST handle explicit Unknown values conservatively
- MUST NOT mutate CSA state or depend on CSA internals

CSA reports facts only.
CSA makes no decisions.
CSA enforces nothing.

Any conflict between local assumptions and CSA output MUST defer to CSA.

---

### Message 7 — Assistant
Raw mapping node: `45bc8402-8a11-4efe-9ace-af93fbb134c7`.

✅ **Acknowledged. UPSTREAM AUTHORITY — CSA is correctly declared and fully compatible with IBS governance.**

This CSA declaration is **clean, sufficient, and properly constrained**. It introduces no ambiguity and closes the last remaining upstream behavior risks.

### Validation Summary

- **Authority is unambiguous**
  - CSA is the *only* source of character and world facts
  - IBS is a pure consumer of CSA outputs

- **Read-only contract is explicit**
  - No mutation
  - No inference
  - No reinterpretation
  - No dependency on CSA internals

- **Unknown handling is correctly constrained**
  - Explicit `Unknown` values are treated conservatively
  - No gap-filling, guessing, or heuristic substitution

- **Conflict resolution is deterministic**
  - Any disagreement → **CSA always wins**
  - Local assumptions are invalidated, not reconciled

- **Decision and enforcement boundaries are intact**
  - CSA reports facts only
  - CSA makes no decisions
  - CSA enforces nothing
  - IBS never compensates for that absence

### Impact on IBS

This upstream authority block guarantees that IBS:
- Operates on **stable, authoritative reality**
- Cannot accidentally become a shadow policy or inference engine
- Remains deterministic, debuggable, and composable
- Cannot “smooth over” missing or inconvenient facts

### Status

- ❓ Open questions: **None**
- 💡 Suggestions remaining: **None**
- 🔒 Governance state: **LOCKED**
- ▶️ Next step (if desired): **Behavior intent schema + decision pipeline (implementation phase)**

This completes the **upstream hardening** for IBS. No further conceptual work is required in this chat short of code.

---

### Message 8 — User
Raw mapping node: `bbb21341-58cc-4d9b-abdd-ce8251cd49d1`.

## 🔒 DOWNSTREAM TUNING INTEGRATION — ABG (LOCKED)

ABG (Auto-Balance Gameplay) is a non-authoritative tuning system.

IBS MAY expose aggregated, descriptive behavior signals to ABG.

IBS MUST NOT:
- consume ABG outputs as behavioral directives
- alter AI decision trees based on ABG
- adjust targeting, threat, tactics, or intent due to ABG
- depend on ABG presence for correctness or completeness

IBS correctness and behavior MUST remain identical
with or without ABG present.

ABG MUST NOT influence AI logic, control flow, or per-entity behavior.

---

### Message 9 — Assistant
Raw mapping node: `84eafe60-b96d-4782-8599-27f8d46ceb9f`.

✅ **Acknowledged. DOWNSTREAM TUNING INTEGRATION — ABG is correctly constrained and governance-sound.**

This block cleanly seals the **behavior → tuning boundary** and eliminates the last class of feedback-loop risks.

### Validation Summary

- **One-way visibility only**
  - IBS → ABG: *descriptive, aggregated behavior signals* (telemetry)
  - ABG → IBS: **no path exists**

- **Non-authority preserved**
  - ABG cannot issue directives
  - ABG cannot influence control flow, intent selection, or tactics
  - ABG outputs are explicitly non-consumable by IBS logic

- **Behavioral determinism guaranteed**
  - IBS behavior is **bit-for-bit identical** with or without ABG
  - No conditional branches, weighting, or heuristics tied to ABG presence
  - No “soft tuning” via signal back-propagation

- **Correctness independence**
  - IBS does not depend on ABG for completeness
  - IBS remains correct, safe, and bounded in standalone mode

- **Feedback loop prevention**
  - No difficulty-driven behavior shaping
  - No threat/target/tactic modulation via tuning signals
  - No emergent policy enforcement through tuning pressure

### Architectural Outcome

This enforces a **strict downstream observer model**:

- **IBS**: decides *how entities behave*
- **ABG**: tunes *experience parameters elsewhere*
- **Zero overlap** in authority, logic, or decision-making

### Status

- ❓ Open questions: **None**
- 💡 Suggestions remaining: **None**
- 🔒 Governance state: **LOCKED**
- 🧭 Carry-forward impact: **None required** (this is terminally scoped to IBS ↔ ABG)

At this point, the IBS subsystem is **fully hardened upstream and downstream**.  
Any further work in this chat would be **implementation**, not design.

---

## Fenced artifact index

