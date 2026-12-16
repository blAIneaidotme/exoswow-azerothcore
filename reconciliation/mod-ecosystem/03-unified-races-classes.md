# 03 — unified-races-classes reconciliation

Source: `extracted_chats/ExosWoW Mod Ecosystem/3. Unified Races _ Classes_6977f2d3-7cb8-8325-9f87-4bf6cf925528.md` and matching raw JSON. Visible text matched 40/40 after outer whitespace/line-ending normalization; 41 raw nodes, 41 active. 25 fenced reference block(s). No tool-generated implementation payload in the active raw text of this concept archive.

## Findings

Pure declarative policy (no enforcement or content). Owner explicitly selected JSON-only (14), strict distinction between missing and Unknown (18, option C), and literal named constants (27, option A). Ruleset `UnifiedRaceClassPolicySchema:1`, FactSet `UnifiedRaceClassFactSet:1`; exact typed closed keys and predicate AST, deny by default/conflict/unknown or missing required facts, stable canonical serialization/hash, explicit lifecycle points, revision binding and structured error distinct from DENY. Require CSA contract & canonical namespace, PEF optional consumer. Static startup ruleset with validated no-extra-key shape; controlled reload not enabled. Public exported interfaces QueryDecision, optional BatchQueryDecision, GetPolicyRevision, GetSchemaInfo; deterministic concurrency. Examples, ruleset and predicate shapes, manifest and response envelopes are historical references, not tested implementation. The two exported addenda (message 40) were independently located in CSA 16 and PEF 14.
  
Reconciliation flags: exact eval-point vocabulary `EVAL_CHARACTER_CREATE`, `EVAL_CHARACTER_LOGIN`, `EVAL_RACE_CHANGE`, `EVAL_CLASS_CHANGE` differs from PEF late proposed canonical list. Earlier ruleset shape disallows extra top-level keys; later constants explicitly extends the same schema v1; preserve version ambiguity. CSA owns canonical IDs, but example constants do not independently prove Worgen/Goblin IDs; content must supply compatible identifiers. Initial all-mod standalone ideal versus hard CSA dependency means standalone here means policy engine without PEF, not without CSA. Startup capability probe must agree with optional facts/missing sentinel. Owner-approved choices vs unconfirmed assistant defaults remain separate; compare PEF later addendum before implementation. Original mod_ultimate has documentation only; all examples are conceptual, not migrated runtime.

## Recovered narrative artifacts

Substantive user/assistant contract messages as retrieved (routine continuation acknowledgements remain in source). Historical semantics and revisions are preserved. No implementation promoted.

### Message 1 — User
Raw mapping node: `08c4148d-79d1-44ed-9663-40d1ca23e8ea`.

📜 Unified Races / Classes
README‑Ready Summary
Unified Races / Classes is a pure policy mod that defines which race and class combinations are allowed, under what conditions, and at which lifecycle points (creation, login, etc.).

This mod is declarative and rule‑based. It does not implement races, classes, or abilities, and it does not enforce decisions directly. It produces policy outcomes that are enforced elsewhere.

Scope + Boundaries (Opening Chat Message)
Scope

Race ↔ class availability rules

Faction policy

Creation and login validation policy

Explicitly Out of Scope

Models, spells, racials, or quests

Enforcement logic

AI behavior

Balance tuning

Content implementation

This mod defines permission, not functionality.

---

### Message 2 — Assistant
Raw mapping node: `04fe928e-8b7b-4386-b782-1b8e27556726`.

Below is a tightened, README-ready formulation that is consistent with the architectural principles you are applying across the ExosWoW ecosystem. It preserves your intent while making scope, authority, and non-responsibility unambiguous.

---

# 📜 Unified Races / Classes  
**Policy Authority Module**

## Overview

**Unified Races / Classes** is a **pure policy mod** that declaratively defines which **race ↔ class combinations** are permitted, under which conditions, and at which **character lifecycle points** (e.g., creation, login).

This module **does not implement gameplay content** and **does not enforce outcomes directly**. Instead, it evaluates policy rules and produces **authoritative policy decisions** that are enforced by downstream systems.

It answers only one question:

> *Is this race/class combination permitted under current policy and context?*

## Core Characteristics

- Declarative and rule-based  
- Read-only with respect to character state  
- Deterministic given identical inputs  
- No side effects, mutations, or enforcement  

This mod defines **permission**, not **functionality**.

---

## Scope

### In Scope

- Race ↔ class availability rules  
- Faction-based eligibility policy  
- Lifecycle-specific validation policy:
  - Character creation
  - Character login
  - Other explicitly declared evaluation points  

### Explicitly Out of Scope

- Models, spells, racials, or quests  
- Enforcement or corrective actions  
- AI behavior or decision-making  
- Balance tuning or progression logic  
- Content implementation of any kind  

---

## Architectural Role

- Consumes **authoritative character facts** (via CSA or equivalent)  
- Emits **policy outcomes** only  
- Delegates enforcement to centralized enforcement systems  
- Never mutates character data  
- Never infers state not explicitly provided  

If enforcement occurs inside this module, that is a **design violation**.

---

## Design Principle (Non-Negotiable)

> **Unified Races / Classes declares what is allowed.  
It does not decide what happens.**

All downstream behavior—blocking, messaging, correction, or fallback—is the responsibility of the appropriate enforcement layer.

---

If you want, the next logical hardening step would be to formalize:
- the policy output schema (e.g., ALLOWED / DENIED / CONDITIONALLY_ALLOWED), or  
- lifecycle-point semantics (what inputs are guaranteed at creation vs. login).

---

### Message 3 — User
Raw mapping node: `ddd7fe13-a500-48ab-a86f-277be4fe2ff8`.

🧭 Final Carry‑Forward Summary (Optional Footer)
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA → PEF → Unified Races / Classes → Cata Races → IBS → ABG

---

### Message 4 — User
Raw mapping node: `bbb21018-2c86-4ed1-b85c-9f7c98ff15a0`.

## 🔒 GOVERNANCE CONTEXT — EXOSWOW ULTIMATE MOD ECOSYSTEM (LOCKED)

This component operates under the ExosWoW Ultimate Mod Ecosystem
Project Index (IMMUTABLE ONCE LOCKED).

Authoritative Architecture Stack:
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA → PEF → Unified Races / Classes → Content → IBS → ABG

GLOBAL NON-NEGOTIABLES (ACKNOWLEDGED BY THIS CHAT):

1. Authority Gradient (LOCKED)
- This component consumes facts from CSA.
- This component produces policy decisions.
- This component MUST NOT enforce decisions.
- This component MUST NOT depend on content, behavior, or tuning mods.

2. Standalone + Additive Integration (LOCKED)
- Unified Races / Classes MUST be fully useful as a standalone policy mod.
- In absence of PEF, it may produce policy outcomes but MUST NOT
  attempt enforcement.
- Integration with PEF is explicit and additive.

3. No Reach-In Rule (LOCKED)
- This component MUST NOT read or mutate internal state of other mods.
- It exposes policy outcomes only via published decision contracts.

4. Enforcement Prohibition (LOCKED)
- This component defines what is allowed or disallowed.
- It MUST NOT:
  - apply effects
  - block actions
  - grant abilities
  - modify gameplay directly

5. Conservative-By-Default Posture (LOCKED)
- If required facts are missing or ambiguous, policy outcomes MUST
  default to conservative, non-permissive decisions.
- Policy inference or assumption is prohibited.

6. Dependency Failure Policy (STRICT — LOCKED)
- HARD dependency missing/incompatible → this mod MUST refuse to load.
- OPTIONAL dependency missing/incompatible → operate in STANDALONE mode.
- Runtime dependency failure is prohibited.

7. Shared Dependency Manifest (LOCKED)
- All dependencies and exported policy interfaces are declared explicitly
  via the shared manifest schema.
- Silent assumptions of enforcement or content presence are prohibited.

8. Index Governance (LOCKED)
- This chat is scoped strictly to policy definition.
- Global assumptions are not re-litigated here.
- Boundary violations are corrected immediately.

---

### Message 5 — Assistant
Raw mapping node: `845d6e6d-105f-4ad0-983a-65e2f69bd113`.

This is **correct, internally consistent, and lock-ready**.  
Only one **mechanical alignment fix** is required to keep the stack canonical across all chats.

---

## ✅ Required Correction (Purely Structural)

In the **Authoritative Architecture Stack**, replace the generic placeholder:

> `CSA → PEF → Unified Races / Classes → Content → IBS → ABG`

with the **explicit implementation layer name** you are already using everywhere else:

> **`CSA → PEF → Unified Races / Classes → Cata Races → IBS → ABG`**

Why this matters (non-negotiable consistency rule):
- “Content” is a **layer**, not a module.
- Unified Races / Classes must point to a **concrete content implementation**, not an abstract tier.
- You already standardized on **Cata Races (WOTLK)** as the first downstream consumer.

This is a naming precision fix only—no semantic changes.

---

## ✅ Everything Else: LOCKED AND CLEAN

Your governance block is solid and needs **no further additions** before code:

- Authority gradient is correctly enforced  
- Enforcement prohibition is explicit and airtight  
- Standalone + additive behavior is clearly defined  
- Conservative-by-default posture is unambiguous  
- Dependency failure policy is strict and deterministic  
- Manifest discipline is correctly mandated  
- Chat scope is properly constrained  

There are **no remaining ambiguities**, loopholes, or soft edges in this subsystem.

---

## 📎 Final Carry-Forward Footer (Canonical)

```
🧭 Final Carry-Forward Summary (LOCKED)
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA → PEF → Unified Races / Classes → Cata Races → IBS → ABG
```

---

### ✅ Status
**Unified Races / Classes — CONCEPTUALLY COMPLETE**  
Nothing further to question or harden short of implementation.

When ready, proceed to the next subsystem.

---

### Message 6 — User
Raw mapping node: `bbb21dac-d8c7-4b44-8454-16151164b896`.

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
Raw mapping node: `9a00d05a-5176-4049-be3c-187acf71c6a1`.

Locked, consistent, and correctly positioned as the upstream authority contract for Unified Races / Classes.

Only two small hardening tweaks I recommend (they don’t change meaning; they eliminate edge-case wiggle room you’ll otherwise fight in code reviews):

## 1) Clarify the “Unknown” contract as a first-class input state
Add one line that makes “Unknown” an explicit **value domain**, not an error condition:

- **Unknown is a valid CSA fact value and MUST NOT be treated as a missing field.**

This prevents accidental permissive behavior like “field absent → assume default.”

## 2) Forbid fallback-to-descriptive sources explicitly
Since your ecosystem already enforces “authoritative vs descriptive,” pin it here too so policy authors can’t “helpfully” read filenames, DB names, etc. when CSA is missing:

- **If CSA cannot provide a fact, this subsystem MUST NOT substitute descriptive data or heuristics.**

That’s it.

Everything else is already tight:
- No duplication / inference
- Read-only authority
- Conservative handling
- No CSA internals or mutation
- Explicit deferral on conflict

If you want a final paste-ready version with the two additions integrated, here it is:

```
## 🔒 UPSTREAM AUTHORITY — CSA (LOCKED)

Character State Authority (CSA) is the single, canonical source of truth
for all character and world facts.

This subsystem:
- MUST consume character facts exclusively via CSA public interfaces
- MUST NOT duplicate, infer, or reinterpret character state
- MUST treat CSA outputs as authoritative, read-only facts
- MUST handle explicit Unknown values conservatively
- Unknown is a valid CSA fact value and MUST NOT be treated as a missing field
- MUST NOT substitute descriptive data, heuristics, or defaults for missing/Unknown CSA facts
- MUST NOT mutate CSA state or depend on CSA internals

CSA reports facts only.
CSA makes no decisions.
CSA enforces nothing.

Any conflict between local assumptions and CSA output MUST defer to CSA.
```

---

### Message 9 — Assistant
Raw mapping node: `e691a519-7363-422f-a5bf-8423f5c97eb8`.

## 🔒 GOVERNANCE CONTEXT — EXOSWOW UNIFIED RACES / CLASSES (LOCKED)

