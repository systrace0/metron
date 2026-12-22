# Git & PR Skill

- **Branch naming:** `feat/<short-name>`, `fix/<short-name>`, `test/<short-name>`, `docs/<short-name>`
- **Commit style (Conventional Commits):**
  - `feat: add CSV frame time parser`
  - `test: add malformed log edge cases`
  - `docs: record ADR for percentile calculation`
- **Before finishing a task:** Run the test suite locally. Summarize what changed,
  what tradeoff was made, and any edge cases left open.
- **Never:** force-push, rewrite history on `main`, or delete failing tests to make CI pass.
