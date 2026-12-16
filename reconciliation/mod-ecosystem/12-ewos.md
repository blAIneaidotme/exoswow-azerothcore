# EWOS — Explain-Why Overlay System — conversation reconciliation

Status: historical concept recovery; not implemented or newly approved.

## Source evidence

- Markdown: `extracted_chats/ExosWoW Mod Ecosystem/12. EWOS — Explain-Why Overlay System_697a8841-efd8-832e-b036-e81526411f43.md` (blob `495d40d90e64bcdd67524adc6ccc08fb49763ac2`)
- Raw: `extracted_chats/ExosWoW Mod Ecosystem/12. EWOS — Explain-Why Overlay System_697a8841-efd8-832e-b036-e81526411f43.raw.json` (blob `6cd1507ae721bdf64a198705079ff30d73047071`)
- Conversation: `697a8841-efd8-832e-b036-e81526411f43`
- Active branch: 3/3 raw nodes; 2/2 human-visible messages verified against raw text.
- Message 1, user: `f2d3695c-5dc2-4198-8d26-000e509101c7`
- Message 2, assistant: `ae79fabb-5ffb-43ed-9bbb-2a9419a23e60`
- Fenced blocks: 0. No separately verified runtime implementation. No matching dedicated module identified in the original four-repository inventory; this is a concept record, not proof that related functionality never existed.

## Findings

- Scope: Contextual explanations of published facts and outcomes, without inference or mutation.
- Outstanding decisions: Pull/push, explanation artifact shape, absence explanation, granularity, attribution, schema version/stale behavior remain open. No simulations.
- Cross-component reconciliation: Distinguish PCI policy explanation from EWOS outcome/context explanation; ExosInsight may provide opt-in display but is not authoritative.
- The user supplied the concept contract; the assistant reviewed it and proposed clarifications. No subsequent owner affirmation of those suggestions appears in this conversation. Treat the initial contract as historical user direction and suggestions as unapproved proposals.

## Recovered user concept (verbatim from the visible export)

## 🧭 EWOS — Explain-Why Overlay System (CONCEPT / OPTIONAL)

EWOS (Explain-Why Overlay System) is a proposed, OPTIONAL player-facing
explainability component in the ExosWoW Ultimate Mod Ecosystem.

EWOS provides contextual, human-readable explanations for WHY gameplay
conditions, behaviors, or outcomes are occurring, without influencing
those outcomes.

This chat exists to park, refine, or discard the concept.
No implementation commitment is implied.

---

## 🔒 GOVERNANCE CONTEXT — EXOSWOW ULTIMATE MOD ECOSYSTEM (LOCKED)

This component operates under the ExosWoW Ultimate Mod Ecosystem
Project Index (IMMUTABLE ONCE LOCKED).

Authoritative Architecture Stack:
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA / WSA → PEF → Policy → Content → IBS → ABG

EWOS sits OUTSIDE the authority stack as a PRESENTATION / EXPLANATION layer.

---

## INTENDED ROLE (EXPLANATION ONLY)

EWOS explains:
- why a mode or difficulty context is active (e.g. Hard Mode)
- why enemy behavior changed or escalated
- why tuning pressure increased or decreased
- why certain actions are restricted or modified
- why the world or encounter feels different

EWOS MAY:
- surface explanations via tooltips, overlays, side panels, or UI callouts
- expose read-only explanation APIs for addons and UI mods

EWOS MUST NOT:
- define facts
- define policy
- enforce rules
- tune gameplay
- infer intent beyond published explanations
- override or reinterpret authoritative decisions

---

## GLOBAL NON-NEGOTIABLES (ACKNOWLEDGED BY THIS CHAT)

1. Non-Authoritative Explainability (LOCKED)
- EWOS is READ-ONLY and EXPLANATORY.
- EWOS MUST NOT influence gameplay decisions or outcomes.

2. Standalone + Additive Integration (LOCKED)
- EWOS MUST be useful as a standalone explainability/UI mod.
- Integrations with CSA, WSA, PEF, IBS, ABG, or UI addons are explicit
  and additive.
- No mod may require EWOS to function.

3. No Reach-In Rule (LOCKED)
- EWOS consumes published facts, decisions, and signals ONLY.
- EWOS MUST NOT read or mutate internal state of any mod.

4. Enforcement & Policy Prohibition (LOCKED)
- EWOS MUST NOT gate, block, or allow any action.
- EWOS MUST NOT approximate or speculate about policy intent beyond
  what is explicitly published.

5. Conservative-By-Default Posture (LOCKED)
- If an explanation cannot be derived from authoritative data,
  EWOS MUST display “unknown” rather than infer or invent rationale.

6. Dependency Failure Policy (STRICT — LOCKED)
- EWOS MUST have no HARD dependencies on other ExosWoW mods.
- OPTIONAL integrations MUST degrade cleanly.
- Runtime dependency failure is prohibited.

7. Shared Dependency Manifest (LOCKED)
- EWOS declares consumed explanation sources and exported addon APIs
  via the shared manifest schema.
- Silent assumptions of system presence are prohibited.

8. Index Governance (LOCKED)
- This chat is scoped strictly to EWOS concept and governance.
- Global assumptions are not re-litigated here.
- Boundary violations are corrected immediately.

