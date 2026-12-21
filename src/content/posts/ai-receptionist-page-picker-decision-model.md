---
title: "How Sayora cut the wrong pages its phone AI reads by 90%, using a decision model"
dek: "Stop using LLMs alone. Sayora’s phone LLM answered from whatever page its search handed over. In a test, a decision model picking the page cut wrong pages to 3% of questions."
kind: Explainer
readMinutes: 9
author: Peter Schmitt
audience: For leaders putting an LLM in front of customers
published: 2026-12-01
lastChecked: 2026-12-01
modelVersion: jev-1.13.0 from TypeSafe as the decision model, as run in Sayora’s October test
stats:
  - value: "3%"
    label: "of questions got a wrong page, against 33% before"
  - value: "38 of 40"
    label: "unanswerable questions correctly flagged “not on the website”"
  - value: "88%"
    label: "of answerable questions got the right page first, against 70%"
  - value: "8%"
    label: "wrong pages when OpenAI’s LLM picked the page instead"
statsNote: "All numbers come from Sayora’s own test, published Oct. 12, 2026. I have not run the test myself."
snapshot:
  - label: "Why it matters"
    text: "An LLM that answers customers from your pages answers from whatever it is handed. Nothing on the call shows when that page is wrong."
  - label: "Where the money is"
    text: "The money is in calls answered right the first time. Each “not on the website” also tells the owner what the site is missing."
  - label: "Why AI alone hasn’t delivered it"
    text: "Sayora’s search handed the LLM a wrong page on a third of questions. An LLM picking the page still got it wrong 8% of the time."
  - label: "What to do"
    text: "Keep the LLM for talking. Let a decision model pick what it reads, with “none of these” as an option."
  - label: "What we haven’t checked"
    text: "The questions were written by an AI, not taken from real calls. Sayora has not said it has shipped the change."
sources:
  - title: "Sayora, Many Hands blog: Jev handed our LLM the wrong page a tenth as often as our embeddings (Oct. 12, 2026)"
    url: https://sayora.ai/many-hands/jev-vs-embeddings/
    grade: Company report
  - title: "Sayora, Many Hands blog: What is Jev good for? (Oct. 12, 2026)"
    url: https://sayora.ai/many-hands/what-is-jev-good-for/
    grade: Company report
  - title: "TypeSafe docs: Models (how Jev is trained and customized)"
    url: https://docs.typesafe.ai/models.md
    grade: Official docs
  - title: "TypeSafe docs: Machine learning primer (RLCD and calibrated decisions)"
    url: https://docs.typesafe.ai/introduction/machine-learning-primer.md
    grade: Official docs
  - title: "Glean engineering blog: zero-shot classifier for expert handoffs (Sept. 2026)"
    url: https://www.glean.com/blog/jev-zero-shot-classifier
    grade: Company report
---

Here is one question from a test run by Sayora, a small company in Edinburgh. A caller tells a maintenance company that a plumber’s repair is still leaking. They want to know whom to contact.

Sayora makes an AI receptionist that answers the phone. It talks through an LLM, a large language model like the one behind ChatGPT. Before it answers, its search pulls the closest page from the business’s website. Here it pulled a blog post called “How to Find a Reliable Plumber.”

The LLM answers from whatever page it is handed. Sayora says a fluent LLM will often build an answer from a wrong page anyway. Nothing on the call tells the caller which page it used.

That is the unknown risk of an LLM alone. In Sayora’s test, its search handed the LLM a wrong page on a third of questions. When an LLM picked the page instead, it still handed over a wrong page 8% of the time. Stop using LLMs alone.

However, when coupled with a decision model, the LLM got a wrong page far less often. When no page fit, the question was passed on.

A decision model is an AI that answers fixed questions. It gives each possible answer a percentage. It never writes a word. Sayora used Jev, from a company called TypeSafe.

Sayora had it pick the page from a list, with “none of these” as an option. In the test, wrong pages fell to 3% of questions. The LLM still did all the talking.

## Three ways to pick the page

Sayora tried several ways of picking the page, on the same questions. Three matter most here.

| Who picks the page | Right page first | Wrong page handed to the LLM | Flags questions the site can’t answer |
| --- | --- | --- | --- |
| Sayora’s search today | 70% | 33% | 23% |
| An LLM picking from the list | 86% | 8% | 80% |
| The decision model picking from the list | 88% | 3% | 95% |

