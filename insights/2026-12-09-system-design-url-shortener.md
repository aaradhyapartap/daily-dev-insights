# 📌 System design: URL shortener
*December 09, 2026 · Daily Dev Insight*

## 🧠 Overview

A URL shortener looks trivial: store a long URL, hand back a short code, redirect when someone visits it. That's why it's a favorite interview question, and also why it's deceptive. The core is a key-value lookup. The interesting engineering lives around it: generating unique codes without collisions, serving redirects at very low latency, and surviving a read-to-write ratio that is often 100:1 or higher.

The central design decision is **how you generate the short code**. You have three realistic options: hash the URL and truncate (simple, but collisions force retry logic), generate random codes (easy, but needs a uniqueness check), or encode a unique counter in base62 (collision-free by construction). My opinion: use the counter approach. A 7-character base62 string gives about 3.5 trillion codes, which is more than enough, and there's no collision handling to get wrong. The tradeoff is that sequential IDs are guessable, so if links must be unlisted, scramble the ID first or add random padding.

The second decision is the read path. Redirects dominate traffic, so put a cache (Redis or a CDN) in front of the database and treat the DB as the source of truth. Use `302` if you need analytics or the ability to change destinations, and `301` only if you're happy for browsers to cache the redirect forever, which means you will never see those clicks again.

## 💡 Key Concepts

- **Base62 encoding of a unique ID**: Convert an auto-increment or distributed ID (Snowflake-style) to `[0-9a-zA-Z]`. Deterministic and collision-free.
- **Read-heavy workload**: Cache hot links aggressively. A small cache covers most traffic because link popularity follows a power law.
- **301 vs 302**: Permanent redirects get cached by browsers and cut load but kill analytics and editability. Default to 302.
- **Abuse and validation**: Validate schemes (only `http`/`https`), block private IP targets, rate limit creation, and check against malware lists. Shorteners are phishing magnets.
- **Idempotency and expiry**: Decide whether the same URL returns the same code, and whether links expire. Both affect schema and storage cost.

## 🐍 Python Example

A minimal in-memory shortener with base62 encoding, URL validation, and an LRU-style cache layer:

```python
import string
from collections import OrderedDict
from urllib.parse import urlparse

ALPHABET = string.digits + string.ascii_lowercase + string.ascii_uppercase
BASE = len(ALPHABET)  # 62

def encode(n: int) -> str:
    """Convert an integer ID to a base62 string."""
    if n == 0:
        return ALPHABET[0]
    chars = []
    while n:
        n, rem = divmod(n, BASE)
        chars.append(ALPHABET[rem])
    return "".join(reversed(chars))

def decode(code: str) -> int:
    """Convert a base62 string back to an integer ID."""
    n = 0
    for ch in code:
        n = n * BASE + ALPHABET.index(ch)
    return n

class Shortener:
    def __init__(self, cache_size=1000):
        self.db = {}                 # id -> url (stands in for a real DB)
        self.reverse = {}            # url -> id (idempotent creates)
        self.counter = 100_000       # start high so codes aren't tiny
        self.cache = OrderedDict()   # simple LRU cache
        self.cache_size = cache_size

    def shorten(self, url: str) -> str:
        parsed = urlparse(url)
        if parsed.scheme not in ("http", "https") or not parsed.netloc:
            raise ValueError("Only valid http(s) URLs are allowed")
        if url in self.reverse:      # same URL -> same code
            return encode(self.reverse[url])
        self.counter += 1
        self.db[self.counter] = url
        self.reverse[url] = self.counter
        return encode(self.counter)

    def resolve(self, code: str) -> str | None:
        if code in self.cache:       # cache hit: refresh recency
            self.cache.move_to_end(code)
            return self.cache[code]
        url = self.db.get(decode(code))  # cache miss: hit the "DB"
        if url:
            self.cache[code] = url
            if len(self.cache) > self.cache_size:
                self.cache.popitem(last=False)  # evict least recent
        return url

if __name__ == "__main__":
    s = Shortener()
    code = s.shorten("https://example.com/some/very/long/path?x=1")
    print(code, "->", s.resolve(code))
```

## 🟨 JavaScript Example

A tiny Node.js HTTP server (no dependencies) that creates and redirects links:

```javascript
const http = require("http");

const ALPHABET = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ";
const store = new Map(); // code -> { url, hits }
let counter = 100000;

// Encode an integer as base62
function encode(n) {
  let out = "";
  do {
    out = ALPHABET[n % 62] + out;
    n = Math.floor(n / 62);
  } while (n > 0);
  return out;
}

// Reject anything that isn't a plain http(s) URL
function isValidUrl(value) {
  try {
    const u = new URL(value);
    return u.protocol === "http:" || u.protocol === "https:";
  } catch {
    return false;
  }
}

const server = http.createServer((req, res) => {
  // POST /shorten with JSON body {"url": "..."}
  if (req.method === "POST" && req.url === "/shorten") {
    let body = "";
    req.on("data", (chunk) => (body += chunk));
    req.on("end", () => {
      let url;
      try { url = JSON.parse(body).url; } catch { /* handled below */ }
      if (!isValidUrl(url)) {
        res.writeHead(400, { "Content-Type": "application/json" });
        return res.end(JSON.stringify({ error: "Invalid URL" }));
      }
      const code = encode(++counter);
      store.set(code, { url, hits: 0 });
      res.writeHead(201, { "Content-Type": "application/json" });
      res.end(JSON.stringify({ code, short: `http://localhost:3000/${code}` }));
    });
    return;
  }

  // GET /:code -> 302 redirect, counting hits for analytics
  const code = req.url.slice(1);
  const entry = store.get(code);
  if (req.method === "GET" && entry) {
    entry.hits++;
    res.writeHead(302, { Location: entry.url });
    return res.end();
  }
  res.writeHead(404);
  res.end("Not found");
});

server.listen(3000, () => console.log("Listening on :3000"));
```

Try it: `curl -X POST localhost:3000/shorten -d '{"url":"https://example.com"}'`

## ⚖️ When To Use / When To Avoid

| Good fit | Poor fit |
|---|---|
| Sharing links in SMS, print, or QR codes | Links that must never break if your service dies |
| Click analytics and campaign tracking | Security-sensitive contexts where users need to see the destination |
| Branded, memorable links on your own domain | Tiny internal tools where a plain redirect rule suffices |
| Central control to update or revoke destinations | Public open-create endpoints with no abuse protection |

**Practical advice:** Start with a single Postgres table and a Redis cache. Don't reach for sharding or Cassandra until you've measured. One well-indexed relational database handles tens of thousands of redirects per second behind a cache. Also, own your domain: link rot from a dead third-party shortener is real.

## 📚 Further Reading

- [MDN: HTTP redirections](https://developer.mozilla.org/en-US/docs/Web/HTTP/Redirections), covers 301, 302, 307, and 308 semantics
- [Redis Documentation: Caching patterns and eviction policies](https://redis.io/docs/latest/develop/use/client-side-caching/)
- [Python docs: urllib.parse](https://docs.python.org/3/library/urllib.parse.html), for safe URL validation
- [Node.js docs: HTTP module](https://nodejs.org/api/http.html)
- [Designing Data-Intensive Applications (O'Reilly)](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/), the best deep dive on partitioning and replication

---
*Auto-generated by [Daily Dev Insights Bot](https://github.com) · Powered by Claude AI*