# Leading Without Authority

*Two messages about the same idea*

A senior engineer has noticed that every team retires old API versions in its own way, and that last quarter this broke two customers. The fix is obvious: ninety days' notice, one format, and a list of who's still calling the old version. Three teams would have to change what they do. None of them report to this engineer.

Here's the first message.

> **Subject: New standard for API deprecation**
>
> Hi all, I've put together a standard for retiring API versions (12 pages, attached). It covers notice periods, templates, approvals, and exceptions. I also had agents open pull requests in each of your repositories to get you started. Please review by Friday so we can roll this out next sprint. Happy to answer questions!

It's friendly, thorough, and correct. An agent helped, so the whole package took a morning. I'd expect it to get one thumbs-up and no replies.

Here's the second, sent three weeks later to the same people.

> **Subject: The two customers we broke in Q3**
>
> Hi Orders, Identity, and Reporting. Thanks for the time you each gave me. Here's what I heard, on one page.
>
> Orders already emails customers, but the list is three years old. Identity can't promise ninety days when they're closing a security hole, so Tom wrote an exception for that. Reporting likes the idea and has two engineers and a late migration.
>
> So Reporting and I built a small report together that finds who's still calling an old version. It took them an hour to review, and it's already turned up a caller they'd forgotten. Jin can tell you how it's going.
>
> Would you try it on your next deprecation? I'll do the setup with whoever you choose. I've dropped the approval form. You were all very polite about it.

The second one took longer, and it's worth looking at where the time went.

**Into listening, before there was anything to defend.** Each team had a good reason for doing what it did. Had those reasons come up in response to a finished standard, they'd have arrived as objections, and the engineer would have been explaining them away. Heard first, they became the design. An agent did a good deal of the preparation, reading a year of version changes and tracing who called what, so that the conversations could start at the interesting part.

**Into being useful to one team.** The first message gave three teams a pull request that none of them had asked for. The code might have been excellent. It was still somebody else's code to understand, and theirs to look after from then on. In the second, the engineer asked Reporting what would help, built it with them, and stayed for the review. What a person can offer has grown enormously. A few years ago, this engineer could have offered advice, and now they can turn up with working code for a codebase they'd never opened. It lands as help when it's been asked for.

**Into other people's names.** Tom wrote the exception, and Jin will vouch for the report. When Identity's own team asks where this came from, Tom can say "I worked on part of it." The engineer won't be in the room when that happens and doesn't need to be.

One more message doesn't appear above, because it went to the engineer's manager, early on. It said what the engineer was trying to do, how much time it would take, what would wait in the meantime, and that two customers had been broken last quarter. "Without authority" never quite means without anyone's. Will Larson's advice on [staying aligned with it](https://staffeng.com/guides/staying-aligned-with-authority/) is mostly about not surprising the person who's backing you. If Orders and Identity end up wanting different things, that's also who you'll need, and it goes better when all of you walk in together and each side would sign the way you've described it.

You might object that this is a lot of diplomacy for a deprecation notice, and that agents will soon spot the broken pattern, propose the fix, and handle the objections overnight. I hope so. I'd still send the second message's questions first, whoever or whatever is doing the asking, because the exception for security holes wasn't in any codebase. Tom knew it.

---

## 🧭 Navigation

**🏠 [Engineering Culture](../README.md)** → **📂 [Culture](../README.md#culture)** → **📄 Leading Without Authority**

**Quick Links:** [🔝 Back to Top](#leading-without-authority) | [💬 Feedback](https://github.com/bordenet/Engineering_Culture/issues/new)

**Related Topics:**
- [Disagree and Commit](./Disagree_and_Commit.md) - *One decision, from first argument to second thoughts*
- [Understanding Conway's Law](./Understanding_Conways_Law.md) - *Why team structure shapes systems*
- [The One-Pager](../SDLC/The_One-Pager.md) - *A forcing function for clarity*

---

*Seen this go differently on your team? [Open an issue](https://github.com/bordenet/Engineering_Culture/issues/new) and tell me about it.*

***

*Licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Reuse freely; attribution appreciated, not required.*
