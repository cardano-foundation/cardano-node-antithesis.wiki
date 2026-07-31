# Antithesis platform report — 2026-W30

**Analyzed window:** 2026-07-20 → 2026-07-26 (UTC) · **35 runs** across **3 projects** · tenant `pragma` · antithesis `v56-17`

Cadence and publish path: [Antithesis-Reports](Antithesis-Reports).

Project-first triage separating **real client/SUT bugs**, **potential bugs**, and **genuine Antithesis-platform faults**. All run IDs are printed in full; no authenticated report URLs (open reports from the tenant UI by run ID).

---

## Projects at a glance

| Project · directory | Owner | Runs | Clean | Incomplete | State |
|---|---|---:|---:|---:|---|
| `blinklabs-io/dingo` · `dingo-praos` | wolf31o2 | 2 | 0 | 2 | 🔴 Fully blocked (setup) |
| `cardano-foundation/cardano-node-antithesis` · `cardano_amaru` | cfhal | 7 | 0 | 0 | 🟠 Node bug |
| `cardano-foundation/cardano-node-antithesis` · `cardano_node_master` | cfhal | 26 | 26 | 0 | 🟢 Healthy |

**Legend:** 🟥 **Real** (client/SUT bug or misconfig) · 🟨 **Potential bug** (unconfirmed / transient-under-fault) · 🟦 **Antithesis** (platform fault)

---

## Per-project detail (worst first)

<details>
<summary>🔴 <b>blinklabs-io/dingo · dingo-praos</b> — owner <b>wolf31o2</b> — Fully blocked: workload never reaches the node (both runs incomplete)</summary>

**What's happening:** Both runs build fine and the whole testnet comes up healthy, but the `txpump` workload targets dingo's node-to-client port `3002`, which dingo binds to `127.0.0.1` only. Every connection is refused across the compose network, so no transactions are ever submitted, the run makes no forward progress, and it ends `incomplete`. Same root cause in both runs; not fault-induced (`active_faults:{}` on all ~13k / ~8k connection-refused lines).

**🟥 Real (client/SUT) — `txpump` cannot connect to dingo's n2c port (loopback bind)**

- **Explanation:** dingo listens for node-to-client on `127.0.0.1:3002`, but `txpump` dials `p1.example:3002` over the compose network → connection refused for the entire run; no load driven; run goes idle then incomplete. No fallback node is configured, so every batch is skipped.
- **Evidence:**
  ```
  [STATUS] {"ready": true}
  # dingo (antithesis-p1-1) startup:
  listening for ouroboros node-to-node   connections on 0.0.0.0:3001
  listening for ouroboros node-to-client connections on 127.0.0.1:3002
  config: &{... PrivateBindAddr:127.0.0.1 ... PrivatePort:3002 RelayPort:3001 ...}
  # txpump (antithesis-txpump-1), active_faults:{}:
  {"level":"ERROR","msg":"failed to connect to primary node, trying fallback","primary":"p1.example:3002","err":"dial tcp p1.example:3002: dial tcp 10.89.0.3:3002: connect: connection refused"}
  {"level":"ERROR","msg":"fallback connection also failed, skipping batch","fallback":"","err":"no fallback node address configured"}
  ```
  Build succeeded (`[STATUS] {"ready": true}`); both failure moments sit ~1700 vtime-seconds after the last log line (system up but idle). Environment otherwise healthy: all 5 nodes (`p1` = `ghcr.io/blinklabs-io/dingo:main-antithesis`, `p2–p5` = `ghcr.io/blinklabs-io/cardano-node:11.0.1`) reached Healthy; dingo does chainsync fine on n2n `3001`.
- **Pointer for wolf31o2:** In the `dingo-praos` harness, either set dingo's `PrivateBindAddr` to `0.0.0.0` (`--private-bind-addr 0.0.0.0`) so port `3002` is reachable across the compose network, **or** point `txpump` at the shared IPC socket `/ipc/dingo.socket` instead of TCP `p1.example:3002`. Also configure a fallback node address so `txpump` doesn't hard-skip every batch. This one fix clears both incomplete runs.
- **Run IDs:**
  - `8feef46b0a011a1a02c77d944591347c-56-17` (moment `input_hash=-7748874954442569060 vtime=1814.3638207032343`)
  - `73ecc0ad45f061a71a67c33f9313d715-56-17` (moment `input_hash=-6113377294139109328 vtime=1813.956322088372`)

</details>

<details>
<summary>🟠 <b>cardano-foundation/cardano-node-antithesis · cardano_amaru</b> — owner <b>cfhal</b> — Node bug: Amaru relay crashes + a safety assertion that never holds</summary>

**What's happening:** The Amaru relay nodes crash on an unimplemented Responder code path and hit a ledger-rollback inconsistency; the `cluster fork depth < k` safety assertion never once holds in any run; an earlier consumer-sync liveness gap was fixed mid-window by config change #190. **No fully clean runs** — every one of the 7 has at least one failing property.

