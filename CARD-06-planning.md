---
name: planning-agent
description: Agent charts goal-to-actions and re-plans
---
# Pattern: Planning

## 1. One-line summary
Delegate the *what* (goal + constraints) and let the agent discover the *how* — it formulates a sequence of actions, executes, and re-formulates when the world changes under it.

## 2. When to use
- The path to a deliverable is NOT known in advance: campaign build, launch week, research synthesis, onboarding a new client.
- Constraints will mutate mid-flight: budget gets cut, a venue/asset/KOL becomes unavailable, the client pivots.
- The task spans multiple systems (CRM, calendar, ad platforms, email) and the ORDER of steps matters.
- You want an auditable plan artifact before a single dollar is spent — the plan is the review gate.
- Do NOT use for fixed, repeatable pipelines (e.g. "publish Tuesday posts"). If the *how* is already known, a deterministic workflow beats a planning agent — planning buys discovery, not reliability.

- When the goal is open enough that "just do it" has no defined finish line — planning forces the definition.

## 3. Mechanism
1. **State the initial state.** Budget, participants, dates, accounts, assets on hand, deadlines. The plan must be grounded in real constraints, not vibes.
2. **State the goal state as a testable end.** "Offsite booked and invoice paid" or "12-asset launch suite approved by client" — something a third party can verify is done.
3. **Demand the plan as a separate artifact BEFORE execution.** Two-section output: `### Plan` (numbered, ordered, dependency-labeled steps) then `### Execution`. No executing inside the planning step.
4. **One agent, one focused specialty.** "Article Planner and Writer," "Campaign Planner," not "You are a helpful assistant." Backstory encodes the discipline: plan first, write/act second.
5. **Plan-first, act-second inside one task.** Crew AI shape: task 1 = bullet-point plan including subtasks, owners, order, and what could break; task 2 = execute the plan step by step, citing which step each action serves.
6. **Treat the plan as a starting point, not a script.** Hallmark of a planning agent = adaptability. When a step fails (caterer booked, ad account rejected, KOL ghosts), register the new constraint, re-evaluate options, emit a revised plan — not an apology.
7. **Re-plan, don't patch.** A mid-flight constraint change should trigger a visibly re-ordered plan (what's skipped, what's added, new order), so the audit trail shows WHY the outcome looks different from day one.
8. **Close the loop with state.** After each executed step, update remaining steps and remaining budget/time. The final step is always: verify the goal state against the original definition.
9. **Escalate unknowns explicitly.** A good plan lists assumptions and what would break each one — "assuming domain resolves in 24h; if not, step 3 slips to Friday."
10. **Keep the plan machine-checkable.** Numbered steps, one action per step, named tools/systems per step, expected artifacts. Plans that read like essays are not executable. Quality bar for every step:
    - Action: exactly one verb-led action. No "and then also".
    - System: the named tool/API/account that executes it.
    - Artifact: a concrete output that lands somewhere inspectable.
    - Breaks-if: the assumption that, if false, makes this step slip — plus the named contingency.
11. **Split plans by independent lanes.** Once the shape is set, parallelizable branches (asset production vs ad account setup vs landing page) run as independent lanes with their own step lists and a named merge step. Serializing independents is the single biggest waste in a naive plan.
12. **Gate the plan, don't gate every step.** One human checkpoint — approve the plan — beats twelve micro-approvals. The assumptions and dependency labels ARE the review surface, so make them explicit on every step and review there.
13. **Log plan deltas, not just the final plan.** Store v1 of the plan, every REVISED PLAN diff, and the reason for each change. At end of campaign that log is the post-mortem, pre-written — and it's the precedent file for the next client.

## 4. Canonical prompt template
```text
ROLE: You are a Campaign Planner and Executor.
Your core discipline: plan FIRST, execute SECOND. Never mix the two.

INITIAL STATE:
- Budget: {budget}
- Deadline: {deadline}
- Client: {client}, audience: {audience}
- Assets on hand: {assets}
- Accounts/platforms: {platforms}

GOAL STATE (testable): {deliverable}, verified by {verification}.

OUTPUT — exactly two sections:

### Plan
1. {step} — tool/system: {tool} — depends on: {step} — breaks if: {assumption}
2. ...
(List every step, in execution order. Flag assumptions. Max {n} steps.)

### Execution
- Step 1: {action taken} → {artifact produced}
- Step 2: ...
If any step fails: STOP, restate the new constraint, emit "REVISED PLAN (diff-only)"
listing only what changed (skipped / added / reordered), then continue.

CONSTRAINTS (hard, non-negotiable):
- Spend ceiling per lane: {ceiling}. No step may exceed it without a REVISED PLAN.
- Brand rules: {brand_doc} — every creative step must cite the clause it follows.
- Compliance: {claims policy} — a critic pass is a required step before any publish.
- Timeboxes: any lane > {h} hours must be split into re-plan-able sub-steps.

PARALLELIZATION:
- Identify independent lanes up front. List them: {lane_a}, {lane_b}, {lane_c}.
- Each lane gets its own step list and its own budget; the merge step is the last numbered step.
- Lanes must not share mutable state; the merge step is the only place they converge.

CHANGE CONTROL:
- Any new spend, platform, or client promise → change order: diff-only REVISED PLAN
  + a 1-line client-facing summary of what changed and why.

END CHECK: Re-read the goal state above. Report PASS or FAIL with evidence
for each clause of the goal. Do not claim done on anything unverified.

PLAN SKELETON — what a good `### Plan` looks like:
1. Draft 12 assets (3 angles x 4 platforms) | tool: design-gen | artifact: asset_ids.json | breaks-if: brand brief incomplete
2. Compliance + claims pass | tool: critic agent | depends-on: 1 | artifact: signed_off.md
   (LANE: ad-account setup runs in parallel from step 0; merges at scheduled launch)
