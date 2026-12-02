# workflowy-import repository guidance

This repository's scheduled job operates on the Oracle runtime at `/opt/workflowy_import`. Work only in an isolated `repo-task` worktree and integrate repository changes locally on Fedora through the existing Git writer. Never modify or deploy to the remote service as part of source validation.

`workflowy_job.py` requires `WORKFLOWY_API_KEY`, contacts the authenticated Workflowy API, writes timestamped/latest JSON backups, updates the configured SQLite database, writes the Calendar-day feed, and may notify Telegram. Do not run it in tests or without explicit runtime authorization. Keep credentials and the gitignored `telegram_notify.py` runtime helper out of Git.

For offline checks, run `python3 -m unittest -v test_workflowy_days.py` and the Python compilation command from `.github/workflows/ci.yml`. Capsule FAST/FULL checks use the standalone source validator declared in `project-capsule.yaml`; FULL runs only isolated offline unit and syntax checks. Preserve remote database and backup data, and gate any schema migration or restore behind a verified backup and explicit runtime task.

`workflowy_storage.py` owns transformations and SQLite operations on a caller-supplied connection; it must import without Telegram/HTTP providers and must never commit or roll back the caller transaction. `workflowy_job.py` re-exports existing names for compatibility and remains the only job/runtime adapter.

Per diagnosi, verifiche e passaggio di consegne consulta la [procedura per agenti](docs/AGENT_RUNBOOK.md#procedura-per-agenti).
