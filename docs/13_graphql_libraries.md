# GraphQL Libraries

The previous documents covered GraphQL concepts — the query language ([doc 11](11_graphql.md)) and request structure ([doc 12](12_graphql_request.md)). This document covers the libraries and tools available for building and consuming GraphQL APIs in Python, followed by a practical example using FastAPI and Strawberry.

## Client Libraries

A GraphQL client library helps construct GraphQL requests, send them to a GraphQL server, and process responses. Some libraries also provide schema validation, type generation, asynchronous execution, and subscription support.

Because GraphQL requests are commonly sent over HTTP, general-purpose HTTP libraries can also be used without a dedicated GraphQL client:

| Library | Type | Async | Real-Time (Subscriptions) |
|---------|------|-------|---------------------------|
| **requests** | General-purpose HTTP client | No | No |
| **HTTPX** | General-purpose HTTP client | Yes | No |
| **GQL** | Feature-rich GraphQL client | Yes | Yes |
| **SGQLC** | GraphQL client and query builder | No | No |
| **Ariadne Codegen** | Typed GraphQL client generator | Yes | Yes |

**GQL** is the most feature-rich option, supporting synchronous and asynchronous execution, subscriptions, and multiple transport protocols (HTTP, WebSockets). **Ariadne Codegen** generates a strongly typed Python client from a schema and operation documents, producing Pydantic models for type-safe interaction. For simpler use cases that only require sending queries and mutations over HTTP, **requests** or **HTTPX** may be sufficient.

## Server Libraries

A GraphQL server library provides the runtime that parses incoming GraphQL documents, validates them against a schema, executes resolvers, and returns structured responses. Python has several GraphQL server libraries, each with a different approach to schema definition:

| Library | Schema Approach | Framework Integrations | Notes |
|---------|-----------------|------------------------|-------|
| **Graphene** | Code-first (Python classes) | Django, Flask, Starlette | Mature library with an established ecosystem |
| **Tartiflette** | Schema-first (SDL) | aiohttp, Starlette through adapters | Older asynchronous GraphQL engine; no longer actively maintained |
| **Ariadne** | Schema-first (SDL) | FastAPI, Flask, Django, Starlette | Defines schemas in SDL and binds Python resolvers |
| **Strawberry** | Code-first (Python type hints) | FastAPI, Flask, Django, Starlette | Modern, type-hint-based schema definition |

**Schema-first** libraries (Ariadne, Tartiflette) define the schema in SDL and then map resolvers to it. **Code-first** libraries (Graphene, Strawberry) define the schema using Python classes, with the SDL generated automatically.

This series uses **Strawberry** for its examples. Strawberry's use of Python type hints aligns with FastAPI's design philosophy, and it provides native FastAPI integration through an ASGI-based GraphQL view. FastAPI's official documentation also recommends Strawberry.

## GraphQL IDEs

A GraphQL IDE is an interactive tool for writing, testing, and exploring GraphQL APIs. These tools typically provide syntax highlighting, autocompletion (powered by introspection), query history, and response visualization:

| IDE | Description | Real-Time (Subscriptions) |
|-----|-------------|---------------------------|
| **GraphiQL** | Official browser-based GraphQL reference IDE | Yes |
| **GraphQL Playground** | Legacy GraphQL IDE built on GraphiQL (archived project) | Yes |
| **Altair GraphQL** | Dedicated GraphQL client with advanced debugging features | Yes |
| **Postman** | General-purpose API development and testing tool | Yes |
| **Insomnia** | General-purpose API client with GraphQL support | No |
| **Hoppscotch** | Open-source API development and testing tool | Yes |

**GraphiQL** is commonly embedded directly in GraphQL servers, providing an in-browser interface for sending queries and viewing responses. Strawberry's `GraphQLRouter` enables GraphiQL by default. **GraphQL Playground** is now archived — GraphiQL is the recommended replacement for new projects.

## Example: FastAPI with Strawberry

This example builds a minimal GraphQL server using FastAPI and Strawberry that exposes the following schema:

```graphql
type Query {
    hello: String!
}
```

### Setup

Start a container from a Python image and expose port 8000:

```bash
docker run --name graphql_server -it -d -p 8000:8000 python:3.13 bash
```

Open an interactive shell inside the container:

```bash
docker exec -it graphql_server bash
```

Install Strawberry with FastAPI support:

```bash
pip install 'strawberry-graphql[fastapi]' uvicorn
```

### Server Code

Create a file called `server.py`:

```python
import strawberry
from fastapi import FastAPI
from strawberry.fastapi import GraphQLRouter

@strawberry.type
class Query:
    @strawberry.field
    async def hello(self) -> str:
        return "Hello, GraphQL with FastAPI!"

schema = strawberry.Schema(query=Query)

app = FastAPI()
graphql_router = GraphQLRouter(schema)
app.include_router(graphql_router, prefix="/graphql")
```

- `@strawberry.type` defines a GraphQL object type using a Python class. Each method decorated with `@strawberry.field` becomes a field in the schema with a corresponding resolver.
- `strawberry.Schema(query=Query)` creates the GraphQL schema with `Query` as the root query type.
- `GraphQLRouter` is Strawberry's FastAPI integration. It handles incoming GraphQL requests and serves the GraphiQL IDE. The router is mounted at `/graphql`.

The resolver uses `async def` rather than `def`. This is recommended because Strawberry's FastAPI integration executes synchronous resolvers on the event loop, which means blocking operations inside a `def` resolver can block the worker. Using `async def` makes it straightforward to `await` asynchronous database queries or HTTP requests in future resolvers.

### Running the Server

Start the server inside the container:

```bash
uvicorn server:app --host 0.0.0.0 --port 8000
```

Open a browser on the host machine and navigate to:

```text
http://localhost:8000/graphql
```

This opens the GraphiQL IDE. Enter the following query:

```graphql
{
    hello
}
```

Response:

```json
{
    "data": {
        "hello": "Hello, GraphQL with FastAPI!"
    }
}
```

The same request can also be sent from the command line:

```bash
curl -X POST http://localhost:8000/graphql \
    -H "Content-Type: application/json" \
    -d '{"query": "{ hello }"}'
```

---

[← Previous: GraphQL Request](12_graphql_request.md) | [Next: Remote Procedure Call (RPC) →](14_RPC.md)
