# Antithesis platform report — 2026-W36

**Analyzed window:** 2026-08-31 → 2026-09-06 (UTC) · **32 runs** across **4 projects** (all 32 triaged: 29 completed + 3 incomplete; 0 cancelled, 0 in-progress) · tenant `pragma` · antithesis `v59-13` and `v60-7` (two cohorts)

Cadence and publish path: [Antithesis-Reports](Antithesis-Reports).

Project-first triage separating **real client/SUT bugs**, **potential bugs**, and **genuine Antithesis-platform faults**. All run IDs are printed in full; no authenticated report URLs (open reports from the tenant UI by run ID).

---

## Projects at a glance

| Project · directory | Owner | Runs | Clean | Incomplete | State |
|---|---|---:|---:|---:|---|
| `input-output-hk/ouroboros-leios` · `leios-devnet` | wolf31o2 | 3 | 0 | 3 | 🔴 Fully blocked (dingo networkMagic 164 collision — **unfixed since W33, 4th week**) |
| `cyber-castellum/dwarf` · `cardano_amaru_kes_security` | j-gainsec | 1 | 0 | 0 | 🔴 Node bug (amaru relay crash ×42) + fault-exclusion misconfig |
| `input-output-hk/cardano-node-tests-antithesis` · `cardano_node_governance` | saratomaz | 5 | 1 | 0 | 🟠 Setup issues (fault-free readiness timeout) + 🟨 fork-depth to confirm |
| `cardano-foundation/cardano-node-antithesis` · `cardano_node_master` | cfhal | 23 | 0 | 0 | 🟢 Healthy functionally — 18/23 fail *only* the CI-freshness check; no consensus failures |

**Legend:** 🟥 **Real** (client/SUT bug or misconfig) · 🟨 **Potential bug** (unconfirmed / transient-under-fault) · 🟦 **Antithesis** (platform fault)

**The dingo networkMagic collision enters its 4th week.** The `networkMagic 164` preview/musashi identity conflict that has blocked `leios-devnet` since W33 killed **all 3** of its runs this week (8 runs burned since W33 across two projects). The devnet config never changed — the floating `dingo:main-antithesis` tag pulled in the upstream change that reserved magic 164 for the CIP-164/Leios "Musashi Dojo" testnet. A suggested code fix, verified against the dingo source (recommended: a one-line `CARDANO_NETWORK` env addition per compose file; image-pin and magic-renumber as alternatives, with exact files/lines), is included in the leios section below.

**Biggest new finding:** the amaru relays in `cardano_amaru_kes_security` **crash and exit 1** when a transient accept failure cascades into an `EADDRINUSE` re-listen and the whole consensus stage graph terminates — 42 crash instances in a single run. Separately, that run's **container-fault exclusion lists were silently ignored** (bare service names vs full container names), so block producers were stopped/killed contrary to the test design — which invalidates the run's fork-depth signal.

**Cross-project pattern:** an unhandled Rust `BrokenPipe (os error 32)` crash in workload drivers appeared in **both** `cardano_node_master` (tx-generator, asteria-game) and `cardano_node_governance` (four gov scripts). Different repos, same missing error handling around a dropped node socket during faults.

**No cardano-node consensus failure was confirmed anywhere this week.** Both `cluster fork depth < k` signals trace to harness artifacts pending confirmation: sidecar fork accounting across node restarts (governance) and the broken fault exclusions (dwarf).

**Antithesis platform faults:** the `No Antithesis errors` meta-property failed in 4 runs across 2 projects (consolidated table at the bottom).

---

## Per-project detail (worst first)

<details>
<summary>🔴 <b>input-output-hk/ouroboros-leios · leios-devnet</b> — owner <b>wolf31o2</b> — Fully blocked: dingo networkMagic 164 collision, 4th consecutive week (0/3 clean, 3 incomplete) — <b>suggested code fix inside</b></summary>

**What's happening:** All three runs built cleanly (`[STATUS] {"ready": true}`) and then died ~15 s (vtime) into environment startup: `dingo1` (`ghcr.io/blinklabs-io/dingo:main-antithesis`) exits code 1 on its own config validation — the identical networkMagic 164 preview/musashi conflict reported in W33, W34 and W35. Decision-tree branch **B1** in every run (real failure moments: `3879348207633903815`/vtime `15.83879650523886`, `8827268724240370798`/`15.9535989635624`, `2410990412947307910`/`15.612597363302484` — each exactly the `dingo1` died event). No faults involved, no failing properties — the workload phase was never reached. Nothing Antithesis-side.

**🟥 Real (client/SUT) — `dingo1` aborts at startup: networkMagic 164 claimed by both `preview` and the `musashi` prototype** *(carry-over from W33/W34/W35, unfixed — 4th consecutive week)*

