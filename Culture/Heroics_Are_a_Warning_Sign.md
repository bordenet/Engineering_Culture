# Heroics Are a Warning Sign

*What a rescue tells you about the system that needed one*

At iStreamPlanet, some people tried to [shoulder all the production alarms themselves](../EngFundamentals/How_to_Construct_a_Useful_Dashboard.md#phase-5-implement-production-alerting). They burned out, the alarms kept coming, and the underlying problems didn't get fixed any faster. What helped was spreading the load and tuning relentlessly, and some of those same people helped lead us there.

Teams review failures. A rescue usually gets a thank-you message, so whatever made it necessary is still there the next time. Review the rescue too.

## Write it up like an incident

Use roughly the shape of a [COE](../SDLC/Mechanisms:_Building_Self-Correcting_Systems.md#blameless-post-incident-review). The incident under review is that the system needed a hero.

| Section | What to write |
|:--|:--|
| What happened | The timeline, who stepped in, whether they were on call, and how they found out |
| What went well | What customers were spared, and a thank-you by name. Say how the person will get the time back. |
| What went wrong | What the on-call engineer tried, and where the runbook ran out. "Restart the services" is a typical entry, with no mention of the order they have to start in. |
| Where we got lucky | Google's [example postmortem](https://sre.google/sre-book/example-postmortem/) has this heading. Use it for anything that depended on one person seeing a message. |
| Impact | The customer impact, and the cost to the rescuer: how many times this has happened in the past year, and what work it interrupted |
| Why it took a hero | Usually one person had the knowledge, and neither they nor the team had noticed how rare it was. |

The rescuer's cost belongs in there because it adds up. Google's SRE book names [what too much repeated work like this leads to](https://sre.google/sre-book/eliminating-toil/): burnout, stalled careers, and good people leaving.

## Then take four actions

1. Write down what the rescuer knew, without giving them homework. An agent can turn the commands, logs, and chat messages into a timeline and a draft runbook, and flag every step where the reason isn't clear. The rescuer only has to answer those questions.
2. Have somebody else do it. Recreate the failure in a test environment, and let the on-call engineer work from the new runbook while the rescuer watches without helping. Fix whatever gets in the way, whether that's the runbook, their access, or the environment.
3. Remove the need for it. If services have to start in a certain order, make each one wait for the ones it depends on. If a retry can ship an order twice, have the receiver ignore an ID it has already seen. Give this to a named engineer other than the rescuer, with a date, and take something else out of the plan to make room.
4. Look for the next one. Ask each person on the team whose vacation makes them nervous. Count the daytime rescues, too: the [only person who can repair the team's agent setup](../AIEngineering/What_AI-First_Engineering_Looks_Like.md#the-lone-wolf), and the reviewer who reads twice their share because so much more code is being written.

Go through the review with the team and start with what went well. When the third action is finished, thank that engineer in front of the team as well. Prevention is harder to see than a rescue, so a leader has to point it out.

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
