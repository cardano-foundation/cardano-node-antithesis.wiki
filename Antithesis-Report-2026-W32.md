# Antithesis platform report — 2026-W32

**Analyzed window:** 2026-08-03 → 2026-08-09 (UTC) · **22 runs** across **2 projects** · tenant `pragma` · antithesis `v56-17`

Cadence and publish path: [Antithesis-Reports](Antithesis-Reports).

Project-first triage separating **real client/SUT bugs**, **potential bugs**, and **genuine Antithesis-platform faults**. All run IDs are printed in full; no authenticated report URLs (open reports from the tenant UI by run ID).

---

## Projects at a glance

| Project · directory | Owner | Runs | Clean | Incomplete | State |
|---|---|---:|---:|---:|---|
| `cardano-foundation/cardano-node-antithesis` · `cardano_node_master` | cfhal | 20 | 19 | 0 | 🟠 Node bug (recurring exit-1 crash-recovery) |
| `input-output-hk/cardano-node-tests-antithesis` · `cardano_node_governance` | saratomaz | 2 | 0 | 0 | 🟠 Potential / setup · coverage gap |

**Legend:** 🟥 **Real** (client/SUT bug or misconfig) · 🟨 **Potential bug** (unconfirmed / transient-under-fault) · 🟦 **Antithesis** (platform fault)

**Quiet week:** only two projects launched runs in W32 (both recurring testnets). No Antithesis-platform faults in either project — all meta-properties passed, no `antithesis_error` 3xxx, no session failures. The W31 `No Antithesis errors` meta-property failure on `cardano_node_master` did **not** recur.

