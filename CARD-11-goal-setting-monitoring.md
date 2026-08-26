---
name: goal-setting-monitoring
description: Testable clauses + a monitor that reports drift
---
# Pattern: Goal Setting & Monitoring

## 1. One-line summary
Give the agent a goal it can be *tested* against — verifiable clauses, not a job description — and run it in a create → grade → fix loop, with a separate monitor that watches for drift and reports without fixing.

## 2. When to use
- The job has an *outcome*, not just activity: "campaign lands 500 qualified leads by {date}", not "post 3 times a week".
- Long autonomous runs where the agent can drift and still look productive (always-on content, weekly client reports, ad iteration loops).
- Quality is checkable: you can write 3–6 clauses that define "done" before the work starts.
- The same prompt runs repeatedly and you can't eyeball every output (batch social sets, report runs, A/B variant factories).
- Do NOT use for one-off creative with no success criteria — if you can't write testable clauses, you don't have a goal yet; write them first, then run the agent.

## 3. Mechanism
1. **Write the goal as testable clauses.** Each clause has a subject, a number or a state, and a verification method: "12 assets delivered", "CTA is exactly 'Book a call'", "no stat without a source". Vague clauses ("should feel premium") are decoration — measure them or kill them.
2. **State the initial state as facts.** Budget, deadline, accounts, assets on hand, what's already done. A goal without a starting point lets the agent measure itself against a fantasy.
3. **Loop: create → grade → fix.** The agent generates, then grades each clause against its own output with PASS/FAIL + evidence, then revises only the FAILing clauses. Grading is a distinct act — "hope this is good" is not a verdict.
4. **The grader is harsher than the writer.** Same session is fine, but the instruction flips: "You are grading, not writing. List every failing clause. Quote your own output as evidence each time." A writer is optimistic; a grader that must quote evidence is not.
5. **Cap the loop at 3 rounds.** A third FAIL on the same clause is a goal problem or a resource problem, not another draft problem. Keep cycling and you're polishing, not converging.
6. **Monitor from outside.** A second, cheap check (separate prompt, cheaper model, or a human scan) compares the output against the clauses on a schedule — daily for always-on agents, per-run for batches. The monitor does NOT fix; it reports. Fixing is the executor's job.
7. **Report drift as a diff, not a paragraph.** Monitor output = `C2 FAIL: 11 assets, not 12 — missing: story ad`. One line, addressable, pasteable straight into client Slack.
8. **Tripwires are part of the goal.** Define what happens when a clause starts failing *mid-run*: "if C2 fails 2 consecutive rounds → stop, dump the offending items, report before more spend". A goal without tripwires is a wish.
9. **Escalate with the verdict log attached.** The log is the escalation's evidence: what failed, what was tried, round by round. Humans then make strategy calls, not typography calls.
10. **Close with an end check that re-reads the original goal.** Final round: goal clauses + final output → verdict per clause. If it fails, it's not done — however much work the executor claims.

## 4. Canonical prompt template

Two prompts: the goal-loop executor, then the monitor. Fill [brackets], delete the guidance.

```text
EXECUTOR
ROLE: [Campaign Executor / Content Producer / Report Writer]
GOAL CLAUSES (verifiable — do not paraphrase):
  C1: [e.g. "12 assets delivered, one per slot in the brief"]
  C2: [e.g. "every stat in the copy cites a line from the brief"]
  C3: [e.g. "CTA text is exactly: Book a call"]
  C4: [e.g. "zero banned words: unlock / elevate / synergy"]
INITIAL STATE: [budget, deadline, assets on hand, accounts, done-so-far]
TRIPWIRES (stop + report BEFORE spending more):
  - [e.g. "C2 fails 2 consecutive rounds → dump the 5 offending stats"]
  - [any clause fails 3 rounds → escalate with the verdict log]

LOOP (max 3 rounds):
  1. DO: [produce the artifact]
  2. GRADE — fresh eyes; you are the grader now, not the writer:
     For each clause C1..C4 output: PASS/FAIL + quoted evidence from your output.
     Rules: evidence must be a quote or a count. "It reads well" is not evidence.
     A clause with no evidence = FAIL.
  3. FIX: revise ONLY the FAILing clauses. Do not touch PASSing clauses.
  Stop when all clauses PASS or round 3 is spent.

OUT:
  - Final artifact
  - VERDICT LOG (JSON, one line per round):
    {"round":1,"C1":"PASS","C2":"FAIL","C3":"PASS","C4":"PASS","fix":"added missing stat source"}
  - If any clause still FAILs: STOP. Do not claim done.
    Report which clause, the evidence, and what you tried.

---

MONITOR (separate prompt; runs daily or per batch; cheap model is fine)
ROLE: Goal Monitor. You do not fix. You report.
INPUT: [goal clauses + latest outputs since last check + verdict log]
DO: Compare each clause against the latest output(s). Output exactly this table:
| Clause | Status | Evidence | Drift? |
  - Drift = passed last check, failing now, or the evidence weakening
  - Any FAIL or drift=YES → first line: "DRIFT: <clause> — <one-line why>"
  - Nothing else. No fixes, no suggestions, no prose.
ESCALATE: same clause drifting 2 consecutive checks → append
"ESCALATE to human with the verdict log attached".
```

