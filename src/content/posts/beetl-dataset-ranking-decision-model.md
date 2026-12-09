---
title: "A decision model cut an AI agent’s searches 28%, with the same answers"
dek: "Stop using LLMs alone to pick what an AI agent reads. In a Beetl test, a decision model ranked the agent’s data first. The agent searched less and answered just as well."
kind: Worked example
readMinutes: 8
author: Peter Schmitt
audience: For leaders whose AI agents answer questions from company data, in finance, operations or logistics
published: 2026-12-09
lastChecked: 2026-12-09
modelVersion: TypeSafe’s jev-1.13 and OpenAI’s Decisions API as the decision models, beside a Gemini 3.5 Flash Lite agent, as run in Beetl’s test
stats:
  - value: "28%"
    label: "fewer data searches by the AI agent"
  - value: "Same"
    label: "share of right answers, with or without ranking"
  - value: "18%"
    label: "less text for the agent to read"
  - value: "0 of 20"
    label: "hidden fake instructions that changed a decision"
statsNote: "All numbers come from Beetl’s own test, published Oct. 7, 2026, on its test accounts with data it made up. The first three numbers are for Jev, a decision model made by TypeSafe. A decision model is an AI that only picks between options."
snapshot:
  - label: "Why it matters"
    text: "AI agents spend much of their time looking for the right data. Each wrong look costs time and money."
  - label: "Where the money is"
    text: "Fewer searches and less reading per question. The answers did not change."
  - label: "Why an LLM alone falls short"
    text: "The agent searched by table name. Lookalike tables slowed it down."
  - label: "What to do"
    text: "Let a decision model rank the options in one request. Let the LLM agent do the work."
  - label: "What we haven’t checked"
    text: "It is a company test on made-up data, with small samples. Nothing is live for customers yet."
sources:
  - title: "Bougouma Fall, Beetl: What we learned putting decision models inside a production AI agent (Oct. 7, 2026)"
    url: https://beetl.io/blog/decision-models-in-a-production-agent/
    grade: Company report
  - title: "Beetl: About the company"
    url: https://beetl.io/
    grade: Company report
---

Beetl, a software company in Vienna, runs an AI agent that answers questions from a business’s accounting, shop and shipping data. This autumn, it tested a change to how that agent finds its data.

Someone types: “How many orders are in the EU region?” Before the agent can answer, it has to find the right table. A customer’s data can hold dozens of tables that look almost alike.

The agent was an LLM. It searched by name and read what came back. Each extra search meant more reading, more time and more cost.

Stop using LLMs alone. An LLM alone can’t say how sure it is that a table fits. You can’t see a wrong pick coming. That is an unknown risk.

However, when coupled with a decision model, the agent saw the right tables first. In Beetl’s test, it searched 28% less. It got the same share of answers right.

I like this case because the change is small. Here is what Beetl did, and how you can do the same.

## The test

Bougouma Fall, Beetl’s co-founder and chief technology officer, wrote up the test on Oct. 7. Fall’s team spent two days wiring a decision model into the agent.

A decision model is an AI that only makes choices. It gets a question and a list of options. It gives each option a percentage and never writes text.

Beetl tried two. One was Jev, from TypeSafe. The other was OpenAI’s Decisions API. OpenAI released it the day Beetl finished its Jev tests.

The team ran its own set of test questions, each with a known right answer. It ran them without ranking, with Jev and with OpenAI’s decision model.

## How it worked before

The agent got a question. It called a search tool that listed the tables. It picked one, ran a query and wrote the answer.

Many customers keep copies of their tables, such as an “orders” table and a cleaned-up copy for the EU. Seen one at a time, a copy looks just as good as the original.

So the agent often searched again. Every search result stayed in the conversation, so the agent had more to read each time.

## What changed

Now, each search went to the decision model first. It scored every table in one request. Each score said how likely the agent was to need that table.

The top five went back to the agent. The LLM agent still chose, queried and wrote the answer.

Beetl first asked the decision model about one table at a time. That went badly. Jev marked about six tables per question as needed. Only about half of them were.

Asking about all the tables in one request fixed it. Seen together, the original table beat its copies.

## What happened

**Fewer searches.** With Jev ranking the tables, the agent searched 28% less. OpenAI’s decision model cut searches by about as much.

**Same answers.** The agent got the same share of questions right in every setup. Ranking changed how it found the data, not what it concluded.

**Less to read.** With Jev, the agent took fewer steps and read 18% less text. Beetl says the biggest gain came on long jobs, such as fixing a broken data feed.

