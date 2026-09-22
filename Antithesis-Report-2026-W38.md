# Antithesis platform report — 2026-W38

**Analyzed window:** 2026-09-14 → 2026-09-20 (UTC) · **20 runs** across **4 projects** (all 20 triaged: 14 completed + 6 incomplete; 0 cancelled, 0 in-progress) · tenant `amaru-cardano` · antithesis `v60-7`

Cadence and publish path: [Antithesis-Reports](Antithesis-Reports).

Project-first triage separating **real client/SUT bugs**, **potential bugs**, and **genuine Antithesis-platform faults**. All run IDs are printed in full; no authenticated report URLs (open reports from the tenant UI by run ID).

---

## Projects at a glance

| Project · directory | Owner | Runs | Clean | Incomplete | State |
|---|---|---:|---:|---:|---|
| `blinklabs-io/dingo` · `dingo-praos` | wolf31o2 | 5 | 0 | 5 | 🔴 Fully blocked (configurator still calls the removed `cardano-cli stake-address` — **2nd week, unchanged**) |
| `input-output-hk/ouroboros-leios` · `leios-devnet` | wolf31o2 | 1 | 0 | 1 | 🔴 Fully blocked (dingo networkMagic 164 collision — **unfixed since W33, 6th week**) |
| `cardano-foundation/cardano-node-antithesis` · `cardano_node_master` | cfhal | 11 | 0 | 0 | 🟠 Healthy functionally, 0/11 clean — image-freshness check now fails every run (last image built 09-10) + minor node exit-status bug, now on 2 image digests |
| `input-output-hk/cardano-node-tests-antithesis` · `cardano_node_governance` | saratomaz | 3 | 1 | 0 | 🟢 Healthy functionally — no crashes, all governance invariants hold; 3 🟨 to confirm (1/3 clean) |

**Legend:** 🟥 **Real** (client/SUT bug or misconfig) · 🟨 **Potential bug** (unconfirmed / transient-under-fault) · 🟦 **Antithesis** (platform fault)

**A quiet week: 20 runs (down from 55 in W37), and no new bug class appeared anywhere.** Every finding is a carry-over or a refinement of one.

**Both wolf31o2 projects remain fully blocked — 6 runs burned with zero test signal.** `dingo-praos`: all 5 runs die identically in the `configurator` container on the top-level `cardano-cli stake-address` that cardano-cli 11.0.0 removed, exactly as all 11 W37 runs did; no run was submitted after 09-16, so no fix attempt is visible in-window. `leios-devnet`: the dingo networkMagic 164 / Musashi collision enters its **6th consecutive week** on the single run submitted; the one-line compose fix is still unapplied, and this week's log adds a second latent problem (dingo built with `CGO_ENABLED=0`, so the Antithesis SDK cannot link `libvoidstar.so`).

