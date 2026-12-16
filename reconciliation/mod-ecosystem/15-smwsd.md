# SMWSD — Server Mode & World State Dashboard — conversation reconciliation

Status: historical concept recovery; not implemented or newly approved.

## Source evidence

- Markdown: `extracted_chats/ExosWoW Mod Ecosystem/15. SMWSD — Server Mode & World State Dashboard_697a8982-2dc4-832a-8374-a213274ddeeb.md` (blob `eb3c7b99955dfdb99fa9b6e85e530d00715295ed`)
- Raw: `extracted_chats/ExosWoW Mod Ecosystem/15. SMWSD — Server Mode & World State Dashboard_697a8982-2dc4-832a-8374-a213274ddeeb.raw.json` (blob `b3f8fc467d346925a7101deb3b664b309b013113`)
- Conversation: `697a8982-2dc4-832a-8374-a213274ddeeb`
- Active branch: 3/3 raw nodes; 2/2 human-visible messages verified against raw text.
- Message 1, user: `2b44e091-f8e6-4e98-b4be-2639b81b3690`
- Message 2, assistant: `34aede68-52f5-499d-95be-eb7a4cb060aa`
- Fenced blocks: 0. No separately verified runtime implementation. No matching dedicated module identified in the original four-repository inventory; this is a concept record, not proof that related functionality never existed.

## Findings

- Scope: Optional read-only server progression/modes/world/alerts/events and high-level tuning display; unknown is safe.
- Outstanding decisions: Soft authority, policy reflection, expectation lock-in, API misuse, WSA separation, minimal presentation contract and discard criteria remain open.
- Cross-component reconciliation: Must not become a world fact authority or a persistent policy state; distinguish source facts from presentation.
- The user supplied the concept contract; the assistant reviewed it and proposed clarifications. No subsequent owner affirmation of those suggestions appears in this conversation. Treat the initial contract as historical user direction and suggestions as unapproved proposals.

## Recovered user concept (verbatim from the visible export)

## 🧭 SMWSD — Server Mode & World State Dashboard (CONCEPT / OPTIONAL)

SMWSD (Server Mode & World State Dashboard) is a proposed, OPTIONAL
player-facing transparency and awareness component in the
ExosWoW Ultimate Mod Ecosystem.

SMWSD provides a READ-ONLY dashboard view of current server-wide and
world-level context so players understand the broader operating state
of the realm.

This chat exists to park, refine, or discard the concept.
No implementation commitment is implied.

---

## 🔒 GOVERNANCE CONTEXT — EXOSWOW ULTIMATE MOD ECOSYSTEM (LOCKED)

This component operates under the ExosWoW Ultimate Mod Ecosystem
Project Index (IMMUTABLE ONCE LOCKED).

Authoritative Architecture Stack:
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA / WSA → PEF → Policy → Content → IBS → ABG

SMWSD sits OUTSIDE the authority stack as a PRESENTATION layer only.

---

## INTENDED ROLE (GLOBAL VISIBILITY ONLY)

SMWSD presents:
- current server mode or progression phase
- world or zone-level alert state
- active events or seasonal context
- high-level tuning posture or philosophy
- non-sensitive lifecycle state

SMWSD MAY:
- render a dashboard UI panel
- expose read-only APIs for addons or community tools

SMWSD MUST NOT:
- define facts
- influence policy
- enforce rules
- gate content
- tune gameplay
- expose exploitable internals

---

## GLOBAL NON-NEGOTIABLES (ACKNOWLEDGED BY THIS CHAT)

1. Non-Authoritative Transparency (LOCKED)
- SMWSD is DISPLAY-ONLY.
- SMWSD MUST NOT influence gameplay decisions or outcomes.

2. Standalone + Additive Integration (LOCKED)
- SMWSD MUST be useful as a standalone transparency mod.
- Integrations with WSA, PLC, ABG, or UI addons are explicit and optional.
- No mod may require SMWSD to function.

3. No Reach-In Rule (LOCKED)
- SMWSD consumes published facts and lifecycle context ONLY.
- SMWSD MUST NOT read or mutate internal state of any mod.

4. Enforcement & Policy Prohibition (LOCKED)
- SMWSD MUST NOT allow, deny, or modify any action.
- SMWSD MUST NOT reinterpret policy or enforcement decisions.

5. Conservative-By-Default Posture (LOCKED)
- If server or world context is unavailable or ambiguous,
  SMWSD MUST display “unknown” rather than infer.

6. Dependency Failure Policy (STRICT — LOCKED)
- SMWSD MUST have no HARD dependencies on other ExosWoW mods.
- OPTIONAL integrations MUST degrade cleanly.
- Runtime dependency failure is prohibited.

7. Shared Dependency Manifest (LOCKED)
- SMWSD declares consumed context interfaces and exported addon APIs
  via the shared manifest schema.
- Silent assumptions of system presence are prohibited.

