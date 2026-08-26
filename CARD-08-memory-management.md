---
name: memory-management
description: Scope, store, and recall agent memory well
---
# Pattern: Memory Management

## 1. One-line summary
Give the agent the right memory in the right scope — short-term for the task, long-term for the relationship, procedural for the craft — and a recall discipline that keeps old junk from poisoning new work.

## 2. When to use
- The same agent works across sessions: a client's voice, preferences, and open promises must survive between calls.
- An agent is repeating the same mistakes — it has no procedural memory of "what broke last time."
- Context is bloating: every prompt re-feeds the whole history, and quality + cost degrade as the window fills.
- You're running multi-agent: shared working memory is what makes handoffs coherent instead of copy-paste chaos.
- Do NOT memory-ize everything — a lookup table of static facts belongs in a file/doc, not in the agent's recall loop. Memory is for things that change, matter, or were learned.

- You want the agency's institutional knowledge to survive model swaps, provider changes, and staff turnover — memory is the decoupling layer.

## 3. Mechanism
1. **Split memory into three scopes deliberately:**
   - *Short-term (session/working)*: live context of the current task — brief, decisions made, in-flight artifacts. Dies at task end (or gets promoted if it earns long-term).
   - *Long-term (episodic + semantic)*: client facts, preferences, history, brand rules. Persists across sessions, keyed by client/project.
   - *Procedural memory*: learned procedures — "how we actually ship a launch," which tool calls failed, which prompt shape worked. This is the agent's craft, and it's the highest-leverage store.