This component operates under the ExosWoW Ultimate Mod Ecosystem  
Project Index (IMMUTABLE ONCE LOCKED).

Authoritative Architecture Stack:  
Facts → Enforcement → Rules → Content → Behavior → Tuning  
CSA → PEF → Unified Races / Classes → Cata Races → IBS → ABG

GLOBAL NON-NEGOTIABLES (ACKNOWLEDGED BY THIS CHAT):

1. Authority Gradient (LOCKED)
- Consumes facts from CSA only (public interfaces).
- Produces policy decisions only.
- MUST NOT enforce decisions.
- MUST NOT depend on content, behavior, or tuning mods.

2. Standalone + Additive Integration (LOCKED)
- Fully useful as a standalone policy mod.
- Without PEF, may emit outcomes but MUST NOT attempt enforcement.
- PEF integration is explicit and additive only.

3. No Reach-In Rule (LOCKED)
- MUST NOT read or mutate internal state of other mods.
- Exposes policy outcomes only via published decision contracts.

4. Enforcement Prohibition (LOCKED)
- Defines what is allowed or disallowed.
- MUST NOT: apply effects, block actions, grant abilities, modify gameplay.

5. Conservative-By-Default Posture (LOCKED)
- Missing/Unknown/ambiguous required facts → default non-permissive.
- No inference or assumptions.

6. Dependency Failure Policy (STRICT — LOCKED)
- HARD dependency missing/incompatible → refuse to load.
- OPTIONAL dependency missing/incompatible → STANDALONE mode.
- Runtime dependency failure is prohibited.

7. Shared Dependency Manifest (LOCKED)
- All dependencies + exported interfaces declared via shared manifest schema.
- No silent assumptions of enforcement or content presence.

8. Index Governance (LOCKED)
- Scoped strictly to policy definition.
- Boundary violations corrected immediately.

---

## 🔒 UPSTREAM AUTHORITY — CSA (LOCKED)

Character State Authority (CSA) is the single, canonical source of truth
for all character and world facts.

This subsystem:
- MUST consume character facts exclusively via CSA public interfaces
- MUST NOT duplicate, infer, or reinterpret character state
- MUST treat CSA outputs as authoritative, read-only facts
- MUST handle explicit Unknown values conservatively
- Unknown is a valid CSA fact value and MUST NOT be treated as a missing field
- MUST NOT substitute descriptive data, heuristics, or defaults for missing/Unknown CSA facts
- MUST NOT mutate CSA state or depend on CSA internals

CSA reports facts only.  
CSA makes no decisions.  
CSA enforces nothing.

Any conflict between local assumptions and CSA output MUST defer to CSA.

---

# Hardening Pack: Unified Races / Classes (LOCK-IN SET)

Below are the additional locks I recommend adding to make this subsystem “conceptually done” and implementable without ambiguity.

---

## 1) 🔒 Policy Output Contract (LOCKED)

This subsystem MUST expose a single, stable decision contract:

**Decision = { PERMIT | DENY | DEFER }**

- **PERMIT**: explicitly allowed by policy with no missing required facts.
- **DENY**: explicitly disallowed by policy OR conservative default due to missing/Unknown required facts.
- **DEFER**: reserved only for “policy not applicable” cases where a *different* policy mod is authoritative (rare; must be declared).

**Default MUST be DENY**, not DEFER.

This prevents “DEFER” from becoming a loophole.

---

## 2) 🔒 Lifecycle Evaluation Points (LOCKED)

All decisions MUST declare the **evaluation point**:

- `EVAL_CHARACTER_CREATE`
- `EVAL_CHARACTER_LOGIN`
- `EVAL_RACE_CHANGE` (if supported)
- `EVAL_CLASS_CHANGE` (if supported)

If an evaluation point is not supported, the subsystem MUST hard-fail at config load if referenced.

Each evaluation point must define:
- required facts
- optional facts
- what constitutes Unknown for each fact
- the conservative default

---

## 3) 🔒 Required Facts Matrix (LOCKED)

For each evaluation point, the policy MUST specify a **Required Facts Matrix**.

Example fields (you can trim/extend, but must be explicit):
- `race_id`
- `class_id`
- `faction_id` (or derivable from race, but if derived, derivation must be defined)
- `account_flags` / `entitlements`
- `server_ruleset_id`
- `realm_type` (PVP/RP/etc.) if relevant
- `character_level` (only if policy depends on it)

If the matrix marks a fact as **required** and CSA returns Unknown/missing → **DENY**.

No implicit required facts.

---

## 4) 🔒 Determinism Envelope for Policy Decisions (LOCKED)

Every produced decision MUST be reproducible given identical inputs.

Decision artifacts (or emitted results) MUST reference:
- `policy_revision_id` (hash of canonical ruleset)
- `eval_point`
- `fact_set_fingerprint` (hash of canonical fact inputs used)
- `ruleset_schema_version`
- `decision_contract_version`

If any element changes, it is a new decision evaluation.

---

## 5) 🔒 Canonical Rule Language (LOCKED)

Rules MUST be expressed in a canonical, deterministic representation:
- canonical serialization
- stable ordering
- no “first match wins” unless explicitly defined
- no dependency on iteration order of tables/maps

If you use precedence, define it explicitly:
- higher priority number wins
- ties are conflicts → DENY (conservative) unless a tie-break rule exists

---

## 6) 🔒 Conflict Semantics (LOCKED)

If multiple rules apply and yield incompatible outcomes:
- Outcome MUST be **DENY**
- Decision MUST include `conflict=true` and list the rule IDs involved

No silent resolution.

---

## 7) 🔒 Explainability Contract (LOCKED)

Every decision MUST optionally emit an explanation payload that is:
- non-authoritative
- derived solely from the rules and fact inputs used
- safe to display in UI/logs

Minimum:
- `matched_rules[]`
- `required_facts_missing[]`
- `unknown_facts[]`
- `conflict_rules[]` (if any)

Explanation MUST NOT include guesses or suggestions.

---

## 8) 🔒 Versioning + Compatibility (LOCKED)

- Ruleset schema version MUST be validated at load.
- Unknown schema version → hard fail.
- Decision contract version mismatch with consumer → hard fail OR explicit compatibility mode (must be declared).

No “best effort” parsing.

---

## 9) 🔒 Security / Anti-Bypass Posture (LOCKED)

This subsystem MUST assume:
- callers may be buggy or malicious
- decisions may be replayed out of context

Therefore:
- decisions MUST include the fact fingerprint and eval_point
- consumers MUST NOT treat a decision as valid if fact fingerprint doesn’t match current facts

(Policy module defines this requirement; PEF enforces it.)

---

## 10) 🔒 Standalone Mode Definition (LOCKED)

Standalone mode means:
- evaluate rules
- emit decisions
- emit explanations
- expose query API
- **no enforcement, no side effects**
- conservative defaults always apply

If CSA is unavailable or incompatible → this mod MUST refuse to load (hard dependency).

---

# ✅ Status Gate

If you accept the above locks, then Unified Races / Classes becomes:

- fully deterministic
- non-bypassable (when enforced by PEF)
- conservative by default
- schema/version disciplined
- explanation-safe
- implementable without ambiguity

If you want, next step is I will condense the above into a single **“LOCKED GOVERNANCE ADDENDUM — POLICY DECISION CONTRACT + RULESET SCHEMA”** paste block suitable to drop under your Governance Context section.

---

### Message 11 — Assistant
Raw mapping node: `a2e38760-2e1d-4516-873b-97b84a7d2017`.

Excellent. We are now past “principles” and into **mechanically binding contracts**.  
Below is the **next hardening layer**, written to be **paste-ready**, **non-ambiguous**, and **code-driving**.

Nothing here overlaps prior locks; this closes the remaining escape hatches.

---

# 🔒 LOCKED GOVERNANCE ADDENDUM  
## POLICY DECISION CONTRACT & RULESET SCHEMA  
**Unified Races / Classes**

This addendum is **authoritative**, **non-optional**, and **binding** for all implementations of this subsystem.

---

## 1️⃣ Policy Decision Contract (FINAL — LOCKED)

Unified Races / Classes MUST expose a **single decision interface**.

### Decision Enum (CLOSED SET)

```
PERMIT
DENY
DEFER
```

No other outcomes are allowed.  
String aliases, booleans, or inferred meanings are prohibited.

### Semantics

- **PERMIT**
  - Policy explicitly allows the race ↔ class combination
  - All required facts are present and non-Unknown
  - No conflicts exist

- **DENY**
  - Policy explicitly disallows the combination  
  - OR required facts are missing / Unknown  
  - OR rule conflicts exist  
  - OR conservative default is applied  

- **DEFER**
  - Policy is explicitly declared non-authoritative for this evaluation point
  - Another *named* policy module is authoritative
  - MUST be explicitly declared in ruleset metadata

**Default outcome is always DENY.**  
DEFER is never implicit.

---

## 2️⃣ Mandatory Decision Payload (LOCKED)

Every decision MUST emit the following payload:

```
decision
policy_revision_id
ruleset_schema_version
decision_contract_version
eval_point
fact_set_fingerprint
```

### Required Properties

- `policy_revision_id`
  - Hash of canonical serialized ruleset
- `fact_set_fingerprint`
  - Hash of canonical serialized CSA fact inputs actually consumed
- `eval_point`
  - One of the declared lifecycle points
- `decision_contract_version`
  - Must match consumer expectations or hard-fail

If any field is missing → decision is invalid.

---

## 3️⃣ Lifecycle Evaluation Points (CLOSED SET — LOCKED)

Only the following evaluation points are permitted:

```
EVAL_CHARACTER_CREATE
EVAL_CHARACTER_LOGIN
EVAL_RACE_CHANGE
EVAL_CLASS_CHANGE
```

Rules MUST explicitly declare which eval points they apply to.

If:
- a rule references an unknown eval point → hard fail at load
- a decision is requested for an unsupported eval point → DENY

No dynamic or string-based lifecycle points are allowed.

---

## 4️⃣ Required Facts Declaration (LOCKED)

For **each eval point**, the ruleset MUST declare:

```
required_facts[]
optional_facts[]
```

### Required Fact Rules

- Required facts MUST be explicitly listed
- If CSA returns Unknown or missing for a required fact → DENY
- Optional facts MUST NOT be silently upgraded to required

No implicit requirements.  
No fallback derivations unless explicitly defined in rules.

---

## 5️⃣ Fact Consumption Rules (LOCKED)

- Only facts declared in the Required / Optional matrix may be consumed
- Accessing undeclared facts is prohibited
- Derived facts MUST be explicitly defined and deterministic

If an undeclared fact is accessed → hard fail.

---

## 6️⃣ Canonical Rule Evaluation Order (LOCKED)

Rules MUST be evaluated using a deterministic algorithm:

- Canonical ordering
- Explicit priority values
- No iteration-order dependence
- No “first match wins” unless explicitly declared

### Conflict Handling

If multiple applicable rules produce incompatible outcomes:

- Outcome = **DENY**
- Conflict MUST be surfaced explicitly

Silent resolution is forbidden.

---

## 7️⃣ Conflict Disclosure Contract (LOCKED)

If a conflict occurs, the decision MUST include:

```
conflict = true
conflicting_rule_ids[]
```

Conflicts MUST NEVER downgrade to PERMIT.

---

## 8️⃣ Explainability Payload (NON-AUTHORITATIVE — LOCKED)

Explainability is optional but standardized.

If emitted, it MUST include only:

```
matched_rule_ids[]
missing_required_facts[]
unknown_facts[]
conflicting_rule_ids[]
```

Rules:
- Explanation is descriptive only
- MUST NOT suggest fixes, alternatives, or next steps
- MUST NOT override or reinterpret the decision

Consumers MUST treat explanations as non-authoritative.

---

## 9️⃣ Determinism Guarantee (LOCKED)

A decision is deterministic **iff** all of the following are identical:

- canonical ruleset
- policy_revision_id
- eval_point
- CSA fact values
- fact_set_fingerprint
- ruleset schema version
- decision contract version

