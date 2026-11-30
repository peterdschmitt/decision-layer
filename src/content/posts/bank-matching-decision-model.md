---
title: "Bank matching test: a decision model kept the LLM’s accuracy at 30% lower cost"
dek: "Stop using LLMs alone. In one developer’s month-end test, a decision model settled the clear matches first. The LLM got only the unsure ones, and the cost fell by about 30%."
kind: Comparison
readMinutes: 8
author: Peter Schmitt
audience: For finance leaders who close the books every month
published: 2026-11-30
lastChecked: 2026-11-30
modelVersion: Strands Decider, a small open model from AWS, with Qwen 3.5 as the LLM, as run in the project’s Nov. 30 test
stats:
  - value: "32"
    label: "wrong matches a month from the LLM alone, at first"
  - value: "0"
    label: "wrong matches on three fresh months, in every setup"
  - value: "30%"
    label: "lower cost than the LLM alone, with the same accuracy"
  - value: "84 of 85"
    label: "decision model picks that were right, in the second run"
statsNote: "All four come from the project’s published test results, scored against a known answer key. The books are made up, and the tests ran on a laptop. I have not run the tests myself."
snapshot:
  - label: "Why it matters"
    text: "Every month, finance teams prove the books match the bank. A wrong match can make an unpaid invoice look paid."
  - label: "Where the money is"
    text: "The biggest cost is people’s review time. The full setup left about 30% fewer lines for a person than rules alone."
  - label: "Why AI alone hasn’t delivered it"
    text: "In the first run, the LLM alone made about 32 wrong matches a month. It called each one highly confident."
  - label: "What to do"
    text: "Let rules settle what they can prove. Give clear choices to a decision model. Send the LLM only what the decision model is unsure about."
  - label: "What we haven’t checked"
    text: "The test used made-up books, not a real company’s. I read the published results but did not run them."
sources:
  - title: "GitHub: Cascade Reconciliation, by Tamalika101 (Nov. 2026)"
    url: https://github.com/Tamalika101/cascade-recon
    grade: Company report
  - title: "Cascade Reconciliation: Benchmarks, runs of Nov. 29 and 30, 2026"
    url: https://github.com/Tamalika101/cascade-recon/blob/main/docs/benchmarks.md
    grade: Company report
  - title: "Cascade Reconciliation: Design"
    url: https://github.com/Tamalika101/cascade-recon/blob/main/docs/design.md
    grade: Company report
  - title: "GitHub: Strands Decider, AWS’s open decision model"
    url: https://github.com/strands-labs/strands-decider
    grade: Official docs
---

At the end of every month, a finance team proves its books match the bank. Each line on the bank statement has to be tied to an entry in the books.

A developer who goes by Tamalika101 on GitHub built an open-source tool to do that matching. They tested it on made-up months where every right answer was known.

In the first run, an LLM matched the lines that simple rules could not settle. It made about 32 wrong matches a month. The tool had accepted each one because the LLM called itself highly confident.

That is the unknown risk of an LLM alone. Without an answer key, nobody would have seen those mistakes. Stop using LLMs alone.

However, when coupled with a decision model, the LLM gets only the lines the decision model is unsure about.

A decision model is an AI that answers fixed questions. It gives each possible answer a percentage. Here it was Strands Decider, a small open model from AWS.

The developer then compared four setups on three fresh months. None of them made a wrong match. The full setup matched as many lines as the LLM alone, at about 30% lower cost.

## The four setups, side by side

| Setup | True matches found automatically | Lines left for a person each month | Model time each month |
| --- | --- | --- | --- |
| Rules only | 82% | 415 | None |
| Rules, then the decision model | 88% | 340 | 4 seconds |
| Rules, then the LLM | 91% | 287 | 85 seconds |
| Rules, the decision model, then the LLM | 91% | 287 | 50 seconds |

**Rules only.** Rules match what they can prove, such as a shared invoice number. They never guessed wrong. But they left the most work for a person.

**Adding the decision model.** It took about 4 seconds a month on a laptop. It cut the lines left for a person by about a fifth.

**Adding the LLM instead.** It found more matches than the decision model. It also took about 20 times as long.

**All three.** The decision model settled about 20 lines a month before the LLM saw them. The LLM’s share of the work shrank, so model time fell by about 40%.

