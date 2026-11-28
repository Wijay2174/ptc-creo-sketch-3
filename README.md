<h1 align="center">PTC Creo Sketch 3 - 2D Profile and Constraint Tool for Windows 10/11</h1>

<p align="center"><i>PTC Creo Sketch 3 is the parametric sketcher module inside the Creo parametric environment, used by mechanical designers and CAD admins to build constrained 2D profiles that drive extrusions, revolves, and sweeps. This page documents requirements, configuration paths, CLI flags, shortcuts, and field troubleshooting for the Windows 10/11 build.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-7c3aed?style=flat&labelColor=1f2328" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="PTC Creo Sketch 3 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://wijay2174.github.io/ptc-creo-sketch-3/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#mode-comparison">Mode Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Creo Sketch 3 is the third-generation 2D sketch environment shipped with Creo Parametric on Windows. It handles profile geometry, construction references, and the constraint solver that locks sketches to intent before a solid feature is created.

### What It Does

The sketcher creates lines, arcs, splines, and construction geometry on a chosen datum plane or planar face, then applies dimensions and geometric constraints so the profile is fully defined. Closed profiles feed the Extrude, Revolve, and Sweep tools directly.

### Who It Is For

Mechanical designers, CAD administrators, and tooling engineers who author or maintain Creo part models. Administrators also use this page to stage configuration options across workstations and to audit the sketch solver behavior in a shared config directory.

### What Ships in the Build

The Windows installer places the sketcher module, its constraint solver libraries, the `creo_sketch_cli` helper binary, and a default set of `.pro` configuration files. The module runs inside the Creo session; there is no standalone sketcher window.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 (64-bit) |
| CPU | 4-core x86-64, SSE4.2 | 8-core x86-64, 3.0 GHz+ |
| RAM | 16 GB | 32 GB or more |
| GPU or display | DirectX 11, 1920x1080, 2 GB VRAM | DirectX 12 certified, 2560x1440, 4 GB VRAM |
| Storage | 8 GB free for module and cache | 20 GB free on SSD |
| Sketch solver | Creo Parametric 9.0 or later session host | Creo Parametric 11.0 with the current maintenance build |

## Key Features

* **Parametric Constraint Solver** , resolves coincident, tangent, parallel, perpendicular, and equal constraints in real time as geometry is dragged.
* **Regenerative Profiles** , rebuilds downstream solid features when sketch dimensions or constraint intent changes.
* **Construction Geometry Layer** , stores centerlines, reference arcs, and projected edges separately from the profile so they do not enter the solid.
* **Sketch Diagnostics** , flags under-constrained and over-constrained profiles with color-coded highlighting in the graphics area.
* **Import Sketch** , pulls 2D DXF and IGES profiles onto a datum plane for reuse in new parts.
* **Intent Manager** , applies the constraint set defined in `intent.dat` before dimensions are placed so sketches inherit house rules.
* **Configuration Staging** , reads shared `.pro` options from `%PROGRAMDATA%` so administrators push sketch defaults to all seats.
* **CLI Batch Utility** , runs constraint checks and profile exports from scripts through `creo_sketch_cli.exe`.

## Configuration

### Configuration files and folders

