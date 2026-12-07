---
name: code-map
description: Code map in Obsidian, routed ICM-style and checked against a Graphify graph. Use to map a codebase for later agent sessions, to answer "what does changing X hit?", or to refresh a map card after code changes.
---

# Code map

Three layers, one job each:

| Layer | Holds | Source |
|---|---|---|
| Obsidian cards | the why, and what a change hits | written by you, cites source |
| ICM entry file | which card to open | one small routing table |
| Graphify graph | who imports and calls whom | `graphify update .`, local, no model |

Code beats card: when they disagree, fix the card.

Pick the branch: no map yet → **Build**. Map exists and you are about to change code → **Use**. Code changed → **Refresh**.

Needs the `graphify` command (`uv tool install graphifyy`). With no graph, trace imports by search and say so in the card.

## Build

1. **Graph.** In the code folder run `graphify update .`. Add `graphify-out/` to `.git/info/exclude`. Done when `graphify-out/graph.json` exists.
2. **Pick areas.** Ask the owner which two areas they change most. Map those two only.
3. **Write one card per area** from [templates/map-card.md](templates/map-card.md). Start with `graphify explain <Name>` and `graphify affected <Name>`.
4. **Search past the graph.** The graph sees imports and calls. Search by hand for the area's names, hosts and strings, and for the words it promises (times, hours, time zone, prices, limits), in CSS, deploy and header config, page text, static files, tests and privacy or terms pages. Done when each of those six is listed in the card as a hit or as checked and clear.
5. **Write the entry** from [templates/entry-map.md](templates/entry-map.md). It routes and holds no content.
6. **Cold test** (below).

Every claim and every hit in a card carries a `path:line` you opened: a reader can only open what is cited, so "the terms page" alone is a miss. The card names the commit it was checked at.

## Use

Read the entry file, open the one matching card, then open the cited lines before editing. No card for the area: query the graph, search by hand, and offer to add a card.

## Refresh

`git diff --stat <card commit>..HEAD`. For each changed file a card cites: reopen the lines, correct the card, set the new commit. Rerun `graphify update .`.

## Cold test

A map is proven by a reader who did not write it. In a fresh session or subagent with no memory of the build, ask: "what does changing <area> hit?" Score the answer against the card and the code.

The map passes when:

- every hit is found: one miss fails;
- nothing is invented: one made-up hit fails;
- the reader opened only the entry file, one card and the files that card cites.

On a fail, fix the card and retest in a new session.
