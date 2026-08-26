---
name: reasoning-techniques
description: Extended thinking, CoT, self-correction
---
# Pattern: Reasoning Techniques

## 1. One-line summary
Buy inference time deliberately — make the agent reason step-by-step, branch into multiple solution paths, collide its own ideas, and self-correct BEFORE the answer touches a client, and only for the decisions where those extra passes actually change the outcome.

## 2. When to use
- Multi-hop questions: "what does this trend mean for {client}'s Q3 budget" — the answer needs stitched evidence, not recall.
- Strategy work where the first answer is the obvious (usually wrong) one: positioning, Q-bets, crisis response, pitch logic.
- Brand-voice rewrites that must stay logically consistent across a long piece — CoT is what keeps step 4 from contradicting step 1.
- You can afford a few extra seconds per artifact (not for the 25th hashtag variant — see CARD-16).
- Do NOT use for bulk mechanical work: extended thinking on tagging is paying premium for a lookup.

## 3. Mechanism
1. **Chain-of-Thought, scaffolded to the job.** Don't just say "think step by step" — give the chain a shape that fits the domain. For marketing: FRAME → GATHER → BRANCH → COLLIDE → CONVERGE → SELF-CHECK. The scaffold is the discipline.
2. **Allocate more inference time, on purpose.** Iterative refinement, multiple solution paths, external lookups — the point of this pattern is that a single fast pass is the anti-pattern, for strategic work only.
3. **Few-shot the reasoning, not the answer.** Show one example of the reasoning chain you want (the book's information-retrieval agent is the reference shape: analyze → query → retrieve → synthesize → answer), so the model copies the structure.
4. **Separate thought from answer — both in the output.** `### Reasoning` (visible, labeled steps) then `### Verdict` (short, derived). The chain is the audit artifact: if the client follows it, they reach the same conclusion.
5. **ReAct for live-data work.** Reason → act → observe → update, interleaved — competitor pricing scans, review teardowns, live-trend checks. The observation must change the next reason, or the loop is theater.
6. **Self-correction as a rubric pass, not a rewrite.** After drafting: re-read against named criteria (facts, claims, consistency, voice), fix in place, mark the fixes. One pass. The rubric protects what's good.
7. **Branch and converge.** Generate 2–3 DISTINCT strategic angles (different audience / claim / mechanic — not tone variants), collide each against its strongest objection, then pick or merge with explicit reasons and kill criteria.
8. **Reasoning is a dial.** Strategy/pitch = full chain. Variants = zero chain. The dial is set by CARD-16, not by habit.
9. **Keep the chain debuggable.** When the verdict is wrong, the chain tells you WHICH step failed — a bad gather, a weak collision, a converge that ignored the evidence. That's what you fix next run.
10. **Golden rule: CoT is the alignment for jailbroken models.** Low-refusal models argue better but wander; the reasoning scaffold does the alignment job that refusal-tuning would otherwise do. Scaffolding IN, wandering OUT, and the verdict still comes out sharp.

## 4. Canonical prompt template
```text
ROLE: You are a Strategic Reasoner. You think before you answer.
A visible chain of thought is part of the deliverable — if the client follows
the chain, they arrive at the same verdict.

QUESTION: {multi_hop_question}
(e.g. "What should we bet on for Q4 for {client}, given {market_signals} and {budget}?")
DATA ON HAND: {evidence, briefs, metrics, competitor notes} — cite by name when you use a fact.

REASONING PROTOCOL (execute in order, label every step):
STEP 1 — FRAME: restate the question, the real decision behind it, the constraint
  set (budget, timing, brand rules). Surface what is NOT in the question.
STEP 2 — GATHER: list every fact/number/claim you will use. Tag each
  [verified] (present in the data above) or [assumed] (state it plainly). No untagged facts.
STEP 3 — BRANCH: 2–3 DISTINCT strategic angles. Distinct = different audience slice,
  different core claim, or different mechanic. One line per angle on what it bets on.
STEP 4 — COLLIDE: for each angle — its strongest objection, its weakest assumption,
  and what falsifies it within 30 days. Kill any angle that cannot survive its own collision.
STEP 5 — CONVERGE: pick 1 (or merge 2) with the explicit reason. State KILL CRITERIA:
  the number / observation / date that would prove the recommendation wrong.
STEP 6 — SELF-CHECK: re-read the chain. Any step contradicting another? Any load-bearing
  [assumed] fact? Any angle killed because it was scary rather than false? Fix in place, mark edits.

OUTPUT — exactly two sections:
### Reasoning
(the six steps, labeled and intact — this is the audit artifact; do not summarize it away)
### Verdict
- RECOMMENDATION: {one line}
- WHY: {2–3 lines, citing step numbers}
- KILL CRITERIA: {measurable + date}
- FIRST TEST: {a cheap test, runnable in ≤ 1 week, that could falsify the recommendation}

HARD RULES:
- Verdict must be derivable from the chain. Verdict floating above the chain = failed run.
- Thin data → say so in FRAME and lower confidence explicitly. No confident prose over a gap.
- Compute goes into STEPS 3–5, not into Verdict prose. The verdict stays short.
```

## 5. Failure modes & anti-patterns
| Failure | Signal | Fix |
|---|---|---|
| CoT theater | Steps present, answer doesn't follow them | Verdict must cite step numbers; contradiction = redo, not polish |
| Overthinking the trivial | Latency spike on a hashtag list | Set the reasoning dial by task class — CARD-16 decides where compute spends |
| Raw chain leaks to the client | Deliverable still says "STEP 2" | Two-section split; ship Verdict + Reasoning-as-appendix, never raw scaffolding |
| Single-path lock-in | Every campaign sounds like the last | BRANCH requires 2–3 substance-distinct angles before COLLIDE |
| Self-correction that degrades | Bold drafts "fixed" into timid ones | Rubric = facts/claims/consistency; safety-rewrite is a CARD-18 job, not this one |
| Untagged assumptions | Client challenges a number that was invented | [verified]/[assumed] tags on every fact in GATHER |
| Chain as apology | Long chain defending the obvious choice | COLLIDE must kill ≥ 1 angle; a chain that kills nothing was decoration |

## 6. Marketing/agency recipe (3-step)
1. **The quarterly bet.** "What do we bet on for Q4?" → 3 distinct angles → collision round → one bet with kill criteria and a 1-week falsification test. That one artifact replaces the strategy deck — the client can audit the chain and the bet is falsifiable, which decks never are.
2. **Competitive teardown (ReAct loop).** Thesis → pull competitor pricing + review complaints → update thesis → 3 rounds → the gap list IS the campaign brief. Each observation must visibly change the next reason, and the log shows which.
3. **Pre-partner pitch logic check.** Before the partner reviews a deck: run the SELF-CHECK pass against the client's 3 stated goals — any slide that can't be traced to a goal's evidence quote gets cut. 15 minutes of reasoning, 2 hours of rework saved.

## 7. Chain with
- **CARD-16 Resource-Aware** — sets WHERE the extended compute spends; reasoning sets HOW it's spent.
- **CARD-04 Reflection** — the SELF-CHECK step is reflection applied to the chain itself.
- **CARD-07 Multi-Agent Collaboration** — scale COLLIDE into a full debate: 3 agents argue 3 angles, a judge picks.
- **CARD-19 Evaluation & Monitoring** — the judge re-runs the chain with fresh eyes; a verdict the judge can't reproduce is a failed run.
- **CARD-21 Exploration & Discovery** — exploration feeds BRANCH with angles the brief couldn't have specified.
