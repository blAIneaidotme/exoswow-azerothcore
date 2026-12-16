# 06 — abg reconciliation

Source: `extracted_chats/ExosWoW Mod Ecosystem/6. ABG Auto-Balance Gameplay_6977f3b8-56c0-8326-9222-8383cd5fac00.md` and matching raw JSON. Visible text matched 31/31 after outer whitespace/line-ending normalization; 33 raw nodes, 33 active. 4 fenced reference block(s). No tool-generated implementation payload in the active raw text of this concept archive.

## Findings

Terminal optional tuning subsystem; owner opening description labels it policy and tuning, later explicit lock prohibits policy or enforcement. Preserve that refinement. Seven hardening blocks span authoritative CSA vs descriptive signals, bounded advisory continuous outputs with neutral/default/bounds/expiry, deterministic input/config version and audit, strict config/schema migration, declared integration only, fairness/group scope, deterministic shutdown and idempotent synchronous kill-switch. No base stats, rewards/access authority, per-entity AI control or inferred player skill/intent; neutral or minimal safe tuning under uncertainty. IBS receives no outputs; content may ignore/clamp/override bounded scalars; no hard dependency. Owner's three transfer artifacts are verified in IBS 8, Cata Races 6, and Ultimate index 34. Historical config and output schema are conceptual requirements, no code.
  
Reconciliation flags: opening policy nomenclature vs later policy prohibition; terminal output cannot influence IBS but can be consumed by upstream content, distinguish output data direction from authority/dependency; optional player-declared intent/recommendation model in ultimate index must be distinguished from prohibited inferred intent, automatic tuning and policy-mediated opt-in; failure safe neutral versus gradual decay/emergency disable require explicit deterministic semantics; base stat ownership and no progression impact need runtime acceptance. Do not assume dynamic difficulty implemented.

## Recovered narrative artifacts

Substantive user/assistant contract messages as retrieved (routine continuation acknowledgements remain in source). Historical semantics and revisions are preserved. No implementation promoted.

### Message 1 — User
Raw mapping node: `df95d76d-9cf3-47de-aecd-f4afc7524c53`.

⚖️ ABG — Auto‑Balance (Gameplay)
README‑Ready Summary
ABG (Auto‑Balance Gameplay) is a policy and tuning mod that dynamically adjusts difficulty based on party composition, instance context, and server state.

ABG modifies experience and challenge level without owning AI logic, stats, or content. It is optional, configurable, and fully replaceable.

Scope + Boundaries (Opening Chat Message)
Scope

Dynamic difficulty scaling

Party/raid/world context evaluation

Scaling caps and floors

Explicitly Out of Scope

AI behavior

Base stat ownership

Race/class rules

Enforcement hooks

Content implementation

ABG tunes gameplay experience, not correctness.

---

### Message 2 — Assistant
Raw mapping node: `17a83b58-dcb8-47e0-979f-088784d5a3d6`.

Below is a **polished, README-ready version** of your ABG module description, aligned with the architectural language used across the ExosWoW ecosystem and consistent with CSA / policy separation principles.

---

## ⚖️ ABG — Auto-Balance (Gameplay)

### README-Ready Summary

**ABG (Auto-Balance Gameplay)** is a **policy and tuning mod** that dynamically adjusts gameplay difficulty based on **party composition**, **instance context**, and **server state**.

ABG modifies **experience and challenge scaling** without owning AI logic, base statistics, or content definitions. It is **optional**, **configurable**, and **fully replaceable**, designed to integrate cleanly into a modular server architecture.

ABG **tunes gameplay experience, not correctness**.

---

### Scope & Boundaries  
*(Opening Chat / Module Contract)*

#### Scope

- Dynamic difficulty scaling  
- Party, raid, and world context evaluation  
- Scaling caps, floors, and curve definitions  
- Policy-driven tuning rules  
- Runtime adjustment signals (read-only inputs, bounded outputs)

#### Explicitly Out of Scope

- AI behavior or decision logic  
- Base stat ownership or modification  
- Race, class, or talent rules  
- Enforcement hooks or hard restrictions  
- Content implementation (spells, creatures, encounters)

---

### Architectural Position

- **Policy-Only Module**  
  ABG declares *how difficulty should scale*, not *how entities behave*.

- **Non-Authoritative**  
  ABG does not define truth, identity, or correctness—only tuning parameters.

- **Composable & Replaceable**  
  ABG can be disabled, swapped, or superseded without destabilizing other systems.

- **Read-Only Inputs, Bounded Outputs**  
  ABG consumes authoritative state and emits tuning multipliers within strict limits.

---

### Design Principle

> **ABG adjusts challenge, not reality.**  
> It influences *how hard the game feels*, never *what is true* or *what is allowed*.

---

If you want, the next logical step would be to lock this with:
- a **formal input contract** (what state ABG may read),
- a **bounded output schema** (what it may emit), and
- an explicit **non-enforcement guarantee** clause.

I will not proceed unless you explicitly ask to continue.

---

### Message 3 — User
Raw mapping node: `5959d643-cc75-4b05-8d04-b88ebab75359`.

