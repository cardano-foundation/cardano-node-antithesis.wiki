# Antithesis platform report — 2026-W41

**Analyzed window:** 2026-10-05 → 2026-10-11 (UTC) · 58 runs · 6 projects · tenant `amaru-cardano`

Back to [Antithesis-Reports](Antithesis-Reports)

## Projects at a glance

| Project | Owner | Runs | Clean | Incomplete | State |
|---|---|---|---|---|---|
| `cardano-foundation/cardano-node-antithesis` · `testnets/cardano_node_master` | cfhal | 28 | 20 | 0 | 🟠 Potential bugs · 🟦 Antithesis errors |
| `cardano-foundation/cardano-node-antithesis` · `testnets/cardano_node_head` | cfhal | 7 | 6 | 0 | 🟦 Antithesis failure |
| `input-output-hk/cardano-node-tests-antithesis` · `testnets/cardano_node_governance` | saratomaz | 5 | 2 | 2 | 🟦 Antithesis failure · 🟠 Potential bug |
| `blinklabs-io/dingo` · `internal/test/antithesis/testnets/dingo-praos` | wolf31o2 | 1 | 0 | 1 | 🔴 Fully blocked |
| `blinklabs-io/cardano-compose-stacks` · `antithesis/dingo-praos/testnets/dingo-praos` | wolf31o2 | 15 | 0 | 6 | 🟠 Setup issues |
| `input-output-hk/ouroboros-leios` · `antithesis/testnets/leios-devnet` | wolf31o2 | 2 | 2 | 0 | 🟢 Healthy |

🟥 Real / 🟨 Potential Bug / 🟦 Antithesis

## Per-project detail

<details>
<summary><b>cfhal</b> - project: <b>cardano_node_master</b> - repo: <b>cardano-foundation/cardano-node-antithesis</b> — 20/28 clean; potential bugs + Antithesis errors</summary>

8 completed runs with failing properties; no incomplete runs.

**🟨 Potential — `systemd-journald` "No unexpected crashes" failed in 4 runs.** journald aborted with signal 6 (pid 389) while the cluster was under network faults; node logs around it show only fault-induced `No route to host` peer connection errors. It is not clear whether this is the SUT or the base image.
```
{ "executable": "systemd-journald", "signal": 6, "pid": 389 }
```
Pointer for cfhal: check whether journald is in a container you ship; if so, look at its core/abort reason. It would be cleared if the abort only occurs inside fault windows and the cluster keeps progressing. `d5ed1b64b2917402c59866f33d580c10-62-14`, `6a05d0eed362ca825c9eb394713baf5c-62-14`, `712dd34485de53e75f478589ee48547a-62-14`, `c62b2c8b95965363e189d3758eab0bf2-62-14`

**🟨 Potential — node container exited with code 1 ("No unexpected container exits") in 3 runs.** `relay2` died (exit 1) at vtime 2190.158 right after the fault injector issued a `stop` on `relay2` (the log shows `ExitSuccess` just before); in `5b6ba258a097093dd35a2446cf43d506-62-14` `p3` died (exit 1) at vtime 2802.407 as `p2` was being (re)started.
```
fault: {"affected_nodes":["relay2"],"name":"stop","type":"node"}   (vtime 2189.904)
relay2 container_exit_code=1 event=died                            (vtime 2190.158)
```
Pointer for cfhal: confirm whether exit 1 on a stop/kill fault is the expected shutdown path of the node image in use (`ghcr.io/intersectmbo/cardano-node@sha256:45857be8d86b314a05cd46d310b74b24e5f5870469f90c6464994a7f78142271`); if a graceful stop should exit 0, this is a real shutdown bug. `21237c32f693891c268ca7e332543ac9-62-14`, `6a05d0eed362ca825c9eb394713baf5c-62-14`, `5b6ba258a097093dd35a2446cf43d506-62-14`

