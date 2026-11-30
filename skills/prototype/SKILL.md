---
name: prototype
description: Make a rough, disposable artifact to evaluate a design question, such as a layout, interaction, or state model.
---

# Prototype

1. State the question the prototype should answer and what the reviewer should look for. Use the request and surrounding work to infer the question when clear. Ask when different interpretations would lead to different experiments.
2. Choose the lightest format that lets the reviewer judge the question: a sketch for layout, a storyboard for a sequence, or a runnable demo when trying the behavior matters. For an interactive logic or state demo, read [Logic prototype](LOGIC.md). For a UI design or interaction, read [UI prototype](UI.md).
3. Mark the artifact as a prototype. If it needs code in the repo, keep it near the work it explores and follow existing project conventions. Spend effort on making the behavior under review clear. Use sample data and stub writes by default; when the question depends on persistence, use scratch storage.
4. Share a path or URL and the shortest way to open or run it. Give the reviewer a concrete scenario to try or a comparison to make, then ask what the result tells them about the guiding question. Revise the artifact if their feedback exposes a gap that matters to that question.
5. After feedback, capture the verdict, why, and any remaining open question where the work is tracked, or in the conversation if it has no tracker. Link the artifact if it will help someone revisit the result. Archive the experiment, prepare a `handoff`, or start implementation only when requested.
