# Hiring for an AI-First Team

*Five structured questions, and the bar for passing them*

If you aren't fluent in AI by now, you aren't competitive for an engineering job on my team, full stop. That goes for every level.

Fluent doesn't mean knowing a lot of tools. It means you can say what you handed over, what you kept, and how you checked the result. We can teach you our tools. The habit of checking the work has to be there already. ([Building an AI-First Engineering Culture](../AIEngineering/Building_an_AI-First_Engineering_Culture.md#assess-where-you-are) covers why it matters to the rest of the team.)

Ask every candidate the same five questions, and allow about an hour. Real work from anywhere counts, including side projects and open source, so an employer that doesn't allow AI doesn't rule anybody out. A first job or a project with one user can earn a Strong. Say all of this in the job posting.

Interviewers score alone. Where they differ, they go back to what the candidate said, and the hiring manager settles what's left. The scores mean this:

- **Strong:** a decision the candidate made, the reason for it, and how they checked it. A test counts as a check, and so does a review by somebody who knows the area. A good argument on its own doesn't.
- **Mixed:** one of those three is still missing.
- **Weak:** two or more are missing. Opinions about AI land here, and so does a result with no story behind it.

Score what you've heard after the follow-up, and only count evidence from the same piece of work. Enthusiasm and polish don't count. These questions are public, so some answers will be rehearsed, and the follow-up is where you'll find out. Candidates can change names and numbers to protect an employer. The sample answers below assume the follow-up added nothing.

**To pass, a candidate needs Strong on at least three of the five, including questions 2 and 5, and no Weak on any.** Those two show whether someone checks the work and owns the call.

A [major re-analysis of hiring research](https://www.siop.org/tip-article/is-cognitive-ability-the-best-predictor-of-job-performance-new-research-says-its-time-to-think-again/) found that structured interviews predict job performance better, on average, than any other method it compared. The results also varied a good deal from one interview to the next, so treat these five, and my pass mark, as a starting point.

## 1. Something you built

**Ask:** "Tell me about something you built recently where AI did a good share of the work."

**Strong:** "We moved 2,000 tests to a new framework. I had it do forty first, from the messiest corner of the suite, and read every one. It had quietly dropped three checks, so I made it list what each test checked, before and after. I kept the payment tests myself, because a silent mistake there costs customers money."

**Weak:** "It wrote about 90% of the code, and we finished early."

**Follow up:** "What did you see in the first batch that changed how you did the rest?"

## 2. Something it got wrong

**Ask:** "When did it give you an answer that looked right and wasn't? How did you find out?"

**Strong:** "Some of the new tests passed because they'd stopped checking anything. A green run couldn't show me which ones, so I broke the code on purpose to see which tests failed. We do that for every batch now."

**Weak:** "It makes mistakes all the time, so you have to be careful."

**Follow up:** "What did you see first?" Then hand every candidate the same short piece of agent output with one mistake in it, one you haven't published, and ask what they'd check. A rehearsed story won't help with that, so the exercise sets the score, even when nerves spoil the story. Somebody with no story at all gets a Weak.

Score the check, and not whether they find the mistake you planted. A Strong picks something in this output that could matter, says why, and says what result would settle it: "I'd run it on an empty file, because it never says what happens with no rows. If I get a zero, I'm wrong about that." A check that would fit any output is a Mixed, and so is pointing at the mistake with no way to prove it. Taking the output as it stands is a Weak.

## 3. Something you learned

**Ask:** "What do you understand better than you did a year ago because you had AI to work with?"

**Strong:** "How our database picks an index. I stopped taking its advice until I could predict the answer myself. I'd guess, run the query, and see. Now I'm usually right, and I fixed two slow reports without help."

**Weak:** "I've learned so much. It's like having an expert on call."

**Follow up:** "Explain it to me." Then change one detail and ask what would happen.

## 4. Somebody you brought along

**Ask:** "Who else works differently because of something you figured out? If you've worked alone, what have you written that a new teammate could start from?"

**Strong:** "Our tester. I gave her my steps for the migration and watched her run a batch without helping, because I wanted to know what I'd left out. She got stuck on the rollback, so I rewrote that part. She runs them all now."

**Weak:** "I posted my setup in the team channel."

**Follow up:** "Where would somebody new get stuck, and how do you know?"

A brilliant setup that nobody else can use is the [Lone Wolf](../AIEngineering/What_AI-First_Engineering_Looks_Like.md#the-lone-wolf) problem. Someone who has worked alone can still earn a Strong, with instructions they've tested by starting over on a clean machine, or by handing them to a friend.

## 5. A decision that was yours

**Ask:** "Tell me about a time you overruled it, or it talked you out of something."

**Strong:** "It wanted to cache customer permissions for an hour. I said no, because when somebody leaves, their access has to end right away. I removed a test user to see what the cache would do, and they could still get in 52 minutes later."

**Mixed:** the same answer without the test user.

**Weak:** "We went with what it suggested, and it worked out fine."

**Follow up:** "What would have had to be different for you to decide the other way?"

## Two answers that are easy to misjudge

**Polished, and Weak so far:** "I treat AI as a junior partner. On the migration I defined clear guardrails, validated its output at every stage, and we shipped three weeks early." Every phrase is right, and there's nothing in it you could check. Ask what one of the guardrails stopped. If the answer is another principle, it stays a Weak.

**Clumsy, and Strong:** "It was kind of a mess, honestly. The date tests all passed and I didn't believe it, so I set the clock to February 29 and half of them should've failed. They didn't. So I did the date ones by hand." There's a doubt, a check, a result, and a decision, all in one untidy answer.

Have your interviewers score these two before their first real candidate, and talk about any difference.

## Before each new opening

Give the questions and follow-ups to a current model and read its answers. If one of them would score Strong, rewrite the follow-up. Once people have been in the job for six months, compare their scores with how they're doing, and rework the question that misled you most. This set dates from December 2026.

Candidates answer all of this without an assistant, unless you've agreed on one as an accommodation. That covers the exercise too, and the scoring stays the same. [Why I'd Ban AI in Interviews Today](./Why_Ban_AI_in_Interviews_Today.md) explains that choice.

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
