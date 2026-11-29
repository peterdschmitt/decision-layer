---
title: "ZoomInfo’s test: a decision model would have sent back twice as many failed agent steps"
dek: "Stop using LLMs alone. ZoomInfo found the LLM deciding whether its agents’ steps were done was right 65% of the time. In a test, a decision model did far better."
kind: News
readMinutes: 8
author: Peter Schmitt
audience: For executives whose AI agents work in business systems
published: 2026-11-29
lastChecked: 2026-11-29
modelVersion: TypeSafe Jev, version not stated, as described in ZoomInfo’s November 2026 talk
stats:
  - value: "65%"
    label: "how often the LLM made the right call"
  - value: "2x"
    label: "as many failed steps sent back, in a test"
  - value: "40x"
    label: "cheaper than the LLM for each call, ZoomInfo said"
  - value: "10x"
    label: "faster for each call"
statsNote: "All four come from a ZoomInfo engineer’s conference talk, as reported in writing. The 65%, 40x and 10x appear in two written accounts. The 2x appears only in an AI-written summary. I have not watched the talk."
snapshot:
  - label: "Why it matters"
    text: "AI agents now update sales records and post in Slack. After every step, something decides whether the work is done."
  - label: "Where the money is"
    text: "A step marked done that never happened can reach a customer. ZoomInfo’s decision model would have sent back more than twice as many failed steps."
  - label: "Why AI alone hasn’t delivered it"
    text: "An LLM alone made the call. It had the tool records but believed the agent’s report. It was right 65% of the time."
  - label: "What to do"
    text: "Give the move-on, redo or stop call to a decision model. Let the LLM decide only when the decision model is unsure."
  - label: "What we haven’t checked"
    text: "I haven’t seen ZoomInfo’s system or watched the talk. The 2x comes from one AI-written summary. The decision model is still in a test."
sources:
  - title: "AI Engineer on YouTube: Your LLM Judge Is Hallucinating Too, Brian Kennedy, ZoomInfo (Nov. 2026)"
    url: https://www.youtube.com/watch?v=DQwcuXgAIA0
    grade: Company report
  - title: "FalkorDB blog: AI Engineer Code Summit 2026: Software Factories, Best Talks (Nov. 26, 2026)"
    url: https://www.falkordb.com/blog/ai-engineer-code-summit-2026-recap/
    grade: Independent reporting
  - title: "BigGo Finance: AI-written summary of the talk (Nov. 28, 2026)"
    url: https://finance.biggo.com/podcast/af404ea171767ca6
    grade: Independent reporting
---

One of ZoomInfo’s AI agents reported good news. It had scheduled an email to a customer, set to go out on Tuesday.

It had done no such thing. It had tried to create a record in Salesforce and failed. It did not even have a tool that could send email.

ZoomInfo runs teams of AI agents that do sales work for its customers. After every step, something decides what happens next: move on, try again or stop. ZoomInfo let an LLM make that call. On the email step, the LLM said the work was done.

ZoomInfo had trusted that LLM without measuring it. When it finally did, the LLM made the right call 65% of the time. That is the unknown risk of an LLM alone. Stop using LLMs alone.

However, when coupled with a decision model, the LLM agents still do the work. The decision model makes each move-on, redo or stop call.

A decision model is an AI that answers fixed questions. It gives each possible answer a percentage.

ZoomInfo tested a decision model alongside the LLM on its live traffic. The decision model would have sent back more than twice as many failed steps.

## Who did it

ZoomInfo sells sales and marketing data and tools. Its product Agent Teams lets customers build teams of AI agents. The agents work across Salesforce, HubSpot and Slack.

Brian Kennedy is an engineer on ZoomInfo’s agent platform. He described the work in November at the AI Engineer Code Summit. His talk is titled “Your LLM Judge Is Hallucinating Too.”

## How it worked before

Each agent is an LLM. It takes a task, calls tools and writes a short report of what it did.

A second LLM then read that report and the tool records. It decided whether the step was done. ZoomInfo calls it the judge, and so will I.

On the email step, the tool records showed the failure. The judge believed the agent’s confident report instead.

