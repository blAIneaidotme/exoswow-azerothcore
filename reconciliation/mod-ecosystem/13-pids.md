# PIDS — Player Intent Declaration System — conversation reconciliation

Status: historical concept recovery; not implemented or newly approved.

## Source evidence

- Markdown: `extracted_chats/ExosWoW Mod Ecosystem/13. PIDS — Player Intent Declaration System_697a88a9-d140-8329-b938-bede39bc54c0.md` (blob `89bad6dc1036b4902cb6403dfde3d47b031450bc`)
- Raw: `extracted_chats/ExosWoW Mod Ecosystem/13. PIDS — Player Intent Declaration System_697a88a9-d140-8329-b938-bede39bc54c0.raw.json` (blob `604aa62a603e66773adae8aa1c0173c1966cd274`)
- Conversation: `697a88a9-d140-8329-b938-bede39bc54c0`
- Active branch: 3/3 raw nodes; 2/2 human-visible messages verified against raw text.
- Message 1, user: `b6b1bf73-f46b-419a-8e04-017ba96f0469`
- Message 2, assistant: `5eb71c79-2710-478c-b345-008c69d28771`
- Fenced blocks: 0. No separately verified runtime implementation. No matching dedicated module identified in the original four-repository inventory; this is a concept record, not proof that related functionality never existed.

## Findings

- Scope: Non-authoritative player declarations; intent is not permission and policy may ignore it.
- Outstanding decisions: Semantic shape, scope/persistence, contradictions, CSA exposure, no implied promises, ignore-without-error, intent/preference/consent distinctions and analytics limits remain open.
- Cross-component reconciliation: Recording intent through CSA conflicts with CSA's read-only design unless publication/collection ownership is explicitly resolved. Also reconcile with addon read-only charter.
- The user supplied the concept contract; the assistant reviewed it and proposed clarifications. No subsequent owner affirmation of those suggestions appears in this conversation. Treat the initial contract as historical user direction and suggestions as unapproved proposals.

## Recovered user concept (verbatim from the visible export)

## 🧭 PIDS — Player Intent Declaration System (CONCEPT / OPTIONAL)

PIDS (Player Intent Declaration System) is a proposed, OPTIONAL
player-facing declaration component in the ExosWoW Ultimate Mod Ecosystem.

PIDS allows players to DECLARE INTENT via UI without granting authority,
permission, or guarantees.

This chat exists to park, refine, or discard the concept.
No implementation commitment is implied.

---

## 🔒 GOVERNANCE CONTEXT — EXOSWOW ULTIMATE MOD ECOSYSTEM (LOCKED)

This component operates under the ExosWoW Ultimate Mod Ecosystem
Project Index (IMMUTABLE ONCE LOCKED).

Authoritative Architecture Stack:
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA / WSA → PEF → Policy → Content → IBS → ABG

PIDS sits AT THE UI BOUNDARY and feeds NON-AUTHORITATIVE FACTS into CSA.

---

## INTENDED ROLE (INTENT DECLARATION ONLY)

PIDS allows players to declare non-authoritative intent such as:
- challenge preference
- learning mode
- exploration focus
- speedrun or efficiency focus
- casual or relaxed play

Declared intent:
- is recorded as a PLAYER-DECLARED FACT
- does NOT grant permission
- does NOT override policy
- may be ignored by policy or enforcement

PIDS MUST NOT:
- grant access
- bypass enforcement
- guarantee outcomes
- imply entitlement

---

## GLOBAL NON-NEGOTIABLES (ACKNOWLEDGED BY THIS CHAT)

1. Non-Authoritative Intent (LOCKED)
- Player intent is DESCRIPTIVE, not PRESCRIPTIVE.
- Intent MUST NOT influence decisions unless policy explicitly allows it.

2. Standalone + Additive Integration (LOCKED)
- PIDS MUST be useful as a standalone social/UI clarity mod.
- Integrations with ABG, IBS, or UI addons are explicit and optional.
- No mod may require PIDS to function.

3. No Reach-In Rule (LOCKED)
- PIDS MUST NOT read or mutate internal state of other mods.
- PIDS emits intent ONLY via published interfaces.

4. Enforcement & Policy Prohibition (LOCKED)
- PIDS MUST NOT apply enforcement.
- PIDS MUST NOT infer or suggest policy outcomes.

5. Conservative-By-Default Posture (LOCKED)
- If intent data is unavailable or ambiguous, consumers MUST assume
  NO intent rather than infer.

6. Dependency Failure Policy (STRICT — LOCKED)
- PIDS MUST have no HARD dependencies on other ExosWoW mods.
- OPTIONAL integrations MUST degrade cleanly.
- Runtime dependency failure is prohibited.

7. Shared Dependency Manifest (LOCKED)
- PIDS declares exported intent interfaces and consumed CSA hooks
  via the shared manifest schema.
- Silent assumptions of system presence are prohibited.

8. Index Governance (LOCKED)
- This chat is scoped strictly to PIDS concept and governance.
- Global assumptions are not re-litigated here.
- Boundary violations are corrected immediately.

