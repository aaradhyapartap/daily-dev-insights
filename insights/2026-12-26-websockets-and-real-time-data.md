# 📌 WebSockets and real-time data
*December 26, 2026 · Daily Dev Insight*

## 🧠 Overview

A WebSocket is a single long-lived TCP connection that starts life as an HTTP request, then "upgrades" into a full-duplex channel. Either side can send messages at any time, with no request/response ceremony and only a few bytes of framing overhead. That's the whole trick. It's not magic, and it's not faster in raw bandwidth terms. It just removes the latency and overhead of re-establishing context for every update.

The real insight is that WebSockets trade *simplicity* for *immediacy*. HTTP is stateless, cache-friendly, and trivially load-balanced. A WebSocket is a stateful connection pinned to a specific server process. Once you have 50,000 of them open, you inherit problems that REST never gave you: heartbeats, backpressure, reconnection storms, sticky routing, and fan-out across multiple nodes. The protocol is easy. Operating it is the job.

My opinionated take: start with the simplest thing that meets your latency needs. If updates flow only server → client (dashboards, notifications, live scores), Server-Sent Events are often a better fit. Reach for WebSockets when you truly need bidirectional, low-latency traffic: chat, collaborative editing, multiplayer games, trading UIs.

## 💡 Key Concepts

- **The upgrade handshake:** A normal HTTP `GET` with `Upgrade: websocket` switches protocols. Because it begins as HTTP, it passes through most proxies and can reuse your existing auth (cookies, tokens in the query or first message).
- **Heartbeats are mandatory:** Idle connections get silently killed by NATs and load balancers. Use ping/pong frames and drop clients that don't answer.
- **Backpressure matters:** A slow client can make your server buffer messages until memory runs out. Bound your queues and drop or disconnect laggards.
- **Reconnection is a feature you must build:** Clients should use exponential backoff with jitter, and servers should support resuming from a last-seen message ID.
- **Scaling requires a pub/sub backbone:** Connections live on individual nodes, so use Redis, NATS, or Kafka to broadcast across them.

## 🐍 Python Example

A broadcast server using the `websockets` library (`pip install websockets`, version 12 or later), with named rooms and a JSON protocol.

```python
import asyncio
import json
from collections import defaultdict

import websockets

# room name -> set of connected sockets
rooms: dict[str, set] = defaultdict(set)

async def broadcast(room: str, payload: dict, sender=None):
    message = json.dumps(payload)
    # Snapshot the set so disconnects during iteration don't break us
    targets = [ws for ws in rooms[room] if ws is not sender]
    # return_exceptions=True: one dead client shouldn't kill the broadcast
    await asyncio.gather(*(ws.send(message) for ws in targets),
                         return_exceptions=True)

async def handler(ws):
    room = None
    try:
        async for raw in ws:
            try:
                msg = json.loads(raw)
            except json.JSONDecodeError:
                await ws.send(json.dumps({"error": "invalid JSON"}))
                continue

            if msg.get("type") == "join":
                room = str(msg.get("room", "lobby"))[:64]  # validate input!
                rooms[room].add(ws)
                await broadcast(room, {"type": "joined", "count": len(rooms[room])})
            elif msg.get("type") == "chat" and room:
                await broadcast(room, {"type": "chat", "text": msg.get("text", "")[:500]},
                                sender=ws)
    finally:
        # Always clean up, whether the client left politely or crashed
        if room:
            rooms[room].discard(ws)
            await broadcast(room, {"type": "left", "count": len(rooms[room])})

async def main():
    # ping_interval/timeout give us built-in heartbeats
    async with websockets.serve(handler, "localhost", 8765,
                                ping_interval=20, ping_timeout=10,
                                max_size=2**16):
        print("Listening on ws://localhost:8765")
        await asyncio.Future()  # run forever

if __name__ == "__main__":
    asyncio.run(main())
```

## 🟨 JavaScript Example

A resilient client for Node 22+, which has a built-in global `WebSocket`. It includes reconnection with exponential backoff and jitter, plus a message queue.

```javascript
// Run with: node client.js (Node 22+ has a global WebSocket)
class ReconnectingSocket {
  constructor(url, onMessage) {
    this.url = url;
    this.onMessage = onMessage;
    this.attempt = 0;
    this.queue = []; // messages sent while offline
    this.connect();
  }

  connect() {
    this.ws = new WebSocket(this.url);

    this.ws.addEventListener("open", () => {
      console.log("connected");
      this.attempt = 0; // reset backoff on success
      this.queue.splice(0).forEach((m) => this.ws.send(m)); // flush
    });

    this.ws.addEventListener("message", (event) => {
      try {
        this.onMessage(JSON.parse(event.data));
      } catch {
        console.warn("bad message", event.data);
      }
    });

    this.ws.addEventListener("close", () => this.scheduleReconnect());
    this.ws.addEventListener("error", () => this.ws.close());
  }

  scheduleReconnect() {
    // Exponential backoff capped at 30s, with full jitter to avoid
    // thundering herds when a server restarts
    const cap = Math.min(30_000, 500 * 2 ** this.attempt++);
    const delay = Math.random() * cap;
    console.log(`reconnecting in ${Math.round(delay)}ms`);
    setTimeout(() => this.connect(), delay);
  }

  send(obj) {
    const data = JSON.stringify(obj);
    if (this.ws.readyState === WebSocket.OPEN) this.ws.send(data);
    else this.queue.push(data);
  }
}

const sock = new ReconnectingSocket("ws://localhost:8765", (m) => console.log("<-", m));
sock.send({ type: "join", room: "dev" });
setInterval(() => sock.send({ type: "chat", text: `ping ${Date.now()}` }), 5000);
```

## ⚖️ When To Use / When To Avoid

| Good fit | Poor fit |
|---|---|
| Chat, collaborative editing, multiplayer games | Occasional updates (polling every 30s is fine) |
| Live trading or telemetry with bidirectional control | One-way server pushes (use SSE) |
| Sub-second latency requirements | Heavily cached, CDN-served content |
| Many small, frequent messages | Large file transfers (use HTTP) |
| Presence and typing indicators | Environments with hostile proxies and no fallback |

**Rule of thumb:** If you can't explain how you'll handle reconnection, auth expiry, and multi-node fan-out, you're not ready to ship WebSockets to production yet.

## 📚 Further Reading

- [MDN: WebSockets API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API), the browser API and guides for writing clients
- [RFC 6455: The WebSocket Protocol](https://datatracker.ietf.org/doc/html/rfc6455), the spec, surprisingly readable
- [websockets for Python documentation](https://websockets.readthedocs.io/), covers asyncio servers, keepalive, and backpressure
- [MDN: Server-Sent Events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events), the simpler alternative for one-way streams
- [Node.js WebSocket documentation](https://nodejs.org/docs/latest/api/globals.html#websocket), the built-in client in modern Node

---
*Auto-generated by [Daily Dev Insights Bot](https://github.com) · Powered by Claude AI*