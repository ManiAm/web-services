# GraphQL

GraphQL is a query language for APIs — it gives clients a way to describe exactly what data they need, and the server returns only that data. On the server side, GraphQL provides a runtime that validates incoming requests against a **schema** (a formal definition of all available types, fields, and operations) and executes them accordingly.

In a traditional REST API, the server exposes many endpoints — `/users`, `/orders`, `/products` — each returning a predefined set of fields. In contrast, a GraphQL API typically exposes a single endpoint (e.g., `/graphql`). Instead of choosing an endpoint, the client sends a structured query that specifies the exact fields and relationships it needs, and the server responds with data that matches that structure.

Facebook developed GraphQL internally in 2012 to address the data-fetching challenges of its mobile applications. It was released as an open-source project in 2015 and is now maintained by the [GraphQL Foundation](https://graphql.org/) under the Linux Foundation. The name refers to its ability to traverse and query data modeled as a graph of related entities.

## Transport

GraphQL itself does not require a specific transport protocol — the core specification defines only the query language, type system, and execution semantics. A separate [GraphQL over HTTP](https://graphql.github.io/graphql-over-http/) specification defines how to exchange GraphQL requests and responses over HTTP.

In practice, most GraphQL APIs use HTTP. The client sends a POST request to a single endpoint, typically `/graphql`, with the query in the request body as a JSON string:

```http
POST /graphql HTTP/1.1
Host: api.example.com
Content-Type: application/json

{
    "query": "{ user(id: 123) { name profile_picture } }"
}
```

Read-only query operations may also use GET requests, with the query passed as a URL query parameter.

For real-time updates, GraphQL supports **subscriptions** — long-lived connections that push data to the client when it changes. Common transport mechanisms for subscriptions include **WebSockets** and **Server-Sent Events (SSE)**.

## GraphQL vs. REST

GraphQL addresses several common challenges in traditional REST APIs:

| Aspect | Traditional REST API | GraphQL |
|--------|----------------------|---------|
| Data fetching | Typically predefined response structures | Client selects requested fields |
| Related data | May require multiple requests | Nested queries retrieve related data in one request |
| Endpoints | Multiple resource-oriented endpoints | Typically a single endpoint; operations are specified in the request document |
| Versioning | Often uses explicit API versions | Encourages incremental schema evolution |
| Error format | API-specific or standardized formats (e.g., RFC 9457) | Standardized GraphQL error structure |
| Type system | Not required by REST | Strongly typed schema |
| Caching | Naturally integrates with HTTP caching | Possible, but often requires additional strategies |

### Over-fetching

Over-fetching occurs when an API returns more data than the client needs. REST endpoints typically return a fixed set of fields. For example, a mobile app that only needs a user's name and profile picture would still receive the entire user profile:

REST — `GET /users/123`:

```json
{
    "id": 123,
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "+123456789",
    "profile_picture": "https://example.com/john.jpg",
    "address": "123 Main St, City, Country",
    "date_of_birth": "1990-01-01"
}
```

With GraphQL, the client specifies exactly which fields it needs:

GraphQL query:

```graphql
query {
    user(id: 123) {
        name
        profile_picture
    }
}
```

GraphQL response:

```json
{
    "data": {
        "user": {
            "name": "John Doe",
            "profile_picture": "https://example.com/john.jpg"
        }
    }
}
```

GraphQL reduces over-fetching at the API level, but efficient data retrieval from underlying databases and services depends on the implementation of the resolvers.

### Under-fetching

Under-fetching occurs when an API does not provide enough data in a single request, forcing the client to make additional calls. For example, an application that needs a user's details along with their recent posts might require two REST requests:

```http
GET /users/123
GET /users/123/posts
```

With GraphQL, the client retrieves everything in a single query:

```graphql
query {
    user(id: 123) {
        name
        posts {
            title
        }
    }
}
```

### Versioning

REST APIs typically use versioned URLs (e.g., `/v1/users`, `/v2/users`) to introduce changes without breaking existing clients. GraphQL encourages API evolution without explicit versioning by adding new fields and deprecating existing ones. Existing queries continue to work as long as the fields, arguments, and types they depend on remain backward-compatible. For example:

```graphql
type User {
    id: ID!
    name: String!
    email: String!
    phone: String @deprecated(reason: "Use phoneNumber instead")
    phoneNumber: String
}
```

Existing clients can continue using `phone`, while newer clients can migrate to `phoneNumber`.

### Error Handling

REST APIs use HTTP status codes (e.g., 404, 500) to indicate errors, but the error response body format varies across APIs. GraphQL defines a standardized response structure. Successfully executed operations return a `data` field. If errors occur during execution, the response may contain both `data` and an `errors` array. If an error prevents execution from beginning — such as a syntax or validation error — the response contains only an `errors` array without `data`:

Successful execution:

```json
{ "data": { "user": { "name": "Alice" } } }
```

Request rejected before execution:

```json
{ "errors": [{ "message": "Cannot query field 'unknown' on type 'User'." }] }
```

## Architecture

A GraphQL system follows a client-server model. The **client** sends requests to a **GraphQL server**, which processes them using three core server-side components: a **schema**, an **execution engine**, and **resolvers**.

<img src="../pics/graphql-arch.png" alt="GraphQL architecture" width="500">

### Client

The client is any application that sends GraphQL requests — for example, a React app using Apollo Client, a mobile app using Relay, or a simple HTTP request from `curl`. The client constructs a GraphQL operation and sends it to the server. There are three types of operations:

- **Query** — read data (e.g., fetch a user's name and email)
- **Mutation** — modify data (e.g., create a new user or update a profile)
- **Subscription** — receive real-time updates when data changes

### Server

The server receives the client's request and processes it through three core components:

#### Schema

The schema defines what the API offers — the types, fields, relationships, arguments, and operations (queries, mutations, and subscriptions) that clients can use. It acts as a contract between the client and server: the client can only request what the schema allows. For example:

```graphql
type User {
    id: ID!
    name: String!
    email: String!
    posts: [Post!]!
}

type Query {
    user(id: ID!): User
    users: [User!]!
}
```

This schema defines a `User` type with four fields and a `Query` type with two operations that clients can invoke. The `!` indicates a non-nullable field, and `[Post!]!` indicates a non-nullable list of non-nullable `Post` objects.

The schema defines the structure of the API but does not dictate how data is retrieved or processed — that logic is handled by resolvers.

#### Execution Engine

The execution engine is the core processing layer of the server. When a request arrives, the execution engine:

1. **Parses** the request — reads the GraphQL operation and converts it into an internal representation.
2. **Validates** it against the schema — checks that all requested fields, types, and arguments exist and are used correctly. If validation fails, the server returns an error without executing the operation.
3. **Executes** the operation — walks through the requested fields and calls the appropriate resolver for each one, assembling the results into a response that matches the shape of the query.

#### Resolvers

Resolvers are functions that fetch the actual data for each field in a query. Each field in the schema can have a corresponding resolver. When the execution engine processes a field, it calls that field's resolver to determine its value.

A resolver may retrieve data from a database, call another API, compute a value, or perform business logic. For example, a resolver for `user(id: 123)` might run a database query to look up the user with that ID and return the result.

## The N+1 Problem

Consider this GraphQL query:

```graphql
{
    users {
        id
        name
        posts {
            title
        }
    }
}
```

This requests each user's ID, name, and the titles of their posts.

In a typical relational database, this corresponds to two tables:

`users` table:

| id | name  |
| -- | ----- |
| 1  | Alice |
| 2  | Bob   |

`posts` table:

| id | user_id | title           |
| -- | ------- | --------------- |
| 1  | 1       | My first post   |
| 2  | 1       | GraphQL Basics  |
| 3  | 2       | REST vs GraphQL |

A naïve GraphQL resolver might do this:

1. Fetch all users:

    ```sql
    SELECT id, name FROM users;
    ```

2. Then, for each user (for example, 100 users):

    ```sql
    SELECT * FROM posts WHERE user_id = 1;
    SELECT * FROM posts WHERE user_id = 2;
    ...
    SELECT * FROM posts WHERE user_id = 100;
    ```

The resolver makes 1 + 100 = 101 queries. This is highly inefficient, especially in ORM-based resolvers (such as Sequelize, Prisma, or SQLAlchemy) that lazily fetch relationships.

### Solving the N+1 Problem

Instead of executing a separate query for each user, a batching mechanism collects the user IDs and retrieves all posts in a single query:

```sql
SELECT id, name FROM users;
SELECT user_id, title FROM posts WHERE user_id IN (1, 2, 3, ..., 100);
```

The results are grouped by `user_id` and returned to the corresponding resolvers — reducing 101 queries down to 2.

<img src="../pics/dataloader.png" alt="dataloader" width="600">

The most common tool for this is [DataLoader](https://github.com/graphql/dataloader), which provides two key mechanisms:

- **Batching** — combines multiple data-fetching requests into a single backend request
- **Request-scoped caching** — avoids repeatedly fetching the same data within a single request

DataLoader requires an appropriately implemented batch-loading function — it does not automatically optimize SQL queries. Other solutions include SQL joins, ORM eager loading, and query planning.

> The N+1 problem is not unique to GraphQL — it also occurs in REST APIs and ORMs whenever related data is loaded lazily.

## Trade-offs

GraphQL offers significant advantages, but it also introduces its own challenges:

| Challenge | Description |
|-----------|-------------|
| Server complexity | Requires schema design, resolver implementation, validation, and execution logic |
| Query complexity | Deeply nested or expensive queries can consume significant server resources |
| Caching | URL-based HTTP caching is harder with POST requests; often requires application-level strategies |
| N+1 problem | Naïve resolver implementations can generate excessive backend requests |
| Authorization | Access control must account for individual objects, fields, and operations |
| File uploads | Binary file uploads are not defined by the core GraphQL specification |

---

[← Previous: OData (Open Data Protocol)](10_odata.md) | [Next: GraphQL Request →](12_graphql_request.md)
