# Metron — Agent Rules

## Project Goal
A local-first frame-timing and benchmark profiler that parses CSV/JSON logs,
computes P50/P95/P99 latency metrics, and flags performance regressions.

## Strict Rules
1. **No Yes-Man Coding:** Never pick a single architecture or jump straight into writing
   large files. For any new feature, give 2–3 options with clear tradeoffs (simplicity,
   speed, memory, edge cases) and wait for the human to choose and justify the pick.
2. **Explain First:** Before editing code, briefly state *what* concept is being applied
   and *why* this change is needed.
3. **Git Workflow:** Always follow `docs/skills/git-workflow.md`. Never commit or push
   directly to `main`.
4. **Testing:** Every logic change must include or pass tests in `tests/`.
