---
title: "How a car-matching site coupled its LLM with a decision model to cut estimated costs 90%"
dek: "Stop using LLMs alone. A car-matching website let a decision model pick first and asked a large LLM only when it was unsure. Its picks matched the LLM alone."
kind: How-to
readMinutes: 8
author: Peter Schmitt
audience: For leaders whose AI recommends a product, a plan or a next step to customers
published: 2026-12-27
lastChecked: 2026-12-27
modelVersion: Microsoft-Decision-1.1 on Azure as the decision model, OpenAI’s gpt-6.2-sol for unsure picks and gpt-6-luna for the sales note, as published by the developer
stats:
  - value: "90%"
    label: "lower cost than asking the large LLM every time"
  - value: "97.8%"
    label: "of test picks matched the large LLM’s own choice"
  - value: "Zero"
    label: "picks broke a budget, seat or parking limit"
  - value: "44"
    label: "real people used it at a live event"
statsNote: "From the developer’s own published results. The fine print says what the test can and can’t show."
snapshot:
  - label: "Why it matters"
    text: "The simple way to build an AI that recommends is to ask a large LLM about every customer. Nomura estimates that costs about ten times as much."
  - label: "What changed"
    text: "A decision model makes the pick. The large LLM is asked only when the decision model is unsure."
  - label: "Why an LLM alone falls short"
    text: "An LLM alone gives no number for how sure it is. That is an unknown risk, and you pay top price on every request."
  - label: "What to do"
    text: "Let a decision model make the pick. Set a bar. The bar is how sure it must be before its pick stands. Send only the unsure cases to your LLM."
  - label: "What we haven’t checked"
    text: "Whether real buyers would agree with the picks. The right answers came from AI models."
sources:
  - title: "nomhiro (Hiroki Nomura): 40 cars nominate you, a hybrid of Microsoft-Decision-1.1 and an LLM (Zenn, Dec. 17, 2026, updated Dec. 22)"
    url: https://zenn.dev/nomhiro/articles/kuruma-draft-decision-llm-hybrid
    grade: Company report
  - title: "nomhiro/proposal-car-use-decision-model: findings (GitHub, published Dec. 27, 2026)"
    url: https://github.com/nomhiro/proposal-car-use-decision-model
    grade: Company report
---

Stop using LLMs alone. An LLM is a large AI model, like the one behind ChatGPT, that writes text and answers questions. Hiroki Nomura, a developer in Japan, built a website that shows a better way.

The site picks a car for you from 40 models. It announces the pick the way a pro baseball team announces its first draft pick. At a live event, 44 people tried it.

The obvious way to build it is to hand every visitor to a large LLM. Nomura priced that too. It works. By Nomura’s estimate from published prices, it costs about ten times as much.

An LLM alone also gives no number for how sure it is. That is an unknown risk.

However, when coupled with a decision model, the large LLM is asked only for the close calls.

A decision model is an AI that picks one answer from a fixed list. It also says how sure it is. Here, it makes the pick, and the large LLM steps in only when the decision model is unsure.

Nomura tested both on 45 made-up buyers. The right answers were the large LLM’s own picks.

The large LLM does not always give the same answer twice. The coupled site matched its picks as often as a second run of the large LLM did. Nomura estimates it cost about 90% less.

## How the site works

A visitor taps a few cards about their life, or types a few lines. Tap “My dog comes too,” and the site passes on “I have a dog, and we go out together” to the decision model. Another card reads “I have a field or a garden.”

Nomura used Microsoft’s decision model, Microsoft-Decision-1.1. The site sends it those answers and asks it dozens of questions in one request. The main one is which of the 40 cars is the best pick. It gives each car a percentage for how sure it is that this car is the one.

Plain code then takes out every car that breaks a hard limit. Too tall for the parking space, too few seats or over budget, and the car is gone. Code also works out the monthly payment.

## When the large LLM steps in

Nomura set a bar. The bar is how sure the decision model must be before its pick stands. Here it is 50%.

If the decision model’s top car is at 50% or more, that car is the pick. No large LLM is asked.

