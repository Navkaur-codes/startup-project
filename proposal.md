# Proposal · ShelfLekha

> One shop, two phones, live data. The worker runs the counter; the owner sees the business and keeps costs to himself.

## The problem
A mobile repair and accessories shop runs on memory and a diary:
1. **Stock:** to check if a glass or cover fits a customer's phone, the owner searches the whole shop.
2. **Accounts:** sales, costs and profit are handwritten. No daily or monthly view, no idea what sells.
3. **Pre-orders:** advances and balances are tracked on paper.

## What we built
The click-through the owner tested and approved in [Meeting 6](interviews/06-approved.md).

```mermaid
flowchart TB
    subgraph W["Worker · Stock · Bill · Orders · Customers · My Day"]
        WS[Find stock by phone model]
        WB[Bill: stock, repair, on-spot]
        WO[Pre-orders, udhar, reorder list]
        WE[Add expenses]
    end
    subgraph O["Owner · Analytics · Stock · Repair · Customers · More"]
        OA[Sales and profit, live]
        OS[Stock, costs, price codes]
        OR[Repair codes]
        OM[Ledger, workers, PIN, activity log, devices]
    end
    WB -- "stock drops · sale lands" --> OA
    WE --> OM
    OS -- "no costs reach the worker" --> WS
```

### The three features that matter most

| Feature | How it works | What it saves |
|---|---|---|
| **Find by phone model** | Type "Note 13" and see every glass, cover and part that fits, with qty, rack and box. | No searching while the customer waits |
| **One Bill, live ledger** | Type a code (`OA` stock, `F1` repair) or pick stock, repair or on-spot; add the price charged and the customer. Stock drops and the owner's Analytics updates live: **Stock / Repair / On-spot / Pre-order**, by day, month or year. | No diary, no adding up at night |
| **Pre-order card** | Advance → bought (with cost) → delivered (one last bargain, never below the advance) → counted as a sale. A WhatsApp "ready" message is one tap away. | No lost advances |

### Also in the app
- **Udhar** list with payments and bargains; every edit recorded.
- **Reorder list** sent to the supplier on WhatsApp.
- **Customers** with purchase history, and offer messages.
- **Excel import** for the owner's stock list; **CSV export** of sales.
- **Low-stock alerts** at a limit he sets per item; **dark mode**; a **Hide amounts** eye for the owner.

## Privacy by design
| Rule | In the app |
|---|---|
| The worker never sees cost or profit | Costs show as `₹ ••••`; worker screens carry no cost at all |
| The owner sees a cost only on purpose | **ⓘ + PIN**; 5 wrong tries lock it; every reveal is logged |
| A new phone needs proof | The owner enters a **one-time code sent to his email** |
| Lost phone | **Devices** page: log out one or all; disable a worker |
| Nothing hidden | **Activity log**: logins, cost reveals, wrong PINs, udhar edits |

## Why it fits this shop
- **Phone-first:** large buttons, numeric keypad for ₹ and qty, bottom tabs, works in any phone browser.
- **His words, his routine:** price codes, repair codes, udhar and bargains are exactly how he already works.
- **Free to run** for a small shop; WhatsApp messages go through the owner's own WhatsApp.
- **Built with him:** every screen was tested by the owner and changed until he approved it ([feedback.md](feedback.md)).
