---
title: "A decision model chose which web pages an LLM read, cutting costs 59%"
dek: "Stop using LLMs alone. Three researchers let a decision model send only the hard web pages to an LLM. The mix got more right than the LLM reading every page."
kind: Comparison
readMinutes: 8
author: Peter Schmitt
audience: For leaders whose teams pull prices, listings or other data from websites with AI
published: 2026-12-16
lastChecked: 2026-12-16
modelVersion: TypeSafe’s Jev decision model with OpenAI’s gpt-4o-mini, as tested by Harshee Jignesh Shah, Vaibhav Mishra and Jiya Jignesh Shah
stats:
  - value: "71"
    label: "score out of 100, decision model coupled with an LLM"
  - value: "56"
    label: "score out of 100, the LLM reading every page"
  - value: "38%"
    label: "of pages the LLM had to read"
  - value: "59%"
    label: "lower cost than the LLM reading every page"
statsNote: "All numbers come from one research test on 8,000 web pages. The right answers for those pages are public. Cheap fixed rules on their own scored 61."
snapshot:
  - label: "Why it matters"
    text: "Many teams now have an LLM read every web page they collect data from. It costs money on every page and sometimes makes values up."
  - label: "What changed"
    text: "Cheap fixed rules read every page first. A decision model decided which results to keep and which pages to send to the LLM."
  - label: "Why an LLM alone falls short"
    text: "The LLM alone did no better than cheap rules, and well below the coupled setup. On pages the rules handled well, it sometimes rewrote right values or invented new ones."
  - label: "What to do"
    text: "Let cheap tools do the easy pages. Let a decision model decide which pages need an LLM."
  - label: "What we haven’t checked"
    text: "It is a research test on a public set of pages. A larger LLM given examples might close the gap."
sources:
  - title: "Shah, Mishra and Shah: Scraping with Jev, hybrid web extraction with structured decisions (arXiv, Nov. 10, 2026)"
    url: https://arxiv.org/abs/2612.23053
    grade: Independent reporting
---

Stop using LLMs alone. A common way to pull prices or listings from websites today is to hand each page to an LLM. The LLM reads the whole page every time, and it costs money on every page. Each value it returns carries an unknown risk, because it might be made up.

Three independent researchers tested a different way this fall. The LLM reading every page scored 56 out of 100. Their setup scored 71.

However, when coupled with a decision model, the LLM reads only the pages that need it. Cheap fixed rules read every page first. The decision model decides which results to keep and which pages go to the LLM.

In their test, the coupled setup also cost 59% less than having the LLM read every page.

## How it worked

The researchers are Harshee Jignesh Shah, Vaibhav Mishra and Jiya Jignesh Shah. They used a public set of web pages with a known right answer for every detail.

**The rules’ job.** For each website, a program built a small set of fixed rules from five sample pages with the answers marked. A rule says, in effect, “the price is always in this spot on this site.”

Rules are nearly free to run. They cannot make up a value, but they break when a page looks different.

**The decision model’s job.** A decision model is an AI that only makes choices from a fixed list. Here the decision model was Jev, from TypeSafe.

Jev looked at what the rules pulled from each page. It gave each result one of three ratings: healthy, degraded or broken. That rating decided what happened next.

**The LLM’s job.** For pages rated healthy, the rules’ answer stood. Degraded and broken pages went to an LLM, OpenAI’s gpt-4o-mini, which read the page and pulled out the details again.

| Job | LLM alone | LLM coupled with a decision model |
| --- | --- | --- |
| Read every page | The LLM | Cheap fixed rules |
| Decide which pages need more work | Nobody | The decision model |
| Re-read the hard pages | The LLM, same as every page | The LLM, on 38% of pages |

## How they tested it

The test used 8,000 pages the rules had never seen. They came from 80 websites, including used-car, book, camera and job sites.

The researchers ran three setups on the same pages. Rules alone. The LLM alone on every page. And the rules, the decision model and the LLM together.

Each setup got a score out of 100. The score drops for every detail it missed and every wrong detail it returned.

## What the test showed

**The coupled setup won.** It scored 71. The rules alone scored 61.

**The LLM alone scored 56.** That was no better than the rules alone.

The coupled setup beat each of the other two. The researchers’ statistical check says both of those wins are real, not chance.

**The LLM read fewer than four pages in ten.** The decision model sent 38% of pages to the LLM. The rules kept the rest.

**Cost fell.** The coupled setup cost 59% less than the LLM reading every page. The decision model added only a small share of the coupled setup’s bill. The figure leaves out the work of marking the five sample pages per site.

## Why the LLM alone did worse

On pages the decision model rated healthy, the rules scored 82. The LLM, reading those same pages, scored 57.

The LLM did not just miss details. It rewrote right values or returned ones that were not on the page, like a menu label or “N/A.”

On pages rated degraded, the biggest group sent to the LLM, the picture flipped. The rules scored 27 there. The LLM scored 51.

On pages rated broken, the rules scored only 11. The LLM scored 69.

So each tool was right for some pages and wrong for others. The decision model’s job was to tell them apart. In each group, it picked the tool that did better on average.

## What it means for you

**Money.** In this test, the LLM bill fell by more than half while the results got better. Any team that runs an LLM on every page, email or document should ask the same question: does every item need it?

**Customers.** Price trackers, job boards and comparison sites live on accurate details. A made-up price or a wrong job title reaches a customer directly.

**Revenue.** In my view, a cheaper process lets a company cover more websites for the same budget. The researchers did not measure revenue.

