# Project progress: SAM_Deploy (2027-Q1)

Last updated: 2026-12-29. Active quarter: `sow/2027-Q1`. Frozen quarter: `sow/2026-Q4`.

This file starts the 2027-Q1 record. It does not repeat Q4 history: read the frozen Q4 record with `git show eec57f152e6daf03414a24309b392e88a0426320:PROJECT_PROGRESS.md`.

## Closeout: SAM_Deploy#70 (2027-Q1 bootstrap) - 2026-12-29

- **PR/status:** [SAM_Deploy#70](https://github.com/SAM-BIM/SAM_Deploy/pull/70) merged into `sow/2027-Q1` at `1698f064fd1aecb2205ad653b13f9d287274119f` on 2026-12-29, on the owner's instruction.
- **Work:** agent files restored from Q4 with 2027-Q1 references (stale Q4 wording corrected before merge), progress record started, 45 deferred internal files removed (lists in the PR). `.gitmodules` tracks `sow/2027-Q1`; gitlink pins unchanged.
- **Validation:** PR checks passed; no workflow ran on the merge.
- **Remaining gaps:** no review was posted. Removed files remain on `sow/2026-Q4`.
- **Follow-up:** keep `sow/2027-Q1` open until the end of March 2027, then release to `master` through `release/2027-Q1` without the internal agent files.

## Frozen Q4 reference

- Frozen branch: `sow/2026-Q4` at `eec57f152e6daf03414a24309b392e88a0426320`. Do not commit to it, except a post-merge docs-only closeout the owner has approved.
- Q4 release: `master` at `5a4d884cc8f959a1c85cd5b8e2d9a5f0caf23394` after [SAM-BIM/SAM_Deploy#69](https://github.com/SAM-BIM/SAM_Deploy/pull/69) (release PR, merged by the owner).

## Unfinished work carried into 2027-Q1

- No installer, tag or publication has been made for Q4. The installer is not built from `master`.
- Submodule pins still equal the Q4 tips. The bump to 2027-Q1 tips is a separate step (owner decides when).
- `.gitmodules` now tracks `sow/2027-Q1` for all 24 submodules.

## Log

- 2026-12-29: `sow/2027-Q1` created from `master`. `AGENTS.md` and `CLAUDE.md` restored from the frozen Q4 commit; quarter references updated. Deferred internal documents removed in the bootstrap PR (lists in its description).
