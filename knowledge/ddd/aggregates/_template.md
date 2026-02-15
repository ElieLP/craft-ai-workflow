# Aggregate: [Aggregate Name]

## Overview

**Context**: [Bounded Context Name]
**Status**: Draft | Reviewed | Final
**Discovered**: [Date]
**Facilitator**: @brainstorm/aggregate-designer

### Purpose
[What this aggregate represents in the domain]

### Domain Expert
[Who provided the domain knowledge]

---

## Structure

### Aggregate Root

**Name**: [Root Entity Name]

**Description**: [What this entity represents]

**Identity**: [How this entity is uniquely identified]

### Entity Hierarchy

```
[Root Entity]
├── [Child Entity 1]
│   ├── [Property 1]: [Type]
│   └── [Property 2]: [Type]
├── [Child Entity 2]
│   └── [Property]: [Type]
├── [Value Object 1]
│   ├── [Property]: [Type]
│   └── [Property]: [Type]
└── [Value Object 2]
    └── [Property]: [Type]
```

<!-- Example:
Order (Aggregate Root)
├── OrderLine (Entity)
│   ├── productId: ProductId
│   ├── quantity: Quantity
│   └── unitPrice: Money
├── ShippingAddress (Value Object)
│   ├── street: String
│   ├── city: String
│   ├── postalCode: String
│   └── country: String
└── OrderTotal (Value Object)
    ├── amount: Decimal
    └── currency: Currency
-->

---

## Invariants

Business rules that must ALWAYS be true for this aggregate:

1. **[Invariant Name]**: [Description]
   - **Validation**: [How it's checked]
   - **Enforcement Point**: [Where in code/lifecycle]
   - **Failure**: [What happens if violated]

<!-- Example:
1. **Order Must Have At Least One Line**: An order cannot exist without order lines
   - **Validation**: Check order.lines.count > 0
   - **Enforcement Point**: When creating or modifying order
   - **Failure**: Cannot create or save order

2. **Order Total Must Equal Sum of Line Totals**: Order total must be consistent with lines
   - **Validation**: order.total == sum(line.total for line in order.lines)
   - **Enforcement Point**: When adding/removing lines, changing quantities
   - **Failure**: Recalculate total or reject operation
-->

---

## Lifecycle

### Creation / Factory Methods

How aggregate instances are created:

**[Factory Method Name]**
- **Parameters**: [What data is needed]
- **Preconditions**: [What must be true]
- **Postconditions**: [What becomes true]
- **Events Raised**: [Domain events]

<!-- Example:
**Place Order**
- **Parameters**: customerId, lines[], shippingAddress
- **Preconditions**: Customer exists, products are available, at least one line
- **Postconditions**: Order is created in PENDING status, total is calculated
- **Events Raised**: OrderPlaced
-->

### State Transitions

Valid state changes:

```
[State Diagram or Description]
```

<!-- Example:
PENDING -> SUBMITTED (when payment confirmed)
SUBMITTED -> PROCESSING (when fulfillment starts)
PROCESSING -> SHIPPED (when items dispatched)
SHIPPED -> DELIVERED (when received)
[Any State] -> CANCELLED (before shipping, with reason)
-->

---

## Commands

Operations that can be performed on this aggregate:

1. **[Command Name]**
   - **Input**: [Parameters]
   - **Validation**: [Business rules checked]
   - **Side Effects**: [What changes]
   - **Events**: [Domain events raised]

<!-- Example:
1. **Add Order Line**
   - **Input**: productId, quantity, unitPrice
   - **Validation**: Product exists, quantity > 0, price > 0
   - **Side Effects**: New OrderLine added, OrderTotal recalculated
   - **Events**: OrderLineAdded, OrderTotalUpdated

2. **Remove Order Line**
   - **Input**: lineId
   - **Validation**: Line exists in order, order not yet submitted
   - **Side Effects**: OrderLine removed, OrderTotal recalculated
   - **Events**: OrderLineRemoved, OrderTotalUpdated

3. **Submit Order**
   - **Input**: paymentDetails
   - **Validation**: Order has lines, customer valid, payment authorized
   - **Side Effects**: Status changed to SUBMITTED
   - **Events**: OrderSubmitted, PaymentProcessed
-->

---

## Domain Events

Events raised by this aggregate:

| Event | When Raised | Payload | Consumers |
|-------|-------------|---------|-----------|
<!-- Example:
| OrderPlaced | When new order is successfully created | orderId, customerId, total | Inventory, Shipping, Billing |
| OrderSubmitted | When order is submitted for processing | orderId, timestamp | Fulfillment |
| OrderCancelled | When order is cancelled | orderId, reason, refundAmount | Inventory, Billing |
| OrderLineAdded | When line is added to order | orderId, lineId, productId, quantity | None (internal) |
| OrderTotalUpdated | When total is recalculated | orderId, newTotal | None (internal) |
-->

---

## Constraints & Limits

Technical or business limits:

- **[Constraint]**: [Description and rationale]

<!-- Example:
- **Maximum Order Lines**: 100 lines per order
  - **Rationale**: Performance and UI constraints
  - **Enforcement**: Validation on add

- **Order Modification Window**: Can only modify within 1 hour of creation
  - **Rationale**: Prevent changes after processing starts
  - **Enforcement**: Check timestamp on modification commands
-->

---

## Related Aggregates

Other aggregates this one interacts with:

| Aggregate | Context | Relationship | Mechanism |
|-----------|---------|--------------|-----------|
<!-- Example:
| Product | Catalog | References via ID | productId in OrderLine |
| Customer | Customer | References via ID | customerId in Order |
| Payment | Billing | Initiates via Event | OrderPlaced triggers Payment aggregate |
-->

---

## Open Questions

- [ ] [Question 1]
- [ ] [Question 2]

---

## Feature Files

Links to feature files using this aggregate:

- `features/[context]/[feature-1].feature`
- `features/[context]/[feature-2].feature`

---

*This document is created and maintained during feature brainstorming sessions with the Product Owner.*
