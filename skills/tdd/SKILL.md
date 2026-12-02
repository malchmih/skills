---
name: tdd
description: Use test-driven development by default when implementing features, fixing bugs, or changing behavior. Also use when asked to work test-first or follow red–green–refactor.
---

# Test-driven development

Use test-first when a check can give meaningful feedback on the change. If a red–green cycle would add little value, choose a check that fits the work, such as a build, a smoke check, or inspection for a prose-only edit. Follow the project's test conventions and use its domain language and applicable design decisions.

## Choose what to prove

- Test behavior that matters to a caller through the narrowest interface that can prove it. Choose the test boundary yourself unless it requires a decision the user should make, such as changing a public contract or setting up costly infrastructure. Explain what the alternatives would catch or miss when asking.
- Aim for mostly fast unit tests, selected integration tests at real boundaries, and a few end-to-end tests for flows whose coverage justifies their cost. Prefer a cheap real integration when the behavior depends on it. For example, test a calculation in a unit test and use a real test database to verify a query whose behavior depends on the database engine.
- Use mocks or fakes when they make feedback faster, more reliable, or easier to control. Use the real dependency when its behavior is what the test needs to prove. Introduce dependency injection or an adapter when it simplifies a useful test or the design.
- Avoid brittle assertions. Verify observable outcomes and derive expectations from a requirement, a worked example, or a known result. Assert calls, counts, or ordering when the interaction itself matters, such as ensuring a retry charges a customer only once.

## Run the loop

1. **Red:** Write one test or a small batch of related tests. Run them before changing the implementation and verify that each fails for the expected reason. Fix unrelated setup failures first; if a test already passes, check whether it exercises the behavior you intend to change.
2. **Green:** Make the smallest coherent change that implements the tested behavior. Rerun the tests and verify they pass. Use what you learn to choose the next behavior to test.
3. **Refactor:** When cleanup is warranted, load `code-readability` to assess the proposed refactor. Refactor with green tests and rerun the relevant checks. Once the intended behavior is in place, run any broader checks needed to verify the change.

## Decide what to keep

Before keeping a new or materially changed test, ask: **What meaningful regression would this catch in the finished system?** Keep tests that do so at a reasonable upkeep cost. Use one-off checks to verify the change, then remove them. For example, if a retired enum value behaves like any other unsupported value, use a generic value if rejection still needs coverage.

Before removing an existing regression test as redundant, verify that a retained test still catches the regression it guarded against.
