# 06. REST / HTTP

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>

## 1. REST
REST is an architectural style centered on resources, representations, standard HTTP semantics, stateless interactions, and uniform interfaces. A RESTful API exposes stable resource URLs and uses HTTP methods and status codes to communicate operations and outcomes. It is not a framework or a requirement to use JSON. Hypermedia and caching are also relevant constraints but are not mandatory for every practical API.
**Mechanism / trade-off:** Resource URI plus HTTP method plus representation is the common model.
**Depth:** Junior: resource style. Middle: stateless. Senior: Richardson maturity and contracts.
**Pitfalls / follow-up:** RPC-style `/createOrder` can use HTTP but is not strongly resource-oriented.

## 2. Stateless
In a stateless request, all information required to process it is supplied by the request or a central service, not implicit server session state. It improves horizontal scaling and retry behavior because any instance can handle a request. Server-side cache or data storage is allowed; conversational state is the concern.
**Mechanism / example:** A bearer token can carry signed claims or identify server-side token state. A server-side session stores state behind an opaque cookie identifier; it can be shared across instances with a session store. A self-contained JWT can avoid a session lookup on each request, but revocation, key rotation, claim freshness, expiry, issuer, and audience still require deliberate policy.
**Depth:** Junior: distinguish token and session. Middle: compare shared-session infrastructure with token validation. Senior: revocation, key rotation, claim scope, and failure modes.
**Pitfalls / follow-up:** JWT is not automatically safer or more scalable: long-lived or over-scoped claims are risky, and a distributed session store can scale. Stateless does not mean database or cache cannot retain business state.

## 3. Main REST methods
GET reads a representation, POST creates or performs a non-idempotent action, PUT replaces a known representation, PATCH partially updates, and DELETE removes or schedules removal. HEAD and OPTIONS expose metadata and capabilities. The method must match the resource semantics and status response. Safe and idempotent properties affect retries.
**Mechanism / trade-off:** GET/HEAD are safe reads; POST is neither inherently safe nor idempotent.
**Depth:** Junior: verbs. Middle: idempotency. Senior: ETags and conditional requests.
**Pitfalls / follow-up:** POST can be made idempotent with an explicit idempotency key.

## 4. PUT vs PATCH
PUT replaces the target representation according to its contract, while PATCH applies a partial change. PUT should send the complete representation in a replacement and usually be idempotent. PATCH semantics vary and require a clear format such as JSON Merge Patch or JSON Patch. The API should document whether omitted fields remain unchanged or reset.
**Mechanism / example:** PUT `/users/1` replaces fields; PATCH changes only supplied fields.
**Depth:** Junior: replacement versus partial. Middle: patch formats. Senior: concurrency.
**Pitfalls / follow-up:** PATCH without field semantics can accidentally clear or ignore values.

## 5. Idempotency
Idempotency means repeating the same operation produces the same server state and effect under an agreed interpretation. It enables safe retries and duplicates. It does not guarantee that the response is byte-for-byte identical or that side-effect logs remain unchanged. POST may add an idempotency key to become semantically idempotent.
**Mechanism / trade-off:** PUT/DELETE are normally repeatable; POST requires explicit keying.
**Depth:** Junior: repeated state. Middle: keys. Senior: distributed results.
**Pitfalls / follow-up:** Idempotency does not prevent all duplicate audit or notification records unless key handling is complete.

## 6. Idempotent methods
GET, HEAD, PUT, DELETE, and OPTIONS are generally idempotent, while POST is not inherently idempotent. GET and HEAD are also safe reads. PATCH can be idempotent if repeated operations produce the same result, but the contract must be defined. Method semantics guide retry behavior, not application implementation alone.
**Mechanism / example:** Repeating DELETE `/orders/1` remains in deleted state after the first success.
**Depth:** Junior: list. Middle: PATCH. Senior: conditional concurrency.
**Pitfalls / follow-up:** A server may implement a method with extra side effects that break standard semantics.

## 7. Why GET and DELETE idempotent
A repeated GET reads or calculates the same representation without changing server state in normal semantics. Repeated DELETE leaves the resource deleted after the first deletion, assuming a second request returns success or a stable not-found result. They can therefore be retried safely within error semantics. Both may still update access logs or caches.
**Mechanism / trade-off:** Idempotent state is the desired resource state, not no observable logging.
**Depth:** Junior: repeated no extra effect. Middle: status. Senior: compensation.
**Pitfalls / follow-up:** DELETE of a queue item or release of a slot may require an explicit operation key.

## 8. Is POST idempotent
POST is not inherently idempotent because a repeated request can create multiple resources or charges. It can become idempotent by assigning a unique idempotency key and storing key-to-result state. The server must return the same outcome for duplicate key reuse and reject mismatched payloads. Retries should carry the same key.
**Mechanism / example:** `Idempotency-Key: abc123` identifies a payment request across retries.
**Depth:** Junior: no. Middle: key. Senior: persistence and TTL.
**Pitfalls / follow-up:** A client key is insufficient if it is not enforced atomically or has no conflict validation.

