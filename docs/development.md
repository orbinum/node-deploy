# Development

How this repo is organized and how to change it safely.

## Layout and conventions

- **One directory per `<network>/<role>`**, each with a `docker-compose.yml` and
  a `.env.example`. `mainnet/` mirrors `testnet/` for the roles it has.
- **`.env.example` documents every variable** next to its default, grouped in
  `─── Section ───` blocks. A new variable goes there with its explanation.
- **`docker-compose.yml` explains itself in one header** at the top of the file,
  split into `─── Section ───` blocks. No comments between the YAML lines.
- **Shared assets live in `common/`**: the node `Dockerfile`, the Caddy image
  (`Caddy.Dockerfile`, Caddy plus the rate-limit plugin) and the `Caddyfile` used
  by every public RPC stack.
- **Secrets never enter git**: `.env`, `origin.pem`, `origin.key`,
  `relayer.toml` and similar files are gitignored.

## Tooling

Linting runs through [pre-commit](https://pre-commit.com): prettier (YAML, JSON,
Markdown), yamllint, hadolint and basic file hygiene.

```bash
make install   # install the git hooks, once
make lint      # run every hook on every file, fixing what it can
make fmt       # prettier only
make check     # lint without modifying files (what CI runs)
```

## Tests

```bash
# Static checks on the public RPC stacks and the Caddyfile. Stdlib only, no Docker.
python3 -m unittest tests/test_rpc_config.py -v

# End to end: the real Caddy image against a fake node, proving the upstream
# connection caps keep the node under its limit. Needs Docker.
python3 tests/test_caddy_conn_cap.py
```

## CI

`.github/workflows/lint.yml` runs on every push to `main` and on pull requests:
`tests/test_rpc_config.py`, then every pre-commit hook.

## Changing the Caddyfile

The header of `common/Caddyfile` explains its connection budget and why it is
tested. To deploy a change on a host:

```bash
docker compose up -d --force-recreate caddy
```

Never `restart` or `reload`: the file is bind-mounted, `git pull` replaces it
instead of editing it, and the container keeps serving the old copy.

## Chain specs

This repo only **consumes** chain specs. They are generated in the
[`node`](../../node) repo. To cut a new genesis or refresh the bootNodes,
regenerate the spec there and copy the resulting `*-spec.json` into
`<network>/chainspec/`.

`mainnet/chainspec/` stays empty until the mainnet genesis exists.
