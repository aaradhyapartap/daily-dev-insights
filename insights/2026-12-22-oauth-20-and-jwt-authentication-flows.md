# 📌 OAuth 2.0 and JWT authentication flows
*December 22, 2026 · Daily Dev Insight*

## 🧠 Overview

OAuth 2.0 and JWT are constantly mentioned together, but they solve different problems. **OAuth 2.0 is a delegation framework**: it lets a user grant an application limited access to their resources without handing over a password. **JWT (JSON Web Token) is a token format**: a signed, self-contained blob of claims. OAuth can issue opaque tokens or JWTs, and JWTs can be used with no OAuth at all. Mixing the two up leads to a lot of bad architecture.

The modern, recommended path is the **Authorization Code flow with PKCE**. The client redirects the user to the authorization server, the user authenticates and consents, and the client gets back a short-lived code. It exchanges that code (plus a secret `code_verifier`) for tokens. PKCE protects public clients like SPAs and mobile apps from code interception. The Implicit flow and the Resource Owner Password flow are effectively deprecated. If a tutorial recommends them in 2026, close the tab.

The real engineering question is **where validation happens and how you revoke**. JWTs are attractive because resource servers can verify them offline using a public key (JWKS). The cost is that you can't easily revoke them. Keep access tokens short (5–15 minutes), rotate refresh tokens, and don't stuff sensitive data into claims, since JWTs are signed, not encrypted.

## 💡 Key Concepts

- **Authorization ≠ authentication.** OAuth 2.0 handles authorization. For login identity, use OpenID Connect (OIDC), which adds an `id_token` on top.
- **Always validate claims, not just signatures.** Check `iss`, `aud`, `exp`, and `nbf`, and pin the allowed algorithms. Never let the token header decide the algorithm.
- **Short-lived access tokens + rotating refresh tokens** limit blast radius. Detect refresh-token reuse and revoke the whole token family.
- **PKCE everywhere.** It's now recommended even for confidential clients.
- **Store tokens carefully.** In browsers, prefer `HttpOnly; Secure; SameSite` cookies via a backend-for-frontend (BFF) over `localStorage`.

## 🐍 Python Example

A resource server that validates JWT access tokens against a JWKS endpoint (`pip install pyjwt[crypto] flask`):

```python
import jwt
from jwt import PyJWKClient
from functools import wraps
from flask import Flask, request, jsonify, g

ISSUER = "https://auth.example.com/"
AUDIENCE = "https://api.example.com"
JWKS_URL = f"{ISSUER}.well-known/jwks.json"

app = Flask(__name__)
# Caches signing keys so we don't fetch the JWKS on every request
jwks_client = PyJWKClient(JWKS_URL, cache_keys=True)

def require_scope(scope):
    def decorator(fn):
        @wraps(fn)
        def wrapper(*args, **kwargs):
            auth = request.headers.get("Authorization", "")
            if not auth.startswith("Bearer "):
                return jsonify(error="missing_token"), 401
            token = auth.split(" ", 1)[1]
            try:
                signing_key = jwks_client.get_signing_key_from_jwt(token)
                claims = jwt.decode(
                    token,
                    signing_key.key,
                    algorithms=["RS256"],      # pin algorithms explicitly
                    audience=AUDIENCE,         # reject tokens for other APIs
                    issuer=ISSUER,             # reject tokens from other issuers
                    options={"require": ["exp", "iss", "aud", "sub"]},
                    leeway=10,                 # tolerate small clock skew
                )
            except jwt.PyJWTError as exc:
                return jsonify(error="invalid_token", detail=str(exc)), 401

            # OAuth scopes arrive as a space-delimited string
            if scope not in claims.get("scope", "").split():
                return jsonify(error="insufficient_scope"), 403
            g.claims = claims
            return fn(*args, **kwargs)
        return wrapper
    return decorator

@app.get("/reports")
@require_scope("reports:read")
def reports():
    return jsonify(user=g.claims["sub"], data=["q1", "q2"])

if __name__ == "__main__":
    app.run(port=8000)
```

## 🟨 JavaScript Example

Generating a PKCE pair and building the authorization URL, then exchanging the code (Node 18+, no dependencies):

```javascript
import crypto from "node:crypto";

const config = {
  authEndpoint: "https://auth.example.com/authorize",
  tokenEndpoint: "https://auth.example.com/oauth/token",
  clientId: "my-client-id",
  redirectUri: "http://localhost:3000/callback",
  scope: "openid profile reports:read offline_access",
};

// base64url without padding, as required by RFC 7636
const b64url = (buf) => buf.toString("base64url");

export function createAuthRequest() {
  const verifier = b64url(crypto.randomBytes(32));
  const challenge = b64url(crypto.createHash("sha256").update(verifier).digest());
  const state = b64url(crypto.randomBytes(16)); // CSRF protection

  const url = new URL(config.authEndpoint);
  url.search = new URLSearchParams({
    response_type: "code",
    client_id: config.clientId,
    redirect_uri: config.redirectUri,
    scope: config.scope,
    state,
    code_challenge: challenge,
    code_challenge_method: "S256",
  }).toString();

  // Persist verifier + state in the user's session, never in the URL
  return { url: url.toString(), verifier, state };
}

export async function exchangeCode({ code, returnedState, verifier, state }) {
  if (returnedState !== state) throw new Error("State mismatch: possible CSRF");

  const res = await fetch(config.tokenEndpoint, {
    method: "POST",
    headers: { "Content-Type": "application/x-www-form-urlencoded" },
    body: new URLSearchParams({
      grant_type: "authorization_code",
      client_id: config.clientId,
      code,
      redirect_uri: config.redirectUri,
      code_verifier: verifier, // proves we started this flow
    }),
  });
  if (!res.ok) throw new Error(`Token exchange failed: ${res.status}`);
  return res.json(); // { access_token, refresh_token, expires_in, ... }
}
```

## ⚖️ When To Use / When To Avoid

| Situation | Verdict |
|---|---|
| Third-party apps accessing your API on behalf of users | ✅ OAuth 2.0 Authorization Code + PKCE |
| Microservices verifying identity without a central lookup | ✅ JWT access tokens with JWKS |
| Machine-to-machine calls | ✅ Client Credentials grant |
| Simple first-party web app with one server | ⚠️ Server-side sessions are simpler and revocable |
| Need instant logout or revocation | ⚠️ Use opaque tokens plus introspection, or very short JWT TTLs |
| Storing tokens in `localStorage` | ❌ XSS exposes them; use a BFF with cookies |
| Using JWTs as long-lived session cookies | ❌ You've rebuilt sessions, badly |

My opinion: if you don't have multiple clients or services, don't build an OAuth server. Use sessions. If you do need OAuth, **buy rather than build** (Auth0, Keycloak, Cognito, Ory). Writing your own authorization server is how security incidents happen.

## 📚 Further Reading

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://datatracker.ietf.org/doc/html/rfc6749)
- [RFC 7636: Proof Key for Code Exchange (PKCE)](https://datatracker.ietf.org/doc/html/rfc7636)
- [RFC 8725: JSON Web Token Best Current Practices](https://datatracker.ietf.org/doc/html/rfc8725)
- [OAuth 2.0 Security Best Current Practice](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-security-topics)
- [PyJWT Documentation](https://pyjwt.readthedocs.io/en/stable/)

---
*Auto-generated by [Daily Dev Insights Bot](https://github.com) · Powered by Claude AI*