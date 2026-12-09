# OData (Open Data Protocol)

OData is an open, standardized protocol for building and consuming RESTful APIs. It adds a uniform set of conventions on top of REST and HTTP — conventions for querying, filtering, sorting, paging, and discovering data. This reduces the need for each API team to design these features from scratch and allows generic client tools to interact with OData-compliant services using standardized mechanisms. Individual services may support different subsets of the protocol's features.

## Background

REST defines architectural constraints but does not prescribe how to handle filtering, sorting, pagination, or metadata discovery. Every REST API team decides these details independently, resulting in different query parameters, response shapes, and conventions across services. For example, three different REST APIs might implement filtering in three different ways:

```http
GET /products?min_price=50                     ← API A
GET /products?filter[price][gte]=50            ← API B
GET /products?where=price > 50                 ← API C
```

A developer working with all three APIs must learn each one's conventions separately. OData solves this by standardizing these aspects into a single protocol — every OData service uses the same syntax:

```http
GET /Products?$filter=Price gt 50              ← any OData service
```

## History

Microsoft initiated OData in 2007. Early versions were released under the Microsoft Open Specification Promise. In 2012, Microsoft contributed OData to OASIS (Organization for the Advancement of Structured Information Standards), where it was developed through an open process. OData 4.0 was later ratified as an ISO standard.

| Version | Year | Status |
|---------|------|--------|
| OData 1.0 | 2009 | Microsoft Open Specification Promise |
| OData 2.0 | 2010 | Microsoft Open Specification Promise |
| OData 3.0 | 2011 | Microsoft Open Specification Promise |
| OData 4.0 | 2014 | OASIS Standard, ISO/IEC 20802 (2016) |
| OData 4.01 | 2020 | OASIS Standard (backward-compatible with 4.0) |
| OData 4.02 | 2026 | OASIS Committee Specification |

## How OData Builds on REST

An OData service is a REST API that follows these additional conventions. It uses standard HTTP methods for CRUD operations:

| HTTP method | Operation | Example |
|-------------|-----------|---------|
| `GET` | Read entities or collections | `GET /Products` |
| `POST` | Create a new entity | `POST /Products` |
| `PUT` | Replace an entity's structural properties (if supported) | `PUT /Products(1)` |
| `PATCH` | Update specific properties | `PATCH /Products(1)` |
| `DELETE` | Remove an entity | `DELETE /Products(1)` |

Individual entities are addressed by appending their key in parentheses to the collection URL — for example, `/Products(1)` refers to the product with ID 1. OData 4.01 also permits an optional key-as-segment convention where the key follows a path separator — `/Products/1`. The parenthesized form is the canonical convention.

## Entity Data Model and Metadata

At the core of every OData service is an **Entity Data Model (EDM)** — a formal description of the data the service exposes. The EDM defines entity types, their properties and keys, relationships between entities, and the operations the service supports.

OData defines two standard discovery resources:

| Document          | Endpoint           | Purpose |
|-------------------|--------------------|---------|
| Service document  | `/odata/`          | Discover available entity sets and operations |
| Metadata document | `/odata/$metadata` | Discover data types, properties, relationships, and operations |

The metadata document is written in CSDL (Common Schema Definition Language) and describes the service's data model in a format that tools can consume automatically. Here is a simplified example showing an entity type with its key, properties, and a relationship to another entity:

```xml
<EntityType Name="Product">
  <Key>
    <PropertyRef Name="ID" />
  </Key>
  <Property Name="ID" Type="Edm.Int32" Nullable="false" />
  <Property Name="Name" Type="Edm.String" />
  <Property Name="Price" Type="Edm.Decimal" />
  <Property Name="Category" Type="Edm.String" />
  <NavigationProperty Name="Supplier" Type="OData.Supplier" />
</EntityType>
```

This metadata allows client tools to discover the structure of a service automatically — what entity types exist, what properties they have, and how they relate to each other — without requiring separate documentation to understand the basic data model. Developers may still need documentation for business rules, authentication, authorization, and service-specific behavior.

<img src="../pics/EDM.png" alt="segment" width="550">

## Query Options

OData defines a standard set of **system query options** — URL parameters prefixed with `$` — that clients use to filter, sort, page, and shape the data returned by the service. These follow the same syntax and semantics across OData services, though not every service implements every query option.

### $filter — Filter Results

The `$filter` option returns only entities that match a logical expression:

```http
GET /Products?$filter=Price gt 50
GET /Products?$filter=Category eq 'Electronics' and Price lt 100
GET /Products?$filter=startswith(Name, 'Surface')
```

The filter language supports comparison operators (`eq`, `ne`, `gt`, `ge`, `lt`, `le`), logical operators (`and`, `or`, `not`), arithmetic operators, and built-in functions like `startswith`, `endswith`, `contains`, `year`, `month`, and `round`.

### $select — Choose Properties

The `$select` option requests only specific properties:

```http
GET /Products?$select=Name,Price
```

This requests the `Name` and `Price` properties for each product rather than the full entity, reducing the response payload size. The service may include additional properties or metadata beyond what was requested.

