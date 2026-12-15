---
title: "Everyday AI’s new decision model was more accurate, and let four times as many mistakes through"
dek: "Stop using LLMs alone. Everyday AI matches receipts to suppliers with a decision model and a slower check, such as a reasoning LLM. Its own, more accurate decision model let more mistakes through."
kind: Reality check
readMinutes: 8
author: Peter Schmitt
audience: For leaders choosing which AI model makes the routine calls in their processes
published: 2026-12-15
lastChecked: 2026-12-15
modelVersion: TypeSafe’s Jev 1.14, compared with Everyday AI’s own trained version of Kev-4B, an open decision model, as reported by Tom Edwards of Everyday AI
stats:
  - value: "96%"
    label: "first picks right, Everyday’s own decision model"
  - value: "89%"
    label: "first picks right, the hosted decision model Jev"
  - value: "4x"
    label: "as many wrong matches let through by Everyday’s decision model"
  - value: "0.4%"
    label: "wrong matches let through by Jev"
statsNote: "All numbers come from Everyday AI’s own supplier-matching test, published Dec. 10, 2026. First picks were counted before any rules. Wrong matches were counted under its production rules. Everyday did not say how many receipts it tested."
snapshot:
  - label: "Why it matters"
    text: "A decision model’s accuracy score does not tell you how many mistakes slip straight through."
  - label: "What changed"
    text: "Everyday tested a decision model of its own, built to cut its bill. It was right more often, but it was sure of itself when wrong."
  - label: "Why an LLM alone falls short"
    text: "An LLM’s match carries no number for how sure it is. Every match carries an unknown risk."
  - label: "What to do"
    text: "Test any new decision model behind your own bar. Count what goes through, what slips through, and what goes to the slower check."
  - label: "What we haven’t checked"
    text: "Everyday did not report costs or how often the slower check was called."
sources:
  - title: "Tom Edwards, Everyday AI: Jev-enomics. Accuracy. Confidence. Cost. (Dec. 10, 2026)"
    url: https://witheveryday.ai/field-notes/jev-enomics
    grade: Company report
  - title: "Artificial Analysis: Decision Index"
    url: https://artificialanalysis.ai/evaluations/artificial-analysis-decision-index
    grade: Independent reporting
---

A receipt arrives from “Maple Paper Co.” The supplier list has “Maple Paper Company” and “Maple Packaging.” Everyday AI builds software that decides which one it is.

Everyday trained a decision model of its own for this job. It got 96% of its first picks right. It also let four times as many wrong matches straight through as the decision model it already used.

Tom Edwards of Everyday published the test on Dec. 10. His lesson for leaders is plain. Judge a decision model by what gets past your bar, not by how often it is right.

Stop using LLMs alone. An LLM asked to match a supplier gives an answer with no number for how sure it is. Every match carries an unknown risk.

However, when coupled with a decision model, each match comes with a percentage for how sure the decision model is. A bar is the percentage a match must reach to go straight through. Matches below it go to a slower check. Everyday names a heavier reasoning LLM that reads the source document, or a person.

That is how Everyday runs today. Here is how a more accurate decision model let more mistakes through.

## How it works at Everyday

A decision model is an AI that only makes choices. It reads a text and a list of options. It returns a percentage for each option.

**The decision model’s job.** It picks the supplier, or “no match.” Everyday uses Jev, a decision model that TypeSafe runs as a paid service.

**The bar and the gap.** A pick goes straight through only if it clears the bar. Everyday’s example also checks the gap between the top two picks. If the gap is small, the case counts as unsure.

**The LLM’s job.** Unsure cases go to a slower check, such as a heavier reasoning LLM. It reads the source document and makes the call.

Everyday says a person can do this step instead. It does not say which one supplier matching uses.

So the decision model decides what happens next. The slower check spends its time only on the hard cases.

## The test

Jev charges for every call. Everyday wanted to cut that bill.

