# GraphQL Request

The [previous document](11_graphql.md) introduced the three GraphQL operation types — query, mutation, and subscription — in the Architecture section. This document explains them in more detail and covers the structure of a GraphQL request.

When a client wants to interact with a GraphQL API, it sends a **request** containing a **GraphQL document**. A document is a text string that defines one or more **operations** — instructions that tell the server what data to read, modify, or subscribe to. A document may also contain reusable **fragment** definitions (covered in [Appendix A1](A1_graphql_schema.md)). When a document contains multiple operations, the client must specify which one to execute.

## Operation Types

GraphQL defines three operation types:

| Operation | Purpose | Approximate REST Equivalent |
|-----------|---------|----------------------------|
| **Query** | Read data from the server | `GET` |
| **Mutation** | Modify data or perform actions | `POST`, `PUT`, `PATCH`, `DELETE` |
| **Subscription** | Receive event-driven updates | No direct equivalent |

These are conceptual equivalents — GraphQL operation types are independent of HTTP methods. Over HTTP, queries can use GET or POST, while mutations must use POST.

### Query

A query reads data from the server. It is the default operation type, meaning GraphQL supports a shorthand syntax where the `query` keyword and operation name can be omitted. The shorthand is allowed when the document contains a single query operation without variable definitions or operation-level directives:

```graphql
# Explicit query
query {
    users { name }
}

# Query shorthand (equivalent to the above)
{
    users { name }
}
```

### Mutation

A mutation modifies data or produces side effects on the server — such as creating, updating, or deleting a resource. The schema defines what each mutation returns, which may include the modified data, allowing the client to see the result without a separate query.

An important property is that top-level mutation fields execute **serially** (one after another), unlike query fields which may execute in parallel. This guarantees that if a client sends multiple mutations in a single operation, they are applied in order.

### Subscription

A subscription is a long-lived operation that allows the client to receive updates whenever a server-defined event occurs — for example, when a new message is posted or an order status changes. Instead of the client repeatedly polling the server for changes, the server pushes updates to the client over a persistent connection, commonly using WebSockets or Server-Sent Events (SSE).

Unlike queries and mutations, a subscription operation must contain exactly one root field, although that root field can include multiple nested fields.

## Request Structure

A GraphQL request is a text string with a specific structure. Regardless of whether the operation is a query, a mutation, or a subscription, it follows the same general format:

```graphql
operationType OperationName($variable: Type) {
    fieldName(argument: $variable) {
        subField1
        subField2
    }
}
```

The following diagram illustrates these components using a concrete query example:

<img src="../pics/graphql.webp" alt="GraphQL request structure" width="500">

### Operation Type

The first keyword — `query`, `mutation`, or `subscription` — tells the server what kind of operation to perform. It can be omitted when using the query shorthand (described in the Query section above).

### Operation Name

An optional descriptive name for the operation, such as `GetUser` or `CreatePost`. The name does not affect execution, but it is useful for debugging, logging, and server-side analytics. It is required when the document contains multiple operations, so the server knows which one to execute.

### Variable Definitions

Variables allow clients to parameterize operations, making them reusable with different input values. They are declared in the operation definition with a `$` prefix and a type (e.g., `$id: ID!`), and their values are passed separately from the query string — typically in a `variables` JSON object in the HTTP request body.

This separation keeps the query structure static and reusable while only the input values change between requests.

### Selection Set

The curly braces (`{ ... }`) after the operation header form a **selection set** — a collection of selections that specify what data the client wants. A selection set can contain field selections and fragment references. Fragments allow reusing common sets of field selections across multiple operations and are covered in [Appendix A1](A1_graphql_schema.md).

### Fields

A field is a named unit of data exposed by the GraphQL schema — for example, `name`, `email`, or `posts`. Each field in a query corresponds to a field defined in the schema.

Fields that return simple values such as scalars (`String`, `Int`, `Boolean`) or enums are called **leaf fields** — they cannot have nested selections. Fields that return complex types such as objects, interfaces, or unions are called **composite fields** — they require a nested selection set specifying which sub-fields to retrieve. Fields can also return lists of these types.

### Arguments

Arguments are inputs passed to fields to filter, identify, or configure the data returned. They are written in parentheses after the field name. For example, `user(id: 123)` passes the argument `id` with value `123` to the `user` field.

Not every field accepts arguments. For fields that do, the schema defines the available arguments, their types, and whether they are required or optional. An argument is required when its type is non-null (`!`) and it has no default value.


## Examples

### Query

A query reads data from the server. The client specifies which fields to return:

```graphql
query GetUser($id: ID!) {
    user(id: $id) {
        name
        email
    }
}
```

Variables:

```json
{ "id": "123" }
```

This requests the `name` and `email` fields of a specific user. The `$id` variable makes the query reusable — the same query can fetch any user by passing a different ID.

### Mutation

A mutation modifies data on the server and returns a result defined by the schema:

```graphql
mutation CreateUser($name: String!, $email: String!) {
    createUser(name: $name, email: $email) {
        id
        name
        email
    }
}
```

Variables:

```json
{ "name": "Alice", "email": "alice@example.com" }
```

This creates a new user and returns the assigned `id`, `name`, and `email` of the newly created record.

### Subscription

A subscription listens for server-defined events and receives data each time the event occurs:

```graphql
subscription OnNewPost {
    newPost {
        id
        title
        content
    }
}
```

This subscribes to `newPost` events. Each time a new post is created, the server pushes the post's `id`, `title`, and `content` to the client over the persistent connection. Note that only one root field (`newPost`) is permitted per subscription operation.


## HTTP Request Envelope

When sending a GraphQL request over HTTP, the client sends a JSON object containing the document, an optional operation name, and optional variables:

```http
POST /graphql HTTP/1.1
Content-Type: application/json

{
    "query": "query GetUser($id: ID!) { user(id: $id) { name email } }",
    "operationName": "GetUser",
    "variables": { "id": "123" }
}
```

| Property | Required | Description |
|----------|----------|-------------|
| `query` | Yes | The GraphQL document containing operations and optionally fragments. |
| `operationName` | Conditional | Identifies which operation to execute when the document contains multiple operations. |
| `variables` | No | Supplies input values for the declared variables. |
| `extensions` | No | Additional implementation-specific information. |

The JSON property is named `query` even when the document contains a mutation or subscription:

```json
{
    "query": "mutation { deleteUser(id: \"123\") }"
}
```

---

[← Previous: GraphQL (Graph Query Language)](11_graphql.md) | [Next: GraphQL Libraries →](13_graphql_libraries.md)
