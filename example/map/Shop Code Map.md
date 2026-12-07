---
type: reference
title: Shop Code Map
summary: Entry to the code map; open one card before changing that area.
updated: 2026-12-07
---

# Shop Code Map

A made-up web shop, to show the shape. Code: `code/shop`. If a card and the code disagree, the code wins.

| If you change | Open |
|---|---|
| checkout form or order sending | [Map - Checkout](Map%20-%20Checkout.md) |
| anything else | no card yet: query the graph |

## Query the graph

- `graphify explain <Name>` for direct connections
- `graphify affected <Name>` for what depends on it
- `graphify update .` after code changes

The graph sees imports and calls only. Search CSS, config, page text and static files by hand.
