---
name: pr
description: Draft or revise a pull request body so reviewers can understand the change, its verification, and what merging it affects.
---

# Pull request body

Write a concise body for the requested change. Follow the target repo's PR template and contribution instructions. Inspect the diff against the target base, the existing body when revising, any relevant issue or spec, and available verification results. Use the repo's terms, consulting its glossary when available.

Use this format by default. Repository-required templates take precedence.

```markdown
## Summary

<one sentence explaining why the change matters>

<compact diagram, diff sketch, or tree showing what changes>

## Evidence

- **Before:** <observed result before the change>
- **After:** <observed result after the change>
- **Also passed:** <other relevant checks, if any>

## Merge Danger

**Door:** <one-way or two-way>

<optional: what reverting would leave behind>

**Blast Radius:** <one word>

<optional: affected users, workflows, or systems>
```

## Summary

Pair the sentence with the smallest visual that shows the behavior, decision, or boundary the reviewer needs to understand. Use a sequence diagram for an interaction, a shallow tree for structure or branching, or a diff sketch when the surrounding shape matters.

Link relevant issues and specs using repository conventions. Use the tracker's closing syntax only for work this merge is meant to close. For a PR that implements part of a larger spec, link the spec as context and close only the work items this PR completes and is meant to close.

## Evidence

Show one concrete before-and-after pair when both results are available, followed by any other checks that matter. Use a compact table when several comparisons are worth showing. Choose evidence that fits the change: screenshots for a visual fix, a named regression test for a bug, or relevant validation for a documentation change.

If only the after result is available, report it directly. Report only checks that actually ran as verification, and call out failed, skipped, or unavailable checks when they affect confidence in the change.

## Merge Danger

**Door:** Use two-way when the change can be readily reversed and one-way when reversal is destructive, difficult, or impossible. When it matters, explain what rollback would leave behind: reverting application code, for example, does not restore rows deleted by a migration.

**Blast Radius:** Name the affected area in one word. Add a short note below the field when reviewers need to know who or what can be affected or what must happen before or after merging.
