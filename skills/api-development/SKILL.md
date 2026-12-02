---
description: Use when implementing, modifying, reviewing, testing, or
  documenting an HTTP API endpoint or API contract. Covers HTTP methods
  and status codes, headers, request and response contracts, validation,
  Problem Details, authentication, authorization, versioning,
  pagination, caching, idempotency, concurrency, security,
  observability, and OpenAPI. Use restful-api-design as well when the
  task involves resource modelling or REST architectural conformance.
name: api-development
---

# API Development

## 1. Skill name and scope

**Skill name:** API Development

This skill governs the engineering and implementation of reliable,
secure, maintainable HTTP APIs.

It applies when you are:

-   Creating a new endpoint or API service.
-   Modifying or refactoring an existing endpoint.
-   Reviewing API code, contracts, tests, or documentation.
-   Implementing authentication, authorization, validation, errors,
    pagination, caching, retries, or rate limits.
-   Generating or updating an OpenAPI description.

### Important distinction

An API that uses HTTP is not automatically RESTful.

This skill teaches correct HTTP API engineering. It does not, by itself,
establish that an API satisfies the REST architectural constraints. When
resource modelling, uniform interfaces, statelessness, hypermedia, or
REST conformance are in scope, also load **RESTful API Design**.

Do not label an API "fully RESTful" merely because it uses JSON, HTTP
verbs, or noun-like paths.

## 2. Purpose and when to use

The objective is to produce APIs whose contracts are predictable for
clients and whose implementations remain safe under concurrency,
failures, retries, hostile input, deployment changes, and production
load.

Prefer protocol semantics and established standards over framework
habits or personal conventions. Follow the repository's existing
architecture unless it is demonstrably unsafe or incompatible with the
requested change.

## 3. Instructions for the AI agent

Follow this workflow for every API task.

### Step 1 --- Inspect before changing

1.  Inspect the repository structure, package versions, routing
    conventions, middleware, error handling, authentication model,
    data-access layer, tests, and deployment configuration.
2.  Find the existing OpenAPI document or other published contract.
    Treat a published contract as a compatibility boundary.
3.  Identify whether the endpoint is public, partner-facing, internal,
    browser-facing, webhook-facing, or service-to-service.
4.  Identify the supported HTTP versions, framework version, runtime,
    and existing security controls.
5.  Reuse existing dependencies and patterns where sound. Do not add a
    framework, validation library, authentication scheme, or API
    envelope without a reason.
6.  Do not silently change a public contract, authorization policy,
    persistence model, or retry behavior.

If an important requirement is missing, state the assumption or ask one
focused question rather than inventing a contract.

### Step 2 --- Define the contract before implementation

For each operation, specify:

-   Method and target URI.
-   Purpose and resource/operation semantics.
-   Path, query, header, and body parameters.
-   Required and optional fields, types, bounds, formats, and defaults.
-   Authentication and authorization requirements.
-   Success status codes and response representations.
-   Error status codes and Problem Details types.
-   Relevant headers, including `Location`, `ETag`, `Cache-Control`,
    `Retry-After`, and `Link`.
-   Idempotency and concurrency behavior.
-   Pagination, filtering, sorting, and cache behavior.
-   Rate limits, payload limits, and timeouts.
-   Compatibility and deprecation expectations.

Update the OpenAPI contract when the repository uses OpenAPI. The
implementation and contract must agree.

### Step 3 --- Apply HTTP method semantics

Use method semantics intentionally. Do not select a method only because
a framework makes it convenient.

  -----------------------------------------------------------------------------------
  Method       Intended semantics               Safe?      Idempotent? Typical API
                                                                       use
  ------------ --------------------- ---------------- ---------------- --------------
  `GET`        Retrieve a                         Yes              Yes Read a
               representation                                          resource or
                                                                       collection

  `HEAD`       Same as GET, without               Yes              Yes Check metadata
               response content                                        or existence

  `POST`       Ask the target                      No   No, by default Create a
               resource to process                                     subordinate
               the enclosed content                                    resource or
               according to its                                        submit a
               semantics                                               command

  `PUT`        Create or replace the               No              Yes Replace a
               state of the target                                     resource at a
               resource                                                known URI

  `PATCH`      Apply a patch to the                No   Not guaranteed Partial
               target resource                                         modification

  `DELETE`     Remove the                          No              Yes Delete a
               association/current                                     resource
               representation of the                                   
               target resource                                         

  `OPTIONS`    Discover                           Yes              Yes Capability
               communication options                                   discovery and
                                                                       CORS preflight
  -----------------------------------------------------------------------------------

Important rules:

