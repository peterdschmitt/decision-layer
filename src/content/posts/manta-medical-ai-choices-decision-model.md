---
title: "In a lab test, a decision model cut a medical AI’s LLM calls by three-quarters"
dek: "Stop using LLMs alone. Researchers at Stanford and Ghent let a decision model make the choices in ten medical AI systems. Nine of them scored higher."
kind: Comparison
readMinutes: 9
author: Peter Schmitt
audience: For leaders whose teams are building AI systems that work through several steps
published: 2026-12-20
lastChecked: 2026-12-20
modelVersion: MANTA, an open decision model for medicine, placed inside ten published medical AI systems by its builders at Stanford and Ghent University
stats:
  - value: "75%"
    label: "fewer LLM calls in a five-stage medical workflow"
  - value: "9 of 10"
    label: "medical AI systems that scored higher"
  - value: "39%"
    label: "fewer LLM calls from one handoff alone"
statsNote: "All figures come from one research report posted Dec. 14, 2026. The team that built the decision model ran the tests, on public medical test sets, not on patients."
snapshot:
  - label: "Why it matters"
    text: "Many AI systems ask an LLM to make every choice along the way. Some add more LLMs to vote and to send weak work back."
  - label: "What changed"
    text: "A decision model made the choices that come from a fixed list. The LLM kept writing reports and running tools."
  - label: "Why an LLM alone falls short"
    text: "An LLM gives no number for how sure it is. Adding more LLMs adds cost without adding that number."
  - label: "What to do"
    text: "List every choice your LLM makes. Give the fixed-list ones to a decision model, and keep the writing with the LLM."
  - label: "What we haven’t checked"
    text: "No hospital has used this. The tests ran on public data, and the cost cut counts LLM calls only."
sources:
  - title: "Van Puyvelde, Pizurica, Gulluk, Van Criekinge and Gevaert: MANTA: Medical Answers, Natively from Text And images (arXiv, Dec. 14, 2026)"
    url: https://arxiv.org/abs/2612.23439
    grade: Independent reporting
  - title: "MANTA-27B open model card (Hugging Face)"
    url: https://huggingface.co/gevaertlab/MANTA-27B
    grade: Official docs
---

Max Van Puyvelde and four colleagues at Stanford and Ghent University took apart ten medical AI systems that other groups had built. In each one, they listed every choice the LLM made.

Some choices picked a tool. Some decided when to stop. Some picked the final answer from a short list.

Then the team handed those choices to a decision model they had built, called MANTA. The LLM kept writing text and running tools.

Nine of the ten systems scored higher. The team posted the results last Monday as a research report. The tests used public medical test sets, not real patients.

Stop using LLMs alone. In these systems, an LLM made every choice in words. It gave no number for how sure it was. That is an unknown risk at every step.

Some of the systems tried to cover that risk with more LLMs. They asked several LLMs and had another one sum up. They added one more LLM to send weak work back.

However, when coupled with a decision model, the LLM does only the writing. A decision model is an AI that picks answers from a fixed list. For each option, it gives a percentage for how sure it is.

## The workflow with five stages

One system, called MedChain, takes a patient’s case report through five stages. It picks a hospital department and the tests to order. It writes an imaging report and a diagnosis. Then it picks a treatment.

At each stage, three LLMs act as experts. A fourth LLM acts as a manager and sums up. Another LLM decides whether the stage’s work moves on, and it can send the work back several times.

In the team’s runs, that came to 57 LLM calls for each case.

Three of the five stages end in a choice from a fixed list. The team gave those choices to MANTA. They also let it decide whether each stage’s work moves on. The LLM still wrote the imaging report and the diagnosis.

The team ran 200 test cases. LLM calls fell to a quarter of what they had been.

The score rose 5.5 points. The team says scores moved about 2 points from one run to the next.

One handoff did much of the work. When MANTA alone decided whether work moved on, LLM calls fell 39%. The score went up as well.

## When the decision model is unsure

Another system had a panel of LLMs debate each question from a medical licensing exam. The team let MANTA answer first.

The panel met only when MANTA was less than 70% sure. That level of certainty is the bar.

