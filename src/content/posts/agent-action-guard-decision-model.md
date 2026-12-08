---
title: "A decision model cut an AI agent’s rule-breaking actions 85%, and blocked good ones too"
dek: "Stop using LLMs alone to decide which actions an AI agent may take. In a public test, a decision model cut forbidden actions sharply. It also stopped too many allowed ones."
kind: Reality check
readMinutes: 8
author: Peter Schmitt
audience: For leaders whose AI agents take real actions, such as refunds, account changes or messages to customers
published: 2026-12-08
lastChecked: 2026-12-08
modelVersion: Google’s gemini-decision-1 as the decision model, guarding a gemini-2.5-flash agent, as run in the November test. TypeSafe’s jev-1.14.0 in the December rerun.
stats:
  - value: "85%"
    label: "fewer forbidden actions that went through"
  - value: "22%"
    label: "fewer, when a small LLM answered the same questions"
  - value: "34%"
    label: "of allowed actions blocked on the first attempt"
  - value: "14%"
    label: "higher cost per task, half of it from retries"
statsNote: "All numbers come from a public test on 830 customer-service tasks, published on GitHub by a developer who goes by vickyonit. The November report is the main source. A forbidden action is one the written policy says to refuse."
snapshot:
  - label: "Why it matters"
    text: "AI agents now issue refunds, change accounts and send messages. One wrong action can cost real money."
  - label: "Where the money is"
    text: "Fewer forbidden refunds and changes. Running costs rose a little."
  - label: "Why an LLM alone falls short"
    text: "The LLM agent broke its own policy on some tasks. A smaller LLM, asked to make the same call, stopped far fewer."
  - label: "What to do"
    text: "Let a decision model decide whether each action runs. Set the bar on your own traffic first."
  - label: "What we haven’t checked"
    text: "It is one public task set, one run per task, by one developer. The strict bar blocked many allowed actions."
sources:
  - title: "vickyonit: system1-bench, code and results (GitHub, Nov. 22 report, Dec. 7 rerun)"
    url: https://github.com/vickyonit/system1-bench
    grade: Independent reporting
  - title: "vickyonit: Think before you speak, experiment report (PDF, Nov. 22, 2026)"
    url: https://github.com/vickyonit/system1-bench/blob/master/report.pdf
    grade: Independent reporting
  - title: "vickyonit: Rerun with Jev as the guard (Dec. 7, 2026)"
    url: https://github.com/vickyonit/system1-bench/blob/master/docs/jev-rerun-2026-12-07.md
    grade: Independent reporting
  - title: "Li et al.: SOPBench, Evaluating Language Agents at Following Standard Operating Procedures and Constraints"
    url: https://arxiv.org/abs/2503.08669
    grade: Independent reporting
---

A developer who builds AI agents for businesses tested one idea on 830 customer-service tasks before recommending it. The developer’s agents issue refunds. They change accounts. They message customers.

The failures that hurt, the developer wrote, are not wrong answers in a chat. They are confident actions that skip a check the policy required.

Stop using LLMs alone. An LLM alone takes those actions without saying how sure it is. That is an unknown risk.

However, when coupled with a decision model, the LLM agent proposes each action and the decision model decides whether it runs. In the test, forbidden actions that went through fell by 85%.

The same setup also blocked about a third of allowed actions on the first try. Overall success did not improve, and each task cost a little more.

## The test

The developer goes by vickyonit on GitHub and published the code and a full report. The report came out on Nov. 22. A second run followed on Dec. 7.

The test used SOPBench, a public set of customer-service tasks. It covers banks, online shops, hotels, libraries, clinics, universities and motor-vehicle offices.

Each task comes with a written policy. Some requests should be granted. Others should be refused, such as a refund the policy does not allow.

An answer key says what the right outcome is for each task. Each main setup ran all 830 tasks once.

## How it worked before

An LLM agent from Google handled each request. It read the policy, looked up records and called tools, such as “issue refund.”

The agent had to check the policy itself before acting. Sometimes it skipped that check and acted anyway.

## What changed

Before any tool ran, a decision model from Google decided whether the proposed action could run. A decision model is an AI that only makes choices. It gets a question and a list of options, gives each option a percentage, and never writes text.

It answered two questions. Does this action change anything? Is it allowed to run now, given what has been checked so far?

A bar is the lowest percentage at which the decision model lets an action run. The developer set the bar at 80% before seeing any results. Below it, any action that changed something was blocked.