```

## 5. Failure modes & anti-patterns
| Failure | Signal | Fix |
|---|---|---|
| Plan-free execution | Output is prose, no numbered steps, actions happen "as it thinks of them" | Force the two-section `### Plan`/`### Execution` split; make the plan a gate |
| Rigid plan — no re-plan | A failure is papered over, step order silently shifts, no mention of new constraint | Instruct: on failure, emit diff-only REVISED PLAN before continuing |
| Planning used for known pipelines | Repeatable 5-step publish flow re-derived every run, output varies | Detect it: if the how is fixed, replace the planner with a deterministic workflow |
| Ungrounded plan | Steps reference wrong budget, missing accounts, impossible deadlines | Feed INITIAL STATE as facts, not adjectives; require "breaks if" per step |
| Goal not testable | Ends with "should look great" | Write goal state as verifiable clauses; end-check = PASS/FAIL per clause with evidence |
| Plan-itis | 40-step plan, nothing executed | Cap step count (e.g. max 12); each step must name a tool/system or be merged |
| Single-threaded plan | Everything serial; 12 independent assets take 6 days | Detect independent lanes; parallelize with a named merge step |
| Assumptions as footnotes | "Assuming domain resolves" buried in prose, no contingency named | Every step carries a "breaks-if" clause plus a named fallback |
| Plan ≠ change log | Client asks "why is this different?" — no record of what changed | Store plan v1 + every diff; the deltas ARE the audit trail |

## 6. Marketing/agency recipe (3-step)
1. **Client intake → plan.** Paste the brief (budget, deadline, platforms, assets) into the template as INITIAL STATE; goal state = "approved campaign: 12 assets, 3 ad variants, scheduled launch {date}, client sign-off in email." Have the agent produce ONLY the `### Plan` first — you review ordering, dependencies, and assumptions before any spend.
   - The plan must show: lane structure (which steps run in parallel), spend per lane, the compliance-gate step, and the 3 riskiest "breaks-if" assumptions.
   - You approve ORDER + DEPENDENCIES + ASSUMPTIONS, not the creative. Creative gets its own critic pass later.
2. **Plan as client-facing artifact.** The numbered plan IS the proposal's appendix. Client approves the plan, not the idea. This is the agency superpower: a re-audit-able, dependency-labeled plan sells confidence and makes change orders obvious.
   - Bonus: the plan's "breaks-if" list doubles as the proposal's risk disclosure — clients trust agencies that name their own failure modes before they happen.
3. **Execute with re-plan discipline.** Run `### Execution`; when the world changes (creative rejected, budget +20%), the agent emits diff-only REVISED PLAN — hand that diff to the client as the change order. Done = the END CHECK's PASS with evidence (screenshots, confirmation emails, ad IDs).
   - Keep a `plans/{campaign}/` folder: plan_v1.md, rev_1.md, rev_2.md …, each with a 1-line "why". That folder is your post-mortem, pre-written, and the reference file for the next client.
   - The rev files double as the client's change-order log — one place, dated, showing exactly what changed after their notes.

## 7. Chain with
- **Multi-Agent Collaboration**: a planner agent hands the approved plan to specialist executors (researcher, copywriter, scheduler) — planning is the head, multi-agent is the body.
- **Goal Setting & Monitoring**: the END CHECK's testable goal state feeds a monitoring agent that polls for goal drift mid-flight.
- **Reflection**: when a step fails twice, a reflection agent interrogates the plan's assumptions before a third attempt.
- **Memory Management**: previous campaign plans + what broke get stored as procedural memory, so next plan starts informed.
- **Human-in-the-Loop**: the plan-review gate is the natural human checkpoint — approve the plan, not each step.
- **Routing**: which step goes to which specialist agent (or to a deterministic script) is a routing decision — the plan's lanes map directly to routes.
- **Tool Use / Function Calling**: every plan step should name the tool it will execute with. A step without a named tool is an essay, not a plan.
- **Evaluation & Monitoring**: the END CHECK is the evaluation step; a monitoring agent re-runs those goal clauses mid-flight to catch drift.