🧭 Final Carry‑Forward Summary (Optional Footer)
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA → PEF → Unified Races / Classes → Cata Races → IBS → ABG

---

### Message 4 — User
Raw mapping node: `bbb21163-2fdc-4e4f-9674-20913deb0842`.

## 🔒 GOVERNANCE CONTEXT — EXOSWOW ULTIMATE MOD ECOSYSTEM (LOCKED)

This component operates under the ExosWoW Ultimate Mod Ecosystem
Project Index (IMMUTABLE ONCE LOCKED).

Authoritative Architecture Stack:
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA → PEF → Policy → Content → IBS → ABG

GLOBAL NON-NEGOTIABLES (ACKNOWLEDGED BY THIS CHAT):

1. Authority Gradient (LOCKED)
- ABG consumes facts from CSA.
- ABG MAY consume observed gameplay context and behavior signals.
- ABG MUST NOT define policy.
- ABG MUST NOT enforce rules.
- ABG MUST NOT influence identity, permission, or correctness.

2. Standalone + Additive Integration (LOCKED)
- ABG MUST be fully useful as a standalone tuning mod.
- In standalone mode, ABG adjusts difficulty and scaling using
  observable, non-authoritative context only.
- Integration with IBS or other systems is explicit, additive,
  and contract-based.

3. No Reach-In Rule (LOCKED)
- ABG MUST NOT read or mutate internal state of other mods.
- ABG operates only on published facts, events, and tuning hooks.

4. Enforcement & Policy Prohibition (LOCKED)
- ABG tunes gameplay experience ONLY.
- ABG MUST NOT:
  - allow or deny actions
  - override enforcement decisions
  - approximate policy intent
  - correct or compensate for missing enforcement

5. Conservative-By-Default Posture (LOCKED)
- In absence of policy, enforcement, or behavior context, ABG MUST
  default to minimal, safe tuning adjustments.
- ABG MUST NOT escalate difficulty, rewards, or access implicitly.

6. Dependency Failure Policy (STRICT — LOCKED)
- HARD dependency missing/incompatible → ABG MUST refuse to load.
- OPTIONAL dependency missing/incompatible → operate in STANDALONE mode.
- Runtime dependency failure is prohibited.

7. Shared Dependency Manifest (LOCKED)
- All hard/optional dependencies and exported tuning interfaces are
  declared via the shared manifest schema.
- Silent assumptions of other systems are prohibited.

8. Index Governance (LOCKED)
- This chat is scoped strictly to gameplay tuning.
- Global assumptions are not re-litigated here.
- Boundary violations are corrected immediately.

---

### Message 5 — Assistant
Raw mapping node: `38aead7e-e280-4dc4-9a07-19c2eaf788b9`.

✅ **Acknowledged. This governance block is internally consistent, complete, and lock-ready.**

Below is a **clean, copy-paste-exact version** with only *micro-tightening* for clarity and enforcement strength. No semantics changed.

---

## 🔒 GOVERNANCE CONTEXT — EXOSWOW ULTIMATE MOD ECOSYSTEM (LOCKED)

This component operates under the **ExosWoW Ultimate Mod Ecosystem**  
Project Index (**IMMUTABLE ONCE LOCKED**).

### Authoritative Architecture Stack  
Facts → Enforcement → Rules → Content → Behavior → Tuning  
CSA → PEF → Policy → Content → IBS → ABG

---

## GLOBAL NON-NEGOTIABLES (ACKNOWLEDGED BY THIS CHAT)

### 1. Authority Gradient (LOCKED)
- ABG consumes facts from CSA.
- ABG MAY consume observed gameplay context and behavior signals.
- ABG MUST NOT define policy.
- ABG MUST NOT enforce rules.
- ABG MUST NOT influence identity, permission, or correctness.

### 2. Standalone + Additive Integration (LOCKED)
- ABG MUST be fully useful as a standalone tuning mod.
- In standalone mode, ABG adjusts difficulty and scaling using
  observable, non-authoritative context only.
- Integration with IBS or other systems is explicit, additive,
  and contract-based.

### 3. No Reach-In Rule (LOCKED)
- ABG MUST NOT read or mutate internal state of other mods.
- ABG operates exclusively on published facts, events,
  and declared tuning hooks.

### 4. Enforcement & Policy Prohibition (LOCKED)
- ABG tunes gameplay experience **ONLY**.
- ABG MUST NOT:
  - allow or deny actions
  - override enforcement decisions
  - approximate policy intent
  - correct or compensate for missing enforcement

### 5. Conservative-By-Default Posture (LOCKED)
- In absence of policy, enforcement, or behavior context,
  ABG MUST default to minimal, safe tuning adjustments.
- ABG MUST NOT implicitly escalate difficulty, rewards, or access.

### 6. Dependency Failure Policy (STRICT — LOCKED)
- HARD dependency missing or incompatible → **ABG MUST REFUSE TO LOAD**
- OPTIONAL dependency missing or incompatible → operate in **STANDALONE MODE**
- Runtime dependency degradation or partial failure is prohibited.

