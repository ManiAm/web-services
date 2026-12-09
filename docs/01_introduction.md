# Introduction

The [Web Infrastructure](https://github.com/ManiAm/web-infrastructure) series covered the layers underneath — web servers, gateway interfaces, application servers, reverse proxies, load balancers, and TLS. It ended with two overview topics: [Web Apps vs Services](https://github.com/ManiAm/web-infrastructure/blob/master/docs/29_web_apps_vs_services.md), which distinguished user-facing applications from programmatic APIs, and [Web Frameworks](https://github.com/ManiAm/web-infrastructure/blob/master/docs/30_web_frameworks.md), which surveyed the frameworks developers use to build both.

This project picks up where that survey left off. The focus is **web services** — software services that expose programmatic interfaces, allowing applications to communicate over a network and exchange structured data, commonly using JSON, XML, or Protocol Buffers (Protobuf), rather than HTML pages intended for human interaction.

## Web Applications vs Web Services

A **web application** provides a user-facing interface accessed through a browser. In a traditional server-rendered web application, the server renders HTML templates and returns complete pages to the browser. In client-rendered web applications, JavaScript running in the browser constructs or updates the interface, often using data retrieved from web APIs. Both approaches can manage user sessions and maintain application state.

A **web service** provides functionality to other software through a programmatic interface known as a web API. Consumers are typically software components — a mobile application, a front-end single-page application (SPA), a microservice, or a third-party integration. Clients interact with web services through API calls over HTTP(S), using technologies such as REST, SOAP, GraphQL, or gRPC.

The service processes requests, executes business logic, accesses data sources, or interacts with other services. Instead of returning complete HTML pages intended for display in a browser, web APIs typically exchange structured data such as JSON, XML, or Protobuf that the consuming application can process programmatically.

Both web applications and web services can use the same underlying web infrastructure (HTTP, TLS, reverse proxies, load balancers, and application servers). They are not mutually exclusive — they frequently coexist within the same system, with web applications consuming web APIs to provide functionality to users. However, their primary design concerns differ:

| Concern             | Web Application               | Web Service |
|---------------------|-------------------------------|-------------|
| Primary consumer    | Human through a browser       | Software / code |
| Typical response    | HTML, CSS, JavaScript         | JSON, XML, Protobuf |
| Authentication      | Commonly cookies and sessions | Commonly API keys or access tokens; cookies also supported |
| State management    | Often session-based           | Often stateless at the request level, especially REST APIs |
| Documentation       | User-facing guides            | API reference, OpenAPI specifications |
| Versioning          | Often transparent to users    | Often explicitly versioned |
| Primary design goal | User experience               | Programmatic interoperability |

Web applications are covered in the [Web Applications](https://github.com/ManiAm/web-applications) project. This series covers the API side.

## Why Python

Python is widely used for web development because of its readable syntax, large standard library, and mature ecosystem. Its web frameworks range from minimal toolkits to full-featured platforms, making it a practical choice for learning how web APIs work from the inside. The examples in this series use Python throughout.

## Python Web Frameworks

A web framework provides the scaffolding for building a web service. Depending on the framework, the following capabilities are provided either directly or through third-party libraries and extensions:

- **Routing** — mapping URLs (like `/users` or `/products/123`) to the code that handles each request
- **Request handling** — processing incoming HTTP requests and producing responses
- **Data validation** — checking that incoming data matches expected types and constraints
- **Serialization** — converting application objects to JSON (or other formats) for the response
- **Authentication** — verifying caller identity through API keys, tokens, or credentials
- **Database integration** — connecting to and querying databases
- **API documentation** — generating API specifications (OpenAPI) and interactive documentation (Swagger UI, ReDoc)

Traditional Python web frameworks such as Django, Flask, Bottle, and Pyramid are general-purpose frameworks that support both web applications and web APIs. They also commonly provide features oriented toward web applications — HTML templating, cookie handling, session management, form processing, and security mechanisms — either built-in or through extensions.

| Framework | Year | Type            | Description |
|-----------|------|-----------------|-------------|
| Django    | 2005 | Full-stack      | Batteries-included framework with ORM, admin, authentication, and templating |
| Bottle    | 2009 | Micro-framework | Single-file framework with no dependencies beyond the standard library |
| Pyramid   | 2010 | Flexible        | Extensible framework with no default ORM or template engine; originated as repoze.bfg in 2008 |
| Flask     | 2010 | Micro-framework | Lightweight core with an extensive extension ecosystem |
| FastAPI   | 2018 | API-first       | ASGI framework built on Starlette and Pydantic |

## Why FastAPI

**FastAPI** was created by Sebastián Ramírez in 2018 specifically for building web APIs. Although it supports HTML rendering, cookies, sessions, and form handling (through Starlette), these are not its primary focus. Instead, it emphasizes the features that API developers need most:

- **Automatic data validation.** FastAPI uses **Pydantic** and Python type hints to automatically parse and validate declared request data — path parameters, query parameters, headers, cookies, and request bodies — before the handler runs. By default, invalid input is rejected with a structured validation error response (HTTP 422).

- **Automatic API documentation.** By default, FastAPI generates an OpenAPI specification and serves interactive documentation through Swagger UI and browsable API reference through ReDoc, without requiring additional code.

- **Native async support.** FastAPI is built on **Starlette**, an ASGI (Asynchronous Server Gateway Interface) framework. Route handlers defined with `async def` execute on an event loop. When they `await` nonblocking I/O operations — such as asynchronous database queries or HTTP requests to other services — the event loop can process other requests in the meantime. This allows a single worker process to handle many concurrent requests. FastAPI also supports synchronous route handlers (`def`), which it executes in a thread pool.

  Asynchronous execution is particularly beneficial for I/O-bound workloads, where requests spend significant time waiting for databases, network responses, or external services. However, calling blocking functions inside an `async def` handler can block the event loop and reduce concurrency. CPU-intensive workloads generally require other approaches, such as multiple processes or dedicated task workers.

- **Built-in dependency injection.** FastAPI's `Depends()` system lets you declare reusable components — database sessions, authentication checks, pagination parameters — and inject them into route handlers. This keeps handlers focused on business logic and avoids repetitive setup code.

- **Response models.** FastAPI allows developers to declare the expected structure of API responses using Python type annotations or Pydantic models. It can validate, serialize, and filter outgoing data according to the declared response model, helping ensure consistent responses and preventing accidental exposure of internal fields.

- **Type hints drive the framework.** Python type annotations play a central role in FastAPI. The framework uses declared types and models to power all of the features above — request parsing, validation, serialization, documentation generation, and response filtering. Although type annotations are not mandatory for every function or parameter, they are the primary mechanism through which FastAPI automates these tasks.

<img src="../pics/flask-vs-fastapi.png" alt="Flask vs FastAPI" width="1000">

### FastAPI Architecture

FastAPI applications rely on several complementary components, each with a distinct responsibility:

| Component | Responsibility |
|-----------|---------------|
| **Uvicorn** | ASGI server — network connections, HTTP and WebSocket protocol handling |
| **Starlette** | ASGI web framework foundation — routing, middleware, request and response objects, WebSocket support |
| **Pydantic** | Data modeling — validation, serialization, JSON Schema generation |
| **FastAPI** | API-specific integration — parameter extraction, dependency injection, OpenAPI generation, and developer-facing interfaces |

Uvicorn is the default ASGI server used by the FastAPI CLI, but it is not a mandatory dependency. FastAPI can run on other compatible ASGI servers such as Hypercorn.

<img src="../pics/fast-api.png" alt="segment" width="500">

## Flask vs FastAPI

This series uses FastAPI. The companion [Web Applications](https://github.com/ManiAm/web-applications) project uses Flask. The table below summarizes the differences.

| Feature | Flask | FastAPI |
|---------|-------|---------|
| Released | 2010 | 2018 |
| Primary focus | General-purpose web development | API development |
| Server interface | WSGI | ASGI |
| Execution model | Synchronous by default; supports async views | Native async; synchronous handlers run in a thread pool |
| Underlying libraries | Werkzeug, Jinja2 | Starlette, Pydantic |
| Performance | Depends on workload and server worker configuration | Well suited for highly concurrent, nonblocking I/O workloads |
| Authentication | Custom implementation or extensions | Built-in security utilities; authentication logic still required |
| Data validation | Manual or via libraries and extensions | Automatic for declared parameters and models |
| Python type hints | Optional | Optional but central to framework features |
| OpenAPI generation | Requires additional libraries | Built-in |
| Swagger UI / ReDoc | Requires additional integration | Built-in |
| Dependency injection | Not built-in | Built-in |
| WebSocket support | Requires additional integration | Native |
| HTML templating | Integrated Jinja2 support | Available through Starlette and Jinja2 |
| Session support | Built-in signed-cookie sessions | Optional Starlette session middleware |
| Form handling | Built-in request parsing | Supported through `Form()` and `python-multipart` |
| CSRF protection | Requires additional implementation or extensions | Requires additional implementation or libraries |
| Ecosystem | Mature and extensive | Extensive and API-focused |
| Production servers | Gunicorn, uWSGI, Waitress | Uvicorn, Hypercorn, Gunicorn with ASGI workers |

The concepts themselves — REST design, authentication, rate limiting, input validation, API testing — are framework-independent. Once understood through FastAPI, they apply equally to Flask, Django REST Framework, Express, or any other web framework.

---

[Next: Deployment →](02_deployment.md)
