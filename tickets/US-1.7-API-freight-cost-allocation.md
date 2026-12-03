# US-1.7-API: Proportional Freight Cost Allocation by Weight

**Project:** pdlc-api
**Label:** `backlog::draft`

## User Story

**As an** API consumer,

**I want** the service to distribute total freight and additional costs across line items proportionally based on each item's net weight (Gewicht Netto) relative to the total shipment weight,

**So that** item-level declaration values accurately reflect weight-based transportation cost distribution.

## Description & Context

The user provides total aggregated freight and additional costs at the invoice session level. The API must calculate each line item's share of freight costs using the formula: `item_freight = total_freight × (item_weight / total_shipment_weight)`. Results must be rounded to 2 decimal places. The allocated freight must be factored into each line item's final declaration value. Edge cases include zero-weight items, single-item invoices, and rounding remainder distribution.

## Acceptance Criteria

- [ ] **Proportional calculation**: Freight allocation per line item is calculated as `total_freight × (item_weight / total_shipment_weight)`.
- [ ] **2-decimal rounding**: All freight allocation values are rounded to 2 decimal places.
- [ ] **Rounding remainder handling**: Any rounding remainder (difference between sum of rounded allocations and total freight) is distributed to the heaviest item or handled via a defined strategy to ensure the sum of allocations equals the total.
- [ ] **Declaration value inclusion**: Allocated freight costs are added to each line item's goods value to produce the final declaration value.
- [ ] **Zero-weight handling**: Items with zero or missing weight generate a warning and receive zero freight allocation (not a division-by-zero error).
- [ ] **API input**: The endpoint accepts `total_freight` and `total_additional_costs` (Fracht- & Zusatzkosten) as session-level parameters; if no value is provided, it is treated as `0`.
- [ ] **CSV column**: The allocated amount per line item is written to the column "Fracht- & Zusatzkosten anteilig".
- [ ] **Unit tests**: Tests cover standard multi-item allocation, single-item invoice, zero-weight items, and rounding edge cases.

## Definition of Done (DoD)

- [ ] Definition of Done fulfilled (see central DoD in project repository/wiki)
