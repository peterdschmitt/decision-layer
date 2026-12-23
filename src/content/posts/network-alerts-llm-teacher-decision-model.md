---
title: "A decision model ended up copying an LLM that changed its mind one time in three"
dek: "Stop using LLMs alone. At a Japanese network conference, an engineer built an AI to watch the logs. The LLM made every call, and changed its answer one time in three."
kind: Reality check
readMinutes: 8
author: Peter Schmitt
audience: For leaders whose teams use AI to watch systems and raise alerts
published: 2026-12-23
lastChecked: 2026-12-23
modelVersion: laya, an open decision model, with a local LLM, as run by the network team at Internet Week 2026
stats:
  - value: "Never"
    label: "did the decision model decide on its own"
  - value: "98%"
    label: "of its lessons came from the LLM, not people"
  - value: "1 in 3"
    label: "rechecked log types got a new LLM answer"
statsNote: "All figures come from the engineer’s own write-up of a three-day live event, published Dec. 23, 2026. There was no answer key, so these are counts, not accuracy."
snapshot:
  - label: "Why it matters"
    text: "Teams want AI that watches their systems and raises the alarm. A decision model learns from whatever teaches it."
  - label: "What happened"
    text: "A decision model was meant to judge each new kind of log. It never did. An LLM made every call and taught it."
  - label: "Why an LLM alone falls short"
    text: "Asked the same question twice, the LLM changed its answer for about a third of the log types. Nothing in the system flagged it."
  - label: "What to do"
    text: "Let the decision model decide when it is sure. Teach it from what actually happened, not from what an LLM said."
  - label: "What we haven’t checked"
    text: "The fixes came on the last day and were never measured. One person built and judged the system."
sources:
  - title: "Akitoshi: I built noc-bot, an AI operator that grows by watching syslog (Zenn, Dec. 23, 2026, in Japanese)"
    url: https://zenn.dev/konoe_akitoshi/articles/dee49536719fc4
    grade: Company report
  - title: "IWNOC: noc-bot code and design notes (GitHub)"
    url: https://github.com/IWNOC/noc-bot
    grade: Company report
---

It is 2 a.m. on the second night of Internet Week, a yearly conference for network engineers in Japan. Akitoshi, an engineer on the team running the event’s network, has an idea.

The network’s equipment writes a stream of log lines, about 300 a second at peak. No person can read them all. Akitoshi decided to build an AI that would read every line and post to the team’s chat when something looked wrong.

Before dawn, the first alert reached the team. Akitoshi wrote up what happened next on Dec. 23. Akitoshi counted what the system did, including what went wrong.

Stop using LLMs alone. Akitoshi agreed, and planned to pair the LLM with a decision model. A decision model is an AI that picks answers from a fixed list. It also says how sure it is.

The decision model would judge each new kind of log line. The LLM would decide only when the decision model was unsure. Each of those answers would teach the decision model.

However, when coupled with a decision model, the LLM should handle only what the decision model can’t settle. Here the decision model never settled anything. The LLM made every call.

## What happened

The system grouped similar log lines into types. For each new type, the decision model answered two questions. Is this abnormal? And which part of the network is it about?

When the decision model was unsure, the LLM answered instead. The LLM also wrote every alert the team saw.

The first night produced 74 alerts in about six hours. Almost nobody responded. Of the first 69, people reacted to just three.

One alert said a time server had stopped. It had not. Its logs had simply paused.

Akitoshi redesigned the alerts into three levels: post now, post in a 30-minute summary, or just record. After that, about 20 alerts went out in a little over a day. Akitoshi warns the two periods can’t be compared.

The LLM also checked the network on its own every 10 minutes. It found a router that had stopped handing out addresses. No alert had caught it for an hour.

The LLM also got things wrong. A team member asked about a link to another network that kept cutting out. The LLM said the problem had calmed down. The link was still cutting out, about 20 times an hour.

## What went wrong

On the last day, Akitoshi read back through the records. The decision model had never once decided on its own. Every call had gone to the LLM.

The code starts the decision model in a trial mode. The LLM answers, and the decision model only learns. It stayed in that mode until the last afternoon.

The decision model had learned from about 915 examples. People supplied 15 of them. The LLM supplied the rest.

So the decision model was learning to copy the LLM. And the LLM was not steady. Akitoshi asked it again about 92 log types it had already judged. It changed its answer on 30 of them.

This is the unknown risk of an LLM alone. The same question got a different answer about one time in three. Nothing in the system flagged it.

Akitoshi made two changes that afternoon. The decision model would now answer the questions it was sure about. And the system would keep its past answers instead of asking the LLM again each time.

About four hours remained in the event. Neither change was tested.

## How it works

**Rules first.** Fixed rules catch the obvious problems, like a device that goes silent. They keep working when both models are down.

**The decision model next.** It reads each new type of log line, written out in plain words. It gives a percentage for each answer. When it is sure enough, its answer decides what happens next: whether that kind of log is treated as a problem.

The bar is how sure the decision model must be to decide on its own. Below the bar, the LLM decides.

**A trial period.** In trial mode, the decision model is scored against the LLM. That is how it is meant to earn trust.

**The LLM last.** It answers what the decision model can’t. It also writes the alert text and answers the team’s questions in chat.

**People teach the system.** Team members can press a button on an alert, or explain in a reply. Before the system remembers anything, a person must approve it.

**Which decision model.** It is laya, an open decision model from the same family as Jev, a decision model sold by TypeSafe. Akitoshi’s notes don’t say how laya itself was first trained.

## What it means for you

**Money.** The write-up gives no cost figures. Both models ran on one desktop computer.

