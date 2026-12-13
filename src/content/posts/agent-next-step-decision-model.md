---
title: "In a lab test, a decision model picked an agent’s next steps, cutting costs over 40%"
dek: "Stop using LLMs alone to run AI agents. Three researchers let an LLM write and a decision model choose each next step. Cheaper LLMs in that seat made costs rise."
kind: Explainer
readMinutes: 8
author: Peter Schmitt
audience: For leaders whose teams are building AI agents that work through several steps
published: 2026-12-13
lastChecked: 2026-12-13
modelVersion: TypeSafe’s Jev 1.13 as the decision model, with OpenAI’s GPT-6.1 Sol as the LLM, as tested by Zhikai Cheng, Shuanghu Wang and Li Jiang
stats:
  - value: "Over 40%"
    label: "lower cost on each of four test tasks"
  - value: "42.5%"
    label: "of the cost went to deciding what came next"
  - value: "40 of 40"
    label: "runs where the decision model took the shortest path"
  - value: "8x"
    label: "the cost when a small LLM made the choices"
statsNote: "All numbers come from one lab study by three researchers at Talkdesk, posted Nov. 24, 2026. The team wrote the tasks. Costs use list prices, not invoices."
snapshot:
  - label: "Why it matters"
    text: "An AI agent keeps choosing what to do next. When its LLM makes those choices, the choosing can cost nearly as much as the work."
  - label: "What changed"
    text: "The LLM kept writing. A decision model chose each next step and when to stop."
  - label: "Why an LLM alone falls short"
    text: "An LLM gives no number for how likely its choice is right. Every step carries an unknown risk."
  - label: "What to do"
    text: "List the steps your agent can take. Let a decision model choose among them. Keep hard rules in code."
  - label: "What we haven’t checked"
    text: "The tasks were made up by the team. Nobody graded the documents blind. The code is not public yet."
sources:
  - title: "Cheng, Wang and Jiang: The Control-Flow Tax (arXiv, Nov. 24, 2026)"
    url: https://arxiv.org/abs/2611.32365
    grade: Independent reporting
---

Three researchers at Talkdesk, a company that makes software for customer-service centers, watched an AI agent spend money. The agent had one job. For each requested software change, it wrote three short documents.

The first was a plan for the change. The second was a task list. The third checked that the two agreed.

One LLM did everything. It wrote each document. It also decided which document came next, checked that the files existed and decided when to stop.

The deciding was the expensive part. On the first task, it took 42.5% of the cost. The authors put it plainly: “An agent can spend almost as much deciding what to do as doing it.”

Stop using LLMs alone. An LLM can choose an agent’s next step, but it gives no number for how likely that choice is right. So every step carries an unknown risk.

However, when coupled with a decision model, the LLM only writes. A decision model decides what happens next, including when the work is done.

Zhikai Cheng, Shuanghu Wang and Li Jiang tested that split. Here is what changed.

## How it worked

A decision model is an AI that only makes choices. It gets a text and a list of options. It picks one and gives every option a percentage. It never writes text.

**The LLM’s job.** Sol, a strong LLM from OpenAI, wrote all three documents in every version of the test. Its instructions never changed.

**The decision model’s job.** After each document, Jev, a decision model from TypeSafe, read the request, the files so far and what had happened. It then picked one of four options. Write the plan, write the task list, write the check, or stop.

**The rules in code.** Plain code refused to stop a run while a document was missing. It also capped each run at 80 requests.

**The comparison.** Each setup was run against fresh runs where Sol did everything. The team ran 10 matched pairs for each one.

## What the test showed

**Cost fell by more than 40% on every task.** On the first task, the bill fell by about half. On each of the other three tasks, it fell by just over 40%.

**Time fell too.** On the first task, runs finished about a third faster. On the other three, time fell by about 13%.

**The decision model never wandered.** In all 40 of its runs, it took the shortest path. It wrote the three documents, then stopped.

**Swapping only the yes-or-no check barely helped.** In one version, Jev took over only the question “do the files exist?” The full run then cost just 1.8% less. The money was in choosing what came next.

## The twist: cheaper LLMs made it worse

