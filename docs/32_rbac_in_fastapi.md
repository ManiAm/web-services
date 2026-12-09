# RBAC in FastAPI

The [Authentication and Authorization](28_authentication_and_authorization.md#authorization) chapter introduced several authorization models. This chapter implements the most common one — **Role-Based Access Control (RBAC)** — in FastAPI. In RBAC, each user is assigned one or more roles (such as `admin`, `analyst`, or `viewer`), and each role determines which operations the user can perform. For simplicity, this chapter assumes a single role per user.

FastAPI's dependency injection system makes it straightforward to enforce role-based access. In this chapter, we implement JWT-based RBAC using three steps:

1. Include the user's role in the JWT when issuing the token.
2. Extract the role from the JWT on each request.
3. Check whether that role is allowed to access the endpoint.

## Adding Roles to the JWT

When issuing a JWT at login, include the user's role in the token's claims. The server determines the user's role from a trusted source — such as a user database — after authenticating the user. The role must never be taken from client-supplied input, as that would allow users to assign themselves elevated privileges.

```python
def create_access_token(username: str, role: str) -> str:
    payload = {"sub": username, "role": role}
    expire = datetime.now(timezone.utc) + timedelta(minutes=30)
    payload.update({"exp": expire})
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)
```

The `role` claim is a custom, application-specific claim — the JWT standard does not define it. Applications commonly include it to carry authorization information alongside the user's identity.

> **Note:** [RFC 9068](https://datatracker.ietf.org/doc/html/rfc9068) defines a plural `roles` claim for OAuth 2.0 JWT access tokens. Using the singular `role` claim in your own application is valid — just be aware of the distinction if you work with OAuth 2.0 access tokens that follow that specification.

## Extracting the Role

Extend the `get_current_user` dependency from the [Token-Based Authentication](30_token_based_authentication.md) chapter to also return the user's role:

```python
from pydantic import BaseModel

class CurrentUser(BaseModel):
    username: str
    role: str

def get_current_user(token: str = Depends(oauth2_scheme)) -> CurrentUser:
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Invalid token",
        headers={"WWW-Authenticate": "Bearer"},
    )
    try:
        payload = verify_access_token(token)
        username = payload.get("sub")
        role = payload.get("role")
        if not isinstance(username, str) or not username:
            raise credentials_exception
        if not isinstance(role, str) or not role:
            raise credentials_exception
        return CurrentUser(username=username, role=role)
    except InvalidTokenError:
        raise credentials_exception
```

This dependency decodes the JWT, extracts the `username` and `role`, and returns them as a `CurrentUser` object. If the token is missing, invalid, or lacks the expected claims, it returns a `401 Unauthorized` response with a `WWW-Authenticate` header, as [required by the HTTP specification](https://datatracker.ietf.org/doc/html/rfc6750#section-3) for bearer token authentication.

## Requiring a Role

Create a reusable dependency that checks whether the current user has one of the allowed roles:

```python
from fastapi import Depends, HTTPException, status

def require_role(*allowed_roles: str):
    def role_checker(current_user: CurrentUser = Depends(get_current_user)):
        if current_user.role not in allowed_roles:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail="Insufficient permissions",
            )
        return current_user
    return role_checker
```

`require_role` is a **dependency factory** — a function that returns a dependency. Calling `require_role("admin")` creates a new dependency that first resolves `get_current_user` (authenticating the request) and then verifies the user's role. If the role is not in the allowed list, it returns a `403 Forbidden` response.

## Using It in Endpoints

Apply the dependency to individual endpoints to control access:

```python
@app.get("/admin/users")
def list_users(user: CurrentUser = Depends(require_role("admin"))):
    return {"message": f"{user.username} (admin) can see all users"}

@app.get("/reports")
def view_reports(user: CurrentUser = Depends(require_role("admin", "analyst"))):
    return {"message": f"{user.username} can view reports"}

@app.get("/profile")
def get_profile(user: CurrentUser = Depends(get_current_user)):
    return {"username": user.username, "role": user.role}
```

Each endpoint enforces a different level of access:

- `/admin/users` — restricted to users with the `admin` role.
- `/reports` — accessible to users with either the `admin` or `analyst` role.
- `/profile` — accessible to any authenticated user, regardless of role.

If a user with the `viewer` role tries to access `/admin/users`, they receive a `403 Forbidden` response:

```json
{"detail": "Insufficient permissions"}
```

For more on the distinction between `401` and `403`, see [401 vs. 403](28_authentication_and_authorization.md#401-vs-403).

## Role Changes and Token Expiration

When roles are embedded in a JWT, they represent the user's role at the time the token was issued. If the role changes afterward, previously issued tokens do not automatically reflect that change — they continue to carry the old role until they expire.

Common approaches to address this limitation include:

- **Short-lived access tokens** — limit how long outdated permissions remain effective.
- **Token revocation** — invalidate previously issued tokens when permissions change.
- **Server-side role lookup** — retrieve the user's current role from a database or cache on each request, using the JWT only for identity.

JWT-based RBAC reduces database lookups but introduces a trade-off between stateless authorization and immediate permission updates.

---

[← Previous: Delegated Authentication and Authorization](31_delegated_authentication_and_authorization.md) | [Next: API Testing →](33_api_testing.md)
