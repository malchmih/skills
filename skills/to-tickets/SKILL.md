---
name: to-tickets
description: Split a settled spec, plan, or conversation into buildable tickets and publish the approved breakdown.
disable-model-invocation: true
---

# To tickets

Run when the user explicitly asks for a ticket breakdown. If one focused session can deliver the whole change, recommend doing it as one piece of work.

## Establish the scope

Read the relevant conversation and any referenced plan or spec in full. For an issue, read its body and comments. Inspect the affected code as needed to check what's already in place and what work genuinely depends on other work. Use the project's glossary terms and respect relevant ADRs. Pause if a missing or conflicting decision could change scope or acceptance. Preserve explicit deferrals and leave routine implementation choices to the implementer.

## Draft the breakdown

- Aim for the fewest tickets that each deliver a coherent, independently verifiable outcome and fit in one fresh session. Prefer vertical slices: each slice covers the layers needed to make one narrow outcome work. Merge steps that are only useful or verifiable together.
- Keep small preparatory changes with their slice. Give prep its own ticket when it can be verified separately and genuinely unblocks later work. For a wide migration that can't land in one change, prefer expand–migrate–contract: introduce the new form alongside the old, migrate in batches that keep verification passing, then remove the old form once all batches are done. If batches can't be verified independently, agree on integration and final verification before publishing.
- Give work that must be done or led by a human its own ticket. State the action or decision the human owns and what evidence shows it is complete. Block downstream work on it only when that work needs its result.
- List only prerequisites that must be complete before a ticket can start. Keep independent work unblocked, and check that the dependencies have no cycles.

Give each ticket a descriptive title, an outcome, and observable acceptance criteria that its work can satisfy once its blockers are done. Check that the criteria distinguish completed work from the starting state. Include the parent's title and link when there is a parent. Add a reference or short excerpt only when it clarifies scope or a contract a fresh session needs.

## Review with the user

Present the proposed tickets as a numbered list with each title, outcome, who can take it (agent or human), and blockers. Ask whether anything should merge or split and whether each dependency genuinely gates its ticket. Revise until the user approves the breakdown for publication. For a draft-only request, stop at the breakdown.

## Publish and verify

1. Follow the repo's tracker instructions or the user's explicit tracker reference. Use `setup-skills` if the destination is unclear. If the source is a spec issue, use it as the parent. Check only that parent's existing children for overlapping work before creating tickets; surface matches and agree how to handle them. For a standalone source, publish without creating a parent.
2. Publish blockers first so relationships can refer to saved tickets. Use native child and blocker links where available; otherwise record the parent and blockers in the ticket body. Attach children without editing or closing the parent issue. For local Markdown, follow the tracker layout and write one file per ticket with links to its blockers.
3. Use the tracker's configured labels or status conventions for agent and human work, falling back to `ready-for-agent` and `ready-for-human`. For a tracker without labels, record who can take the work in the ticket. Set this at publication even for blocked tickets: the marker says who can take the work once all blockers are closed.
4. Verify the saved titles, bodies, ownership markers, and relationships. Return links or paths and report tickets or relationships that could not be saved. If retrying a partial publication, verify the previously saved tickets and complete only the missing work. Stop after publication.
