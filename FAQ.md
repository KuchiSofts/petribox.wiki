# FAQ

## How is this different from Windows Sandbox?

Windows Sandbox gives you a throwaway copy of Windows with fixed defaults. Petribox gives you a native app and scriptable CLI for Ubuntu 26.04, Windows 11 (evaluation, for testing), and your own OS from an installer ISO, with throwaway or saved disks, custom CPUs, RAM, screen size, guest CPU name, command execution, process monitoring, safe copy-out, and an `internet`-only default network that blocks your PC and LAN. Windows XP and Android are on the roadmap.

## Does closing a sandbox really delete everything?

Yes, for a throwaway sandbox (the default). Everything the guest wrote went to a temporary copy-on-write disk inside the run folder, which is deleted on close. Only named saved sandboxes (`persist = true` or "Keep my files" in `Petribox.exe`) keep their disk between runs.

## Can I copy files into and out of a sandbox?

Yes. Drag and drop files or folders onto the `Petribox.exe` window, use "Copy in" in the toolbar, or run `petri copy <id> <paths...>` to send files one way onto the guest's Desktop with SHA-256 verification. To pull files back out, run `petri copy-out <id> <guest path> <new folder>`; files land only in a brand-new host folder, get Windows' Mark-of-the-Web, and Explorer triggers (`.lnk`, `.url`, etc.) are renamed with `.txt`.

## Can I run commands and monitor processes inside a sandbox?

Yes. Run `petri exec <id> -- <program> [args]` to execute a program in the guest with sanitized output and exit-code passthrough, and `petri watch <id> <pid>` to track CPU and resident memory over time. Both work on Ubuntu and Windows 11 sandboxes.

## Can a virus in the sandbox reach my PC or local network?

The guest runs in a full virtual machine with no shared host folders, no shared clipboard, and (in the default `internet` network mode) Petribox's own userspace network stack blocks your PC, `localhost`, your local network, and local DNS names. For maximum isolation, use `--no-net` ("No network"). See [Security model](Security-Model) for full details and limits.

## Why does Petribox not bundle OS ISOs?

Redistributing Windows, macOS, or Linux ISOs would violate licenses and bloat releases. Petribox downloads each OS directly from its official publisher on your PC and verifies pinned checksums locally. See [Supported systems](Supported-Systems).

## How fast does a sandbox start?

On a desktop PC (Ryzen 9 7950X), median cold start is 10.2 s windowed to a ready Ubuntu desktop (booting the kernel without a ramdisk), and about 30 s to a ready Windows 11 desktop.

## How much CPU and RAM does the app itself use?

Over a 30-minute budget run, `Petribox.exe` used 0.18% of one CPU core while the guest was idle, peaked under 127 MB RAM, and showed no memory growth. An idle Ubuntu guest uses about 690 MB RAM; an idle Windows 11 guest uses about 2.7 GB RAM (4 GB allocated by default).

## Does it work offline?

Yes. Once setup and the image build finish, starting and using sandboxes needs no internet connection. Use `--no-net` ("No network") for fully offline guests.

## Does Petribox collect telemetry?

No telemetry, no analytics, no accounts. `petri` only goes online during `petri setup`, `petri image build`, and `petri update`. `Petribox.exe` optionally checks GitHub's latest release tag at most once per day (sending only `Petribox/<version>`), which you can disable in Settings or `settings.toml`.

## Which hosts are supported?

Windows 11 (64-bit) today. Linux and macOS hosts are planned; the codebase compiles on macOS in CI.
