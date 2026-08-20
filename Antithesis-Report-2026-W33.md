# Antithesis platform report — 2026-W33

**Analyzed window:** 2026-08-10 → 2026-08-16 (UTC) · **41 runs** across **3 projects** (17 triaged: 15 completed + 2 incomplete; 24 user-cancelled, not triaged) · tenant `pragma` · antithesis `v56-17` / `v59-13`

Cadence and publish path: [Antithesis-Reports](Antithesis-Reports).

Project-first triage separating **real client/SUT bugs**, **potential bugs**, and **genuine Antithesis-platform faults**. All run IDs are printed in full; no authenticated report URLs (open reports from the tenant UI by run ID).

---

## Projects at a glance

| Project · directory | Owner | Runs | Clean | Incomplete | State |
|---|---|---:|---:|---:|---|
| `input-output-hk/ouroboros-leios` · `leios-devnet` | wolf31o2 | 2 | 0 | 2 | 🔴 Fully blocked (config crash: networkMagic collision) |
| `cardano-foundation/cardano-node-antithesis` · `cardano_node_master` | cfhal | 37 | 3 | 0 | 🟠 Setup / CI-freshness gap (+ 1 🟦 Antithesis meta to verify) |
| `input-output-hk/cardano-node-tests-antithesis` · `cardano_node_governance` | saratomaz | 2 | 0 | 0 | 🟨 Potential · governance coverage gaps |

**Legend:** 🟥 **Real** (client/SUT bug or misconfig) · 🟨 **Potential bug** (unconfirmed / transient-under-fault) · 🟦 **Antithesis** (platform fault)

**New this week:** `ouroboros-leios · leios-devnet` (owner wolf31o2) launched its first runs in this window — both were blocked by a deterministic config collision (see below).

**Good news — two carry-over bugs did NOT recur this week:** the `cardano_node_master` **exit-1 crash-recovery** defect (W31 ×3, W32 ×1) produced **zero** occurrences across all 13 completed master runs, and the `cardano_node_governance` **`cluster fork depth < k`** trip (flagged W31/W32) did **not** fire in either governance run this window.

**Release note:** the master project ran two antithesis cohorts this week — the 9 `-59-13` runs and 4 `-56-17` runs. No SUT property failed in either cohort.

---

## Per-project detail (worst first)

<details>
<summary>🔴 <b>input-output-hk/ouroboros-leios · leios-devnet</b> — owner <b>wolf31o2</b> — Fully blocked: both runs crash on a networkMagic collision (0/2 clean, 2 incomplete)</summary>

**What's happening:** This project's first two runs both built cleanly (`[STATUS] {"ready": true}`) but never completed environment setup — the `dingo1` container (the Dingo Cardano node in the leios-devnet compose) refused to start and exited immediately during startup with a self-generated config-validation error. Both runs fail byte-identically, confirming a deterministic config bug rather than a flaky/session issue. Not an Antithesis fault — the crash is the customer container's own validation, no `antithesis_error` code, backtrace points at dingo.

**🟥 Real (client/SUT) — `dingo1` aborts on startup: networkMagic 164 claimed by both `preview` and the `musashi` prototype**

- **Explanation:** Dingo detects that networkMagic **164** identifies two different networks at once — the standard `preview` network and the `musashi` prototype network — and by design aborts rather than let the consensus/ledger-validation-disabled Musashi prototype be reachable from a standard config. With dingo down, environment setup can't complete, so both runs end as `incomplete`. Build succeeded and the failure moment is a real container crash (decision-tree branch **B1**), so the moment logs are conclusive — no report read needed.
- **Evidence:**
  ```
  # container dingo1, stream error (verbatim, identical in both runs):
  Error: invalid configuration: network identity conflict: network "preview"
  with networkMagic 164 identifies both the "preview" network and the Musashi
  prototype network (name "musashi", magic 164); the Musashi prototype disables
  consensus and ledger validation and must not be reachable from a standard
  network configuration
  # run 89d4440d… : build [STATUS] {"ready": true} · failure_moment input_hash=7497730018971518146 vtime=10.755480877589434 (crash stream at vtime 10.725812373915687)
  # run e2c7b9a7… : build [STATUS] {"ready": true} · failure_moment input_hash=-3940795824944532317 vtime=15.462469052756203 (crash stream at vtime 15.43484605755657)
  ```