**🟨 Potential — `cluster fork depth < k` failed (5 counterexamples) and the asteria drivers failed in one long run.** At vtime 11907 the sidecar's `always` assertion went false; shortly after, `asteria-game/*` commands returned non-zero (41 / 76 / 26 failing counterexamples) with `Broken pipe` and `Exception while running command: timed out`, right after a network `restore` fault.
```
Exception while running command: timed out
Error: Os { code: 32, kind: BrokenPipe, message: "Broken pipe" }
```
Pointer for cfhal: confirm whether fork depth actually crossed `k` (tracer-sidecar details) or is a sidecar bookkeeping artefact after the partition heals; the asteria failures may be a consequence of the same partition. Would be cleared if depth returns below `k` and the drivers pass after recovery. `a629760262fd57d06109982a215c135e-62-14`

**🟦 Antithesis — No Antithesis errors failed in 3 runs.** `21237c32f693891c268ca7e332543ac9-62-14`, `712d96417a208877468c494e2ca48641-62-14`, `c62b2c8b95965363e189d3758eab0bf2-62-14`

<details><summary>Suggested fix</summary>

- **fork depth < k** — assertion lives in `components/tracer-sidecar/src/Cardano/Antithesis/Sidecar.hs` (`alwaysOrUnreachable`, fork-depth tracking via `ForkTree.hs`). Include the observed depth, `k`, and the offending tip hashes in the assertion `details` so a failure can be classified without opening the moment log.
- **relay exit 1** — no source in this repo controls the node's exit code; if the node image should exit 0 on SIGTERM, raise it with the image owner. Otherwise exclude stop/kill-induced exits from the "unexpected container exits" check.
</details>

</details>

<details>
<summary><b>cfhal</b> - project: <b>cardano_node_head</b> - repo: <b>cardano-foundation/cardano-node-antithesis</b> — 6/7 clean; Antithesis failure</summary>

**🟨 Potential — `systemd-journald` "No unexpected crashes" failed (9 counterexamples).** Same signal-6 journald abort (pid 408) as in `cardano_node_master`. Pointer for cfhal: see the master entry above.
```
{ "executable": "systemd-journald", "signal": 6, "pid": 408 }
```
`fe222c247145a3186799298d5bd9a08b-62-14`

**🟦 Antithesis — No Antithesis errors failed in 1 run.** `fe222c247145a3186799298d5bd9a08b-62-14`

</details>

<details>
<summary><b>saratomaz</b> - project: <b>cardano_node_governance</b> - repo: <b>input-output-hk/cardano-node-tests-antithesis</b> — 2/5 clean; Antithesis failure + 1 fixed finding</summary>

**🟥 Real — governance drivers aborted on a read-only `/gov-data` (`*_aborted` Always properties, thousands of counterexamples).** A second container (`tx-firehose.example`) ran the governance drivers against a `:ro` volume.
```
tx-firehose.example | create_pparam_update aborted: [Errno 30] Read-only file system: '/gov-data/state/pending_treasury_withdrawals'
```
Pointer for saratomaz: this run (2026-10-05) predates commits `f3513b0` / `cb0e87f` (2026-10-06) that give tx-firehose its own image; re-check on a run after those. `7b0b2679d8aeb47baaf1cfa623977b6d-62-14`

**🟨 Potential — `cluster fork depth < k` failed (9 counterexamples, first at vtime 2183.22).** The moment log shows normal tracer-sidecar chain-extension lines and passing governance driver asserts around it. Pointer for saratomaz: confirm in the tracer-sidecar details whether depth reached `k`; it would be cleared if it only occurs inside a partition and recovers. `7b0b2679d8aeb47baaf1cfa623977b6d-62-14`

**🟦 Antithesis — session-phase failure in 2 runs (incomplete, no failure reason).** `a003e09dcd8aa6b7fb9e294f4b5ab77f-62-14`, `aab78254f52ed4f17f1e08b571223ec5-62-14`

<details><summary>Suggested fix</summary>

- **Read-only /gov-data** — already addressed in `components/tx-firehose/Dockerfile` (own image, no `/opt/antithesis/test/v1`) and `testnets/cardano_node_governance/docker-compose.yaml` (`tx-firehose` pinned to its own digest). No further change needed beyond confirming on a newer run.
</details>

</details>

<details>
<summary><b>wolf31o2</b> - project: <b>dingo-praos</b> - repo: <b>blinklabs-io/dingo</b> — 0/1 clean; fully blocked</summary>

