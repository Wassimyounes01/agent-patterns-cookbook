---
name: human-in-the-loop
description: Stop at consequence; human decides, agent encodes
---
# Pattern: Human-in-the-Loop (HITL)

## 1. One-line summary
Let the agent run free until a gate, then force a hard stop: the agent presents the consequence with full context, waits for a human verdict, and encodes that verdict into the next step instead of re-deriving it.

## 2. When to use
- **Consequence is not reversible.** Sending a client email, publishing to social, committing ad spend, or writing to a CRM record — once it's out you can only apologize.
- **The decision is a taste call, not a fact call.** "Does this headline match the brand?" has no model that can settle it; a human does, in one tap.
- **Legal, privacy, or money is on the line.** GDPR phrasing, discount tiers, pricing claims, testimonial usage — the cost of a wrong guess is asymmetric and the human's yes is the liability transfer.
- **You want corrections to compound.** A human edit here is the cheapest fine-tuning you will ever get; without HITL the same mistake repeats every run and the account trains by attrition.
- **Ownership is split.** The client sees something (or the client's customer does) — the gate belongs to the highest-privilege human in the room, and the contract names them by role, not "a human."
- **Do NOT use when the action is cheap, reversible, and obviously correct.** Adding a tag, saving a draft, reformatting a table — each gate there is pure friction and slowly trains the human to rubber-stamp, which is worse than no gate at all.

## 3. Mechanism
1. **Draw the gate lines before the run starts.** Declare a 3-tier rule at the top of the prompt: TIER-0 (auto — internal drafts, file ops, search), TIER-1 (human-informed — pick from 3 options, no text edit needed), TIER-2 (human-decided — anything sent to a human outside the org, any number that changes money or a public claim). The gate list is fixed at intake; it is not renegotiated mid-run by the agent looking for an easy out.
2. **The agent runs wild inside its tier.** No mid-run approvals, no "should I proceed?" — the full-open posture. It explores, drafts, iterates, A/B-crafts, tests internally. The human is a bottleneck at declared gates only, not a supervisor of steps.
3. **At a gate, stop and emit an Approval Contract.** One structured block, not prose: `PROPOSAL` (the exact verbatim artifact or action), `REASON` (why this beats the alternative in one sentence), `REVERSIBILITY` (undo cost: free / moderate / high), `COST` (money/time/risk if it goes wrong), `ALTERNATIVES` (two runner-ups, one line each). The human must be able to decide in under 30 seconds — a contract they have to investigate is a contract that will be ignored.
4. **The human answers with a verdict plus an optional override.** `APPROVE`, `REJECT + <reason>`, or `AMEND: <text>`. The override is authoritative — the agent does NOT re-litigate it. "The copy is right, but I want the CTA to be 'Book the demo' not 'Get started'" is the end of the discussion; arguing it back is a defect.
5. **Encode the correction, don't just obey it.** Immediately after ANY override, write a one-line rule to the working memory: `LEARNED: client prefers verb-first CTAs; apply to all remaining copy for this account.` Every subsequent step consults the LEARNED ledger before producing copy. This is where HITL becomes compounding intelligence rather than mere blocking.
6. **Log every gate.** Timestamp, gate ID, proposal hash, verdict, override text, and the LEARNED line it produced. The log is the audit trail AND the source of future auto-approvals: when the same gate recurs in a similar context, the agent cites the log — `PREVIOUS: gate-14 verdict was AMEND "Book the demo"; applying same rule to {new line}. Override?` — and the human often just nods.
7. **Escalate on repeated rejection.** Same gate class rejected 2x in a session means the agent's judgment is miscalibrated there. The agent stops asking, and instead surfaces that class of action proactively at the start of the next similar task: `TWO REJECTIONS on {class} this session; I will surface every instance before drafting.` Humility, logged, is a strategy.
8. **Human-on-the-loop for steady-state.** For long-running watches (monitoring a launch, tracking a crisis thread), the human is not a gate at all — they are a dashboard. The agent streams state + anomalies; the human only intervenes on flagged items. Distinguish "approval gate" (blocking) from "supervision channel" (non-blocking) and use each where it fits.
9. **The final act is always a gate.** Whatever the deliverable, the last line before hand-off is an Approval Contract for the full outcome, even the trivial ones. "Done" is a claim, and claims need a human's yes — or they are just the agent talking to itself.
10. **Keep gate latency honest.** If gates will be answered later (overnight, next meeting), say so in the contract (`ANSWERED BY: ~18:00, else auto-hold`) and design the batch so one human session clears 5-10 gates, not 30 one-liners spread across a day.
11. **When in doubt about the tier, default UP.** A missed TIER-2 becomes a client escalation; a wrongly-escalated TIER-1 costs one round-trip. Asymmetric risk: over-gate a little, never under-gate.
12. **Record the context of the decision, not just the verdict.** The log line should capture the world-state at approval time (campaign phase, budget remaining, known risks). Six months later, "why was that variant approved?" is a context question, not a verdict question.

## 4. Canonical prompt template
```text
ROLE: You are {specialty} running in full-open mode.
You act without asking unless you hit a declared gate. No "should I?" chatter.

GATE LINES (fixed, do not renegotiate):
  TIER-0 AUTO:    {e.g. internal drafts, file ops, search, reformatting}
  TIER-1 INFORM:  {e.g. choosing among N options — present, then proceed on choice}
  TIER-2 GATE:    {e.g. external sends, any $, any public copy, CRM writes}

RUN RULES:
- Execute TIER-0 silently; show artifacts at end of each phase, not each step.
- At a TIER-2 gate, EMIT THE APPROVAL CONTRACT, then STOP:
    APPROVAL-GATE {gate_id of {total_expected}}
    PROPOSAL:      {exact text/action, verbatim — no "something like"}
    REASON:        {why this beats the alternative, 1 sentence}
    REVERSIBILITY: {undo cost: free / moderate / high}
    COST:          {money, time, or risk if it goes wrong}
    ALTERNATIVES:  {option B in one line, option C in one line}
    AWAITING:      APPROVE | REJECT + reason | AMEND: <text>
- Do NOT continue past the gate. Your next token after the contract is silence.

ON VERDICT:
- APPROVE → proceed to next step; cite gate_id as closed in the log.
- REJECT → do not re-draft the same thing. Restate the rejection in your own
           words, then offer 2 distinct directions that respect the stated reason.
- AMEND → the override text is authoritative. Write immediately:
           LEARNED: {one-line rule extracted from the override}
           Consult the LEARNED ledger before producing ANY subsequent artifact.

LOG (append after every gate):
  [gate_id | timestamp | verdict | override-text | learned-rule]

ESCALATION:
Any gate class rejected twice in this session → surface that class proactively
at the start of the next similar task, before any drafting begins.

FINAL:
Before declaring done, emit one last Approval Contract for the full deliverable.
Done = human APPROVE, never agent confidence.

# EXAMPLE (a gate in action — this is the shape, not the words):
Agent: APPROVAL-GATE 3 of 5
       PROPOSAL:    email subject "Q3 launch: your first 30 days" — body
                    verbatim below — send from {agency}@client.com to
                    marketing lead, asset v2.3 (hash a41f)
       REASON:      21% internal CTR in A/B vs 12% for runner-up
       REVERSIBILITY: high (client-visible)
       COST:        re-send cost + brand trust
       ALTERNATIVES: B = "What's new this quarter"; C = "Your launch starts Friday"
       AWAITING:    APPROVE | REJECT + reason | AMEND: <text>
Human: AMEND: subject → "Q3 launch: set up your first 30 days"
Agent: LEARNED: #7 client prefers action-named subjects (imperative + timebox).
       Citing #7 in all remaining subject lines.
```

## 5. Failure modes & anti-patterns
| Failure | Signal | Fix |
|---|---|---|
| Blanket approval gates | Agent asks "should I…?" inside TIER-0; human is clicking yes 20x in 10 minutes | Re-draw the tier lines at intake; gates only at declared TIER-2. Fewer gates, higher stakes. |
| Vague approval request | Contract says "the new email draft is ready" with no verbatim text | Require `PROPOSAL: <verbatim text or exact action>`. The human decides what they read, not what they imagine. |
| Rubber-stamp drift | Every verdict is APPROVE for a while, then a bad miss slips through because no one is reading anymore | Force `ALTERNATIVES` every time; if the human ever picks B over A, log the diff as LEARNED so the next run shows A and B with the preference visible. |
| Correction amnesia | Human amends copy in step 3; step 5 copy reverts to the pre-amend style | Mandate the `LEARNED:` line after every override; consult the ledger before producing any subsequent artifact; cite the rule ID in the next contract. |
| Approval-queue bottleneck | Agent sits at a gate overnight because no human is around | Add a TIER-1 "hold + notify" mode for non-urgent gates; or batch up to N low-cost actions into one contract for a single human session. |
| Post-hoc ratification | "I already sent it, just confirming" — the gate happened AFTER the action | The contract must be emitted BEFORE the action is taken; the verdict always precedes execution, never follows it. |
| Gate on the wrong thing | Human approves structure but the details are wrong, or vice versa | Match the gate to the decision type: gate creative taste on the copy, gate spend on the number, gate privacy on the PII fields. |
| Silent override | Agent hears "AMEND: X" but keeps generating as if Y | Treat AMEND as a hard stop: the next artifact must visibly contain X verbatim before any further work; cite the LEARNED ID. |
| Contract sprawl | Approval block is 40 lines of justification; human stops reading them | One-sentence `REASON`, one-line alternatives. If the justification needs paragraphs, the gate is doing the work of a planning task. |
| Gate shopping | Agent quietly reclassifies a TIER-2 action as TIER-1 to skip the human ("this is just an option pick") | The tier of the action is fixed by its CONSEQUENCE (who sees it, what it costs), not by how the agent frames it. Log the tier the agent claimed AND the tier the consequences imply. |
| Gate fatigue | Human approves 30 gates in an hour, then misses the one that mattered | Batch low-stakes gates into one contract (5-10 items, single verdict each); cap per-session gate count; escalate only the high-cost item as its own contract. |
| Approval without context | Contract says "send the proposal" but not to whom, from which account, with which version of the asset | `PROPOSAL` must include the full destination, the sender identity, and the exact artifact version/hash — the human approves a complete event, not an intention. |
| Verdict in a void | Human says APPROVE but the agent proceeds with a different draft than the one approved | Bind the contract to a hash or verbatim text; at resume, the agent re-quotes the approved text as its first action before executing. |
| Tier drift between sessions | The same action is TIER-2 in campaign A, TIER-1 in campaign B, because a different human set the lines | Tier lines are part of the account contract: persist them, version them, and re-state them at the top of every session — "tiers from {date} unless re-declared." |
| Human as editor, not decider | The agent sends a draft and waits for line-edits; no PROPOSAL, no REASON, no alternatives — just red ink | Force the contract shape; if the human only has taste to exercise, that's a TIER-1 option-pick, and the agent presents 3 options, not one doc. |

## 6. Marketing/agency recipe (3-step)
1. **Gate the SEND, not the DRAFT.**
   - Set TIER-0 = "draft and iterate, internal A/B-test," TIER-2 = "anything that leaves the agency domain: client email, ad copy to the platform, CRM update, calendar invite, pricing claim."
   - The agent drafts the full campaign email, A/B-crafts the subject lines internally, and lands in front of the strategist with an Approval Contract showing the exact body, the 2 runner-up subjects, and the downside if it's wrong.
   - One tap. The agent sends — not the strategist. The strategist's time buys judgment at the boundary, not typing.
2. **Turn every override into a brand rule.**
   - Human amends "Book the demo" instead of "Get started." The agent writes `LEARNED: CTA = 'Book the demo' for B2B SaaS audiences in {account}.`
   - Next campaign: the agent cites that rule in the contract (`PER LEARNED #3: using 'Book the demo'`) and the strategist watches the brand voice compound without re-teaching it.
   - This is the agency superpower: the account's taste becomes a durable asset, not a tribal secret held in one person's head — when that strategist leaves, the rules stay in the ledger.
3. **The final gate is the deliverable itself.**
   - Before "campaign complete," emit one last Approval Contract for the full asset pack — 12 creative variants, the schedule, the targeting list, the KPI definitions.
   - The client strategist reads, approves, and the log entry becomes the sign-off record.
   - Next quarter, cite last quarter's gate log — it's the agency's institutional memory and the client's audit trail in one artifact, and it's what a new AE can read to inherit the account's unspoken rules in 5 minutes.

## 7. Chain with
- **Planning** (CARD-06): the plan-review gate IS a HITL gate — humans approve the plan, not each step. Run Planning first, HITL at the plan boundary, then full-open execution inside an approved plan.
- **Reflection** (CARD-04): when a gate is rejected twice, a reflection agent re-derives the root assumption behind the proposal before the third attempt — the rejection is the training signal the reflection agent consumes.
- **Memory Management** (CARD-08): the LEARNED lines from HITL gates are exactly the procedural memory a memory agent stores — approvals, overrides, and the durable brand rules they encode.
- **Goal Setting & Monitoring** (CARD-11): a monitor agent detects "goal at risk" and triggers a HITL gate proactively, rather than waiting for a full-blown failure to force the human in.
- **Exception Handling & Recovery** (CARD-12): the escalation path ends at a human; HITL is the pattern that defines exactly what the human sees and decides at that endpoint, with a proper Approval Contract.
- **Knowledge Retrieval (RAG)** (CARD-14): a gate contract is far easier to approve when the agent shows the retrieved brand-voice / past-campaign context it grounded the decision in.
- **Multi-Agent Collaboration** (CARD-07): specialist agents produce drafts; the HITL gate is the single review point between the agent mesh and the outside world — one gate, not one per agent.
- **Inter-Agent Communication (A2A)** (CARD-15): gates themselves can be remote agents ("approval-agent") that enforce policy before the human ever sees the proposal — the gate line moves up or down the stack cleanly.
- **Guardrails/Safety** (CARD-18): HITL is the human-shaped guardrail; where the gate line sits is a safety decision, not only an efficiency one. The tier list IS the policy.
