---
title: "In a test, a decision model cut a document sorter’s cost 74%, then hit a limit"
dek: "Stop using LLMs alone to sort documents. In a test, one engineer let a decision model settle the sure ones first. It matched the LLM at a fraction of the cost."
kind: Explainer
readMinutes: 8
author: Peter Schmitt
audience: For leaders whose AI sorts documents, tickets or requests into a fixed set of categories
published: 2026-12-10
lastChecked: 2026-12-10
modelVersion: TypeSafe’s jev-1.13 as the decision model, beside Claude Sonnet 4.6 as the LLM, as run in Mukharbek Organokov’s test
stats:
  - value: "74%"
    label: "lower cost than the LLM alone"
  - value: "Same"
    label: "share of documents sorted right as the LLM alone"
  - value: "3 in 4"
    label: "documents settled without asking the LLM"
  - value: "About half"
    label: "of fair retests let a confident wrong answer through"
statsNote: "All numbers come from Mukharbek Organokov’s own test on 300 private documents. Organokov published it Dec. 1, 2026, and updated it Dec. 9. The setup never went live."
snapshot:
  - label: "Why it matters"
    text: "Sorting documents is a small choice an AI makes thousands of times. Each LLM call costs money and seconds."
  - label: "Where the money is"
    text: "Three in four documents never reached the LLM. The bill fell by about three quarters."
  - label: "Why an LLM alone falls short"
    text: "It gives no number for how sure it is. Every answer carries an unknown risk."
  - label: "What to do"
    text: "Let a decision model settle the sure cases. Send the rest to the LLM. Set the bar on documents you did not tune on."
  - label: "What we haven’t checked"
    text: "It is one engineer’s test on private documents. It never went live, and no one can rerun it."
sources:
  - title: "Mukharbek Organokov: Decision Models vs LLMs: Lessons from Testing Jev (Dec. 1, 2026, updated Dec. 9)"
    url: https://www.organokov.com/blog/decision-models-jev
    grade: Company report
  - title: "The AI Insider: Beyond Jev, the emerging AI decision models challenging traditional LLMs (Dec. 9, 2026)"
    url: https://theaiinsider.tech/2026/12/09/beyond-jev-the-emerging-ai-decision-models-challenging-traditional-llms/
    grade: Independent reporting
---

Mukharbek Organokov builds machine-learning systems in Paris. One of them sorted documents into categories.

Every document went to Anthropic’s Claude Sonnet 4.6. That is a large language model, or LLM. It got a long set of instructions.

Each answer took about 6.5 seconds. Many documents were easy to sort.

Stop using LLMs alone. An LLM alone gives no number for how sure it is. Every answer, easy or hard, carries an unknown risk.

However, when coupled with a decision model, the LLM saw only the hard documents. A decision model called Jev settled the easy ones first. In Organokov’s test, the pair sorted as well as the LLM alone. It cost about 74% less.

Then Organokov ran a harder test. That test found a limit. That second test is the part I want every leader to copy. Here is how both worked, and how to run them yourself.

## What changed

A decision model is an AI that only makes choices. It gets a text and a fixed list of answers. It gives each answer a percentage and never writes text.

Organokov tried Jev, a decision model from TypeSafe. Jev read each document first and gave a percentage for every category. “Unknown” was one of the answers.

When Jev was at least 95% sure of a real category, its answer stood. Everything else went to the LLM, as before. Any error or delay from Jev also went to the LLM.

That cut-off is the bar. A bar is the percentage a decision model must reach before its answer stands.

## What happened

**Same accuracy.** Organokov used 300 documents with known right answers. The LLM alone sorted about 97% of them correctly. The pair did just as well.

**Most of the work moved.** Jev settled about three in four documents. The LLM saw only the rest.

**Lower cost.** The pair cost about a quarter of what the LLM alone cost.

**Faster.** A typical document got its answer in under a second. The LLM alone took several seconds.

**No sure mistakes, at first.** Among the documents Jev settled, none were wrong.

