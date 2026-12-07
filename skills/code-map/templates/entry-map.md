---
type: reference
title: <Project> Code Map
summary: Entry to the code map; open one card before changing that area.
updated: YYYY-MM-DD
---

# <Project> Code Map

Code: `<path to code folder>`. Cards cite source. If a card and the code disagree, the code wins.

| If you change | Open |
|---|---|
| <area> | [Map - <Area>](Map%20-%20<Area>.md) |
| anything else | no card yet: query the graph |

## Query the graph

Run in the code folder. Local, no model.

- `graphify explain <Name>` for direct connections
- `graphify affected <Name>` for what depends on it
- `graphify update .` after code changes

The graph sees imports and calls only. Search CSS, config, page text and static files by hand.
