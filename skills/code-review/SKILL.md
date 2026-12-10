---
name: code-review
description: Review changes in a pull request, branch, revision range, or working tree for regressions, repository standards, and spec compliance.
---

# Code review

Review the change and report findings. Edit code only when the user explicitly asks for fixes.

## Set the scope

Honor the user's target and comparison when supplied. Otherwise, use the pull request's base and head for a PR, or the branch's known base and tip for a branch. Compare those changes from the merge base. For local work, inspect staged and unstaged diffs and relevant untracked files. Respect narrower requests such as staged-only review. Ask when different plausible scopes would materially change the review.

Resolve the refs and make sure there is something to review before starting reviewers. Record the comparison, any file filters, and whether local changes are included. Give every reviewer the same refs or diff, with access to in-scope untracked files when applicable.

## Gather requirements and standards

- **Standards:** Find the guidance that applies to the changed paths, including repository and nested instructions, contributing or coding standards, and relevant tooling configuration. Use the repository's rules where they differ from general preferences. Omit routine lint and formatting findings already enforced by tooling.
- **Spec:** Start with requirements and acceptance criteria the user supplied. Look for an originating issue or spec in the PR, commit descriptions, linked tickets, or relevant repository docs. Retrieve referenced sources through the available tracker or files. If sources conflict or intent is unclear, surface the ambiguity rather than invent a requirement. Continue with the other checks if no spec is available, and state what could not be verified.

If the change touches human-facing docs or changes behavior they describe, load `documentation`. Include the affected docs and relevant guidance in the review, even when those docs are outside the diff.

## Run the review

Use the diff to locate changes, then read the callers, tests, and surrounding code needed to check the impact. Account for the in-scope changes across these checks:

- **Correctness:** Look for bugs and regressions introduced by the change. Trace a plausible input, state, or caller that exposes the failure. Check affected documentation claims against the resulting behavior and flag guidance that would mislead a reader. For code changes, whoever performs this check loads and applies `code-readability` in their own session. Flag concerns when you can show a material cost to understanding, testing, or changing the code; distinguish that judgment from a documented rule.
- **Standards:** Check the change against applicable repository rules. Cite the rule and show how the change departs from it.
- **Spec:** Check for missing, partial, or incorrect implementation and behavior outside the agreed scope. Cite the relevant requirement and show how observed behavior differs. For a missing change, point to the interface or code path where the requirement should be satisfied.

Invoking this skill authorizes delegation, subject to the user's and repo's instructions. Run one fresh subagent per applicable check in parallel. Give each the comparison, its check, the relevant sources, and the evidence expected for each finding. For code changes, explicitly tell the correctness reviewer in its prompt to load and apply `code-readability`. Tell each reviewer to perform the check directly, without editing files, invoking this workflow, or spawning other agents. If a subagent cannot run or complete its check, perform that check directly and disclose which checks did not receive independent review.

Verify each candidate against the actual changes and cited sources before reporting it. Use focused tests or checks when they can clarify a claim. Retain findings attributable to the reviewed change; separate unresolved questions and verification gaps from findings.

## Report

Lead with one deduplicated list of verified findings, highest severity first. For each, give the location, the triggering case or conflicting rule or requirement, and the concrete impact. Cite the source when reporting a standards or spec finding. Say plainly when no findings were verified.

Close with the scope reviewed, the checks completed or skipped, and any material verification limits. Report which tests or checks ran when they informed the review.
