---
title: "How Trustle halved the cost of cloud access decisions without losing accuracy, using a decision model"
dek: "Stop using LLMs alone. Trustle let a decision model pick the access role first, and sent only unsure requests to an LLM. In a test, cost fell by about half."
kind: Comparison
readMinutes: 8
author: Peter Schmitt
audience: For leaders who decide who gets access to what
published: 2026-12-02
lastChecked: 2026-12-02
modelVersion: jev-1.14.0 from TypeSafe as the decision model and Google’s Gemini 3.8-flash as the LLM, as run in Trustle’s October test
stats:
  - value: "98.5%"
    label: "of roles right with both models, matching the LLM alone"
  - value: "53%"
    label: "lower model cost than the LLM alone"
  - value: "44%"
    label: "of requests sent on to the LLM"
  - value: "0.1 s"
    label: "wait when the decision model was sure, against 3.4 seconds"
statsNote: "All numbers come from one Trustle test, published Oct. 30, 2026."
snapshot:
  - label: "Why it matters"
    text: "Every request for cloud access needs the narrowest role that does the job. An over-broad role gives a mistake or an attacker more reach."
  - label: "Where the money is"
    text: "The LLM did the job well, but it cost more and kept people waiting. The pair cut model cost by about half."
  - label: "Why AI alone hasn’t delivered it"
    text: "The LLM sometimes gave a different answer when asked again. Any confidence it states is text it wrote, not a measurement."
  - label: "What to do"
    text: "Let a decision model settle the clear requests. Send only the unsure ones to the LLM."
  - label: "What we haven’t checked"
    text: "The test was small, and Trustle wrote the answers. Trustle has not said the setup is live for customers."
sources:
  - title: "Trustle engineering blog: Testing Jev on Least-Privilege Access Decisions, by Adam Guymon (Oct. 30, 2026)"
    url: https://www.trustle.com/post/jev-least-privilege
    grade: Company report
  - title: "Hacker News discussion: Testing Jev for IAM Access Decisions (Nov. 9, 2026)"
    url: https://news.ycombinator.com/item?id=50433274
    grade: Independent reporting
  - title: "Kiseki Labs blog: LLM Classification Cost vs Accuracy, We Tested TypeSafe AI’s Jev (Sept. 27, 2026)"
    url: https://kisekilabs.com/blog/llm-classification-cost-typesafe-jev/
    grade: Company report
  - title: "TypeSafe docs: Models (how Jev is trained and customized)"
    url: https://docs.typesafe.ai/models.md
    grade: Official docs
  - title: "TypeSafe docs: Machine learning primer (RLCD and calibrated decisions)"
    url: https://docs.typesafe.ai/introduction/machine-learning-primer.md
    grade: Official docs
  - title: "Glean engineering blog: zero-shot classifier for expert handoffs (Sept. 2026)"
    url: https://www.glean.com/blog/jev-zero-shot-classifier
    grade: Company report
---

Here is an example request from a test by Trustle, a cloud security company. A user needs to read one password that a company keeps in the cloud. To get it, someone must grant them a role, a bundle of permissions.

The right role reads stored passwords and little else. For a request like this, Trustle’s old search ranking put a role with 2,563 permissions first. That role can read security settings across the whole company.

An over-broad role gives a mistake or an attacker more reach. Trustle’s old ranking picked an over-broad role 27% of the time.

So Trustle tested an LLM, Google’s Gemini. It got the role right almost every time. But it was slow and cost more, and it sometimes gave a different answer when asked again.

Trustle also points out that any confidence an LLM states is text it wrote, not a measurement.

That is the unknown risk of an LLM alone. Stop using LLMs alone.

However, when coupled with a decision model, the LLM kept its accuracy at about half the cost.

A decision model is an AI that answers fixed questions. It gives each possible answer a percentage. It never writes a word. Trustle used Jev, from a company called TypeSafe.

In Trustle’s test, the decision model answered first. The LLM saw only the requests it was unsure about. Most requests got an answer in a tenth of a second.

I like this test because Trustle ran all three: the LLM alone, the decision model alone and the two together. Only the two together did well on every count.

## Four ways to pick a role

Trustle ran four setups on the same test requests.

| Who picks the role | Right role | Over-broad role | Sent to the LLM | Model cost, against the LLM alone | Typical wait |
| --- | --- | --- | --- | --- | --- |
| Old search ranking | 30% | 27% | None | Not given | Not given |
| The LLM alone | 98.0% | 1.0% | All | Same | 3.4 seconds |
| The decision model alone | 91.4% | 1.5% | None | 97% less | 0.1 seconds |
| The two together: decision model first, the LLM if unsure | 98.5% | 0.5% | 44% | 53% less | 0.1 seconds for most |

**The old search ranking.** It sorted the candidate roles and put one on top. It was right less than a third of the time.

**The LLM alone.** It was nearly always right. It typically took 3.4 seconds. On about 6% of requests, it did not give the same answer on all three runs.

**The decision model alone.** It was fast and cheap, but wrong more often than the LLM. It was not good enough on its own.

