# QCE rules for AI coding tools

These rules are for every tool that edits this repo: Claude, OpenCode, Antigravity.
This repo is public. Never commit passwords, API keys or client data.

## The app

Bar bending schedule (BBS) web app for footings, columns and beams, with 2D drawings and a 3D view.
React, TypeScript, Vite, Zustand, Three.js. Progress: `docs/PROGRESS_TRACKER.md`.

| Folder | What it does | Who may change it |
|---|---|---|
| `src/engine/` | Steel calculations and input limits | Claude only |
| `src/geometry/` | Shapes shared by the 2D drawings and 3D view | Claude only |
| `src/store/` | App state, saved projects, migrations | Claude only |
| `src/utils/units.ts` | Unit conversion used by the engine | Claude only |
| `src/components/`, `src/styles/` | Screens and styling | Any tool |
| `src/tests/`, `src/__tests__/` | Tests | Any tool may add tests |

If your task needs a "Claude only" file and you are another tool, stop, and write what is needed in the handoff note.

## Commands

```
npm ci          # install
npm run dev     # run the app
npm run lint
npm test
npm run build   # also checks types
```

## Every task

1. Start from the latest `main` on a new branch: `claude/<task>`, `opencode/<task>` or `antigravity/<task>`.
2. Read the newest notes in `docs/handoff/`, and check open pull requests. Do not edit files that another open branch is changing.
3. Do one small task. Do not refactor or reformat unrelated code.
4. Run lint, test and build. All three must pass.
5. Add a handoff note (see `docs/handoff/README.md`) and open a pull request. Never push to `main`.

## Do not break these

- A wrong steel quantity is a safety and money problem. Never change a formula, default value or rounding rule unless the task asks for exactly that.
- Never edit, skip or delete an existing test to make it pass. Golden test numbers and the files in `reference/` change only when Boss approves it.
- Calculations belong in `src/engine/`, not in components. The engine has no React, no DOM and no randomness.
- Engine units: lengths in decimal feet; bar diameter, spacing and cover in inches; weight in lb.
- 2D and 3D must both use `src/geometry/`, so that they always match.
- If the shape of saved data changes, increase `SCHEMA_VERSION`, and add a migration and a test, so that old projects still open.
- Ask before adding a package.
