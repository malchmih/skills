---
name: implement
description: Implement a direct request, spec, or ticket through verification, commit, and code review.
disable-model-invocation: true
---

# Implement

Run when explicitly invoked. Proceed autonomously on clear work, including in unattended runs.

## Establish the work

1. Read the request and its referenced specs or tickets. For a ticket, use the repo's tracker conventions, read its body and relevant comments and links, and name it by title before editing. Clarify ambiguous references and check for open blockers or human-led steps before taking on the work that depends on them.
2. Read the instructions and existing code that apply to the change, including relevant tests, domain terms, and design decisions. Check the current branch and working tree so you can preserve edits already there. Establish the intended behavior, scope, and evidence that will show the work is done.
3. Use a short plan when sequencing helps. Resolve routine choices from repo conventions and state assumptions that matter. If a missing prerequisite or unresolved decision could materially change the scope, acceptance, or a design tradeoff the user owns, ask when interaction is available. If it cannot be resolved, complete any independent work you can verify and report what blocks the rest.

## Implement and verify

1. Before making implementation changes, load `kaizen`. Use it to decide whether to fix defects you find along the way.
2. Before writing or changing code, load `code-readability`. Load `tdd` by default. Use test-first when it provides meaningful feedback and choose a more fitting check when it does not. If the harness cannot load `tdd`, apply that rule directly.
3. If the change touches human-facing docs or changes behavior they describe, load `documentation` and check for affected claims before final verification.
4. Run focused checks as the work progresses. Before wrapping up, cover the acceptance criteria with observable evidence and run the checks required by the repo or justified by the change's impact. Record failures and required checks you could not run.

## Commit and review

1. Read the final diff, including new files, against the agreed scope and check for accidental changes. Verify any independent fixes against `kaizen`. Commit the verified work on the current branch by default, subject to the user's and repo's instructions. Inspect what will go into the commit and include only task changes and qualifying fixes. Preserve unrelated edits, including staged changes. If you cannot separate them confidently, leave the commit pending and explain why.
2. Run `code-review` on every non-empty task diff unless the user or repo explicitly exempts it. Include any qualifying independent fixes in the review. If you committed the changes in step 1, review those commits against the starting revision. Otherwise, review the working-tree diff for the task and qualifying fixes, including relevant untracked files. Give reviewers the agreed requirements, including those from a direct request, and the expected behavior for any independent fixes.

   Invoking `implement` authorizes the parallel review subagents in `code-review`. If the skill cannot be loaded, apply its review process directly: delegate the applicable correctness, standards, and spec checks to fresh parallel subagents, or do the checks yourself if subagents cannot run and disclose that the review was not independent. For code changes, explicitly tell the correctness reviewer in its prompt to load and apply `code-readability`, or load and apply it yourself when doing the check directly.
3. Fix verified findings that are in scope or qualify under `kaizen`. Check the fix diff against those findings and rerun affected checks. If you made a task commit in step 1, record verified review fixes in a separate follow-up commit under the same scoping rules. Report any findings that remain.

## Hand off

Push, open a PR, or change tracker status only when requested or required by the repo workflow. Report what changed, the verification and review outcomes (including any exemption or fallback), commit hashes if created, and any material assumptions or remaining blockers. If only part of the task is done, state what remains and what would unblock it.
