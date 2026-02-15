# Bounded Context: [Context Name]

## Overview

**Status**: Draft | Reviewed | Final
**Discovered**: [Date]
**Facilitator**: @brainstorm/context-finder

### Purpose
[Clear statement of what business capability this context provides]

### Domain Expert
[Who provided the domain knowledge]

---

## Ubiquitous Language

| Term | Definition | Category |
|------|------------|----------|
<!-- Example:
| Order | A request to purchase products | Aggregate Root |
| Order Line | Product and quantity within an order | Value Object |
| Place Order | Submitting a new order | Domain Operation |
-->

---

## Aggregates

List of aggregates discovered in this context:

1. **[Aggregate 1]** - [Brief description]
2. **[Aggregate 2]** - [Brief description]

See full aggregate documentation in [aggregates/](../aggregates/)

---

## Business Rules

Rules that must always hold within this context:

1. **[Rule Name]**: [Description]
   - **Enforcement**: [Where/when enforced]
   - **Consequence**: [What happens if violated]
   - **Related Aggregate**: [Which aggregate maintains this]

<!-- Example:
1. **Order Total Must Be Positive**: An order must have a total value greater than zero
   - **Enforcement**: When adding order lines
   - **Consequence**: Cannot place empty orders
   - **Related Aggregate**: Order
-->

---

## Domain Events

Events produced by this context:

| Event | Aggregate | Trigger | Subscribers |
|-------|-----------|---------|-------------|
<!-- Example:
| OrderPlaced | Order | Order is successfully submitted | Inventory, Shipping, Billing |
| OrderCancelled | Order | Order is cancelled after placement | Inventory, Shipping |
-->

---

## Integration Points

How this context interacts with others:

| Context | Direction | Mechanism | Data/Events |
|---------|-----------|-----------|-------------|
<!-- Example:
| Inventory | Downstream | Domain Event | OrderPlaced, OrderCancelled |
| Shipping | Downstream | Domain Event | OrderPlaced |
| Catalog | Upstream | API | Product information |
-->

### Context Map Relationship

[Describe the relationship pattern: Partnership, Shared Kernel, Customer-Supplier, Conformist, Anti-Corruption Layer, Open Host Service, Published Language]

<!-- Example:
**Customer-Supplier with Order Management (Customer) and Inventory (Supplier)**
- Order Management depends on Inventory
- Inventory provides Open Host Service with Published Language
- Order Management uses Anti-Corruption Layer to translate Inventory events
-->

---

## Use Cases / Features

High-level capabilities provided by this context:

1. **[Feature 1]**: [Description]
   - **Actor**: [Who initiates]
   - **Goal**: [What they want to achieve]
   - **File**: `features/[context]/[feature].feature`

2. **[Feature 2]**: [Description]
   - **Actor**: [Who initiates]
   - **Goal**: [What they want to achieve]
   - **File**: `features/[context]/[feature].feature`

---

## Open Questions

Questions that need clarification:

- [ ] [Question 1]
- [ ] [Question 2]

---

## Decisions

Key decisions made during discovery:

| Date | Decision | Rationale | Impact |
|------|----------|-----------|--------|
<!-- Example:
| 2024-01-15 | Order and Cart are separate contexts | Different business rules and lifecycle | Requires context mapping |
-->

---

*This document is created and maintained during feature brainstorming sessions with the Product Owner.*
