# Getting started

This guide walks through a complete migration in command mode. If you'd rather be guided
screen by screen, see [Interactive mode](interactive-mode.md). Both modes use the same
migration engine.

## Before you start

- Close the project in Studio Pro. Don't let anything else write to the `.mpr` while the
  migrator runs.
- **Commit the project to version control**, or make a full copy of the project folder.
  The migrator changes your project in place and has no automatic rollback. It warns you if
  the project has uncommitted changes or isn't in a Git repository, but it doesn't stop you.
- Install the migrator: see [Installation](installation.md).

## Step 1: Choose a destination navigation profile

The migrator moves your Native navigation (home page and bottom-bar menu) into **one
existing Web navigation profile**. You must choose it; the migrator never picks one for
you. To see the options, run `plan` without `--target-profile`:

```sh
migrate plan ./MyApp/MyApp.mpr
```

This analyzes the project, lists every navigation profile, and says for each one whether
it can be selected and, if not, why. It writes no plan. Things to know:

- **Responsive**, **Phone** and **Tablet** profiles can be selected. Native and offline
  profiles can't.
- Profile names must match exactly, including upper and lower case.
- Only the profile you choose changes.
- The migrator never creates a navigation profile. If you need a new one, add it in
  Studio Pro first.
- Choosing a profile doesn't make pages work offline, check page access, or adapt layouts
  to a device. You still have to review those yourself.

## Step 2: Generate the plan

```sh
migrate plan ./MyApp/MyApp.mpr --target-profile Responsive
```

Useful options (see the [command reference](cli-reference.md#migrate-plan) for all of them):

| Option | Use it when |
|---|---|
| `--target-layout MyModule.MyLayout` | Your PWA pages should be based on a Web layout other than `Atlas_Core.Atlas_Default`. |
| `--map-styling exact` | You want Native design properties with an identical Web look carried over. See [Styling](styling.md). |
| `--convert-styles` | You want the rest of the Native styling converted to generated CSS. See [Styling](styling.md). |
| `--mappings my-mappings.json` | You want to change how pluggable widgets are migrated. See [Pluggable widget mappings](pluggable-widget-mappings.md). |
| `--no-install-widgets` | You don't want the migrator to add Web widget packages to your project. |
| `--accept-empty-pages` | You want a PWA page created even when none of the page's widgets can be migrated. |

`plan` reads your project **without changing it**. It writes two files next to your
project (use `--out <file>` to put them somewhere else):

- `MyApp.mpr.plan.json`: the plan.
- `residual.json`: a work list of everything the plan doesn't do automatically. See
  [Finishing the migration](finishing-the-migration.md).

It prints a summary like this:

```
Plan written to ./MyApp/MyApp.mpr.plan.json (hash 3f9a…)
Destination navigation profile: Responsive (Responsive web) — the only navigation profile this plan changes
Target Web layout for created PWA pages: Atlas_Core.Atlas_Default (default)
Findings: 42 total — 31 automatic, 9 manual, 2 unsupported
Unrecognized: 0 element(s) not matched by any rule
Page fidelity (widgets in the source page -> widgets written to its PWA page):
  MyModule.Home_Native -> MyModule.Home_PWA: 18/20 widget(s) written
    - lost pluggable Scanner1 [...]: ...
Manual:
  [...] ...
Residual work order: ./MyApp/residual.json (11 item(s))
```

Every finding falls into one of three groups:

| Classification | Meaning |
|---|---|
| **automatic** | The migrator does this for you when you apply the plan. |
| **manual** | A person has to decide or do this, for example choosing a replacement for a device-API widget. The finding explains the steps. |
| **unsupported** | The migrator can't do this today. The finding explains how to do it by hand. |

**Unrecognized** elements are parts of your model that no migration rule matched. They're
reported so that nothing gets lost without you knowing.

The **page fidelity** section shows, per page, how many of the source page's widgets will
be written to its PWA page, and names every widget that won't be, with the reason.

Write down the **plan hash**. You can use it in step 4 to make sure you apply exactly the
plan you reviewed.

## Step 3: Review the plan

Open the `.plan.json` file and read through it. Pay attention to:

- each **operation** the migrator will run. Each has an `id`, such as
  `create-pwa-page:MyModule.Home_Native`, which you can use to apply only some of them.
- each **manual** and **unsupported** finding, and its manual steps. That's the work you
  will finish yourself in Studio Pro.
- the **destination navigation profile** recorded in the plan. `apply` always uses it.

Don't edit the plan file by hand. `apply` checks the file and refuses a plan that isn't
valid.

## Step 4: Apply the plan

To apply every automatic operation in the plan:

```sh
migrate apply ./MyApp/MyApp.mpr ./MyApp/MyApp.mpr.plan.json --all
```

To apply only some operations, list their IDs separated by commas:

```sh
migrate apply ./MyApp/MyApp.mpr ./MyApp/MyApp.mpr.plan.json \
  --select create-pwa-page:MyModule.Home_Native,create-pwa-page:MyModule.Details_Native
```

Operations can depend on each other. For example, writing a page's widgets depends on
creating the page, its layout and any Web widget packages it needs. If you select an
operation without the operations it depends on, it's **skipped** and reported as such.

To make sure the plan file is the same one you reviewed, add the hash from step 2:

```sh
migrate apply ./MyApp/MyApp.mpr ./MyApp/MyApp.mpr.plan.json --all --expect-plan-hash 3f9a…
```

Before it changes anything, `apply` checks that your project is still in the state the
plan was made from. If the project changed in between, `apply` stops with exit code `3`.
Generate a new plan and review it again.

Besides the `.mpr`, `apply` can write these files in your project folder:

- `widgets/*.mpk`: Web widget packages that migrated pluggable widgets need (unless you
  planned with `--no-install-widgets`)
- `theme/web/_migrated-native-styles.scss`, plus an import line in `theme/web/main.scss`
  (only if you planned with `--convert-styles`)

## Step 5: Read the report

After applying, the migrator runs a structural verification and prints a report: each
operation as `succeeded`, `failed` or `skipped`, then the verification result:

| Verification | Meaning |
|---|---|
| **passed** | The project passed the structural check. |
| **failed** | The check found errors. The report lists them, with Mendix error codes such as `CE0720`. |
| **unsupported** | The check couldn't run, usually because MxBuild wasn't found. See [Installation](installation.md#3-recommended-mxbuild-for-verification). |

If an operation failed after it had already changed the project, the report marks it
`project MODIFIED, not rolled back` and prints a warning. Check those elements, or
restore them from version control, before applying again.

The command exits with `0` only when every selected operation succeeded and verification
**passed**. See [exit codes](cli-reference.md#exit-codes).

## Step 6: Finish in Studio Pro

1. Open the project in Studio Pro and review the changes. If you use Git, `git diff`
   shows exactly what changed.
2. Run a project check, and fix any errors.
3. Work through every **manual** and **unsupported** finding, using `residual.json` as your
   checklist. See [Finishing the migration](finishing-the-migration.md).
4. Test the PWA in a browser, including on the devices you're targeting.
5. When you're happy with the PWA, point your users at it. The migrator never removes the
   Native pages or the Native profile. Removing them is up to you.

## Re-running the migrator

The plan is always made from the project's current state, so you can run `migrate plan`
again after making manual changes. Existing PWA pages are never overwritten: a page whose
content already matches is left alone, and a page whose content differs from what the
migrator would write is reported as a manual finding. Navigation that is already migrated
doesn't produce new operations.
