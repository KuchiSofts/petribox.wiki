# Automation and JSON

Petribox is made to be driven by programs as well as people. Every command accepts `--json`. Single-result commands print one JSON value on standard output; streaming commands (`petri exec --json` and `petri watch --json`) print newline-delimited JSON objects. Exit code 0 means success, 1 means failure.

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
| `id` | 8 hex digits. Pass it to `petri stop`, `petri copy`, `petri exec`, `petri watch`, `petri copy-out`, and `petri screenshot` |
| `state` | `starting`, `ready`, `unresponsive`, or `closing` |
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

Match on `code`, which stays stable between versions; `message` is for people. All codes are listed in [Troubleshooting](Troubleshooting#error-codes).

## A PowerShell example

```powershell
$box = petri run ubuntu --headless --detach --json | ConvertFrom-Json
try {
    "Ready in $($box.start_ms) ms on $($box.facts.cpu_name)"
    petri copy $box.id .\dist\my-app --json | Out-Null
    petri exec $box.id --cwd Desktop -- sh -c "./my-app > report.txt"
    petri copy-out $box.id Desktop/report.txt .\out-report --json | Out-Null
    petri screenshot $box.id after.png --json | Out-Null
} finally {
    petri stop $box.id --json | Out-Null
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
    subprocess.run(["petri", "exec", box["id"], "--", "uname", "-a"], check=True)
finally:
    petri("stop", box["id"])
```

## With AI coding agents

Agents such as Claude Code can run `petri` like any other command-line tool. A short note in your project's agent instructions is enough, for example:

```text
To test on a clean Ubuntu or Windows 11 machine, run `petri run ubuntu --headless --detach --json`,
copy build artifacts in with `petri copy <id> <path>`, run commands with `petri exec <id> -- <cmd>`,
watch a process with `petri watch <id> <pid>`, copy logs back with `petri copy-out <id> <guest> <new-dir>`,
take screenshots with `petri screenshot <id> <file.png>`, and always finish with `petri stop <id>`.
```

## Good habits for scripts

- Always stop what you started, including when the test fails (`try`/`finally` above).
- Prefer `--headless` on build machines; screenshots still work.
- For Ubuntu, give each parallel job its own sandbox; IDs never collide and sandboxes do not share disks. For Windows 11, only one sandbox runs at a time under the evaluation license.
- For Windows 11 image builds in CI, pass `--accept-license` only after reading and accepting Microsoft's evaluation terms.
- If a script was killed and left sandboxes behind, `petri stop --all` closes them.