Any change → new evaluation → new decision.

---

## 🔟 Standalone Mode Contract (LOCKED)

In Standalone Mode, Unified Races / Classes MUST:

- Load ruleset
- Validate schema
- Consume CSA facts
- Emit decisions + explanations
- Perform no enforcement
- Produce conservative outcomes

If CSA is unavailable or incompatible → hard fail.

---

# ✅ STATUS CHECK

At this point, Unified Races / Classes is:

✔ Architecturally sealed  
✔ Deterministic  
✔ Conservative  
✔ Non-bypassable  
✔ Enforcement-isolated  
✔ Schema-governed  
✔ Code-ready  

There are **no remaining undefined semantics**.

---

## 🔜 Next Hardening Step (Choose Automatically)

The only remaining meaningful locks are:

1️⃣ **Ruleset Schema Definition (fields + validation rules)**  
2️⃣ **Canonical Serialization Format (JSON/YAML + ordering rules)**  
3️⃣ **PEF Consumption Contract (what PEF is allowed to do with decisions)**  

If you say nothing, I will proceed with **① Ruleset Schema Definition**, as that is the next required artifact before code.

You are in full control—but the system is now tight enough to build safely.

---

### Message 13 — Assistant
Raw mapping node: `73db879d-41e6-4021-a650-3723bbb412e4`.

## Step 1 — 🔒 Ruleset Schema Definition (LOCKED)

This step hardens the **actual ruleset format** Unified Races / Classes will load and evaluate. It eliminates “whatever format we feel like later” drift.

### 🔒 RULESET SCHEMA: `UnifiedRaceClassPolicySchema:1` (LOCKED)

A ruleset MUST be a single document with this top-level structure:

- `schema_version` **(required, exact string)**  
- `ruleset_id` **(required, human label, non-authoritative)**
- `authoritative_scope` **(required)**
- `eval_points` **(required)**
- `facts` **(required)**
- `rules` **(required, non-empty)**
- `defaults` **(required)**

No additional top-level keys are permitted unless the schema version increments.

---

### 1) Top-Level Fields (LOCKED)

**`schema_version`**  
- Required  
- Must equal: `UnifiedRaceClassPolicySchema:1`  
- Unknown value → hard fail

**`ruleset_id`**  
- Required string  
- Descriptive only (non-authoritative label)

**`authoritative_scope`**  
Required object:
- `module_name`: must equal `UnifiedRacesClasses`
- `decision_contract_version`: must equal the contract version used by consumers
- `defer_to_modules`: array of module names allowed to receive DEFER (usually empty)

**`eval_points`**  
Required object keyed by eval point name. Only these keys permitted:
- `EVAL_CHARACTER_CREATE`
- `EVAL_CHARACTER_LOGIN`
- `EVAL_RACE_CHANGE`
- `EVAL_CLASS_CHANGE`

Each eval point entry MUST declare:
- `enabled` (bool)
- `required_facts[]`
- `optional_facts[]`

**`facts`**  
Required object:
- `declared_facts[]`: closed list of fact names this ruleset may consume
- `derived_facts[]` (optional): deterministic derivations declared explicitly

**`rules`**  
Required array, must be non-empty.
Each rule must include:
- `rule_id` (string, unique)
- `priority` (int, higher wins)
- `applies_to_eval_points[]` (subset of allowed eval points)
- `when` (predicate expression)
- `then` (PERMIT | DENY | DEFER)

**`defaults`**  
Required object:
- `default_decision`: must be `DENY`
- `on_conflict`: must be `DENY`
- `on_missing_required_fact`: must be `DENY`
- `on_unknown_required_fact`: must be `DENY`

No permissive defaults are allowed.

---

### 2) Fact Name Vocabulary (LOCKED)

Facts MUST be referenced by stable names. Initial required set (you can expand later **only via schema bump**):

- `race_id` (required)
- `class_id` (required)
- `faction_id` (required unless explicitly derived)
- `account_flags` (optional)
- `entitlements` (optional)
- `realm_ruleset_id` (optional)
- `character_level` (optional)

If a rule references a fact not in `declared_facts[]` → hard fail.

If an eval point lists a required fact not in `declared_facts[]` → hard fail.

---

### 3) Predicate Language: Minimum Viable Deterministic Set (LOCKED)

To avoid inventing a Turing-complete rules DSL, predicates MUST be expressible using only:

- `all` / `any` (logical composition)
- `eq` / `neq`
- `in` / `not_in`
- `exists` (fact present & not Unknown)
- `is_unknown`
- integer comparisons only for integer facts: `lt` `lte` `gt` `gte`

No regex, no substring, no fuzzy matching, no “contains unless…”.

If you need more expressivity later: schema bump.

---

### 4) DEFER Restrictions (LOCKED)

A rule may only output **DEFER** if:

- `authoritative_scope.defer_to_modules[]` contains at least one module name
- The rule explicitly includes `defer_to_module: "<name>"`

Otherwise DEFER is invalid → hard fail at load.

(And as already locked: default is DENY.)

---

### 5) Rule Uniqueness + Ordering (LOCKED)

- `rule_id` must be unique
- `priority` must be an integer in a bounded range (recommend: -10000 to 10000)
- Evaluation ordering is:
  1. Filter rules by eval point
  2. Evaluate predicates
  3. Collect all applicable results
  4. If conflict → DENY + disclose conflict_rule_ids
  5. Else choose highest-priority rule outcome

Ties at highest priority with different outcomes → conflict → DENY.

---

### 6) Canonical Hash Input for `policy_revision_id` (LOCKED)

`policy_revision_id` MUST be computed from:

- canonical serialization of the ruleset document **excluding**:
  - `ruleset_id` (descriptive)
  - any comment fields (if present, should be forbidden anyway)

Everything else affects the hash.

Any change → new `policy_revision_id`.

---

## ✅ Output of This Step

If you accept this schema, you now have:
- a load-time validation target
- a deterministic evaluation model
- a precise contract for how policy revisions are hashed

---

## One Question (Required to Prevent Drift)

Do you want the ruleset file format to be **JSON only** (strict, canonical) or **YAML allowed** (human-friendly, but must canonicalize to JSON for hashing)?

If you don’t answer, I will lock it to **JSON only** for strictness.

---

### Message 14 — User
Raw mapping node: `bbb21397-15df-4e73-a7f1-2011007e69dc`.

Json

---

### Message 15 — Assistant
Raw mapping node: `609428c0-ef74-468e-94a4-f0e65ed970a9`.

## Step 2 — 🔒 Ruleset File Format: JSON Only (LOCKED)

You’ve chosen **JSON-only**. Good—this eliminates ambiguity and makes hashing/canonicalization straightforward.

### 🔒 FILE FORMAT RULES (LOCKED)

- Rulesets MUST be stored and loaded as **UTF-8 JSON**.
- No YAML, TOML, INI, or mixed formats.
- No comments.
- No duplicate keys (reject at parse).
- All numbers must be standard JSON numbers (no NaN/Infinity).

### 🔒 Canonicalization (LOCKED)

Before hashing or evaluation, the ruleset MUST be canonicalized:

- Object keys sorted lexicographically
- No insignificant whitespace
- Arrays preserve order (and order is semantically meaningful only where defined)
- Strings must remain byte-identical post UTF-8 encoding

`policy_revision_id` MUST be computed from **canonical JSON bytes** of the ruleset (with the previously locked exclusions, if any remain).

---

## Step 3 — 🔒 Concrete JSON Schema: “No Extra Keys” Validation (LOCKED)

To prevent “slip in extra knobs later,” lock strict schema validation:

### 🔒 VALIDATION RULE (LOCKED)

- Every JSON object in the ruleset MUST be validated with **additionalProperties = false** semantics.
- Unknown keys anywhere → hard fail at load.

This includes:
- top-level
- eval point entries
- rules
- predicates
- defaults
- derived facts (if used)

No soft parsing.

---

## Step 4 — 🔒 Predicate AST Shape (LOCKED)

To make rule evaluation deterministic and implementable without interpretation, predicates MUST use a closed AST form.

### Predicate Node Types (CLOSED SET)

Each `when` node MUST be exactly one of:

- `{ "all": [ <pred>, ... ] }`
- `{ "any": [ <pred>, ... ] }`
- `{ "eq":  { "fact": "<name>", "value": <literal> } }`
- `{ "neq": { "fact": "<name>", "value": <literal> } }`
- `{ "in":  { "fact": "<name>", "values": [<literal>, ...] } }`
- `{ "not_in": { "fact": "<name>", "values": [<literal>, ...] } }`
- `{ "exists": { "fact": "<name>" } }`
- `{ "is_unknown": { "fact": "<name>" } }`
- `{ "lt":  { "fact": "<name>", "value": <number> } }`
- `{ "lte": { "fact": "<name>", "value": <number> } }`
- `{ "gt":  { "fact": "<name>", "value": <number> } }`
- `{ "gte": { "fact": "<name>", "value": <number> } }`

### Literal Types (LOCKED)

`<literal>` is limited to:
- string
- number (integer preferred; decimals allowed only if the fact domain declares it)
- boolean
- null (only if the fact domain explicitly allows null; otherwise reject)

No nested objects as values.

### Structural Constraints (LOCKED)

- `all` and `any` arrays MUST be non-empty
- Predicate nodes MUST contain exactly one operator key
- Unknown operator key → hard fail
- Fact referenced must be in `facts.declared_facts[]` → hard fail

---

## Step 5 — 🔒 Rule Object Shape (LOCKED)

Each rule MUST be:

```
{
  "rule_id": "string",
  "priority": 0,
  "applies_to_eval_points": ["EVAL_CHARACTER_CREATE", ...],
  "when": <predicate>,
  "then": "PERMIT" | "DENY" | "DEFER",
  "defer_to_module": "string" (required iff then=DEFER)
}
```

Constraints:
- `rule_id` unique
- `priority` integer only
- `applies_to_eval_points` non-empty subset of allowed eval points
- `then=DEFER` requires `defer_to_module` and it MUST be in `authoritative_scope.defer_to_modules[]`
- `then != DEFER` forbids `defer_to_module` (hard fail if present)

---

## Step 6 — 🔒 Defaults Object Shape (LOCKED)

`defaults` MUST be exactly:

```
{
  "default_decision": "DENY",
  "on_conflict": "DENY",
  "on_missing_required_fact": "DENY",
  "on_unknown_required_fact": "DENY"
}
```

Any other value → hard fail.  
Any extra key → hard fail.

This prevents permissive drift.

---

## Step 7 — 🔒 Minimal Example Ruleset (LOCKED REFERENCE)

Here is a fully valid “Schema:1” example (for implementers/tests):

```json
{
  "schema_version": "UnifiedRaceClassPolicySchema:1",
  "ruleset_id": "baseline",
  "authoritative_scope": {
    "module_name": "UnifiedRacesClasses",
    "decision_contract_version": "DecisionContract:1",
    "defer_to_modules": []
  },
  "eval_points": {
    "EVAL_CHARACTER_CREATE": {
      "enabled": true,
      "required_facts": ["race_id", "class_id"],
      "optional_facts": ["faction_id"]
    },
    "EVAL_CHARACTER_LOGIN": {
      "enabled": true,
      "required_facts": ["race_id", "class_id"],
      "optional_facts": ["faction_id"]
    },
    "EVAL_RACE_CHANGE": {
      "enabled": false,
      "required_facts": ["race_id", "class_id"],
      "optional_facts": ["faction_id"]
    },
    "EVAL_CLASS_CHANGE": {
      "enabled": false,
      "required_facts": ["race_id", "class_id"],
      "optional_facts": ["faction_id"]
    }
  },
  "facts": {
    "declared_facts": ["race_id", "class_id", "faction_id"]
  },
  "rules": [
    {
      "rule_id": "deny_missing_faction_if_present",
      "priority": 10,
      "applies_to_eval_points": ["EVAL_CHARACTER_CREATE", "EVAL_CHARACTER_LOGIN"],
      "when": { "is_unknown": { "fact": "race_id" } },
      "then": "DENY"
    },
    {
      "rule_id": "default_deny",
      "priority": -1000,
      "applies_to_eval_points": ["EVAL_CHARACTER_CREATE", "EVAL_CHARACTER_LOGIN"],
      "when": { "all": [ { "exists": { "fact": "race_id" } }, { "exists": { "fact": "class_id" } } ] },
      "then": "DENY"
    }
  ],
  "defaults": {
    "default_decision": "DENY",
    "on_conflict": "DENY",
    "on_missing_required_fact": "DENY",
    "on_unknown_required_fact": "DENY"
  }
}
```

