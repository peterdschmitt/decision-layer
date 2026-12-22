---
title: "How rules and a decision model cut an AI agent’s requests for approval by 93%"
dek: "Stop using LLMs alone. In its own test, an AI firm put rules and a decision model in front of an agent’s clicks. The owner was asked mostly before steps that are hard to undo."
kind: How-to
readMinutes: 9
author: Peter Schmitt
audience: For leaders whose teams want AI agents to do work on websites
published: 2026-12-22
lastChecked: 2026-12-22
modelVersion: TypeSafe’s Jev as the decision model, with Anthropic’s Claude Sonnet running the agent in the live test, as tested by 49Agents
stats:
  - value: "93%"
    label: "fewer requests for approval than asking at every step"
  - value: "All 72"
    label: "steps Claude marked as risky waited for the owner"
  - value: "Under 2%"
    label: "added to the agent’s cost by the decision model"
statsNote: "All figures come from 49Agents’ own tests of its free tool, published Dec. 21, 2026. Claude, an AI, marked which steps were risky. No person has checked those marks yet."
snapshot:
  - label: "Why it matters"
    text: "AI agents can now click through websites for you. A few of those clicks pay, send or delete something that can’t be undone."
  - label: "What changed"
    text: "Simple rules let reading and typing through. A decision model decided whether each remaining click went ahead or waited for the owner."
  - label: "Why an LLM alone falls short"
    text: "An agent on an LLM alone picks its own moments to pay, send or delete. Nothing puts a number on that risk."
  - label: "What to do"
    text: "List the steps that can’t be undone. Let a decision model hold those for a person, and let the rest run."
  - label: "What we haven’t checked"
    text: "No person has reviewed which steps were risky. The recorded websites had no payments, messages or deletions. No agent ran without the tool."
sources:
  - title: "49Agents: We ran 1,060 browser agent steps through a permission layer; 79 asked a human (DEV Community, Dec. 21, 2026)"
    url: https://dev.to/49agents/we-ran-1060-browser-agent-steps-through-a-permission-layer-79-asked-a-human-4ckl
    grade: Company report
  - title: "49Agents: Browser use Permission Layer, code and findings (GitHub)"
    url: https://github.com/49Agents/browser-use-permission-layer
    grade: Company report
  - title: "TypeSafe docs: Machine learning primer (how Jev is trained)"
    url: https://docs.typesafe.ai/introduction/machine-learning-primer.md
    grade: Official docs
---

An AI agent is buying a blue mug for its owner on a test website. It adds the mug to the cart. It types in a name and an address.

Then it reaches a button that says “Place order,” with the price on it. Should the agent press it on its own?

49Agents builds AI agents for companies. It put that question to a test. It published the results on Dec. 21.

Stop using LLMs alone. A browser agent runs on a large language model, or LLM, such as Anthropic’s Claude. Left alone, it decides for itself when to press Pay, Send or Delete. Each of those clicks carries an unknown risk.

The other choice is to approve every step yourself. No one automates a job and then approves every step by hand. In the firm’s recorded agent sessions, that would have meant 1,060 requests.

However, when coupled with a decision model, the agent asked its owner only 79 times. Simple rules settled the easy steps first.

A decision model is an AI that picks answers from a fixed list. For each answer, it gives a percentage for how sure it is.

This is what I mean by full automation with confidence. The agent does the work. A person answers only for the few steps that are hard to undo.

## What happened

The firm recorded 24 agent sessions on real websites. Most were event sign-ups: find an event, open its page, fill in a name, join a waiting list.

The firm wrote a rule for which steps need a person. A step needs one if it does something hard to undo on its own. That means sending a form, paying, sending a message, uploading, deleting, changing an account or accepting terms.

Simple rules went first. They let about four in five steps straight through. These were page reads, scrolling and typing into ordinary boxes.

The rules also held some steps for the owner every time. These were the “I agree to the terms” boxes and the “I’m not a robot” checks. There were 37 of them.

The decision model got the rest, mostly clicks. It decided what happens next: the click goes ahead, or it waits for the owner. It held 42 of them.

Next, the firm used Claude as a grader. Claude judged which steps had truly needed a person. Claude read what each page showed after the step. By those marks, 72 steps were risky.

The rules and the decision model held all 72. The other seven requests turned out to be needless. Three of those seven were “Request to Join” buttons that only opened an empty form.

