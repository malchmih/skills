---
name: domain-modeling
description: Clarify domain terms and relationships during design, or write and revise a project glossary.
---

# Domain modeling

Use this skill when the meaning or boundaries of a domain concept need work. For a vocabulary lookup, read the project's glossary directly. When a settled design choice may need a durable rationale, consult the `adr` skill.

## Find the relevant language

Follow the repo's domain documentation conventions. Read the glossary for the area under discussion; use the repo's glossary map if it has one. Without an established layout, start with one root `GLOSSARY.md`. Use separate glossaries and a root `GLOSSARY-MAP.md` only when distinct contexts need their own language. Ask which context applies if the evidence leaves it unclear. Create files when there is confirmed content to record.

## Settle the meaning

- Surface conflicts with existing definitions and propose precise names for ambiguous terms. For example, when “account” could mean a person or a company, ask whether the user means a **User** or an **Organization**.
- Test boundaries and relationships with concrete scenarios. For example, ask whether one **User** can belong to several **Organizations** when membership affects what each term means.
- Check claims about current behavior against relevant code, tests, or repo documentation. Surface contradictions and ask whether the user is describing current behavior or a proposed change. Treat the repo as evidence, and have the user confirm the intended meaning.

## Capture the result

When the user confirms a term and glossary edits are in scope, update the relevant entry during the conversation. Follow the repo's format, or read the [glossary format](GLOSSARY-FORMAT.md) when there is none. Keep entries focused on domain concepts and their relationships; put requirements, implementation details, and decision rationale in the artifacts meant for them.

When edits are out of scope, include confirmed terms and definitions in the recap. In either case, flag unresolved meanings as open questions.
