# What Should We Estimate When Code Is Cheap?

*One feature, nine working days, and half a day of coding*

A logistics customer wants to export its delivery records to a spreadsheet, and only certain people should be able to do it. The numbers below are invented, but I doubt they'll shock you.

| Step | Working days |
|:--|--:|
| Agree on which columns and which rows | 2 |
| Write and test the code, with an agent | 0.5 |
| Wait for a review | 1.5 |
| Review, and fix what it finds | 1 |
| Security decides who may export | 2 |
| Roll out in stages | 2 |
| **Total** | **9** |

By hand, the coding would have taken three days and the total would have been eleven and a half. The code arrived six times faster. The feature arrived about 22% sooner.

During planning, the team spent ten minutes debating whether this was a three or a five. They were estimating row two.

## Forecasting row seven

Whoever asked "when will it be ready?" was asking about the total. The most reliable way I know to answer is to look up how long similar work has taken, from the day somebody started to the day a customer could use it.

Take the last twenty comparable items and sort them. Suppose half were done within six working days, and 17 of the 20 within eleven. You can now say, "We finish work like this within eleven days about 85% of the time." The review queue is in there, along with the week that security was at a conference. Nobody had to guess, and nobody had to convert points into anything.

Twenty items make a rough guide, and only if they're recent. A team that adopted agents in September shouldn't be forecasting from July. Neither should one that switched to a much better model last month.

## What the estimate was really for

I'd miss one thing about pointing sessions: the moment when somebody says two and somebody else says eight. The eight usually knows something. Here, it's that one customer has four million deliveries.

You can go looking for that directly, with questions such as "What would make this take three times as long?" and "Who outside the team has to say yes?" The first one turns up the four million rows, and an engineer can try an export that size the same day instead of arguing about it. The second one turns up security.

Suppose the team asks both on day one. Security starts deciding while the customer is still choosing columns, so those two rows overlap. An agent does a first review within minutes and the routine problems are fixed before a person looks, so the wait and the review shrink. I'll guess at half.

| Step | Before | After |
|:--|--:|--:|
| Columns and rows, with security deciding alongside | 4 | 2 |
| Write and test the code | 0.5 | 0.5 |
| Wait for a review, review, fix | 2.5 | 1.25 |
| Roll out in stages | 2 | 2 |
| **Total** | **9** | **5.75** |

That's 36% sooner, and nobody typed any faster.

## Two things that will spoil it

**A longer queue.** If everyone produces changes several times faster and the same people review them, the waiting row grows until it eats the gains. Count what's been started and not finished, and when the count climbs, finish something. Keep changes small, too. DORA's researchers call [small batches](https://dora.dev/capabilities/working-in-small-batches/) a safety net for teams adopting AI, since a huge change is hard to review and test however quickly it was written.

**A velocity target.** Velocity helps a team plan when points and effort move together. When one five-point story takes an hour with an agent and the next takes three days, they don't, and turning the number into a goal makes it worse. Ron Jeffries, who may have invented story points, has [said that he's sorry if he did](https://ronjeffries.com/articles/019-01ff/story-points/Index.html). If they start useful conversations on your team, keep them, and use dates and likelihoods with everyone else.

## How far to trust any of this

Be skeptical of anyone's figure for how much faster AI makes a team, mine included. METR, a research group, measured experienced developers taking 19% *longer* with early-2025 tools. In February 2026 it [reported](https://metr.org/blog/2026-02-24-uplift-update/) that developers were probably faster by then, and that it could no longer measure this well, partly because so many of them declined to work without AI.

Your own table will tell you more than any of these studies. Fill it in for the last feature you shipped, then again next quarter. The slowest row will have moved, and it's the one to plan around.

---

## 🧭 Navigation

**🏠 [Engineering Culture](../README.md)** → **📂 [SDLC](../README.md#sdlc)** → **📄 What Should We Estimate When Code Is Cheap?**

**Quick Links:** [🔝 Back to Top](#what-should-we-estimate-when-code-is-cheap) | [💬 Feedback](https://github.com/bordenet/Engineering_Culture/issues/new)

**Related Topics:**
- [Which Agile Rituals Still Earn Their Place?](./Which_Agile_Rituals_Still_Earn_Their_Place.md) - *A walk through one team's week, asking the same thing of every meeting*
- [What vs. How](./Understanding_What_vs_How.md) - *Why confusing outcomes with implementation kills projects before they start*

---

*Seen this go differently on your team? [Open an issue](https://github.com/bordenet/Engineering_Culture/issues/new) and tell me about it.*

***

*Licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Reuse freely; attribution appreciated, not required.*
