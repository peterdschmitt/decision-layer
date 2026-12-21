---
title: "An LLM coupled with a decision model found 4 times the trial matches keyword search did"
dek: "Stop using LLMs alone. At Mass General Brigham and MIT, an LLM wrote the questions and a decision model answered them for every patient. LLM work fell 690-fold."
kind: Explainer
readMinutes: 7
author: Peter Schmitt
audience: For leaders who need to find the right few cases in a large pile of records
published: 2026-12-04
lastChecked: 2026-12-04
modelVersion: Clinical System One (CS1-4B) as the decision model and GLM-5.3 as the LLM, as run in the researchers’ study
stats:
  - value: "4x"
    label: "as many judged-eligible patients in each shortlist"
  - value: "690x"
    label: "less LLM work than an LLM reading every chart"
  - value: "50%"
    label: "of the shortlist judged eligible in a vitamin C trial"
  - value: "6.4x"
    label: "faster than the strongest larger decision model tested"
statsNote: "The pair is the LLM coupled with the decision model. The 4x compares the pair with keyword search, not with an LLM alone. Study numbers come from the researchers’ preprint."
snapshot:
  - label: "Why it matters"
    text: "Trials need the right patients, and finding them means reading charts. The pair ranked 1,000 past patients. The LLM read no charts to build the ranking."
  - label: "Where the money is"
    text: "LLM work fell 690-fold against having an LLM read every chart. The decision model is small enough to run on one desktop machine."
  - label: "Why AI alone hasn’t delivered it"
    text: "An LLM reading every chart was about as accurate in a smaller test. The researchers judged it too costly to run on all 1,000 patients."
  - label: "What to do"
    text: "Let the LLM turn the rules into questions. Let a decision model answer them for every record. Rank by the answers."
  - label: "What we haven’t checked"
    text: "The study looked back at past records. An LLM, not doctors, judged which patients were eligible."
sources:
  - title: "Zhang, Vuong, Wagner and others (Mass General Brigham AI Institute, Harvard Medical School, MIT): A general-purpose System One decision model for clinical records, arXiv 2610.27099 (Oct. 19, 2026)"
    url: https://arxiv.org/abs/2610.27099
    grade: Independent reporting
  - title: "ClinicalTrials.gov: VITC-SHOCK, vitamin C in septic shock (NCT03338569)"
    url: https://clinicaltrials.gov/study/NCT03338569
    grade: Official docs
---

Stop using LLMs alone. Researchers at Mass General Brigham and MIT coupled an LLM with a decision model to find patients for clinical trials. Their shortlists held 4 times as many likely matches as keyword search.

Take one trial. It tested vitamin C for patients in septic shock. To join, a patient had to be an adult on drugs to raise blood pressure. Their lactate, a blood marker of stress, also had to be high.

Finding those patients means reading charts. Each chart can hold years of notes, scans and lab results.

An LLM could read every chart. In a smaller test, it was about as accurate. The researchers found it too costly to run on all 1,000 patients. In my view, an LLM used alone is also an unknown risk, because no one knows how often it is wrong.

However, when coupled with a decision model, the LLM never reads a patient’s chart to build the list.

A decision model is an AI that answers fixed questions. It gives each possible answer a percentage.

Here, the LLM wrote the questions, and the decision model answered them for every patient. Plain code ranked the patients. I’ll call this coupled setup the pair.

The LLM did 690 times less work than an LLM reading every chart. In the vitamin C trial, half of the pair’s shortlist was judged eligible. I like this design because each model does one job.

## Who did it

Researchers from the Mass General Brigham AI Institute, Harvard Medical School and MIT wrote the study. Faisal Mahmood and Long Phi Le led it. They posted it on Oct. 19.

They trained the decision model, called Clinical System One, from an existing small decision model. They trained it on records from 3.6 million Mass General Brigham patients. The LLM was GLM-5.3, an open model.

## How it worked before

Teams that fill trials have two common tools.

**Keyword search.** It finds charts that use the trial’s words. It misses charts that say the same thing another way. In this study, it rarely put eligible patients near the top.

**An LLM reading every chart.** It understands the notes. But each patient has many documents, and each trial adds more reading. The researchers did not run it on all 1,000 patients because of the cost.

## What changed, step by step

