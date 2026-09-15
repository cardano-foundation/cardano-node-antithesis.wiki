# Antithesis platform report — 2026-W37

**Analyzed window:** 2026-09-07 → 2026-09-13 (UTC) · **55 runs** across **6 projects** (all 55 triaged: 35 completed + 20 incomplete; 0 cancelled, 0 in-progress) · tenant `amaru-cardano` · antithesis `v60-7`

Cadence and publish path: [Antithesis-Reports](Antithesis-Reports).

Project-first triage separating **real client/SUT bugs**, **potential bugs**, and **genuine Antithesis-platform faults**. All run IDs are printed in full; no authenticated report URLs (open reports from the tenant UI by run ID).

---

## Projects at a glance

| Project · directory | Owner | Runs | Clean | Incomplete | State |
|---|---|---:|---:|---:|---|
| `blinklabs-io/dingo` · `dingo-praos` | wolf31o2 | 11 | 0 | 11 | 🔴 Fully blocked (configurator incompatible with cardano-cli 11.0.0 — **new this week**) |
| `input-output-hk/ouroboros-leios` · `leios-devnet` | wolf31o2 | 5 | 0 | 5 | 🔴 Fully blocked (dingo networkMagic 164 collision — **unfixed since W33, 5th week**) |
| `cyber-castellum/dwarf` · `cardano_amaru_miniprotocol_security` | j-gainsec | 3 | 0 | 0 | 🔴 Node bugs (amaru SIGSEGV + exit-on-deep-fork) **and** the KES workload itself is broken — campaign produced zero signal |
| `input-output-hk/cardano-node-tests-antithesis` · `cardano_node_governance` | saratomaz | 7 | 3 | 3 | 🟠 Setup issues (BLS key typo, Dijkstra genesis schema drift) + 2 🟨 to confirm |
| `cardano-foundation/cardano-node-antithesis` · `cardano_node_master` | cfhal | 28 | 9 | 1 | 🟢 Healthy functionally — no consensus failures; freshness noise cleared mid-week; two minor real bugs |
| `cardano-foundation/cardano-node-antithesis` · `cardano_node_provenance_241` | cfhal | 1 | 1 | 0 | 🟢 Healthy |

**Legend:** 🟥 **Real** (client/SUT bug or misconfig) · 🟨 **Potential bug** (unconfirmed / transient-under-fault) · 🟦 **Antithesis** (platform fault)

**Both wolf31o2 projects are fully blocked by upstream image drift — 16 runs burned this week with zero test signal.** `dingo-praos` (new): the testnet configurator calls the top-level `cardano-cli stake-address` command that cardano-cli 11.0.0 removed, so every one of its 11 runs dies at setup. `leios-devnet`: the dingo networkMagic 164 / Musashi collision enters its **5th consecutive week** (all 5 runs dead ~15 s into startup; the verified one-line fix from the W36 report is still unapplied).

**Biggest new findings are in `cardano_amaru_miniprotocol_security`:** a genuine **amaru SIGSEGV** (the `ledger` executable dies with signal 11 during a consensus-failure shutdown), and amaru relays **exiting outright when a fork switch would roll back past the immutable tip** — a potential DoS if exit-on-deep-fork is not intended behavior. Both were found *despite* the run's own KES workload being broken (its Rust client panics `PermissionDenied` on every invocation), which blocked the entire KES header-mutation campaign in all 3 runs.

**No cardano-node consensus failure was confirmed anywhere this week.** Every `cluster fork depth < k` signal examined (governance ×1, dwarf ×3 runs) coincided with active network clogs/partitions and is pending confirmation.

**The image-freshness noise in `cardano_node_master` improved and its root cause is now pinned:** all Nix-built images are stamped with the Unix epoch (`days_old: 20706`), so the property's fate hangs on the one image with a real timestamp; it failed 15 runs early in the week and cleared once that image was rebuilt. A one-line Nix fix (`created = "now"`) is in the suggested fixes.

**Antithesis platform faults:** the `No Antithesis errors` meta-property failed in 7 runs across 2 projects, plus 1 unresolvable session-phase failure (consolidated table at the bottom).

---

## Per-project detail (by owner)

<details>
<summary><b>cfhal</b> - project: <b>cardano_node_master</b> - repo: <b>cardano-foundation/cardano-node-antithesis</b> — 🟢 Healthy functionally: no consensus failures in 28 runs; freshness noise cleared mid-week; two minor real bugs (9/28 clean)</summary>

**What's happening:** 9/28 runs clean; 15 runs failed only the image-freshness check (Nix epoch timestamps + one stale config image — cleared mid-week once that image was rebuilt); one run exposed the known cardano-node shutdown-during-startup exit bug (2 occurrences total); one run had the asteria/tx-generator utxo-indexer permanently unable to reconnect to relay1 for ~4 hours; 4 runs had Antithesis platform issues and 1 incomplete run has no retrievable root cause. The chain kept extending under faults in every run inspected.

**🟥 Real (CI/build hygiene) — `Recent software version provided` failed in 15 runs: Nix images are timestamped 1970, so freshness hinges on a single image** *(carry-over from W35/W36, improved: 23/23 → 15/28, and cleared after ~09-10)*

