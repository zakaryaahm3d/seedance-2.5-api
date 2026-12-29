# Autonomous progress

## Current status
- Working branch: `zakaryaahm3d/continuous-innovations-3`, started from `-2` (2c09168).
- **Do not add to** `-2` (`refs/pull/11/head`), `zakaryaahm3d/continuous-innovations` (`refs/pull/10/head`) or `feat/seedance-tooling` (`refs/pull/9/head`).
- If an upstream PR ref points at the head of `-3`, start a `-4` branch from it.
- Last full run: 46 tests passed; `check_drift.py --live` in step.
- Empty runs in a row: 0 (the schedule turns off at 3).
- Slip on the first scheduled run: `refs/pull/11/head` appeared at d373e3a, and the tracking commit 2c09168 was then pushed to `-2`, so that pull request holds it too. Check the refs and push as separate steps.

## How to resume
1. Read this file, `CONTRIBUTION_REGISTRY.md` and `NEXT_TASKS.md`.
2. `git ls-remote https://github.com/imagine-art/seedance-2.5-api` and look for new PRs. If one has this branch's commit as its head, start a new branch instead of adding to it.
3. `python -m unittest discover -s tests` and `python tools/check_drift.py --live`.

## Preparing pull requests
These tracking files and `CONTRIBUTION_REPORTS/` are for this fork. Leave their commits out of pull requests: cherry-pick the contribution commits (each report lists them and what they depend on).

## Last completed
C-012, keyframe upload folder (first scheduled run; also C-011).

## Current task
None.

## Next
See `NEXT_TASKS.md`.

## Blockers
- No API key, so nothing paid has been run.
- Upstream issues and PR details cannot be read; scheduled runs have git access to upstream but no API access.
- Commits are signed with the cloud environment's key, so GitHub shows "Unverified".

## Schedule
A daily task, "Seedance fork contributions", runs at 02:37 Asia/Karachi (first run 2026-12-31). It builds at most two contributions per run and turns itself off after three runs in a row with nothing worth building.

## History
| When (PKT) | Done |
|---|---|
| 2026-12-30 early | C-001 to C-006 on `feat/seedance-tooling` |
| 2026-12-30 | C-007 to C-009 on the continuous branch; tracking files added |
| 2026-12-30 | C-010; scheduled task blocked |
| 2026-12-30 | Daily task approved by the owner and created |
| 2026-12-30 | First scheduled run: C-011 and C-012 on `zakaryaahm3d/continuous-innovations-2` |
| 2026-12-30 | `pull/11` appeared on `-2` during the run; moved to `-3` |
