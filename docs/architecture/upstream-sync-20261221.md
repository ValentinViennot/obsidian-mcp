# Upstream synchronization, 21 December 2026

This integration merges upstream `afec640ce061626cec278bfe84248e3e8f5475a0`
into fork `e8d49cd7a67c5a1deb4c2674b59e32ce6e0db303`, preserving merge
ancestry (merge, never rebase, as `docs/operations/rebase-on-upstream.md`
prescribes). The merge base was `aafb9f024431`, the upstream tip of the
12 November synchronization. Before the merge the fork was 105 commits ahead of
and 14 behind upstream; the merge brings the behind count to 0.

## What upstream brings (14 commits)

| Area | Upstream | Effect for the fork |
| --- | --- | --- |
| `move_task` | #454 (#430) | One new write tool: moves a top-level task and its block between notes or sections. Tool count 35 → 36; read-only OAuth grants still list 23. |
| Refusal sentinel | #461 (#442 A) | `MCP-REFUSAL` and the `read_note` text block are line-safe. |
| OAuth logs | #460 (#456) | No caller-supplied text in `*_submitted` log fields, routes or the access log. |
| Dependencies | #438, #459 | FastAPI 0.141.1 → 0.162.0, Authlib 1.9.2 → 1.9.12, joserfc 1.7.7 → 1.8.0. |
| TEI | #441 (#426) | Optional `TEI_API_KEY` for a TEI started with `--api-key`. Off unless set. |
| Conflict copies | #443 (#392) | Optional `INDEX_EXCLUDE_CONFLICT_FILES` (default false). |
| Consent page | #446 (#445) | Selected access-level title is readable on the light theme. |
| Task refresh | #444 (#432) | Already carried by the fork (`caaeb91`); reconciled. |
| File permissions | #448 (#447) | Already carried by the fork (`0942bdf`); reconciled. |
| CI and tests | #457, #458 | Action pinning, nested-mount test fix; see below. |
| Small fixes, docs | #440, #437 | Surrogate paths in telemetry, search-eval recipe, pgvector advisory. |

There is no new Alembic revision. The fork's head is unchanged and the
append-only fork history (045–047 over 044) is intact.

## Conflicts and resolutions

Thirty files conflicted textually. Rule 1 of the procedure applied: upstream's
version in upstream-owned files, the fork's hooks re-applied on top.

* **#447 and #432 (openspec and doc files, plus tests).** The fork had
  cherry-picked both with upstream's own text. The conflicts were whitespace
  and trailing-newline differences plus upstream's later additions; upstream's
  bytes were taken. `src/services/vault_fs.py`, `task_index.py` and
  `task_write.py` are byte-identical to upstream after the merge.
* **Tool-count tests (eight files).** Upstream asserts 33 tools; the fork's
  contract is 36 (its 35 plus `move_task`). The fork's number was kept and
  raised by one, never replaced by upstream's.
* **`tools_list_full_*.json` oracle.** The fork's `tools_list_full_fork.json`
  was regenerated with the repository's documented command and differs from the
  previous file by exactly one added entry, `move_task`. Upstream's v1, v2 and
  v3 fixtures are untouched; `test_v2_derives_from_v3` still proves v3 minus
  `move_task` equals v2. Upstream's new `test_refusal_sentinel_line_safe.py`
  compared `read_note`'s output schema to upstream's v3, which cannot hold for
  the fork (relationship context fields); it now reads the fork oracle.
* **`CLASS_MAPPING_VERSION`.** Upstream's `move_task` bumps its mapping 6 → 7.
  The fork's deployed epoch is already 7 for a different tool set, so reusing 7
  would let counters from two classifications mix. The fork moves 7 → 8.
  `make concurrency-report` evidence gathered before the upgrade does not carry
  over; the default mode is `shadow`, so no request is refused or delayed.
