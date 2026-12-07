# Supported systems

## Rule one: Petribox never ships operating systems

Petribox does not host, bundle or redistribute operating system images, ISO files or vendor artwork. Each system is downloaded from its official source on your own PC, checked against the checksums its publisher provides, and then trimmed and set up there. You get the system under its publisher's own license, exactly as if you had downloaded it yourself.

## Today and planned

| System | Status | Source | Notes |
|---|---|---|---|
| Ubuntu 26.04 desktop | Works | Official cloud image from cloud-images.ubuntu.com | Checked against Ubuntu's SHA256SUMS over HTTPS |
| Windows 11 | Planned | Microsoft's official evaluation ISO, or your own ISO | The evaluation edition is time-limited by Microsoft. Use your own license for longer use |
| Windows XP | Planned | Your own installation media and license | Microsoft offers no download, so Petribox cannot fetch it |
| Android | Planned | Official open-source builds | |
| macOS | Planned, on Mac hosts only | Apple's own installer | Apple's license allows macOS virtual machines only on Apple hardware, so Petribox will not offer macOS on Windows or Linux PCs |
| Your own image | Planned | Any installer ISO you provide | Install it once, set it up your way, and make it the default. Petribox's trimming is skipped for these |

## How an image is made

For every system the steps are the same:

1. Download from the official source, over HTTPS, into Petribox's data folder.
2. Check the file against the publisher's checksum. A file that does not match is deleted and never used.
3. Install and trim it in a throwaway build machine, with a recipe kept in this repository so anyone can read what it changes.
4. Boot it once more to check that it works and to measure its idle memory.
5. Make the result read-only. Sandboxes only ever write to their own temporary disk on top of it.

Want a system that is not listed? Open an [OS request](https://github.com/KuchiSofts/petribox/issues/new?template=os_request.yml), and say where its official download lives.
