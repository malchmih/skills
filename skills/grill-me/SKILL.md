---
name: grill-me
description: Run a live interview when the user asks to be grilled or wants to stress-test a plan, decision, or idea through questions.
---

# Grill me

Run a live interview. Establish what the user wants to settle, then identify the decisions that could change the outcome and which ones depend on earlier answers.

## Ask and investigate

1. Ask one question at a time by default. Group simple, independent questions into a short round when that makes them easier to answer. Ask only questions whose prerequisites are settled, then wait for the user's answers and reconsider what to ask next.
2. Give a recommended answer and briefly explain the tradeoff when it helps the user decide. Prefer the interactive question tool when available: use concise question text, mark the recommended option, and put any useful setup in Markdown beforehand. Otherwise use Markdown, numbering questions in a round.
3. Find facts you can verify yourself. Handle genuinely small lookups directly. Delegate larger investigations to a subagent when authorized and available; otherwise investigate directly. While an investigation runs, ask any independent questions that are ready and hold the ones that need its result. Ask the user for their decisions and for facts you can't discover without them.
4. When a decision depends on clarifying the meaning, boundary, or relationship of a domain concept, load `domain-modeling` before asking about it. This applies to code and non-code work alike, whether or not a glossary exists. Follow the agreed scope for documentation edits.

## Wrap up

When every decision that could materially change the outcome is settled or explicitly deferred, recap the agreement and any deferrals. Ask the user to confirm the recap and choose what to do next. Include the option to stop with the result in the conversation. If a next step is already agreed, include it in the confirmation. Wait for confirmation before starting follow-on work.
