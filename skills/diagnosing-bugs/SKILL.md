---
name: diagnosing-bugs
description: Diagnose a reported bug, intermittent failure, or performance regression when the user asks for an investigation or a quick check does not explain the symptom. Answer straightforward error questions directly.
---

# Diagnosing bugs

Identify the reported symptom, the expected behavior, and the affected conditions. Check relevant project vocabulary and design decisions when they help establish what should happen.

When sharing commands, output, or diagnostic artifacts, include only what bears on the investigation. Redact secrets and sensitive data before sharing, and reference credentials through environment variables rather than putting their values in commands. Ask for the smallest relevant sanitized excerpt when you need an artifact from the user.

## Establish a feedback loop

1. Reuse an existing check or build the quickest repeatable check that exercises the affected behavior and detects the reported symptom. Use the interface that reaches the failure: a test, a request to a local service, a CLI fixture, a browser flow, or a replay with sanitized data. Run it and confirm it fails for the expected reason. If only the user can run it, give short, repeatable steps and ask for the specific observation you need.
2. Keep the original scenario for verification. Shorten setup and remove inputs or steps while doing so helps distinguish causes. For an intermittent failure, run repeated trials and record failures out of total runs under stated conditions. Control sources of variation or adjust the trigger to make the failure frequent enough to compare.
3. If you cannot reproduce the symptom, use specific evidence from the affected environment when it can distinguish plausible causes. State what that evidence can establish and what it leaves unverified. If neither a reproduction nor the available evidence can distinguish causes, report what you tried and ask for the specific observation or access that would let you continue.

For a performance regression, establish a baseline for the affected metric before changing behavior. Compare the same workload under comparable conditions, with repeated measurements when results vary. Compare known-good and affected versions or configurations when available.

## Test explanations

- When several explanations fit, rank them by the evidence and state what would support or rule out each. On harder investigations, share the shortlist before testing so the user can add context. Continue with routine checks while they consider it.
- Choose probes that distinguish the explanations: inspect state with a debugger, compare a trace, add a focused log, profile the affected work, or bisect between known-good and affected versions. Change one factor at a time where practical. Give temporary logs a searchable marker for cleanup.
- Tie the diagnosis to the observation that supports it. If the evidence remains inconclusive, report the leading explanation and the check that could confirm or rule it out.

## Decide whether to fix

- For diagnosis-only requests, report the findings and stop. If the request is ambiguous, report the findings and ask whether to implement a fix.
- Proceed directly when the user clearly requested a fix and the correction stays within that request. If the fix requires a consequential choice, such as changing a public contract, explain the finding and ask before proceeding.
- When fixing, invoke `tdd` if a regression check can detect the actual failure at a meaningful boundary. If no suitable check is available, explain the gap and use the best available verification. Rerun the original scenario as well as any smaller check. For a flake or performance regression, compare results across repeated runs under comparable conditions; report limits such as an unavailable production environment.

## Wrap up

Remove temporary probes and harnesses you added unless there is a reason to keep them. Check for any markers you added. Summarize the symptom, the supported cause or remaining uncertainty, any fix, and what verification showed. Include the confirmed cause and verification in the commit or pull request description when one is requested.