- **Explanation:** The leios proto-devnet identifies its network with `networkMagic 164` (genesis + `CARDANO_NETWORK_MAGIC=164` passed to dingo). The floating `dingo:main-antithesis` image now registers a built-in "Musashi" prototype network that also claims magic 164, and dingo deliberately hard-fails on the ambiguity because Musashi disables consensus and ledger validation. With `dingo1` dead ~200 ms after `serve`, compose setup never completes and every run ends `incomplete` with zero test signal.
- **Evidence** (run `f813f8653bf349af2b948fa270927f4b-60-7`, vtime 15.516; byte-identical apart from timestamps in the other two runs):
  ```
  [entrypoint] Starting dingo serve --logging-level warn
  2026/09/04 07:04:26 ERROR invalid configuration: network identity conflict: network "preview"
  with networkMagic 164 identifies both the "preview" network and the Musashi prototype network
  (name "musashi", magic 164); the Musashi prototype disables consensus and ledger validation
  and must not be reachable from a standard network configuration

  {"vt":15.83879650523886,"event":"died","container_exit_code":1,"image":"ghcr.io/blinklabs-io/dingo:main-antithesis"}
  ```
- **Pointer for `wolf31o2`:** `dingo:main-antithesis` now reserves networkMagic 164 for the Musashi prototype network, and its *default* network name ("preview") + the harness's magic 164 form the rejected half-match — the minimal fix is one env line per compose file (`CARDANO_NETWORK: leios-devnet`), with image-pin and magic-renumber alternatives; see the collapsed Suggested fix below.
- **Runs:** `f813f8653bf349af2b948fa270927f4b-60-7`, `e884116d5dea31e76c86144e46abdd23-60-7`, `1bc59ab58a023d523da7eadd325c3f5e-60-7`

<details>
<summary><b>Suggested fix</b> (code paths in <code>input-output-hk/ouroboros-leios</code>; root cause verified against dingo source)</summary>

**Verified upstream:** dingo `main` ships a built-in `musashi` network profile with `networkMagic: 164` (`config/cardano/musashi/shelley-genesis.json`) — the CIP-164 / Ouroboros-Leios prototype testnet ("Musashi Dojo", live since late June 2026). Startup validation (`MusashiNetworkIdentityConflict` in `internal/config/validate.go`) rejects any *half-match* of that identity — magic 164 combined with a different **registered** network name — because the Musashi identity switches on consensus/ledger trust bypasses. The `"preview"` in the error is **dingo's own default network name** (`Network: "preview"` in `internal/config/config.go`); the harness never sets a name, only `CARDANO_NETWORK_MAGIC=164`, so dingo's default + the harness magic form the fatal half-match. Two configurations are explicitly *not* conflicts: a **custom (unregistered) name with magic 164** — dingo's documented "private prototype deployment (e.g. a Musashi mirror)" — and an unregistered magic. That yields three workable fixes:

**Option A — recommended: set an explicit custom network name** (one env line per compose file, no genesis churn, no image rebuild, keeps magic 164):

`antithesis/testnets/leios-devnet/docker-compose.yaml` (dingo env block, above line 212) and `antithesis/docker-compose.devnet.yaml` (above line 213):

```diff
       CARDANO_NODE_SOCKET_PATH: /data/dingo.socket
+      # dingo's default network name is "preview"; preview + magic 164 now
+      # half-matches the built-in Musashi prototype identity and is rejected
+      # at startup. A custom name + magic 164 is dingo's documented "private
+      # Musashi mirror" configuration; consensus/ledger bypasses stay off.
+      CARDANO_NETWORK: leios-devnet
       CARDANO_NETWORK_MAGIC: '164'
       DINGO_RUN_MODE: leios
```

Verified from dingo source: the name only needs to match `^[a-zA-Z0-9][a-zA-Z0-9_-]*$` (`ValidateNetworkName`); an unknown name never triggers an embedded-profile lookup because the harness's `CARDANO_CONFIG=/data/config.yaml` + copied genesis take precedence (`config/cardano/loadhelper.go` falls back to embedded profiles only when the config file is absent); with a custom name the Musashi trust bypasses remain disabled (`MusashiPrototypeNetwork` requires the unambiguous identity), which is exactly what fault-injection testing wants; and the `CARDANO_NETWORK` env var uses the same `CARDANO_`-prefix envconfig mapping that already delivers `CARDANO_NETWORK_MAGIC` (the `Network` field carries no override tag). Not run-tested here — worth one validation run before relying on it.

**Option B — quick unblock: pin the dingo image** (one line, restores runs immediately, but stays on a stale dingo):

`antithesis/testnets/leios-devnet/docker-compose.yaml` line 29:

```diff
 x-dingo-image: &dingo-image
-  image: ghcr.io/blinklabs-io/dingo:main-antithesis
+  # Pinned: main-antithesis registered the Musashi prototype net at magic 164,
+  # which collides with the leios devnet's networkMagic 164 (dingo exits 1 at boot).
+  image: ghcr.io/blinklabs-io/dingo@sha256:<last-known-good-digest>
   command: ["serve", "--logging-level", "warn"]
```

