# Web API Technologies

The previous sections introduced web services and explained how they are deployed. This section surveys the major technologies used to build web APIs — the architectural styles, protocols, and query languages that define how clients and servers communicate — along with the data serialization formats they use to encode exchanged data.

## The Web API Stack

A web API involves several layers working together. The diagram below shows how these layers relate.

<img src="../pics/proto-stack.png" alt="Web API technology stack" width="700">

On the left, **client applications** — web apps, mobile apps, or other services — send requests and receive responses. On the right, the **web service** exposes a web API (the programmatic interface) backed by a service that executes business logic. In between sit the **communication technologies** that connect the two sides: an **API technology** (such as REST, GraphQL, or gRPC) supported by the service, a **data serialization format** (such as JSON, XML, or Protobuf) that encodes the exchanged data, and **HTTP** (HTTP/1.1, HTTP/2, or HTTP/3) as the underlying protocol. Some API technologies also support non-HTTP transports.

The supported combinations depend on the API technology. Not every technology supports every serialization format or HTTP version. The specific pairings are described below.

## API Technologies

The table below summarizes the major web API technologies.

| Technology | Category | Common data format | Underlying protocol |
|------------|----------|-------------------|---------------------|
| REST | Architectural style | JSON, XML, others | HTTP (typical) |
| OData | Standardized REST-based protocol | JSON (modern), XML (legacy) | HTTP |
| GraphQL | Query language and execution runtime | JSON (typical) | HTTP, WebSocket |
| SOAP | Messaging protocol | XML | HTTP, SMTP, others |
| XML-RPC | RPC protocol | XML | HTTP |
| JSON-RPC | RPC protocol | JSON | Transport-agnostic |
| gRPC | RPC framework | Protocol Buffers (default) | HTTP/2 |
| Connect RPC | RPC protocol | Protocol Buffers, JSON | HTTP/1.1, HTTP/2, HTTP/3 |

These technologies are not all mutually exclusive. For example, OData builds on REST conventions, while gRPC is a specific implementation of the broader [RPC (Remote Procedure Call)](14_RPC.md) model.

### REST

REST (Representational State Transfer) is an architectural style, not a protocol. It defines a set of architectural constraints for distributed systems — including client-server separation, statelessness, cacheability, a uniform interface, and a layered system. In web APIs, REST typically uses standard HTTP methods (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) to interact with resources identified by URIs, with data commonly exchanged as JSON or XML. Because REST relies on standard HTTP features — methods, status codes, headers, and caching — it works with any HTTP client, including web browsers, command-line tools, and mobile applications.

REST is the most widely used API style for public-facing APIs due to its simplicity, broad tooling support, and compatibility with the web.

> REST is covered in detail starting from [REST (Representational State Transfer)](04_rest.md) through the sections on API design, clients, servers, and implementation.

### OData

OData (Open Data Protocol) is an OASIS and ISO/IEC standard that builds on REST conventions to provide a uniform way to query and manipulate data. It standardizes URL conventions, query options (`$filter`, `$select`, `$orderby`, `$expand`, `$top`, `$skip`), response formats, and metadata — the aspects that REST leaves to each team to define.

An OData service exposes a machine-readable `$metadata` document describing its data model, allowing compatible tools and clients to discover its structure and interact with it using standardized conventions. Modern OData services (4.x) primarily use JSON for data payloads, while older versions also supported XML-based representations. OData is widely used in Microsoft ecosystems, including SharePoint, Dynamics 365, and Azure.

> OData is covered in detail in [OData (Open Data Protocol)](10_odata.md).

### GraphQL

GraphQL is a query language and execution runtime for APIs, originally developed by Facebook in 2012 and open-sourced in 2015. Unlike typical REST APIs, where endpoints return predefined response structures, GraphQL allows clients to specify which fields they need and retrieve related data in a single request. This helps reduce both over-fetching (receiving unnecessary data) and under-fetching (needing multiple requests to assemble the data).

The GraphQL specification is transport-agnostic. In practice, queries and mutations are sent over HTTP, while subscriptions (real-time updates pushed from the server) commonly use WebSocket or Server-Sent Events (SSE).

> GraphQL is covered in detail starting from [GraphQL (Graph Query Language)](11_graphql.md) through the sections on requests, schemas, and libraries.

### SOAP

SOAP is an XML-based messaging protocol standardized by the W3C. The name originally stood for Simple Object Access Protocol, but SOAP 1.2 treats it as a standalone name. Messages are structured using an XML envelope containing a header (optional metadata) and a body (the actual payload). SOAP services commonly use WSDL (Web Services Description Language) documents to describe available operations, message formats, and service endpoints — though WSDL is not a requirement of SOAP itself.

