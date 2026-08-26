---
name: learning-adaptation
description: Agent improves from feedback without retraining
---
# Pattern: Learning & Adaptation

## 1. One-line summary
Close the loop: capture outcomes and preferences as data, update the agent's behavior — prompts, memory, policy — from that feedback, and verify the change moved the right metric instead of just "feeling different."

## 2. When to use
- The agent keeps doing the same suboptimal thing: rejected copy, wrong tone, same failed tool call — static prompting isn't fixing it.
- You have feedback signals you're currently throwing away: client edits, A/B results, win/loss outcomes, thumbs up/down.
- The environment shifts: the client's priorities moved, the market moved, the platform's API changed — the agent needs to re-baseline.
- You want the system to get better with usage (compounding returns) rather than reset every month.
- A new client joins the book and you must absorb their taste fast — adaptation is onboarding, not just maintenance.
- Do NOT fine-tune first. In agentic systems, adaptation is 90% prompt/memory/policy tuning — actual RL fine-tuning (PPO/DPO) is the heavyweight last resort with real training cost and reward-hacking risk.

## 3. Mechanism
1. **Pick the adaptation lever, in this order of cost:**
   - *In-context (cheapest, fastest):* update the system prompt with learned rules / few-shot examples. No training, instant, fully reversible.
   - *Memory:* persist the lesson (procedural + episodic memory) so recall injects it next time.
   - *Policy/weights (most expensive):* fine-tuning, RLHF, PPO, DPO. Use when the behavior gap can't be closed by prompt/memory and you have thousands of examples + a metric.
