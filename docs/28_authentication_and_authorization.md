# Authentication and Authorization

**Authentication** verifies *who* is making a request. **Authorization** determines *what they are allowed to do*. These are two separate steps: a user might be authenticated but still forbidden from accessing an admin endpoint or deleting another user's data.

| Concept | Question |
| ------- | -------- |
| **Authentication** (AuthN) | Who are you? |
| **Authorization** (AuthZ) | What are you allowed to do? |

## Authentication

Before granting access to a protected resource, the server must confirm the caller's identity. The caller might be a user, another service, or an automated script.

### Web Applications vs. Web Services

Web applications and web services solve authentication differently because their clients are fundamentally different.

A **web application** runs in a browser. The typical flow is **form-based authentication**: the user submits a login form, the server verifies the credentials and creates a session, and the browser attaches the session cookie to every subsequent request.

> For form-based authentication with Flask, see [Flask Login](https://github.com/ManiAm/web-applications/blob/master/docs/11_flask_login.md).

A **web service** (API) exposes a programmatic interface rather than a user interface. Its clients include mobile apps, single-page applications (SPAs), command-line tools, backend services, and scripts. These clients *can* use cookies and sessions, but most APIs send credentials or tokens in HTTP headers instead. API authentication is the focus of this document.

> For HTTP-level authentication schemes (Basic and Digest), see [HTTP Authentication](https://github.com/ManiAm/hypertext-transfer-protocol/blob/master/docs/14-http-authentication.md). These schemes are part of the HTTP standard but are rarely used as the primary authentication method in modern APIs.

### Authentication Methods for APIs

API authentication generally falls into three approaches:

#### Key-Based

A static secret string (API key) sent with every request. Typically identifies a client application or service rather than an individual user.

> See [Key-Based Authentication](29_key_based_authentication.md) for a detailed walkthrough.

#### Token-Based

The client authenticates once (e.g., with a username and password) and receives an access token. The token is sent with every subsequent request. Access tokens can be opaque (random strings verified by a server-side lookup) or self-contained (such as a signed JWT that can be verified without server-side session state). Applications may still maintain state for token revocation or refresh token management.

> See [Token-Based Authentication](30_token_based_authentication.md) for a detailed walkthrough.

#### Delegated

The application delegates sign-in to a trusted identity provider (Google, GitHub, Okta, etc.). OpenID Connect (built on OAuth 2.0) and SAML 2.0 handle authentication; OAuth 2.0 alone handles only authorization (delegated access), not identity.

| Protocol | Role |
| -------- | ---- |
| **OAuth 2.0** | Delegated **authorization** — grants scoped access to resources |
| **OpenID Connect** | Delegated **authentication** — adds user identity on top of OAuth 2.0 |
| **SAML 2.0** | Delegated **authentication + authorization** — XML-based enterprise SSO |

> See [Delegated Authentication and Authorization](31_delegated_authentication_and_authorization.md) for a detailed walkthrough.

These three approaches are not mutually exclusive. For example, an OAuth 2.0 authorization server can issue JWTs as access tokens, combining delegated authorization with token-based API access.

### Mutual TLS (mTLS)

The three approaches above all work at the **application layer** — the server receives an HTTP request and checks something inside it (a key, a token, or a redirect flow). Mutual TLS (mTLS) works differently. It authenticates at the transport layer.

<img src="../pics/tls-security.png" alt="Standard TLS followed by application-layer authentication" width="500">

To understand why mTLS is different, it helps to first look at how standard TLS fits into the picture.

**Standard TLS.** In a typical HTTPS connection, only the **server** presents a TLS certificate during the handshake. The client verifies the server's identity — confirming it is really talking to `api.example.com`, not an imposter — and a secure, encrypted channel is established. However, the server does not know *who the client is* at this point. The client is authenticated afterward, at the application layer, using one of the three approaches above: a key, a token, or a delegated flow carried inside an HTTP request.

**Mutual TLS.** mTLS extends standard TLS by requiring **both** sides to present certificates during the handshake. The server presents its certificate (as in standard TLS), and the client also presents one. Each side verifies the other's identity. If either verification fails, the connection is refused — no HTTP request is ever processed and your application code never runs.

Because the client's identity is established during the TLS handshake itself, mTLS authenticates at the **TLS layer**, before any application-layer processing begins.

<img src="../pics/tls-forms.png" alt="Comparison of standard TLS with application-layer auth and mutual TLS" width="600">

|                | Application-layer auth                  | mTLS |
| -------------- | --------------------------------------- | --- |
| **When**       | After the TLS handshake, inside HTTP    | During the TLS handshake, before HTTP starts |
| **Credential** | A string in an HTTP header (key, token) | An X.509 certificate |
| **Identifies** | Usually a user or an app                | Almost always a service or machine |

mTLS is common in financial services, government systems, and service mesh architectures (Istio, Linkerd) where every service must prove its identity to every other service. It can be combined with any of the three application-layer approaches — for example, mTLS between services *plus* OAuth 2.0 tokens for user-level authorization.

### When to Use What

| Scenario | Common Approach |
| -------- | --------------- |
| Simple internal service-to-service calls | API Keys |
| Production service-to-service authentication | OAuth 2.0 Client Credentials or Mutual TLS (mTLS) |
| Public API with rate limiting, no user identity needed | API Keys |
| Your API manages its own users | Access tokens — JWT or opaque (server-stored, not decodable by the client) |
| Mobile apps and single-page applications | OAuth 2.0 / OIDC with Authorization Code + PKCE (Proof Key for Code Exchange) |
| Users sign in with Google, GitHub, or a corporate identity provider | OpenID Connect |
| Enterprise single sign-on (SSO) | OpenID Connect or SAML 2.0 |
| Certificate-based service authentication | Mutual TLS (mTLS) |

> API keys embedded in client-side JavaScript or distributed mobile apps should not be treated as secrets — they are visible to anyone who inspects the client code.

### How Credentials Are Transmitted

Different authentication methods transmit credentials in different ways:

| Method | Transmission |
| ------ | ------------ |
| **HTTP Basic** | `Authorization: Basic <base64>` |
| **Cookie-based session** | `Cookie: session=<value>` |
| **API key** | Custom header such as `X-API-Key: <key>` |
| **Bearer token** (JWT or opaque) | `Authorization: Bearer <token>` |
| **Mutual TLS** | Client certificate presented during the TLS handshake — not in an HTTP header |

Credentials should not be sent in URL query parameters — URLs can appear in server logs, browser history, and monitoring systems. All API requests carrying credentials should use HTTPS to protect them in transit.

## Authorization

After a request is authenticated, the server knows the caller's identity. Authorization is the next step: checking whether that identity has permission to perform the requested action on the requested resource.

### Authorization Models

Several models exist for defining and enforcing permissions. The right choice depends on the complexity of the application:

| Model | How Permissions Are Defined | Example | Best For |
| ----- | --------------------------- | ------- | -------- |
| **Role-Based Access Control (RBAC)** | Users are assigned roles; roles have permissions | An `admin` role can delete users; a `viewer` role can only read | Most APIs — simple and widely understood |
| **OAuth 2.0 Scopes** | Permitted operations are defined as scopes granted to the access token | A token with `read:repos` scope can read repos but not delete them | APIs that use OAuth 2.0 for delegated access |
| **Attribute-Based Access Control (ABAC)** | Permissions depend on attributes of the user, resource, and environment | A user can edit a document only if they are the author and it is during business hours | Complex, context-dependent policies |
| **Policy-Based Access Control (PBAC)** | Permissions are defined as rules in a policy engine | A policy engine (e.g., Open Policy Agent) evaluates each request against a set of rules | Large-scale systems needing centralized, auditable policy management |

RBAC is the most common starting point for APIs. The [next chapter on authorization](32_rbac_in_fastapi.md) implements RBAC in FastAPI.

### 401 vs. 403

The distinction between these two HTTP status codes reflects the authentication/authorization boundary:

| Status Code          | Meaning                                                  | When to Use |
| -------------------- | -------------------------------------------------------- | ----------- |
| **401 Unauthorized** | The request lacks valid authentication credentials       | No token, expired token, or invalid token |
| **403 Forbidden**    | The caller is authenticated but does not have permission | Valid token, but the user's role is not allowed |

A 401 says *"I don't know who you are"* — the client should authenticate. A 403 says *"I know who you are, but you can't do this"* — re-authenticating will not help.

<img src="../pics/authN-authZ.png" alt="segment" width="500">

> **Tip:** A server may return `404 Not Found` instead of `403 Forbidden` when it wants to avoid revealing the existence of a protected resource to unauthorized callers.

---

[← Previous: Retries, Backoff, and Jitter](27_retry_backoff_jitter.md) | [Next: API Keys →](29_key_based_authentication.md)
