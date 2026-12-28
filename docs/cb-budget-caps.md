# Set up a team with budget caps

> Source: https://atptoken.ai/docs/cb-budget-caps/

Give a team its own spending limit by allocating credits down the organization → workspace → project tree. A project spends from what it was allocated. Once that is used up, it refuses new requests until you allocate more credits to it.

## 1. Create a team organization

On first sign-in (or from the org switcher), create a **team organization**. Unlike a personal organization, it can invite members and assign roles. See [Set up your organization](https://atptoken.ai/docs/console-setup.md).

## 2. Create a workspace and project

In Resources, create a workspace to group related work, then a project inside it. Choose the project's **allowed models**: its keys can call only those. See [Workspaces & projects](https://atptoken.ai/docs/resources.md).

## 3. Allocate the budget (the cap)

Credits flow down the tree: organization → workspace → project. Allocate a fixed amount to the project; it spends from that amount. Because charges settle after each request finishes, the last requests can take it past the allocation. The project is then flagged **In debt** and refuses new requests until you allocate more credits to it. See [How credits work](https://atptoken.ai/docs/credits.md).

## 4. Add people with the right role

Invite teammates and assign Owner, Admin, or Member at the workspace or project level. Members can use only what they have access to; Owners and Admins manage how credits are allocated. See [Team & roles](https://atptoken.ai/docs/team.md).

## 5. Watch the spend

The Credit allocation table on the Usage page lists the Available, Received, and Used credits of each workspace and project, so you can see a project running low before it runs out. See [Tracking spend](https://atptoken.ai/docs/spend.md).

> **Team credits come from allocation, not the wallet**
>
> In a team organization, keys spend from the org's allocated credits, not from an individual's wallet. Top-ups credit your personal account; allocate from there to the org in Resources. See [Top up & wallet](https://atptoken.ai/docs/topup.md).

[AI API spending limits compared](https://atptoken.ai/blog/ai-spending-caps-that-work/) explains why budgets are set by allocating credits.

## Next steps

- [How credits work](https://atptoken.ai/docs/credits.md) — What Available, Received, Allocated, and Used mean.
- [Team & roles](https://atptoken.ai/docs/team.md) — What Owner, Admin, and Member can do.
- [Tracking spend](https://atptoken.ai/docs/spend.md) — See what each workspace and project received and used.
