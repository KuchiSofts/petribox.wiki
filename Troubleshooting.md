# Troubleshooting

Start with `petri setup` (or open Settings > Re-check PC in `Petribox.exe`). It checks QEMU and the Windows Hypervisor Platform and tells you what to do next.

<p align="center"><img src="images/errors.gif" width="760" alt="Examples of Petribox error messages in text and in JSON"></p>

## Error codes

With `--json`, errors use `{"error":{"code":"...","message":"..."}}`:

| Code | Meaning | What to do |
|---|---|---|
| `config` | Invalid flag, config value, or data folder path | The message names the field and allowed values |
| `unsupported` | System or feature is not ready yet | See [Supported systems](Supported-Systems) |
| `missing_engine` | QEMU was not found | Run `petri setup` or install QEMU from `Petribox.exe` |
| `missing_image` | The system's base image is not built | Run `petri image build <os>` or set it up in `Petribox.exe` |
| `image_exists` | The image is already built | Run `petri image remove <os>` first (or use Rebuild image in `Petribox.exe`) |
| `busy` | Resource is locked (running sandbox, active build, copy in progress, or second Windows 11 sandbox) | Wait or stop the active sandbox first |
| `no_such_sandbox` | No running sandbox matches that ID (or no saved sandbox matches that name) | Run `petri list` for running IDs |
| `timeout` | QEMU or the guest did not answer in time | Retry; check `%LOCALAPPDATA%\petribox\logs\<id>` if it repeats |
| `checksum` | A download or copied file failed checksum verification | Retry; bad files are deleted automatically |
| `path_too_long` | Data folder path exceeds the 100-byte Unix socket limit | Set `PETRIBOX_HOME` to a shorter path such as `C:\petribox` |
| `engine` | QEMU or the supervisor reported an error | Read QEMU's message or the log in `logs\<id>` |
| `no_space` | Not enough free disk space in the guest | Free space inside the guest or start a fresh sandbox |
| `cancelled` | Operation was cancelled by the user | Safe to retry; temporary files were cleaned up |
| `agent_missing` | Sandbox image was built before the guest agent existed | Rebuild the image (`petri image remove <os>` then `petri image build <os>`) |
| `no_agent` | System has no Petribox guest agent (for example `custom` ISO images) | Use the sandbox screen, `petri screenshot`, or `petri stop` instead of `copy`, `exec`, or `watch` |
| `old_agent` | Guest agent in the image is too old for `exec`, `watch`, or `copy-out` | Rebuild the image to pick up the newer guest agent |
| `cannot_start` | `petri exec` could not start the requested program in the guest | Check the program name, path, and working directory |
| `copy_out` | `petri copy-out` refused the destination, exceeded `--max`, or failed transfer | Pick a brand-new destination folder or increase `--max`; nothing was kept |
| `license_not_accepted` | Windows 11 evaluation license was not accepted | Run `petri image build windows11` interactively or pass `--accept-license` |
| `io` | Host file or folder could not be read or written | Check permissions and disk space |

## Common problems

### "Windows Hypervisor Platform: off"

Run `petri setup` (or click "Turn on Windows Hypervisor Platform" in `Petribox.exe`), allow the Windows permission prompt, and restart Windows. If it is on and QEMU still fails, enable Intel VT-x or AMD-V / SVM in your PC's UEFI/BIOS firmware settings.

### Slow or failed sandbox starts

Whenever a start fails or takes longer than 30 seconds, Petribox automatically saves its supervisor and guest logs to `%LOCALAPPDATA%\petribox\logs\<id>` (keeping the last 5). Use those logs when diagnosing a problem; home paths are scrubbed to `~`.

### The sandbox is "unresponsive"

The guest has not reported its desktop within 180 seconds, but stays running so you can inspect it via `petri screenshot <id> shot.png` or "Open window" in `Petribox.exe`.

### "One Windows 11 sandbox runs at a time"

Microsoft's Windows 11 Enterprise Evaluation license allows one running instance per license. Close the running Windows 11 sandbox before starting another. Ubuntu sandboxes have no such limit and can run alongside Windows 11.

### The data folder path is refused

Windows Unix domain sockets require valid UTF-8 paths under 100 bytes, and QEMU on Windows needs plain characters compatible with your system locale. Set `PETRIBOX_HOME` to a short plain path such as `C:\petribox`.

### A sandbox was left behind after a crash

Run `petri list` (or open `Petribox.exe`). Stale unlocked run folders are cleaned up automatically. Use `petri stop --all` (or "Stop all" in `Petribox.exe`) to close every running sandbox.

### Getting help

Search [issues](https://github.com/KuchiSofts/petribox/issues), ask in [Discussions](https://github.com/KuchiSofts/petribox/discussions), or open a bug report with the output of `petri setup`.
