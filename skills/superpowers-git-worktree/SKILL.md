---
name: superpowers-git-worktree
description: Manages isolated git worktrees and development branches for feature development.
---

# Superpowers: Git Worktree Workflow Skill

Use this skill to isolate new feature development in clean git branches or worktrees.

## Commands & Guidelines

1. **Create Worktree**:
   ```bash
   git worktree add -b feature/my-feature ../worktrees/my-feature main
   ```
2. **Verify Clean Baseline**:
   - Run existing tests in the new branch to ensure a clean starting state.
3. **Clean Up**:
   - Merge or create PR when finished, then remove the worktree:
   ```bash
   git worktree remove ../worktrees/my-feature
   ```
