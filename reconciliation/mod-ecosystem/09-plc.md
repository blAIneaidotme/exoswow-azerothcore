# PLC — Progression & Lifecycle Coordinator — conversation reconciliation

Status: historical concept recovery; not implemented or newly approved.

## Source evidence

- Markdown: `extracted_chats/ExosWoW Mod Ecosystem/9. PLC — Progression & Lifecycle Coordinator_697a8704-ddb8-832f-a0b0-28e89265dc16.md` (blob `816fa07c22bb4248f0f9f66008cc765b72a76a02`)
- Raw: `extracted_chats/ExosWoW Mod Ecosystem/9. PLC — Progression & Lifecycle Coordinator_697a8704-ddb8-832f-a0b0-28e89265dc16.raw.json` (blob `f6c6fc88f66fa2804ce19ff62b238280ce56efe1`)
- Conversation: `697a8704-ddb8-832f-a0b0-28e89265dc16`
- Active branch: 3/3 raw nodes; 2/2 human-visible messages verified against raw text.
- Message 1, user: `d00471d0-9091-4046-ab0e-0a8491f5ced5`
- Message 2, assistant: `96147775-5f70-4940-a8ce-7bf82ee595ca`
- Fenced blocks: 1. No separately verified runtime implementation. No matching dedicated module identified in the original four-repository inventory; this is a concept record, not proof that related functionality never existed.

## Findings

- Scope: Declarative current and upcoming progression phases and conditions; conservative phase resolution; no enforcement.
- Outstanding decisions: Time abstraction, derived versus canonical facts, phase evaluation versus events/transitions, and fact-source contract remain open.
- Cross-component reconciliation: Potential WSA/PLC boundary overlap and tension between no hard dependencies and needed fact inputs. UI must not gate progression.
- The user supplied the concept contract; the assistant reviewed it and proposed clarifications. No subsequent owner affirmation of those suggestions appears in this conversation. Treat the initial contract as historical user direction and suggestions as unapproved proposals.

## Recovered user concept (verbatim from the visible export)

## 🧭 PLC — Progression & Lifecycle Coordinator (CONCEPT / OPTIONAL)

PLC (Progression & Lifecycle Coordinator) is a proposed, OPTIONAL
rules-oriented component in the ExosWoW Ultimate Mod Ecosystem.

PLC defines and exposes DECLARATIVE progression phases, server eras,
and lifecycle state, without enforcing outcomes directly.

This chat exists to park, refine, or discard the concept.
No implementation commitment is implied.

---

## 🔒 GOVERNANCE CONTEXT — EXOSWOW ULTIMATE MOD ECOSYSTEM (LOCKED)

This component operates under the ExosWoW Ultimate Mod Ecosystem
Project Index (IMMUTABLE ONCE LOCKED).

Authoritative Architecture Stack:
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA / WSA → PEF → Policy / PLC → Content → IBS → ABG

PLC resides in the RULES layer and produces declarative lifecycle state.

---

## INTENDED ROLE (DECLARATIVE RULES ONLY)

PLC defines:
- server progression phases
- content unlock eras
- lifecycle transitions (e.g. pre-raid → raid-ready)
- seasonal or time-based progression rules

PLC exposes:
- current lifecycle phase
- upcoming phase conditions
- progression context facts (non-enforcing)

PLC MUST NOT:
- enforce transitions
- grant or deny access
- apply gameplay effects
- tune difficulty or behavior

---

## GLOBAL NON-NEGOTIABLES (ACKNOWLEDGED BY THIS CHAT)

1. Authority Gradient (LOCKED)
- PLC consumes facts from CSA and/or WSA.
- PLC produces RULES only.
- PLC MUST NOT enforce decisions or depend on content, behavior, or tuning.

2. Standalone + Additive Integration (LOCKED)
- PLC MUST be useful as a standalone lifecycle rules mod.
- In absence of PEF, PLC may expose lifecycle state but MUST NOT
  cause enforcement.
- Integrations with PEF, content, or UI are explicit and additive.

3. No Reach-In Rule (LOCKED)
- PLC MUST NOT read or mutate internal state of other mods.
- PLC exposes lifecycle rules and state only via published contracts.

4. Enforcement Prohibition (LOCKED)
- PLC MUST NOT trigger, apply, or force lifecycle changes.
- All enforcement flows through PEF.

5. Conservative-by-Default Posture (LOCKED)
- If lifecycle conditions are ambiguous or unmet, PLC MUST default
  to the most conservative (earliest) phase.

6. Dependency Failure Policy (STRICT — LOCKED)
- PLC MUST have no HARD dependencies on other ExosWoW mods.
- OPTIONAL integrations MUST degrade cleanly.
- Runtime dependency failure is prohibited.

7. Shared Dependency Manifest (LOCKED)
- PLC declares all dependencies and exported lifecycle interfaces
  via the shared manifest schema.
- Silent assumptions of enforcement or content presence are prohibited.

