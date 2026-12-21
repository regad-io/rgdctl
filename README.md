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

## Usage

```
rgdctl [--profile NAME] [--json] <command> [options]
```

Options can go before or after the arguments (`rgdctl nodes get gpu-1 --json`).

### Global options

| Option | What it does |
|---|---|
| `--json` | Machine-readable output. Results go to stdout as JSON; errors go to stderr as `{"error":{"code","message","exit_code"}}`. |
| `--profile NAME` | Use the saved profile `NAME` instead of the current one (also `RGDCTL_PROFILE`). |

### Environment variables

| Variable | What it does |
|---|---|
| `ACEQUIA_SERVER` | URL of your acequia server (`https://…`). Overrides the profile. |
| `ACEQUIA_TOKEN` | API token (`rgd_a_…`). Overrides the profile. With both variables set, no file is read or written. |
| `RGDCTL_PROFILE` | Name of the profile to use, same as `--profile`. |
| `RGDCTL_CONFIG` | Path of the profiles file (default `~/.config/rgdctl/config.json`). |
| `RGDCTL_ALLOW_INSECURE` | `1` allows a plain `http://` server on a trusted network. Without it only `https://` and localhost are accepted, so the token never travels in clear text. |

### `rgdctl login`

Saves a server and token as a profile, after checking them with the server (nothing is saved if the server rejects the token).
It then shows who the token is and warns if it is an admin token. The first profile becomes the current one.

| Option | What it does |
|---|---|
| `--server URL` | acequia URL. Defaults to `ACEQUIA_SERVER`. |
| `--token-stdin` | Read the token from standard input. Without it, the token is read from `ACEQUIA_TOKEN`. It is never accepted as an argument, so it does not end up in your shell history. |
| `--name NAME` | Profile name (default: `--profile`, or `default`). |
| `--no-verify` | Save without checking with the server. |

### `rgdctl whoami`

Shows what the current credentials are: the server and where the credentials come from (environment or profile), the kind
(`api_token`), the organization with its tier, the role and the token scopes.

### `rgdctl keys`

Enrollment keys (`rgd_k_…`) are what a node presents once to join. A node that enrolls then gets its own token.

**`rgdctl keys create`** creates a key and prints its secret. **The secret is shown only now**; acequia keeps just its hash.

| Option | What it does |
|---|---|
| `--name NAME` | A label to recognize the key (default `rgdctl-<date>`). |
| `--ephemeral` | The nodes enrolled with this key are ephemeral (autoscaled or short-lived machines): their names can be recycled. |
| `--reusable` | The key can enroll several nodes. Without it, the key is single-use. |
| `--max-uses N` | Maximum number of nodes that can use the key. Only for `--reusable` keys (a single-use key always allows 1); `0` means no limit. |
| `--expires WHEN` | When the key stops working: a duration (`1h`, `36h`, `7d`) or a date (`2026-12-31T00:00:00Z`). If omitted, the server applies its default (30 days). Reusable keys have a server-side maximum (90 days by default). |
| `--tag TAG` | A label the enrolled nodes inherit; routes are assigned to nodes by label. Repeatable or comma-separated (`--tag gpu --tag eu` or `--tag gpu,eu`). |
| `-o FORMAT` | `table` (default): a summary plus the secret. `json`: same as `--json`. `secret`: **only** the secret on stdout, for `KEY=$(…)`. |

**`rgdctl keys list`** lists the keys of your organization: id, name, prefix, state (`activa` active, `vencida` expired,
`agotada` used up, `revocada` revoked), uses (`used/max`), ephemeral and expiry. It never shows secrets.

**`rgdctl keys revoke <id>`** revokes a key so that no new node can use it.

| Option | What it does |
|---|---|
| `--revoke-nodes` | Also revokes the live nodes that already enrolled with this key. Use it if the key leaked: revoking only the key does not affect nodes that already joined, because each one has its own token. |

### `rgdctl nodes`

Wherever a command takes `<node>`, you can pass the node's **name** or its **id**. A name must be unique among live nodes.

**`rgdctl nodes list`** lists your nodes: id, name, state (`online`, `offline`, `revoked`), tags, agent version, config
(`applied/desired` version, marked if the node rejected it) and last heartbeat.

| Option | What it does |
|---|---|
| `--tag TAG` | Only nodes that have **all** the given tags. Repeatable. |
| `--state STATE` | `online`, `offline` or `revoked`. By default, every node except the revoked ones. |

**`rgdctl nodes get <node>`** shows one node in detail: state, tags, host, provider and region, agent version and update
channel, applied and desired configuration (and why the node rejected it, if it did), last heartbeat and how many routes it runs. If the node holds age identities for sealed credentials, it also prints their fingerprints (`identidades:`).

