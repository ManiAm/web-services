# Server-Sent Events (SSE)

In the [previous document](20_http_polling_streaming.md) we covered HTTP streaming — a technique where the server keeps a single HTTP response open and writes data into it incrementally. That approach works, but it leaves three things up to you: the message format, reconnection logic, and event tracking.

**Server-Sent Events (SSE)** is HTTP streaming with all three of those problems solved by a standard:

| | **Raw HTTP Streaming** | **SSE** |
| --- | --- | --- |
| **Message format** | You define your own (e.g., NDJSON) | Standardized `text/event-stream` with `data`, `event`, `id`, and `retry` fields |
| **Reconnection** | You implement it yourself | The browser's `EventSource` API reconnects automatically |
| **Event tracking** | You build your own mechanism | Built-in `id` field + `Last-Event-ID` header on reconnection |

Under the hood, the HTTP mechanics are the same — one request, one long-lived response, data streamed incrementally. SSE just standardizes what travels inside that response and how the client handles it.

<img src="../pics/SSE.png" alt="Raw HTTP streaming vs. SSE side-by-side comparison" width="900">

SSE is ideal for applications that require continuous server-to-client updates, such as live news feeds, stock tickers, real-time notifications, or AI-generated text streaming.

## SSE Event Format

SSE uses a simple UTF-8 text-based format. Each event is one or more `field: value` lines, followed by a **blank line** that marks the end of that event.

The simplest possible event contains just a `data` field:

```text
data: Hello, world!

```

A more complete event can include an ID, a custom event type, and a payload:

```text
id: 42
event: update
data: {"price": 142.50, "symbol": "AAPL"}

```

The four standard fields are:

- **`data`** — The event payload. At least one `data` field is needed to dispatch an event. Multiple `data` lines are joined with newlines.

- **`event`** — Specifies a custom event type. Defaults to `"message"` if omitted or empty.

