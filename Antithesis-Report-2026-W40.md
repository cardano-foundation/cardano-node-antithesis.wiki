# Antithesis platform report — 2026-W40

**Analyzed window:** 2026-09-28 → 2026-10-04 (UTC) · **48 runs** across **6 projects** (all 48 triaged: 38 completed + 10 incomplete; 0 cancelled, 0 in-progress) · tenant `amaru-cardano` · antithesis `v61-11` → `v62-14` (platform bumped mid-week, 2026-10-01 ~22:41 UTC)

Cadence and publish path: [Antithesis-Reports](Antithesis-Reports).

Project-first triage separating **real client/SUT bugs**, **potential bugs**, and **genuine Antithesis-platform faults**. All run IDs are printed in full; no authenticated report URLs (open reports from the tenant UI by run ID).

---

## Projects at a glance

| Project · directory | Owner | Runs | Clean | Incomplete | State |
| --- | --- | --- | --- | --- | --- |
| `blinklabs-io/dingo` · `dingo-praos` | wolf31o2 | 12 | 0 | 10 | 🔴 Fully blocked — 10 runs never leave setup (`main-antithesis` image crashes the primary node instantly on boot, 100% reproducible); the 2 that reached chaos (different image tag) hit a post-pause crash plus persistent chain-quality/duplicate-tx failures |
| `cardano-foundation/cardano-node-antithesis` · `cardano_node_master` | cfhal | 30 | 9 | 0 | 🟠 Node bug — cluster mostly healthy; 15 runs fail a stale-image property, 6 hit the known upstream exit-1 bug, 1 new SIGSEGV on a block producer, plus 2 Antithesis platform faults |
| `cardano-foundation/cardano-node-antithesis` · `cardano_amaru` | cfhal | 1 | 0 | 0 | 🟠 Node bug — new severe amaru ledger panic at an epoch boundary crash-loops both relays for the rest of the run (116k+ exit events); fork-depth trip is a correlated known false positive |
| `cardano-foundation/cardano-node-antithesis` · `cardano_node_head` | cfhal | 3 | 2 | 0 | 🟢 Healthy — 2/3 clean; 1 run hit an unconfirmed asteria-game exit-code edge case under heavy network-partition chaos |
| `input-output-hk/cardano-node-tests-antithesis` · `cardano_node_governance` | saratomaz | 1 | 1 | 0 | 🟢 Healthy — single run, all 50 properties passing |
| `input-output-hk/ouroboros-leios` · `leios-devnet` | wolf31o2 | 1 | 1 | 0 | 🟢 Healthy — single run, all 50 properties passing; the 7-week `pool1` startup blocker did not reproduce |

**Legend:** 🟥 **Real** (client/SUT bug or misconfig) · 🟨 **Potential bug** (unconfirmed / transient-under-fault) · 🟦 **Antithesis** (platform fault)

