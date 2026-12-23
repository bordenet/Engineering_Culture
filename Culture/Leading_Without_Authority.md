# Leading Without Authority

*Getting three teams to change when none of them report to you*

An idea that needs other teams to change is a request for their time, and they get to decide whether it's worth it. AI makes that easy to forget. In one morning, an engineer with agents can write a twelve-page standard and open a pull request in every repository it touches. The teams on the other end now have a document they didn't ask for and code that's theirs to look after.

Suppose the idea is a good one. Each team retires old API versions in its own way, and last quarter that broke two customers. A shared approach would give ninety days' notice, use one format, and list who's still calling the old version. Three teams would have to change: Orders, Identity, and Reporting. This is what it takes to get there.

## Listen before there's anything to defend

Read the last year of version changes first, so you know who called what and which customers got hurt. Then spend 45 minutes with each team asking why they do it their way.

There will be reasons. Orders already emails customers, from a list that's three years old. Identity can't promise ninety days when it's closing a security hole. Reporting likes the idea and is late on a migration.

If the standard were already written, you'd be explaining these away. Instead they go into it. A standard written in a morning would have left out the security exception. What comes back to the teams should fit on [one page](../SDLC/The_One-Pager.md) and use their words.

## Be useful to one team

Ask one team what would help, and build that with them. Reporting asks for a small report that finds who's still calling an old version. This is where AI changes what a person without authority can offer. With an agent's help, you can bring working code to a codebase you'd never opened, and stay for the review. Keep it small, because Reporting will own it once it's merged.

The first run finds four callers that weren't on anybody's list, and one of them is a customer. When the other two teams ask whether it works, they can ask Reporting.

## Put other people's names on it

Identity writes the security exception, because it knows the subject, and its name goes on it. Reporting tells the others how the report is working out. When someone asks later where this came from, several people should be able to say they built part of it.

## Borrow authority for what you can't settle

"Without authority" never quite means without anyone's. Tell your own manager early: what you're trying to do, how much time it will take, and what will wait. Will Larson's advice on [staying aligned with authority](https://staffeng.com/guides/staying-aligned-with-authority/) is to keep that conversation going all the time, so that the backing is there when you need it.

You'll need it when priorities collide. Reporting can help only if its migration slips another week, and that isn't yours to grant. Write down both costs, the slipped week and the next broken customer, fairly enough that Reporting agrees with every word. Then the two managers can decide whether the week is worth it. Here they agree to it, and Reporting's manager tells the people waiting on the migration.

## Count the cost, and accept a no

Expect weeks, most of them spent waiting for a gap in other people's calendars, and several days of your own time. The twelve-page version takes a morning, and then however long you spend chasing three teams who never agreed to it.

It may still end with a no. Say Orders decides that its own process is good enough. [Ask what would change its mind](./Disagree_and_Commit.md), and carry on with the two teams who said yes.

That's fine for a shared format. It isn't fine for the list of customers that's three years out of date, because a customer who's missing from it can be broken without warning. A team can decline your standard. It can't quietly accept that risk for the whole company. Take it to the person who can, with the cost of fixing it, and let them decide in the open.

Here that's the director, who gives Orders a month to fix the list and lets it keep its own format. You set out to change three teams. You have two on a shared standard, and customers of all three will hear before something they use goes away.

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
