---
title: "How CyberAgent cut its AI screening bill for voice chat 85% with a decision model"
dek: "Stop using LLMs alone. CyberAgent’s LLM wrote a reason for every remark in a social app’s voice chat. Now a decision model decides which remarks move on."
kind: Worked example
readMinutes: 9
author: Peter Schmitt
audience: For leaders whose teams screen large volumes of messages, calls or posts with AI
published: 2026-12-18
lastChecked: 2026-12-18
modelVersion: Microsoft-Decision-1, in public preview, with OpenAI’s gpt-5-mini as the old first stage, as run by CyberAgent for Pigg Party
stats:
  - value: "85%"
    label: "less spent on AI screening of voice chat"
  - value: "98.8%"
    label: "less spent on the first stage alone"
  - value: "About 3x"
    label: "as much spent on the two later LLM stages"
  - value: "991"
    label: "remarks marked by moderators, used to test it first"
statsNote: "Costs come from CyberAgent’s own cloud bills, as shares of the old bill. The test used remarks its moderators had already marked. CyberAgent published the bills and the test this month."
snapshot:
  - label: "Why it matters"
    text: "Pigg Party’s voice chat produces hundreds of thousands of hours of speech a month. Screening it with an LLM put most of the cost on the first stage."
  - label: "What changed"
    text: "A decision model, Microsoft-Decision-1, now makes the first call on every remark. It answers two fixed questions and decides what moves on. LLMs write the reasons later."
  - label: "Why an LLM alone falls short"
    text: "The old first stage wrote a verdict and a reason for every remark. The later stages wrote their own reasons anyway, and each verdict carried an unknown risk."
  - label: "What to do"
    text: "Find the step where your LLM writes when it only needs to choose. Test a decision model there on cases your people already marked."
  - label: "What we haven’t checked"
    text: "It is CyberAgent’s own account. It gives no exact catch rate, no amounts in yen and no reason the later costs rose."
sources:
  - title: "CyberAgent Developers Blog: how Pigg Party added Microsoft-Decision-1 to its AI voice screen and cut costs 85% (in Japanese, Dec. 4, 2026)"
    url: https://developers.cyberagent.co.jp/blog/archives/67482/
    grade: Company report
  - title: "CyberAgent Developers Blog: how Pigg Party screens hundreds of thousands of hours of voice with LLMs around the clock (in Japanese, Aug. 27, 2026)"
    url: https://developers.cyberagent.co.jp/blog/archives/65422/
    grade: Company report
---

CyberAgent took the first call on its voice chat away from an LLM. It gave that call to a decision model. Its AI screening bill fell 85%.

The app is Pigg Party, a Japanese social app where people meet as avatars. Many of its users talk in voice chat rooms.

Some of what they say breaks the rules. One user asks another for a contact on a calling app. Another invites someone to meet in person. CyberAgent has to find those remarks in hundreds of thousands of hours of speech a month.

The company built an AI screen with three stages. Speech is turned into text, and an LLM reads each remark first. Two more LLM stages take a closer look at anything flagged. People on the moderation team make every final call.

The first LLM, OpenAI’s gpt-5-mini, did more than it needed to. For every remark, it wrote a verdict, a reason and the words at issue. All that writing made the first stage about 96% of the AI bill.

Yet the first stage had one job. It decided whether a remark went on to the next stage. The later LLMs wrote their own reasons anyway.

Stop using LLMs alone. An LLM asked to choose still writes, and you pay for every word. In my view, each written verdict also carries an unknown risk. The LLM gives no sign of which verdicts to trust.

However, when coupled with a decision model, the LLMs write only where it counts. CyberAgent replaced the first LLM with Microsoft-Decision-1, a decision model from Microsoft. It now decides what happens next to each remark. The LLMs in the later stages still write the reasons.

CyberAgent’s engineers described the change this month on the company’s developer blog.

## How it works

**The remark.** The system trims silence from each recording. Then it turns samples of the speech into text. A remark is a short stretch of that speech.

**The decision model’s job.** A decision model is an AI that only makes choices from a fixed list. It does not write. In CyberAgent’s example, it answers two questions about each remark.

The first is yes or no. Does the remark invite people to swap personal details or contacts? The second picks a type: personal details, meeting up, other or none.