**`cardano_node_master` went from 9/28 clean to 0/11 clean, but for a build-pipeline reason, not a node reason.** The `Recent software version provided` property passes if **at least one** container is under **72 hours** old (the property's own description, now confirmed). The only image with a live timestamp, `cardano-moog-config`, was built once on 2026-09-10 ≈19:18 UTC and never rebuilt, so it aged out mid-week and every run since fails. The publish workflow has no `schedule:` trigger while runs are scheduled every 6 hours — the property fails by construction whenever `main` is quiet for three days. Consensus and liveness held in every run: fork depth never exceeded k, tx population grew, Asteria state stayed consistent.

**The cardano-node wrong-exit-status bug is no longer digest-specific.** A `stop` fault landing while a relay is still parsing its config makes cardano-node exit **1** with `Generic parse exception: ExitSuccess`. W36/W37 saw it only on digest `45857be8…` (relay2); this week relay3 reproduced it twice on `007da778…`. Two different upstream builds, identical behaviour — a property of the binary, worth an upstream issue.

**Governance: the `cluster fork depth < k` signal now has a mechanism.** The one violation this week was a lagging `relay1` that re-added the *same block hash* `p2` had added 592 s earlier — replication lag under saturated partitions/clogs, not a divergent chain (zero rollbacks in the moment log). The tracer-sidecar appears to compute tip spread rather than depth from a common ancestor. Still 🟨 pending the owner's confirmation. The two `Sometimes` failures are unreached liveness targets (vote-scheduling weight in one run; action lifetime longer than the run in all runs), not node defects.

**Antithesis platform faults:** the `No Antithesis errors` meta-property failed in 1 run (consolidated table at the bottom).

---

## Per-project detail (by owner)

<details>
<summary><b>cfhal</b> - project: <b>cardano_node_master</b> - repo: <b>cardano-foundation/cardano-node-antithesis</b> — 🟠 Healthy functionally, 0/11 clean: freshness property fails every run (stale image), minor node exit-status bug now on 2 digests</summary>

**What's happening:** 0/11 runs clean, but the cluster is healthy: `cluster fork depth < k` passed with zero counterexamples in every run inspected (hundreds of `SwitchedToAFork` re-convergences under fault), tx generation kept growing the UTxO population, Asteria state stayed consistent, no crashes, no critical logs. All 11 failures are the image-freshness check (one image aged past 72 h and nothing rebuilt it); 3 runs additionally show the known cardano-node wrong-exit-status bug on a `stop` fault during startup; 1 run had an Antithesis platform issue.

**🟥 Real (CI/build hygiene) — `Recent software version provided` failed in 11/11 runs: the only freshly-built image aged past the 72 h window on 09-13 and nothing rebuilt it** *(carry-over from W35–W37, degraded from intermittent to 100 %)*

- **Explanation:** The property's own description settles the threshold that was open in W37: it fails only if **none** of the containers were created in the past **72 hours**. All Nix-built images report the Unix epoch (`days_old` 20710–20711, the `dockerTools.buildImage` default), the upstream `cardano-node`/`cardano-tracer` images are 443–1082 days old by design (pinned mixed-version matrix), and `configurator`/`log-tailer` are 147 days old. That leaves `cardano-moog-config` as the only container with a live timestamp. Back-computing from two runs at opposite ends of the week gives the same build instant, **2026-09-10 ≈19:18 UTC** — it was built once and never again, so it crossed 72 h on 09-13 and every run in this window fails. Root cause in the repo: the image-publish workflow has no `schedule:` trigger (runs are cron'd every 6 h; builds only fire on push/PR to `main`), and the push script skips images already present in the registry, so even a manual dispatch is a no-op.
- **Evidence** (run `c7aa44c7e861a3e2356b101d7dc93b7c-60-7`, all 12 counterexamples, verbatim):
  ```
  {"container":"cardano-moog-config","container_age":{"absolute_time_interval":"4d 6h 18m 27s"},"days_old":4}
  {"container":"tracer-sidecar","container_age":{"absolute_time_interval":"6d 14h 44m 43s"},"days_old":6}
  {"container":"tx-generator","container_age":{"absolute_time_interval":"6d 14h 44m 43s"},"days_old":6}
  {"container":"configurator","container_age":{"absolute_time_interval":"147d 7h 46m 26s"},"days_old":147}
  {"container":"log-tailer","container_age":{"absolute_time_interval":"147d 8h 47m 35s"},"days_old":147}
  {"container":"cardano-tracer","container_age":{"absolute_time_interval":"443d 23h 40m 5s"},"days_old":443}
  {"container":"cardano-node","container_age":{"absolute_time_interval":"450d 18h 46m 57s"},"days_old":450}   (×3)
  {"container":"cardano-node","container_age":{"absolute_time_interval":"1082d 12h 45m 25s"},"days_old":1082}
  {"container":"asteria-game","container_age":{"absolute_time_interval":"20711d 1h 37m 7s"},"days_old":20711}
  {"container":"sidecar","container_age":{"absolute_time_interval":"20711d 1h 37m 7s"},"days_old":20711}
  ```
  Property description (verbatim): *"The property will be marked as failing if none of the containers were created in the past 72 hours."*
