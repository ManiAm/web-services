# Remote Procedure Call (RPC)

Remote Procedure Call (RPC) is a communication model for distributed systems. It allows a program to call a function on a remote machine as if it were a local function call.

The key idea behind RPC is **abstraction**. Networking details such as socket communication, serialization, transport protocols, and response handling are hidden from the developer. Instead of writing custom network protocols, developers define a set of callable functions on a server. Clients invoke these functions through the RPC framework, which automatically packages the request, sends it over the network, executes the function on the remote server, and returns the result.

This model is widely used to connect services across machines, clusters, or datacenters, and is fundamental to modern microservices, cloud platforms, and network control systems.

Although RPC makes remote calls resemble local function calls, they have different execution characteristics. Remote calls involve network latency and may fail due to connection errors, timeouts, or server failures. Applications must therefore account for these distributed-system challenges when using RPC.

## Client–Server Architecture

RPC follows a client–server architecture where the **client** requests a service and the **server** provides it.

### Client

The client is the application that initiates a remote procedure call. From the client's perspective, invoking a remote procedure often resembles calling a local function — the client passes in arguments and receives a result.

Behind the scenes, the RPC framework handles the networking: it serializes the request, sends it to the server, and processes the response. The client may also configure options such as authentication, deadlines, and error handling, but it never interacts directly with the network or the server implementation.

### Server

The server hosts the actual implementation of the remote procedures. It exposes a set of functions defined in an interface or service definition. These functions can perform operations such as retrieving data, executing business logic, or interacting with databases.

When a request arrives, the server-side RPC runtime receives it, invokes the appropriate function, and returns the result to the client. The runtime also manages threading and response generation.

## Core Components

<img src="../pics/rpc-arch.png" alt="RPC Architecture" width="550">

As shown in the diagram, an RPC system consists of the following components on the client and server sides:

### Client Stub

The **client stub** resides on the client side and acts as a local stand-in for the remote function. When the client application invokes a remote procedure, it is actually calling the client stub.

On the **request path**, the client stub **marshalls** the request — converting the function parameters and method identifier into a format suitable for network transmission (e.g., JSON, XML, or Protocol Buffers). It then hands the serialized message to the client-side RPC runtime for transmission.

On the **return path**, the client stub **unmarshalls** the result — converting the serialized response back into the data types expected by the client application.

### Server Skeleton

The **server skeleton** resides on the server side and performs the reverse operations of the client stub.

On the **request path**, the server skeleton **unmarshalls** the request — converting the serialized data back into the original parameter types expected by the server function. It then invokes the server function with those parameters.

On the **return path**, the server skeleton **marshalls** the result and hands it to the server-side RPC runtime for transmission back to the client.

> **Note:** Not every RPC framework uses a distinct component called a "skeleton." Modern frameworks may use server-side handlers, dispatchers, or generated service bindings to fulfill this role.

### RPC Runtime

The **RPC runtime** is the underlying layer that handles network communication on both sides. It abstracts the communication protocol details so that the client stub and server skeleton can focus on marshalling and unmarshalling.

- **Client-side RPC runtime** — Sends the marshalled request over the network and receives the response from the server.
- **Server-side RPC runtime** — Receives incoming requests from the network and dispatches them to the appropriate server skeleton for processing.

### Communication Protocol

The communication protocol provides the network channel between the client-side and server-side RPC runtimes. Different RPC technologies use different protocols:

- **TCP or UDP** — Direct communication over transport-layer protocols
- **HTTP/HTTPS** — Commonly used by web-based RPC protocols such as XML-RPC, SOAP, and JSON-RPC
- **HTTP/2** — Used by gRPC, providing multiplexed streams over a single connection
- **WebSocket** — Used by some RPC implementations for persistent, bidirectional communication

Reliability and connection management may be provided by the protocol itself (e.g., TCP guarantees delivery) or implemented by the RPC runtime.

### Data Format

The data format defines how RPC messages are serialized (encoded) before transmission:

| Format | Characteristics |
| ------ | --------------- |
| **Text-based** (JSON, XML) | Human-readable and easy to debug; generally larger and potentially more expensive to parse |
| **Binary** (Protocol Buffers, XDR, CDR) | Generally compact and efficient; often requires specialized tools or schemas for interpretation |

The choice of format affects performance, interoperability, and ease of debugging.

## RPC Workflow

The following steps describe how a **unary RPC call** (one request, one response) flows from client to server and back. The numbered steps correspond to the diagram above.

1. **Invoke procedure** — The client application calls a remote procedure. The call is directed to the client stub.

2. **Marshall request** — The client stub marshalls the function arguments into a serialized message suitable for network transmission.

3. **Request** — The client-side RPC runtime sends the message over the network to the server using the configured communication protocol.

4. **Receive / dispatch** — The server-side RPC runtime receives the incoming request and dispatches it to the appropriate server skeleton.

5. **Unmarshall request** — The server skeleton unmarshalls the message back into the parameter types expected by the server function.

6. **Execute logic** — The server function executes its logic (processing data, querying databases, interacting with external systems, etc.) and produces a result.

7. **Return path** — The server skeleton marshalls the result. The server-side RPC runtime sends the response back over the network. The client-side RPC runtime receives it and passes it to the client stub, which unmarshalls the result and returns it to the client application.

> **Note:** Not all RPC calls follow this exact pattern. For example, gRPC supports server-streaming, client-streaming, and bidirectional-streaming communication patterns. JSON-RPC also supports notifications — requests that do not produce a response.

## RPC Failure Handling

Unlike local function calls, RPC calls depend on network communication and remote server availability. An RPC framework must account for several distributed-system challenges:

