---
title: "How a developer cut the LLM bill for expense reviews 46% with a decision model"
dek: "Stop using LLMs alone. In one developer’s test, code and a decision model made every call on expense claims. The LLM only wrote the messages, and the review got cheaper and steadier."
kind: How-to
readMinutes: 8
author: Peter Schmitt
audience: For finance and operations leaders whose teams check claims, invoices or requests against a written policy
published: 2027-01-02
lastChecked: 2027-01-02
modelVersion: NVIDIA’s Nemotron 3.5 Decision as the decision model and Anthropic’s Claude Haiku as the LLM, as published by the developer
stats:
  - value: "46%"
    label: "lower LLM bill per review than the LLM working alone"
  - value: "0"
    label: "runs that sent a good claim to a person"
  - value: "4.5x"
    label: "faster per review than the LLM working alone"
statsNote: "From one developer’s own test on made-up expense claims, each run five times. The fine print says what the test can and can’t show."
snapshot:
  - label: "Why it matters"
    text: "Most companies check expense claims, invoices or refunds against a written policy. Many now hand that policy to an LLM."
  - label: "What changed"
    text: "Code checks the rules with an exact answer. A decision model answers the judgment questions. The LLM only writes the messages."
  - label: "Why an LLM alone falls short"
    text: "It sent claims that met every rule to a person. The same claim could get a different answer on a second try."
  - label: "Why a decision model alone falls short"
    text: "It can’t write the note to the employee. And when it worked with code and the LLM, every mistake came from one of its judgment calls."
  - label: "What we haven’t checked"
    text: "Real claims from a real company. The test used claims the developer’s own code made up."
sources:
  - title: "AIPR on GitHub: the runner, the results and the method (jmorenobl, updated Jan. 2, 2027)"
    url: https://github.com/jmorenobl/aipr
    grade: Company report
  - title: "AIPR test folder: how the two expense tests were built and kept honest"
    url: https://github.com/jmorenobl/aipr/tree/main/bench
    grade: Company report
  - title: "AIPR long-claim test: results and where each setup failed (Dec. 20, 2026)"
    url: https://github.com/jmorenobl/aipr/blob/main/bench/expense-claims/RESULTS.md
    grade: Company report
  - title: "NVIDIA: Nemotron 3.5 Decision brings fast, accurate decisions to AI agents (Dec. 15, 2026)"
    url: https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/
    grade: Vendor claim
---

Stop using LLMs alone. A developer who goes by jmorenobl on GitHub showed why with a stack of travel expense claims.

Each claim listed up to 28 items, from flights to dinners. Across the stack, they came in four currencies, including dollars, pounds and euros. A reviewer has to decide whether to approve the claim, send it back, reject it or pass it to a person.

The common build hands the policy to an LLM. An LLM is a large AI model that reads and writes text. It reads the rules, works out the sums and makes the call.

That works most of the time. But the LLM sent claims that met every rule to a person. It also changed its answer on four claims from one run to the next.

You can’t tell in advance which claims it will get wrong. That is an unknown risk.

However, when coupled with a decision model, the LLM no longer makes the calls.

A decision model is an AI that picks one answer from a fixed list. It gives a percentage for each answer and writes no text. Here, it was NVIDIA’s Nemotron 3.5 Decision, an open model NVIDIA announced in a December blog post.

In the developer’s test, code and the decision model made every call. The LLM only wrote the messages at the end. The LLM bill fell 46% against the LLM working alone. The review also ran 4.5 times as fast.

The new setup was a little less accurate, and I will show you where.

## How the review works

The developer built a free tool called AIPR. It runs a written procedure one step at a time. It follows a format for written procedures designed by Zach Blumenfeld and Jim Webber of the database company Neo4j.

**The hard rules.** Some rules have one right answer, such as whether there is a receipt or the hotel is under the city’s cap. Plain code checks all 12 of these, with exact sums and exchange rates.

**The early exits.** If a hard rule fails, code rejects the claim or sends it back. A missing receipt sends it back, and a taxi over the cap rejects it. No AI makes that call.

**The judgment rules.** Other rules need a reading. Is the business purpose concrete, and are the guests at a meal named? The decision model answers each such question with a yes or a no, and a percentage.

**The bar.** The bar is the level of sureness the developer set for every answer. Code approves the claim only if every judgment rule holds, each above a bar of 75%. If any answer falls short, code passes the claim to a person.

**The words.** Only then does the LLM run. Anthropic’s Claude Haiku writes a note to the employee and a note to the approver. Code checks that each note names every rule that failed.

## What the test found

The developer made up 30 claims and fixed the right answers in advance. Each ran five times. The rival was the same small LLM, Claude Haiku, reading a written procedure and doing the sums itself.

| | The LLM alone | Code, decision model and LLM |
| --- | --- | --- |
| Runs fully correct | 95% | 90% |
| Runs that sent a good claim to a person | Five | None |
| Wrong verdicts on rules with one right answer | Two | None |
| Same answer on every run | 26 claims | All 30 |
| LLM bill per review | Full price | 46% less |

**Accuracy.** The LLM alone was right a little more often. A bigger LLM, Claude Sonnet, got every claim right. Its LLM bill was about 28 times as high as the coupled setup’s.

**The sums.** In one run, the LLM alone rejected a taxi fare in dollars as over the cap. The cap was in euros, and the converted fare was just under it. Code never made that kind of mistake.

**The misses.** Every mistake in the coupled setup was a judgment call by the decision model. In the developer’s words, “the rules a script checks were always right.”

**The dinner that slipped through.** One claim listed a dinner for three and named none of the guests. The decision model said the rule held with 77% sureness. That is just over the bar, so code wrongly approved it on every run.

