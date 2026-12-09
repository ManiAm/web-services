# Rate Limiting

Rate limiting controls how many requests a client can send to an API within a given time period. For example, an API might allow each client up to 100 requests per minute. Once the client exhausts its allowed request budget, subsequent requests may be rejected with HTTP `429 Too Many Requests` or delayed, depending on the rate limiting policy. Without rate limiting, a single client — whether malicious, misconfigured, or simply too aggressive — can consume enough server resources to degrade the experience for everyone else.

<img src="../pics/rate_limitter.webp" alt="Rate limiter rejecting excess requests" width="550">

## Why Rate Limiting Matters

Rate limiting serves four main goals:

- **Abuse mitigation.** Attackers use automated tools to flood APIs with requests — trying thousands of stolen passwords (credential stuffing), scraping data, launching denial-of-service (DoS) attacks, or brute-forcing login endpoints. Rate limiting caps how many requests any single source can send, making these attacks far less effective. It is usually combined with other defenses such as Web Application Firewalls (WAFs) and bot detection.

- **Fairness.** Without limits, a single heavy client — the "noisy neighbor" — can consume a disproportionate share of server resources, causing slowdowns or failures for everyone else. Rate limiting ensures that resources are shared fairly across all clients. For example, [GitHub enforces 5,000 API requests per hour per authenticated user](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api), so that one developer cannot starve the API at the expense of others.

- **Capacity protection.** Servers have finite CPU, memory, and database connections. Without rate limits, traffic can grow until the server slows down or crashes. Production systems typically use two layers of limits to prevent this:

    - **Per-client limits** cap how fast any single client can send requests. In the diagram below, each client is limited to 100 requests per second. This prevents one client from monopolizing the server. However, per-client limits alone are not enough. If 100 clients each send 100 requests per second, the aggregate traffic is 10,000 requests per second — far more than the server can handle.

    - **Global rate limits** solve this by capping the total traffic the server accepts — in the diagram, 1,000 requests per second — regardless of who sends it. Once that total is reached, additional requests are rejected even if individual clients are within their own limits.

    <img src="../pics/capacity-protection.png" alt="Per-client limits and global rate limit protecting a backend application" width="500">

    Rate limiting controls the rate of incoming requests but does not directly control the number of requests being processed simultaneously. A global limit of 1,000 requests per second may still overwhelm a server if each request is computationally expensive. Production systems may also use concurrency limits (simultaneous in-flight requests), bounded queues, backpressure, and load shedding to protect server capacity.

    > Application-level rate limiting alone cannot protect against distributed denial-of-service (DDoS) attacks that saturate the network connection — upstream network-level protection is needed for that.

- **Monetization and plan controls.** Many APIs use rate limits to differentiate service tiers: free users get lower limits, paying customers get higher ones. This ties infrastructure usage directly to revenue. A *rate limit* controls request frequency (e.g., 100 requests per second), while a *usage quota* controls cumulative consumption over a longer period (e.g., 100,000 requests per month). Commercial APIs often combine both — for example, free users might get 1,000 requests per day with a maximum burst of 10 per second, while Enterprise clients get higher limits on both dimensions.

## Deployment Topology

In a typical production deployment (without a separate API gateway or microservices), requests pass through a reverse proxy before reaching the application:

```text
Client  →  Reverse Proxy (e.g. Nginx)  →  Application Server  →  Application
```

Rate limiting can be applied at two layers in this topology, each with different visibility into the request.

### Layer 1: Reverse Proxy

The reverse proxy sits in front of the application. When a request arrives, the proxy can check the client's IP address and decide whether to let it through or reject it — before the application ever sees it. For example, Nginx provides a [`limit_req`](https://github.com/ManiAm/web-infrastructure/blob/master/docs/21_nginx_rate_limiting.md) directive for this purpose.

This makes it the first line of defense:

- **Fast and cheap** — rejected requests never reach the application, so no worker or database time is wasted.
- **Application-independent** — the proxy handles rate limiting on its own, with no knowledge of your application's code or database.
- **Catches basic abuse early** — denial-of-service (DoS) floods, brute-force attempts, and automated scanning are blocked before they touch your code.

The proxy can also rate limit by other values in the HTTP request, such as URL paths, headers, or cookies. However, in a basic reverse proxy configuration, these values are not necessarily authenticated. Without additional authentication mechanisms, the proxy does not know whether an API key is valid, which user is logged in, or what subscription plan they are on. Policies that depend on verified identity or business logic are commonly enforced at the application layer or by an authentication-aware API gateway.

### Layer 2: Application — Identity-Based

