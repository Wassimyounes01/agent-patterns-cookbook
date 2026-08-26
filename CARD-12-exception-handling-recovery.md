---
name: exception-handling-recovery
description: Detect, degrade, recover, escalate — in that order
---
# Pattern: Exception Handling & Recovery

## 1. One-line summary
Build failure into the run *before* it happens: every step declares what can break, and the agent has a ranked response ladder — retry, fallback, degrade, escalate — so an error costs a few tokens, never a campaign.

## 2. When to use
- The run touches the outside world: ad platforms, email sends, CRMs, payment APIs, web scrapes — anything that can 404, time out, or change shape.
- Autonomy is real: the agent runs without a human watching, so "it crashed" is a cost, not a conversation.
- Money, sends, or writes touch production (posting, billing, publishing) and a half-applied state is worse than a skipped one.
- The same pipeline runs repeatedly, so a failed run should *teach* the next one (log → adjust), not just vanish into a stack trace.
- Do NOT use for pure in-memory generation with no I/O — an exception ladder on `text_in → text_out` is ceremony. The pattern earns its keep the moment a side effect happens.

## 3. Mechanism
1. **Detect first, classify second.** Every step's output is checked against its contract before it's consumed: expected schema, expected length, expected shape, HTTP class. The four failure classes matter: `TRANSIENT` (timeout, rate limit, 5xx — wait and retry), `PERMANENT` (404, bad ID, schema mismatch — don't retry, change approach), `PARTIAL` (half of 12 items landed), `UNKNOWN` (weird output — treat as permanent, verify with a second probe).
2. **Detect by contract, not by vibes.** "Looks like JSON" is not detection. `jq -e '.items | length == 12'` on the payload is. A step's contract is how you know it failed before the next step does.
3. **Rank the responses — the ladder is the prompt.**
   - **Retry** — TRANSIENT only, max 2, backoff, and a *changed* parameter on the second try (different page, smaller batch, fresh token).
   - **Fallback** — a different route to the same result: alternate API, cached copy, web scrape, manual export file.
   - **Degrade** — deliver partial truth explicitly: 11/12 items, missing item named, rest of the run proceeds.
   - **Roll back** — on writes, undo what this run half-did before trying anything else.
   - **Escalate** — a human gets a one-line report + the error log + the recommended next action.
4. **Log every failure with the classification.** `(step, class, raw error, attempts, resolution)` — one line, append-only, machine-greppable. The log is the memory; the next run reads it.
5. **Roll back before retrying writes.** Half-published posts, half-charged invoices, half-updated CRMs — a retry on top of a partial write is how states double-apply. Undo, then re-attempt. Reads are cheap; idempotent writes are discipline.
6. **Graceful degradation beats dead agents.** 80% of a report with one labeled gap beats 0% behind a crash. But the gap must be declared in the output — silent gaps are what clients notice first and forgive last.
7. **Escalate with a package, not an alarm.** The human receives: what failed (one line), how many times/retry path, what the agent already tried, and the single recommended next move. "It broke" is not an escalation; a decision brief is.
8. **Recover with reflection, not repetition.** If the same class fails twice, reflect: what assumption in the step was wrong? Change the *approach* (fallback route, different format, different tool), not just the parameters. A third identical retry is superstition.
9. **No silent exceptions — ever.** Every detected failure ends in exactly one of: logged + recovered, or logged + escalated. A failure that appears nowhere is the expensive kind.
10. **Dry-run the dangerous writes when a step has already failed once before.** Same step, second run in the week: the agent previews the write (list of items it would post/send/charge) and pauses for a human tick. One extra question beats one wrong invoice.

## 4. Canonical prompt template

One block pastes with any execution task. Fill [brackets], then append the failed-step log from the last run as `RECENT FAILURES` on re-runs.

```text
EXCEPTION PROTOCOL (applies to every step below)

STEPS:
  S1: [fetch 30d GA campaign data for {account}] → OUT: JSON {campaigns:[{name,sessions,conv,roas}], count:12}
  S2: [pull last 20 client emails from {inbox}] → OUT: JSON {emails:[{date,subject,snippet}], count:20}
  S3: [draft 4 follow-up emails] → OUT: 4 plain-text emails
  S4: [send to {list} via {mailer}] → OUT: {sent:N, bounces:[...]}
  S5: [post launch note to Slack #{channel}] → OUT: {post_id}

DETECT (before each step's output is consumed):
- Check the OUT contract EXACTLY (field names, count, types). Missing field = FAIL.
- Classify: TRANSIENT (timeout / 429 / 5xx) | PERMANENT (404 / bad ID / shape mismatch)
  | PARTIAL (subset arrived) | UNKNOWN (anything else → probe once, then PERMANENT).
- Print ONE line: [STEP][CLASS] step=S1 class=TRANSIENT err="ECONNRESET" — do not move on.

LADDER (apply in order; each rung needs the one above to have failed):
  1. RETRY — TRANSIENT only, max 2, backoff. 2nd retry MUST change a parameter
     (range, batch size, endpoint). Same-parameter retry = wasted.
  2. FALLBACK — different route, same result:
     S1: GA → cached CSV → web dashboard scrape
     S2: {inbox} API → IMAP fallback → exported .mbox
  3. DEGRADE — deliver partial and NAME the gap in the final OUT:
     "S1 degraded: 9/12 campaigns; missing: {3 names} — numbers below exclude them"
  4. ROLL BACK — before step 4 (any SEND): if the step partially wrote, UNDO first
     (unsend / unpost / rollback the batch) — then re-attempt cleanly.
  5. ESCALATE — two rungs exhausted on the same step, OR money touched,
     OR the user is reachable. Send EXACTLY this, nothing else:
     "BLOCKED at S[?]. [1-line what failed]. Tried: [retry path + fallback].
      Evidence: [raw error, ≤5 lines]. Recommended: [one verb + object].
      Awaiting: go / fallback B / skip."

LOG (append-only, every failure, whether recovered or not):
  [ts] step S1 TRANSIENT "ECONNRESET" attempts 2 → recovered via fallback CSV
END-OF-RUN report must include: steps done / degraded (with named gaps) / rolled back /
escalated (with the package above). "Completed" = nothing silently skipped.

RECENT FAILURES (from prior runs — read before starting):
  [paste last 5 log lines; if a step failed recently, start it on the FALLBACK rung,
   and DRY-RUN its writes (print what you'd send/post instead of sending)]
```

## 5. Failure modes & anti-patterns

| Failure | Signal | Fix |
|---|---|---|
| Retry spam | Three identical 500s retried at 5s intervals, then silence | Retry only TRANSIENT, max 2, with a changed parameter; rung 2 = change the route, not the clock |
| Silent degradation | The "12-item" deliverable has 9 items and nobody noticed | DEGRADE must NAME the gap in the OUT: "9/12, missing: X, Y, Z" — unnamed gaps are bugs |
| Writing on a half-write | Double-sent emails, double-charged invoices from "recovering" a partial | ROLL BACK rung sits before re-attempt on any write step; reads retry, writes roll back then retry |
| Escalation theater | "Something went wrong" with no error text and no next step | Escalation package is fixed: 1-line failure + tries + ≤5-line evidence + ONE recommended action |
| Permanent errors recycled as transient | A 404 bad-campaign-ID retried 9 times, all 404 | Classify first; PERMANENT goes straight to FALLBACK (different source) or ESCALATE (different ID) |
| No contract = no detection | The step "succeeded" with prose where JSON was owed; step N+1 guessed | Write OUT contracts per step; detect by `jq`-able check, not by eye |
| Log amnesia | Same GA-timeout failure re-discovered every Monday | Append-only log read at the top of every re-run; last run's failures pre-empt the ladder |
| Superstitious third retry | Round 3 of the identical call after 2 failures | Second failure → reflect: which assumption in the step was wrong? Change approach, not parameters |
| "Completed" with casualties | Run reports success, one degraded step buried at the bottom | END-OF-RUN report must split done / degraded(named) / rolled-back / escalated — no merged "done" |

## 6. Marketing/agency recipe (3-step)

1. **Wrap your Monday pipeline in the protocol.** The GA pull, inbox fetch, report draft, and Slack post above — paste the EXCEPTION PROTOCOL block onto the task. First real outage: the client gets a report with "9/12 campaigns — missing: {3}" instead of an apology Slack 11 hours late. The degrade-and-name rung is the whole product.
2. **Keep the failure log in the client folder.** One append-only file, `failure-log.jsonl`. When the client asks "why did last week's number look off?", the log answers in one line with the timestamp and the recovery path. This is the cheapest trust asset in the stack.
3. **Sell the escalation line as a service.** "BLOCKED at S4 — mailer auth expired. Tried: retry ×2, IMAP. Recommended: OAuth re-link. Awaiting: go." The human taps GO. That's the entire SLA conversation, and the agency looks like it has an ops team, because the log says so.

## 7. Chain with
- **Goal Setting & Monitoring** — the monitor's FAIL clause is the detection step; this pattern is the ladder the goal-loop walks when a clause stops passing mid-run. Goal Setting says *what* broke; this says *what to do* about it.
- **Reflection** — second failure on a step = reflect on the step's assumptions before third attempt; a reflection pass writes the next run's `RECENT FAILURES` guidance.
- **Planning** — the plan's "breaks if" assumptions per step become this pattern's DETECT contracts; plan-then-handle is the full reliability pair.
- **Tool Use** — the ladder mostly lives at the tool boundary (API down, shape changed, auth expired); that's where the contracts and fallbacks attach.
- **Human-in-the-Loop** — ESCALATE is the formal handoff: fixed-format brief in, one decision (go / fallback / skip) out. The human never reads a stack trace.

The point: failure is a branch, not a crash. A run that can name its gaps, roll back its writes, and escalate in two sentences survives Monday mornings — and its failure log is the most honest document the client ever sees.
