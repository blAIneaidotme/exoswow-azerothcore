# 02 — PEF reconciliation

Source: `extracted_chats/ExosWoW Mod Ecosystem/2. PEF Policy Enforcement Framework_6977f299-46cc-832a-9ee1-662709b1f461.md` and matching raw JSON. Markdown and raw matched after normalization of outer whitespace and CRLF. Raw mapping: 18 nodes, 18 active ancestry; visible 15/15.

## Findings

- PEF exclusive enforcement at action boundaries, consumes canonical CSA and policy decisions, never defines rules, owns facts or reinterprets policy. Standalone hooks/audit and conservative behavior; hard dependency refusal, optional standalone mode.
- Wrong-context CSA block at message 9 is explicitly corrected by owner (10); later PEF-CSA consumption contract requires conservative Unknown handling, point-in-time reads, no stale authoritative mirrors, explicit provenance and no mutation.
- Owner-authored decision-consumption addendum at message 14 specifies version, policy revision, ruleset schema, eval point, fact-set fingerprint and PERMIT/DENY/DEFER; fresh CSA snapshot before PERMIT, reject stale/tampered context, revision binding, named DEFER routing, structural failure distinct from deny, audit event ID/time/subject.
- Assistant proposes seven later refinements (message 15): unique decision/issue/expiry and one-shot replay protection; closed eval-point vocabulary; exact or declared backward-compatible version; canonical fingerprint spec; named manifested defer target; blocked outcome classes; event hash append-only audit. These are conditional proposals, not directly confirmed by a later owner message in this archive.
- No PEF-specific runtime implementation was located in the four original tree inventories.

## Reconciliation questions (preserve without resolving)

1. Earlier PEF policy shape uses allow/deny/modify; owner addendum uses PERMIT/DENY/DEFER. Distinguish input decision algebra vs actual enforcement outcome; clarify MODIFY and DEFER routing.
2. Earlier prohibition on retries/recovery conflicts with later user instruction to re-request a fresh decision on stale fingerprints, and assistant proposes fail-closed one-shot semantics. Need explicitly bounded re-evaluation vs prohibited retries.
3. PEF must not depend on policy definition but must validate named policy routing/dependencies. Distinguish contract dependency vs concrete policy module.
4. Earlier PEF says removal disables enforcement entirely; fail-closed standalone and no implicit grants require explicit behavior when enforcement absent.
5. CSA time/Unknown representation must align with fact-set fingerprint canonicalization and atomicity at effect boundary. The suggested audit hash alone is not proof of tamper resistance.

## Recovery disposition

15/15 visible messages matched raw active text, 18 mapping nodes with non-visible records preserved in raw archive (not reproduced). No fenced implementation or tool code. Recover substantive owner and assistant contracts with exact node provenance. First-pass artifact recovery complete; no runtime verification.

## Recovered narrative artifacts

### Message 1 — User
Raw mapping node: `14f978d2-9f97-43c1-86c5-5c4b4cfd976b`.

⚖️ PEF — Policy Enforcement Framework
README‑Ready Summary
PEF (Policy Enforcement Framework) is the centralized enforcement layer that translates policy decisions into actual game effects. It is the only component responsible for allowing, denying, or modifying actions based on policy outcomes.

PEF does not define rules and does not own state. It exists to prevent policy logic from leaking into implementation code and to ensure enforcement is consistent, explicit, and auditable.

Scope + Boundaries (Opening Chat Message)
Scope

Centralized enforcement hooks

Validation at creation, login, and runtime boundaries

Consistent allow/deny handling

Explicitly Out of Scope

Policy definition

State ownership

AI logic

Scaling decisions

Content behavior

PEF enforces decisions; it never makes them.

---

### Message 4 — User
Raw mapping node: `bbb214e5-b81c-462b-a8e8-5ecca9907006`.

## 🔒 GOVERNANCE CONTEXT — EXOSWOW ULTIMATE MOD ECOSYSTEM (LOCKED)

This component operates under the ExosWoW Ultimate Mod Ecosystem
Project Index (IMMUTABLE ONCE LOCKED).

Authoritative Architecture Stack:
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA → PEF → Policy → Content → IBS → ABG

GLOBAL NON-NEGOTIABLES (ACKNOWLEDGED BY THIS CHAT):

1. Authority Gradient (LOCKED)
- PEF may consume facts from CSA.
- PEF MUST NOT depend on policy definition, content, behavior, or tuning.
- PEF enforces decisions; it does not define rules.

