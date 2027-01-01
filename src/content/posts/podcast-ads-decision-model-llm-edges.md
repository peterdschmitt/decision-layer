---
title: "A decision model found podcast ads for 97% less. Its developer still kept an LLM"
dek: "Stop using LLMs alone. In a small test, a decision model found podcast ads about as well as a small LLM, for far less. A bigger LLM found more."
kind: Reality check
readMinutes: 8
author: Peter Schmitt
audience: For leaders whose teams review long recordings, calls or documents for the parts that matter
published: 2027-01-01
lastChecked: 2027-01-01
modelVersion: TypeSafe’s Jev as the decision model, with Anthropic’s Claude Haiku 4.5 as the LLM it was tested against, as published by the developer
stats:
  - value: "97%"
    label: "lower cost for the decision model than a small LLM"
  - value: "1"
    label: "false ad, against about seven for the small LLM"
  - value: "4 seconds"
    label: "too early, on average, where its cuts began"
statsNote: "From one developer’s own test on podcast episodes, with the ads marked by a person. The fine print says what the test can and can’t show."
snapshot:
  - label: "Why it matters"
    text: "Many teams pay an LLM to read long recordings and find the parts that matter. Podcast ads are one clear example."
  - label: "What changed"
    text: "A decision model answers one yes-or-no question about each short stretch of a show. An LLM then looks at each ad and can move its edges."
  - label: "Why an LLM alone falls short"
    text: "In the first test, a small LLM cost far more for about the same score. Bigger LLMs scored higher in a wider test, at far higher cost."
  - label: "Why a decision model alone falls short"
    text: "In the first test, its cuts started a few seconds early. In a wider test, it missed more ads than the top LLMs."
  - label: "What we haven’t checked"
    text: "How the two models do together. The developer uses them that way but has not published numbers for it."
sources:
  - title: "MinusPod: Jev benchmark, the yes-or-no test and its checks against overfitting (docs)"
    url: https://minuspod.app/docs/benchmarks/jev/
    grade: Independent reporting
  - title: "MinusPod: how it detects and removes podcast ads, including the LLM reviewer (docs, updated Dec. 31, 2026)"
    url: https://minuspod.app/docs/how-it-works/
    grade: Official docs
  - title: "MinusPod: results for 8 decision models and about 30 LLMs (docs, updated Dec. 26, 2026)"
    url: https://minuspod.app/docs/benchmarks/llm/results/
    grade: Independent reporting
  - title: "MinusPod developer on Hacker News: which model does which job (Dec. 31, 2026)"
    url: https://news.ycombinator.com/item?id=51139388
    grade: Independent reporting
  - title: "MinusPod developer on Hacker News: training their own model before Jev (Dec. 31, 2026)"
    url: https://news.ycombinator.com/item?id=51138524
    grade: Independent reporting
  - title: "Hacker News user hypersoar: a Jev setup with an LLM reviewer, and which part costs more (Dec. 31, 2026)"
    url: https://news.ycombinator.com/item?id=51138922
    grade: Independent reporting
  - title: "TypeSafe docs: Machine learning primer (how TypeSafe trains Jev)"
    url: https://docs.typesafe.ai/introduction/machine-learning-primer.md
    grade: Official docs
---

Stop using LLMs alone. A developer who strips the ads out of podcasts tested a cheaper way, and found where it falls short.

The tool is MinusPod, a free program people run on their own computers. It turns each episode into text, finds the ads and cuts them from the audio. The listener gets the show without the sponsor reads.

Finding the ads is the expensive part. The usual build hands the whole transcript to an LLM. An LLM is a large AI model that reads and writes text. It marks where each ad starts and ends.

That works, but the strongest LLMs cost the most. The LLM also says how sure it is of each ad. But that number is its own guess, with nothing behind it.

So you can’t tell which of its calls to trust. That is an unknown risk.

However, when coupled with a decision model, the LLM looks only at the ads the decision model found.

A decision model is an AI that picks one answer from a fixed list and says how sure it is. Here, TypeSafe’s Jev answers one question about each short stretch of the show: is this an ad?

