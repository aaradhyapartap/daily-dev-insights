# 📌 Functional programming concepts
*December 23, 2026 · Daily Dev Insight*

## 🧠 Overview

Functional programming (FP) is less a language feature than a discipline: build programs from small functions that take inputs and return outputs, without quietly mutating the world along the way. The payoff is not mathematical elegance. It is **local reasoning**. If a function depends only on its arguments, you can understand, test, and reuse it without loading the rest of the system into your head.

Most of us already write FP-flavored code every day. `map`, `filter`, and list comprehensions are FP. So is passing a callback. The more valuable shift is in how you structure programs: push side effects (I/O, database writes, clock reads) to the edges, and keep the middle a pure pipeline of data transformations. This "functional core, imperative shell" pattern works in almost any language and eliminates a whole class of "who changed this value?" bugs.

Be pragmatic, though. Dogmatic FP, with monad tutorials in code review and point-free golf, hurts readability on teams that aren't steeped in it. Take the 20% that gives 80% of the benefit: immutability by default, pure functions for business logic, and composition over inheritance.

## 💡 Key Concepts

- **Pure functions:** Same input, same output, no side effects. They are trivially testable and safe to cache or parallelize.
- **Immutability:** Return new data instead of modifying existing data. This kills aliasing bugs and makes state changes explicit.
- **First-class and higher-order functions:** Functions are values. You can pass them, return them, and store them, which enables `map`/`filter`/`reduce` and decorators.
- **Composition:** Build complex behavior by chaining small functions, such as `pipe(parse, validate, normalize)`.
- **Declarative style:** Describe *what* you want (`total = sum(prices)`) rather than *how* to loop and accumulate.

## 🐍 Python Example

A small order-processing pipeline: pure functions, immutable data, and composition.

```python
from dataclasses import dataclass, replace
from functools import reduce
from typing import Callable, Iterable

@dataclass(frozen=True)  # frozen = immutable instances
class Order:
    id: int
    amount: float
    status: str = "new"
    country: str = "US"

# Pure functions: each returns a NEW Order, never mutates
def apply_discount(rate: float) -> Callable[[Order], Order]:
    # Closure: configure behavior once, reuse many times
    return lambda o: replace(o, amount=round(o.amount * (1 - rate), 2))

def add_tax(rates: dict[str, float]) -> Callable[[Order], Order]:
    return lambda o: replace(o, amount=round(o.amount * (1 + rates.get(o.country, 0)), 2))

def mark_processed(o: Order) -> Order:
    return replace(o, status="processed")

def compose(*fns: Callable) -> Callable:
    # Left-to-right composition: compose(f, g)(x) == g(f(x))
    return lambda x: reduce(lambda acc, fn: fn(acc), fns, x)

pipeline = compose(
    apply_discount(0.10),
    add_tax({"US": 0.07, "DE": 0.19}),
    mark_processed,
)

def process(orders: Iterable[Order]) -> list[Order]:
    # Declarative: filter, then map, no manual loop or mutation
    return [pipeline(o) for o in orders if o.amount > 0]

if __name__ == "__main__":
    orders = [Order(1, 100.0), Order(2, 250.0, country="DE"), Order(3, 0.0)]
    for result in process(orders):
        print(result)
    print(orders[0])  # Original untouched: status is still "new"
```

## 🟨 JavaScript Example

Memoization, currying, and a data pipeline that never mutates its input.

```javascript
// Higher-order function: wraps a pure function with a cache
const memoize = (fn) => {
  const cache = new Map();
  return (...args) => {
    const key = JSON.stringify(args);
    if (!cache.has(key)) cache.set(key, fn(...args));
    return cache.get(key);
  };
};

// Curried helper: configure first, apply data later
const prop = (key) => (obj) => obj[key];
const pipe = (...fns) => (x) => fns.reduce((acc, fn) => fn(acc), x);

// Pure: expensive computation safe to memoize because no side effects
const slowScore = memoize((user) => {
  return user.logins * 2 + user.posts * 5;
});

const users = Object.freeze([
  Object.freeze({ name: "Ada", logins: 10, posts: 4, active: true }),
  Object.freeze({ name: "Linus", logins: 3, posts: 1, active: false }),
  Object.freeze({ name: "Grace", logins: 8, posts: 9, active: true }),
]);

const topActiveNames = pipe(
  (list) => list.filter(prop("active")),                  // keep active users
  (list) => list.map((u) => ({ ...u, score: slowScore(u) })), // new objects, no mutation
  (list) => [...list].sort((a, b) => b.score - a.score),  // copy before sorting
  (list) => list.map(prop("name"))
);

console.log(topActiveNames(users)); // [ 'Grace', 'Ada' ]
console.log(users.length);          // 3, the original is unchanged
```

## ⚖️ When To Use / When To Avoid

| Good fit | Poor fit |
|---|---|
| Data transformation pipelines, ETL, parsing | Tight performance loops where allocation matters |
| Business rules that need heavy unit testing | Hardware-level or low-latency code with in-place buffers |
| Concurrent code, where immutability avoids locks | Teams unfamiliar with FP idioms and no time to ramp up |
| UI state management (reducers, React) | Inherently stateful workflows, like UI animation loops |
| Anything you want to memoize or cache | Deep abstractions (monad transformers) in a non-FP language |

**My rule of thumb:** make the *logic* functional and let the *edges* be imperative. Don't fight your language. Python and JavaScript are multi-paradigm, so use FP where it simplifies and drop it where a plain `for` loop is clearer. If a reduce takes three readings to understand, write the loop.

## 📚 Further Reading

- [MDN: Functions and higher-order patterns in JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
- [Python docs: Functional Programming HOWTO](https://docs.python.org/3/howto/functional.html)
- [Python docs: `functools`, higher-order functions and operations](https://docs.python.org/3/library/functools.html)
- [MDN: `Object.freeze()` and immutability](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/freeze)
- [Gary Bernhardt: Boundaries (functional core, imperative shell)](https://www.destroyallsoftware.com/talks/boundaries)

---
*Auto-generated by [Daily Dev Insights Bot](https://github.com) · Powered by Claude AI*