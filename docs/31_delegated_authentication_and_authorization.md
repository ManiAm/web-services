# Delegated Authentication and Authorization

Imagine you are using a photo printing service. You want to print some of your Google Photos, so the service needs access to some of your photos. How should it get that access?

One approach: the service asks for your Google password and logs in on your behalf. But that creates serious problems:

- The service could potentially gain **broad access** to your entire Google account — not just your photos.
- You would have to **trust every service** with your most sensitive credential.
- If the service is **compromised**, your Google password is exposed.
- Access **cannot be independently revoked** — you would have to change your password, affecting every application that knows it.

A better approach: the service redirects you to Google, where you authenticate and authorize limited access. Google provides the service with an **access token** instead of your password, and you select only the photos you want to share.

This is called **delegated authorization** — instead of handling the user's credentials directly, the application asks a trusted third party (Google, in this case) for limited access to the user's resources. The standard that defines how this works is **OAuth 2.0**.

## OAuth 2.0

**OAuth 2.0** is an authorization framework that standardizes how applications request limited access to a user's data without obtaining their credentials. It defines four roles that participate in this process:

| Role                     | Definition                                                                   | In This Example |
| ------------------------ | ---------------------------------------------------------------------------- | --------------- |
| **Resource Server**      | The server hosting protected resources and enforcing access permissions      | Google Photos API |
| **Resource Owner**       | The entity capable of granting access to a protected resource (often a user) | You (the Google Photos owner) |
| **Client**               | The application requesting access to a protected resource                    | The photo printing service |
| **Authorization Server** | The server that processes authorization requests and issues tokens           | Google's OAuth server |

The specific permissions a client requests are called **scopes** — for example, read-only access to photos. Scopes define the boundaries of what a token allows, but the resource server makes the final decision about whether to grant access.

OAuth 2.0 and its extensions define several **grant types** and token acquisition mechanisms, each designed for a different scenario:

