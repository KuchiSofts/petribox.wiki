# Building from source

Install [Rust](https://rustup.rs) (the exact toolchain version is pinned in `rust-toolchain.toml` and installed automatically by `rustup`), then:

```powershell
git clone https://github.com/KuchiSofts/petribox
cd petribox
cargo build --release
cargo xtask agent
```

Outputs:

- `target\release\Petribox.exe` (desktop app)
- `target\release\petri.exe` (CLI)
- `target\x86_64-unknown-linux-musl\release\petribox-agent` (static Linux guest agent linked with `rust-lld`)
- `target\x86_64-pc-windows-msvc\release\petribox-agent.exe` (static-CRT Windows guest agent)

## Workspace layout

| Path | What it is |
|---|---|
| `crates/petribox-gui` | Native Rust desktop app (`Petribox.exe`) built with `eframe`/`egui` and a custom RFB/VNC client |
| `crates/petribox-cli` | The `petri` command-line interface |
| `crates/petribox-core` | Configuration, data/run folders, single-user Windows ACLs, supervisor, control channel, copy-in planning, and safe copy-out landing |
| `crates/petribox-engine-qemu` | Pinned QEMU locator/installer, QMP client, direct-boot launcher, agent link, and Ubuntu and Windows 11 image builders |
| `crates/petribox-net` | `#![forbid(unsafe_code)]` `internet`-only userspace network stack (`smoltcp`) |
| `crates/petribox-agent` | Static Linux and Windows guest agent (ready signal, stats, `exec`, `watch`, copy-in, and copy-out; unsafe isolated to `win.rs` on Windows) |
| `crates/petribox-proto` | `#![forbid(unsafe_code)]` framed wire protocol and 255-byte UTF-8 path validation |
| `xtask` | Project tasks: `agent`, `privacy-check`, `bench-start`, and `budget` |
| `docs` | Design specs, Windows 11 notes (`docs/windows11.md`), engine notes, measurements, and demo recordings |

## Verification gates

Run all four before opening a pull request:

```powershell
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo xtask privacy-check
```

Real-VM tests are `#[ignore]` by default and run on a host with QEMU and the built images:

```powershell
cargo test -p petribox-cli --test real_vm -- --ignored --test-threads 1
cargo test -p petribox-engine-qemu --test real_net -- --ignored --test-threads 1
```

Performance benchmarks:

- `cargo xtask bench-start`: measures sandbox cold-start time (10 runs by default).
- `cargo xtask budget --minutes 30`: checks `Petribox.exe` idle CPU, peak RAM, and memory growth over 30 minutes.

See [CONTRIBUTING.md](https://github.com/KuchiSofts/petribox/blob/main/CONTRIBUTING.md) before opening a pull request.
