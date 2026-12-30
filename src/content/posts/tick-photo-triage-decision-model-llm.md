---
title: "How coupling an LLM with a decision model cut AI costs 56% in a tick-photo test"
dek: "Stop using LLMs alone. A decision model cleared easy tick photos only when its two checks agreed. An LLM saw just the doubtful ones. No blacklegged tick slipped through."
kind: Explainer
readMinutes: 8
author: Peter Schmitt
audience: For leaders whose teams sort large queues of photos, documents or requests before an expert looks
published: 2026-12-30
lastChecked: 2026-12-30
modelVersion: Cloudflare’s Clef 2 as the decision model and Anthropic’s Claude Opus 5.6 as the LLM, as published by the tester
stats:
  - value: "56%"
    label: "lower AI cost than the LLM on every photo"
  - value: "0"
    label: "blacklegged ticks wrongly cleared, the same as the LLM"
  - value: "3 in 4"
    label: "photos never sent to the LLM"
statsNote: "One tester ran the test on 700 public photos. The pass marks were published before it started. At eTick’s size, the yearly model saving is small. The stronger case is in big queues where expert time is costly. The fine print says what the test can and can’t show."
snapshot:
  - label: "Why it matters"
    text: "Experts in Canada sort tens of thousands of tick photos a year. Most show a tick that can’t pass Lyme disease to people."
  - label: "What changed"
    text: "A decision model took the first look. It cleared a photo only when two different checks agreed. An LLM saw only the doubtful ones."
  - label: "Why an LLM alone falls short"
    text: "The LLM on every photo worked, but it cost more than twice as much. Its answers came as words, with no number for how sure it was."
  - label: "What to do"
    text: "Let a decision model clear the routine items when two checks agree. Pay for the LLM only on the doubtful ones."
  - label: "What we haven’t checked"
    text: "How the coupled setup does on a real queue. eTick, the Canadian service, did not take part."
sources:
  - title: "Hugues Clouâtre: Clef 2 and Claude Opus, an LLM cascade at 44% of the cost (Dec. 29, 2026, updated Dec. 30)"
    url: https://clouatre.ca/posts/tick-photo-triage/
    grade: Independent reporting
  - title: "Clouâtre: Tick Photo Triage Exhibit, protocols, photo lists and every answer (GitHub)"
    url: https://github.com/clouatre-labs/tick-triage-exhibit
    grade: Independent reporting
  - title: "Clabaut, Bouffard and Savage: AI to help identify ticks from crowdsourced photos on eTick (Insects, 2025)"
    url: https://doi.org/10.3390/insects16080813
    grade: Independent reporting
---

Stop using LLMs alone. This week Hugues Clouâtre, a technology executive, tested a decision model coupled with an LLM, in public. The LLM saw about one photo in four. The bill fell by more than half.

The job is sorting photos of ticks. People in Canada send them to eTick, a service where trained staff identify the tick. That team reviews more than 30,000 submissions a year.

The species decides what happens next. The blacklegged tick can carry Lyme disease. The American dog tick cannot pass Lyme disease to people. Dog ticks and their close relatives show up in most of the photos eTick receives.

The obvious build is to hand every photo to an LLM. An LLM is a large AI model that reads text and looks at images. Here it was Anthropic’s Claude Opus 5.6.

The tester tried that too. It worked, but it cost more than twice as much.

The LLM made no dangerous mistake in this test. But its answers came as words, with no number for how sure it was. In my view, an LLM used alone on a real queue is an unknown risk.

However, when coupled with a decision model, the LLM only sees the photos that need it.

A decision model is an AI that picks one answer from a fixed list and says how sure it is. Here, it took the first look at every photo. It cleared a photo only when it said dog tick in two different ways. Cleared means ruled out as a blacklegged tick.

The doubtful photos went to the LLM. I’ll call this the coupled setup. It cost 56% less to run than the LLM alone. Like the LLM alone, it wrongly cleared no blacklegged tick.

### How the sorting works

The tester is Hugues Clouâtre, a field chief technology officer at the software firm 3Pillar Global. Clouâtre ran the test independently and posted the results on a personal blog this week.

The test used 700 new photos from iNaturalist, a public site where people post and name the wildlife they see. Half came from Canada. Neither eTick nor iNaturalist took part.

