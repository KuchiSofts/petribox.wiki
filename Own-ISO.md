# Your own system from an ISO

`petri image build custom --iso <file>` installs an operating system from an installer ISO you already have, such as a Linux distribution or your own Windows installation media. You install it by hand in the Petribox window, the same way you would on a new PC. When you shut the system down from inside, Petribox keeps the disk as the `custom` image. Every sandbox started from it begins from that state and is thrown away when it closes, just like any other sandbox.

Petribox changes nothing inside the installed system: no trimming, no agent, and no settings changes.

## Building the image

```powershell
petri image build custom --iso D:\isos\alpine-3.21.iso
```

| Option | Default | What it does |
|---|---|---|
| `--iso <file>` | required | Installer image. Only a file whose name ends in `.iso` is accepted. Attached as a read-only CD. |
| `--kind windows\|other` | `other` | `windows` applies the CPU setup Windows needs under WHPX, puts the disk on a controller Windows setup sees without extra drivers, and starts a new QEMU process for each restart during setup. |
| `--firmware uefi\|bios` | `uefi` | Use `bios` for older systems that cannot start under UEFI. |
| `--disk <size>` | `64G` | Size of the new virtual disk, from `512M` to `4096G`. The file grows only as the system writes to it. |
| `--net internet\|none\|host` | `internet` | Network mode during installation. `internet` reaches the public internet without exposing your PC or local network. |

The build requires `Petribox.exe` next to `petri.exe` so the installer can be shown in a window.

What happens during the build:

1. Petribox checks the ISO and computes its SHA-256 checksum.
2. An empty virtual disk is created and the installer opens in a Petribox window.
3. You install the system normally. For `--kind other`, the virtual disk is tried before the CD on restart, so the installed system boots once written.
4. When the system is configured the way you want, shut it down from inside the guest.
5. Petribox seals the disk (and any UEFI variables written by the installer) as the read-only `custom` image.

Closing the window, pressing Ctrl+C, or running `petri stop` cancels the install and keeps nothing. A Windows install that restarts more than 20 times is stopped and discarded.

There is one `custom` image at a time. To replace it, run `petri image remove custom` and build again.

## Windows media

Windows 11 setup checks for a TPM and Secure Boot, which the custom ISO machine does not provide, so standard Windows 11 setup stops with "This PC can't run Windows 11". For Windows 11, use `petri image build windows11` instead (see [Windows 11](Windows-11)).

## Running a custom sandbox

```powershell
petri run custom
```

Because a custom system has no Petribox guest agent, Petribox cannot detect when its desktop is ready. The sandbox is reported as started immediately, and its screen shows boot progress. For the same reason, agent-backed features are not available in `custom` sandboxes and return error code `no_agent`:

- `petri copy` (in) and `petri copy-out`
- `petri exec` and `petri watch`
- Guest CPU, memory, and disk usage figures

The window, network modes (`internet`, `none`, `host`), saved sandboxes (`--keep`), `petri screenshot`, and `petri stop` work the same as for any other system.

## Making it the default

Running `petri run` with no system name starts the system set in `settings.toml` inside the Petribox data folder:

```toml
default_system = "custom"
```

If `default_system` is missing or unknown, `petri run` defaults to `ubuntu`.

## What Petribox stores

The image's `manifest.json` records only the ISO filename and its SHA-256 hash, never the folder path where the ISO lived. The ISO itself is not copied. Both the disk and UEFI variable store are read-only; each sandbox writes to its own copy-on-write overlay.

## Licenses

You are responsible for the license of any operating system you install from your own ISO.
