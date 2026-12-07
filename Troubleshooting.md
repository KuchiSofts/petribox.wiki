# Troubleshooting

Start with `petri setup`. It checks the PC and says what to do next.

<p align="center"><img src="images/errors.gif" width="760" alt="Examples of Petribox error messages in text and in JSON"></p>

## Error codes

With `--json`, errors look like `{"error":{"code":"...","message":"..."}}`. The codes:

| Code | Meaning | What to do |
|---|---|---|
| `config` | A flag or config file value is not valid | The message names the field and the allowed values |
| `unsupported` | The system or feature is not supported yet | See [Supported systems](Supported-Systems) |
| `missing_engine` | QEMU was not found | Run `petri setup` |
| `missing_image` | The system's image is not built | Run `petri image build ubuntu` |
| `image_exists` | The image is already built | Run `petri image remove ubuntu` first to rebuild it |
| `busy` | Something else uses it, such as a running sandbox or a build | Wait, or stop the other sandbox |
| `no_such_sandbox` | No running sandbox has that id | Check `petri list` |
| `timeout` | QEMU or the guest did not answer in time | Try again; see below if it repeats |
| `checksum` | A download did not match its published checksum | Try again later; the bad file was deleted |
| `path_too_long` | The data folder's path is too long for a control socket | Set `PETRIBOX_HOME` to a shorter folder, such as `C:\petribox` |
| `engine` | QEMU reported an error | The message has QEMU's own words |
| `io` | A file or folder could not be read or written | The message names the file |

## Common problems

### "Windows Hypervisor Platform: off"

Run `petri setup` and accept turning the feature on, then restart Windows. If it is on and QEMU still cannot use it, check that virtualization (Intel VT-x or AMD-V, sometimes called SVM) is on in your PC's firmware settings.

### The sandbox is "unresponsive"

The guest has not reported its desktop yet. On a busy or slow PC the first boot can take longer; a sandbox gives up waiting after 180 seconds but keeps running. Look at its screen with `petri screenshot <id> shot.png`.

### The data folder is refused

QEMU on Windows cannot open paths with letters outside your PC's language settings, for example accented letters on a PC set to Hebrew. Set `PETRIBOX_HOME` to a folder with a plain path, such as `C:\petribox`.

### A sandbox was left behind after a crash

Run `petri list`. It removes what dead sandboxes left. `petri stop --all` closes every sandbox that is still running.

### Getting help

Search the [issues](https://github.com/KuchiSofts/petribox/issues), ask in [Discussions](https://github.com/KuchiSofts/petribox/discussions), or open a bug report with the output of `petri setup`. Remove personal paths before you post it.
