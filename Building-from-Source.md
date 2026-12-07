# Building from source

```powershell
git clone https://github.com/KuchiSofts/petribox
cd petribox
cargo build --release
```

The Rust version is pinned in `rust-toolchain.toml`; `rustup` installs it on the first build.

## The layout

| Path | What it is |
|---|---|
| `crates/petribox-core` | Configuration, data folder, run folders, the supervisor, the control channel and the host layer for Windows and other systems |
| `crates/petribox-engine-qemu` | Finding and installing QEMU, building its command line, QMP, the image build and the guest recipe |
| `crates/petribox-cli` | The `petri` command |
| `xtask` | Project tasks: `cargo xtask privacy-check` and `cargo xtask bench-start` |
| `docs` | Design notes, measurements and the demo recordings |

## Checks

```powershell
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo xtask privacy-check
```

The tests that start real virtual machines are ignored by default. Run them on a PC with the image built:

```powershell
cargo test -p petribox-cli --test real_vm -- --ignored --test-threads 1
```

`cargo xtask bench-start` measures how long a sandbox takes to start (10 runs by default).

See [CONTRIBUTING.md](https://github.com/KuchiSofts/petribox/blob/main/CONTRIBUTING.md) before you open a pull request.
