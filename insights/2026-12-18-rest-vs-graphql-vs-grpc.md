# 📌 REST vs GraphQL vs gRPC
*December 18, 2026 · Daily Dev Insight*

## 🧠 Overview

REST, GraphQL, and gRPC aren't really competing for the same job. They make different bets about who your client is and what hurts most. REST bets on the web itself: resources, URLs, HTTP verbs, and caching. GraphQL bets that clients know best what data they need and should ask for exactly that. gRPC bets that your services are talking to each other and that speed and strict contracts matter more than human-readable payloads.

The most common mistake I see is picking based on hype rather than on the shape of the problem. A mobile app stitching together ten REST calls per screen has a GraphQL problem. A fleet of internal microservices serializing giant JSON blobs has a gRPC problem. A public API for third-party developers, where curl-ability and CDN caching matter, has a REST problem, and REST solves it well.

My opinionated default: **REST at the edge, gRPC between services, GraphQL only when client-driven data fetching is a real pain point.** GraphQL carries real operational costs (query complexity limits, N+1 resolvers, harder caching), so adopt it deliberately, not by default.

## 💡 Key Concepts

- **REST is resource-oriented and cache-friendly.** HTTP semantics (`GET`, `ETag`, status codes) give you caching, tooling, and debuggability for free. The weakness is over-fetching and under-fetching.
- **GraphQL is a query language over a single endpoint.** Clients specify the shape of the response. You trade server simplicity for client flexibility, and you must defend against expensive queries with depth limits and cost analysis.
- **gRPC is contract-first RPC over HTTP/2.** Protobuf schemas generate typed clients and servers, with binary encoding and native streaming. Browsers need gRPC-Web or a proxy.
- **Schema and evolution strategy matter more than transport.** Protobuf has field numbers, GraphQL has deprecation, and REST has versioning. Know how you'll change the API before you ship it.
- **N+1 problems travel with you.** GraphQL resolvers can hammer your database, so use batching (DataLoader). REST clients make chatty calls. gRPC makes it too easy to call across services in loops.

## 🐍 Python Example

The same "get user with their orders" operation, consumed via REST and GraphQL against a hypothetical API. It uses only `requests`, so it's easy to run against your own service.

```python
import requests

BASE = "https://api.example.com"
TIMEOUT = 5  # Always set timeouts; the default is "wait forever"


def fetch_user_rest(user_id: int) -> dict:
    """REST: two round trips, and we get fields we may not need."""
    with requests.Session() as s:  # Reuse the TCP connection
        user = s.get(f"{BASE}/users/{user_id}", timeout=TIMEOUT)
        user.raise_for_status()
        orders = s.get(f"{BASE}/users/{user_id}/orders", timeout=TIMEOUT)
        orders.raise_for_status()
        return {**user.json(), "orders": orders.json()}


GRAPHQL_QUERY = """
query UserWithOrders($id: ID!) {
  user(id: $id) {
    name
    email
    orders(first: 5) { id total }   # Only what the UI needs
  }
}
"""


def fetch_user_graphql(user_id: int) -> dict:
    """GraphQL: one round trip, response shaped by the client."""
    resp = requests.post(
        f"{BASE}/graphql",
        json={"query": GRAPHQL_QUERY, "variables": {"id": user_id}},
        timeout=TIMEOUT,
    )
    resp.raise_for_status()
    body = resp.json()
    # GraphQL returns HTTP 200 even on errors, so check the payload!
    if "errors" in body:
        raise RuntimeError(f"GraphQL errors: {body['errors']}")
    return body["data"]["user"]


if __name__ == "__main__":
    print(fetch_user_graphql(42))
```

Note the GraphQL error-handling gotcha: a 200 status doesn't mean success. This trips up many teams' monitoring.

## 🟨 JavaScript Example

A minimal gRPC server and client in Node.js using `@grpc/grpc-js` and `@grpc/proto-loader`, loading the proto definition dynamically. Install with `npm i @grpc/grpc-js @grpc/proto-loader`.

```javascript
const fs = require("fs");
const grpc = require("@grpc/grpc-js");
const protoLoader = require("@grpc/proto-loader");

// Write the contract to disk so this file is self-contained
fs.writeFileSync("user.proto", `
syntax = "proto3";
package demo;
service Users {
  rpc GetUser (UserRequest) returns (User);
  rpc StreamOrders (UserRequest) returns (stream Order);
}
message UserRequest { int32 id = 1; }
message User { int32 id = 1; string name = 2; }
message Order { int32 id = 1; double total = 2; }
`);

const def = protoLoader.loadSync("user.proto");
const demo = grpc.loadPackageDefinition(def).demo;

// Server: unary call plus a server-streaming call
const server = new grpc.Server();
server.addService(demo.Users.service, {
  GetUser: (call, cb) => cb(null, { id: call.request.id, name: "Ada" }),
  StreamOrders: (call) => {
    [10.5, 24.0, 99.99].forEach((total, i) => call.write({ id: i + 1, total }));
    call.end(); // Signal end of stream
  },
});

server.bindAsync("127.0.0.1:50051", grpc.ServerCredentials.createInsecure(), () => {
  const client = new demo.Users("127.0.0.1:50051", grpc.credentials.createInsecure());

  // Always set deadlines; gRPC propagates them across service hops
  const deadline = new Date(Date.now() + 2000);
  client.GetUser({ id: 1 }, { deadline }, (err, user) => {
    if (err) throw err;
    console.log("User:", user);
  });

  const stream = client.StreamOrders({ id: 1 });
  stream.on("data", (order) => console.log("Order:", order));
  stream.on("end", () => server.forceShutdown());
});
```

## ⚖️ When To Use / When To Avoid

| | Use When | Avoid When |
|---|---|---|
| **REST** | Public APIs, CRUD-heavy apps, CDN caching, broad client support | Highly relational data with many client-specific views |
| **GraphQL** | Multiple clients (web, mobile) with different data needs, aggregating many backends | Simple CRUD, file-heavy APIs, small teams without capacity to manage query cost |
| **gRPC** | Internal microservices, low latency, streaming, polyglot teams wanting strong contracts | Browser-first public APIs, or teams that need easy manual debugging |

**Practical advice:** Don't rewrite a working REST API to GraphQL just because. Put a GraphQL gateway (BFF) in front of it if client pain is real. Start with gRPC internally only if you're willing to invest in Protobuf tooling and schema governance.

## 📚 Further Reading

- [MDN: An Overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview): the foundation REST builds on
- [GraphQL Official Documentation](https://graphql.org/learn/): schemas, queries, and best practices
- [gRPC Core Concepts and Guides](https://grpc.io/docs/what-is-grpc/core-concepts/): RPC types, deadlines, and metadata
- [Protocol Buffers Language Guide (proto3)](https://protobuf.dev/programming-guides/proto3/): schema design and evolution rules
- [Python Requests Documentation](https://requests.readthedocs.io/en/latest/): sessions, timeouts, and error handling

---
*Auto-generated by [Daily Dev Insights Bot](https://github.com) · Powered by Claude AI*