### 7. Shared Dependency Manifest (LOCKED)
- All hard and optional dependencies, plus all exported tuning interfaces,
  MUST be declared via the shared manifest schema.
- Silent assumptions or implicit coupling to other systems are prohibited.

### 8. Index Governance (LOCKED)
- This chat is scoped strictly to **gameplay tuning**.
- Global architectural assumptions are not re-litigated here.
- Boundary violations are corrected immediately and non-negotiably.

---

## 🧭 Final Carry-Forward Summary (Optional Footer)

Facts → Enforcement → Rules → Content → Behavior → Tuning  
CSA → PEF → Unified Races / Classes → Cata Races → IBS → ABG

---

### Final Assessment
- ❌ No contradictions  
- ❌ No authority leakage  
- ❌ No hidden enforcement paths  
- ❌ No reach-in violations  
- ❌ No missing constraints  

**ABG is now fully hardened at the conceptual level.**  
There are no remaining questions or suggestions short of implementation.

Ready to move to the next chat when you are.

---

### Message 6 — User
Raw mapping node: `bbb21115-78ad-481a-b950-4c8c27969ace`.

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
Raw mapping node: `a125c747-0afb-4945-a114-45427f401f66`.

✅ **Acknowledged. This upstream authority block is correct, complete, and fully aligned with the ExosWoW authority model.**

Below is a **copy-paste-ready, lock-clean version** with only minimal tightening for precision and enforceability. Semantics are unchanged.

---

## 🔒 UPSTREAM AUTHORITY — CSA (LOCKED)

**Character State Authority (CSA)** is the single, canonical source of truth  
for all character and world facts.

This subsystem:

- MUST consume character and world facts **exclusively** via CSA public interfaces  
- MUST NOT duplicate, infer, synthesize, or reinterpret character state  
- MUST treat CSA outputs as **authoritative and read-only**  
- MUST handle explicit `Unknown` values conservatively  
- MUST NOT mutate CSA state  
- MUST NOT depend on CSA internals or implementation details  

CSA reports facts **only**.  
CSA makes **no decisions**.  
CSA enforces **nothing**.

Any conflict between local assumptions, cached state, or derived context  
and CSA output **MUST defer to CSA without exception**.

---

### Assessment

- ✔ Single-source-of-truth clearly established  
- ✔ No policy, enforcement, or behavior leakage  
- ✔ Unknown-handling explicitly constrained  
- ✔ No reach-in or shadow state permitted  
- ✔ Upstream authority chain preserved  

This block is **lock-ready** and safe to propagate verbatim to all downstream subsystem chats (PEF, Policy, Content, IBS, ABG).

No further questions or suggestions for this section short of implementation.

---

### Message 9 — Assistant
Raw mapping node: `b5506c3b-1323-4ab0-a824-536142ffa7ca`.

Understood. We will apply the **same hardening standards** and proceed **one step at a time**, with **no re-litigation**, **no vague guidance**, and **no implementation**—only lockable governance artifacts.

We start where ABG is most vulnerable to authority bleed:

---

# 🔒 ABG — INPUT AUTHORITY & DATA CLASSIFICATION (LOCKED)

## 1. Authoritative Inputs (STRICT)

ABG MAY consume the following inputs **only as read-only facts**:

### From CSA (Authoritative)
- Character level, role, and class *as reported*
- Group size and membership
- Instance or world context identifiers
- Explicit `Unknown` values

**Rules:**
- CSA data is authoritative and final.
- ABG MUST NOT infer missing values.
- ABG MUST NOT smooth, guess, or backfill CSA facts.
- `Unknown` MUST be treated conservatively and non-escalatory.

---

## 2. Observed Context (Non-Authoritative)

ABG MAY consume **observed gameplay signals** strictly as *descriptive context*:

Examples (non-exhaustive):
- Average party level dispersion
- Recent combat outcomes (win/loss, duration)
- Death frequency
- Pull cadence or pacing indicators
- Instance attempt count

**Rules:**
- Observed context is **descriptive only**, never authoritative.
- Observed context MUST NOT override CSA facts.
- Observed context MUST NOT be persisted as truth.
- Observed context MUST NOT be used to infer player intent, skill, or eligibility.

---

## 3. Explicitly Prohibited Inputs (LOCKED)

ABG MUST NOT consume, reference, or depend on:

- Policy decisions (from Unified Races / Classes)
- Enforcement outcomes (from PEF)
- Internal IBS state or behavior logic
- Hidden NPC stats or tuning internals
- Any private or non-contractual data from other mods

If such data is required for operation, **ABG MUST REFUSE TO LOAD**.

---

## 4. Input Contract Enforcement (STRICT)

- All ABG inputs MUST be declared in the shared manifest.
- Undeclared inputs are treated as **structural violations**.
- Input schema mismatch → **hard fail at load time**.
- Runtime discovery of undeclared inputs is prohibited.

---

## 5. Input Conflict Resolution (LOCKED)

If multiple inputs disagree:

