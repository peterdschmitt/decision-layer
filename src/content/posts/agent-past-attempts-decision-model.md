---
title: "Amazon researchers nearly doubled an AI agent’s success by coupling an LLM with a decision model"
dek: "Stop using LLMs alone. Amazon researchers let an LLM write advice from an AI agent’s past work. A decision model decided what the agent got told. Success nearly doubled, to 86%."
kind: Explainer
readMinutes: 8
author: Peter Schmitt
audience: For leaders whose teams run AI agents on the same kinds of work again and again
published: 2026-12-24
lastChecked: 2026-12-24
modelVersion: Strands Decider 12B v2 as the decision model, with Anthropic’s Claude Sonnet 5 as the LLM, as tested by researchers at Amazon, the University of Illinois and the Chinese University of Hong Kong
stats:
  - value: "86%"
    label: "passed when a decision model chose the LLM’s advice"
  - value: "44%"
    label: "passed when the agent read its raw history"
  - value: "36%"
    label: "lower cost per finished task than with raw history"
statsNote: "From a research paper posted Dec. 23, 2026. The tests used public tasks with automatic answer checks. The authors call it a research prototype, not a live system."
snapshot:
  - label: "Why it matters"
    text: "AI agents that repeat work build up a record of what passed and failed. Some of that record comes from unrelated jobs, and some of it misleads."
  - label: "What changed"
    text: "An LLM writes advice from the record. A decision model decides which past attempts apply and which advice the record backs up."
  - label: "Why an LLM alone falls short"
    text: "An LLM that sums up a record and then judges its own summary is grading its own work. That is an unknown risk."
  - label: "What to do"
    text: "Keep your agent as it is. Put an LLM and a decision model between its history and its next task."
  - label: "What nobody tested"
    text: "The researchers did not test an LLM in the decision model’s place. So nobody knows how much of the gain the decision model delivers."
sources:
  - title: "Zhang, Xu, Lee, Xiao, Uma Naresh and Lin: Judge Before You Reuse: Experience Management with Decision Models for LLM Agents (arXiv, Dec. 23, 2026)"
    url: https://arxiv.org/abs/2612.38590
    grade: Company report
  - title: "Strands Decider, the open decision model used in the test (GitHub)"
    url: https://github.com/strands-labs/strands-decider
    grade: Official docs
---

Picture an AI agent told to audit a distribution center’s records. It does the work, and an automatic test rejects it. The totals were not rounded to two decimals. Nobody had told the agent that rule.

The agent has failed this way before, on other runs. The lesson is somewhere in its history.

But that history also holds runs from unrelated jobs. Some failed because a server broke. One passed by copying the expected answer.

Haoting Zhang and five colleagues wrote the paper. Four of the six work at Amazon. They asked how an agent should learn from a history like that.

Their answer was to let a large language model, or LLM, propose the lessons. A decision model decides which ones the agent gets. A decision model is an AI that picks answers from a fixed list. It also says how sure it is.

Reading its raw history, the agent passed 44% of the test tasks.

However, when an LLM was coupled with a decision model that chose which advice the agent got, the agent passed 86%.

## What they built

The team calls it the Experience Management Agent, or EMA. It sits between the agent’s history and its next task. The agent itself does not change.

Before each task, EMA hands the agent a short package of advice. Each piece of advice points to the past runs that back it up. One might say: round totals to two decimals. Several failed runs show the rule.

**The LLM proposes.** Anthropic’s Claude Sonnet 5 reads the related runs. It suggests what a passing answer must contain, including rules the instructions left out. Then it writes the advice.

**The decision model decides.** Strands Decider 12B v2 is an open decision model. It answers fixed questions, with a percentage for each answer.

Is this past run related to the new task? Did those runs fail because they broke this rule? Do the cited runs support this piece of advice?

The decision model’s answers decide what happens next: what the agent sees. Unrelated runs are left out. Advice the record doesn’t support is dropped.

In a final review, the LLM can restore a dropped piece. That piece is marked “Unverified.”

The authors explain the split in one line. An LLM that sums up a history and then judges its own summary “grades its own claims.”

## How they tested it

The team used a public set of 166 work tasks, such as auditing distribution centers and planning factory capacity. Each task comes with its own automatic tests. A pass is a pass.

They picked 20 of those tasks. For each one, the agent got a history of 100 earlier attempts. Every setup ran five times on every task.

With no history at all, the agent passed 17% of the time. Given read access to the raw history, it passed 44%.

With EMA’s advice package, it passed 86%. That is nearly double.

It also cost less. The cost of each finished task fell by 36% compared with raw history. That includes the LLM calls that built the advice.

The decision model ran on the team’s own computers. Its cost is not in this figure.

## What the history has to hold

The gain depended on what was in the history.

When the history held no attempts at the task itself, only at similar tasks, EMA still doubled the pass rate. With raw history, the agent passed 26%. With EMA, it passed 52%.

When the history held only unrelated work, the gain was small. It was too small to rule out chance.

More history helped, too. A separate test varied how much history the agent had. With 10 past attempts, the agent using EMA passed a third of the time.

With a thousand past attempts, it passed 88% of the time.

The researchers also tried plain search. It handed the agent the past runs that looked most like the new task.

Plain search did not get better with more history. Its pass rate stayed near 30%. It dropped as the history kept growing.

The authors’ explanation is simple. A run can look like the new task without applying to it.

## A second test

On a second public test, an agent worked through everyday apps like email and music. The agent using EMA passed 72% of the tasks.

The strongest rival method passed 74%. The difference was within chance.

But that method fed the agent a playbook of about 400,000 characters on every task. EMA’s package was about 15,000.