**Risk.** The rules cannot invent a value. When the LLM stayed off the easy pages, the paper’s count of values not found on the page fell by about a third. That count is imperfect, so treat it as a direction.

### Decision models in other industries

- **Hiring.** The recruiting company Jack & Jill had a decision model make the first score on every candidate. An LLM read only the shortlist. Screening costs fell 88%. [How Jack & Jill did it](/blog/jack-and-jill-coupled-llm-decision-model/).
- **Security.** Harness had a decision model decide which software connections send data to AI. An LLM wrote explanations only where needed. [How Harness did it](/blog/harness-ai-api-inventory-decision-model/).
- **Accounts payable.** Fixed rules could read invoices from known suppliers. A decision model could send only the odd ones to an LLM. This is my suggestion, not something the researchers tested.

### The hard questions

**Would a stronger LLM close the gap?** Maybe. The rules got five sample pages per site. The LLM got none, and it was a small, cheap model.

The researchers expect a larger LLM given examples would score higher. They still expect the coupled setup to win, by less.

**Is the decision model always right?** No. Its ratings held up across all eight kinds of site: pages rated healthy always scored higher than pages rated degraded. But it sent some pages to the LLM that the rules had already got partly right.

### How to make the change in your own process

1. **Find the job your LLM does on every item,** such as pulling details from pages or documents.
2. **Build a cheap first pass** with rules or templates for the common cases.
3. **Put a decision model after it** to rate each result.
4. **Keep the results it rates healthy.** Send the rest to the LLM.
5. **Test all three setups on the same items** with known right answers, as these researchers did.
6. **Watch the share sent to the LLM.** That share drives the bill.

## For your developer

Here is the pattern as code. Fixed rules read the page. The decision model rates the result. Healthy results are kept, and the rest go to the LLM. This is my sketch, not the researchers’ code, so what it would save is expected, not measured.

```python
KEEP = {"healthy", "unknown"}   # the researchers kept rule results when no rating came back

def extract(page, fields, rules, rate, llm):
    record = rules(page, fields)                       # cheap fixed rules: never invent a value
    rating = rate(page, record, ["healthy", "degraded", "broken"])  # the decision model
    if rating in KEEP:
        return record, "rules"
    return llm(page, fields), "llm"                    # only the pages that need it

def llm_share(results):
    return sum(1 for _, path in results if path == "llm") / len(results)
```

My worked example runs this on made-up product pages, with a rule that breaks when a site changes its layout. It shows which pages reach the LLM and what that does to the bill. [Subscribe for access](/subscribe/). The authors’ own code is public at [github.com/Helephants/jevscrape](https://github.com/Helephants/jevscrape), labelled as their work. Its readme describes the rules and the decision model.

## The fine print

- **The source.** The paper “Scraping with Jev” by Harshee Jignesh Shah, Vaibhav Mishra and Jiya Jignesh Shah, independent researchers, posted to arXiv on Nov. 10, 2026, and listed Dec. 16. I read the full paper.
- **Status.** A research test on a public set of pages called SWDE. Not a company in production.
- **The models.** Jev from TypeSafe as the decision model. OpenAI’s gpt-4o-mini, version 2024-07-18, as the LLM, with no examples. Both were billed through the same gateway.
- **The data.** 8,000 held-out pages, 100 from each of 80 sites in eight categories: cars, books, cameras, jobs, movies, basketball players, restaurants and universities. A program built the rules from five pages per site with the answers marked.
- **The score.** The paper’s measure is F1, from 0 to 1. I show it out of 100. Coupled 0.710, rules alone 0.608, LLM alone 0.556.
- **The statistics.** A bootstrap over sites and pages put the coupled setup’s gain over the rules at 3.9 to 16.9 points, and over the LLM at 10.6 to 20.3 points. The gap between rules alone and the LLM alone was not significant.
- **The split.** 4,833 pages rated healthy and 153 with no rating kept the rules’ answer. 2,699 degraded and 315 broken pages went to the LLM.
- **By site type.** Pages rated healthy scored higher than pages rated degraded in all eight site types (the paper’s Table 5).
- **By rating.** Healthy: rules 0.818, LLM 0.565. Degraded: rules 0.274, LLM 0.510. Broken: rules 0.111, LLM 0.689. No rating: rules 0.887, LLM 0.826.
- **Cost.** At posted gateway prices, the coupled setup cost 59% less than the LLM on every page. Put the other way, the LLM on every page cost about 2.44 times as much. The decision model was about a tenth of the coupled setup’s bill. Labelling and rule-building costs are not included.
- **Made-up values.** The paper counts values not found on the page: 3.7% for the LLM alone, 2.4% for the coupled setup. Rules cannot invent values, so the rules’ 2.9% shows how often the counting itself went wrong.
- **Limits.** One run, a small LLM with no examples, and some content that only appears after a page runs code.
- **Speed.** The rules take a few thousandths of a second. The decision model sometimes took many seconds, when its provider limited how fast requests went through.
- **The code.** The authors’ repository readme says “No LLM in the loop.” The LLM step is in the paper’s test. I did not check whether the repository includes it elsewhere.
- **Other industries.** Jack & Jill and Harness figures come from their own reports, covered in my earlier posts. The accounts payable idea is mine.
- **Independence.** Decision Layer, this blog, is not affiliated with the researchers, TypeSafe, OpenAI, Jack & Jill or Harness.

## One next step

Three researchers let a decision model decide which web pages an LLM should read. The LLM read 38% of them, and the results beat the LLM reading every page. Look for the job your LLM does on every item, and test whether it needs to.

My worked example shows how to route pages between rules and an LLM and measure the share. Subscribe below for access.
