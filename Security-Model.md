# Security model

Security is the first rule of this project. This page says plainly what a sandbox can and cannot do, including the parts that are not finished yet. If you find a way around any of it, please report it privately as described in [SECURITY.md](https://github.com/KuchiSofts/petribox/security/policy).

## The wall

Each sandbox is a full virtual machine. Programs inside it run on their own kernel, on virtual hardware, under the Windows hypervisor. They do not run on your Windows at all, so a virus opened inside a sandbox infects the sandbox's own system, which is deleted when it closes.

## What a sandbox cannot reach

- Your files. No host folder is shared with a sandbox, and there is no drag and drop or shared clipboard yet.
- Your clipboard, microphone, camera, printers and USB devices. None of them is connected to the virtual machine.
- The base image. It is read-only; each sandbox writes to its own temporary disk.
- Other sandboxes. Each has its own disk and its own QEMU process.
- The sandbox controls. They are sockets in a run folder that only your account can open, not network ports.

## What a sandbox can reach, with networking on

Networking is on by default, through QEMU's user-mode network. With it, a sandbox can reach:

- The internet.
- Machines on your local network.
- Services listening on your own PC, including ones bound to `localhost`.

QEMU's user-mode network has no switch to block the last two. For software you do not trust, start the sandbox with `--no-net`, or set `mode = "none"` in a config file. A network mode that allows the internet but blocks your PC and your local network is the first item of the next step.

## Guarding the host from the guest's output

The only text a guest sends to the host is a short ready report. Petribox reduces the CPU name in it to printable ASCII of at most 47 characters before it is printed, so a program in the guest cannot send terminal escape codes to your terminal. Console output shown during an image build is filtered the same way.

## Guarding Petribox's own files

- The data folder and every run folder are created with a single permission entry: full access for your account, and nothing for other accounts. They are created that way in one Windows call, so they never exist with wider permissions, not even for a moment.
- QEMU is downloaded over HTTPS and checked against a SHA-512 sum built into Petribox before it runs. It runs as you, never as administrator.
- System images are checked against their publisher's checksums; a file that does not match is deleted.
- QEMU is never taken from a relative folder on your `PATH`, so a program left in the folder you start `petri` from cannot pose as QEMU.
- Paths that Petribox prints or logs show your home folder as `~`.

## Limits

A virtual machine is a strong wall, and it is not a proof. A bug in QEMU, in the virtual devices or in the Windows hypervisor could let a program out. Keep Windows and Petribox up to date. Petribox is young and has not had an outside security review yet.
