# Token-Based Authentication

## What Is Token-Based Authentication?

Token-based authentication is a widely used pattern for modern APIs. The core idea is that the client proves its identity once, and in return receives a **token** that it can reuse for subsequent requests.

Here is how it works, step by step:

1. The client sends its credentials to the server — for example, a username and password.
2. The server verifies the credentials. If they are correct, it creates an **access token** and sends it back.
3. For every subsequent request, the client sends this token instead of the original credentials.
4. The server checks the token to decide whether the request is valid.

The client only needs to send sensitive credentials (like a password) a single time. After that, the short-lived token acts as proof that the client has already been authenticated.

## How Is This Different from API Keys?

The [previous chapter](29_key_based_authentication.md) covered API keys. At first glance, access tokens and API keys look similar — both are credentials that the client sends with every request. So why use tokens at all?

**Issuance.** An API key is typically created ahead of time — for example, through a developer portal — and reused for a long time. An access token is created on the fly when a client authenticates (e.g., a user logs in), and it is intentionally **short-lived**.

**Lifetime.** This short lifetime is the main security advantage. If someone steals an access token, they can only use it for a limited time (e.g., 30 minutes) before it expires. A stolen long-lived API key, by contrast, can be used until it is manually revoked.

**Identity.** An API key typically identifies an application, project, or service account. An access token typically represents a specific authenticated session — it is tied to a particular user or service that just proved its identity.

> These are common patterns, not strict rules. API keys can be short-lived, and access tokens can be long-lived, depending on the implementation.

## Types of Access Tokens

Now that we know what access tokens are and why they exist, the next question is: how does the server actually verify one? There are two broad approaches:

- **Reference tokens (typically opaque)** are random identifiers — think of them as ticket numbers. The token itself carries no meaningful information. When the server receives one, it looks up the associated record in a database or cache to determine who the caller is and whether the token is still valid. Because all the information lives on the server, revoking a reference token is straightforward: delete or invalidate the record.

- **Self-contained tokens** embed identity and validity information directly inside the token — for example, who the user is and when the token expires. This information is cryptographically signed, so the server can verify the token without looking up an individual record. The most common format is **JWT** (JSON Web Token). Other formats include CWT, PASETO, Macaroons, and Branca.

Notice that reference tokens are verified the same way as conventional API keys — the server receives a random string and looks up the associated record. The difference is mainly in how they are issued and how long they live. Self-contained tokens like signed JWTs are different: the token carries identity information (called **claims**), so the server can verify it cryptographically without a per-token database lookup.

> **What does "opaque" mean?** A token is called opaque when its recipient cannot read the information inside it. Reference tokens are typically opaque because they are just random strings. However, an encrypted self-contained token can also be opaque to the client while remaining readable by the server.

<img src="../pics/api-access-token.png" alt="Classification of API access credentials and token formats" width="650">

The following table summarizes how these three credential types compare:

| Property | Conventional API Key | Reference Access Token | Signed JWT Access Token |
| -------- | -------------------- | ---------------------- | ----------------------- |
| Issued how | Provisioned via portal | Issued during authentication | Issued during authentication |
| Identifies | Application, project, or service | User or application | User or application |
| Contents | Opaque random string | Opaque random identifier | Structured claims (e.g., user, expiration) |
| Verification | Server-side lookup | Server-side lookup or introspection | Cryptographic signature check |
| Typical lifetime | Long-lived | Short-lived | Short-lived |
| Revocation | Delete the record | Delete the record | May need extra mechanisms before expiration |

