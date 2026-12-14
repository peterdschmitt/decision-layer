---
title: "Gong’s decision model found the right sales calls 91% of the time, beating its LLM"
dek: "Stop using LLMs alone. Gong built a decision model to answer the small questions about every sales call and pick what its LLM reads. Its LLM alone found the right calls 79% of the time."
kind: Comparison
readMinutes: 8
author: Peter Schmitt
audience: For leaders whose teams run AI over recorded calls, emails or documents
published: 2026-12-14
lastChecked: 2026-12-14
modelVersion: GongCue, Gong’s own decision model built on an open Qwen model, compared with the hosted LLM Gong uses today, as reported by Guy Netser Eyal of Gong
stats:
  - value: "91%"
    label: "right on finding calls that answer a question"
  - value: "79%"
    label: "the same task, done by Gong’s current LLM"
  - value: "4 of 8"
    label: "tasks where Gong says its decision model clearly won"
  - value: "0.13 sec"
    label: "per extra question, once the decision model reads a call"
statsNote: "All numbers come from Gong’s own test, published Dec. 4, 2026. Other AI models, not people, made the answer key. Gong has not yet put the decision model into production."
snapshot:
  - label: "Why it matters"
    text: "Many AI features ask small questions about every call or email. An LLM answers each one slowly, with no number for how sure it is."
  - label: "What changed"
    text: "A decision model answers the small questions with a percentage. It also picks which calls and lines the LLM reads before it writes."
  - label: "Why an LLM alone falls short"
    text: "An LLM’s yes or no carries no number. Every answer carries an unknown risk."
  - label: "What to do"
    text: "Move the small questions to a decision model. Set a bar for each feature. Let the LLM write from what clears it."
  - label: "What we haven’t checked"
    text: "The answer key came from AI models. The decision model is not yet live. The effect on the LLM’s summaries was not measured."
sources:
  - title: "Guy Netser Eyal, Gong: GongCue, a small model that makes fast, reliable decisions about sales conversations (Dec. 4, 2026)"
    url: https://www.gong.io/blog/gongcue-fast-decision-model-sales-conversations
    grade: Company report
---

Gong records sales calls for its customers. Then its software asks questions about each one.

Did the customer mention a competitor? Where did the rep handle a price objection? Is a sign-off step still ahead?

Today an LLM answers each of those questions as a separate job. It reads the whole call again every time. Its yes or no comes with no number for how sure it is. Asked for one, Gong says, it writes a number nobody measured.

Stop using LLMs alone. An LLM that answers without a number leaves every answer with an unknown risk. It also rereads the call for every question.

However, when coupled with a decision model, the LLM stops answering the small questions. The decision model answers each one with a percentage. The decision model decides what the LLM sees, and the LLM still does the writing.

Guy Netser Eyal, of Gong’s AI research team, published the test on Dec. 4.

Gong calls its decision model GongCue. On real questions, Gong’s LLM found the right calls 79% of the time. GongCue found them 91% of the time.

## How it worked

A decision model is an AI that only makes choices. It reads a text and a question. It returns a percentage for each possible answer. It decides what happens next.

**The decision model’s job.** Gong built its own, called GongCue. It reads a call once and then answers every question about it. For a question about a moment, it also marks the lines where that moment happens.

**The LLM’s job.** The LLM still writes summaries, answers and plans. In Gong’s design, it works from what GongCue picks.

Take a summary of customer pain points. GongCue first finds the calls that mention one. The LLM then gets only those calls and those lines.

**The bar.** A bar is the percentage a decision model must reach before its answer stands. Each feature can set its own.

A strict bar suits features where a false alarm is costly. A loose bar suits features where a miss is costly.

**What Gong claims about the percentages.** Gong says the percentages are honest. When GongCue says it is 80% sure, it is right about that often. An LLM’s plain yes or no gives no such number.

## How Gong tested it

Three LLMs wrote the answers GongCue learned from. Different, stronger AI models wrote the test answers. No person checked the test answers.

Part of the test used real questions from Gong’s product. That part held 702 questions. For each one, Gong also had the answer its current LLM gave.

So the comparison is direct. The same questions went to the LLM and to the decision model.

## What the test showed

**Finding the calls that answer a question.** A user asks something like “What approval step does the customer say is still ahead?” The LLM picked the right calls 79% of the time. GongCue did it 91% of the time.

**Choosing the right tool for Gong’s AI assistant.** The LLM was right 88% of the time. GongCue was right 97% of the time.

**Spotting whether a moment happens in a call.** The LLM was right 69% of the time. GongCue was right 79% of the time.

**Ranking search results.** GongCue’s top search results held about a third more good matches than Gong’s current search.

