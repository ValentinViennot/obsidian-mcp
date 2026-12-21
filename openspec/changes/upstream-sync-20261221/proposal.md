# Synchronize the December upstream hardening and task-move release

## Why

Bring the maintained fork through upstream `afec640` (14 commits after
`aafb9f0`) while keeping its deployed database history, named connection
attribution, Git history tools and recoverable vault syncing.

## Scope

Merge upstream ancestry (no rebase of fork history). Reconcile the two upstream
changes the fork had already cherry-picked (#447 file permissions, #432 task
refresh) by taking upstream's identical bytes, add the new `move_task` tool to
the fork's combined contract and to its commit-on-write hooks, advance the
fork's classification epoch from 7 to 8, and regenerate only the fork's
`tools/list` oracle. There is no new migration, no new default-on setting and no
production deployment in this change.

## Impact

The MCP surface gains `move_task` (36 tools; 23 for read-only OAuth grants).
OAuth security logs and the access log carry no caller-supplied text; the
refusal sentinel and `read_note` text block are line-safe. The optional
`TEI_API_KEY` and `INDEX_EXCLUDE_CONFLICT_FILES` settings are off by default.
Dependency bumps: FastAPI 0.162.0, Authlib 1.9.12, joserfc 1.8.0.

See `docs/architecture/upstream-sync-20261221.md` for the compatibility
contract, conflict resolutions and qualification evidence. Delivery work is
tracked in Odoo card 4093.