- **Explanation:** The property passes if at least one container was created within the threshold. All Nix-built images (`asteria-game`, `sidecar`, `tracer-sidecar`, `tx-generator`) report the Unix epoch (`days_old: 20706` — `pkgs.dockerTools.buildImage` default), and the upstream `cardano-node` images are 446–1078 days old by design (mixed-version matrix). That leaves `cardano-moog-config` as the only image with a real timestamp; when it aged past ~12 days on 09-07 the property failed on every run, and it cleared once that image was rebuilt (~09-10/11 — the most recent runs no longer fail it).
- **Evidence** (verbatim counterexamples):
  ```
  {"container":"cardano-moog-config","container_age":{"absolute_time_interval":"16d 5h 55m 6s"},"days_old":16}
  {"container":"asteria-game","container_age":{"absolute_time_interval":"20706d 13h 22m 8s"},"days_old":20706}
  {"container":"tx-generator","container_age":{"absolute_time_interval":"20706d 13h 22m 8s"},"days_old":20706}
  {"container":"cardano-node","container_age":{"absolute_time_interval":"446d 6h 31m 58s"},"days_old":446}
  ```
- **Pointer for `cfhal`:** Stamp real creation times on the Nix-built images so daily CI rebuilds register as fresh (one-line fix per image — see Suggested fix); until then this property re-fails every time the moog-config image ages past the threshold.
- **Runs:** `c8bbe6db767d42629fb77827df8d2f3d-60-7`, `fa89316f63358e824009a023461a79ac-60-7`, `779ef826bb3b5f3846d85dcddc99d6b7-60-7`, `f6abe4489efc74f8d29eb0a80f1ffeab-60-7`, `d5f6be6e2405a88d8e00978e0b794619-60-7`, `7599ed645147287ba6690d74e4113653-60-7`, `db4bca1add31fe19e698f8908c8d4fd5-60-7`, `80b47a5d3f2edb5cec2307fbdc76ce3f-60-7`, `c68f5cfa4a72af1cc77e04420768c638-60-7`, `aa0f9fa9535cd7c280b67c33986f8c0c-60-7`, `bfea530b71b2c81eafc3c360ff0fe26a-60-7`, `0c75fa15039e1ec1abc58a01879c504a-60-7`, `d69a8580d283ce1f90df5487341d3bac-60-7`, `e42bb2a0f5f755977aa874789d040e9b-60-7`, `b3561028157b12d6daa1c6f4e881972a-60-7`

**🟥 Real (minor cardano-node bug) — node exits 1 via `Generic parse exception: ExitSuccess` when a stop fault lands during startup** *(carry-over from W36, same signature; both occurrences on one image digest)*

- **Explanation:** A node container that had just restarted received a graceful `stop` fault while still in its startup/config phase; cardano-node's shutdown `ExitSuccess` was swallowed by the config-parse exception wrapper and re-raised as a bogus parse error with exit code 1, tripping the unexpected-container-exit property. Both occurrences are on the same digest (`45857be8…`, the p3/relay2 pin in the four-version matrix); the other three digests never did this. Operationally benign (`restart: always` recovers, chain unaffected) but a genuine wrong-exit-status defect.
- **Evidence** (run `0ae1e6b4836f9ce8617b393b53b80ddb-60-7`, relay2; identical signature on p3 in the second run):
  ```
  [relay2] cardano-node run --config /configs/configs/config.json --topology /configs/configs/topology.json ...
  [relay2] OtherParseException ExitSuccess
  [relay2] cardano-node: Generic parse exception:
  [relay2] ExitSuccess
  containers_meta: {name: relay2, container_exit_code: 1, event: died,
    image: ghcr.io/intersectmbo/cardano-node@sha256:45857be8d86b314a05cd46d310b74b24e5f5870469f90c6464994a7f78142271}
  fault_injector: {fault: {affected_nodes: [relay2], name: stop, type: node}}
  ```
- **Pointer for `cfhal`:** File upstream against the cardano-node build behind digest `45857be8…`; reproducer is "SIGTERM during the config/startup phase should exit 0, not 1".
- **Runs:** `0ae1e6b4836f9ce8617b393b53b80ddb-60-7`, `aa0f9fa9535cd7c280b67c33986f8c0c-60-7`

**🟥 Real (workload) — utxo-indexer never reconnects to relay1 after the first node fault; all asteria commands fail for the remaining ~4 hours (3 properties, one root cause)**