**Check one, the markings.** Cloudflare’s Clef 2, a decision model, looks at nine close-ups of each tick. It picks the clearest and answers one question. Does the hard plate behind the head, called the shield, have pale marks, as a dog tick’s does?

**Check two, the examples.** A free tool crops the photo down to the tick. Clef 2 then compares it with example photos of both species, already named.

**The decision.** If both of Clef 2’s checks say dog tick, the photo is cleared. If Clef 2 gives a very low chance of a dog tick, the photo goes straight to a person. Everything in between goes to the LLM.

**The LLM.** Anthropic’s Claude Opus 5.6 looks at the doubtful photos. It can answer dog tick, blacklegged or unsure. Anything it doesn’t clear goes to a person.

Fixed rules in code, set before the test, turn the decision model’s scores into a next step. The LLM sees a photo only when those rules send it one.

### The comparison

Clouâtre ran the same 700 photos through each setup. Each setup was priced by what the models cost to run.

| | The LLM on every photo | Decision model first, LLM on doubtful photos |
| --- | --- | --- |
| Blacklegged ticks wrongly cleared | None | None |
| Dog ticks cleared, out of 300 | 283 | 278 |
| Photos the LLM looked at | All of them | About one in four |
| Cost to run the models | Full price | 56% less |

The coupled setup did not beat the LLM alone. It cleared five fewer dog ticks. But it matched the LLM on blacklegged ticks for less than half the cost.

### How the test was run

**The pass marks came first.** Before any photo was judged, Clouâtre published limits. Fewer than 2.5% of blacklegged ticks could be wrongly cleared. The cost had to stay under half of the LLM alone.

A third limit said the coupled setup had to clear nearly as many dog ticks as the LLM alone. All three limits passed.

**The photos were fresh.** None of the 700 photos had been used to build the setup. Each came from a different photographer.

**The failures are public.** In an earlier round, a cheaper version of the whole setup wrongly cleared 3 blacklegged ticks. Clouâtre dropped that version.

**Why two checks.** In the final test, check one alone would have cleared 3 blacklegged ticks. All three showed glare on the shield, Clouâtre reports. The decision model’s second check stopped all three.

### The decision model

**What it does.** It answers fixed questions about a photo. It gives a percentage for each possible answer. It writes no explanations.

**How it was trained.** Clouâtre’s write-up does not say how Clef 2 was trained. Clouâtre did not train it.

**What Clouâtre set up.** Plain wording for each answer. The yes answer describes pale marks on males, females and swollen ticks. The no answer describes a plain shield, glare or a shield out of view.

**What the tuning showed.** Rewriting both answers helped. Rewriting only one did nothing.

**What still uses an LLM.** The doubtful photos.

### What it means for you

**Money.** The coupled setup cost 56% less to run than the LLM on every photo.

**Time.** Compared with no AI at all, the gain is expert time. The coupled setup cleared 278 dog-tick photos before a person saw them. Compared with the LLM alone, the gain is money, not expert time. The LLM alone cleared five more photos.

**Risk.** A wrong clearance is the costly mistake. The decision model clears a photo only when its two checks agree. The LLM clears a doubtful photo only when it answers dog tick. Together they cleared no blacklegged tick.

**Customers.** Faster answers for the people who send photos, if the experts spend their time on the hard ones. Not measured.

**Revenue.** Not measured. The test was about cost and safety, not sales.

**Decision models in other processes**

- **Insurance.** A worked example shows a decision model [sorting first notice of loss reports](/blog/claims-intake-labels-not-essays/) with four narrow questions.
- **Hospitals.** At Mass General Brigham and MIT, [an LLM wrote the questions and a decision model answered them](/blog/clinical-trial-screening-decision-model/) for every patient.
- **Gaming.** CyberAgent [cut its AI screening bill for voice chat 85%](/blog/cyberagent-voice-chat-safety-decision-model/) with a decision model.

**The hard questions**

**Is the saving worth building?** Not on model cost alone at eTick’s volume. Clouâtre puts the model saving there at about $130 a year.

Clouâtre sees the business case in expert time, in queues where most items are routine. For very large, stable queues, Clouâtre points to training a dedicated model, as the eTick researchers did.

