# Disagree and Commit

*One decision, from first argument to second thoughts*

**Tuesday.** The team needs feature flags. Priya wants to buy a service. Marcus wants to build a small one. They've worked together for three years and they like each other, which helps.

"We'll regret depending on a vendor," says Marcus.

"We'll regret maintaining our own," says Priya.

Both statements are probably true. Neither gives the other person anything to work with.

**Wednesday.** Marcus tries again, and this time he's specific. Checkout evaluates about thirty flags on every request. If the vendor is slow, checkout is slow.

Priya can do something with that. So can Marcus, who has an agent build a load test against the vendor's trial account while he's in another meeting. The results surprise them both. Checkout is fine, because the vendor's library keeps the flags in memory. But if the vendor can't be reached when a server starts, that server comes up with every flag set to its default. In production, that would switch off two features that customers pay for.

Marcus was wrong about the danger he'd described, and in chasing it he found one that nobody had thought of. Priya's plan is better than it was on Tuesday because Marcus didn't like it.

**Thursday.** Their manager, Ana, has the budget and therefore the decision. She asks each of them what would change their mind. She doesn't ask them to agree. Marcus also thinks a team gets stronger by running its own infrastructure, and no load test is going to settle that, so she hears it as what it is: a view about what kind of team to be. She shares some of it.

She chooses the vendor. There's a payments deadline in the spring and she wants the three months.

Then she writes a page. It says what they chose and why, what Marcus found, what they gave up, and what would make her reconsider: a price increase of more than half, or two checkout incidents traced to the vendor. It goes in the repository, where people will find it, and where the team's agents will read it before one of them helpfully proposes building a small in-house flag service.

**Friday.** Marcus has a bad afternoon. He made a good argument and it lost.

He also has a free weekend and a very capable coding agent, and it occurs to him that he could have his version running by Sunday night. It would have taken him six weeks once. He's fairly sure it would be elegant.

He thinks about what it would say to Priya if he walked in with it on Monday, and he goes hiking.

**Monday.** Ana asks Marcus to design what happens when the vendor can't be reached. She's asking because he understands the problem better than anyone. She also knows that it's easier to get behind a plan when part of it is yours.

At lunch, somebody from another team asks him what he thinks of the vendor. "I argued for building it," he says. "We went with the vendor, and I'm making sure it can't take checkout down." He doesn't pretend to have been persuaded, and nobody listening would think he was hoping it fails.

**Week six.** The vendor's library doesn't work with one of their older services. This is the sort of thing Marcus had meant on that first Tuesday. He could point that out. He fixes the library instead, and asks Priya to review it.

**April.** The second checkout incident. Both of them trace back to the vendor, and Ana's page is quite clear about what that means.

Marcus brings her the two incident reviews and a proposal. He leaves out the part where he saw it coming. Everyone in the room can do that arithmetic, and saying it aloud would turn a meeting about checkout into a meeting about Marcus.

Ana says it for him. "You raised this in January and I weighed it differently. I'm glad you did, and I'm glad we wrote it down."

They reopen the decision. Priya, as it happens, now thinks they should build it. Marcus has spent three months inside the vendor's library and isn't so sure.

---

The phrase "disagree and commit" is [usually credited](https://en.wikipedia.org/wiki/Disagree_and_commit) to Scott McNealy at Sun Microsystems or Andy Grove at Intel, and Jeff Bezos spread it further in his [2016 letter to shareholders](https://www.aboutamazon.com/news/company-news/2016-letter-to-shareholders). It often gets used to end a conversation. In the version I believe in, it starts several: an objection somebody can test, a decision with a name and a reason on it, and help from the person who lost the argument.

Agents made two parts of this story different from how they'd have gone a few years ago. Testing an objection took an hour, so there was no excuse for arguing from memory. And building the losing option in secret took a weekend, so holding back became a real choice.

---

## 🧭 Navigation

**🏠 [Engineering Culture](../README.md)** → **📂 [Culture](../README.md#culture)** → **📄 Disagree and Commit**

**Quick Links:** [🔝 Back to Top](#disagree-and-commit) | [💬 Feedback](https://github.com/bordenet/Engineering_Culture/issues/new)

**Related Topics:**
- [Bias for Action When Trying Is Cheap](./Bias_for_Action.md) - *Ask what will still be different after you undo it*
- [Leading Without Authority](./Leading_Without_Authority.md) - *Two messages about the same idea*
- [Avoiding Weasel Words](./Weasel_Words.md) - *Saying what you mean*

---

*Seen this go differently on your team? [Open an issue](https://github.com/bordenet/Engineering_Culture/issues/new) and tell me about it.*

***

*Licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Reuse freely; attribution appreciated, not required.*
