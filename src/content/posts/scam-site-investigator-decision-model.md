---
title: "An LLM coupled with a decision model judged 96% of test sites right"
dek: "Stop using LLMs alone. Researchers paired a small LLM with a decision model to investigate scam websites. It beat a far larger LLM working alone."
kind: Worked example
readMinutes: 7
author: Peter Schmitt
audience: For leaders who fight fraud, protect a brand or keep a platform safe
published: 2026-12-05
lastChecked: 2026-12-05
modelVersion: Tev1-4B from Together AI as the decision model and Qwen3.5-4B as the LLM, both fine-tuned by the researchers, as run in their study
stats:
  - value: "96%"
    label: "of test sites judged right by the pair"
  - value: "4.4x"
    label: "faster than the larger LLM working alone"
  - value: "4,042"
    label: "scam sites found in 28 days on new websites"
  - value: "7 in 10"
    label: "of those got past all four big blocklists at first"
statsNote: "All numbers come from the researchers’ preprint, version posted Nov. 19, 2026. The pair is a small LLM coupled with a decision model. “7 in 10” rounds the paper’s “at least 71%.”"
snapshot:
  - label: "Why it matters"
    text: "Many scam sites look clean until someone clicks through them. Browser blocklists missed most of the ones this pair found."
  - label: "Where the money is"
    text: "A scam site takes money until it goes offline. The researchers reported every scam site they found. Web hosts then took down 583 of them."
  - label: "Why AI alone hasn’t delivered it"
    text: "A large LLM working alone was slower and less accurate. It also failed to finish more than 200 investigations."
  - label: "What to do"
    text: "Let the LLM plan and write. Let a decision model make every pick along the way."
  - label: "What we haven’t checked"
    text: "The researchers built their own answer key and checked their own results. Their code is not yet public."
sources:
  - title: "Kaur, Horáček, Waskom and Saha Roy (Louisiana State University): ReDence: A Hybrid Agentic and System One-Model Framework for Rapid, Evidence-Grounded Detection of Social Engineering Scams, arXiv 2610.30963 (v2, Nov. 19, 2026)"
    url: https://arxiv.org/abs/2610.30963
    grade: Independent reporting
  - title: "Together AI: Tev1 4B Experimental model page"
    url: https://www.together.ai/models/tev1-4b-experimental
    grade: Official docs
---

A website offers a free YETI backpack. It looks like a DICK’S Sporting Goods giveaway. Below the offer, happy winners post comments.

At the end of the giveaway, the site asks for a credit card number. It is a scam.

ScamFerret, a published scam-checking agent, looked at this site. It called the site “Not malicious.” A team at Louisiana State University built an investigator that caught it.

Stop using LLMs alone. An LLM alone is an unknown risk. In this study, a larger LLM working alone got nearly a fifth of test sites wrong.

However, when coupled with a decision model, a small LLM judged 96% of test sites right.

A decision model is an AI that only makes choices. It gets a question and a list of options, picks one, and never writes text. Here, the LLM planned the investigation and wrote the report. The decision model made every pick along the way.

The decision model was Tev1, from Together AI. I’ll call the small LLM and the decision model together the pair. The pair beat a far larger LLM working alone. The researchers trained both small models on that larger LLM’s work.

## The backpack site, click by click

Here is how the pair worked through the backpack site. The researchers published this walk-through.

**1. Who is this?** The brand’s name appears nowhere in the page text. The pair read it from the logo image. The site was pretending to be DICK’S Sporting Goods.

**2. How old is the site?** The domain was newly registered. The pair treated that as a hint, not proof.

**3. Are the winners real?** The decision model picked the comments to test. Code clicked the winners’ names. The profiles could not be opened, and the like buttons did nothing.

**4. Is the countdown real?** The offer had a 15-minute timer. The pair cut it to five seconds. The timer reset, and the offer stayed live.

**5. What happens if I play?** The pair answered a short survey and opened two gift boxes. The first was empty. The second “won.”

**6. Where does it end?** The pair filled the shipping form with made-up details. The next page asked for a credit card.

**7. The verdict.** The decision model picked “scam,” and the category, a fake sweepstakes. The LLM wrote the report, with every step as evidence.

At each choice along the way, the LLM wrote the question and the options. The decision model picked one. Plain code then clicked, searched or stopped.

## Who did it

