---
title: "A decision model matched a top LLM on spam for 96% less, by asking narrower questions"
dek: "Stop using LLMs alone for yes-or-no calls. In a public test, a decision model given five narrow questions caught spam as well as a top LLM. On toxic comments, the trick backfired."
kind: How-to
readMinutes: 8
author: Peter Schmitt
audience: For leaders whose AI agents make many small yes-or-no calls, in support, trust and safety, or operations
published: 2026-12-07
lastChecked: 2026-12-07
modelVersion: OTel-2.0-Decision-26B-A4B as the decision model, against Claude Opus 5.5 and MiMo-V2.6-Flash, as run in the test
stats:
  - value: "96%"
    label: "lower cost per call than a top LLM on spam"
  - value: "94%"
    label: "fewer false spam alarms after splitting the question"
  - value: "About 6x"
    label: "faster answers than the top LLM"
  - value: "Worse"
    label: "on toxic comments, where splitting the question backfired"
statsNote: "All numbers come from Modelplane’s public test, published Dec. 4, 2026, on 600 text messages and 600 news-site comments with human labels. On spam, the decision model scored within two messages of the top LLM. The cost saving assumes the decision model’s rented graphics card stays busy."
snapshot:
  - label: "Why it matters"
    text: "AI agents make thousands of small calls. Is this spam? Does this need a person? Many teams send every one to a large LLM."
  - label: "Where the money is"
    text: "On spam, a small decision model was as accurate as a top LLM, for far less."
  - label: "Why an LLM alone falls short"
    text: "A top LLM costs far more per call and takes longer. It gives no number for how sure it is."
  - label: "What to do"
    text: "Split a call into narrow questions when it rests on concrete signs. Keep one question when it is a judgment about the whole."
  - label: "What we haven’t checked"
    text: "It is one test, run by the company that serves the model. Better questions would score differently."
sources:
  - title: "Dennis Ramdass, Modelplane: Using Decision Models on Modelplane to Make Agent Decisions for 96% Less Than Claude Opus (Dec. 4, 2026)"
    url: https://modelplane.ai/blog/decision-models-on-modelplane
    grade: Vendor claim
  - title: "UCI Machine Learning Repository: SMS Spam Collection"
    url: https://archive.ics.uci.edu/dataset/228/sms+spam+collection
    grade: Official docs
  - title: "Hugging Face: Civil Comments dataset"
    url: https://huggingface.co/datasets/google/civil_comments
    grade: Official docs
  - title: "Khot et al.: Decomposed Prompting (ICLR 2023)"
    url: https://arxiv.org/abs/2210.02406
    grade: Independent reporting
---

AI agents make thousands of small yes-or-no calls. Is this text message spam? Does this case need a person?

When a top LLM makes those calls alone, each one costs top price. The LLM gives no number for how sure it is, so you cannot tell when it is guessing. That is an unknown risk.

Stop using LLMs alone.

However, when coupled with a decision model, an LLM agent hands those small calls to the decision model. Last week, a public test measured the decision model’s half of that job. Given five narrow questions, it caught spam as well as a top LLM, for 96% less.

A decision model is an AI that only makes choices. It gets a question and a list of options. It gives each option a percentage and never writes text. In the setup I suggest, the LLM agent still does the reading, the planning and the writing.

## The test

Modelplane is an open-source tool for running AI models. The software company Upbound maintains it. Dennis Ramdass, an engineer there, published the test on Dec. 4.

The decision model was a small open model, built to answer in a single word. It ran on one graphics card, the kind a company can rent by the hour.

It went up against Claude Opus, a top LLM from Anthropic. A large open LLM from Xiaomi ran too.

The test used two public sets with human labels. One held text messages marked spam or not. The other held news-site comments marked toxic or clean.

The test drew 600 items from each set, half of each kind. Every model answered each item twice: once with one broad question, and once with five narrow ones.

## How it worked before

The obvious way is to ask one question. Is this text message spam?

Asked that way, the decision model got 89.2% of the messages right. Its main mistake was false alarms. It flagged short, casual texts between friends as spam.

## What changed

The test asked five narrow questions instead. Each one was a plain fact about the message.

- Does it claim the reader won a prize, cash or a gift?
- Does it urge the reader to call or text a number?
- Is it selling a product, service or offer?
- Does it ask the reader to open a link?
- Is it a personal message between people who know each other?

A plain rule in code made the call. If the message is not personal and any other answer is yes, it is spam.

The decision model answered each question with a percentage for yes. Any answer at 50% or above counted as yes.

