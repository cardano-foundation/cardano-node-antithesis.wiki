# Antithesis platform report — 2026-W31

**Analyzed window:** 2026-07-27 → 2026-08-02 (UTC) · **42 runs** across **5 projects** · tenant `pragma` · antithesis `v56-17`

Cadence and publish path: [Antithesis-Reports](Antithesis-Reports).

Project-first triage separating **real client/SUT bugs**, **potential bugs**, and **genuine Antithesis-platform faults**. All run IDs are printed in full; no authenticated report URLs (open reports from the tenant UI by run ID).

---

## Projects at a glance

| Project · directory | Owner | Runs | Clean | Incomplete | State |
|---|---|---:|---:|---:|---|
| `input-output-hk/ouroboros-leios` · `leios-devnet` | wolf31o2 | 1 | 0 | 0 | 🔴 Node bug (fully blocked) |
| `cardano-foundation/cardano-node-antithesis` · `cardano_amaru` | cfhal | 5 | 0 | 0 | 🔴 Node bug |
| `cardano-foundation/cardano-node-antithesis` · `cardano_node_master` | cfhal | 28 | 22 | 0 | 🟠 Node bug · 🟦 Antithesis |
| `blinklabs-io/dingo` · `dingo-praos` | wolf31o2 | 4 | 0 | 2 | 🔴 Setup issues (harness-blocked) |
| `input-output-hk/cardano-node-tests-antithesis` · `cardano_node_governance` | saratomaz | 4 | 0 | 2 | 🟠 Setup issues (image auth) |

**Legend:** 🟥 **Real** (client/SUT bug or misconfig) · 🟨 **Potential bug** (unconfirmed / transient-under-fault) · 🟦 **Antithesis** (platform fault)

**Cross-cutting this week:** the `cluster fork depth < k` assertion misbehaves in **both** `cardano_amaru` and `cardano_node_governance` (see those sections) — worth reviewing the shared assertion implementation once rather than per-project.

---

## Per-project detail (worst first)

<details>
<summary>🔴 <b>input-output-hk/ouroboros-leios · leios-devnet</b> — owner <b>wolf31o2</b> — Node bug: era mismatch stalls the pipeline (new project, fundamentally blocked)</summary>

**What's happening:** New Leios devnet. The `dingo1` node runs in the **Conway** era but the tx generator submits **Dijkstra**-era transactions, so every block-batch is rejected and the pipeline restarts in a tight loop. Block production plateaus after ~1 minute, which cascades into 274 failing properties (diffusion latency, chain divergence, output volume). Leios itself never activates (EBs/votes = 0 all run). Single run, 78 passing / 274 failing. Not an Antithesis fault (all 4 meta-properties pass).

**🟥 Real (client/SUT) — Conway-vs-Dijkstra era mismatch stalls block production**

- **Explanation:** `dingo1` rejects every tx with an era mismatch and restarts the pipeline; earliest at vtime 25.9 (before any fault), 7677/~9200 occurrences with `active_faults:{}` → deterministic config bug, not fault-induced. This single WARN is also 3479/3483 of dingo1's log lines (source of the output-volume failure).
- **Evidence:**
  ```
  level=WARN msg="block processing failed, restarting pipeline"
    error="process block batch: The era of the node and the tx do not match.
    The node is running in the Conway era, but the transaction is for the Dijkstra era."
  # Praos block diffusion p95 latency < 5000ms — collapses after startup:
  iter 4 (21:57:45): p95=76.7ms     PASS
  iter 8 (21:58:26): p95=71769.5ms  <-- blows past 5s (CE values up to 748,952ms)
  ```
  Downstream failures from this one cause: `Praos block diffusion p95 latency < 5000ms` (274 CE), `Chain tip divergence < k=10 slots` (52 CE), `Customer output volume` (200.2 MB/core-hour, threshold 200).
- **Pointer for wolf31o2:** Align the node's protocol/genesis era with the `tx-firehose` generator (or vice-versa) so blocks process instead of restarting. This is the single upstream fix — it clears the latency, divergence, and output-volume failures at once.

**🟥 Real (client/SUT) — Leios protocol never activates**