Across all the tasks, EMA cost 83% less than that rival.

## How it works

**The bar.** The decision model gives a percentage for each answer. The bar is how sure it must be before EMA accepts an answer. The team running EMA sets it.

EMA also counts how many runs support each piece of advice.

**A record of every call.** EMA keeps every question it asked and every answer it got. Each piece of advice can be traced to the decisions that let it in.

**Honest labels.** Each piece of advice carries a label saying what backs it.

**Which decision model.** Strands Decider is an open decision model that a team can run on its own machines. The paper does not say how it was trained or tuned for this work.

## What it means for you

**Money.** The cost of each finished task fell by about a third. That includes building the advice. On the app test, the total cost was 83% lower than the strongest rival.

**Your people.** The agent stays the same, so nobody has to rebuild it. In my view, the new work is choosing good questions for the decision model.

**Risk.** An LLM alone that reads a history and grades itself is an unknown risk. Here every piece of advice cites its runs. Each piece the decision model let in has a percentage behind it.

**Revenue.** Not measured. The upside is agents that finish more recurring work on the first try.

### Decision models in other industries

- **Customer service.** In an earlier lab test on made-up retail chats, a decision model picked an AI agent’s next move. Its choices cost 98% less than the LLM’s. [Read that test](/blog/agent-next-step-decision-model/).
- **Health care.** Researchers at Stanford and Ghent let a decision model make the fixed-list choices in ten medical AI systems. Nine of the ten scored higher. [Read about MANTA](/blog/manta-medical-ai-choices-decision-model/).
- **Finance.** A team that closes the books each month could keep every past close. An LLM proposes lessons, and a decision model decides which ones apply to this month. This is my suggestion, not part of the Amazon test.

### The hard questions

**Is the decision model doing the work, or the LLM?** We don’t know. The researchers never tried an LLM in the decision model’s place. The gain comes from the two working together.

**Is 20 tasks enough?** Each setup ran five times on each task. The researchers’ most cautious estimate still shows a gain over raw history. Twenty tasks is a small sample, so test it on your own work.

**Does it work on brand-new work?** Not much. It helps most when the agent has done similar work before.

**Is it running anywhere?** No. The authors write that it is a research prototype, not a live system at their company.

### How to make the change in your own process

1. **Keep every attempt your agent makes,** with the test result and the reason it failed.
2. **Leave the agent alone.** Put the new step in front of it.
3. **Let an LLM propose** the rules and the advice from related past runs.
4. **Let a decision model decide** which runs are related and which advice the record backs up, against a bar you set.
5. **Give the agent a short package,** with a citation and a label on each piece.
6. **Compare pass rates** with and without the package on your own tasks before you rely on it.

## For your developer

Here is the pattern in a few lines. The LLM proposes advice. The decision model decides which past runs apply and which advice the record supports. This is my sketch, not the authors’ code. Any gain from it in your work is expected, not measured.

```python
BAR = 0.80  # how sure the decision model must be

def build_package(task, history, llm, decide):
    related = [run for run in history
               if decide("Is this run related to the task?", task, run)["yes"] >= BAR]
    package = []
    for item in llm.propose_advice(task, related):   # each item cites runs
        cited = [related[i] for i in item["cites"]]
        if decide("Do these runs support this advice?", item["text"], cited)["yes"] >= BAR:
            package.append({**item, "label": "supported"})
    return package   # the agent gets this, not the raw history
```

My worked example runs this on made-up task histories. It compares what an agent is told with raw history, with similarity search and with the package. [Subscribe for access](/subscribe/).

Strands Decider itself is public: [Strands Decider on GitHub](https://github.com/strands-labs/strands-decider), from its makers.

## The fine print

- **The source.** A paper by Haoting Zhang, Te Xu, Jun Xiao and Niranjan Uma Naresh of Amazon, Heng-Yu Lee of the University of Illinois, and Yunduan Lin of the Chinese University of Hong Kong. Posted Dec. 23, 2026, and submitted for publication. I read it in full.
- **The models.** Strands Decider 12B v2 as the decision model, run on the team’s own machines. Claude Sonnet 5 as the LLM inside EMA. The agent doing the work was Claude Code with Claude Sonnet 4.6 on the first test, and an open model, Qwen3-235B, on the second.
- **The first test.** SkillFlow, 166 public tasks in 20 families. 20 target tasks from 10 families, 100 past attempts each, five runs per setup.
- **The 36%.** The cost of each finished task with EMA against raw history, from the paper’s figures. My arithmetic. Even the researchers’ most cautious estimate shows a drop. The decision model’s cost is not included because it ran on the team’s own machines.
- **Less related history.** With attempts only at similar tasks, 52% against 26% with raw history. With only unrelated work, 29% against 21%, a gap within chance.
- **The growth test.** History from 10 to 1,000 attempts, three runs per task. Plain search used a standard retrieval library.
- **The second test.** AppWorld, 168 tasks in nine apps. EMA 72.0%, the strongest rival 74.4%, a gap within chance. The 83% is my arithmetic from the paper’s total costs. The decision model’s cost is not included because it ran on the team’s own machines.
- **Not tested.** An LLM doing the decision model’s job. Live use at any company.
- **Other industries.** Customer service and health care figures come from earlier posts. The finance idea is mine.
- **Independence.** Decision Layer, this blog, is not affiliated with Amazon, Anthropic, the makers of Strands Decider or the universities named.

## One next step

Stop using LLMs alone. Let an LLM propose lessons from your agent’s past work, and let a decision model decide which ones it gets. In this test, that nearly doubled how often the agent passed.

I show you how. My worked example builds the advice package and compares it on your own tasks. Subscribe below for access.