Four researchers at Louisiana State University wrote the study: Jaishnoor Kaur, Josef Horáček, Ian Waskom and Sayak Saha Roy. They posted the latest version on Nov. 19.

They call the pair ReDence. They built it from two small open models and trained both on the work of a larger LLM.

## How it worked before

Scam checkers come in two kinds.

**Fast checkers.** Some look only at the web address or the page’s features. They are quick but miss scams that only show themselves when you click through.

**LLM agents.** Others let an LLM browse the site like a person. They catch more, but they are slow. The researchers found the LLM spent most of its time deciding what to do next.

## What changed

**The LLM keeps the jobs that need writing.** It plans the next step, writes search queries, reads what it finds and writes the final report.

**The decision model makes the picks.** It picks which button to click and which search result to open. It judges whether the evidence holds, whether to keep going, and whether the site is a scam.

**Plain code does the rest.** It runs each pick and stops any investigation after two minutes.

The larger LLM spent most of its time choosing its next move. The pair spent only a small slice of its time on that.

## How they tested it

**A test set.** The team took scam sites that people had reported to the Better Business Bureau. The team checked each one by hand. They added ordinary sites from a public web directory, for about 3,000 sites in all.

**A live run.** For 28 days, the pair investigated every new website it could reach. That came to more than half a million sites. The team then checked every site it flagged by hand.

## What happened

**More accurate.** The pair judged 96% of test sites right. A larger LLM working alone judged 82% right.

**Faster.** The pair finished its typical investigation 4.4 times faster than the larger LLM.

**It finished the job.** The larger LLM failed to finish 208 investigations. The pair finished every one.

**It found scams others missed.** In the live run, the team confirmed 4,042 scam sites. At first, most of them got past all four big browser blocklists, including Google’s.

**Sites came down.** The team reported every site. Hosting companies confirmed they took down 583 of them.

## Where it fell short

The pair missed scams that move victims to WhatsApp or Telegram, because it does not join those chats. It missed scams that hide behind a sign-up page.

It wrongly flagged some real sweepstakes with countdown timers. It also flagged some real regional finance sites that did not say who ran them.

## How it works

**What the decision model is.** Tev1 reads the question and the options and returns one pick. It cannot make up a new option. Its pick decides what happens next.

**How it was trained.** A larger LLM investigated scam and ordinary sites, and the researchers kept about 1,700 investigations it got right. They trained the decision model on the picks in those runs. They trained the small LLM on the planning and writing.

**Why small matters.** Both models together need about a tenth of the computer memory of the larger LLM. The live run used two workstations.

| Job | LLM alone | The pair |
| --- | --- | --- |
| Planning the next step | The LLM | The LLM |
| Picking what to click or open | The LLM | The decision model |
| Judging the evidence | The LLM | The decision model |
| Deciding when to stop | The LLM | The decision model |
| The verdict | The LLM | The decision model |
| Writing the report | The LLM | The LLM |

## What it means for you

**Money.** Scam sites that stay up keep taking money from your customers. The pair ran on two workstations, without paying for each LLM call.

**Customers.** In my view, people who land on a fake version of your brand often blame your brand. The pair found impersonations that blocklists missed.

**Revenue.** In my view, faster takedowns protect sales that fake stores would steal. The study did not measure sales.

**Risk.** Every verdict comes with a written trail of evidence. Hosting companies acted on those reports.

### Decision models in other industries

