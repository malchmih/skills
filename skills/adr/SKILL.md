---
name: adr
description: Decide when to offer an architecture decision record (ADR), or write, revise, or replace one.
---

# Architecture decision records

An ADR preserves the context, choice, and rationale of a decision. Check the repo's conventions and existing records before proposing or editing one.

## Decide whether to suggest a record

In a design conversation, offer an ADR only when all three apply:

1. Reversing the choice would carry a meaningful cost.
2. The choice would surprise a future reader who lacks its context.
3. There were real alternatives with different trade-offs.

For example, a choice to integrate two contexts through events could qualify if it couples consumers to an event contract and the repo otherwise uses synchronous calls. Record why the trade-off was worthwhile. Follow explicit requests and repo policy independently of this threshold for proactive suggestions. Write a settled decision when edits are in scope, after the user accepts an offer or has already requested the record. In a planning-only session, include the proposed record in the recap.

## Write the record

Follow the repo's format and placement. If it has no convention, use `docs/adr/NNNN-slug.md` and take the next number after the highest existing one, starting at `0001`. Create the directory with the first record.

Use a short decision title and a brief paragraph stating the context, what was decided, and why. Include alternatives or consequences when they help a reader understand the choice. Confirm that the record captures the reason a reader cannot infer from the code alone.

## Replace a superseded record

Follow the repo's history policy. By default, write a new numbered ADR explaining the old approach and why it was replaced. Once the new record is in place and references have been updated, remove the superseded file as part of the same change. Git retains its history.
