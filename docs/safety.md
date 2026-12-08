# Safety and limitations

## What the migrator guarantees

- **Planning is read-only.** `migrate plan` and the interactive *Generate plan* step never
  change your project. They only write the plan and `residual.json`.
- **Apply only runs what's in a plan.** You can't change a project without first making a
  plan and choosing to apply it.
- **Native elements stay as they are.** PWA pages, layouts, snippets and nanoflows are
  created next to the Native ones. The Native versions are never changed or removed.
- **Existing PWA elements aren't overwritten.** If a `_PWA` page or layout already exists
  with different content, it becomes a manual finding.
- **Nothing is dropped silently.** Every element is either migrated or reported as a manual,
  unsupported or unrecognized finding, and every widget that isn't written is listed.
- **Drift is detected.** If the project changed after the plan was made, `apply` stops
  before changing anything.
- **Changes stay in scope.** Navigation changes go only to the profile recorded in the
  plan. No profile is ever created.
- **Bundled widget packages are checked.** Their checksum is verified before they're copied
  into your project.

## What it doesn't guarantee

- **No automatic rollback.** `apply` changes the `.mpr` in place. If an operation fails
  partway through, the operations before it stay applied.
- **mxcli is pre-release software.** The migrator reads and writes your project through
  mxcli, which is still in an early (alpha) stage and warns that it can damage project
  files. The migrator checks the result structurally after applying, but it **can't
  promise** that an apply will never damage a project.
- **Structural verification isn't a functional test.** A passing check means the project is
  structurally valid. It doesn't mean the PWA behaves the same as the Native app.
- **Converted styling is approximate.** Check how pages look.

## How to protect your project

1. **Use version control.** Commit before every `apply`. If something goes wrong, revert.
   The migrator warns when the project has uncommitted changes or isn't in a Git repository.
2. **Close Studio Pro** (and anything else that might write to the project) while the
   migrator runs.
3. **Review the plan** before applying it. Use `--select` to apply in small steps if you
   want to check each step.
4. **Use `--expect-plan-hash`** so you apply exactly the plan you reviewed.
5. **Apply with the same release** you planned with.
6. **Use the mxcli bundled with the release**, or the version named in the release notes.
7. **Set up MxBuild** so verification can run. See
   [Installation](installation.md#3-recommended-mxbuild-for-verification).
8. **Run a project check in Studio Pro** after every apply.

## Files the migrator writes

| File | Written by | When |
|---|---|---|
| The plan (`<project>.mpr.plan.json` by default) and `residual.json` | `plan` | Always. |
| Your `.mpr` | `apply` | Always. |
| `widgets/*.mpk` | `apply` | When migrated pluggable widgets need a Web widget package that isn't in the project yet. |
| `theme/web/_migrated-native-styles.scss` and `theme/web/main.scss` | `apply` | Only when you planned with `--convert-styles`. |

## Privacy

The migrator runs on your own machine. It reads and writes only the project you point it
at, and it doesn't send your project, plan or any other data anywhere.

Plan files and `residual.json` contain names from your model, such as modules, pages,
attributes and microflows, so treat them like any other project file before sharing them.
