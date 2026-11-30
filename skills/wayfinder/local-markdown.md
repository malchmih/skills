# Wayfinder on local Markdown

Use the repo's confirmed tracker root and existing conventions. Where it has no Wayfinder layout, use `<tracker-root>/<effort>/map.md` and one file per child in `<tracker-root>/<effort>/issues/`, named `NN-slug.md` starting at `01`. If that directory already holds implementation tickets, use a separate Wayfinder effort directory. Use relative links with titles for references between files.

## Children and blockers

Start each child with a title and metadata above `## Question`:

```markdown
# Ticket title

Type: grilling
Status: open
Assignee:
Blocked by:

## Question

What needs to be settled?
```

Fill `Blocked by:` with Markdown links to the blocking tickets once their filenames are known. A blocker is closed when its `Status:` is `closed`; a missing or unreadable blocker is not closed. Discover children by scanning the map's issue directory. The default order is numeric filename order.

## Advance a ticket

1. Take a child with `Status: open`, a blank `Assignee:`, and no open blockers. Claim it by saving the driving user's name in `Assignee:` and re-reading the file. To release the claim, clear that field. If sessions work in separate checkouts, coordinate claims and map edits through a shared copy; local files in separate checkouts do not show each other's changes.
2. Append the answer under `## Resolution`, set `Status: closed`, and add a gist under **Decisions so far** linking to the ticket's `#resolution` anchor. For an out-of-scope ticket, record the reason under `## Resolution` and index it under **Out of scope** instead. When the map itself is complete, mark `Status: closed` above its first section.
