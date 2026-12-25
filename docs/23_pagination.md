# Pagination

Pagination is the practice of dividing a large API result set into smaller, manageable chunks called **pages**. Instead of returning an entire dataset at once, the server returns a limited subset of records per request, often along with metadata (such as the current page, page size, a link, or a token for fetching the next page).

<img src="../pics/pagination.png" alt="Pagination overview" width="800">

## Why Pagination Matters

- **Better Client-Side Experience** — Browsers and mobile apps can struggle to process very large responses, leading to slow rendering or crashes. Receiving data in small pages lets the client display results quickly and load more as needed, keeping the interface responsive.

- **Lower Network Bandwidth Usage** — Smaller responses mean fewer bytes sent over the network per request, which improves response times. When clients only need a portion of the data (for example, the first page of search results), the remaining pages are never transferred, saving bandwidth overall.

- **Improved Server Performance** — Returning millions of records in a single response would use a large amount of CPU, memory, and network bandwidth at once. Pagination breaks the work into smaller pieces, keeping resource usage predictable and freeing the server to handle other requests at the same time.

- **Reduced Database Load** — Fetching an entire table in one query can be expensive, especially when sorting, filtering, or joining data. Pagination limits how many rows the database needs to return per query, which reduces memory usage and can speed up execution when backed by proper indexes. That said, pagination alone does not make every query fast — if the underlying query still needs to scan or sort a large number of rows, the database work remains significant.

## Pagination Strategies

There are two widely used approaches to pagination, each with different trade-offs:

- **Offset-based** — the client specifies which position to start from and how many records to return.
- **Cursor-based** — the client provides a cursor, such as an opaque token or a record identifier, representing a position in the result set.

The sections below explain each strategy in detail.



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
SELECT * FROM orders
WHERE user_id = 123
ORDER BY created_at, id
LIMIT 5 OFFSET 20;
```

> For more details on `LIMIT` and `OFFSET` in SQL, see [Limiting Results](https://github.com/ManiAm/relational-databases/blob/master/docs/10_sql_dql.md#limiting-results).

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

Here is a real-world example: [InfluxDB Pagination Documentation](https://docs.influxdata.com/influxdb/v2/api/pagination/)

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

- **Results can become inconsistent.** If records are inserted or deleted while a client is paginating, items may be duplicated or skipped between pages. For example, the first request returns records 10, 20, 30. A new record 5 is then inserted, shifting all rows forward. The second request at `offset=3` now returns 30, 40, 50 — record 30 appears twice.

    <img src="../pics/duplicate-example.png" alt="Duplicate record during offset pagination" width="700">


## Cursor-Based Pagination

Cursor-based pagination uses a **cursor** — a value representing a position in an ordered result set, such as an opaque token or a record identifier — to retrieve the next or previous page of results. A common implementation is **keyset pagination**, where the server uses the sorting values of the last returned record to query subsequent records efficiently.

### How It Works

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

Internally, if the cursor encodes `id = 20`, the server translates this to:

```sql
SELECT * FROM orders
WHERE user_id = 123 AND id > 20
ORDER BY id
LIMIT 5;
```

This returns up to five orders with IDs greater than 20, ordered by ID. With an appropriate index, the database can seek directly to the cursor position without scanning preceding rows.

For multi-column sorting (for example, by `created_at` and `id`), the cursor contains both values:

```sql
SELECT * FROM orders
WHERE user_id = 123
  AND (created_at, id) > ('2026-12-13 10:00:00', 100)
