# Metis

[Metis](skills/metis/SKILL.md) is a skill for coding agents. It covers API design, state, control flow, testing and code review.

## How did two people get seat 12A?

**Before**

```python
if seats.is_free("12A"):
    seats.book("12A", passenger)
    send_confirmation(passenger, "12A")
```

Alice and Ben both pass `is_free` before either call to `book` runs. The last write wins, but both passengers get confirmation emails.

**After**

```python
booking = seats.try_book("12A", passenger)
if booking is not None:
    send_confirmation(booking)
```

The caller now needs a booking to send a confirmation. With one row per seat, `try_book` can check availability and claim the seat in a single write.

```sql
UPDATE seats
SET passenger = :passenger
WHERE seat = :seat AND passenger IS NULL
RETURNING seat, passenger;
```

If Alice gets there first, the database returns her booking. Ben’s update returns no row. Only Alice gets a confirmation.

## Install and use

```bash
npx skills add https://github.com/gitRasheed/metis-skill --skill metis -g
```

Add `-a codex` or `-a claude-code` to install for one agent. Invoke it with `$metis` or `/metis`.

```text
$metis Review the booking flow. What happens if two people pick the same seat?
```

Metis follows the project’s conventions and stays within the scope of your change. In a review, it points to the relevant lines, explains what can go wrong and suggests a fix.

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
