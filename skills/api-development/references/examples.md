# Examples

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

