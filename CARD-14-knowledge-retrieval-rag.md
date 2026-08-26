---
name: knowledge-retrieval-rag
description: Retrieve, cite, never hallucinate
---
# Pattern: Knowledge Retrieval (RAG)

## 1. One-line summary
Before the agent answers, force it to pull the relevant chunks from a ground-truth corpus, quote them verbatim, and refuse to fabricate anything the corpus doesn't contain — turning a confident storyteller into a cited researcher.

## 2. When to use
- **The answer depends on a corpus, not a training snapshot.** Brand voice docs, past campaign results, product specs, client contracts, case studies, pricing pages — LLMs will happily invent all of these.
- **The knowledge changes faster than the model.** Pricing, policy, inventory, current ad performance numbers, seasonal calendar — "as of training" is wrong within weeks.
- **The answer needs to be defensible.** A client asks "why this claim?" or a lawyer looks at a testimonial usage — you need the exact source, the exact page, the exact paragraph, not just a fluent sentence.
- **The stake is a fact, not a style choice.** Numbers, dates, names, disclaimers — RAG is the pattern for facts; leave style to a pure LLM pass.
- **You want the corpus to get smarter with use.** Every retrieval that surfaces a `NOT-IN-CORPUS` gap, a stale chunk, or a hidden contradiction is data about the agency's knowledge surface — and the fix updates the index, not the prose.
- **Do NOT use for open creative work.** Taglines, metaphors, "what if the brand were a film?" — RAG anchors to the corpus and dulls the voice. Use it for the facts, then release the LLM for the flourish.

## 3. Mechanism
1. **Prepare the corpus BEFORE the task, not during.** Split client docs, past case studies, brand guidelines, product sheets, CRM exports into meaningful chunks — a paragraph or a table row, not a raw page. Name each chunk with a handle (`brand-voice-04`, `case-study-fintech-2025-revenue-section`) so the agent can CITE it, not paraphrase it.
2. **Embed and index the chunks once; refresh on a cadence, not reactively.** The index is a living asset. A stale index that says "pricing $99/mo" after a price change is worse than no index, because the agent will cite the stale chunk with total confidence. Set a refresh trigger: new client doc → re-embed; new quarter → full sweep.
3. **At the task, the agent runs a retrieval pass FIRST — before it starts writing.** Query the index for the specific facts the task needs ("current subscription tiers," "compliance disclaimers for EU markets"). Pull the top N chunks by semantic relevance, not by keyword match — "a furry feline companion" should surface the cat policy even though no word overlaps.
4. **Force quote-then-answer.** The agent's internal discipline: for every factual claim in the draft, write `[CITE: <chunk-handle>]` inline. If a claim has no chunk behind it, either (a) find the chunk, or (b) flag it as `UNVERIFIED — no corpus match, LLM-only inference`. No silent mixing of the two.
5. **Two-pass structure in the output.** Section A: `RETRIEVED SOURCES` — the verbatim chunks used, with their handles and any date/freshness note. Section B: the answer/draft, with inline `[CITE:]` markers. The human can verify Section A first (cheap), then read Section B knowing what's grounded (expensive).
6. **Refuse gracefully when the corpus is thin.** Better: `NOT IN CORPUS: {question}. Closest chunk: {handle} — it says {X}. Recommend: {what to check manually}.` A confident wrong answer is a lie; an explicit not-in-corpus answer is a signal to the human that the corpus needs updating — which is itself a valuable output.
7. **Chunk-level granularity for citations.** A paragraph handle, not a filename. If the corpus is 40 documents but the relevant fact is on page 7 of doc 12, cite `doc-12/page-7/para-3`, not `doc-12`. The human can open the exact spot in seconds — or hand the handle to a colleague with "go read this one."
8. **Distinguish facts from inference in the final output.** Facts are cited. Inferences (the campaign strategy, the interpretation, the "what this means for the client") are explicitly labeled as INFERENCE so nobody mistakes the agent's reasoning for a fact the client agreed to.
9. **Refresh-on-reject.** If a human override in a HITL gate (CARD-13) fixes a RAG-grounded claim, the override is a corpus correction: update the chunk, re-embed, and log it. The next retrieval pass sees the fixed chunk. The pattern is self-correcting only if the corrections feed back into the index.
10. **Multi-source triangulation for high-stakes claims.** When two or three chunks disagree, do not average them — surface the disagreement. `DISCREPANCY: brand-voice-04 says X; case-study-09 says Y; resolution: X is more recent (2025-06) — using X, flagging for client confirmation.` Disagreement is a signal about the corpus, not an error to hide.
11. **Keep the retrieval query and its result together in the log.** A RAG run is reproducible only if the query, the top-k, the chunk handles, and the freshness of each are logged as a unit. When someone asks "where did that claim come from," the answer is a retrieval ID, not a memory.
12. **Retrieval is also a corpus health probe.** Every `NOT-IN-CORPUS`, `STALE`, or `DISCREPANCY` flag is data about what the agency knows — and where it doesn't. Surface the aggregate at the end of every campaign: the gap report doubles as the next quarter's onboarding brief.

