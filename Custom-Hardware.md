# Custom hardware

Each sandbox gets the hardware you ask for. That lets you see how your software behaves on a smaller machine, or what it shows on a machine with a different processor.

```powershell
petri run ubuntu --cpus 2 --memory 2G --display 1280x720 --cpu-name "Intel(R) Core(TM) i5-8250U CPU @ 1.60GHz"
```

<p align="center"><img src="images/fake-cpu.gif" width="760" alt="A sandbox started with 2 CPUs, 2 GB and an Intel CPU name reports exactly that back"></p>

The line `Ready in ... s. 2 CPUs, 1962 MB, Intel(R) Core(TM) i5-8250U CPU @ 1.60GHz` is not an echo of your flags. The guest measures and reports it itself once its desktop is up, so it is what programs inside the guest see.

## What each option changes

| Option | Inside the guest |
|---|---|
| `--cpus` | The number of processors the system sees |
| `--memory` | The installed memory. The kernel keeps a little, so 2G shows as about 1960 MB |
| `--display` | The screen resolution of the desktop |
| `--cpu-name` | The processor name in `/proc/cpuinfo`, `lscpu`, system monitors and anything that reads the CPU's brand string |

## Limits of the CPU name

The CPU name changes the brand string only. The processor underneath is still your real one, with its real features and speed, and its vendor id (GenuineIntel or AuthenticAMD) stays the host's. Software that checks the vendor id or specific instruction sets sees the real processor. A name can be up to 47 plain ASCII characters, the most a processor reports.

## Making it permanent

Put the same values in a [config file](Config-Files) under `[hardware]` and start it with `petri run my-sandbox.toml`.
