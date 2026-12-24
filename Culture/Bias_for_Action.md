# Bias for Action When Trying Is Cheap

*Find what survives a rollback, then move fast on everything else*

Rolling back a release brings back the old code. It doesn't undo what the new code did while it was running.

"It's behind a flag, so it's safe" leaves out what will still be different after the flag goes off. Make that list first. It tells you where to be careful, and you can move quickly everywhere else.

## Two releases, both behind a flag

**A daily summary email.** The product stops sending separate notifications and sends one summary each morning, to 40,000 customers. Turning the flag off stops tomorrow's summary, but today's is already in 40,000 inboxes. Most customers won't mind, apart from the ones who needed to act on a failed payment and didn't read that far down.

So take the failed payments out. They keep going out the old way, and the summary goes first to customers who ask for it. Check that customers can't receive each other's data, and the team can ship this week.

**A cleanup of duplicate customer records.** A job finds records that look like the same customer and merges them. Turning it off leaves the merged records merged. By then invoices have gone out on them and customers have changed their addresses, so restoring last night's backup would wipe out good changes along with the bad.

So the first version merges nothing. It lists the pairs it would merge, and people who know the customers check a sample. The second version links the two records and keeps both originals, and the team practices splitting a pair before it links a real one. The invoices still can't be unsent, so those wait until the people who know the customers have checked a month of links.

Jeff Bezos calls decisions you can walk back [two-way doors](https://www.sec.gov/Archives/edgar/data/1018724/000119312516530910/d168744dex991.htm) and argues for making them quickly. Most releases have both kinds of door in them.

## Get the list, then go

Ask an agent to read the change and list everything that would outlast a rollback: messages sent or held back, money moved, records changed or deleted, files handed to another system. It will follow the calls further than most of us have the patience to, though it can miss a job that runs somewhere else. Have someone who knows the business read the list and add to it, because the code won't say which customers will mind. Tell any team that might notice what you're trying and when it ends.

Work that puts nothing on the list rarely needs a meeting. Build it with made-up data, show it to five colleagues, and see. I've shipped a half-dozen [fast, disposable internal tools](../AIEngineering/Building_an_AI-First_Engineering_Culture.md#when-fast-disposable-internal-tooling-is-appropriate), and tools like those belong here until they can send, charge, or delete something.

---

## 🧭 Navigation

**🏠 [Engineering Culture](../README.md)** → **📂 [Culture](../README.md#culture)** → **📄 Bias for Action When Trying Is Cheap**

**Quick Links:** [🔝 Back to Top](#bias-for-action-when-trying-is-cheap) | [💬 Feedback](https://github.com/bordenet/Engineering_Culture/issues/new)

**Related Topics:**
- [Disagree and Commit](./Disagree_and_Commit.md) - *How a team commits to a decision that some of them argued against*
- [Ask Better Questions](./Ask_Better_Questions.md) - *Why every piece of agent output needs a person's name on it, and what that person owes the team*

---

*Have hard-won lessons about rollbacks? I'd love to hear them. [Open an issue](https://github.com/bordenet/Engineering_Culture/issues/new) to share.*

***

*Licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Reuse freely; attribution appreciated, not required.*
