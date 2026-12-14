# Security model

Security is the first rule of Petribox. This page explains what a sandbox can and cannot reach. If you find a vulnerability, report it privately via [SECURITY.md](https://github.com/KuchiSofts/petribox/security/policy).

## The isolation boundary

Each sandbox is a full hardware-virtualized virtual machine. Guest code runs on its own kernel and virtual hardware under the Windows hypervisor, never directly on your Windows host. By default, everything the guest writes goes to a temporary copy-on-write disk that is deleted when the sandbox closes.

## What a sandbox cannot reach

- Your files: no folder of your PC is shared with the guest. Drag-and-drop and `petri copy` send files one way onto the guest's Desktop; the guest cannot ask for host files, and symlinks or junctions inside copied folders are skipped and listed.
- Host peripherals: clipboard, microphone, camera, printers, and USB devices are never attached.
- Your PC and local network (default): the default `internet` network mode blocks your PC, `localhost`, your host's subnets and gateways, private and reserved IP ranges, and local DNS names.
- The base image: marked read-only once built; each sandbox writes to its own overlay disk.
- Other sandboxes: each sandbox has its own disk, run folder, supervisor process, and QEMU instance.
- Sandbox control channels: QMP, VNC, virtio-serial agent, and supervisor sockets are local Unix domain sockets inside a single-user ACL folder, never listening on TCP ports.

## Safe copy-out (`petri copy-out`)

Copy-out only runs when you explicitly request a guest path from the host. To protect your PC from hostile guest files:

- Destination must be a brand-new host folder that does not exist yet; existing files are never overwritten.
- Files stage in a temporary `.petri-partial` directory and move into place only after every file's SHA-256 checksum matches. Any error or cancel deletes the staging directory so nothing is kept.
- Inside the guest, the agent refuses paths outside the user's home and never follows symlinks or NTFS junctions (`O_NOFOLLOW` on Linux, `FILE_FLAG_OPEN_REPARSE_POINT` on Windows).
- Every landed file receives Windows' Mark-of-the-Web (`Zone.Identifier` with `ZoneId=3`).
- Files that Windows Explorer opens or runs automatically (`.lnk`, `.url`, `.scf`, `.library-ms`, `.searchconnector-ms`, `desktop.ini`) have `.txt` appended.
- Total transferred bytes and item counts are capped (`--max`, default `1G`).

## Network modes

| Mode | What the guest can reach |
|---|---|
| `internet` (default) | Public internet addresses only. Petribox's `#![forbid(unsafe_code)]` userspace network (`petribox-net`) rejects loopback, link-local, RFC 1918, CGNAT, ULA, multicast, the host's active subnets and gateways (re-checked when interfaces or VPNs change), and local DNS names, including public hostnames that resolve to private IPs. |
| `none` (`--no-net`) | Nothing. No virtual network device is attached. |
| `host` | The public internet, this PC (including `localhost` services), and your local network via QEMU user-mode networking. Use only for trusted workloads; highlighted in amber in the Petribox app. |

## Guarding the host from untrusted guest input

- Every value received from the guest agent (CPU name, copied item names, command output, frame headers, paths) is validated and length-bounded before use. Terminal control codes and bidi overrides are stripped via `petribox_core::text::for_terminal` so a guest cannot inject escape sequences (such as OSC 52 clipboard writes) into your host terminal.
- On Windows 11, the guest agent runs elevated inside the guest so it can open the virtio serial device. Because the agent only answers host requests over virtio-serial and has no host access, elevation inside the guest exposes nothing on your PC.
- Guest VNC updates are decoded in safe Rust with strict screen-size and rectangle-bounds checks; server clipboard and bell messages are ignored.
- Release update checks build the release page URL from a validated `v?x.y.z` version tag and ignore network-supplied URLs. `petri update` downloads only the release `SHA256SUMS` and the four Petribox executables from `KuchiSofts/petribox`, checks every SHA-256 digest, verifies GitHub build attestations via `gh` (resolved only from absolute `PATH` entries so a file in the current directory cannot spoof `gh`), holds an update lock, and rolls back if any rename fails.

## Guarding Petribox's own files

- The data folder and every run folder are created in a single Windows API call with a single-user ACL (full access for your account only; zero access for other local accounts).
- QEMU is downloaded over HTTPS, verified against a compiled-in SHA-512 digest, and installed without administrator rights.
- OS images are verified against pinned SHA-256 checksums; mismatched files are deleted immediately.
- Relative `PATH` entries are ignored when locating QEMU so a binary placed in the current working directory cannot masquerade as QEMU.
- Printed output and logs automatically scrub your home directory to `~`.

## Limits

A virtual machine is a strong wall, not an absolute proof. A bug in QEMU, virtual devices, or the Windows hypervisor could still allow an escape. Keep Windows, QEMU, and Petribox up to date.