The test had 200 questions. Accuracy rose 28.5 points.

Each answer took about 5 seconds.

Before, the panel took about 30 seconds per question.

The decision model decided what happened next: answer now, or call the panel.

## How the ten systems compared

| System | What it does | With the decision model |
| --- | --- | --- |
| MedRAX | Answers chest X-ray questions with six image tools | Higher score, at about half the LLM cost |
| MedChain | Moves a case through five stages, from department to treatment | Higher score, a quarter of the LLM calls |
| Meissa | A panel of LLMs debates exam questions | Much higher score, the panel meets less often |
| AgentClinic | Simulates a doctor interviewing a patient | Higher score, lower LLM cost |
| MARC | Three LLMs in a row answer research questions | Higher score, about half the LLM cost |
| MedAgent-Pro | Screens eye images for glaucoma | Higher score, no LLM calls |
| SPARK | Spots duplicate research ideas | Agrees more with a stronger LLM’s ratings, no LLM calls |
| ClinicalAgents | Another five-stage case workflow | Higher score, but more computing overall |
| TxAgent | Answers drug and therapy questions | Higher only with the smaller decision model |
| ClinSeekAgent | Searches long intensive-care records | No clear change |

The one miss was the intensive-care search. Those records were far longer than MANTA can read at once.

In three systems, MANTA alone beat the whole system. But two of those test sets came from data MANTA was trained on.

## What it means for you

**Money.** Every LLM call you remove is one you stop paying for. But the cut to a quarter counts LLM calls only. The decision model needs its own computers. In one system with a small LLM, the larger decision model used more computing in total.

**Speed.** In the debate panel, each answer came back about 6 times faster. Most questions never reached the panel.

**Risk.** Each choice now comes with a percentage. Below the bar, the old LLM panel takes over. A panel of LLMs gives no such number.

**Quality.** In my view, this is the surprise. Removing LLM calls raised the score. Several LLMs voting did not beat one decision model choosing from a fixed list.

### Decision models in other industries

- **Hiring.** The recruiting company Jack & Jill had a decision model make the first score on every candidate. An LLM read only the shortlist. Screening costs fell 88%. [How Jack & Jill did it](/blog/jack-and-jill-coupled-llm-decision-model/).
- **Security.** Harness had a decision model decide which software connections send data to AI. An LLM wrote explanations only where needed. [How Harness did it](/blog/harness-ai-api-inventory-decision-model/).
- **Customer service.** Some support systems ask several LLMs to agree on how to handle a complaint. A decision model could pick the action, and the LLMs could meet only when it is unsure. This is my suggestion, not something the team tested.

### The hard questions

**Does this prove it works in my business?** No. This was a lab study on public medical test sets. The team that built MANTA ran it. No hospital has used it.

**Is the decision model’s computing free?** No. The team counted LLM calls, not the decision model’s own running cost. Ask for the full cost on your own computers.

**Why keep the LLM at all?** It still writes reports and runs tools. The authors say a full system still matters when information must be gathered first, as in a patient interview.

**What if the decision model is sure and wrong?** On data unlike its training, its percentages were less reliable. Set the bar on your own cases, and check it again when your cases change.

**Were the original systems at their best?** Not always. In two systems, the team’s starting scores were well below what the original builders reported.

### How to make the change in your own process

1. **List every choice your LLM makes,** from which tool to use to when to stop.
2. **Mark the ones with a fixed list of options.** Those are the decision model’s job.
3. **Hand them over one at a time,** and measure each change.
4. **Set a bar.** Below it, send the choice back to the LLM or to a person.
5. **Keep the writing with the LLM.**
6. **Count the full cost,** including the decision model’s own computers.

## For your developer

Here is the pattern as code. Each stage that ends in a fixed choice goes to the decision model. Below the bar, the old LLM panel takes over. Free text stays with the LLM. The decision model also decides whether a stage moves on or runs again. This is my sketch, not the team’s code, so what it would save is expected, not measured.

