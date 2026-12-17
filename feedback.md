# Feedback · what the owner said, and what we changed

Every request came from the owner, testing on his own phone. Every one was built before the next meeting.

```mermaid
timeline
    title Six meetings with the owner
    Meeting 1 : Interview at the shop : 3 problems found
    Meeting 2 : First prototype : 2 roles, private costs, price codes
    Meeting 3 : Planning together : every request becomes a rule
    Meeting 4 : Click-through round 1 : repair codes, on-spot, one Bill
    Meeting 5 : Click-through round 2 : pre-orders reshaped
    Meeting 6 : Approved : tested every feature
```

## Meeting 2 · after the first prototype
| He said / asked for | What we built |
|---|---|
| A worker stands at my counter | **Owner and worker logins**, each on their own phone |
| The worker must not see what I paid | Costs as `₹ ••••`, shown to the owner only with **ⓘ + PIN** |
| Items come in qualities | **Price codes** per quality (`OA`, `OB`…) |
| A sale should do the accounts | A bill **lowers stock** and lands in the **ledger** by itself |
| Customers bargain | Price charged is typed on every bill; bargains on udhar and pre-orders |
| Tell me what's running out | **Reorder list** sent on **WhatsApp**, plus a low-stock limit per item |
| Track udhar | **Udhar list**; an entry clears when paid; the amount can change after a bargain |
| Message customers | **"Order ready"** and **offer** messages, one tap each |

## Meeting 4 · click-through round 1
| He said | What changed |
|---|---|
| I don't need a Today page | **Today removed**; Analytics shows any day |
| Sub-types are too much | **Categories only** |
| No chart per worker | **By-worker chart removed** |
| Repairs are half my work | **Repair tab** with codes (`F1`, `B1`…) and his hidden cost; **repairs by code** in Analytics |
| Sometimes I buy a part for one customer | **On-spot items**: name, cost, selling price on the bill |
| One place to bill | **Bill** mixes stock, repair and on-spot in one sale |
| The worker pays small expenses | **Expenses** added from **My Day** |

## Meeting 5 · click-through round 2
| He said | What changed |
|---|---|
| I know the cost when I buy it | **Mark bought** asks for the **cost price** |
| "Ready" is an extra step | **Ready step removed**; tell, call or bargain after "bought" |
| They bargain again at pickup | **Delivered** has a **final price**, never below the advance |
| A pre-order is a sale too | A delivered pre-order **counts as a sale** in Analytics, My Day and the ledger |
| Let me drop a cancelled one | **× deletes** a pre-order, with **Undo** |

## Meeting 6 · approval
He went through every feature himself and **approved the click-through**, with three final calls:
- Below-minimum sales allowed, **flagged red** for the owner.
- A bill can be **undone within 10 minutes** by its worker; after that, by the owner.
- **Excel import** for his stock list.

## What the process proved
- **Removed** what he didn't use (Today, sub-types, per-worker chart): a simpler app.
- **Added** what his counter really does (repairs, on-spot items, one Bill): a truer app.
- **Kept the privacy he asked for** from the first prototype to the approved click-through.
