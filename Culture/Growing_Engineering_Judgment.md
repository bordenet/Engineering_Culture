# Growing Engineering Judgment When AI Writes the Code

*A letter to an engineer about two years in, with a note for their manager*

Hello,

You'd like to become the person people go to when something is wrong and nobody knows why. Agents write most of your code now, and you may be wondering whether that path is still open to you.

It is. The old parts of it still work: own something, ask someone who knows, explain what you did. What has changed is that you have to arrange them for yourself.

The engineers whose judgment you trust got a good part of it by accident. They spent years writing production code by hand, and the slowness of it left a lot of time for wondering why the last person had done it that way. They shipped something, watched it misbehave in a way they hadn't imagined, and carried that around with them afterward.

You have much less typing to do, which is a gift, and I wouldn't give it back. It does mean that you'll have to go and get on purpose what came to them along the way. When you're learning something for the first time, [write the first one by hand](../AIEngineering/What_AI-First_Engineering_Looks_Like.md#when-not-to-use-ai).

Begin by owning something small, all the way through. I don't mean a ticket. Ask for a whole thing that other people rely on, such as the nightly file your finance team opens every morning, and ask to keep it for six months. An agent can add a second currency to that file in an afternoon. It will also leave you with a question it can't settle alone: when an exchange rate is missing, should the file stop, go out with yesterday's rate, or go out with a gap? Go and sit with the people in finance until you know which of those would ruin their morning. Then choose, tell them what you chose, and be there when month-end arrives. That decision will teach you more than the code did.

Before you ask an agent what to do, write down what you'd do. Two or three sentences are plenty. Include what you think will go wrong first. You'll be tempted to skip this, because the agent's answer is ninety seconds away and it's likely to be good. But if you read its answer first, it's easy to find yourself agreeing, and you may never learn what you would have missed. Keep those notes somewhere, and read them again after a month of real use. You'll see where your instincts are reliable and where they're only confident.

Use the agent as a teacher as well as a pair of hands. It will explain the same idea five different ways without sighing. Anthropic [ran an experiment](https://www.anthropic.com/research/AI-assistance-coding-skills) in which 52 engineers, most of them early in their careers, learned an unfamiliar library. Those with an AI assistant scored 50% on a quiz afterward, against 67% for those who worked by hand. What interests me is the spread inside the first group. People who asked the assistant to explain things, or who questioned the code it gave them, generally did well. People who passed the whole problem over generally didn't. The study was small, with a quiz straight afterward, and each of those styles describes only two to seven people. The habit still seems worth copying. When something works and you don't know why, stay there for ten more minutes.

Find one person who has been doing this for a long time, and ask what worries them about your design. Ask that instead of whether it's correct. "What would you be nervous about?" gets you the story of the time yesterday's rate went out on the day a currency dropped nine percent, and the phone call that followed.

You'll be wrong sometimes, in front of people. Say what you expected, say what happened, and fix it.

The skill underneath all of this is noticing what you don't know yet and caring enough to go and find out. Go ask for the finance file.

*P.S. for your manager: none of this happens in the gaps between tickets. Give this engineer something real to own, with a cost of failure you can live with. Set aside a few hours a month for the senior engineer who'll be answering the phone, and take those hours out of the plan now, while it's easy. When a prediction turns out wrong, be curious about it in public. The rest of the team is watching to see whether it's safe to write one down.*

---

## 🧭 Navigation

**🏠 [Engineering Culture](../README.md)** → **📂 [Culture](../README.md#culture)** → **📄 Growing Engineering Judgment When AI Writes the Code**

**Quick Links:** [🔝 Back to Top](#growing-engineering-judgment-when-ai-writes-the-code) | [💬 Feedback](https://github.com/bordenet/Engineering_Culture/issues/new)

**Related Topics:**
- [Ask Better Questions](./Ask_Better_Questions.md) - *Why every piece of agent output needs a person's name on it, and what that person owes the team*
- [A Career Ladder Is a Compass](./A_Career_Ladder_Is_a_Compass.md) - *What to do with the lines that AI has made too easy to satisfy*
- [What AI-First Engineering Looks Like](../AIEngineering/What_AI-First_Engineering_Looks_Like.md) - *The mindset, and the ways it goes wrong*

---

*Seen this go differently on your team? [Open an issue](https://github.com/bordenet/Engineering_Culture/issues/new) and tell me about it.*

***

*Licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Reuse freely; attribution appreciated, not required.*