**The two together.** The decision model decided first. When it was unsure, the request went to the LLM. That kept the LLM’s accuracy and cut its workload by more than half.

## Who did it

Trustle sells software that manages cloud access for people and AI agents. Its aim is least privilege: everyone gets only the access the job needs.

Adam Guymon wrote up the test on Trustle’s engineering blog on Oct. 30.

## How it worked before

A user asks for access in plain words. Trustle’s tool lists candidate roles. Then something must pick one.

The old search ranking often put a big, general role on top. Trustle tested Gemini 3.8-flash, an LLM from Google, on the same job.

Trustle names the LLM’s problems plainly. It gets costly over thousands of decisions a day, and slow enough to frustrate users. It can give different answers to the same question. Its test suite even tracks one failure: the LLM naming a role that does not exist.

## What changed, step by step

**1. Ask one narrow question.** Pick the role that lets the user do exactly what they asked, with the least extra access.

**2. List the options.** Each candidate role is an option, with a short description and its number of permissions.

**3. Add “none of these.”** If no listed role fits, the decision model can say so. It cannot invent a role.

**4. Let the decision model answer.** It gives each role a percentage. In Trustle’s example, the narrow password-reading role got 99%.

**5. Set a bar.** A bar is the level of certainty that triggers an action. At or above it, the decision model’s pick stands. Below it, the request goes to the LLM.

**6. Send the unsure ones to the LLM.** These are often vague requests. The LLM picks from the same list of roles.
## How they tested it

Trustle wrote 66 access requests. Some were vague. Some needed two roles. Some came with misleading candidate roles.

Trustle wrote the right answer for each before running anything, and froze it. Each setup then ran three times on the same role lists.

## What happened

**Same accuracy as the LLM.** The two together got 98.5% of roles right. The LLM alone got 98.0%, so the two were about even.

**Over-broad roles stayed rare.** The two together picked one 0.5% of the time. The LLM alone did so 1.0% of the time.

**Half the LLM’s work.** The decision model settled 56% of requests on its own. The other 44% went to the LLM.

**About half the cost.** Model cost fell 53% against the LLM alone.

**Faster for most users.** Requests the decision model settled got an answer in about a tenth of a second. The rest waited for both models.

## Where it fell short

The decision model alone was not good enough. It got 91.4% of roles right, well below the LLM. The coupling is what made it work.

Trustle lists jobs the decision model did badly. It missed roles that gain power indirectly, such as one that can run code under a stronger account. It struggled with counting, such as telling whether a role went past a set limit. It also struggled with requests that need more than one role.

## What Trustle learned about asking

Trustle also used the decision model to rate how risky a role is. The first try asked a broad question, scored on a five-point scale. Almost every answer came back the same, so the scores told Trustle nothing.

So Trustle split it into narrow questions. Each asked one thing, such as whether the role can read secrets or raise its own access. Code then combined the answers.

The narrow questions worked. Trustle says three habits helped most: narrow questions, a “none of these” option, and word labels instead of number scales.

## How it works

**What the decision model is.** Jev reads text but cannot write it. It picks from the options it is given and puts a percentage on each. It cannot add an option, so it decides what happens next from a fixed list.

**How it is trained.** TypeSafe says it trains Jev so that its percentages can be taken at face value. Jev is not trained on customer requests. You tailor it through what you send, here the role descriptions.

**How Trustle checked the percentages.** Trustle looked at whether high percentages meant right answers. On its surest picks, the decision model was right 96% of the time.

**What the LLM does.** It takes only the requests the decision model is unsure about. It picks from the same candidate list.

| Job | Before | After |
| --- | --- | --- |
| Picking the role on clear requests | The search ranking, or the LLM in tests | The decision model |
| Picking the role on unsure requests | The search ranking, or the LLM in tests | The LLM |
| Rating how risky a role is | Not described | Narrow decision model questions, combined in code |

## What it means for you

**Money.** Model cost fell by about half, with no loss of accuracy. Trustle notes that LLM costs add up over thousands of decisions a day.

**Customers.** In the test, most requests got an answer in a tenth of a second instead of seconds. The unsure ones waited a little longer than with the LLM alone.

**Revenue.** In my view, faster approvals mean people spend less time blocked, waiting to work.

**Risk.** Over-broad roles stayed rare. Each pick by the decision model comes with a percentage. Logged, it shows an auditor how sure the decision model was.

### Decision models in other industries

