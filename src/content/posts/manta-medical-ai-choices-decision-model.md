---
title: "In a lab test, a decision model cut a medical AI’s LLM calls by three-quarters"
dek: "Stop using LLMs alone. Researchers at Stanford and Ghent let a decision model make the fixed-list choices in medical AI systems. Nine of ten scored higher."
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
    label: "fewer LLM calls when MANTA decided if work moved on"
statsNote: "All figures come from one research report posted Dec. 14, 2026. The team that built the decision model ran the tests, on public medical test sets, not on patients."
snapshot:
  - label: "Why it matters"
    text: "Many AI systems ask an LLM to make every choice along the way. Some add more LLMs to vote and to send weak work back."
  - label: "What changed"
    text: "A decision model made the choices that come from a fixed list. The LLM kept writing reports and running tools."
  - label: "Why an LLM alone falls short"
    text: "An LLM gives no reliable number for how sure it is. Adding more LLMs adds cost without adding one."
  - label: "What to do"
    text: "List every choice your LLM makes. Give the fixed-list ones to a decision model, and keep the writing with the LLM."
  - label: "What we haven’t checked"
    text: "No hospital has used this. The tests ran on public data, and the cost cut counts LLM calls only."
sources:
  - title: "Van Puyvelde, Pizurica, Gulluk, Van Criekinge and Gevaert: MANTA: Medical Answers, Natively from Text And images (arXiv, Dec. 14, 2026)"
    url: https://arxiv.org/abs/2612.23439
    grade: Company report
  - title: "MANTA-27B open model card (Hugging Face)"
    url: https://huggingface.co/gevaertlab/MANTA-27B
    grade: Official docs
---

Max Van Puyvelde and colleagues at Stanford and Ghent University took medical AI systems that other groups had built. They let a decision model make the choices that come from a fixed list. Nine of the ten systems scored higher.

In one system, MedChain, LLM calls fell by three-quarters. Its score went up too.

Stop using LLMs alone. In these systems, an LLM made every choice in words. It picked which tool to use, when to stop and which answer to give.

The LLM gave no reliable number for how sure it was. So no one could tell when it was guessing. That is an unknown risk at every step.

Some of the systems tried to cover that risk with more LLMs. They asked several LLMs and had another one sum up. They added one more LLM to send weak work back.

However, when coupled with a decision model, most systems needed less LLM work, not more. The LLM writes text and runs tools. The decision model makes the fixed-list choices.

A decision model is an AI that picks answers from a fixed list. For each option, it gives a percentage for how sure it is.

The team built its own decision model, called MANTA. It comes in a larger and a smaller version.

## The workflow with five stages

One system, called MedChain, takes a patient’s case report through five stages. It picks a hospital department and the tests to order. It writes an imaging report and a diagnosis. Then it picks a treatment.

At each stage, three LLMs act as experts. A fourth LLM acts as a manager and sums up. Another LLM decides whether the stage’s work moves on, and it can send the work back several times.

In the team’s runs, that came to 57 LLM calls for each case.

Three of the five stages end in a choice from a fixed list. The team gave those choices to MANTA. They also let it decide whether each stage’s work moves on. The LLM still wrote the imaging report and the diagnosis.

The team ran 200 test cases. LLM calls fell to a quarter of what they had been.

The score rose 5.5 points. Scores moved about 2 points from one run to the next, so the gain is well above the usual swing.

One handoff did much of the work. When MANTA only decided whether work moved on, LLM calls fell 39%. The score rose a little more than the usual swing.

## When the decision model is unsure

Another system had a panel of LLMs debate each question from a medical licensing exam. The team let MANTA answer first.

The panel met only when MANTA was less than 70% sure. I call that cutoff the bar.

The test had 200 questions. The LLM panel alone got 58.5% right.

With the larger MANTA answering first, the system got 87% right.

On average, each answer took about 5 seconds.

Before, the panel took about 30 seconds per question.

MANTA decides what happens next: answer now, or call the panel.

## How the ten systems compared

| System | What it does | With MANTA |
| --- | --- | --- |
| MedRAX | Answers chest X-ray questions with six image tools | Higher score, at 57% of the LLM cost |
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

## What it means for you

**Money.** Fewer LLM calls mean less spent on LLMs. But in two systems, the larger MANTA used more computing in total than the original setup.

**Speed.** In the debate panel, each answer came back about 6 times faster.

**Risk.** Each choice now comes with a percentage. In the debate panel, a choice below the bar went back to the LLMs. A panel of LLMs gives no such number.

**Quality.** This surprised me. MedChain made a quarter of the LLM calls and scored higher. On each of MedChain’s fixed-list stages, MANTA scored higher than the panel of LLMs.

**Customers.** For a patient or a customer, the gain is a faster answer that scored better in testing. In this study, no patient saw any of it.

**Revenue.** In my view, the bigger prize is the work these savings make affordable. The study measured no revenue.

### Decision models in other industries

- **Hiring.** The recruiting company Jack & Jill had a decision model make the first score on every candidate. An LLM read only the shortlist. Screening costs fell 88%. [How Jack & Jill did it](/blog/jack-and-jill-coupled-llm-decision-model/).
- **Security.** Harness had a decision model decide which software connections send data to AI. An LLM wrote explanations only where needed. [How Harness did it](/blog/harness-ai-api-inventory-decision-model/).
- **Customer service.** Some support systems ask several LLMs to agree on how to handle a complaint. A decision model could pick the action, and the LLMs could meet only when it is unsure. This is my suggestion, not something the team tested.

