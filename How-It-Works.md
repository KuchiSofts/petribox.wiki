# How it works

```mermaid
flowchart LR
    cli["petri (CLI)"] -- "local socket, user-only ACL" --> sup["supervisor<br/>one per sandbox"]
    sup -- "QMP" --> qemu["QEMU + Windows Hypervisor Platform"]
    qemu --> agent
    app["Petribox app"] -- "screen, keys, mouse<br/>(VNC over local socket)" --> qemu
    agent["petribox-agent<br/>(in guest)"] -- "ready report, stats,<br/>copy-in (virtio serial)" --> sup
    sup -- "petribox-net<br/>(internet only)" --> net(("Internet"))
    img[("read-only image")] --> overlay[("temporary disk<br/>deleted on close")]
    overlay --> qemu
```

## The life of a sandbox

1. `petri run` (or `Petribox.exe run`) validates the configuration and starts a dedicated supervisor process for that sandbox. Because each sandbox has its own supervisor, one failing sandbox cannot take down others.
2. The supervisor creates `<data>\run\<id>` with a single-user Windows ACL and creates a copy-on-write qcow2 overlay disk on top of the read-only base image (or opens `<data>\sandboxes\<name>\disk.qcow2` for a saved sandbox).
3. In default `internet` mode, the supervisor starts `petribox-net` on a local socket pair to filter all guest packets and DNS queries before relaying public internet traffic.
4. The supervisor starts QEMU inside a Windows kill-on-close job object (using `CREATE_SUSPENDED` so QEMU joins the job before executing a single instruction). QEMU therefore cannot outlive its supervisor.
5. Throwaway Ubuntu sandboxes boot the exported Linux kernel directly without a ramdisk (mounting `/dev/vda1` directly, about 10.2 s median cold start; older images that list a ramdisk in their manifest still boot with it). Saved sandboxes boot via UEFI/GRUB so guest kernel upgrades take effect.
6. Inside the guest, `petribox-agent` waits until GNOME draws the desktop, sends the `Hello` / ready report (CPU count, RAM, CPU model) over the private virtio-serial port, and then serves stats and one-way copy-in requests.
7. `Petribox.exe` connects to QEMU's local VNC socket on a background thread and uploads only changed screen rectangles, keeping idle CPU near 0%.
8. When the window closes, `petri stop` runs, or the owner exits, the supervisor shuts down QEMU, deletes the temporary overlay disk, and removes the run folder.

## Local sockets only

Control (`ctl.sock`), QMP (`qmp.sock`), VNC (`vnc.sock`), guest agent (`agent.sock`), and userspace network (`net.sock`) all use local Unix domain sockets inside the user-only run folder, never TCP ports.

## Crash recovery

If a supervisor dies unexpectedly, the Windows job object terminates QEMU immediately. The next `petri list`, `petri run`, `petri stop`, or `Petribox.exe` poll detects unlocked stale run folders and sweeps them cleanly. Only valid 8-hex-digit Petribox run folders are ever touched.

## Base images

An image folder holds the read-only golden `disk.qcow2`, exported `vmlinuz` (and `initrd.img` on older images), `last-build.log`, and `manifest.json` (source URL or ISO filename, checksums, disk bytes, idle memory, and agent protocol version).
