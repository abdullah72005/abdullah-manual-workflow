# TDD tests and the regression suite are separate work

**TDD tests drive implementation. The regression suite protects behavior after it.** They have different goals, so write them at different times and do not let one turn into the other by accident.

## While implementing: TDD tests are working tests

Use the TDD skill as it is written. This workflow does not limit how many tests it writes or how it cycles; it only decides what happens to those tests afterwards.

- Keep them runnable by the project's test runner but easy to identify and remove: put them in new files with a `tdd_scratch` name that still matches the runner's discovery pattern (for example `test_tdd_scratch_<topic>.py` or `<topic>.tdd_scratch.test.ts`).
- Do not add them to existing suite files, and do not commit them.
- Existing suite tests broken by an intended behavior change are not scratch: update them with the change.

## After implementing: write the regression suite

This is its own task, done once over the whole integrated change. Start from the brief's acceptance criteria, the changed behavior and the existing suite, **not** from the list of TDD tests.

1. List the behaviors that must not regress and the realistic bug that would break each one.
2. Search the existing tests. Extend or adjust one before adding a new one.
3. Choose the cheapest level that exercises the real contract: unit for logic, integration for database, API, queue or auth boundaries, end-to-end only for critical user paths.
4. Write the fewest tests that catch those bugs. Reuse a TDD test only if it meets the same bar.
5. **See each new or extended test fail.** Break the behavior it guards (remove the fix, or introduce the named bug), run it, then undo only that deliberate break (never with a command that discards other uncommitted work). A test that stays green proves nothing.
6. Delete every `tdd_scratch` file, run the suite tests you touched plus directly affected ones, and commit them.

## What a good suite test looks like

- Catches a realistic bug that no other suite test already catches.
- Asserts observable outcomes through the public interface, so a behavior-preserving refactor stays green. No tests of private helpers, constant values, message wording or framework behavior.
- Mocks only slow or external dependencies, and does not assert on the mock unless the outgoing call is the contract.
- Derives expected values by hand, not with the code under test.
- Puts variants of one behavior in a table or parametrized test.
- Is deterministic and fast: no sleeps, real network, order dependence or heavy per-test setup.

Required coverage thresholds and explicit instructions from the user, brief or repository still apply.

Pre-existing tests are not yours to prune: remove or rewrite one only when the approved change makes it obsolete or the brief asks. Report other redundant or slow tests you notice as follow-ups.