Take the digest from GHCR — a pre-Musashi `main-antithesis` build; the image digest from the last green leios-devnet run (pre-W33, before ~2026-08-10) is the safe choice. Downside: the devnet stays permanently on a dingo predating the Musashi registration.

**Option C — heavyweight: move the devnet off magic 164** (e.g. 264 — unregistered in dingo, so it cannot collide; verified fix-correct but the most churn). Every definition of magic 164 in the repo:

| File | Line | Current |
|---|---|---|
| `demo/proto-devnet/config/genesis/shelley-genesis.json` | 4 | `"networkMagic": 164,` |
| `demo/proto-devnet/config/genesis/byron-genesis.json` | 5 | `"protocolMagic": 164` |
| `antithesis/testnets/leios-devnet/docker-compose.yaml` | 212 | `CARDANO_NETWORK_MAGIC: '164'` |
| `antithesis/docker-compose.devnet.yaml` | 213 | `CARDANO_NETWORK_MAGIC: '164'` |
| `antithesis/scripts/run-tx-firehose.sh` | 11 | `NETWORK_MAGIC="${CARDANO_NODE_NETWORK_MAGIC:-164}"` |
| `antithesis/scripts/run-tx-firehose-loop.sh` | 15 | `NETWORK_MAGIC="${CARDANO_NODE_NETWORK_MAGIC:-164}"` |
| `demo/proto-devnet/build.nix` | 34 | `CARDANO_NODE_NETWORK_ID = 164;` *(local demo only)* |
| `demo/proto-devnet/process-compose.yaml` | 52, 83, 99, 109, 119 | `--testnet-magic 164` / `CARDANO_NODE_NETWORK_ID=164` *(local demo only)* |

Representative diff (the pieces that break the Antithesis runs, plus genesis):

```diff
--- a/demo/proto-devnet/config/genesis/shelley-genesis.json
+++ b/demo/proto-devnet/config/genesis/shelley-genesis.json
@@
   "networkId": "Testnet",
-  "networkMagic": 164,
+  "networkMagic": 264,
--- a/antithesis/testnets/leios-devnet/docker-compose.yaml
+++ b/antithesis/testnets/leios-devnet/docker-compose.yaml
@@
       CARDANO_CONFIG: /data/config.yaml
       CARDANO_TOPOLOGY: /data/topology.json
       CARDANO_NODE_SOCKET_PATH: /data/dingo.socket
-      CARDANO_NETWORK_MAGIC: '164'
+      CARDANO_NETWORK_MAGIC: '264'
       DINGO_RUN_MODE: leios
```

plus the same 164→264 substitution in `byron-genesis.json:5`, both tx-firehose scripts, `antithesis/docker-compose.devnet.yaml:213`, and the demo-only `build.nix` / `process-compose.yaml` lines. **Option C must land atomically with a rebuild of the `antithesis-cardano-node-devnet` image** — the genesis files and firehose scripts are baked into it via `antithesis/Dockerfile.cardano-node-devnet` (genesis COPY at line 42, script COPYs at lines 53–57). It also gives up the CIP-164 magic.

**Rationale:** the collision is confirmed verbatim in all three run logs, and the upstream side is confirmed in dingo's source (Musashi profile at magic 164 + the half-match validation). Option A is the smallest change that satisfies dingo's own documented rule for private Musashi-mirror deployments — it keeps the CIP-164 magic, needs no rebuild, and keeps validation-relevant behavior unchanged. Option B is the fastest unblock if a same-day run matters; Option C is correct but the most churn. All three are verified against source, none has been run-tested in this environment.

</details>

</details>

<details>
<summary>🔴 <b>cyber-castellum/dwarf · cardano_amaru_kes_security</b> — owner <b>j-gainsec</b> — Node bug: amaru relays crash under network faults (×42); fault-exclusion lists silently ignored (0/1 clean)</summary>

**What's happening:** The single run (commit `59b2a0ece5f70710b6a15e288a6d7ee2cf53def8`) completed with 6 failing properties. Two real bugs stand out: the amaru relays crash outright when a transient accept error cascades into a failed re-listen, and the run's container-fault exclusion lists were not honored (name mismatch), so block producers were stopped/killed contrary to the test design — which in turn makes the run's fork-depth failure unattributable. The KES security property itself held: no adversarial block was ever adopted.

**🟥 Real (SUT: amaru) — relay crashes: consensus stage graph terminates after listener failure (`amaru-relay-1` ×41, `amaru-relay-2` ×1)**

