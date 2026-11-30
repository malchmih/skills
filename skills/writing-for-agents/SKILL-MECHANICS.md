# Skill mechanics

Use this reference when reviewing or editing a skill's frontmatter, invocation, or file layout. The [writing guidance](SKILL.md) applies to the skill's body.

## Name and description

Give the skill a short name that users can remember and use in a request. In the description, state what the skill does and name the distinct tasks that should trigger it. Put the recognizable action first. For a skill that users select manually, write a short summary that helps them choose it.

## Invocation

Decide which paths the skill needs: a user selecting it, an agent discovering it from a task, or another workflow calling it. Enable automatic discovery when the agent needs to recognize the task on its own. Prefer manual selection when the user deliberately chooses the workflow and no automated caller needs it.

Check the target harness for supported frontmatter fields, discovery rules, manual entry points, and calls between skills. Add platform-specific metadata where a supported harness needs it. Try each invocation path the skill promises in that harness.

## Files and entry points

- Use a linked reference when only some runs need the material. If several skills need it, give them a shared file they can all reach, or a reference skill all callers can invoke in the target harness.
- Split into a separate skill when users need a separate entry point or agents need to discover or call it independently. Give each entry point a distinct trigger that reflects how people ask for the work.
- If a collection of manually selected skills becomes hard to remember, consider an index or an optional router that lists the skills and when to use each. Have it invoke other skills only where the harness supports that path.