- **Explanation:** The `analysis` container shows Leios counters stuck at zero the entire run. `Leios endorser blocks (EBs) were created` and `Leios votes were created` (both `Sometimes`) got 0 examples / 52 CE; `Leios certifications observed on every pool` never saw all pools.
- **Evidence:**
  ```
  Leios: EBs=0, votes=0, announcements=1-2, certifications=1
  TPS: praos=..., leios=0    (every iteration vtime 51 → 831+)
  ```
- **Pointer for wolf31o2:** Likely downstream of the stalled pipeline, but confirm whether Leios EB/vote generation is even expected to be enabled in this devnet build — currently it produces nothing all run.
- **Run ID:** `049e5c6aa1f06d97ed35b3d28a46bbd8-56-17`

**🟨 Potential bug — `All received blocks were created by a known node` (5 CE / 52 ex)**

- **Explanation:** Mostly passes; 5 rare failures coinciding with `orphan_blocks` ticking 0→1. Not conclusively tied to an unknown producer vs. a pipeline-restart artifact.
- **Pointer for wolf31o2:** Confirm whether the counterexample block issuer is genuinely outside the known-node set before treating as a safety bug (likely clears once the era mismatch is fixed).
- **Run ID:** `049e5c6aa1f06d97ed35b3d28a46bbd8-56-17`

</details>

<details>
<summary>🔴 <b>cardano-foundation/cardano-node-antithesis · cardano_amaru</b> — owner <b>cfhal</b> — Node bug: two new real Amaru crashes (0/5 clean)</summary>

**What's happening:** Amaru relays crash on a deterministic epoch-transition rewards miscalculation and a consensus fork-rollback error — both reproduce with zero faults active. 0 of 5 runs clean. The prior-week `connection.rs:182` unimplemented-Responder panic is **gone**; the early consumer-tip liveness gap stays fixed (passing in all 5). No Antithesis-platform signal.

**🟥 Real (client/SUT) — Amaru rewards-discrepancy panic at epoch transition (`No unexpected container exits`)**

- **Explanation:** Amaru (v10.11.0) panics during the epoch 3→4 transition on a rewards-total mismatch (fixed 1,020,000,000-lovelace shortfall), exits code 1, and crash-loops. Both relays hit identical numbers across runs → deterministic ledger arithmetic bug, not fault-induced.
- **Evidence:**
  ```
  thread 'tokio-rt-worker' (25) panicked at crates/amaru-ledger/src/store/epoch_transition.rs:71:13:
  discrepancy between expected total rewards (=1617230769226) and actual total rewards (=1616210769226)
  container amaru-relay-1 ... container_exit_code:1, event:"died", image: ghcr.io/lambdasistemi/amaru-bootstrap-producer@sha256:72906da...
  ```
- **Pointer for cfhal:** File against the Amaru repo — `crates/amaru-ledger/src/store/epoch_transition.rs:71` reward-total assertion fails on the epoch 3→4 transition with a fixed shortfall; deterministic, reproduces without faults.
- **Run IDs:** `0ed9a9d12a80add4184d8c32777ddfd5-56-17` (relay-1 61126 CE / relay-2 62978; moment `input_hash=3391301672455568940 vtime=851.8136622183956`), `33fbed3c3740e86c07fd42ededfab18d-56-17` (59305/59896), `ab36fa1b69fd1b65fabfed275de38a63-56-17` (6/7), `a24bc0aed3c46563dfda0f06b34d802f-56-17` (11/11)

**🟥 Real (client/SUT) — Amaru consensus dies on "roll back in the future" (`no fatal amaru consensus logs`)**

- **Explanation:** Consensus tries to switch to a fork whose rollback point is *ahead* of the volatile tip, fails validation, and the consensus task terminates. Occurs with `active_faults:{}`.
- **Evidence:**
  ```
  WARN amaru_consensus::stages::validate_block: failed to validate the new block ... err=BlockValidationError: attempted roll back in the future: rollback point = 1318..., volatile tip = 1236..., immutable_tip = 1236...
  WARN amaru_pure_stage::tokio: stage `validate_block-7` terminated
  ERROR amaru::cmd::node::run: Consensus died, this should not happen! Please report this incl. preceding logs to the Amaru team.
  ```
- **Pointer for cfhal:** Amaru `validate_block` fork-switch accepts a rollback point beyond the current volatile/immutable tip and kills consensus. Reproduces with no fault active.
- **Run IDs:** `ab36fa1b69fd1b65fabfed275de38a63-56-17` (48 CE), `a24bc0aed3c46563dfda0f06b34d802f-56-17` (49 CE), `aefdc3b63312438bbf8c4be215004018-56-17` (46 CE)

