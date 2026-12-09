# Webhooks

A **webhook** is a way for one application to automatically notify another when something happens. When a specific event occurs in one system, webhook sends an HTTP `POST` request to a URL that the other system has registered in advance. The receiving system then processes the event data included in that request.

<img src="../pics/webhooks-new.png" alt="Webhooks overview" width="900">

**Why not just keep checking for updates?** You could — that's called **polling**, where a client repeatedly asks "anything new?" But polling wastes resources when nothing has changed. Webhooks flip this around: the server **pushes** a notification only when an event actually occurs. This is more efficient and delivers updates in near-real-time.

> **Note:** Webhooks and regular APIs work together — they are complementary, not competing approaches. A system might use webhooks for real-time notifications *and* a REST API for on-demand data retrieval.

Here are some common real-world uses of webhooks:

- **CI/CD** — Automatically start a build or deploy when code is pushed to a repository (see [Jenkins-pipeline](https://github.com/ManiAm/Jenkins-pipeline) for a working example)
- **Service integrations** — Keep third-party services in sync when data changes (e.g., update a dashboard when a database record is modified)
- **Notifications** — Send alerts when something important happens, such as a new GitHub commit or a payment confirmation

## Key Characteristics

| **Feature** | **Description** |
| --- | --- |
| **Communication Type** | Event-driven (push-based) |
| **Connection Handling** | Independent HTTP request per delivery; underlying TCP connection may be reused |
| **Stateful/Stateless** | Typically stateless request-response; applications may maintain state for retries and tracking |
| **Protocol** | HTTP/HTTPS, typically using `POST` |
| **Data Format** | Typically JSON; XML or form data may also be used |
| **Real-Time Support** | Near-real-time; delivery latency depends on implementation and network conditions |
| **Communication Efficiency** | Event-triggered — eliminates unnecessary polling requests |
| **Delivery Guarantees** | Implementation-dependent; see [Delivery Reliability](#delivery-reliability) |
| **Security** | HTTPS, HMAC signatures, shared secrets, and other authentication mechanisms |

Each webhook delivery is a single, standalone HTTP request — the sender makes a request, the receiver responds, and the connection is done. There is no need to keep a connection open between deliveries. This is different from technologies like [WebSockets](22_websockets.md), where both sides maintain a persistent, always-open connection.

> **Note:** Even though each HTTP request is independent (stateless at the protocol level), the applications on either side can still keep track of things like which events have been processed, which deliveries failed and need retrying, and whether a duplicate event has already been handled.

## Delivery Reliability

Webhooks rely on HTTP communication, which means delivery can fail due to network errors, receiver outages, or request timeouts. Unlike persistent messaging systems, webhooks do not inherently provide guaranteed delivery, ordering, or exactly-once processing.

Production webhook implementations should consider:

- **Acknowledgment** — Return an HTTP `2xx` response after successfully accepting an event.
- **Retries** — Depending on the provider, failed deliveries may be retried automatically or require explicit redelivery.
- **Duplicate detection** — Use unique event or delivery identifiers to prevent duplicate processing.
- **Idempotency** — Ensure that processing the same event multiple times does not produce unintended side effects.
- **Event ordering** — Do not assume events arrive in the order in which they occurred unless the provider guarantees it.
- **Asynchronous processing** — Accept events quickly and use a background worker or message queue for time-consuming operations.

> **Note:** For GitHub specifically, the server expects a successful HTTP response within **10 seconds**. GitHub does not automatically redeliver failed webhook deliveries — failed deliveries must be redelivered manually or programmatically.

## GitHub Webhooks

A GitHub webhook sends an HTTP `POST` request to an external URL whenever a specific event occurs. These events can include pushes, pull requests, issue updates, and more.

GitHub supports webhooks at multiple levels:

- **Repository-level** — Triggered by events in a specific repository.
- **Organization-level** — Triggered by events across all repositories in an organization.
- **GitHub App** — Triggered by events the app is subscribed to.

Webhooks are configured in a repository's (or organization's) settings and require a **payload URL** where GitHub sends the event data. They enable automation such as triggering CI/CD pipelines, updating external databases, or integrating with third-party tools.

## Example: Receiving GitHub Webhooks Locally

In this example we configure a webhook on a GitHub repository and write a small local server that receives the events. There are two key parts to understand:

### What Happens When a Webhook Is Configured

When you add a webhook to a GitHub repository, you provide a **payload URL** — this is the address GitHub will call whenever an event occurs. From that point on, every time something happens in the repository (a push, a pull request, an issue update, etc.), GitHub automatically sends an HTTP `POST` request to that URL. The request body contains a JSON payload describing the event.

Your server listens at that URL, receives the `POST` request, and processes the event data however you need — for example, starting a build, sending a notification, or logging the change.

### Why a Shared Secret Is Needed

There is a problem: your webhook URL is just a regular HTTP endpoint. If someone discovers it, they could send fake requests to it and trick your server into acting on events that never happened. To prevent this, GitHub and your server share a **secret** — a password that only the two of them know. Here is how it works:

1. You choose a secret string and enter it in **both** the GitHub webhook settings and your server's environment (`GITHUB_WEBHOOK_SECRET`).

2. When GitHub delivers an event, it uses the secret to compute an **HMAC-SHA256 signature** over the raw request body and includes the result in the `X-Hub-Signature-256` header.

3. Your server receives the request, computes the same HMAC-SHA256 using its copy of the secret and the incoming request body, and compares the two signatures.

4. If they match, the request is authentic — only GitHub (who knows the secret) could have produced that signature. If they don't match, the request is rejected with an HTTP `403`.

<img src="../pics/github-webhook-example.png" alt="GitHub webhook HMAC signature verification flow" width="700">

### Exposing Your Local Server to the Internet

There is one more piece to set up. GitHub needs to send requests to a **publicly reachable URL**, but your development server is running on `localhost`, which is not accessible from the internet. To bridge this gap, you can use a tunneling tool that creates a public URL and forwards incoming requests to your local machine. Some common options:

| **Tool** | **How It Works** |
| --- | --- |
| **[ngrok](https://ngrok.com/)** | Creates a tunnel — GitHub sends requests directly through the tunnel to your local server |
| **[Smee.io](https://smee.io/)** | Acts as a proxy — GitHub sends to a Smee channel, and a local client forwards the events to your server via SSE |
| **[Webhook.site](https://webhook.site)** | Captures and displays incoming requests in a web UI — useful for inspecting payloads without writing any code |
| **[Pipedream RequestBin](https://pipedream.com/requestbin)** | Similar to Webhook.site — captures requests for inspection and allows building workflows on top |

In this example we use **ngrok** because it forwards the raw HTTP request unchanged — the exact bytes GitHub sent arrive at your local server, so HMAC signature verification works correctly. Tools like Smee.io re-serialize the JSON payload before forwarding, which can alter the original bytes and break signature verification.

### Using ngrok

[ngrok](https://ngrok.com/) is a tunneling and reverse proxy service that exposes locally running applications through publicly accessible endpoints. It also provides traffic inspection and replay capabilities, which are useful for debugging and testing webhooks.

**1. Install ngrok:**

```bash
sudo snap install ngrok
```

**2. Authenticate:**

Create an account on the [ngrok website](https://ngrok.com/) and obtain a token. Then add it to your local configuration:

```bash
ngrok config add-authtoken <your-authtoken>
```

**3. Start the tunnel on port 5000:**

```bash
ngrok http 5000
```

Note the generated forwarding URL:

```text
Forwarding  https://744f-76-14-48-209.ngrok-free.app -> http://localhost:5000
```

<img src="../pics/ngrok-example.png" alt="segment" width="900">

### Setting Up a Local Webhook Receiver

Use Python FastAPI to create an HTTP server that listens for `POST` requests on port 5000.

> **Note:** This example is for demonstration and local testing purposes. It includes basic signature verification, but a production webhook receiver would require additional error handling, logging, and security hardening.

```python
import os
import hmac
import hashlib

import uvicorn
from fastapi import FastAPI, Request, Header
from fastapi.responses import JSONResponse

app = FastAPI()

WEBHOOK_SECRET = os.environ.get("GITHUB_WEBHOOK_SECRET", "")


def verify_signature(body: bytes, signature_header: str) -> bool:
    """Verify the GitHub webhook HMAC-SHA256 signature."""

    if not WEBHOOK_SECRET or not signature_header:
        return False

    expected = "sha256=" + hmac.new(
        WEBHOOK_SECRET.encode(),
        body,
        hashlib.sha256,
    ).hexdigest()

    return hmac.compare_digest(expected, signature_header)


@app.post("/webhook")
async def webhook(request: Request,
                  x_github_event: str = Header(None),
                  x_hub_signature_256: str = Header(None)):
    """Handle incoming webhook events from GitHub."""

    body = await request.body()

    if not verify_signature(body, x_hub_signature_256 or ""):
        return JSONResponse(content="Invalid signature", status_code=403)

    if request.headers.get("content-type", "").split(";")[0] != "application/json":
        return JSONResponse(content="Unsupported Media Type", status_code=415)

    payload = await request.json()

    print_repository_info(payload)
    print_sender_info(payload)

    print(f"Event: {x_github_event}")

    if x_github_event == "push":
        print_push_info(payload)

    return {"success": True}


def print_repository_info(payload: dict):
    """Extract and print repository details from the webhook payload."""

    repository = payload.get("repository", {})

    repo_name = repository.get("name")
    full_name = repository.get("full_name")
    repo_url = repository.get("html_url")
    description = repository.get("description")
    visibility = repository.get("visibility")

    owner_dict = repository.get("owner", {})
    owner_name = owner_dict.get("login")

    print(f"Repository: {repo_name}")
    print(f"Full Name: {full_name}")
    print(f"URL: {repo_url}")
    print(f"Description: {description}")
    print(f"Owner: {owner_name}")
    print(f"Visibility: {visibility}")


def print_sender_info(payload: dict):
    """Extract and print the sender's login from the webhook payload."""

    sender = payload.get("sender", {})
    sender_login = sender.get("login")
    print(f"Sender: {sender_login}")


def print_push_info(payload: dict):
    """Extract and print the head commit message from a push event."""

    head_commit = payload.get("head_commit") or {}
    msg = head_commit.get("message")
    print(f"Head commit: {msg}")


if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=5000)
```

**Running the receiver:**

Choose a secret string and set it as the `GITHUB_WEBHOOK_SECRET` environment variable before starting the server. You will use this same secret later when configuring the webhook on GitHub.

```bash
export GITHUB_WEBHOOK_SECRET="your-secret-here"
python webhook_receiver.py
```

The `verify_signature` function compares the `X-Hub-Signature-256` header sent by GitHub against an HMAC-SHA256 hash of the raw request body, using this shared secret. If the two do not match, the request is rejected with a `403` response.

### Configuring the GitHub Webhook

1. Go to your repository **Settings → Webhooks**.
2. Click **Add webhook**.
3. Paste the ngrok URL followed by the endpoint path (e.g., `https://xyz.ngrok-free.app/webhook`).
4. Enter a **Secret** (the same value used in the `GITHUB_WEBHOOK_SECRET` environment variable).
5. Select `application/json` as the content type.
6. Choose the events you want to trigger the webhook.

<img src="../pics/webhooks_github.png" alt="GitHub webhook configuration" width="800">

#### Content Type Options

GitHub webhooks support two content types:

- **`application/json`** — The payload is sent directly as a JSON string in the request body.

- **`application/x-www-form-urlencoded`** — The entire JSON payload is URL-encoded and transmitted as a form parameter named `payload`. The receiver must first extract the `payload` parameter from the form data and then parse the JSON document from it.

For example, the same event delivered in each format:

| **Content Type** | **Request Body** |
| --- | --- |
| `application/json` | `{"action":"opened","number":42}` |
| `application/x-www-form-urlencoded` | `payload=%7B%22action%22%3A%22opened%22%2C%22number%22%3A42%7D` |

> **Note:** `application/json` is the recommended choice. The URL-encoded format still carries the full JSON structure inside the `payload` parameter — it does not flatten the data into individual form fields.

#### Ping Event

When you add a webhook, GitHub automatically sends a **ping event** to the specified URL to verify that the webhook is correctly configured and reachable. The ping payload contains a `zen` message (a random GitHub proverb) and a `hook` object with details such as the webhook ID and its configuration.

<img src="../pics/webhooks_github_ping.jpg" alt="GitHub webhook ping event" width="400">


## Webhooks vs. Polling vs. WebSockets

The following comparison provides context for when to use each approach:

| **Feature** | **HTTP Polling** | **Webhooks** | **WebSockets** |
| --- | --- | --- | --- |
| Communication model | Pull | Push | Bidirectional |
| Initiator | Polling client | Event sender | Either peer after establishment |
| Persistent connection required | No | No | Yes |
| Communication pattern | Repeated HTTP requests | Event-triggered HTTP requests | Messages over an open connection |
| Update latency | Depends on polling interval | Typically low | Typically low |
| Receiving HTTP endpoint required | No | Yes, reachable by sender | No separate callback endpoint |
| Typical use | Periodic status checks | GitHub events, payment notifications | Chat, live dashboards |

---

[← Previous: gRPC Workflow and Example](18_gRPC_example.md) | [Next: HTTP Long Polling and HTTP Streaming →](20_http_polling_streaming.md)
