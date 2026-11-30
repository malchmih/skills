# GitHub Issues

Record `OWNER/REPO` and the tool the repo uses for GitHub Issues. For `gh`, verify that the explicit target is reachable and has Issues enabled with `gh repo view OWNER/REPO --json nameWithOwner,hasIssuesEnabled`. Use `--repo OWNER/REPO` for `gh issue` operations to avoid accidentally using a fork's upstream repository.

In the repo's tracker doc, specify where to look for existing issues and where to publish new ones. Record any repo-specific conventions for issue templates, parent and child issues, or dependencies. Use GitHub's native relationships when the repo's workflow calls for them and they are available.