### $expand — Include Related Entities

The `$expand` option inlines related entities in a single response, avoiding additional round-trips:

```http
GET /Products(1)?$expand=Supplier
```

This returns the product along with its related supplier entity, nested in the response. Without `$expand`, the supplier would typically not be included inline, and retrieving it would require a separate request such as `GET /Products(1)/Supplier`.

### $orderby — Sort Results

The `$orderby` option sorts the returned collection:

```http
GET /Products?$orderby=Price desc
GET /Products?$orderby=Category asc,Price desc
```

### $top and $skip — Pagination

The `$top` and `$skip` options implement offset-based pagination:

```http
GET /Products?$top=10&$skip=20
```

This skips the first 20 entities and returns up to 10 — equivalent to page 3 of a 10-item-per-page list. OData also supports server-driven pagination using `@odata.nextLink`, where the server determines page sizes and provides a URL for the next page of results.

> For a broader look at pagination strategies — including offset-based, cursor-based, and keyset pagination — see [doc 23](23_pagination.md).

### $count — Get the Total Count

The `$count` option includes the total number of matching entities in the response:

```http
GET /Products?$filter=Category eq 'Electronics'&$count=true
```

The response includes an `@odata.count` field with the total number of matching entities before `$top` and `$skip` are applied, which is useful for building pagination controls.

### Combining Query Options

Multiple query options can be combined in a single request, provided they are supported by the service and applicable to the requested resource. For example, to get the names and prices of the five cheapest electronics:

```http
GET /Products?$filter=Category eq 'Electronics'&$select=Name,Price&$orderby=Price asc&$top=5
```

## Data Formats

OData services exchange data primarily using **JSON**. Earlier versions (1.0 through 3.0) commonly used an XML-based Atom format, and OData 4.0 also specified Atom as an alternative. In practice, JSON is now the predominant format for data exchange.

The metadata document (`$metadata`) is described using CSDL. OData 4.01 standardizes both XML and JSON representations of CSDL, with XML being the traditional representation.

## Example: Request and Response

A request to list products with a price above 50, returning only the name and price, sorted by price:

**Request:**

```http
GET /odata/Products?$filter=Price gt 50&$select=Name,Price&$orderby=Price asc
Accept: application/json
```

**Response:**

```json
{
  "@odata.context": "/odata/$metadata#Products(Name,Price)",
  "value": [
    { "Name": "Keyboard", "Price": 75.00 },
    { "Name": "Monitor", "Price": 299.99 },
    { "Name": "Laptop", "Price": 1299.00 }
  ]
}
```

The `@odata.context` field links back to the metadata document, telling the client the structure of the returned data. The `value` array contains the matching entities with only the requested properties.

<img src="../pics/ODATA-Example.png" alt="segment" width="600">

## Where OData Is Used

OData is widely adopted in the Microsoft ecosystem and enterprise environments:

- **Microsoft ecosystem** — Microsoft Graph uses OData conventions, SharePoint Online and Dynamics 365 expose OData-based APIs, and Azure DevOps provides an OData endpoint through its Analytics service.
- **SAP** — SAP Gateway and SAP Business Technology Platform (SAP BTP) use OData extensively to expose business data and services.
- **Enterprise integration** — OData is common in business intelligence tools, ERP systems, and data integration platforms where standardized data access simplifies connecting heterogeneous systems.

The standardized query options and machine-readable metadata make OData particularly well suited for scenarios where many different clients or tools need to consume the same data service.

## OData vs. Conventional REST APIs

| Aspect | Conventional REST APIs | OData |
|--------|------------------------|-------|
| Filtering, sorting, paging | API-specific conventions | Standardized query options (`$filter`, `$orderby`, `$top`, `$skip`) |
| Metadata discovery | API-specific mechanisms, such as OpenAPI | Standard `$metadata` endpoint (CSDL) |
| Resource addressing | API-specific URL conventions | Standardized URL conventions |
| Response format | API-specific structure | Standardized payload structure and metadata annotations |
| Client tooling | Generic HTTP clients and API-specific SDKs | Generic OData-aware client libraries |
| Data model | API-specific schemas | Entity Data Model (EDM) |
| Flexibility | Greater design freedom | Prescribed protocol conventions |
| Interoperability | Depends on API design | Improved through standardized semantics |

OData standardizes how clients express queries but does not prescribe how the server executes them internally. An OData service may translate query options into SQL queries, ORM expressions, or other data access operations. The underlying data may come from a relational database, a NoSQL store, another service, or in-memory data structures. The server remains responsible for enforcing authentication, authorization, query complexity limits, and business rules.

OData trades some design flexibility for interoperability and consistency. If your service needs to be consumed by many different clients — especially enterprise tools that understand OData natively — OData provides significant value. If you need full control over your API design or have simpler requirements, a conventional REST API may be more appropriate.

---

[← Previous: Deployment with Nginx](09_nginx_fastapi.md) | [Next: GraphQL (Graph Query Language) →](11_graphql.md)