- **Pointer for wolf31o2:** Fix the dingo network config in the leios-devnet harness — networkMagic **164** is being used for both `preview` and the `musashi` prototype. Either assign the devnet a distinct networkMagic (don't reuse 164/`preview`), or stop pointing dingo at `preview` while musashi occupies magic 164, so the two network identities no longer collide. Deterministic across both runs; no Antithesis-side action or report read is needed.
- **Run IDs:** `89d4440d6286b8350f94fd2b0aded3ae-56-17`, `e2c7b9a748d6ce691e51ee630c7f4f96-56-17`

**Roll-up:** 0 clean · both runs fully blocked by the same config crash before setup completed. No Antithesis-platform signal.

</details>

<details>
<summary>🟠 <b>cardano-foundation/cardano-node-antithesis · cardano_node_master</b> — owner <b>cfhal</b> — Setup/CI-freshness gap; no node bugs (3/13 completed clean, 24 cancelled)</summary>

**What's happening:** Of 37 runs in-window, 24 were **cancelled** (user-aborted, not triaged) and 13 completed. Of the 13 completed: 3 fully clean, 9 fail **only** a CI build-freshness meta-property (no images built in the last 72h), and 1 fails the `No Antithesis errors` meta-property once (moment log unreachable — see §D). **No cardano-node/asteria SUT bugs surfaced** — every SUT/SDK assertion observed was passing, including under active network partitions and node kills. The W31/W32 exit-1 crash-recovery defect did **not** recur.

**🟥 Real (setup/CI config) — `Recent software version provided` fails: no container built in the last 72 hours**

- **Explanation:** Antithesis flags this telemetry meta-property when *no* container in the setup was built within the last 72h. In every affected run the newest image is `cardano-moog-config` at ~9–11 days old; the SUT images are far older, and several carry no real build date at all (epoch-0/`SOURCE_DATE_EPOCH` reproducible-build timestamps → "20681 days"). Not a node crash — it means CI isn't pushing fresh nightly builds, so Antithesis is testing stale software and bisection value is lost. Fails deterministically in all 9 `-59-13` runs with zero fault dependence, hence REAL (setup) not potential.
- **Evidence:**
  ```
  # from fc3f9051… (other 8 near-identical):
  {"container":"cardano-moog-config","container_age":{"absolute_time_interval":"11d 11h 15m 32s"},"days_old":11}
  {"container":"configurator","container_age":{"absolute_time_interval":"118d 1h 24m 31s"},"days_old":118}
  {"container":"cardano-node","container_age":{"absolute_time_interval":"421d 12h 25m 2s"},"days_old":421}
  {"container":"cardano-node","container_age":{"absolute_time_interval":"1053d 6h 23m 30s"},"days_old":1053}
  {"container":"asteria-game","container_age":{"absolute_time_interval":"20681d 19h 15m 12s"},"days_old":20681}
  ```
- **Pointer for cfhal:** Wire CI to push a fresh build (at least one container, ideally `cardano-node`) to Antithesis nightly so at least one image is <72h old — see https://antithesis.com/docs/using_antithesis/ci/ . Also consider stamping real build dates on the `asteria-game`/`sidecar`/`tx-generator`/`tracer-sidecar` images (they currently show epoch-0). This is a config gap, not a code defect.
- **Run IDs (9):** `fc3f9051160b3d4401314cb1db4e8191-59-13`, `d788949ba58b3756cb8ce2727458f6c0-59-13`, `91d83a5ea049eb343864dfb5303e85dd-59-13`, `71e6d60442c2dcb1ebb4a6ed21c1fde5-59-13`, `cd3e01833ebebffbae68eb6a9d95772e-59-13`, `c2d8868172e9990a9b99ce628090ced2-59-13`, `0f3924424d535e84f34e06b3cc3bc8c9-59-13`, `f9d58630391537e8eac1bbbf74b7eda8-59-13`, `a343d4cbfb81814762eaf47269c480be-59-13`

**🟦 Antithesis — `No Antithesis errors` meta-property fails once (moment log unreachable, not fully evidenced)**

- **Explanation:** This meta-property aggregates errors emitted by Antithesis system components inside the test env; its own description says a failure "could represent misconfiguration of your system, or could reflect a bug in Antithesis itself." It fired exactly once in one run. The moment log could not be retrieved to confirm the underlying error — the CLI log window caps at vtime ~172, before the failing moment at vtime 211.135, and the requested `input_hash` doesn't appear in the returned window. No `antithesis_error` / 3xxx / "session failed" text appeared in what was returned, and nothing traces it to customer code — so it lands in Antithesis-platform per the conservative rule, but flagged **not fully evidenced**.
- **Evidence:**
  ```
  Name    No Antithesis errors
  Status  failing
  Examples: failing  input_hash=-295200600061224434  vtime=211.1352738763671
  # `snouty runs logs 5548… -295200600061224434 211.135…` returned a window capping at vtime ~172; input_hash not present; no antithesis_error field in returned lines.
  ```
- **Pointer for cfhal:** Likely no customer action. Confirm/reclassify via `antithesis-debug` (MVD) on the moment — if the error names a customer container/SDK channel it moves to REAL/POTENTIAL; if it's an internal Antithesis component fault it stays platform. Raise with Antithesis to inspect the internal error (moment is beyond the CLI-returned log window). Rolled up in §D.
- **Run ID:** `5548d8045d456d1039855cb54d09b395-56-17`

**Clean detail:** 3/13 completed runs fully clean (no failing properties): `6d3c8d21cb74628a617d0edc7055e05e-56-17`, `7e32d517ece68a3b823491d80a9be329-56-17`, `6898304308225951da5435610f5f31c4-56-17`.

**Roll-up:** 3 clean · CI-freshness gap (9 runs, setup) · `No Antithesis errors` (1 run, platform/unevidenced) · 24 cancelled (not triaged). No cardano-node SUT bug; exit-1 crash-recovery did not recur.

</details>

<details>
<summary>🟨 <b>input-output-hk/cardano-node-tests-antithesis · cardano_node_governance</b> — owner <b>saratomaz</b> — Potential governance coverage gaps (0/2 clean)</summary>

**What's happening:** Both runs completed and were fully triageable; neither is clean, but every failure is a `Sometimes` liveness assertion that was never satisfied (`example_count:0`) — no `Always`-assertion violations, no node crashes/panics, and no Antithesis-platform errors. Node health is intact throughout (`committee_quorum_maintained`=true `{"authorized":5,"min":2}`, `govstate_well_formed`=true, `govstate_invariant_exits_zero`=true in both runs). The W31/W32 `cluster fork depth < k` trip did **not** recur this window.

**🟨 Potential bug — `action_near_expiry` never satisfied (governance coverage gap)** *(carry-over from W31/W32)*

- **Explanation:** The test wants to observe, at least once, a governance action close to its expiry epoch. It never happened — the cluster only ever advanced to **epoch 1**, and actions have a multi-epoch lifetime, so none could approach expiry in the ~3000s of virtual runtime. A workload/duration limitation, not a node defect.
- **Evidence:**
  ```
  antithesis_assert assert_type=sometimes condition=false id="action_near_expiry" details={"epoch":1,"near":0}
  # R1 0b2e2868… : input_hash=-8210848942583038439 vtime=3027.907985812053 (counterexample_count 2164)
  # R2 c72b17d9… : input_hash=1509488073928733553  vtime=3028.7170786145143 active_faults={} (counterexample_count 740)
  ```
- **Pointer for saratomaz:** Extend run duration and/or force faster epoch advancement so actions reach the near-expiry window, or lower `govActionLifetime` in the test cluster config so actions approach expiry within the epochs the run reaches. If actions still never register as near-expiry after epochs advance, re-triage as a possible SUT/expiry-accounting bug.
- **Run IDs:** `0b2e2868b7d71583f1b7e252a47196a7-56-17`, `c72b17d9957bb3aa01139e77cb38dce6-56-17`

**🟨 Potential bug — `action_majority_reached` never satisfied (R1 only)** *(new this week)*

- **Explanation:** The test wants to see an action accumulate enough votes to reach majority. In R1 it never did — only the SPO voted (an abstain); CC and DReps never voted, so the total stayed at 1 vs the 7 needed. This property is **absent** from R2's failing list, meaning an action *did* reach majority at least once in R2 — so this is coverage-dependent/intermittent, not a stable node failure. A `node_pause` on `p1` was active at the failing instant but the node stayed healthy (votes exited zero, govstate well-formed).
- **Evidence:**
  ```
  # R1 0b2e2868… : input_hash=-8433415926078597126 vtime=3037.996595271165 (counterexample_count 124)
  assert_type=sometimes condition=false id="action_majority_reached" details={"majority":7,"total":1}
  # corroborating same timeline:
  id="action_voted_by_all_roles" condition=false details={"cc":0,"drep":0,"spo":1}
  id="vote_decision_abstain_by_spo" condition=true details={"decision":"abstain","voter":"spo"}
  active_faults={"node_pause":{"p1":3035.3589555167127}}
  ```
- **Pointer for saratomaz:** Drive CC-member and DRep votes in the workload (not just SPO abstains) so actions can accumulate to the majority threshold; since R2 achieved it, this is intermittent workload coverage rather than a node bug.
- **Run ID:** `0b2e2868b7d71583f1b7e252a47196a7-56-17`

**Cross-cutting root cause:** both findings point to the same systemic gap — the governance workload isn't advancing far enough (epochs stall near 1, voting dominated by SPO abstains) — so the multi-vote / long-horizon `Sometimes` scenarios rarely or never realize. Fix once via `antithesis-workload`: (a) run long enough / advance epochs so actions approach expiry, and (b) submit CC and DRep votes so actions reach majority.

**Roll-up:** 0 clean · `action_near_expiry` (both runs, potential/coverage) · `action_majority_reached` (1 run, potential/coverage). No confirmed node bug, no Antithesis-platform failure; fork-depth trip did not recur.

</details>

---

## Antithesis issues (consolidated)

| Project · owner | Status |
|---|---|
| `input-output-hk/ouroboros-leios` (`leios-devnet`) · wolf31o2 | ✅ No issues (both incomplete runs traced to a customer config crash) |
| `cardano-foundation/cardano-node-antithesis` (`cardano_node_master`) · cfhal | ⚠️ `No Antithesis errors` meta-property failed once, moment log unreachable — verify via `antithesis-debug` · `5548d8045d456d1039855cb54d09b395-56-17` |
| `input-output-hk/cardano-node-tests-antithesis` (`cardano_node_governance`) · saratomaz | ✅ No issues (all meta-properties passed) |

---

## Footer

- **Not analyzed (in-progress):** none — no `in_progress` runs fell in the window.
- **Not analyzed (cancelled):** 24 user-cancelled runs on `cardano_node_master` were not triaged (cancelled runs are user-aborted and carry no root-cause evidence): `31b053aacd78b8fa1c0a8c9a8b88688a-56-17`, `ee4e5c69466f5842584375d76a800d69-56-17`, `9c7aacb9c22ef175a8035d468871e730-56-17`, `cb36f396b5c53e5c7fa83d99d30bfa7e-56-17`, `1ef424c42189476708b51cccf6f8442f-56-17`, `ad1523dcfa51b56876ba33a82d1c6895-56-17`, `16b3f9842fa20834c0332d3b71d58a13-56-17`, `b4f1a5baa522a5ef2bac32230383d9ee-56-17`, `e5a54a12ab3255a1fede85b0956686bf-56-17`, `6f52b923e1dcc28db7c361fed8e38cd7-56-17`, `5c476ee498b68d334ea5a3ac6957ccf9-56-17`, `6e4fa5c178ccdc44f1858a6a45b0bac1-56-17`, `29645572d860c9989cb4f948de53f37b-56-17`, `53c0cea86769d81356d08d9503f192e5-56-17`, `8b1ffa2ca7a0895f24efc422aba40c65-56-17`, `6dfb22360da4389d4cb33e4febeff198-56-17`, `cc8e16017ba8515807d46bc99984a370-56-17`, `6ad1da3dcf8b59061311173907992635-56-17`, `c422d047fdb9cb27613ff32256e77bd5-56-17`, `8bc8f20a5b605e5c173adf277cee0982-56-17`, `dd9350edbcf8790db54c5f73801808e1-56-17`, `a2df8d3bb12d404a5059c5a6d6634462-56-17`, `06cc2be67375683f7d8e99ea70f059a5-56-17`, `1957d2e824033051f48475a8aad4db93-56-17`.
- **Incomplete runs:** the 2 `ouroboros-leios` runs *were* triaged (not skipped) via the incomplete decision tree — both resolved to a client config crash from build-`ready` + real crash moment (branch B1); no report read was needed.
- **Exclusion note:** runs created before `2026-08-10T00:00:00Z` or on/after `2026-08-17T00:00:00Z` are outside this window and were excluded. `snouty runs list -n 2000` returned all runs; 41 fell in-window across 3 projects.
- **Next-step offers:** `antithesis-debug` (MVD) on the master `No Antithesis errors` moment (`5548d8045d456d1039855cb54d09b395-56-17` @ `input_hash=-295200600061224434 vtime=211.1352738763671`) to recover the internal error string the plain log fetch can't reach; `antithesis-workload` to extend the governance workload (epoch advancement + CC/DRep voting) so the two `Sometimes` assertions can be satisfied.
