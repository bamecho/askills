# Cancel an order before shipment

Status: Ready for implementation
Summary: `src/orders/` owns order state and enforces transitions with a conditional database write so cancellation and shipment cannot both succeed; refunds run after commit through a transactional outbox.

*(All file paths and types below are illustrative.)*

## 1. Overview and boundaries

```text
Lifecycle: AwaitingShipment -> Shipped (with TrackingNumber)
                            -> Cancelled (with CancelledAt) -> Outbox: RefundRequested -> PaymentProvider

Modules (all proposed):
  src/http/    parse requests and validate input -> calls src/orders/
  src/orders/  sole writer of order rows (owns Order, cancelOrder, shipOrder, OrderStore)
  src/refunds/ polls RefundRequested outbox -> calls PaymentProvider (does not touch Order table)
```

Out of scope: partial cancellation of single lines, refunds after delivery.

## 2. Rules and guarantees

- **R1 An order can be cancelled or shipped only while awaiting shipment** -> owned by `src/orders/`, kept by a **conditional write** in `OrderStore.transition()` (`WHERE state = 'AwaitingShipment'`); no other module imports `OrderStore`, so no write can bypass it.
- **R2 Only the customer who placed the order can cancel it** -> owned by `src/orders/`, kept by an **owner check** inside `cancelOrder()` comparing `cmd.customerId` against `order.customerId` (no admin cancel entry exists).
- **R3 A shipped order always has a tracking number** -> owned by `src/orders/`, kept by the **`Shipped` state type** at compile time and by boundary parsing in `OrderStore.load()` when reading database rows.
- **R4 Every paid cancelled order is refunded at most once and eventually settles** -> owned by `src/orders/` and `src/refunds/`, kept by a **transactional outbox** (`Cancelled` + `RefundRequested` written in one transaction) and `orderId` as the payment provider's **idempotency key**.

## 3. Tricky flows

**Competing cancellation and shipment (R1)**

```text
[shipOrder]   load(AwaitingShipment) -> UPDATE WHERE state='AwaitingShipment' SET 'Shipped'
                                          `- 1 row matched -> returns OrderShipped

[cancelOrder] load(AwaitingShipment) -> UPDATE WHERE state='AwaitingShipment' SET 'Cancelled'
                                          `- 0 rows matched -> reload(Shipped) -> returns AlreadyShipped (no outbox row)
```

**Payment provider timeout after cancellation (R4)**

```text
[orders]  TX commit: order='Cancelled' + outbox='RefundRequested(orderId)'
[refunds] attempt 1 -> PaymentProvider(idempotencyKey=orderId) -> timeout (outbox stays pending)
[refunds] attempt 2 -> PaymentProvider(idempotencyKey=orderId) -> 200 OK (same key prevents double refund)
          `- after retry limit -> mark outbox 'NeedsManualReview'
```

## 4. Data shapes and contracts

```typescript
// Boundaries: OrderId/CustomerId are branded strings; TrackingNumber.parse() runs in src/http/; total is derived from lines, not stored.
// Dependencies are injected via createOrders(store: OrderStore, clock: Clock). Lost DB connections stay exceptions.
type OrderState =
  | { kind: 'AwaitingShipment' }
  | { kind: 'Shipped'; trackingNumber: TrackingNumber; shippedAt: Date }
  | { kind: 'Cancelled'; cancelledAt: Date };

type Order = { id: OrderId; customerId: CustomerId; lines: readonly OrderLine[]; paidAmount: Money; state: OrderState };

type CancelOrder = (cmd: { orderId: OrderId; customerId: CustomerId }) =>
  Promise<Result<OrderCancelled, NotOwner | AlreadyShipped | AlreadyCancelled | OrderNotFound>>;

type ShipOrder = (cmd: { orderId: OrderId; trackingNumber: TrackingNumber }) =>
  Promise<Result<OrderShipped, AlreadyCancelled | OrderNotFound>>;
```

Caller sketch:

```typescript
const result = await orders.cancelOrder({ orderId, customerId: session.customerId });
if (result.ok) return reply(200, result.value);
switch (result.error.kind) {
  case 'AlreadyShipped': return reply(409, 'The order has already shipped.');
  case 'AlreadyCancelled': return reply(200, 'The order was already cancelled.');
  case 'NotOwner':
  case 'OrderNotFound': return reply(404);
}
```

## 5. Key architectural trade-offs

- **Conditional write instead of a distributed lock (low-reversibility)**: a single-table conditional write prevents concurrent races without lock infrastructure; cost: the losing call reloads the row to report why it failed. **Flip condition**: switch to cross-store coordination only when one rule must hold across multiple databases or services.
- **Transactional outbox instead of synchronous refund inside the request (low-reversibility)**: a database transaction cannot undo an external payment; cost: refunds complete seconds later and require a worker. **Flip condition**: call synchronously only if the business requires blocking cancellation on provider uptime and accepts manual reconciliation on post-refund commit failure.
- **Single `Order` type with discriminated `state` instead of split top-level state types (high-reversibility)**: all writes pass through `orders`, which rechecks storage anyway; cost: read callers narrow on `order.state.kind`. **Flip condition**: split top-level state types once multiple callers repeatedly require `Shipped` guarantees in function signatures.

## 6. Verification checklist

- **R1 (concurrency)**: run `cancelOrder()` and `shipOrder()` concurrently on one `AwaitingShipment` order -> expect one success, one rejection matching the winning state, and no `RefundRequested` row if shipment wins.
- **R2 (ownership)**: call `cancelOrder()` with a different `customerId` -> expect `NotOwner` and no state write.
- **R3 (type and load boundary)**: verify constructing `{ kind: 'Shipped' }` without `trackingNumber` fails type checking, and `OrderStore.load()` rejects a stored `Shipped` row with null tracking number.
- **R4 (timeout retry and idempotency)**: force the first provider call to time out and the second to succeed -> expect the worker to retry with the same `orderId` key and complete exactly one refund.
