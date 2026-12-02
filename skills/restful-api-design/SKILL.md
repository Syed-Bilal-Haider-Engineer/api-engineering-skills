---
description: Use when modelling API resources, designing URI spaces and
  representations, selecting HTTP interactions, assessing REST
  conformance, or reviewing client-server, statelessness, caching,
  uniform-interface, layered-system, and hypermedia decisions. Pair with
  api-development when implementing the resulting HTTP API.
name: restful-api-design
---

# RESTful API Design

## 1. Skill name and scope

**Skill name:** RESTful API Design

This skill governs the architectural design of APIs that claim to follow
the Representational State Transfer (REST) architectural style.

It applies when you are:

-   Modelling domain concepts as Web resources.
-   Designing collection, item, relationship, and process URIs.
-   Choosing how clients navigate and manipulate resources.
-   Evaluating whether an existing HTTP API is genuinely RESTful or
    merely REST-inspired.
-   Designing representations, links, media types, and state
    transitions.
-   Reviewing client-server separation, statelessness, caching, uniform
    interfaces, and layered architecture.

### Core distinction: HTTP API versus RESTful API

-   **HTTP** is a protocol with defined methods, status codes, fields,
    and message semantics.
-   **REST** is an architectural style for distributed hypermedia
    systems, defined by a set of architectural constraints.
-   A **RESTful HTTP API** uses HTTP while also respecting the relevant
    REST constraints.
-   An API can use HTTP correctly without satisfying all REST
    constraints. Describe such an API accurately as an HTTP API,
    REST-like, or REST-inspired rather than claiming full REST
    conformance.

REST is not synonymous with JSON, CRUD, noun-only URLs, or "using
GET/POST/PUT/DELETE".

## 2. Purpose and when to use

The purpose of REST is to create a scalable, evolvable distributed
system through separation of concerns, a uniform interface, stateless
communication, cacheability, and intermediary-friendly interactions.

Use this skill before implementation when the resource model or
interaction model is still being decided. Use it during reviews to
distinguish architectural properties from coding conventions.

If the task only asks for implementation details such as Zod validation,
Express middleware, OAuth, or database access, use **API Development**.
If it asks both what the API should mean and how to implement it, use
both skills.

## 3. Instructions for the AI agent

### Step 1 --- Establish the architectural goal

Before designing routes:

1.  Identify the clients and their responsibilities.
2.  Identify the domain concepts and business processes.
3.  Identify which concepts need stable identities and can be
    represented as resources.
4.  Determine whether REST is appropriate for the interaction pattern.
5.  Inspect existing public URIs, representations, media types, and
    client dependencies.
6.  Do not redesign a stable public API merely to make its paths look
    more REST-like.

REST is a choice of architectural style. For tightly coupled internal
procedure calls, streaming, complex graph queries, or high-performance
binary RPC, compare REST with alternatives such as gRPC, GraphQL, or
messaging rather than forcing every interaction into REST.

### Step 2 --- Model resources, not database tables

A **resource** is a conceptual target identified by a URI. It is not
necessarily a database row, ORM entity, file, or service method.

For each domain concept, decide:

-   What does the resource represent?
-   Does it have a stable identifier?
-   Is it an individual resource, collection, relationship, or process
    resource?
-   What representations can be returned?
-   Which state transitions are allowed?
-   Which actor is allowed to discover or manipulate it?
-   What is the resource's lifecycle?

Example domain model:

  ----------------------------------------------------------------------------------------
  Domain concept                      Possible resource
  ----------------------------------- ----------------------------------------------------
  A customer                          `/customers/{customerId}`

  All orders visible to a client      `/orders`

  One order                           `/orders/{orderId}`

  Items belonging to an order         `/orders/{orderId}/items`

  A payment                           `/payments/{paymentId}`

  A cancellation request              `/orders/{orderId}/cancellations/{cancellationId}`
  ----------------------------------------------------------------------------------------

Do not create a resource for every internal class. Model concepts that
clients need to identify, inspect, relate, or manipulate.

### Step 3 --- Design a stable URI space

Use URIs to identify resources. Keep identifiers stable and independent
of implementation details.

Common conventions:

-   Use readable, consistent path segments, commonly lowercase and
    plural collection names.
-   Use path segments to identify a resource or a scoped collection.
-   Use query parameters for filtering, sorting, pagination, and
    optional selection.
