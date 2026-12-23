# Leading Without Authority

*Getting three teams to change when none of them report to you*

An idea that needs other teams to change is a request for their time, and they get to decide whether it's worth it. AI makes it easier than ever to skip that part. In one morning, an engineer with agents can write a twelve-page standard and open a pull request in every repository it touches. The teams on the other end now have a document they didn't ask for and code that's theirs to look after.

Suppose the idea is a good one. Each team retires old API versions in its own way, and last quarter that broke two customers. A shared approach would give ninety days' notice, use one format, and list who's still calling the old version. Three teams would have to change: Orders, Identity, and Reporting. This is what it takes to get there.

## Listen before there's anything to defend

Have an agent do the preparation: a year of version changes, who called what, and where each team's habits differ. Then spend 45 minutes with each team asking why they do it their way.

There will be reasons. Orders already emails customers, from a list that's three years old. Identity can't promise ninety days when it's closing a security hole. Reporting likes the idea and is late on a migration.

Raised against a finished standard, those would be objections, and you'd be explaining them away. Raised first, they're the design. The security exception belongs in it, and a standard written in a morning would have left it out. What comes back to the teams should fit on [one page](../SDLC/The_One-Pager.md) and use their words.

## Be useful to one team

Ask one team what would help, and build that with them. For Reporting it's a small report that finds who's still calling an old version. This is where AI changes what a person without authority can offer. A few years ago you could bring advice. Now you can bring working code for a codebase you'd never opened, and stay for the review.

One team using it is worth more to the other two than any argument you could make.

## Put other people's names on it

Identity writes the security exception, because it knows the subject, and its name goes on it. Reporting tells the others how the report is working out. When someone asks later where this came from, several people should be able to say they built part of it.

## Borrow authority for what you can't settle

"Without authority" never quite means without anyone's. Tell your own manager early: what you're trying to do, how much time it will take, and what will wait. Will Larson's advice on [staying aligned with authority](https://staffeng.com/guides/staying-aligned-with-authority/) is to keep that conversation going all the time, so that the backing is there when you need it.

You'll need it when priorities collide. Reporting can help only if its migration slips another week, and that isn't yours to grant. Write down both costs, the slipped week and the next broken customer, fairly enough that Reporting agrees with every word. Then the two managers can decide in ten minutes.

## Count the cost, and accept a no

Doing it this way takes about three weeks and perhaps four days of your own time. The twelve-page version takes a morning, and then however long you spend chasing three teams who never agreed to it.

It may still end with a no. If Orders decides that its own process is good enough, ask what would change its mind, write that down, and carry on with the two teams who said yes. Two teams doing it well is a better result than three doing it to be polite. If Orders is the team that breaks the next customer, you'll have a report ready to offer. If it never does, Orders was right.

---

## 🧭 Navigation

**🏠 [Engineering Culture](../README.md)** → **📂 [Culture](../README.md#culture)** → **📄 Leading Without Authority**

**Quick Links:** [🔝 Back to Top](#leading-without-authority) | [💬 Feedback](https://github.com/bordenet/Engineering_Culture/issues/new)

**Related Topics:**
- [Disagree and Commit](./Disagree_and_Commit.md) - *How a team commits to a decision that some of them argued against*
- [Understanding Conway's Law](./Understanding_Conways_Law.md) - *Why team structure shapes systems*
- [The One-Pager](../SDLC/The_One-Pager.md) - *A forcing function for clarity*

---

*Seen this go differently on your team? [Open an issue](https://github.com/bordenet/Engineering_Culture/issues/new) and tell me about it.*

***

*Licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Reuse freely; attribution appreciated, not required.*