- **Timeouts and deadlines** — Limit how long a client waits for a remote procedure to complete.
- **Retries** — Repeat failed requests when appropriate, taking care to avoid unintended duplicate operations.
- **Idempotency** — Ensure that repeating an operation does not produce additional unintended effects.
- **Error handling** — Communicate network failures, invalid requests, and server-side errors to the client.
- **Cancellation** — Allow a client to signal that an outstanding operation is no longer needed.

A failed RPC call does not necessarily mean the server failed to execute the procedure. For example, the server may successfully complete an operation, but the response may be lost before reaching the client. Retrying such an operation without appropriate safeguards could result in duplicate execution. This is particularly important for operations that modify state, such as creating resources, processing payments, or modifying configurations.

## Evolution of RPC Technologies

RPC technologies have evolved significantly since the 1980s. Early implementations, such as Sun RPC (later known as ONC RPC), provided remote function invocation across networked systems. Subsequent technologies introduced distributed objects, web-based communication, and high-performance service-to-service communication for modern distributed systems.

| Feature | CORBA | XML-RPC | SOAP-RPC | JSON-RPC | gRPC |
| --- | --- | --- | --- | --- | --- |
| **Era** | 1991+ | 1998+ | Late 1990s | 2005+ | 2015+ |
| **Data Format** | Binary (CDR) | XML | XML | JSON | Protobuf (default) |
| **Communication Protocol** | IIOP over TCP | HTTP | HTTP, SMTP, JMS | Transport-independent | HTTP/2 |
| **Service Schema** | CORBA IDL | Not required | WSDL/XSD (common) | Not required | Protobuf IDL (default) |
| **Serialization Overhead** | Low | High | High | Moderate | Generally low |
| **Native RPC Streaming** | No | No | No | No | Client, server, bidirectional |
| **Async Support** | Supported | Implementation-dependent | Supported | Implementation-dependent | Supported |
| **Security Mechanisms** | CSIv2, SSL/TLS | HTTPS | HTTPS, WS-Security | Transport/application-dependent | TLS, mTLS, call credentials |
| **Ease of Use** | Complex | Simple | Complex | Simple | Moderate |
| **Common Use Cases** | Distributed objects | Simple web services | Enterprise integration | Lightweight RPC APIs | Microservices, cloud infrastructure |

> **Note:** Serialization overhead and ease of use are qualitative comparisons rather than universal performance measurements.

### Legacy Enterprise RPC (CORBA and SOAP)

**CORBA** (Common Object Request Broker Architecture) emerged in the early 1990s as one of the first systems to enable interoperability between applications written in different programming languages. It allowed objects in languages such as C++ and Java to communicate across distributed environments using an object broker architecture. Despite its strong typing and powerful capabilities, CORBA's complexity and heavy configuration requirements made it difficult to adopt and maintain.

**SOAP-RPC** emerged as part of the early web services ecosystem. SOAP defines an XML-based messaging framework that supports both RPC-style and document-oriented communication. Complementary WS-\* specifications provide capabilities such as security, transactions, and reliable messaging. SOAP has been widely adopted in enterprise integration, although XML verbosity and the complexity of associated standards can introduce additional overhead. SOAP is covered in detail in [a separate document](./16_soap.md).

### Lightweight Web RPC (XML-RPC and JSON-RPC)

As web applications became more common, simpler RPC protocols emerged.

**XML-RPC** was one of the earliest lightweight approaches, using XML over HTTP to encode remote calls. It was easier to implement than CORBA or SOAP but still suffered from XML's verbosity and parsing overhead.

**JSON-RPC** introduced a lightweight approach to RPC using JSON instead of XML. Its simple message structure and transport-independent design make it suitable for applications that require straightforward remote procedure invocation without complex enterprise messaging features. JSON-RPC is covered in detail in [a separate document](./15_json_rpc.md).

### Modern High-Performance RPC (gRPC)

**gRPC**, introduced by Google in 2015, is an open-source RPC framework designed for efficient communication in modern distributed systems. It uses HTTP/2 for communication and Protocol Buffers as its default interface definition and serialization mechanism. This design enables features such as:

- Bidirectional streaming
- Multiplexed connections
- Efficient binary encoding

gRPC provides service definitions written in `.proto` files, enabling automatic code generation for client and server in multiple programming languages. It has become widely adopted in microservices architectures, cloud-native platforms, and high-performance distributed systems.

gRPC is covered in detail in [a separate document](./17_gRPC.md).

## Type Definitions in RPC

When a client calls a remote procedure, the parameters and return values must be serialized for network transmission. Both the client and server need to agree on the structure of the data being exchanged. RPC systems handle this in two ways:

**Schema-based** RPC systems require a formal definition of each service — its procedures, parameters, and data types — written in advance using an Interface Definition Language (IDL) or schema. Tools then generate client and server code automatically from this definition. Because both sides share the same contract, type mismatches can be caught early, often at compile time. CORBA and gRPC follow this approach, while SOAP services commonly use WSDL and XML Schema (XSD).

**RPC without a mandatory service schema** does not require a formal service definition at the protocol level. Clients and servers exchange parameters using a predefined data format (such as JSON or XML), and the application itself is responsible for validating incoming values. XML-RPC and JSON-RPC follow this approach, although applications can add their own schemas and validation on top.

The trade-off is between **strictness and flexibility**. Schema-based systems catch errors early and support automatic code generation, while schema-free systems are simpler to set up and more flexible to evolve.

> [JSON-RPC Example](./15_json_rpc.md) demonstrates these RPC concepts using a simple Python implementation.

---

[← Previous: GraphQL Libraries](13_graphql_libraries.md) | [Next: JSON-RPC →](15_json_rpc.md)
