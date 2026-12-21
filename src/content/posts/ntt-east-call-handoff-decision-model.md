---
title: "In an NTT East test, a decision model made call handoffs 4x faster but cost more"
dek: "Stop using LLMs alone, but count your volume first. An NTT East engineer cut LLM calls sharply with a decision model. At small volume, the rented server cost more than the LLM."
kind: Reality check
readMinutes: 8
author: Peter Schmitt
audience: For leaders whose teams use AI to pass customers to the right person
published: 2026-12-21
lastChecked: 2026-12-21
modelVersion: AWS’s open Strands Decider v2 decision model, with Anthropic’s Claude Haiku 4.5 as the LLM, as tested by an NTT East engineer
stats:
  - value: "4x"
    label: "faster handoffs with the decision model in the chain"
  - value: "81%"
    label: "fewer LLM calls on the same test conversations"
  - value: "14x or more"
    label: "the LLM-only cost, at this very small volume"
statsNote: "All figures come from one engineer’s conference slides, Dec. 19, 2026. The test used 42 conversations and ran once. It is a design example, not a live system."
snapshot:
  - label: "Why it matters"
    text: "When an automated system passes a customer to a person, it has to pick the right desk. A wrong pick wastes the customer’s time."
  - label: "What changed"
    text: "Simple rules went first. A decision model picked the desk next. The LLM chose only when the decision model could not settle it."
  - label: "Why an LLM alone falls short"
    text: "The LLM picks a desk with no reliable number for how sure it is. Every handoff carries an unknown risk."
  - label: "What to do"
    text: "Use a decision model where you can list the answers. Then check whether your volume pays for the server it runs on."
  - label: "What we haven’t checked"
    text: "The slides don’t say where the 42 conversations came from, what bar was used or whether this runs live."
sources:
  - title: "Shichijo Yuhi (NTT East): Designing agents that don’t let the LLM decide everything, AI Builders Day 2026 slides (Speaker Deck, in Japanese)"
    url: https://speakerdeck.com/shichijoyuhi/20261219-ai-builders-day-2026-decision-upload
    grade: Company report
  - title: "revsystem: AI Builders Day 2026 attendee notes (Qiita, Dec. 21, 2026, in Japanese)"
    url: https://qiita.com/revsystem/items/affcca6225d495ecfc89
    grade: Independent reporting
---

A customer writes to an automated help desk: “My package arrived, but my credit card shows a double charge. Please fix it.” The system has to hand the customer to a person. Which desk should it pick?

Shichijo Yuhi, an engineer at NTT East, the Japanese telecom company, tested that question four ways. Shichijo showed the results at an AWS user conference in Japan on Saturday.

The right answer for that customer is billing. The choices were billing, delivery, tech support and a general front desk.

Stop using LLMs alone. When an LLM picks the desk, it gives no reliable number for how sure it is. Every handoff carries an unknown risk.

However, when coupled with a decision model, the LLM chose a desk for only 8 of 42 test conversations. Handoffs came about 4 times faster.

A decision model is an AI that picks answers from a fixed list. For each option, it gives a percentage for how sure it is.

Then came the bill. At this small volume, the setup with the decision model cost far more than the LLM alone.

## The four setups

Shichijo ran the same 42 conversations through four setups. The first sent every conversation to an LLM, Claude Haiku. It picked the right desk 41 times.

The second tried fixed rules first. A rule might send a call on a dedicated phone line straight to its desk. Rules settled some conversations, and the LLM took the rest. It also got 41 right.

The third added a decision model between the rules and the LLM. It used Strands Decider, an open decision model from AWS. The LLM chose only when the decision model could not settle it. This setup got 40 right.

The fourth used rules alone, with no AI. It got only 28 right.

| Setup | Right desk | LLM asked | Average wait |
| --- | --- | --- | --- |
| LLM only | 41 of 42 | Every time | About 1 second |
| Rules, then LLM | 41 of 42 | 30 times | Under a second |
| Rules, then decision model, then LLM | 40 of 42 | 8 times | About a quarter second |
| Rules only | 28 of 42 | Never | Almost none |

## The bill

The decision model does not run on a pay-per-use service here. It runs on a graphics-chip server that NTT East’s engineer rents from AWS by the hour.

For these test conversations, the LLM-only setup was the cheapest of the three that used AI. The setup with the decision model cost at least 14 times as much. Almost all of that was the server.

Shichijo said it plainly on a slide. For problems a cheap LLM can handle, leaving them to the LLM may cost less.

In my view, the lesson is volume. A rented server costs about the same per hour whether it sorts a few conversations or thousands. The LLM charges for each one.

## How it works

**Rules first.** Some handoffs need no judgment. A call to a dedicated line goes to that desk.

**The decision model next.** It reads the conversation and gives a percentage for each desk. It decides what happens next: send the customer to that desk, or pass the case on.

**The LLM last.** It picks a desk only when the rules and the decision model can’t. Shichijo’s rule of thumb: use the LLM where the job needs writing, like a summary for the person taking over.

**A switch in the middle.** Shichijo puts the choice behind one small program. Rules, a decision model or an LLM can sit behind it, and a team can swap them without touching the rest of the process.

**Old and new side by side.** In Shichijo’s design for live use, the current method handles most cases. The new one handles a tenth. Where the two disagree, staff confirm the right desk.

## What it means for you

**Money.** A decision model on your own rented server pays off only at volume. At 42 conversations, the LLM was far cheaper. Some decision models are sold by the call instead, which changes the math.

