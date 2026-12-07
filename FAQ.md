# FAQ

## How is this different from Windows Sandbox?

Windows Sandbox gives you a throwaway copy of Windows. Petribox gives you a throwaway machine of the system you pick, with the hardware you pick, and a command line made for scripts and agents. Today that system is Ubuntu; Windows and others are on the way.

## Does closing a sandbox really delete everything?

Yes, for a throwaway sandbox (the default). Everything the guest wrote went to a temporary disk in the sandbox's run folder, and that folder is deleted when the sandbox closes. Only sandboxes you name with `persist = true` keep their disk.

## Can a virus in the sandbox reach my PC?

It runs inside a separate virtual machine with no access to your files. Read the [security model](Security-Model) for exactly what a sandbox can reach, including the network limits that apply while networking is on.

## Why does Petribox not offer an ISO download of Windows or macOS?

Because it would break their licenses. Petribox downloads each system from its official source on your own PC. See [Supported systems](Supported-Systems).

## How fast does a sandbox start?

On a desktop PC with a Ryzen 9 7950X, the median of 10 windowed starts was 16.1 seconds to a ready desktop, and headless starts take about 14 seconds. The goal is under 10 seconds.

## How much memory does it use?

A sandbox gets 4 GB by default; change it with `--memory`. The Ubuntu desktop itself uses about 690 MB when idle.

## Does it work without internet?

Yes, once setup and the image build are done. Use `--no-net` to give the guest no network at all.

## Does it collect data?

No. Petribox has no telemetry and no accounts, and it only goes online during `petri setup` and `petri image build`.

## Which hosts are supported?

Windows 11 today. Linux and macOS hosts are planned; the code already compiles there.
