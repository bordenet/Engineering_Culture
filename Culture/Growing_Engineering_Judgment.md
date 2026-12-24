# Growing Engineering Judgment When AI Writes the Code

*How to get the practice that writing everything by hand used to give you*

Early in my post-Amazon career, I joined a startup that transcoded live broadcasts for major US networks. When something went wrong, we'd hear that "the source is good," and more than once it wasn't. Operators were going by video thumbnails, and packet loss and jitter weren't being measured. ([Weasel Words](./Weasel_Words.md#why-this-matters-a-story-from-live-broadcast) has the whole story.) What we needed was somebody asking, "How do we know?"

Engineers used to pick up that habit slowly, by writing production code by hand and living with the results. Agents write much of the code now, and I wouldn't go back. It does mean that engineers early in their careers, and their managers, have to arrange practice that used to come with the job.

## Own something whole

Ask for something that other people rely on, and keep it for six months. The nightly file that finance opens every morning is about the right size. An agent can add a second currency to it in an afternoon. Somebody still has to decide what happens when an exchange rate is missing: stop the file, use yesterday's rate, or leave a gap. Talk to the people in finance before you choose, tell them what you chose, and be around when they close the month.

When you're learning something for the first time, [write the first one by hand](../AIEngineering/What_AI-First_Engineering_Looks_Like.md#when-not-to-use-ai).

## Predict before you prompt

Before you ask an agent what to do, write down what you'd do and what you think will go wrong first. Two or three sentences are plenty. If you read the agent's answer first, you'll probably agree with it and never learn what you would have missed. Read your notes again after a month of real use and see which predictions held up.

## Ask it to explain

Anthropic [ran an experiment](https://www.anthropic.com/research/AI-assistance-coding-skills) in which 52 engineers, most of them junior, learned an unfamiliar library. Those with an AI assistant averaged 50% on a quiz afterward, against 67% for those who worked by hand. Within the AI group, people who asked for explanations or questioned the code they were given generally did well, and people who handed over the whole problem generally didn't. The study was small, the quiz came straight afterward, and each style of use describes only two to seven people. I'd still copy the habit. When something works and you don't know why, spend ten more minutes finding out.

## Ask what worries people

Find someone who has been doing this for a long time and ask what worries them about your design. "Is this right?" tends to get a quick yes. Asking about worries is more likely to get you a story about something that broke.

You'll be wrong sometimes, in front of people. Say what you expected, say what happened, and fix it.

## If you manage this engineer

None of this happens in the gaps between tickets. Give them something real to own, with a cost of failure you can live with. Set aside a few hours a month for the senior engineer who'll be answering questions, and take those hours out of the plan now. When a prediction turns out wrong, be curious about it in public. The rest of the team is deciding whether it's safe to write one down.

---

## 🧭 Navigation

**🏠 [Engineering Culture](../README.md)** → **📂 [Culture](../README.md#culture)** → **📄 Growing Engineering Judgment When AI Writes the Code**

**Quick Links:** [🔝 Back to Top](#growing-engineering-judgment-when-ai-writes-the-code) | [💬 Feedback](https://github.com/bordenet/Engineering_Culture/issues/new)

**Related Topics:**
- [Ask Better Questions](./Ask_Better_Questions.md) - *Why every piece of agent output needs a person's name on it, and what that person owes the team*
- [A Career Ladder Is a Compass](./A_Career_Ladder_Is_a_Compass.md) - *What to do with the lines that AI has made too easy to satisfy*
- [What AI-First Engineering Looks Like](../AIEngineering/What_AI-First_Engineering_Looks_Like.md) - *The mindset, and the ways it goes wrong*

---

*Have hard-won lessons about growing engineers? I'd love to hear them. [Open an issue](https://github.com/bordenet/Engineering_Culture/issues/new) to share.*

***

*Licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Reuse freely; attribution appreciated, not required.*