(Yes, the example still denies everything—because it’s a “safe baseline” scaffolding.)

---

## Step 8 — Next Lock: CSA Fact Input Contract (No Drift)

Next we harden exactly what the policy engine is allowed to accept as “facts,” including:
- Unknown representation
- type/domain rules
- fact fingerprint computation input set

Proceeding now.

---

### Message 17 — Assistant
Raw mapping node: `a5a4a36b-6452-4b6c-8266-b465ee611ab6`.

## Step 8 — 🔒 CSA Fact Input Contract (LOCKED)

This step prevents the most common policy drift bug: “we thought `race_id` meant X” / “Unknown came through as null sometimes” / “caller forgot a fact but we permitted anyway.”

Unified Races / Classes MUST treat CSA as authoritative and MUST accept facts only via a **strict, typed FactSet**.

---

# 🔒 FACTSET CONTRACT: `UnifiedRaceClassFactSet:1` (LOCKED)

A FactSet is the only allowable input to policy evaluation.

### 1) FactSet Envelope (LOCKED)

The evaluation function MUST accept exactly:

- `eval_point` (required; closed set already locked)
- `facts` (required; FactSet object)
- `caller_context` (optional; descriptive only; MUST NOT affect decision)

No other inputs are permitted.

---

## 2) FactSet Object Shape (LOCKED)

FactSet MUST be JSON with:

```
{
  "schema_version": "UnifiedRaceClassFactSet:1",
  "facts": { ... },
  "unknown_sentinel": "CSA_UNKNOWN:1"
}
```

### Hard rules
- `schema_version` must match exactly or hard fail
- `unknown_sentinel` must match exactly or hard fail
- `facts` must be an object with only declared fact keys (per ruleset)

No extra keys anywhere.

---

## 3) Unknown Semantics (LOCKED)

Unknown is **not** null. Unknown is **not** missing. Unknown is a first-class state.

### Representation (LOCKED)

- If a fact is Unknown, its value MUST be the exact string:
  - `"CSA_UNKNOWN:1"`

### Prohibitions
- `null` MUST NOT be used to represent Unknown
- missing fields MUST NOT be treated as Unknown
- empty string / 0 / false MUST NOT be treated as Unknown

### Conservative handling (LOCKED)
- Any required fact that is missing OR equals `"CSA_UNKNOWN:1"` → **DENY**
- Any optional fact that is missing OR Unknown → treat as “not available”; must not cause PERMIT

---

## 4) Fact Domains (LOCKED)

Each fact name has a declared domain enforced at runtime.

### Required baseline domains
- `race_id`: **int** (>= 1) OR `"CSA_UNKNOWN:1"`
- `class_id`: **int** (>= 1) OR `"CSA_UNKNOWN:1"`
- `faction_id`: **int** (>= 1) OR `"CSA_UNKNOWN:1"` (optional unless ruleset requires)
- `account_flags`: **array of strings** OR `"CSA_UNKNOWN:1"`
- `entitlements`: **array of strings** OR `"CSA_UNKNOWN:1"`
- `realm_ruleset_id`: **string** OR `"CSA_UNKNOWN:1"`
- `character_level`: **int** (>= 1) OR `"CSA_UNKNOWN:1"`

### Type enforcement (LOCKED)
- Wrong type → hard fail (not DENY)
  - Rationale: wrong type is a structural/caller bug; don’t silently “secure default” and hide it.

---

## 5) FactSet Completeness Checks (LOCKED)

Before any rule evaluation:

1. Validate FactSet schema_version
2. Validate unknown_sentinel
3. Validate all provided fact keys are declared by ruleset
4. Validate all required facts are present (key exists)
   - If missing required fact → **DENY** (not hard fail)
5. Validate provided values match domain
   - If domain/type mismatch → **hard fail**

This yields:
- Missing required facts → safe deny
- Malformed facts → hard fail (caller error)

---

## 6) Fact Consumption Boundary (LOCKED)

The policy engine MUST NOT access:
- any CSA data not included in the FactSet
- any descriptive metadata (names, templates, DBC text, etc.)
- any caller-provided extra “context” values

If implementers want additional facts, they must:
1) add them to `facts.declared_facts[]` in the ruleset, and  
2) add them to the FactSet domain list, and  
3) bump schema versions appropriately.

No informal additions.

---

## 7) Fact Fingerprint: `fact_set_fingerprint` (LOCKED)

The `fact_set_fingerprint` MUST be computed from canonical JSON bytes of:

```
{
  "schema_version": "UnifiedRaceClassFactSet:1",
  "eval_point": "<eval_point>",
  "facts": { ...only facts declared in ruleset, in canonical order... },
  "unknown_sentinel": "CSA_UNKNOWN:1"
}
```

Rules:
- include only fact keys declared in the ruleset (even if absent, if required they must be present; optional may be absent and thus not included unless you choose “include absent as missing marker”—see next step)
- canonical JSON sorting and no whitespace
- hash algorithm chosen elsewhere (but must be stable and declared)

---

## 8) One Decision-Driving Choice (LOCK REQUIRED)

For `fact_set_fingerprint`, do you want **optional missing facts** to be:
- **A)** omitted from the fingerprint entirely (absence not fingerprinted), or
- **B)** included explicitly as `"CSA_UNKNOWN:1"` (absence becomes a defined Unknown state), or
- **C)** included explicitly as `"MISSING:1"` sentinel distinct from Unknown?

If you do not choose, I will lock **C** because it is the strictest and most debuggable:
- Unknown (CSA knows it’s unknown) ≠ Missing (caller failed to supply).

Pick A/B/C.

---

### Message 18 — User
Raw mapping node: `bbb21a5c-6b46-4430-a3a6-48bb8fb185ed`.

C

---

### Message 19 — Assistant
Raw mapping node: `a403a3bc-d84f-4e29-ac55-61ac0dfced5d`.

Locked.

---

## Step 9 — 🔒 Missing vs Unknown Semantics (FINALIZED)

You chose **C**, which is the strictest and most defensible option. This closes a subtle but critical class of bugs.

### 🔒 SENTINELS (LOCKED)

Two distinct sentinel values now exist and are **not interchangeable**:

- **Unknown (CSA-provided)**  
  ```
  "CSA_UNKNOWN:1"
  ```

- **Missing (caller omission)**  
  ```
  "FACT_MISSING:1"
  ```

They mean different things and MUST be handled differently.

---

## Step 9.1 — 🔒 FactSet Normalization Rules (LOCKED)

Before evaluation or hashing, the engine MUST normalize the FactSet:

For every fact declared in `facts.declared_facts[]`:

- If the fact key is present:
  - Use its provided value (or `"CSA_UNKNOWN:1"`)
- If the fact key is absent:
  - Insert `"FACT_MISSING:1"`

After normalization:
- **No declared fact is absent**
- Every declared fact has exactly one value:
  - domain value
  - `"CSA_UNKNOWN:1"`
  - `"FACT_MISSING:1"`

No other values are permitted.

---

## Step 9.2 — 🔒 Required Fact Semantics (LOCKED)

For **required facts** at a given eval point:

| State            | Outcome |
|------------------|---------|
| Valid value      | Continue evaluation |
| `"CSA_UNKNOWN"`  | **DENY** |
| `"FACT_MISSING"` | **DENY** |

No distinction in outcome, but the distinction MUST be preserved in:
- explanation payload
- fact fingerprint

---

## Step 9.3 — 🔒 Optional Fact Semantics (LOCKED)

For **optional facts**:

| State            | Rule Evaluation |
|------------------|-----------------|
| Valid value      | May be used |
| `"CSA_UNKNOWN"`  | `exists` = false |
| `"FACT_MISSING"` | `exists` = false |

Rules MUST NOT treat optional Unknown or Missing as permissive.

---

## Step 9.4 — 🔒 Predicate Semantics with Missing/Unknown (LOCKED)

Predicate behavior is now fully defined:

- `exists(fact)`
  - true only if fact has a valid domain value
  - false if `"CSA_UNKNOWN"` or `"FACT_MISSING"`

- `is_unknown(fact)`
  - true only if value is `"CSA_UNKNOWN:1"`
  - false for valid value or `"FACT_MISSING"`

- Equality / comparisons (`eq`, `lt`, etc.)
  - If fact is `"CSA_UNKNOWN"` or `"FACT_MISSING"` → predicate evaluates **false**
  - No exception, no coercion

This guarantees:
- no accidental PERMIT due to missing data
- rules must explicitly guard for availability

---

## Step 9.5 — 🔒 Fact Fingerprint Construction (LOCKED)

The `fact_set_fingerprint` MUST be computed from the **normalized FactSet**, including:

- all declared facts
- explicit `"FACT_MISSING:1"` entries
- explicit `"CSA_UNKNOWN:1"` entries
- canonical key order

This guarantees:
- replay safety
- auditability
- no “same decision from different inputs” ambiguity

---

## Step 9.6 — 🔒 Explanation Payload Additions (LOCKED)

Explanation payload (if emitted) MUST include two separate lists:

```
missing_required_facts[]
unknown_required_facts[]
```

Optional facts MAY be included similarly for diagnostics but MUST NOT affect decisions.

---

## Step 9.7 — 🔒 Hard-Fail Conditions (LOCKED)

The engine MUST hard-fail (not DENY) if:

- A fact value equals neither:
  - declared domain value
  - `"CSA_UNKNOWN:1"`
  - `"FACT_MISSING:1"`
- A rule attempts to compare against `"FACT_MISSING:1"` or `"CSA_UNKNOWN:1"` explicitly
- A predicate references a fact not declared in the ruleset

These are structural bugs, not policy outcomes.

---

## ✅ STATUS CHECK

At this point, **Fact handling is fully sealed**:

✔ Missing ≠ Unknown  
✔ Conservative defaults enforced  
✔ Deterministic fingerprints  
✔ Predicate behavior fully defined  
✔ No silent coercions  

There are **no remaining ambiguities** around input facts.

---

## Step 10 — 🔒 Policy Engine Failure Modes & Stop Conditions

Next we lock:
- when the engine must **DENY**
- when it must **hard fail**
- when it must **refuse to load**
- what constitutes a **structural violation vs policy outcome**

Proceeding unless you object.

---

### Message 21 — Assistant
Raw mapping node: `c3038c97-d0c5-440f-b96c-0d24c58f7867`.

## Step 10 — 🔒 Failure Modes, Load Gates, and Structural Stop Conditions (LOCKED)

This step makes the subsystem *operationally safe*: it prevents silent degradation, partial loads, permissive “best effort,” and runtime ambiguity.

---

# 🔒 FAILURE MODE CLASSES (LOCKED)

Unified Races / Classes MUST classify every non-happy-path condition into exactly one of:

1) **REFUSE_TO_LOAD** (hard dependency / schema / integrity failure)  
2) **HARD_FAIL_EVALUATION** (structural caller/contract violation)  
3) **DENY_DECISION** (valid evaluation with conservative denial)

No other error categories are permitted.

---

## 10.1 — REFUSE_TO_LOAD Conditions (LOCKED)

This mod MUST refuse to load if any of the following are true:

### A) Upstream Hard Dependency Failures
- CSA is missing, incompatible, or does not provide required public interfaces
- CSA contract version mismatch (if versioned)