ORDER BY created_at, id
LIMIT 50;
```

With a corresponding composite index:

```sql
CREATE INDEX idx_orders_user_created_at_id
ON orders (user_id, created_at, id);
```

For the single-column cursor example (`ORDER BY id`), a suitable index would be:

```sql
CREATE INDEX idx_orders_user_id_id
ON orders (user_id, id);
```

Appropriate indexes and fully unique ordering are important for efficient keyset pagination. [PostgreSQL's documentation](https://www.postgresql.org/docs/current/indexes-ordering.html) covers index design for ordered queries.

### Advantages

- **Efficient at large depths.** With an appropriate index, the database can locate the cursor position efficiently and retrieve subsequent records without scanning and discarding all preceding rows. As a result, performance is generally less sensitive to pagination depth compared to offset-based pagination.
- **More consistent results.** Because results are anchored to sorting values rather than a row count, cursor-based pagination is less susceptible to duplicates and skipped records caused by concurrent insertions and deletions. However, it does not provide a consistent snapshot of the dataset across requests. If sorting values change between requests (for example, an `updated_at` timestamp is modified), records may still shift position and appear twice or be missed. Using immutable sorting values, such as a creation timestamp combined with a unique ID, reduces this risk.
- **Well-suited for real-time feeds.** Infinite scrolling, activity streams, and similar use cases benefit from cursor-based pagination.

### Trade-Offs

- **More complex to implement.** The server must generate, encode, and decode cursors, and the client must store and pass them.
- **Limited random page access.** Clients generally cannot jump directly to an arbitrary page number without obtaining or previously storing the corresponding cursor.
- **Requires a deterministic sort order.** Keyset pagination requires a stable, unique ordering, which may be based on a single column (such as `id`) or a combination of columns (such as `created_at` and `id`). [Microsoft's EF Core documentation](https://learn.microsoft.com/en-us/ef/core/querying/pagination#keyset-pagination) explicitly recommends fully unique ordering and describes multi-column keyset pagination.

## Pagination Response Metadata

When a server returns a page of results, it typically includes **metadata** alongside the data so the client knows how to navigate through the full result set. The exact fields vary by API, but most fall into a few common patterns.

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

For cursor-based pagination, the server provides opaque tokens for navigating forward (and sometimes backward), without exposing total counts:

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

A common technique for determining `has_more` without an expensive count query is to retrieve `limit + 1` records. For example, if the client requests five records:

```sql
SELECT * FROM orders
WHERE user_id = 123 AND id > 20
ORDER BY id
LIMIT 6;
```

If six records are returned, the server returns only the first five and sets `has_more = true`. The `next_cursor` is generated from the last **returned** record (the fifth), not the extra record. If fewer than six records are returned, the server returns the available records and sets `has_more = false`.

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
| [GitHub](https://docs.github.com/en/rest/using-the-rest-api/using-pagination-in-the-rest-api) | Link headers + page-based | `Link` header with `next`, `prev`, `first`, `last` |
| [Stripe](https://docs.stripe.com/api/pagination) | Cursor-based | `has_more`, `url`, `data` |
| [Slack](https://api.slack.com/docs/pagination) | Cursor-based | `response_metadata.next_cursor` |
| [Twitter/X](https://developer.x.com/en/docs/twitter-api/pagination) | Cursor-based | `meta.next_token`, `meta.result_count` |
| [Spotify](https://developer.spotify.com/documentation/web-api) | Offset-based | `total`, `limit`, `offset`, `next`, `previous` |

There is no universal standard for pagination metadata. Each API defines its own field names and structure, so always consult the specific API's documentation.

## Choosing a Strategy

| Consideration | Offset-Based | Cursor-Based (Keyset) |
|---|---|---|
| Ease of implementation | Simple | More complex |
| Random page access | Supported | Generally not supported |
| Performance at large depths | Typically degrades | Generally stable with suitable indexes |
| Consistency during writes | Susceptible to duplicates and skipped records | More resistant to concurrent changes |
| Snapshot consistency | Not guaranteed | Not guaranteed |
| Sorting requirements | Deterministic ordering recommended | Stable, unique ordering required |
| Total page count | Commonly provided via a separate count | Possible, but often omitted |
| Best suited for | Admin dashboards, traditional page navigation | Large datasets, feeds, infinite scrolling |

For most applications with small-to-medium datasets and traditional page-number navigation, **offset-based pagination** is a practical choice.

For large-scale, high-throughput, or real-time systems, **cursor-based pagination** is the more robust approach.

## Recommended Practices

- **Default page size.** Provide a reasonable default (such as 20 or 50 records) so clients do not need to specify a limit on every request.
- **Maximum page size.** Enforce a server-side upper limit to prevent excessively large requests from consuming too many resources.
- **Deterministic ordering.** Always use an `ORDER BY` clause that establishes a fully unique ordering, either through a single unique column or a combination of columns. [Microsoft's EF Core documentation](https://learn.microsoft.com/en-us/ef/core/querying/pagination) explicitly recommends this.
- **Input validation.** Reject invalid offsets, page numbers, limits, and cursors with clear error messages.
- **Opaque cursors.** Avoid requiring clients to understand or construct cursor internals.
- **Total counts.** Avoid running expensive `COUNT(*)` queries on large tables unless specifically required by the client.
- **Consistent filters.** Preserve filtering and sorting parameters across pages to ensure coherent result sets.
- **Introduce pagination early.** Design collection endpoints with pagination from the beginning. Adding pagination to an existing API that previously returned all records can introduce backward-incompatible behavior for existing clients. [Google's API design guidelines](https://google.aip.dev/158) explicitly emphasize this.

---

[← Previous: WebSockets](22_websockets.md) | [Next: Rate Limiting →](24_rate_limiting.md)
