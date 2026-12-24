# What Should We Estimate When Code Is Cheap?

*Why much faster coding moves the delivery date less than you'd hope*

An agent cuts the coding on a feature from three days to half a day. The customer gets it about 22% sooner.

The table shows why, for a data export that needs a security decision. The numbers are made up to show the arithmetic.

| Step | Working days |
|:--|--:|
| Agree on which columns and which rows | 2 |
| Write and test the code, with an agent | 0.5 |
| Wait for a review | 1.5 |
| Review, and fix what it finds | 1 |
| Security decides who may export | 2 |
| Roll out in stages | 2 |
| **Total** | **9** |

By hand, the total would have been eleven and a half days. Doubling the coding speed again would save another quarter of a day. Halving the review and the wait for it would save a day and a quarter. Asking security on day one, while the customer is still choosing columns, could save up to two.

A planning meeting that debates whether this is a three or a five is mostly talking about the second row.

For a real comparison, when we [rebuilt Telepathy.ai's stack](../AIEngineering/Building_an_AI-First_Engineering_Culture.md#the-compounding-effect) around an LLM-native architecture, architecture and design took a few weeks, and we had end-to-end scenarios running within three weeks of implementation.

## Forecast from finished work

When someone asks when it will be ready, answer from history. Take the last twenty comparable items and measure each one from the day somebody started to the day a customer could use it. If 17 of the 20 took eleven days or fewer, say exactly that: "Seventeen of our last twenty like this were done within eleven days." The review queue is already in there, along with the week that security was away.

It's a small record, so give people the count and leave it at that. Look at what's still stuck in the queue, too, because finished items can't show you that. If something has changed since then, ask which rows it changed. If your team adopted agents in September, throw out July's coding times and keep July's wait for security, unless that has changed too.

## Keep the argument that estimating used to start

Pointing sessions do one thing well. Somebody says two, somebody else says eight, and the eight knows something. Ask for that directly. "What would make this take three times as long?" gets people talking about data volumes and odd customers, and an engineer with an agent can test the worst case the same day. "Who outside the team has to say yes?" gets the security review on the calendar early.

If points still start that conversation on your team, keep them, and give everyone else the record above. Don't turn velocity into a target. When one five-point story takes an hour with an agent and the next takes three days, adding up the points won't give anyone a date. Ron Jeffries, who may have invented story points, has [said that he's sorry if he did](https://ronjeffries.com/articles/019-01ff/story-points/Index.html).

## Watch the queue

Faster coding can make the total worse. If everyone produces changes several times faster and the same people review them, the waiting row grows until it eats the gains. Count what's been started and not finished, and when the count climbs, finish something before you start more. Keep changes small, too. DORA's researchers call [small batches](https://dora.dev/capabilities/working-in-small-batches/) a safety net for teams adopting AI, since a huge change is hard to review and test however quickly it was written.

## Measure your own speedup

Fill in the table for the last feature you shipped. It takes about an hour, and you won't find a reliable figure for your team in anyone else's study.

The researchers are finding it hard, too. METR, a research group, [watched 16 experienced open-source developers](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) in early 2025 and found that their tasks took 19% *longer* with AI. In February 2026 it [said](https://metr.org/blog/2026-02-24-uplift-update/) that AI was probably speeding developers up more by then, but that its new data was only very weak evidence of how much. One reason was that so many of them declined to work without AI.

---

## 🧭 Navigation

**🏠 [Engineering Culture](../README.md)** → **📂 [SDLC](../README.md#sdlc)** → **📄 What Should We Estimate When Code Is Cheap?**

**Quick Links:** [🔝 Back to Top](#what-should-we-estimate-when-code-is-cheap) | [💬 Feedback](https://github.com/bordenet/Engineering_Culture/issues/new)

**Related Topics:**
- [Which Agile Rituals Still Earn Their Place?](./Which_Agile_Rituals_Still_Earn_Their_Place.md) - *Which meetings to shrink, which to protect, and how to count what you save*
- [What vs. How](./Understanding_What_vs_How.md) - *Why confusing outcomes with implementation kills projects before they start*

---

*Have hard-won lessons about forecasting? I'd love to hear them. [Open an issue](https://github.com/bordenet/Engineering_Culture/issues/new) to share.*

***

*Licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Reuse freely; attribution appreciated, not required.*