---

## STATUS

- Component: OPTIONAL / UI / EXPLAINABILITY / CONCEPT
- Authority: NONE
- Standalone: YES
- Removable: YES (loss of explanation only)

Removing EWOS MUST NOT affect gameplay correctness, legality,
or enforcement.

## Historical assistant review (verbatim; not approval)

This is already very clean conceptually. I’ll treat this the same way we’ve treated the other ExosWoW components: **attempt to break it, find edge cases, tighten governance, or declare it complete**.

Below are **targeted questions + concrete hardening suggestions**. If you accept or explicitly reject each, EWOS can be considered concept-locked.

---

# ✅ What You’ve Done Right (Baseline Assessment)

Before drilling in, it’s worth stating plainly:

- EWOS is **correctly placed outside the authority stack**
- Non-authority, read-only, additive, removable, conservative-by-default are all **explicitly locked**
- You’ve avoided the single biggest failure mode: *explainability leaking into decision-making*
- The “No Reach-In Rule” is especially important and correctly framed

There are **no architectural contradictions** with CSA / PEF / IBS / ABG.

So this is not a rescue operation — this is final-stage hardening.

---

# 🔍 Hardening Questions (Answerable Yes/No)

These are not implementation questions — they are **governance clarity checks**.

### Q1 — Are explanations strictly **pull-based**, never pushed?
- Does EWOS *only* render explanations when explicitly queried (UI hover, panel open, addon request)?
- Or can other mods “broadcast” explanations into EWOS?

👉 **Recommendation:**  
Lock EWOS to *pull-only consumption* of published explanation payloads.  
No event-driven “explanation pushes” from authority mods.

This prevents subtle coupling and timing dependencies.

---

### Q2 — Is “explanation data” a formally distinct artifact type?
Right now, “published explanations” are conceptually referenced but not named.

👉 **Recommendation:**  
Define a **first-class concept** (even if never implemented):

- `ExplanationSignal`
- `ExplanationDescriptor`
- `WhyContext`

Key property:
- It is **explicitly non-authoritative**
- It is **separate from facts, policy, or tuning data**

This avoids future contributors smuggling logic in via “just metadata.”

---

### Q3 — Can EWOS explain *absence* as well as presence?
Example:
> “Why didn’t Hard Mode activate?”

Your rules imply EWOS should say “unknown” if no signal exists — good — but this should be explicit.

👉 **Recommendation:**  
Add one line:

> EWOS MAY explain the absence of an expected condition **only if** an authoritative component explicitly publishes a negative or inactive explanation signal. Otherwise, EWOS MUST report “no explanation available.”

This prevents speculative reasoning.

---

### Q4 — Is explanation *granularity* constrained?
Without a constraint, someone could publish:
- “Because the player is bad”
- “Because the system detected inefficiency”

👉 **Recommendation:**  
Add a **tone & scope constraint**:

> Explanation signals must describe *system state transitions or conditions*, not player intent, skill, or judgment.

This protects player trust and avoids soft shaming.

---

### Q5 — Can explanations reference *multiple subsystems simultaneously*?
Example:
> “Enemy aggression increased due to IBS escalation and ABG tuning pressure.”

This is desirable — but dangerous if not controlled.

👉 **Recommendation:**  
Allow multi-source explanations **only if**:
- Each source independently publishes its own explanation fragment
- EWOS merely aggregates and labels them

EWOS must never synthesize cross-system causality.

---

# 🧱 Additional Governance Tightening (Low Cost, High Value)

These are **optional but strong**.

### 1. Explicit “No Simulation” Rule
Add:

> EWOS MUST NOT simulate, replay, or hypothetically evaluate alternative outcomes (“what would have happened if…”).

This closes the door on counterfactual logic creeping in later.

---

### 2. Versioned Explanation Schema (Even Conceptually)
You already do this everywhere else.

Add a single sentence:

> Explanation payloads, if published, MUST declare a schema version and be forward-compatible or ignored.

This prevents silent UI breakage later.

---

### 3. Latency & Staleness Disclaimer
EWOS explanations may lag real state.

Add:

> EWOS explanations are best-effort and may reflect the most recently published state, not the current tick-accurate state.

This avoids players assuming explanations are real-time authoritative truth.

---

# 🚫 Things You Do **NOT** Need

To be explicit, EWOS does **not** need:

- Determinism envelopes
- Snapshot IDs
- Approval systems
- Safety gating
- Human review
- Conflict resolution states

Those would be *anti-signals* that authority is leaking in.

---

# 🧭 Final Verdict

**Conceptually: EWOS is sound, scoped correctly, and safe.**

With the following minor additions, it is fully hardened:

### Minimal Must-Lock Additions (Recommended)
1. Pull-only explanation consumption
2. Named non-authoritative explanation artifact
3. Explicit handling of “absence of explanation”
4. Tone/scope restriction (no player judgment)
5. Aggregation without synthesis

If you want, I can:
- Mark this **CONCEPT-LOCKED**
- Produce a **README-ready EWOS charter**
- Or formally declare **no further questions / suggestions remain**

Just tell me how you want to close this chat.