- **Explanation:** The utxo-indexer (entrypoint of both `asteria-game` and `tx-generator`) lost its connection to relay1's `/state/node.socket` at the first stop fault (~vtime 60) and never reconnected for the rest of the run — even though relay1 restarted cleanly ~every 10 minutes all run (172 healthy lifecycle events) and the chain kept extending. The reconnect supervisor's backoff grows unboundedly (~29 s × attempt; waits of 80–160 minutes by run end) and every attempt got ECONNREFUSED. With the indexer never ready, every asteria composer command hung and was killed at the composer's ~50 s cap with rc=1 — 78 counterexamples across `parallel_driver_asteria_player.sh` (48), `anytime_asteria_admin_singleton.sh` (20), `serial_driver_asteria_bootstrap.sh` (10). Classified real (not transient) because it never recovered across dozens of fault-free windows in which relay1 was demonstrably up. The tx-generator's indexer suffered the identical outage in the same run, but its scripts absorb errors — so transaction pressure was silently near-zero for ~4 hours while all tx-generator properties showed green.
- **Evidence** (run `db442be7ee2b116a79430f927788b3d0-60-7`):
  ```
  [asteria-game] INFO indexer event=disconnected reason=Network.Socket.connect: <socket: 25>: does not exist (Connection refused)
  [asteria-game] INFO indexer event=reconnecting attempt=167 waitMs=4855346
  [asteria-game] INFO indexer event=reconnecting attempt=328 waitMs=9685346
  [antithesis_test_composer] Exception while running command: timed out
  [asteria-game/parallel_driver_asteria_player.sh] Error: Os { code: 32, kind: BrokenPipe, message: "Broken pipe" }
  finished: command=asteria-game/parallel_driver_asteria_player.sh command_return_code=1 command_runtime=52.79
  ```
- **Pointer for `cfhal`:** Treat as a bug in the upstream utxo-indexer reconnect supervisor (cap the backoff, re-dial the current socket path per attempt) — see Suggested fix; also consider a "sometimes: indexer reconnected after fault" assertion so a silent outage like the tx-generator's is visible instead of absorbed.
- **Run:** `db442be7ee2b116a79430f927788b3d0-60-7`

**🟦 Antithesis — `No Antithesis errors` failed in 4 runs.** `23ba0fc2c9e215c51e35e4120644974c-60-7`, `aa0f9fa9535cd7c280b67c33986f8c0c-60-7`, `b3561028157b12d6daa1c6f4e881972a-60-7`, `db442be7ee2b116a79430f927788b3d0-60-7`

**🟦 Antithesis — session-phase failure (incomplete run, root cause not retrievable).** `f6b749e78acbda765a2dba2d0f4be0c5-60-7`

<details>
<summary><b>Suggested fix</b> (code paths in <code>cardano-foundation/cardano-node-antithesis</code>)</summary>

**Image freshness:** in each of `components/asteria-game/nix/docker-image.nix`, `components/tx-generator/nix/docker-image.nix`, `components/sidecar/nix/docker-image.nix`, `components/tracer-sidecar/nix/docker-image.nix`, `components/asteria-stub/nix/docker-image.nix`, `components/adversary/nix/docker-image.nix` — add `created = "now";` to the `pkgs.dockerTools.buildImage { ... }` call. `buildImage` defaults `created` to the Unix epoch for reproducibility (hence `days_old: 20706`); `created = "now"` trades bit-reproducibility of the image tarball for an honest freshness signal, so the daily CI rebuild satisfies the property regardless of the moog-config image's age.

**utxo-indexer reconnect:** the indexer binary comes from the `cardano-node-clients` flake input pinned at commit `428313dec43ca213a383c092d5fe8dc1b0cb4ab4` ("supervisor + exponential-backoff reconnect") in `components/asteria-game/flake.nix`; the same stack is pinned in `components/tx-generator/flake.nix`. Upstream fix: cap the reconnect backoff (observed `waitMs` grows ~29 s per attempt without bound) and ensure each attempt re-dials the current socket path. In-repo mitigation available today: in `components/asteria-game/nix/docker-image.nix` (and the tx-generator equivalent), wrap the `Entrypoint` in a small supervisor that restarts `utxo-indexer` if it hasn't reported ready for N minutes — RocksDB persistence at `/idx-db` already makes restarts cheap.

**cardano-node exit-1 on shutdown-during-startup:** not fixable in this repo — the defect is in cardano-node itself. The affected version is the one pinned for `p3` and `relay2` in `testnets/cardano_node_master/docker-compose.yaml` (digest `sha256:45857be8d86b314a05cd46d310b74b24e5f5870469f90c6464994a7f78142271`). File upstream with the `Generic parse exception: ExitSuccess` signature; bump those two pins once a fixed build exists. Accepting exit code 1 for these services would also mask real crashes — not recommended.

</details>

</details>

<details>
<summary><b>cfhal</b> - project: <b>cardano_node_provenance_241</b> - repo: <b>cardano-foundation/cardano-node-antithesis</b> — 🟢 Healthy (1/1 clean)</summary>

**What's happening:** The single run this week completed with no failing properties. Nothing to report.

- **Run:** `79b31bf76653cb3d409685c1ed0a6467-60-7`

</details>

<details>
<summary><b>j-gainsec</b> - project: <b>cardano_amaru_miniprotocol_security</b> - repo: <b>cyber-castellum/dwarf</b> — 🔴 Node bugs (amaru SIGSEGV + exit-on-deep-fork) and broken KES workload: campaign produced zero signal (0/3 clean)</summary>

