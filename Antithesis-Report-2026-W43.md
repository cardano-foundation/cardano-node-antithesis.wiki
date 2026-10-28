# Antithesis platform report — 2026-W43

**Analyzed window:** 2026-10-19 → 2026-10-25 (UTC) · 59 runs · 12 projects · tenant `amaru-cardano`

← [Antithesis-Reports](Antithesis-Reports)

## Projects at a glance

| State | Project (directory) | Owner | Runs | Clean | Incomplete |
|---|---|---|---|---|---|
| 🔴 Node bug | `testnets/cardano_amaru` | cfhal | 7 | 0 | 0 |
| 🔴 Node bug | `testnets/cardano-node-releases-fast` | cfhal | 7 | 1 | 1 |
| 🟦 Antithesis failure | `testnets/cardano-node-head-fast` | cfhal | 7 | 2 | 1 |
| 🟦 Antithesis failure | `testnets/cardano-node-releases` | cfhal | 6 | 4 | 0 |
| 🟢 Healthy | `testnets/cardano-node-head` | cfhal | 7 | 7 | 0 |
| 🔴 Fully blocked | `antithesis/cardano_amaru_patched_measurements_validation` | j-gainsec | 1 | 0 | 1 |
| 🟠 Node bug | `antithesis/cardano_amaru_measurements_validation` | j-gainsec | 1 | 0 | 0 |
| 🟠 Node bug | `antithesis/cardano_amaru_miniprotocol_selected_validation` | j-gainsec | 1 | 0 | 0 |
| 🟠 Potential bugs | `antithesis/cardano_amaru_preload_fixed_validation` | j-gainsec | 1 | 0 | 0 |
| 🟠 Potential bugs | `testnets/cardano_node_governance` | saratomaz | 4 | 1 | 0 |
| 🔴 Node bug | `antithesis/dingo-praos/testnets/dingo-praos` | wolf31o2 | 13 | 2 | 0 |
| 🔴 Node bug | `antithesis/testnets/leios-devnet` | wolf31o2 | 4 | 0 | 0 |

🟥 Real / 🟨 Potential Bug / 🟦 Antithesis

## Per-project detail

<details>
<summary><b>cfhal</b> - project: <b>cardano_amaru</b> - repo: <b>cardano-foundation/cardano-node-antithesis</b> — 🔴 Node bug</summary>

All 7 runs fail the amaru relay-tracking property; no run is clean.

**🟥 Real — `amaru relays follow the producer tip` fails in 7/7 runs, persistently (46–116 counterexamples per run).** An Amaru relay stays far behind the producer chain for longer than the 300 s window.

```
amaru relays follow the producer tip: condition=false
{"host":"amaru-relay-2","k":20,"producer_tip_length":796,"relay_tip_length":655,"window_seconds":300,"behind_since":"2026-10-25T06:01:08.919443797Z","observed_at":"2026-10-25T06:06:09.001229871Z"}
(run f6493982cc43f8fa5650f6f0955a8de7-62-14, vtime 1966.4409398080315)
```

Pointer for cfhal: the relay is ~141 blocks behind (k=20), so this is not a transient fault dip. Check whether `amaru-relay-*` is stalled on chain-sync, and whether the lag exists with no faults active.
Runs: `f6493982cc43f8fa5650f6f0955a8de7-62-14`, `6fddaf0f30262caba6186d318db49102-62-14`, `55834441ae2eb4e6bce8d7640caa8b21-62-14`, `a25d91d4480de25b5c1f7194db554391-62-14`, `6d494a6caa945c50cb520fe725105dda-62-14`, `be567e2318ed28f92ef831260cbe471c-62-14`, `bf554496295d7cc51177cd0489b0bcfb-62-14`

**🟨 Potential — `cluster fork depth < k` failed in 3 runs.** The cluster-wide fork depth reached k. To confirm or clear: check whether the chain reconverged after the fault window; if it never reconverged, this is a real consensus bug.
Runs: `6d494a6caa945c50cb520fe725105dda-62-14`, `be567e2318ed28f92ef831260cbe471c-62-14`, `bf554496295d7cc51177cd0489b0bcfb-62-14`

**🟨 Potential — `systemd-journald` terminated by a signal in 1 run.** Signal inside the container OS, not the SUT. Confirm whether it follows memory pressure or log volume.
Run: `bf554496295d7cc51177cd0489b0bcfb-62-14`

<details><summary>Suggested fix</summary>

