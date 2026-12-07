# Quick start

You need `petri setup` done and the Ubuntu image built (see [Installation](Installation)).

## Open a sandbox

```powershell
petri run ubuntu
```

A window opens and boots straight into a clean Ubuntu desktop, in about 15 seconds on a desktop PC. You are logged in as `tester`. The password is also `tester`, and `sudo` works without one.

Use the machine as you like: install your app, run it, break things. When you are done, close the window or press Ctrl+C in the terminal. The sandbox's disk is deleted, and the next `petri run ubuntu` starts from the same clean state.

## Run it in the background

```powershell
petri run ubuntu --detach
petri list
petri stop <id>
```

<p align="center"><img src="images/quick-start.gif" width="760" alt="petri run ubuntu --detach, then petri list and petri stop"></p>

<sub>The wait for the desktop is shortened in the animation; the output shows the real time.</sub>

`--detach` returns once the guest's desktop is on screen and leaves the sandbox running. `petri list` shows what is running, and `petri stop` closes one sandbox (`petri stop --all` closes them all). Add `--headless` when you do not need a window at all.

## Save a picture of the screen

```powershell
petri screenshot <id> desktop.png
```

This works for windowed and headless sandboxes alike. Here is what a fresh 1920x1080 desktop looks like:

<p align="center"><img src="images/desktop.png" width="720" alt="A screenshot of the clean Ubuntu desktop that petri screenshot saved"></p>

## Next steps

- Give the guest different hardware: [Custom hardware](Custom-Hardware).
- Keep a machine between runs: [Config files](Config-Files).
- Drive it from a script or an agent: [Automation and JSON](Automation-and-JSON).
