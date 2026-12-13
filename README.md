# Metis

[Metis](skills/metis/SKILL.md) is a skill for writing and reviewing code with an agent. It asks the agent to design APIs from the call site and judge a design by what it costs to make the next change.

## Before and after

You rename `x` to `count` in a code editor. The language server returns two edits. The editor has already converted their ranges to integer offsets in the original string.

```text
Input      x + x
Expected   count + count
Actual     councount + x
```

### Before

```ts
type Edit = { start: number; end: number; text: string }

function applyEdits(doc: { text: string }, edits: Edit[]) {
  for (const { start, end, text } of edits) {
    doc.text = doc.text.slice(0, start) + text + doc.text.slice(end)
  }
}
```

The second `x` was at offset 4. After the first edit, offset 4 points to the last letter of `count`.

Applying the edits backwards would fix this case. Now add a preview, make the whole rename undoable in one step, and reject overlapping edits without changing the document.

### After

Start with the call site. The editor can show the proposed text before it writes anything. If the user accepts, the editor commits that same text as one undoable change.

```ts
const before = editor.text
const edits = await renameAt(before, 0, "count")
const after = applyEdits(before, edits)

if (await preview(before, after)) {
  if (editor.text !== before) throw new Error("Document changed during rename")
  editor.replaceDocument(after)
}
```

`applyEdits` builds a new string in one pass over the sorted edits. The cursor always points into the original text. If an edit starts behind it, two edits overlap.

```ts
function applyEdits(source: string, edits: readonly Edit[]): string {
  const parts: string[] = []
  let cursor = 0

  const ordered = edits.toSorted((a, b) => a.start - b.start)
  for (const { start, end, text } of ordered) {
    if (start < cursor || end < start || end > source.length) {
      throw new RangeError("Overlapping or invalid edits")
    }
    parts.push(source.slice(cursor, start), text)
    cursor = end
  }

  parts.push(source.slice(cursor))
  return parts.join("")
}
```

You can test both the rename and the conflict rule without starting an editor or a language server.

```ts
import assert from "node:assert/strict"

const edits = [
  { start: 0, end: 1, text: "count" },
  { start: 4, end: 5, text: "count" },
]

assert.equal(applyEdits("x + x", edits), "count + count")

const conflicting = { start: 0, end: 1, text: "size" }
assert.throws(() => applyEdits("x + x", [...edits, conflicting]), RangeError)
```

## Install and use

```bash
npx skills add https://github.com/gitRasheed/metis-skill --skill metis -g
```

Add `-a codex` or `-a claude-code` to install for one agent. Invoke it with `$metis` or `/metis`.

```text
$metis Review the rename diff. What happens if I keep typing while the preview is open?
```

In a review, Metis traces each finding through the code and gives the location, severity and a concrete fix. Your task and the project’s conventions take precedence.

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
