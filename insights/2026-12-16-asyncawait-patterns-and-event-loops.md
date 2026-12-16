# 📌 Async/Await patterns and event loops
*December 16, 2026 · Daily Dev Insight*

## 🧠 Overview

Async/await is syntactic sugar over a simple idea: **a single thread can juggle many tasks if they spend most of their time waiting.** When your code awaits a network call, a disk read, or a database query, it hands control back to the event loop, which runs something else until the result is ready. No thread per request, no lock gymnastics, and far less memory overhead.

The catch is that async is *cooperative*. The event loop can only switch tasks at an `await` point. If you run a 300ms CPU-bound loop or call a blocking library like `requests` or `fs.readFileSync`, every other task stalls. Most "async is slow" complaints are really "I blocked the loop" bugs.

The second trap is that `await` makes code *look* sequential, so people write sequential code. Awaiting three independent calls one after another gives you zero concurrency. The real wins come from deliberately structuring work: fan out with `gather` or `Promise.all`, bound concurrency so you don't DDoS your own database, and always plan for timeouts and cancellation.

## 💡 Key Concepts

- **The event loop is a scheduler, not a thread pool.** It runs one task at a time and switches only at `await`. Blocking code freezes everything.
- **Concurrency ≠ parallelism.** Async overlaps *waiting*. For CPU-bound work, use processes, worker threads, or a native extension.
- **Fan out, then join.** Start independent operations together (`asyncio.gather`, `Promise.all`) instead of awaiting them one by one.
- **Bound your concurrency.** Unlimited fan-out against an API or database is a self-inflicted outage. Use semaphores or pools.
- **Timeouts and cancellation are not optional.** Every network call needs a deadline, and tasks need a clear owner who handles their failures.

## 🐍 Python Example

```python
import asyncio
import random
import time

MAX_CONCURRENCY = 5  # Bound concurrent "requests"
TIMEOUT_SECONDS = 1.0

async def fetch(item_id: int, sem: asyncio.Semaphore) -> dict:
    # The semaphore caps how many fetches run at once
    async with sem:
        delay = random.uniform(0.1, 1.5)  # Simulate variable latency
        await asyncio.sleep(delay)        # Stand-in for a real HTTP call
        return {"id": item_id, "latency": round(delay, 2)}

async def fetch_with_timeout(item_id: int, sem: asyncio.Semaphore) -> dict:
    try:
        # Enforce a per-call deadline so one slow call can't hang the batch
        return await asyncio.wait_for(fetch(item_id, sem), TIMEOUT_SECONDS)
    except asyncio.TimeoutError:
        return {"id": item_id, "error": "timeout"}

async def main() -> None:
    sem = asyncio.Semaphore(MAX_CONCURRENCY)
    start = time.perf_counter()

    # Fan out: all 20 tasks are scheduled immediately, but the
    # semaphore lets only 5 do work at a time.
    results = await asyncio.gather(
        *(fetch_with_timeout(i, sem) for i in range(20))
    )

    ok = [r for r in results if "error" not in r]
    failed = [r for r in results if "error" in r]
    print(f"{len(ok)} ok, {len(failed)} timed out "
          f"in {time.perf_counter() - start:.2f}s")

    # Offload blocking work so it doesn't freeze the loop
    total = await asyncio.to_thread(sum, range(10_000_000))
    print("Blocking sum computed off-loop:", total)

if __name__ == "__main__":
    asyncio.run(main())
```

Note that the timeout covers time spent waiting for the semaphore too. For strict per-request timing, acquire the semaphore first and apply the timeout inside it.

## 🟨 JavaScript Example

```javascript
// Run with: node async-demo.mjs (Node 18+)
const sleep = (ms, signal) =>
  new Promise((resolve, reject) => {
    const timer = setTimeout(resolve, ms);
    // Honor cancellation so aborted work stops promptly
    signal?.addEventListener("abort", () => {
      clearTimeout(timer);
      reject(signal.reason);
    });
  });

async function fetchItem(id, signal) {
  const latency = 100 + Math.random() * 1400; // Simulated network latency
  await sleep(latency, signal);
  return { id, latency: Math.round(latency) };
}

// Run tasks with a fixed number of workers (bounded concurrency)
async function mapLimit(items, limit, fn) {
  const results = new Array(items.length);
  let next = 0;
  async function worker() {
    while (next < items.length) {
      const i = next++; // Safe: the loop is single-threaded
      try {
        results[i] = { ok: true, value: await fn(items[i]) };
      } catch (err) {
        results[i] = { ok: false, error: String(err) };
      }
    }
  }
  await Promise.all(Array.from({ length: limit }, worker));
  return results;
}

const ids = Array.from({ length: 20 }, (_, i) => i);
const start = performance.now();

const results = await mapLimit(ids, 5, (id) =>
  // Per-call deadline via AbortSignal.timeout
  fetchItem(id, AbortSignal.timeout(1000))
);

const ok = results.filter((r) => r.ok).length;
console.log(`${ok} ok, ${results.length - ok} failed in ` +
  `${Math.round(performance.now() - start)}ms`);
```

## ⚖️ When To Use / When To Avoid

| Good fit | Bad fit |
|---|---|
| Many concurrent network or DB calls | CPU-heavy work (image processing, crypto, parsing huge files) |
| Web servers handling thousands of idle connections | Simple scripts with one or two sequential calls |
| Streaming, websockets, and pub/sub consumers | Codebases dominated by blocking libraries with no async equivalent |
| Fan-out/fan-in aggregation across services | Teams unfamiliar with cancellation and error propagation, where threads may be simpler to reason about |

**My opinion:** don't go async "for performance" by default. Go async when you have a real I/O concurrency problem. Once you do, commit fully, because mixing blocking and async code gives you the downsides of both.

## 📚 Further Reading

- [Python `asyncio` documentation](https://docs.python.org/3/library/asyncio.html): tasks, queues, `TaskGroup`, and timeouts
- [Python `asyncio.TaskGroup` and structured concurrency](https://docs.python.org/3/library/asyncio-task.html#task-groups): safer than bare `gather` for error handling
- [MDN: Using Promises and async functions](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Async_JS): fundamentals and pitfalls
- [Node.js: The Event Loop, Timers, and `process.nextTick()`](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick): phases of the loop explained
- [MDN: `AbortController` and `AbortSignal`](https://developer.mozilla.org/en-US/docs/Web/API/AbortController): the standard cancellation primitive

---
*Auto-generated by [Daily Dev Insights Bot](https://github.com) · Powered by Claude AI*