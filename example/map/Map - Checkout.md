---
type: reference
title: Map - Checkout
summary: What checkout is and what a change hits.
updated: 2026-12-07
---

# Map - Checkout

Made-up example; the paths and commit do not exist. Verified at commit `abc1234`.

An order is a request sent to a form service, not a charge: no payment happens on this page.

## Shape

- `src/components/Checkout.tsx:20`: the form
- `src/lib/order.ts:44`: `submitOrder` posts to the form service

## If you change this

**Hits**

- Form service host: also `connect-src` in `vercel.json:12`
- Fields collected: also the text in `src/pages/Privacy.tsx:31`
- Class names `checkout__*`: also `src/styles/checkout.css`

**Does not hit**

- `src/components/Wishlist.tsx`: shares the button, not the sending

## Searched past the graph

CSS: hit. Config: hit. Privacy page: hit. Page text, static files: clear. Tests: none send an order.

## Gaps

- No test sends an order.
