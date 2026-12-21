---
title: "LLM agents coupled with a decision model turned away 83% of requests none could handle"
dek: "Stop using LLMs alone to pick which AI agent gets a request. In a public test, a decision model turned away most stray requests. The same model as an LLM sent nearly all to agents."
kind: Comparison
readMinutes: 7
author: Peter Schmitt
audience: For leaders who run AI assistants, help desks or teams of AI agents
published: 2026-12-06
lastChecked: 2026-12-06
modelVersion: OpenAI’s Decisions API on gpt-6-luna as the decision model, against gpt-6-luna and gpt-6.2-sol picking alone, as run in the test
stats:
  - value: "83%"
    label: "of stray requests turned away by the decision model"
  - value: "1 in 1,000"
    label: "stray picks turned away by the smaller LLM alone"
  - value: "2x"
    label: "faster picks than the smaller LLM alone"
  - value: "Tie"
    label: "on picking the right agent, when one fit"
statsNote: "All numbers come from Satsawat Natakarnkitkul’s public test, released Dec. 6, 2026. A stray request is one that none of the agents should handle."
snapshot:
  - label: "Why it matters"
    text: "Common tools, such as OpenAI’s Agents SDK, let an LLM decide which agent gets each request. In the test, when nothing fit, the smaller LLM picked an agent anyway."
  - label: "Where the money is"
    text: "Every stray request sent to the wrong agent is a wasted call. The person still has no answer."
  - label: "Why an LLM alone falls short"
    text: "The LLM picked well when an agent fit. It almost never said that no agent fit."
  - label: "What to do"
    text: "Let a decision model pick the agent, with “none” as an option. Let the LLM agents do the writing."
  - label: "What we haven’t checked"
    text: "It is one test on short, public requests. Another study found the opposite."
sources:
  - title: "Satsawat Natakarnkitkul: decision-model-routing, code, raw calls and results (GitHub, released Dec. 6, 2026)"
    url: https://github.com/netsatsawat/decision-model-routing
    grade: Independent reporting
  - title: "OpenAI: Decisions API guide"
    url: https://developers.openai.com/api/docs/guides/decisions
    grade: Official docs
  - title: "OpenAI Agents SDK: handoffs"
    url: https://openai.github.io/openai-agents-python/handoffs/
    grade: Official docs
  - title: "Larson et al.: An Evaluation Dataset for Intent Classification and Out-of-Scope Prediction (EMNLP 2019)"
    url: https://aclanthology.org/D19-1131/
    grade: Independent reporting
---

Picture an AI assistant with 10 agents behind it. One handles banking. One handles travel. One handles everyday tools, like timers and the weather.

Someone types: “Tell me how I can file a pleading in circuit court.” None of the 10 agents handles court filings.

An LLM picking the agent sent requests like this to an agent anyway. In one public test, it turned away one in a thousand.

Stop using LLMs alone. An LLM alone is an unknown risk.

However, when coupled with a decision model, the system turned away 83% of these stray requests. The decision model picked “none,” and no agent got the request.

A decision model is an AI that only makes choices. It gets a question and a list of options, gives each option a percentage, and never writes text. Here, the decision model picked the agent, or “none.” The LLM agents would do all the writing.

## The test

Satsawat Natakarnkitkul ran the test on Dec. 5 and published it on GitHub. It went public the next day. Every call is public, along with the code that produced the numbers.

Natakarnkitkul used CLINC150, a public set of requests to a personal assistant. Natakarnkitkul turned each of its topics into one agent.

The test held 1,000 requests. Half fit one of the agents. The other half fit none, like the court filing.

Every request went through each setup twice. So each setup made a thousand picks on stray requests.

## How it worked before

In many agent systems, an LLM decides which agent gets each request. OpenAI’s Agents SDK builds it this way.

Each agent becomes a button the LLM can press, such as “transfer to travel.” To turn a request away, the LLM has to leave every button alone.

The test ran this setup on two LLMs from OpenAI. One was gpt-6-luna. The other was a larger model, gpt-6.2-sol. I call them the smaller LLM and the larger LLM.

## What changed

The decision model was OpenAI’s Decisions API. It runs on gpt-6-luna, the same model as the smaller LLM.