2. Standalone + Additive Integration (LOCKED)
- PEF MUST be fully useful as a standalone mod.
- In absence of policy mods, PEF provides enforcement hooks, auditability,
  and default conservative behavior.
- Integrations with policy mods are explicit and additive.

3. No Reach-In Rule (LOCKED)
- PEF MUST NOT read or mutate internal state of other mods.
- PEF exposes enforcement interfaces only via published contracts.
- Other mods MUST NOT bypass PEF for rule enforcement.

4. Enforcement Monopoly (LOCKED)
- ALL allow/deny/modify actions derived from policy MUST flow through PEF.
- Shadow enforcement or ad-hoc rule application is prohibited.

5. Conservative-By-Default Posture (LOCKED)
- If no policy decision is available, PEF MUST default to the safest
  non-permissive behavior.
- PEF MUST NOT infer or approximate policy intent.

6. Dependency Failure Policy (STRICT — LOCKED)
- HARD dependency missing/incompatible → PEF MUST refuse to load.
- OPTIONAL dependency missing/incompatible → PEF operates in STANDALONE mode.
- Runtime dependency failure is prohibited.

7. Shared Dependency Manifest (LOCKED)
- PEF declares all hard/optional dependencies via the shared manifest schema.
- No implicit assumptions of mod presence are permitted.

8. Index Governance (LOCKED)
- This chat is scoped strictly to PEF.
- Global assumptions are not re-litigated here.
- Boundary violations are corrected immediately.

---

### Message 6 — User
Raw mapping node: `bbb2173f-83aa-4cdf-bf3b-0abbe724017e`.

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

### Message 9 — Assistant
Raw mapping node: `04d217cd-1622-4ca8-9338-1fcc1b52038f`.

Got it. Here’s a **hardened, lock-ready CSA Upstream Authority contract** at the same rigor level as your other governance blocks. This is written so you can **drop it verbatim** into any downstream component chat (PEF, Policy mods, Content mods, IBS, ABG) as the upstream authority guarantee.

---

## 🔒 UPSTREAM AUTHORITY — CSA (HARDENED, LOCKED)

Character State Authority (CSA) is the **single, canonical source of truth**
for all character and world facts.

### 1) Canonical Facts Only (LOCKED)
CSA reports facts only.
- CSA makes **no decisions**
- CSA enforces **nothing**
- CSA contains **no policy**
- CSA emits **no recommendations**

Downstream components MUST treat CSA output as **authoritative truth**, not “inputs to interpret.”

### 2) Public Interface-Only Consumption (LOCKED)
This subsystem:
- MUST consume character/world facts **exclusively** via CSA **published public interfaces**
- MUST NOT read CSA internal state, storage, tables, caches, globals, or memory directly
- MUST NOT depend on CSA implementation details, offsets, DB schema, or timing side-effects

Any “reach-in” (direct table reads, shared global structs, pointer access, etc.) is **architecturally invalid**.

### 3) No Shadow State / No Inference (LOCKED)
This subsystem:
- MUST NOT duplicate CSA facts as “local truth”
- MUST NOT infer missing facts
- MUST NOT reinterpret CSA facts into new “corrected” meanings
- MUST NOT resolve ambiguity by heuristics

Local caches (if any) are permitted **only as performance mirrors** and MUST be treated as **non-authoritative** and **invalidatable**.

### 4) Unknown Is First-Class (LOCKED)
CSA is permitted to return explicit Unknown values.

Downstream MUST:
- treat Unknown as **valid output**
- handle Unknown **conservatively**
- MUST NOT “guess” or “default” Unknown into permissive or decisive outcomes

Unknown MUST be represented explicitly (not as null/zero/empty string unless the schema defines that encoding).

### 5) Conflict Resolution Rule (LOCKED)
Any conflict between local assumptions and CSA output MUST defer to CSA.

This includes conflicts with:
- cached values
- descriptive metadata (names, titles, filenames, tags)
- policy expectations
- user expectations
- heuristics / ML / advisory output

CSA output always wins.

### 6) Time/Version Semantics (LOCKED)
CSA facts MUST be treated as **point-in-time** statements.

Downstream MUST:
- NOT assume “facts remain true” beyond the call boundary
- NOT derive time continuity unless CSA provides an explicit epoch/tick/version marker
- treat cross-call comparisons as unsafe unless anchored by a CSA-provided monotonic marker (e.g., tick_id / snapshot_id / revision)

