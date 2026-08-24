# Antithesis platform report — 2026-W34

**Analyzed window:** 2026-08-17 → 2026-08-23 (UTC) · **41 runs** across **8 projects** (all 41 triaged: 37 completed + 4 incomplete; 0 cancelled, 0 in-progress) · tenant `pragma` · antithesis `v59-13` (single cohort)

Cadence and publish path: [Antithesis-Reports](Antithesis-Reports).

Project-first triage separating **real client/SUT bugs**, **potential bugs**, and **genuine Antithesis-platform faults**. All run IDs are printed in full; no authenticated report URLs (open reports from the tenant UI by run ID).

---

## Projects at a glance

| Project · directory | Owner | Runs | Clean | Incomplete | State |
|---|---|---:|---:|---:|---|
| `input-output-hk/ouroboros-leios` · `leios-devnet` | wolf31o2 | 2 | 0 | 2 | 🔴 Fully blocked (networkMagic collision — **unfixed since W33**) |
| `cyber-castellum/dwarf` · `cardano_amaru_dwarf_runtime` | j-gainsec | 1 | 0 | 1 | 🔴 Fully blocked (GHCR pull unauthorized) |
| *(unattributed — no run description)* | unknown | 1 | 0 | 1 | 🔴 Fully blocked (config image tag `latest` missing) |
| `cyber-castellum/dwarf` · `cardano_amaru_adversarial` | j-gainsec | 4 | 0 | 0 | 🔴 Node bug (**amaru rejects valid fees**) + setup issues |
| `cyber-castellum/dwarf` · `upstream_amaru_control` | j-gainsec | 1 | 0 | 0 | 🔴 Node bug (**amaru epoch-transition panic ×2249**) |
| `cardano-foundation/cardano-node-antithesis` · `cardano_node_master` | cfhal | 28 | 0 | 0 | 🟠 Node bug (2 restart-path crashes) + 🟦 Antithesis meta ×3 |
| `cyber-castellum/dwarf` · `cardano_node_dwarf` | j-gainsec | 1 | 0 | 0 | 🟠 Setup issues (header seeding + CPU ceiling) |
| `input-output-hk/cardano-node-tests-antithesis` · `cardano_node_governance` | saratomaz | 3 | 0 | 0 | 🟠 Setup issues (setup eats the epoch budget) + 🟦 Antithesis meta ×1 |

**Legend:** 🟥 **Real** (client/SUT bug or misconfig) · 🟨 **Potential bug** (unconfirmed / transient-under-fault) · 🟦 **Antithesis** (platform fault)

**Zero clean runs this week — 0 of 37 completed runs had no failing property.** That is a step down from W32 (19/20 clean) and W33 (3/13), and it is mostly *not* new node breakage: 28 of the 37 fail only on CI-freshness metadata. But it does mean there is no green baseline anywhere on the tenant right now.

**Biggest new finding:** `cardano_amaru_adversarial` caught a hard **amaru-vs-cardano-node phase-1 divergence** — amaru rejects transactions at *and above* the minimum fee that cardano-node accepts, with zero faults active. See that project's section; this is the highest-value bug of the week.

**Three carry-overs got worse, not better:**
- The **leios `networkMagic 164` collision** reported in W33 is unfixed — 2 more runs burned (4 total across two weeks), still zero test signal from that project.
- **`Recent software version provided`** now fails in **all 28** master runs (W33: 9), and the root cause is now understood as two stacked problems (epoch-0 image timestamps + re-launching an aged commit).
- **`action_near_expiry`** misses for the **4th consecutive week** (W31 → W34), now in all 3 governance runs. Root cause is finally pinned: `first_setup.py` consumes ~50 min of virtual time per run, so the cluster never leaves epoch 1.

**Also back after a clean W33:** the **exit-1 container-crash** class (W31 ×3, W32 ×1, W33 ×0) recurred in 4 projects this week, and **`cluster fork depth < k`** (clean in W33) tripped in 3 projects.

**Amaru is now under test from two directions** and both found real defects: the `upstream_amaru_control` panic and the `cardano_amaru_adversarial` fee divergence are independent bugs in the same implementation.

---

## Per-project detail (worst first)

<details>
<summary>🔴 <b>input-output-hk/ouroboros-leios · leios-devnet</b> — owner <b>wolf31o2</b> — Fully blocked: same networkMagic collision as W33, still unfixed (0/2 clean, 2 incomplete)</summary>

**What's happening:** Both runs built cleanly (`[STATUS] {"ready": true}`) and then died ~6 minutes into a 60-minute run because `dingo1` aborts on startup with its own config-validation error. Identical to the two runs reported in W33 — **4-for-4 across two weeks**, fully deterministic, and the fix has not been applied. Decision-tree branch **B1** for both runs (real crash moment; report not needed). No Antithesis fault: no `antithesis_error` code anywhere, and the only backtrace originates in the customer's dingo binary.

**🟥 Real (client/SUT) — `dingo1` aborts at startup: networkMagic 164 claimed by both `preview` and the `musashi` prototype** *(carry-over from W33, unfixed)*

- **Explanation:** Dingo's own validation refuses to start when one networkMagic identifies two different networks, because the Musashi prototype disables consensus and ledger validation and must not be reachable from a standard config. It exits code 1 within ~40 ms of container start; with dingo down, compose setup never finishes and the run ends `incomplete` before any testing happens. `active_faults` is `{}` at the failure moment and `dingo1` sits in all three fault-exclusion lists, so this is not fault-induced. The `dingo:main-antithesis` image digest changed between the two runs and the error is byte-identical, which rules out "a newer dingo will fix it".
- **Evidence:**
  ```
  # container dingo1, stream=error — byte-identical in both runs:
  2026/08/23 15:49:56 ERROR invalid configuration: network identity conflict: network "preview"
  with networkMagic 164 identifies both the "preview" network and the Musashi prototype network
  (name "musashi", magic 164); the Musashi prototype disables consensus and ledger validation
  and must not be reachable from a standard network configuration

  {"name":"dingo1","container_exit_code":1,"event":"died",
   "image":"ghcr.io/blinklabs-io/dingo:main-antithesis"}

  # 82700c29… : [STATUS] {"ready": true} · failure_moment input_hash=-2979075321949728584 vtime=13.241961551364511
  #             error at vtime 13.21175632160157 · commit 875a19ca9065268832931c2d285fb17d3a37f630 · 6m03s of 60m
  # 689de259… : [STATUS] {"ready": true} · failure_moment input_hash=-3898210758036104980 vtime=13.608170641586185
  #             error at vtime 13.591120126657188 · commit 0200037f9a097831930778e54ef2b2cebb4c558e · 6m05s of 60m
  ```
- **Pointer for wolf31o2:** Same fix as W33, still outstanding. In the `antithesis/testnets/leios-devnet` harness, stop letting networkMagic **164** name two networks: either give the devnet a distinct magic (don't reuse `preview`'s 164), or stop pointing dingo at `preview` while `musashi` occupies 164. The collision is in the leios-devnet network config, not in dingo. Until it's fixed, no leios-devnet run reaches the test phase — this project has now produced zero test signal for two consecutive weeks.
- **Run IDs:** `82700c29973b118eccf9cb531f63be13-59-13`, `689de2593a07630ae6d66c8c0085026d-59-13`

**Worth confirming once setup is unblocked (not a finding):** both build logs end with `[STATUS] {"instrumentation":[]}` even though the runs were launched with `custom.instrumented: "true"`. Not the cause of these failures, but if it persists, coverage-guided fuzzing is running blind on this testnet.

**Roll-up:** 0 clean · both runs fully blocked by the same W33 config bug before setup completed. No Antithesis-platform signal.

</details>

<details>
<summary>🔴 <b>cyber-castellum/dwarf · cardano_amaru_dwarf_runtime</b> — owner <b>j-gainsec</b> — Fully blocked: GHCR rejected the pull credentials (0/1 clean, 1 incomplete)</summary>

**What's happening:** Nothing ran. The build could not pull one image from GHCR because the registry credentials were rejected, so the run died after 4 minutes of a requested 60 without ever starting the system under test. Decision-tree branch **A** (build failed) — root cause is entirely in build-logs; the report was not needed.

**🟥 Real (client) — build failed: `dwarf-amaru-807-runtime` pull returns `unauthorized` (`antithesis_error` 4001)**

