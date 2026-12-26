---
title: "How a decision model got 93% of an AI news briefing’s rewrites backed by sources"
dek: "Stop using LLMs alone. In one daily AI news briefing, an LLM writes and a decision model decides what runs. People found nearly every rewrite the decision model asked for backed by sources."
kind: Worked example
readMinutes: 8
author: Peter Schmitt
audience: For leaders whose teams publish anything an AI writes, from reports to customer emails
published: 2026-12-26
lastChecked: 2026-12-26
modelVersion: TypeSafe’s Jev and Perplexity’s Decider as the decision models, Tencent HY3 and Claude Haiku 5.5 as the writing LLMs, as published by the developer
stats:
  - value: "93%"
    label: "of rewrites backed by their sources, in a blind review"
  - value: "57%"
    label: "of the same stories backed by sources before the rewrite"
  - value: "72 of 73"
    label: "days the briefing was published since mid-October"
statsNote: "From the developer’s own published study and live records. The blind review covered 14 rewrites, a small sample. Every rewrite also changed what the story claimed."
snapshot:
  - label: "Why it matters"
    text: "An AI that writes for readers can state claims its sources do not support. No one gets a number on how often."
  - label: "What changed"
    text: "Two decision models decide what happens to each story: publish it, send it back for one rewrite, or keep the original."
  - label: "Why an LLM alone falls short"
    text: "An LLM alone gives no number for whether a claim is supported. That is an unknown risk."
  - label: "What to do"
    text: "Break the question into narrow checks a decision model can answer. Let it decide what goes out. Test it on a sample before you switch it on."
  - label: "What we haven’t checked"
    text: "How many problems the decision models miss. The blind test used Jev alone. The two-model setup has not been tested."
sources:
  - title: "elanthus/news-briefing: Jev-stage evaluation v1 results (GitHub, study run Oct. 16-19, 2026)"
    url: https://github.com/elanthus/news-briefing/blob/main/docs/results/jev-stage-v1.md
    grade: Company report
  - title: "elanthus/news-briefing: daily Jev checks and repairs (GitHub documentation)"
    url: https://github.com/elanthus/news-briefing/blob/main/docs/jev-review.md
    grade: Official docs
  - title: "news-briefing: operational metrics, Oct. 14 to Dec. 25, 2026"
    url: https://elanthus.github.io/news-briefing/metrics.html
    grade: Company report
---

Stop using LLMs alone. A solo developer who goes by elanthus shows what to do instead, every morning.

The developer publishes a free daily news briefing written by AI. It covers U.S. and world news, AI and developer tools.

An LLM picks the stories from a fixed set of news feeds and writes them up. Most days it is Tencent’s HY3. Some days it is Anthropic’s Claude Haiku 5.5.

An LLM alone would publish whatever it wrote. No one would get a number on whether its sources back each claim. That is an unknown risk.

However, when coupled with a decision model, the LLM no longer decides what runs. Two decision models do.

A decision model is an AI that picks one answer from a fixed list. It also says how sure it is. Here, it decides what happens next to each story: publish it, send it back for one rewrite, or keep the original.

In a blind review by people, 93% of the rewrites were backed by their sources. For the same stories before the rewrite, it was 57%.

But every rewrite also changed the story’s claims. Most added a new claim. The review covered only 14 stories.

That test used only Jev. The daily briefing now adds Decider, so the 93% comes from the simpler setup.

## How the briefing works

Each morning, code collects stories from the feeds. It saves each source’s headline and opening lines. Those saved lines are all the decision models ever see.

The LLM writes the briefing. Then a decision model called Jev, made by TypeSafe, reads it against the saved lines.

Jev answers narrow questions about each story. Is this claim supported by its source? Does this source belong with this story? Are two stories really the same story?

For each question, Jev gives a percentage. The developer set a bar. The bar is how sure Jev must be before a problem counts.

The bar is 80% for most questions. For whether a source fits a story, it is 60%.

A problem then goes to a second decision model, Perplexity’s Decider. It sees only that one story and its sources. Both decision models must agree before anything changes.

When both agree, the LLM gets one chance to rewrite that story. It cannot touch the others. The developer’s code drops a source only when both decision models say it does not fit.

The rewrite goes back to Jev. Jev then checks the rewrite. If Jev finds no problem in the rewrite, the rewrite is published. If Jev still finds one, the original is published instead.

## How the developer tested it

The developer fixed the rules on Oct. 16, before running the test. Then they ran 28 real days of news through the system.

Only 17 of those days had complete checks. On 8 of them, at least one story was rewritten.

That gave people 14 rewrites to review.

Two people then read the rewritten stories next to the originals. A third person settled their disagreements. None of them knew which version was the rewrite.

**Backed by sources.** The reviewers found 93% of the rewrites backed by their sources. For the originals, it was 57%.

**Readable.** Every rewrite read as complete sentences. Some originals had fragments.

**Same claims.** None of the rewrites made the same claims as its original. Most added a claim. The reviewers did not judge which version was better.

## Running every day

Since mid-October, the briefing has been published on 72 of 73 days. On the one missed day, no run was started.

The checks and rewrites run every day. Over that time, they cost $3.64 in all, by the site’s own records.

## The decision models

**What the decision models do.** Each reads a story and its saved sources. It gives a percentage for each question. It writes no prose.

**How they were trained.** Neither TypeSafe nor Perplexity has published how its model was trained. The developer did not train them.

