# Antithesis platform report — 2026-W35

**Analyzed window:** 2026-08-24 → 2026-08-30 (UTC) · **16 runs** across **4 projects** (all 16 triaged: 14 completed + 2 incomplete; 0 cancelled, 0 in-progress) · tenant `pragma` · antithesis `v59-13` (single cohort)

Cadence and publish path: [Antithesis-Reports](Antithesis-Reports).

Project-first triage separating **real client/SUT bugs**, **potential bugs**, and **genuine Antithesis-platform faults**. All run IDs are printed in full; no authenticated report URLs (open reports from the tenant UI by run ID).

---

## Projects at a glance

| Project · directory | Owner | Runs | Clean | Incomplete | State |
|---|---|---:|---:|---:|---|
| `input-output-hk/ouroboros-leios` · `leios-devnet` | wolf31o2 | 1 | 0 | 1 | 🔴 Fully blocked (networkMagic 164 collision — **unfixed since W33, 3rd week**) |
| `cyber-castellum/dwarf` · `cardano_amaru_dwarf_runtime` | j-gainsec | 1 | 0 | 1 | 🔴 Fully blocked (**same** networkMagic 164 collision — spread to a 2nd project) |
| `input-output-hk/cardano-node-tests-antithesis` · `cardano_node_governance` | saratomaz | 3 | 1 | 0 | 🟠 Setup issues (cardano-cli era mismatch) + 🟨 fork-depth check to confirm |
| `cardano-foundation/cardano-node-antithesis` · `cardano_node_master` | cfhal | 11 | 6 | 0 | 🟢 Healthy (only CI-freshness metadata fails, ×5) |

**Legend:** 🟥 **Real** (client/SUT bug or misconfig) · 🟨 **Potential bug** (unconfirmed / transient-under-fault) · 🟦 **Antithesis** (platform fault)

**7 of 14 completed runs were fully clean this week** — a real recovery from W34's 0/37. All 11 `cardano_node_master` runs passed every functional cardano-node property; the `Recent software version provided` failure count dropped from 28 (all runs, W34) to 5.

**The dingo networkMagic collision has spread.** The `networkMagic 164` preview/musashi identity conflict that fully blocked `leios-devnet` in W33 and W34 is **still unfixed** (3rd consecutive week, 5 runs burned total) — and this week the **same fatal error** killed `cardano_amaru_dwarf_runtime`'s only run too. Both projects start dingo from the same conflicted network config; one client-side fix unblocks both.

**Biggest new finding:** the governance workload can be entirely disabled by a `cardano-cli` era-support gap — `TODO Dijkstra: shelleyBasedEraConstraints: era not supported` is a literal TODO in cardano-api 11.0.0.0, and it deterministically killed all governance setup in one of three runs (the other two used images that didn't hit it).

**Needs owner confirmation:** `cluster fork depth < k` fired in 2 of 3 governance runs — once under clock/network faults, once with zero faults active but with sidecar evidence suggesting a possible fork-depth bookkeeping artifact across node restarts. See the governance section.

**Zero Antithesis-platform faults this week** — every finding traced to client-side code, images, or configuration.

---

## Per-project detail (worst first)

<details>
<summary>🔴 <b>input-output-hk/ouroboros-leios · leios-devnet</b> — owner <b>wolf31o2</b> — Fully blocked: same networkMagic collision as W33/W34, still unfixed (0/1 clean, 1 incomplete)</summary>

**What's happening:** The single run built cleanly (`[STATUS] {"ready": true}`) and then died during environment startup because `dingo1` aborts with its own config-validation error — identical to the four runs reported in W33 and W34. **5-for-5 across three weeks**, fully deterministic, fix still not applied. Decision-tree branch **B1** (real failure moment `input_hash -49056220240264497` / `vtime 13.656858968781307` — exactly the dingo1 death event; report not needed). No failing properties — the run never reached the workload phase. No faults active (`active_faults: {}`), no Antithesis fault anywhere in the logs.

**🟥 Real (client/SUT) — `dingo1` aborts at startup: networkMagic 164 claimed by both `preview` and the `musashi` prototype** *(carry-over from W33/W34, unfixed — 3rd consecutive week)*

- **Explanation:** Dingo's own validation refuses to start when one networkMagic identifies two different networks, because the Musashi prototype disables consensus and ledger validation and must not be reachable from a standard config. It exits code 1 within ~200 ms of container start; with dingo down, compose setup never finishes and the run ends `incomplete` before any testing happens.
- **Evidence:**
  ```
  vtime 13.460523  dingo1  [entrypoint] Starting dingo serve --logging-level warn
  vtime 13.525420  dingo1  2026/08/28 15:41:07 ERROR invalid configuration: network identity conflict:
                           network "preview" with networkMagic 164 identifies both the "preview" network
                           and the Musashi prototype network (name "musashi", magic 164); the Musashi
                           prototype disables consensus and ledger validation and must not be reachable
                           from a standard network configuration
  vtime 13.656859  containers_meta  dingo1 event: "died", container_exit_code: 1
                   image: ghcr.io/blinklabs-io/dingo:main-antithesis
  ```
- **Pointer for `wolf31o2`:** Fix the dingo network configuration — the "preview" network is defined with `networkMagic 164`, which collides with dingo's built-in "musashi" prototype network (preview's canonical magic is 2) — or pin/update `ghcr.io/blinklabs-io/dingo:main-antithesis` if this is a dingo `main` regression. The same error now also blocks `cyber-castellum/dwarf · cardano_amaru_dwarf_runtime` (see next section) — one fix likely unblocks both.
- **Run:** `9238176644df21528a8695b57b11d372-59-13`

