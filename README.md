# Metis

[Metis](skills/metis/SKILL.md) is a software design and code review skill for coding agents. It judges a design by what the next change costs.

It encourages agents to design APIs from the caller's perspective, keep data and behavior separate, and write tests that survive refactoring. During review, it traces problems back to their cause and suggests concrete fixes.

## What Metis does for your codebase

Your upload handler, rate limiter and cleanup job all check `if (plan === "pro")`.

Metis encourages defining the limits once, so each feature reads the value it needs. Adding a Team plan then becomes a one-line change.

```diff
 const limits = {
   free: { uploadMB:  10, requestsPerMinute:  60, keepDays:   7 },
   pro:  { uploadMB: 100, requestsPerMinute: 300, keepDays:  90 },
+  team: { uploadMB: 500, requestsPerMinute: 900, keepDays: 365 },
 }
```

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