**Sayora’s search today.** It cuts each page into short pieces. Then it finds the pieces whose wording is closest to the caller’s. It often chose long guides over the business’s own short pages.

**An LLM picking.** Sayora gave GPT-6 Luna, an LLM from OpenAI, the same list of pages. It found the right page about as often as the decision model. It was slower, and less willing to say the answer wasn’t there.

**The decision model picking.** It handed over a wrong page about a tenth as often as the search. It also spotted almost every question the websites could not answer.

## Who did it

Sayora answers the phone for small businesses in Britain. Its customers include plumbers, estate agents, electricians and bars. Most calls are routine, such as bookings and opening hours. The hard ones are questions about the business itself.

Jacob Edgar-Anderson, a co-founder, wrote up the test on the company’s blog in October. Sayora says it is backed by grants from ElevenLabs, a voice AI company.

## How it worked before

For a small website, Sayora pasted the homepage, or a handful of pages, into the LLM’s instructions.

For a bigger site, its search cut every page into short pieces. On each thing a caller said, it found the pieces with the closest wording. It handed those to the LLM.

It worked well enough to ship. Edgar-Anderson was never fully comfortable with it.

The reason is that a small business’s website is already organized. Each page is about one thing, like boiler servicing, fees or the Christmas menu. Cutting pages into pieces throws that order away.

## What changed, step by step

**1. Keep pages whole.** An AI read every page once and wrote a short description. Each held the title, the web address, a summary and a few questions a caller might ask.

**2. Let the receptionist ask.** When it hits something it doesn’t know, it tells the caller it will check. Then it asks for the right page.

**3. Ask the decision model one question.** Which of these pages answers what the caller just said? The options are every page on the site, plus “none of these.” The decision model gives each a percentage.

**4. Hand the best pages to the LLM.** The top page or two go to the LLM, which answers the caller.

**5. Pass on what isn’t there.** On “none of these,” the receptionist says it doesn’t know and passes the question on. Sayora plans to turn each one into a question for the owner.

The decision model decides what happens next. The LLM answers from the pages the decision model picked. If none fit, the question goes to the business.

## How they tested it

Sayora took four customer websites. They belonged to a bar and restaurant, an estate agent, an electrician and a maintenance company.

An AI then wrote questions the way callers talk. It worked from the page text, not the descriptions. Some questions had no answer anywhere on the website, on purpose.

The same AI then acted as judge. It read each page that any method ranked near the top. Then it decided whether a receptionist could answer from it.

## What happened

**Fewer wrong pages.** The search handed the LLM a wrong page on a third of all questions. The decision model did so on 3%.

**It knew when to stop.** For questions the websites can’t answer, the decision model said “not on the website” 95% of the time. The search said so less than a quarter of the time.

**Better than tuning the search.** The obvious fix is a stricter search. Sayora tried every setting, on these same questions. The best still handed over a wrong page 15% of the time.

**More right pages.** On questions the sites can answer, the decision model put a right page first 88% of the time. The search managed 70%.

**Why the search lost.** Long guides share more words with a caller’s question than a business’s short pages do, so the guides won. More than half of the search’s wrong first picks were guides or blog posts. Only one of the decision model’s wrong first picks was a guide.

## Where it fell short

The decision model reads descriptions literally. One test question asked whether a plumber fits water softeners. The plumbing page mentions softeners, but its description did not. So the decision model said “none of these.”

The search found that page, because it reads the full text. Questions about key cutting and car chargers failed the same way. By my arithmetic from Sayora’s table, roughly one in ten answerable questions was passed on this way. Sayora’s fix is descriptions that name what callers ask about.

Descriptions carry the work. With page titles alone, the decision model got noticeably fewer questions right. A title plus a one-line summary did as well as the full description.

## Couldn’t an LLM just pick?

Sayora asked that too. It gave Luna the same list and asked for up to three pages, or none.

Luna tied the decision model on finding the right page. But it handed over a wrong page 8% of the time. It was also more than twice as slow.

When Luna missed, it reached for something plausible. One test question asked about a kids’ menu the bar doesn’t have. Luna handed over the food menu, and Sayora says it did so with full confidence. The receptionist would then offer a parent the adult menu.

I find this the most useful part of the test. Sayora tried the obvious alternative, an LLM doing the picking. It handed over more wrong pages, and it was slower.

## Using both

