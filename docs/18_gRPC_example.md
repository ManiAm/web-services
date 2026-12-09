# gRPC Workflow and Example

This document builds on [doc 17](17_gRPC.md) with a hands-on gRPC workflow and Python example.

## Workflow

gRPC follows a **contract-first** approach — you start by defining the service interface in a `.proto` file before writing any client or server code. This `.proto` file serves as the shared contract that both sides are built from.

<img src="../pics/grpc_flow.png" alt="gRPC Workflow" width="650">

### 1. Define

Write a `.proto` file that declares the RPC methods the server will expose and the message types used for requests and responses. This is the contract that both client and server are generated from. See the [Protocol Buffers](./17_gRPC.md#protocol-buffers) section for the syntax.

### 2. Compile

Use the Protocol Buffer compiler (`protoc`) to generate language-specific code from the `.proto` file. The generated artifacts include:

- **Message classes** — Handle serializing outgoing data and deserializing incoming data
- **Client stub** — A local object that the client uses to make RPC calls to the server
- **Server-side interface** — A base class that the developer implements with the actual service logic

### 3. Implement

Implement the application logic using the generated interfaces:

- **Server** — Implement the service methods defined in the `.proto` file. The server listens for incoming client calls and processes them.
- **Client** — Use the generated client stub to invoke remote methods as if they were local function calls.

The developer only writes the application logic — the gRPC framework handles serialization, network communication, request routing, and response delivery.

## Example

This example implements the `Greeter` service defined in the [Protocol Buffers](./17_gRPC.md#protocol-buffers) section.

<img src="../pics/helloworld.jpg" alt="Helloworld Proto Visualization" width="500">

### Project Structure

```text
grpc_project/
├── helloworld.proto          ← shared contract (used by both client and server)
├── client/
│   ├── client.py
│   └── proto/                ← generated code copied here
└── server/
    ├── server.py
    └── proto/                ← generated code copied here
```

The `.proto` file sits at the project root because it is the shared contract — both the client and server code are generated from it. The generated files are then copied into each side's `proto/` directory.

### Setup

Install gRPC and the gRPC tools for Python:

```bash
pip3 install grpcio grpcio-tools
```

Generate the Python code from the `.proto` file:

```bash
cd grpc_project
python3 -m grpc_tools.protoc -I. --python_out=. --grpc_python_out=. helloworld.proto
```

This generates two files:

- `helloworld_pb2.py` — Message classes (`HelloRequest`, `HelloReply`)
- `helloworld_pb2_grpc.py` — Client stub and server interface (`GreeterStub`, `GreeterServicer`)

Copy both files into `client/proto/` and `server/proto/`.

### Server

The server implements the `GreeterServicer` interface and listens on port 50051:

```python
# server/server.py

import os
import sys
import grpc
from concurrent import futures

sys.path.append(os.path.abspath('./proto'))

import helloworld_pb2
import helloworld_pb2_grpc


class GreeterServicer(helloworld_pb2_grpc.GreeterServicer):

    def SayHello(self, request, context):
        return helloworld_pb2.HelloReply(message=f'Hello, {request.name}')


def serve():

    server = grpc.server(futures.ThreadPoolExecutor(max_workers=10))
    helloworld_pb2_grpc.add_GreeterServicer_to_server(GreeterServicer(), server)

    server.add_insecure_port('[::]:50051')
    server.start()
    print("gRPC Server running on port 50051...")
    server.wait_for_termination()


if __name__ == '__main__':

    serve()
```

### Client

The client creates a channel to the server and uses the generated client stub to call `SayHello`:

```python
# client/client.py

import os
import sys
import grpc

sys.path.append(os.path.abspath('./proto'))

import helloworld_pb2
import helloworld_pb2_grpc

def run():

    with grpc.insecure_channel('localhost:50051') as channel:
        stub = helloworld_pb2_grpc.GreeterStub(channel)
        response = stub.SayHello(helloworld_pb2.HelloRequest(name='world'))
        print("Greeter client received: " + response.message)


if __name__ == '__main__':

    run()
```

### Running the Example

Start the server in one terminal:

```bash
python3 server/server.py
```

In a second terminal, run the client:

```bash
python3 client/client.py
```

```text
Greeter client received: Hello, world
```

---

[← Previous: gRPC](17_gRPC.md) | [Next: Webhooks →](19_webhooks.md)
