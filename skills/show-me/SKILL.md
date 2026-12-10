---
name: show-me
description: On request, explain the current topic or a named part of the code with a compact visual in chat, or an HTML explainer when requested.
disable-model-invocation: true
---

# Show me

Use this when the user asks for `show-me` or explicitly requests a visual explanation. Take the subject from their request or the current discussion. When showing existing behavior, check the relevant source if it hasn't already been established. Label proposals, simplified examples, and uncertain steps so they aren't mistaken for verified behavior.

Lead with the smallest visual that answers the question. Choose the shape for the point the user needs to see:

- **Structure or ownership:** use a shallow file or component tree. Include paths, state, and module boundaries where they matter.
- **Execution or interaction:** use a call tree for execution order or a sequence or state diagram for interactions and transitions. Use Mermaid when the chat renders it; otherwise use a text diagram.
- **Logic or interfaces:** use pseudocode, types, or signatures that expose the key rules and branches.
- **What changes:** sketch a diff when a little surrounding context makes the change clearer. Show the whole relevant shape when the diff would hide ordering or ownership.

Keep labels and prose brief. If the visual restates a question from an ongoing discussion, repeat the decision the user was being asked to make.

For a requested HTML or browser-viewable explainer, read [HTML explainer](HTML.md).