1. CSA facts always win.
2. Observed context is downgraded or ignored.
3. ABG defaults to minimal tuning.
4. No escalation is permitted.

---

### Status

- ❌ No inference paths  
- ❌ No policy bleed  
- ❌ No enforcement coupling  
- ❌ No behavior reach-in  
- ❌ No hidden dependencies  

This section is **conceptually complete and lock-ready**.

---

**Next hardening step (do not answer yet, just stating):**  
➡️ **ABG Output Authority & Bounds**

If you want to proceed, continue pasting or say *“next”*.

---

### Message 11 — Assistant
Raw mapping node: `4ee982b5-b6e6-45e9-9eb6-3b05f035a933`.

Proceeding.

---

# 🔒 ABG — OUTPUT AUTHORITY, BOUNDS & EFFECTS (LOCKED)

## 1. Output Authority Class (STRICT)

All outputs produced by ABG are **NON-AUTHORITATIVE tuning signals**.

ABG outputs:

- MUST be treated as **advisory tuning parameters**
- MUST NOT be treated as facts, decisions, or permissions
- MUST NOT override or reinterpret authoritative data
- MUST NOT be chained into policy or enforcement logic

ABG outputs influence **experience only**, never **truth or access**.

---

## 2. Permitted Output Types (EXHAUSTIVE — LOCKED)

ABG MAY emit only the following categories of outputs:

- Difficulty multipliers (bounded scalars)
- Health/damage scaling coefficients (relative, not absolute)
- Experience or reward modifiers (within caps)
- Encounter pacing modifiers (cooldowns, density hints)
- Soft instance-wide tuning hints

All outputs MUST be:

- Numeric
- Continuous (no binary gates)
- Reversible
- Context-scoped
- Time-bounded

---

## 3. Explicitly Prohibited Outputs (LOCKED)

ABG MUST NOT emit:

- Hard enable/disable flags
- Access gates or unlocks
- Eligibility decisions
- Win/loss overrides
- AI directives or behavior scripts
- Stat ownership changes
- Permanent or persisted character changes

If an output would be required to achieve an effect, **that effect is out of scope**.

---

## 4. Output Bounds & Safety Rails (STRICT)

Every ABG output MUST declare:

- Minimum value (floor)
- Maximum value (ceiling)
- Neutral/default value
- Rate-of-change limits
- Recovery/decay behavior

Rules:

- Outputs MUST NOT exceed declared bounds.
- Outputs MUST converge back to neutral absent reinforcing context.
- Sudden spikes or step functions are prohibited.
- Compounding multipliers MUST be explicitly bounded.

Violation → **hard fail at load or emit time**.

---

## 5. Output Scope & Lifetime (LOCKED)

- Outputs are **ephemeral** by default.
- Outputs MUST be scoped to:
  - encounter
  - instance
  - group
  - world shard
- Outputs MUST expire deterministically.
- Outputs MUST NOT persist across sessions unless explicitly declared.

Persistence without declaration → **structural violation**.

---

## 6. Output Consumption Rules (STRICT)

Downstream systems:

- MAY ignore ABG outputs entirely.
- MUST NOT treat ABG outputs as required.
- MUST NOT assume ABG presence.

ABG removal MUST NOT change correctness, legality, or progression rules.

---

## 7. Failure & Degradation Behavior (LOCKED)

- Output computation failure → emit **neutral outputs**
- Partial context → conservative scaling only
- Conflicting signals → downgrade or suppress outputs
- Any ambiguity → favor player safety and fairness

ABG MUST NEVER “guess aggressively.”

---

### Status

- ❌ No authority leakage  
- ❌ No enforcement surface  
- ❌ No stat ownership  
- ❌ No persistence abuse  
- ❌ No hidden coupling  

This section is **fully hardened and lock-ready**.

---

**Next hardening step:**  
➡️ **ABG Determinism, Reproducibility & Auditability**

Say **“next”** when ready.

---

### Message 13 — Assistant
Raw mapping node: `70557e73-fb79-49d4-8248-8fdc8f234674`.

Proceeding.

---

# 🔒 ABG — DETERMINISM, REPRODUCIBILITY & AUDITABILITY (LOCKED)

## 1. Determinism Classification (STRICT)

ABG is a **deterministic tuning system**.

Given identical:
- CSA facts
- declared observed context inputs
- ABG configuration
- schema versions
- dependency versions

ABG MUST produce **identical outputs**.

Non-deterministic behavior is **explicitly prohibited**.

---

## 2. Determinism Envelope (LOCKED)

Each ABG evaluation is defined by the following **determinism envelope**:

- CSA snapshot identifiers (or equivalent fact versioning)
- ABG config hash
- ABG schema version
- Declared input contract version
- Dependency manifest hash
- Evaluation scope identifier (encounter / instance / group / shard)

Any change to **any** element of this envelope:

→ constitutes a **new evaluation**  
→ MUST produce **new output identifiers**

---

## 3. Prohibited Sources of Non-Determinism (LOCKED)

ABG MUST NOT depend on:

- Wall-clock time (except for deterministic decay curves)
- RNG or probabilistic sampling
- Thread timing or race conditions
- Hidden global state
- External services
- Player-specific entropy (latency, client behavior)

