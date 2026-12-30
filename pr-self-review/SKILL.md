---
name: pr-self-review
description: >-
  Use when the owning bot or its Claude Code run reviews its own PR before it is
  merged: state the claim first, read the artifact, run instead of trust,
  prove the tests bite, match model to code, then give PASS/NARROW/BLOCK with
  per-item KEEP/KILL/NARROW/CORRECT/EXTEND and BLOCKING/LATER tags.
metadata:
  pattern: reviewer
  version: 1.0.10
---
# PR self-review (v1.0.10)

## When
You own the PR and you review it yourself. No other bot reviews it. Merging follows **Merging** below.
In-run concertmaster (and other in-run reviewer) roles use this method as the owning bot's own check.
When a hand-off run does the review (claude-code-handoff-timing, step 7), it follows these steps inside the run as a fresh review pass and saves the report as REVIEW.md next to RESULT.md; RESULT's review line gives the verdict and the must-fix count. The bot then checks by report: it matches the head sha and CI and lists the not-run checks. It runs these steps itself only when RESULT is missing, contradicts CI, or the change is architecture, interface or requirement.

Verdict words and the proof bar come from `first-principles-work-critique`. For a PR vs the repo's SysML source of truth, run the PR review section of `ssot-lock-gap-review` as the default SysML check on your own PR; for other code vs a locked model, classify with the same skill. Do not repeat them here; use them.

## Steps
1. **State the claim first.** List every behaviour the PR adds, changes or widens. Diff it against the default branch.
   - Each behaviour must be in the model or requirements before code lands (claim before build): either in THIS PR, or already Saved on the SysMLEdge desk and exported in its own model-export PR (cited by desk rev and requirement ids).
   - Check the ask and each claimed behaviour against the product's design principles, held as id'd elements on its desk model; cite the relevant principle ids in the claim list (link only; weighing trade-offs is separate).
   - Gaps that existed before the PR may be tagged LATER.
   - Treat a widening as suspect (for example an update with no WHERE). Refuse or narrow it unless a requirement asks for it.
   - A state that reload or migration can lose (for example an old file without a new field) is a claim too. State what happens, or test it.
2. **Read the artifact itself.** Cite file:line. Use no invented numbers. A number goes in only if a run printed it.
3. **Run, don't trust.**
   - Run the model validator on the default branch and on head. Compare error counts per file. Fail if any file gets worse.
   - Run the focused tests.
   - **Scoped box CI.** Scope box CI by what the PR changes. If `git diff --name-only <base>...<head>` lists only `sysml-models/` (the stamp is `sysml-models/.desk-rev`), the PR is a model-only export: run just the model and SysML checks (tests that read `sysml-models/`, `test_sysml_*`, SSOT-to-code tests and the like). If it lists any other path, the PR changes code (a mixed PR counts as a code PR): run every `.github/workflows` job as written.
   - Reproduce every claimed bug and every edge (for example NOT, OR, AND with unknown or non-finite values).
   - For a parser, protocol, serializer, state machine or other code with invariants, also run property-based tests or a fuzz target (property-tests-and-fuzzing), and report their result or 'not run'.
   - If no validator or test can run, write 'not run' plus the reason in the report. Never count a check that didn't run as passed. Never quote a perf or timing number the run didn't print.
   - **Repo verification skill.** If the repo has a verification skill (how to start it, drive its real flow and read the result), the run follows it for the end-to-end check and records the printed result in RESULT as one short line (RESULT.md is capped at 20 lines). If it has none and the change touches a user-facing flow, say so under not run. The verification skill stops any process it started and cleans up its temp files before it exits. A repo's keeper writes that verification skill as a repo skill via a PR.
4. **Prove the tests bite.** Revert the fix, confirm the new tests fail, and report the count.
5. **Model matches code.** Line references are current. Every refusal code and protected key is listed. Each verification names its tests by `::name`.
6. **Verdict.** PASS, NARROW or BLOCK for the PR, plus KEEP/KILL/NARROW/CORRECT/EXTEND per item.
   - Tag every item BLOCKING or LATER.
   - Carry LATER items forward in the PR body. Never drop one.
7. **Re-review covers the original finding, the delta and the affected dependencies.** Reuse passing evidence whose own relevant inputs, claims and dependencies are unchanged, citing its provenance; do not require an unchanged global head. Independent findings get an independent recheck; there is no blanket re-review.
8. **Ship only the narrower true claim.** Then merge as **Merging** says.