* **`ci.yml`.** The fork's single partitioned workflow was kept. Upstream's
  SHA-pinning of third-party actions (#457) targets a different job layout and
  was not carried; that is a deliberate gap, not an oversight.
* **Secret history scan.** The scan flags one upstream fixture, the RFC 6455
  sample WebSocket nonce (base64 of "the sample nonce") in
  `tests/test_issue_456_no_caller_text.py`. It was reviewed and baselined by its
  exact fingerprint in `.gitleaksignore`; no rule or path exemption was added.
* **Docs.** CLAUDE.md, README.md, DEPLOYMENT.md and the architecture notes
  combine both sides; counts say 36 tools and fork epoch 8. The pgvector
  advisory keeps the fork's image tag `pgvector/pgvector:pg16-bookworm`.

## Fork behavior that needed a change

`move_task` was the "sixth write path" that `rebase-on-upstream.md` warns
about: it publishes two notes and upstream's code does not know about commit on
write. Without a change it would have produced no Git commit and no named
attribution. `src/mcp_server/tools.py` now records the destination
immediately after it is published, and the source after its removal is
published, both before any index refresh, as every other write path does. A
partial move (destination written, source not) therefore still commits the
destination under the caller's connection name. Dry runs record nothing.
`tests/test_task_tools_e2e.py::test_move_task_preserves_named_git_attribution`
proves one commit, the named author, both files, `Tool: move_task`, a clean
worktree, and no commit for a dry run.

`scripts/ci_tests.py` allows exactly one more offline skip, the `move_task`
case of `test_issue_88_root_confirmed_before_publish`, for the reason upstream
gives for `move_note` (it publishes more than once; covered by its own tests).

## Divergence check

`git diff --stat upstream/main -- src/` before the merge: 54 files, +8,595 /
−2,841. After: 44 files, +8,513 / −348. The fork's source divergence shrank;
the medium-risk set in the procedure document is unchanged.

## Migrations, risks and rollback

* **Migrations:** none. `alembic heads` is a single head; a restored copy is
  not needed for this change because no schema or stored data changes.
* **Runtime risk:** FastAPI jumps 21 minor versions. The documented trap is the
  omitted `bool` form field, which upstream guards with a test that passes
  here. Ordinary panel pages and the consent flow were exercised (below).
* **New settings** `TEI_API_KEY` and `INDEX_EXCLUDE_CONFLICT_FILES` are off by
  default; the fork keeps Ollama selected. No re-embedding, no re-derivation.
* **Rollback:** an image rollback to the previous digest is sufficient because
  nothing in the database changed. The classification epoch moves back to 7;
  concurrency evidence is windowed and in `shadow` mode only observed.
* The `move_task` tool needs the write permission and is hidden from read-only
  OAuth grants; connectors see it the next time they list tools.

## Qualification

Observed on 21 December 2026, in the repository's Linux test image (Python
3.12, unprivileged user) against a disposable `pgvector/pgvector:pg16`:

* Offline suite, `scripts/test-in-docker.sh`: 11,710 passed, 1,789 skipped, one
  failure that is environmental: `test_search_eval.py::test_fixture_pipeline_matches_expected_report`
  needs a readable `.git`, which a bind-mounted linked worktree does not have in
  the container. The module passes (75 of 75) from a plain checkout.
* Schema suite (`tests/integration/test_schema_check.py`): 450 of 450. Three
  cases timed out on a connect while three other suites loaded the same
  database host and passed on their own rerun.
* PostgreSQL partition (`tests/integration` and `tests/test_fts_integration.py`):
  1,280 passed; the failures and errors were the missing `psql` and `make` in
  the image and one connect timeout under load. Those modules, plus the backup
  and search-eval recipe tests, passed in a rerun with both tools installed
  (64 of 64). Eighteen skips need Docker Compose or an external vault or RSS run.
* Gates run by hand: OpenSpec `validate --specs --strict` (46 of 46),
  `pip-audit -r requirements.txt` (no known vulnerabilities), Compose `config`
  for the base file and both overrides, the secret history scan (clean after
  the baseline entry above). The vault-leak checker skipped for lack of the
  owner's private denylist.
* The consent page was exercised in the real application; see
  `docs/qa/upstream-sync-20261221/README.md`.

Protected CI on the pull request is the complete gate. Docker image build,
Trivy and the image smoke run there, not here. No production data, backup or
deployment is involved.
