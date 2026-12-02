# Sway Things Developer Wiki

**Sway Things** is a settings app for the sway Wayland compositor and its companion tools: a searchable sidebar of
pages, instant apply with a safety net, and a strict promise never to edit files it didn't create. Written in Rust with
GTK4. Linux only. Supports sway ≥ 1.10 and SwayFX ≥ 0.5.

This wiki is for developers, human and AI. The user-facing overview is the [README](https://github.com/mowi12/sway-things/blob/main/README.md) and the website
[sway-things.org](https://sway-things.org).

> The source of these pages is the `wiki/` folder in the repository. CI publishes it to the GitHub wiki. Edit the files
> in the repo, never on github.com.

## Pages

| Page | What it covers |
| --- | --- |
| [Vision & Scope](Vision-and-Scope) | Problem, target users, goals, non-goals, prior art |
| [Architecture](Architecture) | Overview: crates and modules, settings registry, state files, generated files, version gating, security model; links to the topic pages below |
| ↳ [Applying Settings](Applying-Settings) | Data flow of a change, safety net, apply modes, typed sway command builders |
| ↳ [Reading Sway](Reading-Sway) | IPC, input devices, themes, XKB rules, config parser, include and conflict detection, key bindings |
| ↳ [Outputs](Outputs) | Displays, kanshi profiles, workspace placement, mirroring |
| ↳ [Backends](Backends) | BlueZ, NetworkManager, the sound server, GSettings |
| ↳ [Command Line](Command-Line) | Commands, doctor, hooks |
| ↳ [UI Architecture](UI-Architecture) | The GTK app and translations |
| ↳ [Testing](Testing) | Which tests exist and where they run |
| ↳ [Packaging](Packaging) | Tarball, packages, OBS, install script, AUR |
| ↳ [Website](Website) | sway-things.org |
| [Sway Reference](Sway-Reference) | Verified facts about sway, SwayFX, the companion tools and the distributions, with sources |
| [UX Concept](UX-Concept) | Window layout, navigation, search, apply model, indicators, first run, theming |
| [Branding](Branding) | The logo, its files, colors, typeface and rules |
| [Roadmap](Roadmap) | How work continues after v0.1, v1.0 criteria, the v0.1 scope |
| [Releasing](Releasing) | The release steps and the dry run |
| [Feature Catalog](Feature-Catalog) | The complete feature scope, per page, unordered, with the status of every item |

## Status

Version 0.8.0 is released: the core, the CLI and the app with the four pages of the v0.1 scope, the Bluetooth and
Network pages, the Cursor & Tablet, Displays, Sound, Apps Look & Feel, Workspaces and Wallpaper pages, the Keyboard
Shortcuts, Screenshots & Clipboard, Apps & Autostart and Notifications pages, the Printers & Scanners, Bar, Brightness &
Night Light, Region & Time, Environment and Power & Lock pages and About & Maintenance with the checkup, the system
details and backup and restore, packaged on the openSUSE Build Service. 0.8.0 added Power & Lock, the laptop's lid on
Displays and the maintenance parts of About & Maintenance. What v0.1 contained and how work continues is in the
[Roadmap](Roadmap); the changes per release are in the [changelog](https://github.com/mowi12/sway-things/blob/main/CHANGELOG.md).
