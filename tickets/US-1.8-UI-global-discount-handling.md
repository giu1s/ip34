# US-1.8-UI: Global Discount Input & Order of Operations Transparency

**Project:** pdlc-ui
**Label:** `backlog::draft`

## User Story

**As a** customs declarant,

**I want** to input global discount values (percentage or fixed amount) at the invoice level and see a transparent breakdown of the calculation order (discount first, then freight),

**So that** I can verify the mathematical sequence and resulting declaration values are correct.

## Description & Context

The UI must support flexible discount input (percentage, fixed amount, or indication that unit prices are already adjusted). A calculation breakdown should visually show the order of operations: original goods value → discount applied → net goods value → freight allocated → final declaration value. This transparency helps the user verify correctness and understand the pipeline.

## Acceptance Criteria

- [ ] **Default**: An empty discount counts as `0` and never blocks the export; the proportional share per line item ("Rabatt anteilig") is shown as in the CSV.
- [ ] **Discount input controls**: Input fields for global discount at the invoice level, supporting both percentage and fixed amount modes with a toggle/selector.
- [ ] **Adjusted price indicator**: A checkbox or toggle to indicate that unit prices are already adjusted (no further discount calculation needed).
- [ ] **Calculation breakdown**: A per-item or summary view shows the step-by-step calculation: original value → discount amount → net value → freight allocation → final declaration value.
- [ ] **Order of operations label**: A clear visual indicator or label confirms "Discounts applied before freight allocation" to reinforce the correct sequence.
- [ ] **Dynamic recalculation**: Changing discount inputs immediately recalculates all downstream values (net goods, freight allocation, final declaration values).

## Definition of Done (DoD)

- [ ] Definition of Done fulfilled (see central DoD in project repository/wiki)
