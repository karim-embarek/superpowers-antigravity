# ⚡ Superpowers for Google Antigravity

An agentic skills framework & software development methodology for **Google Antigravity**, adapted from the original `obra/superpowers` repository by Jesse Vincent.

Superpowers transforms Antigravity into a disciplined, high-velocity software engineering agent that enforces **Socratic brainstorming**, **strict Test-Driven Development (TDD)**, **4-phase systematic debugging**, and **empirical runtime verification**.

---

## 🌟 Features Included

### 🧠 Collaboration & Architecture
- **`superpowers-brainstorming`**: Socratic design refinement & document creation before coding.
- **`superpowers-writing-plans`**: Breaks complex specifications into bite-sized, independently verifiable tasks.
- **`superpowers-executing-plans`**: Iterative plan execution with human checkpoints.
- **`superpowers-subagent-dev`**: Parallel subagent execution with 2-stage review (spec compliance & code quality).

### 🧪 Testing & Debugging Excellence
- **`superpowers-tdd`**: Enforces strict **RED-GREEN-REFACTOR** development cycle.
- **`superpowers-systematic-debug`**: 4-phase root cause debugging process (no symptom patching or guessing).
- **`superpowers-verification`**: Mandatory build & test execution before declaring completion.

### 🛠 Workflow & Git Management
- **`superpowers-git-worktree`**: Isolated development worktrees and clean branch management.
- **`superpowers-code-review`**: Pre-review security, performance, and spec compliance checklists.

---

## 🚀 Installation Guide

### Option 1: Global Installation (All Antigravity Projects)
To install Superpowers globally so that it is active across all your projects in Antigravity, copy or clone this repository into your user plugins directory:

```bash
mkdir -p ~/.gemini/config/plugins
cp -r superpowers-antigravity ~/.gemini/config/plugins/
# OR clone directly:
# git clone https://github.com/YOUR_USERNAME/superpowers-antigravity.append ~/.gemini/config/plugins/superpowers-antigravity
```

### Option 2: Project-Specific Installation (Local Repo)
To use Superpowers exclusively within a specific repository, place the plugin or skills directly inside `.agents/`:

```bash
# Inside your project root:
mkdir -p .agents/plugins
cp -r superpowers-antigravity .agents/plugins/
```

---

## 🔄 The Superpowers Workflow

```mermaid
graph LR
    A["Brainstorming"] --> B["Writing Plan"]
    B --> C["Worktree / Branch Setup"]
    C --> D["Test-Driven Dev (RED-GREEN)"]
    D --> E["Code Review"]
    E --> F["Empirical Verification"]
```

1. **Brainstorming**: Refines requirements into clear specs through structured questions.
2. **Writing Plans**: Converts specs into 2-5 minute actionable tasks with file paths and test steps.
3. **TDD Cycle**: Writes failing tests *first*, then minimal implementation, then refactors.
4. **Systematic Debugging**: Diagnoses failures by gathering empirical evidence and isolating root causes.
5. **Verification**: Builds, runs tests, and confirms clean execution before task completion.

---

## 📄 License
Licensed under the [MIT License](LICENSE).
Original methodology conceived by Jesse Vincent & Prime Radiant. Antigravity adaptation by the Antigravity Community.
