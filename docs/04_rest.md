# REST (Representational State Transfer)

REST is an architectural style for distributed systems, defined by Roy Fielding in his [2000 doctoral dissertation](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm). It is not a protocol or a standard — it is a set of architectural constraints that, when applied together, emphasize scalability, simplicity, and the independent evolution of components. REST is protocol-independent, but RESTful web APIs typically use HTTP, leveraging its standard methods, URIs, headers, and status codes to interact with resources.

## Architectural Constraints

Fielding defined six constraints that characterize the REST architectural style. An API that follows these constraints is considered RESTful.

### Client-Server Separation

The client and server are independent components with distinct responsibilities. The client handles the user interface and user experience, while the server manages data storage and business logic. This separation allows each side to evolve independently — a mobile app and a web app can consume the same API, and the server can be restructured without affecting clients.

### Statelessness

Each request from the client must contain all the information the server needs to process it. The server does not rely on stored client session context from previous requests to understand the current request. If a user is authenticated, for example, the client must include the authentication credentials or token with every request. This constraint improves scalability (the server can handle any request without looking up session data) and reliability (any server in a cluster can handle any request).

Statelessness does not mean the server cannot store data. The server stores resource state — user accounts, orders, products — in a database. What it must not do is maintain client session context between requests. Looking up a user's account or validating an access token does not violate statelessness, because the client explicitly provides the information needed for each request.

### Cacheability

Responses must be explicitly or implicitly identifiable as cacheable or non-cacheable. When a response is cacheable, the client (or an intermediary) can reuse that response for equivalent future requests, reducing latency and server load. HTTP provides cache-control mechanisms through headers such as `Cache-Control` and `Expires`, and cache validation mechanisms through `ETag` and `Last-Modified`.

### Uniform Interface

The uniform interface is the central feature that distinguishes REST from other architectural styles. It means that all resources are accessed and manipulated through a consistent set of conventions:

- **Resource identification** — Each resource is identified by a URI (e.g., `/users/123`).
- **Resource manipulation through representations** — Clients interact with resources by exchanging representations (such as JSON or XML), not the resources themselves.
- **Self-descriptive messages** — Each request and response contains sufficient metadata — such as HTTP methods, status codes, headers, and media types — for the recipient to determine how the message should be processed without relying on previous interactions.
- **Hypermedia as the engine of application state (HATEOAS)** — The server provides hypermedia controls, such as links and action descriptions, that allow clients to discover available operations and navigate between application states dynamically. For example:

    ```json
    {
        "id": 123,
        "status": "pending",
        "links": {
            "self": "/orders/123",
            "cancel": "/orders/123/cancellation",
            "payment": "/orders/123/payment"
        }
    }
    ```

    The client discovers available actions from the response using the API's defined hypermedia conventions rather than constructing every URL itself.

In practice, many HTTP APIs commonly described as "REST APIs" follow resource-oriented design conventions but do not fully implement HATEOAS. Although widely called RESTful, they do not strictly satisfy all of Fielding's original constraints. Fielding explicitly addressed this distinction in his 2008 article, *REST APIs must be hypertext-driven*.

### Layered System

The architecture can include intermediary layers — load balancers, caches, gateways, or proxies — between the client and server. Each layer only interacts with the layer immediately adjacent to it. A client does not need to know whether it is communicating directly with the server or through an intermediary. This enables scalability and security features like CDNs and API gateways.

### Code-on-Demand (Optional)

This is the only optional constraint. Servers can extend client functionality by transferring executable code — such as JavaScript — that the client can run. This constraint is common in web browsers (which execute JavaScript from servers) but rarely relevant in REST API contexts.

## REST in Practice

In web APIs, REST is typically implemented over HTTP. The following characteristics describe how REST APIs work in practice:

| Characteristic | Description |
|----------------|-------------|
| Communication model | Request-response: the client sends a request, the server returns a response |
| Statelessness | Each request is self-contained; the server does not rely on stored client session context |
| Protocol | Typically HTTP/1.1, HTTP/2, or HTTP/3 |
| Data format | JSON, XML, or other media types, identified by the `Content-Type` header |
| Resource identification | URIs identify resources (e.g., `/users`, `/users/123`) |
| Operations | Standard HTTP methods commonly correspond to CRUD operations |
| Caching | Supported through HTTP caching mechanisms |
| Real-time support | Polling or HTTP streaming such as Server-Sent Events (SSE); WebSocket can complement the API |

