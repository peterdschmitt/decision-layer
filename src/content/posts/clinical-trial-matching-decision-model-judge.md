---
title: "How coupling an LLM with a decision model cut the cost of judging trial fit 78%"
dek: "Stop using LLMs alone. Three students had an LLM write each patient’s search and a decision model judge each trial. The rankings were as good as an LLM doing both jobs."
kind: Comparison
readMinutes: 8
author: Peter Schmitt
audience: For leaders whose teams match people to offers, programs or services from long lists of rules
published: 2026-12-28
lastChecked: 2026-12-28
modelVersion: OpenAI’s gpt-6-luna to write search terms and as the LLM judge, TypeSafe’s Jev 1.14 as the decision model, as published by the project team
stats:
  - value: "78%"
    label: "lower cost when the decision model judges the trials"
  - value: "21x"
    label: "faster judging by the decision model"
  - value: "Equal"
    label: "ranking quality to the LLM judging every trial"
statsNote: "From the project team’s own published results on a public test set. The fine print says what the test can and can’t show."
snapshot:
  - label: "Why it matters"
    text: "Matching a person to the right program means reading long lists of rules. It is tempting to ask an LLM to check every rule."
  - label: "What changed"
    text: "An LLM read the patient’s notes and wrote what to search for. A decision model then decided how well each trial fit."
  - label: "Why an LLM alone falls short"
    text: "An LLM alone gives no number for how sure it is. That is an unknown risk. Judging every trial with an LLM was also the slow, costly step."
  - label: "What to do"
    text: "Let the LLM write the search. Let a decision model make the fit decision, with a percentage on each answer."
  - label: "What we haven’t checked"
    text: "How this works on real patient records. The test patients were written for a public contest."
sources:
  - title: "Bhatnagar, Patel and Ajith: Reading the Fine Print, ranking clinical trials with an LLM and a decision model (GitHub, Dec. 27, 2026)"
    url: https://github.com/suryaajith21/reading-the-fine-print
    grade: Company report
  - title: "Jin et al.: Matching patients to clinical trials with large language models (Nature Communications, 2024, via PubMed Central)"
    url: https://pmc.ncbi.nlm.nih.gov/articles/PMC11574183/
    grade: Independent reporting
  - title: "TypeSafe: Jev models (documentation)"
    url: https://docs.typesafe.ai/models.md
    grade: Official docs
---

Stop using LLMs alone. Three students in a New York University course showed why, in a test whose code and results are public.

The job is matching a patient to a clinical trial. Every trial has its own list of rules about who can join. A doctor or a recruiter has to read the patient’s notes against each list.

The obvious build is to hand the whole job to an LLM. An LLM is a large AI model, like the one behind ChatGPT, that reads and writes text.

The students built that version too. It worked. But the LLM took about 48 seconds to judge one patient’s trials.

The LLM’s score also gave no number for how sure it was. That is an unknown risk.

However, when coupled with a decision model, the LLM does only the part it is good at.

A decision model is an AI that picks one answer from a fixed list and says how sure it is. Here, the LLM read the patient’s notes and wrote the search. The decision model decided how well each trial fit.

The rankings were as good as the LLM doing both jobs. The judging cost 78% less.

## How the matching works

The students are Tatsat Bhatnagar, Kalp Patel and Rishi Ajith. They built the system as a final project for a course on building with generative AI. They published the code and results on Dec. 27.

**Step one, the LLM reads.** OpenAI’s gpt-6-luna reads each patient description. It writes a short summary and a ranked list of conditions to search for, such as a type of cancer or a heart problem.

**Step two, search.** Search software uses that list to pull the 20 most likely trials. It mixes keyword search with a search model built for medical text.

**Step three, the decision model decides.** Jev, a decision model from the AI company TypeSafe, gets the patient description and one trial at a time. It answers one question with three possible answers.

The patient is eligible. The patient has the right condition but is excluded by a rule. Or the trial is not relevant.

Jev gives a percentage for each answer. The students’ code ranks the trials by those percentages. A likely fit counts most. A near miss, where one rule rules the patient out, counts a little.

## The comparison

The students ran the same steps twice. In one version, Jev judged each trial.

In the other, the LLM judged each trial and gave it a score. That score rated the patient as a candidate. It did not say how sure the LLM was.

Everything else stayed the same. The LLM wrote the search terms in both. Same patients, same search, same 20 trials each.

| | The LLM judges each trial | The decision model judges each trial |
| --- | --- | --- |
| Who decides how well each trial fits | The LLM | The decision model |
| How sure is each answer | No number | A percentage on every answer |
| Top-10 trials the patient could join | About 66% | About 65% |
| Cost of judging | Full price | 78% less |
| Time to judge one patient’s trials | About 48 seconds | Just over 2 seconds |

## How they tested it

The students used a public test set from TREC, a contest run by a U.S. government science agency. The 2022 set has 50 made-up patient descriptions. The contest’s reviewers had already judged which trials fit each patient.

The students built and tuned their system on a separate set from 2021. They only ran the 2022 set at the end.

**Better than search alone.** Search alone put trials the patient could join in about half of the top spots. The LLM and the decision model each raised that to about two thirds.

**Just as good as the LLM.** The decision model ranked trials as well as the LLM judge did.

The table above shows the cost and speed.

## The decision model

