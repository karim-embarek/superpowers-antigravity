---
name: superpowers-executing-plans
description: Iterative execution of multi-step plans with batching, validation checkpoints, and progress tracking.
---

# Superpowers: Executing Plans Skill

Use this skill to execute a written implementation plan step-by-step.

## Protocol

1. **Execute Task by Task**:
   - Follow the tasks defined in the implementation plan in sequence.
   - For each task, write tests first (TDD), implement the code, and run verification.

2. **Checkpoint & Update Progress**:
   - Update the plan status after each completed task.
   - Report progress concisely to the user.

3. **Adaptability**:
   - If an unexpected error or architectural conflict arises, pause execution, update the implementation plan, and seek user input.