**Run volume held flat (48 vs 47 in W39), but the two `wolf31o2` projects swapped places.** `leios-devnet` — blocked for 7 straight weeks (W33–W39) by a changing cast of setup-phase crashes, most recently a `pool1` startup crash — ran exactly once this week and came back fully clean. `dingo-praos`, which has been blocked just as continuously (W39's CGO-assertion crash has since changed shape), stayed fully blocked for all 10 of its setup-phase runs this week — now on a silent exit 1 with no assertion text at all. `leios-devnet`'s single data point and far-lower run count make it too early to call its blocker fixed — worth confirming with more volume next week.

**`cardano_node_master` is still functionally healthy but its red-run mix changed shape.** 15/30 runs fail the `Recent software version provided` (image-freshness) property — but this week the clean/fail boundary for that property tracks the mid-week antithesis platform version bump (`v61-11`→`v62-14`) rather than an actual image rebuild: the same stale `cardano-moog-config` digest from 2026-09-21 was in use both before and after the bump, yet only failed the property under `v61-11`. The recurring upstream `cardano-node` `OtherParseException ExitSuccess` exit-1 bug reproduced again (6 runs, same two digests as before), and one run surfaced a new, different signature on the same digest: a SIGSEGV (exit 139) on block producer `p4`, twice in a row on its own startup path with no fault targeting it — currently a single occurrence, flagged for a core dump on next repro.

**`cardano_amaru` went from a manageable, fault-triggered crash last week to a severe, deterministic one this week.** The project's only run this week panics both amaru relays on an epoch-boundary reward-total mismatch (`epoch_transition.rs:71`) and then crash-loops them for the rest of the ~80-minute run with no recovery — two to three orders of magnitude more exit events than any prior week's amaru finding. The `cluster fork depth < k` trip in the same run is the already-diagnosed tracer-sidecar false positive (hardcoded `k=432` vs. this testnet's real `securityParam=20`), downstream of the crash loop rather than a new issue.

**Antithesis platform faults:** a guest-level `systemd-journald` SIGABRT in 4 `cardano_node_master` runs, and the `No Antithesis errors` meta-property failing in 2 of those same runs.

---

## Per-project detail (by owner)

<details>
<summary><b>cfhal</b> - project: <b>cardano_amaru</b> - repo: <b>cardano-foundation/cardano-node-antithesis</b> — 🟠 Node bug: both Amaru relays panic on a reward-calculation assertion at an epoch boundary and crash-loop for the rest of the run (0/1 clean)</summary>

**What's happening:** The one completed run this week (`b35310623ded95ad5b648c167c4af3a2-61-11`) shows both Amaru relay nodes hitting a deterministic ledger panic during the epoch-3→4 transition, then crash-looping (die/restart in well under a second, repeatedly) for the remainder of the test, producing 58435 and 58161 "unexpected container exit" counterexamples respectively — two to three orders of magnitude more than the 10 exit events seen for a *different* bug last week (W39's pause-fault/`EADDRINUSE` issue). This is a new, much more severe failure mode, not a continuation of last week's. The third failing property, `cluster fork depth < k` (3 counterexamples), is the same known tracer-sidecar false positive from last week, and this week's evidence again correlates it directly with the relay crash loop.

**🟥 Real (client/SUT) — Amaru panics on epoch-transition reward mismatch, then crash-loops forever**

- **Explanation:** At vtime ≈842.77–842.80s (wall-clock ≈2026-10-01T17:14:35Z), both `amaru-relay-1` and `amaru-relay-2` (Amaru v10.11.0+unknown, image `amaru-bootstrap-producer`) panic in the same place — `crates/amaru-ledger/src/store/epoch_transition.rs:71:13` — with the identical assertion message, differing only by a fixed, suspiciously round 1,020,000,000-lovelace (1,020 ADA) gap between the reward total computed during `rewards.summarize` (`effective_rewards=1455507692305`) and the total the epoch-transition code independently expects. Because the container's `restart: always` (docker-compose, x-amaru anchor) has no backoff cap and the crash is 100% deterministic (every restart replays state to the same epoch boundary and panics again), the relay enters a tight restart loop: in one 2-second window alone (vtime 842.80→843.34) each relay died and restarted 4 times, and the loop was still running, at the same cadence, at vtime ≈1696s (the latest point checked) — i.e. it never recovers for the rest of the ~80-minute run. That single root cause is why "unexpected container exit" counts explode to 58k+ per relay instead of the handful seen for isolated crashes.
- **Evidence** (run `b35310623ded95ad5b648c167c4af3a2-61-11`, verbatim):
  ```
  thread 'tokio-rt-worker' (24) panicked at crates/amaru-ledger/src/store/epoch_transition.rs:71:13:
  discrepancy between expected total rewards (=1455507692305) and actual total rewards (=1454487692305)

  thread 'tokio-rt-worker' (26) panicked at crates/amaru-ledger/src/store/epoch_transition.rs:71:13:
  discrepancy between expected total rewards (=1455507692305) and actual total rewards (=1454487692305)
  ```
  ```
  {"vtime":"842.799590454204","name":"amaru-relay-1","container_exit_code":1,"event":"died"}
  {"vtime":"842.7995934044011","name":"amaru-relay-2","container_exit_code":1,"event":"died"}
  {"vtime":"843.0523099950515","name":"amaru-relay-1","event":"died"}
  {"vtime":"843.3371047426481","name":"amaru-relay-1","event":"died"}
  ```
  (died/restart pairs for both containers continue at the same sub-second cadence at least through vtime ≈1696s, 1990 `died` events observed in a single follow-up log window alone.)
- **Pointer for `cfhal`:** This is an Amaru ledger bug (reward total computed in the `rewards.compute`/`rewards.summarize` path disagrees with the value validated in `epoch_transition.rs:71` by exactly 1,020,000,000 lovelace) — file upstream against `pragma-org/amaru` with this message and the testnet genesis params (`k=20`, `epochLength=400`, `poolCost=340000000`, `poolPledge=0`, 3 pools, from `testnets/cardano_amaru/testnet.yaml`) to reproduce. Separately, consider giving `amaru-relay-1`/`amaru-relay-2` a bounded restart policy (e.g. `on-failure` with `max_attempts` or a backoff/circuit-breaker wrapper) in `testnets/cardano_amaru/docker-compose.yaml` so one deterministic panic doesn't balloon into 100k+ counterexamples that drown out other findings in future reports.
- **Run:** `b35310623ded95ad5b648c167c4af3a2-61-11`

**🟨 Potential bug (platform-adjacent) — `cluster fork depth < k` false positive, same mechanism as last week**

- **Explanation:** Confirmed as the same known tracer-sidecar false positive: `defaultK = 432` is hardcoded in `components/tracer-sidecar/src/Cardano/Antithesis/Sidecar.hs`, vs. this testnet's actual `securityParam: 20` (`testnets/cardano_amaru/testnet.yaml`). `clusterForkDepth` (`ForkTree.hs`) computes `max(tip.chainLength over all hosts) − commonAncestor.chainLength`; while `amaru-relay-1`/`-2` are stuck crash-looping (see above) their last-recorded tip goes stale while producers (p1/p2/p3) keep advancing, which inflates the computed "depth" past the hardcoded 432 even though it isn't a true chain fork. This week's single counterexample (vtime 1695.56, host `p2`, tip at block 724/slot 3368) lands squarely inside the relay-1 crash-loop window (relay-1 died at vtime 1695.10 and again at 1695.75, bracketing the assertion) — consistent with a lagging/dead host's stale tip, not real divergence.
- **Evidence** (run `b35310623ded95ad5b648c167c4af3a2-61-11`, verbatim):
  ```
  {"antithesis_assert":{"assert_type":"always","condition":false,"id":"cluster fork depth < k",
   "details":{"data":{"kind":"AddedToCurrentChain","newtip":"37b87cdd2386620a7f8c50535ab318c05b35b7625334c90685218d79166bc98c@3368"},
   "host":"p2","ns":"ChainDB.AddBlockEvent.AddedToCurrentChain"}}}
  ```
  ```
  {"vtime":"1695.1009117853828","name":"amaru-relay-1","event":"died"}
  {"vtime":"1695.4066771855578","name":"amaru-relay-1","event":"died"}
  {"vtime":"1695.5595136354677", ... "cluster fork depth < k" fires here}
  {"vtime":"1695.7531703200657","name":"amaru-relay-1","event":"died"}
  ```
- **Pointer for `cfhal`:** Fix `defaultK` in `components/tracer-sidecar/src/Cardano/Antithesis/Sidecar.hs` to read the testnet's actual `securityParam` (20) instead of the mainnet constant (432), and have `clusterForkDepth` exclude/ignore hosts that are currently down or crash-looping (e.g. no live container) rather than counting their last stale tip toward the common-ancestor walk. Would clear automatically once the relay crash-loop above is fixed, since this week's instance is downstream of it.
- **Run:** `b35310623ded95ad5b648c167c4af3a2-61-11`

<details>
<summary>Suggested fix</summary>

- **Amaru reward-discrepancy panic (primary bug):** Not fixable in this repo — lives in upstream `pragma-org/amaru`, `crates/amaru-ledger/src/store/epoch_transition.rs:71`. File an issue there with the exact assertion message and this testnet's genesis parameters so the reward-total computation can be reconciled with the value independently expected at the epoch boundary.
- **Crash-loop amplification:** `testnets/cardano_amaru/docker-compose.yaml`, `x-amaru: &amaru` anchor (used by `amaru-relay-1`/`amaru-relay-2`) sets `restart: always` with no limit. Switching to a bounded policy (`restart: on-failure` with a `deploy.restart_policy.max_attempts`, or wrapping the entrypoint with an increasing backoff/circuit breaker that gives up after N attempts) would turn one root-cause bug into a small, readable number of exit events instead of 58k+ per container.
- **`cluster fork depth < k` false positive:** `components/tracer-sidecar/src/Cardano/Antithesis/Sidecar.hs:90` — change `defaultK = 432` to source the testnet's real `securityParam` (20 here, from `testnets/cardano_amaru/testnet.yaml`) instead of hardcoding the mainnet value; and in `components/tracer-sidecar/src/Cardano/Antithesis/ForkTree.hs` (`clusterForkDepth`, `commonAncestor`), exclude hosts with no recent liveness (dead/crash-looping containers) from the common-ancestor computation so a stale tip from a down node doesn't get counted as fork depth.

</details>

</details>

<details>
<summary><b>cfhal</b> - project: <b>cardano_node_master</b> - repo: <b>cardano-foundation/cardano-node-antithesis</b> — 🟠 Node bug: 21/30 runs failing, dominated by one stale-image property and a recurring upstream cardano-node crash pin (9/30 clean)</summary>

**What's happening:** 30 completed runs (9 clean, 21 failing, 0 incomplete). Three distinct client-side root causes and two genuine Antithesis-platform issues explain all 21 failures — this is not 21 separate bugs. (1) **15/21** failing runs trip `Recent software version provided` because the `cardano-moog-config` image was frozen at a 2026-09-21 build for the entire week except a ~30-minute window on 2026-10-01; strikingly, this property stopped firing after the platform bumped from `v61-11`→`v62-14` on 2026-10-01 even though the **same stale image digest continued to be used through 2026-10-04** — so the clean/fail boundary this week tracks the platform version, not a client-side fix (see finding below). Without this property, the week would read 20/30 clean instead of 9/30. (2) **6/21** runs hit the known recurring `cardano-node` exit-1 `OtherParseException ExitSuccess` bug on the two pinned `intersectmbo/cardano-node@10.7.1` digests (`45857be8…` for p3/relay2, `007da778…` for p4/relay3) — confirmed reproducing identically again this week. (3) **1/21** (new this week) is a genuine SIGSEGV (exit 139) crash on `p4` (block producer) on the same `007da778…` digest — a different signature from the known exit-1 bug, worth separate tracking. (4) **2/21** show the guest-level `systemd-journald` SIGABRT, and (5) **2/21** show the `No Antithesis errors` meta-property failing with `antithesis_error` codes — both genuine Antithesis-platform findings, not client bugs.

**🟥 Real (CI hygiene) — `cardano-moog-config` image not rebuilt since 2026-09-21; property's clean/fail boundary tracks the platform version bump, not a real rebuild**

- **Explanation:** All 30 runs this week used `cardano-moog-config` built at `2026-09-21T07:21:04Z` (digest `sha256:3a54cb39…`), **except** two runs (`ba31d9033847a1e9aff23fa9270f3220-61-11`, `84b2d84bb0c249e8049df004d9be2d11-61-11`, both created ~2026-10-01T09:0x) which briefly picked up a fresh rebuild at `2026-10-01T11:04:52+02:00` (digest `sha256:16ffbf0b…`). Every other run — both before and after that rebuild — reverted to and stayed on the stale `3a54cb39…` digest through the end of the window (2026-10-04T20:08). Despite that image being 13+ days old by the end of the week, it only triggered `Recent software version provided` on `v61-11` runs (`2026-09-28` through `2026-10-01T13:28`); every `v62-14` run (`2026-10-01T19:22` onward) used the identical stale digest and **did not** fail this property. This means the property's apparent "fix" this week is an artifact of the antithesis platform version bump, not of cfhal rebuilding the config image — the underlying staleness is unresolved and will likely resurface once antithesis re-evaluates it (or already silently isn't being checked under v62-14).
- **Evidence** (run `543e772de4904e19a5cc55b127b29dcf-61-11`, verbatim):
  ```
  {"container":"cardano-moog-config","container_age":{"absolute_time_interval":"10d 6h 7m 45s"},"days_old":10}
  ```
  Cross-run correlation (from `/runs/<id>` `results.environment.images[]`, `cardano-moog-config.created` + `antithesis_version`):
  ```
  2026-09-28T01:43:57Z v61-11  moog=2026-09-21T07:21:04Z (stale)  -> FAILS "Recent software version provided"
  ...
  2026-10-01T09:06:05Z v61-11  moog=2026-10-01T09:04:52Z (fresh)  -> clean (84b2d84b…)
  2026-10-01T09:40:18Z v61-11  moog=2026-10-01T09:04:52Z (fresh)  -> clean (ba31d903…)
  2026-10-01T13:28:50Z v61-11  moog=2026-09-21T07:21:04Z (stale)  -> FAILS (543e772d…)
  2026-10-01T19:22:28Z v62-14  moog=2026-09-21T07:21:04Z (stale)  -> clean (c40b962b…)
  2026-10-04T20:08:26Z v62-14  moog=2026-09-21T07:21:04Z (stale)  -> clean (198bfff1…, fails on other properties only)
  ```