### B) Ruleset Load/Integrity Failures
- Ruleset file missing
- Ruleset JSON parse error
- Duplicate JSON keys detected
- `schema_version` mismatch or unsupported
- Any unknown key anywhere (strict schema)
- Any invalid rule object shape
- Any invalid predicate AST node
- Any invalid domain declaration or undeclared fact reference
- `defaults.*` not exactly DENY as locked
- Any DEFER rule without valid `defer_to_modules` + `defer_to_module`

### C) Determinism / Hashing Preconditions Failures
- Canonicalization function unavailable
- Hash function unavailable or not the declared algorithm
- `policy_revision_id` cannot be computed deterministically

**REFUSE_TO_LOAD means:**
- module does not register itself
- exports no API
- logs a single clear fatal reason
- does not attempt fallback modes beyond those explicitly allowed (Standalone still requires CSA)

---

## 10.2 — HARD_FAIL_EVALUATION Conditions (LOCKED)

The engine MUST hard-fail the *specific evaluation request* (not the whole mod) if:

### A) Caller Contract Violations
- FactSet `schema_version` mismatch
- `unknown_sentinel` mismatch
- eval_point not in the closed set
- eval_point disabled but request is made (see 10.4 for decision alternative; pick one below)

### B) Fact Structural Failures
- Fact includes value of wrong type (domain mismatch)
- Fact includes unrecognized sentinel
- Fact contains NaN/Infinity or otherwise non-JSON numeric edge cases
- Fact includes fact keys not declared in ruleset (before normalization)

### C) Rule Engine Structural Failures
- Predicate references undeclared fact (should be caught at load; but if reached, hard fail)
- Predicate node malformed at runtime
- Multiple operator keys in one predicate node
- Non-deterministic evaluation detected (e.g., iteration order leak)

**HARD_FAIL_EVALUATION means:**
- no PERMIT/DENY/DEFER is emitted as a normal decision
- returns an explicit structural error response to caller
- MUST NOT be treated as “DENY” silently by consumers (they may DENY, but must record structural fail)

---

## 10.3 — DENY_DECISION Conditions (LOCKED)

The engine MUST return **DENY** (valid decision, not an error) when:

- Any required fact is `"CSA_UNKNOWN:1"` or `"FACT_MISSING:1"`
- Rules evaluate to a disallow outcome
- No PERMIT rule matches
- A conflict exists between applicable rules
- The ruleset explicitly states denial for the combination
- Conservative defaults apply for any reason not classified as structural failure

DENY decisions MUST still emit:
- `policy_revision_id`
- `eval_point`
- `fact_set_fingerprint`
- explanation fields if enabled

---

## 10.4 — Disabled Eval Points: Lock the Behavior (REQUIRED CHOICE)

When an eval point is **disabled** in the ruleset and a caller requests evaluation anyway, choose **exactly one** behavior:

- **Option 1 (Strict): HARD_FAIL_EVALUATION**  
  Rationale: caller is violating contract; safest for dev.

- **Option 2 (Operational): DENY_DECISION**  
  Rationale: safe in prod; avoids outages from callers.

Given your stated preference (“strictness over convenience”), I recommend **Option 1**.

### ✅ Locked Default (unless you override now)
**Disabled eval point request → HARD_FAIL_EVALUATION**

---

## 10.5 — Decision vs Error Response Shapes (LOCKED)

To prevent consumers from confusing a hard-fail with a denial:

### Decision Response MUST be:
```
{
  "type": "decision",
  "decision": "PERMIT|DENY|DEFER",
  "policy_revision_id": "...",
  "ruleset_schema_version": "...",
  "decision_contract_version": "...",
  "eval_point": "...",
  "fact_set_fingerprint": "...",
  "explain": { ... } (optional)
}
```

### Error Response MUST be:
```
{
  "type": "error",
  "error_class": "REFUSE_TO_LOAD|HARD_FAIL_EVALUATION",
  "error_code": "...",
  "error_message": "...",
  "eval_point": "..." (if applicable),
  "fact_set_fingerprint": "..." (if available)
}
```

No other shapes permitted.

---

## 10.6 — Logging Discipline (LOCKED)

- REFUSE_TO_LOAD: one fatal log line + optional structured payload (no spam)
- HARD_FAIL_EVALUATION: one error log line with `error_code`, `eval_point`, and fingerprint if available
- DENY_DECISION: optionally log at debug/info; MUST NOT log as error

No secrets in logs. No dumping entire FactSet unless explicitly enabled.

---

## Step 10 Status

At this point, the subsystem has a complete **operational safety contract**:
- load gates
- runtime structural error separation
- conservative denials
- deterministic response shapes

---

## Step 11 — 🔒 PEF Consumption Contract (Policy→Enforcement Interface)

Next we lock exactly what PEF can and cannot do with these decisions:
- replay protection using `fact_set_fingerprint`
- rejection of stale decisions
- enforcement-time audit requirements

Proceeding.

---

### Message 23 — Assistant
Raw mapping node: `b09f274e-fbd1-4239-ad32-0d25c4637826`.

## Step 11 — 🔒 PEF Consumption Contract (LOCKED)
**Policy → Enforcement Interface for Unified Races / Classes**

This step prevents bypass, replay, and “PEF interpreted policy differently.” Policy emits; PEF enforces—*but only under strict conditions.*

---

# 🔒 CONTRACT PRINCIPLE (LOCKED)

PEF MUST treat Unified Races / Classes outputs as **authoritative policy decisions**, but MUST also treat them as **context-bound** and **non-replayable** unless the context matches exactly.

Unified Races / Classes MUST include the fields required for PEF to enforce safely; PEF MUST reject decisions missing them.

---

## 11.1 — Required Fields for Enforcement Use (LOCKED)

PEF MUST NOT enforce a decision unless all are present:

- `type == "decision"`
- `decision_contract_version` matches what PEF supports
- `policy_revision_id` present
- `ruleset_schema_version` present and supported
- `eval_point` present and supported
- `fact_set_fingerprint` present
- `decision` in {PERMIT, DENY, DEFER}

If any missing or mismatch → PEF must treat as **invalid** and deny/stop (per PEF rules), never “best effort.”

---

## 11.2 — Replay Protection (LOCKED)

PEF MUST compute (or request) a **fresh FactSet** from CSA at enforcement time, normalize it, and compute the current `fact_set_fingerprint_current`.

PEF MUST compare:

- `fact_set_fingerprint_current` vs decision’s `fact_set_fingerprint`

### If mismatch
- The decision is **stale/invalid**
- PEF MUST NOT enforce PERMIT
- PEF MUST re-request a decision from Unified Races / Classes (preferred), or deny conservatively if policy is unavailable

No cached PERMIT decisions may be reused across differing fingerprints.

---

## 11.3 — Policy Revision Binding (LOCKED)

PEF MUST also verify that the `policy_revision_id` matches the currently loaded/active policy revision for Unified Races / Classes.

If policy revision differs:
- prior decisions are invalid
- PEF MUST re-evaluate

This prevents “allowed under old policy” leakage.

---

## 11.4 — DEFER Handling (LOCKED)

PEF MUST treat **DEFER** as:

- Not permitted to enforce PERMIT
- Not permitted to “assume allow”
- Requires explicit handoff to the named module (from `defer_to_module`) if present

If DEFER is returned and PEF cannot route to the specified authoritative module:
- outcome MUST be conservative **DENY** or **BLOCK** per PEF’s own enforcement governance
- never allow by default

DEFER is a non-permit state.

---

## 11.5 — Error Response Handling (LOCKED)

If Unified Races / Classes returns:

- `type: "error"` with `HARD_FAIL_EVALUATION`  
  → PEF MUST treat it as structural failure, record it, and enforce conservatively (deny/block).  
  It MUST NOT convert it into a normal “DENY decision” artifact.

If the mod is unavailable / refused to load:
- PEF MUST treat policy as unavailable and enforce conservatively (deny/block), according to PEF’s strict posture.

---

## 11.6 — Auditability Requirements (LOCKED)

Whenever PEF enforces an action based on a policy decision, it MUST record (at minimum):

- `policy_module = UnifiedRacesClasses`
- `decision`
- `eval_point`
- `policy_revision_id`
- `fact_set_fingerprint`
- `enforcement_event_id` (PEF-side)
- `timestamp`
- `subject_character_id` (or CSA stable identity token)

This is required for later dispute resolution.

---

## 11.7 — No Interpretation Rule (LOCKED)

PEF MUST NOT:
- reinterpret rules
- infer missing facts
- “fix” Unknown/Missing
- apply its own race/class logic

PEF consumes the decision as-is and enforces only based on:
- the decision enum
- freshness checks (fingerprint + policy revision)
- contract/version compatibility

That’s it.

---

## 11.8 — Standalone Implications (LOCKED)

If Unified Races / Classes is used without PEF:
- It still emits decisions
- It still provides fingerprints and policy_revision_id
- It still cannot enforce

Standalone mode does not relax any contract fields.

---

## ✅ Status

At this point:
- policy decisions are non-replayable without matching CSA facts
- enforcement cannot “interpret around” policy
- policy changes invalidate old permits
- DEFER cannot become a loophole

---

## Step 12 — 🔒 Race/Class Identifier Authority & Mapping Rules

Next we lock **what `race_id` and `class_id` actually are** (DBC IDs? internal enums? expansion-mixed IDs?), and how Cata Races (WOTLK) compatibility is handled without leaking “content knowledge” into policy.

This is the remaining major ambiguity that can derail implementation.

Proceeding.

---

### Message 25 — Assistant
Raw mapping node: `7e454b6f-953e-457b-9898-dde5c3d62101`.

## Step 12 — 🔒 Identifier Authority, Stability, and Mapping (LOCKED)
This step prevents the classic disaster: policy rules authored against one ID space while runtime uses another.

Unified Races / Classes is **rules**, not content. So it must not “know” implementation details—yet it still must reference stable identifiers. The only safe solution is: **CSA owns the canonical ID namespace** and exports it as facts.

---

# 🔒 CANONICAL IDENTIFIERS (LOCKED)

## 12.1 — Authority of `race_id` / `class_id` (LOCKED)

- `race_id` and `class_id` consumed by this subsystem MUST be **canonical identifiers provided by CSA**.
- This subsystem MUST NOT:
  - map display names to IDs
  - translate between expansion ID systems
  - consult DBC/DB tables directly
  - infer IDs from models, spells, quests, or content data

If mapping is required, that mapping belongs in CSA (facts layer) or in a dedicated mapping mod below Rules (but still Facts-layer output).

---

## 12.2 — Identifier Namespace Declaration (LOCKED)

CSA MUST declare the namespace used for these IDs. Unified Races / Classes MUST treat that declaration as authoritative.

Add a required CSA fact:

- `id_namespace` (string)

Required values (closed set for now):

- `IDNS_WOTLK_CANONICAL:1`

If CSA returns unknown/unsupported namespace:
- required fact missing/unknown → policy **DENY** (or hard fail if you prefer; see 12.6)

This avoids silently interpreting IDs incorrectly.

---

## 12.3 — Cata Races in WOTLK (LOCKED)

Unified Races / Classes MUST not special-case “Cata races.”  
Instead, CSA MUST expose `race_id` values that already include those races *in the same canonical namespace*.

Meaning:
- Policy rules may reference those `race_id` values normally.
- The fact that Cata Races mod implements them is irrelevant to policy.

Policy remains decoupled from content.

---

## 12.4 — Stable Identity Over Time (LOCKED)

The canonical namespace IDs MUST be stable across:
- server restarts
- content mod updates
- database migration
- policy revision changes

If a content upgrade reorders internal IDs, CSA must still output the same canonical IDs as before, or bump `id_namespace` version and force a compatibility break.

No silent remapping.

---

## 12.5 — Optional “Named Constants” for Human Authors (LOCKED)

To keep JSON rulesets authorable without embedding magic numbers everywhere:

Unified Races / Classes MAY support an optional `constants` block **inside the ruleset**, but it is **non-authoritative** and must resolve to literal IDs at load time.

If you include it, it must be:

- pure substitution (no computation)
- deterministic
- included in `policy_revision_id` hashing (so changing names changes revision)