</details>

<details>
<summary>🔴 <b>cyber-castellum/dwarf · cardano_amaru_dwarf_runtime</b> — owner <b>j-gainsec</b> — Fully blocked: same dingo networkMagic collision as leios-devnet (0/1 clean, 1 incomplete)</summary>

**What's happening:** The run built fine (`[STATUS] {"ready": true}`) and compose startup proceeded normally (init containers completed, `pool1/2/3` and `dingo1` started) — then `dingo1` hit the **exact same fatal network-identity conflict that blocks `leios-devnet`** and died with exit code 1 ~8 minutes into the 60-minute run. Health-check waits on the pools never resolved and the session stalled out `incomplete`. Decision-tree branch **B1** (real failure moment `input_hash 8410155517953626580` / `vtime 15.17079777852632`). No failing properties (the workload phase was never reached), no panics, no Antithesis-binary backtraces, no `antithesis_error` codes anywhere.

**🟥 Real (client/SUT) — `dingo1` fatal "network identity conflict" (preview vs musashi, networkMagic 164) kills environment startup**

- **Explanation:** Same root cause as leios-devnet above: the dingo config identifies the "preview" network with networkMagic 164, which dingo also recognizes as its "musashi" prototype network (which disables consensus/ledger validation), so it hard-fails as a safety measure. With dingo1 dead, environment setup can never complete.
- **Evidence:**
  ```
  vtime 13.460523  dingo1  [entrypoint] Starting dingo serve --logging-level warn
  vtime 13.525420  dingo1  2026/08/28 15:41:07 ERROR invalid configuration: network identity conflict:
                           network "preview" with networkMagic 164 identifies both the "preview" network
                           and the Musashi prototype network (name "musashi", magic 164); the Musashi
                           prototype disables consensus and ledger validation and must not be reachable
                           from a standard network configuration
  # setup stream ends at vtime 13.5158 with pool1/2/3 "Waiting"; all logging stops ~13.6569
  ```