The five questions ran at the same time. So a call took about as long as one question. Ramdass wrote the questions before the first run and did not change them.

## What happened on spam

**Level with the top LLM.** The decision model got 97.7% of messages right with the five questions. Claude Opus, given the same questions, got 98%.

**Far fewer false alarms.** With one question, the decision model raised 55 false alarms. Splitting the question cut that to 3.

**Cheaper and faster.** Each call cost 96% less than Claude Opus answering the same five questions. The decision model answered in under half a second. That was about six times faster.

## What happened on toxic comments

Here the same trick backfired for the decision model. Claude Opus, given the same questions, did about as well as with one.

**One question was enough.** Asked once, the decision model got 74% of comments right. Claude Opus scored slightly higher. The decision model cost 99% less.

**Five questions made it worse.** The test split this call too, into questions about insults, threats, vulgar words, attacks on identity and hostile tone. The rule flagged a comment if any answer was yes. The decision model’s score fell to 67.5%.

**One loose question did the damage.** That question asked whether the tone was hostile or mocking. The decision model said yes to 181 of the 300 clean comments.

**The record found it.** Every answer was saved, so a simple count of each question showed the problem. On 123 of those, it was the only question that said yes. Those comments were flagged because of it alone.

## When to split a call

The two results point to one rule of thumb, which the test’s author states plainly.

Split a call into narrow questions when it rests on concrete signs, such as a prize, a phone number or a link. It helps most when the errors from one question are false alarms.

Keep one question when the call is a judgment about the whole item, like the tone of a comment. One loose answer can then sink the rule.

Either way, count what each question catches on its own before you trust the rule. Use data you did not tune the questions on.

## How it works

**What the decision model is.** It is a small open model that another developer built and shared openly.

**How it was trained.** The test describes it only as a Gemma 4 model tuned to answer with one word. No one trained anything for this test.

**How the test set it up.** Each question went to the decision model as its own request. The decision model gave a percentage for yes. Code checked whether it reached 50%.

**Who decides what happens next.** The decision model decides through its answers. A plain rule in code turns those answers into the call. The rule can be read and changed like any policy.

The test measured only the yes-or-no answers. The split below is my suggestion for putting them to work.

| Job | LLM alone | LLM coupled with a decision model |
| --- | --- | --- |
| Read and plan the work | The LLM | The LLM |
| Answer each yes-or-no question | The LLM | The decision model |
| Make the call from the answers | The LLM, in one reply | A plain rule in code |
| Say how sure it is | No number | A percentage for each answer |
| Show why a message was flagged | Only what the LLM writes | Every answer is saved |
| Write the reply | The LLM | The LLM |

## What it means for you

**Money.** Ramdass priced the decision model by the cost of renting its graphics card. On a busy queue, each call came out far cheaper than with Claude Opus.

**Speed.** An agent that waits two seconds on every small call feels slow. The decision model answered in well under a second.

**Risk.** The rule sits in code, where an auditor can read it. When the call is wrong, the saved answers show which question caused it.

**Customers.** False alarms on personal texts are the mistakes people notice. Splitting the question cut them sharply on spam. On comments, false alarms more than doubled.

### Decision models in other industries

