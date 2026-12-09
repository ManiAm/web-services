# JSON-RPC Example

This document demonstrates the core RPC concepts from the [previous document](./14_RPC.md) using a practical JSON-RPC example in Python. JSON-RPC is a lightweight RPC protocol that uses JSON as the message format and is transport-independent by design.

## Setup

Install the JSON-RPC library:

```bash
pip install jsonrpclib-pelix
```

This example uses [jsonrpclib-pelix](https://github.com/tcalmant/jsonrpclib/), a Python library that implements JSON-RPC 2.0 over HTTP.

## Server

The server exposes a simple `add(x, y)` function as a remotely callable procedure:

```python
# server.py

from jsonrpclib.SimpleJSONRPCServer import SimpleJSONRPCServer


def add(x, y):
    """A simple function that adds two numbers."""
    print(f"Received: x={x} ({type(x)}), y={y} ({type(y)})")
    return x + y


def main():

    server = SimpleJSONRPCServer(('localhost', 4000))
    server.register_function(add, 'add')

    print("Starting server on localhost:4000")
    server.serve_forever()


if __name__ == '__main__':

    main()
```

The server creates a JSON-RPC server on `localhost:4000`, registers the `add` function by name, and listens for incoming requests. When a request arrives, the framework handles the JSON parsing, invokes the function, and sends the result back as a JSON response.

## Client

The client calls the remote `add` function through a client stub:

```python
# client.py

from jsonrpclib import Server


def main():

    proxy = Server("http://localhost:4000")

    result = proxy.add(5, 6)
    print(f"Result: {result}")


if __name__ == '__main__':

    main()
```

The `Server` object acts as a **client stub** for the remote service. The client calls `proxy.add(5, 6)` exactly as it would call a local function. Behind the scenes, the client stub marshalls the method name and parameters into a JSON-RPC request, sends it to the server over HTTP, and unmarshalls the response — making the remote call appear identical to a local function call.

## Running the Example

Start the server in one terminal:

```bash
python3 server.py
```

```text
Starting server on localhost:4000
```

In a second terminal, run the client:

```bash
python3 client.py
```

```text
Result: 11
```

## Calling an Unsupported Method

If the client calls a method that the server has not registered, the server returns an error:

```python
result = proxy.subtract(6, 5)
print(f"Result: {result}")
```

This demonstrates the server skeleton's role — it dispatches requests based on the method name in the JSON-RPC message. If no matching function is registered, the server returns a JSON-RPC error response.

## No Mandatory Service Schema

JSON-RPC does not require a formal service definition (unlike schema-based systems such as gRPC). The protocol does not validate parameter types before sending a request — the client can send values of any type, and the server must validate them at runtime.

For example, if the client calls `proxy.add("10", 20)`, the request is still transmitted because the protocol itself does not enforce type constraints:

```json
{
    "jsonrpc": "2.0",
    "id": "07171586-f9b0-4976-99f7-0da63f1bc098",
    "method": "add",
    "params": [
        "10",
        20
    ]
}
```

The server receives the request and attempts to execute `add("10", 20)`. Since `"10"` is a string and `20` is an integer, the addition fails and the server returns an error. The protocol delivered the message successfully — the type mismatch is caught by the application, not the RPC framework.

This is the key trade-off discussed in the [Type Definitions in RPC](./14_RPC.md#type-definitions-in-rpc) section: JSON-RPC is simpler and more flexible, but the application is responsible for its own input validation.

## Summary

This example illustrates the core RPC mechanics in practice:

| RPC Concept | JSON-RPC Implementation |
| --- | --- |
| **Client stub** | The `Server` proxy object |
| **Marshalling** | Method name and parameters serialized to JSON |
| **Transport** | HTTP request to `localhost:4000` |
| **Server skeleton** | The framework dispatches to the registered function |
| **Unmarshalling** | JSON response deserialized back to Python types |
| **No mandatory schema** | No formal service definition; the application validates types at runtime |

A later document covers [gRPC](./17_gRPC.md), which builds on the same RPC principles while adding schema-based service definitions, efficient binary serialization, and streaming support.

---

[← Previous: Remote Procedure Call (RPC)](14_RPC.md) | [Next: SOAP (Simple Object Access Protocol) →](16_soap.md)