So it took an open decision model called Kev. It trained its own version on supplier matching, in a few hours of rented computer time.

Then Everyday tested three decision models on the same supplier requests. They were Jev, Kev before training and Everyday’s trained version. First, it counted how often each one’s top pick was right.

**Everyday’s decision model was right 96% of the time.** Jev was right 89% of the time.

Kev before training scored lower still. On that count alone, switching looked easy.

## The twist

Everyday then ran the same requests through its real production rules. This time it counted wrong matches that cleared the bar and went straight through.

Jev wrongly let through 0.4% of all requests. Everyday’s decision model wrongly let through 1.6% of all requests.

That is four times as many mistakes going straight into the books.

**Why it happened.** Everyday’s decision model made fewer mistakes. But when it was wrong, it was sure of itself.

By my math, about 40% of its wrong picks cleared the bar. For Jev, it was under 4%.

Everyday shows how this happens with a made-up example. The bar is 80%, and both decision models favor the wrong supplier.

Jev gives the wrong supplier only 55%. That is below the bar, so the case goes to the slower check, which finds the right supplier.

Everyday’s decision model gives the wrong supplier 92%. It clears the bar and goes straight through.

**Everyday tried to fix it.** It trained its decision model with a method that punishes confident mistakes harder. Even then, Everyday says its percentages were less trustworthy than Jev’s.

| Job | LLM alone | LLM coupled with a decision model |
| --- | --- | --- |
| Pick the supplier | The LLM, with no number | The decision model, with a percentage |
| Decide what goes straight through | No number to decide with | The bar and the gap |
| Handle the hard cases | The LLM, same as every case | A slower check, such as a reasoning LLM reading the source |

## What it means for you

**Money.** A wrong supplier match means a wrong payment or a wrong record. In my view, a decision model chosen to save money can cost more than it saves if it lets more of them through.

**Customers.** The companies Everyday serves see only what goes through. To them, a confident mistake looks the same as a right answer.

**Revenue.** Every match that clears the bar is work done with no one touching it. That is full automation with confidence. Everyday counts these as useful matches.

**Risk.** An accuracy score does not tell you what slips past the bar. Only a test behind your real bar does.

### The three numbers to watch

Everyday says to track three numbers together.

1. **Useful matches.** How much work goes straight through.
2. **Wrong matches.** How many mistakes slip past the bar.
3. **Load on the slower check.** How often the reasoning LLM or a person has to step in.

A timid decision model sends almost everything to the slower check, which adds time and cost. A bold decision model sends little to it, and its mistakes go straight through.

### Decision models in other industries

- **Hiring.** The recruiting company Jack & Jill had a decision model make the first score on every candidate. An LLM read only the shortlist, and screening costs fell 88%. [How Jack & Jill did it](/blog/jack-and-jill-coupled-llm-decision-model/).
- **Security.** Harness had a decision model decide which software connections send data to AI. An LLM wrote explanations only where needed. [How Harness did it](/blog/harness-ai-api-inventory-decision-model/).
- **Insurance.** A decision model could match each claim line to a policy clause. Unsure lines would go to an LLM that reads the full policy. This is my suggestion, not something Everyday tested.

### The hard questions

**Can a more accurate decision model be the safer pick?** Only if its percentages can be trusted. Everyday’s own decision model was right more often and still let more mistakes through.

**Why not just raise the bar for the new model?** A higher bar would stop more mistakes. It would also send more cases to the slower check. Everyday did not report what a higher bar would have done.

**Does this mean Jev is the best decision model?** No. On an independent ranking that Everyday cites, several decision models rank above Jev. Everyday’s advice is to keep the decision model easy to swap.

**Did Everyday switch?** Everyday did not say. It said only that it could not make its own percentages as trustworthy as Jev’s.

### How to make the change in your own process