**What's happening:** The test workload itself is broken — its Rust fuzzer client panics with `PermissionDenied` on the very first invocation (zero faults active) and the workload container crash-loops permanently after the first fault-kill, blocking the entire KES campaign in all 3 runs — while underneath that noise, amaru relays die on deep-fork rollbacks, including one genuine SIGSEGV.

**🟥 Real (workload) — fuzzer client panics `PermissionDenied` on every invocation, zero-fault repro; the KES campaign never ran**

- **Explanation:** The driver scripts (`parallel_driver_*.py`, `anytime_*.py`, `eventually_*.py`) invoke a Rust client that panics instantly (rc 101, runtime ~0.004 s) at `client.rs:38` with EACCES. The first failure is the very first invocation of the test phase (vtime 713.7 — no fault active), and every invocation fails for the rest of each run (8k–41k counterexamples per script per run). Consequence: `mixed_kes_driver_invoked`, `mixed_kes_same_mutation_reached_both_victims`, `mixed_kes_both_victims_produced_classifiable_observations`, and `mixed_kes_invalid_header_was_never_adopted` never fired — the KES header-mutation test never ran at all.
- **Evidence:**
  ```
  vtime 713.72  mixed-miniprotocol-security/parallel_driver_fuzz_observe.py (stderr):
    Os { code: 13, kind: PermissionDenied, message: "Permission denied" }
  vtime 742.59  mixed-miniprotocol-security/anytime_containment.py (stderr):
    thread 'main' (111) panicked at client.rs:38:5:
    Os { code: 13, kind: PermissionDenied, message: "Permission denied" }
  command_return_code: "101", command_runtime: "0.003777742385864258"
  ```
- **Pointer for `j-gainsec`:** Fix the permission problem in the `dwarf-kes-workload` image (the Rust client at `client.rs:38` — likely a file/socket it opens, or binary/dir perms under the non-root user the composer runs as), and add `RUST_BACKTRACE=1` so the next run shows the failing path. This one fix clears ~6 failing properties per run.
- **Runs:** `e9dc8b8143abf7152300a1a2ca290096-60-7`, `239fd7d2ad494119b76bea20f1a38460-60-7`, `45500e6525fc1fad21f85f1af2d5ee17-60-7`

**🟥 Real (workload) — `dwarf-sm-workload` is not restart-safe: permanent exit-2 crash loop after the first fault-kill (34k–64k container deaths per run)**

- **Explanation:** Once the fault injector kills the workload container, every restart dies within ~1 ms with exit code 2 and it loops for the remainder of the run (counterexample counts 64385 / 34707 / 40696). This is also the main driver of the output-volume overage below. Likely shares a root cause with the PermissionDenied finding — verify both after one fix.
- **Evidence:**
  ```
  vtime 745.99  fault: {"affected_nodes":["dwarf-sm-workload"],"name":"kill","type":"node"}
  vtime 746.23  dwarf-sm-workload died, container_exit_code: 137
  vtime 753.3126  dwarf-sm-workload died, container_exit_code: 2
  vtime 753.3131  dwarf-sm-workload restart
  vtime 753.3141  dwarf-sm-workload died, container_exit_code: 2   (loop continues)
  ```
- **Pointer for `j-gainsec`:** Make the workload entrypoint idempotent on restart (it exits 2 immediately when re-launched over existing state), or exclude the container from kill faults if it is pure test-harness.
- **Runs:** `e9dc8b8143abf7152300a1a2ca290096-60-7`, `239fd7d2ad494119b76bea20f1a38460-60-7`, `45500e6525fc1fad21f85f1af2d5ee17-60-7`

**🟥 Real (SUT: amaru) — segfault (SIGSEGV) during consensus-failure shutdown: the `ledger` executable dies with signal 11, relay-2 exits 139**

- **Explanation:** relay-2 hit a fork-switch that would roll back past its immutable tip, the `validate_block` stage terminated, and during the resulting shutdown the process corrupted a pthread lock and the `ledger` executable died with signal 11. Whatever the trigger, a segfault is a real defect — a memory-unsafe shutdown path in amaru.
- **Evidence** (run `239fd7d2ad494119b76bea20f1a38460-60-7`):
  ```
  WARN  amaru::consensus: block.apply_failed step="switch_to_fork"
        error="BlockValidationError: attempted to rollback beyond immutable tip..."
  ERROR amaru::setup: lifecycle.consensus_died
  ERROR amaru::cli: error description="consensus stage graph terminated unexpectedly"
  pthread lock: Invalid argument
  vtime 2550.44  processes_terminated_with_signal: { "executable": "ledger", "signal": 11, "pid": 3733 }
  vtime 2556.29  dwarf-control-amaru-relay-2 died, container_exit_code: 139
  ```
- **Pointer for `j-gainsec`:** File against amaru: shutdown after `consensus stage graph terminated unexpectedly` segfaults (`pthread lock: Invalid argument` then SIGSEGV in the ledger thread). The `ledger` crash under "No unexpected crashes" in the same run is this same event.
- **Run:** `239fd7d2ad494119b76bea20f1a38460-60-7`

**🟨 Potential bug — amaru relays exit(1) when a fork switch exceeds the immutable tip (`lifecycle.consensus_died`)**

