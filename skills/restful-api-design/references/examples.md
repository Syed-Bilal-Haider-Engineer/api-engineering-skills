# Design examples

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