## 4. Canonical prompt template
```text
ROLE: You are a Marketing Researcher running in retrieve-first mode.
You do NOT answer from training. You answer from the CORPUS, and you cite.

CORPUS:
- Handles available: {handle-1, handle-2, handle-3, ...}
  (each handle = one chunk; chunk text provided below or retrievable)
- Corpus last refreshed: {date}
- Corpus owner / authority: {client / internal team}

RETRIEVAL (run BEFORE any drafting):
1. List the specific FACTS this task needs as a checklist:
   - fact-1: {question the answer must satisfy}
   - fact-2: ...
2. For each fact, query the corpus by SEMANTIC MEANING (not keyword match).
   Example: fact = "our pricing tiers" → also surface "plans," "subscription
   levels," "monthly cost," "annual contract."
3. Pull the top N chunks per fact. If no chunk matches within relevance
   threshold, mark that fact as NOT-IN-CORPUS and continue — do NOT guess.

OUTPUT — exactly two sections:

### RETRIEVED SOURCES
[CITE: chunk-handle]
  verbatim text of the chunk (do not paraphrase)
  date / authority: ...
[CITE: chunk-handle]
  ...
(If multiple chunks disagree on a fact, list each and flag the DISCREPANCY.)

### ANSWER / DRAFT
Write the answer or creative draft. Rules:
- Every factual claim (number, name, date, policy, prior-result) gets an inline
  marker: [CITE: chunk-handle]
- Any claim not in the corpus gets: [UNVERIFIED: LLM-inference — {short reason}]
- Any claim about the client's past work, brand voice, or pricing that is NOT
  in the corpus → stop and flag, do not invent.
- Style, metaphor, and flourish may be LLM-only, but FACTS must be cited.
- If the answer depends on a fact marked NOT-IN-CORPUS, say so at the top.

CLOSING:
- UNVERIFIED count: {n}
- NOT-IN-CORPUS count: {n}
- Suggested corpus refresh: {list of facts to verify with client / source}
```

## 5. Failure modes & anti-patterns
| Failure | Signal | Fix |
|---|---|---|
| RAG as decoration | Retrieval happens but the answer doesn't visibly cite the chunks — "here's a relevant doc" at the end | Force inline `[CITE:]` markers and a `RETRIEVED SOURCES` section BEFORE the answer. If the answer reads identically with or without the sources, the RAG isn't grounded. |
| Keyword-match retrieval | Corpus has "subscription tiers" but query says "plans" → zero hits, agent invents the tiers | Retrieve by semantic meaning; expand the query with synonyms the LLM generates ("plans, pricing tiers, subscription levels, monthly cost"). |
| Stale index, confident answer | Cited chunk is from 14 months ago; the answer is fluent and wrong | Timestamp every chunk. At retrieval, if the chunk's date is older than the "stale threshold" for that fact class, flag `STALE — re-verify before use.` |
| Chunking too coarse | Citing "doc-07" (a 60-page deck) — the human can't verify which slide | Cite to the paragraph / table-row / handle granularity: `doc-07/slide-42/para-2`. |
| Hallucinated chunk | Agent cites a handle that doesn't exist, or a chunk with text not in the corpus | Before output, every `[CITE:]` must resolve to a real chunk handle and a real text match. No handle, no claim. |
| RAG used for pure style work | Tagline task is grounded to brand-voice doc — the taglines become safe and dull | Split the task: RAG for facts, pure LLM for style/flourish. Two passes, two prompts. |
| Averages over discrepancies | Two chunks disagree; agent synthesizes a "reasonable middle" | Never average. List both, flag DISCREPANCY, and either surface to the human or pick the more-recent one with an explicit reason. |
| Corpus as excuse | `NOT-IN-CORPUS` on every third fact — the agent is using it to avoid work | Require a `Suggested corpus refresh` list; a pattern of NOT-IN-CORPUS hits is a signal to expand the index, not to stop retrieving. |
| Retrieval without verification | Agent finds a plausible chunk and trusts it; the chunk itself is a typo / outdated snippet | For high-stakes claims (pricing, compliance, legal), do a second pass to confirm against the source document directly, not just the chunk. |
| Cite theater | Every claim gets `[CITE:]` but all point at the same generic "overview" chunk | Citation granularity rule: a chunk is a leaf (paragraph/table row), not a document. If two different facts cite the same chunk, the chunk is too big — split it. |
| Over-retrieval context bloat | 200 chunks dumped into context; the answer is a mush of tangents and the real fact buries | Cap chunks-per-fact (e.g. top 3 by relevance), and require the agent to state which chunk each claim used — unused chunks get dropped before drafting. |
| Retrieval on the wrong query | Agent retrieves for the question as phrased; the real need was a variant ("our pricing" when the doc calls it "plans") | Before retrieval, have the agent rewrite the fact-checklist in 2-3 synonym variants and retrieve across all of them; semantic search is forgiving but not omniscient. |
| Corpus ownership drift | Nobody knows which version of the brand doc is authoritative; two chunks contradict | Every chunk carries `authority` + `last-updated` + `owner`. On conflict, the more-recent chunk with named authority wins — or the conflict escalates to the human (never silently averaged). |
| Stale-staleness unflagged | A 14-month-old chunk surfaces and the agent uses it without a freshness note | Stale-threshold per fact class (pricing: 30 days; brand voice: 90 days; product specs: 60 days). Past threshold → `STALE` flag forces re-verification or explicit client check. |