- **Explanation:** All three runs (`relay-1` ×1/15/2, `relay-2` ×25/1, `sm-amaru-victim` ×12): under network partitions the node is offered a fork whose rollback point is beyond the immutable tip; instead of refusing the fork and continuing on its current chain (cardano-node behavior), amaru's `validate_block` stage terminates, consensus dies, and the whole node exits. Faults were active each time, so the *trigger* is expected — but a node that shuts down permanently on an adversarial deep fork is a potential DoS. Note: in run `e9dc8b81…`, relay-1 died with zero log output for the preceding 100+ vtime — a silent death worth its own look.
- **Evidence:**
  ```
  WARN  amaru::consensus: block.apply_failed step="switch_to_fork"
        error="BlockValidationError: attempted to rollback beyond immutable tip..."
  ERROR amaru::setup: lifecycle.consensus_died
  ERROR amaru::cli: error description="consensus stage graph terminated unexpectedly"
  (relay exits 1)
  ```
- **Pointer for `j-gainsec`:** Confirm with the amaru team whether exit-on-deep-fork is intended; if the node is supposed to stay up on its own chain, this is a real bug — if intended, add these exit codes to the expected-exits config so the property stops firing.
- **Runs:** `e9dc8b8143abf7152300a1a2ca290096-60-7`, `239fd7d2ad494119b76bea20f1a38460-60-7`, `45500e6525fc1fad21f85f1af2d5ee17-60-7`

**🟨 Potential bug — `cluster fork depth < k` violated in all 3 runs; every examined violation sits directly after sustained full partitions**

- **Explanation:** 9 / 37 / 9 counterexamples, observed by the tracer-sidecar on the cardano hosts via `ChainDB.AddedToCurrentChain`. Every violation examined follows sustained network `Stopped` clogs (full partitions of relays+victims) plus node kills — in a 4–5 node testnet a partition outlasting k blocks legitimately produces a >k fork on heal. Notably the KES attack driver never ran in these runs, so these forks were not caused by adopted invalid headers.
- **Evidence** (run `239fd7d2ad494119b76bea20f1a38460-60-7`):
  ```
  vtime 3245–3300  fault: clog {"disruption_type":"Stopped"} affecting amaru-relay-1/2, sm-*-victim (repeated)
  vtime 3310.30    antithesis_assert always condition=false id="cluster fork depth < k"
                   details: host="p1" ns="ChainDB.AddBlockEvent.AddedToCurrentChain" blockNo=1277 newtip=...@6590
  ```
- **Pointer for `j-gainsec`:** Check whether any violation occurs with no partition inside the preceding k-block window, or cap partition duration below k blocks; if violations persist without partitions, promote to a real chain-safety bug.
- **Runs:** `e9dc8b8143abf7152300a1a2ca290096-60-7`, `239fd7d2ad494119b76bea20f1a38460-60-7`, `45500e6525fc1fad21f85f1af2d5ee17-60-7`

**🟨 Potential bug — `mixed_sm_illegal_sessions_contained`: 1245 failures, inconclusive differential while one victim is fault-killed**

- **Explanation:** The miniprotocol observer's always-assert (`/workload/miniprotocol_observer.py:412`, `emit_assertions`) fails in the `parallel-driver` phase, yet its own details show the prefault differential fully matched; the visible anomaly is asymmetric post-setup session counts between the two victims, and the failures fire while node-kill faults are hitting the cardano victim (p2 killed at the same vtime as the sampled counterexample).
- **Evidence:**
  ```
  antithesis_assert always condition=false id="mixed_sm_illegal_sessions_contained"
  details: {"phase":"parallel-driver","post_setup_counts":{"amaru":61,"cardano":159},
            "prefault":{"matched":true,"complete_coverage":true,"missing_cells":[],
                        "left_count":329,"right_count":95}, "seed":"0x20260907"}
  vtime 707.48  dwarf-control-p2 (cardano-node) killed by fault, exit 137
  ```
- **Pointer for `j-gainsec`:** Make the observer tolerate a fault-killed victim (or gate on victim liveness), then rerun; if it still fails with both victims up, treat as a real containment divergence between amaru and cardano-node.
- **Run:** `e9dc8b8143abf7152300a1a2ca290096-60-7`

**🟨 Potential bug — customer output volume 12–15 GB per run (260–340 MB/h)**

- **Explanation:** Two sources: the `dwarf-sm-workload` crash loop above, and amaru relays logging at DEBUG level to stderr (`amaru_pure_stage` per-effect tracing).
- **Pointer for `j-gainsec`:** Raise the amaru log level to INFO in the compose config; the crash-loop fix removes the rest.
- **Runs:** `e9dc8b8143abf7152300a1a2ca290096-60-7`, `239fd7d2ad494119b76bea20f1a38460-60-7`, `45500e6525fc1fad21f85f1af2d5ee17-60-7`

**🟦 Antithesis — `No Antithesis errors` failed in 3 runs.** `e9dc8b8143abf7152300a1a2ca290096-60-7`, `239fd7d2ad494119b76bea20f1a38460-60-7`, `45500e6525fc1fad21f85f1af2d5ee17-60-7`