- `amaru relays follow the producer tip` is defined in `components/tracer-sidecar/src/Cardano/Antithesis/Sidecar.hs` (per-relay length vs producer tip, `k=20`, 300 s window). The property itself looks correct. The cause is in the Amaru relay's sync behaviour, so the fix belongs in the Amaru image and its entrypoint (`testnets/cardano_amaru/docker-compose.yaml`), not the sidecar.
- `cluster fork depth < k` is also in `Sidecar.hs` (`forkTreeProbe`). It fires once depth ≥ k, so look for the divergence trigger rather than changing the probe.

</details>
</details>

<details>
<summary><b>cfhal</b> - project: <b>cardano-node-releases-fast</b> - repo: <b>cardano-foundation/cardano-node-antithesis</b> — 🔴 Node bug</summary>

Three runs show cardano-node segfaulting spontaneously, and two show fork depth reaching k.

**🟥 Real — cardano-node crashed with SIGSEGV (signal 11, container exit code 139) in 3 runs.**

```
{ "executable": "cardano-node", "signal": 11, "pid": 92201 }
container: relay2, exit code: 139   (run cdecfa50e5fa4484533dc9118b7db392-62-14, vtime 3043.9094272688963)
```

Also seen: `p4` exit 139 (run `298378ec…`, 1 counterexample) and `relay3` exit 139 (run `5a17ddf9…`, 2 counterexamples). Run `cdecfa50…` has 21 counterexamples.
Pointer for cfhal: the crash is in the `ghcr.io/intersectmbo/cardano-node` image, and the crash reproduces across runs, so it is worth reporting upstream with the vtimes.
Runs: `cdecfa50e5fa4484533dc9118b7db392-62-14`, `298378ec2329743c1f9e6e01184ef24f-62-14`, `5a17ddf9fc11ee6fe7aa81d349a6df15-62-14`

**🟨 Potential — `cluster fork depth < k` failed in 2 runs** (5 and 6 counterexamples). Confirm whether the chain reconverged after the faults cleared.
Runs: `47678d3d736e48501ff01f521d8a41bf-62-14`, `2861889895a91fcba34c1e8903eade36-62-14`

**🟨 Potential — `container: relay2, exit code: 1` in 1 run** (vtime 5964.740448158234, 1 counterexample, log not inspected beyond the prefetch). Confirm whether a fault was injected right before the exit.
Run: `2861889895a91fcba34c1e8903eade36-62-14`

**🟦 Antithesis — session-phase failure (no root cause retrievable) in 1 run.** `fa9d6319be5dc70fc316270163dcb668-62-14`
</details>

<details>
<summary><b>cfhal</b> - project: <b>cardano-node-head-fast</b> - repo: <b>cardano-foundation/cardano-node-antithesis</b> — 🟦 Antithesis failure</summary>

**🟥 Real — cardano-node crashed with exit code 139 on `relay1` in 1 run** (vtime 5014.956839753548).
Pointer for cfhal: the image is `ghcr.io/cardano-foundation/cardano-node-antithesis/cardano-node-head`; a single occurrence so far.
Run: `240c4c6b9faf8cc8fe7b83cc614c064d-62-14`

**🟨 Potential — `cluster fork depth < k` failed in 2 runs** (6 counterexamples each). Confirm reconvergence after the faults.
Runs: `cb6c4f13a4b0f3a80882dabe89da6f9e-62-14`, `d324c37206b8cb4f8a2608434744e2fe-62-14`

**🟨 Potential — `systemd-journald` aborted (signal 6) in 1 run** (vtime 10298.291229530238), late in the run and not in SUT code.
Run: `5fd80abb9341c60efbb263b34cbf3e39-62-14`

**🟦 Antithesis — No Antithesis errors failed in 2 runs.** `240c4c6b9faf8cc8fe7b83cc614c064d-62-14`, `5fd80abb9341c60efbb263b34cbf3e39-62-14`
**🟦 Antithesis — session-phase failure in 1 run.** `aed2fa6756746767e6f4561dbe5d9b00-62-14`
</details>

<details>
<summary><b>cfhal</b> - project: <b>cardano-node-releases</b> - repo: <b>cardano-foundation/cardano-node-antithesis</b> — 🟦 Antithesis failure</summary>

4 of 6 runs are clean.

**🟨 Potential — `tx-generator/parallel_driver_refill.sh` exited non-zero in 1 run.**

```
command=tx-generator/parallel_driver_refill.sh command_return_code=1 command_runtime=22.509161710739136 (vtime 3679.401153672952)
```