Regardless of format, all bearer tokens must be transmitted over HTTPS and stored securely — see [Security Best Practices](#security-best-practices) for details.

**JWT** ([RFC 7519](https://datatracker.ietf.org/doc/html/rfc7519)) is the most widely adopted self-contained token format and is the focus of the rest of this document.

## The Login and Token Flow

The [opening section](#what-is-token-based-authentication) described the general token flow. Here is how it looks with JWTs in a typical application:

1. The client sends the user's credentials (username and password) to a **login endpoint**.
2. The server verifies the credentials and, if correct, creates a **signed JWT** and returns it.
3. For subsequent requests, the client includes the JWT in the `Authorization` header (e.g., `Authorization: Bearer <token>`).
4. The server verifies the JWT's **signature and claims** to identify the caller.
5. When the token expires, the client must authenticate again (or use a **refresh token**, covered [later](#access-tokens-and-refresh-tokens)).

The following diagram shows this flow:

<img src="../pics/jwt-flow.png" alt="segment" width="700">

Because the JWT carries all the information the server needs (who the user is, when the token expires, etc.), the server can validate it locally using a cryptographic key — it does not need to store each token in a database or maintain a per-client session. This is what makes JWT-based authentication **stateless**.

Applications may still maintain server-side state for other purposes, such as user accounts, refresh tokens, revocation, and account status.

> **Note:** This example shows a direct login flow in a first-party application. In systems using OAuth 2.0 and OpenID Connect, tokens are obtained through standardized flows such as Authorization Code with PKCE or Client Credentials. OAuth 2.0 is covered in the [next chapter](31_delegated_authentication_and_authorization.md).

## JWT Structure

Now that we have seen how JWTs are used, let's look at what is inside one.

### The Three Parts

A signed JWT is a single string made up of three parts separated by dots:

```
header.payload.signature
```

Each part is **Base64Url-encoded** — a URL-safe way of representing binary data as text so it can safely appear in HTTP headers. Here is what each part contains:

| Part          | What it holds |
| ------------- | ------------- |
| **Header**    | The signing algorithm and token type |
| **Payload**   | Claims — pieces of information about the user and the token |
| **Signature** | A cryptographic value computed over the header and payload |

The signature is what makes the token trustworthy. If anyone modifies the header or payload, the signature will no longer match, and the server will reject the token.

<img src="../pics/jwt_token_new.png" alt="JWT token structure" width="900">

> **Base64Url is encoding, not encryption.** Anyone who has a signed JWT can decode the header and payload and read them. Never put passwords, API secrets, or other confidential data in an unencrypted JWT. Also, even though Base64Url is URL-safe, bearer tokens should not be placed in URLs — they can leak through server logs, browser history, and monitoring systems.

### Common Claims

The payload of a JWT contains **claims** — key-value pairs that describe the user and the token. JWT defines several standard claim names:

| Claim | Name | Purpose |
| ----- | ---- | ------- |
| `sub` | Subject | The entity the token represents (e.g., a username or user ID) |
| `exp` | Expiration Time | When the token stops being valid |
| `iat` | Issued At | When the token was created |
| `iss` | Issuer | Who issued the token (e.g., your auth server) |
| `aud` | Audience | Who the token is intended for (e.g., your API) |
| `nbf` | Not Before | The earliest time the token can be used |
| `jti` | JWT ID | A unique identifier for the token |

Not all claims are required by [RFC 7519](https://datatracker.ietf.org/doc/html/rfc7519) — your application should validate the claims it depends on. You can also include custom claims (e.g., `role`, `permissions`) alongside the standard ones.


## Signing Algorithms

JWTs must be cryptographically protected so the server can detect tampering. There are two ways to do this, and they are fundamentally different:

### Digital Signature (Asymmetric)

With an asymmetric algorithm like **RS256** or **ES256**, there are two keys: a **private key** and a **public key**. Only the private key can **sign** the token. Anyone with the public key can **verify** it — but cannot create new tokens.

This is the standard choice in production. All major identity providers (Auth0, Okta, Google, Microsoft Entra ID) default to RS256. It is required when multiple services need to verify tokens — for example, in a microservices architecture — because verifiers never need the signing key.

<img src="../pics/asymmetric.png" alt="segment" width="550">

For RS256, the signature is computed as:

```
RSA-PKCS1-v1.5-SHA256(
    private_key,
    base64url(header) + "." + base64url(payload)
)
```

Only the holder of the private key can produce this value. Anyone with the corresponding public key can verify it.

### MAC (Symmetric)

With a symmetric algorithm like **HS256**, there is a single shared secret. The same secret is used to both produce and verify a **MAC** (Message Authentication Code). This means every service that needs to verify tokens must also have the secret — and any service that has the secret could also create tokens.

This is simpler to set up and works well when a single server both issues and verifies tokens.

<img src="../pics/symmetric.png" alt="segment" width="550">

For HS256, the MAC is computed as:

```
HMAC-SHA256(
    secret_key,
    base64url(header) + "." + base64url(payload)
)
```

Any party that knows the secret key can both produce and verify this value.

### A Note on Terminology

In strict cryptographic usage, **"signing"** refers only to asymmetric operations (private key signs, public key verifies), while symmetric operations produce a **MAC**, not a signature. The two provide different security properties — a digital signature can prove to a third party who issued the token (non-repudiation), while a MAC cannot, because any party with the shared secret could have produced it.

However, the JWT specifications ([RFC 7515](https://datatracker.ietf.org/doc/html/rfc7515)) use the term **"JWS Signature"** as an umbrella that covers both. When the RFCs are being precise, they say "digitally signed or MACed." In everyday usage, developers often say "signed JWT" regardless of the algorithm — just be aware that this is loose terminology.

### Common Algorithms

| Type | Algorithm | When to use |
| ---- | --------- | ----------- |
| Asymmetric (signature) | RS256 | Distributed systems; the industry default |
| Asymmetric (signature) | PS256 | Stronger RSA variant, recommended over RS256 |
| Asymmetric (signature) | ES256 | Compact signatures with strong security |
| Asymmetric (signature) | EdDSA (Ed25519) | Modern alternative with high performance |
| Symmetric (MAC) | HS256 | Single-server setups where the same server issues and verifies tokens |

## JWS and JWE

The signed JWT described above is formally called **JWS** (JSON Web Signature). There is also **JWE** (JSON Web Encryption), which encrypts the token contents for confidentiality. This document focuses on JWS.

| Representation | Parts | Purpose |
| -------------- | ----- | ------- |
| **JWS** (JSON Web Signature) | 3 | Integrity and authenticity |
| **JWE** (JSON Web Encryption) | 5 | Confidentiality and integrity |

## FastAPI Implementation

This example uses [PyJWT](https://pyjwt.readthedocs.io/) for JWT encoding/decoding, [pwdlib](https://github.com/frankie567/pwdlib) with Argon2 for password hashing, and `python-multipart` for parsing form data.

```bash
pip install fastapi uvicorn pyjwt "pwdlib[argon2]" python-multipart
```

> **Note:** This example demonstrates JWT issuance and verification using a simplified first-party login endpoint. It is not a complete OAuth 2.0 authorization server. For modern OAuth 2.0 and OpenID Connect deployments involving user authentication, use the Authorization Code flow with PKCE rather than the Resource Owner Password Credentials grant, which [RFC 9700](https://datatracker.ietf.org/doc/html/rfc9700) prohibits for modern OAuth deployments. OAuth 2.0 is covered in the [next chapter](31_delegated_authentication_and_authorization.md).

### Password Hashing

Passwords must never be stored in plaintext. Instead, they are **hashed** before storage, and during login the server compares the hash of the submitted password to the stored hash.

This example uses [Argon2id](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html), which OWASP recommends as the first choice for new applications. It is intentionally slow and memory-intensive, making brute-force attacks impractical.

```python
from pwdlib import PasswordHash

password_hash = PasswordHash.recommended()

def hash_password(password: str) -> str:
    return password_hash.hash(password)

def verify_password(plain_password: str, hashed_password: str) -> bool:
    return password_hash.verify(plain_password, hashed_password)
```

`PasswordHash.recommended()` defaults to Argon2id with secure parameters.

### Token Creation and Verification

```python
import os
from datetime import datetime, timedelta, timezone

import jwt
from jwt.exceptions import InvalidTokenError

SECRET_KEY = os.environ["JWT_SECRET_KEY"]
ALGORITHM = "HS256"
ISSUER = "my-auth-service"
AUDIENCE = "my-api"
ACCESS_TOKEN_EXPIRE_MINUTES = 30

def create_access_token(data: dict, expires_delta: timedelta | None = None) -> str:
    now = datetime.now(timezone.utc)
    if expires_delta is None:
        expires_delta = timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    to_encode = data.copy()
    to_encode.update({
        "iat": now,
        "exp": now + expires_delta,
        "iss": ISSUER,
        "aud": AUDIENCE,
    })
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)

def verify_access_token(token: str) -> dict:
    return jwt.decode(
        token,
        SECRET_KEY,
        algorithms=[ALGORITHM],
        issuer=ISSUER,
        audience=AUDIENCE,
        options={"require": ["exp", "iss", "aud", "sub"]},
    )
```

Generate the secret before starting the application:

```bash
export JWT_SECRET_KEY=$(openssl rand -hex 32)
```

The `verify_access_token` function validates the signing algorithm, signature, expiration, issuer, audience, and required claims. These checks help prevent token substitution and algorithm confusion attacks ([RFC 8725](https://datatracker.ietf.org/doc/html/rfc8725)).

### Putting It Together

```python
from fastapi import FastAPI, Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from pydantic import BaseModel

app = FastAPI()

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="login")

# --- Simulated user database ---

fake_users_db = {
    "alice": {
        "username": "alice",
        "hashed_password": hash_password("secret123"),
    }
}

# --- Models ---

class Token(BaseModel):
    access_token: str
    token_type: str

# --- Dependencies ---

def get_current_user(token: str = Depends(oauth2_scheme)) -> str:
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Invalid token",
        headers={"WWW-Authenticate": "Bearer"},
    )
    try:
        payload = verify_access_token(token)
        username = payload.get("sub")
        if not isinstance(username, str) or not username:
            raise credentials_exception
        return username
    except InvalidTokenError:
        raise credentials_exception

# --- Endpoints ---

@app.post("/login", response_model=Token)
def login(form_data: OAuth2PasswordRequestForm = Depends()):
    user = fake_users_db.get(form_data.username)
    if not user or not verify_password(form_data.password, user["hashed_password"]):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Incorrect username or password",
        )
    access_token = create_access_token(data={"sub": form_data.username})
    return Token(access_token=access_token, token_type="bearer")

@app.get("/protected")
def protected_route(username: str = Depends(get_current_user)):
    return {"message": f"Hello, {username}"}
```

`OAuth2PasswordBearer` tells FastAPI to expect a Bearer token in the `Authorization` header. It also integrates with the auto-generated Swagger UI, adding an "Authorize" button for testing.

> **Note:** In production, you may additionally need to check whether the account still exists, is disabled, or has had its permissions changed.

### Testing the API

Obtain a token:

```bash
curl -X POST http://127.0.0.1:8000/login \
  -d "username=alice&password=secret123"
```

```json
{"access_token": "eyJhbGciOiJIUzI1NiIs...", "token_type": "bearer"}
```

Access a protected endpoint:

```bash
curl -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..." \
  http://127.0.0.1:8000/protected
```

```json
{"message": "Hello, alice"}
```

Sending an expired or tampered token returns:

```json
{"detail": "Invalid token"}
```

## Access Tokens and Refresh Tokens

Access tokens are intentionally **short-lived** (e.g., 15–30 minutes). This limits the damage if a token is stolen. But it also creates a usability problem: nobody wants to re-enter their password every 30 minutes.

### The Solution: Refresh Tokens

A **refresh token** is a second, longer-lived token that the server issues alongside the access token. When the access token expires, the client uses the refresh token to get a new access token — without asking the user to log in again.

Here is the flow:

1. The client logs in and receives both an **access token** and a **refresh token**.
2. The client uses the access token for API calls.
3. When the access token expires, the client sends the refresh token to a `/refresh` endpoint.
4. The server verifies the refresh token and issues a new access token.
5. The user stays authenticated without re-entering credentials.

<img src="../pics/refresh-token.png" alt="segment" width="600">

|              | Access Token              | Refresh Token |
| ------------ | ------------------------- | ------------- |
| **Purpose**  | Authenticate API requests | Obtain new access tokens |
| **Lifetime** | Minutes to hours          | Days to weeks |
| **Format**   | JWT or opaque             | JWT or opaque |

Refresh tokens should be stored securely (e.g., in an HTTP-only cookie) and can be revoked server-side if compromised.

### Refresh Token Rotation

Each time the client uses a refresh token, the server can issue a new refresh token and **invalidate the old one**. This is called rotation.

Why does this matter? If an attacker steals a refresh token and the legitimate client also tries to use it, the server sees the old token being reused and can revoke the entire token family — cutting off both the attacker and the client, forcing a fresh login.

> **Note:** Revoking a refresh token does not immediately invalidate an access token that was already issued. The access token remains valid until it expires.

## Security Best Practices

A valid JWT proves that the token was issued by a trusted party and has passed the required validation checks. However, a bearer token does not prove that its current holder is the original user — anyone who obtains a valid bearer token can use it until it expires or is revoked.

| Practice | Reason |
| -------- | ------ |
| Always use HTTPS | Protects credentials and tokens in transit |
| Use short-lived access tokens | Limits the exposure window if a token is stolen |
| Use strong cryptographic keys | Prevents signature forgery |
| Explicitly allow trusted algorithms | Prevents algorithm confusion attacks |
| Validate required claims (`exp`, `iss`, `aud`) | Prevents expired or misdirected tokens from being accepted |
| Protect refresh tokens | Prevents unauthorized issuance of new access tokens |
| Never include secrets in unencrypted JWTs | JWT payloads are encoded, not encrypted — they are readable by anyone |
| Rate-limit login attempts | Reduces the effectiveness of brute-force attacks |
| Never log raw tokens | Prevents accidental credential exposure |
| Separate access and refresh token validation | Prevents one token type from being accepted in place of the other |
| Enforce authorization independently | A valid token does not automatically grant access to every resource |

---

[← Previous: API Keys](29_key_based_authentication.md) | [Next: Delegated Authentication and Authorization →](31_delegated_authentication_and_authorization.md)
