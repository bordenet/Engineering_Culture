# Which Agile Rituals Still Earn Their Place?

*Which meetings to shrink, which to protect, and how to count what you save*

A meeting earns its place when something gets decided or changed in it that wouldn't have been otherwise. Learning something that nobody had written down counts, too. Reading out what's already on the board doesn't, now that an agent can summarize it. A meeting with nothing else in it is [process theater](../Culture/People_-_Process_-_Technology_Triad.md#anti-pattern-2-process-theater).

Here's that test applied to an invented team of eight, which has already bent Scrum to suit itself. The figures are person-hours in an average week.

| Meeting | Now | After | What changes |
|:--|--:|--:|:--|
| Planning, 1 hour | 8 | 4 | Starts from a backlog an agent has prepared |
| Standup, three times, 20 minutes | 8 | 2 | Five minutes, surprises only |
| Refinement, 90 minutes | 12 | 3 | Two people for half an hour, then everyone for 15 minutes |
| Demo, 1 hour | 8 | 9 | Someone from support joins |
| Retrospective, 1 hour every two weeks | 4 | 4 | Starts from evidence |
| Reading the agents' summaries | 0 | 2 | New work, and easy to forget |
| **Total** | **40** | **24** | |

That's 16 hours a week back, on paper. Put your own meetings in the first column before you believe it, and count the reading.

## Shrink standup and refinement

Most of a standup is a report of what's already on the board. An agent can write that, as long as the board is accurate. Keep the part it can't see: what you're about to change, what you're unsure of, and whom you need. "I'm changing how we store customer addresses" is worth interrupting eight people for, because one of them may be reading from that column. When everyone runs several agents, two people can collide before lunch on work that neither has mentioned.

Refinement splits in two. An agent drafts the stories, the acceptance criteria, and the edge cases, and two people who know the area correct them. Everyone else needs only the questions those two couldn't answer. If the question is "how big is it?", read [What Should We Estimate When Code Is Cheap?](./What_to_Estimate_When_Code_Is_Cheap.md) first.

There's a cost. New engineers learn how a system fits together by listening to refinement. Give them one of the two reviewer seats, in rotation.

## Protect planning, the demo, and the retrospective

**Planning** gets shorter when the backlog arrives ready, and harder when building gets faster. Limited capacity used to settle a lot of arguments. Now more ideas look affordable, and the team has to say no on purpose. The [Scrum Guide](https://www.scrumguides.org/scrum-guide.html) starts with why the sprint is valuable. Start your half hour there, too.

**The demo** is where the team watches somebody use what it built. Hand the mouse to a person from support and stay quiet. A recording can show the feature working. It can't show the visitor hesitating over the wrong button, and that hesitation can change next week's priorities.

**The retrospective** gets better evidence. A team used to work from whatever it could remember. An agent can read two weeks of tickets, review comments, and failed builds, and report that eleven builds failed on one unreliable test, up from three. The team still has to explain why nobody said anything. Pick one change, write down what you expect it to do, and open the next retrospective by checking.

## Change one thing at a time

Change one or two meetings, wait a month, and ask what people miss. If they no longer know what anyone is working on, put the meeting back. A team spread over eleven time zones will want more of this in writing. A team that formed last month should keep the longer standup, because its members are still learning how to work together.

---

## 🧭 Navigation

**🏠 [Engineering Culture](../README.md)** → **📂 [SDLC](../README.md#sdlc)** → **📄 Which Agile Rituals Still Earn Their Place?**

**Quick Links:** [🔝 Back to Top](#which-agile-rituals-still-earn-their-place) | [💬 Feedback](https://github.com/bordenet/Engineering_Culture/issues/new)

**Related Topics:**
- [What Should We Estimate When Code Is Cheap?](./What_to_Estimate_When_Code_Is_Cheap.md) - *Why much faster coding moves the delivery date less than you'd hope*
- [Mechanisms: Building Self-Correcting Systems](./Mechanisms:_Building_Self-Correcting_Systems.md) - *Turning good intentions into systems*

---

*Seen this go differently on your team? [Open an issue](https://github.com/bordenet/Engineering_Culture/issues/new) and tell me about it.*

***

*Licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Reuse freely; attribution appreciated, not required.*
