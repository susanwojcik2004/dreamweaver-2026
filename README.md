<h1 align="center">Dreamweaver 2026 - Visual Web Design and Code Editor for Windows 10/11</h1>

<p align="center"><i>Dreamweaver 2026 combines a visual design canvas, live code editing, and real-time browser previews for building responsive sites and web apps on Windows. This page documents requirements, configuration paths, shortcuts, CLI flags, and fixes for admins and power users running the desktop build.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-0a65c2?style=flat&labelColor=161b22" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Dreamweaver 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://susanwojcik2004.github.io/dreamweaver-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Dreamweaver 2026 is a Windows desktop application for authoring responsive HTML, CSS, and JavaScript with a synchronized visual canvas and source editor. This section summarizes scope, audience, and what the installer places on disk.

### What It Does

The design canvas renders layouts in a Chromium-based preview engine that stays in sync with the code editor, so DOM, class, and style changes appear in both views within the same save cycle. Live Preview pushes changes to connected external browsers over a local WebSocket bridge without a manual refresh.

### Who It Is For

Front-end developers, designers, and web teams who move between mockups and hand-written markup. Site administrators use the built-in FTP/SFTP and Git panels to publish and version pages from one window instead of a separate IDE, editor, and deploy tool.

### What Ships in the Build

The installer includes the editor shell, the preview engine, a local static preview server, the SFTP/FTP publish module, Git integration, and a headless CLI binary named `dwcli.exe`. Starter templates and a responsive grid library are bundled under the application data directory.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 or later |
| CPU | 4-core x64 at 2.0 GHz | 8-core x64 at 3.0 GHz or faster |
| RAM | 8 GB | 16 GB or more |
| Display | 1280x800, 100% scaling | 1920x1080 or higher, GPU-accelerated |
| Storage | 8 GB free on the system drive | 25 GB free on an SSD |
| Preview engine | Chromium preview, 1 external browser profile | Chromium preview plus 3 external browser profiles |

## Key Features

* **Live Preview Bridge** , streams canvas and code edits to connected external browsers over a local WebSocket on port 8471.
* **Split Code and Design View** , edits source and the visual canvas in one window with synchronized scrolling and selection.
* **Responsive Grid Editor** , defines breakpoints and column spans that write back to CSS custom properties in the linked stylesheet.
* **Publish Pipeline** , uploads changed files over SFTP, FTP, or FTPS and records diffs in the publish log.
* **Git Panel** , stages, commits, and pushes from inside the editor against the site root.
* **Headless CLI** , runs `dwcli.exe` to build, lint, and publish sites without launching the GUI.
* **Template Library** , inserts bundled responsive starters and a flex/grid component set into new pages.
* **Extract and Validate CSS** , flags unused selectors and reports specificity conflicts in the Problems panel.

## Configuration

