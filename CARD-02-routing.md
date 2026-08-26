---
name: routing
description: Classify the ask, then send it down the right lane
---
# Pattern: Routing

## 1. One-line summary
Before doing any work, force a single-line classification of the incoming ask, and only then hand off to the lane (tool, agent, or prompt) that actually matches it — never one prompt for every job.

## 1.5 Cost & shape
Routing is ONE cheap extra prompt in front of a lane you already have — the premium pays for: (1) the expensive lane only fires on real work (`STATUS` asks become 10-token lookups), (2) the classifier prompt is the single point where you encode lane definitions + case studies, so fixes live in one place, (3) the log gives you a measurable misroute rate instead of vibes. Skip it for single-lane volume; it's an overhead, not a virtue.

## 2. When to use
- One inbox / one interface handles wildly different jobs (inbound support, prospect replies, internal questions, content requests).
- A "do everything" prompt is slow, expensive, or mediocre because it can't commit to a lane.
- Latency or cost matters — a trivial "what's the status" ask shouldn't burn a full agent run.
- The right tool is clear once the intent is known, but picking it per-item by hand doesn't scale (10 inbound messages a week → 100).
- The same user phrase maps to different work depending on context ("is it live?", "send it", "why is it down?").

Anti-cases (skip the router):
- 1–2 lane volumes where the human already knows the intent — a router adds a token of output, not a decision.
- Every ask is genuinely the same lane (a batch of 20 identical "draft the email") — chain or parallel, not route.
- You need the answer in under a second and the classifier is an LLM call — use rule-based dispatch or just do the work.

## 3. Mechanism
1. Define the lanes FIRST — a fixed, small set (4–7), each with a one-line definition: e.g. `STATUS`, `DRAFT`, `RESEARCH`, `ESCALATE`. One lane per artifact type. No "OTHER" lane that quietly becomes a dumping ground.
2. Write the classifier with ONE job: read the input, output exactly one lane identifier, nothing else. A single-token contract is hard to break and trivial to verify.
3. Route on the token, not on vibes: downstream code/agent dispatches purely on the label. If the label is missing or invalid, that's a route failure → deterministic fallback, not a second guess.
4. Give the classifier the lane definitions, not examples to memorize. One sentence per lane beats five few-shot demos — definitions generalize, examples overfit.
5. Route at the right altitude: entry intent first (`STATUS` vs `DRAFT` vs `RESEARCH`), then within a lane use chaining, not a second router. Routing is the doorbell, not the floor plan.
6. Log (input, chosen lane, one-line why) so misroutes are visible on the day they happen, then add that case to the classifier's lane definitions.

Four routing styles, pick the cheapest that survives: LLM-classifier (flexible, default), rule/keyword (fastest, deterministic, brittle), embedding similarity (semantic, needs a store), fine-tuned classifier (deterministic, trained — overkill for an agency inbox). For 4–7 lanes + low volume, LLM classifier + logged misroutes is the whole job.

## 3.1 Lane-design rules

- A lane is defined by its ARTIFACT, not its adjectives: `DRAFT` produces copy, `RESEARCH` produces findings, `STATUS` produces an answer. If two lanes produce the same artifact in different "styles," merge them.
- Keep the set small (4–7). Ten lanes feel comprehensive until the classifier starts flipping between `DRAFT` and `COPY` for the same input.
- Every lane has a human-readable definition that goes INTO the classifier prompt — the classifier can't route to a lane it's never been told what is.
- Routing to a human is a lane too: `ESCALATE` for legal, pricing, and anything the model will be slightly wrong about. A model confidently wrong is pricier than a human correctly slow.

## 3.5 Misroute examples (the cases to memorize)

- "How's the campaign going?" → `STATUS`. Not `DRAFT` — there's no artifact to produce.
- "Can you make the hero punchier?" → `DRAFT`. Not `RESEARCH` — the brief already exists; research would burn time.
- "Why did CTR drop 12% last week?" → `RESEARCH`. Not `DRAFT` — the answer precedes the fix.
- "Send the draft to the client" → out of scope (execution lane / human), routed to a human, not a model.
- "Is this legal?" → `ESCALATE`. Not `DRAFT` — a model guessing legal copy is an incident, not an artifact.

## 4. Canonical prompt template

Two prompts: the classifier, then the lane. Fill [brackets]. The router prompt is the part most people skip — don't.

```text
ROUTER
INPUT: [the ask, verbatim]
LANES:
  STATUS    — "what happened / where is it / does it exist" — wants a fact, not new work
  DRAFT     — "write / make / fix / reply" — new words or artifact to produce
  RESEARCH  — "find / who / compare / is it true" — needs sources or data
  ESCALATE  — money, legal, angry client, "the owner decides" — human required
RULES:
 - Output exactly one token: STATUS | DRAFT | RESEARCH | ESCALATE | AMBIGUOUS
 - No prose, no quotes, no colon, no explanation
 - If it matches two lanes, pick the one that produces the artifact
 - If you cannot decide, output AMBIGUOUS — never default to one lane
 - "AMBIGUOUS" is the correct answer more often than it looks

→ dispatch:
  STATUS    → lane prompt A
  DRAFT     → lane prompt B
  RESEARCH  → lane prompt C
  ESCALATE  → forward to human with one-line summary
  AMBIGUOUS → ask: "One question — are you after a fact, new words, or should this go to a person?"
```

