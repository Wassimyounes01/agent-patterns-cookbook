---
name: evaluation-monitoring
description: Judge, dashboard, and failure loop
---
# Pattern: Evaluation & Monitoring

## 1. One-line summary
Measure what shipped — every artifact scored against named criteria, every failure logged as a structured event — and close the loop by feeding both back to the prompts that made them, so quality is an asset that compounds instead of a hope.

## 2. When to use
- The same class of artifact ships repeatedly and quality drifts: the Tuesday post is not the same quality as last Tuesday's.
- A premium judge is available (top-class tier) and you want to use it as a quality oracle, not a writer.
- The client asks "why does the copy sound off this month?" and the answer is currently "hmm, it feels different."
- You're scaling output per month and need to know whether the system is improving or quietly degrading.
- The client's own metrics (CTR, edit-rate, send-bounces) arrive on a lag — a fast internal judge gives you a same-run signal.
- Do NOT over-instrument a one-off deliverable — a single hero ad doesn't need a dashboard, it needs a good writer.

## 3. Mechanism
1. **Define metrics BEFORE the first artifact, not after the client complains.** Name 5–8 measurable criteria per artifact class: factual correctness, brand-voice fit, claim support, banned-list hits, length/completion, PII presence. The judge rubric and the dashboard columns are the same list.
2. **Judge model ≠ author model — the structural rule.** The judge sees the artifact and the rubric, never the generation process. This is the entire point of judge-author separation: the model that can afford to be critical is not the same model that's invested in the draft. Same-tier judging is self-praise.
3. **LLM-judge as a score + line-level reason.** For each criterion: `PASS | FAIL` with the specific sentence and why. A 7.8/10 with no location is a mood. Line-level reasons are fixable in the next run; a score is not.
4. **Exact-match is a trap.** "Is Paris the capital of France" vs "The capital of France is Paris" — string equality is 0, meaning is 1. For marketing: the "correct" CTA is not one string. Judge on criteria, not on equality.
5. **RAG-faithfulness / claim-support is the agency version.** Every number, stat, or benchmark in the artifact traces to a named source in the brief, the data, or a verified external fact. The judge's job is to check the trace, not the plausibility of the number.
6. **Latency & resource monitoring are first-class KPIs.** A 40-second-per-artifact system is a different business from a 2-second one. Track: per-class p50/p95 latency, cost per artifact by model tier (feeds CARD-16), tool-call failure rate, escalation rate (feeds CARD-18).
7. **Failure ledger is structured, not prose.** Each event: `ts, run_id, artifact_class, failure_type, line_quote, cost, model, context`. A JSONL line you can grep. "Something went wrong on the Tuesday run" is not a ledger entry.
8. **A/B the prompts, not just the copy.** Two prompt variants across 10 artifacts → the judge scores both → the winner goes standard. This is how the org's prompts get better, and how the agency's moat (tuned prompt + tuned rubric) compounds.
9. **Drift detection by class, not global.** A global mean hides a class collapse — blog posts fine, email CTAs degrading. Monitor each artifact class separately. The one that collapses is the one you fix.
10. **The feedback loop is the deliverable.** Weekly: top-3 failing artifact classes → root-cause per line → prompt/rubric/tool patches → next run. A judge that scores and then files its scores is a dashboard, not evaluation.
11. **Golden rule: the judge IS the scarce resource.** In a tiered stack the frontier model is JUDGE (5% of volume) while workhorse models author (95%). Don't run all volumes through the judge by default: judge 100% of what ships to a client, 20–30% sampled what ships internally, and 100% on the failure classes — the judge's compute is the agency's most concentrated quality asset.