SOAP is transport-neutral — it can run over HTTP, SMTP, JMS, TCP, and others — though HTTP is by far the most common transport. SOAP remains prevalent in legacy enterprise systems, particularly in banking, insurance, and government, where features like WS-Security and formal contracts are important.

> SOAP is covered in detail in [SOAP (Simple Object Access Protocol)](16_soap.md).

### XML-RPC

XML-RPC is a simple RPC protocol that encodes requests and responses in XML and sends them over HTTP. Created by Dave Winer in 1998, it was one of the earliest approaches to web-based remote procedure calls and directly influenced the development of SOAP. XML-RPC supports a small set of data types (integers, floating-point numbers, strings, booleans, timestamps, Base64-encoded binary data, arrays, and structs) and uses HTTP POST for all calls.

XML-RPC is rarely chosen for new projects today, but it remains present in some legacy systems and tools.

### JSON-RPC

JSON-RPC is a lightweight, stateless RPC protocol that uses JSON to encode requests and responses. A JSON-RPC 2.0 request includes a protocol version and a method name, along with optional parameters. Requests expecting a response include an ID, which the server returns with the result or error. The protocol also supports notifications (requests without an ID that do not receive a response) and batch calls.

JSON-RPC is transport-agnostic by design. It can be carried over HTTP, WebSocket, TCP, or any other message-passing mechanism. Its simplicity makes it a popular choice for blockchain APIs (such as Ethereum) and lightweight internal services.

> JSON-RPC is covered in detail in [JSON-RPC](15_json_rpc.md).

### gRPC

gRPC is a high-performance, open-source RPC framework originally developed by Google. The name is defined recursively: gRPC Remote Procedure Calls. Services are typically defined in `.proto` files using Protocol Buffers (Protobuf), and client and server code is generated from those definitions. gRPC uses HTTP/2 as its transport, which enables features like multiplexed streams and bidirectional streaming.

gRPC supports four communication patterns: unary (single request, single response), server streaming, client streaming, and bidirectional streaming. Its compact binary format and efficient transport make it well suited for internal microservice communication. However, standard browser APIs do not support native gRPC communication. Browsers typically use browser-compatible protocols such as gRPC-Web or Connect, supported either directly by the backend server or through an intermediary proxy.

> gRPC is covered in detail in [gRPC](17_gRPC.md).

### Connect RPC

Connect RPC is an RPC protocol developed by Buf that is designed to be gRPC-compatible while working natively in browsers and over standard HTTP infrastructure. Services are defined using the same `.proto` files as gRPC, but the Connect protocol does not require HTTP trailers, making it compatible with HTTP/1.1, HTTP/2, and HTTP/3.

Connect supports both Protocol Buffers and JSON encoding. Unary requests can be made using a simple HTTP POST with a JSON or Protobuf body, making them easy to test with standard HTTP tools like cURL. Side-effect-free operations (such as read-only queries) can also use HTTP GET. Streaming capabilities depend on the HTTP version and client implementation. Connect servers can simultaneously support the Connect protocol, gRPC, and gRPC-Web, allowing a gradual migration.

## Data Serialization Formats

API technologies encode data for transmission using a serialization format. The most common formats in web APIs are:

| Aspect | JSON | XML | Protocol Buffers |
|--------|------|-----|------------------|
| Format | Text | Text | Binary |
| Schema | Optional (JSON Schema) | Optional (XSD, DTD) | Schema-based (`.proto`) |
| Readability | Human-readable | Human-readable but verbose | Requires decoding tools |
| Payload size | Typically moderate | Typically larger | Typically compact |
| Parsing speed | Generally fast | Often slower | Generally very fast |
| Browser support | Native (`JSON.parse`) | Native (`DOMParser`) | Requires Protobuf tooling |
| Binary data | Encoded as text (e.g. Base64) | Encoded as text (e.g. Base64) | Native `bytes` type |
| Code generation | Optional | Optional | Commonly used |
| Primary use cases | REST APIs, configuration, logging | SOAP, enterprise integration, document formats | gRPC, internal services, mobile apps |

### JSON (JavaScript Object Notation)

JSON is a lightweight text-based serialization format that represents structured data using objects, arrays, strings, numbers, booleans, and null values. It is the most widely used data format in web APIs today. JSON is natively supported in JavaScript and has excellent library support in virtually every programming language.

```json
{
  "id": 42,
  "name": "Alice",
  "roles": ["admin", "editor"]
}
```

JSON is easy to read, debug, and work with, making it a natural choice for public APIs, configuration files, and any context where developer experience matters. Its main limitations are the lack of a built-in schema enforcement mechanism (though JSON Schema exists as an optional standard) and no native binary data type — binary data must be represented using an encoding such as Base64.

