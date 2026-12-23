# What vs. How: The Critical Distinction in Engineering Leadership

*Why confusing outcomes with implementation kills projects before they start, and why it's easier than ever to do*

A product manager opens the Monday meeting by sharing their screen. Over the weekend, with the help of a coding agent, they built a new login page. It has single sign-on, it looks great, and it works. "Can we ship this by the end of the month?"

It's an impressive piece of work, and everyone in the room starts talking about identity providers. Twenty minutes later somebody asks what was wrong with the old login page.

In my observation, a lot of engineering disasters begin this way: a solution (the "how") arrives dressed as a problem (the "what"). The team builds it beautifully, then discovers that it doesn't solve the thing that was hurting. What's new is that the solution can now arrive already running.

## The What: The Outcome You Want

**The "what" is the outcome, and it leaves the solution open.** What problem are we solving, for whom, and how will we know it's solved?

For the login page, it turns out to be this:

> Reduce customer support tickets about login by 40% by the end of the second quarter.

Compare that with the version the team was handed:

> Build single sign-on with OAuth 2.0 and integrate it with our services.

The second one is a "how." It may even be the right one. You can't tell, because nothing in it says what would be better afterward.

The same swap happens all over engineering:

| A "how" in disguise | The "what" behind it |
|:--|:--|
| Implement Kubernetes with GitOps | Cut deployment time from 2 hours to 15 minutes, with no downtime |
| Migrate to microservices | Let product teams ship without coordinating database changes |
| Build a real-time dashboard | Spot system problems before customers do |

A good "what" has a number, a date, and room for more than one answer.

## A Prototype Is a Great Question

Should the product manager have stayed away from the keyboard? I hope not. A working prototype can show in thirty seconds what a requirements document struggles to explain in five pages. It lets people react to something real, and it's a wonderful development that anyone with an idea can now make one.

Treat it as a question. "Is this the experience customers need?" is something you can take to five customers this afternoon. When the team does, three of them say they already know their password. They're locked out because the reset email takes ten minutes to arrive, and by then they've asked for two more.

Single sign-on wouldn't have touched that. The prototype still did its job. It got the team in front of customers on Monday.

## The How: Several Ways to Get There

Now that the "what" is clear, look for more than one way to reach it. For the login tickets, there are at least three:

1. **Fix the reset flow.** Send the email right away, and write error messages that say what to do next. About a week, with little risk.
2. **Add single sign-on.** This helps large customers most, and it's several weeks of integration and support work, whoever writes the code.
3. **Do the first now and plan the second.** Measure what's left after the reset fix, then decide.

Agents make this step much better than it used to be. You can ask for five approaches, with the trade-offs of each, and have rough versions of two of them by tomorrow. Teams used to settle for the first workable idea because exploring a second one was expensive.

When you choose, take the constraints in order: what the business needs, what the team can support, what the existing systems allow, and then what you'd enjoy building. Most of us feel the pull to start from the bottom of that list. New technology is fun, and curiosity is much of what makes engineers good. It just works better when it's pointed at the problem.

## Tell the Agent the What

The distinction also decides how much good you get from an agent.

"Add single sign-on to the login page" will get you single sign-on. The agent has no reason to mention the slow email. Try this instead:

> Customers are opening too many support tickets about login. We want 40% fewer by the end of June. Here are last month's tickets and the login code. What's causing them, and what are our options? Stop there, so we can choose one together.

Now you've given it a problem, and there's a fair chance it finds the email queue before you do. Put the limits in as well: what has to stay the same, what you can't spend, and which customers can't be disrupted.

Write those down somewhere the next person and the next agent can both read. An instruction with no reason behind it gets followed right up to the point where it stops making sense, and a reader who only has the "how" can't tell when that is.

## Who Holds Which Part

Product usually owns the "what," and engineering usually owns the "how." With prototypes flying in both directions, it pays to be clear about where one ends.

If a product manager needs customers to get a reset email quickly, "it should arrive within thirty seconds, even on Monday mornings" is a requirement. "Use a Redis queue" is a design. The first leaves engineers free to find the simplest answer, and they're the ones who'll be paged about it. If a requirement shows up with a design inside, ask kindly what the design is meant to achieve. There's usually a good reason in there.

It goes the other way, too. When engineers say "customers don't need that," they've stepped into the "what," and they should bring evidence like anyone else.

## Keeping Them in Order

Before the technical discussion starts, ask:

- What problem are we solving, and who has it?
- What happens if we do nothing?
- How will we know it worked, and when will we look?
- What are two other ways to get the same result?

Then build something, measure it against the first three answers, and change the "how" if it isn't getting you there. Sometimes what you learn changes the "what" as well. That's healthy, provided you say so and write down the new one.

The more of the "how" your agents can take on, the more rides on that list. It's the part they'll be working from.

So lead with what, and then figure out how. And in the next Monday meeting, be the one who asks about the old login page in the first minute instead of the twentieth.

## Additional Reading

- **[The PR-FAQ Mechanism](./The_PR-FAQ.md)** - Amazon's approach to defining "what" before exploring "how"
- **[The One-Pager](./The_One-Pager.md)** - Getting both what and how onto a single page
- **[Working Backwards](https://www.workingbackwards.com/)** by Colin Bryar and Bill Carr - Starting from the customer and working back to the implementation
- **[Escaping the Build Trap](https://melissaperri.com/book)** by Melissa Perri - What happens when shipping becomes the goal

---

## 🧭 Navigation

**🏠 [Engineering Culture](../README.md)** → **📂 [SDLC](../README.md#sdlc)** → **📄 What vs. How**

**Quick Links:** [🔝 Back to Top](#what-vs-how-the-critical-distinction-in-engineering-leadership) | [📚 Additional Reading](#additional-reading) | [💬 Feedback](https://github.com/bordenet/Engineering_Culture/issues/new)

**Related Topics:**
- [What Should We Estimate When Code Is Cheap?](./What_to_Estimate_When_Code_Is_Cheap.md) - *One feature, nine working days, and half a day of coding*
- [The PR-FAQ Mechanism](./The_PR-FAQ.md) - *Working backwards from the customer*
- [The One-Pager](./The_One-Pager.md) - *A forcing function for clarity*
- [People-Process-Technology Triad](../Culture/People_-_Process_-_Technology_Triad.md) - *Getting the order right*

---

*Seen this go differently on your team? [Open an issue](https://github.com/bordenet/Engineering_Culture/issues/new) and tell me about it.*

***

*Licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Reuse freely; attribution appreciated, not required.*
