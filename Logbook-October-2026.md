> **Week of Sep 28th** — Hardening the report path and finishing the daily Cardano Node HEAD run. Thursday merged the daily three-hour run and fixed the consumer-side token handling that blocked it.

## Thursday 1st

### Daily Cardano Node HEAD run (PV)

[#247][247] merged: one scheduled three-hour Cardano Node HEAD run with its receipt, closing [#216][i216]. [#251][251] followed the same day: the consumer check uses a scoped GitHub App token at the write boundary and waits a bounded time for consumer checks, and the wait-for-test control must now witness a MOOG query with sanitized output.

[247]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/247
[251]: https://github.com/cardano-foundation/cardano-node-antithesis/pull/251
[i216]: https://github.com/cardano-foundation/cardano-node-antithesis/issues/216
