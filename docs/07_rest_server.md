# REST API Server

This section builds a REST API server using FastAPI, covering routes, path and query parameters, error responses, and common HTTP methods.

Install FastAPI and Uvicorn:

```bash
pip install fastapi uvicorn
```

## Simple REST API

Create a file called `service.py`:

```python
from fastapi import FastAPI

app = FastAPI()

items = [
    {"id": 1, "name": "Laptop"},
    {"id": 2, "name": "Smartphone"},
]

@app.get("/items")
def get_items():
    return items
```

Run the server with Uvicorn:

```bash
uvicorn service:app --reload
```

The `--reload` flag restarts the server automatically when code changes are saved, which is useful during development.

Send a GET request using curl:

```bash
curl http://127.0.0.1:8000/items
```

```json
[{"id":1,"name":"Laptop"},{"id":2,"name":"Smartphone"}]
```

FastAPI automatically serializes Python lists and dictionaries to JSON. Unlike Flask, there is no need to call a `jsonify()` function.

Navigating to `http://127.0.0.1:8000/` returns `404 Not Found` because only the `/items` route is defined.

## HEAD Request

FastAPI automatically supports HEAD requests on GET routes. A HEAD response returns the same headers as the corresponding GET response but without a body:

```python
from fastapi import FastAPI

app = FastAPI()

items = [
    {"id": 1, "name": "Laptop"},
    {"id": 2, "name": "Smartphone"},
]

@app.get("/items")
def get_items():
    return items
```

```bash
curl -I http://127.0.0.1:8000/items
```

```http
HTTP/1.1 200 OK
content-type: application/json
content-length: 56
```

No body is returned. This is useful for checking whether a resource exists or reading metadata such as `Content-Length` without transferring the full response.

## Path Parameters

Path parameters are declared in the route string using curly braces. The corresponding function parameter receives the value. FastAPI uses Python type hints to automatically parse and validate the parameter:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/user/{username}")
def user_profile(username: str):
    return {"message": f"Hello, {username}!"}
```

```bash
curl http://127.0.0.1:8000/user/alice
```

```json
{"message":"Hello, alice!"}
```

FastAPI extracts `"alice"` from the URL and passes it to the `user_profile()` function as a string.

### Type Conversion and Validation

Specifying a type hint causes FastAPI to automatically convert and validate the parameter:

```python
@app.get("/user/{user_id}")
def user_by_id(user_id: int):
    return {"user_id": user_id}
```

```bash
curl http://127.0.0.1:8000/user/42
```

```json
{"user_id":42}
```

If the value cannot be converted to the declared type, FastAPI returns a `422 Unprocessable Entity` error with a structured validation message:

```bash
curl http://127.0.0.1:8000/user/abc
```

```json
{
    "detail": [
        {
            "type": "int_parsing",
            "loc": ["path", "user_id"],
            "msg": "Input should be a valid integer, unable to parse string as an integer",
            "input": "abc"
        }
    ]
}
```

This automatic validation is one of FastAPI's key advantages over frameworks that treat all path parameters as strings by default.

## Query Parameters

Function parameters that are not part of the path are automatically treated as query parameters:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/users")
def get_users(name: str = "Guest", format: str = "json"):
    if format == "json":
        return {"message": f"Hello, {name}!"}
    return f"Hello, {name}"
```

```bash
curl "http://127.0.0.1:8000/users?name=John&format=json"
```

```json
{"message":"Hello, John!"}
```

The default values (`"Guest"` and `"json"`) make both parameters optional. A parameter declared without a default value is required — omitting it returns a `422` validation error.

## Multiple Routes for the Same Handler

In some frameworks, multiple URL paths can be mapped to the same handler using stacked decorators. FastAPI does not support this pattern. Instead, use `add_api_route()`:

```python
from fastapi import FastAPI

app = FastAPI()

def home():
    return {"message": "Home Page"}

app.add_api_route("/", home, methods=["GET"])
app.add_api_route("/home", home, methods=["GET"])
```

Both `/` and `/home` call the same `home()` function. In practice, defining separate route functions is preferred because FastAPI generates separate API documentation entries for each endpoint.

## JSON Error Responses

FastAPI provides `HTTPException` for returning structured error responses:

```python
from fastapi import FastAPI, HTTPException

app = FastAPI()

items = {"1": "Laptop", "2": "Smartphone"}

@app.get("/items/{item_id}")
def get_item(item_id: str):
    if item_id not in items:
        raise HTTPException(status_code=404, detail="Item not found")
    return {"item_id": item_id, "name": items[item_id]}
```

```bash
curl http://127.0.0.1:8000/items/99
```

```json
{"detail":"Item not found"}
```

`HTTPException` returns a JSON response with the specified HTTP status code. FastAPI also returns JSON error responses automatically for validation failures (`422`) and unsupported routes (`404`).

## POST Request

FastAPI uses Pydantic models to define and validate request bodies:

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class User(BaseModel):
    name: str
    age: int

@app.post("/users")
def create_user(user: User):
    return {"received": user.model_dump()}
```

Send a POST request with JSON:

```bash
curl -X POST http://127.0.0.1:8000/users \
    -H "Content-Type: application/json" \
    -d '{"name": "John", "age": 30}'
```

```json
{"received":{"name":"John","age":30}}
```

FastAPI automatically reads the request body as JSON, validates the data against the `User` model, and returns a `422` validation error if the data does not match.

### Sending Invalid Data

```bash
curl -X POST http://127.0.0.1:8000/users \
    -H "Content-Type: application/json" \
    -d '{"name": "John"}'
```

Because `age` is required (no default value), FastAPI responds with:

```json
{
    "detail": [
        {
            "type": "missing",
            "loc": ["body", "age"],
            "msg": "Field required"
        }
    ]
}
```

### Without Content-Type Header

```bash
curl -X POST http://127.0.0.1:8000/users \
    -d '{"name": "John", "age": 30}'
```

When `-d` is used without a `Content-Type` header, curl defaults to `application/x-www-form-urlencoded`. FastAPI expects JSON for Pydantic model parameters, so it returns a `422` validation error. You can verify the headers curl sends using the `-v` flag.

## Handling Form Data

For form-encoded data, use `Form()`. This requires the `python-multipart` package:

```bash
pip install python-multipart
```

```python
from fastapi import FastAPI, Form

app = FastAPI()

@app.post("/login")
def login(username: str = Form(), password: str = Form()):
    return {"username": username}
```

```bash
curl -X POST http://127.0.0.1:8000/login \
    -d "username=johndoe&password=secret"
```

```json
{"username":"johndoe"}
```

curl sends `application/x-www-form-urlencoded` by default when using `-d` without a `Content-Type` header, which matches what `Form()` expects.

### File Uploads

For file uploads, use `UploadFile`. FastAPI handles `multipart/form-data` automatically when `UploadFile` or `File()` parameters are declared:

```python
from fastapi import FastAPI, File, UploadFile, Form

app = FastAPI()

@app.post("/upload")
async def upload(username: str = Form(), avatar: UploadFile = File()):
    contents = await avatar.read()
    return {
        "username": username,
        "filename": avatar.filename,
        "size": len(contents)
    }
```

```bash
curl -X POST http://127.0.0.1:8000/upload \
    -F "username=johndoe" \
    -F "avatar=@avatar.jpg"
```

```json
{"username":"johndoe","filename":"avatar.jpg","size":14832}
```

---

[← Previous: REST API Client](06_rest_client.md) | [Next: API Documentation →](08_api_documentation.md)
