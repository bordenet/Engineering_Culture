# What AI-First Engineering Looks Like

In late 2024, Telepathy.ai's proprietary AI backend was rendered obsolete in months. The LLM shift was abrupt and unforgiving, invalidating years of product and platform assumptions almost overnight. We parted ways with data scientists, AI researchers, and speech specialists who had spent six years building the platform. Where there had been a 70-person organization, 12 people remained.

We couldn't compete by doing things the old way with fewer people. We had to change how we work. Engineers who'd been quietly pioneering AI usage suddenly had a willing audience. Within six months, the smaller team was shipping faster on the highest-priority work than the larger team had.

The company still failed. The market had moved before we did, and no amount of velocity could close that gap. But the lessons transferred.

AI-First isn't about tools. It's about defaulting to "collaborate with AI, augment your team with AI, learn with AI" instead of "Google it" and building that reflex into how teams think, plan, and ship. The tools matter less than the mindset: *AI is how we work now. Not a novelty. Not a shortcut. The default.* Tools like [Superpowers](https://github.com/obra/superpowers), which teaches coding agents disciplined workflows rather than ad-hoc prompting, embody this shift.

## What AI-First Is NOT

AI-First has failure modes. I've seen all of these:

### The Lone Wolf

One engineer races ahead with experimental tools: custom prompts, new models, workflows nobody else understands. They're productive, but their knowledge doesn't transfer. When they're out, nobody can maintain the code, support the workflow, or teach others how it works.

**When this is fine:** Early exploration phase. Someone needs to scout the territory.

**When it's a problem:** When the gap persists. If one person has been "way ahead" for months and nobody's caught up, you have a knowledge silo, not a pioneer. The team can't adopt what they can't understand.

**The fix:** Require scouts to document and teach. Codify what works into [reusable skills](https://github.com/bordenet/superpowers-plus/blob/main/skills/productivity/skill-authoring/skill.md) that others can run without understanding the internals. Exploration without diffusion is waste.

### Tool Sprawl

In the early days, engineers were experimenting with multiple unrelated AI tools simultaneously. VS Code, Cursor, GitHub Copilot, ChatGPT, Claude Code, Augment, SourceGraph Cody, and more. Everyone had their favorite. Few people could help each other because few were using the same thing. Confusion about which tool for which task. Token consumption costs were piling up, but the far worse problem was that sharing and economy of scale weren't possible.

We've consolidated some of the team's tools, but we don't yet know whether a single shared set is the right answer. Shared tools make it easier for people to help each other. Some pragmatic compromises are necessary, and the goal isn't rigid uniformity.

**The fix, so far:** Allow short experiments, then converge on the tools the team can support and teach, and keep checking whether that's still the right call.

### AI as Crutch

Using AI to avoid thinking rather than to amplify it. [Accepting the first output without critique](https://github.com/bordenet/superpowers-plus/blob/main/skills/engineering/progressive-harsh-review/skill.md). Generating code you don't understand. This is how you ship bugs at scale.

AI-First means AI *augments* human judgment. The human is still responsible for the output. If you can't explain why the code works, you shouldn't ship it. [Ask Better Questions](../Culture/Ask_Better_Questions.md) shows what to ask before you do.

### The Big Bang

Waiting for the perfect AI strategy before doing anything. Forming committees. Writing policy documents. Meanwhile, competitors are iterating.

**The fix:** Start small. Automate PR descriptions this week. Evaluate in two weeks. Iterate. Perfect is the enemy of shipped.

When you avoid these traps, something interesting happens.

## Compounding Returns

The difference between teams that use AI and teams that are AI-first: the AI-first teams feed what they learn back into the tools themselves. Every debugging session, every failed prompt, every model migration becomes a permanent improvement to the system.

[superpowers-plus](https://github.com/bordenet/superpowers-plus) is my working example. It's a skill framework for coding agents that gets better with use. Skills [debug and optimize themselves](https://github.com/bordenet/superpowers-plus/blob/main/skills/engineering/systematic-debugging/skill.md), [adjust when underlying models change](https://github.com/bordenet/superpowers-plus/blob/main/skills/observability/evolution-loop/skill.md), refactor for new extensibility, and compress their own prompts to cut token consumption. The framework doesn't just run on AI; it treats its own tooling as a product under continuous development.

In my experience, most teams use AI to write code but never use AI to improve how they use AI. That's where the compounding happens.

## When NOT to Use AI

AI-First doesn't mean AI-always. Know when to reach for something else:

**When you're in truly novel territory - at first.** AI models are trained on existing patterns. If you're solving a problem nobody's solved before, the first AI response may be a confident-sounding wrong answer. But that doesn't mean stop using AI. It means [decompose first](https://github.com/bordenet/superpowers-plus/blob/main/skills/productivity/plan-and-execute/skill.md). Break the novel problem into smaller pieces. If you get stuck, [step back and re-examine your assumptions](https://github.com/bordenet/superpowers-plus/blob/main/skills/productivity/think-twice/skill.md). Most sub-problems map to known patterns that AI handles well.

**When you're learning fundamentals.** If you're a junior engineer learning how promises work, don't let AI write all your async code. You need to build intuition. AI accelerates experts; it can atrophy beginners. [Growing Engineering Judgment](../Culture/Growing_Engineering_Judgment.md) covers what to do instead.

**When human judgment is central.** Ethical decisions, personnel matters, customer trust situations. These require human accountability. AI can provide information, but humans must own the decision.

That said, "human judgment required" doesn't mean "AI excluded." Code review is a good example. A human reviewer should have the final say on everything outside [the short list agents may merge alone](../Culture/Tech_Lead_and_Engineering_Manager.md), but running [multi-agent AI reviewers](https://github.com/bordenet/superpowers-plus/blob/main/skills/engineering/code-review-battery/skill.md) in parallel can catch things humans miss: subtle race conditions, overlooked edge cases, security patterns buried in a large diff. The AI doesn't replace the human reviewer there. It makes sure they're not the only line of defense.

---

## 🧭 Navigation

**🏠 [Engineering Culture](../README.md)** → **📂 [AI Engineering](./README.md)** → **📄 What AI-First Engineering Looks Like**

**Quick Links:** [🔝 Back to Top](#what-ai-first-engineering-looks-like) | [💬 Feedback](https://github.com/bordenet/Engineering_Culture/issues/new)

**In This Series:**
- **You are here:** What AI-First Engineering Looks Like
- [Building an AI-First Engineering Culture](./Building_an_AI-First_Engineering_Culture.md) - *The how-to guide*
- [The Evolution of AI-First Thinking](./The_Evolution_of_AI-First_Thinking.md) - *2026 update with industry data*

**Related Topics:**
- [Mechanisms: Building Self-Correcting Systems](../SDLC/Mechanisms:_Building_Self-Correcting_Systems.md) - *Framework for scaling practices*
- [People-Process-Technology Triad](../Culture/People_-_Process_-_Technology_Triad.md) - *AI amplifies the Technology layer*
- [Professional Writing Tips](../Culture/Professional_Writing_Tips.md) - *AI-assisted documentation*

---

**Next:** [Building an AI-First Engineering Culture](./Building_an_AI-First_Engineering_Culture.md)

***

*Licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Reuse freely; attribution appreciated, not required.*
