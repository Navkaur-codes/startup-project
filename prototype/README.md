# Prototype · the approved click-through

Every owner and worker screen of ShelfLekha, as the owner tested and approved it. Runs in the browser with **sample data**.

**Live:** [demo-client-tan-mu.vercel.app](https://demo-client-tan-mu.vercel.app) · **Repo:** [github.com/Navkaur-codes/demo-client](https://github.com/Navkaur-codes/demo-client)

## Run it
```bash
cd prototype
npm install
npm run dev        # http://localhost:5175
```
On a phone (same Wi-Fi): open the **Network** address Vite prints.

## Try it
| Role | How |
|---|---|
| Worker | **Log in as Worker**, or any name and password |
| Owner | **Log in as Owner**, then tap the demo email box to fill the code and **Verify** |
| Cost PIN | `1234` (the ⓘ next to `₹ ••••`) |
| Switch role | ⇆ in the header (demo only) |

## A 2-minute walk-through
1. **Worker → Stock:** search `Note 13`. Everything that fits, with rack and box.
2. **Worker → Bill:** type `OA`, then `F1`; add the price, pick a customer, **Save**.
3. **Owner → Analytics:** sales and profit split by Stock / Repair / On-spot / Pre-order.
4. **Owner → Repair:** tap **ⓘ**, enter the PIN, see a cost for a few seconds.
5. **Worker → Orders:** mark a pre-order **bought**, then **delivered** with a final bargain.

## Code map
```
src/
├── App.tsx            tabs for each role
├── store.tsx          sample-data store (this browser only)
├── sample.ts          sample shop: models, items, repairs, customers, sales
├── types.ts           shared types
├── ui.tsx             shared UI: rows, sheets, buttons, toasts with Undo
├── components/        cost PIN, pre-orders, udhar, reorder, messages, sales…
└── screens/
    ├── Login.tsx
    ├── worker/        Stock · Bill · Orders · Customers · My Day
    └── owner/         Analytics · Stock · Repair · Customers · More
```

Built with React, TypeScript, Vite and Tailwind.
