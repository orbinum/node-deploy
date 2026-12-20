# Hyperbridge relayer

Tesseract exchanges GRANDPA finality proofs between Orbinum and Hyperbridge (Paseo) and carries
ISMP messages between them. It holds no authority: the receiving side verifies every proof, so a
forged one is rejected. Anyone may run one.

| File                   | What                                                                         |
| ---------------------- | ---------------------------------------------------------------------------- |
| `docker-compose.yml`   | Tesseract, host networking                                                   |
| `relayer.toml.example` | Tesseract's config template ([how to fill it](../../docs/relayer-config.md)) |
| `.env.example`         | Resource limits and log level                                                |

This stack runs no node: Tesseract reads Orbinum from an archive node over the private network.

## Deploy

```bash
cp .env.example .env
cp relayer.toml.example relayer.toml
$EDITOR relayer.toml          # signers and the Orbinum endpoint
docker compose up -d
```

Tesseract restarts until the node it points at answers, which is expected on a fresh box.

## Updating

Tesseract floats on `latest` and nothing updates it automatically, so a change of image is always
deliberate:

```bash
docker compose pull tesseract && docker compose up -d tesseract
```

## Checking it works

Both heights must climb. Each direction is only visible from the far side.

| Direction             | Ask                                         | Client                    |
| --------------------- | ------------------------------------------- | ------------------------- |
| Orbinum → Hyperbridge | `https://gargantua.rpc.polytope.technology` | `SUBSTRATE-orbi` / `ORBI` |
| Hyperbridge → Orbinum | our node, `http://10.0.0.10:9944`           | `KUSAMA-4009` / `PAS0`    |

```bash
curl -s -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"ismp_queryStateMachineLatestHeight",
       "params":[{"state_id":"SUBSTRATE-orbi","consensus_state_id":"ORBI"}]}' \
  https://gargantua.rpc.polytope.technology
```

For the reverse, send `KUSAMA-4009` / `PAS0` to our node.

## Logs

```bash
docker logs -f orbinum-tesseract 2>&1 | grep 'Transmitting consensus proof'
```

Each proof sent logs `from <source> to <destination>`. A proof still being built logs nothing at
`info`, so to watch a direction that sends nothing, set `TESSERACT_LOG=info,tesseract=debug` in
`.env` and run `docker compose up -d tesseract`.

| Log line                                                     | Meaning                                                  |
| ------------------------------------------------------------ | -------------------------------------------------------- |
| `inbound consensus has stalled — restarting`                 | Orbinum → Hyperbridge past its watchdog window           |
| `outbound HB → substrate consensus has stalled — restarting` | Hyperbridge → Orbinum past its watchdog window           |
| `no new messages` over ranges that had messages              | Orbinum endpoint is not archive                          |
| `Skipping Failed tx`                                         | Wrong `hashing`, or an EVM RPC without `debug_traceCall` |

## Watchdog

Tesseract restarts itself when the bridge goes stale for longer than the window in `relayer.toml`.
There is one window, on `SUBSTRATE-orbi`/`ORBI`, and it covers both directions; an entry for
`PAS0` is ignored. It is 7 days, the `PAS0` unbonding period: the monitor compares the last
on-chain update with now, so a window shorter than the gap restarts Tesseract every ~13 minutes
and a catch-up proof never lands (on 2026-12-19, 40 h behind, both 900 s and a day looped).

If `PAS0` gets no update for 7 days (its unbonding period), it expires on Orbinum and has to be
reset with root. `docker inspect orbinum-tesseract --format '{{.RestartCount}}'` climbing fast is
the sign of a watchdog loop. Details: [relayer config](../../docs/relayer-config.md#relayer-the-watchdog).

## Ports

None. Tesseract only makes outbound connections, so there is no port to open or collide with.