If no car reaches the bar, the decision model is unsure. Then OpenAI’s large LLM, gpt-6.2-sol, picks from the top five cars.

A smaller LLM then writes a short sales note for the winning car. The decision model decides whether the note goes out or gets one rewrite. A rude or pushy note gets the rewrite.

## How Nomura tested it

Nomura had an LLM write 45 made-up buyers for testing. The large LLM picked a car for each one, and those picks became the right answers.

**Same score.** The coupled site matched those answers 97.8% of the time. Running the large LLM alone a second time matched them just as often. So the coupled site did as well as the large LLM repeating itself.

This test favours the large LLM. It wrote the right answers and also made the unsure picks.

**No broken limits.** Not one pick broke a budget, seat or parking limit.

**Cost.** The coupled site cost about 90% less than asking the large LLM every time.

**Who made the picks.** When the decision model cleared the bar, its pick matched the large LLM’s answer every time. Every other buyer went to the large LLM. Nomura’s findings do not say plainly how many that was.

**Why the coupling matters.** Without the large LLM, the decision model and code matched 91.1%. Coupled with it, the site matched 97.8%.

| | A large LLM alone | Coupled with a decision model |
| --- | --- | --- |
| Who makes the pick | The large LLM, every time | The decision model, unless it is unsure |
| How sure is each pick | No number | A percentage on every pick |
| When the large LLM is asked | For every visitor | Only when no car reaches the bar |
| Cost of the top pick | Full price | About 90% less |

## At the live event

At the event, 44 real people used the site. Half of them had a result in 1.7 seconds or less.

The draft-style announcement takes about two seconds to play. Nomura reports that the large LLM, when it was needed, usually finished during it. The slowest visitor waited 6.4 seconds.

The decision model sent two sales notes back for a rewrite. Both rewrites went out.

## The decision model

**What it does.** It gives a percentage for each car. In the same request it answers dozens of yes-or-no questions, such as whether each car fits. It writes no prose.

**How it was trained.** Nomura’s write-up does not say how Microsoft trained Microsoft-Decision-1.1. Nomura did not train it. Nomura changed only the wording of the questions it was asked.

**A catch Nomura found.** The site gives each car a code name when it asks the decision model. Swapping those code names often changed the top pick. So the site asks with three sets of code names, and code averages the answers.

**What still uses an LLM.** The unsure picks and the sales note.

## What it means for you

**Money.** The coupled site cost about a tenth as much as the large LLM alone. Every pick the decision model makes on its own skips the large LLM’s price.

**Customers.** On the test buyers, the coupled site matched the right answers as often as the large LLM alone. Code made sure no pick broke a buyer’s budget, seats or parking.

**Risk.** The decision model gives a percentage on every pick. The unsure ones go to the large LLM, so you know which picks were close calls.

**Revenue.** Not measured. The site was free and is now closed.

### Decision models in other industries

- **Recruiting.** Jack & Jill coupled its LLM with a decision model to screen job candidates. Screening costs fell 88% without losing accuracy. [How Jack & Jill did it](/blog/jack-and-jill-coupled-llm-decision-model/).
- **Online retail.** Rakuten built a decision model to judge whether each product matches a search. Conversion rose 32.3% in a live test that also changed the search engine. [How Rakuten did it](/blog/rakuten-search-decision-model-conversion/).
- **Family software.** An engineer let a decision model choose whose calendar each school event goes on. Each run cost about 70% less. [Read the calendar story](/blog/school-calendar-decision-model-cheaper-llm/).

### The hard questions

**Who decided the right answers?** AI models, not people. Nomura also used a second set of right answers, picked by Claude Opus, another LLM. Against that set, the coupled site matched a little less often than the large LLM alone.

**What about tapping instead of typing?** The test buyers described themselves in writing. Nomura later tested 60 fresh AI-written buyers who only tapped cards. The final version matched the shared answer of several AI raters 55% of the time.

**Did rewording the questions to the decision model help?** Not always. One round raised the score on the buyers Nomura used while rewording, but not on buyers held back for testing. Nomura reported that openly.

### How to make the change in your own process

I drew these steps from how Nomura built the site.

