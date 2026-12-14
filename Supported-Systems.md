# Supported systems

## Rule one: Petribox never ships operating systems

Petribox does not host, bundle, or redistribute operating system images, ISO files, or vendor artwork. Each system is downloaded from its official source on your own PC, checked against published checksums, and prepared locally. You use each system under its publisher's own license.

## Today and planned

| System | Status | Source | Notes |
|---|---|---|---|
| Ubuntu 26.04 desktop | Works | Official cloud image from `cloud-images.ubuntu.com` | Checked against Ubuntu's `SHA256SUMS` over HTTPS |
| Windows 11 | Works (test use) | Microsoft's official 90-day Enterprise Evaluation ISO | Checked against Microsoft's KB5130867 SHA-256; one running sandbox at a time. See [Windows 11](Windows-11) |
| Your own image (`custom`) | Works | Any installer `.iso` you provide | Install it by hand in the Petribox window with no trimming and reuse it for throwaway or saved sandboxes. See [Custom ISO](Own-ISO) |
| Windows XP | Planned | Your own installation media and license | Microsoft offers no download, so Petribox cannot fetch it |
| Android | Planned | Official open-source builds | |
| macOS | Planned, on Mac hosts only | Apple's own installer | Apple's license allows macOS virtual machines only on Apple hardware |

## How an image is made

1. Download from the official source over HTTPS into Petribox's data folder.
2. Verify the SHA-256 checksum. A file that does not match is deleted and never used.
3. Install and trim the system inside an offline build VM using a recipe checked into this repository.
4. Measure idle memory and verify the build completed cleanly.
5. Seal the result as a read-only disk. Sandboxes write only to a temporary overlay disk on top of it.

Want a system that is not listed? Open an [OS request](https://github.com/KuchiSofts/petribox/issues/new?template=os_request.yml) and note where its official download lives.
