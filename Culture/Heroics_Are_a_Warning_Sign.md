# Heroics Are a Warning Sign

*An incident review for the night everything went right*

We're good at reviewing failures. When somebody saves the day, we tend to send a thank-you message and get on with the week.

Try giving the rescue the same attention as an outage. Below is a review in roughly the shape I'd use for a [COE](../SDLC/Mechanisms:_Building_Self-Correcting_Systems.md#blameless-post-incident-review), filled in for an imaginary Saturday. The incident under review is that it took a hero.

---

**What happened**

At 9:14 p.m. on Saturday, the order system stopped taking payments. Elena, who wasn't on call, saw the alert at dinner. She recognized the pattern, restarted three services in a particular order, and cleared a stuck queue by hand. Payments resumed at 1:50 a.m.

**What went well**

Elena did. She gave up her evening for customers she'll never meet and for teammates who were asleep. Her manager thanked her on Monday for exactly that, in those words, and told her to take Tuesday off.

**What went wrong**

Sam was on call. Sam did everything the runbook said. The runbook says "restart the services" and doesn't mention that the order matters.

**Where we got lucky**

Elena looked at her phone.

Google's SRE teams put [this heading](https://sre.google/sre-book/example-postmortem/) in their postmortems, and I'd argue it's the most useful one on the page. Everything above it describes a good outcome. This line tells you that for months, without anyone choosing it, the plan for a payment outage has been one person's dinner.

**Impact**

Payments were down for four and a half hours. There's a second impact that doesn't show up on a dashboard. Elena hasn't taken a holiday without her laptop in two years. She keeps getting pulled off the project she's excited about. Google's book is blunt about where [too much of this work](https://sre.google/sre-book/eliminating-toil/) leads: burnout, stalled careers, and good people leaving.

**Why it took a hero**

The knowledge was in one place. Nobody hid it, and Elena would happily have told anyone who asked. She didn't know that it was unusual, and the rest of the team didn't know there was a question.

**Actions**

1. *Get it out of her head without giving her homework.* On Monday morning, an agent turns the commands, logs, and chat messages into a timeline and a draft runbook, and marks every step where it can't tell why she did something. Elena answers those. There are six. One of the answers is "because the queue refills from the cache, so if you clear it first, you'll charge people twice," which nobody could have found in a log.

   Owner: Elena, for thirty minutes. Due Wednesday.

2. *Have Sam do it.* Same failure, test environment, a quiet afternoon. Elena may watch and may not touch the keyboard. She'll find this harder than Saturday. Wherever Sam gets stuck, the runbook is wrong.

   Owner: Sam. Due next Thursday.

3. *Remove the order dependency.* The best runbook is the one you delete.

   Owner: the team, and it goes in the next plan ahead of a feature. If it doesn't fit, then the plan is Elena again, and we should write that down and show it to the product manager.

4. *Find the next one.* Ask everybody whose vacation makes them nervous. Include the daytime heroes: the only person who can repair the team's agent setup, and the reviewer who reads twice their share because so much more is being written.

   Owner: the engineering manager. Due at the next one-on-ones.

**Could an agent have handled it?**

Someone always asks, and it belongs in the review. In [a 2026 benchmark](https://arxiv.org/html/2607.28545) of on-call investigation, the best agent tested found the true cause in about 25% of medium-difficulty cases and 10% of hard ones. On a small subset, a newer model got 41%, where one of the original group had managed 25%. I wouldn't hand over the pager on those numbers, and I wouldn't bet against the next set.

It's worth noticing that actions 1 to 3 are also how you'd get ready. An agent that knows why the order matters is a lot more use at 9:14 on a Saturday than one that has only read "restart the services." We'll rerun the exercise from action 2 with an agent in Sam's chair each quarter, and write down how far it gets.

---

When you read the review out to the team, start with "what went well," and take your time over it. Then make sure the engineer who spends two weeks on action 3 gets thanked just as warmly, in front of the same people. There won't be a dramatic story to tell about it. "Nobody has been paged for payments since March" will have to do.

---

## 🧭 Navigation

**🏠 [Engineering Culture](../README.md)** → **📂 [Culture](../README.md#culture)** → **📄 Heroics Are a Warning Sign**

**Quick Links:** [🔝 Back to Top](#heroics-are-a-warning-sign) | [💬 Feedback](https://github.com/bordenet/Engineering_Culture/issues/new)

**Related Topics:**
- [Mechanisms: Building Self-Correcting Systems](../SDLC/Mechanisms:_Building_Self-Correcting_Systems.md) - *Turning good intentions into systems*
- [The Myth of Hypercare](./The_Myth_of_Hypercare.md) - *Ownership after launch*
- [Growing Engineering Judgment When AI Writes the Code](./Growing_Engineering_Judgment.md) - *A letter to an engineer about two years in*

---

*Seen this go differently on your team? [Open an issue](https://github.com/bordenet/Engineering_Culture/issues/new) and tell me about it.*

***

*Licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Reuse freely; attribution appreciated, not required.*