1. **List the small calls** your process makes, like matching a name to a list.
2. **Gather past cases** where you know the right answer.
3. **Put a decision model in front,** with a percentage for every pick.
4. **Set a bar and a minimum gap** between the top two picks. Below either, the case goes to an LLM that reads the source.
5. **Test any new decision model behind that same bar.** Count useful matches, wrong matches and the load on the slower check.
6. **Switch only if wrong matches do not rise.** A higher accuracy score is not enough.

## For your developer

Here is the pattern as code. The decision model returns a percentage for each supplier. A pick goes through only if it clears the bar and beats the next one clearly. Everything else goes to the slower check, here a reasoning LLM. This is my sketch, not Everyday’s code, so the results are expected, not measured.

```python
def match_supplier(receipt, suppliers, decide, reason, bar=0.80, lead=0.15):
    chances = decide(receipt["name"], suppliers + ["no match"])  # the decision model: a percentage per option
    ranked = sorted(chances.items(), key=lambda kv: kv[1], reverse=True)
    (best, top), (_, second) = ranked[0], ranked[1]
    if top >= bar and top - second >= lead:
        return best, "straight through"
    return reason(receipt["document"], suppliers), "reasoning LLM"  # reads the source document

def gate_report(results):  # results: list of (route, was_right)
    through = [right for route, right in results if route == "straight through"]
    return {"useful": sum(through), "wrong": len(through) - sum(through),
            "llm_load": len(results) - len(through)}
```

My worked example runs two made-up decision models through the same bar. One is more accurate and more sure of itself. It shows how the three numbers can move in opposite directions. [Subscribe for access](/subscribe/).

## The fine print

- **The source.** Everything about the test comes from Everyday AI’s “Field Notes” post by Tom Edwards, published Dec. 10, 2026. It was shared on Hacker News on Dec. 14. I read the full post.
- **Status.** Jev runs in Everyday’s production workflows. The comparison is a company test run under Everyday’s production rules.
- **The models.** Jev 1.14 from TypeSafe. Kev-4B, an open decision model by Jared Palmer, built on Alibaba’s Qwen 3.5. Everyday trained Kev-4B on supplier matching using rented chips on Modal.
- **First picks.** Jev 89%, Kev-4B before training 74%, Everyday’s trained version 96%. These count right top picks before any rules.
- **Wrong matches let through.** Under the production rules: Jev 0.4%, Everyday’s version 1.6%, Kev-4B before training 4.2%, each as a share of all supplier requests.
- **The rules.** Everyday’s made-up example uses an 80% bar and a minimum gap of 15 points. It does not say these are its exact production settings.
- **The slower check.** Everyday says unsure picks go to a slower check, “such as a heavier reasoning LLM reading the source document or a human reviewer.” It does not say which one supplier matching uses, or how often.
- **The fix it tried.** Everyday trained with Brier loss, which punishes confident mistakes. It says it still could not match Jev.
- **What is not reported.** The number of requests tested, the cost of each setup, how often the slower check was called, and margins of error.
- **My math.** Wrong first picks were 11% for Jev and 4% for Everyday’s decision model. Comparing them with the wrong matches let through gives the 40% and under-4% shares. This assumes both figures count the same requests, which Everyday implies but does not state.
- **The ranking.** Everyday cites the Artificial Analysis Decision Index v2.1, which compares 28 decision models on accuracy, honesty of percentages and price. Several models rank above Jev 1.14 there. That ranking is not Everyday’s data.
- **Other industries.** Jack & Jill and Harness figures come from their own reports, covered in my earlier posts. The insurance idea is mine.
- **Independence.** Decision Layer, this blog, is not affiliated with Everyday AI, TypeSafe, Alibaba, Modal, Artificial Analysis, Jack & Jill or Harness.

## One next step

Everyday AI found a decision model that was right more often and still let more mistakes through. Its mistakes were confident, so they skipped the slower check. Test every new decision model behind your own bar before you switch.

My worked example shows how to count useful matches, wrong matches and the load on the slower check. Subscribe below for access.
