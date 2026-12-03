# US-1.8-API: Global Discount Processing & Order of Operations Enforcement

**Project:** pdlc-api
**Label:** `backlog::draft`

## User Story

**As an** API consumer,

**I want** the service to apply invoice-level global discounts to goods values before freight cost distribution, strictly enforcing the correct mathematical order of operations,

**So that** price reductions and transportation allocations produce accurate final declaration values.

## Description & Context

Invoices may contain global discounts in various structures: invoice-wide percentage discounts, fixed amount reductions, or adjusted unit prices. The API processing pipeline must enforce a strict order of operations: (1) apply global discounts to goods values first, producing net goods values, then (2) allocate freight costs proportionally on the discounted net values. Reversing this order would produce incorrect declaration values. The system must handle variable discount structures from different customers.

## Acceptance Criteria

- [ ] **Default and CSV column**: The discount (Rabatt) is a session-level input; if no value is provided, it is treated as `0`. The share per line item is calculated as `discount × item_goods_value / total_goods_value` and written to the column "Rabatt anteilig".
- [ ] **Percentage discount support**: The system applies invoice-wide percentage discounts (e.g., 5% off total) to per-item goods values.
- [ ] **Fixed amount discount support**: The system distributes fixed-amount invoice-level discounts across line items (proportional to goods value).
- [ ] **Adjusted unit price support**: The system accepts pre-adjusted unit prices as an alternative discount representation.
- [ ] **Strict order of operations**: The pipeline enforces: discount application → net goods value → freight allocation → final declaration value. This sequence is immutable and tested.
- [ ] **Net value output**: The net goods value (post-discount, pre-freight) is stored and available for audit/display.
- [ ] **Unit tests**: Tests verify order of operations with percentage discounts, fixed discounts, and adjusted prices, confirming freight is always applied after discount.

## Definition of Done (DoD)

- [ ] Definition of Done fulfilled (see central DoD in project repository/wiki)
