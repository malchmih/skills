---
name: handoff
description: Write a portable Markdown brief so a fresh session or another person can pick up work without the original conversation.
disable-model-invocation: true
---

# Handoff

Use this skill when the user explicitly requests a handoff. The brief can travel to another session, harness, workspace, or person. It can also pass a side task to another agent while the original work continues. For staying in the same session, use the harness's normal continuation tools.

1. Identify what the recipient will do next. Use the focus the user supplied, or infer it from the conversation when clear. Ask if different plausible goals would change what you pass on. For a side task, carry only the context it needs.
2. Choose the file location. Honor the requested path; otherwise use the harness's designated temporary directory or the OS temporary directory, outside the workspace. If the recipient needs durable storage or cannot access local files and no suitable path was given, agree on a reachable location before writing.
3. Draft one Markdown brief with the following information where relevant:
   - The goal, what the recipient should tackle next, and a concrete first action.
   - The working context needed to resume: repo and branch, worktree or uncommitted changes, completed work, and verification already performed.
   - Decisions and rationale that affect the next step, plus blockers and open questions. Distinguish verified facts from assumptions.
   - Paths or URLs to existing specs, issues, decisions, commits, or diffs instead of copying them. Identify any local-only files or changes the recipient needs. Name skills only when they help with the next task.
4. Before saving, check that the recipient can take the first action without the original conversation and can follow the references from their environment. Redact secrets and unnecessary personal data, including from links and examples.
5. Save the brief. Return the exact path and a short instruction the user can give the recipient, such as “Read this handoff, then start with the listed first action.”
