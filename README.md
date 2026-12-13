# Metis

[Metis](skills/metis/SKILL.md) is a software design and code review skill for coding agents. It judges a design by what the next change costs.

## Why does the volume slider freeze when I pause the game?

**Before.** Every new menu control needs an exception in the game loop. Someone forgot the slider.

```js
function tick(dt) {
  for (const item of scene) {
    if (paused && !(item instanceof Button) && !(item instanceof Cursor)) {
      continue
    }
    item.update(dt)
  }
}
```

**After.** Keep the menu and the game world in separate lists. Pause the world.

```js
function tick(dt) {
  for (const control of menu) control.update(dt)
  if (paused) return
  for (const actor of world) actor.update(dt)
}
```

Add a slider, a dropdown or an animated background to the menu. The game loop stays exactly the same.

## Install and use

```bash
npx skills add https://github.com/gitRasheed/metis-skill --skill metis -g
```

Add `-a codex` or `-a claude-code` to install for one agent. Invoke it with `$metis` or `/metis`.

```text
$metis Review this diff. What would I have to change to add another menu control?
```

Metis covers API design, data and state, control flow, tests, performance and code review. Your task and the project’s conventions take precedence.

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
