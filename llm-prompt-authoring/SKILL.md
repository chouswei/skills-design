---
name: llm-prompt-authoring
description: >-
  Use this when writing or reviewing prompts, task cards, or system instructions
  meant for another model to execute -- pairs with prompt-writing-discipline for
  the prose bar.
metadata:
  pattern: pipeline
  version: "1.5.2"
---
# LLM prompt authoring

## When
Authoring or reviewing a prompt, task card, subagent brief, or system instruction that another model will run (for example a Claude model). Not for human-only articles (use [formal-human-prose-edit](../formal-human-prose-edit/SKILL.md)).

## Pairing
Apply cursor-user-skills pack: `prompt-writing-discipline` (under `~/.cursor/skills/prompt-writing-discipline` or `~/.claude/skills/prompt-writing-discipline`) to every line: accurate, precise, low noise, consistent, coherent; clear English names; expand house labels once; positive framing; ASCII for LLM-consumed text.

Test for the whole prompt: a capable colleague with no background could execute it without asking questions.

## Prompt shape (default)
Write sections in this order; omit empty ones rather than padding.

1. **Role** -- one line: who the model is for this task (set it in the system prompt when one exists).
2. **Goal** -- the outcome, requested behavior and deliverable, not the method. State whether to act (implement, edit) or only advise (research, recommend); a vague "can you suggest" yields suggestions only. Before starting, restate the goal in your own words, plus the smallest change that meets it.
3. **Context** -- only facts the model cannot look up; cite sources when claims matter. Give the reason behind each non-obvious constraint so the model can generalize from it.
4. **Constraints** -- hard MUST / MUST NOT; keep short, each with its reason. Bound autonomy by reversibility: local reversible work may proceed; destructive, shared or external actions need approval; never bypass safety checks or discard work the model did not make. Keep scope tight: no unrelated changes, extra files or abstractions.
5. **Inputs** -- paths, IDs, quotes, schemas; use fenced blocks for data.
   - Separate instructions, context, examples and variable inputs with consistent, descriptive XML-style tags (`<documents>`, `<example>`, `<input>`); nest tags when content nests.
   - Long inputs (roughly 20k+ tokens): put documents first, each tagged with source and content, and the question, instructions and output spec last. Ask the model to quote the relevant passages first, then answer from them.
6. **Procedure** -- numbered steps when order or completeness matters (system instructions and harness prompts); otherwise a checklist or general guidance on the problem, not a scripted chain of thought. A brief for another model does not script the steps: give the goal, guardrails, done-when and the check, and let the model choose the method (see Delegation briefs). Calibrate to measured need: emphatic or aggressive wording ("ALWAYS", "CRITICAL") can cause overtriggering, overthinking and excess verification, so add it only after a test shows the miss.
   - Tools: say when to use each and when not to. Independent calls run in parallel, dependent calls in sequence; never use placeholders or guessed parameters. After each tool result, judge its quality before the next action.
   - Delegation: do simple or sequential work directly; split out only independent workstreams or work that needs isolated context. Chain prompts only when intermediate output needs inspection or the pipeline must be enforced.
   - Research or code claims: read the relevant files or sources first, make no claims about unopened code, verify sources, and report uncertainty and evidence gaps instead of inventing.
7. **Output** -- exact format (markdown sections, JSON keys, PR body fields), stated positively ("write prose paragraphs", not "no lists"); the prompt's own style tends to be mirrored. State expected verbosity and whether to skip preamble or give progress summaries. Where the platform supports it, prefer an enforced schema or structured output over prefilling the reply; do not assume every platform has it.
8. **Done when** -- checkable acceptance criteria (tests, commands, observable states). Do not edit tests to make them pass. Verification is proportional to risk, not an exhaustive loop on every task.
9. **Non-binding hints** -- label hypotheses as optional; invite discard.

Examples: when format, tone or edge-case handling is hard to describe, add a few (about 3-5) relevant, varied examples that include edge cases, each in its own tag; skip them for trivial tasks. Say they illustrate a pattern, not a template to copy.

Long-running work: tell the model to make incremental progress and to keep durable state in files it can reread: structured status (task and test pass/fail), free-form progress notes with next steps, and checkpoints or version control where available. Give explicit resume instructions (what to read first, how to confirm the current state) and describe the real harness behavior (context compaction, persistence); never imply unlimited context or invent storage.