Pointer for cfhal: the script is designed to always exit 0 with a 5 s request timeout, yet it ran for 22.5 s and returned 1. The composer's per-step deadline or the daemon socket during a fault window is the likely cause.
Run: `1e7d228ea1fc97728882e2fe0df86882-62-14`

**🟦 Antithesis — No Antithesis errors failed in 2 runs.** `1e7d228ea1fc97728882e2fe0df86882-62-14`, `9a6fb9af605efc7c681b319f9aef0b21-62-14`

<details><summary>Suggested fix</summary>

- `components/tx-generator/composer/tx-generator/parallel_driver_refill.sh`: the 5 s hard timeout is documented in the script, but the run took 22.5 s. Check that the `nc` call is actually wrapped by `timeout`, and that every error branch still ends in `exit 0`, so a wedged daemon socket cannot surface as the built-in "Commands finish with zero exit code" failure.

</details>
</details>

<details>
<summary><b>cfhal</b> - project: <b>cardano-node-head</b> - repo: <b>cardano-foundation/cardano-node-antithesis</b> — 🟢 Healthy</summary>

All 7 runs completed clean.
</details>

<details>
<summary><b>j-gainsec</b> - project: <b>cardano_amaru_patched_measurements_validation</b> - repo: <b>cyber-castellum/dwarf</b> — 🔴 Fully blocked</summary>

The only run failed in the setup phase.

**🟥 Real — container setup failure at vtime 12.84743578825146.** The moment log shows the `p1`/`p2`/`p3` cardano-node containers receiving their environment and `cardano-node run …` commands; no crash line or exit event appears at that moment.

```
failure_reason: Container setup failure
failure_moment: input_hash=6381241317465155901 vtime=12.84743578825146
last log lines: p3/p1/p2: "cardano-node run --config /configs/configs/config.json --topology /configs/configs/topology.json ..."
```

Pointer for j-gainsec: the setup never signalled "setup complete". Check the node startup and the setup script for a container that never became ready, since the log does not show which one.
Run: `0632a6b8d86f380d9aac22f9a6fa94ab-62-14`
</details>

<details>
<summary><b>j-gainsec</b> - project: <b>cardano_amaru_measurements_validation</b> - repo: <b>cyber-castellum/dwarf</b> — 🟠 Potential bugs</summary>

**🟨 Potential — `mixed_sm_illegal_sessions_contained` failed (1047 counterexamples).** The property is "Missed Always". The failing assertion reports `phase: parallel-driver` with `post_setup_counts` amaru=152, cardano=467 and `complete_coverage: true`. To confirm or clear it, inspect the full assertion details for which illegal session was not contained.
**🟨 Potential — `cluster fork depth < k` failed (15 counterexamples).** Confirm reconvergence.
**🟨 Potential — `Customer output volume` flagged:** 13717 MB over 47.5 test hours (289 MB/h). Reduce log volume if this is unintended.
Run: `c8135268b5b6028aedbaf341f9e2fda8-62-14`
</details>

<details>
<summary><b>j-gainsec</b> - project: <b>cardano_amaru_miniprotocol_selected_validation</b> - repo: <b>cyber-castellum/dwarf</b> — 🟠 Node bug</summary>

**🟥 Real — `amaru-relay-1` exited with code 1 (vtime 1002.5402905223891).** The container `ghcr.io/lambdasistemi/amaru-bootstrap-producer` died while `amaru-relay-2` was still logging normally, and no fault event appears in that moment's log.

```
{"name":"amaru-relay-1","container_exit_code":1,"event":"died","image":"ghcr.io/lambdasistemi/amaru-bootstrap-producer@sha256:aabaf9e1fc1f58045329e14c1127c5424ba4794855d39bce05e3b426b7025c36"}
```

Pointer for j-gainsec: look at `amaru-relay-1` stderr just before vtime 1002.54 for the exit cause.
**🟨 Potential — `mixed_sm_illegal_sessions_contained`** (2869 counterexamples), **`cluster fork depth < k`** (4), **`systemd-journald`** signal (3), **`Customer output volume`** flagged.
Run: `788998d60b09b96953e830e9f9ae2c7b-62-14`

**🟦 Antithesis — No Antithesis errors failed in 1 run.** `788998d60b09b96953e830e9f9ae2c7b-62-14`
</details>

<details>
<summary><b>j-gainsec</b> - project: <b>cardano_amaru_preload_fixed_validation</b> - repo: <b>cyber-castellum/dwarf</b> — 🟠 Potential bugs</summary>

