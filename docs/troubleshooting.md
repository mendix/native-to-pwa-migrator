# Troubleshooting

## `mxcli` not found / cannot start mxcli

The migrator couldn't find or start mxcli. On a supported platform the release includes
mxcli, so check that you extracted the whole archive. Otherwise, do one of these:

- pass `--binary /path/to/mxcli`
- set `MXCLI_BINARY=/path/to/mxcli` (the only option in interactive mode)
- put `mxcli` on your `PATH`

On macOS, if the system blocks the bundled mxcli, see
[Installation](installation.md#1-download-the-migrator).

## Warning about the mxcli version

The mxcli you're using isn't the version this release was tested against. The migrator
still runs, but results are less reliable. Use the mxcli bundled with the release, or the
version named in the release notes.

## Warning: uncommitted changes / not a Git repository

This is a reminder, and apply continues anyway. Commit your project, or make a full copy
of it, before applying, so you can undo the changes.

The plan file and `residual.json` that `plan` writes next to your project count as
uncommitted changes too. Commit them, add them to `.gitignore`, or write them elsewhere
with `--out`.

## `plan` lists profiles and exits with code 1

You left out `--target-profile`, or the profile you named can't be selected. Choose one of
the profiles listed as selectable. Names must match exactly, including upper and lower
case. Offline and Native profiles can't be chosen, and the migrator doesn't create
profiles. If you need a new Web profile, add it in Studio Pro first.

## `plan` refuses `--target-layout`

The layout must exist, the name must match exactly (`Module.Layout`), and it must be a Web
layout, not a Native one. The error lists the Web layouts in your project.

## `plan` refuses the mapping file

Run `migrate mappings validate <file>` to see what's wrong. Common causes:
`catalogVersion` isn't `1`, a widget ID appears twice, a `target` is missing or not allowed
for the strategy, or the file maps the barcode scanner or notifications widget to something
other than `manual`.

## `apply` exits with code 2: plan invalid

The plan file is damaged, was edited by hand, or comes from a version of the migrator that
doesn't match. Generate a new plan with the same migrator version you apply with.

## `apply` exits with code 3

One of these:

- **The project changed after the plan was made.** For example, you edited it in Studio Pro
  or ran another apply.
- **The plan file doesn't match `--expect-plan-hash`.**
- **The plan was made by a different build of the migrator.**

Run `migrate plan` again, review the new plan, and apply that one.

## `apply` exits with code 4

Read the report:

- **An operation failed.** Operations before it may already be applied. Operations marked
  `project MODIFIED, not rolled back` changed the project before failing. Check the project
  in Studio Pro or with `git diff`, and revert if you need to.
- **An operation was skipped.** An operation it depends on wasn't selected or didn't
  succeed. With `--select`, include the page's `create-pwa-page`, `create-pwa-layout` and
  `install-widget-package` operations too.
- **Verification: failed.** The project check found errors, listed with Mendix error codes.
  Fix them in Studio Pro, or revert and report the problem.
- **Verification: unsupported.** The check couldn't run, usually because MxBuild (`mx`)
  wasn't found. Pass `--mxbuild-path /path/to/mx`, or install the matching Studio Pro
  version. Your changes were still applied, so check the project in Studio Pro.

## The generated stylesheet wasn't updated

`theme/web/_migrated-native-styles.scss` was edited by hand, so apply left it unchanged.
Move your edits to another stylesheet, or delete the file, and apply again. If the error
says `theme/web/main.scss` doesn't exist, your project has no Web theme entry point. Add
one in Studio Pro first.

## A PWA page wasn't created

The plan explains why. Common reasons:

- none of the page's widgets can be written. Plan with `--accept-empty-pages` to create it
  anyway.
- two Native pages would get the same PWA name. Rename one.
- the module has no module roles.
- a different `_PWA` page already exists.

## "Interactive mode requires a terminal (TTY)"

You ran `migrate` with no arguments somewhere without an interactive terminal, such as CI
or a pipe. Use `migrate plan` / `migrate apply` there instead.

## Many unrecognized, manual or unsupported findings

That's expected for pages that use widgets outside the supported set. See
[What gets migrated](what-gets-migrated.md) and
[Finishing the migration](finishing-the-migration.md). Unsupported widgets are replaced by
placeholder containers, so you can find them on the PWA pages and rebuild them by hand.

## Still stuck?

Open an issue in this repository. Include the migrator version, your operating system and
Mendix version, the command you ran and its full output. Remove anything confidential first.
