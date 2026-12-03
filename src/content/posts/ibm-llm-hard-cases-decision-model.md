---
title: "Letting an LLM settle a decision model’s hard cases backfired in most of IBM’s tests"
dek: "Stop using LLMs alone. But when you couple an LLM with a decision model, which cases it gets matters. In IBM’s tests, sending the LLM only the near-even cases never hurt."
kind: Reality check
readMinutes: 7
author: Peter Schmitt
audience: For leaders who pay an LLM to handle the cases their AI is unsure about
published: 2026-12-03
lastChecked: 2026-12-03
modelVersion: open decision models elephant-1 from Base Labs and pplx-decider from Perplexity, with nine LLM setups including OpenAI’s GPT-4.1 and Google’s Gemini 2.5 Flash, as run in IBM’s study
stats:
  - value: "17 of 26"
    label: "IBM tests where the LLM’s final answer raised errors"
  - value: "11 of 26"
    label: "tests improved by sending only coin flips, none worse"
  - value: "25%"
    label: "of hard cases where the filed record and text disagreed"
statsNote: "All numbers come from IBM’s study, posted Dec. 1, 2026, scored against records people filed."
snapshot:
  - label: "Why it matters"
    text: "Many AI systems hand a decision model’s unsure cases to an LLM and take its answer. In IBM’s tests, that often made answers worse."
  - label: "Where the money is"
    text: "The LLMs cost many times as much as the decision model. Paying for cases they decide worse is waste."
  - label: "Why AI alone hasn’t delivered it"
    text: "An LLM alone carries unknown risk. In IBM’s tests, the best decision model made fewer errors than every open LLM."
  - label: "What to do"
    text: "Send the LLM only the cases it decides better on your own past cases. Start with the coin flips."
  - label: "What we haven’t checked"
    text: "IBM used public data, not live systems. It did not test Jev, the TypeSafe decision model from my earlier posts."
sources:
  - title: "Hassanzadeh, Vu and Subramanian (IBM): Do Semantic Query Engines Need LLMs? An Experimental Study of Decision Models, arXiv 2612.00949 (Dec. 1, 2026)"
    url: https://arxiv.org/abs/2612.00949
    grade: Independent reporting
  - title: "Hassanzadeh, Vu and Subramanian (IBM): DecideSQL technical report, arXiv 2612.00962 (Dec. 1, 2026)"
    url: https://arxiv.org/abs/2612.00962
    grade: Independent reporting
  - title: "Narkhede: Confident, Not Calibrated: Auditing System-One Decision Models and LLMs for Automated Triage, arXiv 2612.00235 (Nov. 30, 2026)"
    url: https://arxiv.org/abs/2612.00235
    grade: Independent reporting
  - title: "Trustle engineering blog: Testing Jev on Least-Privilege Access Decisions, by Adam Guymon (Oct. 30, 2026)"
    url: https://www.trustle.com/post/jev-least-privilege
    grade: Company report
  - title: "Kiseki Labs blog: LLM Classification Cost vs Accuracy, We Tested TypeSafe AI’s Jev (Sept. 27, 2026)"
    url: https://kisekilabs.com/blog/llm-classification-cost-typesafe-jev/
    grade: Company report
---

Stop using LLMs alone. An LLM alone carries unknown risk. The better method couples an LLM with a decision model.

A decision model is an AI that answers fixed questions. It gives each possible answer a percentage. A common way to couple the two is simple. The decision model answers first, and the hard cases, the ones it is unsure about, go to the LLM for the final word.

IBM researchers just tested that setup. It made answers worse in 17 of 26 tests.

Here is the kind of case they used. Drivers in the United States file safety complaints about their cars with the government. In some, the form has the box for “fire” ticked, but the driver’s own account mentions only smoke.

Was there a fire? The form says yes. The words say maybe not. Handing a case like this to an LLM does not settle it.

However, when coupled with a decision model, the LLM should get only the cases it decides better than the decision model.

In IBM’s tests, one simple rule never made things worse. Send the LLM only the true coin flips, where the decision model’s percentage sits near the middle.

## Four ways to handle the hard cases

IBM compared these setups on the same questions, scored against the records people filed.

| What happens to the hard cases | Result |
| --- | --- |
| The decision model decides alone | The starting point |
| The LLM has the final word on the unsure cases that most affect the result | Worse in most tests |
| The LLM decides only the coin flips, and its answer is final | Better in some tests, worse in none |
| The LLM’s answer counts as one more piece of evidence | Better in some tests, rarely worse |

IBM ran 26 tests. Each paired one LLM, asked in one way, with one kind of data. IBM counts a change only when it is too big to be chance.

## Who did it

Three IBM researchers wrote the study: Oktie Hassanzadeh, Long Vu and Dharmashankar Subramanian. They posted it on Dec. 1. They published their code and data so anyone can rerun it.

IBM does not sell the decision models it tested. They are open models from Base Labs and Perplexity. The LLMs included GPT-4.1 from OpenAI and Gemini Flash from Google.