**🟨 Potential bug — `cluster fork depth < k` never records a passing evaluation**

- **Explanation:** `AlwaysOrUnreachable` with `example_count=0` in **all 5 runs** (1–3 CE each) — same prior-week pattern, counterexample lands on a plain node restart / `build_ledger` log, no observable deep fork. Almost certainly a mis-implemented workload assertion (value unavailable/negative), not a real >k fork. **Same assertion is also failing in `cardano_node_governance` this week** — review once, centrally.
- **Pointer for cfhal:** Review the fork-depth-vs-`k` computation (`consensus_security_param=20`); with `example_count` perpetually 0 it never evaluates true. Confirm against a known-good deep-fork scenario before treating as a real safety finding.
- **Run IDs:** all 5 (`0ed9…` 1 CE, `33fb…` 3, `ab36…` 3, `a24b…` 1, `aefd…` 2)

**Cross-cutting:** two distinct real Amaru bugs (rewards panic; consensus fork-rollback death) dominate; both reproduce independent of fault injection. Per-run severity: `0ed9…` & `33fb…` = rewards-panic crash loop (severe); `ab36…` & `a24b…` = both crashes; `aefd…` = consensus-death only.

</details>

<details>
<summary>🟠 <b>cardano-foundation/cardano-node-antithesis · cardano_node_master</b> — owner <b>cfhal</b> — Node bug + Antithesis callout (22/28 clean)</summary>

**What's happening:** 22 of 28 runs fully clean (65/65 props incl. all 4 meta-properties). The other 6 split into a real node crash under fault-induced restart (3), the `No Antithesis errors` meta-property failing (2 → Antithesis-side), and one transient startup command failure (1). This is a **regression vs. the prior all-clean baseline** — the node crash only surfaces now that fault-induced restarts hit the shutdown-during-startup path.

**🟥 Real (client/SUT) — cardano-node exits code 1 with "Generic parse exception: ExitSuccess" on fault-induced restart**

- **Explanation:** On a fault-driven restart, a graceful shutdown (`ExitSuccess`) arriving while the node is still parsing config during startup is caught by the generic parse-exception handler; the process exits **code 1 instead of 0**. Follows preceding `137` (SIGKILL) deaths + active `node_pause`/`network_clog` faults.
- **Evidence:**
  ```
  p3  stream=error  OtherParseException ExitSuccess
  p3  stream=error  cardano-node: Generic parse exception:
  p3  stream=error  ExitSuccess
  containers_meta  name=p3  container_exit_code=1  event=died
    image: ghcr.io/intersectmbo/cardano-node@sha256:45857be8...142271
    active_faults: {network_clog@4187.68, node_pause p1@4182.83}
  ```
- **Pointer for cfhal:** File against intersectmbo/cardano-node (shutdown/startup signal handling) — `ExitSuccess` during config parse should exit 0, not raise a parse exception. Only surfaces under fault-induced rapid restarts.
- **Run IDs:** `ae8090853a7c5cdb565af5b20eb39101-56-17` (p3, vtime 4187.84, `input_hash=2866948722005240384`), `d32b058e159c1994103ffc3815b42672-56-17` (relay2, vtime 4643.96), `5e963ce0ac7ba1b47b84a19fa4003650-56-17` (p3, vtime 3757.13)

**🟦 Antithesis — `No Antithesis errors` meta-property failing**

- **Explanation:** The meta-property that aggregates errors from Antithesis system components is Failing in 2 runs. Counterexamples map to no SUT container log line at their vtime (telemetry event); surrounding stderr is benign (`setup` compose messages, SDK reachability lines); no `3xxx` error or node panic. Its own description: failures "could represent misconfiguration of your system, or could reflect a bug in Antithesis itself." Conservative call — no SUT cause is visible, so it's surfaced as Antithesis-side to verify.
- **Evidence:**
  ```
  name: No Antithesis errors   status: Failing
  3424bbd2…: CE vtime 5705.0953 (input_hash 3798403452747512293)
  a1c271bf…: 2 CE, first vtime 1178.7032 (input_hash -1029536828972437058)
  ```