- **Explanation:** Under network faults on the amaru relays (intended fault targets), the accept stage dies on a transient "not connected" error, the manager's re-listen immediately hits `EADDRINUSE` on its own port, and the whole consensus stage graph terminates — the process exits 1. A node should ride out a transient accept error, not die.
- **Evidence** (relay-1, moment `-8002588033606915450`, vtime `1407.2696178972255`; identical sequence on relay-2 at moment `1922169411234550271`, vtime `1641.0607579317875`):
  ```
  ERROR amaru::protocols: connection.accept_failed reason="error" error="not connected"
   WARN amaru_pure_stage::tokio: stage `accept-11` terminated
  ERROR amaru::protocols: manager.message.process manager.listen.failed listen_addr="0.0.0.0:3000"
        error="ListenError: Address already in use (os error 98)" message_type="Listen"
   WARN amaru_pure_stage::tokio: stage `manager-1` terminated
  ERROR amaru::setup: lifecycle.consensus_died
  ERROR amaru::cli: error description="consensus stage graph terminated unexpectedly"
  ```
- **Pointer for `j-gainsec`:** File an amaru bug — retry the accept stage on transient failure, and make the listener re-bind not race its own dying socket (`EADDRINUSE` against itself); 42 crash instances across this run's histories.
- **Run:** `8417206dcfc6e6c97dc31e0c11a96bcb-60-7`

**🟥 Real (workload) — `kes_observer.py` crashes on `cardano-cli query tip` timeout while the victim node is fault-paused (3 properties, one fix)**

- **Explanation:** `/workload/kes_observer.py` `query_tip()` (line 98) runs `cardano-cli query tip` with an 8 s timeout against the victim node's socket and does not catch `subprocess.TimeoutExpired` — so whenever the victim node is paused by a fault (e.g. a 9.88 s pause at vtime 938.34), the observer scripts exit non-zero. This one gap produces 299 counterexamples across `anytime_kes_non_adoption.py` (90), `eventually_kes_recovery.py` (5), and `parallel_driver_observe_kes.py` (204). The KES evaluation itself reported `"safe": true` immediately before and after each crash — pure script robustness, not a security failure.
- **Evidence** (moment `3246753734279208498`, vtime `947.6408416759223`; identical tracebacks at `6075136330385167256`/`1140.6772842688952` and `-6729060233677145459`/`936.1095010682475`):
  ```
  File "/workload/kes_observer.py", line 98, in query_tip
    result = subprocess.run(
  subprocess.TimeoutExpired: Command '['cardano-cli', 'query', 'tip', '--socket-path',
    '/kes-cardano/node.socket', '--testnet-magic', '42']' timed out after 8 seconds

  {"f":"pause","t":"node","n":["dwarf-kes-cardano-victim"],"v":938.335,"dur":9.88}
  ```
