# Cancel an order before shipment

Status: Ready for implementation
Summary: `Orders` owns order state and guards transitions with a conditional state write so cancellation and shipment cannot both succeed; `Refunds` settles payment asynchronously through a transactional outbox.

*(All domain names and shapes below are illustrative.)*

## 1. Overview and boundaries

```mermaid
flowchart LR
  Customer(["Customer"])
  Warehouse(["Warehouse"])
  Payment["PaymentProvider"]:::ext

  subgraph Platform["Order Platform"]
    Entry["Entry API"]
    Orders["Orders (Domain Owner)"]:::owner
    Store[("Order DB & Outbox")]:::store
    Refunds["Refunds Worker"]
  end

  Customer -->|"CancelOrder"| Entry
  Warehouse -->|"ShipOrder"| Entry
  Entry -->|"validated command"| Orders
  Orders -->|"atomic state + RefundRequested"| Store
  Store -->|"RefundRequested"| Refunds
  Refunds -->|"idempotent refund"| Payment

  classDef owner fill:#E7F3F8,stroke:#529CCA,color:#1F3A4D
  classDef store fill:#FBF3DB,stroke:#DFAB01,color:#4A3A00
  classDef ext fill:#F1F1EF,stroke:#9B9A97,color:#37352F
```

```mermaid
stateDiagram-v2
  [*] --> AwaitingShipment
  AwaitingShipment --> Shipped : ship
  AwaitingShipment --> Cancelled : cancel / emit RefundRequested
  Shipped --> [*]
  Cancelled --> [*]

  classDef active fill:#E7F3F8,stroke:#529CCA,color:#1F3A4D
  classDef done fill:#EDF3EC,stroke:#448361,color:#1D3B2A
  classDef stop fill:#FDEBEC,stroke:#E03E3E,color:#5C1A1A
  class AwaitingShipment active
  class Shipped done
  class Cancelled stop
```

```mermaid
flowchart TD
  S1["1. Entry API: validate input -> CancelOrder"]
  S2["2. Orders: verify customer ownership and AwaitingShipment"]:::owner
  R["Reject -> CancelRejection"]:::risk
  S3["3. Orders: commit Cancelled + emit RefundRequested (atomic)"]:::store
  S4["4. Refunds Worker: consume RefundRequested -> settle idempotently"]:::safe

  S1 --> S2
  S2 -->|"reject"| R
  S2 -->|"accept"| S3
  S3 --> S4

  classDef owner fill:#E7F3F8,stroke:#529CCA,color:#1F3A4D
  classDef store fill:#FBF3DB,stroke:#DFAB01,color:#4A3A00
  classDef risk fill:#FDEBEC,stroke:#E03E3E,color:#5C1A1A
  classDef safe fill:#EDF3EC,stroke:#448361,color:#1D3B2A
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

**Competing CancelOrder and ShipOrder (R1)**

```mermaid
sequenceDiagram
  participant Warehouse as Warehouse (ShipOrder)
  participant Customer as Customer (CancelOrder)
  participant Orders as Orders
  participant Store as Order DB & Outbox

  Warehouse->>Orders: 1. ShipOrder (loads AwaitingShipment)
  Customer->>Orders: 1. CancelOrder (loads stale AwaitingShipment)
  rect rgb(231, 243, 248)
    Orders->>Store: 2. conditional transition AwaitingShipment -> Shipped
    Store-->>Orders: matched -> commit Shipped
    Orders-->>Warehouse: OrderShipped
  end
  rect rgb(253, 235, 236)
    Orders->>Store: 2. conditional transition AwaitingShipment -> Cancelled
    Store-->>Orders: 0 matched
    Note over Orders,Store: ! race: reload Shipped, reject AlreadyShipped, no RefundRequested emitted
    Orders-->>Customer: AlreadyShipped
  end
```

**Payment Timeout After Cancellation (R4)**

```mermaid
sequenceDiagram
  participant Orders as Orders
  participant Store as Order DB & Outbox
  participant Refunds as Refunds Worker
  participant Payment as PaymentProvider

  rect rgb(231, 243, 248)
    Orders->>Store: 1. atomic commit Cancelled + RefundRequested (key: orderId)
  end
  Store->>Refunds: deliver RefundRequested
  rect rgb(253, 235, 236)
    Refunds->>Payment: 2. attempt 1 refund (key: orderId)
    Note over Refunds,Payment: ! risk: timeout -> RefundRequested stays pending
  end
  rect rgb(237, 243, 236)
    Refunds->>Payment: 3. attempt 2 refund (same key: orderId)
    alt accepted
      Payment-->>Refunds: settled (single refund)
      Refunds->>Store: mark RefundSettled
    else retry limit reached
      Refunds->>Store: mark NeedsManualReview
    end
  end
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