-   Keep URI structure shallow. Prefer a canonical URI for a resource
    instead of duplicating it under many parent paths.
-   Use stable identifiers, not mutable display names.
-   Percent-encode data according to URI rules; do not concatenate
    untrusted strings into a URI.
-   Treat path casing consistently. URI scheme and host are
    case-insensitive, while path components are generally
    case-sensitive.
-   Avoid leaking internal database structure, filesystem paths, or
    private implementation names.

Examples:

``` http
GET /v1/orders
GET /v1/orders/ord_123
GET /v1/orders?status=pending&limit=20
GET /v1/customers/cus_42/orders
```

The use of lowercase names, plural collections, and `/v1` is a
convention, not a REST requirement.

Do not use action-oriented paths as the default interface:

``` http
GET  /getOrders
POST /createOrder
POST /deleteOrder/ord_123
```

Prefer resource-oriented interactions:

``` http
GET    /orders
POST   /orders
GET    /orders/ord_123
PUT    /orders/ord_123
PATCH  /orders/ord_123
DELETE /orders/ord_123
```

A business process that is not naturally a simple field update can be
modelled as a process or subordinate resource. For example, creating a
cancellation request can be:

``` http
POST /orders/ord_123/cancellations
```

This creates or submits a cancellation resource; it is more explicit
than pretending that a state-changing operation is a read.

### Step 4 --- Apply the REST architectural constraints

REST is defined by constraints, not by a list of URL naming rules.

#### 4.1 Client-server

Separate the user interface/client concerns from data storage and
server-side business concerns.

Why it matters:

-   Clients and servers can evolve independently.
-   Multiple clients can use the same service.
-   The server can change its internal implementation without requiring
    every client to change.

Design consequences:

-   Keep presentation logic out of the service's resource model.
-   Do not make the server depend on a particular frontend framework.
-   Define a stable interface between client and server.

#### 4.2 Statelessness

Each request must contain the information needed for the server to
understand and process it. The server must not depend on stored
client-session context from a previous request to interpret the next
request.

Why it matters:

-   Requests can be routed to different server instances.
-   Failures and horizontal scaling are easier to manage.
-   Intermediaries can handle requests without reproducing hidden
    session state.

Important clarification:

-   Statelessness does **not** mean the server stores no data.
-   The server absolutely can store resource state, orders, users,
    transactions, and workflow state.
-   It means the server does not rely on hidden conversational/session
    context to understand a client's next request.
-   Authentication context should be supplied on each request, for
    example through a bearer token or a session cookie. A cookie may
    identify a server-side session; if the architecture relies on that
    stored client-session context, describe the trade-off honestly
    rather than calling it strictly stateless.

Do not require a client to call endpoint A before endpoint B merely
because the server remembers an undocumented step from A.

#### 4.3 Cache

Responses must communicate whether and how they can be cached.

Why it matters:

-   Caching reduces latency, bandwidth, and origin-server load.
-   Intermediaries can serve reusable representations.
-   Correct validators reduce unnecessary data transfer.

Design consequences:

-   Define cache policy for each class of representation.
-   Use `Cache-Control`, `ETag`, `Last-Modified`, `Vary`, and
    conditional requests where appropriate.
-   Distinguish public, private, and non-storable data.
-   Do not cache personalized or sensitive representations in shared
    caches without a deliberately safe policy.

Caching is not simply "put Redis in front of the database". HTTP cache
semantics must be visible to HTTP clients and intermediaries.

#### 4.4 Uniform interface

The uniform interface is the central REST constraint. In Fielding's
formulation, it has four parts:

1.  **Identification of resources:** resources are identified by URIs.
2.  **Manipulation of resources through representations:** clients send
    representations or instructions that cause resource state to change.
3.  **Self-descriptive messages:** messages carry enough metadata and
    semantics to be understood, including method, status, headers, and
    media type.
4.  **Hypermedia as the engine of application state (HATEOAS):** clients
    discover available next actions through hypermedia controls provided
    by the server.

Why it matters:

-   A general interface reduces coupling between client and server.
-   Clients rely on shared protocol and media-type semantics rather than
    private implementation knowledge.
-   The server can evolve navigation and available transitions without
    requiring every client to hardcode every URI.

Do not reduce "uniform interface" to "all endpoints use the same JSON
envelope".

#### 4.5 Layered system

A client should not need to know whether it is communicating directly
with the origin server or through intermediaries such as proxies,
gateways, or caches.

