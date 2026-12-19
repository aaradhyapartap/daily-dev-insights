# 📌 Docker containerization best practices
*December 19, 2026 · Daily Dev Insight*

## 🧠 Overview

Docker's real value isn't "it works on my machine." It's that a container image is an immutable, versioned artifact you can promote from CI to staging to production without changing a byte. Most Docker pain comes from forgetting that. Teams treat containers like lightweight VMs, SSH into them, patch them in place, and bake secrets into layers. Then they wonder why builds are slow, images are 1.8 GB, and a CVE scanner lights up like a Christmas tree.

Good containerization comes down to three habits. Keep images small and deterministic: multi-stage builds, pinned base images, and a sensible layer order. Run containers as unprivileged, disposable processes: non-root users, read-only filesystems where possible, and one concern per container. Make them observable and well-behaved: log to stdout, handle `SIGTERM`, and expose health checks so orchestrators can make good decisions.

Be opinionated here: if your container can't be killed and restarted at any moment without data loss or user-visible errors, the problem isn't Docker, it's the app's lifecycle. Fix that first. The best Dockerfile in the world can't rescue a service that ignores shutdown signals.

## 💡 Key Concepts

- **Layer caching is your build speed.** Copy dependency manifests first, install, then copy source. Source changes constantly; dependencies rarely do.
- **Multi-stage builds separate build from runtime.** Compilers, dev headers, and test tooling belong in a builder stage, not in what you ship.
- **Never run as root.** Create a dedicated user. It costs two lines and neutralizes a whole class of escape and privilege issues.
- **Pin and scan.** Use specific tags (or digests) such as `python:3.12-slim`, never `latest`. Scan in CI with tools like Trivy or Grype.
- **PID 1 matters.** Your process receives `SIGTERM` directly. If it doesn't handle it, you get 10-second hangs and killed requests on every deploy.

## 🐍 Python Example

A small service with a health endpoint and graceful shutdown, which is exactly what a well-behaved container needs. It uses only the standard library.

```python
import json
import signal
import sys
import threading
from http.server import BaseHTTPRequestHandler, HTTPServer

# Flag flipped during shutdown so health checks can fail fast
shutting_down = threading.Event()

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/healthz":
            # Return 503 while draining so the orchestrator stops routing to us
            status = 503 if shutting_down.is_set() else 200
            body = {"status": "draining" if status == 503 else "ok"}
        else:
            status, body = 200, {"message": "hello from a container"}
        payload = json.dumps(body).encode()
        self.send_response(status)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(payload)))
        self.end_headers()
        self.wfile.write(payload)

    def log_message(self, fmt, *args):
        # Log to stdout so Docker's logging driver captures it
        print(fmt % args, flush=True)

def main():
    server = HTTPServer(("0.0.0.0", 8000), Handler)

    def handle_sigterm(signum, frame):
        print("SIGTERM received, shutting down...", flush=True)
        shutting_down.set()
        # shutdown() blocks, so run it in a separate thread
        threading.Thread(target=server.shutdown).start()

    signal.signal(signal.SIGTERM, handle_sigterm)
    signal.signal(signal.SIGINT, handle_sigterm)

    print("Listening on :8000", flush=True)
    server.serve_forever()
    server.server_close()
    print("Clean exit", flush=True)
    sys.exit(0)

if __name__ == "__main__":
    main()
```

Pair it with `CMD ["python", "-u", "app.py"]` (exec form, so Python is PID 1 and receives signals).

## 🟨 JavaScript Example

The same idea in Node.js, with connection draining and a forced-exit timeout as a safety net.

```javascript
const http = require("http");

let shuttingDown = false;
const connections = new Set();

const server = http.createServer((req, res) => {
  if (req.url === "/healthz") {
    // Fail health checks while draining
    res.writeHead(shuttingDown ? 503 : 200, { "Content-Type": "application/json" });
    return res.end(JSON.stringify({ status: shuttingDown ? "draining" : "ok" }));
  }
  res.writeHead(200, { "Content-Type": "application/json" });
  res.end(JSON.stringify({ message: "hello from a container", pid: process.pid }));
});

// Track sockets so we can close idle keep-alive connections on shutdown
server.on("connection", (socket) => {
  connections.add(socket);
  socket.on("close", () => connections.delete(socket));
});

function shutdown(signal) {
  if (shuttingDown) return;
  shuttingDown = true;
  console.log(`${signal} received, draining...`);

  // Stop accepting new connections; callback fires when existing ones finish
  server.close(() => {
    console.log("Clean exit");
    process.exit(0);
  });

  // Drop idle keep-alive connections so close() can complete
  server.closeIdleConnections();

  // Safety net: exit before Docker's default 10s SIGKILL
  setTimeout(() => {
    console.error("Forced exit after timeout");
    connections.forEach((s) => s.destroy());
    process.exit(1);
  }, 8000).unref();
}

process.on("SIGTERM", () => shutdown("SIGTERM"));
process.on("SIGINT", () => shutdown("SIGINT"));

server.listen(3000, "0.0.0.0", () => console.log("Listening on :3000"));
```

Use `CMD ["node", "server.js"]`, not `npm start`. npm swallows signals.

## ⚖️ When To Use / When To Avoid

| Good fit | Poor fit |
|---|---|
| Stateless web services and APIs | Databases with heavy local disk needs, unless you have solid volume and backup practices |
| CI/CD build and test environments | GUI desktop apps |
| Reproducible dev environments | Workloads needing kernel modules or deep host access |
| Microservices with independent release cycles | Tiny scripts where a venv or a single binary is simpler |
| Workloads moving across clouds or clusters | Teams without anyone owning image patching and scanning |

**Rule of thumb:** if you'd happily deploy it as a single artifact, containerize it. If you'd need to "tweak the server" afterward, rethink the design.

## 📚 Further Reading

- [Dockerfile best practices (Docker Docs)](https://docs.docker.com/build/building/best-practices/)
- [Multi-stage builds (Docker Docs)](https://docs.docker.com/build/building/multi-stage/)
- [OWASP Docker Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html)
- [Node.js Docker best practices (GitHub)](https://github.com/nodejs/docker-node/blob/main/docs/BestPractices.md)
- [Python `signal` module (docs.python.org)](https://docs.python.org/3/library/signal.html)

---
*Auto-generated by [Daily Dev Insights Bot](https://github.com) · Powered by Claude AI*