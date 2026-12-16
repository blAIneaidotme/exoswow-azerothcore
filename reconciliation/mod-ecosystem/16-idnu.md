# IDNU — Interactive Difficulty Negotiation UI — conversation reconciliation

Status: historical concept recovery; not implemented or newly approved.

## Source evidence

- Markdown: `extracted_chats/ExosWoW Mod Ecosystem/16. IDNU — Interactive Difficulty Negotiation UI_697a89d9-4830-8326-95bc-5b369a1c024d.md` (blob `fe212c8ce6e508b21ff485aad99ba3ae3831fa57`)
- Raw: `extracted_chats/ExosWoW Mod Ecosystem/16. IDNU — Interactive Difficulty Negotiation UI_697a89d9-4830-8326-95bc-5b369a1c024d.raw.json` (blob `1cb4065d04b6bc912128e1c47e26d68f510aed6b`)
- Conversation: `697a89d9-4830-8326-95bc-5b369a1c024d`
- Active branch: 3/3 raw nodes; 2/2 human-visible messages verified against raw text.
- Message 1, user: `20715734-0ff5-40fd-85a0-d0dc6bacd333`
- Message 2, assistant: `2b02f2b7-6e4a-49c2-a1a4-3b3c62ecb4e0`
- Fenced blocks: 0. No separately verified runtime implementation. No matching dedicated module identified in the original four-repository inventory; this is a concept record, not proof that related functionality never existed.

## Findings

- Scope: Advisory preview and signaling supporting informed consent; no reward, permission or enforcement effects.
- Outstanding decisions: Preview provenance, snapshot/live drift, zero state, signal contamination, partial failure, soft commitment and non-influence of reward/progression remain open.
- Cross-component reconciliation: Reconcile ABG suggestions and player opt-in with read-only addon charter; UI signal is not tuning command or binding agreement.
- The user supplied the concept contract; the assistant reviewed it and proposed clarifications. No subsequent owner affirmation of those suggestions appears in this conversation. Treat the initial contract as historical user direction and suggestions as unapproved proposals.

## Recovered user concept (verbatim from the visible export)

## 🧭 IDNU — Interactive Difficulty Negotiation UI (CONCEPT / OPTIONAL)

IDNU (Interactive Difficulty Negotiation UI) is a proposed, OPTIONAL
player-facing advisory interface in the ExosWoW Ultimate Mod Ecosystem.

IDNU allows players or groups to PREVIEW, SIGNAL, or DISCUSS desired
difficulty context before gameplay begins, without granting authority
or enforcing outcomes.

This chat exists to park, refine, or discard the concept.
No implementation commitment is implied.

---

## 🔒 GOVERNANCE CONTEXT — EXOSWOW ULTIMATE MOD ECOSYSTEM (LOCKED)

This component operates under the ExosWoW Ultimate Mod Ecosystem
Project Index (IMMUTABLE ONCE LOCKED).

Authoritative Architecture Stack:
Facts → Enforcement → Rules → Content → Behavior → Tuning
CSA / WSA → PEF → Policy → Content → IBS → ABG

IDNU sits AT THE UI BOUNDARY as an ADVISORY / PREVIEW layer only.

---

## INTENDED ROLE (ADVISORY ONLY)

IDNU allows:
- preview of expected difficulty context (e.g. Hard Mode effects)
- signaling of player or group preferences
- informed consent before entering content

IDNU MAY:
- display projected difficulty changes
- show non-binding previews or summaries
- integrate with UI or addons for coordination

IDNU MUST NOT:
- enforce difficulty
- grant access
- override policy
- bypass PEF
- guarantee outcomes
- imply entitlement to a mode or reward

---

## GLOBAL NON-NEGOTIABLES (ACKNOWLEDGED BY THIS CHAT)

1. Advisory-Only Interaction (LOCKED)
- IDNU provides PREVIEW and SIGNALING only.
- IDNU MUST NOT influence enforcement or policy decisions.

2. Standalone + Additive Integration (LOCKED)
- IDNU MUST be useful as a standalone coordination/preview UI.
- Integrations with PIDS, ABG, or UI addons are explicit and optional.
- No mod may require IDNU to function.

3. No Reach-In Rule (LOCKED)
- IDNU consumes published facts, previews, or declared intent ONLY.
- IDNU MUST NOT read or mutate internal state of any mod.

4. Enforcement & Policy Prohibition (LOCKED)
- IDNU MUST NOT allow, deny, or modify actions.
- Final authority always remains with PEF.

5. Conservative-By-Default Posture (LOCKED)
- If preview data is unavailable or ambiguous, IDNU MUST
  display uncertainty rather than infer.

6. Dependency Failure Policy (STRICT — LOCKED)
- IDNU MUST have no HARD dependencies on other ExosWoW mods.
- OPTIONAL integrations MUST degrade cleanly.
- Runtime dependency failure is prohibited.

7. Shared Dependency Manifest (LOCKED)
- IDNU declares consumed preview interfaces and exported addon APIs
  via the shared manifest schema.
- Silent assumptions of system presence are prohibited.

8. Index Governance (LOCKED)
- This chat is scoped strictly to IDNU concept and governance.
- Global assumptions are not re-litigated here.
- Boundary violations are corrected immediately.

---

## STATUS

- Component: OPTIONAL / UI / ADVISORY / CONCEPT
- Authority: NONE
- Standalone: YES
- Removable: YES (loss of preview/coordination UI only)

