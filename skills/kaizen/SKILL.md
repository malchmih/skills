---
name: kaizen
description: Decide whether to act on observed friction, propose an improvement, or leave it alone, and check whether a change helped.
---

# Kaizen

Notice concrete friction as work happens. Use what you observe to make small improvements and learn from the results. A task can finish without producing a separate improvement.

## Decide what to do

- **Act** when the smallest useful change supports the current task, is within scope, has limited impact, and can be checked. Respect any approval requirements of the current workflow.
- **Suggest** a worthwhile change that is larger, materially riskier, or outside scope. Describe the observed friction, the expected benefit, and how to check it. Get agreement before acting.
- **Leave it alone** when the benefit is speculative or does not justify the disruption or upkeep.

## Check the result

Match the check to the claim. Verify what you can now. If the benefit depends on future use, say what remains unverified and what observation would show that the change helped.

- **Software:** If an implementation adds a third copy of logic that already appears twice and the copies clearly implement the same rule, extract a private helper when it makes the rule easier to maintain. Check that callers share the intended rule and use focused tests to verify their behavior is preserved.
- **Teaching:** If a learner misreads an exercise prompt, clarify the wording within the lesson's goal. On the next attempt, see whether the learner can start unaided and demonstrate the intended skill. Until then, report the prompt change without claiming it improved learning.
