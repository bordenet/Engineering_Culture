# Ask Better Questions: Using Agents Without Losing Ownership

*Why every piece of agent output needs a person's name on it, and what that person owes the team*

Picture a routine incident review. A team member asks why a retry limit changed prior to system degradation. Turns out the coding agent suggested it for now unclear reasons, the automated code reviewer accepted the change after the tests passed, and the team's agents have no practical or useful memory of the conversation.

Who owns it? Where's the accountability?

Weak ownership has been a long-standing problem for many engineering teams, long before AI. What's new is the volume and the velocity. An engineer running several agents can put more change into a system before a mid-morning snack than they used to in a week, and every one of those changes needs somebody who can answer for it.

## How a Reasonable Change Goes Wrong

Go back to the retry limit, and let's assume nobody in that story was careless.

Say an engineer asked an agent to deal with some intermittent timeouts. The agent found a client SDK call that gave up after three attempts, so it raised the limit to five. More is better, right? Shortly after the change, API timeouts went away. The tests passed, because the tests simulate an API that fails once and then recovers. The automated reviewer looked at a one-line change that did what its description said. The engineer, who had four other streams of work open, merged it.

Three weeks later, p90 latency increased but there were no failures. Every SDK client that used to give up after three attempts now made five, and then one day the platform melted down at peak. Retry storms and unacknowledged latency budgets should be familiar problems. Google's SRE book [covers them at length](https://sre.google/sre-book/addressing-cascading-failures/).

However, did we solve the right problem? The coding agent decided to address the timeouts. The reviewer determined the new code was technically correct, and the tests answered the question they were specifically written to answer. "What happens to the service once it starts to degrade?" was a question never asked, and each green check made it look as though somebody else had thought about it.

An experienced engineer or reviewer might well have asked it, given the time. Understanding the context, reading the code around it, and wondering why someone had picked three retries in the first place all take time, and that's where healthy doubt creeps in. My question is whether your coding agents or code reviewer agents are sophisticated and reliable enough to cover you and your team.

## Ask Before You Fix

Rewind to the moment before the change. "Fix these timeouts" is a reasonable thing to type, and it gets you a fix. Suppose the engineer had started here instead:

> Don't change anything yet. This call times out intermittently. What are the likely causes, and what evidence would tell them apart? Why might the limit be three? Show me the commits, logs, or code behind each answer.

Agents are good at this kind of digging. If the timeouts cluster around the busiest hour, that points to an API running out of room, and more retries start to look like a bad idea. Insist on the evidence, though. When the history is missing, today's agents may fill the gap with a sensible guess.

Then give a fresh agent the proposed diff, leave out the first agent's reasoning, and have it argue the other side:

> Assume this change contributes to an outage at peak. Walk me through how it happens. Which of those steps would our tests catch?

Now there's a decent chance that a slow API comes up. Going from three attempts to five means up to 67% more calls from every client whose calls keep timing out, right when the API can least afford them. You may also get a few outages that could never happen. Picking out the one that matters is where a senior engineer's years in large commercial codebases pay off.

## Replay Your Historic Incidents

Where do questions like those come from? Experience, mostly, and your team has already paid for some of it. In [Mechanisms: Building Self-Correcting Systems](../SDLC/Mechanisms:_Building_Self-Correcting_Systems.md#blameless-post-incident-review), I wrote about blameless post-incident reviews and the COE (Correction of Error), Amazon's version of them. Your COEs can also tell you what your reviewer agent doesn't know to ask.

Do this only for incidents that resulted from a code regression, where something worked, a code change was merged, and then it didn't. Those come with a diff that a reviewer could have stopped. Leave out capacity problems, vendor outages, configuration mistakes, and operator error, where there was no code change to catch. Our retry limit qualifies.

Pick ten, if you have that many, and set two of them aside before you start. For each one, check out the code as it was just before the merge, without the later history. Then give your reviewer agent the proposed change and whatever else a reviewer had that day, and nothing written since. Run it a few times, because the answers will vary. Then compare what it said with the COE. Did it raise the actual failure? Would it have stopped the merge, or was the warning buried in a long list of comments?

The misses are the useful part. For each one, write down the question that would have caught it. "What happens when this dependency is slow instead of down?" does more for your reviewer agent than "be careful with retries." [Add the question to its instructions](../AIEngineering/The_Evolution_of_AI-First_Thinking.md#human-ai-feedback-loops) and run the set again, with some harmless changes mixed in to make sure it hasn't started objecting to everything. Then try the two you set aside. They'll help you tell a better reviewer from one that has learned your answers.

Look at the pattern, too. If four of the ten come down to the same question, bring it to your next quarterly COE review. It may point to a gap in how the team designs and tests, and a longer prompt won't fix that.

Keep the set, because you'll want it again. In [an October 2026 study](https://arxiv.org/abs/2610.13668) of code review agents, the best setup caught about 72% of the known bugs in a public benchmark in its top five findings. The same researchers got 48% from a model released roughly five months earlier. Results dropped on private company code, which is a good reason to test on your own. Ten incidents is a small sample, but run it with every new model, and give the agent more room as it earns it.

## Keep the Decision

By now the engineer has real options. Leave the limit at three and add backoff. Go to five, but cap total retries so a slow API doesn't get buried. Leave the client alone and find out why the API is slow. An agent can lay out the trade-offs. Unless somebody has told it, it won't know that the biggest traffic day of the year is next week, or that the API team is halfway through a migration.

The engineer knows both, so the engineer decides, and writes the decision down in a form the team can [reopen later](./Disagree_and_Commit.md). Save the write-up for changes that behave differently under stress or are [hard to undo](./Bias_for_Action.md).

Then, when somebody in an incident review asks about the retry limit, the answer is "That was my call, and here's why." Agents may have done the digging, the arguing, and most of the typing. The engineer still owns it. That's the person I try to hire, and it's the reason behind [Why I'd Ban AI in Interviews Today](./Why_Ban_AI_in_Interviews_Today.md).

What did you ask your agents before you merged your last change?

## Additional Reading

- **[Mechanisms: Building Self-Correcting Systems](../SDLC/Mechanisms:_Building_Self-Correcting_Systems.md#blameless-post-incident-review)** - How blameless post-incident review and COEs work
- **[Google SRE Book: Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)** - Retries, backoff, retry budgets, and testing past the breaking point

---

## 🧭 Navigation

**🏠 [Engineering Culture](../README.md)** → **📂 [Culture](../README.md#culture)** → **📄 Ask Better Questions**

**Quick Links:** [🔝 Back to Top](#ask-better-questions-using-agents-without-losing-ownership) | [📚 Additional Reading](#additional-reading) | [💬 Feedback](https://github.com/bordenet/Engineering_Culture/issues/new)

**Related Topics:**
- [Growing Engineering Judgment When AI Writes the Code](./Growing_Engineering_Judgment.md) - *How to get the practice that writing everything by hand used to give you*
- [Why I'd Ban AI in Interviews Today](./Why_Ban_AI_in_Interviews_Today.md) - *I hire for AI fluency, and I'd still leave the assistant outside*
- [Mechanisms: Building Self-Correcting Systems](../SDLC/Mechanisms:_Building_Self-Correcting_Systems.md) - *Turning good intentions into systems*
- [The Myth of Hypercare](./The_Myth_of_Hypercare.md) - *Ownership after launch*

---

*Have hard-won lessons about getting better answers out of agents? I'd love to hear them. [Open an issue](https://github.com/bordenet/Engineering_Culture/issues/new) to share.*

***

*Licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Reuse freely; attribution appreciated, not required.*
