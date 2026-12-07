# How it works

```mermaid
flowchart LR
    cli["petri (CLI)"] -- "local socket, user-only folder" --> sup["supervisor<br/>one per sandbox"]
    sup -- "QMP" --> qemu["QEMU + Windows Hypervisor Platform"]
    qemu --> guest["guest system"]
    guest -- "ready report<br/>(CPU, memory, CPU name)" --> sup
    img[("read-only image")] --> overlay[("temporary disk<br/>deleted on close")]
    overlay --> qemu
```

## The life of a sandbox

1. `petri run` checks the request and becomes the sandbox's supervisor. With `--detach` it starts the supervisor as a separate background process instead and returns once the sandbox is ready. Every sandbox has its own supervisor, so one crashing sandbox cannot take others with it.
2. The supervisor makes a run folder named after the sandbox's id, readable only by your account, and creates a temporary disk there on top of the read-only image.
3. It starts QEMU inside a Windows job object set to kill everything in it when the job closes. QEMU therefore cannot outlive its supervisor.
4. QEMU boots the image's kernel directly, without firmware menus or a boot loader, under the Windows hypervisor.
5. A small service in the guest waits until the desktop is drawn and then reports the guest's CPU count, memory and CPU name over a private virtual serial port. Only then is the sandbox `ready`.
6. When the window closes, `petri stop` runs or the terminal goes away, the supervisor ends QEMU, deletes the temporary disk and removes the run folder.

## Talking to a sandbox

`petri list`, `stop` and `screenshot` talk to the supervisor over a Unix domain socket in the run folder. QEMU's own control channel (QMP) and the guest's serial port are sockets in the same folder. None of them is a network port, so nothing else on your network can reach them, and the folder's permissions keep other accounts on the PC out.

## When something crashes

If a supervisor dies, the job object takes QEMU with it. The next `petri list`, `petri run` or `petri stop` looks for run folders whose supervisor is gone and deletes them, including the temporary disk. Only folders named like Petribox ids are ever touched.

## The image

An image is a QEMU disk file (qcow2), the kernel and its initial ramdisk, and a small `manifest.json` that records where it came from, its checksum, its size and its idle memory. The disk file is marked read-only once it is built. Sandboxes never write to it; their changes go to the temporary disk, which is deleted when they close.
