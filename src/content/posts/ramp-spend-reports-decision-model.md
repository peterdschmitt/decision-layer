---
title: "How Ramp’s AI sets up spending reports 6x faster with a decision model"
dek: "Stop using LLMs alone. Ramp’s LLM used to write the query behind every report request. Now a decision model makes a chain of small choices, and code builds the query."
kind: Explainer
readMinutes: 9
author: Peter Schmitt
audience: For leaders whose teams use AI to answer questions about company data
published: 2026-12-19
lastChecked: 2026-12-19
modelVersion: TypeSafe’s Jev 1.14 decision model, with an LLM taking the requests it cannot handle, as run by Ramp for AI-powered reporting
stats:
  - value: "6x"
    label: "faster report setup when the decision model handles it"
  - value: "9.7 points"
    label: "lower accuracy than LLMs, on the hardest test task only"
  - value: "4 of 4"
    label: "test tasks where Ramp’s decision model was fastest"
statsNote: "All Ramp figures come from Ramp’s engineering blog. The speed figure is from Ramp’s live system. The accuracy figures come from Ramp’s own test."
snapshot:
  - label: "Why it matters"
    text: "Ramp’s customers ask for spending reports in plain words. Each request has to become a precise query before any numbers come back."
  - label: "What changed"
    text: "An LLM used to write each query in one long pass. Now a decision model answers a chain of small questions, and code puts the answers together."
  - label: "Why an LLM alone falls short"
    text: "Given a complex catalog of data, the LLM could ignore the rules. Its queries then failed and had to be rebuilt."
  - label: "What to do"
    text: "Break a big LLM job into small choices with fixed options. Send what the decision model can’t handle to the LLM."
  - label: "What we haven’t checked"
    text: "Ramp did not say how many requests the decision model handles live, or how often it hands one to the LLM."
sources:
  - title: "Ramp Builders: Saving Time and Money with Decision Models, by Kiran Thawardas (Dec. 17, 2026)"
    url: https://builders.ramp.com/post/decision-models-for-reporting
    grade: Company report
---

Ramp stopped letting an LLM alone write the queries behind its spending reports.

Ramp sells corporate cards and software to manage company spending. Its customers can ask for a report in plain words. A finance manager might ask for “total card spend for the Engineering department” from March to May.

Before any numbers come back, that sentence has to become a precise query. The query names the data, the fields, the dates and the filters.

At Ramp, an LLM used to write that query. It read a catalog of Ramp’s data and wrote the whole query in one long pass. A typical request took about 18 seconds to set up.

Stop using LLMs alone. With a complex catalog, the LLM could ignore the rules about which fields go together. Then its query failed, and the LLM had to try again.

Its query came with no sign of how sure it was. That is an unknown risk.

However, when coupled with a decision model, the LLM writes only what the decision model can’t handle. A decision model is an AI that picks answers from a fixed list.

Ramp uses Jev, a decision model from a company called TypeSafe. Jev answers a chain of small questions. Plain code turns the answers into the query. The LLM takes the requests that fall outside what Jev covers.

When Jev handles a request, the query is ready in about 3 seconds. Ramp described the change this week on its engineering blog.

## How it works

**What a decision model is.** A decision model does not write. For each option on its list, it gives a percentage for how sure it is.

**The small questions.** Ramp breaks each request into separate choices. The first asks whether Ramp’s data can answer the request at all.

The next ones pick the dataset, the fields, the dates and the total. Each answer narrows the options for the next question.

Take the finance manager’s request. The decision model picks the spending data and the card-spend filter. It picks the Engineering department and the months of March through May. It picks the total amount as the measure.

**The bar.** Ramp accepts a choice only when the decision model is sure enough. That level of certainty is the bar. If two likely choices are close to a tie, Ramp asks the user which one they meant.

**Putting it together.** Code assembles the accepted choices into a query. No model writes it. Because every choice comes from a fixed list, Ramp can rule out fields that don’t fit together.