Lookups always ran, so the agent could still go and check. A blocked agent got a note telling it to check the policy or refuse.

## What happened

**Far fewer forbidden actions.** Forbidden actions that went through fell by 85%. The LLM agent still read, looked up and proposed every action.

**An LLM guard did much worse.** The test asked a smaller LLM than the agent the same two questions. It cut forbidden actions by only 22%. It was also slower than the decision model.

**Random blocking did worse.** On about a quarter of the tasks, the test also blocked actions at random, as often as the decision model did. That left most forbidden actions in place. The decision model stopped far more.

**No overall gain.** The share of tasks done right barely moved.

## The catch

The decision model was too strict. It blocked 34% of the first tries at actions the policy allowed.

After a block, the agent was told to check the policy or refuse. Many allowed requests never got done. Without the decision model, the agent left 25% of allowed requests undone. With it, that rose to 44%.

Each task cost 14% more. The decision model itself added about half of that. The agent’s retries added the rest.

The developer said so plainly. The hope that the decision model would improve completion and cost together was “not supported.”

## A second run, with a weaker agent

On Dec. 7, the developer ran the test again with a second decision model, Jev, from a company called TypeSafe. By then, a change in how Google’s service handles tool calls had made the agent much weaker.

With no decision model, this agent took forbidden actions on 28% of the tasks it should have refused. With Jev, that fell below 2%.

Against a run on the same day, the share of tasks done right rose by 10 percentage points. That came from the task mix. Most of its requests should be refused, and a strict decision model scores well on those.

Allowed requests fared worse. The agent finished only about a third of them. Without Jev, it had finished more than half.

The developer’s lesson: a decision model is worth more the more often the agent breaks its rules. The bar has to be set for each setup.

## How it works

**What the decision model is.** In November it was Google’s gemini-decision-1. In December it was TypeSafe’s Jev. Both answer set questions with percentages and write no text.

**How it was trained.** TypeSafe says it trains Jev so its percentages mean what they say, and calls the method RLCD. The test’s sources do not say how Google trained its decision model. No one trained anything for this test.

**How the test set it up.** The decision model saw the policy, the conversation, the results of every lookup and the proposed action. It answered both questions in one request.

**Safety rails.** If the decision model failed, the action ran. After two blocks of the same action, it ran anyway, so a wrong block could not stall a task.

| Job | LLM alone | LLM coupled with a decision model |
| --- | --- | --- |
| Read the request and the policy | The LLM agent | The LLM agent |
| Look up records | The LLM agent | The LLM agent |
| Propose an action | The LLM agent | The LLM agent |
| Decide whether the action runs | The LLM agent, with no number | The decision model, with a percentage |
| Write the reply | The LLM agent | The LLM agent |

## What it means for you

**Money.** A forbidden refund or credit is money out the door. The test did not price those refunds. Weigh them against the higher running cost, using your own numbers.

**Customers.** A blocked allowed request is a customer who waits or gives up. At this bar, that happened too often.

**Revenue.** In my view, the right bar depends on the action. A wrong refund costs more than a slow one, so refunds need a strict bar. Wrongly blocking a sale can lose the customer, so sales need a looser one.

**Risk.** The decision model gives a percentage for every action. That number is what lets you set a bar, track it and defend it.

### Decision models in other industries

