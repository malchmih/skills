# skills

A personal library of skills for working with coding agents, from shaping an idea to building and reviewing the change.

## Install

Use the [`skills` CLI](https://github.com/vercel-labs/skills).

```sh
# List available skills without installing
npx skills add malchmih/skills --list

# Install TDD for OpenCode across your projects
npx skills add malchmih/skills -g -a opencode --skill tdd

# Update that skill when you choose
npx skills update -g tdd
```

## Build something

1. [`grill-me`](skills/grill-me/README.md) — stress-test the idea and settle decisions.
2. [`to-spec`](skills/to-spec/README.md) — turn those decisions into a standalone spec.
3. [`to-tickets`](skills/to-tickets/README.md) — split the spec into independently verifiable tickets.
4. [`implement`](skills/implement/README.md) — build and verify a ticket or other clearly scoped change.

## Other starting points

- [`show-me`](skills/show-me/README.md) — explain the current topic with a compact visual in chat.
- [`wayfinder`](skills/wayfinder/README.md) — work through decisions that span several sessions.
- [`architecture-review`](skills/architecture-review/README.md) — find and rank structural improvements in a codebase.
- [`guided-walkthrough`](skills/guided-walkthrough/README.md) — work through a setup, migration, or other procedure that needs your participation.

[Browse all skills](skills/) · [What’s different from Matt Pocock’s skills](docs/upstream-differences.md)
