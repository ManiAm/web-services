# Deployment

A FastAPI application can run in two very different configurations: a production deployment that serves real clients, and a local development mode used while writing and testing code. This section describes both and explains why this series uses development mode throughout.

## Production

In production, a FastAPI application runs under a production-grade ASGI server such as Uvicorn. In a typical deployment, the application server sits behind a reverse proxy and, optionally, a CDN. Each layer serves a specific purpose.

<img src="../pics/web-service-production.png" alt="segment" width="850">

This stack will look familiar if you have read the [Web Applications deployment](https://github.com/ManiAm/web-applications/blob/master/docs/02_deployment.md) section. The same infrastructure layers — CDN, reverse proxy, and application server — appear in both. In this deployment, an ASGI server (Uvicorn) replaces the WSGI server (Gunicorn), enabling asynchronous event-loop concurrency. For APIs, the CDN often focuses more on security and connection optimization than on static asset delivery, and each layer's responsibilities shift accordingly.

### API Clients

In a traditional web application deployment, the client is typically a **web browser**. The browser renders HTML, stores and sends cookies, executes JavaScript, enforces security policies like the same-origin policy, and provides a familiar, standardized environment. In a web service deployment, the client can be **any software capable of communicating over HTTP** — a mobile app, another backend service, a command-line tool like `curl`, a testing tool like Postman, or frontend JavaScript making API calls. REST API clients are covered in detail in [REST API Client](06_rest_client.md).

Unlike a web application, a web service cannot assume that a browser or a human is on the other end. Every response must be something that code can parse and act on. For example, when a user visits a web application without logging in, the server typically redirects the browser to a login page. An API cannot do that — there is no browser to show a page to. Instead, the API returns a `401 Unauthorized` status code, and the client decides what to do next. Similarly, instead of an HTML error page, an API returns a structured JSON error that the calling code can read and handle. This distinction shapes many of the design decisions covered later in this series.

### CDN (Content Delivery Network)

A CDN is a geographically distributed network of edge servers. When a client makes a request, the CDN directs it to a suitable edge server — typically one nearby in terms of network latency — rather than sending it directly to the origin.

For **web applications**, CDNs primarily cache static assets — images, stylesheets, JavaScript files, and fonts. The benefit is straightforward: the same files are requested by thousands of browsers, and caching them at the edge avoids hitting the origin repeatedly.

For **web APIs**, the picture is different. Most API responses are dynamic, authenticated, or user-specific, and should **not** be cached. However, a CDN still provides value for APIs in several ways:

- **TLS termination at the edge** — the TLS handshake happens at a nearby edge server instead of traveling to the origin, reducing connection latency.
- **DDoS protection and WAF** — the CDN absorbs volumetric attacks and applies web application firewall rules before traffic reaches the origin.
- **Connection optimization** — edge servers can reuse persistent connections to the origin and, when supported by the protocol, multiplex multiple requests over a single connection, reducing connection establishment overhead.
- **Caching public, read-only endpoints** — a small subset of API endpoints may return identical data for all callers (e.g., product catalogs, configuration data, public search results). These can be cached at the edge with short TTLs and explicit `Cache-Control` headers.

As a safe default, avoid caching write operations and authenticated or user-specific responses at shared caches such as CDNs. Only enable edge caching for public GET endpoints that you have explicitly opted into.

> CDNs are covered in [Content Delivery Networks](https://github.com/ManiAm/web-infrastructure/blob/master/docs/28_cdn.md) in the Web Infrastructure series.

### Reverse Proxy

The reverse proxy is the entry point to the origin infrastructure. Based on its configuration, it can handle several responsibilities:

- **Request forwarding** — passes requests to the application server
- **Load balancing** — distributes requests across multiple application server instances
- **TLS termination** — handles TLS connections and decrypts incoming HTTPS traffic, allowing requests to be forwarded to backend services over HTTP or re-encrypted HTTPS
- **Buffering** — absorbs slow client connections so the application server is not held up waiting for data to arrive or be sent
- **WebSocket proxying** — forwards WebSocket upgrade requests and maintains the persistent connection between the client and the application server
- **Rate limiting** — limits the rate of incoming requests to protect backend services from excessive traffic and abuse

Unlike in a web application deployment, the reverse proxy typically does not serve static assets here — its primary role is forwarding API requests to backend application servers.

> Reverse proxies are covered in [Reverse Proxy](https://github.com/ManiAm/web-infrastructure/blob/master/docs/15_reverse_proxy.md) in the Web Infrastructure series.

### Application Server

The application server — commonly **Uvicorn** — hosts and executes the FastAPI application. Uvicorn implements ASGI (Asynchronous Server Gateway Interface), the async equivalent of WSGI (Web Server Gateway Interface). Both are Python calling conventions, not network protocols — Uvicorn invokes FastAPI through Python function calls, just as Gunicorn invokes Flask.

**How a single worker handles requests.** Uvicorn runs an **event loop** that can process many requests at the same time. When a route handler defined with `async def` reaches an I/O operation — such as a database query or an HTTP call to another service — it yields control back to the event loop, which picks up another waiting request. When the I/O completes, the handler resumes. FastAPI also runs ordinary `def` route handlers in a thread pool so they do not block the event loop. The result is that a single Uvicorn worker can handle many concurrent requests, unlike Gunicorn's default synchronous worker, which processes one request at a time.

**Scaling with multiple workers.** Uvicorn's `--workers` option starts multiple worker processes, each running its own event loop. This spreads work across multiple CPU cores while each worker independently handles concurrent requests. On a standalone server, one worker per CPU core is a reasonable starting point, but the optimal number depends on the workload and available memory.

```bash
uvicorn main:app --host 127.0.0.1 --port 8000 --workers 4
```

| Feature | Gunicorn (sync WSGI worker) | Uvicorn (ASGI) |
|---------|-----------------|----------------|
| Interface | WSGI | ASGI |
| Concurrency per worker | One request at a time | Concurrent requests (async event loop and thread pool) |
| Worker model | Pre-fork (master + workers) | Spawn (multiple worker processes) |
| WebSocket support | No | Yes |
| Typical use | Flask, Django (WSGI) | FastAPI, Starlette |

This comparison focuses on Gunicorn's default synchronous WSGI worker. Gunicorn also supports other worker types, including threaded and ASGI workers.

> Gunicorn's worker model and WSGI are covered in [Gunicorn](https://github.com/ManiAm/web-infrastructure/blob/master/docs/12_gunicorn.md) and [Python Gateway Interfaces](https://github.com/ManiAm/web-infrastructure/blob/master/docs/11_python_gateway.md) in the Web Infrastructure series.

### Request Flow

Putting it all together, here is how a request travels through a production API deployment:

1. A client sends an HTTP request to the API endpoint (for example, `https://api.example.com/v1/users`).

2. If a **CDN** is in the path, it may serve a cached response for public GET endpoints. For most API requests, the CDN passes the request through to the origin.

3. The request reaches the **reverse proxy** (Nginx), which terminates TLS if the incoming connection uses HTTPS, buffers the request, and forwards it to the application server. If multiple backend instances are configured, the reverse proxy distributes requests across them.

4. A **Uvicorn worker** receives the request and invokes the FastAPI application through ASGI. FastAPI validates the request (path parameters, query parameters, request body) against the declared types, executes the route handler, and constructs a JSON response.

5. The response travels back through the same chain: Uvicorn → reverse proxy → (CDN) → client.

Not every deployment includes a CDN. A single FastAPI service behind Nginx and Uvicorn is a common and valid production architecture.

> The infrastructure layers are covered in detail in the [Web Infrastructure](https://github.com/ManiAm/web-infrastructure) series. This series focuses on what happens inside FastAPI — the application logic that runs in step 4.

## Development

For local development, Uvicorn provides an auto-reload mode:

```bash
uvicorn main:app --reload
```

or equivalently, using the FastAPI CLI:

```bash
fastapi dev main.py
```

Both commands run the FastAPI application using Uvicorn. A reload supervisor watches for changes to source files and automatically restarts the application process when changes are detected.

Unlike Flask, which typically uses a different server for development (Werkzeug) and production (Gunicorn), FastAPI uses Uvicorn in both environments. The difference is how the server is configured.

### Why This Series Uses It

For this series, development mode is the right choice. The focus is on application-level concepts — API design, authentication, validation, and testing — rather than deployment infrastructure. Running `uvicorn main:app --reload` keeps the examples simple and allows code changes to take effect automatically.

---

[← Previous: Introduction](01_introduction.md) | [Next: Web API Technologies →](03_web_api_technologies.md)
