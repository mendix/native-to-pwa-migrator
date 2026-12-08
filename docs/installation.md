# Installation

## Requirements

| Requirement | Why it's needed |
|---|---|
| A Mendix project (`.mpr`) containing Native Mobile pages | The input to migrate. This beta was tested with Mendix **11.6** and **11.12** projects. |
| **Node.js 22 (LTS)** | The migrator runs on Node.js. Version 20.11 or later works, but 22 is recommended. |
| **mxcli** | The migrator reads and writes your project through mxcli. A tested copy is included in the release (see below). |
| **MxBuild** (`mx`) *(recommended)* | Lets the migrator run a structural project check after applying. It comes with Studio Pro. |
| **Git** *(recommended)* | Lets you see and undo every change the migrator makes. |
| A terminal | Both command mode and interactive mode run in a terminal. |

<!-- TODO(release): confirm the Node.js requirement and the archive layout once the
     release packaging exists. Today the CLI is only runnable from a source checkout. -->

### Supported platforms

| Platform | Status in this beta |
|---|---|
| macOS on Apple Silicon (arm64) | Supported and tested. The release includes mxcli. |
| macOS on Intel, Windows, Linux | Not tested yet. You can try them with your own mxcli build (`--binary`). Results may differ. |

The release notes for each version list the supported platforms and the
**mxcli version that release was tested against**.

## 1. Download the migrator

1. Open the [Releases](https://github.com/mendix/native-to-pwa-migrator/releases) page.
2. Pick a release. Use the latest one unless you have a reason not to.
3. Read its [release notes](../release-notes/README.md), especially the known issues.
4. Download the archive for your platform and extract it to a folder of your choice.
5. Check that Node.js is installed: `node --version` must print `v20.11` or later.

Optionally, add the extracted folder to your `PATH` so you can run `migrate` from any
directory. The rest of these docs assume that `migrate` is on your `PATH`.

On macOS you may have to allow the downloaded files to run first:

```sh
chmod +x ./migrate
xattr -dr com.apple.quarantine .   # only if macOS blocks the bundled mxcli
```

## 2. mxcli

The migrator doesn't edit your project itself. It runs **mxcli** to do that. It looks for
mxcli in this order:

1. the `--binary <path>` option on `migrate plan` / `migrate apply`
2. the `MXCLI_BINARY` environment variable
3. the mxcli bundled with the release, for your platform
4. a program called `mxcli` on your `PATH`

Interactive mode doesn't have a `--binary` option. It starts at step 2.

On a supported platform you normally don't need to do anything: the bundled mxcli is the
tested version. If you use a different mxcli, the migrator prints a warning that it isn't
the version this release was tested against. It still runs, but results are less reliable.

```sh
# Only needed if you want to use a different mxcli
# macOS / Linux
export MXCLI_BINARY=/path/to/mxcli

# Windows (PowerShell)
$env:MXCLI_BINARY = "C:\path\to\mxcli.exe"
```

## 3. (Recommended) MxBuild for verification

When `migrate apply` finishes, it runs a structural project check (`mxcli docker check`),
and that check needs MxBuild (`mx`). mxcli finds MxBuild automatically in a standard Studio
Pro installation. Use the Studio Pro version that matches your project.

If MxBuild can't be found, verification reports **unsupported** instead of passed or failed,
and the command exits with code `4`. Your changes have still been applied when that happens.

To point at MxBuild explicitly:

```sh
migrate apply ./MyApp/MyApp.mpr ./MyApp/MyApp.mpr.plan.json --all --mxbuild-path /path/to/mx
```

Interactive mode can't take an MxBuild path, so it relies on automatic discovery.

## 4. Check the installation

```sh
migrate plan ./MyApp/MyApp.mpr
```

When everything is set up, this lists your project's navigation profiles and asks you to
pick one with `--target-profile`. It doesn't change your project. Next:
[Getting started](getting-started.md).
