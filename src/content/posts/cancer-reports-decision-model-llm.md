---
title: "In a simulation, a small decision model and an LLM got 98% of cancer-report fields right"
dek: "Stop using LLMs alone on records. Two doctors let a decision model answer first and sent only its unsure answers to an LLM. Here is what worked and where it failed."
kind: Reality check
readMinutes: 8
author: Peter Schmitt
audience: For leaders whose teams turn reports, letters or case notes into database fields
published: 2026-12-12
lastChecked: 2026-12-12
modelVersion: Together AI’s Tev1 4B as the decision model, with GLM-5.3-flash as the LLM for unsure answers, as tested by Indranil Mallick and Paromita Roy
stats:
  - value: "98%"
    label: "of fields right, unsure answers passed to a cloud LLM"
  - value: "62%"
    label: "of answers settled by the decision model alone"
  - value: "4x"
    label: "faster than Qwen, a bigger LLM on the same computer"
  - value: "1 in 2"
    label: "cancers at the tissue edge missed by the decision model"
statsNote: "All numbers come from one study at Tata Medical Center in Kolkata, posted Nov. 15, 2026. The LLM was not run live. The doctors reused answers it had already given."
snapshot:
  - label: "Why it matters"
    text: "Hospitals, insurers and banks all turn free text into database fields. Each wrong field travels into every report built on it."
  - label: "What changed"
    text: "A small decision model answered every field with a percentage. Only the answers it was unsure about went to an LLM."
  - label: "Why an LLM alone falls short"
    text: "An LLM gives no number for how likely each answer is right. Every value carries an unknown risk."
  - label: "What to do"
    text: "Let a decision model answer first. Send what falls below the bar to an LLM. Check the bar field by field."
  - label: "What we haven’t checked"
    text: "It is one hospital, one cancer and one language. The bar was chosen on the same reports it was tested on."
sources:
  - title: "Mallick and Roy: Can decision models extract clinical data from cancer pathology reports? (arXiv, Nov. 15, 2026)"
    url: https://arxiv.org/abs/2611.20129
    grade: Independent reporting
---

Two doctors at Tata Medical Center in Kolkata had a pile of cancer reports to turn into data. Each pathology report is a page of free text written after surgery.

Someone has to read it and fill in the hospital’s database. Was the bone invaded? Were the edges of the removed tissue clear? How many lymph nodes held cancer?

Doctors use these findings to plan care. The database built from them feeds research, audits and registries.

Stop using LLMs alone. An LLM can fill in the fields, but it gives no number for how likely each answer is right. So every answer carries an unknown risk.

However, when coupled with a decision model, every answer starts with a number. A small decision model answered every field with a percentage. An LLM handled only the answers where that percentage was too low.

Indranil Mallick, a cancer doctor, and Paromita Roy, a pathologist, tested that split on 1,113 real reports. Here is what their results show.

## How it worked

A decision model is an AI that only makes choices. It gets a text and a list of options. It picks one and gives every option a percentage. It never writes text.

**The decision model’s job.** Tev1, a small open model from Together AI, ran on one computer in the hospital. For each report it answered 25 fixed-choice questions, such as whether the tumor had reached the bone.

**The LLM’s job.** A stronger LLM, GLM-5.3-flash, ran in the cloud. In the test, it took over only the answers where Tev1 was less than 94% sure.

That 94% is the bar. A bar is the percentage a decision model must reach before its answer stands without the LLM.

**The answer key.** The hospital keeps a clinical database for these same patients. Staff filled it in during routine care. A clinician and a pathologist checked it against the reports.

## What the test showed

**Alone, the decision model matched a bigger local LLM.** That LLM was Qwen, on the same computer. Tev1 got about 92% of fields right, and Qwen scored the same.

Tev1 took 15 seconds a report. That is about a quarter of Qwen’s time.

**Tev1 plus the cloud LLM nearly matched the cloud LLM alone.** With unsure answers sent to the cloud LLM, 98.2% of fields were right. The cloud LLM alone got 98.6%.

**Most answers never needed the LLM.** Tev1 settled about 62% of answers on its own.

**Tev1 and the local LLM failed in different places.** Tev1 struggled most with measurements. Qwen got other fields wrong. The authors wrote that this “favours combining them over choosing one.”

