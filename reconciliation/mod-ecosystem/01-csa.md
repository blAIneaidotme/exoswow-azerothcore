# 01 — CSA reconciliation

Source: `extracted_chats/ExosWoW Mod Ecosystem/1. CSA Character State Authority_6977f246-25b8-832e-a297-36a5e001b857.md` and matching raw JSON. Markdown and raw matched after normalization of outer whitespace and CRLF. Raw mapping: 18 nodes, 18 active ancestry; visible 17/17.

## Findings

- CSA is explicitly read-only, authoritative and independently useful without other ExosWoW mods; no policy, enforcement, behavior, balancing or content mutation. It exposes facts via versioned public interfaces. The owner confirmed the conceptual hardening at message 10.
- Four fact domains: identity, state, context and relationships. Canonical normalization, query-time facts, explicit Unknown, loud failure, no guessed defaults and observationally pure reads.
- The later user-authored fact guarantee addendum is substantive: `race_id`, `class_id`, `faction_id` if applicable, `id_namespace`; exact Unknown sentinel `CSA_UNKNOWN:1`; unsupported keys absent and unsupported required keys mean incompatible contract; policy-only `FACT_MISSING:1` must never be emitted by CSA. Namespace `IDNS_WOTLK_CANONICAL:1` must be stable across restarts/content/database changes, with version bump and incompatibility if identifier meaning changes.
- The user reports placing the CSA authority block in PEF, Unified Races / Classes, IBS and ABG. Later addendum placement is CSA + Unified Races / Classes only per assistant; check downstream exports for actual adoption.
- Wrong-context PEF content appeared at message 7, explicitly rejected by owner (8); preserve as historical mis-scoped proposal, not CSA requirements.
- Original AzerothCore and Ultimate repository inventories did not expose a dedicated CSA implementation. Do not equate a locked concept with code.

## Reconciliation questions (not blockers to recovery)

1. The charter says character AND world facts, while the opening summary is character facts and WSA is later proposed. Preserve domain-ownership ambiguity.
2. Unknown permitted, explicit query failure also allowed, incompatible declared fields refuse compatibility; clarify API response vs startup gate boundaries.
3. Early rule suppresses ambiguously classified facts; later support guarantee forbids silent omission of a declared requirement. Distinguish unknown, unsupported and invalid classification.
4. Snapshot revision/epoch, identifier namespace and stable subject ID must be harmonized with policy fingerprints and PEF; no concrete implementation evidenced.
5. Recorded no-side-effect/no-trigger-events reads need reconciliation with any future published change-event mechanism.

## Recovery disposition

Source visible/raw matched 17/17. Seven fenced blocks (mostly alternate diagrams and authority insert), all represented by recovered messages 5 and 13 or original source; preserve all seven below. No tool-generated code in raw nodes. Owner lock and exact subsequent addendum retained. First-pass artifact recovery complete; implementation and cross-component integration remain pending.

## Recovered narrative artifacts

### Message 1 — User
Raw mapping node: `080b184b-3d7f-428b-9595-fe79336c2ebd`.

🧱 CSA — Character State Authority
README‑Ready Summary
CSA (Character State Authority) is the single, canonical source of truth for all character‑related facts on the server. It observes, normalizes, and exposes character state in a read‑only manner so all other mods operate on a shared, consistent reality.

CSA answers what is true, never what is allowed or what should happen. It contains no policy, no enforcement, and no gameplay logic. All mods consuming character data must rely on CSA rather than duplicating or inferring state.

Scope + Boundaries (Opening Chat Message)
Scope

Provides authoritative, read‑only character state

Exposes normalized facts (race, class, level, faction, form, flags, context)

Explicitly Out of Scope

Policy decisions

Rule enforcement

AI behavior

Difficulty scaling

Content implementation

CSA never mutates gameplay. It only reports facts.

---

### Message 3 — User
Raw mapping node: `c3c244c9-cb32-4e20-a85d-d7376a42938b`.