- **Explanation:** A `4001` image-resolution error is client-side by definition. Antithesis retried the digest-pinned pull 6 times with backoff and got `unauthorized` every time. Because the build never completed there are no properties and no moment logs — the build log is the whole story. The other two dwarf projects' images pulled fine in the same window, so this is specific to this image or its visibility setting.
- **Evidence:**
  ```
  [STATUS] {"antithesis_error":{"code":4001,"message":"The provided image definition could not resolve to a
   reachable image: 'dwarf-amaru-807-runtime'
   {digest:sha256:7512e0cca44682ce5b6780c49c0e670d1befa85bfbc4e93abb8ba8001060e221,
    name:dwarf-amaru-807-runtime,registry:ghcr.io/j-gainsec}

  Error message from podman:
  Trying to pull ghcr.io/j-gainsec/dwarf-amaru-807-runtime@sha256:7512e0cca...
  Error: initializing source docker://ghcr.io/j-gainsec/dwarf-amaru-807-runtime@sha256:7512e0cca...:
   unable to retrieve auth token: invalid username/password: unauthorized"}}
  Failed command after 6 attempts
  ```
- **Pointer for j-gainsec:** Check the GHCR pull credentials registered with the tenant for `ghcr.io/j-gainsec`. `unauthorized` on a digest-pinned pull usually means an expired or wrongly-scoped PAT (needs `read:packages`), or the package is private and the token isn't on its access list. Verify with `docker pull ghcr.io/j-gainsec/dwarf-amaru-807-runtime@sha256:7512e0cc...` using the same credentials, then re-launch.
- **Run ID:** `183fb53072dd0eefdbc48b97e456ce6e-59-13`

**Roll-up:** 0 clean · build-blocked, zero test signal. No Antithesis-platform signal (4xxx = client-side).

</details>

<details>
<summary>🔴 <b>(unattributed — no run description)</b> — owner <b>unknown</b> — Fully blocked: config image tag <code>latest</code> does not exist (0/1 clean, 1 incomplete)</summary>

**What's happening:** One `incomplete` run in this window carries **no run description at all**, so it has no org / repo / directory / requester and cannot be attributed to a project or an owner. It was launched 2026-08-18T13:54:39Z with `antithesis.test_name=amaru-v2`, `duration=60`, `faults_enabled=true`, `instrumented=true`. Decision-tree branch **A** — the build failed on an image pull; root cause is in build-logs and the report was not needed.

**🟥 Real (client) — build failed: `cardano-moog-config:latest` returns `manifest unknown` (`antithesis_error` 4001)**

- **Explanation:** The config image tag `latest` did not resolve in the pragma repository at that instant, failing after 6 pull attempts at Step 1 (pull-and-lock the customer configuration container). This is client-side (`4xxx`). Notably the *same* `cardano-moog-config:latest` image resolved fine in every other in-window run across all projects, so this looks like a transiently absent or mid-push tag rather than a standing per-project config error.
- **Evidence:**
  ```
  [STATUS] {"antithesis_error":{"code":4001,"message":"The provided image definition could not resolve to a
   reachable image: 'cardano-moog-config'
   {name:cardano-moog-config,
    registry:us-central1-docker.pkg.dev/molten-verve-216720/pragma-repository,tag:latest}
   ...
   manifest unknown: Failed to fetch \"latest\""}}
  Failed command after 6 attempts
  ```
  *(The mirror-fallback line in that message shows a doubled registry path — `pragma-repository/molten-verve-216720/pragma-repository/cardano-moog-config` — which is an artifact of the mirror retry, not the primary cause. The primary cause is `manifest unknown` for tag `latest`.)*
- **Pointer for whoever launched this:** Two asks. (1) Re-launch and confirm `cardano-moog-config:latest` is present in `us-central1-docker.pkg.dev/molten-verve-216720/pragma-repository` — pin a digest rather than `latest` if the tag is being republished, so a run can't race a push. (2) **Launch with run-description metadata.** Every one of the 4 description-less runs in this tenant's entire history (`e0d71e0b3cf93c20528aab81db0bd66e-54-7`, `ccd82e85b80f9c35cb172fd4d63d5841-54-7`, `7827c8e1aba6e5309c3d564dbce09fb7-56-17`, and this one) is `incomplete`, and none of them can be attributed to an owner in this report.
- **Run ID:** `a3eb62638722f625820aa6d812e0e280-59-13`

**Roll-up:** 0 clean · build-blocked, zero test signal, unattributable. No Antithesis-platform signal (4xxx = client-side).

</details>

<details>
<summary>🔴 <b>cyber-castellum/dwarf · cardano_amaru_adversarial</b> — owner <b>j-gainsec</b> — Node bug: amaru rejects valid fees that cardano-node accepts (0/4 clean)</summary>

**What's happening:** The one run that actually exercised the valid-fee boundary found a **hard amaru-vs-cardano-node phase-1 divergence** with zero faults active. The other three runs were degraded by harness problems: a non-executable amaru entrypoint that crash-looped both relays for a whole run, a crash-looping tracer-sidecar, a property asserting against a container that isn't deployed, and adversary-reconnect log spam that blew the output budget. All four Antithesis meta-properties (`No Antithesis errors`, `No Antithesis session errors`, `No Antithesis build errors`, `No Antithesis build warnings`) pass in **all four** runs — no platform findings here.

**🟥 Real (client/SUT) — amaru rejects transactions at and above the minimum fee; cardano-node accepts them**

- **Explanation:** The `minimum-exact` case (fee = 164181, exactly `minimum_fee`) and `minimum-plus-1` (fee = 164182) were submitted to both implementations. cardano-node accepted both (HTTP 202); amaru rejected both (HTTP 400). The `underfee-minus-1` case (fee = 164180) was correctly rejected by *both*, so amaru's fee check isn't absent — it is **over-rejecting at the boundary**. Both the safety (`… matches on both implementations`) and liveness (`… sometimes matches …`) variants fail together, `snouty runs events` returned **50/50 events with `condition: false`** for each of the four fee properties (amaru never agreed once), and `active_faults` was `{}` for the entire history. Persistent, zero-fault, reproducible → REAL.
- **Evidence:**
  ```
  vtime 73.30252747423947  input_hash 6452463911711310426
  assert "minimum exact fee matches on both implementations" condition=false
    mixed_phase1.py:429 emit_assertions
    case_id=minimum-exact  fee_delta=0  actual_fee=164181  minimum_fee=164181  expected=accepted
    amaru:   {"classification":"phase1_reject","status":400,
              "reason":"transaction 60dffadd16741960c6dc5296bac99db6f84cfe64f5c826a498cbb943a66f0c36 is invalid"}
    cardano: {"classification":"accepted","status":202}

  antithesis-amaru-relay-1-1 @ 73.30242458521388
  INFO amaru_consensus::stages::mempool::stage: transaction rejected by mempool
    tx_id=60dffadd… reason=transaction 60dffadd… is invalid
  ```
- **Pointer for j-gainsec:** File upstream on `pragma-org/amaru` — amaru's phase-1 fee validation rejects `fee == minFee` and `fee == minFee + 1`. Reproduce with `input=9902a37f8768ef30402696434080d1d551c9e5da04a989df4fa13b093ac3e9e5#0`, `tx_id=60dffadd16741960c6dc5296bac99db6f84cfe64f5c826a498cbb943a66f0c36`. Second ask: amaru's rejection reason is the opaque string `transaction <id> is invalid`, whereas cardano-node returns a structured `FeeTooSmallUTxO Mismatch {supplied, expected}` — without a structured reason there is no way to distinguish a fee bug from a witness or UTxO bug during triage. Third: raise the weight of `first_fee_valid_boundaries.py` so the boundary is sampled every run.
- **Coverage caveat — the greens are silent, not confirming:** this is the **only** run in the window whose command set included `mixed-phase1/first_fee_valid_boundaries.py`. Runs `0195e576…` and `ec5aafd2…` only ran `parallel_driver_underfee.py` / `eventually_underfee_recovery.py`, which never submit an at-or-above-minimum fee. So the boundary has been exercised once and diverged 100% of the time.
- **Run ID:** `bb2ba66e1d863efbad2e0666e27d9276-59-13`

**🟥 Real (client/SUT) — producer `p1` diverges onto its own chain and never re-converges (fork depth crosses k=432)**

