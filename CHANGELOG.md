# Changelog

eider-tracing's versions (semver). Before 1.0 the MAJOR.MINOR is the Eider toolchain's it goes
with (`eider` in eider.toml), the PATCH its own.

## 0.10.0

First release, for Eider 0.10 (`eider = "0.10"`): distributed tracing as a library (eider-lang #215).

- `tracing`: spans (start, end, typed attributes, events, status, kind), nesting, a `Context` (trace id, span id, flags, tracestate) that is passed explicitly and captured by the closures of tasks and pool jobs; samplers (`always_on`, `always_off`, `ratio`, `parent_based`); OS-random ids, and seeded ids and a stepping clock for tests; exporters as functions, `tee`, `discard`, a `Collector` for tests and a bounded `Buffer` for batches; limits on attributes and events per span.
- `tracing.w3c`: `traceparent` and `tracestate` of W3C Trace Context level 1, parsed strictly and written back; `tracestate` members with `get`, `put`, `remove`.
- `tracing.jsonl`: finished spans as JSON lines on stdout or stderr.
- `tracing.otlp`: OTLP/HTTP with the JSON encoding to a collector (`payload`, `Endpoint.send`, `flush`, `run`), partial success, retry of 429/502/503/504 and of a missing response by keeping the batch.
- `tracing.httpmw`: server middleware for eider-http (`server`, `wrap`, `layer`: a server span per request that continues the caller's trace, named by method and route) and client calls under a client span (`request`, `fetch`, `inject`, `headers`).
- `tracing.rpcmw`: the same for eider-rpc's JSON-RPC (`server`, `wrap`, `call`, `notify`).
- `tracing.logs`: trace and span ids on eider-logging records (`with_span`, `with_ids`, `with_context` on eider-logging's context hook) and finished spans as log records (`exporter`).
- It takes over from eider-http's `http/trace`, which stays in eider-http 0.10 unchanged; README.md "Decisions" has the mapping.
- Not done: a current span kept by the runtime, span links, OTLP over TLS or as Protobuf, baggage, gRPC span names, a traced form of eider-http's pooled client (README.md "Limits and what is not done").
