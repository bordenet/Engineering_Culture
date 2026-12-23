# Bias for Action When Trying Is Cheap

*Find what survives a rollback, then move fast on everything else*

Rolling back a release restores the code. It doesn't restore what the code did while it was running.

"It's behind a flag, so it's safe" answers half the question. The other half is what will still be different after the flag goes off. Teams that ask it early can go very fast, because the answer is often short and most of the work turns out not to be in it.

## Two releases, both behind a flag

**A daily summary email.** The product stops sending separate notifications and sends one summary each morning, to 40,000 customers. Turn the flag off, and tomorrow's summary stops. Today's is already in 40,000 inboxes. For most people that's harmless. For a customer whose failed payment was ninth on the list, it's a lost day.

So take the failed payments out. They keep going out the old way, and the summary goes first to customers who ask for it. The worst case is now a dull email, and the team can ship this week.

**A cleanup of duplicate customer records.** A job finds records that look like the same customer and merges them. Turn it off, and the merging stops. The merged records stay merged. By then invoices have gone out on them, and customers have changed their addresses. Restoring last night's backup would wipe out everyone else's changes too.

So the first version merges nothing. It lists the pairs it would merge, and people who know the customers check a sample. The second version links the two records and keeps both originals, and the team practices splitting a pair before it links a real one. The invoices still can't be unsent, so those wait until the links have held up for a month.

Jeff Bezos calls decisions you can walk back [two-way doors](https://www.aboutamazon.com/news/company-news/2016-letter-to-shareholders) and argues for making them quickly. Most releases have both kinds of door in them. In each of these, the team found the one-way part, made it smaller, and stopped discussing the rest.

## Get the list, then go

Ask an agent to read the change and list everything that would outlast a rollback: messages sent, money moved, records changed or deleted, files handed to another system. It will follow the calls further than most of us have the patience to. Have someone who knows the business read the list, because the code won't say which customers will mind.

Work that puts nothing on the list doesn't need a meeting. Build it with made-up data, show it to five colleagues, and see. [Scrappy internal tools](../AIEngineering/Building_an_AI-First_Engineering_Culture.md#when-fast-disposable-internal-tooling-is-appropriate) belong here, for as long as they can't send, charge, or delete anything.

Tell the teams who might notice what you're trying and when it ends. Then delete it on that day.

---

## 🧭 Navigation

**🏠 [Engineering Culture](../README.md)** → **📂 [Culture](../README.md#culture)** → **📄 Bias for Action When Trying Is Cheap**

**Quick Links:** [🔝 Back to Top](#bias-for-action-when-trying-is-cheap) | [💬 Feedback](https://github.com/bordenet/Engineering_Culture/issues/new)

**Related Topics:**
- [Disagree and Commit](./Disagree_and_Commit.md) - *How a team commits to a decision that some of them argued against*
- [Ask Better Questions](./Ask_Better_Questions.md) - *Why every piece of agent output needs a person's name on it, and what that person owes the team*

---

*Seen this go differently on your team? [Open an issue](https://github.com/bordenet/Engineering_Culture/issues/new) and tell me about it.*

***

*Licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Reuse freely; attribution appreciated, not required.*
