---
name: parallelization
description: Fire independent lanes at once, merge at the end
---
# Pattern: Parallelization

## 1. One-line summary
Split the job into sub-tasks with NO dependency on each other's output, run all of them at the same time, and keep only one final step that waits for every branch before stitching the results together.

## 1.5 Shape & cost

Parallelization is a SHAPE choice, not a model choice: N self-contained prompts + 1 merge prompt. The same prompts run in any harness — a parallel tool batch, LCEL fan-out, LangGraph fan-out, or just N tabs. One caveat to price honestly: N branches cost ~N full prompts (same as chaining N steps), so the win is wall-clock time + variant quality, not token spend. Choose it when either of those is what the client actually pays for; don't fan out to "look fast."

## 2. When to use
- The output has independent parts (email = subject + body + image + CTA) that a single sequential prompt handles one by one.
- The job is N lookups or N drafts with N > 3 — every extra sequential step adds wall-clock time the client is staring at.
- Each branch hits an external service (API, database, search) with real latency; parallel calls cut total time to the slowest one, not the sum.
- You need several variants (5 ad hooks, 3 subject lines) to pick the best one — variants must be compared side by side, not generated in a queue.
- Multi-source research (news + stock data + social mentions) where each source is independent but the final answer needs all of them.

Anti-cases (skip the fan-out):
- Steps depend on each other — lane B needs lane A's output — that's prompt chaining. Firing them "in parallel" and merging is just a slower serial chain with extra steps.
- One tiny deliverable (a single headline, a single email). There's nothing to fan out; one prompt is cheaper and faster.
- The merge is the hard part and you haven't specified how — voice conflicts across 5 variant lanes are a merge problem. Define the merge rules (who wins on tone, claims, length) BEFORE fan-out.

## 3. Mechanism
1. Dependency test, first and only: can branch B run without seeing branch A's output? Yes → parallelize. No → that's a chain, not a parallel branch. Draw the DAG before writing a single prompt.
2. One prompt per branch, self-contained: each prompt carries its OWN input (the shared brief), its own role, and its own output spec. Branches never see each other — that's the whole point of their independence.
3. Fire all branch prompts simultaneously (same message / one parallel tool batch / one LCEL fan-out). If your harness can't actually run them at once, you're doing "parallel on paper" — measure wall-clock time to catch it.
4. Fan-in: exactly one terminal step that consumes ALL branch outputs verbatim and assembles the final artifact. That step is sequential and may not start until every branch returns — "wait for all, then merge", never merge what arrived first.
5. Handle branches failing independently: one branch times out or returns garbage? Re-run ONLY that branch and merge the result. Never re-fire the whole batch for one bad branch.
6. Give each branch the same spec discipline: same output format, same length cap, same constraints — or the merge step spends effort de-bloating instead of assembling.
7. Log wall-clock: `max(branch times)` vs `sum(branch times)`. If the ratio isn't clearly better than sequential, the branches secretly depend on each other — go back to step 1.

The architecture is a fan-out / fan-in (barbell): many thin independent branches, one fat merge. LangChain (LCEL: parallel runnables off one state), LangGraph (multiple nodes off a single state transition), and Google ADK (native concurrent agents) all map to this — but the prompts are the reusable part, and the prompts are just "N self-contained prompts + 1 merge prompt."

## 3.5 Worked example (agency, end-to-end)

Client: B2B SaaS, launch-day kit due in 4 hours. One brief, five artifacts.

1. **Fan-out lanes (fire all at once):**
   - LANE A — Launch email (subject + 150-word body)
   - LANE B — 3 hero headline variants (≤ 12 words each)
   - LANE C — 2 LinkedIn posts (80 + 25 words)
   - LANE D — 5 FAQ answers from the product page
   - LANE E — 3 meta descriptions (50/120/155 chars)
