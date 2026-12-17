# ShelfLekha

**Stock and accounts for a mobile repair shop, built meeting by meeting with its owner.**

*Shelf* for the stock, *lekha* for the accounts.

| | |
|---|---|
| **What it is** | A phone-first web app with two logins, **Owner** and **Worker**, on their own phones, sharing live data. The worker finds stock by phone model and bills customers; the owner sees sales and profit live, and keeps costs private. |
| **Who it's for** | A small mobile repair and accessories shop: the owner and his counter worker. |
| **The problem** | Stock is checked by searching the whole shop, accounts live in a handwritten diary, and pre-orders are tracked on paper. |
| **Live demo** | [demo-client-tan-mu.vercel.app](https://demo-client-tan-mu.vercel.app) |
| **Code** | [github.com/Navkaur-codes/demo-client](https://github.com/Navkaur-codes/demo-client) (also in [`prototype/`](prototype/)) |

## How it was built: one loop, six meetings

```mermaid
flowchart LR
    L["1 · Listen<br/>at his counter"] --> B["2 · Build<br/>a working screen"]
    B --> T["3 · He tests<br/>on his own phone"]
    T --> C["4 · Change<br/>every request built"]
    C --> L
```

| # | Meeting | What came out of it |
|---|---|---|
| 1 | [Interview at the shop](interviews/01-interview-at-the-shop.md) | Three real problems: stock, diary, pre-orders |
| 2 | [First prototype](interviews/02-first-prototype.md) | His requests: two roles, price codes, private costs, WhatsApp |
| 3 | [Planning together](interviews/03-planning-together.md) | Every request turned into a clear rule |
| 4 | [Click-through, round 1](interviews/04-click-through-round-1.md) | Repair codes, on-spot items, one Bill for every sale |
| 5 | [Click-through, round 2](interviews/05-click-through-round-2.md) | Pre-orders reshaped around his routine |
| 6 | [Approved](interviews/06-approved.md) | He tested every feature and approved it |

## This folder

```
startup-project/
├── README.md        what it is, who it's for (this file)
├── ideas.md         1 · the first ideas
├── interview-plan.md
├── interviews/      2 · one file per meeting with the owner
├── proposal.md      2 · what we built
├── prototype/       3 · the click-through code
├── feedback.md      4 · what the owner said, and what changed
└── demo.md          5 · demo video
```

Started from idea 2 in [ideas.md](ideas.md): a tracker for phone repair shops.
