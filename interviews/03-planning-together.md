# Meeting 3 · Planning together

> **Stage:** Change · **Goal:** turn every request from Meeting 2 into a clear rule, decided with the owner

## What we decided together

| His request | The rule we agreed |
|---|---|
| Owner and worker logins | **Two roles, each on their own phone, sharing live data.** A worker's sale shows up on the owner's phone straight away. |
| Costs the worker never sees | Costs show as `₹ ••••`. The owner taps **ⓘ and enters his PIN** to see one, even in front of a customer. He sets and changes the PIN. |
| Only he sets costs | **Only the owner adds stock and costs.** |
| Know when to reorder | A **low-stock limit per item**, set by him. |
| Udhar with bargains | The **udhar amount can be edited after a bargain**, and every edit is recorded. |
| Customer data for offers | **A customer on every sale**: search, add new, or walk-in. |
| See the business | **Sales and profit by day, month or year**, for any past date. |
| WhatsApp messages | **One tap opens WhatsApp** with the message ready. He presses Send. |
| Price codes | **Optional price codes per item**, grouped in categories. |
| Logins on a new phone | The owner gets a **one-time code by email** on each new device. |
| His real stock | **No sample data in the real shop.** He enters his own stock, or imports it from **Excel**. |
| Easy to use | A **calm, phone-first design**: off-white, one teal accent, big numbers, large buttons. |

## The shape of the app

```mermaid
flowchart TB
    subgraph W["Worker's phone"]
        W1[Find stock by phone model]
        W2[Bill the customer]
        W3[Pre-orders and customers]
    end
    subgraph O["Owner's phone"]
        O1[Sales and profit, live]
        O2[Stock, costs, price codes]
        O3["Costs behind ⓘ + PIN"]
    end
    W2 -- "stock drops, sale lands live" --> O1
    O2 -- "names, codes, qty, rack only" --> W1
```

## Next step
Build **every screen**, both roles, as a click-through he can test on his phone → [Meeting 4](04-click-through-round-1.md)
