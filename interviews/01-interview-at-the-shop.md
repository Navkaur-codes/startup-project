# Meeting 1 · Interview at the shop

> **Stage:** Listen · **Where:** at the owner's counter · **Who:** the owner of a mobile repair and accessories shop

## Why this meeting
To see how the shop really runs before building anything: how he sells, how he buys, and how he keeps accounts.

## The shop
- Sells screen glass, covers, cables, chargers, earbuds and speakers, and repairs phones.
- One owner and one counter worker.

## What we saw: three problems

| # | Problem | What happens today |
|---|---|---|
| 1 | **Checking stock** | A customer asks for a glass or cover for their phone model. The owner digs through the whole shop to find out if he has it. |
| 2 | **Accounts in a diary** | Every sale, cost and profit is written by hand. There is no daily or monthly picture, and no way to see what sells most. |
| 3 | **Pre-orders on paper** | When an item isn't there, he takes a small advance, buys it from the market later, and tracks the balance on paper. |

```mermaid
flowchart LR
    C([Customer asks for an item]) --> S{Is it in the shop?}
    S -- "search the whole shop" --> Y[Sell it] --> D[Write it in the diary]
    S -- "not found" --> A[Take an advance on paper] --> M[Buy it from the market] --> H[Hand it over, settle the balance] --> D
```

## What we took away
- The problems are real and daily. We heard all three first-hand at his counter.
- Whatever we build must work **on his phone**, at the counter, while a customer waits.
- It must be **free to run** for a small shop.

## Next step
Build a first working prototype on his phone for these three problems → [Meeting 2](02-first-prototype.md)
