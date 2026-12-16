# PCI — Policy & Capability Introspection — conversation reconciliation

Status: historical concept recovery; not implemented or newly approved.

## Source evidence

- Markdown: `extracted_chats/ExosWoW Mod Ecosystem/8. PCI — Policy & Capability Introspection_697a8637-cd84-8329-8f67-c732bcb4de62.md` (blob `873d1e44d15081a0aa96cdb74a565fe7708e01a4`)
- Raw: `extracted_chats/ExosWoW Mod Ecosystem/8. PCI — Policy & Capability Introspection_697a8637-cd84-8329-8f67-c732bcb4de62.raw.json` (blob `1950a4639b8c047a70b9bb7d2c7e6c48220cbb11`)
- Conversation: `697a8637-cd84-8329-8f67-c732bcb4de62`
- Active branch: 3/3 raw nodes; 2/2 human-visible messages verified against raw text.
- Message 1, user: `e791e5a1-7868-49e2-928e-9f222485a895`
- Message 2, assistant: `d20ade24-e3c7-4800-adf6-177f82a404f9`
- Fenced blocks: 0. No separately verified runtime implementation. No matching dedicated module identified in the original four-repository inventory; this is a concept record, not proof that related functionality never existed.

## Findings

- Scope: Read-only explanations of published policy, decisions and capabilities, not a decision engine.
- Outstanding decisions: Explanation scope, capability source, schema, reverse dependencies and unknown/partial data handling remain open. Do not infer hidden enabling conditions.
- Cross-component reconciliation: Separate policy/capability introspection from EWOS contextual explanation and ExosInsight display; no authority or secret internal logic exposure.
- The user supplied the concept contract; the assistant reviewed it and proposed clarifications. No subsequent owner affirmation of those suggestions appears in this conversation. Treat the initial contract as historical user direction and suggestions as unapproved proposals.

## Recovered user concept (verbatim from the visible export)

## 🧭 PCI — Policy & Capability Introspection (CONCEPT / OPTIONAL)

PCI (Policy & Capability Introspection) is a proposed, OPTIONAL
explainability and introspection component in the
ExosWoW Ultimate Mod Ecosystem.

PCI provides READ-ONLY visibility into policy decisions and enforcement
outcomes for tooling, UI, addons, and operator diagnostics.

This chat exists to park, refine, or discard the concept.
No implementation commitment is implied.

---

## 🔒 GOVERNANCE CONTEXT — EXOSWOW ULTIMATE MOD ECOSYSTEM (LOCKED)

This component operates under the ExosWoW Ultimate Mod Ecosystem
Project Index (IMMUTABLE ONCE LOCKED).

Authoritative Architecture Stack:
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA / WSA → PEF → Policy → Content → IBS → ABG

PCI sits ADJACENT to policy and enforcement as an EXPLANATION layer only.

---

## INTENDED ROLE (EXPLANATION ONLY)

PCI exposes:
- WHY a policy decision was made
- WHICH policy rule applied
- WHAT enforcement outcome occurred
- WHAT capabilities are currently active or inactive

Examples (non-exhaustive):
- “Why can’t I equip this?”
- “Why is Hard Mode active?”
- “Which rule denied this action?”
- “What conditions would allow this?”

PCI MUST NOT:
- define policy
- enforce rules
- alter outcomes
- grant or deny permissions
- influence gameplay behavior

---

## GLOBAL NON-NEGOTIABLES (ACKNOWLEDGED BY THIS CHAT)

1. Non-Authoritative Introspection (LOCKED)
- PCI is READ-ONLY and EXPLANATORY.
- PCI MUST NOT influence any decision path.

2. Standalone + Additive Integration (LOCKED)
- PCI MUST be useful as a standalone diagnostics / UI mod.
- Integration with addons and UI systems is additive and optional.
- No mod may require PCI to function.

3. No Reach-In Rule (LOCKED)
- PCI consumes published facts, policy outputs, and enforcement outcomes
  ONLY via declared interfaces.
- PCI MUST NOT read or mutate internal state of other mods.

4. Enforcement & Policy Prohibition (LOCKED)
- PCI MUST NOT apply enforcement.
- PCI MUST NOT redefine or reinterpret policy logic.

5. Conservative-by-Default Posture (LOCKED)
- If explanation data is unavailable or incomplete, PCI MUST report
  “unknown” rather than infer.

6. Dependency Failure Policy (STRICT — LOCKED)
- PCI MUST have no HARD dependencies on other ExosWoW mods.
- OPTIONAL integrations MUST degrade cleanly.
- Runtime dependency failure is prohibited.

7. Shared Dependency Manifest (LOCKED)
- PCI declares consumed interfaces and exported explanation APIs
  via the shared manifest schema.
- Silent assumptions of policy or enforcement presence are prohibited.

8. Index Governance (LOCKED)
- This chat is scoped strictly to PCI concept and governance.
- Global assumptions are not re-litigated here.
- Boundary violations are corrected immediately.

---

## STATUS

- Component: OPTIONAL / EXPLAINABILITY / CONCEPT
- Authority: NONE
- Standalone: YES
- Removable: YES (loss of transparency only)

Removing PCI MUST NOT affect gameplay, legality, or correctness.

## Historical assistant review (verbatim; not approval)

Understood. I’ll treat this exactly as you intend: **conceptual hardening only**, no implementation drift, no relitigation of global architecture, and no authority creep.

Below is a **precise review** of PCI as specified, followed by **targeted questions and concrete hardening suggestions**. If none of these are accepted or needed, then conceptually PCI is already “done” and can remain parked.