Chronology: `1084e5fb…` (07-22) → `d5dc091e…` → `1fb0e778…` → `882e350f…` → `08e2f99d…` (07-24) → `bae85ff6…` → `5271f5ea…` (07-25).

**🟥 Real (client/SUT) — Amaru relay crashes on unimplemented Responder path (`No unexpected container exits`)**

- **Explanation:** The Amaru Rust node (v0.1.2) panics on a `not implemented` branch when handling an inbound (Responder) connection, exits code 1, and auto-restarts — repeatedly (6 panics in the sampled history; property tripped 136×/139× for the two relays). A second, distinct error appears during rollback.
- **Evidence:**
  ```
  thread 'tokio-runtime-worker' (25) panicked at crates/amaru-protocols/src/connection.rs:182:18:
  not implemented: (Responder(StateResponder { chainsync_responder: StageRef(chainsync_bytes-46), muxer: StageRef(mux-34), handshake: StageRef(handshake-36), keepalive: StageRef(keepalive_handler-41), tx_submission: StageRef(tx_submission_handler-43), blockfetch...

  ERROR amaru_consensus::stages::validate_block: ledger inconsistency: contains_point was true but rollback failed error=ledger reported containing 1014.0faa03a7... but rollback failed: BlockValidationError: error rolling
  ```
  Panic occurs with `active_faults:{}` at the crash moment (a partition/restore cycle happened ~8s earlier) — hitting `unimplemented!()` is a genuine code defect regardless of faults.
- **Pointer for cfhal:** Fix `crates/amaru-protocols/src/connection.rs:182` — the Responder-side `StateResponder` branch is a `todo!()`/`unimplemented!()`. Separately, investigate the `amaru_consensus::stages::validate_block` "contains_point was true but rollback failed" inconsistency. Both are real Amaru bugs surfaced under partition/reconnect.
- **Run IDs:** `08e2f99d34bf718a1f5fcf41909d0fc2-56-17` (properties `container: amaru-relay-1, exit code: 1` cex=136; `amaru-relay-2, exit code: 1` cex=139; moment `input_hash=-409628945592474281 vtime=462.2209814118687`)

**🟨 Potential bug — `cluster fork depth < k` never holds (0 passes in every run)**

