# GraphQL Schema

[Doc 11](11_graphql.md) introduced the schema as a contract between client and server — a formal definition of what the API offers. This appendix explains how schemas are defined using the **Schema Definition Language (SDL)** and covers the type system, directives, introspection, and related optimization techniques.

## Schema Definition Language (SDL)

A GraphQL schema can be defined using the **Schema Definition Language (SDL)**, a human-readable syntax for describing the structure of a GraphQL API. Alternatively, schemas can be constructed programmatically using GraphQL libraries. SDL describes:

- The **types** of data the API exposes (e.g., `User`, `Post`)
- The **fields** each type contains and their return types
- The **operations** clients can perform (queries, mutations, subscriptions)
- The **relationships** between types

The server uses the schema to validate incoming requests. If a client requests a field or type that does not exist in the schema, the server rejects the request before execution.

## Scalar Types

Scalar types are **leaf types** in a GraphQL schema — they resolve to concrete data and cannot have sub-fields selected. GraphQL defines five built-in scalar types:

| Scalar | Description |
|--------|-------------|
| `Int` | A signed 32-bit integer |
| `Float` | A signed double-precision floating-point number |
| `String` | A sequence of Unicode characters |
| `Boolean` | `true` or `false` |
| `ID` | An identifier serialized as a string |

The `ID` type is intended for unique identifiers, but GraphQL does not enforce uniqueness. An `ID` input accepts either a string or an integer:

```graphql
getUser(id: "123")
getUser(id: 123)
```

Scalar and enum types are collectively known as **leaf types** because they return individual values and cannot have sub-fields selected. Servers can also define custom scalar types (e.g., `DateTime`, `URL`) for domain-specific values.

## Object Types

An object type defines a named collection of fields. Each field has a name and a return type:

```graphql
type User {
    id: ID!
    name: String!
    email: String!
}
```

This defines a `User` type with three fields: `id`, `name`, and `email`. Each field returns a scalar value.

## Root Types

Every GraphQL schema must define a **query root operation type**. Mutation and subscription root operation types are optional. By convention, these types are named `Query`, `Mutation`, and `Subscription`, although custom names can be specified using a schema definition:

```graphql
schema {
    query: RootQuery
}

type RootQuery {
    hello: String!
}
```

| Root Type | Purpose |
|-----------|---------|
| `Query` | Entry point for read operations (required) |
| `Mutation` | Entry point for write operations (optional) |
| `Subscription` | Entry point for real-time operations (optional) |

A schema that only supports reading data may define only a query root type.

### Query Type

The query root type defines the read operations available to clients:

```graphql
type Query {
    hello: String!
}
```

This defines a single query field called `hello` that returns a non-nullable string.

Query:

```graphql
query {
    hello
}
```

Response:

```json
{
    "data": {
        "hello": "Hello, world!"
    }
}
```

A query field can also return an object type:

```graphql
type User {
    id: ID!
    name: String!
    email: String!
}

type Query {
    getUser(id: ID!): User
}
```

The `getUser` field takes a required `id` argument and returns a `User` object or `null` (since the return type `User` is nullable).

Query:

```graphql
query {
    getUser(id: "1") {
        id
        name
        email
    }
}
```

Response:

```json
{
    "data": {
        "getUser": {
            "id": "1",
            "name": "Alice",
            "email": "alice@example.com"
        }
    }
}
```

### Mutation Type

The mutation root type defines operations that modify data:

```graphql
type Mutation {
    createUser(name: String!, email: String!): User
}
```

The `createUser` mutation takes `name` and `email` as required arguments and returns the created `User` object or `null` (since the return type is nullable).

Mutation:

```graphql
mutation {
    createUser(name: "Alice", email: "alice@example.com") {
        id
        name
        email
    }
}
```

Response:

```json
{
    "data": {
        "createUser": {
            "id": "1",
            "name": "Alice",
            "email": "alice@example.com"
        }
    }
}
```

## Non-Null and List Types

GraphQL uses two **type modifiers** to control nullability and multiplicity.

### Non-Null (`!`)

The exclamation mark (`!`) after a type means the field is **non-nullable** — it must return a non-null value during successful execution. If the field resolves to `null`, GraphQL raises an execution error and propagates the `null` to the nearest nullable parent. This behavior is known as **null bubbling**.

