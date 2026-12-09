# Input Validation

Input validation is the process of checking whether incoming data meets the rules an application expects — correct type, correct structure, and within allowed ranges. If the data fails any check, the application rejects it immediately and returns an error.

In a web service, the API boundary is the **trust boundary** — the point where controlled, internal code meets uncontrolled, external input. Every value in every request is untrusted, regardless of whether it comes from your own frontend, a mobile app, or a third-party client. Validation at this boundary ensures that only well-formed data enters the system. Without it, invalid input can cause type errors, logic bugs, database corruption, or security vulnerabilities.

> Input validation is one layer of defense. It does not replace authentication, authorization, parameterized queries, or output encoding.

> For browser-facing input concerns — XSS prevention, output encoding, HTML sanitization, and CSRF protection — see [Web Applications: Security](https://github.com/ManiAm/web-applications#security).

## What to Validate

An API request can carry untrusted input through several surfaces. All of them should be validated:

| Input Surface        | Example                        | What to Check                            |
| -------------------- | ------------------------------ | ---------------------------------------- |
| **Path parameters**  | `/users/{user_id}`             | Type, range, format                      |
| **Query parameters** | `?page=1&limit=50`             | Type, range, allowed values              |
| **Request body**     | JSON payload, form data        | Type, required fields, length, structure |
| **Headers**          | `Content-Type`, `X-Request-ID` | Presence, format, allowed values         |
| **Cookies**          | Session ID, preferences        | Presence, format, allowed values         |

FastAPI provides dedicated functions for each source: `Path()`, `Query()`, `Body()`, `Header()`, and `Cookie()`.

## Types of Constraints

Validation rules fall into a small number of categories:

| Constraint         | Example                                                          |
| ------------------ | ---------------------------------------------------------------- |
| **Type**           | `quantity` must be an integer, not a string                      |
| **Required**       | `name` must be present                                           |
| **Range**          | `age` must be between 0 and 150                                  |
| **Length**         | `username` must be 3–30 characters                               |
| **Pattern**        | `username` must contain only letters, numbers, and underscores   |
| **Format**         | `email` must be a valid email address                            |
| **Enum**           | `status` must be one of `active`, `inactive`, `pending`          |
| **Nesting depth**  | Reject objects nested more than 4 levels deep                    |
| **Array length**   | `tags` must contain at most 20 items                             |
| **Cross-field**    | `end_date` must be after `start_date`                            |

## Syntactic vs. Semantic Validation

Validation operates at two levels:

| Level         | What It Checks                              | Example                                         |
| ------------- | ------------------------------------------- | ----------------------------------------------- |
| **Syntactic** | Type, format, and structure of the value    | `quantity` must be a positive integer           |
| **Semantic**  | Whether the value makes sense in context    | `quantity` must not exceed available inventory  |

**Syntactic validation** answers the question *"Is this value well-formed?"* It can be evaluated from the request alone, without consulting any external state. Pydantic handles syntactic validation through type hints and field constraints.

**Semantic validation** answers the question *"Is this value meaningful and allowed?"* It often depends on database state or external services — for example, checking whether a referenced user ID actually exists. This kind of validation belongs in the application or service layer, not in the request model.

## Validation in FastAPI

FastAPI validates incoming requests automatically using Python type hints and Pydantic models. If a request fails validation, FastAPI returns a `422 Unprocessable Content` response before the endpoint function runs — no manual checking is needed for structural constraints.

Business rules — such as whether a user exists in the database, whether inventory is available, or whether the caller has permission — must still be implemented explicitly in the endpoint or service layer.

### Type Coercion

By default, Pydantic performs **type coercion**: it converts compatible input values to their declared types. For example, the string `"10"` is accepted and converted to the integer `10`, but `"abc"` is rejected.

This behavior is especially useful for path and query parameters, whose values always arrive as strings from the HTTP request. When exact type matching is required, enable strict validation at the field or model level:

```python
from pydantic import Field

quantity: int = Field(strict=True, ge=0, le=10_000)
```

With `strict=True`, the string `"10"` is rejected — only an actual integer is accepted.

### Path and Query Parameters

Type hints on function parameters are enough to validate path and query values. FastAPI also provides `Path()` and `Query()` for adding constraints:

```python
from fastapi import FastAPI, Path, Query

app = FastAPI()

@app.get("/users/{user_id}/orders")
def get_user_orders(
    user_id: int = Path(gt=0),
    page: int = Query(default=1, ge=1),
    limit: int = Query(default=20, ge=1, le=100),
):
    ...
```

If a client sends `GET /users/abc/orders`, FastAPI returns a 422 error because `"abc"` is not a valid integer. If a client sends `?limit=500`, the request is rejected because 500 exceeds the maximum of 100.

### Request Body

For JSON request bodies, define a Pydantic model. Each field declaration serves as both documentation and a validation rule:

```python
from pydantic import BaseModel, Field

class CreateItem(BaseModel):
    name: str = Field(min_length=1, max_length=200)
    quantity: int = Field(ge=0, le=10_000)
    tags: list[str] = Field(default_factory=list, max_length=20)
```

Use the model as a parameter type in the endpoint:

```python
@app.post("/items", status_code=201)
def create_item(item: CreateItem):
    ...
```

If the JSON body is missing the `name` field, contains a negative `quantity`, or includes 25 tags, FastAPI rejects the request automatically.

> When `max_length` is applied to a list field, it limits the **number of items** in the list, not the length of each string. To constrain both, use `Annotated` to apply constraints at each level:
>
> ```python
> from typing import Annotated
> from pydantic import BaseModel, Field
>
> ShortString = Annotated[str, Field(max_length=50)]
>
> class CreateItem(BaseModel):
>     tags: list[ShortString] = Field(default_factory=list, max_length=20)
> ```
>
> This limits the list to 20 items and each item to 50 characters.

### Custom Validators

For rules that go beyond type and range — such as cross-field checks — Pydantic's `model_validator` runs custom logic after field-level validation passes:

```python
from pydantic import BaseModel, model_validator
from datetime import date

class DateRange(BaseModel):
    start: date
    end: date

    @model_validator(mode="after")
    def end_after_start(self):
        if self.end <= self.start:
            raise ValueError("end must be after start")
        return self
```

## Validation Error Responses

When validation fails, FastAPI returns a `422 Unprocessable Content` response with a JSON body that identifies exactly which fields failed and why:

```json
{
  "detail": [
    {
      "type": "greater_than_equal",
      "loc": ["query", "limit"],
      "msg": "Input should be greater than or equal to 1",
      "input": "-5",
      "ctx": {
        "ge": 1
      }
    }
  ]
}
```

Each entry in the `detail` array includes:

| Field   | Meaning                                                                                            |
| ------- | -------------------------------------------------------------------------------------------------- |
| `type`  | The validation rule that failed (e.g., `greater_than_equal`, `missing`)                            |
| `loc`   | Where the invalid value was found — `body`, `query`, `path`, or `header`, followed by field name   |
| `msg`   | A human-readable description of the error                                                          |
| `input` | The value the client sent                                                                          |
| `ctx`   | Additional context such as the constraint that was violated (present when applicable)               |

This structure lets API clients programmatically identify and display validation errors per field.

> Validation error responses can expose raw input values, including sensitive data such as passwords or tokens. Applications handling sensitive fields should customize their error handler to redact or omit such values.

## Payload Size Limits

Validating individual fields is not enough if a client can send an arbitrarily large request body. A 500 MB JSON payload can exhaust memory before field validation even begins.

Set a maximum request body size at the reverse proxy or application level. For example, in Nginx:

```nginx
client_max_body_size 1m;
```

This rejects any request body larger than 1 MB with a `413 Content Too Large` response before it reaches the application.

Within the application, Pydantic constraints like `max_length` on strings and lists provide a second layer of defense, ensuring no single field is unreasonably large even if the overall payload passes the size check.

## Mass Assignment

Mass assignment (also called **over-posting**) occurs when a client sends fields that the endpoint was not designed to accept, and the application blindly writes them to a database record. For example, a user registration endpoint might expect only `name` and `email`, but a client sends:

```json
{
  "name": "Alice",
  "email": "alice@example.com",
  "is_admin": true
}
```

If the server passes the entire payload to the database without filtering, the user is created with admin privileges.

Pydantic prevents this when request models declare only the fields that clients are permitted to provide. By default, undeclared fields are silently ignored. To explicitly reject unexpected fields, configure the model to raise an error:

```python
from pydantic import BaseModel, ConfigDict

class CreateUser(BaseModel):
    model_config = ConfigDict(extra="forbid")

    name: str
    email: str
```

With `extra="forbid"`, sending `"is_admin": true` causes a validation error instead of being silently dropped.

The key protection is designing request models that expose only the fields the client should control. Using separate models for different operations — a `CreateUser` model for registration and an `UpdateUser` model for profile edits — ensures each endpoint accepts only the fields it should.

---

[← Previous: Rate Limiting in FastAPI](25_rate_limiting_fastapi.md) | [Next: Retries, Backoff, and Jitter →](27_retry_backoff_jitter.md)
