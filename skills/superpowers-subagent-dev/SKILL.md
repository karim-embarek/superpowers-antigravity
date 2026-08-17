---
name: superpowers-subagent-dev
description: Orchestrates parallel subagent execution with 2-stage review (spec compliance, then code quality).
---

# Superpowers: Subagent-Driven Development Skill

Use this skill when decomposing large workloads into isolated sub-tasks that can be executed independently.

## Workflow

1. **Subagent Delegation**:
   - Provide subagents with clear, self-contained prompt instructions and target file boundaries.

2. **Stage 1 Review (Specification Compliance)**:
   - Check if the subagent completed all requested features and satisfied test criteria.

3. **Stage 2 Review (Code Quality & Integration)**:
   - Perform static checks, code formatting review, and merge clean changes back to the main workspace.
