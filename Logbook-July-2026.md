# Logbook — July 2026

> **Week of Jul 20th** — The Amaru consumer becomes a scored Antithesis property, then the whole testnet pivots onto a node-bootstrap producer. Wednesday wired the tracer-sidecar to score amaru-consumer convergence against the producer as a first-class Antithesis property (implementing the #180 spec), retuned the Amaru testnet for observable convergence (k=20, 0.5s slots, 400-slot epochs), repinned the producer image to amaru-bootstrap HEAD, and raised Amaru logging to info so convergence events reach the Antithesis log ingestion. Friday opened the follow-up adopting the 037-vrf-investigation producer image and file-based era-history/global-parameters, alongside a bug report that a wrong era-history value was wedging relays and breaking consumer-tip convergence. Saturday landed the fix: cardano_amaru moved onto the bare pragma-org/amaru main node-bootstrap producer with genesis-derived consensus params, validated 19/20 on Antithesis, and repinned to the tag actually published from amaru-bootstrap main.

## Wednesday 22nd

### Amaru consumer convergence as an Antithesis property (PV)

Issue: [#180][i180]

- Merged [feat(tracer-sidecar): score amaru-consumer convergence as an Antithesis property #184][184] — the tracer-sidecar now scores amaru-consumer convergence against the producer as a first-class Antithesis property, implementing the #180 convergence spec
- Merged [feat(amaru): update testnet params to k=20, slotLength=0.5s, epochLength=400 #186][186] — retune the Amaru testnet (security parameter k=20, 0.5s slots, 400-slot epochs) so convergence is observable within a single run
- Merged [testnet(amaru): repin producer image to amaru-bootstrap main HEAD #178][178] — repin the Amaru producer image to amaru-bootstrap main HEAD
- Merged [fix(amaru): add tracer-sidecar to amaru-consumer depends_on list #187][187] — start the tracer-sidecar alongside amaru-consumer so the convergence property is always scored
- Merged [chore(amaru): set AMARU_LOG and AMARU_TRACE to info level for Antithesis log ingestion #185][185] — raise Amaru log/trace verbosity to info so convergence events reach the Antithesis log ingestion

## Friday 24th

### Era-history mismatch breaks consumer convergence (PV)

Issue: [#188][i188]

- Opened [cardano_amaru: amaru relays wedged by wrong era-history (epoch_size_slots 125 vs 400) — breaks consumer-tip convergence #188][i188]

### VRF-investigation image + file-based parameters (PV)

- Opened [feat(amaru): adopt 037-vrf-investigation image + file-based era-history/global-parameters #189][189] — bump the amaru-bootstrap-producer image to 037-vrf-investigation (amaru bfe5b7ea) and switch relays to file-based era-history/global-parameters CLI inputs

## Saturday 25th

### Node-bootstrap producer adoption (PV)

- Merged [cardano_amaru: run bare-main amaru via node-bootstrap producer #190][190] — point cardano_amaru at the node-bootstrap producer image (bare pragma-org/amaru main), migrate both relays to canonical `amaru node run` off the producer bundle, and set genesis-derived AMARU_GLOBAL_* consensus params; validated on Antithesis run bae85ff6 (19/20 passing, consumer reached producer tip)
- Merged [chore(cardano_amaru): repin producer image to the published main tag #191][191] — repin from an untraceable hand-pushed tag to the tag actually published by the bootstrap-producer image workflow off amaru-bootstrap main (same digest, no behavioral change)

> **Week of Jul 27th** — A week of hardening the Amaru producer-image supply chain and closing gaps the hand-found drift exposed, then landing the first executable slice of a new daily automation epic. Tuesday made fatal Amaru consensus-death logs scored Antithesis evidence, consolidated the consumer-seed image onto the validated producer digest, and added a declared-property exemption so the new fatal-log property can fire on known upstream issues without tripping the findings gate. Wednesday chased the producer image forward twice — once for the post-epic settle, once for the upstream consensus-fix — then turned the drift found by hand into an enforced CI contract requiring every producer-image reference to match. Thursday shipped the antithesis-wiki-report upload skill for publishing weekly platform status to this wiki. Friday closed a runtime entrypoint gap (compose overriding the tracer-sidecar image's Cmd), opened a new epic to run Amaru main under fault injection daily on every change, and merged its thin walking-skeleton child the same evening — landing the first daily controller loop on main.

## Tuesday 28th

### Fatal Amaru consensus logs scored as Antithesis evidence (PV)

Issue: [#193][i193]

- Merged [fix(cardano_amaru): score fatal amaru logs #194][194] — route amaru's fatal consensus-death log lines into the tracer-sidecar's scored assertion pipeline so the dashboard can no longer stay green after a fatal consensus event
- Closed [#193][i193]

### Repin consumer seed to the validated producer image (PV)

Issue: [#192][i192]

- Merged [chore(cardano_amaru): repin consumer seed image #197][197] — point amaru-consumer-seed at the same validated bootstrap-producer image as the other Amaru services, removing the last inconsistent image reference
- Closed [#192][i192]

### Declared-property exemption for the findings gate (PV)

- Merged [constitution: declared-property exemption for the findings gate #198][198] — let the findings gate distinguish properties that succeed by revealing pre-existing (declared) failures from genuinely introduced regressions, so #194's fatal-log property can fire on known amaru issues without tripping the gate

## Wednesday 29th

### Adopt the post-epic producer image (PV)

Issue: [#195][i195]

- Merged [chore(cardano_amaru): repin producer image #199][199] — move all three cardano_amaru producer-image consumers onto the newly published immutable bootstrap-producer artifact ahead of the one-hour Antithesis acceptance run
- Closed [#195][i195]

### Adopt the Amaru consensus-fix image (PV)

Issue: [#200][i200]

- Merged [chore(cardano_amaru): adopt consensus-fix producer image #201][201] — repin all three producer-image references to the image built after the upstream Amaru rollback fix landed, ahead of the decisive one-hour fault-injection run
- Closed [#200][i200]

### Enforce the Amaru producer image reference contract (PV)

Issue: [#202][i202]

- Merged [ci: enforce the Amaru producer image contract #203][203] — add a CI check that fails unless every producer-image reference under testnets/ is one identical tagged, digest-pinned image, turning the drift found by hand in #192 into an enforced contract
- Closed [#202][i202]

## Thursday 30th

### Antithesis wiki-report upload skill (PV)

- Merged [docs: antithesis-wiki-report wiki upload skill #204][204] — add tools/antithesis-wiki-report/ and upload-report.sh for publishing the weekly Antithesis platform status to the GitHub wiki

## Friday 31st

### Enforce the Amaru image entrypoint contract (PV)

Issue: [#196][i196]

- Merged [fix(cardano_amaru): enforce image entrypoint contract #209][209] — add a digest-aware compose/image entrypoint check so a fresh deploy can no longer silently fail to start the tracer-sidecar when compose's command overrides the image's Cmd
- Closed [#196][i196]

### Daily Amaru fault-injection epic (PV)

Issue: [#205][i205]

- Opened [\[epic\] Run Amaru main under fault injection daily on change #205][i205]
- Opened [ci: publish daily per-property receipts and alarm on silence #206][i206]
- Opened [ci: repin validated Amaru images and launch one-hour runs automatically #207][i207]
- Opened [ci: block Amaru runs when the harness interface drifts #208][i208]
- Opened [ci: land a daily Amaru run walking skeleton #210][i210] — first child of the epic, a thin end-to-end daily loop landing on main to launch a real one-hour cardano_amaru run within 24–48 hours
- Merged [feat(ci): add daily Amaru walking skeleton #211][211] — implement the daily vertical loop that resolves pragma-org/amaru main to an exact SHA under a supervised trunk gate
- Closed [#210][i210]

[178]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/178
[184]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/184
[185]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/185
[186]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/186
[187]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/187
[189]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/189
[190]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/190
[191]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/191
[194]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/194
[197]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/197
[198]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/198
[199]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/199
[201]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/201
[203]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/203
[204]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/204
[209]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/209
[211]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/211
[i180]: https://github.com/cardano-foundation/cardano-node-antithesis/issues/180
[i188]: https://github.com/cardano-foundation/cardano-node-antithesis/issues/188
[i192]: https://github.com/cardano-foundation/cardano-node-antithesis/issues/192
[i193]: https://github.com/cardano-foundation/cardano-node-antithesis/issues/193
[i195]: https://github.com/cardano-foundation/cardano-node-antithesis/issues/195
[i196]: https://github.com/cardano-foundation/cardano-node-antithesis/issues/196
[i200]: https://github.com/cardano-foundation/cardano-node-antithesis/issues/200
[i202]: https://github.com/cardano-foundation/cardano-node-antithesis/issues/202
[i205]: https://github.com/cardano-foundation/cardano-node-antithesis/issues/205
[i206]: https://github.com/cardano-foundation/cardano-node-antithesis/issues/206
[i207]: https://github.com/cardano-foundation/cardano-node-antithesis/issues/207
[i208]: https://github.com/cardano-foundation/cardano-node-antithesis/issues/208
[i210]: https://github.com/cardano-foundation/cardano-node-antithesis/issues/210
