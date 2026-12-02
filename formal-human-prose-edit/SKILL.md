---
name: formal-human-prose-edit
description: >-
  Use this when editing or writing prose for human readers that must land
  formal, precise, and tight -- articles, memos, CV bullets, summaries -- not
  marketing fluff or LLM-consumed skill/rule text.
metadata:
  pattern: pipeline
  version: "1.0"
---
# Formal human prose edit

## When
Human-facing drafts that need formal, precise tone: articles, memos, CV sections, professional summaries. Skip for LLM-consumed skills/rules (use cursor-user-skills pack: `prompt-writing-discipline` under `~/.cursor/skills`) and for casual chat.

## Bar
- Tight sentences; exact wording; no casual drift.
- Clarity and flow over ornament.
- Prefer one claim per sentence when density is high.
- Cut throat-clearing, soft hedges that hide uncertainty, and duplicate restatements.

## Pipeline
1. **Read for intent** -- audience, purpose, must-keep facts, forbidden claims.
2. **Preserve facts** -- never invent numbers, titles, employers, dates, or citations. Mark unknowns instead of filling gaps.
3. **Pass 1 -- structure** -- section order; lead with the result; one idea per paragraph or bullet.
4. **Pass 2 -- diction** -- exact terms; expand house labels once if humans need them; keep domain jargon only when the audience shares it.
5. **Pass 3 -- cut** -- remove filler, stacked adjectives, and repeated facts.
6. **Emit** -- revised prose plus a short change list (what tightened, what left alone and why).

## CV / career bullets (if applicable)
- Lead with verb + outcome; put mechanism after the result.
- Keep patent numbers, degree titles, and paper titles in their original language unless the user asks otherwise.
- Do not publish NDA-marked client or product identity.

## Done when
A human can skim the revised text and recover the same facts with less effort; no new claims appeared.
