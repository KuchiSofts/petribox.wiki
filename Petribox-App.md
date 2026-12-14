# The Petribox app

`Petribox.exe` is the desktop app: everything `petri` does, without a terminal. It has a light and a dark theme, and when the guest screen is still it does not redraw, so it sits near 0% CPU.

<p align="center"><img src="images/app-home.png" width="760" alt="The Petribox home view with Ubuntu 26.04 and Windows 11 ready, a Your own system card, and the Hardware, Network and Storage rows"></p>

## Home

The top bar shows the version, whether this PC is ready (`Ready`, `Checking PC...` or `Setup needed`), how many sandboxes are running, and the Settings button.

### System cards

Click a card, or move between cards with the Left and Right arrow keys. Double-click a card marked Ready, or press Enter, to start a sandbox.

A card marked Not set up has a Download and set up button. It fetches the system from its official source, checks the SHA-256 and builds the image on your PC, showing megabytes received, the time so far and a Cancel button. If you close the app during setup, setup is cancelled and the app waits up to 10 seconds to delete its temporary files.

The `...` menu on a ready card can rebuild the image, show the build log (with a Copy log button) or remove the image after asking.

The Your own system card installs from an ISO you have. For Windows 10 or 11 you can let Petribox install and trim it; see [Your own ISO](Own-ISO).

<p align="center"><img src="images/app-trim.png" width="640" alt="The Install your own system dialog with Trim set to Super"></p>

### Hardware, Network and Storage

The three rows under the cards are saved per system in `settings.toml`.

Hardware has three presets, clamped to the CPUs your PC has: Default (4 CPUs, 4 GB), Light laptop (2 CPUs, 2 GB) and Workstation (6 CPUs, 8 GB). You can also set CPUs, memory, screen size and the CPU name the guest sees, or go back with Reset to defaults. See [Custom hardware](Custom-Hardware).

Network has three modes:

| Mode | The guest reaches |
|---|---|
| Internet only (recommended) | Public internet addresses. Never this PC, `localhost` or your local network. |
| No network | Nothing. The guest has no network card. |
| Host & LAN | Your PC and your local network too. Shown in amber. |

Storage is Throwaway by default: the sandbox's disk is deleted when it closes. Keep my files makes a saved sandbox under a name you type, or one you pick from the names you already have.

### Running and saved sandboxes

The Running list shows each sandbox's state (`starting`, `ready`, `unresponsive` or `closing`), whether it is saved or on the Host & LAN network, how long it has run, and buttons to open its window or stop it. A saved sandbox that is already shutting down gets Force stop instead. With two or more running, Stop all closes them after asking.

The Saved list shows every saved sandbox on disk. Start opens it (or its window, if it is running). Reset deletes its disk after asking and is greyed out while it runs.

Open config... starts a sandbox from a `.toml` file; see [Config files](Config-Files).

## The sandbox window

<p align="center"><img src="images/desktop.gif" width="760" alt="The Petribox window boots straight into a clean Ubuntu desktop"></p>

The window talks to QEMU over a local socket inside a folder only your Windows account can open, never over a network port.

- Copy in: drop files or folders on the screen, or use the Copy in menu. They land on the guest's Desktop, with progress and a Cancel button. Copying only goes into the guest.
- Screenshot saves a PNG named with the UTC time, so two shots never overwrite each other.
- Keys sends combinations the host would catch: `Ctrl+Alt+Del`, the Windows key, `Alt+Tab` and `Print Screen`.
- Actual size switches between fitting the window and 1:1 pixels with scroll bars. Fullscreen does what it says.
- The CPU and RAM badge shows the guest's use. Hover it for total memory and free disk space, which turns amber under 1 GB. A thin teal border means the guest has your keyboard.

Closing a throwaway sandbox's window asks before deleting its disk. Closing a saved sandbox shuts it down cleanly. A second window onto the same sandbox asks whether to close only that window or stop the sandbox.

## Settings

- Theme: Follow Windows, Light or Dark, applied at once.
- Open my last system right away skips the home view on start.
- The daily update check can be turned off, or run now with Check now. When a newer release is out, the notice has an Install button.
- The PC section shows the CPU count and engine status, has a Re-check PC button, and shows the data folder with your user name hidden.

## Start it from the command line

`petri run` uses these two commands; you can use them too:

```powershell
Petribox.exe run ubuntu --cpus 4 --memory 4G --net internet --keep my-box
Petribox.exe view <sandbox-id>
```
