# What Should We Estimate When Code Is Cheap?

*Why faster coding barely moves the delivery date, and what does*

Story points mostly measure how hard something is to build. Customers wait for everything else as well: the decisions, the reviews, the approvals, and the rollout. As agents shorten the building, those other steps become most of the wait.

Take an export feature that needs a security decision. The numbers are invented to show the arithmetic.

| Step | Working days |
|:--|--:|
| Agree on which columns and which rows | 2 |
| Write and test the code, with an agent | 0.5 |
| Wait for a review | 1.5 |
| Review, and fix what it finds | 1 |
| Security decides who may export | 2 |
| Roll out in stages | 2 |
| **Total** | **9** |

If the coding took three days by hand, the total was eleven and a half. The code arrives six times faster and the feature arrives about 22% sooner. Doubling the coding speed again would save another quarter of a day. Halving the review and the wait for it would save a day and a quarter. Asking security on day one, while the customer is still choosing columns, could save two.

A planning meeting that debates whether this is a three or a five is estimating the second row.

## Forecast from finished work

When someone asks when it will be ready, answer from history. Take the last twenty comparable items and measure each one from the day somebody started to the day a customer could use it. If 17 of the 20 took eleven days or fewer, you can say, "We finish work like this within eleven days about 85% of the time." The review queue is already in there, along with the week that security was away.

Twenty items make a rough guide. If something has changed since then, ask which rows it changed. For a team that adopted agents in September, July's coding times are history. July's security queue may still be the best evidence you have.

## Keep the argument that estimating used to start

Pointing sessions do one thing well. Somebody says two, somebody else says eight, and the eight knows something. Ask for that directly:

- **What would make this take three times as long?** One customer has four million deliveries. An engineer can try an export that size the same day.
- **Who outside the team has to say yes?** Security does, so ask them now.

If points still start that conversation on your team, keep them, and give everyone else dates and likelihoods. Don't turn velocity into a target. When one five-point story takes an hour with an agent and the next takes three days, the number no longer describes the work. Ron Jeffries, who may have invented story points, has [said that he's sorry if he did](https://ronjeffries.com/articles/019-01ff/story-points/Index.html).

## Watch the queue

Faster coding can make the total worse. If everyone produces changes several times faster and the same people review them, the waiting row grows until it eats the gains. Count what's been started and not finished, and when the count climbs, finish something before you start more. Keep changes small, too. DORA's researchers call [small batches](https://dora.dev/capabilities/working-in-small-batches/) a safety net for teams adopting AI, since a huge change is hard to review and test however quickly it was written.

## Measure your own speedup

Nobody can give you a reliable figure for how much faster AI will make your team. METR, a research group, [watched 16 experienced open-source developers](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) in early 2025 and found that AI made them 19% *slower*. In February 2026 it [said](https://metr.org/blog/2026-02-24-uplift-update/) that developers were likely faster by then, but that its new data was only very weak evidence of how much. One reason was that so many of them declined to work without AI.

Fill in the table for the last feature you shipped. It takes an hour, and it will tell you more about your team than either study.

---

## 🧭 Navigation

**🏠 [Engineering Culture](../README.md)** → **📂 [SDLC](../README.md#sdlc)** → **📄 What Should We Estimate When Code Is Cheap?**

**Quick Links:** [🔝 Back to Top](#what-should-we-estimate-when-code-is-cheap) | [💬 Feedback](https://github.com/bordenet/Engineering_Culture/issues/new)

**Related Topics:**
- [Which Agile Rituals Still Earn Their Place?](./Which_Agile_Rituals_Still_Earn_Their_Place.md) - *Sixteen hours a week that one team could get back, and the meetings worth protecting*
- [What vs. How](./Understanding_What_vs_How.md) - *Why confusing outcomes with implementation kills projects before they start, and why it's easier than ever to do*

---

*Seen this go differently on your team? [Open an issue](https://github.com/bordenet/Engineering_Culture/issues/new) and tell me about it.*

***

*Licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Reuse freely; attribution appreciated, not required.*