- **Pointer for `cfhal`:** The config image rebuild pipeline needs to actually refresh `cardano-moog-config`'s content (not just its tag) on a regular cadence — the Sept-21 build is still being served 13+ days later because Docker build caching reuses the identical layer across tags/commits whenever `docker-compose.yaml`/`testnet.yaml` content is unchanged (`components/config/Dockerfile`). Note the week's clean/fail boundary for this property tracks the platform version bump, not an actual rebuild — don't read the current "pass" as the staleness being fixed.
- **Runs:** `41c17cc44e759cecc48efed96d0c5fe1-61-11`, `8ac131559ca25eb5652ab950e24423e4-61-11`, `d34b56a1ae8ded20d666cc87e82f56e0-61-11`, `34973845a7b5657f87d2a261bf3c6c62-61-11`, `51079182147ad1779ede46b1ea5ace04-61-11`, `6a2e32ef977e230feecd17e3dec62ff0-61-11`, `f35355ab5527b67ea3b63339522160bd-61-11`, `7a1d14dd9d02e42e3c167ec375f88b70-61-11`, `26042c98246ee095882421d15fc53ba5-61-11`, `554df794ef13592232f5ca10426e9a82-61-11`, `f87f80b58adcea410d0c94d53a316717-61-11`, `ee25e97e3d0ca83f18dd332a07386cdd-61-11`, `a8d5f331bc5038feb8c349d6a236cf15-61-11`, `3eb3f64f8ec58666578636d79a93e6c2-61-11`, `543e772de4904e19a5cc55b127b29dcf-61-11`