-   `GET` must not perform a user-requested state-changing operation. Do
    not implement `GET /orders/123?do=cancel`.
-   A `GET` request body has no generally defined semantics. Do not
    design APIs that depend on one.
-   `PUT` is replacement semantics, not an informal synonym for "update
    some fields".
-   `PATCH` needs a defined patch media type and documented processing
    rules. It is not automatically idempotent.
-   `DELETE` is idempotent in intended effect even if repeated responses
    differ (for example, first request returns 204 and a later one
    returns 404).
-   Do not automatically retry non-idempotent operations unless the
    application contract makes the retry safe.
-   Return `405 Method Not Allowed` when the method is understood but
    not supported for that target, and include `Allow` where
    appropriate.
-   Return `501 Not Implemented` when the server does not recognize or
    implement the method.

### Step 4 --- Choose status codes by meaning

Do not return `200 OK` for every outcome. The status code is part of the
API contract.

  -----------------------------------------------------------------------
  Situation                                            Recommended status
  ------------------------------ ----------------------------------------
  Successful read or operation                                   `200 OK`
  with a representation          

  Resource created                `201 Created`, normally with `Location`

  Request accepted for                                     `202 Accepted`
  asynchronous processing        

  Successful operation with no                           `204 No Content`
  response content               

  Conditional GET finds an                             `304 Not Modified`
  unchanged representation       

  Malformed request syntax or                           `400 Bad Request`
  invalid framing                

  Missing or invalid              `401 Unauthorized`, with an appropriate
  authentication credentials                 `WWW-Authenticate` challenge

  Authenticated caller lacks                              `403 Forbidden`
  permission                     

  Resource not found, or                                  `404 Not Found`
  intentionally concealed by     
  policy                         

  Method not supported for this    `405 Method Not Allowed`, with `Allow`
  target                         

  Request content type                       `415 Unsupported Media Type`
  unsupported                    

  No acceptable response                             `406 Not Acceptable`
  representation available       

  Request is syntactically valid              `422 Unprocessable Content`
  but its instructions cannot be 
  processed                      

  Conflict with current resource                           `409 Conflict`
  state or a business invariant  

  Conditional request                           `412 Precondition Failed`
  precondition failed            

  Server requires a conditional               `428 Precondition Required`
  request                        

  Rate limit exceeded              `429 Too Many Requests`, normally with
                                                `Retry-After` when useful

  Unexpected server failure                   `500 Internal Server Error`

  Temporary service                 `503 Service Unavailable`, optionally
  unavailability                                       with `Retry-After`
  -----------------------------------------------------------------------

Distinguish these cases:

-   `401` means valid authentication credentials are absent or invalid;
    it is not the normal response for an authenticated user who lacks
    permission.
-   `403` means the request is understood but refused. A system may
    intentionally use `404` to avoid disclosing whether a protected
    resource exists; apply one consistent security policy.
-   `400` is appropriate for malformed JSON, malformed parameters, or
    invalid request syntax.
-   `422` is appropriate when the request is syntactically valid but
    semantically invalid under the API's rules. Be consistent across the
    API.
-   `409` represents a conflict with current state or a domain
    invariant; `412` specifically represents a failed HTTP precondition
    such as `If-Match`.
-   `202` does not mean the operation has completed. Provide a way to
    inspect the operation's status if clients need to track it.

### Step 5 --- Design request and response representations

Use a documented, consistent representation format. JSON is common, but
HTTP does not require JSON.

Recommended practices:

-   Use `Content-Type` to describe the representation sent and `Accept`
    to express acceptable response media types.
-   Use explicit, stable field names and types. Do not expose ORM
    entities or database rows directly.
-   Define whether absent, `null`, empty string, and empty collection
    have different meanings.
-   Use a consistent timestamp format, normally RFC 3339 timestamps in
    UTC.
-   Represent money with an exact decimal strategy or integer minor
    units plus currency. Do not use binary floating-point for monetary
    calculations.
-   Keep identifiers stable and opaque where practical. Do not rely on
    sequential IDs being secret.
-   Define enum evolution and unknown-value behavior for clients.
-   Avoid redundant response envelopes unless they solve a real
    consistency or metadata problem.
-   Do not include secrets, password hashes, internal stack traces,
    database details, or fields the caller is not allowed to read.
-   Use explicit response DTOs and allowlisted writable fields. Never
    bind arbitrary request JSON directly to a persistence model.

Example:

``` http
POST /v1/orders HTTP/1.1
Content-Type: application/json
Accept: application/json
Authorization: Bearer <access-token>

{
  "customerId": "cus_42",
  "items": [
    { "productId": "prod_7", "quantity": 2 }
  ]
}
```

