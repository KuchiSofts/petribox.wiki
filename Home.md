<p align="center"><img src="images/petribox-256.png" width="112" alt="Petribox icon"></p>

# Petribox Wiki

Petribox launches clean, isolated virtual machines for testing your software — from the native **`Petribox.exe`** desktop app or the **`petri`** CLI. Test your app, inspect its behavior, and close the window; by default its temporary disk is deleted on close, and nothing on your PC was shared with it.

This wiki is the full user and developer guide. The [README](https://github.com/KuchiSofts/petribox#readme) is the concise overview.

<p align="center"><img src="images/desktop.gif" width="720" alt="A Petribox window boots into a clean Ubuntu desktop"></p>

## Getting started

1. [Installation](Installation) — requirements, prebuilt release zip, QEMU & hypervisor setup, and building your first image.
2. [The Petribox app](Petribox-App) — desktop guide for `Petribox.exe` (system cards, hardware/network/storage controls, drag-and-drop copy-in, live telemetry).
3. [Quick start](Quick-Start) — your first throwaway and background sandboxes.
4. [Commands](Commands) — complete `petri` CLI reference with flags and examples.

## Guides

- [Custom hardware](Custom-Hardware) — CPU count, memory, screen size, and custom guest CPU name.
- [Config files](Config-Files) — TOML sandbox definitions and persistent saved sandboxes.
- [Automation and JSON](Automation-and-JSON) — driving Petribox from scripts, CI pipelines, and AI coding agents.
- [Supported systems](Supported-Systems) — what works today, what is planned, and official image sources.

## Reference

- [How it works](How-It-Works) — supervisor lifecycle, local sockets, userspace network, and guest agent.
- [Security model](Security-Model) — isolation boundary, default `internet`-only network, and one-way copy-in.
- [Troubleshooting](Troubleshooting) — stable JSON error codes and solutions to common problems.
- [FAQ](FAQ) — quick answers to common questions.
- [Building from source](Building-from-Source) — Rust workspace layout, `cargo xtask`, and test suites.
