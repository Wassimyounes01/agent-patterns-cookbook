---
name: prioritization
description: Rank work by impact, urgency, deps
---
# Pattern: Prioritization

## 1. One-line summary
When the agent holds more work than time, rank it explicitly — impact on the client goal first, then urgency, dependencies, and cost — and re-rank when the world changes, because the #1 task at 9am is rarely the #1 task at 2pm.

## 2. When to use
- Launch week: 40 open items, 2 people, 72 hours. Someone — you or the agent — has to order the chaos, and "whatever I remember" is how the hero video dies.
- A mid-flight event changes the math: budget cut, KOL ghosting, a competitor posting a counter-campaign, the client's "quick question" that is actually a pivot.
- Multi-client agencies: one client's P0 collides with another's deadline; the ranking must be explicit or the senior person is the queue.
- The agent fleet is running parallel streams and has to decide which stream to fund with premium compute (see CARD-16).
- Do NOT over-rank stable, single-track work — a solo deck for next week doesn't need a ranking engine, it needs a calendar.

## 3. Mechanism
1. **Define the criteria BEFORE ranking.** The book's four axes, in agency order: **impact** (what this task moves for the client's named goal), **urgency** (hard deadline vs. soft deadline), **dependencies** (does it unblock others, or does it wait on others?), **cost-to-do** (tokens, time, premium-model minutes). Cost/benefit is impact ÷ cost, not impact alone — the cheap task that moves the same number is the first task, every time.
2. **Emit the ranking as a table, not a prose paragraph.** `rank | task | impact | urgency | deps | cost | why`. A prose ranking re-litigates itself; a table gets reviewed and executed.
3. **Separate the three levels.** Goal selection (what are we actually committing to?), sub-task ordering (what sequence inside the plan — feeds CARD-06), next-immediate-action (what happens in the next 30 minutes). Mixing them is how agencies "prioritize the quarter and still miss the Tuesday."
4. **Rank by evidence, not by seniority-of-vibe.** Every impact cell must cite what it moves: "moves {goal}" + "because {client-stated reason or data}". An impact with no citation is an opinion and loses to any cited impact.
5. **Dependencies break ties, then block the order.** A task nobody depends on can wait; a task three items depend on goes first even if it looks boring (it usually does).
6. **Dynamic re-prioritization is the pattern, not the initial list.** On any new constraint (event, deadline, rejection, budget change): restate the constraint, re-rank the FULL remaining list, emit a diff-only change table — same discipline as the REVISED PLAN in CARD-06.
7. **P-labels are decisions, not decorations.** P0 = would lose the client if missed this week; P1 = client-visible this month; P2 = do it when it's cheap; NO-LABEL = cut it, explicitly. A rank-9 task with no label is a lie with a number.
8. **Cut as loudly as you rank.** The ranking's honest output is a DROP list. "Not this sprint, because {reason}, revisit at {trigger/datetime}" — that IS prioritization. A list with no cuts is just a longer list.
9. **User preferences and client rules are hard constraints, not criteria.** If the client said "always email before we schedule," that's a rule, not a rank-4 consideration.
10. **Golden rule: prioritize the EXPERIMENTS, not just the deliverables.** When the ranking is close, fund the task that generates the most information (a cheap test that could kill a whole workstream beats a polished deliverable that can't be questioned). Rank by information-value per cost when the goal is uncertain.

## 4. Canonical prompt template
```text
ROLE: You are a Campaign Triage Officer. You rank, you don't do.
Your output is the order the team works in — reviewable, cited, and honest about what gets cut.

CONTEXT:
- Client goal (named): {goal}
- Hard constraints: {deadlines, budget, client rules, platform limits}
- People/hours available: {resources}
EVENTS (new this re-rank, if any): {event, e.g. "budget cut to 60%"}

TASK POOL:
1. {task} — est cost: {tokens/person-hours/premium-mins}
2. {task} — ...
(Each task: one line, cost estimate included. No task without a cost estimate enters the pool.)

PROCESS:
1. SCREEN: mark every task {KEEPO | DROP-REVIEW}. DROP-REVIEW = does not cite the client goal
   or exceeds hard constraints. DROP-REVIEW tasks go to the CUT list with trigger: revisits at {date/trigger}.
2. RANK the KEEPO tasks on the axes, in this order when they conflict:
   a. GOAL CITATION — what of the named goal does this move, and WHY (cite the brief/data).
      No citation → task cannot outrank any cited task, regardless of urgency.
   b. DEPENDENCIES — does it unblock >=1 other task? If yes, note which.
   c. URGENCY — hard deadline before {date}? vs soft.
   d. COST-TO-DO — impact per unit of cost; the cheaper task doing the same number goes first.
3. TIE-BREAK: goal-citation strength > dependencies > deadline > cost. State which axis broke each tie.
4. CUT: emit the ranked CUT list. Every cut gets: reason + revisit trigger.
   A ranking with zero cuts = a list, not a ranking.

OUTPUT — exactly this shape:
### Ranked queue
| rank | task | goal-citation | deps | urgency | cost | tie-broken-by |
### CUT list
| task | reason | revisit trigger |
### First 3 (what happens in the next 30 min)
1. {task} — owner/system: {who}
### Re-rank triggers
(state the event that should force a full re-rank, e.g. "if the KOL confirms, items 4–5 swap")

HARD RULES:
- A task's rank must be re-derivable from the table. No hidden context.
- Never rank by "the client said it loudly." Loudness is evidence for goal-citation, not a rank.
- On RE-RANK: diff-only output — what moved, what was added/cut, and WHY the order changed. Don't re-dump the whole table unchanged.
```

## 5. Failure modes & anti-patterns
| Failure | Signal | Fix |
|---|---|---|
| Ranking by seniority/vibe | "The client was loud" is the justification | Goal-citation axis first; loudness is evidence, not rank |
| No cost column | 12 tasks all "high impact," order is arbitrary | Cost-to-do is a required cell; impact-per-cost breaks the ambiguity |
| No cuts | 9-item list, all "this month," nothing actually done | CUT list is part of the output; zero cuts = not a ranking |
| Static list | 3 days later the same 9-item list is driving decisions | Re-rank triggers named up front; event → diff-only re-rank |
| Dependency blindness | The unblocker is rank 6 because it "looks boring" | Deps axis before urgency; an unblocker is never below what it unblocks |
| Level mixing | Strategy talk + "and also the Tuesday post" in one ranking | Separate goal-selection / plan-order / next-action; one table per level |
| P0 inflation | Every task is P0; the label means nothing | P-labels defined up front against the client goal; uncited impact can't outrank cited |

## 6. Marketing/agency recipe (3-step)
1. **Launch-week triage.** 40 open items dump into the template. 12 land on the KEEPO queue with goal citations and cost estimates; 25 become the CUT list with revisit triggers ("KOL campaign — revisit if she confirms by Friday"). The team works the ranked top 5 and the hero video stops being sacrificed to "important little things."
2. **The 2pm budget cut.** Events in: "budget 60%, Tuesday still the deadline." One re-rank pass: 4 tasks move down, the A/B experiment drops to CUT, the premium hero copy jumps to #1 (it now carries the whole launch). The diff-only output is what the client sees — not "we reprioritized," but a 6-line table explaining exactly what changed and why.
3. **Experiment funding.** Two workstreams tied on impact: the polished landing page (cost: 3 premium runs + dev handoff) vs. the cheap email-series test (cost: 1 mid run). Ranking by information-per-cost puts the test first — and if it kills the value prop, the landing page never gets built. That's a week of dev hours saved because the ranking had a cost column.

## 7. Chain with
- **CARD-06 Planning** — prioritization is the axis the plan is ordered on; the plan's END CHECK is what goal-citation points at.
- **CARD-16 Resource-Aware** — the ranking decides WHICH tasks get premium compute; the cost column is the bridge between the two cards.
- **CARD-19 Evaluation & Monitoring** — the dashboard's failure-ledger entries are the events that force re-ranks; the KEEPO/CUT lists become the experiment queue.
- **CARD-18 Guardrails/Safety** — client rules are hard constraints in the ranking screen; the HITL gate (send/publish) is the urgency anchor.
- **CARD-21 Exploration & Discovery** — when goals are uncertain, prioritize the task that generates the most information first; discovery is the tie-breaker for low-confidence work.
