# Antithesis platform report — 2026-W42

**Analyzed window:** 2026-10-12 → 2026-10-18 (UTC) · 63 runs · 10 projects · tenant `amaru-cardano`

Back to [Antithesis-Reports](Antithesis-Reports)

## Projects at a glance

| Project | Owner | Runs | Clean | Incomplete | State |
|---|---|---|---|---|---|
| `cardano-foundation/cardano-node-antithesis` · `testnets/cardano_amaru` | cfhal | 6 | 0 | 0 | 🔴 Node bug |
| `cardano-foundation/cardano-node-antithesis` · `testnets/cardano-node-head-fast` | cfhal | 3 | 0 | 0 | 🟠 Potential bugs |
| `cardano-foundation/cardano-node-antithesis` · `testnets/cardano_node_master` | cfhal | 19 | 13 | 0 | 🔴 Node bug · 🟦 Antithesis errors |
| `cardano-foundation/cardano-node-antithesis` · `testnets/cardano-node-releases-fast` | cfhal | 3 | 1 | 0 | 🟠 Potential bug |
| `cardano-foundation/cardano-node-antithesis` · `testnets/cardano-node-head` | cfhal | 2 | 1 | 0 | 🟠 Potential bug |
| `cardano-foundation/cardano-node-antithesis` · `testnets/cardano-node-releases` | cfhal | 1 | 1 | 0 | 🟢 Healthy |
| `cardano-foundation/cardano-node-antithesis` · `testnets/cardano_node_head` | cfhal | 6 | 6 | 0 | 🟢 Healthy |
| `input-output-hk/cardano-node-tests-antithesis` · `testnets/cardano_node_governance` | saratomaz | 5 | 4 | 0 | 🟠 Potential bug |
| `blinklabs-io/cardano-compose-stacks` · `antithesis/dingo-praos/testnets/dingo-praos` | wolf31o2 | 15 | 0 | 2 | 🔴 Fully blocked |
| `input-output-hk/ouroboros-leios` · `antithesis/testnets/leios-devnet` | wolf31o2 | 3 | 0 | 1 | 🔴 Setup issues · 🟠 Potential bugs |

🟥 Real / 🟨 Potential Bug / 🟦 Antithesis

## Per-project detail

<details>
<summary><b>cfhal</b> - project: <b>cardano_amaru</b> - repo: <b>cardano-foundation/cardano-node-antithesis</b> — 0/6 clean; amaru relays dying and lagging the producer tip</summary>

6 completed runs, all with failing properties; no incomplete runs.