It got the same 10 agent descriptions. It got one more option: “none.”

For each request, it gave a percentage to each of the 11 options. The top pick decided what happened next.

The LLM agents did not change. Each would still write every answer for the requests it got. The test measured only the pick.

## What happened

**Requests that fit an agent: a tie.** The decision model picked the right agent 95.8% of the time. The smaller LLM alone, on the same model, got 96.6%.

**Requests that fit no agent: no contest.** The decision model said “none” to 82.7% of them. The smaller LLM alone said it once in a thousand tries.

**Faster.** The decision model made its typical pick in under a third of a second. The smaller LLM alone took twice as long.

**Steady.** The decision model made the same pick both times for every request it answered.

## Where the LLM landed instead

The smaller LLM alone did not turn the stray requests away. It sent them to agents.

It sent more than a quarter of its stray picks to the everyday-tools agent. It sent about a fifth to the agent for music, lists and shopping.

The test then gave the smaller LLM a “no agent fits” button. It still turned away only 25% of the stray requests.

Asking the smaller LLM to think harder helped a little more. It then turned away 31%.

## The bigger LLM

The larger LLM picked the right agent most often, 98.6% of the time. That lead over the decision model was real.

The larger LLM turned away 70% of the stray requests. The decision model turned away more.

The test also tried a backup setup. The decision model picked first, and the larger LLM picked only when the decision model was unsure.

The decision model was unsure on about a quarter of all requests. The backup setup picked the right agent 98.3% of the time.

The backup setup turned away fewer stray requests than the decision model alone. The larger LLM let more of them through.

## How it works

**What the decision model is.** OpenAI offers the Decisions API alongside its LLMs. It answers with a percentage for each option, not with text.

**How it was trained.** I found no account from OpenAI of how it trained the Decisions API. No one trained anything for this test.

**How the test set it up.** Each setup read the same 10 agent descriptions. The decision model read them as options. The LLM read them as buttons.

**The bar.** A bar is the lowest percentage at which the decision model’s pick is used on its own. In the backup setup, the test set the bar from separate practice requests. Below it, the pick went to the larger LLM.

| Job | LLM alone | LLM coupled with a decision model |
| --- | --- | --- |
| Pick the agent | The LLM | The decision model |
| Say no agent fits | The LLM, by pressing no button | The decision model, by picking “none” |
| Unsure picks, in the backup setup | No backup | The larger LLM |
| Write the answer | The LLM agent | The LLM agent |

## What it means for you

**Money.** Each stray request sent to the wrong agent costs a call that helps no one. Turning it away costs one quick pick. The decision model also answered in half the time.

**Customers.** In my view, a person who asks about a court filing and gets an answer about timers loses trust. The flip side is real too. The decision model turned away a few requests an agent could have handled.

**Revenue.** In my view, an assistant that admits what it can’t do gets used more. The test did not measure use.

**Risk.** A wrong agent can act on a request it should never see. The decision model’s percentage shows when a pick is shaky.

### Decision models in other industries

