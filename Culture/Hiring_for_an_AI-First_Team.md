# Hiring for an AI-First Team

*Five structured questions, and the bar for passing them*

If you aren't fluent in AI by now, you aren't competitive for an engineering job on my team, full stop. That goes for every level.

Fluent doesn't mean knowing a lot of tools. It means you can say what you handed over, what you kept, and how you checked the result. This guide tests for that. ([Building an AI-First Engineering Culture](../AIEngineering/Building_an_AI-First_Engineering_Culture.md#assess-where-you-are) covers why it matters to the rest of the team.)

Ask every candidate the same five questions, and allow about ten minutes for each. Real work from anywhere counts, including side projects and open source, so an employer that doesn't allow AI doesn't rule anybody out. Say all of this in the job posting. Interviewers score alone, before they compare notes:

- **Strong:** a specific piece of work, a decision the candidate made, the reason for it, and how they checked the result.
- **Mixed:** a specific piece of work, with the decision or the check still missing after the follow-up. Expect most first answers to land here.
- **Weak:** opinions about AI, or a result with no account of who decided anything.

**To pass, a candidate needs Strong on at least three of the five, including questions 2 and 5, and no Weak on any.** Those two show whether someone checks the work and owns the call.

Enthusiasm and polish don't score. Neither does a well-rehearsed first answer, and since these questions are public, some will be rehearsed. Ask the follow-up every time, and score what you hear after it.

The structure matters. A [major re-analysis of hiring research](https://www.siop.org/tip-article/is-cognitive-ability-the-best-predictor-of-job-performance-new-research-says-its-time-to-think-again/) found that structured interviews predict job performance better, on average, than any other method it compared. The results also varied a good deal from one interview to the next, so treat these five questions as a starting point and check your scores against how people do once they've joined.

## 1. Something you built

**Ask:** "Tell me about something you built recently where AI did a good share of the work."

**Strong:** "We moved 2,000 tests to a new framework. I had it do forty first, from the messiest corner of the suite, and read every one. If it could handle those, I'd trust it with the rest. I kept the payment tests myself, because a silent mistake there costs customers money."

**Weak:** "It wrote about 90% of the code, and we finished early."

**Follow up:** "What did you see in the first batch that changed how you did the rest?"

## 2. Something it got wrong

**Ask:** "When did it give you an answer that looked right and wasn't? How did you find out?"

**Strong:** "Some of the new tests passed because they'd stopped checking anything. I found out by breaking the code on purpose to see which tests failed. We do that for every batch now."

**Weak:** "It makes mistakes all the time, so you have to be careful."

**Follow up:** "Take me through the last one you caught. What did you see first?" "Nothing comes to mind" is a Weak. Anyone who uses AI for real work has one of these stories.

## 3. Something you learned

**Ask:** "What do you understand better than you did a year ago because you had AI to work with?"

**Strong:** "How our database plans a query. I kept asking why it had ignored an index until I could predict when it would. Then I fixed two slow reports without help."

**Weak:** "I've learned so much. It's like having an expert on call."

**Follow up:** "Explain it to me." Then change one detail and ask what would happen.

## 4. Somebody you brought along

**Ask:** "Who else works differently because of something you figured out?"

**Strong:** "Our tester. I showed her how I set up the migration, and she now runs the batches herself."

**Weak:** "I posted my setup in the team channel."

**Follow up:** "What did they change about it once it was theirs?"

A brilliant setup that nobody else can use is the [Lone Wolf](../AIEngineering/What_AI-First_Engineering_Looks_Like.md#the-lone-wolf) problem. If someone has only worked alone, ask what they'd teach a teammate first, and score that.

## 5. A decision that was yours

**Ask:** "Tell me about a time you overruled it, or it talked you out of something."

**Strong:** "It wanted to cache customer permissions for an hour. I said no, because when somebody leaves, their access has to end right away. It did talk me out of a second database, with a load test."

**Weak:** "We went with what it suggested, and it worked out fine."

**Follow up:** "What would have had to be different for you to decide the other way?"

## Two answers that are easy to misjudge

**Polished, and Mixed at best:** "I treat AI as a junior partner. On the migration I defined clear guardrails, validated its output at every stage, and we shipped three weeks early." Every phrase is right, and there's nothing in it you could check. Ask what one of the guardrails stopped. If the answer is another principle, the score stays where it is.

**Clumsy, and Strong:** "It was kind of a mess, honestly. The date tests all passed and I didn't believe it, so I set the clock to February 29 and half of them should've failed. They didn't. So I did the date ones by hand." There's a doubt, a check, a result, and a decision, all in one untidy answer.

Have your interviewers score these two before their first real candidate, and talk about any difference.

## Before each new opening

Give the questions and follow-ups to a current model and read its answers. If one of them would score Strong, rewrite the follow-up. Once people have been in the job for six months, compare their scores with how they're doing, and drop any question that told you nothing. This set dates from December 2026.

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
