# Changelog

eider-tracing's versions (semver). Before 1.0 the MAJOR.MINOR is the Eider toolchain's it goes
with (`eider` in eider.toml), the PATCH its own.

## 0.10.2

- `tracing.poolmw` compiles with eider-http 0.10.2 and later: `inject` built `pool.Call` field by field, and 0.10.2 added
  one (E0405). It now changes a copy, so a call's streamed body (`with_source`) is kept too.
- Licensed under the Apache License, Version 2.0 (`LICENSE`).

## 0.10.1

Additions (eider-lang #274). Every function of 0.10.0 keeps its signature and what it does; still `eider = "0.10"`. New dependency: eider-proto 0.10.1.

- **`tracing.grpcmw`**: tracing for eider-rpc's gRPC. Server: `handler`, `handler_with` and `middleware` are `rpc/grpc`'s with a server span per call (unary and streaming) that continues the trace of the `traceparent` and `tracestate` request metadata; `service` and `services` are the traced copies of the services. Client: `unary`, `server_stream`, `client_stream` and `bidi` under a client span whose context goes into the request metadata; a streaming call is a `grpcmw.Call`, whose span ends with the call. `extract`, `metadata`, `inject`, `split_method`. Names and attributes are OpenTelemetry's RPC conventions as of semantic conventions 1.26.0 (`rpc.system` = `grpc`, `rpc.service`, `rpc.method`, `rpc.grpc.status_code`, and `server.address`, `server.port` on the client). A span fails as that convention's gRPC status table says, which differs by side: on the client every status but OK; on the server only UNKNOWN, DEADLINE_EXCEEDED, UNIMPLEMENTED, INTERNAL, UNAVAILABLE and DATA_LOSS (`fails_client`, `fails_server`). eider-rpc has no interceptors: the server layer wraps each method's `run`, the method is not handed the span, and what `rpc/grpc` decides without a method is seen only where the layer repeats the decision (a trap, a passed deadline, an unknown method); README.md "gRPC" lists it. Test: `tests/grpc_test`.
- **`tracing.poolmw`**: client spans for eider-http's pooled client: `send`, `get`, `post`, the halves `begin` and `finish`, and `inject`. One span per call; the redirects the pool follows are the attribute `http.redirects` and one event `redirected` with where the answer came from, and the pool's one retry on a dead connection is not visible, because `http/pool` reports neither as it happens. The same `traceparent` goes out on every hop. Test: `tests/pool_test`.
- **`tracing.otlppb`**: OTLP/HTTP with the binary Protobuf encoding (`application/x-protobuf`): the trace service's messages as records that derive their eider-proto schema (the table is in README.md, "OTLP as Protobuf"), `export_request`, `encode`, `payload`, `request`, `receipt` (also `google.rpc.Status`), `send`, `sender`, `flush`, `run`. Test: `tests/otlppb_test`: golden bytes worked out independently, and the decoded request rendered as JSON equals `otlp.payload` for the same spans.
- **`tracing.otlptls`**: either encoding to an endpoint given as an `https://` or `http://` URL, over eider-http's TLS client (`http/secure`): `endpoint(url, tls)`, `system(url)`, `with_protobuf`, `send`, `sender`, `flush`, `run`. Test: `tests/otlp_tls_test`.
- **`tracing.otlp`**: `Sender`, `flush_with` and `run_with`: the flush and the loop of `flush` and `run` for any function that sends a batch (the two modules above use them).
- **Tests and the crypto backend.** `tests/pool_test` and `tests/otlp_tls_test` link the toolchain's crypto backend (`http/pool` imports `http/secure`). `scripts/test.sh` prints `skip` for them on a toolchain that has none, and does not compile them with `NOCRYPTO=1`. The TSan list has the four new tests.
- Not done: a current span kept by the runtime, span links, baggage, gzip and gRPC as OTLP transports, spans per redirect hop, the span in a gRPC method's hands (README.md "Limits and what is not done").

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
- Not done: a current span kept by the runtime, span links, OTLP over TLS or as Protobuf, baggage, gRPC tracing, a traced form of eider-http's pooled client (README.md "Limits and what is not done").
