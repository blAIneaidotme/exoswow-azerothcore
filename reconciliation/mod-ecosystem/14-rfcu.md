# RFCU — Role Feedback & Coaching UI — conversation reconciliation

Status: historical concept recovery; not implemented or newly approved.

## Source evidence

- Markdown: `extracted_chats/ExosWoW Mod Ecosystem/14. RFCU — Role Feedback & Coaching UI_697a8913-eb14-8326-b85d-ff4b5f49285c.md` (blob `14524ba05bb2e188e884d8c00137ef916d4b3a11`)
- Raw: `extracted_chats/ExosWoW Mod Ecosystem/14. RFCU — Role Feedback & Coaching UI_697a8913-eb14-8326-b85d-ff4b5f49285c.raw.json` (blob `1ee0b0e7273d38f5d9797841018a53e8d0176612`)
- Conversation: `697a8913-eb14-8326-b85d-ff4b5f49285c`
- Active branch: 3/3 raw nodes; 2/2 human-visible messages verified against raw text.
- Message 1, user: `3dd60831-1e9e-4e21-8321-cd0daf9bbc0d`
- Message 2, assistant: `63dbfb7c-0756-4b68-a75f-41cdf220b91e`
- Fenced blocks: 0. No separately verified runtime implementation. No matching dedicated module identified in the original four-repository inventory; this is a concept record, not proof that related functionality never existed.

## Findings

- Scope: Nonjudgmental contextual role feedback without ranking, rewards, punishments or tuning control.
- Outstanding decisions: Timing, self-comparison, counterfactuals, incomplete data, why messages, suppression and anti-shaming constraints remain open.
- Cross-component reconciliation: Avoid social pressure or emergent optimization becoming soft enforcement. No authoritative scoring or behavior-policy feedback.
- The user supplied the concept contract; the assistant reviewed it and proposed clarifications. No subsequent owner affirmation of those suggestions appears in this conversation. Treat the initial contract as historical user direction and suggestions as unapproved proposals.

## Recovered user concept (verbatim from the visible export)

## 🧭 RFCU — Role Feedback & Coaching UI (CONCEPT / OPTIONAL)

RFCU (Role Feedback & Coaching UI) is a proposed, OPTIONAL player-facing
feedback and coaching component in the ExosWoW Ultimate Mod Ecosystem.

RFCU provides READ-ONLY, contextual feedback to players about role
pressure, effectiveness, and situational awareness, without ranking,
penalizing, or enforcing behavior.

This chat exists to park, refine, or discard the concept.
No implementation commitment is implied.

---

## 🔒 GOVERNANCE CONTEXT — EXOSWOW ULTIMATE MOD ECOSYSTEM (LOCKED)

This component operates under the ExosWoW Ultimate Mod Ecosystem
Project Index (IMMUTABLE ONCE LOCKED).

Authoritative Architecture Stack:
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA / WSA → PEF → Policy → Content → IBS → ABG

RFCU sits OUTSIDE the authority stack as a PRESENTATION / COACHING layer.

---

## INTENDED ROLE (FEEDBACK ONLY)

RFCU provides:
- real-time or post-combat role feedback (tank/healer/DPS context)
- situational awareness cues (pressure, risk, coordination load)
- explanatory coaching messages tied to observed context

RFCU MAY:
- display overlays, summaries, or tooltips
- expose read-only coaching APIs for addons

RFCU MUST NOT:
- rank players
- apply penalties or rewards
- gate content
- influence enforcement or tuning
- shame or judge players

---

## GLOBAL NON-NEGOTIABLES (ACKNOWLEDGED BY THIS CHAT)

1. Non-Authoritative Coaching (LOCKED)
- RFCU is DESCRIPTIVE and SUPPORTIVE only.
- RFCU MUST NOT influence gameplay decisions or outcomes.

2. Standalone + Additive Integration (LOCKED)
- RFCU MUST be useful as a standalone learning/awareness mod.
- Integrations with IBS, ABG, or UI addons are explicit and optional.
- No mod may require RFCU to function.

3. No Reach-In Rule (LOCKED)
- RFCU consumes published facts, behavior signals, and tuning context ONLY.
- RFCU MUST NOT read or mutate internal state of any mod.

4. Enforcement & Policy Prohibition (LOCKED)
- RFCU MUST NOT allow, deny, or modify actions.
- RFCU MUST NOT reinterpret policy or enforcement decisions.

5. Conservative-By-Default Posture (LOCKED)
- If feedback data is incomplete or ambiguous, RFCU MUST present
  neutral guidance or withhold feedback rather than infer.

6. Dependency Failure Policy (STRICT — LOCKED)
- RFCU MUST have no HARD dependencies on other ExosWoW mods.
- OPTIONAL integrations MUST degrade cleanly.
- Runtime dependency failure is prohibited.

7. Shared Dependency Manifest (LOCKED)
- RFCU declares consumed feedback sources and exported addon APIs
  via the shared manifest schema.
- Silent assumptions of system presence are prohibited.

8. Index Governance (LOCKED)
- This chat is scoped strictly to RFCU concept and governance.
- Global assumptions are not re-litigated here.
- Boundary violations are corrected immediately.

---

## STATUS

- Component: OPTIONAL / UI / COACHING / CONCEPT
- Authority: NONE
- Standalone: YES
- Removable: YES (loss of coaching feedback only)