- **Pointer for `cfhal`:** The property needs **one** container built inside 72 h — nothing more. Add a nightly `schedule:` trigger to the image-publish workflow and let it force-rebuild at least one image (the moog-config or any Nix image with `created = "now"`); see Suggested fix. The epoch-dated Nix images are a separate hygiene item and are *not* what flipped the property this week.
- **Runs:** `2857fdf14388fb95180ece833c69409e-60-7`, `27bcceb1c22ca3c9f27a7541f20cbdac-60-7`, `962d8ed912e38210da9d2cbc9ce65b3c-60-7`, `542657fddb29aaaa44bf7a3c075d0e13-60-7`, `bb78c40554fcefff72b23bbfb853cc53-60-7`, `01a106f34763365481031fe4d580dcc4-60-7`, `c7aa44c7e861a3e2356b101d7dc93b7c-60-7`, `20baa76e21270d5de7de9025b66bfa72-60-7`, `0e741b16fa4c37a652f38caf3135af2d-60-7`, `89986af2feb874e6fbc09130955a6f48-60-7`, `6be9186b074d51af7d1e0de91e153f98-60-7`

**🟥 Real (minor cardano-node bug) — node exits 1 via `Generic parse exception: ExitSuccess` when a `stop` fault lands during startup — now reproduced on a second image digest** *(carry-over from W36/W37; broadened)*

- **Explanation:** A relay restarted after a `stop` fault, and while cardano-node was still ~0.5–1 s into reading its config a second `stop` landed. The node reports the termination as a config-parse failure (`OtherParseException ExitSuccess`) and returns **exit code 1** despite its own message saying `ExitSuccess`, tripping `No unexpected container exits`. Previously seen only on digest `45857be8…` (relay2, again this week); relay3 now shows the identical signature twice on digest `007da778…`. Two distinct upstream builds behaving the same rules out "one bad image". Recovery was clean every time (relay3: 33/33 and 43/43 start/died cycles; relay2: 29/29 — exactly one cycle per run produced the wrong status), and the chain was unaffected.
- **Evidence** (run `6be9186b074d51af7d1e0de91e153f98-60-7`, relay3 — the stop → restart → stop race, verbatim; same shape in the other two runs):
  ```
  5813.8359 [fault_injector] {"fault":{"affected_nodes":["relay3"],"max_duration":9.4976,"name":"stop","type":"node"}}
  5824.6497 [relay3] Running cardano node ...
  5825.2023 [relay3] Node configuration: NodeConfiguration {ncSocketConfig = SocketConfig {...
  5825.2023 [relay3] OtherParseException ExitSuccess
  5825.2023 [relay3] cardano-node: Generic parse exception:
  5825.2131 [relay3] ExitSuccess
  5825.3399 [fault_injector] {"fault":{"affected_nodes":["relay3"],"max_duration":9.8180,"name":"stop","type":"node"}}
  5825.4814 [containers_meta] {"name":"relay3","container_exit_code":1,"event":"died",
             "image":"ghcr.io/intersectmbo/cardano-node@sha256:007da778998d0bdb043fb834c62b9da1c95e33610f31f6f9cccab29a945e2b99"}
  --- run 0e741b16…, relay2 ---
  3997.9832 [containers_meta] {"name":"relay2","container_exit_code":1,"event":"died",
             "image":"ghcr.io/intersectmbo/cardano-node@sha256:45857be8d86b314a05cd46d310b74b24e5f5870469f90c6464994a7f78142271"}
  ```
- **Pointer for `cfhal`:** File upstream against `IntersectMBO/cardano-node` — a SIGTERM during the config/startup phase should exit 0 (or 143), not 1 with a "Generic parse exception". Cite both digests; nothing to change in this repo (excluding relays from `stop` faults would silence it at the cost of real coverage — not recommended).
- **Runs:** `c7aa44c7e861a3e2356b101d7dc93b7c-60-7` (relay3, `007da778…`), `6be9186b074d51af7d1e0de91e153f98-60-7` (relay3, `007da778…`), `0e741b16fa4c37a652f38caf3135af2d-60-7` (relay2, `45857be8…`)

**🟦 Antithesis — `No Antithesis errors` failed in 1 run.** `bb78c40554fcefff72b23bbfb853cc53-60-7`

<details>
<summary><b>Suggested fix</b> (code paths in <code>cardano-foundation/cardano-node-antithesis</code>; local checkout dated 2026-07-31, line numbers may have drifted)</summary>

**Image freshness — three contributing causes, smallest fix first.**