The developer locked each model’s version. So a model changes only when the developer chooses.

**The bar.** The developer chose the bars by looking at Jev’s scores. They have not been retuned for Decider.

**What still uses the LLM.** Picking stories, writing the briefing and rewriting a story.

## What it means for you

**Money.** The decision models and rewrites cost little. By my arithmetic, they come to about $18 a year at this pace.

**Customers.** In the test, rewritten stories were more often backed by their sources. But a rewritten story may say something new. The developer’s records do not show anyone reading it before it runs.

**Risk.** An LLM alone gives no number on any claim. That is an unknown risk. Here Jev gives every check a percentage. Only problems that Jev and Decider both find change anything.

**Revenue.** Not measured. The briefing is free.

### Decision models in other industries

- **Hospitals.** Two doctors let a decision model answer first on cancer reports and sent unsure answers to an LLM. In a simulation, 98% of fields were right. [Read the cancer-report test](/blog/cancer-reports-decision-model-llm/).
- **Finance software.** At Ramp, a decision model makes a chain of small choices and code builds each report. Report setup got 6x faster. [How Ramp did it](/blog/ramp-spend-reports-decision-model/).
- **Developer tools.** Unblocked lets a decision model pick which notes its LLM reads. The share of wrong notes fell about 18%. [How Unblocked did it](/blog/unblocked-wrong-notes-decision-model/).

### The hard questions

**Are 14 stories enough?** No. They show a pattern, not a rate. The developer says the test cannot show how many problems Jev misses.

**If every rewrite changed the claims, did it fail?** Not by itself. A rewrite is meant to fix what the sources do not support. But most added a claim, and only Jev rechecks it before it runs.

**Were the flagged stories really wrong?** Not always. The reviewers found 57% of the flagged originals already backed by their sources. In the test, every problem the decision model confirmed was about which sources fit a story, not about a claim.

**Do Jev and Decider read the whole article?** No. They see only each source’s headline and opening lines. A claim can match those lines and still be wrong.

**Who checked this?** The developer, reporting their own results. Their two reviewers often disagreed on whether a story was backed by its sources. I have seen no outside check.

The developer did publish the rules, the counts and the costs.

### How to make the change in your own process

These steps are mine, drawn from how the developer built it.

1. **Save the sources** your LLM writes from, so every check reads the same text.
2. **Break “is this right?” into narrow questions** a decision model can answer.
3. **Set a bar** for each question.
4. **Have a second decision model confirm** each problem before anything changes.
5. **Allow one rewrite, then check it again.** Keep the original if it fails.
6. **Test before you switch it on.** Have people read a sample of rewrites next to the originals, as this developer did.

## For your developer

Here is the pattern as code. The decision models decide what happens to each story. The LLM only rewrites. This is my sketch, not the developer’s code. Any gain from it in your work is expected, not measured.

```python
BARS = {"claim_not_supported": 0.80, "source_does_not_fit": 0.60}

def review(story, sources, jev, decider, llm_rewrite):
    problems = [q for q, bar in BARS.items()
                if jev(q, story, sources) >= bar          # first decision model
                and decider(q, story, sources) >= bar]    # second must agree
    if not problems:
        return story, "published as written"
    rewrite = llm_rewrite(story, sources, problems)       # the LLM gets one try
    if all(jev(q, rewrite, sources) < bar for q, bar in BARS.items()):
        return rewrite, "published rewrite"
    return story, "kept original"
```

The developer’s code is public on GitHub: [elanthus/news-briefing on GitHub](https://github.com/elanthus/news-briefing). My worked example runs my sketch on made-up stories. It counts how many go out as written, how many are rewritten and how many keep the original. [Subscribe for access](/subscribe/).

## The fine print

- **The source.** The developer’s published study, documentation and live records on GitHub. I read all three in full.
- **The system.** A free daily news briefing. An LLM writes it. Jev and Decider decide what runs.
- **The study.** 28 days of news, Sept. 18 to Oct. 15, run through the system on Oct. 16 with rules fixed in advance. 17 days had complete checks.
- **The 93%.** 13 of 14 rewrites were backed by their sources, against 8 of 14 originals. Two reviewers and an adjudicator, working blind.
- **Reviewer agreement.** The two reviewers agreed on whether a story was backed by its sources in 28 of the 45 versions they both read. Those were rewrites, originals and other stories.
- **Readable.** 14 of 14 rewrites against 10 of 14 originals.
- **Same claims.** In all 14 pairs, the rewrite and the original made different claims. 11 rewrites added a claim.
- **Study and daily use differ.** In the study, Jev confirmed its own problems. The daily briefing now sends them to Decider.
- **Daily use.** Published on 72 of 73 days, Oct. 14 to Dec. 25. Checks and rewrites cost $3.64 over that time. Writing cost a further $1.45 that the site recorded. The yearly figure is my arithmetic.
- **Not reported.** How many problems the decision models miss. The developer says the sample is too small. Also not stated: the date Decider took over the recheck.
- **Other industries.** Cancer reports, Ramp and Unblocked figures come from earlier posts.
- **Independence.** Decision Layer, this blog, is not affiliated with the developer, TypeSafe or Perplexity.

## One next step

Stop using LLMs alone. If an AI writes anything your customers read, would you let it publish alone? Let a decision model decide what runs. Test it first on a sample, as this developer did.

We show you how. My worked example counts what goes out as written and what gets rewritten. Subscribe below for access.
