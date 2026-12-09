# SOAP

SOAP (originally Simple Object Access Protocol) is an XML-based messaging protocol used for exchanging structured information between distributed applications and web services. It defines a standardized message structure and processing model that are independent of programming languages, operating systems, and underlying transport protocols.

> **Note:** Starting with SOAP 1.2, the W3C officially treats "SOAP" as a name rather than an acronym.

SOAP supports both RPC-style and document-oriented communication. In RPC-style messaging, the client invokes a specific operation on the server following procedure-call conventions. In document-oriented messaging, the client sends an application-defined XML document that the server processes without a strict procedure-call structure.

SOAP has been widely adopted in enterprise systems — particularly in banking, healthcare, and financial services — where security, reliability, and transactional guarantees are required.

## SOAP Message Structure

Every SOAP message is an XML document with a defined structure:

<img src="../pics/SOAP-envelope.png" alt="segment" width="700">

Here is an example SOAP 1.2 request:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope">
  <soap:Header>
    <!-- Optional: authentication, routing, transaction metadata -->
  </soap:Header>
  <soap:Body>
    <m:GetStockPrice xmlns:m="http://example.com/stock">
      <m:Symbol>AAPL</m:Symbol>
    </m:GetStockPrice>
  </soap:Body>
</soap:Envelope>
```

> For an introduction to XML syntax, see [XML](https://github.com/ManiAm/data-serialization-and-configuration-formats/blob/master/docs/03-xml.md)

### Envelope

The **Envelope** is the root element of every SOAP message. It wraps the entire message and identifies the SOAP version through its XML namespace. Every SOAP message must have exactly one Envelope.

| SOAP Version | Envelope Namespace |
| --- | --- |
| 1.1 | `http://schemas.xmlsoap.org/soap/envelope/` |
| 1.2 | `http://www.w3.org/2003/05/soap-envelope` |

### Header (Optional)

The **Header** carries metadata that is not part of the main application payload. This can include authentication tokens, transaction identifiers, routing instructions, or other processing directives. The Header is optional — simple messages may omit it entirely.

### Body (Required)

The **Body** contains the application payload — the actual content being sent or received. The structure of the Body depends on the messaging style being used.

### Fault

SOAP defines a **Fault** element for reporting structured error information. When a SOAP Fault is generated, it appears inside the Body instead of the normal application payload.

SOAP 1.2 uses a different Fault structure than SOAP 1.1:

```xml
<!-- SOAP 1.2 Fault -->
<soap:Body>
  <soap:Fault>
    <soap:Code>
      <soap:Value>soap:Sender</soap:Value>
    </soap:Code>
    <soap:Reason>
      <soap:Text xml:lang="en">Stock symbol not found</soap:Text>
    </soap:Reason>
  </soap:Fault>
</soap:Body>
```

| SOAP 1.1 | SOAP 1.2 | Purpose |
| --- | --- | --- |
| `faultcode` | `Code` | Category of the fault |
| `faultstring` | `Reason` | Human-readable description |
| `faultactor` | `Role` | Which processing node caused the fault |
| `detail` | `Detail` | Application-specific error information |
| `Client` | `Sender` | The message was incorrectly formed or missing information |
| `Server` | `Receiver` | The message could not be processed due to a server-side issue |

> **Note:** Not every failure results in a SOAP Fault. A network failure, for example, may prevent any response from being returned.

## Key Characteristics

| Feature | Description |
| ------- | ----------- |
| **Data Format** | XML-based message structure |
| **Communication Model** | Request–response, one-way, and asynchronous messaging; supports RPC-style and document-oriented communication |
| **Transport** | Transport-independent; commonly HTTP/HTTPS, but other bindings are possible including JMS |
| **State Management** | Supports both stateless and stateful interactions |
| **Security** | Message-level security available through WS-Security; transport-level security through TLS |
| **Reliability** | Configurable delivery and ordering assurances through WS-ReliableMessaging |
| **Transactions** | Distributed transaction coordination through WS-AtomicTransaction |
| **Service Description** | Typically described using WSDL and XML Schema |

## WS-\* Specifications

SOAP itself is a messaging protocol. Its enterprise capabilities come from a family of complementary specifications collectively known as **WS-\*** (Web Services). Each specification addresses a specific concern:

- **WS-Security** — Message-level security including encryption, digital signatures, and authentication tokens. Unlike transport-level TLS, WS-Security protects the message content itself, even as it passes through intermediaries. TLS and WS-Security can also be used together.

<img src="../pics/soap-security.png" alt="segment" width="600">