Why it matters:

-   Intermediaries can add security, caching, routing, load balancing,
    monitoring, and protocol translation.
-   Components can be deployed and scaled independently.
-   The architecture can evolve without exposing every internal layer to
    clients.

Design consequences:

-   Do not rely on a direct connection to the origin server.
-   Use standard HTTP metadata and avoid hidden connection-specific
    assumptions.
-   Ensure authentication, forwarding, caching, and tracing behavior is
    well-defined across layers.
-   Do not assume a gateway is required; the constraint permits layers
    but does not mandate a specific product.

#### 4.6 Code on Demand (optional)

A server may extend client functionality by transferring executable
code. This is the only optional REST constraint.

It is common in browser-based Web experiences, but many JSON APIs do not
use it. Do not invent executable-code delivery merely to claim REST
conformance.

### Step 5 --- Design representations, not internal objects

A resource can have one or more representations. A representation
communicates a view of resource state in a particular media type.

For each representation:

-   Define its media type and schema.
-   Separate externally meaningful fields from internal storage fields.
-   Define how clients interpret dates, numbers, enums, identifiers, and
    links.
-   Use `Content-Type` to identify the representation sent.
-   Use `Accept` when clients can negotiate among supported
    representations.
-   Return `406 Not Acceptable` when the server cannot provide an
    acceptable representation, where negotiation is implemented.
-   Return `415 Unsupported Media Type` when the request
    representation's media type is unsupported.
-   Use versioned or profile-specific media types only when their
    semantics are clearly documented.

JSON is a representation format, not a REST constraint. REST can use
HTML, XML, JSON, or another media type.

### Step 6 --- Use HTTP methods according to their defined semantics

When binding REST interactions to HTTP, follow HTTP semantics from RFC
9110.

  --------------------------------------------------------------------------------------
  Method          Design meaning                               Safe           Idempotent
  --------------- ---------------------------- -------------------- --------------------
  `GET`           Retrieve a representation of                  Yes                  Yes
                  the target resource                               

  `HEAD`          Retrieve GET-like metadata                    Yes                  Yes
                  without response content                          

  `POST`          Ask the target resource to                     No       No, by default
                  process the submitted                             
                  representation                                    

  `PUT`           Create or replace the state                    No                  Yes
                  of the target resource                            

  `PATCH`         Apply a defined patch to the                   No       Not guaranteed
                  target resource                                   

  `DELETE`        Remove the target resource's                   No                  Yes
                  current                                           
                  association/representation                        

  `OPTIONS`       Discover communication                        Yes                  Yes
                  options                                           
  --------------------------------------------------------------------------------------

Design rules:

-   Never use `GET` for an action that changes business state.
-   Use `POST` to create subordinate resources or submit a
    command/process to a target resource.
-   Use `PUT` when the client supplies the intended complete state of
    the target resource.
-   Use `PATCH` only with defined patch semantics, such as JSON Patch
    (RFC 6902) or JSON Merge Patch (RFC 7396), or a documented
    application-specific format.
-   Use `DELETE` for resource deletion/removal semantics.
-   Remember that idempotence concerns the intended effect, not
    identical response bodies or status codes.
-   Do not assume `PATCH` is idempotent. Its behavior depends on the
    patch document and application semantics.
-   Do not invent method semantics such as `GET` meaning "run a search
    that also creates a record".

### Step 7 --- Model state transitions explicitly

REST is not limited to basic CRUD. Real domains contain workflows,
approvals, payments, reservations, cancellations, and other transitions.

Represent meaningful business concepts as resources when doing so
clarifies the contract.

Example --- cancellation:

**RPC-style design:**

``` http
POST /orders/ord_123/cancel
```

This may be acceptable as an application-specific HTTP command, but it
is not a strong resource model by itself.

**Resource-oriented design:**

``` http
POST /orders/ord_123/cancellations
```

The server creates a cancellation request resource:

``` http
HTTP/1.1 201 Created
Location: /orders/ord_123/cancellations/can_456
Content-Type: application/json

{
  "id": "can_456",
  "orderId": "ord_123",
  "status": "requested"
}
```

The cancellation can then be inspected:

``` http
GET /orders/ord_123/cancellations/can_456
```

This approach is useful when the transition has its own identity,
lifecycle, authorization, audit trail, or asynchronous processing.

Do not create artificial resources for every trivial action. Choose a
model that reflects the domain and gives clients a stable contract.