For very large sites, Sayora tried the search and the decision model together. The search picks the closest 40 pages. The decision model then picks among them. The right page still came first 88% of the time.

On the biggest site, Sayora also tried a longer shortlist of 100 pages. With it, the pair never handed over a wrong page.

In Edgar-Anderson’s words, the search is good at “somewhere around here” and the decision model at “this one.”

## How it works

**What the decision model is.** Jev reads text but cannot write it. It picks from the options it is given and puts a percentage on each. One lookup can offer up to 255 pages to choose from.

**Will it fit my website?** Sayora checked its customers’ sites. The median had 14 pages. Almost all were small enough for one question to cover the whole site.

**How it is trained.** TypeSafe says it trains Jev so that its percentages can be taken at face value. Jev is not trained on customer requests. You tailor it through what you send, here the page descriptions.

**What the LLM does.** It talks to the caller. It answers from the page or two it is handed. It no longer has any say in which pages those are.

| Job | Before | After |
| --- | --- | --- |
| Talking to the caller | The LLM | The LLM |
| Choosing which pages the LLM reads | Search, by closest wording | The decision model, from the full list |
| Questions the website can’t answer | The LLM, often from a wrong page | Passed on to the business |
| Very large websites | Search | Search makes a shortlist, the decision model picks |

## What it means for you

**Customers.** A wrong page can become a wrong answer on a live call. In Sayora’s test, the decision model cut wrong pages by about 90%.

**Money.** The decision model’s fees for the whole test came to less than a dollar. The real cost is a wrong answer on a live call.

**Revenue.** Sayora plans to turn each “not on the website” into a question for the owner. That shows the owner what callers want that the site does not say.

**Risk.** Each lookup can record which pages the LLM read, and the percentage behind each. When an answer goes wrong, you can see why.

### Decision models in other industries

