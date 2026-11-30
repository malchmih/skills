---
name: architecture-review
description: Survey a codebase for structural improvements, rank the findings, and discuss a selected candidate on request.
disable-model-invocation: true
---

# Architecture review

Run this workflow when the user explicitly invokes `architecture-review`. Find structural changes worth considering based on friction in changing, testing, or understanding the code. Review and discuss the findings; start implementation only after a separate go-ahead.

## Set the scope and investigate

1. Follow the user's area, pain point, or upcoming change when they give one. Otherwise, use signals such as recent churn, recurring fixes, and hard-to-set-up tests to choose a bounded area. Treat those signals as leads to verify. Say what you reviewed and what you left outside the scan.
2. Read the relevant glossary and architecture decisions using the repo's conventions. Use the project's domain language and check whether existing decisions explain the structure you see.
3. Trace representative callers, changes, or tests to verify where the friction occurs. Delegate independent areas when useful, authorized, and supported; otherwise investigate directly. Finish with evidence for each candidate or say that the review found no change worth recommending within scope.

## Evaluate candidates

When evaluating structural candidates, load `code-readability` to assess what the proposal makes easier to follow and what dependencies it changes. For each candidate, identify the specific friction, a structural change that could relieve it, and the trade-offs. Use the checks that fit the case:

- **Caller contract:** What must callers know about setup, ordering, errors, or side effects? Would this change make that contract easier to use correctly?
- **Deletion test:** If an abstraction looks unnecessary, where would its work go if it disappeared? Keep the responsibility visible in the comparison. A thin module can earn its place by enforcing a rule or isolating a dependency.
- **Change locality:** Trace a likely change. Would the proposal keep related work together, or move the coordination elsewhere?
- **Testability:** What behavior would become easier to verify through the interface callers use? Identify the gap or setup cost that would change.
- **Alternatives:** Compare a materially different approach when it exposes a real trade-off. Keep the current design as an option when the cost or risk could outweigh the payoff.

Treat module depth as one possible benefit: hiding more implementation behind a simpler caller contract can help when it reduces what callers need to know. Use familiar terms that fit the repo. Raise a conflict with an existing decision only when the evidence warrants reopening it, and link the decision and explain why.

## Present findings and offer a next step

Give a short, ranked list in the conversation. For each finding, link the relevant files or symbols, explain the friction and proposed direction, and state the expected payoff, cost or risk, and material uncertainty. Explain why the top candidate comes first. Use a diagram when it makes a relationship or change clearer. Leave detailed interface design for the discussion.

Offer an offline HTML report as an optional format. If the user asks for it, read [HTML report](HTML-REPORT.md).

Let the user stop with the findings or choose one candidate for a design discussion. If they opt in, use `grill-me` to work through constraints, alternatives, interface choices, and what the tests should cover. Use `domain-modeling` when a domain term or boundary needs clarification. Consult `adr` when a settled choice, including a decision to retain the current design, may need a durable rationale. Follow the agreed scope for documentation edits.