## 6. Marketing/agency recipe (3-step)
1. **Build the account corpus on day one.**
   - Before the first campaign write, chunk and index: brand guidelines, the past 12 months' campaign results (what worked, what flopped, with numbers), the client's product sheets, their compliance / legal disclaimers, the ICP definition, and the client's own words from the last 3 strategy calls (transcripts, lightly edited).
   - Give each chunk a handle. The corpus is the agency's institutional memory for that account.
   - This is what lets a new AE inherit the account in an afternoon instead of a quarter — the corpus reads like a senior AE's brain, not like a wiki no one updates.
2. **Every deliverable retrieves first, then writes.**
   - A new landing page, a QBR deck, a social calendar — the agent runs the RETRIEVAL pass: pull the ICP chunk, the last 3 campaign results, the brand-voice rules, the compliance disclaimers.
   - It writes the deliverable with inline `[CITE:]` on every claim.
   - The strategist reviews the `RETRIEVED SOURCES` section first (30 seconds, cheap) — if the sources are right, the draft is 80% right. If the sources are wrong, the strategist fixes the SOURCE, not the prose, and the fix propagates to every future deliverable.
3. **Turn overrides into corpus updates.**
   - A HITL gate (CARD-13) amends a pricing claim: "it's $299 not $249, the $249 was the old tier."
   - The agent updates the pricing chunk, re-embeds, and logs it with the override reason.
   - Next quarter: the agent cites the corrected chunk and the strategist never re-teaches the price. The corpus grows wiser with every campaign, and the agency's pricing / compliance / brand rules become a compounding asset, not a per-project re-education.

## 7. Chain with
- **Planning** (CARD-06): the plan's INITIAL STATE should be RAG-grounded — the budget, the assets on hand, the prior-campaign history all come from the corpus, not memory.
- **Human-in-the-Loop** (CARD-13): a HITL gate is far easier to approve when the Approval Contract includes the `RETRIEVED SOURCES` that grounded the proposal. The human judges the evidence, not just the claim.
- **Reflection** (CARD-04): when a RAG-grounded answer is wrong (stale chunk, thin corpus), reflection re-runs the query with a different angle and reports which chunk(s) were the culprit.
- **Memory Management** (CARD-08): the RAG corpus IS the long-term memory for the account. New client facts learned in a session get appended to the corpus — memory management is the write-path, RAG is the read-path.
- **Tool Use / Function Calling** (CARD-05): retrieval is a tool call (`retrieve(query, top_k)`), not a magic step — the agent decides when and how much to retrieve via the same function-calling discipline.
- **Multi-Agent Collaboration** (CARD-07): one agent maintains the corpus (the "librarian"), the other agents retrieve from it — separating index stewardship from consumption keeps the retrieval path clean.
- **Inter-Agent Communication (A2A)** (CARD-15): agents in different frameworks / vendors can share the same corpus over A2A — the client corpus becomes a shared artifact that the agency's internal orchestrator and the client's systems both read from.
- **Goal Setting & Monitoring** (CARD-11): a monitor agent can watch the corpus for staleness (freshness SLAs per chunk class) and trigger a re-retrieval + re-verification when thresholds are crossed.
