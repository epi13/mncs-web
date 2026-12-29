# mncs-web

<!-- MNCS:generated:begin -->
## Project entry

Machine-native web application infrastructure for MNCS: concise HTTP/web-service development with explicit machine semantics, typed effects, deterministic behavior, and inspectable execution.

```bash
bin/mncs-web smoke --backend mncs-research-bytecode --output-dir target/smoke/mncs-research-bytecode
```

Declared capabilities (declarations do not establish execution health):

- `web-framework/0.1` — mncs-library (experimental)

Semantic sources and ownership: `.mncs/projections.json`.
<!-- MNCS:generated:end -->

Machine-native web application infrastructure for MNCS.

`mncs-web` is an application-level pressure project for `mncs-language`: it should make ordinary HTTP and web-service development concise without giving up explicit machine semantics, typed effects, deterministic behavior where requested, or inspectable execution.

The foundation implements HTTP/1.x parsing and encoding, incremental
staging, round-trip laws, memory-backed pipes and deterministic routing.
The [native checks](tests/README.md) exercise a request through its
handler and back to exact response bytes on five backends.

The [Gen-10 TCP example](examples/tcp/README.md) runs a client and the
existing HTTP handler over an explicitly granted loopback connection.
The [header-delimited listener](examples/tcp/README.md#bodyless-http-requests-from-curl)
also accepts a bodyless HTTP/1.1 request from curl.

## Initial scope

- HTTP request/response primitives and routing
- middleware and typed request context
- JSON, forms, multipart data, cookies, and sessions
- async I/O, streaming, WebSockets, and backpressure
- authentication/authorization integration points
- server-side rendering/component integration
- observability, configuration, and deployment boundaries

## Machine-native goals

The framework should expose enough structure for MNCS tooling to reason about routes, effects, data flow, permissions, resource use, and failure paths rather than treating the application as opaque callbacks.

## Repository layout

- `src/web/` — MNCS implementation (Profile 0.14, 15 modules)
- `tests/` — MNCS verification modules and experiment corpora (`tests/README.md`)
- `repro/` — minimized language reproducers backing pressure entries
- `docs/ARCHITECTURE.md` — architectural boundaries and decisions
- `docs/rfcs/0001-foundation.md` — foundational design RFC
- `docs/rfcs/0002-transport.md` — transport interface RFC
- `docs/LANGUAGE_PRESSURES.md` — language/runtime/compiler pressure ledger
- `mncs-web.toml` — project manifest, backends, structural capacities
- `.mncs/project.json` — source studies and backend verification commands
- `AGENTS.md` — contributor and agent operating contract

Implementation is written in `mncs-language`. Missing language capabilities are findings to document, not reasons to silently replace core implementation with another language.

## Quick start

The project entry runs the end-to-end smoke case from this checkout.
Use Gen-10 on PATH and a sibling Stdlib checkout. Run one battery
by selecting its argument vector from `.mncs/project.json`. For example,
to check the in-memory pipe operations on WebAssembly, run

```bash
bin/mncs-web pipes --backend mncs-portable-wasm-mvp --output-dir target/pipes/mncs-portable-wasm-mvp
```

The compiler returns case identities, statuses, step counts and
expectation comparisons. Keep output directories separate by backend.

Run `bin/mncs-web source-parser` to inspect parser compilation. On Windows
use `mncs-gen10.exe run-launcher bin/mncs-web source-parser` with the
Compiler inventory-closure update for drive-letter paths. Older builds
can set `MNCS_WEB_SRC=src` when running from the Web root.

[CI](.github/workflows/ci.yml) checks every case on five Linux backends
and repeats WebAssembly on Windows. The receipts retain compiler
`UNKNOWN` verdicts even when all expected HTTP results match.
