# ESB — Event & Signal Bus — conversation reconciliation

Status: historical concept recovery; not implemented or newly approved.

## Source evidence

- Markdown: `extracted_chats/ExosWoW Mod Ecosystem/ESB Concept Review_697a85ac-fff0-832b-84f7-e60aab908287.md` (blob `694a4d74a435c911669052542dbe88f7ecfc9704`)
- Raw: `extracted_chats/ExosWoW Mod Ecosystem/ESB Concept Review_697a85ac-fff0-832b-84f7-e60aab908287.raw.json` (blob `d5cfaabcc16f5e4028e2270c4ab1ac3383830fe8`)
- Conversation: `697a85ac-fff0-832b-84f7-e60aab908287`
- Active branch: 3/3 raw nodes; 2/2 human-visible messages verified against raw text.
- Message 1, user: `0a57af3e-66fe-4a1a-9a21-3271049ae98d`
- Message 2, assistant: `c75a9398-2696-4496-8599-6dcd58927291`
- Fenced blocks: 0. No separately verified runtime implementation. No matching dedicated module identified in the original four-repository inventory; this is a concept record, not proof that related functionality never existed.

## Findings

- Scope: Transport only; does not own facts, change semantics or enforce outcomes. Optional/removable; absent or delayed signals degrade safely.
- Outstanding decisions: Event versus signal, contract immutability, ordering, observability, transformation, private events and correlation remain open.
- Cross-component reconciliation: Optional/removable design conflicts with potential declared hard dependency. No business semantics may migrate into transport.
- The user supplied the concept contract; the assistant reviewed it and proposed clarifications. No subsequent owner affirmation of those suggestions appears in this conversation. Treat the initial contract as historical user direction and suggestions as unapproved proposals.

## Recovered user concept (verbatim from the visible export)

## 🧭 ESB — Event & Signal Bus (CONCEPT / OPTIONAL)

ESB (Event & Signal Bus) is a proposed, OPTIONAL infrastructure component
in the ExosWoW Ultimate Mod Ecosystem.

ESB provides a standardized, non-authoritative mechanism for publishing
and subscribing to EVENTS and SIGNALS across mods.

This chat exists to park, refine, or discard the concept.
No implementation commitment is implied.

---

## 🔒 GOVERNANCE CONTEXT — EXOSWOW ULTIMATE MOD ECOSYSTEM (LOCKED)

This component operates under the ExosWoW Ultimate Mod Ecosystem
Project Index (IMMUTABLE ONCE LOCKED).

Authoritative Architecture Stack:
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA / WSA → PEF → Policy → Content → IBS → ABG

ESB sits OUTSIDE the authority stack as neutral infrastructure.

---

## INTENDED ROLE (PLUMBING ONLY)

ESB provides:
- standardized event emission
- standardized subscription contracts
- explicit signal semantics

Examples (non-exhaustive):
- character state change events
- policy decision notifications
- enforcement outcome signals
- content lifecycle hooks
- behavior or tuning context signals

ESB MUST NOT:
- define facts
- define policy
- enforce rules
- modify gameplay state
- infer intent or permission

---

## GLOBAL NON-NEGOTIABLES (ACKNOWLEDGED BY THIS CHAT)

1. Authority Neutrality (LOCKED)
- ESB carries information ONLY.
- ESB MUST NOT become a source of truth.
- ESB MUST NOT change meaning or semantics of signals.

2. Standalone + Additive Integration (LOCKED)
- ESB MUST be fully removable.
- Mods MUST NOT require ESB to function unless declared as a HARD dependency.
- Integrations are additive and optional by default.

3. No Reach-In Rule (LOCKED)
- ESB MUST NOT read or mutate internal state of any mod.
- ESB exposes only published, declared events and signals.

4. Enforcement Prohibition (LOCKED)
- ESB MUST NOT gate, block, allow, or modify any action.
- ESB is transport, not decision-making.

5. Conservative-by-Default Posture (LOCKED)
- If a signal is missing, delayed, or unavailable, consumers MUST
  degrade safely without inferring meaning.

6. Dependency Failure Policy (STRICT — LOCKED)
- ESB MUST have no HARD dependencies on other ExosWoW mods.
- OPTIONAL integrations MUST degrade cleanly.
- Runtime dependency failure is prohibited.

7. Shared Dependency Manifest (LOCKED)
- ESB declares exported event contracts via the shared manifest schema.
- Mods consuming ESB MUST explicitly declare usage.

8. Index Governance (LOCKED)
- This chat is scoped strictly to ESB concept and governance.
- Global assumptions are not re-litigated here.
- Boundary violations are corrected immediately.

---

## STATUS

- Component: OPTIONAL / INFRASTRUCTURE / CONCEPT
- Authority: NONE (transport only)
- Standalone: YES
- Removable: YES (reduces integration richness only)