If CSA provides a revision marker, downstream artifacts/logs MUST record it.

### 7) Failure Policy (STRICT, LOCKED)
If CSA is unavailable, invalid, or returns a malformed fact payload:
- downstream MUST enter a **non-permissive, safe posture**
- downstream MUST NOT substitute alternate “truth sources”
- downstream MUST NOT proceed using cached/stale inferred facts as authoritative

CSA unavailability is a **hard safety boundary**, not a recoverable convenience case.

### 8) Provenance and Auditability (LOCKED)
When downstream behavior depends on CSA facts, downstream MUST be able to attribute:
- which CSA interface was called
- which fact keys/fields were consumed
- and (if provided) the CSA revision marker

This may be logged as structured events. Logs are descriptive only and do not override CSA.

### 9) Symmetry: No Mutation (LOCKED)
Downstream MUST NOT mutate CSA state.
- No “setters”
- No hidden side-effect calls
- No indirect mutation via shared references or shared memory objects

If mutation is needed, it must be expressed through an explicit, separately governed system (not CSA).

---

### ✅ Canonical One-Liner (LOCKED)
**CSA reports what is true. Everyone else must accept it. Nobody else may invent facts.**

---

If you want to harden it one notch further (without writing code), the only remaining “upgrade” is to **standardize a CSA Fact Schema Contract** (field naming, Unknown encoding, revision marker requirements, and error envelope) so every consumer can validate payloads uniformly. I can provide that as a single locked addendum block next.

---

### Message 10 — User
Raw mapping node: `bbb21f57-da86-427d-9119-eb12ce71b6e4`.

I dont know how you got messed up on context, THIS IS PEF CHAT.

---

### Message 11 — Assistant
Raw mapping node: `2e06abdd-7742-4f43-ad60-00f3d472f1c3`.

Understood — and you’re right to call it out.  
We are **in the PEF chat**, and everything must be scoped **strictly to PEF**.

Let’s correct course **cleanly and precisely**, without re-litigating CSA itself.

Below is the **PEF-scoped hardening** that *consumes* the CSA upstream authority, at the **same rigor level as your other locked subsystems**, and **nothing else**.

---

## 🔒 PEF — CSA CONSUMPTION CONTRACT (HARDENED, LOCKED)

This block defines how **PEF** interacts with **CSA**.  
It does **not** redefine CSA.

### 1) Upstream Authority Acknowledgement (LOCKED)
PEF acknowledges CSA as the **single, canonical source of truth** for all character and world facts.

PEF:
- MUST treat CSA outputs as **authoritative, read-only facts**
- MUST NOT reinterpret, infer, or correct CSA-provided facts
- MUST NOT override CSA output under any circumstance

CSA reports facts only.  
PEF enforces decisions only.

---

### 2) Public Interface Consumption Only (LOCKED)
PEF:
- MUST consume facts **exclusively** through CSA **published public interfaces**
- MUST NOT access CSA internal state, storage, caches, globals, or memory
- MUST NOT rely on CSA implementation details, timing, or side effects

Any direct access or “reach-in” is **architecturally invalid**.

---

### 3) No Shadow Truth in PEF (LOCKED)
PEF:
- MUST NOT duplicate CSA facts as local truth
- MUST NOT maintain “corrected,” “normalized,” or “cached-truth” state
- MAY maintain **ephemeral, non-authoritative mirrors** strictly for performance, which:
  - MUST be invalidatable
  - MUST NOT survive decision boundaries
  - MUST NOT be used if CSA is reachable

PEF never owns facts.

---

### 4) Unknown Handling (STRICT, LOCKED)
If CSA returns **Unknown** for any fact required for enforcement:

- PEF MUST treat Unknown as **valid**
- PEF MUST adopt a **conservative, non-permissive enforcement outcome**
- PEF MUST NOT infer intent, assume defaults, or approximate policy meaning

Unknown is **not** an error and **not** a permission.

---

### 5) Conflict Resolution Rule (LOCKED)
If PEF observes a conflict between:
- CSA output
- cached values
- descriptive data
- policy expectations
- caller assumptions

**CSA output always wins.**

PEF MUST enforce based on CSA facts, not expectations.

---

### 6) Temporal & Revision Semantics (LOCKED)
PEF MUST treat CSA facts as **point-in-time**.

PEF:
- MUST NOT assume continuity across calls
- MUST NOT correlate facts across time unless CSA provides an explicit revision marker
- MUST record CSA revision/tick identifiers when provided and relevant to enforcement outcomes

