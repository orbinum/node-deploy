# Private RPC

A synced archive node for **your own** use: an app, an indexer, scripts or local
development. Unlike the [public RPC](rpc-node.md), nothing is reachable from the
internet, so there is no domain, Cloudflare, Caddy or TLS to set up.

Stack: `testnet/private-rpc`. Before you start, read
[Getting started](getting-started.md).

## When to use it

- You need an RPC endpoint and do not want to depend on (or overload) the public
  ones.
- You run an indexer. It should never share an RPC node with users: a heavy
  catch-up on a shared node is what took the public explorer down once. Run the
  indexer on the same host as this node.

## How it is exposed

- The RPC listens on **loopback only**: reachable from the same host and from
  containers using host networking, never from outside.
- It is an **archive** node (state and blocks), so any block can be queried or
  re-indexed. A pruned node fails those queries with `State already discarded`.
- It syncs from the bootNodes in the chain spec, or from the peers you list in
  `RESERVED_NODES`. It is not a bootnode, so nobody depends on its PeerId.

## Start it

```bash
cd testnet/private-rpc
cp .env.example .env      # set RPC_NAME and RPC_NODE_KEY (openssl rand -hex 32)
docker compose up -d
```

Wait for the full sync (`"isSyncing": false` in `system_health`, see
[Getting started](getting-started.md#day-to-day-commands)), then use it from the
same host:

- `ws://127.0.0.1:9944`: WebSocket (Substrate)
- `http://127.0.0.1:9944`: HTTP (EVM and JSON-RPC)

Use your `RPC_PORT` instead of `9944` if you changed it.

## Tuning

`.env.example` documents each option. The ones you are most likely to touch:

| Variable                         | What it does                                                 |
| -------------------------------- | ------------------------------------------------------------ |
| `RESERVED_NODES`                 | Peer with specific nodes, for example on a private network   |
| `P2P_BIND`                       | Bind P2P to a private IP to keep it off the public interface |
| `NO_PRIVATE_IPV4`                | Leave empty when your peers use private IPs                  |
| `RPC_MEM_LIMIT`, `RPC_CPUS`      | Container resource caps                                      |
| `RPC_DB_CACHE`, `RPC_TRIE_CACHE` | Node caches                                                  |

## Updates

The stack runs its own Watchtower, scoped to this node only, so it can share a
host with other stacks. See [Node image and updates](node-image.md).
