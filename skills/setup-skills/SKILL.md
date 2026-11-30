---
name: setup-skills
description: Configure a repository's issue tracker for skills, or record domain documentation paths that differ from the repo's discoverable conventions.
---

# Set up skills

Establish where repository workflows track work, and save choices that later sessions need. Use this skill when the user asks to configure a repo or when a tracker-based workflow cannot establish its target.

## Establish the tracker

Tracker-based workflows establish the target before using it. Follow the repo's saved instructions, including any pointer to `docs/agents/issue-tracker.md`. An explicit issue or tracker reference can establish the target for the current task without changing the repo's default. When neither establishes the target, inspect the repo, propose a destination, confirm it with the user, and save it before resuming the workflow.

1. Read the repo's agent instructions and any existing workflow docs. Check the git remotes and look for a local tracker already in use. Treat remotes as clues: for example, a fork's code remote and its issue tracker can point at different repositories.
2. Present the target, the tool or path that will be used, and any uncertainty. For GitHub, read [GitHub Issues](github.md); for local Markdown, read [Local Markdown](local-markdown.md). For a custom tracker, record the exact project or workspace, how to reach it, and the operations the repo's workflows need. Ask only for information you cannot verify or choices the repo has not settled.
3. Verify the confirmed target without making changes to it. For a remote tracker, use the configured tool to read the project or a known issue. For local Markdown, confirm the root and follow any existing layout. If verification fails, report what is missing and resolve it before treating setup as complete. Leave git remotes, tracker objects, and labels to the workflows that manage them.

## Record domain documentation exceptions

When domain documentation is in scope, inspect the existing glossary, glossary map, and ADR locations. Record only confirmed paths or context mappings that another session would not reliably discover. Use the `domain-modeling` and `adr` workflows when the user wants to create, migrate, or revise those documents.

## Preview and save

Preview the settings and pointers with the user before writing. Record tracker settings in `docs/agents/issue-tracker.md` and domain documentation exceptions in `docs/agents/domain.md`. Update an existing authoritative doc in place if the repo already uses a different path for the same settings. Keep repo-specific conventions and preserve unrelated edits.

In the agent instructions the repo's harness reads, add or update short pointers with a clear trigger. Follow the repo's canonical instruction file; use `AGENTS.md` when there is no established file. Add only pointers for settings that exist, for example:

- Before using the issue tracker, read [`docs/agents/issue-tracker.md`](docs/agents/issue-tracker.md).
- Before locating glossaries or ADRs, read [`docs/agents/domain.md`](docs/agents/domain.md) for repo-specific paths.

Check that each pointer resolves and that any tracker settings being saved name a verified target. Report what was saved and where. If setup was needed for an active workflow, resume it using those settings.
