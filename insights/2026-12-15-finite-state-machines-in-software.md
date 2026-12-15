# 📌 Finite state machines in software
*December 15, 2026 · Daily Dev Insight*

## 🧠 Overview

A finite state machine (FSM) is a model with a fixed set of states, a set of events, and a table of rules saying which event moves you from which state to which other state. At any moment the system is in exactly one state. That constraint sounds trivial, but it is the whole point: it turns a pile of boolean flags (`isLoading`, `hasError`, `isRetrying`) into one explicit, inspectable value.

Most production bugs in stateful code come from *impossible states* that the code happily allows. An order that is both `shipped` and `cancelled`. A UI that shows a spinner and an error at once. With flags, there are 2ⁿ combinations and you have reasoned about maybe five of them. With an FSM, you enumerate the legal transitions and everything else is rejected by construction.

The opinionated take: FSMs are underused for backend workflows (orders, payments, onboarding, job queues) and overused as a framework-heavy ceremony for things that are really just two states. Start with a plain transition table. It's about 20 lines, needs no library, and gets you 90% of the benefit. Reach for statecharts (hierarchy, parallel states, guards) only when the flat table starts to explode.

## 💡 Key Concepts

- **States and transitions are data, not control flow.** A dictionary of `(state, event) -> next_state` is easier to test, diff, and visualize than nested `if` statements.
- **Reject illegal transitions loudly.** Raising an error on an undefined transition is a feature; it surfaces bugs at the source instead of three services later.
- **Guards and actions.** A guard is a condition that must hold for a transition to fire (e.g., "payment amount matches"). An action is a side effect on transition. Keep actions out of the table itself so the machine stays pure and testable.
- **Persist the state, not the history.** Store the current state in your database column. Log transitions separately for audit.
- **State explosion is the failure mode.** If you're multiplying states to track combinations (`loading_with_error_and_retry`), you need hierarchical or parallel states, or you've modeled the wrong thing.

## 🐍 Python Example

An order lifecycle with a transition table, a guard, and an audit log:

```python
from enum import Enum, auto

class State(Enum):
    NEW = auto()
    PAID = auto()
    SHIPPED = auto()
    CANCELLED = auto()

class InvalidTransition(Exception):
    pass

# The whole machine is data: (current_state, event) -> next_state
TRANSITIONS = {
    (State.NEW, "pay"): State.PAID,
    (State.NEW, "cancel"): State.CANCELLED,
    (State.PAID, "ship"): State.SHIPPED,
    (State.PAID, "cancel"): State.CANCELLED,  # refund path
}

class Order:
    def __init__(self, total):
        self.total = total
        self.state = State.NEW
        self.history = []  # audit trail of (from, event, to)

    def fire(self, event, **ctx):
        key = (self.state, event)
        if key not in TRANSITIONS:
            raise InvalidTransition(f"{event!r} not allowed from {self.state.name}")

        # Guard: payment must match the order total
        if event == "pay" and ctx.get("amount") != self.total:
            raise InvalidTransition("payment amount does not match total")

        new_state = TRANSITIONS[key]
        self.history.append((self.state, event, new_state))
        self.state = new_state
        return self

if __name__ == "__main__":
    order = Order(total=50)
    order.fire("pay", amount=50).fire("ship")
    print(order.state.name)  # SHIPPED

    try:
        order.fire("cancel")  # can't cancel after shipping
    except InvalidTransition as e:
        print("Rejected:", e)

    for step in order.history:
        print(step[0].name, "--", step[1], "->", step[2].name)
```

## 🟨 JavaScript Example

A fetch-style request machine with retries, using a closure and subscriber callbacks (runs in Node.js 18+):

```javascript
// Each state lists the events it accepts and where they lead.
const machine = {
  idle:    { FETCH: "loading" },
  loading: { SUCCESS: "success", FAILURE: "error" },
  error:   { RETRY: "loading", RESET: "idle" },
  success: { RESET: "idle" },
};

function createMachine(definition, initial, maxRetries = 2) {
  let state = initial;
  let retries = 0;
  const listeners = new Set();

  return {
    get state() { return state; },
    subscribe(fn) { listeners.add(fn); return () => listeners.delete(fn); },
    send(event) {
      const next = definition[state]?.[event];
      if (!next) throw new Error(`Invalid event ${event} in state ${state}`);

      // Guard: stop allowing retries after the limit
      if (event === "RETRY" && ++retries > maxRetries) {
        throw new Error("Retry limit reached");
      }
      if (event === "RESET") retries = 0;

      const prev = state;
      state = next;
      listeners.forEach((fn) => fn(prev, event, state));
    },
  };
}

const request = createMachine(machine, "idle");
request.subscribe((from, evt, to) => console.log(`${from} --${evt}--> ${to}`));

request.send("FETCH");
request.send("FAILURE");
request.send("RETRY");
request.send("SUCCESS");

try {
  request.send("FETCH"); // not valid from "success"
} catch (e) {
  console.log("Rejected:", e.message);
}
```

## ⚖️ When To Use / When To Avoid

| Good fit | Bad fit |
|---|---|
| Order, payment, and subscription lifecycles | Simple on/off toggles (a boolean is fine) |
| UI flows: wizards, async requests, form submission | Systems where any state can reach any other |
| Protocol parsers, tokenizers, connection handling | Logic that is really a calculation, not a lifecycle |
| Job queues and workflow engines | Dozens of interacting concerns in one flat machine (use statecharts) |
| Anywhere "impossible states" have caused incidents | Prototypes where the states are still unknown |

**Rule of thumb:** if you catch yourself adding a third boolean to track "where we are," you want an FSM.

## 📚 Further Reading

- [Python `enum` module documentation](https://docs.python.org/3/library/enum.html): the foundation for type-safe state definitions
- [XState documentation](https://stately.ai/docs): a mature JavaScript/TypeScript statechart library
- [Statecharts: A Visual Formalism for Complex Systems (David Harel)](https://www.wisdom.weizmann.ac.il/~dharel/SCANNED.PAPERS/Statecharts.pdf): the original paper on hierarchical state machines
- [MDN: Finite-state machine glossary](https://developer.mozilla.org/en-US/docs/Glossary/State_machine): a quick, approachable refresher
- [`transitions` library for Python](https://github.com/pytransitions/transitions): a lightweight, feature-rich FSM package

---
*Auto-generated by [Daily Dev Insights Bot](https://github.com) · Powered by Claude AI*