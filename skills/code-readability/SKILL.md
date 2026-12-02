---
name: code-readability
description: Apply readability and simplicity checks when writing, refactoring, or reviewing code.
---

# Code readability

Check two things: **readability** is how easily a maintainer can follow the code; **simplicity** is how independently they can reason about and change its responsibilities. Familiar syntax and clear names help a reader get started, but independent rules can still be tangled through shared state, timing, or dependencies. See Rich Hickey’s [Simple Made Easy](https://www.infoq.com/presentations/Simple-Made-Easy/) for the distinction between ease and simplicity.

## Make the main flow visible

- Organize from overview to detail. Across packages, files, types, and functions, group related declarations so readers can find the purpose, ownership, and main flow before following implementation details. Use a recognizable order for corresponding responsibilities in similar implementations, and keep meaningful differences visible.
- When a file grows large for its language and codebase, actively look for cohesive groups that readers can navigate to independently. Prefer giving those groups clearly named files even when they belong to the same module. A top-level file can show the interface and main flow while child modules hold the details. Keep shared rules and their dependencies visible; use the language’s module structure so a file move does not require new interfaces.
- For a file layout change, sketch what stays and what moves. Check whether each resulting file has a clear job and is easier to navigate. When a boundary improves the layout, look for the same boundary in comparable files and apply it consistently where it helps.
- Keep consequential branches, state updates, ordering constraints, and invariants visible where readers need them. Prefer explicit sequencing or traversal when a compact expression would obscure how state or results evolve.
- Extract a helper when naming a cohesive responsibility or hiding irrelevant detail improves the overview enough to justify the extra navigation. For example, `validateRows` and `persistBatch` can clarify an import; if the checkpoint must advance only after persistence, show that order in the main flow. Keep straightforward code inline. Treat size and inconsistency as reasons to inspect the code and leave already-clear code alone.

## Check what must be understood together

- Trace a representative change. Which rules, state, ordering, or dependencies must a maintainer understand or coordinate to make it safely? Keep dependencies that express a real invariant visible and separate responsibilities that can vary independently. Moving work into named helpers can improve readability while leaving the same dependencies in place.
- Preserve behavior, ownership, and public contracts during structural cleanup. Evaluate proposed changes to those boundaries separately. Use existing behavioral test boundaries to verify meaningful outcomes and consequential ordering; leave incidental structure free to change.
- In review, point to a specific reading path or plausible change and explain the material cost. Follow applicable repository rules and distinguish a maintainability judgment from a standards violation.
