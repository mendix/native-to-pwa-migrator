# Command reference

```
migrate plan  <project-path> --target-profile <name> [--target-layout <Module.Layout>]
              [--map-styling exact] [--convert-styles] [--mappings <file>]
              [--no-install-widgets] [--accept-empty-pages] [--out <plan-file>]
              [--binary <path>]
migrate apply <project-path> <plan-file> (--all | --select <op-id,...>)
              [--expect-plan-hash <hash>] [--allow-tool-change]
              [--binary <path>] [--mxbuild-path <path>]
migrate mappings list [--mappings <file>]
migrate mappings validate <file>
migrate                      # interactive mode
```

`<project-path>` is the path to your project's `.mpr` file. Unknown options are rejected,
so a typo can't silently turn a check off.

## `migrate plan`

Analyzes the project and writes a migration plan. **It never changes the project.**

| Option | Required | Description |
|---|---|---|
| `--target-profile <name>` | Yes | The existing Web navigation profile (Responsive, Phone or Tablet) to migrate navigation into. The name must match exactly. It is never chosen for you. Leave it out to list the project's profiles and whether each can be selected. |
| `--target-layout <Module.Layout>` | No | The existing Web layout the PWA pages are based on. Default: `Atlas_Core.Atlas_Default`. For each Native layout your pages use, the migrator generates a `<Layout>_PWA` Web layout built on this one. Pages use this layout directly only when a layout can't be generated. A Native layout is refused. |
| `--map-styling exact` | No | Carry over the Native design properties whose look is identical on Web. Off by default. See [Styling](styling.md). |
| `--convert-styles` | No | Convert the remaining Native styling to generated CSS in `theme/web/_migrated-native-styles.scss`. Approximate. Off by default. See [Styling](styling.md). |
| `--mappings <file>` | No | A pluggable widget mapping file that adds, changes or turns off mappings. See [Pluggable widget mappings](pluggable-widget-mappings.md). |
| `--no-install-widgets` | No | Don't plan any installation of Web widget packages (`.mpk`). Pluggable widgets whose Web widget isn't in your project yet become manual findings. |
| `--accept-empty-pages` | No | Create a PWA page even when none of the source page's widgets can be written. Without this option, such a page isn't created, and the plan says why. With it, the page is created and the plan lists every widget that was lost. |
| `--out <plan-file>` | No | Where to write the plan. Default: `<project-path>.plan.json`. It refuses to overwrite a Mendix project file (`.mpr`, `.mpk`, `.mxcli`) or an existing file that isn't a migration plan. |
| `--binary <path>` | No | Path to mxcli. Default: `MXCLI_BINARY`, then the bundled mxcli, then `mxcli` on your `PATH`. |

### Output

The summary printed to the terminal contains:

- where the plan was written, and its **plan hash**
- the destination navigation profile and the target Web layout
- the styling options in use, if any
- the number of findings in each classification, and the number of unrecognized elements
- **page fidelity**: for each page, how many of its widgets will be written to the PWA page,
  and every widget that won't be, with the reason
- every manual and unsupported finding, with its steps
- where `residual.json` was written, and how many items it has

### Files written

| File | Contents |
|---|---|
| The plan (`<project-path>.plan.json` by default) | Every finding and operation. This is what `apply` runs. |
| `residual.json`, in the same folder as the plan | A work list of everything that isn't migrated automatically. It's overwritten on every run. See [Finishing the migration](finishing-the-migration.md). |

By default both files land in your project folder, so Git shows them as untracked files.
Either commit them, add them to `.gitignore`, or use `--out` to write them somewhere else.
Otherwise `apply` warns about uncommitted changes.

A plan with only manual or unsupported findings still counts as a successful run, and
exits with `0`.

## `migrate apply`

Runs the automatic operations from a plan file against the project, then verifies the
result and prints a report.

