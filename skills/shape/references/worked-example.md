# Cancel an order before shipment

Status: Ready for implementation
Inputs: illustrative requirements. All paths and types are proposed and do not describe a real repository.

The `orders` module owns order state and changes it with a conditional write, so cancellation and shipment cannot both succeed. The refund runs after the commit through an outbox, because a database transaction cannot undo a payment.

## 1. Workflows and rules

```text
Workflow: Cancel order
  triggered by:  customer requests cancellation
  input:         order id, customer id
  success:       OrderCancelled
  rejections:    not the order's customer; order already shipped; order already cancelled; order not found
  side effects:  refund of the paid amount; confirmation email

Workflow: Ship order
  triggered by:  warehouse confirms shipment
  input:         order id, tracking number
  success:       OrderShipped
  rejections:    order already cancelled; order not found
```

Two rules limit which changes are allowed. R1: an order can be cancelled or shipped only while it awaits shipment. R2: only the customer who placed the order can cancel it.

Two rules must hold at every moment. R3: a shipped order has a tracking number. R4: every cancelled order that was paid is refunded exactly once.

Scenarios:
- S1 The customer cancels an order that awaits shipment.
- S2 The customer cancels an order that already shipped.
- S3 Cancellation and shipment arrive for the same order at the same time.
- S4 The payment provider times out during the refund.

Out of scope: partial cancellation of single lines, refunds after delivery.

## 2. Existing code

None. This example designs new code.

## 3. Data and states

```text
Order = OrderId AND CustomerId AND list of OrderLine AND PaidAmount AND OrderState
OrderState = AwaitingShipment
          OR Shipped (with TrackingNumber, ShippedAt)
          OR Cancelled (with CancelledAt)
```

```typescript
type OrderState =
  | { kind: 'AwaitingShipment' }
  | { kind: 'Shipped'; trackingNumber: TrackingNumber; shippedAt: Date }
  | { kind: 'Cancelled'; cancelledAt: Date };

type Order = {
  id: OrderId;
  customerId: CustomerId;
  lines: readonly OrderLine[];
  paidAmount: Money;
  state: OrderState;
};
```

`OrderId` and `CustomerId` are branded types because both are strings that are easy to swap. `TrackingNumber.parse()` validates warehouse input at the HTTP handler. The order total is computed from `lines` and is not stored.

`Order` keeps one type with a state field. No caller needs a separate `AwaitingShipmentOrder` type, because every change goes through `orders` and is checked again against storage.

## 4. Rule guarantees and boundaries

R1 belongs to `orders`, and a conditional write keeps it. `OrderStore.transition()` updates the row only where the stored state is still `AwaitingShipment`. A check before the write would not be enough, because cancellation and shipment can both read `AwaitingShipment` first. No other module imports `OrderStore`, so no path writes order state without this condition.

R2 belongs to `orders`, and an owner check keeps it. `cancelOrder()` compares the customer in the command with the customer on the order. Admin cancellation is out of scope, so no other entry point needs this check.

R3 belongs to `orders`, and the type keeps it. The `Shipped` case requires a `trackingNumber`, so code cannot build a shipped order without one. Rows from the database do not carry that guarantee, so `OrderStore.load()` parses each row and fails when a shipped row has no number.

R4 spans `orders` and `refunds`, and an outbox keeps it. `orders` writes a `RefundRequested` row in the same transaction as the `Cancelled` state, so a cancellation is never committed without its refund request. `refunds` sends the order id as the provider's idempotency key, so a retry cannot refund twice. Nothing else requests a refund.

Modules, all proposed:
- `src/orders/` owns `Order`, `cancelOrder()`, `shipOrder()`, and `OrderStore`. It is the only module that writes order rows.
- `src/refunds/` reads the outbox and calls the payment provider. It depends on the event type from `orders`, not on `Order`.
- `src/http/` parses requests and calls `orders`.

R1 and R3 concern the same state, so one module owns both operations. Refunds are separate because they depend on an external provider and fail for different reasons.

## 5. Contracts

```typescript
type CancelOrder = (cmd: { orderId: OrderId; customerId: CustomerId }) =>
  Promise<Result<OrderCancelled, NotOwner | AlreadyShipped | AlreadyCancelled | OrderNotFound>>;

type ShipOrder = (cmd: { orderId: OrderId; trackingNumber: TrackingNumber }) =>
  Promise<Result<OrderShipped, AlreadyCancelled | OrderNotFound>>;
```

`createOrders(store: OrderStore, clock: Clock)` builds both operations. A lost database connection stays an exception.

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

## 6. Walkthrough

- **S1** `cancelOrder()` loads the order and checks R2. `OrderStore.transition()` writes `Cancelled` and a `RefundRequested` outbox row in one transaction. The update matches one row, so the call returns `OrderCancelled`.
- **S2** The loaded state is `Shipped`, so `cancelOrder()` returns `AlreadyShipped` without a write.
- **S3** Both operations load `AwaitingShipment`. `shipOrder()` commits first. The cancellation update matches no row, `orders` reloads the order, and it returns `AlreadyShipped`. R1 holds because the condition is in the write, not only in the earlier read.
- **S4** The state is already `Cancelled`. `refunds` retries the outbox row with the same idempotency key, so the provider refunds at most once. After the retry limit, the row is marked for manual review. R4 holds once the refund succeeds or a person resolves it.

## 7. Decisions

- **Conditional write instead of a lock.** Constraint: two processes can handle the same order. Choice: put the state condition in the update. Cost: the losing operation needs a reload to report the reason.
- **Outbox instead of calling the provider in the request.** Constraint: a transaction cannot undo a payment. Choice: record the refund request with the state change and send it later. Cost: the customer sees the refund a few seconds later, and a worker must run.

## 8. Readiness

Every rule has an enforcement point, and S1 to S4 walk through the proposed modules without a missing part. The retry limit for S4 is a configuration value and does not change the design.
