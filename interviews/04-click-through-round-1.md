# Meeting 4 · Click-through, round 1

> **Stage:** He tests · **What we brought:** the full click-through, every owner and worker screen working on his phone

## What he tested
Both roles end to end: finding stock, billing, pre-orders, udhar, customers, analytics and costs behind the PIN.

## What he removed
| Removed | Why |
|---|---|
| The **Today** page | Analytics already shows today. |
| **Sub-types** under categories | Categories alone are enough for his stock. |
| The **per-worker chart** | Not needed in Analytics. |

## What he added
| Added | How it works |
|---|---|
| **Repair codes** | He sets codes like `F1` or `B1` with his own hidden cost. The worker bills a repair by code and charge. Analytics shows **repairs by code**. |
| **On-spot items** | An item bought for one customer, in neither stock nor repairs: the worker types name, cost and selling price. |
| **One Bill for every sale** | One screen with a code box plus **Stock / Repair / On-spot**. One bill can mix all three. |
| **Expenses by the worker** | The worker adds shop expenses from **My Day**. |

## The counter after round 1

```mermaid
flowchart LR
    B[["Bill"]] --> K{"Type a code<br/>or pick"}
    K -- "OA, OB…" --> S[Stock item] --> X[Stock drops]
    K -- "F1, B1…" --> R[Repair]
    K -- "name + cost + price" --> P[On-spot item]
    X --> V[(Sale saved<br/>with customer)]
    R --> V
    P --> V
    V --> A[Owner's Analytics<br/>Stock · Repair · On-spot]
```

**Owner tabs became:** Analytics · Stock · **Repair** · Customers · More

## Next step
Build every change and bring it back for a second round → [Meeting 5](05-click-through-round-2.md)