- **Hiring.** The recruiting company Jack & Jill had a decision model score every candidate. An LLM read only the shortlist, and screening costs fell 88%. [How Jack & Jill did it](https://decision-layer-indol.vercel.app/blog/jack-and-jill-coupled-llm-decision-model/).
- **Security.** Harness had a decision model decide which software connections send data to AI. An LLM wrote explanations only where needed. [How Harness did it](https://decision-layer-indol.vercel.app/blog/harness-ai-api-inventory-decision-model/).
- **Any help desk.** The same split fits HR, IT or customer service desks with several teams behind them. This is my suggestion, not something the test measured.

### The hard questions

**Would a bigger LLM alone do better?** It picked the right agent a little more often. It let more stray requests through than the decision model. It was also slower.

**Why not give the LLM a “none” button?** The test tried that. It turned away only a quarter of the stray requests.

**How many stray requests before it makes fewer mistakes?** Against the smaller LLM alone, about one request in a hundred. Against the larger LLM, closer to one in five.

**Will this hold on my requests?** It is one test on short, public requests. Test both setups on your own, with stray requests in the mix.

### How to make the change in your own process

1. **List your agents** and write one plain line for what each handles.
2. **Add “none”** as an option, with a plain reply for those requests. Treat a refusal to pick as “none.”
3. **Pull past requests,** including ones that fit no agent, and mark the right answer for each.
4. **Let a decision model pick the agent.** Let the LLM agents write.
5. **Set the bar** on your past requests. Sending picks below it to a larger LLM finds the right agent more often but turns away fewer stray requests.
6. **Compare it with your LLM alone** on the same requests, counting stray requests separately.
7. **Track how often the decision model’s picks hold up.** That record is what lets you automate with confidence.

## For your developer

Here is the pattern as code. The decision model picks the agent or “none.” A larger LLM can take the unsure picks, which finds the right agent more often but turns away fewer stray requests. This is my sketch, not the test’s code, so the results are expected, not measured.

```python
def pick_agent(request, agents, decide, larger_llm_pick=None, bar=0.83):
    options = list(agents) + ["none"]
    chances = decide("Which agent should handle this request?", request, options)
    if not chances or set(chances) != set(options):
        return "none"                              # a refusal or an answer outside the list
    best = max(chances, key=chances.get)
    if chances[best] < bar and larger_llm_pick:
        return larger_llm_pick(request, options)   # optional: the larger LLM takes unsure picks
    return best

def handle(request, agents, decide, larger_llm_pick, reply_none):
    pick = pick_agent(request, agents, decide, larger_llm_pick)
    if pick == "none":
        return reply_none(request)                 # a plain reply, no agent called
    return agents[pick].answer(request)            # the LLM agent writes the answer
```

My worked example runs this split on made-up requests, with “none” and a bar. [Subscribe for access](https://decision-layer-indol.vercel.app/subscribe/).

## The fine print

- **The source.** Everything about the test comes from Satsawat Natakarnkitkul’s public repository, released Dec. 6, 2026. All calls ran on Dec. 5. I read the results and checked the summary numbers against them. I did not rerun it.
- **The models.** The decision model was OpenAI’s Decisions API on gpt-6-luna. The LLMs picking alone ran on gpt-6-luna at low and medium effort and on gpt-6.2-sol at low effort.
- **What was measured.** The test measured only the pick. It did not run the agents or score their answers.
- **The requests.** They come from CLINC150, a public set from 2019. The models may have seen it in training. The requests are short and in English.
- **The split.** The test used 500 requests that fit an agent and 500 that fit none, each run twice. The test’s author flagged 56 stray requests that one agent could arguably handle. Without them, the decision model turned away 88.9%.
- **Refusals.** The Decisions API refused to pick for 2 test requests and 1 practice request. All 3 fit no agent, and the test left them out.
- **The tie.** On requests that fit an agent, the test found the gap between the decision model and the smaller LLM too small to count.
- **The downside.** On requests that fit an agent, the decision model said “none” 2.6% of the time. The smaller LLM alone never did.
- **The bar.** The backup setup’s bar was 83%, set on 400 separate practice requests. At that bar, 95.3% of the practice picks it kept were right, stray requests included.
- **The backup setup.** With gpt-6.2-sol on the unsure picks, it turned away 74.5% of stray requests. The decision model on every pick turned away more.
- **Wait times.** The decision model’s typical pick took 0.29 seconds. The LLM alone on gpt-6-luna took 0.59 seconds, and gpt-6.2-sol took 0.77 seconds.
- **The break-even point.** The test counts a wrong agent and a missed “none” as one mistake each. The decision model made fewer mistakes than gpt-6-luna alone once about 1 in 100 requests fit no agent. Against gpt-6.2-sol, that share was about 18 in 100.
- **The opposite result.** Laskar and colleagues, in a 2026 study on made-up call-center requests, found gpt-6-luna said “none” more often as an LLM than through the Decisions API.
- **Not read.** The author’s companion article on Medium was blocked when I tried to open it.
- **Other industries.** Jack & Jill and Harness figures come from their own reports, covered in my earlier posts.
- **Independence.** Decision Layer is not affiliated with Satsawat Natakarnkitkul, OpenAI, Jack & Jill or Harness.

## One next step

The smaller LLM alone handed stray requests like the court filing to agents that could not help. Coupled with a decision model, the system said so plainly. My worked example shows how to set up the same split. Subscribe below for access.
