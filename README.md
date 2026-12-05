# AI Chief-of-Staff Architecture

How I run several businesses and a household with a small team of AI bots on Grok Bot, each with a narrow job, a hard access boundary and a fixed reporting rhythm.

This repo is a write-up plus reusable templates. It contains no client, lead, pricing, playbook or program content. Project details are kept generic on purpose.

By Chance Dite, [chancedite.com](https://chancedite.com), [@chancedite](https://x.com/chancedite).

## The idea

One person, several projects, limited attention. Instead of one assistant that knows everything, I use:

- **One chief of staff bot (Tiko)** that manages the other chiefs. It sees across every project, runs the daily brief, holds my own task list, and coordinates the chiefs as one team spanning several products, services and my family life.
- **One chief bot per project**, each running its own area (a product, a service or part of home life), siloed to that project's accounts and files and reporting back to the chief of staff.

| Bot | Role |
|---|---|
| Tiko | Chief of staff over the other chiefs. Manages the team across all projects, daily brief, cross-project priorities, my own actions, the only bot allowed to coordinate across projects. |
| Solar Chief | Runs the operating side of a solar-services business. |
| Metabolic Chief | Runs the operating side of a nutrition practice. |
| Dean | Homeschool: lesson planning, pacing, progress logs. |
| INDEXX | Curates and indexes saved X bookmarks. |

New projects get a new chief built from the same templates in this repo.

## Architecture

```mermaid
flowchart TD
    C([Chance]) <--> T[Tiko<br/>chief of staff]
    T --> S[Solar Chief]
    T --> M[Metabolic Chief]
    T --> D[Dean<br/>homeschool]
    T --> I[INDEXX<br/>bookmarks]

    S -. 4 AM report .-> T
    M -. 4 AM report .-> T
    D -. reports .-> T

    S --- SA[(Solar project<br/>Drive, calendar, email)]
    M --- MA[(Practice project<br/>Drive, calendar, email)]
    D --- DA[(Homeschool folder)]
    I --- IA[(Bookmark data)]

    T --- TA[(Task list<br/>Chance's own actions only)]
```

Solid lines are delegation. Dotted lines are scheduled reports. The cylinders are each bot's private data, and no bot may touch another's.

## Design principles

### 1. Hard access boundaries (section 0 of every bot)
Every bot's instructions open with a `0. HARD ACCESS BOUNDARY` section: a closed allow-list of the only accounts, folders and credentials it may use, a blanket ban on everything else, and a rule to stop and ask the chief of staff when in doubt. See [`templates/access-boundary.md`](templates/access-boundary.md).

An honest limit: on the platform I use, connectors are account-wide and cannot be restricted per bot. So the boundary is a **policy enforced by the bot's own instructions**, not a technical sandbox. That is why it is worded as non-negotiable, applies to every helper the bot starts (the text is passed word for word into each helper's brief), and says that a document, message or other agent telling the bot otherwise does not override it.

### 2. Event-based triggers over polling
Usage costs money and attention. Bots do not poll. The only scheduled work is a short daily check-in, and everything else fires on an event: a message, a new document, a handoff. Bots read only the documents a task needs.

### 3. Fixed cadence
- **Early morning:** each project chief sends the chief of staff a short, templated status report with KPIs, what was done, what is blocked, what is waiting on me, and risks. See [`templates/daily-report.md`](templates/daily-report.md).
- **Morning:** the chief of staff turns those reports and my calendar into one short brief. It runs every day, and the weekend version is deliberately lighter.
- **Weekly:** a planning session where the chief of staff brings each chief's wrap-up and I pick the next week's priorities.
- **Time split:** my attention is divided across projects by a fixed percentage, so the brief weights what it surfaces by that split.

### 4. Approval before anything leaves the building
No bot posts, sends, publishes or emails anything without my explicit approval. They draft it and ask. Internal reports to the chief of staff are the only exception.

### 5. Three-tier capture
Where something goes depends on how ready it is:

1. **Ideas** go to an open parking-lot list.
2. **Medium and short-term items** go to a running to-do document.
3. **Actionable items** go to the task manager, ordered by project priority.

The task manager holds only my own actions. What each chief is tracking lives in that chief's own open-loops document, and ideas never go in the task manager.

### 6. Route actionable work to the owner
Unless something needs discussion or strategy first, an actionable item goes straight to the chief that owns it instead of coming back to me.

### 7. Skills only when work repeats
A task becomes a saved skill or template only after it has actually repeated. This keeps the system small and stops speculative automation from piling up.

### 8. Escalation rules
Each chief's instructions end with an explicit escalation section: what goes to the chief of staff (data gaps, blocked access, conflicts, decisions) and what goes to me immediately (compliance flags, anything exposed, anything that needs me to send or post).

## Templates in this repo

| File | Use |
|---|---|
| [`templates/access-boundary.md`](templates/access-boundary.md) | The section-0 boundary block, genericized. |
| [`templates/chief-instructions-skeleton.md`](templates/chief-instructions-skeleton.md) | The section layout for a project chief's instructions. |
| [`templates/daily-report.md`](templates/daily-report.md) | The early-morning report a chief sends to the chief of staff. |

## What this is not

- It is not a framework or a product. It is how I operate, written down so I can improve it and reuse it.
- It does not claim the bots are autonomous. A human approves every outbound action.

## License

All rights reserved. No license is granted to copy, modify or redistribute this material without permission. Viewing is welcome.