- `String` — may return a string or `null`
- `String!` — must return a string; if the resolver produces `null`, an error is raised

For example, consider this schema:

```graphql
type User {
    id: ID!
    name: String!
}

type Query {
    getUser(id: ID!): User
}
```

If the resolver for `name` returns `null`, the non-null constraint is violated. Because `name` cannot be `null`, the error propagates up to the nearest nullable parent (`getUser`, which is nullable), setting the entire `getUser` result to `null`:

```json
{
    "data": {
        "getUser": null
    },
    "errors": [
        {
            "message": "Cannot return null for non-nullable field User.name.",
            "path": ["getUser", "name"]
        }
    ]
}
```

### Lists (`[ ]`)

Square brackets indicate the field returns a **list** of values. Combined with `!`, there are four possible combinations:

| Type | List can be null | Elements can be null |
|------|-----------------|---------------------|
| `[User]` | Yes | Yes |
| `[User!]` | Yes | No |
| `[User]!` | No | Yes |
| `[User!]!` | No | No |

All four types allow an empty list (`[]`). The non-null modifier does not require a list to contain at least one element.

For example, to define a query that returns all users:

```graphql
type Query {
    getUsers: [User!]!
}
```

Query:

```graphql
query {
    getUsers {
        id
        name
        email
    }
}
```

Response:

```json
{
    "data": {
        "getUsers": [
            {
                "id": "1",
                "name": "Alice",
                "email": "alice@example.com"
            },
            {
                "id": "2",
                "name": "Bob",
                "email": "bob@example.com"
            }
        ]
    }
}
```

## Relationships Between Types

Types can reference each other to model relationships. For example, a user can have multiple posts, and each post has one author:

```graphql
type User {
    id: ID!
    name: String!
    email: String!
    posts: [Post!]!
}

type Post {
    id: ID!
    title: String!
    content: String!
    author: User!
}

type Query {
    getUser(id: ID!): User
    getPosts: [Post!]!
}
```

The `posts` field on `User` returns a list of `Post` objects, and the `author` field on `Post` returns a `User` object. This allows clients to traverse the data graph in a single query:

Query:

```graphql
query {
    getUser(id: "1") {
        name
        posts {
            title
            content
        }
    }
}
```

Response:

```json
{
    "data": {
        "getUser": {
            "name": "Alice",
            "posts": [
                {
                    "title": "GraphQL Basics",
                    "content": "Learning GraphQL step by step!"
                }
            ]
        }
    }
}
```

## Input Types

An **input object type** groups related arguments into a structured object. Input types are commonly used in mutations but can also be used as arguments in queries and subscriptions. They are defined with the `input` keyword instead of `type`:

```graphql
input PostInput {
    title: String!
    content: String!
    authorId: ID!
}

type Mutation {
    createPost(input: PostInput!): Post
}
```

The `createPost` mutation takes a single `PostInput` argument instead of multiple individual parameters.

Mutation:

```graphql
mutation {
    createPost(input: {
        title: "GraphQL Guide",
        content: "Deep dive into GraphQL",
        authorId: "1"
    }) {
        id
        title
        author {
            name
        }
    }
}
```

Response:

```json
{
    "data": {
        "createPost": {
            "id": "101",
            "title": "GraphQL Guide",
            "author": {
                "name": "Alice"
            }
        }
    }
}
```

> Input types can only contain scalar types, enum types, and other input types (including lists and non-null wrappers of these) — they cannot reference object types, interfaces, or unions.

## Enums

An **enum** (enumeration) defines a type with a fixed set of allowed values. Like scalars, enums are leaf types — they cannot have sub-fields selected. Enums are useful for fields that should only accept specific options:

```graphql
enum Role {
    ADMIN
    EDITOR
    VIEWER
}

type User {
    id: ID!
    name: String!
    role: Role!
}
```

The `role` field can only be `ADMIN`, `EDITOR`, or `VIEWER`.

In GraphQL queries, enum values are written as unquoted literals (not strings):

```graphql
query {
    getUsers(role: ADMIN) {
        name
    }
}
```

However, in JSON responses, enum values are serialized as strings:

```json
{
    "data": {
        "getUsers": [
            { "name": "Alice", "role": "ADMIN" }
        ]
    }
}
```

## Interfaces

An **interface** defines a set of fields that multiple object types must include. It is useful when different types share common fields but also have their own unique fields:

