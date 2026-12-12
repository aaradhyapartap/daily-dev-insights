# 📌 Zero-downtime deployments
*December 12, 2026 · Daily Dev Insight*

## 🧠 Overview

Zero-downtime deployment means shipping new code without users noticing. No error pages, no dropped requests, no "we'll be back shortly" banner. The idea is simple, but the practice is mostly about **coordination**: old and new versions of your system will run side by side for some period, and everything has to tolerate that overlap.

Most teams fixate on the traffic-shifting mechanism (rolling, blue/green, canary) and underinvest in the harder parts. Those are graceful shutdown, readiness checks, and database schema compatibility. A Kubernetes rolling update does nothing for you if your process drops in-flight requests on `SIGTERM`, or if your new migration drops a column the old version still reads. The load balancer is rarely the culprit. The app and the database usually are.

My opinion: treat zero-downtime as a default property of your pipeline, not a special event. If every deploy is boring, you deploy more often, with smaller changes, and rollbacks become trivial. If deploys are scary, you batch changes and make them scarier.

## 💡 Key Concepts

- **Graceful shutdown:** On `SIGTERM`, stop accepting new connections, finish in-flight requests, then exit. Without this, rolling deploys silently drop requests.
- **Readiness vs. liveness:** Readiness says "send me traffic." Liveness says "restart me." Conflating them causes restart loops during slow startups.
- **Expand/contract migrations:** Make schema changes backward compatible. Add the new column, deploy code that writes both, backfill, switch reads, then drop the old column in a later release.
- **Version overlap:** Assume v(N) and v(N+1) run simultaneously. This applies to APIs, queues, caches, and serialized payloads.
- **Fast rollback:** Zero-downtime includes getting *out* of a bad release. Keep the previous version warm and avoid irreversible migrations.

## 🐍 Python Example

A minimal HTTP server with a readiness endpoint and graceful shutdown. On `SIGTERM` it flips to "not ready" so the load balancer drains it, waits for in-flight work, then exits.

```python
import signal
import threading
import time
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

shutting_down = threading.Event()
in_flight = 0
lock = threading.Lock()

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        global in_flight
        if self.path == "/ready":
            # Fail readiness once draining so the LB stops routing here
            code = 503 if shutting_down.is_set() else 200
            self.send_response(code); self.end_headers()
            return
        with lock:
            in_flight += 1
        try:
            time.sleep(2)  # simulate slow work
            self.send_response(200); self.end_headers()
            self.wfile.write(b"done\n")
        finally:
            with lock:
                in_flight -= 1

server = ThreadingHTTPServer(("0.0.0.0", 8080), Handler)
server.daemon_threads = False  # keep handler threads alive during shutdown

def handle_sigterm(signum, frame):
    print("SIGTERM received: draining")
    shutting_down.set()
    # shutdown() blocks, so run it off the signal handler's thread
    threading.Thread(target=drain_and_stop).start()

def drain_and_stop():
    time.sleep(5)  # give the LB time to notice /ready is failing
    server.shutdown()  # stop accepting new connections
    deadline = time.time() + 25  # stay under the orchestrator's kill timeout
    while in_flight > 0 and time.time() < deadline:
        time.sleep(0.2)
    print(f"Exiting with {in_flight} requests still in flight")

signal.signal(signal.SIGTERM, handle_sigterm)
print("Listening on :8080")
server.serve_forever()
server.server_close()
```

## 🟨 JavaScript Example

A Node.js server doing the same, plus a small helper that tracks open connections so idle keep-alive sockets don't stall shutdown.

```javascript
const http = require("http");

let shuttingDown = false;
const sockets = new Set();

const server = http.createServer((req, res) => {
  if (req.url === "/ready") {
    // Report unready during drain so the LB removes this instance
    res.statusCode = shuttingDown ? 503 : 200;
    return res.end();
  }
  // Ask clients to close keep-alive connections once we're draining
  if (shuttingDown) res.setHeader("Connection", "close");
  setTimeout(() => res.end("done\n"), 2000); // simulate slow work
});

// Track sockets so we can close idle ones during shutdown
server.on("connection", (socket) => {
  sockets.add(socket);
  socket.on("close", () => sockets.delete(socket));
});

function shutdown() {
  if (shuttingDown) return;
  shuttingDown = true;
  console.log("SIGTERM received: draining");

  // Wait for the LB to see the failing readiness probe
  setTimeout(() => {
    server.close(() => {
      console.log("All connections closed, exiting");
      process.exit(0);
    });
    // Node 18.2+: drop idle keep-alive connections immediately
    server.closeIdleConnections();
  }, 5000);

  // Hard stop before the orchestrator sends SIGKILL
  setTimeout(() => {
    console.error("Forcing exit");
    sockets.forEach((s) => s.destroy());
    process.exit(1);
  }, 25000).unref();
}

process.on("SIGTERM", shutdown);
process.on("SIGINT", shutdown);
server.listen(8080, () => console.log("Listening on :8080"));
```

## ⚖️ When To Use / When To Avoid

| Good fit | Poor fit |
|---|---|
| User-facing APIs and web apps with real traffic | Internal tools with a quiet overnight window |
| Teams deploying multiple times per day | Early prototypes where the complexity outweighs the cost |
| Stateless services behind a load balancer | Stateful singletons (some legacy DBs) where overlap is unsafe |
| Systems with SLAs or revenue tied to uptime | Big-bang migrations that can't be made backward compatible |

**Practical advice:** Don't chase perfection on day one. Start with graceful shutdown and readiness probes, which cover about 80% of dropped requests. Then adopt expand/contract migrations. Only after that is canary or blue/green worth the added infrastructure.

## 📚 Further Reading

- [Kubernetes: Performing a Rolling Update](https://kubernetes.io/docs/tutorials/kubernetes-basics/update/update-intro/)
- [Kubernetes: Pod Lifecycle and Termination](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-termination)
- [Node.js `http.Server` API Documentation](https://nodejs.org/api/http.html#class-httpserver)
- [Python `signal` module documentation](https://docs.python.org/3/library/signal.html)
- [Martin Fowler: BlueGreenDeployment](https://martinfowler.com/bliki/BlueGreenDeployment.html)

---
*Auto-generated by [Daily Dev Insights Bot](https://github.com) · Powered by Claude AI*