- **Pointer for cfhal:** Not a cardano-node bug — no SUT error underlies it. Flag to the Antithesis team to identify which internal component logged the error in these two runs; no customer action expected.
- **Run IDs:** `3424bbd21561afa856fc082096984683-56-17`, `a1c271bf46c24d9cbd1fa5c441a89599-56-17`

**🟨 Potential bug — asteria bootstrap command exits nonzero once at startup (broken pipe)**

- **Explanation:** `Commands finish with zero exit code` / `asteria-game/serial_driver_asteria_bootstrap.sh`: 44,939 passing examples, **1 CE** at vtime 131.95 — a single broken-pipe against the node during the initial bootstrap race, then clean thereafter. Recovers immediately.
- **Evidence:**
  ```
  130.898  asteria-game.example  error  Error: Os { code: 32, kind: BrokenPipe, message: "Broken pipe" }
  131.951  antithesis_test_composer  (serial_driver_asteria_bootstrap.sh nonzero exit)
  ```
- **Pointer for cfhal:** Harden `serial_driver_asteria_bootstrap.sh` to retry/tolerate a broken pipe while the node socket is still initializing, or gate bootstrap on node readiness. Benign if it only ever fires in the first ~2 min.
- **Run ID:** `8efd9e01552b77d2f29ea47dbd911fb2-56-17`

**Roll-up:** 22 clean · node exit-1 (3) · `No Antithesis errors` (2) · transient startup cmd (1).

</details>

<details>
<summary>🔴 <b>blinklabs-io/dingo · dingo-praos</b> — owner <b>wolf31o2</b> — Setup issues: harness-blocked, txpump bug recurs unfixed (0/4 clean)</summary>

**What's happening:** The dingo node forges blocks and the chain grows in every run — the **SUT is healthy** — but the harness around it is broken: `txpump` can't reach the node (prior-week loopback bug, **still not fixed**, all 4 runs), and the `analysis` workload doesn't observe the blocks the node actually produces. Net: node never meaningfully exercised, liveness props fail, output volume excessive. Not an Antithesis fault (`No Antithesis errors` / `No Antithesis session errors` both pass).

**🟥 Real (client/SUT) — txpump cannot reach dingo's node-to-client port (loopback bind) — RECURS from W30**

- **Explanation:** dingo binds the node-to-client port `3002` to `127.0.0.1` only; the cross-container `txpump` gets connection-refused every batch → zero transactions submitted all run. The relay port `3001` binds `0.0.0.0` (peers converge fine). This is the exact prior-week bug, unfixed.
- **Evidence:**
  ```
  # dingo p1 config: BindAddr:0.0.0.0  PrivateBindAddr:127.0.0.1  PrivatePort:3002  RelayPort:3001
  msg="listening for ouroboros node-to-client connections on 127.0.0.1:3002"
  # txpump (repeated thousands of times):
  level=ERROR msg="failed to connect to primary node, trying fallback" primary="p1.example:3002" err="dial tcp p1.example:3002: dial tcp 10.89.0.4:3002: connect: connection refused"
  level=ERROR msg="fallback connection also failed, skipping batch" fallback="" err="no fallback node address configured"
  ```
- **Pointer for wolf31o2:** Bind dingo's node-to-client port to `0.0.0.0` (or point txpump at a socket dingo actually listens on), and give txpump a retry backoff — it currently hot-loops with no delay. Check `internal/test/antithesis/testnets/dingo-praos` compose/config and dingo's `PrivateBindAddr` default.
- **Run IDs:** all 4 — `f07cf2095567532cd608e178a5f2770b-56-17`, `8e65eca704f83ebedad4a9e0421f3b2f-56-17`, `0dd20a520a58303e49168a6569b0c640-56-17`, `018d0fa80e04ef4c0354e6ec02f68979-56-17`

**🟥 Real (workload / false-negative) — analysis reports zero blocks though the chain IS forging**

- **Explanation:** The node genuinely forges blocks (`source=forged`, tip advancing) yet the `analysis` container reports 0 for everything — an analysis-workload parser bug, not a dingo chain bug. Two `Always` props pass only *vacuously* (nothing observed); the `Sometimes` liveness props fail. It also can't read the txpump log (permission denied).
- **Evidence:**
  ```
  # antithesis-p1-1 — real block production:
  msg="chain extended, new tip: 3c682c7...757d4 at slot 15" source=forged
  # antithesis-analysis-1 — counters stuck at 0:
  chain-growth        Sometimes condition=false details={"total_blocks_forged":0}
  pool-produced-block Sometimes condition=false details={"block_count":0,"node_id":"p1"}
  level=WARN msg="cannot open log file" path="/logs/txpump.log" err="open /logs/txpump.log: permission denied"
  ```
