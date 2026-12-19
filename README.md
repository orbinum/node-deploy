# Orbinum — node deploy

Docker Compose stacks for running Orbinum nodes: validators, public and private
RPC nodes, the Hyperbridge relayer and the monitoring stack. Every node joins the
network through the bootNodes baked into the chain spec.

This repo covers **user-run nodes**. Orbinum's own bootnode infrastructure lives
elsewhere and is not configured here.

## What you can run

| Role        | What it does                                                           | Stack                                    | Guide                                                        |
| ----------- | ---------------------------------------------------------------------- | ---------------------------------------- | ------------------------------------------------------------ |
| Validator   | Authors blocks. No public RPC.                                         | `testnet/validator`, `mainnet/validator` | [docs/validator.md](docs/validator.md)                       |
| Public RPC  | Archive node behind Caddy and Cloudflare for wallets, dApps, explorer  | `testnet/rpc`, `mainnet/rpc`             | [docs/rpc-node.md](docs/rpc-node.md)                         |
| Private RPC | Archive node on localhost, for your own app or indexer                 | `testnet/private-rpc`                    | [docs/private-rpc.md](docs/private-rpc.md)                   |
| Relayer     | Tesseract: carries proofs and messages between Orbinum and Hyperbridge | `testnet/relayer`                        | [testnet/relayer/README.md](testnet/relayer/README.md)       |
| Monitoring  | Prometheus, Alertmanager (Telegram) and Grafana                        | `testnet/monitoring`                     | [testnet/monitoring/README.md](testnet/monitoring/README.md) |

Mainnet has only the validator and public RPC stacks, and its chain spec is a
placeholder until the mainnet genesis exists.

## Quick start

Every stack works the same way: pick a `<network>/<role>` directory, fill its
`.env`, and start it from inside that directory.

```bash
cd testnet/validator
cp .env.example .env      # every variable is documented in the file
docker compose up -d
```

Read [Getting started](docs/getting-started.md) first: it covers the host
requirements and the commands you will use every day.

## Documentation

| Document                                     | Read it to                                                   |
| -------------------------------------------- | ------------------------------------------------------------ |
| [Getting started](docs/getting-started.md)   | Prepare a host, start any stack, operate it day to day       |
| [Validator](docs/validator.md)               | Run a validator, put it behind sentries, set session keys    |
| [Public RPC](docs/rpc-node.md)               | Serve a public endpoint behind Cloudflare and Caddy          |
| [Private RPC](docs/private-rpc.md)           | Run an archive node for your own use, reachable only locally |
| [Telemetry](docs/telemetry.md)               | Know what a node reports, change it or opt out               |
| [Node image and updates](docs/node-image.md) | Choose a tag, understand auto-updates, roll back, build      |
| [Relayer config](docs/relayer-config.md)     | Fill `relayer.toml` for the Hyperbridge relayer              |
| [Development](docs/development.md)           | Change this repo: layout, conventions, linting, tests        |

## Repository layout

```
common/           shared build assets: node image, Caddy image and Caddyfile
testnet/
  chainspec/      testnet-spec.json (genesis and bootNodes)
  validator/      validator stack
  rpc/            public RPC stack
  private-rpc/    private RPC stack
  relayer/        Hyperbridge relayer stack
  monitoring/     Prometheus, Alertmanager and Grafana
mainnet/          validator and rpc, same shape as testnet
scripts/          host helpers (Cloudflare firewall sync)
tests/            config checks run in CI
docs/             the guides above
```
