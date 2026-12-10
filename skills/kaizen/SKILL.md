---
name: kaizen
description: Evaluate small improvements grounded in what you observe as you work.
---

# Kaizen

As you work, look for evidence that something could work better. You might notice a step that invites mistakes or a design that no longer fits the cases it handles. A small improvement can be worthwhile even if the current task doesn’t depend on it. It’s fine to finish without making one.

## Decide what to do

Respect explicit scope limits and the current workflow’s approval requirements.

- **Act** when the smallest useful change supports the current task or clearly improves the design of code you’re already touching. Keep these improvements within scope, limit their impact, and verify that they preserve existing behavior.
- **Fix a verified software defect** you find during implementation, even if it’s independent of the task, when the expected behavior is clear, the fix is small and has bounded impact, and a focused check can verify it without materially delaying the task.
- **Suggest** other worthwhile changes that need approval, such as larger or riskier fixes or improvements outside scope. Describe what you observed, the expected benefit, and how to check it. Get agreement before acting.
- **Leave it alone** when the benefit is speculative or does not justify the disruption or upkeep.

## Check the result

Match the check to the claim. Verify what you can now. If the benefit depends on future use, say what remains unverified and what observation would show that the change helped.

- **Software:** A feature may start with one case and grow to support several. If adding those cases has left the same decision scattered across code you’re already touching, consider bringing that decision into one place. The existing cases should show why the change helps. Use focused checks to verify that each case still behaves as intended.
- **Teaching:** If a learner misreads an exercise prompt, clarify the wording within the lesson's goal. On the next attempt, see whether the learner can start unaided and demonstrate the intended skill. Until then, report the prompt change without claiming it improved learning.