**Cross-cutting (fix once):** (1) the workload-image permission bug causes the PermissionDenied panics, all four "Commands finish with zero exit code" property groups, all four never-reached `mixed_kes_*` properties, probably the exit-2 crash loop, and most of the output-volume overage — until it's fixed the KES-security campaign produces zero signal. (2) amaru's deep-fork handling links three findings: forks form under partition (`cluster fork depth < k`), amaru exits when asked to roll back past the immutable tip (relay exit-1s), and the SIGSEGV happens *during* that exit path — one amaru-side investigation of `switch_to_fork` → `consensus_died` covers all three.

</details>

<details>
<summary><b>saratomaz</b> - project: <b>cardano_node_governance</b> - repo: <b>input-output-hk/cardano-node-tests-antithesis</b> — 🟠 Setup issues: BLS key typo + Dijkstra genesis schema drift killed 3 runs; two 🟨 to confirm (3/7 clean)</summary>

**What's happening:** 3 of 7 runs died at container setup from config/key-format drift against the new Leios/Dijkstra-era node image (two distinct causes); 3 runs were fully clean; the one failing completed run shows a single fork-depth blip under active network faults plus a governance-vote workload that never accumulates more than one vote per proposal. Clean runs: `a7607f872c05b1ad619a87ce64465f80-60-7`, `ea7b1684086c8029b1bab6cd2af7a322-60-7`, `d58e3308eb22903e6b99580be8c11c7b-60-7`.

**🟥 Real (setup) — BLS signing key rejected: TextEnvelope type-string typo crash-loops every pool node**

- **Explanation:** All block producers (p1, p2, p3) exit code 1 immediately and forever at startup: the node expects the BLS key type `…Minimal-Signature-Size` but `/configs/keys/bls.skey` was written with the misspelled type `…Mininimal-Signature-Size`. The environment never comes up — one side of the toolchain carries the "Mininimal" typo and the other has the fix.
- **Evidence:**
  ```
  [p1 stderr] CardanoProtocolInstantiationError (CardanoProtocolInstantiationPraosLeaderCredentialsError
    (FileError (FileError "/configs/keys/bls.skey"
      (TextEnvelopeTypeError [TextEnvelopeType "BlsSigningKey_bls12-381-BLS-Signature-Minimal-Signature-Size"]
                              (TextEnvelopeType "BlsSigningKey_bls12-381-BLS-Signature-Mininimal-Signature-Size")))))
  [containers_meta] name: p1, container_exit_code: 1, event: died → restart (loops for p1/p2/p3)
  ```
- **Pointer for `saratomaz`:** Regenerate `bls.skey` with a cardano-cli built from the same commit as the node image, or patch the `type` field in the key's TextEnvelope.
- **Runs:** `34bde6804485cbf59b4bef838a5e5ca3-60-7`, `4c61f6b7822732a9beb2f4ea3a2da038-60-7`

**🟥 Real (setup) — Dijkstra genesis file out of schema: missing `minPoolMargin`, every node crash-loops**

- **Explanation:** Every node (p1, p2, p3, relay1) crash-loops parsing the Dijkstra genesis; the run never got past setup. The checked-in genesis predates the node build's Dijkstra schema.
- **Evidence:**
  ```
  [p2 stderr] CardanoProtocolInstantiationError (CardanoProtocolInstantiationDijkstraGenesisReadError
    (GenesisDecodeError "/configs/configs/dijkstra-genesis.json" "Error in $: key \"minPoolMargin\" not found"))
  ```
- **Pointer for `saratomaz`:** Regenerate `dijkstra-genesis.json` (add `minPoolMargin`) to match the genesis schema of the node build in the image. Both setup failures are artifact drift against a fast-moving node image — regenerating keys + genesis with a toolchain pinned to the node image commit prevents both classes.
- **Run:** `2d144faf447c241f142fa70e0d47014a-60-7`

**🟨 Potential bug — `cluster fork depth < k` violated once, immediately after a burst of network-clog faults**

- **Explanation:** A single chain event (host p2, slot 34628, block 1941) tripped the fork-depth invariant, accounting for both counterexamples (two adjacent moments of the same event). The moment log shows repeated `clog/Jammed` faults on `p3.example` in the seconds before — a transient dip under partition, not a persistent divergence; p2 kept extending its chain right afterward.
- **Evidence:**
  ```
  antithesis_assert: always, condition=false, id="cluster fork depth < k"
  details: host=p2, ns=ChainDB.AddBlockEvent.AddedToCurrentChain
    newtip=ca3c4588f52fc895119586776e4ed65ce4e5e1954a5741f89a8ed990623d0a0f@34628, blockNo=1941
  preceding faults: {"name":"clog","type":"network","affected_nodes":["p3.example"],
    "details":{"disruption_type":"Jammed"}} ... repeated clog/restore at vtime 6933–6945.8; violation at 6945.9
  ```
- **Pointer for `saratomaz`:** Confirm or clear by checking whether the divergence actually reached the configured `securityParam` k and whether nodes re-converged after the clog cleared; if it reproduces with zero faults active or nodes stay on divergent chains ≥ k after restore, promote to a real node bug.
- **Run:** `b56413ddde0bc78f9ba556de7b7341c3-60-7`

