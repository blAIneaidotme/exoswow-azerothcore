# GCH — Gameplay Context HUD — conversation reconciliation

Status: historical concept recovery; not implemented or newly approved.

## Source evidence

- Markdown: `extracted_chats/ExosWoW Mod Ecosystem/11. GCH — Gameplay Context HUD_697a87c3-c000-8328-976d-3a98aa993db3.md` (blob `147b3eb858ba08fdae074cd4688bea52e324ee09`)
- Raw: `extracted_chats/ExosWoW Mod Ecosystem/11. GCH — Gameplay Context HUD_697a87c3-c000-8328-976d-3a98aa993db3.raw.json` (blob `e457439311690112aab1d3ae60351d13b4a91ab9`)
- Conversation: `697a87c3-c000-8328-976d-3a98aa993db3`
- Active branch: 3/3 raw nodes; 2/2 human-visible messages verified against raw text.
- Message 1, user: `4b1c9b7e-ba2b-489e-ba0e-e7071dfbda54`
- Message 2, assistant: `768fd016-7ce8-443f-a1a7-4e5dcb0278b1`
- Fenced blocks: 0. No separately verified runtime implementation. No matching dedicated module identified in the original four-repository inventory; this is a concept record, not proof that related functionality never existed.

## Findings

- Scope: Display-only published context showing what and why, never hidden math or advice masquerading as authority.
- Outstanding decisions: Source contract, visibility, staleness/freshness, API shape, UI neutrality, discard criteria and non-optimization guarantee remain open.
- Cross-component reconciliation: Distinguish GCH presentation from EWOS explanations and ExosContext; avoid duplicated authority.
- The user supplied the concept contract; the assistant reviewed it and proposed clarifications. No subsequent owner affirmation of those suggestions appears in this conversation. Treat the initial contract as historical user direction and suggestions as unapproved proposals.

## Recovered user concept (verbatim from the visible export)

## 🧭 GCH — Gameplay Context HUD (CONCEPT / OPTIONAL)

GCH (Gameplay Context HUD) is a proposed, OPTIONAL player-facing UI
component in the ExosWoW Ultimate Mod Ecosystem.

GCH provides a READ-ONLY, authoritative visualization of current
gameplay context so players can understand WHAT is happening and WHY.

This chat exists to park, refine, or discard the concept.
No implementation commitment is implied.

---

## 🔒 GOVERNANCE CONTEXT — EXOSWOW ULTIMATE MOD ECOSYSTEM (LOCKED)

This component operates under the ExosWoW Ultimate Mod Ecosystem
Project Index (IMMUTABLE ONCE LOCKED).

Authoritative Architecture Stack:
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA / WSA → PEF → Policy → Content → IBS → ABG

GCH sits OUTSIDE the authority stack as a PRESENTATION layer only.

---

## INTENDED ROLE (PLAYER VISIBILITY ONLY)

GCH presents authoritative context to players, such as:
- difficulty or mode context (e.g. Hard Mode active)
- encounter or instance modifiers
- world or zone danger level
- behavior escalation state
- tuning posture (high-level, non-numeric)

GCH MAY:
- display icons, meters, panels, or overlays
- expose a clean, read-only addon API for context queries

GCH MUST NOT:
- define facts
- influence policy
- enforce rules
- tune gameplay
- grant or deny permissions
- expose hidden math or exploitable internals

---

## GLOBAL NON-NEGOTIABLES (ACKNOWLEDGED BY THIS CHAT)

1. Non-Authoritative Presentation (LOCKED)
- GCH is DISPLAY-ONLY.
- GCH MUST NOT influence gameplay outcomes or decisions.

2. Standalone + Additive Integration (LOCKED)
- GCH MUST be useful as a standalone UI mod.
- Integration with CSA, WSA, PEF, IBS, or ABG is explicit and additive.
- No mod may require GCH to function.

3. No Reach-In Rule (LOCKED)
- GCH consumes published facts and signals ONLY.
- GCH MUST NOT read or mutate internal state of any mod.

4. Enforcement & Policy Prohibition (LOCKED)
- GCH MUST NOT gate, block, or allow any action.
- GCH MUST NOT approximate or explain policy intent beyond
  what is explicitly published.

5. Conservative-by-Default Posture (LOCKED)
- If context information is unavailable or ambiguous, GCH MUST
  display “unknown” or hide the element rather than infer.

6. Dependency Failure Policy (STRICT — LOCKED)
- GCH MUST have no HARD dependencies on other ExosWoW mods.
- OPTIONAL integrations MUST degrade cleanly.
- Runtime dependency failure is prohibited.

7. Shared Dependency Manifest (LOCKED)
- GCH declares consumed context interfaces and exported addon APIs
  via the shared manifest schema.
- Silent assumptions of system presence are prohibited.