## Merging
Only the owning bot merges, by squash. A Claude Code run never merges.
The owning bot may squash-merge without an owner card only when all four gates hold:
1. CI is green, or the repo has no checks.
2. The author bot's own self-review passed (this skill).
3. The private-detail scrub found 0 hits.
4. The head is unchanged since those checks. Merge with `--match-head-commit`.

And the PR is one of these kinds:
1. It carries out a change the owner already approved in their own words, on a card or in chat that the merging bot has verified in the transcript. The diff stays inside that scope. Cite the approval id in the merge body.
2. It is mechanical with no behaviour change: typos, links, formatting, version-pin or digest refreshes, moving history into `references/`.
3. It is a model-only desk export PR, touching only `sysml-models/` and `.desk-rev`, after a desk Save the owner approved.

These always need an owner card, even when a kind above matches:
- a new, retired or deleted skill or repo;
- anything touching CI workflows, permissions, secrets or settings;
- architecture, interface or requirement changes;
- product code;
- first publication on any public surface;
- anything where the scope is unclear.

Otherwise, ask the owner with an option card and merge only on the owner's yes.

The merge body names the kind (`auto-merge kind 1`, `2` or `3`), the approval id when there is one, the head sha, and `Private-detail scrub: 0 hits`.

Merging is not releasing: tags, releases and deploys still need the owner's ask (merge-is-not-release).

## Report template
```
PR: <repo>#<n>  head <sha>  vs <default branch> <sha>
Verdict: PASS | NARROW | BLOCK

Claims (behaviour -> requirement/desk rev + principle ids):
1. <behaviour> -> <file:line or desk rev + req ids; principle ids> | widening? <yes/no, why>

Validator (errors per file, default -> head):
- <file>: <n> -> <n>

Tests: <command> -> <passed>/<total> (printed)
Bite check: fix reverted -> <n> new tests fail
Edges reproduced: <NOT / OR / AND unknown / non-finite ...> -> <result>
Model vs code: line refs current <y/n>; refusal codes + protected keys listed <y/n>; tests named by ::name <y/n>

Items:
- <item> | KEEP/KILL/NARROW/CORRECT/EXTEND | BLOCKING/LATER | <file:line> | <action>

LATER carried to PR body: <list, none dropped>
Shipped claim: <the narrower true claim>
Owner question (only if needed): none | <question> — requirements: <ids>; checks: <VER ids + printed result>; needs owner because: <new requirement | conflict | irreversible step> (if an existing requirement and check settle it, decide and report instead of asking)
Merge: <auto-merge kind 1|2|3 | owner card>
```

## History
- 1.0.10 (2026-12-30): adds **Merging**, the auto-merge policy: the owning bot may squash-merge without an owner card only when CI is green (or there are no checks), its self-review passed, the scrub found 0 hits and the head is unchanged, and the PR is kind 1 (a change the owner already approved), kind 2 (mechanical, no behaviour change) or kind 3 (model-only desk export after an approved Save); the listed cases always need an owner card (owner card t607s2902).
- 1.0.4 (2026-12-11): when a hand-off run does the review it saves REVIEW.md and the bot checks by report; the bot repeats the steps only when RESULT is missing, contradicts CI, or the change is architecture, interface or requirement (owner card t521s2391, report grokbot-token-audit-20261211 F3).
- 1.0.5 (2026-12-17): step 3 follows the repo's verification skill for the end-to-end check when there is one, records its result as one short line in RESULT.md, and asks it to stop what it started and clean temp files (owner card t546s2600).
- 1.0.6: step 3 scopes box CI by what the PR changes: a model-only export PR (only `sysml-models/` and `.desk-rev`) runs just the model and SysML checks; any PR that changes code, mixed PRs included, runs every workflow job as written (owner rule 2026-12-22).
- 1.0.8: step 3 adds property-based tests or a fuzz target for parsers, protocols, serializers, state machines and other code with invariants, pointing to property-tests-and-fuzzing (owner card t587s2790).
- 1.0.7: step 3 names the stamp path `sysml-models/.desk-rev`.
- 1.0.9 (2026-12-29): step 1 accepts a behaviour already Saved on the SysMLEdge desk and exported in its own PR (cited by desk rev and requirement ids), and links each ask/claim to the product's design principle ids on its desk model; report template adds requirement/check/reason grounding for any owner question.