**Your people.** Too many alerts and nobody reads them. Akitoshi blames the design, not the team. There were too many alerts, they were hard to read, and pressing a button changed nothing anyone could see.

**Risk.** In my view, the lesson is about the teacher. A decision model trained on an LLM’s answers can only be as steady as that LLM. Teach it from what actually happened instead, such as whether the problem was real.

**Revenue.** The write-up has no revenue figures. The upside is an AI that spots trouble no fixed alert would catch, like the stuck router.

### Decision models in other industries

- **Customer support.** In IBM’s tests, sending an LLM every case a decision model was unsure about often made results worse. Sending it only the near-even cases never hurt. [What IBM found](/blog/ibm-llm-hard-cases-decision-model/).
- **Music streaming.** Tencent’s QQ Music found mistakes in the examples its decision model learned from. After cleaning them, the decision model got its first call right twice as often. [How QQ Music did it](/blog/qq-music-tencent-own-decision-model/).
- **Banking.** A fraud team could let a decision model flag payments and teach it only from confirmed fraud cases. This is my suggestion, not something from Akitoshi’s test.

### The hard questions

**Isn’t a big LLM just smarter?** People at the event told Akitoshi that. Akitoshi agrees it is more accurate when asked, and isn’t yet sure the decision model is worth it.

But a big LLM only answers when someone asks. And Claude, which Akitoshi tried first, could read only about the last half hour of logs.

**Why not let people teach it?** They did, 15 times in three days. The team couldn’t keep up with the alerts, so few lessons came from people.

**Why not let the LLM teach it?** Because its answers moved. A decision model trained on them learns the movement too.

**What should teach it, then?** What actually happened. Akitoshi’s list of next steps includes checking services directly, such as whether a device really got an address.

### How to make the change in your own process

1. **Let fixed rules handle the obvious alarms.**
2. **Give each new kind of event to a decision model,** with a bar it must clear.
3. **Send what it can’t settle to the LLM.**
4. **Ask the LLM the same questions twice** and count how often its answer changes.
5. **Teach the decision model from outcomes,** such as a confirmed fault or a person’s call, not from the LLM’s answers.
6. **Check how often the decision model would have been right** before you let it decide alone.

## For your developer

Here is the pattern as code. The decision model decides when it is sure. The LLM decides the rest, but its answers wait until an outcome confirms them. This is my sketch, not Akitoshi’s code. What it would change is expected, not measured.

```python
BAR = 0.80   # how sure the decision model must be to decide alone

def judge(log_type, decide, llm, pending):
    answer, sure = decide(log_type)          # "abnormal" or "normal", with a percentage
    if sure >= BAR:
        return answer, "decision model"
    answer = llm(log_type)                   # unsure: the LLM decides this one
    pending[log_type] = answer               # but don't teach from it yet
    return answer, "llm"

def teach(pending, outcome_of, learn):
    for log_type in list(pending):
        truth = outcome_of(log_type)         # a confirmed fault, or a person's call
        if truth is not None:
            learn(log_type, truth)           # teach from what happened
            del pending[log_type]

def wobble(llm, log_types):
    return sum(llm(t) != llm(t) for t in log_types) / len(log_types)
```

My worked example runs this on made-up log types with a wavering stand-in LLM. It shows how much the decision model drifts when the LLM teaches it, and how little when outcomes do. [Subscribe for access](/subscribe/).

Akitoshi’s own code is public: [noc-bot on GitHub](https://github.com/IWNOC/noc-bot), from the event’s network team. Its notes say part of it is for noncommercial use only.

## The fine print

- **The source.** A post by Akitoshi on Zenn, a Japanese site for engineers, Dec. 23, 2026, in Japanese. I read it in full. The code and design notes are on GitHub under the event network team’s account.
- **The event.** Internet Week 2026, a three-day conference for network engineers in Japan, in late November. Akitoshi started building on the second night and had it running about two and a half hours later.
- **The models.** laya, an open decision model in the Jev family, run by Akitoshi. An unnamed local LLM. Both ran on a Mac Studio with 192 GB of memory. Akitoshi used Claude Code to help write the software.
- **The alerts.** 74 in about the first six hours, with reactions on 3 of the first 69. About 20 in roughly 27 hours after the redesign. Akitoshi warns that the two periods had different hours and conditions, so they can’t be compared.
- **The volume.** Akitoshi puts the peak at about 300 log lines a second.
- **The lessons.** People supplied 15 examples and the LLM about 900, so about 915 in all. The 98% is my arithmetic from those two numbers.
- **The wobble.** The LLM was asked again about 92 log types and changed its abnormal-or-normal answer on 30. That is the “1 in 3.”
- **No answer key.** Nobody marked which alerts were right. The results are counts and examples, not accuracy.
- **Trial mode.** The code’s notes say the decision model starts in a trial mode. Linking that to “never decided” is my reading of the post and the code.
- **Not tested.** The last-day changes: letting the decision model answer when sure, and keeping past answers.
- **Filtering.** Some log lines were dropped before they reached the system, to cut the volume. Akitoshi says that undercuts the point of putting a fast model in front.
- **Name.** The write-up is signed “Akitoshi.” I use that name throughout.
- **Other industries.** IBM and QQ Music figures come from their own reports, covered in my earlier posts. The banking idea is mine.
- **Independence.** Decision Layer, this blog, is not affiliated with Internet Week, its network team, TypeSafe, IBM or Tencent.

## One next step

An engineer coupled a decision model with an LLM to watch a live network. The decision model never got to decide, and the LLM changed one answer in three. Before you let an LLM teach your decision model, count how often it changes its mind.

My worked example shows how to measure that and teach from outcomes instead. Subscribe below for access.
