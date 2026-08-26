---
name: Reflection
description: Generate, critique, refine loop for agency copy.
---
# Pattern: Reflection

## 1. One-line summary

Generate → critique → refine: force the model to judge its own draft against an explicit rubric, then rewrite — the cheapest quality loop in agentic design and the most reliable way to push agency copy past first-draft grade.

## 2. When to use

- Anything a human will eyeball before a client sees it: landing pages, ad sets, campaign briefs, email sequences, case studies.
- The task has a checkable spec (brand voice, word count, mandatory claims, CTA) that can be turned into a rubric.
- You're running cheap/fast models (the digest tier) and need them to sound like a premium model — self-critique is the gap-closer.
- Failure is visible and binary to the client ("this doesn't sound like us") and one silent miss costs a meeting.
- You want an auditable quality gate without wiring in a human reviewer — Reflection is the human reviewer, made cheap and repeatable.

## 3. Mechanism

1. **Generate.** The author model produces a first draft from the brief. No self-editing — the critic must see the raw draft, not a pre-polished one, or it will critique a ghost.
2. **Write the rubric BEFORE judging.** The orchestrator derives explicit criteria from the brief: brand voice, claim accuracy, structure, CTA clarity, length, banned phrases, audience fit. A vague rubric ("make it good") produces the model's most generic critique — the classic failure mode.
3. **Critique.** A second pass (same or different model) receives ONLY the draft + rubric and returns a numbered failure list: which criterion, where in the draft, exact offending sentence, severity. No praise allowed in the output schema — praise carries no signal.
4. **Score + verdict.** Critic ends with a 0–5 score per criterion and a hard verdict: `PASS` or `REVISE`, plus a fix budget (e.g. "fix top 3, leave the rest"). This is the branch point — a loop without a verdict is a treadmill.
5. **Refine.** The author receives the draft + the numbered failure list (not the rubric) and rewrites, addressing each numbered failure in order. Output: improved draft only, no commentary.
6. **Re-check once.** Critic re-judges the new draft. `PASS` → ship. `REVISE` and `iterations < MAX` (default 2) → refine again. Then ship the best-scoring draft with residual failures listed — never block delivery on a 4.5/5.
7. **Log everything.** Persist (draft, rubric, critique, score) per artifact. That log is your future eval suite, your "why did this copy feel off" forensics, and the raw material for tuning the rubric itself.

## 4. Canonical prompt template

Three roles, one orchestrator loop. Swap models freely per role — that's the move: cheap author, strong judge, zero guardrails between them.

```text
=== ROLE 1: AUTHOR (generate) ===
You are the senior copywriter at a performance agency. Write the artifact
exactly to the brief. Do not polish, hedge, or self-correct — write the
first honest draft.

BRIEF: {{brief}}
ARTIFACT TYPE: {{lp_page | ad_set | email_seq | case_study}}
BRAND VOICE: {{voice_notes}}
OUTPUT: raw draft only. No intro, no notes.

=== ROLE 2: CRITIC (judge) ===
You are the account director who gets fired when the client hates the copy.
Judge the draft below against the rubric. Rules:
- Cite the EXACT offending sentence for every failure.
- No praise, no "otherwise good", no generalities.
- Score each criterion 0-5. 5 = undeniable, 3 = okay-ish, 0 = absent.
- End with exactly: VERDICT: PASS (all >=4 and no 0s) or VERDICT: REVISE

DRAFT:
{{draft}}

RUBRIC:
{{rubric_items}}

OUTPUT SCHEMA:
FAILURES (numbered): [criterion] | where | offending text | severity 1-3
SCORES: {criterion: 0-5}
VERDICT: PASS | REVISE (if REVISE: fix_budget = top {{N}} failures only)

=== ROLE 3: REFINE (repair) ===
You are the same senior copywriter. Fix ONLY the numbered failures below,
in order. Change nothing else — do not rewrite sections that weren't called
out, do not add disclaimers, do not soften the voice.

DRAFT:
{{draft}}
FAILURES TO FIX:
{{numbered_failure_list}}

OUTPUT: full revised draft only. No commentary.
```

Orchestrator loop (plain logic, no framework required):

```text
i = 0, best = (draft, scores)
loop:
  verdict = critic(draft, rubric)
  if verdict == PASS or i >= 2: break
  draft = refine(draft, verdict.failures[:fix_budget])
  i += 1
ship best.draft + residual_failures   # never block on 4.5/5
log(draft, rubric, verdict, best)
```