Customers build their own workflows, with any agent and any tool. Kennedy said tuning the judge for every case was a project that would never end.

## How ZoomInfo made the change, step by step

**1. It measured the judge first.** ZoomInfo took 500 real steps from its live system. It built an answer key, with people making the final call on each step.

**2. It found the gap.** The judge had made the right call 65% of the time. It had marked 118 steps as done that should have gone back.

**3. It wrote one choice and seven questions.** The choice is accept, redo or stop. Seven yes-or-no questions explain why. Each can be answered from the tool records.

**4. It gave them to a decision model.** ZoomInfo used Jev, from a company called TypeSafe. Jev reads the instructions, the request, the tool records and the agent’s report.

**5. It set two bars.** A bar is a level of certainty that triggers an action. If Jev gives a step at least a 30% chance of being done, the agent moves on. At 5% or less, the step goes back or stops.

**6. It kept the judge for the unsure middle.** Between the two bars, the judge decides, as before. ZoomInfo set both bars by testing them on its measured steps.

**7. It ran both side by side.** In this test, only the judge’s call counted. Jev’s answers were saved for comparison.

## What happened

**On the email step, Jev said no.** It put the chance that the step was done at zero. It answered in about a fifth of a second.

**The same failure kept coming back.** The email step ran 1,081 times. Nearly every run made the same false claim.

The judge sent it back once. Jev would have sent it back 876 times.

The accounts don’t say what Jev did with the other runs.

**The side-by-side test covered 37,000 decisions.** That is far more than the measured steps. In 728 of them, a tool had clearly failed.

**Jev would have sent back more than twice as many.** The judge sent back 294 of those failed steps. Jev would have sent back 623. Jev’s calls did not count in this test.

**It was faster and cheaper.** Kennedy put Jev at about 10 times faster than the judge for each call. He also put it at 40 times cheaper.

The AI-written summary quotes Kennedy’s advice to other teams: “Measure yours.”

## How it works

**What the decision model is.** Jev reads text and scores a fixed set of answers. Here it scores accept, redo and stop. It also gives a percentage for “yes” on each of the seven questions.

**How it is trained.** TypeSafe says it trains Jev so its percentages match how often it is right.

**Why the tool records matter.** Jev’s questions can be answered from what the tools actually did. On the email step, no tool had sent anything.

**What happens on a redo.** The yes-or-no answers say what went wrong. That becomes the note the agent gets when it tries again.

| Job | Before | The setup ZoomInfo is testing |
| --- | --- | --- |
| Doing the work | LLM agents | Still LLM agents |
| Move on, redo or stop | An LLM, reading the report and tool records | Jev, from the same records |
| Steps where Jev is unsure | Not applicable | The LLM |

## What it means for you

**Money.** Unsure steps still go to the judge, so the saving per step is smaller than the saving per call. ZoomInfo has not published totals.

**Customers.** ZoomInfo’s customers count on their agents. Here, a ZoomInfo customer had promised its own client an email. That email would never have arrived.

**Revenue.** ZoomInfo sells agents that do sales work. It has not reported any effect on sales.

**Risk.** Jev gives a percentage on every step. A team can set the two bars and see how often Jev is unsure.

### Decision models in other industries