On the other four tasks, the test could not tell the two apart. They were flagging risks, scoring calls, tagging emails and preparing for meetings.

**Tagging calls across customers.** Gong also scored tags on real calls from more than a thousand companies. GongCue clearly beat the tag tools in use today.

## Where it fell short

**Rare behavior.** When a behavior is rare, GongCue still puts the real cases near the top of its list. But most of the calls it flags are false alarms.

**Rating scales.** On questions that ask for a score, it was right only about two thirds of the time. The AI models that wrote its training answers did little better.

**Today’s system still wins one more task.** It is slightly better at choosing a search method.

**A thinking LLM tagged better in one comparison.** A leading LLM with its slower “thinking” mode on beat GongCue at tagging on a separate test set. But each answer took about three seconds.

**Very long calls go back to the LLM.** GongCue reads up to a fixed length. Longer calls go to an LLM.

## Under the hood

**What GongCue is.** GongCue starts from Qwen, an open model from Alibaba, with 9 billion parameters. Gong left that model as it was. It trained a small add-on, about half a percent of the model’s size.

**How it was trained.** Gong collected the questions its products already ask. It wrote variations of each, for about 210,000 examples. Three large LLMs answered them, and GongCue learned to match their votes.

**Disagreement counts.** Sometimes the three LLMs split two to one. GongCue learned to treat those cases as unclear. That is how its percentages carry doubt.

**Cost of a new task.** Gong trained on four small graphics chips. Adding a new kind of question takes less than a week.

| Job | LLM alone | LLM coupled with a decision model |
| --- | --- | --- |
| Answer the small questions about each call | The LLM, one call at a time | The decision model, with a percentage |
| Decide which calls and lines matter | The LLM | The decision model, against each feature’s bar |
| Write the summary or the answer | The LLM | The LLM, from the chosen lines |
| Handle very long calls | The LLM | The LLM |

## What it means for you

**Money.** GongCue runs on Gong’s own chips. Gong estimates the cost at a small fraction of what its LLM charges. Once it is live, an LLM vendor’s price rise would not touch the small questions. The LLM still writes and still handles long calls.

**Customers.** A sales manager who asks a question would get the right calls more often. GongCue also marks the lines, so the manager can jump to the moment.

**Revenue.** In my view, cheaper answers let a product ask more questions of every call. Gong says each extra question adds little cost. It did not measure revenue.

**Risk.** With an LLM alone, a yes carries an unknown risk. With the coupling, each answer has a percentage. Each feature can decide how sure it needs to be.

### Decision models in other industries

- **Hiring.** The recruiting company Jack & Jill had a decision model make the first score on every candidate. An LLM read only the shortlist, and screening costs fell 88%. [How Jack & Jill did it](/blog/jack-and-jill-coupled-llm-decision-model/).
- **Security.** Harness had a decision model decide which software connections send data to AI. An LLM wrote explanations only where needed. [How Harness did it](/blog/harness-ai-api-inventory-decision-model/).
- **Customer service.** A decision model could flag the recorded calls where a customer threatens to cancel. An LLM could then summarize only those. This is my suggestion, not something Gong tested.

### The hard questions

**Can I trust an answer key written by AI?** Only partly. Gong used models that GongCue never learned from. But two of the three graders were runs of one OpenAI model.

**Is it live?** Not yet. Gong says it is moving GongCue into production.

**Do I need to train my own?** Not always. Gong trained its own on the questions its products already ask.

An off-the-shelf decision model of the same size did worse on Gong’s questions. Its accuracy was about 11 points lower on average.

**Why not rent a decision model from a vendor?** Gong compared two. TypeSafe’s Jev tagged calls better, on a slightly different test. But it rereads the whole call for every question, and Gong says it costs more.

### How to make the change in your own process

1. **List the small questions** your AI features ask about each call, email or document.
2. **Gather past answers** you trust, with the question and the source.
3. **Try a decision model** on those questions, alone, with a percentage for each answer.
4. **Set a bar for each feature.** Strict where a false alarm costs money, loose where a miss does.
5. **Let the LLM write** only from the items and lines that clear the bar.
6. **Send rare and long cases to the LLM** until the decision model has enough examples.

## For your developer

Here is the pattern as code. The decision model reads each call once. It answers the question with a percentage and the lines that support it. Calls that clear the feature’s bar go to the LLM, which writes from those lines only. This is my sketch, not Gong’s code, so the results are expected, not measured.

