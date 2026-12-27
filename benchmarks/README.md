# Benchmarks

No micro-benchmark harness exists yet (deliberately: correctness first).
This file records the step-budget baselines measured during foundation
testing so future optimization has something to beat. All figures are
`experiment run` per-case `step_budget` values on
`mncs-research-bytecode` that returned (not exhausted).

## Historical single-call budgets

| Entry point | Budget | Notes |
|---|---|---|
| leaf scanners (`method.parse`, `status.reason`, …) | 50k | generous; most use < 5k |
| `parse_request` / `parse_response` (≤ 120 B) | 200k | |
| `encode.respond` / `encode_response_view` | 500k | replace-per-byte emission |
| `request_roundtrip` | 1M | parse + encode + re-parse + compare |
| `response_roundtrip` | 500k | encode + parse + compare |
| `feed_pattern`, chunks, ≤ 64 B message | 1M (size 1) / 500k | +1M over 64 B |
| `feed_pattern`, chunks, 96 B message | 2M (size 1) / 1M | fixed ~400k dead-iteration floor |
| `feed_flat` (any split) | 500k | stage_append + full re-parse |
| `serve_once` / `serve_bytes` | 200k | parse + route + encode |
| pipe `write` / `read` | 50–100k | |

## Current native checks

The experiment budgets bound complete checks, which can include several
library calls and a byte-by-byte comparison. Each request in the corpus
records its own limit. The pipe checks run at 200,000 steps, the original
transport budget. Combined parser and wire checks allow up to 10 million
steps. These are ceilings, not latency measurements.

The old WebAssembly transport baseline exhausted 200,000 steps in
`pipe_read` on accounting, chained reads and loopback. It scanned all
1024 slots per read. The bounded span copy passed the original three
tests without raising their budgets. The native tests additionally
check invalid cursors, partial writes requested through a shorter
chunk length, zero-length reads and the 256-byte read ceiling.

The parser's chunk builder now uses a bounded span copy as well.
See [the pressure ledger](../docs/LANGUAGE_PRESSURES.md) for native
arena observations. Keep run identities, backend and case step counts
together when comparing results.
