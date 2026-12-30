# Project progress: SAM_Deploy (2027-Q1)

Last updated: 2026-12-30. Active quarter: `sow/2027-Q1`. Frozen quarter: `sow/2026-Q4`.

This file starts the 2027-Q1 record. It does not repeat Q4 history: read the frozen Q4 record with `git show eec57f152e6daf03414a24309b392e88a0426320:PROJECT_PROGRESS.md`.

## Release v20261230.2 (final 2026-Q4 release) - 2026-12-30

- **Published** on the owner's instruction: [v20261230.2](https://github.com/SAM-BIM/SAM_Deploy/releases/tag/v20261230.2), marked Latest. Tag at `eedc681e59d9c0a15a084897508cacb5032ee108` on `sow/2027-Q1`.
- **File:** the exact tested `SAM_Install_v20261230.2.exe` from run 52821193848 (built from `e3c3c4e1`), not rebuilt. SHA-256 `b3265667bdd8faa775570516e9696ea4104c296e799b0a40bb3ed2abf427db8b`, confirmed on GitHub. No workflow ran on the tag.
- **Not tested, stated in the release notes:** Revit, a brand-new PC, `PrintRDS` with a physical printer. Unsigned.
- **Open:** `master` does not contain the released pins or the NetOffice installer change. A build from `master` would bring the fixed faults back until they are promoted (owner decision).

## Closeout: SAM_Deploy#72 (2027-Q1 pins for the test installer) - 2026-12-30

- **PR/status:** [SAM_Deploy#72](https://github.com/SAM-BIM/SAM_Deploy/pull/72) merged into `sow/2027-Q1` at `a2eebcd2cdfe43be0e92e7ff2700cc3b2e3bc912` on the owner's instruction. Final head `642808e3c7911dcf18464329fefea5994d6fbe1f` (test record only); installer built and tested from `e3c3c4e1d0a08446a45db0c67ae254bd752ac4ad`.
- **Work:** pins moved: `SAM` `2aa8499e`, `SAM_UI` `6d1e769e`, `SAM_Mollier` `1457de17`, `SAM_Tas` `251fee82`. These close the Grasshopper loading error and the missing `PrintRDS` template listed under #71, and the hidden Tas default files.
- **Validation:** PR check passed at the final head. Unpublished build `v20261230.2` ([run 52821193848](https://github.com/SAM-BIM/SAM_Deploy/actions/runs/52821193848)) passed; every test that can run on the owner's machine passed. Details: `AGENT_CONTINUITY_Q1_TEST_BUMP.md`.
- **Not tested:** Revit, a brand-new PC, `PrintRDS` with a physical printer. The installer is unsigned.
- **Next:** published as v20261230.2 (see the release entry above). Promotion to `master` is still open.

## Closeout: SAM_Deploy#71 (Rhino 9 plug-in load failure) - 2026-12-30

- **PR/status:** [SAM_Deploy#71](https://github.com/SAM-BIM/SAM_Deploy/pull/71) merged into `sow/2027-Q1` at `8daf222fb88dcd95224f78c074d68c25aaa835cf` on the owner's instruction, after SAM_Rhino_UI#18. Tested head `1abde1161a805e298591c9c17a2e7c37101fee89`. Fix branch deleted.
- **Work:** `SAM_Rhino_UI` pin moved to `06bd6787` (supersedes "pins equal the Q4 tips" for this submodule only); upgrade removes the old NetOffice files from the Rhino package folders; the build fails if they are packaged again.
- **Files:** `.github/workflows/installer.yml`, `SAM_Installer/Build_Installer.iss`, `SAM_Rhino_UI` gitlink, `AGENT_CONTINUITY_RHINO9_NETOFFICE_Q1.md`.
- **Validation:** PR check passed. Unpublished build `v20261229.2` from the PR head ([run 52628228433](https://github.com/SAM-BIM/SAM_Deploy/actions/runs/52628228433)) passed, release job skipped. Tester report: clean install, uninstall and upgrade passed; both Rhino plug-ins load in Rhino 9.1 and 8.37; installer unsigned. Revit not tested.
- **Open before publishing:** on the test machine Grasshopper shows a loading error for `SAMAnalyticalCreateInternalConditionByProfiles` (`NullReferenceException`). Likely cause, not yet reproduced: `Documents\SAM\resources\Analytical` exists without the default libraries, and SAM then does not fall back to the installed copies. A stale folder there also hid the `PrintRDS` template.
- **Next:** fix that in `SAM`, rebuild and retest; then promote both changes to `master`. Publishing needs owner approval. No tag or release exists for these builds.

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

- The Q4 installer is published as v20261230.2 from `sow/2027-Q1` content, not from `master`.
- `SAM`, `SAM_UI`, `SAM_Mollier`, `SAM_Tas` (#72) and `SAM_Rhino_UI` (#71) are pinned to 2027-Q1 commits. The other submodule pins still equal the Q4 tips.
- `.gitmodules` now tracks `sow/2027-Q1` for all 24 submodules.

## Log

- 2026-12-29: `sow/2027-Q1` created from `master`. `AGENTS.md` and `CLAUDE.md` restored from the frozen Q4 commit; quarter references updated. Deferred internal documents removed in the bootstrap PR (lists in its description).
