# Multi-tool setup
Tool: Claude
Branch: claude/project-thread-q2vxl3

Done: added `AGENTS.md`, `CLAUDE.md`, `.gitignore`, these notes, and the pull request check in `.github/workflows/ci.yml`. No app code changed.
Checks: lint, test (292) and build pass.
Not done: GitHub does not yet block merging when the check fails.
Known problem: `main` is older than Boss's local copy, which has plinth beam and partial slab code that is not on GitHub.
Next: bring the newer copy into `main` in its own pull request (Claude). No tool should start milestone 4 work before that.