2. **Write memory on reflection, not on every turn.** Append after meaningful events: decision made, client preference revealed, tool failed, output rejected. One line, timestamped, with a trigger — "client rejected pastel palette twice → brand rule: high-contrast only."
3. **Scope memory to entities.** Key by client, project, or domain. Recalling "every client ever" during a pitch is noise; recalling "Client X: voice = dry wit, banned words = 'synergy'" is signal.
4. **Recall is a query, not a dump.** Before acting, retrieve the top-k relevant memories for the current task (vector/RAG or keyword) and inject those — never the full store. This is what keeps context budget sane and quality high.
5. **Promote with intent, prune with rules.** A short-term insight that recurs 2-3 times gets promoted to long-term (it's a pattern now). Anything contradicted by a newer, dated fact gets superseded — keep the superseded line for audit, mark it stale.
6. **Separate the store from the model.** InMemoryMemoryService is fine for dev; production memory lives in a real store (DB, vector index, files) so it survives restarts and is inspectable. An agent only as smart as the recall it can guarantee.
7. **Make memory auditable.** Every stored line: `{id, scope, entity, fact, source, date, superseded_by?}`. When the agent gets it wrong, you can find WHERE the bad fact came from and fix the source — not just re-prompt.
8. **Guard against memory poisoning.** Client-stated facts are claims, not truth — store with their source. Never let a hallucinated "memory" cite-back into future generations as established fact. Date every fact; prefer newest.
9. **Budget memory like context.** A 500-line memory file injected wholesale is context tax. Enforce top-k recall, per-entity caps, and periodic summarization ("compress 100 client notes into 10 durable rules").
10. **Recall is a first act, not an afterthought.** The run sequence is: recall → draft → write-back. An agent that drafts first and "reminds later" produces work that contradicts stored preferences; a recalled preference is a constraint from the first token out.
11. **Version the memory store like code.** Superseded lines stay, dated and marked. You can always read back "what did we believe on 2026-03-14?" — critical when a client disputes a decision six months later. That's not archival ceremony; it's the agency's evidence trail.
12. **Memory is a permissioned surface.** In a multi-agent stack, each agent gets write access only to the scopes its role owns (the writer writes voice-preference memories, the scheduler writes timeline memories) — the same least-privilege logic as tool ownership.
13. **Watch for the 3 classic memory smells:** (a) *noise* — storing restatements ("we discussed the brief") instead of decisions; (b) *staleness* — facts past their relevance window still ranking top; (c) *contradiction* — two live lines disagreeing for the same entity and key. A weekly prune pass should surface and resolve all three.

## 4. Canonical prompt template
```text
MEMORY PROTOCOL — you have three stores. Use them explicitly.

ROLES:
- SHORT-TERM (this task): brief, decisions made, artifacts in flight.
  Clear on task end unless promoted.
- LONG-TERM (persistent): client facts, preferences, brand rules, history.
  Key: entity={client|project}. Only append on meaningful events.
- PROCEDURAL (craft): how we ship, what failed, which prompts/tools worked.

RECALL RULE (before acting):
1. Retrieve top-5 memories for entity={entity}, task={task}.
2. Inject only those. Quote them by id when they influence output.
3. If a recalled fact is contradicted by new input, prefer the newer,
   date it, mark the old one superseded — do not delete silently.

WRITE RULE (after acting):
Append lines in this format only:
  [scope] entity={entity} | fact={one line} | source={who/what said it}
   date={yyyy-mm-dd} | superseded_by={id|none}
Triggers to write: decision made, preference revealed, tool failed,
output rejected by human. NOT a write: routine success, restatement.

PROMOTION RULE: a SHORT-TERM fact that recurs ≥2x in a different session
→ propose promotion to LONG-TERM with a 1-line justification.

PRUNE RULE (weekly): compress >50 LONG-TERM lines for one entity into
≤10 durable rules; drop PROCEDURAL steps that still work as written
(they belong in the skill), keep the ones that had to change.
Smell check: report any (a) restatement lines, (b) lines > {n} weeks old
with no recent use, (c) conflicting live lines per entity — and resolve
each by supersede or delete-with-reason.

AUDIT HOOK:
- When a human corrects a fact: find the memory line that caused it
  (quote its id), supersede it with the corrected line, write the new
  source. A correction with no memory line attached was not really fixed.

ANTI-POISONING:
- Every fact carries a source. Unattributed = provisional.
- Never cite a memory back as a fact in client-facing copy without
  marking it "per our records" so the client can confirm.

OUTPUT CONTRACT for every run:
- Recall trace: the memory ids you injected, before your answer.
- Write-back: the new/updated memory lines, after your answer.
No trace, no write-back = the run did not participate in memory.
```

## 5. Failure modes & anti-patterns
| Failure | Signal | Fix |
|---|---|---|
| Memory dump | Every prompt re-feeds the whole history; cost/quality degrade with length | Top-k recall per entity; separate store from context window |
| Memory amnesia | Agent re-asks the same questions each session; repeats past mistakes | Scope-3 stores; write on reflection triggers; recall before act |
| Poisoned memory | Stale or hallucinated "fact" cited back into new work as truth | Source + date every line; newer supersedes older, marked not deleted |
| In-memory-only store | Works in dev, forgets everything after restart | Move to a durable store (DB/vector/file); make it inspectable |
| No recall discipline | Agent "remembers" but acts like it doesn't — outputs ignore the recall | Require: quote memory ids when they influence the output |
| Procedural memory rot | The agent re-derives the same 10-step process every time | Promote repeated procedures into skills/procedural store; recall them by name |
| Cross-client bleed | Client A's banned words show up in Client B's copy | Key memory by entity; retrieve scoped, never global |
| Correction without memory | Client fixes a fact, agent repeats it next session | Every correction must attach to a superseded memory line — no line, no fix |
| Write-everything noise | Restatements ("we discussed X") dilute the real decisions | Write-triggers only: decision, preference, failure, rejection — nothing else |
| Recall without citation | Agent uses memories but you can't see which ones shaped the answer | Output contract: list injected memory ids before the answer — no trace, no contribution |
| Memory as chat log | The store is a transcript, not a record — nothing keyed, nothing reusable | Enforce schema {id, scope, entity, fact, source, date}; unkeyed lines are drafts, not memory |

## 6. Marketing/agency recipe (3-step)
1. **Client memory file as the source of truth.** Per client: brand rules, voice, banned words, past campaigns, what got rejected and WHY, open commitments. Store in `memory/client/{slug}/brand.md` + `decisions.jsonl`. Every new session's first act = top-k recall for that client BEFORE any output. This is the difference between a junior who re-onboard every time and a senior partner.
2. **Procedural memory = the agency playbook.** After each campaign, the reflection step appends: what shipped, what took 3x longer than planned, which prompt shape nailed the copy, which tool call flaked. Next campaign's planner agent recalls the playbook — the agency's craft compounds instead of resetting.
3. **Supersede, don't delete, and audit on every correction.** When a client says "we don't use that phrase anymore," supersede the old brand-rule line with the new dated one and keep the old for audit. When the agent gets a fact wrong mid-pitch, you can trace it to a specific memory line, a specific source, a specific date — fix the source, not just the sentence. Auditability is the agency's insurance.
   - In the pitch, that's leverage: "six months ago you said X, here's the line, here's the date. What do we do?" That's the agency memory a client can't get from a new account manager.
   - Run the whole memory file through the same review as the plan: at renewal, show the client their own stored brand rules and open commitments, and let them correct the record in one sitting. A client who watches their agency's memory file be audited trusts the agency — and the corrections become the next year's ground truth.

## 7. Chain with

## 7. Chain with
- **Planning**: the planner recalls procedural memory (past campaign plans + what broke) to start the new plan informed — planning without memory amnesia.
- **Reflection**: reflection is the WRITE trigger — after each task, the agent distills what to persist.
- **Multi-Agent Collaboration**: shared working memory is the substrate for clean handoffs; the synthesizer reads it, the workers write to it.
- **Model Context Protocol (MCP)**: a memory store exposed as an MCP server (resource + read/write tools) is the cleanest way to give ANY agent consistent recall — protocol-level memory.
- **Learning & Adaptation**: memory is the substrate adaptation runs on — the agent gets smarter by having durable, queryable experience to learn from.
- **Reflection**: the per-task write step — the agent distills this run into memory before it ends.
- **Routing**: memory is the input that makes routing better — "this client's history favors the analyst lane first."
- **Planning**: the plan's INITIAL STATE should be augmented by a memory-recall step 0 — before the agent states the world, it states what it already knows about this client and this campaign type.
