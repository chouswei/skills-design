# Soft-pass checklist and proof bar (moved from SKILL.md)

## Soft-pass checklist (fail closed)

- Requirement with no named owner (team, habit, or best practice as authority) (why: no one can confirm or retire it, so it survives forever unexamined)
- Automating or speeding up a step that was never put through delete and simplify (why: you make an unneeded step faster and harder to remove)

Each row fails sufficiency for the sold claim. Do not add rows without a one-line why.

- Proxy-as-product -- lab/tip/projection meters sold as the real product face (why: the proxy can pass while the real product fails)
- Fake/CI/scaffold claimed as live (why: a stub proves only that the stub runs)
- Tiny fixture sold as full product pass (why: scale, data and edge cases that break the real case are never exercised)
- Inventing structure to hit a target count (why: the count is met while the parts carry no real function)
- Provisional sold before meters (why: an unmeasured result gets built on as if verified)
- Swap underlying store instead of proving fidelity (why: the swap hides whether the original ever worked)
- Merge/SHA/CI sold as product green (why: a merged change can still fail in the running product)
- Cache/restore sold as a live remeter (why: stale results mask a current failure)
- Shrink scope/filter to pass a cold test (why: the test passes by excluding the cases that fail)
- Converge with no proof bar / kill minority falsifier to pick "best" (why: the one view that could have caught the error is discarded)
- Efficiency theater -- ship fast while sufficiency or constructability fails (why: speed delivers something that does not do the job)
- Physics costume -- invoke physics/math off-domain as authority, or ignore them on-domain (why: borrowed authority decides nothing, and ignored laws still apply)
- Metaphor-as-type -- a teaching picture (broker, topic, atom) named as the product type (why: design follows the picture instead of the actual behavior)
- Name-as-identity -- the label differs from what is actually bound, and the work treats the label as the thing (also: a library pin label taken as the physical terminal; a document title or activation message taken as proof of which document was read) (why: the work then verifies the label, not the thing)
- Paper-over-bench -- a paper or model verdict that a built, working unit "cannot work", with no input re-verification (why: the bench is the deciding experiment and it has already run)
- Lumped-path -- a coupling of an output or state variable folded into another term (error term, reference, source) or called negligible without its own traced sign and gain; or a re-check that reuses the original function table (why: an untraced path can flip the loop sign)
- Local-as-global -- a linearized or single-operating-point result stated as a global property ("never stable") (why: a linearization entails only its neighbourhood)
- Optimize-the-lie -- improving, seeding, or special-casing a part that should not exist (why: effort entrenches a part that should be deleted)
- Summary-as-evidence -- verdict given from the sender's description without opening the artifact (why: the description is a claim, not the work)
- Designed-around fixable fact -- a broken prerequisite (exposed port, disabled limit) treated as fixed and worked around instead of fixed (why: the workaround guards with the thing under attack)
- Paper loop -- an empirical question re-argued on paper instead of recorded with its experiment and path (why: paper cannot entail reality)
- Premature build -- building while a paper-settleable gap remains in the architecture (why: the build costs more than the edit)
- Unrunnable experiment -- a deciding experiment named with no one, no apparatus, no fixture, or no access to run it (why: an experiment that cannot run entails nothing)
- Rule-of-thumb gate -- a fixed count or generic checklist used as the authority instead of entailment from the claim (why: best-practice-as-authority)
- Partial-as-complete -- KEEP or "done" on a product whose sold claim has an unrun path, a silent failure, or open ledger items (why: completeness is sufficiency)
- Gate creep -- `later` items treated as blockers, or reversible work held for review (why: the reviewer becomes the bottleneck)
- Open-slot gate -- a gate, alert or check whose deciding value or recipient is still open, sold as working (why: an unset threshold decides nothing)

## Quality bar

- Name a change or decision, not a vibe.
- Say each cut in plain words; a term you cannot explain plainly marks a part not yet understood, so open it before judging it.
- Concrete alternatives > "consider..."
- CORRECT = error + replacement, not "fix it."
- EXTEND = name the missing path the experiment already requires, not a new product.
- Thin evidence -> UNKNOWN; do not invent metrics.
- Tight work: say what holds; stop.
- Do not collapse CORRECT into KILL, or EXTEND into a new part; keep Guilford framing.

## Skill proof bar

Dry-run on cache-as-live green, proxy-as-product, or metaphor-as-type must emit CORRECT or NARROW with error->replacement, not soft KEEP. A true claim with an unnamed required path must emit EXTEND, not a soft KEEP and not a new part. A review request that arrives with only a summary and no readable artifact must emit a partial verdict with "Not checked", not KEEP. A review of an unbuilt design must first close paper-settleable architecture gaps, record each empirical question with its deciding experiment and path, and emit GO only when the architecture is complete; every EXTEND must cite the failing experiment step; every cut is tagged blocks-build or later. A deciding experiment with no runnable path must emit "build the path" as a blocks-build cut.

