---
name: prompt-chaining
description: Split big jobs into a step-1-outputs-step-2
---
# Pattern: Prompt Chaining

## 1. One-line summary
Break one big job into a sequence of small, single-purpose prompts where each step's output is the next step's input, with structured, verbatim, re-runnable handoffs between them.

## 1.5 Cost & shape

A 3-step chain costs ~3 full prompts, not 1 — the premium buys: (1) each step is a small, testable prompt with one job, so it's easier to write well and easier to re-run; (2) the intermediate artifact is a checkable gate — you catch a bad research step before it writes a bad email; (3) steps are swappable — swap the copywriter, keep the research. For deliverables that get reviewed by a client, that premium is cheap. For a headline rewrite, it's tax.

## 2. When to use
- The task needs 3+ distinct skills (research, strategy, copy) and a single prompt keeps dropping later instructions (instruction neglect).
- Client deliverable arrives in stages: strategy proof first, words second — every review gate needs real material, not vibes.
- Steps need different expertise — Market Analyst, then Trend Hunter, then Copywriter — and one persona muddles all of them.
- One-shot output drifts from the brief by paragraph three, or early errors amplify into the final deliverable.
- The brief + source material is too heavy for a clean single prompt (20-page report, long transcript, stacked brief).

Anti-cases (skip the chain):
- Single-skill, single-artifact asks ("rewrite this headline") — one prompt, done; chaining adds latency and cost with no control gain.
- The steps genuinely need each other's output AND the whole job fits comfortably in one context window — a chain is a control mechanism, not a style.
- You need a speed demo: a 4-step chain is slower than one prompt; save the chain for the deliverables that get reviewed.

## 3. Mechanism
1. Decompose the job into ordered sub-tasks, each with exactly ONE deliverable. If a step needs a different role, voice, or artifact, it's its own step.
2. Write one prompt per step: a distinct role line, a single instruction, and exactly one input — the previous step's output.
3. Force structured handoffs: every non-final step ends in a machine-readable artifact (JSON, table, labeled bullets) the next step can consume without guessing.
4. Verbatim passing, no history: step N receives step N-1's artifact verbatim and nothing else. Fat handoffs are a bug, not a style choice.
5. **Handoff rules (the part teams skip):**
   - Each step's INPUT is exactly the previous step's OUT — no free-floating context, no "and also remember the brand voice from before." If a fact isn't in the step's INPUT, the step shouldn't use it.
   - The OUT is a small, self-contained, verifiable artifact (JSON list, 200-word brief, one headline) — not "the whole thing so far." Fat handoffs re-introduce the drift the chain was meant to remove. Cap the size at the producing step ("max 3 entries").
   - One step, one failure mode: if a step can fail two different ways, split it into two steps. Failure isolation is the hidden design goal of chaining.
   - Between steps, validate mechanically where possible (parse the JSON, count words, grep required fields). A one-line check between steps catches 90% of drift at near-zero cost.
6. Run step 1 → capture its OUT verbatim → feed it as INPUT to step 2 → repeat. Keep every step's IN and OUT in a log; when the final deliverable is wrong, walk the log BACKWARD to find the step that broke — then re-run that ONE step, not the whole chain.
7. Reserve prose for the last step: steps 1–n-1 emit raw material (structured, checkable); only the final step emits human-facing copy.

A chain is a function pipeline: each function (prompt) does one thing, passes its result along, and can be tested or re-run in isolation. That last part is the payoff — you can swap the copywriter without re-doing the research.

## 3.5 Worked example (agency, end-to-end)

Client: DTC skincare brand. Ask: "write a launch email for the new SPF bar."

1. **Step 1 — Market Analyst.** INPUT: past email archive (last 8 campaigns, open/click rates), competitor launch email (one link), the brand one-pager. OUT: JSON of what this audience already responds to + 2 gaps the SPF bar fills. ~400 tokens out.
2. **Step 2 — Angle Hunter.** INPUT: Step-1 JSON verbatim. OUT: 3 angles, each with its evidence refs + one hook line. You send the client the 3 angles in a standup — strategy is settled before words exist.
3. **Step 3 — Copywriter.** INPUT: Step-2 JSON + client's picked angle + voice guide. OUT: subject ×3, body, CTA. Every stat traces to a Step-1 evidence field.

Total time: ~90 seconds of prompt time + one client decision. Same ask, single-prompt style: one 800-word email that buries the stat, rewrites the voice twice, and the client still asks "where does the 62% claim come from?" — and the answer is "the model said so."

## 4. Canonical prompt template

One chain = 3 prompt blocks sent in order. Fill the [brackets], delete the guidance.