**`rgdctl nodes revoke <node>`** revokes a node: it can no longer connect, and the routes only it was running are reassigned to another matching node when there is one. It cannot be undone.

| Option | What it does |
|---|---|
| `--yes` | Required confirmation. Without it, nothing happens. |

**`rgdctl nodes command <node> <action> --route <id>`** sends a command to a node. The node runs it and reports the result;
a command that is not picked up within 24 hours expires.

| Parameter | What it does |
|---|---|
| `<action>` | `rescan`: the node looks at the route's source again. For a folder route it walks the folder and queues every file (already replicated ones are skipped or overwritten according to the route's `skip_existing`); for a bucket-polling route it forgets which objects it had already seen, so the next poll considers them all. `pause`: the node stops processing the route. `resume`: it starts again. |
| `--route ID` | **Required.** The id of the route the action applies to. |

### `rgdctl billing`

Shows the organization's tier, credit balance and usage for the month. Any role can run it (the token only needs read access). It takes no parameters.

It prints the state (`normal`, `saldo bajo` low balance, overdraft margin, or paused: no new transfers start until you top up), the balance and how many days it lasts at the current pace, the tier with its limits and what is in use (simultaneous nodes, endpoints, history), what is missing to reach the next tier, the month's usage per unit (node-hours and delivered objects, with the free allowance and cost), the month's cost and the projected cost, and the credit batches (purchase or courtesy, remaining, expiry). If the organization can top up it also prints the minimum and default amounts; topping up is done in the panel. With `--json` it prints the full response. If billing is off on the server it says `cobro apagado`.

### `rgdctl credential-keys`

The organization's **credential keys** are the age public keys that endpoint credentials are [sealed](https://docs.regad.io/concepts/sealed-credentials/) for. This command manages only the **public** keys and their fingerprint: the private identity lives on your nodes and never reaches acequia (`add` refuses a private identity). Add and retire need the `admin` scope; `list` reads like any token.

**`rgdctl credential-keys list`** lists the keys: id, label, type (`node` or `recovery`), fingerprint, state (`activa` active, `retirada` retired), the sealed endpoints that use it and how many live nodes report holding its identity.

**`rgdctl credential-keys add <age1…>`** registers a public key, for example one generated with `age-keygen`. It also accepts the line `# public key: age1…` that `age-keygen` prints.

| Option | What it does |
|---|---|
| `--label TEXT` | A label to recognize the key (up to 64 characters). |
| `--kind KIND` | `node` (default): the identity goes on the nodes. `recovery`: the identity is kept outside the nodes. |

**`rgdctl credential-keys retire <id|fingerprint>`** stops using a key to seal. The fingerprint can be typed with or without spaces. It cannot be undone, and acequia refuses if a sealed endpoint would be left without any active key.

| Option | What it does |
|---|---|
| `--yes` | Required confirmation. Without it, nothing happens. |
| `--force` | Retire it even if that leaves sealed endpoints without an active key (for example, the identity leaked). |

To rotate from a pipeline: `add` the new key, seal the endpoints again in the panel, put the new identity on the nodes and `retire` the old one. The fingerprint that `nodes get` prints under `identidades` is the one to compare.

### Other commands

`rgdctl version` prints the version. `rgdctl help` prints the summary of commands.

### Credentials and exit codes

`ACEQUIA_SERVER` and `ACEQUIA_TOKEN` take precedence over profiles. Profiles live in the config file with mode `0600`
(`rgdctl` refuses to read one that other users can read). `rgdctl` does not follow redirects, so the token is never sent to
another host.

| Exit code | Meaning |
|---|---|
| 0 | Success |
| 1 | Error from the server or an internal error |
| 2 | Wrong usage (unknown option, missing argument, invalid value) |
| 3 | Missing or invalid credentials, or not allowed (the token lacks the permission) |
| 4 | Not found |
| 5 | Cannot connect to the server |

## API token scopes

| Scope | Allows |
|---|---|
| `read` | See nodes, routes, activity and sync, and list the credential keys. |
| `operate` | Also send commands to nodes. |
| `admin` | Also edit configuration, create and revoke keys and tokens, add and retire credential keys, and revoke nodes. |
| `enroll` | For pipelines that only enroll nodes: read, plus create enrollment keys that are ephemeral, single-use and valid at most 24 hours. Nothing else. It must expire and cannot be combined with other scopes. |

## Status

regadio and acequia are in **pre-alpha**. This repository only hosts the `rgdctl` releases (signed binaries and the
installer); the first one will be published together with the alpha. Want early access? Visit **[regad.io](https://regad.io)**.

The license terms of the binaries will be published with the first release.
