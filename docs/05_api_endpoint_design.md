# API Endpoint Design

Before designing individual endpoints, two foundational decisions shape every URL a client will call: where the API is hosted relative to the main website, and how different versions of the API are distinguished.

## Domain Layout

The domain layout determines how an API's base URL relates to the main website. There are two common approaches.

### 1. Path-Based Layout

The API shares the same [origin](./04_rest.md#origin) as the website, distinguished by a path prefix such as `/api/`:

```text
https://my-website.com                ← website
https://my-website.com/api/users      ← API
```

Because both share the same origin, browser requests between them are not cross-origin. Authentication cookies can be shared, provided they are scoped to cover both the frontend and the API.

The trade-off is that the API and frontend share a public host. A reverse proxy, CDN, or load balancer must distinguish between frontend and API traffic using path-based routing. However, both can still be deployed and scaled independently behind that routing layer, with separate caching and security policies applied per path.

### 2. Subdomain-Based Layout

The API is hosted on a dedicated subdomain, giving it a different origin from the website:

```text
https://my-website.com                 ← website
https://api.my-website.com/users       ← API
```

This cleanly separates API traffic from website traffic at the origin level. The API can be deployed on different infrastructure, scaled independently, and given its own caching and security policies.

The trade-off is additional setup. The API subdomain requires its own DNS record and TLS certificate (or coverage through an existing wildcard certificate). Because the frontend and API have different origins, [CORS (Cross-Origin Resource Sharing)](https://github.com/ManiAm/web-applications/blob/master/docs/14_same_origin_policy.md#cors-cross-origin-resource-sharing) must be configured if browser-based frontend JavaScript needs to access the API directly. Non-browser clients such as `curl`, Postman, mobile applications, and backend services are not subject to CORS restrictions.

By default, cookies set by one host are not sent to a different host. However, a cookie with an explicit `Domain` attribute (e.g., `Domain=my-website.com`) can be sent to both `my-website.com` and `api.my-website.com`. Sharing cookies across subdomains broadens their security exposure and should only be done when necessary.

### Comparison

| Aspect                 | Path-Based                                                            | Subdomain-Based                                                        |
|------------------------|-----------------------------------------------------------------------|------------------------------------------------------------------------|
| **Example**            | `example.com/api/users`                                               | `api.example.com/users`                                                |
| **Setup**              | Typically simpler; uses existing host                             | Requires DNS and TLS coverage for the subdomain                        |
| **CORS**               | Not needed for same-origin requests                                   | Needed for direct cross-origin browser access                          |
| **Authentication**     | Easier to share cookies                                               | Host-only cookies are isolated; domain-scoped cookies can be shared    |
| **Scalability**        | Can scale independently using path-based routing                      | Can scale independently using host-based routing                   |
| **Caching / CDN**      | Separate policies can be applied by path                              | Separate policies can be applied by host                           |
| **Traffic Separation** | Logical separation by URL path                                        | Logical separation by host                                         |
| **Public APIs**        | Suitable                                                              | Suitable; dedicated API hosts are a common convention              |
| **Best Fit**           | Same-origin access and simpler frontend integration                   | Dedicated API host and administrative separation                   |

Domain layout is a URL and routing decision, not a decision about backend architecture. Either approach supports monolithic and microservices deployments.

### Real-World Usage

In practice, most major public APIs use the subdomain-based layout. The dedicated `api.` subdomain has become a widely recognized convention that signals a standalone, well-maintained API.

| API            | Base URL                         | Layout    |
|----------------|----------------------------------|-----------|
| Stripe         | `api.stripe.com/v1`              | Subdomain |
| GitHub         | `api.github.com`                 | Subdomain |
| Twitter / X    | `api.twitter.com/1.1`            | Subdomain |
| Facebook       | `graph.facebook.com`             | Subdomain |
| Dropbox        | `api.dropbox.com/1`              | Subdomain |
| LinkedIn       | `api.linkedin.com`               | Subdomain |
| Twilio         | `api.twilio.com`                 | Subdomain |
| Google         | `www.googleapis.com`             | Subdomain |
| Yammer         | `www.yammer.com/api/v1`          | Path      |
| Asana          | `app.asana.com/api/1.0`          | Path      |

Path-based layouts are typically used when the API is tightly coupled to the same application — for example, when it needs to share authentication cookies with the frontend or when subdomain configuration is not available.

## Versioning

As an API evolves, endpoints may change in ways that break existing clients — removing a field, renaming a parameter, or restructuring a response. API versioning lets you introduce these breaking changes under a new version while keeping the previous version available, so existing clients continue to work. Backward-compatible changes, such as adding a new optional field, can typically be introduced without creating a new version.

Maintaining multiple API versions increases maintenance overhead regardless of which strategy is used. Three common strategies are URL path versioning, query parameter versioning, and header versioning. Each places the version indicator in a different part of the request.

### 1. URL Path Versioning

The version number is embedded directly in the URL path:

```http
GET /v1/users
GET /v2/users
```

This is the most widely used approach. The version is immediately visible in every URL, which makes it easy for developers to identify which version they are calling and simplifies routing on the server. Google's API design guidelines, for example, require major version numbers in REST API paths. The downside is that different versions produce different URLs, so the server must maintain separate route definitions for each supported version.

### 2. Query Parameter Versioning

The version is passed as a query parameter:

```http
GET /users?version=1
GET /users?version=2
```

The base URL stays the same across versions, keeping resource paths cleaner. The server reads the parameter and routes to the appropriate handler. A default version can be returned when the parameter is omitted, though care is needed — automatically switching the default from version 1 to version 2 could break clients that omit the parameter.

Caching requires attention because some CDNs and caching proxies can be configured to ignore query parameters. The version parameter must be included in the cache key to prevent responses from different API versions from being mixed.

### 3. Header Versioning

The version is specified in a request header. There are two common forms:

A vendor media type in the `Accept` header (media type versioning):

```http
Accept: application/vnd.myapp.v1+json
```

A custom header (custom header versioning):

```http
API-Version: 1
```

Both keep the URL entirely free of version information. Media type versioning aligns with HTTP content negotiation — the client states what representation it expects, and the server responds accordingly. Custom header versioning is simpler to implement but uses an application-defined convention rather than a standard HTTP mechanism. GitHub's REST API uses media type versioning.

The downside is that the version is not visible in the URL. It is harder to test in a browser address bar or share a versioned link, and clients must set the correct header on every request unless the API provides a default version.

Caching also requires care. Because different versions share the same URL, the server should return a `Vary` header (e.g., `Vary: Accept` or `Vary: API-Version`) so that HTTP caches distinguish responses by version. CDNs must be configured to respect the relevant header when building cache keys.

### Comparison

| Aspect                      | URL Path Versioning      | Query Parameter Versioning         | Header Versioning                             |
|-----------------------------|--------------------------|------------------------------------|-----------------------------------------------|
| **Example**                 | `/v1/users`              | `/users?version=1`                 | `API-Version: 1`                              |
| **Visibility**              | High — in the path       | High — in the query string         | Low — in a request header                     |
| **URL cleanliness**         | Version in every path    | Version in query string            | No version in URL                             |
| **Caching**                 | Straightforward          | Version param must be in cache key | Version header must be in cache key via `Vary`|
| **Ease of testing**         | Easy (curl, browser)     | Easy (curl, browser)               | Requires setting headers                      |
| **Shareable versioned URL** | Yes                      | Yes                                | No — requires header information              |
| **Real-world example**      | Google APIs              | Azure Resource Manager             | GitHub REST API                               |

## Combining Domain Layout and Versioning

Domain layout and API versioning are independent design decisions. Any versioning strategy can be used with either domain layout.

| Versioning Strategy | Path-Based Layout                     | Subdomain-Based Layout                |
|---------------------|---------------------------------------|---------------------------------------|
| **URL path**        | `example.com/api/v1/users`            | `api.example.com/v1/users`            |
| **Query parameter** | `example.com/api/users?version=1`     | `api.example.com/users?version=1`     |
| **Header**          | `example.com/api/users`               | `api.example.com/users`               |

With header versioning, the version is specified separately in the HTTP request header.

---

[← Previous: REST (Representational State Transfer)](04_rest.md) | [Next: REST API Client →](06_rest_client.md)