**Not fooled in a small test.** The team hid fake instructions in reports, telling the decision model what to answer. None of the 20 changed a decision.

## Where it went wrong

**OpenAI’s decision model was sure when it was wrong.** Beetl checked how often each decision model ruled out a table the agent really needed. OpenAI’s model did this 57 times, with near certainty. Jev did it twice.

**A bar would have hurt.** A bar is a cut-off percentage below which an option is dropped. Beetl tested a bar of 50%. With Jev, it would have dropped about a quarter of the tables the agent needed.

So Beetl chose to rank and keep the top five. Its code never drops a table for falling below a percentage.

**Big catalogs needed a second round.** Jev can read about 190 tables at once. Beyond that, Beetl scored the tables in batches, then scored each batch’s best together.

**No counting.** Beetl also gave both decision models raw tables of numbers and asked whether a rule was met. Both went wrong where the answer needed arithmetic. So the agent does the math in its queries, and the decision model never counts.

## A second job

Beetl gave the decision model one more job. After each scheduled report, it decided whether the result had changed since the last run. The LLM agent’s own report does not say that.

Beetl ran reports on a test account with live automations. Each decision model missed this call only once.

## How it works

**What the decision models are.** Jev and OpenAI’s Decisions API take the same request and return percentages. Beetl reached both through one service, so switching took one line.

**How they were trained.** TypeSafe says it trains Jev so its percentages mean what they say, and calls the method RLCD. Beetl’s post does not say how OpenAI trained its decision model. No one trained anything for this test.

**How Beetl set it up.** The decision model gets the question and every table’s name and columns in one request. It returns a percentage per table. Code sorts them and hands the top five to the agent.

| Job | LLM alone | LLM coupled with a decision model |
| --- | --- | --- |
| Read the question | The LLM agent | The LLM agent |
| Decide which tables come first | The LLM agent, searching by name | The decision model, ranking every table |
| Query the data and do the math | The LLM agent | The LLM agent |
| Write the answer | The LLM agent | The LLM agent |
| Flag a changed report | Not offered | The decision model |

## What it means for you

**Money.** Each skipped search is text the agent does not pay to read. Beetl says Jev costs about a seventh of its LLM for the same text.

**Customers.** With Jev, the agent took fewer steps to reach an answer. Beetl expects bigger gains on vague questions, such as “which customers are slipping?” That is Beetl’s view, not something the test measured.

**Revenue.** In my view, an agent that finds the right data first can take on more of a team’s questions. The test did not measure use.

**Risk.** Jev and OpenAI’s Decisions API behaved differently on the same request. Jev hedged when unsure. OpenAI’s was sure even when wrong. Test the decision model you will ship.

### Decision models in other industries