### The hard questions

**Does this prove it works in my business?** No. This was a lab study on public medical test sets. The team that built MANTA ran it. No hospital has used it.

**Is the decision model’s computing free?** No. For MedChain and the systems on paid LLMs, the team counted LLM calls or LLM bills only. Ask for the full cost on your own computers.

**Why keep the LLM at all?** It still writes reports and runs tools.

In three systems, MANTA on its own beat the original LLM setup. But it had trained on data from two of those test sets. The authors say a full system still matters when information must be gathered first, as in a patient interview.

**What if the decision model is sure and wrong?** On data unlike its training, its percentages were less reliable. Set the bar on your own cases, and check it again when your cases change.

**Were the original systems at their best?** Not always. In at least three systems, the team’s starting scores were well below what the original builders reported. With MANTA, one of them only climbed back to its builders’ published score.

### How to make the change in your own process

1. **List every choice your LLM makes,** from which tool to use to when to stop.
2. **Mark the ones with a fixed list of options.** Those are the decision model’s job.
3. **Hand them over one at a time,** and measure each change.
4. **Set a bar.** Below it, send the choice back to the LLM or to a person.
5. **Keep the writing with the LLM.**
6. **Count the full cost,** including the decision model’s own computers.

## For your developer

Here is the pattern as code. Each stage that ends in a fixed choice goes to the decision model. Below the bar, the old LLM panel takes over. Free text stays with the LLM. The decision model also decides whether a stage moves on or runs again. After three tries, the case goes to a person. The bar, the retries and the person are my additions. This is my sketch, not the team’s code, so what it would save is expected, not measured.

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
- **MedChain.** 200 test cases. The score is the average of five stage scores, as in the original MedChain paper. It rose from 0.535 to 0.590. Backbone LLM calls averaged 57.4 per case and fell to 0.25 of that. The team gives run-to-run variation as about 2 points. MedChain was not part of MANTA’s training data. The report says three of the five stages end in a choice from a fixed set of options, and that MANTA scored higher than the expert group on each.
- **The 39%.** Giving MANTA only the decision on whether a stage’s output is accepted cut LLM calls to 0.61 of the original. The score rose from 0.535 to 0.565.
- **The LLM in MedChain.** A small open model, Qwen2.5-VL-7B, run locally.
- **The debate panel.** Meissa, on 200 exam questions from the MedQA set. MANTA answered first, and the panel ran only below 70% certainty. Accuracy rose from 0.585 to 0.870 with the larger MANTA. Time per question fell from 29.7 to 5.1 seconds. Computing fell to 0.27 of the original.
- **Cost units.** The report measures cost in each system’s own unit: API dollars, LLM calls or computing. For systems on paid LLMs, the dollar figures leave out MANTA’s own computers. For ClinicalAgents, the larger MANTA used 1.39 times the original computing. For TxAgent, it used 1.76 times.
- **MANTA alone.** It beat the whole system on three test sets: ChestAgentBench, REFUGE and PubMedQA. Two of those sets, REFUGE and PubMedQA, were MANTA training sources, with test items held out.
- **Starting scores.** The team’s MedRAX starting score was 0.435, against 0.63 published with an earlier GPT-4o. MedAgent-Pro started at 0.581, against 90% published, after the team replaced a step that relied on the answers. ClinicalAgents started at 0.418, against 0.51 published.
- **Cost in the table.** MedRAX ran at 0.57 of its original GPT-4o cost. MARC ran at 0.54 of its original Gemini cost.
- **Other rows.** MedAgent-Pro rose from 0.581 to 0.744 balanced accuracy with no GPT-4o calls. SPARK was a replay of past decisions: agreement with a reasoning LLM’s ratings rose from 0.72 to 0.89. ClinicalAgents rose from 0.418 to 0.510.
- **The miss.** ClinSeekAgent’s intensive-care records run far past the 4,096 tokens of text MANTA reads at once.
- **Why keep agents.** The authors say agents stay valuable “where information must first be gathered,” as in AgentClinic’s patient dialogue.
- **AgentClinic.** The score rose from 0.158 to 0.450 at 0.75 of the original LLM cost. Some setups ran on fewer than all 120 cases because the team hit its LLM spending limit.
- **Reliability of percentages.** On data from its training sources, MANTA’s percentages matched its hit rate closely. On 18 outside data sets, they matched less well.
- **Who ran the tests.** The ten systems were built by other groups. The team that built MANTA ran every test, so I grade the report as the builders’ own account.
- **Other industries.** Jack & Jill and Harness figures come from their own reports, covered in my earlier posts. The customer-service idea is mine.
- **Independence.** Decision Layer, this blog, is not affiliated with Stanford, Ghent University, the MANTA team, Jack & Jill or Harness.

## One next step

In ten medical AI systems, an LLM made every choice. A decision model took over the choices from fixed lists, and nine systems scored higher, most with less LLM work. List the choices your own LLM makes, and mark the ones with a fixed list.

My worked example shows how to hand those choices to a decision model and when to call the LLM back. Subscribe below for access.