**🟥 Real (upstream cardano-node bug) — `OtherParseException ExitSuccess` crash-on-restart, reproduces identically again this week**

- **Explanation:** This is the same recurring bug flagged last week: a node container (p3/relay2 on digest `45857be8…`, or relay3/p4 on digest `007da778…`) gets killed by a fault, Docker restarts it, and the freshly-started `cardano-node` process immediately throws a config/argument parse exception whose payload is literally `ExitSuccess` (`cardano-node: Generic parse exception: ... ExitSuccess`), causing the container to exit 1 within ~0.3s of restart — right as a `stop` (SIGTERM) fault lands on the same container. Confirmed again this week on both known digests: `relay2` (digest `45857be8…`) and `relay3` (digest `007da778…`) both hit it in the same run.
- **Evidence** (run `9cda5f6d67a69fd089a89b90a91546e0-62-14`, verbatim):
  ```
  {"fault":{"affected_nodes":["relay2"],"max_duration":8.92,"name":"kill","type":"node"}}           vtime=2184.21
  "Running cardano node ..." (relay2 restart)                                                        vtime=2193.68
  "OtherParseException ExitSuccess"                                                                  vtime=2193.94
  "cardano-node: Generic parse exception:"
  "ExitSuccess"
  {"fault":{"affected_nodes":["relay2"],"name":"stop","type":"node"}}                                 vtime=2194.01
  {"name":"relay2","container_exit_code":1,"event":"died", "image":"...@sha256:45857be8..."}          vtime=2194.25

  (same run, relay3 on digest 007da778…:)
  "OtherParseException ExitSuccess"                                                                  vtime=4261.67
  "ExitSuccess"
  ```
- **Pointer for `cfhal`:** Still an upstream `cardano-node` 10.7.1 bug (config/CLI parser throws and is caught as `ExitSuccess` instead of propagating a real error during a restart race) — not fixable from this repo's config. Consider pinning a newer `cardano-node` release once upstream addresses the restart/parse race, and file/upvote the issue against `IntersectMBO/cardano-node` citing both digests if not already tracked.
- **Runs:** `9cda5f6d67a69fd089a89b90a91546e0-62-14`, `3d3e227338bc7e6c7bfd6100ec294065-62-14`, `9ae70f3a169fe3ff5c4d2d42880da23c-62-14`, `543e772de4904e19a5cc55b127b29dcf-61-11`, `a8d5f331bc5038feb8c349d6a236cf15-61-11`, `ee25e97e3d0ca83f18dd332a07386cdd-61-11`

**🟥 Real (new, different signature) — `p4` SIGSEGV (exit 139) on startup, same pinned digest as the ExitSuccess bug**

- **Explanation:** In run `46ab5775b6444182f7772993e354c5f5-62-14`, the `p4` block-producer container (digest `007da778…`, same image used by the known ExitSuccess bug) crashed with **SIGSEGV (signal 11)**, not the usual `ExitSuccess`/exit-1 pattern. It happened twice in a row within ~1.5s of real time: the node prints its startup banner and config dump, then dies by signal 11 ~15ms after finishing config/tracer initialization — both on the first start attempt (vtime 2001.83) and again on the very next auto-restart (vtime 2003.25). No `fault_injector` action targeted `p4` itself in that window (the only concurrent fault was a `kill` on a different node, `p3`), so this is not an obvious fault-recovery dip — it reproducibly crashed twice back-to-back during its own startup path. This looks like a distinct memory-safety bug in the same 10.7.1 build, separate from the parse-exception bug, and specific to the block-producer startup path (KES/VRF/opcert key loading differs from relay nodes).
- **Evidence** (run `46ab5775b6444182f7772993e354c5f5-62-14`, verbatim):
  ```
  vtime=2001.817  p4: "Running cardano node ..." CARDANO_BLOCK_PRODUCER=true ... --shelley-kes-key /configs/keys/kes.skey --shelley-vrf-key /configs/keys/vrf.skey --shelley-operational-certificate /configs/keys/opcert.cert
  vtime=2001.829  p4: Reflection.TracerConfigInfo (node finished init, tracer connected)
  vtime=2001.8325733158272  {"executable":"cardano-node","signal":11,"pid":75721}
  vtime=2002.876  p4 auto-restarts: "Running cardano node ..." (2nd attempt, same args)
  vtime=2003.2509184451774  {"name":"p4","container_exit_code":139,"event":"died","image":"...@sha256:007da778998d0bdb043fb834c62b9da1c95e33610f31f6f9cccab29a945e2b99"}
  ```
- **Pointer for `cfhal`:** Pull a core dump / enable core files for `p4` on next repro (`ulimit -c unlimited` + core_pattern in the container) to get a backtrace — this is currently a single occurrence, so treat as unconfirmed root cause until a second instance or a core dump is captured. Given it shares the `007da778…` digest with the known ExitSuccess bug, worth checking upstream `cardano-node` 10.7.1 issues for a block-producer-specific startup segfault (KES/VRF key parsing) distinct from the relay-side parse-exception bug.
- **Runs:** `46ab5775b6444182f7772993e354c5f5-62-14`

**🟦 Antithesis — guest-level `systemd-journald` SIGABRT failed in 4 runs.** `198bfff10e31159dfa8e967431d5ec5b-62-14`, `e5f196a4db324d57f4bbe1c31afd7408-62-14`, `ee25e97e3d0ca83f18dd332a07386cdd-61-11`, `34973845a7b5657f87d2a261bf3c6c62-61-11`

**🟦 Antithesis — `No Antithesis errors` meta-property failed in 2 runs** (`antithesis_error: state_cant_be_materialized (guest timed out)`, `exit_code: -11000`). `198bfff10e31159dfa8e967431d5ec5b-62-14`, `ee25e97e3d0ca83f18dd332a07386cdd-61-11`

<details>
<summary>Suggested fix</summary>