### Step 8 --- Design hypermedia and HATEOAS deliberately

HATEOAS means that the server supplies hypermedia controls that allow a
client to discover relevant next steps from the current representation
or response.

A client should not need to hardcode every possible state transition URI
if the API claims to implement the hypermedia constraint.

Example representation:

``` json
{
  "id": "ord_123",
  "status": "pending",
  "total": {
    "amountMinor": 2599,
    "currency": "EUR"
  },
  "_links": {
    "self": {
      "href": "/v1/orders/ord_123"
    },
    "customer": {
      "href": "/v1/customers/cus_42"
    },
    "https://api.example.com/rels/cancellations": {
      "href": "/v1/orders/ord_123/cancellations"
    }
  }
}
```

This example shows links, but a production hypermedia contract must also
define:

-   The media type or profile that gives the link structure meaning.
-   The semantics of each relation type.
-   How clients discover available actions.
-   How an action is submitted, including method, input media type, and
    required fields.
-   How controls change as resource state and authorization change.

A generic `_links` JSON property is not automatically a standardized
hypermedia format. Use a defined media type/format or document a stable
application-specific one. Formats such as HAL, Siren, or HTML forms
offer different affordance models; select one deliberately.

For action affordances, a format such as Siren can express an action's
name, method, target, media type, and fields. Do not invent undocumented
fields and then claim that they are universally understood by clients.

Use registered link relation types where applicable. RFC 8288 defines
the Web Linking model and the HTTP `Link` header. Custom relation types
can be expressed as extension relation URIs.

### Step 9 --- Distinguish hypermedia from out-of-band API documentation

OpenAPI is valuable for describing paths, operations, schemas, security
requirements, and responses. It is generally an out-of-band interface
description.

HATEOAS is runtime, in-band discovery through representations and
hypermedia controls.

They solve related but different problems:

-   OpenAPI tells developers and tooling what an API supports.
-   Hypermedia tells a client, at runtime, which related resources and
    transitions are available from the current state.

An API can use OpenAPI and still implement HATEOAS. An OpenAPI file
alone does not make an API hypermedia-driven.

### Step 10 --- Design cacheable, self-descriptive responses

A response should communicate its semantics through the status code,
headers, and representation.

Use:

-   `Content-Type` for the representation media type.
-   `Cache-Control` for storage and reuse policy.
-   `ETag` and/or `Last-Modified` for validators.
-   `Vary` when representation selection depends on request fields.
-   `Link` for typed relationships where suitable.
-   `Location` to identify a newly created resource or another relevant
    target.

For example, a cacheable public product representation might use:

``` http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: public, max-age=60
ETag: "product-42-v3"
Vary: Accept
```

A personalized account representation should have a different,
privacy-aware cache policy. Do not copy the public example blindly.

### Step 11 --- Account for intermediaries and deployment layers

A RESTful architecture should remain understandable when requests pass
through:

-   Reverse proxies.
-   API gateways.
-   Load balancers.
-   HTTP caches/CDNs.
-   Authentication proxies.
-   Observability and policy-enforcement layers.

Do not make the client depend on hidden server topology. Use correct
forwarding and tracing practices, and ensure that intermediaries do not
accidentally cache private data or strip required metadata.

Intermediaries are part of the architectural opportunity of the Web, not
just infrastructure that happens to exist.

### Step 12 --- Evaluate the design honestly

Use this classification during reviews:

-   **HTTP API:** uses HTTP to expose operations/resources.
-   **REST-inspired API:** uses resource-oriented paths and some HTTP
    semantics, but does not satisfy all REST constraints.
-   **RESTful API:** designed to satisfy the REST constraints, including
    the uniform interface and hypermedia constraint.

The Richardson Maturity Model is a useful diagnostic heuristic for
discussing resources, HTTP verbs, and hypermedia. It is not the
definition of REST and is not a substitute for evaluating Fielding's
constraints.

Do not silently retrofit a public API with a new hypermedia format, URI
structure, or method behavior. Explain the compatibility and client
migration implications first.

## 4. Best practices and standards

### Architectural principles

-   Treat REST as an architectural style, not a framework or
    serialization format.
-   Model domain resources and state transitions, not internal database
    tables or service methods.
