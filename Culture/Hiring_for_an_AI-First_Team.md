# Hiring for an AI-First Team

*Five structured questions, with examples of strong and weak answers*

Use this guide to find engineers who are curious about AI, learn from it, and stay responsible for the result. ([Building an AI-First Engineering Culture](../AIEngineering/Building_an_AI-First_Engineering_Culture.md#assess-where-you-are) covers why that matters.) A list of tools on a résumé won't tell you. A conversation about real work will tell you a good deal.

Ask every candidate the same five questions and allow about ten minutes for each. Interviewers score alone, before they compare notes:

- **Strong:** a specific piece of work, a decision the candidate made, the reason for it, and how they checked the result.
- **Mixed:** a specific piece of work, with the decision or the check still missing after a follow-up.
- **Weak:** opinions about AI, or a result with no account of who decided anything.

Enthusiasm and polish don't score. A quiet, exact answer beats an excited, vague one.

The structure matters. A [major re-analysis of hiring research](https://www.siop.org/tip-article/is-cognitive-ability-the-best-predictor-of-job-performance-new-research-says-its-time-to-think-again/) found that structured interviews predict job performance better, on average, than any other method it compared. The results also varied a good deal from one interview to the next, so treat these five questions as a starting point and check your scores against how people do once they've joined.

## 1. Something you built

**Ask:** "Tell me about something you built recently where AI did a good share of the work."

**Strong:** "We moved 2,000 tests to a new framework. I had it do forty first and read every one. It handled the simple ones well, so I gave it those. I kept the payment tests, because I couldn't have explained a mistake in them."

**Weak:** "It wrote about 90% of the code, and we finished in a week."

**Follow up:** "What would you hand over now that you didn't then?"

## 2. Something it got wrong

**Ask:** "When did it give you an answer that looked right and wasn't? How did you find out?"

**Strong:** "Some of the new tests passed because they'd stopped checking anything. I found out by breaking the code on purpose to see which tests failed. We do that for every batch now."

**Weak:** "It makes mistakes all the time, so you have to be careful."

**If nothing comes to mind,** give everyone the same second try: "What kind of mistake would you expect in your own work, and how would you catch it?"

## 3. Something you learned

**Ask:** "What do you understand better than you did a year ago because you had AI to work with?"

**Strong:** "How our database plans a query. I kept asking why it had ignored an index until I could predict when it would. Then I fixed two slow reports without help."

**Weak:** "I've learned so much. It's like having an expert on call."

**Follow up:** "Explain it to me." Two minutes is enough to hear whether it stuck.

## 4. Somebody you brought along

**Ask:** "Who else works differently because of something you figured out?"

**Strong:** "Our tester. I showed her how I set up the migration, and she now runs the batches herself and has improved the instructions."

**Weak:** "I posted my setup in the team channel."

A brilliant setup that nobody else can use is the [Lone Wolf](../AIEngineering/What_AI-First_Engineering_Looks_Like.md#the-lone-wolf) problem. Someone who has worked alone can tell you what they'd teach first, and to whom.

## 5. A decision that was yours

**Ask:** "Tell me about a time you overruled it, or it talked you out of something."

**Strong:** "It wanted to retry failed payments automatically. I said no, because our provider sometimes takes the money and then times out. I was right about that one. I was wrong about caching, and it changed my mind with a test."

**Weak:** "We went with what it suggested, and it worked out fine."

**Follow up:** "Which part of that was your call?"

## If they haven't had the chance

Some excellent engineers work at companies that don't allow any of this, and experience is uneven even where it's allowed. When we [surveyed our engineers at Telepathy.ai](../AIEngineering/Building_an_AI-First_Engineering_Culture.md#assess-where-you-are), over half were at the first of four stages.

Replace the five questions with one, and score it the same way: "Pick something from your current work. What would you hand to an agent first, what would you keep, and how would you check it?" A strong answer names the part most likely to go wrong and says how they'd know.

## Before each new opening

Run the questions past the current models, and replace any that no longer tell candidates apart. This set dates from December 2026.

Candidates answer all of this without an assistant. [Why I'd Ban AI in Interviews Today](./Why_Ban_AI_in_Interviews_Today.md) explains that choice.

---

## 🧭 Navigation

**🏠 [Engineering Culture](../README.md)** → **📂 [Culture](../README.md#culture)** → **📄 Hiring for an AI-First Team**

**Quick Links:** [🔝 Back to Top](#hiring-for-an-ai-first-team) | [💬 Feedback](https://github.com/bordenet/Engineering_Culture/issues/new)

**Related Topics:**
- [Why I'd Ban AI in Interviews Today](./Why_Ban_AI_in_Interviews_Today.md) - *I hire for AI fluency, and I'd still leave the assistant outside*
- [Ask Better Questions](./Ask_Better_Questions.md) - *Why every piece of agent output needs a person's name on it, and what that person owes the team*
- [Building an AI-First Engineering Culture](../AIEngineering/Building_an_AI-First_Engineering_Culture.md) - *From assessment through scaling*

---

*Seen this go differently on your team? [Open an issue](https://github.com/bordenet/Engineering_Culture/issues/new) and tell me about it.*

***

*Licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Reuse freely; attribution appreciated, not required.*
