# Agent Patterns Cookbook

**18 reusable prompt cards for marketing, content and operations.** Pick a prompt card for the part of your work that keeps going wrong. Each card gives you wording to copy, an example to adapt and common mistakes to watch for.

## How do you turn one interview into a reliable launch email?

You need a launch email from an interview. Ask for three supported customer needs, turn those into a one-paragraph brief, then use that brief to write the email. If the draft promises a feature nobody mentioned, you can trace the claim back to the step that introduced it.

- **Organize an inbox** — Use [Routing](CARD-02-routing.md) to separate simple status questions from requests for new creative work. Give each group its own response instructions.
- **Review campaign copy** — Use [Reflection](CARD-04-Reflection.md) to score the first draft against the brief, identify a specific miss and rewrite it before review.

> [!TIP]
> Open [Prompt Chaining](CARD-01-prompt-chaining.md), copy the template and replace its placeholders with a short piece of your own source material.

Each step means another request to your assistant. A single headline edit may need only one prompt.

## Build a visitor guide without losing a venue restriction

One broad request for a visitor guide can bury a parking exception in a polished paragraph. A second prompt asking for a rewrite may lose it again.

**Worked example** — Use the Parallelization card to split one venue brief into directions, parking and accessibility. Give each writer the same two-sentence limit and ask for one source detail. Merge the three answers under separate headings. If the brief says parking closes at six and the event ends at eight, the finished guide should highlight that two-hour gap.

**What you gain** — Read each section against its source before merging. A parking correction then needs one focused rewrite and a final consistency check.

**When to keep it simple** — For a short announcement, use a single prompt. The cards provide templates and you run the conversations.

[Compare related tools](../../../genesis-suite/blob/codex/initial-release/TOOLS.md) · [Test against your current workflow](../../../genesis-suite/blob/codex/initial-release/WORKFLOWS.md)

## What's inside

Every card follows the same 7-section shape:

1. **What this pattern does** — one-sentence mechanic
2. **When to use** — the decision triggers
3. **The mechanism** — numbered steps that make it work
4. **Canonical prompt template** — copy-paste block, variable slots marked
5. **Failure modes** — table of how it breaks and the fix
6. **Marketing/agency recipe** — 3-step client-ready workflow
7. **Cross-chains** — which other cards to layer with it

## Quick start

```
1. Pick a card by TASK SHAPE, not by name:
   - dependency chain of artifacts      → CARD-01 (Prompt Chaining)
   - triage many different asks         → CARD-02 (Routing)
   - many independent pieces            → CARD-03 (Parallelization)
   - client-critical deliverable        → CARD-04 + CARD-18 + CARD-19, in that order
2. Compose 2–4 patterns, don't pick one.
3. Drop the card's "Marketing/agency recipe" straight into a brief.
```

## The cards

| # | Card | Pattern | One-liner |
|---|------|---------|-----------|
| 01 | [Prompt Chaining](CARD-01-prompt-chaining.md) | Prompt Chaining | Serial steps where each output feeds the next |
| 02 | [Routing](CARD-02-routing.md) | Routing | Classify the ask, then dispatch to the right path |
| 03 | [Parallelization](CARD-03-parallelization.md) | Parallelization | N self-contained branches + 1 fan-in merge |
| 04 | [Reflection](CARD-04-Reflection.md) | Reflection | Critique → revise loop before delivery |
| 05 | [Tool Use](CARD-05-Tool-Use-Function-Calling.md) | Tool Use | Ground answers in real tool output, not memory |
| 06 | [Planning](CARD-06-planning.md) | Planning | Decompose first; execute against the plan |
| 07 | [Multi-Agent](CARD-07-multi-agent-collaboration.md) | Multi-Agent | Specialist roles with explicit handoffs |
| 08 | [Memory](CARD-08-memory-management.md) | Memory | Write what must survive; read it back before acting |
| 09 | [Learning](CARD-09-learning-adaptation.md) | Learning & Adaptation | Feed outcomes back into the next prompt |
| 10 | [MCP](CARD-10-model-context-protocol.md) | MCP | Standard tool/context wiring across harnesses |
| 11 | [Goal Monitoring](CARD-11-goal-setting-monitoring.md) | Goal Setting & Monitoring | Testable goal clauses + a monitor that reports drift |
| 12 | [Exception Handling](CARD-12-exception-handling-recovery.md) | Exception Handling | Detect → degrade → recover → escalate, in order |
| 13 | [Human-in-the-Loop](CARD-13-human-in-the-loop.md) | Human-in-the-Loop | Named escalation points, not "ask the user" |
| 14 | [RAG](CARD-14-knowledge-retrieval-rag.md) | Knowledge Retrieval | Retrieve the doc, cite the span, answer only from it |
| 17 | [Reasoning](CARD-17-reasoning-techniques.md) | Reasoning Techniques | CoT / self-consistency when the step is the risk |
| 18 | [Guardrails](CARD-18-guardrails-safety.md) | Guardrails & Safety | Constraints enforced around the model, not hoped for |
| 19 | [Evaluation](CARD-19-evaluation-monitoring.md) | Evaluation & Monitoring | Eval set first; judge every change against it |
| 20 | [Prioritization](CARD-20-prioritization.md) | Prioritization & Trade-offs | Rank the asks; execute in order; name the cuts |

**Full index** with verification notes: [COOKBOOK-INDEX.md](COOKBOOK-INDEX.md)

## License

MIT (see [LICENSE](LICENSE)).
