# Key-Based Authentication

Key-based authentication is the simplest way to protect an API. The idea is straightforward: the server issues a secret string (a **key**) to the client, and the client sends that key with every request to identify itself. The most common implementation of this pattern is an **API key**.

## API Keys

An API key is a long, randomly generated string that serves as the application's credential for accessing an API.

### How It Works

1. A developer obtains an API key and stores it in the application's configuration.
2. The application includes the key in every request it sends to the API server.
3. The server checks the key — if it is valid, the request is processed; if not, the request is rejected.

The same key is reused for every call. There is no login step and no temporary token — the key itself is the credential, and it remains valid until the developer replaces it or the server invalidates it.

### How Clients Obtain an API Key

Most public APIs (Stripe, OpenAI, Google Cloud, etc.) provide a **developer portal** — a web dashboard where developers can create and manage API keys. The developer logs in to the portal with a username/password or SSO, generates a key, and stores it in the application's configuration. From that point on, the application uses the key for every API call instead of a username and password.

<img src="../pics/api_key_authentication.png" alt="API key authentication workflow" width="1000">

> **Why are some API keys shown only once?** Many portals display the full API key only at the moment it is created. After that, only a masked version is shown (e.g., `live_key_••••••c123`). This reduces the risk of accidental exposure. Providers that store only a cryptographic hash of the key cannot recover the original — if you lose it, you must generate a new one.

API keys can also be provisioned in other ways. An application can create keys programmatically by calling a key-management endpoint (e.g., `POST /api/keys`) — useful for generating a key automatically during customer onboarding. In internal environments, an administrator may generate a key manually and share it through a secrets manager or environment variable.

### Where to Send the Key

The most common ways to send an API key:

| Method | Example | Notes |
| ------ | ------- | ----- |
| **Custom header** | `X-API-Key: abc123` | Common and recommended. Headers do not appear in URLs, reducing exposure through logs and browser history. Sensitive headers should still be redacted from application logs. |
| **Authorization header** | `Authorization: Bearer abc123` | Used by many APIs (OpenAI, Anthropic) that treat the API key as a bearer credential. |
| **Query parameter** | `?api_key=abc123` | Discouraged — the key may appear in server access logs, proxy logs, and browser history. |

> **Always use HTTPS.** API keys are sent as plaintext within the HTTP request. Without HTTPS, anyone monitoring network traffic can intercept the key.

### FastAPI Implementation

FastAPI provides `APIKeyHeader` (and `APIKeyQuery`) in its security utilities to extract API keys from requests. These utilities handle header/query parsing and OpenAPI documentation — the application implements the actual validation logic in a security dependency:

```python
from fastapi import FastAPI, Security, HTTPException, status
from fastapi.security import APIKeyHeader

app = FastAPI()

API_KEYS = {
    "live_key_abc123": "client_acme",
    "live_key_def456": "client_globex",
}

api_key_header = APIKeyHeader(name="X-API-Key")

def verify_api_key(api_key: str = Security(api_key_header)):
    client_id = API_KEYS.get(api_key)
    if client_id is None:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid API key",
        )
    return client_id

@app.get("/data")
def get_data(client_id: str = Security(verify_api_key)):
    return {"message": "Authenticated", "client": client_id}
```

If the `X-API-Key` header is missing, FastAPI returns a `401 Unauthorized` response automatically (with a `WWW-Authenticate: APIKey` header). If the key is present but not in the allowed set, the custom dependency also returns `401 Unauthorized`.

<img src="../pics/fastapi-key.png" alt="segment" width="700">

> **Version note:** FastAPI versions before 0.122.0 returned `403 Forbidden` for a missing API key. Starting with 0.122.0, this was changed to `401 Unauthorized` to align with [RFC 9110](https://datatracker.ietf.org/doc/html/rfc9110#name-401-unauthorized), which requires a `WWW-Authenticate` header on 401 responses.

> **Note:** The dependency returns a client identifier, not the secret key itself. API keys should never be echoed back in responses.

Calling the endpoint:

```bash
curl -H "X-API-Key: live_key_abc123" http://127.0.0.1:8000/data
```

```json
{"message": "Authenticated", "client": "client_acme"}
```

### Key Storage

In the example above, keys are stored in a Python dictionary for clarity. In a real application, the server and client each have their own storage responsibilities.

**Server side** — the server never stores the original key. Instead:

- **Generate keys securely.** Use a cryptographically secure random generator (e.g., `secrets.token_urlsafe(32)` in Python) to produce keys with high entropy.

- **Store hashes, not plaintext keys.** Hash each key before saving it to the database, so a database leak does not expose usable keys. Unlike passwords, API keys are already high-entropy random strings, so a fast cryptographic hash like SHA-256 is sufficient — slow password hashes (bcrypt, Argon2) are not necessary.

- **Associate each key with metadata:** the client it belongs to, rate limit tier, creation date, and permissions.

<img src="../pics/api-key-flow.png" alt="segment" width="700">

**Client side** — the client stores the original key (it needs the actual string to send with requests):

- Store the key in a secrets manager, environment variable, or encrypted configuration — never in source code or version control.

- Never expose the key in logs, API responses, or client-side JavaScript.

### Limitations

API keys are simple but have significant trade-offs:

- **No built-in expiration.** A key stays valid until someone explicitly revokes it. If a key is leaked, the attacker has access until the leak is discovered and the key is replaced.

- **Anyone with the key can use it.** API keys are bearer credentials — the server trusts whoever presents a valid key. There is no built-in way to bind a key to a specific machine or network.

- **No end-user identity.** A key identifies the application or account that created it, not the person using it. If your app has 1,000 users and they all trigger API calls with the same key, the server cannot tell which user made which request.

- **No scopes or permissions.** A standard API key is all-or-nothing — it either grants access or it does not. Fine-grained permissions (e.g., read-only vs. read-write) require custom logic.

- **Rotation is manual.** If a key is compromised, it must be regenerated and redistributed to every client that uses it.

- **Unsafe in client-side code.** API keys embedded in browser JavaScript or distributed mobile apps are visible to anyone who inspects the code. These keys should not be treated as secrets.

### When to Use API Keys

API keys are a good fit when:

- The API does not need to know *who* the user is — only *which application* is calling.
- The use case is simple: rate limiting, usage tracking, or gating access to a public API.
- The client is a backend service or script, not an end user interacting through a UI.

---

[← Previous: Authentication and Authorization](28_authentication_and_authorization.md) | [Next: Token-Based Authentication →](30_token_based_authentication.md)