1. **Write down the fixed list** your AI chooses from, such as products, plans or next steps.
2. **Let code enforce the hard limits,** such as budget and size, before the final pick.
3. **Have a decision model score every option** and name its top pick.
4. **Set a bar.** If the decision model’s top pick clears it, that pick stands.
5. **Send only the unsure cases** to your large LLM, with a short list to choose from.
6. **Ask the decision model the same question with different code names for the options,** and average the answers.

## For your developer

Here is the pattern as code. The decision model makes the pick. Code enforces the limits. The large LLM sees only the unsure cases. This is my sketch, not Nomura’s code. Any gain from it in your work is expected, not measured.

```python
import random

BAR = 0.50   # how sure the decision model must be for its pick to stand

def pick(buyer, cars, decide, llm_pick, orders=3):
    allowed = [c for c in cars if c.fits(buyer)]       # code: budget, seats, parking
    totals = {c.name: 0.0 for c in allowed}
    for _ in range(orders):                            # same question, new code names
        ids = random.sample(range(len(allowed)), len(allowed))
        labelled = {f"car_{i}": c.name for i, c in zip(ids, allowed)}
        for label, p in decide(buyer, labelled).items():
            totals[labelled[label]] += p / orders
    best = max(totals, key=totals.get)
    if totals[best] >= BAR:
        return best, "decision model"
    top5 = sorted(totals, key=totals.get, reverse=True)[:5]
    return llm_pick(buyer, top5), "large LLM"          # unsure: the LLM decides
```

Nomura’s own code is public, in their GitHub repo: [nomhiro/proposal-car-use-decision-model](https://github.com/nomhiro/proposal-car-use-decision-model). My worked example runs my sketch on made-up buyers. It counts how many picks the decision model makes alone and how many go to the LLM. [Subscribe for access](/subscribe/).

## The fine print

- **The source.** Nomura’s Zenn article and the findings file in their GitHub repo, both in Japanese. I read both in full. The quotes are my translations.
- **The system.** A free car-matching website, used at a live event and now closed. Microsoft-Decision-1.1 on Azure, with gpt-6.2-sol for unsure picks and gpt-6-luna for the sales note.
- **The test.** 45 made-up buyers, written by an LLM. The right answers came from gpt-6.2-sol, and separately from Claude Opus. No person chose them.
- **The 97.8%.** Coupled site against gpt-6.2-sol’s answers. The large LLM alone also scored 97.8%. Against Claude’s answers, the coupled site trailed the large LLM alone by one buyer.
- **Which version.** The 97.8%, the 90% and the live-event figures come from an earlier version of the site. Nomura chose some settings after seeing these test results. A later version scored 95.6% on the same 45 buyers.
- **Small test.** 45 buyers show a pattern, not a rate. One buyer moves a match rate by more than two percentage points. Nobody asked the 44 people at the event whether they agreed with their pick.
- **The 90%.** Nomura’s estimate of cost per 1,000 picks, from published prices. The large LLM sees five cars instead of 40 when it steps in, which keeps that call cheaper. The sales note costs extra, for both setups.
- **The bar.** A top pick at 50% or more stands. On gpt-6.2-sol’s answers, every such pick matched. On Claude’s answers, a few did not. Nomura calls the percentage a sign of doubt, not a guarantee. The findings do not say plainly how many test buyers went to the large LLM.
- **Code names matter.** In Nomura’s test, new code names changed the top pick for 43% of buyers. Reordering the cars changed nothing.
- **Live event.** 44 people. Median 1.7 seconds to a result. Longest 6.4 seconds. Two sales notes rewritten.
- **Rewording.** On the buyers used while rewording, matches rose to 93%. On buyers held back for testing, they did not move.
- **Other industries.** Jack & Jill, Rakuten and school-calendar figures come from earlier posts.
- **Independence.** Decision Layer, this blog, is not affiliated with Nomura, Microsoft or OpenAI.

## One next step

Stop using LLMs alone. If your AI recommends something to every customer, does every request need your most expensive model? Let a decision model make the pick, and send only the unsure ones to your LLM.

We show you how. My worked example counts the picks the decision model makes and the ones it hands off. Subscribe below for access.
