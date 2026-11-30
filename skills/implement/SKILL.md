---
name: implement
description: Implement a direct request, spec, or ticket from requirements through verification and a commit.
disable-model-invocation: true
---

# Implement

Run when explicitly invoked. Proceed autonomously on clear work, including in unattended runs.

## Establish the work

1. Read the request and its referenced specs or tickets. For a ticket, use the repo's tracker conventions, read its body and relevant comments and links, and name it by title before editing. Clarify ambiguous references and check for open blockers or human-led steps before taking on the work that depends on them.
2. Read the instructions and existing code that apply to the change, including relevant tests, domain terms, and design decisions. Check the current branch and working tree so you can preserve edits already there. Establish the intended behavior, scope, and evidence that will show the work is done.
3. Use a short plan when sequencing helps. Resolve routine choices from repo conventions and state assumptions that matter. If a missing prerequisite or unresolved decision could materially change the scope, acceptance, or a design tradeoff the user owns, ask when interaction is available. If it cannot be resolved, complete any independent work you can verify and report what blocks the rest.

## Implement and verify

1. Before writing or changing code, load `code-readability`. Load `tdd` by default. Use test-first when it provides meaningful feedback and choose a more fitting check when it does not. If the harness cannot load `tdd`, apply that rule directly.
2. When implementation exposes concrete friction, load `kaizen` to decide whether to address it within the task or flag it for follow-up.
3. If the change touches human-facing docs or changes behavior they describe, load `documentation` and check for affected claims before final verification.
4. Run focused checks as the work progresses. Before wrapping up, cover the acceptance criteria with observable evidence and run the checks required by the repo or justified by the change's impact. Record failures and required checks you could not run.
5. Read the final task diff, including new files, against the agreed scope and check for accidental changes. Run `code-review` on the task changes by default; skip it only when optional and unlikely to add meaningful confidence. If the skill is unavailable, check the change for regressions, repo standards, and spec compliance directly. Fix verified in-scope findings, rerun affected checks, and report findings that remain.

## Commit and hand off

Commit the verified work on the current branch by default, subject to the user's and repo's instructions. Inspect what will go into the commit and include only task changes. Preserve unrelated edits, including staged changes. If you cannot separate them confidently, leave the commit pending and explain why. Push, open a PR, or change tracker status only when requested or required by the repo workflow.

Report what changed, the verification and review outcomes, the commit hash if created, and any material assumptions or remaining blockers. If only part of the task is done, state what remains and what would unblock it.