- **Hiring.** The recruiting company Jack & Jill had a decision model make the first score on every candidate. An LLM read only the shortlist, and screening costs fell 88%. [How Jack & Jill did it](https://decision-layer-indol.vercel.app/blog/jack-and-jill-coupled-llm-decision-model/).
- **Security.** Harness had a decision model decide which software connections send data to AI. An LLM wrote explanations only where needed. [How Harness did it](https://decision-layer-indol.vercel.app/blog/harness-ai-api-inventory-decision-model/).
- **Support and claims.** A refund request or an insurance claim often rests on a few plain facts. Each fact could be one narrow question. This is my suggestion, not something the test measured.

### The hard questions

**Would a cheaper LLM do as well?** On spam, the large open LLM from Xiaomi scored close behind. At list prices it cost about the same as the decision model. The saving is against a top LLM.

**Does the rule hold when spam is rare?** The test used half spam and half not. Suppose only one message in a hundred is spam. Ramdass estimates that about half the alarms would then be false.

**Are the answers steady?** The test ran the decision model’s five questions a second time on every item. Fewer than 1% of its calls changed.

**Will this hold on my calls?** It is one test with one set of questions per task. Run it on a sample of your own traffic with known answers.

### How to make the change in your own process

1. **Find the small calls** your AI makes most often, like spam, refunds or escalations.
2. **Ask what each call rests on.** Write one plain yes-or-no question per sign.
3. **Write the rule** that combines the answers, in code, where anyone can read it.
4. **Let a decision model answer the questions.** Let the LLM keep the reading and writing.
5. **Pull past cases** with known answers, and test one question against your split.
6. **Count what each question catches alone.** Drop or rewrite any question that fires on clean cases.
7. **Track how often the calls hold up.** That record is what lets you automate with confidence.

## For your developer

Here is the pattern as code. The decision model answers narrow questions, and a plain rule makes the call. The questions paraphrase the test’s. This is my sketch, not the test’s code, so the results are expected, not measured.

```python
SPAM_CHECKS = {
    "prize":    "Does it claim the reader won a prize, cash or a gift?",
    "action":   "Does it urge the reader to call or text a number?",
    "promo":    "Is it selling a product, service or offer?",
    "link":     "Does it ask the reader to open a link?",
    "personal": "Is it a personal message between people who know each other?",
}

def is_spam(message, decide, bar=0.5):
    a = {k: decide(q, message, ["yes", "no"]).get("yes", 0) >= bar
         for k, q in SPAM_CHECKS.items()}
    spam = not a["personal"] and (a["prize"] or a["action"] or a["promo"] or a["link"])
    return spam, a          # save every answer: it shows why a message was flagged
```

My worked example runs both rules on made-up messages and counts what each question catches alone. [Subscribe for access](https://decision-layer-indol.vercel.app/subscribe/).

## The fine print

- **The source.** Everything about the test comes from Modelplane’s blog post by Dennis Ramdass, Dec. 4, 2026. Modelplane serves models and Upbound maintains it, so this is their own test. It reports both the win and the loss, and its test code is public. I did not rerun it.
- **What was measured.** The test compared the decision model with the LLMs on the same calls. It did not run an LLM agent coupled with a decision model. The author says small decision models suit the bounded calls inside an agent, not its planning. The split between them is my framing.
- **The models.** The decision model was OTel-2.0-Decision-26B-A4B, a 4-bit Gemma 4 model, on one NVIDIA L40S. The LLMs were Claude Opus 5.5 at low effort and Xiaomi MiMo-V2.6-Flash with thinking off. Opus answered the five questions in one reply.
- **The data.** The text messages come from the UCI SMS Spam Collection. The comments come from Civil Comments. Each test drew 300 items per class.
- **The spam scores.** Splitting the question fixed 56 of the decision model’s mistakes and added 5. With one question, the decision model scored 89.2% and Claude Opus 96.0%. With five, they scored 97.7% and 98.0%, or 586 and 588 of 600.
- **The ties.** On spam with five questions, Claude Opus got two more messages right out of 600. On comments with one question, it scored slightly higher. The test found both gaps within its margin of error.
- **The toxic-comment scores.** With one question, Claude Opus scored 75.3%. With five questions, Claude Opus scored 75.8% and the decision model 67.5%. The author found that dropping the loose question would lift both scores. That fix was chosen after seeing the data.
- **The comments left out.** The toxic-comment set left out comments its raters split on.
- **False alarms on comments.** With one question, the decision model flagged 73 clean comments. With five, it flagged more than 180, since the loose question alone flagged 181.
- **Cost.** The 96% saving on spam covers all five questions per call. The 99% saving on comments is for one question. The decision model’s cost is the hourly price of the rented card divided by its speed on a full queue. The LLMs’ costs are list prices. The rented card is cheaper than Claude Opus only while it stays busy, at about one call every second or two. On a quiet queue, it can cost more than it saves.
- **Speed.** Typical answer times were 0.39 seconds for the decision model with five questions and 2.24 seconds for Claude Opus.
- **The cheaper LLM.** MiMo-V2.6-Flash with five questions scored 97.0% on spam, at a cost close to the decision model’s.
- **Steadiness.** The test ran the five questions twice on all 1,200 items. Of 6,000 answers, 27 flipped. Eight calls changed. A separate setting took flips to zero in another test.
- **The percentages.** The author warns that raw percentages from the decision model may not match real odds. That matters only if you use them for more than the 50% line.
- **The idea.** Splitting a call into narrow questions goes back to research such as Decomposed Prompting, from 2022.
- **Other industries.** Jack & Jill and Harness figures come from their own reports, covered in my earlier posts.
- **Independence.** Decision Layer is not affiliated with Modelplane, Upbound, Anthropic, Xiaomi, Jack & Jill or Harness.

## One next step

On spam, five plain questions and a rule matched a top LLM for a sliver of the cost. On comments, the same trick backfired, and the saved answers showed why within one count. My worked example shows how to run that count. Subscribe below for access.
