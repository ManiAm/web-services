# HTTP Streaming and HTTP Long Polling

HTTP is fundamentally a request-response protocol — the client asks, and the server answers. But what if the server needs to push updates to the client, such as new messages, live scores, or status changes? Before [WebSockets](22_websockets.md) and [Server-Sent Events (SSE)](21_server_sent_events.md) became widely available, developers needed to work within standard HTTP to solve this problem. Two patterns emerged: **HTTP streaming** and **HTTP long polling**.

Both use standard HTTP request-response semantics and do not require a separate protocol. Although historically implemented over HTTP/1.1, both patterns also work over HTTP/2 and HTTP/3.

## The Problem with Regular Polling

In standard polling, the client sends a request to the server at fixed intervals (e.g., every 2 seconds) to check for new data. If no new data is available, the server responds immediately without waiting — typically returning an empty result or an indication that no updates are available.

<img src="../pics/polling-regular.png" alt="Regular polling sequence diagram" width="550">

This approach is simple but can be inefficient when updates are infrequent — many responses carry no useful data, yet each one consumes bandwidth, server resources, and a full HTTP request-response cycle. Shorter intervals increase responsiveness but waste more resources; longer intervals reduce waste but delay updates.

## HTTP Streaming

### How HTTP Streaming Works

A natural approach to the polling problem is to keep a single response open and stream data through it as updates become available. Instead of sending each update as a separate response, the server **keeps a single response open** and writes data into it incrementally. The client reads from this open response continuously.

<img src="../pics/http-streaming.png" alt="HTTP streaming sequence diagram" width="550">