```python
BAR = 0.70        # act on a choice only at this certainty
MAX_TRIES = 3     # times a stage may run before it goes to a person

def run_stage(case, stage, decide, llm_panel, llm_write):
    if not stage.options:                           # free text, like a report
        return llm_write(case, stage)
    best, sure = decide(case, stage.question, stage.options)[0]
    return best if sure >= BAR else llm_panel(case, stage)   # unsure: the old panel

def run_case(case, stages, decide, llm_panel, llm_write, to_person):
    for stage in stages:                            # department, tests, report, ...
        for _ in range(MAX_TRIES):
            case[stage.name] = run_stage(case, stage, decide, llm_panel, llm_write)
            answer, sure = decide(case, f"Move on from {stage.name}?", ["yes", "no"])[0]
            if answer == "yes" and sure >= BAR:
                break                               # next stage, no LLM call spent
        else:
            return to_person(case, stage)
    return case
```

My worked example runs this on made-up cases with the answers marked. It counts the LLM calls saved and how many cases go to the panel or to a person. [Subscribe for access](/subscribe/).

## The fine print

- **The source.** “MANTA: Medical Answers, Natively from Text And images,” by Max Van Puyvelde, Marija Pizurica, Ibrahim Gulluk, Wim Van Criekinge and Olivier Gevaert. Stanford’s Division of Computational Medicine and Ghent University. Posted to arXiv on Dec. 14, 2026, as a technical report. I read the full report, including its tables and appendix notes.
- **Status.** A lab study. The authors call MANTA “a research model, not a medical device.” The models are free to download.
- **The ten systems.** Built and published by other groups. The MANTA team ran each one on its own public test set, with and without MANTA. MANTA was not retrained for any of them.
- **Nine of ten.** The count includes TxAgent, which improved only with the smaller MANTA. The larger one scored slightly lower there and used more computing. ClinSeekAgent showed no change beyond noise.
- **MedChain.** 200 test cases. The score is the average of five stage scores, as in the original MedChain paper. It rose from 0.535 to 0.590. Backbone LLM calls averaged 57.4 per case and fell to 0.25 of that. The team gives run-to-run variation as about 2 points. MedChain was not part of MANTA’s training data.
- **The 39%.** Giving MANTA only the decision on whether a stage’s output is accepted cut LLM calls to 0.61 of the original. The score rose from 0.535 to 0.565.
- **The LLM in MedChain.** A small open model, Qwen2.5-VL-7B, run locally.
- **The debate panel.** Meissa, on 200 exam questions from the MedQA set. MANTA answered first, and the panel ran only below 70% certainty. Accuracy rose from 0.585 to 0.870 with the larger MANTA. Time per question fell from 29.7 to 5.1 seconds. Computing fell to 0.27 of the original.
- **Cost units.** The report measures cost in each system’s own unit: API dollars, LLM calls or computing. For systems on paid LLMs, the dollar figures leave out MANTA’s own computers. For ClinicalAgents, the larger MANTA used 1.39 times the original computing.
- **MANTA alone.** It beat the whole system on three test sets. Two of those sets, REFUGE and PubMedQA, were MANTA training sources, with test items held out.
- **Starting scores.** The team’s MedRAX starting score was 0.435, against 0.63 published with an earlier GPT-4o. MedAgent-Pro started at 0.581, against 90% published, after the team removed a step that relied on the answers.
- **AgentClinic.** Some setups ran on fewer than all 120 cases because the team hit its LLM spending limit.
- **Reliability of percentages.** On data from its training sources, MANTA’s percentages matched its hit rate closely. On 18 outside data sets, they matched less well.
- **Grade.** I mark this as independent reporting because the ten systems were built by others. But the team that built MANTA ran the tests.
- **Other industries.** Jack & Jill and Harness figures come from their own reports, covered in my earlier posts. The customer-service idea is mine.
- **Independence.** Decision Layer, this blog, is not affiliated with Stanford, Ghent University, the MANTA team, Jack & Jill or Harness.

## One next step

In ten medical AI systems, an LLM made every choice. A decision model took over the choices from fixed lists, and nine systems scored higher with fewer LLM calls. List the choices your own LLM makes, and mark the ones with a fixed list.

My worked example shows how to hand those choices to a decision model and when to call the LLM back. Subscribe below for access.
