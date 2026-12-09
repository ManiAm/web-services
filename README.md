# Web Services

A guide to web services and APIs — how applications communicate over a network using REST, real-time protocols, remote procedure calls, GraphQL, and the practices that keep those APIs secure, reliable, and testable.

> **Looking for the infrastructure underneath?** This project focuses on the *services* applications expose — API styles, protocols, and the patterns used to design, protect, and call them. For the servers, gateway interfaces, reverse proxies, and load balancers that deliver those services, see [Web Infrastructure](https://github.com/ManiAm/web-infrastructure).

## Fundamentals

| # | Topic | Description |
|----|-------|-------------|
| 01 | [Introduction](docs/01_introduction.md) | Web apps vs web APIs, Python web frameworks, and why this series uses FastAPI |
| 02 | [Deployment](docs/02_deployment.md) | Production stack (CDN, reverse proxy, Uvicorn) and the development server |
| 03 | [Web API Technologies](docs/03_web_api_technologies.md) | API styles, protocols, RPC frameworks, and data serialization formats |

## REST API Design

| # | Topic | Description |
|----|-------|-------------|
| 04 | [REST (Representational State Transfer)](docs/04_rest.md) | Resource-oriented API design — URLs, parameters, HTTP methods, and status codes |
| 05 | [API Endpoint Design](docs/05_api_endpoint_design.md) | Domain layout (path vs subdomain) and versioning strategies for the API base URL |
| 06 | [REST API Client](docs/06_rest_client.md) | Public APIs and a Python client that sends HTTP requests and handles responses |

## Building REST APIs

| # | Topic | Description |
|----|-------|-------------|
| 07 | [REST API Server](docs/07_rest_server.md) | Routes, path and query parameters, JSON errors, and GET, HEAD, and POST with FastAPI |
| 08 | [API Documentation](docs/08_api_documentation.md) | OpenAPI specification, Swagger UI, ReDoc, and FastAPI's built-in documentation |
| 09 | [Deployment with Nginx](docs/09_nginx_fastapi.md) | Nginx reverse proxy serving static files alongside a FastAPI backend |

## OData

| # | Topic | Description |
|----|-------|-------------|
| 10 | [OData (Open Data Protocol)](docs/10_odata.md) | Standardized REST conventions for querying, filtering, and metadata discovery |

## GraphQL

| # | Topic | Description |
|----|-------|-------------|
| 11 | [GraphQL (Graph Query Language)](docs/11_graphql.md) | A query language that lets clients request exactly the data they need |
| 12 | [GraphQL Request](docs/12_graphql_request.md) | Queries, mutations, subscriptions, and the shape of a GraphQL request |
| 13 | [GraphQL Libraries](docs/13_graphql_libraries.md) | Python GraphQL servers and clients, IDEs, and a Flask example |

## Remote Procedure Calls

| # | Topic | Description |
|----|-------|-------------|
| 14 | [Remote Procedure Call (RPC)](docs/14_RPC.md) | RPC architecture, components, workflow, and evolution of RPC frameworks |
| 15 | [JSON-RPC](docs/15_json_rpc.md) | A Python JSON-RPC server and client demonstrating core RPC mechanics |
| 16 | [SOAP (Simple Object Access Protocol)](docs/16_soap.md) | XML-based messaging, SOAP message structure, WS-\* specifications, and WSDL |
| 17 | [gRPC](docs/17_gRPC.md) | The gRPC framework — HTTP/2 transport, streaming, and service definitions |
| 18 | [gRPC Workflow and Example](docs/18_gRPC_example.md) | Contract-first development workflow and a Python gRPC server and client |

## Event Notification

| # | Topic | Description |
|----|-------|-------------|
| 19 | [Webhooks](docs/19_webhooks.md) | Server-to-server HTTP callbacks for event-driven notifications |

## Real-Time Client-Server Communication

| # | Topic | Description |
|----|-------|-------------|
| 20 | [HTTP Streaming and HTTP Long Polling](docs/20_http_polling_streaming.md) | Workaround patterns for server push using standard HTTP |
| 21 | [Server-Sent Events (SSE)](docs/21_server_sent_events.md) | One-way server push over HTTP, with Flask and Nginx examples |
| 22 | [WebSockets](docs/22_websockets.md) | Full-duplex communication over a persistent connection, with a Python server and client |

## Request Handling

| # | Topic | Description |
|----|-------|-------------|
| 23 | [Pagination](docs/23_pagination.md) | Offset-based and cursor-based pagination for large API responses |
| 24 | [Rate Limiting](docs/24_rate_limiting.md) | Limiting requests per entity, where limiters sit, and how clients should respond |
| 25 | [Rate Limiting in FastAPI](docs/25_rate_limiting_fastapi.md) | SlowApi library — per-IP, per-user, and per-key rate limiting with storage backends |
| 26 | [Input Validation](docs/26_input_validation.md) | Validating path parameters, query parameters, request bodies, and headers with FastAPI and Pydantic |
| 27 | [Retries, Backoff, and Jitter](docs/27_retry_backoff_jitter.md) | Retrying failed calls with increasing, randomized delays |

## Authentication and Authorization

| # | Topic | Description |
|----|-------|-------------|
| 28 | [Authentication and Authorization](docs/28_authentication_and_authorization.md) | Authentication methods for APIs, authorization models, and when to use each |
| 29 | [API Keys](docs/29_key_based_authentication.md) | Static client identifiers sent in a header, with FastAPI implementation |
| 30 | [Token-Based Authentication](docs/30_token_based_authentication.md) | Stateless token-based auth — JWT structure, login flow, password hashing, and FastAPI implementation |
| 31 | [Delegated Authentication and Authorization](docs/31_delegated_authentication_and_authorization.md) | OAuth 2.0, OpenID Connect — authorization code flow, client credentials, and identity tokens |
| 32 | [RBAC in FastAPI](docs/32_rbac_in_fastapi.md) | Implementing role-based access control with FastAPI dependency injection |

## Reliability and Testing

| # | Topic | Description |
|----|-------|-------------|
| 33 | [API Testing](docs/33_api_testing.md) | Smoke, functional, and other API test types, plus CLI tools such as cURL |

## Appendix

| # | Topic | Description |
|----|-------|-------------|
| A1 | [GraphQL Schema](docs/A1_graphql_schema.md) | SDL, types, non-null and list modifiers, relationships, input types, enums, interfaces, unions, fragments, directives, introspection, persisted queries, and batching |
