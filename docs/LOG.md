# Work log: CLAWEngineering

Newest first. One entry per piece of work, written in the same PR as the work:
what was done, how it was checked, and what's left. Plans live in [`STATUS.md`](STATUS.md).

## 2026-12-12 · Adopt the CLAW repo standard

- **Did:** Added `docs/STATUS.md` (this repo's hand-off), `docs/LOG.md`, the session protocol in `CLAUDE.md` and the `.claude/hooks/docs-check.sh` Stop hook, which stops a session once if it changed files but not these two docs. Added a `CLAUDE.md`. Moved `docs/portfolio-audit-2026-08.md` to `docs/archive/`.
- **Verified:** The hook was run against a scratch repo: clean tree passes, a code change without docs is stopped with the message, the second stop is let through, work plus docs passes. Links in moved files were checked with grep. `npm test`: 103 passed, 1 failed, the same on `main` (the failure is older than this change).
- **Left:** None.

## Before this log

Last change: Oct 4, 2026 (PRs #5 to #7, portfolio audit fixes). Earlier history is in git log.