1. **No scheduled build.** `.github/workflows/publish-images.yaml` triggers only on `workflow_dispatch`, `pull_request` → `main`, and `push` → `main`; `.github/workflows/cardano-node.yaml` launches runs every 6 h (`cron: '5 1,7,13,19 * * *'`). Add a nightly trigger — since the property needs just one container under 72 h, this alone clears it:
   ```yaml
   on:
     schedule:
       - cron: '0 2 * * *'   # nightly: keeps ≥1 container inside the 72 h window
   ```
2. **The push script skips existing images.** `scripts/push-cardano_node_master_images.sh` early-outs on digest-only pins (`Skipping: … (digest-only pin, no tag to resolve)`) and on tagged images already in the registry (`docker manifest inspect … && echo "… already in registry. Skipping."`). Gate that branch on a `FORCE_REBUILD` env var and set it for the scheduled trigger, otherwise the nightly job is a no-op.
3. **Nix images are stamped 1970.** No `created` attribute in any of the six `dockerTools.buildImage` calls (`grep -rn "created *=" --include=*.nix .` → 0 hits): `components/asteria-game/nix/docker-image.nix`, `components/sidecar/nix/docker-image.nix`, `components/tracer-sidecar/nix/docker-image.nix`, `components/tx-generator/nix/docker-image.nix`, `components/adversary/nix/docker-image.nix`, `components/asteria-stub/nix/docker-image.nix`. Add `created = "now";` to each `buildImage` attrset. Note this is deliberately impure (digest changes every build) — fine because the compose pins for these four images are already tags (`tx-generator:bf48615`, `sidecar:1ff6913`, `tracer-sidecar:5271661`, `asteria-game:bf48615`), not digests.

The property itself is an Antithesis built-in (no `Recent software version` / `days_old` / `container_age` hits in the repo); the 72 h threshold is not customer-tunable — the fix has to be a fresher container.

**Wrong exit status — digest ↔ service map** in `testnets/cardano_node_master/docker-compose.yaml`: `5ae211f9…` → `p1` (`x-cardano-node` anchor, ~line 2); `c3cbc5aa…` → `p2`, `relay1` (~81, ~108); **`45857be8…` → `p3`, `relay2`** (~90, ~119); **`007da778…` → `p4`, `relay3`** (~99, ~130). Both offending relays are covered; the same two digests back `p3`/`p4`, which never exhibited the exit — consistent with a startup-timing race in the binary rather than an image defect. No repo-side change recommended; upstream issue.

</details>

</details>

<details>
<summary><b>saratomaz</b> - project: <b>cardano_node_governance</b> - repo: <b>input-output-hk/cardano-node-tests-antithesis</b> — 🟢 Healthy functionally: no crashes, all governance invariants hold; three 🟨 to confirm (1/3 clean)</summary>

**What's happening:** 1 of 3 runs fully clean (all 144 properties passing under the full fault load — `chain_producing`, `relay_reachable_under_fault`, `govstate_well_formed`, `committee_quorum_maintained`, `treasury_withdrawal_no_overpay`, `Never: Cardano Node Errors/Critical`, no crashes, no unexpected exits). No setup failures this week (the W37 BLS-key typo and Dijkstra genesis drift did not recur). The two failing runs show one fork-depth blip whose mechanism is now visible in the logs, and two `Sometimes` liveness targets that were never reached. The three runs are on three different commits (`9fbebee6`, `0781c5a5`, `a2961e35`), so their property catalogs differ (146/148/144) and cross-run comparisons are not strictly apples-to-apples. Clean run: `0960be43df46d73db8477f285dba1281-60-7`.

**🟨 Potential bug — `cluster fork depth < k` violated once: a lagging relay tripped k=150, but it re-added the same block hash the producers had — tip spread, not a fork** *(carry-over from W37 in this project, now with a mechanism)*

