# Getting started

What every stack in this repo has in common: the host it needs, how to start it,
and the commands you use to operate it.

## Host requirements

- A Linux host on **x86_64**. The node image is built for `linux/amd64`.
- **Docker Engine** with the **Compose plugin** (`docker compose`, not
  `docker-compose`).
- A clone of this repo on the host. Stacks mount files from the repo (chain
  spec, Caddyfile), so run them from the clone, not from a copy of one
  directory.
- Firewall rules for the role you run. See [Ports](#ports).

## Start a stack

Each role lives in `<network>/<role>/`, with a `docker-compose.yml` and a
`.env.example`.

```bash
cd testnet/<role>
cp .env.example .env
$EDITOR .env
docker compose up -d
```

- **`.env.example` is the reference.** Every variable is explained in the file
  next to it, grouped by topic (identity, peering, ports, resources). Read it
  before filling `.env`.
- **`docker-compose.yml` explains itself in its header.** The top of each file
  says what the stack does and why it is built that way.
- **Run compose from inside the directory.** Paths like
  `../chainspec/testnet-spec.json` are relative to it.

### Node key

Every node needs a libp2p node key (`VALIDATOR_NODE_KEY` or `RPC_NODE_KEY`):

```bash
openssl rand -hex 32
```

Keep it stable. The key decides the node's PeerId, and other nodes reference
that PeerId in their `RESERVED_NODES` or in the chain spec's bootNodes. A new key
looks like a different node to the network.

### Node name

`VALIDATOR_NAME` or `RPC_NAME` is required: the node refuses to start without
it. It is the name telemetry shows, so make it identifiable. See
[Telemetry](telemetry.md).

## Pulling the image

`ghcr.io/orbinum/node` is **public**. `docker compose pull` works with no
credentials.

**If a pull fails with `denied` on a host that used to work**, Docker is sending
a stored credential that has expired instead of pulling anonymously. Remove it:

```bash
docker logout ghcr.io
docker compose pull
```

An expired token in `~/.docker/config.json` blocked the pull on every node
during the `v0.1.0-rc.23` recovery. That is why the image is public and no host
stores a token.

<details>
<summary>Only if the registry really asks for credentials</summary>

If a pull still fails with `denied` **after** `docker logout`, the package was
made private again or you are pulling another image. Log in with a **classic**
personal access token scoped to `read:packages` only:

```bash
read -rs GHCR_PAT   # paste the token; it does not echo and stays out of history
echo "$GHCR_PAT" | docker login ghcr.io -u <github-username> --password-stdin
unset GHCR_PAT
```

Fine-grained tokens do not work with GHCR unless the org grants Packages access
explicitly.

The credential is stored in `~/.docker/config.json` as reversible base64 and
does not expire on its own. The day it is revoked, every pull fails with
`denied` while the image is fine. If you add one, write down where, so it can be
removed later.

</details>

## Day-to-day commands

Run these from the stack's directory. Container names: `orbinum-validator`,
`orbinum-rpc-node`, `orbinum-private-rpc`.

```bash
# Follow the node's logs
docker compose logs -f

# Sync status and peer count (inside the container, port is always 9944 there)
docker exec <container> curl -s -H 'Content-Type: application/json' \
  -d '{"id":1,"jsonrpc":"2.0","method":"system_health","params":[]}' \
  http://localhost:9944

# Stop the stack (keeps the chain data)
docker compose down
```

`docker compose down -v` also **deletes the volumes**, which means the chain
database. The node then resyncs from block 0, which takes a long time for an
archive node. Use it only when you mean to start over.

### Applying a change to `.env`

```bash
docker compose up -d --force-recreate <service>
```

Not `docker compose restart`. A container's command is fixed when it is created,
so `restart` brings the node back with its old arguments and the edited `.env`
seems to do nothing. `docker compose config` does not help either: it prints
what _would_ apply, not what the running container has. To see the arguments a
running node actually has:

```bash
docker inspect <container> --format '{{join .Config.Cmd " "}}'
```

## Ports

Defaults. Each one can be changed in `.env`.

| Port  | Used for                          | Who should reach it                                     |
| ----- | --------------------------------- | ------------------------------------------------------- |
| 30333 | P2P (libp2p)                      | Peers. Public, or only your sentries for a validator    |
| 9944  | RPC (HTTP and WebSocket)          | Local only. The public RPC serves it through Caddy      |
| 9945  | Public RPC's WebSocket upstream   | Local only (Caddy)                                      |
| 443   | HTTPS/WSS (public RPC, via Caddy) | Cloudflare's ranges only. See [Public RPC](rpc-node.md) |
| 9615  | Prometheus metrics                | Your monitoring host only                               |

## Next

- Run a role: [Validator](validator.md), [Public RPC](rpc-node.md),
  [Private RPC](private-rpc.md).
- Understand how the node updates itself: [Node image and updates](node-image.md).
