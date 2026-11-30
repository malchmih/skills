---
name: writing-for-agents
description: Write or review agent skills and standing instructions, including AGENTS.md and CLAUDE.md.
---

# Writing for agents

Use this reference to draft or review any document an agent will read, including specs, tickets, and prompts. Write for a repeatable process that still leaves room for judgment.

When reviewing or editing a skill's frontmatter, invocation, or file layout, read [Skill mechanics](SKILL-MECHANICS.md).

## Structure and references

- Put required actions in the order the agent performs them. Keep each rule with its exceptions and keep reference material separate from the steps it supports.
- Keep instructions every run needs in the main document. Move branch-specific details behind a **context pointer**: name the reference and say when to read it. For example, “For a library release, read `REGISTRY.md` before publishing.” If every release requires a clean working tree, put that check in the main workflow.
- Start pointers with the task or condition that triggers them. Cover distinct cases once. If agents skip a required reference, sharpen its read condition and try again; inline the material if the pointer still fails.
- Put standing instructions where they load whenever they apply. Use pointers for occasional requirements. Always-loaded guidance takes attention on unrelated tasks; leaving guidance to manual invocation makes the user remember when to ask for it.

## Actions and completion

- Give a checkable completion criterion where a step calls for judgment or the agent could stop early or miss cases. For example, “Account for every changed public interface with a finding or an explicit pass” defines what a review must cover. Leave self-evident actions alone.
- If agents rush a step, tighten its completion criterion first. Consider a separate session or handoff only if the problem persists with a clear criterion and seeing the later steps appears to be the cause. Another heading in the same document leaves those steps visible.
- State the behavior you want in plain language. Spell out hard limits when they matter, alongside the permitted action. Use familiar shorthand where it reliably cues the right action, such as “red” in a test-first workflow: the test fails for the expected reason.
- Use short examples to clarify decisions people or agents could misread. Preserve the relevant conditions and remove project-specific details that would make an example look like a universal rule.

## Prune and verify

- Give each rule one authoritative home. Point the agent to facts it can cheaply look up, such as commands in the repo's task runner. Write down what the files cannot tell it: conventions, reasons, and exceptions that affect its decisions.
- Remove stale material, repeated rules, and instructions that change no behavior. When editing, account for the original actions, branches, and constraints; preserve each one unless the change calls for removing it.
- Try a representative case when changing a trigger, branch, or important requirement, or when unsure whether a line changes behavior. For a trigger, try a matching task and a near miss. For a branch, check that the agent reaches its reference when needed and skips it otherwise. Judge the resulting behavior against the intended one.
