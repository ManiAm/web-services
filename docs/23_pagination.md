# Pagination

Pagination is the practice of dividing a large API result set into smaller, manageable chunks called **pages**. Instead of returning an entire dataset at once, the server returns a limited subset of records per request, often along with metadata (such as the current page, page size, a link, or a token for fetching the next page).

<img src="../pics/pagination.png" alt="Pagination overview" width="800">

## Why Pagination Matters

- **Better Client-Side Experience** — Browsers and mobile apps can struggle to process very large responses, leading to slow rendering or crashes. Receiving data in small pages lets the client display results quickly and load more as needed, keeping the interface responsive.

- **Lower Network Bandwidth Usage** — Smaller responses mean fewer bytes sent over the network per request, which improves response times. When clients only need a portion of the data (for example, the first page of search results), the remaining pages are never transferred, saving bandwidth overall.

- **Improved Server Performance** — Returning millions of records in a single response would use a large amount of CPU, memory, and network bandwidth at once. Pagination breaks the work into smaller pieces, keeping resource usage predictable and freeing the server to handle other requests at the same time.

- **Reduced Database Load** — Fetching an entire table in one query can be expensive, especially when sorting, filtering, or joining data. Pagination limits how many rows the database needs to return per query, which reduces memory usage and can speed up execution when backed by proper indexes. That said, pagination alone does not make every query fast — if the underlying query still needs to scan or sort a large number of rows, the database work remains significant.

## Pagination Strategies

For web APIs, the two widely used pagination strategies are **offset-based** and **cursor-based**:

- **Offset-based** — the client specifies how many records to skip and how many to return (e.g., `LIMIT 20 OFFSET 100`). Stateless and simple, but performance degrades at high offsets because the database must scan and discard skipped rows.

- **Cursor-based** — the server provides a token (a cursor) that the client passes back to fetch the next page. Under the hood, it typically relies on **keyset queries** that seek directly to the right position rather than counting rows to skip.

<img src="../pics/pagination-stra.png" alt="segment" width="500">

