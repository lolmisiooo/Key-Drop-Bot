# Key Drop Bot

Gives keys away on a schedule, not all in one go.

> **Note on source:** this repo documents the design and architecture. The implementation is closed-source; get in touch if you'd like a walkthrough of specific parts.

## What it does

Built for a community that was handing out redemption keys off a spreadsheet by hand. Keys drop on a timer or on activity, active members can be rewarded directly, and every key that leaves the pool is written to an audit log. Simplest build of the four — but it's the one that gets used the most.

## Features

- Timed drops and message-threshold drops running side by side, both configurable from one dashboard
- An activity leaderboard that decides who counts for `/reward` commands
- Direct admin sends for one-off keys, kept separate from the automatic drop system
- Full audit log of every key given out and who it went to
- Duplicate detection on bulk key imports (`/key add`), so re-pasted keys get skipped rather than double-counted

## Architecture

```mermaid
flowchart TD
    subgraph Drop Triggers
        A1[Timer elapsed] --> C[Select drop]
        A2[Message threshold hit] --> C
    end

    C --> D[Pick key from category pool]
    D --> E[Post claim message]
    E --> F{Member claims}
    F -- yes --> G[DM key to claimant]
    F -- no --> H[Stays open]
    G --> I[(Audit log)]

    J[Activity leaderboard] --> K[/reward command/]
    K --> L[Admin selects top chatters]
    L --> M[Direct DM send]
    M --> I

    N[/key add bulk import/] --> O{Duplicate check}
    O -- duplicate --> P[Skip, no double-count]
    O -- new --> Q[Add to category pool]
    Q --> D
```

## Data model (conceptual)

- **Key category** — type (one-day / one-week / one-month / lifetime), stock count, dmNote text
- **Key record** — value, category, status (available / claimed / manually sent), recipient, timestamp
- **Audit log entry** — every key event, tagged with source (claimed, manual send, activity reward, scheduled, threshold, milestone)

## Stack

`discord.js v14` · `SQLite` · `Scheduled jobs` · `Role-based permissions`
