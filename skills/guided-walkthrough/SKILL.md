---
name: guided-walkthrough
description: Guide the user live through setup, migrations, or other procedures that need their participation. Use when asked for step-by-step guidance or when the next action depends on what the user sees or does.
---

# Guided walkthrough

Run the walkthrough in the conversation. Use a short checklist for routine handoffs where live feedback adds little. Do authorized work you can perform and verify directly; involve the user when a step needs their access, action, or approval.

## Agree on the route

1. Establish the target and what will show that the procedure succeeded. Check the current state and prerequisites using the relevant repo files, tooling, and service documentation. Identify the affected account, project, or environment, and ask about details you cannot verify. For a migration or cutover, identify what can be rolled back and where recovery becomes difficult.
2. Show the user a short route: what is already done, the major stages, who needs to act, and any consequential changes. If a stage needs a value, identify its source, its destination, and whether it is sensitive. Confirm the target and scope before making changes.

## Work one step at a time

1. Name the current stage and what remains. For a user action, give one concrete step: where to go, what to do, and what they should see. Give a verified URL, menu path, or command when useful. If you cannot verify the interface, ask what the user sees. Wait for their result before giving the next step.
2. For credentials, direct the user to the intended secure entry point, such as a secret manager, dashboard, or hidden terminal prompt. Ask for the outcome rather than the value. Verify that the setting is present or the integration works without reading or displaying the secret.
3. Before an irreversible or disruptive action, state the exact target, expected impact, and available recovery path or lack of one. Get explicit confirmation at that step.
4. Verify consequential results directly where possible. If only the user can see the result, ask for a specific observation and report it as user-confirmed. If a step fails or is interrupted, check what took effect before retrying. Adjust the route based on the observed state.

## Finish or pause

Check the result against the agreed success criteria. Summarize what was verified, what the user confirmed, and what is still open. If pausing, leave a short recap in the conversation with the last known state, next action, and any blocker. When resuming, recheck the relevant state before acting on the recap.