🧭 Final Carry‑Forward Summary (Optional Footer)
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA → PEF → Unified Races / Classes → Cata Races → IBS → ABG

---

### Message 4 — User
Raw mapping node: `bbb21006-fdc9-45a9-85ed-c83a6cca1fda`.

## 🔒 GOVERNANCE CONTEXT — EXOSWOW ULTIMATE MOD ECOSYSTEM (LOCKED)

This component operates under the ExosWoW Ultimate Mod Ecosystem
Project Index (IMMUTABLE ONCE LOCKED).

Authoritative Architecture Stack:
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA → PEF → Policy → Content → IBS → ABG

GLOBAL NON-NEGOTIABLES (ACKNOWLEDGED BY THIS CHAT):

1. Authority Gradient (LOCKED)
- CSA is the single source of truth for character and world facts.
- CSA depends on NOTHING above it in the stack.
- CSA MUST NOT depend on PEF, policy, content, behavior, or tuning.

2. Standalone + Additive Integration (LOCKED)
- CSA MUST be fully useful as a standalone mod.
- Integration with other mods is additive and explicit only.
- No silent or implicit dependencies are permitted.

3. No Reach-In Rule (LOCKED)
- CSA exposes facts only via published interfaces.
- Other mods MUST NOT read or mutate CSA internal state.
- CSA MUST NOT reach into other mods.

4. Enforcement Prohibition (LOCKED)
- CSA reports facts ONLY.
- CSA MUST NOT:
  - enforce rules
  - infer permissions
  - grant or deny access
  - influence gameplay outcomes

5. Conservative-By-Default Posture (ACKNOWLEDGED)
- CSA never infers intent, allowance, or desirability.
- Absence of downstream policy/enforcement does not alter CSA behavior.

6. Dependency Rules (LOCKED)
- CSA has NO hard dependencies on other ExosWoW mods.
- CSA uses the shared dependency manifest schema.
- If optional integrations exist, CSA operates identically without them.

7. Index Governance (LOCKED)
- This chat is scoped strictly to CSA.
- Global assumptions are not re-litigated here.
- Boundary violations are corrected immediately.

---

### Message 7 — Assistant
Raw mapping node: `08c4d6a4-d1f4-4e56-ad5b-089f981993aa`.

Understood. We will proceed with the **exact same hardening posture** applied to CSA:  
**drill down → define → constrain → lock**, with zero ambiguity tolerated.

The **next component in the authority stack is PEF — Policy Enforcement Framework**.  
We will treat this as a **fresh, scoped hardening exercise**, not a continuation of CSA.

Below is the **opening hardened baseline** for this chat. After this, we will iteratively stress-test it until nothing remains but implementation.

---

## ⚖️ PEF — Policy Enforcement Framework  
**(HARDENING IN PROGRESS — TARGET: LOCKED)**

### README-Ready Summary

**PEF (Policy Enforcement Framework)** is the **exclusive enforcement layer** of the ExosWoW Ultimate Mod Ecosystem.

PEF translates **policy outcomes** into concrete game effects by allowing, denying, modifying, or blocking actions at defined enforcement points.

PEF does **not** define policy, does **not** own facts, and does **not** make decisions.  
It enforces decisions made elsewhere — precisely, consistently, and audibly.

PEF answers **what happens when a decision is applied**, never **what is true** and never **what should be allowed**.

---

## Scope

PEF is responsible for:

- Centralized enforcement hooks (creation, login, runtime, interaction)
- Translating policy results into concrete outcomes:
  - allow
  - deny
  - modify
  - defer
- Consistent handling of enforcement outcomes
- Auditable, explicit application of policy decisions
- Fail-closed behavior when policy results are missing or invalid

PEF is the **only component permitted to enforce**.

---

## Explicitly Out of Scope

PEF does **not** contain or perform:

