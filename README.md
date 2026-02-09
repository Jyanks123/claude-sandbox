# claude-sandbox

A personal sandbox repository for experimenting, prototyping, and testing code with Claude Code.

## What is this repo?

This is a general-purpose sandbox — a blank slate where you can try things out without worrying about breaking anything. Use it to:

- **Prototype ideas** — Spin up quick scripts, modules, or mini-projects to test a concept before committing to a real codebase.
- **Learn and experiment** — Try out new languages, libraries, or frameworks in an isolated environment.
- **Test Claude Code workflows** — Practice using Claude Code to write, debug, refactor, and commit code.
- **Run throwaway code** — Write one-off scripts, data transformations, or utilities you don't need to keep long-term.

## How to use it

### Getting started

1. Clone the repo and create a working branch:
   ```bash
   git clone <repo-url>
   cd claude-sandbox
   git checkout -b my-experiment
   ```

2. Add whatever files or projects you want — there are no restrictions on language or structure.

3. Use Claude Code to help you build, debug, or explore:
   ```
   claude "Create a Python script that does X"
   claude "Write unit tests for this function"
   claude "Explain what this code does"
   ```

### Suggested workflows

**Quick prototype**
Ask Claude Code to scaffold a small project, iterate on it, and tear it down when you're done.

**Learning a new tool**
Point Claude Code at documentation or examples and have it help you build something hands-on.

**Debugging practice**
Drop in broken code and work with Claude Code to diagnose and fix it.

### Keeping it clean

Since this is a sandbox, feel free to:
- Delete old experiments when they're no longer useful
- Use separate branches for unrelated experiments
- Reset to a clean state anytime with `git checkout main`

## Structure

There is no enforced project structure. Organize files however makes sense for what you're working on. A reasonable convention:

```
claude-sandbox/
  experiments/     # Short-lived prototypes
  scripts/         # Standalone utilities
  learning/        # Tutorials and practice code
  README.md
```

## Notes

- Nothing in this repo is production code. Treat everything as disposable.
- Commits here are for your own reference — commit messages don't need to be polished.
- If an experiment grows into something real, move it to its own dedicated repository.