---

# PCI — CONCEPTUAL REVIEW

At a high level:  
**PCI is well-positioned, well-bounded, and correctly non-authoritative.**  
It cleanly mirrors the design philosophy you’ve enforced everywhere else: *facts and decisions live elsewhere; PCI only explains what already happened.*

The adjacency model (policy/enforcement → PCI) is sound and does **not** violate the stack order.

That said, there are **four conceptual pressure points** worth addressing now, before code ever exists.

---

# 1. EXPLANATION SCOPE BOUNDARY (CLARIFY)

### Current State
PCI “explains”:
- why a decision was made  
- which rule applied  
- what enforcement outcome occurred  
- what capabilities are active/inactive  

### Hidden Risk
Without an explicit scope guard, PCI could accidentally drift into:
- *counterfactual reasoning* (“what would have happened if…”)  
- *policy simulation* (“if X then allowed”)  
- *decision justification narratives* that appear authoritative  

### Hardening Suggestion (Conceptual Rule)

Add a **strict explanation scope constraint**:

> PCI MAY ONLY explain:
> - decisions that have already occurred
> - enforcement outcomes that were actually applied
> - rules that were actually evaluated
>
> PCI MUST NOT:
> - simulate alternate outcomes
> - speculate on hypothetical policy paths
> - predict future eligibility or permission

This keeps PCI **post-hoc only**, never forward-looking.

If you *do* want “what conditions would allow this?” (as in your examples), that should be **explicitly framed as descriptive**, not evaluative:

> “Based on published policy rules, the following conditions are referenced by Rule X.”

Not: “You would be allowed if…”

---

# 2. CAPABILITY VISIBILITY — DEFINE SOURCE OF TRUTH

### Current State
PCI exposes:
> “WHAT capabilities are currently active or inactive”

### Question (Important)
**Where do capabilities come from, authoritatively?**

Possibilities:
- Policy outputs
- Enforcement results
- Derived runtime state
- A dedicated “capability exposure interface”

If this is not nailed down, PCI risks:
- reconstructing capability state heuristically
- diverging from enforcement reality
- exposing stale or partial information

### Conceptual Fix (One Line Rule)

> PCI MUST treat capability state as **reported fact**, never inferred state.

And explicitly:

> If no authoritative capability interface exists, PCI MUST report capability status as UNKNOWN.

This aligns perfectly with your **conservative-by-default posture**.

---

# 3. EXPLANATION DATA CONTRACT (MISSING BUT IMPORTANT)

You correctly forbid PCI from reaching into internals — good.  
But that implies something else must exist:

### Missing Concept
A **minimal explanation contract** exposed by policy / enforcement layers.

Without defining this *conceptually*, PCI risks becoming:
- vague (“rule denied this” with no structure)
- brittle (dependent on internal naming)
- inconsistent across mods

### Suggested Conceptual Artifact (No Code)

Define a **Policy Explanation Record (PER)** conceptually:

Fields (example, not prescriptive):
- decision_id (opaque)
- policy_rule_id (stable identifier)
- decision_outcome (ALLOW / DENY / MODIFY)
- enforcement_action (if any)
- evaluated_conditions (symbolic, not executable)
- timestamp
- authority_source (policy / enforcement)

Rule:

> PCI may only display explanation data that is explicitly published in this form (or equivalent).

This prevents PCI from becoming a **policy archaeologist**.

---

# 4. UI / ADDON CONSUMERS — PREVENT REVERSE DEPENDENCY

You already state:
> “No mod may require PCI to function.”

Good. One more subtle risk remains:

### Risk
UI authors may begin to:
- rely on PCI strings for logic
- parse explanation text
- conditionally enable UI features based on PCI output

That would silently re-introduce authority.

### Hardening Rule (Recommended)

> PCI outputs are **diagnostic-grade only**.
> They are NOT guaranteed stable, machine-parsable, or complete.
> Any consumer treating PCI output as logic is misusing the system.

This mirrors how logs are treated in robust systems.

---

# 5. FAILURE & PARTIAL VISIBILITY (CONFIRMATION)

You already say:
> If explanation data is unavailable or incomplete, PCI MUST report “unknown”.

This is excellent and consistent with:
- CSA fact exposure
- your quality/ambiguity rules
- advisory non-authority posture

**No changes suggested here.**  
This is already correct.

---

# DIRECT QUESTIONS (ANSWER ONLY IF YOU WANT)

These are *not* blockers — just clarification checks:

1. Do you want PCI to expose **rule identifiers** (stable IDs), or only human-readable names?
2. Should PCI explanations be **time-scoped** (e.g., “this was true at login”) or always “current view”?
3. Is PCI allowed to aggregate explanations across multiple subsystems in one response, or strictly one source at a time?

If you don’t answer these now, PCI can still remain conceptually valid — they can be deferred.

---

# FINAL ASSESSMENT

**PCI is conceptually sound and does not violate any ecosystem constraints.**  
It aligns cleanly with:

- Non-authority doctrine  
- Read-only introspection  
- Optional / removable design  
- Conservative failure handling  

With the **four hardening clarifications above**, PCI can safely remain parked indefinitely without risking future architectural drift.

If you want:  
- I can produce a **LOCKED GOVERNANCE ADDENDUM** for PCI  
- Or confirm that **nothing from PCI needs to propagate to other chats**

If you do **not** want either, then conceptually:

> **PCI is complete at the concept level.**

Your call.
