# Meeting 5 · Click-through, round 2

> **Stage:** He tests again · **Focus:** pre-orders, reshaped around his real routine

## What he tested
Every round-1 change, then pre-orders in detail: advance, buying from the market, delivering, and settling.

## What changed

| Before | After round 2 |
|---|---|
| Mark bought | **Mark bought asks for the cost price**, so profit is right. |
| A separate **Ready** step | **Removed.** After "bought" he can tell the customer, call, or bargain. |
| Fixed price at delivery | **Delivered has a final-price box**: one last bargain, never below the advance. |
| Pre-orders kept apart | A delivered pre-order **counts as a sale** (Analytics, My Day, the ledger). |
| No way to drop one | **A small × deletes a pre-order**, with **Undo**. |

## A pre-order, start to finish

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Advance: customer pays a small advance
    Advance --> Bought: bought + cost price
    Bought --> Delivered: last bargain, never below the advance
    Delivered --> [*]: counted as a sale
    Bought --> Bought: WhatsApp "ready" · call · bargain
    Advance --> [*]: × delete (with Undo)
```

## Next step
Final check of every feature with the owner → [Meeting 6](06-approved.md)