- **Security.** Harness had a decision model decide which software connections send data to AI. An LLM wrote explanations only where needed. [How Harness did it](https://decision-layer-indol.vercel.app/blog/harness-ai-api-inventory-decision-model/).
- **Hiring.** The recruiting company Jack & Jill had a decision model score every candidate. An LLM read only the shortlist, and screening costs fell 88%. [How Jack & Jill did it](https://decision-layer-indol.vercel.app/blog/jack-and-jill-coupled-llm-decision-model/).
- **Workplace search.** Glean tested a decision model on which expert should take each request. In its offline test, wrong handoffs fell by about two thirds, by my count from [Glean’s published table](https://www.glean.com/blog/jev-zero-shot-classifier).

### The hard questions

**Why not just tune the search?** Sayora tried. The best setting still handed over a wrong page on 15% of questions. The decision model did so on 3%.

**Why not let the LLM pick?** It tied on the right page. It handed over wrong pages more often, and it was slower.

**What if a description is wrong?** Then the decision model will be wrong too. It knows only what the description says. Someone should own the descriptions and update them when pages change.

**Who should own this?** I would give it to whoever owns the customer’s experience on the phone. They decide what the receptionist may answer and what gets passed on.

### How to make the change in your own process

1. **Find the step** where an LLM answers customers from pages, documents or records.
2. **Describe each one** in a line or two. Name the things customers actually ask about.
3. **Ask a decision model** which one answers the question, with “none of these” as an option.
4. **Hand the LLM only the top one or two.**
5. **Send “none of these” to a person,** and log it as a gap to fill.
6. **Test it on questions with known answers,** including ones your pages can’t answer. Count the wrong pages handed over.
7. **Keep your search as a shortlist** for very large collections.

## For your developer

Here is the pattern as code. The decision model picks the pages, or “none of these.” The LLM answers only from what it is handed. This is my sketch, not Sayora’s code. I haven’t run it on real calls, so the results are expected, not measured.

```python
QUESTION = "Which of these pages answers what the caller just said?"
NONE = "none of these"

def pick_pages(caller_words, pages, decide, hand_over=2):
    labels = [p["description"] for p in pages] + [NONE]
    try:
        p = decide(QUESTION, caller_words, labels)   # a percentage for every label
    except Exception:
        return [], "pass on"                          # decision model down: pass it on
    order = sorted(range(len(labels)), key=lambda i: p[labels[i]], reverse=True)
    if labels[order[0]] == NONE:
        return [], "pass on"                          # not on the website: log a gap
    picked = [pages[i] for i in order[:hand_over] if labels[i] != NONE]
    return picked, "answer"                           # the LLM answers from these only
```

My worked example adds a search shortlist for big sites and a test on questions with known answers. [Subscribe for access](https://decision-layer-indol.vercel.app/subscribe/).

## The fine print

- **The source.** Everything about the test comes from Sayora’s write-up by Jacob Edgar-Anderson, dated Oct. 12, 2026. Sayora’s site lists a co-founder and chief executive named Jacob Anderson.
- **The websites.** The four sites ranged from 22 to 232 pages. Property listings and near-identical town pages were removed first. Sayora does not name the customers.
- **The questions.** Claude Opus 5.5, an LLM from Anthropic, wrote 168 questions from page text. The sites answer 128 of them. The other 40 have no answer on the site.
- **The judge.** Claude Opus 5.5 also judged the pages, in 1,668 judgments. It read the full page text each time. Sayora looked by hand at five cases where the decision model and the search disagreed. Each time, the judge’s verdict held up. No person looked at the rest.
- **The sample.** There were about 35 questions per site. Sayora says one site’s numbers can swing 15 points either way. Each method ran once, from a laptop in Britain.
- **The intervals.** The decision model’s lead on right page first was 18 points. Its 95% interval ran from 11 to 26 points. Luna’s gap was 2 points, which Sayora calls a tie.
- **A fairer search.** Sayora also ran its search over the page descriptions. The decision model’s lead on right page first shrank to 14 points.
- **The 90%.** Wrong pages fell from 33% of all questions to 3%. Sayora calls it “a tenth as often,” and I rounded.
- **A wrong page.** It counts as wrong when a method hands over pages and neither of the first two answers the question.
- **The tuned search.** Its best setting got 73% of questions answered right overall. The decision model, untuned, got 90%.
- **Not on the website.** The search caught 9 of the 40 questions the sites can’t answer. Luna caught 32.
- **The descriptions.** Claude Haiku 4.5, another Anthropic model, wrote one per page. Titles alone cost 9 points on right page first. They cost 16 points on questions answered right overall.
- **Answered right overall.** This counts a right page handed over, or “none” when the site has no answer. It covers all the questions.
- **The Luna gaps.** Sayora gave no interval for Luna’s higher rate of wrong pages, or its lower rate of “not on the website.”
- **Using both.** With a shortlist of 40, the pair handed over a wrong page 5% of the time. The decision model alone did so 3% of the time.
- **Look-alikes.** On the biggest site, Sayora filled the list with similar pages. The decision model’s right page first fell from 100% to 92% as the list grew to 232 pages. Search fell from 89% to 74%.
- **Follow-up questions.** Sayora also asked some questions as a follow-up, such as “and how much is that?” On right page first, the decision model scored 91% either way. Sayora’s search fell from 78% to 72%.
- **Speed.** The decision model answered in about 0.3 seconds at the median. Luna took 0.66 seconds.
- **Luna.** Sayora used Luna as a stand-in for OpenAI’s new Decisions API, which it could not yet use.
- **The cost.** The test’s 1,449 decision model requests cost about $0.45 in total. That excludes the AI that wrote, judged and described.
- **The search.** Sayora’s search uses OpenAI’s text embeddings. Sayora says a better search setup would close some of the gap.
- **Passed on in error.** Sayora does not give this number. I worked it out from its table: about 12 of the 128 answerable questions.
- **Pages, not answers.** Sayora measured which pages were handed over. It did not measure how often the LLM’s spoken answer was wrong.
- **When the decision model is down.** My sketch passes the question on. Sayora says it would fall back to its search. Either is a reasonable choice.
- **Not real calls.** The questions were written by an AI, not taken from calls. Sayora says real call transcripts are its next test.
- **Not shipped.** Jev was three weeks old at the time of the test. Sayora says its search would stay as a backup if it ships. As of Dec. 1, it had posted no follow-up.
- **Training data.** TypeSafe has not published what data Jev was trained on.
- **Independence.** Decision Layer is not affiliated with Sayora, TypeSafe, OpenAI, Anthropic, ElevenLabs, Glean, Harness or Jack & Jill.

## One next step

The caller with the leak should hear the business’s own answer, or an honest “I’ll pass that on.” A blog post about finding a plumber helps no one. My worked example counts wrong pages on your own questions. Subscribe below for access.