---

## STATUS

- Component: OPTIONAL / UI / PLAYER-DECLARED CONTEXT / CONCEPT
- Authority: NONE
- Standalone: YES
- Removable: YES (loss of intent visibility only)

Removing PIDS MUST NOT affect correctness, legality, or enforcement.

## Historical assistant review (verbatim; not approval)

Understood. Treating this as a **concept hardening pass** only. I’ll avoid re-litigating locked assumptions and focus on gaps, edge cases, and clarifications worth deciding **before** any code exists.

---

## ✅ Conceptual Soundness (High-Level)

PIDS is **internally consistent** with the ExosWoW stack:

- Correctly placed **at the UI boundary**
- Emits **descriptive, player-declared facts only**
- Cleanly non-authoritative
- Fully removable without semantic impact
- Aligns with CSA’s “reports facts, never decides” posture

There are **no architectural violations** in its current framing.

That said, there are a few areas where tightening now will prevent future ambiguity or misuse.

---

## 🔍 Key Questions to Lock Down

### 1. What is the *semantic shape* of “intent”?
Right now, intent is described narratively. You should decide **one** of the following and lock it:

- **Enumerated declarations** (finite, versioned set)
- **Freeform labels** (strings, tags, UI text)
- **Hybrid** (enum + optional annotation)

**Recommendation (strong):_unlock now):**
- Intent = `intent_type (enum)` + `declared_at` + `confidence_level (optional)`  
- No freeform text stored in CSA (UI-only display if needed)

This prevents:
- Semantic drift
- Policy authors inferring meaning from prose
- Accidental authority leakage

---

### 2. Is intent **session-scoped or persistent**?
This is not stated, and it matters.

Options:
- **Session-only** (clears on logout / instance exit)
- **Character-persistent**
- **Explicitly player-resettable**

**Recommendation:**
- Default = **session-scoped**
- Persistence (if ever allowed) must be:
  - Explicit
  - Player-visible
  - Policy-agnostic

This reinforces the “no entitlement” rule.

---

### 3. Can intent conflict with itself?
Example:
- Player declares `CASUAL` and later `SPEEDRUN`

You should define:
- Can multiple intents coexist?
- Is replacement allowed?
- Is ambiguity surfaced or collapsed?

**Recommendation:**
- Allow **exactly one active intent**
- New declaration replaces the previous one
- Consumers receive either:
  - a single intent, or
  - `NO_INTENT`

No merging, no weighting.

---

### 4. What does CSA expose, exactly?
You state:
> “feeds NON-AUTHORITATIVE FACTS into CSA”

You should lock the **fact model**, not just the philosophy.

Example (conceptual, not code):

- `player_declared_intent: {`
  - `intent_id`
  - `declared_at`
  - `source = PLAYER_UI`
  - `authority = NONE`
`}`

**Critical:**  
CSA must not normalize, interpret, or “clean up” intent.  
It merely reports *that the player said X at time T*.

---

## 🧯 Abuse & Misuse Prevention (Conceptual)

These are not implementation details—they’re **governance protections**.

### 5. No implicit promises in UI language
You should explicitly state (in governance, not UX copy):

- UI text must not imply:
  - better loot
  - easier encounters
  - preferential treatment
- Even soft phrasing like *“helps the system understand you”* is risky

**Recommendation:**
- Add a rule:  
  **UI language must frame intent as “informational only.”**

---

### 6. Intent must be ignorable without signaling error
You already imply this, but it’s worth locking explicitly:

- Consumers may:
  - ignore intent silently
  - log it
  - display it
- They must **never** warn, fail, or alter correctness due to intent absence

This prevents “soft dependency” creep.

---

## 🔗 Integration Clarifications (Optional but Worth Locking)

### 7. Intent ≠ Preference ≠ Consent
Future contributors may confuse these.

You may want a **terminology guardrail**:

- Intent:
  - Player-declared
  - Non-binding
- Preference:
  - Policy-defined
  - Opt-in
- Consent:
  - Explicit
  - Enforced elsewhere

PIDS supports **intent only**.

---

### 8. Telemetry / analytics prohibition?
Not mentioned, but relevant.

Question to decide now:
- Is PIDS intent allowed to be aggregated for analytics?

**Recommendation:**
- Default: **NO**
- If allowed later, must be:
  - explicitly disclosed
  - decoupled from gameplay systems

---

## 📌 Final Assessment

- ✅ No architectural conflicts
- ✅ Correct authority posture
- ✅ Clean removal semantics
- ⚠️ Needs clarification on:
  - intent shape
  - scope/lifetime
  - coexistence rules
  - CSA exposure contract
  - UI language constraints

If you lock the 6–8 items above, **PIDS is conceptually complete** and safe to park indefinitely without risk to the ecosystem.

If you want, next we can:
- formally declare this **“Conceptually Frozen / Parked”**, or
- draft a **single governance addendum block** that captures all of the above in one place.
