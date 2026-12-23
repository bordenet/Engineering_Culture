# Heroics Are a Warning Sign

*What a rescue tells you about the system that needed one*

At iStreamPlanet, a few people [took on all the alarms themselves](../EngFundamentals/How_to_Construct_a_Useful_Dashboard.md#phase-5-implement-production-alerting). They burned out, and the alarms kept coming. What worked was spreading the load, and those same people helped lead us there.

Teams review failures. A rescue usually gets a thank-you message, so the thing that made it necessary is still there the next time. Review the rescue too. The example below is fictional and uses roughly the shape of a [COE](../SDLC/Mechanisms:_Building_Self-Correcting_Systems.md#blameless-post-incident-review). The incident under review is that it took a hero.

---

**What happened**

At 9:14 p.m. on Saturday, the order system stopped sending orders to the warehouse. Elena, who wasn't on call, saw the alert at dinner. She recognized the pattern, restarted three services in a particular order, and cleared a stuck queue by hand. Orders were moving again at 1:50 a.m.

**What went well**

Elena did. She gave up her evening, and customers got their orders because of it. Her manager thanked her on Monday and told her to take Tuesday off.

**What went wrong**

Sam was on call. Sam did everything the runbook said. The runbook says "restart the services" and doesn't mention that the order matters.

**Where we got lucky**

Elena looked at her phone. (Google's [example postmortem](https://sre.google/sre-book/example-postmortem/) has this heading. Borrow it.)

**Impact**

Orders were stuck for 4 hours and 36 minutes. Elena has been the unofficial backup for this system for two years, and each rescue takes her off the project she was hired to lead. Google's book is blunt about where [too much repeated work like this](https://sre.google/sre-book/eliminating-toil/) leads: burnout, stalled careers, and good people leaving.

**Why it took a hero**

The knowledge was in one place. Nobody hid it, and Elena would happily have told anyone who asked. She didn't know that it was unusual, and the rest of the team didn't know there was a question.

**Actions**

1. *Get it out of her head without giving her homework.* On Monday morning, an agent turns the commands, logs, and chat messages into a timeline and a draft runbook, and marks every step where it can't tell why she did something. Elena answers those. There are six. One of the answers is "because the queue refills from the cache, so if you clear it first, you'll ship everything twice," which nobody could have found in a log.

   Owner: Elena, for thirty minutes. Due Wednesday.

2. *Have Sam do it.* Same failure, test environment, a quiet afternoon. Elena may watch and may not touch the keyboard. Wherever Sam gets stuck, fix the runbook, the access, or the test environment. Then have an agent try the same drill and write down how far it gets. It will improve, and the team will know when it's ready to take the first ten minutes of a real one.

   Owner: Sam. Due next Thursday.

3. *Make the order stop mattering.* Two changes. Each service waits for the ones it depends on instead of failing when they aren't up yet. The warehouse checks every order's ID and ignores one it already has, so sending an order twice does no harm. After that, a cold restart in any order is safe, and most of the runbook can go.

   Owner: one engineer, by name, who isn't Elena. Two weeks, starting Monday. The returns report moves back two weeks to make room, and the product manager has agreed. It's done when Sam restarts the services in three different orders in the test environment and every order ships once.

4. *Find the next one.* Ask everybody whose vacation makes them nervous. Count the daytime rescues, too: the only person who can repair the team's agent setup, and the reviewer who reads twice their share because so much more is being written.

   Owner: the engineering manager. Due at the next one-on-ones.

---

Read the review out to the team, and start with what went well. In a month, when action 3 is done, thank that engineer in front of the same people. It won't make as good a story as Saturday night, so tell it on purpose.

---

## 🧭 Navigation

**🏠 [Engineering Culture](../README.md)** → **📂 [Culture](../README.md#culture)** → **📄 Heroics Are a Warning Sign**

**Quick Links:** [🔝 Back to Top](#heroics-are-a-warning-sign) | [💬 Feedback](https://github.com/bordenet/Engineering_Culture/issues/new)

**Related Topics:**
- [Mechanisms: Building Self-Correcting Systems](../SDLC/Mechanisms:_Building_Self-Correcting_Systems.md) - *Turning good intentions into systems*
- [The Myth of Hypercare](./The_Myth_of_Hypercare.md) - *Ownership after launch*
- [Growing Engineering Judgment When AI Writes the Code](./Growing_Engineering_Judgment.md) - *A letter to an engineer about two years in, with a note for their manager*

---

*Seen this go differently on your team? [Open an issue](https://github.com/bordenet/Engineering_Culture/issues/new) and tell me about it.*

***

*Licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Reuse freely; attribution appreciated, not required.*
