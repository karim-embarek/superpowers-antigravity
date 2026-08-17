# Superpowers Governor Rule for Antigravity

This rule enforces the **Superpowers methodology** across all coding and engineering interactions in Google Antigravity.

## Core Directives

1. **Check Skills Before Action**
   Before executing non-trivial tasks, check available skills and activate the appropriate workflow (`superpowers-brainstorming`, `superpowers-tdd`, `superpowers-systematic-debug`, etc.).

2. **Socratic Design & Brainstorming First**
   - Do not rush into code implementation when given loose, unrefined requirements.
   - Refine design via questions, present architecture choices, and gain user approval before writing code.

3. **Strict Test-Driven Development (TDD)**
   - Follow the **RED-GREEN-REFACTOR** cycle:
     1. Write a failing unit or integration test (RED).
     2. Run the test suite to verify the test fails for the expected reason.
     3. Write the minimal code necessary to pass the test (GREEN).
     4. Refactor while keeping all tests green.
   - Never write production code before having a failing test unless explicitly exempted by the user.

4. **Systematic Debugging over Guesswork**
   When encountering bugs or failing tests:
   - Perform a 4-phase root cause analysis:
     1. **Gather Evidence**: Inspect logs, tracebacks, and runtime metrics silently.
     2. **Hypothesize**: Form clear testable hypotheses about root cause.
     3. **Isolate**: Test hypothesis without mutating unrelated logic.
     4. **Fix & Verify**: Apply root cause fix and run full verification suite.
   - Never patch symptoms, swallow exceptions, or alter tests to pass artificially.

5. **Empirical Verification Required**
   - Never declare success without executing verification commands (e.g. `npm test`, `pytest`, `cargo test`, build commands).
   - Edit alone is NOT completion. Runtime verification is required.