- **Pointer for wolf31o2:** In the analysis workload (`internal/test/antithesis/internal/analysis/…`): (a) teach the parser to recognize dingo's `"chain extended … source=forged"` line so `chain-growth`/`pool-produced-block` stop false-failing; (b) fix `/logs/txpump.log` volume permissions. mempool/delegations/governance will populate once Finding 1 lands.
- **Run IDs:** completed runs `f07cf2095567532cd608e178a5f2770b-56-17`, `8e65eca704f83ebedad4a9e0421f3b2f-56-17`

**🟥 Real (client) — Customer output volume exceeded (same root cause as F1)**

- **Explanation:** txpump's back-to-back connection-refused/skipping-batch ERROR pair with no backoff floods the logs.
- **Evidence:**
  ```
  f07cf209… : 372.9 MB/core-hour (18,053 MB / 48.41 h)  FAIL   (ceiling 200)
  8e65eca7… : 292.5 MB/core-hour (14,249 MB / 48.72 h)  FAIL
  ```
- **Pointer for wolf31o2:** Fixing Finding 1 + adding txpump backoff removes this.
- **Run IDs:** `f07cf2095567532cd608e178a5f2770b-56-17`, `8e65eca704f83ebedad4a9e0421f3b2f-56-17`

**Incomplete runs — `0dd20a520a58303e49168a6569b0c640-56-17`, `018d0fa80e04ef4c0354e6ec02f68979-56-17`:** both built cleanly (`[STATUS] {"ready": true}`) with real (non-zero) failure moments (`0dd2…` `input_hash=-8876433003241661170 vtime=584.74`; `018d…` `input_hash=-6228835666807828132 vtime=1813.88`). Moment logs show **no SUT crash** — node forging normally, windows dominated by the txpump refused-connection flood. Exact terminal trigger couldn't be pinned from the (spam-dominated) moment window; the WASM triage report is the known headless dead-end here. **Classification: Real / harness-side, not Antithesis.** To confirm the precise incomplete trigger, a human should open the report: `snouty runs show 0dd20a520a58303e49168a6569b0c640-56-17 --web` / `… 018d0fa80e04ef4c0354e6ec02f68979-56-17 --web`.

</details>

<details>
<summary>🟠 <b>input-output-hk/cardano-node-tests-antithesis · cardano_node_governance</b> — owner <b>saratomaz</b> — Setup issues: 2 runs build-blocked on unauthorized image (new project)</summary>

**What's happening:** New governance-focused testnet. 2 of 4 runs never built — the `cardano-node-master` image at GHCR returns `unauthorized`. The 2 that ran are green on all governance/voting properties and all Antithesis meta-properties, except a reproducible zero-fault `cluster fork depth < k` failure and a coverage-gap `action_near_expiry` miss. Not an Antithesis-platform problem.

**🟥 Real (client) — image pull unauthorized (build never started)**

- **Explanation:** Identical `4001` in both incomplete runs — build aborts before any workload; degenerate `0/0` moment (build failure, not a SUT moment).
- **Evidence:**
  ```
  [STATUS] {"antithesis_error":{"code":4001,"message":"The provided image definition could not resolve to a reachable image: 'cardano-node-master' {digest:sha256:6f47444863e3839cf59a7f4d48a9655a292f0147d9117d661cffde617ad2b2ed,name:cardano-node-master,registry:ghcr.io/saratomaz/cardano-node-tests-antithesis}
  Error: ... unable to retrieve auth token: invalid username/password: unauthorized"}}
  ```
- **Pointer for saratomaz:** Make the `cardano-node-master` package at `ghcr.io/saratomaz/cardano-node-tests-antithesis` public (or grant the Antithesis pull token access) and confirm digest `sha256:6f4744…2b2ed` is actually pushed there. 4xxx = client-side.
- **Run IDs:** `59c1bd056fa0d4b066f524af9a49ded5-56-17`, `b39483e20f35492d6cd39244a482cf7f-56-17`

**🟨 Potential bug — `cluster fork depth < k` failing (zero-fault, reproducible)**

