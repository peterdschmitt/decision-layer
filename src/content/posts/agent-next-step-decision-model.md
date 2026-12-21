---
title: "In a lab test, a decision model picked an agent’s next steps, cutting costs over 40%"
dek: "Stop using LLMs alone to run AI agents. Three researchers let an LLM write and a decision model choose each next step. Cheaper LLMs in the decision model’s place cost more or ran slower."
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
    label: "of the first task’s cost went to deciding next steps"
  - value: "40 of 40"
    label: "decision-model runs finished in the fewest possible steps"
  - value: "8x"
    label: "the cost when a small LLM, Claude Haiku, chose"
statsNote: "These numbers come from one lab study by three researchers at Talkdesk, posted Nov. 24, 2026. The team wrote the tasks. Costs use list prices, not invoices."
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

Stop using LLMs alone to run AI agents. In a lab test, an agent spent 42.5% of its cost on one task just deciding what to do next. Researchers at Talkdesk ran the test. Talkdesk makes software for customer-service centers.

The agent had one job. For each requested software change, it wrote three short documents. The first was a plan, the second a task list. The third compared the two.

One LLM did everything. It wrote each document. It also chose the next document, confirmed the files existed and decided when to stop.

The authors put it plainly: “An agent can spend almost as much deciding what to do as doing it.”

An LLM can choose an agent’s next step, but it gives no number for how likely that choice is right. So every step carries an unknown risk.

However, when coupled with a decision model, the agent cost more than 40% less on every task. The LLM only wrote. A decision model, an AI that only picks from a list of options, chose each next step. It also decided when the work was done.

Zhikai Cheng, Shuanghu Wang and Li Jiang tested that split on four tasks.

## How it worked

A decision model gets a text and a list of options. It picks one and gives every option a percentage. It never writes text.

**The LLM’s job.** Sol, a strong LLM from OpenAI, wrote all three documents in every version of the test. Its instructions never changed.

**The decision model’s job.** After each document, Jev, a decision model from TypeSafe, read the request, the files so far and what had happened. It then picked one of four options. Write the plan, write the task list, write the comparison, or stop.

**The rules in code.** Plain code refused to stop a run while a document was missing. It also capped each run at 80 requests.

**The test setup.** The team compared each new setup with runs where Sol did everything. They ran 10 matched pairs of runs for each setup.

## What the test showed

**Cost fell on every task.** On each of the four tasks, the bill fell by more than 40%.

**Time fell too.** On the first task, runs took about a third less time. On the others, time fell by about 13%.

**Jev took the shortest path every time.** That held in all 40 of its runs. It wrote the three documents, then stopped.

**Letting Jev answer only whether the files existed barely helped.** In that version, Sol still chose every step. On the first task, the full run cost just 1.8% less. The savings came from choosing the next step.

## The twist: other LLMs in the deciding seat cost more

The obvious fix is a cheaper LLM for the deciding. The team tried that too.

**Claude Haiku, a small LLM from Anthropic, never stopped on its own.** On the first task, every run hit the 80-request cap. Cost rose to more than eight times Sol alone.

**Luna, a small LLM from OpenAI, saved nothing on the first task.** Its runs cost about 4% more. They also took about 54% longer.

On the three later tasks, Luna cut cost by about a third. But its runs were slower on average on every one of them.

**Claude Sonnet also did worse.** It costs the same as Sol. It replaced Haiku on the three later tasks. Each of those tasks cost more than Sol alone.

A cheap LLM costs less per choice. But it chose worse. Haiku never chose to stop, so its runs went on until the cap. The authors sum it up: “cheap decisions and cheap workflows are different objectives.”

## A second test: customer service

The team also built 100 moments from a public test set of made-up retail chats. They gave each one to Sol and to Jev. At each moment, the right move was a reply or one of the shop’s tools, such as an order lookup.

Sol and Jev each picked an acceptable move every time. Jev’s choices cost 98% less than Sol’s. On average, its choices took about 72% less time.

## Under the hood

**What the decision model is, and its training.** Jev is TypeSafe’s decision model. The team used it as sold and did not retrain it.

**How the team set it up.** Jev’s top option always won. A bar is the percentage a decision model must reach before its choice stands. The team set no bar.

| Job | LLM alone | LLM coupled with a decision model |
| --- | --- | --- |
| Write each document | The LLM | The LLM |
| Choose the next document, or stop | The LLM | The decision model |
| Answer whether the files exist | The LLM | The decision model |
| Refuse to stop with a document missing | Code | Code |

## What it means for you

**Money.** An agent pays for every request, including the ones that only decide. On the first task, the deciding took 42.5% of the bill. Moving it to a decision model cut more than 40% on every task.

**Customers.** In the retail test, Jev picked an acceptable move as often as Sol. It also answered faster.

**Revenue.** In my view, a cheaper agent can take on work that did not pay before. The authors name customer-service queues as a next use. The study did not measure revenue.

**Risk.** With an LLM deciding, every step has an unknown risk. Claude Haiku kept going until the cap stopped it. With the coupling, Jev gives each choice a percentage. This study did not test whether those percentages were right.

### Decision models in other industries

- **Hiring.** The recruiting company Jack & Jill had a decision model make the first score on every candidate. An LLM read only the shortlist, and screening costs fell 88%. [How Jack & Jill did it](/blog/jack-and-jill-coupled-llm-decision-model/).
- **Security.** Harness had a decision model decide which software connections send data to AI. An LLM wrote explanations only where needed. [How Harness did it](/blog/harness-ai-api-inventory-decision-model/).
- **Insurance claims.** An agent that builds a claim file faces a choice at every step, such as asking for photos or closing the file. A decision model could choose, and an LLM could write each request. This is my suggestion, not something the study tested.

