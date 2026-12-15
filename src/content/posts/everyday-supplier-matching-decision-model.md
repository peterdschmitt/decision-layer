---
title: "Everyday AI’s new decision model was more accurate, and let four times as many mistakes through"
dek: "Stop using LLMs alone. Everyday AI couples a decision model with a reasoning LLM to match receipts to suppliers. A cheaper, more accurate model failed where it counted: at the bar."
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
    label: "more wrong matches let through by the more accurate model"
  - value: "0.4%"
    label: "wrong matches let through by Jev"
statsNote: "All numbers come from Everyday AI’s own test on its production rules, published Dec. 10, 2026. Everyday did not say how many receipts it tested."
snapshot:
  - label: "Why it matters"
    text: "Teams pick AI models by how often they are right. That is not the number that decides what slips through."
  - label: "What changed"
    text: "Everyday tested a cheaper decision model of its own. It was right more often, but its mistakes were confident."
  - label: "Why an LLM alone falls short"
    text: "An LLM’s match carries no number for how sure it is. Every match carries an unknown risk."
  - label: "What to do"
    text: "Test any new decision model behind your own bar. Count what goes through, what slips through, and what goes to the LLM."
  - label: "What we haven’t checked"
    text: "Everyday gave no test size. It did not report cost or how often the LLM was called."
sources:
  - title: "Tom Edwards, Everyday AI: Jev-enomics. Accuracy. Confidence. Cost. (Dec. 10, 2026)"
    url: https://witheveryday.ai/field-notes/jev-enomics
    grade: Company report
  - title: "Artificial Analysis: Decision Index"
    url: https://artificialanalysis.ai/evaluations/artificial-analysis-decision-index
    grade: Independent reporting
---

A company sends in a receipt from “Maple Paper Co.” Its supplier list has “Maple Paper Company” and “Maple Packaging.” Someone, or something, has to decide which one it is.

Everyday AI builds software workers that do this kind of work for companies. They match receipts to suppliers. They check compliance forms. They decide whether two contacts are the same person.

The calls are small, but there are thousands of them. One wrong supplier match can cost a business real money.

Stop using LLMs alone. An LLM asked to match a supplier gives an answer with no number for how sure it is. Every match carries an unknown risk.

However, when coupled with a decision model, each match comes with a percentage. Matches that clear a bar go straight through. Unsure ones go to a slower reasoning LLM that reads the source document.

That is how Everyday runs today. Then it tried to save money, and found that the most accurate model was not the safest one.

## How it works at Everyday

A decision model is an AI that only makes choices. It reads a text and a list of options. It returns a percentage for each option.

**The decision model’s job.** It picks the supplier, or “no match.” Everyday uses Jev, a hosted decision model from TypeSafe.

**The bar.** A bar is the percentage a pick must reach before it goes through on its own. Everyday also checks the lead. If the top pick barely beats the second, the case is treated as unsure.

**The LLM’s job.** Unsure cases go to a heavier reasoning LLM. It reads the source document and makes the call. Everyday says a person can do this step instead.

So the decision model decides what happens next. The LLM spends its time only on the hard cases.

## The test

Jev bills for every call. Across thousands of matches, Everyday wanted a cheaper option.

It took Kev, an open decision model built by Jared Palmer, and trained its own version on supplier matching. That took a few hours of rented computer time.

Then Everyday ran three models on the same supplier requests. First, it counted how often each one’s top pick was right.

**Everyday’s own model was right 96% of the time.** Jev was right 89% of the time. The open model before training scored lower still.

On that count alone, switching looked easy.

## The twist

Everyday then ran the same requests through its real production rules. This time it counted wrong matches that cleared the bar and went straight through.

Jev let through 0.4% of all requests as wrong matches. Everyday’s own model let through 1.6%.

That is four times as many mistakes reaching the books.

**Why it happened.** Everyday’s model made fewer mistakes. But when it was wrong, it was sure of itself.

Everyday gives an example with a bar of 80%. Two models both favor the wrong supplier.

Jev gives it only 55%. That is below the bar, so the case goes to the reasoning LLM, which finds the right supplier.

Everyday’s model gives the wrong supplier 92%. It clears the bar and goes straight through.

**Everyday tried to fix it.** It retrained its model with a method that punishes confident mistakes harder. That narrowed the problem but did not close it. Everyday could not match how honest Jev’s percentages were.

| Job | LLM alone | LLM coupled with a decision model |
| --- | --- | --- |
| Pick the supplier | The LLM, with no number | The decision model, with a percentage |
| Decide what goes straight through | Nobody can tell | The bar and the lead |
| Handle the hard cases | The LLM, same as every case | The reasoning LLM, reading the source |

## What it means for you

**Money.** A wrong supplier match means a wrong payment or a wrong record. A cheaper model that lets more of them through can cost more than it saves. Everyday did not publish its costs.