Offset-based pagination is generally **stateless**. Cursor-based pagination can also be stateless when the cursor contains sufficient information to reconstruct the next query. Alternatively, a cursor may reference pagination state maintained on the server — for example, [Google's API guidelines](https://google.aip.dev/158) describe designs that save page tokens in a database. Stateless implementations are a natural fit for horizontally scaled and load-balanced environments, where any server can handle any request.

The sections below cover offset-based pagination first, then introduce keyset querying — the database-level technique that makes cursor-based pagination efficient — before explaining cursor-based pagination itself.

> **Note:** Other pagination mechanisms exist — such as [database cursors](https://github.com/ManiAm/relational-databases/blob/master/docs/25_cursors.md) (a database-managed pointer for iterating through query results) and search-engine [scroll APIs](https://www.elastic.co/guide/en/elasticsearch/reference/current/scroll-api.html). These are distinct from API-level cursor-based pagination and maintain server-side state, making them more complex to manage in stateless, horizontally scaled HTTP architectures.


## Offset-Based Pagination

Offset-based pagination is the simplest and most common approach. The client specifies how many records to skip and how many to return, using one of two common variants.

### Offset–Limit

The client provides two parameters:

- **`limit`** — the maximum number of records to return
- **`offset`** — the number of records to skip before returning results

Example request:

```http
GET /users/123/orders?limit=5&offset=20
```

This skips the first 20 records and returns the next 5 (records 21–25).

<img src="../pics/pagination-offset.png" alt="Offset-based pagination" width="600">

Internally, the server typically translates this to a SQL query like:

```sql
SELECT *
FROM orders
WHERE user_id = 123
ORDER BY created_at, id
LIMIT 5 OFFSET 20;
```

> See [`LIMIT` / `OFFSET`](https://github.com/ManiAm/relational-databases/blob/master/docs/10_sql_dql.md#limiting-results) for a refresher on the SQL syntax.

Imagine the result after filtering the `orders` table to `user_id = 123` and sorting by `created_at` and `id` (primary key of each order):

| Row | id | created_at | amount | Offset Status |
|---|---|---|---|---|
| 1 | 5 | 2026-01-01 | $20 | ⏭ Skipped (offset) |
| 2 | 12 | 2026-01-03 | $35 | ⏭ Skipped (offset) |
| ... | ... | ... | ... | ⏭ Rows 3–20 skipped |
| 21 | 87 | 2026-06-10 | $15 | ✅ Returned |
| 22 | 91 | 2026-06-12 | $42 | ✅ Returned |
| 23 | 95 | 2026-06-15 | $28 | ✅ Returned |
| 24 | 99 | 2026-06-18 | $63 | ✅ Returned |
| 25 | 104 | 2026-06-20 | $11 | ✅ Returned |
| 26 | 108 | 2026-06-22 | $55 | Not requested |

> **Note:** The `ORDER BY` clause includes both `created_at` and `id` to ensure deterministic ordering. Without a unique tie-breaker like `id`, rows with identical `created_at` values may appear in an unpredictable order across requests. [PostgreSQL explicitly recommends](https://www.postgresql.org/docs/current/queries-limit.html) using a unique ordering when combining `LIMIT` and `OFFSET`.

For a real-world example of offset–limit pagination, see the [InfluxDB Pagination Documentation](https://docs.influxdata.com/influxdb/v2/api/pagination/).

### Page–Limit

A common variant replaces `offset` with a `page` number:

- **`limit`** — the number of records per page
- **`page`** — the page number (typically starting at 1)

This is more intuitive because it matches how people naturally think about pages (page 1, page 2, page 3, and so on).

The server internally converts the page number to an offset:

```text
offset = (page - 1) × limit
```

Example request:

```http
GET /users/123/orders?limit=5&page=5
```

For page 5 with a limit of 5, the offset is `(5 - 1) × 5 = 20`, producing the same underlying query as the offset–limit example above.

### Trade-Offs

Offset-based pagination is easy to understand and implement, but it has notable drawbacks for large datasets:

- **Performance degrades at high offsets.** The database typically needs to process and skip preceding rows before returning the requested page. As the offset increases, the query generally becomes more expensive. [PostgreSQL confirms](https://www.postgresql.org/docs/current/queries-limit.html) that skipped rows still need to be computed internally.

- **Results can become inconsistent.** If records are inserted or deleted while a client is paginating, items may be duplicated or skipped between pages.

    For example, suppose the sorted result set is [10, 20, 30, 40, 50, …] and the first request with `limit=3` returns records 10, 20, 30. Before the next request, a new record with sort value 5 is inserted, shifting the sorted set to [5, 10, 20, 30, 40, 50, …]. Each existing row's position moves forward by one. The second request at `offset=3` now returns 30, 40, 50 — record 30 appears on both pages.

    <img src="../pics/duplicate-example.png" alt="Duplicate record during offset pagination" width="700">


## Keyset Querying

Keyset querying (also called the **seek method**) addresses the two main problems with offset querying — performance degradation at high offsets and inconsistent results during concurrent writes — by replacing the row-count offset with a value-based anchor.

Instead of saying "skip 1000 rows and give me the next 20," the client says "give me the next 20 rows after the last row I saw." The server uses the sort-key values of that last row in a `WHERE` clause, and the database can seek directly to that position using an index — no matter how deep into the result set the client has progressed.

### How It Works

Using the same `orders` table from the offset examples, here is how keyset querying retrieves results:

**First page** — no anchor yet, so just fetch the first batch:

```sql
SELECT *
FROM orders
WHERE user_id = 123
ORDER BY created_at, id
LIMIT 5;
```

| id | created_at | amount |
|---|---|---|
| 5 | 2026-01-01 | $20 |
| 12 | 2026-01-03 | $35 |
| 23 | 2026-01-15 | $18 |
| 31 | 2026-02-02 | $50 |
| 42 | 2026-02-10 | $29 |

The client records the sort-key values of the last row: `created_at = '2026-02-10'` and `id = 42`.

**Second page** — the client passes those values back, and the server uses them in a `WHERE` clause:

```sql
SELECT *
FROM orders
WHERE user_id = 123
  AND (created_at, id) > ('2026-02-10', 42)
ORDER BY created_at, id
LIMIT 5;
```

The database uses a [row-value comparison](https://www.postgresql.org/docs/current/functions-comparisons.html#ROW-WISE-COMPARISON) — `(created_at, id) > ('2026-02-10', 42)` — which works like a compound "greater than" across both columns: it first compares `created_at`, and only uses `id` to break ties. With a composite index — an index that covers multiple columns — on `(user_id, created_at, id)`, the database can seek directly to the right position in the index and read the next 5 entries. It does not scan or discard any preceding rows, so the cost is the same regardless of how deep the client has progressed.

### Why It Solves the Offset Problems

**Consistent performance** — With an offset query, `OFFSET 10000` forces the database to process and skip 10,000 rows before returning the requested page. With keyset querying and a suitable index, the cost of retrieving a page remains relatively stable regardless of pagination depth, because the database can seek directly to the anchor rather than processing all preceding rows.

Under ideal indexed conditions, the approximate complexity is:

| Strategy | Time complexity |
|---|---|
| Offset query | O(offset + page size) |
| Keyset query | O(log N + page size) |

Where *N* is the number of indexed entries. [PostgreSQL documents](https://www.postgresql.org/docs/current/queries-limit.html) both the overhead of skipping rows and the optimization possible with indexed ordering.

**Stability during writes** — The anchor is a *value*, not a *position*. If a new row is inserted before the anchor, it does not shift subsequent rows forward — the `WHERE` clause still seeks to the same point. This avoids the duplicate and skipped-record problems caused by positional shifts during concurrent inserts and deletes.

However, keyset querying does not guarantee a frozen view of the data (snapshot consistency) across requests. New rows inserted before the anchor will not appear in results, rows whose sort keys change may be duplicated or skipped, and deleted rows may disappear before being retrieved.

### Requirements

- **Deterministic, unique ordering.** The sort key must produce a total order, meaning every row occupies a unique position in the sorted sequence. A single column like `created_at` is not safe on its own because multiple rows can share the same timestamp. Always include a unique tie-breaker, typically the primary key: `ORDER BY created_at, id`.
- **A matching composite index.** For the query above, an index on `(user_id, created_at, id)` lets the database seek directly to the anchor position if the optimizer chooses an appropriate index scan. Without it, the database may fall back to a sequential scan (reading every row in the table), which eliminates the performance advantage of keyset querying.
- **Non-null sort keys.** Sort-key columns should preferably be `NOT NULL`. The row-value comparison above assumes non-null values — [SQL comparisons involving `NULL`](https://www.postgresql.org/docs/current/functions-comparison.html) evaluate to unknown rather than true or false, which can cause rows to be silently excluded from results. If nullable columns are unavoidable, the keyset predicate must explicitly account for `NULL` ordering (e.g., `NULLS LAST`).

> **Note:** If a row's sort key changes between requests (for example, an `updated_at` timestamp is modified), that row may appear twice or be skipped. Using immutable sort keys — such as a creation timestamp combined with a unique ID — avoids this problem.

### Limitations

- **No random page access.** The client can only move forward (or backward) from a known position — it cannot jump to "page 50" without traversing the preceding pages.
- **Tied to a fixed sort order.** Each supported sort order should have a suitable index for efficient retrieval. One index may support multiple sort orders, including reverse scans.

Keyset querying provides query-level efficiency. An API can expose the sort-key values directly as request parameters, or encapsulate them in an opaque cursor. The latter approach — cursor-based pagination — decouples the API contract from the database schema, as the next section explains.


## Cursor-Based Pagination

Cursor-based pagination is an API-level strategy in which the client passes a **cursor** — an opaque token — to identify where pagination should continue. It is commonly implemented using [keyset queries](#keyset-querying), with the token encapsulating the sort-key values. However, a cursor may also represent an existing resource ID (as in [Stripe's `starting_after` parameter](https://docs.stripe.com/api/pagination)), an encoded offset, or a reference to server-side pagination state.

### The Cursor Abstraction

When cursor-based pagination is backed by keyset queries, the server wraps the sort-key values in an opaque token rather than exposing them directly in the API. This decouples the client from the database schema.

**Initial request** (no cursor):

```http
GET /users/123/orders?limit=5
```

**Response:**

```json
{
    "orders": [
        { "id": 16 },
        { "id": 17 },
        { "id": 18 },
        { "id": 19 },
        { "id": 20 }
    ],
    "next_cursor": "eyJpZCI6MjB9",
    "has_more": true
}
```

The client passes the cursor back to the server without interpreting its contents.

> **Note:** This example uses Base64-encoded JSON for simplicity. Base64 encoding does not provide security or true opacity. Production APIs may use signed tokens to prevent tampering, encrypted tokens to conceal their contents, or randomly generated tokens that reference server-side state. [Google's API design guidelines](https://google.aip.dev/158) explicitly note that Base64 encoding alone is insufficient to make a page token opaque.

> **Note:** The field names in the response (`next_cursor`, `has_more`) are illustrative. There is no universal pagination response format.

**Next request:**

```http
GET /users/123/orders?limit=5&after=eyJpZCI6MjB9
```

Internally, the server decodes the cursor to extract the keyset values and runs a keyset query:

```sql
SELECT *
FROM orders
WHERE user_id = 123
  AND id > 20
ORDER BY id
LIMIT 5;
```

The client never sees `id > 20` — it only sees the opaque token `eyJpZCI6MjB9`. This means the server can change the sort columns, switch from a single-column key to a composite key, or restructure the index without breaking existing clients.

### Why Wrap Keyset in a Cursor?

Cursor-based pagination inherits all the [performance and consistency advantages of keyset querying](#why-it-solves-the-offset-problems). When an opaque cursor is used, it adds **decoupling**:

- **Schema independence.** Raw keyset parameters (e.g., `?after_created_at=...&after_id=...`) expose the sort columns as part of the public contract — any schema change breaks clients. An opaque cursor hides these details, allowing the server to evolve its schema freely.
- **Flexibility.** The token can encode additional state beyond sort keys — such as filter parameters, a shard identifier, or a version number — without changing the API surface.
- **Tamper resistance.** Production tokens can be protected using different mechanisms depending on the goal:

    | Mechanism | Purpose |
    |---|---|
    | Base64 | Encoding (not security) |
    | HMAC signature | Detects unauthorized modification |
    | Authenticated encryption | Provides both confidentiality and integrity |
    | Random server-side token | Indirection to stored pagination state |

### Trade-Offs

Cursor-based pagination inherits the [keyset limitations](#limitations) — no random page access and a requirement for deterministic sort orders with matching indexes. It adds a small amount of additional complexity:

- **Encoding and decoding.** The server must generate and validate cursors on every request, potentially including encoding, signing, encryption, or server-side state lookups.
- **Opaque to clients.** Clients cannot construct cursors manually — they must follow the links the server provides, which makes debugging and ad-hoc testing slightly harder.

## Pagination Response Metadata

When a server returns a page of results, it typically includes **pagination metadata** alongside the data so the client knows where it is in the result set and how to fetch more. The exact fields vary by API, but most follow one of a few common patterns.

### Offset-Based Metadata

For offset or page-based pagination, the server usually returns enough information for the client to calculate which page it is on and how many pages exist:

```json
{
    "orders": [ ... ],
    "pagination": {
        "total": 125,
        "page": 5,
        "limit": 5,
        "total_pages": 25
    }
}
```

| Field | Description |
|---|---|
| `total` | Total number of records matching the query |
| `page` | The current page number |
| `limit` (or `per_page`) | Number of records per page |
| `total_pages` | Total number of pages (`⌈total / limit⌉`) |
| `offset` | Number of records skipped (sometimes included instead of `page`) |

> **Note:** Computing an exact `total` often involves an additional `COUNT(*)` query, although other approaches are possible (such as window functions like `COUNT(*) OVER ()`). Exact counts can be expensive on large datasets, so some APIs omit them or return approximate counts.

### Cursor-Based Metadata

For cursor-based pagination, the server provides opaque tokens for navigating forward (and sometimes backward). Total counts are typically omitted, but can be included if needed:

```json
{
    "orders": [ ... ],
    "next_cursor": "eyJpZCI6MjB9",
    "previous_cursor": "eyJpZCI6MTZ9",
    "has_more": true
}
```

| Field | Description |
|---|---|
| `next_cursor` (or `after`) | Opaque token to fetch the next page |
| `previous_cursor` (or `before`) | Opaque token to fetch the previous page (if supported) |
| `has_more` (or `has_next_page`) | Boolean indicating whether more results exist |

A common technique for determining `has_more` without running an expensive count query is to request one extra record — `limit + 1` — from the database. For example, if the client requests five records, the server queries for six:

```sql
SELECT *
FROM orders
WHERE user_id = 123
  AND id > 20
ORDER BY id
LIMIT 6;
```

If the database returns all six records, the server strips the extra record, returns only the first five to the client, and sets `has_more = true`. The `next_cursor` is derived from the last **returned** record (the fifth), not the extra one. If the database returns fewer than six records, the server returns whatever is available and sets `has_more = false`.

### Link Headers

Some APIs communicate pagination through HTTP `Link` headers instead of (or in addition to) the response body. [GitHub's REST API](https://docs.github.com/en/rest/using-the-rest-api/using-pagination-in-the-rest-api) is a well-known example:

```http
Link: <https://api.github.com/user/repos?page=2&per_page=10>; rel="next",
      <https://api.github.com/user/repos?page=5&per_page=10>; rel="last"
```

| Relation (`rel`) | Description |
|---|---|
| `next` | URL for the next page |
| `prev` | URL for the previous page |
| `first` | URL for the first page |
| `last` | URL for the last page |

This follows the [IETF RFC 8288 (Web Linking)](https://datatracker.ietf.org/doc/html/rfc8288) standard. The advantage is that the client can follow the links directly without constructing URLs manually.

### How Major APIs Handle It

| API | Style | Key response fields |
|---|---|---|
| [GitHub](https://docs.github.com/en/rest/using-the-rest-api/using-pagination-in-the-rest-api) | Page-based, cursor-based, or time-based, depending on the endpoint | `Link` header with `next`, `prev`, `first`, `last` |
| [Stripe](https://docs.stripe.com/api/pagination) | Cursor-based using resource IDs | `has_more`, `url`, `data` |
| [Slack](https://api.slack.com/docs/pagination) | Primarily cursor-based | `response_metadata.next_cursor` |
| [Twitter/X](https://developer.x.com/en/docs/x-api/pagination) | Token-based cursor pagination | `meta.next_token`, `meta.result_count` |
| [Spotify](https://developer.spotify.com/documentation/web-api) | Offset-based for many collection endpoints | `total`, `limit`, `offset`, `next`, `previous` |

There is no universal standard for pagination metadata. Each API defines its own field names and structure, so always consult the specific API's documentation.

## Choosing a Strategy

The following table summarizes the key trade-offs between the two main API-level pagination strategies:

| Consideration | Offset-Based | Cursor-Based (Keyset-backed) |
|---|---|---|
| Ease of implementation | Simple | More complex |
| Random page access | Supported | Generally not supported |
| Performance at large depths | Typically degrades | Generally stable with suitable indexes |
| Concurrent modifications | Susceptible to positional shifts | Resistant to positional shifts |
| Snapshot consistency | Not guaranteed | Not guaranteed |
| Deterministic ordering | Required for reliable pagination | Required for reliable pagination |
| Server-side state | Usually not required | Implementation-dependent |
| Total count | Commonly provided | Often omitted |
| Best suited for | Traditional page navigation | Large datasets, feeds, infinite scrolling |

For most applications with small-to-medium datasets and traditional page-number navigation, **offset-based pagination** is a practical choice. For large-scale, high-throughput, or real-time systems where data is consumed sequentially, **keyset-backed cursor-based pagination** is generally preferable.

## Recommended Practices

Regardless of which strategy you choose, the following guidelines help ensure a reliable and developer-friendly pagination experience:

- **Set a default page size.** Provide a sensible default (such as 20 or 50 records) so clients do not need to specify a limit on every request.
- **Enforce a maximum page size.** Cap the allowed limit on the server side to prevent excessively large requests from consuming too many resources.
- **Use deterministic ordering.** As discussed in the [keyset requirements](#requirements), always include an `ORDER BY` clause that produces a fully unique row order — either through a single unique column or a combination of columns with a unique tie-breaker. [Microsoft's EF Core documentation](https://learn.microsoft.com/en-us/ef/core/querying/pagination) explicitly recommends this for both offset and keyset queries.
- **Validate inputs.** Reject invalid offsets, page numbers, limits, and cursors with clear error messages.
- **Keep cursors opaque.** Do not require clients to understand or construct cursor internals.
- **Validate cursor context.** Ensure that a cursor is valid for the requested collection, filters, and sort order. Perform resource authorization independently on every request — a valid cursor should never substitute for access control.
- **Plan for cursor evolution.** Hiding sort keys behind an opaque cursor allows the server to evolve its implementation, but previously issued cursors still need to be supported, migrated, or expired appropriately. Consider adding a version field or expiration time to cursor tokens.
- **Avoid unnecessary total counts.** Skip expensive `COUNT(*)` queries on large tables unless the client specifically needs a total.
- **Preserve filters across pages.** Keep filtering and sorting parameters consistent across paginated requests to ensure coherent result sets.
- **Introduce pagination early.** Design collection endpoints with pagination from the start. Retrofitting pagination onto an endpoint that previously returned all records can introduce backward-incompatible behavior. [Google's API design guidelines](https://google.aip.dev/158) explicitly emphasize this.

---

[← Previous: WebSockets](22_websockets.md) | [Next: Rate Limiting →](24_rate_limiting.md)
