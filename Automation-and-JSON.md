# Automation and JSON

Petribox is made to be driven by programs as well as people. Every command takes `--json` and then prints exactly one JSON value on standard output. Exit code 0 means success, 1 means failure.

<p align="center"><img src="images/automation.gif" width="760" alt="petri run --json, petri screenshot, petri list --json and petri stop --json on a real sandbox"></p>

## The sandbox object

`petri run --detach --json` returns once the guest's desktop is on screen:

```json
{
  "id": "f1c16c1e",
  "os": "ubuntu",
  "state": "ready",
  "persist": null,
  "pid": 54700,
  "supervisor_pid": 36436,
  "headless": true,
  "start_ms": 13863,
  "facts": {
    "cpus": 4,
    "mem_total_kb": 4003836,
    "mem_used_kb": 636092,
    "nics": 1,
    "cpu_name": "AMD Ryzen 9 7950X 16-Core Processor"
  },
  "uptime_s": 13
}
```

| Field | Meaning |
|---|---|
| `id` | 8 hex digits. Pass it to `petri stop` and `petri screenshot` |
| `state` | `starting`, `ready`, `unresponsive` or `closing` |
| `persist` | The kept disk's name, or `null` for a throwaway sandbox |
| `pid`, `supervisor_pid` | The QEMU process and the supervisor that owns it |
| `start_ms` | Milliseconds from the start to the desktop being on screen |
| `facts` | What the guest reported about itself once its desktop was up |
| `uptime_s` | Seconds since the start |

`petri list --json` prints an array of these objects. `petri stop --json` prints `{"stopped":["<id>", ...]}`.

## Errors

```json
{"error":{"code":"no_such_sandbox","message":"no sandbox with id 1a2b3c4d"}}
```

Match on `code`, which stays stable between versions; `message` is for people. The codes are listed in [Troubleshooting](Troubleshooting#error-codes).

## A PowerShell example

```powershell
$box = petri run ubuntu --headless --detach --json | ConvertFrom-Json
try {
    "Ready in $($box.start_ms) ms on $($box.facts.cpu_name)"
    petri screenshot $box.id before.png
    # ... your test here ...
} finally {
    petri stop $box.id
}
```

## A Python example

```python
import json, subprocess

def petri(*args):
    out = subprocess.run(["petri", *args, "--json"], capture_output=True, text=True)
    value = json.loads(out.stdout)
    if out.returncode != 0:
        raise RuntimeError(value["error"]["code"] + ": " + value["error"]["message"])
    return value

box = petri("run", "ubuntu", "--headless", "--detach")
try:
    print("guest memory in use:", box["facts"]["mem_used_kb"] // 1024, "MB")
finally:
    petri("stop", box["id"])
```

## With AI coding agents

Agents such as Claude Code can run `petri` like any other command line tool. A short note in your project's agent instructions is enough, for example:

```text
To test on a clean Ubuntu machine, run `petri run ubuntu --headless --detach --json`,
read the id from the output, use `petri screenshot <id> <file.png>` to see the screen,
and always finish with `petri stop <id>`.
```

Today an agent can start, watch and stop sandboxes. Copying files in, running commands inside the guest and recording memory and CPU over time come with the guest agent, the next step on the [roadmap](https://github.com/KuchiSofts/petribox#roadmap).

## Good habits for scripts

- Always stop what you started, also when the test fails (`try`/`finally` above).
- Prefer `--headless` on build machines; screenshots still work.
- Give each parallel job its own sandbox. Ids never collide, and sandboxes do not share disks.
- If a script was killed and left sandboxes behind, `petri stop --all` closes them.