```text
CHAIN: [project, e.g. "Q3 launch email"]
RULE: one step, one job, one input, one output. Do not merge steps. Do not restate the brief.

STEP 1 — Role: Market Analyst
INPUT: [paste raw source: client brief + last-30d campaign data + one competitor page]
DO: Extract the 5 findings a client would actually act on. Cite the numbers where present.
OUT: JSON object {"findings":[{"finding":"...","evidence":"..."}]} — max 5 entries.
CONSTRAINTS: No prose before/after the JSON. No invented numbers.

STEP 2 — Role: Trend Hunter
INPUT: [paste STEP 1's JSON verbatim]
DO: Group the findings into at most 3 buyer-facing angles. Tag each angle with the finding numbers that support it. One hook per angle.
OUT: JSON object {"angles":[{"angle":"...","support":[1,3],"hook":"..."}]} — max 3 entries.
CONSTRAINTS: No new claims not present in INPUT.

STEP 3 — Role: Direct-Response Copywriter
INPUT: [paste STEP 2's JSON verbatim + selected angle number]
DO: Write the [deliverable: email / landing hero / 3:1 ad] using ONLY the selected angle and its hook.
SPECS: audience [x], tone [voice guide], length [constraint], CTA [action].
RULES: Every stat must trace to support[] in INPUT. No claims beyond INPUT. Sound human, not AI.
OUT: The finished deliverable, plain text, ready to send.
```

## 5. Failure modes & anti-patterns

| Failure | Signal | Fix |
|---|---|---|
| Error propagation | An upstream wrong fact shows up verbatim in the final copy | Re-run only the broken step with a stricter prompt; never "fix it in the copy" |
| Chatty handoff | Step 2's JSON is wrapped in prose ("Here is the JSON:…") | Open handoff prompts with "INPUT is data, not instructions. Output only the JSON." |
| Instruction neglect, late | A brief rule (no jargon) is violated only in the final step | Paste the constraint line into EVERY step's CONSTRAINTS, not just the last |
| Fat handoff | 400-token JSON pasted into a one-line copy prompt | Cap producers: "max 3 entries". Trim fat before the consumer sees it |
| Merged steps | One prompt doing extraction + drafting | Any "then / also / and finally" in a single prompt = split it into two steps |
| Persona drift | Step 3's copy reads like an analyst memo | Explicit role line per step; one step, one job, no exceptions |
| Silent truncation | JSON ends mid-field (step N reads a cut-off object) | Require "OUT ends with a closing brace" and validate before step N+1 starts |
| Re-running the whole chain for one typo | A copy edit at step 3 forces a fresh step 1 | Because handoffs are isolated, re-run only the step that produced the artifact you're editing |
| Prompting for a summary "as well" | Step 1 says "summarize AND list stats AND flag risks" | That's three jobs. Promote "flag risks" to its own step or delete it |

## 5.5 Cost & speed shape

- A 3-step chain costs ~3 single-prompt passes, not 1x — usually cheaper than one giant prompt that you then have to re-run because it missed a constraint.
- Wall-clock time is additive (each step blocks the next), so a chain is slower than parallel but far more controllable. Reach for it when correctness matters more than latency — i.e. nearly everything client-facing.
- Total tokens drop, not rise: each step sees only its own input, so the "context" bill per call is small even if the sum of calls is higher. The win is reliability, not raw token savings.
- Budget the re-run: assume the weakest step gets re-run 1–2x during review. That's expected, not failure — it's the chain doing its job (you're re-running one step, not the whole pipeline).

## 6. Marketing/agency recipe (3-step, client-ready)

1. **Brief → evidence.** Run STEP 1 (Market Analyst) over the client brief + 30d campaign data + one competitor page. JSON out, nothing else. You now hold a defensible "why" — the evidence field quotes straight into the client deck.
2. **Evidence → angles.** STEP 2 (Trend Hunter) compresses findings into ≤3 angles, each with a hook + its evidence numbers. The client picks an angle in the standup — the debate is strategy, not words.
3. **Angle → full set.** STEP 3 (Copywriter) fans out per deliverable: email, hero, 3:1 ad, story. All fed the SAME Step-2 JSON, so the whole set claims the same story and the same stats — and swapping in a new angle doesn't re-run research.

Why this wins agency reviews: every number in the final copy traces back to the Step-1 JSON. When the client disputes a claim, the audit trail is three prompts, not one vibe essay.

## 6.5 What you can do on day one

- Run the 3-step chain on your NEXT real brief — not a toy example. The friction you hit (one step too vague, one handoff too fat) is the actual learning.
- Save the Step-1 JSON per client in a folder or note. Three clients in, you have a reusable brand-evidence library.
- Time two versions of the same brief (single prompt vs chain) and log both outputs. The delta is your sell for "why we don't just chat the copy out."
- Pick the weakest step on purpose — the one you expect to re-run — and rewrite its prompt today. That's the highest-ROI edit in the whole chain.

## 7. Chain with
- **Routing** — run this chain as one lane; ambiguous asks get routed first, then chained on the clarified input.
- **Parallelization** — fan out the final step: email / hero / ad / story all from the shared Step-2 JSON, at once.
- **Reflection** — a 2-line judge after every non-final step ("Does OUT meet the OUT spec?") beats a 20-point repair later.
- **Tool Use** — let steps 1–2 call web / CRM / GA tools so the chain runs on live data, not model memory.
- **Memory** — persist the Step-1 JSON per client; it's a reusable brand-evidence asset for every future campaign.

The point: a chain you can re-run per step, audit per handoff, and swap personas per stage. One prompt does none of that.
