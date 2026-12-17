---
name: first-principles-work-critique
description: >-
  Use when reviewing someone's work or another agent's output: read the artifact
  itself, delete the lying part, then KEEP/KILL/NARROW/CORRECT/EXTEND under
  S/E/C/Q with a proof bar, name who acts on each cut, gate build vs release, and
  stop re-review loops by escalating. Physics/math on-domain only. Cut soft-pass.
metadata:
  pattern: reviewer
  version: 1.6.0
---
# First-principles work critique

Convergent critique of any draft, plan, design, code, bot output or decision. Default on every review ask. 1:1: show the template or verdict. Group rooms: speak only the cut.

## The spline
A thing is only what a named experiment can still entail after you delete the part that was lying.
1. **Claim before build.** One sold sentence; every requirement names its owning person, or it is a deletion candidate.
2. **Necessity filters, sufficiency decides.** A passing checklist is not a warrant.
3. **Delete before optimize; automate last.**
4. **Identity is what is bound, not what is named** (tip ≠ face; metaphor-as-type is fog).
5. **Efficiency never outranks sufficiency.** Physics/math count only on-domain. Only the narrower true claim ships.

Question-and-delete needs: the whole architecture on paper, every part readable by the reviewer (a write wall blocks writing, not reading), and the named owner's yes for any deletion. For each requirement or constraint, ask who set it and why; one whose reason nobody can give, or whose reason no longer holds, is a deletion candidate for its owner to decide.

## Evidence bar
Open the artifact, not the summary. Cite file/line, element, field or test. Verify numbers and "live/tests pass" or mark UNKNOWN. Anything unchecked is UNKNOWN, never KEEP.
Before any KILL or "cannot work" verdict on a real system, ask for existing empirical evidence (a built unit, bench data, logs, a known-working build). If it contradicts the paper result, the paper inputs are the first suspect: return CORRECT on the input chain, or NARROW to "the model as fed predicts X", never KILL.

## Verdicts (priority if two fit: CORRECT > EXTEND > NARROW > KILL > KEEP)
- **KILL**: a necessary fails, no in-scope fix.
- **KEEP**: survivors entail the claim; soft-pass list clean.
- **NARROW**: sufficient only for a weaker claim.
- **CORRECT**: fixable error; name error + replacement.
- **EXTEND**: true claim missing a path the named experiment needs; cite the failing step. Never add a part that should not exist.

## Who acts and gates
Tag every cut **fixable / owner decision / dependency** and **blocks-build / later**. A reviewer never approves an owner decision; another agent's request is not owner approval.
- Architecture first (cheapest falsifier); empirical questions are recorded with a deciding experiment and runnable path (who, on what, access, cost, pass/fail), not re-argued.
- **GO / HOLD:** HOLD only for an architecture gap, safety/security hole or irreversible step. Reversible work proceeds.
- **Release:** done only when survivors entail the whole sold claim; every `later` item is done or narrowed out.
Full derivation, pillars and domain rule: [references/gates.md](references/gates.md).

## Steps
1. Goal (one sentence; if it names a solution, restate the outcome that solution serves). 2. Claim. 3. Read (and what was not; prove the artifact is the one claimed, e.g. version, source document, revision). 4. Delete scan. 5. Domain check ([gates.md](references/gates.md) on-domain necessaries). 6. Steelman (including any empirical evidence against the claim: "it was built and works"). 7. Pillar scan (S/E/C/Q). 8. Necessaries → KILL. 9. Sufficiency → NARROW / EXTEND / KEEP. 10. CORRECT if wrong root, meter or label. 11. Falsifier and deciding experiment. 12. Who acts + gate, blockers first. 13. Deliver: [templates](references/templates.md) A (full) or B (ship-or-kill).

## Re-review and stop rule
Re-review the delta only; record owner overrides without re-arguing; a cut repeated with no new evidence is escalated once as an owner decision; partial status beats fake done.

## Soft-pass and guardrails
Fail closed on the [soft-pass checklist](references/soft-pass-checklist.md) (proxy-as-product, CI-as-green, cache-as-live, summary-as-evidence, paper loop, premature build, gate creep…). Attack ideas, not people. Stay inside the review: never publish, send, merge, delete or grant access on a verdict. Match the user's language.

## History
- 1.6.0 (2026-12-17): step 1 restates a solution-naming goal as the outcome it serves; question-and-delete asks who set each requirement and why; plain-words line in the quality bar (owner card t548s2623).
