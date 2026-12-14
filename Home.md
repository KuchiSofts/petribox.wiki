<p align="center"><img src="images/petribox-256.png" width="112" alt="Petribox icon"></p>

# Petribox Wiki

Petribox runs sealed, throwaway virtual machines for testing software on Windows 11, from the `Petribox.exe` desktop app or the `petri` command line. Install your software, run commands, watch CPU and memory, copy test output back out, and close the sandbox. By default its temporary disk is deleted on close, and no folder of your PC is shared with the guest.

> [!TIP]
> New in 0.1.0: bring your own Windows 10 or 11 ISO and Petribox installs and trims it with no clicks. See [Your own ISO](Own-ISO#trim-your-windows-10-or-11) and the [release notes](https://github.com/KuchiSofts/petribox/releases/tag/v0.1.0).

This wiki is the full user and developer guide. The [README](https://github.com/KuchiSofts/petribox#readme) is the concise overview.

<p align="center"><img src="images/desktop.gif" width="720" alt="A Petribox window boots into a clean Ubuntu desktop"></p>

## Getting started

1. [Installation](Installation): system requirements, release zip, QEMU and hypervisor setup, building your first image, and updating with `petri update`.
2. [The Petribox app](Petribox-App): desktop guide for `Petribox.exe` (system cards, hardware, network, storage, copy-in, and live telemetry).
3. [Quick start](Quick-Start): starting throwaway, background, and Windows 11 sandboxes.
4. [Commands](Commands): complete `petri` CLI reference including `exec`, `watch`, `copy-out`, and `update`.

## Guides

- [Windows 11](Windows-11): building and running Windows 11 evaluation sandboxes for testing.
- [Your own ISO](Own-ISO): any installer ISO by hand, your own Windows 10 or 11 installed and trimmed for you, and Windows 7 and XP media.
- [Custom hardware](Custom-Hardware): CPU count, memory, screen size, and custom guest CPU name.
- [Config files](Config-Files): TOML sandbox definitions and persistent saved sandboxes.
- [Automation and JSON](Automation-and-JSON): driving Petribox from scripts, CI pipelines, and AI coding agents.
- [Supported systems](Supported-Systems): what works today, what is planned, and official image sources.

## Roadmap

<p align="center"><img src="images/roadmap.svg" width="760" alt="Roadmap: what shipped in 0.1.0, what comes next and what comes later"></p>

## Reference

- [How it works](How-It-Works): supervisor lifecycle, local sockets, userspace network, and Linux/Windows guest agents.
- [Security model](Security-Model): isolation boundary, default `internet`-only network, copy-in, and safe copy-out.
- [Troubleshooting](Troubleshooting): stable JSON error codes and solutions to common problems.
- [FAQ](FAQ): quick answers to common questions.
- [Building from source](Building-from-Source): Rust workspace layout, `cargo xtask`, and test suites.
