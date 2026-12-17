---
title: "In a test on past ads, an agency’s decision model made 81% of the keep-or-cut calls"
dek: "Stop using LLMs alone. One agency operator let a decision model choose which video takes to keep. The LLM now reads only the takes the decision model is unsure about."
kind: How-to
readMinutes: 9
author: Peter Schmitt
audience: For leaders whose teams make ads, videos or other creative work with AI
published: 2026-12-17
lastChecked: 2026-12-17
modelVersion: TypeSafe’s Jev decision model with Anthropic’s Claude Opus, as run by Drew Dowd at a performance-creative agency
stats:
  - value: "81%"
    label: "of recording parts the decision model settled on its own"
  - value: "97%"
    label: "of those settled parts it put in the right group"
  - value: "54%"
    label: "score on cutaway shots, so the LLM kept that job"
  - value: "3"
    label: "jobs that failed the test and stayed off it"
statsNote: "All numbers come from one agency operator’s own tests on past ads, with the right answers marked by hand. They were published Dec. 16, 2026."
snapshot:
  - label: "Why it matters"
    text: "A video ad takes many small calls, like which take of a line to keep. An LLM reading every one costs money on every ad."
  - label: "What changed"
    text: "A decision model makes each small call first. The LLM reads only the calls the decision model is unsure about."
  - label: "Why an LLM alone falls short"
    text: "Each call it makes carries an unknown risk. Nobody knows which of its answers to trust."
  - label: "What to do"
    text: "Test each small decision on past work before you trust it. Keep the ones that fail with the LLM."
  - label: "What we haven’t checked"
    text: "It is one person’s report on their own systems. The agency, its costs and its time saved are not public."
sources:
  - title: "Drew Dowd: AI ops systems, including the jev-decisions and video-pipeline folders and the build log (GitHub, Dec. 16, 2026)"
    url: https://github.com/drew3826/ai-ops-systems
    grade: Company report
---

Drew Dowd runs operations at an agency that turns raw phone footage into short video ads. In each recording, a speaker starts a line, stumbles, says “sorry” and starts again. Someone has to decide which take of each line stays in the ad.

At the agency, that someone was an LLM. Anthropic’s Claude Opus read each full transcript. Then it chose the takes.

Stop using LLMs alone. An LLM that reads every word of every recording costs money on every ad. Each call it makes carries an unknown risk, and nobody knows which of its answers to trust.

However, when coupled with a decision model, the LLM reads only what is in doubt. A decision model now decides what happens next to every part of a recording. Opus reads only the parts the decision model is unsure about.

Dowd published the setup and the test results this week. On past ads, the decision model settled 81% of the calls on its own, with no LLM. It put 97% of those in the right group.

## How it works

**The recording.** A transcription service turns the raw video into text, word by word. Code splits the text at each pause into short parts. A part is often one take of one line.

**The decision model’s job.** A decision model is an AI that only makes choices from a fixed list. Here it was Jev, from TypeSafe. Jev reads the whole transcript and puts each part into one of four groups.

The groups are keeper, redone later, false start and aside. An aside is a remark like “one more time.” Only keepers stay in the ad.

**The bar.** Jev also gives a percentage for how sure it is. The bar is how sure Jev must be to decide without the LLM. Dowd set the bar at 70%.

**The LLM’s job.** Parts below the bar go on a short review list. Opus reads only that list and decides those parts. Opus still plans the ad and builds the graphics.

| Job | LLM alone | LLM coupled with a decision model |
| --- | --- | --- |
| Read the full transcript | Opus | The decision model |
| Keep or cut each part | Opus, every part | The decision model, when it clears the bar |
| Decide the unsure parts | Opus | Opus, on a short list |
| Plan and build the ad | Opus | Opus |

## How Dowd tested it

Dowd’s rule is to test each decision on past work before handing it over. In Dowd’s build notes, it reads: “no task is used until it’s tested on past work.”

For takes, the test used 12 past ads. They held 219 parts, each with the right group marked by hand.

With no bar, the decision model put 89% of the parts in the right group.

Jev was sure enough to settle 81% of the parts alone. It put 97% of those in the right group.

The keep-or-cut call was right even more often. Among the parts it settled, it cut one good take and kept one bad one.

Dowd published the stored answers from that test. Anyone can rerun the numbers without paying for Jev.

## Where Dowd said no

Not every test passed, and Dowd published the failures too.

Timing a cut away from the speaker to other footage was right only 54% of the time. Choosing which clip to cut to was right 41% of the time. Both jobs stayed with Opus.

Sorting sales calls into qualified leads also failed. When a caller never mentioned a budget, the decision model took that to mean no budget. Dowd did not use it.

## What it means for you

**Money.** A month-long audit found that Dowd’s main chat with Opus made up 76% of Dowd’s Claude usage. Moving small, repeated work off Opus targets that bill.

**Customers.** A bad take in a finished ad is something the client sees. Among the parts Jev settled in the test, it kept one bad take and cut one good one.

**Revenue.** In my view, a cheaper first cut lets an agency take on more ads with the same team. Dowd did not measure revenue.

**Risk.** The take decision has a tested bar. Below it, the LLM decides. That puts a number on the risk instead of leaving it unknown.

### Decision models in other industries

- **Hiring.** The recruiting company Jack & Jill had a decision model make the first score on every candidate. An LLM read only the shortlist. Screening costs fell 88%. [How Jack & Jill did it](/blog/jack-and-jill-coupled-llm-decision-model/).
- **Security.** Harness had a decision model decide which software connections send data to AI. An LLM wrote explanations only where needed. [How Harness did it](/blog/harness-ai-api-inventory-decision-model/).
- **Legal.** A decision model could sort contract clauses into standard and unusual. An LLM would read only the unusual ones. This is my suggestion, not something Dowd tested.

