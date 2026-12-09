# Cancel an order before shipment

Status: Ready for implementation
Summary: `Orders` owns order state and guards transitions with a conditional state write so cancellation and shipment cannot both succeed; `Refunds` settles payment asynchronously through a transactional outbox.

*(All domain names and shapes below are illustrative.)*

## 1. Overview and boundaries

```text
[C4: Order Platform]
Actors:
  - Customer: requests order cancellation
  - Warehouse: submits shipment confirmation

Inside system:
  - Entry API [Container]: validate request input and build domain commands
  - Orders [Domain Owner]: own order state and guard state transitions
  - Order DB & Outbox [Store]: persist Order state and RefundRequested atomically
  - Refunds Worker [Container]: consume RefundRequested and settle refunds

External systems:
  - PaymentProvider [External]: execute refund API with orderId idempotency key

Flows:
  Customer -> Entry API: CancelOrder
  Warehouse -> Entry API: ShipOrder
  Entry API -> Orders: validated command
  Orders -> Order DB & Outbox: atomic state + RefundRequested
  Order DB & Outbox -> Refunds Worker: RefundRequested
  Refunds Worker -> PaymentProvider: idempotent refund

[Lifecycle]
AwaitingShipment --(ship)---> Shipped
                 --(cancel)-> Cancelled --(event)--> RefundRequested

[Workflow: CancelOrder]
1. Entry: validate input boundary -> CancelOrder
2. Orders: verify customer ownership and AwaitingShipment state
   - reject -> CancelRejection
   - accept -> commit Cancelled + emit RefundRequested (atomic)
3. Refunds: consume RefundRequested -> settle refund idempotently
```

Out of scope: partial cancellation of single lines, refunds after delivery.

## 2. Rules and guarantees

| Rule | Owner | Mechanism | Bypass guard |
|---|---|---|---|
| R1 Cancel or ship only while awaiting shipment | Orders | Conditional state transition | Only `Orders` writes order state |
| R2 Only the ordering customer can cancel | Orders | Ownership check on `CancelOrder` | No other cancel entry exists |
| R3 Shipped orders always carry a tracking number | Orders | `Shipped` state variant + load boundary validation | Illegal shape cannot be constructed or loaded |
| R4 Paid cancelled orders refund at most once and eventually settle | Orders + Refunds | Transactional outbox + `orderId` idempotency key | State change and refund event commit atomically |

## 3. Tricky scenarios

```text
[Scenario: Competing CancelOrder and ShipOrder (R1)]
Path A (ShipOrder):
  1. Orders: load AwaitingShipment
  2. Orders: conditional transition AwaitingShipment -> Shipped
     - matched -> commit Shipped, return OrderShipped

Path B (CancelOrder, concurrent):
  1. Orders: load AwaitingShipment (stale snapshot)
  2. Orders: conditional transition AwaitingShipment -> Cancelled
     ! 0 matched -> reload Shipped, reject AlreadyShipped (no RefundRequested emitted)
```

```text
[Scenario: Payment Timeout After Cancellation (R4)]
1. Orders: atomic commit Cancelled + RefundRequested (key: orderId)
2. Refunds: attempt 1 -> PaymentProvider (key: orderId)
   ! timeout -> RefundRequested stays pending
3. Refunds: attempt 2 -> PaymentProvider (same key: orderId)
   - accepted -> mark RefundSettled (single refund)
   - retry limit reached -> mark NeedsManualReview
```

## 4. Data shapes and contracts

```text
// Value Objects & Core State
OrderId, CustomerId, TrackingNumber = validated non-empty IDs
Money     = { amount: Decimal, currency: Currency }
OrderLine = { sku: Sku, quantity: PositiveInt, unitPrice: Money }

Order = {
  id:         OrderId
  customerId: CustomerId
  lines:      OrderLine[]    // total is derived from lines
  paidAmount: Money
  state:      OrderState
}

OrderState =
  | AwaitingShipment
  | Shipped   { trackingNumber: TrackingNumber, shippedAt: Timestamp }
  | Cancelled { cancelledAt: Timestamp }

// Commands, Events & Rejections
CancelOrder     = { orderId: OrderId, customerId: CustomerId }
ShipOrder       = { orderId: OrderId, trackingNumber: TrackingNumber }

OrderCancelled  = { orderId: OrderId, cancelledAt: Timestamp }
OrderShipped    = { orderId: OrderId, trackingNumber: TrackingNumber, shippedAt: Timestamp }
RefundRequested = { orderId: OrderId, amount: Money }
RefundSettled   = { orderId: OrderId, settledAt: Timestamp }

CancelRejection = NotOwner | OrderNotFound | AlreadyShipped | AlreadyCancelled
ShipRejection   = OrderNotFound | AlreadyShipped | AlreadyCancelled

// Boundary Contracts
Orders.cancel  : CancelOrder -> OrderCancelled | CancelRejection
  emits RefundRequested (same transaction)
Orders.ship    : ShipOrder -> OrderShipped | ShipRejection
Refunds.settle : RefundRequested -> RefundSettled | NeedsManualReview
```

## 5. Key architectural trade-offs

**Conditional state transition over distributed lock** `[low-reversibility]`
- Trade-off: prevents concurrent races with no lock infrastructure; the losing call reloads state to report the exact rejection.
- Flip when: one invariant must hold across multiple data stores or services.

**Transactional outbox over synchronous refund** `[low-reversibility]`
- Trade-off: state commit cannot roll back an external payment; refunds finish asynchronously and require a background worker.
- Flip when: the business requires blocking cancellation on payment provider uptime and accepts manual reconciliation after commit failure.

**Single `Order` with discriminated `OrderState` over split top-level state types** `[high-reversibility]`
- Trade-off: keeps signatures simple since `Orders` checks persisted state on every write; read callers must narrow on `order.state`.
- Flip when: multiple callers repeatedly require `Shipped` guarantees directly in function signatures.

## 6. Verification checklist

| Rule | Check | Expected outcome |
|---|---|---|
| R1 | Run `CancelOrder` and `ShipOrder` concurrently on one `AwaitingShipment` order | One succeeds, the other rejects with the winning state, and no `RefundRequested` event is emitted if shipment wins |
| R2 | Submit `CancelOrder` with a different `CustomerId` | Rejects with `NotOwner` and leaves order state unchanged |
| R3 | Construct `Shipped` without `TrackingNumber`, and load a stored `Shipped` row missing it | Type check rejects construction; load boundary rejects the invalid row |
| R4 | Force first `PaymentProvider` attempt to time out and let the second succeed | Worker retries with the same `orderId` key and completes exactly one refund |
