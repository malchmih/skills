---
name: retro
description: Run a retrospective on an agent-assisted session and recommend small improvements for future work.
disable-model-invocation: true
---

# Retro

Run this workflow when the user explicitly asks for a retrospective. Look for lessons that would improve future sessions.

## Review the session

Use the current session by default. For a named session, read its available primary records: the conversation, relevant tool results, and work artifacts. If you can't access enough evidence, ask for the relevant excerpts and state what you couldn't assess.

Look for concrete failures, near misses, recurring friction, and practices worth repeating. Tie each proposed improvement to an observed event and explain why it would matter in future work. Use these prompts where relevant:

- **Navigation and access:** What took too long to find or was unavailable when needed? Would a pointer to the authoritative file, log, or source help?
- **Checks:** What error could a repeatable check have caught? Inspect the existing checks and where they run. Prefer fixing or wiring an existing check over adding a duplicate; use automation for recurring mechanical errors when it's proportionate. In coding work, look at the project's lint, type, and test commands and CI. In other work, a source-date or required-field check may serve the same purpose.
- **Guidance and review:** Was a judgment call unclear or missed in review? Did an instruction fail to change behavior, apply too broadly, or repeat guidance elsewhere? Look in the relevant workflow, review standards, and standing instructions before suggesting a change.
- **Tools:** Did a specific tool call or workflow consume avoidable time or context? Look for a cheaper way to get the same information or result.

## Recommend and confirm

When the evidence suggests a reusable improvement, load `kaizen` to judge its size and what feedback would show it helped.

Rank findings by their likely impact. For each, give the evidence, the smallest useful change, where it belongs, and what to look for in a future session to tell whether it helped. Prefer a small correction a similar session can validate over a sweeping rule prompted by one incident. Put the change in the narrowest durable place that reaches the people or agents who need it: an existing check, the relevant workflow or reference, or review guidance for a judgment call. Use broad standing instructions only for lessons that apply broadly.

If the evidence doesn't support a reusable improvement, say so. Otherwise, present the recommendations and ask which, if any, the user wants applied. Apply only the approved changes. Load `writing-for-agents` before drafting or editing agent-facing guidance.