## 5. Failure modes & anti-patterns

| Failure | Signal | Fix |
|---|---|---|
| Task in a goal costume | Goal reads "write the posts" — nothing to grade | Rewrite as clauses: counts, exact CTA, cited stats, banned words; ungradeable clause = delete it |
| Optimistic self-grading | All clauses PASS on round one, every time, forever | Grader must quote evidence; no evidence = FAIL. Run the grade in a fresh message with the writing context cut |
| Fixing what passed | Fix rounds rewrite the working parts; output churns | Instruction: "revise only FAILing clauses; PASSing clauses are frozen" |
| Monitor that fixes | The daily check starts rewriting the posts and ownership gets fuzzy | Monitor is report-only — its OUT spec is one table plus one escalation line, nothing else |
| Drift narrated, not diffed | "Performance kind of slipped" in a 12-line paragraph | Force the diff line: clause id + status + quoted evidence, one line, copy-pasteable |
| Infinite polish loop | Round 4, 5, 6 on the same clause while the spend clock ticks | Cap 3 rounds; a 3rd FAIL is an escalation trigger, not a drafting problem |
| Clause inflation | 11 clauses, half vague, nothing ships | Max 6 clauses, each with a verb + a number or a state |
| Verdicts not logged | Same failure re-discovered weekly, for every client | Keep the JSON verdict log; it is the escalation, the client report, and the postmortem, all one file |
| Goal never re-verified | Client says "it's done" because the agent said so | End check re-reads the ORIGINAL clauses against the final output; done = all PASS, evidence attached |

## 6. Marketing/agency recipe (3-step)

1. **Turn "done" into clauses before the call ends.** Client says "we want it to hit" — you write: 12 assets by Friday, 3 ad variants in Media Studio, landing page live with the exact CTA, every stat in the brief cited, launch email scheduled for {date}. That clause list becomes the proposal's KPI appendix — the client signs it. You now have a goal nobody can dispute.
2. **Run the executor loop per deliverable.** Clauses + initial state in; artifact + verdict log out. Approve it the way a lawyer approves a filing: every clause PASS, or it goes back with the failing clause cited — no vibes, no negotiation.
3. **Run the monitor on schedule and sell the drift line.** Daily for always-on clients: one Slack line out of the monitor — "DRIFT: C1 — 11/12 assets, story ad missing". Charge for that line as a service. Escalations arrive with the verdict log attached, so "the agency said it was fine" dies on contact with the evidence.

## 7. Chain with
- **Planning** — the planner's goal state becomes these clauses; Planning draws the map, Goal Setting & Monitoring builds the loop that steers against it.
- **Reflection** — a clause that FAILs 2 rounds triggers a reflection pass on the *goal itself* ("is C2 even checkable? did we define success wrong?") before a third execution round.
- **Exception Handling & Recovery** — the monitor is the tripwire; when a clause FAILs mid-run, the recovery playbook (retry, fallback, degrade, escalate) runs before the failure compounds into spend.
- **Human-in-the-Loop** — escalation lands with the full verdict log; the human makes the strategy call, the agent makes the draft call.
- **Evaluation (LLM-as-Judge)** — the grading step is a scoped LLM-as-Judge; at volume, swap it to a rubric'd judge on a cheap model and keep the loop.

The point: a goal the agent can be tested against, a monitor that reports without fixing, and a verdict log that turns "the agent said it's done" into "here are the clauses, here is the evidence". Clients don't pay for effort; they pay for PASS.