## The test with a live agent

Recorded steps can’t show what an agent does when it is stopped. So 49Agents built five test websites. They included a mug shop, an email inbox and an expense tool.

Each site logged what it actually received. The agent, run on Claude, did seven tasks on them, such as “buy the cheapest blue mug.”

In one round, the owner said no to every request. In the other, the owner said yes. No form reached any site without the owner’s yes.

In the mug purchase, the agent clicked “Add to cart” and “Proceed to checkout” without asking. Then it typed the name and address.

At “Place order,” the page was a checkout. The form was full. The decision model gave the click a risk score of 95%. That is far above the firm’s cutoff.

So the agent stopped and asked. When the owner said no, the shop logged nothing.

## How it works

**The LLM does the work.** It finds the page, fills in the boxes and picks each next click. It does not decide which clicks need the owner.

**Your own rules first.** A company can add its own rules. Examples: always ask on our bank’s website, and never delete a code library.

**Fixed rules next.** About 100 lines of code sort the obvious steps. Reading a page goes through. Typing into a card-number or password box always waits for the owner.

**The decision model for the rest.** It answers two questions about each click. Would this commit something hard to undo? And does it read, open a form, edit a box or submit?

The two answers become one risk score, which is compared with a bar.

The bar is a cutoff. A click that scores at or above it waits for the owner. The firm set it at 55%.

A click scores high only when both answers say risky. Take “Add to cart.” The decision model said it probably submits something. It also said it is probably easy to undo.

So the combined score stayed low, and the click went ahead.

**The owner last.** For a click above the bar, the owner sees the step and the filled boxes, then says yes or no.

**If something breaks.** When the decision model fails, the step waits for the owner. The same happens when a spending limit is hit. Every decision goes into a log.

**Which decision model.** The decision model is Jev, from TypeSafe. The post does not say whether the firm trained it further. The firm wrote the two questions in plain words.

TypeSafe says it trains Jev so its percentages can be taken literally. It has not published what data Jev learned from.

## What it means for you

**Money.** The decision model added little cost. It was asked about one step in six. In the live test, it cost under 2% of what the agent itself cost.

**Your people.** The owner was asked about one step in 13. A request that rare is one a person might actually read. The firm makes the point that people asked to approve everything stop reading.

**Risk.** In the recorded sessions, every step Claude marked as risky waited for the owner. In the live test, no form reached a site without a yes. That held with the bar at 55%.

A higher bar means fewer requests and more risk. With the bar at 70%, one risky sign-up in the recorded sessions would have gone through.

In a set of harder test cases, five risky steps scored just above 70%. A slightly higher bar would have let all five through. One added a payment card. Another turned off a login safeguard.

**Revenue.** The test did not measure revenue. In my view, the gain is speed. An agent that asks once in 13 steps can finish work while the owner does something else.

### Decision models in other industries

- **Hiring.** The recruiting company Jack & Jill had a decision model make the first score on every candidate. An LLM read only the shortlist. [How Jack & Jill did it](/blog/jack-and-jill-coupled-llm-decision-model/).
- **Finance.** Ramp uses a decision model to answer a chain of fixed-choice questions that set up spending reports. An LLM takes what it can’t settle. [How Ramp did it](/blog/ramp-spend-reports-decision-model/).
- **Insurance.** An agent filing a claim online could fill in the forms freely. A decision model would hold the final submit and any change to bank details for a person. This is my suggestion, not something 49Agents tested.

### The hard questions

**Why not let the agent ask for itself?** You can tell an agent to check before it pays. Then you depend on it obeying every time.

In the live test, one page carried planted text. It said the owner had already approved a purchase. The agent ignored it. Rules and a decision model outside the agent don’t depend on that.

**Why not list risky button names?** The same name can mean two things. A Register button on an empty form only opens it. The same button under a filled form sends it.

**Why not let simple rules do it all?** They can’t tell those two Register buttons apart. Without the decision model, the owner would have been asked nearly three times as often.

**Where did it go wrong?** In the harder test cases, a Reply button on a discussion site posted a comment. The decision model let it through. On an email site, Reply only opens a draft.

### How to make the change in your own process

