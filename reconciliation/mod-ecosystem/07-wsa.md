# WSA — World State Authority — conversation reconciliation

Status: historical concept recovery; not implemented or newly approved.

## Source evidence

- Markdown: `extracted_chats/ExosWoW Mod Ecosystem/7. WSA — World State Authority_697a8408-078c-832c-890d-d54bca5b6228.md` (blob `76f59f7147369e40d6e9809b58f8c33c13770c4a`)
- Raw: `extracted_chats/ExosWoW Mod Ecosystem/7. WSA — World State Authority_697a8408-078c-832c-890d-d54bca5b6228.raw.json` (blob `218487d723cdc797e2fae869949b492842654d1b`)
- Conversation: `697a8408-078c-832c-890d-d54bca5b6228`
- Active branch: 3/3 raw nodes; 2/2 human-visible messages verified against raw text.
- Message 1, user: `b3c6925c-a58c-4f20-803e-eb91b5bc22f2`
- Message 2, assistant: `bd80e376-e0f0-43fa-96f1-b64bbc49091e`
- Fenced blocks: 0. No separately verified runtime implementation. No matching dedicated module identified in the original four-repository inventory; this is a concept record, not proof that related functionality never existed.

## Findings

- Scope: World-only, read-only facts; independent optional authority, parallel to CSA. No policy or mutation.
- Outstanding decisions: Temporal model, granularity, aggregation, canonical taxonomy and explicit non-guarantees remain open.
- Cross-component reconciliation: Earlier CSA descriptions include world-derived state. Define ownership of world versus character-scoped facts without silently merging authorities.
- The user supplied the concept contract; the assistant reviewed it and proposed clarifications. No subsequent owner affirmation of those suggestions appears in this conversation. Treat the initial contract as historical user direction and suggestions as unapproved proposals.

## Recovered user concept (verbatim from the visible export)

## 🧭 WSA — World State Authority (CONCEPT / OPTIONAL)

WSA (World State Authority) is a proposed, OPTIONAL component in the
ExosWoW Ultimate Mod Ecosystem.

WSA is a read-only authority for WORLD-LEVEL FACTS, analogous to CSA
(Character State Authority), but scoped to non-character state.

This chat exists to park, refine, or discard the concept.
No implementation commitment is implied.

---

## 🔒 GOVERNANCE CONTEXT — EXOSWOW ULTIMATE MOD ECOSYSTEM (LOCKED)

This component operates under the ExosWoW Ultimate Mod Ecosystem
Project Index (IMMUTABLE ONCE LOCKED).

Authoritative Architecture Stack:
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA / WSA → PEF → Policy → Content → IBS → ABG

---

## INTENDED ROLE (NON-AUTHORITATIVE BEHAVIOR PROHIBITED)

WSA reports authoritative, observable WORLD STATE facts only.

Examples (non-exhaustive):
- Instance context (mode flags, affixes, difficulty context)
- World or zone state (phases, alerts, seasonal flags)
- Server-level state (events active, progression phase)
- Environmental context relevant to gameplay

WSA MUST NOT:
- define policy
- enforce rules
- infer permissions
- apply gameplay effects
- tune difficulty
- influence rewards or progression

---

## GLOBAL NON-NEGOTIABLES (ACKNOWLEDGED BY THIS CHAT)

1. Authority Gradient (LOCKED)
- WSA is a FACTS-layer component.
- WSA MAY be consumed by PEF, policy, content, behavior, and tuning.
- WSA MUST NOT depend on PEF, policy, content, behavior, or tuning.

2. Standalone + Additive Integration (LOCKED)
- WSA MUST be fully useful as a standalone mod.
- Integration with other mods is explicit and additive only.
- No mod may silently require WSA.

3. No Reach-In Rule (LOCKED)
- WSA exposes world facts only via published interfaces.
- Other mods MUST NOT read or mutate WSA internal state.
- WSA MUST NOT reach into other mods.

4. Enforcement Prohibition (LOCKED)
- WSA reports WHAT IS TRUE about the world.
- WSA MUST NOT decide what is allowed or disallowed.

5. Conservative-By-Default Posture (LOCKED)
- If a world fact is unknown, WSA MUST report it as unknown.
- WSA MUST NOT infer or fabricate world context.

6. Dependency Failure Policy (STRICT — LOCKED)
- WSA MUST have no HARD dependencies on other ExosWoW mods.
- OPTIONAL integrations MUST degrade cleanly.
- Runtime dependency failure is prohibited.

7. Shared Dependency Manifest (LOCKED)
- WSA declares dependencies and exported fact interfaces
  via the shared manifest schema.
- Silent assumptions of other systems are prohibited.

8. Index Governance (LOCKED)
- This chat is scoped strictly to WSA concept and governance.
- Global assumptions are not re-litigated here.
- Boundary violations are corrected immediately.

---

## STATUS

- Component: OPTIONAL / CONCEPT
- Authority: FACTS ONLY
- Standalone: YES
- Removable: YES (no impact on correctness)

This component may be:
- implemented later
- postponed indefinitely
- or discarded entirely

