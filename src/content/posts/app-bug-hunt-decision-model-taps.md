---
title: "How an app team took the taps from its LLM and made three times as many"
dek: "Stop using LLMs alone. An app team let a decision model choose every tap in its bug hunt, with hard rules in code. In its plan, the LLM gets the work that needs words."
kind: How-to
readMinutes: 8
author: Peter Schmitt
audience: For leaders whose teams test software, websites or any process with many small steps
published: 2026-12-29
lastChecked: 2026-12-29
modelVersion: TypeSafe’s Jev as the decision model and Anthropic’s Claude, through Claude Code, as the LLM, as described by the team
stats:
  - value: "3x"
    label: "as many taps as the LLM in two minutes"
  - value: "⅓ sec"
    label: "for the decision model to choose each tap"
  - value: "Under $20"
    label: "a year to run the decision model daily"
statsNote: "From the team’s own write-up of a trial on a test copy of the app. The yearly cost is my math from its figures. The fine print says what the trial can and can’t show."
snapshot:
  - label: "Why it matters"
    text: "Some bugs hide in paths nobody planned to test. Tapping through every screen by hand is slow, and so is an LLM doing it."
  - label: "What changed"
    text: "A decision model chose each tap. Code blocked buttons it must never press. In the team’s plan, the LLM gets the work that needs words."
  - label: "Why an LLM alone falls short"
    text: "An LLM tapping on its own took about seven seconds a tap, and its choices came with no number for how sure it was. That is an unknown risk."
  - label: "What to do"
    text: "Give the decision model the many small choices. Put hard limits in code. Give the LLM the plans and the explanations."
  - label: "What we haven’t checked"
    text: "How many bugs the tool found. The team did not publish a count."
sources:
  - title: "every, Inc. Tech Blog: Automating QA with Jev, a fast and cheap AI (in Japanese, Oct. 15, 2026)"
    url: https://tech.every.tv/entry/2026/10/15/125805
    grade: Company report
  - title: "Cameron Cooke: AXe, a command-line tool that reads and taps iOS simulator screens (GitHub)"
    url: https://github.com/cameroncooke/AXe
    grade: Official docs
  - title: "TypeSafe: Jev models (documentation)"
    url: https://docs.typesafe.ai/models.md
    grade: Official docs
---

Stop using LLMs alone. An app team in Japan showed why. It let a decision model hunt for bugs. The company told the story on its tech blog on Oct. 15.

The company is every, Inc., which spells its name with a lowercase e. Its Healthca app lets people log meals, weight and exercise. The team has to tap through every screen to find what breaks.

Tapping by hand is slow. The team already used an LLM every day, Anthropic’s Claude, to help write code. An LLM is a large AI model that reads and writes text.

The intern built a tool for the job. Then the intern let the LLM tap through the app alone, as a comparison. Each tap took the LLM about seven seconds.

The LLM’s choices also came with no number for how sure it was. Nobody could tell a safe tap from a wild guess. That is an unknown risk.

However, when coupled with a decision model, the LLM keeps only the jobs that need words.

A decision model is an AI that picks one answer from a fixed list and says how sure it is. Here, the decision model chose every tap. The intern’s plan gives the LLM the test plans and the explanations of what went wrong.

In the same time, the decision model made about three times as many taps.

### What the team built

The intern, Kimura, spent one month on the Healthca team. In the second half, Kimura built a tool called jev-qa.

**The first idea.** Kimura was tired of tapping through the app’s sign-up screens by hand. But those screens always come in the same order. A fixed test script, written once, is faster and surer there.

**The better idea.** Some bugs hide in paths nobody planned to test. Exploring those paths means a fresh choice at every screen. That is where a fast, cheap decision model fits.

**What runs.** A test copy of the app runs on a computer. A small open-source tool reads each screen as text. It makes the taps the decision model picks.

### How each tap works

The decision model is Jev, from the AI company TypeSafe. At the time, it read text only, so it got each screen as a list of buttons and words.

On every screen, it answers four questions at once:

1. What should happen next? Tap, type, scroll, go back, wait, finish or give up.
2. Which button?
3. Is an error showing?
4. Is the goal reached?

