# Retries, Backoff, and Jitter

In distributed systems, requests sometimes fail — not because anything is fundamentally wrong, but because of transient issues like connection timeouts, a server restarting during a deployment, or a brief overload. Rate-limited requests (HTTP `429 Too Many Requests`) are another common case: the request itself is valid, but the server is asking the client to slow down.

When a failure is transient, retrying the request is often the right response. But retries must be done carefully. Uncontrolled retries can overwhelm an already-struggling server, turning a temporary problem into a prolonged outage. Three mechanisms work together to make retries reliable:

| Concept     | Purpose                        | Problem it Solves                        |
| ----------- | ------------------------------ | ---------------------------------------- |
| **Retry**   | Reattempt a failed request     | Transient network or service errors      |
| **Backoff** | Increase delay between retries | Prevent overloading a struggling service |
| **Jitter**  | Add randomness to delay        | Prevent synchronized retry storms        |

The diagram below illustrates the difference between the three approaches. Three clients (green, red, blue) each make retry attempts shown as colored bars along a timeline. With plain **retries**, all three clients retry at fixed intervals and their attempts cluster together. With **backoff**, the gaps between retries grow over time, but the clients still retry at the same moments. With **jitter**, randomness shifts each client's retries to different points in time, spreading the load.

<img src="../pics/retry.png" alt="Retries, backoff, and jitter illustrated" width="750">

## Retries

A retry simply means reattempting an operation that failed. If a client sends a request and it times out, the client retries. If it times out again, it retries once more — but only up to a configured limit.

Retries are effective when the failure is **transient**: a connection timeout, a server that was temporarily overloaded, or a rate limit that will reset shortly. They are not appropriate for **permanent failures** — a `400 Bad Request` (malformed input) or an exhausted billing quota will not succeed no matter how many times the client retries. Some failures fall in between — for example, a `401 Unauthorized` may be worth retrying once after refreshing credentials, but not repeatedly.

Retries must also be **bounded**. A maximum retry count (e.g., 3 retries after the initial attempt) ensures the client eventually gives up and surfaces the error rather than retrying indefinitely. An overall retry deadline (e.g., 30 seconds total) is also important, since each attempt may itself take several seconds before timing out.

### Retry Storms

If many clients experience the same failure at the same time (for example, during a brief server restart), they may all retry simultaneously. This flood of retries can overwhelm the recovering server, making the outage worse — a phenomenon known as a **retry storm**. Backoff and jitter are designed to prevent this.

## Backoff

Backoff means increasing the delay between successive retry attempts instead of retrying immediately. The most common approach is **exponential backoff**, where each retry waits roughly twice as long as the previous one:

| Retry | Wait Time          |
| ----- | ------------------ |
| 1st   | 1 s                |
| 2nd   | 2 s                |
| 3rd   | 4 s                |
| 4th   | 8 s                |
| 5th   | 16 s               |
| 6th   | 30 s (capped)      |

This gives the server progressively more time to recover and prevents clients from hammering it at a constant rate.

In practice, backoff is usually configured with a **maximum backoff cap** — an upper bound on the wait time (e.g., 30 seconds or 1 minute), so a client does not wait unreasonably long between attempts.

## Jitter

While exponential backoff spaces out retries over time, it leaves one problem unsolved: **synchronization**.

If many clients fail at the same time — during a network partition or a server restart — they all compute the same backoff intervals (1s, 2s, 4s, 8s). This means they all retry at the same moments, producing synchronized bursts of traffic that can overwhelm the server again. This is known as the **thundering herd** problem.

Jitter solves this by adding a random variation to each backoff interval. With full jitter and a calculated backoff of 4 seconds, one client may wait 0.9s, another 2.8s, another 3.7s. This spreads retries across time and reduces coordinated spikes.

A common formula for **exponential backoff with full jitter**:

```text
sleep = random_between(0, min(cap, base × 2^attempt))
```

- `base` is the initial wait time (e.g., 1 second).
- `cap` is the maximum backoff interval (e.g., 30 seconds).
- `attempt` is the zero-based retry index, where 0 is the first retry.

| Retry | Attempt index | Exponential backoff | With full jitter |
| ----- | ------------- | ------------------- | ---------------- |
| 1st   | 0             | 1 s                 | 0–1 s            |
| 2nd   | 1             | 2 s                 | 0–2 s            |
| 3rd   | 2             | 4 s                 | 0–4 s            |
| 4th   | 3             | 8 s                 | 0–8 s            |
| 5th   | 4             | 16 s                | 0–16 s           |
| 6th   | 5             | 30 s (capped)       | 0–30 s           |

Exponential backoff with jitter is a widely adopted retry strategy in production systems. It is used by AWS SDKs, Google Cloud client libraries, and gRPC, among others.

## Additional Considerations

When retrying requests — whether due to transient failures or rate limits — three additional concerns apply:

- **Respect the `Retry-After` header.** When a server returns `429 Too Many Requests` or `503 Service Unavailable`, it may include a `Retry-After` header specifying how long the client should wait. The value can be a delay in seconds (e.g., `Retry-After: 120`) or an absolute HTTP date (e.g., `Retry-After: Fri, 18 Dec 2026 12:00:00 GMT`). The client should not retry earlier than the indicated time. If the required delay exceeds the client's overall retry deadline, the client should stop retrying.

- **Idempotency.** A failed response does not necessarily mean the operation failed on the server — the server may have processed the request successfully, but the response was lost before reaching the client. Retrying in this case could create a duplicate. HTTP methods like GET, PUT, and DELETE are idempotent by definition, making them generally safer to retry. Non-idempotent operations like POST and PATCH require additional safeguards — if the server supports idempotency keys, the client should reuse the same key across all retry attempts for the same logical operation.

- **Retry amplification.** In a multi-layer system, retries at different layers can multiply. If a client, an API gateway, and an application server each retry up to 3 times, a single failed operation can generate up to 27 downstream requests. To avoid this, coordinate retry policies across layers and, where practical, concentrate retries at a single layer.

> For how these strategies apply specifically to rate-limited requests — including retry eligibility and when to stop retrying — see [Client-Side Strategies for Handling Rate Limits](24_rate_limiting.md#client-side-strategies-for-handling-rate-limits).

---

[← Previous: Input Validation](26_input_validation.md) | [Next: Authentication and Authorization →](28_authentication_and_authorization.md)
