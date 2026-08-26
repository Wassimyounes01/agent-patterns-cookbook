---
name: multi-agent-collaboration
description: Specialized agents split, execute, merge
---
# Pattern: Multi-Agent Collaboration

## 1. One-line summary
Decompose one hard goal across distinct specialized agents — researcher, writer, critic — who communicate via a shared protocol and assemble a result no single agent could deliver alone.

## 2. When to use
- The task spans multiple domains: a campaign needs market research AND copy AND design AND scheduling — one prompt can't specialistize into all four.
- You need independent verification: a critic agent catches hallucinations and brand drift the creator won't see (creator-reviewer blindness).
- Throughput matters: parallel agents on different sub-problems beat a serial agent on long-horizon work.
- A hard deadline (client needs the deck in 2 days, not 6): parallel workers on domain slices is the only way the dates hold.
- You want fault isolation: one agent failing (bad search, tool crash) shouldn't sink the whole deliverable.
- Do NOT use for single-domain tasks — two "writers" debating a tweet is ceremony, not collaboration. Split only when the work has genuine domain boundaries.
- Do NOT use when agents must share one mutable context mid-turn — a handoff protocol works across steps, not inside a single reasoning chain. For that, stay single-agent with a long context.

## 3. Mechanism
1. **Decompose the objective into sub-problems with domain boundaries.** Bad: "agent A does half, agent B does half." Good: research agent → retrieval + synthesis; data agent → stats; writer agent → prose; each sub-problem has the tools/knowledge that agent uniquely needs.
2. **Give every agent a narrow role, a goal aligned to the whole, and a backstory that encodes judgment.** "You are a market researcher for B2B SaaS; you only output sourced findings." Backstories are how you keep agents in their lane.
3. **Standardize the inter-agent message format.** Every handoff = `{from, to, sub-task, inputs, expected output, deadline}`. Without a shared protocol, agents pass vibes. Define the handoff schema once, in the orchestrator prompt.
4. **Pick the topology deliberately:**
   - *Sequential handoff* (pipeline): researcher → writer → editor. Best for linear workflows.
   - *Parallel processing*: 3 researchers on 3 segments, combiner merges. Best for breadth + speed.
   - *Debate & consensus*: 2-3 agents argue a strategic question (pricing? positioning?), a judge picks. Best for high-stakes decisions.
   - *Hierarchical*: manager agent delegates dynamically to workers, synthesizes. Best when you don't know in advance which worker is needed.
   - *Critic-reviewer*: creator produces, critics score against a rubric (brand, compliance, correctness), creator revises. Best for quality gates.
5. **Assign tool ownership, not tool lists.** Each agent handles a group of tools the other agents can't use well — researcher owns search, scheduler owns the calendar API, designer owns image gen. One tool-rich god-agent is the anti-pattern.
6. **Route failures locally.** If a worker fails, the orchestrator retries/reschedules that worker — the rest of the pipeline is unaffected. This is the robustness dividend of the pattern.
7. **Synthesis is a named role, not a free step.** Someone (synthesizer agent or orchestrator) owns the merge: dedupe, resolve conflicts, enforce one voice. Parallel outputs concatenated ≠ collaboration output.
8. **Budget the collaboration.** Every extra agent is extra tokens, latency, and coordination cost. Default to the minimum agent set that covers all domains; add agents only for verification (critic) or parallelism. Budget is a hard line in the orchestrator prompt, not a suggestion.
9. **Keep shared state in artifacts, not conversations.** Agents communicate by writing to a shared artifact store (files, a ticket, the campaign folder) and referencing by id. Chatty message-passing between agent runs is the fragile path; id-referenced artifacts are the durable one. A crashed worker's work survives because it's a file, not a chat history.
10. **Name the terminator.** Every topology needs an explicit stop condition: "critic PASS", "judge decision issued", "all lanes merged + synthesis done". Open-ended "until it feels right" loops are how multi-agent runs eat the token budget alive.
11. **Log the collaboration, not just the result.** Orchestrator log: task → assigned worker → artifact id → status → cost. When the client asks "how did you decide the positioning?", the log IS the answer, and it's what makes the agency's multi-agent brain defensible.
12. **Escalate disagreement to a decision, not a draw.** Debate and critic topologies both end in a named judge with a rubric and a written verdict. If two agents disagree after max rounds, the judge's call stands — a tie-broken-by-silence deliverable never ships.

