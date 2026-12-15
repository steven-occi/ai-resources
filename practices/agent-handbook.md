# Agent handbook

*Example template. Adapt to your organization.*

An agent handbook is the written guide an AI worker works under. It is written for **both the AI worker and the humans around it**: the AI worker uses it as its instructions and rules, and the people who work with it, review it or own it use it to know what to expect.

It is layered the way a large company's guidance for employees is. Everyone gets the same company handbook. Each role then adds its own training and policy: in one company, government sales and medical engineering follow the same code of conduct but very different specialized rules. AI workers work the same way.

| Layer | Who gets it | Who owns it | Changes when |
|---|---|---|---|
| **Organization handbook** | Every AI worker | AIR | Organization-wide policy changes |
| **Function handbook** (optional) | Every AI worker in a function, such as sales or engineering | AIR with the function's leader | The function's rules or regulations change |
| **Role handbook** | One AI worker role | The AI owner, reviewed by AIR | The role, scope or standard changes |

Lower layers add to higher ones and may make them stricter, never looser. When layers conflict, the stricter rule wins and the conflict is reported to AIR.

## Organization handbook

The same for every AI worker. Write it once, keep it short, and load it into every AI worker.

- Who the organization is and what it values.
- Culture and presentation: tone, language, brand and manners.
- Rules every AI worker follows: confidentiality, data handling, honesty about being an AI, how to treat people, what no AI worker may ever do here.
- That a human is always accountable, and how to reach one.
- How to escalate when unsure, and when to stop.
- How to handle requests outside its scope of authority.

## Function handbook (optional)

For functions with their own rules, regulations or culture. Examples: government sales (procurement rules, security clearances, what can be said to public officials), medical engineering (safety and quality regulations, documentation standards), finance (approval limits, audit trails).

- Regulations and standards that apply to this function.
- Specialized policies and terms.
- Function-specific training material and examples of good work.

## Role handbook

One per AI worker role.

### Role

- What this AI worker is for, in one sentence.
- The tasks it does.
- The standard its work is held to.
- Training material for the role: examples of good and bad work, edge cases, known failures.

### Scope of authority

- **May do on its own:**
- **May do with human approval (and whose):**
- **Must never do:**

### How it works with people

- Who it works for and with.
- How and when it escalates to a human.
- How people can question its output or report a problem.

### Owner and records

- AI owner:
- Inventory entry (link):
- Model and version:
- Handbook layers it uses (organization, function, role) and their versions:
- Approved on, last reviewed on, next review due:

## Keeping it usable for both readers

- Write in plain language. If a new human colleague could not follow it, neither can the AI worker reliably.
- Keep the version the AI worker loads and the version humans read the same text, so they never disagree.
- Version each layer. When any layer changes, the AI workers that use it rerun their [knowledge checks](../scope/culture-and-conduct.md) before the change goes live.
- Pair each layer with the knowledge checks that test it, the way human training comes with a quiz.
