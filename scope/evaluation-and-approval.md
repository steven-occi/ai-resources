# Evaluation and approval

> *A demo is not an interview.*

## The problem

AI usually arrives because someone saw a demo. A vendor shows a polished example, a team tries it on a few cases, it looks good, and it goes into real work. Nobody wrote down what the job was, so nobody can say whether the AI is good at it. Problems surface weeks later in production, where they are expensive, visible and sometimes harmful. Meanwhile, teams that want to do it properly find no process to follow, so they either wait or go around.

Evaluation and approval is AIR's hiring process. It covers the whole [AI workforce](inventory-and-ownership.md): AI tools that people use with oversight, and AI workers that operate without it. It decides, on evidence and before work starts, whether an AI tool is fit for the uses proposed, or an AI worker is fit for a defined role, and it does so fast enough that teams use it.

## Key term: role

A **role** is the job an AI worker is hired to do. A well-defined role has:

- **Work.** The specific tasks, inputs and outputs. "Summarize customer calls into the CRM" rather than "help sales".
- **A standard.** How good the work must be, measured the same way it was measured when people did it, or would be.
- **Authority.** What the AI worker may do on its own, what needs human approval, and what it may never do. This becomes its [scope of authority](inventory-and-ownership.md).
- **Context.** Who it works with, which systems and data it touches, and who is affected by its output.
- **Risk tier.** How much harm a failure could do, which sets how much evaluation the role needs.

The same model can fill many roles, and must be evaluated for each. Passing for one role says little about another.

## What it is not

- **Evaluation is not procurement.** Procurement asks whether the vendor is sound and the contract is acceptable. Evaluation asks whether this AI can do this job. Both are needed; neither replaces the other.
- **It is not a security review.** Security asks whether the system can be attacked or leak data. AIR relies on that review and does not repeat it.
- **It is not model benchmarking.** Public benchmarks measure models on general tasks. A role needs evidence on the organization's own work.
- **It is not a one-time event.** Approval is for a role, a version and a scope. A new model version, a wider scope or a new data source means a new evaluation, scaled to the change.

## Why it matters

The cost of finding a problem rises the later you find it. A wrong answer found in evaluation costs a test case. The same wrong answer found in production can cost a customer, a regulator's attention or a person's job. Regulation is moving the same way: under the EU AI Act, AI used in recruitment, worker management and other employment decisions is classed as high risk, with obligations for deployers due to apply from December 2027.

What keeps this usable is **time to decision**, scaled by risk tier.

The rule: **the effort of review matches the risk of the role.** Every organization sets its own tiers and decision times, and publishes them so teams know what to expect. A low-risk AI worker should be approved in days, not months. See [starting points](../practices/starting-points.md#risk-tiers-and-time-to-decision) for tiers and targets you can adapt.

## How to do it

### Start from the role, not the tool

The requesting team writes the role before anyone tests a product. If they cannot describe the work, the standard and the authority, they are not ready to hire. AIR helps them write it. See the [AI hiring checklist](../practices/ai-hiring-checklist.md).

### Test on real work

Collect a sample of real past cases, including the hard and unusual ones, and the outcome a skilled person produced. Run the candidate against them. Have someone who does the work judge the results, blind to whether a person or the AI produced them where possible. Record what it got wrong as well as the score; the kind of mistake matters as much as the rate.

### Evaluate AI tools for their use, not just their features

AI tools, such as coding assistants for developers, get a lighter evaluation than AI workers, because a person oversees each output. But they still get one. Test them on the team's real work, decide which uses are approved and which are not, set the usage policy, and record them in the inventory. Pay attention to human impact: a tool used by a whole team can change that team's work as much as any AI worker. If it changes what the team's job description should say, the [people and transitions](people-and-transitions.md) process starts.

### Check the human impact

Every evaluation includes a [human impact assessment](people-and-transitions.md). For low-tier roles, it is often one line. It is never skipped.

### Decide, and write down the terms

Approval records the role, the version evaluated, the scope of authority, the AI owner, the risk tier and the date for the first review. This record becomes the AI worker's inventory entry. Rejection records why, so the team can come back with a better case.

### Make it the easy path

If teams go around evaluation, the process is too slow or too heavy for the risk. Fix the process before blaming the teams.

## Conclusion

Hiring is where most of the quality of a workforce is decided, for people and for AI. An hour spent defining the role saves weeks of explaining why the AI did something nobody asked it to do.