**What happens next.** Remarks the decision model flags go on to the second stage. The rest go no further. If Microsoft’s model returns an error, the old LLM answers instead.

**The LLMs’ job.** The second and third stages re-read flagged remarks in context. They weed out false alarms and write the reason for each one that is left. A person then listens to the audio and decides.

| Job | Before | After |
| --- | --- | --- |
| First look at every remark | gpt-5-mini, writing a verdict and a reason | The decision model, answering two questions |
| Decide which remarks move on | gpt-5-mini | The decision model |
| Re-read flagged remarks and write reasons | Two later LLM stages | Two later LLM stages |
| Final call on a violation | The moderation team | The moderation team |

## How CyberAgent tested it

A remark the first stage lets go never reaches the later stages or a person. So the team checked for misses before the switch.

They used 991 remarks the moderators had already marked as fine or as a violation. They ran the decision model with the same settings as production.

It caught real violations about as often as the old LLM did. It also sent 8% fewer remarks to the second stage than the old LLM did.

On that result, the team put it into production.

Microsoft-Decision-1 also answers fast. Its typical answer comes back in about a third of a second.

## The twist

The test pointed to less work for the later stages. Live, their costs went up instead.

On CyberAgent’s cloud bills, the first stage’s cost fell 98.8%. But the second stage cost about three times as much as before.

The third stage cost almost four times as much. Together, the later stages had been under 5% of the old bill.

Now they come to about 14% of it.

The total still fell 85%. So CyberAgent kept the decision model.

CyberAgent did not explain the rise. My reading is that spending moved from the step that only sorts to the steps that read and explain. That is where an LLM earns its cost. It is my guess, not something CyberAgent measured.

## What it means for you

**Money.** The AI screening bill fell 85%. Most of the old bill came from a stage that only had to choose.

**Speed.** The first stage now answers in well under a second. On a live chat, that means a flagged remark reaches the later stages sooner.

**Customers.** On a social app, a missed contact swap can put a user at risk. CyberAgent tested for misses before it switched. In my view, that is the right order.

**Risk.** A fixed answer can be counted against what people already marked. CyberAgent ran both models on the same marked remarks and counted the misses before going live. Microsoft also advises testing on real cases how sure Microsoft-Decision-1 is.

**Coverage.** CyberAgent’s earlier post says it screens samples of each recording, not every second, to hold down cost. In my view, a cheaper first stage leaves room to screen more of it.

### Decision models in other industries

- **Hiring.** The recruiting company Jack & Jill had a decision model make the first score on every candidate. An LLM read only the shortlist. Screening costs fell 88%. [How Jack & Jill did it](/blog/jack-and-jill-coupled-llm-decision-model/).
- **Security.** Harness had a decision model decide which software connections send data to AI. An LLM wrote explanations only where needed. [How Harness did it](/blog/harness-ai-api-inventory-decision-model/).
- **Customer support.** A decision model could decide which customer emails need a person today. An LLM would draft replies only for those. This is my suggestion, not something CyberAgent tested.

### The hard questions

**Why not just ask the LLM for a shorter answer?** CyberAgent did not say whether it tried. The written output was 87% of the first stage’s cost, so the team chose a decision model, which does not write at all. The text sent to it is also about a ninth of what it was.

**Did the decision model miss more violations?** In the test, it caught about as many as the old LLM. The exact rates are not public.

**Is it safe to rely on a preview?** Microsoft-Decision-1 is in public preview. CyberAgent set the old LLM to take over when it fails. It also told readers to check the preview terms.

**Why do people still make the final call?** CyberAgent’s earlier post tested its last LLM stage on past cases. That stage caught about 84% of the real violations. So a person decides every remark the AI flags.

### How to make the change in your own process

1. **Find the step where your LLM writes but only needs to choose.**
2. **Write that choice as one or two fixed questions.**
3. **Gather past cases your people already marked.** CyberAgent used 991.
4. **Run the decision model on them with production settings.** Count the misses and how many cases it sends on.
5. **Keep the old LLM ready** in case the decision model fails.
6. **After launch, watch the whole bill,** not just the step you changed.

## For your developer

Here is the pattern as code. The decision model answers two fixed questions about each remark. A remark moves on if it looks like a violation, if it names any type of harm or if the decision model is unsure. The bar is how sure the decision model must be before a “no” stops a remark. CyberAgent did not describe a bar. I added one so that unsure remarks move on. This is my sketch, not CyberAgent’s code, so what it would save is expected, not measured.