2. Each lane gets: shared brand block (one paragraph, same string in every prompt) + the lane's artifact spec + the rule "cite only from the brief; no new claims."
3. Collect 5 outputs. One FAQ answer drifts (invent...[truncated]


## 4. Canonical prompt template
One brief in, N branches, one merge. Fill [brackets]; the merge prompt is the piece everyone forgets.

```text
BRIEF (shared input for ALL branches — paste once):
[product, audience, goal, tone/voice guide, any constraints]

BRANCH A — Role: Subject-Line Writer
INPUT: BRIEF only
DO: Write 5 subject lines, max 45 chars, distinct angles (one per branch, no two alike).
OUT: JSON {"subjects":["...","..."]} — exactly 5.
CONSTRAINTS: No AI-isms ("Unlock", "Discover", "Elevate"), no emojis unless BRIEF allows.

BRANCH B — Role: Direct-Response Copywriter
INPUT: BRIEF only
DO: Write the email body — open with tension, one CTA, plain language.
OUT: plain text, max [N] words.
CONSTRAINTS: Claims must trace to BRIEF. No claims beyond BRIEF.

BRANCH C — Role: Art Director
INPUT: BRIEF only
DO: Describe the one image that belongs with this — subject, mood, composition, palette.
OUT: one paragraph + a list of 3 concrete shot ideas.
CONSTRAINTS: Descriptive only, no copy.

BRANCH D — Role: CTA Specialist
INPUT: BRIEF only
DO: Write 3 CTA button labels, max 3 words each.
OUT: JSON {"ctas":["...","..."]}

FAN-IN — Role: Campaign Assembler
INPUT: Branch A JSON + B text + C description + D JSON (verbatim)
DO: Pick the strongest subject, CTA, and image direction; assemble the final email package in one block. Flag any branch that contradicts the BRIEF and say which.
OUT: FINAL PACKAGE — subject / body / image direction / CTA, ready to send.
RULE: Do not rewrite branch copy; only select and arrange. If a branch is weak, flag it — don't silently fix it.
```

## 5. Failure modes & anti-patterns

| Failure | Signal | Fix |
|---|---|---|
| Parallel on paper | "Parallel" prompt batch actually takes `sum` of times, not `max` | Verify the harness actually fires concurrently; re-run wall-clock test or accept it's a chain |
| Hidden dependency | Branch B needs A's output to be useful (e.g. body needs subject) | That's a chain. Move B downstream of A; only truly independent things go in parallel |
| Premature merge | Fan-in runs as soon as one branch lands, final artifact missing branches | Enforce "wait for all": the merge prompt must list ALL branch IDs and reject partial input |
| Branch drift | A gives 5 subjects, B writes 9, C wanders into strategy | Same spec discipline per branch: same OUT format, same length cap; validator at the merge |
| Merge rewrites branch copy | Final copy is B's words with A's phrasing spliced in randomly | Merge's job is SELECT + ARRANGE, not rewrite; weak branch → flag it, don't silently fix |
| Whole-batch re-fire on one bad branch | One timeout and all N branches re-run, 3x cost | Re-run only the failed branch; other results are valid — cache them |
| Variant homogeny | 5 "distinct" subjects read alike | Give each branch a different angle constraint ("one per branch, no two alike") and compare side by side in the merge |

## 6. Marketing/agency recipe (3-step, client-ready)

1. **Pick one deliverable with 3+ independent parts** — a launch email (subject / body / image / CTA), a campaign set (ad hooks / copy / landing hero / SMS), or a prospect research pack (news / stock / social / database). Map the DAG: brief in, N self-contained branch prompts out, one fan-in assembler. This is one message of prompts, not four.
2. **Fire all branches at once + assemble.** In a tool that supports parallel calls (one message, multiple tool calls), paste all branch prompts together; then paste the fan-in with all branch outputs verbatim. Wall-clock time = slowest branch, not the sum. For 5 hooks that's ~5x faster than a sequential queue — and the client sees "10 min" instead of "50 min."
3. **Run the variant test in the merge.** Because branches are independent, the assembler selects from real alternatives rather than reading one linear output. "5 subjects side by side → pick 1" is a selection step, not a rewrite step. That's the agency-quality move: variants generated in parallel, choice made by a prompt that can compare them, and the whole thing re-runnable for $X instead of $5X when the client says "not it."

Agency payoff: speed is a billable feature ("we ship in 20 min, not 2 hours"), and parallel variants give the client a real choice instead of a single take. Same brief in, N independent branches, one assembler — the pattern is the prompts, and the prompts are reusable across every client who has a multi-part deliverable.

## 6.5 What you can do on day one

- Take your NEXT real multi-artifact brief and draw its DAG on a whiteboard or in a note. Label every edge "B needs A" or "independent." The diagram alone usually shows you whether you'd be chaining or fanning out.
- Fire the first 3 lanes in one parallel batch (not 5–6) and time them: wall-clock total vs the sum of the branches. That `max vs sum` number is your one-line case for parallelization at the next client review.
- Write the merge prompt BEFORE fanning out. It's the piece everyone forgets, and a pre-written merge prompt forces you to decide voice conflicts and claim conflicts on paper, where they're free.
- Kill (or serialize) any branch that hits the same external service as its siblings if you're rate-limited — check the budget before fan-out, not after a 503.

## 7. Chain with
- **Prompt Chaining** — the anti-pattern is chaining things that don't depend on each other. Run the dependency test first: A→B with B needing A's output = chain; A and B independent = parallel. Use both, at the right altitude.
- **Routing** — classify the ask first, then decide: sequential chain vs parallel fan-out vs a single tool call. A `STATUS` ask doesn't need a 4-branch fan-out; a `DRAFT` set does.
- **Reflection** — fan-in is the natural place for a judge: "does the assembled package contradict the BRIEF anywhere?" Costs one prompt, catches what branch-level checks miss.
- **Tool Use** — branches that hit external services (API, search, CRM) are the best parallel candidates: latency is real, so concurrency actually saves wall-clock time, not just prompt budget.
- **Memory** — cache successful branch outputs per client (voice / audience / past winners) so branch B never re-derives what client X already approved three times.

The point: parallelization is not "run more prompts." It's running the RIGHT prompts — the independent ones — at the same time, with one honest merge step that actually waits for all of them. Everything else is a chain wearing a parallel costume.