## Delegation briefs (helpers, orchestral parts)
A helper or performer brief is self-contained and sized to the real goal, not a smaller stand-in. It gives:
- the bigger goal;
- guardrails (allowed paths and tools, owner gates, stop conditions);
- a clear definition of done that asks for the outcome: the job done, checked and reported back, not a draft (a done job still ends in a PR or proposal, merged per the Merging section of pr-self-review);
- a way to check the work (the test, command or evidence to return);
- context pointers (plain paths, never @) and where to return results.
- when the work uses remote commands, run them in a non-login shell (never `bash -l` or `bash -lc`) and wrap each ssh/scp or other remote call in a timeout (for example `timeout 120 ssh ...`) so a hang fails fast and reports;

Pass only the skills it needs. Do not script the steps; the model investigates and chooses the method. Do not undersize the task: if the check can catch a miss, give the model the whole goal rather than a scripted slice. A helper that inherits the author's context (fork) is not an independent review. Briefs keep the owner gates: no push without go; merge per the Merging section of pr-self-review. When the result comes back, the owning bot runs its own review skill (for example pr-self-review or first-principles-work-critique) before its single result message to the owner; no outside review.

### Headless brief checklist (a run that cannot ask questions)
A non-interactive run cannot stop to ask, so the brief answers in advance. Include:
- Repo, worktree path, branch and base commit; where the pull request goes.
- Task board: use one or not; if yes, which session and rows.
- What to do instead of asking: a default for each open choice; when genuinely blocked, write a short blocker note naming the question, then stop.
- Done-when: the check that proves the job is done (test command, expected result) and what to report.
- Report-to: the file or row where the result goes, and the one-line final message.
- Push early: commit and push a work-in-progress branch about every 30 turns or every 20 minutes, whichever comes first, never to the default branch (merge per the Merging section of pr-self-review); write a result note at the end (what changed, what was checked, what is left, last commit). A hung or killed run then loses at most one slice.

Tiny edits: if you already know the exact text of a few small edits, do not write that text into a brief for another model to type back. The brief and the wait cost more than the edit. Make the edit yourself, or give the goal and the check and let the run find the text.

## Skill audit
Measure skill cost with `/skill-doctor` (Claude Code 2.1.252+) only from a launch that starts no services and runs no hooks; until then use SKILL.md bytes/4 as a proxy and say so. Separate listing cost (description) from invocation cost (body). Never auto-disable or delete skills from the audit. Check frontmatter parses as YAML.

## Anti-patterns
- Prescribing line-by-line edits when the model should investigate.
- Dictating the exact text of a few tiny edits to another model (the brief costs more than the edit).
- A headless brief that leaves repo, branch, board use, what to do instead of asking, done-when, report-to or push-early unstated.
- Scripting the steps in a brief, or undersizing it to a slice instead of the real goal plus a check.
- Vague success ("make it better", "fix issues").
- Mixing human marketing tone into LLM instructions.
- Opaque tier codes without a gloss.
- Asking for invented facts or citations, or answers about files the model has not read.
- Bare rules with no reason; ALL-CAPS escalation as a default.
- Demanding disclosure of hidden reasoning or naming API settings the prompt cannot control.
- Mandatory delegation, chaining or verification passes for simple tasks.
- Telling a model to "suggest" when action is wanted, or to act when only advice is wanted.

## Review checklist
- [ ] Goal is one clear outcome, and act vs advise is explicit
- [ ] The goal is restated in your own words, with the smallest change that meets it
- [ ] A brief states the bigger goal, guardrails, a testable done-when and a way to check the work, and does not script the steps or undersize the task
- [ ] A headless brief answers the checklist above (repo and branch, board yes or no, what to do instead of asking, done-when, report-to, push early)
- [ ] Constraints are enforceable and carry reasons; action limits match reversibility
- [ ] Output shape is unambiguous and stated positively
- [ ] Done-when is testable without the author's taste
- [ ] Long inputs sit above the query; data, examples and instructions are tagged apart
- [ ] Tool use, parallel vs sequential order and delegation are stated, not left to guess
- [ ] Long tasks name their state files and resume steps
- [ ] Prose passes prompt-writing-discipline
- [ ] No assistant-specific channel/repo/person hardcoding unless this prompt is a one-off routine (skills stay generic)

## Emit
Return the prompt ready to paste, plus a 2--5 line rationale of choices (tone, section cuts, risk).

Sources: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices

## History
- 1.5.2 (2026-12-30): the three "the owner merges" lines now point to the Merging section of pr-self-review (owner card t607s2902).
- 1.5.1: Goal: before starting, restate the goal in your own words, plus the smallest change that meets it; checklist line added (owner card t587s2790).