> JSON is covered in detail in [JSON](https://github.com/ManiAm/data-serialization-and-configuration-formats/blob/master/docs/04-json.md) in the Data Serialization and Configuration Formats project.

### XML (eXtensible Markup Language)

XML is a mature markup language that represents data using nested elements and attributes. It supports namespaces, schema validation through XSD (XML Schema Definition), and document transformation through XSLT. XML is the required format for SOAP and is used in many enterprise integration standards.

```xml
<user>
  <id>42</id>
  <name>Alice</name>
  <roles>
    <role>admin</role>
    <role>editor</role>
  </roles>
</user>
```

XML provides strong tooling for validation and transformation, but its verbose tag-based syntax typically results in larger payloads compared to JSON and Protocol Buffers. For new API projects, JSON has largely replaced XML as the preferred format, though XML remains important in enterprise and document-centric systems.

> XML is covered in detail in [XML](https://github.com/ManiAm/data-serialization-and-configuration-formats/blob/master/docs/03-xml.md) in the Data Serialization and Configuration Formats project.

### Protocol Buffers (Protobuf)

Protocol Buffers is a binary serialization format developed by Google. Data structures are defined in `.proto` schema files, and a compiler generates language-specific code for serialization and deserialization. Protobuf encodes fields using numeric field identifiers and compact binary representations rather than textual field names. This typically produces smaller payloads and more efficient serialization and deserialization than text-based formats.

```protobuf
message User {
  int32 id = 1;
  string name = 2;
  repeated string roles = 3;
}
```

Protobuf is well suited for high-throughput internal services, mobile applications with bandwidth constraints, and any scenario where performance and strict type safety are priorities. The tradeoff is that the binary format requires schema-aware tooling — you cannot inspect a Protobuf message with a text editor or browser developer tools the way you can with JSON.

> Protocol Buffers are covered in detail in [Protocol Buffers](https://github.com/ManiAm/data-serialization-and-configuration-formats/blob/master/docs/09-protocol-buffers.md) in the Data Serialization and Configuration Formats project.

## Other Communication Technologies

The technologies above define how API operations are exposed and invoked. Some of them also provide built-in streaming capabilities (such as gRPC streaming and GraphQL subscriptions). The following technologies and communication patterns focus specifically on event notifications and real-time communication.

### Event Notification

Webhooks are a server-to-server push pattern — one backend notifies another backend via an HTTP callback when an event occurs.

| **Technology** | **Purpose** | **Communication Mechanism** |
| --- | --- | --- |
| Webhooks | Event-driven server-to-server notifications | HTTP callbacks (typically `POST`) |

> Webhooks are covered in detail in [Webhooks](19_webhooks.md).

### Real-Time Client-Server Communication

These technologies solve the same fundamental problem — how does a client (typically a browser) receive updates from a server without repeatedly polling? Each takes a different approach with its own trade-offs.

| **Technology** | **Purpose** | **Communication Mechanism** |
| --- | --- | --- |
| HTTP Streaming | Incremental data delivery | Streaming HTTP request or response |
| HTTP Long Polling | Near-real-time updates | Repeated held HTTP requests |
| Server-Sent Events (SSE) | Server-to-client event streaming | Long-lived HTTP response (`text/event-stream`) |
| WebSocket | Real-time bidirectional communication | WebSocket protocol (`ws://` / `wss://`) |

> These technologies are covered in detail in [HTTP Streaming and HTTP Long Polling](20_http_polling_streaming.md), [Server-Sent Events (SSE)](21_server_sent_events.md), and [WebSockets](22_websockets.md).

## API Description Languages

Each API technology has an associated way of formally describing its operations, data types, and endpoints. These descriptions can be used by tools to generate documentation, client code, or server stubs.

| Description language | Commonly associated technology |
|----------------------|-------------------------------|
| OpenAPI (formerly Swagger) | REST and other HTTP APIs |
| GraphQL SDL (Schema Definition Language) | GraphQL |
| Protocol Buffers service definitions (`.proto`) | gRPC, Connect RPC |
| WSDL (Web Services Description Language) | SOAP |
| CSDL (Common Schema Definition Language) | OData |

This distinction is worth noting because it is common for beginners to confuse an API technology with its description language — for example, conflating OpenAPI with REST. OpenAPI describes a REST API; it is not REST itself. The same applies to the other pairs above. FastAPI, used throughout this series, automatically generates an OpenAPI specification from Python type annotations — a topic covered in later sections.

---

[← Previous: Deployment](02_deployment.md) | [Next: REST (Representational State Transfer) →](04_rest.md)