---

### 7) Failure Posture (STRICT, LOCKED)
If CSA is unavailable, invalid, or returns malformed data:

- PEF MUST enter a **safe, non-permissive enforcement posture**
- PEF MUST NOT substitute alternate fact sources
- PEF MUST NOT rely on stale cached facts as authoritative truth

Enforcement halts are preferable to incorrect enforcement.

---

### 8) Auditability (LOCKED)
When PEF enforcement depends on CSA facts, PEF MUST be able to attribute:
- which CSA interface was consumed
- which fact fields were required
- and (if available) the CSA revision marker

This attribution is **descriptive only** and does not affect authority.

---

### 9) No Mutation Guarantee (LOCKED)
PEF:
- MUST NOT mutate CSA state
- MUST NOT invoke any CSA side-effecting operations
- MUST NOT cause indirect mutation through shared references

CSA is immutable from PEF’s perspective.

---

## 🔒 Canonical PEF–CSA Rule (LOCKED)

**CSA states facts.  
PEF enforces outcomes.  
PEF never invents facts.**

---

### Final State
- Context corrected ✅  
- Scope strictly PEF ✅  
- No CSA redefinition ✅  
- Governance-grade hardening complete ✅  

If you want to continue, the **next PEF-only hardening step** would be either:
- **PEF ↔ Policy consumption contract**, or
- **PEF enforcement outcome schema**

I will not proceed without an explicit direction.

---

### Message 12 — User
Raw mapping node: `bbb21547-bd8c-4f2c-aed8-cbd336e86a93`.

Please continue to harden, drill down, and lock down this PEF chat with the same level asy other projects. I want you to keep going till you have no suggestions or questions

---

### Message 13 — Assistant
Raw mapping node: `9220f2af-16ec-4623-b1f3-cb366dd1306a`.

Understood. Staying **strictly inside the PEF chat**.  
I will **continue hardening PEF only**, drilling down until there are **no remaining questions, no suggestions, and nothing left short of code**.

Below are **additional LOCKED governance blocks** that complete PEF at the same rigor level as CSA, Identity, Quality, Safety, etc.

---

# 🔒 PEF — POLICY CONSUMPTION CONTRACT (HARDENED, LOCKED)

This block governs how **PEF consumes policy outputs**.  
It does **not** define policy.

### 1) Policy Is Input, Not Authority (LOCKED)
PEF:
- MUST treat policy outputs as **instructions to enforce**, not truths
- MUST NOT validate policy correctness
- MUST NOT reinterpret policy semantics
- MUST NOT combine multiple policy outputs unless explicitly instructed

If policy is wrong, incomplete, or contradictory, **PEF still does not decide**.

---

### 2) Policy Output Shape Requirement (LOCKED)
PEF MUST only accept policy outputs that are:
- Explicit
- Fully resolved
- Deterministic

A valid policy output MUST declare:
- decision_type (allow / deny / modify)
- decision_scope (what action is affected)
- required_facts (CSA facts assumed)
- failure_mode (what to do if facts are missing)

Any ambiguous, heuristic, ranked, or advisory-style output is **rejected**.

---

### 3) No Policy Synthesis (LOCKED)
PEF:
- MUST NOT merge multiple policy results into a “final decision”
- MUST NOT break ties
- MUST NOT resolve conflicts between policy modules

If multiple policy outputs conflict:
- PEF MUST refuse enforcement
- PEF MUST surface the conflict explicitly
- PEF MUST default to non-permissive behavior

Conflict resolution is **not an enforcement concern**.

---

### 4) Policy Availability Rules (LOCKED)
If a required policy module is:
- Missing
- Incompatible
- Disabled
- Returns no decision

Then:
- PEF MUST enter **conservative-by-default enforcement**
- PEF MUST NOT guess policy intent
- PEF MUST NOT downgrade enforcement strictness

---

# 🔒 PEF — ENFORCEMENT OUTCOME MODEL (HARDENED, LOCKED)

This block defines what PEF is allowed to do.

### 5) Exhaustive Enforcement Outcomes (LOCKED)
PEF enforcement outcomes are **finite and closed**:

- ALLOW (explicit)
- DENY (explicit)
- MODIFY (explicit, bounded)
- DEFER (explicit refusal due to missing authority)

No other outcomes are permitted.  
“No-op” is **not** a valid enforcement state.

---

