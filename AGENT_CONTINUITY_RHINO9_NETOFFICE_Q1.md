# Installer: Rhino 9 plug-in load failure (NetOffice)

Internal continuity record: do not promote to `master`.

PR base: `sow/2027-Q1`. Depends on SAM-BIM/SAM_Rhino_UI#18.

## Status
Implemented; installer build not yet run. Awaiting checks and owner review.

## Work completed
- `Build_Installer.iss`: `[InstallDelete]` removes `NetOffice`, `ExcelApi`, `OfficeApi`, `VBIDEApi` from
  `packages\8.0` and `packages\9.0\SAM\1.0.0`, because Inno Setup does not remove files that left the payload.
- `installer.yml`: the Rhino package staging step fails if any of the four is present.
- `SAM_Rhino_UI` pin `83016ad70713aa0402feeab7fbbeb8875d769e51` -> `06bd678748032cffa62f4fbbe35529811f3f0423`
  (#18 head; code tested at `c17ebfe2`). Between the two, only the two project files and internal documents differ.

## Decisions and assumptions
Copies in `%APPDATA%\SAM` are kept: Grasshopper Excel components use them.

## Validation
- Rhino-side fix verified locally, see the #18 record.
- Not verified: the `.iss` change (no Inno Setup on the authoring machine) and the new workflow assertion.
  Both need an installer build with `publish_release=false`, which needs owner approval.

## Next step
Merge SAM_Rhino_UI#18 with a merge commit, run the installer build from this branch, test it in Rhino 9
(clear `%LOCALAPPDATA%\McNeel\Rhinoceros\9.0\compat_cache_netcore` if the same `.rhp` was tried before),
then merge. A release needs both changes on `master` and owner approval.