Example shape (allowed only if we choose to enable it):
```
"constants": {
  "RACE_HUMAN": 1,
  "CLASS_WARRIOR": 1
}
```

But strictness note:
- This is optional; you can also forbid it completely and require literal ints.
- If allowed, rule predicates may use either literal ints or constants, but evaluation must use resolved ints.

**Recommendation (strict but usable): allow constants.**

If you do not want constants, say so now; otherwise I will lock them as permitted.

---

## 12.6 — Namespace Mismatch Handling (LOCKED DEFAULT)

If `id_namespace` is missing or Unknown:
- treat as missing required fact → **DENY**

If `id_namespace` is present but unsupported:
- **HARD_FAIL_EVALUATION** (structural incompatibility)

This split distinguishes “CSA didn’t provide” from “CSA provided incompatible.”

---

## Step 12 Decision (One Required Choice)

Do you want to allow the optional ruleset `constants` block for human-readable identifiers, or require literal numeric IDs only?

- **A)** Allow `constants` (recommended)
- **B)** No constants; literals only

If you don’t answer, I will lock **A** because it improves authoring without weakening determinism.

---

### Message 27 — User
Raw mapping node: `bbb21ee0-5d18-4a40-9770-a2d4c8d863fa`.

A

---

### Message 28 — Assistant
Raw mapping node: `103d14d5-ae67-44a7-9942-61f2a5ce0708`.

Locked: **A) constants allowed**.

---

## Step 12.7 — 🔒 Ruleset Constants Block (ALLOWED, LOCKED)

UnifiedRaceClassPolicySchema:1 MAY include an optional top-level:

```
"constants": { "<NAME>": <literal_int>, ... }
```

### Constraints (LOCKED)
- Keys MUST match: `^[A-Z0-9_]{2,64}$`
- Values MUST be integers `>= 1`
- No duplicate constant names
- No constant cycles (constants cannot reference other constants; only literals)
- A rule predicate MAY reference constants only where a literal int is permitted

### Canonicalization + Hashing (LOCKED)
- `constants` is part of the ruleset and therefore affects `policy_revision_id`
- Constants MUST be resolved at load-time into literals for evaluation, but the original constants block remains hash-relevant

### Failure policy (LOCKED)
- Unknown constant referenced → **REFUSE_TO_LOAD** (ruleset invalid)
- Constant value wrong type/range → **REFUSE_TO_LOAD**
- Constant defined but never used → allowed (no warning needed)

This preserves strictness while improving authoring.

---

# Step 13 — 🔒 Rule Authoring Guardrails (LOCKED)

Now we lock policy authoring so it can’t become a tangled, contradictory mess over time.

## 13.1 — Mandatory Baseline Rule Pattern (LOCKED)

Every ruleset MUST include at least one explicit **PERMIT** rule and one explicit **DENY** rule, each with:

- `applies_to_eval_points` covering all enabled eval points, OR
- separate per-eval-point equivalents

Rationale: prevents accidental “deny everything” deployments and makes intent explicit.

Failure: missing either → **REFUSE_TO_LOAD**

(You can still effectively deny everything, but you must do it explicitly and knowingly.)

---

## 13.2 — Rule ID Naming Convention (LOCKED)

`rule_id` MUST match:

- `^[a-z][a-z0-9_]{2,80}$`

No spaces, no hyphens, no uppercase.

Failure: invalid `rule_id` → **REFUSE_TO_LOAD**

---

## 13.3 — Priority Bands (LOCKED)

To prevent priority chaos, priorities MUST fall into defined bands:

- **9000–9999**: emergency/global deny (e.g., “unsupported namespace” *if expressed as rule*)
- **1000–8999**: explicit disallow rules (business constraints)
- **1–999**: explicit allow rules
- **-1 to -999**: informational denies / fallback denies
- **-1000**: terminal default deny rule (exactly one)

Ruleset MUST contain exactly one rule with `priority = -1000` and `then = DENY`.

Failure: violation → **REFUSE_TO_LOAD**

---

## 13.4 — Forbidden Constructs (LOCKED)

Rules MUST NOT:
- attempt to “permit on missing facts”
- use `is_unknown` to justify PERMIT
- use comparisons (`lt`, `gt`, etc.) on non-numeric facts
- reference `"CSA_UNKNOWN:1"` or `"FACT_MISSING:1"` as literal values

If any detected at load-time → **REFUSE_TO_LOAD**

---

## 13.5 — Coverage Requirements (LOCKED)

For each enabled eval point, the ruleset MUST guarantee:

- there exists at least one rule whose `applies_to_eval_points` includes it AND whose predicate can evaluate to true when required facts are present

This is a static “no-dead-eval-point” check to avoid nonsense configs.

If not satisfiable → **REFUSE_TO_LOAD**

(Implementation note later: this can be conservative—basic checks are fine.)

---

## Step 14 — 🔒 Minimal Authoring Example (Constants + Permit/Deny) (LOCKED REFERENCE)

```json
{
  "schema_version": "UnifiedRaceClassPolicySchema:1",
  "ruleset_id": "baseline_with_constants",
  "authoritative_scope": {
    "module_name": "UnifiedRacesClasses",
    "decision_contract_version": "DecisionContract:1",
    "defer_to_modules": []
  },
  "constants": {
    "RACE_HUMAN": 1,
    "CLASS_WARRIOR": 1
  },
  "eval_points": {
    "EVAL_CHARACTER_CREATE": {
      "enabled": true,
      "required_facts": ["id_namespace", "race_id", "class_id"],
      "optional_facts": ["faction_id"]
    },
    "EVAL_CHARACTER_LOGIN": {
      "enabled": true,
      "required_facts": ["id_namespace", "race_id", "class_id"],
      "optional_facts": ["faction_id"]
    },
    "EVAL_RACE_CHANGE": { "enabled": false, "required_facts": ["id_namespace","race_id","class_id"], "optional_facts": [] },
    "EVAL_CLASS_CHANGE": { "enabled": false, "required_facts": ["id_namespace","race_id","class_id"], "optional_facts": [] }
  },
  "facts": {
    "declared_facts": ["id_namespace", "race_id", "class_id", "faction_id"]
  },
  "rules": [
    {
      "rule_id": "permit_human_warrior",
      "priority": 100,
      "applies_to_eval_points": ["EVAL_CHARACTER_CREATE", "EVAL_CHARACTER_LOGIN"],
      "when": {
        "all": [
          { "eq": { "fact": "id_namespace", "value": "IDNS_WOTLK_CANONICAL:1" } },
          { "eq": { "fact": "race_id", "value": "RACE_HUMAN" } },
          { "eq": { "fact": "class_id", "value": "CLASS_WARRIOR" } }
        ]
      },
      "then": "PERMIT"
    },
    {
      "rule_id": "explicit_deny_example",
      "priority": 2000,
      "applies_to_eval_points": ["EVAL_CHARACTER_CREATE", "EVAL_CHARACTER_LOGIN"],
      "when": { "eq": { "fact": "race_id", "value": 9999 } },
      "then": "DENY"
    },
    {
      "rule_id": "default_deny",
      "priority": -1000,
      "applies_to_eval_points": ["EVAL_CHARACTER_CREATE", "EVAL_CHARACTER_LOGIN"],
      "when": { "all": [ { "exists": { "fact": "race_id" } }, { "exists": { "fact": "class_id" } } ] },
      "then": "DENY"
    }
  ],
  "defaults": {
    "default_decision": "DENY",
    "on_conflict": "DENY",
    "on_missing_required_fact": "DENY",
    "on_unknown_required_fact": "DENY"
  }
}
```

(At evaluation time, constant tokens in predicate `value` fields resolve to integer literals.)

---

## Step 15 — 🔒 Remaining Hardening Area: Config & Hot-Reload Policy

Next we must lock:
- whether rulesets can be hot-reloaded
- what happens to in-flight decisions
- whether policy_revision_id changes are allowed without restart
- strict config validation & startup behavior

Proceeding.

---

### Message 30 — Assistant
Raw mapping node: `8cbae84d-92f4-4168-a513-8f2919b58d6c`.

## Step 15 — 🔒 Configuration, Hot-Reload, and Revision Transition Policy (LOCKED)

This step prevents “policy drift at runtime,” inconsistent enforcement, and hard-to-audit behavior.

---

# 15.1 — 🔒 Ruleset Loading Mode (LOCKED)

Unified Races / Classes MUST operate in one of two modes:

- **STATIC_LOAD (recommended/strict)**: ruleset loaded once at startup; changes require restart.
- **CONTROLLED_RELOAD**: ruleset may be reloaded only via explicit admin action and must be atomic.

### ✅ Locked Default
**STATIC_LOAD** (no hot reload).

Rationale: simplest determinism, auditability, and operational predictability.

---

# 15.2 — 🔒 Startup Load Gate (LOCKED)

On startup, the module MUST:

1) load ruleset JSON  
2) validate schema strictly (no extra keys)  
3) validate predicates + rule constraints  
4) validate declared facts and domains  
5) compute `policy_revision_id`  
6) register exported interfaces

If any step fails → **REFUSE_TO_LOAD** (as already locked).

No “start partially.”

---

# 15.3 — 🔒 Policy Revision Change Semantics (LOCKED)

Since we’re STATIC_LOAD:

- `policy_revision_id` MUST remain constant for the lifetime of the process.
- Any external change to the ruleset file while running MUST be ignored.
- No file watchers.
- No periodic refresh.

This prevents “policy changed mid-session” disputes.

---

# 15.4 — 🔒 Config Surface Area (LOCKED)

The module config must be minimal and deterministic.

Allowed config keys (closed set):

- `ruleset_path` (string, required)
- `enable_explanations` (bool, default false)
- `log_denies` (bool, default false)
- `max_explanation_rule_ids` (int, default 16, hard cap 64)

No other config keys permitted without bumping a `UnifiedRaceClassConfigSchema` version.

Any unknown config key → hard fail at load.

---

# 15.5 — 🔒 Explanation Safety Limits (LOCKED)

If explanations are enabled:

- explanations MUST list rule IDs only (no freeform text)
- explanations MUST be bounded:
  - `matched_rule_ids[]` truncated to `max_explanation_rule_ids`
  - same for conflict lists
- fact values MUST NOT be echoed unless explicitly allowlisted (default: do not echo values)

Rationale: avoid leaking sensitive context into logs/UI.

---

# 15.6 — 🔒 Testing Mode Is Forbidden (LOCKED)

No “dev mode” or “lenient parsing” flags are permitted in production builds.

If a debug build exists, it must be:
- compiled/build-tagged distinctly
- refuse to load in production environments if that distinction is detectable

(If you don’t want build distinctions, then omit debug builds entirely.)

---

# 15.7 — 🔒 Optional: Controlled Reload Mode (NOT ENABLED)

We are not enabling it now, but if you ever do later, it must obey:

- reload is explicit admin-triggered
- validation must fully pass before swap
- swap must be atomic
- new `policy_revision_id` must be announced
- PEF must invalidate cached decisions automatically

But again: **not now**.

---

## ✅ Status

Configuration + runtime behavior is now sealed:
- deterministic runtime revision
- strict startup gate
- minimal config
- no hot reload surprises
- explanation bounded and safe

---

## Step 16 — 🔒 Exported Interface Contract (API Surface)

Next we lock the *published decision contract interface*:
- function signatures (query vs batch)
- synchronous vs asynchronous (recommend sync)
- allowed callers (PEF, admin tools)
- rate/abuse considerations without softening strictness

Proceeding.

---

### Message 32 — Assistant
Raw mapping node: `443a71c3-6112-42db-a947-5177c5163b07`.

## Step 16 — 🔒 Exported Interface Contract (API Surface) (LOCKED)

This step locks the **public interfaces** Unified Races / Classes exports so consumers can’t “kind of use it” in unsafe ways.

---

# 16.1 — 🔒 Exported Interfaces (CLOSED SET — LOCKED)

Unified Races / Classes MUST export exactly these public interfaces:

