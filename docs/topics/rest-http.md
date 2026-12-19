# REST and HTTP

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

## 1. What makes an API REST-style?

It uses resource identifiers, standard HTTP semantics, representations, stateless interactions, and hypermedia when appropriate.

## 2. What is statelessness?

Each request carries the information required to process it. Server-side session state is not used as an implicit request dependency.

**Authentication trade-off:** A session cookie usually carries an opaque identifier while server-side state is stored in a session store; this supports straightforward revocation but requires shared state or affinity across instances. A signed JWT carries claims that each service can validate without a session lookup, but revocation, claim freshness, key rotation, and short expiry need explicit handling. Choose based on deployment and security requirements, not a blanket claim that JWT is always preferable.

## Resource identifiers and query parameters

Use a path variable such as `/users/{id}` to identify a resource. Use query parameters such as `/users?page=2&status=active` for filtering, searching, sorting, or pagination of a collection. Validate and bound query values; do not treat a query parameter as authorization merely because it selects a resource.

## Consistent errors and API versions

Centralized exception handling should translate known validation, not-found, conflict, and unexpected failures into stable status codes and a consistent error body. Include a correlation identifier, but do not expose stack traces or secrets. API versions can be expressed in a URI, header, or media type; choose one policy, preserve backward compatibility where possible, and document deprecation rather than assuming one style is universally preferred.

## 3. What is an idempotent method?

Repeating the operation produces the same server state. `PUT` and `DELETE` are normally idempotent; `POST` is not inherently idempotent.

## 4. What is the difference between `PUT` and `PATCH`?

`PUT` replaces the target resource representation. `PATCH` applies a partial modification and should document merge semantics.

## 5. When should 401 be used versus 403?

`401` means authentication is missing or invalid. `403` means the authenticated principal lacks permission for the operation.

## 6. How should REST endpoints be named?

Use nouns and resource hierarchies, for example `/orders/{id}/payments`. Use HTTP methods for operations and avoid action verbs in ordinary CRUD URLs.

## 7. What is content negotiation?

The client requests a representation using `Accept`, while `Content-Type` describes the representation sent in a request or response.

## 8. How should API failures be represented?

Use appropriate status codes and a stable error body containing a machine-readable code, human-readable message, correlation ID, and optionally validation details.

**Follow-up:** Design a retry contract for `POST /payments` to avoid duplicate charges.

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