Removing WSA MUST NOT break any other mod.

## Historical assistant review (verbatim; not approval)

This is already very clean conceptually. At the level you’re asking for (pre-code, hardening, discard-or-keep), there are **no architectural violations** here. WSA fits the ExosWoW authority gradient correctly and does not contaminate enforcement, policy, or tuning.

That said, there **are a few precise points worth tightening or explicitly deciding**, not because something is wrong, but because these are the *only remaining ambiguity surfaces* if this were ever implemented.

I’ll separate this into **(A) confirmations**, **(B) hard questions you should explicitly answer**, and **(C) optional refinements**. If you answer or lock these, the concept is fully hardened.

---

## A. What Is Already Correct and Locked

You got all of these right; I’m explicitly confirming them so we don’t revisit them later:

1. **Correct Layer Placement**
   - WSA sits cleanly alongside CSA in the *Facts* layer.
   - Downstream-only consumption is enforced.
   - No back-edges exist. This is critical and satisfied.

2. **Authority Scope**
   - “World-level facts” is the correct abstraction.
   - No policy, no inference, no gameplay mutation.
   - Unknowns are surfaced as unknown, not guessed.

3. **Optionality & Removability**
   - This is *genuinely* optional.
   - No correctness degradation if absent.
   - That alone disqualifies many bad designs—yours passes.

4. **No Reach-In / No Enforcement**
   - Explicit interface-only exposure.
   - No cross-mod mutation.
   - Enforcement prohibition is unambiguous.

5. **Dependency Discipline**
   - No hard dependencies.
   - Clean degradation is required.
   - This aligns perfectly with ExosWoW’s modular ethos.

There is nothing here that contradicts CSA, PEF, IBS, or ABG.

---

## B. The Only Questions You Still Need to Answer (Conceptually)

These are **not problems**, but they are the last decisions that determine whether WSA is *merely nice* or *dangerously vague* if implemented.

### 1. What Is the Temporal Model of World Facts?

You should decide **explicitly** whether WSA facts are:

- **Snapshot-only** (current state only)
- **Event-driven** (state + transitions)
- **Versioned snapshots** (state with revision IDs)

I strongly recommend you lock this sentence somewhere:

> *WSA reports the current observable world state only; it does not provide historical queries or event replay.*

Why this matters:
- Prevents “WSA as poor man’s event bus”
- Prevents downstream mods from abusing it for inference
- Keeps determinism and replay out of scope

If you *ever* want history, that becomes a **different component**.

---

### 2. How Granular Is a “World Fact”?

You should decide whether WSA facts are:

- **Coarse-grained** (e.g., “Winter Veil active”)
- **Fine-grained** (e.g., “Zone 12 phase = 3, subphase = B”)

Either is valid — but you should lock the rule:

> *WSA exposes only facts that are globally observable and stable for meaningful gameplay decisions.*

This avoids:
- Poll-spamming
- Micro-state leakage
- Turning WSA into a live telemetry mirror

If a fact changes every tick, it does not belong in WSA.

---

### 3. Can WSA Aggregate, or Only Report?

This is subtle but important.

Example:
- “Server is in Phase 3” → aggregation
- “Server flag PHASE_3 = true” → reporting

I recommend you lock:

> *WSA may normalize and aggregate raw engine signals into stable world facts, but may not infer intent, outcomes, or permissions.*

This allows:
- Phase consolidation
- Event state normalization
- Engine quirks being abstracted away

Without allowing *inference*.

---

## C. Optional Refinements (Only If You Want Maximum Clarity)

These are **nice-to-haves**, not requirements.

### 1. Explicit Symmetry Statement with CSA

One sentence would fully lock mental models:

> *WSA is to the world what CSA is to characters: authoritative, read-only, normalized, and policy-agnostic.*

This helps future contributors instantly “get it.”

---

### 2. Fact Taxonomy (Non-Binding)

You might optionally define categories (purely descriptive):

- Temporal (events, seasons)
- Spatial (zones, instances)
- Global (server phase, ruleset)
- Environmental (alerts, world flags)

This does **not** constrain implementation, but helps prevent scope creep.

---

### 3. Explicit Non-Guarantees

To prevent future misuse, you could explicitly state WSA does **not** guarantee:

- Real-time precision
- Deterministic replay
- Change notifications
- Completeness of all world data

This shuts down future “but couldn’t WSA also…” arguments.

---

## Final Assessment

**Result:**  
✅ Concept is sound  
✅ Boundaries are respected  
✅ Optionality is real  
✅ No governance conflicts  
⚠️ Only minor clarifications remain (temporal model, granularity, aggregation)

If you answer or lock the questions in **Section B**, this chat can be considered **conceptually complete**.

At that point, the correct next action is exactly what you said at the top:

> park it, refine it later, or discard it — with zero architectural debt either way.

If you want, next we can:
- explicitly **lock WSA as “parked”**, or  
- write a **one-paragraph “WSA will not be implemented yet” note**, or  
- compare WSA vs *not having WSA at all* to see if it’s even worth keeping.

No pressure — the concept is already valid.