- **Explanation:** This `AlwaysOrUnreachable` safety assertion (k=20, PR #186) on the cardano-node cluster (p1/p2/p3/relay1/relay2) is **false on every evaluation — `example_count=0` in all four runs where it appears**, never once true. It fires on plain `ChainDB.AddBlockEvent.AddedToCurrentChain` (a linear tip extension, not a fork), with `active_faults:{}` at the sampled moment — the tell of a mis-implemented workload assertion (inverted condition, wrong depth computation, or k read as 0) rather than a true perpetual consensus violation. A real persistent divergence cannot be fully ruled out from logs alone.
- **Evidence:**
  ```
  "antithesis_assert":{"assert_type":"always","condition":false,"display_type":"AlwaysOrUnreachable",
  "id":"cluster fork depth < k","details":{"kind":"AddedToCurrentChain","ns":"ChainDB.AddBlockEvent.AddedToCurrentChain",
  "newSuffixSelectView":{"blockNo":631,"slotNo":3030,...},"host":"p2"}}
  ```
  Fails continuously from vtime ~1529 → ~1818 with no passing evaluations, including in the otherwise-good run `bae85ff6…`.
- **Pointer for cfhal:** Review the `cluster fork depth < k` assertion in the workload — confirm how fork depth is computed and where k=20 is sourced. Confirm/clear by checking for any real `SwitchedToAFork` with depth ≥ 20 (none found in the sampled log). *(Harness source `testnets/cardano_amaru` isn't in the local checkout, so the assertion code couldn't be inspected directly — this is the one gap preventing a firm Real-vs-workload call.)*
- **Run IDs:** `1084e5fb57c031312852b3c579ebdf04-56-17` (cex=1), `08e2f99d34bf718a1f5fcf41909d0fc2-56-17` (cex=62), `bae85ff61de2e8228a058888717bd7a2-56-17` (cex=3), `5271f5ea22ddde7a6f674084905aa335-56-17` (cex=2)

**🟨 Potential bug — `amaru-served consumer reached producer tip` unreachable (liveness) — resolved mid-window**

- **Explanation:** A `Sometimes` (liveness) property that must be reached at least once. It was **unreachable (0 examples)** in the three earliest runs — the amaru consumer never caught up to the producer tip — then **passing (example_count=20)** in the later run `bae85ff6…`, after PR #190 ("run bare-main amaru via node-bootstrap producer").
- **Evidence:** status `Failing`, `"Examples (none — property was unreachable)"`, `example_count=0` in the three early runs; `Passing` / `example_count=20` in `bae85ff6…`. (No per-history log exists for an unreachable property; evidence is status + the before/after config change.)
- **Pointer for cfhal:** Appears already fixed by #190. Confirm it stays green in subsequent runs; if it regresses, correlate with the Finding-1 relay crashes, which can stall consumer sync.
- **Run IDs:** `d5dc091e46d7cab81e8abc0ee1f02741-56-17`, `1fb0e7781ade9e3485200aba2347719e-56-17`, `882e350fd5c72c6482ea47d7471396cb-56-17`

**Cross-cutting root cause:** Amaru node instability under partition/reconnect (`connection.rs:182` unimplemented Responder + `validate_block` rollback inconsistency) is the single most impactful real defect — it causes the container-exit failures and is a plausible contributor to the early consumer-tip liveness misses. Fixing the Amaru connection/rollback handling addresses two symptoms at once.

</details>

<details>
<summary>🟢 <b>cardano-foundation/cardano-node-antithesis · cardano_node_master</b> — owner <b>cfhal</b> — Healthy: 26/26 runs fully clean</summary>

**What's happening:** **All 26 completed runs are 100% clean** — every property passed (65 per run), including all four Antithesis meta-properties (`No Antithesis errors`, `No Antithesis session errors`, `Containers joined the Antithesis network`, `The Antithesis Fault Injector was started`). No incomplete runs in-window. The SUT + workload are healthy under fault injection across the whole batch — nothing to fix.

**Pointer for cfhal:** Nothing to action here. Consider `antithesis-workload` to expand coverage/assertions since everything is green.

**All 26 clean runs:**
```
16cf8938e5d5b5e313ce0d2c1f50fd06-56-17  8b55b89fa0597b9d00b88a722ec29c5c-56-17
5146e5cc57e776f75f80621e8c916f93-56-17  1da32c23336255f6537d1822aa9837bd-56-17
f3caff340a257a9051ea53c82504e11a-56-17  8f3b60ff2c19c49877a2cdbd80ba6746-56-17
e51bc482c11cd6e34b6649d37063b45c-56-17  2bcde2ae790ed5b9c12b6ec65e9ac305-56-17
789e182bca76ed6acd9680aa31548f1d-56-17  09d8a3da7db36ede585827bb77be0a27-56-17
b6e03a82c31856471d65d5b41cc5c596-56-17  2d773cd8099908037e3e54cfb7f68dad-56-17
05cbc4b5177bbe0968a1ccbfaa433093-56-17  3ee58ea9f267bf6be8f620fe3f8d398f-56-17
ce9e28f0973ff49ff7fed5de33ea3312-56-17  e2daba6ddf16f4c0c270e29956931b85-56-17
735a61442b53b72ef29cd08866c5ccda-56-17  a00229edcdc7bc0a513960ad7ddad0ef-56-17
22570deea27c245b9afa644bc64de135-56-17  9be3fba1f1ba4e3cd54bb3855d8d2dac-56-17
16c3841c74e7d4f25077978534e1bd10-56-17  a89da8dd273b9f01ae16673289a04831-56-17
659da30a448d0aec56fdbad94d46e640-56-17  f521e3ff4110d40aaa093a84b17a8c11-56-17
14c470a46689c8b0b027bf8050b309f9-56-17  7d19b65552fd8b4ff6c3cd2316c413dd-56-17
```

</details>

---

## Antithesis issues (consolidated)

| Project · owner | Status |
|---|---|
| `blinklabs-io/dingo` · wolf31o2 | ✅ No issues |
| `cardano-foundation/cardano-node-antithesis` (`cardano_amaru`) · cfhal | ✅ No issues (meta-property `No Antithesis errors` passed in all 7) |
| `cardano-foundation/cardano-node-antithesis` (`cardano_node_master`) · cfhal | ✅ No issues (all meta-properties passed in all 26) |

Nothing on the Antithesis side this week.

---

## Footer

- **Not analyzed (in-progress):** none — no `in_progress` runs fell in the window.
- **Incomplete runs** (`dingo-praos` ×2) **were** triaged via the incomplete decision tree, not skipped.
- **Exclusion note:** runs created before `2026-07-20T00:00:00Z` or on/after `2026-07-27T00:00:00Z` are outside this window and were excluded — this notably drops a Jul-19 `cardano_node_master` incomplete run (`88d1d081498ab51f8b2c11bc921f21d6-56-17`) that was a soft Antithesis session-failure callout; it belongs to the prior period. `snouty runs list -n 2000` returned all runs; 35 fell in-window.
- **Next-step offers:** `antithesis-query-logs` on `08e2f99d…` to confirm the `connection.rs:182` panic always follows a partition/restore; `antithesis-workload` to fix/verify the `cardano_amaru` fork-depth assertion.