HTTP streaming relies on the ability to transmit a response body incrementally without waiting for the entire response to be generated. In HTTP/1.1, streaming responses of unknown length commonly use [**chunked transfer encoding**](https://github.com/ManiAm/hypertext-transfer-protocol/blob/master/docs/07-http-entities.md#chunked-transfer-encoding), indicated by the `Transfer-Encoding: chunked` header. HTTP/2 and HTTP/3 instead carry response content in DATA frames and do not use chunked transfer encoding.

> **Note:** The term "HTTP streaming" can also refer to streaming request bodies from client to server. This document focuses on **response streaming**, where the server incrementally delivers data to the client.

> **Note:** An individual HTTP chunk (or DATA frame) does not necessarily correspond to exactly one application-level message. Intermediaries or clients may split or combine the received bytes. Application-level message boundaries must be defined separately — for example, using newline delimiters.

### Key Characteristics

| **Feature** | **Description** |
| --- | --- |
| **Communication Type** | Server push over a single open response |
| **HTTP Lifecycle** | Single long-lived HTTP response |
| **Protocol** | Standard HTTP (HTTP/1.1, HTTP/2, HTTP/3) |
| **Data Format** | Any (JSON, text, binary) |
| **Real-Time Support** | Near-real-time; data can be transmitted as it becomes available, subject to buffering and flow control |
| **Browser Support** | Supported by modern browsers through the Fetch API and ReadableStream |

### Advantages

- No repeated HTTP request-response overhead while the stream remains active.
- Potentially lower latency than polling approaches because there is no gap between successive requests.
- Uses standard HTTP — works with existing infrastructure.

### Limitations

- Some intermediaries (proxies, load balancers) may buffer the response body, delaying delivery of individual chunks.
- If the connection drops, the client must reconnect and may miss data sent during the gap (no built-in reconnection like SSE).
- Holding long-lived connections consumes server resources.
- Not all HTTP client libraries handle streaming responses naturally.

### Example — FastAPI Server

```python
import asyncio
import json

import uvicorn
from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()


async def event_generator():
    """Yield a JSON-encoded message every 2 seconds."""

    counter = 0
    while True:
        counter += 1
        data = json.dumps({"count": counter}) + "\n"
        yield data
        await asyncio.sleep(2)


@app.get("/stream")
async def stream():
    """Stream data to the client over a single open HTTP response."""

    return StreamingResponse(event_generator(), media_type="application/x-ndjson")


if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=5000)
```

**Testing:**

The client calls `GET /stream` and reads from the response as data arrives:

```bash
curl -N http://localhost:5000/stream
```

Output (a new line appears every 2 seconds):

```text
{"count": 1}
{"count": 2}
{"count": 3}
...
```

The `-N` flag disables curl's output buffering so each piece of data is printed as soon as it arrives.

> **Note:** This example sends data every 2 seconds, so the response is never idle. In a real application where data arrives unpredictably, long gaps without data may cause intermediaries to terminate the stream. Raw HTTP streaming has no standard heartbeat format — you would need to define your own (e.g., a special JSON message that the client filters out). [SSE](21_server_sent_events.md) solves this with a standardized comment syntax (`: heartbeat`) that keeps the connection active without generating application events.
>
> Connection-level mechanisms like TCP keepalive or HTTP/2 PING detect unresponsive peers but do not necessarily prevent intermediaries from closing an idle HTTP response.

### The Intermediary Problem

HTTP streaming is efficient, but it has a practical weakness: **intermediaries can break it**. Proxies, load balancers, and firewalls were traditionally designed around the HTTP request-response model — they expect a response to have a beginning and an end. A response that *never finishes* causes problems:

- **Buffering proxies** may accumulate response data before forwarding it to the client, delaying updates until a buffer threshold is reached or the response completes — which for a stream may be never.

- **Timeout enforcement** — firewalls and load balancers may kill connections that stay open "too long," assuming a response that hasn't completed is stuck.

- **Connection tracking** — NAT devices and corporate proxies may drop long-lived connections to reclaim resources.

Modern infrastructure provides mechanisms to mitigate these issues — such as disabling response buffering (e.g., Nginx's `proxy_buffering off`) and configuring appropriate timeouts. However, intermediary behavior must still be considered when deploying HTTP streaming in production. In the early 2000s, these problems were especially severe, and they led developers to create a workaround: **HTTP long polling**.

## HTTP Long Polling

### How Long Polling Works

Long polling takes a different approach to solve the same problem. Instead of keeping a single response open indefinitely (which intermediaries may break), the server **keeps each request pending** until new data is available (or a timeout occurs). Once the server responds, the client immediately sends another request. Each exchange is a complete HTTP request-response cycle, making long polling generally less susceptible to response-buffering issues than HTTP streaming. However, intermediary timeouts can still interrupt long-pending requests.

<img src="../pics/polling-long.png" alt="Long polling sequence diagram" width="550">

The key difference from regular polling: the server does not respond immediately when there is no data. Instead, it waits.

> **Note:** Each poll is a separate HTTP request-response exchange. However, the underlying transport connection can be reused across polls — a TCP connection in HTTP/1.1 and HTTP/2, or a QUIC connection in HTTP/3. Sending a new HTTP request does not necessarily mean establishing a new transport connection.

### Key Characteristics

| **Feature** | **Description** |
| --- | --- |
| **Communication Type** | Simulated push (client-initiated) |
| **HTTP Lifecycle** | Repeated request-response cycles; each request held pending until data or timeout |
| **Protocol** | Standard HTTP (HTTP/1.1, HTTP/2, HTTP/3) |
| **Data Format** | Any (JSON, XML, text) |
| **Real-Time Support** | Near-real-time; latency depends on response time + gap between successive requests |
| **Browser Support** | Universal — works in any HTTP client |

### Advantages

- Works with most standard HTTP clients and servers — no special protocol support required.
- Generally passes through firewalls, proxies, and load balancers since each exchange is a standard, complete HTTP request-response cycle. However, intermediary timeouts may need to be configured to allow long-pending requests.
- Simple to implement for both client and server.

### Limitations

- Each polling cycle requires a complete HTTP request-response exchange, including headers, although multiple updates can be batched into a single response.
- The gap between receiving a response and sending the next request introduces a small delay.
- Holding many pending requests consumes server resources, including connection state, memory, and asynchronous tasks or threads depending on the server's concurrency model.
- Server and intermediary timeouts may terminate long-pending requests before data arrives.

### Example — FastAPI Server

```python
import asyncio

import uvicorn
from fastapi import FastAPI, Query, Response
from fastapi.responses import JSONResponse

app = FastAPI()

latest_message = {"text": "No updates yet", "id": 0}
condition = asyncio.Condition()


@app.post("/publish")
async def publish(message: dict):
    """Publish a message and notify waiting clients."""

    async with condition:
        latest_message["text"] = message.get("text", "")
        latest_message["id"] += 1
        condition.notify_all()

    return {"status": "published"}


@app.get("/poll")
async def poll(
    since: int = Query(0, ge=0),
    timeout: int = Query(30, ge=1, le=60),
):
    """Wait until a new message arrives or the timeout expires."""

    async with condition:
        try:
            await asyncio.wait_for(
                condition.wait_for(lambda: latest_message["id"] > since),
                timeout=timeout,
            )
        except asyncio.TimeoutError:
            return Response(status_code=204)

        return JSONResponse(content=latest_message.copy())


if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=5000)
```

**How it works:**

- The client calls `GET /poll?since=<last_id>`.
- The server keeps the request pending until a new message is published or the timeout expires.
- When a message arrives, `asyncio.Condition` wakes all waiting handlers immediately — there is no internal polling delay.
- If the timeout expires, the server returns `204 No Content` with no body.
- The client then sends another request using the received message ID.

**Testing:**

Terminal 1 — start the server:

```bash
python server.py
```

Terminal 2 — start a long poll (this will hang, waiting for data):

```bash
curl -i "http://localhost:5000/poll?since=0"
```

Terminal 3 — publish a message:

```bash
curl -X POST http://localhost:5000/publish \
  -H "Content-Type: application/json" \
  -d '{"text": "Hello, world!"}'
```

Terminal 2 immediately receives:

```text
{"text":"Hello, world!","id":1}
```

The client then sends another request with the new ID:

```bash
curl -i "http://localhost:5000/poll?since=1"
```

> **Note:** This is a simplified, single-process, latest-message-only implementation. It does not guarantee delivery of every published message. Production systems would typically use message queues, event logs, persistent identifiers, and retry mechanisms.

## HTTP Streaming vs. Long Polling

| **Aspect** | **HTTP Streaming** | **Long Polling** |
| --- | --- | --- |
| HTTP lifecycle | One long-lived HTTP response | A new HTTP request-response exchange per polling cycle |
| Transport connection | Remains active while streaming | Can be reused across polls |
| Response completion | Remains open across multiple updates | Completes when data arrives or timeout occurs |
| Request overhead | One initial request per stream | One request per polling cycle |
| Latency | Continuous delivery, subject to buffering | Potential gap between successive polls |
| Intermediary compatibility | May require buffering and timeout configuration | Generally less susceptible to buffering issues; timeouts may still apply |
| Automatic reconnection | Application-managed | Application-managed |
| Message framing | Application-defined delimiters (e.g., newlines) | HTTP response boundaries (multiple updates can be batched) |
| Implementation complexity | Slightly more complex (streaming response and message parsing) | Relatively simple |

In summary, HTTP streaming generally reduces request overhead by delivering multiple updates through a single long-lived response. Long polling delivers updates through repeated, complete HTTP request-response exchanges, making it less susceptible to response-buffering issues. Both approaches have trade-offs involving latency, resource consumption, intermediary compatibility, and implementation complexity. Modern uses of HTTP streaming include AI-generated responses, real-time logs, incremental query results, and large data transfers.

> **Note:** Server-Sent Events (SSE), covered in the [next document](21_server_sent_events.md), is a standardized form of HTTP streaming that defines a text-based event format (`text/event-stream`), automatic reconnection through the browser's `EventSource` API, and optional event IDs that allow clients to communicate their last received event when reconnecting. Recovering missed events requires server-side retention and replay support.

---

[← Previous: Webhooks](19_webhooks.md) | [Next: Server-Sent Events (SSE) →](21_server_sent_events.md)
