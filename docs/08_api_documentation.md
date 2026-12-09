# API Documentation

API documentation describes how to use an API — its available endpoints, request and response formats, authentication requirements, and error handling. Clear documentation reduces integration time and helps developers understand the API without reading its source code.

Documentation can be written manually or generated automatically from an API specification.

## OpenAPI Specification

The **OpenAPI Specification (OAS)**, formerly known as the **Swagger Specification**, is a standard format for describing HTTP APIs. It is most commonly used with REST APIs. It defines the API's endpoints, parameters, request bodies, responses, authentication methods, and data models in a machine-readable document (JSON or YAML).

Because OpenAPI is a widely adopted standard, a single specification file can be used to:

- Generate human-readable API documentation (Swagger UI, ReDoc)
- Generate client libraries in multiple languages
- Validate requests and responses using compatible tools
- Import API definitions into tools like Postman

> **Note:** OpenAPI is a *description format*, not a tool. Tools like Swagger UI render the description as documentation, and tools like OpenAPI Generator use it to produce client code.

## Documentation Tools

Several tools can generate browsable API documentation from an OpenAPI specification. Some also provide interactive interfaces for sending requests and inspecting responses:

| Tool           | Description                                                                 |
|----------------|-----------------------------------------------------------------------------|
| **Swagger UI** | Interactive API documentation that lets developers send test requests directly in the browser |
| **ReDoc**      | Responsive API reference documentation with a three-panel layout            |
| **Postman**    | API development platform that supports importing specifications, generating documentation, and testing |
| **RapiDoc**    | Customizable web component for rendering interactive OpenAPI documentation  |
| **Redocly**    | API documentation and governance platform with linting and versioning       |

## Built-in Documentation in FastAPI

FastAPI reads the application's route definitions, type hints, and Pydantic models and generates an OpenAPI document automatically. This document is served as JSON at `/openapi.json` — no additional packages or configuration required.

Two built-in tools consume that document and present it as human-friendly pages:

- **Swagger UI** at `/docs` — interactive explorer that lets you test endpoints directly in the browser
- **ReDoc** at `/redoc` — clean, browsable API reference

<img src="../pics/api-doc.png" alt="FastAPI documentation flow" width="500">

### Example

Save the following as `service.py`. It defines two GET endpoints with type hints, Pydantic models, docstrings, and tags:

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI(
    title="My API",
    description="A sample REST API with auto-generated documentation",
    version="1.0.0",
)

class Item(BaseModel):
    id: int
    name: str

class ErrorResponse(BaseModel):
    detail: str

items = [
    {"id": 1, "name": "Laptop"},
    {"id": 2, "name": "Smartphone"},
]

@app.get("/items", response_model=list[Item], tags=["Items"])
def get_items():
    """Retrieve all items."""
    return items

@app.get(
    "/items/{item_id}",
    response_model=Item,
    tags=["Items"],
    responses={
        404: {"model": ErrorResponse, "description": "Item not found"},
    },
)
def get_item(item_id: int):
    """Retrieve a specific item by ID."""
    for item in items:
        if item["id"] == item_id:
            return item
    raise HTTPException(status_code=404, detail="Item not found")
```

**Why the `responses` parameter?** FastAPI does not inspect the function body to discover which exceptions it raises. It only documents what you explicitly declare. Without `responses={404: ...}`, the 404 response would work at runtime but would not appear in the generated documentation. The `responses` parameter tells FastAPI to include it in the OpenAPI specification.

Run the server:

```bash
uvicorn service:app --reload
```

Then open in a browser:

| URL | What it shows |
|-----|---------------|
| `http://127.0.0.1:8000/docs` | Swagger UI — interactive API explorer |
| `http://127.0.0.1:8000/redoc` | ReDoc — browsable API reference |
| `http://127.0.0.1:8000/openapi.json` | Raw OpenAPI specification (JSON) |

> **Note:** Swagger UI and ReDoc load their frontend assets from external CDNs. If the ReDoc page appears blank, it is likely because the default CDN version (`redoc@next`) uses ES module syntax that some browsers reject when loaded as a classic script. Swagger UI (`/docs`) is unaffected. For offline or restricted environments, FastAPI supports [self-hosting these assets](https://fastapi.tiangolo.com/how-to/custom-docs-ui-assets/).

Swagger UI lets you expand each endpoint, view its parameters and response schema, and send test requests directly from the browser:

<img src="../pics/doc-api.png" alt="Swagger UI showing the example API" width="500">

### What FastAPI Uses to Generate Documentation

FastAPI builds the OpenAPI specification from information already present in the code:

| Source                                      | What it documents                                    |
|---------------------------------------------|------------------------------------------------------|
| Route decorators (`@app.get`, `@app.post`)  | HTTP methods and URL paths                           |
| Function docstrings                         | Endpoint descriptions                                |
| Type hints and Pydantic models              | Request/response schemas, parameter types, validation constraints |
| `response_model` parameter                  | Response structure                                   |
| `responses` parameter                       | Additional responses, status codes, and schemas      |
| `status_code` parameter                     | Default response status code                         |
| Default values                              | Whether parameters are required or optional          |
| `tags` parameter                            | Groups related endpoints in the documentation        |
| `FastAPI()` constructor                     | API title, description, version                      |

Well-typed code provides the foundation for automatically generated documentation, reducing the need to maintain a separate specification file. Developers should supplement the generated documentation with explicit `responses`, descriptions, and examples where needed.

### Organizing Endpoints with Tags

Tags group related endpoints into sections in the documentation:

```python
@app.get("/users", tags=["Users"])
def get_users():
    """List all users."""
    return []

@app.post("/users", tags=["Users"])
def create_user():
    """Create a new user."""
    return {}

@app.get("/items", tags=["Items"])
def get_items():
    """List all items."""
    return []
```

In Swagger UI, endpoints are grouped under their tag name — `Users` and `Items` — making it easier to navigate larger APIs.

### Exporting the Specification

The OpenAPI specification served at `/openapi.json` can be:

- Imported into Postman or Insomnia for testing
- Used to generate client libraries with tools like [OpenAPI Generator](https://openapi-generator.tech/)
- Shared with API consumers as a machine-readable contract
- Converted to YAML for version control

---

[← Previous: REST API Server](07_rest_server.md) | [Next: Deployment with Nginx →](09_nginx_fastapi.md)
