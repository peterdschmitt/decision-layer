---
title: "In IBM’s test, a decision model decided where help desk questions go twice as fast"
dek: "Stop using LLMs alone. IBM’s internal help AI waits on Claude to decide where every question goes. In a test, a decision model made the same choice 85% of the time, much faster."
kind: Comparison
readMinutes: 8
author: Peter Schmitt
audience: For leaders whose teams run an AI assistant that has to decide what to do with each request
published: 2026-12-25
lastChecked: 2026-12-25
modelVersion: IBM’s Granite Switch 4.1 8B with decision add-ons trained on AskIBM chats, tested against Anthropic’s Claude Sonnet 5, as reported by IBM Research
stats:
  - value: "85%"
    label: "of real turns matched Claude’s answer-or-hand-off choice"
  - value: "Over 2x"
    label: "faster than Claude at picking each message’s path"
  - value: "87%"
    label: "of simple requests spotted after training on IBM’s chats"
statsNote: "From IBM Research’s note of Dec. 17, 2026. A lab test on real chats, not yet switched over. “Same call” means agreeing with Claude, not proven right."
snapshot:
  - label: "Why it matters"
    text: "Many AI assistants ask a large LLM to make one routine choice on every message. That choice sets how long people wait."
  - label: "What changed"
    text: "IBM tested a small decision model on one chip for that choice. The LLM agents still write the answers."
  - label: "Why an LLM alone falls short"
    text: "Claude’s call takes 8.5 seconds and is the biggest fixed cost in every chat. It gives no number for how sure it is."
  - label: "What to do"
    text: "Find the choice your assistant makes on every message. Test a decision model on it against your current LLM, on real messages."
  - label: "What we haven’t checked"
    text: "Whether the 15% of turns where the two disagreed were the decision model’s mistakes or Claude’s. IBM did not say."
sources:
  - title: "IBM Research: Granite Switch 4.1.2, augmenting frontier models with Granite Switch (technical note, Dec. 17, 2026)"
    url: https://research.ibm.com/blog/granite-switch-412-augmenting-frontier-models-with-granite-switch
    grade: Company report
---

Picture an IBM employee who opens AskIBM and types that their laptop won’t connect to the office network. Before anything else happens, the assistant has to make a choice.

It can open an IT ticket right away. It can answer from IBM’s internal search. Or it can hand the question to one or more specialist agents.

Today, Anthropic’s Claude Sonnet 5 makes that choice on every turn. It takes 8.5 seconds at the median. IBM calls it “the highest fixed cost in every chat.”

AskIBM handles about 20,000 chats a day. So IBM’s team asked whether something smaller could make the same choice faster.

Stop using LLMs alone. A decision model is an AI that picks one answer from a fixed list. It also says how sure it is.

IBM tested one for that first choice. The LLM agents would still write the answers.

However, when coupled with a decision model, the assistant made that first choice in less than half the time in a lab test. On whether to answer or hand off, the decision model agreed with Claude on 85% of real turns.

## What IBM built

AskIBM is open to more than 250,000 IBM employees. It helps them find internal information, request services and get through company processes.

The team built three small add-ons on top of Granite Switch, IBM’s own model. All three run together on one computer chip.

**The quick-action add-on** spots requests that need no further thought, like opening an IT ticket or looking up a manager.

**The path add-on** decides whether to answer straight from search results or hand the question to specialist agents.

**The screening add-on** checks each message for attempts to trick the assistant into ignoring its instructions.

The first two were trained on AskIBM’s own chats. They read the conversation once and share the work, instead of each reading it again.

The decision model makes the first choice. The LLM agents still do the answering.

## How the two compared

**The same choice.** IBM held back 1,000 real AskIBM turns that the decision model had never seen. On those turns, it made the same choice as Claude 85% of the time.

**Speed.** In a lab test, all three add-ons together took 3.65 seconds on a typical message. Claude’s choice alone takes 8.5 seconds. IBM says that is more than twice as fast.

**Quick actions.** An earlier version of IBM’s decision add-on spotted the right quick action 69% of the time without training. After training on AskIBM chats, it got 87% right.

IBM says that matches the separate tool AskIBM uses for quick actions today.

## A second test

IBM also tested Claude asking the decision model for help. An agent built on Claude Opus could check with Granite Switch during a conversation.

One question it could ask: is this request too vague to answer? IBM tested this on a public set of 507 conversations full of unclear or unanswerable questions.

The set had 78 vague conversations. On its own, the Claude agent asked a clarifying question in 31 of them.

With Granite Switch’s help, the Claude agent asked in 67 of them.

## How it works

**What the decision model does.** It gets the conversation and a short list of choices. It gives a percentage for each one. The highest wins.

**The bar.** A team can also set a bar. The bar is how sure the decision model must be before its choice stands. IBM’s note does not say whether AskIBM used one.