**🟥 Real — Container setup failure: `docker-compose up` failed because the `p1` container exited 1.** All other `p*` containers then failed on `dependency failed to start`.
```
dependency failed to start: container antithesis-p1-1 exited (1)
Error: executing /nix/store/…/docker-compose-5.1.4/bin/docker-compose -f /opt/config/docker-compose.yaml up -d: exit status 1
```
Pointer for wolf31o2: check the `p1` container's startup (config / genesis / image) in the compose file for this directory. The root cause line from `p1` itself is not in the moment log (vtime 13.513). `ae49b9afd458e38789bd6da001d17077-62-14`

No source for this directory is present in the local `dingo` checkout, so no suggested fix.

</details>

<details>
<summary><b>wolf31o2</b> - project: <b>dingo-praos</b> - repo: <b>blinklabs-io/cardano-compose-stacks</b> — 0/15 clean; setup issues + output volume</summary>

6 of 15 runs fail at container setup; the other 9 complete but all fail the same property.

**🟥 Real — Container setup failure in 6 runs.** In the run inspected in detail, `p2`–`p5` (`ghcr.io/blinklabs-io/cardano-node:11.1.3`) exited 1 about 12 s in, immediately after `dingo-configurator` finished with exit 0. In another, `antithesis-txpump-1` could not resolve its primary node and looped on the error until setup timed out:
```
{"level":"ERROR","msg":"failed to connect to primary node, trying fallback","primary":"p1.example:3002","err":"dial tcp p1.example:3002: lookup p1.example on 10.89.0.1:53: no such host"}
```
The remaining four runs share the same `Container setup failure` reason and the same 10.5 s failure moment; their logs were not individually inspected. Pointer for wolf31o2: the nodes die right after configuration is generated — check the generated configs and the `p1` hostname used by txpump (`p1.example` vs the compose service name `antithesis-p1-1`). `364d37284083b9279e5a1ff62d122f05-62-14`, `e568d85e8b2bc3382841967b226ec25f-62-14`, `3ed31288879f7d9efce8f8ed3b92d30f-62-14`, `a4cda3c3a433e323a0bf36358b6fd839-62-14`, `b2d06e2811e77e13ff4053547dd4258f-62-14`, `4ac9c09b235cf6889a8ed1838dab27ed-62-14`

**🟨 Potential — "Customer output volume" failed in all 9 completed runs.** ~12.3–14.5 GB of output over ~48 h (≈253–300 MB/h) per run. The property has no moment log; evidence is its `details` only. Pointer for wolf31o2: find the noisiest container (likely the txpump retry loop above or per-block INFO logging) and lower its level; cleared when output falls below the property's threshold. `eca9020066758e248caf6d16c7672ced-62-14`, `b338765a4f7cd2e3c1eb437ad62fc79b-62-14`, `b149b5f34a997074c9d877aea615f804-62-14`, `641fec990dee74e095caaf349deacbee-62-14`, `addc250d0b7e7080dff1efb8b1d49a24-62-14`, `1622a66c059e368243a82ce98f92c3db-62-14`, `e833773d561c9c0cf3fbe5f24b53f964-62-14`, `484e41e5b474a37d1f046e06275da484-62-14`, `e36414d47f1b9a668a54d9eb7b123e01-62-14`

No local checkout of `cardano-compose-stacks`, so no suggested fix.

</details>

<details>
<summary><b>wolf31o2</b> - project: <b>leios-devnet</b> - repo: <b>input-output-hk/ouroboros-leios</b> — 2/2 clean; healthy</summary>

All completed runs clean.

</details>

## Antithesis issues (consolidated)

| Project · requester | Issue |
|---|---|
| `cardano-foundation/cardano-node-antithesis` · cfhal | ⚠️ No Antithesis errors ×4 · `21237c32f693891c268ca7e332543ac9-62-14`, `712d96417a208877468c494e2ca48641-62-14`, `c62b2c8b95965363e189d3758eab0bf2-62-14`, `fe222c247145a3186799298d5bd9a08b-62-14` |
| `input-output-hk/cardano-node-tests-antithesis` · saratomaz | ⚠️ Session-phase failure ×2 · `a003e09dcd8aa6b7fb9e294f4b5ab77f-62-14`, `aab78254f52ed4f17f1e08b571223ec5-62-14` |
