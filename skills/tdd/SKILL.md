---
name: tdd
description: Use when implementing a phase of a phased spec, whether the user types /tdd or asks to implement Phase N, or for a small feature or bug fix without a spec. Not for review fixes.
argument-hint: "SPEC_PATH PHASE, or describe a small change"
---

# Test-first implementation of one spec phase

`$ARGUMENTS` gives the spec path and phase number, or describes a small change.

Decide what correct behavior looks like before writing code. Build one behavior at a time. Keep the smallest suite that demonstrates the required behavior and catches consequential mistakes.

Follow the repo's and spec's more specific rules, including commit authorization. Don't stop for approval, even after planning. Stop only for an unresolved error, a design fork or a spec defect. Never edit the spec yourself.

**Small change without a spec:** treat the request as the spec. Follow steps 3 to 6, but state the plan in the chat and skip the test plan file and hashes. Report anything from step 7 in the chat too. If the change needs a design decision or grows past a few behaviors, stop and suggest writing a spec.

## 1. Read

- The spec's standing rules, the phase, and the decisions and sections it cites.
- The repo's testing and verification rules.
- The files the phase names and the existing tests that exercise them.
- The focused and full-suite test commands, from the spec or repo. Never assume a default.

## 2. Classify the phase

A phase can be more than one of these. Run the suite before changing anything.

- **New or changed behavior:** follow steps 3 to 7.
- **Removed behavior:** delete the tests that cover only what was removed, and list them. Keep any part of a test that covers something that stays. Every other test must still pass unchanged. Then steps 6 and 7.
- **Refactor:** limit edits to existing tests to mechanical changes the phase requires, and list each. Add tests only where the affected behavior isn't covered. Then steps 6 and 7.
- **Tests of existing behavior:** plan as in step 3. New tests should pass immediately. Show with a mutation that each can fail. Then steps 6 and 7.
- **No code:** follow the phase's own instructions.

## 3. Plan before implementation

Test at the public boundaries the spec names. Where it names none, use the narrowest one that exposes the failure. Exercise the whole path when the interaction between components matters.

For each promised behavior and consequential failure, identify the input, the expected outcome and its source, the mistake it would expose, and any existing coverage.

- **Derive expectations independently,** from the spec, a worked example, a hand calculation or a trusted result, never from the new code. A comparison that shares the suspected mistake can't detect it.
- **Assert the right answer, not just a different one.** When several settings affect a result, choose inputs that show when any one is ignored.
- **Choose revealing inputs.** Use unequal values, nondefault settings and a fault among valid items. Prefer real components and states a caller can produce. Check stand-ins against the behavior they represent.
- **Test observable behavior:** results, errors and external effects. Skip private helpers and what the language or a dependency already guarantees.
- **Make each test earn its place.** Name the distinct mistake that existing tests miss. If another case catches it, reuse or strengthen that one. Put cases with the same setup in one table.
- **Resolve uncertainty.** For an incidental detail the spec leaves open, take the best-supported reading and mark it assumed. If the choice changes the contract, stop.

Before writing tests, save this as the phase's test plan in the repo's scratch folder, such as `scratchpad/<topic>/phase_3_test_plan.md`. If there is no scratch folder, create `scratchpad/` with a `.gitignore` containing `*`. Never overwrite an expected result. If one is wrong, add the correction and the reason below it. Add new cases as you find them.

## 4. Write and freeze one behavior's test

Take the next uncovered behavior. A new table row can be one cycle.

Write the smallest test that demonstrates it. Run it and confirm it fails for the intended reason, not a typo, a broken fixture or a collection error. If needed for collection, add minimal stubs raising `NotImplementedError`. If the test already passes because the behavior holds, show with a mutation that it detects the loss.

Then freeze the tests, fixtures and helpers included. Stage only this phase's test changes. With `TEST_DIR` set to the test directory, record the tree hash in the test plan:

```bash
git write-tree --prefix="$TEST_DIR/"
```

Before accepting each new hash, inspect `git diff PREVIOUS NEW`. The phase's starting hash is `git rev-parse "HEAD:$TEST_DIR"`. Preserve earlier cases and their strength, including the inputs, fixtures and helpers they rely on. Check that earlier tests are still collected. Stronger assertions and new rows are fine.

Correct a planned or frozen expectation only with a spec quotation or independent evidence of an error in its derivation. Record the old and new expectations and the evidence in the test plan.

## 5. Implement one behavior

Write the simplest code that passes the test and preserves earlier behavior. Never special-case test inputs, weaken assertions, skip tests or mark them xfail to get there.

Run the new and affected tests. Refactor while green, rerunning after each change.

Restage the phase's test changes and confirm the hash hasn't changed. Resolve any difference before returning to step 4.

## 6. Verify the phase

Read the diff. Remove unrequested options, parameters, guards and abstractions. Check for consequential failures the test plan missed.

Apply the repo's mutation rules. If it has none, mutate materially different ways the code could silently give a wrong result, cause harm or fail after expensive work: partial processing, wrong selections, ignored settings, missing effects.

Run each mutation separately against relevant passing tests. Confirm that it changes a result, then identify the assertion that fails and why. Collection errors, timeouts and unrelated failures are inconclusive. Restore the code after each run.

If a mutation survives and breaks a promised behavior or risks a consequential failure, strengthen the smallest suitable test and repeat it. Otherwise, record why the gap is acceptable.

Compare the final test tree with the last recorded hash, or the phase's starting hash if nothing was frozen, accounting for any added coverage or evidenced corrections. Run the full local suite, linters and the spec's additional checks.

Don't run tests that need credentials or cloud services. Record any verification still owed.

## 7. Record and commit

Add to the phase's test plan file only what applies. Create the file if the phase skipped step 3.

- assumed outcomes and their reasons;
- corrected expectations, with the evidence;
- tests deleted, or written after the code, and why;
- accepted gaps, their consequences and the supporting evidence;
- verification still owed;
- net lines added, code and tests separately.

Read the staged diff. Commit only as authorized, leaving the suite green.