### The hard questions

**Why did the sales-call job fail?** The choices were worded badly for calls where nobody mentioned money. Dowd’s notes say it needs a set of calls with the right answers marked, and reworded choices.

**Did it slow anything down?** Yes, for a while. For four days, a hard rule forced routine file and video commands off Opus and onto a cheaper model. Edits slowed from minutes to hours, so Dowd dropped the rule and kept the tools.

**Is 97% good enough?** For a first cut, Dowd decided it was. Every finished ad still passes eight automatic checks, such as sound level and lip sync.

### How to make the change in your own process

1. **List the small decisions your LLM makes again and again,** such as keep or cut, which group, or yes or no.
2. **Gather past work with the right answers marked.** Dowd’s take test used about two hundred.
3. **Run the decision model on it.** See how often it is right at each level of certainty.
4. **Set a bar** where it is right often enough for that job.
5. **Send everything below the bar to the LLM.**
6. **Say no to decisions that fail the test.** Keep them with the LLM.
7. **Test again when the decision model gets a new version.**

## For your developer

Here is the pattern as code. The decision model sorts each part of a transcript. Parts below the bar go to the LLM. This is my sketch, not Dowd’s code, so what it would save is expected, not measured.

```python
GROUPS = ["keeper", "redone_later", "false_start", "aside"]
BAR = 0.70   # act on the decision model's call alone only at this certainty

def plan_takes(parts, decide, llm_decide):
    keep, cut, unsure = [], [], []
    for part in parts:
        group, sure = decide(part, parts, GROUPS) # the decision model sees the whole transcript
        if sure < BAR:
            unsure.append(part)
        elif group == "keeper":
            keep.append(part)
        else:
            cut.append(part)
    keep += llm_decide(unsure)                    # the LLM reads only the unsure parts
    return keep, cut
```

My worked example runs this on made-up transcripts with the answers marked. It also tests each decision on past work first, and refuses a decision that misses its target. [Subscribe for access](/subscribe/). Dowd’s own code is public at [github.com/drew3826/ai-ops-systems](https://github.com/drew3826/ai-ops-systems), labelled as Dowd’s work. It includes the test tool and the stored answers.

## The fine print

- **The source.** Drew Dowd’s public “AI ops systems” repository, published Dec. 16, 2026: the main readme, the jev-decisions and video-pipeline readmes, the notes on which model does which job, a task file and the build log. Dowd also describes the systems at drewdowd.com. I read all of them.
- **Who.** Dowd runs operations at a performance-creative agency that is not named. Client names in the code are made up.
- **Status.** In production. The first tested decisions date from Oct. 21, 2026, and the decision model went into the agency’s daily work on Nov. 6.
- **The models.** TypeSafe’s Jev, version jev-1.13.0, as the decision model. Anthropic’s Claude Opus plans, builds and decides the unsure takes. Claude Sonnet fixes and reviews, and Claude Haiku runs file jobs. Claude Code wrote most of the code to Dowd’s direction.
- **The take test.** 219 parts from 12 past ads, run Oct. 21, 2026. With no bar, 89% in the right group. At the 70% bar, 177 parts settled, which is 81%, and 97% of those were right. At a 95% bar, 51% settled and all were right.
- **Keep or cut.** At the 70% bar, one good take was cut and one bad take was kept. The task file puts keep-or-cut at 99% for the settled parts.
- **Before and after.** A separate measure: Dowd’s notes say Jev’s take plan matched Opus’s own cuts on 97% of words. It used the same 12 ads, not a fresh set, and no error rate for Opus alone was published.
- **Other tests.** Landing-page industry, 97% on 30 pages. Search keyword intent, 98% on the 60% it was sure of, out of 283 keywords, with the bar tuned on the same set. Client notes sent to the right fixer, 92% when sure, advice only. Ad opening type, 62%, used only as a second opinion.
- **Refused.** Cutaway timing 54%. Clip choice 41%. Qualified sales calls, about 15 of 85 wrong.
- **Claims.** Jev also flags script sentences that claim something about income, health or price. A person decides each flag.
- **Claim test.** 207 sentences from 73 past ads. The flag caught 87 of 92 lines that needed checking. The misses were softer, implied claims.
- **Money and time.** Dowd published no totals for money or time saved. The audit covered one month. It also found about half of Opus’s video spend went to routine file and video commands.
- **Speed.** The forced rule ran from Nov. 6 to Nov. 10, 2026, and sent routine commands to cheaper models. Dowd’s build log says it slowed edits from about 20 minutes to hours. The split is now guidance.
- **Checks.** The eight automatic checks on each finished ad, such as black frames, loudness and lip sync, are listed in Dowd’s main readme.
- **Rerun.** The take test’s stored answers are in the repository, with a replay command that makes no model call.
- **Limits.** It is one person’s report on their own systems. For keyword intent and ad opening type, one person marked the answers. Two runs of Claude Sonnet marked the landing-page checks. Some smaller tasks in use were never tested and fall back to the old way when unsure. The bar holds for that model version only. Jev leans toward the first option listed, so Dowd tests with the options shuffled.
- **Other industries.** Jack & Jill and Harness figures come from their own reports, covered in my earlier posts. The legal idea is mine.
- **Independence.** Decision Layer, this blog, is not affiliated with Dowd, the agency, TypeSafe, Anthropic, Jack & Jill or Harness.

## One next step

An agency operator let a decision model make the first call on every part of a video recording. The LLM reads only the unsure ones. Three jobs failed the test, so Dowd never handed them over. Look for the small calls your LLM makes again and again, and test them the same way.

My worked example shows how to test a decision on past work, set the bar and send the rest to an LLM. Subscribe below for access.