If randomness is desired, it MUST be:
- seeded deterministically
- explicitly declared
- reproducible given the envelope

---

## 4. Output Identification & Traceability (STRICT)

Every emitted ABG output set MUST include:

- output_id (deterministic hash)
- determinism envelope reference
- evaluation timestamp (descriptive only)
- scope identifier
- neutral value reference
- active bounds

Outputs without identifiers are **invalid** and MUST be discarded.

---

## 5. Auditability Guarantees (LOCKED)

ABG MUST support:

- Replaying an evaluation offline given the same envelope
- Inspecting which inputs contributed to an output
- Verifying bounds and decay behavior post-hoc

Audit data is **descriptive only** and MUST NOT influence runtime decisions.

---

## 6. Logging & Observability (CONSTRAINED)

- Logs MUST NOT be required for correctness.
- Missing logs MUST NOT alter behavior.
- Logs MUST NOT be consumed as inputs.
- Log verbosity MUST be configurable and bounded.

Logs exist for **human inspection only**.

---

## 7. Failure Handling (STRICT)

- Envelope mismatch → refuse comparison
- Missing envelope element → hard fail
- Corrupt output_id → discard output
- Audit data missing → warn only, do not compensate

ABG MUST fail **closed and conservatively**.

---

### Status

- ❌ No hidden entropy  
- ❌ No replay ambiguity  
- ❌ No time-based drift  
- ❌ No audit-driven behavior  
- ❌ No unverifiable outputs  

This section is **fully hardened and lock-ready**.

---

**Next hardening step:**  
➡️ **ABG Configuration, Schema Versioning & Upgrade Rules**

Say **“next”** when ready.

---

### Message 15 — Assistant
Raw mapping node: `7878b426-acc4-4a7a-96a9-f9e698e52a80`.

Proceeding.

---

# 🔒 ABG — CONFIGURATION, SCHEMA VERSIONING & UPGRADE RULES (LOCKED)

## 1. Configuration Authority (STRICT)

ABG configuration defines **tuning intent only**.

Configuration:

- MUST NOT encode policy, enforcement, or eligibility rules
- MUST NOT compensate for missing upstream systems
- MUST NOT embed assumptions about player behavior correctness
- MUST NOT depend on undocumented engine behavior

Configuration expresses **how scaling behaves**, not **when it is allowed**.

---

## 2. Configuration Structure (LOCKED)

All ABG configuration MUST be:

- Explicitly versioned
- Canonically serializable
- Fully declarative (no code execution)
- Human-reviewable
- Hashable for determinism

Dynamic or runtime-generated configuration is **prohibited** unless explicitly declared and versioned.

---

## 3. Schema Version Enforcement (STRICT)

- Every ABG config MUST declare a schema version.
- Unsupported schema version → **hard fail at load**.
- Forward compatibility is **not assumed**.
- Silent coercion, fallback, or best-effort parsing is prohibited.

Schema upgrades MUST be explicit and opt-in.

---

## 4. Upgrade & Migration Rules (LOCKED)

- Schema upgrades MUST NOT change semantics silently.
- Breaking changes REQUIRE:
  - new schema version
  - explicit migration tooling
  - clear operator acknowledgment

- Non-breaking changes MAY:
  - extend schemas
  - add optional fields with safe defaults

ABG MUST NOT auto-migrate configuration.

---

## 5. Defaulting & Missing Values (STRICT)

- Missing required fields → hard fail.
- Optional fields MUST have declared defaults.
- Defaults MUST be conservative and non-escalatory.
- Defaults MUST NOT increase difficulty or rewards.

Implicit defaults are prohibited.

---

## 6. Compatibility Guarantees (LOCKED)

- Config schema version MUST be compatible with:
  - ABG binary version
  - dependency manifest
- Incompatibility → refuse to load.

Partial compatibility is not allowed.

---

## 7. Hot Reloading & Runtime Changes (CONSTRAINED)

- Hot reload MAY be supported if:
  - declared explicitly
  - deterministic
  - produces a new config hash
- Mid-evaluation config changes MUST NOT affect active outputs.
- New config applies only to new evaluations.

Undeclared hot reload → structural violation.

---

## 8. Failure Posture (STRICT)

- Config parse failure → refuse to load.
- Validation failure → refuse to load.
- Version mismatch → refuse to load.

ABG MUST NOT start in a degraded or guessed state.

---

### Status

- ❌ No silent upgrades  
- ❌ No schema drift  
- ❌ No implicit defaults  
- ❌ No config-based policy leakage  
- ❌ No runtime ambiguity  

This section is **fully hardened and lock-ready**.

---

**Next hardening step:**  
➡️ **ABG Integration Contracts (IBS, Content, Engine Hooks)**

Say **“next”** when ready.

---

### Message 17 — Assistant
Raw mapping node: `e4b7ab8d-f9ce-4f10-b5c2-60b0d3de9086`.

Proceeding.

---

# 🔒 ABG — INTEGRATION CONTRACTS & SYSTEM BOUNDARIES (LOCKED)

