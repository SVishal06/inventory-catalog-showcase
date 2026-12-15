# B2B Ordering & Inventory Platform

A catalog, ordering and stock platform I built solo for my family's electrical-goods distribution business (Super Traders & VL Traders, Tirunelveli). Retail shop owners browse the catalog and place orders from a mobile app. The business manages products, stock and orders from an admin panel.

**Live catalog:** [inventory-catalog-gray.vercel.app](https://inventory-catalog-gray.vercel.app)

> The source code is in a private repository because the system runs a real business. This repo documents the product, the architecture and the decisions behind it. I'm happy to walk through the code in an interview.

![Catalog home](catalog-home.png)

## The problem

A wholesale distributor carries hundreds of products across 11 brands and supplies many retail shops. The goal was one system where:

- shop owners can see everything the business carries and order it themselves,
- the business can see incoming orders and update their status in one place,
- stock is counted regularly, so the business knows what to reorder before it runs out.

## What it does

**Public catalog (web)**
- 600+ products across 11 brands, grouped by the two trading firms
- A page for each brand with search and category filters
- Light and dark themes

![Brand page with search and category filters](brand-page.png)

**Shop app (mobile)**
- Shop owners sign up, and the business approves them before they can order
- Browse the catalogue, add items to a cart, add a note and place an order
- Track each order through 5 steps: Placed → Confirmed → Packed → Dispatched → Delivered (or Cancelled)
- Prices are confirmed by the business when it confirms the order, because wholesale pricing varies

![Shop app: cart and order tracking](shop-app.png)

**Stock panel (admin)**
- Dashboard: new orders, orders in progress, shops waiting for approval, orders this month
- Stock overview: active products, items that need reordering, out-of-stock items, items not yet counted
- Move each order through New → Confirmed → Packed → Dispatched → Delivered, or cancel it, and the shop app updates to match
- Manage shops and products, and upload stock counts
- Every stock change is logged (old count, new count, source, who, when) to build the sales history the forecasting model learns from

<!-- Dashboard screenshot goes here once real stock data is flowing -->

## Architecture

```mermaid
flowchart LR
    A[Shop app<br/>mobile] -->|orders, sign-up| API
    B[Public catalog<br/>Next.js] --> API
    C[Stock panel<br/>admin] -->|products, stock uploads,<br/>order status| API
    API[Next.js API routes<br/>TypeScript] --> ORM[Prisma ORM]
    ORM --> DB[(PostgreSQL<br/>Neon)]
```

**Stack:** Next.js · TypeScript · PostgreSQL (Neon) · Prisma · Tailwind CSS · Vercel · Flutter (shop app)

## In progress: the AI layer

The next step is a **demand-forecasting and restock advisor** that learns from the business's own data. The stock history it needs is already being recorded.

```mermaid
flowchart LR
    U[Daily end-of-day<br/>stock upload] --> S[Stock change<br/>history]
    I[Supplier invoices<br/>stock received] --> S
    O[Shop app orders] --> F
    S --> F[Forecasting model]
    F --> R[Restock advisor<br/>on the dashboard]
```

- **Input:** daily stock counts, stock received (from supplier invoices) and orders from the shop app. Sales are worked out as previous count + received − new count.
- **Output:** what sells on which days of the week, the top sellers, and what to reorder before it runs out.
- **Why not AI order capture?** I considered letting shop owners send a handwritten list for the model to read. I dropped it because every shop names products its own way ("20W" could be a bulb or a tube light), so the model would be guessing at things a human has to check anyway. Forecasting from the business's own stock data is a problem with a clear right answer to measure against.

Results (accuracy, latency and cost) will be added here once the model is running on real data.

## Status

- [x] Public catalog live
- [x] Shop app: sign-up, cart, ordering, order tracking
- [x] Stock panel: dashboard, orders, shops, products, stock upload
- [x] Stock history: every stock change logged for forecasting
- [ ] Hand over to the business, once the full product list is added
- [ ] Production hardening: shared-storage login rate limits, release signing for the app
- [ ] Forecasting and restock advisor

---

Built by **S Vishal** · [GitHub](https://github.com/SVishal06) · [LinkedIn](https://linkedin.com/in/vishal-s-272b86330) · [Portfolio](https://svishal06.github.io)