- **Explanation:** The tracer-sidecar's fork-tree probe (`forkTreeProbe k depthCap`, `k = 432` per `components/tracer-sidecar/src/Cardano/Antithesis/Sidecar.hs`) escalates monotonically through every depth threshold and then crosses k. Reconstructing per-host chains from the sidecar's `added … to current chain` stream: in `bb2ba66e…`, p1 reported 304 blocks of which only **90 are shared with p3** (214 are p1-only), while p2 shares 473/504 and relay1 shares 499/522 — p1 is genuinely on a separate chain, not merely lagging. `0195e576…` reproduces the same shape (p1 380 blocks, only 127 shared with p3). In both histories the sidecar started once at vtime ≈12 and never restarted, so the measurement isn't confounded by ingestion resets, and `active_faults` was `{}` at the failing moment in both.
- **Evidence:**
  ```
  run bb2ba66e1d863efbad2e0666e27d9276-59-13
    23.38080447469838   cluster fork observed                 = true
    125.30381850386038  cluster_fork_depth_2_observed         = true
    447.07352177402936  cluster_fork_depth_50_observed        = true
    985.685173060745    cluster_fork_depth_200_observed       = true
    1756.6266615698114  cluster fork depth < k                = FALSE   input_hash -4059205443956006300
      host=relay1 ns=ChainDB.AddBlockEvent.AddedToCurrentChain
      newtip=3b918d7fedf76e767e068a74f6b158ed24ac84ed7d820db390ae6f92c871a6d9@3489 blockNo=527

  sidecar @ 1756.6328066266142: p1     added e29766cc9af99c9caef912c5fee8039382dda7bff912aaeff5b3e624bdee381d@3489
  sidecar @ 1756.62666180823:   relay1 added 3b918d7fedf76e767e068a74f6b158ed24ac84ed7d820db390ae6f92c871a6d9@3489
  ```
- **Pointer for j-gainsec:** Your repo currently treats this as the "expected `cardano-node-antithesis#140` stale-consumer fork-depth artifact" (`specs/200-amaru-consensus-fix-repin/spec.md` FR-008). **That explanation does not fit this evidence** — the divergent host is the cardano **producer `p1`**, not the amaru consumer, and its chain contains 214 blocks the rest of the cluster never saw. Either #140's scope needs widening or this is a distinct finding; please re-read #140 against the p1 block-set overlap above before writing it off. The same-slot/different-hash pairs at slots 3485 and 3489 are the cheapest starting point.
- **Run IDs:** `bb2ba66e1d863efbad2e0666e27d9276-59-13`, `0195e57647d3ee8322893e6f8af159a5-59-13`

**🟥 Real (client) — amaru relay entrypoint is not executable; both relays crash-loop for the entire run**

- **Explanation:** Both `amaru-relay-1` and `amaru-relay-2` fail to `exec` their entrypoint and restart continuously (767 and 768 identical failures in the history examined). Amaru therefore never listens on its submit API, and the workload's amaru probe resolves to nothing (`gaierror` — the container never stays up long enough to register). Every amaru-side phase-1 property in this run is downstream of this. `Virtual time per wall time` in this run is **0.15** versus 3.5–4.2 in the other three, so the crash loop also burned ~25× the simulator throughput.
- **Evidence:**
  ```
  antithesis-amaru-relay-1-1 @ 14.364702765829861  (x767)
  antithesis-amaru-relay-2-1                        (x768)
  /bin/sh: 1: exec: /usr/local/bin/dwarf-amaru-entrypoint.sh: Permission denied

  vtime 58.44680108805187  input_hash 4600688854486506782
  assert "both implementations recover phase-1 fee rejection after faults" condition=false  type=Sometimes
    amaru:   {"classification":"unavailable","reason":"gaierror","status":null}
    cardano: {"classification":"phase1_reject","status":400,
              "reason":"...FeeTooSmallUTxO Mismatch (RelGTEQ) {supplied: Coin 164180, expected: Coin 164181}..."}
  ```
- **Pointer for j-gainsec:** `chmod +x /usr/local/bin/dwarf-amaru-entrypoint.sh` in the image build (or invoke it as `sh <script>`), then add a startup gate so the run fails fast instead of burning 48 core-hours with a dead SUT half. This is the same class of image-contract problem as `specs/196-amaru-entrypoint-contract` — extend `scripts/check-compose-image-entrypoint.sh` to assert the mode bit, not just the argv.
- **Run ID:** `ec5aafd2efa6c734505b3fd3c0e44c25-59-13`

**🟥 Real (client) — tracer-sidecar crash-loops 22 times, then exits 1 on the SDK output-file lock**