**Cross-cutting (carry-over from W31):** the `cluster fork depth < k` assertion is still the sole safety trip on `cardano_node_governance`. W31 flagged the same assertion misbehaving in both `cardano_amaru` and `cardano_node_governance`; `cardano_amaru` had no runs this window, but the shared assertion still warrants a single central review (see the governance section for this week's refined lag-vs-fork hypothesis).

---

## Per-project detail (worst first)

<details>
<summary>🟠 <b>cardano-foundation/cardano-node-antithesis · cardano_node_master</b> — owner <b>cfhal</b> — Node bug: exit-1 crash-recovery recurs (19/20 clean)</summary>

**What's happening:** 19 of 20 runs fully clean. A single run reproduces the W31 crash-recovery defect: after an ungraceful SIGKILL fault, cardano-node fails to restart cleanly and exits **1** with a "Generic parse exception: ExitSuccess" — with **no faults active** at the moment of death. This is the same signature as W31 (which saw it in 3 runs); frequency is down this week but the defect is unfixed. No Antithesis-platform signal (no `antithesis_error`, `No Antithesis errors` meta-property passing).

**🟥 Real (client/SUT) — cardano-node exits code 1 with "Generic parse exception: ExitSuccess" on restart after a kill fault** *(recurs from W31)*

- **Explanation:** A kill fault SIGKILLed `relay3` at vtime 5376.96 (exit 137, expected). The harness restarted it at 5391.21; ~0.5s into startup, immediately after printing its NodeConfiguration, the node itself wrote to stderr and exited **1** — with `active_faults:{}`. Over the whole run relay3 died 21× graceful (exit 0) and 20× SIGKILL (exit 137, tolerated) but **exactly once with exit 1**. The error text is emitted by cardano-node itself, so this is the node failing to recover from an ungraceful kill (most likely an on-disk DB/ledger state left inconsistent by the SIGKILL), not fault noise. Kill faults are expected operating conditions the node must survive.
- **Evidence:**
  ```
  5391.209835  relay3 stderr: OtherParseException ExitSuccess
  5391.209838  relay3 stderr: cardano-node: Generic parse exception:
  5391.220747  relay3 stderr: ExitSuccess
  # death event (verbatim moment):
  {"moment":{"input_hash":"6830803323293833592","vtime":5391.706464075483},
   "source":{"name":"containers_meta"},"name":"relay3",
   "container_exit_code":1,"event":"died","active_faults":{}}
  # relay3 image: ghcr.io/intersectmbo/cardano-node@sha256:007da77899...
  ```
- **Pointer for cfhal:** Same fix target as W31 — cardano-node's shutdown/startup signal handling. Reproduce a `kill -9` mid-operation then restart; the "OtherParseException ExitSuccess / Generic parse exception" on stderr points at a parser (config or on-disk state) that surfaces `ExitSuccess` as an exception and exits 1 instead of recovering. Confirm the root cause by inspecting relay3's `/state` DB at the failed restart via `antithesis-debug` (moment `input_hash=6830803323293833592 vtime=5391.706464075483`).
- **Run ID:** `039da8566d397dc4e9d635628888a273-56-17` (property `container: relay3, exit code: 1`, group "No unexpected container exits"). Not observed in the other 19 runs.

**Clean detail:** 19/20 runs fully clean including all Antithesis meta-properties. Tooling note: `snouty runs events` returned no rows for this event-style property, so recurrence within the run was established directly from the moment log's `containers_meta` exit tally (1× exit 1 vs 41× expected exits).

**Roll-up:** 19 clean · exit-1 crash-recovery (1). Regression status: better than W31 (3 → 1 run), but the underlying bug is still open.

</details>

<details>
<summary>🟠 <b>input-output-hk/cardano-node-tests-antithesis · cardano_node_governance</b> — owner <b>saratomaz</b> — Potential fork-depth trip + coverage gap (0/2 clean)</summary>

**What's happening:** Both runs completed and were fully triageable; neither is clean. The only two findings are both **potential**, not confirmed SUT bugs and not Antithesis: (1) the `cluster fork depth < k` safety assertion trips under heavy injected partition/pause faults — likely counting a lagging/partitioned node as a fork — and (2) a `action_near_expiry` coverage gap where the run never advanced far enough for a governance action to approach expiry. All governance/voting properties and all Antithesis meta-properties pass. No node crashes/panics, over-severe logging, or harness timeouts in the counterexample logs.

**🟨 Potential bug — `cluster fork depth < k` trips under injected partition/pause faults (lag-vs-fork metric artifact?)** *(carry-over from W31)*

- **Explanation:** `cluster fork depth < k` is an `AlwaysOrUnreachable` assertion from the `tracer-sidecar` (`ForkTree.hs` / `Sidecar.hs`, `defaultK=432`). It computes cluster-wide fork depth as `max(tip.chainLength) − commonAncestor.chainLength` across **all** hosts and latches once the value reaches k (`forkExceededK = forkExceededK st || d >= k`) — so "never recovers" is by design, not independent evidence. Both runs are saturated with faults (RUN1 alone: `network_partition`×197, `node_pause`×376, `network_clog`×573, `clock_skip`×113). Under Ouroboros Praos, common-prefix (k) is only guaranteed under network synchrony, which `network_partition`/`node_pause` deliberately break — so a node that is merely behind, or a partition that lets two sides extend independently, produces a large `max − commonAncestor` without any genuine committed-block reorg. `cluster fork observed` (Sometimes, `must_hit`) **passes** in both runs, so the fork path is exercised as intended.
- **Evidence:**
  ```
  # RUN2 counterexample — fault active at the failing instant:
  active_faults = {"node_pause":{"p3":6416.560913802823}}   # p3 paused; failure fired at vtime 6422.055
  # RUN1 first crossing — faults quiescent at the moment, but divergence accumulated during earlier partition/pause windows (latch reports it here):
  input_hash=-6980040510190104291 vtime=6887.512785841944
    details {"kind":"AddedToCurrentChain","host":"p1","ns":"ChainDB.AddBlockEvent.AddedToCurrentChain","newtip":"202a704d...@34342"}
  ```
- **Pointer for saratomaz:** Confirm-or-clear by checking, at the failing moment, whether the "lagging" tip is an *ancestor* of the leading tip (pure lag/partition = expected, close it) or whether the two branches contain distinct post-divergence producers with faults quiescent long enough for Praos to settle (genuine deep reorg = escalate to cardano-node). Consider making `clusterForkDepth` exclude paused/partitioned hosts, or distinguish "lag" from "divergence," so `node_pause`/`network_partition` don't trivially trip the k=432 latch. This refines W31's "mis-implemented assertion" hypothesis — the deeper look this week points at fault-induced lag rather than a broken value. Also worth checking why the `cluster_fork_depth_N` threshold Sometimes assertions (depth 2/3/5/10/…) aren't being reported, which would show the actual peak depth beyond k. Confirm fault-independence with `antithesis-query-logs` on `cluster fork depth < k` (does a partition/pause window always precede the first k-crossing?).
- **Run IDs:** `304b090fcd8c467db96694ed4ee9e8e6-56-17` (first crossing `input_hash=-6980040510190104291 vtime=6887.512785841944`, faults quiescent at the moment), `b6c5aca33c927ea4f64a2644a2c0a20c-56-17` (`input_hash=-6654944777093088368 vtime=6422.055356974946`, `node_pause p3` active)

**🟨 Potential bug — `action_near_expiry` never satisfied (governance coverage gap)** *(carry-over from W31)*

- **Explanation:** `action_near_expiry` is a `Sometimes` assertion from the `gov-cli.example` workload; it fails because it was *never* true — all 656 occurrences are `condition:false` with `example_count:0`, and every counterexample carries `details {"epoch":1,"near":0}`. The run stayed at epoch 1, so no governance action ever aged into its near-expiry window. A workload/duration limitation, not a node crash and not a platform error. Same pattern as W31.
- **Evidence:**
  ```
  antithesis_assert assert_type=sometimes condition=false id="action_near_expiry" details={"epoch":1,"near":0}
  # first moment: input_hash=5250304115301744725 vtime=3023.4615123807453 container gov-cli.example
  ```
- **Pointer for saratomaz:** Run longer / advance enough epochs (or adjust the workload) so a submitted governance action ages into its expiry window and the Sometimes can be satisfied. If it still never fires with adequate epoch progression, investigate the expiry-tracking logic. Same workload-tuning item as W31.
- **Run ID:** `b6c5aca33c927ea4f64a2644a2c0a20c-56-17` (only; not present in `304b090fcd8c467db96694ed4ee9e8e6-56-17`)

**Roll-up:** 0 clean · `cluster fork depth < k` (both runs, potential/fault-induced) · `action_near_expiry` coverage gap (1 run). No confirmed node bug, no Antithesis-platform failure.

</details>

---

## Antithesis issues (consolidated)

| Project · owner | Status |
|---|---|
| `cardano-foundation/cardano-node-antithesis` (`cardano_node_master`) · cfhal | ✅ No issues (all meta-properties passed; W31 `No Antithesis errors` failure did not recur) |
| `input-output-hk/cardano-node-tests-antithesis` (`cardano_node_governance`) · saratomaz | ✅ No issues (all meta-properties passed) |

---

## Footer

- **Not analyzed (in-progress):** none — no `in_progress` runs fell in the window.
- **Incomplete runs:** none this window — all 22 runs completed and were triaged from failing properties + moment logs.
- **Exclusion note:** runs created before `2026-08-03T00:00:00Z` or on/after `2026-08-10T00:00:00Z` are outside this window and were excluded. `snouty runs list -n 2000` returned all runs; 22 fell in-window across 2 projects.
- **Next-step offers:** `antithesis-query-logs` to confirm fault-independence of the master exit-1 crash and to test whether a partition/pause window always precedes the governance `cluster fork depth < k` first-crossing; `antithesis-debug` (MVD) on the master `relay3` moment (`039da8566d397dc4e9d635628888a273-56-17` @ `input_hash=6830803323293833592 vtime=5391.706464075483`) to inspect the on-disk state at the failed restart, and on the governance RUN2 moment (`b6c5aca33c927ea4f64a2644a2c0a20c-56-17` @ `input_hash=-6654944777093088368 vtime=6422.055356974946`) to settle lag-vs-fork on the p1/p2/p3 tips.