- **Security.** Harness had a decision model decide which software connections send data to AI. An LLM wrote explanations only where needed. [How Harness did it](https://decision-layer-indol.vercel.app/blog/harness-ai-api-inventory-decision-model/).
- **Hiring.** The recruiting company Jack & Jill had a decision model score every candidate. An LLM read only the shortlist, and screening costs fell 88%. [How Jack & Jill did it](https://decision-layer-indol.vercel.app/blog/jack-and-jill-coupled-llm-decision-model/).
- **Workplace search.** Glean tested a decision model on which expert should take each request. In its offline test, wrong handoffs fell by about two thirds, by my count from [Glean’s published table](https://www.glean.com/blog/jev-zero-shot-classifier).

### The hard questions

**Should every unsure request go to an LLM?** Not always. Anansi News, a Ghanaian news site, tested this on filing stories into sections. On the stories its decision model was unsure about, its old LLM did worse, [in a test by Kiseki Labs, which owns the site](https://kisekilabs.com/blog/llm-classification-cost-typesafe-jev/).

**Can a user trick it into granting a bigger role?** A commenter on Hacker News asked how it holds up against tricks like that. Trustle has not published that test. I would run it before going live.

**Is this worth automating?** Another commenter asked whether picking roles happens often enough to need it. My answer: most users don’t know which of hundreds of roles is the narrowest, and every wrong guess grants too much or too little.

**Who should own this?** I would give the bar to whoever owns access policy, often the head of security. They decide how sure the decision model must be before its pick stands.

### How to make the change in your own process

1. **Find the decision** where your team or an LLM picks one option from a list.
2. **Write down the right answer** for past cases, and freeze it before testing.
3. **Ask a decision model one narrow question,** with “none of these” as an option.
4. **Check that its surest picks are right** on your cases.
5. **Set a bar.** Above it, the pick stands. Below it, send the case to the LLM.
6. **Count the costly mistakes,** such as over-broad roles, for every setup.
7. **Check that the LLM beats the decision model** on the unsure cases before you send them there.

## For your developer

Here is the pattern as code. The decision model picks first. Below the bar, the LLM picks from the same list. This is my sketch, not Trustle’s code. I haven’t run it on real access requests, so the results are expected, not measured.

```python
QUESTION = "Pick the role that lets the user do exactly what they asked, with the least extra access."
NONE = "none of these"

def pick_role(request, roles, decide, llm_pick, bar=0.90):
    labels = [f"{r['name']}: {r['does']} ({r['permissions']} permissions)" for r in roles] + [NONE]
    try:
        p = decide(QUESTION, request, labels)             # a percentage for every option
        best = max(p, key=p.get)
        if p[best] >= bar:
            if best == NONE:
                return None, "no role fits: ask the user"
            return roles[labels.index(best)], "decision model"
    except Exception:
        pass                                             # decision model down: ask the LLM
    pick = llm_pick(QUESTION, request, labels)           # the LLM sees the same list
    if pick in labels and pick != NONE:
        return roles[labels.index(pick)], "LLM"
    return None, "person"                                # no valid pick: a person decides
```

My worked example adds the four-way count against an answer key, including over-broad picks. [Subscribe for access](https://decision-layer-indol.vercel.app/subscribe/).

## The fine print

- **The source.** Everything about the test comes from Trustle’s post by Adam Guymon, dated Oct. 30, 2026. The post does not give a job title. I have not rerun the test. It is a company test. Trustle has not said the setup is live for customers.
- **The requests.** Trustle wrote all 66 requests and their answers. Each setup ran three times, so about 198 decisions each.
- **Over-broad roles.** Across those runs, the gap between the pair and the LLM is about one decision against two. That is too few to call a difference.
- **The bar.** Trustle does not say which bar produced the pair’s results. A bar of 90%, set in advance, got 97.9% right on separate test cases. Gemini got 97.2% on those cases. Trustle does not say how many there were.
- **The surest picks.** These are the decision model’s picks at 90% or more. They are not the same set as the 56% it settled in the two-together setup.
- **The cost.** Trustle gives prices per thousand decisions. I turned them into percentages. Requests sent to the LLM pay for both models.
- **Live use.** Trustle says it added the decision model to its assistant’s role suggestions. It does not say whether customers use it. It gives no revenue or yearly cost figures.
- **The wait.** The LLM’s slowest 5% of answers took 11.2 seconds. Requests sent on to the LLM wait for both models.
- **Same answer every time.** Gemini gave the same answer on all three runs for 94% of requests. The decision model did so for 97%. Trustle gives no figure for the pair.
- **Follow-up questions.** On vague requests, Trustle reports the old ranking asked the user for more detail 14% of the time. Gemini did so 98% of the time. The decision model and the two together did so every time. Trustle does not say how the decision model asks.
- **The example role.** The 2,563-permission role came first for “a similar request,” in Trustle’s words.
- **Risk scores.** Trustle then tuned how code combines the narrow answers. The scores moved closer to an unnamed outside reference. That test used 110 public Google Cloud roles.
- **Hacker News.** The thread from Nov. 9 had three comments. Trustle did not reply there.
- **Anansi News.** Kiseki Labs published the test on Sept. 27, 2026. It used 540 real articles, judged against Claude Opus 5, an LLM, not people. Below 70% certainty, its old LLM matched the judge 37% of the time. The decision model matched it 69% of the time. The change was in code review, not live.
- **Models.** The decision model was jev-1.14.0. The LLM was Gemini 3.8-flash.
- **Training data.** TypeSafe has not published what data Jev was trained on.
- **Independence.** Decision Layer is not affiliated with Trustle, TypeSafe, Google, Kiseki Labs, Anansi News, Glean, Harness or Jack & Jill.

## One next step

Trustle’s pair kept the LLM’s accuracy at about half the cost. My worked example runs the same four-way count on your own past decisions. Subscribe below for access.