- **Hiring.** The recruiting company Jack & Jill had a decision model score every candidate. An LLM read only the shortlist, and screening costs fell 88%. [How Jack & Jill did it](https://decision-layer-indol.vercel.app/blog/jack-and-jill-coupled-llm-decision-model/).
- **Security.** Harness had a decision model decide which software connections send data to AI. An LLM wrote explanations only where needed. [How Harness did it](https://decision-layer-indol.vercel.app/blog/harness-ai-api-inventory-decision-model/).
- **Any investigation.** The same split fits insurance claims, supplier checks or account reviews. The LLM gathers and writes, and a decision model makes each pick. This is my suggestion, not something the study tested.

### The hard questions

**Would a bigger LLM alone do better?** Not here. A larger LLM alone was less accurate and slower. A published scam agent running on GPT-4.1 scored lower still.

**Who checks the verdicts?** In the study, people checked every flagged site and confirmed 99.7% of them. A number like that, measured on your own cases, is what lets you automate with confidence.

**Can I trust the 96%?** It is a strong result on the team’s own test. The study never tested the small LLM without the decision model. I would want an outside test.

**Who should own this?** I would give it to whoever owns fraud or brand protection. They set the rules for what happens to a flagged site.

### How to make the change in your own process

1. **Pick an investigation** your team or an LLM does step by step.
2. **List the picks inside it:** what to open, what to click, whether evidence holds, when to stop.
3. **Write each pick as a question** with a fixed list of answers.
4. **Let a decision model answer every one.** Let the LLM plan and write.
5. **Stop every run after a set time.**
6. **Test on past cases** with known answers, against your current method.
7. **Track how often its flags hold up** before you act on them without a person.

## For your developer

Here is the pattern as code. The LLM writes each question and its options. The decision model picks. Code runs the pick. This is my sketch, not the researchers’ code. I haven’t run it on real websites, so the results are expected, not measured.

```python
import time

def investigate(url, llm, decide, tools, limit_s=120):
    ledger, start = [], time.time()
    while time.time() - start < limit_s:
        step = llm.next_step(url, ledger)            # the LLM plans: a question and its options
        pick = decide(step["question"], step["options"])
        if pick not in step["options"]:
            break                                    # never act on an invented option
        if pick in ("scam", "not a scam", "not enough evidence"):
            return pick, llm.write_report(url, ledger)
        ledger.append((pick, tools.run(pick)))       # code clicks, searches or opens
    return "not enough evidence", llm.write_report(url, ledger)
```

My worked example runs this loop on made-up sites and counts how often each setup is right. [Subscribe for access](https://decision-layer-indol.vercel.app/subscribe/).

## The fine print

- **The source.** Everything about ReDence comes from the researchers’ preprint on arXiv. The first version was posted Oct. 22, 2026, and the live results appear only in the second, posted Nov. 19. It has not been peer reviewed. I have not rerun it.
- **The models.** The LLM was Qwen3.5-4B. The decision model was Tev1-4B from Together AI. Both were fine-tuned on the work of Qwen3.5-27B, the larger LLM.
- **No percentages.** Tev1 returns one pick, not a percentage for each option. So the study could not pass unsure cases to a person by score.
- **The test set.** It held 1,551 scam sites from Better Business Bureau reports and 1,500 ordinary sites from the Curlie directory. Some scam types were held back from training to test new kinds.
- **The comparisons.** The larger LLM alone scored 82%. ScamFerret, a published scam agent, scored 79% with GPT-4.1 and 71% with Llama 3.3 70B.
- **The speed.** The pair’s typical investigation took 43.8 seconds. The larger LLM took 194 seconds.
- **Memory and volume.** The pair needed 3.4 GB of graphics memory. The larger LLM needed 33.8 GB. The live run investigated 552,809 sites.
- **Time spent deciding.** It was 71% of the larger LLM’s run time and 14% of the pair’s.
- **What we can’t separate.** The study did not test the small LLM without the decision model. Some of the gain may come from training the small LLM well.
- **The live run.** It ran Oct. 1 to Oct. 28 on new websites found through new security certificates. The pair flagged 4,054 sites, and the team confirmed 4,042. In a sample of 2,000 sites the pair cleared, the team found one scam.
- **Blocklists.** The four were Google Safe Browsing, Microsoft SmartScreen, Malwarebytes and Norton. At first, together they caught 27.5% of the confirmed sites. That leaves 72.5% missed, by my math. The paper’s own figure is at least 71%.
- **Takedowns.** 26 hosting companies confirmed 583 takedowns. Blocklist services confirmed the reports helped on 412 sites.
- **Who checked.** The same team built the answer key and confirmed every live flag by hand. No outside group has tested ReDence.
- **Code.** The researchers say they will release the code. I found no release yet.
- **Other industries.** Jack & Jill and Harness figures come from their own reports, covered in my earlier posts.
- **Independence.** Decision Layer is not affiliated with Louisiana State University, Together AI, Alibaba’s Qwen team, OpenAI, DICK’S Sporting Goods, YETI, Jack & Jill or Harness.

## One next step

ScamFerret called the backpack site “Not malicious.” The pair caught it. My worked example shows how to split your own investigations the same way. Subscribe below for access.