## The harder test

But the bar was chosen on the same documents it was then scored on. A bar picked that way flatters the result.

So Organokov split the documents at random into two halves. The bar was set on one half. It was then tried on the unseen half. Organokov ran this retest 2,000 times.

**Accuracy mostly held.** In most of those tests, the pair still matched the LLM. In about one in eight, it fell short.

**Sure mistakes got through.** A sure mistake is a wrong answer that clears the bar. About half the tests had at least one. That answer stood, and the LLM never saw it.

**Chasing accuracy made it worse.** Organokov also tried the bar with the best accuracy on the first half. That bar was lower. It fell short of the LLM in about half the tests.

Organokov’s conclusion: the result that counts is the one on documents the bar never saw.

## How it works

**What the decision model is.** Jev answers one question per document: which category is this? It returns a percentage for each.

**How it was trained.** TypeSafe says it trains Jev so its percentages mean what they say, and calls the method RLCD. Organokov did not train anything for this test.

**How Organokov set it up.** Code compares Jev’s top percentage with the bar. Sure answers stand. The rest go to the LLM with the old instructions.

| Job | LLM alone | LLM coupled with a decision model |
| --- | --- | --- |
| Read the document | The LLM | The decision model first |
| Sort the sure ones | The LLM | The decision model |
| Sort the unsure ones | The LLM | The LLM |
| Handle errors and delays | Not needed | The LLM, as before |
| Set the bar | Not needed | You, on documents it never saw |

## What it means for you

**Money.** The saving follows the share of documents Jev settles. Here Jev settled about three in four. Jev’s own cost was a sliver of one LLM call.

**Customers.** A faster answer helps when a person is waiting on the sort, such as a claim or a support request.

**Revenue.** In my view, a cheaper sort lets a team put AI on more of its paperwork. The test did not measure that.

**Risk.** A bar set on the same documents hides the rare sure mistake. A test on fresh documents shows it. That turns an unknown risk into a measured one, and that is what lets you automate with confidence.

### Decision models in other industries

