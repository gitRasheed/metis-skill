# Metis

[Metis](skills/metis/SKILL.md) is a software design and code review skill for coding agents. It starts at the call site and judges a design by what the next feature costs.

## Can you solve this maze in five moves?

You’re at `S`. Each arrow key sends you sliding across the ice until you hit a wall or reach the exit `E`.

```text
########
#S...#.#
#.#....#
#...#..#
#.#..E.#
########
```

### Before

The only way to find out where a move ends is to play it.

```js
function onKey(direction) {
  const step = offsets[direction]
  while (board[player + step] !== "#") {
    player += step
    if (player === exit) break
  }
  drawPlayer(player)
  if (player === exit) showVictory()
}
```

A solver needs to explore moves the player never makes. Calling `onKey` would move the player, redraw the screen and possibly declare victory.

### After

The player and the solver need the same answer. Given a square and a direction, where do I land?

```js
function slide(position, direction) {
  const step = offsets[direction]
  while (position !== exit && board[position + step] !== "#") {
    position += step
  }
  return position
}
```

Now **replay**, **undo** and **search** all use the same movement rules.

```js
const replay = moves => moves.reduce(slide, start)
const undo = moves => replay(moves.slice(0, -1))
const nextMoves = position => directions.map(dir => [dir, slide(position, dir)])
```

Once the solver returns a path, **the logic for a hint button takes one line**.

```js
const hint = position => solve(position)?.[0]
```

<details>
<summary>See the solver and the shortest route</summary>

Run this with the three JavaScript blocks from **After**. The board is one string, so moving up or down changes the position by one row’s width.

```js
const rows = [
  "########",
  "#S...#.#",
  "#.#....#",
  "#...#..#",
  "#.#..E.#",
  "########",
]
const board = rows.join("")
const start = board.indexOf("S")
const exit = board.indexOf("E")
const width = rows[0].length
const offsets = { left: -1, right: 1, up: -width, down: width }
const directions = Object.keys(offsets)

function solve(from) {
  const queue = [[from, []]]
  const seen = new Set([from])

  for (const [position, path] of queue) {
    if (position === exit) return path

    for (const [dir, next] of nextMoves(position)) {
      if (seen.has(next)) continue
      seen.add(next)
      queue.push([next, [...path, dir]])
    }
  }
  return null
}

const solution = solve(start)
console.log(solution)
console.assert(replay(solution) === exit)
console.assert(slide(undo(solution), solution.at(-1)) === exit)
console.assert(hint(start) === "right")
```

**Right → Down → Left → Down → Right.** Breadth-first search tries shorter paths first.

</details>

**The next feature.** Put rough ice two squares to the right of `S`. It stops you mid-slide. Add that rule to `slide` and the solver finds a three-move route. Replay, undo and hints all work unchanged.

## Install and use

```bash
npx skills add https://github.com/gitRasheed/metis-skill --skill metis -g
```

Add `-a codex` or `-a claude-code` to install for one agent. Invoke it with `$metis` or `/metis`.

```text
$metis Review this diff. If we added rough ice, how many places would need to change?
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