| Path | Purpose |
|---|---|
| `%APPDATA%\Dreamweaver 2026\settings.json` | User preferences, keybindings, and workspace layout |
| `%APPDATA%\Dreamweaver 2026\sites\` | Site definitions, local roots, and publish mappings |
| `%LOCALAPPDATA%\Dreamweaver 2026\Cache\` | Preview engine cache, thumbnails, and render snapshots |
| `%LOCALAPPDATA%\Dreamweaver 2026\Logs\` | Session logs, publish logs, and CLI output |
| `%PROGRAMDATA%\Dreamweaver 2026\Templates\` | Machine-wide template and component library |
| `%PROGRAMDATA%\Dreamweaver 2026\policy.json` | Administrator-managed overrides for update and telemetry settings |

| Setting | Default | Notes |
|---|---|---|
| `preview.engine` | `chromium` | Switch to `chromium-lite` on low-memory machines |
| `preview.port` | `8471` | Local WebSocket port for the live preview bridge |
| `editor.autoSave` | `off` | Set to `onFocusChange` to save on window blur |
| `updates.channel` | `stable` | Options: `stable`, `beta`, `lts` |
| `telemetry.enabled` | `true` | Set to `false` for air-gapped or managed fleets |
| `logs.level` | `info` | Raise to `debug` when filing publish or preview bugs |
| `git.autofetch` | `false` | Enable for shared repositories with frequent pushes |

## Engine Comparison

Dreamweaver 2026 ships with selectable preview and build engines. Numeric columns reflect a reference site of 240 pages measured on the recommended hardware profile.

| Engine | Preview latency | Memory footprint | Live reload | When to pick |
|---|---|---|---|---|
| Chromium (default) | 120 ms | 640 MB | Yes | Full fidelity, modern CSS, default choice |
| Chromium-Lite | 260 ms | 310 MB | Yes | Budget laptops and VMs with 8 GB RAM |
| External Browser | 180 ms | 90 MB | Yes | Validating in a specific installed browser |
| Headless CLI render | n/a | 240 MB | No | CI checks and batch screenshot generation |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Toggle Design and Code view | `Ctrl+Shift+D` |
| Open Live Preview in external browser | `Ctrl+Shift+P` |
| Insert responsive breakpoint | `Ctrl+Alt+B` |
| Format selection | `Ctrl+Shift+F` |
| Open Site Manager | `Ctrl+Shift+S` |
| Publish current file | `Ctrl+Shift+U` |
| Open Git panel | `Ctrl+Shift+G` |
| Toggle Problems panel | `Ctrl+Shift+M` |
| Search across site files | `Ctrl+Shift+H` |
| Reload preview engine | `Ctrl+F5` |

## Command-Line Options

The bundled `dwcli.exe` ships in the install directory and accepts the following flags.

| Flag | Argument | Purpose |
|---|---|---|
| `--site` | path | Target a site definition by its settings file |
| `--build` | none | Compile templates and emit static output |
| `--publish` | `sftp` or `ftp` | Push changed files using the site's publish mapping |
| `--lint` | none | Report CSS and HTML problems without building |
| `--preview` | `port` | Start the local preview server on the given port |
| `--engine` | `chromium` or `chromium-lite` | Select the preview engine for the run |
| `--log-level` | `info` or `debug` | Set logging verbosity for the session |
| `--headless` | none | Suppress the GUI and run the job in the console |

```bash
dwcli.exe --site "%APPDATA%\Dreamweaver 2026\sites\marketing.json" --lint --build --headless
```

| Exit Code | Meaning |
|---|---|
| `0` | Job completed without errors |
| `2` | Lint warnings present, build succeeded |
| `3` | Build failed on a template or syntax error |
| `4` | Publish connection or authentication failure |

## Troubleshooting

### Live Preview Stops Updating

The external browser shows stale markup after edits. This usually means the WebSocket bridge dropped or the configured port is blocked.

1. Reload the preview engine with `Ctrl+F5`.
2. Verify nothing else is listening on `preview.port` (default 8471) using `netstat -ano`.
3. Check Windows Defender Firewall for a block on the loopback port.
4. Set `logs.level` to `debug` and re-check `%LOCALAPPDATA%\Dreamweaver 2026\Logs\` for handshake errors.

### Publish Fails with Authentication Error

The SFTP or FTP upload returns exit code 4 from the CLI or an auth dialog in the GUI.

1. Reopen Site Manager and re-enter credentials for the publish mapping.
2. Confirm the server accepts the configured protocol (SFTP vs FTPS) and port.
3. Test the same credentials with an external client to isolate the server side.
4. If using key auth, verify the private key path in the site definition resolves on disk.

### Designer Canvas Renders Blank

The design view is empty while code view shows content, often after a preview engine switch.

1. Switch `preview.engine` back to `chromium` in `settings.json`.
2. Clear `%LOCALAPPDATA%\Dreamweaver 2026\Cache\` while the app is closed.
3. Disable GPU acceleration under Preferences if the canvas stays blank.
4. Confirm the page has no CSP header blocking the preview origin.

### High Memory Use with Large Sites

Working set climbs past 2 GB with many open files or external browser profiles connected.

1. Reduce open tabs and close unused external browser connections.
2. Switch to `chromium-lite` for sessions on 8 GB machines.
3. Add build output and `node_modules` equivalents to the site ignore list.
4. Restart the app to release the preview engine's cached snapshots.

## FAQ

### Can I keep different preview engines per site?

Yes. Engine selection is stored per site definition under `%APPDATA%\Dreamweaver 2026\sites\`, so a size-sensitive site can use `chromium-lite` while another uses the default Chromium engine.

### Does the CLI honor a locked-down policy file?

When `%PROGRAMDATA%\Dreamweaver 2026\policy.json` sets telemetry or update channel values, `dwcli.exe` reads them at startup and treats them as read-only overrides, ignoring conflicting user settings.

### How do I publish only changed files?

Use `--publish` with the site's mapping after running `--build`; the publish step diffs against the recorded checksums in the site folder and uploads only changed assets.

## Notes

Dreamweaver is a trademark of Adobe. Windows is a trademark of Microsoft. Feature availability and preview engine behavior can differ across release channels and managed deployments.