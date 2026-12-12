# Quick start

Make sure setup is complete and the Ubuntu image is built (see [Installation](Installation)).

## Using the desktop app

1. Open **`Petribox.exe`**.
2. Click **Start Ubuntu 26.04** (or double-click the Ubuntu card, or press **Enter**).
3. Wait ~15 seconds for the clean Ubuntu desktop to appear inside the Petribox window. You are logged in as `tester` (password `tester`, passwordless `sudo`).
4. Drag and drop files or folders onto the window to copy them onto the guest's Desktop.
5. Close the window when you are finished — the temporary disk is deleted automatically.

See [The Petribox app](Petribox-App) for hardware presets, network modes, saved sandboxes, and toolbar shortcuts.

## Using the command line

```powershell
petri run ubuntu
```

When `Petribox.exe` sits beside `petri.exe`, the sandbox opens directly in a Petribox window. Close the window or press Ctrl+C in the terminal to discard the sandbox.

### Copy files into a running sandbox

```powershell
petri copy <id> .\my-app.deb .\test-data
```

Files and folders are copied one-way onto the guest's Desktop (`~/Desktop`) with SHA-256 verification. Symlinks inside folders are skipped and listed rather than followed.

### Run in the background

```powershell
petri run ubuntu --detach
petri list
petri stop <id>
```

<p align="center"><img src="images/quick-start.gif" width="760" alt="petri run ubuntu --detach, then petri list and petri stop"></p>

<sub>The wait for the desktop is shortened in the animation; the output shows the real time.</sub>

`--detach` waits until the guest desktop is ready, prints the sandbox ID, and returns while the sandbox keeps running. Add `--headless` for CI or scripts that do not need a window.

### Save a screenshot

```powershell
petri screenshot <id> desktop.png
```

Works for both windowed and headless sandboxes:

<p align="center"><img src="images/desktop.png" width="720" alt="A screenshot of the clean Ubuntu desktop that petri screenshot saved"></p>

## Next steps

- Tune CPUs, RAM, screen size, and CPU name: [Custom hardware](Custom-Hardware).
- Keep a machine between runs: [Config files](Config-Files).
- Drive sandboxes from scripts or agents: [Automation and JSON](Automation-and-JSON).