## Who did it

The developer posts as Tamalika101 on GitHub. The project page does not give a full name. They released the tool, Cascade Reconciliation, under an open license in late November.

They ran every test on a MacBook Pro with 16 GB of memory. The decision model was Strands Decider. The LLM was Qwen 3.5, an open model from Alibaba.

## How the first run went wrong

The rules went first. They settled about four in five matches without any model.

The LLM got the leftover lines whose candidates had the same amount. Its job was to say which entry matched. It returned a choice and a confidence level, and the tool accepted only “high.”

The developer checked the LLM’s answers against the answer key. Every wrong match came from lines that no evidence could separate. One example: two look-alike payments from the same payer, a few days apart.

On those look-alike pairs, the LLM was wrong every time. Any pick there was a guess.

## What changed, step by step

**1. Coin tosses go to a person.** If the evidence cannot separate two candidates, no model is asked. Any pick would be a guess.

**2. Each option shows its evidence.** For example, the bank text “ULN” is “Uline” with the vowels dropped. Small models weigh evidence they are given far better than they find it.

**3. The decision model goes before the LLM.** It sees the same question: which of these entries is this bank line? It gives a percentage for each option, plus “none of these.”

**4. The developer checked the percentages.** In the second run, they compared every pick the decision model made with the answer key. It got 84 of 85 right. The one wrong pick was below 60%.

**5. They set a bar.** A bar is a level of certainty that triggers an action. At 70% or more, the decision model’s pick stands. Below that, the line goes to the LLM.

**6. They tested the bar on new months.** They chose 70% using the second run’s months. The third run used three months the settings had never seen.

## What happened

**No wrong matches, in any setup.** That held on all three new months.

**Less work for people.** Against rules alone, the full setup found 91% of true matches automatically. The lines left for a person fell by about 30%.

**Hours back.** At two minutes a line, that is about 4 hours of review a month, by the developer’s count. That is about 50 hours a year, by mine.

**Lower cost than the LLM alone.** The full setup matched as many lines as the LLM alone. Its estimated model cost was about 30% lower.

**The honest part.** The decision model did not stop the wrong matches. Sending coin tosses to a person did that. The decision model made the work faster and cheaper, and its percentages held up when checked.

## How it works

**What the decision model is.** Strands Decider reads text but cannot write it. It picks one of the options it is given and puts a percentage on each.

**How it is trained.** AWS built it on Google’s open Gemma and Alibaba’s open Qwen models. AWS publishes its training recipes and a card describing its training data.

**What AWS claims.** AWS says the model’s high percentages hold up on tasks it has never seen. That is AWS’s test, not this project’s.

**How this developer set it up.** Models never do arithmetic. They only see lines whose candidates already agree on amount. Their one job is to say which entry it is.

**What the LLM does.** It gets the same question plus instructions. It returns a choice, a confidence level and a short reason.

**What the person does.** Each leftover line arrives with its best candidates and the reasons for each. The reviewer confirms or rejects instead of searching.

| Job | Before | After |
| --- | --- | --- |
| Matches the rules can prove | Rules | Rules |
| Look-alikes no evidence can separate | The LLM guessed | A person |
| Clear choices among same-amount entries | The LLM | The decision model, at 70% or more |
| Choices the decision model is unsure about | The LLM | The LLM |
| Everything left | A person | A person, with candidates attached |

## What it means for you

**Money.** Model costs were tiny in every setup. The real cost is people’s time. The full setup cut the lines left for review by about 30%.

**Customers.** A wrong match can make an unpaid invoice look paid. A customer may then get no reminder until the gap grows.

**Revenue.** Matching does not earn revenue. It proves the cash that revenue brought in actually arrived.

**Risk.** Every match records which step made it, the percentage and the reason. An auditor can trace each one.

### Decision models in other industries

