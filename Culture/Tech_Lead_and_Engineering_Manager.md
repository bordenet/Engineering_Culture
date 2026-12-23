# Tech Lead and Engineering Manager: Two Jobs, One Team

*Which decisions belong to whom, and who has to be heard first*

The tech lead is responsible for the technical direction: which approach, how good is good enough, which risks to take first. The engineering manager is responsible for the people and the conditions they work in: who's on what, whether they're growing, whether the load is fair, and whether the team delivers what the business needs.

That sounds clear until a project runs late. Then each of them assumes that a decision was theirs, or that it was the other's. Spend an hour filling this in while everyone is getting along.

| Decision | Decides | Must be heard |
|:--|:--|:--|
| Which design to use | Tech lead | The engineers building it |
| Whether to build it or buy it | Manager | Tech lead, the engineers |
| Whether it's technically ready | Tech lead | The engineers, manager |
| When customers get it, once it's ready | Product manager | Tech lead, manager |
| Who works on it | Manager | Tech lead, and the engineer |
| What gets dropped to make room | Manager | Product manager, tech lead |
| How someone is doing | Manager | Tech lead |
| Which kinds of change agents may merge alone | Tech lead | Manager |

Your answers may differ. What matters is one name in the middle column, and that the people on the right get their say before the decision is made.

## The rows that cause trouble

**Ready, and released.** These get treated as one decision, and they need different knowledge. The tech lead can say that a new search index returns wrong results for names with accents, and that it isn't ready until that's fixed. Whether customers can live with ties coming back in a different order is a product question. Ask it with ten examples.

**Who works on it.** The tech lead sees who would finish fastest. The manager also sees who needs the practice and who has carried the last three deadlines. When they disagree, the manager decides and tells the tech lead what it will cost the schedule.

**What agents may merge.** This is the newest row. Agents can merge low-risk changes, as long as a person decides which kinds qualify and answers for the list. That's a judgment about technical risk, so it belongs to the tech lead: small dependency updates that the tests cover and that [leave nothing behind after a rollback](./Bias_for_Action.md), perhaps, and nothing that touches payments. It also changes what several people do all day, which is why the manager has to be heard first. Put the list in the repository's own rules, so that no agent decides for itself what's on it. Everything else waits for a human reviewer.

## Two views of the same late project

Say the search project is three weeks late and the engineer running it has gone quiet. The tech lead asks what's wrong with the results. She finds one bug, one open question, and a design review, her own, that never asked for a comparison with the old index. The manager asks what's going on with the engineer. It turns out that he found the problem two weeks ago and thought he needed an answer before he could raise it.

The bug explains why the project is late, and the silence explains why nobody knew. They should compare notes every week, while things are going well, so that neither has to guess.

## When one person does both

On a small team it's often one person, and it's hard. Technical work goes best in long, quiet stretches. Managing goes best when people feel free to interrupt you.

If you hold both for now, say which one is talking: "I'm asking as your manager." Hand the technical decisions on one project to a senior engineer, and don't take them back. Notice which job you drop in a bad week, because that's the one to hire for.

If you have a choice, don't hold both for long. Charity Majors recommends [moving between the roles over a career](https://charity.wtf/p/the-engineer-manager-pendulum) instead of trying to do both at once. I agree with her.

---

## 🧭 Navigation

**🏠 [Engineering Culture](../README.md)** → **📂 [Culture](../README.md#culture)** → **📄 Tech Lead and Engineering Manager**

**Quick Links:** [🔝 Back to Top](#tech-lead-and-engineering-manager-two-jobs-one-team) | [💬 Feedback](https://github.com/bordenet/Engineering_Culture/issues/new)

**Related Topics:**
- [Leading Without Authority](./Leading_Without_Authority.md) - *Getting three teams to change when none of them report to you*
- [A Career Ladder Is a Compass](./A_Career_Ladder_Is_a_Compass.md) - *What to do with the lines that AI has made too easy to satisfy*
- [People-Process-Technology Triad](./People_-_Process_-_Technology_Triad.md) - *Getting the order right*

---

*Seen this go differently on your team? [Open an issue](https://github.com/bordenet/Engineering_Culture/issues/new) and tell me about it.*

***

*Licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Reuse freely; attribution appreciated, not required.*