The obvious fix is a cheaper LLM for the deciding. The team tried that too.

**Claude Haiku, a small LLM from Anthropic, got stuck.** It kept asking for more documents. Every run hit the request cap, and cost rose more than eightfold.

**Luna, a small LLM from OpenAI, saved nothing on the first task.** Its runs cost about 4% more. They also took about 54% longer.

**Another LLM did no better.** On the other three tasks, Claude Sonnet in the deciding seat raised cost every time.

A cheap LLM costs less per choice. But each wrong choice makes the strong LLM write another document. The authors sum it up: “cheap decisions and cheap workflows are different objectives.”

## A second test: customer service

The team also gave both models 100 moments from customer-service chats. The chats came from a public test set of made-up retail customers. At each moment, the right move was a reply or one of the shop’s tools, such as an order lookup.

Both picked an acceptable move every time. The decision model cost 98% less. Each choice took about 72% less time.

One reviewer on the team judged what counted as acceptable.

## Under the hood

**What the decision model is.** Jev is TypeSafe’s decision model. It reads text and returns a percentage for each option.

**How it was trained.** The team used Jev as sold. They did not retrain it.

**How the team set it up.** Jev’s top option always won. The team set no bar. A bar is the percentage a decision model must reach before its choice stands.

**What was not checked.** The team did not test whether Jev’s percentages matched how often it was right. Nor did it send unsure choices back to the LLM.

| Job | LLM alone | LLM coupled with a decision model |
| --- | --- | --- |
| Write each document | The LLM | The LLM |
| Choose the next document, or stop | The LLM | The decision model |
| Check that the files exist | The LLM | The decision model |
| Refuse to stop with a document missing | Code | Code |

## What it means for you

**Money.** An agent pays for every request, including the ones that only decide. In this test, the deciding cost nearly as much as the writing. Moving it to a decision model cut more than 40% of the bill.

**Customers.** In the retail test, the decision model picked an acceptable move as often as the LLM. It also answered faster, which matters when a customer is waiting.

**Revenue.** In my view, a cheaper agent can take on work that did not pay before. The study did not measure that.

**Risk.** With an LLM deciding, every step has an unknown risk. The small LLM kept going until the cap stopped it. With the coupling, each choice comes with a percentage you can test.

### Decision models in other industries

- **Hiring.** The recruiting company Jack & Jill had a decision model make the first score on every candidate. An LLM read only the shortlist, and screening costs fell 88%. [How Jack & Jill did it](/blog/jack-and-jill-coupled-llm-decision-model/).
- **Security.** Harness had a decision model decide which software connections send data to AI. An LLM wrote explanations only where needed. [How Harness did it](/blog/harness-ai-api-inventory-decision-model/).
- **Insurance claims.** An agent that builds a claim file faces a choice at every step, such as asking for photos or closing the file. A decision model could choose, and an LLM could write each request. This is my suggestion, not something the study tested.

### The hard questions

**Were the documents as good?** Nobody graded them blind. The authors write that taking the shortest path does not prove the documents were the best possible.

**Why not just use a cheaper LLM to decide?** In this test, that raised costs or slowed runs on most tasks. A cheap choice is only cheap if it is also the right one.

**Is the saving real money?** It is a lab result at list prices. The first task’s comparison runs were also unusually costly, which makes that task look better than the others.

**Does this fit my agent?** It fits when the next step is one of a fixed list. It does not fit when the agent has to invent its next step.

### How to make the change in your own process

1. **List every step your agent can take next,** including stop.
2. **Log which step your LLM picks today,** and what each run costs.
3. **Ask a decision model the same question** at each step.
4. **Keep hard rules in code,** such as a request cap and no stopping with work missing.
5. **Set a bar.** Below it, let the LLM choose as before.
6. **Compare cost, time and output quality** on runs the decision model has never seen.

## For your developer

Here is the pattern as code. The LLM writes. The decision model picks the next step from a fixed list. Code enforces the hard rules, and unsure choices go back to the LLM. That last part is my addition, not the study’s. This is my sketch, so the results are expected, not measured.