``` http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /v1/orders/ord_123
Cache-Control: no-store

{
  "id": "ord_123",
  "status": "pending",
  "customerId": "cus_42",
  "items": [
    { "productId": "prod_7", "quantity": 2 }
  ],
  "createdAt": "2026-12-02T10:15:30Z"
}
```

### Step 6 --- Validate every untrusted input

Validate at the API boundary, then enforce domain invariants in the
domain/service layer.

Validate all applicable input locations:

-   Path parameters.
-   Query parameters, including repeated parameters and numeric
    coercion.
-   Headers used by the application.
-   Request body and nested objects.
-   Uploaded files and metadata.
-   Webhook signatures and timestamps.

Validation guidance:

1.  Check type, requiredness, length, range, format, allowed values, and
    collection size.
2.  Parse query strings explicitly; HTTP query values arrive as strings.
3.  Use allowlists for writable properties, sort fields, filter fields,
    and requested expansions.
4.  Reject or deliberately handle unknown fields. Do not accidentally
    accept fields such as `isAdmin`, `tenantId`, `ownerId`, or `price`
    from an untrusted client.
5.  Set maximum body size, array length, string length, nesting depth,
    and query complexity.
6.  Normalize only where the domain defines normalization. Do not
    silently transform identifiers or security-sensitive values.
7.  Do not rely on client-side validation.
8.  Treat validation as separate from authorization. A valid `orderId`
    does not mean the caller may access that order.

Return a stable machine-readable error shape. Avoid leaking internal
validator messages if they reveal implementation details.

### Step 7 --- Use a consistent error contract

Use **Problem Details for HTTP APIs** from RFC 9457, normally with:

``` http
Content-Type: application/problem+json
```

Example:

``` json
{
  "type": "https://api.example.com/problems/validation-error",
  "title": "Request validation failed",
  "status": 422,
  "detail": "One or more fields are invalid.",
  "instance": "/v1/orders",
  "errors": [
    {
      "pointer": "/items/0/quantity",
      "code": "must_be_positive",
      "message": "Quantity must be greater than zero."
    }
  ]
}
```

The standard members are `type`, `title`, `status`, `detail`, and
`instance`. Additional members such as `errors`, `code`, or `traceId`
are application-defined extensions; document them.

Rules:

-   The HTTP status line is authoritative. Keep the Problem Details
    `status` member consistent with it.
-   Use stable problem `type` identifiers; clients should not parse
    human-readable `detail` strings to make decisions.
-   Do not expose stack traces, SQL errors, secrets, internal hostnames,
    or raw exception messages.
-   Log the detailed exception internally with a correlation/trace
    identifier.
-   Do not return `200` with `{ "success": false }` for a failed HTTP
    operation.
-   Map known domain errors deliberately. Do not turn every exception
    into `400`.
-   If response headers have already been sent, delegate to the
    framework's final error handler rather than trying to write a second
    response.

### Step 8 --- Separate authentication from authorization

**Authentication** establishes who or what is making the request.
**Authorization** determines what that authenticated principal may do to
a specific resource and its fields.

Authentication guidance:

-   Prefer a mature identity provider and established OAuth 2.0 / OpenID
    Connect libraries over custom token protocols.
-   Follow the current OAuth 2.0 Security Best Current Practice (RFC
    9700).
-   For browser-based authorization-code flows, use PKCE as
    required/recommended by the applicable client type and current
    guidance.
-   Validate token signature, allowed algorithms, issuer, audience,
    expiry, not-before, and key rotation when validating JWTs.
-   Treat opaque tokens and JWTs as bearer credentials unless a
    sender-constrained mechanism is used.
-   Do not put access tokens, API keys, or secrets in URLs.
-   Store secrets in a secret manager or protected environment
    configuration, not source control.
-   API keys are generally suitable for identifying an
    application/client or applying quotas; they are not automatically a
    sufficient user-authentication or authorization system.

Authorization guidance:

-   Deny by default.
-   Check permissions on every protected operation.
-   Enforce object-level authorization for every client-supplied object
    identifier.
-   Enforce property-level authorization for both reads and writes.
-   Enforce function-level authorization for privileged operations.
-   Scope database queries by tenant/owner/authorization context where
    possible; do not fetch arbitrary objects and assume the UI will hide
    them.
-   Do not trust `userId`, `tenantId`, `role`, `ownerId`, or permission
    claims supplied in the request body.
-   Re-check authorization for asynchronous jobs and background
    processing.
-   Use consistent `401`, `403`, and concealed-`404` behavior.

For cookie-based browser sessions, use `Secure`, `HttpOnly`, and an
appropriate `SameSite` policy, and implement CSRF protection for
state-changing requests where required. CORS is not authentication and
is not authorization.