**Customers.** The wait for a handoff fell from about a second to a quarter of a second. On a live call, that is the difference between a pause and none.

**Risk.** The decision model’s setup sent one more customer of 42 to the wrong desk. Rules alone sent a third of them to the wrong desk.

**Revenue.** In my view, a customer who reaches the right person on the first try is more likely to stay. The test did not measure that.

### Decision models in other industries

- **Hiring.** The recruiting company Jack & Jill had a decision model make the first score on every candidate. An LLM read only the shortlist. Screening costs fell 88%. [How Jack & Jill did it](/blog/jack-and-jill-coupled-llm-decision-model/).
- **Security.** Harness had a decision model decide which software connections send data to AI. An LLM wrote explanations only where needed. [How Harness did it](/blog/harness-ai-api-inventory-decision-model/).
- **Insurance.** A claims line could use rules for policy numbers and a decision model to pick the claims team. An LLM could take the unclear cases. This is my suggestion, not something NTT East tested.

### The hard questions

**Is 42 conversations enough?** No. One more mistake in 42 could be chance. Test on thousands of your own conversations.

**Where did the 42 come from?** The slides don’t say. They also don’t give the bar the decision model had to clear.

**Is NTT East using this live?** The slides show a design for live use. They don’t report live results.

**When does the decision model pay for itself?** When your volume spreads the server’s cost thin enough. Work it out with your own prices and your own volume.

**Why did the decision model’s setup still call the LLM?** Some conversations didn’t fit. Those went to the LLM, as the design intends.

### How to make the change in your own process

1. **Write down every handoff choice,** and the desks it can go to.
2. **Give clear-cut cases to rules,** like a dedicated phone line.
3. **Give the rest to a decision model,** with a bar it must clear.
4. **Send what it can’t settle to the LLM.**
5. **Run old and new side by side** and have staff settle disagreements.
6. **Price it at your real volume,** server and LLM together, before you switch.

## For your developer

Here is the pattern as code. Rules go first, the decision model second and the LLM last. A second function checks whether your volume covers the server. This is my sketch, not NTT East’s code, so what it would save is expected, not measured.

```python
BAR = 0.85   # act on the decision model's pick only at this certainty

def pick_desk(convo, rules, decide, llm_pick, desks):
    desk = rules(convo)                        # e.g. a dedicated phone line
    if desk:
        return desk, "rule"
    best, sure = decide(convo, desks)[0]       # billing, delivery, tech, front desk
    if sure >= BAR:
        return best, "decision model"
    return llm_pick(convo, desks), "llm"       # unsure: the LLM chooses

def decision_model_pays(per_month, server_per_month, llm_per_call, share_to_llm):
    with_dm = server_per_month + per_month * share_to_llm * llm_per_call
    llm_only = per_month * llm_per_call        # the server costs the same busy or idle
    return with_dm < llm_only
```

My worked example runs this on made-up conversations with the right desk marked. It counts who picked each desk and finds the volume where the server pays off. [Subscribe for access](/subscribe/).

## The fine print

- **The source.** Slides by Shichijo Yuhi of NTT East for a talk at AI Builders Day 2026, an AWS user-group conference in Japan, on Dec. 19, 2026. The slides were posted to Speaker Deck on Dec. 18. The talk title translates as “Designing agents that don’t let the LLM decide everything.” I read all 23 slides in Japanese. An attendee’s notes on Qiita, Dec. 21, match them.
- **Status.** A test and a design example. The slides do not say the setup is live at NTT East, and they do not report live results.
- **The test.** 42 conversations, one run. The slides do not say whether they were real or written for the test.
- **The models.** Strands Decider v2, in its smallest size, as the decision model. Claude Haiku 4.5 as the LLM. Rules written in code.
- **Accuracy.** LLM only, 41 of 42. Rules then LLM, 41 of 42. Rules, decision model, then LLM, 40 of 42. Rules only, 28 of 42.
- **LLM calls.** 42, 30, 8 and 0 of 42. The cut from 42 to 8 is the 81%.
- **Speed.** Average wait 996 milliseconds for the LLM only, 691 for rules then LLM, 257 with the decision model and 41 for rules only. 996 against 257 is the “4x.”
- **Cost.** Estimated at AWS’s public Tokyo prices for the same 42 conversations. The decision-model setup cost 14 to 27 times the LLM-only setup, almost all of it the graphics-chip server. Rules alone cost almost nothing. The slides give a range because of the server options.
- **Handoff to the LLM.** The slides say the LLM is called when no rule matched and the decision model’s answer fell outside its criteria. They do not give the bar. The 0.85 in my code is my own.
- **Hosting.** On one test server type, 77 of 100 requests sent in a row failed without a queue in front. Starting from zero servers took about 3 to 10 minutes, depending on the AWS service.
- **Amazon.** The slides also cite Amazon’s published move of its internal ticket labels from an LLM to Strands Decider. That is Amazon’s claim, not NTT East’s test.
- **Other industries.** Jack & Jill and Harness figures come from their own reports, covered in my earlier posts. The insurance idea is mine.
- **Independence.** Decision Layer, this blog, is not affiliated with NTT East, AWS, Anthropic, Jack & Jill or Harness.

## One next step

An NTT East engineer put a decision model between rules and an LLM. Handoffs got about 4 times faster, and LLM calls fell sharply. At small volume, the server cost more than the LLM it replaced. Before you switch, price it at your real volume.

My worked example shows how to build the chain and find your break-even point. Subscribe below for access.
