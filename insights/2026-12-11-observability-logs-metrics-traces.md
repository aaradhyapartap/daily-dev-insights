# 📌 Observability: logs, metrics, traces
*December 11, 2026 · Daily Dev Insight*

## 🧠 Overview

Observability is the ability to ask new questions about your system without shipping new code. Monitoring tells you *that* something is broken, based on dashboards you built for failures you already predicted. Observability helps you figure out *why* something is broken, including failures nobody predicted. The distinction matters most in distributed systems, where the interesting bugs live in the interactions between services.

The three classic signals each answer a different question. **Logs** are discrete events: "what happened?" **Metrics** are numeric aggregates over time: "how much, how often, how slow?" **Traces** follow a single request across service boundaries: "where did the time go?" None is sufficient alone. A metric tells you p99 latency doubled, a trace shows the slow span is a database call, and a log line on that span reveals a lock timeout.

The most common mistake is treating observability as a tooling purchase rather than a design discipline. Teams dump unstructured `print` statements into a log aggregator, then wonder why they can't query anything. The fix is cheap: emit **structured events**, attach a **correlation ID** (the trace ID) to everything, and keep metric labels low-cardinality. Do those three things and you're ahead of most production systems.

## 💡 Key Concepts

- **Structured logging beats string logging.** Emit JSON with fields (`user_id`, `order_id`, `duration_ms`) so logs are queryable data, not prose to grep.
- **Cardinality is the budget killer.** Labels like `user_id` or `request_id` on a metric create millions of time series. Put high-cardinality data in logs and traces, not metrics.
- **Correlation ties the pillars together.** Stamping the trace ID on every log line lets you jump from a spike on a dashboard to a trace to the exact logs.
- **Measure what users feel.** Prefer RED (Rate, Errors, Duration) for services and USE (Utilization, Saturation, Errors) for resources. CPU graphs rarely reflect user pain.
- **Sample deliberately.** Keep 100% of errors and slow traces, and a small percentage of the happy path. Head-based sampling is simple, while tail-based sampling is smarter but costs more.

## 🐍 Python Example

A dependency-free sketch showing structured logs, a latency metric, and trace-ID propagation via `contextvars`:

```python
import json, time, uuid, logging, contextvars
from collections import defaultdict
from functools import wraps

trace_id = contextvars.ContextVar("trace_id", default="-")
latencies = defaultdict(list)  # metric: operation name -> durations (ms)

class JsonFormatter(logging.Formatter):
    def format(self, record):
        payload = {
            "ts": round(time.time(), 3),
            "level": record.levelname,
            "msg": record.getMessage(),
            "trace_id": trace_id.get(),  # correlation across log lines
            **getattr(record, "fields", {}),
        }
        return json.dumps(payload)

handler = logging.StreamHandler()
handler.setFormatter(JsonFormatter())
log = logging.getLogger("app")
log.addHandler(handler)
log.setLevel(logging.INFO)

def observed(name):
    """Decorator: records latency metric and emits a structured log."""
    def deco(fn):
        @wraps(fn)
        def wrapper(*args, **kwargs):
            start = time.perf_counter()
            status = "ok"
            try:
                return fn(*args, **kwargs)
            except Exception:
                status = "error"
                raise
            finally:
                ms = (time.perf_counter() - start) * 1000
                latencies[name].append(ms)
                log.info("op finished", extra={"fields": {
                    "op": name, "status": status, "duration_ms": round(ms, 2)}})
        return wrapper
    return deco

@observed("charge_card")
def charge_card(amount):
    time.sleep(0.05)
    if amount > 1000:
        raise ValueError("limit exceeded")

def handle_request(amount):
    trace_id.set(uuid.uuid4().hex[:12])  # new trace per request
    try:
        charge_card(amount)
    except ValueError:
        log.error("charge failed", extra={"fields": {"amount": amount}})

handle_request(50)
handle_request(5000)
ms = sorted(latencies["charge_card"])
print("p50 ms:", round(ms[len(ms) // 2], 2))
```

## 🟨 JavaScript Example

Node.js using `AsyncLocalStorage` to propagate a trace ID and a simple counter/histogram without any packages:

```javascript
const { AsyncLocalStorage } = require("node:async_hooks");
const { randomUUID } = require("node:crypto");

const als = new AsyncLocalStorage();
const metrics = { requests: {}, durations: [] };

// Structured logger: automatically includes the current trace ID
function log(level, msg, fields = {}) {
  const store = als.getStore() || {};
  console.log(JSON.stringify({
    ts: Date.now(), level, msg, trace_id: store.traceId, ...fields,
  }));
}

// Middleware-style wrapper: sets context, counts, and times each request
async function withObservability(route, handler) {
  const traceId = randomUUID().slice(0, 12);
  return als.run({ traceId }, async () => {
    const start = process.hrtime.bigint();
    let status = "ok";
    try {
      return await handler();
    } catch (err) {
      status = "error";
      log("error", err.message, { route });
      throw err;
    } finally {
      const ms = Number(process.hrtime.bigint() - start) / 1e6;
      const key = `${route}|${status}`; // low-cardinality labels only
      metrics.requests[key] = (metrics.requests[key] || 0) + 1;
      metrics.durations.push(ms);
      log("info", "request done", { route, status, duration_ms: +ms.toFixed(2) });
    }
  });
}

const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

async function getOrder() {
  log("info", "fetching order"); // trace_id attached automatically
  await sleep(30);
  if (Math.random() < 0.3) throw new Error("db timeout");
  return { id: 1 };
}

(async () => {
  for (let i = 0; i < 5; i++) {
    await withObservability("/orders", getOrder).catch(() => {});
  }
  console.log("counters:", metrics.requests);
})();
```

## ⚖️ When To Use / When To Avoid

| Signal | Great for | Poor fit |
|---|---|---|
| **Logs** | Debugging specific events, audit trails, rare errors | Aggregate trends, high-volume hot paths |
| **Metrics** | Alerting, SLOs, capacity planning, dashboards | Per-user or per-request detail (cardinality) |
| **Traces** | Latency breakdown across services, dependency mapping | Single-process scripts, very low-traffic apps |

My opinion: start with structured logs and RED metrics on day one, add tracing once you have more than two or three services, and alert on symptoms (error rate, latency SLO burn) rather than causes (CPU at 80%). Avoid logging secrets or PII, and never page a human for something they can't act on.

## 📚 Further Reading

- [OpenTelemetry Documentation](https://opentelemetry.io/docs/) – the vendor-neutral standard for instrumenting logs, metrics, and traces
- [Python `logging` HOWTO](https://docs.python.org/3/howto/logging.html) – official guide to building solid logging pipelines
- [Prometheus: Metric and Label Naming](https://prometheus.io/docs/practices/naming/) – practical advice on naming and avoiding cardinality traps
- [Google SRE Book: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) – the origin of the "golden signals"
- [Node.js AsyncLocalStorage](https://nodejs.org/api/async_context.html) – official docs for request-scoped context in Node

---
*Auto-generated by [Daily Dev Insights Bot](https://github.com) · Powered by Claude AI*