Jev gives a percentage for each answer. The tool acts on the most likely one, inside rules written in code.

**The rules.** Never tap buttons to buy, delete, leave or sign in. Close any payment screen without asking Jev.

**The bar.** Don’t go back unless Jev is at least 70% sure. That 70% is the bar, the minimum level of sureness the tool accepts.

**Proof of done.** The decision model saying “goal reached” is not enough. A step counts as done only when the screen shows the expected words, such as the weight just entered.

**Small goals.** Jev was good at choosing the next tap on one screen. It was weak at keeping track of a long task. So each test is split into short stages, and the decision model only ever chooses the next tap.

### What they measured

**Where the time went.** Kimura timed every step. The decision model’s choice took about a third of a second. That was about a tenth of each step.

The rest went to tapping and waiting for the screen to change. Fixing those slow parts cut one test run’s time by about 30%.

**Against the LLM tapping alone.** Kimura gave each the same short time to explore the app freely. The LLM made 15 taps. The decision model made at least 40.

**Against a fixed script.** The LLM also wrote a fixed script for the walking test, after many runs to learn the screens. The script ran in under 20 seconds. But it breaks when a screen changes, and it can’t explore.

Kimura summed up the three ways to run a test like this:

| | Fixed script | Decision model, one tap at a time | LLM, one tap at a time |
| --- | --- | --- | --- |
| Speed | Fastest | Fast | Slow |
| A screen it has never seen | Must be written first | Handles it | Handles it best |
| A screen that changed | Breaks | Keeps going | Keeps going |
| Cost | Almost nothing | Almost nothing | Far higher |

**What they found.** Over a few days, the tool turned up bugs Kimura had missed when testing by hand. They came from odd paths a person rarely takes. It also found buttons that the phone would read aloud to blind users as a file name, not a clear label.

### The scare

During one run, a payment screen opened. It loaded slowly from the web, so the tool did not see it yet. The decision model kept choosing taps from the screen underneath. It acted as if the payment screen were not there.

A tap meant for the screen underneath could have hit the buy button. The never-tap rule could not see that button. The test phone was not signed in to an Apple account, so nothing could be bought.

Kimura added three rules. Tap only buttons that are on the current screen. On a sign-in screen, only cancel. Never tap the way into the payment screen.

### What didn’t work

Kimura also asked Jev whether a screen showed anything confusing to a user. That question raised too many false alarms.

Questions about meaning need words. Kimura’s verdict is that the LLM, or a person, judges those better.

### The decision model

**What it does.** It answers fixed questions about a situation. It gives a percentage for each possible answer. It writes no explanations.

**How it was trained.** TypeSafe’s documentation says Jev was trained so that its percentages match how often it is right. TypeSafe has not published its training data. The team did not train it.

**What the team set up.** The four questions, the list of buttons on each screen, and the rules in code. Each test is a short file of stages, such as “open the weight screen” then “save 60.5 kg.”

**What still uses an LLM.** In the trial, the two ran separately, and the LLM was tested alone for comparison. Kimura’s plan splits the jobs. The LLM writes the tests, judges what a finding means and digs into why something broke.

**What comes next.** Kimura wants the decision model to run the app and the LLM to look into each failure.

### What it means for you

**Money.** The team’s cost for the decision model was close to nothing. By my math from Kimura’s figures, a full daily test schedule would cost under $20 a year.

**Speed.** Each choice took the decision model about a third of a second. Most of each step went to tapping and waiting for the screen.

**Risk.** Every tap came with a percentage, and the tool refused an unsure move back. Code blocks the buttons that cost money. One slow payment screen slipped past at first, and Kimura closed the gap with three more rules.

**Customers.** Kimura found the tool most useful on paths people rarely take by hand. The team did not measure how often customers hit them.

**Revenue.** Not measured.

**Decision models in other processes**

- **Finance.** Ramp’s AI [sets up spending reports about six times faster](/blog/ramp-spend-reports-decision-model/) now that a decision model makes a chain of small choices.
- **Gaming.** CyberAgent [cut its AI screening bill for voice chat 85%](/blog/cyberagent-voice-chat-safety-decision-model/) with a decision model.
- **AI agents.** In a lab test, [a decision model picked an agent’s next steps](/blog/agent-next-step-decision-model/) and cut costs over 40%.