Removing RFCU MUST NOT affect gameplay correctness,
legality, or enforcement.

## Historical assistant review (verbatim; not approval)

This is already well-scoped and unusually clean for a *player-facing* concept. I’ll stay strictly in-bounds and treat this as a governance hardening pass: **questions, risks, and concrete suggestions**—not implementation.

---

## ✅ High-Level Assessment

RFCU is **architecturally valid** within ExosWoW *because*:

- It is **explicitly non-authoritative**
- It sits **outside the authority stack**
- It is **removable without semantic impact**
- It obeys **read-only, no-reach-in, no-enforcement** rules

Nothing here violates CSA / PEF / Policy / IBS / ABG boundaries.

That said, player-facing feedback systems are where *implicit authority creep* usually sneaks in. The rest of this response is about preventing that.

---

## 🔍 Clarifying Questions (Conceptual, Not Implementation)

These are not blockers, but answering them *locks the concept tighter*.

### 1. What is RFCU’s **time authority**?
You say:
> real-time or post-combat role feedback

Question:
- Does RFCU **explicitly distinguish** between:
  - *live situational hints* (ephemeral, best-effort)
  - *post-event reflection* (summary, retrospective)

**Why it matters:**  
Live feedback *feels* authoritative even if it isn’t. A single line clarifying that *real-time feedback is advisory and lossy* would be valuable.

👉 Suggestion:  
Add a principle like:
> *“Real-time feedback is provisional and may be incomplete; post-combat summaries are explanatory only.”*

---

### 2. Does RFCU ever imply **counterfactuals**?
Example:
- “You could have mitigated more damage”
- “Healing pressure was high due to positioning”

These are *interpretive*, not factual.

Question:
- Is RFCU allowed to speculate about **what could have happened**, or only describe **what was observed**?

**Why it matters:**  
Counterfactual coaching is where players interpret guidance as *judgment* or *expectation*.

👉 If allowed, it should be explicitly framed as:
> “One possible explanation”  
> “A common pattern in similar situations”

---

### 3. Is RFCU allowed to **compare the player to themselves**?
You forbid ranking against others (good), but what about:
- “Higher pressure than your recent average”
- “More interrupts missed than usual for you”

This is subtle, but important.

👉 If **yes**, define it explicitly as:
- *Self-referential, non-normative comparison*
- No external baselines
- No “good/bad” language

👉 If **no**, say so clearly.

---

## ⚠️ Identified Risk Zones (and How to Lock Them Down)

### Risk 1: *Soft Enforcement via Language*
Even without penalties, wording can *feel* punitive.

**Mitigation (Governance-Level):**
Add a **Language Neutrality Rule**:

> RFCU messaging MUST avoid prescriptive or moralized language  
> (e.g., “should”, “failed”, “incorrect”, “mistake”).  
>  
> Preferred framing: observational, conditional, or contextual.

This is governance, not UX bikeshedding.

---

### Risk 2: Emergent Meta-Pressure
Players may treat RFCU feedback as “the right way to play.”

**Mitigation:**
Add an explicit **Non-Optimization Disclaimer** principle:

> RFCU does not define optimal play, correct rotations, or preferred strategies.  
> It reports context and pressure, not performance targets.

This protects against community misuse.

---

### Risk 3: Data Completeness Illusion
Players often assume UI feedback is *complete*.

You already address this with Conservative-By-Default, which is excellent—but I’d sharpen it:

> RFCU MUST surface uncertainty when applicable  
> (e.g., “based on available signals”, “partial context”).

This prevents false confidence.

---

## 📐 Suggested Additions (Optional but Strong)

These are **additive**, not required.

### 1. Explicit “Why You’re Seeing This” Channel
Even one sentence like:
> “This feedback is shown because RFCU detected sustained incoming damage during X.”

This reinforces descriptiveness and defuses authority assumptions.

---

### 2. Feedback Suppression as a First-Class Outcome
You imply this already, but I’d codify it:

> Withholding feedback is a valid and preferred outcome when context is ambiguous.

That makes *silence* an intentional behavior, not a failure.

---

### 3. Explicit Anti-Shaming Clause
You say “must not shame or judge players”—good.

Consider adding:
> RFCU MUST NOT display feedback in a way that is visible to other players by default.

This prevents social enforcement via UI leakage.

---

## 🔄 Boundary Cross-Check Against ExosWoW Stack

| Layer | RFCU Interaction | Status |
|------|------------------|--------|
| CSA / WSA | Consumes facts | ✅ Read-only |
| PEF | None | ✅ |
| Policy | None | ✅ |
| Content | None | ✅ |
| IBS | Optional signal consumption | ✅ |
| ABG | Optional context display | ✅ |
| Authority | None | ✅ Explicitly denied |

No boundary violations detected.

---

## 🧾 Final Determination

- ✅ Concept is **sound**
- ✅ Governance posture is **strong**
- ⚠️ Minor clarification recommended around:
  - time authority
  - counterfactual language
  - self-comparison
- 🧱 No blockers
- 🔒 Nothing here *must* be transferred to other chats unless you later decide RFCU becomes non-optional (which would require a re-review)

If you want, next steps could be:
- tightening language rules
- defining a minimal “feedback fact contract”
- or deliberately **discarding** RFCU with confidence that nothing breaks

But as-is: **this concept is safe to park indefinitely.**