- **WS-ReliableMessaging** — Provides reliable message delivery using sequence numbers, acknowledgments, retransmission, and duplicate detection. It supports configurable delivery assurances:

  | Assurance | Meaning |
  | --- | --- |
  | AtLeastOnce | Message is delivered one or more times, or a failure is reported |
  | AtMostOnce | No duplicate delivery |
  | ExactlyOnce | Message is delivered once, or a failure is reported |
  | InOrder | Messages are delivered in sequence order (can be combined with other assurances) |

- **WS-AtomicTransaction** — Coordinates distributed atomic transactions across participating services using two-phase commit protocols, allowing transactional participants to commit or roll back together.

- **WS-Addressing** — Provides transport-independent message addressing information, including destination endpoints, reply addresses, message identifiers, and message correlation.

These specifications made SOAP a standard choice for enterprise integration, where security, reliability, and transactional guarantees are important.

## WSDL (Web Services Description Language)

A SOAP service typically provides a **WSDL** document that formally describes its service interface, message structures, protocol bindings, and network endpoints:

| WSDL Element | Purpose |
| --- | --- |
| `types` | Defines data types, typically using XML Schema |
| `message` | Defines the abstract messages being exchanged |
| `portType` | Defines operations and their input/output messages |
| `binding` | Specifies protocol and message-format details |
| `port` | Associates a binding with a network address |
| `service` | Groups related ports |

Clients can use WSDL to automatically generate client stub code, similar to how gRPC uses `.proto` files. This provides a shared, machine-readable contract that helps clients and servers agree on the structure of exchanged messages.

> **Note:** SOAP does not require a WSDL document, and WSDL can also describe non-SOAP services.

## SOAP over HTTP

Although SOAP is transport-independent, HTTP is by far the most common transport. Unlike REST APIs, SOAP services typically use HTTP POST for all operations, including read-only requests.

**HTTP Request:**

```http
POST /StockService HTTP/1.1
Host: api.example.com
Content-Type: application/soap+xml; charset=utf-8

<soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope">
  <soap:Body>
    <m:GetStockPrice xmlns:m="http://example.com/stock">
      <m:Symbol>AAPL</m:Symbol>
    </m:GetStockPrice>
  </soap:Body>
</soap:Envelope>
```

**HTTP Response:**

```http
HTTP/1.1 200 OK
Content-Type: application/soap+xml; charset=utf-8

<soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope">
  <soap:Body>
    <m:GetStockPriceResponse xmlns:m="http://example.com/stock">
      <m:Price>195.50</m:Price>
    </m:GetStockPriceResponse>
  </soap:Body>
</soap:Envelope>
```

The HTTP content type differs between SOAP versions:

| Feature | SOAP 1.1 | SOAP 1.2 |
| --- | --- | --- |
| **Content-Type** | `text/xml` | `application/soap+xml` |
| **Action** | `SOAPAction` HTTP header | Optional `action` media-type parameter |

## SOAP vs. REST

SOAP is a messaging protocol, while REST is an architectural style. They are not technically equivalent categories, but they are frequently compared because both are used for web service communication:

| Aspect | SOAP | REST |
| ------ | ---- | ---- |
| **Type** | Messaging protocol | Architectural style |
| **Design** | Message-oriented, often operation-oriented | Resource-oriented |
| **Data Format** | XML-based | JSON, XML, binary, or other formats |
| **Transport** | Transport-independent | Typically HTTP/HTTPS |
| **Contract** | Typically WSDL and XML Schema | Optionally OpenAPI and JSON Schema |
| **Security** | TLS; optional message-level WS-Security | TLS; application-level security mechanisms |
| **Reliability** | Optional WS-ReliableMessaging | Application or infrastructure-managed |
| **Transactions** | Optional WS-AtomicTransaction | Application or infrastructure-managed |
| **Complexity** | Generally higher | Generally lower |
| **Common Use** | Enterprise integration, established service-oriented systems | Web APIs, mobile applications, microservices |

SOAP remains relevant in environments where its enterprise capabilities provide clear value:

- **Financial services** — Integrating with established financial systems that require standardized message security or transaction coordination
- **Healthcare** — Integrating with existing SOAP-based healthcare interoperability interfaces
- **Enterprise integration** — Connecting systems that already rely on WSDL, SOAP, and WS-\* specifications
- **Message-level security** — When messages must retain signatures or encryption as they pass through intermediaries
- **Reliable messaging** — When interoperable delivery assurances are required through WS-ReliableMessaging

For new web APIs without these requirements, lighter alternatives such as REST or gRPC are generally more practical.

---

[← Previous: JSON-RPC](15_json_rpc.md) | [Next: gRPC →](17_gRPC.md)
