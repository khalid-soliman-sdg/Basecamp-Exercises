# Client Brief — Meridian Support Pilot

*Prepared for Priya Anand, VP Customer Operations, Meridian*

---

**Client & pilot**
Meridian runs an AI agent that triages and resolves customer support tickets: a coordinator reads each ticket and routes it to a billing, technical or account specialist. It has been live 3 weeks and has been closing tickets that aren't actually resolved.

**What's actually breaking it**
The cause is the coordinator's written instructions, not the model. They told it that each ticket goes to exactly **one** specialist ("One ticket, one specialist"), even when the customer raises two separate problems. They also told it to always mark the ticket "resolved" and to treat escalating to a person as a last resort.

On T-4471 the customer had two problems: 40 people locked out of SSO, and a $1,200 refund. The agent followed its instructions:
- It sent the ticket to the account specialist, who correctly found the SSO cause (an expired certificate).
- Nobody owned the refund. The agent mentioned it in the reply, told the customer billing would "follow up", and closed the ticket as resolved. Nothing was actually sent to billing.

That is the "confidently wrong" behaviour your team has been seeing.

**The fix**
One rule in one file, `system-prompt-coordinator.txt`:
- **Step 5 (Delegate)** now says: list each separate issue, and give each one to the specialist for its category, one specialist per category. Assigning two specialists to the *same* issue is still forbidden, which keeps the protection the old rule was meant to provide (no duplicate actions or conflicting replies).
- **Classification guide** now says "One issue, one specialist" instead of "One ticket, one specialist".

No change to the model, the tools or the code.

**Proof**
Each test runs the same ticket several times, because the agent's choices vary from run to run, and reports how often it fully resolved every issue the customer raised.

| Run | Model | Fully resolved | Cost per ticket |
|---|---|---|---|
| Before (current pilot) | Sonnet | **0 / 5** | $0.13 |
| Before, bigger model | Opus | **0 / 5** | $0.30 |
| After the fix, T-4471 | Sonnet | **5 / 5** | $0.17 |
| After the fix, 3 different tickets (T-4471, T-4490, T-4503) | Sonnet | **9 / 9** | $0.17 |

The three-ticket test included:
- a technical + billing ticket (T-4490), which was resolved by both specialists every time
- a single-issue ticket (T-4503), which still went to just one specialist every time, so the fix doesn't over-route simple tickets

Cost per ticket rose from $0.13 to $0.17 (about +$0.04) because the billing work that used to be skipped is now done.

**What it would take**
The fix itself is done: a two-sentence prompt change. Before a wider rollout, we recommend three things:
1. **Test on a larger sample.** Rerun the test on 20–30 real past tickets, especially ones with more than one issue. So far it has been tested on 3 tickets, 14 runs in total.
2. **Allow honest statuses.** The instructions still push every ticket to "resolved" and discourage escalation. We'd allow "needs info" when the customer has to act (like renewing the SSO certificate), and remove the escalation penalty.
3. **Clean up the coordinator's tool list.** It has many vague, overlapping tools, such as `helper`, `process` and several near-identical customer lookups. That's where the next wrong answers will come from.

Constraint: stay at or below about **$0.17 per ticket**, today's cost after the fix.

**The objection we'll get**
*"Why not just pay for a better model?"* We tested that. The bigger model (Opus) resolved **0 of 5**, the same as the current model, at **more than twice the cost** ($0.30 vs $0.13 per ticket). It followed the same broken rule more expensively. With the one rule fixed, the current model resolved **9 of 9** at $0.17 per ticket, about 40% cheaper than the bigger model that didn't work.

The model was never the problem; the instructions around it were. This is fixable, and it's fixed on the ticket that reached your desk.
