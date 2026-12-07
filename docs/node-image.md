# Node image and updates

Which image a node runs, how it updates itself, how to roll back, and how to
build an image yourself.

## Which image

The stacks default to `ghcr.io/orbinum/node:<network>-latest`. Set
`ORBINUM_IMAGE` in `.env` to pin a version or to use an image you built:

```sh
ORBINUM_IMAGE=ghcr.io/orbinum/node:0.1.0-rc.24
```

**Floating tag or pinned version: choose knowingly.**

- **Floating** (`<network>-latest`): every release reaches your node within five
  minutes, good or bad. `v0.1.0-rc.23` shipped a binary without its executable
  bit, and every node on the floating tag was recreated into a container that
  could not start.
- **Pinned**: you move when you decide to.

Both are valid. Every `.env.example` defaults to the floating tag.

## Automatic updates (Watchtower)

The validator, public RPC and private RPC stacks include
[Watchtower](https://github.com/nicholas-fedor/watchtower). Every five minutes it
checks for a new image under the node's tag and recreates the node container
with it. It only touches containers labelled for it: Caddy, the relayer and the
monitoring stack are never updated automatically.

What it is configured to do:

- **Revive a broken node.** If a bad image leaves the node `Created` or
  `Restarting`, Watchtower restarts it as soon as a fixed image is published
  under the same tag. A default Watchtower only looks at running containers, so
  before this a node killed by a bad image needed someone to log in.
- **Delete the replaced image.** Keeping every old image filled a 75 GB disk and
  stalled a node.

A stack deployed before these settings existed picks them up with one
`git pull && docker compose up -d`.

## Rolling back

Old images are deleted locally, so a rollback pulls the previous version from
GHCR:

```sh
# .env
ORBINUM_IMAGE=ghcr.io/orbinum/node:<previous tag>
```

```bash
docker compose up -d <node service>
```

## Building the image

`common/Dockerfile` builds `orbinum-node` from a checkout of the
[`node`](../../node) repo next to this one.

```bash
# testnet: needs the Hyperbridge testnet feature
docker build -f common/Dockerfile --build-arg CARGO_FEATURES=hyperbridge-testnet \
  -t orbinum-node:testnet ../node

# mainnet
docker build -f common/Dockerfile -t orbinum-node:mainnet ../node
```

**A testnet image needs `CARGO_FEATURES=hyperbridge-testnet`.** The Hyperbridge
coprocessor is fixed at compile time. Without the feature the runtime carries
mainnet's `Polkadot(3367)` and rejects every proxied ISMP request. Nothing fails
at build or deploy time: it shows up only when a relayer tries to work.

Check the result instead of trusting the flag: the `node` repo ships
`scripts/verify-coprocessor.sh <testnet|mainnet> [binary]`, which reads the
coprocessor back from a running node. Images published by the release workflow
already have the right feature for each network.
