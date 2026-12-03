# US-1.7-UI: Freight Cost Input & Allocation Preview

**Project:** pdlc-ui
**Label:** `backlog::draft`

## User Story

**As a** customs declarant,

**I want** to input total freight and additional costs at the invoice level and see a transparent preview of how those costs are distributed across line items by weight,

**So that** I can verify the freight allocation before export.

## Description & Context

The UI must provide input fields for total freight costs and total additional costs at the invoice session level. Once entered, the system should display a breakdown showing each line item's weight proportion, allocated freight amount, and resulting final declaration value. The allocation should update dynamically as freight values are edited.

## Acceptance Criteria

- [ ] **Freight input fields**: Numeric input fields for "Total Freight Cost" and "Total Additional Costs" are available at the invoice session level, with currency indicator. An empty input counts as `0` and never blocks the export.
- [ ] **Dynamic allocation preview**: A per-line-item column or panel shows the allocated freight amount ("Fracht- & Zusatzkosten anteilig", as written to the CSV), the weight proportion used for calculation, and the final declaration value (goods value + freight).
- [ ] **Real-time recalculation**: Changing the total freight or additional cost values immediately recalculates and updates the per-item allocation display.
- [ ] **Weight proportion visibility**: The weight proportion (item_weight / total_weight) is shown per line item, formatted as a percentage.
- [ ] **Zero-weight warning**: Line items with zero or missing weight are visually flagged with a warning indicating they received no freight allocation.
- [ ] **Totals validation**: A summary row shows the total of all per-item freight allocations, confirming it matches the input total.

## Definition of Done (DoD)

- [ ] Definition of Done fulfilled (see central DoD in project repository/wiki)
