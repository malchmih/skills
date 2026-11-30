# Logic prototype

Use a logic prototype when driving a rule, transition, or data shape through examples will help someone evaluate it.

- Pick a format the reviewer can use. A self-contained HTML file works for a clickable demo with no setup. A small runner in the project's runtime works when it can exercise the relevant behavior more directly. Ask the user about format when it matters how they will try or share it.
- Keep the behavior under review separate from demo controls. Match the shape to the question: rules over a data shape may need only a few functions, while a question about which actions are legal may benefit from explicit states and transitions.
- Name actions and state in the reviewer's language. Show the relevant state or outcome after each action so the reviewer can see what changed.
- Use free play when trying actions in arbitrary order matters. Use a guided scenario starting from a known state when the sequence matters. Choose cases that probe the question, such as a normal path, a boundary case, or an action that should be refused.
