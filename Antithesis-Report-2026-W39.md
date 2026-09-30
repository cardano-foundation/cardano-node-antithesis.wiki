# Antithesis platform report — 2026-W39

**Analyzed window:** 2026-09-21 → 2026-09-27 (UTC) · **47 runs** across **6 projects** (all 47 triaged: 35 completed + 12 incomplete; 0 cancelled, 0 in-progress) · tenant `amaru-cardano` · antithesis `v61-11`

Cadence and publish path: [Antithesis-Reports](Antithesis-Reports).

Project-first triage separating **real client/SUT bugs**, **potential bugs**, and **genuine Antithesis-platform faults**. All run IDs are printed in full; no authenticated report URLs (open reports from the tenant UI by run ID).

---

## Projects at a glance


| Project · directory                                                         | Owner     | Runs | Clean | Incomplete | State                                                                                                                                                                                                                                                               |
| ------------------------------------------------------------------------------ | ----------- | -----: | ------: | -----------: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `input-output-hk/ouroboros-leios` · `leios-devnet`                          | wolf31o2  |    7 |     0 |          7 | 🔴 Fully blocked —**new blocker**: dingo removed from the harness (closes the 6-week networkMagic item), but `pool1` (cardano-node `648fc48b`) now exits 1 half a second after start in 6/7 runs and the run script hides its stderr; 7th consecutive blocked week |
| `blinklabs-io/dingo` · `dingo-praos`                                        | wolf31o2  |    5 |     0 |          5 | 🔴 Fully blocked — configurator/`stake-address` break **fixed**; the run now dies one stage later: dingo `p1` exits 1 at startup, only signal is the SDK's `CGO_ENABLED=0` assertion (5/5)                                                                         |
| `cardano-foundation/cardano-node-antithesis` · `cardano_node_master`        | cfhal     |   29 |    11 |          0 | 🟠 Node bug — cluster healthy in all 29 runs; 15 runs fail the image-freshness check again (image rebuilt 09-21, aged out 09-24), the upstream exit-1 bug now hits producers p3/p4 too (6 runs), 1 run had Asteria scripts hang after`relay1` stayed down          |
| `cardano-foundation/cardano-node-antithesis` · `cardano_amaru`              | cfhal     |    2 |     0 |          0 | 🟠 Node bug — amaru 10.11.0 relays exit 1 every time a`pause` fault is released (10× in the one fault-enabled run); `cluster fork depth < k` ×31 is a sidecar measurement artefact, not a fork; 2nd run was a deliberate no-fault control                        |
| `input-output-hk/cardano-node-tests-antithesis` · `cardano_node_governance` | saratomaz |    3 |     2 |          0 | 🟢 Healthy — no crashes, all governance invariants hold; the one`cluster fork depth < k` trip is a confirmed sidecar false positive (dead node's stale tip, k hard-coded to 432)                                                                                   |
| `cardano-foundation/cardano-node-antithesis` · `cardano_node_head`          | cfhal     |    1 |     1 |          0 | 🟢 Healthy — single run, all properties passing                                                                                                                                                                                                                    |

**Legend:** 🟥 **Real** (client/SUT bug or misconfig) · 🟨 **Potential bug** (unconfirmed / transient-under-fault) · 🟦 **Antithesis** (platform fault)

**Busier week: 47 runs (up from 20 in W38), and two long-running blockers were replaced by new ones.** Both wolf31o2 projects fixed the thing the last reports pointed at and immediately hit the next wall: `leios-devnet` dropped dingo entirely (PR #1104) but the new `antithesis-cardano-node-devnet` image's block producers now exit 1 within 0.4 s of starting, deterministically across three image builds, and the reason is in a log file nobody can see. `dingo-praos` got its configurator working with cardano-cli 11.0.0 — and dingo itself now dies at startup with no error text, only the Go SDK's "built without CGO" assertion. Twelve runs, zero test signal, both fixable in a line or two.

**`cardano_node_master` is functionally healthy but 18/29 runs are red, 15 of them only because of the image-freshness property.** The W38 story needs a correction: the moog config image *was* rebuilt on 2026-09-21 at 07:21 UTC (which is why 09-21 → 09-24 were clean), then every later run reused the cached build under a new tag, so it aged past 72 h on 09-24 07:21 and every run since fails. The cardano-node `Generic parse exception: ExitSuccess` exit-1 bug is now confirmed on producers p3/p4 as well as relays, and one instance fired with no `stop` fault at all — a bare restart 16 s after a `kill` was enough.

**The `cluster fork depth < k` mystery is solved, in both projects that carry the tracer-sidecar.** The sidecar hard-codes `k = 432` (mainnet) regardless of the testnet's `securityParam` (150 for governance, 20 for amaru), and computes depth as `max(tip length) − common-ancestor length` over every host's *last-ever* tip. A host that is dead, paused, or simply behind on the same chain therefore registers its lag as "fork depth", and the `always` fires when the live chain grows 432 blocks past it. Every counterexample this week (31 in amaru, 3 in governance) shows all live hosts adopting the *same* block hash. No fork was observed anywhere.

**`cardano_amaru` is back after a quiet W38 with a real amaru bug pinned to its trigger.** amaru 10.11.0 relays crash deterministically on the release of a `pause` fault: the first `accept()` after SIGCONT returns `not connected`, amaru restarts its listener, the re-bind fails with `EADDRINUSE`, and the whole consensus stage graph exits 1. Same signature as the W36 dwarf finding, now with the trigger identified. A no-fault control run the next day passed 36/37 properties, which confirms the crash is fault-triggered but not fault-caused.

**Antithesis platform faults:** a guest-level `systemd-journald` SIGABRT in 3 `cardano_node_master` runs (1 of them also tripping `No Antithesis errors`).

---

## Per-project detail (by owner)

<details>
<summary><b>cfhal</b> - project: <b>cardano_node_master</b> - repo: <b>cardano-foundation/cardano-node-antithesis</b> — 🟠 Node bug: cluster healthy in 29/29, 11 clean; freshness property back to failing (15), exit-1 bug now on producers (6), Asteria scripts hung after relay1 stayed down (1)</summary>

**What's happening:** 11/29 runs clean, but every consensus and liveness property passed in all 29 runs: `cluster fork depth < k` held, tx generation kept growing, Asteria state stayed consistent, no node crashes. The SUT digests were identical all week (only the repo commit moved, `b8a7c1d4…` → `da571bfc…` by 09-27). 15 runs fail the image-freshness check (all runs from 09-24 07:28 onward); 6 runs show the known cardano-node wrong-exit-status bug, now on producers p3/p4 as well; 1 run had the Asteria workload scripts time out after `relay1` died and was never restarted; 3 runs have a guest-level `systemd-journald` abort. Without the freshness property the week would read 20/29 clean.

**🟥 Real (CI/build hygiene) — `Recent software version provided` failed in 15/29 runs: the moog config image was rebuilt 2026-09-21 07:21 UTC, then cache-hit under new tags until it aged out on 09-24 07:21** *(carry-over from W35–W38; W38's "never rebuilt since 09-10" is superseded)*

- **Explanation:** The property fails only when **none** of the containers were created in the past 72 h. The only container with a live timestamp is `cardano-moog-config`, the per-run config image the moog agent pushes under a fresh tag (`cardano-moog-config:<testRunId>`). Back-computing from three runs at opposite ends of the week gives the **same build instant, 2026-09-21T07:21:05Z** (±2 s) — 65 s before the first run of the week. Every later run got a new tag from a cached build, so `Created` never moved even after the commit changed on 09-27. 72 h were crossed at 2026-09-24T07:21:05Z: the last passing run was at 01:33 that morning, the first failing run 7½ min after the threshold. The other images are 19 d (`tracer-sidecar`, `tx-generator`, built 09-08), 160 d (`configurator`, `log-tailer`), 456–1095 d (pinned upstream `cardano-node`/`cardano-tracer`) and Unix-epoch (`asteria-game:bf48615`, `sidecar:1ff6913` — tags built before the repo's source-time timestamp fix landed on 09-08). Clean-by-date: 09-21 4 of 5 · 09-22 3 of 4 · 09-23 3 of 4 · 09-24 1 of 4 (only the 01:33 run) · 09-25 → 09-27 0 of 12.
- **Evidence** (run `87dd6fd37e2dfa9929ad5eeac4d4a5d6-61-11`, created 2026-09-27T19:22:12Z, all counterexamples, verbatim):
  ```
  {"container":"cardano-moog-config","container_age":{"absolute_time_interval":"6d 12h 1m 7s"},"days_old":6}      → built 2026-09-21T07:21:05Z
  {"container":"tracer-sidecar","container_age":{"absolute_time_interval":"19d 8h 29m 47s"},"days_old":19}
  {"container":"tx-generator","container_age":{"absolute_time_interval":"19d 8h 29m 47s"},"days_old":19}
  {"container":"configurator","container_age":{"absolute_time_interval":"160d 1h 31m 30s"},"days_old":160}
  {"container":"log-tailer","container_age":{"absolute_time_interval":"160d 2h 32m 38s"},"days_old":160}
  {"container":"cardano-tracer","container_age":{"absolute_time_interval":"456d 17h 25m 9s"},"days_old":456}
  {"container":"cardano-node","container_age":{"absolute_time_interval":"463d 12h 32m 1s"},"days_old":463}   (×3)
  {"container":"cardano-node","container_age":{"absolute_time_interval":"1095d 6h 30m 29s"},"days_old":1095}
  {"container":"asteria-game","container_age":{"absolute_time_interval":"20723d 19h 22m 11s"},"days_old":20723}
  {"container":"sidecar","container_age":{"absolute_time_interval":"20723d 19h 22m 11s"},"days_old":20723}
  --- first failing run fb500c6bca0c8c007816955d5524973a-61-11 (created 2026-09-24T07:28:39Z) ---
  {"container":"cardano-moog-config","container_age":{"absolute_time_interval":"3d 0h 7m 34s"},"days_old":3}    → same build instant
  --- run parameters: a different config-image tag every run, same creation time ---
  config_image: …/cardano-moog-config:faf6f77ebc (09-21) · :b1ab74fb73 (09-24) · :296bd76777 (09-27)
  ```
- **Pointer for `cfhal`:** The property needs **one** container built inside 72 h. The moog-side config-image build is cache-hitting (new tag, same `Created`), so it does not count. Note that the repo's own images cannot fill the gap either: since fix #241 (commit `36756d0`, 09-08) every Nix image stamps `created` from the flake's `lastModifiedDate` — reproducible source time, deliberately not wall-clock — so a rebuild with unchanged sources yields the identical timestamp, and a nightly build would not move it. That leaves two real options: make the moog config-image build impure (`--no-cache` or a build-date layer), or accept that this property is red whenever no component source changed in the last 3 days. Separately, re-pin `asteria-game` and `sidecar` in the master compose to post-#241 builds so they stop reporting 1970 (see Suggested fix).
- **Runs:** `fb500c6bca0c8c007816955d5524973a-61-11`, `289e320cfcbecff4c9089057f3fe793d-61-11`, `3f545c0decdca6bafc5211a26ae649b7-61-11`, `4e6823faf7d03fdf238105e1be544c38-61-11`, `84ad6fe4baf52769c7f2370648e888a7-61-11`, `1d53d40b350c5f5f0f6573b9fef92f78-61-11`, `38dde7856e7f996fc877543fa733d848-61-11`, `9933c8477ba5527bb75db6e0c3f93eec-61-11`, `1775afab43c45eeeabdcd3943b30ccb9-61-11`, `9c8c2e979e1f55ffa51bfa0cbf40ca28-61-11`, `94b19f7691d44260955ff5cb4a64cd98-61-11`, `b8951052b668686bfaadea4cd59fd324-61-11`, `54b84955a672a3d7cd41b93090d20023-61-11`, `0abd9dbb5eee9b3798807433771a6d4f-61-11`, `87dd6fd37e2dfa9929ad5eeac4d4a5d6-61-11`

**🟥 Real (minor cardano-node bug) — node exits 1 via `Generic parse exception: ExitSuccess` on a restart during startup — now reproduced on producers p3/p4, and once with no `stop` fault at all** *(carry-over from W36–W38; broadened)*

- **Explanation:** Six runs, six events, one per run. Each is a cardano-node container that had just (re)started, printed `Node configuration: …`, and within 0.1–2.5 s died with exit 1 after `OtherParseException ExitSuccess / cardano-node: Generic parse exception:`. In 5 of 6 events a fault-injector `stop` (SIGTERM) on that container is logged within 0.3 s of the death — the SIGTERM-during-config-parse race from W36–W38. The 6th (run `9933c847…`, p3) has **no `stop` fault** in the 20 s before the death: p3 was `kill`ed (exit 137), restarted 16 s later and died with the same message 2.7 s into startup. All six are on the same two digests as before, `45857be8…` (p3, relay2) and `007da778…` (p4, relay3); p1/p2/relay1 (`5ae211f9…`, `c3cbc5aa…`) went through hundreds of kill/stop cycles without ever exiting 1. W38 noted producers "never exhibited the exit" — that is now disproved; it is a property of those two builds, not of the relay role. Recovery was clean in every case; no consensus impact.
- **Evidence** (run `4e6823faf7d03fdf238105e1be544c38-61-11`, container p3, verbatim; and the no-`stop` instance from run `9933c8477ba5527bb75db6e0c3f93eec-61-11`):
  ```
  293.4234  fault_injector  {"affected_nodes":["p3"],"max_duration":9.5957,"name":"stop","type":"node"}
  293.7509  containers_meta  died p3 exit 0                                   <- graceful stop, OK
  303.3156  p3  Running cardano node ...
  303.4546  p3  Node configuration: NodeConfiguration {ncSocketConfig = ...
  303.4546  p3  OtherParseException ExitSuccess
  303.4546  p3  cardano-node: Generic parse exception:
  303.4563  p3  ExitSuccess
  303.5029  fault_injector  {"affected_nodes":["p3"],"max_duration":8.2174,"name":"stop","type":"node"}   <- second stop mid-startup
  303.7234  containers_meta  died p3 exit 1   image=ghcr.io/intersectmbo/cardano-node@sha256:45857be8d86b314a05cd46d310b74b24e5f5870469f90c6464994a7f78142271
  --- run 9933c847…, p3: no stop fault in [4400, 4419] ---
  4399.7415 fault_injector  {"affected_nodes":["p3"],"name":"kill","type":"node"}
  4399.9485 containers_meta  died p3 exit 137
  4415.7525 containers_meta  init/start p3
  4418.0822 p3  Node configuration: NodeConfiguration {...
  4418.1944 p3  OtherParseException ExitSuccess
  4418.1944 p3  cardano-node: Generic parse exception:
  4418.4733 containers_meta  died p3 exit 1
  ```

  | run                                      | container | digest       | died (vtime) | nearest`stop` on it                          |
  | ------------------------------------------ | ----------- | -------------- | -------------- | ---------------------------------------------- |
  | `0180af3f4aa3128373a9b63ffd026fd9-61-11` | relay2    | `45857be8…` | 4350.50      | 4350.32                                      |
  | `e84fafaa29efea04ac9c34da00a84470-61-11` | relay3    | `007da778…` | 2451.75      | 2451.57                                      |
  | `4e6823faf7d03fdf238105e1be544c38-61-11` | p3        | `45857be8…` | 303.72       | 303.50                                       |
  | `84ad6fe4baf52769c7f2370648e888a7-61-11` | relay3    | `007da778…` | 1291.75      | 1291.67                                      |
  | `1d53d40b350c5f5f0f6573b9fef92f78-61-11` | p4        | `007da778…` | 869.21       | 869.24                                       |
  | `9933c8477ba5527bb75db6e0c3f93eec-61-11` | p3        | `45857be8…` | 4418.47      | **none** (`kill` 4399.74 → restart 4415.75) |
- **Pointer for `cfhal`:** Same upstream `IntersectMBO/cardano-node` defect as W36–W38 (shutdown `ExitSuccess` swallowed by the parse-exception wrapper → exit 1). Add to the upstream report that (a) producers are affected too and (b) one event had no SIGTERM logged — a bare restart 16 s after SIGKILL reproduced it, which points at something in the startup path itself rather than purely a signal race. Nothing to change in this repo unless you bump the two pins once upstream ships a fix.
- **Runs:** the six in the table above.

**🟨 Potential bug — Asteria composer scripts hit the composer timeout with empty output after `relay1` died at t≈353 s and was never restarted; both indexers reconnected in vain for 85 min** *(new)*

- **Explanation:** In run `1775afab…`, `relay1` exited with code 0 at vtime 353.11 with **no fault targeting it** (its last fault was a `stop` at 88.34, followed by a normal restart). This time podman's `cleanup` came 68 s late, the fault injector then issued `stop relay1` against the already-dead container, and relay1 never came back for the remaining ~85 min. Both workloads hang off relay1's node socket via the shared `relay1-state` volume, so from 373 s on the `utxo-indexer` in `asteria-game` and in `tx-generator` logged `Connection refused` every ~30 s to the end of the run (attempt 171 at 5410 s, reconnect `waitMs` growing by 30 000 per attempt, unbounded). The Asteria composer commands kept returning 0 (fast-failing binaries) until 1370 s; after that `asteria-game` emitted no SDK event at all, and the only four Asteria commands that finished did so with rc=1 after the composer's own ~25 s timeout, with **empty stdout/stderr** — the scripts' `timeout --kill-after=2` guards never fired and the wrapped binary never reached its first SDK emit, so the hang is before the binary (exec into the container, or a process blocked on the orphaned volume). The same "relay1 dies → never restarts" pattern occurred in `54b84955…` (exit 0 at 1025 s, no fault) and `1d53d40b…` (after a `kill` at 166 s) without tripping a property — the workloads idled for hours unnoticed. In the other runs inspected relay1 went through 30–60 die/restart cycles normally.
- **Evidence** (run `1775afab43c45eeeabdcd3943b30ccb9-61-11`, verbatim):
  ```
  # relay1 lifecycle (containers_meta)
   88.3365 fault_injector {"affected_nodes":["relay1"],"max_duration":11.54,"name":"stop","type":"node"}
   88.5065 died relay1 exit 0 → 88.5110 cleanup → 102.2513 init/start                       <- normal cycle
  350.9837 fault_injector {"affected_nodes":["p4"],"name":"kill"}                              <- no relay1 fault in [90, 422]
  353.1129 died relay1 exit 0
  421.0178 cleanup relay1                                                                      <- 68 s later
  422.0369 fault_injector {"affected_nodes":["relay1"],"max_duration":11.75,"name":"stop","type":"node"}   <- stop on a dead container
          (no further relay1 init/start/died event through end of log, 5421 s)
  # workloads starve
  373.1977 asteria-game  INFO indexer event=disconnected reason=Network.Socket.connect: <socket: 24>: does not exist (Connection refused)
  376.8447 tx-generator  INFO indexer event=disconnected reason=Network.Socket.connect: <socket: 13>: does not exist (Connection refused)
  5410.3676 asteria-game INFO indexer event=reconnecting attempt=171 waitMs=4962843
  # composer
  1966.6805 antithesis_test_composer task_status=started  command=asteria-game/anytime_asteria_admin_singleton.sh
  1992.2841 antithesis_test_composer Exception while running command: timed out
  2024.9807 antithesis_test_composer task_status=finished command=asteria-game/anytime_asteria_admin_singleton.sh command_return_code=1 command_runtime=58.30 additional_stdout="" additional_stderr=""
  4827.3658 … timed out → 4856.0834 finished parallel_driver_asteria_player.sh rc=1 runtime=59.51
  5389.6078 … timed out → 5421.2664 finished serial_driver_asteria_bootstrap.sh rc=1 runtime=63.84
  # last SDK emit from asteria-game in the whole run: vtime 1369, asteria_player_pass_completed_1
  ```
- **Pointer for `cfhal`:** Two things to harden. (1) The three Asteria scripts must stay under the composer cap even when `/state/node.socket` has no listener: probe the socket first and exit 0 with an optional-sometimes observation when it is dead; confirm locally (`podman stop relay1`, then run `parallel_driver_asteria_player.sh` in `asteria-game`) that the `timeout` guard actually bounds the run. (2) The single-relay dependency is a workload SPOF: point one indexer at a different relay's socket, and cap the indexer's reconnect backoff. **Confirms real** if the >25 s hang reproduces locally with relay1 stopped. **Clears it** to a pure robustness item if the hang is in the exec into the container rather than the script. Separately: a `sometimes`/`eventually` on "indexer reconnected within N s" would have surfaced the two silent runs.
- **Runs:** `1775afab43c45eeeabdcd3943b30ccb9-61-11` (property failure); `54b84955a672a3d7cd41b93090d20023-61-11`, `1d53d40b350c5f5f0f6573b9fef92f78-61-11` (same relay1 pattern, no property failure)

**🟦 Antithesis — `No unexpected crashes` / `systemd-journald` (SIGABRT) failed in 3 runs.** `54b84955a672a3d7cd41b93090d20023-61-11`, `1d53d40b350c5f5f0f6573b9fef92f78-61-11`, `d0aa7141341b4ffe1a9d873e9af0bb4d-61-11`

**🟦 Antithesis — `No Antithesis errors` failed in 1 run.** `d0aa7141341b4ffe1a9d873e9af0bb4d-61-11`

<details>
<summary><b>Suggested fix</b> (code paths in <code>cardano-foundation/cardano-node-antithesis</code>; verified against <code>main</code> at <code>da571bf</code>, 2026-09-24 — the commit under test from 09-27)</summary>

**Image freshness — the W38 advice needs revising: reproducible timestamps are now by design.**

1. **Timestamps are source-time on purpose.** Fix #241 (`36756d0`, 2026-09-08) added `components/image-meta/meta.nix` and every Nix image now sets `created = imageMeta.created`, where `created` is the flake's `self.lastModifiedDate` reformatted to RFC 3339 ("No I/O, no network, no wall-clock … Identical sources yield identical bytes"), and `publish-images.yaml` now runs `check-image-provenance` to enforce it. So the W38 suggestions — a nightly `schedule:` trigger, a `FORCE_REBUILD` gate around the "already in registry. Skipping." early-out in `scripts/push-cardano_node_master_images.sh`, `created = "now"` — would **not** clear the property: a rebuild of unchanged sources reproduces the same `created`. The 19-day age of `tx-generator`/`tracer-sidecar` in the runs is exactly `36756d0`'s commit time (2026-09-08T10:52Z).
2. **Two stale pins.** `testnets/cardano_node_master/docker-compose.yaml` still pins `sidecar:1ff6913` (built 2026-05-04) and `asteria-game:bf48615` (2026-06-22), both pre-#241, which is why those two report the Unix epoch. `tx-generator` and `tracer-sidecar` were re-pinned to `36756d0…@sha256:…` on 09-10 (PR #246). Re-pin the other two the same way; they will then show a real date, though still a source date.
3. **Moog side (outside this repo) — the only lever that satisfies "built in the last 72 h" every run:** the `cardano-moog-config:<testRunId>` image is re-tagged from a cached build, so its `Created` is frozen at 2026-09-21T07:21:05Z. Building it with `--no-cache` (or stamping a build-date layer) makes the property pass on every run with no repo change. Otherwise, given the reproducible-build policy, expect this property to be red whenever no component source changed in the last 3 days, and read it as such.

**Wrong exit status — digest ↔ service map** in `testnets/cardano_node_master/docker-compose.yaml`: `5ae211f9…` → `p1`; `c3cbc5aa…` → `p2`, `relay1`; **`45857be8…` → `p3`, `relay2`**; **`007da778…` → `p4`, `relay3`**. Both digests now reproduce on both their producer and their relay. No repo-side change recommended; upstream issue (add the no-SIGTERM instance from run `9933c847…`).

**Asteria scripts vs. dead relay1.**

- `components/asteria-game/composer/asteria-game/parallel_driver_asteria_player.sh`, `anytime_asteria_admin_singleton.sh`, `serial_driver_asteria_bootstrap.sh`: before `sdk_run_signal_safe … timeout …`, add a 1 s socket probe (`printf '' | timeout 1 socat - "UNIX-CONNECT:${CARDANO_NODE_SOCKET_PATH}"`) and on failure emit `sdk_sometimes_optional false "asteria_game <script> upstream_socket_dead"` and `exit 0`. The header comments assume a ~16 s composer cap; this run shows the composer giving up at ~25 s and reaping ~33 s later, so any blocking step before `timeout` is fatal.
- `components/composer-sdk/helper_sdk_common.sh` `_sdk_emit`: `flock -x 9` has no deadline; use `flock -w 5 -x 9 || true` so a wedged sibling can never hold a script past the cap (the flock is a plausible blocking point given zero SDK emits after 1369 s).
- `testnets/cardano_node_master/docker-compose.yaml`: `asteria-game` (`relay1-state:/state:ro`) and `tx-generator` (`relay1-state:/state`) both depend on `relay1` only. Mount `relay2-state` for one of them, or give the indexer a second socket fallback, so one non-restarted relay cannot blind both workloads. The indexer's reconnect `waitMs` grows by 30 s per attempt without a cap (`ReconnectPolicy` in the upstream `utxo-indexer` pulled in via `components/asteria-game/flake.nix`, input `cardano-node-clients`) — cap it upstream.

</details>

</details>

<details>
<summary><b>cfhal</b> - project: <b>cardano_amaru</b> - repo: <b>cardano-foundation/cardano-node-antithesis</b> — 🟠 Node bug: amaru 10.11.0 relays exit 1 on every pause-release (10×); fork-depth alarm ×31 is a sidecar artefact; 2nd run was a no-fault control (0/2 clean)</summary>

**What's happening:** Two runs on the same commit (`75788e43…`, branch `test/amaru-21c-1h-20260924`, which re-pins amaru to 10.11.0 on top of `main`) and image set, 24 h apart: a fault-enabled run on 09-24 (`de045c2e…`, 3 failing properties) and a deliberate no-fault control on 09-25 (`adf5b9c0…`, `custom.faults_enabled=false`, 36/37 properties passing, the 37th being the meta-property that says the fault injector never started). Setup is healthy (0 incomplete), fault-exclusion labels work (only `amaru-relay-1/2` were ever targeted), `Recent software version provided` passes here. The W30/W31 amaru crash signatures (Responder panic, rewards panic, roll-back-in-the-future) are all gone. What remains is one real amaru bug with its trigger now pinned, and a tracer-sidecar measurement flaw that this week's evidence explains definitively.

**🟥 Real (amaru 10.11.0) — relays exit 1 after a `pause` fault is released: transient `accept` error → listener restart → `EADDRINUSE` → consensus stage graph terminates** *(new for this project; identical signature to the W36 `cardano_amaru_kes_security` finding, trigger now identified)*

- **Explanation:** Both sampled counterexamples show the same sequence, and in both the dying relay was the target of a `pause` fault released seconds earlier: relay-1 was paused at vtime 682.03 (12.8 s) and its very first log line after resuming was `connection.accept_failed error="not connected"`; relay-2 was paused at 697.36 (10.8 s) and hit the same error at 708.25. On the accept error amaru restarts its listener, but the re-bind on `0.0.0.0:3001` fails with `Address already in use` — the old socket is still held — so the manager stage terminates, `lifecycle.consensus_died` fires and the process exits 1 (compose brings it back ~0.3 s later). The run has exactly 10 `consensus_died` events (3 relay-1, 7 relay-2), matching the two properties' counts one-for-one. Not every accept failure is fatal (23 accept failures vs 10 deaths), so this is a race inside amaru's listener-restart path. The relays otherwise tracked the chain fine — at vtime 1741 both were at height 697, identical to producer p2. The no-fault control run has zero `accept_failed` events and `No unexpected container exits` passes: the crash needs a fault to trigger but a node must survive SIGSTOP/SIGCONT.
- **Evidence** (run `de045c2ea19428f79a64106af14e41fd-61-11`, verbatim):
  ```
  682.032   fault_injector  pause  affected_nodes=["amaru-relay-1"]  max_duration=12.78s
            (amaru-relay-1 emits 0 log lines between 682.03 and 694.82)
  694.8229  amaru-relay-1  ERROR amaru::protocols: connection.accept_failed reason="error" error="not connected"
  694.8229  amaru-relay-1   INFO amaru::network: connection.listener_restart address="0.0.0.0:3001"
  694.8229  amaru-relay-1  ERROR amaru::protocols: manager.listen.failed listen_addr="0.0.0.0:3001" error="ListenError: Address already in use (os error 98)"
  694.8229  amaru-relay-1  ERROR amaru::setup: lifecycle.consensus_died
  694.8229  amaru-relay-1   INFO amaru_pure_stage::tokio: termination signal received, shutting down stages stages=10
  694.8243  amaru-relay-1  ERROR amaru::cli: error description="consensus stage graph terminated unexpectedly"
  695.1564  containers_meta died name=amaru-relay-1 container_exit_code=1 image=ghcr.io/lambdasistemi/amaru-bootstrap-producer@sha256:1987b3504a6c4ea9e71f56ba7168f48b6ccea068a3cd3d01129abe4d51a1be2e
  694.8784  amaru-relay-1   INFO amaru::setup: build.version version="10.11.0" git_commit="21c882c2019915bf8a0bc9984fb07a312c7c8c42"   (restart)
  --- relay-2, same shape ---
  697.3598  fault_injector  pause  affected_nodes=["amaru-relay-2"]  max_duration=10.84s
  708.2503  amaru-relay-2  ERROR amaru::protocols: connection.accept_failed reason="error" error="not connected"
  708.2503  amaru-relay-2  ERROR amaru::protocols: manager.listen.failed listen_addr="0.0.0.0:3001" error="ListenError: Address already in use (os error 98)"
  708.2503  amaru-relay-2  ERROR amaru::setup: lifecycle.consensus_died
  708.5304  containers_meta died name=amaru-relay-2 container_exit_code=1
  --- run-wide: 10 consensus_died = 10 exit-1s ---
  relay-1 @ 694.8, 1622.5, 4295.6 · relay-2 @ 708.3, 732.6, 1596.8, 3394.8, 3398.5, 3409.1, 5199.2
  ```
- **Pointer for `cfhal`:** File against amaru (v10.11.0 / `21c882c2`): after a process pause, `accept()` returns `not connected`; the listener-restart path re-binds `0.0.0.0:3001` before the old socket is closed (or without `SO_REUSEADDR`) and the resulting `EADDRINUSE` kills the whole consensus stage graph. Ask for transient accept errors (`ENOTCONN`/`ECONNABORTED`) to be logged and the accept loop continued, and for any re-listen to drop the old listener first. Same bug as W36 in the dwarf project — one upstream issue linking both. Keep the no-fault run as the documented baseline, and re-enable `faults_enabled` for real test runs.
- **Runs:** `de045c2ea19428f79a64106af14e41fd-61-11` (crash); `adf5b9c0171a5d034a42cf1cf93186de-61-11` (no-fault control, clean)

**🟥 Real (harness) — `cluster fork depth < k` ×31 measures tip spread, not divergence, and uses hard-coded k=432 instead of the testnet's k=20; it trips when the amaru-fed `amaru-consumer` lags the producers by 432 blocks** *(carry-over from W30/W31 "assertion misbehaves" — now definitively explained)*

- **Explanation:** The assertion lives in the tracer-sidecar: `defaultK = 432` and depth = `max(tip length over all hosts) − common-ancestor length`, with the host set including `amaru-consumer`, the cardano-node whose only upstreams are the two amaru relays. A node that is simply behind on the same chain has a tip that *is* the common ancestor, so its lag is reported as fork depth. The consumer's last `AddedToCurrentChain` was at vtime 711 (height ≈265); after that it logged only `No route to host` (×17), `CurrentSlotUnknown` (×12) and `NotEnoughLedgerPeers`, because its two upstreams were stopped/killed/paused every ~19 s plus the exit-1 crashes above. The sidecar's own depth checklist grows linearly like a stalled follower's lag — `10` observed at 738, `50` at 846, `100` at 962, `200` at 1212 — and the `always` fires at 1741.56 when p2 reached height **697**: `697 − 265 = 432`. At that instant p1, p2, p3, relay1, relay2 **and both amaru relays** adopted the same block `9484f1a0…@3460`. The testnet runs `securityParam: 20`; with the real k the property would have fired even earlier in every branch. The counterexample `details` carry only the triggering event, not the depth or the laggard, which is why previous weeks could not resolve this from the report. Cross-cutting: the consumer's lag is a downstream effect of the relay fault cadence and the relay crashes, but stop/kill/pause alone would still produce it, so the assertion must be fixed regardless.
- **Evidence** (run `de045c2ea19428f79a64106af14e41fd-61-11`, verbatim):
  ```
  tracer-sidecar sdk.jsonl (sometimes thresholds, same history):
   710.56  cluster_fork_depth_2_observed   true
   738.56  cluster_fork_depth_10_observed  true
   846.06  cluster_fork_depth_50_observed  true
   962.06  cluster_fork_depth_100_observed true
  1212.56  cluster_fork_depth_200_observed true
  1741.56  always "cluster fork depth < k" condition=false
           details.host=p2 kind=AddedToCurrentChain blockNo=697 slotNo=3460 newtip=9484f1a0e2efe9d0e7ec1e1d4cb9a1a72bff50fc377ee240b36be840a7c0c733@3460
  tracer-sidecar stdout, same vtime — every cardano host on the SAME block:
  1741.5644 p2 added 9484f1a0…c733@3460 to current chain
  1741.5653 p1 added 9484f1a0…c733@3460 to current chain
  1741.5653 relay1 added 9484f1a0…c733@3460 to current chain
  1741.5673 relay2 added 9484f1a0…c733@3460 to current chain
  1741.5678 p3 added 9484f1a0…c733@3460 to current chain
  1741.558  amaru-relay-2 INFO amaru::consensus: tip.adopt slot=3460 block_height=697 max_block_height=697
  amaru-consumer: last chain-extension event in this history
   711.0519 amaru-consumer added cb0c911a…35ef@1398 to current chain
   794.96 … 1710  {"ns":"Net.PeerSelection.Actions.ConnectionError","data":{"error":"… (No route to host)"},"sev":"Error","host":"amaru-consumer"}  (×17)
  testnets/cardano_amaru/testnet.yaml:  securityParam: 20
  Sidecar.hs:  defaultK = 432        ForkTree.hs:  clusterForkDepth = max(tipChainLength) − ancestorLen
  ```

  All 31 counterexamples are `AddedToCurrentChain` events between vtime 1741 and 5697; the five on `amaru-consumer` show it hundreds of blocks behind (e.g. 2484: consumer 303 vs p1 987). amaru's own `state.switch_to_fork` events all have `rollback_length=1`. **A real fork would show** different hashes at the same height on live hosts or `SwitchedToAFork` with rollback ≥ k — none seen.
- **Pointer for `cfhal`:** Fix the probe in `components/tracer-sidecar`: (1) don't count a host whose tip is an ancestor of the cluster max tip as a fork (a strict laggard contributes 0); (2) source `k` from the environment (`securityParam`, 20 here, 150 for governance) instead of `defaultK = 432`; (3) put the computed depth, max-tip host and laggard host into the assertion `details`. Until then treat `cluster fork depth < k` failures in this project as unattributable. Consider a real consumer-lag liveness property — the existing `amaru-served consumer reached producer tip` is a Sometimes satisfied at vtime 689 and says nothing about the later multi-hundred-block lag.
- **Run:** `de045c2ea19428f79a64106af14e41fd-61-11` (passing in the no-fault control `adf5b9c0171a5d034a42cf1cf93186de-61-11`)

**🟥 Real (harness, minor) — `no fatal amaru consensus logs` stayed green through 10 consensus deaths: it matches the old amaru wording** *(new)*

- **Explanation:** The property fails only on the substrings `"Consensus died"` and `"attempted roll back in the future"`. amaru 10.11.0 logs `lifecycle.consensus_died` and `consensus stage graph terminated unexpectedly`, neither of which matches, so the dedicated amaru-fatal property passed while the generic container-exit property caught the crashes. Low severity, but currently vacuous.
- **Evidence:** the `consensus_died` lines in the first finding; the run's property table shows `Passing  no fatal amaru consensus logs` alongside `Failing  container: amaru-relay-2, exit code: 1 (7)`.
- **Pointer for `cfhal`:** extend the match list with `lifecycle.consensus_died` and `consensus stage graph terminated unexpectedly` (see Suggested fix).
- **Run:** `de045c2ea19428f79a64106af14e41fd-61-11`

<details>
<summary><b>Suggested fix</b> (code paths in <code>cardano-foundation/cardano-node-antithesis</code>; verified against <code>main</code> at <code>da571bf</code>, 2026-09-24. Both runs came from branch <code>test/amaru-21c-1h-20260924</code> at <code>75788e43</code>, which differs from <code>main</code> only by re-pinning amaru to 10.11.0 <code>@sha256:1987b350…</code>; <code>main</code> still pins <code>@sha256:72906da3…</code>. The sidecar code below is identical on both.)</summary>

**amaru crash** — upstream amaru, not this repo. Optional regression guard in the sidecar: a `sometimes` that fires when an amaru relay logs `connection.listener_restart` *without* a following `manager.listen.failed` within the same second ("listener restart survived"), so the report shows when the fix lands.

**Fork-depth probe** — `components/tracer-sidecar/src/Cardano/Antithesis/ForkTree.hs`, `clusterForkDepth` (line 182 at `da571bf`): compute depth only over tips that are *not* ancestors of the max-length tip — for each host take `tipLen − ancestorLen` and return the maximum among hosts whose tip hash is not on the max tip's ancestry walk (a strict laggard contributes 0). Add a `ForkTreeSpec.hs` case: hosts A = len 700, B = len 265 with B's tip on A's chain ⇒ depth `Just 0`. In `components/tracer-sidecar/src/Cardano/Antithesis/Sidecar.hs` (lines 89–90, used at line 118) replace `defaultK = 432` with a value read in `components/tracer-sidecar/src/App.hs` from an env var; the amaru compose already carries `AMARU_GLOBAL_CONSENSUS_SECURITY_PARAM: "20"` (`testnets/cardano_amaru/docker-compose.yaml` line 59), so pass the same value to the `tracer-sidecar` service (150 for the governance testnet, 432 for master). In `forkTreeProbe`/`updateForkTree`, emit the failing assertion with `details = {depth, maxTipHost, maxTipLen, ancestorLen, laggardHosts}` instead of passing through the raw trace event. Consider excluding `AMARU_CONSUMER_HOST` from the fork tree (it already has `amaruConsumerConvergenceProbe`) and adding a consumer-lag liveness property there.

**Fatal-log pattern** — `components/tracer-sidecar/src/Cardano/Antithesis/Sidecar.hs` (lines 133–135 at `da571bf`): add `T.isInfixOf "lifecycle.consensus_died"` and `T.isInfixOf "consensus stage graph terminated unexpectedly"` to the `no fatal amaru consensus logs` predicate; add a `test/Spec.hs` case with the 10.11.0 wording.

</details>

</details>

<details>
<summary><b>cfhal</b> - project: <b>cardano_node_head</b> - repo: <b>cardano-foundation/cardano-node-antithesis</b> — 🟢 Healthy: 1 run, all properties passing (1/1 clean)</summary>

**What's happening:** One run this week, fully clean — no crashes, no unexpected exits, all consensus properties held, image freshness passing. It ran commit `f2606dc6…`, which is not on `main`; the HEAD-candidate path (PR #217, merged 09-24) generates its `testnets/cardano_node_head` directory outside the tracked tree. Nothing to act on.

- **Run:** `b544690d2267099d7aecafcac8f23422-61-11`

</details>

<details>
<summary><b>saratomaz</b> - project: <b>cardano_node_governance</b> - repo: <b>input-output-hk/cardano-node-tests-antithesis</b> — 🟢 Healthy: no crashes, all governance invariants hold; the one fork-depth trip is a confirmed sidecar false positive (2/3 clean)</summary>

**What's happening:** 2 of 3 runs fully clean (50/50 properties passing under the full fault load); the third passes 49/50. No setup failures, no node crashes, no unexpected exits, no critical logs, no `SwitchedToAFork` after startup in any run. The W38 `action_majority_reached` item is resolved (passing in all 3 runs, 534/243/59 examples); `action_near_expiry` is no longer listed as a property — gov-cli now emits it with `must_hit:false`, i.e. demoted from the targets rather than reached. The failing run used the Leios-mode node image (`cardano-node-leios@sha256:3a88c454…`); the clean runs used master images. The one failure is sidecar-side and image-independent.

**🟥 Real (test tooling) — `cluster fork depth < k` false positive: the tracer-sidecar counted a *killed* node's stale tip as fork depth, with k hard-coded to 432 instead of this testnet's 150** *(carry-over from W37/W38; mechanism now confirmed in source, reclassified from 🟨 to 🟥 tooling)*

- **Explanation:** The sidecar (image `tracer-sidecar:5271661`) keeps the last tip ever reported by each host and defines fork depth as `max(tip length) − common-ancestor length` over all of them, firing the `always` once depth ≥ `defaultK = 432` ("Praos security parameter for the master testnet"). This testnet's genesis is `securityParam=150`. In the failing branch the fault injector killed p1 at vtime ≈3134 and p2 at ≈3238, and **neither was ever restarted**; from then on only p3 and relay1 added blocks (block rate down to ~1/3). p1's last tip `e417e9d7…@15552` (blockNo ≈1453) is an ordinary ancestor of the p3/relay1 chain — no rollback, no competing hash. When p3/relay1 reached blockNo 1885 = 1453 + 432 the sidecar fired, on an `AddedToCurrentChain`. All 3 counterexamples are the **same block** `b8c1d66b…@28357` in three sibling branches. This corrects W37/W38, which assumed k=150 was in force and described a "lagging relay"; the flaw is the same — the metric conflates "host behind or gone" with "chains diverged" — and it is the same code path that produced the 31 amaru counterexamples above.
- **Evidence** (run `9f4b4a513e7d076227beb00ea56825d0-61-11`, verbatim):

  ```
  # the assertion (tracer-sidecar.example sdk.jsonl)
  5686.9081  antithesis_assert id="cluster fork depth < k" condition=false host=p3 ns=ChainDB.AddBlockEvent.AddedToCurrentChain
             blockNo=1885 slotNo=28357 newtip=b8c1d66b76079307f6b9aa3fd0e6d890e448e1f19c46b0a4d9086fae9d790718@28357
  5686.9170  same block, host=relay1   (sibling branch)      5687.6184  same block, host=p3   (sibling branch)
  # fault injector: kills never followed by a restart in this branch
  3134.6097  fault {"type":"node","name":"kill","affected_nodes":["p1"],"max_duration":12.49}
  3134.8396  containers_meta died p1 exit 137 → 3134.8448 cleanup      <- no p1 init/start ever again (log runs to 5686.93)
  3238.2747  containers_meta kill p2 → 3252.4554 died exit 137 (14 s) → 3285.1720 cleanup (47 s)   <- no p2 init/start ever again
  # last tips per host — p1's final tip IS on p3's chain (no fork)
  3125.8514  p1 added e417e9d725ee8368a7fab67b80778bede540f48c0a26db3bb7cb39c610ec13d5@15552 to current chain
  3125.8666  p3 added e417e9d7…@15552 to current chain
  5686.9100  p3 added b8c1d66b…@28357 to current chain        <- blockNo 1885 = 1453 + 432
  # per-host adds per 500 s: vtime 0–3000 all four hosts ~220–253; vtime 3500–5500 p1=0 p2=0 p3≈88 relay1≈88
  # faults in the 300 s before the violation: short network partitions (3–9 s) and clock skips only
  ```

  Source (`cardano-foundation/cardano-node-antithesis`, `components/tracer-sidecar/src/Cardano/Antithesis/Sidecar.hs` lines 89–90 — unchanged from the `5271661` image the run used through `main` at `da571bf`, 2026-09-24):
  ```haskell
  -- | Praos security parameter for the master testnet (k = 432).
  defaultK :: Int
  defaultK = 432
  ```
- **Pointer for `saratomaz`:** The fix is in the shared sidecar (`cardano-foundation/cardano-node-antithesis`, `components/tracer-sidecar`): make `k` configurable (env var or read `securityParam` from the generated genesis — 150 here), and stop counting tips of dead or silent hosts (drop a host's tip when its container dies, or bound how stale a tip may be). Better still, measure real divergence on `SwitchedToAFork` (rollback depth between old and new suffix) and keep the cross-host common-ancestor check among live hosts only. Optionally add an `always` that a killed node rejoins within X slots — that would have surfaced "p1/p2 never came back" directly. Coordinate with cfhal, who owns the sidecar and has the identical finding in `cardano_amaru`. **Would confirm a real fork:** different hashes at the same blockNo on live hosts, or a `SwitchedToAFork` on p3/relay1 with a large rollback — none present.
- **Run:** `9f4b4a513e7d076227beb00ea56825d0-61-11` (property passing with 0 counterexamples in `7bc717ce8711b5fc7f94d72c64be6170-61-11` and `2e1d27ef8b17c54ffcabac824b53f36a-61-11`)

</details>

<details>
<summary><b>wolf31o2</b> - project: <b>dingo-praos</b> - repo: <b>blinklabs-io/dingo</b> — 🔴 Fully blocked: configurator fixed, dingo node now exits 1 at startup with no error text (0/5 clean, 5 incomplete)</summary>

**What's happening:** The W37–W38 blocker is **resolved**: in all 5 runs the `configurator` (cardano-cli 11.0.0) runs to `INFO: Complete`, writes `/configs/1..5`, the UTxO keys and `testnet.yaml`, and exits 0 — zero hits for `stake-address` or `Invalid argument` anywhere. The run then dies one stage later: the dingo node `antithesis-p1-1` (`ghcr.io/blinklabs-io/dingo:main-antithesis`) prints `[entrypoint] Starting dingo serve`, the Go SDK registers and immediately emits a failing must-hit assertion that the binary was built without CGO, and ~0.5 s later the container exits 1 with **no other output**. Compose aborts on the dependency; p2–p5 (`cardano-node:11.0.1`) had started fine; txpump/analysis never start. All 5 runs (3 at 07:21, one at 10:47, one at 21:33, all 09-21) are byte-for-byte the same — no fix attempt is visible, and nothing was submitted after 09-21. Zero test time since 2026-09-09.

**🟥 Real (build) — dingo `p1` exits 1 immediately at startup; the only signal is the SDK's `CGO_ENABLED=0` assertion; dingo emits no error text** *(new failure point for this project; the CGO defect itself was flagged on leios-devnet in W38 — same `main-antithesis` image build)*

- **Explanation:** The Go SDK (v0.8.0, go1.26.7) emits `always/must_hit condition=false "Go application under test compiled with CGO enabled"` the instant dingo starts, and the process is gone half a second later. Event searches for `panic`, `fatal`, `level=error`, `no such file`, `permission denied` across the whole run return only compose's own lines — dingo writes nothing to stdout/stderr on the way out, so if the exit has a cause other than CGO (e.g. it cannot read the configurator's output) it is invisible in Antithesis logs. The CGO-disabled build is a definite defect regardless: without it the SDK cannot link `libvoidstar.so`, so coverage guidance and thread pausing would be off even once p1 stays up.
- **Evidence** (run `32f842da00c150b4e380eaef1fc11fc7-61-11`, 21:33 UTC, verbatim; the other four identical modulo vtime):
  ```
  10.7097  [antithesis-configurator-1] INFO: Using: cardano-cli 11.0.0
  10.7097  [antithesis-configurator-1] INFO: Using: cardano-node 11.0.
  11.9205  [antithesis-configurator-1] INFO: Complete
  12.3566  [antithesis-configurator-1] copying testnet.yaml to /testnet-config/testnet.yaml
  12.6137  containers_meta died antithesis-configurator-1 image=ghcr.io/blinklabs-io/dingo-configurator:main {"container_exit_code":0}    <- W37/W38 blocker gone
  12.8756  [setup]  Container antithesis-p1-1 Started
  12.9101  [antithesis-p1-1] [entrypoint] Starting dingo serve
  12.9605  [p1 sdk.jsonl] antithesis_sdk {"language":{"name":"Go","version":"go1.26.7"},"sdk_version":"0.8.0"}
  12.9605  [p1 sdk.jsonl] antithesis_assert {"assert_type":"always","condition":false,"must_hit":true,
             "message":"Go application under test compiled with CGO enabled",
             "details":{"info":"This binary was built without CGO enabled, which is required for coverage-guided fuzzing and thread pausing. Rebuild with CGO_ENABLED=1 so the SDK can link /usr/lib/libvoidstar.so to enable them."}}
  13.3766  containers_meta died antithesis-p1-1 image=ghcr.io/blinklabs-io/dingo:main-antithesis {"container_exit_code":1}
  13.3766  [setup]  Container antithesis-p1-1 Error dependency p1 failed to start
  13.4522  [setup] dependency failed to start: container antithesis-p1-1 exited (1)
  13.4522  [setup] Error: executing .../docker-compose -f /opt/config/docker-compose.yaml up -d: exit status 1
  ```

  Per-run p1 death (exit 1): `9ca8c061…` 13.39 · `0301c0e5…` 13.12 · `824f8a05…` 13.10 · `0363dbbd…` 13.47 · `32f842da…` 13.38.
- **Pointer for `wolf31o2`:** (1) Rebuild `ghcr.io/blinklabs-io/dingo:main-antithesis` with `CGO_ENABLED=1` — the SDK assertion says so verbatim. (2) Make `dingo serve` log its startup errors to stdout/stderr (or `set -x`/`tee` in the entrypoint), so that if p1 still exits 1 the next run's failure moment carries the reason. Re-submit one run and check p1 stays up past compose's health check before queueing more.
- **Runs:** `9ca8c061b148efe9d9d6fa8c000a3ca0-61-11`, `0301c0e520b8b91cda642273e2deac5a-61-11`, `824f8a052a40f6257bc75eb5b4a8880b-61-11`, `0363dbbd714b48cbe9e152ebbad292d9-61-11`, `32f842da00c150b4e380eaef1fc11fc7-61-11`

</details>

<details>
<summary><b>wolf31o2</b> - project: <b>leios-devnet</b> - repo: <b>input-output-hk/ouroboros-leios</b> — 🔴 Fully blocked, 7th consecutive week: dingo removed (closes the networkMagic item), but <b>pool1 now exits 1 at startup with stderr hidden in a file</b> (0/7 clean, 7 incomplete)</summary>

**What's happening:** Dingo is out of the compose (PR #1104 "remove Dingo setup", merged 09-19), which retires the W33–W38 networkMagic-164 blocker by removal — no run this week started dingo, so neither that error nor the W38 CGO assertion appears anywhere. The new blocker: in 6 of 7 runs the init containers succeed (`init-pool1/2/3` exit 0), then `pool1` (image `antithesis-cardano-node-devnet:latest`, cardano-node `648fc48b`) prints its startup banner and dies with exit 1 about 0.4 s after its `start` event; `pool2`/`pool3` follow a quarter second later; compose aborts on the dependency. **Nothing from cardano-node itself reaches the Antithesis log**, because `run-pool-node.sh` ends in `exec cardano-node run … >> /logs/pool1.log 2>&1`. The failure is deterministic across three successive image builds (09-20, 09-24, 09-25). The 7th run is a one-off compose/image skew. Last run: 09-25 17:33 UTC.

**🟥 Real (client/SUT) — `pool1` (cardano-node `648fc48b`) exits 1 ≈0.4 s after start in 6/7 runs; compose `up` aborts; the run script swallows the error text** *(new — pool1 reached `Healthy` in the last W38 run on node `afa091b4`)*

- **Explanation:** Between the last healthy image (`sha-7b74df5`, 09-15, node `afa091b4`) and this week's, the leios repo bumped the cardano-node nix input to `648fc48b` (new ouroboros-consensus/ledger pins, LeiosDB split into `leios.vol.db`/`leios.imm.db` under `--database-path`, ChainDB marker check before opening LeiosDB, BLS key bundles), `run-pool-node.sh` started exporting `LEIOS_VOL_DB_PATH`/`LEIOS_IMM_DB_PATH` (ignored by `648fc48b`), and `dijkstra-genesis.json` got lower Leios parameters. The identical image booted fine outside Antithesis with the same init scripts, config, genesis and keys (ChainDB opened, both LeiosDB partitions created, sockets up, forge loop running at 60 s), so the crash depends on something in the Antithesis container environment — the named `/data` volume with the new two-partition layout, DNS/socket setup, or clock — and only the hidden `/logs/pool1.log` can say which. No fault injector activity, no tx-firehose, no analysis container in any run.
- **Evidence** (run `ba7a63dc7250b18b442a262744b5c342-61-11`, 09-25, verbatim; other 5 identical modulo vtime):
  ```
  10.673916  [init-pool1]  systemStart: 2026-09-25T17:37:58Z (epoch: 1790357878)
  10.761706  [init-pool1]  === pool1 initialization complete ===
  10.773927  containers_meta died init-pool1  container_exit_code=0  image=ghcr.io/input-output-hk/ouroboros-leios/antithesis-cardano-node-devnet:latest
  11.285558  [pool1/stdout] === Starting cardano-node (pool1) as block producer ===
  11.285561  [pool1/stdout]   POOL_NAME: pool1 / DATA_DIR: /data / LOG_DIR: /logs / PORT: 3001 / HOST_ADDR: 0.0.0.0
  11.285563  [pool1/stdout]   LEIOS_VOL_DB_PATH: /data/leios.db.vol / LEIOS_IMM_DB_PATH: /data/leios.db.imm
             (no further pool1 output in the run — stdout+stderr of cardano-node go to /logs/pool1.log)
  11.435117  containers_meta start pool1
  11.846201  containers_meta died  pool1   container_exit_code=1   <-- failure_moment (0.41 s after start)
  12.096418  containers_meta start pool2 / pool3
  12.096420  containers_meta died  pool2   container_exit_code=1
  12.096922  containers_meta died  pool3   container_exit_code=1
  12.468514  [setup] Container pool1 Error dependency pool1 failed to start
  12.470530  [setup] dependency failed to start: container pool1 exited (1)
  12.471032  [setup] Error: executing …/docker-compose -f /opt/config/docker-compose.yaml up -d: exit status 1
  --- healthy reference, W38 run 334f8f296372a1b164a910facf6f751a-60-7 (09-15, node afa091b4) ---
  14.845670 [setup] Container pool1 Started   …   20.508632 [setup] Container pool1 Healthy
  ```

  | run                                      | created (UTC) | leios commit                   | `:latest` image (built)     |
  | ------------------------------------------ | --------------- | -------------------------------- | ----------------------------- |
  | `ee5f597786fc4a4187189c5df2ac962c-61-11` | 09-21 07:20   | `0faab85b0`                    | `sha-9fa5a95` (09-20 22:52) |
  | `35310310d9c7e3541070d70ef618f319-61-11` | 09-21 07:21   | `6b4a8a37e`                    | `sha-9fa5a95`               |
  | `404e1bd32e6252b815b97993ef098723-61-11` | 09-21 07:21   | `9fa5a956d`                    | `sha-9fa5a95`               |
  | `9d97b66a7ca970671b8bad60130e7e67-61-11` | 09-21 07:22   | `d8a64740c`                    | `sha-9fa5a95`               |
  | `145b8a351227948f507b00f7e59de20c-61-11` | 09-24 08:09   | `f65db01ca` (release 2026w38a) | `sha-f65db01` (09-24 08:04) |
  | `ba7a63dc7250b18b442a262744b5c342-61-11` | 09-25 17:33   | `e5aefa164` (release 2026w39)  | `sha-e5aefa1` (09-25 17:28) |
- **Pointer for `wolf31o2`:** The crash reason is one `cat /logs/pool1.log` away and the harness is hiding it. (1) Make `run-pool-node.sh` surface the node's stderr and a post-mortem tail on exit (8-line change in Suggested fix) and resubmit one run — the next failure moment will carry the actual exception. (2) Or read it from an existing run right now: open a debugging session on `ba7a63dc7250b18b442a262744b5c342-61-11` at the moment `pool2` starts (vtime 12.0959, same input hash as the failure moment), where a pool container is still alive and shares the `logs` volume, and read `/logs/pool1.log`. (3) Since the identical image boots outside Antithesis, look first at what differs: named-volume semantics for `/data/db` (two SQLite partitions + early marker check + LSM ledger backend), DNS for `pool2`/`pool3` local roots, clock.
- **Runs:** `ee5f597786fc4a4187189c5df2ac962c-61-11`, `35310310d9c7e3541070d70ef618f319-61-11`, `404e1bd32e6252b815b97993ef098723-61-11`, `9d97b66a7ca970671b8bad60130e7e67-61-11`, `145b8a351227948f507b00f7e59de20c-61-11`, `ba7a63dc7250b18b442a262744b5c342-61-11`

**🟥 Real (CI hygiene) — compose/image skew: a stale request for a 09-16 commit (compose still has `init-dingo1`) ran against the post-dingo `:latest` image, which no longer ships `init-dingo-node.sh`** *(new, one-off; closes the W33–W38 dingo carry-over by removal)*

- **Explanation:** Run `f3b3a539…` was submitted for commit `11be71594` (PR #1054, merged 09-16), before PR #1104 removed dingo on 09-19. Its compose still defines `init-dingo1` running `/app/scripts/init-dingo-node.sh` from the node image — but the compose pins that image as `antithesis-cardano-node-devnet:${IMAGE_TAG:-latest}`, and `:latest` at run time (09-21) was `sha-9fa5a95`, built 09-20 after the `COPY antithesis/scripts/init-dingo-node.sh` line was dropped from the Dockerfile. podman's init could not exec the missing script, `init-dingo1` exited 1, and `dingo1` never started. The request was serviced 5 days after its commit, in the same 07:20–07:22 burst as four 09-20 commits: every queued request runs the compose *of its commit* against the image *of HEAD*.
- **Evidence** (run `f3b3a5390355e2a217b3d8ca9ef5246c-61-11`, verbatim):
  ```
  10.676415  containers_meta create dingo1       image=ghcr.io/blinklabs-io/dingo:main-antithesis      (never started)
  10.675910  containers_meta create init-dingo1  image=ghcr.io/input-output-hk/ouroboros-leios/antithesis-cardano-node-devnet:latest
  11.086057  containers_meta died  init-pool1    container_exit_code=0
  11.288559  [setup] Container init-dingo1 Started
  11.289068  [init-dingo1/stderr] ERROR (catatonit:19): failed to exec pid1: No such file or directory
  11.346768  containers_meta died  init-dingo1   container_exit_code=1    <-- failure_moment
  ```
- **Pointer for `wolf31o2`:** Nothing to fix for dingo any more. To stop this class of skew: pin the image to the commit (the build already pushes `sha-<7>` tags; the compose already reads `IMAGE_TAG`), or cancel stale queued requests whenever the harness changes shape.
- **Run:** `f3b3a5390355e2a217b3d8ca9ef5246c-61-11`

<details>
<summary><b>Suggested fix</b> (code paths in <code>input-output-hk/ouroboros-leios</code>; local checkout dated 2026-09-08, cross-checked against upstream <code>main</code> as of 09-25 — line numbers may have drifted)</summary>

**Surface the node's death reason** — `antithesis/scripts/run-pool-node.sh`, tail of file (currently `exec cardano-node run … >> "$LOG_DIR/${POOL_NAME}.log" 2>&1`). The Antithesis log stream only captures container stdout/stderr; the fatal exception cardano-node prints on stderr never leaves the `logs` volume. Keep the routine traces in the file but let stderr and a post-mortem tail reach the container's stderr:

```bash
# antithesis/scripts/run-pool-node.sh — replace the final exec
cardano-node run \
	--config "$DATA_DIR/config.yaml" \
	… (unchanged flags) … \
	>> "$LOG_DIR/${POOL_NAME}.log" \
	2> >(tee -a "$LOG_DIR/${POOL_NAME}.log" >&2)
rc=$?
if [ "$rc" -ne 0 ]; then
	echo "ERROR: cardano-node exited with status $rc; last log lines:" >&2
	tail -n 40 "$LOG_DIR/${POOL_NAME}.log" >&2
fi
exit "$rc"
```

`exec` is dropped so the wrapper survives to print the tail; the node's normal traces still go only to the file, so log volume stays where the 07-30 "Reduce Antithesis runtime log volume" change put it. The same redirect exists in `antithesis/scripts/run-cardano-node.sh` — apply the same pattern.

**Candidates to check once the log is visible** (do not apply blindly): `NoDbMarkerAndNotEmpty`, an SQLite `unable to open database file` / `disk I/O error`, or an LSM/`io_uring` error → the `/data` named volume + the `648fc48b` LeiosDB layout (`db/leios.vol.db`, `db/leios.imm.db`); the `demo/dozen-devnet/config/config.yaml` comment from PR #1108 documents an earlier race of exactly this kind. A `DiffusionError`/DNS error → `demo/proto-devnet/config/topology.template.json` local roots (`pool2`/`pool3` hostnames) under podman DNS. A genesis decode error → `dijkstra-genesis.json` (last changed 09-20, `6317c732f`).

**Stop `latest` floating under queued requests** — `antithesis/testnets/leios-devnet/docker-compose.yaml` `x-node-image` uses `antithesis-cardano-node-devnet:${IMAGE_TAG:-latest}` and `analysis` uses `antithesis-analysis:${IMAGE_TAG:-latest}`; `.github/workflows/antithesis-leios.yaml` (`meta-devnet` tags block) already publishes `type=sha` tags. In order of effort: (a) cancel stale queued requests when `antithesis/` changes; (b) have the submitter substitute `IMAGE_TAG=sha-<short sha>` the same way it substitutes `${INTERNAL_NETWORK}`; (c) as a stop-gap, default `IMAGE_TAG` to the release tag on release branches (`prototype-2026wNN` image tags exist via `type=ref,event=tag`).

</details>

</details>
