# Bias for Action When Trying Is Cheap

*Find what survives a rollback, then move fast on everything else*

Rolling back a release brings back the old code. It doesn't undo what the new code did while it was running.

"It's behind a flag, so it's safe" answers half the question. The other half is what will still be different after the flag goes off. Once you have that list, you know where to be careful, and you can move quickly everywhere else.

## Two releases, both behind a flag

**A daily summary email.** The product stops sending separate notifications and sends one summary each morning, to 40,000 customers. Turn the flag off, and tomorrow's summary stops. Today's is already in 40,000 inboxes. For most people that's harmless. For a customer whose failed payment was ninth on the list, it's a lost day.

So take the failed payments out. They keep going out the old way, and the summary goes first to customers who ask for it. Check that nobody can receive someone else's data, and the team can ship this week.

**A cleanup of duplicate customer records.** A job finds records that look like the same customer and merges them. Turn it off, and the merging stops. The merged records stay merged. By then invoices have gone out on them, and customers have changed their addresses. Restoring last night's backup would wipe out everyone else's changes too.

So the first version merges nothing. It lists the pairs it would merge, and people who know the customers check a sample. The second version links the two records and keeps both originals, and the team practices splitting a pair before it links a real one. The invoices still can't be unsent, so those wait until the people who know the customers have checked a month of links.

Jeff Bezos calls decisions you can walk back [two-way doors](https://www.sec.gov/Archives/edgar/data/1018724/000119312516530910/d168744dex991.htm) and argues for making them quickly. Most releases have both kinds of door in them, and a flag only tells you about one.

## Get the list, then go

Ask an agent to read the change and list everything that would outlast a rollback: messages sent or held back, money moved, records changed or deleted, files handed to another system. It will follow the calls further than most of us have the patience to, though it can miss a job that runs somewhere else. Have someone who knows the business read the list and add to it, because the code won't say which customers will mind. Tell any team that might notice what you're trying and when it ends.

Work that puts nothing on the list rarely needs a meeting. Build it with made-up data, show it to five colleagues, and see. [Scrappy internal tools](../AIEngineering/Building_an_AI-First_Engineering_Culture.md#when-fast-disposable-internal-tooling-is-appropriate) belong here, for as long as nothing they do would go on the list.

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