```graphql
interface Node {
    id: ID!
    createdAt: String!
}

type User implements Node {
    id: ID!
    createdAt: String!
    name: String!
    email: String!
}

type Post implements Node {
    id: ID!
    createdAt: String!
    title: String!
    content: String!
}

type Query {
    nodes: [Node!]!
}
```

Both `User` and `Post` implement the `Node` interface, so they are guaranteed to have `id` and `createdAt` fields. A query can request the shared fields through the interface type, and use **inline fragments** to access type-specific fields. The `__typename` meta-field identifies the concrete type of each returned object:

```graphql
query {
    nodes {
        __typename
        id
        createdAt
        ... on User { name }
        ... on Post { title }
    }
}
```

## Unions

A **union** defines a type that can be one of several object types. Unlike interfaces, the member types do not need to share any common fields:

```graphql
union SearchResult = User | Post | Comment

type Comment {
    id: ID!
    body: String!
}

type Query {
    search(term: String!): [SearchResult!]!
}
```

A `search` query can return a mix of `User`, `Post`, and `Comment` objects. Because union members may have no fields in common, the client must use inline fragments or named fragments to specify which fields to retrieve for each possible type. The `__typename` meta-field can be selected directly without a fragment:

```graphql
query {
    search(term: "GraphQL") {
        __typename
        ... on User { name email }
        ... on Post { title content }
        ... on Comment { body }
    }
}
```

## Fragments

A **fragment** is a reusable set of field selections that can be shared across multiple operations. Fragments reduce duplication when the same fields are needed in different parts of a query or across different queries.

A fragment is defined with the `fragment` keyword and specifies which type it applies to. It is included in a query using the `...` spread operator:

```graphql
fragment UserDetails on User {
    id
    name
    email
}

query GetUser {
    user(id: "123") {
        ...UserDetails
    }
}

query GetUsers {
    users {
        ...UserDetails
    }
}
```

Both queries include the same set of `User` fields without repeating them. If the required fields change, only the fragment definition needs to be updated.

Fragments must be included in the GraphQL document submitted to the server — they are not registered or stored globally. Because this document contains two named operations, the client must specify `operationName` in the HTTP request to indicate which operation to execute.

## Directives

Directives are annotations prefixed with `@` that modify the behavior of fields, fragments, or schema definitions. The GraphQL specification defines five built-in directives:

| Directive | Used In | Description |
|-----------|---------|-------------|
| `@include(if: Boolean!)` | Operations | Conditionally includes a selection |
| `@skip(if: Boolean!)` | Operations | Conditionally skips a selection |
| `@deprecated(reason: String)` | Schema | Marks a field or enum value as deprecated |
| `@specifiedBy(url: String!)` | Schema | Associates a custom scalar type with a specification URL |
| `@oneOf` | Schema | Requires exactly one non-null field in an input object |

### Execution Directives

`@include` and `@skip` are used in queries, mutations, and subscriptions to conditionally include or skip fields at runtime:

```graphql
query GetUser($showEmail: Boolean!) {
    user(id: "123") {
        name
        email @include(if: $showEmail)
    }
}
```

If `$showEmail` is `false`, the `email` field is not included in the response.

### Schema Directives

`@deprecated` signals that a field should no longer be used. Deprecated fields remain selectable while they exist in the schema, but clients are encouraged to migrate to alternatives:

```graphql
type Query {
    oldField: String @deprecated(reason: "Use 'newField' instead")
    newField: String
}
```

`@oneOf` restricts an input type so that exactly one field must be provided:

```graphql
input UserIdentifier @oneOf {
    id: ID
    email: String
    username: String
}

type Query {
    getUser(identifier: UserIdentifier!): User
}
```

Valid — exactly one field:

```graphql
getUser(identifier: { id: "123" })
```

Invalid — multiple fields:

```graphql
getUser(identifier: { id: "123", email: "alice@example.com" })
```

> Some GraphQL implementations support additional directives such as `@defer` and `@stream` for incremental delivery of results, but these are not yet part of the released core specification.

## Introspection

GraphQL includes a built-in **introspection** system that allows clients to query the schema itself. This enables tools and developers to discover available types, fields, and operations dynamically — without relying on external documentation.

Querying all types in the schema (abbreviated response — a full response includes additional built-in and introspection types):

