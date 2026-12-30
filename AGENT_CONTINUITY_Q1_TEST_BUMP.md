# Installer: SAM, SAM_UI and SAM_Mollier pins for a 2027-Q1 test build

Internal continuity record: do not promote to `master`.

PR base: `sow/2027-Q1` (`f3a7826797d75cef406f46af8dca46afcbb658fd`). Branch: `feature/q1-test-installer-bump`.
Validated content SHA: `df41a8879d85fb63903e6a7db0bc7bcb0df407db` (the three gitlinks).

## Status

Pins moved. Waiting for PR checks, then an installer build with `publish_release=false` for the owner to test.
Not merged, tagged or published.

## Work completed (gitlinks only)

| Submodule | Old | New | Brings in |
| --- | --- | --- | --- |
| `SAM` | `3e5a1bfd95803f1b2525a59587902ce72d18ee4c` | `2aa8499ecfc2e2d81d9f25f995d06f2c8d21eae6` | SAM#250 (Q4 release), #251 (Q1 bootstrap), #252 (fall back to installed resources) |
| `SAM_UI` | `e456000e997dcac60dc47f709cc005f428fcaca3` | `6d1e769ece8f1853cee200673b15087e5ea7e859` | SAM_UI#249 (Q4 release), #250 (Q1 bootstrap), #251 (PrintRDS template), #252 (Mollier latent load and dew point) |
| `SAM_Mollier` | `7f61916adad9ad913904d18047ec6bfe835d1611` | `1457de17bb7dcd09553ea6a55818c0835ea38728` | SAM_Mollier#13 (Q4 release), #14 (Q1 bootstrap), #15 to #19 (fixes) |

## Decisions and assumptions

- The other 21 submodules stay. Their differences from `sow/2027-Q1` (checked 2026-12-30) are release merges,
  agent and record files and removed review or evidence material. `SAM_Rhino_UI` differs only in its
  `PROJECT_PROGRESS.md`.

## Validation

- `SAM` `Test` workflow on `2aa8499e`: success, 4699 of 4699 passed
  ([run 52799009966](https://github.com/SAM-BIM/SAM/actions/runs/52799009966)).
- Not verified: anything in Rhino, Grasshopper, the desktop apps or Revit.

## Open, outside this change

- `SAM_Tas` still builds `Analytical\Tas` below the Analytical folder: where `Documents\SAM\resources\Analytical`
  holds any file, the installed Tas defaults are still hidden (recorded in the SAM#252 record).

## Next step

PR checks, `installer.yml` from this branch with `publish_release=false`, owner testing. Merge and any
publication need separate owner approval.