Even so, pairing Tev1 with that local LLM barely helped. The gain came from the much stronger cloud LLM.

## Where it failed

**Tev1 was overconfident on bone invasion.** It was about 85% sure on average. It was right only about half the time.

Across all fields, its confidence was close to its real accuracy. On bone invasion, it was far off.

**It missed half the cases with cancer at the edge.** Doctors call the edge of the removed tissue the margin. The study counts margins among the findings that matter most for care.

Tev1 caught 16 of 33 such cases. The cloud LLM, working alone, caught 31.

**Measurements were weak.** Tev1 had to read a depth like “1.2 cm” and pick a size band in one step. It often picked the band below. The authors now say to pull the number out first and sort it with simple code.

**Almost every report still reached the LLM.** Fewer than half the answers went to the LLM. Yet nearly nine in 10 reports sent it one or more. So the split cuts cloud answers, not cloud reports.

## Under the hood

**What the decision model is.** Tev1 is an experimental model from Together AI, built on a small open model from Alibaba’s Qwen family. It runs on one computer, so the report text stays in the building for that step.

**How it was trained.** Together AI released it as experimental. The authors note it was not trained on clinical text. The doctors did not retrain it.

**How the doctors set it up.** Code compares each percentage with the bar. Answers that clear it stand. The rest go to the LLM.

| Job | LLM alone | LLM coupled with a decision model |
| --- | --- | --- |
| Read the report and answer each field | The LLM | The decision model, with a percentage |
| Decide which answers stand | No one: all stand | The bar |
| Answer the unsure fields | Not needed | The LLM |
| Find fields where percentages mislead | No percentages to check | You, field by field, on past reports |

## What it means for you

**Money.** The study did not price the setup. The decision model ran on one local computer. The cloud LLM saw only the unsure answers, though nearly every report sent some.

**Customers.** In a hospital, the customer is the patient. A missed margin is one of the errors the study found the decision model weak on. So some fields need a stricter rule than others.

**Revenue.** In my view, faster and checked data lets a hospital or an insurer run audits and studies it could not staff before. The test did not measure that.

**Risk.** With an LLM alone, you cannot tell which answers to trust. With the coupling, every answer the decision model keeps has a number. You can test where that number holds.

### Decision models in other industries

- **Hiring.** The recruiting company Jack & Jill had a decision model make the first score on every candidate. An LLM read only the shortlist, and screening costs fell 88%. [How Jack & Jill did it](/blog/jack-and-jill-coupled-llm-decision-model/).
- **Security.** Harness had a decision model decide which software connections send data to AI. An LLM wrote explanations only where needed. [How Harness did it](/blog/harness-ai-api-inventory-decision-model/).
- **Insurance claims.** A claims team turning adjuster notes into fields faces the same split. A decision model could answer first, and an LLM could take the unsure fields. This is my suggestion, not something the study tested.

### The hard questions

**Why not just use the best LLM?** Alone it was slightly more accurate. But it gave no number for each answer. With the coupling, about six in 10 answers never went to the cloud.

**Is a 92% decision model good enough?** Not alone. On simple findings such as nerve invasion, it matched the best LLM. On bone invasion, measurements and margins, it did not.

**Can I trust the percentages?** Not without a test. Pooled across fields they held up. On bone invasion they did not.

**Will it hold on my records?** Only your own records can tell you. Set the bar on some, then test it on others it has never seen.

### How to make the change in your own process

1. **Pick one kind of document** with a fixed set of fields.
2. **Gather past documents** with answers you already trust.
3. **Ask a decision model every field,** with each answer as a fixed choice.
4. **Pull out numbers as numbers.** Sort them into bands with simple code.
5. **Set the bar on part of the past documents.** Test it on the rest.
6. **Check each field on its own.** Where the percentages mislead, send that field to the LLM every time.
7. **Let the LLM answer only what falls below the bar.**

## For your developer

Here is the pattern as code. The decision model answers each field with percentages. Answers that clear the bar stand, and the rest go to the LLM. Fields that failed your audit always go to the LLM. This is my sketch, not the study’s code, so the results are expected, not measured.

