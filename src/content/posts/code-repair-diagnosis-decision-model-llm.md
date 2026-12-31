---
title: "How moving bug diagnosis from an LLM to a decision model cut AI repair costs 55%"
dek: "Stop using LLMs alone. In a university test, a decision model named each bug and an LLM wrote the fix. That cost 55% less than the LLM doing both jobs."
kind: Comparison
readMinutes: 8
author: Peter Schmitt
audience: For leaders whose teams use AI to fix things, from software bugs to IT tickets to data errors
published: 2026-12-31
lastChecked: 2026-12-31
modelVersion: TypeSafe’s Jev 1.13 as the decision model and OpenAI’s GPT-4o as the LLM, as published by the researchers
stats:
  - value: "55%"
    label: "lower AI cost than the LLM naming and fixing bugs"
  - value: "68%"
    label: "less time per program than the LLM naming bugs"
  - value: "10%"
    label: "lower AI cost than the LLM fixing without a diagnosis"
statsNote: "From a university test on programs with bugs planted on purpose. The test compared three setups. In one, the LLM named the bug and fixed it. In another, a decision model named the bug and the LLM fixed it. In the last, the LLM skipped naming the bug and went straight to the fix. All of them fixed about the same number of programs. The fine print says what the test can and can’t show."
snapshot:
  - label: "Why it matters"
    text: "Teams now let AI fix things. Many repair tools ask one LLM to work out what broke and then to fix it."
  - label: "What changed"
    text: "TypeSafe’s Jev, a decision model, named the most likely bug from a fixed list. OpenAI’s GPT-4o only wrote the fix."
  - label: "Why an LLM alone falls short"
    text: "The LLM wrote its diagnosis as text, with no sign of how likely it was to be right. Letting the LLM name the bug cost the most and took the longest of the three setups."
  - label: "What to do"
    text: "Split the repair job in two. Give the diagnosis to a decision model and the fix to the LLM."
  - label: "What we haven’t checked"
    text: "How the split does on real bugs in everyday business software. This test used a new kind of program."
sources:
  - title: "Slim, Hamieh, Kotaich, Ghosn, Chehimi and Mohanna: QuRepair, diagnosis-guided LLM repair for quantum software (arXiv, Dec. 29, 2026)"
    url: https://arxiv.org/abs/2612.47351
    grade: Independent reporting
  - title: "QuRepair code and results (GitHub, JawadKotaichh/qurepair)"
    url: https://github.com/JawadKotaichh/qurepair
    grade: Independent reporting
---

Stop using LLMs alone. This week, a team at the American University of Beirut published a test of one way to do that. They split a repair job between an LLM and a decision model.

The job was fixing broken programs. The programs were written for quantum computers, a new kind of machine. Their bugs are hard to spot. A program can run without an error and still give the wrong answer.

Every earlier repair method the team tested hands the whole job to an LLM. An LLM is a large AI model that reads and writes text. Here it was OpenAI’s GPT-4o.

The LLM works out what broke. Then it writes the fix.

It writes its diagnosis as text. Nothing tells a team how likely that diagnosis is to be right. That is an unknown risk.

However, when coupled with a decision model, the LLM only does the part it is good at.

A decision model is an AI that picks one answer from a fixed list and says how sure it is. Here, TypeSafe’s Jev named the most likely bug. GPT-4o then wrote the fix.

The coupled setup fixed about as many programs as the LLM doing both jobs. It cost 55% less to run.

### How the repair works

The team is six researchers at the American University of Beirut. Ali Slim is the first author. They posted their paper on Dec. 29. Its listing says it was accepted at ICLR, a major AI conference that reviews papers before accepting them.

**The clues.** First, plain software tools gather clues about each broken program.

One tool flags code that breaks the rules of the language. Another lists the commands the program uses. A third checks the program against known rules of quantum computing.