**How it was trained.** IBM retrained its general decision add-on to rank the right choice first. It also taught it to give percentages that match how often it is right. The AskIBM team then trained the quick-action and path add-ons on their own chats.

**What still uses Claude.** Everything after the first choice. The specialist agents and the answers stay with the LLMs.

## What it means for you

**Money.** IBM gives no cost figures. It calls Claude’s first choice the highest fixed cost in every chat. The decision model runs on one chip.

**Your people.** At 20,000 chats a day, a few seconds saved on every turn adds up for every employee waiting on an answer.

**Risk.** An LLM alone gives no number for how sure it is on each call. That is an unknown risk. A decision model gives a percentage every time, so a team can see which calls are close.

**Revenue.** Not measured. This is an internal tool.

### Decision models in other industries

- **IT tickets.** Two Amazon engineers ran an LLM and a decision model side by side on live internal tickets, then switched. Their team says the cost of sorting fell 98%. [How Amazon did it](/blog/amazon-ticket-labels-decision-model/).
- **Banking.** OpenRouter sorted bank customer messages with an LLM, a decision model and both together. Together, they nearly matched the LLM at about 70% lower cost. [Read the bank test](/blog/openrouter-bank-messages-decision-model/).
- **Phone support.** Sayora let a decision model pick the web page its phone AI reads from. Wrong pages fell to 3% of questions. [How Sayora did it](/blog/ai-receptionist-page-picker-decision-model/).

### The hard questions

**Is 85% good enough?** It depends on the other 15%. IBM measured agreement with Claude, not who was right. Some of those disagreements may be Claude’s mistakes.

**Is this live?** No. IBM’s note says Claude still makes the call today. This was a test on real chats.

**Isn’t IBM grading its own model?** Yes. The note comes from IBM Research, about IBM’s own model. I have seen no outside check.

**What about the quick actions AskIBM already has?** IBM uses a separate tool for those today. After training, the decision model matched it. IBM does not say whether AskIBM will retire that tool.

### How to make the change in your own process

1. **Find the choice your assistant makes on every message,** such as where to send a question.
2. **Collect real messages** with the choice your current LLM made on each.
3. **Train a decision model** on some of them, and hold the rest back.
4. **Compare on the held-back messages.** Count how often the two agree, and how long each takes.
5. **Read the disagreements** to see which model was right.
6. **Set a bar,** and send the close calls to the LLM until you trust the decision model.

## For your developer

Here is the pattern as code. The decision model makes the first choice. Close calls go to the LLM. This is my sketch, not IBM’s code. Any gain from it in your work is expected, not measured.

```python
PATHS = ["quick action", "answer from search", "hand to specialists"]
BAR = 0.80   # how sure the decision model must be

def first_call(chat, decide, llm_router):
    scores = decide(chat, PATHS)              # a percentage for each path
    path = max(scores, key=scores.get)
    if scores[path] >= BAR:
        return path, "decision model"
    return llm_router(chat, PATHS), "llm"     # close call: the LLM decides

def agreement(held_back, decide, llm_choice):
    same = sum(max(s := decide(c, PATHS), key=s.get) == llm_choice[c] for c in held_back)
    return same / len(held_back)
```

My worked example runs this on made-up help desk messages. It measures agreement, speed and how many calls the bar sends to the LLM. [Subscribe for access](/subscribe/).

## The fine print

- **The source.** A technical note by Abraham Daniels, Kate Soule and Luis Lastras of IBM Research, Dec. 17, 2026. I read it in full.
- **The system.** AskIBM, IBM’s internal assistant. About 20,000 chats a day, open to more than 250,000 employees. Today Claude Sonnet 5 makes the first choice on each turn.
- **The models.** Granite Switch 4.1 8B with three add-ons on one chip. The quick-action and path add-ons were trained from an early version of IBM’s decision add-on on AskIBM data.
- **The 85%.** 1,000 real turns not used in training. It measures agreement with Claude’s answer-or-hand-off call, not correctness.
- **The speed.** A lab test. 3.65 seconds at the median for all three add-ons, against 8.5 seconds for Claude’s call alone.
- **Quick actions.** 69% before training, 87% after. IBM says this is on par with the tool AskIBM uses in production.
- **The second test.** MT-RAG-UN, a public set of 507 conversations. Clarifying questions in 67 of 78 ambiguous ones, against 31 without Granite Switch.
- **Not reported.** Costs, how the disagreements split, and whether AskIBM will switch.
- **Earlier IBM post.** A different IBM study, by different researchers, appeared on this blog on Dec. 3.
- **Other industries.** Amazon, OpenRouter and Sayora figures come from earlier posts.
- **Independence.** Decision Layer, this blog, is not affiliated with IBM or Anthropic.

## One next step

Stop using LLMs alone. Find the choice your assistant makes on every message, and test a decision model on it against your LLM, on real messages.

We show you how. My worked example measures agreement and speed on your own messages. Subscribe below for access.