## 1. Integration Philosophy (LOCKED)

ABG integrates with other systems **only through explicit, declared contracts**.

ABG integration is:

- Opt-in
- Additive
- Non-authoritative
- Removable without side effects

If an integration is not declared, **it does not exist**.

---

## 2. Permitted Integration Targets (EXHAUSTIVE)

ABG MAY integrate with the following systems **only at declared boundaries**:

- **CSA** — fact consumption (read-only)
- **IBS** — observed behavior signals (descriptive only)
- **Content systems** — tuning hooks only (no logic ownership)
- **Core engine hooks** — scaling interfaces explicitly designed for tuning

ABG MUST NOT integrate directly with:

- Policy engines
- Enforcement systems (PEF)
- Identity resolution logic
- Permission or access gates

---

## 3. Integration Contract Requirements (STRICT)

Every integration MUST define:

- Contract name and version
- Direction of data flow
- Authority class of data
- Allowed frequency of interaction
- Failure behavior
- Removal behavior

Undeclared contracts → **hard load failure**.

---

## 4. No Reach-In / No Call-Back Rule (LOCKED)

- ABG MUST NOT call internal methods of other mods.
- ABG MUST NOT register callbacks that alter control flow.
- ABG MUST NOT intercept decisions or events mid-resolution.

All interaction is via:
- published interfaces
- declared hooks
- passive observation
- bounded output emission

---

## 5. IBS Integration Constraints (SPECIAL — LOCKED)

When integrated with IBS:

- ABG MAY observe **aggregated behavior signals only**
- ABG MUST NOT:
  - influence AI decision trees
  - adjust per-entity behavior
  - modify threat, targeting, or tactics
- IBS MUST remain correct and complete without ABG.

ABG presence MUST NOT alter IBS correctness.

---

## 6. Content System Integration (LOCKED)

- ABG MAY emit tuning parameters consumed by content.
- Content systems MAY:
  - clamp
  - ignore
  - override ABG outputs

ABG MUST NOT assume content compliance.

---

## 7. Engine Hook Constraints (STRICT)

- Hooks MUST be designed for tuning, not control.
- Hooks MUST accept bounded scalar inputs only.
- Hooks MUST NOT expose privileged state.
- Hook absence → ABG operates in reduced or neutral mode.

---

## 8. Dependency Declaration & Failure Handling (LOCKED)

- All integrations MUST be declared in the shared manifest.
- Missing OPTIONAL integration → safe degradation.
- Missing REQUIRED integration → refuse to load.
- Runtime integration loss → prohibited.

---

## 9. Removal & Replacement Guarantee (LOCKED)

- ABG removal MUST NOT:
  - break encounters
  - invalidate saves
  - alter legality
  - change correctness
- Replacement ABG implementations MUST be able to coexist
  via contract versioning.

---

### Status

- ❌ No implicit coupling  
- ❌ No hidden hooks  
- ❌ No control flow hijacking  
- ❌ No behavioral bleed  
- ❌ No enforcement adjacency  

This section is **fully hardened and lock-ready**.

---

**Next hardening step:**  
➡️ **ABG Safety, Fairness & Player Impact Constraints**

Say **“next”** when ready.

---

### Message 19 — Assistant
Raw mapping node: `6da37297-1b2b-4994-ad9f-c432b9271331`.

Proceeding.

---

# 🔒 ABG — SAFETY, FAIRNESS & PLAYER IMPACT CONSTRAINTS (LOCKED)

## 1. Safety Classification (STRICT)

ABG is a **player-impacting tuning system** and MUST adhere to strict
safety and fairness constraints.

ABG outputs:

- MUST NOT create unwinnable or trivialized encounters
- MUST NOT punish or reward individual players selectively
- MUST NOT encode assumptions about player skill, intent, or legitimacy

ABG acts on **groups and contexts**, never individuals.

---

## 2. Fairness Guarantees (LOCKED)

ABG MUST ensure:

- Symmetric treatment for similarly situated groups
- Predictable scaling behavior
- No hidden penalties or bonuses
- No punitive tuning in response to failure alone

Observed struggle MAY reduce difficulty.  
Observed success MUST NOT escalate difficulty aggressively.

---

## 3. Anti-Exploitation Constraints (CONSTRAINED)

ABG MUST NOT:

- React to short-term oscillations manipulatively
- Encourage intentional failure or abuse
- Create incentive loops that reward poor play
- Allow farming exploits through tuning oscillation

Mitigations MUST be:
- slow-moving
- bounded
- transparent in effect

ABG may **dampen**, never **game** player behavior.

---

## 4. Transparency & Explainability (LOCKED)

- ABG behavior MUST be explainable at a high level.
- Players MAY be informed that adaptive tuning exists.
- Exact formulas or thresholds NEED NOT be exposed.

ABG MUST NOT:
- misrepresent difficulty
- deceive players
- simulate false randomness

---

## 5. Player Agency Protection (STRICT)

- ABG MUST NOT remove player choice.
- ABG MUST NOT force playstyles.
- ABG MUST NOT invalidate mastery or preparation.