## REST URLs

In resource-oriented HTTP APIs, URLs are commonly designed to be meaningful, consistent, and hierarchical. Although REST does not mandate a particular URL structure, the following conventions are widely used to improve readability and maintainability.

Consider this example REST API URL:

<img src="../pics/url-anatomy-simple.png" alt="segment" width="500">

This URL can be broken down into two main parts.

**Base URL: `https://api.example.com:5000`**

- **Scheme:** `https://` — indicates a secure connection using TLS.
- **Host:** `api.example.com` — the server hosting the API.
- **Port:** `5000` — optional; many APIs use standard ports (`443` for HTTPS, `80` for HTTP).

> **Note:** The host in this example is a **domain name**, a human-readable name that the Domain Name System (DNS) translates into the server's IP address. Its parts are separated by dots and become more specific from right to left:
>
> | Part | Name | Meaning |
> |---|---|---|
> | `com` | Top-level domain (TLD) | The last part of the name; other examples are `org` and `net` |
> | `example.com` | Registered domain | The name an organization registers and controls |
> | `api.example.com` | Subdomain | A name the organization creates under its domain, here for its API |

**Resource Path: `/users`**

`/users` represents a collection of user resources.

Common REST URL design conventions:

- Use nouns for resources, not verbs (e.g., `/users`, not `/getUsers`).
- Use plural form for collections (`/users` instead of `/user`).
- Keep URLs readable and meaningful (`/customers` instead of `/c`).
- Use hyphens (`-`) instead of underscores (`_`) in multi-word paths (`/product-reviews` is preferred over `/product_reviews`).

The base URL is the common entry point for the API. All resource URLs share the same base URL, differing only by their resource paths. A base URL may also contain a path prefix, such as `https://api.example.com/v1`.

### REST Parameters

Parameters pass additional information with a request. The two most common types are **path parameters** and **query parameters**.

<img src="../pics/url-anatomy.png" alt="URL anatomy showing base URL" width="750">

#### Path Parameters

Path parameters are embedded directly in the resource path and identify a specific resource:

```text
/users/10/orders
```

- `/users` — the collection of users.
- `/10` — path parameter identifying a specific user.
- `/orders` — a sub-resource representing the orders belonging to that user.

This hierarchical structure follows common REST conventions by clearly organizing resources and their relationships. Some additional examples:

- `GET /products` → fetch all products
- `GET /products/45` → fetch product with ID 45
- `POST /users` → create a new user (details in the request body)
- `DELETE /users/25` → delete user with ID 25

#### Query Parameters

A query parameter is a key–value pair appended after a `?` symbol. Query parameters pass extra information for filtering, sorting, searching, or pagination. Common query parameters in REST APIs:

| Query Parameter | Description |
|-----------------|-------------|
| `sort` | Sorting order (e.g., `?sort=price_desc`) |
| `filter` | Filter by criteria (e.g., `?status=active`) |
| `fields` | Specific fields to include (e.g., `?fields=id,name,email`) |
| `search` | Keyword search (e.g., `?search=laptop`) |
| `page` | Page number for pagination |
| `limit` or `per_page` | Number of results per page |

Multiple query parameters are joined with `&`. The order generally does not matter unless the API specifies otherwise:

```text
https://api.example.com/users?limit=10&offset=20&sort=-created_at
```

#### Summary

| Aspect | Path Parameter | Query Parameter |
|--------|----------------|-----------------|
| **Location** | Embedded in the resource path | Appended after `?` in the URL |
| **Purpose** | Identifies a specific resource | Provides filtering, sorting, or pagination |
| **Format** | Part of the route (e.g., `/users/{id}`) | Key-value pairs separated by `&` (e.g., `?page=2&limit=10`) |
| **Example** | `/books/45` → book with ID 45 | `/books?author=tolkien&year=1954` → filtered results |
| **Required/Optional** | Typically required | Often optional, but can be required depending on the API |

### URL Fragments

A URL can also end with a **fragment**, which starts with a `#` symbol and comes after any query parameters. It usually points to a specific section of a web page:

```text
https://www.example.com/docs?lang=en#installation
```

When a user opens this URL, the browser handles it in two steps:

