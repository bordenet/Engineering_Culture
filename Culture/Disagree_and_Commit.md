# Disagree and Commit

*How a team commits to a decision that some of them argued against*

**A Tuesday in January.** The team needs feature flags. Nadia wants to buy a service. Theo wants to build a small one. They've worked together for three years and they like each other, which helps.

"We'll regret depending on a vendor," says Theo.

"We'll regret maintaining our own," says Nadia.

Both statements are probably true. Neither gives the other person anything to work with.

**Wednesday.** Theo tries again, and this time he's specific. Checkout evaluates about thirty flags on every request. If the vendor is slow, checkout is slow.

Nadia can do something with that. So can Theo, who has an agent build a load test against the vendor's trial account while he's in another meeting. The results surprise them both. Checkout is fine, because the vendor's library keeps the flags in memory. But if the vendor can't be reached when a server starts, that server comes up with every flag set to its default. In production, that would switch off two features that customers pay for.

Theo was wrong about the danger he'd described, and in chasing it he found one that nobody had thought of. Nadia's plan is better than it was on Tuesday because Theo didn't like it.

**Thursday.** The three of them agreed at the start that their manager, Ana, would make this call. She asks each of them what would change their mind. She doesn't ask them to agree. Theo also thinks a team gets stronger by running its own infrastructure, and no load test is going to settle that, so she hears it as what it is: a view about what kind of team to be. She shares some of it.

She chooses the vendor. There's a payments deadline in the spring, and she doesn't want to spend any of the time until then building flags.

Then she writes a page. It says what they chose and why, what Theo found, what they gave up, and what would make her reconsider: a price increase of more than half, or two incidents at checkout that start with the vendor. It goes in the repository, where people will find it, and where the team's agents will read it before one of them helpfully proposes building a small in-house flag service.

**Friday.** Theo has a bad afternoon. He made a good argument and it lost.

He also has a free weekend and a very capable coding agent, and it occurs to him that he could have his version running by Sunday night. It would have taken him six weeks once. He's fairly sure it would be elegant.

He thinks about what it would say to Nadia if he walked in with it on Monday, and he goes hiking.

**Monday.** Ana asks Theo to design what happens when the vendor can't be reached. She's asking because he understands the problem better than anyone. She also knows that it's easier to get behind a plan when part of it is yours.

At lunch, somebody from another team asks him what he thinks of the vendor. "I argued for building it," he says. "We went with the vendor, and I'm making sure it can't take checkout down."

**Week six.** The vendor's library doesn't work with one of their older services. This is the sort of thing Theo had meant on that first Tuesday. He could point that out. He fixes the library instead, and asks Nadia to review it.

**March.** The vendor has an outage, and two of the team's servers happen to restart in the middle of it. Theo's fallback starts them with the last saved flags. Checkout stays up, but for forty minutes it honors a discount that ended that morning. The outage was the vendor's, so Ana writes it on the page: one.

**April.** An update to the vendor's library slows checkout for an hour. That makes two, and the page says what happens at two.

Theo brings her the two incident reviews and a proposal. He leaves out the part where he saw it coming.

Ana says it for him. "You raised this in January and I weighed it differently. I'm glad you did, and I'm glad we wrote it down."

They reopen the decision. Nadia, as it happens, now thinks they should build it. Theo has spent three months inside the vendor's library and isn't so sure.

---

Jeff Bezos made "disagree and commit" widely known in his [2016 letter to shareholders](https://www.aboutamazon.com/news/company-news/2016-letter-to-shareholders), and he points out there that sometimes it's the boss who has to do it.

Wednesday's load test settled one question. It couldn't settle Theo's larger worry, about depending on a vendor at all. The page is what kept that one alive. It said in advance what would count as evidence, so Theo could commit completely without pretending to agree, and Ana could change her mind without anyone having lost. If Theo had spent that weekend building, they might have ended up with an [architecture that agreed to disagree](./Understanding_Conways_Law.md#anti-pattern-6-agree-to-disagree-architecture).

---

## 🧭 Navigation

**🏠 [Engineering Culture](../README.md)** → **📂 [Culture](../README.md#culture)** → **📄 Disagree and Commit**

**Quick Links:** [🔝 Back to Top](#disagree-and-commit) | [💬 Feedback](https://github.com/bordenet/Engineering_Culture/issues/new)

**Related Topics:**
- [Bias for Action When Trying Is Cheap](./Bias_for_Action.md) - *Find what survives a rollback, then move fast on everything else*
- [Leading Without Authority](./Leading_Without_Authority.md) - *Getting three teams to change when none of them report to you*
- [Avoiding Weasel Words](./Weasel_Words.md) - *Saying what you mean*

---

*Seen this go differently on your team? [Open an issue](https://github.com/bordenet/Engineering_Culture/issues/new) and tell me about it.*

***

*Licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Reuse freely; attribution appreciated, not required.*