**The diagnosis.** TypeSafe’s Jev, a decision model, reads the program and the clues. It picks the most likely bug type from a fixed list. It says how sure it is and writes no explanation.

**The fix.** GPT-4o reads the program, the clues and the diagnosis. It writes a full corrected program.

**The check.** Code runs the corrected program on a simulator. If the result is wrong, the LLM gets the error and tries again. It gets five tries in all.

### The comparison

The team ran the same 608 broken programs through each setup. Every setup used GPT-4o to write the fixes. Only the diagnosis step changed.

| | LLM names the bug | Decision model names the bug |
| --- | --- | --- |
| Programs fixed, out of 608 | 358 | 382 |
| Cost to run the AI | Full price | 55% less |
| Average time per program | Full time | 68% less |

The decision model setup fixed 24 more programs than the setup where the LLM named the bug. Nobody checked whether that gap was luck. So I count it as a tie on fixes. On cost and time, the decision model setup won clearly.

The team also tried a third setup. The LLM skipped naming the bug and went straight to the fix, with the same clues. It fixed 370 programs, about the same as the other two. It cost about half as much as the LLM naming the bug.

So most of the saving comes from not having the LLM write a diagnosis at all. The decision model adds a smaller saving on top. The decision model setup still cost 10% less than skipping the diagnosis. It also took about a quarter less time per program than skipping it.

### How the test was run

**The bugs were planted.** The team took working programs and broke each one on purpose. Each came in versions for four quantum software kits. That made 608 broken programs in all.

**The bugs were checked.** A planted bug was kept only if it really changed what the program did.

**A fix had to work.** It had to run and give the same results as the original program. Looking right was not enough.

**Real bugs too.** The team also tried the full setup on a small set of real bugs reported by programmers. It fixed a few more than the best earlier method.

### The decision model

**What it does.** It answers a fixed question with one answer from a fixed list. It gives a percentage for each answer. It writes no explanations.

**How it was trained.** TypeSafe says it trains Jev so its percentages mean what they say. It has not published Jev’s design or training data.

The Beirut team did not train it. [What Jev is, and what it isn’t](/blog/what-jev-is-and-isnt/) covers what is public.

**What the team set up.** A fixed list of bug types, and the clues to read. The rules of quantum computing mattered most. Removing them hurt fixes more than removing any other clue.

**What still uses an LLM.** Writing the fix. That is the open-ended part.

### What it means for you

**Money.** The coupled setup cost 55% less to run than the LLM naming each bug.

**Time.** Each program took 68% less time than when the LLM named the bug.

**Risk.** Every fix still had to pass a run before it counted. The decision model’s answer also comes with a percentage. A team can set a bar for acting on it. This test did not measure that.

**Customers.** Not measured. Faster repairs should mean shorter waits, but the test did not check that.

**Revenue.** Not measured. The test was about fixes, cost and time.

**Decision models in other processes**

- **Database alerts.** pgEdge [cut the cost of each database alert call 98%](/blog/pgedge-database-alerts-decision-model/) with a decision model.
- **Agent conversations.** At Judgment Labs, [an LLM writes code to pull out the lines that matter, and a decision model answers](/blog/judgment-labs-decision-model-agent-conversations/) questions about each conversation.
- **Internal tickets.** Amazon [cut the cost of sorting internal tickets 98%](/blog/amazon-ticket-labels-decision-model/) with a decision model.

**The hard questions**

**Did the decision model fix more programs?** Not proven. It fixed 24 more than the setup where the LLM named the bug. The fine print says why I count that as a tie.

**Is quantum code too far from my business?** Maybe. The split is the lesson, not the code. Naming the fault from a fixed list fits IT tickets, data errors and claims as well.

**Why not skip the diagnosis?** It nearly works. The LLM fixing with no diagnosis fixed about as many programs as the decision model setup. The decision model setup was still cheaper and faster, and its answer is a fixed type a team can count.