### The hard questions

**Were the documents as good?** Nobody graded them blind. The authors write that taking the shortest path does not prove the documents were the best possible.

**Why not just use a cheaper LLM to decide?** In this test, that raised costs or slowed runs on every task.

**Is the saving real money?** It is a lab result at list prices, not invoices.

**Does this fit my agent?** It fits when the next step is one of a fixed list. It does not fit when the agent has to invent its next step.

### How to make the change in your own process

1. **List every step your agent can take next,** including stop.
2. **Log which step your LLM picks today,** and what each run costs.
3. **Ask a decision model the same question** at each step.
4. **Keep hard rules in code,** such as a request cap and no stopping with work missing.
5. **Set a bar.** Below it, let the LLM choose as before. The study did not test this step.
6. **Compare cost, time and output quality** on runs the decision model has never seen.

## For your developer

Here is the pattern as code. The LLM writes. The decision model picks the next step from a fixed list. Code enforces the hard rules, and unsure choices go back to the LLM. That last part is my addition, not the study’s. This is my sketch, so the results are expected, not measured.

```python
STEPS = ["write_plan", "write_tasks", "write_comparison", "stop"]
NEEDED = ("plan", "tasks", "comparison")

def run_agent(request, decide, write, llm_choose, bar=0.80, cap=80):
    files, history, requests = {}, [], 0
    while requests < cap:                                  # hard rule: a cap on model requests
        chances = decide(request, files, history, STEPS)   # the decision model: {step: chance}
        requests += 1
        step = max(chances, key=chances.get)
        if chances[step] < bar:
            step = llm_choose(request, files, history, STEPS)  # unsure: the LLM chooses
            requests += 1
        history.append(step)
        if step == "stop":
            if all(name in files for name in NEEDED):      # hard rule: no stop with work missing
                return files
            continue
        if requests >= cap:
            break
        name = step.removeprefix("write_")
        files[name] = write(name, request, files)          # the LLM writes
        requests += 1
    return files
```

My worked example runs this loop on made-up requests. It compares an LLM that picks its own steps with the coupled loop, and counts the requests each one makes. [Subscribe for access](/subscribe/).

## The fine print

- **The source.** Everything comes from “The Control-Flow Tax,” by Zhikai Cheng, Shuanghu Wang and Li Jiang of Talkdesk. It was posted on arXiv on Nov. 24, 2026. It is a preprint, not yet peer reviewed. I read the full text.
- **Status.** It is a lab study on tasks the team wrote. Nothing was deployed. The team saw the first task while building the setup, so only the other three were fresh.
- **The tasks.** The agent wrote documents only. It wrote no code and ran no tests.
- **The models.** The writing LLM was OpenAI’s GPT-6.1 Sol. The decision model was TypeSafe’s Jev 1.13. The low-cost LLMs tested in the deciding seat were Anthropic’s Claude Haiku and OpenAI’s GPT-6 Luna. On the three later tasks, Claude Sonnet replaced Haiku. The paper prices Sonnet the same as Sol.
- **The cost of deciding.** On the first task, deciding took 42.5% of the cost when Sol did everything. It also took about two thirds of the text sent to the models.
- **Cost results.** On the first task, Jev cut full-run cost by 49.6%. The paper gives a likely range of 42.9% to 56.3%. On the three later tasks, the cuts were 41.6%, 42.9% and 40.5%.
- **The first task’s comparison.** The Sol-only runs paired with Jev happened to cost more than usual. Against typical Sol-only runs, I estimate Jev saved about 43%.
- **Time.** On the first task, Jev cut elapsed time by 33.2%. On the later tasks, it cut time by 12.9%, 13.4% and 14.4%. Those later runs shared machines with other runs.
- **Shortest path.** Jev finished every one of its 40 runs in the fewest possible requests.
- **Handing over only the file question.** With Jev answering only the yes-or-no file question, the first task’s cost fell 1.8%. On one later task it rose.
- **Claude Haiku.** On the first task, cost rose 734% and time rose 592%. All 10 of its runs hit the 80-request cap.
- **Luna.** On the first task, cost rose 3.7% and time 53.6%. On the later tasks, Luna cut cost by about a third, but its runs were slower on average on every task.
- **Claude Sonnet.** On the later tasks, cost rose 11.2%, 42.2% and 39.7%.
- **Scale.** The study used 480 valid runs. Ten hit the request cap.
- **Customer-service test.** It used 100 moments built from a public retail test set. Sol and Jev each picked an accepted move in all 100. They picked exactly the same move in 97.
- **Who judged it.** One reviewer on the team decided which moves counted as acceptable. The moments are built, not real conversations.
- **Customer-service cost and time.** Jev cost 97.9% less. Its average choice took 72.3% less time.
- **What was not tested.** The team did not test whether Jev’s percentages matched how often it was right. It sent no unsure choices back to the LLM. Nobody graded the documents blind.
- **Code.** The authors say their code will be public once the paper is published.
- **Prices.** Costs use published list prices, not invoices. No discounts were applied.
- **Statistics.** The authors call their ranges exploratory. They did not correct for running many comparisons.
- **Funding.** The paper gives no funding statement. It declares no tie to TypeSafe.
- **Other industries.** Jack & Jill and Harness figures come from their own reports, covered in my earlier posts.
- **Independence.** Decision Layer, this blog, is not affiliated with Talkdesk, the authors, TypeSafe, OpenAI, Anthropic, Jack & Jill or Harness.

## One next step

Three researchers showed that an agent’s choices can cost nearly as much as its work. A decision model made those choices for far less, while the LLM kept writing. Cheaper LLMs making those choices cost more or ran slower.

In this test, 42.5% of the bill went to deciding. My worked example shows how to find that share in your own agent. Subscribe below for access.
