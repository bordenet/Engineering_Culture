# Tech Lead and Engineering Manager: Two Jobs, One Team

*The same late project, seen from two chairs*

A search rewrite is three weeks late. The new index is fast, but it returns different results from the old one about 4% of the time. Jonah, who's leading the work, has gone quiet. The product manager has promised a customer a date.

## From the tech lead's chair

What's in the 4%?

She has an agent pull 200 mismatches and sort them. Most are ties that came back in a different order. A few dozen are product names with accents in them, and those are simply wrong. A project that felt vaguely behind turns out to have one bug and one open question. She settles the question herself (a different order is fine) and writes down why.

Then she looks at how it got this far. The old and new results should have been compared from the first week. The design didn't mention it, and she approved the design. She'll say so at the review, and she'll fix the template.

She's responsible for the technical direction: which approach, how good is good enough, which risks to take and in what order. She has no direct reports. People follow her decisions because they've tended to work out, and because she explains them.

## From the manager's chair

What's going on with Jonah?

It's his first time leading something this big. He used to ask questions all day, and he's stopped. The manager could have an agent summarize his last month of commits, and it would tell her a good deal about the index. She takes him for a walk.

It turns out that he found the mismatches two weeks ago and believed he needed an answer before he could raise them. She tells him that raising them *is* leading, and that she should have said so when he took this on. Tomorrow he'll present the 4% to the team, with the tech lead next to him. The manager will call the product manager about the date, so that he doesn't have to.

She's responsible for the people and for the conditions they work in: who's on what, whether they're growing, whether the load is fair, and whether the team is delivering what the business needs. If Jonah is somewhere else a year from now because of how this month went, that's hers.

## Between the chairs

Neither of them had the whole picture. The tech lead alone would have fixed the bug and left Jonah to sit on the next one for another two weeks. The manager alone would have cheered him up about a search page that can't find a café.

Where these two roles rub, it's usually over a decision that each assumed was theirs. It's worth an hour, before there's a disagreement, to fill in something like this:

| Decision | Decides | Must be heard |
|:--|:--|:--|
| Which design to use | Tech lead | The engineers building it |
| Whether it's good enough to ship | Tech lead | Manager, product manager |
| Who works on it | Manager | Tech lead, and the engineer |
| What gets dropped to make room | Manager, with product | Tech lead |
| How someone is doing | Manager | Tech lead |
| What agents may do unsupervised | Tech lead | Manager |

The last row is the newest and the least settled. Letting agents merge low-risk changes is a technical risk, so I've given it to the tech lead. It also changes what several people do all day, which is why the manager has to be heard before it happens. I'd revisit that row every quarter.

## One person in both chairs

On a small team it's often one person, and AI makes that more workable than it was. The status reports, the dependency charts, and the first pass on a design review can all be prepared for you.

What's left is the part that needs your full attention, and the two jobs want different kinds. Technical work goes best in long, quiet stretches. Managing goes best when people feel free to interrupt you. Charity Majors has written well about [moving between them over a career](https://charity.wtf/p/the-engineer-manager-pendulum) instead of trying to do both at once, and I think she's right about most teams.

If you do hold both, tell people which one is talking. "I'm asking as your manager" takes four seconds. Give the technical decisions on one project to a senior engineer, and mean it. And notice which job you drop in a bad week. If it's Jonah's walk every time, you've learned that the team needs a second person, and which chair to fill.

---

## 🧭 Navigation

**🏠 [Engineering Culture](../README.md)** → **📂 [Culture](../README.md#culture)** → **📄 Tech Lead and Engineering Manager**

**Quick Links:** [🔝 Back to Top](#tech-lead-and-engineering-manager-two-jobs-one-team) | [💬 Feedback](https://github.com/bordenet/Engineering_Culture/issues/new)

**Related Topics:**
- [Leading Without Authority](./Leading_Without_Authority.md) - *Two messages about the same idea*
- [A Career Ladder Is a Compass](./A_Career_Ladder_Is_a_Compass.md) - *Four lines from a typical ladder, rewritten*
- [People-Process-Technology Triad](./People_-_Process_-_Technology_Triad.md) - *Getting the order right*

---

*Seen this go differently on your team? [Open an issue](https://github.com/bordenet/Engineering_Culture/issues/new) and tell me about it.*

***

*Licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Reuse freely; attribution appreciated, not required.*
