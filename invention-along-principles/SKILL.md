---
name: invention-along-principles
description: >-
  Use when defining, teaching, or running invention as experiment: delete the
  lying part, diverge candidates, remeter with a proof bar, converge
  KEEP/KILL/NARROW/CORRECT/EXTEND. Cheapest falsifier first: complete the
  architecture on paper, then run empirical questions; EXTEND only when an experiment step fails without
  it, release only when the whole sold claim is entailed; every experiment
  needs a runnable path. Identity
  is what is bound. Pair with first-principles-work-critique for the cut.
metadata:
  pattern: pipeline
  version: "1.2.1"
---

# Invention along principles

**Invention** = producing a new, working thing by **experiment under named principles**, not by brainstorm theater or vibes-as-ship.

Principles are the non-negotiable axes. Experiments are the only proof. Soft-pass is the enemy.

## One line

Diverge many candidates → remeter against a proof bar → converge one lock (KEEP / KILL / NARROW / CORRECT / EXTEND).

**Spline:** a thing is only what a named experiment can still entail after you delete the part that was lying. Delete that part before you optimize anything else. Identity is what is bound, not what is named. Speed is remeter rate.

Pair with [first-principles-work-critique](../first-principles-work-critique/SKILL.md) for the convergent cut. This skill owns the **invent loop**; that skill owns the **review verdict**.

## Lineage (web anchors)

Not one branded method — a family that shares **purpose ↔ principle ↔ decisive experiment**. Map onto our principles; do not replace them.