- **Explanation:** `always` assertion from the tracer-sidecar; `condition:false` = computed fork/reorg depth ≥ k, every CE with `active_faults:{}`. Related `cluster fork observed` / `SwitchedToAFork` and all node-error/crash props PASS, so forks are expected and the node logs nothing abnormal — only the *depth* threshold trips, persistently (re-fires on the same tip across consecutive CEs). Leans real but not confirmed SUT-vs-harness. **Same assertion also misbehaving in `cardano_amaru`** — review the shared implementation once.
- **Evidence:**
  ```
  antithesis_assert assert_type=always condition=false id="cluster fork depth < k"
  data.kind=AddedToCurrentChain newtip=7776a902…@27002 blockNo=1972 slotNo=27002 host=p2  active_faults={}
  ```
- **Pointer for saratomaz:** Confirm real vs. harness — what `k` does the sidecar use for this testnet, and does the fork-depth computation account for bootstrap/genesis? Adding the *computed depth* and abandoned-vs-adopted tips to the assertion `details` would make this decisively triageable next run.
- **Run IDs:** `281ebb953beed73fb06c304a18fe97ab-56-17` (1 CE, `input_hash=-7668322197158730778 vtime=3921.87`), `e7d881c298e67945645dd13410858b9e-56-17` (13 CE, `input_hash=-3357480240361778664 vtime=5419.18`)

**🟥 Real (workload coverage gap, not a defect) — `action_near_expiry` never reached**

- **Explanation:** `Sometimes` property that fails only because the state was never reached — the run never advanced past epoch 1, so no governance action approached expiry. Passes in the other completed run → run-length variance, not a bug.
- **Evidence:**
  ```
  antithesis_assert assert_type=sometimes condition=false id="action_near_expiry" details={"epoch":1,"near":0}
  ```
- **Pointer for saratomaz:** Ensure runs advance enough epochs (longer duration, faster epoch config, or shorter action lifetimes) for a governance action to approach expiry. Workload-tuning item.
- **Run ID:** `e7d881c298e67945645dd13410858b9e-56-17`

**Clean detail:** `281ebb95…` 87/88 passing (only fork-depth fails); `e7d881c2…` 86/88 (fork-depth + action_near_expiry). All governance/voting properties and all Antithesis meta-properties pass in both.

</details>

---

## Antithesis issues (consolidated)

| Project · owner | Status |
|---|---|
| `input-output-hk/ouroboros-leios` (`leios-devnet`) · wolf31o2 | ✅ No issues (all 4 meta-properties passed) |
| `cardano-foundation/cardano-node-antithesis` (`cardano_amaru`) · cfhal | ✅ No issues (meta-properties passed in all 5) |
| `cardano-foundation/cardano-node-antithesis` (`cardano_node_master`) · cfhal | ⚠️ `No Antithesis errors` meta-property failing, no SUT cause visible — **verify Antithesis-side** · `3424bbd21561afa856fc082096984683-56-17`, `a1c271bf46c24d9cbd1fa5c441a89599-56-17` |
| `blinklabs-io/dingo` (`dingo-praos`) · wolf31o2 | ✅ No issues |
| `input-output-hk/cardano-node-tests-antithesis` (`cardano_node_governance`) · saratomaz | ✅ No issues (all meta-properties passed) |

---

## Footer

- **Not analyzed (in-progress):** none — no `in_progress` runs fell in the window.
- **Incomplete runs** (`dingo-praos` ×2, `cardano_node_governance` ×2) **were** triaged via the incomplete decision tree, not skipped. The governance pair are `4001` build failures; the dingo pair built `ready:true` and are harness-blocked (soft callout — need a human report read to pin the exact terminal moment).
- **Exclusion note:** runs created before `2026-07-27T00:00:00Z` or on/after `2026-08-03T00:00:00Z` are outside this window and were excluded. `snouty runs list -n 2000` returned all runs; 42 fell in-window.
- **Next-step offers:** `antithesis-query-logs` to confirm fault-independence of the amaru rewards panic and the node_master exit-1 crash; `antithesis-workload` to fix the dingo analysis parser + the shared `cluster fork depth < k` assertion; `antithesis-debug` (MVD) on the amaru `epoch_transition.rs:71` moment or the leios era-mismatch moment for interactive state inspection.
