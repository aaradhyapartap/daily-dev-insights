# 📌 Design patterns: Observer and Publisher/Subscriber
*December 20, 2026 · Daily Dev Insight*

## 🧠 Overview

The Observer pattern lets one object (the *subject*) notify a list of dependents (*observers*) when its state changes, without knowing anything concrete about them. It's the backbone of UI event handling, reactive state, and model/view separation. The subject holds direct references to its observers and calls them synchronously. It's simple, fast, and easy to reason about.

Publisher/Subscriber (pub/sub) takes the same idea and puts a **broker** in the middle. Publishers emit messages to a named topic or channel, and subscribers register interest in topics. Neither side knows the other exists. That extra indirection buys you decoupling in *space* (no direct references), often in *time* (queues, retries), and across processes (Redis, Kafka, NATS). The cost is that control flow becomes harder to trace.

Most teams conflate the two, and that causes real bugs. If you call something "pub/sub" but it's an in-process list of callbacks, you'll assume delivery guarantees, ordering, and isolation that don't exist. My rule of thumb: Observer is a *language-level* pattern about object relationships; pub/sub is an *architectural* pattern about message flow. Choose deliberately.

## 💡 Key Concepts

- **Observer = direct, usually synchronous.** The subject knows its observers' interface. A slow or throwing observer can break the caller.
- **Pub/Sub = indirect via a broker.** Topics, filtering, and often async delivery. Publishers and subscribers are fully decoupled.
- **Lifecycle management is the #1 pitfall.** Forgotten unsubscribes cause memory leaks and ghost callbacks. Always return an unsubscribe handle.
- **Error isolation matters.** One bad subscriber shouldn't prevent others from receiving the event.
- **Delivery semantics are a design decision.** At-most-once, at-least-once, ordering, and backpressure all need explicit answers once you leave a single process.

## 🐍 Python Example

A classic Observer: a stock ticker notifying listeners, with error isolation and unsubscribe support.

```python
from typing import Callable, List


class Ticker:
    """Subject: holds a price and notifies observers on change."""

    def __init__(self, symbol: str, price: float):
        self.symbol = symbol
        self._price = price
        self._observers: List[Callable[[str, float, float], None]] = []

    def subscribe(self, fn):
        self._observers.append(fn)
        # Return an unsubscribe handle to avoid leaks
        return lambda: self._observers.remove(fn)

    @property
    def price(self):
        return self._price

    @price.setter
    def price(self, new_price: float):
        old, self._price = self._price, new_price
        if old != new_price:
            self._notify(old, new_price)

    def _notify(self, old, new):
        # Iterate over a copy so observers can unsubscribe mid-notify
        for fn in list(self._observers):
            try:
                fn(self.symbol, old, new)
            except Exception as exc:  # isolate failures
                print(f"[warn] observer {fn.__name__} failed: {exc}")


def log_change(symbol, old, new):
    print(f"{symbol}: {old:.2f} -> {new:.2f}")


def alert_on_drop(symbol, old, new):
    if new < old * 0.95:
        print(f"ALERT: {symbol} dropped more than 5%!")


def buggy(symbol, old, new):
    raise RuntimeError("boom")


if __name__ == "__main__":
    t = Ticker("ACME", 100.0)
    t.subscribe(log_change)
    t.subscribe(buggy)
    unsub = t.subscribe(alert_on_drop)

    t.price = 101.5
    t.price = 92.0   # triggers alert
    unsub()          # alert no longer fires
    t.price = 80.0
```

## 🟨 JavaScript Example

A small in-process pub/sub broker with topics, wildcard support, and async delivery.

```javascript
class EventBus {
  #topics = new Map(); // topic -> Set<handler>

  subscribe(topic, handler) {
    if (!this.#topics.has(topic)) this.#topics.set(topic, new Set());
    this.#topics.get(topic).add(handler);
    // Return unsubscribe function
    return () => this.#topics.get(topic)?.delete(handler);
  }

  publish(topic, payload) {
    // Deliver to exact-match and wildcard ("*") subscribers
    const handlers = [
      ...(this.#topics.get(topic) ?? []),
      ...(this.#topics.get("*") ?? []),
    ];
    for (const handler of handlers) {
      // queueMicrotask decouples publisher from slow/throwing subscribers
      queueMicrotask(async () => {
        try {
          await handler(payload, topic);
        } catch (err) {
          console.error(`[bus] handler failed on "${topic}":`, err.message);
        }
      });
    }
    return handlers.length;
  }
}

const bus = new EventBus();

bus.subscribe("order.created", (order) =>
  console.log(`Email receipt for order #${order.id}`)
);
const offInventory = bus.subscribe("order.created", async (order) => {
  await new Promise((r) => setTimeout(r, 50));
  console.log(`Inventory reserved for ${order.items.length} item(s)`);
});
bus.subscribe("*", (_, topic) => console.log(`[audit] ${topic}`));
bus.subscribe("order.created", () => {
  throw new Error("analytics down");
});

console.log("Delivered to", bus.publish("order.created", { id: 42, items: ["a", "b"] }));
offInventory();
bus.publish("order.created", { id: 43, items: ["c"] });
```

## ⚖️ When To Use / When To Avoid

| Good fit | Bad fit |
|---|---|
| UI updates reacting to model changes | Flows that need a clear, traceable call order |
| Cross-cutting side effects (audit, metrics, email) | Request/response logic needing a return value |
| Decoupling modules or teams | Small apps where a direct function call is clearer |
| Fan-out to many independent consumers | Critical operations needing transactional guarantees |
| Cross-service events via a real broker | Tight loops where notification overhead matters |

**My opinion:** start with plain function calls. Introduce Observer when you notice a class calling three unrelated things after every change. Introduce a broker only when you need process or team boundaries. Event-driven spaghetti is harder to debug than any monolith.

## 📚 Further Reading

- [MDN: EventTarget and the DOM event model](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget)
- [Node.js Docs: Events module (EventEmitter)](https://nodejs.org/api/events.html)
- [Python Docs: asyncio Queues for producer/consumer patterns](https://docs.python.org/3/library/asyncio-queue.html)
- [Refactoring Guru: Observer Pattern](https://refactoring.guru/design-patterns/observer)
- [Microsoft Azure Architecture: Publisher-Subscriber Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/publisher-subscriber)

---
*Auto-generated by [Daily Dev Insights Bot](https://github.com) · Powered by Claude AI*