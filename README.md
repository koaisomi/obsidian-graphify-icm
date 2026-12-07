# Obsidian + Graphify + ICM

A small framework that lets a coding agent answer **"what does changing this hit?"** without reading the whole repo.

| Layer | Tool | Job |
|---|---|---|
| Why | [Obsidian](https://obsidian.md) (or any markdown folder) | cards that explain an area and what a change hits |
| Route | [ICM](https://github.com/RinDig/icm-architect) | one small entry file that says which card to open |
| Map | [Graphify](https://github.com/Graphify-Labs/graphify) | a local graph of imports and calls, no model needed |

```mermaid
flowchart LR
  Q[Change request] --> E[Entry file] --> C[One map card] --> S[Cited source lines]
  G[Graphify graph] -.checks.-> C
  H[Hand search: CSS, config, text] -.fills gaps.-> C
```

## Status

Early. Piloted on one real site. The cold test (a fresh agent answering from the map alone) was run **three times on 2026-12-07: two fails, then a pass** under the strict rule. That is one question on one site, with the card improved after each fail, so treat the benefit as unproven.

| Run | Result | Missed |
|---|---|---|
| 1 | fail | a page the card named without giving its file path |
| 2 | fail | page text repeating a promise and time zone, which the card never listed |
| 3 | pass | nothing found missing; the reader still spotted places where the card was too narrow, by reading the files it cited |

The readers were not fully cold: project instruction files loaded automatically.

What this suggests:

- Give a file path for every hit. A reader limited to cited files cannot open "the terms page".
- Search for the words a feature promises (times, hours, time zone), not only its names. The graph misses page text, CSS and deploy config.
- Refresh the card before testing. Cited line numbers drifted within a day.

## Install

Graphify:

```
uv tool install graphifyy
```

The skill, for Claude Code:

```
npx skills add koaisomi/obsidian-graphify-icm@code-map -g -a claude-code
```

Or copy `skills/code-map` into `~/.claude/skills/`.

Then ask your agent: *"use code-map to map the checkout area of this repo"*.

## What is here

- [`skills/code-map`](skills/code-map/SKILL.md): the skill and its two templates
- [`example/map`](example/map): a filled map for a made-up shop

## Credits

- **ICM** (Interpretable Context Methodology) by Van Clief and McDermott, [arXiv:2603.16021](https://arxiv.org/abs/2603.16021); skill form in [RinDig/icm-architect](https://github.com/RinDig/icm-architect), MIT.
- **Graphify** by [Graphify Labs](https://github.com/Graphify-Labs/graphify), Apache-2.0.
- **Obsidian** is a product of Obsidian.md.

This repo copies none of their code and is not affiliated with them.

Built by [Jolly Luna](https://www.linkedin.com/in/jollyluna-automation/). MIT license.
