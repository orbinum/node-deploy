# Relayer configuration

How to fill `testnet/relayer/relayer.toml`, the config of the Tesseract relayer between Orbinum
and Hyperbridge on Paseo. Start from the template:

```bash
cd testnet/relayer
cp relayer.toml.example relayer.toml
$EDITOR relayer.toml
```

`relayer.toml` is gitignored: it holds the signer secrets in the clear. Tesseract does not expand
environment variables in it, so every value, RPC endpoints included, is written literally.

## The two directions

| Direction             | Proves                                  | Config section            | Stored as           |
| --------------------- | --------------------------------------- | ------------------------- | ------------------- |
| Orbinum → Hyperbridge | Orbinum's GRANDPA finality              | `[orbinum.consensus]`     | `ORBI` on Gargantua |
| Hyperbridge → Orbinum | Paseo's GRANDPA, with para 4009 headers | `[hyperbridge.consensus]` | `PAS0` on Orbinum   |

Each is only visible from the far side: read `ORBI` from Gargantua and `PAS0` from our node.

## `[hyperbridge]`

| Key      | Value                                     | Notes                                      |
| -------- | ----------------------------------------- | ------------------------------------------ |
| `rpc_ws` | `wss://gargantua.rpc.polytope.technology` | Hyperbridge on Paseo                       |
| `signer` | hex sr25519 secret                        | Needs no balance (see [Signers](#signers)) |

## `[hyperbridge.consensus]`

| Key                          | Value                         | Notes                                                            |
| ---------------------------- | ----------------------------- | ---------------------------------------------------------------- |
| `type`                       | `"grandpa"`                   |                                                                  |
| `rpc`                        | `wss://pas-rpc.stakeworld.io` | Paseo, the **relay** chain: Hyperbridge's finality comes from it |
| `slot_duration`              | `6000`                        | Required, no default. Polkadot mainnet would be `12000`          |
| `consensus_update_frequency` | `60`                          | Seconds between attempts                                         |
| `para_ids`                   | `[4009]`                      | Hyperbridge's para id; proves it through Paseo                   |
| `max_block_range`            | `10000`                       | See below                                                        |

`max_block_range` is how far past the stored state one proof may reach. The default, 2400, never
catches up once behind, since Paseo makes ~14,400 blocks a day. 10,000 covers a multi-hour outage;
beyond it the proof walks the range block by block over RPC, which is slow but still converges.

## `[orbinum]`

| Key                  | Value                 | Notes                                           |
| -------------------- | --------------------- | ----------------------------------------------- |
| `type`               | `"substrate"`         |                                                 |
| `rpc_ws`             | `ws://10.0.0.10:9944` | **Archive** node, private network (see below)   |
| `signer`             | hex sr25519 secret    | Needs no balance                                |
| `consensus_state_id` | `"ORBI"`              | Our id on Hyperbridge; not the state machine id |
| `hashing`            | `"Blake2"`            | **Required** (see below)                        |

**Archive node.** Tesseract finds our outbound messages with `ismp_queryEvents`, which re-executes
the runtime at each block. A pruned node returns an empty list and no error: the relayer logs
"no new messages", forwards nothing, and still looks healthy because consensus needs no history.

| Endpoint                            | Use                                                         |
| ----------------------------------- | ----------------------------------------------------------- |
| `ws://10.0.0.10:9944` (rpc-1)       | Works today. Also serves the explorer and the public        |
| `ws://10.0.0.30:9944` (private-rpc) | Long-term home, once it opts in (`RPC_EXTERNAL` + firewall) |
| `wss://rpc-1.testnet.orbinum.io`    | Don't: Cloudflare closes idle WebSockets between proofs     |

**`hashing = "Blake2"`.** Without it Tesseract uses Keccak, Hyperbridge rejects every message as
`Ismp.InvalidMessage`, and the log only says `Skipping Failed tx`. Consensus is unaffected, so the
bridge looks healthy while every message is dropped.

## `[orbinum.consensus]`

| Key                          | Value            | Notes                                           |
| ---------------------------- | ---------------- | ----------------------------------------------- |
| `type`                       | `"grandpa"`      |                                                 |
| `rpc`                        | same as `rpc_ws` | Any synced node would do; one address to change |
| `slot_duration`              | `6000`           |                                                 |
| `consensus_update_frequency` | `60`             |                                                 |
| `para_ids`                   | `[]`             | Orbinum is standalone                           |

`grandpa_proveFinality` works under `--rpc-methods Safe`.

## `[relayer]`: the watchdog

`maximum_update_intervals` restarts Tesseract when the bridge goes stale. The monitor waits 600 s
after start, then checks every 180 s. One entry, `SUBSTRATE-orbi`/`ORBI`, and its window covers
**both** directions: the monitor checks Hyperbridge's view of Orbinum (`ORBI`) and Orbinum's view of
Hyperbridge (`PAS0`) against the same number. An entry for `KUSAMA-4009`/`PAS0` is ignored, since
that is Hyperbridge itself (`tesseract/relayer/src/monitor.rs`).

The window is `604800`, 7 days, the `PAS0` unbonding period. The monitor compares the chain's
last update time with now, so once a direction is behind by more than the window, every check
fails and Tesseract restarts ~13 minutes after each start, whatever it was doing. After an outage
the Hyperbridge → Orbinum catch-up proof walks the Paseo range block by block, one GRANDPA set at
a time, and a restart throws that work away. On 2026-12-19, ~98,700 Paseo blocks (~40 h) behind,
900 killed it every ~11 minutes (933 restarts) and 86400 still every ~15, so none landed. Past
7 days `PAS0` has expired on Orbinum and needs a root reset, which no restart fixes, so a longer
window only catches a hung task. The cost: a stalled direction waits that long for its automatic
restart; watch it with alerts, not with the watchdog.

## Optional: delivering to BSC testnet

Without a section for an EVM chain, messages to it stop at Hyperbridge. To deliver them:

```toml
[bsc-testnet]
type = "evm"
rpc_urls = ["https://data-seed-prebsc-1-s1.binance.org:8545"]
signer = "0x…"
```

- **The signer pays gas**: a secp256k1 key holding testnet BNB
  ([faucet](https://www.bnbchain.org/en/testnet-faucet)).
- **The RPC must support `debug_traceCall`**: Tesseract simulates each message, and a failed trace
  drops it as `Skipping Failed tx`. Check an endpoint before using it:

  ```bash
  curl -s -X POST -H 'Content-Type: application/json' \
    -d '{"jsonrpc":"2.0","id":1,"method":"debug_traceCall","params":[{"to":"0x0000000000000000000000000000000000000000","data":"0x"},"latest",{"tracer":"callTracer"}]}' \
    <endpoint>
  ```

- Use one endpoint, not a mix of tracing and non-tracing ones.
- A zero dispatch fee is fine: `minimum_profit_percentage` defaults to 0, which relays everything.

## Signers

Generate one sr25519 key per chain and take the **secret seed** (hex):

```bash
docker run --rm parity/subkey:latest generate --scheme sr25519
```

Neither needs a balance: consensus proofs go through `Ismp::handle_unsigned`, with no signature,
nonce or fee, and Orbinum dispatches with a zero fee, so no reward accrues. Only the EVM signer
needs funds.
