# Hiring for an AI-First Team

*Five structured questions, and the bar for passing them*

If you aren't fluent in AI by now, you aren't competitive for an engineering job on my team, full stop. That goes for every level.

Fluent doesn't mean knowing a lot of tools. It means you can say what you handed over, what you kept, and how you checked the result. We can teach you our tools. The habit of checking the work has to be there already. ([Building an AI-First Engineering Culture](../AIEngineering/Building_an_AI-First_Engineering_Culture.md#assess-where-you-are) covers why it matters to the rest of the team.)

Ask every candidate the same five questions, and allow about an hour. Real work from anywhere counts, including side projects and open source, so nobody needs an employer that allows AI. Say all of this in the job posting, the AI ban included.

Every answer gets a yes or a no. **A yes means the candidate made a decision and can name a check that could have shown them wrong.** To pass, they need at least four yeses, and questions 2 and 5 have to be among them. Those two show whether someone checks the work and owns the call.

Two people interview and score separately, after the follow-up question. Some answers will sit on the line. Write down what the candidate said, and settle any difference from the notes. Candidates can change identifying details to protect an employer.

Structure helps. A [major re-analysis of hiring research](https://www.siop.org/tip-article/is-cognitive-ability-the-best-predictor-of-job-performance-new-research-says-its-time-to-think-again/) found that structured interviews predict job performance better, on average, than any other method it compared. Results varied a good deal between interviews, so treat these questions, and my pass mark, as a starting point.

## 1. Something you built

**Ask:** "Tell me about something you built recently where AI did a good share of the work."

**Yes:** "We moved 2,000 tests to a new framework. I had it do forty first, from the messiest corner of the suite, and read every one. It had quietly dropped three checks, so I made it list what each test checked, before and after. I kept the payment tests myself, because a silent mistake there costs customers money."

**No:** "It wrote about 90% of the code, and we finished early."

**Follow up:** "What did you see early on that changed how you did the rest?"

## 2. Something it got wrong

**Ask:** "When did it give you an answer that looked right and wasn't? How did you find out?"

**Yes, for the story:** "Some of the new tests passed because they'd stopped checking anything. A green run couldn't show me which ones, so I broke the code on purpose to see which tests failed. We do that for every batch now."

**No:** "It makes mistakes all the time, so you have to be careful."

**Follow up:** Hand every candidate the same short piece of agent output with one mistake in it, one you haven't published, and ask what they'd check. "It promises one line per order. I'd give it two rows with the same order number, and two lines out would prove it wrong."

These questions are public, so some stories will be rehearsed. This part can't be, so replace it if it leaks. A yes takes both: a real mistake from their own work, however badly nerves spoil the telling, and a check that could prove this output wrong. It doesn't have to be the mistake you planted.

## 3. Something you learned

**Ask:** "What do you understand better than you did a year ago because you had AI to work with?"

**Yes:** "How our database picks an index. I stopped taking its advice until I could predict the answer myself. I'd guess, then look at the database's plan. Now I'm usually right, and I fixed two slow reports without help."

**No:** "I've learned so much. It's like having an expert on call."

**Follow up:** "Explain it to me." Then change one detail and ask what would happen.

## 4. Somebody you brought along

**Ask:** "Who else works differently because of something you figured out? If you've worked alone, what have you written that a new teammate could start from?"

**Yes:** "Our tester. I gave her my steps for the migration and watched her run a batch without helping, because I wanted to know what I'd left out. She got stuck on the rollback, so I rewrote that part. She runs them all now."

**No:** "I posted my setup in the team channel."

**Follow up:** "Where would somebody new get stuck, and how do you know?"

A brilliant setup that nobody else can use is the [Lone Wolf](../AIEngineering/What_AI-First_Engineering_Looks_Like.md#the-lone-wolf) problem. Someone who has worked alone can still get a yes, if they've followed their own instructions on a clean machine and fixed anything missing.

## 5. A decision that was yours

**Ask:** "Tell me about a time you overruled it, or it talked you out of something."

**Yes:** "It wanted to cache customer permissions for an hour. I said no, because when somebody leaves, their access has to end right away. I removed a test user to see what the cache would do, and they could still get in 52 minutes later."

**No:** "We went with what it suggested, and it worked out fine."

**Follow up:** "What would have had to be different for you to decide the other way?"

## Two answers that are easy to misjudge

**Polished, and a no:** "I treat AI as a junior partner. On the migration I defined clear guardrails, validated its output at every stage, and we shipped three weeks early." Every phrase is right, and there's nothing in it you could check. Ask what one of the guardrails stopped. If the answer is another principle, it's still a no.

**Clumsy, and a yes:** "It was kind of a mess, honestly. The date tests all passed and I didn't believe it, so I set the clock to February 29 and half of them should've failed. They didn't. So I did the date ones by hand." There's a doubt, a check, a result, and a decision, all in one untidy answer.

Have your interviewers score these two before their first real candidate, and talk about any difference.

## Before each new opening

Give the questions to a current model, so your interviewers know what an invented story sounds like. Rewrite any follow-up that wouldn't expose one. Once people have been in the job for six months, compare their scores with how they're doing, and rework the question that misled you most. This set dates from December 2026.

Candidates answer all of this without an assistant, unless you've agreed on one as an accommodation. That includes question 2's follow-up, and the scoring stays the same. [Why I'd Ban AI in Interviews Today](./Why_Ban_AI_in_Interviews_Today.md) explains that choice.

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