- **Explanation:** Genesis sets `securityParam=150`. The `tracer-sidecar` fired once at vtime 8603.24 when `p1` — restarted 2 s earlier after a `node kill` — added block 2453 @ slot 42922 while the sidecar's most recent tip for `relay1` was slot 39939, ~2983 slots (≈170 blocks at this run's density) behind. But `relay1` had gone 600 s without reporting any tip during back-to-back `network partition ['ALL']` + continuous clogs, and when it did report it added the **identical hash** `p2` had added 592 s earlier — same chain, zero rollbacks in the 33k-line moment log, one `SwitchedToAFork`. All 5 counterexamples are the same instant (guest clock 0.97 ms apart, sibling branches). The run continued 1 h 22 m with no recurrence and every liveness property passing. This points at the sidecar measuring max-tip minus min-tip (which conflates replication lag with fork depth) rather than depth from a common ancestor.
- **Evidence** (run `46b81e8381e278112f52d0b892ebceb7-60-7`, tracer-sidecar tip stream + fault_injector, verbatim):
  ```
  8006.6  p2     added c6e3cfd1561aed21e51ba76fbd36e3b30811911828dbc7cf3f1cd32acb01e41e@39939 to current chain
  8560.81 fault_injector  network partition ['ALL']
  8566.08 fault_injector  node kill ['p1']
  8568.96 fault_injector  network partition ['ALL']
  8572.44 fault_injector  node kill ['p2']
  8590.82 fault_injector  node kill ['p1']
  8597.95 fault_injector  network restore ['ALL']
  8598.9  relay1 added c6e3cfd1561aed21e51ba76fbd36e3b30811911828dbc7cf3f1cd32acb01e41e@39939 to current chain   <-- 592 s late, SAME hash as p2
  8601.49 p1     Node configuration: NodeConfiguration {...}                                                       <-- p1 back up
  8603.2  p1     added 872363bf30a7fa9ea7ad92c73d11420af5642215991dbfcbe8b1db40f39205f0@42922 to current chain   <-- assertion fires
  antithesis_assert: always, condition=false, id="cluster fork depth < k"   (×5, same block/slot/host)
  ```
  Run-wide fault load: 4429 clog, 163 partition ['ALL'], 187 kill, 166 stop, 164 pause, 93 clock skip; `relay1` was never itself a fault target.
- **Pointer for `saratomaz`:** **Confirms real** if the sidecar computes depth from a common ancestor (not max-tip − min-tip) and still exceeds 150, or if it reproduces with the fault injector idle. **Clears it** if the sidecar is measuring tip spread or reading a stale `relay1` tip because tracer log delivery was clogged — then the fix is to exclude hosts with stale/unreported tips from the depth computation (or timestamp-gate tips before comparing).
- **Run:** `46b81e8381e278112f52d0b892ebceb7-60-7` (property passing with 0 counterexamples in the other two runs)

**🟨 Potential bug — `action_majority_reached` never true in one run (0 examples / 204 counterexamples): vote budget went to treasury withdrawals, not a submission failure**

- **Explanation:** An info action needs `majority: 7` of 13 voters (5 CC + 5 DReps + 3 SPOs). The assertion was evaluated once per recorded generic vote (204 = 78 CC + 77 DRep + 49 SPO) and `total` never reached 7. Submission works: every `vote_*_exits_zero` property passed with zero counterexamples and only 5 vote submits in the whole run failed transiently (all retried). The difference from the two passing runs is distribution — this run created 1370 info actions against ~204 generic votes (vs 911/306 and 840/331), while the composer put 1161 votes into treasury withdrawals (`treasury_withdrawal_majority_reached` passed with 966 examples). Votes were spread too thin to ever stack 7 on one action. Run-specific: the same property passed with 178 and 98 examples in the other two runs.
- **Evidence** (run `689c16b098b386410f2cf5d0ea4a3017-60-7`, `gov-cli.example`, verbatim):
  ```
  3036.83  voting yes as drep on 59eb880126c46fbb01545cb831c15c517cc3da1cf49d3056d00c59bed0f2f014#0
  3037.40  {"assert_type":"reachability","condition":true,"id":"vote_submitted"}
  3037.55  {"assert_type":"sometimes","condition":true,"id":"vote_recorded_drep"}
  3037.55  {"assert_type":"sometimes","condition":false,"details":{"cc":0,"drep":1,"spo":0},"id":"action_voted_by_all_roles"}
  3037.55  {"assert_type":"sometimes","condition":false,"details":{"majority":7,"total":1},"id":"action_majority_reached"}
  --- the only vote-submit errors in the run (5 total, all retried) ---
  3079.6   vote submit failed transiently for 16322cf8…: An error occurred running a CLI command
           `cardano-cli conway transaction submit --testnet-magic 42 --socket-path /state/node.socket --tx-file /work/vote_978163134_7667_tx.signed`
  --- same assertion in run 46b81e83… ---
           17 × (True, {"majority":7,"total":7})   3 × (False, {"majority":7,"total":6})
  ```
