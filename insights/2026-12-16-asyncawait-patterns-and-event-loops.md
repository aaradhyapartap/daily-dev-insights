# 📌 Async/Await patterns and event loops
*December 16, 2026 · Daily Dev Insight*

## 🧠 Overview

Async/await is syntax sugar over a simple idea: **a single thread can juggle many tasks if they spend most of their time waiting.** When your code awaits a network call, a disk read, or a timer, it hands control back to the event loop, which runs something else until the awaited thing is ready. No threads, no locks, no context-switch overhead. Just cooperative scheduling.

The part people miss is the word *cooperative*. The event loop can't interrupt your code. If you run a 300ms JSON parse or a tight `for` loop, every other task on that loop is frozen for 300ms. Most "async is slow" complaints are really "I blocked the loop" bugs. Async gives you concurrency for I/O-bound work, not parallelism for CPU-bound work.

The second big idea is **structured concurrency**: tasks you start should have a clear owner, a clear lifetime, and a clear way to cancel. Fire-and-forget tasks that silently swallow exceptions are the async equivalent of `goto`. Prefer patterns where the parent waits for its children, and failures propagate.

## 💡 Key Concepts

- **The event loop is a scheduler, not magic.** It keeps a queue of ready callbacks and a set of pending I/O. `await` is a yield point where the loop can switch tasks.
- **Concurrency ≠ parallelism.** Async overlaps waiting. It doesn't speed up computation. For CPU work, use processes, worker threads, or a native extension.
- **Never block the loop.** Synchronous `requests.get()`, `time.sleep()`, `fs.readFileSync()`, or heavy computation stalls every task.
- **Bound your concurrency.** `gather` over 10,000 URLs is a denial-of-service attack on yourself. Use semaphores or pools.
- **Handle cancellation and timeouts explicitly.** Every network call should have a deadline, and every task should have an owner.

## 🐍 Python Example

A bounded-concurrency fetcher using `asyncio.TaskGroup` (Python 3.11+) with timeouts and a semaphore. It uses only the standard library, simulating I/O so it runs anywhere.

```python
import asyncio
import random
import time

MAX_CONCURRENT = 5       # cap in-flight work
PER_TASK_TIMEOUT = 1.0   # seconds

async def fake_fetch(job_id: int) -> dict:
    """Simulate a network call with variable latency and occasional slowness."""
    delay = random.uniform(0.1, 0.6)
    if job_id % 7 == 0:
        delay = 2.0  # a "slow" upstream that will exceed our timeout
    await asyncio.sleep(delay)  # yields control to the event loop
    return {"id": job_id, "latency": round(delay, 2)}

async def worker(job_id: int, sem: asyncio.Semaphore, results: list, errors: list):
    async with sem:  # at most MAX_CONCURRENT workers enter here at once
        try:
            # timeout() cancels the inner await if the deadline passes
            async with asyncio.timeout(PER_TASK_TIMEOUT):
                results.append(await fake_fetch(job_id))
        except TimeoutError:
            # Handle per-task failures here so one bad job doesn't cancel siblings
            errors.append(job_id)

async def main():
    sem = asyncio.Semaphore(MAX_CONCURRENT)
    results, errors = [], []
    start = time.perf_counter()

    # TaskGroup: structured concurrency. Exiting the block waits for all tasks,
    # and an unhandled exception cancels the rest.
    async with asyncio.TaskGroup() as tg:
        for job_id in range(1, 31):
            tg.create_task(worker(job_id, sem, results, errors))

    elapsed = time.perf_counter() - start
    print(f"ok={len(results)} timed_out={sorted(errors)} in {elapsed:.2f}s")

if __name__ == "__main__":
    asyncio.run(main())
```

Run sequentially, this would take around 10 seconds. Bounded concurrency finishes in about 3. Note that exceptions are handled *inside* the worker; otherwise one failure would tear down the whole group.

## 🟨 JavaScript Example

A retry helper with exponential backoff, `AbortController` timeouts, and a small concurrency pool. It runs on Node 18+.

```javascript
// Sleep helper that doesn't block the event loop
const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

// Simulated flaky API call that honors an AbortSignal
async function flakyCall(id, signal) {
  const delay = 100 + Math.random() * 400;
  await new Promise((resolve, reject) => {
    const t = setTimeout(resolve, delay);
    signal.addEventListener("abort", () => {
      clearTimeout(t);
      reject(signal.reason);
    });
  });
  if (Math.random() < 0.4) throw new Error(`job ${id} failed`);
  return { id, delay: Math.round(delay) };
}

// Retry with exponential backoff and a per-attempt timeout
async function withRetry(id, { retries = 3, timeoutMs = 300 } = {}) {
  for (let attempt = 0; attempt <= retries; attempt++) {
    try {
      // AbortSignal.timeout cancels the attempt automatically
      return await flakyCall(id, AbortSignal.timeout(timeoutMs));
    } catch (err) {
      if (attempt === retries) throw err;
      await sleep(2 ** attempt * 50); // 50, 100, 200ms...
    }
  }
}

// Run tasks with at most `limit` in flight
async function pool(items, limit, fn) {
  const results = [];
  let next = 0;
  // Each runner pulls the next item until none are left
  const runners = Array.from({ length: limit }, async () => {
    while (next < items.length) {
      const i = next++; // safe: JS is single-threaded between awaits
      results[i] = await fn(items[i]).catch((e) => ({ error: e.message }));
    }
  });
  await Promise.all(runners);
  return results;
}

const ids = Array.from({ length: 12 }, (_, i) => i + 1);
pool(ids, 4, (id) => withRetry(id)).then((r) => console.table(r));
```

The `next++` trick works precisely because the event loop is single-threaded: there's no race between reading and incrementing, since no `await` sits between them.

## ⚖️ When To Use / When To Avoid

| Good fit | Bad fit |
|---|---|
| Many concurrent network calls (APIs, DBs, webhooks) | CPU-bound work (image processing, crypto, big parsing) |
| Websocket/chat servers with many idle connections | Simple scripts with one or two sequential calls |
| Proxies, gateways, and fan-out aggregators | Code built on blocking-only libraries |
| Streaming data pipelines | Teams unfamiliar with cancellation and error semantics |

**My opinion:** don't go async by default. If a thread pool solves your problem with less cognitive overhead, use it. But for I/O-heavy services with high connection counts, async is hard to beat. Once you commit, commit fully: one stray blocking call undermines everything.

## 📚 Further Reading

- [Python `asyncio` documentation](https://docs.python.org/3/library/asyncio.html): the reference for tasks, TaskGroups, and timeouts
- [Python `asyncio` Coroutines and Tasks](https://docs.python.org/3/library/asyncio-task.html): details on `TaskGroup`, `timeout`, and cancellation
- [MDN: Using Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises): the foundation under `async/await`
- [MDN: The event loop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Event_loop): microtasks, macrotasks, and run-to-completion
- [Node.js: The Node.js Event Loop](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick): phases, timers, and `nextTick`

---
*Auto-generated by [Daily Dev Insights Bot](https://github.com) · Powered by Claude AI*