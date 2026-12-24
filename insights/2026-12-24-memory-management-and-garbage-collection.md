# 📌 Memory management and garbage collection
*December 24, 2026 · Daily Dev Insight*

## 🧠 Overview

Memory management is the quiet contract between your code and the runtime: you ask for objects, and someone has to decide when they're no longer needed. Garbage collection (GC) automates that decision by finding what's still *reachable* from live roots (stack variables, globals, registers) and reclaiming the rest. It removes whole classes of bugs, such as use-after-free and double-free, but it doesn't remove the need to think about memory.

The real insight is that GC doesn't prevent leaks, it changes their shape. In a garbage-collected language, a leak is almost always an *unintended reference*: a cache that never evicts, an event listener nobody removed, a closure capturing a giant object. The collector is doing its job perfectly; you're just still holding the object. Most production memory incidents I've seen were reference-lifetime bugs, not GC bugs.

The second insight is that GC is a tradeoff among throughput, latency, and footprint. CPython uses reference counting plus a cyclic collector, which gives predictable, immediate cleanup for most objects. V8 uses a generational, mostly concurrent tracing collector, which is fast for short-lived allocations but can pause or balloon under pressure. Knowing which model you're on tells you what to measure.

## 💡 Key Concepts

- **Reachability, not usage:** An object is collected only when nothing reachable references it. "I'm done with it" means nothing to the GC until you drop the reference.
- **Generational hypothesis:** Most objects die young. Runtimes like V8 and the JVM split the heap into young and old generations so that cheap, frequent collections handle most garbage.
- **Reference counting vs. tracing:** CPython frees objects the moment their refcount hits zero, but needs a separate cycle detector. Tracing collectors handle cycles naturally but reclaim memory at non-deterministic times.
- **Weak references:** They let you observe an object without keeping it alive. They're the right tool for caches and registries.
- **Deterministic cleanup is separate:** Memory is only one resource. Use context managers (`with`) or `try/finally` for files, sockets, and locks. Never rely on finalizers.

## 🐍 Python Example

```python
import gc
import weakref
import tracemalloc


class Node:
    """A graph node whose parent link creates a reference cycle."""
    def __init__(self, name):
        self.name = name
        self.children = []
        self.parent = None  # strong ref -> cycle with parent.children

    def add(self, child):
        child.parent = self          # child -> parent (strong)
        self.children.append(child)  # parent -> child (strong)


class WeakNode(Node):
    """Same API, but the parent link is weak, so no cycle is formed."""
    def add(self, child):
        child.parent = weakref.ref(self)  # call child.parent() to dereference
        self.children.append(child)


def build(cls, n=50_000):
    root = cls("root")
    for i in range(n):
        root.add(cls(f"n{i}"))
    return root


def measure(cls):
    gc.collect()
    gc.disable()  # isolate refcounting: cycles won't be collected automatically
    tracemalloc.start()
    root = build(cls)
    del root      # drop our only reference
    current, _ = tracemalloc.get_traced_memory()
    tracemalloc.stop()
    freed_by_gc = gc.collect()  # now let the cycle collector run
    gc.enable()
    return current, freed_by_gc


if __name__ == "__main__":
    for cls in (Node, WeakNode):
        leftover, cycles = measure(cls)
        print(f"{cls.__name__:9} leftover after del: {leftover/1e6:6.2f} MB | "
              f"objects found by gc.collect(): {cycles}")
    # Expected: Node leaves megabytes behind until gc.collect() runs;
    # WeakNode is freed immediately by refcounting alone.
```

## 🟨 JavaScript Example

```javascript
// Run with: node --expose-gc example.js
// A cache that holds values weakly, so entries vanish when callers drop them.

class WeakCache {
  #refs = new Map();                 // key -> WeakRef(value)
  #registry = new FinalizationRegistry((key) => {
    // Clean up the dead map entry once the value is collected.
    const ref = this.#refs.get(key);
    if (ref && ref.deref() === undefined) this.#refs.delete(key);
  });

  set(key, value) {
    this.#refs.set(key, new WeakRef(value));
    this.#registry.register(value, key);
    return value;
  }

  get(key) {
    return this.#refs.get(key)?.deref(); // undefined if collected
  }

  get size() { return this.#refs.size; }
}

const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

async function main() {
  const cache = new WeakCache();
  let big = cache.set("report", { data: new Array(1e6).fill("x") });

  console.log("while referenced:", cache.get("report") !== undefined); // true

  big = null;            // drop the only strong reference
  global.gc();           // force a collection (demo only; never do this in prod)
  await sleep(50);       // give WeakRef/FinalizationRegistry a turn

  console.log("after release:   ", cache.get("report") !== undefined); // likely false
  console.log("entries left:    ", cache.size);                        // likely 0

  const { heapUsed } = process.memoryUsage();
  console.log(`heapUsed: ${(heapUsed / 1e6).toFixed(1)} MB`);
}

main();
```

## ⚖️ When To Use / When To Avoid

| Technique | Good fit | Bad fit |
|---|---|---|
| **Weak references / WeakMap** | Caches, metadata attached to objects you don't own, observer registries | Data you *need* to still exist later; correctness can't depend on GC timing |
| **Manual `gc.collect()` / `global.gc()`** | Benchmarks, tests, after a known huge batch job | Request paths in production; it usually just adds pauses |
| **Disabling the GC (`gc.disable()`)** | Short-lived scripts, or services that freeze objects after startup (pre-fork) | Long-running apps that create cycles |
| **Object pooling** | Hot loops with expensive or large buffers | General objects; modern allocators are already fast and pools hide bugs |
| **Finalizers** | Last-resort safety net | Releasing files, locks, or connections; use `with` / `try/finally` |

## 📚 Further Reading

- [Python `gc` module documentation](https://docs.python.org/3/library/gc.html): how CPython's cyclic collector and generations work
- [Python `tracemalloc` documentation](https://docs.python.org/3/library/tracemalloc.html): finding which lines allocate your memory
- [MDN: Memory management in JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_management): reachability, GC algorithms, and common leaks
- [MDN: WeakRef](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakRef): semantics and the warnings about relying on them
- [V8 blog: Trash talk, the Orinoco garbage collector](https://v8.dev/blog/trash-talk): a deep dive into generational and concurrent GC in V8

**Practical rule of thumb:** before tuning GC flags, take two heap snapshots a few minutes apart and diff them. Nine times out of ten, the answer is a reference you forgot you were holding.

---
*Auto-generated by [Daily Dev Insights Bot](https://github.com) · Powered by Claude AI*