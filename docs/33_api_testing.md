# API Testing

API testing verifies that an API behaves correctly, meets performance requirements, and enforces its security policies. It works by sending requests directly to the application's programmatic interface and inspecting the responses — without relying on a graphical user interface. This typically makes API tests faster, less fragile, and easier to automate than tests that operate through a UI.

## API Testing vs. UI Testing

Before diving in, it helps to understand where API testing fits alongside UI testing. The two are complementary, not competing:

- **API testing** sends requests directly to the backend and inspects the responses. It validates business logic, data integrity, and security without depending on a frontend.

- **UI testing** interacts with the application through its graphical interface — clicking buttons, filling forms, and verifying what appears on screen. It ensures that the frontend correctly calls the API and displays the results.

A comprehensive test strategy typically includes both. API tests provide fast, stable coverage of the application logic, while UI tests confirm that the user experience works end to end.

<img src="../pics/api-ui-testing.png" alt="API testing vs. UI testing" width="500">

## Manual Testing with curl

The simplest way to start testing an API is to send it a request and look at the response. `curl` is the most widely used command-line tool for doing exactly that. The examples below demonstrate the four basic CRUD operations against a sample FastAPI application.

```bash
# Read — retrieve item 1
curl -i http://127.0.0.1:8000/items/1

# Create — add a new item
curl -i -X POST "http://127.0.0.1:8000/items/" \
  -H "Content-Type: application/json" \
  -d '{"item_id": 3, "name": "Tablet", "price": 700}'

# Update — replace item 1
curl -i -X PUT "http://127.0.0.1:8000/items/1" \
  -H "Content-Type: application/json" \
  -d '{"name": "Gaming Laptop", "price": 1500}'

# Delete — remove item 2
curl -i -X DELETE http://127.0.0.1:8000/items/2
```

Here is what each flag does:

- `-i` — includes the response headers and status line in the output, which is useful for verifying status codes.
- `-X` — specifies the HTTP method (`GET`, `POST`, `PUT`, `DELETE`, etc.).
- `-H` — sets a request header. Here, `Content-Type: application/json` tells the server the request body is JSON.
- `-d` — sends a request body containing the data to create or update.

> **Note:** By default, `curl` does not treat HTTP error responses (such as `404` or `500`) as command failures. If the transfer completes successfully, it can exit with status `0` even when the server returns an HTTP error. Use `--fail-with-body` to return a nonzero exit status for HTTP errors while preserving the response body:
>
> ```bash
> curl --fail-with-body http://127.0.0.1:8000/items/999
> ```

Manual `curl` requests are great for exploration and debugging, but the examples above require you to inspect each response manually. Although `curl` can be combined with shell scripts and other tools to automate validation, dedicated testing frameworks provide a more structured way to define assertions, organize tests, and report results.

## Automated Testing with pytest and TestClient

FastAPI's `TestClient` (from Starlette, built on HTTPX) exercises the ASGI application directly in-process — no web server or HTTP socket required. Combined with `pytest`, it lets you write tests that automatically verify API responses.

<img src="../pics/TestClient.png" alt="How TestClient exercises the ASGI application in-process" width="500">

> **Note:** Because `TestClient` runs the application in-process, it does not exercise the actual network stack, Uvicorn, Nginx, or TLS configuration.

Install the required packages:

```bash
pip install pytest httpx
```

Write tests in a Python file (for example, `test_main.py`):

```python
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)


def test_get_item():
    response = client.get("/items/1")
    assert response.status_code == 200
    assert response.json()["name"] == "Laptop"


def test_item_not_found():
    response = client.get("/items/999")
    assert response.status_code == 404
```

Run the tests:

```bash
pytest -v
```

Unlike the manual `curl` examples, `pytest` automatically evaluates assertions and reports whether each test passes or fails. This makes it suitable for regression testing and CI/CD integration.

> **Tip:** Tests should use a controlled and isolated test environment, with predictable initial data, so that they do not depend on the execution order of other tests or modify production data.

## Types of API Testing

Now that you have seen manual and automated testing in action, it helps to understand the broader landscape. A thorough API testing strategy combines several types of tests, each targeting a different concern. The sections below are organized from the most common, everyday tests to more specialized ones.

These testing categories are not mutually exclusive. A single test can serve multiple purposes. For example, a functional test that creates a resource and verifies its persistence may also be an integration test. When executed after a code change, it becomes part of the regression test suite.

### Everyday Testing

These are the types of tests you will write and run most often.

**Smoke testing** is a quick, high-level check performed after a build, deployment, or configuration change. It confirms that the API starts up, responds to basic requests, and does not crash. Smoke tests are not exhaustive — they simply verify that nothing is fundamentally broken before deeper testing begins.

**Functional testing** validates that each API endpoint behaves according to its specification. Each test sends a request with either valid or invalid input and compares the actual response against the expected result — checking status codes, response bodies, headers, and error messages. The `pytest` examples above are functional tests.

**Regression testing** re-runs existing tests after a code change — such as a bug fix or a new feature — to confirm that previously working functionality still behaves as expected. Automated regression suites are essential for catching unintended side effects.

### Testing Components Together

Once individual endpoints work correctly, the next step is verifying that multiple components work as a system.

**Integration testing** verifies that different components of an application work correctly together. In an API context, this typically involves interactions between API endpoints, databases, caches, message brokers, or external services. For example, creating a resource through one endpoint and retrieving it through another verifies that the API and its persistence layer work together correctly.

