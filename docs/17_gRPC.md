# gRPC

gRPC is a modern, high-performance Remote Procedure Call (RPC) framework originally developed at Google and released as an open-source project in 2015. It is now maintained as a Cloud Native Computing Foundation (CNCF) project.

gRPC lets a client application call functions on a remote server as if they were local. It builds on the RPC concepts introduced in [doc 14](14_RPC.md) — adding schema-based service definitions using Protocol Buffers, efficient binary serialization, and support for streaming. Because it is fast, supports multiple programming languages, and works well when many services need to talk to each other, gRPC has become a common choice in microservice architectures and cloud platforms.

> **Note:** The name is defined recursively — gRPC stands for "gRPC Remote Procedure Calls."

## Key Characteristics

| Feature | Description |
| --- | --- |
| **Data Format** | Protocol Buffers by default; compact, schema-based binary serialization |
| **Transport** | HTTP/2 by default |
| **Communication Models** | Unary, server streaming, client streaming, and bidirectional streaming |
| **Connection Handling** | Persistent connections with multiplexed HTTP/2 streams |
| **Service Definition** | `.proto` files define services, methods, and message types |
| **Language Support** | Python, Go, Java, C++, C#, Node.js, Ruby, and others |
| **Security** | TLS, mTLS, and call credentials |
| **Load Balancing** | Client-side load balancing and integration with external proxies such as Envoy |

## Protocol Buffers

Before a client and server can communicate, they need to agree on two things: what operations are available and what the data looks like. gRPC uses **Protocol Buffers** (Protobuf) to define both.

Developers write a `.proto` file that acts as a formal contract between client and server. It specifies:

- **Service definitions** — The RPC methods that the server exposes
- **Message types** — The structure and data types of requests and responses

Here is an example:

```protobuf
syntax = "proto3";

package helloworld;

service Greeter {
  rpc SayHello (HelloRequest) returns (HelloReply) {}
}

message HelloRequest { string name = 1; }
message HelloReply { string message = 1; }
```

The Protocol Buffer compiler (`protoc`), together with a language-specific gRPC plugin, generates code from this `.proto` file. The generated output includes:

- **Message classes** — Handle serializing outgoing data and deserializing incoming data
- **Client stub** — A local object that the client uses to make RPC calls to the server
- **Server-side interface** — A base class that the developer implements with the actual service logic

Because both client and server code are generated from the same `.proto` definition, they are guaranteed to agree on the structure of every message and the signature of every method.

Protocol Buffers encode data in a compact binary format that is generally smaller and faster to parse than text-based formats such as JSON or XML. Protobuf enforces structural typing (field names, types, and nesting), but it does not validate application-specific rules such as numeric ranges or nonempty strings — those checks remain the developer's responsibility.