**🟨 Potential — `mixed_sm_illegal_sessions_contained`** (115 counterexamples), **`cluster fork depth < k`** (6) and **`Customer output volume`** flagged. Confirm which illegal sessions were not contained, and whether the fork recovered.
Run: `c87f33e3e3f22071c8a3ff663483c04b-62-14`
</details>

<details>
<summary><b>saratomaz</b> - project: <b>cardano_node_governance</b> - repo: <b>input-output-hk/cardano-node-tests-antithesis</b> — 🟠 Potential bugs</summary>

1 of 4 runs is clean. The other 3 never reached target governance outcomes in `Sometimes` properties.

**🟨 Potential — governance `Sometimes` properties never satisfied.** Each counterexample records the assertion evaluated false:

```
action_majority_reached: sometimes=false details={"majority":7,"total":2}   (run 75deea4a…, vtime 3028.140637686709)
treasury_withdrawal_resolved_without_payout: details={"delta":3211140,"expected":3211140,"immutable_slot":46391}   (vtime 10012.758461194811)
treasury_withdrawal_enacted_correctly: sometimes=false, details=null   (run 362a1894…, 635 counterexamples)
```

Pointer for saratomaz: `action_majority_reached` saw 2 votes against a majority of 7, so the voting workload did not produce enough votes. The treasury properties may be a downstream consequence. To clear them, confirm the proposal reaches enactment in some run.
Runs: `75deea4ad46c49291f91ee2239b591de-62-14` (action_majority_reached, treasury_withdrawal_resolved_without_payout), `38ee9e84135fba99cffdb51717fd9051-62-14` (pparam_update_majority_reached, treasury_withdrawal_enacted_correctly, treasury_withdrawal_ratified), `362a18949e18e5e5d7f822fa0d1c0278-62-14` (treasury_withdrawal_enacted_correctly)

<details><summary>Suggested fix</summary>

- `components/gov-cli/composer/governance-python/parallel_driver_vote.py`: votes are too few to reach the majority (2 of 7). Check the voter count and distribution, and the driver's weight or retry on failure.
- `components/gov-cli/composer/governance-python/anytime_treasury_withdrawal_enactment.py` and `eventually_treasury_withdrawal.py`: these emit `treasury_withdrawal_*`. Make sure the withdrawal action is submitted only after the vote majority is reachable, so `ratified`/`enacted_correctly` can fire.

</details>
</details>

<details>
<summary><b>wolf31o2</b> - project: <b>dingo-praos</b> - repo: <b>blinklabs-io/cardano-compose-stacks</b> — 🔴 Node bug</summary>

2 of 13 runs are clean. The dingo `p1` container exits with code 1 in 11 runs.

**🟥 Real — `container: antithesis-p1-1, exit code: 1` in 11 runs.** In run `13c0558821e37f3d42b53ee26bbdee16-62-14` the container started and died within the same vtime tick at 88.13 s, before any fault in that moment hit `p1`.

```
{"name":"antithesis-p1-1","container_exit_code":1,"event":"died","image":"ghcr.io/blinklabs-io/dingo@sha256:a701f3a46069a8b03b5cf09f2b69a333c04e92a6d9e3eea370db65c76e8de4f4"}  (vtime 88.13317586970516)
```

Pointer for wolf31o2: dingo `p1` dies at start-up. Check its startup logs and its config.
Runs: `13c0558821e37f3d42b53ee26bbdee16-62-14`, `19e2ea1cfb6cb2ed885519ee8136a811-62-14`, `38c3cdb439a23b82a0b5aa2687a6b2f1-62-14`, `4e88583980d71c7dbf7c16ed8b0659e0-62-14`, `6e076ef8ce3e7a36992862f0e396e13e-62-14`, `a61a79738656314115c7e8601a10b345-62-14`, `a7b5fb3dece9b20d5f7f4a011fd78687-62-14`, `cbe01cb1dac5f16349953bc689cdb49f-62-14`, `ec7a1429e2a778ebc8c00090db3160f5-62-14`, `838f4d63b32e38494591f540b3f90a00-62-14`, `985a0cf7709f0d0c255f34e875b5e641-62-14`

**🟥 Real — `dingo-praos/eventually_converged.sh` never started or finished in 9 runs** (`All commands were started at least once` and `… run to completion at least once`).

```
[{"command_name":"dingo-praos/eventually_converged.sh","error":"Test command with non-zero weight was not started/finished"}]
```

Pointer for wolf31o2: the convergence check is not running, so convergence is currently untested. Probably the same cause as the `p1` exit.
Runs: the 9 runs also listed under `cluster fork depth < k` below.

