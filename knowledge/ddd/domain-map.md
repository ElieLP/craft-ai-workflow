# Domain Map

This document provides an overview of the domain model discovered during feature brainstorming sessions.

## Bounded Contexts

<!-- This section is populated by the Feature Brainstorm Agent as contexts are discovered -->

| Context | Description | Key Aggregates | Status |
|---------|-------------|----------------|---------|
<!-- Example:
| Order Management | Handles customer orders and fulfillment | Order, OrderLine | Draft |
| Inventory | Manages stock levels and reservations | Product, Stock | Draft |
-->

## Context Relationships

```
<!-- Diagram showing how contexts relate to each other -->
<!-- Example:
[Customer] --places--> [Order Management] --reserves--> [Inventory]
                        |
                        +--notifies--> [Shipping]
-->
```

## Integration Patterns

<!-- Document how contexts communicate -->

| From Context | To Context | Pattern | Description |
|--------------|------------|---------|-------------|
<!-- Example:
| Order Management | Inventory | Domain Event | OrderPlaced event triggers stock reservation |
-->

## Evolution Log

| Date | Change | Context | Notes |
|------|--------|---------|-------|
<!-- Example:
| 2024-01-15 | Initial discovery | Order Management | Identified Order aggregate with OrderLine value objects |
-->

---

*This document is maintained by the Feature Brainstorm Agent during domain discovery sessions.*