The application layer is where fine-grained, identity-aware rate limiting happens. After authentication, the application knows the user, the API key, the subscription plan, and the specific endpoint being called. This makes it possible to enforce rules that the reverse proxy cannot:

- "Free-tier API keys are limited to 100 requests per day."
- "Each user can export data at most 3 times per hour."
- "Enterprise clients get 10,000 requests per minute."

The trade-off is that requests have already consumed some resources (network, TLS handshake, routing) before reaching this layer.

### Why Both Layers?

|                       | Reverse Proxy                     | Application |
|-----------------------|-----------------------------------|-------------|
| **Where it runs**     | In front of the app               | Inside the application |
| **What it knows**     | IP address, URL, headers, cookies (not authenticated in a basic configuration) | Authenticated user, validated API key, subscription plan |
| **Best for**          | Blocking floods cheaply using request metadata | Per-user, per-key, and per-plan limits based on verified identity |
| **Cost of rejection** | Very low (request never reaches the app) | Higher (request is already parsed and authenticated) |

Production systems commonly combine coarse-grained rate limiting at the network edge or reverse proxy with fine-grained, identity-aware rate limiting at the application or API gateway layer.

## What to Rate Limit By

Rate limits are not always applied at the same granularity. The "entity" you rate limit by determines who shares a counter. Choosing the right entity depends on what your application knows about the caller at the point where the limit is enforced.

### 1. By IP Address (`per-IP`)

The most basic approach: each unique IP address is treated as a separate entity. This works well for unauthenticated traffic where you do not yet know who the user is. It is the approach used by Nginx and most reverse proxies.

**Drawbacks:**
- Many legitimate users can share a single IP (corporate networks, NAT (Network Address Translation) gateways, mobile carriers). A limit of "100 requests per minute per IP" could throttle an entire office.
- Attackers can use botnets with thousands of IPs to bypass per-IP limits.

IP limiting is simple and useful for first-line defense, but insufficient for fine-grained control.

### 2. By API Key (`per-key`)

Every client application or developer is issued an API key, and quotas are tied to that key. This is the standard approach for SaaS providers and monetized APIs.

**Why it works well:**
- Keys are unique to the client, unlike shared IP addresses.
- Keys align naturally with billing — different subscription plans can map to different key limits.
- Revocation is straightforward — if a key is abused, you disable that one key without affecting other clients.

**Example:** A SaaS platform issues each developer an API key with a limit of 50 requests per second. If a developer's key exceeds that rate, only that key is throttled — other developers are unaffected.

### 3. By User Account (`per-user`)

For authenticated applications, rate limiting can be tied to the user identity — extracted from an OAuth token, a JSON Web Token (JWT), a session cookie, or a similar credential. A single user may hold multiple API keys (e.g., one for a mobile app and one for a CLI tool), so per-user limiting aggregates all of that user's traffic under one counter.

This ensures fairness across users regardless of which device, IP, or API key they use. It prevents a single account from consuming disproportionate resources.

