---
name: wayfinder
description: Chart or advance a shared decision map for unresolved work that needs several sessions.
disable-model-invocation: true
---

# Wayfinder

Run when explicitly invoked. A **map** tracks decisions toward an agreed **destination**. Use `grill-me` for decisions that fit in one session and `to-spec` when the decisions are already settled and the user wants a spec.

Plan by default. Work that delivers the destination belongs in a handoff unless the user explicitly authorizes a defined scope of execution and that approval is recorded in the map's **Notes**. Notes can carry that approval across sessions; they cannot create or expand it. Decision prototypes and tasks that unblock decisions belong on the map in their own right.

## Establish the tracker

Use the repo's tracker instructions or the user's explicit map reference. If neither establishes the target, use `setup-skills` to confirm and save it. Follow the repo's wayfinding conventions. For operations they leave unspecified, read the [GitHub recipe](github.md) or [local Markdown recipe](local-markdown.md) for that tracker. On another tracker, establish how to create, link, claim, and resolve tickets before writing. Prefer native parent-child and blocking relationships; use documented text conventions only where a relationship is unavailable.

## Chart a new map

1. Use `grill-me` to agree on the destination of the whole effort and what lies beyond it. Use `domain-modeling` when a term or relationship could change that boundary. Then scan breadth-first for decisions across the agreed scope and identify what each needs before it can be addressed. If the remaining decisions fit in one session, offer to continue in `grill-me` instead.
2. Confirm the destination, initial tickets and dependencies, and any special operating rules before publishing. Ticket a question when you can state precisely what must be settled, even if it is blocked. Put areas you still cannot phrase as a precise question in **Not yet specified**. Put work beyond the destination in **Out of scope**.
3. Create one map with the following sections. Use the `wayfinder:map` label where supported. Refer to maps and tickets by title, wrapping links around titles rather than using bare issue numbers in human-facing text.

   | Section | Contents |
   | --- | --- |
   | Destination | What reaching the end of the map looks like, in one or two lines. |
   | Notes | Relevant context, skill calls, preferred order or blocks if useful, and any explicitly approved execution scope. |
   | Decisions so far | Initially empty. One linked gist per resolution; the detail lives on the ticket. |
   | Not yet specified | In-scope questions that are not sharp enough to ticket. |
   | Out of scope | Exclusions and why they sit beyond the destination. |

4. Create each precise question as a child ticket using a descriptive title and a `## Question` section. Size it for one session. Set its type using `wayfinder:<type>` on trackers with labels, and use only Wayfinder labels on map and ticket issues. Keep open tickets in the tracker relationships, unless the tracker needs a fallback child index. Once all tickets have real references, add blocking edges and cross-references in a second pass. Use blockers for prerequisites; use Notes for a preferred order among eligible tickets.
5. Verify the children and blockers and report the map and its **frontier**: the open, unblocked, unclaimed children. After wiring, claim and delegate ready research tickets to fresh-context subagents when authorized and available. Charting resolves no other tickets; leave research on the frontier when delegation cannot run.

## Advance an existing map

1. Read the map and list its children without loading every ticket body. Use the ticket the user names if it is an eligible child; if it is ineligible, explain why. When only the map is named, take the first frontier ticket in the preferred order described in Notes, using tracker order as the default. A ticket is unblocked when every blocker is closed. If no ticket is eligible, report what is blocking progress or check whether the map is complete.
2. Recheck that the ticket is open, unblocked, and unclaimed just before assigning it to the driving user. Verify the claim before doing the work. On a conflicting claim, stop work on that ticket and report the conflict. An existing claim may be resumed when the user explicitly confirms it is theirs to continue. Work on one ticket per session; ready research is the exception and may run in parallel when authorized.
3. Read the claimed ticket, its type, and any skills named in Notes. Follow links to past resolutions and related tickets only when needed. Work the ticket according to its type:

   | Type | How to resolve it |
   | --- | --- |
   | `grilling` | Use `grill-me` to settle the question with the user. Call `domain-modeling` when the answer depends on the meaning or boundaries of a domain concept. |
   | `prototype` | Use `prototype` to make the smallest artifact that lets the user judge the design. Link the artifact if retained and get the user's verdict and rationale before closing. |
   | `research` | Use `research` for a question that needs evidence. Delegate to a fresh-context subagent when allowed and available, otherwise investigate directly when working the ticket. Give delegated agents the question, relevant map context, and evidence requirements; verify findings before recording them. Put cited findings in the resolution and link a separate note only when it helps. Use a branch only if requested. |
   | `task` | Do prerequisite work that directly unblocks a decision and is within scope. When the human must act, give them a precise checklist or use `guided-walkthrough` if later steps depend on what they see or do. Wait for confirmation and record the outcome and references the next ticket needs. |

   For human-led work, wait for the user's confirmation of the answer before recording it. If the session is pausing, state what remains and whether the claim is being kept for resumption or released.
4. Post the resolution on the ticket, with the answer, rationale or evidence, and links to relevant artifacts. Close the ticket, then append a one-line gist linking the resolution under **Decisions so far**. Before editing the map, re-read the latest body and merge the specific changes into it. If the tracker supports conditional writes, use them. Verify the saved edit and reconcile any concurrent changes.
5. Create newly precise tickets and wire them in a second pass. Remove the corresponding entries from **Not yet specified**; keep any part that is still unclear. Update affected open tickets and dependencies. For an existing ticket ruled out of scope, explain why on the ticket, close it, and index it under **Out of scope** rather than **Decisions so far**. When a settled decision changes, link the superseding ticket and resolution to the earlier one, mark the old entry as superseded, and keep both records.
6. If decisions remain, report the updated frontier or name the claims or blockers preventing progress. If no in-scope decisions or authorized work remain and the destination has been reached, summarize the result and close the map. Offer the handoff that fits; for settled implementation scope, that is usually `to-spec`.