| Grant Type | Description | Status |
| ---------- | ----------- | ------ |
| **Authorization Code** | User authorizes via a browser redirect; the application receives a code and exchanges it for tokens | Recommended, with PKCE ([RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749)) |
| **Client Credentials** | A service authenticates directly to access resources on its own behalf — no user involved | Current ([RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749)) |
| **Device Authorization** | For devices with limited input (e.g., a smart TV displays a code and the user approves on their phone) | Current ([RFC 8628](https://datatracker.ietf.org/doc/html/rfc8628)) |
| **Refresh Token** | Client exchanges a previously issued refresh token for a new access token without user interaction | Current — token renewal ([RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749)) |
| **JWT Bearer** | Client presents a signed JWT assertion to obtain an access token | Current ([RFC 7523](https://datatracker.ietf.org/doc/html/rfc7523)) |
| **Token Exchange** | Client exchanges one token for another (e.g., for impersonation or cross-domain delegation) | Current ([RFC 8693](https://datatracker.ietf.org/doc/html/rfc8693)) |
| **Implicit** | Access token returned directly in the browser redirect — no code exchange step | Discouraged ([RFC 9700](https://datatracker.ietf.org/doc/html/rfc9700)) |
| **Resource Owner Password Credentials** | User provides their username and password directly to the client application | Must not be used ([RFC 9700](https://datatracker.ietf.org/doc/html/rfc9700)) |

The following sections cover the two most widely used grant types: **Authorization Code** and **Client Credentials**.

### Authorization Code Grant (User-Delegated Access)

The most common flow for applications where a user interacts through a browser. Here is how the photo printing service gets access to your Google Photos:

1. You click "Connect Google Photos" on the printing service's website.
2. The service redirects your browser to Google's authorization server.
3. You authenticate with Google (if not already signed in) and authorize the service to access your Google Photos.
4. Google redirects you back to the printing service with an **authorization code**.
5. The service authenticates itself with the authorization server and exchanges the authorization code for an **access token** through a direct server-to-server request.
6. The service uses the access token to interact with the Google Photos API, allowing you to select the photos you want to print.

<img src="../pics/authorization-code-grant.png" alt="Authorization Code Grant flow diagram" width="1000">

In a traditional server-side web application, the backend exchanges the authorization code directly with the authorization server. Because the access token stays on the server, it is never exposed to the browser.

> **Note:** Along with the access token, the authorization server may also issue a **refresh token**. A refresh token allows the client to request new access tokens after the original expires, without requiring the user to sign in again. Refresh tokens are optional and are typically not issued for the Client Credentials Grant, since the client can simply authenticate again to obtain a new access token.

> **Practical example:** For a hands-on walkthrough of configuring OAuth 2.0 with the Gmail API using the Authorization Code flow, see [Setting Up Gmail API OAuth 2.0 Credentials](https://github.com/ManiAm/RAG-Mail#setting-up-gmail-api-oauth-20-credentials).

#### Securing the Authorization Code Flow

Several mechanisms protect the authorization process:

- **State parameter** — An unpredictable, transaction-specific value generated by the client and securely associated with the user's browser session. When the authorization server redirects back, the client validates the returned value to prevent cross-site request forgery (CSRF) — an attack where a malicious site tricks the user's browser into completing an authorization flow the user did not initiate.

- **Redirect URI validation** — The authorization server only sends the authorization code to an **exact match** of a pre-registered URL. This prevents attackers from redirecting the response to a location they control.

- **HTTPS** — All communication between the client and the authorization server happens over HTTPS, protecting credentials, authorization codes, and tokens in transit. Native applications are a limited exception — they may use HTTP loopback redirects (`http://127.0.0.1`) or application-specific URI schemes for the redirect step.

### Client Credentials Grant (Service-to-Service)

Not every OAuth flow involves a user. Sometimes one backend service needs to call another — for example, a billing service retrieving usage data from an analytics API. No human is signing in; one machine is talking to another.

The **Client Credentials Grant** is designed for this scenario:

<img src="../pics/client-credentials-grant.png" alt="Client Credentials Grant flow diagram" width="700">

1. The client authenticates directly with the authorization server — using a client secret, a certificate, or a signed assertion.
2. The authorization server issues an access token.
3. The client uses the token to call the resource server's API.

No browser, no redirects, no user consent. Because the client must authenticate itself, this grant is restricted to **confidential clients** — applications that can securely maintain credentials, such as backend services and trusted workloads.

### PKCE — Proof Key for Code Exchange

OAuth 2.0 distinguishes between two types of clients:

- **Confidential clients** can securely maintain credentials — typically traditional server-side web applications.
- **Public clients** cannot keep a secret safe — single-page apps and native mobile apps run entirely on the user's device.

Public clients still use the Authorization Code Grant, but without a client secret they cannot prove they are the rightful owner of an authorization code. They need a different mechanism to bind the code to the client instance that started the request.

PKCE ([RFC 7636](https://datatracker.ietf.org/doc/html/rfc7636)) solves this. Before starting the flow, the client generates a cryptographically random `code_verifier` (43–128 characters) and derives a challenge from it:

```
code_challenge = BASE64URL(SHA256(ASCII(code_verifier)))
```

The exchange then works in three steps:

1. The client includes the `code_challenge` and `code_challenge_method=S256` in the initial authorization request.
2. When exchanging the authorization code for tokens, the client sends the original `code_verifier`.
3. The authorization server verifies that the `code_verifier` matches the previously received challenge before issuing tokens.

If an attacker intercepts the authorization code, they cannot exchange it — they do not have the `code_verifier`. Note that PKCE does not authenticate the client's identity; it proves possession of a transaction-specific verifier.

<img src="../pics/PKCE.png" alt="PKCE flow diagram" width="850">

> **Note:** PKCE was originally designed for public clients, but [RFC 9700](https://datatracker.ietf.org/doc/html/rfc9700) now **requires** it for public clients and **recommends** it for confidential clients as an additional layer of protection.

### Access Tokens

Both grant types end with the authorization server issuing an **access token**. But what does that token actually look like? OAuth 2.0 ([RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749)) does not mandate a specific format — the token is opaque to the client, meaning the client sends it with requests without needing to understand its contents.

Two commonly used access token formats are:

- **Opaque tokens** — Tokens whose internal meaning is not exposed to the client. The resource server typically validates them through a token lookup or by querying the authorization server's introspection endpoint ([RFC 7662](https://datatracker.ietf.org/doc/html/rfc7662)).

- **JWT access tokens** — Self-contained tokens that carry claims (such as the subject, scopes, audience, and expiration) signed by the authorization server. The resource server can often validate them locally using trusted signing keys, without contacting the authorization server on every request. [RFC 9068](https://datatracker.ietf.org/doc/html/rfc9068) standardizes this profile.

> **Note:** These categories are not absolute. Opaque tokens do not necessarily require a network request for every validation (e.g., a local cache can reduce lookups), and JWT access tokens may still require network communication for signing-key retrieval, key rotation, or revocation checks.

For a detailed comparison of token formats and their verification mechanisms, see [Token-Based Authentication — Types of Access Tokens](30_token_based_authentication.md#types-of-access-tokens).


## OpenID Connect (OIDC)

Many websites offer "Sign in with Google" as a login option. Here the website does not need to access your photos, emails, or any other Google resource. It needs to establish **who you are** so it can create an account or sign you in. It may also request basic profile information, such as your name and email address.

<img src="../pics/OAuth.png" alt="Login page with email/password and social login options" width="400">

This is **delegated authentication**. The service that authenticates the user and asserts their identity — Google, in this case — is called an **identity provider (IdP)**. Delegated authentication has its own set of benefits:

**For users:**

- **No new password to create.** You reuse an account you already have.
- **Fewer passwords to remember.** One Google account signs you into hundreds of websites.
- **Less friction.** Signing up can require fewer steps than filling out a registration form.

**For the website:**

- **No user passwords to store.** The website does not handle or store the user's identity provider password.
- **Potentially higher sign-up rates.** Users are more willing to register with a provider they already trust.
- **Built-in security features.** The provider already handles MFA, suspicious login detection, and account recovery.

OAuth 2.0 alone does not have a standard way to support this. It answers *"What is this app allowed to do?"* but not *"Who is the user?"* OIDC is a thin identity layer built on top of OAuth 2.0 that solves this problem. It adds standardized user authentication:

| Feature | OAuth 2.0 | OIDC |
| ------- | --------- | ---- |
| Delegated authorization | ✓ | ✓ |
| Access token (for API calls) | ✓ | ✓ |
| **Standardized user authentication** | ✗ | ✓ |
| **ID token** (user identity as a [JWT](30_token_based_authentication.md#jwt-structure)) | ✗ | ✓ |
| **Userinfo endpoint** (standardized profile data) | ✗ | ✓ |
| Discovery | [RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414) | [OIDC Discovery](https://openid.net/specs/openid-connect-discovery-1_0.html) |

**When to use OIDC vs. plain OAuth 2.0:**

- Use **OAuth 2.0** when you only need to access resources on behalf of a user (e.g., a printing service accessing your Google Photos).
- Use **OIDC** when you need to know *who the user is* (e.g., "Sign in with Google" for your own website).

In practice, most identity providers (Google, Microsoft, Okta, Auth0, Keycloak) implement OIDC, so you get both authorization and identity in one flow.

> **Note:** A third standard, **SAML 2.0**, is an XML-based federation protocol commonly used for enterprise single sign-on. This chapter focuses on OAuth 2.0 and OIDC, which are the dominant standards in modern web applications and APIs.

### The ID Token

The **ID token** is a signed JWT that tells the client who the user is. It contains standard claims such as:

| Claim | Meaning |
| ----- | ------- |
| `iss` | Issuer — who issued the token (e.g., Google) |
| `sub` | Subject — a unique identifier for the user |
| `aud` | Audience — which client the token is intended for |
| `exp` | Expiration — when the token expires |
| `iat` | Issued at — when the token was created |

Depending on the requested scopes, additional claims like `email` and `name` may also be included.

> **Important:** An ID token is intended for the client application. It should not be sent to a resource server as an access token.

Before trusting the ID token, the client must **validate** it:

1. **Verify the signature** against the provider's trusted signing keys.
2. **Check the claims** — confirm the issuer (`iss`), audience (`aud`), and expiration (`exp`).
3. **Confirm the `nonce`**, if one was included — a one-time value sent in the authentication request to prevent replay attacks.

Once validated, the client can identify the user without making a separate API call.

> **Identity tip:** Use the combination of `iss` and `sub` as the user's stable identity. Email addresses can change and should not be used as permanent identifiers.

### OIDC Authentication Using the Authorization Code Flow

OIDC reuses OAuth 2.0's Authorization Code flow but extends it for **authentication**. The underlying mechanism is the same — the name "Authorization Code" comes from OAuth 2.0. Here is how "Sign in with Google" works for a traditional server-side web application:

<img src="../pics/OIDC.png" alt="segment" width="850">

The key differences from the plain OAuth 2.0 authorization code flow:

1. The client includes the `openid` scope in the authorization request, which is **required** for any OIDC authentication request. Additional scopes like `profile` and `email` are **optional** and request the user's name and email claims.
2. The authorization server returns an **ID token** in addition to an access token.
3. The client validates the ID token to establish the user's identity.
4. The client creates its own login session (e.g., a session cookie).
5. Calling a resource server is not required solely to identify the user — the validated ID token contains the necessary information.

## Application-Managed vs. Delegated Authentication

| Consideration | Application-Managed | Delegated (OIDC) |
| ------------- | ------------------- | ---------------- |
| Credential management | Application stores and verifies credentials | Identity provider handles credentials |
| Registration and login UI | Application builds and maintains it | Typically provider-managed (or redirect-based) |
| Password reset, MFA, account recovery | Application's responsibility | Provider's responsibility |
| Social login (Google, GitHub, etc.) | Requires additional integration per provider | Supported by compatible providers |
| Control over authentication | Full direct control | Depends on the provider and configuration |
| User profiles and permissions | Application-managed | Still application-managed |
| Session management | Application-managed | Application-managed after sign-in |
| Token format | JWT or opaque, if applicable | Depends on the protocol and token type |
| Complexity | Lower for simple cases | Higher initial setup, but less ongoing maintenance |

> **Note:** OAuth 2.0, OIDC, and JWT are complementary technologies, not competing alternatives. OAuth 2.0 is an authorization framework, OIDC is an authentication protocol built on OAuth 2.0, and JWT is a token format. An OAuth 2.0 access token can be a JWT, and an OIDC ID token is always a JWT.

Many applications use both protocols in practice: OIDC for user-facing authentication (let Google or your corporate IdP handle credentials) and OAuth 2.0 Client Credentials for service-to-service authorization. Applications may also issue their own [internal tokens](30_token_based_authentication.md) after successfully authenticating a user through an identity provider. Delegated authentication does not eliminate the need for local user records, application-level authorization, session management, or account linking.

---

[← Previous: Token-Based Authentication](30_token_based_authentication.md) | [Next: RBAC in FastAPI →](32_rbac_in_fastapi.md)
