# What vs. How: The Critical Distinction in Engineering Leadership

*Why confusing outcomes with implementation kills projects before they start, and why it's easier than ever to do*

A team can build a solution beautifully and leave the problem exactly where it was. It happens when a solution (the "how") arrives dressed as a problem (the "what"), and everyone starts work before anyone notices.

It used to arrive as a sentence in a planning document. Now it can arrive already running. A product manager spends a weekend with a coding agent and brings a new login page to the Monday meeting. It has single sign-on, it looks great, and it works. "Can we ship this by the end of the month?" The room starts comparing identity providers, and nobody has asked what was wrong with the old login page.

## The What: The Outcome You Want

**The "what" is the outcome, and it leaves the solution open.** What problem are we solving, for whom, and how will we know it's solved?

For the login page, support has the answer. Customers open about 500 tickets a month because they can't get in. The support team can handle about 300 without pulling people off other work. So:

> Cut login tickets from 500 a month to 300 by the end of June, and get more locked-out customers back in within five minutes.

Compare that with what the team was handed:

> Build single sign-on with OpenID Connect and integrate it with our services.

The second is a "how." It may even be the right one. You can't tell, because nothing in it says what would be better afterward.

The same swap happens all over engineering:

| A "how" in disguise | The "what" behind it |
|:--|:--|
| Implement Kubernetes with GitOps | Cut deployment time from 2 hours to 15 minutes, with no downtime |
| Migrate to microservices | Let product teams ship without coordinating database changes |
| Build a real-time dashboard | Spot system problems before customers do |

A good "what" has a starting point, a target with a reason behind it, and a date. It also needs a second measure, because the first can be met badly. Tickets fall when the help link is hard to find. The five-minute measure catches that.

## A Prototype Is a Question

The product manager was right to build the page. A working prototype shows in thirty seconds what a requirements document struggles to explain in five pages, and anyone with an idea can now make one. The mistake would be to treat it as the answer.

As a question, it's useful the same day. The team shows it to five customers. Three of them say they already know their password. They were locked out because the reset email took ten minutes to arrive, and by then they'd asked for two more. The team counts last month's tickets, and 240 of the 500 mention that email.

Single sign-on wouldn't have fixed it. The prototype got the team in front of customers, and that did. (Before a prototype reaches all of your customers, read [Bias for Action](../Culture/Bias_for_Action.md).)

## The How: Several Ways to Get There

With the "what" settled, look for more than one way to reach it.

1. **Fix the reset flow.** Send the email right away, and write error messages that say what to do next. It's the smallest change and the quickest to measure.
2. **Add single sign-on.** This helps large customers most. It takes several weeks of integration and support work, whoever writes the code.
3. **Do the first now and decide on the second later.** Measure what's left after the reset fix.

Teams used to settle for the first workable idea because exploring another was expensive. An agent can lay out five, with the trade-offs of each, and have rough versions of two by tomorrow. Choose the technology last. [The People-Process-Technology Triad](../Culture/People_-_Process_-_Technology_Triad.md) explains why.

Product usually owns the "what" and engineering usually owns the "how," which is also how [planning documents](./Project_Planning_Mechanisms:_Documents.md#the-golden-rules) divide up. "The reset email should arrive within thirty seconds, even on Monday mornings" is a requirement. "Use a Redis queue" is a design, and the engineers who'll be paged about it should choose it. Either side can cross the line if it brings evidence.

## Give the Agent the What, Too

"Add single sign-on to the login page" will get you single sign-on. Nothing in that request invites the agent to mention the slow email. This does:

> Customers open about 500 login tickets a month, and we want 300 by the end of June. Here are last month's tickets and the login code. What would you try, and what would each option cost us?

Add the limits: what has to stay the same, what you can't spend, and which customers can't be disrupted. Include the reasons, and keep them [where your agents will read them](../AIEngineering/The_Evolution_of_AI-First_Thinking.md#human-ai-feedback-loops). An agent that knows only the "how" can't tell you when it has stopped making sense.

## Finish the Story

The team takes the third option. The reset fix ships in the second week of May. In June there are 290 login tickets, and most locked-out customers are back in within five minutes. The "what" is met.

So is single sign-on dead? The remaining tickets say no. Several of the largest customers can't remove a departing employee's access in one place, and that worries their security teams. That's a different problem with a different owner, and it deserves its own "what." The weekend prototype is a good start on the "how."

## Additional Reading

- **[The PR-FAQ Mechanism](./The_PR-FAQ.md)** - Amazon's approach to defining "what" before exploring "how"
- **[The One-Pager](./The_One-Pager.md)** - Getting both what and how onto a single page
- **[Escaping the Build Trap](https://melissaperri.com/book)** by Melissa Perri - What happens when shipping becomes the goal

---

## 🧭 Navigation

**🏠 [Engineering Culture](../README.md)** → **📂 [SDLC](../README.md#sdlc)** → **📄 What vs. How**

**Quick Links:** [🔝 Back to Top](#what-vs-how-the-critical-distinction-in-engineering-leadership) | [📚 Additional Reading](#additional-reading) | [💬 Feedback](https://github.com/bordenet/Engineering_Culture/issues/new)

**Related Topics:**
- [What Should We Estimate When Code Is Cheap?](./What_to_Estimate_When_Code_Is_Cheap.md) - *Why faster coding barely moves the delivery date, and what does*
- [The PR-FAQ Mechanism](./The_PR-FAQ.md) - *Working backwards from the customer*
- [The One-Pager](./The_One-Pager.md) - *A forcing function for clarity*
- [People-Process-Technology Triad](../Culture/People_-_Process_-_Technology_Triad.md) - *Getting the order right*

---

*Seen this go differently on your team? [Open an issue](https://github.com/bordenet/Engineering_Culture/issues/new) and tell me about it.*

***

*Licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Reuse freely; attribution appreciated, not required.*