**🟨 Potential — `cluster fork depth < k` ("Missed Always") in 9 runs** (11–13 counterexamples across the 9 runs). Confirm reconvergence once `p1` is healthy.
Runs: `13c0558821e37f3d42b53ee26bbdee16-62-14`, `19e2ea1cfb6cb2ed885519ee8136a811-62-14`, `38c3cdb439a23b82a0b5aa2687a6b2f1-62-14`, `4e88583980d71c7dbf7c16ed8b0659e0-62-14`, `6e076ef8ce3e7a36992862f0e396e13e-62-14`, `a61a79738656314115c7e8601a10b345-62-14`, `a7b5fb3dece9b20d5f7f4a011fd78687-62-14`, `cbe01cb1dac5f16349953bc689cdb49f-62-14`, `ec7a1429e2a778ebc8c00090db3160f5-62-14`

**🟨 Potential — `systemd-journald` terminated by a signal in 6 runs.** Not SUT code; confirm only if it recurs.

**🟦 Antithesis — No Antithesis errors failed in 9 runs.** `13c0558821e37f3d42b53ee26bbdee16-62-14`, `19e2ea1cfb6cb2ed885519ee8136a811-62-14`, `38c3cdb439a23b82a0b5aa2687a6b2f1-62-14`, `4e88583980d71c7dbf7c16ed8b0659e0-62-14`, `6e076ef8ce3e7a36992862f0e396e13e-62-14`, `a61a79738656314115c7e8601a10b345-62-14`, `a7b5fb3dece9b20d5f7f4a011fd78687-62-14`, `cbe01cb1dac5f16349953bc689cdb49f-62-14`, `ec7a1429e2a778ebc8c00090db3160f5-62-14`
</details>

<details>
<summary><b>wolf31o2</b> - project: <b>leios-devnet</b> - repo: <b>input-output-hk/ouroboros-leios</b> — 🔴 Node bug</summary>

No run is clean. Every run shows pool containers exiting, high block-diffusion latency, and Leios endorser blocks/votes never created.

**🟥 Real — Leios features not exercised: `Leios endorser blocks (EBs) were created` and `Leios votes were created` never reached in 4/4 runs** (`ebs_created: 0`, vtime ~49 s in run `772e361641ad970ef13e14b9f791a5b6-62-14`). The Leios code path is not producing EBs or votes at all.
Pointer for wolf31o2: check that Leios is enabled in the devnet config and that EB/vote production is wired in the node image.
**🟨 Potential — `container: pool1/pool2/pool3, exit code: 1` in 4/4 runs.** Exits coincide with injected stop/pause faults (e.g. `pool1` died at vtime 379.49 s, right after a `stop` fault on `pool1` at 379.25 s). Confirm whether the node should exit 0 on SIGTERM, or whether it crashes on its own.

```
{"name":"pool1","container_exit_code":1,"event":"died","image":"ghcr.io/input-output-hk/ouroboros-leios/antithesis-cardano-node-devnet:latest"}  (run 772e361641ad970ef13e14b9f791a5b6-62-14, vtime 379.49045654572546)
```

**🟨 Potential — `Praos block diffusion p95 latency < 5000.0ms` failed in 4/4 runs.** Observed p95 values of 10 s–110 s. Confirm whether the latency persists after faults clear.
**🟨 Potential — `No pool produces more than 60% of blocks` failed in 2 runs** (max_share 0.636, per_pool pool1=7/pool2=3/pool3=1, 11 blocks total). The sample is small; check whether it holds with more blocks.
**🟨 Potential — `All received blocks were created by a known node`** (orphan_count 1) and **`Chain tip divergence is less than k=10 slots`** failed in 4/4 runs.
Runs: `a723c60c68f06fb534a24b3be7aa0847-62-14`, `772e361641ad970ef13e14b9f791a5b6-62-14`, `8c99967da937a3a2667a14ab39eaa473-62-14`, `53dfdd9a9133b8f70468f52ef5338bc6-62-14` (the 60% property: `772e361641ad970ef13e14b9f791a5b6-62-14`, `a723c60c68f06fb534a24b3be7aa0847-62-14`)

<details><summary>Suggested fix</summary>

- `antithesis/entrypoint-analysis.py` (`report_assertions`): `No pool produces more than 60% of blocks` is checked at 11 blocks total, which is too small a sample for a 60% threshold. Add a minimum block count before asserting, so the property only fires once the share is meaningful.
- The EB/vote and latency properties are asserted by the same analysis script. They are SUT behaviours, so fix them in the node image rather than the checks.

</details>
</details>