1. It requests `/docs?lang=en` from the server, leaving out `#installation`.
2. After receiving the page, it scrolls to the section identified as `installation`.

The fragment is used locally by the browser and is **not sent to the server** in the HTTP request. Because an API never receives it, REST APIs do not use fragments as input. Any data the API needs must be sent another way, such as in a path parameter, query parameter, header, or request body.

## Origin

The scheme, host, and port components of a URL form its **origin** ([RFC 6454](https://www.rfc-editor.org/rfc/rfc6454)). Two URLs share the same origin only when all three components match. For example, all of the following URLs have the same origin (`https`, `api.example.com`, `5000`):

```text
https://api.example.com:5000/users
https://api.example.com:5000/v1/users
https://api.example.com:5000/users?page=2
```

These URLs each have a different origin:

```text
https://api.example.com:5000/users      ← https + api.example.com + 5000
http://api.example.com:5000/users       ← different scheme
https://api.example.com:6000/users      ← different port
https://web.example.com:5000/users      ← different host
```

When the port is omitted, the default port for the scheme is used (`443` for HTTPS, `80` for HTTP). So `https://api.example.com` and `https://api.example.com:443` have the same origin.

A base URL always contains an origin, but it can also include a path prefix. For example, the base URL `https://api.example.com/v1` has the origin `https://api.example.com:443` and the path prefix `/v1`.

The origin is central to browser security. The browser's [Same-Origin Policy](https://github.com/ManiAm/web-applications/blob/master/docs/14_same_origin_policy.md) restricts how content from one origin can interact with resources from another origin. This directly affects API domain layout decisions covered in [API Endpoint Design](05_api_endpoint_design.md).

## Endpoints

A URL identifies where a resource is located. An **endpoint** is a specific operation exposed by an API, identified by both an HTTP method (such as `GET`, `POST`, or `DELETE`) and a resource path. For example, `GET /users` and `POST /users` share the same URL but are different endpoints — one retrieves users, the other creates a new user.

A single resource path can support multiple endpoints:

| Method   | Resource Path | Endpoint     |
|----------|---------------|--------------|
| `GET`    | `/users`      | List users   |
| `POST`   | `/users`      | Create user  |
| `GET`    | `/users/123`  | Get user     |
| `PUT`    | `/users/123`  | Update user  |
| `DELETE` | `/users/123`  | Remove user  |

Five endpoints, but only two resource paths (`/users` and `/users/123`). HTTP methods are covered in detail in the next section.

<img src="../pics/endpoint.png" alt="segment" width="650">

## HTTP Methods

HTTP defines a set of methods, each with its own semantics. Two properties are important for understanding how these methods behave:

**Safe** — A method is safe if it does not request any change to server state. It is strictly a read operation. Incidental side effects like logging or analytics are fine and do not violate safety. Safe methods let clients make requests (such as prefetching or crawling) without worrying about causing unintended modifications.

**Idempotent** — A method is idempotent if making the same request multiple times has the same intended effect on the server as making it once. The response may differ between attempts — for example, the first `DELETE /users/123` may return `204 No Content`, while a second identical request returns `404 Not Found` — but the end result on the server (the resource no longer exists) is the same. All safe methods are inherently idempotent, but not all idempotent methods are safe.

These properties matter because they tell clients and intermediaries (proxies, caches, retry logic) what they can safely assume about a request. A safe method can be retried or prefetched freely. An idempotent method can be retried after a network failure without risk of duplicating side effects.

> HTTP methods are covered in depth in [HTTP Methods](https://github.com/ManiAm/hypertext-transfer-protocol/blob/master/docs/05-http-methods.md) in the Hypertext Transfer Protocol project.

### How REST Uses HTTP Methods

REST maps CRUD (Create, Read, Update, Delete) operations to these standard HTTP methods:

| HTTP Method | Purpose | Safe | Idempotent |
|-------------|---------|------|------------|
| `GET` | Retrieve a resource representation | Yes | Yes |
| `HEAD` | Retrieve response metadata without a body | Yes | Yes |
| `OPTIONS` | Discover supported methods and communication options | Yes | Yes |
| `POST` | Submit data for processing, often creation | No | No |
| `PUT` | Create or replace resource state at a known URI | No | Yes |
| `PATCH` | Apply partial modifications to a resource | No | No |
| `DELETE` | Remove a resource | No | Yes |

### GET — Retrieve Data

`GET` retrieves a resource representation without modifying server state.

Fetch all users:

```bash
curl -X GET "https://api.example.com/users"
```

Fetch a specific user:

```bash
curl -X GET "https://api.example.com/users/123"
```

Fetch all orders for a specific user:

```bash
curl -X GET "https://api.example.com/users/123/orders"
```

Fetch a specific order for a specific user:

```bash
curl -X GET "https://api.example.com/users/123/orders/34634"
```

### HEAD — Retrieve Metadata

`HEAD` is identical to `GET` but the server returns only the response headers, with no body. It is useful for checking whether a resource exists, verifying cache status, or reading metadata like `Content-Length` or `Last-Modified` without transferring the full response.

```bash
curl -I "https://api.example.com/users/123"
```

### POST — Submit Data for Processing

`POST` submits data to a resource for processing according to the resource's own semantics. A common use is creating a new resource, but `POST` can also initiate operations or submit data for processing.

```bash
curl -X POST "https://api.example.com/users" \
    -H "Content-Type: application/json" \
    -d '{
            "name": "John Doe",
            "email": "johndoe@example.com",
            "password": "securepassword"
        }'
```

The server responds with the newly created resource, including the assigned ID. Since `POST` is not idempotent, sending the same request twice may create two separate resources.

### PUT — Create or Replace a Resource

`PUT` creates or replaces the state of a resource at a known URI. The client sends the complete desired representation. If the resource already exists, it is replaced; if it does not exist, the server may create it, provided the API permits creation at that URI.

```bash
curl -X PUT "https://api.example.com/users/123" \
    -H "Content-Type: application/json" \
    -d '{
            "name": "John Doe",
            "email": "johndoe@example.com"
        }'
```

`PUT` is idempotent — sending the same request multiple times produces the same server state.

### PATCH — Partially Update a Resource

`PATCH` applies a set of modifications to an existing resource without requiring the client to submit its complete replacement representation. The format and semantics of the modifications depend on the patch document's media type.

A common approach uses a partial JSON object (JSON Merge Patch, RFC 7396):

```bash
curl -X PATCH "https://api.example.com/users/123" \
    -H "Content-Type: application/merge-patch+json" \
    -d '{
            "email": "newemail@example.com"
        }'
```

This updates only the email address of user 123, leaving all other fields intact.

An alternative is JSON Patch (RFC 6902), which describes modifications as a sequence of operations:

```json
[
    { "op": "replace", "path": "/email", "value": "newemail@example.com" }
]
```

The difference between `PUT` and `PATCH` is that `PUT` replaces the entire resource representation, while `PATCH` modifies only the specified parts.

### DELETE — Remove a Resource

`DELETE` requests the removal of the target resource's association with its URI. Whether the underlying data is physically deleted, archived, or marked as deleted depends on the server implementation.

```bash
curl -X DELETE "https://api.example.com/users/123"
```

Delete a nested resource:

```bash
curl -X DELETE "https://api.example.com/users/123/orders/34634"
```

`DELETE` is idempotent — repeating the request has the same intended effect, even though subsequent responses may return a different status code.

### OPTIONS — Discover Supported Methods

`OPTIONS` requests the communication options available for the target resource, such as which HTTP methods and headers the server supports. It is commonly used in CORS (Cross-Origin Resource Sharing) preflight requests, where the browser automatically sends an `OPTIONS` request before making a cross-origin API call.

```bash
curl -X OPTIONS "https://api.example.com/users"
```

## HTTP Status Codes

REST APIs use standard HTTP status codes to indicate the result of a request. The codes are grouped into five categories:

| Range | Category | Meaning |
|-------|----------|---------|
| `1xx` | Informational | The request has been received and is being processed |
| `2xx` | Success | The request was successfully received, understood, and accepted |
| `3xx` | Redirection | Further action is needed to complete the request |
| `4xx` | Client error | The request contains an error on the client side |
| `5xx` | Server error | The server failed to fulfill a valid request |

> For a complete reference, see [HTTP Status Codes](https://github.com/ManiAm/hypertext-transfer-protocol/blob/master/docs/06-http-status-codes.md) in the Hypertext Transfer Protocol project.

---

[← Previous: Web API Technologies](03_web_api_technologies.md) | [Next: API Endpoint Design →](05_api_endpoint_design.md)
