# goclaw-roll

A standalone [goclaw](https://github.com/shindakun/goclaw) plugin: a dice-roller
**tool** (`roll`). This is the same worked example that ships inside the
[goclawkit](https://github.com/shindakun/goclawkit) SDK at `cmd/roll/`, extracted
into its own repository so it can serve as the **test target for goclaw's plugin
install command** once that lands: a real, separately-cloneable plugin repo the host
can pull, build, and register.

The plugin IS the command: this repo's `main.go` is the binary the host launches and
speaks the framed stdio protocol to. It implements `plugin.Tool` and calls
`plugin.ServeTool`; the SDK owns the protocol.

## Build

A goclaw plugin runs INSIDE the agent's Linux container, so to install it you must
build a **Linux** binary, not one for your machine. A host-platform build fails at
launch with `exec format error`:

```sh
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -o roll .
# (use GOARCH=arm64 if the goclaw host runs an arm64 container engine)
```

For local development only (the `-selftest` below), a plain host build is fine:

```sh
go build -o roll .   # host platform; OK for -selftest, NOT for installing into goclaw
```

## Run it standalone (`-selftest`)

`-selftest` invokes the tool once locally and prints the result, with no host needed:

```sh
./roll -selftest                 # 2d6 -> [4, 5] = 9
./roll -selftest -notation 3d8   # 3d8 -> [5, 4, 1] = 10
./roll -selftest -notation d20   # d20 -> [7] = 7   (count defaults to 1)
```

The tool accepts NdM notation: `N` dice (1..100, default 1) of `M` sides (2..1000).

## How the host installs it

The repo ships a [`plugin.yml`](plugin.yml) at its root: the at-rest description the
host reads before launching (name, kind, version, the slash command, env var names).
The eventual install flow is: the host clones this repo, builds the binary FOR THE
CONTAINER (Linux), reads `plugin.yml`, stages both into the plugins dir it mounts
into the agent container, and the in-container runner launches the binary, performs
the `hello` handshake, and registers the `roll` tool (and the `/roll` slash command)
so the agent can call it. The install builds for Linux because plugins run in the
container, never on the host.

## Depending on goclawkit

This repo depends on [goclawkit](https://github.com/shindakun/goclawkit) as a normal
Go module fetched from GitHub (no local `replace`), so a clean clone builds the same
way the host's install command will:

```sh
git clone https://github.com/shindakun/goclaw-roll
cd goclaw-roll
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -o roll .   # Linux: it runs in the container
```

The require is currently pinned to a goclawkit pseudo-version (commit on `main`); it
can be bumped to a tagged release once goclawkit cuts one (`go get
github.com/shindakun/goclawkit@vX.Y.Z`).