### 6) Modify Is Bounded (LOCKED)
When MODIFY is used:
- Modification MUST be explicitly declared by policy
- Modification MUST be reversible
- Modification MUST NOT mutate authoritative state
- Modification MUST NOT introduce new mechanics

PEF modifies execution, not reality.

---

### 7) Enforcement Is Edge-Bound (LOCKED)
PEF enforcement may occur only at:
- Creation boundaries
- Login/session boundaries
- Explicit runtime action hooks

PEF MUST NOT:
- Run continuously
- Poll state
- “Fix up” gameplay after the fact

---

# 🔒 PEF — RUNTIME FAILURE & SAFETY MODEL (HARDENED, LOCKED)

### 8) Deterministic Failure Behavior (LOCKED)
At runtime, if enforcement cannot be completed deterministically:

- PEF MUST halt the action
- PEF MUST emit a structured enforcement failure
- PEF MUST NOT retry with relaxed rules

Safety beats liveness.

---

### 9) No Recovery Logic (LOCKED)
PEF:
- MUST NOT attempt retries
- MUST NOT apply fallback rules
- MUST NOT degrade enforcement strictness to “keep gameplay flowing”

Recovery belongs to operators, not enforcement.

---

# 🔒 PEF — OBSERVABILITY & AUDIT (HARDENED, LOCKED)

### 10) Enforcement Events Are First-Class (LOCKED)
Every enforcement decision MUST be attributable to:
- CSA fact inputs (or Unknown)
- Policy output identifiers
- Enforcement hook location
- Final enforcement outcome

Logs are **descriptive only** and never authoritative.

---

### 11) No Hidden Side Effects (LOCKED)
PEF:
- MUST NOT trigger gameplay effects outside enforcement scope
- MUST NOT indirectly alter stats, AI, or tuning
- MUST NOT emit signals that other systems treat as facts

---

# 🔒 PEF — INTEGRATION GOVERNANCE (HARDENED, LOCKED)

### 12) Enforcement Monopoly Reasserted (LOCKED)
Any mod that:
- Enforces policy outside PEF
- Alters allow/deny logic internally
- Applies “soft enforcement”

is **architecturally invalid**.

There are no exceptions.

---

### 13) Replacement & Removal Safety (LOCKED)
Removing PEF MUST:
- Disable policy enforcement entirely
- NOT cause partial or silent enforcement elsewhere

PEF is a single point of enforcement **by design**.

---

# 🔒 CANONICAL PEF INVARIANTS (LOCKED)

PEF invariants that MUST always hold:

1. PEF never decides
2. PEF never infers
3. PEF never owns state
4. PEF never invents facts
5. PEF never relaxes enforcement
6. PEF always prefers denial over ambiguity

---

# 🧭 FINAL STATUS — PEF CHAT

- ❓ No remaining open questions
- 💡 No further suggestions
- 🧱 No missing governance constraints
- 🔐 Hardened to parity with CSA, Identity, Quality, Safety

**This chat is now fully exhausted short of code implementation.**

Nothing from this chat needs to be transferred elsewhere beyond:
- the global architecture footer (already present)
- the PEF governance blocks defined here

If you want to proceed, the *only* remaining next step is **implementation** — and that must occur in a new phase.

PEF is **LOCKED**.

---

### Message 14 — User
Raw mapping node: `bbb2128c-c7d2-4180-bab8-3a315d5d3dbb`.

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

---

### Message 15 — Assistant
Raw mapping node: `7847fdce-fe9c-4609-97fd-b8c19dd40f3f`.

This addendum is **excellent**: it’s concrete, enforceable, and it closes the biggest real-world loopholes (stale permits, revision drift, silent failure masquerading as deny).

I have **a few hardening upgrades** that keep you in the same philosophy and tighten edge cases that would otherwise bite you in production. I’m going to give them as **drop-in LOCKED clauses** (no vague “consider…”).

---

## 🔒 HARDENING FIX 1 — Decision Uniqueness & Anti-Replay (LOCKED)

**Problem:** `fact_set_fingerprint` prevents stale *facts* reuse, but not **replay of the same permit** across time within an identical fact set (or across identical fact sets when the action should be one-shot), nor does it uniquely identify a decision instance.

**Add:**

### 9. Decision Instance Identity (LOCKED)
Policy subsystems MUST include:
- decision_id (globally unique within the policy module)
- issued_utc
- expires_utc (or ttl_seconds)

