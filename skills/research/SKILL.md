---
name: research
description: Investigate a question that needs an evidence trail, such as comparing documented behavior or verifying API claims across sources. Use the current workflow for routine lookups.
---

# Research

1. State the question to answer and the scope that affects it, such as the relevant version, timeframe, or environment.
2. Delegate the investigation to a fresh-context background agent whenever delegation is permitted and available. Give it the question, relevant context, and the evidence standard below. Continue independent work while it investigates. If delegation is unavailable or not permitted, investigate in the current session.
3. Use evidence that directly supports each material claim. Prefer the source that owns the claim: official documentation for a documented contract, source code and tests for implementation behavior, or original data for a reported measurement. Check that the source applies to the relevant version or date. Use secondary sources to find original evidence or to fill gaps; identify claims supported only by secondary sources. Surface conflicting evidence and distinguish verified findings from inference and open questions.
4. Verify the evidence behind the conclusions you present, including when a subagent did the reading. Answer the research question directly and cite each material claim close to where it appears. Say what remains unresolved if the available sources cannot settle it.
5. Return the cited findings in the conversation by default. When the user or calling workflow asks for a durable handoff, write them to a single Markdown note and link it in the response. Use the requested path, then the repo's research-note convention if no path was given. If neither exists, choose a suitable location and report where you saved it.
