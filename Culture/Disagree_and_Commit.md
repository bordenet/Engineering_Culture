# Disagree and Commit

*How a team commits to a decision that some of them argued against*

"Have Backbone; Disagree and Commit" is one of Amazon's [leadership principles](https://www.aboutamazon.com/about-us/leadership-principles). Leaders are obligated to challenge a decision they disagree with, even when that's uncomfortable or exhausting. Once the decision is made, they commit wholly.

Teams get into trouble when they keep only half of it. Some skip the argument and mistake silence for agreement. Others go on arguing after the decision, in side conversations and in the code.

Jeff Bezos described doing both halves himself in his [2016 letter to shareholders](https://www.aboutamazon.com/news/company-news/2016-letter-to-shareholders). The Amazon Studios team wanted to make a particular show. He doubted it would be interesting enough, thought it would be complicated to produce, and didn't like the business terms. The team saw it differently. He wrote back that he disagreed and committed, and that he hoped it would become the most watched thing Amazon had ever made.

## Argue with something people can check

Take a common argument: buy a feature flag service, or build one? "We'll regret depending on a vendor" and "we'll regret maintaining our own" are both predictions, and a team can trade them all afternoon. "Checkout evaluates about thirty flags on every request, so a slow vendor makes checkout slow" can be tested against a trial account this week. Agents have made that kind of test cheap enough that there's little reason to argue from instinct.

Some disagreements can't be tested. An engineer may believe that a team gets stronger by running its own infrastructure, which is a view about what kind of team to be. The person deciding should hear it that way and answer it.

Settle who decides before the argument starts. [Tech Lead and Engineering Manager](./Tech_Lead_and_Engineering_Manager.md) has a table for that. In the same letter, Bezos warns that when a real difference in objectives isn't escalated, the default way of resolving it is exhaustion.

## Write one page

Whoever decides should write it down that day and put it in the repository, where the team and its agents will both read it.

> **Decision:** Buy the flag service.
>
> **Why:** We have a payments deadline in the spring, and building flags would use up time we need for it.
>
> **Main objection:** Checkout depends on the vendor when a server starts. We'll save the last known flags and fall back to them.
>
> **What we gave up:** Control over the library and the price.
>
> **Reopen if:** The price rises by more than half, or the vendor causes two checkout incidents.

The last line matters most. It tells the people who lost the argument what evidence would bring it back, so they can commit without pretending to be persuaded. It also stops an agent from proposing an in-house flag service a month later.

## What committing looks like now

Committing used to get some help from the cost of the alternative. Building the losing option took weeks, so it rarely happened. An engineer with a coding agent can now have it running by Monday morning, and that reopens the argument without any new evidence. A team that allows it ends up with an [architecture that agreed to disagree](./Understanding_Conways_Law.md#anti-pattern-6-agree-to-disagree-architecture).

Give the person who lost the argument a real part of the work, preferably the part they were worried about. They probably understand that risk better than anyone else on the team. When somebody outside asks what they think, they can still be honest: "I argued for building it. We bought it, and I'm making sure it can't take checkout down."

## Reopening it

When the conditions on the page are met, reopen the decision and start from the page. The person who made the call should be the one to raise it, and should credit whoever saw it coming. A bad week with the vendor doesn't count unless the page says it does.

---

## 🧭 Navigation

**🏠 [Engineering Culture](../README.md)** → **📂 [Culture](../README.md#culture)** → **📄 Disagree and Commit**

**Quick Links:** [🔝 Back to Top](#disagree-and-commit) | [💬 Feedback](https://github.com/bordenet/Engineering_Culture/issues/new)

**Related Topics:**
- [Bias for Action When Trying Is Cheap](./Bias_for_Action.md) - *Find what survives a rollback, then move fast on everything else*
- [Leading Without Authority](./Leading_Without_Authority.md) - *Getting other teams to change when they don't report to you*
- [Avoiding Weasel Words](./Weasel_Words.md) - *Saying what you mean*

---

*Have hard-won lessons about losing an argument and committing anyway? I'd love to hear them. [Open an issue](https://github.com/bordenet/Engineering_Culture/issues/new) to share.*

***

*Licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Reuse freely; attribution appreciated, not required.*