**Could two checks fail together?** Yes. They are the same model asked two ways, and their scores move together. Clouâtre warns that a joint mistake is still possible.

**Was the LLM given a fair shot?** Not fully. It judged the close-up the decision model picked, with wording tuned for the decision model. It might do better with its own setup.

**How to make the change in your own process**

I drew these steps from how Clouâtre built and tested the setup.

1. Find the queue where most items are routine and a few are dangerous.
2. Write the decision as a short question with each answer described in plain words.
3. Ask the decision model in two different ways. Clear an item only when both agree.
4. Send the doubtful items to an LLM, and anything still unclear to a person.
5. Set your limits before the test: how many dangerous misses you accept, and what it may cost.
6. Test on past items your experts already decided, kept apart from the ones you tuned on.

### For your developer

Here is the pattern as code. The decision model answers two checks. Code clears an item only when both agree. The LLM sees only the doubtful items. This is my sketch, using the cut-offs Clouâtre published. Any gain from it in your work is expected, not measured.

```python
FLOOR, LIKELY, AGREE = 0.20, 0.60, 0.84   # cut-offs set on past cases, before testing

def triage(photo, check_one, check_two, ask_llm):
    score, closeup = check_one(photo)      # decision model: chance it is a dog tick
    if score < FLOOR:
        return "person"                    # clearly not routine: skip the LLM
    if score >= LIKELY and check_two(photo) >= AGREE:
        return "clear"                     # two different checks agree
    answer = ask_llm(closeup)              # LLM only on the doubtful middle
    return "clear" if answer == "dog_tick" else "person"
```

The full code and every answer are public: [clouatre-labs/tick-triage-exhibit on GitHub](https://github.com/clouatre-labs/tick-triage-exhibit), Clouâtre’s repo, not ours. My worked example runs my sketch on made-up items. It shows how to price the coupled setup against the LLM alone before you build. [Subscribe for access](/subscribe/).

### The fine print

- **The source.** Clouâtre’s blog post and public repo, including the results file. I read both. It is one person’s own test, not a company deployment.
- **The models.** Cloudflare’s Clef 2 answered both checks. Claude Opus 5.6 judged the doubtful photos and, in the comparison, every photo. An open-source tool cropped the tick for check two.
- **The test.** 400 photos of blacklegged ticks. 300 photos of American dog ticks. Each came from a different photographer. Real queues have more dog ticks than this test, plus other species, bad photos and insects that aren’t ticks.
- **The safety number.** No blacklegged tick was wrongly cleared out of 400. With that many, the true rate could still be up to about 1%.
- **The 56%.** Model costs only, as Clouâtre reported them. They leave out the people who review photos that aren’t cleared and the computer that runs the cropping tool. Put the other way, the coupled setup cost 44% of what the LLM alone cost. A bigger test could nudge that share up. It would very likely stay under half.
- **The LLM’s share.** The LLM was asked about 181 photos. That is about one in four.
- **The second check.** It stopped three wrong clearances in this test. Three cases are too few to prove it makes the setup safer.
- **Training data.** The photos are public, so either model may have seen them before.
- **The yearly figure.** Clouâtre’s estimate of the model saving at eTick’s volume.
- **The 30,000 submissions.** eTick’s yearly volume, from a 2025 study by researchers who built their own tick-photo model for eTick. The same study found that about three in five submissions show the dog tick’s group.
- **The labels.** The right answers come from iNaturalist’s community, not experts. Some may be wrong.
- **The error review.** An AI agent running on the same LLM reviewed the mistakes. No person has checked that review.
- **“Cleared.”** It means not blacklegged, never safe. Other ticks carry other diseases. In Canada, send tick photos to eTick.ca.
- **Other industries.** The claims, hospital and CyberAgent examples come from earlier posts.
- **Independence.** Decision Layer, this blog, is not affiliated with Clouâtre, 3Pillar Global, eTick, Cloudflare or Anthropic.

### One next step

Stop using LLMs alone. If your team sorts a big queue before an expert looks, does every item need an LLM? Let a decision model clear the routine ones when two checks agree, and send the LLM the rest.

We show you how. My worked example sets the pass marks first. [Subscribe for access](/subscribe/).