### Step 9 --- Version and evolve the contract safely

Versioning is an API lifecycle policy, not a substitute for
compatibility.

1.  Prefer backward-compatible additive changes: adding optional fields,
    new resources, or new optional query parameters.
2.  Avoid changing field meaning, removing fields, tightening
    validation, changing defaults, or changing status/error behavior
    without assessing client impact.
3.  Decide and document a versioning strategy before a breaking release.
4.  Common strategies include URI path versioning (`/v1`), media-type
    versioning, and header-based versioning. None is mandated
    universally by REST or HTTP.
5.  Keep old versions operational for a published migration window when
    required by the product contract.
6.  Publish migration guidance, support dates, and replacement
    endpoints.
7.  Use the `Deprecation` response header (RFC 9745) when appropriate to
    signal deprecation, and `Sunset` (RFC 8594) when advertising an
    expected date after which a resource will become unresponsive.
8.  Do not remove a deprecated endpoint merely because a replacement
    exists.

### Step 10 --- Implement pagination, filtering, and sorting

Never return an unbounded collection by default.

-   Set a documented default page size and a hard maximum.
-   Use deterministic ordering with a unique tie-breaker, such as
    `(createdAt, id)`.
-   Use cursor/keyset pagination for large or frequently changing
    collections where offset pagination becomes expensive or unstable.
-   Treat cursors as opaque. Validate, scope, and, where appropriate,
    sign them so clients cannot alter internal cursor state.
-   Bind cursors to relevant filters, sort order, tenant, and
    authorization context.
-   Define behavior when the underlying collection changes during
    traversal.
-   Allowlist sortable and filterable fields; never interpolate
    arbitrary client strings into SQL.
-   Make expensive total counts optional or omit them when they are not
    operationally justified.
-   Return pagination links using the `Link` header (RFC 8288) or a
    documented response-body convention.

Example:

``` http
HTTP/1.1 200 OK
Content-Type: application/json
Link: </v1/orders?limit=20&cursor=eyJ...>; rel="next"

{
  "data": [
    { "id": "ord_101", "status": "paid" },
    { "id": "ord_102", "status": "pending" }
  ]
}
```

The cursor shown is illustrative. Real cursors should be opaque and must
not expose sensitive internal state.

### Step 11 --- Apply HTTP caching correctly

Caching is a correctness and privacy concern as well as a performance
feature.

-   Use `Cache-Control` deliberately. Understand the difference between
    `no-store` (do not store) and `no-cache` (stored responses must be
    successfully validated before reuse).
-   Use `private` for responses intended for a single user's private
    cache, and do not allow shared caches to reuse personalized data
    accidentally.
-   Use `public` only when shared caching is safe and intended.
-   Use `max-age` or `s-maxage` only when the freshness policy is
    understood.
-   Use `ETag` or `Last-Modified` validators for representations that
    can be revalidated.
-   Support `If-None-Match` / `If-Modified-Since` where appropriate;
    return `304 Not Modified` without a response body when the selected
    representation has not changed.
-   Use `Vary` when representation selection depends on request headers
    such as `Accept` or `Accept-Encoding`.
-   Be careful with authenticated responses. Shared-cache behavior with
    `Authorization` is constrained by RFC 9111; do not assume a CDN is
    safe by default.
-   Invalidate or revalidate related cached representations after
    writes.

### Step 12 --- Make retries and concurrent updates safe

#### HTTP idempotency

RFC 9110 defines safe methods and idempotent methods. `GET`, `HEAD`,
`OPTIONS`, `PUT`, and `DELETE` are idempotent by method semantics;
`POST` and `PATCH` are not guaranteed to be.

Idempotent means repeated identical requests have the same **intended
effect** as one request. It does not mean the response bytes or status
must be identical, nor does it forbid audit logging.

#### Application-level idempotency for POST/PATCH

For operations such as creating a payment, order, booking, or invoice:

1.  Define whether retries are supported.
2.  Require a unique client-generated key for operations where duplicate
    execution would be harmful.
3.  Scope the key by principal/tenant and operation; do not use a global
    key namespace.
4.  Store a request fingerprint, processing state, expiry, and the
    result needed to replay a completed response.
5.  Enforce uniqueness atomically in persistent storage. An in-memory
    map is not sufficient in a multi-instance deployment.
6.  On a matching completed retry, return a response consistent with the
    original operation.
7.  On the same key with a different payload, reject the request
    according to the documented contract.
8.  Define concurrent duplicate behavior, expiry/retention, failure
    recovery, and what happens if the original process crashes.
9.  Keep the business write and idempotency record consistent, ideally
    within the same transaction or through a carefully designed durable
    state machine.