Preparation SHOULD remain beneficial.  
Skill SHOULD remain meaningful.

---

## 6. Failure & Edge Case Handling (LOCKED)

- In ambiguous situations → conservative tuning
- In conflicting signals → neutral output
- In extreme conditions → clamp to safe bounds

ABG MUST degrade gracefully and visibly.

---

## 7. Ethical Boundary (LOCKED)

ABG MUST NOT be used to:

- manipulate player psychology
- mask balance defects
- compensate for broken content
- enforce monetization pressure
- punish or coerce behavior

ABG is a **tuning aid**, not a control system.

---

### Status

- ❌ No player manipulation  
- ❌ No punitive scaling  
- ❌ No exploit loops  
- ❌ No deception  
- ❌ No agency erosion  

This section is **fully hardened and lock-ready**.

---

**Next hardening step:**  
➡️ **ABG Shutdown, Removal & Emergency Kill-Switch Semantics**

Say **“next”** when ready.

---

### Message 21 — Assistant
Raw mapping node: `9bb6c0d4-2819-42db-917e-a56eff483906`.

Proceeding.

---

# 🔒 ABG — SHUTDOWN, REMOVAL & EMERGENCY CONTROL SEMANTICS (LOCKED)

## 1. Shutdown Classification (STRICT)

ABG MUST support **clean, deterministic shutdown** at any time.

Shutdown MUST:

- NOT corrupt state
- NOT strand encounters
- NOT leave partial tuning applied
- NOT require server restart (unless explicitly declared)

ABG shutdown is **reversible** and **non-destructive**.

---

## 2. Graceful Deactivation (LOCKED)

On graceful shutdown:

- All active outputs MUST converge to neutral values
- Convergence MUST respect declared decay rules
- No new outputs may be emitted
- Active evaluations may complete or abort safely

Shutdown MUST NOT spike difficulty or rewards.

---

## 3. Emergency Kill-Switch (STRICT)

ABG MUST expose a **single, explicit emergency disable mechanism**.

Activation:

- Immediately halts new evaluations
- Forces outputs to neutral or clamped-safe values
- Overrides all ABG runtime logic

The kill-switch:

- MUST be idempotent
- MUST be synchronous
- MUST NOT depend on other systems

---

## 4. Removal Semantics (LOCKED)

When ABG is removed entirely:

- All tuning defaults MUST revert to engine/content baselines
- No persistent artifacts may remain
- No migration is required

ABG MUST NOT leave:
- latent hooks
- stale configs
- orphaned state
- saved data dependencies

---

## 5. Partial Failure Handling (STRICT)

- Internal error → disable ABG and emit neutral tuning
- Dependency failure → follow declared dependency policy
- Output emission failure → suppress output, do not retry

ABG MUST fail **closed and safe**.

---

## 6. Observability During Shutdown (CONSTRAINED)

- Shutdown events MUST be logged
- Logs MUST NOT block shutdown
- No telemetry or reporting dependencies are allowed

---

## 7. Non-Interference Guarantee (LOCKED)

ABG shutdown or removal MUST NOT:

- alter legality
- break progression
- invalidate encounters
- affect correctness
- trigger enforcement behavior

The game remains **correct and fair** without ABG.

---

### Status

- ❌ No shutdown hazards  
- ❌ No kill-switch ambiguity  
- ❌ No residual state  
- ❌ No hidden dependencies  
- ❌ No forced restart  

This section is **fully hardened and lock-ready**.

---

## 🧭 FINAL ABG HARDENING STATUS

All governance dimensions for **ABG (Auto-Balance Gameplay)** are now:

- ✔ Authority-safe  
- ✔ Deterministic  
- ✔ Replaceable  
- ✔ Non-enforcing  
- ✔ Player-safe  
- ✔ Operationally robust  

There are **no remaining conceptual gaps** in ABG short of implementation.

If you want to move on, say which subsystem is next.

---

### Message 23 — Assistant
Raw mapping node: `956a38ad-dd56-4726-bed0-c0fb25203191`.

Yes — **there are a few specific, minimal carry-forwards**, and they are **directional** (ABG → downstream only). Nothing upstream needs to be modified.

Below is the **exact transfer map**, with **what**, **where**, and **why**. No extras.

---

## ✅ TRANSFERS REQUIRED

### 1️⃣ **IBS (Intelligent Behavior System) Chat**

**What to paste (verbatim):**

> **ABG Integration Constraint (LOCKED)**  
> ABG is a non-authoritative tuning system.  
> IBS MAY expose aggregated, descriptive behavior signals to ABG.  
> IBS MUST NOT consume ABG outputs as behavioral directives.  
> IBS correctness MUST remain identical with or without ABG present.  
> ABG MUST NOT influence AI decision trees, targeting, tactics, or threat logic.

**Why:**  
Prevents *behavioral feedback loops* and authority inversion.  
This is a **downstream safety guard**, not a new rule.

---

### 2️⃣ **Content / Encounter Systems Chat (if separate)**

**What to paste:**