In the developer’s test, the decision model found the ads about as well as a small LLM. It cost 97% less. But its cuts started a few seconds early. The developer still sends each ad to an LLM, which can move its edges.

### How the ad finding works

The developer publishes under the name ttlequals0. MinusPod is open source, and its test results are public.

**The question.** The transcript is split into short stretches. Jev answers one yes-or-no question about each: is this part of an ad?

**The rules.** Plain code turns those answers into ads. A run of yes answers becomes one ad. If a clip from another show splits one ad break, the code can join the halves.

**The check.** An LLM then looks at each ad the code found. It judges whether the ad is real and can move its start and end. The developer uses Qwen or Claude for this step.

**The cut.** Only then does the audio get cut. Since a recent update, MinusPod requires an LLM for the check. It no longer lets a decision model do it.

### What the test found

The developer ran a small test, with the ads marked by a person. It compared the decision model with Claude Haiku, a small LLM from Anthropic. Haiku was the best LLM on those episodes.

| | The LLM finds the ads | The decision model finds the ads |
| --- | --- | --- |
| Score, out of 1 | 0.91 | 0.91 |
| False ads found, tuned episodes | About seven | One |
| Cost to run | Full price | 97% less |

A perfect score is 1. The score rewards finding every ad. It punishes cutting real show content harder than missing an ad.

**The weak spot.** The decision model’s ads started about 4 seconds too early, on average. So its cuts ate into the show. Its end points were closer to where the ads really ended.

The developer wrote that this should not be read as the decision model beating the LLM. The fair claim, in the developer’s words, is that it was “competitive with Haiku at roughly 3% of the cost.”

### A second test, and a warning

The developer also ran a wider test on more episodes. It asked many decision models and LLMs to find ads the same way.

There, six LLMs scored clearly higher than Jev. The best was Anthropic’s Claude Opus 5.6. Haiku also scored higher this time, though not by a clear margin.

Jev was the best of the decision models, and it cost about 1% as much as Opus. But every decision model missed more ads than the top LLMs. Jev also marked show content as ads about as often as Opus did.

The two tests differ. The wider one used more episodes and the instructions MinusPod uses every day. The developer doesn’t say why the decision model fell behind.

### The decision model

**What it does.** It answers a fixed question with one answer from a fixed list. It gives a percentage for each answer. It writes no explanations.

**How it was trained.** TypeSafe says it trains Jev so its percentages mean what they say. It has not published Jev’s design or training data.

The developer did not train it. [What Jev is, and what it isn’t](/blog/what-jev-is-and-isnt/) covers what is public.

**What the developer set up.** The yes-or-no question, the rules that join answers into ads, and where to cut. The developer had tried training a small model first. On Hacker News, the developer wrote that Jev “blew away any progress I’d made.”

**What still uses an LLM.** Checking each ad and fixing its edges. That is the open-ended part.

### What it means for you

**Money.** The decision model found ads for 97% less than the small LLM. That covers only the step that finds ads. One person on Hacker News who runs a similar setup said the LLM check costs more than the decision model. So the whole setup saves less, and nobody has measured how much.

**Risk.** On the episodes it was tuned on, the decision model marked far fewer false ads than the small LLM. Its percentages let code decide what to cut and what to leave. Its early starts are the risk. An LLM can move each ad’s edges, but no test shows how much that helps.

**Customers.** Listeners get shows without ads. The test did not measure how often they hear a clipped sentence.

**Revenue.** Not measured. MinusPod is a free tool.

**Decision models in other processes**

- **Advertising.** An agency [let a decision model make 81% of its video cuts](/blog/ad-agency-video-takes-decision-model/) in tests.
- **Gaming.** CyberAgent [cut its AI screening bill for voice chat 85%](/blog/cyberagent-voice-chat-safety-decision-model/) with a decision model.
- **News search.** A news search company [cut what its LLM reads 16%](/blog/currents-news-screening-decision-model/) with a decision model.

**The hard questions**