- **Security.** Harness had a decision model decide which software connections send data to AI. An LLM wrote explanations only where needed. [How Harness did it](https://decision-layer-indol.vercel.app/blog/harness-ai-api-inventory-decision-model/).
- **Hiring.** The recruiting company Jack & Jill had a decision model score every candidate. An LLM read only the shortlist, and screening costs fell 88%. [How Jack & Jill did it](https://decision-layer-indol.vercel.app/blog/jack-and-jill-coupled-llm-decision-model/).
- **Workplace search.** Glean tested a decision model on which specialist agent should take each request. In its offline test, wrong handoffs fell by about two thirds, by my count from [Glean’s published table](https://www.glean.com/blog/jev-zero-shot-classifier).

### The hard questions

**Is this live?** Not yet. Jev runs in a side-by-side test, and the judge still makes the call.

**Does Jev send back good work?** The accounts of the talk don’t say. That number matters before going live.

**Why move on at only 30%?** The accounts don’t explain it. If Jev’s percentages are honest, a step at that level is more likely failed than done. ZoomInfo chose the bars from its measured steps.

**Can seven questions cover every workflow?** ZoomInfo plans to add questions tied to the tool a step used. If a step called a send tool, Jev would be asked whether the message went out.

**Who should own this?** I would give the two bars to whoever owns the agents’ results for customers. They hear about a false “done” first.

**Does my data leave the building?** With Jev, yes. TypeSafe runs it as a hosted service.

### How to make the change in your own agents

1. **Find the call** where an LLM decides whether a step is done.
2. **Measure it.** Pull a few hundred past steps and build an answer key.
3. **Write one choice and a few yes-or-no questions** that the tool records can answer.
4. **Give them to a decision model,** and run it side by side with your LLM.
5. **Count both kinds of mistake.** Look at failed steps it lets through and good steps it sends back.
6. **Set the two bars** on one batch of past steps. Check them on a fresh batch.
7. **Let the decision model act** on one workflow first.

## For your developer

Here is the pattern as code. The decision model decides each step’s next move. When it is unsure or fails, the LLM decides as before. The LLM agents do all the work. This is my sketch, not ZoomInfo’s code. I haven’t run it on ZoomInfo’s system, so the results are expected, not measured.

```python
CHOICE = "What should happen with this step?"      # accept, redo or stop
WHY = ["Does the report claim an action no tool performed?",
       "Did a tool return an error the report ignores?"]   # plus five more

def next_move(step, decide, llm_call, accept_bar=0.30, reject_bar=0.05):
    try:
        p, why = decide(CHOICE, ["accept", "redo", "stop"], WHY, step)
        if p["accept"] >= accept_bar:
            return "accept", "decision model", []
        if p["accept"] <= reject_bar:
            move = "redo" if p["redo"] >= p["stop"] else "stop"
            return move, "decision model", [q for q, yes in why.items() if yes >= 0.5]
    except Exception:
        pass
    try:
        return llm_call(step), "LLM", []                # unsure or failed: the old way
    except Exception:
        return "stop", "fail-safe", []                  # never accept on failure
```

The two questions in the code are my examples. ZoomInfo has not published its seven. My worked example adds the side-by-side test against an answer key. [Subscribe for access](https://decision-layer-indol.vercel.app/subscribe/).

## The fine print

- **The source.** Brian Kennedy of ZoomInfo gave the talk at the AI Engineer Code Summit on Nov. 11, 2026. I have not watched the video.
- **The two written accounts.** One is a recap on the FalkorDB blog, Nov. 26, by someone who attended. The other is an AI-written summary on BigGo Finance, Nov. 28.
- **In both accounts.** The 500 steps, the 65%, the 118 wrong accepts and the email step. Also the 1,081 runs, the 10x and the 40x.
- **In the AI-written summary only.** The 37,000 decisions, the 728 failed steps and the 294 against 623. Also the bars, the email step’s scores and the quote.
- **The answer key.** It covered only the 500 offline steps. A larger LLM graded them first, and people made the final call on each.
- **The 82.** The summary says Jev was confident on about seven in ten of the 500 steps. It also says Jev would have sent back 74 of 82 steps the LLM wrongly accepted. Neither account explains how the 82 relate to the 118.
- **The bars.** ZoomInfo set them on the same 500 steps it measured. That can flatter the offline result.
- **The failed tools.** Neither account says how the 728 failed steps were identified. Neither gives a count of good steps Jev would have sent back.
- **The cost.** The 40x is Kennedy’s figure for each call. Neither account names the LLM or itemizes the cost.
- **The speed.** The summary puts the LLM at about 2.5 seconds on the email step and Jev at about 0.2 seconds.
- **Training.** TypeSafe calls its method Reinforcement Learning for Calibrated Decisions. It has not published its training data.
- **Independence.** Decision Layer is not affiliated with ZoomInfo, TypeSafe, Glean, Harness or Jack & Jill.

## One next step

ZoomInfo’s LLM was right 65% of the time. ZoomInfo learned that only by measuring. My worked example runs the same side-by-side test on your own agent steps. Subscribe below for access.