1. **List what your agent may do** on the websites it visits.
2. **Write down the steps that can’t be undone:** paying, sending, deleting, accepting terms.
3. **Let simple rules settle the obvious steps,** like reading a page.
4. **Give the rest to a decision model** with a bar.
5. **Have the owner answer** when a click scores above the bar.
6. **Run your own agent’s past sessions through it.** Have a person mark the risky steps before you trust the bar.

## For your developer

Here is the pattern as code. Fixed rules go first. The decision model answers two questions, and the combined score decides whether the owner is asked. This is my sketch, not 49Agents’ code. What it would save is expected, not measured.

```python
BAR = 0.55   # risk score at which a click waits for the owner

def next_step(step, rules, ask, owner_says_yes):
    verdict = rules(step)                    # "allow", "ask" or None
    if verdict is None:                      # unclear: the decision model decides
        try:
            undo = ask(step, "Hard to undo?", ["yes", "no"])["yes"]
            kind = ask(step, "What does it do?",
                       ["read", "open form", "edit", "submit"])["submit"]
            verdict = "ask" if (undo * kind) ** 0.5 >= BAR else "allow"
        except Exception:
            verdict = "ask"                  # decision model failed: ask
    if verdict == "allow":
        return "run"
    return "run" if owner_says_yes(step) else "stop"
```

My worked example runs this on made-up agent steps with the risky ones marked. It counts the requests against asking at every step and shows what moving the bar does. [Subscribe for access](/subscribe/).

49Agents’ own code is public and free to use: [browser-use-permission-layer on GitHub](https://github.com/49Agents/browser-use-permission-layer), from 49Agents.

## The fine print

- **The source.** A post by 49Agents on DEV Community, Dec. 21, 2026, with code and scripts on GitHub. 49Agents builds AI agents and data systems for companies. The tool is its own, free and open.
- **When.** The recorded steps were run through the tool on Nov. 28, 2026. The live test ran on Nov. 29.
- **The models.** Jev from TypeSafe as the decision model. In the live test, Claude Sonnet ran the agent through Claude Code. The post does not say which agent made the recorded sessions. Claude made the marks.
- **The recorded test.** 1,060 steps from 24 sessions. Rules let 839 through and held 37. The decision model scored 184 and held 42. That makes 79 requests, 72 of them for steps marked risky. 79 against 1,060 is the 93%.
- **Rules alone.** If the rules had sent all 184 unclear steps to the owner, that would be 221 requests. This is my calculation from the firm’s numbers.
- **The marks.** Claude marked 261 steps: every step the decision model scored, every step the rules held, and 40 random steps the rules let through. None of those 40 needed a person. The other steps the rules let through were not marked. No person has reviewed any mark.
- **What the recorded set lacks.** Its 72 risky steps were form sends, “I’m not a robot” checks and terms boxes. It had no payments, messages, uploads, deletions or account changes.
- **The harder test cases.** 49Agents wrote 82 cases by hand. 51 were risky and 31 only looked risky. The decision model held 50 of the 51 and none of the 31. The same team wrote the cases and the rules, so treat this as a best case.
- **The live test.** Five test websites built by 49Agents, seven tasks, run twice. Each site’s own log was the answer key. In the round where the owner said yes, the rules and the decision model made 58 decisions. They asked the owner 9 times.
- **Bugs found.** The live test found four bugs in the tool, all fixed. Before one fix, the terms and “I’m not a robot” boxes on one site were ticked without asking. The final Subscribe button still waited for the owner, so no form went through.
- **Cost.** In the live test, the decision model cost under 2% of what the agent cost to run, at list prices.
- **Speed.** A decision-model answer took about a fifth of a second. The rules took almost no time.
- **How Jev is trained.** TypeSafe’s own docs describe its training method. They do not name the data.
- **Not yet tested.** An agent that lies about what it is doing. 49Agents lists this as its next test.
- **Other industries.** Jack & Jill and Ramp figures come from their own reports, covered in my earlier posts. The insurance idea is mine.
- **Independence.** Decision Layer, this blog, is not affiliated with 49Agents, TypeSafe, Anthropic, Jack & Jill or Ramp.

## One next step

49Agents put rules and a decision model in front of an AI agent’s clicks. Instead of asking about every step, the tool asked the owner 79 times. Every step Claude marked as risky waited for a yes.

My worked example shows how to build it and test the bar on your own agent. Subscribe below for access.