| Anchor | Core idea | Maps to |
| --- | --- | --- |
| [W. Brian Arthur — Logic of Invention](https://santafe.edu/research/results/working-papers/the-logic-of-invention) ([PDF](https://sites.santafe.edu/~wbarthur/Papers/InventionOffprint.pdf)) | Link a *purpose* to a *principle* (harnessable effect); recurse subproblems until real parts exist | Claim first · Constructability |
| [Lee Frank — Nature and Method of Invention](http://www.leefrank.net/PDFs/Nature%20and%20Method%20of%20Invention.pdf) | Full first-principles laws (not textbook shortcuts); one key yes/no experiment that can kill the approach | Proof bar · Soft-pass kill |
| [Edisonian approach](https://en.wikipedia.org/wiki/Edisonian_approach) | Systematic hunt-and-try when theory is missing; failures map what won't work; invent *systems*, not orphan parts; utility/sell is a filter | Remeter · Ship the survivor · One factor |
| [Riskiest Assumption Test (RAT)](https://www.koji.so/docs/riskiest-assumption-test-guide) | Cheapest experiment on the highest-importance / lowest-evidence belief before building | One factor · Proof bar before green |
| PoL / PoC probes (disposable, falsifiable, pass/fail before build) | One hypothesis, narrow scope, criteria locked before code; soft evidence ≠ hard pass | Soft-pass kill · Sufficiency |
| [Paul Graham — Six Principles for Making New Things](https://www.paulgraham.com/newthings.html) | Overlooked problem · informal delivery · crude v1 · iterate | Diverge cheap · Ship the survivor |

**Ours adds (product / agent sharpening):** KEEP / KILL / NARROW / CORRECT / EXTEND as the converge verbs; **identity honesty** (face ≠ tip, what is bound ≠ what is named); delete the lying part before optimizing; human gate on SSOT; soft-pass checklist that voids invent. Priority if two fit: CORRECT > EXTEND > NARROW > KILL > KEEP.

## What counts as invention

| Is invention | Is not |
| --- | --- |
| A candidate that can fail a named meter | A brainstorm with no falsifier |
| A prototype that ships a *weaker true claim* | Oversell of a demo as product |
| A CORRECT that names error + replacement | Renaming failure as "green" |
| A Narrow that shrinks claim to what evidence entails | Killing a minority falsifier to pick "best" |
| An EXTEND that names the missing path the experiment already requires, then remeters | Adding a part that should not exist, or shrinking the claim |
| Measured wall / fidelity / refuse behavior | CI merge, feature count, or tip-as-product |
| Deleting a part that should not exist, then remetering | Polishing a seed, label, or metaphor-as-type |

## Principles (non-negotiable)

1. **Claim first.** State the sold claim in one sentence before the build. Invention without a claim cannot remeter. Each requirement names the person who owns it; an ownerless requirement is a deletion candidate.
2. **Delete before optimize.** Name the part that should not exist. Before deleting, state the smallest version that would still meet the goal; every part beyond it must name the checked belief or real limit that requires it, and a part with none is a deletion candidate. Do not improve, seed, or special-case it. A metaphor may teach; once it is a type, it is fog. Automate last: order is question the requirement, delete, simplify, speed up, then automate.
3. **Proof bar before green.** Name meters (what, how, pass/fail) *before* running. No bar → no KEEP.
4. **A path to run it.** A meter counts only if someone can actually run it: who, on what real system or apparatus, with what access, at what cost and time. Check the path exists; if a part is missing, building that path is the next step. An experiment with no path entails nothing.
5. **Sufficiency over story.** Evidence must *entail* the claim (no more, no less). Efficiency never outranks sufficiency or quality. Speed is remeter rate, not story rate.
6. **Constructability.** The path must run for real (live desk, real face, real refuse) — not proxy, cache-as-live, or tip sold as product.
7. **Soft-pass kill.** Forbidden: redefine pass after seeing data; drop the falsifier; score from coaching not fields; sell scaffold/CI as product gold.
8. **Identity honesty.** What you invent *is* what you bind. Wrong identity → CORRECT or KILL, not rebrand.
9. **Human gate where SSOT lives.** Agents propose; humans save/apply when the principle says so. Invention does not sneak-write the source of truth.
10. **One factor when possible.** Change one variable per remeter so the meter attributes cause. Prefer RAT: riskiest unsupported assumption first.
11. **Cheapest falsifier first: architecture, then build.** An error caught on paper costs an edit; caught in a build it costs the build too. So complete the architecture first: settle on paper every question paper can settle. Paper cannot entail reality, so record each empirical question with its deciding experiment and runnable path instead of re-arguing it. GO opens when the architecture is complete, and the first runs are those empirical questions, riskiest first. Reversible work does not wait for review.
12. **Entailed EXTEND, complete release.** An EXTEND must cite the experiment step that fails without it; anything else goes to the completeness ledger or is deleted. Completeness is sufficiency of the sold claim: every path the claim promises (derived from its verbs, not a generic list) runs end to end, every failure it touches has a defined behavior, no claim-bearing slot is open, and every ledger item is done or explicitly NARROWed out.
13. **Ship the survivor.** KEEP ships the narrowed true claim. KILL stops spend. NARROW updates the sell pack. CORRECT replaces the wrong artifact and remeters. EXTEND names the missing path the experiment already requires, then remeters — do not add a part that should not exist, and do not shrink the claim.

**Prerequisites for question-and-delete.** (a) The system is complete: the whole architecture is on paper, so the reviewer can see what each part serves and what a cut would break; on a partial system, finish the architecture first and cut nothing. (b) The reviewer can review all of it: if any part is out of reach (not shown, or another lane the reviewer cannot read), cuts touching it wait; a write wall between lanes blocks writing only, not reading, so walled parts can still be read for review. (c) Authority: questioning a requirement means asking its named owner; a cut is a recommendation until that owner accepts it; owner locks can be questioned, never deleted by the reviewer; deletion is irreversible, so it waits for the owner's yes.

## Frame before candidates

Skip this for small, reversible, low-stakes work: reuse a known approach and say so. Run it when the usual answers are stuck, the stakes are high, the step is hard to undo, or a requirement is kept because that is how it is done.

1. **Goal.** One sentence saying what must be true at the end, naming no solution, tool or mechanism. Restate a request that names a solution as the outcome it is meant to reach.
2. **Beliefs.** List every belief the current plan rests on, one per line, marked checked or unchecked. Checked means verified against the artifact, data or a run; "everyone does it" or "it has always been so" is unchecked.
3. **Limits.** For each constraint, name who set it and why. If nobody can say, or the reason no longer holds, it is inherited: question it with its owner. A limit set by physics, law or the owner's lock stays.
4. **Candidates.** Build the 2–N candidates of loop step 4 from the checked beliefs and real limits first. Look at how others solve it only after that, and note which unchecked assumption each borrowed answer carries. When two measured pulls conflict, optionally add a candidate that meets both through a mechanism (phasing, scoping, guardrails or a seam), not an average.

## Invent loop (operational)

```
0. Frame before candidates (above)
1. Name claim + non-claims, from the goal
2. Delete the part that should not exist
3. Name proof bar (meters + pass/fail) and the path to run it (who, on what, access, cost); if the path is missing, build it first
4. Diverge 2–N candidates (cheap prototypes / apparatus)
5. Remeter each on the same bar
6. Converge: KEEP | KILL | NARROW | CORRECT | EXTEND
7. If CORRECT, NARROW, or EXTEND → update claim / name the path → remeter
8. Only KEEP may be sold / folded into product locks
```

Building is not selling: GO lets the experiment be built and run before KEEP. Completeness gates the release, not the first build. Architecture comes first: paper-settleable questions close on paper. Empirical claims in steps 5–7 need a real run once the architecture is complete; until then they are recorded with experiment and path, not re-argued.

Arthur-shaped check: is the claim a *purpose* linked to a *principle*, and does each remeter resolve a real subproblem toward constructable parts?

RAT-shaped check: is this the riskiest unsupported assumption, tested as cheaply as possible? For that assumption, answer: how do we know it, where did it come from, who benefits if it is believed, what observation would prove it wrong, and what would be done if it were false.

## Soft-pass checklist (void invent if any)

- [ ] Pass redefined after numbers landed
- [ ] Proxy / Fake / tip used as product meter
- [ ] STALE / refuse / silent-drop ignored
- [ ] Different desk or different Qs than the locked bar
- [ ] Feature count or merge treated as fidelity
- [ ] Invent bot answered a human-only gate
- [ ] Coaching text scored instead of meter fields
- [ ] Soft evidence (demo polish, CI, compliments) sold as hard pass
- [ ] Metaphor promoted to a product type
- [ ] Work optimized a part that should have been deleted
- [ ] Empirical question re-argued on paper instead of recorded with its experiment and path
- [ ] Build started while a paper-settleable architecture gap remains
- [ ] Experiment named with no runnable path (no one, no apparatus, no fixture, no access)
- [ ] EXTEND with no failing experiment step, or `later` items held as blockers
- [ ] Fixed count or generic checklist used as authority instead of entailment
- [ ] Product sold or called done with an unrun journey or open ledger items

## Output shape (invent cut)

One short card:

- **Claim** (one sentence)
- **Deleted** (part that should not exist)
- **Bar** (meters)
- **Path** (who runs it, on what, with what access, cost and time; or the missing part to build first)
- **Survivors** (what remetered)
- **Verdict** KEEP | KILL | NARROW | CORRECT | EXTEND
- **Build status** GO | HOLD (name the blocking cut)
- **Later** (non-blocking cuts, landed while building)
- **Next invent** (one factor; if EXTEND, name the missing path then remeter; architecture gaps first, then real runs) or **stop**

## When not

- Pure brainstorm with no intent to remeter → diverge only; do not call it invention
- On-domain physics/math proofs → use real domain necessaries; do not invent product fields from analogy symbols
- Convergent review of someone else's already-claimed green → use first-principles-work-critique alone

## History
- 1.2.0 (2026-12-17): added "Frame before candidates" (solution-free goal, checked or unchecked beliefs, inherited limits, candidates from checked beliefs first), the smallest-version check in principle 2, and five questions on the riskiest assumption (owner card t548s2623).
- 1.2.1 (2026-12-17): framing step 4 adds an optional both/and candidate when two measured pulls conflict (owner card t548s2629).