**The hard questions**

**Was this the live app?** No. It was a test copy of the app, in a test setup the company lent the intern.

**Did it find more bugs than people?** We don’t know. The team listed the kinds of bugs it found, not how many.

**Should the decision model run every test?** No. For a path that never changes, the fixed script was faster. The decision model earns its place where the path is not known in advance.

**How to make the change in your own process**

I drew these steps from how the team built its tool.

1. Find the work that is many small choices in a row, such as tapping through screens or filling in forms.
2. Write each choice as a short fixed list, such as tap, type, go back or finish.
3. Let a decision model choose, with a percentage on every answer.
4. Put hard limits in code: buttons it never presses, and a bar for unsure moves.
5. Decide “done” by what the screen shows, not by what the AI says.
6. Give the LLM the jobs that need words: writing the tests and explaining what broke.

### For your developer

Here is the pattern as code. The decision model chooses each step. Code enforces the limits and decides when a stage is done. This is my sketch, not the team’s code. Any gain from it in your work is expected, not measured.

```python
NEVER = ("buy", "delete", "leave", "sign in")

def run_stage(stage, read_screen, decide, act, max_steps=8):
    for _ in range(max_steps):
        screen = read_screen()                          # buttons and words as text
        if all(t in screen.text for t in stage.done_when):
            return "done"                               # code, not the model, decides done
        p = decide(screen, stage.goal)                  # decision model: a percentage per answer
        move, target = p.best("operation"), p.best("target")
        if move == "back" and p.sure("operation") < 0.7:
            move = "wait"                               # bar for unsure moves
        if target and (target.label.lower().startswith(NEVER) or target not in screen):
            continue                                    # hard limits live in code
        act(move, target)
    return "stuck"                                      # hand the record to the LLM to explain
```

The tool the team used to read and tap the screens is public: [cameroncooke/AXe on GitHub](https://github.com/cameroncooke/AXe), an open-source tool by Cameron Cooke, not ours. My worked example runs my sketch on a made-up app. It shows how to set the limits and the bar before you let a decision model explore. [Subscribe for access](/subscribe/).

### The fine print

- **The source.** every, Inc.’s tech blog, written by the intern who built the tool, in Japanese. I read it in full. The numbers here are from my reading of the Japanese text.
- **The models.** Jev chose each step. Claude, through Claude Code, was the LLM. The team uses it every day to write code, and Kimura ran it alone for comparison. The two did not run together in the trial.
- **The test setup.** A test copy of the app on a computer, in a setup the company lent for the trial. Not the live app, and no customers were involved.
- **The three times.** Two minutes of free exploring each. The LLM made 15 taps. The decision model made 40 to 50. One run each, as far as the write-up says.
- **The third of a second.** Average time per step in the set tests: about a third of a second for the decision model’s choice, about one second to tap, and about two seconds waiting for the screen. That is about a tenth of each step.
- **The walking test.** One test, logging 30 minutes of walking, went from about 47 seconds to about 33 seconds after fixes outside the decision model.
- **The cost.** Kimura put six tests run ten times a day at under 200 yen a month. I converted that at 150 yen to the dollar, the rate the write-up uses, and multiplied by twelve. The LLM’s cost per tap was far higher, in Kimura’s words, but the write-up gives no exact figure I could compare. 
- **The bugs.** The write-up names three kinds: the app freezing or showing errors, screens whose words don’t match the situation, and buttons read aloud by a file name. It gives no count.
- **What we don’t know.** How many bugs it found, how it does on the live app, and whether the team kept using it.
- **Other industries.** The Ramp, CyberAgent and lab-test figures come from earlier posts.
- **Independence.** Decision Layer, this blog, is not affiliated with every, Inc., TypeSafe or Anthropic.

### One next step

Stop using LLMs alone. If your team checks software or forms by clicking through them, does every click need an LLM? Let a decision model choose the clicks, and let the LLM explain what it found.

We show you how. My worked example sets the limits before a decision model explores. [Subscribe for access](/subscribe/).