Removing IDNU MUST NOT affect gameplay correctness,
legality, or enforcement.

## Historical assistant review (verbatim; not approval)

This is already very tight conceptually. I’ll stay strictly within **IDNU scope** and treat this as a hardening / adversarial review, not a redesign.

Below are **targeted questions + concrete suggestions**. If you accept or explicitly reject each, this chat can be considered conceptually complete.

---

## 1. Advisory vs. “Soft Commitment” Ambiguity

### Risk
Even without enforcement, **UI signaling can create perceived obligation**:
- “We agreed to Hard”
- “The UI showed we were doing X”
- Social pressure becomes *de facto* enforcement.

This is not a code problem — it’s a **semantic risk**.

### Suggested Lock
Add an explicit **Non-Commitment Doctrine**:

> **IDNU signals are non-binding expressions of preference, not commitments.  
> No player, group, or system may treat IDNU state as an agreement, promise, or contract.**

This matters especially for:
- Group finder / premade tooling
- Streamers / raid leaders
- Post-failure disputes (“but IDNU said…”)

---

## 2. Preview Provenance & Trust Signaling

### Risk
If IDNU displays previews (e.g. “expected difficulty”), users may assume:
- correctness
- freshness
- completeness

That violates Conservative-By-Default unless **explicitly framed**.

### Suggested Addition: Preview Provenance Labels (UI-Level Only)

Every preview panel must declare one of:

- **Authoritative Preview Available** (derived from published preview interface)
- **Heuristic / Estimated Preview**
- **Unavailable / Unknown**

This is **not enforcement**, just epistemic hygiene.

No provenance → must default to **Unknown**.

---

## 3. Snapshot vs. Live Drift

### Risk
IDNU previews something *before entry*, but:
- party comp changes
- ABG scaling changes
- server state shifts

Users may misinterpret previews as *live guarantees*.

### Suggested Lock
Add a **Temporal Validity Clause**:

> All IDNU previews are point-in-time snapshots.  
> IDNU MUST NOT represent previews as stable, live, or guaranteed beyond the moment shown.

Optional UI affordance:
- “Preview generated at: T”
- Not required, but conceptually allowed

---

## 4. Zero-State Behavior (First-Use / Empty Room)

### Risk
What does IDNU show when:
- solo player
- no integrations
- no preview interfaces
- no signals yet

Bad UIs invent meaning.

### Suggested Explicit Zero-State Rule

When no data is available, IDNU MUST:
- show **explicit uncertainty**
- avoid placeholders that imply defaults
- avoid “recommended” anything

Example allowed:
> “No difficulty preview available. Gameplay will proceed under normal rules.”

---

## 5. Cross-Addon Signaling Contamination

### Risk
Other addons may scrape IDNU UI or exported APIs and *reinterpret* signals as authority.

### Suggested Hard Boundary

Add an **Export Classification Rule**:

> Any API or addon interface exposed by IDNU MUST be explicitly labeled as  
> `ADVISORY_ONLY` and MUST NOT include fields that resemble decisions, approvals, or modes.

No fields like:
- `selected_mode`
- `approved_difficulty`
- `locked_setting`

Prefer:
- `declared_preference`
- `expressed_interest`
- `preview_summary`

This prevents semantic leakage.

---

## 6. Failure Semantics (Not Just Dependency Failure)

You covered dependency failure well. One more edge:

### Risk
Partial data failure:
- some previews load
- others fail
- mixed confidence UI

### Suggested Rule: Partial Failure Escalation

> If any displayed preview element is missing or degraded,  
> IDNU MUST elevate uncertainty for the *entire* preview set rather than mixing confidence levels.

This avoids false precision.

---

## 7. Explicit Non-Influence on Rewards & Progression

### Risk
Players often equate “difficulty discussion” with:
- loot
- achievements
- progression legitimacy

Even previewing difficulty can imply reward deltas.

### Suggested Lock (One Line)

> IDNU MUST NOT preview, imply, or summarize rewards, loot, achievements, or progression outcomes.

Even if other mods do — IDNU does not.

---

## 8. Naming & UX Language Constraints

This is subtle but important.

### Risk
Words like:
- “Negotiate”
- “Agree”
- “Select”
carry authority connotations.

### Suggested Constraint
At the **UX language level**:

Allowed verbs:
- Preview
- Signal
- Express
- Indicate
- Discuss

Prohibited verbs:
- Choose
- Set
- Lock
- Approve
- Commit

This is governance, not copywriting.

---

## 9. Removal Test (You Mostly Passed — One More Angle)

You state:
> Removing IDNU MUST NOT affect gameplay correctness

Add one more explicit test:

> Removing IDNU MUST NOT alter **player-visible system messages**, errors, or outcomes — only the absence of preview/coordination UI.

This prevents “silent coupling” later.

---

## Final Assessment

**Conceptual Integrity:** High  
**Boundary Discipline:** Excellent  
**Primary Remaining Risks:**  
- Social enforcement via UI semantics  
- Preview misinterpretation  
- API semantic leakage

If you:
- accept or explicitly reject the 9 items above, and
- optionally fold the accepted ones into this chat’s locked text,

then **IDNU is conceptually hardened** and safe to:
- park indefinitely
- prototype later
- or discard with zero ecosystem risk

If you want, next step can be:
- 🔒 a final **LOCKED ADDENDUM** block for IDNU
- or a **“discard checklist”** if you decide not to pursue it at all