- **`id`** — An application-defined event identifier. The browser stores the most recent ID and sends it back as `Last-Event-ID` on reconnection (see [Automatic Reconnection](#automatic-reconnection) below).

- **`retry`** — Specifies the reconnection delay in milliseconds.

An SSE stream can also contain **comments** — lines starting with `:` — which are silently ignored by the client. Comments are commonly used as heartbeats to keep the connection alive during idle periods (see [Heartbeats](#heartbeats) below).

## Automatic Reconnection

One of SSE's key advantages over raw HTTP streaming is built-in reconnection. Here is how it works:

1. The server may include an `id` field with each event to support tracking and recovery.
2. The browser's `EventSource` stores the most recently received `id`.
3. If the connection drops, `EventSource` automatically reconnects and sends the last received ID in the `Last-Event-ID` request header.
4. The server can use this header to resume from where the client left off, enabling the application to recover missed events and detect duplicates.

<img src="../pics/auto-reconnect.png" alt="segment" width="700">

Reconnection stops if:
- The client explicitly calls `source.close()`.
- The server responds to a reconnection attempt with HTTP `204 No Content`.
- A fatal connection error occurs (e.g., CORS failure, invalid URL).

> **Note:** Automatic reconnection is handled by the browser's `EventSource` API. However, actually resuming from the correct event requires the server to maintain a log or buffer of recent events and replay them based on `Last-Event-ID`. The reconnection mechanism alone does not guarantee recovery of missed events.

## Example — FastAPI Server

```python
import asyncio
import json
import time

import uvicorn
from fastapi import FastAPI, Request
from fastapi.responses import StreamingResponse

app = FastAPI()


async def event_generator(request: Request):
    """Generate SSE-formatted events every 2 seconds."""

    event_id = 0
    while True:
        if await request.is_disconnected():
            break

        event_id += 1
        data = json.dumps({"time": time.ctime(), "id": event_id})

        yield f"id: {event_id}\n"
        yield f"data: {data}\n"
        yield "\n"

        await asyncio.sleep(2)


@app.get("/events")
async def sse(request: Request):
    """Stream SSE events to the client."""

    return StreamingResponse(
        event_generator(request),
        media_type="text/event-stream",
        headers={
            "Cache-Control": "no-cache",
            "X-Accel-Buffering": "no",
        },
    )


if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=5000)
```

**How it works:**

- Each event is formatted with an `id` and `data` field, followed by a blank line.
- The `media_type="text/event-stream"` header tells the client this is an SSE stream.
- `Cache-Control: no-cache` prevents caches from reusing a stored response without first revalidating it with the origin server (per RFC 9111).
- `X-Accel-Buffering: no` disables response buffering in Nginx (see [Nginx configuration](#nginx-configuration) below).
- The server checks `request.is_disconnected()` to stop generating events when the client disconnects.

> **Note:** This example demonstrates SSE formatting and streaming, but does not implement event recovery. Each new connection starts its own event counter from zero. To support recovery after reconnection, the server would need to read the `Last-Event-ID` request header and replay missed events from a shared event log or buffer.

> **Note:** The example above manually constructs the SSE wire format using `StreamingResponse` to show what happens under the hood. In practice, you can use higher-level alternatives that handle the formatting for you:
>
> - **FastAPI native SSE** (v0.135.0+) — built-in [`EventSourceResponse`](https://fastapi.tiangolo.com/tutorial/server-sent-events/) and `ServerSentEvent` from `fastapi.sse`. No extra dependency needed.
> - **[sse-starlette](https://github.com/sysid/sse-starlette)** — a mature third-party package with additional features such as automatic heartbeat pings, graceful shutdown handling, and send timeouts.

**Testing with curl:**

The `-N` flag disables curl's output buffering so events are printed as they arrive.

```bash
curl -N http://localhost:5000/events
```

Output:

```text
id: 1
data: {"time": "Sun Dec 13 15:30:01 2026", "id": 1}

id: 2
data: {"time": "Sun Dec 13 15:30:03 2026", "id": 2}

id: 3
data: {"time": "Sun Dec 13 15:30:05 2026", "id": 3}
```

## Browser Client with EventSource

In the browser, the built-in `EventSource` API handles SSE parsing, reconnection, and event dispatch:

```javascript
const source = new EventSource("/events");

// Default "message" events (no event type specified by the server)
source.onmessage = (event) => {
    const data = JSON.parse(event.data);
    console.log("Received:", data);
};

// Custom event types require addEventListener
// (e.g., if the server sends "event: update")
source.addEventListener("update", (event) => {
    const data = JSON.parse(event.data);
    console.log("Update:", data);
});

// Error handling — check readyState to determine what happened
source.onerror = () => {
    if (source.readyState === EventSource.CONNECTING) {
        console.log("Connection lost — reconnecting...");
    } else if (source.readyState === EventSource.CLOSED) {
        console.log("Connection closed.");
    }
};
```

`EventSource` has three states:

| **State** | **Value** | **Description** |
| --- | --- | --- |
| `CONNECTING` | 0 | Establishing or reestablishing the connection |
| `OPEN` | 1 | Connection established and receiving events |
| `CLOSED` | 2 | Connection closed; no further automatic reconnection |

> **Note:** `EventSource` only supports `GET` requests and does not allow setting custom request headers. It does support cookie-based authentication (use `new EventSource(url, { withCredentials: true })` for cross-origin credentialed requests). If you need custom headers or `POST`, consider using the [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) with a `ReadableStream` instead.

## Nginx Configuration

When serving SSE through Nginx as a reverse proxy, response buffering must be disabled. Otherwise, Nginx may hold back events until the buffer is full, delaying delivery to the client.

```nginx
location /events {
    proxy_pass http://127.0.0.1:5000;
    proxy_http_version 1.1;
    proxy_buffering off;
    proxy_cache off;
    proxy_set_header Connection '';
    proxy_read_timeout 86400s;
}
```

| **Directive** | **Purpose** |
| --- | --- |
| `proxy_http_version 1.1` | Use HTTP/1.1 for communication with the upstream server |
| `proxy_buffering off` | Forward the upstream response incrementally without buffering |
| `proxy_cache off` | Disable Nginx proxy caching for the event stream |
| `proxy_set_header Connection ''` | Clear the `Connection` header, avoiding an explicit connection-close instruction to the upstream server |
| `proxy_read_timeout 86400s` | Close the upstream connection if no response data is received for 24 hours. This measures the interval between successive reads, not the total lifetime of the connection — a stream that sends data frequently can remain open indefinitely. |

> **Note:** The `X-Accel-Buffering: no` header set in the FastAPI response also disables Nginx buffering on a per-response basis. The `proxy_buffering off` directive in the Nginx config achieves the same effect at the location level.

## Heartbeats

An SSE server may have no application events to send for extended periods. During these idle gaps, intermediaries (reverse proxies, load balancers, firewalls) may assume the connection is dead and close it. To prevent this, the server periodically sends a lightweight **heartbeat** to keep the connection alive.

<img src="../pics/heartbeat.png" alt="SSE heartbeat keeping the connection alive during idle periods" width="550">

SSE has a built-in mechanism for this: **comments**. Any line starting with `:` is a comment — it is sent over the wire like normal data, keeping the connection active, but the browser's `EventSource` silently discards it. Your message handler never sees it.

```text
: heartbeat
```

This is one of the advantages SSE has over raw HTTP streaming — heartbeats are handled at the protocol level without polluting your application events. Here is an example of adding heartbeats to the FastAPI generator:

```python
async def event_generator(request: Request):
    event_id = 0
    idle_seconds = 0

    while True:
        if await request.is_disconnected():
            break

        if has_new_data():
            event_id += 1
            data = get_data()
            yield f"id: {event_id}\ndata: {json.dumps(data)}\n\n"
            idle_seconds = 0
        else:
            idle_seconds += 1
            if idle_seconds >= 15:
                yield ": heartbeat\n\n"
                idle_seconds = 0

        await asyncio.sleep(1)
```

The WHATWG specification suggests sending comments approximately every 15 seconds to help prevent idle connection timeouts.

## Connection Limits

With HTTP/1.1, browsers commonly limit connections to approximately six per origin. Since an SSE stream occupies one connection for its entire duration, opening multiple SSE streams from the same page (or across tabs) can quickly exhaust this limit.

HTTP/2 and HTTP/3 mitigate this problem through multiplexing — multiple HTTP streams share a single underlying connection, so an SSE stream does not block other requests.

## SSE vs. WebSockets

SSE and [WebSockets](22_websockets.md) both enable real-time communication, but they serve different use cases:

| **Aspect** | **SSE** | **WebSockets** |
| --- | --- | --- |
| Direction | Server → Client only | Bidirectional (full-duplex) |
| Protocol | Standard HTTP response streaming | WebSocket protocol, established through an HTTP handshake |
| Reconnection | Built into `EventSource` | Application must implement reconnection |
| Event recovery | Application-managed using event IDs and `Last-Event-ID` | Application-managed |
| Data format | UTF-8 text only | Text and binary |
| Browser API | `EventSource` | `WebSocket` |
| Typical use cases | Notifications, live feeds, AI text streaming | Chat, gaming, collaborative editing |

If your application only needs the server to push updates to the client, SSE is simpler to implement and works within standard HTTP infrastructure. Use WebSockets when both sides need to exchange messages over a single connection.

> **Note:** SSE is unidirectional, but the overall application does not have to be. The client can still send data to the server through separate HTTP requests (e.g., `POST` to publish a message) while receiving updates via SSE.

---

[← Previous: HTTP Long Polling and HTTP Streaming](20_http_polling_streaming.md) | [Next: WebSockets →](22_websockets.md)
