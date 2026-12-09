# WebSockets

So far we have seen two ways to deliver server updates to a client:

- **Normal HTTP** — the client sends a request, the server sends back a complete response, and the exchange is done. The server cannot send anything unless the client asks first.

- **[HTTP response streaming](20_http_polling_streaming.md) and [SSE](21_server_sent_events.md)** — the server keeps a single HTTP response open and sends data through it incrementally. Updates flow from the server to the client. If the client needs to send additional messages, it must send separate HTTP requests.

But what if the client *also* needs to send messages to the server in real time, over the same connection — for example, in a chat app where both sides are typing? That is what **WebSockets** are for.

<img src="../pics/websocket-compare.png" alt="Normal HTTP vs. HTTP Streaming vs. WebSocket" width="800">

WebSocket (RFC 6455) is a communication protocol that provides **full-duplex** (bidirectional), real-time communication between a client and a server over a single, persistent connection. Either side can send a message at any time without waiting for the other.

## Key Characteristics

| **Feature** | **Description** |
| --- | --- |
| **Communication Type** | Full-duplex — both sides can send and receive messages simultaneously |
| **Connection Handling** | Single persistent connection, kept open until either side closes it or a network failure/timeout occurs |
| **Stateful/Stateless** | Stateful connection — connection-level state is maintained throughout its lifetime; application-level state (sessions, auth, etc.) is managed by the application |
| **Protocol** | WebSocket protocol (RFC 6455), established via an HTTP handshake |
| **Data Format** | Text (commonly JSON) and binary |
| **Real-Time Support** | Yes — bidirectional, low-latency messaging |
| **Browser Support** | Supported natively in all modern browsers via the `WebSocket` API |

## The WebSocket Handshake (HTTP/1.1)

A WebSocket connection does not start from scratch — it **begins as a normal HTTP request**. This is by design. By default, WebSocket uses the same ports as HTTP (80) and HTTPS (443), which helps it work with existing network infrastructure. However, proxies, firewalls, and load balancers must support or permit WebSocket traffic, and other ports can also be used (as in the examples below, which use port 5000).

WebSocket URLs use their own schemes:

| **Scheme** | **Default Port** | **Encryption** |
| --- | --- | --- |
| `ws://` | 80 | Unencrypted |
| `wss://` | 443 | TLS encrypted |

Here is what happens step by step:

1. The client sends a standard HTTP `GET` request, but includes an `Upgrade: websocket` header — this is the client asking: "can we switch to the WebSocket protocol?"
2. If the server supports WebSocket, it responds with `101 Switching Protocols` — meaning "yes, let's switch."
3. From this point on, the connection is **no longer HTTP**. Both sides communicate using the WebSocket protocol over the same underlying TCP connection.

<img src="../pics/ws-flow-http1.png" alt="segment" width="500">

The actual HTTP messages exchanged during the handshake look like this:

**Client request:**

```text
GET /ws HTTP/1.1
Host: localhost:5000
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
```

**Server response:**

```text
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

The `Sec-WebSocket-Key` and `Sec-WebSocket-Accept` headers verify that the server understands the WebSocket handshake — they are not authentication or encryption mechanisms.

Once upgraded, WebSocket messages are carried in one or more lightweight **frames** rather than full HTTP requests with headers. This significantly reduces overhead compared to repeated HTTP round-trips.

> **Note:** The handshake described above applies to HTTP/1.1. WebSocket can also be established over HTTP/2 (RFC 8441) and HTTP/3 (RFC 9220) using an extended CONNECT mechanism instead of the HTTP Upgrade mechanism.

<img src="../pics/ws-types.png" alt="segment" width="800">

## Example — FastAPI Server

FastAPI has built-in WebSocket support. Install the dependencies:

```bash
pip install fastapi "uvicorn[standard]"
```

The `[standard]` extra includes the `websockets` library that Uvicorn needs for WebSocket protocol handling. FastAPI provides the application-level WebSocket API, while Uvicorn handles the underlying wire protocol.

<img src="../pics/websocket-fastapi.png" alt="segment" width="700">

Here is a simple echo server that sends back whatever message the client sends:

```python
import uvicorn
from fastapi import FastAPI, WebSocket, WebSocketDisconnect

app = FastAPI()


@app.websocket("/ws")
async def websocket_endpoint(websocket: WebSocket):
    """Accept a WebSocket connection and echo messages back."""

    await websocket.accept()
    try:
        while True:
            message = await websocket.receive_text()
            print(f"Received: {message}")
            await websocket.send_text(f"Echo: {message}")
    except WebSocketDisconnect:
        print("Client disconnected")


if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=5000)
```

**How it works:**

- The client connects to `ws://localhost:5000/ws`.
- `websocket.accept()` completes the handshake.
- The server loops, waiting for messages with `receive_text()` and responding with `send_text()`.
- When the client disconnects, `WebSocketDisconnect` is raised and the server cleans up.

**Testing with a Python client:**

```python
import asyncio
import websockets


async def main():
    async with websockets.connect("ws://localhost:5000/ws") as ws:
        await ws.send("Hello, server!")
        response = await ws.recv()
        print(f"Server replied: {response}")


asyncio.run(main())
```

> **Note:** The client uses the [`websockets`](https://pypi.org/project/websockets/) library (`pip install websockets`).

## Browser Client with the WebSocket API

In the browser, the built-in `WebSocket` API handles the connection:

```javascript
const ws = new WebSocket("ws://localhost:5000/ws");

ws.onopen = () => {
    console.log("Connected");
    ws.send("Hello from the browser!");
};

ws.onmessage = (event) => {
    console.log("Server says:", event.data);
};

ws.onclose = () => {
    console.log("Disconnected");
};

ws.onerror = (error) => {
    console.log("Error:", error);
};
```

> **Note:** Unlike SSE's `EventSource`, the `WebSocket` API does **not** automatically reconnect if the connection drops. If you need reconnection, you must implement it yourself or use a library like [reconnecting-websocket](https://github.com/pladaria/reconnecting-websocket).

> **Note:** The examples above use `ws://` for local development. In production, use `wss://` to encrypt WebSocket traffic with TLS. Applications should also implement authentication, authorization, and origin validation. Browsers generally restrict insecure WebSocket connections (`ws://`) from pages served over HTTPS.

## When to Use WebSockets

WebSockets are the right choice when both the client and server need to exchange messages in real time — for example, chat applications, multiplayer games, collaborative editing, or live dashboards where the user interacts with the data.

If only the server needs to push updates to the client (and the client just listens), [SSE](21_server_sent_events.md) is usually simpler. If you only need occasional updates, [long polling](20_http_polling_streaming.md) may be sufficient.

| **Pattern**                                             | **Direction**      | **Best for** |
| ------------------------------------------------------- | ------------------ | --- |
| Normal HTTP                                             | Request → Response | Traditional APIs, CRUD operations |
| [Regular polling](20_http_polling_streaming.md)         | Repeated requests  | Periodic status checks |
| [HTTP response streaming](20_http_polling_streaming.md) | Server → Client    | Continuous data delivery (logs, AI responses) |
| [SSE](21_server_sent_events.md)                         | Server → Client    | Real-time notifications, feeds, event streams |
| [Long polling](20_http_polling_streaming.md)            | Server → Client (simulated) | Occasional updates, broad compatibility |
| **WebSockets**                                          | Client ↔ Server    | Chat, gaming, collaborative editing, interactive dashboards |

---

[← Previous: Server-Sent Events (SSE)](21_server_sent_events.md) | [Next: Pagination →](23_pagination.md)