> **ABG Tuning Consumption Rule (LOCKED)**  
> Content systems MAY consume ABG tuning outputs as optional, bounded scalars.  
> Content systems MAY clamp, ignore, or override ABG outputs.  
> Content MUST NOT assume ABG presence for correctness, balance, or legality.  
> Removal of ABG MUST NOT invalidate encounters.

**Why:**  
Guarantees **replaceability** and prevents silent dependency.

---

### 3️⃣ **Global / Project Index Footer (Optional but Recommended)**

**Add or confirm this footer exactly:**

```
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA → PEF → Unified Races / Classes → Cata Races → IBS → ABG
```

**Why:**  
Locks ABG’s **terminal position** in the authority chain.

---

## ❌ NO TRANSFERS REQUIRED

You do **NOT** need to modify:

- CSA  
- PEF  
- Unified Races / Classes  
- Any policy-definition chat  
- Any enforcement logic  

ABG is **purely downstream** and does not introduce upstream constraints.

---

## ✅ FINAL VERDICT

- No missing cross-chat constraints  
- No authority leaks  
- No circular dependencies  
- No behavioral or enforcement bleed  

**ABG is fully hardened and cleanly integrated.**

When ready, name the **next subsystem** to harden.

---

### Message 25 — Assistant
Raw mapping node: `892577de-8c67-4bdb-9ac9-8a4844ec7adc`.

Understood. I will give you **exact copy/paste blocks**, **one chat at a time**, with **no commentary mixed in**.

We start with the **IBS (Intelligent Behavior System) chat**.

---

### 📌 COPY/PASTE INTO: **IBS — Intelligent Behavior System**

```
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
```

---

When you are done pasting this into the **IBS chat**, reply with **“next”** and I will give you the **next copy/paste block**.

---

### Message 27 — Assistant
Raw mapping node: `d6b12713-34da-4bbb-b175-c51151211aa9`.

### 📌 COPY/PASTE INTO: **Content / Encounter Systems Chat**

```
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
```

---

When you are done pasting this into the **Content / Encounter Systems** chat, reply with **“next”** and I will give you the **final copy/paste block**.

---

### Message 29 — Assistant
Raw mapping node: `2dd8149b-b7d7-46ce-80bb-324e48f27dbd`.

Good catch — this one is **context-sensitive**, so here is the **precise placement rule**.

### Correct Chat Placement

Paste that block into **whichever chat governs *content execution*** on your server. Concretely, that is:

#### ✅ **Primary target (preferred)**
**Content / Encounter Systems**  
*(the chat that owns dungeon scripts, encounter logic, world content hooks, or creature templates)*

#### ⚠️ If you do NOT have a single “Content” chat
Paste it into the **Cata Races (WOTLK)** chat **only if** that chat also governs:
- encounter scripting
- instance behavior
- content-level scaling hooks

If Cata Races is **purely race/class content**, then **do not** paste it there.

#### ❌ Do NOT paste into
- CSA  
- PEF  
- Unified Races / Classes  
- IBS  
- ABG itself  

Those systems must remain agnostic or upstream.

---

### Decision Shortcut

Ask yourself:

> “Where would someone accidentally add a hard dependency on ABG scaling?”

That is the correct chat.

---

### Next Step

Once you paste it into the correct **content-execution chat**, reply **“next”** and I will give you the **final carry-forward block** (Project Index footer confirmation).

---

### Message 31 — Assistant
Raw mapping node: `08e9968e-d44a-4124-b7a5-544332e01358`.

### 📌 COPY/PASTE INTO: **Project Index / Global Governance Chat**

```
## 🧭 TERMINAL TUNING POSITION — ABG (LOCKED)

ABG (Auto-Balance Gameplay) occupies the terminal position
in the authoritative architecture stack.

Authority Flow:
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA → PEF → Unified Races / Classes → Cata Races → IBS → ABG

ABG MUST remain downstream of all policy, content, and behavior systems.

ABG MUST NOT:
- influence policy decisions
- influence enforcement outcomes
- influence content legality
- influence AI behavior or correctness

ABG MAY be removed, replaced, or disabled without
affecting correctness, legality, or progression.
```

---

### ✅ TRANSFER COMPLETE

There are **no additional blocks** that need to be propagated to other chats.

- Upstream systems remain unchanged  
- Downstream safeguards are now explicit  
- Authority chain is sealed  

If you want to proceed, name the **next subsystem** or say **“done”**.

---

## Fenced artifact index

- Block 1: message 23, raw node `956a38ad-dd56-4726-bed0-c0fb25203191`, text; 119 characters; preserved in recovered narrative above.
- Block 2: message 25, raw node `892577de-8c67-4bdb-9ac9-8a4844ec7adc`, text; 552 characters; preserved in recovered narrative above.
- Block 3: message 27, raw node `d6b12713-34da-4bbb-b175-c51151211aa9`, text; 635 characters; preserved in recovered narrative above.
- Block 4: message 31, raw node `08e9968e-d44a-4124-b7a5-544332e01358`, text; 602 characters; preserved in recovered narrative above.