**🟥 Real — `no fatal amaru consensus logs` failed in 2 runs; `amaru-relay-*` exited with code 1 in 3 runs.** `amaru-relay-2` logged a fatal `lifecycle.consensus_died` right after its consensus stages were cancelled; `amaru-relay-1` then died with exit code 1 in a separate run. A consensus task dying is a crash of the SUT rather than a transient safety dip.
```
amaru-relay-2: 2026-10-14T15:51:25.472367Z ERROR amaru::setup: lifecycle.consensus_died   (vtime 696.924, no fatal amaru consensus logs)
amaru-relay-2: amaru_pure_stage::tokio: stage task cancelled
container: amaru-relay-1, exit code: 1   (vtime 1608.345, "died" event, image ghcr.io/lambdasistemi/amaru-bootstrap-producer)
```
Pointer for cfhal: find why the Amaru consensus stage terminates (the line before `lifecycle.consensus_died` in the relay's stdout) and whether it is triggered by a fault (peer loss) that Amaru should survive. `96d9c42aaeb2c6163d44dd0d73cddc45-62-14`, `381bc716296fea89a8f834b3dc0abb2d-62-14`, `84894c33e560cf8494b0b78ac8fbaba9-62-14`

**🟨 Potential — `amaru relays follow the producer tip` failed in 5 runs (up to 60 counterexamples in one run); `cluster fork depth < k` failed in 2 runs.** The `always` assertion carries a `behind_since` timestamp, i.e. a relay stayed behind the producer; fork-depth crossed `k` in two runs. Related to the relay deaths above, so likely one root cause. It would be cleared if relays catch up within a bounded time after each fault window, and confirmed if `behind_since` never resets.
```
amaru relays follow the producer tip: condition=false, details.behind_since=2026-10-16T05:42:43.970952596Z   (vtime 1797.443)
cluster fork depth < k: always=false from tracer-sidecar   (vtime 5696.545)
```
Pointer for cfhal: check the relay-vs-producer lag at the failing vtimes and whether the relay is restarting/re-syncing; fix the relay death first and re-run. Follow-tip: `5e7013cb2c791f45fb0ab0d75fb078c2-62-14`, `c504643137062ba7f64b7c16090d0d7f-62-14`, `96d9c42aaeb2c6163d44dd0d73cddc45-62-14`, `8ce0c4c9230bd910e79067eb8378d152-62-14`, `381bc716296fea89a8f834b3dc0abb2d-62-14`; fork depth: `381bc716296fea89a8f834b3dc0abb2d-62-14`, `84894c33e560cf8494b0b78ac8fbaba9-62-14`

**🟦 Antithesis — The Antithesis Fault Injector was started failed in 1 run.** `8ce0c4c9230bd910e79067eb8378d152-62-14`

<details><summary>Suggested fix</summary>

- **`no fatal amaru consensus logs`** — the assertion is produced by `components/tracer-sidecar` (ingestion of Amaru fatal logs; see `specs/193-amaru-fatal-log-ingestion/spec.md`, `components/tracer-sidecar/test/Spec.hs`). The sidecar is working as designed; the fix belongs in the Amaru relay (`lifecycle.consensus_died` path). In the testnet, `testnets/cardano_amaru/docker-compose.yaml` / the entrypoint contract (`specs/196-amaru-entrypoint-contract/spec.md`) should treat a consensus death as fatal so that the container restarts rather than staying half-alive and lagging the tip.
- **`cluster fork depth < k`** — defined in `components/tracer-sidecar/src/Cardano/Antithesis/Sidecar.hs` and `components/tracer-sidecar/src/Cardano/Antithesis/ForkTree.hs`. Before changing the threshold, confirm the fork stems from the dead/rejoining relay; if so, no sidecar change is needed.

</details>

</details>

<details>
<summary><b>cfhal</b> - project: <b>cardano-node-head-fast</b> - repo: <b>cardano-foundation/cardano-node-antithesis</b> — 0/3 clean; fork-depth assertion failing</summary>

3 completed runs with failing properties; no incomplete runs.

**🟨 Potential — `cluster fork depth < k` failed in 3 runs (up to 8 counterexamples).** The sidecar's `always` assertion went false in every run; in `df67d3d34bdfef8bf106d0ca0fbfd96c-62-14` it fired at vtime 142.4, very early, right as node `p1` was (re)started and `relay3` was adding blocks to the chain. It would be cleared if the fork depth drops back below `k` once the restarted node syncs, and confirmed if it persists with no faults active.
```
cluster fork depth < k: always=false (tracer-sidecar sdk.jsonl)   vtime 142.410
p1 init/start (cardano-node-head)                                  vtime 143.240
tracer-sidecar: relay3 added d90e41e3c599b9775063157dfd7e1da53abdc9701bb63c679131748ecb614f78@380 to current chain
```
Pointer for cfhal: check whether the early divergence is a startup artefact (nodes starting from different tips) rather than a consensus fork. `df67d3d34bdfef8bf106d0ca0fbfd96c-62-14`, `66151b7912a1b2a1dc8894be940fb9d4-62-14`, `4114a3644e094b0e2f54813b7da1ae41-62-14`

**🟨 Potential — `tx-generator/parallel_driver_transact.sh` exited non-zero in 1 run.** Returned 1 after 70.6 s at vtime 5842.3, while the log-tailer was reporting `NotEnoughBigLedgerPeers` / `NotEnoughLedgerPeers` warnings (peer counts 4 vs. targets 7 and 6).
```
parallel_driver_transact.sh command_return_code=1 command_runtime=70.63   (vtime 5842.324)
Net.Peers.Ledger.NotEnoughBigLedgerPeers numOfBigLedgerPeers=4 target=7   (host p3)
```
Pointer for cfhal: confirm whether the driver should tolerate a transient submission failure (retry) when the peer set is degraded by faults. `4114a3644e094b0e2f54813b7da1ae41-62-14`

</details>

<details>
<summary><b>cfhal</b> - project: <b>cardano_node_master</b> - repo: <b>cardano-foundation/cardano-node-antithesis</b> — 13/19 clean; node crash + potential bugs + Antithesis errors</summary>

6 completed runs with failing properties; no incomplete runs.

**🟥 Real — `cardano-node` terminated with signal 11 (SIGSEGV) ("No unexpected crashes").** `p3` was killed by a segfault with no preceding fault on it in the log excerpt, at vtime 1225.56.
```
{ "executable": "cardano-node", "signal": 11, "pid": 43067 }   (vtime 1225.5605)
```
Pointer for cfhal: a segfault in cardano-node is a runtime/FFI-level crash, not an assertion; pull the node core/last trace lines and attach to the upstream cardano-node tracker. `de761584ad655e918b338dfc652dfcaf-62-14`

**🟨 Potential — `systemd-journald` "No unexpected crashes" failed in 3 runs.** journald aborted with signal 6 (pid 389); it is not clear whether this is the SUT or the base image.
```
{ "executable": "systemd-journald", "signal": 6, "pid": 389 }   (vtime 1451.631)
```
Pointer for cfhal: check whether journald is in a container you ship; if so, look at its abort reason. It would be cleared if it only occurs inside fault windows and the cluster keeps progressing. `8887dd887319bc26084574588779c187-62-14`, `c4b63ba5acf932ebbfe9c2e873b69b02-62-14`, `e0e035bf2823ab31bffa5a70624a4d27-62-14`

**🟨 Potential — node container exited non-zero ("No unexpected container exits") in 4 runs.** `p3` died (exit 1, vtime 2408.7) in `adf70eeff47b130c286bfcd77f1d58aa-62-14` as the fault injector issued a `stop` on `p1` (`p1` itself died with exit code 0 right before it). Whether exit 1 is the node's normal stop path is not established.
```
p1 container_exit_code=0 event=died ; fault: {"affected_nodes":["p1"],"name":"stop","type":"node"}   (vtime 2409.66)
container: p3, exit code: 1                                                                          (vtime 2408.74)
```
Pointer for cfhal: confirm whether exit 1 on a stop/kill fault is expected for the node image in use; if a graceful stop should exit 0, this is a shutdown bug. `adf70eeff47b130c286bfcd77f1d58aa-62-14`, `de761584ad655e918b338dfc652dfcaf-62-14`, `e0e035bf2823ab31bffa5a70624a4d27-62-14`, `e14af8b1c5d75f41166dfe6fbb69ed8b-62-14`

**🟨 Potential — asteria drivers returned non-zero ("Commands finish with zero exit code").** `asteria-game/parallel_driver_asteria_player.sh` (2 runs) and `asteria-game/parallel_driver_heartbeat.sh` (1 run) exited non-zero, in the same runs that also had container exits.
Pointer for cfhal: likely a consequence of the node exits above (the drivers lose their node); fix those first and re-check. `e14af8b1c5d75f41166dfe6fbb69ed8b-62-14`, `e0e035bf2823ab31bffa5a70624a4d27-62-14`

**🟦 Antithesis — No Antithesis errors failed in 2 runs.** `8887dd887319bc26084574588779c187-62-14`, `e0e035bf2823ab31bffa5a70624a4d27-62-14`

</details>

<details>
<summary><b>cfhal</b> - project: <b>cardano-node-releases-fast</b> - repo: <b>cardano-foundation/cardano-node-antithesis</b> — 1/3 clean; fork-depth assertion failing</summary>

2 completed runs with failing properties; no incomplete runs.

**🟨 Potential — `cluster fork depth < k` failed in 2 runs (3 counterexamples in one).** The sidecar's `always` assertion went false at vtime 5493.6 in `8eba5bc555e8409a63d0b60e90c3b4b1-62-14`; no later recovery data was inspected. It would be cleared if the fork depth returns under `k` after the fault window, and confirmed if it recurs with no faults active.
```
cluster fork depth < k: always=false, source tracer-sidecar sdk.jsonl   (vtime 5493.641)
```
Pointer for cfhal: compare against the fault timeline around vtime 5493. `8eba5bc555e8409a63d0b60e90c3b4b1-62-14`, `8088903d359f063a4b9ef82e6d8cd223-62-14`

</details>

<details>
<summary><b>cfhal</b> - project: <b>cardano-node-head</b> - repo: <b>cardano-foundation/cardano-node-antithesis</b> — 1/2 clean; journald abort</summary>

1 completed run with a failing property; no incomplete runs.

**🟨 Potential — `systemd-journald` "No unexpected crashes" failed in 1 run.** Same shape as in `cardano_node_master`: journald terminated with a signal at vtime 8035.7; base-image vs. SUT is unconfirmed.
```
processes_terminated_with_signal: systemd-journald   (vtime 8035.686)
```
Pointer for cfhal: see the journald note in `cardano_node_master`. `7cb7e94803e1a60a16478e9730a06650-62-14`

</details>

<details>
<summary><b>cfhal</b> - project: <b>cardano-node-releases</b> - repo: <b>cardano-foundation/cardano-node-antithesis</b> — 1/1 clean; healthy</summary>

All runs clean.

</details>

<details>
<summary><b>cfhal</b> - project: <b>cardano_node_head</b> - repo: <b>cardano-foundation/cardano-node-antithesis</b> — 6/6 clean; healthy</summary>

All runs clean.

</details>

<details>
<summary><b>saratomaz</b> - project: <b>cardano_node_governance</b> - repo: <b>input-output-hk/cardano-node-tests-antithesis</b> — 4/5 clean; one liveness property not reached</summary>

1 completed run with a failing property; no incomplete runs.

**🟨 Potential — `treasury_withdrawal_majority_reached` ("Sometimes") never reached its target in 1 run (40 counterexamples).** The `sometimes` property from `gov-cli` was evaluated 40 times, false each time. The other 4 runs are clean, so this is probably a run-specific path (faults or the voting timeline) rather than a harness error. It would be cleared if the majority is reached in a longer run, and confirmed if the voting action fails to submit.
```
event_group: treasury_withdrawal_majority_reached   source: gov-cli.example   (vtime 3033.290)
```
Pointer for saratomaz: check the `gov-cli` log around vtime 3033 for the vote/proposal submission result. `496c17ac3cc5a51c879b0c455be764ab-62-14`

</details>

<details>
<summary><b>wolf31o2</b> - project: <b>dingo-praos</b> - repo: <b>blinklabs-io/cardano-compose-stacks</b> — 0/15 clean; fully blocked, txpump cannot resolve `p1.example`</summary>

13 completed runs with failing properties, 2 incomplete (`CLIENT_SETUP`).

**🟥 Real — `antithesis-p1-1` exits with code 1 ("No unexpected container exits") in 11 runs; the txpump cannot resolve `p1.example` in any of them.** The `antithesis-txpump-1` container logs `failed to connect to primary node, trying fallback` on every batch, with a DNS "no such host" for `p1.example:3002`, and falls back to `p2.example:3002`, where each batch reports `submitted: 0`. The same DNS error is the log tail of both incomplete runs' setup-failure moments. This is a harness/SUT config problem (hostname vs. container name, or `p1` never starting), shared by all runs.
```
{"level":"ERROR","msg":"failed to connect to primary node, trying fallback","primary":"p1.example:3002","err":"dial tcp p1.example:3002: dial tcp: lookup p1.example on 10.89.0.1:53: no such host"}
{"level":"INFO","msg":"batch","attempted":19,"submitted":0,"node":"p2.example:3002"}
container: antithesis-p1-1, exit code: 1   (vtime 538.24, run 85833f5dc11fcaf7b2c34405dde979fc-62-14)
```
Pointer for wolf31o2: check why `p1` exits 1 on startup (its container logs) and whether the compose service name/hostname for the pump's primary matches `p1.example`; make the pump's fallback node actually accept submissions (`submitted: 0`). `85833f5dc11fcaf7b2c34405dde979fc-62-14`, `6a25bd1893d12cb5ef8981d6d1e682ed-62-14`, `6098e872447fda1168e8adbeb1074096-62-14`, `c05801f733b2fdcafc5861314e79010e-62-14`, `da8b75b78570f102533542912f20c28a-62-14`, `80f5870e8ce69247ced2143520a318d6-62-14`, `5bf1fa3edaad6c5f0f52837f55e36ed6-62-14`, `b624825ec87465a69c247ddd0db75b5c-62-14`, `0593848c456ca98148cc3210595b22c2-62-14`, `27eac90be06e131fcd789b20ad998df2-62-14`, `ce46ef49c31cfdf8c3d01617dec74a39-62-14`

**🟥 Real — setup phase failed ("Container setup failure") in 2 runs.** The failure moments land in the same txpump DNS error loop at vtime ~41; the session never reached a state with a healthy `p1`.
```
failed to connect to primary node, trying fallback  primary=p1.example:3002  err=lookup p1.example ... no such host   (vtime 40.99 / 40.94)
```
Pointer for wolf31o2: same root cause as above; fixing `p1` startup/hostname resolves both. `a09c10210d0ff8f0627ceaf2da9af586-62-14`, `45a8e4553640438bece4522931ee95d1-62-14`

</details>

<details>
<summary><b>wolf31o2</b> - project: <b>leios-devnet</b> - repo: <b>input-output-hk/ouroboros-leios</b> — 0/3 clean; setup failure + divergence and Leios liveness properties failing</summary>

2 completed runs with failing properties, 1 incomplete (`CLIENT_SETUP`).

**🟥 Real — setup failed ("Container setup failure") in 1 run: `pool3` exited with code 1.** `docker-compose up -d` failed because pool dependencies did not start.
```
Container pool1 Error dependency pool1 failed to start
dependency failed to start: container pool3 exited (1)
Error: executing .../docker-compose -f /opt/config/docker-compose.yaml up -d: exit status 1   (vtime 12.43)
```
Pointer for wolf31o2: get `pool3`'s own stderr from the container (not in the setup output) to see why the node exits at startup. `6334d5440007b721205f501bfdcefdaa-62-14`

**🟨 Potential — `Chain tip divergence is less than k=10 slots` and `All received blocks were created by a known node` (Always) failed in 2 runs.** Early in the run (vtime 129.7) the analysis container saw tips diverge by 33 slots (`pool2` at slot 112, `pool1`/`pool3` at slot 79) and one orphan block (`8b7a6e02d849e70a9ba85ef0ddb7d80706cfbc7dafd8830ab506e23b29dec501`, the same hash as `pool2`'s tip). Likely the same root cause: `pool2`'s blocks are not reaching the other pools, which also explains the p95 block-diffusion latency of ~100 s against a 5 s limit and `No pool produces more than 60% of blocks` failing. It would be cleared if the divergence disappears after startup and confirmed if tips stay apart.
```
Chain tip divergence is less than k=10 slots: max_divergence=33, k=10; pool1 slot 79, pool2 slot 112, pool3 slot 79   (vtime 129.745)
All received blocks were created by a known node: orphan_count=1
Praos block diffusion p95 latency (100001.4ms) < 5000.0ms
```
Pointer for wolf31o2: check peer connectivity between the pools at startup (topology / network config) before looking at the thresholds. `6a9d292c4d1836475cdf46d798fff94f-62-14`, `aabbda6b59c14cc3a70cc2bffc62c936-62-14`

**🟨 Potential — `Leios endorser blocks (EBs) were created` and `Leios votes were created` ("Sometimes") never reached in 2 runs.** Both were still false at the end (vtime 48.8 is the first evaluation). Either Leios was never active in the devnet or the pools' lack of connectivity (above) prevented EB/vote production; it would be cleared if EBs appear once the pools are connected.
Pointer for wolf31o2: confirm the devnet is configured with Leios enabled for the image `antithesis-cardano-node-devnet:latest`. `6a9d292c4d1836475cdf46d798fff94f-62-14`, `aabbda6b59c14cc3a70cc2bffc62c936-62-14`

**🟨 Potential — `pool1` / `pool2` / `pool3` exited with code 1 after a fault `stop` ("No unexpected container exits") in 2 runs.** `pool1` died with exit code 1 at vtime 940.49, 0.28 s after the fault injector issued a `stop` on it.
```
fault: {"affected_nodes":["pool1"],"name":"stop","type":"node"}   (vtime 940.210)
pool1 container_exit_code=1 event=died                           (vtime 940.490)
```
Pointer for wolf31o2: confirm whether exit 1 is the expected stop path for this image; a graceful stop should exit 0. `6a9d292c4d1836475cdf46d798fff94f-62-14`, `aabbda6b59c14cc3a70cc2bffc62c936-62-14`

</details>
