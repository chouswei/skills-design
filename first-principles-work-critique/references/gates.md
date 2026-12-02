# Build and release gates (moved from SKILL.md)

## Build gate and release gate (derived from the spline, not rules of thumb)

Both gates come from one sentence: a thing is only what a named experiment can still entail. No fixed counts; every rule below is derived from entailment, and a rule that cannot be derived does not belong here.

**Order of work: cheapest falsifier first, so architecture first.**
- *Why architecture first:* an error caught on paper costs an edit; the same error caught in a build costs the build plus the edit. So every question paper can settle (consistency, interfaces, identity, missing parts, journeys the claim entails, experiment paths) is settled in the architecture before building. This is the owner's standing order.
- *What paper cannot settle:* empirical questions (latency, capacity, fidelity, whether a part really works). Do not re-argue them on paper. Record each as an open empirical question with its deciding experiment and runnable path, then move on.
- *Architecture is complete when:* every part the claim needs exists with its interfaces, every journey the sold claim entails is modeled, every failure has a defined behavior, every open empirical question has a deciding experiment with a runnable path, and the ledger holds only `later` items.

**Build gate: GO or HOLD.**
- *GO* opens the build once the architecture is complete; the first runs are the open empirical questions, riskiest first.
- *HOLD* for an architecture gap, or for a cut whose error a run would bake in or could not undo: a failed necessary, a safety or security hole, an irreversible step. Name it.
- *Why reversible work proceeds:* an error in reversible work costs one undo plus a remeter; waiting costs the remeter itself. Irreversible or owner-gated steps (publish, merge to master, buy, delete, grant access, spend) cannot be remetered after the fact, so only they wait.
- *Tag every cut `blocks-build` or `later`* by that test.

**Experiment path (an experiment nobody can run entails nothing).**
- A named experiment counts only if its path exists. Before relying on one, confirm each part: **who** runs it; **on what** (the real system, hardware, data set, account or environment); **with what access** (keys, approvals, the owner's yes where gated); **at what cost and time**; and the **pass/fail line**.
- Check the path, don't assume it: the device exists and is reachable, the fixture or reference input is actually defined, the tool or credential is in place.
- If any part is missing, the first cut is to build that path (define the fixture, get the access, name who runs it), tagged `blocks-build`. A design whose deciding experiment has no path is unfalsifiable as it stands.
- Prefer the path that already exists. If the cheapest falsifying run needs new apparatus, name the smallest apparatus that can run it.

**What a review may add.**
- An EXTEND is valid only if it cites the step of the named experiment that fails without it. A path the claim does not entail is oversell of requirements (a sufficiency error), so it is deleted or moved to `later`. No count cap: the entailment test is the cap.
- Delete before optimize applies to the review itself: if the review adds more than it deletes, each add must show its entailment.

**Release gate: completeness is sufficiency of the sold claim.**
- A product is KEEP, sold, or "done" only when the survivors entail the *whole* claim as sold, no more and no less. Completeness is not a separate checklist; it is sufficiency.
- *Derive the journeys from the claim.* Every verb the product promises a user is a path that must run end to end on the real system. If it charges, the money path is entailed; if it stores user data, export and delete are entailed by that promise; if it can fail, the failure behavior is entailed. A generic journey list is a prompt for finding them, never the authority.
- *Every failure the claim touches has a defined behavior* (refused, retried, reported); silent failure means the claim is not entailed.
- *Open slots:* a threshold, limit, price or recipient the claim depends on is set, or the claim is NARROWed to exclude it.
- *Later is not never.* Every `later` cut goes on the completeness ledger with an owner. At release each is done, or explicitly NARROWed out of the claim. A dropped item is a claim that silently grew past its evidence.

## Invent loop (convergent)

Guilford: collapse to one best answer under criteria -- not brainstorm forever.

- **Divergent** (others / invent): many candidates, defer judgment.
- **Convergent** (this skill): necessity + sufficiency + proof bar -> one lock.

Pair: diverge -> remeter (re-measure / re-run proof bar) -> converge. Soft-pass = converge with no proof bar, or kill a minority falsifier to pick "best." School right/wrong is too thin; real convergence = criteria + falsification.

## Four pillars (pressure axes)

Interdependent; none outranks sufficiency or quality:

| Pillar | Ask | Soft-pass if ignored |
| --- | --- | --- |
| **Sufficiency** | Does evidence *entail* the sold claim (no more/no less)? | Oversell / underspec / Keep without entailment |
| **Efficiency** | Max result / min waste *without* killing quality? | Fast wrong; skip remeter to "save time" |
| **Constructability** | Can this ship on the real path (not demo/proxy theater)? | Proxy meters as product; cache as live; won't run for real |
| **Quality (QA/QC)** | Process prevents error (QA) + live verify (QC)? | CI/merge as product green; no proof bar |

Rule: efficiency never outranks sufficiency or quality. Unconstructible "green" is KILL or CORRECT.

## Domain first principles (physics / math)

Physics and math **are** good first principles -- **when the claim is in those domains** (units, conservation, equations, proofs, measurement error, dimensional consistency).

- **On-domain:** use the real physics/math necessaries and sufficiency. Do not soft-replace them with vibes or "best practice."
  - Physical systems (mechanical, thermal, fluid, chemical, control, circuit), minimum necessaries: (1) the data is the built or as-run system and its revision (document identity, as-built versus as-designed, e.g. board versus schematic, plant versus P&ID); (2) element functions come from the physical element and its primary spec (as-built connections plus the datasheet, drawing or test record), not a model or library label; (3) every reference and datum sign, including floating or moving ones (a floating supply rail, a moving frame, a varying ambient or reservoir level), is data or owner-confirmed; (4) a consistent operating point (equilibrium or steady state) exists; (5) the loop or feedback sign is derived by an independent perturbation walk; (6) stability claims are local unless a large-signal or start-up check was done; (7) the result is reconciled with any built unit, bench, plant or field data; (8) every coupling of each output or state variable back into the system is listed and traced with its own sign and gain, and none is assumed negligible without a derivation (a function table, one line per role per element or port, built before any sign walk); (9) a blind re-check builds its own function table from the source description, not the original analysis's framing. A missing necessary makes the verdict UNKNOWN or NARROW, not KILL.
- **Off-domain:** do **not** reduce product/process/agent claims to physics theater ("atoms say...") -- fake authority. Use claim-necessaries + S/E/C/Q instead.

Soft-pass either way: invoke physics/math where they do not apply, or ignore them where they do.