```python
QUESTIONS = {
    "invites_contact_swap": ["yes", "no"],
    "type": ["personal_details", "meeting_up", "other", "none"],
}
BAR = 0.80   # a "no" stops a remark only at this certainty

def first_screen(remarks, decide, old_llm):
    send_on = []
    for remark in remarks:
        try:
            answer, sure = decide(remark, QUESTIONS)  # chooses from the lists, writes nothing
        except Exception:
            answer, sure = old_llm(remark), 1.0       # the old LLM steps in if it fails
        if answer["invites_contact_swap"] == "yes" or answer["type"] != "none" or sure < BAR:
            send_on.append((remark, answer["type"]))  # later LLM stages write the reason
    return send_on
```

My worked example runs this on made-up remarks with the answers marked. It counts the misses and the remarks sent on, then compares them with the old first stage. [Subscribe for access](/subscribe/).

## The fine print

- **The sources.** Two posts on the CyberAgent Developers Blog, both in Japanese. The first, by Lee Yunsu, Hotaka Matsuoka, okashuhei and Takara Hamaguchi, is dated Dec. 4, 2026, as day two of the company’s Advent Calendar. The second, by the same team, describes the system and is dated Aug. 27, 2026. Translations are mine.
- **Who.** CyberAgent’s AI operations office and the Pigg Party team. Pigg Party is an avatar social app that opened in 2015. More than 10 million people have signed up, by CyberAgent’s count.
- **Advice.** CyberAgent cites Microsoft’s advice to test on real data and to check how sure the model is.
- **Status.** In production. CyberAgent says it is keeping the decision model.
- **The models.** Microsoft-Decision-1, in public preview on Microsoft Foundry. CyberAgent chose it because the job is text only, the cost is low and it runs in the company’s existing Microsoft Azure setup. OpenAI’s gpt-5-mini was the old first stage. The posts do not name the models in the later stages.
- **The questions.** CyberAgent gives the two questions as an example of what the first stage asks. The app’s rules also ban insults, which the example does not cover.
- **The test.** 991 remarks the moderators had marked as fine or a violation, run with production settings. The catch rate was “about the same” as gpt-5-mini. CyberAgent did not say how many of the 991 were violations. The decision model sent 8% fewer remarks to the second stage.
- **Per remark.** Before, the first stage was about 96% of the AI judging cost, and 87% of that was the written output. Text sent in fell to about 11% of before. Cost fell to about 1.8% of before. Typical time fell from about 8.3 seconds to about 0.3 seconds. The decision model writes no text. These per-remark figures are for the same volume. The live bills show a slightly bigger drop for the first stage.
- **The bills.** As shares of the old total: first stage 95.5% before and 1.2% after. Second stage 4.2% before and 12.8% after. Third stage 0.3% before and 1.2% after. Total 15.2% of before, which is 85% less. The 98.8% first-stage drop is CyberAgent’s own figure, from bills before rounding. The bills cover the AI judging stages only. Turning speech into text and the moderators’ time are not in them.
- **Scale.** The earlier post puts the speech at hundreds of thousands of hours a month. Trimming silence, sampling and speeding up the audio cut up to about 90% of it before it is turned into text.
- **The earlier change.** Moving from one LLM to three stages cut LLM cost about 72%, by that post’s account. It cut the remarks people had to review by about 72.5%. The last stage caught 83.78% of real violations in a held-back test. Those figures come from different periods, not one controlled test.
- **What’s missing.** The exact catch rate, the number of remarks, amounts in yen, why the later costs rose and which models run the later stages.
- **Other industries.** Jack & Jill and Harness figures come from their own reports, covered in my earlier posts. The support idea is mine.
- **Independence.** Decision Layer, this blog, is not affiliated with CyberAgent, Microsoft, OpenAI, Jack & Jill or Harness.

## One next step

CyberAgent’s first LLM wrote a reason for every remark, though the later stages wrote their own anyway. A decision model now decides which remarks move on. The LLMs explain only what is left, and people still make the final call. Look for the step in your own process where an LLM writes when it only needs to choose.

My worked example shows how to test that swap on cases your people already marked. Subscribe below for access.