**What it does.** It answers fixed questions about a patient and a trial. It gives a percentage for each possible answer. It writes no explanations.

**How it was trained.** TypeSafe’s documentation says Jev was trained so that its percentages match how often it is right. TypeSafe has not published its training data. The students did not train it.

**What the students set up.** They wrote the three answers in plain words, such as “the patient has the condition the trial targets and meets the inclusion criteria, and no exclusion criterion applies.” They also told it to treat any condition missing from the notes as one the patient does not have.

**What still uses an LLM.** Reading each patient description and writing the search list.

## What it means for you

**Money.** The judging step is where the volume is, since every person is checked against many options. Moving that step to a decision model cut its cost by more than three quarters.

**Speed.** The decision model judged a patient’s trials in seconds. The LLM took nearly a minute.

**Risk.** The decision model put a percentage on every fit decision. The ranking was built from those numbers.

**Revenue.** Not measured. This was a research project, not a product.

### Decision models in other processes

- **Hospital trial screening.** At Mass General Brigham and MIT, an LLM wrote the questions and a decision model answered them for every patient. [How the screening worked](/blog/clinical-trial-screening-decision-model/).
- **Finance.** Ramp’s AI sets up spending reports about six times faster since a decision model makes a chain of small choices. [How Ramp did it](/blog/ramp-spend-reports-decision-model/).
- **Gaming.** CyberAgent cut its AI screening bill for voice chat 85% with a decision model. [How CyberAgent did it](/blog/cyberagent-voice-chat-safety-decision-model/).

### The hard questions

**Were these real patients?** No. The patient descriptions were written for a public contest. Real records are longer and messier.

**Who decided the right answers?** The contest’s reviewers, not an AI model. That is stronger than an answer key written by AI.

**Should the AI check each rule one at a time?** No. The students tried that too. Both models ranked trials better when they judged the whole trial at once.

### How to make the change in your own process

I drew these steps from how the students built their system.

1. **Find the step where you check one person against many options,** such as programs, plans or offers.
2. **Let the LLM write the search** from messy text, such as notes or forms.
3. **Write the decision as a short fixed list of answers,** in plain words a new hire would understand.
4. **Let a decision model choose the answer** and give a percentage for each one.
5. **Rank by those percentages,** so the strongest fits come first.
6. **Test both versions on past cases** where your people already know the right answer.

## For your developer

Here is the pattern as code. The LLM writes the search terms. Search finds the candidates. The decision model decides how well each one fits, and code ranks them. This is my sketch, not the students’ code. Any gain from it in your work is expected, not measured.

```python
ANSWERS = {
    "eligible": "meets the entry rules and no exclusion rule applies",
    "excluded": "has the right condition but a rule rules them out",
    "not_relevant": "the trial targets a condition the person does not have",
}

def rank_trials(note, llm_terms, search, decide, top=20):
    terms = llm_terms(note)                    # LLM: read the note, list what to search for
    trials = search(terms)[:top]               # search: likely candidates
    scored = []
    for trial in trials:
        p = decide(note, trial, ANSWERS)       # decision model: a percentage per answer
        scored.append((2 * p["eligible"] + p["excluded"], trial))
    return [t for _, t in sorted(scored, key=lambda x: x[0], reverse=True)]
```

The students’ own code is public, in their GitHub repo: [suryaajith21/reading-the-fine-print](https://github.com/suryaajith21/reading-the-fine-print). My worked example runs my sketch on made-up people and programs. It shows how to compare a decision model judge with an LLM judge on cost and time. [Subscribe for access](/subscribe/).

## The fine print

- **The source.** The students’ GitHub repo, including their results file and code. I read both. The contest set is described in a 2024 paper by researchers at the National Library of Medicine.
- **The system.** gpt-6-luna wrote the search terms for both versions and judged trials in one of them. Jev 1.14 judged trials in the other. Both judges read the patient description and the trial text. Search mixed keyword search with MedCPT, a medical search model.
- **The test.** 50 made-up patient descriptions. Each patient had 20 trials to rank. The contest’s reviewers judged which trials fit.
- **The quality score.** The students used a standard ranking score that rewards putting real fits near the top. The decision model scored 0.006 lower than the LLM. The students’ statistics show the gap could favor either model, so I claim equal quality, not better.
- **The 78%.** The judging cost per patient, from the students’ recorded runs at the prices in their code. Writing the search terms costs the same in both versions. The students did not report that cost, so the saving on the whole system is smaller than 78%.
- **The speed.** Judging time only, added up per patient. About 48 seconds for the LLM judge. Just over 2 seconds for the decision model.
- **Rule by rule.** Judging each rule separately took the LLM about two minutes per patient. Both models ranked trials a little worse that way than judging the whole trial.
- **Their other tries.** The code also tests versions where the LLM steps in only when the decision model is unsure. Those results are not in the published summary, so I left them out.
- **Small test.** 50 patients show a pattern, not a rate for your process.
- **Other industries.** The Mass General Brigham, Ramp and CyberAgent figures come from earlier posts.
- **Independence.** Decision Layer, this blog, is not affiliated with the students, NYU, TypeSafe or OpenAI.

## One next step

Stop using LLMs alone. If your team checks people against long lists of rules, does every check need an LLM? Let the LLM write the search, and let a decision model decide.

We show you how. My worked example shows how to compare the two judges on your own data. Subscribe below for access.