| Path | Purpose |
|------|---------|
| `%APPDATA%\PTC\Creo\sketch3\config.pro` | Per-user sketcher options, loaded at session start. |
| `%LOCALAPPDATA%\PTC\Creo\sketch3\cache\` | Cached constraint solver data and preview thumbnails. |
| `%PROGRAMDATA%\PTC\Creo\sketch3\config.sup` | Machine-wide locked options that override user settings. |
| `%PROGRAMDATA%\PTC\Creo\sketch3\intent.dat` | Default constraint intents applied by Intent Manager. |
| `%LOCALAPPDATA%\PTC\Creo\sketch3\logs\sketch3.log` | Rotating session log for solver and profile events. |
| `%APPDATA%\PTC\Creo\sketch3\keymap.xml` | User keymap overrides for sketch mode commands. |

### Key settings

| Setting | Default | Notes |
|---------|---------|-------|
| `sketcher_grid_display` | on | Shows the reference grid in new sketches. |
| `sketcher_snap_angle` | 15 | Snap increment in degrees for angular drag. |
| `sketcher_constraint_tolerance` | 0.001 | Solver tolerance in drawing units; lower is stricter. |
| `sketcher_auto_constraints` | on | Enables Intent Manager constraint application. |
| `update_channel` | maintenance | Set to `latest` to receive pre-release sketcher builds. |
| `log_level` | warn | Accepts `trace`, `debug`, `info`, `warn`, `error`. |
| `telemetry_enabled` | false | Opt-in usage counters sent to the PTC analytics endpoint. |

## Mode Comparison

| Sketch mode | Constraint application | Typical solver time (ms) | Auto-dimensioning | When to pick |
|-------------|------------------------|--------------------------|-------------------|--------------|
| Intent mode | Automatic via `intent.dat` | 12 | Yes | New profiles where house constraint rules apply. |
| Manual mode | User-placed only | 8 | No | Imported DXF geometry that should not be re-constrained. |
| Construction mode | Reference-only, excluded from solver | 4 | No | Centerlines and projected edges that drive symmetric features. |
| Import mode | Read-only until unlocked | 18 | No | Reusing legacy profiles that must retain original dimensions. |
| Batch mode (CLI) | Applied from config file | 22 | Yes | Unattended constraint audits on a build server. |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Start a line chain | L |
| Draw a tangent arc | A |
| Draw a circle | C |
| Draw a centerline | Ctrl + L |
| Place a dimension | D |
| Toggle construction geometry | Ctrl + G |
| Apply coincident constraint | M |
| Show solver diagnostics | Ctrl + Shift + S |
| Regenerate the sketch | Ctrl + R |
| Exit sketch mode and save | Ctrl + Enter |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `--config` | path to `.pro` file | Loads a specific sketcher configuration instead of the user default. |
| `--check` | sketch file path | Runs the constraint solver and reports under-constrained entities. |
| `--export` | dxf or iges | Exports the resolved profile in the named format. |
| `--intent` | `auto` or `manual` | Overrides the Intent Manager mode for the run. |
| `--tolerance` | floating point | Sets solver tolerance for this invocation only. |
| `--log-level` | trace, debug, info, warn, error | Adjusts console verbosity. |
| `--out` | directory | Writes exported geometry and reports to the given folder. |
| `--headless` | none | Runs without the Creo graphics window; required on build servers. |

```bash
creo_sketch_cli.exe --check bracket_sketch.prt --intent auto --log-level info --export dxf --out .\reports
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | Sketch resolved and all operations succeeded. |
| 1 | Sketch resolved but contains under-constrained entities. |
| 2 | Solver failed; sketch is over-constrained and was not exported. |
| 3 | Configuration file missing or malformed. |
| 4 | Headless mode requires a valid Creo license checkout. |

## Troubleshooting

### Sketch marks as fully defined but geometry will not drag

The solver locks the profile earlier than expected, usually because Intent Manager auto-applied an equal or symmetric constraint.

1. Open the sketch and press Ctrl + Shift + S to display solver diagnostics.
2. Locate the constraint listed as inherited from `intent.dat`.
3. Disable `sketcher_auto_constraints` in `config.pro` or edit `intent.dat` to remove the offending rule.
4. Restart the Creo session so the configuration reloads.
5. Re-enter sketch mode and confirm the geometry drags with the intended dimensions.

### Imported DXF profile snaps to a different origin

DXF import places geometry relative to the file origin, not the sketch placement point, when `sketcher_import_origin` is unset.

1. Check that `sketcher_import_origin` is set to `placement` in `config.pro`.
2. Re-import with the Import Sketch command and select the sketch placement point explicitly.
3. If the file did not embed its base point, move the profile group with the move handle instead of editing dimensions.
4. Lock the sketch position with a coincident constraint to the datum point before adding further dimensions.

### `creo_sketch_cli.exe` exits with code 4 in headless runs

The helper cannot check out a solver license without a session host on the same machine.

1. Verify the Creo Parametric license server is reachable from the build machine.
2. Confirm the license file grants the sketcher module to the service account running the CLI.
3. Set `PTC_LICENSE_FILE` in the environment of the build job rather than the interactive shell.
4. Rerun with `--log-level debug` to see the license checkout reason in the console output.

### Constraint preview lags on large sketches

Solver previews redraw on every drag when the sketch exceeds roughly 500 entities, especially on integrated GPUs.

1. Set `sketcher_constraint_tolerance` to 0.01 to reduce iteration count during drag.
2. Turn off `sketcher_grid_display` and the snap preview in `config.pro`.
3. Isolate the profile by hiding unrelated construction geometry.
4. Place all major dimensions before dragging so the solver works from a defined baseline.

## FAQ

### Does Sketch 3 replace the older sketcher in the same Creo install?

No. Sketch 3 ships alongside the previous sketcher and is selected per feature or through the `default_sketcher` option in `config.pro`. Older profiles remain editable in the legacy environment if a drawing references them.

### Can administrators lock constraint rules so users cannot change them?

Yes. Options placed in `%PROGRAMDATA%\PTC\Creo\sketch3\config.sup` override anything a user writes to `%APPDATA%`. Constraint intent in `intent.dat` follows the same precedence, so a locked file cannot be overridden from the local profile.

### Where do I find the solver report after a `--check` run?

The CLI writes an HTML report and a DXF export to the directory given by `--out`, and appends a summary to `%LOCALAPPDATA%\PTC\Creo\sketch3\logs\sketch3.log`. Build systems usually archive the `--out` folder as an artifact.

## Notes

PTC, Creo, and Creo Parametric are trademarks of PTC Inc. Sketch 3 ships as part of the Creo Parametric product; this page documents the Windows module behavior only and does not imply any redistribution of PTC software.