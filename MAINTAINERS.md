# Maintainer notes

Internal conventions for adding and updating parts. Users don't need this file.

## Source of truth

The editable design CAD for released parts lives on the CAD release drive:

```
/Volumes/Elements SE/Nori/CAD_Releases/
```

This repo holds **exports only** — both STEP and STL for every part. STEP is
what people designing against the part need; STL is what slicers eat. Never
treat the files here as the master — regenerate them from the drive copy. If
the drive copy moves, update this file.

## Adding a part

1. Put the master CAD in `CAD_Releases/` on the drive.
2. Create `<model>/<part-name>/` here (kebab-case, e.g. `a3/gripper-attachment-points/`).
   Copy `_template/README.md` in and fill it out.
3. Export STEP and STL into the folder. Name files after the folder:
   `gripper-attachment-points.step`, `gripper-attachment-points.stl`.
4. Print one. Record the settings that worked in the part README — don't
   publish untested settings.
5. Add a photo or render to `images/`.
6. List the part in the model folder's README table.

## Revising a part

- Bump the `Rev` line in the part README and add a line to its changelog.
- Old revisions aren't kept in-tree — git history and release archives cover that.

## Releases

Tag a release when a part is added or revised: tag `vYYYY.MM.DD`, with a note
per changed part. Attach a zip per model (`a3-printables.zip`, …) so users can
grab everything at once.

## What does NOT go here

Manufacturable geometry for the robot itself (structural parts, drivetrain,
anything under the legal posture in `nori_ws/urdf_release/LEGAL_HANDOFF.md`)
stays private. This repo is for parts we deliberately want people to print —
when in doubt, ask before adding.