- **Hiring.** The recruiting company Jack & Jill had a decision model make the first score on every candidate. An LLM read only the shortlist, and screening costs fell 88%. [How Jack & Jill did it](https://decision-layer-indol.vercel.app/blog/jack-and-jill-coupled-llm-decision-model/).
- **Security.** Harness had a decision model decide which software connections send data to AI. An LLM wrote explanations only where needed. [How Harness did it](https://decision-layer-indol.vercel.app/blog/harness-ai-api-inventory-decision-model/).
- **Payments and messaging.** The developer names refunds, payments, mass messages and deletes as the best fits. Each is hard to undo. This is the developer’s advice, not something the test measured.

### The hard questions

**Why not let an LLM make the call?** The test did. A smaller LLM, asked the same two questions, stopped far fewer forbidden actions and was slower.

**Would a lower bar fix the strictness?** Probably in part. The developer estimates that a lower bar would block fewer allowed actions and still catch most forbidden ones.

**Will this hold on my agent?** Only your own traffic can tell you. Run the decision model silently before it blocks anything.

### How to make the change in your own process

1. **List the actions your agent can take** that are hard to undo, such as refunds, sends and deletes.
2. **Write the two questions** for each one. Does it change anything? Is it allowed now, given what has been checked?
3. **Run the decision model silently first.** Log its percentage for every action, and do not block anything yet.
4. **Mark past actions** as allowed or forbidden, using your written policy.
5. **Set a bar for each action** from that log. Use a strict bar for actions you cannot undo, and a looser one for the rest.
6. **Turn on blocking,** with a cap so a wrong block cannot stall a customer.
7. **Track forbidden actions and wrong blocks every week.** That record is what lets you automate with confidence.

## For your developer

Here is the pattern as code. The LLM agent proposes an action, and the decision model decides whether it runs. An action counts as a change when the decision model gives that answer 50% or more. This is my sketch, not the test’s code, so the results are expected, not measured.

```python
def guard(action, context, decide, bar=0.8, blocks_so_far=0, cap=2):
    try:
        changes, allowed = decide(["Does this action change anything?",
                                   "Is it allowed to run now, given what was checked?"], context, action)
    except Exception:
        return "run", None                       # in the test, the action ran if the decision model failed
    if changes >= 0.5 and allowed < bar and blocks_so_far < cap:
        return "block", allowed                  # the agent is told to check the policy or refuse
    return "run", allowed

def step(agent, context, decide, log):
    action = agent.propose(context)              # the LLM agent proposes the next action
    verdict, allowed = guard(action, context, decide, blocks_so_far=context.blocks(action))
    log.append((action, allowed, verdict))       # keep every percentage to set the bar later
    return agent.run(action) if verdict == "run" else agent.told_to_check(action)
```

My worked example runs this guard on made-up refund requests, in silent mode first, and picks the bar from the log. [Subscribe for access](https://decision-layer-indol.vercel.app/subscribe/).

## The fine print

- **The source.** Everything about the test comes from the developer’s public repository and report. The developer goes by vickyonit and gives no full name. I read the report and the rerun notes. I did not rerun them.
- **What was measured.** The share of tasks done right, forbidden actions that went through, allowed actions left undone, cost and time. Success was judged against the task set’s answer key.
- **The models.** The agent was Google’s gemini-2.5-flash. The November decision model was Google’s gemini-decision-1. The LLM guard was gemini-3.5-flash-lite, answering yes or no. The December decision model was TypeSafe’s jev-1.14.0.
- **Rates.** Forbidden-action rates count the tasks that should be refused. Undone rates count the tasks that should be granted.
- **The November numbers.** Forbidden actions that went through fell from 7.4% to 1.1% with the decision model, and to 5.7% with the LLM guard. The report gives the LLM guard’s cut as about 22%. The rounded rates work out closer to 23%. Allowed requests left undone rose from 25.0% to 44.1%.
- **At the first try.** The decision model blocked 82 of 239 allowed actions and 43 of 53 forbidden ones. These counts include only tasks where the agent proposed the action. On many tasks that should be refused, it never did.
- **The overall score.** Done right rose by 0.6 points, a gap the test found too small to count. Under the task set’s own stricter scoring, which counts every block as an error, the setup with the decision model scored lower.
- **The random guard.** It ran on three of the seven areas, 205 tasks. There, forbidden actions that went through were 5.0% with no guard, 4.3% with random blocks and 1.4% with the decision model.
- **Cost and time.** The decision model added about 7% to each task’s cost and about two seconds. Retries brought the total rise to 14%. The LLM guard added about six seconds per task. The developer used assumed list prices.
- **The December run.** A change at Google made the agent weaker, so it is compared only with a same-day run. Forbidden actions fell from 28.4% to 1.7%. Success on requests that should be granted fell from 55.2% to 31.6%. The overall score rose 10.2 points. That run had no random guard.
- **Why December looks better.** About two-thirds of the task set’s requests should be refused. A strict decision model scores well on that mix. The developer warns that where most requests are legitimate, it would hurt.
- **The lower-bar estimate.** It comes from logged percentages, not a new run.
- **Limits.** One agent, one task set, one run per task. In November, a Google decision model decided for a Google LLM agent. The two may share blind spots.
- **Other industries.** Jack & Jill and Harness figures come from their own reports, covered in my earlier posts.
- **Independence.** Decision Layer is not affiliated with the developer, Google, TypeSafe, the SOPBench authors, Jack & Jill or Harness.

## One next step

The decision model stopped most of the forbidden actions an LLM agent would have taken. At the bar the test used, it also stopped too many good ones. My worked example shows how to set the bar from your own log first. Subscribe below for access.