**Is the decision model as good as the LLM?** As good as a small LLM, on episodes held back from tuning. On a wider test, no. Six LLMs scored clearly higher.

**Why not let the decision model do everything?** Its cuts started early in the first test. The developer gives each ad to an LLM that can move its edges. MinusPod now requires an LLM for that step.

**Does the split work better than the LLM alone?** We don’t know. The developer uses it but has not published numbers for it.

**How to make the change in your own process**

I drew these steps from how the developer built and tested MinusPod.

1. Find a job where an LLM reads long material to find the parts that matter.
2. Split the material into short pieces.
3. Ask a decision model one yes-or-no question about each piece.
4. Let plain code join the yes answers into findings.
5. Send each finding to an LLM to check it and fix its edges.
6. Test on material a person has marked, and keep some of it back for a final check.

### For your developer

Here is the pattern as code. The decision model answers one question per piece. Code joins the answers. The LLM checks each finding and fixes its edges.

The bar is the level of sureness you pick in advance. A piece counts as yes only at or above it. This is my sketch, not the developer’s code. Any gain from it in your work is expected, not measured.

```python
BAR, GAP = 0.80, 2          # your bar, and how many "no" pieces may sit inside one finding

def find_spans(pieces, is_match, review):
    spans, start, last = [], None, None
    for i, piece in enumerate(pieces):
        if is_match(piece) >= BAR:          # decision model: chance this piece is a match
            start = i if start is None or i - last > GAP + 1 else start
            last = i
        elif start is not None and i - last > GAP:
            spans.append((start, last))
            start = None
    if start is not None:
        spans.append((start, last))
    checked = [review(pieces, s, e) for s, e in spans]  # LLM: keep, drop or move the edges
    return [span for span in checked if span]
```

MinusPod’s code is public: [ttlequals0/MinusPod on GitHub](https://github.com/ttlequals0/MinusPod), the developer’s repo, not ours. My worked example runs my sketch on a made-up transcript. It shows how to score the split against a person’s marks before you build. [Subscribe for access](/subscribe/).

### The fine print

- **The source.** MinusPod’s public test pages and the developer’s Hacker News comments. I read both. It is one developer’s own test, not a company’s.
- **The models.** TypeSafe’s Jev answered the yes-or-no question. Claude Haiku 4.5 was the LLM in the first test. Claude Opus 5.6 led the wider test.
- **The first test.** It used 14 episodes. Two of them had no ads. The developer tuned the decision model’s settings on these same episodes.
- **The scores.** On episodes held back from tuning, the decision model scored 0.91. The LLM scored 0.91 on all the episodes. On the episodes it was tuned on, the decision model scored 0.96.
- **Tuned run.** The false-ad count and the early starts come from the tuned run.
- **The 97%.** Model costs per episode for the step that finds ads, as the developer reported them. It leaves out the LLM check.
- **A cheaper LLM.** In the wider test, a Qwen LLM cost less than Jev and scored in the same group.
- **Early starts.** In the wider test, Claude Opus 5.6 started its cuts early too. Jev did not.
- **The wider test.** It used 17 episodes with ads, plus a few without. Jev scored 0.79 there. Claude Opus 5.6 scored 0.92.
- **The LLM rule.** MinusPod’s docs say the check has required an LLM since version 2.103.1.
- **The LLM check.** The developer uses it in daily use. Its effect was not part of either test.
- **The user’s comment.** From one Hacker News comment by hypersoar, not checked. It doesn’t say whether that setup is MinusPod.
- **Other industries.** The ad agency, CyberAgent and news search examples come from earlier posts.
- **Independence.** Decision Layer, this blog, is not affiliated with MinusPod, TypeSafe or Anthropic.

### One next step

Stop using LLMs alone. If your team pays an LLM to find the parts of long material that matter, split the job. Let a decision model answer yes or no on each piece, and let the LLM adjust the edges. Then test the pair against the LLM alone.

We show you how. My worked example scores the split against a person’s marks. [Subscribe for access](/subscribe/).