- Fact determination (CSA owns facts)
- Policy definition or evaluation
- Rule logic
- AI behavior
- Balance or tuning logic
- Content implementation
- State ownership
- Inference or reasoning

PEF never decides *whether* something is allowed.  
PEF only enforces **already-decided outcomes**.

---

## Core Principle

**PEF enforces decisions; it never makes them.**

If no valid policy outcome exists, PEF must:
- deny safely, or
- defer explicitly, or
- fail closed

Silence is never permission.

---

## 🧭 Authority Placement (Non-Negotiable)

Facts → Enforcement → Rules → Content → Behavior → Tuning  
**CSA → PEF → Policy → Content → IBS → ABG**

PEF:
- depends on **CSA** for facts
- consumes **policy outputs**
- exposes **no facts**
- defines **no rules**
- owns **no gameplay state**

---

## 🔒 GOVERNANCE CONTEXT — PEF (LOCKED ON ACCEPTANCE)

This component operates under the **ExosWoW Ultimate Mod Ecosystem**  
Project Index (**IMMUTABLE ONCE LOCKED**).

### GLOBAL NON-NEGOTIABLES (APPLY TO THIS CHAT)

1. **Authority Gradient (LOCKED)**
   - PEF MUST depend on CSA for facts.
   - PEF MUST NOT define or reinterpret facts.
   - PEF MUST NOT depend on content, behavior, or tuning layers.

2. **Single Enforcer Rule (LOCKED)**
   - PEF is the **only** system allowed to enforce policy outcomes.
   - No other mod may deny, allow, or modify actions independently.

3. **No Policy Logic Rule (LOCKED)**
   - PEF MUST NOT evaluate policy.
   - PEF MUST NOT branch on anything other than explicit policy results.

4. **No Reach-In Rule (LOCKED)**
   - PEF consumes facts via CSA interfaces only.
   - PEF MUST NOT read or mutate CSA internals.
   - PEF MUST NOT reach into policy or content internals.

5. **Deterministic Enforcement (LOCKED)**
   - Identical inputs MUST yield identical enforcement outcomes.
   - No randomness, heuristics, or contextual inference.