10. Do not promise exactly-once execution across external systems unless
    the entire workflow actually guarantees it. Use outbox/inbox
    patterns and downstream idempotency where appropriate.

As of **2026-12-02**, `Idempotency-Key` is described by active IETF
Internet-Draft `draft-ietf-httpapi-idempotency-key-header-09`, not a
published RFC. Its syntax uses an HTTP Structured Field string (for
example, `Idempotency-Key: "..."`). Treat it as a draft and check its
status before claiming it is an Internet Standard. Existing providers
may have different established header conventions.

#### Optimistic concurrency

Use validators to prevent lost updates:

``` http
GET /v1/orders/ord_123
```

``` http
HTTP/1.1 200 OK
ETag: "order-v7"
```

The client updates conditionally:

``` http
PUT /v1/orders/ord_123
If-Match: "order-v7"
Content-Type: application/json
```

If the current representation has changed, return
`412 Precondition Failed`. If the API requires conditional updates and
the client omitted the precondition, `428 Precondition Required` may be
appropriate.

### Step 13 --- Secure and harden the API

Use a threat-model mindset. At minimum:

-   Enforce HTTPS in production and configure modern TLS at the edge.
-   Apply authentication, object-level, property-level, and
    function-level authorization.
-   Prevent injection with parameterized database queries and safe
    command execution.
-   Prevent mass assignment by mapping allowlisted DTOs to domain
    commands.
-   Defend against SSRF: validate destination hosts, schemes, DNS/IP
    resolution, redirects, and private/link-local address ranges for
    server-side fetch features.
-   Set body-size, upload-size, timeout, concurrency, and pagination
    limits.
-   Rate-limit expensive or abuse-prone operations and return `429`
    where appropriate.
-   Validate webhook signatures, timestamps, and replay windows.
-   Treat uploaded files and external API responses as untrusted.
-   Avoid leaking personal data, tokens, credentials, or payment data in
    logs and error responses.
-   Configure CORS with explicit origins when credentials are used;
    never combine credentialed requests with wildcard origin.
-   Protect cookie-authenticated state-changing requests against CSRF.
-   Keep dependencies patched and review security advisories.
-   Inventory public endpoints and remove obsolete/debug routes.
-   Apply security controls to background jobs and downstream service
    calls, not only the HTTP handler.

Use the OWASP API Security Top 10 as a review baseline, especially BOLA,
broken authentication, property-level authorization, unrestricted
resource consumption, SSRF, security misconfiguration, and unsafe
consumption of APIs.

### Step 14 --- Add observability and operational behavior

-   Emit structured logs with a request/trace identifier.
-   Record latency, request count, error rate, saturation, and
    dependency failures.
-   Use distributed tracing where the system spans multiple services.
-   Do not log authorization headers, cookies, passwords, secrets, or
    unnecessary personal data.
-   Apply timeouts to outbound calls and database operations.
-   Use bounded retries with backoff and jitter only when retry
    semantics permit them.
-   Avoid retry storms and unbounded queues.
-   Return `503` for temporary inability to serve requests when
    appropriate; use `Retry-After` when the client can act on it.
-   Make asynchronous operations observable through a durable operation
    resource or documented callback/event mechanism.

### Step 15 --- Test the contract and behavior

Create tests at multiple levels:

-   Unit tests for domain rules and validation mapping.
-   Integration tests for routing, persistence, transactions, and
    middleware.
-   Contract tests against the OpenAPI document.
-   Authorization tests for cross-user, cross-tenant, and property-level
    access.
-   Negative tests for malformed JSON, invalid content types, oversized
    bodies, invalid query parameters, and unsupported methods.
-   Concurrency tests for duplicate idempotency keys and simultaneous
    updates.
-   Cache tests for `ETag`, `304`, `Vary`, and private/shared cache
    behavior where relevant.
-   Pagination tests for stable ordering, cursor tampering, empty pages,
    and changing data.
-   Security tests for rate limits, injection, SSRF, CORS, CSRF, and
    sensitive-data exposure.
-   Backward-compatibility tests for public contracts.

Do not claim an API is production-ready merely because the happy-path
test passes.

## 4. Best practices and standards