## What they tested

The data came from three places. There were US car-safety complaints, critics’ movie reviews and Amazon product reviews.

Each question had a yes or no answer. Does this complaint describe a fire? Is this review positive? IBM gave the decision models and the LLMs the same 200 examples with known answers for each question.

The decision model went first. Then IBM sent its hard cases to the LLM in different ways and counted the errors.

## Why the hard cases are hard

IBM mainly used two answer keys. One was the record a person filed: the complaint form, the critic’s verdict or the reviewer’s stars. The other was a careful reading of the text itself, done by a panel of LLMs.

On the hard cases, the two keys disagreed a quarter of the time. A critic marks a review as positive, but the quoted line only retells the plot. A form says the car was not towed, but the driver says it was.

On cases like these, there is no single right answer. Handing them to an LLM swaps one reading for another.

## What happened

**The decision model was strong on its own.** With a few hundred examples per question, it made fewer errors than every open LLM IBM tried. No hosted LLM beat it by more than chance.

**Final answers from the LLM made things worse.** When the LLM had the final word on the unsure cases that mattered most to the answer, errors rose in 17 of 26 tests. Scored against the text instead, errors rose in 19 tests.

**One LLM helped as the final word.** In that setup, GPT-4.1 was the only LLM that cut errors by more than chance. Its best result was on the car complaints, scored against the text.

**Coin flips only was safe.** IBM counted a case as a coin flip when the decision model was close to an even split. Sending only those cases never made things worse. It helped in 11 of 26 tests.

**Evidence, not a verdict.** IBM also mixed the LLM’s answer with the decision model’s percentage. It helped in about a third of the tests. It was clearly worse in no more than 2.

**People cut errors most, at a price.** IBM also priced paying people to answer some of the hard cases. With a large enough budget, that cut errors more than any use of the LLM. IBM assumed the people were always right.

## How it works

**What the decision model does.** It reads the text and puts a percentage on each answer. It cannot invent an answer. So its percentage decides what happens next.

**How the percentages were tuned.** IBM used the examples with known answers to adjust each decision model’s percentages. After that, an answer given 90% was right about that often.

**What the LLM does.** It gets some of the cases the decision model is unsure about. IBM tried two ways to use its answer. Either it replaces the decision model’s answer, or it becomes one more input.

## What it means for you

**Money.** Every case sent to an LLM costs more and takes longer. By IBM’s count, the LLMs closest to the decision model in accuracy cost at least 19 times as much. Paying for cases the LLM decides worse is waste.

**Risk.** In IBM’s example, a query asks for cars with crash complaints but no fire complaints. One wrong fire answer can drop a car from that list. A setup that adds errors on the hardest cases adds risk exactly where it hurts.

### When handing over helped, and when it hurt

