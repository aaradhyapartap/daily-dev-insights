# 📌 Microservices communication patterns
*December 25, 2026 · Daily Dev Insight*

## 🧠 Overview

Splitting a system into services doesn't remove complexity. It moves it onto the network. Every function call that used to be in-process becomes a remote call that can be slow, fail, or arrive twice. Choosing how your services talk to each other is arguably the most consequential decision in a microservices architecture, more than the language or framework you pick.

The two broad families are **synchronous** (request/response over HTTP or gRPC) and **asynchronous** (messages or events over a broker like Kafka, RabbitMQ, or SQS). Synchronous calls are simple to reason about and give immediate answers, but they couple services in time: if the downstream service is down, so are you. Asynchronous messaging decouples services and absorbs traffic spikes, but you pay with eventual consistency, harder debugging, and the need to think about ordering and duplicates.

My opinionated take: default to synchronous for **queries** (the caller needs the answer now) and asynchronous for **commands and facts** ("order placed" is something that happened, and anyone who cares can react). Most mature systems end up hybrid. The mistake is building long synchronous call chains (A → B → C → D), which multiply latency and compound failure probability.

## 💡 Key Concepts

- **Temporal coupling:** Sync calls require both sides to be up at the same time. Async via a broker removes that requirement.
- **Timeouts, retries, and circuit breakers:** Every remote call needs a timeout. Retries need backoff and jitter. Circuit breakers stop you from hammering a dying service.
- **Idempotency:** Networks and brokers deliver "at least once." Consumers must handle duplicates safely, usually with an idempotency key.
- **Events vs. commands:** An event states a fact (`OrderPlaced`) and has many possible listeners. A command (`ChargeCard`) targets one handler. Mixing them up leads to tangled designs.
- **Sagas over distributed transactions:** Don't use two-phase commit across services. Use a sequence of local transactions with compensating actions.

## 🐍 Python Example

A resilient synchronous client with timeouts, exponential backoff with jitter, and a simple circuit breaker (`pip install requests`).

```python
import random
import time
import requests

class CircuitOpen(Exception):
    pass

class ResilientClient:
    def __init__(self, base_url, max_failures=3, reset_after=10):
        self.base_url = base_url
        self.max_failures = max_failures
        self.reset_after = reset_after
        self.failures = 0
        self.opened_at = None

    def _check_circuit(self):
        if self.opened_at:
            if time.time() - self.opened_at < self.reset_after:
                raise CircuitOpen("Circuit open, failing fast")
            self.opened_at = None  # half-open: allow one trial request
            self.failures = 0

    def get(self, path, retries=3):
        self._check_circuit()
        for attempt in range(retries):
            try:
                # Always set a timeout: (connect, read) in seconds
                resp = requests.get(self.base_url + path, timeout=(1, 2))
                resp.raise_for_status()
                self.failures = 0
                return resp.json()
            except requests.RequestException as exc:
                self.failures += 1
                if self.failures >= self.max_failures:
                    self.opened_at = time.time()
                    raise CircuitOpen("Too many failures") from exc
                # Exponential backoff with jitter avoids retry storms
                delay = (2 ** attempt) * 0.2 + random.uniform(0, 0.1)
                print(f"Attempt {attempt + 1} failed: {exc}. Retrying in {delay:.2f}s")
                time.sleep(delay)
        raise RuntimeError("Request failed after retries")

if __name__ == "__main__":
    client = ResilientClient("https://httpbin.org")
    try:
        print(client.get("/json"))
    except (CircuitOpen, RuntimeError) as e:
        print("Falling back to cached data:", e)
```

## 🟨 JavaScript Example

An idempotent event consumer using Node's built-in `EventEmitter` as a stand-in for a broker. The same logic applies to Kafka or RabbitMQ.

```javascript
const { EventEmitter } = require("node:events");
const { randomUUID } = require("node:crypto");

const bus = new EventEmitter(); // stand-in for a real message broker

// Consumer state: in production, use Redis or a DB table with a unique key
const processed = new Set();
const inventory = { "sku-123": 5 };

bus.on("OrderPlaced", (event) => {
  // Idempotency check: brokers deliver at-least-once, so duplicates happen
  if (processed.has(event.id)) {
    console.log(`Skipping duplicate event ${event.id}`);
    return;
  }

  try {
    if (inventory[event.sku] < event.qty) {
      throw new Error("Insufficient stock");
    }
    inventory[event.sku] -= event.qty;
    processed.add(event.id); // mark done only after success
    console.log(`Reserved ${event.qty} of ${event.sku}. Remaining: ${inventory[event.sku]}`);
    bus.emit("StockReserved", { id: randomUUID(), orderId: event.orderId });
  } catch (err) {
    // Publish a failure fact so the order service can compensate (saga pattern)
    bus.emit("StockReservationFailed", { orderId: event.orderId, reason: err.message });
  }
});

bus.on("StockReserved", (e) => console.log("Order service: confirm order", e.orderId));
bus.on("StockReservationFailed", (e) => console.log("Order service: cancel order", e.orderId, e.reason));

// Simulate a duplicate delivery of the same event
const event = { id: randomUUID(), orderId: "o-1", sku: "sku-123", qty: 2 };
bus.emit("OrderPlaced", event);
bus.emit("OrderPlaced", event); // duplicate, safely ignored
```

## ⚖️ When To Use / When To Avoid

| Pattern | Good fit | Bad fit |
|---|---|---|
| **REST/gRPC (sync)** | Queries, simple workflows, user-facing reads needing instant answers | Long call chains, work that can be deferred |
| **Message queue (async)** | Background jobs, load leveling, work needing guaranteed delivery | Flows needing an immediate response |
| **Event streaming (Kafka)** | Audit logs, analytics, many independent consumers, replayability | Small systems where operating a cluster costs more than it gives |
| **Saga** | Multi-service business workflows | Simple cases where one service and one database would do |

**Rule of thumb:** If you find yourself building a distributed transaction, ask whether those two services should really be one.

## 📚 Further Reading

- [Microservices.io: Communication Style Patterns](https://microservices.io/patterns/communication-style/messaging.html), Chris Richardson's pattern catalog
- [Martin Fowler: Microservices](https://martinfowler.com/articles/microservices.html), the foundational article on the architecture
- [gRPC Documentation](https://grpc.io/docs/), guides for building efficient RPC between services
- [Apache Kafka Documentation](https://kafka.apache.org/documentation/), concepts behind event streaming
- [Microsoft Azure: Circuit Breaker Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker), a practical resilience guide

---
*Auto-generated by [Daily Dev Insights Bot](https://github.com) · Powered by Claude AI*