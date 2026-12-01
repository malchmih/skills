# skills

A personal library of skills for working with coding agents, from shaping an idea to building and reviewing the change.

## Install

Use the [`skills` CLI](https://github.com/vercel-labs/skills) with Node.js 22.20.0 or newer.

```sh
# List available skills without installing
npx skills add malchmih/skills --list

# Install TDD for OpenCode across your projects
npx skills add malchmih/skills -g -a opencode --skill tdd

# Update that skill when you choose
npx skills update -g tdd
```

Replace `tdd` with the skill you want and `opencode` with the name of your [supported agent](https://github.com/vercel-labs/skills/blob/main/docs/agents.md#supported-agents). For a project-local install, omit `-g` from the install command and use `-p` instead of `-g` when updating.

If you already installed a skill with the same name from another source, the new install replaces it in the chosen scope.

## Build something

1. [`grill-me`](skills/grill-me/README.md) — stress-test the idea and settle decisions.
2. [`to-spec`](skills/to-spec/README.md) — turn those decisions into a standalone spec.
3. [`to-tickets`](skills/to-tickets/README.md) — split the spec into independently verifiable tickets.
4. [`implement`](skills/implement/README.md) — build and verify a ticket or other clearly scoped change.

## Other starting points

- [`wayfinder`](skills/wayfinder/README.md) — work through decisions that span several sessions.
- [`architecture-review`](skills/architecture-review/README.md) — find and rank structural improvements in a codebase.
- [`guided-walkthrough`](skills/guided-walkthrough/README.md) — work through a setup, migration, or other procedure that needs your participation.

[Browse all skills](skills/) · [Upstream sources and baselines](docs/upstream.md)