8. Index Governance (LOCKED)
- This chat is scoped strictly to SMWSD concept and governance.
- Global assumptions are not re-litigated here.
- Boundary violations are corrected immediately.

---

## STATUS

- Component: OPTIONAL / UI / TRANSPARENCY / CONCEPT
- Authority: NONE
- Standalone: YES
- Removable: YES (loss of dashboard visibility only)

Removing SMWSD MUST NOT affect gameplay correctness,
legality, or enforcement.

## Historical assistant review (verbatim; not approval)

This concept is already unusually well-bounded. I’ll stay strictly within **SMWSD-only** scope and focus on *failure modes, hardening opportunities, and discard criteria*. I will **not** re-litigate ecosystem governance.

---

## High-Confidence Assessment

SMWSD is **architecturally sound** *because* it is:

- explicitly **non-authoritative**
- **read-only**
- **removable without behavioral effect**
- positioned **outside the authority stack**
- governed by conservative-by-default semantics

This puts it closer to an *observability surface* than a “system.”

That said, there are a few **conceptual risks and tightening opportunities** worth addressing *before* locking it—even as optional.

---

## Key Conceptual Risks (and How to Neutralize Them)

### 1. **Soft Authority via Player Interpretation**
Even if SMWSD is display-only, players may *treat it as authoritative* socially.

**Risk example**
- “Dashboard says server is in ‘Hard Mode’ → players assume wipes are justified”
- “Dashboard says tuning posture = aggressive → social pressure”

**Mitigation (conceptual, not code):**
Add a **mandatory semantic disclaimer rule**:

> All SMWSD fields MUST be labeled as:
> “Informational / Non-Authoritative / Subject to Change”

This is not cosmetic—it is governance-level signaling.

✅ Recommendation:  
Add a **Non-Authority Labeling Rule** to the Non-Negotiables.

---

### 2. **Accidental Policy Reflection**
“Server mode” and “progression phase” are dangerously close to policy outputs.

Even if SMWSD only *renders*, the boundary must be explicit:

- It may display **declared lifecycle states**
- It must not summarize, infer, or normalize them

**Tightening language suggestion**
Replace:
> “current server mode or progression phase”

With:
> “published server lifecycle labels explicitly exposed by authoritative systems”

This forbids:
- inferred states
- derived summaries
- heuristic interpretations

---

### 3. **UI-Driven Expectation Lock-In**
Once visible, players may expect *real-time correctness*.

But your governance correctly allows:
- unavailable
- delayed
- ambiguous

**Risk:** UI feels “broken” when conservative behavior triggers.

**Mitigation:**
Formally define **Unknown as a Valid Steady State**, not an error.

Add this rule explicitly:

> “Unknown” is a first-class, acceptable display outcome and MUST NOT be treated as a fault state.

This protects future operators from pressure to “fill in the blanks.”

---

### 4. **Addon API Misuse**
Exposing read-only APIs is fine—but addons can still *act* on them.

You can’t prevent that, but you can protect SMWSD from blame.

**Recommended hard boundary statement:**

> SMWSD-exported APIs are informational only.  
> Downstream addon behavior based on SMWSD data is explicitly unsupported and non-governed.

This keeps SMWSD clean if someone writes a bad addon.

---

### 5. **Conceptual Overlap with WSA**
You reference WSA implicitly (good), but SMWSD must never become a *shadow WSA UI*.

**Suggested clarifier**
Add one sentence:

> SMWSD MUST NOT expose raw WSA internals, counters, or thresholds—only published, human-readable context.

This avoids “observability creep.”

---

## Optional Refinements (Not Required, But Clean)

These are *enhancements*, not fixes:

### A. Define a Minimal Display Contract
Even at concept level, define **classes of fields**, not specific ones:

- Lifecycle Labels (string, opaque)
- Alert States (enum + unknown)
- Event Context (string + expiration)
- Tuning Posture (descriptive text only)

This prevents future scope creep.

---

### B. Explicit Non-Persistence Rule
To avoid accidental historical authority:

> SMWSD MUST NOT persist or archive world state history.

It shows *now*, not *truth over time*.

---

## Discard Criteria (Important)

You should explicitly state when SMWSD should **not exist**:

SMWSD SHOULD BE DISCARDED IF:
- it becomes required by any other mod
- it must infer missing data to be “useful”
- it needs internal access to authoritative subsystems
- players or operators demand it as a justification source

Including discard criteria is a sign of architectural maturity.

---

## Final Verdict

**No blocking issues.**  
SMWSD is conceptually valid *as written*.

### I recommend:
- Adding **2–4 clarifying sentences** (non-authority labeling, unknown as steady state, no inference)
- Keeping it explicitly optional and socially non-binding

If you want, next we can:
- **Lock this as-is**
- **Add a short “Concept Lock Addendum”**
- **Or formally discard it and document why**

Tell me which direction you want to take.
