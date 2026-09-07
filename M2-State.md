# M2 — Amaru tested routinely under fault injection

Last reconciled: **2026-09-07T11:53:53Z**. Team: **RUNNING**. [Milestone](https://github.com/cardano-foundation/cardano-node-antithesis/milestone/2).

M2 ownership is restored and the Daily Amaru lane is active, but the product outcome remains 0/7 unattended successful days. PR #239 is merged on cna main 6711c4ab8fe02f6418897b73bf42ca41e6efa697; the first scheduled run carrying it is due on 2026-09-08. The latest cardano-node testnet run completed 180 minutes with 68/69 properties passing; its only failure is the known stale-image property, whose issue-236 implementation/disposition remains an operator decision.

> Stories describe outcomes; tickets are delivery containers. The mapping is many-to-many. Unticketed work, decisions and standing obligations are named explicitly. A landed enabler does not mean the product outcome is delivered.

## Delivery map

**Dependency-stage Gantt — not a calendar forecast.** Each equal-width bar occupies one dependency stage; positions are calculated from the prerequisites below. Synthetic dates are rendering coordinates only. Widths are not effort, duration or completion percentages. Standing obligations are checkpoints. Same-stage rows may be independent, but this chart grants no dispatch authority.

Labels report delivery state; only in-progress rows use active colouring.

```mermaid
%%{init: {"gantt": {"leftPadding": 380, "sectionFontSize": 12, "fontSize": 12}}}%%
gantt
    title M2 — Amaru tested routinely under fault injection - dependency stages
    dateFormat YYYY-MM-DD
    axisFormat Stage %j
    tickInterval 1day
    todayMarker off
    section Unattended daily path
    M2-S01 Detect and process an upstream Amaru change each UTC day [in-progress] :active, M2-S01, 2025-01-01, 1d
    M2-S02 Publish a validated Amaru image handoff [in-progress] :active, M2-S02, 2025-01-02, 1d
    M2-S03 Alarm when the harness no longer matches Amaru [planned] :M2-S03, 2025-01-03, 1d
    M2-S04 Repin the validated image and launch one hour of fault injection [planned] :M2-S04, 2025-01-04, 1d
    section Signal and verdict integrity
    M2-S05 Report every controller and Antithesis terminal honestly [in-progress] :active, M2-S05, 2025-01-02, 1d
    M2-S06 Keep a successful no-op distinguishable from a failed attempt [in-progress] :active, M2-S06, 2025-01-02, 1d
    M2-S07 Make fork-depth failures mean producer divergence [planned] :M2-S07, 2025-01-01, 1d
    M2-S08 Keep the cardano-node testnet software image recent [decision] :crit, M2-S08, 2025-01-01, 1d
    section Outcome and operational assurance
    M2-S09 Sustain seven unattended successful daily observations [blocked] :crit, M2-S09, 2025-01-05, 1d
    M2-S10 Observe the next scheduled Daily Amaru run without fishing for green [standing] :milestone, M2-S10, 2025-01-02, 0d
    M2-S11 Prepare operator-ready evidence and preserve declared reds [standing] :milestone, M2-S11, 2025-01-01, 0d
```

State key: **landed/delivered** = evidence linked; **review/ready** = not landed; **blocked/decision** = unresolved prerequisite; **planned** = not commissioned; **standing** = continuing obligation.

## Unattended daily path

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [M2-S01 Detect and process an upstream Amaru change each UTC day](#m2-s01) | enabler | Ticketed — [cna#205](https://github.com/cardano-foundation/cardano-node-antithesis/issues/205), [cna#210](https://github.com/cardano-foundation/cardano-node-antithesis/issues/210) | in-progress | cna#205 epic owner |
| [M2-S02 Publish a validated Amaru image handoff](#m2-s02) | product | Ticketed — [amaru-bootstrap#75](https://github.com/lambdasistemi/amaru-bootstrap/issues/75), [amaru-bootstrap PR #76](https://github.com/lambdasistemi/amaru-bootstrap/pull/76), [amaru-bootstrap#79](https://github.com/lambdasistemi/amaru-bootstrap/issues/79) | in-progress | cna#205 epic owner through a fresh amaru-bootstrap ticket owner |
| [M2-S03 Alarm when the harness no longer matches Amaru](#m2-s03) | enabler | Ticketed — [cna#208](https://github.com/cardano-foundation/cardano-node-antithesis/issues/208), [amaru-bootstrap#110](https://github.com/lambdasistemi/amaru-bootstrap/issues/110) | planned | cna#205 epic owner |
| [M2-S04 Repin the validated image and launch one hour of fault injection](#m2-s04) | product | Ticketed — [cna#207](https://github.com/cardano-foundation/cardano-node-antithesis/issues/207) | planned | cna#205 epic owner |

### M2-S01

**As the test operator, I want the controller to notice a changed Amaru main and start the governed candidate path without human intervention, so that upstream changes are exercised promptly instead of waiting for manual coordination.**

**Tracking:** Ticketed. The walking skeleton and daily trigger are landed, while the full governed path is still being hardened under the epic. [cna#205](https://github.com/cardano-foundation/cardano-node-antithesis/issues/205), [cna#210](https://github.com/cardano-foundation/cardano-node-antithesis/issues/210).

**Now — in-progress:** The controller runs on schedule and produced the validated Amaru candidate behind bootstrap PR #113. The last five scheduled controller runs are red; PR #239 removed the observation-window false negative and moved cna main to 6711c4ab8fe02f6418897b73bf42ca41e6efa697.

**Acceptance:** On an Amaru-main change, one scheduled daily run enters the candidate path unattended; unchanged days are observably safe no-ops and failed attempts remain loud red.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Read the 2026-09-08 scheduled run when it completes; do not force or rerun it.

**Evidence:** [PR #239](https://github.com/cardano-foundation/cardano-node-antithesis/pull/239), [Latest scheduled controller run 34083416756](https://github.com/cardano-foundation/cardano-node-antithesis/actions/runs/34083416756)

### M2-S02

**As the downstream harness, I want a validated image tag, digest and provenance handoff from each accepted Amaru bump, so that the fault-injection configuration consumes the exact artifact that passed bootstrap validation.**

**Tracking:** Ticketed. PR #76 contains partial accepted work, but the App probe, publication leg and finalization remain; #79 owns the first real handoff exercise. [amaru-bootstrap#75](https://github.com/lambdasistemi/amaru-bootstrap/issues/75), [amaru-bootstrap PR #76](https://github.com/lambdasistemi/amaru-bootstrap/pull/76), [amaru-bootstrap#79](https://github.com/lambdasistemi/amaru-bootstrap/issues/79).

**Now — in-progress:** Bootstrap PR #113 head 0fa91d18e98e6593079012135df8b72e61a337eb is open with Build Gate, Live Bootstrap Producer and deploy all green. The reusable image-handoff product contract itself is still unpublished because PR #76 remains draft.

**Acceptance:** A consumer-visible handoff binds tag, digest, source provenance and successful bootstrap checks, and its real publication boundary is exercised.

**Dependencies:** [M2-S01: Detect and process an upstream Amaru change each UTC day](#m2-s01)

**Next:** After the active observation slice settles, resume #75 from durable state and complete the publication/App-probe contract before #79.

**Evidence:** [Bootstrap PR #113](https://github.com/lambdasistemi/amaru-bootstrap/pull/113)

### M2-S03

**As the test operator, I want interface drift between current Amaru and its mocks, compose wiring and sidecars to stop the daily path loudly, so that a vacuous green cannot be mistaken for coverage of current upstream behavior.**

**Tracking:** Ticketed. #208 owns the cross-repository interface guard; #110 is the open mutation-harness adequacy gap disclosed by the daily lane. [cna#208](https://github.com/cardano-foundation/cardano-node-antithesis/issues/208), [amaru-bootstrap#110](https://github.com/lambdasistemi/amaru-bootstrap/issues/110).

**Now — planned:** Several seam checks are landed, but the complete current-main coverage alarm remains unenforced and #208 has not started.

**Acceptance:** A discoverable interface census is non-empty, crosses the real boundary, and seeded drift plus mutation controls make the guard fail for the intended reason.

**Dependencies:** [M2-S02: Publish a validated Amaru image handoff](#m2-s02)

**Next:** Commission #208 after the image-handoff contract is available; keep #110 visible as a required proof-instrument repair.

**Evidence:** No completion evidence claimed.

### M2-S04

**As the test operator, I want the daily controller to repin the validated image digest and launch Antithesis automatically, so that the new Amaru artifact is tested under faults rather than merely built.**

**Tracking:** Ticketed. The launch step depends on both the published handoff and an interface-drift guard. [cna#207](https://github.com/cardano-foundation/cardano-node-antithesis/issues/207).

**Now — planned:** No M2 Amaru Antithesis launch has occurred yet, so the milestone streak remains 0/7.

**Acceptance:** The exact validated digest is pinned in the harness and a one-hour fault-enabled Antithesis run is launched unattended with its run identity retained.

**Dependencies:** [M2-S02: Publish a validated Amaru image handoff](#m2-s02); [M2-S03: Alarm when the harness no longer matches Amaru](#m2-s03)

**Next:** Begin only after M2-S02 and M2-S03 provide their enforced producer and coverage contracts.

**Evidence:** No completion evidence claimed.

## Signal and verdict integrity

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [M2-S05 Report every controller and Antithesis terminal honestly](#m2-s05) | product | Ticketed — [cna#206](https://github.com/cardano-foundation/cardano-node-antithesis/issues/206), [cna#232](https://github.com/cardano-foundation/cardano-node-antithesis/issues/232), [cna PR #233](https://github.com/cardano-foundation/cardano-node-antithesis/pull/233), [cna PR #239](https://github.com/cardano-foundation/cardano-node-antithesis/pull/239) | in-progress | cna#205 epic owner |
| [M2-S06 Keep a successful no-op distinguishable from a failed attempt](#m2-s06) | enabler | Unticketed work | in-progress | cna#205 epic owner |
| [M2-S07 Make fork-depth failures mean producer divergence](#m2-s07) | product | Ticketed — [cna#140](https://github.com/cardano-foundation/cardano-node-antithesis/issues/140) | planned | M2 owner; standalone lane not commissioned |
| [M2-S08 Keep the cardano-node testnet software image recent](#m2-s08) | enabler | Decision — [cna#236](https://github.com/cardano-foundation/cardano-node-antithesis/issues/236), [cna PR #238](https://github.com/cardano-foundation/cardano-node-antithesis/pull/238) | decision | Operator decision; M2 records the evidence |

### M2-S05

**As the operator reading the daily signal, I want missing, pending, failed and partial runs to have distinct loud verdicts and durable per-property receipts, so that a red night says what failed and a dead schedule cannot look healthy.**

**Tracking:** Ticketed. #234/#235/#239 improved observation and classification; the external absence watchdog, per-property publication and general run-level loudness remain open. [cna#206](https://github.com/cardano-foundation/cardano-node-antithesis/issues/206), [cna#232](https://github.com/cardano-foundation/cardano-node-antithesis/issues/232), [cna PR #233](https://github.com/cardano-foundation/cardano-node-antithesis/pull/233), [cna PR #239](https://github.com/cardano-foundation/cardano-node-antithesis/pull/239).

**Now — in-progress:** PR #239 is merged, but the latest scheduled run predates it and failed. PR #233 is still draft, so a dead daily schedule is not yet independently alarmed, and the structural slice-fence defect still makes unrelated PR #238 red.

**Acceptance:** Every terminal path emits a caller-visible cause, a missing schedule is detected externally, per-property results are published, and each detector has a negative control that proves it can fail.

**Dependencies:** [M2-S01: Detect and process an upstream Amaru change each UTC day](#m2-s01)

**Next:** Use the 2026-09-08 scheduled run as the next observation, then sequence the watchdog and per-property work without forcing a run.

**Evidence:** [PR #239 merged](https://github.com/cardano-foundation/cardano-node-antithesis/pull/239), [PR #238 structural dry-run failure](https://github.com/cardano-foundation/cardano-node-antithesis/actions/runs/33765114074)

### M2-S06

**As the daily controller operator, I want every successful outcome to leave the next night distinguishable from failure while genuine failed attempts stay red, so that normal awaiting or unchanged states do not create false incidents.**

**Tracking:** Unticketed work. A governed cna#205 slice is active without a GitHub issue by design; its output is a draft PR and no upstream comment or issue is authorised.

**Now — in-progress:** The active t-unchanged-head slice starts from 6711c4ab8fe02f6418897b73bf42ca41e6efa697. It must preserve asymmetry for failed attempts and quantify over all discovered exit-zero outcomes rather than special-case AWAITING.

**Acceptance:** A can-fail executable control discovers every exit-zero outcome, proves each records enough state for the next run, and separately proves a failed attempt remains red.

**Dependencies:** [M2-S01: Detect and process an upstream Amaru change each UTC day](#m2-s01)

**Next:** Let the epic owner supervise the active slice; the M2 desk must not contact its ticket owner or commit owner directly.

**Evidence:** No completion evidence claimed.

### M2-S07

**As a protocol engineer reading fault-injection findings, I want the cluster fork-depth property to exclude stale relay lag and normalize host identities, so that a critical fork finding proves producer divergence instead of an unrelated relay-liveness condition.**

**Tracking:** Ticketed. This open issue is explicitly assigned to milestone 2 and was absent from the old M2 control ledger. [cna#140](https://github.com/cardano-foundation/cardano-node-antithesis/issues/140).

**Now — planned:** The current property can include a stale relay in the common-ancestor calculation and overstate the evidence. No active owner or accepted repair is recorded.

**Acceptance:** Tests keep stale relay lag out of producer fork depth, normalize equivalent host labels, retain a separate relay signal, fail for a real producer divergence at depth k or greater, and bind k to generated genesis.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Place #140 explicitly in the post-daily-hardening queue or seek an operator priority change; do not let it disappear from M2 again.

**Evidence:** [Issue #140 evidence](https://github.com/cardano-foundation/cardano-node-antithesis/issues/140)

### M2-S08

**As the operator interpreting scheduled Antithesis runs, I want the testnet configuration to exercise a recent intended cardano-node image, so that the freshness property reflects maintained test inputs instead of failing every otherwise healthy run.**

**Tracking:** Decision. The operator owns whether to dispose, re-cut or resume this lane; PR #238 is specs-only and red, so it must not be merged as an implementation. [cna#236](https://github.com/cardano-foundation/cardano-node-antithesis/issues/236), [cna PR #238](https://github.com/cardano-foundation/cardano-node-antithesis/pull/238).

**Now — decision:** Scheduled run 34095717978 completed 180 minutes with 68/69 properties passing. Its only failure was Recent software version provided with 12 concrete stale-image counterexamples. PR #238 head b931bd429af37716419f76f8fadcfed9759f3824 is open draft, contains planning work rather than the intended rotation, and its Daily Amaru dry run is red on a structural foreign-slice fence.

**Acceptance:** A freshly governed candidate updates the intended image identity, the real scheduled testnet run passes the freshness property, and functional properties remain assessed rather than suppressed.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Operator chooses PR #238 disposition and whether issue #236 receives a fresh standalone ticket owner; no M2 merge or restart is authorised meanwhile.

**Evidence:** [Scheduled run 34095717978](https://github.com/cardano-foundation/cardano-node-antithesis/actions/runs/34095717978), [PR #238](https://github.com/cardano-foundation/cardano-node-antithesis/pull/238)

## Outcome and operational assurance

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [M2-S09 Sustain seven unattended successful daily observations](#m2-s09) | outcome | Ticketed — [cna#205](https://github.com/cardano-foundation/cardano-node-antithesis/issues/205) | blocked | M2 owner |
| [M2-S10 Observe the next scheduled Daily Amaru run without fishing for green](#m2-s10) | operation | Standing obligation | standing | cna#205 epic owner |
| [M2-S11 Prepare operator-ready evidence and preserve declared reds](#m2-s11) | operation | Standing obligation | standing | M2 owner and cna#205 epic owner at their respective altitudes |

### M2-S09

**As the milestone stakeholder, I want the full changed-Amaru-to-fault-injection path to succeed for seven consecutive UTC days, so that routine operation is demonstrated as an outcome rather than inferred from merged enablers.**

**Tracking:** Ticketed. The frozen milestone outcome remains 0/7; no lower-level green may substitute for the streak and published-artifact audit. [cna#205](https://github.com/cardano-foundation/cardano-node-antithesis/issues/205).

**Now — blocked:** No M2 Amaru Antithesis launch has occurred. The streak cannot start until the image handoff, interface guard, launch, verdict and open signal-integrity contracts are operating together.

**Acceptance:** Seven consecutive unattended successful daily observations, followed by an independent outcome audit against the published artifact and the complete contract registry.

**Dependencies:** [M2-S04: Repin the validated image and launch one hour of fault injection](#m2-s04); [M2-S05: Report every controller and Antithesis terminal honestly](#m2-s05); [M2-S06: Keep a successful no-op distinguishable from a failed attempt](#m2-s06); [M2-S07: Make fork-depth failures mean producer divergence](#m2-s07); [M2-S08: Keep the cardano-node testnet software image recent](#m2-s08)

**Next:** Keep the outcome test frozen, start day 1 only on a real full-path scheduled success, and reforecast only after that evidence exists.

**Evidence:** No completion evidence claimed.

### M2-S10

**As the milestone operator, I want the first schedule carrying PR #239 to be read once it completes and journaled with exact identity, so that the next verdict is independent scheduled evidence rather than a manually induced proxy.**

**Tracking:** Standing obligation. The cna#205 epic owner owns the read duty for the 2026-09-08 cron; the redundant lane-operations role was retired.

**Now — standing:** The cron is 04:17Z and recent GitHub schedules have landed around 04:27–04:31Z. cna main moved from fe039ac5582081297b38709a6862083cc2fb6c00 to 6711c4ab8fe02f6418897b73bf42ca41e6efa697 after PR #239, so a fresh attempt is expected but not claimed.

**Acceptance:** Read the completed schedule event, record its run ID, exact head SHA, terminal and material contract evidence, and perform no rerun or manual dispatch.

**Dependencies:** [M2-S01: Detect and process an upstream Amaru change each UTC day](#m2-s01)

**Next:** Wait for the scheduled event; the epic owner journals the actual outcome and escalates contradictions to the M2 desk.

**Evidence:** [PR #239 merge](https://github.com/cardano-foundation/cardano-node-antithesis/pull/239)

### M2-S11

**As the human operator, I want each new red to arrive as a bounded evidence packet and remain declared until its fix is verified while external publication stays exclusively human, so that incidents remain actionable and visible without agents speaking to third parties in the operator's name.**

**Tracking:** Standing obligation. This is a standing milestone obligation from the ratified outcome and the 2026-08-06 publication ruling.

**Now — standing:** No upstream issue, PR comment or human-facing publication is authorised for agents. Evidence and open decisions stay in governed journals, handoffs, the home repository milestone branch and this public milestone view. The permanent declared-red registry mechanism is still unenforced and must remain visible as a scheduled gap.

**Acceptance:** Every new red is classified and packaged for the operator within 24 hours; no agent posts externally; unknowns remain explicit; and a declared red can be cleared only by a recorded decision bound to verified fix evidence.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Keep the boundary in every child brief, audit externally visible artifacts at each acceptance transition, and commission the declared-red registry after the daily path is operating.

**Evidence:** No completion evidence claimed.

## Maintenance

This page and its Gantt are generated from the adjacent story register. The milestone owner must reconcile it on material state changes and before handoff. Updating the timestamp alone is not reconciliation. A normal debrief reads this page; an authorised state sweep updates and publishes it. If publication is blocked, the desk must name the stale publication and pending changes.

Register schema: `milestone-stories/v1`. Parsed-register SHA-256: `269c40edcfb968a7be19594857e513ee846a5e5d0f98eeac82aad8736854fd02`.

<!-- Generated by debrief/scripts/render-milestone.mjs; edit the JSON register, then regenerate. -->