**Example:** [GitHub's REST API](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api) allows 60 requests per hour for unauthenticated requests (by IP) and typically 5,000 requests per hour for authenticated requests (by user).

### 4. By Account or Organization (`per-account`)

Some APIs enforce a single shared limit across all API keys, users, or applications belonging to the same account or organization. This is the broadest scope — it prevents an organization from multiplying its effective rate by creating additional keys or user accounts.

**Example:** [Stripe](https://docs.stripe.com/rate-limits) enforces a global rate limit of 100 requests per second per account in live mode. All API keys on the same Stripe account share that limit — if one integration consumes 80 requests per second, all other integrations on the same account share the remaining 20.

### Summary

| Entity             | Tracks by                               | Best for                                    | Limitations |
|--------------------|-----------------------------------------|---------------------------------------------|---|
| **IP address**     | Trusted client IP address               | Unauthenticated traffic, first-line defense | Shared IPs, easy to rotate |
| **API key**        | Validated API key identifier            | Monetized APIs, SaaS platforms              | Key leakage; multiple keys per user may need separate handling |
| **User account**   | Authenticated user ID (JWT, OAuth, session) | Multi-user apps, fairness across users  | Requires authentication |
| **Account / org**  | Resolved account or organization ID     | Multi-key organizations, shared budgets     | Requires account resolution from key or token |

> **Important:** A rate limiter should not blindly use arbitrary values from `X-API-Key` or `Authorization` headers as identities. Clients could generate random credentials to bypass per-key limits or create excessive counter entries. Identity-based rate limits should rely on validated identities. Additionally, avoid storing raw API secrets in rate limiting counters or logs.

> **Important:** When an application is deployed behind a reverse proxy or load balancer, the original client IP must be obtained using properly configured, trusted proxy headers such as `X-Forwarded-For`. Arbitrary client-supplied forwarding headers must not be trusted, as attackers could spoof their IP address to bypass rate limits.

## Tying Limits to Subscription Plans

The previous section covered *whose* traffic is being counted — by IP address, API key, user, or account. A subscription plan answers a different question: *how much* traffic is that identity allowed?

The plan is a policy applied on top of an identity. For example, a "free" plan and a "pro" plan might both track the same API key, but the pro plan allows far more requests. This is how most commercial APIs monetize access.

**How it works in practice:**

1. The client sends a request with an API key or authentication token.
2. The application resolves the associated plan (free, pro, enterprise) — typically from a cache, a validated token claim, or a database lookup.
3. The plan defines the rate limit (e.g., free: 100/day, pro: 10,000/day, enterprise: 100,000/day).
4. The application checks the counter for that identity (usually stored in a fast in-memory data store like Redis) and either allows the request or returns `429`.

**Real-world example:** [OpenAI's API](https://developers.openai.com/api/docs/guides/rate-limits) has usage tiers — Build, Launch, and Grow — with rate limits that increase at each tier:

| Tier   | Qualification           | RPM (Requests Per Minute) | TPM (Tokens Per Minute) |
|--------|-------------------------|---------------------------|---|
| Free   | Allowed geography       | —                         | — |
| Build  | $5 in total purchases   | 5,000                     | 1,000,000 |
| Launch | $100 in total purchases | 10,000                    | 4,000,000 |
| Grow   | $500 in total purchases | 15,000                    | 40,000,000 |

OpenAI enforces these limits at the organization and project level rather than per individual user — consistent with the per-account approach described earlier.

> **Note:** The RPM and TPM values above are the published standard limits for the Astra, Sol, and Terra model families. Other model families may have different limits. These numbers can change — refer to the [official documentation](https://developers.openai.com/api/docs/guides/rate-limits) for current values.

The key takeaway is that this structure ties infrastructure costs directly to revenue. Free-tier users are constrained to prevent abuse, while paying customers get progressively higher limits as they spend more.

## Server-Side Responses to Rate Limits

When a client exceeds the rate limit, the server must decide how to respond.

### Silent Drop

The server discards excess requests without sending any response. Depending on the implementation, the client may experience a timeout, a connection closure, or a connection reset. This minimizes server load because there is no response to generate. However, it creates a poor developer experience — the client has no way to distinguish a rate limit from a network failure.

Silent drops are sometimes used in UDP-based services (such as DNS) or at the firewall level, but they are uncommon in REST APIs because they make debugging difficult.

### Reject with 429 Status Code

The most common approach. When a client exceeds the rate limit, the server returns HTTP `429 Too Many Requests`. This gives the client a clear, explicit signal — it knows exactly why the request was rejected and can decide when to retry.

This is the approach used by most major APIs, including [GitHub](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api), [Stripe](https://docs.stripe.com/rate-limits), and [OpenAI](https://developers.openai.com/api/docs/guides/rate-limits).

> **Note:** Although `429` is the standard status code for rate limiting, not every implementation uses it. Nginx's `limit_req` module returns `503 Service Unavailable` by default (configurable to 429 via the `limit_req_status` directive). GitHub may return either `403 Forbidden` or `429 Too Many Requests` depending on which limit was hit.

#### Rate Limit Response Headers

Along with the `429` status code, servers often include response headers that tell the client how many requests are allowed, how many remain, and when to retry. These headers help the client adjust its behavior without guessing.

| Header                    | Status                  | Description                                                |
|---------------------------|-------------------------|------------------------------------------------------------|
| `Retry-After`             | Standard (RFC 9110)     | Seconds (or HTTP date) indicating the minimum wait before retrying. |
| `X-RateLimit-Limit`       | Non-standard convention | Maximum requests allowed in the current window.            |
| `X-RateLimit-Remaining`   | Non-standard convention | Requests still available in the current window.            |
| `X-RateLimit-Reset`       | Non-standard convention | When the rate limit window resets (seconds or UNIX timestamp).  |

[RFC 6585](https://www.rfc-editor.org/rfc/rfc6585) defines the `429` status code but makes the `Retry-After` header optional. The `X-RateLimit-*` headers are a widely adopted convention, not part of any standard. Header names can vary across providers — for example, OpenAI uses `x-ratelimit-limit-requests` and `x-ratelimit-limit-tokens` to separate request and token limits.

> **Note:** The IETF is working on standardizing `RateLimit` and `RateLimit-Policy` HTTP fields ([draft-ietf-httpapi-ratelimit-headers](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/)), though as of December 2026 these remain an Internet-Draft, not a finalized RFC.

> **Note:** Nginx's built-in `limit_req` module does not add these headers automatically — it exposes only a [`$limit_req_status`](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html#var_limit_req_status) variable (`PASSED`, `DELAYED`, or `REJECTED`) with no access to remaining counts or reset times. Static values like `Retry-After: 60` can be added manually with `add_header`, but dynamic `X-RateLimit-Remaining` and `X-RateLimit-Reset` values require either a [third-party module](https://www.getpagespeed.com/server-setup/nginx/nginx-redis-rate-limit-module) or Lua scripting. In practice, these headers are most commonly provided by application-level rate limiting libraries — such as [SlowApi](25_rate_limiting_fastapi.md#what-happens-when-the-limit-is-exceeded) (FastAPI) or [Flask-Limiter](https://github.com/ManiAm/web-applications/blob/master/docs/23_flask_limiter.md#what-happens-when-the-limit-is-exceeded) (Flask) — which have direct access to the counter state.

### Throttle (Queue / Delay)

Instead of rejecting excess requests, the server queues them and processes them at a controlled rate. For example, with a "1 request per second" policy, if a client sends 5 requests at once, the server accepts them but processes them at 1-second intervals. The client receives responses, but with added latency.

This smooths out bursts and reduces the chance of client-side errors. The trade-off is increased latency and server-side resource usage for maintaining the queue.

In [Nginx](https://blog.nginx.org/blog/rate-limiting-nginx), the `burst` parameter implements this. For example, `burst=5` queues up to 5 excess requests and releases them one at a time at the configured rate. Adding `nodelay` (e.g., `burst=5 nodelay`) forwards all burst requests immediately instead of queuing them, but the burst capacity must still recover before accepting new bursts. Requests that exceed both the rate and the burst capacity are rejected.

### Temporary Block or Ban

For repeated or severe violations, the server blocks the offending client entirely for a fixed period (e.g., 5 minutes, 1 hour). This goes beyond rejecting individual requests — it cuts off all traffic from the abusive source. It is useful for stopping credential stuffing, brute-force attacks, or sustained scraping.

Bans typically apply at the API key, user account, or IP level. They must be enforced carefully to avoid collateral damage (for example, banning a shared corporate IP could block all employees behind that NAT).

## Client-Side Strategies for Handling Rate Limits

When a client receives a `429 Too Many Requests` response, it needs to make three decisions: *should I retry?*, *how long should I wait?*, and *when should I stop?* A well-behaved client addresses all three.

### Should the Request Be Retried?

Before retrying, the client should check whether a retry is appropriate and safe.

- **Retry eligibility.** Not every `429` should be retried automatically. A rate limit on request frequency (e.g., "100 requests per minute") is typically transient and worth retrying after a wait. But an exhausted billing quota (e.g., "you have used all 10,000 requests for this month") or a hard spending limit may require user intervention, not an automatic retry.

- **Idempotency.** When retrying non-idempotent operations such as POST or PATCH requests, the client should use server-supported idempotency keys to prevent duplicate operations. Without such protection, a retried payment or order creation could be processed twice. PUT and DELETE are defined as idempotent by HTTP (repeating an identical request has the same intended effect on server state as executing it once), although safe retry behavior still depends on the server implementing these methods correctly.

### How Long Should the Client Wait?

If the request is eligible for a retry, the client should determine how long to wait before sending it again.

- **Respect the `Retry-After` header.** If the server includes a `Retry-After` header, the client should wait at least the specified duration before retrying. This is the most reliable approach since the server is communicating the recommended wait time directly. Note that honoring `Retry-After` does not guarantee the next request will succeed — the client should still be prepared for another `429`.

- **Exponential backoff.** If no `Retry-After` header is present, the client should wait progressively longer between retries (e.g., 1s, 2s, 4s, 8s). This prevents the client from repeatedly hitting the limit at a constant rate, giving the server time to recover.

- **Jitter.** To avoid many clients retrying at exactly the same time (the "thundering herd" problem), a random variation is added to backoff intervals. For example, instead of exactly 8 seconds, wait between 6 and 10 seconds. This spreads retries across time and reduces load spikes.

### When Should the Client Stop Retrying?

- **Maximum retry limit.** To prevent infinite loops, the client should cap the number of retries (e.g., at most 5 attempts) before giving up and surfacing the error. This avoids client-side resource exhaustion and prevents a single request from blocking the client indefinitely.

> These strategies are covered in more detail in [Retry, Backoff, and Jitter](27_retry_backoff_jitter.md).

---

[← Previous: Pagination](23_pagination.md) | [Next: Rate Limiting in FastAPI →](25_rate_limiting_fastapi.md)
