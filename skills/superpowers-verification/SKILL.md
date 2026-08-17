---
name: superpowers-verification
description: Mandatory verification protocol before marking tasks complete. Enforces empirical runtime proof over theoretical assumptions.
---

# Superpowers: Verification Before Completion Skill

Use this skill before ending your turn or claiming any task, bug fix, or refactor is completed.

## Core Principle
**Editing a file is NOT completing a task. Executing verification is.**

## Verification Checklist

1. **Build Check**:
   - Run compiler / build tool (`npm run build`, `cargo check`, `go build`, etc.) to ensure zero build or syntax errors.

2. **Automated Test Check**:
   - Run target unit/integration test suites to ensure 100% pass rate.
   - Confirm no collateral regressions were introduced.

3. **Runtime & Log Check**:
   - Inspect console output and logs for warnings, deprecations, or unhandled promise rejections.

4. **Proof of Success**:
   - Provide clean, summarized natural language output of the verification results to the user.