- **Pointer for `saratomaz`:** **Clears it** if raising the `parallel_driver_vote` weight relative to `parallel_driver_vote_treasury_withdrawal` (or capping concurrent live info actions) makes `action_majority_reached` pass consistently. **Confirms a real bug** only if votes accepted by the CLI never appear in gov-state for their action.
- **Run:** `689c16b098b386410f2cf5d0ea4a3017-60-7` (passing in `46b81e8381e278112f52d0b892ebceb7-60-7` and `0960be43df46d73db8477f285dba1281-60-7`)

**🟨 Potential bug — `action_near_expiry` unreachable by construction: runs cover ~4 epochs, actions created in epoch 1 never approach expiry (latent in all 3 runs)**

- **Explanation:** This `sometimes` assertion wants to observe an action nearing its expiry epoch. It was false all 690 times in the reported run with the identical payload `{"epoch":1,"near":0}` — and the same assertion's events in the other two runs are also uniformly `{"epoch":1,"near":0}`; it just isn't surfaced as a property there (catalog 146/144 vs 148). With `epochLength=15000` and ~4.6–4.8 slots/s of guest time, a 180-minute run covers roughly 4 epochs; setup completes at slot ~15092 (start of epoch 1), so actions created then expire around epoch 7–8 under the usual 6-epoch `govActionLifetime` — long after the run ends. `govActionLifetime` is not logged in the run, so this needs confirming. Test-design gap, not a node defect.
- **Evidence** (run `689c16b098b386410f2cf5d0ea4a3017-60-7`, verbatim):
  ```
  14.2     gov-configurator: genesis spec: securityParam=150 epochLength=15000
  3032.61  setup complete (cc_active=5 dreps=5)
  3032.99  {"assert_type":"sometimes","condition":false,"details":{"epoch":1,"near":0},"id":"action_near_expiry"}
  3037.2   p1 / p2 / p3 / relay1 all added ...@15092 to current chain      (slot 15092 = epoch 1 just begun)
  --- run 46b81e83…, later evaluations: 3045.3 … 3919.8  all False {"epoch":1,"near":0}
  --- run 0960be43…, 50 sampled evaluations:               all False {"epoch":1,"near":0}
  ```
- **Pointer for `saratomaz`:** **Clears it** if you confirm `govActionLifetime` and either shorten it in the testnet genesis or shorten `epochLength` so actions age out inside the run. **Confirms a real bug** if the lifetime is already short enough that actions should have reached expiry and gov-state still reports `near: 0`. Secondary: the property is absent from two runs' catalogs even though the assertion fires there — worth understanding so unreached `sometimes` targets aren't silently dropped between commits.
- **Run:** `689c16b098b386410f2cf5d0ea4a3017-60-7` (latent, same false payload, in `46b81e8381e278112f52d0b892ebceb7-60-7` and `0960be43df46d73db8477f285dba1281-60-7`)

</details>

<details>
<summary><b>wolf31o2</b> - project: <b>dingo-praos</b> - repo: <b>blinklabs-io/dingo</b> — 🔴 Fully blocked: configurator still incompatible with cardano-cli 11.0.0, 2nd consecutive week (0/5 clean, 5 incomplete)</summary>

**What's happening:** All 5 runs (09-14 → 09-16) died at environment setup with the byte-for-byte same root cause as all 11 W37 runs — the `configurator` container's post-generation key-validation step calls the top-level `cardano-cli stake-address`, which cardano-cli 11.0.0 removed, so pool 1's stake key fails validation, the container exits 1 and `docker-compose up` aborts before any node starts. Verified line-by-line on all 5 moment logs (only vtimes differ). No runs were submitted after 09-16, so no fix attempt is visible in-window. Zero test time obtained since 2026-09-09.