1) `QueryDecision` — single evaluation  
2) `BatchQueryDecision` — optional, but if present must be deterministic and equivalent  
3) `GetPolicyRevision` — returns current `policy_revision_id` + versions  
4) `GetSchemaInfo` — returns supported schema versions for ruleset + factset + decision contract

No other interfaces (especially no “enforce”, “fix”, “auto-correct”, or “suggest”).

---

# 16.2 — 🔒 QueryDecision Contract (LOCKED)

### Signature (conceptual)

Inputs:
- `eval_point` (required)
- `factset` (required; `UnifiedRaceClassFactSet:1`)

Output:
- either a **Decision Response** or **Error Response** (as locked in Step 10)

### Requirements (LOCKED)
- Must normalize FactSet (insert `"FACT_MISSING:1"` for absent declared facts)
- Must compute `fact_set_fingerprint`
- Must evaluate using only declared facts and deterministic predicate semantics
- Must never mutate facts or state
- Must never consult content tables, DBC, or external data

---

# 16.3 — 🔒 BatchQueryDecision (Optional but Strict) (LOCKED)

If implemented, it MUST:

- accept an array of `{eval_point, factset}`
- return an array of results in the **same order**
- guarantee that batch evaluation is identical to calling QueryDecision per item

No cross-item caching that changes outcomes.

If you do not implement it, nothing breaks—QueryDecision remains sufficient.

---

# 16.4 — 🔒 GetPolicyRevision (LOCKED)

Returns:

- `policy_revision_id`
- `ruleset_schema_version`
- `decision_contract_version`
- `factset_schema_version`
- `id_namespace_supported[]`

This allows PEF and tooling to validate compatibility without guessing.

---

# 16.5 — 🔒 GetSchemaInfo (LOCKED)

Returns supported versions:

- `UnifiedRaceClassPolicySchema:*`
- `UnifiedRaceClassFactSet:*`
- `DecisionContract:*`

This is used for startup checks and manifest declarations.

---

# 16.6 — 🔒 Caller Eligibility (LOCKED)

This module MUST be callable only by:

- PEF (enforcement layer)
- admin tooling (read-only inspection; no mutation)
- test harnesses

It MUST NOT expose gameplay scripting hooks that allow arbitrary addons/mods to query “what if I spoof facts.” If the engine environment can’t enforce caller identity, then rate limiting + auditing is required (see next).

---

# 16.7 — 🔒 Rate / Abuse Posture (LOCKED)

Even though this is not “security” in the cryptographic sense, you must prevent spam attacks from turning policy into a CPU sink.

Minimum required behavior:

- O(1) memory per request (no unbounded growth)
- bounded explanation lists (already locked)
- optional: simple per-tick query cap (configurable) — if exceeded:
  - return `type:"error"`, `error_class:"HARD_FAIL_EVALUATION"`, `error_code:"RATE_LIMIT"`

Rate limiting MUST NOT silently degrade to permissive outcomes.

---

# 16.8 — 🔒 Determinism Under Concurrency (LOCKED)

If the engine is multithreaded:

- rule evaluation must be read-only
- no shared mutable state during evaluation
- cached computed structures (like compiled predicates) must be immutable after load
- results must be identical regardless of request interleaving

---

## Step 16 Status

You now have a locked API surface:
- minimal interfaces
- deterministic semantics
- bounded explainability
- non-enforcement guarantee preserved

---

## Step 17 — 🔒 Shared Manifest Declaration (Exports + Dependencies)

Next we lock what this mod must declare in the shared dependency/exports manifest:
- hard deps (CSA)
- optional dep (PEF)
- exported interfaces + versions
- supported id_namespace values
- decision contract version

Proceeding.

---

### Message 34 — Assistant
Raw mapping node: `15989658-8cfd-4776-ae04-e8589241b591`.

## Step 17 — 🔒 Shared Manifest Declaration (Dependencies + Exports) (LOCKED)

This step ensures **no silent assumptions**: every dependency and exported interface is declared, versioned, and machine-checked.

---

# 🔒 MANIFEST REQUIREMENT (LOCKED)

Unified Races / Classes MUST ship a manifest entry that declares:

- HARD dependencies (must exist or refuse to load)
- OPTIONAL dependencies (may be absent; behavior defined)
- exported interfaces (name + contract versions)
- supported schema versions
- supported ID namespaces
- standalone mode semantics

No “implicit compatibility.”

---

## 17.1 — Dependencies (LOCKED)

### HARD Dependencies
- `CSA` (Character State Authority)
  - required interface set: `GetFacts` (or your CSA equivalent)
  - required minimum contract version (exact or range—pick one; default exact)

If CSA missing or incompatible → **REFUSE_TO_LOAD**.

### OPTIONAL Dependencies
- `PEF` (Policy Enforcement Framework)
  - not required to run
  - does not change decisions
  - if present, may consume decisions for enforcement

If PEF missing/incompatible → operate in Standalone policy mode (still no enforcement).

---

## 17.2 — Exported Interfaces (LOCKED)

Manifest MUST declare exports with exact names and versions:

- `QueryDecision` — `DecisionContract:1`
- `BatchQueryDecision` — `DecisionContract:1` (only if implemented)
- `GetPolicyRevision` — `PolicyIntrospection:1`
- `GetSchemaInfo` — `PolicyIntrospection:1`

No other exports.

---

## 17.3 — Supported Schema Versions (LOCKED)

Manifest MUST declare:

- `UnifiedRaceClassPolicySchema:1`
- `UnifiedRaceClassFactSet:1`
- `DecisionContract:1`

If any consumer requests unsupported versions → hard fail (as already locked).

---

## 17.4 — Supported ID Namespaces (LOCKED)

Manifest MUST declare:

- `IDNS_WOTLK_CANONICAL:1`

If CSA reports a namespace not in this list:
- evaluation hard fails (Step 12.6)

This prevents silent misinterpretation.

---

## 17.5 — Standalone Mode Declaration (LOCKED)

Manifest MUST explicitly declare:

- standalone_supported: true
- standalone_behavior: “emit decisions only; no enforcement”
- enforcement_required: false
- conservative_default: DENY

---

## 17.6 — Integrity & Hash Hooks (LOCKED)

Manifest SHOULD declare (and code MUST implement):

- ruleset hash method (e.g., canonical JSON → blake3/sha256)
- policy revision binding field name: `policy_revision_id`
- fact fingerprint method (canonical normalized FactSet → same hash)

This allows other mods/tools to verify identical behavior.

---

## 17.7 — No Reach-In Enforcement (LOCKED)

Manifest MUST NOT declare:
- direct access to content DBs/DBCs
- write permissions to character tables
- hooks that imply enforcement authority

If such permissions are required by the environment, they must be explicitly unused and documented, or the design is violated.

---

## Step 17 Output: Paste-Ready Manifest Block (Generic)

(Replace the syntax to match your shared manifest schema, but the semantics are locked.)

```
module: UnifiedRacesClasses
role: policy
hard_dependencies:
  - module: CSA
    required_contract: CSAFacts:1
optional_dependencies:
  - module: PEF
    required_contract: Enforcement:1
exports:
  - name: QueryDecision
    contract: DecisionContract:1
  - name: GetPolicyRevision
    contract: PolicyIntrospection:1
  - name: GetSchemaInfo
    contract: PolicyIntrospection:1
schemas_supported:
  - UnifiedRaceClassPolicySchema:1
  - UnifiedRaceClassFactSet:1
  - DecisionContract:1
id_namespaces_supported:
  - IDNS_WOTLK_CANONICAL:1
standalone:
  supported: true
  enforcement: false
  conservative_default: DENY
determinism:
  ruleset_hash: canonical_json + <hash_alg>
  fact_fingerprint: canonical_json(normalized_factset) + <hash_alg>
```

---

## ✅ Status

At this point, Unified Races / Classes is “conceptually complete” in the sense that:

- ruleset format is locked
- fact input format is locked
- decision contract is locked
- failure modes are locked
- PEF consumption rules are locked
- manifest declarations are locked

---

## Step 18 — Final Sweep: Identify Any Remaining Ambiguities

Last step: I’ll do a systematic sweep for any remaining undefined edges:
- rule conflict semantics (done)
- DEFER routing constraints (done)
- constants resolution (done)
- eval point disabling (done)
- error vs deny response handling (done)
- policy revision hashing exclusions (minor check)
- whether `ruleset_id` is excluded from hash (we mentioned earlier)

Proceeding with that sweep now.

---

### Message 36 — Assistant
Raw mapping node: `c11883a3-2961-4680-b344-626ee8271bff`.

## Step 18 — Final Ambiguity Sweep (Last Hardening Pass)

I’m going to enumerate the *only* remaining edge decisions I see. For each, I’ll either lock a default (strict) or point out what is already locked.

---

# 18.1 — `ruleset_id` Hash Inclusion (LOCK REQUIRED)

We earlier mentioned excluding `ruleset_id` as “descriptive.” That creates an audit footgun: two different rulesets could share the same `policy_revision_id` if only the label changes, which is confusing in tooling.

### ✅ Locked (strict + sane)
- **`ruleset_id` IS INCLUDED in `policy_revision_id` hashing.**
- Treat it as descriptive for behavior, but it remains part of the signed/hashed artifact.

Rationale: improves traceability; does not affect determinism negatively.

(If you later want “display label doesn’t change revision,” that’s a future schema bump with explicit `display_name` vs `ruleset_identity` separation.)

---

# 18.2 — Constant Resolution in Predicates: Type Discipline (LOCKED)

Ambiguity: constants can appear where strings are expected.

### ✅ Locked
- Constants may only be substituted into **integer** literal positions.
- If a predicate expects a string literal (e.g., `id_namespace`), constants are forbidden.

This prevents accidental constant misuse.

---

# 18.3 — `id_namespace` Fact Domain (LOCKED)

We introduced `id_namespace` but didn’t lock its domain earlier.

### ✅ Locked
- `id_namespace` domain is **string** or `"CSA_UNKNOWN:1"` or `"FACT_MISSING:1"`.
- Required at eval points where race/class is evaluated (recommend required everywhere create/login).

---

# 18.4 — Facts Declared but Not Provided by CSA (LOCKED)

If the ruleset declares a fact, but CSA never supplies it (caller always missing), evaluation will always DENY. That’s acceptable, but it should be catchable.

### ✅ Locked
- On startup, the module MUST perform a **CSA capability probe** for all declared facts:
  - If CSA cannot provide a declared fact at all → **REFUSE_TO_LOAD**
  - If CSA can provide it but may return Unknown in some cases → allowed

This prevents dead rulesets.

---

# 18.5 — “DENY Everything” Deployment Guard (Already Locked)

We locked “must contain at least one PERMIT rule,” but a PERMIT rule could be impossible to satisfy.

### ✅ Locked enhancement
- Startup validation MUST include a conservative satisfiability check:
  - At least one PERMIT rule must be syntactically satisfiable (no internal contradictions like `eq race_id=1` AND `eq race_id=2`)
- If not satisfiable → **REFUSE_TO_LOAD**

This is static and does not require world knowledge.

---

# 18.6 — Policy Engine Caching (LOCKED)

Caching can introduce non-determinism if keyed incorrectly.

### ✅ Locked
- The engine MAY cache compiled predicates and parsed ruleset structures (immutable).
- The engine MUST NOT cache decision results across requests unless keyed by:
  - `policy_revision_id`
  - `eval_point`
  - `fact_set_fingerprint`
- Any other cache key is forbidden.

---

# 18.7 — Evaluation Timeouts (LOCKED)

In some environments, a malicious caller could send huge factsets or rulesets. Rulesets are validated at load; factsets are bounded by schema.

### ✅ Locked
- FactSet size is bounded by `declared_facts[]` (strict, finite).
- Rule count SHOULD be capped by config (default cap recommended: 10,000).
- If rule count exceeds cap → **REFUSE_TO_LOAD**

This is operational hardening, not behavioral.

---

# 18.8 — Deterministic Hash Algorithm Declaration (LOCK REQUIRED)

We referenced “<hash_alg>” but never locked it here.

Given your broader project tendency (and your Aletheia work), the strict choice is BLAKE3, but I won’t assume.

