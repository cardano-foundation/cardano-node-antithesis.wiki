# M2 — Amaru tested routinely under fault injection

State — Updated: 2026-08-23

Legend: ✅ done · 🟡 active/next · ⏳ queued · ⛔ blocked · ❓ unknown

> 🟡 **The `amaru` session resumed at 2026-08-23T09:28:48Z.** The release
> applies only to its six preserved seats; every other machine session remains
> parked. The exact cold snapshot was verified before wake. The #95 campaign is
> safely mirrored at `890cf44`; PR #96 has now fast-forwarded from prior head
> `fd6b100` to exact audited head `4e9382e`. Its first hosted run was voided by
> a machine capacity stop; all runners are stopped pending the new start bar.

```mermaid
flowchart LR
    pause["✅ OMNIA pause held<br/>cold snapshot aeedd035"] --> release["✅ amaru-only release<br/>2026-08-23 09:28Z"]
    cna["✅ cna fire-gate half<br/>PR #230 → 64024b9"] --> merge95
    release --> ci1["✅ S-095-CI-01<br/>line proof rejected"]
    ci1 --> ci2["✅ S-095-CI-02 source repair<br/>check proved unreachable"]
    ci2 --> ci3["✅ S-095-CI-03 one-shot<br/>gate + fresh audit pass"]
    ci3 --> runners["✅ PR #96 → 4e9382e<br/>normal fast-forward"]
    runners --> void["✅ run 32633115568 void<br/>machine capacity stop"]
    void --> hosted["⛔ all runners stopped<br/>start bar 96.64 GB"]
    hosted --> fixture["⏳ fresh Build + Live green<br/>unchanged PR #93 fixture"]
    fixture --> merge95["⏳ guard-merge PR #96"]
    merge95 --> fire["⏳ one lawful production fire"]
    fire --> streak["⏳ seven unattended successful days<br/>0/7"]
    streak --> audit["⏳ published-artifact outcome audit"]
    t75["⏳ PR #76 remainder<br/>parked at b7d835a"] --> hardening["⏳ #212 → #208 → #207 → #206"] --> streak
    merge95 --> t75
    unknown["❓ production layers beyond bootstrap<br/>not yet probed"] -.-> fire
```

The cna half is complete: PR #230 accepted head `a76330b` passed all nine
guards and merged as `64024b9`. The 2026-08-22 scheduled controller run
[32551716188](https://github.com/cardano-foundation/cardano-node-antithesis/actions/runs/32551716188)
ran on older cna main and failed honestly before launch at
`bootstrap-checks: exact-head-checks-failed`. It published no image, launched
no Antithesis run, and spent no allowance.

The remaining fire-gate leg is
[amaru-bootstrap PR #96](https://github.com/lambdasistemi/amaru-bootstrap/pull/96):

- PR branch head is exact audited candidate `4e9382e`, fast-forwarded without
  force from prior `fd6b100`; it is not merge-ready while hosted proof runs.
- Degraded root RAID made local-only state unsafe, so the three recut commits
  were preserved on separate safety branch
  `ci/95-carried-era-history-patch-recut-ci-02`, exact `890cf44`. That ref is
  evidence, not acceptance, and did not advance the PR.
- The first campaign's line-based proof could not kill two semantic mutant
  classes and is retired. The second campaign closed its source-level gaps,
  but final audit `d6568ac9` proved the semantic check never ran because
  `.github/workflows/ci.yml` omitted `amaru-local-first-semantic` from its
  executed list.
- A-EPIC-004's final observability-only correction changed the one workflow
  registration line. Candidate `4e9382e` passed its immutable gate and fresh
  audit with zero findings/residuals (report `d82e0c21`). Fresh owner `%7232`
  and auditor `%7234` replaced terminal predecessors only after their evidence
  was preserved.
- Machine answer `A-amaru-s095-ci03-one-runner-20260823.md` authorized one
  serial runner, but hosted run
  [32633115568](https://github.com/lambdasistemi/amaru-bootstrap/actions/runs/32633115568)
  consumed enough transient store that the machine stopped it. Follow-up
  answer `A-amaru-runner-stopped-and-recovery-boundary-20260823.md` classifies
  the run as VOID, not product failure: the Build step was cancelled and Live
  Producer skipped. Candidate `4e9382e` remains valid.
- The measured Build Gate transient is about 30 GiB. All ten runners are now
  stopped. A fresh run may start only with at least `96636764160 B` available
  and zero other live Nix builds. The machine owner remeasures and restarts
  unprompted; this subtree does not poll or re-request.
- Closed
  [PR #93](https://github.com/lambdasistemi/amaru-bootstrap/pull/93) head
  `b52ca563` remains the byte-unchanged live fixture and must finish fully
  green, including Live Producer, before PR #96 may merge.

All ten runners are stopped. The previous 60 GB cutoff was withdrawn because it
could only fire after a ~30 GiB Build Gate had already crossed the floor. The
new machine-owned boundary is the exact 96.64 GB start bar plus zero concurrent
Nix builds. No second runner, other repo, merge, fixture run, or fire is
authorized.

PR #76 remains at `b7d835a`: its accepted slice is pushed and current hosted
contexts are green, but its App probe, publication leg, and finalization are
unfinished. The t75 lane stays parked behind #95 and is not merge-ready.

Milestone completion is unchanged: the first real full-path launch starts day
1, then seven consecutive unattended successful daily observations and the
published-artifact audit are required. Current streak: **0/7**.
