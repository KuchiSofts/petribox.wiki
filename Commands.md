# Commands

Every command takes `--json`. With it, the command prints exactly one JSON value and nothing else. Exit code 0 means success and 1 means failure; on failure the JSON is `{"error":{"code":"...","message":"..."}}`. The codes are listed in [Troubleshooting](Troubleshooting).

## petri setup

Checks that this PC can run sandboxes and installs what is missing.

| Option | Meaning |
|---|---|
| `--yes` | Install what is missing without asking first |
| `--json` | Print the result as JSON |

See [Installation](Installation#2-run-setup) for what it checks.

## petri image build &lt;os&gt;

Downloads a system and prepares it. Takes 5 to 15 minutes, once per system. Today `ubuntu` is the only system. An image that is already built is never overwritten; remove it first.

## petri image list

Shows the built images, their size on disk, the memory the desktop uses at idle, and when each was built.

## petri image remove &lt;os&gt;

Deletes an image and its download. It refuses while a sandbox of that system is running or a build is in progress.

## petri run &lt;os or config file&gt;

Starts a sandbox from a system name such as `ubuntu`, or from a [config file](Config-Files).

| Option | Meaning | Default |
|---|---|---|
| `--cpus <n>` | CPUs the guest gets | 4 |
| `--memory <size>` | Guest memory, such as `2G` or `2048M`, at least 512M | 4G |
| `--display <WxH>` | Screen size, from 640x480 to 7680x4320 | 1920x1080 |
| `--cpu-name <text>` | The CPU name the guest sees, up to 47 plain ASCII characters | the host's |
| `--no-net` | Give the guest no network at all | network on |
| `--headless` | Open no window | a window |
| `--detach` | Return once the desktop is on screen and leave the sandbox running | wait until it closes |
| `--json` | Print JSON | text |

Without `--detach`, `petri run` stays in the foreground until the sandbox closes. Closing the window, pressing Ctrl+C or closing the terminal all end the sandbox and delete its disk.

With `--detach`, the command waits until the guest reports that its desktop is drawn, prints the sandbox id and returns. If the guest does not report within 180 seconds, the sandbox keeps running and the command exits with 1, so you can look at it with `petri screenshot`.

## petri list

Shows the running sandboxes: id, system, state, uptime, and the name of the kept disk if there is one. It also cleans up what crashed sandboxes left behind.

The states are `starting`, `ready`, `unresponsive` (the guest has not reported yet) and `closing`.

## petri stop &lt;id&gt;

Closes one sandbox and waits until its files are gone.

| Option | Meaning |
|---|---|
| `--all` | Close every running sandbox |
| `--force` | Do not wait for a guest that keeps its data to shut down |

A throwaway sandbox is switched off at once, since its disk is deleted anyway. A sandbox that keeps its data is asked to shut down cleanly first, for up to 90 seconds.

## petri screenshot &lt;id&gt; &lt;file.png&gt;

Saves a picture of the sandbox's screen as PNG, also for headless sandboxes.

## petri reset &lt;name&gt;

Deletes the disk of a sandbox that keeps its data, so its next start is clean again. It refuses while that sandbox is running.

## Environment variables

| Variable | Meaning |
|---|---|
| `PETRIBOX_HOME` | The data folder. Default: `%LOCALAPPDATA%\petribox` |
| `PETRIBOX_QEMU_DIR` | A folder with `qemu-system-x86_64.exe` to use instead of the one setup installed |
| `PETRIBOX_ACCEL` | QEMU's accelerator. Default `whpx`. `tcg` emulates the CPU in software: much slower, but it works without the Windows Hypervisor Platform |
| `PETRIBOX_CPU_BASE` | The CPU model the guest's CPU is built from. Default `host`. Use `max` together with `PETRIBOX_ACCEL=tcg` |
