# REST and HTTP

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

## 1. What makes an API REST-style?

It uses resource identifiers, standard HTTP semantics, representations, stateless interactions, and hypermedia when appropriate.

## 2. What is statelessness?

Each request carries the information required to process it. Server-side session state is not used as an implicit request dependency.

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