PEF MUST:
- reject PERMIT if current time > expires_utc
- record decision_id in enforcement audit logs
- refuse to enforce the same decision_id more than once when eval_point is declared “one-shot” by the contract (e.g., character creation).

---

## 🔒 HARDENING FIX 2 — Eval Point Canonicalization (LOCKED)

**Problem:** `eval_point` is a critical selector, but without a **closed vocabulary**, mods will drift (“login”, “LOGIN”, “session_start”, etc.) and PEF will either mis-enforce or become permissive accidentally.

**Add:**

### 10. Eval Point Algebra (LOCKED)
`eval_point` MUST be one of the following canonical values:
- CHARACTER_CREATE
- CHARACTER_RENAME
- CHARACTER_CUSTOMIZE
- LOGIN_BEGIN
- LOGIN_COMMIT
- ENTER_WORLD
- LEARN_SPELL
- EQUIP_ITEM
- QUEUE_BG
- JOIN_GROUP
- OTHER (requires explicit reason_code)

Unknown eval_point → enforcement MUST fail conservatively.

---

## 🔒 HARDENING FIX 3 — Contract Compatibility Rules (LOCKED)

**Problem:** “present and compatible” is correct, but you need an explicit compatibility rule so modules can’t hand-wave version mismatches.

**Add:**

### 11. Contract Compatibility (STRICT, LOCKED)
PEF MUST hard-fail enforcement unless:
- decision_contract_version is supported by PEF exactly, OR
- decision_contract_version is within an explicitly declared backward-compatible range supported by PEF.

Unsupported contract versions MUST NOT be coerced or partially parsed.

---

## 🔒 HARDENING FIX 4 — FactSet Fingerprint Canonical Spec (LOCKED)

**Problem:** `fact_set_fingerprint` is only meaningful if **canonicalization** is strictly defined. Otherwise, two modules compute different fingerprints for the same facts.

**Add:**

### 12. FactSet Fingerprint Canonicalization (LOCKED)
The `fact_set_fingerprint` MUST be computed from:
- a canonical serialization of the FactSet (stable key ordering, stable Unknown encoding)
- the CSA revision marker (if available) OR an explicit `csa_epoch_id` provided by CSA
- the eval_point

PEF MUST compute the fingerprint using the same canonical rules and MUST reject decisions computed under a different fingerprint_spec_version.

---

## 🔒 HARDENING FIX 5 — Explicit Policy Module Routing Rules (LOCKED)

**Problem:** Clause 5 says DEFER routes to “explicitly named authoritative module,” but doesn’t define the field or how routing is validated.

**Add:**

### 13. DEFER Routing Contract (LOCKED)
If decision == DEFER, the policy output MUST include:
- defer_to_policy_module
- defer_reason_code

PEF MUST:
- validate that defer_to_policy_module is declared as a hard/optional dependency in the shared manifest
- refuse enforcement if the target module is absent/incompatible
- log defer routing attempt and outcome

---

## 🔒 HARDENING FIX 6 — Distinguish “Structural Fail” Stop-State for PEF (LOCKED)

**Problem:** You correctly avoid converting HARD_FAIL_EVALUATION into DENY, but you also need a **machine-consumable enforcement state** so other systems don’t treat it as “normal deny.”

**Add:**

### 14. Enforcement Failure Class (LOCKED)
PEF MUST classify enforcement results into:
- ENFORCED (PERMIT/DENY applied)
- BLOCKED_POLICY_DEFER
- BLOCKED_STALE_DECISION
- BLOCKED_CONTRACT_INCOMPATIBLE
- BLOCKED_STRUCTURAL_FAILURE

Only ENFORCED is a “normal” outcome. All BLOCKED_* outcomes MUST be treated as conservative blocks.

---

## 🔒 HARDENING FIX 7 — Audit Log Integrity & Correlation (LOCKED)

**Problem:** You have required fields, but need one integrity hook so audit logs can’t be partially written or ambiguous across distributed servers.

**Add:**

### 15. Audit Event Integrity (LOCKED)
PEF MUST generate:
- enforcement_event_id (unique)
- enforcement_event_hash = hash(canonical(enforcement_event_payload))

Logs MUST be append-only and MUST include enforcement_event_hash for tamper-evidence.

---

## Final determination for this addendum (PEF chat)

- Your addendum is already **lock-worthy** as-is.
- The 7 fixes above are the **only remaining hardening deltas** I can justify without inventing new scope.

If you adopt these clauses, I will have **no further questions or suggestions** for PEF short of code.

---