```python
STEPS = ["write_plan", "write_tasks", "write_check", "stop"]
NEEDED = ("plan", "tasks", "check")

def run_agent(request, decide, write, llm_choose, bar=0.80, cap=80):
    files, history = {}, []
    for _ in range(cap):                                   # hard rule: a request cap
        chances = decide(request, files, history, STEPS)   # the decision model: {step: chance}
        step = max(chances, key=chances.get)
        if chances[step] < bar:
            step = llm_choose(request, files, history, STEPS)  # unsure: the LLM chooses
        history.append(step)
        if step == "stop":
            if all(name in files for name in NEEDED):      # hard rule: no stop with work missing
                return files
            continue
        name = step.removeprefix("write_")
        files[name] = write(name, request, files)          # the LLM writes
    return files
```

My worked example runs this loop on made-up requests. It compares an LLM that picks its own steps with the coupled loop, and counts the requests each one makes. [Subscribe for access](/subscribe/).

The authors say their code will be public once the paper is published.

## The fine print

- **The source.** Everything comes from “The Control-Flow Tax,” by Zhikai Cheng, Shuanghu Wang and Li Jiang of Talkdesk. It was posted on arXiv on Nov. 24, 2026. It is a preprint, not yet peer reviewed. I read the full text.
- **Status.** It is a lab study on tasks the team wrote. Nothing was deployed. The team saw the first task while building the setup, so only the other three were fresh.
- **The tasks.** The agent wrote documents only. It wrote no code and ran no tests.
- **The models.** The writing LLM was OpenAI’s GPT-6.1 Sol. The decision model was TypeSafe’s Jev 1.13. The small LLMs tested in the deciding seat were Anthropic’s Claude Haiku and OpenAI’s GPT-6 Luna. On the three later tasks, Claude Sonnet replaced Haiku.
- **The cost of deciding.** On the first task, deciding took 42.5% of the cost when Sol did everything. It also took about two thirds of the text sent to the models.
- **Cost results.** On the first task, Jev cut full-run cost by 49.6%. The paper gives a likely range of 42.9% to 56.3%. On the three later tasks, the cuts were 41.6%, 42.9% and 40.5%.
- **The first task’s comparison.** Jev’s matched Sol-only runs cost more than the other Sol-only runs on that task. Against those other runs, my own estimate of Jev’s saving is about 43%.
- **Time.** On the first task, Jev cut elapsed time by 33.2%. On the later tasks, it cut time by 12.9%, 13.4% and 14.4%. Those later runs shared machines with other runs.
- **Shortest path.** Jev finished every one of its 40 runs in the fewest possible requests.
- **Swapping only the check.** With Jev on the yes-or-no file check alone, the first task’s cost fell 1.8%. On one later task it rose.
- **Claude Haiku.** On the first task, cost rose 734% and time rose 592%. All 10 of its runs hit the 80-request cap.
- **Luna.** On the first task, cost rose 3.7% and time 53.6%. On the later tasks, Luna cut cost by about a third but slowed every run.
- **Claude Sonnet.** On the later tasks, cost rose 11.2%, 42.2% and 39.7%.
- **Scale.** The study used 480 valid runs. Ten hit the request cap.
- **Customer-service test.** It used 100 moments built from a public retail test set. Sol and Jev each picked an accepted move in all 100. They picked exactly the same move in 97.
- **Customer-service cost and time.** Jev cost 97.9% less. Its average choice took 72.3% less time.
- **Prices.** Costs use published list prices, not invoices. No discounts were applied.
- **Statistics.** The authors call their ranges exploratory. They did not correct for running many comparisons.
- **Funding.** The paper gives no funding statement. It declares no tie to TypeSafe.
- **Other industries.** Jack & Jill and Harness figures come from their own reports, covered in my earlier posts.
- **Independence.** Decision Layer, this blog, is not affiliated with Talkdesk, the authors, TypeSafe, OpenAI, Anthropic, Jack & Jill or Harness.

## One next step

Three researchers showed that an agent’s choices can cost nearly as much as its work. A decision model made those choices for far less, while the LLM kept writing. Cheaper LLMs in the same seat did not.

My worked example shows how to measure that split on your own agent. Subscribe below for access.