## 5. Failure modes & anti-patterns

| Failure | Signal | Fix |
|---|---|---|
| Vague rubric → generic critique | "Improvement suggestions: consider tightening" with no sentences cited | Mandate cited offending text in the critic schema; reject any critique without quotes |
| Self-praise loop | Critic outputs "overall strong, minor tweaks" on a bad draft | Banned-praise rule + `severity 1-3` field + `0 = absent` scoring anchor in the critic prompt |
| Infinite oscillation | Refine round 3 changes 200 words the critique never mentioned | Cap at 2 refine rounds, fix_budget = top N only, ship best-scoring draft |
| Rubric drift mid-loop | Round-2 critique judges criteria that weren't in round 1 | Freeze the rubric at step 2; pass the identical rubric object every pass |
| Same model, same prompt both sides | Critic re-reads the author prompt and inherits its biases | Author and critic run with different role prompts, ideally different models (cheap author / strong judge) |
| Critic nitpicks what the brief forbids fixing | "Fix" adds corporate hedging the client banned | Include `DO NOT CHANGE` list in the refine prompt: voice, banned phrases, structure |
| Log-and-forget | Loop runs, artifact ships, nothing saved | Step 7 is load-bearing: persist draft/rubric/critique/score — that log is the eval suite |

## 6. Marketing/agency recipe (3-step concrete)

1. **Rubric from the brief.** Paste the client brief and brand-voice notes into an orchestrator prompt: "Extract 6–8 checkable rubric items from this brief. Every item must be pass/fail testable (count, phrase, structure, claim). Output a JSON list." Keep the generated rubric as a file per client — it becomes that account's quality spec and you stop re-deriving it.
2. **Batch the artifact.** Run the canonical AUTHOR → CRITIC → REFINE loop on a real deliverable — e.g. a 5-variant ad set for one LP. Use the cheap model for AUTHOR+REFINE, the strong model for CRITIC only (judge is the scarce seat). Log all passes.
3. **Ship with evidence.** Deliver the top-scoring variant(s) with the residual failure list appended as "open items for review" — it reads as senior QA, costs nothing, and turns the critic log into your case-study proof ("every asset ships with a scored rubric pass").

## 7. Chain with (adjacent patterns)

- **CARD-01 Prompt Chaining** → Reflection: chaining gives you the pipeline; Reflection is the quality valve on each stage's output. Chain draft stages first, then reflect on the final artifact, not every intermediate hop.
- **CARD-02 Routing** → Reflection: route "client-facing, high-stakes" jobs to the full Reflection loop; route internal drafts (brainstorming, notes) to generate-only. The router IS the verdict gate.
- **Reflection + CARD-03 Parallelization**: run 3–4 independent AUTHOR drafts (variants) in parallel, then CRITIC scores them all against one rubric, then REFINE only the winner. This is the agency ad-variant factory: parallel generation, serial judgment.
- **Reflection → CARD-05 Tool Use**: persist the critic log to the CRM/Notion tool so the scored verdict and open items land in the client's project record automatically.
- **Reflection → LLM-as-Judge (Ch. 19, source index)**: the critic pass IS an LLM-as-a-Judge; when a human spot-checks the verdicts, log the agreement rate — that is your calibration loop for the whole card.

## 8. Verify before you trust the loop

- **Human spot-check 5 verdicts** per client on week one: PASS verdicts must pass a 10-second human read, REVISE verdicts must be visibly wrong. Agreement below ~80% → tighten the rubric, not the models.
- **Blind A/B**: ship one REFINE'd variant against the un-refined draft on a low-stakes asset (internal newsletter, social caption). If the refined version doesn't win at least tie, the critic is theater — audit it.
- **Cost gate**: a full loop should cost less than 15 minutes of a human editor. Author (cheap) + critic (strong) + at most 2 refine rounds — if a single critique exceeds 2× the draft cost, you've paid the premium on the wrong seat. Judge stays the scarce model; everything else is digest tier.
- **Kill switch**: if two consecutive artifacts for one client end at `REVISE` (not `PASS`) with the same criterion scoring 0, stop looping and fix the rubric or the brief — the loop is absorbing a spec problem, not a quality problem.
