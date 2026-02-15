# Ubiquitous Language

This document tracks the domain terminology discovered during feature brainstorming. Each term should be defined precisely and mapped to its bounded context.

## How to Use This Document

- **Term**: The word or phrase used by domain experts
- **Definition**: Precise meaning within the specific context
- **Context**: Which bounded context uses this term
- **Aliases**: Different names for the same concept in other contexts
- **Related Terms**: Other domain concepts this relates to

---

## Terms by Context

<!-- Context sections are added as they are discovered -->

### [Context Name]

| Term | Definition | Aliases | Related Terms |
|------|------------|---------|---------------|
| <!-- Example:
| Order | A request to purchase products submitted by a customer | Purchase (Sales) | Customer, OrderLine, Payment |
| Order Line | A single product and quantity within an order | Line Item | Product, Order |
| Place Order | The act of submitting an order for processing | Submit Order | Checkout, Payment |
-->

---

## Cross-Context Terminology

Terms that appear in multiple contexts with different meanings:

| Term | Context | Meaning | Notes |
|------|---------|---------|-------|
<!-- Example:
| Product | Catalog | Item available for sale with description and price | Static information |
| Product | Inventory | Physical item with stock count and location | Dynamic stock levels |
-->

## Anti-Corruption Layer

Terms that require translation between contexts:

| From Context | Term | To Context | Translation |
|--------------|------|------------|-------------|
<!-- Example:
| Sales | Quote | Order Management | Draft Order |
| Order Management | Order Placed | Shipping | Shipment Request |
-->

---

*Update this document whenever new terminology is discovered during feature brainstorming.*
