---
name: kaizen
description: Decide whether to act on observed friction, propose an improvement, or leave it alone, and check whether a change helped.
---

# Kaizen

As you work, notice concrete friction and places where the design no longer fits what the code does. A small improvement can be worthwhile even if the current task doesn’t depend on it. It’s fine to finish the task without making one.

## Decide what to do

- **Act** when the smallest useful change supports the current task or clearly improves the design of code you’re already touching. Keep the change within scope, limit its impact, and verify that it preserves existing behavior. Respect any approval requirements of the current workflow.
- **Suggest** a worthwhile change that is larger, materially riskier, or outside scope. Describe the observed friction, the expected benefit, and how to check it. Get agreement before acting.
- **Leave it alone** when the benefit is speculative or does not justify the disruption or upkeep.

## Check the result

Match the check to the claim. Verify what you can now. If the benefit depends on future use, say what remains unverified and what observation would show that the change helped.

- **Software:** A feature may start with one case and grow to support several. If adding those cases has left the same decision scattered across code you’re already touching, consider bringing that decision into one place. The existing cases should show why the change helps. Use focused checks to verify that each case still behaves as intended.
- **Teaching:** If a learner misreads an exercise prompt, clarify the wording within the lesson's goal. On the next attempt, see whether the learner can start unaided and demonstrate the intended skill. Until then, report the prompt change without claiming it improved learning.
