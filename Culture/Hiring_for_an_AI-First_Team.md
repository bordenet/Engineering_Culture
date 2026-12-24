# Hiring for an AI-First Team

*Five questions for candidates, and what a strong answer sounds like*

If you aren't fluent in AI by now, you aren't competitive for an engineering job on my team, full stop. That goes for every level.

By fluent, I mean that you can say what you handed over, what you kept, and how you checked the result. We can teach you our tools, but the habit of checking the work has to be there already.

Allow about an hour for the five questions below. Real work from anywhere counts, including side projects and open source, so candidates don't need an employer that allows AI. They answer without an assistant, unless you've agreed on one beforehand as an accommodation, and [Why I'd Ban AI in Interviews Today](./Why_Ban_AI_in_Interviews_Today.md) explains that choice. Say all of this in the job posting.

In a strong answer, the candidate made a decision and can name a check that could have shown them wrong. Each interviewer writes down what the candidate said, and keeps their opinion to themselves until the debrief. Candidates can change identifying details to protect an employer.

Structure helps. A [major re-analysis of hiring research](https://www.siop.org/tip-article/is-cognitive-ability-the-best-predictor-of-job-performance-new-research-says-its-time-to-think-again/) found that structured interviews predict job performance better, on average, than any other method it compared. Results varied a good deal between interviews, so treat these questions, written in December 2026, as a starting point.

## 1. Something you built

**Ask:** "Tell me about something you built recently where AI did a good share of the work."

**Strong:** They kept part of the work for themselves and can say why. They checked early output closely enough to change how they did the rest.

**Weak:** You hear what percentage of the code it wrote, or how early they finished, and nothing about a check.

**Follow up:** "What did you see early on that changed how you did the rest?"

## 2. Something it got wrong

**Ask:** "When did it give you an answer that looked right and wasn't? How did you find out?"

**Strong:** They describe a specific mistake in their own work and how they caught it. Tests that passed because they had stopped checking anything would be a good one.

**Weak:** "It makes mistakes all the time, so you have to be careful."

**Follow up:** Hand them a short piece of agent output with one mistake in it, one you haven't published, and ask what they'd check.

These questions are public, so some stories will be rehearsed. The follow-up is much harder to rehearse, so replace it if it leaks. A strong answer has both parts: a real mistake from their own work, and a check that could prove this output wrong. It doesn't have to be the mistake you planted.

## 3. Something you learned

**Ask:** "What do you understand better than you did a year ago because you had AI to work with?"

**Strong:** They name one thing, and they tested their own understanding of it. Someone who learned how their database picks an index might have started predicting the query plan before looking at it.

**Weak:** They're enthusiastic about learning, and there's no subject.

**Follow up:** "Explain it to me." Then change one detail and ask what would happen.

## 4. Somebody you brought along

**Ask:** "Who else works differently because of something you figured out? If you've worked alone, what have you written that a new teammate could start from?"

**Strong:** They watched somebody follow their instructions, saw where that person got stuck, and fixed it.

**Weak:** "I posted my setup in the team channel."

**Follow up:** "Where would somebody new get stuck, and how do you know?"

A brilliant setup that only its owner can use is the [Lone Wolf](../AIEngineering/What_AI-First_Engineering_Looks_Like.md#the-lone-wolf) problem. Someone who has worked alone can still give a strong answer, if they've followed their own instructions on a clean machine and fixed anything missing.

## 5. A decision that was yours

**Ask:** "Tell me about a time you overruled it, or it talked you out of something."

**Strong:** They can say what it recommended, why they went the way they did, and what they tried to find out whether they were wrong. Refusing to cache customer permissions, because access has to end when somebody leaves, is the kind of reason to listen for.

**Weak:** "We went with what it suggested, and it worked out fine."

**Follow up:** "What would have had to be different for you to decide the other way?"

## Answers that are easy to misjudge

A polished answer can still be a weak one. The candidate talks about guardrails, about validating output at every stage, and about shipping early, and there's nothing in it you could check. Ask what one of the guardrails stopped. If you get another principle, the answer is weak.

A clumsy answer can be a strong one, too. The candidate rambles and apologizes, and somewhere in the middle mentions that the tests passed, they didn't believe it, and they tried a case that should have failed. That's the check you're listening for.

Keep one of each from your own interviews, with the identifying details removed. Have new interviewers judge both before their first real candidate, and talk about any difference.

---

## 🧭 Navigation

**🏠 [Engineering Culture](../README.md)** → **📂 [Culture](../README.md#culture)** → **📄 Hiring for an AI-First Team**

**Quick Links:** [🔝 Back to Top](#hiring-for-an-ai-first-team) | [💬 Feedback](https://github.com/bordenet/Engineering_Culture/issues/new)

**Related Topics:**
- [Why I'd Ban AI in Interviews Today](./Why_Ban_AI_in_Interviews_Today.md) - *I hire for AI fluency, and I'd still leave the assistant outside*
- [Ask Better Questions](./Ask_Better_Questions.md) - *Why every piece of agent output needs a person's name on it, and what that person owes the team*
- [Building an AI-First Engineering Culture](../AIEngineering/Building_an_AI-First_Engineering_Culture.md) - *From assessment through scaling*

---

*Have hard-won lessons about interviewing for AI fluency? I'd love to hear them. [Open an issue](https://github.com/bordenet/Engineering_Culture/issues/new) to share.*

***

*Licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Reuse freely; attribution appreciated, not required.*