**End-to-end testing** validates complete application workflows from start to finish, exercising the API and the relevant underlying components as a single system. For example, an e-commerce workflow might involve authenticating a user, creating an order, processing payment, and retrieving the order status.

### Performance Testing

Performance testing evaluates how the API behaves under various levels of demand. Common approaches include:

- **Load testing** simulates expected traffic — a realistic number of concurrent users or requests — and records metrics such as response time, throughput, and error rate. The results help determine the application's capacity and identify bottlenecks.

- **Stress testing** pushes the API beyond its expected limits to find its breaking point. By gradually increasing the load until the system degrades or fails, it reveals how the API behaves under extreme conditions and whether it recovers gracefully.

- **Soak testing** (also called endurance testing) sustains a moderate load over an extended period — hours or days. It helps identify memory leaks, connection leaks, resource exhaustion, and gradual performance degradation that shorter tests miss.

- **Spike testing** evaluates how the API responds to sudden, significant increases or decreases in traffic. It helps determine whether the system can absorb unexpected traffic bursts and recover gracefully.

<img src="../pics/performance-tests.png" alt="Comparison of performance testing workload patterns" width="600">

### Specialized Testing

These types of tests target specific concerns — interface compatibility, security, and robustness — and are typically introduced as a project matures.

**Contract testing** verifies that an API conforms to an agreed-upon contract between its consumers and providers. It checks request and response schemas, required fields, data types, status codes, and other interface expectations. Contract tests help detect breaking changes before they reach API consumers.

**Security testing** evaluates the API's defenses against security threats and unauthorized access. It checks for vulnerabilities such as broken authentication, injection attacks, improper access control, excessive resource consumption, and sensitive data exposure — verifying that the API correctly enforces its security policies. The [OWASP API Security Top 10](https://owasp.org/www-project-api-security/) provides a widely used checklist of the most critical API security risks.

**Fuzz testing** automatically sends random, malformed, or systematically generated inputs to the API to uncover vulnerabilities and unhandled edge cases. Any unexpected server errors, crashes, hangs, or behavioral violations may indicate defects that require investigation.

## API Testing Tools

This section provides a reference of commonly used tools, organized by purpose. Many tools span multiple categories.

### HTTP Clients

HTTP clients send individual requests and display the response. They are useful for quick manual testing, debugging, and scripting.

| Tool       | Description                                             |
|------------|---------------------------------------------------------|
| **curl**   | Command-line tool for making HTTP requests. Lightweight, scripting-friendly, and supports various protocols. |
| **HTTPie** | User-friendly alternative to curl with simpler syntax, JSON support, and formatted output. Also available as a desktop and web client. |

### Interactive API Clients

Interactive API clients provide a graphical interface for building, organizing, and executing API requests — ideal for exploratory testing and collaboration.

| Tool           | Description                                                                 |
|----------------|-----------------------------------------------------------------------------|
| **Postman**    | Popular API client with request building, collections, automation, and scripting. Supports REST, SOAP, and GraphQL. |
| **Insomnia**   | Modern API client with environment variables, authentication helpers, and response previews. |
| **Hoppscotch** | Lightweight, open-source alternative to Postman with a fast UI and GraphQL support. |

### Interactive API Documentation

Interactive documentation tools let developers explore and manually test an API directly from its specification.

| Tool           | Description                                                                 |
|----------------|-----------------------------------------------------------------------------|
| **Swagger UI** | Interactive UI for exploring and testing APIs from an OpenAPI specification. |

### Automated Testing Frameworks

These frameworks run assertions against API responses and report pass/fail results, making them suitable for functional, integration, and regression testing.

| Tool                      | Description                                                              |
|---------------------------|--------------------------------------------------------------------------|
| **pytest + TestClient**   | Python testing framework paired with FastAPI's HTTPX-based test client for in-process API testing. |
| **REST Assured**          | Java library for REST API testing. Integrates with JUnit and TestNG.     |

### Collection Runners

Collection runners execute pre-built sets of API requests in sequence, typically as part of CI/CD pipelines.

| Tool            | Description                                                                 |
|-----------------|-----------------------------------------------------------------------------|
| **Newman**      | Command-line runner for Postman v2.1 collections. Supports automated execution in CI/CD pipelines. |
| **Postman CLI** | Official Postman CLI for running collections locally or in CI/CD pipelines. |

### Performance Testing Tools

Performance testing tools simulate concurrent users and measure throughput, latency, and error rates under load.

| Tool        | Description                                                                |
|-------------|----------------------------------------------------------------------------|
| **JMeter**  | Java-based performance testing tool. Supports GUI mode for creating test plans and CLI mode for executing them. |
| **k6**      | Script-based performance testing tool with CI/CD integration. Designed for load and stress testing. |
| **Locust**  | Python-based load testing tool with a scriptable test definition and a real-time web UI. |

### Contract, Fuzz, and Security Testing Tools

| Tool            | Description                                                              |
|-----------------|--------------------------------------------------------------------------|
| **Pact**        | Contract testing framework that verifies API compatibility between consumers and providers. |
| **Schemathesis** | Property-based testing tool that generates test cases from an OpenAPI specification. Useful for both contract and fuzz testing. |
| **OWASP ZAP**   | Open-source security scanner for finding vulnerabilities in web applications and APIs. |

---

[← Previous: RBAC in FastAPI](32_rbac_in_fastapi.md)
