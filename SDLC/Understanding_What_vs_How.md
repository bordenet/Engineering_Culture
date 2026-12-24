# What vs. How: The Critical Distinction in Engineering Leadership

*Why confusing outcomes with implementation kills projects before they start*

A team can build a solution beautifully and leave the problem exactly where it was. It happens when a solution (the "how") arrives dressed as a problem (the "what"), and everyone starts work before anyone notices.

These days the solution may arrive already running. Here's an invented example that runs through the rest of this page. A product manager spends a weekend with a coding agent and brings a new login page to the Monday meeting. It has single sign-on, it looks great, and it works. "Can we ship this by the end of the month?" The room starts comparing identity providers before anyone asks what was wrong with the old login page.

## The What: The Outcome You Want

**The "what" is the outcome, and it leaves the solution open.** What problem are we solving, for whom, and how will we know it's solved?

For the login page, support has the answer. Customers open about 500 tickets a month because they can't get in. The support team can handle about 300 without pulling people off other work. So:

> Cut login tickets from 500 a month to 300 by the end of June, and get half of locked-out customers back in within five minutes, up from one in five.

Compare that with what the team was handed:

> Build single sign-on with OpenID Connect and integrate it with our services.

The second is a "how." It may even be the right one. You can't tell, because nothing in it says what would be better afterward.

The same swap happens all over engineering. "Migrate to microservices" is a "how." The "what" behind it might be to let product teams ship without coordinating database changes, and there's more than one way to get that.

A good "what" has a starting point, a target with a reason behind it, and a date. It also needs a second measure, because the first can be met badly. Tickets fall when the help link is hard to find. The five-minute measure catches that, as long as you start the clock at the first failed login and count people who never get back in as misses, whether or not they wrote to you.

## A Prototype Is a Question

The product manager was right to build the page. A working prototype gives people something to react to, and anyone with an idea can now make one. The mistake would be to treat it as the answer.

As a question, it's useful the same day. The team shows it to five customers, and some of them would rather talk about the old page. The password reset email is slow, so they ask for another one, and then another. The team goes back through last month's tickets and finds that email in a lot of them. Single sign-on wouldn't have made it any faster. (Before a prototype reaches all of your customers, read [Bias for Action](../Culture/Bias_for_Action.md).)

## The How: Several Ways to Get There

With the "what" settled, look for more than one way to reach it.

1. **Fix the reset flow.** Send the email right away, and write error messages that say what to do next. It's the smallest change and the quickest to measure.
2. **Add single sign-on.** This helps large customers most. It takes several weeks of integration and support work, whoever writes the code.
3. **Do the first now and decide on the second later.** Measure what's left after the reset fix.

Don't settle for the first workable idea, now that trying two is affordable. Choose between them on what customers get, what it costs, and what your team can support. If the strongest argument for an option is the technology in it, read [The People-Process-Technology Triad](../Culture/People_-_Process_-_Technology_Triad.md) first.

Product usually owns the "what" and engineering usually owns the "how," which is also how [planning documents](./Project_Planning_Mechanisms:_Documents.md#the-golden-rules) divide up. "The reset email should arrive within thirty seconds, even on Monday mornings" is a requirement. "Use a Redis queue" is a design, and that's engineering's to choose. Either side can question the other's choice if it brings evidence.

## Give the Agent the What, Too

"Add single sign-on to the login page" will get you single sign-on, and probably no mention of the slow email. Give the agent the problem:

> Customers open about 500 login tickets a month, and we want 300 by the end of June, with half of locked-out customers back in within five minutes. Here are last month's tickets and the login code. What would you try, and what would each option cost us?

Add the limits: what has to stay the same, what you can't spend, and which customers can't be disrupted. Include the reasons, and keep them [where your agents will read them](../AIEngineering/The_Evolution_of_AI-First_Thinking.md#human-ai-feedback-loops). An agent that knows only the "how" can't tell you when it has stopped making sense.

## Finish the Story

The team takes the third option and ships the reset fix in May. June ends at 340 tickets, down from 500 and short of the target, and a little under half of locked-out customers are back in within five minutes.

Because the "what" had numbers in it, the team can see that the first "how" helped and wasn't enough. The next step is to read the remaining tickets, before anyone reopens the weekend prototype. If large customers turn out to be struggling with accounts and passwords across hundreds of employees, single sign-on may be the right "how" after all.

## Additional Reading

- **[The PR-FAQ Mechanism](./The_PR-FAQ.md)** - Amazon's approach to defining "what" before exploring "how"
- **[The One-Pager](./The_One-Pager.md)** - Getting both what and how onto a single page
- **[Escaping the Build Trap](https://melissaperri.com/book)** by Melissa Perri - What happens when shipping becomes the goal

---

## 🧭 Navigation

**🏠 [Engineering Culture](../README.md)** → **📂 [SDLC](../README.md#sdlc)** → **📄 What vs. How**

**Quick Links:** [🔝 Back to Top](#what-vs-how-the-critical-distinction-in-engineering-leadership) | [📚 Additional Reading](#additional-reading) | [💬 Feedback](https://github.com/bordenet/Engineering_Culture/issues/new)

**Related Topics:**
- [What Should We Estimate When Code Is Cheap?](./What_to_Estimate_When_Code_Is_Cheap.md) - *Why much faster coding moves the delivery date less than you'd hope*
- [The PR-FAQ Mechanism](./The_PR-FAQ.md) - *Working backwards from the customer*
- [The One-Pager](./The_One-Pager.md) - *A forcing function for clarity*
- [People-Process-Technology Triad](../Culture/People_-_Process_-_Technology_Triad.md) - *Getting the order right*

---

*Have hard-won lessons about separating what from how? I'd love to hear them. [Open an issue](https://github.com/bordenet/Engineering_Culture/issues/new) to share.*

***

*Licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Reuse freely; attribution appreciated, not required.*
