# Heroics Are a Warning Sign

*What a rescue tells you about the system that needed one*

At iStreamPlanet, some people tried to [shoulder all the production alarms themselves](../EngFundamentals/How_to_Construct_a_Useful_Dashboard.md#phase-5-implement-production-alerting). They burned out, the alarms kept coming, and the underlying problems didn't get fixed any faster. What helped was spreading the load and tuning relentlessly, and some of those same people helped lead us there.

Teams review failures. A rescue usually gets a thank-you message, so whatever made it necessary is still there the next time. Review the rescue too, the way you'd review [any other incident](../SDLC/Mechanisms:_Building_Self-Correcting_Systems.md#blameless-post-incident-review).

## What a rescue costs

When a system needs one particular expert to recover it, customers are depending on that person being available. The quick fix tends to stay in place, what the expert knows doesn't get written down, and they can't take a vacation without worrying about it. Google's SRE book names [what too much repeated work like this leads to](https://sre.google/sre-book/eliminating-toil/): burnout, stalled careers, and good people leaving.

The same risk builds up in ordinary working hours when only one engineer understands the team's agent setup. That's the [Lone Wolf](../AIEngineering/What_AI-First_Engineering_Looks_Like.md#the-lone-wolf) problem, and it needs the same attention.

## What to do instead

Share the on-call load across the team, with enough people to cover it and time for a proper handoff. Write runbooks that somebody other than the author can use, and let people practice with them on past incidents or in a test environment, so that their first try isn't during an outage. Where the same repair keeps coming back, automate it.

Then look at what the team rewards. If rescues get more recognition than the work that makes them unnecessary, change that. Thank the rescuer, and thank the engineer who fixed the cause just as publicly. Prevention is harder to see than a rescue, so a leader has to point it out.

---

## 🧭 Navigation

**🏠 [Engineering Culture](../README.md)** → **📂 [Culture](../README.md#culture)** → **📄 Heroics Are a Warning Sign**

**Quick Links:** [🔝 Back to Top](#heroics-are-a-warning-sign) | [💬 Feedback](https://github.com/bordenet/Engineering_Culture/issues/new)

**Related Topics:**
- [Mechanisms: Building Self-Correcting Systems](../SDLC/Mechanisms:_Building_Self-Correcting_Systems.md) - *Turning good intentions into systems*
- [The Myth of Hypercare](./The_Myth_of_Hypercare.md) - *Ownership after launch*
- [Growing Engineering Judgment When AI Writes the Code](./Growing_Engineering_Judgment.md) - *How to get the practice that writing everything by hand used to give you*

---

*Have hard-won lessons about on-call? I'd love to hear them. [Open an issue](https://github.com/bordenet/Engineering_Culture/issues/new) to share.*

***

*Licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Reuse freely; attribution appreciated, not required.*