- `components/config/Dockerfile` (builds the `cardano-moog-config` image): the final layer's content (derived from `docker-compose.yaml`/`testnet.yaml`) hasn't changed since 2026-09-21, so Docker's build cache keeps reusing the old layer and its `Created` timestamp regardless of how often the image is rebuilt/retagged. If freshness matters for the Antithesis property, either bust the cache on a schedule (e.g. an `ARG BUILD_DATE` injected at build time) or accept that the property is cosmetic and stop relying on it.
- `testnets/cardano_node_master/docker-compose.yaml` lines 90/119 (digest `sha256:45857be8d86b314a05cd46d310b74b24e5f5870469f90c6464994a7f78142271`, `p3`/`relay2`) and lines 99/130 (digest `sha256:007da778998d0bdb043fb834c62b9da1c95e33610f31f6f9cccab29a945e2b99`, `p4`/`relay3`): both pin `cardano-node:10.7.1` by digest. Once upstream `IntersectMBO/cardano-node` ships a fix for the restart/parse-exception race (and, pending investigation, the `p4` SIGSEGV), bump these two digests together.

</details>

</details>

<details>
<summary><b>cfhal</b> - project: <b>cardano_node_head</b> - repo: <b>cardano-foundation/cardano-node-antithesis</b> — 🟢 Healthy: 2/3 clean; 1 run hit an unconfirmed asteria-game exit-code edge case under heavy network-partition chaos</summary>