- **Pointer for `j-gainsec`:** Correct the networkMagic / network-name in the dingo1 config (preview's canonical magic is 2, not 164) or remove the musashi-prototype identity overlap — coordinate with `wolf31o2`, who has the identical blocker on `leios-devnet` (test `amaru-v2`, commit `661a17c1babfd662bbffefed998087f4749b2f40`, try 2).
- **Run:** `eea71a66f0c827ad59ceba6b80efd651-59-13`

</details>

<details>
<summary>🟠 <b>input-output-hk/cardano-node-tests-antithesis · cardano_node_governance</b> — owner <b>saratomaz</b> — Setup issues: cardano-cli era mismatch killed one run's workload; fork-depth check needs confirmation (1/3 clean)</summary>

**What's happening:** One of three runs had its entire governance workload deterministically blocked by a `cardano-cli` era-support gap, cascading into 4 property failures with a single root cause. A fork-depth-vs-k consensus check fired in two runs — once under faults, once fault-free — and needs owner confirmation. The third run was fully clean: `cdbbd8f51cdbbf7ddfeb6af7013c3086-59-13`.

**🟥 Real (client/SUT) — governance workload dead on arrival: `cardano-cli` has no Dijkstra-era support (`governance/first_setup.py`, `setup_registration_failed`, `govstate_unavailable`, `eventually_cold_start`)**

- **Explanation:** The very first setup step — a UTxO query against the faucet address — crashes `cardano-cli` because the cardano-api library baked into the gov-cli image has not implemented the era the cluster runs in ("Dijkstra" is a literal TODO in cardano-api 11.0.0.0). Setup registration fails deterministically in every explored history (11,521 counterexamples, 0 passes — never recovered anywhere in the multiverse), which cascades into `setup_registration_failed`, `govstate_unavailable` (18,403 counterexamples), and `eventually_cold_start` (7,276 counterexamples). No fault injection involved — it reproduces at vtime ~72, seconds after startup. **One era-support mismatch explains all 4 workload property failures — fix once.**
- **Evidence** (moment `input_hash=-4550129095066235529`, `vtime=72.9211075536441`):
  ```
  72.9211038784124 [governance/first_setup.py/error] registration tx failed: An error occurred running a CLI command
    `cardano-cli conway query utxo --output-json --address addr_test1vrg8yr0wnvmfuhvhtvvkjw3uajck03czz9r58jmd729z07gaa6azp
     --testnet-magic 42 --socket-path /state/node.socket` on path `/`:
  72.9211038786452 [governance/first_setup.py/error] cardano-cli: TODO Dijkstra: shelleyBasedEraConstraints: era not supported
  72.9211040218360 [governance/first_setup.py/error]   error, called at src/Cardano/Api/Era/Internal/Eon/ShelleyBasedEra.hs:264:38
     in cardano-api-11.0.0.0-K8scnmKfM4O4lRYxcYLHWD:Cardano.Api.Era.Internal.Eon.ShelleyBasedEra
  ```
- **Pointer for `saratomaz`:** Align the gov-cli image's cardano-cli/cardano-api version with the era the testnet boots into (use a build with Dijkstra-era support, or pin the cluster to Conway) — runs `91083ff89d0aa228495b4764e0df8060-59-13` and `cdbbd8f51cdbbf7ddfeb6af7013c3086-59-13` did not hit this, so compare their image tags.
- **Run:** `7bde91d2f22381179c0e364dbc1e6cb1-59-13`

**🟨 Potential bug — `cluster fork depth < k` fired in 2 of 3 runs (once fault-free)**

- **Explanation:** The tracer-sidecar's consensus-safety check detected a node switching to a chain that forks deeper than the security parameter k. In run `91083ff89d0aa228495b4764e0df8060-59-13` the violation (p3, slot 33085) came ~18–43 s after active `clock_skip`/`network_clog` faults (5 counterexamples, 0 passes) — plausibly fault-induced, but a fork deeper than k under those faults would still be a common-prefix concern worth confirming. In run `7bde91d2f22381179c0e364dbc1e6cb1-59-13` it fired (p2, slot 9030) with **zero faults active** and no fault for the preceding ~28 virtual minutes (289 counterexamples) — which would point at a real safety issue, except the sidecar's own per-node chain log shows all four nodes adding the same blocks in lockstep right through the violation, and p1/p2/p3 had restarted earlier at vtime 90–96, so a fork-depth bookkeeping artifact in the sidecar across restarts can't be ruled out. That run's environment was also degraded by the setup failure above.
- **Evidence:**
  ```
  # run 7bde91d2f22381179c0e364dbc1e6cb1-59-13, input_hash=2665652387348556031, vtime=1821.6654526600616, active_faults={}:
  antithesis_assert: id="cluster fork depth < k", condition=false, host=p2,
  ns=ChainDB.AddBlockEvent.AddedToCurrentChain, newtip=2afec36752281a4cc3ba43d432f1f296d0138b9292c618b4ece7eb9324a004f0@9030, blockNo=474

  # run 91083ff89d0aa228495b4764e0df8060-59-13, input_hash=-2720068938932958511, vtime=6629.508373256074, last clock_skip at vtime 6611.27:
  antithesis_assert: id="cluster fork depth < k", condition=false, host=p3,
  ns=ChainDB.AddBlockEvent.AddedToCurrentChain, newtip=cce02e34d8a8e3928e5b6d089298d9d108982d1bd94b439cfd2a7dcb36099c11@33085, blockNo=2371
  ```
- **Pointer for `saratomaz`:** First verify the tracer-sidecar's fork-depth computation survives node restarts (a false positive there would explain the fault-free occurrence); then confirm the second run's fork against ChainDB `SwitchedToAFork` traces at the moment above — a genuine >k fork under clock_skip alone should be escalated to the consensus team.
- **Runs:** `7bde91d2f22381179c0e364dbc1e6cb1-59-13`, `91083ff89d0aa228495b4764e0df8060-59-13`

</details>

<details>
<summary>🟢 <b>cardano-foundation/cardano-node-antithesis · cardano_node_master</b> — owner <b>cfhal</b> — Healthy: all functional properties pass in all 11 runs; only the CI-freshness meta-check fails (6/11 clean)</summary>

**What's happening:** All 11 master-branch runs passed every functional cardano-node property this week. The only signal is that 5 runs tested images with no build newer than ~18 days (worsened by epoch-zero timestamps on Nix-built containers), pointing at a nightly CI push that isn't firing consistently. That's a large improvement over W34, when this check failed in all 28 runs.

**Clean runs (6):** `bc2480b07a9e9bc919cb8af9e8e9b290-59-13`, `d8644cad5ce8ba30fd0f797349a2dc53-59-13`, `693a97ab001cf1b656ddf35892f24746-59-13`, `75d0e4e0d8cc15d5b7ae6de5317669d9-59-13`, `c689f222dd180486b933cb8cdef7b479-59-13`, `3bcd29fd8338a7f2d88d990cee6f0822-59-13`

**🟥 Real (client CI/build hygiene, not a node defect) — `Recent software version provided` failed in 5 runs** *(carry-over from W33/W34, much reduced: 28 → 5 runs)*

- **Explanation:** Antithesis's built-in CI-integration health check fails when no container in the setup was created within 72 hours of the run. In these 5 runs the newest image (`cardano-moog-config`) was 18–19 days old; `cardano-node` itself reads 429–1061 days old, and four containers (`asteria-game`, `sidecar`, `tracer-sidecar`, `tx-generator`) show 20690 days — a Unix-epoch (1970) creation timestamp characteristic of reproducible builds (Nix / `SOURCE_DATE_EPOCH=0`), not genuinely 56-year-old software. So this is partly a real staleness signal (nothing pushed fresh in ~2.5 weeks for these runs) and partly zeroed image timestamps making the check pessimistic. The 6 clean runs in the same week did contain a sub-72 h container, so the nightly-push pipeline works intermittently — it just didn't fire (or didn't rebuild) ahead of these 5. This is a telemetry/meta property with no counterexample moment, so there are no per-failure logs; the counterexample values below are the complete evidence.
- **Evidence** (verbatim counterexamples, run `51ad3302def46af8bae836b8fd8e1f78-59-13`; no moment exists for this meta-property):
  ```
  {"container":"cardano-moog-config","container_age":{"absolute_time_interval":"19d 17h 41m 53s"},"days_old":19}
  {"container":"cardano-node","container_age":{"absolute_time_interval":"429d 18h 51m 23s"},"days_old":429}
  {"container":"cardano-node","container_age":{"absolute_time_interval":"1061d 12h 49m 51s"},"days_old":1061}
  {"container":"tx-generator","container_age":{"absolute_time_interval":"20690d 1h 41m 33s"},"days_old":20690}
  ```
- **Pointer for `cfhal`:** Ensure the nightly CI job rebuilds and pushes at least one image before every scheduled run, and set a real image creation timestamp on the Nix/reproducibly-built images (currently epoch-zero) so the freshness check reflects actual build age.
- **Runs:** `51ad3302def46af8bae836b8fd8e1f78-59-13`, `2f2ecc26ed603f15667246f88d8eb5d0-59-13`, `8884d50ef1864c5d25d7e11733512b13-59-13`, `d20e04a5b20386063e0d8756b1842af4-59-13`, `25a2e4a942f273c04099d3a05e327eba-59-13`

</details>

---

## Antithesis issues (consolidated)

**None this week** — all 16 runs triaged; every finding traced to client-side code, images, or configuration.
