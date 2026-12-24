# Leading Without Authority

*Getting other teams to change when they don't report to you*

At Stash, every team was told to define its own SLOs, and that those SLOs would be its "report card." The teams went off and did it alone, and the platform ended up with [gaps everywhere and no end-to-end view](../EngFundamentals/How_to_Construct_a_Useful_Dashboard.md#phase-3-study-data-and-establish-thresholds). We formed an Operational Excellence community and built all our dashboards as JSON in git, so any team could borrow another team's work and customize it. That changed the dynamic. When one team figured something out, everyone benefited.

An idea that needs other teams to change is a request for their time, and they get to decide whether it's worth it. AI has made that easier to forget. In one morning, an engineer with agents can write a twelve-page standard and open a pull request in every repository it touches. The teams on the other end get a document they didn't ask for and code they'll have to look after.

## Listen first

Suppose you want every team to retire old API versions the same way. Read the last year of version changes first, so you know who called what and which customers got hurt. Then ask each team why they do it their way, and expect good reasons. A team that's closing a security hole can't promise ninety days' notice, for example. Write the standard after those conversations, with the exceptions already in it, and keep it to [one page](../SDLC/The_One-Pager.md).

## Be useful to one team

Ask one team what would help, and build that with them. With an agent's help, you can bring working code to a codebase you've never opened, and stay for the review. A report of who still calls an old version would be about the right size. Keep it small, because they'll own it once it's merged. The other teams will ask them whether it works, and will believe them sooner than you.

## Put other people's names on it

Whoever knows the security problem best should write the security exception, and their name should go on it. Let the first team tell the others how the report is working out. When someone asks later where this came from, several people should be able to say they built part of it.

## Borrow authority for what you can't settle

Tell your own manager early what you're trying to do, how much time it will take, and what will wait. Will Larson's advice on [staying aligned with authority](https://staffeng.com/guides/staying-aligned-with-authority/) is to keep that conversation going all the time, so that the backing is there when you need it.

You'll need it when priorities collide. If helping you means a team's migration slips by a week, that week isn't yours to grant. Write down both costs, the slipped week and the risk to customers, fairly enough that the team agrees with every word. Then let the managers decide.

## Accept a no

Expect weeks of this, most of them spent waiting for gaps in other people's calendars, and it may still end with a no. [Ask what would change their mind](./Disagree_and_Commit.md), and carry on with the teams that said yes.

Escalate only when the no creates a risk that the team can't accept on the company's behalf. If its list of affected customers is years out of date, some of them will be broken without warning, whatever format the notice takes. Take that to somebody who can accept the risk, along with the cost of fixing it, and leave the rest of the team's process alone.

---

## 🧭 Navigation

**🏠 [Engineering Culture](../README.md)** → **📂 [Culture](../README.md#culture)** → **📄 Leading Without Authority**

**Quick Links:** [🔝 Back to Top](#leading-without-authority) | [💬 Feedback](https://github.com/bordenet/Engineering_Culture/issues/new)

**Related Topics:**
- [Disagree and Commit](./Disagree_and_Commit.md) - *How a team commits to a decision that some of them argued against*
- [Understanding Conway's Law](./Understanding_Conways_Law.md) - *Why team structure shapes systems*
- [The One-Pager](../SDLC/The_One-Pager.md) - *A forcing function for clarity*

---

*Have hard-won lessons about working across teams? I'd love to hear them. [Open an issue](https://github.com/bordenet/Engineering_Culture/issues/new) to share.*

***

*Licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Reuse freely; attribution appreciated, not required.*
