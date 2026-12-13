# Windows 11 sandboxes

`petri image build windows11` builds a Windows 11 image locally on your PC. Petribox never hosts or bundles any Microsoft file; everything is downloaded directly from its publisher during the build.

## What the build downloads

| File | From | Size | Verification |
|---|---|---|---|
| Windows 11 Enterprise Evaluation, 26H2, en-US, x64 | Microsoft Evaluation Center (`go.microsoft.com/fwlink/?LinkId=2382600`) | 8.2 GB | SHA-256 published by Microsoft in KB5130867, pinned in Petribox |
| virtio-win 0.1.302 (QEMU virtual hardware drivers) | fedorapeople.org, virtio-win project | 837 MB | SHA-256 pinned in Petribox |

The virtio-win project does not publish an official hash or signature for its ISO, so the pinned SHA-256 was recorded from a maintainer download. A changed file on the server is refused, though this check is weaker than a publisher-published hash.

When Microsoft replaces the evaluation build, the SHA-256 check fails and the build stops with `"Microsoft published a new Windows 11 build; update Petribox"`.

## License and single-sandbox limit

Windows 11 Enterprise Evaluation carries Microsoft's license terms. Before downloading anything, `petri image build windows11` shows a short summary and asks you to type `yes` (or pass `--accept-license` in scripts).

- The evaluation is for testing and demonstrations only. It may not be used for commercial, non-profit, or revenue-generating work, or after 90 days.
- One license covers one running copy, so Petribox allows one running Windows 11 sandbox at a time. Starting a second one fails with error code `busy` until the first is closed.
- Microsoft collects data as described in its privacy statement.
- In the United States, disputes go to binding individual arbitration.

Read the full terms at <https://aka.ms/useterms> or inside a sandbox under Settings > System > About.

## Building the image

```powershell
petri image build windows11
```

In scripts or CI (after reading and accepting the terms):

```powershell
petri image build windows11 --accept-license --json
```

How the build works:

1. Creates a 64 GB virtual disk.
2. Builds a small FAT USB stick image (`PETRISETUP`) holding the answer file, setup scripts, and `petribox-agent.exe`.
3. Boots QEMU with the Windows ISO, the virtio-win ISO, and the setup stick, with no network so setup does not pull updates or ask for a Microsoft account.
4. Installs Windows unattended with local user `tester` (no password, automatic sign-in) and computer name `SANDBOX`. Setup restarts around four times; Petribox runs QEMU with `-no-reboot` and starts a fresh QEMU process for each restart under WHPX.
5. On first sign-in, installs virtio drivers and `petribox-agent.exe`, applies documented trim policies, waits 45 seconds to measure idle memory, and shuts down.
6. Packs the disk into a read-only image.

On a desktop PC with an NVMe drive, the install after the 9 GB download takes about 14 minutes. The finished image is about 10 to 11 GB on disk and uses about 2.7 GB of RAM when idle. Cold startup to a ready desktop takes about 30 seconds.

### Skipped setup checks

Windows 11 setup requires a TPM 2.0 and Secure Boot, which QEMU on Windows does not provide. The answer file sets `BypassTPMCheck`, `BypassSecureBootCheck`, and `BypassRAMCheck` under `HKLM\SYSTEM\Setup\LabConfig` during install. Microsoft does not document these values.

### Documented trim policies

Only documented policies under `HKLM\SOFTWARE\Policies\Microsoft` are applied:

- Telemetry set to its lowest level (`AllowTelemetry = 0`).
- Consumer apps, tips, suggestions, web search, Cortana, OneDrive sync, and widgets turned off.
- Windows Update and Delivery Optimization disabled (rebuild the image to update).
- Search indexing disabled and non-essential inbox Store apps removed, keeping Store, Calculator, Notepad, Paint, Photos, Terminal, and Windows Security.
- Windows Defender real-time protection stays enabled; sample submission is turned off.

## Inside a Windows 11 sandbox

The guest agent starts at sign-in as `tester` with administrator rights because Windows allows only an elevated process to open the virtio serial device. Programs started with `petri exec` run elevated inside the guest, so installers do not stall on UAC prompts. Nothing inside the guest can reach your host PC.

`petri copy`, `petri exec`, `petri watch`, `petri copy-out`, and `petri screenshot` all work on Windows 11 sandboxes just as they do on Ubuntu.