Use the current published standards rather than outdated tutorials.

  ----------------------------------------------------------------------------------------
  Topic                               Primary reference
  ----------------------------------- ----------------------------------------------------
  HTTP semantics, methods, status     [RFC
  codes, fields                       9110](https://www.rfc-editor.org/rfc/rfc9110.html)

  HTTP caching                        [RFC
                                      9111](https://www.rfc-editor.org/rfc/rfc9111.html)

  HTTP/1.1 message syntax             [RFC
                                      9112](https://www.rfc-editor.org/rfc/rfc9112.html)

  Problem Details                     [RFC
                                      9457](https://www.rfc-editor.org/rfc/rfc9457.html)

  Web linking and `Link` header       [RFC
                                      8288](https://www.rfc-editor.org/rfc/rfc8288.html)

  Additional status codes, including  [RFC
  428 and 429                         6585](https://www.rfc-editor.org/rfc/rfc6585.html)

  OAuth 2.0 security best current     [RFC
  practice                            9700](https://www.rfc-editor.org/rfc/rfc9700.html)

  Deprecation response header         [RFC
                                      9745](https://www.rfc-editor.org/rfc/rfc9745.html)

  Sunset response header              [RFC
                                      8594](https://www.rfc-editor.org/rfc/rfc8594.html)

  JSON Patch                          [RFC
                                      6902](https://www.rfc-editor.org/rfc/rfc6902.html)

  JSON Merge Patch                    [RFC
                                      7396](https://www.rfc-editor.org/rfc/rfc7396.html)

  OpenAPI                             [OpenAPI Specification
                                      3.2.1](https://spec.openapis.org/oas/v3.2.1.html)

  API security risks                  [OWASP API Security Top 10
                                      (2023)](https://owasp.org/API-Security/)
  ----------------------------------------------------------------------------------------

Additional engineering standards:

-   Use BCP 14 requirement words (`MUST`, `SHOULD`, etc.) only with
    their standards-defined meaning.
-   Treat framework defaults as implementation details, not protocol
    standards.
-   Keep the API contract, generated clients, examples, and tests
    synchronized.
-   Document behavior that a client must rely on; do not make clients
    infer it from implementation details.

## 5. Code templates

The following example assumes **Express 5**, TypeScript, and Zod. Adapt
it to the framework and versions already used by the repository. It is a
focused template, not a complete authentication provider or database
implementation.

### 5.1 Problem Details error type and handler

``` ts
import type { ErrorRequestHandler } from "express";

type ProblemExtensions = Record<string, unknown>;

export class HttpProblem extends Error {
  constructor(
    readonly status: number,
    readonly type: string,
    readonly title: string,
    readonly detail?: string,
    readonly extensions: ProblemExtensions = {},
  ) {
    super(title);
    this.name = "HttpProblem";
  }
}

const reservedProblemMembers = new Set([
  "type",
  "title",
  "status",
  "detail",
  "instance",
]);

export const problemHandler: ErrorRequestHandler = (
  error,
  req,
  res,
  next,
) => {
  if (res.headersSent) {
    next(error);
    return;
  }

  const problem =
    error instanceof HttpProblem
      ? error
      : new HttpProblem(
          500,
          "about:blank",
          "Internal Server Error",
        );

  // Log the original exception internally. Do not expose it to the client.
  // Include your framework's request/trace ID if one is available.
  if (!(error instanceof HttpProblem)) {
    req.app.get("logger")?.error?.({ error }, "Unhandled API error");
  }

  const extensions = Object.fromEntries(
    Object.entries(problem.extensions).filter(
      ([key]) => !reservedProblemMembers.has(key),
    ),
  );

  const body: Record<string, unknown> = {
    type: problem.type,
    title: problem.title,
    status: problem.status,
    instance: req.originalUrl,
    ...(problem.detail ? { detail: problem.detail } : {}),
    ...extensions,
  };

  res
    .status(problem.status)
    .type("application/problem+json")
    .json(body);
};
```

Map framework parser errors (for example, malformed JSON or
payload-too-large errors) to deliberate `400` or `413` responses before
the generic `500` fallback. Do not blindly trust arbitrary `status`
properties on unknown exceptions.

### 5.2 Validated Express 5 endpoint

``` ts
import { Router } from "express";
import { z } from "zod";
import { HttpProblem } from "./http-problem.js";
import { requireAuth } from "./auth-middleware.js";
import { orderService } from "./order-service.js";

const router = Router();

const CreateOrderSchema = z
  .object({
    customerId: z.string().min(1).max(100),
    items: z
      .array(
        z
          .object({
            productId: z.string().min(1).max(100),
            quantity: z.number().int().positive().max(1000),
          })
          .strict(),
      )
      .min(1)
      .max(100),
  })
  .strict();

router.post("/v1/orders", requireAuth, async (req, res) => {
  const parsed = CreateOrderSchema.safeParse(req.body);

  if (!parsed.success) {
    throw new HttpProblem(
      422,
      "https://api.example.com/problems/validation-error",
      "Request validation failed",
      "One or more fields are invalid.",
      {
        errors: parsed.error.issues.map((issue) => ({
          path: issue.path,
          code: issue.code,
          message: issue.message,
        })),
      },
    );
  }

  // req.auth is application-specific and should be strongly typed.
  // The service must enforce customer/tenant ownership and business rules.
  const order = await orderService.createForActor(
    req.auth,
    parsed.data,
  );

  res
    .location(`/v1/orders/${encodeURIComponent(order.id)}`)
    .status(201)
    .json(order);
});

export default router;
```

Express 5 forwards rejected promises from async route handlers to error
middleware. If the repository uses Express 4, use its established async
wrapper or explicit `next(error)` handling; do not assume Express 5
behavior.

### 5.3 Minimal OpenAPI operation

Keep the API description aligned with actual behavior. This example uses
OpenAPI 3.2.1.

``` yaml
openapi: 3.2.1
info:
  title: Orders API
  version: 1.0.0

paths:
  /v1/orders:
    post:
      operationId: createOrder
      summary: Create an order
      security:
        - bearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              additionalProperties: false
              required: [customerId, items]
              properties:
                customerId:
                  type: string
                  minLength: 1
                items:
                  type: array
                  minItems: 1
                  items:
                    type: object
                    additionalProperties: false
                    required: [productId, quantity]
                    properties:
                      productId:
                        type: string
                      quantity:
                        type: integer
                        minimum: 1
      responses:
        "201":
          description: Order created
          headers:
            Location:
              description: URI of the created order
              schema:
                type: string
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Order"
        "401":
          description: Authentication required
        "422":
          description: Request validation failed
          content:
            application/problem+json:
              schema:
                $ref: "#/components/schemas/Problem"

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
  schemas:
    Order:
      type: object
      required: [id, status]
      properties:
        id:
          type: string
        status:
          type: string
    Problem:
      type: object
      required: [type, title, status]
      properties:
        type:
          type: string
          format: uri-reference
        title:
          type: string
        status:
          type: integer
        detail:
          type: string
        instance:
          type: string
```

## 6. Real-world examples

### Example A --- Duplicate payment after a client timeout

**Incorrect:** The client sends `POST /payments`; the request times out;
the client retries; the server charges the customer twice.

**Correct:** Require an idempotency key for payment creation, atomically
persist the key and request fingerprint with the payment workflow, and
replay the completed result for a matching retry. Reject reuse with a
different payload. Document retention and concurrent-request behavior.

### Example B --- Insecure object lookup

**Incorrect:**

``` ts
const order = await db.order.findUnique({
  where: { id: req.params.orderId },
});
res.json(order);
```

This can expose another tenant's order if the ID is guessed or obtained.

**Correct:** Scope the lookup to the authenticated actor's authorized
tenant/owner, or perform a separate explicit object-level authorization
check before returning or changing the object.

### Example C --- Lost update

**Incorrect:** Two clients read version 7. Both submit unconditional
updates. The second silently overwrites the first.

**Correct:** Return an `ETag`, require `If-Match` for the update, and
return `412 Precondition Failed` when the validator no longer matches.

### Example D --- Unbounded collection

**Incorrect:** `GET /v1/orders` loads every order into memory and
returns the entire table.

**Correct:** Apply a default and maximum page size, stable ordering, an
opaque cursor, tenant scoping, and a `next` link.

## 7. Anti-patterns and corrections

  ------------------------------------------------------------------------
  Anti-pattern             Why it is wrong         Correct approach
  ------------------------ ----------------------- -----------------------
  Every response is        Clients cannot use HTTP Return a status that
  `200 OK`                 semantics reliably      describes the outcome

  `GET /orders/1/delete`   Violates safe-method    Use `DELETE` or a
                           expectations and can be state-transition
                           triggered by            resource
                           crawlers/prefetchers    

  `POST` for every         Loses method semantics, Select the method by
  operation                cacheability, and retry intended semantics
                           clarity                 

  Return `401` for every   Confuses authentication Use `401` for
  permission failure       with authorization      missing/invalid
                                                   credentials; `403` or a
                                                   deliberate concealed
                                                   `404` for access denial

  Return raw exception/SQL Leaks internals and     Map to Problem Details;
  details                  sensitive information   log details privately

  Trust `ownerId` or       Enables privilege       Derive identity from
  `role` from the body     escalation and mass     authenticated context;
                           assignment              allowlist writable
                                                   fields

  Check only that an ID    Enables BOLA/IDOR       Authorize every object
  exists                                           operation

  Use offset pagination    Can become slow and     Prefer deterministic
  for every large feed     unstable as data        cursor/keyset
                           changes                 pagination where
                                                   appropriate

  Cache authenticated      Can leak one user's     Use explicit
  responses publicly by    data to another         private/shared cache
  default                                          policy and correct
                                                   `Vary` behavior

  Retry all failed POST    Can duplicate side      Use idempotency or
  requests                 effects                 prove that retry is
                                                   safe

  Use `no-cache` to mean   It means revalidate     Use `no-store` when
  "do not store"           before reuse            storage is prohibited

  Put tokens in query      URLs leak through logs, Use the Authorization
  strings                  history, analytics, and header or secure
                           referrers               cookies

  Use CORS as access       Non-browser clients are Enforce authorization
  control                  not constrained by      on the server
                           browser CORS            
                           enforcement             

  Generate docs after      Contract drift makes    Validate
  implementation and never clients unreliable      implementation,
  validate them                                    examples, tests, and
                                                   OpenAPI together
  ------------------------------------------------------------------------

## 8. Validation checklist

Before declaring an API task complete, verify all applicable items.

### Contract and HTTP

-   [ ] Method semantics are correct.
-   [ ] Success and error status codes are intentional.
-   [ ] `Location`, `Allow`, `WWW-Authenticate`, `ETag`,
    `Cache-Control`, `Retry-After`, and `Link` are used where
    appropriate.
-   [ ] Content types and content negotiation are documented.
-   [ ] No state-changing action is exposed through `GET` or `HEAD`.
-   [ ] The OpenAPI document matches the implementation.

### Input and output

-   [ ] Path, query, header, body, and file inputs are validated.
-   [ ] Limits exist for body size, collections, strings, uploads, and
    expensive queries.
-   [ ] Writable fields are allowlisted.
-   [ ] Response DTOs do not expose internal or unauthorized fields.
-   [ ] Error responses use a consistent Problem Details contract.

### Identity and security

-   [ ] Authentication is verified using a supported mechanism.
-   [ ] Object-, property-, and function-level authorization are
    enforced.
-   [ ] Tenant boundaries are tested.
-   [ ] Secrets and personal data are not leaked in URLs, logs, or
    errors.
-   [ ] Rate limiting, timeouts, CORS, CSRF, SSRF, and upload controls
    are addressed where relevant.

### Reliability and operations

-   [ ] Retry behavior is safe and documented.
-   [ ] Idempotency is implemented for high-risk retryable operations
    where needed.
-   [ ] Concurrent updates cannot silently overwrite one another where
    correctness requires a precondition.
-   [ ] Pagination is bounded and deterministic.
-   [ ] Cache behavior is correct for public and personalized
    representations.
-   [ ] Logs, metrics, and traces support diagnosis without leaking
    secrets.
-   [ ] Unit, integration, contract, authorization, negative, and
    concurrency tests pass.
-   [ ] Breaking changes and deprecations follow the project's lifecycle
    policy.

## 9. Related skills and resources

### Related skill

-   **RESTful API Design** --- load when deciding what the resources
    are, how they relate, whether the interface is uniform, and whether
    the architecture satisfies REST constraints.

### Standards and authoritative references

-   [RFC 9110 --- HTTP
    Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
-   [RFC 9111 --- HTTP
    Caching](https://www.rfc-editor.org/rfc/rfc9111.html)
-   [RFC 9457 --- Problem Details for HTTP
    APIs](https://www.rfc-editor.org/rfc/rfc9457.html)
-   [RFC 8288 --- Web
    Linking](https://www.rfc-editor.org/rfc/rfc8288.html)
-   [RFC 6585 --- Additional HTTP Status
    Codes](https://www.rfc-editor.org/rfc/rfc6585.html)
-   [RFC 9700 --- OAuth 2.0 Security Best Current
    Practice](https://www.rfc-editor.org/rfc/rfc9700.html)
-   [RFC 9745 --- Deprecation HTTP Response
    Header](https://www.rfc-editor.org/rfc/rfc9745.html)
-   [RFC 8594 --- Sunset HTTP
    Header](https://www.rfc-editor.org/rfc/rfc8594.html)
-   [RFC 6902 --- JSON
    Patch](https://www.rfc-editor.org/rfc/rfc6902.html)
-   [RFC 7396 --- JSON Merge
    Patch](https://www.rfc-editor.org/rfc/rfc7396.html)
-   [OpenAPI Specification
    3.2.1](https://spec.openapis.org/oas/v3.2.1.html)
-   [OWASP API Security Top 10](https://owasp.org/API-Security/)

**Standards currency note:** References and version claims in this skill
were checked on 2026-12-02. In particular, the Idempotency-Key document
is an active IETF Internet-Draft, not a published RFC, as of that date.
Re-check evolving drafts before using them as normative requirements.