**The last step.** The decision model decides what happens next. It answers one last yes-or-no question: does this query match what the user asked? If yes, the query runs, and if no, the request goes to the LLM.

| Job | LLM alone | LLM coupled with a decision model |
| --- | --- | --- |
| Pick the data, fields, dates and totals | The LLM, in one long pass | The decision model, one small choice at a time |
| Write the query | The LLM | Plain code |
| Decide whether the query runs | Validation code, then the LLM tries again | The decision model’s yes-or-no answer |
| Requests outside what the decision model covers | The LLM | The LLM |

## How Ramp tested it

Ramp set up a test of 52 reporting requests with the right answers marked. It ran each request many times through several setups. Some used decision models. Others used LLMs that wrote out their answers.

The test had four tasks. One picked the dataset. Another picked the report’s layout. Two worked out the dates.

Jev was the fastest and the cheapest on all four tasks.

On every task but the hardest, the best decision model came within 4 points of the best LLM. The hardest task was the layout, which needs several answers at once.

There, the decision models averaged 83.1% right. The LLMs averaged 92.8%.

Ramp’s live system has two safeguards. A near tie goes to the user. And no query built from its choices runs without its final yes. Ramp has not published how well that works live.

## What it means for you

**Money.** In Ramp’s test, every decision model cost less per request than every LLM.

**Customers.** When the decision model handles a request, a finance manager waits a few seconds for the report to be set up, not 18.

**Risk.** The LLM could write a query that broke the rules. The decision model can only pick from the options Ramp allows. A query built from its choices runs only after its own final yes. A no sends the request to the LLM.

**Revenue.** In my view, a report that comes back in seconds is one people ask for more often. Ramp did not measure that.

### Decision models in other industries

- **Hiring.** The recruiting company Jack & Jill had a decision model make the first score on every candidate. An LLM read only the shortlist. Screening costs fell 88%. [How Jack & Jill did it](/blog/jack-and-jill-coupled-llm-decision-model/).
- **Security.** Harness had a decision model decide which software connections send data to AI. An LLM wrote explanations only where needed. [How Harness did it](/blog/harness-ai-api-inventory-decision-model/).
- **Logistics.** A manager could ask for late shipments by warehouse last week. A decision model would pick the shipping data, the dates and the measure. Code would build the report. This is my suggestion, not something Ramp tested.

### The hard questions

**Isn’t the decision model less accurate?** On the hardest task, yes, by about 10 points on average. On the other three, the best decision model was close to the best LLM. Ramp asks the user on near ties, and the decision model decides whether each query runs.

**Why not let the LLM answer the same small questions?** Ramp tested that. On the same multiple-choice questions, Jev was about 8 times faster than LLMs writing their answers.

**What happens to requests Jev can’t handle?** They go to the old LLM process.

**What does it cost to build?** More engineering at the start. Ramp keeps a large tree of questions and tunes the bar for each one.

**Are there limits?** Each question can offer at most 255 options. That is tight for dates, since a user can ask for any number of days. So Ramp lists the day counts people actually use.

### How to make the change in your own process

1. **Find an LLM job that is really a set of choices,** like picking data, fields and dates.
2. **Write each choice as one question** with a fixed list of options.
3. **Set a bar for each question,** and ask the user when two options nearly tie.
4. **Let code put the answers together.** No model should write the final result.
5. **Ask one last yes-or-no question** before the result is used.
6. **Send everything else to the LLM,** and count how often that happens.

## For your developer

Here is the pattern as code. The decision model answers each small question in turn. Code builds the query. A last yes-or-no answer decides whether the query runs or goes to the LLM. In my sketch, a choice below the bar also goes to the LLM. Ramp does not say what it does then. This is my sketch, not Ramp’s code, so what it would save is expected, not measured.

