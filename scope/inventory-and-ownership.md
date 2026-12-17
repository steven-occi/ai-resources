# Inventory and ownership

> *If no one owns it, everyone is surprised by it.*

## The problem

Ask most organizations how much AI does work for them and they cannot answer. Some was approved, some came bundled in software the organization already pays for, some was set up by a team over a weekend, and some is a coding assistant every developer installed on their own. Some of it can act on the organization's behalf without anyone looking. When one misbehaves, the first hour of the incident is spent finding out who set it up. When that person has left, the answer may be no one.

Inventory and ownership is AIR's record of who works here. It knows the whole AI workforce, what each part of it may do, and which human answers for it.

## Key term: AI workforce

The **AI workforce** is all the AI that does or shapes work in the organization. This is AIR's scope, the way the workforce is HR's scope. It does not depend on whether anything is changing: HR's scope is the workforce, not hiring and firing events, and AIR's scope is the AI workforce, not only the moments when AI changes someone's job.

Within the AI workforce there are two tiers. The tier sets how much management each one gets.

| | AI tool | AI worker |
|---|---|---|
| **Defining trait** | A person oversees each output | Operates without constant oversight |
| **Examples** | A coding assistant used by developers; a writing assistant used by a marketing team | An agent that triages and routes tickets on its own; an agent that reconciles invoices overnight |
| **Who is accountable** | The person using it, for each output; AIR for approving the tool | A named AI owner |
| **What AIR does** | Evaluates and approves it, sets usage policy, records it in the inventory, watches its human impact | All of that, plus the full lifecycle: AI owner, scope of authority, agent handbook, knowledge checks, performance reviews and retirement |

When it is unclear, ask: **if this AI made a mistake right now, would a person see it before it took effect?** If yes, it is a tool. If no, it is a worker. The same product can be both: a coding assistant that suggests code is a tool, and the same product set up to open and merge pull requests on its own is a worker.

## Key term: AI worker

An **AI worker** is the part of the AI workforce that operates without constant human oversight. It has these traits:

- **Does work.** It performs tasks, produces work product, or makes or recommends decisions that would otherwise be done by a person.
- **Acts without review of each output.** Its outputs take effect, or move on to the next step, without a person checking each one.
- **Has access.** It reads or writes the organization's data or systems.
- **Persists.** It is set up to do this work repeatedly, not used once.

An AI agent with delegated authority to act is the clearest case.

## What the AI workforce is not

- **Not AI features.** AI built into a product the organization sells to customers is the responsibility of product and engineering. When an organization's own teams use that product's AI internally, that use is part of the AI workforce.
- **Not the model.** One model can sit behind many tools and workers. The inventory tracks uses and roles, not models, and records which model each one uses.

## Key term: trigger

Changes in the AI workforce set off AIR processes. The most important **trigger** is a change to a person's job description, or work that has changed enough that the job description should change: that sets off the [people and transitions](people-and-transitions.md) process, whether the cause is an AI tool or an AI worker. Triggers are events. They are not the boundary of AIR's scope. As AI matures and job descriptions settle, the triggers will fire less often, but the AI workforce will still need managing.

## Key term: AI owner

An **AI owner** is the one named person accountable for an AI worker. They answer for what it does, can change or stop it, and are the first contact when something goes wrong. Owners are usually the manager of the work the AI worker does, not the person who built it. Every AI worker has exactly one.

## Key term: scope of authority

A **scope of authority** is the written statement of what an AI worker may do: on its own, with human approval, and never. Anything not written down is not allowed.

## Why it matters

You cannot evaluate, review, secure, retire or plan around something you do not know exists. Every other area of AIR depends on the inventory being complete and true.

The rule: **an AI worker is never left without an owner.** When an owner leaves or changes role, ownership moves before their access is removed. If no new owner can be found quickly, the AI worker is paused until one is. A human is always accountable. See [starting points](../practices/starting-points.md#ownership-gaps) for a suggested window.

## How to do it

### Keep one inventory

One list, owned by AIR, covering the whole AI workforce. Each approved AI tool gets an entry recording what it is, who may use it, under what policy, and whose work it affects. Each AI worker gets a fuller entry recording: role, owner, scope of authority, model and vendor, version, systems and data it touches, risk tier, approval date, last review date, and the people and roles it affects. Start with a spreadsheet if that is all you have. A complete spreadsheet beats an incomplete platform.

### Find the ones you do not know about

Approval is the main way AI tools and AI workers enter the inventory, but not the only one. Review software purchases and renewals for bundled AI, check identity systems for service accounts and API keys tied to AI services, and ask teams directly. Treat the first discovery sweep as amnesty: the goal is a true list, not punishment.

### Give each AI worker a handbook

Every AI worker works under an **agent handbook**, written for both the AI worker and the people around it. The AI worker uses it as its instructions and rules; people use it to know what the AI worker is supposed to do.

Like guidance for employees in a large company, it is layered. Every AI worker gets the same organization handbook, owned by AIR. Functions with their own rules add a function handbook: government sales and medical engineering in the same company follow very different specialized policy. Each role adds a role handbook with its tasks, standard, training material and scope of authority. Lower layers can make rules stricter, never looser. See the [agent handbook template](../practices/agent-handbook.md).

### Manage access as joiner, mover and leaver

Identity and access management already has a pattern for people: **joiner, mover, leaver**. Access is granted when someone starts, changed when their role changes, and removed when they leave, and each step is approved and recorded. Apply the same pattern to every AI worker's access, so its technical permissions always match its written scope of authority.

- **Joiner.** Access is granted only after approval, only to what the scope of authority allows, with a record of who approved it.
- **Mover.** When an AI worker's role, scope, model or data sources change, its access changes with them, through the same approval. Re-evaluate as the change requires. This is the step most often skipped: access granted for one job quietly stays for the next.
- **Leaver.** When an AI worker is retired, all of its access is removed and the removal is recorded. See the [offboarding runbook](../practices/offboarding-runbook.md).

This turns principle 4, "authority is written down", into something an auditor can test. Access reviews such as those in a SOC 2 examination ask exactly these questions: who approved this access, does it match a documented role, and was it removed when the job ended. Management system standards such as ISO/IEC 42001 expect the same kind of documented, repeatable control. Joiner, mover, leaver covers access only. It is one part of AIR's lifecycle, not the whole of it.

### Tie ownership to the people process

When someone leaves or changes role, HR's offboarding or transfer process asks: does this person own any AI workers? If yes, ownership moves first. This single check prevents most orphaned AI workers.

## Conclusion

An inventory is not glamorous, and it is never finished. It is also the difference between an organization that manages its AI and one that discovers it.