8. Index Governance (LOCKED)
- This chat is scoped strictly to PLC concept and governance.
- Global assumptions are not re-litigated here.
- Boundary violations are corrected immediately.

---

## STATUS

- Component: OPTIONAL / RULES / CONCEPT
- Authority: RULE DEFINITION ONLY
- Standalone: YES
- Removable: YES (progression becomes static/default)

Removing PLC MUST NOT affect correctness or enforcement behavior.

## Historical assistant review (verbatim; not approval)

Below is a **conceptual hardening pass** on PLC. I am not proposing implementation—only clarifications, edge-cases, and lock-worthy refinements. If none of these raise issues for you, PLC is conceptually complete and can remain parked or be discarded safely.

---

## 1. Conceptual Soundness Check (Baseline)

PLC is **internally consistent** with the ExosWoW authority gradient:

- Correctly placed in **RULES**, not Enforcement or Content  
- Cleanly **non-authoritative** and **non-enforcing**  
- Fully **optional and removable** without correctness impact  
- Conservative-by-default posture is explicitly stated (good)

There are **no architectural violations** in its current definition.

---

## 2. Clarifications Worth Locking (Recommended)

These are not changes—only precision upgrades to prevent future ambiguity.

### 2.1 Lifecycle State Is a *Derived Fact*, Not a Truth Claim
Even though PLC “defines lifecycle phases,” the **current lifecycle phase it exposes is still a derived rule output**, not an authoritative fact.

**Lock this phrasing conceptually:**
- PLC does **not assert** “the server *is* in Phase X”
- PLC asserts: “Given declared rules + observed facts, the lifecycle rule outcome is Phase X”

This keeps PLC aligned with CSA/WSA as the only truth sources.

---

### 2.2 Phase Transitions Are *Evaluations*, Not Events
PLC must never emit “transition events,” only **evaluated state**.

Recommended explicit rule:
- PLC exposes `current_phase` and `next_possible_phase(s)`
- PLC does **not** expose `on_phase_change`, `phase_entered_at`, or similar event semantics

Anything event-like would imply enforcement gravity.

---

### 2.3 Time as an Input Must Be Abstracted
You mention:
> seasonal or time-based progression rules

Time is a classic foot-gun.

Lock this constraint:
- PLC may consume **abstracted time facts** (e.g., “server_age_days”, “season_id”)
- PLC MUST NOT read wall-clock time directly
- Any “time” fact must come from CSA/WSA or an equivalent authority

This prevents hidden enforcement or clock drift behavior.

---

## 3. Edge Cases You’ve Already Handled (Correctly)

Calling these out explicitly because they are easy to regress later:

- ✅ **Ambiguity → earliest phase** (excellent, matches safety posture)
- ✅ **No hard dependencies** (critical for optionality)
- ✅ **No reach-in rule** (prevents covert coupling)
- ✅ **Removal = static/default behavior** (clean rollback semantics)

These are all **lock-worthy invariants**.

---

## 4. One Missing Explicit Boundary (Minor, but Important)

### 4.1 PLC Must Not Gate UI by Itself
Even though PLC doesn’t enforce gameplay, UI is a common leak.

Add a soft but explicit rule:
- PLC may expose lifecycle state for **display**
- UI mods MUST NOT hide, disable, or alter functionality solely based on PLC output unless mediated through PEF or an explicit policy mod

This prevents “UI enforcement” via the back door.

---

## 5. Contract Shape (Conceptual Only)

You do **not** need to implement this now, but conceptually PLC outputs should always look like:

- `lifecycle_phase_id`
- `phase_reasoning` (explanatory, non-authoritative)
- `conservative_assumption_flags` (what was missing / ambiguous)
- `next_phase_candidates` (informational only)

No booleans like `is_unlocked`, `allowed`, `enabled`.

---

## 6. Interaction With Existing Stack (No Conflicts)

PLC fits cleanly here:

```
CSA / WSA  →  PLC  →  Policy Mods  →  PEF
   facts        rules        decisions       enforcement
```

Key confirmation:
- PLC does **not** compete with Unified Races / Classes  
- PLC does **not** overlap ABG (tuning)  
- PLC does **not** overlap IBS (behavior)  

It only contextualizes *when* rules *might* apply—not *how*.

---

## 7. Carry-Forward Assessment

Nothing in this chat **must** be propagated to other subsystem chats right now.

If PLC is ever promoted beyond “parked concept,” **only then** would you:
- Add a single line to the Project Index acknowledging an optional RULES-layer lifecycle provider
- Do **not** retrofit other subsystems preemptively

For now: **no transfers required**.

---

## Final Determination

- ❓ Open questions: **None**
- 🔧 Required fixes: **None**
- 🧱 Conceptual gaps: **None blocking**
- 🔒 Lock-ready: **Yes**

PLC is **conceptually hardened**, correctly scoped, and safe to leave optional or discard later without architectural debt.

If you want, the next productive step would be either:
- formally **locking PLC as “parked / optional”**, or  
- deliberately **rejecting it** to reduce conceptual surface area

Either choice is clean.