```python
def answer_from_calls(calls, question, decide, write, bar=0.70, top=20):
    picked = []
    for call in calls:
        chance, lines = decide(call["text"], question)   # the decision model: a percentage and supporting lines
        if chance >= bar:
            picked.append((chance, call["id"], lines))
    picked.sort(reverse=True)
    if not picked:
        return "No call clears the bar for this question."  # the LLM is not asked
    excerpts = {call_id: lines for _, call_id, lines in picked[:top]}
    return write(question, excerpts)                      # the LLM writes from those lines only

BARS = {"competitor_alert": 0.90, "pain_point_summary": 0.60}  # strict where a false alarm costs more
```

My worked example runs this on made-up call notes, with a different bar for each feature. It shows what the LLM receives and what it never sees. [Subscribe for access](/subscribe/).

## The fine print

- **The source.** Everything comes from Gong’s blog post by Guy Netser Eyal of Gong NLP & AI Research, published Dec. 4, 2026. It cites an internal report dated Oct. 22. I read the full post.
- **Status.** It is a company test. Gong says it is moving GongCue into production. It is not yet live.
- **The models.** GongCue is built on Qwen3.5-9B, an open model, with a small trained add-on and three output parts. The comparison is with “the hosted LLM Gong uses today,” which Gong does not name.
- **Training.** The add-on is about 0.5% of the model’s size. Training ran on four NVIDIA A10G chips. A new task takes Gong under a week.
- **The answer key.** Claude Opus 5.5 and two runs of OpenAI’s GPT-6.1 Sol relabeled 2,616 test examples by majority vote. No person checked them.
- **Real questions.** Of those test examples, 702 were real production questions with the answer the current LLM gave.
- **Finding calls.** On 248 examples, accuracy rose from 79% to 91%. Gong gives a likely gain of 5.6 to 17.7 points.
- **Choosing a tool.** On 101 examples, accuracy rose from 88% to 97%.
- **Spotting a moment.** On 150 examples, accuracy rose from 69% to 79%.
- **Search.** On 16 queries, relevant results in the top 10 rose from 6.4 to 8.5. The search team’s own test used labels from GPT-5. Gong counts it as a clear win but shows no margin of error for it. The search test was separate from the 702 questions.
- **Smaller results.** Risks and objections went from 82% to 90% on 39 examples. Call scores went from 54% to 59% on 117. Email tags went from 91% to 96% on 23. Meeting prep tied at 81% on 21. Gong calls these too small to be sure.
- **Tagging.** On 1,783 production pairs of call and tag, from 1,073 companies, GongCue scored 0.890 and today’s tag tools 0.769, on a scale where 1 is perfect.
- **Speed.** With 41 questions about one call, each question took 128 milliseconds after the call was read. Reading the call again for each question took 1,373 milliseconds per question. Both ran on one graphics chip.
- **The thinking LLM.** On a separate comparison set, a leading LLM with thinking on tagged at 0.876 and beat GongCue. It took about three seconds per answer.
- **Hosted decision models.** Jev tagged at 0.827 against GongCue’s 0.753 to 0.781 on a slightly different set. Microsoft’s Decision-1 preview was less accurate on held-out calls.
- **Percentages.** Gong reports GongCue’s percentages were off by 0.036 on average. A leading LLM without thinking was off by 0.141.
- **Same-size open model.** An open decision model of GongCue’s size, d3-flash 9B, trailed GongCue by 11.3 points on average.
- **Open models.** Two open decision models three times GongCue’s size averaged 83.5 and 82.1 points across eight task types. GongCue averaged 85.6.
- **Unseen tasks.** On choosing an agent’s next action, a task it never trained on, GongCue was right 84% of the time.
- **Rare behavior.** For behaviors in 1% to 9% of calls, its scores ranged from 0.46 to 0.67.
- **Rating scales.** It was right 60% to 74% of the time. The labeling LLMs agreed with stronger judges 63% to 78% of the time.
- **Search method.** The current setup scored 85.3% and GongCue 84.3%.
- **Length.** GongCue trained on roughly the first 45 minutes of each call. Calls much longer than that go to an LLM.
- **Cost.** Gong estimates its cost per unit of text at more than ten times below its LLM’s input price. That is Gong’s estimate, not an invoice.
- **What is not measured.** Gong did not report whether the LLM’s summaries got better once GongCue chose its input.
- **Other industries.** Jack & Jill and Harness figures come from their own reports, covered in my earlier posts.
- **Independence.** Decision Layer, this blog, is not affiliated with Gong, Alibaba, OpenAI, Anthropic, TypeSafe, Microsoft, Jack & Jill or Harness.

## One next step

Gong tested moving the small questions about each sales call to a decision model. On Gong’s tests, it clearly beat today’s setup on four tasks. Each answer took about an eighth of a second. In Gong’s design, the LLM keeps the writing, from the lines the decision model picks.

My worked example shows how to set a bar for each feature and pass only those lines to an LLM. Subscribe below for access.
