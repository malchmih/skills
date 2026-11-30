# Wayfinder on GitHub Issues

Use the established `OWNER/REPO` explicitly in `gh` calls. Use `wayfinder:map` for the map and `wayfinder:grilling`, `wayfinder:prototype`, `wayfinder:research`, or `wayfinder:task` for the children. Create missing labels when permitted. Assign a claimed child to the user driving it.

## Children and blockers

- **Children:** Use GitHub sub-issues. List them with `gh api --paginate 'repos/OWNER/REPO/issues/MAP/sub_issues'`. To attach an existing ticket, use `gh issue edit MAP --repo OWNER/REPO --add-sub-issue CHILD` when supported. Otherwise use `gh api --method POST 'repos/OWNER/REPO/issues/MAP/sub_issues' -F sub_issue_id=CHILD_DATABASE_ID`.
- **Blockers:** Use GitHub's native dependencies. Add one with `gh issue edit CHILD --repo OWNER/REPO --add-blocked-by BLOCKER` when supported. Otherwise use `gh api --method POST 'repos/OWNER/REPO/issues/CHILD/dependencies/blocked_by' -F issue_id=BLOCKER_DATABASE_ID`. For either REST write, obtain the numeric database ID from `gh api 'repos/OWNER/REPO/issues/NUMBER' --jq .id`; the issue number is a different field.
- **Fallbacks:** If GitHub cannot represent sub-issues on the target, keep a `## Tickets` list of titled links on the map and a `Part of:` link on each child. If native blocking is unavailable, use a `Blocked by:` line with titled issue links on the child and check the state of each listed blocker. An older CLI alone is a reason to use the API, not a reason to switch to text links.

## Advance a ticket

1. Filter the children to open tickets with no assignees and no open blockers, then apply the map's preferred order. Check native blockers with `gh api --paginate 'repos/OWNER/REPO/issues/CHILD/dependencies/blocked_by'` and filter for open state. A verified open-blocker count can replace that call; a missing count is unknown.
2. Assign with `gh issue edit CHILD --repo OWNER/REPO --add-assignee @me` when the authenticated user drives the map, or name the driving user's login. Re-read state and assignees to confirm. GitHub assignment is not an exclusive lock: if two sessions use the same account, coordinate their ticket picks rather than relying on assignment alone.
3. Post the resolution with `gh issue comment CHILD --repo OWNER/REPO --body-file FILE`. Use the resulting comment URL in the map. Then close the ticket with `gh issue close CHILD --repo OWNER/REPO`, re-read the map, and apply the targeted body edit with `gh issue edit MAP --repo OWNER/REPO --body-file FILE`. Verify the index still contains the other resolutions. If multiple sessions are ready to edit the same map, coordinate a single writer or serialize the edits; a normal body edit replaces the entire body.