**1. The LLM reads the trial’s rules.** It never sees a patient record. It turns each rule into a short question with fixed answers.

**2. Each question is narrow.** For the vitamin C trial, one question asked whether the patient was getting drugs to raise blood pressure during this stay. The answer is yes or no.

**3. The decision model answers every question for every record.** It gives each answer a percentage. It can also answer “not documented.”

**4. Code ranks the patients.** It combines the percentages into one chance that the patient meets every rule. A missing answer counts against the patient.

**5. People take it from there.** The researchers say the decision model must not make decisions about individual patients alone. The ranked list goes to the trial team.

## How they tested it

The test used 1,000 past patients from a public research database of intensive care and emergency records. These were not the patients the decision model was trained on.

The researchers took 17 registered trials and used their rules as written. They ranked patients for each trial with the pair and with keyword search.

Each method made a shortlist of 20 patients per trial.

To grade the lists, the same LLM then read each shortlisted patient’s full record. This grading step was separate from the ranking. It graded each patient as eligible, possibly eligible or not. It did not know which method had picked them.

## What happened

**Four times the eligible patients.** The pair’s shortlists held about 4 times as many judged-eligible patients as keyword search.

**It won almost every trial.** In 13 trials, the grader found at least one eligible patient. The pair ranked better than keyword search in all but one.

**A clear example.** In the vitamin C trial, half of the pair’s shortlist was judged eligible. Most of those judged not eligible missed one rule, the lactate level.

**Far less LLM work.** The LLM only wrote questions, once per trial. Spread across all the patients, the LLM did 690 times less work than reading every chart.

## Where it fell short

On rules that live only in doctors’ notes, the pair did slightly worse than an LLM reading every chart. On rules found in lab results and other fixed fields, the pair and the LLM were about even.

Keyword search won one trial, on blood clots. The study does not say why.

## How it works

**What the decision model does.** Clinical System One reads a document and answers fixed questions about it. It cannot invent an answer outside the options it is given. Its percentages decide what happens next: where each patient lands on the list.

**How it was trained.** The researchers published this. It learned from 12.4 million questions asked of real records. The answers came from three places: a larger LLM, rules applied to lab results and other fixed fields, and what later happened to patients.

**Why it is small.** It runs on one desktop machine, about 2,000 notes an hour. The researchers note that data agreements “often rule out hosted models.” Clinical System One can stay inside the hospital.

**What the LLM does.** It turns rules written for people into questions a decision model can answer. That is a writing job, and LLMs are good at it.

| Job | Before | After |
| --- | --- | --- |
| Reading the trial’s rules | A person, or an LLM | The LLM, once per trial |
| Reading every patient record | Keyword search, or an LLM | The decision model |
| Ranking patients | Search scores | Code, from the decision model’s percentages |
| Deciding who to contact | The trial team | The trial team |

## What it means for you

**Money.** The LLM, the expensive model, does the small job. LLM work fell 690-fold, and the decision model runs on modest hardware.

**Staff time.** In my view, a better shortlist means trial staff spend their time on likely matches. The study did not measure staff time.

**Revenue.** In my view, trials that fill faster finish sooner. The study did not measure enrollment. The researchers say a team could have every candidate “ranked within days.”

**Risk.** Patient records can stay on hospital machines. Each answer comes with a percentage from the decision model. I would check those percentages against a graded sample.

### Decision models in other industries

