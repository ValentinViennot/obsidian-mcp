# Qualification

- [x] Merge upstream `afec640` preserving ancestry; resolve 30 textual conflicts.
- [x] Take upstream's bytes for #447 and #432, which the fork had cherry-picked.
- [x] Hook `move_task` into the fork's commit-on-write attribution and test it.
- [x] Advance fork classification epoch 7 to 8; keep upstream's v1/v2/v3 fixtures unedited.
- [x] Regenerate the fork `tools/list` oracle (36 tools) and record why.
- [x] Classify the new `move_task` skip in `scripts/ci_tests.py`.
- [x] Confirm no new Alembic revision; the fork head is unchanged.
- [x] Complete the offline suite on Linux and record exact evidence.
- [ ] Complete the PostgreSQL and schema partitions (recorded in the pull request).
- [ ] Protected CI on the pull request.
- [ ] Valentin's review of the consent-page change before merge or deployment.