2. **Define the reward BEFORE you optimize.** "Copy should be better" is not a reward. "Client rejections per 10 pieces" or "CTR on ad variant A vs B" is. PPO/DPO both hinge on having a preference or reward signal to optimize against — no signal, no learning, only drift.
3. **Capture preference pairs, not just verdicts.** DPO's whole advantage over PPO: skip the separate reward model, learn directly from "response A preferred over B" pairs. So collect pairs (draft the client accepted vs. the one they rewrote) — that data is the training set.
4. **Small steps, trust the region.** PPO's core lesson transfers to prompting: update the behavior a little at a time, verify, then continue. A 90% prompt rewrite after one bad week is exactly the "catastrophic update" PPO's clipping prevents. Batch your rule changes, A/B the new rule set against the old.
5. **Online, not offline, when the world is live.** If feedback streams in (daily ad results, weekly client notes), adapt continuously in small increments — online learning — rather than a quarterly re-prompting project where the agent is stale by the time v2 ships.
6. **Few-shot first, always.** For a new task-type, the cheapest adaptation is adding 2-3 excellent examples of the desired output to the prompt. If few-shot closes the gap, stop — that's all the learning you needed.
7. **Guard the loop against reward hacking.** The classic PPO failure: the model (or the prompter) learns to maximize the proxy, not the goal — clickbait that wins CTR and kills brand. Every adaptation cycle needs a held-out check: does the proxy move AND does the underlying goal survive?
8. **Keep a baseline to diff against.** Log: metric before change, the exact rule/prompt delta, metric after. If you can't say "rule X moved metric Y from n to m," you adapted by vibes and you'll revert on a whim.
9. **Retire as often as you add.** Each cycle also asks: which learned rules no longer fire or contradict the new baseline? Supersede them (memory pattern: mark, don't delete). Stale learned rules are the silent killers of "we adapted" — they adapt in one dimension and regress in another.
10. **Adapt on the RIGHT axis — rule, example, order.** Before touching prose rules, ask what kind of gap it is: a *tone* gap → add rules; a *structure* gap → add a good example (few-shot); a *process* gap → change step order or add a step (that's a planning change, not a learning one). Misdiagnosing the axis is the most common adaptation failure: you re-tune words when the skeleton was wrong.
11. **Adaptation is a two-person deal in an agency: the agent learns, a human ratifies.** Every adopted rule delta that changes client-facing output should be a visible, reversible decision — logged, dated, named — not a silent drift. The client can always ask "why did the copy change after week 6?" and you answer with the LOG line, not "the model evolved."
12. **Cost the adaptation.** A learning loop that re-runs on every single edit burns tokens and attention. Batch feedback to the cycle boundary (end of campaign, weekly digest, per 10 pieces) — the lever is the same, the signal quality per unit effort is better.

## 4. Canonical prompt template
```text
LEARNING LOOP — run after each batch of {deliverables} + their feedback.

1. FEEDBACK CAPTURE (pairs, not verdicts):
   For each item, record:
   - accepted_output: {text the client kept}
   - rejected_output: {text they changed or deleted}
   - their_edit_why: {their stated reason, if any}
   - signal: {edit | rejection | approval | A/B result}

2. LEARN (cheapest lever first):
   a. IN-CONTEXT: propose ≤3 prompt-rule deltas. Format:
      RULE: {new rule}  EVIDENCE: {pair id it fixes}  RISK: {what it might break}
   b. MEMORY: persist any durable client preference (entity-keyed, dated).
   c. ESCALATE: only if (a)+(b) can't close the gap AND you have ≥{k} pairs,
      recommend: fine-tune with {DPO|PPO} on the pair set. List the pairs.

3. APPLY IN SMALL STEPS:
   - Ship ONE rule delta at a time (or an A/B pair), never all at once.
   - Keep the OLD rule set as baseline in {baseline_file}.

4. VERIFY (reward-hack guard):
   Before/after on ≥ {n} fresh items:
   - target metric: {rejections per 10 / CTR / approval rate}: {before} → {after}
   - guardrail metric (brand safety / length / claim accuracy): unchanged?
   If target moves but guardrail regresses → PARTIAL, revert or re-tune.

5. LOG (the diff that proves it):
   [date] rule_delta={id} metric_before={x} metric_after={y}
   guardrail={unchanged|regressed} status={ADOPTED|REVERTED|WATCHING}

ACCEPTANCE RULES:
- No learning claim without the LOG line (before/after + guardrail).
- No fine-tune recommendation without ≥{k} pairs listed by id.
- No adopted rule without a named owner (which agent/system reads it next run)
  — a rule nobody recalls was never deployed.
```

### Minimal working loop (no infra, one file)
For a solo operator or a first campaign, the whole pattern runs on one append-only file, `feedback.md`:

```
A. CAPTURE (after each piece the client sees):
   | piece | what they kept | what they cut | why (their words) |
B. LEARN (weekly, 10 minutes):
   - read the table, count recurring cuts
   - propose ONE rule per recurring pattern: RULE | row# it fixes | what it might break
   - only rules with 2+ supporting rows graduate into the prompt
C. VERIFY (next 5 pieces):
   - rejections_before vs rejections_after; brand-safety check unchanged
   - moved the right way → ADOPT; flat or worse → REVERT
D. LOG (one line, dated):
   date | rule | before | after | ADOPTED|REVERTED
```
That file is the seed of every bigger learning system — the pair store, the rule baseline, and the QBR exhibit are all just `feedback.md` grown up.

## 5. Failure modes & anti-patterns
| Failure | Signal | Fix |
|---|---|---|
| Adapting by vibes | "Prompt v7 feels better" — no before/after metric | Define the reward first; require the LOG line with before/after numbers |
| Verdict capture | Only "good/bad" stored; can't learn WHAT was better | Capture accepted-vs-rejected PAIRS; the delta is the lesson |
| Fine-tuning reflex | Jumping to PPO/DPO for a missing brand rule | Cheapest-lever-first: in-context → memory → fine-tune; few-shot before anything |
| Reward hacking | CTR up, brand down / clickbait everywhere | Guardrail metrics in the verify step; held-out check each cycle |
| Wholesale prompt rewrite | One bad week → 90% of the prompt replaced, everything regresses | Small steps; A/B one rule delta at a time (PPO trust-region thinking) |
| Learning amnesia | Lesson fixed in one prompt, lost in the next session | Persist durable lessons to memory; recall before each run |
| Stale-rule regression | Old learned rules now contradict the client | Retire/supersede as often as you add; diff against baseline each cycle |
| Axis misdiagnosis | You rewrite prose rules but the structure was the problem | Diagnose first: tone → rules, structure → examples, process → planning change |
| Silent drift | Client asks "why does the copy feel different now?" — nobody knows | Human-ratified adoption: every client-affecting rule delta gets owner + date + status |
| Proxy drift | Rejections drop; underlying goal (revenue) slips | Target + guardrail pairs in verify; revisit the target definition itself if proxies diverge from goals for 2 cycles |

## 6. Marketing/agency recipe (3-step)
1. **Turn client redlines into training pairs.** Every campaign, pair what the client kept with what they rewrote, plus their stated reason. Store as `{campaign}/{piece}.pairs.md`. After 3 campaigns you have a private dataset of that client's taste — worth more than any brand deck.
2. **Weekly adaptation, one rule at a time.** Pick the most recurring rejection pattern → propose ONE prompt rule ("no exclamation marks ever," "lead with the number, not the adjective") → A/B it against the current prompt on the next 5 pieces → log rejections-per-5 before/after. Adopt if it moves, revert if it regresses. Ten small wins > one big rewrite.
   - The pairs are the moat: after 3 campaigns per client you hold a private, structured record of that client's taste — accepted/rejected text plus the client's stated reasons. That dataset is worth more than any brand deck, and it makes switching agencies expensive, in your favor.
   - Same loop, different client = instant onboarding: pull the new client's 2-3 best past campaigns, reverse-engineer a seed pair set, and the first month's rejections drop by half. The adaptation system is the onboarding system.
   - The LOG doubles as the QBR exhibit: at the quarterly review, show the client "rule adopted in March moved your rejections from 3/10 to 1/10 — here's the A/B." Agency advice becomes measurable agency performance. That's how you win the renewal before the competitor asks.
3. **Reserve the heavy machinery for the heavy gaps.** Only when prompt+memory can't close a gap AND you have 50+ clean pairs (e.g., matching the client's exact voice on 800-word long-form) do you recommend DPO-style fine-tuning on that pair set — DPO beats PPO here precisely because you skip the reward model and optimize directly on accepted/rejected pairs, with far less reward-hack surface.

## 7. Chain with
- **Reflection**: reflection is the per-task WRITE step that feeds the learning loop's feedback capture — reflect → pair → learn.
- **Memory Management**: memory is where adapted rules persist between sessions; the learning loop writes, memory recalls.
- **Planning**: an adapted planner recalls procedural memory ("launch weeks with a paid-ads step overspend — add a budget check step") — planning that learned.
- **Evaluation & Monitoring (LLM-as-a-Judge)**: the judge provides the objective signal that makes the reward real — without it, the loop optimizes a vibe.
- **Model Context Protocol (MCP)**: expose the pairing store + the learning-log as MCP resources/tools so ANY agent in the stack can read the latest baseline and append feedback.
- **Goal Setting & Monitoring**: the guardrail/target metrics ARE the goals; the learning loop is the control loop that keeps them on target.
- **Multi-Agent Collaboration**: the critic agent IS the feedback collector in the loop — debate/critic topologies produce exactly the accepted/rejected pairs the loop consumes.