- **Hiring.** The recruiting company Jack & Jill had a decision model score every candidate. An LLM read only the shortlist, and screening costs fell 88%. [How Jack & Jill did it](https://decision-layer-indol.vercel.app/blog/jack-and-jill-coupled-llm-decision-model/).
- **Security.** Harness had a decision model decide which software connections send data to AI. An LLM wrote explanations only where needed. [How Harness did it](https://decision-layer-indol.vercel.app/blog/harness-ai-api-inventory-decision-model/).
- **Any rulebook.** The same design fits loan rules, insurance policy terms or supplier requirements. An LLM turns the rulebook into questions, and a decision model answers them for every file. This is my suggestion, not something the study tested.

### The hard questions

**Who judged eligibility?** An LLM did, not doctors. I would have a clinician grade a sample before relying on the ranking. The fine print has the details.

**Why not let the LLM read everything?** It costs far more. At 1,000 patients, the researchers did not run it.

**What if a rule is badly worded?** The LLM’s questions are only as good as the rules. I would have the trial team write each rule plainly before the first run.

**Who should own this?** I would give it to whoever runs trial enrollment. They know the rules and decide who gets a call.

### How to make the change in your own process

1. **Find a rulebook** that someone checks against a large pile of records.
2. **Have your team write each rule plainly,** one condition per rule.
3. **Have an LLM turn each rule into a narrow question** with fixed answers, including “not documented.”
4. **Let a decision model answer every question for every record.**
5. **Rank the records in code** by the chance they meet every rule.
6. **Grade a sample of the top of the list** by hand, against your own answer key.
7. **Hand the list to the people who decide.**

## For your developer

Here is the pattern as code. The LLM writes questions from the rules, once. The decision model answers them for every record. Code ranks. This is my sketch, not the researchers’ code. I haven’t run it on real records, so the results are expected, not measured.

```python
def screen(trial_rules, patients, llm_write_questions, decide, top=20):
    questions = llm_write_questions(trial_rules)       # once per trial; the LLM never sees a record
    ranked = []
    for patient in patients:
        chance = 1.0
        for q in questions:                             # q: text, options, and whether it includes or excludes
            p_yes = max(decide(q["text"], doc, ["yes", "no", "not documented"])["yes"]
                        for doc in patient["documents"])
            chance *= p_yes if q["kind"] == "include" else 1 - p_yes
        ranked.append((chance, patient["id"]))
    ranked.sort(reverse=True)
    return ranked[:top]                                 # the trial team decides who to contact
```

My worked example adds keyword search for comparison, scored against an answer key. [Subscribe for access](https://decision-layer-indol.vercel.app/subscribe/).

## The fine print

- **The source.** Everything about the study comes from its preprint, posted on arXiv on Oct. 19, 2026. It has not been peer reviewed. I have not rerun it.
- **Who judged eligibility.** GLM-5.3, the same LLM that wrote the questions, graded the top 20 patients. It read each full record twice, with the rules in different orders. The researchers say an LLM judge “can favour” its own outputs. No clinician graded the ranking.
- **Looking back.** The study used past records. The decision model has not been tested on live patients or used in a real trial.
- **The patients.** The screen used 1,000 patients from MIMIC-IV, a public database from one Boston hospital’s intensive care unit and emergency department. The decision model was trained on Mass General Brigham records from 24 sites.
- **The trials.** Of 17 trials, 4 had no eligible patient among those graded. The rankings cover the other 13.
- **The 4x.** The pair’s shortlist of 20 held 3.5 judged-eligible patients per trial, on average. Keyword search held 0.8. That is about 4.4 times. Counting “possibly eligible” too, it was about 3.8 times.
- **The 690x.** This counts LLM work per patient, in the units LLMs are billed by. An LLM reading every chart was measured on 200 patients. The count leaves out the decision model’s own computing and any check of the top candidates.
- **The comparison with an LLM reading every chart.** On 70 rules found in fixed fields, the pair scored 88% and the LLM 87%, too close to call. On 36 rules found only in notes, the pair scored 77% and the LLM 80%. The answer key for those 36 rules came from that same LLM.
- **Speed.** The decision model answered 40 questions about one note in 1.8 seconds. The strongest larger decision model, with 27 billion parameters, took 11.5 seconds. Part of that gap came from the other model’s code.
- **Training.** The decision model is 4 billion parameters, built on Decision 2.0 Nox-4B. Its training answers came from GLM-5.3-Flash, from rules on structured data and from later patient outcomes.
- **Release.** The researchers say Clinical System One and its code will be released after institutional approval. I found no release yet.
- **Funding.** The study was funded in part by Brigham and Women’s Hospital and Massachusetts General Hospital. The preprint has no conflicts statement.
- **Other industries.** Jack & Jill and Harness figures come from their own reports, covered in my earlier posts.
- **Independence.** Decision Layer is not affiliated with Mass General Brigham, Harvard, MIT, the makers of GLM-5.3 or Decision 2.0, Jack & Jill or Harness.

## One next step

The pair found 4 times as many likely matches as keyword search. The LLM never read a chart to build the list. My worked example shows how to run the same ranking on your own records and rules. Subscribe below for access.