- **Security.** Harness had a decision model decide which software connections send data to AI. An LLM wrote explanations only where needed. [How Harness did it](https://decision-layer-indol.vercel.app/blog/harness-ai-api-inventory-decision-model/).
- **Hiring.** The recruiting company Jack & Jill had a decision model score every candidate. An LLM read only the shortlist, and screening costs fell 88%. [How Jack & Jill did it](https://decision-layer-indol.vercel.app/blog/jack-and-jill-coupled-llm-decision-model/).
- **Workplace search.** Glean tested a decision model on which specialist agent should take each request. In its offline test, wrong handoffs fell by about two thirds, by my count from [Glean’s published table](https://www.glean.com/blog/jev-zero-shot-classifier).

### The hard questions

**Are these real books?** No. The months were made up by a program the developer wrote. It has not yet been checked against real books.

**Did the decision model stop the wrong matches?** No. Sending coin tosses to a person did. The decision model cut time and cost.

**Why keep the LLM?** With rules, the decision model alone found 88% of true matches. Adding the LLM found more, so it still earns its place on the harder lines.

**Is 70% the right bar for my books?** Not necessarily. The developer chose it on one set of months and confirmed it on another. Yours needs the same test.

**Does my data leave the building?** Not in this setup. Both models ran on a laptop.

**Who should own this?** I would give the bar to the controller. They sign off on the reconciliation.

### How to make the change in your own close

1. **Find the step** where people or an LLM match bank lines to the books.
2. **Build an answer key** from a few months you have already reconciled.
3. **Let rules settle** everything they can prove.
4. **Send coin tosses to a person.** If the evidence cannot separate two entries, no model should pick.
5. **Give the clear choices to a decision model,** with “none of these” as an option.
6. **Set the bar** on one batch of months. Check it on a fresh batch.
7. **Send the LLM only what is left,** and count wrong matches every month.

## For your developer

Here is the pattern as code. Rules and coin tosses come first. The decision model picks when it is sure. The LLM gets only what is left. This is my sketch, not the developer’s code. I haven’t run it on real books, so the results are expected, not measured.

```python
QUESTION = "Which ledger entry is this bank line?"

def match_line(line, options, decide, llm_pick, separable, bar=0.70):
    if not separable(options):                    # coin toss: no model guesses
        return None, "person"
    try:
        p = decide(QUESTION, line, options + ["none of these"])
        best = max(p, key=p.get)
        if best != "none of these" and p[best] >= bar:
            return best, "decision model"
    except Exception:
        pass                                      # decision model failed: ask the LLM
    try:
        pick, confidence = llm_pick(QUESTION, line, options)
        if pick and confidence == "high":
            return pick, "LLM"
    except Exception:
        pass
    return None, "person"                         # everything else is reviewed
```

The project’s own code is public, under an open license, on [GitHub](https://github.com/Tamalika101/cascade-recon). My worked example adds the bar check against an answer key. [Subscribe for access](https://decision-layer-indol.vercel.app/subscribe/).

## The fine print

- **The source.** Everything about the test comes from the project’s published results and design notes on GitHub. The second run is dated Nov. 29, 2026, and the third Nov. 30.
- **The data.** Each test month had 1,000 events, drawn from 20 kinds of real-world mess.
- **The first run.** Rules plus the LLM got 96.4% of their automatic matches right. That is about 32 wrong a month.
- **The look-alikes.** The LLM was wrong on 60 of 60 look-alike pairs from one payer. The program that made the data happened to put the closest date on the wrong entry.
- **The second run.** It used a 90% bar. The full setup made one wrong match in three months. At that bar, the decision model accepted only 12 picks, all right.
- **Coin tosses.** In the second run, about 121 questions a month never reached a model. They went to a person.
- **The 30%.** The estimated cost fell from $0.0014 to $0.0010 for every 1,000 lines. The prices are what hosted versions of these models would cost. Both ran free on the laptop.
- **The 40%.** Model time fell from 85 seconds a month to 50. Laptop times are for comparison only.
- **The 30% fewer lines.** The lines left for a person fell from 415 to 287 a month. The LLM alone did the same.
- **The 50 hours.** That is my arithmetic: 128 lines a month, two minutes each, for 12 months.
- **Not done yet.** The developer has not run the larger 10,000-event months.
- **Models.** Strands Decider at its smallest size, and Qwen 3.5 at its 9-billion size, both through Ollama.
- **Independence.** Decision Layer is not affiliated with the developer, AWS, Alibaba, Glean, Harness or Jack & Jill.

## One next step

The LLM alone made about 32 wrong matches a month, and only the answer key showed it. My worked example runs the same bar check on your own matched months. Subscribe below for access.
