---
name: Tool Use / Function Calling
description: Agents call APIs, CRMs, tools to act.
---
# Pattern: Tool Use (Function Calling)

## 1. One-line summary

Give the model a named, JSON-described toolbox (APIs, DB queries, code exec, other agents) and let it decide when to act on behalf of the user — the pattern that turns text generation into real-world action: CRM writes, ad spend queries, sends, runs.

## 2. When to use

- The answer needs live data the model can't know: campaign metrics, inventory, price, order status, CRM state.
- The output is an ACTION not a text: send email, post to scheduler, write a CRM record, trigger a render/deploy.
- You do the same lookup repeatedly by hand and it's mechanical enough to trust a tool call (source: information retrieval, DB/API interaction, calculations, comms, code exec — the five canonical use cases).
- Precision matters: arithmetic, percentages, ROI math — never trust a token stream with a calculator.
- You want the agent to orchestrate other agents ("tool" = a request to a specialized analyst agent), not just functions.

## 3. Mechanism

1. **Tool definition.** For each capability, write a machine description: name, purpose, typed parameters with human descriptions. This is the contract — the model calls what you described, so vague descriptions produce vague calls. (Source: function purpose + name + parameters + types + descriptions.)
2. **Decision.** The model receives the request + the tool catalog and decides whether calling a tool is necessary at all. "What's in our Q3 plan?" with a CRM tool → call. "Give me 10 headline ideas" → no call. The model must be allowed to answer without calling.
3. **Function call generation.** If a tool is needed, the model emits structured output (JSON) naming the tool and extracting the arguments from the user's request. This is where extraction lives: "check stock on the sneaker we discussed" → `product_id` from context, not a guess.
4. **Execution.** The orchestration layer intercepts the structured output, resolves the tool, executes it with the arguments. The model never executes — it only decides. Keep a hard allowlist of tools per agent so the blast radius is bounded.
5. **Observation.** The tool result flows back into the model's context as new material to reason over. Truncate/shape big payloads before they hit the model — a 40k-token CRM dump buries the answer.
6. **Processing / next step.** The model either composes the final answer from the observation, or chains to the next tool (stock API → calculator → response: the financial-agent flow). Each hop is a fresh decision at step 2.
7. **Tool-calling breadth** (source framing): a "tool" is not only a function — it can be an API endpoint, a database request, or an instruction to another specialized agent (e.g. delegate data analysis to an "analyst agent"). Design the catalog at that altitude; frameworks (LangChain, LangGraph, ADK) treat all three the same.

## 4. Canonical prompt template

One catalog, one decision prompt, one result-shaped prompt. Model-agnostic; the JSON shape is what the orchestrator parses.

```text
=== SYSTEM (every call) ===
You are the agency's operating agent. You can ANSWER from context, or ACT
using TOOLS below. Rules:
- Call a tool ONLY when the request needs live data or causes an effect.
- Extract arguments from the user's message + conversation context; never
  invent IDs, names, or amounts. If a required argument is missing, answer
  with the single question to fill it — do not guess, do not call with blanks.
- After a tool result: act on the data. If another tool is needed, call it
  next. When done, deliver the final answer in the client voice.
- Maximum {{max_hops, default 3}} tool calls per request. Then answer.

=== TOOL CATALOG (JSON, per agent) ===
[
  {
    "name": "crm_get_account",
    "description": "Fetch a client account record by exact account ID or email. Returns balance, plan, renewal date, owner.",
    "parameters": {
      "identifier": { "type": "string", "description": "Account ID (e.g. ACC-1042) or billing email" }
    }
  },
  {
    "name": "ads_metrics",
    "description": "Fetch spend/impressions/CTR by campaign for a date range in ISO format.",
    "parameters": {
      "campaign_id": { "type": "string", "description": "Campaign ID" },
      "from": { "type": "string", "description": "YYYY-MM-DD" },
      "to":   { "type": "string", "description": "YYYY-MM-DD" }
    }
  },
  {
    "name": "calc",
    "description": "Evaluate an arithmetic expression (numbers + + - * / % ^). Use for any math instead of computing it in prose.",
    "parameters": { "expression": { "type": "string", "description": "e.g. (1240 * 5) / 0.18" } }
  },
  {
    "name": "delegate_analyst",
    "description": "Hand a multi-step data analysis task to the analyst agent. Pass the full task + the data already fetched.",
    "parameters": { "task": { "type": "string", "description": "Self-contained task description" } }
  }
]

=== USER REQUEST ===
{{user_message}}        # e.g. "Is ACC-1042 renewal in 30 days, and is Q3 spend on fire?"

=== MODEL OUTPUT (structured) ===
{
  "tool": "crm_get_account",
  "arguments": { "identifier": "ACC-1042" },
  "reason": "renewal date is live CRM state"
}

=== AFTER OBSERVATION ===
You are the agency's operating agent. A tool returned the data below.
Answer the original request in the client voice. Use exact numbers.
If the math is non-trivial, call `calc` before answering.

TOOL RESULT:
{{tool_output}}

Original request:
{{user_message}}
```

