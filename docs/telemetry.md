# Telemetry

Every role can report to Orbinum's telemetry at
**[telemetry.orbinum.network](https://telemetry.orbinum.network)**: block height,
finalized blocks, peers, transactions in the pool, propagation time, version and
approximate location.

**It is on by default.** The node shows up within seconds under the name in
`VALIDATOR_NAME` or `RPC_NAME`.

Telemetry is an outbound connection: it opens no port and needs no firewall
change, so it works on nodes whose RPC is loopback-only.

## Verbosity

| Role        | Level | Why                                                                                                        |
| ----------- | ----- | ---------------------------------------------------------------------------------------------------------- |
| Validator   | `1`   | Adds `afg.authority_set`, which is how the dashboard shows the node holds a key in the current GRANDPA set |
| Every other | `0`   | Carries everything the dashboard shows for a non-validator                                                 |

## Opting out

Set the variable to empty in the node's `.env`:

```sh
TELEMETRY_URL=
```

That really silences the node: the chain spec's `telemetryEndpoints` is empty,
so the node has no other endpoint to fall back to.

## Reporting somewhere else

Put the whole flag in the variable:

```sh
TELEMETRY_URL=--telemetry-url "wss://telemetry.example/submit/ 0"
```

Three details in that value are required:

- **Keep the quotes.** The node reads `"<url> <level>"` as one argument. Without
  them the level is parsed as a separate flag and the node does not start.
- **Keep the trailing slash.** `/submit` without it does not connect.
- **The digit is the verbosity level**, not a placeholder.

## Applying the change

Recreate the container. `restart` keeps the old arguments:

```sh
docker compose up -d --force-recreate <service>
```

See [Applying a change to `.env`](getting-started.md#applying-a-change-to-env).