- **Pointer for `j-gainsec`:** Wrap `query_tip` in try/except `TimeoutExpired` with a retry (or the script's existing "unclassifiable" exit-0 path) — clears 299 counterexamples across 3 properties.
- **Run:** `8417206dcfc6e6c97dc31e0c11a96bcb-60-7`

**🟥 Real (setup/config) — container-fault exclusion lists not honored: bare service names don't match full container names**

- **Explanation:** The run sets `custom.container_faults_stop_exclusion` / `_kill_` / `_pause_` to bare names (`p1,p2,p3,relay1,relay2,sidecar,tracer-sidecar,kes-workload,log-tailer,…`), but node faults target full container names (`dwarf-control-p1`, `dwarf-kes-workload`, …), so the exclusions never match and the "protected" block producers were stopped, killed and paused anyway. Network-fault exclusions (matched by hostname, e.g. `p1.example`) *were* honored. This misconfig is the likely enabler of the fork-depth failure below.
- **Evidence** (fork-depth history, input_hash `-141687050557621470`):
  ```
  {"v":1103.076,"f":"stop","t":"node","n":["dwarf-control-p1"],"dur":11.26}
  {"v":1110.920,"f":"stop","t":"node","n":["dwarf-control-p2"],"dur":11.85}
  {"v":1127.461,"f":"stop","t":"node","n":["dwarf-control-p2"],"dur":10.17}
  {"v":1157.694,"f":"stop","t":"node","n":["dwarf-control-relay1"],"dur":14.79}
  (also pause on dwarf-control-p1/p2/p3/relay1/relay2/tracer-sidecar/log-tailer/sidecar/kes-workload,
   kill dwarf-control-p2 at v=944.07)
  ```
- **Pointer for `j-gainsec`:** Update the `custom.container_faults_*_exclusion` values to the actual container names (`dwarf-control-p1`, `dwarf-control-relay2`, `dwarf-kes-workload`, …); until then block producers are being killed contrary to the test design.
- **Run:** `8417206dcfc6e6c97dc31e0c11a96bcb-60-7`

**🟨 Potential bug — `cluster fork depth < k`: permanent chain split (p3 + relay2 vs the rest), never reconverged — blocked on the exclusion fix**

- **Explanation:** p3 and relay2 permanently diverged from the majority at ~vtime 1122 (last shared block `291dc02b…@2215`) and never reconverged — at the failing moment the minority tip was height 671 vs majority 868, a ~197-block divergence versus `k=20`, unrecoverable by Praos chain selection. The divergence window coincides with two 9.7 s `partition ALL` faults plus back-to-back stops of p1, p2 (twice) and relay1 — exactly the faults the exclusion lists were supposed to prevent. With k=20 (~63 s of block production), any split sustained past ~1 minute becomes permanent — so this is plausibly fault-induced via the broken exclusions rather than a consensus bug.
- **Evidence** (moment `-141687050557621470`, vtime `2747.32072229567`):
  ```
  antithesis_assert: {"assert_type":"always","condition":false,"id":"cluster fork depth < k",
   "details":{"host":"p1","ns":"ChainDB.AddBlockEvent.AddedToCurrentChain",
    "data":{"kind":"AddedToCurrentChain","newSuffixSelectView":{"blockNo":868,"slotNo":5464},
    "newtip":"2047411fb9f8e36ec7193dbe289ef9688f80fafd4e2cfd03bd3c94834f731106@5464"}}}
  -- minority fork at the same moment:
  2746.826  relay2 added 0263a0d675ba8ad6604a1854a3e08bdcbd89b5fa0accb1792277e277bc63d316@5463 (height 671)
  2746.829  p3     added 0263a0d675ba8ad6604a1854a3e08bdcbd89b5fa0accb1792277e277bc63d316@5463
  ```
- **Pointer for `j-gainsec`:** Fix the exclusion names first, then re-run and re-check this property. If a ≥k fork still occurs with only the intended fault surface (KES proxies/victims/amaru relays), escalate as a real consensus/topology bug; also consider whether k=20 is intentionally small for this scenario.
- **Run:** `8417206dcfc6e6c97dc31e0c11a96bcb-60-7`

</details>

<details>
<summary>🟠 <b>input-output-hk/cardano-node-tests-antithesis · cardano_node_governance</b> — owner <b>saratomaz</b> — Setup issues: fault-free readiness timeout cascades into 4 properties; fork-depth check still needs confirmation (1/5 clean)</summary>

**What's happening:** One run was fully clean (`d051de949135fa0071f6a1fc020a7a96-60-7`). Two runs on the 59-13 series had `first_setup.py` time out its 300 s readiness budget **with zero faults active** while block production was demonstrably healthy — one root cause that cascades into four failing properties. The `cluster fork depth < k` check fired in all four failing runs but every examined counterexample coincides with a node restart/clog and peers converging on *identical* block hashes — pointing at sidecar fork accounting, not a real fork. Each run tests a distinct commit (d051=`5c9bb9f7`, f68d=`d11c93a0`, d1b5=`e9eb3f09`, 1a89=`4b7147be`, ecac=`6b0ee5d7`).

**🟥 Real (client/SUT — setup) — `governance/first_setup.py` readiness timeout with ZERO faults active (`setup_node_not_ready`), cascading into `chain_progress_relay_unreachable`, `govstate_unavailable`, `eventually_cold_start`**

- **Explanation:** `first_setup.py` started at vtime 26.2, ran its full ~300 s readiness budget, printed nothing, and exited 1 — while the fault injector was paused the whole time (`active_faults: {}`; the composer unpauses faults only *after* the command finishes) and all 4 nodes were adding identical blocks up to slot 1522. The readiness gate the script polls (gov state / socket / era) never came true even though the chain was fine. The three cascade properties all fire at vtime ≈ 324–403, immediately after the timeout — one fix clears all four (the huge counterexample counts are multiverse branches inheriting the same not-ready prefix).
- **Evidence** (run `d1b5b56f3d0a93e28a980069f26699ad-59-13`, moment `7310338123610251317`, vtime `327.53404903784394`; same signature in `1a896c3faf85e08da81d25916859825c-59-13` at moment `-3047033548117057446`, vtime `324.88180032814853`):
  ```
  {"vtime":327.534,"container":"gov-cli.example","antithesis_assert":{"assert_type":"always",
    "condition":false,"id":"setup_node_not_ready"}}
  {"vtime":327.534,"task_status":"finished","command":"governance/first_setup.py",
    "command_return_code":"1","command_runtime":"301.507","active_faults":{}}
  {"vtime":327.534,"antithesis_test_composer":"unpaused fault injector"}
  -- chain healthy right up to the timeout:
  {"vtime":321.469,"tracer-sidecar":"relay1 added 7fe3c5a7...@1522 to current chain"}
  ```
- **Pointer for `saratomaz`:** The readiness poll times out fault-free while block production is healthy — log what the script is actually waiting on (gov state / era / socket), check whether the target is wrong-or-too-strict, and consider raising the 300 s budget for Antithesis-speed startup. Optionally gate the downstream assertions on setup success so one root cause stops multiplying into four failing properties.
- **Runs:** `d1b5b56f3d0a93e28a980069f26699ad-59-13`, `1a896c3faf85e08da81d25916859825c-59-13`

**🟨 Potential bug — unhandled Rust `BrokenPipe` crashes four gov scripts in one run**

- **Explanation:** `finally_governance_summary.py`, `anytime_govstate_invariant.py`, `eventually_votes_recorded.py` and `parallel_driver_vote_treasury_withdrawal.py` all failed rc=1 at vtime 2674–2845 with the identical one-line stderr — a Rust `io::Error` debug print, meaning a Rust tool invoked by the gov-cli scripts died writing to a closed pipe/socket. Node pause/restart faults were in flight moments earlier, and these histories descend from the failed-setup prefix above. Same signature as the tx-generator/asteria finding in `cardano_node_master` — likely the same missing error handling. Cleared if it never reproduces in a run where setup succeeds; confirmed real if it reproduces fault-free.
- **Evidence** (run `d1b5b56f3d0a93e28a980069f26699ad-59-13`, one instance per script):
  ```
  {"vtime":2674.165,"source":{"container":"gov-cli.example","name":"governance/finally_governance_summary.py",
   "stream":"error"},"output_text":"Error: Os { code: 32, kind: BrokenPipe, message: \"Broken pipe\" }"}
  (same one-liner at vt 2698 parallel_driver_vote_treasury_withdrawal.py, vt 2740 anytime_govstate_invariant.py,
   vt 2844.99 eventually_votes_recorded.py)
  ```
- **Pointer for `saratomaz`:** Identify which Rust binary the gov-cli scripts pipe through and capture/retry on `BrokenPipe` when the node socket drops during a restart — coordinate with `cfhal`, who has the identical failure mode in the CF workload drivers.
- **Run:** `d1b5b56f3d0a93e28a980069f26699ad-59-13`

**🟨 Potential bug — `cluster fork depth < k` fired in 4 of 5 runs; every examined violation is restart/clog-correlated with peers on identical hashes**

- **Explanation:** The assertion is emitted by the tracer-sidecar on `ChainDB.AddedToCurrentChain` events. In run f68d, relay1 raced slots 38029→38506 in ~8 s under an active `network_clog`, and p2/p3 then adopted the **exact same block hashes** 0.6 s later — same chain, just lagging. In run d1b5 the violation fired on p2 immediately after the sidecar started tailing p2's **new log file** (node restart) under a `node_pause` fault. Pattern suggests the sidecar counts restart/re-sync chain jumps or peer lag as "fork depth ≥ k"; no divergent-chain evidence was found in any examined window. A true ≥k fork would be a critical consensus bug — but that is not what these histories show.
- **Evidence** (run `f68deae98089e7b831fddd585b45c1c2-60-7`, moment `-6647932182257918449`, vtime `7736.212102983845`):
  ```
  {"antithesis_assert":{"assert_type":"always","condition":false,"id":"cluster fork depth < k",
   "details":{"ns":"ChainDB.AddBlockEvent.AddedToCurrentChain","host":"relay1",
    "data":{"newtip":"107b690ee538b39b8968271830843a64c87e7b7ba66e40fbfa3d6d61298281a4@38506"}}},
   "active_faults":{"network_clog":{"vtime":7733.53}}}
  -- 0.6s later, peers adopt the SAME block:
  {"vt":7736.84,"tracer-sidecar":"p2 added 107b690e...@38506 to current chain"}
  {"vt":7736.94,"tracer-sidecar":"p3 added 107b690e...@38506 to current chain"}
  ```
  (run `d1b5b56f3d0a93e28a980069f26699ad-59-13`, moment `-7871221024467773610`: sidecar starts tailing p2's new node log at vt 2625.36 after a restart, violation fires at vt 2634.79 under `node_pause`.)
- **Pointer for `saratomaz`:** Review the tracer-sidecar's fork-depth computation across node restarts/re-syncs (new log file, bulk `AddedToCurrentChain`), and verify whether any two nodes ever held *conflicting* blocks at the same height before treating this as a consensus bug — every observed violation had a clog/restart in flight. (Same sidecar logic as the W35 callout.)
- **Runs:** `f68deae98089e7b831fddd585b45c1c2-60-7`, `d1b5b56f3d0a93e28a980069f26699ad-59-13`, `1a896c3faf85e08da81d25916859825c-59-13`, `ecac05b2a0348d550557c87cd0e92f68-59-13`

**🟦 Antithesis — `No Antithesis errors` failed in 3 runs.** `d1b5b56f3d0a93e28a980069f26699ad-59-13`, `1a896c3faf85e08da81d25916859825c-59-13`, `ecac05b2a0348d550557c87cd0e92f68-59-13`

</details>

<details>
<summary>🟢 <b>cardano-foundation/cardano-node-antithesis · cardano_node_master</b> — owner <b>cfhal</b> — Healthy functionally: no consensus failures in 23 runs; image-freshness fails everywhere, plus three minor robustness findings (0/23 strictly clean, 18/23 fail only freshness)</summary>

**What's happening:** No consensus, chain-consistency or sync property failed in any of the 23 runs. Every run fails the `Recent software version provided` freshness meta-check — and digest comparison across both cohorts confirms it's genuine: the exact same pinned image set was re-tested all week. Beyond that: a cosmetic-but-real cardano-node exit-code bug when a kill/stop fault lands during startup (2 runs), one transient DB-lock exit after a restart race (1 run), and the cross-project `BrokenPipe` workload-driver bug (2 runs).

**🟥 Real (client CI/build hygiene, not a node defect) — `Recent software version provided` failed in all 23 runs** *(carry-over, worsened: 5 runs in W35 → 23/23 now)*

- **Explanation:** The check fails when no container was created within 72 h of the run. The newest container (`cardano-moog-config`) is 9–12 days old; the `cardano-node` images are pinned upstream `ghcr.io/intersectmbo/cardano-node` digests 439–1074 days old; the workload containers carry epoch-normalized (1970, "20702 days") reproducible-build timestamps. Digest comparison across 4 sampled runs spanning both cohorts (-59-13 and -60-7) shows an **identical image set in every run** — so this is genuinely the same software re-tested all week, not just a timestamp artifact. Telemetry meta-property: no moment/logs exist; the counterexample values below are the complete evidence.
- **Evidence** (verbatim counterexamples):
  ```
  {"container":"cardano-moog-config","container_age":{"absolute_time_interval":"12d 11h 50m 30s"},"days_old":12}
  {"container":"cardano-node","container_age":{"absolute_time_interval":"442d 12h 27m 22s"},"days_old":442}
  {"container":"cardano-node","container_age":{"absolute_time_interval":"1074d 6h 25m 50s"},"days_old":1074}
  {"container":"tx-generator","container_age":{"absolute_time_interval":"20702d 19h 17m 32s"},"days_old":20702}
  ```
- **Pointer for `cfhal`:** If `cardano_node_master` is meant to test nightly master, wire CI to build and push fresh cardano-node images before each scheduled run (and set real creation timestamps on the Nix/reproducible builds); if pinned upstream releases are intentional, this property will fail permanently and can be deprioritized.
- **Runs:** all 23 — `a7a29d39652244005b1b44e6b9f1b3ea-60-7`, `2fe484e35a41a7bb1b5c5fd67ba3d8e5-60-7`, `3d0e7fa5142a27ce34bec9b4e98c3ce1-60-7`, `d4c54ee7cd43d3d0fc9dca97a3c6a694-60-7`, `c2b8f0a46aa3ef610efec7c8d05b4f45-60-7`, `f3c03e9125cce1b94941da2328e4ce3b-60-7`, `ec74da3c5c55b248b14d0ce86f115d28-60-7`, `519cd0864db764879d95a888c32c54c6-60-7`, `cb10385d1426c570b8240ecd44a83420-60-7`, `10b58fd92dae83bff99a81b1f2c204c9-60-7`, `e900fb8ffc9c0aed88b599f0b0eb495a-60-7`, `4b38c274e790251629c624876fec1f67-60-7`, `2d66643dff9c810f262f7c2902364843-60-7`, `ed22c8b53e1260188d65ea71a26abf82-60-7`, `22d6fcdab5d2bc1c997f82a2748af700-60-7`, `f2d9a452922e0b2b67ba438de4bc56c4-60-7`, `9164fbd9c18a48e58812b30d59d42889-60-7`, `fe07c472b182cc33bb8bac86d24a89ce-59-13`, `f2a4b21ae1690e60d6d7c322e6f2600c-59-13`, `b80ecbdeb8772b62826d5f487f6eca83-59-13`, `67d05a54d4fc9846ec393773e2624863-59-13`, `71ec81e6cb284b74f5ea18e500d6f05e-59-13`, `17a70e21f5302d43d2f03874a32e35f6-59-13`

**🟥 Real (minor cardano-node bug) — node exits 1 via `OtherParseException ExitSuccess` when a stop/kill fault lands during startup**

- **Explanation:** When the fault injector delivers a stop/kill immediately after a container restart, while cardano-node is still parsing config, the termination request (an `ExitSuccess` exception) is wrapped by the parser's exception handler into `OtherParseException` — converting a clean shutdown into exit code 1 and tripping the unexpected-container-exit property. Same deterministic signature in both runs; cosmetic but real.
- **Evidence** (run `ed22c8b53e1260188d65ea71a26abf82-60-7`, moment `-3308637916768046296`, vtime `3787.0552549795248`; identical in `d4c54ee7cd43d3d0fc9dca97a3c6a694-60-7` at moment `683084822690728733`, vtime `3276.80456004967`):
  ```
  3772.26  fault_injector  {"fault":{"affected_nodes":["p4"],"name":"kill","type":"node"}}
  3785.99  p4 info   Running cardano node ...
  3786.77  p4 error  OtherParseException ExitSuccess
  3786.77  p4 error  cardano-node: Generic parse exception:
  3786.77  p4 error  ExitSuccess
  3786.99  fault_injector  {"fault":{"affected_nodes":["p4"],"name":"stop","type":"node"}}
  ```
- **Pointer for `cfhal`:** File/confirm an upstream cardano-node issue — SIGTERM during startup/config-parse should exit 0, not 1 via `OtherParseException ExitSuccess`; alternatively allowlist exit 1 for stop-during-startup if intentional.
- **Runs:** `ed22c8b53e1260188d65ea71a26abf82-60-7`, `d4c54ee7cd43d3d0fc9dca97a3c6a694-60-7`

**🟥 Real (workload bug, cross-cutting) — unhandled `BrokenPipe` aborts the Rust workload drivers under network faults (2 properties, one root cause)**

- **Explanation:** `tx-generator/parallel_driver_refill.sh` and `asteria-game/anytime_asteria_admin_singleton.sh` die with the identical unhandled Rust `BrokenPipe (os error 32)` while heavy clog/partition faults are active — the driver's pipe to the node breaks and the binary aborts nonzero instead of retrying. Rare (1 counterexample vs 67,353 passes and 1 vs 75,782 respectively), but the missing error handling is real and produces false "command failed" findings. Same failure mode as the governance gov-cli scripts this week.
- **Evidence** (run `4b38c274e790251629c624876fec1f67-60-7`, moment `-4774234140965940036`, vtime `155.26606812654063`; and run `67d05a54d4fc9846ec393773e2624863-59-13`, moment `3730713010847813474`, vtime `393.3040055057499`):
  ```
  150.52  fault_injector  partition ["ALL"]
  152.66  tx-generator/parallel_driver_refill.sh error  Error: Os { code: 32, kind: BrokenPipe, message: "Broken pipe" }

  380.69  fault_injector  clog ["p3.example","p4.example"]
  383.36  asteria-game/anytime_asteria_admin_singleton.sh error  Error: Os { code: 32, kind: BrokenPipe, message: "Broken pipe" }
  ```
- **Pointer for `cfhal`:** Harden the Rust workload drivers (moog/asteria/tx-generator CLIs) to catch/retry `BrokenPipe` or ignore SIGPIPE so network faults don't register as command failures.
- **Runs:** `4b38c274e790251629c624876fec1f67-60-7`, `67d05a54d4fc9846ec393773e2624863-59-13`

**🟨 Potential bug — `p3` exits 1 with `DbLocked "/state/lock"` after a restart races the previous instance's lock**

- **Explanation:** After stop/kill faults (stop at vtime 304.2), p3 restarted at 319.5 and the new cardano-node process found the ChainDB lock still held by the previous instance, exiting 1. One counterexample in 1 of 23 runs, transient-under-faults; the lock protection itself is working as designed — it's the entrypoint exiting hard instead of retrying that surfaces it as an unexpected exit. The log slice ends at the event, so recovery wasn't directly confirmed.
- **Evidence** (moment `6436465376445955675`, vtime `769.3847031637561`):
  ```
  304.21  fault_injector  stop ["p3"]
  319.49  p3 info   Running cardano node ... (restart)
  711.96  p3 error  DbLocked "/state/lock"
  711.96  p3 error  cardano-node: The db is used by another process. File "/state/lock" is locked
  ```
- **Pointer for `cfhal`:** Add a lock-wait/retry loop in the container entrypoint before `cardano-node run` (or allowlist this exit path); confirm p3 recovered later in the run via the restart policy.
- **Run:** `17a70e21f5302d43d2f03874a32e35f6-59-13`

**🟦 Antithesis — `No Antithesis errors` failed in 1 run.** `ed22c8b53e1260188d65ea71a26abf82-60-7`

</details>

---

## Antithesis issues (consolidated)

| Project · owner | Issue |
|---|---|
| `input-output-hk/cardano-node-tests-antithesis` · saratomaz | ⚠️ `No Antithesis errors` ×3 · `d1b5b56f3d0a93e28a980069f26699ad-59-13`, `1a896c3faf85e08da81d25916859825c-59-13`, `ecac05b2a0348d550557c87cd0e92f68-59-13` |
| `cardano-foundation/cardano-node-antithesis` · cfhal | ⚠️ `No Antithesis errors` ×1 · `ed22c8b53e1260188d65ea71a26abf82-60-7` |
