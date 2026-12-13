# Metis

[Metis](skills/metis/SKILL.md) is a software design and code review skill for coding agents. It judges a design by what the next change costs.

It encourages agents to design APIs from the caller's perspective, keep data and behavior separate, and write tests that survive refactoring. During review, it traces problems back to their cause and suggests concrete fixes.

## What Metis does for your codebase

You ask your agent to disable **Switch to Free** when a team exceeds the plan’s limits. It writes this.

```ts
async function canSwitch(teamId: string, plan: Plan) {
  const usage = await loadUsage(teamId)
  return usage.members <= plan.seats && usage.projects <= plan.projects
}
```

If the button is the whole feature, I’d ship that.

Now the pricing page needs to tell a team with **5 members and 7 projects** what it would take to switch to each plan.

| Plan | Seats | Projects | What you need to do |
| --- | ---: | ---: | --- |
| Free | 3 | 3 | Remove 2 members and archive 4 projects |
| Pro | 5 | 6 | Archive 1 project |
| Team | 10 | 20 | Ready to switch |

Calling `canSwitch` for each row loads the same usage data three times. Each call then throws away the numbers the page needs.

Metis starts with the call site. Load usage once, then ask what the team needs to change for each plan.

```ts
const usage = await loadUsage(teamId)
const options = plans.map(plan => ({
  name: plan.name,
  steps: stepsToSwitch(usage, plan),
}))
```

That leaves a function you can test against every row in the table without a database.

```ts
type Usage = { members: number; projects: number }
type Plan = { name: string; seats: number; projects: number }
type Step = { action: "removeMembers" | "archiveProjects"; count: number }

function stepsToSwitch(usage: Usage, plan: Plan) {
  const steps: Step[] = []
  const extraMembers = usage.members - plan.seats
  const extraProjects = usage.projects - plan.projects

  if (extraMembers > 0) steps.push({ action: "removeMembers", count: extraMembers })
  if (extraProjects > 0) steps.push({ action: "archiveProjects", count: extraProjects })
  return steps
}
```

**The button is the right place to turn the answer into a boolean.** It checks `steps.length === 0`. The rest of the page still has the reasons.

## Install

```bash
npx skills add https://github.com/gitRasheed/metis-skill --skill metis -g
```

<details>
<summary>Sources</summary>

- [SICP](https://sicp.sourceacademy.org/) on designing from the call site
- Casey Muratori on [object hierarchies](https://www.computerenhance.com/p/the-big-oops-anatomy-of-a-thirty) and [performance in software design](https://www.youtube.com/watch?v=hpj6r6CjJf8)
- Cloudflare on [reducing memory use in the 1.1.1.1 DNS cache](https://blog.cloudflare.com/dns-cache-memory-optimization-1111/)
- Scott Wlaschin, [*Domain Modeling Made Functional*](https://pragprog.com/titles/swdddf/domain-modeling-made-functional/)
- Alexis King, [*Parse, Don’t Validate*](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/)
- [TigerStyle](https://github.com/tigerbeetle/tigerbeetle/blob/main/docs/TIGER_STYLE.md) on assertions and invariants
- John Ousterhout, [*A Philosophy of Software Design*](https://web.stanford.edu/~ouster/cgi-bin/book.php)
- Eric Normand, [*Grokking Simplicity*](https://grokkingsimplicity.com/)
- [ThePrimeagen](https://youtu.be/FknTw9bJsXM?t=2500) on keeping logic out of tests

</details>