Two more claims went wrong on every run. The decision model passed a group dinner though most of its guests went unnamed. It rightly sent a claim with a vague purpose to a person, but it also failed a rule the claim met.

## The decision model

**What it does.** It reads the claim and one question. It returns a percentage for yes and for no. It writes no explanation.

**How it was trained.** NVIDIA released Nemotron 3.5 Decision in December 2026. NVIDIA says teams can train it further on their own decisions.

NVIDIA’s post doesn’t say what data it was trained on. The developer ran it as NVIDIA ships it, with one setting raised so it could read long claims.

**What the developer set up.** The questions, one per judgment rule. One bar for every answer. The code that turns the answers into approve or pass to a person.

**What still uses an LLM.** Writing the two messages. It is the only step that needs words.

## What it means for you

**Money.** The LLM bill per review was 46% lower than for the small LLM alone. It was about 96% lower than for the bigger LLM that got every claim right. Neither figure counts the computer that ran the decision model.

**Risk.** Every hard-rule verdict came from code, with the figure behind it written down. The LLM alone left out the sum behind its verdict in about a sixth of its reports. With code and a decision model, the same claim got the same answer every time, right or wrong.

With the decision model, every judgment call came with a percentage, and code acted on a bar the developer set. The dinner that slipped through sat at 77%, just over that bar. That is a known risk, and the bar is yours to move. Still, two claims that broke a rule were approved on every run.

**Customers and staff.** No good claim went to a person by mistake. The LLM alone did that on 11% of its runs with good claims.

**Revenue.** Not measured.

**Decision models in other processes**

- **Finance.** Ramp used a decision model to [answer questions about company spending faster](/blog/ramp-spend-reports-decision-model/).
- **Banking.** A developer [matched bank payments to invoices](/blog/bank-matching-decision-model/) with a decision model.
- **Any policy check.** [Why a 90% sure answer needs its own test](/blog/decision-model-90-percent-sure-test-your-bar/) covers how to pick a bar.

**The hard questions**

**Is it as accurate as the LLM alone?** Not quite. The small LLM was right a little more often in this test. Every miss of the coupled setup was a judgment call, so the bar is where I would test first.

**Why not use the bigger LLM?** It was perfect here. But its LLM bill was about 28 times as high, and it still gives no number for how sure it is.

**What about the dinner that slipped through?** The bar decides it. A higher bar would have passed that claim to a person. It could also send some good claims there, and the test didn’t measure how many.

**How to make the change in your own process**

I drew these steps from how the developer built and tested the review.

1. Write down your policy as rules.
2. Split them into rules with one right answer and rules that need judgment.
3. Put the first kind in plain code.
4. Turn each judgment rule into one yes-or-no question for a decision model.
5. Pick a bar before you test, and send anything below it to a person.
6. Let the LLM write only the messages.
7. Test on claims with known answers, run each more than once, and count the answers just over your bar.

## For your developer

Here is the pattern as code. Code checks the hard rules. The decision model answers each judgment rule. Code decides. The LLM writes.

The bar is the level of sureness you pick in advance. This is my sketch, not the developer’s code. Any gain from it in your work is expected, not measured.

```python
BAR = 0.75                                  # approve only above this, for every judgment rule

def review(claim, hard_rules, judgment_rules, decide, write):
    failed = [rule.id for rule in hard_rules if not rule.check(claim)]   # code: exact answers
    if failed:
        outcome = "return" if set(failed) <= {"receipt", "pre_approval"} else "reject"
    else:
        sure = [decide(claim, rule.question)["yes"] for rule in judgment_rules]  # decision model
        failed = [r.id for r, p in zip(judgment_rules, sure) if p <= BAR]
        outcome = "approve" if not failed else "to_a_person"
    return outcome, failed, write(claim, outcome, failed)   # LLM: the two messages only
```

The developer’s code is public: [jmorenobl/aipr on GitHub](https://github.com/jmorenobl/aipr), the developer’s repo, not ours. My worked example, policy-review-bar, runs my sketch on made-up claims. It shows how moving the bar changes what goes to a person. [Subscribe for access](/subscribe/).

## The fine print

- **The source.** The AIPR code, results and method on GitHub. I read all three. It is one developer’s own test, not a company’s.
- **The models.** NVIDIA’s Nemotron 3.5 Decision was the decision model. Claude Haiku was the LLM in both setups. Claude Sonnet ran as a check.
- **The claims.** Code in the developer’s repo made them up. Each had at least 16 items.
- **The answers.** Two Claude models set the answers for the judgment rules, one without seeing the other’s. They agreed on every one. The developer doesn’t say which two.
- **The freeze.** The claims and answers were saved before any test ran.
- **The margin.** Each setup ran 150 times. At that size, the accuracy gap could be chance.
- **A shorter test.** The developer also ran short claims with a few items each. The LLM alone scored 98.7% there. Code and the decision model scored 96.7%.
- **An older decision model.** With an earlier decision model, the coupled setup scored 84% on the short claims.
- **The 46%.** It is what the developer paid for the LLM, per review. The decision model ran on the developer’s own computer, and that cost isn’t in the figure. The times were measured on that computer too. Staff time wasn’t measured.
- **Independence.** Decision Layer, this blog, is not affiliated with the developer, NVIDIA, Neo4j or Anthropic.

## One next step

Stop using LLMs alone. If your team checks claims against a policy, put the exact rules in code. Let a decision model answer the judgment questions, and let the LLM write the notes.

We show you how. My worked example shows what your bar sends to a person. [Subscribe for access](/subscribe/).
