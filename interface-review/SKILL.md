---
name: interface-review
description: >-
  Use only when the user asks to review a branch, pull request or uncommitted
  change for interface problems it introduced or regressed (accessibility,
  layout, copy, type, color, UI, motion). Read-only; ends Block or Approve.
metadata:
  pattern: reviewer
  version: "1.0.0"
---
# Interface review

Review a change, not a screen. Resolve the scope, expand changed files to the surfaces they render in, read both sides of the diff, and classify every finding by whether the change caused it.

Not for designing new UI (use [frontend-design](../frontend-design/SKILL.md)), a whole-app platform audit with no diff (use [platform-design-rules](../platform-design-rules/SKILL.md)), correctness/tests/security of your own PR (use [pr-self-review](../pr-self-review/SKILL.md)), or a Fukasawa-lens critique (use [fukasawa-design-critique](../fukasawa-design-critique/SKILL.md)). Name a code-correctness concern once, point to the general code review, and drop it.

Attribution: adapted from `interface-review` and `better-interface` by Jakub Krehel, https://github.com/jakubkrehel/skills (MIT, commit 8d4b209, 2026-11-18). Condensed; severity and verdict folded in from `better-interface`.

## Evidence, not taste

- The author asks "did I make this worse?". Report what the change caused. Three pre-existing findings is a courtesy; thirty is a different review.
- A density, radius or voice you merely dislike is not a finding. A project's documented convention settles taste, never an escalation trigger.
- Read the whole diff before forming an opinion.
- Cite `path:line` against the head ref and show the current code. A visual claim you did not render is **Not verified**, never a finding.

## 1. Resolve the scope

Targets: `working`, `staged`, `branch`, `pr <n>`, a `<ref>`, or a range as written. With no target, stop at the first match:

1. `HEAD` is ahead of the merge base with the default branch: review that range **plus** uncommitted changes; report both counts.
2. The tree is dirty: review uncommitted changes.
3. Neither: no change. Do **not** fall back to the last commit. State branch, commits ahead, last commit SHA and subject, any open PR, then offer: the open PR, the last commit, a named target, or a whole-repo audit (a different review). Wait.

Record the base commit as `$BASE`. Exclude lockfiles, snapshots, generated output, vendored code and binaries, and name them. Details, PR handling and traps: [references/scope-and-signals.md](references/scope-and-signals.md).

## 2. Expand to surfaces

A changed file is evidence; the surfaces it renders in are the subject. Expand one hop to direct importers. Go a second hop only for tokens, theme values and shared primitives. Review at most five consumers; order entry routes first, then importer count, then proximity. State how many you skipped.

## 3. Read the removed lines

Regressions hide in the `-` side. Check removed accessibility, focus, motion-preference, direction, typography and copy signals against the table in the reference. A removal is a regression only if nothing in the change replaces it (check the equivalent replacements first).

## 4. Hold the change to its intent

Read the PR title/body, linked issue and commit messages. Look for what is missing:

- A new variant or theme that skips some of hover, focus, active, disabled, loading, selected.
- A new user-facing string missing from the translation catalogue.
- A new component with no empty, loading, error, disabled or narrow-width state.
- A control added to one surface but not its siblings.

Do not report scope creep.

## 5. Review each domain, in order

Accessibility, layout, writing, typography, color, UI polish, motion. Use [platform-design-rules](../platform-design-rules/SKILL.md) (`references/wcag-22.md` for web) as the rule source. If you have no rule source for a domain, mark it `Not reviewed` and say why; do not invent rules.

## 6. Classify and rank

Status, by cause not location:

- `Introduced`: the change created it.
- `Regression`: the change weakened something that was correct.
- `Pre-existing`: present before and not made worse. A consumer broken by a changed token is `Introduced`, even if the file is untouched.

Check line origin with `git blame -L <n>,<n> "$BASE"..<head> -- <file>` (`^` = unchanged since base).

Severity:

- `HIGH`: blocks a task, misleads, hides content or controls, risks data loss, or repeats systemically.
- `MEDIUM`: meaningfully harms comprehension, efficiency, adaptability or consistency.
- `LOW`: isolated polish.

Escalation triggers are `HIGH` on sight and exempt from the cap: control with no accessible name; keyboard-reachable control with no visible focus; pointer-only path; motion ignoring reduced-motion; content clipped or unreachable at 320px or 200% zoom; failing text contrast; meaning by color alone; destructive action with no confirm, undo or distinct look; truncation with no way to the full value; content behind an uncued scroll edge or disclosure; error with no recovery path; semantic color used against its meaning; state change shown only by motion.

Propose the cheapest fix that works: delete, use the platform, reuse a project token, correct the value, then add. One root cause is one row with every location. At most 15 rows; never pad.

## Never mutate the working tree

Read-only. `git fetch` (writes only `.git`) is fine. Never `git checkout`, `git switch`, `git stash` or `gh pr checkout`; read PR files with `git show <ref>:path`. Render only if a cheap preview exists or the user asks; for a non-local target use a temporary `git worktree` and remove it after.

## Report

1. Scope block: target, base ref+SHA, head ref+SHA, commits / uncommitted files, files in scope, excluded, surfaces expanded and skipped.
2. Coverage: each domain with evidence inspected and `Clear`, a count, or `Not reviewed: <why>`.
3. Findings table: `Severity | Domain | Status | Location | Before | After | Why`, ranked by severity then reach. With no `Introduced` or `Regression` rows, write "No actionable interface findings in this change."
4. Pre-existing: at most three, plus how many more.
5. Verification: each check, exact command or steps, result; list Not verified separately.
6. Verdict: `Block` if any `HIGH` Introduced/Regression remains, else `Approve`. Name every `Not reviewed` domain in the verdict. Never `Approve` an empty scope.