- **Explanation:** `tracer-sidecar` carries `com.antithesis.exclude_from_faults: "network,kill,pause,stop"`, so these are **not** Antithesis kills — the process dies on its own, silently (no error line precedes any restart), and `restart: always` brings it back. On the 22nd restart the new instance loses the race for the SDK output file against the still-dying old one and exits non-zero, which is what fails `container: antithesis-tracer-sidecar-1, exit code: 1`. It also races the tracer at startup (`/opt/cardano-tracer/logs` doesn't exist for the first ~2 s of every run).
- **Evidence:**
  ```
  7094.5964806010015 [tracer-sidecar] starting tracer-sidecar...
  7095.305537421489  [tracer-sidecar|error] tracer-sidecar: /mnt/antithesis/sdk.jsonl:
                     withFile: resource busy (file is locked)
    -> "container: antithesis-tracer-sidecar-1, exit code: 1"
       counterexample input_hash -1033965243910509802  vtime 7099.8261895487085

  restarts: 12.89, 947.48, 1102.80, 1157.89, 2615.46, 3236.42, 3412.96, 3604.13, 3822.22,
    4024.61, 4535.53, 4851.54, 5229.93, 5460.15, 5860.15, 6169.07, 6354.71, 6831.99,
    6969.24, 7021.22, 7094.60   (21 restarts, no error output before any of them)
  ```
- **Pointer for j-gainsec:** Two fixes. (1) Find why the sidecar exits silently every ~5 minutes — it is fault-excluded, so this is its own bug; log the exit path before terminating. (2) Make the SDK-output open tolerant of a held lock (retry with backoff, or exclusive-create-and-append) so a restart race can't become a red container exit. **Important for your own triage:** every sidecar restart resets `ForkTreeState`, so a run with restarts produces untrustworthy fork-depth numbers — the two fork-depth findings above are credible only *because* the sidecar happened to stay up in those histories.
- **Run ID:** `bb2ba66e1d863efbad2e0666e27d9276-59-13`

**🟥 Real (client) — output volume over budget, 73% of it amaru's adversary reconnect churn**

- **Explanation:** Two of four runs exceeded the 200 MB/core-hour guidance. The driver is amaru-relay-1 hot-looping connections to the dwarf adversary: **3,524 connect → handshake → "intersect not found" → teardown cycles** between vtime 15.07 and 7100.02 (about one every 2 s of vtime, with no effective backoff), each emitting ~15 INFO/WARN lines. amaru-relay-1 produced 59,078 of ~81,000 output lines in the history examined.
- **Evidence:**
  ```
  Customer output volume (bb2ba66e…): {"total_output_mb":9761.153853,"total_test_hours":46.749722222222225,
                                       "total_output_rate":208.7959754413276}
  Customer output volume (ec5aafd2…): {"total_output_mb":10879.038677,"total_test_hours":48.15138888888889,
                                       "total_output_rate":225.93405772996047}

  top repeated amaru-relay-1 lines (numbers normalised), one run:
    3548  INFO amaru_protocols::chainsync::initiator: intersect points points=Found([Specific(N,...)])
    3529  WARN amaru_pure_stage::tokio: stage `reader-N-N` terminated
    3524  INFO amaru_protocols::manager: connection established peer=dwarf-adversary.example:N conn_id=N
    3523  INFO amaru_consensus::stages::track_peers: chainsync terminated, purging connection state ...
  ```
- **Pointer for j-gainsec:** Drop `amaru_pure_stage::tokio` stage-lifecycle and `amaru_protocols::manager` per-connection lines to DEBUG. The real bug underneath is the **missing reconnect backoff** — amaru logs `outbound connection died; three strikes within window, suppressing retries` and then reconnects on the very next tick anyway. That deserves its own upstream ticket; fixing it addresses the output overage, the simulator CPU cost, and the log noise at once.
- **Run IDs:** `bb2ba66e1d863efbad2e0666e27d9276-59-13`, `ec5aafd2efa6c734505b3fd3c0e44c25-59-13`

**🟥 Real (client) — `amaru-served consumer reached producer tip` asserts against a container that isn't deployed**

- **Explanation:** This `Sometimes` property is declared only in `85b603ed…` and is unreachable there — no example ever fired. The compose variant that run uses (project prefix `d807-`) contains **no `amaru-consumer` container at all**; the only reference anywhere in the run's output is the network name `amaru-consumer-net`. The probe (`amaruConsumerConvergenceProbe nPools consumerHost`, `Sidecar.hs:426`) matches `AddedToCurrentChain` events from `consumerHost`, which can never arrive. Config mismatch, not a convergence failure.
- **Evidence:**
  ```
  Name      amaru-served consumer reached producer tip
  Status    failing
  Examples  (none — property was unreachable)

  containers observed in 85b603edd96c90b12f0ca3e75cf00f3e-59-13:
    d807-amaru-relay-1, d807-amaru-relay-2, d807-p1, d807-p2, d807-p3, d807-relay1, d807-relay2,
    d807-tracer, d807-tracer-sidecar, d807-dwarf-adversary, d807-dwarf-oracle,
    d807-log-tailer, d807-configurator          (no amaru-consumer)

  sidecar tail targets: /opt/amaru-logs/amaru-relay-{1,2}.log,
                        /opt/cardano-tracer/logs/{p1,p2,p3,relay1,relay2}.example_3001
  ```
- **Pointer for j-gainsec:** Either deploy `amaru-consumer` in this testnet variant, or gate `amaruConsumerConvergenceProbe` on `AMARU_CONSUMER_HOST` actually resolving so the probe declares itself unreachable-by-design rather than red. As it stands this red carries no information and will mask a genuine convergence regression when the consumer *is* deployed.
- **Run ID:** `85b603edd96c90b12f0ca3e75cf00f3e-59-13`

**🟨 Potential bug — `mixed phase-1 test commands complete without error` never hit; composer starved in the history examined**

- **Explanation:** A Missed Always with no examples — the assertion site is never reached. In the full 7,100 s history examined the composer ran exactly **one** command (`first_fee_valid_boundaries.py`, rc=0, finished at vtime 73.46) and then scheduled nothing for the remaining ~7,000 s, logging `commands.json does not exist` 11 times; both `parallel_driver_*` commands were removed and mask-weighted to 0 at 73.46. Run-level `All commands were run to completion at least once` **passes**, so other branches did run more commands — which is why this is POTENTIAL, not REAL. It does mean the fee comparison in this run was sampled once, at vtime 73, with no faults active.
- **Evidence:**
  ```
  73.35292705940083  started  mixed-phase1/first_fee_valid_boundaries.py
  73.46030041668564  finished mixed-phase1/first_fee_valid_boundaries.py  rc=0  stderr=""
  73.46194737334736  removed command .../mixed-phase1/parallel_driver_underfee.py
  73.46194738638587  removed command .../mixed-phase1/parallel_driver_underfee_corpus.py
  73.46194739942439  weight_type=masked_for_rollout weight=0 command=.../parallel_driver_underfee.py
  2545.7387688609306 file /opt/antithesis/containers/3e5856d4af09…/commands.json does not exist  (x11 to 5228.76)
  ```
- **What would confirm or clear it:** grep the run for a second `task_status: started` after vtime 73 in **any** history — if none exists anywhere, the workload container is exiting after its first command and this becomes REAL. If other histories show sustained scheduling, only the unreachable assertion needs fixing.
- **Pointer for j-gainsec:** Find which command emits `mixed phase-1 test commands complete without error` — almost certainly `parallel_driver_underfee_corpus.py`, which was removed at 73.46 and never ran in any of the four runs (`Unique commands found` lists it as registered but it never appears in a `task_status` event). Also check whether `mixed-phase1-workload.example` is meant to be long-lived; its output spans only vtime 73.43–73.45.
- **Run ID:** `bb2ba66e1d863efbad2e0666e27d9276-59-13`

**Cross-cutting root causes:**
1. **Image/entrypoint contract gaps are the dominant cost.** The non-executable entrypoint cost a full 48-core-hour run; the sidecar's SDK-file lock race cost a red container exit. Both are pre-launch-checkable — `specs/196-amaru-entrypoint-contract` already built `check-compose-image-entrypoint.sh` for exactly this class; extend it to assert the executable bit and wire it into the launch gate.
2. **Observability instability undermines the consensus findings.** The tracer-sidecar is the sole source of truth for both `cluster fork depth < k` and the consumer-convergence probe, it restarts silently ~22 times per run, and each restart resets `ForkTreeState`. Fix sidecar stability before drawing further conclusions from fork depth.
3. **Fee-boundary coverage is too thin to trust the greens** — 1 of 4 runs scheduled the boundary test, and that run found a hard divergence.
4. **Two properties are structurally unreachable** (`amaru-served consumer reached producer tip`, `mixed phase-1 test commands complete without error`), both asserting against something absent from the deployed config. Unreachable reds train the team to ignore reds.

**Roll-up:** 0/4 clean · amaru fee divergence (1 run, REAL) · p1 chain divergence (2 runs, REAL) · entrypoint crash-loop (1) · sidecar crash-loop (1) · output overage (2) · undeployed-consumer property (1) · composer starvation (1, potential). `85b603ed…` is *effectively* clean — its only red is the undeployed-consumer config mismatch. No Antithesis-platform findings.

</details>

<details>
<summary>🔴 <b>cyber-castellum/dwarf · upstream_amaru_control</b> — owner <b>j-gainsec</b> — Node bug: amaru panics at every epoch transition, 2,249 crashes (0/1 clean)</summary>

**What's happening:** Both Amaru relays hit a deterministic panic during the epoch 3 → 4 transition and then crash-looped roughly 2,250 times for the rest of the run, after which the cluster's fork depth grew unbounded past `k`. 35 properties pass, 3 fail.

**🟥 Real (client/SUT) — amaru panics on a rewards-total mismatch at every epoch transition (2,249 identical crashes)**

- **Explanation:** Both `amaru-relay-1` and `amaru-relay-2` panic at the same source line computing the epoch 3 → 4 transition, because expected and actual total rewards disagree by exactly **1,020,000,000 lovelace**. The numbers are byte-identical across all 2,249 occurrences and `active_faults` is `{}` at the crash, so this is fully deterministic and not fault-induced. Once it starts at vtime ~845 the relays never stay up again — exit code 1, restart every ~0.3 s until the run ends at vtime ~1904.
- **Evidence:**
  ```
  thread 'tokio-rt-worker' (26) panicked at crates/amaru-ledger/src/store/epoch_transition.rs:71:13:
  discrepancy between expected total rewards (=1576799999998) and actual total rewards (=1575779999998)
     Whoops! The Amaru process panicked, rather than handling the error it encountered gracefully.
     Version:          v10.11.0+unknown

  {"vtime":844.6918737681117,"name":"amaru-relay-1","event":"died","container_exit_code":1}
  {"vtime":844.691874075681, "name":"amaru-relay-2","event":"died","container_exit_code":1}
  active_faults: {}

  # inputs to the failing check, logged by relay-2 immediately before:
  INFO rewards.compute: amaru::ledger: rewards.summarize efficiency=39/40 incentives=128115000000000
   treasury_tax=25623000000000 total_rewards=128115000000000 available_rewards=102492000000000
   effective_rewards=1576799999998 pots_reserves=43800000000000000 pots_treasury=0 pots_fees=0 for_epoch=3
  ```
- **Pointer for j-gainsec:** Highest-value deterministic finding of the week — `epoch_transition.rs:71` on Amaru `v10.11.0`. The 1,020,000,000 lovelace gap against `effective_rewards=1576799999998` should be enough to reproduce offline from the epoch-3 rewards inputs above. File at `github.com/pragma-org/amaru/issues`, as the panic message itself requests.
- **Run ID:** `be50c167ee9fdb8db3d5b88e438f3698-59-13`

**🟨 Potential bug — cluster fork depth grew past `k`**

- **Explanation:** `cluster fork depth < k` failed once at vtime 1903.61 on host `p1` at slot 3784. The run shows a clean escalation ladder beforehand — depth 2, 3, 5, 10, 50, 100, 200 — so fork depth was climbing steadily rather than spiking. Critically the steep section (depth 50 from vtime 977 onward) is entirely **after** the relay crash-loop began at vtime 845, so a cluster missing both relays is the obvious reason it couldn't converge.
- **Evidence:**
  ```
  {"vtime":"1092.1925389531534","msg":"cluster_fork_depth_100_observed","cond":true}
  {"vtime":"1333.5247058188543","msg":"cluster_fork_depth_200_observed","cond":true}
  {"vtime":"1903.611963417381","msg":"cluster fork depth < k","cond":false,
   "det":{"host":"p1","ns":"ChainDB.AddBlockEvent.AddedToCurrentChain","sev":"Notice",
          "data":{"kind":"AddedToCurrentChain",
                  "newtip":"8f32aa77fa55183ac69ab51a03542a1f3e27d29b641b1a780e6fad69b924b9c0@3784",
                  "newSuffixSelectView":{"blockNo":759,"slotNo":3784,"kind":"PraosTiebreakerView"}}}}
  active_faults: {}
  ```
- **What would confirm or clear it:** Fix the panic first, then re-run. If fork depth stays under `k` with healthy relays, this was downstream fallout; if it still exceeds `k`, there is an independent chain-selection problem.
- **Pointer for j-gainsec:** Don't chase this yet — treat it as the regression check that tells you the panic fix actually restored cluster convergence.
- **Run ID:** `be50c167ee9fdb8db3d5b88e438f3698-59-13`

**Also failing (same root cause):** `container: amaru-relay-1, exit code: 1` and `container: amaru-relay-2, exit code: 1` are the container-level view of the panic above — one fix clears all three properties.

**Roll-up:** 0/1 clean · amaru epoch-transition panic (REAL, deterministic, 2,249 crashes) · fork depth past k (potential, likely downstream). No Antithesis-platform signal.

</details>

<details>
<summary>🟠 <b>cardano-foundation/cardano-node-antithesis · cardano_node_master</b> — owner <b>cfhal</b> — Node bug: two restart-path crashes; CI-freshness fails on all 28 (0/28 clean)</summary>

**What's happening:** All 28 runs fail on CI-hygiene metadata (`Recent software version provided`), while the node cluster is largely stable — but 4 runs surfaced three distinct genuine crash paths (duplicate EKG metric registration, a config parse exception on restart) plus one workload script failure, and 3 runs tripped the Antithesis meta-property with no retrievable error text.

**🟥 Real (setup/CI config) — stale and epoch-zero container timestamps make the CI-freshness property unpassable** *(carry-over from W33, now 28/28)*

- **Explanation:** Antithesis fails this when no container was created in the last 72 h. Two causes stack: four of the Antithesis-side images (`asteria-game`, `sidecar`, `tracer-sidecar`, `tx-generator`) report a creation date of `1970-01-01T00:00:01Z` — the classic reproducible-build (nix/buildah) epoch-zero stamp — so they read as ~20,687 days old even though they are rebuilt per commit (tags `bf48615`, `1ff6913`, `5271661`). And the freshest genuinely-dated image, `cardano-moog-config`, was 14–16 days old because these runs are **re-launches of an older commit** (`commitId 7ac049e7…`, `"try": 3`). Pure metadata, not a functional defect — but it masks the health signal on every run and breaks bisection.
- **Evidence:**
  ```
  {"container":"asteria-game",         "container_age":{"absolute_time_interval":"20687d 1h 42m 42s"},"days_old":20687}
  {"container":"sidecar",              "container_age":{"absolute_time_interval":"20687d 1h 42m 42s"},"days_old":20687}
  {"container":"tracer-sidecar",       "container_age":{"absolute_time_interval":"20687d 1h 42m 42s"},"days_old":20687}
  {"container":"tx-generator",         "container_age":{"absolute_time_interval":"20687d 1h 42m 42s"},"days_old":20687}
  {"container":"cardano-moog-config",  "container_age":{"absolute_time_interval":"16d 17h 43m 1s"},  "days_old":16}
  {"container":"cardano-node",         "container_age":{"absolute_time_interval":"1058d 12h 51m 0s"},"days_old":1058}
  # results.environment.images: ghcr.io/.../asteria-game@sha256:4474914b…  "created": "1970-01-01T00:00:01Z"
  ```
- **Pointer for cfhal:** Set a real `created` timestamp on the four Antithesis-side images (`SOURCE_DATE_EPOCH=$(date +%s)`, an `org.opencontainers.image.created` label, or `skopeo copy` with a rewritten config) so freshness becomes measurable; separately, launch nightly from HEAD rather than re-running an aged commit — see https://antithesis.com/docs/using_antithesis/ci/ . The 1058-day-old `cardano-node` image (`sha256:5ae211f9…`, 2023-09-28) is presumably a deliberate old-version peer for the mixed-version testnet; if so that's fine and only the four epoch-0 images need fixing.
- **Run IDs (all 28):** `11c422169836e24fd56a42aa32c22fd5-59-13`, `2f82948e49cf641673dc407351508ea2-59-13`, `932d76b8bcbca1c053b8f169d4c0ad05-59-13`, `38849d16742b18d02b7f0ead08508ca7-59-13`, `82358252644dafe16beb87bb21525f22-59-13`, `4fe869daf3cbc5cdd8f1ac11d36d2a1c-59-13`, `7e5500b254d56fb7fa47e09c9733ca87-59-13`, `090078155e77760d5b88a153e60d7011-59-13`, `e5add8b76078b5baab0602f9c828c522-59-13`, `5d6246b898ddcfb8618923f1e6e45f96-59-13`, `a69bc8b0f10cf8cb2b769f05b5fb73a0-59-13`, `73d435375f81a3abd35d57539e55fa94-59-13`, `be12e6074abb3ef4063f6c7b6c4cfcff-59-13`, `ecaf73fe4d610ba9e22e9d4fc410e120-59-13`, `c7b4d1309ca735b7d13ccd3309bc6ac5-59-13`, `902b81eaded087d1052afbb16475e783-59-13`, `c2411bc7a22afe1050ea811f80c4ae2d-59-13`, `47360a75f0343dbefaf4273f338b18f1-59-13`, `6b46865578866d9f8f250b7ec971e515-59-13`, `2de56b15459cdc39777fd4908b013028-59-13`, `f56485a3e2e1b520f53c7fb30dcb1f59-59-13`, `68cc3100eddaa6f23ce07321fd89b183-59-13`, `09318b3b9fe56f4659cd7626a2e212bb-59-13`, `4d6f61411cd777826a3b4fc7cad0407a-59-13`, `dc87b3594550a28c250400f45e20e6d7-59-13`, `7e2b0c359e2b14a75d6b9ab539a5565e-59-13`, `6f1c04ac356b55fd2d54fd57d539ed0e-59-13`, `f732832af8045cdd2211732b9cd3c906-59-13`

**🟥 Real (client/SUT) — cardano-node dies with a duplicate EKG metric name on restart (crash loop on p3)**

- **Explanation:** On restart, p3's diffusion layer tried to register `cardano.node.metrics.blockfetchclient.blocksize_int` while the previous registration was still live, and `ekg-core` calls `error` rather than tolerating the collision — killing the linked thread, logging `sev: "Critical"`, and taking the container down with exit code 1. **No faults were active** (`active_faults: {}`), so this is a spontaneous restart-path bug. It recurred 25 times in this run and the node crash-loops — it does not recover. Searching all 28 runs for the string returns hits only here.
- **Evidence:**
  ```
  [1503.891] [p3] [err] cardano-node: ExceptionInLinkedThread "ThreadId 28"
             The name ""cardano.node.metrics.blockfetchclient.blocksize_int"" is already taken by a metric.
  [1503.891] [p3] [err] CallStack (from HasCallStack):
  [1503.891] [p3] [err]   error, called at ./System/Metrics.hs:213:5 in ekg-core-0.1.2.0-…:System.Metrics
  [1504.129] {"ns":"Startup.DiffusionInit.DiffusionErrored","data":{"kind":"DiffusionErrored",...},
              "sev":"Critical","host":"p3"}
  [1503.939] containers_meta: {"name":"p3","container_exit_code":1,"event":"died",
              "image":"ghcr.io/intersectmbo/cardano-node@sha256:45857be8d86b314a05cd46d310b74b24e5f5870469f90c6464994a7f78142271"}

  no critical logs      : moment input_hash=4434468222776134337  vtime=1503.8931263191623
  container p3 exit 1   : moment input_hash=-3725549713978741097 vtime=1503.9390850276686
  ```
- **Pointer for cfhal:** File against cardano-node — the EKG/trace-dispatcher metric registry needs to deregister (or tolerate re-registration of) `blockfetchclient.blocksize_int` when diffusion restarts, instead of `error`-ing out of `System.Metrics`. Cite image `ghcr.io/intersectmbo/cardano-node@sha256:45857be8d86b314a05cd46d310b74b24e5f5870469f90c6464994a7f78142271`.
- **Run ID:** `6b46865578866d9f8f250b7ec971e515-59-13`

**🟥 Real (client/SUT) — cardano-node exits 1 on startup with `Generic parse exception: OtherParseException ExitSuccess`**

- **Explanation:** Twice this week a node came back up after a stop/kill fault, printed its full `NodeConfiguration`, and then immediately died with a generic parse exception whose payload is literally `ExitSuccess` — a nonsense error value suggesting an exception mis-wrapped somewhere in config/topology parsing rather than a genuinely malformed file. `active_faults` was **empty** at both crash moments, so the node was not under an active fault when it failed to start; it simply failed to come back. Same signature on two different node roles (a block producer and a relay) and two different node images, so it is not image-specific.
- **Evidence:**
  ```
  run 7e5500b254d56fb7fa47e09c9733ca87-59-13, input_hash=9071524728556543749, vtime=3281.764399944572
  [3281.719] [p4] [err] OtherParseException ExitSuccess
  [3281.719] [p4] [err] cardano-node: Generic parse exception:
  [3281.728] [p4] [err] ExitSuccess
  [3281.764] containers_meta: {"name":"p4","container_exit_code":1,"event":"died",
              "image":"ghcr.io/intersectmbo/cardano-node@sha256:007da778998d0bdb043fb834c62b9da1c95e33610f31f6f9cccab29a945e2b99"}

  run be12e6074abb3ef4063f6c7b6c4cfcff-59-13, input_hash=-3448146694576407613, vtime=10633.97390839993
  [10633.760] [relay2] [err] OtherParseException ExitSuccess
  [10633.760] [relay2] [err] cardano-node: Generic parse exception:
  [10633.760] [relay2] [err] ExitSuccess
  ```
- **Pointer for cfhal:** Two things. (1) Ask the node team what path produces `OtherParseException ExitSuccess` — an `ExitSuccess` payload inside a parse exception looks like an exception-handler bug worth its own ticket, since the message tells an operator nothing. (2) Check whether the `configurator` container can be rewriting `/configs/configs/topology.json` (a shared volume) at the moment a killed node restarts and re-reads it — if so, make config writes atomic (write-temp + rename) so a restarting node never sees a half-written file.
- **Run IDs:** `7e5500b254d56fb7fa47e09c9733ca87-59-13` (p4), `be12e6074abb3ef4063f6c7b6c4cfcff-59-13` (relay2)

**🟥 Real (client/workload) — `anytime_asteria_admin_singleton.sh` exits 1 after a broken pipe against the node socket**

- **Explanation:** The asteria admin singleton ran ~237 s then returned exit code 1, immediately preceded by an unhandled `BrokenPipe` from its socket connection. In the same window the composer logged `Exception while running command: timed out`, and the bootstrap driver had been SIGKILLed by the composer's normal driver rotation. No faults were active. This is the workload script not tolerating the node socket going away — a harness robustness gap rather than a node defect, but it produces a false `Commands finish with zero exit code` failure that will keep recurring.
- **Evidence:**
  ```
  run c2411bc7a22afe1050ea811f80c4ae2d-59-13, input_hash=8084070714796229808, vtime=631.6014093547128
  [ 488.695] [antithesis_test_composer] Exception while running command: timed out
  [ 580.882] [asteria-game/anytime_asteria_admin_singleton.sh] [err]
             Error: Os { code: 32, kind: BrokenPipe, message: "Broken pipe" }
  [ 631.601] [antithesis_test_composer] {"task_status":"finished",
             "command":"asteria-game/anytime_asteria_admin_singleton.sh","command_return_code":"1",
             "command_runtime":"236.68751525878906","command_type":"anytime_"}
  [ 403.908] [asteria-game/serial_driver_asteria_bootstrap.sh]
             /opt/antithesis/test/v1/asteria-game/helper_sdk_common.sh: line 105: 357 Killed  "$@"
  ```
- **Pointer for cfhal:** Make the asteria admin singleton retry-and-exit-0 on `BrokenPipe`/EPIPE against the node socket (the node legitimately restarts under fault injection), and give the ~237 s run a shorter internal timeout so it fails fast rather than colliding with the composer's own command timeout. Same treatment likely wanted in `helper_sdk_common.sh`.
- **Run ID:** `c2411bc7a22afe1050ea811f80c4ae2d-59-13`

**🟦 Antithesis — `No Antithesis errors` failed in 3 runs.** `090078155e77760d5b88a153e60d7011-59-13`, `c7b4d1309ca735b7d13ccd3309bc6ac5-59-13`, `c2411bc7a22afe1050ea811f80c4ae2d-59-13`

**Cross-cutting root causes:**
1. **`no critical logs` and `container: p3, exit code: 1` in `6b46865578866d9f8f250b7ec971e515-59-13` are one event, not two** — they fire 46 ms apart (vtime 1503.893 and 1503.939) from the same duplicate-EKG-metric crash. Fixing the metric registry clears both properties.
2. **The node restart path is the common thread across all three node-side findings.** Duplicate metric registration on diffusion restart and `OtherParseException` on config re-read after a stop/kill fault both manifest only when a node comes back up. Hardening restart (idempotent metric registration + atomic config writes) addresses `no critical logs`, both exit-1 findings, and likely reduces the asteria broken-pipe noise too.
3. **Two low-severity observations worth folding into the same cleanup:** every node logs `Config namespace error: Illegal namespace Net.ErrorPolicy / Net.ErrorPolicy.Local / Net.Subscription.DNS / Net.Subscription.IP` at startup — four dead trace namespaces in `config.json` that no longer exist in current cardano-node. And the mixed-version testnet produces continuous `HeaderProtVerTooHigh Mismatch {supplied: Version 12, expected: Version 11}` ChainSync exceptions — expected if the 2023-vintage node image is a deliberate old peer, but worth confirming it's intentional rather than a stale pin.

**Roll-up:** 0/28 clean · CI-freshness metadata (28 runs, setup) · duplicate-EKG-metric crash loop (1 run, REAL node bug) · `OtherParseException` restart failure (2 runs, REAL node bug) · asteria EPIPE (1 run, REAL workload) · `No Antithesis errors` (3 runs, platform/unevidenced).

</details>

<details>
<summary>🟠 <b>cyber-castellum/dwarf · cardano_node_dwarf</b> — owner <b>j-gainsec</b> — Setup issues: CPU ceiling and a header-seeding bug (0/1 clean)</summary>

**What's happening:** The environment came up fine and 76 of 80 properties pass, but the container hit a CPU limit seconds after the test composer started, the workload only ever exercised 1 of its 3 test-command directories, and the DWARF header-fuzz path never obtained a single base header.

**On the obvious question — are the `dwarf_*` failures just fallout from a workload that never ran?** Partly, and the split matters. The `dwarf_*` assertions come from the always-on `decoder-fuzz*` containers that Compose starts at vtime ~14.19; they do **not** depend on the test composer, which didn't reach its first step until vtime 71.96. So `dwarf_base_header_obtained` (fires at vtime 14.9, before the composer and before any CPU limit or fault) is **independent and real**, while `dwarf_decoder_no_uncaught_exception` (first fails at vtime 95.89, after the CPU limit at 73.45) is **contaminated** and is not being called a node bug.

**🟥 Real (client/SUT) — header fuzzing never produces a base header (`count: 0`, every time)**

- **Explanation:** The `dwarf_base_header_obtained` `sometimes` assertion must succeed at least once and never does — all 8 recorded events report `count: 0`. Its sibling `dwarf_base_tx_obtained` **passes** at the same instant with `count: 2, seeds: 2`, so the transaction seeding path works and the header seeding path is producing nothing. This happens at vtime 14.9 with `active_faults: {}` — zero faults, before the composer or the CPU limit — so nothing environmental is in play.
- **Evidence:**
  ```
  {"vtime":"14.913899336708710","aid":"dwarf_base_tx_obtained",    "cond":true,  "det":{"count":2,"seeds":2}}
  {"vtime":"14.913901408901438","aid":"dwarf_base_header_obtained","cond":false, "det":{"count":0}}
  active_faults: {}   (all 325 lines of this log)
  ```
- **Pointer for j-gainsec:** Look at the header-seed acquisition in the dwarf header fuzzer — whatever supplies `count` for `dwarf_base_header_obtained`. The tx path works with identical timing, so compare the two seed sources; a wrong path, empty corpus dir, or unset shape/seed arg is the likely cause.
- **Run ID:** `670ac6c09c4cbff81a161b44d4cfca89-59-13`

**🟥 Real (client/setup) — the workload only ever ran 1 of its 3 command directories**

- **Explanation:** `All commands were started at least once` and `All commands were run to completion at least once` both fail, naming `tx-generator/eventually_population_grew.sh`, `asteria-game/finally_asteria_consistency.sh` and `chain-sync-client/finally_adversary_summary.sh`. The composer found all three directories but picked only `chain-sync-client`, and even that directory's `finally_` command never completed. All three containers *did* start (vtime 14.9–15.4), so this is command selection and forward progress, not a missing service.
- **Evidence:**
  ```
  {"vtime":71.95436712750234,"chosen_directory":"chain-sync-client",
   "found_directories":"['chain-sync-client', 'asteria-game', 'tx-generator']"}
  {"vtime":71.9614945803769,"composer_lifecycle":"first step complete",
   "first_time_taken":"0.007131338119506836"}
  {"vtime":73.44669277546927,"hit_cpu_limit":"True"}
  ```
- **Pointer for j-gainsec:** Two things together. (1) `hit_cpu_limit: True` lands 1.5 s after the composer's first step — this environment is CPU-saturated, which throttles everything downstream; trim the container count or raise the CPU allocation. (2) With one directory chosen per branch and effectively no forward progress, `asteria-game` and `tx-generator` never get a turn — a longer run or a flatter directory-selection weighting would give them one.
- **Run ID:** `670ac6c09c4cbff81a161b44d4cfca89-59-13`

**🟨 Potential bug — decoder "no uncaught exception" is failing on timeouts, not exceptions**

- **Explanation:** `dwarf_decoder_no_uncaught_exception` failed 16 of 50 times, and **every** failure carries `detail: "<<timeout>>"` — never an actual exception. Meanwhile the dedicated `dwarf_decoder_no_timeout` assertion **passes**, which means the timeout outcome is being routed into the wrong assertion. All 16 failures fall between vtime 95.89 and 184.78, entirely after the CPU limit at 73.45, so CPU starvation is a strong alternative explanation for the timeouts themselves.
- **Evidence:**
  ```
  {"vtime":"95.89494941942394","id":"dwarf_decoder_no_uncaught_exception","assert_type":"always",
   "condition":false,"details":{"detail":"<<timeout>>","iter":3435935}}
  ... 16 such failures, vtime 95.89 → 184.78
  {"vtime":73.44669277546927,"hit_cpu_limit":"True"}
  ```
- **What would confirm or clear it:** Fix the CPU saturation and re-run. If the `<<timeout>>` failures disappear they were starvation; if they persist there is a genuinely slow decoder input. Either way the **assertion wiring is wrong today** and worth fixing independently — a timeout should fail `dwarf_decoder_no_timeout`, not the exception property, otherwise a real uncaught exception is indistinguishable from a slow one.
- **Pointer for j-gainsec:** Separate the two outcomes in the decoder harness so a timeout no longer reports through `dwarf_decoder_no_uncaught_exception`, then re-run with more CPU headroom.
- **Run ID:** `670ac6c09c4cbff81a161b44d4cfca89-59-13`

**Roll-up:** 0/1 clean · header-seeding bug (REAL, zero-fault) · workload coverage + CPU ceiling (REAL, setup) · decoder assertion mis-wiring (potential). No Antithesis-platform signal.

</details>

<details>
<summary>🟠 <b>input-output-hk/cardano-node-tests-antithesis · cardano_node_governance</b> — owner <b>saratomaz</b> — Setup issues: setup consumes the whole epoch budget (0/3 clean)</summary>

**What's happening:** All 3 runs completed and were fully triageable; none is clean. The only cross-run failure is the 4th consecutive week of the `action_near_expiry` liveness miss. One run (`c0651b8e…`) adds three run-specific issues: two governance python drivers exit 1 after the composer times them out, `cluster fork depth < k` trips again on a partition heal (recurrence of W31/W32, absent in W33), and `No Antithesis errors` fires once with its triggering record unreachable. No node crash, no panic, no over-severe logging; node-health properties are all green.

| Run ID | Duration | Passing / Failing | Commit |
|---|---|---|---|
| `c0651b8e5b49dcb85a01b8d670b7a96d-59-13` | 180 min | 114 / 5 | `e4d63f87a551d5269ed6a77cc452fe6a146e934f` |
| `bf296c3f8d5f4a7172fc3e5f622c3f6b-59-13` | 180 min | 115 / 1 | `28f81a3c28f356f4fbc7e6b8cb4c59a9d717ea11` |
| `46e7f7f81c5379876227031eb2279b0b-59-13` | 120 min | 87 / 1 | `a2fecb7adc8d8599651a3ce3ba5c8731ea7ce6ba` |

**🟥 Real (client/setup) — `action_near_expiry` never satisfied: setup burns the whole epoch budget** *(carry-over W31 → W32 → W33 → W34; escalated from Potential)*

- **Explanation:** This is a `sometimes`/liveness assertion, not a safety violation — `hit=true, condition=false` with `example_count: 0`, i.e. the target state was never reached, nothing was violated. Every one of the 150 events sampled across all three runs carries the identical `details {"epoch":1,"near":0}`. The mechanism is now unambiguous: `first_setup.py` consumes **2951–2991 s of virtual time in every run** (identical to within 1.3%) before the workload starts, `epochLength=15000` slots, so the run only ever samples epoch 1 — and governance actions have a multi-epoch `govActionLifetime`, so no action can physically age into its near-expiry window. **Escalating from POTENTIAL to REAL:** four weeks, identical evidence, never recovers, and the cause is customer-side setup/config rather than the node.
- **Evidence:**
  ```
  antithesis_assert assert_type=sometimes display_type=Sometimes must_hit=true
    id="action_near_expiry" hit=true condition=false details={"epoch":1,"near":0}
    source: gov-cli.example

  c0651b8e… input_hash=-7522082246930992100  vtime=3021.7930801501498  (2449 CE, 0 examples)
  bf296c3f… input_hash=-7113666092854224953  vtime=3018.8283441849053  (1 CE, 0 examples)
  46e7f7f8… input_hash=-9084938247092418711  vtime=3025.3447077488527  (1 CE, 0 examples)

  # the upstream cause, same in all three runs:
  {"composer_lifecycle":"first step complete",
   "first_command":"/opt/antithesis/test/v1/governance/first_setup.py",
   "first_time_taken":"2991.5316166877747"}   # c0651b8e…
   "first_time_taken":"2958.905549287796"     # bf296c3f…
   "first_time_taken":"2951.122331380844"     # 46e7f7f8…
  # genesis: securityParam=150 epochLength=15000
  ```
- **Pointer for saratomaz:** Fix the time budget, not the assertion. Either (a) cut `first_setup.py` down from ~50 min of vtime (it is 41 % of run 1's entire 7.3 ks timeline), or (b) shrink `epochLength` / lower `govActionLifetime` in the test cluster genesis so actions reach the near-expiry window inside epoch 1–2. Once epochs actually advance and `near` is *still* 0, re-triage as a real SUT expiry-accounting bug — right now the property is simply unreachable.
- **Run IDs:** `c0651b8e5b49dcb85a01b8d670b7a96d-59-13`, `bf296c3f8d5f4a7172fc3e5f622c3f6b-59-13`, `46e7f7f81c5379876227031eb2279b0b-59-13`

**🟥 Real (client/workload) — governance drivers exit 1 on `BrokenPipe` after the composer times them out**

- **Explanation:** Two failing properties in the `Always: Commands finish with zero exit code` group — `governance/finally_governance_summary.py` and `governance/parallel_driver_create_treasury_withdrawal.py` — are the **same defect**, three occurrences, all in the last ~8 min of the run. The composer logs `Exception while running command: timed out`, the driver's stdout consumer goes away, and the python driver dies with `Os { code: 32, kind: BrokenPipe }` and `command_return_code: 1`. REAL because the `finally_` instance reproduces with **zero faults active** — the fault injector had already been paused (`fault_injector --pause return code: 0` at vtime 7278.64) and `active_faults` is `{}` at the failing moment. The drivers simply exceed the composer timeout and don't handle pipe closure, turning a slow command into a hard property violation. Neither of the other two runs contains a single `BrokenPipe` or composer `timed out`.
- **Evidence:**
  ```
  # occurrence 3 — finally_, ZERO faults active:
  7278.642888503615  antithesis_test_composer  "fault_injector --pause return code: 0"
  7297.149958942318  antithesis_test_composer  "Exception while running command: timed out"
  7315.274123846553  governance/finally_governance_summary.py
                     Error: Os { code: 32, kind: BrokenPipe, message: "Broken pipe" }
  7319.358443918172  command="governance/finally_governance_summary.py" command_return_code="1"
                     command_runtime="64.2003972530365" command_type="finally_"
                     task_status="finished" active_faults={}
    counterexample: input_hash=1122830749452613558 vtime=7319.358443918172

  # occurrence 1 — parallel driver:
  6847.747111917473  "Exception while running command: timed out"
  6864.977833152050  governance/parallel_driver_create_treasury_withdrawal.py
                     Error: Os { code: 32, kind: BrokenPipe, message: "Broken pipe" }
  6872.635933822719  command_return_code="1" active_faults={}
    counterexample: input_hash=-4682834917895161277 vtime=6872.635933822719
  ```
- **Pointer for saratomaz:** Two fixes. (1) Make the drivers SIGPIPE-tolerant — catch `BrokenPipeError` / ignore EPIPE and exit 0 on graceful teardown, so a composer timeout during shutdown doesn't read as a command failure. (2) Find out why `finally_governance_summary.py` needs > 64 s and `parallel_driver_create_treasury_withdrawal.py` > 25 s at that point, and either raise the command timeout or make them incremental. **Related smell worth checking at the same time:** in this run `govstate_invariant` and `vote_treasury_withdrawal` stopped emitting entirely after vtime ~3203 (44 and 20 invocations, all inside a 180 s window) while `create_treasury_withdrawal` kept running until 7216 — the invariant checkers appear to stop being scheduled two thirds of the way through the run.
- **Run ID:** `c0651b8e5b49dcb85a01b8d670b7a96d-59-13`

**🟨 Potential bug — `cluster fork depth < k` trips once on a partition heal** *(recurrence of W31/W32; absent in W33)*

- **Explanation:** `AlwaysOrUnreachable` from the `tracer-sidecar`. All **5 counterexamples resolve to the same underlying node trace event** — identical tip `57447a32…@32199`, `blockNo 2042`, host `p1`, wall clock `13:15:58/59` — replayed across 5 branch timelines, so this is one crossing, not five; and the sidecar's `forkExceededK` latch means "never recovers" is by design and is **not** independent evidence. The timing strongly suggests a lag-vs-fork artifact rather than a real deep reorg: the crossing lands 7 s after a partition heal, at the end of a dense clog storm (`Jammed`/`Slowed` on p1/p2/p3 from 6398 to 6447, `disruption_type: "Stopped"` on p1+p3 at 6447.4, `network restore ALL` at 6449.05 and 6455.97). At that instant the tracer had p1 at slot 32199 but p3/relay1 still at 32133/32148 — a ~50-slot lag, against genesis `securityParam=150`. The sidecar does not emit the depth value it computed, so this cannot be confirmed either way.
- **Evidence:**
  ```
  antithesis_assert assert_type=always display_type=AlwaysOrUnreachable must_hit=false
    id="cluster fork depth < k" hit=true condition=false
    details {"host":"p1","ns":"ChainDB.AddBlockEvent.AddedToCurrentChain","sev":"Notice",
             "at":"2026-08-21T13:15:58.5168694Z",
             "data":{"kind":"AddedToCurrentChain",
                     "newtip":"57447a32ca50ccda80d791bdb0f96a450aadab6bbdfb86686fbb8dbdb056b1f3@32199",
                     "newSuffixSelectView":{"blockNo":2042,"slotNo":32199,"weightBoost":0}}}
    counterexample: input_hash=7891761652475153983 vtime=6456.570018680068
    (also at vtime 6462.449… / 6473.506… / 6473.812… / 6476.831… — same tip)

  # fault context immediately before:
  6447.416376191890  fault clog  affected=["p3.example","p1.example"]  disruption_type="Stopped"
  6449.052095381077  fault network restore ALL
  6455.972362555796  fault network restore ALL
  # tracer tips at the crossing:
  6446.173866978148  p3 added 88478ac4…@32148
  6454.289480106905  p1 added 8efeea0b…@32188
  6456.680115176830  p1 added 57447a32…@32199
  ```
- **Pointer for saratomaz:** **Make the sidecar log the computed depth alongside the assertion** — without it this finding cannot be confirmed or cleared, three weeks running. Then check whether the "lagging" tip is an *ancestor* of the leading tip (pure partition lag → close it, and exclude paused/partitioned hosts from `clusterForkDepth`) or whether the two branches contain distinct post-divergence producers (genuine deep reorg → escalate to cardano-node). Also reconcile the `k` the sidecar uses against this cluster's genesis `securityParam=150` — W32's read of the sidecar had `defaultK=432`, which would not match.
- **Run ID:** `c0651b8e5b49dcb85a01b8d670b7a96d-59-13`

**🟦 Antithesis — `No Antithesis errors` failed once.** `c0651b8e5b49dcb85a01b8d670b7a96d-59-13`

**Cross-cutting root causes:**
1. **Setup time dominates every run.** `first_setup.py` = 2951–2991 s of vtime in all three runs. In run 1 that is 41 % of the 7.3 ks timeline; run 3 only had a 120-min budget to begin with. This single fact explains `action_near_expiry` (never leaves epoch 1) and the thin invariant sampling (`govstate_invariant` 44 samples inside a 180 s window). Fixing setup cost is the highest-leverage change available and would likely clear the longest-standing finding on this project.
2. **Fault-heal windows trip the latching sidecar fork-depth metric** — third occurrence in four weeks, still unconfirmable because the sidecar never emits the depth it computed. One instrumentation change closes this permanently, either as a real finding or as a metric artifact.
3. **Drivers are not shutdown-safe** — composer timeouts at end-of-run become `BrokenPipe` + exit 1 and violate an `Always` property, including with the fault injector paused.
4. **Benign but noisy (ruled out as a cause of anything above):** `Exception trying to kill driver, pid=…: Command 'kill -9 …' returned non-zero exit status 1` fires 50+ times at the setup→workload transition in **all three** runs. Likewise `treasury_withdrawal_vote_transient_failure` ×6 (`ConwayGovFailure (GovActionsDoNotExist …)` — vote submitted before the action landed on chain) is handled by the driver's retry path and its property passes.

**Roll-up:** 0/3 clean · `action_near_expiry` (all 3 runs, REAL after 4 weeks) · driver `BrokenPipe` exits (1 run, REAL) · `cluster fork depth < k` (1 run, potential) · `No Antithesis errors` (1 run, platform/unevidenced).

</details>

---

## Antithesis issues (consolidated)

| Project · owner | Status |
|---|---|
| `cardano-foundation/cardano-node-antithesis` (`cardano_node_master`) · cfhal | ⚠️ `No Antithesis errors` ×3 · `090078155e77760d5b88a153e60d7011-59-13`, `c7b4d1309ca735b7d13ccd3309bc6ac5-59-13`, `c2411bc7a22afe1050ea811f80c4ae2d-59-13` |
| `input-output-hk/cardano-node-tests-antithesis` (`cardano_node_governance`) · saratomaz | ⚠️ `No Antithesis errors` ×1 · `c0651b8e5b49dcb85a01b8d670b7a96d-59-13` |
| `cyber-castellum/dwarf` (`cardano_amaru_adversarial`) · j-gainsec | ✅ No issues (all four meta-properties pass in all 4 runs) |
| `cyber-castellum/dwarf` (`upstream_amaru_control`) · j-gainsec | ✅ No issues |
| `cyber-castellum/dwarf` (`cardano_node_dwarf`) · j-gainsec | ✅ No issues |
| `cyber-castellum/dwarf` (`cardano_amaru_dwarf_runtime`) · j-gainsec | ✅ No issues (the `4001` GHCR auth failure is client-side) |
| `input-output-hk/ouroboros-leios` (`leios-devnet`) · wolf31o2 | ✅ No issues (both incomplete runs trace to a customer config crash) |
| *(unattributed)* · unknown | ✅ No issues (the `4001` missing-tag failure is client-side) |

---

## Footer

- **Not analyzed (in-progress):** none — no `in_progress` runs fell in the window. (One `in_progress` run, `8884d50ef1864c5d25d7e11733512b13-59-13`, was created 2026-08-24 and is outside it.)
- **Not analyzed (cancelled):** none — zero cancelled runs this window.
- **Incomplete runs:** all **4** `incomplete` runs *were* triaged (not skipped) via the incomplete decision tree — `183fb53072dd0eefdbc48b97e456ce6e-59-13` and `a3eb62638722f625820aa6d812e0e280-59-13` resolved on branch **A** (build failed, `4001`, client-side); `82700c29973b118eccf9cb531f63be13-59-13` and `689de2593a07630ae6d66c8c0085026d-59-13` resolved on branch **B1** (build `ready:true` + real crash moment). No triage-report read was required for any of them.
- **Exclusion note:** runs created before `2026-08-17T00:00:00Z` or on/after `2026-08-24T00:00:00Z` are outside this window and were excluded. `snouty runs list -n 2000` returned 523 runs (2026-05-21 → 2026-08-24); **41** fell in-window across 8 projects.
- **Next-step offers:**
  - `antithesis-query-logs` to confirm fault-independence of the master `OtherParseException` restart failure across all timelines (`7e5500b254d56fb7fa47e09c9733ca87-59-13`), and to test whether a partition/pause heal always precedes the governance `cluster fork depth < k` first crossing.
  - `antithesis-query-logs` on `bb2ba66e1d863efbad2e0666e27d9276-59-13` to check for any `task_status: started` after vtime 73 in any history — that single query decides whether the adversarial composer-starvation finding is REAL or just an unreachable assertion.
  - `antithesis-workload` to raise the weight of `mixed-phase1/first_fee_valid_boundaries.py` (so the amaru fee boundary is sampled every run, not 1 in 4), to make the asteria and governance drivers EPIPE-tolerant, and to cut the governance `first_setup.py` cost so epochs can advance.
