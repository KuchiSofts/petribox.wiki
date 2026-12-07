# Installation

## What your PC needs

| | Needed |
|---|---|
| System | Windows 11, 64-bit |
| Processor | Hardware virtualization (Intel VT-x or AMD-V) turned on in the firmware settings |
| Memory | 8 GB or more. A sandbox takes 4 GB by default, and you can give it less |
| Disk | About 6 GB free: 1.2 GB for QEMU and 3.6 GB for the Ubuntu image and its download |
| Network | For the first setup and for building an image. Starting a sandbox works offline |

Petribox runs virtual machines with [QEMU](https://www.qemu.org) on top of the Windows hypervisor, through the Windows feature "Windows Hypervisor Platform". It does not need Hyper-V Manager, and it works next to WSL 2 and Windows Sandbox.

## 1. Get `petri`

There are no prebuilt downloads yet; the first release will have them. Until then, build it from source. You need [Rust](https://rustup.rs) and Git:

```powershell
git clone https://github.com/KuchiSofts/petribox
cd petribox
cargo build --release
```

The program is `target\release\petri.exe`. Copy it to a folder on your `PATH`, or run it from there. The Rust version is pinned in `rust-toolchain.toml`, and `rustup` installs it for you.

## 2. Run setup

```powershell
petri setup
```

<p align="center"><img src="images/setup.gif" width="760" alt="petri setup reports QEMU 11.1.0, the hypervisor platform on, and the PC ready"></p>

Setup checks two things and fixes what it can:

1. QEMU. If it is missing, setup offers to download QEMU 11.1.0 from its official Windows build (197 MB), checks the file against a SHA-512 sum built into Petribox, and installs it into Petribox's own folder. It runs the installer as you, without an administrator prompt.
2. The Windows Hypervisor Platform feature. If it is off, setup offers to turn it on. That step asks for administrator rights once, and Windows needs a restart afterwards.

Setup asks before it downloads or changes anything. `petri setup --yes` answers yes for you, and `petri setup --json` prints the result for scripts.

Already have QEMU 11.1 or newer installed? Petribox looks in `PETRIBOX_QEMU_DIR`, then in its own engines folder, then on your `PATH` (absolute folders only), then in `C:\Program Files\qemu`.

## 3. Build the Ubuntu image

```powershell
petri image build ubuntu
```

<p align="center"><img src="images/build.gif" width="760" alt="petri image build ubuntu runs through its stages and finishes with the image size"></p>

This happens once and takes 5 to 15 minutes. Petribox:

1. Downloads the official Ubuntu 26.04 cloud image from cloud-images.ubuntu.com and checks it against Ubuntu's published SHA256SUMS.
2. Boots it once to install a small GNOME desktop and remove what a test machine does not need: snap, crash reporting, automatic updates, update notifiers, the popularity contest, man pages and the SSH server, then 92 more packages in a second pass that is checked with a dry run first so it can never take the kernel or the desktop with it.
3. Boots it a second time to check that the desktop comes up, measures its idle memory, and packs the disk.
4. Saves the kernel next to the disk so sandboxes can start it directly.

The result is about 2.1 GB on disk, and the desktop uses about 690 MB of memory at idle. `petri image list` shows both.

Next: [Quick start](Quick-Start).

## Removing Petribox

Delete `%LOCALAPPDATA%\petribox` (or the folder `PETRIBOX_HOME` points to) and `petri.exe`. Nothing else is installed. If setup turned on the Windows Hypervisor Platform feature, you can turn it off again in "Turn Windows features on or off".
