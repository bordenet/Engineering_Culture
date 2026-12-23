# The Evolution of AI-First Thinking

AI coding assistants have changed. What worked in 2024 doesn't work in 2026. The tools have evolved, the data is in, and some long-held assumptions need revisiting.

This isn't about abandoning principles. It's about updating them based on evidence.

> **Strong opinions, weakly held.** Form firm beliefs to enable decisive action, but update them when evidence warrants. This framework, popularized by forecaster [Paul Saffo](https://peterattiamd.com/strong-convictions-loosely-held/), is the operating principle behind this post.

## Where This Started

In early 2025, I started [experimenting with guardrails](https://github.com/bordenet/genesis/blob/main/BACKGROUND.md) (now archived) to make AI-assisted development as close to deterministic as the tools allowed. The goal: reduce variance, enforce consistency, make AI coding assistants behave predictably across 9 separate repositories.

I got some things right. Others, not so much. 1,600+ commits. Byte-for-byte diff tools. [Self-reinforcing AI instructions](https://github.com/bordenet/genesis/blob/main/CONTINUOUS_IMPROVEMENT.md). The system held together often enough to validate the idea, not often enough to recommend the approach. Constant surprises, relentless maintenance, every improvement requiring propagation to 9 derived projects. What I was doing was unnatural.

The question became: *what's the better approach?*

## The Conventional Wisdom

Here's what many of us assumed:

- **Conformity tooling ensures consistency.** If you enforce identical patterns everywhere, quality follows.
- **More guardrails = better outcomes.** The tighter the constraints, the fewer the mistakes.
- **AI coding assistants introduce too much variance for production code.** Fine for prototypes, dangerous for real systems.
- **Vibe coding gets you 80% of the way there, but that last 20% is where the risk lives.** Unreviewed edge cases, subtle bugs, architectural drift accumulating silently.

These assumptions weren't unreasonable. They were based on the state of the tools at the time.

## What the 2026 Data Shows

The evidence now tells a more nuanced story:

Recent studies point in the same direction: AI improves throughput on well-scoped tasks, produces mixed results on complex logic, and is now mainstream in enterprise settings. The precise percentages vary, but the direction is consistent.

| Finding | Source |
|---------|--------|
| **~26% more completed tasks** on average with AI coding assistants, with smaller gains for senior developers | [IT Revolution](https://itrevolution.com/articles/new-research-reveals-ai-coding-assistants-boost-developer-productivity-by-26-what-it-leaders-need-to-know/) |
| **19% slower** in early 2025 for experienced developers in codebases they knew well, despite perceiving speedups ([METR's 2026 follow-up](../SDLC/What_to_Estimate_When_Code_Is_Cheap.md#measure-your-own-speedup) points the other way) | [METR study via Ars Technica](https://arstechnica.com/ai/2025/07/study-finds-ai-tools-made-open-source-software-developers-19-percent-slower/) |
| **More than two-thirds** of survey respondents say their organizations use AI in more than one business function | [McKinsey, The State of AI 2025](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai-2025) |

The [International AI Safety Report 2026](https://internationalaisafetyreport.org/publication/2026-report-extended-summary-policymakers) documents the rapid capability trajectory. [Claude Opus 4.6](https://www.anthropic.com/news/claude-opus-4-6) demonstrates what's now possible with extended thinking and improved reasoning.

The tools have changed. The approach must change with them.

## The New Calculus

Here's what I'm finding works better now:

### Architecture-First, AI-Second

Define structure upfront. Let AI handle implementation details. The conformity tooling I built wasn't wrong; it was solving the wrong problem. The answer isn't enforcing identical code across repositories. It's establishing clear architectural boundaries and letting AI work within them.

### Automated Verification at Every Layer

Tests are necessary but not sufficient. Static analysis, linting, type checking, and custom diffing tools catch what tests miss. The goal: **[machines verify machines](https://github.com/bordenet/superpowers-plus/blob/main/skills/engineering/code-review-battery/skill.md), humans review outcomes.** People still choose the questions the machines check, and [Ask Better Questions](../Culture/Ask_Better_Questions.md) is about finding them.

I learned this the hard way. I built project-diff tools that caught divergence across 9 repositories, problems that tests alone would never surface. The lesson: if you're relying solely on test coverage to validate AI-generated code, you're missing entire categories of issues.

### Tooling That Earns Its Keep

Every tool must reduce friction, not add ceremony. If a check doesn't catch real problems, remove it. If a process slows you down without improving quality, kill it.

**And measure it.** If you can't quantify the value a tool adds, you can't defend keeping it. [DocForge AI](https://github.com/bordenet/docforge-ai) runs a defined validation pipeline. Each check remains because it caught a real problem. The ones that didn't? Gone.

### Human-AI Feedback Loops

The most effective pattern I've found: a [`CONTINUOUS_IMPROVEMENT.md`](https://github.com/bordenet/genesis/blob/main/CONTINUOUS_IMPROVEMENT.md) file written *for AI consumption*.

Here's how it works: Every time a defect surfaces (during bootstrapping, after spawning a new project, during code review), I give the AI an explicit prompt: "Record this in CONTINUOUS_IMPROVEMENT.md." The AI logs the problem, the fix, and the lesson learned. The document accumulates institutional memory that no human has to maintain.

The critical part: AI agents are instructed to read this file before starting work. When they bootstrap new projects or generate LLM prompts, they apply every lesson automatically. The bootstrapping code improves. The prompts get sharper. Defects that appeared in project #3 don't reappear in project #9.

This isn't a passive changelog. It's an active feedback loop where the AI both records and consumes the improvements. Each spawned project inherits everything learned from the ones before it.

But here's the caveat: **compounding works in both directions.** Sloppy prompts, unchecked code generation, and undocumented lessons don't just fail to improve; they entrench bad habits at scale. The wrong things compound just as easily as the right ones. Deliberate practice (machine-readable docs, [adversarial review](https://github.com/bordenet/superpowers-plus/blob/main/skills/engineering/progressive-harsh-review/skill.md), explicit feedback capture) is what separates teams that get better from teams that get faster at being mediocre.

### Speed vs. Quality Trade-offs Are Real

Know when you're prototyping (accept risk) vs. shipping (mitigate it). The gains in that table are real, for the right contexts. So was the early-2025 slowdown for experts in code they knew well, though the tools have changed a good deal since. In my experience, pretending otherwise leads to either over-engineering prototypes or under-reviewing production code.

## What's Next

The principles described here are now implemented in the successor to the genesis experiment: [DocForge AI](https://github.com/bordenet/docforge-ai). Shared code is a singleton; plugins define only what varies. In the default workflow, AI does not modify the shared core, which sharply reduces architectural drift. One codebase, one test suite, one PR per fix. The workflow survived. The duplication didn't.

---

## 🧭 Navigation

**🏠 [Engineering Culture](../README.md)** → **📂 [AI Engineering](./README.md)** → **📄 The Evolution of AI-First Thinking**

**Quick Links:** [🔝 Back to Top](#the-evolution-of-ai-first-thinking) | [💬 Feedback](https://github.com/bordenet/Engineering_Culture/issues/new)

**In This Series:**
- [What AI-First Engineering Looks Like](./What_AI-First_Engineering_Looks_Like.md) - *The mindset shift*
- [Building an AI-First Engineering Culture](./Building_an_AI-First_Engineering_Culture.md) - *The how-to guide*
- **You are here:** The Evolution of AI-First Thinking - *2026 update*

**Related Topics:**
- [Mechanisms: Building Self-Correcting Systems](../SDLC/Mechanisms:_Building_Self-Correcting_Systems.md) - *Framework for feedback loops*
- [The experiment's full backstory](https://github.com/bordenet/genesis/blob/main/BACKGROUND.md) - *1,600+ commits, what worked and what didn't (archived repo)*

---

**Previous:** [Building an AI-First Engineering Culture](./Building_an_AI-First_Engineering_Culture.md)

***

*Licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Reuse freely; attribution appreciated, not required.*

