# Web verification

The MNCS check modules execute the real library and compare its results
with independently specified HTTP bytes, offsets and status codes.
The Language experiment runner calls each entry point directly. Every
case must return its expected value. A refusal, timeout or exhausted
budget is a failure.

Run from the Web root with a sibling Language release CLI and Stdlib.
For example, to exercise all 252 staging and fragmentation cases, use

```bash
env MNCS_LIBRARY_PATH=src:../mncs-stdlib/library ../mncs-language/target/release/mncs experiment run tests/native/fragments.mncs --backend mncs-portable-wasm-mvp --corpus tests/corpora/fragments.json --output-dir target/fragments/mncs-portable-wasm-mvp
```

The exact argument vectors in `.mncs/project.json` cover 15 source
studies and 20 experiments on each of five backends. Each backend
runs the same 500 cases. Use the case ID in the JSON result to locate
a failed entry or cut point. The application profile remains 0.14,
and the test modules use Profile 0.19.

| Experiment | What it checks |
|---|---|
| methods | HTTP methods, extensions, token bounds, predicates, spelling and versions |
| responses | Status classes and reasons, error mappings and clamped limits |
| fields | URI splits, header tags and validity, block capacity, first match and Content-Length |
| requests | Parsed request fields, headers, bodies and exact consumption |
| rejections | Malformed framing, conflicting lengths, transfer encoding and resource limits |
| framing | Response codes and spans, direction errors, incomplete bodies and pipelining |
| fragments | Every proper prefix, every minimal-message split, selected POST splits, parser state and overflow |
| staging | Historical 5- and 13-live-chunk regression witnesses |
| queries | First-wins lookup, empty keys, percent validation and lookup in a parsed target |
| routes | Default routes, priority, wildcard, method mismatch and parameter spans |
| encoding | Exact response bytes, 900-byte binary body, saturation and empty-body variants |
| laws | Request and response round trips and the unsupported chunked case |
| service | Handler selection, status, error, body and wire bytes |
| pipes | Backpressure, partial and chained reads, full capacity and invalid cursors |
| loopback | Request pipe to handler to response pipe with independent wire bytes |
| smoke | Shared limits, parsed health request and exact response |
| hello | Direct calls to the five example entry points |
| records, declaration, nested | Same Host lookup with canonical, outer declaration and nested declaration ordering |

## Fragmentation coverage

The prefix and split matrices use numeric arguments. The messages
reside once per entry point in the native module. Chunk checks compare
every staged byte and the head summary against a one-shot parse.

| Message | Proper prefixes | Split points | Chunk sizes |
|---|---:|---|---|
| Minimal GET | 37 | 1 through 36 | 1, 5, 64 |
| POST with body | 57 | 1 through 56 in steps of four, plus 56 | 1, 5, 64 |
| Multiple headers | 96 | Prefix and chunk checks only | 1, 5, 64 |

The native compiler pressure history is in
[WEB-P-012](../docs/LANGUAGE_PRESSURES.md#web-p-012--native-feed-staging).