- **Security.** Trustle tested a decision model that picks cloud access roles. The LLM alone was more accurate than the decision model alone, so handing it the unsure cases helped. The pair matched the LLM at about half the cost, in [Trustle’s test](https://www.trustle.com/post/jev-least-privilege).
- **News.** At Anansi News, a Ghanaian news site, the decision model was unsure about some stories. On those, the LLM was right far less often than the decision model. Handing them over would have hurt, in [a test by Kiseki Labs](https://kisekilabs.com/blog/llm-classification-cost-typesafe-jev/), which owns Anansi News.
- **Support requests.** An independent researcher tested sorting requests by topic, with the decision model first. Handing the unsure ones to the LLM saved computing time only where the decision model was already good at the task, in [Nikhilesh Narkhede’s study](https://arxiv.org/abs/2612.00235).

The pattern is simple. Handing over helps when the LLM is the stronger judge on those cases. It hurts when it is not.

### The hard questions

**Does this apply to Jev?** IBM did not test Jev, the decision model from TypeSafe in my earlier posts. The pattern may hold, but no one has measured it the same way.

**Which answer key should I trust?** Decide before you test. Score against your records or against the text, not a mix. IBM found that mixing the two made the LLM look better than it was.

**So why couple them at all?** Because on some cases the LLM is the stronger judge. At Trustle it was, and the pair kept the LLM’s accuracy at about half its cost. The point is to give the LLM only those cases.

**Should I pay people instead?** Price both. In IBM’s tests, people answering a small batch of the hard cases cut errors more than the best LLM setup. But that batch cost far more than the LLM did.

**Who should own this?** I would give the choice of answer key to whoever owns the decision today. They know whether the record or the text is the truth.

### How to make the change in your own process

1. **Pick your answer key first:** the record or the text.
2. **Collect a few hundred past cases** with the right answer.
3. **Run the decision model on all of them,** and the LLM on the unsure ones.
4. **Compare them band by band,** for example the coin flips.
5. **Send the LLM only the bands where it wins** on your cases.
6. **Or treat the LLM’s answer as one more input,** not the final word.
7. **Price people answering the hard cases** against the LLM before you choose.

## For your developer

Here is the check as code. It finds the bands where the LLM beats the decision model on past cases with known answers. Only those bands go to the LLM. This is my sketch, not IBM’s code. I haven’t run it on real data, so the results are expected, not measured.

```python
def bands_where_llm_wins(cases, edges=(0.1, 0.3, 0.5, 0.7, 0.9), min_cases=30):
    # each case: p = decision model's percentage for "yes", llm = LLM's answer, truth = right answer
    bounds, wins = list(edges), []                       # unsure bands only
    for lo, hi in zip(bounds, bounds[1:]):
        band = [c for c in cases if lo <= c["p"] < hi]
        if len(band) < min_cases:
            continue                                      # too few cases to judge
        dm_right = sum((c["p"] >= 0.5) == c["truth"] for c in band)
        llm_right = sum(c["llm"] == c["truth"] for c in band)
        if llm_right > dm_right:
            wins.append((lo, hi))
    return wins

def decide(p, ask_llm, wins):
    if any(lo <= p < hi for lo, hi in wins):
        return ask_llm(), "LLM"                           # the LLM is stronger here
    return p >= 0.5, "decision model"
```

My worked example adds a test for whether a win is too big to be chance, and compares all four setups. [Subscribe for access](https://decision-layer-indol.vercel.app/subscribe/).

## The fine print

- **The source.** Everything about IBM’s test comes from its paper, posted on arXiv on Dec. 1, 2026, and its technical report. The paper is under review. I have not rerun it.
- **Public data, not live systems.** IBM used public complaints and reviews. Every question had a yes or no answer.
- **The 26 tests.** IBM ran nine LLM setups on three kinds of data. One pairing was not run, which leaves 26.
- **The 17 of 26.** Here the LLM got up to 400 decisions per query, chosen for their effect on the answer. Sending every unsure case in IBM’s usual band was less accurate overall than the decision model alone, though IBM does not say by more than chance.
- **Too big to be chance.** IBM counts a change when its 95% interval, from resampling, leaves out zero.
- **GPT-4.1.** This applies to the setup where the LLM’s answer is final. The paper says its best cut was 27% on the car complaints against the text. A table in the paper shows a 32% cut for another version of the same LLM.
- **The two answer keys.** The text reading was built by LLMs from OpenAI, Google and Anthropic, not by people. On the hard cases, the record and the text disagreed 25% of the time. The paper’s 35% figure also counts the LLMs’ own majority.
- **Coin flips.** IBM’s coin-flip band covers cases where the decision model puts “yes” between 30% and 70%. The result held against the records, the text, and a third key, the LLMs’ own majority answer. On movie reviews, that band held only 10% of decisions.
- **Evidence, not a verdict.** That setup was better in 7 to 9 combinations, depending on the answer key.
- **Movie reviews.** IBM notes that part of the decision model’s edge on movies came from agreeing with critics where the quoted text did not support the verdict.
- **Cost.** pplx-decider has no paid service. IBM priced it at another decision model’s rate. On that basis, the LLMs closest in accuracy cost 19 to 91 times as much. IBM assumed a price for each example answered by people. Below a small budget per question, the coin-flip band was the safe LLM option.
- **People answering hard cases.** IBM assumed the people always matched the answer key, so this is a best case. It did not say whether the gap is too big to be chance.
- **Mixed answer keys.** With examples from the records but scoring against the text, handing over looked better in 11 tests. It looked worse in only 8.
- **Decision model alone.** With 200 examples per question, the best decision model made 5.5% to 10% fewer errors than the best open LLM.
- **Ticket sorting.** A separate study by Nikhilesh Narkhede, an independent researcher, sent a decision model’s unsure cases to an LLM. That saved 11% to 49% of the LLM’s computing time, but only where the decision model was already good at the task.
- **Trustle.** Results are averaged over three runs of 66 requests. The decision model alone got 91.4% of roles right. The LLM alone got 98.0%, and the pair got 98.5%. Trustle wrote the 66 test requests and their answers. By my math from Trustle’s prices, the pair’s model cost was 53% lower than the LLM alone.
- **Anansi News.** On 83 stories where the decision model was below 70% sure, the LLM matched the answer key 37% of the time. The decision model matched it 69% of the time. The answer key was an LLM, Claude Opus 5, not people.
- **Models.** IBM tested elephant-1 from Base Labs, and pplx-decider and pplx-decider-flash from Perplexity. The LLMs were gpt-oss-120b, Llama 4 Maverick, Mistral Large 3, Llama 3.1 405B, GPT-4.1 and Gemini 2.5 Flash.
- **Independence.** Decision Layer is not affiliated with IBM, Base Labs, Perplexity, OpenAI, Google, TypeSafe, Trustle, Kiseki Labs, Anansi News, Meta, Mistral or Anthropic.

## One next step

IBM’s test shows that coupling an LLM with a decision model works only when the LLM gets the right cases. My worked example runs the band-by-band check on your own past decisions. Subscribe below for access.
