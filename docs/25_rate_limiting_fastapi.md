# Rate Limiting in FastAPI

[Rate Limiting](24_rate_limiting.md) covers the concepts — why rate limiting matters, where to enforce it, what to limit by, and how servers and clients should handle limits. This document covers application-level rate limiting in FastAPI: the library options available and how to use the most common one.

As described in [Rate Limiting — Deployment Topology](24_rate_limiting.md#deployment-topology), application-level rate limiting runs inside the application where it has access to authentication tokens, user accounts, API keys, and request bodies. This lets it enforce per-user, per-key, and per-plan limits that a reverse proxy like Nginx cannot.

## FastAPI Rate Limiting Libraries

Several Python libraries can add rate limiting to a FastAPI application:

| Library | First Release | API Style | Algorithms | Backends | Notes |
|---|---|---|---|---|---|
| [SlowApi](https://pypi.org/project/slowapi/) | Feb 2020 | Decorator | Fixed window, moving window, sliding window counter | Redis, Memcached, in-memory | Adapted from [Flask-Limiter](https://github.com/ManiAm/web-applications/blob/master/docs/23_flask_limiter.md). Built on [`limits`](https://pypi.org/project/limits/). ~24M downloads/month. |
| [fastapi-limiter](https://pypi.org/project/fastapi-limiter/) | ~2021 | Dependency (`Depends()`) | Sliding window, GCRA | In-memory, Redis, PostgreSQL, SQLite | Built on [`pyrate-limiter`](https://pypi.org/project/pyrate-limiter/). No `request: Request` requirement. |
| [throttled-py](https://pypi.org/project/throttled-py/) | Mar 2025 | Decorator | Fixed window, sliding window, token bucket, leaky bucket, GCRA | Redis, in-memory | High-performance. Official FastAPI extra. OpenTelemetry hooks. |
| [fastapi-limitex](https://pypi.org/project/fastapi-limitex/) | Jul 2026 | Both decorator and dependency | Fixed window, sliding window, moving window, token bucket | In-memory, Redis, Memcached, SQLite | Combines SlowApi and fastapi-limiter styles. Escalating bans, runtime-editable limits. |
| [ratelink](https://pypi.org/project/ratelink/) | Feb 2026 | Both | 6 algorithms | Memory, Redis, PostgreSQL, DynamoDB, MongoDB | Also supports Flask, Django, aiohttp. Very new with limited adoption. |

For most FastAPI applications, **SlowApi** is the recommended starting point due to its maturity, Flask-Limiter heritage, production track record, and large community. The rest of this document covers SlowApi.

## Installation

```bash
pip install slowapi
```

## Rate Limit Syntax

SlowApi uses human-readable strings to define limits. These strings appear throughout the examples in this document:

| Example          | Meaning                   |
|------------------|---------------------------|
| `"5 per minute"` | 5 requests per minute     |
| `"100 per hour"` | 100 requests per hour     |
| `"1000 per day"` | 1000 requests per day     |
| `"1 per second"` | 1 request per second      |
| `"10/minute"`    | 10 per minute (shorthand) |

You can combine multiple limits in a single decorator — for example, `"200 per day, 50 per hour"` enforces both a daily cap and a stricter hourly cap at the same time.

## Basic Setup

Setting up SlowApi requires three steps: creating a limiter, registering it on the app, and adding the exception handler.

```python
from fastapi import FastAPI, Request
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded

limiter = Limiter(key_func=get_remote_address)

app = FastAPI()
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)
```

| Step | What it does |
|------|--------------|
| `Limiter(key_func=get_remote_address)` | Creates the limiter, identifying clients by IP address |
| `app.state.limiter = limiter` | Stores the limiter on the app so the middleware and decorators can find it |
| `app.add_exception_handler(...)` | Ensures that a `RateLimitExceeded` exception returns a `429` response instead of a `500` |

`get_remote_address` tells SlowApi to identify each client by their IP address. This is the simplest setup and sufficient for many use cases.

## Limiting Specific Routes

Apply rate limits to individual endpoints using the `@limiter.limit()` decorator:

```python
@app.get("/login")
@limiter.limit("5/minute")
async def login(request: Request):
    return {"status": "ok"}

@app.get("/search")
@limiter.limit("30/minute")
async def search(request: Request):
    return {"results": []}
```

The login route allows only 5 requests per minute from each IP. The search route allows 30.

> **Important:** Two rules you must follow, or rate limiting will silently fail:
>
> 1. Every rate-limited endpoint **must** include `request: Request` in its function signature. SlowApi uses this parameter to identify the caller. If it is missing, the limiter cannot hook into the request and the endpoint will not be rate limited — with no error at import time or in tests that do not exercise the route.
>
> 2. The route decorator (`@app.get(...)` or `@router.get(...)`) must come **above** the `@limiter.limit()` decorator. Reversing the order causes the limiter to silently fail.
>
> Correct:
> ```python
> @app.get("/items")       # ← route decorator on top
> @limiter.limit("10/minute")
> async def get_items(request: Request):
>     ...
> ```
>
> Incorrect:
> ```python
> @limiter.limit("10/minute")
> @app.get("/items")       # ← wrong order
> async def get_items(request: Request):
>     ...
> ```

## Default Limits

Instead of decorating every route individually, you can set a default limit that applies to all routes:

```python
limiter = Limiter(
    key_func=get_remote_address,
    default_limits=["200 per day", "50 per hour"],
)
```

**How counters work:** Each route keeps its own counters. So `"50 per hour"` means a single IP can make 50 requests per hour *to `/login`*, another 50 to `/search`, another 50 to `/items`, and so on — the budgets are independent.

> **Note:** By default, `@limiter.limit()` **replaces** the `default_limits` for that route — it does not add to them. To keep both, pass `override_defaults=False`:
>
> ```python
> @app.get("/search")
> @limiter.limit("10/minute", override_defaults=False)
> async def search(request: Request):
>     ...
> ```

## Application-Wide Limits

If you want one shared budget across the entire application (not per route), use `application_limits` together with the `SlowAPIMiddleware`:

```python
from slowapi.middleware import SlowAPIMiddleware

limiter = Limiter(
    key_func=get_remote_address,
    default_limits=["50 per hour"],           # each route gets this limit
    application_limits=["500 per day"],       # shared across ALL routes
)

app = FastAPI()
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)
app.add_middleware(SlowAPIMiddleware)
```

| Parameter            | Scope      | Example effect |
|----------------------|------------|----------------|
| `default_limits`     | Per route  | Each route allows 50 req/hour independently |
| `application_limits` | Entire app | 500 req/day total, no matter which routes |

> **Note:** `application_limits` requires `SlowAPIMiddleware` to be registered. Without the middleware, only `default_limits` and per-route `@limiter.limit()` decorators are enforced.

## Multiple Limits on One Route

You can apply more than one threshold to a single endpoint:

```python
@app.get("/search")
@limiter.limit("10/minute")
@limiter.limit("100/hour")
async def search(request: Request):
    return {"results": []}
```

Both limits apply. The client must stay within both the per-minute and per-hour thresholds.

## Shared Limits Across Routes

Sometimes multiple endpoints should share a single counter. For example, a group of write endpoints that together should not exceed a combined limit:

```python
@app.post("/orders")
@limiter.shared_limit("20/minute", scope="write_ops")
async def create_order(request: Request):
    return {"order": "created"}

@app.put("/orders/{order_id}")
@limiter.shared_limit("20/minute", scope="write_ops")
async def update_order(request: Request, order_id: int):
    return {"order": "updated"}

@app.delete("/orders/{order_id}")
@limiter.shared_limit("20/minute", scope="write_ops")
async def delete_order(request: Request, order_id: int):
    return {"order": "deleted"}
```

All three endpoints share a single counter under the `"write_ops"` scope. If a client creates 15 orders and updates 5 in the same minute, the combined total of 20 hits the limit — the next request to any of these three endpoints will be rejected.

## Exempting Routes

Some endpoints — like a health check — should not be rate limited:

```python
@app.get("/health")
@limiter.exempt
async def health():
    return {"status": "healthy"}
```

The `@limiter.exempt` decorator excludes the route from both `default_limits` and `application_limits`. Note that exempt routes do not need `request: Request` in their signature.

## Limiting by User, Not Just IP

All the examples so far use `get_remote_address` to identify clients by IP. As explained in [Rate Limiting](24_rate_limiting.md), the real power of application-level rate limiting is keying on information that only the application can see, such as the authenticated user or API key.

IP-based limiting has a blind spot: many users can share one IP (office networks, mobile carriers), and one attacker can rotate across many IPs. SlowApi's `key_func` parameter lets you key the limit on any value the application knows.

### By User Identity

A common pattern is to limit by user identity when authenticated and fall back to IP for anonymous requests:

```python
from slowapi.util import get_remote_address

def get_user_or_ip(request: Request) -> str:
    user = getattr(request.state, "user", None)
    if user is not None:
        return f"user:{user.id}"
    return f"ip:{get_remote_address(request)}"

limiter = Limiter(key_func=get_user_or_ip)
```

The prefixes (`user:`, `ip:`) ensure that a user ID and an IP address never collide in the counter store.

### By API Key

For APIs that authenticate via an API key header:

```python
def get_api_key_or_ip(request: Request) -> str:
    api_key = request.headers.get("x-api-key")
    if api_key:
        return f"key:{api_key}"
    return f"ip:{get_remote_address(request)}"

limiter = Limiter(key_func=get_api_key_or_ip)
```

### Per-Route Key Functions

You can also apply `key_func` to individual routes instead of globally:

```python
@app.get("/export")
@limiter.limit("3/hour", key_func=get_user_or_ip)
async def export_data(request: Request):
    return {"file": "report.csv"}
```

This limits each **user account** to 3 exports per hour, regardless of which IP they connect from.

### What Application-Level Keying Makes Possible

| Key                | Example rule                                          | Why it requires the application |
|--------------------|-------------------------------------------------------|---------------------------------|
| User ID            | "Each user can reset their password 3 times per hour" | Requires authentication state |
| API key            | "Free-tier keys are limited to 100 requests per day"  | Requires looking up the key and its plan |
| User ID + endpoint | "Each user can export data once per day"              | Requires both identity and route context |

## Conditional Exemptions

The `exempt_when` parameter lets you skip rate limiting based on request attributes — without fully exempting the route:

```python
@app.get("/items")
@limiter.limit(
    "10/minute",
    exempt_when=lambda request: request.headers.get("X-Internal") == "true"
)
async def get_items(request: Request):
    return {"items": []}
```

Requests with the `X-Internal: true` header bypass the limit. All other requests are rate limited normally. This is useful for internal services that call your API but should not be throttled.

## Running Behind a Reverse Proxy

When FastAPI runs behind Nginx (as described in [Rate Limiting — Deployment Topology](24_rate_limiting.md#deployment-topology)), `request.client.host` returns the IP address of the **proxy**, not the client. Without additional configuration, all clients would share one rate limit counter.

Configure Nginx to forward the real client IP:

```nginx
location / {
    proxy_pass http://127.0.0.1:8000;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

Then tell Uvicorn to trust the proxy's `X-Forwarded-For` header:

```bash
uvicorn main:app --host 127.0.0.1 --port 8000 \
    --proxy-headers \
    --forwarded-allow-ips=127.0.0.1
```

`--proxy-headers` enables reading `X-Forwarded-For` and `X-Forwarded-Proto`. `--forwarded-allow-ips=127.0.0.1` restricts which source IPs are trusted to set those headers.

> **Security:** Only enable `--proxy-headers` when Uvicorn is actually behind a trusted proxy. Do not use `--forwarded-allow-ips="*"` unless Uvicorn is reachable exclusively through the proxy (for example, via a UNIX socket). Otherwise, attackers can spoof their IP address by sending a forged `X-Forwarded-For` header to bypass rate limits.

## What Happens When the Limit Is Exceeded

When a client exceeds the rate limit, SlowApi raises a `RateLimitExceeded` exception. The registered exception handler converts this into a **429 Too Many Requests** response:

```json
{
    "error": "Rate limit exceeded: 5 per 1 minute"
}
```

### Enabling Rate Limit Headers

By default, no rate limit headers are included. To enable them:

```python
limiter = Limiter(
    key_func=get_remote_address,
    headers_enabled=True,
)
```

With headers enabled, every successful response includes information about the client's remaining budget:

| Header | Meaning |
|---|---|
| `X-RateLimit-Limit` | Maximum requests allowed in the current window |
| `X-RateLimit-Remaining` | Requests remaining in the current window |
| `X-RateLimit-Reset` | UTC timestamp (seconds since epoch) when the window resets |

When a request is rejected with a 429 response, an additional header is included:

| Header | Meaning |
|---|---|
| `Retry-After` | Seconds until the client should retry |

> **Note:** For headers to appear on JSON responses (FastAPI's default), endpoints should include `response: Response` in their signature alongside `request: Request`:
>
> ```python
> @app.get("/items")
> @limiter.limit("10/minute")
> async def get_items(request: Request, response: Response):
>     return {"items": []}
> ```
>
> This allows SlowApi to modify the response headers. If the returned response is not a `Response` instance (for example, a dict that FastAPI serializes), the `Limiter` needs the explicit `response` parameter to inject headers.

### Custom Error Responses

You can customize the 429 response by providing your own exception handler instead of the default `_rate_limit_exceeded_handler`:

```python
from fastapi.responses import JSONResponse
from slowapi.errors import RateLimitExceeded

def custom_rate_limit_handler(request: Request, exc: RateLimitExceeded):
    return JSONResponse(
        status_code=429,
        content={
            "error": "rate_limit_exceeded",
            "message": f"Too many requests. Limit: {exc.detail}",
            "retry_after": exc.retry_after,
        },
        headers={"Retry-After": str(exc.retry_after)},
    )

app.add_exception_handler(RateLimitExceeded, custom_rate_limit_handler)
```

## Storage Backends

By default, SlowApi stores rate limit counters **in memory**. Each Uvicorn worker process maintains its own independent counters, and they are lost when the process restarts. Even on a single server, running Uvicorn with multiple workers (e.g. `uvicorn --workers 4`) means each worker has its own counters — a client could effectively multiply the allowed rate by the number of workers.

For production, use a shared backend like Redis so all workers and servers enforce a consistent budget.

### Redis

Install the Redis client library alongside SlowApi:

```bash
pip install slowapi redis
```

> **Note:** SlowApi's `redis` extra (`slowapi[redis]`) pins `redis>=3.4.1,<4.0.0`. If you need a newer Redis client, install `slowapi` and `redis` as separate packages instead.

Point `storage_uri` to your Redis instance:

```python
limiter = Limiter(
    key_func=get_remote_address,
    storage_uri="redis://localhost:6379",
    default_limits=["200 per day", "50 per hour"],
)
```

The `storage_uri` parameter tells SlowApi where to store its counters. When pointing to a Redis instance, all Uvicorn workers and all application servers share the same counters, so the rate limits are enforced accurately.

To use a specific Redis database, append the database number to the URL:

```python
storage_uri="redis://localhost:6379/1"
```

### Memcached

```python
limiter = Limiter(
    key_func=get_remote_address,
    storage_uri="memcached://localhost:11211",
)
```

### In-Memory Fallback

SlowApi can automatically fall back to in-memory storage if the primary backend (Redis, Memcached) is unavailable:

```python
limiter = Limiter(
    key_func=get_remote_address,
    storage_uri="redis://localhost:6379",
    in_memory_fallback_enabled=True,
)
```

With this setting, if Redis goes down, the limiter continues to work using in-memory counters rather than failing open (allowing all requests) or raising errors.

## Rate Limiting Strategies

SlowApi supports different algorithms for counting requests. The default is `fixed-window`:

| Strategy | How it works |
|---|---|
| `fixed-window` | Counts requests within a fixed-duration window (e.g. one minute starting at 12:00:00, then a new window at 12:01:00). Most memory-efficient, but a client can "burst" around window boundaries — for example, sending 50 requests at 12:00:59 and another 50 at 12:01:00, achieving 100 requests in two seconds while technically staying within a "50 per minute" limit. |
| `moving-window` | Tracks each request's timestamp and enforces a true rolling window. More precise, but uses more storage because it stores a timestamp per request rather than a single counter. |
| `sliding-window-counter` | Approximates a moving window using weighted counters from adjacent fixed windows. A middle ground between memory efficiency and precision. |

```python
limiter = Limiter(
    key_func=get_remote_address,
    strategy="moving-window",
    storage_uri="redis://localhost:6379",
    default_limits=["50 per hour"],
)
```

For most applications, the default `fixed-window` is sufficient. Use `moving-window` when you need precise enforcement — particularly for security-sensitive endpoints like login, password reset, or OTP verification — and are using a shared storage backend like Redis (as described in [Storage Backends](#storage-backends)).

> These algorithms are covered in detail in a [separate project](https://github.com/ManiAm/rate-limiter).

## Using SlowApi with APIRouter

In real applications, routes are typically organized across multiple files using `APIRouter`. SlowApi works with routers — the limiter is shared across the application:

```python
# app/limiter.py
from slowapi import Limiter
from slowapi.util import get_remote_address

limiter = Limiter(
    key_func=get_remote_address,
    storage_uri="redis://localhost:6379",
    default_limits=["100/minute"],
)
```

```python
# app/routers/orders.py
from fastapi import APIRouter, Request
from app.limiter import limiter

router = APIRouter(prefix="/orders")

@router.get("/")
@limiter.limit("30/minute")
async def list_orders(request: Request):
    return {"orders": []}

@router.post("/")
@limiter.limit("10/minute")
async def create_order(request: Request):
    return {"order": "created"}
```

```python
# app/main.py
from fastapi import FastAPI
from slowapi import _rate_limit_exceeded_handler
from slowapi.errors import RateLimitExceeded
from slowapi.middleware import SlowAPIMiddleware

from app.limiter import limiter
from app.routers import orders

app = FastAPI()
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)
app.add_middleware(SlowAPIMiddleware)

app.include_router(orders.router)
```

## Disabling the Limiter

You may want to disable rate limiting entirely in development or testing:

```python
limiter = Limiter(key_func=get_remote_address, enabled=False)
```

You can also toggle it at runtime:

```python
limiter.enabled = False
```

## How It Fits into the Security Picture

| Threat | Defense |
|---|---|
| Brute-force password guessing | Rate limit the login endpoint |
| Denial of service (resource exhaustion) | Prevent individual clients from exhausting application resources |
| Data scraping | Limit how fast data can be retrieved |
| Credential stuffing | Slow down automated tools testing stolen credentials |
| API key abuse | Enforce per-key quotas tied to subscription plans |

Rate limiting is not a complete solution on its own — it works best alongside account lockout policies, multi-factor authentication, and monitoring. But it is the simplest first step to stop automated abuse.

---

[← Previous: Rate Limiting](24_rate_limiting.md) | [Next: Input Validation →](26_input_validation.md)