### ✅ Locked default
- **Hash algorithm = BLAKE3**
- All IDs prefixed like: `blake3:<hex>`
- Hash input = `b"UnifiedRacesClasses:<type>:v1\n" + <canonical_bytes> + b"\n"` (domain-separated)

Types:
- `PolicyRevision`
- `FactSetFingerprint`

This prevents cross-type hash collisions.

If you later want SHA-256, that’s a version bump.

---

# 18.9 — “No Suggestions or Questions Remaining” Check

At this point, the subsystem is sealed across:
- authority boundaries (CSA facts only)
- decision contract (PERMIT/DENY/DEFER)
- lifecycle eval points
- strict JSON schema + no extra keys
- deterministic predicate AST
- Missing vs Unknown sentinels
- failure-mode taxonomy
- PEF consumption + replay protection
- manifest declarations
- runtime behavior (static load)
- ID namespace authority
- hashing and canonicalization

✅ I have **no further questions** needed to prevent drift.  
✅ I have **no further hardening suggestions** that are necessary before implementation.

---

## Final Paste Footer (LOCKED)

```
🧭 Final Carry-Forward Summary (LOCKED)
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA → PEF → Unified Races / Classes → Cata Races → IBS → ABG
```

If you want the next step, it’s now purely implementation: we translate these locks into:
- JSON schema validators
- canonical JSON + blake3 hashing
- predicate evaluator
- decision/error response structs
- manifest entry

No more conceptual work is required.

---

### Message 38 — Assistant
Raw mapping node: `05206140-63d8-4571-93d2-08cff82b895a`.

Yes — **two specific carry-forwards are required** to keep the ecosystem internally consistent. Everything else is correctly scoped to **Unified Races / Classes only** and must **not** leak outward.

I’ll list them precisely, with *where* and *what*, in copy-paste terms.

---

## ✅ TRANSFER 1 — **PEF (Policy Enforcement Framework)**

### Why
PEF must enforce **freshness, replay protection, and revision binding** exactly as defined here. Without this transfer, PEF could accidentally:
- accept stale PERMITs
- cache decisions incorrectly
- mis-handle DEFER

### What to Transfer (Exact Scope)
Add a **Governance Addendum** to the **PEF chat** covering:

**Policy Decision Consumption Contract (from Step 11):**
- Mandatory verification of:
  - `decision_contract_version`
  - `policy_revision_id`
  - `fact_set_fingerprint`
  - `eval_point`
- Replay protection requirement:
  - Recompute current FactSet from CSA
  - Reject mismatched fingerprints
- Policy revision invalidation rules
- DEFER handling (non-permit, explicit routing only)
- Error vs DENY distinction
- Enforcement audit requirements

**This is enforcement-side only.**  
No rules, no schema, no predicates.

---

## ✅ TRANSFER 2 — **CSA (Character State Authority)**

### Why
CSA must explicitly guarantee **fact semantics** that Unified Races / Classes depends on. This avoids later ambiguity like:
- Unknown vs missing collapsing
- ID namespace drift
- Fact capability mismatch

### What to Transfer (Exact Scope)
Add a **CSA Output Contract Addendum** to the **CSA chat**:

- Declaration that CSA provides:
  - `race_id`
  - `class_id`
  - `faction_id` (if applicable)
  - `id_namespace`
- Explicit statement:
  - `"CSA_UNKNOWN:1"` is the only Unknown sentinel
  - CSA never emits `"FACT_MISSING:1"` (that is policy-side only)
- Guarantee that declared facts are supported or CSA refuses compatibility
- Stability guarantee for `IDNS_WOTLK_CANONICAL:1`

**This does NOT add decisions to CSA.**  
It only clarifies fact guarantees.

---

## 🚫 DO NOT TRANSFER ANYTHING ELSE

Specifically **do NOT** copy anything from this chat into:

- ❌ Cata Races  
- ❌ IBS  
- ❌ ABG  
- ❌ Content mods  
- ❌ Any future RAG / advisory systems  

Those systems must remain consumers *downstream* of policy or entirely orthogonal.

---

## ✅ FINAL ANSWER (CRISP)

**Yes, two transfers only:**

1. **PEF** → Policy decision consumption + replay protection rules  
2. **CSA** → Fact output guarantees + ID namespace declaration  

Everything else is **correctly locked to Unified Races / Classes** and should not be duplicated elsewhere.

If you want, next I can:
- give you **exact paste blocks** for PEF (one block), then
- **exact paste blocks** for CSA (one block)

One at a time, as you prefer.

---

### Message 40 — Assistant
Raw mapping node: `897f120f-754b-4cac-8c53-473043c2daeb`.

Perfect. Below are **exact, paste-ready governance addenda**, **one block per chat**, scoped precisely and with no bleed-through.

---

# 📌 PASTE BLOCK 1 — **PEF (Policy Enforcement Framework)**

**Drop this verbatim into the PEF chat** under Governance / Enforcement Rules.

```
## 🔒 GOVERNANCE ADDENDUM — POLICY DECISION CONSUMPTION (LOCKED)

This addendum governs how PEF consumes and enforces policy decisions
emitted by policy-only subsystems, including Unified Races / Classes.

### 1. Authoritative Policy Consumption (LOCKED)
- PEF MUST treat policy decisions as authoritative declarations of
  permission state, not as suggestions.
- PEF MUST NOT reinterpret, infer, or modify policy decisions.

### 2. Mandatory Decision Fields (LOCKED)
PEF MUST NOT enforce a decision unless ALL of the following are present
and compatible:
- decision_contract_version
- policy_revision_id
- ruleset_schema_version
- eval_point
- fact_set_fingerprint
- decision ∈ {PERMIT, DENY, DEFER}

Missing or incompatible fields → enforcement MUST fail conservatively.

### 3. Replay Protection & Freshness (LOCKED)
Before enforcing a PERMIT decision, PEF MUST:
- Reconstruct a fresh FactSet from CSA
- Recompute the current fact_set_fingerprint
- Compare it to the decision’s fact_set_fingerprint

If fingerprints do not match:
- The decision is STALE
- PEF MUST NOT enforce PERMIT
- PEF MUST re-request a fresh policy decision or deny conservatively

Cached PERMIT decisions MUST NOT be reused across differing fact sets.

### 4. Policy Revision Binding (LOCKED)
PEF MUST verify that the decision’s policy_revision_id matches the
currently active policy revision.

If the policy revision has changed:
- All prior decisions are invalid
- PEF MUST re-evaluate before enforcement

### 5. DEFER Handling (LOCKED)
- DEFER is NOT a permissive outcome.
- PEF MUST NOT enforce PERMIT on DEFER.
- DEFER may only be routed to the explicitly named authoritative module.
- If routing is impossible, PEF MUST enforce conservatively (deny/block).

### 6. Error vs DENY Distinction (LOCKED)
If a policy subsystem returns:
- HARD_FAIL_EVALUATION → PEF MUST treat this as a structural failure,
  record it, and enforce conservatively.
- DENY → PEF may enforce denial normally.

PEF MUST NOT silently convert structural errors into DENY decisions.

### 7. Enforcement Audit Requirements (LOCKED)
For every enforcement action, PEF MUST record:
- policy_module
- decision
- eval_point
- policy_revision_id
- fact_set_fingerprint
- enforcement_event_id
- timestamp
- subject identity (CSA-stable identifier)

### 8. No Interpretation Rule (LOCKED)
PEF MUST NOT:
- infer missing facts
- reinterpret Unknown or Missing states
- apply fallback race/class logic
- override conservative policy outcomes

PEF enforces decisions exactly as emitted, subject only to freshness,
compatibility, and audit rules defined here.
```

---

# 📌 PASTE BLOCK 2 — **CSA (Character State Authority)**

**Drop this verbatim into the CSA chat** under Authority / Output Guarantees.

```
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
```

---

## ✅ FINAL STATUS

- **PEF** now has everything it needs to enforce policy *safely and non-bypassably*  
- **CSA** now has explicit guarantees that make policy deterministic and auditable  
- **Unified Races / Classes** remains cleanly scoped and complete  

There is **nothing else** that needs to be transferred anywhere.

When you’re ready, the next step is **code**—no further conceptual locks are required.

---

## Fenced artifact index

- Block 1: message 5, raw node `845d6e6d-105f-4ad0-983a-65e2f69bd113`, text; 159 characters; preserved in recovered narrative above.
- Block 2: message 7, raw node `9a00d05a-5176-4049-be3c-187acf71c6a1`, text; 780 characters; preserved in recovered narrative above.
- Block 3: message 11, raw node `a2e38760-2e1d-4516-873b-97b84a7d2017`, text; 18 characters; preserved in recovered narrative above.
- Block 4: message 11, raw node `a2e38760-2e1d-4516-873b-97b84a7d2017`, text; 109 characters; preserved in recovered narrative above.
- Block 5: message 11, raw node `a2e38760-2e1d-4516-873b-97b84a7d2017`, text; 78 characters; preserved in recovered narrative above.
- Block 6: message 11, raw node `a2e38760-2e1d-4516-873b-97b84a7d2017`, text; 34 characters; preserved in recovered narrative above.
- Block 7: message 11, raw node `a2e38760-2e1d-4516-873b-97b84a7d2017`, text; 39 characters; preserved in recovered narrative above.
- Block 8: message 11, raw node `a2e38760-2e1d-4516-873b-97b84a7d2017`, text; 83 characters; preserved in recovered narrative above.
- Block 9: message 15, raw node `609428c0-ef74-468e-94a4-f0e65ed970a9`, text; 222 characters; preserved in recovered narrative above.
- Block 10: message 15, raw node `609428c0-ef74-468e-94a4-f0e65ed970a9`, text; 134 characters; preserved in recovered narrative above.
- Block 11: message 15, raw node `609428c0-ef74-468e-94a4-f0e65ed970a9`, json; 1631 characters; preserved in recovered narrative above.
- Block 12: message 17, raw node `a5a4a36b-6452-4b6c-8266-b465ee611ab6`, text; 111 characters; preserved in recovered narrative above.
- Block 13: message 17, raw node `a5a4a36b-6452-4b6c-8266-b465ee611ab6`, text; 196 characters; preserved in recovered narrative above.
- Block 14: message 19, raw node `a403a3bc-d84f-4e29-ac55-61ac0dfced5d`, text; 18 characters; preserved in recovered narrative above.
- Block 15: message 19, raw node `a403a3bc-d84f-4e29-ac55-61ac0dfced5d`, text; 19 characters; preserved in recovered narrative above.
- Block 16: message 19, raw node `a403a3bc-d84f-4e29-ac55-61ac0dfced5d`, text; 50 characters; preserved in recovered narrative above.
- Block 17: message 21, raw node `c3038c97-d0c5-440f-b96c-0d24c58f7867`, text; 253 characters; preserved in recovered narrative above.
- Block 18: message 21, raw node `c3038c97-d0c5-440f-b96c-0d24c58f7867`, text; 214 characters; preserved in recovered narrative above.
- Block 19: message 25, raw node `7e454b6f-953e-457b-9898-dde5c3d62101`, text; 57 characters; preserved in recovered narrative above.
- Block 20: message 28, raw node `103d14d5-ae67-44a7-9942-61f2a5ce0708`, text; 46 characters; preserved in recovered narrative above.
- Block 21: message 28, raw node `103d14d5-ae67-44a7-9942-61f2a5ce0708`, json; 2172 characters; preserved in recovered narrative above.
- Block 22: message 34, raw node `15989658-8cfd-4776-ae04-e8589241b591`, text; 740 characters; preserved in recovered narrative above.
- Block 23: message 36, raw node `c11883a3-2961-4680-b344-626ee8271bff`, text; 159 characters; preserved in recovered narrative above.
- Block 24: message 40, raw node `897f120f-754b-4cac-8c53-473043c2daeb`, text; 2599 characters; preserved in recovered narrative above.
- Block 25: message 40, raw node `897f120f-754b-4cac-8c53-473043c2daeb`, text; 2195 characters; preserved in recovered narrative above.