> For a detailed introduction to Protocol Buffers, see [Protocol Buffers](https://github.com/ManiAm/data-serialization-and-configuration-formats/blob/master/docs/09-protocol-buffers.md). For a practical example of compiling a `.proto` file and using the generated code in Python, see [gRPC Workflow and Example](18_gRPC_example.md).

## Language Support

One of the strengths of gRPC is its language-agnostic design. The `.proto` service definition can be compiled into client and server code for many programming languages, allowing services written in different languages to communicate using the same RPC interface.

<img src="../pics/grpc_language.jpg" alt="gRPC Language Support" width="700">

This broad language support makes gRPC well-suited for heterogeneous environments where different services may be implemented using different technology stacks. The shared `.proto` definitions ensure consistent communication regardless of the programming language used by each service.

## Communication Models

gRPC supports four communication patterns. The `stream` keyword in the `.proto` definition indicates which side sends a stream of messages.

<img src="../pics/grpc_modes.png" alt="gRPC Communication Models" width="700">

### Unary RPC

The client sends a single request and receives a single response. This is the most common pattern, similar to a standard function call.

```protobuf
service ExampleService {
    rpc SayHello (HelloRequest) returns (HelloResponse);
}
```

### Server Streaming RPC

The client sends one request, and the server returns a sequence of responses over time. Useful for scenarios such as real-time event feeds or retrieving large datasets.

```protobuf
service ExampleService {
    rpc GetNumbers (NumberRequest) returns (stream NumberResponse);
}
```

### Client Streaming RPC

The client sends a stream of messages to the server and receives a single response, typically after the client finishes sending its messages. Useful for uploading data or processing batched inputs.

```protobuf
service ExampleService {
    rpc ComputeSum (stream SumRequest) returns (SumResponse);
}
```

### Bidirectional Streaming RPC

Both client and server exchange streams of messages independently within the same RPC. Neither side needs to wait for the other to finish sending, enabling full-duplex communication for applications such as chat systems and live telemetry.

```protobuf
service ExampleService {
    rpc Chat (stream ChatMessage) returns (stream ChatMessage);
}
```

> **Note:** gRPC guarantees message ordering within each direction of an individual RPC.

## Stateful and Stateless Operation

A **stateless** operation is self-contained — the server can process it using only the information in that single request, without remembering anything from earlier calls. A **stateful** operation depends on the server remembering something from a previous interaction.

Whether an application is stateful or stateless depends on how the server is designed, not on which communication model is used:

| Example | Communication Model | Application Behavior |
| --- | --- | --- |
| Get the current temperature | Unary | Stateless — each request is independent |
| Update items in a shopping cart | Unary | Stateful — the server tracks cart state across calls |
| Stream live sensor readings | Server streaming | Stateless — each reading is independent |
| Coordinate a multi-step file upload | Client streaming | Stateful — the server tracks progress across messages |

Streaming RPCs are particularly useful for stateful interactions because they allow multiple messages to be exchanged within a single, long-lived RPC. However, as the table shows, both unary and streaming RPCs can be used in either stateful or stateless designs.

## HTTP/2 Transport

gRPC primarily uses HTTP/2 as its transport protocol, which provides several features that improve performance compared to HTTP/1.1:

- **Binary framing** — HTTP/2 represents HTTP messages using binary frames rather than the textual message framing used by HTTP/1.1. This provides a structured mechanism for multiplexing streams and processing protocol messages efficiently.

- **Multiplexing** — Multiple requests and responses can be in progress simultaneously over a single TCP connection. Each exchange is carried on an independent numbered stream, and frames from different streams are interleaved within the connection. Unlike HTTP/1.1 pipelining, which requires responses to arrive in request order, HTTP/2 streams are independent — eliminating application-layer head-of-line blocking. However, because HTTP/2 still runs over a single TCP connection, a lost TCP packet can block all streams until retransmission completes (TCP-level head-of-line blocking).

- **Header compression** (HPACK) — Compresses HTTP headers using a combination of static and dynamic tables, significantly reducing overhead for repeated requests to the same server.

Combined with Protocol Buffers' compact binary encoding, these capabilities can provide significant performance advantages over conventional REST APIs using JSON over HTTP/1.1, particularly in high-throughput service-to-service communication. Actual performance depends on the workload, implementation, and transport configuration.

> **Note:** Some gRPC implementations also support HTTP/3 (e.g., gRPC on .NET), and gRPC-Web supports additional HTTP transport versions.

> For a detailed comparison of HTTP versions, see [HTTP Versions](https://github.com/ManiAm/hypertext-transfer-protocol/blob/master/docs/02-http-versions.md#http2).

## Protocol Stack

The following table shows how the layers in a typical gRPC deployment relate to each other. Protobuf handles serialization, while gRPC defines how remote operations and messages are exchanged — they are distinct technologies that work together.

<img src="../pics/gRPC-stack-.png" alt="gRPC Protocol Stack" width="500">

## Connection and Request Lifecycle

gRPC establishes a connection once and reuses it for many RPC calls. As shown in the diagram, the client and server first complete connection establishment (TCP + TLS + HTTP/2), after which multiple RPCs can be performed over that same connection on separate HTTP/2 streams — without repeating the handshakes.

<img src="../pics/grpc-exchange.png" alt="gRPC Connection Reuse" width="600">

The following sections describe each phase of connection establishment in detail.

### 1. TCP Handshake

The client establishes a TCP connection to the server using the standard three-way handshake (SYN → SYN-ACK → ACK). This provides the reliable, ordered byte-stream transport that all higher layers depend on.

### 2. TLS Handshake

For secure gRPC connections, the client and server perform a TLS 1.3 handshake over the established TCP connection. The client sends a ClientHello message that includes a `key_share` extension (its ephemeral key exchange contribution) and the **ALPN** (Application-Layer Protocol Negotiation) extension with the protocol identifier `"h2"` to indicate HTTP/2 support. The server responds with its own `key_share`, then sends its certificate and a CertificateVerify message to prove ownership. Both sides exchange Finished messages to confirm the handshake, establishing an encrypted channel.

> **Note:** By default, TLS authenticates the **server** — the server presents a certificate so the client can verify it is connecting to the right host. The description above covers this standard case (a full TLS 1.3 handshake with server certificate authentication, without session resumption).

> **Note:** In **mutual TLS** (mTLS), the **client also presents a certificate** so the server can verify the client's identity. This is common in zero-trust architectures, service-to-service communication within a cluster, and environments managed by a service mesh such as Istio, where both sides must prove who they are.

> **Note:** gRPC also supports **plaintext connections** (without TLS) for development and testing. In that case, the TLS handshake is skipped entirely and the HTTP/2 connection preface is sent directly over TCP.

### 3. HTTP/2 Connection Establishment

HTTP/1.1 has no connection-level setup — after the TCP (and optional TLS) handshake, the client simply sends a request and waits for a response. HTTP/2 is different because it introduces features like multiplexing, flow control, and header compression that require both sides to agree on configuration before exchanging data.

This configuration happens through an HTTP/2 **connection preface** exchange:

1. The client sends a 24-byte magic string (`PRI * HTTP/2.0\r\n\r\nSM\r\n\r\n`) followed by a **SETTINGS** frame containing its preferred connection parameters (e.g., maximum concurrent streams, initial window size).
2. The server responds with its own **SETTINGS** frame.
3. Each side acknowledges the other's settings with a **SETTINGS ACK** frame.

After this exchange, both sides know each other's capabilities and the HTTP/2 connection is ready for use. To reduce latency, the client may begin sending request frames immediately after transmitting its connection preface, without waiting for the server's SETTINGS or acknowledgment.

> For a hands-on walkthrough of HTTP/2 connection establishment, see [Nginx HTTP/2 Connections](https://github.com/ManiAm/hypertext-transfer-protocol/blob/master/docs/31-nginx-http2-connections.md).

### 4. gRPC Request and Response

Each gRPC call is carried on a single HTTP/2 stream. At a high level, the client sends request headers and a serialized message, and the server replies with response headers, a serialized message, and a final status.

#### gRPC Message Framing

Before looking at the frame-by-frame exchange, it helps to understand how gRPC wraps each message. gRPC does not place raw Protobuf bytes directly into an HTTP/2 DATA frame. Instead, every message is preceded by a **5-byte prefix**:

<img src="../pics/grpc-msg.png" alt="gRPC Message Framing" width="550">

| Field | Size | Description |
| --- | --- | --- |
| Compressed flag | 1 byte | Indicates whether the message payload is compressed |
| Message length | 4 bytes | Unsigned, big-endian length of the payload that follows |
| Message payload | Variable | The serialized (and optionally compressed) Protobuf data |

This framing allows the receiver to determine where one message ends and the next begins, independently of HTTP/2 frame boundaries — a single gRPC message may span multiple DATA frames, and multiple messages may share a DATA frame.

#### Frame-by-Frame Exchange

The [gRPC protocol specification](https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md) defines the message flow for a unary RPC as:

1. **Client → HEADERS** — Opens the stream with HTTP/2 pseudo-headers (`:method POST`, `:path /package.ServiceName/MethodName`, `:scheme https`, `:authority hostname`) and gRPC-specific headers (`content-type: application/grpc`, optional `grpc-timeout`, `te: trailers`, and any custom metadata).

2. **Client → DATA + END_STREAM** — Sends the request message (with the 5-byte prefix) in one or more DATA frames. The `END_STREAM` flag on the final frame signals that the client is done sending.

3. **Server → HEADERS** — Responds with `:status 200` and `content-type: application/grpc`.

4. **Server → DATA** — Sends the response message (with the same 5-byte prefix) in one or more DATA frames.

5. **Server → HEADERS (trailers) + END_STREAM** — Sends a final HEADERS frame carrying **trailers** that include `grpc-status` (0 for success) and optionally `grpc-message`. The `END_STREAM` flag closes the stream.

> **Note:** For immediate errors, the server may respond with a single **Trailers-Only** HEADERS frame that combines the HTTP status, `grpc-status`, and `END_STREAM` in one frame, without sending any DATA frames.

#### HTTP Status vs. gRPC Status

HTTP status and gRPC status are independent. A response can have `:status 200` (HTTP-level success) while `grpc-status` indicates an RPC-level failure:

| `grpc-status` | Meaning |
| --- | --- |
| 0 | OK — RPC completed successfully |
| 5 | NOT_FOUND — requested resource does not exist |
| 13 | INTERNAL — server encountered an unexpected error |
| 14 | UNAVAILABLE — service is temporarily unavailable |

This separation exists because HTTP status reflects the transport layer (did the HTTP request reach the server?), while `grpc-status` reflects the application layer (did the RPC operation succeed?).

## Additional Capabilities

Beyond the core features covered above, gRPC provides additional capabilities for production-grade distributed systems. They are grouped here by concern.

**Reliability** — Ensuring RPC calls complete successfully or fail gracefully:

- **Deadlines and Timeouts** — Clients can specify maximum waiting times, preventing requests from blocking indefinitely.
- **Retry** — Supports configurable retry policies for eligible failed RPCs.
- **Cancellation** — Allows an ongoing RPC to be cancelled by either side, freeing resources.
- **Error Handling and Status Codes** — Standardized status codes communicate the outcome of each RPC and provide structured error reporting.

**Security** — Protecting communication between client and server:

- **Authentication and Security** — TLS for transport encryption, mutual TLS (mTLS) for client verification, and token-based authentication through call credentials.
- **Metadata** (Headers and Trailers) — Transmit contextual information such as authentication tokens or request identifiers alongside RPC calls.

**Performance** — Optimizing resource usage and throughput:

- **Flow Control** — Prevents fast senders from overwhelming slow receivers during streaming RPCs.
- **Message Compression** — Optionally compresses individual gRPC messages to reduce bandwidth usage.
- **Keepalive** — Uses HTTP/2 PING frames to check connection liveness and detect broken connections.

**Operations and Scaling** — Running gRPC services in production:

- **Health Checking** — A standardized mechanism for reporting service health to load balancers and orchestrators.
- **Service Discovery** — Clients can dynamically locate available service instances in distributed environments.
- **Load Balancing** — Distributes requests across multiple server instances to improve scalability and reliability.

**Developer Tooling** — Building and debugging gRPC services:

- **Interceptors** (Middleware) — Custom logic such as logging, authentication, or tracing can intercept RPC calls before or after execution.
- **Server Reflection** — Allows clients and tools such as `grpcurl` to discover exposed services and message definitions at runtime.

---

[← Previous: SOAP](16_soap.md) | [Next: gRPC Workflow and Example →](18_gRPC_example.md)