**🟥 Real (setup) — configurator incompatible with cardano-cli 11.0.0: `stake-address` is no longer a top-level subcommand** *(carry-over from W37, unchanged — 2nd week; 16 runs burned since 09-09)*

- **Explanation:** The `cardano-cli … create-testnet-data` phase succeeds ("Generating pool keys… 100%", "INFO: Complete"). The break is the configurator's own post-processing: after `copying utxo keys to /configs/utxo-keys` it shells out to `cardano-cli stake-address …` to verify each pool's key, gets the usage dump, and treats pool 1's `stake.vkey` as invalid. cardano-cli 11.0.0's top-level verbs are `address | key | node | hash | query | legacy | byron | conway | dijkstra | latest | …` — `stake-address` must be reached via an era verb. No `antithesis_error` codes or platform binaries appear in any of the five logs.
- **Evidence** (run `26c206c43b20207bc4396176d9e5667d-60-7`, verbatim; identical in the other four):
  ```
  14.281173 antithesis-configurator-1/info:  INFO: Using: cardano-cli 11.0.0
  14.281173 antithesis-configurator-1/info:  INFO: Using: cardano-node 11.0.
  15.494360 antithesis-configurator-1/info:  INFO: Complete
  15.918953 antithesis-configurator-1/info:  copying utxo keys to /configs/utxo-keys
  15.921502 antithesis-configurator-1/error: Invalid argument `stake-address'
  15.921503 antithesis-configurator-1/error: Usage: cardano-cli
  15.921503 antithesis-configurator-1/error:   ( address | key | node | hash | query | legacy
  15.921506 antithesis-configurator-1/error:   | byron | conway | dijkstra | latest | ... )
  15.931498 antithesis-configurator-1/error: generated delegation stake verification key is invalid: /tmp/testnet/pools/1/keys/stake.vkey
  16.178287 setup/error: Container antithesis-configurator-1  service "configurator" didn't complete successfully: exit 1
  16.180805 setup/error: Error: executing .../docker-compose -f /opt/config/docker-compose.yaml up -d: exit status 1
  16.431502 containers_meta: antithesis-configurator-1 "event":"died","container_exit_code":1,"image":"ghcr.io/blinklabs-io/dingo-configurator:main"
  ```
- **Pointer for `wolf31o2`:** The key-validation step in the `ghcr.io/blinklabs-io/dingo-configurator:main` entrypoint needs the era-scoped form (`cardano-cli latest stake-address …` or `conway stake-address …`), or pin the configurator to a cardano-cli that still accepts the bare command. Re-submit one run to confirm the configurator completes before queueing more — nothing behind it has been exercised since 09-09.
- **Runs:** `26c206c43b20207bc4396176d9e5667d-60-7`, `23af4185e6db9d380c46e72ce60513e4-60-7`, `f2188adc4afccc3f6efeececd6469889-60-7`, `f4cde5dbdd85ab279064edb6e228f895-60-7`, `bc202e9bdebb08ebf2e5898c390f9f74-60-7`

</details>

<details>
<summary><b>wolf31o2</b> - project: <b>leios-devnet</b> - repo: <b>input-output-hk/ouroboros-leios</b> — 🔴 Fully blocked: dingo networkMagic 164 collision, 6th consecutive week (0/1 clean, 1 incomplete) — <b>verified fix from W36 still unapplied</b></summary>

**What's happening:** The single run this week died 34 ms after `dingo1` started, on the identical network-identity conflict seen every week since W33. The three init jobs (`init-dingo1` exit 0) completed cleanly — the fault is purely the runtime env of the `dingo1` service. The failure_moment is exactly the `died dingo1 exit=1` event. This week's log also surfaces a second, latent problem: the dingo image is built without CGO, so the Antithesis Go SDK cannot link `libvoidstar.so` and coverage-guided fuzzing will stay disabled even after the crash is fixed.

**🟥 Real (client/SUT) — `dingo1` aborts at startup: networkMagic 164 claimed by both `preview` and the `musashi` prototype** *(carry-over from W33–W37, unfixed — 6th consecutive week; 14 runs burned on this since W33)*

- **Explanation:** Both dingo env blocks set `CARDANO_NETWORK_MAGIC: '164'` with no `CARDANO_NETWORK` name, so dingo infers the network from the magic and hits the preview/Musashi ambiguity; it hard-fails because Musashi disables consensus and ledger validation. With `dingo1` dead, compose setup never completes and the run ends `incomplete` with zero test signal.
- **Evidence** (run `334f8f296372a1b164a910facf6f751a-60-7`, verbatim):
  ```
  15.533260 [dingo1/info]  [entrypoint] Starting dingo serve --logging-level warn
  15.567177 [dingo1/error] 2026/09/15 12:54:22 ERROR invalid configuration: network identity
    conflict: network "preview" with networkMagic 164 identifies both the "preview" network and the
    Musashi prototype network (name "musashi", magic 164); the Musashi prototype disables consensus
    and ledger validation and must not be reachable from a standard network configuration
  15.605815 containers_meta  start dingo1
  15.607818 containers_meta  died  dingo1 exit=1        <-- failure_moment
  ```
- **Pointer for `wolf31o2`:** The one-line fix verified against dingo source in the [W36 report](Antithesis-Report-2026-W36) is still unapplied — `CARDANO_NETWORK: leios-devnet` in the dingo env blocks. Your own `antithesis/docker-compose.immdb.yaml` already does exactly this (`CARDANO_NETWORK: devnet`); the pattern just never reached the two devnet composes. Re-submit one run to confirm dingo1 stays up before queueing more.
- **Run:** `334f8f296372a1b164a910facf6f751a-60-7`

**🟥 Real (build) — dingo image built with `CGO_ENABLED=0`: the Antithesis Go SDK cannot link `libvoidstar.so`, so coverage guidance and thread pausing are off** *(new this week; latent behind the crash)*

- **Explanation:** At vtime 15.55 — before the crash — the SDK emits a failing `must_hit` assertion stating the binary lacks CGO. Once the networkMagic fix lands, every run would proceed without coverage-guided exploration.
- **Evidence** (run `334f8f296372a1b164a910facf6f751a-60-7`, Go SDK 0.8.0, verbatim):
  ```
  15.5498 [dingo1] antithesis_assert must_hit: "This binary was built without CGO enabled, which is required for
    coverage-guided fuzzing and thread pausing. Rebuild with CGO_ENABLED=1 so the SDK can link /usr/lib/libvoidstar.so"
  ```
- **Pointer for `wolf31o2`:** Rebuild the `dingo:main-antithesis` image with `CGO_ENABLED=1` in the same change as the networkMagic fix, so the first successful run is also a guided one.
- **Run:** `334f8f296372a1b164a910facf6f751a-60-7`

<details>
<summary><b>Suggested fix</b> (code paths in <code>input-output-hk/ouroboros-leios</code>; unchanged from W36/W37, root cause re-verified this week; local checkout dated 2026-09-08)</summary>

In the `dingo1` `environment:` block of both files, add the explicit network name alongside the magic:

- `antithesis/testnets/leios-devnet/docker-compose.yaml` (~line 212)
- `antithesis/docker-compose.devnet.yaml` (~line 213)

```yaml
      CARDANO_NETWORK: leios-devnet
      CARDANO_NETWORK_MAGIC: '164'
```

A custom (unregistered) name + magic 164 is dingo's documented private-mirror configuration; consensus/ledger validation stays on. `antithesis/docker-compose.immdb.yaml` (~line 210) already carries `CARDANO_NETWORK: devnet` — same pattern. **Do not set the name to `musashi`** — a full Musashi identity match switches on the consensus/ledger bypasses. Alternatives (pin `x-dingo-image` to a pre-Musashi digest; move the devnet off magic 164 entirely) are in the [W36 report](Antithesis-Report-2026-W36).

**New this week:** rebuild the dingo image with `CGO_ENABLED=1` so the Antithesis Go SDK links `/usr/lib/libvoidstar.so`.

</details>

</details>

---

## Antithesis issues (consolidated)

| Project · owner | Issue |
|---|---|
| `cardano-foundation/cardano-node-antithesis` · cfhal | ⚠️ `No Antithesis errors` ×1 · `bb78c40554fcefff72b23bbfb853cc53-60-7` |