```python
BAR = 0.90   # act on a choice only at this certainty
TIE = 0.05   # two likely choices this close: ask the user
LIKELY = 0.30 # ...and both at least this likely

def build_report(request, steps, decide, ask_user, llm_build, run):
    plan = {}
    for step in steps:                         # dataset, fields, dates, measure, layout
        ranked = decide(request, step.question, step.options(plan))  # best first
        (best, sure), (second, next_sure) = ranked[0], (ranked + [(None, 0.0)])[1]
        if next_sure >= LIKELY and sure - next_sure < TIE:
            best = ask_user(step.question, [best, second])
        elif sure < BAR:
            return llm_build(request)          # outside what the decision model covers
        plan[step.name] = best
    query = assemble(plan)                     # plain code, no model
    answer, sure = decide(request, "Does this query match the request?", ["yes", "no"])[0]
    return run(query) if answer == "yes" and sure >= BAR else llm_build(request)
```

My worked example runs this on made-up reporting requests with the answers marked. It counts how many go to the LLM and how many the user has to settle. [Subscribe for access](/subscribe/).

## The fine print

- **The source.** “Saving Time and Money with Decision Models,” by Kiran Thawardas, on Ramp’s engineering blog, Ramp Builders, Dec. 17, 2026. I read the full post, including its test tables and method notes.
- **Who.** Ramp’s AI-powered reporting. Users ask through AskRamp or through Ramp’s connector inside Claude and ChatGPT.
- **Before.** The LLM’s query went through validation code. If it failed, the LLM tried again.
- **Status.** In production. Ramp says it still sends requests outside the decision model’s reach to the LLM process, so it can ship without breaking what works.
- **Speed.** Median time to build a query was about 18 seconds with the LLM. It is about 3 seconds when the decision model handles the request. Ramp calls that 6 times faster. On the same multiple-choice questions in a test, Jev 1.14 was about 8 times faster than LLMs writing structured answers.
- **The models.** TypeSafe’s Jev 1.14 as the decision model. The test also ran Gemini Decision 1 and GPT-6 Luna through decisions services, and GPT-6 Luna, Claude Haiku 5.5 and Gemini 3.1 Flash-Lite writing structured answers. Ramp does not name the LLM in its live process.
- **The test.** 52 reporting requests, 20 runs each, six setups and four tasks. A run counted as right only if every answer matched. Ramp gives ranges for each result based on resampling.
- **The bar and ties.** Ramp accepts a choice only if it meets its confidence bar. When two likely options nearly tie, it asks the user.
- **Per task.** Jev 1.14 was the fastest and cheapest on all four tasks. On the three easier tasks, the best decision model came within 4 points of the best LLM.
- **The hardest task.** Report layout, with four answers in one call. Decision models averaged 83.1% and LLMs 92.8%, a gap of 9.7 points. Jev scored 86.9% and the best LLM 97.5%.
- **Cost.** In the test, every decision model cost less per request than every LLM. Jev’s cost was estimated from TypeSafe’s published price as of Dec. 9, 2026.
- **An earlier test.** Picking the dataset for 157 requests, 89 of them real user questions with names removed. Jev 1.13 was right 97.4% of the time at a median of 0.16 seconds. The best LLM scored 97.7% but took several seconds.
- **Dates.** A question can offer at most 255 options. Ramp offers the numbers 1 to 240 plus common larger counts, which it says cover 99.99% of its users’ custom date ranges.
- **Not measured.** Ramp’s test compared decision models and LLMs on their own. It did not measure the accuracy of the full live system.
- **What’s missing.** How many requests run live, what share the decision model handles, how often the last yes-or-no answer sends one to the LLM, live accuracy, and money saved.
- **Other industries.** Jack & Jill and Harness figures come from their own reports, covered in my earlier posts. The logistics idea is mine.
- **Independence.** Decision Layer, this blog, is not affiliated with Ramp, TypeSafe, Jack & Jill or Harness.

## One next step

Ramp’s LLM used to write every report query. Now a decision model makes the choices, code builds the query, and the LLM takes what is left. Look for an LLM job in your own process that is really a set of choices.

My worked example shows how to build that chain and decide when to hand off to the LLM. Subscribe below for access.
