# 📌 API versioning strategies
*December 07, 2026 · Daily Dev Insight*

## 🧠 Overview

API versioning is less a technical problem than a communication problem. Every public API is a promise, and a version number is how you tell consumers which promise they're relying on. The hard part isn't choosing between `/v1/` and a header. It's deciding what counts as a breaking change, and how long you'll keep honoring old promises.

Most teams over-engineer this early and under-invest later. They debate URL versus header for a week, then ship with no deprecation policy, no usage telemetry, and no idea who is still calling v1. My opinion: **the best versioning strategy is the one that lets you avoid new versions for as long as possible**. Additive changes (new optional fields, new endpoints) don't need a version bump. Reserve major versions for real breaks like removed fields, changed semantics, or altered auth.

When you do version, make it boring and visible. URL path versioning (`/v2/orders`) is cache-friendly, easy to debug with `curl`, and easy to route at the gateway. Header or media-type versioning is arguably "purer" REST, but it hides the contract from logs, browser bars, and casual debugging. For most teams, boring wins.

## 💡 Key Concepts

- **Define "breaking" explicitly.** Removing or renaming fields, changing types, tightening validation, and altering error formats are breaking. Adding optional fields is not. Write this down and enforce it with contract tests.
- **Prefer additive evolution.** Tolerant readers on the client and additive changes on the server dramatically reduce how often you need a new version.
- **Deprecate with signals, not surprises.** Use `Deprecation` and `Sunset` headers (RFC 8594), changelogs, and direct outreach to heavy consumers.
- **Version at the edge, not everywhere.** Translate old versions to the current internal model in one adapter layer instead of forking business logic.
- **Measure usage per version.** You can't sunset what you can't see. Log version and client ID on every request.

## 🐍 Python Example

A small Flask-style service using only the standard library plus Flask, with URL versioning, a shared core, and deprecation headers:

```python
# pip install flask
from flask import Flask, jsonify, request
from datetime import date

app = Flask(__name__)

# Single internal model: business logic lives here, once.
def get_user(user_id: int) -> dict:
    return {"id": user_id, "first_name": "Ada", "last_name": "Lovelace",
            "email": "ada@example.com"}

# Version adapters: translate the internal model to each public contract.
def present_v1(user: dict) -> dict:
    # v1 exposed a single "name" field
    return {"id": user["id"], "name": f'{user["first_name"]} {user["last_name"]}',
            "email": user["email"]}

def present_v2(user: dict) -> dict:
    # v2 splits the name into parts
    return {"id": user["id"], "first_name": user["first_name"],
            "last_name": user["last_name"], "email": user["email"]}

PRESENTERS = {"v1": present_v1, "v2": present_v2}
SUNSETS = {"v1": date(2027, 6, 30)}  # v1 is deprecated

@app.route("/<version>/users/<int:user_id>")
def user_endpoint(version, user_id):
    presenter = PRESENTERS.get(version)
    if presenter is None:
        return jsonify(error="unsupported_version",
                       supported=list(PRESENTERS)), 404

    # Telemetry: you can't retire v1 if you don't know who uses it
    app.logger.info("api_call version=%s client=%s",
                    version, request.headers.get("X-Client-Id", "unknown"))

    resp = jsonify(presenter(get_user(user_id)))
    if version in SUNSETS:
        resp.headers["Deprecation"] = "true"
        resp.headers["Sunset"] = SUNSETS[version].strftime("%a, %d %b %Y 00:00:00 GMT")
    return resp

if __name__ == "__main__":
    app.run(port=5000)
```

## 🟨 JavaScript Example

An Express app with version negotiation via the `Accept` header, falling back to a default version:

```javascript
// npm install express
const express = require("express");
const app = express();

// Core domain logic, version-agnostic
const getOrder = (id) => ({
  id,
  totalCents: 4999,
  currency: "USD",
  status: "shipped",
});

// Per-version response shapes
const presenters = {
  1: (o) => ({ id: o.id, total: o.totalCents / 100, status: o.status }),
  2: (o) => ({
    id: o.id,
    total: { amount: o.totalCents, currency: o.currency },
    status: o.status,
  }),
};

const DEFAULT_VERSION = 1; // pin legacy clients that send nothing
const LATEST = 2;

// Middleware: parse "Accept: application/vnd.myapp.v2+json"
function negotiateVersion(req, res, next) {
  const match = /application\/vnd\.myapp\.v(\d+)\+json/.exec(req.get("Accept") || "");
  const version = match ? Number(match[1]) : DEFAULT_VERSION;

  if (!presenters[version]) {
    return res.status(406).json({ error: "unsupported_version", latest: LATEST });
  }
  req.apiVersion = version;
  // Vary is critical so caches don't serve v1 bodies to v2 clients
  res.set("Vary", "Accept");
  res.type(`application/vnd.myapp.v${version}+json`);
  next();
}

app.get("/orders/:id", negotiateVersion, (req, res) => {
  const order = getOrder(req.params.id);
  res.json(presenters[req.apiVersion](order));
});

app.listen(3000, () => console.log("Listening on :3000"));
```

## ⚖️ When To Use / When To Avoid

| Approach | Good fit | Bad fit |
|---|---|---|
| **URL path (`/v2/`)** | Public APIs, many third-party consumers, easy debugging | Hypermedia purists; very fine-grained per-resource evolution |
| **Header / media type** | Mature platforms, sophisticated clients, per-resource versioning | Small teams, browser-driven testing, CDN-heavy setups without `Vary` discipline |
| **Query param (`?v=2`)** | Quick experiments, internal tools | Anything with caching or long-term stability needs |
| **No explicit version (additive only)** | Internal APIs where you control all clients | Public APIs with unknown consumers |
| **GraphQL-style evolution** | Schema deprecation with field-level tracking | Teams without schema tooling |

**Avoid** a new major version when an additive change would do. **Avoid** maintaining more than two or three live versions, since each one multiplies your testing and security burden.

## 📚 Further Reading

- [RFC 8594: The Sunset HTTP Header Field](https://www.rfc-editor.org/rfc/rfc8594) for the standard way to announce retirement dates
- [Stripe API Versioning](https://stripe.com/blog/api-versioning) for a masterclass in date-based versions and per-account pinning
- [Microsoft REST API Guidelines: Versioning](https://github.com/microsoft/api-guidelines) for pragmatic rules on breaking changes
- [MDN: HTTP Content Negotiation](https://developer.mozilla.org/en-US/docs/Web/HTTP/Content_negotiation) for how `Accept` and `Vary` actually work
- [Semantic Versioning 2.0.0](https://semver.org) for the vocabulary behind "breaking" versus "compatible"

---
*Auto-generated by [Daily Dev Insights Bot](https://github.com) · Powered by Claude AI*