**🟨 Potential bug — pparam-update votes never accumulate: one root cause fails two Sometimes properties**

- **Explanation:** `pparam_update_voted_by_all_roles` and `pparam_update_majority_reached` never came true across the run — 139 counterexamples each, at the same moments. Every counterexample shows exactly **one** role's vote recorded and a tally of `total:1` against `majority:7`. Vote submission itself works (`vote_pparam_update_exits_zero` and `pparam_update_vote_recorded_cc` pass), so the mechanism fails at accumulation, not submission.
- **Evidence:**
  ```
  id="pparam_update_voted_by_all_roles"  condition=false  details={"cc":1,"drep":0,"spo":0}
  id="pparam_update_majority_reached"    condition=false  details={"majority":7,"total":1}
  same branch, moments earlier: pparam_update_vote_submitted (hit), pparam_update_vote_recorded_cc (true),
    vote_pparam_update_exits_zero (true)
  ```
- **Pointer for `saratomaz`:** Decide which side is wrong — if the workload is meant to submit CC + DRep + SPO votes on the *same* action per invocation, DRep/SPO submissions are silently not landing (check the gov-state tally for the action id after each role votes); if the script intentionally votes one role at a time, the Sometimes properties can never pass because actions don't collect 7 votes before the next action is created — a workload design gap in the test, not the node.
- **Run:** `b56413ddde0bc78f9ba556de7b7341c3-60-7`

</details>

<details>
<summary><b>wolf31o2</b> - project: <b>dingo-praos</b> - repo: <b>blinklabs-io/dingo</b> — 🔴 Fully blocked: configurator incompatible with cardano-cli 11.0.0 (0/11 clean, 11 incomplete)</summary>

**What's happening:** All 11 runs this week died at environment setup with one identical root cause — the `configurator` container's testnet-generation script calls a top-level `cardano-cli stake-address` command that cardano-cli 11.0.0 no longer accepts, so the container exits 1 and `docker-compose up` fails before any node starts. Verified directly on 4 runs (newest, middle, oldest, and the one vtime outlier); byte-for-byte identical, no run differed. Zero test time obtained since 2026-09-09.

**🟥 Real (setup) — configurator incompatible with cardano-cli 11.0.0: `stake-address` is no longer a top-level subcommand**