**Would a stronger LLM change the answer?** We don’t know. The team never let a stronger LLM name the bug.

They did try stronger LLMs for writing the fix, with the decision model still naming the bug. Those setups fixed more programs.

**How to make the change in your own process**

I drew these steps from how the Beirut team built and tested the setup.

1. Find a repair job your team asks an LLM to do from start to finish.
2. Write down the kinds of fault you see most, as a fixed list.
3. Gather the clues your tools already produce, such as error messages and logs.
4. Ask a decision model to pick the most likely fault from your list.
5. Give the LLM the fault and the clues, and let it write the fix.
6. Count a fix only when it passes a real check. Compare against the LLM doing both jobs, and against the LLM fixing with no diagnosis.

### For your developer

Here is the pattern as code. The decision model names the fault and says how sure it is. The LLM writes the fix, and code checks it and loops.

The bar is the level of sureness you pick in advance. Below it, the LLM fixes from the clues alone. This is my sketch, not the team’s code. Any gain from it in your work is expected, not measured.

```python
FAULTS = ["wrong_command", "wrong_order", "missing_step", "wrong_value", "other"]
BAR = 0.60                                       # your bar: how sure is sure enough

def repair(item, gather_clues, decide, write_fix, passes, tries=5):
    history, named = [], None
    for _ in range(tries):
        clues = gather_clues(item) + history     # plain tools, plus past failures
        fault, sure = decide(item, clues, FAULTS)  # decision model: one fault, 0 to 1
        named = fault if sure >= BAR else None   # below the bar: fix from clues alone
        fix = write_fix(item, clues, named)      # LLM writes only the fix
        ok, error = passes(fix)                  # code runs it and compares results
        if ok:
            return fix, named
        item, history = fix, history + [error]   # next try starts from the new version
    return None, named                           # not fixed in five tries
```

The team’s code is public: [JawadKotaichh/qurepair on GitHub](https://github.com/JawadKotaichh/qurepair), the researchers’ repo, not ours. My worked example runs my sketch on made-up repair jobs. It shows how to compare the split against the LLM doing both jobs before you build. [Subscribe for access](/subscribe/).

### The fine print

- **The source.** The team’s paper and public code. I read the paper. Its arXiv listing and code page say it was accepted at ICLR 2027. I have not confirmed that with the conference.
- **The models.** Jev 1.13 named the bugs. GPT-4o wrote every fix, at the same settings, in every setup.
- **The bugs.** Planted on purpose, not found in the wild. The team says this trades realism for control.
- **The 55%.** AI costs as the team recorded them, against the LLM naming the bug.
- **The 68%.** Average time per program, from start to finish, against the same setup.
- **The 10%.** AI cost against the LLM fixing with no diagnosis, as the team reported it. The team also reported about a quarter less time per program.
- **What was left.** Even the decision model setup left about 37% of programs unfixed.
- **The 24 extra fixes.** The decision model setup fixed 382. Each setup ran once, and this gap was not tested for chance. So I count it as a tie.
- **No diagnosis step.** It fixed 370. The team found the gap between this setup and the decision model setup could be chance.
- **The real bugs.** Only 29, all for a single toolkit. The decision model setup fixed a few more than the best earlier method. The team calls that margin too small to be conclusive. That result compares the decision model setup with an earlier method, not with the LLM naming the bug.
- **What counts as fixed.** The program had to give the right results on a simulator. Some deeper errors may not show up that way.
- **Other industries.** The pgEdge, Judgment Labs and Amazon examples come from earlier posts.
- **Independence.** Decision Layer, this blog, is not affiliated with the American University of Beirut, TypeSafe or OpenAI.

### One next step

Stop using LLMs alone. If your team asks an LLM to work out what broke and then fix it, split the job. Let a decision model name the fault, and let the LLM write the fix.

We show you how. My worked example compares the split with the LLM doing both jobs. [Subscribe for access](/subscribe/).
