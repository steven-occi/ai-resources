# Resilience

> *Every AI worker has a last day. Decide now what happens after it.*

## The problem

Organizations come to depend on AI workers faster than they notice. A process that used to need a team now needs one person and three AI workers. Then the vendor deprecates the model, changes its pricing, has a week-long outage, or is acquired. A regulator rules a use unlawful. The AI worker stops, and nobody remembers how to do the work by hand, because the people who did it moved on and the knowledge left with them.

Resilience is AIR's continuity practice. Its goal is an organization that can run without AI: people keep the skills to do their jobs without it, critical work has a fallback, and retirement is a deliberate act rather than an accident.

## Key term: AI dependency

An **AI dependency** is a piece of work the organization cannot do, at acceptable cost or speed, without a specific AI worker. It has these traits:

- **Specific.** It names the work and the AI worker, model or vendor it depends on.
- **Measured by recovery.** It is described by how long it would take, and what it would cost, to do the work another way.
- **Accumulates quietly.** It grows as human skill fades and processes are rebuilt around the AI worker.

## Key term: retirement

**Retirement** is the deliberate end of an AI worker's employment: its access is removed, its work is moved, its data is handled, its knowledge is captured, and its inventory entry is closed.

## What it is not

- **Not IT disaster recovery.** IT restores systems. Resilience makes sure the work can continue, which may mean people doing it by hand.
- **Not keeping everything manual just in case.** That throws away the benefit of AI. Resilience is about knowing your dependencies and choosing which ones need a fallback.
- **Not switching it off.** Turning off an AI worker without moving its work, access and data is abandonment, not retirement.

## Why it matters

Models are retired on vendor timelines, not the organization's. Skills that are not used fade. The longer an AI worker does a piece of work, the harder it becomes to do without it. For critical work, that is a risk to manage on purpose, the same way an organization manages the risk of a single person being the only one who knows a critical process.

The rule: **for every high-risk AI worker, the organization knows how it would move the critical work to people or to another AI worker, and has tested that it can.** How fast, and how often to test, depends on the work. See [starting points](../practices/starting-points.md#recovery).

## How to do it

### Map dependencies

Use the [inventory](inventory-and-ownership.md) to record, for each AI worker, what work depends on it and how long recovery would take. Flag any critical work with no fallback.

### Prevent skill atrophy

**Skill atrophy** is the gradual loss of people's ability to do, check or understand work that AI now does for them. It is quiet: output stays fine until the day the AI is wrong or gone. Preventing it is part of AIR's job. People should keep the skills to do their jobs without AI, and enough understanding of what the AI does to catch its mistakes.

For critical work, keep enough people able to do it by hand. That may mean rotating people through manual work, keeping documentation current, or having a reviewer role that stays close enough to the work to take over. This also links back to [people and transitions](people-and-transitions.md): the people who did the work before the AI worker are often the best fallback, if they were placed nearby.

### Plan the exit before you need it

Each high-risk AI worker has an exit plan: where the work goes, how data is returned or deleted, what contract terms apply, and what the people working with it need to know. Write it during onboarding, when it is easy, not during the outage, when it is not.

### Retire on purpose

When an AI worker is retired, follow the [offboarding runbook](../practices/offboarding-runbook.md): notify the people who work with it, move its work, remove its access and credentials, handle its data under policy, capture what it learned that is worth keeping (prompts, handbooks, edge cases, known failures), and close its inventory entry with a short note on why it was retired.

## Conclusion

An organization that can no longer work without its AI does not manage that AI; it depends on it. Resilience is the work no one thanks you for until the day it is the only work that matters.
