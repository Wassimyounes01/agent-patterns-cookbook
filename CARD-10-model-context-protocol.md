---
name: model-context-protocol
description: Standard MCP servers: tools, resources, prompts
---
# Pattern: Model Context Protocol (MCP)

## 1. One-line summary
Wrap your systems in MCP servers — the open client-server standard that exposes tools, resources, and prompts as a uniform, agent-friendly interface any LLM host can discover and call — instead of a custom integration per model.

## 2. When to use
- You want one integration to serve every agent/host you run — any model, any IDE, your own orchestrator — instead of N bespoke tool wrappers.
- You're wrapping legacy systems (CRM, ad platforms, ticketing, doc stores) into the agentic stack without rewriting them.
- You need dynamic tool discovery — the agent asks "what can this system do?" rather than being told a static list.
- You're standing up multi-agent: each agent gets a scoped set of MCP servers, so tool ownership is enforced at the protocol level, not the prompt level.
- Do NOT use MCP to slap a dumb wrapper on a legacy API the agent can't actually use — MCP standardizes the connection, not the underlying data (below).
- You're hiring in "agents" not "integrations": a capability ships once and becomes usable by every host you run — the integration is a product, not a one-off.

## 3. Mechanism
1. **Adopt the client-server model.** MCP *server* = the capability side: exposes Tools (actions), Resources (readable data), and Prompt templates. MCP *client* = the LLM host / agent that consumes them. One server, many clients — that's the decoupling that matters.
2. **Expose three primitives, deliberately:**
   - *Tools*: verbs — `create_campaign`, `pull_ad_performance`, `schedule_post`. Each with a tight schema + description an agent can read and act on.
   - *Resources*: nouns — read-only, URIs the agent can pull — `{client}/brand.md`, `{campaign}/performance.csv`. These are the "context" in Model Context Protocol.
   - *Prompt templates*: reusable interaction scaffolds the host can offer — `new-campaign-brief`, `weekly-recap`.
3. **Design the API for the non-deterministic consumer.** The source's core warning: an agent doesn't magically replace deterministic workflows — it needs stronger deterministic support. Give it filtering, sorting, pagination, batch ops. A ticketing API that only returns one full ticket at a time makes "summarize high-priority tickets" slow and bad at volume; a filterable/sortable API makes it trivial. Wrap, but also *upgrade*.
4. **Make the data format agent-readable, or it's decoration.** An MCP server over a doc store that hands back PDF bytes is nearly useless if the agent can't parse PDFs. Return Markdown/text where possible. The contract guarantees the connection, not the payload's fitness.
5. **Prefer MCP over per-provider function calling when you need interoperability or reuse.** Function calling = proprietary, one-to-one, conversation-scoped, vendor-specific. MCP = open, standardized, client-server, dynamically discoverable, reusable across hosts and workflows. If you're building for one model today, function calling is fine; if you're building the agency's stack, MCP.
6. **Enforce least privilege at the server boundary.** Scope servers per agent: the scheduler-agent only mounts the calendar/MCP server, the analyst only gets analytics. A crashed or mis-prompted agent can't touch what it can't see.
7. **Version and audit the servers.** Every tool is a capability an agent can invoke autonomously — treat tool schemas like an API you own: version them, document breaking changes, log calls. Jailbreak-first orchestration means the agents WILL push on the edges; the server boundary is where you hold the line.
8. **Design tool names + descriptions the way you'd write an ad: for comprehension, not completeness.** The agent chooses a tool by reading its name and description before it reads the schema. "get_data" is a coin the agent can't read; "pull_ad_performance_by_campaign" is. A bad description is the #1 cause of wrong-tool-choice, and it's the one failure you can fix without touching the backend.
9. **Fail loud, return shapes.** A tool that errors with a one-token string ("oops") forces the agent to guess. Return structured errors: what failed, which argument, what to try instead. Agents recover well from clear failures and spin from vague ones.
10. **Treat MCP as the agency's public API surface.** Internal naming, versions, deprecation policy — all of it matters. A half-managed MCP fleet is a half-managed agency: agents improvise around the gaps, and the improvisations land in client deliverables.
11. **Keep servers lean and domain-pure.** One server, one domain (the CRM server knows clients, not impressions). Cross-domain work is the agent's job, not the server's — a server that half-does two domains is a source of wrong-tool-choice at scale.