Lane prompts (example, DRAFT) stay chain-shaped, single-purpose:

```text
LANE: DRAFT
ROLE: [Senior Copywriter / Account Manager]
INPUT: [the original ask + any attached source]
DO: [one artifact only]
OUT: [plain text / JSON / 3 options — pick ONE]
CONSTRAINTS: voice = [guide]; max [N]; no claims beyond INPUT
```

## 5. Failure modes & anti-patterns

| Failure | Signal | Fix |
|---|---|---|
| One prompt for everything | The "do it all" prompt takes 2x longer, costs 3x, and misses the easy part | Replace with router + one lane prompt per artifact type |
| Lane sprawl | 14+ lanes, half rarely hit, classifier constantly picking "OTHER" | Collapse to 4–7; "OTHER" > 20% of routes = your lane split is wrong, merge or redefine |
| Multi-label output | Router returns "STATUS and DRAFT" or "DRAFT, with note" | Force single-token contract: "exactly one token, no prose"; validate before dispatch |
| Routing the floor plan | Router picks the sub-step, not the artifact type | Route entry intent first (`STATUS`/`DRAFT`/`RESEARCH`); use chaining inside lanes, not a second router |
| Silent fallback to the expensive lane | Every ambiguous ask costs a full agent run | Make AMBIGUOUS a first-class token; route it to a one-question clarification, not a full DRAFT run |
| Router drift | Same phrase routes differently week to week | Log (input, lane, one-line why) per call; review the log weekly; add the misrouted case to the lane definitions |
| Examples overfit the router | 5 few-shot demos, then it fails on any new phrasing | One-line-per-lane definitions beat demo lists; generalize intent, not surface form |

## 6. Marketing/agency recipe (3-step, client-ready)

1. **Build the lane map from ONE week of the actual inbox.** Take 20 real asks (inbound, client, internal) and label them by hand. You'll settle on 4–6 lanes. For a Agent-style agency: `STATUS` (status / where-is), `DRAFT` (write / fix / reply), `RESEARCH` (find / compare / is-it-true), `ESCALATE` (money / legal / angry client). This IS the prompt — no abstraction.
2. **Deploy router + lane prompts as a single paste.** Router first (copy the template above), then each lane as a short single-purpose prompt. Cost: the router is ~10 tokens of output; the expensive model does exactly one unit of work, not five.
3. **Log every route, review Friday.** One line per call: input + chosen lane + one-line why. Any AMBIGUOUS or misroute → one sentence added to the lane definition, not a bigger prompt. Three weeks of log review is usually all you need; after that, routing is boring, which is the goal.

Agency payoff: the expensive model only runs when the intent is `DRAFT`. `STATUS` (most of the noise) becomes a 10-token lookup. The same router also becomes the intake triage for a client's support inbox — sell it as "we fixed your response time before we fixed your copy."

## 6.5 What you can do on day one

- Before writing a single prompt, spend 30 minutes labeling 20 real asks by hand. That labeling session IS the lane map — skip it and you'll guess lanes the input will never use.
- Deploy the router with `AMBIGUOUS` as a first-class lane from minute one. Teams that add it later end up with an unpriced "OTHER" bucket that quietly becomes the work queue.
- Pick one client inbox (yours or a client's) and measure: % STATUS vs DRAFT, mean tokens per route, AMBIGUOUS rate. One week of numbers is worth a full afternoon of prompt tweaking.
- Add EXACTLY one new case study when the classifier misroutes — a one-line definition fix, not a new prompt, not a model swap. If you're rewriting, re-lane, not re-model.

## 7. Chain with
- **Prompt Chaining** — routing is the doorbell; each lane is usually a 2–3 step chain (research → draft → polish). Route first, then chain inside the lane — never chain before classifying.
- **Parallelization** — after the router, independent lanes fire at once (DRAFT + RESEARCH + STATUS in parallel) instead of a giant single prompt.
- **Reflection** — a 1-line post-hoc check ("which lane produced this artifact?") is cheaper than a pre-hoc route when volume is low; use it to audit the router weekly.
- **Memory** — persist (phrase → lane) pairs from the log; recurring client phrasing becomes a 2-line lookup instead of an LLM call.
- **Tool Use** — the STATUS lane is where tools earn their keep: a function call to the store / CRM answers it without any generation at all.

The point: routing turns "one big prompt" into "ten small, correct, cheap ones." Same work, 3x less spend, and the log gives you a live map of what clients actually ask for — which is a pricing conversation on its own.
