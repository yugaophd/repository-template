# Repository instructions

Read [`context.md`](context.md) at the start of a working session. Use the [README](README.md) for setup and run commands and the [Python style guide](PYTHON_STYLE.md) for Python conventions.

## Analysis and validation

- Use descriptive VS Code `# %%` cells for interactive Python analysis. Keep settings near the top and make the cells runnable without required command-line flags.
- Preserve command-line entry points for batch workflows. Keep file paths configurable and use project-relative defaults where possible.
- Use the documented environment and run a focused check with small inputs when available. Follow the project's compute guidance for larger runs.
- Keep unrelated worktree changes intact.

## Session handoff

Update [`context.md`](context.md) after each working session and before leaving a long-running job unattended. Record the current focus, decisions, reproducible commands, output locations, verification, and next steps.
