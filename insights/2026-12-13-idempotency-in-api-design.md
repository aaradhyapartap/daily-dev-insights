# 📌 Idempotency in API design
*December 13, 2026 · Daily Dev Insight*

## 🧠 Overview

An operation is idempotent if performing it once has the same effect as performing it many times. `PUT /users/42 {"name": "Ada"}` is idempotent: run it ten times and you still have one user named Ada. `POST /charges` is not: run it ten times and you may have emptied someone's bank account.

This matters because networks lie. A client sends a request, the connection drops, and it has no idea whether the server processed it. The only safe responses are "give up" (data loss) or "retry" (duplicates). Idempotency makes retrying safe, which is why it underpins reliable payments, order systems, and any distributed workflow. Retries aren't an edge case, either. Load balancers, SDKs, mobile clients, and message queues all retry on your behalf, whether you asked them to or not.

The practical pattern is the **idempotency key**: the client generates a unique token per logical operation and sends it in a header. The server stores the result under that key and replays it on duplicates. Stripe popularized this, and I'd argue any non-idempotent endpoint that creates money, inventory, or irreversible side effects should support it by default.

## 💡 Key Concepts

- **HTTP semantics help, but don't save you.** GET, PUT, DELETE are idempotent by spec; POST and PATCH are not. The spec is a promise *you* must keep in your implementation.
- **Keys belong to the client.** Generate a UUID per user intent (not per HTTP attempt), and reuse it across retries.
- **Bind the key to the request payload.** If the same key arrives with a different body, return `422`/`409`. Silently replaying the wrong response hides bugs.
- **Handle concurrency.** Two simultaneous requests with the same key must not both execute. Use an atomic insert or lock, and return `409` for in-flight duplicates.
- **Keys expire.** Keep them 24 hours to a few days; unbounded storage is a cost you'll regret.

## 🐍 Python Example

A minimal Flask endpoint using SQLite's unique constraint as the atomic guard. Install with `pip install flask`.

```python
import hashlib, json, sqlite3
from flask import Flask, request, jsonify

app = Flask(__name__)
db = sqlite3.connect(":memory:", check_same_thread=False, isolation_level=None)
db.execute("CREATE TABLE idem (key TEXT PRIMARY KEY, req_hash TEXT, status INT, body TEXT)")
db.execute("CREATE TABLE payments (id INTEGER PRIMARY KEY AUTOINCREMENT, amount INT)")

@app.post("/payments")
def create_payment():
    key = request.headers.get("Idempotency-Key")
    if not key:
        return jsonify(error="Idempotency-Key header required"), 400

    payload = request.get_json(force=True)
    # Hash the body so we can detect key reuse with different data
    req_hash = hashlib.sha256(json.dumps(payload, sort_keys=True).encode()).hexdigest()

    try:
        # Atomic claim: only one concurrent request can insert this key
        db.execute("INSERT INTO idem (key, req_hash) VALUES (?, ?)", (key, req_hash))
    except sqlite3.IntegrityError:
        stored_hash, status, body = db.execute(
            "SELECT req_hash, status, body FROM idem WHERE key = ?", (key,)).fetchone()
        if stored_hash != req_hash:
            return jsonify(error="Key reused with different payload"), 422
        if status is None:  # first request still processing
            return jsonify(error="Request in progress"), 409
        return app.response_class(body, status=status, mimetype="application/json")

    # First time we've seen this key: do the real work
    cur = db.execute("INSERT INTO payments (amount) VALUES (?)", (payload["amount"],))
    body = json.dumps({"payment_id": cur.lastrowid, "amount": payload["amount"]})

    # Save the response so retries get exactly the same answer
    db.execute("UPDATE idem SET status = 201, body = ? WHERE key = ?", (body, key))
    return app.response_class(body, status=201, mimetype="application/json")

if __name__ == "__main__":
    app.run(port=5000)
```

In production, put the payment insert and the key update in one transaction, or you can leave a key stuck "in progress" after a crash.

## 🟨 JavaScript Example

A client-side retry helper (Node 18+) that reuses one key across attempts, with exponential backoff.

```javascript
import { randomUUID } from "node:crypto";

const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

async function postWithRetry(url, body, { retries = 4, baseDelay = 200 } = {}) {
  // One key per logical operation, reused for every retry
  const idempotencyKey = randomUUID();

  for (let attempt = 0; attempt <= retries; attempt++) {
    try {
      const res = await fetch(url, {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
          "Idempotency-Key": idempotencyKey,
        },
        body: JSON.stringify(body),
      });

      // Success or a client error: retrying won't change the outcome
      if (res.ok || (res.status >= 400 && res.status < 500 && res.status !== 409)) {
        return { status: res.status, data: await res.json() };
      }
      // 409 (in progress) and 5xx fall through to retry
      console.warn(`Attempt ${attempt + 1} got ${res.status}, retrying...`);
    } catch (err) {
      // Network failure: the request may or may not have been processed.
      // That's exactly the case the idempotency key protects us from.
      console.warn(`Attempt ${attempt + 1} failed: ${err.message}`);
    }

    // Exponential backoff with jitter to avoid thundering herds
    const delay = baseDelay * 2 ** attempt * (0.5 + Math.random());
    await sleep(delay);
  }
  throw new Error(`Request failed after ${retries + 1} attempts`);
}

// Usage
postWithRetry("http://localhost:5000/payments", { amount: 4200 })
  .then((r) => console.log(r))
  .catch(console.error);
```

## ⚖️ When To Use / When To Avoid

| Good fit | Poor fit |
|---|---|
| Payments, transfers, refunds | Read-only GETs (already idempotent) |
| Order or booking creation | Naturally idempotent PUTs with full-state replacement |
| Webhook and queue consumers (at-least-once delivery) | High-volume telemetry where duplicates are harmless |
| Any POST triggering emails, shipments, or external calls | Ultra-low-latency paths where a key lookup is too costly |

**My opinion:** make the header *required* on money-moving endpoints. Optional idempotency means clients skip it, and you find out during an incident.

## 📚 Further Reading

- [IETF RFC 9110: HTTP Semantics, Idempotent Methods](https://www.rfc-editor.org/rfc/rfc9110#name-idempotent-methods)
- [IETF Draft: The Idempotency-Key HTTP Header Field](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/)
- [Stripe API Docs: Idempotent Requests](https://docs.stripe.com/api/idempotent_requests)
- [MDN Web Docs: Idempotent](https://developer.mozilla.org/en-US/docs/Glossary/Idempotent)
- [AWS Builders' Library: Making Retries Safe with Idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)

---
*Auto-generated by [Daily Dev Insights Bot](https://github.com) · Powered by Claude AI*