# Building from source

Install [Rust](https://rustup.rs) (the exact toolchain version is pinned in `rust-toolchain.toml` and installed automatically by `rustup`), then:

```powershell
git clone https://github.com/KuchiSofts/petribox
cd petribox
cargo build --release
cargo xtask agent
```

Outputs:
- `target\release\Petribox.exe` — the desktop app
- `target\release\petri.exe` — the CLI
- `target\x86_64-unknown-linux-musl\release\petribox-agent` — static Linux guest agent (linked with `rust-lld`, configured in `.cargo/config.toml`)

## Workspace layout

| Path | What it is |
|---|---|
| `crates/petribox-gui` | Native Rust desktop app (`Petribox.exe`) built with `eframe`/`egui` and a custom RFB/VNC client |
| `crates/petribox-cli` | The `petri` command-line interface |
| `crates/petribox-core` | Configuration, data/run folders, single-user Windows ACLs, supervisor, control channel, and shared OS layer |
| `crates/petribox-engine-qemu` | Pinned QEMU locator/installer, QMP client, direct-boot launcher, agent link, and Ubuntu image builder |
| `crates/petribox-net` | `#![forbid(unsafe_code)]` `internet`-only userspace network stack (`smoltcp`) |
| `crates/petribox-agent` | `#![forbid(unsafe_code)]` static Linux guest agent (ready signal, live stats, SHA-256 verified copy-in) |
| `crates/petribox-proto` | `#![forbid(unsafe_code)]` framed wire protocol and 255-byte UTF-8 path validation |
| `xtask` | Project tasks: `agent`, `privacy-check`, `bench-start`, and `budget` |
| `docs` | Design specs, engine notes, real-hardware measurements, and demo recordings |

## Verification gates

Run all four before opening a pull request:

```powershell
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo xtask privacy-check
```

Real-VM tests are `#[ignore]` by default and run on a host with QEMU and the Ubuntu image built:

```powershell
cargo test -p petribox-cli --test real_vm -- --ignored --test-threads 1
cargo test -p petribox-engine-qemu --test real_net -- --ignored --test-threads 1
```

Performance benchmarks:
- `cargo xtask bench-start` — measures sandbox cold-start time (10 runs by default).
- `cargo xtask budget --minutes 30` — checks `Petribox.exe` idle CPU, peak RAM, and memory growth over 30 minutes.

See [CONTRIBUTING.md](https://github.com/KuchiSofts/petribox/blob/main/CONTRIBUTING.md) before opening a pull request.