**Customers.** The companies Everyday serves see only what goes through. To them, a confident mistake looks the same as a right answer.

**Revenue.** In my view, the gain is more work done without a person. Everyday counts that as useful matches that clear the bar.

**Risk.** An accuracy score does not tell you what slips past the bar. Only a test behind your real bar does.

### The three numbers to watch

Everyday says to track three numbers together.

1. **Useful matches.** How much work goes straight through.
2. **Wrong matches.** How many mistakes slip past the bar.
3. **Load on the LLM.** How often the slower check has to step in.

A timid model sends everything to the LLM. It is safe but slow and costly. A bold model sends little to the LLM, and its mistakes go straight through.

### Decision models in other industries

- **Hiring.** The recruiting company Jack & Jill had a decision model make the first score on every candidate. An LLM read only the shortlist, and screening costs fell 88%. [How Jack & Jill did it](/blog/jack-and-jill-coupled-llm-decision-model/).
- **Security.** Harness had a decision model decide which software connections send data to AI. An LLM wrote explanations only where needed. [How Harness did it](/blog/harness-ai-api-inventory-decision-model/).
- **Insurance.** A decision model could match each claim line to a policy clause. Unsure lines would go to an LLM that reads the full policy. This is my suggestion, not something Everyday tested.

### The hard questions

**Is the difference big?** Everyday did not say how many requests it tested. So I cannot say how sure the gap is.

**Why not just raise the bar for the new model?** A higher bar would stop more mistakes. It would also send more cases to the LLM. Everyday did not report what a higher bar would have done.

**Does this mean Jev is the best decision model?** No. On an independent ranking that Everyday cites, several newer decision models beat Jev on accuracy and cost. Everyday’s advice is to keep the decision model easy to swap.

**Did Everyday switch?** Everyday did not say it dropped its own model. It said it could not make its percentages as honest as Jev’s.

### How to make the change in your own process

1. **List the small calls** your process makes, like matching a name to a list.
2. **Gather past cases** where you know the right answer.
3. **Put a decision model in front,** with a percentage for every pick.
4. **Set a bar and a lead.** Below either, the case goes to an LLM that reads the source.
5. **Test any new model behind that same bar.** Count useful matches, wrong matches and the load on the LLM.
6. **Switch only if wrong matches do not rise.** A higher accuracy score is not enough.

## For your developer

Here is the pattern as code. The decision model returns a percentage for each supplier. A pick goes through only if it clears the bar and leads the next one clearly. Everything else goes to the reasoning LLM. This is my sketch, not Everyday’s code, so the results are expected, not measured.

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

My worked example runs two made-up decision models through this gate. One is more accurate and more sure of itself. It shows how the three numbers can move in opposite directions. [Subscribe for access](/subscribe/).

## The fine print

- **The source.** Everything about the test comes from Everyday AI’s “Field Notes” post by Tom Edwards, published Dec. 10, 2026. It was shared on Hacker News on Dec. 14. I read the full post.
- **Status.** Jev runs in Everyday’s production workflows. The comparison is a company test run under Everyday’s production rules.
- **The models.** Jev 1.14 from TypeSafe. Kev-4B, an open decision model by Jared Palmer built on Alibaba’s Qwen 3.5. Everyday trained Kev-4B on supplier matching using rented chips on Modal.
- **First picks.** Jev 89%, Kev-4B before training 74%, Everyday’s trained version 96%. These count right top picks before any rules.
- **Wrong matches let through.** Under the production rules: Jev 0.4%, Everyday’s version 1.6%, Kev-4B before training 4.2%, each as a share of all supplier requests.
- **The rules.** Everyday’s worked example uses an 80% bar and a 15-point lead. It does not say these are its exact production settings.
- **The slower check.** Everyday says unsure picks go to “a heavier reasoning LLM reading the source document or a human reviewer.” It does not say how often each one is used.
- **The fix it tried.** Everyday retrained with Brier loss, which punishes confident mistakes. It says it still could not match Jev.
- **What is not reported.** The number of requests tested, the cost of each setup, how often the slower check was called, and margins of error.
- **The ranking.** Everyday cites the Artificial Analysis Decision Index v2.1, which compares 28 decision models on accuracy, honesty of percentages and price. Several models rank above Jev 1.14 there. That ranking is not Everyday’s data.
- **Other industries.** Jack & Jill and Harness figures come from their own reports, covered in my earlier posts. The insurance idea is mine.
- **Independence.** Decision Layer, this blog, is not affiliated with Everyday AI, TypeSafe, Alibaba, Modal, Artificial Analysis, Jack & Jill or Harness.

## One next step

Everyday AI found a decision model that was right more often and still riskier. Its mistakes were confident, so they skipped the reasoning LLM. Test every new decision model behind your own bar before you switch.

My worked example shows how to count useful matches, wrong matches and the load on the LLM. Subscribe below for access.