## 5. Failure modes & anti-patterns

| Failure | Signal | Fix |
|---|---|---|
| Vague tool description → wrong tool or wrong args | Model calls `ads_metrics` with a date range when it meant "this month" | Descriptions spell out units, formats, and examples; parameters carry `description` fields — the catalog IS the prompt |
| Invented arguments | Calls `crm_get_account` with `ACC-XXXX` or a hallucinated campaign ID | "Never invent IDs/amounts; ask the single question to fill the gap; do not call with blanks" (already in system prompt) |
| Call-when-it-shouldn't | Tool-fires on pure-creative asks ("write 10 headlines") | The model must be ALLOWED to answer without calling — explicit "ANSWER or ACT" framing at step 2 |
| Argument extraction errors | "The sneaker we discussed" passed as a literal product name | Pass conversation context into the call-generation prompt; prefer IDs, resolve names→IDs with a lookup tool first |
| Tool result swamps context | 40k-token DB dump buried under the answer | Shape/truncate payloads at execution time (step 5): return the fields the question needs, top-N rows, not `SELECT *` |
| Infinite tool loops | Hop 5, 6, 7 — model pinging metrics repeatedly | Hard `max_hops` (default 3) in the system prompt; orchestrator enforces, not the model |
| Trusting model math | "Roughly a 32% uplift" that's actually 27% | Route all arithmetic through the `calc` tool; never let prose do the calculation |
| Uncataloged capability | Model improvises a curl-style "I'll run this SQL" | Only tools in the allowlist exist; everything else degrades to a question to the user. Bound the blast radius with the per-agent allowlist |

## 6. Marketing/agency recipe (3-step concrete)

1. **Catalog your agency's surface.** Write the JSON catalog for the five things an account team repeats daily: `crm_get_account`, `ads_metrics`, `calc`, `schedule_post`, `crm_add_note` (or `delegate_analyst` for multi-step analysis). Descriptions with units + examples — this file IS the agent's job description.
2. **One agent per surface, one allowlist.** Operator agent (CRM + metrics + calc) for client ops. Creator agent (schedule_post) for content. Keep them separate: a copy session shouldn't hold a spend API. That is the least-privilege move without a guardrails framework.
3. **Stand up the loop in one afternoon.** `lib/ask()` already routes LLM calls; add the parse-execute-feedback loop from the mechanism (steps 2–6) around it: parse the structured output → execute → append observation → re-prompt → answer. Ship it on one real surface first — "ACC-{{id}} renewal + Q3 spend in one sentence" — and log every call (tool, args, result, final answer). That call log is your eval suite for the whole pattern.

## 7. Chain with (adjacent patterns)

- **CARD-01 Prompt Chaining** → Tool Use: chaining composes text-to-text stages; Tool Use inserts real-world side effects (a write, a send, a query) between stages. The tool call is the stage whose input is not a model output but a database row.
- **CARD-02 Routing** → Tool Use: the router decides which specialist agent (and therefore which tool allowlist) sees the request. Route → surface → catalog is the cleanest permission model you can build without a framework.
- **Tool Use + CARD-03 Parallelization**: fan out independent tool calls (metrics for 5 campaigns) in parallel, merge the observations, one LLM pass summarizes. Parallel calls, serial reasoning — the standard metrics-digest shape.
- **Tool Use + CARD-04 Reflection**: the critic's verdict feeds a tool (`crm_add_note`, log persist) so the quality loop leaves a durable trace; conversely, Reflection can judge the agent's tool-call log itself ("did it call the right tools with the right args?").
- **Tool Use → ReAct (Ch. 17, source index)**: the canonical alternation of think → act → observe. Tool Use is the act/observe half; pair with reasoning-stage prompts for multi-hop decisions.
- **Tool Use → MCP (Ch. 10, source index)**: Model Context Protocol as the next-level catalog standard — the JSON tool descriptions in step 1 are already 90% MCP-shaped; migrate the agency catalog when the ecosystem catches up.