## 4. Canonical prompt template
```text
ROLE: You are a Quality Oracle. You do not author, rewrite, or defend.
Your only job is to score the artifact against the rubric and cite the evidence.

ARTIFACT CLASS: {class}
ARTIFACT:
<<<
{content}
>>>
RUBRIC (named criteria, in the order you must check them):
1. FACT_CHECK — every number, stat, or named entity traces to {source}. List each with its trace or mark UNTRACEABLE.
2. VOICE — {voice_rules}. Mark each line that violates.
3. CLAIM_SUPPORT — for each claim, state whether the brief/data above supports it. Mark UNSUPPORTED.
4. BANNED — scan: {banned_list}. List hits with the line.
5. COMPLETENESS — {required_elements} all present and non-trivial (not a placeholder sentence).
6. PII — {name/email/phone/address patterns} present and un-redacted.

OUTPUT — exactly this shape:
### Score
class={class} · score={n}/10
### Per-criterion verdicts
| criterion | verdict | evidence |
|---|---|---|
| FACT_CHECK | PASS/FAIL(2 hits) | L14 "40% lift" — source? UNTRACEABLE · L21 "{product}" — not in brief |
| VOICE | ... | ... |
| CLAIM_SUPPORT | ... | ... |
| BANNED | ... | ... |
| COMPLETENESS | ... | ... |
| PII | ... | ... |
### Top-3 fixes (ordered by impact)
1. {fix, one line, name the line}
2. {fix}
3. {fix}
### Regeneration note
If this artifact were re-run, the prompt should be patched as follows (max 3 patches, each one line).
(If none applicable — the system is fine, the run was a variance — say "run-variance, no system change needed".)

HARD RULES:
- Cite the LINE, not the vibe. "Sounds a bit flat" without a line is not a finding.
- A PASS without evidence is not a PASS. Mark it and move on.
- You do not propose creative alternatives. You name what's wrong and what would fix it at the prompt level.
- If the artifact is strong, say so plainly — a judge that can't give a 9 is a judge that can't be trusted.
```

## 5. Failure modes & anti-patterns
| Failure | Signal | Fix |
|---|---|---|
| Exact-match as the standard | Paraphrased-but-correct artifacts marked FAIL | Judge on named criteria, not string equality |
| Judge = author | Same model scores itself consistently high | Separate model for judging; premium-class as oracle on the 5% that ships |
| Score without a line | "7.2/10" with no way to act on it | Line-level evidence per finding; no line = no finding |
| Unstructured failure log | "Something went wrong Tuesday" with no entry | JSONL ledger: ts, class, type, line, cost, model |
| Global-only dashboard | Mean is green while one class is collapsing | Monitor per artifact class; the collapse hides in the aggregate |
| Judge as dashboard, not loop | Scores trend, prompts never change | Weekly loop: top failures → prompt patch → next run, scored again |
| Over-judging | 100% of all volumes run through the premium judge | 100% client-shipped, sampled internal, 100% failure classes — judge compute is scarce |

## 6. Marketing/agency recipe (3-step)
1. **The Tuesday email.** 3 drafts from the author model. Premium judge scores each against the 6-criterion rubric. The 9.2/10 is shipped; its 8.3 sibling's single UNSUPPORTED claim is logged. By Friday the agency knows the email class is holding and the "10% lift" claim keeps getting invented — one prompt patch ("number without a source = UNSUPPORTED") and the failure rate on that class drops by 3x.
2. **The quarterly client review.** The dashboard is the evidence: 42 artifacts scored, per-class averages trending up, failure ledger showing 11 structured events with line quotes, cost-per-PASS-artifact down 18% since the tier routing went live. The client sees a measurement system, not an opinion — that's the retention argument, and the agency's moat.
3. **The drift catch.** Week 3 of the month: the blog class scores are flat, but the email CTA class dropped from 8.8 to 6.9. The ledger shows the same line pattern 3×: the CTA is now a question instead of a command, against the voice rule. One-line prompt patch ("CTAs are commands, not questions") ships Thursday. The class recovers to 8.5 by the next scoring run. Nobody had to notice, because the dashboard caught it.

## 7. Chain with
- **CARD-18 Guardrails & Safety** — the screening log is the input to the judge; guardrails are the pre-flight checks, evaluation the post-flight audit.
- **CARD-04 Reflection** — the judge's "regeneration note" is the reflection that feeds back into the prompt.
- **CARD-16 Resource-Aware** — cost-per-PASS-artifact is the KPI that decides whether a class can drop a tier; the judge's score justifies the spend.
- **CARD-17 Reasoning** — a reasoned argument is easier to judge at the claim level; unstructured prose is where UNSUPPORTED hides.
- **CARD-21 Exploration & Discovery** — the failure ledger is the exploration space: the classes that keep failing are where the next experiment (new rubric, new prompt, new model) should spend compute.
