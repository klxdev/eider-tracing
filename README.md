# eider-tracing

Distributed tracing for [Eider](https://github.com/klxdev/eider-lang) programs (eider-lang #215).
A trace is a tree of spans; a span is a named piece of work with a start, an end, attributes,
events and a status. The library has:

- `tracing`: spans, the context, samplers, ids, the tracer, exporters' plumbing (a collector for
  tests, a bounded buffer for batches).
- `tracing.w3c`: the W3C Trace Context headers `traceparent` and `tracestate`, parsed strictly
  and written back.
- `tracing.jsonl`: finished spans as JSON lines on stdout, for development.
- `tracing.otlp`: finished spans to an OpenTelemetry collector, OTLP over HTTP with JSON.
- `tracing.otlppb`: the same with the binary Protobuf encoding, through
  [eider-proto](https://github.com/klxdev/eider-proto).
- `tracing.otlptls`: either encoding to an `https://` (or `http://`) URL, over eider-http's TLS client.
- `tracing.httpmw`: server and client middleware for [eider-http](https://github.com/klxdev/eider-http).
- `tracing.poolmw`: client spans for eider-http's pooled client (`http/pool`).
- `tracing.rpcmw`: the same for JSON-RPC on [eider-rpc](https://github.com/klxdev/eider-rpc).
- `tracing.grpcmw`: server and client spans for eider-rpc's gRPC.
- `tracing.logs`: trace and span ids on [eider-logging](https://github.com/klxdev/eider-logging) records.

Every example on this page is a complete program; `scripts/test.sh` runs each one and compares
what it prints with the output shown under it.

## Spans

```eider
import tracing
import tracing.jsonl

fn main() uses io, clock {
    // ids and times fixed so that the output is the same on every run;
    // a real program writes tracing.tracer(jsonl.stdout()) and nothing more
    let tr = tracing.tracer(jsonl.stdout()).with_ids(tracing.seeded(1)).with_clock(tracing.steps(1793536496000000000, 1000000))

    let order = tr.root("handle order")            // the first span of a new trace
    order.text("order.id", String.from("o-17"))
    order.int("items", 3)

    let db = order.child("load order")             // same trace, parent = order
    db.event("cache miss", tracing.attrs().text("key", String.from("order:o-17")))
    db.end()                                       // ended spans go to the exporter

    let pay = order.child_kind("charge card", tracing.Client)
    pay.fail(String.from("card declined"))
    pay.end()

    let total = order.scope("price", |s: tracing.Span| -> i64 {     // a child around a closure
        s.flag("discount", false)
        1250
    })
    order.int("total.cents", total)
    order.end()
}
```

```output
{"name":"load order","trace_id":"86d6fd953217ae03d5159b73432a2795","span_id":"b1441d254bd86cd7","parent_id":"bcd9dbb49673066b","kind":"internal","start":"2026-11-01T12:34:56.001Z","duration_ns":2000000,"status":"unset","events":[{"name":"cache miss","time":"2026-11-01T12:34:56.002Z","attributes":{"key":"order:o-17"}}]}
{"name":"charge card","trace_id":"86d6fd953217ae03d5159b73432a2795","span_id":"def434e398051d63","parent_id":"bcd9dbb49673066b","kind":"client","start":"2026-11-01T12:34:56.004Z","duration_ns":1000000,"status":"error","error":"card declined"}
{"name":"price","trace_id":"86d6fd953217ae03d5159b73432a2795","span_id":"7716da39cba275b2","parent_id":"bcd9dbb49673066b","kind":"internal","start":"2026-11-01T12:34:56.006Z","duration_ns":1000000,"status":"unset","attributes":{"discount":false}}
{"name":"handle order","trace_id":"86d6fd953217ae03d5159b73432a2795","span_id":"bcd9dbb49673066b","kind":"internal","start":"2026-11-01T12:34:56Z","duration_ns":8000000,"status":"unset","attributes":{"order.id":"o-17","items":3,"total.cents":1250}}
```

- `tr.root(name)` starts a trace; `span.child(name)` and `tr.start(name, ctx)` continue one.
  `child_kind` and `start_kind` take the span's kind (`Internal`, `Server`, `Client`,
  `Producer`, `Consumer`); `tr.begin(name, kind, ctx)` takes a name that is not a literal.
- Attributes are typed: `text`, `int`, `flag`, `float` (or `set(key, value)`, `set_all(attrs)`).
  Setting a key again replaces its value. `event(name, attrs)` records a moment.
- `ok()` and `fail(message)` set the status; a span nobody marks is `Unset`, which is how work
  that did not fail normally ends.
- `end()` ends the span and hands it to the exporter. After it, setters and further `end` calls
  do nothing. A span that is never ended is never exported.
- A tracer keeps at most 128 attributes and 128 events per span (`with_limits`); more are
  counted (`dropped_attrs`, `dropped_events`).
- An exporter is a function, `fn(tracing.SpanData)`, called on the task that ended the span.
  `tracing.tee(a, b)` sends to two; `tracing.collector()` keeps spans in a list for tests;
  `tracing.buffer(n)` queues them for an exporter that sends batches.

## The context goes where the work goes

A `Span` is a small value, and copies of it are handles to the same span. The code that does a
piece of work is handed the span it works under; a closure that is spawned as a task or queued
on a pool captures the span like any other value.

```eider
import std.task
import std.time
import tracing

fn fetch_part(parent: tracing.Span, n: i64) -> i64 uses io, clock {
    let s = parent.child("fetch part")
    s.int("part", n)
    time.sleep_ms(2)                    // the task parks here and may resume on another worker
    let parsed = s.child("parse part")  // still the right parent: `s` is a local value
    parsed.end()
    s.end()
    n * 10
}

fn main() uses io, clock, threads {
    let c = tracing.collector()
    let tr = tracing.tracer(c.exporter())
    let root = tr.root("download")

    let mut tasks: List[Task[i64]] = List.new()
    for n in 0..4 {
        let (r, k) = (root, n as i64)
        tasks.push(spawn(|| -> i64 fetch_part(r, k)))            // lightweight tasks
    }
    let pool = task.pool(2, 8)
    let r = root
    let on_pool = pool.run(|| -> i64 fetch_part(r, 4), time.after_ms(5000)).unwrap()   // a thread pool

    let mut sum: i64 = 0
    for t in tasks { sum += t.join() }
    sum += on_pool.get(time.after_ms(5000)).unwrap_or(0)
    pool.shutdown()
    root.end()

    let mut in_trace = 0
    for s in c.spans() {
        if s.ctx.trace_id == root.context().trace_id { in_trace += 1 }
    }
    print("sum={sum} spans={c.len()} in the root's trace={in_trace}")
}
```

```output
sum=100 spans=11 in the root's trace=11
```

`span.context()` is the part that crosses a process boundary: trace id, span id, flags and
tracestate (a `tracing.Context`). `tr.start(name, ctx)` starts a span under a context;
`tracing.none()` is "no parent".

## Sampling

The tracer decides when a span starts (`with_sampler`):

- `tracing.always_on()`, `tracing.always_off()`.
- `tracing.ratio(0.1)`: about one trace in ten, chosen by the trace id alone (the last 8 bytes
  of the id, shifted right one bit, are below `ratio * 2^63`), so every span of a trace gets
  the same answer in every service that uses the same ratio.
- `tracing.parent_based(root)`: a span with a parent, local or remote, is sampled exactly when
  the parent is; `root` decides for a trace's first span. The default is
  `parent_based(always_on())`.

A span that is not sampled still has a context, with the sampled flag off, so the decision
travels to the services it calls. It records nothing and is not exported.

```eider
import tracing

fn main() uses io, clock {
    let c = tracing.collector()
    let tr = tracing.tracer(c.exporter()).with_ids(tracing.seeded(42)).with_sampler(tracing.parent_based(tracing.ratio(0.25)))
    let mut sampled = 0
    for i in 0..1000 {
        let root = tr.root("request")
        let child = root.child("step")
        if root.context().sampled() { sampled += 1 }
        child.end()
        root.end()
    }
    print("{sampled} of 1000 traces sampled, {c.len()} spans exported")

    let caller = tracing.extract(Some("00-0af7651916cd43dd8448eb211c80319c-b7ad6b7169203331-00".bytes()), None)
    let joined = tr.start("joined", caller)           // the caller did not sample: neither do we
    print("{joined.is_recording()} {String.from_bytes(joined.context().traceparent()).unwrap().len()}")
}
```

```output
219 of 1000 traces sampled, 438 spans exported
false 55
```

## W3C Trace Context

`tracing.extract(traceparent, tracestate)` reads a caller's headers into a context and
`ctx.traceparent()` writes the header for the next hop. `tracing.w3c` is the parsing itself:

```eider
import core.sys
import std.io
import tracing
import tracing.w3c

fn main() uses io {
    let p = w3c.parse_traceparent(sys.lit("00-0af7651916cd43dd8448eb211c80319c-b7ad6b7169203331-01")).unwrap()
    io.outln(p.trace_id)
    io.outln(p.parent_id)
    print((p.flags & w3c.SAMPLED) == w3c.SAMPLED)
    print(w3c.parse_traceparent(sys.lit("00-00000000000000000000000000000000-b7ad6b7169203331-01")).is_none())

    let ts = w3c.parse_tracestate(sys.lit("rojo=00f067aa0ba902b7, congo=t61rcWkgMzE")).unwrap()
    io.outln(ts.get("congo").unwrap())
    io.outln(ts.put("congo", sys.lit("ucfJifl5GOE")).unwrap().format())     // a changed member moves to the front
    print(w3c.parse_tracestate(sys.lit("rojo=1,rojo=2")).is_none())

    let ctx = tracing.extract(Some(sys.lit("00-0af7651916cd43dd8448eb211c80319c-b7ad6b7169203331-01")), Some(sys.lit("rojo=1")))
    print("{ctx.is_valid()} {ctx.remote} {ctx.sampled()}")
    io.outln(ctx.traceparent())
}
```

```output
0af7651916cd43dd8448eb211c80319c
b7ad6b7169203331
true
true
t61rcWkgMzE
congo=ucfJifl5GOE,rojo=00f067aa0ba902b7
true
true true true
00-0af7651916cd43dd8448eb211c80319c-b7ad6b7169203331-01
```

The rules are the level 1 Recommendation's. `traceparent`: version `00` has exactly four fields
(55 bytes); a later version is read by its first four fields; version `ff`, uppercase hex and
all-zero ids are invalid. An invalid `traceparent` means no context (a new trace starts) and
the `tracestate` is ignored. `tracestate`: at most 32 members, keys and values as the
specification's grammar says, empty members skipped; one bad member, a repeated key or a 33rd
member makes the header invalid, and then it is dropped and the trace kept. Outgoing flags
carry the sampled bit only.

## HTTP

```eider
import core.sys
import std.io
import http
import http.router
import tracing
import tracing.httpmw

fn main() uses io, clock {
    let c = tracing.collector()
    let tr = tracing.tracer(c.exporter()).with_ids(tracing.seeded(3))

    // a handler that is handed the request's span
    let hello = httpmw.server(tr, |span: tracing.Span, req: http.Request| -> http.Response {
        let work = span.child("say hello")
        work.end()
        // an outgoing request under this span carries its traceparent
        let out = httpmw.inject(span.context(), http.request("GET", sys.lit("/downstream")))
        http.respond(200, "text/plain", out.header("traceparent").unwrap())
    })

    // an ordinary handler (a router) behind the layer: its handlers read the context from the request
    let mut r = router.new()
    r.get("/todos/:id", |req: http.Request| -> http.Response {
        let load = tr.start("load todo", httpmw.context(req))
        load.end()
        http.text(200, "a todo")
    })
    let app = httpmw.wrap(tr, router.handler(r))

    let mut req = http.request("GET", sys.lit("/hello"))
    req.set_header("traceparent", sys.lit("00-0af7651916cd43dd8448eb211c80319c-b7ad6b7169203331-01"))
    io.outln(hello(req).body)
    let mut req2 = http.request("GET", sys.lit("/todos/7"))
    req2.set_header("traceparent", sys.lit("00-0af7651916cd43dd8448eb211c80319c-b7ad6b7169203331-01"))
    print(app(req2).status)
    for s in c.spans() {
        print("{s.name} ({tracing.kind_name(s.kind)}) trace={s.ctx.trace_id_text()} parent={String.from_bytes(s.parent_id.copy()).unwrap()}")
    }
}
```

```output
00-0af7651916cd43dd8448eb211c80319c-bca402f674ddd08d-01
200
say hello (internal) trace=0af7651916cd43dd8448eb211c80319c parent=bca402f674ddd08d
GET (server) trace=0af7651916cd43dd8448eb211c80319c parent=b7ad6b7169203331
load todo (internal) trace=0af7651916cd43dd8448eb211c80319c parent=090de4125b887e16
GET /todos/:id (server) trace=0af7651916cd43dd8448eb211c80319c parent=b7ad6b7169203331
```

- **Server.** `httpmw.server(tr, h)` and `httpmw.wrap(tr, h)` (`httpmw.layer(tr)` is `wrap` as
  an `http.Middleware`) make each request a span of kind server that continues the request's
  `traceparent` and `tracestate`, or starts a trace. Name: method and route (`GET /todos/:id`),
  or the method alone when no route matched. Attributes: `http.request.method`, `url.path`,
  `url.query`, `http.route`, `http.response.status_code`, `client.address`. A 5xx fails the
  span. The request the handler sees has `trace_id`, `span_id`, `traceparent` and `tracestate`
  in its request context (`req.get_ctx`), which is also where eider-http's access log takes the
  trace id from.
- **Client.** `httpmw.request(parent, inout conn, req, dl)` and `httpmw.fetch(parent, addr,
  req, dl)` send a request with eider-http's `client` under a span of kind client (attributes
  `http.request.method`, `url.path`, `server.address`, `server.port`,
  `http.response.status_code`; a 4xx, a 5xx or no response fails it). `httpmw.inject(ctx, req)`
  only sets the headers, and `httpmw.headers(ctx)` gives them as a list.
- **Pooled client.** `poolmw.send(parent, client, call)`, `poolmw.get(parent, client, url)` and
  `poolmw.post(parent, client, url, content_type, body)` are `http/pool`'s `send`, `get` and
  `post` under a client span, with the same attributes plus `url.scheme` (a relative URL takes
  scheme, address and port from the client's base URL and its path from the response).
  `poolmw.begin` and `poolmw.finish` are the two halves and `poolmw.inject(ctx, call)` only
  sets the headers. There is one span per call, whatever the pool does inside it: the pool
  follows redirects, and sends an idempotent call once more when the pooled connection it took
  was dead, without reporting either as it happens. So the hops are neither child spans nor
  timed events; when redirects were followed the span has the attribute `http.redirects` (the
  count; a name of this library, not a convention) and one event `redirected` with the
  `url.scheme`, `server.address`, `server.port` and `url.path` the answer came from, both
  taken from what the pool leaves on the final response. The retry is not visible. Every hop
  carries the same `traceparent`, also a redirect to another origin (the pool drops only
  credentials there). A program that imports `tracing.poolmw` links the toolchain's crypto
  backend, because `http/pool` imports `http/secure`, and needs the `threads` grant.
- Put `middleware.recover` of eider-http inside the tracing layer. A handler that traps never
  returns to the layer, so without `recover` its span is not exported.
- The span ends when the handler returns. A response that streams afterwards (SSE, WebSocket)
  is not inside it.

`tests/http_test.ei` runs two servers and a client over the loopback: an incoming `traceparent`
continues the trace through the first service into the second. `tests/pool_test.ei` sends
calls through a pool to two servers that record every `traceparent` they see (redirect chains,
another origin, a base URL, failures, stale headers, an unsampled caller).

## JSON-RPC

`rpcmw.server(tr, table)` is eider-rpc's `jsonrpc.handler(table)` traced: one server span per
HTTP request, named by the method, with `rpc.system`, `rpc.method`, `rpc.jsonrpc.version`,
`rpc.jsonrpc.request_id`, and `rpc.jsonrpc.error_code` and `rpc.jsonrpc.error_message` when
the reply is an error (which fails the span). A batch is one span named `batch`.
`rpcmw.call(parent, inout conn, target, method, params, id, dl)` and `rpcmw.notify(...)` are
`rpc/client`'s calls under a client span, with its `traceparent` on the request.

```eider
import core.sys
import std.io
import http
import rpc.jsonrpc
import tracing
import tracing.rpcmw

fn main() uses io, clock {
    let c = tracing.collector()
    let tr = tracing.tracer(c.exporter()).with_ids(tracing.seeded(4))
    let mut t = jsonrpc.table()
    t.add("math.add", |p: jsonrpc.Params| -> Result[List[u8], jsonrpc.Error] {
        Ok(jsonrpc.int(p.int(0, "a")? + p.int(1, "b")?))
    })
    let app = rpcmw.server(tr, t)

    let mut req = http.request("POST", sys.lit("/rpc"))
    req.set_header("Content-Type", sys.lit("application/json"))
    req.set_header("traceparent", sys.lit("00-0af7651916cd43dd8448eb211c80319c-b7ad6b7169203331-01"))
    req.body = sys.lit("{{\"jsonrpc\":\"2.0\",\"method\":\"math.add\",\"params\":[40,2],\"id\":1}}")
    io.outln(app(req).body)
    let s = c.spans()[0]
    print("{s.name} ({tracing.kind_name(s.kind)}) trace={s.ctx.trace_id_text()}")
}
```

```output
{"jsonrpc":"2.0","result":42,"id":1}
math.add (server) trace=0af7651916cd43dd8448eb211c80319c
```

eider-rpc's unary Connect handler (`connect.handler`) is an `http.Handler`, so `httpmw.wrap`
traces it as HTTP requests. Its gRPC server is an HTTP/2 stream handler (`h2.StreamHandler`):
the next section.

## gRPC

```eider
import std.fd
import std.io
import std.net
import std.serialization
import http.h2
import http.transport
import proto
import rpc.def
import rpc.grpc
import tracing
import tracing.grpcmw

@[derive(Serialize, Deserialize, Schema), proto(name = "shop.Item")]
type Item = { @[proto(tag = 1)] name: String, @[proto(tag = 2)] n: i64 }

fn main() uses net, io, clock, threads {
    let c = tracing.collector()
    let tr = tracing.tracer(c.exporter()).with_ids(tracing.seeded(3))
    let ic = def.codec[Item](proto.schema[Item](), "shop.Item")
    let stock = def.service("shop.Stock").unary("Get", ic, ic, |cx: def.Ctx, q: Item| -> Result[Item, def.Status] {
        if q.name != String.from("bolt") { return Err(def.status(def.NOT_FOUND, "no such item")) }
        let s = tr.start("read shelf", grpcmw.extract(cx.metadata))    // the caller's trace
        s.end()
        Ok(Item(q.name.copy(), 7))
    })
    // server and client on a socket pair; a real server listens (eider-rpc's docs/grpc.md)
    let p = net.pair(net.STREAM).unwrap()
    let z1 = fd.set_nonblocking(p.r, true)
    let z2 = fd.set_nonblocking(p.w, true)
    let wire = h2.wire_of_transport(transport.plain(p.w))
    let srv = spawn(|| -> bool { h2.serve(wire, h2.options(), grpcmw.handler(tr, List[stock])).is_ok() })
    let conn = h2.connect(h2.wire_of_transport(transport.plain(p.r)), h2.options()).unwrap()
    let ch = grpc.channel(conn, "stock.internal:50051")

    let job = tr.root("restock")
    let got = grpcmw.unary(job, ch, "/shop.Stock/Get", ic, ic, Item(String.from("bolt"), 0), grpc.call_opts()).unwrap()
    print("{got.name}: {got.n}")
    let miss = grpcmw.unary(job, ch, "/shop.Stock/Get", ic, ic, Item(String.from("nut"), 0), grpc.call_opts())
    print(miss.is_err())
    job.end()
    for s in c.spans() {
        let code = s.attr("rpc.grpc.status_code").unwrap_or(tracing.Int(-1))
        print("{s.name} ({tracing.kind_name(s.kind)}) code={code} status={s.status} same trace={s.ctx.trace_id == job.context().trace_id}")
    }
    conn.close()
    let done = srv.join()
}
```

```output
bolt: 7
true
read shelf (internal) code=Int(-1) status=Unset same trace=true
shop.Stock/Get (server) code=Int(0) status=Unset same trace=true
shop.Stock/Get (client) code=Int(0) status=Unset same trace=true
shop.Stock/Get (server) code=Int(5) status=Unset same trace=true
shop.Stock/Get (client) code=Int(5) status=Failed("NOT_FOUND: no such item") same trace=true
restock (internal) code=Int(-1) status=Unset same trace=true
```

- **Server.** `grpcmw.handler(tr, services)` is `grpc.handler(services)` traced (also
  `handler_with` for a receive limit), and `grpcmw.middleware(tr, services)` is
  `grpc.middleware(services)` traced, for gRPC and HTTP on one port. Each call is one span of
  kind server, for unary and streaming methods alike (a streaming call is one span from the
  start of the method to its return). It continues the trace of the `traceparent` and
  `tracestate` request metadata, or starts one.
- **Client.** `grpcmw.unary`, `server_stream`, `client_stream` and `bidi` take a parent span
  and then what `rpc/grpc`'s functions take. Each makes a span of kind client and puts its
  `traceparent` (and the trace's `tracestate`) into the request metadata. The streaming ones
  return a `grpcmw.Call` with `grpc.Call`'s methods (`send`, `close_send`, `recv`,
  `close_and_recv`, `header_metadata`, `trailer_metadata`, `cancel`, `done`); its span ends
  when the call ends: the last `recv` or `close_and_recv` (OK), an `Err` from any of them (that
  status), `cancel` (CANCELLED), or `done` on a call that had not ended (CANCELLED). Always
  call `done`. `grpcmw.inject(ctx, opts)`, `grpcmw.metadata(ctx)` and `grpcmw.extract(metadata)`
  are the pieces.
- **Names and attributes** are OpenTelemetry's for RPC, as of semantic conventions 1.26.0
  ("Semantic Conventions for RPC Spans" and "Semantic Conventions for gRPC"): the span is
  named `package.Service/Method`, and has `rpc.system` = `grpc`, `rpc.service`, `rpc.method`,
  `rpc.grpc.status_code` (the number; 0 is OK) and, on the client, `server.address` and
  `server.port` from the channel's authority. Later versions of the conventions change the
  names of RPC attributes; that is not followed here.
- **Which statuses fail a span** is that convention's table, and it differs by side. On the
  client every status but OK fails the span. On the server only UNKNOWN (2),
  DEADLINE_EXCEEDED (4), UNIMPLEMENTED (12), INTERNAL (13), UNAVAILABLE (14) and DATA_LOSS (15)
  do; CANCELLED, INVALID_ARGUMENT, NOT_FOUND, ALREADY_EXISTS, PERMISSION_DENIED,
  RESOURCE_EXHAUSTED, FAILED_PRECONDITION, ABORTED, OUT_OF_RANGE and UNAUTHENTICATED are the
  caller's doing and leave the server span unset (above: NOT_FOUND). `grpcmw.fails_server(code)`
  and `grpcmw.fails_client(code)` are the table.
- **What eider-rpc has no hook for.** It has no interceptors, so the server layer wraps each
  method of the services (`def.Method.run`) and sees what the method returns, not what goes on
  the wire.
  - The method is not handed the span: a `def.Ctx` has no slot for a value and cannot be
    rebuilt with other metadata outside `rpc/def`. `grpcmw.extract(c.metadata)` gives the
    caller's context, so a span the method starts is in the same trace but beside the server
    span (its parent is the caller's client span), not under it.
  - A method that traps is caught by the layer (INTERNAL, with an event `trap`), a method
    that returns after its deadline is DEADLINE_EXCEEDED, and a call to an unknown service or
    method gets an UNIMPLEMENTED span from `handler` and `middleware`: each repeats a decision
    `rpc/grpc` makes on its own. A call `rpc/grpc` refuses for its `grpc-encoding` or
    `grpc-timeout`, and a failure to send the response, are not seen. Messages are not
    counted and are not events.
  - On the client the retries of `Channel.with_retry` happen inside `grpc.unary`: the span is
    the whole call, and the attempts are not counted.
  - `grpcmw.service(tr, svc)` is for gRPC only: `rpc/connect` runs the same `Method.run` for
    its streams and would get spans that say `grpc`.

`tests/grpc_test.ei` runs a server and a client on a socket pair: propagation, all 17 statuses
on both sides against the table, a trap, a deadline, an unknown method and service, the three
streaming kinds, a cancelled call and one released early, a dead connection, an unsampled
caller, and the `middleware` form.

## Logs

```eider
import logging
import tracing
import tracing.logs

fn main() uses io, clock {
    let mem = logging.memory()                                  // logging.new(logging.Info) in a real program
    let base = logging.to_memory(logging.Info, mem)
    let tr = tracing.tracer(tracing.discard()).with_ids(tracing.seeded(5))

    let span = tr.root("checkout")
    let lg = logs.with_span(base, span)                         // hand `lg` down with `span`
    lg.info("priced", logging.fields().int("cents", 1250))
    span.end()
    for l in mem.lines() { print(l) }
}
```

```output
{"time":"1970-01-01T00:00:00.000Z","level":"info","msg":"priced","trace_id":"e17b6d147da182daa51a08e999e06950","span_id":"a76d6b9f6ac9fd69","trace_flags":"01","cents":1250}
```

`logs.with_span(lg, span)` and `logs.with_ids(lg, ctx)` add `trace_id`, `span_id` and
`trace_flags` to every record of the logger they return. `logs.with_context(lg, f)` is for a
logger that outlives spans: it uses eider-logging's `Logger.with_context` hook and asks
`f: fn() -> tracing.Context` at every record. `logs.exporter(lg)` writes each finished span as
a log record.

## Exporting to a collector

```eider
import std.io
import std.net
import std.task
import std.time
import tracing
import tracing.otlp

// how a service runs it: spans queue in the buffer, a task sends them every 5 seconds
fn start_sender(buf: tracing.Buffer, stop: task.Token) -> Task[i64] uses net, io, clock, threads {
    let ep = otlp.endpoint(net.ipv4(127, 0, 0, 1, 4318)).with_service("checkout").with_header("X-Tenant", "t1".bytes())
    spawn(|| -> i64 { otlp.run(buf, ep, time.seconds(5), stop).sent })
}

fn main() uses io, clock {
    let buf = tracing.buffer(2048)                      // ending a span only appends to the buffer
    let tr = tracing.tracer(buf.exporter()).with_ids(tracing.seeded(6)).with_clock(tracing.steps(1793536496000000000, 1000000)).with_scope("shop")
    let s = tr.root("checkout")
    s.int("items", 3)
    s.end()
    // the body `otlp.flush` and `otlp.run` would POST to /v1/traces
    io.outln(otlp.payload(tracing.attrs().text("service.name", String.from("checkout")), buf.take()))
}
```

```output
{"resourceSpans":[{"resource":{"attributes":[{"key":"service.name","value":{"stringValue":"checkout"}}]},"scopeSpans":[{"scope":{"name":"shop"},"spans":[{"traceId":"3b5b26b4abedc4ab555b48ec0db76c4a","spanId":"4237a47555758e0f","flags":257,"name":"checkout","kind":1,"startTimeUnixNano":"1793536496000000000","endTimeUnixNano":"1793536496001000000","attributes":[{"key":"items","value":{"intValue":"3"}}],"status":{}}]}]}]}
```

`otlp.endpoint(addr)` posts to `/v1/traces` on a collector over plain HTTP. `ep.send(spans)`
sends one request; `otlp.flush(buf, ep)` sends what a buffer holds in batches of at most 512
spans; `otlp.run(buf, ep, every, stop)` flushes at an interval until its token is cancelled and
then once more. A 200 is a success, also a partial one (the collector's `rejectedSpans` are
counted as lost). After 429, 502, 503, 504 or no response the batch goes back into the buffer
and the next flush sends it again; after any other status that batch and what the flush had
not sent yet are dropped. A full buffer drops
new spans and counts them (`buf.dropped()`).

The body follows the OTLP JSON encoding: lowerCamelCase names, ids as hex, 64-bit integers as
decimal strings, enums as numbers. `tests/export_test.ei` reads it back field by field and
sends it to an eider-http server on the loopback.

### OTLP as Protobuf

`tracing.otlppb` sends the same request with the binary Protobuf encoding
(`Content-Type: application/x-protobuf`). It takes the same endpoint: `otlppb.send(ep, spans)`,
`otlppb.flush(buf, ep)` and `otlppb.run(buf, ep, every, stop)`, with the same rules for
failures; the collector's answers (`ExportTraceServiceResponse`, and `google.rpc.Status` with
another status than 200) are read as Protobuf, or as JSON when the response says so.

```eider
import std.encoding
import std.io
import proto
import tracing
import tracing.otlppb

fn main() uses io, clock {
    let buf = tracing.buffer(2048)
    let tr = tracing.tracer(buf.exporter()).with_ids(tracing.seeded(6)).with_clock(tracing.steps(1793536496000000000, 1000000)).with_scope("shop")
    let s = tr.root("checkout")
    s.int("items", 3)
    s.end()
    // the body `otlppb.flush` and `otlppb.run` would POST to /v1/traces as application/x-protobuf
    let body = otlppb.payload(tracing.attrs().text("service.name", String.from("checkout")), buf.take())
    print(encoding.hex(body))
    // read back with eider-proto
    let back = proto.unmarshal[otlppb.ExportTraceServiceRequest](otlppb.registry(), body).unwrap()
    let span = back.resource_spans[0].scope_spans[0].spans[0].copy()
    print("{span.name}: kind {span.kind}, a trace id of {span.trace_id.data.len()} bytes, started at {span.start_time_unix_nano}")
}
```

```output
0a790a1c0a1a0a0c736572766963652e6e616d65120a0a08636865636b6f757412590a060a0473686f70124f0a103b5b26b4abedc4ab555b48ec0db76c4a12084237a47555758e0f2a08636865636b6f75743001390060c7c7f0ebe3184140a2d6c7f0ebe3184a0b0a056974656d73120218037a00850101010000
checkout: kind 1, a trace id of 16 bytes, started at 1793536496000000000
```

The messages are records in `otlppb.ei` that derive their schema (eider-proto's
`@[derive(Schema)]`), written from opentelemetry-proto 1.x. Every message and field defined:

| Message | Fields (number: name, type) |
|---|---|
| `opentelemetry.proto.collector.trace.v1.ExportTraceServiceRequest` | 1: `resource_spans`, repeated `ResourceSpans` |
| `opentelemetry.proto.collector.trace.v1.ExportTraceServiceResponse` | 1: `partial_success`, `ExportTracePartialSuccess` |
| `opentelemetry.proto.collector.trace.v1.ExportTracePartialSuccess` | 1: `rejected_spans`, int64; 2: `error_message`, string |
| `opentelemetry.proto.trace.v1.ResourceSpans` | 1: `resource`, `Resource`; 2: `scope_spans`, repeated `ScopeSpans`; 3: `schema_url`, string |
| `opentelemetry.proto.trace.v1.ScopeSpans` | 1: `scope`, `InstrumentationScope`; 2: `spans`, repeated `Span`; 3: `schema_url`, string |
| `opentelemetry.proto.trace.v1.Span` | 1: `trace_id`, bytes; 2: `span_id`, bytes; 3: `trace_state`, string; 4: `parent_span_id`, bytes; 5: `name`, string; 6: `kind`, enum `SpanKind`; 7: `start_time_unix_nano`, fixed64; 8: `end_time_unix_nano`, fixed64; 9: `attributes`, repeated `KeyValue`; 10: `dropped_attributes_count`, uint32; 11: `events`, repeated `Span.Event`; 12: `dropped_events_count`, uint32; 13: `links`, repeated `Span.Link`; 14: `dropped_links_count`, uint32; 15: `status`, `Status`; 16: `flags`, fixed32 |
| `opentelemetry.proto.trace.v1.Span.Event` | 1: `time_unix_nano`, fixed64; 2: `name`, string; 3: `attributes`, repeated `KeyValue`; 4: `dropped_attributes_count`, uint32 |
| `opentelemetry.proto.trace.v1.Span.Link` | 1: `trace_id`, bytes; 2: `span_id`, bytes; 3: `trace_state`, string; 4: `attributes`, repeated `KeyValue`; 5: `dropped_attributes_count`, uint32; 6: `flags`, fixed32 |
| `opentelemetry.proto.trace.v1.Status` | 2: `message`, string; 3: `code`, enum `StatusCode` (1 is reserved) |
| `opentelemetry.proto.resource.v1.Resource` | 1: `attributes`, repeated `KeyValue`; 2: `dropped_attributes_count`, uint32 |
| `opentelemetry.proto.common.v1.InstrumentationScope` | 1: `name`, string; 2: `version`, string; 3: `attributes`, repeated `KeyValue`; 4: `dropped_attributes_count`, uint32 |
| `opentelemetry.proto.common.v1.KeyValue` | 1: `key`, string; 2: `value`, `AnyValue` |
| `opentelemetry.proto.common.v1.AnyValue` | oneof `value`: 1: `string_value`, string; 2: `bool_value`, bool; 3: `int_value`, int64; 4: `double_value`, double; 5: `array_value`, `ArrayValue`; 6: `kvlist_value`, `KeyValueList`; 7: `bytes_value`, bytes |
| `opentelemetry.proto.common.v1.ArrayValue` | 1: `values`, repeated `AnyValue` |
| `opentelemetry.proto.common.v1.KeyValueList` | 1: `values`, repeated `KeyValue` |
| `google.rpc.Status` | 1: `code`, int32; 2: `message`, string; 3: `details`, repeated `google.protobuf.Any` |
| `google.protobuf.Any` | 1: `type_url`, string; 2: `value`, bytes |

Enum values written: `SpanKind` 1 internal, 2 server, 3 client, 4 producer, 5 consumer;
`StatusCode` 0 unset, 1 ok, 2 error. The members of the `AnyValue` oneof are named by eider-proto
after the Eider variants (`StringValue`, `ArrayOf`, ...); names are not on the wire, the numbers
are. Not defined: fields that newer opentelemetry-proto releases mark as in development
(`Resource.entity_refs`, the string-table references of the profiles signal). A decoder skips
them, and nothing here would write them.

`tests/otlppb_test.ei` prints the schema from the registry that encodes, compares it with a
registry built by hand, compares the bytes for two fixed spans and three answers with bytes
worked out independently (a Python script in the test's comment that writes the wire format
itself), decodes a larger request with eider-proto and renders it as JSON, which must equal
what `otlp.payload` writes for the same spans, and sends to a collector on the loopback.

### Over TLS

`tracing.otlptls` is the exporter for an endpoint given as a URL.
`otlptls.endpoint("https://collector.example:4318/v1/traces".bytes(), tls)` takes the trust
from eider-http's `http/secure` (`secure.client_system()` for the operating system's CA
bundle, `secure.client_roots_pem(pem)` for given roots, `with_identity` for a client
certificate); `otlptls.system(url)` is the first of these in one call. The server is verified
against the host name of the URL, which is also sent as SNI. The endpoint has the same
`with_header`, `with_resource`, `with_service`, `with_timeout` and `with_max_batch`, and
`with_protobuf()` for the Protobuf encoding; `ep.send(spans)`, `otlptls.flush(buf, ep)` and
`otlptls.run(buf, ep, every, stop)` do what `otlp`'s do. An `http://` URL is sent in the clear.
The path is the URL's (a URL without any path gets `/v1/traces`); the port is the URL's, else
443 or 80. A connection that cannot be made or verified is a failure to retry: the spans go
back into the buffer, and `Flushed.failure` says why. `otlp.flush_with` and `otlp.run_with`
are the flush and the loop for any function that sends a batch.

There is no example to run here: a program that imports `tracing.otlptls` links the
toolchain's crypto backend and needs a TLS server to talk to. `tests/otlp_tls_test.ei` is one,
against eider-http's server over TLS 1.3 on the loopback with the test certificates in
`tests/pki` (both encodings, a host name, an untrusted root, a wrong name, a plain server
behind an `https` URL, a buffer flushed and run).

## Where the context lives

The issue left one question open: is the current span kept by the runtime (a task-local slot
that the scheduler carries with each lightweight task), or passed explicitly? This library
passes it explicitly, and needs nothing from the toolchain.

Why:

- **It is correct by construction.** An Eider task that parks resumes on whichever worker is
  free. Anything "current" that is kept per thread is wrong after the first park, and the
  runtime has been bitten by exactly that: its own thread-locals were read stale across a park,
  on AArch64 visibly, where the compiler keeps the thread pointer in a register across the call
  that parks (eider-lang's `docs/design/lightweight-tasks.md`, "Thread-locals across a park",
  #204 and #209). A span captured by a closure is on the task's own stack or in its closure. It
  moves with the task, and no scheduler code is involved.
- **Spawning already copies what a closure captures.** `spawn`, `task.Group.spawn`,
  `task.Pool.run` and `task.spawn_thread` all take closures; a span in the closure reaches the
  new task with no hook in any of them. A thread pool is the case where implicit schemes most
  often lose the context, because the worker that runs a job is not the code that queued it.
- **It fits the language.** Eider has no ambient state: capabilities, deadlines and
  cancellation tokens are passed. A function that takes a `tracing.Span` says so in its
  signature.
- **No toolchain change, no release coupling.** The library works with Eider 0.10 as it is.

What it costs: the span is a parameter. Libraries in the middle of a call chain have to pass it
through or stay untraced, and existing function types have no place for it: an `http.Handler`
is `fn(Request) -> Response`, so `httpmw` hands the context down in the request's context list
(or through `httpmw.server`'s own handler type), and a `jsonrpc.Method` gets nothing at all.

What a runtime task-local slot would add later:

- A current span without a parameter: `tracing.current()` anywhere, so that a library deep in a
  call chain (a database driver, an HTTP client) could start child spans without its callers
  passing anything, and a logger could add ids with no setup per span (eider-logging's
  `with_context` hook is ready for that: `logs.with_context(lg, tracing.current)`).
- Inheritance at `spawn`: a new task would start with a copy of its parent's slot.
- The slot must belong to the task, not to the thread. On the task's control block, saved and
  restored at the context switch or reached through `task_self()`, it survives a park and a
  worker move; and generated code must reach it through an out-of-line runtime call, never
  through a thread-local address computed in the function, which is the rule the AArch64 bug
  produced. Tasks that run as OS threads (`EIDER_TASKS=threads`, `task.spawn_thread`, targets
  without the task switch) need the same slot on the thread's task record.
- It would not replace the explicit API. `Span` and `Context` stay; a slot would hold a
  `Context`, set for the dynamic extent of a call (`tracing.with_current(span, f)`), and code
  that passes spans explicitly would keep working.

## Decisions

- **Ids are lowercase hex bytes** (`List[u8]`), as `traceparent` and OTLP JSON carry them, so
  nothing is converted on the way in or out.
- **A span is a handle** (a `Mutex` around its record), because tasks share it. A span that is
  not sampled has no record at all.
- **Exporters are functions called at `end`**, on the ending task. An exporter that does I/O
  per span (`jsonl`) is for development; for a collector use the buffer, which only appends.
- **Times**: a span's start is the wall clock's; its events and its end are that start plus
  monotonic time elapsed, so a duration is never negative when the wall clock is set back.
- **Sampling is decided once, at start**, from the parent and the trace id only (not from
  attributes).
- **Tests fix ids and time** through the tracer (`tracing.seeded`, `tracing.steps`) instead of
  through global state.
- **eider-http and eider-logging are not changed in behaviour.** The dependency goes from
  eider-tracing to them. eider-http's own `http/trace` module stays as it is in the 0.10
  series, as the compatible layer for programs that use it; it cannot be a wrapper around this
  library without eider-http depending on it. New code should use `tracing.httpmw`, which does
  what `http/trace` does and puts the same four values in the request context.

Moving from `http/trace`: `trace.wrap(tr, h)` becomes `httpmw.wrap(tr, h)`; `tr.inject(req,
out)` becomes `httpmw.inject(httpmw.context(req), out)` (which names the server span as the
parent; use `httpmw.request` for a client span of its own); `trace.log_sink(lg)` becomes
`logs.exporter(lg)`; `trace.collect` becomes `tracing.collector()`; `trace.seeded(n, sink)`
becomes `tracing.tracer(sink).with_ids(tracing.seeded(n))`; `Tracer.sampling(false)` becomes
`with_sampler(tracing.parent_based(tracing.always_off()))`. Differences: an unmatched route is
named by the method alone, not `GET unmatched`; no `traceresponse` header is set; seeded ids
are different numbers.

## Limits and what is not done

- No current span kept by the runtime (above). Code that is not handed a span cannot find one.
- Span links, and attribute values that are arrays or bytes.
- A span that is never ended is never exported, and there is no report of it. A handler that
  traps loses its span unless `middleware.recover` is inside the tracing layer.
- OTLP: over HTTP/1.1 only, as JSON or Protobuf, in the clear or over TLS. No gzip, no gRPC
  transport, a new connection (and over TLS a new handshake) per batch, no backoff beyond "try
  again at the next interval", no `Retry-After`. Links and array, map and bytes values are in
  the Protobuf schema but never filled. Spans still in the buffer when the process exits are lost unless the program
  cancels `otlp.run`'s token and joins it, or calls `otlp.flush`.
- Sampling: no rate limiting, no rules by attribute or name, no remote configuration; the
  `tracestate` of the OpenTelemetry probability sampling proposal (`ot=th:...`) is not written.
- W3C: level 1 only. The level 2 `random-trace-id` flag is not set and the `traceresponse`
  header is not written. Baggage is not implemented.
- HTTP: a call through eider-http's pooled client is one span; the redirects it follows are a
  count and one event, without their statuses or times, and its retry on a dead connection is
  not visible (`http/pool` has no hook per exchange). Streaming responses are outside the
  server span. No span per HTTP/2 stream event.
- RPC: JSON-RPC methods are not handed the span, so a method cannot start children of the
  server span (eider-rpc's `jsonrpc.Method` is `fn(Params)`; a hook there would be needed). The
  typed client `rpc/remote` has no traced form. gRPC methods are not handed the span either,
  messages are not events, and calls `rpc/grpc` refuses before a method runs (other than an
  unknown method) have no span ("gRPC" above). Connect only as plain HTTP requests; the typed
  clients `rpc/gen` generates have no traced form.
- Moving eider-http's per-route telemetry (`http/metrics` by route) here is not done: metrics
  are outside this issue's scope. `http/trace` is superseded but still in eider-http (above).
- Metrics and the performance profiler are not part of this library.
- Not measured: the cost per span. Each attribute takes the span's lock once.

## Using it

In your package's `eider.toml`:

```toml
[deps.tracing]
git = "https://github.com/klxdev/eider-tracing.git"
version = "0.10.2"
uses = ["clock", "io", "net"]
```

or `eider-pkg add tracing --git https://github.com/klxdev/eider-tracing.git --version 0.10.2`,
which writes the grant. The package uses `io` (random ids, the stdout exporter), `clock` and
`net` (the HTTP client calls of `httpmw`, `rpcmw` and the exporters). A program that imports
`tracing.grpcmw` or `tracing.poolmw` also grants it `threads` (eider-rpc's gRPC and
eider-http's pool use tasks), and one that calls `otlptls.system` grants `fs` (it reads the
CA bundle). Its dependencies are eider-http, eider-json, eider-logging, eider-rpc and
eider-proto; a program that imports only `tracing`, `tracing.w3c`, `tracing.jsonl` or
`tracing.logs` loads none of eider-http, eider-rpc or eider-proto. `tracing.poolmw` and
`tracing.otlptls` load eider-http's TLS modules (eider-tls), so a program that imports one of
them links the toolchain's crypto backend; the other modules do not.

## Development

```sh
sh scripts/build.sh     # fetch the dependencies, check every module
sh scripts/test.sh      # build, then tests/*.ei against their .out files and the examples of this page
sh scripts/version.sh check
```

The scripts use the toolchain `eider` picks, or `$EIDER_TOOLCHAIN` (an installed toolchain or
an eider-lang checkout). Dependencies come from sibling checkouts (`../eider-http`, ...) when
they exist, or from `EIDER_PKG_OVERRIDE` / `EIDER_<NAME>`, else from their repositories
(`scripts/env.sh`). Tested with Eider 0.10.3 and 0.10.7.

`tests/pool_test.ei` and `tests/otlp_tls_test.ei` link the toolchain's crypto backend.
`scripts/test.sh` prints `skip` for them when the compiler says the toolchain has none, and
with `NOCRYPTO=1` does not compile them at all (an eider-lang checkout would otherwise build a
backend into its own `target/crypto` on first use). A skipped test has not passed.

## Licence

Copyright 2026 klxdev. Licensed under the [Apache License, Version 2.0](LICENSE).
