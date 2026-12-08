# Interactive mode

Run `migrate` without arguments to start a guided terminal interface:

```sh
migrate
```

Interactive mode only works in a real terminal (a TTY). It doesn't work in CI or when its
output is piped. For those, use [command mode](cli-reference.md) instead.

It uses the same migration engine as `migrate plan` and `migrate apply`, and follows the
same rule: **a plan is always made, and shown to you, before anything is applied.**

## Before you start

Interactive mode doesn't accept a `--binary` option. It uses the `MXCLI_BINARY`
environment variable if you set it, then the mxcli bundled with the release, then `mxcli`
on your `PATH`. See [Installation](installation.md#2-mxcli).

Commit your project to version control first, just as you would in command mode.

## Keys

| Key | Action |
|---|---|
| `↑` / `↓` | Move through a menu |
| `Enter` | Select |
| `Space` | Turn an option on or off (on the plan options screen) |
| `Esc` | Go back, or cancel |
| `q` / `Ctrl+C` | Quit from the main menu |

## Main menu

```
╭────────────────────────────────────────────────╮
│ Native → PWA Migrator                          │
│ Project: No project selected                   │
│ Plan: not generated                            │
│ ────────────────────────────────────────────── │
│ ❯ Select project                               │
│   Generate plan                                │
│   View plan                                    │
│   Apply migration                              │
│   Exit                                         │
╰────────────────────────────────────────────────╯
```

1. **Select project**: type the path to your project's `.mpr` file and press `Enter`.
2. **Generate plan**:
   1. Pick the destination Web navigation profile from the list. Profiles that can't be
      selected show the reason. Nothing is preselected.
   2. Set the plan options:

      | Option | Same as |
      |---|---|
      | Map styling: Off / On | `--map-styling exact` |
      | Convert styles to CSS: Off / On | `--convert-styles` |
      | Web layout for created PWA pages | `--target-layout` (leave it empty for `Atlas_Core.Atlas_Default`) |

      The cursor starts on **Generate plan**, so pressing `Enter` straight away gives the
      default plan.

   The migrator then analyzes the project and writes the plan file
   (`<project>.mpr.plan.json`) and `residual.json` next to your project. Your project
   isn't changed in this step.
3. **View plan**: shows the plan summary: the plan file location, the destination profile,
   and the number of automatic, manual, unsupported and unrecognized findings. For the
   manual steps and page-by-page details, open the plan file and `residual.json`, or run
   `migrate plan` in command mode.
4. **Apply migration**: shows a confirmation screen first, with any version-control or
   mxcli version warnings:

   ```
   This modifies the selected .mpr in place.
   There is no automatic rollback.
   ❯ Apply migration
     Cancel
   ```

   Choose **Apply migration** to apply every automatic operation in the plan, or press
   `Esc` to cancel. The apply is tied to the plan you generated in this session, so a
   different plan file can't be applied by mistake. While it runs, `Ctrl+C` is ignored,
   because stopping halfway could leave the project half-written. The result screen shows
   each operation and the structural verification result.

   After an apply, generate a new plan before applying again.

## What interactive mode doesn't do

Use command mode for these:

- apply only some operations (`--select`)
- use a custom pluggable widget mapping file (`--mappings`)
- skip installing Web widget packages (`--no-install-widgets`)
- create pages with an empty body (`--accept-empty-pages`)
- write the plan somewhere else (`--out`)
- give a path to mxcli or MxBuild (`--binary`, `--mxbuild-path`)

See the [command reference](cli-reference.md).

> Interactive mode always exits with code `0` when you quit, even after a failed apply.
> Check the result screen, or use command mode if you need an exit code in a script.