| Option | Required | Description |
|---|---|---|
| `<plan-file>` | Yes | A plan file written by `migrate plan`. |
| `--all` | One of these two | Apply every automatic operation in the plan. |
| `--select <op-id,...>` | One of these two | Apply only the listed operations. Use the `id` values from the plan file, separated by commas. Unknown IDs are rejected. |
| `--expect-plan-hash <hash>` | No | Stop without changing anything if the plan file's hash doesn't match this value. This makes sure you apply exactly the plan you reviewed. |
| `--allow-tool-change` | No | Apply a plan even though it was made by a different build of the migrator. Not recommended. Make a new plan instead. |
| `--binary <path>` | No | Path to mxcli. |
| `--mxbuild-path <path>` | No | Path to MxBuild (`mx`), used by the structural verification step. |

Pass exactly one of `--all` or `--select`. Passing neither, or both, is a usage error.

`apply` always writes to the navigation profile recorded in the plan.
`--target-profile` isn't accepted here. To use a different profile, make a new plan.

### Checks before applying

| Check | Behavior |
|---|---|
| Project has uncommitted changes, or isn't in a Git repository | **Warning** only. Apply continues. |
| mxcli version differs from the tested version | **Warning** only. Apply continues. |
| Plan file isn't valid | **Stops** with exit code `2`. |
| Plan hash differs from `--expect-plan-hash` | **Stops** with exit code `3`. |
| Plan was made by a different build of the migrator | **Stops** with exit code `3`, unless `--allow-tool-change` is given. (See the [known issues](../release-notes/0.1.0-beta.1.md#known-issues).) |
| Project changed since the plan was made | **Stops** with exit code `3`. |
| The installed mxcli can't run an operation | That operation is reported as failed. It's never silently skipped. |

### While applying

- Operations run one at a time, in plan order.
- An operation whose dependency wasn't selected or didn't succeed is **skipped**.
- If an operation fails, independent operations still run. There is no rollback. A failed
  operation that had already changed the project is marked `project MODIFIED, not rolled back`.
- Web widget packages are copied from the release into your project's `widgets/` folder,
  after their checksum is checked. A package that's already there is left alone.
- With `--convert-styles`, `theme/web/_migrated-native-styles.scss` is (re)generated and
  imported from `theme/web/main.scss`. If you edited the generated file by hand, apply leaves
  it alone and reports a failure. Move your edits to another stylesheet.

### Verification

After the operations run, the migrator runs a structural project check through mxcli
(`mxcli docker check`, which uses MxBuild). The result is **passed**, **failed** (with the
Mendix error codes), or **unsupported** (the check couldn't run, usually because MxBuild
wasn't found).

## `migrate mappings`

Shows or checks the pluggable widget mapping catalog. See
[Pluggable widget mappings](pluggable-widget-mappings.md).

| Command | Description |
|---|---|
| `migrate mappings list` | Print the built-in catalog: one row per Native widget with its strategy, Web target, source (`builtin` or `customer`) and status. |
| `migrate mappings list --mappings <file>` | Print the catalog with your mapping file merged in. |
| `migrate mappings validate <file>` | Check a mapping file and print the resulting catalog hash. Exits with `1` if the file isn't valid. |

## Environment variables

| Variable | Description |
|---|---|
| `MXCLI_BINARY` | Path to the mxcli executable. Used by command mode and interactive mode. In command mode, `--binary` takes precedence. |

## Exit codes

| Code | Meaning | What to do |
|---|---|---|
| `0` | Success. | For `apply`, review the report and continue in Studio Pro. |
| `1` | Usage error: bad or missing arguments, an unknown option, no selectable `--target-profile`, an invalid `--target-layout`, or an invalid mapping file. | Check the command. Run `plan` without `--target-profile` to list the profiles. |
| `2` | The plan file isn't valid. | Generate a new plan with `migrate plan`. Don't edit plan files by hand. |
| `3` | Drift: the project changed since the plan was made, the plan doesn't match `--expect-plan-hash`, or the plan was made by a different build of the migrator. | Don't just retry. Generate a new plan and review it again. |
| `4` | An operation failed or was skipped, or verification came back **failed** or **unsupported**. | Read the report. Some changes may already be applied, so check the project in Studio Pro or with `git diff`. |

Each failure type has its own code, so you can tell them apart in scripts. An unexpected
error, such as mxcli failing to start, ends with an error message and a non-zero exit code
that isn't one of the codes above.
