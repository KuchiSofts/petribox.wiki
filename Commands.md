# Commands

Every `petri` command accepts `--json`. With `--json`, the command prints exactly one JSON value and nothing else. Exit code `0` means success and `1` means failure; on failure the JSON is `{"error":{"code":"...","message":"..."}}`. See [Troubleshooting](Troubleshooting) for every error code.

## `petri setup`

Checks that this PC can run sandboxes and installs what is missing.

| Option | Meaning |
|---|---|
| `--yes` | Install QEMU / enable Windows Hypervisor Platform without prompting |
| `--json` | Print the result as JSON |

See [Installation](Installation#2-check-your-pc-and-install-qemu) for details.

## `petri image build <os>`

Downloads an OS from its official publisher, verifies its checksums, and builds a trimmed base image (5 to 15 minutes, once per system). Today `ubuntu` is available. Existing images are never overwritten; remove first to rebuild.

| Option | Meaning |
|---|---|
| `-q`, `--quiet` | Suppress build progress output on stderr |
| `--json` | Print the manifest and any budget warnings as JSON |

## `petri image list`

Lists built images with release, disk size, idle memory, and build timestamp.

## `petri image remove <os>`

Deletes an image and its cached download. Refuses while a sandbox of that system is running, a kept sandbox uses it, or a build is in progress.

## `petri run <os or config.toml>`

Starts a sandbox from a system name (such as `ubuntu`) or a [config file](Config-Files).

| Option | Meaning | Default |
|---|---|---|
| `--cpus <n>` | CPUs the guest gets | `4` |
| `--memory <size>` | Guest memory (`2G`, `2048M`, minimum `512M`) | `4G` |
| `--display <WxH>` | Screen size (`640x480` to `7680x4320`) | `1920x1080` |
| `--cpu-name <text>` | Guest-visible CPU name (up to 47 printable ASCII chars) | Host CPU name |
| `--net <mode>` | `internet`, `none`, or `host` (see [Security model](Security-Model)) | `internet` |
| `--no-net` | Shorthand for `--net none` | — |
| `--headless` | Open no window | Opens `Petribox.exe` when present |
| `--detach` | Return once the desktop is ready and leave the sandbox running | Wait until closed |
| `--json` | Print JSON | Plain text |

Without `--detach`, `petri run` stays attached until the sandbox closes. Closing the window, pressing Ctrl+C, or closing the terminal ends the sandbox and deletes its temporary disk.

With `--detach`, `petri run` waits up to 180 seconds for the desktop ready report, prints the sandbox ID (and guest facts), and exits `0`.

## `petri list`

Lists running sandboxes (`ID`, `OS`, `STATE`, `UPTIME`, `KEPT`) and cleans up any folders left by crashed sandboxes. States are `starting`, `ready`, `unresponsive`, and `closing`.

## `petri stop <id>`

Stops a running sandbox and waits until its files are cleaned up.

| Option | Meaning |
|---|---|
| `--all` | Stop every running sandbox |
| `--force` | Stop immediately without waiting for a saved sandbox's graceful shutdown (also cuts an in-progress shutdown short) |

Throwaway sandboxes stop immediately. Saved sandboxes are asked to shut down cleanly for up to 90 seconds unless `--force` is given.

## `petri copy <id> <paths...>`

Copies one or more host files or folders one-way onto the guest's Desktop (`~/Desktop`). Every file is written to a temporary staging file and renamed only after its SHA-256 matches. Symlinks inside folders are skipped and reported.

## `petri screenshot <id> <file.png>`

Saves the guest's screen as a PNG file. Works for both windowed and headless sandboxes.

## `petri reset <name>`

Deletes the disk of a saved sandbox so its next run starts clean. Refuses while that sandbox is running.

## `Petribox.exe` commands

```powershell
Petribox.exe                                    # open the home screen
Petribox.exe run ubuntu [--cpus ...] [--keep name]  # start a sandbox window
Petribox.exe view <id>                          # attach a window to a running sandbox
```

## Environment variables

| Variable | Meaning |
|---|---|
| `PETRIBOX_HOME` | Data folder location. Default: `%LOCALAPPDATA%\petribox` |
| `PETRIBOX_QEMU_DIR` | Folder containing `qemu-system-x86_64.exe` to use instead of the installed engine |
| `PETRIBOX_ACCEL` | QEMU accelerator (default `whpx`; `tcg` runs in software without WHPX, much slower) |
| `PETRIBOX_CPU_BASE` | Base QEMU CPU model (default `host`; use `max` with `PETRIBOX_ACCEL=tcg`) |