**What's happening:** 3 completed runs in the window, 2 fully clean. The one failing run (`b385e73f9c25cd59a85685ef63594d60-62-14`) tripped the same "Always: Commands finish with zero exit code" property group on two asteria-game composer scripts — `anytime_asteria_admin_singleton.sh` (4/51547 invocations) and `serial_driver_asteria_bootstrap.sh` (27/34092 invocations). Both counterexamples show the wrapped `/bin/asteria-invariant` / `/bin/asteria-bootstrap` binary emitting a broken-pipe/torn-socket style OS error on stderr a few seconds before the composer-wrapped command finishes with `command_return_code: 1`, while the node cluster (p1-p4, relay1-3) was under continuous, heavy network-partition/clog fault injection. Exit code 1 isn't one of the signal-induced codes (`129,137,143,124,255`) the script's own `sdk_run_signal_safe` wrapper absorbs, so the composer correctly flagged it as a real non-zero exit — but the script's own comments (referencing issues #142/#145) already document this exact risk category ("Haskell binary catches signal, runs slow N2C cleanup, exits rc=1 on a torn socket") and the existing `timeout --kill-after=2` mitigation evidently doesn't fully close the gap when the node peers are this heavily disrupted.

**🟨 Potential bug — asteria-game commands occasionally exit 1 (not signal-safe-absorbed) during dense network-partition fault windows**

- **Explanation:** Both failures occur while `fault_injector` is firing back-to-back network partitions/clogs against the node cluster (p1-p4/relay1-3/log-tailer) that asteria-game's N2C client depends on. The asteria-game container's own indexer logs show a classic reconnect-storm (`Connection refused`, backoff growing to ~30+ minutes) in the same window. Shortly after, the wrapped binary prints a broken-pipe OS error and the task finishes with `command_return_code: 1` — a plain (non-signal) exit that the composer's `sdk_run_signal_safe` helper (in `helper_sdk_common.sh`) deliberately does *not* absorb, since it's designed to only absorb 129/137/143/124/255 ("real non-zero exits ... propagate unchanged so genuine binary errors still surface"). This is the exact residual-risk scenario the script authors already documented (see the `#145` comment in both scripts) but the `--kill-after=2` escalation window doesn't appear to have been wide enough here — command runtime was 86.8s / 57.2s, far beyond the scripts' own 14s/27s hard caps, meaning the binary exited on its own (not via SIGKILL) well after the deadline the comments assume. Only 4-of-51547 and 27-of-34092 invocations were affected, both during this one fault-dense run — not confirmed to be a standalone/independent bug outside of heavy chaos conditions.
- **Evidence** (run `b385e73f9c25cd59a85685ef63594d60-62-14`, verbatim):
  ```
  // admin_singleton — fault_injector partitions immediately before the failure:
  {"moment":{"vtime":"3346.315094095422"},"source":{"name":"fault_injector","pid":992},"fault":{"affected_nodes":["ALL"],"details":{"disruption_type":"Stopped","partitions":[["p3.example","relay2.example"],["relay3.example","log-tailer.example","p1.example","relay1.example","p4.example","p2.example"]]},"max_duration":6.770569943,"name":"partition","type":"network"}}
  {"moment":{"vtime":"3391.6215288578533"},"source":{"container":"asteria-game.example","is_test_composer_command":true,"name":"asteria-game/anytime_asteria_admin_singleton.sh","pid":266,"stream":"error"},"output_text":"Error: Os { code: 32, kind: BrokenPipe, message: \"Broken pipe\" }"}
  {"moment":{"input_hash":"-3150842040950006161","vtime":"3403.0062241121195"},"task_status":"finished","command":"asteria-game/anytime_asteria_admin_singleton.sh","command_return_code":"1","command_runtime":"86.77922868728638"}

  // bootstrap — reconnect storm then broken pipe then rc=1:
  {"moment":{"vtime":"1508.035130563192"},"source":{"container":"tx-generator"},"output_text":"... INFO indexer event=disconnected reason=Network.Socket.connect: <socket: 13>: does not exist (Connection refused)"}
  {"moment":{"vtime":"1512.914288207423"},"source":{"container":"asteria-game"},"output_text":"... INFO indexer event=disconnected reason=Network.Socket.connect: <socket: 25>: does not exist (Connection refused)"}
  {"moment":{"vtime":"1555.7811518795788"},"source":{"container":"asteria-game.example","name":"asteria-game/serial_driver_asteria_bootstrap.sh","pid":242,"stream":"error"},"output_text":"Error: Os { code: 32, kind: BrokenPipe, message: \"Broken pipe\" }"}
  {"moment":{"input_hash":"5375887545435517573","vtime":"1559.730948251905"},"task_status":"finished","command":"asteria-game/serial_driver_asteria_bootstrap.sh","command_return_code":"1","command_runtime":"57.15582346916199"}
  ```
- **Pointer for `cfhal`:** To confirm/clear: check whether the *next* scheduled invocation of each script after the counterexample succeeded (would show full recovery once the fault burst cleared) and whether this `rc=1` pattern ever reproduces in a run with no faults active — if it only ever appears under dense partition storms like this one, it's a tolerable, already-tracked edge case; if it reproduces fault-free, escalate to Real. Either way, the `--kill-after=2` margin in both scripts assumes cleanup finishes within ~2s of SIGTERM — these counterexamples ran 4-6x past their documented hard caps (86.8s vs 14s, 57.2s vs 27s), so the margin should be revisited for this fault density.
- **Run:** `b385e73f9c25cd59a85685ef63594d60-62-14`

<details>
<summary>Suggested fix</summary>

Both composer scripts are tracked in the normal repo tree (not part of the generated `testnets/cardano_node_head` HEAD-candidate output), so this is directly actionable:

- `components/asteria-game/composer/asteria-game/anytime_asteria_admin_singleton.sh` and `components/asteria-game/composer/asteria-game/serial_driver_asteria_bootstrap.sh`: the `timeout --kill-after=2 12 /bin/asteria-invariant` / `timeout --kill-after=2 25 /bin/asteria-bootstrap` lines assume the binary can always be SIGKILLed within ~2s of the deadline. Both observed counterexamples ran 4-6x longer than the documented hard cap before exiting on their own with `rc=1`, which means either the N2C cleanup path is blocking on something SIGKILL can't interrupt quickly (e.g. a slow/uninterruptible retry loop against the node socket), or the retry/backoff logic inside the binary itself needs a bound. Worth checking `components/asteria-game/src/Asteria/Provider.hs::withN2C` (and whatever `asteria-invariant`/`asteria-bootstrap` do around it) for an unbounded retry/backoff against a torn N2C socket — `withN2C` currently has no internal retry at all; a dropped connection mid-`action` propagates as an uncaught exception, which is consistent with the Haskell-default-exit-1 behavior noted in the scripts' own comments.
- `components/asteria-game/composer/asteria-game/helper_sdk_common.sh`, `sdk_run_signal_safe` (the `case "$rc" in 0|129|137|143|124|255 ...)` block): if the investigation above confirms this `rc=1` is inherently a transient/recoverable torn-socket condition under network chaos (and not a correctness bug), it would need its own detection (e.g. grep for the `Os { code: 32, kind: BrokenPipe }` stderr signature) rather than broadening the raw exit-code allowlist, since `rc=1` is too generic to safely absorb outright.

</details>

</details>

<details>
<summary><b>saratomaz</b> - project: <b>cardano_node_governance</b> - repo: <b>input-output-hk/cardano-node-tests-antithesis</b> — 🟢 Healthy: 1 run, all 50 properties passing</summary>

**What's happening:** One run this week (commit `40d14324…`), fully clean — 50/50 properties passing, no crashes, no unexpected exits, all governance invariants held. Nothing to act on.

- **Run:** `d99165e9c840fc05c28e1ab1e69bfd31-61-11`

</details>

<details>
<summary><b>wolf31o2</b> - project: <b>dingo-praos</b> - repo: <b>blinklabs-io/dingo</b> — 🔴 Fully blocked: 0/12 runs passed clean; 10 never left setup, the 2 that ran hit persistent correctness failures</summary>

**What's happening:** 10 of 12 runs this week never got past container setup because the published `dingo:main-antithesis` image crashes its primary node instantly on boot (100% reproducible, zero faults involved); the 2 runs that did reach the chaos phase both ran on a different, newer image tag (`fix-antithesis-ci`) that gets past that crash but then surfaces a separate node crash under an Antithesis "pause" fault, plus persistent (~45%-of-checks) chain-quality and duplicate-transaction-submission failures. Note: as of today (2026-10-05, commit `31ffa77c`) the whole `internal/test/antithesis` harness was moved out of `blinklabs-io/dingo` into dedicated repos, so any fixes below need to land in the new location going forward.

**🟥 Real (client/SUT) — `dingo:main-antithesis` crashes the primary node before setup completes, blocking 10/12 runs**

- **Explanation:** In every one of the 10 incomplete runs, container `antithesis-p1-1` (the dingo node, image `ghcr.io/blinklabs-io/dingo:main-antithesis`) starts, the Antithesis Go SDK registers, and ~40-600ms later the container dies with exit code 1 — before "setup complete" is ever signaled and before any fault injection begins. Docker Compose then aborts the whole stack because the other 4 containers depend on `p1`. No panic/error text from the dingo process itself was captured in the logs, only the container lifecycle events. Verified byte-for-byte identical across 3 of the 10 runs directly (all 10 share the same `failure_reason`, same ~12.5–13.5s vtime window, and the same `main-antithesis` image tag).
- **Evidence** (run `d31494ab2d9b5230988ef970d254e8de-62-14`, verbatim):
  ```
  {"vtime":"12.921634095720947","source":{"container":"antithesis-p1-1"},"output_text":"[entrypoint] Starting dingo serve"}
  {"vtime":"12.941769090946764","source":{"container":"p1.example","name":"dingo","pid":28},"antithesis_sdk":{"language":{"name":"Go","version":"go1.26.7"},...}}
  {"vtime":"12.986433025682345","name":"antithesis-p1-1","event":"health_status","image":"ghcr.io/blinklabs-io/dingo:main-antithesis"}
  {"vtime":"13.56437789928168","name":"antithesis-p1-1","container_exit_code":1,"event":"died","image":"ghcr.io/blinklabs-io/dingo:main-antithesis"}
  " Container antithesis-p1-1 Error dependency p1 failed to start"
  "dependency failed to start: container antithesis-p1-1 exited (1)"
  "Error: executing .../docker-compose ... up -d: exit status 1"
  ```
- **Pointer for `wolf31o2`:** The two completed runs this same week ran on image tag `dingo:fix-antithesis-ci-antithesis` instead of `main-antithesis`, and that tag does **not** hit this instant-crash (it gets ~1270–1456s into the run). `Dockerfile`'s `antithesis-build` stage already has `RUN make CGO_ENABLED=1 build` (from `test(antithesis): use CGO enabled builds (#4650)`, commit `6771a836`), so the fix for this specific crash either isn't fully on `main` yet or the `main-antithesis` publish tag is stale relative to it — diff what `fix-antithesis-ci` actually built vs. what `publish.yml` currently produces for `target: antithesis`/`main-antithesis`, and confirm the next scheduled run picks up a rebuilt image. The `fix-antithesis-ci` branch itself no longer exists in the checkout (likely squashed/deleted), so this can't be diffed directly — recommend re-running one Antithesis CI build from current `main` and confirming p1 survives setup before the next scheduled run.
- **Runs:** `8e70e4615cd7306b147393c67e4b8535-62-14`, `f7ae3c46fc494df315c1adf73d6f8845-62-14`, `d31494ab2d9b5230988ef970d254e8de-62-14`, `786c36bdff4271570df5cca6c55ae7df-62-14`, `46384f3c350b42cf4c43e75c20b55594-62-14`, `5ff7840f1b69aedd684664d80b110dbe-62-14`, `11167055890949e382930cbbefdabffa-62-14`, `f350b7c1450b071560d142f891616fda-62-14`, `01eefa4b762372084069ec8268966196-62-14`, `1752100b2c352f1511fa88c0fc1805ff-62-14`

**🟥 Real (client/SUT) — primary node dies immediately after an Antithesis "pause" fault clears, and never recovers**

- **Explanation:** In the one completed run that reached the chaos phase on the `fix-antithesis-ci` image, the fault injector froze container `antithesis-p1-1` with a node-level `pause` fault (cgroup freeze, 10.8s max duration). The instant it was `unpause`d, the container died with exit code 1 — with no SIGTERM-forwarding log line (unlike the many earlier, benign restart cycles in the same run where `[entrypoint] Received SIGTERM, forwarding to dingo...` appears). It did not restart afterward; other containers (`txpump`) then flooded with DNS/connection-refused errors because `p1.example` was gone for good. This is the run's only reported failing property.
- **Evidence** (run `d610c33a57369c6b360b3b3819ca9476-62-14`, verbatim):
  ```
  {"vtime":"1261.499337809626","source":{"name":"fault_injector"},"fault":{"affected_nodes":["antithesis-p1-1"],"max_duration":10.804446173423834,"name":"pause","type":"node"}}
  {"vtime":"1261.7509110746905","name":"antithesis-p1-1","event":"pause","image":"ghcr.io/blinklabs-io/dingo:fix-antithesis-ci-antithesis"}
  {"vtime":"1272.7514116428792","name":"antithesis-p1-1","event":"unpause","image":"ghcr.io/blinklabs-io/dingo:fix-antithesis-ci-antithesis"}
  {"vtime":"1272.7514120277483","name":"antithesis-p1-1","container_exit_code":1,"event":"died","image":"ghcr.io/blinklabs-io/dingo:fix-antithesis-ci-antithesis"}
  {"vtime":"1272.8039498119615","source":{"container":"antithesis-txpump-1"},"output_text":"...\"err\":\"dial tcp p1.example:3002: dial tcp: lookup p1.example on 10.89.0.1:53: no such host\"}"}
  ```
- **Pointer for `wolf31o2`:** This looks like the same "CGO issue" family as the finding above — `CGO_ENABLED=1` adds extra OS threads/signal handling to the Go runtime, which is exactly what a cgroup-freezer `SIGSTOP`/`SIGCONT` pause-fault stresses. Reproduce locally by `docker pause`/`unpause` on a `CGO_ENABLED=1` dingo container under load and capture the exit; if it reproduces, consider whether CGO is actually required for the antithesis build, or whether the runtime needs `GOMAXPROCS`/signal-handling adjustments to tolerate a frozen cgroup.
- **Runs:** `d610c33a57369c6b360b3b3819ca9476-62-14`

**🟥 Real (client/SUT) — persistent chain-quality imbalance and duplicate transaction submissions (~45% of checks failing throughout the run)**

- **Explanation:** In the other completed run, two safety assertions in the test harness's own analysis tool failed on **~45% of all evaluations across the full ~1456s run** (not just early on): `chain-quality` (no single pool should forge >60% of blocks) had 1172 failures out of 2614 checks, with node `p1` observed holding 70.9% share; `utxo-submission-uniqueness` (txpump must never double-submit a confirmed tx) had 674 failures out of 1506 checks. The near-identical ~44.8% fail rate on both suggests a shared trigger — most likely `p1`'s repeated restart/reconnect cycles (seen throughout this run) causing both an outsized share of block production once it resyncs, and txpump re-submitting transactions it loses track of across those reconnects.
- **Evidence** (run `6bd3870677562b3da36f2985a1cff367-62-14`, verbatim):
  ```
  {"vtime":"323.2708847024478","antithesis_assert":{"condition":false,"details":{"block_count":56,"node_id":"p1","share":0.7088607594936709},"id":"chain-quality"}}
  // property totals: example_count(pass)=1442, counterexample_count(fail)=1172

  {"vtime":"260.0504673188552","antithesis_assert":{"condition":false,"details":{"duplicate_submissions":2,"submitted_transactions":488},"id":"utxo-submission-uniqueness"}}
  // property totals: example_count(pass)=832, counterexample_count(fail)=674
  ```
- **Pointer for `wolf31o2`:** This isn't a one-off dip during a single fault — it recurs across the whole run. Worth checking (a) dingo's leader-schedule/VRF distribution for why `p1` keeps outproducing its stake share after restarts, and (b) `ReconcileWallet` in the txpump client for a window where a submitted-but-unconfirmed tx gets resubmitted after a node reconnect. Confirm by pulling a few more `chain-quality`/`utxo-submission-uniqueness` counterexamples spread across the run (via `/properties` pagination) to see whether the imbalance tracks `p1`'s restart timestamps.
- **Runs:** `6bd3870677562b3da36f2985a1cff367-62-14`

**🟨 Potential bug — slot-monotonicity regressions, likely already fixed same-day**

- **Explanation:** The same run also failed `slot-monotonicity` (7 regressions detected at vtime 140s; 73 failures out of 1543 checks overall, ~4.7%). This run was created 2026-10-02T01:44:16Z. Later that same day (2026-10-02 12:00:50 UTC), commit `97c6f878` ("fix(antithesis): reject malformed slot numbers in log parser") fixed exactly this class of false positive: the old `extractSlot()` did `uint64(v)` on any JSON float64, so an out-of-range/negative/NaN slot value in a log line could corrupt `MaxSlotByNode` and make the next real block look like a "regression" even though nothing actually went backward on-chain.
- **Evidence** (run `6bd3870677562b3da36f2985a1cff367-62-14`, verbatim):
  ```
  {"vtime":"140.05649378336966","antithesis_assert":{"condition":false,"details":{"regression_count":7},"id":"slot-monotonicity"}}
  ```
- **Pointer for `wolf31o2`:** This run predates the parser fix by ~10 hours, so it's plausible (not certain) this is the exact bug already fixed. Confirm by checking whether any `dingo-praos` run created after 2026-10-02T12:00:50Z still shows `slot-monotonicity` failures; if not, this can be closed out as already resolved.
- **Runs:** `6bd3870677562b3da36f2985a1cff367-62-14`

**🟨 Potential bug — txpump self-terminates on a fixed 60s readiness timeout during sustained overlapping network faults**

- **Explanation:** `antithesis-txpump-1` restarted at vtime 1335.25 and immediately hit continuous connection failures to `p1.example` (DNS/connection-refused/shutdown errors) for the rest of the run, while partition/clog/slow-network faults were active almost back-to-back. Because its 60-second "readiness" deadline only gets disarmed after the **first** successful submission post-restart, and it never got one before the deadline, it deliberately exited with code 1 ("no transaction was successfully submitted"), which "No unexpected container exits" then flags as a failure.
- **Evidence** (run `6bd3870677562b3da36f2985a1cff367-62-14`, verbatim):
  ```
  {"vtime":"1335.0978162430692","output_text":"{...\"level\":\"ERROR\",\"msg\":\"failed to connect to primary node, trying fallback\",...}"}
  {"vtime":"1456.3960106123704","output_text":"{...\"level\":\"ERROR\",\"msg\":\"pump exited with error\",\"err\":\"txpump readiness timeout after 1m0s: no transaction was successfully submitted\"}"}
  {"vtime":"1456.751412028214","name":"antithesis-txpump-1","container_exit_code":1,"event":"died","image":"ghcr.io/blinklabs-io/dingo-txpump:fix-antithesis-ci"}
  ```
  Concurrent faults in the same window: `partition` (asymmetric, `max_duration:9.16s`), `clog`/`Jammed` (`max_duration:8.15s`), `clog`/`Slowed` (`max_duration:7.5s`), all targeting `p1.example`/`antithesis-txpump-1`.
- **Pointer for `wolf31o2`:** Confirm by checking whether this restart's 60s window overlaps fully with the fault schedule above (it appears to). If so, this is a test-harness fragility, not a dingo bug: either make `StartupTimeout` longer than the max combined fault duration, or have the readiness timer pause/extend while faults are actively targeting the pump's own connection, instead of a fixed wall-clock deadline.
- **Runs:** `6bd3870677562b3da36f2985a1cff367-62-14`

<details>
<summary>Suggested fix</summary>

- **`dingo:main-antithesis` startup crash** (finding 1) and **post-pause crash** (finding 2): `Dockerfile` (`antithesis-build` stage, `RUN make CGO_ENABLED=1 build`) — confirm the currently-published `main-antithesis` tag was actually built from a commit that includes this line, and treat the CGO toggle itself as the prime suspect for the pause/unpause crash (extra OS threads + Go runtime signal handling under a cgroup-freezer `SIGSTOP`/`SIGCONT` cycle). A quick local repro: `docker pause`/`unpause` a `CGO_ENABLED=1`-built `dingo serve` container under load and see if it dies the same way.
- **Chain-quality / duplicate submissions** (finding 3): pre-move, this lived in `internal/test/antithesis/internal/analysis/analysis.go` (`reportSafetyAssertions`, the `chain-quality` and `utxo-submission-uniqueness` `Always()` calls) and the wallet-reconciliation path in `internal/test/antithesis/internal/txpump/client.go` (`ReconcileWallet`). As of commit `31ffa77c` (2026-10-05) this code has moved out of `blinklabs-io/dingo` into a dedicated Antithesis-harness repo — apply any fix there, not in this repo.
- **Slot-monotonicity** (finding 4): already fixed pre-move in `internal/test/antithesis/internal/analysis/parser.go`'s `extractSlot()` by commit `97c6f878` — no further action unless post-fix runs still show it.
- **txpump readiness timeout** (finding 5): pre-move, `internal/test/antithesis/internal/txpump/pump.go` (`Run()`, `StartupTimeout`/`stopStartupTimeout`) — same note: now lives in the new dedicated repo per `31ffa77c`.

</details>

</details>

<details>
<summary><b>wolf31o2</b> - project: <b>leios-devnet</b> - repo: <b>input-output-hk/ouroboros-leios</b> — 🟢 Healthy: 1 run, all 50 properties passing — the 7-week `pool1` startup blocker did not reproduce</summary>

**What's happening:** Only one run this week (commit `e04f1b6b…`, 2026-10-04), a sharp drop from the usual ~1/day cadence — but it is fully clean: all 50 properties passing, including `pool1` starting and staying `Healthy` past compose's dependency check. This is the first clean run since the blocking streak began in W33; the `pool1` exit-1-at-startup issue that blocked all 7 runs in W39 (node `648fc48b`) did not reproduce here. With only one data point and far lower run volume than prior weeks, this is encouraging but not yet confirmation the startup bug is fixed — worth watching whether run volume and clean rate both hold next week.

- **Run:** `acf8df7796b21fdd570dc6ba4d1aa961-62-14`

</details>


## Antithesis issues (consolidated)

| Project | Issue |
| --- | --- |
| `cardano-foundation/cardano-node-antithesis` · cfhal (`cardano_node_master`) | ⚠️ systemd-journald SIGABRT ×4 · `198bfff10e31159dfa8e967431d5ec5b-62-14`, `e5f196a4db324d57f4bbe1c31afd7408-62-14`, `ee25e97e3d0ca83f18dd332a07386cdd-61-11`, `34973845a7b5657f87d2a261bf3c6c62-61-11`; ⚠️ No Antithesis errors ×2 · `198bfff10e31159dfa8e967431d5ec5b-62-14`, `ee25e97e3d0ca83f18dd332a07386cdd-61-11` |
