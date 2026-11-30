---
name: pr
description: Draft or revise a pull request body so reviewers can understand the change, its verification, and what merging it affects.
---

# Pull request body

Write a concise body for the requested change. Follow the target repo's PR template and contribution instructions. Inspect the diff against the target base, the existing body when revising, any relevant issue or spec, and available verification results. Use the repo's terms, consulting its glossary when available.

## Describe the change

Lead with what changes and why. Focus on the behavior, decisions, or boundaries a reviewer needs to understand. Use short prose or bullets by default. When a visual makes the change clearer, put the smallest useful sketch beside the text it supports: a sequence diagram for an interaction, a shallow tree for a change in ownership, or a diff sketch for a change in control flow.

Link relevant issues and specs using repository conventions. Use the tracker's closing syntax only for work this merge is meant to close. For a PR that implements part of a larger spec, link the spec as context and close only the work items this PR completes and is meant to close.

## Show verification

Report the checks that ran and their results. Choose evidence that demonstrates the change: paired screenshots for a visible fix, a named regression test and its result for a bug, or the relevant validation for a documentation change. Include before-and-after evidence when the comparison helps and both results are available. Call out failed, skipped, or unavailable checks when they affect confidence in the change. Every claim about verification should be traceable to an observed result.

## Explain merge impact when relevant

State who or what can be affected, what must happen before or after merging, and what rollback would leave behind, where applicable. Name concrete consequences: for example, reverting application code does not restore rows deleted by a migration.