- **Hiring.** The recruiting company Jack & Jill had a decision model make the first score on every candidate. An LLM read only the shortlist, and screening costs fell 88%. [How Jack & Jill did it](https://decision-layer-indol.vercel.app/blog/jack-and-jill-coupled-llm-decision-model/).
- **Security.** Harness had a decision model decide which software connections send data to AI. An LLM wrote explanations only where needed. [How Harness did it](https://decision-layer-indol.vercel.app/blog/harness-ai-api-inventory-decision-model/).
- **Help desks.** A support agent searching a library of help articles faces the same lookalike problem. A decision model could rank the articles first. This is my suggestion, not something Beetl tested.

### The hard questions

**Why not let the LLM pick the tables?** It did, before. It searched by name and often searched again. Ranking by the decision model cut those extra searches.

**Is the saving worth the extra call?** Beetl reports that the decision model’s ranking costs little next to its LLM. Run the numbers on your own catalog.

**Which decision model should I use?** Beetl found both cut searches by about the same amount. Jev cost less per request, and runs with OpenAI’s took longer. OpenAI’s gave the same answer every time, which helps with audits.

**Will this hold on my data?** Only your own questions can tell you. Run the ranking on questions with known answers before you rely on it.

### How to make the change in your own process

1. **Find the step where your agent looks for something,** such as a table, a document or a help article.
2. **Write one plain yes-or-no question** per option. Does the agent need this to answer the request?
3. **Send all the options in one request,** so the decision model can compare them.
4. **Rank, and keep the top few.** Do not drop options for falling below a percentage.
5. **Let the LLM agent do the rest:** query, compute and write.
6. **Compare searches, reading and right answers** with and without ranking, on questions with known answers.
7. **Track how often the agent uses the top-ranked option.** That record is what lets you automate with confidence.

## For your developer

Here is the pattern as code. The decision model ranks every option in one request. The LLM agent gets the top five and does the work. This is my sketch, not Beetl’s code, so the results are expected, not measured.

```python
def rank_tables(question, tables, decide, top=5, batch=190):
    asks = {t["name"]: f"Does the agent need the table `{t['name']}` ({t['columns']}) to answer: {question}"
            for t in tables}
    if len(asks) <= batch:
        chances = decide(asks)                            # one request, so tables are compared side by side
    else:
        parts = [dict(list(asks.items())[i:i + batch]) for i in range(0, len(asks), batch)]
        best = {}
        for part in parts:                                # first round, one batch at a time
            scores = decide(part)
            best.update({k: part[k] for k in sorted(scores, key=scores.get, reverse=True)[:10]})
        chances = decide(best)                            # second round: each batch's best, together
    return sorted(chances, key=chances.get, reverse=True)[:top]   # rank and keep the top, no cut-off

def search_tool(question, catalog, decide):
    return rank_tables(question, catalog, decide)         # the LLM agent calls this and does the rest
```

My worked example runs this ranking on a made-up catalog full of lookalike tables, with and without a cut-off. [Subscribe for access](https://decision-layer-indol.vercel.app/subscribe/).

## The fine print

- **The source.** Everything about the test comes from Beetl’s blog post by Bougouma Fall, Oct. 7, 2026. It is the company’s own test. I read it and did not rerun it.
- **The data.** All numbers come from Beetl’s test accounts and catalogs it built, with data it made up. No customer data was used. Beetl calls it an experiment.
- **The models.** The agent ran on Google’s Gemini 3.5 Flash Lite. The decision models were TypeSafe’s jev-1.13 and OpenAI’s Decisions API, both reached through OpenRouter.
- **The main test.** It used 13 test questions, each run five times per setup. Each setup got 64 of 65 right.
- **Searches.** Searches per run fell 28% with Jev and 27% with OpenAI’s model. Beetl puts the likely range at 18% to 36% for Jev.
- **Steps and reading.** With Jev, the LLM agent’s steps fell 11%. Text read fell 18%. OpenAI’s model cut steps by 8%. Runs with OpenAI’s model took 19% longer.
- **Time.** With Jev, runs took about as long as without ranking.
- **One request for all tables.** On 28 replayed questions, Jev’s share of right “yes” answers rose from 0.57 to 0.85. Tables called relevant per question fell from about six to about one.
- **Sure when wrong.** Across 9,384 judgments, OpenAI’s model scored 57 of 179 needed tables below 10%. Jev did so twice.
- **The bar.** A 50% cut-off would have dropped a quarter of needed tables with Jev and 41% with OpenAI’s model.
- **Repeat answers.** Jev’s percentages moved by up to 0.15 between identical requests. OpenAI’s model returned the same answer every time.
- **Setup.** Beetl says it spent two days wiring Jev in and measuring it. OpenAI released its Decisions API the day that work finished.
- **Batch size.** Jev reads about 190 tables with their columns per request.
- **Long jobs.** With Jev, fixing a broken data feed went from about three searches to one. Follow-up questions read more text, because ranked results carry five tables.
- **Second job.** Beetl ran 30 report runs with live automations on its test account. The agent was right every time. Both decision models got “changed since last run” right 23 of 24 times. Their one shared miss, which Beetl calls debatable, flagged a check as changed when its finding stayed clear.
- **Large catalogs.** With a second round, Jev found the needed tables every time in catalogs up to 2,000 tables.
- **Arithmetic.** Reading raw tables, Jev got 17 of 21 tricky checks right and OpenAI’s model 16. The agent itself got all of them right.
- **Fake instructions.** Instructions hidden in reports flipped 0 of 20 answers with either model. The samples were small and written by Beetl.
- **What “relevant” means.** Beetl counted a table as relevant if the agent used it. That is a noisy label.
- **Prices.** Beetl reports Jev costs about one-seventh as much as its Gemini LLM for the same text. It puts OpenAI’s model at about 3.5 times Jev’s cost per request. Beetl says that, for customer data, the lack of a zero-retention option would rule out OpenAI’s model for now.
- **Other industries.** Jack & Jill and Harness figures come from their own reports, covered in my earlier posts.
- **Independence.** Decision Layer is not affiliated with Beetl, TypeSafe, OpenAI, Google, OpenRouter, Jack & Jill or Harness.

## One next step

Beetl’s agent searched less once a decision model ranked the tables first. It got the same answers. My worked example shows how to rank options in one request, and why not to cut them off. Subscribe below for access.
