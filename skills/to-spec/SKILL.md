---
name: to-spec
description: Turn settled decisions into a standalone spec and publish it to the project tracker or another requested destination.
disable-model-invocation: true
---

# To spec

Run when the user explicitly asks for a spec. Give a fresh session the full agreed scope with just enough detail to act on it. This is most useful for work that spans several sessions or otherwise needs a durable handoff.

## Establish the source and destination

1. Use the conversation and any sources the user provides. For a Wayfinder map, read its destination and scope, follow its decision links to the resolution comments, and check whether any open decisions still affect the proposed spec.
2. Verify relevant facts in the repo. Use the project's glossary terms and respect applicable ADRs. If a missing or conflicting decision could change the outcome, scope, or acceptance, identify it and pause before publishing. Offer `grill-me` as a separate step if the user wants to settle it. Carry explicit deferrals forward as deferrals; leave ordinary implementation choices to the implementer.
3. Use the requested destination. Otherwise, publish one parent spec in the project's issue tracker. Follow the repo's tracker instructions or an explicit tracker reference. If the target is unclear, use `setup-skills` before publishing. Before creating a tracker spec, make a quick search of relevant issues or local specs for the same scope. If you find a match, link it and wait for direction. Update a spec only when explicitly asked and preserve unrelated content.

## Write the spec

Give it a descriptive title. Cover these points, combining sections when it makes the handoff clearer:

- **Problem:** Who or what is affected, and what needs to change?
- **Agreed outcome:** What will be different when the work is done?
- **Scope:** What is included, what is explicitly excluded, and what has been deferred?
- **Acceptance:** What observable behavior or evidence will show that the full agreed scope is complete?

Add user stories, implementation decisions, or testing decisions where they carry information the next session needs. Include agreed verification and specific test seams when they matter; routine test placement belongs to implementation. Link relevant ADRs, decisions, prototypes, or stable code locations. Include a path or a short snippet only when it materially clarifies scope or a contract.

Check that every material agreement affecting the handoff is represented, the acceptance criteria cover the agreed outcome, and someone can work from the spec and its links without the original conversation. Keep requirements, deferrals, and references distinguishable.

## Publish

Publish when the spec is ready; the invocation authorizes publication unless the user asks for a draft or review first. Use the tracker's spec or parent-issue convention. On a tracker with labels but no such convention, apply `spec`, creating it if needed and permitted. Keep the parent out of the implementation queue by leaving off work-ready labels. For a local tracker without labels, follow its file and placement convention for parent specs.

Verify the saved title, body, and applicable marker. Return the link or path and report any publication or labeling step that could not be completed.