## 4. Canonical prompt template
```text
ORCHESTRATOR: You decompose the goal, assign sub-tasks, enforce the
handoff format, and own the final synthesis. You never do the specialist work
yourself.

GOAL: {goal}
BUDGET: max {n} agents in flight, {token_cap} total, {deadline}.

SUB-AGENTS (define each before dispatch):
- researcher:  owns {search tools}. Output: sourced findings, ≤ {k} bullets, each with URL.
- analyst:     owns {data/CRM tools}. Output: stats table + 3 implications.
- writer:      owns {brand voice doc}. Output: {deliverable} in brand voice, ≤ {k} words.
- critic:      owns {rubric}. Output: PASS/FAIL + line-specific issues. No rewrites.

HANDOFF FORMAT (mandatory, every message):
{from: "role", to: "role", sub_task: "...", inputs: [artifact_refs],
 expected_output: "...", deadline: "..."}

TOPOLOGY: sequential | parallel | debate | hierarchy | critic-reviewer
Choose: {topology}. Justify in one line.

SYNTHESIS RULES:
1. Dedupe; resolve conflicts by citing the rubric/criterion.
2. One voice, one audience, one CTA — the writer's rules win.
3. Any fact without a source in the synthesis is flagged [UNVERIFIED].
4. Final output = the deliverable + a 5-line "what each agent contributed" audit.

FAILURE RULE: if a worker fails twice, reassign its sub-task; never silently drop it.

ARTIFACTS (shared state lives in files, not chat):
- Artifacts land in {artifact_store: e.g. campaigns/{campaign}/} and are referenced by id.
  Workers write artifacts; handoffs pass ids — never the content inline.
- Final deliverable + per-agent contribution audit land in the same store.

WORKER CONTRACT (every worker obeys):
- Read only the artifacts named in your handoff inputs.
- Write one named artifact; its path is in the handoff's expected_output.
- If a needed artifact is missing: emit MISSING_INPUT: {id} and stop. Do not improvise.

ORCHESTRATOR LOG (append-only, required):
[ts] task={id} worker={role} artifact={id_out} status={done|failed|reassigned} cost={tokens}

HANDOFF TEMPLATE (one per transition):
  task_id={id} | inputs=[artifact ids] | worker={role}
  brief={1 paragraph} | done_when={checkable clause} | deadline={date}

OUTPUT (on completion):
  1. The deliverable, artifact-stored.
  2. The 5-line contribution audit: per agent — input consumed, artifact produced, cost.
  3. Any handoff that FAILED and how it was reassigned (never silently dropped).
```

## 5. Failure modes & anti-patterns
| Failure | Signal | Fix |
|---|---|---|
| God-agent | One "do everything" role; handoffs never happen | Split by domain + tool ownership; orchestrator does no specialist work |
| Vibe handoff | Agents pass free paragraphs; merge is messy, contradictory | Enforce the structured handoff schema; synthesis rules reference it |
| Token blowup | 7 agents on a one-domain task, output worse than a prompt | Cap agent count per run; add agents only for verification or parallelism |
| Synthesis by concatenation | Final doc reads like 3 different authors | Synthesis is a named role with one-voice rules; writer rules win conflicts |
| Infinite debate | Agents agree-disagree-again for 5 rounds | Debate topology = fixed rounds (max 2) + judge agent with a decision rubric |
| Cascade failure | One flaky tool (search API down) sinks the whole deliverable | Route failures to the worker level; retry/reschedule sub-task, isolate the blast radius |
| Unverified facts | Final copy contains stats nobody sourced | Critic agent checks every number/claim against researcher artifacts; flag [UNVERIFIED] |
| Orchestrator does its own work | "I'll just write the copy myself…" — handoffs collapse into one giant agent | Orchestrator prompt: decompose, assign, synthesize ONLY; specialist work is delegated by rule |
| Chat-state collaboration | Work lost the moment a worker run ends; replay = re-run everything | Shared state in a referenced artifact store; handoffs pass ids, never inline content |
| Loop without terminator | "Keep going until it's good" — token budget evaporates, no verdict | Name the stop condition (critic PASS / judge verdict) in the topology config |

## 6. Marketing/agency recipe (3-step)
1. **Campaign build = pipeline topology.** Client brief → researcher agent (owns SERP/Reddit/competitor tools) → analyst agent (owns analytics/CRM) → writer agent (owns the brand voice doc) → critic agent (owns the client's brand checklist). Each handoff uses the schema above. Result: sourced strategy, data-backed angles, on-brand copy — assembled in one sitting, auditable at every seam.
   - Concretely: artifacts land in `campaigns/{campaign}/` — `findings.md`, `stats.md`, `copy_v1.md`, `critic_notes.md`, `final.md` — each referenced by id in the next handoff. Re-run any single worker (e.g. critic only) without re-running the chain.
2. **Debate topology for the hard calls.** "Should we reposition as premium or value?" — 2 strategist agents (one argues each) + 1 judge with the rubric (revenue model, audience evidence, competitor whitespace). You get a decision memo instead of a coin flip the client can't see the reasoning for.
   - Judge's memo IS client-ready: the two positions, the evidence each cites, the deciding criteria. That's the "strategic thinking" deliverable clients actually pay for — generated in one sitting.
3. **Critic-reviewer as the quality gate before client send.** Nothing ships without a PASS from the critic agent on the client's actual checklist (claims substantiated, disclaimers present, brand voice, CTA clarity). The critic outputs line-specific issues — the writer fixes exactly those — and the loop closes. This is how you kill "client found 11 typos" forever.

## 7. Chain with
- **Planning**: the planner emits the plan; multi-agent is the execution body — one agent per plan cluster is a clean decomposition.
- **Goal Setting & Monitoring**: the orchestrator's BUDGET block is goal state; the monitoring agent enforces it during execution.
- **Reflection**: the critic-reviewer topology is reflection applied across agents — a second set of eyes on first outputs.
- **Memory Management**: agent artifacts + the final synthesis get stored as working memory; next campaign's researcher starts from last time's findings.
- **Model Context Protocol (MCP)**: tool ownership per agent is realized by giving each agent only its MCP servers — protocol-level tool scoping, not prompt-level.
- **Routing**: the orchestrator's worker selection is a routing decision; the hierarchical topology is dynamic routing.
- **Planning**: the multi-agent body executes the plan's lanes — one topology per lane, orchestrated together.
- **Evaluation & Monitoring (LLM-as-a-Judge)**: the judge role in debate/critic topologies is exactly the LLM-as-a-Judge pattern — rubric in, verdict out.