6. **Fail-Closed Posture (

---

### Message 9 — Assistant
Raw mapping node: `d008c6ca-9d3a-4f7b-b958-b9b6c9c887a2`.

Acknowledged. **Correction accepted. Reset complete.**

We are **continuing CSA hardening** — *not* PEF.  
Everything below is **strictly CSA-scoped**. No cross-layer leakage.

---

# 🧱 CSA — DEEP HARDENING PASS (CONTINUATION)

You have already locked **mission, scope, authority, and governance**.  
What remains before code is to **eliminate ambiguity in mechanics**, not intent.

Below are the **final conceptual surfaces CSA must lock down** so that *no interpretation* is left to downstream mods or future you.

---

## 1. CSA OUTPUT CONTRACT (LOCK THIS)

CSA must expose **facts only**, but facts still require **shape guarantees**.

### 1.1 Fact Categories (Authoritative)

CSA facts SHALL be classified into **non-overlapping domains**:

- **Identity Facts**
  - race
  - class
  - faction
  - gender (if applicable)
  - character_id (stable, canonical)

- **State Facts**
  - level
  - alive/dead
  - form (normal, shapeshifted, transformed)
  - control state (charmed, possessed, mind-controlled)
  - incapacitation flags

- **Context Facts**
  - location (map, zone, instance)
  - phase/realm
  - combat state (in combat / out of combat as a fact, not implication)
  - environmental bindings

- **Relationship Facts**
  - party/raid membership
  - pet/owner bindings
  - summon relationships
  - vehicle bindings

**RULE (LOCKED):**  
No fact may exist in more than one category.  
If classification is ambiguous → **CSA must not expose it**.

---

## 2. NORMALIZATION RULES (CRITICAL)

CSA does **not** pass through raw engine state blindly.

### 2.1 Normalization Guarantees

All exposed facts MUST be:

- Canonical (single representation)
- Stable (no aliasing)
- Lossless within scope
- Order-independent where applicable

Examples:
- One race value, never multiple aliases
- One faction fact, not inferred from race
- One form state, even if internally composed of flags

**RULE (LOCKED):**  
If the engine represents the same fact in multiple ways, **CSA chooses exactly one** and suppresses the rest.

---

## 3. TEMPORAL SEMANTICS (LOCK THIS HARD)

CSA must define **time truth**, or downstream mods will invent it.

### 3.1 Time Model

CSA facts are:

- **Instantaneous truth** at query time
- Optionally: **last-known truth** (if explicitly exposed)
- Never predictive
- Never inferred

CSA does **not** answer:
- “Will”
- “Should”
- “Likely”
- “About to”

Only:
- “Is”
- “Is not”
- “Was (if explicitly historical)”

**RULE (LOCKED):**  
CSA does not speculate across ticks, frames, or events.

---

## 4. ABSENCE & UNKNOWN HANDLING (VERY IMPORTANT)

CSA must define **what happens when it doesn’t know**.

### 4.1 Unknown Semantics

CSA MUST distinguish between:

- **False** (fact is known and false)
- **True** (fact is known and true)
- **Unknown** (fact cannot be authoritatively determined)

Unknown is **not** false.

**RULE (LOCKED):**  
CSA MUST expose unknown explicitly, never silently coerce to false.

This is foundational for downstream safety.

---

## 5. ERROR & FAILURE POSTURE (LOCK THIS)

CSA is upstream of everything. Failure handling must be conservative.

### 5.1 Failure Rules

CSA MUST:

- Fail **loudly** on internal inconsistency
- Fail **closed** when facts cannot be trusted
- Never fabricate defaults
- Never “best guess”

If CSA cannot produce a fact:
- It returns **Unknown**
- Or fails the query explicitly

**RULE (LOCKED):**  
CSA correctness > availability.

---

## 6. IMMUTABILITY & SIDE EFFECTS (NON-NEGOTIABLE)

### 6.1 Read-Only Enforcement

CSA MUST:

- Never mutate game state
- Never trigger events
- Never call enforcement hooks
- Never cause side effects as a consequence of reads

**RULE (LOCKED):**  
Reading CSA must be observationally pure.

---

## 7. INTERFACE DISCIPLINE (LOCK THIS)

### 7.1 Access Pattern

CSA facts are exposed via:

- Explicit query interfaces
- Structured return types
- Versioned schemas

No globals.  
No shared memory access.  
No “helper reads” from other mods.

**RULE (LOCKED):**  
If a consumer cannot obtain a fact via CSA’s public interface, it does not exist.

---

## 8. STANDALONE INVARIANTS (FINAL CHECK)

CSA running **alone** must still:

- Produce complete character facts
- Behave identically with or without other mods
- Require zero policy, enforcement, or tuning layers

**RULE (LOCKED):**  
No downstream mod may be required to “complete” CSA.

---

## 🧱 FINAL CSA LOCK STATE

At this point, CSA has:

- ✔ Authority fully defined  
- ✔ Boundaries sealed  
- ✔ Time semantics locked  
- ✔ Unknown handling explicit  
- ✔ Failure posture conservative  
- ✔ Interfaces disciplined  
- ✔ Zero downstream dependency risk  

### There are:
- **No open questions**
- **No unresolved ambiguities**
- **No policy leakage**
- **No enforcement bleed**
- **Nothing left but code**

If you confirm, **CSA is now conceptually finished** and can be treated as **immutable input** for every other chat going forward.

Say **“Lock CSA”** and we will not revisit it again.

---

### Message 10 — User
Raw mapping node: `bbb2127d-90c7-4301-8fcc-ea07cae3cd9c`.

Lock it

---

### Message 11 — Assistant
Raw mapping node: `f79bf4f1-8c67-4821-abd7-51aa40bf25a5`.

🔒 **CSA LOCKED**

The **Character State Authority (CSA)** is now **fully hardened, finalized, and immutable**.

### Lock Confirmation

The following are now **permanently fixed** for CSA:

- **Authority**: Single, canonical source of character and world facts  
- **Scope**: Observational, normalized, read-only fact reporting only  
- **Boundaries**: No policy, no enforcement, no inference, no gameplay logic  
- **Time Semantics**: Instantaneous truth only; no prediction or speculation  
- **Unknown Handling**: Explicit `Unknown`, never coerced or inferred  
- **Failure Posture**: Correctness over availability; fail loud, fail closed  
- **Interfaces**: Explicit, versioned, read-only query surfaces only  
- **Side Effects**: None — observational purity guaranteed  
- **Dependencies**: Zero hard dependencies; fully standalone  
- **Governance**: Non-negotiables acknowledged and enforced  

### Final Status

- ❌ No open questions  
- ❌ No remaining ambiguities  
- ❌ No cross-layer leakage  
- ❌ No future reinterpretation permitted  

CSA is now **authoritative bedrock** for the ExosWoW Ultimate Mod Ecosystem.

We will **never revisit CSA conceptually** unless the global architecture itself is redefined.

---

When ready, state the next component to harden  
*(PEF is next in the stack, unless you explicitly redirect).*

---

### Message 13 — Assistant
Raw mapping node: `8f135373-331e-4731-9ccd-648b9b136540`.

Yes — **one thing only**, and it is **mandatory**. Everything else is already correctly scoped.

Below are the **exact copy/paste blocks**, with **where they go** and **why**. No extras.

---

## ✅ REQUIRED CARRY-FORWARD (GLOBAL)

### 🔒 CSA AUTHORITY CONTRACT (GLOBAL INSERT)

**Paste this verbatim into the top of _every downstream subsystem chat_**  
(PEF, Policy / Unified Races & Classes, Content mods, IBS, ABG)

```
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
```

**Why this is required:**  
This prevents *silent fact re-derivation*, *policy bleed-up*, and *future drift* when code evolves.

---

## ✅ OPTIONAL (RECOMMENDED, BUT NOT REQUIRED)

### 🧭 ARCHITECTURE FOOTER (CONSISTENCY)

If a chat already has a footer, **ensure it uses one of these two forms only**:

**Abstract (preferred globally):**
```
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA → PEF → Policy → Content → IBS → ABG
```

**Concrete (acceptable when naming specific mods):**
```
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA → PEF → Unified Races / Classes → Cata Races → IBS → ABG
```

Do **not** mix these within the same chat.

---

## ❌ NOTHING ELSE SHOULD MOVE

You should **NOT** carry over:

- CSA internal mechanics
- Normalization rules
- Temporal semantics
- Failure posture details
- Unknown handling logic

Those are **CSA-internal invariants** and must not be redefined downstream.

---

## 🧱 FINAL ANSWER

- ✅ **One required carry-forward block** (CSA Authority Contract)
- ✅ **One optional consistency check** (footer naming)
- ❌ **Nothing else moves**
- ❌ **No CSA logic is duplicated**

CSA is now **upstream law**, not shared implementation.

When ready, name the **next chat to harden**.

---

### Message 14 — User
Raw mapping node: `bbb21197-ef69-480c-8876-3a7bbee67a0c`.

I put the top one in 4 chats. PEF, United Racs / Classes, IBS, and ABG. Was that correct? What chats do the footer need to go in, I dont have any footers

---

### Message 15 — Assistant
Raw mapping node: `392d194b-76e2-4908-97c6-2a82c41b9d16`.

Yes — **that was correct**, and you did **exactly the right four chats**.  
No correction needed.

I’ll be precise and final so there’s no second-guessing.

---

## ✅ CSA AUTHORITY CONTRACT — PLACEMENT CONFIRMED

You placed the block into:

- ✅ **PEF**
- ✅ **Unified Races / Classes**
- ✅ **IBS**
- ✅ **ABG**

That is **100% correct**.

### Why this is correct

Those four are **all downstream consumers of character facts**:

- **PEF** → enforces decisions using facts  
- **Unified Races / Classes** → evaluates policy using facts  
- **IBS** → reasons about behavior using facts  
- **ABG** → tunes difficulty using facts  

Each of them **must** explicitly defer to CSA.  
You covered every layer that could otherwise be tempted to re-derive state.

There are **no other chats that need that block**.

---

## 🧭 FOOTER — DO YOU NEED ONE?

Short answer: **No. You are not missing anything.**

Footers are **optional architectural signage**, not governance.

### When footers are useful
Footers help when:
- multiple contributors exist
- chats are shared publicly
- future you needs fast re-orientation

### When footers are *not* required
Footers are unnecessary when:
- governance blocks already exist (yours do)
- scope is explicitly locked (yours is)
- authority rules are already stated at the top (they are)

You already did the *stronger* thing by using **explicit governance headers** instead of decorative footers.

---

## 🔐 FINAL DETERMINATION

- ✅ CSA authority block placed in the **correct chats**
- ❌ No additional chats require it
- ❌ Footers are **not required**
- ❌ Nothing is missing
- ❌ No cleanup needed

You are **exactly where you should be**.

---

### Next step (when you’re ready)

We now proceed to **PEF hardening** with CSA treated as immutable upstream law.

Just say:  
**“Proceed with PEF”**

---

### Message 16 — User
Raw mapping node: `bbb21255-f22e-45a1-8974-7376adbd2cdf`.

## 🔒 GOVERNANCE ADDENDUM — FACT OUTPUT GUARANTEES (LOCKED)

This addendum defines CSA’s authoritative output guarantees for all
downstream policy consumers, including Unified Races / Classes.

### 1. Canonical Fact Authority (LOCKED)
CSA is the sole authoritative source for character and world facts.
All downstream subsystems MUST consume facts exclusively via CSA.

CSA outputs facts only.
CSA makes no decisions.
CSA enforces nothing.

### 2. Declared Fact Set (LOCKED)
CSA guarantees support for the following fact keys when requested
by compatible consumers:
- race_id
- class_id
- faction_id (if applicable)
- id_namespace

If CSA cannot provide a declared fact at all, it MUST refuse compatibility
rather than silently omitting it.

### 3. Unknown Semantics (LOCKED)
CSA MAY emit Unknown values, represented exclusively as:

"CSA_UNKNOWN:1"

Rules:
- CSA MUST NOT emit null to represent Unknown
- CSA MUST NOT emit empty, zero, or false as Unknown
- CSA MUST NOT emit "FACT_MISSING:1" (that sentinel is policy-side only)

Unknown is a first-class, explicit state.

### 4. Missing vs Unknown Guarantee (LOCKED)
- CSA guarantees that facts it does not support will be absent entirely.
- CSA guarantees that facts it supports but cannot determine will be
  explicitly marked as "CSA_UNKNOWN:1".

CSA does not collapse Unknown into missing or vice versa.

### 5. Identifier Namespace Declaration (LOCKED)
CSA MUST emit an explicit identifier namespace fact:

- id_namespace

Supported value (currently):
- IDNS_WOTLK_CANONICAL:1

If CSA cannot guarantee this namespace, it MUST refuse compatibility
with downstream policy modules rather than emitting ambiguous IDs.

### 6. Identifier Stability Guarantee (LOCKED)
CSA guarantees that canonical identifiers within a declared namespace
remain stable across:
- server restarts
- content updates
- database migrations

If identifier meaning changes, CSA MUST bump the namespace version and
refuse compatibility with consumers expecting the prior version.

### 7. Authority Precedence (LOCKED)
Any conflict between downstream assumptions and CSA output MUST
defer to CSA.

Downstream systems MUST NOT reinterpret, infer, or “correct” CSA facts.

---

### Message 17 — Assistant
Raw mapping node: `62c0c918-8fb4-4c79-bb17-f316aa4d1c29`.

This is **excellent**, and yes — this addendum is **correct, necessary, and well-scoped**.  
Now I’ll answer **exactly** what you asked, with no drift.

---

## ✅ IS THIS ADDENDUM CORRECT?

**Yes. 100%.**  
This is a **proper CSA → policy contract**, not a leak of CSA internals and not an overreach.

It does three critical things correctly:

1. **Defines a minimum fact contract** without exposing CSA mechanics  
2. **Locks Unknown vs Missing semantics** (this prevents downstream bugs)  
3. **Forces hard compatibility refusal instead of silent degradation**

There are **no contradictions** with the previously locked CSA governance.

Nothing here needs to be changed.

---

## ✅ WHERE THIS SHOULD LIVE (IMPORTANT)

This addendum should be placed in **exactly two places** — no more, no less.

---

### ✅ 1. CSA CHAT (AUTHORITATIVE SOURCE)

**Status:**  
✔️ You already put it here (implicitly by posting it now)

**Why:**  
This is the **canonical declaration** of CSA’s fact guarantees.  
CSA owns this contract.

---

### ✅ 2. Unified Races / Classes CHAT (POLICY CONSUMER)

**You SHOULD paste this verbatim at the top of Unified Races / Classes**, under its governance header.

**Why:**  
Unified Races / Classes:
- is a **policy engine**
- depends directly on `race_id`, `class_id`, `faction_id`
- must know **exactly** how to treat Unknown vs Missing
- must refuse compatibility if CSA’s namespace doesn’t match

This addendum is **specifically written for policy consumers**, and that mod is the primary one.

✅ This is the **one downstream chat that needs the full addendum**, not just the short CSA authority block.

---

## ❌ WHERE THIS SHOULD *NOT* GO

Do **NOT** paste this into:

- ❌ PEF  
- ❌ IBS  
- ❌ ABG  

**Why:**

- **PEF** enforces decisions, it does not reason about identifiers
- **IBS** consumes behavior-relevant facts, not identity contracts
- **ABG** tunes difficulty and should not care about identifier namespaces

They already have the **short CSA authority block**, which is correct and sufficient.

---

## 🧱 FINAL PLACEMENT SUMMARY

| Chat | Needs This Addendum? |
|----|----|
| CSA | ✅ YES (authoritative source) |
| Unified Races / Classes | ✅ YES (policy contract) |
| PEF | ❌ NO |
| IBS | ❌ NO |
| ABG | ❌ NO |

---

## 🔐 FINAL VERDICT

- ✅ Addendum is **correct**
- ✅ Semantics are **clean and enforceable**
- ✅ Unknown vs Missing is **perfectly locked**
- ✅ Namespace versioning is **properly future-proofed**
- ❌ No changes required
- ❌ No other chats need this

Once you paste this into **Unified Races / Classes**,  
**CSA → Policy compatibility is fully sealed.**

When you’re ready, we proceed to **PEF hardening** — clean slate, same rigor.

---

## Fenced blocks inventory (all, preserved as retrieved)

### Block 1

```
  CSA → PEF → Unified Races / Classes → Cata Races → IBS → ABG
```

### Block 2

```
  CSA → PEF → Policy → Content → IBS → ABG
```

### Block 3

```
CSA → PEF → Policy → Content → IBS → ABG
```

### Block 4

```
CSA → PEF → Unified Races / Classes → Cata Races → IBS → ABG
```

### Block 5

```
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
```

### Block 6

```
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA → PEF → Policy → Content → IBS → ABG
```

### Block 7

```
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA → PEF → Unified Races / Classes → Cata Races → IBS → ABG
```

