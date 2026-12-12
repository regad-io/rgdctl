<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/regadio-mark-white.svg">
    <img src="assets/regadio-mark.svg" alt="regadio" width="96">
  </picture>
</p>

<h1 align="center">rgdctl</h1>

<p align="center">
  The command line for <a href="https://regad.io">regadio</a>.<br>
  Enroll nodes and manage your fleet from the terminal and your pipelines.
</p>

<p align="center">
  <a href="https://regad.io">regad.io</a> · <a href="README.es.md">Español</a>
</p>

---

## What is regadio

**regadio** replicates objects between S3-compatible storages **by events**: when something lands in a watched folder or a
webhook fires, it copies the object to the destinations you configured. AWS S3, Google Cloud Storage (HMAC), Backblaze B2,
Hetzner, MinIO, Cloudflare R2, Wasabi, RunPod… No intermediate instance just to keep buckets in sync.

It is built for teams with GPUs across several clouds that move many terabytes (datasets, checkpoints, artifacts) between
providers, including the neoclouds whose S3 API is incomplete.

- **A single static binary** on every node, driven by a small YAML file. It keeps working on its own.
- **Streaming copies**, no disk in the middle, with size verification, retries with backoff and a persistent queue.
- **Your data never passes through regad.io.** Objects go from node to storage; the control plane only handles configuration,
  state and metrics.

**acequia** is the control plane: one place to see and manage every node, wherever it runs, with transactional configuration
(a node applies it or rejects it and keeps the last good one), history, storage health and the state of every object
(synced, missing, duplicated).

## What is rgdctl

`rgdctl` talks to acequia's API, the same one the web panel uses. It is made for scripts and infrastructure as code:

- `--json` on every command, stable exit codes, and no file needed in a pipeline (just two environment variables).
- Enroll nodes: create enrollment keys (single-use, ephemeral, expiring) and print only the secret to feed your provisioning.
- See your fleet: list and inspect nodes, revoke one, rescan or pause and resume a route.
- A dedicated API token scope (`enroll`) for pipelines that only enroll nodes: it can create short-lived single-use keys and
  read, nothing else.

It is a single static binary with no dependencies, independent of the regadio node.

## Install

```sh
curl -fsSL https://github.com/regad-io/rgdctl/releases/latest/download/install.sh | sh
```

It detects your OS and architecture (Linux and macOS, amd64 and arm64), downloads the release, verifies its SHA-256 and the
ed25519 signature of `checksums.txt`, and installs `rgdctl` into `~/.local/bin` (or `/usr/local/bin` as root). It installs
nothing that does not match. On Windows, download the `.zip` from the [releases](../../releases) page.

Variables: `RGDCTL_VERSION` (for example `0.1.0`) and `RGDCTL_INSTALL_DIR`.

## Quick start

```sh
# Interactive: save a profile (the token is read from stdin, never from an argument)
echo "$TOKEN" | rgdctl login --server https://acequia.example.com --token-stdin --name prod
rgdctl whoami

# Pipelines: no file, just the environment
export ACEQUIA_SERVER=https://acequia.example.com
export ACEQUIA_TOKEN=rgd_a_...

# A single-use, ephemeral enrollment key, printed alone so you can capture it
KEY=$(rgdctl keys create --ephemeral --max-uses 1 --expires 1h --tag gpu -o secret)

rgdctl nodes list --json
rgdctl nodes command gpu-1 rescan --route <route-id>
```

| Command | What it does |
|---|---|
| `login`, `whoami` | Save a profile and check who the token is (organization, role, scopes). |
| `keys create \| list \| revoke` | Enrollment keys. `create` supports `--ephemeral`, `--reusable`, `--max-uses`, `--expires`, `--tag`, `-o secret`. |
| `nodes list \| get \| revoke \| command` | Your fleet. Nodes can be referred to by name or id. |

Credentials: `ACEQUIA_SERVER` and `ACEQUIA_TOKEN` take precedence over profiles, which live in
`~/.config/rgdctl/config.json` (mode 0600). The server must be `https` (plain `http` only for localhost).
Exit codes: 0 ok · 1 error · 2 usage · 3 credentials or permission · 4 not found · 5 cannot connect.

## Status

regadio and acequia are in **pre-alpha**. This repository only hosts the `rgdctl` releases (signed binaries and the
installer); the first one will be published together with the alpha. Want early access? Visit **[regad.io](https://regad.io)**.

The license terms of the binaries will be published with the first release.
