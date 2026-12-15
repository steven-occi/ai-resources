# Performance and incidents

> *Approval is a snapshot. Performance is a film.*

## The problem

AI workers change after they are hired. Vendors update models, the work drifts, data changes, and an AI worker that was excellent in evaluation becomes mediocre or wrong in ways nobody notices because nobody is looking. When something does go badly wrong, organizations tend to respond in one of two ways: blame the person who trusted the output, or switch the AI off and never use it again. Neither fixes anything.

Performance and incidents is AIR's management practice. It measures AI workers on their work, reviews them on a schedule, and learns from failure without blame.

## Key term: drift

**Drift** is a change in an AI worker's performance over time without a deliberate change to its role. It has these traits:

- **Unplanned.** Nobody decided to change how it works.
- **Often silent.** Outputs still look plausible. Quality falls before anyone complains.
- **Has many causes.** A model update from the vendor, a change in the inputs, a change in the work itself, or a change in the people reviewing its output.

## Key term: AI incident

An **AI incident** is an event in which an AI worker causes or nearly causes harm: to people, customers, the organization, or the people working with it. Near misses count. An AI worker acting outside its [scope of authority](inventory-and-ownership.md) is an incident even if no harm resulted.

## What it is not

- **Not system monitoring.** Uptime and latency matter, but IT watches those. AIR watches whether the work is good.
- **Not a security incident process.** If an AI worker is attacked or leaks data, security leads. AIR joins to handle the work, the people and the lessons.
- **Not a judgment on the person.** A human who approved a wrong output is part of the system, not the cause of the incident. The question is why the system made that mistake easy.

## Why it matters

The value of evaluation decays from the day an AI worker is approved. Without review, an organization is trusting a test that may be months out of date, on a model that may have changed underneath it.

The rules:

- **Every AI worker is reviewed on a schedule, and again whenever its model or vendor changes.** Higher-risk roles are reviewed more often.
- **Every AI incident that harms a person gets a written, blameless postmortem.**
- **An AI worker that repeatedly acts outside its scope of authority is paused** until its owner and AIR agree on a fix.

Each organization sets the cadence and deadlines. See [starting points](../practices/starting-points.md#reviews-and-incidents).

## How to do it

### Measure the work it was hired for

Use the standard written into the [role](evaluation-and-approval.md). Sample real output regularly and have someone who knows the work judge it. Track error rate, the kinds of errors, cost per unit of work, and how often humans override it. A rising override rate is often the first sign of drift.

### Review on a schedule

A **performance review** for an AI worker asks: Is it still doing the role it was hired for? Is it meeting the standard? Has its scope crept? Has the model or vendor changed? Is the owner still the right person? Has it passed its [knowledge checks](culture-and-conduct.md)? Are the people affected still affected in the way we planned? The outcome is one of: continue, change (retrain, re-scope, re-evaluate), or retire.

### Handle incidents blamelessly

When something goes wrong: contain first (pause the AI worker or narrow its scope), then repair harm to the people affected, then write a postmortem. The postmortem describes what happened, the impact, the causes in the system, and the actions that will prevent it happening again, each with an owner. It names roles, not people to blame. See the [AI incident postmortem template](../practices/incident-postmortem.md).

### Share what you learn

Postmortems are most useful when other teams read them. Publish them inside the organization. Where possible, anonymize them and share them with the wider AIR community; the field learns faster when failures are public.

## Conclusion

An AI worker you have stopped watching is an AI worker you have stopped managing. Review it like you would review anyone else doing important work: regularly, on evidence, and fairly.
