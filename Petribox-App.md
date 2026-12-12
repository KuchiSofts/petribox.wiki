# The Petribox app

`Petribox.exe` is the native Rust desktop app for managing and using sandboxes without touching a terminal. It renders with a clean Light and Dark Fluent-inspired interface and idles at nearly 0% CPU (no continuous repaints when the guest screen is still).

<p align="center"><img src="images/desktop.gif" width="760" alt="The Petribox window boots straight into a clean Ubuntu desktop"></p>

## Home screen

### Header bar
- Shows the Petribox brand mark, version, a live **host readiness pill** (`Ready`, `Checking PC...`, or `Setup needed`), a **running sandbox count** pill when sandboxes are active, and a **Settings** button.

### System cards
- Click any card (or use the **Left / Right** arrow keys) to select it.
- Double-click a **Ready** card (or press **Enter**) to launch a sandbox immediately.
- On a **Not set up** card, click **Download and set up** to fetch the official OS image, verify its SHA-256 checksums, and prepare it locally with live MB progress, elapsed time, and clean **Cancel** support. Closing the window while setup runs cancels setup and waits up to 10 seconds to clean up temporary files before exiting.
- On a **Ready** card, open the **`...`** menu to **Rebuild image**, **View build log** (with line count and **Copy log**), or **Remove image** (with confirmation).

### Hardware, Network, and Storage panels
Expand any panel below the system cards (changes are saved per system in `settings.toml`):

- **Hardware:** Pick a smart preset (**Default 4c / 4G**, **Light laptop 2c / 2G**, or **Workstation 6c / 8G** — automatically clamped to your PC's CPU count), choose CPUs, RAM, screen resolution, and guest CPU name, or click **Reset to defaults**.
- **Network:** Choose between:
  - **Internet only (recommended):** Public internet only; blocks this PC, `localhost`, and your local network.
  - **No network:** Completely offline (no virtual network card).
  - **Host & LAN:** Reaches your PC and local network; highlighted in **amber** as a reminder.
- **Storage:** Launch a **Throwaway** sandbox (deleted on close) or switch to **Keep my files as a saved sandbox** with a validated name (or pick an existing saved sandbox name in one click).

### Running and Saved sandboxes
- **Running:** Shows every active sandbox with its state (`starting`, `ready`, `unresponsive`, `closing`), `saved` / `host` pills, uptime, **Open window**, and **Stop** (automatically switches to **Force stop** if a saved sandbox is already shutting down). When 2 or more sandboxes are running, **Stop all** closes them after confirmation.
- **Saved sandboxes:** Lists every persistent sandbox on disk with one-click **Start** (switches to **Open window** if already running) and **Reset** (permanently deletes its disk after confirmation; disabled while running).
- **Open config...:** Launch any `.toml` sandbox config file directly via Windows' file picker.

## Sandbox window

Each sandbox runs in its own window connected to QEMU over a local Unix domain socket (never a TCP port):

- **Copy in:** Drag and drop files or folders directly onto the screen, or use the **Copy in** menu (**Files** / **A folder**). Transfers are strictly one-way onto the guest's Desktop with live progress and **Cancel**.
- **Screenshot:** Saves a PNG of the guest screen with a UTC-timestamped filename so repeated captures never overwrite each other.
- **Keys:** Send system key combinations (`Ctrl+Alt+Del`, `Windows key`, `Alt+Tab`, `Print Screen`) directly into the guest.
- **Actual size & Fullscreen:** Switch between fit-to-window scaling and scrollable 1:1 guest pixels, or toggle fullscreen.
- **Live telemetry & focus:** Hover the `CPU / RAM` badge to see total RAM and free guest disk space (turns amber below 1.0 GB free). A subtle teal border around the guest screen shows when keyboard input is captured by the guest.
- **Safe close:** Closing a throwaway sandbox asks before deleting its disk. Closing a saved sandbox shuts it down cleanly. Closing a viewer window asks whether to close just the window or stop the sandbox.

## Settings

Click **Settings** in the top bar to:
- Switch theme live (**Follow Windows**, **Light**, **Dark**).
- Toggle **Open my last system right away** to skip the picker on launch.
- Toggle daily update checks or click **Check now**.
- View host CPU count, engine status, click **Re-check PC**, and inspect your redacted data folder path.

## Launching from the command line

`Petribox.exe` also accepts two subcommands (used internally by `petri run` and available directly):

```powershell
Petribox.exe run ubuntu --cpus 4 --memory 4G --net internet --keep my-box
Petribox.exe view <sandbox-id>
```
