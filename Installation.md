# Installation

## What your PC needs

| Requirement | Details |
|---|---|
| OS | Windows 11, 64-bit |
| Processor | Hardware virtualization (Intel VT-x or AMD-V / SVM) enabled in firmware |
| Memory | 8 GB RAM or more (sandboxes use 4 GB by default, configurable down to 512 MB) |
| Disk | About 1.2 GB for QEMU, about 3.6 GB for Ubuntu, and about 20 GB if you also build Windows 11 |
| Network | Needed only for initial setup and image builds. Starting sandboxes works offline |

Petribox runs virtual machines with [QEMU](https://www.qemu.org) on top of the Windows hypervisor via the built-in Windows Hypervisor Platform feature. It does not require Hyper-V Manager and works side by side with WSL 2 and Windows Sandbox.

## 1. Download Petribox

Download the zip from the [latest release](https://github.com/KuchiSofts/petribox/releases/latest) and unpack it anywhere. The zip contains four files; keep them in the same folder:

- `Petribox.exe` (the desktop app)
- `petri.exe` (the command-line tool)
- `petribox-agent` (the static helper installed into Linux guests)
- `petribox-agent.exe` (the static helper installed into Windows guests)

Optionally add that folder to your `PATH` so you can run `petri` from any terminal.

To compile from source instead, see [Building from source](Building-from-Source).

## 2. Check your PC and install QEMU

You can run setup in `Petribox.exe` (it checks your PC automatically and shows setup buttons when anything is missing) or from a terminal:

```powershell
petri setup
```

<p align="center"><img src="images/setup.gif" width="760" alt="petri setup reports QEMU 11.1.0, the hypervisor platform on, and the PC ready"></p>

Setup checks two things and never downloads or changes anything without your confirmation:

1. QEMU 11.1.0: if missing, setup offers to download the official Windows build (197 MB download, about 1.2 GB on disk), verifies it against a SHA-512 checksum compiled into Petribox, and installs it inside Petribox's own folder without administrator privileges.
2. Windows Hypervisor Platform: if this built-in Windows feature is turned off, setup offers to enable it so QEMU can run sandboxes at full speed. Windows prompts once for administrator permission and requires a restart afterward.

Use `petri setup --yes` to accept prompts automatically, or `petri setup --json` for scripts.

Already have QEMU 11.1 or newer? Petribox searches in order: `PETRIBOX_QEMU_DIR`, its own `engines\` folder, absolute entries on `PATH`, and `C:\Program Files\qemu`.

## 3. Build an OS image

For Ubuntu 26.04, click "Download and set up" in `Petribox.exe` or run:

```powershell
petri image build ubuntu
```

<p align="center"><img src="images/build.gif" width="760" alt="petri image build ubuntu runs through its stages and finishes with the image size"></p>

Ubuntu takes 5 to 15 minutes once. The resulting image is about 2.1 GB on disk and uses about 690 MB of RAM when idle (`petri image list` shows both).

For Windows 11 (90-day Enterprise Evaluation, for testing), run:

```powershell
petri image build windows11
```

See [Windows 11](Windows-11) for the evaluation license terms, download size (9 GB), and build steps. To install your own OS from an `.iso` file instead, see [Your own ISO](Own-ISO).

Next: [The Petribox app](Petribox-App) or [Quick start](Quick-Start).

## Updating Petribox

To check for or install a newer release of Petribox:

```powershell
petri update --check
petri update
```

`petri update` downloads the four release programs over HTTPS, checks them against `SHA256SUMS`, verifies their GitHub build attestations with the [GitHub CLI](https://cli.github.com/) (`gh`), and swaps them atomically with rollback on failure. Close and reopen `Petribox.exe` after an update; running sandboxes keep running.

## Uninstalling Petribox

Delete `%LOCALAPPDATA%\petribox` (or the folder `PETRIBOX_HOME` points to) and the folder where you unpacked the four Petribox files. Nothing else is installed on Windows.
