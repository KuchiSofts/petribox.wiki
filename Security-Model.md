# Security model

Security is the first rule of Petribox. This page explains plainly what a sandbox can and cannot reach. If you find a vulnerability, report it privately via [SECURITY.md](https://github.com/KuchiSofts/petribox/security/policy).

## The isolation boundary

Each sandbox is a full hardware-virtualized virtual machine. Guest code runs on its own kernel and virtual hardware under the Windows hypervisor — never directly on your Windows host. By default, everything the guest writes goes to a temporary copy-on-write disk that is deleted when the sandbox closes.

## What a sandbox cannot reach

- **Your files:** No host directory is shared with the guest. Drag-and-drop and `petri copy` send files strictly one way onto the guest's Desktop; the guest cannot request files from your PC, and symlinks inside copied folders are skipped rather than followed.
- **Host peripherals:** Clipboard, microphone, camera, printers, and USB devices are never attached.
- **Your PC and local network (default):** The default `internet` network mode blocks your PC, `localhost`, your host's subnets and gateways, private/reserved IP ranges, and local DNS names.
- **The base image:** Marked read-only once built; each sandbox writes to its own overlay disk.
- **Other sandboxes:** Each sandbox has its own disk, run folder, supervisor process, and QEMU instance.
- **Sandbox control channels:** QMP, VNC, virtio-serial agent, and supervisor sockets are local Unix domain sockets inside a single-user ACL folder — never listening on TCP ports.

## Network modes

| Mode | What the guest can reach |
|---|---|
| `internet` *(default)* | Public internet addresses only. Petribox's own `#![forbid(unsafe_code)]` userspace network (`petribox-net`) rejects loopback, link-local, RFC 1918, CGNAT, ULA, multicast, the host's own active subnets/gateways (re-checked when interfaces/VPNs change), and local DNS names — including public hostnames that resolve to private IPs. |
| `none` (`--no-net`) | Nothing. No virtual network device is attached. |
| `host` | The public internet, this PC (including `localhost` services), and your local network via QEMU user-mode networking. Use only for trusted workloads; highlighted in amber in the Petribox app. |

## Guarding the host from untrusted guest input

- Every value received from the guest agent (CPU name, copied item names, frame headers, paths) is validated and length-bounded before use. Terminal control codes are stripped so a guest cannot inject escape sequences (such as OSC 52 clipboard writes) into your host terminal.
- Guest VNC updates are decoded in safe Rust with strict screen-size and rectangle-bounds checks; server clipboard and bell messages are ignored.
- Release update checks build the release page URL strictly from a validated `v?x.y.z` version tag rather than trusting network-supplied URLs.

## Guarding Petribox's own files

- The data folder and every run folder are created in a single Windows API call with a single-user ACL (full access for your account only; zero access for other local accounts).
- QEMU is downloaded over HTTPS, verified against a compiled-in SHA-512 digest, and installed without administrator rights.
- OS images are verified against their official publisher checksums; mismatched files are deleted immediately.
- Relative `PATH` entries are ignored when locating QEMU so a binary placed in the current working directory cannot masquerade as QEMU.
- Printed output and logs automatically scrub your home directory to `~`.

## Limits

A virtual machine is a strong wall, not an absolute proof. A bug in QEMU, virtual devices, or the Windows hypervisor could still allow an escape. Keep Windows, QEMU, and Petribox up to date.
