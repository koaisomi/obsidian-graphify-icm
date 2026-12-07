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

Early. Piloted on one real site. The cold test (a fresh session answering from the map alone) has **not been run yet**, so treat the benefit as unproven.

The pilot did show one thing: the graph misses CSS, deploy config, page text and static files, and the important findings were there. The skill makes that hand search a required step.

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
