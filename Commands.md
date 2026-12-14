# Commands

Every `petri` command accepts `--json`. With `--json`, the command prints JSON output and exits `0` on success or `1` on failure with `{"error":{"code":"...","message":"..."}}`. See [Troubleshooting](Troubleshooting) for every error code.

## `petri setup`

Checks that this PC can run sandboxes and installs what is missing.

| Option | Meaning |
|---|---|
| `--yes` | Install QEMU / enable Windows Hypervisor Platform without prompting |
| `--json` | Print the result as JSON |

See [Installation](Installation#2-check-your-pc-and-install-qemu) for details.

## `petri image build <os>`

Downloads an OS from its official publisher, verifies its checksums, and builds a trimmed base image (`ubuntu` takes 5 to 15 minutes; `windows11` takes about an hour including the 9 GB download, see [Windows 11](Windows-11)), or installs your own ISO (`custom`, see [Your own ISO](Own-ISO)). Existing images are never overwritten; remove first to rebuild.

| Option | Meaning |
|---|---|
| `-q`, `--quiet` | Suppress build progress output on stderr |
| `--accept-license` | Accept Microsoft's Windows 11 Enterprise Evaluation license terms without prompting (required for `--json` or non-interactive runs) |
| `--iso <file>` | Installer `.iso` file for `custom` builds (attached as a read-only CD) |
| `--kind <windows\|windows-7\|windows-xp\|other>` | Guest profile for `custom` builds (default `other`). `windows-7` and `windows-xp` get an old PC with BIOS |
| `--trim <standard\|super>` | Install your own Windows 10 or 11 with no clicks and trim it (needs `--kind windows`). Your product key, if any, is read from `PETRIBOX_PRODUCT_KEY` |
| `--edition <pro\|education\|enterprise\|first>` | Edition to install with `--trim` when you give no key (default `pro`) |
| `--language <tag>` | The ISO's language with `--trim`, such as `de-DE` (default `en-US`) |
| `--firmware <uefi\|bios>` | Firmware for `custom` builds (default `uefi`) |
| `--disk <size>` | Virtual disk size for `custom` builds (`512M` to `4096G`, default `64G`) |
| `--net <internet\|none\|host>` | Network mode during a `custom` install (default `internet`) |
| `--json` | Print the manifest and any budget warnings as JSON |

## `petri image list`

Lists built images with release, disk size, idle memory, and build timestamp.

## `petri image remove <os>`

Deletes an image and its cached download (`ubuntu`, `windows11`, or `custom`). Refuses while a sandbox of that system is running, a kept sandbox uses it, or a build is in progress.

## `petri run [os or config.toml]`

Starts a sandbox from a system name (`ubuntu`, `windows11`, or `custom`), a [config file](Config-Files), or the `default_system` from `settings.toml` when omitted (defaulting to `ubuntu`).

| Option | Meaning | Default |
|---|---|---|
| `--cpus <n>` | CPUs the guest gets | `4` |
| `--memory <size>` | Guest memory (`2G`, `2048M`, minimum `512M`) | `4G` |
| `--display <WxH>` | Screen size (`640x480` to `7680x4320`) | `1920x1080` |
| `--cpu-name <text>` | Guest-visible CPU name (up to 47 printable ASCII chars) | Host CPU name |
| `--net <mode>` | `internet`, `none`, or `host` (see [Security model](Security-Model)) | `internet` |
| `--no-net` | Shorthand for `--net none` | |
| `--headless` | Open no window | Opens `Petribox.exe` when present |
| `--detach` | Return once the desktop is ready and leave the sandbox running | Wait until closed |
| `--json` | Print JSON | Plain text |

Without `--detach`, `petri run` stays attached until the sandbox closes. Closing the window, pressing Ctrl+C, or closing the terminal ends the sandbox and deletes its temporary disk.

With `--detach`, `petri run` waits up to 180 seconds for the desktop ready report, prints the sandbox ID and guest facts, and exits `0`.

## `petri list`

Lists running sandboxes (`ID`, `OS`, `STATE`, `UPTIME`, `KEPT`) and cleans up any folders left by crashed sandboxes. States are `starting`, `ready`, `unresponsive`, and `closing`.

## `petri stop <id>`

Stops a running sandbox and waits until its files are cleaned up.

| Option | Meaning |
|---|---|
| `--all` | Stop every running sandbox |
| `--force` | Stop immediately without waiting for a saved sandbox's graceful shutdown |

Throwaway sandboxes stop immediately. Saved sandboxes are asked to shut down cleanly for up to 90 seconds unless `--force` is given.

## `petri copy <id> <paths...>`

Copies one or more host files or folders one-way onto the guest's Desktop (`~/Desktop` on Ubuntu, `%USERPROFILE%\Desktop` on Windows 11). Every file is written to a temporary staging file and renamed only after its SHA-256 matches. Symlinks and junctions inside folders are skipped and listed.

## `petri exec <id> -- <program> [args...]`

Runs a program inside the guest as `tester` (elevated on Windows 11), streams sanitized stdout and stderr back to your terminal, and exits with the program's exit code. Terminal control codes and bidi overrides are stripped before printing.

| Option | Meaning | Default |
|---|---|---|
| `--cwd <path>` | Working directory relative to the guest user's home (e.g. `Desktop`) | Guest home |
| `--timeout <seconds>` | End the program and its process tree after this many seconds | `600` |
| `--max-output <size>` | Stop capturing output past this limit (e.g. `16M`) | `16M` |
| `--json` | Emit JSON lines (`started`, `output`, `exited`) including the guest PID | Plain text |

Exit codes reserved by `petri exec`: `124` (time limit exceeded), `125` (`petri` error), `128+n` (terminated by signal `n`), and `130` (cancelled with Ctrl+C).

## `petri watch <id> <pid>`

Polls a guest process's CPU usage and resident memory until the process exits or `--for` elapses.

| Option | Meaning | Default |
|---|---|---|
| `--every <seconds>` | Sampling interval in seconds | `1` |
| `--for <seconds>` | Stop watching after this many seconds | Until process exits |
| `--json` | Emit one JSON sample per tick | Plain text table |

## `petri copy-out <id> <guest path> <new folder>`

Copies a file or folder from inside the guest user's home (such as `Desktop/report`) into a brand-new folder on your PC that does not exist yet.

| Option | Meaning | Default |
|---|---|---|
| `--max <size>` | Maximum total bytes allowed (e.g. `500M`, `2G`) | `1G` |
| `--json` | Print the landed summary (`files`, `dirs`, `bytes`, `renamed`) as JSON | Plain text |

Links and junctions inside the guest are never followed, every file's SHA-256 is verified, every landed file receives Windows' Mark-of-the-Web, and files Windows Explorer opens or runs automatically (`.lnk`, `.url`, `.scf`, `.library-ms`, `.searchconnector-ms`, `desktop.ini`) have `.txt` appended. If a transfer fails or is cancelled, the staging folder is removed and nothing is kept.

## `petri screenshot <id> <file.png>`

Saves the guest's screen as a PNG file. Works for both windowed and headless sandboxes.

## `petri reset <name>`

Deletes the disk of a saved sandbox so its next run starts clean. Refuses while that sandbox is running.

## `petri update`

Checks for a newer Petribox release and replaces the four programs (`Petribox.exe`, `petri.exe`, `petribox-agent`, `petribox-agent.exe`) after checking `SHA256SUMS` and verifying GitHub build attestations with the [GitHub CLI](https://cli.github.com/) (`gh`).

| Option | Meaning |
|---|---|
| `--check` | Check whether a newer release is available without downloading or modifying anything |
| `--yes` | Install without asking for confirmation (required with `--json` when installing) |
| `--no-attestation` | Skip `gh attestation verify` and check only `SHA256SUMS` (use only when `gh` cannot be installed) |
| `--json` | Print `{"current","latest","updated","attestation"}` or an error object |

Running sandboxes keep running during an update. Close and reopen `Petribox.exe` afterward to run the updated app. Refuses to overwrite builds inside a Cargo `target` directory.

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