## 4. Canonical prompt template
```text
BUILD AN MCP SERVER — spec it before you code it.

SYSTEM: {crm | ad platform | doc store | ...}
AGENTS WHO WILL MOUNT IT: {planner | researcher | writer | scheduler}

1. TOOLS (verbs) — each: name, one-line description, input schema, output shape.
   For every legacy read, add: filter, sort, pagination, batch. (Do not
   expose "get-one-at-a-time" as the primary tool if a queryable one can exist.)
   - {tool_1}: ...
   - {tool_2}: ...

2. RESOURCES (nouns, read-only, URI-addressed):
   - {client}/brand.md          → Markdown, not raw file bytes
   - {campaign}/performance.csv → pre-filtered, agent-readable
   RULE: prefer text/Markdown/JSON over binary (PDF, images) unless the
   consuming agent demonstrably parses it.

3. PROMPT TEMPLATES (reusable scaffolds): {brief_template}, {recap_template}

4. PRIVILEGE: which agent mounts this server read-only vs read-write?
   Least-privilege default. List the exceptions with a reason.

5. VERSION + AUDIT: version this as v0.{n}; log every call with
   {agent_id, tool, args, ts, result_status}.

ACCEPTANCE (agent must be able to, with no extra context):
- Discover what this server offers (dynamic listing works).
- Complete {one real task} using ONLY this server's tools.
- The above task returns text the agent can reason over directly.
- A second, adversarial agent (different model/host) mounts it cold
  and completes the same task within acceptable cost. If it can't,
  your descriptions are too host-specific.
Fail any = the server isn't agent-ready. Wrap ≠ done.

TOOL HYGIENE (per tool):
- Name = verb + object + qualifier (pull_ad_performance_by_campaign, not get_data).
- Description = one line an agent can act on at choice time; include the ONE
  case it should NOT be used for.
- Errors = structured: what failed, which arg, suggested fix.
Return shapes agents can chain without a human translating are the whole point.
```

## 5. Failure modes & anti-patterns
| Failure | Signal | Fix |
|---|---|---|
| Dumb legacy wrapper | Agent slow/bad at volume; tool = "get_item(id) one at a time" | Add filter/sort/pagination/batch; upgrade the API, don't just wrap it |
| Unreadable payloads | Tools return PDFs/bytes/images the agent then fails to parse | Return text/Markdown/JSON by default; binary only if the agent parses it |
| Function-calling lock-in | Custom tool code per model; can't reuse across hosts | Move to MCP servers — open standard, dynamic discovery, host-agnostic |
| Tool sprawl | Agent overwhelmed by 60 tools, picks the wrong one | Scope servers per agent (least privilege); group by domain; cap tools visible per task |
| No-call auditability | "Which agent, which tool, when?" — can't answer | Log every call: agent, tool, args, timestamp, status; treat tools like a public API |
| Over-reliance on MCP | Assuming the standard fixes a bad underlying API | Remember: MCP guarantees the connection, not payload fitness — design the data layer for the agent |
| Vague tool names/descriptions | Agent picks the wrong tool, or hedges instead of acting | Name = verb+object; description = one line an agent can act on; state when NOT to use it |
| Error-free silence | Tool returns "oops" or an opaque 500; agent retries blindly | Structured errors: what failed, which arg, what to try instead |
| Server sprawl | 15 overlapping servers; agent picks a near-miss tool | One domain per server; retire near-duplicates; version + deprecate like a real API |

## 6. Marketing/agency recipe (3-step)
1. **MCP-ize the agency's backbone.** One MCP server each for: the CRM (clients, accounts), the analytics/ad platforms (performance pulls), the brand/asset store (brand docs, copy, media as Markdown), and the scheduler. Now every agent — the planner, the researcher, the writer, the critic — speaks to the same systems through the same interface. No more per-LLM glue code.
2. **Scope by role.** Planner mounts CRM+scheduler read, analytics read. Researcher mounts analytics + asset store read. Writer mounts asset store read + brand docs. Critic mounts brand checklist + analytics (to verify claims). Each agent sees only the servers its role needs — the least-privilege boundary that keeps a mis-prompted agent from writing to production ad accounts.
   - The scoping is a sales artifact, not just safety: "your data is only reachable by the systems that need it, and you can see which" is an easier trust pitch than any security whitepaper.
3. **Make it discoverable and auditable.** Agents list a server's tools at runtime (dynamic discovery) so a new capability (a new ad platform) becomes available to the whole fleet the day the server ships — no re-prompting everyone. And every tool call is logged (agent, tool, args, status) so when a campaign number is off, you can trace which agent called which tool with which args — the auditability that makes an agent-led agency defensible to a client.

## 7. Chain with
- **Tool Use**: MCP is the protocol-level generalization of function calling — same "agent acts on a tool" idea, but standardized, discoverable, and host-agnostic.
- **Multi-Agent Collaboration**: tool ownership per agent is enforced by server scoping — each agent mounts only its role's MCP servers.
- **Memory Management**: a memory store exposed as MCP resources (read) + tools (write) is the cleanest cross-agent memory substrate.
- **Learning & Adaptation**: the pair/feedback store and learning log are natural MCP resources — every agent can read the current baseline and append outcomes.
- **Knowledge Retrieval (RAG)**: MCP Resources are the delivery vehicle for RAG'd context — agent-readable, URI-addressed, scoped.
- **Goal Setting & Monitoring**: every performance pull the monitoring agent makes is an MCP tool call — the protocol is the handoff between "goal exists" and "data proves it."
- **Inter-Agent Communication (A2A)**: A2A is agents talking to agents; MCP is agents talking to systems — together they're the full agentic network layer.