- **Hiring.** The recruiting company Jack & Jill had a decision model make the first score on every candidate. An LLM read only the shortlist, and screening costs fell 88%. [How Jack & Jill did it](https://decision-layer-indol.vercel.app/blog/jack-and-jill-coupled-llm-decision-model/).
- **Security.** Harness had a decision model decide which software connections send data to AI. An LLM wrote explanations only where needed. [How Harness did it](https://decision-layer-indol.vercel.app/blog/harness-ai-api-inventory-decision-model/).
- **Insurance.** A carrier sorting incoming claims by type faces the same choice. A decision model could settle the clear ones and pass the rest to an LLM. This is my suggestion, not something Organokov tested.

### The hard questions

**Did Jev make the answers better?** No. The LLM set the ceiling. The pair matched it for less money and time.

**Why not just raise the bar?** A higher bar sends more documents to the LLM and saves less. Only a test on fresh documents shows whether a bar is high enough.

**How many fresh documents do I need?** Hundreds at least. In Organokov’s view, half of 300 was too few to include every kind of sure mistake.

**Can I run this on my own documents?** Yes. Organokov’s free test kit takes both models’ answers on your documents and the right answers, then runs both tests.

### How to make the change in your own process

1. **Find a step that only chooses,** such as sorting a document into one of a fixed set of categories.
2. **Gather past items with known right answers.** Hundreds, not dozens.
3. **Let the decision model answer every item,** with “unknown” as one choice.
4. **Set the bar on one half** of those items.
5. **Score it on the other half.** Count the sure mistakes. Repeat with new random halves.
6. **Send everything below the bar to your LLM,** and any error or delay too.
7. **Start it switched off,** and review where your documents go before you turn it on.

## For your developer

Here is the pattern as code. The decision model settles sure answers, and the LLM takes the rest. The second part sets the bar on one half and counts sure mistakes on the other. This is my sketch, not Organokov’s code, so the results are expected, not measured.

```python
import random

CATEGORIES = ["invoice", "receipt", "contract", "letter"]   # your own categories

def sort_document(text, decide, ask_llm, bar=0.95):
    try:
        chances = decide(text, CATEGORIES + ["unknown"])    # a chance from 0 to 1 per category
    except Exception:
        return ask_llm(text)                                 # any error or time-out: the LLM decides, as before
    best = max(chances, key=chances.get)
    return best if best != "unknown" and chances[best] >= bar else ask_llm(text)

def sure_mistakes(items, bar):                               # items: (chances, right answer)
    return sum(1 for ch, right in items
               if (best := max(ch, key=ch.get)) != "unknown" and ch[best] >= bar and best != right)

def test_bar_on_fresh_half(items):
    items = random.sample(items, len(items))                 # a new random order each time
    first, second = items[:len(items) // 2], items[len(items) // 2:]
    bar = next((b / 100 for b in range(50, 101) if sure_mistakes(first, b / 100) == 0), 1.01)
    return bar, sure_mistakes(second, bar)                   # set on one half, counted on the other
```

My worked example runs this test hundreds of times on made-up documents. It shows how often a sure mistake slips through.

Organokov’s own test kit is free with [the original post](https://www.organokov.com/blog/decision-models-jev). It is Organokov’s code, not mine.

## The fine print

- **The source.** Everything about the test comes from Mukharbek Organokov’s blog post, published Dec. 1, 2026, and updated Dec. 9. I read it and did not rerun it.
- **Status.** It was a test. The setup never went live.
- **Who.** Organokov is a machine-learning engineer in Paris. The post does not name the company or the categories.
- **The data.** The test used 300 labelled documents. They are private, so no one can rerun it.
- **The models.** The decision model was TypeSafe’s jev-1.13. The LLM was Anthropic’s Claude Sonnet 4.6.
- **Accuracy.** Jev alone sorted about 84% right. The LLM alone and the pair each sorted about 97% right.
- **Share settled.** At the 95% bar, Jev settled about 75% of documents. None of about 220 settled answers was wrong.
- **What that zero means.** With about 220 answers and none wrong, Organokov puts the true error rate below about 1.4%.
- **Cost.** The pair cost about 26% of the LLM alone, computed from list prices. At newer Sonnet prices the pair cost about 27%. Jev cost about 1% to 2% of one LLM call.
- **Speed.** The typical answer took about 0.3 seconds with the pair. The LLM alone took about 6.5 seconds.
- **How the bar was picked.** The pair first matched the LLM at a 90% bar. Organokov chose 95% for margin.
- **The retest.** The documents were split at random 2,000 times. On one half, the rule picked the lowest bar with no wrong settled answer. That bar was then scored on the other half.
- **Retest results.** The pair fell short of the LLM in about one test in eight. The worst gap was 5 percentage points.
- **Sure mistakes.** In about half the retests, at least one wrong answer cleared the bar.
- **Best-score bar.** A bar chosen for the best score was set near 83% sure. It fell short of the LLM in about half the tests.
- **A public check.** Organokov repeated the method on a public set of 5,500 requests, with two small local models. Neither was Jev or an LLM. The pair scored 88.7%. The stronger model alone scored 88.8%.
- **What the author says.** The pair saved time and money but did not add accuracy. One category rarely cleared the bar, so the LLM handled it.
- **Data review.** Every document sent to a hosted decision model leaves your systems. Organokov advises a data review first.
- **The press.** The AI Insider covered the post on Dec. 9. Its summary left out the retests.
- **Other industries.** Jack & Jill and Harness figures come from their own reports, covered in my earlier posts.
- **Independence.** Decision Layer is not affiliated with Organokov, TypeSafe, Anthropic, The AI Insider, Jack & Jill or Harness.

## One next step

Organokov’s decision model matched an LLM for about a quarter of the cost. The real lesson was the second test, on documents the bar never saw. My worked example shows how to run it on your own data. Subscribe below for access.
