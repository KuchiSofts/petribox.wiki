# Config files

`petri run` accepts a `.toml` file path in place of a system name (and `Petribox.exe` can launch any `.toml` file via "Open config..."). Storing a sandbox setup in a file lets you keep reproducible test configurations in your project repository.

```toml
os = "ubuntu"
name = "my-tests"     # required only when persist = true
persist = false       # true keeps the disk between runs

[hardware]
cpus = 2
memory = "2G"
display = "1280x720"
cpu_name = "Intel(R) Core(TM) i5-8250U CPU @ 1.60GHz"

[network]
mode = "internet"     # "internet" (default), "none", or "host"
```

```powershell
petri run my-tests.toml
petri run my-tests.toml --memory 4G   # CLI flags win over the file
```

Every field except `os` (`ubuntu`, `windows11`, or `custom`) is optional. Unknown fields are rejected so typos never go unnoticed. (For backwards compatibility, `mode = "nat"` is treated as `mode = "internet"`.)

## Default system (`settings.toml`)

Running `petri run` without a system argument starts the system named in `settings.toml` inside your Petribox data folder (`%LOCALAPPDATA%\petribox\settings.toml`):

```toml
default_system = "custom"
```

When `default_system` is missing or unknown, `petri run` starts `ubuntu`.

## Keeping a machine between runs (saved sandboxes)

By default every sandbox is throwaway and deleted on close. With `persist = true` and a `name` (or by selecting "Keep my files as a saved sandbox" in the Storage panel of `Petribox.exe`), the sandbox's disk is saved under `%LOCALAPPDATA%\petribox\sandboxes\<name>` and reused on the next start:

- Saved sandboxes shut down cleanly on close (up to 90 s; pass `--force` or click "Force stop" to cut it short).
- `petri list` shows the saved name in the `KEPT` column, and `Petribox.exe` displays a `Saved: <name>` badge in the title bar and toolbar.
- `petri reset <name>` (or "Reset" in `Petribox.exe`) deletes the saved disk so the next start is fresh.
- Only one running instance can hold a saved sandbox's lock at a time.

Sandbox names must be 1 to 32 characters (`a-z`, `0-9`, `-`) and cannot be Windows reserved device names (`con`, `aux`, `prn`, `nul`, `com0`–`com9`, `lpt0`–`lpt9`).
