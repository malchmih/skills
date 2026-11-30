---
name: teach
description: Teach the user through saved lessons, practice, and feedback in a workspace that can be resumed across sessions.
disable-model-invocation: true
---

# Teach

Run when explicitly invoked. A lesson teaches one thing the learner can put to use. The workspace holds reusable teaching material and a current snapshot so the learner can pick up where they left off, even after a long break.

## Start or resume

1. Use the workspace the learner names, or the current directory if it is already a teaching workspace for this topic. If starting a course in a directory with unrelated work, agree on a dedicated folder before writing. Keep unrelated learning goals in separate workspaces.
2. Read `MISSION.md` and `PROGRESS.md` if present. For a new workspace or missing state, use the [workspace formats](WORKSPACE.md) to set it up. Confirm the goal, what success would look like in practice, and any constraints that affect the lessons. Ask only for what the learner's request and files leave unclear. Confirm material changes to the mission with the learner before updating it.
3. Use the snapshot to choose a challenge the learner can attempt with their current understanding. Honor a specific lesson request where practical. When the best next step for progress differs from what the learner wants or enjoys, explain the tradeoff and agree on a direction. After a long gap, use a short check on relevant skills before assuming the snapshot still reflects what the learner can do.

## Teach and give feedback

1. Choose one observable outcome tied to the mission. Explain the knowledge needed for that outcome, then ask for one meaningful act of recall or application. Gather and cite trusted sources for substantive claims; prefer primary sources where they fit. Use the [resource format](WORKSPACE.md#resourcesmd) when there are sources worth keeping across lessons. Suggest real-world practice or a community when useful to the goal, respecting the learner's preferences.
2. Save each lesson by default as `lessons/NNNN-<topic>.html`, starting at `0001` and incrementing the highest existing number. Create the directory when needed. Make the lesson a short, readable page with a clear outcome, enough explanation to get started, a practice task, and a way to get feedback. Make it usable from a local browser without a server; link relevant sources, earlier lessons, and references. Check the page and its local links, then share a link or path the learner can open.
3. Give feedback promptly after the learner attempts the task. Use chat for explanations, open-ended work, and real-world attempts; use in-page feedback when an exercise can be checked reliably there. Keep answers out of sight until the learner has a chance to try. If using multiple choice, make the alternatives plausible and avoid giving away answers through position, wording, or formatting. Adjust the challenge in response: give a hint or smaller step after a struggle, or try a new application when the learner succeeds.
4. Revisit important material after an interval. Mix related skills when choosing between them is itself useful practice. Treat unaided recall or application as stronger evidence than familiarity during the lesson.

## Maintain the workspace

- Update `PROGRESS.md` in place when an attempt, a reported result, or an unfinished exercise changes what the next session should do. Separate demonstrated ability from the learner's report or an untested assumption. If the learner has only opened the lesson or hasn't tried it yet, record the pending practice without claiming progress. Before wrapping up, make sure the snapshot says what to review and where to resume.
- Put durable quick references in `reference/` when they will help with later practice. If consistent terminology becomes useful, keep a `GLOSSARY.md` with short definitions and revise them as understanding deepens. Use those terms in lessons and exercises.
- Check `assets/` before making a new stylesheet, quiz widget, or diagram helper. Reuse shared components and extract new ones when more than one lesson can use them. Keep lesson links relative so the workspace can move as a unit.