```python
def read_report(report, questions, decide, ask_llm, bar=0.94, always_ask=()):
    answers = {}
    for field, options in questions.items():
        chances = decide(report, field, options)           # the decision model: {option: chance}
        best = max(chances, key=chances.get)
        if chances[best] >= bar and field not in always_ask:
            answers[field] = best                          # the decision model decides
        else:
            answers[field] = ask_llm(report, field, options)  # unsure or untrusted: the LLM answers
    return answers

def fields_to_distrust(past, gap=0.10):                    # past: {field: [(chance, was_right), ...]}
    flagged = []
    for field, rows in past.items():
        sure = sum(p for p, _ in rows) / len(rows)
        right = sum(ok for _, ok in rows) / len(rows)
        if sure - right > gap:
            flagged.append(field)                          # it claims more than it delivers
    return flagged
```

My worked example runs this on made-up reports, with one field where the percentages mislead. It finds that field on past reports and tests the result on new ones. [Subscribe for access](/subscribe/).

The study’s authors have not published their code, as far as I could find.

## The fine print

- **The source.** Everything comes from the study by Indranil Mallick and Paromita Roy of Tata Medical Center, Kolkata, posted on arXiv on Nov. 15, 2026. It is a preprint, not yet peer reviewed. I read the full text.
- **Status.** It is a study on past reports. The LLM step was simulated by swapping in answers the LLM had already given. Nothing was deployed.
- **The bar.** The 94% bar was picked on the same reports it was scored on, not tested on fresh ones.
- **A weaker LLM.** Sending unsure answers to the local LLM instead gave at most 92.7%.
- **The reports.** The reports cover patients with mouth cancer treated with surgery between 2012 and 2020. They were stripped of names before analysis.
- **The answer key.** The hospital’s clinical database has its own errors. In 23 records, linked fields contradicted each other. A pathologist review of disagreements is under way.
- **The models.** The main decision model was Tev1 4B from Together AI. The doctors also tested a second one, Nimble 9B from Bespoke Labs, which did worse. The LLMs were Qwen3.5 9B on the same computer and GLM-5.3-flash in the cloud.
- **Accuracy.** Across 25 fields, Tev1 alone was 91.7% right and the local LLM 91.8%. The cloud LLM alone was 98.6%. Nimble was 86.2%.
- **The coupled result.** Answers below the 94% bar went to the cloud LLM. That sent 37.7% of answers on. Accuracy rose to 98.2% of fields.
- **A person instead of an LLM.** The authors also simulated a person, assumed always right, taking answers below a 95% bar. That sent 40% of answers to the person. Accuracy rose to 99.3%.
- **Speed.** Tev1 took 15 seconds a report and the local LLM 61 seconds, on one computer with an Intel graphics chip. The cloud LLM’s time is not comparable.
- **Bone invasion.** Tev1’s average confidence on that field was 84.5%. Its accuracy was 50.3%.
- **Margins.** Tev1 caught 16 of 33 involved margins. The cloud LLM caught 31.
- **Reports sent on.** At every bar from 0.8 up, at least 89% of reports had at least one answer sent to the LLM.
- **Tev1’s surest answers alone.** At a 95% bar with no LLM, Tev1’s answers that cleared it made up 60% of all answers. Of those, 98.9% were right.
- **Percentages overall.** Pooled over all fields, Tev1’s percentages were off from its real accuracy by about 3 points on average.
- **Simple findings.** On findings such as nerve invasion, Tev1 caught every case, as did the cloud LLM.
- **Contradictions.** Out of 1,113 reports, 91 of Tev1’s had at least one internal contradiction, such as nodes listed on the wrong side. The answer key had 23 and the cloud LLM 22.
- **Repeat runs.** Asking Tev1 again on 100 reports changed 6 of 2,500 answers.
- **Nimble.** Nimble improved sharply when asked two questions at a time instead of 25.
- **Other industries.** Jack & Jill and Harness figures come from their own reports, covered in my earlier posts.
- **Independence.** Decision Layer, this blog, is not affiliated with Tata Medical Center, the authors, Together AI, Bespoke Labs, Alibaba, the makers of GLM, Jack & Jill or Harness.

## One next step

Two doctors showed that a small decision model can settle most answers on its own. Sending its unsure answers to a cloud LLM came close to that LLM alone. The bar still has to be checked field by field.

My worked example shows how to run that field-by-field check on your own records. Subscribe below for access.
