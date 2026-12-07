# Config files

`petri run` takes the path of a TOML file in place of a system name. The file holds everything the command line flags can say, so a setup you use often fits in one file you can keep in your repository.

```toml
os = "ubuntu"
name = "my-tests"     # needed only with persist = true
persist = false       # true keeps the disk between runs

[hardware]
cpus = 2
memory = "2G"
display = "1280x720"
cpu_name = "Intel(R) Core(TM) i5-8250U CPU @ 1.60GHz"

[network]
mode = "nat"          # or "none"
```

```powershell
petri run my-tests.toml
petri run my-tests.toml --memory 4G   # flags win over the file
```

Every field except `os` is optional. Unknown fields are an error, so a typo does not go unnoticed.

## Keeping a machine between runs

By default every sandbox is thrown away. With `persist = true` and a `name`, the sandbox's disk is kept in Petribox's data folder under that name, and the next run with the same name continues where the last one stopped. This is useful for a machine you set up once, with your tools installed.

- A kept sandbox is shut down cleanly when it closes, so its disk stays consistent.
- `petri list` shows its name in the KEPT column.
- `petri reset <name>` deletes the kept disk, and the next run starts clean again.
- Only one sandbox can use a name at a time.

Names are 1 to 32 characters: lowercase letters, digits and dashes.
