---
title: "A cheap LLM and a decision model filed 56% fewer wrong values than the top LLM"
dek: "Stop using LLMs alone. A cheap LLM filled in each field and a decision model decided which to file. The pair filed fewer wrong values than the top LLM, at a fraction of the cost."
kind: Comparison
readMinutes: 8
author: Peter Schmitt
audience: For leaders whose teams pull names, dates and numbers out of forms, filings or invoices
published: 2026-12-11
lastChecked: 2026-12-11
modelVersion: Cloudflare’s Clef as the decision model, beside Claude Haiku 5.5 as the LLM, compared with Claude Opus 5.5 alone, as run in Rustam Kolumbayev’s test
stats:
  - value: "56%"
    label: "fewer confident wrong values than the top LLM alone"
  - value: "89%"
    label: "lower cost than the top LLM alone"
  - value: "4 in 5"
    label: "values filed with no person involved"
  - value: "95.5%"
    label: "of filed values were right, on forms never seen before"
statsNote: "All numbers come from Rustam Kolumbayev’s own test, published Dec. 10, 2026. Results are on 500 public US government forms held back for testing. It is a test, not a live system."
snapshot:
  - label: "Why it matters"
    text: "An empty field gets noticed. A wrong value filed with confidence lands in your records unseen."
  - label: "Where the money is"
    text: "A cheap LLM plus a decision model cost about a ninth of the top LLM, with fewer confident mistakes."
  - label: "Why an LLM alone falls short"
    text: "It fills in every field and never says which values to trust. Every answer carries an unknown risk."
  - label: "What to do"
    text: "Let the LLM fill in the form. Let a decision model decide which values are filed and which go to a person."
  - label: "What we haven’t checked"
    text: "It is one developer’s test on one kind of form. One field missed its target."
sources:
  - title: "Rustam Kolumbayev: I asked my AI checker to judge values, not labels. Here’s what held. (dev.to, Dec. 10, 2026)"
    url: https://dev.to/rustam_kolumbayev_e97ba1d/i-asked-my-ai-checker-to-judge-values-not-labels-heres-what-held-1c1e
    grade: Company report
  - title: "TwoPass code and results, by Rustam Kolumbayev (GitHub, MIT license)"
    url: https://github.com/Rubick1997/twopass
    grade: Company report
---

