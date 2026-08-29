# Logbook — August 2026

> **Week of Aug 3rd** — Two automation efforts open in parallel: hardening the still-fragile Daily Amaru scheduler, and laying the groundwork for a sibling epic that runs plain Cardano Node master HEAD under Antithesis daily. Monday opened the scheduled-preflight hardening ticket; by Friday its identity-and-dependency contract work was underway alongside a new epic and a draft PR that resolves and publishes an immutable Cardano Node master-HEAD candidate, targeting a six-hour daily acceptance run. Nothing merges yet this week — both threads stay open at week's end, feeding into next week's preflight landing.

## Friday 7th

### Prepare an immutable Cardano Node master HEAD Antithesis candidate (PV)

Issue: [#215][i215]

- Opened [Epic: run Cardano Node master HEAD in Antithesis daily for six hours #214][i214]
- Opened [prepare an immutable Cardano Node master HEAD Antithesis candidate #215][i215]
- Opened [ci: prepare an immutable Cardano Node master HEAD Antithesis candidate #217][217] — draft PR that reads one receipt naming a single Cardano Node master HEAD candidate whose upstream SHA, published image digest, live binary revision, and every rendered producer/relay image agree, with no Antithesis request made anywhere in this ticket

> **Week of Aug 10th** — The Daily Amaru scheduled-preflight hardening lands. Midweek work closed out the controller's terminal failure sinks so a broken runner or identity precondition exits red with a durable receipt instead of vanishing before the state machine runs, and Friday merged the full preflight contract: a dedicated least-scope GitHub App identity, explicit dependency provisioning ahead of claiming the UTC day, and a fail-closed named-credential boundary held until the operator-owned App is provisioned. The scheduler is now instrumented enough to diagnose its own startup failures instead of disappearing silently.

## Friday 14th

### Daily Amaru scheduled preflight contract (PV)

Issue: [#213][i213]

- Merged [ci: make Daily Amaru scheduled preflight explicit and fail loudly #218][218] — make the Daily Amaru scheduled controller enter an explicit dependency and short-lived identity contract, wiring a dedicated least-scope GitHub App interface and failing closed at the named credential boundary with a durable stage-specific receipt instead of disappearing before the state machine
- Closed [#213][i213]

> **Week of Aug 17th** — The Daily Amaru scheduler goes from merged-but-untested to fighting through its first real production fires, with nearly every day surfacing and closing a bug the previous day's live-fire attempt exposed. Tuesday restored GitHub's own evaluation of the workflow, making invalid Actions expression contexts a permanent merge-blocking failure. Wednesday fixed a scheduled run that failed for want of a propagated UTC day, added a manual `production=true` dispatch with a code-enforced daily launch cap, and opened the next defect the first live fire exposed — a transport channel polluted by `git commit`'s own stdout. Thursday closed that channel and made the bootstrap proposal safe to re-attempt; Friday found and fixed a second live-fire defect (peer-snapshot resolution not refreshed atomically) and opened a third, closed the following Saturday, teaching `require-bootstrap-checks` to distinguish pending, successful, failed, and never-reported outcomes with a bounded wait instead of guessing.

## Tuesday 18th

### Restore Daily Amaru workflow evaluation (PV)

Issue: [#219][i219]

- Merged [ci: restore Daily Amaru workflow evaluation and gate expression contexts #220][220] — move Daily Amaru's runner-temporary state and receipt bindings from scheduled-job env to the controller step after runner allocation, and add a pinned actionlint census making invalid GitHub Actions expression contexts a permanent merge-blocking failure
- Closed [#219][i219]

## Wednesday 19th

### Propagate the derived UTC day to Daily Amaru transports (PV)

Issue: [#221][i221]

- Merged [fix: propagate the derived UTC day to Daily Amaru transports #222][222] — fix scheduled run 32215848871's `DAILY_AMARU_DAY is required` failure by exporting the derived UTC day into every forked Daily Amaru transport child
- Closed [#221][i221]

### Manual production trigger with a daily launch cap (PV)

Issue: [#223][i223]

- Merged [ci: add manual production trigger with a code-enforced daily launch cap #224][224] — add a typed `workflow_dispatch` `production` boolean (default false, byte-unchanged dry-run job) so the production path is testable on demand, moving the spend cap into the controller's own claim/marker code
- Closed [#223][i223]

### Transport value channel and re-attempt-safe bootstrap proposal (PV)

Issue: [#225][i225]

- Opened [Fix transport stdout pollution and make bootstrap proposal re-attempt-safe #225][i225]

## Thursday 20th

### Transport value channel and re-attempt-safe bootstrap proposal (PV)

Issue: [#225][i225]

- Merged [fix: close the transport value channel and make the bootstrap proposal re-attempt-safe #226][226] — the first `production=true` fire died at `malformed-candidate-sha` because `git commit`'s own stdout summary polluted the transport value channel ahead of `propose-bootstrap`'s trailing `git rev-parse HEAD`; close that channel and make the bootstrap proposal safe to re-attempt
- Closed [#225][i225]

## Friday 21st

### Atomic peer-snapshot bump (PV)

Issue: [#227][i227]

- Merged [fix: atomically refresh peer snapshots in unattended Amaru bumps #228][228] — atomically refresh the bootstrap repository's Amaru/configurations lock pair and generated peer-snapshot resolution record, consuming the cloned repository's shipped resolver unmodified and failing closed before publication
- Closed [#227][i227]

### Bounded bootstrap-check observation (PV)

Issue: [#229][i229], [#231][i231]

- Opened [Bounded-wait check observation in require-bootstrap-checks #229][i229]
- Opened [Prove fault-labeling completeness at every check-observation boundary #231][i231]

## Saturday 22nd

### Bounded bootstrap-check observation (PV)

Issue: [#229][i229], [#231][i231]

- Merged [fix: wait for bootstrap checks to report #230][230] — make `require-bootstrap-checks` distinguish pending, uniquely successful, failed, never-reported, and transport-exhausted observations for the exact bootstrap candidate, giving pending/API-error states a finite wait derived from observed or declared check-duration evidence
- Closed [#229][i229]
- Closed [#231][i231]

> **Week of Aug 24th** — With the daily scheduler now landing real production runs, attention turns to detecting when it goes silent. Monday opened a ticket for an independently scheduled watchdog that alarms on a missing previous-UTC-day receipt, with canonical alarm reconciliation and both positive and negative controls, and opened the matching PR — still gathering hosted exact-head alarm evidence ahead of merge as the week closes.

## Monday 24th

### Daily receipt watchdog (PV)

Issue: [#232][i232]

- Opened [ci: alarm on a missing daily receipt from an independent watchdog #232][i232]
- Opened [ci: alarm on a missing daily receipt #233][233] — add an independently scheduled previous-UTC-day receipt watchdog with canonical alarm reconciliation and permanent negative/positive controls; hosted exact-head alarm evidence still pending before merge

[217]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/217
[218]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/218
[220]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/220
[222]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/222
[224]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/224
[226]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/226
[228]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/228
[230]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/230
[233]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/233
[i213]: https://github.com/cardano-foundation/cardano-node-antithesis/issues/213
[i214]: https://github.com/cardano-foundation/cardano-node-antithesis/issues/214
[i215]: https://github.com/cardano-foundation/cardano-node-antithesis/issues/215
[i219]: https://github.com/cardano-foundation/cardano-node-antithesis/issues/219
[i221]: https://github.com/cardano-foundation/cardano-node-antithesis/issues/221
[i223]: https://github.com/cardano-foundation/cardano-node-antithesis/issues/223
[i225]: https://github.com/cardano-foundation/cardano-node-antithesis/issues/225
[i227]: https://github.com/cardano-foundation/cardano-node-antithesis/issues/227
[i229]: https://github.com/cardano-foundation/cardano-node-antithesis/issues/229
[i231]: https://github.com/cardano-foundation/cardano-node-antithesis/issues/231
[i232]: https://github.com/cardano-foundation/cardano-node-antithesis/issues/232
