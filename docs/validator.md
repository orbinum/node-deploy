# Validator

A validator joins the network and authors blocks. It has no public RPC: the RPC
is bound to `127.0.0.1` on the host, which is why it can safely run
`--rpc-methods Unsafe` for key management.

Stack: `testnet/validator` or `mainnet/validator`. Before you start, read
[Getting started](getting-started.md).

## 1. Network

The validator needs TCP **30333** reachable by its peers: from the whole
internet, or only from its sentries if it runs behind them (recommended, see
below).

## 2. Start the node

```bash
cd testnet/validator      # or mainnet/validator
cp .env.example .env       # set VALIDATOR_NAME and VALIDATOR_NODE_KEY
docker compose up -d
```

Generate the node key with `openssl rand -hex 32`.

Bootstrapping a new validator on an empty volume can be faster with warp sync
(`SYNC_MODE` in `.env.example` explains when it applies and what it costs).

## 3. Put it behind sentries (recommended)

A sentry is one of your own [public RPC nodes](rpc-node.md) that the validator
talks to instead of strangers.

Why: private spends are unsigned, so every node they reach checks their
zero-knowledge proof on arrival, and a peer that sends invalid ones loses too
little reputation to be banned. A validator that takes transactions only from
its own sentries never pays that cost for strangers. It also cannot resync off a
stranger serving a longer but dead fork.

```bash
# validator .env: talk only to the sentries
RESERVED_NODES=--reserved-only --reserved-nodes /ip4/<sentry-ip>/tcp/30333/p2p/<sentry-peer-id>

# each sentry's .env: reach the validator, but stay public (no --reserved-only)
RESERVED_NODES=--reserved-nodes /ip4/<validator-ip>/tcp/30333/p2p/<validator-peer-id>
```

Then allow `30333` on the validator only from the sentries' IPs.

**Never use `--reserved-only` without a sentry listed**: the node then talks to
no one and never syncs. Without a sentry, leave `RESERVED_NODES` empty and keep
`30333` public.

## 4. Session keys

Do this once the node is synced (`"isSyncing": false` in `system_health`).
Generate the keys **on the node itself**, then register them on-chain:

```bash
# 0. Your account's public key as hex (32 raw bytes behind the SS58 address)
docker exec orbinum-validator orbinum-node key inspect <your SS58 address>

# 1. Generate. Returns {"keys": 0x…, "proof": 0x…}: keys = Aura + GRANDPA public
#    keys (64 bytes); proof = one signature per key over your account id.
docker exec orbinum-validator curl -s -H 'Content-Type: application/json' \
  -d '{"id":1,"jsonrpc":"2.0","method":"author_rotateKeysWithOwner","params":["<account hex>"]}' \
  http://localhost:9944

# 2. Submit session.setKeys(keys = <keys>, proof = <proof>) from that same
#    account, in the Hub (https://app.orbinum.network): Staking → Operate →
#    Session keys → Paste keys. Polkadot.js Apps can't connect to Orbinum.

# 3. Check the keystore really holds them. Must return true.
docker exec orbinum-validator curl -s -H 'Content-Type: application/json' \
  -d '{"id":1,"jsonrpc":"2.0","method":"author_hasSessionKeys","params":["<keys>"]}' \
  http://localhost:9944
```

Things that go wrong silently:

- **Rotating on one host and registering from another** leaves the chain holding
  keys no node can sign with. Every other check passes and the validator never
  authors. Step 3 catches it.
- **The proof is verified on-chain** (`spec_version` 11 and later). `0x00`, an
  empty value, or a proof made for another account fails with
  `Session.InvalidProof`.
- **No `proof` field in step 1** means the node is still on an older runtime.
  Wait until it is synced and rotate again.

The commands use `docker exec` because the RPC port inside the container is
always `9944`, while on the host it is whatever `RPC_PORT` you set.

## More

- Full walkthrough on the docs site:
  [Run a Validator Node](https://docs.orbinum.net/validators/running-a-validator).
- What the node reports to telemetry: [Telemetry](telemetry.md).