8. Index Governance (LOCKED)
- This chat is scoped strictly to GCH concept and governance.
- Global assumptions are not re-litigated here.
- Boundary violations are corrected immediately.

---

## STATUS

- Component: OPTIONAL / UI / PLAYER-FACING / CONCEPT
- Authority: NONE
- Standalone: YES
- Removable: YES (loss of context visibility only)

Removing GCH MUST NOT affect gameplay correctness or enforcement.

## Historical assistant review (verbatim; not approval)

This concept is internally consistent and *properly placed* outside the authority stack. At a governance level, it is already cleaner than most UI-layer proposals I see. That said, there **are a few concrete refinements and edge-case locks** worth addressing now, while this is still conceptual.

Below are **targeted questions + suggestions**, scoped strictly to GCH and aligned with your non-negotiables.

---

## 1. Clarify the Authority Source Contract (Suggestion)

Right now GCH is described as “authoritative visualization,” which is correct *from the player’s point of view*, but you should explicitly lock this phrasing:

**Recommendation (conceptual lock):**
> GCH displays *authoritatively sourced* context, not *authoritative interpretations*.

Why this matters:
- Prevents future drift where GCH is accused of “being wrong” when the underlying mod changes semantics.
- Makes it explicit that *authority ends at the producer*, not the renderer.

This aligns perfectly with your CSA/PEF separation philosophy.

---

## 2. Add an Explicit “Visibility Budget” Rule (New Governance Suggestion)

You already prohibit exposing exploitable internals, but this can be tightened further.

**Proposed rule: Visibility Budget (LOCKABLE)**
- GCH may only display **coarse, categorical, or state-based context**
- Numeric values are prohibited unless explicitly published as player-facing by the source mod
- Any context that could be reverse-engineered into tuning parameters is disallowed by default

Example:
- ✅ “Hard Mode Active”
- ❌ “Enemy damage +18%”
- ✅ “Behavior Escalation: High”
- ❌ “Threat threshold crossed at 0.73”

This prevents ABG/IBS leakage without relying on “good behavior.”

---

## 3. Define a Context Freshness & Staleness Policy (Gap)

What happens if context becomes stale?

Right now you say:
> “If context information is unavailable or ambiguous, show unknown or hide.”

That’s good, but incomplete.

**Add one of the following (pick one and lock it):**
- **Strict live-only:** GCH displays only data refreshed within the current frame/tick window
- **Soft stale indicator:** GCH may display last-known context *only if clearly marked as stale*

I recommend **strict live-only** for safety. It reinforces:
- No caching authority
- No accidental inference
- No desync blame

---

## 4. Add a “No Player Optimization Guarantee” (Strong Suggestion)

This is subtle but important.

**Proposed invariant:**
> GCH must not provide sufficient information for players to optimize or game systems beyond what emergent gameplay already allows.

This is **not** about hiding difficulty—it’s about preventing:
- Pre-pull scouting advantages
- Addon-driven min/max behavior
- Soft enforcement via UI pressure

This protects IBS and ABG from becoming “solved” through UI telemetry.

---

## 5. API Shape Question (Clarification Needed)

You mention:
> “expose a clean, read-only addon API for context queries”

Two clarifying questions (answering them locks this down):

1. Is the API **pull-only**, or may it emit events?
   - I strongly recommend **pull-only**, with optional change notifications that carry *no payload*, only “context updated.”

2. Is the API **namespaced and versioned** from day one?
   - If yes, state it explicitly now to avoid ABI debt.

Neither question blocks the concept, but answering them prevents future churn.

---

## 6. Add a “UI Neutrality” Clause (Optional but Clean)

This is more philosophical, but fits your ecosystem tone.

**Suggested clause:**
> GCH must not editorialize, warn, instruct, or recommend player behavior.  
> It reports context, not guidance.

Example:
- ✅ “Zone Danger: Elevated”
- ❌ “You should leave this area”
- ❌ “Group recommended”

This keeps GCH from creeping into soft policy or coaching.

---

## 7. Explicit Discard Criteria (Very Healthy Addition)

Since this chat exists to *park, refine, or discard* the concept, define when it should be dropped.

**Suggested discard triggers:**
- If any core mod must add special-case logic “for GCH”
- If gameplay balance discussions start referencing GCH visibility
- If players treat GCH as required knowledge for success

This gives you a clean exit without sunk-cost bias.

---

## Bottom Line

**No red flags. No boundary violations. No authority leaks.**  
This is a *well-disciplined, properly scoped presentation layer*.

**Net assessment:**
- ✔ Concept is viable
- ✔ Governance alignment is strong
- 🔧 A few locks would harden it further
- ❌ Nothing here *requires* implementation

If you want, next steps could be:
- Lock the additional rules above
- Or formally mark GCH as “Archived Concept — Approved but Unscheduled”
- Or discard it cleanly with rationale

Tell me which direction you want to go, and I’ll stay strictly within that scope.