## 9. HTTP status codes
2xx indicates success, 3xx redirects or caching behavior, 4xx indicates a client or authorization problem, and 5xx indicates server failure. A clear status should align with whether the client can retry or change the request. The response body can include code and correlation details. Status families are protocol semantics, not application-specific categories alone.
**Mechanism / example:** 201 created, 400 invalid, 401 unauthenticated, 403 forbidden, 409 conflict, 429 rate limit, 503 unavailable.
**Depth:** Junior: families. Middle: retry. Senior: API contract.
**Pitfalls / follow-up:** Returning 200 for every error makes clients and monitoring unreliable.

## 10. 401 vs 403
401 means authentication credentials are missing or invalid, while 403 means the request is authenticated but the principal lacks permission. A 401 response may include a challenge and should not reveal that a protected resource exists. 403 indicates a valid identity but denied authorization. The distinction should guide client login and permission flows.
**Mechanism / trade-off:** Missing token is 401; valid token without access is 403.
**Depth:** Junior: status. Middle: OAuth. Senior: policy evaluation.
**Pitfalls / follow-up:** 404 is sometimes used to hide protected resources, but it is a separate privacy policy.

## 11. RESTful API design
RESTful design uses stable resources, representations, standard methods, clear status codes, and stateless interactions. URLs should model resources rather than implementation actions. Payload schemas and error contracts should be documented. Versioning and content negotiation support evolution.
**Mechanism / trade-off:** Use `/orders/{id}` and HTTP methods rather than `/getOrderStatus`.
**Depth:** Junior: resources. Middle: validation. Senior: versioning.
**Pitfalls / follow-up:** REST style does not require hypermedia or HATEOAS for every API.

## 12. Name REST endpoints
Endpoint names should use nouns and stable hierarchy, with HTTP methods expressing actions. Plural resources improve consistency, and identifiers locate resources. Use `/orders/{id}/payments` for subresources rather than embedding verbs. Avoid implementation names and query parameters for hidden mutations.
**Mechanism / example:** GET `/customers/42/orders`.
**Depth:** Junior: nouns. Middle: hierarchy. Senior: API compatibility.
**Pitfalls / follow-up:** Deep nesting can expose access patterns rather than stable domain boundaries.

## 13. Verbs in URLs
URLs should avoid verbs for CRUD operations because method and status already express behavior. Action endpoints are justified for operations that do not map cleanly to resource update, such as cancel or approve. Document method, payload, idempotency, and authorization. Prefer a resource state transition or command endpoint that is explicit.
**Mechanism / trade-off:** PATCH state versus POST `/payments/{id}/capture` for a domain action.
**Depth:** Junior: avoid verbs. Middle: exceptions. Senior: domain contract.
**Pitfalls / follow-up:** Turning every RPC action into a POST resource with no semantics hides idempotency.

## 14. HATEOAS
HATEOAS includes hypermedia links or actions in responses to guide clients toward allowed next resources. It can decouple navigation from hard-coded URL patterns but requires clients to understand and consume links. It is useful for workflows and state machines. Many REST APIs omit it and rely on documented contracts.
**Mechanism / example:** A submitted order response links to cancel or payment resources if permitted.
**Depth:** Junior: links. Middle: workflow. Senior: capability discovery.
**Pitfalls / follow-up:** Links do not fix poor security or incompatible payload evolution.

## 15. API versioning
API versioning allows contract evolution while preserving existing clients. URI, header, and media-type approaches differ in discoverability and cache behavior. A version policy should define compatibility, deprecation, and sunset. Avoid a new version for additive backward-compatible fields.
**Mechanism / trade-off:** `/v1/orders` is visible; media types are more REST-native but less discoverable.
**Depth:** Junior: URI version. Middle: compatibility. Senior: migration and deprecation.
**Pitfalls / follow-up:** Supporting too many versions indefinitely increases operations and security risk.

## 16. Content-Type
`Content-Type` describes the media type of a request or response body. JSON, XML, form, and binary types require appropriate parsing and limits. It should match the actual payload and may include charset or vendor type parameters. A wrong type can cause rejection or incorrect deserialization.
**Mechanism / example:** `application/json` for JSON and `application/problem+json` for structured errors.
**Depth:** Junior: body format. Middle: vendor media. Senior: negotiation.
**Pitfalls / follow-up:** Declaring JSON while sending text does not guarantee valid parsing.

## 17. Accept
`Accept` tells the server which response representations the client can process. Servers can negotiate among vendor types, JSON, XML, or language variants. Unsupported representations should return 406 or a documented fallback policy. It is also useful for API versioning by media type.
**Mechanism / trade-off:** Client requests `application/vnd.app.order.v2+json` and server validates support.
**Depth:** Junior: response format. Middle: negotiation. Senior: fallback.
**Pitfalls / follow-up:** Accept negotiation should not hide unsupported or incompatible resource semantics.

<div align="right"><a href="../topic-index.md">⬅️ Back to Topic Index</a></div>
