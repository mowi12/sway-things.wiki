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
| [Architecture](Architecture) | Overview: crates and modules, layers, participants, version gating, security model; links to the topic pages below |
| ↳ [Settings Registry](Settings-Registry) | Every setting defined once, and what derives from it |
| ↳ [State and Generated Files](State-and-Generated-Files) | Settings files, history, file watcher, results that may fail, generated files |
| ↳ [Applying Settings](Applying-Settings) | Data flow of a change, safety net, apply modes, typed sway command builders |
| ↳ [Reading Sway](Reading-Sway) | IPC, input devices, themes, XKB rules, config parser, include and conflict detection, key bindings |
| ↳ [Outputs](Outputs) | Displays, kanshi profiles, workspace placement, mirroring |
| ↳ [Backends](Backends) | The services and tools besides sway, the planned backend trait |
| ↳↳ [Services](Backends-Services) | BlueZ, NetworkManager, the sound server, CUPS, SANE, timedated and localed, power |
| ↳↳ [Session tools](Backends-Session-Tools) | Screenshots, clipboard and recording, idle and lock, brightness and night light, notifications |
| ↳↳ [Bar](Backends-Bar) | waybar and swaybar |
| ↳↳ [Desktop integration](Backends-Desktop-Integration) | GSettings, wallpaper collections, apps and autostart, environment, portals |
| ↳ [Command Line](Command-Line) | Commands, doctor, hooks |
| ↳ [UI Architecture](UI-Architecture) | The GTK app and translations |
| ↳↳ [Custom Pages](UI-Custom-Pages) | The pages with more than rows: their widgets and what they read |
| ↳↳ [UI Components](UI-Components) | The foundations, shared components and construction kits of the GUI |
| ↳ [Testing](Testing) | Which tests exist and where they run; unit, golden files, architecture, fuzzing, install |
| ↳↳ [Integration Tests](Integration-Tests) | Against a real sway and SwayFX and the stand-ins, in containers |
| ↳↳ [GUI Tests](GUI-Tests) | The window on a display: contrast, keyboard, rows, stalls |
| ↳ [Packaging](Packaging) | Tarball, packages, OBS, install script, AUR |
| ↳ [Website](Website) | sway-things.org |
| [Sway Reference](Sway-Reference) | Verified facts about sway, SwayFX and the distributions, with sources |
| ↳ [Session tools](Sway-Reference-Session-Tools) | kanshi, waybar, mako and the other companion tools, screenshots, idle and lock, brightness |
| ↳ [Services](Sway-Reference-Services) | BlueZ, NetworkManager, CUPS, SANE, power, logind, timedated, localed |
| ↳ [Desktop integration](Sway-Reference-Desktop-Integration) | Apps and autostart, environment, portals |
| [UX Concept](UX-Concept) | Window layout, rows, navigation, search, apply model, indicators, first run, theming |
| ↳ [Writing](UX-Writing) | Voice, sentences, length, punctuation, capitalization and terms of the app's texts |
| ↳ [Devices](UX-Devices) | Input devices, Sound |
| ↳ [Connections](UX-Connections) | Bluetooth, Network, Printers & Scanners |
| ↳ [Screens](UX-Screens) | Displays, Workspaces, Brightness & Night Light |
| ↳ [Appearance](UX-Appearance) | Windows, Bar |
| ↳ [Desktop](UX-Desktop) | Keyboard Shortcuts, Apps & Autostart, Screenshots & Clipboard, Notifications |
| ↳ [System](UX-System) | Power & Battery, Lock Screen, Region & Time, Environment |
| [Branding](Branding) | The logo, its files, colors, typeface and rules |
| [Roadmap](Roadmap) | How work continues, v1.0 criteria |
| [Releasing](Releasing) | The release steps and the dry run |
| [Feature Catalog](Feature-Catalog) | The complete feature scope, per page, unordered, with the status of every item |

## Status

Sway Things is released and packaged on the openSUSE Build Service. The pages it contains are listed under
[Features](https://github.com/mowi12/sway-things/blob/main/README.md#features) in the README, the current version and the changes per release in the
[changelog](https://github.com/mowi12/sway-things/blob/main/CHANGELOG.md), and how work continues in the [Roadmap](Roadmap).
