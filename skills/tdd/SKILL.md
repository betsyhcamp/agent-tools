---
name: tdd
description: Use when implementing a phase of a phased spec (a numbered phase with Purpose, Files, and usually Tests and Mutations), whether the user types /tdd or asks to implement Phase N. Not for review fixes or work without a spec.
argument-hint: "SPEC_PATH PHASE"
---

# Test-first implementation of one spec phase

Arguments: $ARGUMENTS (the spec path and the phase number).

The point: the tests come from the spec before the code exists, so they check what the spec says, not what the code happens to do.

The spec's own rules still apply: its standing rules for every commit, its per-phase checks and its commit form. Where they are more specific than this skill, they win. This skill adds only the order of work and the checks below. Run the phase to the end without stopping for approval.

## 1. Read

- The spec's standing rules and its per-phase checks.
- The phase: its purpose, files, tests and mutations, and any decisions or sections it cites.
- The files the phase names, and the existing tests next to them.
- The test command: the one the spec names, or else the repo's own (pyproject.toml, Taskfile, README, CI config). Never assume a default.

## 2. Classify the phase

| Phase | Do |
|---|---|
| Adds or changes behavior (feat, fix) | Steps 3 to 7 |
| Changes no behavior (tests for existing code, refactor) | Run the suite before and after. Edit existing tests only for the mechanical changes the phase describes (renamed calls, moved imports), and list each edit. Plan new tests as in step 3; they pin current behavior, so they pass at once, and a mutation shows each can fail. Then step 7. |
| No code (a stop or handoff) | Do the phase's own steps. This skill adds nothing. |

## 3. The test plan, before any code

**If the phase lists its tests,** that list is the plan. Map each item to one test. If the phase's purpose or files imply behavior the list doesn't cover, add tests for the gaps and mark them "added".

**If the phase lists no tests,** define the plan from the phase's purpose, the files it changes and the spec sections it relies on:

- One line per test: the behavior, the input, the expected outcome, and where that outcome comes from (a spec section, or a hand computation shown in one line).
- For each guard or refusal: a test that it refuses the bad case, and one that the valid case passes.
- When the behavior spans more than one function: at least one test through the public entry point, end to end.
- One mutation for each guard or branch the phase adds (skip it, invert it, hardcode the value), each naming the test meant to catch it.

Either way:

- **Expected values come from the spec or a hand computation, never from running new or changed code.** No test computes its expected value with the code under test.
- **Assert executed behavior, not the arguments passed.** Test through the public interface where there is one.
- **Decide what the spec leaves open.** If it doesn't settle an expected outcome, take the reading it best supports, mark the test "assumed" with the reason, and go on. The code doesn't exist yet, so the choice can't be fitted to it.
- Print the plan in the chat before writing any test.

## 4. Write the tests and see them fail

- Write the planned tests.
- If the code they call doesn't exist yet, add minimal stubs (the signatures, raising `NotImplementedError`) so the tests are collected. Stubs belong to the implementation.
- Run the planned tests. Each must fail because the behavior is missing, not because of a collection error, an import error or a typo.
- A planned test that passes now is either guarding behavior that already holds (say so) or broken (fix it now).
- Keep the failing run's summary for the report.

## 5. Freeze the tests

Stage the whole test directory, fixtures and helpers included, and record its tree hash; a changed fixture can make a test pass as surely as a changed test. TEST_DIR is the test directory, usually `tests`:

```bash
git add $TEST_DIR && git write-tree --prefix=$TEST_DIR/
```

Print the hash in the chat: it is the frozen state. Git stores the tree itself, so write no file under `.git/`, where Claude Code may ask permission.

From here the frozen tests don't change. If one looks wrong, change it only when you can quote the spec text that shows it's wrong; then record the hash again, and put the old and new test and the quote in the report.

## 6. Implement and check

1. Write the code until the planned tests pass. Never special-case inputs, loosen an assertion, or skip or xfail a test to get there.
2. Apply each mutation in turn: the spec's, any your plan added, and one for each guard or branch your diff adds or changes that none of those covers (skip it, invert it, or limit it to the cases it handled before). Confirm a test catches each, and restore the code. Note any that survive.
3. Confirm the frozen tests are unchanged: this must print the frozen hash. If it doesn't, `git diff FROZEN NEW` shows what changed.

   ```bash
   git add $TEST_DIR && git write-tree --prefix=$TEST_DIR/
   ```

4. Only now add tests the code made you think of, including one for each surviving mutation; apply that mutation again to confirm the new test catches it. The report lists these tests as written after the code.
5. Run the rest of the spec's per-phase checks. If the spec lists none, run the repo's test command and linters.

Don't run tests that reach cloud services or need credentials. Write them, and say they still need a run.

## 7. Report and commit

Commit as the spec's rules say, leaving the suite green. Then give the report in the chat. Besides what the spec asks for, it gives:

- the test plan, and for each test whether it came from the spec, was added, was defined here, or was assumed (with the reason);
- the failing run from before the code;
- the frozen hash and the check's result, and any frozen test changed, with its spec quote;
- any tests written after the code.
