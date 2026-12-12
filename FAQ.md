# FAQ

## How is this different from Windows Sandbox?

Windows Sandbox only gives you a throwaway copy of Windows with fixed defaults. Petribox gives you a native app and scriptable CLI for throwaway or saved VMs with custom CPUs, RAM, screen size, guest CPU name, and an `internet`-only default network that blocks your PC and LAN. Today Ubuntu 26.04 works; Windows 11, Windows XP, Android, and custom ISOs are on the roadmap.

## Does closing a sandbox really delete everything?

Yes, for a throwaway sandbox (the default). Everything the guest wrote went to a temporary copy-on-write disk inside the run folder, which is deleted on close. Only named saved sandboxes (`persist = true` or **Keep my files** in `Petribox.exe`) keep their disk between runs.

## Can I copy files into a sandbox?

Yes. Drag and drop files or folders onto the `Petribox.exe` window, use **Copy in** in the toolbar, or run `petri copy <id> <paths...>`. Files land on the guest's Desktop (`~/Desktop`) with SHA-256 verification. Copy-in is strictly one-way; the guest cannot browse or request files from your PC.

## Can a virus in the sandbox reach my PC or local network?

The guest runs in a full virtual machine with no shared host folders, no shared clipboard, and — in the default `internet` network mode — Petribox's own userspace network stack blocks your PC, `localhost`, your local network, and local DNS names. For maximum isolation, use `--no-net` (**No network**). See [Security model](Security-Model) for full details and limits.

## Why does Petribox not bundle OS ISOs?

Redistributing Windows, macOS, or Linux ISOs would violate licenses and bloat releases. Petribox downloads each OS directly from its official publisher on your PC and verifies published checksums locally. See [Supported systems](Supported-Systems).

## How fast does a sandbox start?

On a desktop PC (Ryzen 9 7950X), median cold start is **16.1 s** windowed (~14 s headless) to a ready Ubuntu desktop. Under 10 seconds is tracked in issue #11.

## How much CPU and RAM does the app itself use?

Over a 30-minute budget run, `Petribox.exe` used **0.18%** of one CPU core while the guest was idle, peaked under **127 MB** RAM, and showed zero memory growth. The Ubuntu guest uses ~690 MB RAM when idle (4 GB allocated by default, configurable down to 512 MB).

## Does it work offline?

Yes. Once setup and the image build finish, starting and using sandboxes needs no internet connection. Use `--no-net` (**No network**) for fully offline guests.

## Does Petribox collect telemetry?

No telemetry, no analytics, no accounts. `petri` only goes online during `petri setup` and `petri image build`. `Petribox.exe` optionally checks GitHub's latest release tag at most once per day (sending only `Petribox/<version>`), which you can disable in **Settings** or `settings.toml`.

## Which hosts are supported?

Windows 11 (64-bit) today. Linux and macOS hosts are planned; the codebase already compiles on macOS in CI.