```graphql
{
    __schema {
        types {
            name
        }
    }
}
```

Response (abbreviated):

```json
{
    "data": {
        "__schema": {
            "types": [
                { "name": "Query" },
                { "name": "User" },
                { "name": "Post" },
                { "name": "String" },
                { "name": "Int" },
                { "name": "Boolean" },
                { "name": "__Schema" }
            ]
        }
    }
}
```

Querying the fields of a specific type requires traversing type wrappers. Non-null and list types are represented as wrapper types with no `name` — the underlying named type is accessed through `ofType`:

```graphql
{
    __type(name: "User") {
        name
        fields {
            name
            type {
                kind
                name
                ofType {
                    kind
                    name
                }
            }
        }
    }
}
```

For a `User` type with non-null fields (`id: ID!`, `name: String!`, `email: String!`), the `id` field would appear as:

```json
{
    "name": "id",
    "type": {
        "kind": "NON_NULL",
        "name": null,
        "ofType": {
            "kind": "SCALAR",
            "name": "ID"
        }
    }
}
```

The outer type is a `NON_NULL` wrapper (which has no `name`), and `ofType` reveals the underlying `SCALAR` type `ID`.

Introspection powers tools such as GraphQL playgrounds (e.g., GraphiQL, Apollo Sandbox), auto-generated documentation, and IDE extensions that provide autocompletion and type checking.

> Some production APIs restrict introspection to authorized clients to reduce schema exposure. However, disabling introspection is not a substitute for authentication, authorization, query complexity limits, and rate limiting.

## Persisted Queries

By default, clients send the full GraphQL document string with every request. **Persisted queries** optimize this by allowing clients to reference stored documents by identifier instead of sending the full text.

There are two common approaches:

### Pre-Registered Persisted Queries

Documents are registered on the server at build or deployment time. The server assigns each document a unique identifier. At runtime, clients send only the identifier, and the server can reject any query not in the pre-registered set:

1. At build time, the query is registered with the server and assigned an ID (e.g., `abc123`).

2. At runtime, the client sends only the identifier:

    ```json
    {
        "extensions": {
            "persistedQuery": {
                "version": 1,
                "sha256Hash": "abc123"
            }
        }
    }
    ```

Pre-registered persisted queries reduce payload size and enhance security by preventing clients from sending arbitrary queries.

### Automatic Persisted Queries (APQ)

APQ, popularized by Apollo, registers queries at runtime. The client sends a hash of the query. If the server does not recognize the hash, the client retries with both the hash and the full query text, and the server stores the mapping for future requests:

| Feature | Pre-Registered | APQ |
|---------|---------------|-----|
| Registration | Build or deployment time | Runtime |
| Identifier | Preassigned ID or hash | Typically SHA-256 hash |
| Unknown query | Rejected | Client retries with full query |
| Prevents arbitrary queries | Yes (with safelist enforcement) | No |

Both approaches reduce network payload size. Tools such as Apollo Client and Relay support persisted queries natively. Persisted queries can facilitate HTTP response caching, particularly when combined with HTTP GET requests and appropriate caching policies.

## Batching

There are three distinct ways to combine multiple data requests in GraphQL:

### Multiple Fields in One Operation

Standard GraphQL allows a single operation to request multiple root fields:

```graphql
query {
    user(id: "123") {
        id
        name
    }
    post(id: "456") {
        id
        title
    }
}
```

This is part of the core specification and does not require any special configuration.

### HTTP Request Batching

**HTTP request batching** sends multiple independent operations in a single HTTP request as a JSON array. This is an implementation-specific extension — it is not part of the GraphQL over HTTP specification.

For example, if the queries must be separate operations (e.g., with different variables or operation names):

```json
[
    {
        "query": "query { user(id: \"123\") { id name } }"
    },
    {
        "query": "query { post(id: \"456\") { id title } }"
    }
]
```

The server processes all operations and returns a JSON array of responses. HTTP request batching requires explicit server support — for example, Apollo Server requires batching to be explicitly enabled.

### Server-Side Data Batching

Server-side data batching optimizes how resolvers fetch data from backend services, commonly to mitigate the N+1 problem. This is covered in [doc 11](11_graphql.md).

---

[← Previous: GraphQL Request](12_graphql_request.md) | [Next: GraphQL Libraries →](13_graphql_libraries.md)