Rustam Kolumbayev, a developer, wanted to pull six facts out of government forms. He [published his test](https://dev.to/rustam_kolumbayev_e97ba1d/i-asked-my-ai-checker-to-judge-values-not-labels-heres-what-held-1c1e) on Dec. 10. The forms are public records from people who work in the United States for foreign governments and companies.

The facts were plain: a date, a registration number, a company name, a signer’s name and title, and the foreign client. About one field in four was empty on the form. For those, the right answer was “not on this form.”

A reader of Kolumbayev’s earlier work warned that “a confident wrong number is worse than a blank.” Kolumbayev agreed: “A confident wrong value goes straight into someone’s spreadsheet.”

Stop using LLMs alone. An LLM fills in every field. It does not tell you which values to trust, so every value carries an unknown risk.

However, when coupled with a decision model, a cheap LLM did better than the most capable LLM working alone. It made 56% fewer confident mistakes. It cost about 89% less.

Here is how it worked, and what went wrong.

## How it worked

A decision model is an AI that only makes choices. It gets a text and a short list of answers. It gives each answer a percentage and never writes text.

That is why it cannot fill in a form. It cannot write “Ministry of Tourism of Jamaica.” So the work was split.

**The LLM’s job.** Anthropic’s small, cheap LLM, Claude Haiku, read each form once. It filled in all six fields, or wrote “not on this form.”

**The decision model’s job.** Cloudflare’s Clef, a decision model, got one question per field. It gave a percentage to each of three answers: yes, no, or can’t tell.

Here is one question Clef got. The form’s signing date is March 14, 1983. Is that right?

**What happened next.** When Clef was sure enough, the value was filed, meaning it went into the records with no person involved. When it was not, the value went to a person, with the LLM’s best guess already filled in.

“Sure enough” is the bar. A bar is the percentage a decision model must reach before a value is filed without a person.

## How the bar was set

Kolumbayev set the bar using a group of 300 forms. The target was that 95% of filed values would be right.

To meet that target, Clef had to be about 82% sure.

Then the bar was locked. It was tested on 500 different forms it had never seen.

A bar tested on the same forms it was set on looks better than it is.

## The three setups compared

| Setup | Filed with no person | Cost |
| --- | --- | --- |
| Top LLM alone, Claude Opus | Every value. About 1 in 12 was wrong. | Highest |
| Cheap LLM alone, Claude Haiku | Every value. About 1 in 8 was wrong. | Lowest |
| Claude Haiku coupled with Clef | About 4 in 5 values. About 1 in 20 was wrong. The rest went to a person. | About a ninth of the top LLM |

**Fewer confident mistakes.** The test covered 3,000 values. The top LLM alone filed 249 wrong ones.

The coupled setup filed 109 wrong ones. Part of that gap is because it filed fewer values.

**The bar held.** Kolumbayev asked for 95% of filed values to be right. On the unseen forms, the result was about 95.5%.

**Other decision models matched it.** Jev, from TypeSafe, and OpenAI’s Luna were tried in Clef’s place. Each got its own bar, and each landed near 95% right.

## What went wrong

**One field missed.** The foreign client is a free-text box that often holds a list. The same names show up elsewhere on the form. Filed values for that field were right only about 87% of the time.

**Blanks were hard.** Clef was far less willing to file “not on this form” than a real value. Only about half of those answers were filed without a person.

**A second LLM added cost, not results.** Kolumbayev also had a stronger LLM, Claude Sonnet, reread the values Clef would not file.

No bar on those hard leftovers reached 95%. Nothing more was filed. The reread raised the coupled setup’s cost to about half that of the top LLM.

**The answer key had errors.** Kolumbayev reread the forms behind all 109 confident wrong values. In 70 of them, the answer key was wrong or incomplete, and the filed value was right.

Kolumbayev also reread the forms behind the top LLM’s 249 wrong values. The answer key was wrong in 76 of them. Even after both rereads, the coupled setup made far fewer real mistakes.

## Who does what

**What the decision model is.** Clef answers one plain question per value: is this what the form says? It returns a percentage, not text.

**How it was trained.** Kolumbayev’s post does not say how Cloudflare trained Clef. TypeSafe says it trains Jev so its percentages mean what they say, and calls the method RLCD. No one trained anything for this test.

**How Kolumbayev set it up.** Code compares each percentage with the bar. Values that clear it are filed. The rest go to a person.

| Job | LLM alone | LLM coupled with a decision model |
| --- | --- | --- |
| Read the form and fill in each field | The LLM | The LLM |
| Decide which values are filed | No one: all are filed | The decision model |
| Handle the rest | Not needed | A person, with the LLM’s guess filled in |
| Set the bar | Not needed | You, on past forms, then tested on other forms |

## What it means for you

**Money.** The cheap LLM plus the decision model cost about a ninth of the top LLM.

**Customers.** In this test, the coupled setup filed 140 fewer confident wrong values than the top LLM. In your business, each one could be a wrong date on a contract.

**Revenue.** In my view, a team that trusts four in five filed values can take on more forms with the same people. The test did not measure that.

**Risk.** With an LLM alone, you do not know which values are wrong. With the coupling, you choose how often filed values must be right, and test that on your own forms before you rely on it.

### Decision models in other industries

- **Hiring.** The recruiting company Jack & Jill had a decision model make the first score on every candidate. An LLM read only the shortlist, and screening costs fell 88%. [How Jack & Jill did it](https://decision-layer-indol.vercel.app/blog/jack-and-jill-coupled-llm-decision-model/).
- **Security.** Harness had a decision model decide which software connections send data to AI. An LLM wrote explanations only where needed. [How Harness did it](https://decision-layer-indol.vercel.app/blog/harness-ai-api-inventory-decision-model/).
- **Accounts payable.** A finance team pulling totals and due dates from supplier invoices faces the same choice. An LLM could fill in each field and a decision model could decide which to post. This is my suggestion, not something Kolumbayev tested.

### The hard questions

**Why not just use the best LLM?** It cost far more and filed more confident mistakes. It also gave no way to tell its right values from its wrong ones.

**Is one in five going to a person too many?** It is the price of the 95% promise. A stricter promise would send most values to a person.

**Which fields should I not trust?** Free-text boxes that hold lists, and blanks. Test those fields on their own.

**Will it hold on my forms?** Only your own forms can tell you. Set the bar on some, then test it on others it has never seen.

### How to make the change in your own process

1. **Pick one kind of form** with a fixed set of fields.
2. **Gather a few hundred past forms** with known right answers.
3. **Let your LLM fill in every field,** with “not on this form” allowed.
4. **Ask a decision model one yes-or-no question per value:** is this what the form says?
5. **Set the bar on part of the forms** for the share of right answers you need.
6. **Test that bar on forms you set aside.** Check each field on its own.
7. **File what clears the bar.** Send the rest to a person with the LLM’s guess filled in.

## For your developer

Here is the pattern as code. The LLM fills in the fields, and the decision model decides which values are filed. The bar is set on one group of forms for a target share of right answers. This is my sketch, not Kolumbayev’s code, so the results are expected, not measured.

```python
def file_form(form, fill_in, decide, bar):
    values = fill_in(form)                                   # the LLM: {field: value or None}
    filed, to_person = {}, {}
    for field, value in values.items():
        said = "not on this form" if value is None else f"“{value}”"
        p = decide(form, f"The form’s {field} is {said}. Is that right?")["yes"]
        (filed if p >= bar else to_person)[field] = value    # the decision model decides what happens next
    return filed, to_person                                  # a person sees to_person, with the guess filled in

def set_bar(past, target=0.95):                              # past: (chance of yes, value was right) pairs
    for bar in sorted({p for p, _ in past}):
        kept = [ok for p, ok in past if p >= bar]
        if kept and sum(kept) / len(kept) >= target:
            return bar                                       # lowest bar that meets the target
    return 1.01                                              # none does: send everything to a person
```

My worked example runs this on made-up forms, with a bar set on one group and tested on another. It also checks each field on its own. [Subscribe for access](https://decision-layer-indol.vercel.app/subscribe/).

Kolumbayev’s own code and results are [public on GitHub](https://github.com/Rubick1997/twopass). That code is his, not mine.

## The fine print

- **The source.** Everything about the test comes from Rustam Kolumbayev’s post on dev.to, published Dec. 10, 2026, and the public code. I read both and did not rerun the test.
- **Status.** It is a test by one developer. The tool, called TwoPass, is free code, not a live service with customers.
- **The forms.** The forms are public US Justice Department filings under the Foreign Agents Registration Act. They come from a research set published by Google Research.
- **Scans.** The forms’ text came already read off the scans. The test says nothing about reading scanned images.
- **The split.** Kolumbayev used 30 forms to build, 300 to set the bar, and 500 to test. That split is the author’s own.
- **The models.** The LLM was Anthropic’s Claude Haiku 5.5. The decision model was Cloudflare’s Clef. The comparison was Claude Opus 5.5 alone.
- **The bar.** It was set for 95% of filed values to be right. In practice, Clef had to be about 82% sure.
- **Results on 500 unseen forms.** The coupled setup filed 81.5% of values. Of those, 95.5% were right.
- **The top LLM alone.** Claude Opus filed every value, and 91.7% were right.
- **The cheap LLM alone.** Claude Haiku filed every value, and 86.8% were right.
- **Confident wrong values.** The coupled setup filed 36 per 1,000 fields. Claude Opus alone filed 83 per 1,000.
- **Per value filed.** The coupled setup filed fewer values, so part of the 56% comes from that. Of values filed, 4.5% were wrong, against 8.3% for Opus.
- **Cost.** Costs are AI model fees at list prices in November 2026, with the same discounts for every setup. The coupled setup cost about 11% of Opus alone. People’s time is not counted, including the person who handles one value in five.
- **Other decision models.** With their own bars, Jev and Luna landed at 95.3% and 95.8% right. Kolumbayev calls the three a tie.
- **Field by field.** Registration numbers were 99.8% right when filed. The foreign client field was 87% right.
- **Blanks.** When a field had a value, about 90% were filed. When the right answer was “not on this form,” about half were.
- **A stricter bar.** Set for 98% right, Clef would file only about 38% of values.
- **The second LLM.** The Sonnet reread filed nothing extra. It did improve the guess a person sees on a held value, from about half right to about four in five. With it, the setup cost about half as much as Opus alone.
- **The answer key.** Kolumbayev reread the forms behind all 109 confident wrong values. The coupled setup was right in 70, wrong in 20, and unclear in 19.
- **The same reread for Opus.** Of its 249, Opus was right in 76, wrong in 86, and unclear in 87.
- **After the reread.** Per 1,000 fields, the coupled setup made 7 to 13 real mistakes. Opus made 29 to 58.
- **A caution on the reread.** Kolumbayev did it alone and could see which value came from which setup.
- **An earlier slip.** Kolumbayev first set the Sonnet bar on the wrong forms, and the result fell below target. Both versions are in the public code.
- **Other industries.** Jack & Jill and Harness figures come from their own reports, covered in my earlier posts.
- **Independence.** Decision Layer is not affiliated with Kolumbayev, Cloudflare, Anthropic, TypeSafe, OpenAI, Google, Jack & Jill or Harness.

## One next step

A cheap LLM coupled with a decision model filed fewer confident mistakes than the top LLM, at a fraction of the cost. The key was a bar set on some forms and tested on others. My worked example shows how to do that with your own fields. Subscribe below for access.
