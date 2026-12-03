# Agent Rules — KahfStudio

Follow these mandatory rules for every code, configuration, schema, or documentation change in this repository.

## 1. Documentation & Codebase Map Sync (After Every Change)

Before finishing any task that modifies files, features, routes, schema, or dependencies:

1. **Update Documentation (`documentation/`)**:
   - Update `documentation/About Project.md` if architecture, pipeline stages, tech stack, or core capabilities changed.
   - Update `documentation/Backlog.md` to reflect completed (`[x]`) or newly added (`[ ]`) sprint and backlog items.
   - Update `documentation/DB Structure.md` whenever database tables, columns, relations, or queries change.
   - Append a dated entry to `documentation/ChangeLog.MD` summarizing what changed and why.
2. **Regenerate Codebase Map**:
   - Update `documentation/Codebase Map.md` so its directory tree, module summaries, exported symbols, API matrix, data/event flows, and known issues remain 100% synchronized with the live codebase.
   - Any AI or engineer reading only `documentation/Codebase Map.md` must be able to understand the full system context, locate bugs, and propose changes without needing the raw source files.

## 2. Git Commit & Push Workflow

After completing changes and updating documentation + `documentation/Codebase Map.md`:

1. Verify `.env`, `.env.local`, and secret credentials are never staged or committed.
2. Stage changes, commit, and push to the active remote branch (`git push`).
3. **Commit Message Format (Strict)**:
   - Write natural, plain, human-sounding commit messages of **2 to 5 words** only.
   - Good examples: `login and registration`, `update audio player controls`, `add location news filter`, `merge architecture into about`.
   - **NEVER** use AI footprints or conventional-commit prefixes such as `feat`, `fix`, `chore`, `docs`, `refactor`, `style`, `test`, `build`, `ci`, `perf`, `wip`, parenthesized scopes like `(api)`, or colons (`:`).