Removing ESB MUST NOT affect correctness, legality, or gameplay outcomes.

## Historical assistant review (verbatim; not approval)

This is already unusually clean. What follows is a **governance-level critique**, not a redesign. I’ll separate **affirmations**, **hardening suggestions**, and **explicit questions**. If none of the questions require answers and you accept or reject the suggestions, this chat can be considered *concept-complete*.

---

## ✅ What Is Already Correct / Well-Locked

You have successfully avoided the three classic failure modes of “event buses”:

1. **Authority leakage**  
   You explicitly deny ESB any truth-making, gating, or inferential power. That is the single most important constraint, and it’s stated repeatedly and unambiguously.

2. **Implicit coupling**  
   “Fully removable” + “additive integration” + “no hard dependency unless declared” is exactly the correct triad. This prevents ESB from becoming a shadow backbone.

3. **Semantic neutrality**  
   “ESB MUST NOT change meaning or semantics of signals” is a critical sentence. Many systems fail here by accident. You caught it.

Conceptually, ESB is positioned correctly as **plumbing**, not **architecture**.

---

## 🔧 Hardening Suggestions (Optional but Strong)

These are not corrections — they are **defensive clarifications** that would reduce future drift.

### 1. Explicit Distinction: EVENT vs SIGNAL (Recommended)

Right now, the terms are used intuitively but not formally.

I recommend locking this distinction:

- **Event**
  - A notification that *something occurred*
  - Past-tense, immutable
  - No expectation of response
  - Example: `CharacterLevelChanged`, `PolicyEvaluated`

- **Signal**
  - A broadcast of *current context or state hint*
  - Ephemeral / transient
  - May be repeated or updated
  - Example: `InstanceDifficultyContext`, `RaidPopulationPressure`

Why this matters:
- Prevents consumers from treating signals as facts
- Reinforces conservative-by-default degradation
- Makes it harder to sneak authority into “signals”

This can be a **definitions section**, not a spec.

---

### 2. Contract Immutability Rule (Strongly Recommended)

You already mention a shared manifest schema. I recommend adding one locked rule:

> **Published ESB event/signal contracts are append-only.**  
> Breaking changes require a new contract identifier/version.

This prevents:
- Silent semantic drift
- Consumers accidentally misinterpreting signals
- ESB becoming a coordination hazard

This aligns perfectly with your broader ecosystem philosophy.

---

### 3. Explicit “No Ordering Guarantees” Clause (Recommended)

To avoid temporal inference bugs:

> ESB provides **no ordering, delivery, or timing guarantees** unless explicitly declared per contract.

This reinforces:
- Conservative consumer behavior
- No reliance on “event X must precede Y”
- Cleaner failure modes under load or removal

This is especially important if ESB is ever asynchronous.

---

### 4. Observability Without Introspection (Optional)

You may want to clarify that ESB may expose:
- emission counts
- subscriber counts
- health/status metrics

…but **never payload inspection or state reconstruction**.

This helps debugging without violating neutrality.

---

## ❓ Explicit Questions (Answer Only If You Care)

These are the only points that are not yet fully pinned.

### Q1. Is ESB Allowed to Perform *Transformation*?

Example:
- Normalizing field names
- Version translation (v1 → v2)
- Envelope wrapping

If **yes**, you should explicitly constrain it to:
> “Pure structural transformation with no semantic interpretation.”

If **no**, state:
> “ESB transmits payloads verbatim.”

Either answer is fine — ambiguity is the risk.

---

### Q2. Can Mods Emit *Private* Events via ESB?

In other words:
- Is ESB strictly for **public ecosystem contracts**, or
- Can mods use it as an internal bus with private namespaces?

If private is allowed:
- Require explicit namespace scoping
- Prohibit cross-mod consumption without declaration

If not allowed:
- Say so now to prevent misuse.

---

### Q3. Are Consumers Allowed to Correlate Across Signals?

You correctly prohibit ESB itself from inference — but consumers might correlate.

You may want to state:
> “Correlation across ESB signals does not confer authority and MUST NOT be used to derive facts, permissions, or enforcement outcomes.”

This mirrors your advisory-non-authority rules elsewhere.

---

## 🧭 Final Assessment

**Nothing here is broken. Nothing violates the ecosystem. Nothing is unsafe.**

At most, you are missing:
- a tighter EVENT vs SIGNAL definition
- an immutability/versioning statement
- a timing/ordering disclaimer

None of those require implementation decisions.

If you want, next we can:
- lock this as **ESB v0 (Concept Locked)**  
- or formally discard it with a justification note  
- or draft a **one-page ESB Contract Manifest Template** (still no code)

If you want me to stop here and mark this chat as conceptually complete, say so and we’ll move on.