-   Use stable resource identifiers.
-   Use HTTP methods according to their semantics.
-   Make messages self-descriptive.
-   Preserve stateless request processing.
-   Make cache behavior explicit.
-   Use hypermedia when claiming full REST conformance.
-   Allow intermediaries without exposing internal topology.
-   Keep client and server implementation concerns separate.
-   Treat security, authorization, observability, and operational limits
    as production requirements even though they are not additional REST
    constraints.

### What REST does not mandate

REST does **not** mandate:

-   JSON.
-   XML.
-   Plural nouns in paths.
-   A particular URL versioning strategy.
-   A particular programming language or framework.
-   A database-per-service architecture.
-   An API gateway.
-   A specific authentication scheme.
-   CRUD-only business models.
-   A particular JSON envelope.
-   A specific Richardson Maturity Model level.

These may be useful conventions or implementation choices, but do not
describe them as REST requirements.

### Authoritative references

  -------------------------------------------------------------------------------------------------------------
  Topic                               Reference
  ----------------------------------- -------------------------------------------------------------------------
  REST architectural style and        [Roy Fielding's dissertation, Chapter
  constraints                         5](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm)

  HTTP semantics and methods          [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html)

  HTTP caching                        [RFC 9111](https://www.rfc-editor.org/rfc/rfc9111.html)

  URI generic syntax                  [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986.html)

  Web Linking and Link relations      [RFC 8288](https://www.rfc-editor.org/rfc/rfc8288.html)

  JSON Patch                          [RFC 6902](https://www.rfc-editor.org/rfc/rfc6902.html)

  JSON Merge Patch                    [RFC 7396](https://www.rfc-editor.org/rfc/rfc7396.html)

  OpenAPI                             [OpenAPI Specification 3.2.1](https://spec.openapis.org/oas/v3.2.1.html)
  -------------------------------------------------------------------------------------------------------------

## 5. Design examples

### Example A --- Orders collection

**Weak design:**

``` http
POST /getOrders
POST /findOrdersByStatus
```

**Resource-oriented design:**

``` http
GET /orders
GET /orders?status=paid
GET /orders?status=paid&limit=20
GET /orders/ord_123
```

Filtering and pagination select a representation of a collection; they
do not need a separate verb-like endpoint for each filter.

### Example B --- Create and retrieve an order

``` http
POST /orders
Content-Type: application/json

{
  "customerId": "cus_42",
  "items": [
    { "productId": "prod_7", "quantity": 2 }
  ]
}
```

A successful creation normally returns `201 Created` and a `Location`
identifying the new resource. The client can then retrieve it with
`GET /orders/{orderId}`.

### Example C --- Replace versus partially modify

Replace the complete intended representation:

``` http
PUT /orders/ord_123
Content-Type: application/json

{
  "customerId": "cus_42",
  "status": "confirmed",
  "shippingAddress": {
    "city": "Chemnitz",
    "country": "DE"
  }
}
```

Modify selected fields using a defined patch format:

``` http
PATCH /orders/ord_123
Content-Type: application/merge-patch+json

{
  "status": "confirmed"
}
```

Do not describe a partial JSON object as `PUT` unless the API
deliberately defines replacement semantics differently and documents
that deviation.

### Example D --- Pagination links

A collection response can expose the next page as a hypermedia link:

``` http
HTTP/1.1 200 OK
Content-Type: application/json
Link: </orders?limit=20&cursor=opaque-value>; rel="next"

{
  "data": [
    { "id": "ord_101" },
    { "id": "ord_102" }
  ]
}
```

The client follows the link rather than reconstructing cursor internals.
The server remains free to change the internal pagination implementation
while preserving the link contract.

## 6. Anti-patterns and corrections

  ------------------------------------------------------------------------
  Anti-pattern             Why it is wrong         Better design
  ------------------------ ----------------------- -----------------------
  Calling every            Ignores REST's          State the actual
  JSON-over-HTTP API       architectural           conformance level
  RESTful                  constraints             honestly

  Treating REST as CRUD    Many domains have       Model meaningful
                           workflows and state     process resources
                           transitions             

  `GET /orders/1/cancel`   A safe method is being  Use a state-changing
                           used for a state change method and explicit
                                                   process/resource
                                                   semantics

  `POST /getCustomers`     Encodes the operation   `GET /customers`
                           name rather than the    
                           target resource         

  `PUT` used as an         Violates client         Use `PATCH` with a
  undocumented partial     expectations about      defined patch format
  update                   replacement semantics   

  Treating a database      Exposes persistence     Model client-visible
  table as the resource    design and creates      domain concepts
  model                    brittle contracts       

  Deeply nested URI chains Couples clients to a    Keep canonical resource
                           particular containment  URIs and use links for
                           structure               relationships

  Assuming a link is       Link meaning and action Define media type,
  HATEOAS by itself        semantics are undefined relation types, and
                                                   affordances

  Claiming OpenAPI alone   OpenAPI is normally an  Provide runtime
  provides HATEOAS         out-of-band description hypermedia controls as
                                                   well

  Requiring hidden call    Depends on server-side  Make each request
  order between requests   conversational state    self-contained or model
                                                   a durable workflow
                                                   resource

  Treating "stateless" as  Confuses client session Store resource state;
  "the server stores no    context with resource   avoid hidden per-client
  data"                    state                   interaction context

  Treating a gateway as a  A gateway is an         Preserve layered-system
  REST requirement         implementation choice   properties without
                                                   mandating a product

  Adding `/v2` because a   Couples versioning to   Version only when the
  deployment changed       releases rather than    public contract needs a
                           contract compatibility  compatibility boundary
  ------------------------------------------------------------------------

## 7. Validation checklist

### Resource model and URI space

-   [ ] Resources represent client-visible domain concepts, not just
    database tables.
-   [ ] Resource identifiers are stable.
-   [ ] Collections, items, relationships, and process resources are
    modelled intentionally.
-   [ ] Query parameters are used for filtering, sorting, pagination,
    and selection.
-   [ ] URIs do not expose internal implementation details.
-   [ ] Nested paths are not deeper than the domain relationship
    requires.
-   [ ] Clients are not forced to construct undocumented URI patterns.

### REST constraints

-   [ ] Client and server responsibilities are separated.
-   [ ] Every request carries the information needed to understand it.
-   [ ] Server-side resource state is not confused with hidden
    client-session state.
-   [ ] Cacheability and privacy are explicit.
-   [ ] The interface is uniform and based on shared protocol/media-type
    semantics.
-   [ ] Messages are self-descriptive.
-   [ ] Hypermedia controls support runtime navigation and state
    transitions if full REST conformance is claimed.
-   [ ] Intermediaries can operate without breaking hidden assumptions.
-   [ ] Code on Demand is treated as optional.

### HTTP binding

-   [ ] `GET` and `HEAD` do not perform requested state changes.
-   [ ] `POST`, `PUT`, `PATCH`, and `DELETE` semantics are clearly
    distinguished.
-   [ ] Status codes describe the result accurately.
-   [ ] Request and response media types are defined.
-   [ ] Conditional requests and validators are used where appropriate.
-   [ ] `Location` and `Link` are used for the relationships they
    describe.

### Honesty and compatibility

-   [ ] The API is not labelled fully RESTful if required constraints
    are absent.
-   [ ] Existing public clients and contracts are considered before
    structural changes.
-   [ ] OpenAPI documentation is not mistaken for runtime hypermedia.
-   [ ] Architectural trade-offs and non-REST alternatives are
    documented where relevant.

## 8. Related skills and resources

### Related skill

-   **API Development** --- use for the implementation details:
    validation, Problem Details, authentication, authorization,
    versioning, pagination, caching, idempotency, security, OpenAPI, and
    testing.

### Authoritative resources

-   [Roy Fielding --- Architectural Styles and the Design of
    Network-based Software Architectures, Chapter
    5](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm)
-   [RFC 9110 --- HTTP
    Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
-   [RFC 9111 --- HTTP
    Caching](https://www.rfc-editor.org/rfc/rfc9111.html)
-   [RFC 3986 --- URI Generic
    Syntax](https://www.rfc-editor.org/rfc/rfc3986.html)
-   [RFC 8288 --- Web
    Linking](https://www.rfc-editor.org/rfc/rfc8288.html)
-   [RFC 6902 --- JSON
    Patch](https://www.rfc-editor.org/rfc/rfc6902.html)
-   [RFC 7396 --- JSON Merge
    Patch](https://www.rfc-editor.org/rfc/rfc7396.html)
-   [OpenAPI Specification
    3.2.1](https://spec.openapis.org/oas/v3.2.1.html)

**Standards currency note:** References and version claims in this skill
were checked on 2026-12-02. HTTP semantics and REST architecture are
distinct: RFC 9110 defines HTTP semantics, while Fielding's dissertation
defines the REST architectural style.
