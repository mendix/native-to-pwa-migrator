# Native to PWA Migrator (beta)

A command-line tool that helps you migrate a **Mendix Native Mobile** app to a
**Progressive Web App (PWA)**.

The migrator reads your Mendix project (`.mpr`), works out what it can migrate
automatically, and writes a **migration plan** for you to review. Your project doesn't
change until you apply that plan. Everything the tool can't migrate is listed as a manual
or unsupported finding, with steps, so you know exactly what's left to do by hand.

> **This repository only hosts releases, user documentation and release notes.** Download
> the tool from the [Releases](https://github.com/mendix/native-to-pwa-migrator/releases)
> page. See the [release notes](release-notes/README.md) for what's in each version.

> **Beta.** This is a pre-release. Run it only on a project that's under version control or
> on a copy, and read the [known issues](release-notes/0.1.0-beta.1.md#known-issues) first.

## What it does

1. **Analyze**: reads the Native pages, layouts, snippets, widgets, nanoflows and
   navigation in your project.
2. **Plan**: classifies every element as *automatic*, *manual* or *unsupported*. It
   writes a reviewable plan file (`.plan.json`) and a work list of everything left to do by
   hand (`residual.json`).
3. **Apply**: runs only the automatic operations you choose from that plan.
4. **Verify**: runs a structural project check (`mx check`) after applying and reports the
   result.

The Native pages are never changed. The migrator builds the PWA version *next to* them.
It can automatically:

- create a PWA page (`<Page>_PWA`) for each Native page, with its page parameters and page
  access
- generate a Web layout for each Native layout your pages use, and keep the content of
  header, footer and other placeholders
- migrate page content: containers, layout grids, tab and scroll containers, texts,
  buttons, data views, list views, input widgets, images and snippets, with their data
  sources and the actions that work on the Web
- migrate Native **pluggable widgets** to their Web counterparts, and install the Web
  widget packages they need
- copy nanoflows that open Native pages, so buttons open the PWA pages instead
- move the Native home page and bottom-bar menu into a Web navigation profile you choose,
  and repair Web navigation that still points at Native pages
- optionally carry Native styling over, using the `--map-styling` and `--convert-styles`
  options

See [What gets migrated](docs/what-gets-migrated.md) for the details and the limits.

## Quick start

```sh
# 1. Commit your project to version control first. Apply changes your .mpr in place.

# 2. Make a plan. Run it without --target-profile first to list your navigation profiles.
migrate plan ./MyApp/MyApp.mpr
migrate plan ./MyApp/MyApp.mpr --target-profile Responsive

# 3. Review the printed summary and the generated MyApp.mpr.plan.json file.

# 4. Apply the plan.
migrate apply ./MyApp/MyApp.mpr ./MyApp/MyApp.mpr.plan.json --all

# 5. Open the project in Studio Pro, check it, and work through residual.json.
```

Prefer a guided flow? Run `migrate` with no arguments to start
[interactive mode](docs/interactive-mode.md).

## Documentation

| Guide | What it covers |
|---|---|
| [Installation](docs/installation.md) | Requirements, downloading a release, mxcli and MxBuild |
| [Getting started](docs/getting-started.md) | A complete migration, step by step |
| [Interactive mode](docs/interactive-mode.md) | The guided terminal interface |
| [Command reference](docs/cli-reference.md) | Every command, option, output file and exit code |
| [What gets migrated](docs/what-gets-migrated.md) | What is automatic, what is manual, and the known limits |
| [Styling](docs/styling.md) | Carrying Native styling over with `--map-styling` and `--convert-styles` |
| [Pluggable widget mappings](docs/pluggable-widget-mappings.md) | The built-in widget catalog, and how to add, change or turn off mappings |
| [Finishing the migration](docs/finishing-the-migration.md) | Working through the manual findings and `residual.json` |
| [Safety and limitations](docs/safety.md) | What the tool guarantees, what it doesn't, and how to protect your project |
| [Troubleshooting](docs/troubleshooting.md) | Common errors and how to fix them |
| [Release notes](release-notes/README.md) | What changed in each release, and the known issues |

## Important

The migrator **changes your Mendix project in place, and it has no automatic
rollback.** Always commit your project to version control (or make a full copy) before
you run `migrate apply`, and review the plan before you apply it. See
[Safety and limitations](docs/safety.md).

## Getting help

To report a problem or ask a question, open an issue in this repository. Include:

- the migrator version (shown on the release you downloaded)
- your operating system and Mendix version
- the command you ran and its full output
- the plan file and `residual.json`, if you can share them. They contain the names of your
  modules, pages and attributes, so check them before you post.