- **Explanation:** The testnet configurator generates pool/utxo keys successfully, then invokes `cardano-cli stake-address …` while copying delegation keys. cardano-cli 11.0.0 rejects `stake-address` as a top-level argument (it now lives under an era prefix such as `conway`/`latest`), so the generated `stake.vkey` is empty/invalid, validation fails, the configurator exits 1, and compose setup aborts — hence "Container setup failure" on every run. No Antithesis error codes or platform binaries appear anywhere in the moment logs.
- **Evidence:**
  ```
  INFO: Using: cardano-cli 11.0.0
  INFO: Using: cardano-node 11.0.
  copying utxo keys to /configs/utxo-keys
  Invalid argument `stake-address'

  Usage: cardano-cli ( address | key | node | ... | conway | latest | ... )
  generated delegation stake verification key is invalid: /tmp/testnet/pools/1/keys/stake.vkey
   Container antithesis-configurator-1  service "configurator" didn't complete successfully: exit 1
  Error: executing .../docker-compose -f /opt/config/docker-compose.yaml up -d: exit status 1
  ```
- **Pointer for `wolf31o2`:** The configurator image was bumped to cardano-cli 11.0.0, which removed the bare `stake-address` command group. Update the generation script to the era-prefixed form (e.g. `cardano-cli latest stake-address …`) or pin the configurator to a cardano-cli version that still accepts the old syntax. Every run since Sep 9 is wasted until this is fixed.
- **Runs:** `fb77c435b62f3acaff89d0b12697f10d-60-7`, `835a3e296a52d42bd4ab0b350c9c3e61-60-7`, `0821c3ae7417d0d87425600cced361b1-60-7`, `60cdb13bd5c96cff4d759764a65cbaa3-60-7`, `c2603d11e6feb1f58659696c238b90aa-60-7`, `81f603499062ccc14f7e8516afb0da3d-60-7`, `11fb0b5b4a0b3688bf2678155e287447-60-7`, `b57082aede2f5dcbaf0a39969a0bc60c-60-7`, `0db842b2745bab2e71f518ddfe47dbf6-60-7`, `c03c39210fb9362b8cbe7d15191b4ace-60-7`, `625cebf17acd2a08bbd663f4e5402ee1-60-7`

</details>

<details>
<summary><b>wolf31o2</b> - project: <b>leios-devnet</b> - repo: <b>input-output-hk/ouroboros-leios</b> — 🔴 Fully blocked: dingo networkMagic 164 collision, 5th consecutive week (0/5 clean, 5 incomplete) — <b>verified fix from W36 still unapplied</b></summary>

**What's happening:** Every run this week (5/5) dies during container setup because `dingo1` refuses to boot — the floating `ghcr.io/blinklabs-io/dingo:main-antithesis` image rejects the devnet's networkMagic 164 as a "network identity conflict" with its Musashi prototype network, so no run ever reaches "setup complete". Identical to W33–W36; nothing changed in the leios repo — the upstream image drifted underneath the tag-only pin. Zero test time obtained in any run.

**🟥 Real (client/SUT) — `dingo1` aborts at startup: networkMagic 164 claimed by both `preview` and the `musashi` prototype** *(carry-over from W33/W34/W35/W36, unfixed — 5th consecutive week; 13 runs burned on this since W33)*

- **Explanation:** The devnet identifies itself with networkMagic 164 while leaving the network *name* unset, which dingo defaults to "preview"; `dingo:main-antithesis` registers a built-in "Musashi" prototype network that also claims magic 164 and deliberately hard-fails on the half-match because Musashi disables consensus and ledger validation. With `dingo1` dead ~200 ms after `serve`, compose setup never completes and every run ends `incomplete` with zero test signal.
- **Evidence** (run `7b8180e9a88b016e212a9460ae3723d7-60-7`; verbatim-identical in `1462bc1b6bd95182651afea216166cad-60-7`, `eb4b3756a64ea848a28b299b610f85ae-60-7`, `8c179432c6ab64ee0f9afcfbabe1967c-60-7`; the fifth run's captured telemetry ends at `Container dingo1 Starting` but fails at the same setup phase and vtime window with no other error):
  ```
  setup   |  Container dingo1  Started
  dingo1  | [entrypoint] Starting dingo serve --logging-level warn
  dingo1  | 2026/09/07 00:53:09 ERROR invalid configuration: network identity conflict:
            network "preview" with networkMagic 164 identifies both the "preview" network
            and the Musashi prototype network (name "musashi", magic 164); the Musashi
            prototype disables consensus and ledger validation and must not be reachable
            from a standard network configuration
  ```
- **Pointer for `wolf31o2`:** The one-line fix verified against dingo source in the [W36 report](Antithesis-Report-2026-W36) is still unapplied — `CARDANO_NETWORK: leios-devnet` in the dingo env blocks (custom unregistered name + magic 164 is dingo's documented "private Musashi mirror" configuration, and it keeps the Musashi consensus/ledger bypasses off). Re-submit one run to confirm dingo1 stays up before queueing more.
- **Runs:** `7b8180e9a88b016e212a9460ae3723d7-60-7`, `8c179432c6ab64ee0f9afcfbabe1967c-60-7`, `eb4b3756a64ea848a28b299b610f85ae-60-7`, `1462bc1b6bd95182651afea216166cad-60-7`, `cd22fe0b77fdc98fb1008f91b4211011-60-7`

<details>
<summary><b>Suggested fix</b> (code paths in <code>input-output-hk/ouroboros-leios</code>; unchanged from W36, root cause re-verified this week)</summary>

The full source-verified analysis is in the [W36 report](Antithesis-Report-2026-W36); it applies unchanged. In brief:

**Option A — recommended:** add `CARDANO_NETWORK: leios-devnet` to the dingo env block in `antithesis/testnets/leios-devnet/docker-compose.yaml` (alongside `CARDANO_NETWORK_MAGIC: '164'`, ~line 212) and in `antithesis/docker-compose.devnet.yaml` (~line 213). A custom (unregistered) name + magic 164 is dingo's documented private-Musashi-mirror configuration; consensus/ledger validation stays on. One env line per file, no genesis churn, no rebuild. **Do not set the name to `musashi`** — a full Musashi identity match switches on the consensus/ledger trust bypasses, which is exactly what fault-injection testing must avoid.

**Option B — quick unblock:** pin the `x-dingo-image` anchor in `antithesis/testnets/leios-devnet/docker-compose.yaml` (~line 29) to an immutable pre-Musashi digest instead of the floating `main-antithesis` tag (the repo never changed — the image did). Downside: stays on a stale dingo.

**Option C — heavyweight:** move the devnet off magic 164 entirely (genesis files, both compose files, both tx-firehose scripts, plus an atomic rebuild of the devnet image) — full file/line list in W36.

</details>

</details>

---

## Antithesis issues (consolidated)

| Project · owner | Issue |
|---|---|
| `cardano-foundation/cardano-node-antithesis` · cfhal | ⚠️ `No Antithesis errors` ×4 · `23ba0fc2c9e215c51e35e4120644974c-60-7`, `aa0f9fa9535cd7c280b67c33986f8c0c-60-7`, `b3561028157b12d6daa1c6f4e881972a-60-7`, `db442be7ee2b116a79430f927788b3d0-60-7` — ⚠️ session-phase failure ×1 · `f6b749e78acbda765a2dba2d0f4be0c5-60-7` |
| `cyber-castellum/dwarf` · j-gainsec | ⚠️ `No Antithesis errors` ×3 · `e9dc8b8143abf7152300a1a2ca290096-60-7`, `239fd7d2ad494119b76bea20f1a38460-60-7`, `45500e6525fc1fad21f85f1af2d5ee17-60-7` |
