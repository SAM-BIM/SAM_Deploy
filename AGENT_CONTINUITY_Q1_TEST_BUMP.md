# Installer: SAM, SAM_UI and SAM_Mollier pins for a 2027-Q1 test build

Internal continuity record: do not promote to `master`.

PR base: `sow/2027-Q1` (`f3a7826797d75cef406f46af8dca46afcbb658fd`). Branch: `feature/q1-test-installer-bump`.
Validated content SHA: `c528bf93389471d0ff17a9eca9198a48c28af2cf` (four gitlinks). First test build: `df41a8879d85fb63903e6a7db0bc7bcb0df407db` (three gitlinks).

## Status

First test installer v20261230.1 (run 52802441720) tested by the owner. SAM_Tas pin added afterwards. Waiting for PR checks and a
second installer build with `publish_release=false` for the owner to test.
Not merged, tagged or published.

## Work completed (gitlinks only)

| Submodule | Old | New | Brings in |
| --- | --- | --- | --- |
| `SAM` | `3e5a1bfd95803f1b2525a59587902ce72d18ee4c` | `2aa8499ecfc2e2d81d9f25f995d06f2c8d21eae6` | SAM#250 (Q4 release), #251 (Q1 bootstrap), #252 (fall back to installed resources) |
| `SAM_UI` | `e456000e997dcac60dc47f709cc005f428fcaca3` | `6d1e769ece8f1853cee200673b15087e5ea7e859` | SAM_UI#249 (Q4 release), #250 (Q1 bootstrap), #251 (PrintRDS template), #252 (Mollier latent load and dew point) |
| `SAM_Mollier` | `7f61916adad9ad913904d18047ec6bfe835d1611` | `1457de17bb7dcd09553ea6a55818c0835ea38728` | SAM_Mollier#13 (Q4 release), #14 (Q1 bootstrap), #15 to #19 (fixes) |
| `SAM_Tas` | `3bc11ada626f9f5580cabb4326b31e0b0aa87dc7` | `251fee8279825bf5ae9e06aba94849936ca4f17f` | SAM_Tas#110 (Q4 release), #111 (Q1 bootstrap), #112 (find each default Tas file on its own) |

## Decisions and assumptions

- The other 20 submodules stay. Their differences from `sow/2027-Q1` (checked 2026-12-30) are release merges,
  agent and record files and removed review or evidence material. `SAM_Rhino_UI` differs only in its
  `PROJECT_PROGRESS.md`.

## Validation

- `SAM` `Test` workflow on `2aa8499e`: success, 4699 of 4699 passed
  ([run 52799009966](https://github.com/SAM-BIM/SAM/actions/runs/52799009966)).
- `SAM_Tas`#112: PR build passed with 2243 tests (run 52818445506).
- v20261230.1, OpenCode test report: upgrade, reinstall, Rhino 8.37 and 9.1 loading and the Internal Condition component
  passed. Saved Rhino results were checked. Mollier 10/10 is as reported, with no saved output. The isolated clean-profile
  install failed (folder redirect), so a new PC is untested.
- Not verified: SAM in Revit, a real Tas run, the changed Mollier components in Grasshopper, the Mollier grid in the app.

## Resolved during this change

- The installed Tas defaults were hidden where `Documents\SAM\resources\Analytical` held any file. Fixed by SAM_Tas#112.

## Next step

PR checks, `installer.yml` from this branch with `publish_release=false`, owner testing. Merge and any
publication need separate owner approval.
