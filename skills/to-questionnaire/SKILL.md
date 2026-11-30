---
name: to-questionnaire
description: Draft a Markdown questionnaire for someone who can supply missing facts or decisions, for written answers or a meeting.
disable-model-invocation: true
---

# To questionnaire

Use this skill when the user explicitly asks for a questionnaire. Focus on what the recipient can contribute and what their answers will let the user decide or do.

1. Use the conversation to identify the recipient, what they know or can decide, and what the user needs back. Verify facts you can look up. Ask the user only for missing details that would change the questions, their wording, or the context the recipient needs.
2. Draft a Markdown questionnaire. State its purpose, how the answers will be used, and enough context for the recipient to answer without the original conversation. Put the most important questions first. Ask one thing per question and leave space directly below it for the answer. Invite partial answers and let the recipient flag uncertainty. Add themes, a deadline or effort estimate, a short explanation of why a question matters, or a closing catch-all when useful.
3. Check that the questionnaire covers every fact or decision the user needs from the recipient. Save it to the requested path, or to `to-questionnaire-<topic>.md` in the current directory using a short topic slug. Report the exact path and tell the user to share the file or fill it in with the recipient during a meeting, then bring the completed Markdown back to resume the conversation.
