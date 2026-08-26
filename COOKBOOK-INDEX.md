# Agentic Design Patterns — Cookbook Index

**Source:** `Agentic_Design_Patterns.pdf` (20 MB, 21-chapter reference) — mined 2026-08-26.
**Cards:** 18 cards, curated for direct use — each a directly-usable prompt card (not theory).
**Verification:** 2026-08-26 — all cards audited: 7-section structure, description ≤50 chars,
canonical prompt template in a code block, failure-mode table, agency recipe, cross-chains.
CARD-03 header gap fixed 2026-08-26 (`## 4. Canonical prompt template` + `## 3.5` confirmed).

| # | Card (file) | Pattern | One-liner |
|---|-------------|---------|-----------|
| 01 | CARD-01-prompt-chaining | Prompt Chaining | Serial steps where each output feeds the next |
| 02 | CARD-02-routing | Routing | Classify the ask, then dispatch to the right path |
| 03 | CARD-03-parallelization | Parallelization | N self-contained branches + 1 fan-in merge |
| 04 | CARD-04-Reflection | Reflection | Critique → revise loop before delivery |
| 05 | CARD-05-Tool-Use-Function-Calling | Tool Use | Ground answers in real tool output, not memory |
| 06 | CARD-06-planning | Planning | Decompose first; execute against the plan |
| 07 | CARD-07-multi-agent-collaboration | Multi-Agent | Specialist roles with explicit handoffs |
| 08 | CARD-08-memory-management | Memory | Write what must survive; read it back before acting |
| 09 | CARD-09-learning-adaptation | Learning & Adaptation | Feed outcomes back into the next prompt |
| 10 | CARD-10-model-context-protocol | MCP | Standard tool/context wiring across harnesses |
| 11 | CARD-11-goal-setting-monitoring | Goal Setting & Monitoring | Testable goal clauses + a monitor that reports drift |
| 12 | CARD-12-exception-handling-recovery | Exception Handling | Detect → degrade → recover → escalate, in order |
| 13 | CARD-13-human-in-the-loop | Human-in-the-Loop | Named escalation points, not "ask the user" |
| 14 | CARD-14-knowledge-retrieval-rag | Knowledge Retrieval (RAG) | Retrieve the doc, cite the span, answer only from it |
| 17 | CARD-17-reasoning-techniques | Reasoning Techniques | CoT / self-consistency when the step is the risk |
| 18 | CARD-18-guardrails-safety | Guardrails & Safety | Constraints enforced around the model, not hoped for |
| 19 | CARD-19-evaluation-monitoring | Evaluation & Monitoring | Eval set first; judge every change against it |
| 20 | CARD-20-prioritization | Prioritization & Trade-offs | Rank the asks; execute in order; name the cuts |

## How to use these cards

1. **Pick by task shape**, not by name: independent artifacts → 03; dependency chain → 01;
   client-critical deliverable → 04 + 18 + 19 in that order.
2. **Compose, don't pick one**: most real agency work is 2-4 patterns layered. The
   cross-pattern chains are at the bottom of each card.
3. **Each card's "6. Marketing/agency recipe"** is a 3-step client-ready workflow —
   drop it straight into a brief or an AGENTS.md layer.
